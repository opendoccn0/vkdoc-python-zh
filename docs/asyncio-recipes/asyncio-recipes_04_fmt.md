# 4. 使用异步生成器

让我们回顾一下传统生成器试图解决的问题。

我们有一个复杂的计算，可以迭代执行，并且对每一步的子结果都感兴趣。当然，我们可以预先计算所有值直到所需的值。但这意味着我们必须等待达到所需的值，才能返回一个预先填充了之前子结果的值集合。这是因为从函数返回意味着我们会失去它直到那个点所持有的所有“上下文”。

幸运的是，Python 提供了原生且干净的生成器 API，能够在不丢失生成器函数的“上下文”的情况下返回子结果/值。关于*生成器*模式仍然存在一个问题。如果子结果的计算是独立的，我们就不必要地按照 `yield` 调用的顺序提供结果。

这是由于我们的生成器以同步方式工作。如果我们异步计算步骤，并始终返回已完成的计算结果作为下一个值，我们基本上就有了异步生成器的框架。

## 编写异步生成器

### 问题

当需要异步生成一系列值并且构造函数表现得像迭代器时，可以使用异步生成器。

### 解决方案

异步生成器是（同步）生成器的逻辑扩展。异步生成器迭代器受异步迭代器协议的约束。异步迭代器协议可以通过提供 `__aiter__` 方法以及 `__anext__` 协程方法或编写异步生成器函数来实现。

`__aiter__` 方法返回异步迭代器，是同步的。

`__anext__` 协程方法返回一个 *awaitable* 对象，它使用 `StopIteration` 异常来“yield”值，并使用 `StopAsyncIteration` 异常来表示迭代结束。异步生成器函数看起来像原生的协程 `/async-def` 函数，并返回一个异步生成器迭代器。因此，它们可以包含“yield”表达式来产生可以被 `async-for` 循环消费的值。

为了演示如何编写异步生成器函数，我们将编写一个异步生成器，它生成随机数并在指定时间内将控制权交还给事件循环。

```python
import random
import asyncio
async def random_number_gen(delay,start,end):
while True:
yield random.randint(start,end)
await asyncio.sleep(delay)
```

### 工作原理

异步随机数生成器编写的方式与同步生成器一样。

您通过起始和结束参数传递一个间隔，它将使用 `random` 模块生成随机整数。

关键是协程在生成数字后会在事件循环中暂停 `delay` 秒，以防止阻塞其他协程。

这意味着 `random_number_gen` 的消费者需要是无序的——也就是说，它们在哪个消费者先完成或最后完成方面相互独立。

如果您更喜欢有序但不阻塞的方案，请删除 `await asyncio.sleep(delay)` 和 `delay` 参数——这将与同步生成器等效。

## 运行异步生成器

### 问题

异步生成器不能像正常协程那样被等待。本节展示了它们如何运行。

### 解决方案

有两种方式可以消费异步生成器：

*   使用异步 `for` 循环

*   通过对它使用 `asend` 和 `aclose` 协程手动与异步生成器交互

第一种选项更高级，您希望在生产环境中运行。可能会有一些原因让您决定不这样做。例如，将异步生成器用作可暂停/可恢复的协程，您可以在调度后向其提供数据，并保留上下文/状态。我们将在状态机部分使用此功能。

```python
import random
import asyncio
async def random_number_gen(delay,start,end):
while True:
yield random.randint(start,end)
await asyncio.sleep(delay)
async def main():
async for i in random_number_gen(1,0,100):
print(i)
try:
print("Starting to print out random numbers...")
print("Shut down the application with Ctrl+C")
asyncio.run(main())
except KeyboardInterrupt:
print("Closed the main loop..")
```

### 工作原理

为了演示如何运行异步生成器，我们在 `main` 协程中运行我们的示例 `random_number_gen`。我们通过 `asyncio.run` 调度 `main` 协程，并确保我们可以捕获 `KeyboardInterrupt` 以有退出循环的方法。`asyncio.run` 清理尚未完成执行的异步生成器（例如基于 `while-True-loop` 的 `random_number_gen` 异步生成器）。

## 在异步推导式中包装异步生成器

### 问题

异步生成器增强了可以在推导式中消费的生成器。同样，您可以在异步推导式中消费异步生成器。

### 解决方案

为了演示如何将异步生成器包装在异步推导式中，我们将编写一个非阻塞的多服务器 HTTP 客户端，它可以无缝地请求多个 URL 的内容，仅使用标准库组件。

我们在生成非阻塞请求对象的部分使用异步推导式，该部分使用 `loop.run_in_executor` API。我们使用 `urllib3` 作为阻塞 HTTP 客户端库，我们将将其异步化。因此，您需要通过您选择的包管理器安装 `certifi` 和 `urllib3` 包。例如，通过 `pip` 或 `pipenv`，您可以使用：

```
pip3 install urllib3==1.23
pip3 install certifi==2018.04.16
# 或
pipenv install urllib3==1.23
pipenv install certifi==2018.04.16
```

### 注意

在这个例子中，我们使用 `certifi` 模块来收集我们可以用于查询 TLS 加密的网站的根证书。

```
import asyncio
import functools
from concurrent.futures.thread import ThreadPoolExecutor
import sys
import certifi
import urllib3

async def request(poolmanager: urllib3.PoolManager,
                  executor,
                  *,
                  method="GET",
                  url,
                  fields=None,
                  headers=None,
                  loop: asyncio.AbstractEventLoop = None, ):
    if not loop:
        loop = asyncio.get_running_loop()
    request = functools.partial(poolmanager.request, method, url, fields=fields, headers=headers)
    return  loop.run_in_executor(executor, request)

async def bulk_requests(poolmanager: urllib3.PoolManager,
                        executor,
                        *,
                        method="GET",
                        urls,
                        fields=None,
                        headers=None,
                        loop: asyncio.AbstractEventLoop = None, ):
    for url in urls:
        yield await request(poolmanager, executor, url=url, fields=fields, headers=headers, loop=loop)

def filter_unsuccesful_requests(responses_and_exceptions):
    return filter(
        lambda url_and_response: not isinstance(url_and_response[1], Exception),
        responses_and_exceptions.items()
    )

async def main():
    poolmanager = urllib3.PoolManager(cert_reqs='CERT_REQUIRED', ca_certs=certifi.where())
    executor = ThreadPoolExecutor(10)
    urls = [
        "https://google.de",
        "https://apple.com",
        "https://apress.com",
    ]
    requests = [request async for request in bulk_requests(poolmanager, executor, urls=urls, )]
    responses_and_exceptions = dict(zip(urls, await asyncio.gather(*requests, return_exceptions=True)))
    responses = {url: resp.data for (url, resp) in filter_unsuccesful_requests(responses_and_exceptions)}
    for res in responses.items():
        print(res)
    for url in urls:
        if url not in responses:
            print(f"No successful request could be made to {url}. Reason: {responses_and_exceptions[url]}",file=sys.stderr)

asyncio.run(main())
```

### 如何工作

我们首先在 `urllib3.PoolManager` API 的周围编写一个非阻塞包装器。为此，我们通过 `loop.run_in_executor` 协程方法在执行器上安排 `poolmanager.request` 方法。方便函数 `request` 封装了该逻辑，并且具有与 `poolmanager.request` 相同的签名（和默认值）。

请注意，由于底层 API 可能会更改，因此这在不同的 Python 版本之间容易出错！

`bulk_requests` 是我们的异步生成器。它遍历一个 URL 列表，并在请求成功时返回将解析为 URL 下内容的未来。为了收集所有请求未来，我们部署了一个异步列表推导。语法遵循同步推导，并在循环前添加了一个额外的 `async` 关键字。

对于 `dicts` 和 `sets` 也存在类似的推导。然后我们继续通过 `asyncio.gather` 分发请求并过滤掉不成功的事件。对于每个失败的请求，都会打印一条错误消息。

## 使用异步生成器编写状态机

### 问题

您可以使用异步生成器接口与异步生成器交互，从而将其转换为状态机。

### 解决方案

鉴于异步生成器的性质——即它们保留协程的状态，并且可以通过 `asend` 方式与之通信——我们可以通过为每个步骤调用 `asend` 调用来手动遍历它们。

我们将编写一个由用户提示控制的状态机，该提示调用相应的事件。

```
import asyncio
import enum
import logging
import sys
from dataclasses import dataclass

class State(enum.Enum):
    IDLE = enum.auto()
    STARTED = enum.auto()
    PAUSED = enum.auto()

@dataclass(frozen=True)
class Event:
    name: str

START = Event("Start")
PAUSE = Event("Pause")
STOP = Event("Stop")
EXIT = Event("Exit")
STATES = (START, PAUSE, STOP, EXIT)
CHOICES = "\n".join([f"{i}: {state.name}" for i, state in enumerate(STATES)])
MENU = f"""
Menu
Enter your choice:
{CHOICES}
"""
TRANSITIONS = {
    (State.IDLE, PAUSE): State.IDLE,
    (State.IDLE, START): State.STARTED,
    (State.IDLE, STOP): State.IDLE,
    (State.STARTED, START): State.STARTED,
    (State.STARTED, PAUSE): State.PAUSED,
    (State.STARTED, STOP): State.IDLE,
    (State.PAUSED, START): State.STARTED,
    (State.PAUSED, PAUSE): State.PAUSED,
    (State.PAUSED, STOP): State.IDLE,
    (State.IDLE, EXIT): State.IDLE,
    (State.STARTED, EXIT): State.IDLE,
    (State.PAUSED, EXIT): State.IDLE,
}

class StateMachineException(Exception):
    pass

class StartStateMachineException(StateMachineException):
    pass

class StopStateMachineException(StateMachineException):
    pass

async def next_state(state_machine, event, *, exc=StateMachineException):
    try:
        if state_machine:
            await state_machine.asend(event)
    except StopAsyncIteration:
        if exc != StopStateMachineException:
            raise exc()
    except:
        raise exc()

async def start_statemachine(state_machine, ):
    await next_state(state_machine, None, exc=StartStateMachineException)

async def stop_statemachine(state_machine, ):
    await next_state(state_machine, EXIT, exc=StopStateMachineException)

async def create_state_machine(transitions, *, logger=None, ):
    if not logger:
        logger = logging.getLogger(__name__)
    event, current_state = None, State.IDLE
    while event != EXIT:
        event = yield
        edge = (current_state, event)
        if edge not in transitions:
            logger.error("Cannot consume %s in state %s", event.name, current_state.name)
            continue
        next_state = transitions.get(edge)
        logger.debug("Transitioning from %s to %s", current_state.name, next_state.name)
        current_state = next_state

def pick_next_event(logger):
    next_state = None
    while not next_state:
        try:
            next_state = STATES[int(input(MENU))]
        except (ValueError, IndexError):
            logger.error("Please enter a valid choice!")
            continue
    return next_state

async def main(logger):
    state_machine = create_state_machine(TRANSITIONS, logger=logger)
    try:
        await start_statemachine(state_machine)
        while True:
            event = pick_next_event(logger)
            if event != EXIT:
                await next_state(state_machine, event)
            else:
                await stop_statemachine(state_machine)
    except StartStateMachineException:
        logger.error("Starting the statemachine was unsuccessful")
    except StopStateMachineException:
        logger.error("Stopping the statemachine was unsuccessful")
    except StateMachineException:
        logger.error("Transitioning the statemachine was unsuccessful")

logger = logging.getLogger(__name__)
logger.addHandler(logging.StreamHandler(sys.stdout))
logger.setLevel(logging.DEBUG)
try:
    asyncio.get_event_loop().run_until_complete(main(logger))
except KeyboardInterrupt:
    logger.info("Closed loop..")
```

### 如何工作

状态机的核心是一个函数，它定义了如何根据输入将当前状态转换为另一个状态。在我们的例子中，它是 `next_state`。

`next_state` 封装了状态转换逻辑，并捕获了在调用生成器的 `aclose` 时抛出的 `StopAsyncIteration`。还需要一个定义可能发生的有效转换的表，并通过 `TRANSITIONS` 字典提供。

我们将状态事件建模为数据类，将状态建模为枚举。用户通过 `pick_next_event` 函数被提示，该函数显示与状态机可能调用的可能事件相匹配的菜单。将打印当前状态。如果调用了无效的转换，我们将引发自定义的 `StateMachineException` 以通知用户出了问题。

此外，我们还定义了用于启动、停止和创建状态机的方便方法。`create_state_machine` 返回一个异步生成器，并在需要时等待 I/O。它忽略与未知转换相关的事件。

## 使用异步生成器清理

### 问题

异步生成器可能在循环状态变为停止或取消时卡在执行中。

### 解决方案

为了能够正确地停止异步生成器，异步生成器的 `aclose` 属性将 `GeneratorExit` 异常抛入底层生成器。

循环和 asyncio 模块提供了两种方法来在遇到多个异步生成器时干净地处理问题。

#### 选项 1

```python
import asyncio

async def async_gen_coro():
    yield 1
    yield 2
    yield 3

async def main():
    async_generator = async_gen_coro()
    await async_generator.asend(None)
    await async_generator.asend(None)

asyncio.run(main())
```

### 如何工作

`asyncio.BaseEventLoop` 提供了 `BaseEventLoop.shutdown_asyncgens` API，该 API 在所有正在运行的异步生成器上安排 `aclose` 调用。

`asyncio.run` 方便地为我们内部处理调用 `loop.shutdown_asyncgens`。

#### 选项 2

```python
import asyncio
async def endless_async_gen():
    while True:
        yield 3
        await asyncio.sleep(1)
async def main():
    async for i in endless_async_gen():
        print(i)
loop = asyncio.new_event_loop()
asyncio.set_event_loop(loop)
try:
    loop.run_until_complete(main())
except KeyboardInterrupt:
    print("Caught Ctrl+C. Exiting now..")
finally:
    try:
        loop.run_until_complete(loop.shutdown_asyncgens())
    finally:
        loop.close()
```

### 如何工作

如果您觉得在您的代码不会产生任何新的异步生成器的地方调用 `BaseEventLoop.shutdown_asyncgens`，您可以部署一个更复杂的关闭例程。原则保持不变：您需要将您的 `loop.shutdown_asyncgens` 放入 `try-except-finally` 构造的 `finally` 块中，围绕您的 `loop.run_until_complete/loop.run_forever`，因为您希望它无论循环可能遇到的任何异常都执行。

## 编写基于异步生成器的异步生成器基于网络爬虫

### 问题

我们想要构建一个基于网络的爬虫，它可以最有效地利用 CPU 时间使用异步生成器。

### 解决方案

网络爬虫是一种软件，它系统地浏览网络。这意味着它从一个点开始，比如一个 URL，遍历它遇到的全部链接。如果一个网络爬虫以同步方式运行，它可能会在等待请求响应时阻塞其他任务。异步生成器可以在这一点上将控制权交还给事件循环，以更好地利用 CPU 时间。

```python
import asyncio
import re
import typing
from concurrent.futures import Executor, ThreadPoolExecutor
from urllib.request import urlopen
DEFAULT_EXECUTOR = ThreadPoolExecutor(4)
ANCHOR_TAG_PATTERN = re.compile(b"", re.RegexFlag.MULTILINE | re.RegexFlag.IGNORECASE)
async def wrap_async(generator: typing.Generator,
                     executor: Executor = DEFAULT_EXECUTOR,
                     sentinel=object(),
                     *,
                     loop: asyncio.AbstractEventLoop = None):
    """
    我们包装一个生成器，并返回一个异步生成器
    :param iterator:
    :param executor:
    :param sentinel:
    :param loop:
    :return:
    """
    if not loop:
        loop = asyncio.get_running_loop()
    while True:
        result = await loop.run_in_executor(executor, next, generator, sentinel)
        if result == sentinel:
            break
        yield result
def follow(*links):
    """
    :param links:
    :return:
    """
    return ((link, urlopen(link).read()) for link in links)
def get_links(text: str):
    """
    获取一个迭代器，迭代并安全地获取文本中的所有链接
    :param text:
    :return:
    """
    # 总是获取最后一个匹配项，因为这是智能 HTTP 解析器解释错误格式的锚点标签的方式
    return (match.groups()[-1]
            for match in ANCHOR_TAG_PATTERN.finditer(text)
            # 这部分是针对 None 匹配和零 href 匹配的保护措施
            if hasattr(match, "groups") and len(match.groups()))
async def main(*links):
    async for current, body in wrap_async(follow(*links)):
        print("当前 URL:", current)
        print("内容:", body)
        async for link in wrap_async(get_links(body)):
            print(link)
asyncio.run(main("http://apress.com"))
```

### 工作原理

我们的爬虫专注于两个主要任务——请求网站和提取它需要跟进的所有链接。这两个任务都涉及大量的 I/O 操作。我们可以通过使用 `loop.run_in_executor` API 将这项工作卸载到线程池中，在那里可以并行处理（这样任务就不会相互阻塞）。为此，编写了 `wrap_async`。

### 注意

或者，我们可以使用一个启用了 asyncio 的网络模块，如 aiohttp，但这不在本例的范围内。

在其内部，我们调用内置的 `next` 函数，它接受一个生成器和默认值，如果抛出 `StopIteration` 异常，则返回该默认值。我们传递一个哨兵对象，稍后可以对其进行测试。这种构造将遍历生成器，直到耗尽，并在返回哨兵时关闭异步生成器，此时 `if result == sentinel:` 条件将关闭异步生成器。由于 `loop.run_in_executor` 方法返回一个 future，我们需要等待它以获取结果。这个函数确保生成器的每个步骤都是非阻塞执行的。

现在我们需要创建两个生成器，一个用于跟进链接，另一个用于从网站提取链接：

*   `follow` 读取 URL 的内容，使用 `urllib` 处理多个链接

*   `get_links` 使用正则表达式迭代器提取多个 HTML 页面的链接

这些步骤将通过 `loop.run_in_executor` 在 `next` 上的调用在线程池中安排。然后，在 `main` 中消费异步生成器，我们依次打印找到的链接和当前 URL/内容。