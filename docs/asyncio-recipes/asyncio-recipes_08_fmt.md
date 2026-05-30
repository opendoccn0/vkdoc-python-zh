# 8. 改进 Asyncio 应用程序

为了能够确定我们是否提高了 asyncio 代码的代码质量，我们必须就哪些代码部分对我们感兴趣达成共识。我们将应用的一个通用、非功能性代码质量度量是代码的内存和时间消耗。本章中使用的另一个度量是避免使用已弃用的 API。

为此，本章的各节说明了如何构建和使用分析工具来测量协程的分配内存和持续时间。我们还学习哪些 asyncio 模式已被弃用，并构建了一个使用`ast`模块自动识别它们的工具。在最后一个示例中，我们了解了一个称为*繁忙循环*的反模式，以及如何使用未来对象避免它。

## 分析 Asyncio 应用程序

### 问题

你关心应用程序在协程调用过程中使用的内存和时间。

### 解决方案

在这个上下文中，*分析*是指测量程序执行的非功能性参数。为此，Python 标准库包括 PEP 454 中概述的`tracemalloc`模块。`tracemalloc`模块是在 CPython 解释器中引入的，因为需要一个特定的 Python 内存监控 API。CPython 中的内存管理由两个 API 处理——`PyMem_Malloc`和`pymalloc`。这些分配器与通用内存调试器（如`Valgrind`）不兼容，后者可以提供 C 回溯到你的分配，这会导致回溯以 CPython C API（如`PyMem_Malloc`和`pymalloc`）结束。我们使用`tracemalloc`模块和一个带有装饰器的`profiler`类来打印我们的协程内存使用情况。

```python
import asyncio
import logging
import tracemalloc
from functools import wraps
logging.basicConfig(level=logging.DEBUG)
class Profiler:
def __init__(self):
self.stats = {}
self.logger = logging.getLogger(__name__)
def profile_memory_usage(self, f):
@wraps(f)
async def wrapper(*args, **kwargs):
snapshot = tracemalloc.take_snapshot()
res = await f(*args, **kwargs)
self.stats[f.__name__] = tracemalloc.take_snapshot().compare_to(snapshot, 'lineno')
return res
return wrapper
def print(self):
for name, stats in self.stats.items():
for entry in stats:
self.logger.debug(entry)
def __enter__(self):
tracemalloc.start()
return self
def __exit__(self, exc_type, exc_val, exc_tb):
tracemalloc.stop()
self.print()
profiler = Profiler()
@profiler.profile_memory_usage
async def main():
pass
with profiler:
asyncio.run(main())
```

### 如何工作

`profiler`类用作与协程函数相关的内存统计信息的容器。为此，它在`__init__`方法中定义了一个`stats`属性：

```python
class Profiler:
def __init__(self):
self.stats = {}
self.logger = logging.getLogger(__name__)
```

接下来，我们想要定义一个装饰器，我们可以用它来标记我们感兴趣的协程：

```python
def profile_memory_usage(self, f):
@wraps(f)
async def wrapper(*args, **kwargs):
snapshot = tracemalloc.take_snapshot()
res = await f(*args, **kwargs)
self.stats[f.__name__] = tracemalloc.take_snapshot().compare_to(snapshot, 'lineno')
return res
return wrapper
```

我们在等待包装的协程之前调用`tracemalloc.take_snapshot()`来保存当前的内存分配。

然后我们计算第一个快照的增量（变化）并将结果保存为调用的协程：

```python
self.stats[f.__name__] = tracemalloc.take_snapshot().compare_to(snapshot, 'lineno')
```

### 注意

我们丢失了装饰的协程函数上一次调用的所有信息，除了内存信息！

我们定义了一个方便的 `print` 方法来输出保存的 `StatisticDiff`：

```python
def print(self):
for name, stats in self.stats.items():
for entry in stats:
self.logger.debug(entry)
```

我们创建了一个（同步）上下文管理器来包装在调用 `tracemalloc.start` 和 `tracemalloc.stop` 时对 `asyncio.run` 的调用。此外，在退出上下文管理器的作用域时，我们打印特定函数的内存信息：

```python
def __enter__(self):
tracemalloc.start()
return self
def __exit__(self, exc_type, exc_val, exc_tb):
tracemalloc.stop()
self.print()
```

在定义了分析器类之后，我们实例化了一个实例，我们使用它来装饰协程函数并包装 `asyncio.run` 调用：

```python
profiler = Profiler()
@profiler.profile_memory_usage
async def main():
pass
with profiler:
asyncio.run(main())
```

## 构建一个简单的分析库

### 问题

在上一个配方中，我们展示了如何使用分析器类及其方法装饰器来提供协程内存分配的上下文，但由于其简单性质，该解决方案存在许多缺点。这些缺点包括：

*   没有分离关注点。视图层（打印到 `stdout`）和业务逻辑混在一起

*   只考虑协程函数

*   只保存最后一个协程函数调用的内存增量

*   将生成的 `StatisticDiff` 类型硬编码为 `lineno`

*   不提供分析协程执行时间的功能

### 解决方案

在这个例子中，我们将 `profiler` 类精炼为一个小的内存和性能分析库，并尝试解决由于分析库简单性质而遇到的一些缺点。

```
import asyncio
import contextlib
import inspect
import json
import logging
import pickle
import sys
import tracemalloc
from collections import defaultdict, namedtuple
from contextlib import asynccontextmanager
from functools import wraps
from inspect import iscoroutinefunction
from time import time
from tracemalloc import Filter, take_snapshot, start as tracemalloc_start, \
stop as tracemalloc_stop

logging.basicConfig(level=logging.DEBUG, stream=sys.stdout)

Timing = namedtuple("Timing", ["start", "end", "delta"])

class Profiler:
    def __init__(self, key_type="lineno", cumulative=False, debug=False, excluded_files=None):
        self.time_stats = defaultdict(list)
        self.memory_stats = defaultdict(dict)
        self.key_type = key_type
        self.cumulative = cumulative
        self.logger = logging.getLogger(__name__)
        self.debug = debug
        if not excluded_files:
            excluded_files = [tracemalloc.__file__, inspect.__file__, contextlib.__file__]
        self.excluded_files = excluded_files
        self.profile_memory_cache = False

    def time(self):
        try:
            return asyncio.get_running_loop().time()
        except RuntimeError:
            return time()

    def get_filter(self, include=False):
        return (Filter(include, filter_) for filter_ in self.excluded_files)

    def profile_memory(self, f):
        self.profile_memory_cache = True
        if iscoroutinefunction(f):
            @wraps(f)
            async def wrapper(*args, **kwargs):
                snapshot = take_snapshot().filter_traces(self.get_filter())
                result = await f(*args, **kwargs)
                current_time = time()
                memory_delta = take_snapshot().filter_traces(self.get_filter()).compare_to(snapshot, self.key_type, self.cumulative)
                self.memory_stats[f.__name__][current_time] = memory_delta
                return result
        else:
            @wraps(f)
            def wrapper(*args, **kwargs):
                snapshot = take_snapshot().filter_traces(self.get_filter())
                result = f(*args, **kwargs)
                current_time = time()
                memory_delta = take_snapshot().filter_traces(self.get_filter()).compare_to(snapshot, self.key_type, self.cumulative)
                self.memory_stats[f.__name__][current_time] = memory_delta
                return result
        return wrapper

    def profile_time(self, f):
        if iscoroutinefunction(f):
            @wraps(f)
            async def wrapper(*args, **kwargs):
                start = self.time()
                result = await f(*args, **kwargs)
                end = self.time()
                delta = end - start
                self.time_stats[f.__name__].append(Timing(start, end, delta))
                return result
        else:
            @wraps(f)
            def wrapper(*args, **kwargs):
                start = self.time()
                result = f(*args, **kwargs)
                end = self.time()
                delta = end - start
                self.time_stats[f.__name__].append(Timing(start, end, delta))
                return result
        return wrapper

    def __enter__(self):
        if self.profile_memory_cache:
            self.logger.debug("Starting tracemalloc..")
            tracemalloc_start()
        return self

    def __exit__(self, exc_type, exc_val, exc_tb):
        if self.profile_memory_cache:
            self.logger.debug("Stopping tracemalloc..")
            tracemalloc_stop()
        if self.debug:
            self.print_memory_stats()
            self.print_time_stats()

    def print_memory_stats(self):
        for name, stats in self.memory_stats.items():
            for timestamp, entry in list(stats.items()):
                self.logger.debug("Memory measurements for call of %s at %s", name, timestamp)
                for stats_diff in entry:
                    self.logger.debug("%s", stats_diff)

    def print_time_stats(self):
        for function_name, timings in self.time_stats.items():
            for timing in timings:
                self.logger.debug("function %s was called at %s ms and took: %s ms",
                                  function_name,
                                  timing.start,
                                  timing.delta)

async def read_message(reader, timeout=3):
    data = []
    while True:
        try:
            chunk = await asyncio.wait_for(reader.read(1024), timeout=timeout)
            data += [chunk]
        except asyncio.TimeoutError:
            return b"".join(data)

class ProfilerServer:
    def __init__(self, profiler, host, port):
        self.profiler = profiler
        self.host = host
        self.port = port

    async def on_connection(self,
                            reader: asyncio.StreamReader,
                            writer: asyncio.StreamWriter):
        message = await read_message(reader)
        logging.debug("Message %s:", message)
        try:
            event = json.loads(message, encoding="UTF-8")
            command = event["command"]
            if command not in ["memory_stats", "time_stats"]:
                raise ValueError(f"{command} is illegal!")
            handler = getattr(self.profiler, command, None)
            if not handler:
                raise ValueError(f"{message} is malformed")
            reply_message = handler
            writer.write(pickle.dumps(reply_message))
            await writer.drain()
        except (UnicodeDecodeError, json.JSONDecodeError, TypeError,) as err:
            self.profiler.logger.error("Error occurred while transmission: %s", err)
            writer.write(pickle.dumps(err))
            await writer.drain()
        finally:
            writer.close()

class ProfilerClient:
    def __init__(self, host, port):
        self.host = host
        self.port = port

    async def send(self, **kwargs):
        message = json.dumps(kwargs)
        reader, writer = await asyncio.open_connection(self.host, self.port)
        writer.write(message.encode())
        message = await reader.read()
        writer.close()
        try:
            return pickle.loads(message)
        except pickle.PickleError:
            return None

    async def get_memory_stats(self):
        return await self.send(command="memory_stats")

    async def get_time_stats(self):
        return await self.send(command="time_stats")

@asynccontextmanager
async def start_profiler_server(profiler, host, port):
    profiler_server = ProfilerServer(profiler, host, port)
    try:
        server = await asyncio.start_server(profiler_server.on_connection, host, port)
        async with server:
            yield
        await server.serve_forever()
    finally:
        pass

profiler = Profiler(debug=True)

@profiler.profile_time
@profiler.profile_memory
async def to_be_profiled():
    await asyncio.sleep(3)
    list(i for i in range(10000))

async def main(profiler):
    host, port = "127.0.0.1", 1234
    client = ProfilerClient(host, port)
    async with start_profiler_server(profiler, host, port):
        await to_be_profiled()
        memory_stats = await client.get_memory_stats()
        logging.debug(memory_stats)

try:
    logging.debug("Press CTRL+C to close...")
    with profiler:
        asyncio.run(main(profiler))
except KeyboardInterrupt:
    logging.debug("Closed..")
```

### 工作原理

这个版本的分析库的设计提供了一个可以由协程和非协程函数共同使用的分析接口。它需要提供一个用于内存和时间复杂度的分析接口。此外，它必须通过一个简单的 TCP 端点公开其当前状态，该端点可以通过 JSON 请求查询，并通过`pickle`模块序列化响应。

### 注意

如果请求失败，则不会进行重传。此外，为了避免在默认的 3 秒后阻塞请求超时，可以调整`timeout`参数。

为了保存时间测量结果，我们生成一个轻量级的计时实体：

```python
Timing = namedtuple("Timing", ["start", "end", "delta"])
```

接下来，我们创建一个`Profiler`类，它类似于上一个示例中的类。不同之处在于，这次整个分析过程是可定制的：

```python
class Profiler:
    def __init__(self, key_type="lineno", cumulative=False, debug=False, excluded_files=None):
        self.time_stats = defaultdict(list)
        self.memory_stats = defaultdict(dict)
        self.key_type = key_type
        self.cumulative = cumulative
        self.logger = logging.getLogger(__name__)
        self.debug = debug
        if not excluded_files:
            excluded_files = [tracemalloc.__file__, inspect.__file__, contextlib.__file__]
        self.excluded_files = excluded_files
        self.profile_memory_cache = False
```

前两个参数——`key_type`和`cumulative`——直接传递给`tracemalloc.Snapshot`实例的`compare_to`方法。`debug`标志在退出上下文管理器时打印测量结果。`excluded_files`用于通过`tracemalloc.Filter` API 排除某些文件。`profile_memory_cache`属性用于避免不必要地调用`tracemalloc.start`，而是仅在至少使用了一个内存分析装饰器的情况下调用。接下来，我们定义两个辅助函数：

```python
def time(self):
    try:
        return asyncio.get_running_loop().time()
    except RuntimeError:
        return time()

def get_filter(self, include=False):
    return (Filter(include, filter_) for filter_ in self.excluded_files)
```

由于我们的分析器可以用于协程函数和非协程函数，我们需要提供一个获取当前时间戳的抽象方法。因此，我们有`time`方法。`get_filter`生成一个`tracemalloc.Filter`实例的可迭代对象，传递给内存分析器中的`tracemalloc.Snapshot`实例。以下方法是分析器的核心：

```python
def profile_memory(self, f):
    self.profile_memory_cache = True
    if iscoroutinefunction(f):
        @wraps(f)
        async def wrapper(*args, **kwargs):
            snapshot = take_snapshot().filter_traces(self.get_filter())
            result = await f(*args, **kwargs)
            current_time = time()
            memory_delta = take_snapshot().filter_traces(self.get_filter()).compare_to(snapshot, self.key_type, self.cumulative)
            self.memory_stats[f.__name__][current_time] = memory_delta
            return result
    else:
        @wraps(f)
        def wrapper(*args, **kwargs):
            snapshot = take_snapshot().filter_traces(self.get_filter())
            result = f(*args, **kwargs)
            current_time = time()
            memory_delta = take_snapshot().filter_traces(self.get_filter()).compare_to(snapshot, self.key_type, self.cumulative)
            self.memory_stats[f.__name__][current_time] = memory_delta
            return result
    return wrapper

def profile_time(self, f):
    if iscoroutinefunction(f):
        @wraps(f)
        async def wrapper(*args, **kwargs):
            start = self.time()
            result = await f(*args, **kwargs)
            end = self.time()
            delta = end - start
            self.time_stats[f.__name__].append(Timing(start, end, delta))
            return result
    else:
        @wraps(f)
        def wrapper(*args, **kwargs):
            start = self.time()
            result = f(*args, **kwargs)
            end = self.time()
            delta = end - start
            self.time_stats[f.__name__].append(Timing(start, end, delta))
            return result
    return wrapper
```

`profile_memory`和`profile_time`是内存和时间分析装饰器，我们可以将它们附加到协程和函数上。它们将为给定的（协程）函数和时间戳（通过`Profiler.time`方法查询）或调用执行持续时间（保存为按（协程）函数的`Timing`对象）添加最近的内存`StatisticDiff`。

`profile_memory`将额外过滤掉`excluded_files`（如您所见，我们使用一些内置模块的`__file__`属性来默认排除它们）。

如前所述，我们通过仅在必要时调用`tracemalloc.start`（`tracemalloc_start`是别名）并条件性地根据`debug`标志打印内存和时间统计信息来改进`profiler`上下文管理器：

```python
def __enter__(self):
    if self.profile_memory_cache:
        self.logger.debug("Starting tracemalloc..")
        tracemalloc_start()
    return self

def __exit__(self, exc_type, exc_val, exc_tb):
    if self.profile_memory_cache:
        self.logger.debug("Stopping tracemalloc..")
        tracemalloc_stop()
    if self.debug:
        self.print_memory_stats()
        self.print_time_stats()
```

`ProfilerServer`和`ProfilerClient`是我们传输层的基础。两部分都使用`read_message`协程函数辅助程序查询读取器，并带有超时。

```python
async def read_message(reader, timeout=3):
    data = []
    while True:
        try:
            chunk = await asyncio.wait_for(reader.read(1024), timeout=timeout)
            data += [chunk]
        except asyncio.TimeoutError:
            return b"".join(data)
```

`ProfilerServer`响应底层分析器类的序列化版本：

```python
def __init__(self, profiler, host, port):
    self.profiler = profiler
    self.host = host
    self.port = port
```

`memory_stats`和`time_stats`属性，如果使用正确的属性名在 JSON 有效负载中查询，看起来像这样：

```json
{
    "command": "memory_stats" | "time_stats"
}
```

处理此操作的`on_connection`协程方法如下：

```python
async def on_connection(self,
reader: asyncio.StreamReader,
writer: asyncio.StreamWriter):
message = await read_message(reader)
logging.debug("Message %s:", message)
try:
event = json.loads(message, encoding="UTF-8")
command = event["command"]
if command not in ["memory_stats", "time_stats"]:
raise ValueError(f"{command} is illegal!")
handler = getattr(self.profiler, command, None)
if not handler:
raise ValueError(f"{message} is malformed")
reply_message = handler
writer.write(pickle.dumps(reply_message))
await writer.drain()
except (UnicodeDecodeError, json.JSONDecodeError, TypeError,)as err:
self.profiler.logger.error("Error occurred while transmission: %s", err)
writer.write(pickle.dumps(err))
await writer.drain()
finally:
writer.close()
```

`profiler`客户端尊重协议，如果能够*unpickle*消息，则返回有效值：

```python
class ProfilerClient:
def __init__(self, host, port):
self.host = host
self.port = port
async def send(self, **kwargs):
message = json.dumps(kwargs)
reader, writer = await asyncio.open_connection(self.host, self.port)
writer.write(message.encode())
message = await reader.read()
writer.close()
try:
return pickle.loads(message)
except pickle.PickleError:
return None
async def get_memory_stats(self):
return await self.send(command="memory_stats")
async def get_time_stats(self):
return await self.send(command="time_stats")
```

我们定义了一个`start_profiler_server`异步上下文管理器，它包装`asyncio.start_server`并处理调用`server.serve_forever()`。我们需要从外部传递分析器，因为它装饰函数和方法。请注意，`async with`只能在协程函数体中使用：

```python
@asynccontextmanager
async def start_profiler_server(profiler, host, port):
profiler_server = ProfilerServer(profiler, host, port)
try:
server = await asyncio.start_server(profiler_server.on_connection, host, port)
async with server:
yield
await server.serve_forever()
finally:
pass
```

接下来，我们装饰我们的时间和内存密集型协程函数`to_be_profiled`：

```python
profiler = Profiler(debug=True)
@profiler.profile_time
@profiler.profile_memory
async def to_be_profiled():
await asyncio.sleep(3)
list(i for i in range(10000))
```

然后使用`ProfilerClient`实例查询我们的`ProfilerServer`实例：

```python
sync def main(profiler):
host, port = "127.0.0.1", 1234
client = ProfilerClient(host, port)
async with start_profiler_server(profiler, host, port):
await to_be_profiled()
memory_stats = await client.get_memory_stats()
logging.debug(memory_stats)
```

别忘了用分析器上下文管理器包装`asyncio.run`：

```python
try:
logging.debug("Press CTRL+C to close...")
with profiler:
asyncio.run(main(profiler))
except KeyboardInterrupt:
logging.debug("Closed..")
```

## 检测长时间运行的协程

### 问题

您需要找出运行时间过长的协程。

### 解决方案

我们将编写一个装饰器工厂，它跟踪协程的运行时间，并在超过某个阈值时调用之前传递的处理函数。使用`sys.set_coroutine_origin_tracking_depth` API，我们可以跟踪协程的*起源*，即协程被创建的位置，最近的调用排在第一位。

```python
import asyncio
import logging
import sys
from functools import wraps
THRESHOLD = 0.5
sys.set_coroutine_origin_tracking_depth(10)
def time_it_factory(handler):
def time_it(f):
@wraps(f)
async def wrapper(*args, **kwargs):
loop = asyncio.get_running_loop()
start = loop.time()
coro = f(*args, **kwargs)
result = await coro
delta = loop.time() - start
handler(coro, delta)
return result
return wrapper
return time_it
@time_it_factory
def log_time(coro, time_delta):
if time_delta > THRESHOLD:
logging.warning("The coroutine %s took more than %s ms", coro, time_delta)
for frame in coro.cr_origin:
logging.warning("file:%s line:%s function:%s", *frame)
else:
logging.warning("Coroutine has no origin !")
@log_time
async def main():
await asyncio.sleep(1)
asyncio.run(main())
```

### 工作原理

我们定义了一个阈值为 0.5 秒，并确保至少有 10 个帧存储在协程的`cr_origin`中，通过调用`sys.set_coroutine_origin_tracking_depth(10)`：

```python
THRESHOLD = 0.5
sys.set_coroutine_origin_tracking_depth(10)
```

### 注意

`sys.set_coroutine_origin_tracking_depth` API 替换了`set_coroutine_wrapper()` API，该 API 已被弃用，并将从 Python 3.8 版本中删除。有关更多详细信息，请参阅`bpo-32591`或下一节。

接下来是我们的装饰器工厂：

```
def time_it_factory(handler):
    def time_it(f):
        @wraps(f)
        async def wrapper(*args, **kwargs):
            loop = asyncio.get_running_loop()
            start = loop.time()
            coro = f(*args, **kwargs)
            result = await coro
            delta = loop.time() - start
            handler(coro, delta)
            return result
        return wrapper
    return time_it
```

如果您仔细观察，可能会发现 `time_it` 装饰器类似于分析器的 `profile_time` 方法。它只是更轻量级，因为它只针对协程，并使用 `coro` 和 `time_delta` 作为参数调用处理函数：

```
handler(coro, delta)
```

您可以将装饰器应用于打算使用协程装饰器的函数，如下所示：

```
@time_it_factory
def log_time(coro, time_delta):
    if time_delta > THRESHOLD:
        logging.warning("The coroutine %s took more than %s ms", coro, time_delta)
        for frame in coro.cr_origin:
            logging.warning("file:%s line:%s function:%s", *frame)
    else:
        logging.warning("Coroutine has no origin !")
```

现在，`log_time` 装饰器将注入当前使用的协程及其运行时间。如您所见，我们使用协程的 `cr_origin` 成员来打印调用链。

然后，例如，您可以在怀疑协程的调用者是瓶颈来源的情况下，使用装饰器对协程的调用者进行装饰。或者，您可以编写更复杂的装饰器，通过自动使用 `decorator_factory` 来执行此操作。

## 重构“旧式”asyncio 代码

### 问题

您需要找到一些已弃用的 asyncio API 和反模式的新替代方案。

### 解决方案 #1

在这个解决方案中，我们展示了已弃用的 asyncio 代码示例以及较新的代码。

```
import asyncio
import sys

async def coro():
    print("This works!")

async def ensure_future_deprecated():
    # Up to Python 3.6
    task = asyncio.ensure_future(coro())
    # In Python 3.7+
    task_2 = asyncio.create_task(coro())

async def main():
    pass

# Up to Python 3.6
asyncio.get_event_loop().run_until_complete(main())
# Python 3.7+
asyncio.run(main())

async def wait_deprecated():
    # Passing coroutines objects to wait() directly is deprecated:
    coros = [asyncio.sleep(10), asyncio.sleep(10)]
    done, pending = await asyncio.wait(coros)
    # Use asyncio.create_task
    futures = [asyncio.create_task(coro) for coro in (asyncio.sleep(10), asyncio.sleep(10))]
    done, pending = await asyncio.wait(futures)

async def tasks_deprecated(loop):
    # Using Task class methods is deprecated:
    task = asyncio.Task.current_task(loop)
    tasks = asyncio.Task.all_tasks(loop)
    # Use the asyncio module level functions instead:
    task = asyncio.current_task(loop)
    tasks = asyncio.all_tasks(loop)

async def coroutine_deprecated():
    @asyncio.coroutine
    def gen_coro():
        yield from asyncio.sleep(1)

    async def native_coroutine():
        await asyncio.sleep(1)

async def passing_loop_deprecated():
    loop = asyncio.get_running_loop()
    # This is deprecated
    await asyncio.sleep(10, loop=loop)
    await asyncio.wait_for(asyncio.create_task(asyncio.sleep(10)), 11, loop=loop)
    futures = {asyncio.create_task(asyncio.sleep(10, loop=loop))}
    done, pending = await asyncio.wait(futures, loop=loop)

    await asyncio.sleep(10)
    await asyncio.wait_for(asyncio.create_task(asyncio.sleep(10)), 11, loop=loop)
    futures = {asyncio.create_task(asyncio.sleep(10))}
    done, pending = await asyncio.wait(futures)

async def coroutine_wrapper_deprecated():
    # set_coroutine_wrapper() and sys.get_coroutine_wrapper() will be removed in Python 3.8
    sys.set_coroutine_wrapper(sys.get_coroutine_wrapper())
    # and are deprecated in favor of
    sys.set_coroutine_origin_tracking_depth(sys.get_coroutine_origin_tracking_depth())
    # Of course passing sensible values!
```

### 如何工作

使用 `asyncio.ensure_future` 被认为是过时的，但为了保持与旧版本的向后兼容性，它不会很快被移除。现在应该使用 `asyncio.create_task`：

```
async def coro():
    print("This works!")

async def ensure_future_deprecated():
    # Up to Python 3.6
    task = asyncio.ensure_future(coro())
    # In Python 3.7+
    task_2 = asyncio.create_task(coro())
```

为了隐藏用户在简单“一个进程和线程中的循环”设置中的复杂性，我们可以使用 `asyncio.run` 而不是处理 `asyncio.get_event_loop` 和类似细节的某些混乱：

```
async def main():
    pass

# Up to Python 3.6
asyncio.get_event_loop().run_until_complete(main())
# Python 3.7+
asyncio.run(main())
```

直接将协程传递给 `asyncio.wait` 是支持的，但由于这种方法在底层调度协程并将它们包装在任务中，可能会产生令人惊讶的结果。因此，检查返回的“完成和挂起”集合中的协程将失败。推荐使用 `asyncio.wait` 的方法是首先将协程作为任务对象进行调度，然后再传递：

```
async def wait_deprecated():
    # 直接将协程对象传递给 wait() 的做法已过时：
    coros = [asyncio.sleep(10), asyncio.sleep(10)]
    done, pending = await asyncio.wait(coros)
    # 使用 asyncio.create_task
    futures = [asyncio.create_task(coro) for coro in (asyncio.sleep(10), asyncio.sleep(10))]
    done, pending = await asyncio.wait(futures)
```

使用 `asyncio.Task` 类的 `current_task` 和 `all_tasks` 方法也被认为是过时的。我们使用 `asyncio.current_task` 和 `asyncio.all_tasks` 代替：

```python
async def tasks_deprecated(loop):
    # 使用 Task 类方法的做法已过时：
    task = asyncio.Task.current_task(loop)
    tasks = asyncio.Task.all_tasks(loop)
    # 使用 asyncio 模块级别的函数代替：
    task = asyncio.current_task(loop)
    tasks = asyncio.all_tasks(loop)
```

当然，与生成器协程混在一起被认为是过时的，并且是一个设计错误。应使用原生协程（它们在其函数体中不允许 `yield from`）：

```python
async def coroutine_deprecated():
    @asyncio.coroutine
    def gen_coro():
        yield from asyncio.sleep(1)
    async def native_coroutine():
        await asyncio.sleep(1)
```

在几个 API 中传递循环参数是可选的，即：

*   `asyncio.sleep`

*   `asyncio.wait_for`

*   `asyncio.wait`

这自 Python 3.7 起已被弃用：

```python
async def passing_loop_deprecated():
    loop = asyncio.get_running_loop()
    # 这已被弃用
    await asyncio.sleep(10, loop=loop)
    await asyncio.wait_for(asyncio.create_task(asyncio.sleep(10)), 11, loop=loop)
    futures = {asyncio.create_task(asyncio.sleep(10, loop=loop))}
    done, pending = await asyncio.wait(futures, loop=loop)
    await asyncio.sleep(10)
    await asyncio.wait_for(asyncio.create_task(asyncio.sleep(10)), 11, loop=loop)
    futures = {asyncio.create_task(asyncio.sleep(10))}
    done, pending = await asyncio.wait(futures)
```

如前所述，使用 `sys` 模块中的协程包装器 API 也已被弃用。它被认为太强大，并且通常增加了太多开销，因为它能够改变所有原生协程的行为。

由于最初的想法是提供一种跟踪协程来源的方法，因此添加了 `sys.*_coroutine_origin_tracking_depth` API 和 `cr_origin` 原生协程属性：

```python
async def coroutine_wrapper_deprecated():
    # set_coroutine_wrapper() 和 sys.get_coroutine_wrapper() 将在 Python 3.8 中被移除
    sys.set_coroutine_wrapper(sys.get_coroutine_wrapper())
    # 并被弃用，以支持
    sys.set_coroutine_origin_tracking_depth(sys.get_coroutine_origin_tracking_depth())
    # 当然，传递合理的值！
```

更多详细信息可以在 `bpo-32591` 中找到。

### 解决方案 #2

使用 `ast` 模块，我们可以找到基于生成器的协程和其他已弃用的 asyncio API 的出现。此解决方案演示了如何使用函数体对装饰和非装饰的基于生成器的协程进行操作。它还检测你是否使用了 `from asyncio import coroutine` 导入的 `@asyncio.coroutine` 装饰器。

```python
## 如何重构“老式”asyncio 代码
import argparse
import ast
import asyncio
import functools
import os
from asyncio import coroutine

parser = argparse.ArgumentParser("asyncompat")
parser.add_argument("--path", default=__file__)

### 测试部分 ###
@coroutine
def producer():
    return 123

@asyncio.coroutine
def consumer():
    value = yield from producer()
    return value

def consumer2():
    value = yield from producer()
    return value
### 测试部分结束 ###

def is_coroutine_decorator(node):
    return (isinstance(node, ast.Attribute) and
            isinstance(node.value, ast.Name) and
            hasattr(node.value, "id") and
            node.value.id == "asyncio" and node.attr == "coroutine")

def is_coroutine_decorator_from_module(node, *, imported_asyncio):
    return (isinstance(node, ast.Name) and
            node.id == "coroutine" and
            isinstance(node.ctx, ast.Load) and
            imported_asyncio)

class FunctionDefVisitor(ast.NodeVisitor):
    def __init__(self):
        self.source = None
        self.first_run = True
        self.imported_asyncio = False

    def initiate_visit(self, source):
        self.source = source.splitlines()
        node = ast.parse(source)
        self.visit(node)
        self.first_run = False
        return self.visit(node)

    def visit_Import(self, node):
        for name in node.names:
            if name.name == "asyncio":
                self.imported_asyncio = True

    def visit_FunctionDef(self, node):
        if self.first_run:
            return
        decorators = list(filter(is_coroutine_decorator, node.decorator_list))
        decorators_from_module = list(
            filter(functools.partial(is_coroutine_decorator_from_module, imported_asyncio=self.imported_asyncio),
                   node.decorator_list))
        if decorators:
            print(node.lineno, ":", self.source[node.lineno], "is an oldschool coroutine!")
        elif decorators_from_module:
            print(node.lineno, ":", self.source[node.lineno], "is an oldschool coroutine!")

if __name__ == '__main__':
    v = FunctionDefVisitor()
    args = parser.parse_args()
    path = os.path.isfile(args.path) and os.path.abspath(args.path)
    if not path or not path.endswith(".py"):
        raise ValueError(f"{path} is not a valid path to a python file!")
    with open(path) as f:
        v.initiate_visit(f.read())
```

### 如何工作

在这个解决方案中，我们想展示如何使用 `ast` 模块来查找以旧式生成器装饰器方式定义的协程。为此，我们提供了两个谓词函数，用于测试 `ast` 节点是否包含这样的装饰器：

```
def is_coroutine_decorator(node):
    return (isinstance(node, ast.Attribute) and
            isinstance(node.value, ast.Name) and
            hasattr(node.value, "id") and
            node.value.id == "asyncio" and node.attr == "coroutine")
def is_coroutine_decorator_from_module(node, *, imported_asyncio):
    return (isinstance(node, ast.Name) and
            node.id == "coroutine" and
            isinstance(node.ctx, ast.Load) and
            imported_asyncio)
```

接下来，我们编写一个两遍的 `ast.NodeVisitor`，它遍历程序的抽象语法树以查找包含 `@asyncio.coroutine` 或 `@coroutine` 装饰器的函数定义，因为这是我们可能导入装饰器的地方：

```
from asyncio import coroutine:
class FunctionDefVisitor(ast.NodeVisitor):
    def __init__(self):
        self.source = None
        self.first_run = True
        self.imported_asyncio = False
    def initiate_visit(self, source):
        self.source = source.splitlines()
        node = ast.parse(source)
        self.visit(node)
        self.first_run = False
        return self.visit(node)
    def visit_Import(self, node):
        for name in node.names:
            if name.name == "asyncio":
                self.imported_asyncio = True
```

在第一次遍历中，我们检查导入。我们保存了如何导入 `asyncio`，并将其作为附加参数注入到我们的谓词函数中，我们使用这些函数来过滤函数定义：

```
def visit_FunctionDef(self, node):
    if self.first_run:
        return
    decorators = list(filter(is_coroutine_decorator, node.decorator_list))
    decorators_from_module = list(
        filter(functools.partial(is_coroutine_decorator_from_module, imported_asyncio=self.imported_asyncio),
              node.decorator_list))
    if decorators:
        print(node.lineno, ":", self.source[node.lineno], "is an oldschool coroutine!")
    elif decorators_from_module:
        print(node.lineno, ":", self.source[node.lineno], "is an oldschool coroutine!")
```

为了我们的示例，我们定义了一个测试部分如下：

```
@coroutine
def producer():
    return 123
@asyncio.coroutine
def consumer():
    value = yield from producer()
    return value
def consumer2():
    value = yield from producer()
    return value
```

我们的命令行工具应该使用 `FunctionDefVisitor` 找到它：

```
if __name__ == '__main__':
    v = FunctionDefVisitor()
    args = parser.parse_args()
    path = os.path.isfile(args.path) and os.path.abspath(args.path)
    if not path or not path.endswith(".py"):
        raise ValueError(f"{path} is not a valid path to a python file!")
    with open(path) as f:
        v.initiate_visit(f.read())
```

## 避免忙等待循环

### 问题

忙等待循环会积极轮询资源以确定其状态。你想要用 asyncio 更优雅地重写一个（多线程）忙等待循环进行一些 I/O。

### 解决方案

给定 `asyncio.Future` 对象，我们可以非常优雅地等待协程的完成。

```
import asyncio
import random
async def fetch(url, *, fut: asyncio.Future):
    await asyncio.sleep(random.randint(3, 5))  # 模拟工作
    fut.set_result(random.getrandbits(1024 * 8))
async def checker(responses, url, *, fut: asyncio.Future):
    result = await fut
    responses[url] = result
    print(result)
async def main():
    loop = asyncio.get_running_loop()
    future = loop.create_future()
    responses = {}
    url = "https://apress.com"
    await asyncio.gather(fetch(url, fut=future), checker(responses, url, fut=future))
    asyncio.run(main())
```

### 如何工作

忙等待循环通常被认为是一种反模式，因为它非常消耗资源，并且浪费 CPU 的时间。给定一个事件循环，我们可以通知资源状态已更改。考虑以下使用线程和忙等待循环的示例：

```
import random
import threading
import time
def fetch(responses, url, *, lock: threading.Lock):
    time.sleep(random.randint(3, 5))  # 模拟工作
    with lock:
        responses[url] = random.getrandbits(1024 * 8)
def checker(responses, url, interval=1, timeout=30, *, lock: threading.Lock):
    interval, timeout = min(interval, timeout), max(interval, timeout)
    while timeout:
        with lock:
            response = responses.get(url)
            if response:
                print(response)
                return
        time.sleep(interval)
        timeout -= interval
    raise TimeoutError()
def main():
    lock = threading.Lock()
    responses = {}
    url = "https://apress.com"
    fetcher = threading.Thread(target=fetch, args=(responses, url,), kwargs=dict(lock=lock))
    worker = threading.Thread(target=checker, args=(responses, url,), kwargs=dict(lock=lock))
    for t in (fetcher, worker):
        t.start()
    fetcher.join()
    worker.join()
if __name__ == '__main__':
    main()
```

`fetch` 函数通过使用 `time.sleep` 函数来模拟 I/O 工作。它将随机字节保存在由线程锁保护的响应 `dict` 中，以模拟返回的响应：

```
def fetch(responses, url, *, lock: threading.Lock):
    time.sleep(random.randint(3, 5))  # 模拟工作
    with lock:
        responses[url] = random.getrandbits(1024 * 8)
```

另一方面，`checker` 函数尝试通过锁来检索响应。如果它无法做到（当 `responses.get(url)` 是一个假值时），它将重试，直到超时。如果超时，它将引发 `TimeoutError`：

```
def checker(responses, url, interval=1, timeout=30, *, lock: threading.Lock):
    interval, timeout = min(interval, timeout), max(interval, timeout)
    while timeout:
        with lock:
            response = responses.get(url)
            if response:
                print(response)
                return
        time.sleep(interval)
        timeout -= interval
    raise TimeoutError()
```

我们的 `main` 函数使用线程和相同的锁实例来安排这两个函数。它等待它们以等待忙等待循环：

```
def main():
    lock = threading.Lock()
    responses = {}
    url = "https://apress.com"
    fetcher = threading.Thread(target=fetch, args=(responses, url,), kwargs=dict(lock=lock))
    worker = threading.Thread(target=checker, args=(responses, url,), kwargs=dict(lock=lock))
    for t in (fetcher, worker):
        t.start()
    fetcher.join()
    worker.join()
```

`asyncio` 是为 I/O 而设计的。你可以通过使用 `asyncio.Future` 对象来轻松创建一个很好的示例，并使用显式的协程抢占，只需使用一个 `asyncio.Future` 对象：

```
async def fetch(url, *, fut: asyncio.Future):
    await asyncio.sleep(random.randint(3, 5))  # 模拟工作
    fut.set_result(random.getrandbits(1024 * 8))
```

通过使用 `asyncio.Future`，我们可以在它实际准备好时设置结果，并向等待未来的协程发出信号。这允许它存储结果并处理它（如这里所示打印它）：

```
async def checker(responses, url, *, fut: asyncio.Future):
    result = await fut
    responses[url] = result
    print(result)
```

在这种情况下，`threading.Thread.join` 的逻辑对应物是 `asyncio.gather`：

```
async def main():
    loop = asyncio.get_running_loop()
    future = loop.create_future()
    responses = {}
    url = "https://apress.com"
    await asyncio.gather(fetch(url, fut=future), checker(responses, url, fut=future))
    asyncio.run(main())
```

`future` 实例可以通过使用 `loop.create_future()` 便利地创建。

### 注意

避免实例化 `asyncio.Future`。你可能会遇到只有通过 `loop.create_future()` 才能公开的具有增强未来类的异类循环实现！