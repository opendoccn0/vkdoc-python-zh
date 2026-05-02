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

```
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

### 使用队列 (`multiprocessing.Queue` 和 `multiprocessing.SimpleQueue`) 进行消息传递

**队列**是一个先进先出（FIFO）数据结构，可以安全地在多个进程之间共享。`multiprocessing.Queue`类似于`threading`模块中的`queue.Queue`，但它是为进程间通信设计的。

队列支持多个生产者和消费者。放入队列的对象会被序列化并发送到其他进程。




#### 示例：多个进程向共享队列发送结果

```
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

还有一个 `multiprocessing.SimpleQueue`，它提供了一个更简单、更轻量级的队列版本。它不支持任务跟踪，但在不需要额外功能的情况下可以稍微快一些。

关于队列的一个注意事项：如果一个进程在其队列数据完全发送之前结束，数据可能会丢失。良好的做法是连接所有进程，并在需要时调用 `queue.close()` 和 `queue.join_thread()` 来确保一切都被正确刷新。

一般来说

*   使用管道进行双向或一对一通信。

*   使用队列进行多个发送者或接收者。

### 共享对象的 Manager

当我们需要跨进程共享更复杂的数据结构，如字典、列表或自定义 Python 对象时，`multiprocessing.Manager` 提供了一个更高级的解决方案。

Manager 启动一个服务器进程，该进程持有实际共享对象。其他进程可以通过代理访问和修改这些对象。这使得跨进程共享数据变得容易，而无需手动管理通信或同步。

#### 示例：使用 Manager 共享字典

```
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

Manager 还可以创建共享列表、`Value` 和 `Lock` 对象等。这些在进程需要使用高级 Python 对象进行协调时特别有用。

基于 Manager 的共享对象既方便又使代码更容易编写，尤其是在原型设计或小规模使用时。然而，它们可能比使用原始共享内存或队列慢，因为所有操作都涉及代理通信和序列化。

Manager 通常用于实际项目。例如，`pytest-xdist` 插件使用它们在测试工作进程之间共享状态。

## 任务分配的进程池

当我们有许多独立的任务要运行时，为每个任务启动一个单独的进程可能既低效又难以管理。例如，如果需要将相同的函数应用于成千上万的项目，创建成千上万的 `Process` 对象既浪费又慢。这就是进程池的作用。

进程池是一组启动一次并重复用于运行多个任务的工人进程。这个想法与线程池类似：我们不是每次都启动一个新的进程，而是保持一定数量的工人进程运行，并将任务按需分配给它们。

Python 提供了两种主要的方式来使用进程池：

*   `multiprocessing.Pool`

*   `concurrent.futures.ProcessPoolExecutor`

两者都允许使用多个进程并行运行任务，但它们在语法和行为上略有不同。我们将探讨两者。

### **multiprocessing.Pool** 简介

`multiprocessing.Pool` 类为我们提供了一种方便的方式来管理一组工作进程并将任务分配给它们。我们不需要手动管理每个 `Process`，我们可以将任务交给池，然后它将它们分配给可用的工人。

以下是使用池的一些好处：

*   我们定义要使用多少个工作进程。

*   池自动将任务分配给可用的工人。

*   它提供了 `map()`、`apply()` 及其异步版本的方法。

*   它支持上下文管理（使用 `with`），这有助于干净地关闭池。

#### 示例：使用 **pool.map()** 并行计算平方

```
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

在这里，我们创建了一个包含三个工作进程的池。`map()` 函数负责将数据拆分到工人中。每个进程在其数据的一部分上运行 `square(x)`，最终列表包含结果，顺序与输入相同。

内部，`Pool` 使用队列将任务发送到工人并收集结果。所有通信都由我们处理。唯一的要求是传递给池的数据和函数必须是可序列化的。

### 向池提交任务：`apply_async()` 和 **map_async**()

`map()` 和 `apply()` 方法是 **阻塞** 的——它们在移动到下一步之前等待结果。如果我们想在池处理任务的同时继续做其他工作，我们可以使用它们的异步版本：`apply_async()` 和 `map_async()`。

这些返回一个 `AsyncResult` 对象，它充当结果的占位符。一旦结果准备好，我们可以调用 `.get()` 来检索它。可以提供可选的回调函数来处理到达的结果。

#### `apply_async(func, args=(), kwds={}, callback=None, error_callback=None)`

这向池提交单个任务。它立即返回一个 `AsyncResult` 对象。当结果准备好时，我们可以使用 `.get()` 来获取它。可以提供回调来处理结果，错误回调可以处理在工人中引发的异常。

#### `map_async(func, iterable, chunksize=None, callback=None, error_callback=None)`

这提交一批任务，就像 `map()` 一样，但立即返回。结果将通过返回的 `AsyncResult` 可用。

#### 示例：使用 `apply_async()` 和 `map_async**`

```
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

为了避免问题，重要的是调用 `close()` 来停止接受新任务，并调用 `join()` 来等待正在运行的任务完成，然后再退出。



### `concurrent.futures.ProcessPoolExecutor`: 一种现代替代方案

`concurrent.futures` 模块提供了一个用于异步执行的高级 API。它包括 `ThreadPoolExecutor` 和 `ProcessPoolExecutor`，它们具有相同的接口。这使得通过更改一行代码就可以轻松地在线程和进程之间切换。

以下是 `ProcessPoolExecutor` 的优点：

*   它使用 `submit()` 和 `map()`，就像 `ThreadPoolExecutor` 一样。

*   它返回 `Future` 对象而不是 `AsyncResult`。这些对象具有 `.result()` 和 `.exception()` 等方法。

*   它可以用作上下文管理器，以确保适当的清理。

#### 示例：使用 `ProcessPoolExecutor` 计算平方

```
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

此示例展示了两种收集结果的方式：在完成时收集或按提交的原始顺序收集。`as_completed()` 在结果在不同时间到达时非常有用。

我们还可以使用 `executor.map()` 来简化操作：

```
with ProcessPoolExecutor(max_workers=3) as executor:
    results = list(executor.map(f, data))
    print("Results:", results)
```

这就像 `pool.map()` 一样工作——它按输入的相同顺序返回结果。

在许多现代 Python 项目中，`ProcessPoolExecutor` 是首选的多进程方法，因为它的接口清晰、一致且易于使用。

### 在池中处理结果和异常

当任务引发异常时，我们需要正确处理它们。每个 API 都提供了捕获或检查错误的方法：

*   使用 `multiprocessing.Pool`，在 `AsyncResult` 上调用 `.get()` 将重新引发异常。`apply_async()` 方法可以接受一个 `error_callback` 来在单独的函数中处理错误。

*   使用 `ProcessPoolExecutor`，在 `Future` 上调用 `.result()` 将引发在工作者中发生的任何异常。我们还可以调用 `.exception()` 来检查错误而不引发它们。

#### 示例：处理工作者函数中的异常

```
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

### 比较池和执行器与线程

`ProcessPoolExecutor` API 几乎与 `ThreadPoolExecutor` 相同。这是有意为之。它允许开发人员在性能需求变化时从线程切换到进程。

关键区别在于内存：

*   线程共享内存。它们可以轻松地读取和写入共享数据，但这也带来了风险。

*   进程不共享内存。任何共享状态都必须通过队列、管道或管理器显式传递。

这种差异意味着从线程切换到进程可能需要更改处理共享数据的方式。例如，如果线程版本更新全局变量，进程版本将不会看到这些更新，除非使用共享对象。

一些现实世界的系统结合了线程和进程。例如，一个系统可能使用进程来分散 CPU 重的任务到核心，并使用线程来处理 I/O 或内部协调。然而，同时管理两者会增加复杂性，并且通常仅在收益明显时才这样做。

## 进程启动方法：选择正确的方法

当使用 Python 的 `multiprocessing` 模块创建新进程时，操作系统可以使用不同的方式来启动该进程。这些方式被称为 **启动方法**，每种方法都有不同的行为和权衡。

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

```
import multiprocessing
if __name__ == "__main__":
multiprocessing.set_start_method('spawn')
```

必须在创建任何子进程之前设置此方法。它在每个程序运行中只工作一次，因此应将其放置在脚本的顶部并在 `__main__` 块内。

以下是检查当前正在使用的方法的示例：

```
import multiprocessing
print(multiprocessing.get_start_method())
```

以下是即使它已经被设置也可以更改它的示例：

```
multiprocessing.set_start_method('fork', force=True)
```

除了更改全局设置之外，还可以创建一个具有特定启动方法的上下文：

```
ctx = multiprocessing.get_context('forkserver')
p = ctx.Process(target=some_function)
p.start()
p.join()
```

这允许我们只为程序的某些部分选择启动方法。

当使用 `concurrent.futures.ProcessPoolExecutor` 时，我们还可以传递一个启动方法上下文：

```
from concurrent.futures import ProcessPoolExecutor
import multiprocessing
if __name__ == "__main__":
ctx = multiprocessing.get_context('spawn')
with ProcessPoolExecutor(max_workers=4, mp_context=ctx) as executor:
...
```

这使得程序的行为更加可预测，并有助于避免难以追踪的故障。

## 进程间的同步

尽管进程在单独的内存空间中运行，但在某些情况下仍然需要协调。例如，如果有多个进程写入同一文件或更新共享数据（如计数器或队列），我们希望避免干扰。这就是 **同步** 发挥作用的地方。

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

```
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

**BoundedSemaphore** 与此类似，但如果计数器超过初始值，则会引发错误。这有助于检测编程错误，其中 `release()` 被调用次数过多。

#### 事件 (`multiprocessing.Event`)

*   *目的*：让一个进程向其他进程发出信号以继续。

*   *行为*：事件最初处于“未设置”状态。其他进程可以调用 `wait()` 以暂停，直到它被设置。一个进程调用 `set()` 来触发事件并取消阻塞其他进程。

##### 示例：同时启动所有工作者

```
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

```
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

**重要**

始终使用`with`语句在使用`Condition`时安全地获取和释放锁。

#### 障碍 (`multiprocessing.Barrier`)

*   **目的**：使一组进程等待直到它们都达到相同的位置。

*   **行为**：障碍物使用一个计数初始化。每个进程调用它上的`wait()`。当最后一个进程到达时，它们都会被释放。

##### 示例：同步三个进程

```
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

**注意**

如果在等待障碍时某个进程崩溃或超时，其他进程将引发`BrokenBarrierError`。

### 实际应用：使用 Manager 的共享锁

有时，我们使用 Manager 创建锁和其他同步对象，以便即使不是通过`fork()`创建，也可以在进程之间共享。

#### 示例：锁定对共享字典的访问

```
manager = multiprocessing.Manager()
shared_dict = manager.dict()
shared_lock = manager.Lock()
def update_dict(lock, d, key, value):
    with lock:
        d[key] = value
```

这种方法用于像`pytest-xdist`这样的工具中，以安全地协调并行运行测试的 worker 进程之间的共享状态。

### 使用上下文管理器与同步原语

`multiprocessing`中的所有同步原语都可以用作上下文管理器。这是使用它们的推荐方式，因为它确保它们总是在发生异常时释放。

**示例**：

```
with lock:
