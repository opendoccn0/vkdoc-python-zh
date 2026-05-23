
# 8. 高级特性

现在你已经对如何使用 FastAPI 构建 REST API 有了足够的了解。在本章中，你将学习如何使用 WebSocket 和 GraphQL 技术构建现代 Web 应用。我们还将探讨 FastAPI 中的事件以及如何集成 Flask 应用。

本章按以下主题组织：

*   WebSockets
*   FastAPI 中的 WebSockets 模块
*   使用 Insomnia 测试 WebSockets
*   多客户端聊天应用
*   GraphQL
*   FastAPI 事件
*   挂载 WSGI 应用

## WebSockets

HTTP 协议是互联网的骨干。我们知道 HTTP 是一种无状态协议。在发送响应后，服务器不会保留客户端的任何详细信息。因此，客户端必须为每次后续交互与服务器重新建立连接。

WebSocket 协议，尽管它基于 HTTP 工作，但通过单个 TCP 连接提供双向通信通道（全双工）。由于连接不会在每次事务后断开，WebSocket 协议非常适合实时应用。

WebSocket 协议引入了 `ws://` 和 `wss://` 作为新的 URI 方案。换句话说，WebSocket URL 的前缀是 `ws://`（或 `wss://` 用于安全的 WebSocket），而不是 `http://`（或安全 HTTP 情况下的 `https://`）。

### WebSockets 如何工作？

如前所述，WebSocket 协议在服务器和客户端之间建立持久的、双向的 TCP 连接。因此，两者之间的实时通信成为可能（图 8-1）。

![](img/537660_1_En_8_Fig1_HTML.png)

图 8-1 REST 与 WebSocket 对比

为了建立 WebSocket 连接，客户端浏览器向服务器发送一个 WebSocket 握手请求以升级连接，并附带一个 `Sec-WebSocket-Key` 标头。服务器确认握手，并在 `Sec-WebSocket-Auth` 标头中插入该密钥的哈希值。

一旦连接建立，它就不再需要遵循 HTTP 协议。服务器应用与每个客户端单独通信。由于 WebSocket 是持久连接，服务器和客户端可以持续交换消息任意时长，直到其中一方选择关闭会话。在 WebSocket 通信中，可以实现事件驱动的 Web 编程。标准 HTTP 只允许客户端请求新数据。而使用 WebSocket 时，则建立了双向通信。

WebSocket 服务器可以用任何服务器端编程语言编写，例如 Python。要使用 Python 构建 WebSocket 服务器和客户端，你需要安装 `websockets` 库。由于它构建在 Python 的 `asyncio` 包之上，你应该使用 Python 3.4 或更高版本。

你可以使用 PIP 安装 `websockets` 库。如果你使用标准选项安装了 `uvicorn`，那么 `websockets` 库应该已经存在于你的工作 Python 环境中：

```bash
pip install uvicorn[standard]
```

### WebSocket 服务器

要启动一个 WebSocket 服务器，请调用 `websockets` 模块中定义的 `serve()` 协程，并提供 `ws_handler`、主机和端口作为参数，例如：

```python
server = websockets.serve(hello, 'localhost', 8765)
```

这里，`hello()` 是 WebSocket 处理程序协程。

好的，作为一名高级文档工程师和翻译员，我将严格遵循您提供的注意事项和示例，将给定的英文文本翻译成中文。

运行服务器直到 WebSocket 处理器协程完成，使用清单 8-1 中所示的语句。

```python
ws = asyncio.get_event_loop()
ws.run_until_complete(server)
ws.run_forever()
```

清单 8-1 asyncio 循环

### 服务器端代码

处理器协程在清单 8-2 中给出。它基本上等待客户端请求连接，消费它接收到的数据，然后发回响应。

```python
import asyncio
import websockets

async def hello(websocket, path):
    name = await websocket.recv()
    print(" {}".format(name))
```

清单 8-2 服务器端代码

### WebSocket 客户端

在客户端同样，你需要一个协程来向 WebSocket 服务器发送连接请求，并异步发送特定数据。当服务器在确认请求后做出响应时，客户端处理传入的数据。以下是客户端协程（清单 8-3）。

```python
import asyncio
import websockets

async def hello():
    async with websockets.connect('ws://localhost:8765') as websocket:
        name = input("What's your name? ")
        await websocket.send(name)
        print("> {}".format(name))
        greeting = await websocket.recv()
        print("< {}".format(greeting))

loop = asyncio.get_event_loop()
loop.run_until_complete(hello())
```

清单 8-3 客户端代码

在客户端，你所要做的就是运行一个 `asyncio` 循环，直到协程完成。

在两个独立的命令终端中运行服务器和客户端代码。在客户端窗口中输入一个字符串。客户端应立即收到响应：

```plaintext
python ws-client.py
What's your name? test
> test
< Hello test!
```

## FastAPI 中的 WebSockets 模块

FastAPI 对 **WebSocket** 协议提供了集成支持。这使得开发实时 Web 应用程序变得容易，这些应用程序可以流式传输数据供 Web、桌面或移动设备客户端使用。

就像 HTTP 路径操作由路径操作装饰器（例如 `@app.get()`、`@app.post()` 等）处理一样，FastAPI 应用对象定义了 `@app.websocket()` 装饰器。它启动一个 WebSocket 服务器，该服务器监听以字符串参数形式给出的 URL 路径上的传入请求。此装饰器下方定义的协程（在清单 8-4 中）处理 WebSocket 协议。

```python
from fastapi import FastAPI, WebSocket

app = FastAPI()
@app.websocket("/test")
```

清单 8-4 WebSocket 装饰器

`fastapi.WebSocket` 模块提供了必要的功能来向客户端发送数据和从客户端接收数据。每当客户端使用 `ws://` 或 `wss://` 协议访问 URL 时，都会调用 WebSocket 路径操作函数，该函数接受传入请求并使用 `async receive()` 方法处理传入数据（`receive()` 方法还有其他变体，例如 `receive_text()` 和 `receive_json()` 方法）。它可以使用 `async send()` 将数据发送回客户端——同样也有 `send_text()` 和 `send_json()` 方法。

让我们定义一个简单的异步函数来处理 WebSocket 连接请求，如清单 8-5 所示。

```python
@app.websocket("/test")
async def test(websocket: WebSocket):
    await websocket.accept()
    while True:
        request = await websocket.receive_text()
        print(request)
        while True:
            i = random.randint(1, 1000)
            await websocket.send_text(str(i))
            if i == 100:
                break
```

清单 8-5 WebSocket 的 URL 路由

在确认请求后，此函数运行一个循环并发送一系列随机数。

客户端会发生什么？客户端应用可能是一个 **React** 或 **Angular** 应用程序，或者是一个使用原生代码与后端通信的移动应用。为简单起见，我们将使用一个简单的网页作为客户端。我们还在其中包含一些 JavaScript 代码来处理 WebSocket 通信。

要在 JavaScript 代码中打开一个新的 WebSocket 连接，请在 URL 中使用特殊协议 `ws`：

```javascript
var ws = new WebSocket("ws://localhost:8000/test");
```

请记住，我们的 FastAPI 应用将在 `/test` URL 上运行 WebSocket 服务器。



# WebSocket 事件监听

一旦套接字建立，我们需要监听其上的以下事件：

*   `open`：接受请求后建立连接
*   `message`：服务器或客户端接收到的数据
*   `error`：WebSocket 错误
*   `close`：当客户端或服务器关闭连接时

# HTML 页面按钮与 WebSocket 连接

HTML 页面中有一个按钮。其 `onclick` 事件调用 `handleOnClick()` 函数，向我们的 FastAPI 代码设置的 WebSocket 发送连接请求。对于服务器发送的每条消息，客户端都会接收随机数，这些数字会呈现在页面上。将 HTML 脚本（清单 8-6）保存为 test.xhtml。

```javascript
var ws = new WebSocket("ws://localhost:8000/test");
ws.onmessage = event => {
  var number = document.getElementById("number");
  number.innerHTML = event.data;
};
handleOnClick = () => {
  ws.send("Hi WebSocket Server");
};
```

# Streaming Numbers

Streaming numbers appear here

Click Me

# 清单 8-6: JavaScript 中的 WebSocket 客户端

```javascript
// JavaScript 代码
```

# 运行 Uvicorn 服务器

运行 Uvicorn 服务器，然后在浏览器中打开 test.xhtml。当您点击浏览器中的按钮时，FastAPI 代码中的 `test()` 函数触发并开始发送随机数。数字开始出现在网页上，直到生成的数字恰好为 100。

# 清单 8-7: 渲染 HTML 表单

```python
@app.get("/", response_class=HTMLResponse)async def hello(request: Request):
  file = open("templates/socket.xhtml");
  html = file.read();
```

# 清单 8-8: 客户端表单

```html
<!-- HTML 表单 -->
WebSocket Client

Close

<!-- 清单 8-8: 客户端表单 -->
```

# 请注意

请注意，`<ul>` 元素（其 Element Id 为 messages）用于回显发送的消息。

# 发送消息的 JavaScript 函数

```javascript
function sendMessage(event) {
  var input = document.getElementById("sendText");
  ws.send(input.value);
  input.value = '';
  event.preventDefault();
}
```

# 清单 8-9: 用于发送消息的 JavaScript 函数

```javascript
// 清单 8-9: 用于发送消息的 JavaScript 函数
```

# WebSocket 处理器函数

```python
from fastapi import WebSocket
@app.websocket("/ws")
async def ws_handler(websocket: WebSocket):
  await websocket.accept();
  while True:
    data = await websocket.receive_text();
    await websocket.send_text(f"Message text was: {data}");
```

# 清单 8-10: WebSocket 处理器函数

```python
# 清单 8-10: WebSocket 处理器函数
```

# 客户端消息监听器

```javascript
ws.onmessage = function(event) {
  var messages = document.getElementById('messages');
  var message = document.createElement('li');
  var content = document.createTextNode(event.data);
  message.appendChild(content);
  messages.appendChild(message);
};
```

# 清单 8-11: JavaScript 客户端中的消息监听器

```javascript
// 清单 8-11: JavaScript 客户端中的消息监听器
```

# 关闭 WebSocket 连接

```javascript
handleOnClick = () => {
  ws.close();
  alert("Connection Closed");
};
```

# 清单 8-12: 关闭 WebSocket 连接

```javascript
// 清单 8-12: 关闭 WebSocket 连接
```

# 访问 FastAPI 应用

当 FastAPI 应用运行时，访问 http://localhost:8000/ 以打开一个聊天窗口。图 8-2 显示了如果点击“关闭”按钮时出现的警告框。

![图 8-2](img/537660_1_En_8_Fig2_HTML.jpg)

# 使用 Insomnia 测试 WebSocket

除了使用前端应用程序（如前例所示）之外，还有许多工具可用于测试 WebSocket 服务器通信。开发者经常使用 Postman 和 Insomnia 等应用来测试 WebSocket API 端点。

Insomnia 是一款跨平台桌面应用程序，用于测试 REST、WebSocket 和 GraphQL API。它拥有易于使用的界面，并且对所有人免费。可从 [https://insomnia.rest/download](https://insomnia.rest/download) 下载。

要测试前例中定义的 `/ws` 端点，请从 Insomnia GUI 创建一个新的 WebSocket 请求，输入 URL http://localhost:8000/ws，然后点击“连接”按钮。之后，您可以发送消息并获取响应。WebSocket 通信会话的示例如图 8-3 所示。

![图 8-3](img/537660_1_En_8_Fig3_HTML.jpg)

# 多客户端聊天应用

WebSocket 是一种双向通信协议，这一特性使其成为构建实时应用的理想选择。在本节的示例中，我们将扩展前一个示例，实现一个允许多个客户端同时交互的聊天应用。一个客户端提交的消息将广播给所有打开的连接。在本示例中，我们还将处理套接字断开连接的事件。

维护当前活动连接列表以及发送和广播消息的功能由清单 8-13 中的 `Connection_handler` 类处理。

```python
class Connection_handler:
  def __init__(self):
    self.connection_list: List[WebSocket] = []
  async def connect(self, websocket: WebSocket):
    await websocket.accept()
    self.connection_list.append(websocket)
  def disconnect(self, websocket: WebSocket):
    self.connection_list.remove(websocket)
  async def send_message(self, message: str, websocket: WebSocket):
    await websocket.send_text(message)
  async def broadcast(self, message: str):
    for connection in self.connection_list:
      await connection.send_text(message);
```

# 清单 8-13: Connection_handler 类

```python
# 清单 8-13: Connection_handler 类
```

# 应用程序代码

应用程序代码（清单 8-14）使用 `connection_list` 来维护所有 WebSocket 客户端对象的列表。每当接受来自客户端对象的连接请求时，它就会被追加到列表中。同样，当客户端断开连接时，它会从列表中移除。`broadcast()` 方法将消息发送给列表中当前所有可用的客户端。

代码中的 `@app.websocket()` 装饰器将请求 URL 中的路径参数解析为 `client_id`，并将其传递给其下方的操作函数。

在该函数内部，接受传入的连接请求，并将消息发送给所有活动连接。`Connection_handler` 也会更新其活动连接列表。

当服务器检测到某个客户端已断开连接时，所有其他客户端都会收到相应的通知。清单 8-14 展示了 WebSocket 操作函数的代码。

```python
# 清单 8-14: WebSocket 操作函数
```

# 清单 8-14: WebSocket 操作函数

```python
# 清单 8-14: WebSocket 操作函数
```



```
manager = Connection_handler()
@app.websocket("/ws/{client_id}")
async def websocket_endpoint(websocket: WebSocket, client_id: int):
    await manager.connect(websocket)
    try:
        while True:
            data = await websocket.receive_text()
            await manager.send_message(f"You wrote: {data}", websocket)
            await manager.broadcast(f"Client #{client_id} says: {data}")
    except WebSocketDisconnect:
        manager.disconnect(websocket)
        await manager.broadcast(f"Client #{client_id} left the chat")
```

FastAPI 代码中用于 **"/"** URL 路由的 `hello()` 函数保持与之前示例相同。

我们需要修改 `socket.xhtml`（清单 8-15）中的 JavaScript 代码。我们需要生成一个随机的客户端 ID，将其显示在聊天页面上，并将其作为参数包含在请求 URL 中。

```
var client_id = Math.floor(Math.random() * 100);
document.querySelector("#wsID").textContent = client_id;
var ws = new WebSocket(`ws://localhost:8000/ws/${client_id}`);
```

其余 JavaScript 功能保持不变。在 HTML 的 body 部分，提供一个 ID 为 **wsID** 的 span 元素，如清单 8-16 所示。

```
WebSocket 客户端
您的 ID：

关闭

清单 8-16
修改后的客户端表单
```

运行 Uvicorn 来提供 FastAPI 应用服务。打开多个浏览器窗口，并在每个窗口中输入 `http://localhost:8000/` 网址。每个窗口都会显示一个唯一的、随机的客户端 ID（图 8-4）。尝试从每个窗口发送消息，并观察消息广播到所有窗口。从其中一个浏览器中，点击**关闭**按钮（或直接关闭窗口）。其余打开的窗口将收到有客户端离开的通知。

![](img/537660_1_En_8_Fig4_HTML.jpg)

WebSocket 客户端的两个网页截图。1. 客户端 ID 为 88。2. 客户端 ID 为 6。两者都有客户端 ID、文本框、提交和关闭按钮。

图 8-4
使用 WebSocket 的多客户端聊天

GraphQL
尽管 REST 被广泛认为是设计 Web API 的标准，但 REST API 往往过于僵化，因此无法处理不断变化的客户端需求。
**GraphQL** 的开发旨在解决 REST API 的缺点和低效问题，并提供更灵活、更高效的替代方案。
REST 的一个主要缺点是客户端下载的信息量超过了其实际消费所需。API 端点的响应可能包含对客户端来说多余的大量信息，因为客户端可能只需要资源的某些细节。
REST 的另一个问题是，特定端点无法提供客户端所需的足够信息。因此，客户端可能需要发出额外的请求来满足其需求。
GraphQL 由 **Facebook** 开发并开源。由于其高效性和灵活性，GraphQL 现在被认为是 REST 架构的一种新的 API 替代方案。
凭借其声明式数据获取能力，GraphQL 客户端能够精确地向 API 请求其所需的数据。GraphQL 的另一个特性是，GraphQL 服务器只暴露一个端点，而 REST 则定义了多个端点。因此，GraphQL 服务器不会返回固定的数据结构，而是根据客户端请求精确地响应数据。
与常见的误解相反，GraphQL 并非数据库技术。GraphQL 是一种用于 API 的查询语言，与数据库使用的 SQL 无关。从这个意义上说，它独立于任何类型的数据库。您可以在任何需要 API 的上下文中使用它。

图 8-5 展示了 GraphQL 架构。

![](img/537660_1_En_8_Fig5_HTML.jpg)

应用客户端与数据库之间通信的流程图。客户端包括 iOS 应用、Android 应用和 Web 应用，通过 GraphQL 查询流向 GraphQL 服务器并返回有效负载。GraphQL 服务器分为两个数据库。

图 8-5
GraphQL 架构

模式定义语言
作为第一步，您需要定义将要开发的 API 的模式。GraphQL 使用模式定义语言（**SDL**）来编写 API 模式。

清单 8-17 中的示例展示了如何使用 SDL 定义 Book 类型。

```
type Book {
    title: String!
    price: Int!
}
```

我们在 Book 类型中定义了两个字段：`title`（字符串类型）和 `price`（整数类型）。在 SDL 中，类型后面的 **!** 符号表示该字段是必需的，不能为空。

如前所述，GraphQL API 只暴露一个端点。相反，REST API 有多个端点，返回固定的数据结构。GraphQL 之所以能工作，是因为它返回的数据结构不是固定的。事实上，它在本质上是完全灵活的。因此，客户端可以精确地确定自己的需求。

然而，为了精确地定义需求，客户端必须以查询的形式向服务器提供更多信息。

查询

以下是客户端可以发送给服务器的查询示例（清单 8-18）。

```
{
    books {
        title
    }
}
```

此查询中的 `books` 字段称为查询的根字段。根字段中的 `title` 字段称为查询的**载荷**。此查询将返回当前所有可用书籍的列表。

在这里，响应只包含每本书的标题，而服务器返回的响应中不包含价格。这是因为 GraphQL 允许你精确地指定所需内容。这里，`title` 是查询中包含的唯一字段。

你只需在需要时将另一个字段包含在查询的载荷中即可（清单 8-19）。

```
{
    books {
        title
        price
    }
}
```

变更

大多数应用程序都不可避免地需要修改后端当前可用的数据。GraphQL 使用变更来进行此类修改。变更分为三种类型：

*   创建或添加新数据
*   更新或修改数据
*   删除数据

变更的结构与查询类似，但必须在定义中使用 **mutation** 关键字。要创建一本新书，变更可以如清单 8-20 所示。

```
mutation {
    createBook(title: "Python Programming", price: 750) {
        title
        price
    }
}
```

请注意，变更类型也有一个根字段——名为 `createBook`。它接受两个参数，用于指定新书的标题和价格。

以下是服务器对上述变更的响应：

```
"createBook": {
    "title": "Programming in Python",
    "price": 750,
}
```

订阅

在 GraphQL 术语中，有订阅的概念，这样就能与服务器建立实时连接，客户端可以立即获取重要事件的信息。

如果客户端订阅了一个事件，那么当该特定事件实际发生时，服务器就会将相应的数据推送给它。订阅不遵循典型的“请求-响应周期”（如查询和变更所做的那样）。它们是发送给客户端的数据流。

对 Book 类型上发生的事件的订阅如清单 8-21 所示。

```
subscription {
    newBook {
        title
        price
    }
}
```

模式

在 GraphQL 中，模式的概念非常重要。客户端如何请求数据取决于模式的定义。它有点像服务器和客户端都遵守的契约。

GraphQL 模式是 GraphQL 根类型的集合。特殊的根类型（前面描述的那些）包含在 API 模式的定义中：

```
type Query { ... }
type Mutation { ... }
type Subscription { ... }
```

客户端请求使用 `Query`、`Mutation` 和 `Subscription` 类型作为与服务器通信的入口点。

Strawberry GraphQL

包括 Python 在内的许多编程语言都支持实现 GraphQL 通信模式。GraphQL 模式定义语言的声明性特性非常适合 Python。随着较新版本的 Python 以 `asyncio` 的形式提供异步处理能力，Python 现在已成为许多 GraphQL 开发人员的自然选择。

有相当多的 Python 库可用于实现 GraphQL 协议。以下是一些库：

*   Ariadne
*   Strawberry
*   Tartiflette
*   Graphene
```



# FastAPI 和 GraphQL 的集成

FastAPI 的最新版本推荐使用 **Strawberry** 库来处理 GraphQL。Strawberry 利用了 Python 的 `dataclasses`、类型提示和 ASGI 标准，所有这些也是 FastAPI 的基础。

## 安装 Strawberry

首先，使用 PIP 命令安装 Strawberry 包：

```bash
pip install strawberry-graphql[fastapi]
```

## 定义 Book 类

我们现在声明一个 `Book` 类，其中包含 `title`、`author` 和 `price` 字段，并在其顶部使用 `@strawberry.type` 装饰器。

```python
import strawberry

@strawberry.type
class Book:
    title: str
    author: str
    price: int
清单 8-22
Strawberry-GraphQL 中的 Book 类型
```

## 添加 Query 类型

接下来，我们需要在我们的模式中添加一个 `Query` 类型。

```python
@strawberry.type
class Query:
    @strawberry.field
    def book(self) -> Book:
        return Book(title="The Godfather", author="Mario Puzo", price=750)
清单 8-23
Strawberry-GraphQL 中的 Query Book 类型
```

## 创建 GraphQL 应用程序

Query 类中的 `book()` 方法返回一个 `Book` 类的实例。

如前所述，GraphQL 模式由 Query、Mutation 和 Subscription 组成。目前，我们有了 Query 类。将其作为参数用于 Schema 构造函数，并从模式中获取 GraphQL 应用程序对象。

```python
from strawberry.asgi import GraphQL

schema = strawberry.Schema(query=Query)
graphql_app = GraphQL(schema)
清单 8-24
GraphQL 对象
```

## 添加 FastAPI 路由

最后，声明 FastAPI 对象，并添加 URL 路由 `"/book"`，该路由将调用可调用的 GraphQL 对象。

```python
from fastapi import FastAPI

app = FastAPI()
app.add_route("/book", graphql_app)
清单 8-25
GraphQL 的 FastAPI 路由
```

## 启动 FastAPI 应用程序

在 Uvicorn 服务器上启动 FastAPI 应用程序，并在你喜欢的浏览器中访问 `http://localhost:8000/book` 网址。一个名为 **GraphiQL** 的浏览器内工具会启动。

![](img/537660_1_En_8_Fig6_HTML.jpg)

图 8-6
GraphiQL IDE

使用 GraphiQL IDE 的 Explorer 栏输入清单 8-26 中的查询。

```graphql
query MyQuery {
  book {
    title
    author
    price
  }
}
清单 8-26
GraphiQL IDE 中的查询
```

运行查询，结果将显示在 IDE 的输出窗格中。

![](img/537660_1_En_8_Fig7_HTML.jpg)

图 8-7
GraphiQL 中的查询结果

## 测试 GraphQL 端点

我们之前使用过 Insomnia 工具来测试 WebSocket 通信。Insomnia 也支持测试 GraphQL 端点。

![](img/537660_1_En_8_Fig8_HTML.jpg)

图 8-8
用于 GraphQL 测试的 Insomnia

## 添加 Mutation 类

要执行创建、更新和删除操作，我们需要在 GraphQL 模式中添加变更（mutations）。

```python
@strawberry.type
class Mutation:
    @strawberry.mutation
    def add_book(self, title: str, author: str, price: int) -> Book:
        return Book(title=title, author=author, price=price)
代码清单 8-27
Mutation 类
```

当浏览器访问 GraphQL 端点 **/book** 时，使用代码清单 8-28 中的代码片段在 **GraphiQL** IDE 中运行该变更。

```graphql
mutation {
  addBook(
    title: "Harry Potter Collection",
    author: "J.K.Rowling",
    price: 2500
  ) {
    title
    author
    price
  }
}
代码清单 8-28
变更函数的参数
```

GraphiQL 的输出结果如图 8-9 所示。

![](img/537660_1_En_8_Fig9_HTML.jpg)

图 8-9
变更的 GraphiQL

## FastAPI 事件

FastAPI 事件允许你在应用程序启动和关闭时执行特定的操作。例如，你可以使用 `@app.on_event("startup")` 和 `@app.on_event("shutdown")` 装饰器来记录服务器的启动和关闭时间。

```python
from fastapi import FastAPI
import datetime

app = FastAPI()
@app.on_event("startup")
def startup_event():
    print('Server started\n')
    log = open("log.txt", mode="a")
    log.write("Application startup at {}\n".format(datetime.datetime.now()))
    log.close()

@app.on_event("shutdown")
async def shutdown_event():
    print('server Shutdown :', datetime.datetime.now())
    log = open("log.txt", mode="a")
    log.write("Application shutdown at {}\n".format(datetime.datetime.now()))
    log.close()
代码清单 8-29
FastAPI 事件
```

## 挂载 WSGI 应用程序

FastAPI 允许你将现有的 Flask/Django 应用程序作为子应用程序挂载到 FastAPI 应用中。这可以通过使用 `WSGIMiddleware` 实现。

```python
from fastapi.middleware.wsgi import WSGIMiddleware
from flask import Flask

flask_app = Flask(__name__)
@flask_app.route("/")
def index_flask():
    return "Hello World from Flask!"

app = FastAPI()
app.mount("/flask", WSGIMiddleware(flask_app))
代码清单 8-32
挂载 Flask 应用
```

## 总结

至此，我们结束了对 FastAPI 框架一些高级特性的讨论。在下一章中，我们将学习如何通过安全措施和测试来增强我们的 FastAPI 代码的健壮性和可靠性。

