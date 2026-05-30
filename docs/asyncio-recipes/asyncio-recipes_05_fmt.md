# 5. 使用异步上下文管理器

上下文管理器提供了一种方便的 API 来管理运行时上下文。它们暴露了在进入和退出上下文管理器作用域时挂钩的能力。鉴于 asyncio 通过执行挂起的可能性扩展了语言，很明显，同步上下文管理器不能无缝地与事件循环接口。

异步上下文管理器是一种上下文管理器，它可以在其`enter`和`exit`方法中使用`await`关键字挂起执行。这样，它可以返回控制权给事件循环，并以异步方式与资源（如数据库）交互。

异步上下文管理器是在 PEP-0492 的过程中引入的，它使用了一个我们已知的模式。像`for`循环这样的知名 API 与`async`关键字结合使用。在异步上下文管理器的情况下，`with`关键字将前缀为`async`关键字。

为了不使上下文管理器 API 复杂化，决定复制上下文管理器协议中使用的所有部分，而不是重用它们。

例如，双下划线方法`__enter__`和`__exit__`被复制为`__aenter__`和`__aexit__`，用于异步版本。

请注意，`__aenter__`和`__aexit__`需要是协程方法。对于 Python 3.7 版本，借助原生协程，现在可以使用异步生成器和`asynccontextmanager`装饰器共同遵守异步上下文管理器协议。

## 编写异步上下文管理器

截至 Python 3.7，有两种方式可以编写异步上下文管理器。与同步上下文管理器类似，我们可以编写一个类并重写`__aenter__`和`__aexit__`协程方法，或者使用`asynccontextmanager`装饰器。

### 解决方案

在这个解决方案中，我们将使用`asynccontextmanager`装饰器来编写一个异步上下文管理器，该管理器允许非阻塞的文件 I/O。

```python
from concurrent.futures.thread import ThreadPoolExecutor
from contextlib import asynccontextmanager
import asyncio

class AsyncFile(object):
    def __init__(self, file, loop=None, executor=None):
        if not loop:
            loop = asyncio.get_running_loop()
        if not executor:
            executor = ThreadPoolExecutor(10)
        self.file = file
        self.loop = loop
        self.executor = executor
        self.pending = []
        self.result = []

    def write(self, string):
        self.pending.append(
            self.loop.run_in_executor(self.executor, self.file.write, string, )
        )

    def read(self, i):
        self.pending.append(
            self.loop.run_in_executor(self.executor, self.file.read, i, )
        )

    def readlines(self):
        self.pending.append(
            self.loop.run_in_executor(self.executor, self.file.readlines, )
        )

@asynccontextmanager
async def async_open(path, mode="w"):
    with open(path, mode=mode) as f:
        loop = asyncio.get_running_loop()
        file = AsyncFile(f, loop=loop)
        try:
            yield file
        finally:
            file.result = await asyncio.gather(*file.pending, loop=loop)
```

### 工作原理

利用我们对异步生成器和`open`调用返回的上下文管理器的了解，我们可以编写一个异步生成器函数，该函数返回一个围绕文件句柄的非阻塞包装器。

`AsyncFile`类提供了将`write`、`read`和`readlines`调用添加到待办任务列表的方法。这些任务通过事件循环在`finally`块中安排在`ThreadPoolExecutor`上。

在这种情况下，`finally`块对应于`__aexit__`，因为它被确保执行；它也发生在`AsyncFile`对象的`yield`之后。

这样，我们在异步上下文管理器的上下文中实现了非阻塞的文件 I/O。

请注意，`read`调用的结果将存储在`AsyncFile`对象的`result`字段中。

## 运行异步上下文管理器

鉴于上一个示例中的异步上下文管理器，我们想要利用`async with`关键字来安排异步上下文管理器。

### 解决方案

使用`async with`关键字，我们可以进入异步上下文管理器的运行时上下文。

### 注意

`async with`语法只能在协程函数内部使用。

进入异步上下文管理器作用域时，将调用`__aenter__`协程方法，不带参数；离开时，将调用带有以下参数的`__aexit__`协程方法：异常类型、异常值和跟踪对象。

### 注意

传递给`__aexit__`的参数是可选的，如果未发生异常，它们可能被设置为`None`。

```python
import asyncio
import tempfile
import os

async def main():
    tempdir = tempfile.gettempdir()
    path = os.path.join(tempdir, "run.txt")
    print(f"正在异步写入 {path}")
    async with async_open(path, mode="w") as f:
        f.write("This\n")
        f.write("might\n")
        f.write("not\n")
        f.write("end\n")
        f.write("up\n")
        f.write("in\n")
        f.write("the\n")
        f.write("same\n")
        f.write("order!\n")

asyncio.run(main())
```

### 工作原理

由于异步上下文管理器使用了`async`关键字，它只能在（原生）协程方法的上下文中使用。

语法很简单，就是`async with`后跟对异步上下文管理器的调用，最后可以加上一个`as`指令。其余部分与同步上下文管理器类似。

## 同步待处理协程以干净地完成

如果你想要等待待处理的协程，asyncio 提供了多个 API 供使用。

有些 API 针对单个和多个协程，还有一些允许开发者在特定条件下或迭代地等待协程。

我们想要学习如何将这些 API 与异步上下文管理器结合使用，以干净地同步待处理的协程。

### 解决方案

对于等待协程，以下 API 可以与`await`关键字结合使用：`asyncio.gather`、`asyncio.wait`、`asyncio.wait_for`和`as_completed`。

但这一步需要手动完成。使用异步上下文管理器，我们可以围绕这些函数编写轻量级包装器，以创建强大的高级同步工具。

下一个解决方案演示了一个同步屏障，在此之后，我们可以预期所有已调度的协程都已执行完毕。

```python
import asyncio

class Sync():
    def __init__(self):
        self.pending = []
        self.finished = None

    def schedule_coro(self, coro, shield=False):
        fut = asyncio.shield(coro) if shield else asyncio.ensure_future(coro)
        self.pending.append(fut)
        return fut

    async def __aenter__(self):
        return self

    async def __aexit__(self, exc_type, exc_val, exc_tb):
        self.finished = await asyncio.gather(*self.pending, return_exceptions=True)

async def workload():
    await asyncio.sleep(3)
    print("这些协程将同时执行并返回 42")
    return 42

async def main():
    async with Sync() as sync:
        sync.schedule_coro(workload())
        sync.schedule_coro(workload())
        sync.schedule_coro(workload())
        print("所有已调度的协程都已返回或抛出异常:", sync.finished)

asyncio.run(main())
```

### 工作原理

基于我们对`asyncio.gather`和异步上下文管理器协议的理解，我们可以构建一个组件，该组件调度工作并在离开作用域时进行等待。

为此，我们编写了一个名为`Sync`的异步上下文管理器，它暴露了一个`schedule_coro`方法，可用于调度工作（以协程的形式），并可以选择性地对其进行屏蔽。然后它会被添加到一个列表中。

在所有工作都已调度并受到取消保护后，我们可以通过`asyncio.gather`干净地等待它们。请注意，`asyncio.shield`会调度工作负载。因此，工作已经在运行，此时它是一个任务对象。

鉴于向`asyncio.gather`传递非任务对象已被弃用，这正是预期的行为。

请注意，你需要使用`schedule_coro`返回的任务对象进行身份比较！

## 与可关闭资源进行异步交互

你可能需要处理那些将关闭操作调度为并发操作的资源。

### 解决方案

前提是，在异步关闭资源的同时暴露一个 future，可以让我们延迟资源的实际关闭，基于此，我们可以编写一个异步上下文管理器来抽象清理/关闭操作。

```python
import asyncio
import socket
from contextlib import asynccontextmanager

@asynccontextmanager
async def tcp_client(host='google.de', port=80):
    address_info = (await asyncio.get_running_loop().getaddrinfo(
        host, port,
        proto=socket.IPPROTO_TCP,
    )).pop()
    if not address_info:
        raise ValueError(f"无法解析 {host}:{port}")
    host,port =address_info[-1]
    reader, writer = await asyncio.open_connection(host, port)
    try:
        yield (reader, writer)
    finally:
        writer.close()
        await asyncio.shield(writer.wait_closed())

async def main():
    async with tcp_client() as (reader, writer):
        writer.write(b"GET /us HTTP/1.1\r\nhost: apress.com\r\n\r\n")
        await writer.drain()
        content = await reader.read(1024**2)
        print(content)

asyncio.run(main())
```

### 工作原理

asyncio 为我们提供了一个名为`asyncio.open_connection`的高级工具，用于在给定端口的 URL 上打开异步流写入器和读取器。

写入器需要正确关闭，以释放连接过程中打开的套接字。

否则，连接双方将保持连接状态（忽略因错误导致的过早断开连接）。

我们可以使用`close`方法关闭写入器，但在等待`wait_closed`这个可等待对象之前，我们不能安全地假设它已关闭。

我们对等待`writer.wait_closed`进行了屏蔽，以防止它被外部取消。

由于我们在`finally`块中关闭并等待写入器，我们可以安全地假设这两个操作都会成功，或者写入器内部引发的异常会向上冒泡。

## 编写循环工作池异步上下文管理器

基于我们已知如何构建一个在离开作用域后同步其内部所有已调度协程的异步上下文管理器，以及如何构建自定义事件循环，我们便知道如何编写一个循环工作池异步上下文管理器，以确保在其作用域离开后，所有`loop.call_*`回调都已执行完毕。

### 解决方案

在第 2 章，“事件循环”中，我们讨论了一种通过编写自己的循环实现来等待循环上同步操作的方法。

你可能还记得学习过`await_callbacks`方法，它需要等待以确保所有计划的处理程序都已完成。

我们将利用相同的循环实现，结合异步上下文管理器协议，来构建一个协程工作池异步上下文管理器。

```
import asyncio
from contextlib import asynccontextmanager
from functools import partial as func

class SchedulerLoop(asyncio.SelectorEventLoop):
    def __init__(self):
        super(SchedulerLoop, self).__init__()
        self._scheduled_callback_futures = []
        self.results = []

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
        return await asyncio.gather(*callback_futs, return_exceptions=True, loop=self)

class SchedulerLoopPolicy(asyncio.DefaultEventLoopPolicy):
    def new_event_loop(self):
        return SchedulerLoop()

@asynccontextmanager
async def scheduler_loop():
    loop = asyncio.get_running_loop()
    if not isinstance(loop, SchedulerLoop):
        raise ValueError("您只能在 SchedulerLoop 上运行 scheduler_loop 异步上下文管理器")
    try:
        yield loop
    finally:
        loop.results = await loop.await_callbacks()

async def main():
    async with scheduler_loop() as loop:
        loop.schedule_soon(print, "This")
        loop.schedule_soon(print, "works")
        loop.schedule_soon(print, "seamlessly")

asyncio.set_event_loop_policy(SchedulerLoopPolicy())
asyncio.run(main())
```

### 它是如何工作的

`scheduler_loop` 是我们的异步上下文管理器，它确保我们正在运行的循环是一个 `SchedulerLoop`。

它在 `__aexit__` 部分/finally 块中等待 `loop.await_callbacks`。

为了使用 `asyncio.run` API 的便利性，我们编写了一个小的 `LoopPolicy`，其中我们重写了 `loop.new_event_loop` 方法以返回一个 `SchedulerLoop` 实例。

接下来，我们运行主协程以查看我们的异步上下文管理器 `scheduler_loop` 的实际效果。

## 编写子进程工作池异步上下文管理器

利用我们已经学到的许多模式，我们可以编写一个异步上下文管理器，该管理器在不同的进程上调度函数，并在我们的事件循环上运行。

### 解决方案

使用 `asyncio.wrap_future` 方法，该方法旨在将 `concurrent.futures.Future` 对象包装成可等待的 `asyncio.Future` 对象，我们可以与多进程包交互。不建议将 `ProcessPoolExecutor` 传递给 `loop.run_in_executor` API（因为配置为使用它的循环在 `loop.close` 时可能会抛出 `OSError`——有关更多信息，请参阅 [`bugs.python.org/issue34073`](https://bugs.python.org/issue34073)）。相反，首选的方法是使用 `asyncio.wrap_future` 和 `executor.submit` API 一起。

```
import asyncio
from concurrent.futures.process import ProcessPoolExecutor
from contextlib import asynccontextmanager
from multiprocessing import get_context, freeze_support

CONTEXT = get_context("spawn")

class AsyncProcessPool:
    def __init__(self, executor, loop=None, ):
        self.executor = executor
        if not loop:
            loop = asyncio.get_running_loop()
        self.loop = loop
        self.pending = []
        self.result = None

    def submit(self, fn, *args, **kwargs):
        fut = asyncio.wrap_future(self.executor.submit(fn, *args, **kwargs), loop=self.loop)
        self.pending.append(fut)
        return fut

@asynccontextmanager
async def pool(max_workers=None, mp_context=CONTEXT,
               initializer=None, initargs=(), loop=None, return_exceptions=True):
    with ProcessPoolExecutor(max_workers=max_workers, mp_context=mp_context,
                             initializer=initializer, initargs=initargs) as executor:
        pool = AsyncProcessPool(executor, loop=loop)
        try:
            yield pool
        finally:
            pool.result = await asyncio.gather(*pool.pending, loop=pool.loop, return_exceptions=return_exceptions)

async def main():
    async with pool() as p:
        p.submit(print, "This works perfectly fine")
        result = await p.submit(sum, (1, 2))
        print(result)
        print(p.result)

if __name__ == '__main__':
    freeze_support()
    asyncio.run(main())
```

### 它是如何工作的

由于 `ProcessPoolExecutor` 有一个返回 `concurrent.futures.Future` 对象的 `submit` 方法，我们可以编写一个 `AsyncProcessPool`，它提供了一个类似提交的方法，该方法通过在返回值上使用 `asyncio.wrap_future` 在事件循环上工作。

通过保存计划的任务，我们可以在异步上下文管理器的 `finally` 块中等待它们。

使用 `asyncio.wrap_future`，我们可以安全地以 asyncio 的方式与子进程计算结果交互。我们可以使用 `asyncio.wait_for` 进行超时或使用 `asyncio.shield`（假设没有取消子进程）来保护它们免受取消。

当我们退出池的作用域时，所有计划的工作都将完成。

此外，如果我们需要在异步上下文管理器的作用域内提供更强的保证，我们可以手动等待它们。