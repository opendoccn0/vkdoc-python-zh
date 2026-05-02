# 文件：horovod/runner/util/streams.py
import threading
class Pipe:
"""
一个可以并发写入和读取的管道。
适用于字符串和字节。仅缓冲最后写入的字符串/字节。
"""
def __init__(self):
self._buf = None
self._offs = None
self._wait_cond = threading.Condition()  # (1)
self._closed = False
def write(self, buf):
self._wait_cond.acquire()  # (2)
try:
while self._buf is not None and not self._closed:
self._wait_cond.wait()  # (3)
if self._closed:
raise RuntimeError("Pipe is closed")
self._buf = buf
self._offs = 0
finally:
self._wait_cond.notify_all()  # (4)
self._wait_cond.release()
def read(self, length=-1):
self._wait_cond.acquire()
try:
while self._buf is None and not self._closed:
self._wait_cond.wait()
if self._buf is None:
return None
if 0 < length < len(self._buf) - self._offs:
end = self._offs + length
buf = self._buf[self._offs : end]
self._offs = end
else:
buf = self._buf[self._offs :]
self._buf = None
return buf
finally:
self._wait_cond.notify_all()
self._wait_cond.release()
...
```

在`Pipe`构造函数中，创建了一个`Condition`对象并将其分配给`_wait_cond`属性。在`write`方法中，如注释`# (2)`所示，获取了锁。然后线程等待直到缓冲区为空（`self._buf is None`），然后才将新数据写入缓冲区。`self._wait_cond.wait()`释放锁并阻塞线程，直到由同一条件变量的`notify()`或`notify_all()`调用唤醒。一旦唤醒，它重新获取锁并继续。数据写入缓冲区后，注释`# (4)`中的`notify_all()`调用唤醒所有等待此条件的线程。请注意，这不会释放锁；被唤醒的线程将在锁释放之前不会运行。

在`read`方法中，线程等待直到缓冲区不为空（`self._buf is not None`），然后从缓冲区读取数据。这确保了`write`和`read`操作不会相互干扰，即使它们从不同的线程调用。

## 结论

多线程可以帮助我们加快 I/O 密集型任务的执行速度。在未来的 Python 版本中，这将发生变化，届时将出现无 GIL 的 Python。在这种情况下，多线程将能够加快 CPU 密集型和 I/O 密集型任务的执行速度。

多线程有其自身的挑战。线程程序中错误的一个主要来源是共享可变数据。如果多个线程在不适当的同步下同时修改可变数据，可能会导致竞态条件和数据不一致。不应盲目信任外部库代码是线程安全的，因为并非所有外部库都设计为线程安全。在使用多线程环境时，应格外小心以确认它们是否安全使用。

在接下来的章节中，我们将探讨 Python 中的其他并发框架，包括多进程和 asyncio，并讨论根据应用程序和环境选择其中之一。

## 15. 多进程

在前一章中，我们探讨了 Python 中的多线程，并讨论了线程如何在单个进程中实现并发执行。

虽然多线程适用于 I/O 密集型任务，但由于 Python 的全局解释器锁（GIL），它无法充分利用多个 CPU 核心。这就是多进程的用武之地。多进程是一种技术，通过使用多个处理器核心同时运行多个进程来实现真正的并行性。每个进程都独立运行，拥有自己的内存空间，绕过了 GIL 的限制，这使得这种方法非常适合 CPU 密集型任务。

在本章中，我们将深入研究 Python 的`multiprocessing`模块，了解进程与线程的区别，并学习如何创建、管理和进程之间的通信。我们还将探讨实际用例，并讨论在现实世界应用中使用多进程的权衡。

## 进程与线程的区别

让我们简要回顾一下进程和线程之间的区别：

*   *内存空间*：进程有自己的独立内存空间。每个进程都有自己的私有内存区域，一个进程中的变量对另一个进程不可直接访问。另一方面，线程共享它们所属进程的内存空间。线程中的共享内存允许更容易的数据共享，但也引入了如竞态条件等复杂性，如果不妥善管理，可能会导致问题。

*   *开销*：创建和管理进程通常比线程更耗费资源。进程被认为是“重量级”的，因为它们需要更多的系统资源（内存、OS 开销）来创建和管理。线程是“轻量级”的，因为它们存在于进程内部并共享资源，导致创建和上下文切换的开销较低。

*   *隔离性*：由于进程有独立的内存空间，因此它们提供了更好的隔离性。一个进程的崩溃或错误行为不太可能破坏另一个进程的内存。相比之下，线程共享内存，因此一个错误行为的线程可能会破坏共享数据并影响整个进程。

*   *通信*：进程之间的通信（进程间通信，或 IPC）比线程之间的通信更复杂。由于进程默认不共享内存，它们通常使用管道、队列或共享内存段等机制来交换数据，这通常涉及序列化（将 Python 对象转换为字节）。线程可以通过同一内存空间中的共享变量直接进行通信（尽管这需要同步以避免冲突）。

简而言之，线程更容易创建和共享数据，但存在共享状态错误的危险，而进程在隔离性方面更安全，但通信和创建的开销更大。




## 绕过全局解释器锁 (GIL)

在 Python 中使用多进程的主要理由之一，尤其是在处理 CPU 密集型任务时，是为了克服全局解释器锁 (GIL) 的限制。如第 14 章所述，标准 CPython 中的 GIL 只允许单个进程在单个进程中一次执行一个线程的 Python 字节码。这意味着对于 CPU 密集型任务，Python 中的多线程可能在多核处理器上无法实现真正的并行性；线程可能会因为 GIL 而一个接一个地运行（并发但不是并行）。

然而，多进程绕过了 GIL，因为每个进程都有自己的 Python 解释器和内存空间。不同的进程可以在不同的 CPU 核心上真正并行执行。对于可以分割的 CPU 密集型任务，多进程可以通过利用多个核心，在 CPython 中提供比多线程更显著的性能提升。

为了说明，如果有一个 CPU 密集型计算（例如，计算大素数或复杂的数学变换），由于 GIL，使用线程并不会显著加快速度。但使用多个进程可以将工作分配到核心上。每个进程在自己的核心上同时运行，可能将总体执行时间几乎成比例地减少（减去一些管理进程的开销）。换句话说，多进程允许 Python 为 CPU 密集型工作负载实现并行性，而 CPython 中的线程则仅限于并发（交错执行）但不是并行执行。

## 何时使用多进程

多进程非常适合以下场景：

*   *CPU 密集型任务*：大量使用 CPU 的任务，如复杂计算、数据处理、科学计算或图像/视频处理。如果程序的大部分时间都在进行计算而不是等待 I/O，那么多进程可以帮助我们利用多个 CPU 核心来加快执行速度。

*   *并行计算*：当程序需要在多组独立的数据上执行相同的操作，或者并发运行独立任务时，多进程允许我们将这些任务分配到多个进程以实现真正的并行性。这种工作在进程间的扇出和结果收集的扇入可以大大减少大型工作负载的执行时间。

*   *受益于隔离的任务*：如果一个应用程序需要运行可能会崩溃或存在内存泄漏的任务，使用单独的进程提供隔离。如果一个进程失败或行为异常，通常不会导致其他进程或整个应用程序崩溃。这可以提高长运行程序的鲁棒性。

*   *利用多核处理器*：现代机器有许多核心。多进程是有效地在 Python 中利用所有核心进行 CPU 密集型工作的方法。由于 GIL（在非免费线程版本中，这是 Python 3.13 的默认设置），CPython 中的线程无法使用多个核心进行 CPU 密集型工作，但进程可以，因此我们实现了真正的并行执行，并且可以通过在核心间分配工作来显著减少总体处理时间。

另一方面，多进程并不总是每个场景的最佳选择。对于 I/O 密集型任务（网络调用、磁盘 I/O 等），线程或异步可能更轻量级。此外，创建进程有更多的开销，所以对于非常短暂的任务或大量的小任务，管理进程的成本可能会超过收益。我们将在后面讨论如何选择线程、多进程和其他并发模型。

## 创建和管理进程

要在 Python 中使用多进程，我们首先需要了解如何创建和运行进程。Python 的 `multiprocessing` 模块提供了一个 `Process` 类，我们可以使用它来启动新的进程。这个类有一个与 `threading` 模块类似的接口，这使得在需要时从线程切换到进程变得更容易。

### `multiprocessing.Process` 类

我们可以使用 `Process` 类来创建和管理单个进程。为此，我们创建一个 `Process` 对象，给它一个要运行的函数，然后启动它。

创建 `Process` 时，我们通常提供以下内容：

*   `target`：新进程应运行的函数

*   `args`：传递给该函数的值元组

*   `kwargs`：传递给函数的关键字参数字典

*   `name`（可选）：进程的名称（在日志中很有用）

*   `daemon`（可选）：一个布尔值，指示此进程是否应为守护进程

就像线程一样，进程只有在调用 `start()` 方法后才会运行。

以下是一个基本示例：

```
import multiprocessing
def worker(name):
print(f"Hello from {name}!")
process = multiprocessing.Process(target=worker, args=("Process-1",))
print("Created process:", process)
```

在这个阶段，进程已经创建，但尚未运行。

### 使用 `start()` 启动进程

创建 `Process` 对象后，我们使用 `start()` 方法开始在一个单独的进程中运行函数。操作系统启动一个新的进程并在其中运行该函数。

让我们继续前面的示例：

```
if __name__ == "__main__":
process = multiprocessing.Process(target=worker, args=("Process-1",))
process.start()
print("Process started!")
```

以下是一个示例输出：

```
Process started!
Hello from Process-1!
```

子进程和主进程同时运行，因此输出顺序可能会有所不同。

我们使用 `if __name__ == "__main__":` 来确保进程创建代码不会在子进程中再次运行。

### 使用 `join()` 等待进程完成

一旦启动了进程，主进程将继续运行。如果我们想在子进程完成之前继续，我们使用 `join()`。

*示例*：

```
process = multiprocessing.Process(target=worker, args=("Process-1",))
process.start()
print("Waiting for process to finish...")
process.join()
print("Process finished. Exit code:", process.exitcode)
```

`join()` 会阻塞主进程，直到子进程完成。这在我们在退出或继续之前想要确保所有工作都已完成时很有用。

以下是一个常见的模式：

1.  创建 `Process` 对象。

2.  使用 `start()` 启动它们。

3.  可选地进行其他工作。

4.  使用 `join()` 等待每个进程。

5.  如果需要，收集结果。

### 使用类自定义进程

在某些情况下，我们可能想在类中组织进程逻辑。我们可以通过创建一个继承自 `multiprocessing.Process` 并重写 `run()` 方法的类来实现这一点。

*示例*：

```
import multiprocessing
class SquareProcess(multiprocessing.Process):
def __init__(self, number):
super().__init__()
self.number = number
def run(self):
result = self.number * self.number
print(f"Square of {self.number} is {result}")
if __name__ == "__main__":
p = SquareProcess(7)
p.start()
p.join()
```

这允许我们在进程对象中存储数据并保持相关逻辑在一起。

### 守护进程

守护进程在后台运行，当主进程结束时将自动停止。它不会干净地完成——它将被立即停止。

要在启动之前将进程标记为守护进程，请设置 `daemon=True`。

*示例*：

```
import time
def background_task():
while True:
print("Background task is running...")
time.sleep(1)
if __name__ == "__main__":
p = multiprocessing.Process(target=background_task)
p.daemon = True
p.start()
time.sleep(3)
print("Main process exiting...")
```

在这里，后台任务运行三秒钟然后停止。守护进程对于像日志记录或清理这样的任务很有用，我们不需要等待它们完成。

守护进程不能被加入。当主进程退出时，它们将被立即停止。



### 检查进程信息

我们还可以使用`multiprocessing`模块中的这些函数来检查正在运行的进程：

*   `current_process()`: 提供当前进程的详细信息

*   `parent_process()`: 告诉哪个进程启动了这个进程

*   `active_children()`: 列出仍在运行的子进程

*   **示例**:

```
def info_task():
current = multiprocessing.current_process()
parent = multiprocessing.parent_process()
print(f"进程 {current.name} (PID {current.pid}) 由 {parent.name if parent else 'None'} (PID {parent.pid if parent else 'N/A'}) 启动")
if __name__ == "__main__":
p = multiprocessing.Process(target=info_task, name="InfoProcess")
p.start()
p.join()
```

这有助于在处理多个进程时进行调试和记录。

## 进程间通信 (IPC) 和数据共享

多进程和多线程之间的一个关键区别是内存的处理方式。线程共享一个公共的内存空间；进程则不共享。Python 中的每个进程都有自己的内存，这意味着默认情况下，进程不能直接访问彼此的变量或数据。这种分离是有用的——它避免了多种类型的错误，并使程序更加可靠——但也意味着进程间的协调需要一些额外的工具。

当需要协调任务或进程间交换数据时，我们依赖于进程间通信 (IPC) 机制。Python 的`multiprocessing`模块包括几种在进程边界之间共享数据和同步行为的方法。

### 为什么进程不共享内存

与线程不同，线程生活在同一个进程内部并共享相同的内存空间，进程是隔离的。操作系统为每个进程分配了自己的内存区域。

这种隔离有几个影响：

*   **隔离和稳定性**：由于进程不共享内存，一个进程的崩溃不太可能影响另一个进程。这使程序更加稳定和安全，因为一个进程不能读取或覆盖另一个进程的内存。

*   **没有共享变量**：在其中一个进程中创建的任何变量只存在于该进程中。如果一个进程设置了一个全局变量，该更改对其父进程或兄弟进程不可见。这与线程不同，在同一个进程中的所有线程都共享全局变量。

*   **需要显式通信**：由于内存不共享，进程间的协调需要明确的通信。这通过管道、队列和共享内存构造等机制来完成。虽然这可能看起来像更多的工作，但它防止了许多由意外的内存访问或修改引起的错误。

简而言之，内存隔离意味着为了换取更高的安全性和控制性而放弃共享内存的便利性。当需要共享时，Python 为我们提供了几个定义良好的工具来实现这一点。

### 使用 **multiprocessing.Value** 和 `multiprocessing.Array` 进行共享内存

有时需要在进程之间共享简单的值，如单个整数或小数字符串。为此，`multiprocessing`提供了共享内存对象：`Value`和`Array`。

*   **Value** 用于在进程之间共享单个数据——例如整数或浮点数。内部，这分配了一块共享内存，并用一个默认使用锁来确保访问安全的同步对象包装它。

*   **Array** 用于在进程之间共享数据序列——例如数字列表。像`Value`一样，它将数据存储在多个进程可以访问和修改的共享内存块中。

两者都由底层的`ctypes`支持，并且仅限于原始类型（例如有符号整数或浮点数）。

#### **示例**：使用 **Value** 来共享计数器

```
from multiprocessing import Value, Process
