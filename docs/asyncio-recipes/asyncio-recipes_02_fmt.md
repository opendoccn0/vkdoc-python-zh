# 2. 与事件循环一起工作

Python 3.4 版本采用了强大的框架来支持代码的并发执行：`asyncio`。此框架使用事件循环来协调回调和异步任务。事件循环存在于事件循环策略的上下文中——这是 `asyncio` 独有的概念。协程、事件循环和策略之间的相互作用如图 2-1 所示。

![../images/470771_1_En_2_Chapter/470771_1_En_2_Fig1_HTML.jpg](img/470771_1_En_2_Fig1_HTML.jpg)

图 2-1

协程、事件循环和策略

可以将协程视为可以在某些语法元素明确标记的阶段“暂停”的函数。协程的状态通过任务对象跟踪，该对象由相应的事件循环实例化。事件循环跟踪当前正在运行的任务，并将 CPU 时间从空闲协程委托给挂起的协程。

在本章的讨论过程中，我们将了解更多关于事件循环的接口及其生命周期。将讨论事件循环策略——以及全局 `asyncio` API 对其的影响。有关事件循环概念的更多信息、不同类型的异步工作单元表示（回调、承诺/未来和协程）、为什么事件循环是 OS 专有的，或有关子类化事件循环的指导，请参阅附录 B。

## 定位当前正在运行的循环

### 问题

由于各种原因，一个并发框架能够告诉你是否有一个事件循环正在运行以及它是哪一个，这是至关重要的。例如，可能对于你的代码来说，断言只有一个特定的循环实现正在运行你的任务可能是必要的。因此，只有一个任务可以更改某些共享资源，或者确保你的回调将被调度。

### 解决方案

使用全局 `asyncio.get_event_loop` 和 `asyncio.get_running_loop` API。

#### 选项 1

```python
import asyncio
loop = asyncio.get_event_loop()
```

#### 选项 2

```python
import asyncio
try:
    loop = asyncio.get_running_loop()
except RuntimeError:
    print("No loop running")
```

### 它是如何工作的

在 >= Python 3.7 中，有两种有效的方法来获取当前正在运行的循环实例。

我们可以调用 `asyncio.get_event_loop` 或 `asyncio.get_running_loop`。

但是，`asyncio.get_event_loop` 在底层做了什么？它是对以下内容的便利包装：

1.  检查在调用函数的点上是否有循环正在运行。

2.  如果有，返回与当前进程 `pid` 匹配的正在运行的循环。

3.  如果没有，获取存储在 `asyncio` 模块全局变量中的线程全局 `LoopPolicy` 实例。

4.  如果它未设置，则使用锁使用 `DefaultLoopPolicy` 实例化它。

5.  注意，`DefaultLoopPolicy` 是 OS 相关的，并子类化 `BaseDefaultEventLoopPolicy`，它提供了 `loop.get_event_loop` 的默认实现，该实现被调用。

6.  这里是关键：`loop_policy.get_event_loop` 方法仅在您位于主线程上时才会实例化循环，并将其分配给线程局部变量。

如果您不在主线程上，并且没有通过其他方式实例化正在运行的循环，它将引发 `RuntimeError` 。

这个过程有一些问题：

*   `get_event_loop` 检查是否存在并返回当前正在运行的循环。

*   事件循环策略存储在线程全局，而循环实例存储在线程局部。

*   如果您位于主线程上，`get_event_loop` 将实例化循环并将实例线程局部地保存在策略中。

*   如果您不在主线程上，它将引发 `RuntimeError`。

`asyncio.get_running_loop` 的工作方式不同。如果有正在运行的循环，它将始终返回当前正在运行的循环实例。如果没有，它将引发 `RuntimeError`。

## 创建新的循环实例

### 问题

由于 `asyncio` 中的循环与循环策略的概念紧密耦合，因此不建议通过循环构造函数创建循环实例。否则，我们可能会遇到作用域问题，因为全局 `asyncio.get_event_loop` 函数仅检索它自己创建的或通过 `asyncio.set_event_loop` 设置的循环。

### 解决方案

要创建新的事件循环实例，我们将使用 `asyncio.new_event_loop` API。

### 注意

此 API 不会更改当前安装的循环，但初始化（`asyncio`）全局事件循环策略——如果它之前未初始化。

另一个需要注意的问题是，我们将新创建的循环附加到事件循环策略的监视器，以确保我们的事件循环监视 UNIX 系统上新生成的子进程的终止。

```python
import asyncio
import sys
loop = asyncio.new_event_loop()
print(loop) # 打印循环
asyncio.set_event_loop(loop)
if sys.platform != "win32":
    watcher = asyncio.get_child_watcher()
    watcher.attach_loop(loop)
```

### 如何工作

`asyncio.get_event_loop` API 仅在从主线程调用时才会实例化循环。不要使用任何便利包装器来创建循环并自己存储它，如下所示。这在任何线程上都能确保工作，并且使循环的创建无副作用（除了全局创建 `asyncio.DefaultLoopPolicy`）。

以下是证据表明循环绑定到线程：

```python
import asyncio
from threading import Thread

class LoopShowerThread(Thread):
    def run(self):
        try:
            loop = asyncio.get_event_loop()
            print(loop)
        except RuntimeError:
            print("No event loop!")
        loop = asyncio.get_event_loop()
        print(loop)

thread = LoopShowerThread()
thread.start()
thread.join()
```

本质上，这段代码包含一个 `threading.Thread` 子类定义，它获取循环策略作用域的循环。

由于我们没有更改 `DefaultLoopPolicy`（它持有一个线程局部循环），我们可以看到，仅通过在 `LoopShowerThread` 内部调用 `asyncio.get_event_loop` 不足以在实例化之前在线程中获取循环实例。原因是 `asyncio.get_event_loop` 只是在主线程上创建一个循环。

此外，我们可以看到，在主线程上事先调用以下内容不会影响结果，正如预期的那样：

```python
loop = asyncio.get_event_loop()
print(loop)
```

## 将循环附加到线程问题

创建一个与线程绑定并可以等待完成的循环实例可能是一项具有挑战性的任务。稍后我们将了解 executor API，它允许我们通过在线程池上执行相应的调用来将阻塞的协程调用作为非阻塞调用执行。

### 解决方案

使用 `threading.Thread` 和副作用免费（除了事件循环策略创建）的 `asyncio.new_event_loop` API，我们可以创建具有独特事件循环实例的线程实例。

```
import asyncio
import threading
def create_event_loop_thread(worker, *args, **kwargs):
    def _worker(*args, **kwargs):
        loop = asyncio.new_event_loop()
        asyncio.set_event_loop(loop)
        try:
            loop.run_until_complete(worker(*args, **kwargs))
        finally:
            loop.close()
    return threading.Thread(target=_worker, args=args, kwargs=kwargs)
async def print_coro(*args, **kwargs):
    print(f"Inside the print coro on {threading.get_ident()}:", (args, kwargs))
def start_threads(*threads):
    [t.start() for t in threads if isinstance(t, threading.Thread)]
def join_threads(*threads):
    [t.join() for t in threads if isinstance(t, threading.Thread)]
def main():
    workers = [create_event_loop_thread(print_coro) for i in range(10)]
    start_threads(*workers)
    join_threads(*workers)
if __name__ == '__main__':
    main()
```

### 如何工作

循环存在于循环策略的上下文中。`DefaultLoopPolicy`将循环作用域限定在每条线程上，并且不允许通过`asyncio.get_event_loop`在主线程之外创建循环。因此，我们必须通过`asyncio.set_event_loop(asyncio.new_event_loop())`创建线程局部事件循环。

然后，我们在内部工作函数`_worker`中通过等待线程连接来等待`asyncio.run_until_complete`完成。

## 将循环附加到进程

### 问题

您有一个多子进程应用程序，您希望将其异步化。

这种设置的动机可能是一个主从设置，其中主进程充当查询/请求的前端，并将它们转发到多个实例，这些实例随后使用 asyncio 来有效地使用它们的 CPU 时间。

### 解决方案 #1（仅限 UNIX）

我们希望在主从设置中具有进程局部事件循环，并且所有进程（包括父进程）都在其中运行事件循环。

为此，我们在进程之间共享一个字典，该字典保存每个进程 ID 的事件循环实例。

辅助函数将包含设置事件循环并将其按进程 ID 保存的样板代码。

注意：由于仅限 UNIX API `os.register_at_fork` 和 `os.fork`，示例才如此简洁。我们没有错误处理，这对于更复杂的设置是必需的。

```
import asyncio
import os
pid_loops = {}
def get_event_loop():
    return pid_loops[os.getpid()]
def asyncio_init():
    pid = os.getpid()
    if pid not in pid_loops:
        pid_loops[pid] = asyncio.new_event_loop()
        pid_loops[pid].pid = pid
if __name__ == '__main__':
    os.register_at_fork(after_in_parent=asyncio_init, after_in_child=asyncio_init)
    if os.fork() == 0:
        # 子进程
        loop = get_event_loop()
        pid = os.getpid()
        assert pid == loop.pid
        print(pid)
    else:
        # 父进程
        loop = get_event_loop()
        pid = os.getpid()
        assert pid == loop.pid
        print(pid)
```

### 如何工作

所示解决方案提供了一种在 Unix 系统上为每个进程提供一个事件循环的方法，并将其缓存到`pid_loops`字典中。对于创建新进程，它使用`os.fork` API，该 API 调用 fork(2)系统调用。fork(2)系统调用通过复制旧进程来创建新进程。由于我们在调用 fork 之后在父进程和子进程中创建循环，因此在`os.fork`调用之后`pid_loops`字典应该是空的。使用`os.register_at_fork`，我们注册了一个钩子，该钩子创建一个新的事件循环实例，并将其保存到`pid_loops`字典中，使用当前 pid 作为字典的键：

```
def asyncio_init():
    pid = os.getpid()
    if pid not in pid_loops:
        pid_loops[pid] = asyncio.new_event_loop()
        pid_loops[pid].pid = pid
```

此操作涉及在创建事件循环之前先进行 pid 查找，以确保只为相应的 pid 创建和保存事件循环。这确保了我们只为每个 pid 创建一个事件循环。我们随后断言这是真的：

```
if os.fork() == 0:
    # 子进程
    loop = get_event_loop()
    pid = os.getpid()
    assert pid == loop.pid
    print(pid)
else:
    # 父进程
    loop = get_event_loop()
    pid = os.getpid()
    assert pid == loop.pid
    print(pid)
```

注意：使用`os.fork`的返回值，我们可以区分子进程和父进程。

### 解决方案 #2

使用更高级的 multiprocessing 模块，我们可以构建一个跨平台解决方案，该解决方案在进程局部事件循环中运行多个协程。

这样，我们可以绕过 CPython 对 GIL 施加的限制，并利用 asyncio 来提高我们在 I/O 密集型任务上的单核 CPU 使用率。

```
import asyncio
import os
import random
import typing
from multiprocessing import Process

processes = []

def cleanup():
    global processes
    while processes:
        proc = processes.pop()
        try:
            proc.join()
        except KeyboardInterrupt:
            proc.terminate()

async def worker():
    random_delay = random.randint(0, 3)
    result = await asyncio.sleep(random_delay, result=f"Working in process: {os.getpid()}")
    print(result)

def process_main(coro_worker: typing.Callable, num_of_coroutines: int):
    loop = asyncio.new_event_loop()
    try:
        workers = [coro_worker() for _ in range(num_of_coroutines)]
        loop.run_until_complete(asyncio.gather(*workers, loop=loop))
    except KeyboardInterrupt:
        print(f"Stopping {os.getpid()}")
        loop.stop()
    finally:
        loop.close()

def main(processes, num_procs, num_coros, process_main):
    for _ in range(num_procs):
        proc = Process(target=process_main, args=(worker, num_coros))
        processes.append(proc)
        proc.start()

if __name__ == '__main__':
    try:
        main(processes, 10, 2, process_main)
    except KeyboardInterrupt:
        print("CTRL+C was pressed.. Stopping all subprocesses..")
    finally:
        cleanup()
    print("Cleanup finished")
```

### 如何工作

使用多进程包，我们可以在所有主要发行版（Windows、Linux 和 Mac OS）下轻松运行子进程。本例说明了如何编写一个使用多进程 `Process` 类在单独的进程中运行多个协程的应用程序。将在每个进程中运行的函数如下：

```
def process_main(coro_worker: typing.Callable, num_of_coroutines: int, ):
    loop = asyncio.new_event_loop()
    try:
        workers = [coro_worker() for _ in range(num_of_coroutines)]
        loop.run_until_complete(asyncio.gather(*workers, loop=loop))
    except KeyboardInterrupt:
        print(f"Stopping {os.getpid()}")
        loop.stop()
    finally:
        loop.close()
```

### 注意

建议您使用`asyncio.run`而不是实例化自己的事件循环。本例仅用于说明如何在不同的进程中实例化事件循环！

首先，我们通过`asyncio.new_event_loop`创建一个新的事件循环。然后，我们通过`coro_worker`协程函数调度一些模拟工作的工作协程：

```
async def worker():
    random_delay = random.randint(0, 3)
    result = await asyncio.sleep(random_delay, result=f"Working in process: {os.getpid()}")
    print(result)
```

然后，我们使用`asyncio.gather(*workers, loop=loop)`调度工作者，以利用协程的异步执行 - 如果它们通过`await asyncio.sleep`将控制权交还给事件循环（它们确实这样做）。

通过`loop.run_until_complete`等待返回的 `GatheringFuture` 实例。这确保了当所有工作者返回时，进程终止。

在我们的父进程中，我们通过以下方式调度进程：

```
def main(processes, num_procs, num_coros, process_main):
    for _ in range(num_procs):
        proc = Process(target=process_main, args=(worker, num_coros))
        processes.append(proc)
        proc.start()

if __name__ == '__main__':
    try:
        main(processes, 10, 2, process_main, )
    except KeyboardInterrupt:
        print("CTRL+C was pressed.. Stopping all subprocesses..")
    finally:
        cleanup()
    print("Cleanup finished")
```

主函数创建进程并将它们追加到`processes`列表中。在 `finally` 块中，我们通过以下方式在进程之后进行清理：

```
def cleanup():
    global processes
    while processes:
        proc = processes.pop()
        try:
            proc.join()
        except KeyboardInterrupt:
            proc.terminate()
```

如果我们遇到`KeyboardInterrupt`，在连接时，我们将通过`process.terminate`方法终止进程。

## 运行循环

### 问题

根据设计，回调和协程只能在运行的事件循环上调度。我们需要知道需要调用哪个循环 API 才能将事件循环状态机转换为运行状态。我们还需要确定调度回调/协程的正确区域。

### 解决方案

我们学习需要调用哪个循环 API 才能将事件循环状态机转换为运行状态，以及在哪里调度回调/协程。

```
import asyncio
import sys

loop = asyncio.new_event_loop()
asyncio.set_event_loop(loop)

if sys.platform != "win32":
    watcher = asyncio.get_child_watcher()
    watcher.attach_loop(loop)

# 使用 asyncio.ensure_future 来调度你的第一个协程
# 这里或调用 loop.call_soon 来调度一个同步回调

try:
    loop.run_forever()
finally:
    try:
        loop.run_until_complete(loop.shutdown_asyncgens())
    finally:
        loop.close()
```

### 如何工作

在脚本开头调用`asyncio.new_event_loop`确保您已经实例化了全局`DefaultLoopPolicy`。

该循环策略的`loop_factory`随后被调用，并返回结果 - 一个新的事件循环。

如果我们想使用循环的子进程 API，我们需要手动附加当前子监视器，以确保我们可以监听子进程终止`SIGCHLD`信号。由于这是一个 UNIX API - 意味着 `SIGCHLD` 信号，我们首先检查我们是否在 Windows 系统上。

### 注意

如果我们想在 Windows 上使用带有事件循环的子进程，我们需要使用`ProactorEventLoop`，我们将在第 9 章“与网络协议一起工作”中讨论。

之后，我们调用`loop.run_forever`调用。此调用将阻塞，直到我们显式调用`loop.stop`或异常冒泡。

或者，我们可以使用`loop.run_until_complete`来调度一个协程。

这也具有好处，我们不需要显式调用`loop.stop`。循环运行，直到传递给`loop.run_until_complete`的协程完全消耗。

### 注意

在调用`loop.stop`之后，您仍然可以调用所有`loop.run_*`方法，而`loop.close`将直接关闭循环。

## 无需担心循环即可运行异步代码

### 问题

确定运行协程一次的最不痛苦的方法，该协程可能协调系统中所有其他协程。

### 解决方案

1.  如果您不想麻烦修改循环策略并清理异步生成器（您将在下一章中了解它们），请使用以下代码。如果您只有一个线程、一个进程，并且只需要从开始到结束运行一个协程，这也很好。

    ```python
    import asyncio
    async def main():
        pass
    asyncio.run(main())
    ```

### 如何工作

当您有一个非常简单的设置并希望运行一个协程直到它完全被等待时，您可以使用`asyncio.run` API。

请注意，它将为您调用`asyncio.new_event_loop`和`asyncio.set_event_loop`，因此不是无副作用的。

### 注意

`asyncio.run` API 以非线程安全的方式取消剩余的任务（它不使用`loop.call_soon_threadsafe`来取消任务）并有一个可选的`debug`参数，该参数传递给循环。

此 API 还将调用循环上的异步生成器清理钩子`loop.shutdown_asyncgens`。

### 注意

这是运行简单和/或单线程的 asyncio 应用程序的推荐方法。

## 运行循环直到协程完成

### 问题

运行协程直到协程完成是循环必须能够执行的最基本但最重要的任务之一。如果没有这种能力，循环几乎毫无用处。这是因为您将没有任何迹象表明您的负载已被消耗，因此您在代码中无法做出假设。

### 解决方案 #1

鉴于我们想要将协程的寿命与循环耦合，我们可以使用两种方法。我们可以分配一个循环并在循环上调度协程（并自己处理所有清理操作），或者使用更高级的 API，如`asyncio.run`。

```python
import asyncio
async def main():
    pass
asyncio.run(main())
```

### 如何工作

基本上，我们可以重复使用上一个答案中的设置来运行一个协程直到它被消耗。这里适用相同的规则。

`asyncio.run`负责清理并停止事件循环。

### 注意

`asyncio.run`与`asyncio.get_running_loop()` API 结合使用时，在简单设置中工作得非常好。

### 解决方案 #2

在`asyncio.run`不可用的设置中，您可以自己调用`asyncio.get_event_loop`或`asyncio.new_event_loop`。我们将查看第一种情况：

```python
import asyncio
async def main():
    pass
loop = asyncio.get_event_loop()
try:
    loop.run_until_complete(main())
finally:
    try:
        loop.run_until_complete(loop.shutdown_asyncgens())
    finally:
        loop.close()
```

### 如何工作

这以与解决方案 #1 相同的方式生成循环，但有一个例外，即它仅在主线程上时才会生成循环。否则，它将引发`RuntimeError`。

我们必须自己调用`loop.shutdown_asyncgens`来清理任何未完全消耗的异步生成器。（我们在第 6 章“异步 io 组件之间的通信”中了解异步生成器。）

### 解决方案 #3

`asyncio.new_event_loop` API 是 asyncio 的最低级 API，它在尊重当前安装的事件循环策略的同时创建一个新的事件循环实例。

使用它涉及到大量的手动工作，例如将循环附加到当前子监视器或清理异步生成器。

请注意，在更复杂的设置中，例如跨越多个进程的设置，或者为了更好地理解 asyncio 背后的情况，这可能是有必要的。

```python
import asyncio
import sys
async def main():
    pass
loop = asyncio.new_event_loop()
asyncio.set_event_loop(loop)
if sys.platform != "win32":
    watcher = asyncio.get_child_watcher()
    watcher.attach_loop(loop)
try:
    loop.run_forever()
finally:
    try:
        loop.run_until_complete(loop.shutdown_asyncgens())
    finally:
        loop.close()
```

### 它是如何工作的

它与解决方案 #2 的工作方式相同，但您可以从线程中调用它。这样做的原因是因为我们不使用便利的 API `asyncio.get_event_loop`，该 API 执行主线程相等性检查。

### 注意

这类似于 `asyncio.run` API 在底层所做的工作。

## 在循环上调度回调

### 问题

事件循环可以用回调导向的方式或与协程一起使用。

后者被认为是 asyncio 中的更优模式，但对于像计时器或基于计时的状态机这样的用例，具有可延迟回调的回调 API 可以产生非常优雅和简洁的结果。

### 解决方案 #1

我们将了解 `loop.call_*` API，它可以用来在事件循环上调度同步回调。

```python
import asyncio
loop = asyncio.get_event_loop()
loop.call_soon(print, "我在循环上被调度！")
loop.call_soon_threadsafe(print, "我在循环上被调度，但线程安全！")
loop.call_later(1, print, "我在循环上被调度，一秒后")
loop.call_at(loop.time() + 1, print, "我在循环上被调度，一秒后")
try:
    print("通过按 CTRL+C 键停止循环...")
    # 要看到回调正在运行，您需要启动正在运行的循环
    loop.run_forever()
except KeyboardInterrupt:
    loop.stop()
finally:
    loop.close()
```

### 它是如何工作的

对于在事件循环上调用函数，我们有四种方法可供选择：

*   `call_soon`

*   `call_soon_threadsafe`

*   `call_at`

*   `call_later`

除了 `loop.call_soon_threadsafe` 之外，`loop.call_*` 方法都不是线程安全的。

所有这些方法都支持新的关键字参数 `context`。`context` 参数需要是 Context 的实例，这是由 PEP 567 引入的 API。这个参数的目的是提供“管理、存储和访问上下文局部状态”的手段。

`loop.call_*` 方法对任何上下文变量所做的所有更改都保留在其中。回调方法不提供一种干净地等待它们被消费的方法。

这就是为什么我们采用 `KeyboardInterrupt` 模式。我们需要用 Ctrl+C 键向我们的进程发出信号以停止循环。我们将在下一个解决方案中了解一个更干净的替代方案。

### 解决方案 #2

不幸的是，asyncio 并没有提供 await 这些计划中的回调的漂亮 API。API 返回的处理程序也可以仅用于取消挂起的回调。

有一种方法可以操纵事件循环以使这些回调可等待。

```
import asyncio
from functools import partial as func

class SchedulerLoop(asyncio.SelectorEventLoop):
    def __init__(self):
        super(SchedulerLoop, self).__init__()
        self._scheduled_callback_futures = []

    @staticmethod
    def unwrapper(fut: asyncio.Future, function):
        """
        函数用于去除隐式的 fut 参数。
        :param fut:
        :type fut:
        :param function:
        :return:
        """
        return function()

    def _future(self, done_hook):
        """
        创建一个在等待时调用 done_hook 的 future 对象
        :param loop:
        :param function:
        :return:
        """
        fut = self.create_future()
        fut.add_done_callback(func(self.unwrapper, function=done_hook))
        return fut

    def schedule_soon_threadsafe(self, callback, *args, context=None):
        fut = self._future(func(callback, *args))
        self._scheduled_callback_futures.append(fut)
        self.call_soon_threadsafe(fut.set_result, None, context=context)

    def schedule_soon(self, callback, *args, context=None):
        fut = self._future(func(callback, *args))
        self._scheduled_callback_futures.append(fut)
        self.call_soon(fut.set_result, None, context=context)

    def schedule_later(self, delay_in_seconds, callback, *args, context=None):
        fut = self._future(func(callback, *args))
        self._scheduled_callback_futures.append(fut)
        self.call_later(delay_in_seconds, fut.set_result, None, context=context)

    def schedule_at(self, delay_in_seconds, callback, *args, context=None):
        fut = self._future(func(callback, *args))
        self._scheduled_callback_futures.append(fut)
        self.call_at(delay_in_seconds, fut.set_result, None, context=context)

    async def await_callbacks(self):
        callback_futs = self._scheduled_callback_futures[:]
        self._scheduled_callback_futures[:] = []
        await asyncio.gather(*callback_futs)

async def main(loop):
    loop.schedule_soon_threadsafe(print, "hallo")
    loop.schedule_soon(print, "当循环开始运行时将打印此内容")

    def callback(value):
        print(value)

    loop.schedule_soon_threadsafe(func(callback, value="当循环开始运行时将打印此内容"))

    offset_in_seconds = 4
    loop.schedule_at(loop.time() + offset_in_seconds,
                     func(print, f"在 {offset_in_seconds} 秒后将打印此内容"))
    loop.schedule_later(offset_in_seconds, func(print, f"在 {offset_in_seconds} 秒后将打印此内容"))

    await loop.await_callbacks()

loop = SchedulerLoop()
loop.run_until_complete(main(loop))
```

### 它是如何工作的

由于我们没有通过 `await` 清洁地等待计划中的同步回调的 API，我们创建了一个。

关键是我们可以提供自己的基于 `SelectorEventLoop` 的循环实现，并在 `loop.call_*` 方法周围提供薄包装方法，这些方法保存我们可以等待的未来。

由于回调是用 `future.add_done_callback` 设置的，所以未来是懒加载的。

当你等待未来时，消耗点是协程方法 `await_callbacks` 中的 `asyncio.gather` 调用。

基本上，每次我们调用 `loop.call_*` 调用，我们都会将一个未来保存到 `loop._scheduled_callback_futures` 属性中。

## 在循环上调度协程

### 问题

我们已经学习了如何在循环上调度回调。然而，在 asyncio 中，首选的方法是使用协程。它们涉及最少的样板代码，并且比围绕回调构建的异步代码更容易推理。

### 解决方案 #1

#### 选项 1

如果没有正在运行的事件循环，我们可以使用 `asyncio.ensure_future` 与 `asyncio.run` 结合使用：

```python
import asyncio
import random

async def work(i):
    print(await asyncio.sleep(random.randint(0, i), result=f"并发工作 {i}"))

async def main():
    tasks = [asyncio.ensure_future(work(i)) for i in range(10)]
    await asyncio.gather(*tasks)

asyncio.run(main())
```

#### 选项 2

如果我们不想编写 `main` 协程，我们可以使用 `loop.run_until_complete` 代替：

```python
import asyncio
import random

async def work(i):
    print(await asyncio.sleep(random.randint(0, i), result=f"并发工作 {i}"))

loop = asyncio.get_event_loop()
tasks = [asyncio.ensure_future(work(i)) for i in range(10)]
loop.run_until_complete(asyncio.gather(*tasks))
```

### 如何工作

要在循环上安排协程，我们可以使用四种机制：

*   `await` 关键字

*   `loop.create_task` 方法

*   `asyncio.ensure_future`

*   `asyncio.create_task`

我们可以使用 `await` 关键字，它会在协程返回或使用 `asyncio.sleep` 的 `await` 释放对执行流程的控制。`await` 关键字只能在协程函数中使用。

`loop.create_task` 方法安排协程并立即返回一个任务对象，可以用来等待协程完成。它可以在同步上下文和协程函数中使用。唯一的缺点是它相当低级，我们需要一个循环实例来调用它。

接下来是 `asyncio.ensure_future` API，它也可以在协程函数和同步上下文中调用。它消耗任务和协程。如果没有运行的循环，它将通过 `asyncio.get_event_loop` 获取默认循环事件策略中存储的循环，然后调用 `loop.create_task` 来安排它。

### 注意

协程/任务将在循环实际运行时运行，并且你不能使用此 API 在两个循环上安排相同的任务。

`asyncio.create_task` 是在事件循环上安排协程的首选方式。

如果没有任何循环正在运行，`asyncio.create_task` 将引发运行时错误，因此基本上它可以与协程函数或回调一起使用，这些回调通过 `loop.call_*` 在循环上安排 - 因为这样的处理程序只能由运行的事件循环调用。

在这个例子中，我们可以使用两种机制——`await` 和 `asyncio.ensure_future`。

在协程内部，我们使用随机的睡眠延迟等待`asyncio.sleep`来模拟工作。`result`关键字参数在睡眠延迟后返回一个值。

由于使用`asyncio.ensure_future`那样意味着我们的协程现在已被安排，我们发现自己处于需要等待执行完成的情况。

为了等待所有挂起的任务，我们将它们包装在一个`asyncio.gather`调用中，并通过调用`loop.run_until_complete`或在可以通过`asyncio.run`安排的协程内部等待它来等待结果。

### 解决方案 #2

利用我们对事件循环和事件循环策略的了解，我们可以编写自己的循环实现，该实现提供了一种干净地等待所有挂起协程的 API。

当`asyncio.all_tasks()`对于给定的事件循环返回太多任务时，这很有用，并且等待任务子集就足够了。

```python
import asyncio

async def work():
    print("Main was called.")

class AsyncSchedulerLoop(asyncio.SelectorEventLoop):
    def __init__(self):
        super(AsyncSchedulerLoop, self).__init__()
        self.coros = asyncio.Queue(loop=self)

    def schedule(self, coro):
        task = self.create_task(coro)
        task.add_done_callback(lambda _: self.coros.task_done())
        self.coros.put_nowait(task)

    async def wait_for_all(self):
        await self.coros.join()

class AsyncSchedulerLoopPolicy(asyncio.DefaultEventLoopPolicy):
    def new_event_loop(self):
        return AsyncSchedulerLoop()

asyncio.set_event_loop_policy(AsyncSchedulerLoopPolicy())
loop = asyncio.get_event_loop()

for i in range(1000):
    loop.schedule(work())

loop.run_until_complete(loop.wait_for_all())
```

### 如何工作

如果我们想确保我们只是通过`loop.create_task`方法安排的任务，我们可以通过编写自己的循环实现来做到这一点。

我们使用 asyncio 队列来方便地保存任务。

请注意，这意味着我们以 FIFO（先进先出）的方式消费任务，这与`loop.call_*`方法消费的方式相对应。

我们为什么使用队列？因为我们免费获得了等待所有任务完成的部分：我们只需等待队列的`queue.join`协程！

我们可以使用队列的`queue.task_done`方法来表示我们已经消费了一个协程，但何时做呢？一个好的地方是在任务的`done_callback`中这样做——我们最终会调用它。

## 在循环上调用阻塞代码

### 问题

一次只有一个回调可以在 asyncio 事件循环上运行。因此，一个长时间运行的回调如果执行时间过长，可能会阻塞事件循环上的其他回调。事件循环公开了一个执行器 API 来解决这个问题。我们将在下面的例子中了解执行器 API。

### 解决方案

我们使用`urllib3`作为阻塞 HTTP 客户端库，我们将对其进行异步化。因此，您需要通过您选择的包管理器安装`certifi`和`urllib3`包。例如，通过`pip`或`pipenv`：

```bash
pip3 install urllib3==1.23
pip3 install certifi==2018.04.16
# 或
pipenv install urllib3==1.23
pipenv install certifi==2018.04.16
```

### 注意

在这个例子中，我们使用`certifi`来收集根证书，我们可以使用它通过 HTTPS 查询 TLS 加密的网站。

```python
import asyncio
from concurrent.futures.thread import ThreadPoolExecutor
import certifi
import urllib3

HTTP_POOL_MANAGER = urllib3.PoolManager(ca_certs=certifi.where())
EXECUTOR = ThreadPoolExecutor(10)
URL = "https://apress.com"

async def block_request(http, url, *, executor=None, loop: asyncio.AbstractEventLoop):
    return await loop.run_in_executor(executor, http.request, "GET", url)

def multi_block_requests(http, url, n, *, executor=None, loop: asyncio.AbstractEventLoop):
    return (asyncio.ensure_future(block_request(http, url, executor=executor, loop=loop)) for _ in range(n))

async def consume_responses(*coro, loop):
    result = await asyncio.gather(*coro, loop=loop, return_exceptions=True)
    for res in result:
        if not isinstance(res, Exception):
            print(res.data)

loop = asyncio.get_event_loop()
loop.set_default_executor(EXECUTOR)

loop.run_until_complete(consume_responses(block_request(HTTP_POOL_MANAGER, URL, loop=loop), loop=loop))
loop.run_until_complete(
    consume_responses(*multi_block_requests(HTTP_POOL_MANAGER, URL, 10, loop=loop), loop=loop))
```

### 如何工作

要使用 asyncio 调用一个阻塞函数，我们可以使用`loop.run_in_executor`协程方法。它将返回一个可等待的对象，如果等待它，将返回一个包含阻塞调用结果的 future。这意味着`loop.run_in_executor`按定义是惰性评估的。

它底层是如何工作的？基本上，使用执行器（如`ThreadPoolExecutor`）来安排一个阻塞的同步调用，同时异步化它。在`ThreadPoolExecutor`的情况下，使用线程抢占提供非阻塞体验。请注意，CPython 实现有一个名为 GIL 的全局互斥对象，这降低了原生 p-threads 的有效性。

### 注意

不建议使用`ProcessPoolExecutor`。实际上，它将在 Python 3.8 中通过`set_default_executor`禁用。来源：[`https://bugs.python.org/issue34075`](https://bugs.python.org/issue34075)。

这是一个将`urllib3.PoolManager`异步化的例子。它的请求方法被安排在执行器上：

```python
return await loop.run_in_executor(executor, http.request, "GET", url)
```

使用`asyncio.gather`调用和生成器表达式，我们可以同时安排多个请求。这部分由`consume_responses`提供，它还抑制了异常。

## 在特定循环上运行协程

### 问题

为了确保你在特定的循环上运行你的协程，你有两种方法，如下所述。

### 解决方案 #1

获取事件循环实例并在其上运行一个协程确保协程在特定的循环上运行。为了确保在链式协程中使用相同的循环，使用`asyncio.get_running_loop`：

```python
import asyncio

async def main(loop):
    assert loop == asyncio.get_running_loop()

loop = asyncio.get_event_loop()
loop.run_until_complete(main(loop))
```

### 如何工作

如果循环没有运行，最简单的方法是通过`loop.run_until_complete`在循环上调度协程来运行它。

如果协程是一个具有关键字参数的内置循环参数的内置函数，请传递它。

### 注意

通过关键字参数显式传递循环被认为是过时的，我们将在第 8 章“改进 Asyncio 应用程序”中讨论。

### 解决方案 #2

通过使用`loop.create_task` API，可以确保协程将在特定的循环上运行。

要使用它，必须获取事件循环实例：

```python
import asyncio
async def main():
    pass
loop = asyncio.get_event_loop()
task = loop.create_task(main())
task.add_done_callback(lambda fut: loop.stop())
# 或者更通用，如果你没有 loop 在作用域中：
# task.add_done_callback(lambda fut: asyncio.get_running_loop().stop())
loop.run_forever()
```

### 如何工作

如果循环已经在运行，我们使用`asyncio.ensure_future`方法在循环上调度协程。

### 注意

如果你在一个协程内部，请使用`asyncio.create_task`代替！

解决方案 #1 的相同观察结果适用，另外需要注意的是，在这种情况下，我们需要显式停止循环。

## 停止和关闭循环

### 问题

正如我们之前所学的，事件循环有一个内部状态机，它指示其生命周期职责中哪些将要执行。例如，只有运行中的事件循环才能调度新的回调。如果未正确停止，处于运行状态的事件循环将无限期地继续运行。

### 解决方案

在本节中，我们学习何时以及如何停止事件循环。我们可以通过停止/关闭 API 来做到这一点。

```python
import asyncio
import functools
async def main(loop):
    print("Print in main")
def stop_loop(fut, *, loop):
    loop.call_soon_threadsafe(loop.stop)
loop = asyncio.get_event_loop()
tasks = [loop.create_task(main(loop)) for _ in range(10)]
asyncio.gather(*tasks).add_done_callback(functools.partial(stop_loop, loop=loop))
try:
    loop.run_forever()
finally:
    try:
        loop.run_until_complete(loop.shutdown_asyncgens())
    finally:
        loop.close()# 可选
```

### 如何工作

这里发生的情况是我们有一个通过`loop.run_forever`运行的循环实例。

我们已经安排了一些任务并将它们保存在一个列表中。为了能够正确地停止我们的循环，我们需要确保我们已经完成了所有的工作，因此我们用`asyncio.gather`的调用将其包装起来，并向它添加一个`done_callback`，它关闭我们的循环。

这确保我们在关闭循环时完成了我们的工作。

注意，我们还调用了`loop.shutdown_asyncgens`，这应该成为你关闭循环时的第二习惯。我们将在第 4 章“生成器”中进一步详细解释。

## 添加循环信号处理器

### 问题

你需要使用与循环一起使用的信号处理器。我们需要一个设置，仅在循环运行时运行信号处理器，并且当循环未运行时不允许添加新的信号处理器。

### 解决方案（仅限 UNIX）

理想情况下，事件循环应该清理信号处理器。幸运的是，asyncio 提供了这样的 API。

```python
import asyncio
import functools
import os
import signal
SIGNAL_NAMES = ('SIGINT', 'SIGTERM')
SIGNAL_NAME_MESSAGE = "或".join(SIGNAL_NAMES)
def sigint_handler(signame, *, loop, ):
    print(f"由于 {signame} 停止了循环")
    loop.stop()
def sigterm_handler(signame, *, loop, ):
    print(f"由于 {signame} 停止了循环")
    loop.stop()
loop = asyncio.get_event_loop()
for signame in SIGNAL_NAMES:
    loop.add_signal_handler(getattr(signal, signame),
                            functools.partial(locals()[f"{signame.lower()}_handler"], signame, loop=loop))
print("事件循环将无限期运行，按 Ctrl+C 中断。")
print(f"pid {os.getpid()}: 发送 {SIGNAL_NAME_MESSAGE} 退出。")
try:
    loop.run_forever()
finally:
    loop.close() # 可选
```

### 如何工作

基本上，我们通过`loop.add_signal_handler`添加一个新的`signal_handler`。它与信号 API 类似。在这种情况下，我们决定在每个处理器的末尾停止循环。我们通过`functools.partial`提供它，并通过`locales`内置函数获取作用域中的处理器。

如果你想在示例中添加另一个处理器，你只需将信号名称添加到`SIGNAL_NAMES`中，并按这种方式命名相应的处理器：

```python
"{signame.lower()}_handler"
```

为什么不直接使用信号 API？你添加到循环中的信号处理器在循环迭代过程中进行检查。因此，当循环关闭时，不可能向循环添加信号处理器。

另一个好处是，当循环关闭时，信号处理器会为你清理。

## 从循环中启动子进程

### 问题

异步启动子进程并有效地将创建和状态管理分开是使用循环启动子进程的原因之一。

### 解决方案

以下解决方案对于大多数非交互式使用 asyncio 子进程 API 足够。它的好处是可以通过在 Windows 系统上设置适当的事件循环策略来实现跨平台。

```python
import asyncio
import shutil
import sys
from typing import Tuple, Union
async def invoke_command_async(*command, loop, encoding="UTF-8", decode=True) -> Tuple[
    Union[str, bytes], Union[str, bytes], int]:
    """
    异步调用命令并返回 stdout、stderr 和进程返回码。
    :param command:
    :param loop:
    :param encoding:
    :param decode:
    :return:
    """
    if sys.platform != 'win32':
        asyncio.get_child_watcher().attach_loop(loop)
    process = await asyncio.create_subprocess_exec(*command,
                                                   stdout=asyncio.subprocess.PIPE,
                                                   stderr=asyncio.subprocess.PIPE,
                                                   loop=loop)
    out, err = await process.communicate()
    ret_code = process.returncode
    if not decode:
        return out, err, ret_code
    output_decoded, err_decoded = out.decode(encoding) if out else None, \
                                  err.decode(encoding) if err else None
    return output_decoded, err_decoded, ret_code
async def main(loop):
    out, err, retcode = await invoke_command_async(shutil.which("ping"), "-c", "1", "8.8.8.8", loop=loop)
    print(out, err, retcode)
if sys.platform == "win32":
    asyncio.set_event_loop_policy(asyncio.WindowsProactorEventLoopPolicy())
loop = asyncio.get_event_loop()
loop.run_until_complete(main(loop))
```

### 如何工作

为了从循环中正确地启动子进程，我们引入了一个名为`invoke_command_async`的异步辅助函数。

这个辅助协程函数使用循环的`create_subprocess_exec`方法创建子进程。

在 UNIX 上，我们有一个名为`AbstractChildWatcher`的 asyncio 类，其实施用于监视子进程的终止。

为了正确工作，`ChildWatcher`需要附加到一个事件循环上。当你有一个循环实例时，这可能是可以的，但当你通过`asyncio.new_event_loop`等创建你的循环时，你需要确保当前循环策略的`ChildWatcher`附加到了它。你可以通过调用监视器的`watcher.attach_loop`方法来实现，如下所示：

```python
if sys.platform != 'win32':
    asyncio.get_child_watcher().attach_loop(loop)
```

下一部分是通过未来（通过`create_subprocess_exec`）懒加载进程实例。

进程实例的 API 与同步 API 类似。你需要等待协程方法，如`process.communicate`。在理论上，这为你提供了等待它的灵活性，但在这个示例中并不必要。

## 等待子进程终止

### 问题

这里的目的是在 Windows 下无障碍地监视子进程终止，Windows 没有完整的信号 API，因此不支持`SIGCHLD`。

### 解决方案

为了确保我们能在 Windows 下等待子进程的终止，我们将轮询子进程以获取进程返回码，这表示子进程已终止。

```python
import asyncio
# 引用自 https://docs.python.org/3/library/asyncio-subprocess.html:
# 子进程监视器必须在主线程中实例化，在从其他线程执行子进程之前。在主线程中调用 get_child_watcher() 函数以实例化子进程监视器。
import functools
import shutil
import sys
if sys.platform == "win32":
    asyncio.set_event_loop_policy(asyncio.WindowsProactorEventLoopPolicy())
def stop_loop(*args, loop, **kwargs):
    loop.stop()
async def is_windows_process_alive(process, delay=0.5):
    """
    在 Windows 上，信号 API 非常稀疏，这意味着我们没有 SIGCHLD。因此，我们只需检查我们的进程对象上是否有返回码。
    :param process:
    :param delay:
    :return:
    """
    while process.returncode == None:
        await asyncio.sleep(delay)
async def main(process_coro, *, loop):
    process = await process_coro
    if sys.platform != "win32":
        child_watcher: asyncio.AbstractChildWatcher = asyncio.get_child_watcher()
        child_watcher.add_child_handler(process.pid, functools.partial(stop_loop, loop=loop))
    else:
        await is_windows_process_alive(process)
    loop.stop()
loop = asyncio.get_event_loop()
process_coro = asyncio.create_subprocess_exec(shutil.which("ping"), "-c", "1", "127.0.0.1",
                                              stdout=asyncio.subprocess.DEVNULL,
                                              stderr=asyncio.subprocess.DEVNULL)
loop.create_task(main(process_coro, loop=loop))
loop.run_forever()
```

### 工作原理

对于 UNIX 系统，检测子进程何时终止相当简单，因为进程会改变其状态并通过`SIGCHLD`通知。结合`waitpid(2)`系统调用，它可以检测进程状态变化并阻塞，我们有一个强大的工具来响应进程终止，而无需忙等待循环。

在 Windows 上，这并不那么简单。信号 API 非常有限，仅公开`SIGTERM`和`SIGINT`。因此，我们必须轮询进程返回码，这是在进程终止时设置的，因为 Windows 只使用这个 POSIX 标准。

在 Windows 上，我们通过`is_windows_process_alive`来这样做。在 Unix 上，我们可以直接使用`invoke_command_async`，而不是将子进程处理程序附加到监视器，这基本上做的是同一件事。监视器附加到循环，并方便地为我们调用`watcher.add_child_handler`。