# 9. 与网络协议协同工作

网络通信受网络协议的约束。这是一个总称，用于描述数据如何在网络节点的边界（或内部）传输和格式化的规则集。例如，它们可能定义负载应如何传输和格式化，负载的编码，负载的长度，如果负载在失败尝试后重新传输等。

这些网络协议，如果针对单一目的（如传输或身份验证）进行设计，可以相互交互到一定程度，以至于它们似乎无缝地相互操作。

这种模式的知名案例包括 HTTP、FTP、SSH、SFTP 和 HTTPS，它们利用更底层的传输协议如 TCP 和 UDP，使用路由协议如 IP，并使用 TLS 作为身份验证或完整性协议。

这些协议围绕一种称为*请求-响应*的消息交换机制构建。发起通信的一方通常被称为*客户端*。回答的一方被称为*服务器*。这种设计为通信涉及 I/O 往返时间，其中请求者/客户端/被叫方等待响应。

实现此类协议的*同步*程序会等待任何挂起的响应，从而不必要地使用 CPU 时间。Asyncio 提供了编写这些协议实现或创建自己的协议的工具，该协议将在 asyncio 强大的事件循环系统上运行。

`asyncio.BaseProtocol`子类是 asyncio 原语，它们声明了`asyncio.BaseTransport`子类传输哪些字节，而`asyncio.BaseTransport`子类则控制如何发送字节。asyncio 提供了四个现成的传输层：UDP、TCP、TLS 和子进程管道。

对我们感兴趣的`asyncio.BaseProtocol`子类包括：

*   `asyncio.Protocol`用于流协议，如 TCP 和 UNIX 套接字

*   `asyncio.BufferedProtocol`用于实现具有手动控制接收缓冲区的流协议

*   `asyncio.DatagramProtocol`用于实现数据报（UDP）协议

*   `asyncio.SubprocessProtocol`用于实现与子进程通信的协议（单向管道）

在极不可能的情况下，如果您想添加更多的`asyncio.BaseTransport`子类，您需要提供自己的循环实现，因为没有循环 API 公开一种方法可以通过参数传递`asyncio.BaseTransport`工厂。这些可以用于创建在`asyncio.BaseLoop`子类上运行的客户端或服务器。要为特定协议创建客户端/服务器，您将协议工厂函数传递给以下`asyncio.BaseLoop`方法之一：

*   `loop.create_connection`

*   `loop.create_datagram_endpoint`

*   `loop.create_server`

*   `loop.connect_accepted_socket`

*   `loop.subprocess_shell`

*   `loop.subprocess_exec`

*   `loop.connect_read_pipe`

*   `loop.connect_write_pipe`

*   `loop.create_unix_connection`

*   `loop.create_unix_server`

不同的连接方法返回不同的传输。它们在传输数据的方式上有所不同。存在使用不同家族的套接字（如`AF_INET`、`AF_UNIX`等）和类型（如`SOCK_STREAM`（TCP）和`SOCK_DGRAM`（UDP））的传输。

`asyncio.transports.SubprocessTransport`子类通过管道进行通信。它们在子进程的上下文中使用。

`create_unix_connection`和`create_unix_server`方法仅在 UNIX 主机上可用。Windows 上的子进程仅在`ProactorEventLoop`上工作，如早期示例所示：

```python
if sys.platform == "win32":
    asyncio.set_event_loop_policy(asyncio.WindowsProactorEventLoopPolicy())
```

在本章中，我们将讨论循环方法的一些子集和`asyncio.BaseProtocol`子类，这对于理解如何使用这些网络原语至关重要。

## 为简单远程命令服务器编写协议子类

### 问题

我们想在 asyncio 中实现一个具有二进制负载的自定义网络协议的服务器。

### 解决方案

如前所述，asyncio 提供了一个`asyncio.BaseProtocol`类的实现，帮助我们实现网络协议。它们定义了回调，然后由`asyncio.Transport`对象调用。它们与`asyncio.BaseProtocol`对象有严格的 1:1 映射。

实现我们自己的简单协议，我们将编写一个服务器，它接收一个序列化的 Python 函数并在子进程池中运行它。然后，它通过 TCP 将结果返回给调用方。为了更好的 pickle 支持，我们使用第三方库`cloudpickle`。它使我们能够序列化响应，如函数，这些函数可能无法导入。

安装它，我们使用以下命令：

```
pipenv install cloudpickle==0.6.1
# 或
pip3 install cloudpickle==0.6.1
```

```python
import asyncio
import functools
import inspect
import logging
import sys
from multiprocessing import freeze_support, get_context
import cloudpickle as pickle

logging.basicConfig(level=logging.DEBUG, stream=sys.stdout)

def on_error(exc, *, transport, peername):
    try:
        logging.exception("On error: Exception while handling a subprocess: %s ", exc)
        transport.write(pickle.dumps(exc))
    finally:
        transport.close()
        logging.info("Disconnected %s", peername)

def on_success(result, *, transport, peername, data):
    try:
        logging.debug("On success: Received payload from %s:%s and successfully executed:\n%s", *peername, data)
        transport.write(pickle.dumps(result))
    finally:
        transport.close()
        logging.info("Disconnected %s", peername)

def handle(data):
    f, args, kwargs = pickle.loads(data)
    if inspect.iscoroutinefunction(f):
        return asyncio.run(f(*args, *kwargs))
    return f(*args, **kwargs)

class CommandProtocol(asyncio.Protocol):
    def __init__(self, pool, loop, timeout=30):
        self.pool = pool
        self.loop = loop
        self.timeout = timeout
        self.transport = None

    def connection_made(self, transport):
        peername = transport.get_extra_info('peername')
        logging.info('%s connected', peername)
        self.transport = transport

    def data_received(self, data):
        peername = self.transport.get_extra_info('peername')
        on_error_ = functools.partial(on_error, transport=self.transport, peername=peername)
        on_success_ = functools.partial(on_success, transport=self.transport, peername=peername, data=data)
        result = self.pool.apply_async(handle, (data,), callback=on_success_, error_callback=on_error_)
        self.loop.call_soon(result.wait)
        self.loop.call_later(self.timeout, self.close, peername)

    def close(self, peername=None):
        try:
            if self.transport.is_closing():
                return
            if not peername:
                peername = self.transport.get_extra_info('peername')
        finally:
            self.transport.close()
            logging.info("Disconnecting %s", peername)

async def main():
    loop = asyncio.get_running_loop()
    fork_context = get_context("fork")
    pool = fork_context.Pool()
    server = await loop.create_server(lambda: CommandProtocol(pool, loop), '127.0.0.1', 8888)
    try:
        async with server:
            await server.serve_forever()
    finally:
        pool.close()
        pool.join()

if __name__ == '__main__':
    freeze_support()
    asyncio.run(main())
```

### 如何工作

我们可以从导入中看到，我们将使用 `multiprocessing.Pool` 来安排序列化函数（及其参数）：

```python
import asyncio
import inspect
import functools
import logging
import os
import pickle
import sys
from multiprocessing import Pool
```

由于我们将使用异步的 `pool.apply_async` API，我们需要提供在结果和错误上被调用的回调函数。我们在 `asyncio.BaseProtocol` 类定义之外定义它们：

```python
logging.basicConfig(level=logging.DEBUG, stream=sys.stdout)

def on_error(exc, *, transport, peername):
    try:
        logging.exception("On error: Exception while handling a subprocess: %s ", exc)
        transport.write(pickle.dumps(exc))
    finally:
        transport.close()
        logging.info("Disconnected %s", peername)

def on_success(result, *, transport, peername, data):
    try:
        logging.debug("On success: Received payload from %s:%s and successfully executed:\n%s", *peername, data)
        transport.write(pickle.dumps(result))
    finally:
        transport.close()
        logging.info("Disconnected %s", peername)

def handle(data):
    f, args, kwargs = pickle.loads(data)
    if inspect.iscoroutinefunction(f):
        return asyncio.run(f(*args, *kwargs))
    return f(*args, **kwargs)
```

我们没有将它们作为 `CommandProtocol` 的方法，是因为在 `ApplyResult` 实例上调用 `result.wait` 将尝试序列化提供的回调。由于回调是方法，它也会尝试序列化实例，并因为不可序列化的 `multiprocessing.Pool` 属性而失败。

解决这个问题的简单方法是使用可序列化的函数（如果可导入），然后通过 `functools.partial` 传递额外的值（如我们稍后所见）。当进程池内部抛出异常时，将调用错误回调。由于我们注入了传输实例，我们可以将序列化的异常传回调用者，然后调用者可以适当地处理它。

当然，我们在使用结束后关闭传输，以避免资源泄漏。非常类似地，我们序列化结果并在之后关闭传输。使用 `try-finally` 块，我们确保传输始终关闭。`handle` 基本上反序列化传递的数据并尝试解包它，因为我们的“协议”是发送一个包含函数、位置参数元组和关键字参数字典的序列化元组。我们在这里不处理异常，因为它们会冒泡并由 `on_error` 处理。返回值是传递给 `on_success` 的值。

接下来是`CommandProtocol`类。首先，我们定义构造函数，它需要传递给我们一个池实例来处理不同的请求。循环实例用于安排回调，超时用于在结果计算时间过长时强制关闭传输。一个传输属性被初始化为`None`，以保存对当前传输的引用。

```python
Class CommandProtocol(asyncio.BaseProtocol):
    def __init__(self, pool, loop, timeout=30):
        self.pool = pool
        self.loop = loop
        self.timeout = timeout
        self.transport = None
```

接下来，我们需要实现由`asyncio.Transport`实例调用的回调：

```python
def connection_made(self, transport):
    peername = transport.get_extra_info('peername')
    logging.info('%s connected', peername)
    self.transport = transport
```

`command_protocol.connection_made`在客户端连接到服务器时被调用。在这种情况下，我们通过查询传输来存储IP和端口号信息，以获取`peername`。我们还存储对传输的引用以供进一步使用。

`command_protocol.data_received`回调是协议中较好的部分。在这里，我们接收数据，然后将它传递给池。我们在这里不序列化数据。相反，我们等待处理回调被调用。

我们使用`functools.partial`来传递传输实例，以便回调可以返回有效载荷。我们还在`self.timeout`秒后安排`self.close`，如果传输花费时间过长，则强制关闭传输。

```python
def data_received(self, data):
    peername = self.transport.get_extra_info('peername')
    on_error_ = functools.partial(on_error, transport=self.transport, peername=peername)
    on_success_ = functools.partial(on_success, transport=self.transport, peername=peername, data=data)
    result = self.pool.apply_async(handle, (data,), callback=on_success_, error_callback=on_error_)
    self.loop.call_soon(result.wait)
    self.loop.call_later(self.timeout, self.close, peername)
```

`close`方法仅在通过查询`transport.is_closing()`没有关闭传输时被调用。如果尚未关闭，我们将其关闭；否则，我们尝试获取`peername`并在`finally`块中关闭传输：

```python
def close(self, peername=None):
    try:
        if self.transport.is_closing():
            return
        if not peername:
            peername = self.transport.get_extra_info('peername')
    finally:
        self.transport.close()
        logging.info("Disconnected %s", peername)
```

为了启动我们的服务器，我们需要获取一个循环实例，获取一个`multiprocessing.Pool`实例，并创建一个可以传递给`loop.create_server`的`CommandProtocol`工厂。

为此，我们内联一个lambda，它返回一个新的`CommandProtocol`实例，该实例重用我们的池。现在，在每次连接时，都会生成一个新的`CommandProtocol`实例，但我们使用相同的池实例。我们在本地主机和端口8888上启动服务器。我们永远提供服务，并在`finally`块中关闭池。

```python
async def main():
    loop = asyncio.get_running_loop()
    pool = Pool()
    server = await loop.create_server(
        lambda: CommandProtocol(pool, loop),
        '127.0.0.1', 8888)
    try:
        async with server:
            await server.serve_forever()
    finally:
        pool.close()
        pool.join()
    asyncio.run(main())
```

### 注意

`(cloud)pickle`包不能防止恶意代码。不要在不信任的网络上运行此服务器。没有采取任何措施来强化此服务器示例，以保持其专注于协议部分。

## 为简单远程命令客户端编写协议子类

### 问题

我们想要实现一个具有二进制有效载荷的自定义网络协议的客户端。

### 解决方案

由于`pickle`包的限制，它只能加载可导入的序列化函数。由于这并不总是情况，此解决方案功能较弱。

为了更好的序列化支持，我们将使用名为`cloudpickle`的第三方库。它将使我们能够序列化本地（客户端）定义和远程不可访问的函数。

要安装它，使用以下命令：

```
pipenv install cloudpickle==0.6.1
# 或
pip3 install cloudpickle==0.6.1
```

有了我们的`CommandProtocol`，我们现在可以调用序列化的Python函数。

```
import asyncio
import logging
import cloudpickle as pickle
import sys
logging.basicConfig(level=logging.DEBUG, stream=sys.stdout)
class CommandClientProtocol(asyncio.Protocol):
    def __init__(self, connection_lost):
        self._connection_lost = connection_lost
        self.transport = None
    def connection_made(self, transport):
        self.transport = transport
    def data_received(self, data):
        result = pickle.loads(data)
        if isinstance(result, Exception):
            raise result
        logging.info(result)
    def connection_lost(self, exc):
        logging.info('The server closed the connection')
        self._connection_lost.set_result(True)
    def execute_remotely(self, f, *args, **kwargs):
        self.transport.write(pickle.dumps((f, args, kwargs)))
    async def remote_function(msg):
        print(msg) # This will be printed out on the host
        return 42
    async def main():
        loop = asyncio.get_running_loop()
        connection_lost = loop.create_future()
        transport, protocol = await loop.create_connection(
            lambda: CommandClientProtocol(connection_lost),
            '127.0.0.1', 8888)
        protocol.execute_remotely(remote_function, "This worked!")
        try:
            await connection_lost
        finally:
            transport.close()
        asyncio.run(main())
```

### 工作原理

首先，我们调用 `import` 并给 `cloudpickle` 包起别名为 `pickle`：

```python
import asyncio
import logging
import cloudpickle as pickle
import sys
```

接下来是我们的 `CommandClientProtocol` 类。我们传入一个 `asyncio.Future` 实例，用于确保程序在连接断开前不会退出。同时，我们为 `asyncio.Transport` 对象初始化一个空属性：

```python
logging.basicConfig(level=logging.DEBUG, stream=sys.stdout)
class CommandClientProtocol(asyncio.Protocol):
    def __init__(self, connection_lost):
        self._connection_lost = connection_lost
        self.transport = None
```

现在是回调函数。它们与 `CommandProtocol` 类似。当连接建立时，会调用 `connection_made` 并传入相应的传输实例，我们将其保存在同名的属性中：

```python
def connection_made(self, transport):
    self.transport = transport
```

接下来，我们定义 `data_received` 回调，这个回调在 `CommandProtocol` 中也有出现。`on_error` 和 `on_success` 处理器会返回函数调用的结果，或者 `CommandProtocol.handle` 方法中发生的任何异常。我们对负载进行反序列化，如果它是异常则将其抛出。否则，我们记录日志。

```python
def data_received(self, data):
    result = pickle.loads(data)
    if isinstance(result, Exception):
        raise result
    logging.info(result)
```

如果无法再与服务器通信，则会调用 `connection_lost` 方法。在这种情况下，我们希望通过使用 `future.set_result` 来通知我们的 future 它已被消费：

```python
def connection_lost(self, exc):
    logging.info('服务器已关闭连接')
    self._connection_lost.set_result(True)
```

为了方便起见，我们定义了 `execute_remotely` 方法，它接受一个函数或 `协程函数` 及其参数，然后远程调用它们：

```python
def execute_remotely(self, f, *args, **kwargs):
    self.transport.write(pickle.dumps((f, args, kwargs)))
```

我们定义一个在服务器上调用的协程：

```python
async def remote_function(msg):
    print(msg) # 这将在主机上打印输出
    return 42
```

要连接到服务器，我们将一个协议工厂传递给当前运行的事件循环的 `loop.create_connection` 方法。然后调用我们的便捷方法 `protocol.execute_remotely`。我们等待 `connection_lost` future，该 future 已传入我们的 `CommandClientProtocol` 实例中。最后，在 `finally` 块中关闭传输。

```python
async def main():
    loop = asyncio.get_running_loop()
    connection_lost = loop.create_future()
    transport, protocol = await loop.create_connection(
        lambda: CommandClientProtocol(connection_lost),
        '127.0.0.1', 8888)
    protocol.execute_remotely(remote_function, "这成功了！")
    try:
        await connection_lost
    finally:
        transport.close()
    asyncio.run(main())
```

## 编写一个简单的 HTTP 服务器

### 问题

你需要使用 `asyncio.start_server` 构建一个非常简单但功能完整的 HTTP 服务器。

### 解决方案

为此，我们安装第三方 `httptools` 包。请按照 [`https://github.com/MagicStack/httptools`](https://github.com/MagicStack/httptools) 上的安装说明进行操作。在编写本文时，你可以使用：

```bash
pip3 install httptools==0.0.11
# 或
pipenv install httptools==0.0.11
```

使用 `httptools` 模块和 `asyncio.Futures` 进行 HTTP 解析，我们将编写一个 `AsyncioHTTPHandler` 类，用于构建异步 HTTP 服务器。

```
import asyncio
from collections import defaultdict, OrderedDict
from json import dumps
from urllib.parse import urljoin
from wsgiref.handlers import format_date_time
from httptools import HttpRequestParser

class HTTPProtocol():
    def __init__(self, future=None):
        self.parser = HttpRequestParser(self)
        self.headers = {}
        self.body = b""
        self.url = b""
        self.future = future

    def on_url(self, url: bytes):
        self.url = url

    def on_header(self, name: bytes, value: bytes):
        self.headers[name] = value

    def on_body(self, body: bytes):
        self.body = body

    def on_message_complete(self):
        self.future.set_result(self)

    def feed_data(self, data):
        self.parser.feed_data(data)

MAX_PAYLOAD_LEN = 65536
DEFAULT_HTTP_VERSION = "HTTP/1.1"
NOT_FOUND = """
404 | 页面未找到
"抱歉！您要找的页面无法找到"
"""
REASONS = {
    100: "Continue",
    101: "Switching Protocols",
    200: "OK",
    201: "Created",
    202: "Accepted",
    203: "Non-Authoritative Information",
    204: "No Content",
    205: "Reset Content",
    206: "Partial Content",
    300: "Multiple Choices",
    301: "Moved Permanently",
    302: "Found",
    303: "See Other",
    304: "Not Modified",
    305: "Use Proxy",
    307: "Temporary Redirect",
    400: "Bad Request",
    401: "Unauthorized",
    402: "Payment Required",
    403: "Forbidden",
    404: "Not Found",
    405: "Method Not Allowed",
    406: "Not Acceptable",
    407: "Proxy Authentication Required",
    408: "Request Time-out",
    409: "Conflict",
    410: "Gone",
    411: "Length Required",
    412: "Precondition Failed",
    413: "Request Entity Too Large",
    414: "Request-URI Too Large",
    415: "Unsupported Media Type",
    416: "Requested range not satisfiable",
    417: "Expectation Failed",
    500: "Internal Server Error",
    501: "Not Implemented",
    502: "Bad Gateway",
    503: "Service Unavailable",
    504: "Gateway Time-out",
    505: "HTTP Version not supported"
}

class HTTPError(BaseException):
    def __init__(self, status_code):
        assert status_code >= 400
        self.status_code = status_code
        self.reason = REASONS.get(status_code, "")

    def __str__(self):
        return f"{self.status_code} - {self.reason}"

class Response:
    def __init__(self, status_code, headers,
                 http_version=DEFAULT_HTTP_VERSION, body=""):
        self.http_version = http_version
        self.status_code = status_code
        self.headers = headers
        self.reason = REASONS.get(status_code, "")
        self.body = body

    def __str__(self):
        status_line = f"{self.http_version} {self.status_code} {self.reason}\r\n"
        headers = "".join(
            (f'"{key}": {value}\r\n' for key, value in self.headers.items())
        )
        return f"{status_line}{headers}\r\n{self.body}"

def get_default_headers():
    return OrderedDict({
        "Date": format_date_time(None).encode("ascii"),
        "Server": AsyncioHTTPHandler.banner
    })

def response(headers=None, status_code=200, content_type="text/html", http_version=DEFAULT_HTTP_VERSION, body=""):
    if not headers:
        headers = get_default_headers()
    headers.update({"Content-Type": content_type,
                    "Content-Length": str(len(body))})
    return Response(status_code, headers, http_version, body)

def json(headers=None, status_code=200, content_type="application/json", http_version=DEFAULT_HTTP_VERSION, body=None):
    if not body:
        body = {}
    return response(headers, status_code, content_type, http_version, dumps(body))

class AsyncioHTTPHandler:
    allowed_methods = ["GET"]
    version = 1.0
    banner = f"AsyncioHTTPServer/{version}".encode("ascii")
    default_timeout = 30

    def __init__(self, host, timeout=default_timeout):
        self.host = host
        self.routes = defaultdict(dict)
        self.timeout = timeout

    def route(self, *args, method="GET", path=None):
        def register_me(f):
            nonlocal path, self
            if not path:
                path = f.__name__
            http_method = method.upper()
            assert http_method in AsyncioHTTPHandler.allowed_methods
            if not path.startswith("/"):
                path = urljoin("/", path)
            self.routes[http_method][path] = f
            return f
        if args:
            f, = args
            return register_me(f)
        return register_me

    async def on_connection(self, reader, writer):
        try:
            request = await asyncio.wait_for(reader.read(MAX_PAYLOAD_LEN), self.timeout)
            await self.send(writer, await self.handle(request))
        except HTTPError as err:
            if err.status_code == 404:
                await self.send(writer, response(status_code=err.status_code, body=NOT_FOUND))
            elif err.status_code == 405:
                headers = get_default_headers()
                headers.update(Allow=", ".join(AsyncioHTTPHandler.allowed_methods))
                await self.send(writer, json(headers, status_code=err.status_code))
            else:
                await self.send(writer, json(status_code=err.status_code))
        except TimeoutError:
            await self.send(writer, json(status_code=408))
        finally:
            writer.close()

    async def handle(self, request):
        finish_parsing = asyncio.get_running_loop().create_future()
        proto = HTTPProtocol(future=finish_parsing)
        try:
            proto.feed_data(request)
            await finish_parsing
            path = proto.url.decode("UTF-8")
            method = proto.parser.get_method().decode("UTF-8")
        except (UnicodeDecodeError, HttpParserUpgrade):
            raise HTTPError(500)
        if not method.upper() in AsyncioHTTPHandler.allowed_methods:
            raise HTTPError(405)
        handler = self.routes[method].get(path)
        if not handler:
            raise HTTPError(404)
        return await handler(self)

    async def send(self, writer, response):
        writer.write(str(response).encode("ascii"))
        await writer.drain()

host = "127.0.0.1"
port = 1234
server = AsyncioHTTPHandler(host)

@server.route()
async def test_me(server):
    return json(body=dict(it_works=True))

async def main():
    s = await asyncio.start_server(server.on_connection, host, port)
    async with s:
        await s.serve_forever()

try:
    asyncio.run(main())
except KeyboardInterrupt:
    print("Closed..")
```

### How It Works

The steps are described in the following sections.

#### Imports

First the imports:

```python
import asyncio
from collections import defaultdict, OrderedDict
from json import dumps
from urllib.parse import urljoin
from wsgiref.handlers import format_date_time
from httptools import HttpRequestParser
```

#### Protocol Class Definition

Next, we define an `HTTPProtocol` class that will interact with the HTTP requests and handle parsing via the `httptools.HttpRequestParser`. All methods prefixed with `on_*` will be called upon the respective state given by the suffix of the name. For instance, `on_body` will be invoked on receiving the body of the HTTP request.

The `feed_data` method is being passed through to `httptools.HttpRequestParser`, which enables parsing the HTTP request parsing.

```python
class HTTPProtocol():
    def __init__(self, future=None):
        self.parser = HttpRequestParser(self)
        self.headers = {}
        self.body = b""
        self.url = b""
        self.future = future

    def on_url(self, url: bytes):
        self.url = url

    def on_header(self, name: bytes, value: bytes):
        self.headers[name] = value

    def on_body(self, body: bytes):
        self.body = body

    def on_message_complete(self):
        self.future.set_result(self)

    def feed_data(self, data):
        self.parser.feed_data(data)
```

#### Global Definitions

Other definitions include the maximal payload size, the default HTTP version of this server, and a small template in the case of a 404 error:

```python
MAX_PAYLOAD_LEN = 65536
DEFAULT_HTTP_VERSION = "HTTP/1.1"
NOT_FOUND = """
404 | Page not found
"Sorry ! the page you are looking for can't be found"
"""
```

We also must define some messages that accompany the HTTP status codes:

```python
REASONS = {
    100: "Continue",
    # Snip...
    505: "HTTP Version not supported"
}
```

#### Exception Definition

Next, we define an exception that is raised upon HTTP errors, which refers to status codes greater than or equal to 400:

```python
class HTTPError(BaseException):
    def __init__(self, status_code):
        assert status_code >= 400
        self.status_code = status_code
        self.reason = REASONS.get(status_code, "")

    def __str__(self):
        return f"{self.status_code} - {self.reason}"
```

#### Response Class Definition

For sending out responses to HTTP clients that connect to our HTTP server, we define a convenience class `Response`. An HTTP response contains the status code, headers, the HTTP version, and optionally a body. We override the `__str__` method to dump the correct representation of the response for transport (before the encoding).

```python
class Response:
    def __init__(self, status_code, headers, http_version=DEFAULT_HTTP_VERSION, body=""):
        self.http_version = http_version
        self.status_code = status_code
        self.headers = headers
        self.reason = REASONS.get(status_code, "")
        self.body = body

    def __str__(self):
        status_line = f"{self.http_version} {self.status_code} {self.reason}\r\n"
        headers = "".join(
            (f'"{key}": {value}\r\n' for key, value in self.headers.items())
        )
        return f"{status_line}{headers}\r\n{self.body}"
```

#### 定义工具

接下来，我们将默认头定义为一个返回`OrderedDict`的函数，因为头部的顺序很重要。此外，根据 HTTP/1.1 规范，大多数情况下日期被认为是必需的：[`https://www.w3.org/Protocols/rfc2616/rfc2616-sec14.html#sec14.18`](https://www.w3.org/Protocols/rfc2616/rfc2616-sec14.html#sec14.18)。

```python
def get_default_headers():
    return OrderedDict({
        "Date": format_date_time(None).encode("ascii"),
        "Server": AsyncioHTTPHandler.banner
    })
```

以下两个函数由路由处理程序使用，以便方便地以适当的格式返回其有效负载。JSON 处理程序基于响应处理程序，它返回一个响应对象。它添加了一个`Content-Type`参数并计算`Content-Length`头部。此外，JSON 处理程序提供了一个适合 JSON 有效负载的`Content-Type`（`"application/json"`），并返回一个空的 JSON 主体而不是空主体：

```
def response(headers=None, status_code=200, content_type="text/html", http_version=DEFAULT_HTTP_VERSION, body=""):
    if not headers:
        headers = get_default_headers()
    headers.update({"Content-Type": content_type,
                    "Content-Length": str(len(body))})
    return Response(status_code, headers, http_version, body)

def json(headers=None, status_code=200, content_type="application/json", http_version=DEFAULT_HTTP_VERSION, body=None):
    if not body:
        body = {}
    return response(headers, status_code, content_type, http_version, dumps(body))
```

#### 定义 AsyncioHTTPHandler

我们 HTTP 服务器的核心是`AsyncioHTTPHandler`。其职责是响应连接尝试，然后尝试根据解析后的头部信息（如路径等）解析和路由消息。

此外，它提供了一个简单的方法来注册协程作为处理程序来处理请求。为了构建`AsyncioHTTPHandler`，我们定义了类属性`allowed_methods`，其中我们存储当前支持的 HTTP 方法。为了简单起见，我们现在支持`GET`方法。我们有一个版本标志，我们可以在我们的标语中使用它，我们将其编码为 ASCII 字节。我们还有一个默认的超时时间为 30 秒，用于 HTTP 连接。

```
class AsyncioHTTPHandler:
    allowed_methods = ["GET"]
    version = 1.0
    banner = f"AsyncioHTTPServer/{version}".encode("ascii")
    default_timeout = 30
```

接下来，我们定义`__init__`方法，其中我们存储当前主机并传递我们想要使用的实际超时值。我们还使用`dict`作为工厂初始化一个`defaultdict`，作为我们路由的数据结构。

背后的理由是我们不想防御性地访问我们的路由表。相反，我们希望在特定路由没有处理程序时接收一个假值。我们通过 HTTP 方法和路由存储路由。

```
def __init__(self, host, timeout=default_timeout):
    self.host = host
    self.routes = defaultdict(dict)
    self.timeout = timeout
```

下一个方法是用于将 HTTP 处理程序注册到提供的路径。如果未传递，则路径默认为函数名。方法参数通过`str.upper`进行规范化，然后检查在`allowed_methods`中。如果路径不以斜杠开头，则通过`urllib.parse.urljoin`进行连接。然后通过规范化的 HTTP 方法和路径保存路由。查找是类似的。

```
def route(self, *args, method="GET", path=None):
    def register_me(f):
        nonlocal path, self
        if not path:
            path = f.__name__
        http_method = method.upper()
        assert http_method in AsyncioHTTPHandler.allowed_methods
        if not path.startswith("/"):
            path = urljoin("/", path)
        self.routes[http_method][path] = f
        return f
    if args:
        f, = args
        return register_me(f)
    return register_me
```

这个装饰器的最后一部分确保你可以将其用作`@server.route`或`@server.route()`：

```
if args:
    f, = args
    return register_me(f)
return register_me
```

`on_connection`协程方法是 HTTP 服务器的入口点。它处理所有传入的 HTTP 请求。首先，通过`asyncio.wait_for`和`reader.read`等待请求超时期间。

如果超时，我们发送一个带有 HTTP 状态 408 - 请求超时的 HTTP 响应。如果我们收到一个大小为`MAX_PAYLOAD_LEN`或更小的有效负载，我们将有效负载传递给`self.handle`进行解析，并返回一个响应对象或引发`HTTPError`。如果错误源于路由查找失败，我们发送一个带有 404 状态码的 HTTP 响应。

如果客户端请求不允许的方法，我们发送一个带有 405 状态码的 HTTP 响应。HTTP 规范要求我们发送一个包含所有允许的 HTTP 方法的逗号分隔列表的`Allow`头部。

```
async def on_connection(self, reader, writer):
    try:
        request = await asyncio.wait_for(reader.read(MAX_PAYLOAD_LEN), self.timeout)
        await self.send(writer, await self.handle(request))
    except HTTPError as err:
        if err.status_code == 404:
            await self.send(writer, response(status_code=err.status_code, body=NOT_FOUND))
        elif err.status_code == 405:
            headers = get_default_headers()
            headers.update(Allow=", ".join(AsyncioHTTPHandler.allowed_methods))
            await self.send(writer, json(headers, status_code=err.status_code))
        else:
            await self.send(writer, json(status_code=err.status_code))
    except TimeoutError:
        await self.send(writer, json(status_code=408))
    finally:
        writer.close()
```

在`self.handle`中，我们实例化一个新的`HttpProtocol`实例来处理响应。截至本文写作时，我们可以处理以下问题：

*   一个不是 UTF-8 可解码的 HTTP 头部或 HTTP `Upgrade`请求引发一个带有 500 的`HTTPError`，这是`"Internal Error"` HTTP 状态码。

*   一个不允许的 HTTP 方法引发一个带有 405 的`HTTPError`，这是`"Not allowed"` HTTP 状态码。

*   路由查找失败引发一个带有 404 的`HTTPError`，这是（臭名昭著的）“Not found” HTTP 状态码。

我们向`HTTPProtocol`实例传递一个 future 对象，它在整个请求处理时设置。在等待后，`HTTPProtocol`实例包含请求的过去和方法。

```
async def handle(self, request):
    finish_parsing = asyncio.get_running_loop().create_future()
    proto = HTTPProtocol(future=finish_parsing)
    try:
        proto.feed_data(request)
        await finish_parsing
        path = proto.url.decode("UTF-8")
        method = proto.parser.get_method().decode("UTF-8")
    except (UnicodeDecodeError, HttpParserUpgrade):
        raise HTTPError(500)
    if not method.upper() in AsyncioHTTPHandler.allowed_methods:
        raise HTTPError(405)
    handler = self.routes[method].get(path)
    if not handler:
        raise HTTPError(404)
    return await handler(self)
```

最后，我们定义了一个方便的方法，用于以 ASCII 编码写入`StreamWriter`，并在之后使用`drain`以确保有效负载被传输。

```
async def send(self, writer, response):
    writer.write(str(response).encode("ascii"))
    await writer.drain()
```

#### 启动 Web 服务器

要启动 Web 服务器并公开协程方法，我们在回环 IP 地址和端口 1234 下创建 `AsyncioHTTPHandler`。然后，我们为 `/test_me` 路由编写一个处理程序，并通过 `@server.route` 注册它。默认情况下，它将在 `/<function_name>` 下可用，如装饰器部分所述。

```
host = "127.0.0.1"
port = 1234
server = AsyncioHTTPHandler(host)
@server.route
async def test_me(server):
return json(body=dict(it_works=True))
```

这里的关键部分是调用 `asyncio.start_server`，它返回一个 TCP 服务器实例，该实例在给定的主机和端口下使用我们的回调处理每个新连接：

```
async def main():
s = await asyncio.start_server(server.on_connection, host, port)
async with s:
await s.serve_forever()
try:
asyncio.run(main())
except KeyboardInterrupt:
print("Closed..")
```

我们可以通过 Python 进行测试：

```
import urllib.request
with urllib.request.urlopen("http://127.0.0.1:1234/test_me") as f:
print(f.read().decode())
```

或者我们可以使用 `curl`：

```
→ curl http://127.0.0.1:1234/test_me
{"it_works": true}%
```

## 通过 SSH 远程执行 Shell 命令

### 问题

你想要编写一个小型库，它可以执行在 Python 中定义的远程命令，类似于 OS 命令。

### 解决方案

SSH 是一种网络协议，用于安全远程登录和访问远程服务。它在不受信任的网络中在客户端和服务器之间建立安全通道。为此，它通常在 TCP/IP 之上运行，并提供诸如完整性保护、加密和强大的服务器身份验证等功能。

OpenSSH 套件提供了 SSH 客户端实现。OpenSSH 套件的安装概述在下面。

示例通过在它们周围编写子进程包装器来利用 OpenSSH 用户空间工具。为了提供一个跨平台体验，我们部署了一个装饰器模式，我们可以通过关键字参数为每个操作系统传递不同的系统命令。

```
import asyncio
import getpass
import inspect
import logging
import shutil
import subprocess
import sys
import itertools
from functools import wraps

logging.basicConfig(level=logging.INFO)

class NotFoundError(BaseException):
    pass

class ProcessError(BaseException):
    def __init__(self, return_code, stderr):
        self.return_code = return_code
        self.stderr = stderr

    def __str__(self):
        return f"Process returned non 0 return code {self.return_code}.\n" \
               f"{self.stderr.decode('utf-8')}"

def get_ssh_client_path():
    executable = shutil.which("ssh")
    if not executable:
        raise NotFoundError(
            "Could not find ssh client. You can install OpenSSH from https://www.OpenSSH.com/portable.html.\nOn Mac OSX we recommend using brew: brew install OpenSSH.\nOn Linux systems you should use the package manager of your choice, like so: apt-get install OpenSSH\nOn windows you can use Chocolatey: choco install OpenSSH.")
    return executable

class Connection:
    def __init__(self, user=None, host="127.0.0.1", port=22, timeout=None, ssh_client=None):
        self.host = host
        self.port = port
        if not user:
            user = getpass.getuser()
        self.user = user
        self.timeout = timeout
        if not ssh_client:
            ssh_client = get_ssh_client_path()
        self.ssh_client = ssh_client

    async def run(self, *cmds, interactive=False):
        commands = [self.ssh_client,
                    f"{self.user}@{self.host}",
                    f"-p {self.port}",
                    *cmds]
        logging.info(" ".join(commands))
        proc = await asyncio.create_subprocess_exec(*commands,
                                                    stdin=subprocess.PIPE, stdout=
                                                    subprocess.PIPE, stderr=
                                                    subprocess.PIPE, )
        if not interactive:
            stdout, stderr = await asyncio.wait_for(proc.communicate(), self.timeout)
            if proc.returncode != 0:
                raise ProcessError(proc.returncode, stderr)
            return proc, stdout, stderr
        else:
            return proc, proc.stdout, proc.stderr

def command(*args, interactive=False, **kwargs):
    def outer(f):
        cmd = f.__name__
        for key, value in kwargs.items():
            if sys.platform.startswith(key) and value:
                cmd = value
        if inspect.isasyncgenfunction(f):
            @wraps(f)
            async def wrapper(connection, *args):
                proc, stdout, stderr = await connection.run(shutil.which(cmd), *args, interactive=interactive)
                async for value in f(proc, stdout, stderr):
                    yield value
        else:
            @wraps(f)
            async def wrapper(connection, *args):
                proc, stdout, stderr = await connection.run(shutil.which(cmd), *args, interactive=interactive)
                return await f(proc, stdout, stderr)
        return wrapper
    if not args:
        return outer
    else:
        return outer(*args)

@command(win32="dir")
async def ls(proc, stdout, stderr):
    for line in stdout.decode("utf-8").splitlines():
        yield line

@command(win32="tasklist", interactive=True)
async def top(proc, stdout, stderr):
    c = itertools.count()
    async for value in stdout:
        if next(c) >1000:
            break
        print(value)

async def main():
    con = Connection()
    try:
        async for line in ls(con):
            print(line)
        await top(con)
    except Exception as err:
        logging.error(err)

if sys.platform == "win32":
    asyncio.set_event_loop_policy(asyncio.WindowsProactorEventLoopPolicy())
asyncio.run(main())
```

### 如何工作

#### 假设

请注意，此代码对您的机器上的 OpenSSH 客户端做出假设。它假设您的机器上运行着 OpenSSH 守护进程，并且 OpenSSH 服务器通过您在 SSH 配置中配置的证书进行身份验证。它忽略了第一次新的连接尝试可能需要确认提供的指纹的有效性。

首先，我们需要安装一个 OpenSSH 客户端（如果您的系统上尚未安装）。您可以从 [`www.OpenSSH.com/portable.html`](https://www.openssh.com/portable.html) 安装 OpenSSH。

*   在 MacOS X 上，我们建议使用 brew：`brew install OpenSSH`

*   在 Linux 系统上，您应该使用您选择的包管理器，如下所示：`apt-get install OpenSSH`

*   在 Windows 上，您可以使用 Chocolatey：`choco install OpenSSH`

#### 导入

我们将首先导入所需的模块：

```
import asyncio
import inspect
import logging
import shutil
import subprocess
import sys
import itertools
from functools import wraps
import getpass
logging.basicConfig(level=logging.INFO)
```

#### 定义异常

接下来，我们定义一些可能在程序内部发生的异常类：

```
class NotFoundError(BaseException):
pass
```

如果用户未在其系统上安装 OpenSSH 客户端，则会引发此异常。

```
class ProcessError(BaseException):
def __init__(self, return_code, stderr):
self.return_code = return_code
self.stderr = stderr
def __str__(self):
return f"进程返回非 0 返回代码 {self.return_code}。\n" \
f"{self.stderr.decode('utf-8')}"
```

如果返回代码非零，则表示错误代码，将引发此异常。接下来，我们编写一个小的辅助函数来获取 OpenSSH 客户端的路径。如果无法检索 OpenSSH 客户端的路径，则引发我们定义的 `NotFoundError`。

```
def get_ssh_client_path():
executable = shutil.which("ssh")
if not executable:
raise NotFoundError("无法找到 ssh 客户端。您可以从 https://www.OpenSSH.com/portable.html 安装 OpenSSH。\n 在 Mac OSX 上我们建议使用 brew：brew install OpenSSH。\n 在 Linux 系统上您应该使用您选择的包管理器，如下所示：apt-get install OpenSSH\n 在 Windows 上您可以使用 Chocolatey：choco install OpenSSH.")
return executable
```

#### 定义连接类

连接类封装了我们为了围绕 OpenSSH 客户端创建一个工作最小包装器所需的信息的简单子集。连接类捕获：

*   用户

*   主机

*   端口

*   超时

*   OpenSSH 客户端的路径

```
class Connection:
def __init__(self, user=None, host="127.0.0.1", port=22, timeout=None, ssh_client=None):
self.host = host
self.port = port
if not user:
user = getpass.getuser()
self.user = user
self.timeout = timeout
if not ssh_client:
ssh_client = get_ssh_client_path()
self.ssh_client = ssh_client
```

连接类接收一个方法，该方法使用给定的用户、主机、端口、超时和解释器运行传递给它的命令。

### 注意

如果您运行交互式程序，如 `top`，可能会遇到问题，因为等待 `Process.communicate()` 协程将阻塞，直到它引发超时。交互式标志的目的是返回 `stdout` 和 `stderr` 管道，而不是等待 `Process.communicate()` 从它们中读取。

在这种情况下，程序的返回代码不清楚，所以我们不检查它！

```
async def run(self, *cmds, interactive=False):
commands = [self.ssh_client,
f"{self.user}@{self.host}",
f"-p {self.port}",
*cmds]
logging.info(" ".join(commands))
proc = await asyncio.create_subprocess_exec(*commands,
stdin=subprocess.PIPE, stdout=
subprocess.PIPE,
stderr=subprocess.PIPE, )
if not interactive:
stdout, stderr = await asyncio.wait_for(proc.communicate(), self.timeout)
if proc.returncode != 0:
raise ProcessError(proc.returncode, stderr)
return proc, stdout, stderr
else:
return proc, proc.stdout, proc.stderr
```

#### 定义命令装饰器

命令包装器在操作系统操作性和找到我们的可执行文件正确路径方面做了大量工作。

我们可以通过传递 `sys.platform` 的名称 `win32`、`darwin`、`linux` 或 `cygwin` 作为关键字参数键来为目标平台提供命令别名。

命令名称默认为函数名称。交互式标志传递给 `connection.run`，其目的和语义在上文已定义。

我们需要区分异步生成器和协程，因为我们在命令函数内部可能想要使用 `yield` 关键字。

期望命令具有接收进程实例和 `stdout`/`stderr` 缓冲区（字节）或异步生成器的签名，该生成器可以根据交互式标志查询行，顺序如下：

```
def command(*args, interactive=False, **kwargs):
def outer(f):
cmd = f.__name__
for key, value in kwargs.items():
if sys.platform.startswith(key) and value:
cmd = value
if inspect.isasyncgenfunction(f):
@wraps(f)
async def wrapper(connection, *args):
proc, stdout, stderr = await connection.run(shutil.which(cmd), *args, interactive=interactive)
async for value in f(proc, stdout, stderr):
yield value
else:
@wraps(f)
async def wrapper(connection, *args):
proc, stdout, stderr = await connection.run(shutil.which(cmd), *args, interactive=interactive)
return await f(proc, stdout, stderr)
return wrapper
```

这部分是为了我们可以在 `@command` 或 `@command()` 的情况下使用，如果我们对默认选项感到满意。

```
if not args:
return outer
else:
return outer(*args)
```

#### 远程命令示例

我们定义了两个远程命令的示例。一个是 `ls` 命令。其 Windows 等价物是 `dir`，所以我们将其与 `win32` 键一起传递给命令装饰器。

```
@command(win32="dir")
async def ls(proc, stdout, stderr):
for line in stdout.decode("utf-8").splitlines():
yield line
```

我们还提供了一个交互式程序 `top` 的示例。

### 注意

在 Windows 上（据我们所知），没有 `top` 的非 GUI 等价物，所以我们使用了 `tasklist`，它类似于 `ps`。

由于调用 `process.communicate` 会阻塞，所以我们异步迭代 `stdout` 流 1,000 行：

```
@command(win32="tasklist", interactive=True)
async def top(proc, stdout, stderr):
c = itertools.count()
async for value in stdout:
if next(c) >1000:
break
print(value)
```

#### 调用命令

这是调用命令的方式。我们将连接实例传递给它们，如果它们是协程则等待它们，如果它们是异步生成器则通过 `async for` 消费它们：

```
async def main():
    con = Connection()
    try:
        async for line in ls(con):
            print(line)
        await top(con)
    except Exception as err:
        logging.error(err)
```

这部分是必要的，因为 `asyncio` 默认的 `SelectorEventLoop` 在 Windows 上不支持子进程：

```
if sys.platform == "win32":
    asyncio.set_event_loop_policy(asyncio.WindowsProactorEventLoopPolicy())
asyncio.run(main())
```