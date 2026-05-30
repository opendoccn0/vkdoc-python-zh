# 6. 异步组件之间的通信

在前面的章节中，我们学习了关于标准库组件（或甚至全新的 API）的异步接口，从更广泛的角度来看，它们保持可共享的状态/上下文或“可运行”。这包括：

*   协程

*   任务

*   异步生成器

*   异步上下文管理器

*   异步列表推导式

*   子进程

这些组件可能需要与其他 asyncio 组件的实例共享其状态。这种情况下有意义的例子包括：

*   协程工作者

*   状态机或状态保持协程，例如音频播放器（播放/暂停/空闲）

*   多个子进程的看门狗

*   分布式计算的同步

为了促进共享状态/上下文，asyncio 提供了进程/线程通信的工具，如队列和信号。asyncio 还影响了新 API 的创建，如 `contextvars`，其目的是为任务提供与线程局部变量等效的语义。请注意，在分布式系统中对数据完整性的影响也适用于异步组件之间的状态共享。在未协调的并发读取/写入共享状态时可能会发生数据竞争，我们将在第 7 章“异步组件之间的同步”中探讨。

## 向异步生成器发送附加信息

### 问题

异步生成器是 asyncio 库中非常强大的功能，它们使我们能够利用协程挂起、产生中间值以及向正在运行的异步生成器发送值的优势。

我们在状态机示例中学习了如何做到这一切。基本上，其背后的理论是手动遍历异步生成器，这可以说是一个相当不优雅的解决方案。

关注使状态机得以运行的机制，我们将找到更通用的解决方案，其中我们也可以轻松实现状态机示例。

### 解决方案

我们编写了一个 Python 3.7 风格的异步上下文管理器，使用 `@asynccontextmanager` 装饰器，并手动迭代它，这样我们可以在它运行时发送值。

```python
import asyncio
import logging
from contextlib import asynccontextmanager
class Interactor:
    def __init__(self, agen):
        self.agen = agen
    async def interact(self, *args, **kwargs, ):
        try:
            await self.agen.asend((args, kwargs))
        except StopAsyncIteration:
            logging.exception("异步生成器已经耗尽！")
    async def wrap_in_asyngen(handler):
        while True:
            args, kwargs = yield
            handler(*args, **kwargs)
    @asynccontextmanager
    async def start(agen):
        try:
            await agen.asend(None)
        yield Interactor(agen)
        finally:
            await agen.aclose()
    async def main():
        async with start(wrap_in_asyngen(print)) as w:
            await w.interact("Put")
            await w.interact("the")
            await w.interact("worker")
            await w.interact("to")
            await w.interact("work!")
    asyncio.run(main())
```

### 工作原理

`Interactor` 类封装了使通信到异步生成器得以实现的部分。它使用 `asend` 协程方法传递通用有效载荷，它通过将 `*args` 和 `**kwargs` 参数包装成一个元组来做到这一点。

因此，异步生成器需要遵守合同并解包有效载荷。我们的辅助异步生成器 `wrap_in_asyngen` 将这些值传递给通过处理程序参数传递的可调用对象。

这个辅助异步生成器可以具有状态，但请注意，如果将局部变量的状态传递给调用者，它们的状态将重置为初始值。

`start` 异步上下文管理器将异步生成器包装在 `Interactor` 中，并将其返回给我们。

调用 `interact` 在幕后调用 `asend`，这与异步 `for` 循环的行为相当。

异步 `for` 循环首先在幕后使用 `None` 作为参数调用 `asend` 以初始化异步生成器的迭代。

后续迭代步骤使用 `None` 作为参数调用 `asend`，直到它们收到特殊哨兵值 `_PyAsyncGenWrappedValue`，这表示引发 `StopAsyncIteration` 异常并包含最后一个产生的值。

如果您手动控制 `asend` 调用，则可以将值推送到异步生成器，如演示所示。

如果您想将异常抛入异步生成器，也可以使用 `athrow` 协程。在这种情况下，您需要在异步生成器函数内部处理异常；否则，它将过早停止。

## 使用协程与队列

### 问题

队列在并发中广泛使用，尤其是在多线程或多进程应用程序的上下文中，因此对开发人员来说是一个非常熟悉的过程。

如果您想将此类应用程序迁移到使用协程的队列，您可能会想知道是否有类似于 `multiprocessing.Queue` 的数据结构，它可以与 asyncio 一起很好地工作。

### 解决方案

使用 `asyncio.Queue`，我们可以利用 asyncio 原生对象来处理有效载荷的排队。

```
import asyncio
import logging
logging.basicConfig(level=logging.DEBUG)
async def producer(iterable, queue: asyncio.Queue, shutdown_event: asyncio.Event):
    for i in iterable:
        if shutdown_event.is_set():
            break
        try:
            queue.put_nowait(i)
            await asyncio.sleep(0)
        except asyncio.QueueFull as err:
            logging.warning("队列太满了。也许工作者太慢了。")
            raise err
    shutdown_event.set()
async def worker(name, handler, queue: asyncio.Queue, shutdown_event: asyncio.Event):
    while not shutdown_event.is_set() or not queue.empty():
        try:
            work = queue.get_nowait()
            # 模拟工作
            handler(await asyncio.sleep(1.0, work))
            logging.debug(f"worker {name}: {work}")
        except asyncio.QueueEmpty:
            await asyncio.sleep(0)
async def main():
    n, handler, iterable = 10, lambda val: None, [i for i in range(500)]
    shutdown_event = asyncio.Event()
    queue = asyncio.Queue()
    worker_coros = [worker(f"worker_{i}", handler, queue, shutdown_event) for i in range(n)]
    producer_coro = producer(iterable, queue, shutdown_event)
    coro = asyncio.gather(
        producer_coro,
        *worker_coros,
        return_exceptions=True
    )
    try:
        await coro
    except KeyboardInterrupt:
        shutdown_event.set()
        coro.cancel()
    try:
        asyncio.run(main())
    except KeyboardInterrupt:
        # It bubbles up
        logging.info("Pressed ctrl+c...")
```

### 工作原理

`worker-producer` 模式与协程的工作方式如下：

1.  一个生产者协程产生新的工作负载，并将其放入队列以供工作者协程获取。

2.  它监听关闭信号以停止产生新的工作负载并优雅地关闭程序。

3.  使用队列时，我们必须处理 `asyncio.QueueFull` 异常。当生产者完成生产时，我们从生产者设置 `shutdown_event`。

4.  另一方面，工作者协程会积极地在队列中寻找工作，如果没有工作，则挂起。没有工作的指示是 `asyncio.QueueEmpty` 异常，而尚未收到关闭事件。

### 注意

我们很重要，在我们的工作者体中有一个 `async.sleep`，这样其他工作者也有机会获取工作负载。同样重要的是，在生产者中有一个 `async.sleep(0)`，这样工作者就有机会从队列中获取工作负载。否则，工作者将不会开始，直到生产者已经完全填充队列。

## 使用流与子进程通信

子进程 API 提供了使用底层工具（如 `fork` 和 `spawn`）以更高级的方式创建和托管子进程的手段。

通常，我们想要部署 IPC 通道，如管道，以与我们的子进程通信，但对于多个进程，这种方法可能有点笨拙。

鉴于 asyncio 提供了一个很好的异步流 API，我们将利用它作为与子进程的通信通道。

请注意，在 UNIX 系统上，我们建议使用 UNIX 服务器和连接的第二个解决方案，该连接使用 UNIX *域套接字*。好处是您可以在套接字上使用复杂的 UNIX *文件权限系统* 进行访问控制，并从绕过 IP 堆栈机制中获得速度提升。

为了使参数解析简单，我们已决定将这些示例分开。

```
import asyncio
import logging
logging.basicConfig(level=logging.DEBUG)
async def producer(iterable, queue: asyncio.Queue, shutdown_event: asyncio.Event):
    for i in iterable:
        if shutdown_event.is_set():
            break
        try:
            queue.put_nowait(i)
            await asyncio.sleep(0)
        except asyncio.QueueFull as err:
            logging.warning("队列太满了。也许工作者太慢了。")
            raise err
    shutdown_event.set()
async def worker(name, handler, queue: asyncio.Queue, shutdown_event: asyncio.Event):
    while not shutdown_event.is_set() or not queue.empty():
        try:
            work = queue.get_nowait()
            # 模拟工作
            handler(await asyncio.sleep(1.0, work))
            logging.debug(f"worker {name}: {work}")
        except asyncio.QueueEmpty:
            await asyncio.sleep(0)
async def main():
    n, handler, iterable = 10, lambda val: None, [i for i in range(500)]
    shutdown_event = asyncio.Event()
    queue = asyncio.Queue()
    worker_coros = [worker(f"worker_{i}", handler, queue, shutdown_event) for i in range(n)]
    producer_coro = producer(iterable, queue, shutdown_event)
    coro = asyncio.gather(
        producer_coro,
        *worker_coros,
        return_exceptions=True
    )
    try:
        await coro
    except KeyboardInterrupt:
        shutdown_event.set()
        coro.cancel()
    try:
        asyncio.run(main())
    except KeyboardInterrupt:
        # It bubbles up
        logging.info("Pressed ctrl+c...")
```

### 解决方案 #1: Windows 和 UNIX

使用 `asyncio.start_server` 和 `asyncio.open_connection` API，我们可以让两个子进程相互通信，除了使用管道进行进程间通信 (IPC) 之外。

此示例使用 TCP 套接字进行通信，因此是跨平台的。

```
import argparse
import asyncio
import sys
parser = argparse.ArgumentParser("streamserver")
subparsers = parser.add_subparsers(dest="command")
primary = subparsers.add_parser("primary")
secondary = subparsers.add_parser("secondary")
for subparser in (primary, secondary):
subparser.add_argument("--host", default="127.0.0.1")
subparser.add_argument("--port", default=1234)
async def connection_handler(reader: asyncio.StreamReader, writer: asyncio.StreamWriter):
print("Handler started")
writer.write(b"Hi there!")
await writer.drain()
message = await reader.read(1024)
print(message)
async def start_primary(host, port):
await asyncio.create_subprocess_exec(sys.executable, __file__, "secondary", "--host", host, "--port",str(port),)
server = await asyncio.start_server(connection_handler, host=host, port=port)
async with server:
await server.serve_forever()
async def start_secondary(host, port):
reader, writer = await asyncio.open_connection(host, port)
message = await reader.read(1024)
print(message)
writer.write(b"Hi yourself!")
await writer.drain()
writer.close()
await writer.wait_closed()
async def main():
args = parser.parse_args()
if args.command == "primary":
await start_primary(args.host, args.port)
else:
await start_secondary(args.host, args.port)
try:
import logging
logging.basicConfig(level=logging.DEBUG)
logging.debug("Press ctrl+c to stop")
if sys.platform == 'win32':
asyncio.set_event_loop_policy(asyncio.WindowsProactorEventLoopPolicy())
asyncio.run(main())
except KeyboardInterrupt:
logging.debug("Stopped..")
```

### 解决方案 #2: 仅限 UNIX

此示例仅适用于 UNIX，因为它使用 UNIX 域套接字进行通信。

要启动服务器，我们使用 `asyncio.start_unix_server` 和 `asyncio.open_unix_connection` 而不是 `asyncio.start_server` 和 `asyncio.open_connection` API。

```
import argparse
import asyncio
import sys
parser = argparse.ArgumentParser("streamserver")
subparsers = parser.add_subparsers(dest="command")
primary = subparsers.add_parser("primary")
secondary = subparsers.add_parser("secondary")
for subparser in (primary, secondary):
subparser.add_argument("--path", default="/tmp/asyncio.socket")
async def connection_handler(reader: asyncio.StreamReader, writer: asyncio.StreamWriter):
print("Handler started")
writer.write(b"Hi there!")
await writer.drain()
message = await reader.read(1024)
print(message)
async def start_primary(path):
await asyncio.create_subprocess_exec(sys.executable, __file__, "secondary", "--path", path)
server = await asyncio.start_unix_server(connection_handler, path)
async with server:
await server.serve_forever()
async def start_secondary(path):
reader, writer = await asyncio.open_unix_connection(path)
message = await reader.read(1024)
print(message)
writer.write(b"Hi yourself!")
await writer.drain()
writer.close()
await writer.wait_closed()
async def main():
args = parser.parse_args()
if args.command == "primary":
await start_primary(args.path)
else:
await start_secondary(args.path)
try:
import logging
logging.basicConfig(level=logging.DEBUG)
logging.debug("Press ctrl+c to stop")
asyncio.run(main())
except KeyboardInterrupt:
logging.debug("Stopped..")
```

### 工作原理

本节适用于两种解决方案。可以通过以下方式启动程序（在 UNIX 系统上）：

```
env python3 primary --host 127.0.0.1 --port 
```

或使用以下 UNIX 域套接字解决方案：

```
env python3 primary --path 
```

它将自动启动一个子进程，如下所示：

```
await asyncio.create_subprocess_exec(sys.executable, __file__, "secondary", "--host", host, "--port",str(port),)
```

或对于 UNIX 域套接字解决方案：

```
await asyncio.create_subprocess_exec(sys.executable, __file__, "secondary", "--path", path)
```

以下部分负责启动服务器，并将对每个连接尝试调用 `connection_handler`。它将注入一个 `StreamWriter` 和 `StreamReader` 实例：

```
server = await asyncio.start_unix_server(connection_handler, path)
async with server:
await server.serve_forever()
```

`StreamReader` 的读取 API 完全异步，并且会阻塞，直到有实际数据可读。

写入 API 不对称，因为 `write*` 方法不能被等待。

*流控制* 必须通过等待 `writer.drain` 来实现，它会阻塞，直到缓冲区的大小下降到低水位，并且可以继续写入。如果没有东西要等待，它将立即返回。

要连接到我们的流服务器，我们可以使用以下方法：

```
reader, writer = await asyncio.open_connection(host, port)
```

或使用以下 UNIX 域套接字解决方案：

```
reader, writer = await asyncio.open_unix_connection(path)
```

我们接收流读取器和写入器，我们可以使用它们来传输数据：

```
message = await reader.read(1024)
print(message)
writer.write(b"Hi yourself!")
await writer.drain()
writer.close()
await writer.wait_closed()
```

请注意，我们在调用`writer.close()`之后等待`writer.wait_closed()`，这是一个Python 3.7的新API，旨在用于此特定用途。请注意，我们不需要在`StreamReader`的情况下关闭。

## 使用Asyncio编写简单的RPC系统

使用asyncio和MQTT作为我们的传输层，我们可以构建一个简单的异步RPC（远程过程调用）系统。

使用RPC实际上意味着我们可以像调用属于我们代码中的函数/过程一样调用定义在另一个程序中的函数/过程。选择MQTT作为传输层是在我们需要在系统涉及的各方之间维护稳定连接以响应各方之间的远程过程调用时最佳选择。

涉及的各方如下：

*   `RPCRegistrar`：您注册远程过程以向客户端发出可用性的地方

*   `RPCClients`：注册的远程过程的消费者

*   `RPCService`：远程过程的提供者

此示例假设您在本地默认端口上运行Mosquitto MQTT服务器的实例。它可以在以下位置找到：

[`https://mosquitto.org/download/`](https://mosquitto.org/download/)

可选地，您可以将示例中的MQTT URL替换为官方Mosquitto测试服务器。请参阅`mqtt://test.mosquitto.org`。

此示例还假设您已安装`hbmqtt`库。如果您尚未安装它，可以通过以下方式安装：

```
pip3 install hbmqtt
#或
pipenv install hbmqtt
```

### 解决方案

使用`hbmqtt`库，我们可以构建一个用于远程过程调用的异步MQTT绑定。我们将定义一个多阶段协议，以Pythonic的方式调用和获取调用的结果。MQTT以发布/订阅的方式工作，这使得它与`asyncio.Future`互操作变得完美。

# MQTT RPC 框架实现

## 导入模块

```python
import abc
import asyncio
import collections
import inspect
import logging
import pickle
import typing
from contextlib import asynccontextmanager
from pickle import PickleError
from uuid import uuid4
from hbmqtt.client import MQTTClient, ConnectException
from hbmqtt.mqtt.constants import QOS_0
```

## 常量定义

```python
GET_REMOTE_METHOD = "get_remote_method"
GET_REMOTE_METHOD_RESPONSE = "get_remote_method/response"
CALL_REMOTE_METHOD = "call_remote_method"
CALL_REMOTE_METHOD_RESPONSE = "call_remote_method/response"
REGISTER_REMOTE_METHOD = "register_remote_method"
REGISTER_REMOTE_METHOD_RESPONSE = "register_remote_method/response"
```

## 日志配置

```python
logging.basicConfig(level=logging.INFO)
```

## 上下文管理器

### `connect` 函数

```python
@asynccontextmanager
async def connect(url):
    client = MQTTClient()
    try:
        await client.connect(url)
        yield client
    except ConnectException:
        logging.exception(f"Could not connect to {url}")
    finally:
        await client.disconnect()
```

### `pool` 函数

```python
@asynccontextmanager
async def pool(n, url):
    clients = [MQTTClient() for _ in range(n)]
    try:
        await asyncio.gather(*[client.connect(url) for client in clients])
        yield clients
    except ConnectException:
        logging.exception(f"Could not connect to {url}")
    finally:
        await asyncio.gather(*[client.disconnect() for client in clients])
```

## 辅助函数

### `set_future_result`

```python
def set_future_result(fut, result):
    if not fut:
        pass
    if isinstance(result, Exception):
        fut.set_exception(result)
    else:
        fut.set_result(result)
```

## 异常类

### `RPCException`

```python
class RPCException(Exception):
    def __init__(self, message):
        self.message = message

    def __str__(self):
        return f"Error: {self.message}"
```

### `RegisterRemoteMethodException`

```python
class RegisterRemoteMethodException(RPCException):
    def __init__(self):
        super(RegisterRemoteMethodException, self).__init__(f"Could not respond to {REGISTER_REMOTE_METHOD} query")
```

### `GetRemoteMethodException`

```python
class GetRemoteMethodException(RPCException):
    def __init__(self):
        super(GetRemoteMethodException, self).__init__(f"Could not respond to {GET_REMOTE_METHOD} query")
```

### `CallRemoteMethodException`

```python
class CallRemoteMethodException(RPCException):
    def __init__(self):
        super(CallRemoteMethodException, self).__init__(f"Could not respond to {CALL_REMOTE_METHOD} query")
```

## 核心类

### `RCPBase`

```python
class RCPBase:
    def __init__(self, client: MQTTClient, topics: typing.List[str], qos=QOS_0):
        self.client = client
        self.running_fut = None
        self.topics = topics
        self.qos = qos

    @abc.abstractmethod
    async def on_get_remote_method(self, uuid_, service_name, function_name):
        raise NotImplementedError("Not implemented on_get_remote_method!")

    @abc.abstractmethod
    async def on_register_remote_method(self, uuid_, service_name, function_name, signature):
        raise NotImplementedError("Not implemented on_register_remote_method!")

    @abc.abstractmethod
    async def on_call_remote_method(self, uuid_, service_name, function_name, args, kwargs):
        raise NotImplementedError("Not implemented on_call_remote_method!")

    @abc.abstractmethod
    async def on_get_remote_method_response(self, uuid_, service_name, function_name, signature_or_exception):
        raise NotImplementedError("Not implemented on_get_remote_method_response!")

    @abc.abstractmethod
    async def on_register_remote_method_response(self, uuid_, service_name, function_name, is_registered_or_exception):
        raise NotImplementedError("Not implemented on_register_remote_method_response!")

    @abc.abstractmethod
    async def on_call_remote_method_response(self, uuid_, service_name, function_name, result_or_exception):
        raise NotImplementedError("Not implemented on_call_remote_method_response!")

    async def next_message(self):
        message = await self.client.deliver_message()
        packet = message.publish_packet
        topic_name, payload = packet.variable_header.topic_name, packet.payload.data
        return topic_name, payload

    async def loop(self):
        while True:
            topic, payload = await self.next_message()
            try:
                yield topic, pickle.loads(payload)
            except (PickleError, AttributeError, EOFError, ImportError, IndexError):
                logging.exception("Could not deserialize payload: %s for topic: %s", payload, topic)

    async def __aenter__(self):
        self.running_fut = asyncio.ensure_future(self.start())
        await self.client.subscribe([
            (topic, self.qos) for topic in self.topics
        ])
        return self

    async def __aexit__(self, exc_type, exc_val, exc_tb):
        await self.stop()
        await self.client.unsubscribe(self.topics)

    async def start(self):
        async for topic, payload in self.loop():
            try:
                if topic == REGISTER_REMOTE_METHOD:
                    await self.on_register_remote_method(*payload)
                elif topic == GET_REMOTE_METHOD:
                    await self.on_get_remote_method(*payload)
                elif topic == CALL_REMOTE_METHOD:
                    await self.on_call_remote_method(*payload)
                elif topic == REGISTER_REMOTE_METHOD_RESPONSE:
                    await self.on_register_remote_method_response(*payload)
                elif topic == GET_REMOTE_METHOD_RESPONSE:
                    await self.on_get_remote_method_response(*payload)
                elif topic == CALL_REMOTE_METHOD_RESPONSE:
                    await self.on_call_remote_method_response(*payload)
            except TypeError:
                logging.exception(f"Could not call handler for topic: %s and payload: %s", topic, payload)
            except NotImplementedError:
                pass

    async def stop(self):
        if self.running_fut:
            self.running_fut.cancel()

    async def wait(self):
        if self.running_fut:
            await asyncio.shield(self.running_fut)
```

### `RemoteMethod`

```python
class RemoteMethod:
    def __init__(self, rpc_client, signature, function_name, qos=QOS_0):
        self.rpc_client = rpc_client
        self.signature = signature
        self.function_name = function_name
        self.qos = qos

    async def __call__(self, *args, **kwargs, ):
        uuid_ = str(uuid4())
        service_name = self.rpc_client.service_name
        payload = (uuid_, service_name, self.function_name, args, kwargs)
        fut = asyncio.Future()
        self.rpc_client.call_remote_method_requests.setdefault(service_name, {}).setdefault(self.function_name, {})[
            uuid_] = fut
        await self.rpc_client.client.publish(CALL_REMOTE_METHOD, pickle.dumps(payload), qos=self.qos)
        return await fut
```

### `RPCClient`

```python
class RPCClient(RCPBase):
    def __init__(self, client, service_name, topics=None, qos=QOS_0):
        if not topics:
            topics = [CALL_REMOTE_METHOD_RESPONSE, GET_REMOTE_METHOD_RESPONSE, ]
        super(RPCClient, self).__init__(client, topics, qos=qos)
        self.call_remote_method_requests = collections.defaultdict(dict)
        self.get_remote_method_requests = collections.defaultdict(dict)
        self.list_remote_methods_requests = collections.defaultdict(dict)
        self.responses = collections.defaultdict(dict)
        self.service_name = service_name
        self.remote_methods_cache = collections.defaultdict(dict)

    def __getattr__(self, item):
        return asyncio.ensure_future(self.get_remote_method(item))

    async def get_remote_method(self, function_name):
        while True:
            uuid_ = str(uuid4())
            payload = (uuid_, self.service_name, function_name)
            fut = asyncio.Future()
            self.get_remote_method_requests.setdefault(self.service_name, {}).setdefault(function_name, {})[uuid_] = fut
            await self.client.publish(GET_REMOTE_METHOD, pickle.dumps(payload), qos=QOS_0)
            # Might throw GetRemoteMethodException
            try:
                signature = await asyncio.shield(fut)
                return RemoteMethod(self, signature, function_name)
            except GetRemoteMethodException:
                await asyncio.sleep(0)

    async def on_call_remote_method_response(self, uuid_, service_name, function_name, result_or_exception):
        fut = self.call_remote_method_requests.get(service_name, {}).get(function_name, {}).pop(uuid_, None)
        set_future_result(fut, result_or_exception)

    async def on_get_remote_method_response(self, uuid_, service_name, function_name, signature_or_exception):
        fut = self.get_remote_method_requests.get(service_name, {}).get(function_name, {}).pop(uuid_, None)
        set_future_result(fut, signature_or_exception)
```

### `RPCService`

```python
class RPCService(RCPBase):
    def __init__(self, client: MQTTClient, name: str, topics: typing.List[str] = None, qos=QOS_0):
        if not topics:
            topics = [REGISTER_REMOTE_METHOD_RESPONSE, CALL_REMOTE_METHOD]
        super(RPCService, self).__init__(client, topics, qos=qos)
        self.name = name
        self.client = client
        self.qos = qos
        self.register_remote_method_requests = collections.defaultdict(dict)
        self.remote_methods = collections.defaultdict(dict)

    async def register_function(self, remote_function):
        function_name = remote_function.__name__
        uuid_ = str(uuid4())
        payload = pickle.dumps((uuid_, self.name, function_name, inspect.signature(remote_function)))
        fut = asyncio.Future()
        self.register_remote_method_requests.setdefault(self.name, {}).setdefault(function_name, {})[uuid_] = fut
        self.remote_methods[self.name][function_name] = remote_function
        await self.client.publish(REGISTER_REMOTE_METHOD, payload, qos=self.qos)
        return await asyncio.shield(fut)

    async def on_register_remote_method_response(self, uuid_, service_name, function_name, is_registered_or_exception):
        fut = self.register_remote_method_requests.get(service_name, {}).get(function_name, {}).get(uuid_, None)
        set_future_result(fut, is_registered_or_exception)

    async def on_call_remote_method(self, uuid_, service_name, function_name, args, kwargs):
        remote_method = self.remote_methods.get(service_name, {}).get(function_name, None)
        if not remote_method:
            payload = pickle.dumps((uuid_, service_name, function_name, CallRemoteMethodException()))
            return await self.client.publish(CALL_REMOTE_METHOD_RESPONSE, payload, qos=self.qos)
        try:
            result = await remote_method(*args, **kwargs)
            payload = pickle.dumps((uuid_, service_name, function_name, result))
            return await self.client.publish(CALL_REMOTE_METHOD_RESPONSE, payload, qos=self.qos)
        except Exception as err:
            payload = pickle.dumps((uuid_, service_name, function_name, err))
            return await self.client.publish(CALL_REMOTE_METHOD_RESPONSE, payload, qos=self.qos)
```

### `RemoteRegistrar`

```python
class RemoteRegistrar(RCPBase):
    def __init__(self, client: MQTTClient, topics: typing.List[str] = None, qos=QOS_0):
        if not topics:
            topics = [REGISTER_REMOTE_METHOD, GET_REMOTE_METHOD]
        super(RemoteRegistrar, self).__init__(client, topics, qos=qos)
        self.registrar = collections.defaultdict(dict)

    async def on_register_remote_method(self, uuid_, service_name, function_name, signature):
        try:
            self.registrar.setdefault(service_name, {})[function_name] = signature
            payload = pickle.dumps((uuid_, service_name, function_name, True), )
            await self.client.publish(REGISTER_REMOTE_METHOD_RESPONSE, payload)
        except Exception:
            # A broad exception clause like this is bad practice but we are only interested in the outcome of saving the signature, so we convert it
            logging.exception(f"Failed to save signature: {signature}")
            payload = pickle.dumps((uuid_, service_name, function_name, RegisterRemoteMethodException()))
            await self.client.publish(REGISTER_REMOTE_METHOD_RESPONSE, payload, )

    async def on_get_remote_method(self, uuid_, service_name, function_name):
        signature = self.registrar.get(service_name, {}).get(function_name, None)
        if signature:
            payload = pickle.dumps((uuid_, service_name, function_name, signature), )
            await self.client.publish(GET_REMOTE_METHOD_RESPONSE, payload)
        else:
            payload = pickle.dumps((uuid_, service_name, function_name, GetRemoteMethodException()), )
            await self.client.publish(GET_REMOTE_METHOD_RESPONSE, payload)
```

## 示例函数

### `remote_function`

```python
async def remote_function(i: int, f: float, s: str):
    print("It worked")
    return f
```

### `register_with_delay`

```python
async def register_with_delay(rpc_service, remote_function, delay=3):
    await asyncio.sleep(delay)
    await rpc_service.register_function(remote_function)
```

### `main`

```python
async def main(url="mqtt://localhost", service_name="TestService"):
    async with pool(3, url) as (client, client1, client2):
        async with RemoteRegistrar(client):
            async with RPCService(client1, service_name) as rpc_service:
                async with RPCClient(client2, service_name) as rpc_client:
                    asyncio.ensure_future(register_with_delay(rpc_service, remote_function))
                    handler = await asyncio.wait_for(rpc_client.remote_function,timeout=10)
                    res = await handler(1, 3.4, "")
                    print(res)
```

## 程序入口

```python
if __name__ == '__main__':
    asyncio.run(main())
```

### 如何工作

MQTT 使用所谓的*主题*，您可以将有效载荷发送到这些主题并订阅它们。

我们使用三个主题及其相应的“响应”主题来简化我们的 RPC 总线。它们定义如下：

```
GET_REMOTE_METHOD = "get_remote_method"
GET_REMOTE_METHOD_RESPONSE = "get_remote_method/response"
CALL_REMOTE_METHOD = "call_remote_method"
CALL_REMOTE_METHOD_RESPONSE = "call_remote_method/response"
REGISTER_REMOTE_METHOD = "register_remote_method"
REGISTER_REMOTE_METHOD_RESPONSE = "register_remote_method/response"
```

我们在 MQTT 上实现自己的简单消息 ID，使用其服务质量方面最不可靠的 modus operandi，这意味着每条消息最多发送一次，没有确认消息。

为了方便起见，我们为 `MQTTClient` 定义了异步上下文管理器，用于处理断开连接，以及创建多个 `MQTTClient` 实例的池。

```
@asynccontextmanager
async def connect(url):
# 省略 ...
@asynccontextmanager
async def pool(n, url):
# 省略 ...
```

在本例中，我们将使用池，因为 `MQTTClient` 实例不能在我们上述三个参与者之间共享。我们将在一个进程中调用整个机制以简化演示。（理想情况下，我们应该有三个单独的进程，因此有三个实例。）

我们定义了一个辅助函数，我们使用它来轻松地与未来交互。如果我们传递一个非异常值，我们希望将其设置为这样的值；否则，我们调用 `set_exception`。我们需要这样做，因为我们正在监听各自（非异步）循环中的 MQTT 消息。当我们找到订阅的主题的消息时，我们检查消息的 ID 和存储的未来 ID 是否匹配，并使用此辅助函数唤醒等待未来的参与者。

我们还定义了一些异常，当在相应主题上出现问题时会抛出。

```
def set_future_result(fut, result):
if not fut:
pass
if isinstance(result, Exception):
fut.set_exception(result)
else:
fut.set_result(result)
class RPCException(Exception):
# 省略...
class RegisterRemoteMethodException(RPCException):
# 省略...
class GetRemoteMethodException(RPCException):
# 省略...
class CallRemoteMethodException(RPCException):
# 省略...
```

接下来，我们定义了 `RCPBase` 类，它定义了一个接口，供希望为相应主题定义回调的参与者实现。

如果它用作异步上下文管理器，它可以在进入/退出时取消订阅/订阅主题。

此外，它将负责启动其消息循环并调用正确的回调。

通过等待其 `wait` 方法，我们可以无限期地阻塞。这对于 `RPCRegistrar` 和 `RPCService` 很有用。

`RemoteMethod` 类抽象化了一个远程服务的方法。请注意，`__call__` 是一个协程（！）并且它负责将 `*args` 和 `**kwargs` 参数发布到 `CALL_REMOTE_METHOD` 主题，使用 `pickle` 作为序列化机制。

```
class RemoteMethod:
# 省略 ..
```

`RPCClient` 从将服务名称设置为感兴趣的 `RPCService` 实例的名称开始。

我们重写了 `__getattr__` 以安排 `get_remote_method` 调用，该调用反过来返回一个我们可以等待的未来。如果远程方法已注册，它将返回一个 `RemoteMethod`。如果没有发生这种情况，它将无限期地阻塞，因此我们使用超时等待它。

我们使用 `RPCService` 来注册一个函数。它在调用其 `register_function` 协程方法时，将注册意图发布到注册者正在监听的相应主题。

通信发生在主题及其相应的 `<topicname>/response` 通道上，订阅方在此处回答。

注册者保存相应函数的序列化签名对象，这可能用于参数验证。

`main` 协程很简单。它展示了延迟注册的函数，以证明您确实可以在不同的进程/调用顺序中使用这些组件。

```
async def main(url="mqtt://localhost", service_name="TestService"):
async with pool(3, url) as (client, client1, client2):
async with RemoteRegistrar(client):
async with RPCService(client1, service_name) as rpc_service:
async with RPCClient(client2, service_name) as rpc_client:
asyncio.ensure_future(register_with_delay(rpc_service, remote_function))
handler = await asyncio.wait_for(rpc_client.remote_function,timeout=10)
res = await handler(1, 3.4, "")
print(res)
```

## 使用 Contextvars 编写具有“记忆”的回调

有时，拥有可以在运行之间共享但运行内部私有的“协程局部”上下文很方便。这基本上意味着访问相同键的两个协程应该有它们自己的上下文变量版本/视图。

幸运的是，PEP 567 通过 `contextvars` 模块引入了这样的概念。

它提供了三个新的 API，可以从 asyncio 世界中使用：

*   `ContextVar`

*   `Context`

*   `Token`

### 解决方案 #1

我们通过构建一个示例来证明 `ContextVar` 实例确实是协程局部，该示例从不同的协程中多次访问存储在相同键中的值。

```
import contextvars
from contextvars import ContextVar
import asyncio
context = contextvars.copy_context()
context_var = ContextVar('key', default=None)
async def memory(context_var, value):
old_value = context_var.get()
context_var.set(value)
print(old_value, value)
async def main():
await asyncio.gather(*[memory(context_var, i) for i in range(10)])
asyncio.run(main())
```

### 如何工作

使用 `context = contextvars.copy_context()`，我们获得当前 OS 线程的当前 `Context` 对象的副本，这是一个浅拷贝。因此，调用者是 `Context` 对象的唯一所有者。

`ContextVar` 必须在函数作用域之外定义，并用于通过传递自身作为键在“当前”协程局部上下文对象上进行查找。

通过同时多次调用 `memory`，我们可以看到对 `context_var` 的访问确实是协程局部，因为它始终以默认值开始。

### 解决方案 #2

我们展示了同步回调如何使用 `ContextVar` 实例进行上下文感知。

```
import contextvars
import functools
from contextvars import ContextVar
context = contextvars.copy_context()
context_var = ContextVar('key', default=None)
def resetter(context_var, token, invalid_values):
    value = context_var.get()
    if value in invalid_values:
        context_var.reset(token)
def blacklist(context_var, value, resetter):
    old_value = context_var.get()
    token = context_var.set(value)
    resetter(context_var, token)
    print(old_value)
for i in range(10):
    context.run(blacklist, context_var, i, functools.partial(resetter, invalid_values=[5, 6, 7, 8, 9]))
```

### 如何工作

同步回调也可以从上下文感知存储中受益。通过使用`context.run`，我们可以确保上下文不会被从多个 OS 线程访问。这是因为当从多个 OS 线程或递归调用同一上下文对象时，`context.run`会引发`RuntimeError`。

我们还了解了 Token API，它可以用于将上下文重置到之前设置的值。令牌由调用`ContextVar.set`方法时返回。要使用令牌对象返回到之前的状态，我们调用`ContextVar.reset(token)`。