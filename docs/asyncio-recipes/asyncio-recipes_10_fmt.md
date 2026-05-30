# 10. 预防常见的 asyncio 错误

asyncio 自带其自身的错误。例如，您可能会忘记等待协程，编写长时间阻塞的代码，或者遇到数据竞争和死锁。错误可能发生在计划任务、协程和事件循环中。所有这些——加上学习新 API 和概念（如协程和事件循环）的复杂性——可能会使人们不愿意使用 asyncio。在本章中，我们学习常见错误发生的地方以及如何定位它们，标准 asyncio 处理异常的方式，以及当没有相应的 asyncio API 时如何构建自己的解决方案。

## 处理 asyncio 相关的异常

### 问题

在这个例子中，我们发现我们可以在不同的 asyncio 相关场景中拦截我们引发的异常——但并不一定应该这样做。

### 解决方案 #1

通常，异常可以从业务代码和第三方库中冒泡到调用者。异常沿着调用者链向上抛出，直到最外层的帧。由于 asyncio 引入了新的函数和协程调用调度方式，处理相应的异常不再那么直接。在这个解决方案中，我们将探讨如何在协程内部处理异常。

```python
import asyncio
import sys
class MockException(Exception):
    def __init__(self, message):
        self.message = message
    def __str__(self):
        return self.message
async def raiser(text):
    raise MockException(text)
async def main():
    raise MockException("在循环外部捕获到模拟异常。循环不再运行。")
try:
    asyncio.run(main())
except MockException as err:
    print(err, file=sys.stderr)
async def main():
    await raiser("在循环外部捕获到行内模拟异常。循环不再运行。")
try:
    asyncio.run(main(), debug=True)
except MockException as err:
    print(err, file=sys.stderr)
async def main():
    try:
        await raiser("在循环外部捕获到在等待的协程中抛出的模拟异常。" "循环仍在运行。")
    except MockException as err:
        print(err, file=sys.stderr)
asyncio.run(main(), debug=True)
```

### 工作原理

我们将解决方案 #1 和解决方案 #2 分为两部分，一部分是处理在 `loop.call_*` 方法内部抛出的异常，另一部分是处理协程抛出的异常。

对于协程的解决方案很简单。如果你想处理异常，你需要用 `try-except` 块来保护等待。如果没有处理，异常将冒泡到启动你的循环的代码（`asyncio.run` 或更底层的机制）。第一部分定义了一个方便的 `Exception` 类，这使得打印错误更容易：

```python
import asyncio
import sys
class MockException(Exception):
    def __init__(self, message):
        self.message = message
    def __str__(self):
        return self.message
```

我们还定义了一个协程，当我们在等待之间链式调用并出现异常时，它会抛出 `MockException`：

```python
async def raiser(text):
    raise MockException(text)
```

接下来，我们运行我们的 `main` 方法并展示一些行内异常抛出：

```python
async def main():
    raise MockException("在循环外部捕获到模拟异常。循环不再运行。")
```

我们决定从外部捕获异常，这的缺点是循环不再运行：

```python
try:
    asyncio.run(main())
except MockException as err:
    print(err, file=sys.stderr)
```

捕获它很简单，所以我们跳过演示这个情况，并展示一个更有趣的情况，即具有行内 `try-except` 块的链式协程：

```python
async def main():
    try:
        await raiser("在等待的协程外部捕获到抛出的模拟异常。" "循环仍在运行。")
    except MockException as err:
        print(err, file=sys.stderr)
asyncio.run(main(), debug=True)
```

在这里，我们在父协程内部捕获了由 `raiser` 协程抛出的异常。

### 注意

在这种情况下，异常处理之后循环仍在运行。我们在协程被等待的点捕获了异常，这是关键部分。

### 解决方案 #2

在这个解决方案中，我们讨论如何处理在 `loop.call_*` 回调调度方法内部抛出的异常。

```python
import asyncio
import sys
class MockException(Exception):
    def __init__(self, message):
        self.message = message
    def __str__(self):
        return self.message
def raiser_sync(text):
    raise MockException(text)
async def main():
    loop = asyncio.get_running_loop()
    loop.call_soon(raiser_sync, "你不能这样抓住我！")
    await asyncio.sleep(3)
try:
    asyncio.run(main(), debug=True)
except MockException as err:
    print(err, file=sys.stderr)
async def main():
    try:
        loop = asyncio.get_running_loop()
        loop.call_soon(raiser_sync, "你不能这样抓住我！")
    except MockException as err:
        print(err, file=sys.stderr)
finally:
    await asyncio.sleep(3)
asyncio.run(main(), debug=True)
def exception_handler(loop, context):
    exception = context.get("exception")
    if isinstance(exception, MockException):
        print(exception, file=sys.stderr)
    else:
        loop.default_exception_handler(context)
async def main():
    loop: asyncio.AbstractEventLoop = asyncio.get_running_loop()
    loop.set_exception_handler(exception_handler)
    loop.call_soon(raiser_sync, "终于捕获到 loop.call_* 模拟异常！")
asyncio.run(main(), debug=True)
```

### 工作原理

在这个示例中，我们展示了如何捕获由 `loop.call_*` 方法引发的错误。与解决方案 #1 类似，我们定义了我们的样板：

```python
import asyncio
import sys
class MockException(Exception):
    def __init__(self, message):
        self.message = message
    def __str__(self):
        return self.message
def raiser_sync(text):
    raise MockException(text)
```

接下来，我们尝试在不同的点捕获由 `loop.call_soon` 引发的异常（在 `asyncio.run` 调用之外和 `loop.call_soon` 调用处），但都没有成功：

```
async def main():
    loop = asyncio.get_running_loop()
    loop.call_soon(raiser_sync, "你不能这样抓住我！")
    await asyncio.sleep(3)
try:
    asyncio.run(main(), debug=True)
except MockException as err:
    print(err, file=sys.stderr)
async def main():
    try:
        loop = asyncio.get_running_loop()
        loop.call_soon(raiser_sync, "你不能这样抓住我！")
    except MockException as err:
        print(err, file=sys.stderr)
finally:
    await asyncio.sleep(3)
asyncio.run(main(), debug=True)
```

正确捕获 `loop.call_*` 调用的方法是使用 `loop.set_exception_handler` API。我们需要定义一个异常处理器，它将获取当前运行的循环和一个包含以下键值对的 `dict` 对象：

*   `message`: 错误消息
*   `exception`（可选）：异常对象
*   `future`（可选）：`asyncio.Future` 实例
*   `handle`（可选）：`asyncio.Handle` 实例
*   `protocol`（可选）：协议实例
*   `transport`（可选）：传输实例
*   `socket`（可选）：`socket.socket` 实例

我们的简单异常处理器处理我们定义的所有 `MockException`，并在其他情况下将它们传递给 `loop.default_exception_handler`。

如果我们认为我们已经处理了所有非致命异常情况，我们也可以重新抛出异常，但这取决于开发者来决定。

```python
def exception_handler(loop, context):
    exception = context.get("exception")
    if isinstance(exception, MockException):
        print(exception, file=sys.stderr)
    else:
        loop.default_exception_handler(context)
async def main():
    loop: asyncio.AbstractEventLoop = asyncio.get_running_loop()
    loop.set_exception_handler(exception_handler)
    loop.call_soon(raiser_sync, "终于捕获到 loop.call_* 模拟异常！")
asyncio.run(main(), debug=True)
```

### 检测长时间运行的任务

### 问题

协程是 asyncio 的第一级公民。它们使用 `Task` 对象在事件循环中运行。如果我们想知道任务运行了多长时间，该怎么办？

### 解决方案

我们将编写一个 `Task` 包装器，记录我们的任务运行时间，并教会我们的循环创建该类型的实例。

```python
import asyncio
import logging
logging.basicConfig(level=logging.DEBUG)
class MonitorTask(asyncio.Task):
def __init__(self, coro, *, loop):
super().__init__(coro, loop=loop)
self.start = loop.time()
self.loop = loop
def __del__(self):
super(MonitorTask, self).__del__()
self.loop = None
def __await__(self):
it = super(MonitorTask, self).__await__()
def awaited(self):
try:
for i in it:
yield i
except BaseException as err:
raise err
finally:
try:
logging.debug("%r took %s ms to run", self, self.loop.time() - self.start)
except:
logging.debug("Could not estimate endtime of %r")
return awaited(self)
@staticmethod
def task_factory(loop, coro):
task = MonitorTask(coro, loop=loop)
# The traceback is truncated to hide internal calls in # asyncio show only the traceback from user code
if task._source_traceback:
del task._source_traceback[-1]
return task
async def work():
await asyncio.sleep(1)
async def main():
loop = asyncio.get_running_loop()
loop.set_task_factory(MonitorTask.task_factory)
await asyncio.create_task(work())
asyncio.run(main(), debug=True)
```

### 工作原理

首先，我们在 `MonitorTask` 子类中存储当前循环的引用。为了避免循环引用，我们在 `__del__` 中将它设置为 `None`：

```python
class MonitorTask(asyncio.Task):
def __init__(self, coro, *, loop):
super().__init__(coro, loop=loop)
self.start = loop.time()
self.loop = loop
def __del__(self):
super(MonitorTask, self).__del__()
self.loop = None
```

接下来，我们重写 `__await__` 函数，以便在任务完全消耗后调用我们的计时逻辑。为此，我们等待由超类调用返回的可等待对象，并重新抛出可能发生的所有异常。使用 `finally` 块，我们可靠地计时任务何时被等待：

```python
def __await__(self):
it = super(MonitorTask, self).__await__()
def awaited(self):
try:
for i in it:
yield i
except BaseException as err:
raise err
finally:
try:
logging.debug("%r took %s ms to run", self, self.loop.time() - self.start)
except:
logging.debug("Could not estimate endtime of %r")
return awaited(self)
```

### 注意

`for i in it: yield i` 语法与 `yield from` 语句等价，但与 `yield from` 不同，它可以在未用 `asyncio.coroutine` 装饰的函数中语法上使用。

最重要的部分可能是任务工厂。它创建 `MonitorTask` 对象，并截断堆栈跟踪，以便输出仅显示用户代码信息：

```python
@staticmethod
def task_factory(loop, coro):
task = MonitorTask(coro, loop=loop)
# The traceback is truncated to hide internal calls in # asyncio show only the traceback from user code
if task._source_traceback:
del task._source_traceback[-1]
return task
```

接下来，我们通过 `loop.set_task_factory` 在循环上设置我们的任务工厂，并使用 `asyncio.create_task` 创建一个任务。

我们的 `work()` 调用持续时间将通过 `logging` 模块进行记录。

```
async def work():
    await asyncio.sleep(1)
async def main():
    loop = asyncio.get_running_loop()
    loop.set_task_factory(MonitorTask.task_factory)
    await asyncio.create_task(work())
asyncio.run(main(), debug=True)
```

对于更复杂的检测，我们可以使用`asyncio.Task`方法`asyncio.Task.print_stack`或`asyncio.Task.get_stack`。

## 检测长时间运行的回调

### 问题

为日常用例（如检测长时间运行的回调）编写自定义任务类太复杂了。

### 解决方案

我们可以使用一个更简单的 API 来检测长时间运行的回调（通过`loop.call_*`调度）。asyncio 原生提供其循环中的`slow_callback_duration`属性，以实现与上一个示例相同的效果。

```python
import asyncio
import time

def slow():
    time.sleep(1.5)

async def main():
    loop = asyncio.get_running_loop()
    # This will print a debug message if the call takes more than 1 second
    loop.slow_callback_duration = 1
    loop.call_soon(slow)

asyncio.run(main(), debug=True)
```

### 工作原理

使用`loop.slow_callback_duration`属性，我们控制在多少秒的阈值下循环打印长时间运行的回调的堆栈跟踪。此示例将通知我们我们的`slow()`回调超过了阈值，并在`stderr`上打印出信息。

## 构建协程调试宏库

### 问题

利用我们对 asyncio 中错误处理的知识，我们想要编写一个小型库，帮助我们找到在协程中发生的异常。

### 解决方案

为此解决方案，我们在三个地方使用`pdb`模块：

*   在所有未捕获的异常周围的`except`子句中注入`pdb.post_mortem`

*   在调用之前注入`pdb.set_trace`

*   在调用之后注入`pdb.set_trace`

我们调试宏库的设计目标是：

*   不要对我们的代码造成侵扰，即尽可能少地编写用于调试的代码

*   （几乎）如果没有启用调试机制，则没有执行速度惩罚，以避免时间相关错误被混淆

```python
import argparse
import inspect
import os
import pdb
from functools import wraps
import asyncio

def get_asyncio_debug_mode_parser():
    parser = argparse.ArgumentParser()
    parser.add_argument("--asyncio-debug", action="store_true", dest="__asyncio_debug__", default=False)
    return parser

def is_asyncio_debug_mode(parser=get_asyncio_debug_mode_parser()):
    return parser and parser.parse_args().__asyncio_debug__ or os.environ.get("CUSTOM_ASYNCIO_DEBUG")

__asyncio_debug__ = is_asyncio_debug_mode()

def post_mortem(f):
    if not __asyncio_debug__:
        return f
    if inspect.isasyncgenfunction(f):
        @wraps(f)
        async def wrapper(*args, **kwargs):
            try:
                async for payload in f(*args, **kwargs):
                    yield payload
            except BaseException as err:
                pdb.post_mortem()
                raise err
    else:
        @wraps(f)
        async def wrapper(*args, **kwargs):
            try:
                return await f(*args, **kwargs)
            except BaseException as err:
                pdb.post_mortem()
                raise err
    return wrapper

def pre_run(f):
    if not __asyncio_debug__:
        return f
    if inspect.isasyncgenfunction(f):
        @wraps(f)
        async def wrapper(*args, **kwargs):
            pdb.set_trace()
            async for payload in f(*args, **kwargs):
                yield payload
    else:
        @wraps(f)
        async def wrapper(*args, **kwargs):
            pdb.set_trace()
            return await f(*args, **kwargs)
    return wrapper

def post_run(f):
    if not __asyncio_debug__:
        return f
    if inspect.isasyncgenfunction(f):
        @wraps(f)
        async def wrapper(*args, **kwargs):
            async for payload in f(*args, **kwargs):
                yield payload
            pdb.set_trace()
    else:
        @wraps(f)
        async def wrapper(*args, **kwargs):
            result = await f(*args, **kwargs)
            pdb.set_trace()
            return result
    return wrapper

@post_mortem
async def main():
    raise Exception()

asyncio.run(main())
```

### 工作原理

我们将使用装饰器解决方案，可以通过命令行参数`--asyncio-debug`或通过名为`CUSTOM_ASYNCIO_DEBUG`的环境变量启用，我们将将其保存在新标志`__asyncio_debug__`中。

为此，我们定义了两个辅助方法，提供必要的解析器并按列表顺序检查命令行参数/环境变量：

```python
def get_asyncio_debug_mode_parser():
    parser = argparse.ArgumentParser()
    parser.add_argument("--asyncio-debug", action="store_true", dest="__asyncio_debug__", default=False)
    return parser

def is_asyncio_debug_mode(parser=get_asyncio_debug_mode_parser()):
    return parser and parser.parse_args().__asyncio_debug__ or os.environ.get("CUSTOM_ASYNCIO_DEBUG")
```

### 注意

Python 中有一个名为`__debug__`的内置常量。它是一个全局可访问的只读变量，用于实现`assert`机制。默认值为`True`，可以通过`-O` Python 解释器标志将其设置为`False`。我们决定不使用此机制，因为许多第三方库在生产代码中错误地使用`assert`语句作为不变量。因此，使用此机制（即`-O`标志）将使它们的代码不可用。

我们通过调用`is_asyncio_debug_mode`初始化`__asyncio_debug__`全局变量：

```python
__asyncio_debug__ = is_asyncio_debug_mode()
```

接下来，我们编写一个尊重`__asyncio_debug__`标志的协程/异步生成器装饰器。本质上，它捕获所有未被捕获的异常，并使用`pdb.post_mortem`给我们一个进入抛出`BaseException`子类实例的协程的壳。

在这里，如果`__asyncio_debug__`为`False`，我们只返回协程：

```python
def post_mortem(f):
    if not __asyncio_debug__:
        return f
```

对于异步生成器函数，我们使用`async for`来委托它，并用带有我们的`pdb.post_mortem`调用的`try-except`块来包装它。

我们重新抛出异常，以不修改协程的行为。

```
if inspect.isasyncgenfunction(f):
@wraps(f)
async def wrapper(*args, **kwargs):
try:
async for payload in f(*args, **kwargs):
yield payload
except BaseException as err:
pdb.post_mortem()
raise err
```

非常相似，我们使用 `await` 语句消费协程，但在异常上调用 `pdb.post_mortem()`：

```
else:
@wraps(f)
async def wrapper(*args, **kwargs):
try:
return await f(*args, **kwargs)
except BaseException as err:
pdb.post_mortem()
raise err
return wrapper
```

我们的 `@pre_run` 装饰器在消费异步生成器或协程函数之前调用 `pdb.set_trace`。

除此之外，机制与 `@post_mortem` 装饰器的机制相同：

```
def pre_run(f):
if not __asyncio_debug__:
return f
if inspect.isasyncgenfunction(f):
@wraps(f)
async def wrapper(*args, **kwargs):
pdb.set_trace()
async for payload in f(*args, **kwargs):
yield payload
else:
@wraps(f)
async def wrapper(*args, **kwargs):
pdb.set_trace()
return await f(*args, **kwargs)
return wrapper
```

如果我们对消费协程/异步生成器后的状态感兴趣，我们可以使用 `@post_run` 装饰器。在这里，我们可以看到我们的 `@post_mortem` 装饰器的作用：

```
@post_mortem
async def main():
raise Exception()
asyncio.run(main())
```

我们发现自己在抛出异常的帧中：

```
/tmp/preventing_common_asyncio_mistakes.py(94)main()
-> raise Exception()
(Pdb)
```

## 为 Asyncio 编写测试

### 问题

我们不能依赖并发执行的 asyncio 程序的执行顺序遵循指令的顺序。并发访问资源的效果，如竞争条件、时间相关现象等，在 asyncio 应用程序中容易发生，并且不能被“不了解”协程的测试措施所覆盖。

### 解决方案

在本章的上下文中，“软件测试”一词是指“能够确定性地断言其他软件按指定方式行为的软件”。软件测试可以在许多层面上进行，如下（按粒度降序排列）：

*   单元测试

*   集成测试

*   系统测试

所有这些都有共同的目标，即它们都想“确定性地断言其他软件按指定方式行为”。在这里，我们将重点关注 *单元测试* 的作用，因为它是最常见的。

在并发的情况下，选择测试必须确保的正确断言变得更加关键。此外，它以某种方式决定了并发代码的编写方式。它暗示了需要保持不变量的需求，这些不变量无论程序的并发性质如何都保持为真。例如，测试并发程序的计时相关属性对于确保其正确性没有太大意义。

为了帮助我们做到这一点，我们可以使用像 `pytest`、`pytest-asyncio`、`doctest` 和 `asynctest` 这样的包。为此解决方案，我们编写了自己的 `unittest.TestCase` 子类，允许我们测试协程。我们还学习了如何处理协程周围的 `unittest.mock.patch` API，以拦截对 `asyncio.sleep` 或 `stdout` 输出的调用。

```
import asyncio
import functools
from io import StringIO
from unittest import TestCase, main as unittest_main
from unittest.mock import patch
def into_future(arg, *, loop=None):
fut = (loop or asyncio.get_running_loop()).create_future()
fut.set_exception(arg) if isinstance(arg, Exception) else fut.set_result(arg)
return fut
class AsyncTestCase(TestCase):
def __getattribute__(self, name):
attr = super().__getattribute__(name)
if name.startswith('test') and asyncio.iscoroutinefunction(attr):
return functools.partial(asyncio.run, attr())
else:
return attr
class AsyncTimer:
async def execute_timely(self, delay, times, f, *args, **kwargs):
for i in range(times):
await asyncio.sleep(delay)
(await f(*args, **kwargs)) if asyncio.iscoroutine(f) else f(*args, **kwargs)
class AsyncTimerTest(AsyncTestCase):
async def test_execute_timely(self):
times = 3
delay = 3
with  patch("asyncio.sleep", return_value=into_future(None)) as mock_sleep, \
patch('sys.stdout', new_callable=StringIO) as mock_stdout:
async_timer = AsyncTimer()
await async_timer.execute_timely(delay, times, print, "test_execute_timely")
mock_sleep.assert_called_with(delay)
assert mock_stdout.getvalue() == "test_execute_timely\ntest_execute_timely\ntest_execute_timely\n"
if __name__ == '__main__':
unittest_main()
```

### 如何工作

我们将从我们的 `import`s 开始：

```
import asyncio
import functools
```

我们导入 `functools` 以启用 `TestCase` 子类运行协程测试方法。

```
from io import StringIO
StringIO 将用于拦截 stdout 输出。
from unittest import TestCase, main as unittest_main
```

我们导入 `TestCase` 类以提供一个异步的，可以测试协程方法的类。我们还导入 `unittest.main` 并将其别名为 `unittest_main`，以便将其放入 `if __name__ == '__main__'` 保护中。每次这个类作为第一个脚本被调用时，所有我们的测试用例都将运行。

```
from unittest.mock import patch
```

我们还导入 `unittest.mock.patch` 函数，我们将使用它来拦截 `asyncio.sleep` 和打印到 `stdout` 的所有内容。接下来，我们编写一个辅助函数，它将一个参数包装成一个 future，我们将使用它来模拟 `asyncio.sleep`。

```
def into_future(arg, *, loop=None):
fut = (loop or asyncio.get_running_loop()).create_future()
fut.set_exception(arg) if isinstance(arg, Exception) else fut.set_result(arg)
return fut
```

`unittest` 模块的 `TestCase` 类通过声明以 `test` 开头的同步方法提供单元测试的 API。目前不能使用协程方法。因此，我们子类化 `TestCase` 类以能够拦截对相应测试方法的每个属性访问。如果用户尝试访问以 `"test"` 开头的 `AsyncTestCase` 类的方法，我们需要将请求的方法包装成一个部分，该部分可以以同步方式调度协程。为此，我们使用 `functools.partial` 提供一个可调用的对象，该对象将协程包装在 `asyncio.run` 内部。

```python
class AsyncTestCase(TestCase):
    def __getattribute__(self, name):
        attr = super().__getattribute__(name)
        if name.startswith('test') and asyncio.iscoroutinefunction(attr):
            return functools.partial(asyncio.run, attr())
        else:
            return attr
```

接下来，我们编写一个简单的类，称为 `AsyncTimer`，我们将对其进行单元测试。该类只有一个方法，称为 `execute_timely`，它通过 `asyncio.sleep` 在调用之间添加延迟来多次调度（协程）函数。`execute_timely` 接受函数、协程函数以及传递给函数的参数（传递给计划的协程函数/函数）。该方法具有参数，可以调整函数/协程函数被调用的频率以及延迟的长度，称为 `delay` 和 `times`。

```python
class AsyncTimer:
    async def execute_timely(self, delay, times, f, *args, **kwargs):
        for i in range(times):
            await asyncio.sleep(delay)
            (await f(*args, **kwargs)) if asyncio.iscoroutine(f) else f(*args, **kwargs)
```

接下来，我们编写一个 `AsyncTestCase` 子类来测试 `AsyncTimer`。我们将该子类称为 `AsyncTimerTest`。由于我们已经修改了 `AsyncTestCase` 内部的 `__getattribute__` 的行为，将我们的 `AsyncTestCase` 类上的所有测试协程方法包装成部分，因此我们可以在 `test_execute_timely` 内部使用 `await` 关键字与 `asyncio.run`。在名称前加上 `test` 确保如果我们在该文件上调用单元测试运行器，则将执行测试。

```python
class AsyncTimerTest(AsyncTestCase):
    async def test_execute_timely(self):
        times = 3
        delay = 3
```

我们声明类和测试协程方法，并设置两个变量，这些变量确定传递的（协程）函数被调度的频率以及时间间隔。

```python
with patch("asyncio.sleep", return_value=into_future(None)) as mock_sleep, \
     patch('sys.stdout', new_callable=StringIO) as mock_stdout:
    async_timer = AsyncTimer()
    await async_timer.execute_timely(delay, times, print, "test_execute_timely")
```

使用 `unittest.mock.patch`，我们现在可以拦截对 `asyncio.sleep` 的所有调用。为此，我们需要我们的模拟函数的返回值是可等待的，因为 `asyncio.sleep` 正在被 `AsyncTimer.execute_timely` 等待。我们传递的 `return_value` 是一个空的 future，其中结果已经设置（在这种情况下，它是 `None`，因为 `asyncio.sleep` 的返回值没有被使用）。为什么？因为当 future 上的结果已经设置时，在等待它时将立即返回。结果是，等待我们修补的 `asyncio.sleep` 版本会导致 `await asyncio.sleep` 直接返回。接下来，我们修补 `sys.stdout` 以成为 `StringIO` 实例。这样，我们可以拦截所有打印的调用：

```python
mock_sleep.assert_called_with(delay)
assert mock_stdout.getvalue() == "test_execute_timely\ntest_execute_timely\ntest_execute_timely\n"
```

使用我们的模拟对象，我们现在可以断言 `asyncio.sleep` 确实以 `delay` 秒被调用，并且 `test_execute_timely\ntest_execute_timely` 被打印了三次到 `stdout`。

```python
if __name__ == '__main__':
    unittest_main()
```

最后但同样重要的是，我们调用了我们的别名的 `unittest.main` 函数，使其更容易运行单元测试。我们只需要运行此文件，我们的测试用例就会被发现。

## 为 Pytest 编写测试（使用 Pytest-Asyncio）

### 问题

我们希望用更少的样板代码编写 asyncio 的单元测试。

### 解决方案

Python 3 包含了 `unittest` 标准库模块，它为我们提供了编写 Python 语言单元测试的接口。Pytest 是一个第三方包，它帮助我们用更少的样板代码编写单元测试。使用 Pytest 和 pytest-asyncio，我们将创建一个简单的示例来测试协程。

您需要通过您选择的包管理器安装 pytest。例如，通过 `pip` 或 `pipenv`：

```bash
pip3 install pytest==3.8.0
pip3 install pytest-asyncio==0.9.0
# 或
pipenv install pytest==3.8.0
pipenv install pytest-asyncio==0.9.0
```

```python
import asyncio
import sys
from types import SimpleNamespace
import pytest

def check_pytest_asyncio_installed():
    import os
    from importlib import util
    if not util.find_spec("pytest_asyncio"):
        print("您需要先安装 pytest-asyncio！", file=sys.stderr)
        sys.exit(os.EX_SOFTWARE)

async def return_after_sleep(res):
    return await asyncio.sleep(2, result=res)

async def setattr_async(loop, delay, ns, key, payload):
    loop.call_later(delay, setattr, ns, key, payload)

@pytest.fixture()
async def loop():
    return asyncio.get_running_loop()

@pytest.fixture()
def namespace():
    return SimpleNamespace()

@pytest.mark.asyncio
async def test_return_after_sleep():
    expected_result = b'expected result'
    res = await return_after_sleep(expected_result)
    assert expected_result == res

@pytest.mark.asyncio
async def test_setattr_async(loop, namespace):
    key = "test"
    delay = 1.0
    expected_result = object()
    await setattr_async(loop, delay, namespace, key, expected_result)
    await asyncio.sleep(delay)
    assert getattr(namespace, key, None) is expected_result

if __name__ == '__main__':
    check_pytest_asyncio_installed()
    pytest.main(sys.argv)
```

### 如何工作

我们定义了一个辅助函数，用于断言我们已经安装了 `pytest-asyncio` 插件：

```
def check_pytest_asyncio_installed():
    import os
    from importlib import util
    if not util.find_spec("pytest_asyncio"):
        print("您需要先安装 pytest-asyncio！", file=sys.stderr)
        sys.exit(os.EX_SOFTWARE)
```

它检查模块是否存在，而不通过 `importlib` 导入。

接下来，我们定义我们想要测试的协程函数：

```
async def return_after_sleep(res):
    return await asyncio.sleep(2, result=res)
async def write_async(loop, delay, ns, key, payload):
    loop.call_later(delay, setattr, ns, key, payload)
```

`@pytest.fixture` 装饰器允许我们在每次新的运行中将参数注入到测试函数中。

使用 `pytest-asyncio` 模块，它还支持协程函数：

```
@pytest.fixture()
async def loop():
    return asyncio.get_running_loop()
```

由于它在运行循环的上下文中运行，我们可以通过 `asyncio.get_running_loop` 查询运行循环并将其注入到我们的测试函数中。我们的第一个简单测试断言我们函数的返回值等于给定的输入：

```
@pytest.mark.asyncio
async def test_return_after_sleep():
    expected_result = b'expected result'
    res = await return_after_sleep(expected_result)
    assert expected_result == res
```

接下来，我们确保我们的 `write_async` 函数确实在给定的延迟后异步地设置了一个属性。为了等待延迟，我们使用 `asyncio.sleep` 而不是 `time.sleep` 以防止阻塞协程。在延迟之后，我们断言属性确实被设置。

```
@pytest.mark.asyncio
async def test_setattr_async(loop, namespace):
    key = "test"
    delay = 1.0
    expected_result = object()
    await setattr_async(loop, delay, namespace, key, expected_result)
    await asyncio.sleep(delay)
    assert getattr(namespace, key, None) is expected_result
```

为了使此示例更容易执行，我们定义了一个 `__main__` 钩子以简化脚本使用：

```
if __name__ == '__main__':
    check_pytest_asyncio_installed()
    pytest.main(sys.argv)
```

## 为 Asynctest 编写测试

### 问题

此示例解决了如何知道您的协程是否被等待以及使用哪些参数等问题。

### 解决方案

经验丰富的 Python 程序员知道标准库模块 `unittest` 提供了一个补丁上下文管理器，可以帮助模拟对象和函数。第三方模块 `asynctest` 提供了一个 `CoroutineMock` 对象（以及其他功能），我们可以使用它来将我们的协程与 `unittest` 模拟 API 集成。为此示例，您需要通过您选择的包管理器安装它，例如 `pip` 或 `pipenv`：

```
pip3 install asynctest==0.12.2
# 或者
pipenv install asynctest==0.12.2
```

使用 `asynctest` 模块的 `CoroutineMock` 对象和 `unittest` 模块的模拟上下文管理器，我们可以拦截对协程对象的调用及其返回值。

```
import sys
from unittest.mock import patch
import asynctest
import pytest

def check_pytest_asyncio_installed():
    import os
    from importlib import util
    if not util.find_spec("pytest_asyncio"):
        print("您需要先安装 pytest-asyncio！", file=sys.stderr)
        sys.exit(os.EX_SOFTWARE)

async def printer(*args, printfun, **kwargs):
    printfun(*args, kwargs)

async def async_printer(*args, printcoro, printfun, **kwargs):
    await printcoro(*args, printfun=printfun, **kwargs)

@pytest.mark.asyncio
async def test_printer_with_print():
    text = "Hello world!"
    dict_of_texts = dict(more_text="这是一个嵌套文本！")
    with patch('builtins.print') as mock_printfun:
        await printer(text, printfun=mock_printfun, **dict_of_texts)
        mock_printfun.assert_called_once_with(text, dict_of_texts)

@pytest.mark.asyncio
async def test_async_printer_with_print():
    text = "Hello world!"
    dict_of_texts = dict(more_text="这是一个嵌套文本！")
    with patch('__main__.printer', new=asynctest.CoroutineMock()) as mock_printfun:
        await async_printer(text, printcoro=mock_printfun, printfun=print, **dict_of_texts)
        mock_printfun.assert_called_once_with(text, printfun=print, **dict_of_texts)

if __name__ == '__main__':
    check_pytest_asyncio_installed()
    pytest.main(sys.argv)
```

### 如何工作

我们跳过了 `check_pytest_asyncio_installed` 辅助函数，因为我们已经在上面的示例中定义了该函数。首先，我们定义要测试的协程函数。

### 注意

我们设计了 `helper` 协程函数来展示如何使用 `asynctest.CoroutineMock`，但它的用途仅限于此。

在这里，我们基本上将所有参数几乎未做修改地传递给 `printfun`（除了不展开 `kwargs`）：

```
async def printer(*args, printfun, **kwargs):
    printfun(*args, kwargs)
```

对于 `async_printer`，类似如下：

```
async def async_printer(*args, printcoro, printfun, **kwargs):
    await printcoro(*args, printfun=printfun, **kwargs)
```

我们知道从上一节中，我们可以使用 `pytest-asyncio` 插件在 pytest 中运行协程测试函数：

```
@pytest.mark.asyncio
async def test_printer_with_print():
    text = "Hello world!"
    dict_of_texts = dict(more_text="这是一个嵌套文本！")
```

使用 `unittest.patch`，我们可以模拟内置的 `print`。使用标识符 `builtins.print`，我们可以使用存储在 `builtins` 模块中的实例，并将其（而不是 `print`）作为 `printfun` 参数传递。

`mock_printfun` 是一个代理对象，它将调用委托给原始实现，并公开我们可以使用的方法来查看其内部发生了什么。例如，我们使用 `mock.assert_called_once_with` 方法来查看 `mock_printfun` 是否确实以我们期望的方式传递了参数：

```python
with patch('builtins.print') as mock_printfun:
    await printer(text, printfun=mock_printfun, **dict_of_texts)
    mock_printfun.assert_called_once_with(text, dict_of_texts)
```

我们可以类似地检查协程情况，如果参数传递正确，可以通过将 `asynctest.CoroutineMock` 实例传递给路径函数：

```python
with patch('__main__.printer', new=asynctest.CoroutineMock()) as mock_printfun:
```

### 注意

我们需要将打印机命名为 `__main__.printer`，因为我们已经在同一文档中定义了该函数，并且使用了用于运行的脚本。

在等待 `async_printer` 之后，我们可以检查被修补的协程 `mock_printfun` 是否确实以正确的参数被调用：

```python
await async_printer(text, printcoro=mock_printfun, printfun=print, **dict_of_texts)
mock_printfun.assert_called_once_with(text, printfun=print, **dict_of_texts)
```

`asynctest.CoroutineMock` 暴露了更多的 API，您可以在官方 GitHub 页面上找到它们，网址为 `https://github.com/Martiusweb/asynctest`。

## 为 Doctest 编写测试

### 问题

我们希望在 Python 文档字符串中内联编写交互式测试。

### 解决方案

Doctest 是标准库中的一个整洁工具，但在 Python 开发者中并不太知名。它提供了一个方便的接口，可以在 Python 文档字符串中内联编写交互式测试。根据文档，它的用途有三：

*   检查模块的文档字符串是否最新

*   执行回归测试

*   为包编写交互式教程文档

在这个解决方案中，将使用 `doctest` 模块来测试名为 `complicated` 的函数。

```python
async def complicated(a,b,c):
    """
    >>> import asyncio
    >>> asyncio.run(complicated(5,None,None))
    True
    >>> asyncio.run(complicated(None,None,None))
    Traceback (most recent call last):
    ...
    ValueError: This value: None is not an int or larger than 4
    >>> asyncio.run(complicated(None,"This","will be printed out"))
    This will be printed out
    :param a: 此参数控制返回值
    :param b:
    :param c:
    :return:
    """
    if isinstance(a,int) and a > 4:
        return True
    elif b and c:
        print(b,c)
    else:
        raise ValueError(f"This value: {a} is not an int or larger than 4")

if __name__ == "__main__":
    import doctest
    doctest.testmod()
```

### 工作原理

由于 `doctest` 模拟了交互式解释器，我们无法在其中直接使用 `awaits`。相反，我们可以在需要 `await` 的地方使用 `asyncio.run`。

首先，我们导入 asyncio：

```python
"""
>>> import asyncio
"""
```

然后，我们使用 `asyncio.run` 来安排协程（由于它返回返回值，因此我们将结果写入下一行）：

```python
>>> asyncio.run(complicated(5,None,None))
True
```

在异常的情况下，我们写入以下内容：

```python
Traceback (most recent call last):
...
```

然后是异常的表示（由 `__repr__` 提供）：

```python
ValueError: This value: None is not an int or larger than 4
```

接下来，一些重要的便利代码用于在作为脚本运行文件时运行该文件的文档测试：

```python
if __name__ == "__main__":
    import doctest
    doctest.testmod()
```

### 索引

### A

`AbstractEventLoop` 类 `aclose` `acquire` `add_locked_with_delay` `__aenter__` `__aexit__` `agen` `__aiter__` `__anext__` `approach` `as_completed` `as` directive `asend` `ast` async comprehensions `asynccontextmanager` `@asynccontextmanager` `async def` `async for` async generators asynchronous context manager `asyncify` `asyncio` `asyncio.AbstractEventLoop` `asyncio.all_tasks()` `asyncio.BaseTransport` `asyncio.BoundedSemaphore` `asyncio.BufferedProtocol` `asyncio.CancelledError` `@asyncio.coroutine` `asyncio.create_task` `asyncio.DatagramProtocol` `asyncio.ensure_future` `asyncio.Future` `asyncio.gather` `return_exceptions` `asyncio.get_child_watcher` `asyncio.get_event_loop` `asyncio.iscoroutine` `asyncio.iscoroutinefunction` `asyncio.Lock` `asyncio.new_event_loop` `asyncio.open_connection` `asyncio.open_unix_connection` `asyncio.Protocol` `asyncio.Queue` `asyncio.QueueFull` `asyncio.run` `asyncio.SelectorEventLoop` `asyncio.Semaphore` `asyncio.set_event_loop` `asyncio.shield` `asyncio.sleep` `asyncio.start_server` `asyncio.start_unix_server` `asyncio.StreamReader` `asyncio.StreamWriter` `asyncio.SubprocessProtocol` `asyncio.TimeoutError` `asyncio.Transport` `asyncio.transports.SubprocessTransport` `asyncio.wait` `asyncio.ALL_COMPLETED` `asyncio.FIRST_COMPLETED` `asyncio.FIRST_EXCEPTION` `return_when` `asyncio.wait_for` `asyncio.WindowsProactorEventLoopPolicy` `asynctest` `asynctest.CoroutineMock` `async with` `async with cond` `await` `awaitable` `await asyncio.create_subprocess_exec` `ayncio.wait_for`

### B

`BaseEventLoop` 类 `BaseEventLoop.shutdown_asyncgens` `BaseEvent.shutdown_asyncgens` `blocking` `busy loops` `bytecode`

### C


### D

`decorator` `inspect.isasyncgenfunction` `DefaultLoopPolicy` deprecated asyncio coroutine passing loop parameter `yield from` `doctest` `asyncio.run`

### E

`event.is_set` Event loops `AbstractEventLoop` class in asyncio states `BaseEventLoop` class coroutines nesting callbacks OS specific patterns `event.set()` `event.wait()` `executor` `expected_result`

### F

`fork` `freeze_support` `FTP` `functools.partial` `Future` `future.add_done_callback` `Future.exception`

### G

`GatheringFuture` generator-based coroutine `GeneratorExit` `GIL`

### H

`hbmqtt` `HTTP` `HTTPS` `HTTP server` `httptools` `httptools.HttpRequestParser`

### I, J

`inspect.isawaitable` interfacing with other event loops and futures Interpreter availability performance I/O roundtrip times `IP`

### K

`KeyboardInterrupt`

### L

`Linux` Liveness locked `loop` `loop.call_at` `loop.call_later` `loop.call_soon` `loop.call_soon_threadsafe` `loop.connect_accepted_socket` `loop.connect_read_pipe` `loop.connect_write_pipe` `loop.create_connection` `loop.create_datagram_endpoint` `loop.create_server` `loop.create_task` method `loop.create_unix_connection` `loop.create_unix_server` `loop_factory` `loop.getaddrinfo` `LoopPolicy` `DefaultLoopPolicy` `loop.run_forever` `loop.run_in_executor` `loop.run_until_complete` `loop.run_until_complete/loop.run_forever` `loop.shutdown_asyncgens` `loop.subprocess_exec` `loop.subprocess_shell`

### M

`MacOS` `mainthread` `malloc` `pymalloc` `PyMem_Malloc` `tracemalloc` `Mosquitto` `MQTT client` topics `multiprocessing` `get_context` `Pool` `multiprocessing.Queue` mutual exclusion mutual exclusive access

### N

native coroutine Nesting callbacks `next`

### O

`OpenSSH` operator precedence `os.register_at_fork` overview

### P

passing loop parameter `patch` `mock` `pdb.post_mortem` `pdb.set_trace` `pickle` `Pickleable` `pool.apply_async` precedence `ProactorEventLoop` `Process` `process.communicate` `ProcessPoolExecutor` `process.returncode` Profiling `ProfilerClient` `ProfilerServer` `valgrind` `Protocol` close `connection_made` `data_received` `peername` timeout publish-subscribe `_PyAsyncGenWrappedValue` `pytest` decorator `pytest-asyncio` `@pytest.fixture` `@pytest.mark.asyncio`

### Q

`queue.get_nowait()` `queue.join`

### R

`read` `readlines` refactoring release `return_exceptions` RPC system `Runnable` async comprehensions async context managers async generators coroutines subprocesses tasks running a `loop` `RuntimeError`

### S

Safety schedule callback `SchedulerLoop` `SchedulerLoopPolicy` `SelectorEventLoop` `Selectors module` Setuptools and Pip `SFTP` side effect `SIGCHLD` `SIGINT` signal handler `SIGTERM` single core `spawn` `SSH` state machine `StatisticDiff` `StopAsyncIteration` stop/close `loop` `StopIteration` `StringIO` subprocess multi OS support `Sync` `sync.schedule_coro` synchronization `SyntaxError` `syscall` `sys.platform` `sys.set_coroutine_origin_tracking_depth`

### T

`task` `TCP` testing `pytest` `threading` `threading.Thread` `threading.Thread.join` `ThreadPoolExecutor` threadsafe `loop.call_soon_threadsafe` timeout time profiling `time.sleep` `TLS` `Token` `traceback` `tracemalloc` `tracemalloc.filter_traces` `tracemalloc.start` `tracemalloc.stop` `tracemalloc.take_snapshot` `tracemalloc.Filter` `TypeError` `typing.Coroutine`

### U, V

`UDP` `UNIX` `urllib3` `urllib3.PoolManager`

### W, X

`wait_for` waiting on condition `asyncio.Condition` synchronization primitive `waitpid(2)` `watcher.attach_loop` `while True` `Windows` Python version `worker` `wrap_async` `wrap_in_asyngen` `write` `writer.close` `writer.drain` `writer.wait_closed`

### Y, Z

`yield from`
