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

要在 Python 中使用多进程，我们首先需要了解如何创建和运行进程。Python 的`multiprocessing`模块提供了一个`Process`类，我们可以使用它来启动新的进程。这个类有一个与`threading`模块类似的接口，这使得在需要时从线程切换到进程变得更容易。

### `multiprocessing.Process` 类

我们可以使用`Process`类来创建和管理单个进程。为此，我们创建一个`Process`对象，给它一个要运行的函数，然后启动它。

创建`Process`时，我们通常提供以下内容：

*   `target`：新进程应运行的函数
*   `args`：传递给该函数的值元组
*   `kwargs`：传递给函数的关键字参数字典
*   `name`（可选）：进程的名称（在日志中很有用）
*   `daemon`（可选）：一个布尔值，指示此进程是否应为守护进程

就像线程一样，进程只有在调用`start()`方法后才会运行。

以下是一个基本示例：

```python
import multiprocessing
def worker(name):
    print(f"Hello from {name}!")
process = multiprocessing.Process(target=worker, args=("Process-1",))
print("Created process:", process)
```

在这个阶段，进程已经创建，但尚未运行。

### 使用 `start()` 启动进程

创建`Process`对象后，我们使用`start()`方法开始在一个单独的进程中运行函数。操作系统启动一个新的进程并在其中运行该函数。

让我们继续前面的示例：

```python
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

我们使用`if __name__ == "__main__":`来确保进程创建代码不会在子进程中再次运行。

### 使用 `join()` 等待进程完成

一旦启动了进程，主进程将继续运行。如果我们想在子进程完成之前继续，我们使用`join()`。

*示例*：

```python
process = multiprocessing.Process(target=worker, args=("Process-1",))
process.start()
print("Waiting for process to finish...")
process.join()
print("Process finished. Exit code:", process.exitcode)
```

`join()`会阻塞主进程，直到子进程完成。这在我们在退出或继续之前想要确保所有工作都已完成时很有用。

以下是一个常见的模式：

1.  创建`Process`对象。
2.  使用`start()`启动它们。
3.  可选地进行其他工作。
4.  使用`join()`等待每个进程。
5.  如果需要，收集结果。

### 使用类自定义进程

在某些情况下，我们可能想在类中组织进程逻辑。我们可以通过创建一个继承自`multiprocessing.Process`并重写`run()`方法的类来实现这一点。

*示例*：

```python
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

要在启动之前将进程标记为守护进程，请设置`daemon=True`。

*示例*：

```python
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

**示例**:

```python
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

### 使用 `multiprocessing.Value` 和 `multiprocessing.Array` 进行共享内存

有时需要在进程之间共享简单的值，如单个整数或小数字符串。为此，`multiprocessing`提供了共享内存对象：`Value`和`Array`。

*   `Value`用于在进程之间共享单个数据——例如整数或浮点数。内部，这分配了一块共享内存，并用一个默认使用锁来确保访问安全的同步对象包装它。
*   `Array`用于在进程之间共享数据序列——例如数字列表。像`Value`一样，它将数据存储在多个进程可以访问和修改的共享内存块中。

两者都由底层的`ctypes`支持，并且仅限于原始类型（例如有符号整数或浮点数）。

#### **示例**：使用 `Value` 来共享计数器

```python
from multiprocessing import Value, Process

# 创建一个共享整数，初始值 0
counter = Value('i', 0)
def increment(shared_counter):
    with shared_counter.get_lock():    # 获取锁以安全更新
        shared_counter.value += 1
if __name__ == "__main__":
    # 创建多个进程来增加计数器
    processes = [Process(target=increment, args=(counter,)) for _ in range(5)]
    for p in processes: p.start()
    for p in processes: p.join()
    print("最终计数器值：", counter.value)
```

在这个例子中，五个进程各自增加一个共享计数器。`Value`附带的锁确保更新不会同时发生，这会导致结果不正确。如果没有锁，由于竞争条件，进程可能会覆盖彼此的更新。

#### **示例**：使用 `Array` 来共享数字列表

```python
from multiprocessing import Array, Process

# 创建一个共享整数数组，初始值全部为零
shared_arr = Array('i', 5)
def fill_array(arr):
    for i in range(len(arr)):
        arr[i] = i * 2
if __name__ == "__main__":
    p = Process(target=fill_array, args=(shared_arr,))
    p.start()
    p.join()
    print("共享数组内容：", shared_arr[:])
```

在这种情况下，子进程用值填充数组。子进程完成后，父进程打印更新后的值。就像`Value`一样，`Array`在使用时也有一个内置的锁，以确保在多个进程使用时安全访问。

这些共享内存对象是高效且轻量级的。然而，它们仅适用于简单数据类型。对于更复杂的数据（如字典或任意 Python 对象的列表），我们使用不同的工具，如管理器。

### 使用管道 (`multiprocessing.Pipe`) 进行消息传递

进程交换信息的另一种方式是通过消息传递。**管道**是一个简单的通信通道，连接两个进程。一个进程将数据写入管道的一端，另一个进程从另一端读取它。

调用`Pipe()`返回两个连接对象，每个管道一端一个。默认情况下，两端都可以发送和接收。Python 使用序列化（pickling）通过管道发送 Python 对象，因此数据必须是可序列化的。

#### **示例**：从子进程向父进程发送消息

```python
from multiprocessing import Process, Pipe
def worker(pipe_conn):
    msg = "Hello from child"
    pipe_conn.send(msg)
    pipe_conn.close()
if __name__ == "__main__":
    parent_conn, child_conn = Pipe()
    p = Process(target=worker, args=(child_conn,))
    p.start()
    received = parent_conn.recv()
    print("父进程接收到的消息：", received)
    p.join()
```

在这个例子中，子进程向父进程发送一个字符串。父进程通过管道的另一端接收消息。管道是当两个进程需要直接通信时的好选择。然而，对于更复杂的通信模式，如多对一或一对多，队列更加灵活。

# 使用队列 (`multiprocessing.Queue` 和 `multiprocessing.SimpleQueue`) 进行消息传递

队列是一个先进先出（FIFO）数据结构，可以安全地在多个进程之间共享。`multiprocessing.Queue`类似于`threading`模块中的`queue.Queue`，但它是为进程间通信设计的。

队列支持多个生产者和消费者。放入队列的对象会被序列化并发送到其他进程。

## 示例：多个进程向共享队列发送结果

```python
from multiprocessing import Process, Queue
def worker(number, output_queue):
    output_queue.put(number * 2)
if __name__ == "__main__":
    numbers = [1, 2, 3, 4, 5]
    queue = Queue()
    processes = []
    for n in numbers:
        p = Process(target=worker, args=(n, queue))
        processes.append(p)
        p.start()
    results = []
    for _ in numbers:
        result = queue.get()
        results.append(result)
    for p in processes:
        p.join()
    results.sort()
    print("Results:", results)
```

在这段代码中，每个工作进程都将其结果放入队列。主进程收集这些结果。由于队列是共享的，进程可以通过这种方式安全地通信，并且程序避免了直接共享内存。

还有一个`multiprocessing.SimpleQueue`，它提供了一个更简单、更轻量级的队列版本。它不支持任务跟踪，但在不需要额外功能的情况下可以稍微快一些。

关于队列的一个注意事项：如果一个进程在其队列数据完全发送之前结束，数据可能会丢失。良好的做法是连接所有进程，并在需要时调用`queue.close()`和`queue.join_thread()`来确保一切都被正确刷新。

一般来说：
- 使用管道进行双向或一对一通信。
- 使用队列进行多个发送者或接收者。

# 共享对象的 Manager

当我们需要跨进程共享更复杂的数据结构，如字典、列表或自定义 Python 对象时，`multiprocessing.Manager`提供了一个更高级的解决方案。

Manager 启动一个服务器进程，该进程持有实际共享对象。其他进程可以通过代理访问和修改这些对象。这使得跨进程共享数据变得容易，而无需手动管理通信或同步。

## 示例：使用 Manager 共享字典

```python
from multiprocessing import Manager, Process
def worker(shared_dict, key, value):
    shared_dict[key] = value
if __name__ == "__main__":
    manager = Manager()
    shared_dict = manager.dict()
    procs = []
    for i in range(3):
        p = Process(target=worker, args=(shared_dict, f"proc{i}", i*100))
        procs.append(p)
        p.start()
    for p in procs:
        p.join()
    print("Shared dict final state:", dict(shared_dict))
```

在这个例子中，三个工作进程各自向共享字典添加一个条目。Manager 使得所有进程似乎都在使用相同的对象，尽管它们位于不同的内存空间中。

Manager 还可以创建共享列表、`Value`和`Lock`对象等。这些在进程需要使用高级 Python 对象进行协调时特别有用。

基于 Manager 的共享对象既方便又使代码更容易编写，尤其是在原型设计或小规模使用时。然而，它们可能比使用原始共享内存或队列慢，因为所有操作都涉及代理通信和序列化。

Manager 通常用于实际项目。例如，`pytest-xdist`插件使用它们在测试工作进程之间共享状态。

# 任务分配的进程池

当我们有许多独立的任务要运行时，为每个任务启动一个单独的进程可能既低效又难以管理。例如，如果需要将相同的函数应用于成千上万的项目，创建成千上万的`Process`对象既浪费又慢。这就是进程池的作用。

进程池是一组启动一次并重复用于运行多个任务的工人进程。这个想法与线程池类似：我们不是每次都启动一个新的进程，而是保持一定数量的工人进程运行，并将任务按需分配给它们。

Python 提供了两种主要的方式来使用进程池：
- `multiprocessing.Pool`
- `concurrent.futures.ProcessPoolExecutor`

两者都允许使用多个进程并行运行任务，但它们在语法和行为上略有不同。我们将探讨两者。

## `multiprocessing.Pool` 简介

`multiprocessing.Pool`类为我们提供了一种方便的方式来管理一组工作进程并将任务分配给它们。我们不需要手动管理每个`Process`，我们可以将任务交给池，然后它将它们分配给可用的工人。

以下是使用池的一些好处：
- 我们定义要使用多少个工作进程。
- 池自动将任务分配给可用的工人。
- 它提供了`map()`、`apply()`及其异步版本的方法。
- 它支持上下文管理（使用`with`），这有助于干净地关闭池。

### 示例：使用 `pool.map()` 并行计算平方

```python
from multiprocessing import Pool
def square(x):
    return x * x
if __name__ == "__main__":
    data = [1, 2, 3, 4, 5]
    with Pool(processes=3) as pool:
        results = pool.map(square, data)
    print("Squares:", results)
```

输出：

```
Squares: [1, 4, 9, 16, 25]
```

在这里，我们创建了一个包含三个工作进程的池。`map()`函数负责将数据拆分到工人中。每个进程在其数据的一部分上运行`square(x)`，最终列表包含结果，顺序与输入相同。

内部，`Pool`使用队列将任务发送到工人并收集结果。所有通信都由我们处理。唯一的要求是传递给池的数据和函数必须是可序列化的。

## 向池提交任务：`apply_async()` 和 `map_async()`

`map()`和`apply()`方法是阻塞的——它们在移动到下一步之前等待结果。如果我们想在池处理任务的同时继续做其他工作，我们可以使用它们的异步版本：`apply_async()`和`map_async()`。

这些返回一个`AsyncResult`对象，它充当结果的占位符。一旦结果准备好，我们可以调用`.get()`来检索它。可以提供可选的回调函数来处理到达的结果。

### `apply_async(func, args=(), kwds={}, callback=None, error_callback=None)`

这向池提交单个任务。它立即返回一个`AsyncResult`对象。当结果准备好时，我们可以使用`.get()`来获取它。可以提供回调来处理结果，错误回调可以处理在工人中引发的异常。

### `map_async(func, iterable, chunksize=None, callback=None, error_callback=None)`

这提交一批任务，就像`map()`一样，但立即返回。结果将通过返回的`AsyncResult`可用。

### 示例：使用 `apply_async()` 和 `map_async()`

```python
from multiprocessing import Pool
import time
def heavy_computation(x):
    time.sleep(1)
    return x * x
if __name__ == "__main__":
    pool = Pool(processes=2)
    result1 = pool.apply_async(heavy_computation, args=(10,))
    result2 = pool.apply_async(heavy_computation, args=(5,))
    print("主进程中执行其他工作...")
    output1 = result1.get()
    output2 = result2.get()
    print("结果：", output1, output2)
    async_res = pool.map_async(heavy_computation, range(4))
    results = async_res.get()
    print("Map 结果：", results)
    pool.close()
    pool.join()
```

输出：

```
主进程中执行其他工作...
结果： 100 25
Map 结果： [0, 1, 4, 9]
```

池在后台运行任务。主进程可以在池忙碌时继续执行其他工作。

为了避免问题，重要的是调用`close()`来停止接受新任务，并调用`join()`来等待正在运行的任务完成，然后再退出。

## `concurrent.futures.ProcessPoolExecutor`: 一种现代替代方案

`concurrent.futures`模块提供了一个用于异步执行的高级 API。它包括`ThreadPoolExecutor`和`ProcessPoolExecutor`，它们具有相同的接口。这使得通过更改一行代码就可以轻松地在线程和进程之间切换。

以下是`ProcessPoolExecutor`的优点：
- 它使用`submit()`和`map()`，就像`ThreadPoolExecutor`一样。
- 它返回`Future`对象而不是`AsyncResult`。这些对象具有`.result()`和`.exception()`等方法。
- 它可以用作上下文管理器，以确保适当的清理。

### 示例：使用 `ProcessPoolExecutor` 计算平方

```python
from concurrent.futures import ProcessPoolExecutor, as_completed
def f(x):
    return x * x
if __name__ == "__main__":
    data = [3, 5, 7, 9]
    with ProcessPoolExecutor(max_workers=3) as executor:
        futures = [executor.submit(f, num) for num in data]
        for fut in as_completed(futures):
            result = fut.result()
            print("Got result:", result)
        results_in_order = [fut.result() for fut in futures]
        print("Results in order:", results_in_order)
```

输出（第一个循环的顺序可能不同）：

```
Got result: 9
Got result: 25
Got result: 49
Got result: 81
Results in order: [9, 25, 49, 81]
```

此示例展示了两种收集结果的方式：在完成时收集或按提交的原始顺序收集。`as_completed()`在结果在不同时间到达时非常有用。

我们还可以使用`executor.map()`来简化操作：

```python
with ProcessPoolExecutor(max_workers=3) as executor:
    results = list(executor.map(f, data))
    print("Results:", results)
```

这就像`pool.map()`一样工作——它按输入的相同顺序返回结果。

在许多现代 Python 项目中，`ProcessPoolExecutor`是首选的多进程方法，因为它的接口清晰、一致且易于使用。

## 在池中处理结果和异常

当任务引发异常时，我们需要正确处理它们。每个 API 都提供了捕获或检查错误的方法：
- 使用`multiprocessing.Pool`，在`AsyncResult`上调用`.get()`将重新引发异常。`apply_async()`方法可以接受一个`error_callback`来在单独的函数中处理错误。
- 使用`ProcessPoolExecutor`，在`Future`上调用`.result()`将引发在工作者中发生的任何异常。我们还可以调用`.exception()`来检查错误而不引发它们。

### 示例：处理工作者函数中的异常

```python
def worker(x):
    if x == 5:
        raise ValueError("Bad value!")
    return x * 2
if __name__ == "__main__":
    with ProcessPoolExecutor(max_workers=2) as executor:
        futures = [executor.submit(worker, i) for i in [3, 5, 7]]
        for fut in futures:
            try:
                res = fut.result()
            except Exception as e:
                print("A task raised an exception:", e)
            else:
                print("Result:", res)
```

以下是输出：

```
Result: 6
A task raised an exception: Bad value!
Result: 14
```

这确保了如果某个任务失败，程序不会崩溃。

## 比较池和执行器与线程

`ProcessPoolExecutor` API 几乎与`ThreadPoolExecutor`相同。这是有意为之。它允许开发人员在性能需求变化时从线程切换到进程。

关键区别在于内存：
- 线程共享内存。它们可以轻松地读取和写入共享数据，但这也带来了风险。
- 进程不共享内存。任何共享状态都必须通过队列、管道或管理器显式传递。

这种差异意味着从线程切换到进程可能需要更改处理共享数据的方式。例如，如果线程版本更新全局变量，进程版本将不会看到这些更新，除非使用共享对象。

一些现实世界的系统结合了线程和进程。例如，一个系统可能使用进程来分散 CPU 重的任务到核心，并使用线程来处理 I/O 或内部协调。然而，同时管理两者会增加复杂性，并且通常仅在收益明显时才这样做。

## 进程启动方法：选择正确的方法

当使用 Python 的 `multiprocessing` 模块创建新进程时，操作系统可以使用不同的方式来启动该进程。这些方式被称为 `启动方法`，每种方法都有不同的行为和权衡。

Python 支持三种启动方法：

*   `spawn`
*   `fork`
*   `forkserver`

默认方法取决于操作系统。例如，Windows 总是使用 `spawn`。在 Linux 上，默认是 `fork`。在 macOS 上，Python 以前默认使用 `fork`，但自 Python 3.8 以后改为 `spawn`。

了解这些启动方法的工作原理有助于我们编写在跨平台上表现正确且运行一致的代码。

### 启动方法的解释：`spawn`、`fork`、`forkserver`

让我们更详细地看看每种方法。

#### `spawn`

*   *做什么*：启动一个全新的 Python 解释器进程。新进程除了显式传递的内容外，不继承任何内容。
*   *如何工作*：子进程导入主模块并运行目标函数。
*   *平台可用性*：在所有平台上都可用。它是 Windows 和 macOS（从 Python 3.8 开始）上的默认方法。
*   *优点*：
    *   更可预测，因为子进程从头开始
    *   当父进程已经创建了线程或使用了系统资源时更安全
*   *缺点*：
    *   启动速度较慢，因为它再次导入了一切
    *   要求所有创建进程的代码都位于 `if __name__ == "__main__"` 块内

#### `fork`

*   *做什么*：创建父进程的精确副本
*   *如何工作*：使用 Unix 基础系统上的 `fork()` 系统调用
*   *平台可用性*：仅适用于 Unix（Linux、较老的 macOS）
*   *优点*：
    *   启动速度非常快。
    *   子进程可以访问父进程的内存，这对于想要共享只读数据（如大型数据集）非常有用。
*   *缺点*：
    *   如果父进程有线程，则不安全。线程相关的锁和状态被复制，这可能导致死锁或不可预测的行为。
    *   苹果现在限制了在 forked 子进程中可以执行的操作，除非使用 `exec()` 调用，这就是为什么 Python 将 macOS 上的默认值更改为 `spawn`。

#### `forkserver`

*   *做什么*：当程序第一次设置启动方法时启动一个特殊的服务器进程。之后，服务器按需创建新进程。
*   *如何工作*：第一次需要时，启动一个单线程的 fork 服务器。当需要新进程时，由服务器（而不是主程序）创建它们。
*   *平台可用性*：仅适用于 Unix。
*   *优点*：
    *   避免了 `fork` 的线程安全问题
    *   对于许多进程来说，比 `spawn` 略快，因为服务器已经运行
*   *缺点*：
    *   略微复杂，并且比 `fork` 有更多的开销
    *   在 Windows 上不可用

以下是一个总结：

| 方法 | 可用平台 | 继承内存 | 启动全新 | 线程安全 | 默认平台 |
| --- | --- | --- | --- | --- | --- |
| `spawn` | 所有 | 否 | 是 | 是 | Windows、macOS |
| `fork` | Unix | 是 | 否 | 否 | Linux |
| `forkserver` | Unix | 否 | 是 | 是 | 无（可选） |

### 何时使用每种启动方法和平台依赖性

每个平台都有自己的默认行为：

*   *Windows*：只有 `spawn` 可用。所有进程都是从零开始。
*   *Linux*：默认为 `fork`，它启动速度快，适用于许多情况。但使用线程或库时需要小心，因为 fork 后可能不安全。
*   *macOS*：Python 在版本 3.8 中将默认值更改为 `spawn`，因为系统级别的限制使得 `fork` 对于 GUI 应用程序和其他系统调用不可靠。

#### 选择 `spawn` 的时候

*   如果需要编写在 Windows 上运行的代码
*   如果程序在启动子进程之前使用线程
*   如果在使用 `fork` 时出现意外行为，例如崩溃或死锁
*   如果使用在 `fork` 之后表现不佳的库（例如，GUI 框架、日志记录或使用线程的 C 扩展库）

缺点是 `spawn` 比较慢，并且要求传递给子进程的每个对象和函数都必须是可序列化的。

#### 选择 `fork` 的时候

*   当在 Unix 上运行且性能至关重要时
*   当程序简单且在 `fork` 之前不使用线程或其他复杂状态时
*   当目标是与子进程共享大量只读数据以节省内存时

请注意，如果主程序在 `fork` 之前启动线程或使用期望干净状态的库，则不要使用 `fork`。

#### 选择 `forkserver` 的时候

*   当线程安全很重要且速度比 `spawn` 更重要时
*   当需要在 Unix 上快速启动许多短暂进程时
*   当想要 `spawn` 的好处（干净状态）而不需要其全部启动成本时

这是一个很好的选择，当程序需要避免 `fork` 的问题，但仍然比 `spawn` 获得一些性能优势时。

### 在代码中设置启动方法

我们可以在程序开始时显式设置启动方法。这提供了完全的控制，并使代码在不同平台上保持一致：

```python
import multiprocessing
if __name__ == "__main__":
    multiprocessing.set_start_method('spawn')
```

必须在创建任何子进程之前设置此方法。它在每个程序运行中只工作一次，因此应将其放置在脚本的顶部并在 `__main__` 块内。

以下是检查当前正在使用的方法的示例：

```python
import multiprocessing
print(multiprocessing.get_start_method())
```

以下是即使它已经被设置也可以更改它的示例：

```python
multiprocessing.set_start_method('fork', force=True)
```

除了更改全局设置之外，还可以创建一个具有特定启动方法的上下文：

```python
ctx = multiprocessing.get_context('forkserver')
p = ctx.Process(target=some_function)
p.start()
p.join()
```

这允许我们只为程序的某些部分选择启动方法。

当使用 `concurrent.futures.ProcessPoolExecutor` 时，我们还可以传递一个启动方法上下文：

```python
from concurrent.futures import ProcessPoolExecutor
import multiprocessing
if __name__ == "__main__":
    ctx = multiprocessing.get_context('spawn')
    with ProcessPoolExecutor(max_workers=4, mp_context=ctx) as executor:
        ...
```

这使得程序的行为更加可预测，并有助于避免难以追踪的故障。

## 进程间的同步

尽管进程在单独的内存空间中运行，但在某些情况下仍然需要协调。例如，如果有多个进程写入同一文件或更新共享数据（如计数器或队列），我们希望避免干扰。这就是 `同步` 发挥作用的地方。

Python 的 `multiprocessing` 模块提供了几个同步工具。这些工具跨进程工作，就像 `threading` 模块中的工具跨线程工作一样。关键区别在于，这些工具是为跨隔离进程设计的，通常在底层使用操作系统资源。

可用的工具包括

*   锁
*   RLock
*   信号量
*   事件
*   条件
*   障碍

每个都适用于不同类型的协调问题。

### 多进程中使用同步原语的需求

以下是我们在多进程中使用同步的主要原因：

*   *控制对共享资源的访问*：如果有多个进程写入同一文件、数据库或共享内存，我们需要确保它们不会同时进行。
*   *协调进程执行*：某些进程可能需要在其他进程完成部分工作后才能继续。例如，一个进程可能等待另一个进程创建文件或完成数据处理。
*   *管理依赖关系*：在进程管道中，一个进程可能需要等待其他进程达到某个阶段才能继续。

尽管进程默认不共享内存，但同步对象本身是设计为可共享的。例如，一个 `Lock` 可以传递给多个进程，以便它们都使用相同的锁对象。

### 同步原语的概述和使用

让我们逐一了解 `multiprocessing` 提供的每个同步工具。

#### 锁和 RLock (`multiprocessing.Lock`, `multiprocessing.RLock`)

*   *目的*：允许一次只有一个进程运行特定的代码段。
*   *行为*：当一个进程获取锁时，其他尝试获取锁的进程将等待直到它被释放。
*   *RLock*：一个可重入锁，可以被同一个进程多次获取。

##### 示例：保护共享计数器

```python
lock = multiprocessing.Lock()
shared_val = multiprocessing.Value('i', 0)
def safe_increment(val, lock):
    with lock:
        val.value += 1
```

在这里，锁确保一次只有一个进程更新计数器。这防止了两个进程同时读取和更新值的竞争条件。

重要

始终在使用后释放锁。使用 `with lock:` 是最安全的方式，因为它即使在发生错误的情况下也会自动释放锁。

#### 信号量 (`multiprocessing.Semaphore`, `multiprocessing.BoundedSemaphore`)

*   *目的*：限制同时访问资源的进程数量。
*   *行为*：信号量有一个计数器。每次调用 `acquire()` 都会减少计数器，而 `release()` 会增加它。

例如，如果只有三个进程被允许访问数据库，则信号量以值 3 初始化。如果所有三个都在使用中，则下一个 `acquire()` 将会阻塞，直到另一个进程释放一个。

`BoundedSemaphore` 与此类似，但如果计数器超过初始值，则会引发错误。这有助于检测编程错误，其中 `release()` 被调用次数过多。

#### 事件 (`multiprocessing.Event`)

*   *目的*：让一个进程向其他进程发出信号以继续。
*   *行为*：事件最初处于“未设置”状态。其他进程可以调用 `wait()` 以暂停，直到它被设置。一个进程调用 `set()` 来触发事件并取消阻塞其他进程。

##### 示例：同时启动所有工作者

```python
event = multiprocessing.Event()
def worker(event):
    print("Worker waiting...")
    event.wait()
    print("Worker started!")
if __name__ == "__main__":
    processes = [multiprocessing.Process(target=worker, args=(event,)) for _ in range(3)]
    for p in processes: p.start()
    time.sleep(2)
    print("Starting all workers...")
    event.set()
    for p in processes: p.join()
```

在这里，所有工作者都在事件被设置之前等待，然后开始执行他们的工作。这是一种简单的方式来协调同时启动。

注意

事件是二进制的——它们要么被设置，要么没有被设置。它们不携带任何数据。

#### 条件 (`multiprocessing.Condition`)

*   *目的*：等待比“开始”或“停止”更复杂的情况。
*   *行为*：条件与锁相关联。进程可以等待某些条件为真，而其他进程可以在它们准备好继续时通知它们。

条件允许比事件更精细的控制，特别是当我们想要在继续之前等待某个状态为真时。

##### 示例：当队列非空时向消费者发送信号

```python
from multiprocessing import Condition, Value
condition = Condition()
shared_data_ready = Value('b', False)
def producer(cond, flag):
    time.sleep(1)
    with cond:
        flag.value = True
        cond.notify()
def consumer(cond, flag):
    with cond:
        cond.wait_for(lambda: flag.value)
    print("消费者收到信号")
if __name__ == "__main__":
    p1 = multiprocessing.Process(target=producer, args=(condition, shared_data_ready))
    p2 = multiprocessing.Process(target=consumer, args=(condition, shared_data_ready))
    p1.start()
    p2.start()
    p1.join()
    p2.join()
```

在这里，消费者等待一个条件变为真（由生产者设置的标志）并且只有在那时才会被解除阻塞。

重要

始终使用 `with` 语句在使用 `Condition` 时安全地获取和释放锁。

#### 障碍 (`multiprocessing.Barrier`)

*   *目的*：使一组进程等待直到它们都达到相同的位置。
*   *行为*：障碍物使用一个计数初始化。每个进程调用它上的 `wait()`。当最后一个进程到达时，它们都会被释放。

##### 示例：同步三个进程

```python
from multiprocessing import Barrier
barrier = Barrier(3)
def wait_at_barrier(b):
    print("在障碍处等待")
    b.wait()
    print("通过了障碍")
if __name__ == "__main__":
    procs = [multiprocessing.Process(target=wait_at_barrier, args=(barrier,)) for _ in range(3)]
    for p in procs: p.start()
    for p in procs: p.join()
```

一旦所有三个进程达到障碍，它们将一起被释放。

注意

如果在等待障碍时某个进程崩溃或超时，其他进程将引发 `BrokenBarrierError`。

### 实际应用：使用 Manager 的共享锁

有时，我们使用 Manager 创建锁和其他同步对象，以便即使不是通过 `fork()` 创建，也可以在进程之间共享。

#### 示例：锁定对共享字典的访问

```python
manager = multiprocessing.Manager()
shared_dict = manager.dict()
shared_lock = manager.Lock()
def update_dict(lock, d, key, value):
    with lock:
        d[key] = value
```

这种方法用于像 `pytest-xdist` 这样的工具中，以安全地协调并行运行测试的 worker 进程之间的共享状态。

### 使用上下文管理器与同步原语

`multiprocessing` 中的所有同步原语都可以用作上下文管理器。这是使用它们的推荐方式，因为它确保它们总是在发生异常时释放。

**示例**：

```python
with lock:
    # 临界区
    ...
with semaphore:
    # 受限访问区
    ...
with condition:
    # 检查并等待
    ...
```

使用 `with` 使代码更容易阅读且更安全。

### 共享状态与消息传递

在多进程使用中，通常最好完全避免共享状态。相反，传递消息（例如，使用队列或管道）更容易推理，并导致更少的错误。

尽管如此，在某些情况下，共享状态是有用或必要的。例如

*   一个共享计数器或标志
*   应该为了性能原因共享的只读数据结构
*   多个进程更新共享的日志或字典

在这些情况下，上述同步工具帮助我们安全地管理访问。

## 结论

Python 的`multiprocessing`模块为我们提供了一种在多个 CPU 核心上真正并行运行代码的方法。与受全局解释器锁（`GIL`）限制的线程不同，每个进程都在自己的 Python 解释器和内存空间中运行。这使我们能够充分利用多核系统进行 CPU 密集型任务，如数据处理、计算或模拟。当任务独立且可以跨核心分割以提高执行速度时，多进程特别有用。

在本章中，我们介绍了使用`Process`类创建和管理进程的基本知识。我们探讨了如何使用共享内存（`Value`、`Array`）、管道、队列和管理器对象来共享数据。我们研究了同步工具，如`Lock`、`Semaphore`、`Event`、`Condition`和`Barrier`及其使用场景。我们还考察了进程池（`Pool`、`ProcessPoolExecutor`）如何有效地分配任务到工作者，以及如何处理结果和异常。最后，我们讨论了不同的进程启动方法——`spawn`、`fork`和`forkserver`——以及如何根据平台和程序需求选择正确的方法。

多进程最适合 CPU 密集型工作。对于 I/O 密集型任务，线程或异步代码通常更适合。在某些项目中，结合不同的并发模型是有意义的——例如，使用进程来并行化 CPU 任务，使用线程来处理网络或文件 I/O。正确的选择取决于手头的任务。在下一章中，我们将探索`asyncio`，Python 的异步编程库，并了解它在不同场景下与多进程和线程的比较。