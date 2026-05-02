# 在此处定义其余路径操作函数
列表 7-10
books 子应用
```

请注意，这两个应用都是独立的，可以独立运行。

在操作系统命令行终端中，进入 `albums` 文件夹，运行以下命令启动 albums 应用：

```
uvicorn albums:albums --reload
```

访问 http://localhost:8000/docs 网址，可以查看 albums 应用的文档。

类似地，在 `books` 文件夹内运行另一个独立应用 books：

```
uvicorn books:books –reload
```



现在，http://localhost:8000/docs 这个 URL 会显示 books 应用的 Swagger UI。

要将这些应用作为子应用挂载到主应用代码中，需要从其各自的包中导入 `albums` 和 `books` 对象，然后将它们挂载到主应用对象上（清单 7-11）。

```
from fastapi import FastAPI
from albums import albums
from books import books
app = FastAPI()
@app.get("/stores")
async def root():
return {"message": "Home page"}
app.mount("/albumapi", albums.albums)
app.mount("/bookapi", books.books)
Listing 7-11
挂载子应用
```

运行服务器后，http://localhost:8000/docs URL 仅显示主应用的路由。albums 应用的路由现在挂载在 **“/albumapi”** 下；因此，该子应用的路由（图 7-5）现在可以通过 http://localhost:8000/albumapi/docs 访问。

![](img/537660_1_En_7_Fig5_HTML.jpg)

截图显示，顶部有服务器、album a p i，默认选项下方有 get 按钮。

图 7-5
已挂载的 albums 应用的路由

类似地，books 应用的文档现在可以在 http://localhost:8000/bookapi/docs 找到（图 7-6）。

![](img/537660_1_En_7_Fig6_HTML.jpg)

截图显示，顶部有服务器、book a p i，默认选项下方有 get 按钮。

图 7-6
已挂载的 books 子应用的路由

依赖项
FastAPI 应用中的路径操作函数在其上下文中可能需要参数来进行处理。用户通过请求 URL 本身传递路径参数和查询参数。另一方面，请求体参数则从请求体中读取，通常由 HTML 表单通过 POST 方法提交。
然而，有时路径操作函数依赖于某些其他因素。这些被称为操作的依赖项。我们需要将这些依赖项注入到函数的上下文中。FastAPI 有一个 `Depends()` 函数，其返回值作为依赖项参数被注入。
你可能还记得，我们在上一章（**第****6** **章 – 使用数据库**）中使用过这个 `Depends()` 参数。显然，每个对数据库执行 CRUD 操作的路径函数都需要连接对象。我们没有在每个函数内部本地设置连接对象，而是使用了 `get_db()` 函数并将其返回值注入到每个操作函数中。
依赖注入机制在需要跨多个路径操作使用相同代码逻辑时特别有用。它还有助于强制执行身份验证检查并确保满足要求，例如仅允许具有特定角色的用户访问等。

依赖注入示例
让我们通过这个简单的例子来理解 FastAPI 中的依赖是如何工作的。假设某个 Web 应用的服务在每周日对用户不可用。自然，当用户访问任何 URL 时，其映射的函数都需要判断当天是否是周日。与其在每个路径操作函数中都编写用于此目的的代码，更便捷的方法是编写一个函数并使用它来注入依赖项。

清单 7-12 展示了一个简单的 Python 函数，它返回一个与当前日期是星期几相对应的数字。对于周一，它返回 0；对于周日，它返回 6。

```
def dow():
from datetime import datetime
dow=datetime.now().weekday()
return dow
Listing 7-12
依赖函数
```

现在，让我们在路径操作协程中将此函数用作 `Depends` 的参数（清单 7-13）。

```
@app.get("/")
async def root(day=Depends(dow)):
if day==6:
return {"message": "Service not available on Sunday"}
return {"message": "Home page"}
Listing 7-13
使用 Depends()
```

如果用户在周日访问 **“/”** 路由，他们将收到“Service not available”消息；在其他日子，应用的 JSON 响应将是 `"`Home Page`"` 消息。

将查询参数作为依赖项
依赖函数可以是一个普通函数，也可以是一个使用 `async def` 定义的协程。`async` 依赖项可以从 async 路径操作函数或普通路径操作函数中调用。同样，普通依赖项也可以从 async 以及普通路径操作函数中调用。

在示例中（清单 7-14），FastAPI 应用有两个路由，分别用于获取人员列表和员工列表。列表的范围由一个依赖函数 `properties()` 决定，该函数使用 `async` 关键字定义。

```
async def properties(x: int, y: int):
return {"from": x, "to": y}
Listing 7-14
带参数的依赖函数
```

此协程返回的字典对象将查询参数注入到 `get_persons()` 操作函数中（清单 7-15）。

```
from fastapi import Depends, FastAPI
app = FastAPI()
persons=[
{"name": "Tom", "age": 20},
{"name": "Mark", "age": 25},
{"name": "Pam", "age": 27}
]
@app.get("/persons/")
async def get_persons(params: dict = Depends(properties)):
return persons[params['from']:params['to']]
Listing 7-15
参数化依赖注入
```

在收到客户端对 **“/persons/”** URL 路径的请求后，FastAPI 会解析依赖项，以提供 x 和 y 作为查询参数。请查看图 7-7 中 `get_persons()` 函数的文档。

![](img/537660_1_En_7_Fig7_HTML.jpg)

Swagger UI 中 persons a p i 的 get 窗口截图。在参数下，x 整数的值为 1，y 整数的值为 3。

图 7-7
将查询参数作为依赖项

FastAPI 返回 `persons[x:y]` 的一个切片列表。假设我们提供值 x=1 和 y=3，Swagger UI 构建的请求 URL 将是 http://localhost:8000/persons/?x=1&y=3（图 7-8）。

![](img/537660_1_En_7_Fig8_HTML.jpg)

Swagger UI 中响应窗口的截图。顶部是包含 3 行的 curl 部分，其下方是请求 URL。服务器响应代码为 200。响应体包含两个名字，Mark 和 Pam，他们的年龄分别是 25 和 27。

图 7-8
注入了查询参数的 Swagger UI

相同的依赖项也被用于将列表索引注入到 `get_employees()` 函数中，如清单 7-16 所示。

```
employees=[
{"name": "Tom", "salary": 20000},
{"name": "Mark", "salary": 25000},
{"name": "Pam", "salary": 27000}
]
@app.get("/employees/")
async def get_employees(params: dict = Depends(properties)):
return employees[params['from']:params['to']]
Listing 7-16
Depends() 注入查询参数
```

实际上，这展示了使用依赖函数的主要目的，因为相同的代码逻辑被用于两个路径操作。

参数化依赖函数
依赖函数与任何其他普通的 Python 函数一样，在其声明中可能有一个或多个参数。你甚至可能有一个自身依赖于另一个函数的依赖函数。

API 通常通过授权密钥分发给用户。在登录时，用户提供密钥以及身份凭证，例如 ID 和密码。在示例中（清单 7-17），**“/”** 路由将这些值作为 cookies 添加到服务器的响应中。


```content
```
from fastapi import FastAPI, Request, Depends
from fastapi.responses import Response
app = FastAPI()
@app.get("/")
async def index(request:Request, response: Response):
response.set_cookie(key="user", value="admin")
response.set_cookie(key="api_key", value="abcdef12345")
return {"message":"Home Page"}
清单 7-17
插入 Cookie 的路径操作
```

当客户端请求 GET 操作以获取对象列表时，
应用程序会验证 API 密钥是否已设置。为此，我们在
清单 7-18 中定义了一个
`credentials()`
函数。

```
def credentials(request):
dct=request.cookies
try:
return dct['api_key']
except:
return None
清单 7-18
参数化依赖函数
```

由于此验证对于应用程序中的每个
操作都是必需的，因此 `credentials()` 函数成为了
依赖项。请注意，此函数需要 Request 对象作为
参数来获取 **'api_key'** cookie。该参数
由路径操作函数传递给它，如清单 7-19 所示。

```
persons=[
{"name": "Tom", "age": 20},
{"name": "Mark", "age": 25},
{"name": "Pam", "age": 27}
]
@app.get("/persons/")
async def get_persons(key=Depends(credentials(Request))):
if key==None:
return {"message":"API key not validated"}
else:
return persons
清单 7-19
由 Depends() 注入的 Cookie
```

如果在未注册 **api_key** cookie 的情况下访问 http://localhost:8000/persons URL，
浏览器会显示“API key not validated”
消息。但是，如果设置了 cookie，则会渲染人员列表
（清单 7-20）。

```
[
{
"name": "Tom",
"age": 20
},
{
"name": "Mark",
"age": 25
},
{
"name": "Pam",
"age": 27
}
]
清单 7-20
Cookie 验证后的响应
```

使用类作为依赖项

除了使用函数（普通函数或异步函数），还可以使用类。让我们将
`properties()`
函数转换为一个 properties 类，并将其用作依赖项（清单
7-21）。

```
class properties:
def __init__(self, x:int, y:int):
self.x=x
self.y=y
清单 7-21
依赖类
```

要将其用作依赖项，请将类名作为参数传递给
`Depends()`
函数（清单
7-22）。

```
@app.get("/persons/")
async def get_persons(params: properties = Depends(properties)):
return persons[params.x:params.y]
清单 7-22
使用类进行依赖注入
```

请注意，`Depends()` 函数现在返回的是
properties 类的一个对象，而不是之前示例中的 `dict`。实例变量 x 和 y 用于对 persons 列表进行切片。
您也可以使用可调用类作为依赖项。在 Python 中，
可调用类是指重写了 `__call__()` 方法（Python 的
魔术方法之一）的类。因此，此类类的对象表现为
可调用对象，即函数。

让我们像清单 7-23 那样修改 properties 类。

```
class properties:
def __call__(self, x:int, y:int):
self.x=x
self.y=y
return self
清单 7-23
可调用类作为依赖项
```

在操作函数内部，清单 7-24 中的 `Depends()` 函数使用
此类的对象作为参数。

```
@app.get("/persons/")
async def get_persons(params: properties = Depends(properties())):
return persons[params.x:params.y]
@app.get("/employees/")
async def get_employees(params: properties = Depends(properties())):
return employees[params.x:params.y]
清单 7-24
使用可调用对象作为依赖项
```

数据库会话依赖项
在上一章（**第****6****章 – 使用
数据库**）中，我们使用了依赖注入来使
数据库上下文可用于
操作函数。

上一章“SQLAlchemy”部分中 GET 操作的代码
在此重复（清单 7-25）。

```
def get_db():
db = session()
try:
yield db
finally:
db.close()
@app.get('/books', response_model=List[Book])
def get_books(db: Session = Depends(get_db)):
recs = db.query(Books).all()
return recs
清单 7-25
生成器函数作为依赖项
```

为了从数据库表中获取记录，
`get_books()`
函数需要
数据库会话对象。它在此处由 `get_db()` 函数
注入。
`get_db()`
依赖函数看起来像一个
普通的 Python 函数。但是，它没有使用 `return`，而是使用了
`yield`
语句。尽管 `yield` 与
`return` 类似，都会向调用环境返回一个值，但两者之间存在一个
主要区别。`yield` 语句
返回一个生成器对象，但不会退出函数。这允许执行
某些清理操作，例如在路径操作发送其响应后关闭连接。

依赖函数也可以在 Python 的
上下文管理器语法中使用 `yield`，如清单 7-26 所示。

```
def get_db():
with session() as db:
yield db
清单 7-26
使用上下文管理器的依赖项
```

装饰器中的依赖项
有时，依赖函数的返回值
不需要注入到操作函数中。但是，您仍然
需要解析该依赖项。换句话说，
依赖函数必须在路径操作之前执行。
为此，请在路径装饰器中声明依赖项。

例如，您想确保客户端请求包含一个
特定的自定义标头。如果未检测到所需的标头，依赖函数（清单 7-27）会引发
异常。

```
async def verify_header(X-Web-Framework: str = Header()):
if X-Web-Framework != "FastAPI":
raise HTTPException(status_code=400, detail="Invalid Header")
清单 7-27
插入标头的路径操作
```

请注意，此函数不返回任何值。因此，它不会
在操作函数中注入任何参数。但是，我们可以通过在装饰器本身中定义 `Depends()` 参数
来强制解析此依赖项，如清单 7-28 所示。

```
from fastapi import Depends, FastAPI, Header, HTTPException
app = FastAPI()
@app.get('/books', dependencies=[Depends(verify_header)])
def get_books(db: Session = Depends(get_db)):
recs = db.query(Books).all()
return recs
清单 7-28
带有依赖项的装饰器
```

如果有多个依赖项，可以将它们
放在一个列表中。虽然这适用于给定的路径操作，但您完全可以
在应用程序的所有路由上强制执行全局依赖项。为此，请在 FastAPI 对象构造函数中使用 `Depends()` 作为
参数（清单 7-29）。

```
app = FastAPI(dependencies=[Depends(verify_header)])
@app.get('/books')
def get_books(db: Session = Depends(get_db)):
recs = db.query(Books).all()
return recs
清单 7-29
全局依赖项
```

在后续章节中，我们将了解如何应用依赖项来
在 FastAPI 应用程序中强制执行安全要求和身份验证。

中间件
中间件是一个函数，它在每个 HTTP 请求被相应的路径操作函数处理之前拦截该请求。如果需要，该函数可以使用请求来执行某些处理。然后，请求对象被传递给路径操作函数。中间件还可以在响应被渲染之前修改它。
中间件函数由 `@app.middleware ("http")` 装饰。它接收两个参数。第一个是客户端请求，第二个是 `call_next`
函数。
`call_next` 函数将请求传递给
预期的路径操作函数。其响应可能会在返回给客户端之前被中间件操纵。
```


简单示例（清单 7-30）展示了中间件的工作原理。该代码只有一个路由 "/"，用于显示 Hello World 消息。`add_header()` 函数拦截请求，在控制台打印一条文本消息，并将请求传递给路径操作函数。在渲染响应之前，它会添加一个 **X-Framework** 响应头。

```
from fastapi import FastAPI, Request, Header
from typing import Optional
app = FastAPI()
@app.middleware("http")
async def add_header(request: Request, call_next):
print ("操作函数执行前，中间件输出的消息")
response = await call_next(request)
response.headers["X-Framework"] = "FastAPI"
return response
@app.get("/")
async def index(X_Framework: Optional[str] = Header(None)):
return {"message":"Hello World"}
清单 7-30
自定义中间件
```

如果你查看应用的文档，服务器的响应会显示中间件插入的标头（图 7-9）。

![](img/537660_1_En_7_Fig9_HTML.jpg)

中间件服务器响应的截图。响应体包含消息 "hello world"。响应头包括 content-length、content-type、date、server 和 x-framework。状态码为 200。

图 7-9
中间件插入的标头

以下中间件已集成到 FastAPI 库中：

*   **HTTPSRedirectMiddleware**：
    强制所有传入请求必须为 https 或 wss。任何对 http 或 ws 的传入请求都将被重定向到安全方案。

*   **TrustedHostMiddleware**：
    确保所有传入请求都设置了正确的 Host 标头，以防止 HTTP Host 标头攻击。

*   **GZipMiddleware**：
    为任何在 Accept-Encoding 标头中包含 "gzip" 的请求处理 GZip 响应。

CORS
术语 CORS
代表**跨域资源共享**。想象一个场景：运行在 [`www.xyz.com`](http://www.xyz.com) 上的某个前端应用试图与运行在 [`www.abc.com`](http://www.abc.com) 上的后端应用通信。这里，前端和后端应用位于不同的“源”上。浏览器通常会限制此类跨域请求。FastAPI 的 **CORSMiddleware** 使得接受来自应用中白名单的特定域的 URL 请求成为可能。

要为 FastAPI 应用配置 CORS，请导入 `CORSMiddleware` 并指定允许的源（清单 7-31）。

```
from fastapi.middleware.cors import CORSMiddleware
origins = [
"http://localhost"
]
app.add_middleware(
CORSMiddleware,
allow_origins=origins,
allow_credentials=True,
allow_methods=["*"],
allow_headers=["*"],
)
清单 7-31
使用 CORSMiddleware
```

默认情况下，Uvicorn 服务器在 localhost 的 8000 端口接受传入请求。允许的源列表仅为 localhost（未指定端口意味着默认为 80）。

清单 7-32 中的 FastAPI 应用只有一个 **“/”** 路由。

```
from fastapi import FastAPI
app = FastAPI()
@app.get("/")
async def main():
return {"message": "Hello World"}
清单 7-32
FastAPI 应用
```

当然，该应用在 localhost:8000 的 Uvicorn 服务器上运行良好。但我们希望从 localhost:80 域向其 **“/”** URL 发送请求。

为此，请在 **Apache** 服务器的 Web 根目录下创建一个简单的 HTML 脚本（**hello.xhtml**，如清单 7-33 所示）。

```

点击这里

清单 7-33
允许源的前端
```

在你的 FastAPI 应用运行时，启动 Apache 服务器并访问 http://localhost:80/hello.xhtml。点击超链接。浏览器将被重定向到 http://localhost:8000/，即你的 FastAPI 应用的 URL。你将看到 Hello World 消息显示出来。

总结
本章解释了 FastAPI 的一些非常重要的特性。我们学习了如何使用 APIRouter 构建大规模应用。我们还深入探讨了依赖项和中间件的概念。
下一章将讨论 FastAPI 的一些更高级的特性。这包括 **WebSockets**、**GraphQL** 等。

8. 高级特性

现在你已经对如何使用 FastAPI 构建 REST API 有了足够的了解。在本章中，你将学习如何使用 WebSocket 和 GraphQL 技术构建现代 Web 应用。我们还将探讨 FastAPI 中的事件以及如何集成 Flask 应用。

本章按以下主题组织：

*   WebSockets

*   FastAPI 中的 WebSockets 模块

*   使用 Insomnia 测试 WebSockets

*   多客户端聊天应用

*   GraphQL

*   FastAPI 事件

*   挂载 WSGI 应用

WebSockets
HTTP
协议是互联网的骨干。我们知道 HTTP 是一种无状态协议。在发送响应后，服务器不会保留客户端的任何详细信息。因此，客户端必须为每次后续交互与服务器重新建立连接。
WebSocket 协议，尽管它基于 HTTP 工作，但通过单个 TCP 连接提供双向通信通道（全双工）。由于连接不会在每次事务后断开，WebSocket 协议非常适合实时应用。
WebSocket 协议引入了
**ws://** 和 **wss://** 作为新的 URI 方案。换句话说，WebSocket URL 的前缀是 ws://（或 wss:// 用于安全的 WebSocket），而不是 **http://**（或安全 HTTP 情况下的 **https://**）。

WebSockets 如何工作？

如前所述，WebSocket 协议在服务器和客户端之间建立持久的、双向的 TCP 连接。因此，两者之间的实时通信成为可能（图 8-1）。

![](img/537660_1_En_8_Fig1_HTML.png)

REST 客户端与 REST 服务器之间通信的表示，发送了 GET 和 POST 请求并收到单个响应。下方是 WebSocket 客户端与 WebSocket 服务器之间通信的表示，发送了 GET 请求并建立了持续连接。

图 8-1
REST 与 WebSocket 对比

为了建立 WebSocket 连接，客户端
浏览器向服务器发送一个 WebSocket 握手请求以升级连接，并附带一个 **Sec-WebSocket-Key** 标头。服务器确认握手，并在 **Sec-WebSocket-Auth** 标头中插入该密钥的哈希值。
一旦连接
建立，它就不再需要遵循 HTTP 协议。服务器应用与每个客户端单独通信。由于 WebSocket 是持久连接，服务器和客户端可以持续交换消息任意时长，直到其中一方选择关闭会话。在 WebSocket 通信中，可以实现事件驱动的 Web 编程。标准 HTTP 只允许客户端请求新数据。而使用 WebSocket 时，则建立了双向通信。
WebSocket 服务器可以用任何服务器端编程语言编写，例如 Python。要使用 Python 构建 WebSocket
服务器和客户端，你需要安装 `websockets` 库。
由于它构建在 Python 的 `asyncio` 包之上，你应该使用 Python 3.4 或更高版本。

你可以使用 PIP 安装 `websockets`
库。如果你使用标准选项安装了 **uvicorn**，那么 `websockets` 库
应该已经存在于你的工作 Python 环境中：

```
pip install uvicorn[standard]
```

WebSocket 服务器

要启动一个 WebSocket 服务器，请调用 `websockets`
模块中定义的 `serve()` 协程，并提供 **ws_handler**、主机和端口作为参数，例如：

```
server = websockets.serve(hello, 'localhost', 8765)
```

这里，`hello()` 是
WebSocket 处理程序协程。


好的，作为一名高级文档工程师和翻译员，我将严格遵循您提供的注意事项和示例，将给定的英文文本翻译成中文。


运行服务器直到 WebSocket 处理器协程完成，使用
清单 8-1 中所示的语句。

```
ws=asyncio.get_event_loop()
ws.run_until_complete(server)
ws.run_forever()
清单 8-1
asyncio 循环
```

现在，处理器协程在清单 8-2 中给出。它基本上
等待客户端请求连接，消费它接收到的数据，然后发回响应。

```
import asyncio
import websockets
async def hello(websocket, path):
name = await websocket.recv()
print(" {}".format(greeting))
清单 8-2
服务器端代码
```

WebSocket 客户端

在客户端
同样，你需要一个协程来向 WebSocket 服务器发送连接请求，并异步发送特定数据。当服务器在确认请求后做出响应时，客户端处理传入的数据。以下是客户端协程（清单 8-3）。

```
import asyncio
import websockets
async def hello():
async with websockets.connect('ws://localhost:8765') as websocket:
name = input("What's your name? ")
await websocket.send(name)
print("> {}".format(name))
greeting = await websocket.recv()
print("< {}".format(greeting))
loop=asyncio.get_event_loop()
loop.run_until_complete(hello())
清单 8-3
客户端代码
```

在客户端，你所要做的就是运行一个 `asyncio` 循环，直到协程完成。

在两个独立的命令终端中运行服务器和客户端代码。在客户端窗口中输入一个字符串。客户端应立即收到响应：

```
python ws-client.py
What's your name? test
> test
< Hello test!
```

FastAPI 中的 WebSockets 模块
FastAPI 对 **WebSocket** 协议提供了集成支持。这使得开发实时 Web 应用程序变得容易，这些应用程序可以流式传输数据供 Web、桌面或移动设备客户端使用。

就像 HTTP 路径操作由路径操作装饰器（例如 `@app.get()`、`@app.post()` 等）处理一样，
FastAPI 应用对象定义了 `@app.websocket()` 装饰器。它启动一个 WebSocket 服务器，该服务器监听以字符串参数形式给出的 URL 路径上的传入请求。此装饰器下方定义的协程（在清单 8-4 中）处理 WebSocket 协议。

```
from fastapi import FastAPI, WebSocket
app = FastAPI()
@app.websocket("/test")
清单 8-4
WebSocket 装饰器
```

`fastapi.WebSocket` 模块提供了必要的功能来向客户端发送数据和从客户端接收数据。每当客户端使用 **ws://** 或 **wss://** 协议访问 URL 时，都会调用 WebSocket 路径操作函数，该函数接受传入请求并使用 `async receive()` 方法处理传入数据（`receive()` 方法还有其他变体，例如 `receive_text()` 和 `receive_json()` 方法）。它可以使用 `async send()` 将数据发送回客户端——同样也有 `send_text()` 和 `send_json()` 方法。

让我们定义一个简单的异步函数来处理 WebSocket 连接请求，如清单 8-5 所示。

```
@app.websocket("/test")
async def test(websocket: WebSocket):
await websocket.accept()
while True:
request = await websocket.receive_text()
print(request)
while True:
i=random.randint(1,1000)
await websocket.send_text(str(i))
if i==100:
break
清单 8-5
WebSocket 的 URL 路由
```

在确认请求后，此函数运行一个循环并发送一系列随机数。
客户端会发生什么？客户端应用可能是一个 **React** 或 **Angular** 应用程序，或者是一个使用原生代码与后端通信的移动应用。
为简单起见，我们将使用一个简单的网页作为客户端。我们还在其中包含一些 JavaScript 代码来处理 WebSocket 通信。

要在 JavaScript 代码中打开一个新的 WebSocket 连接，请在 URL 中使用特殊协议 **ws**：

```
var ws = new WebSocket("ws://localhost:8000/test")
```

请记住，我们的 FastAPI 应用将在 **/test** URL 上运行 WebSocket 服务器。

一旦套接字建立，我们需要监听其上的以下事件：

*   **open**：接受请求后建立连接
*   **message**：服务器或客户端接收到的数据
*   **error**：WebSocket 错误
*   **close**：当客户端或服务器关闭连接时

HTML 页面中有一个按钮。其 **onclick** 事件调用 `handleOnClick()` 函数，向我们的 FastAPI 代码设置的 WebSocket 发送连接请求。对于服务器发送的每条消息，客户端都会接收随机数，这些数字会呈现在页面上。将 HTML 脚本（清单 8-6）保存为 test.xhtml。

```
var ws = new WebSocket("ws://localhost:8000/test")
ws.onmessage = event => {
var number = document.getElementById("number")
number.innerHTML = event.data
}
handleOnClick = () => {
ws.send("Hi WebSocket Server")
}

Streaming numbers appear here

Click Me
清单 8-6
JavaScript 中的 WebSocket 客户端
```

运行 Uvicorn 服务器，然后在浏览器中打开 test.xhtml。当您点击浏览器中的按钮时，FastAPI 代码中的 `test()` 函数触发并开始发送随机数。数字开始出现在网页上，直到生成的数字恰好为 100。
让我们看一下清单 8-7 中一个稍微更详细的示例。

FastAPI 服务器端代码上的 **“/”** 路由读取一个 **socket.xhtml** 文件并渲染一个表单。

```
@app.get("/", response_class=HTMLResponse)async def hello(request: Request):
file=open("templates/socket.xhtml")
html=file.read()
清单 8-7
渲染 HTML 表单
```

在 HTML 表单（清单 8-8）上，我们有一个用于向 WebSocket 客户端发送文本输入的文本框。

```
WebSocket Client

Close

清单 8-8
客户端表单
```

请注意，**<ul>** 元素（其 Element Id 为 messages）用于回显发送的消息。

附加到“发送”按钮的 JavaScript 函数的事件处理程序在清单 8-9 中给出。

```
function sendMessage(event) {
var input = document.getElementById("sendText")
ws.send(input.value)
input.value = ''
event.preventDefault()
}
清单 8-9
用于发送消息的 JavaScript 函数
```

服务器只是回显接收到的文本。清单 8-10 包含了 WebSocket 处理器协程的代码。

```
from fastapi import WebSocket
@app.websocket("/ws")
async def ws_handler(websocket: WebSocket):
await websocket.accept()
while True:
data = await websocket.receive_text()
await websocket.send_text(f"Message text was: {data}")
清单 8-10
WebSocket 处理器函数
```

客户端上的 JavaScript 代码（清单 8-11）正在监听传入的消息。它们被追加到 <ul> 元素中。

```
ws.onmessage = function(event) {
var messages = document.getElementById('messages')
var message = document.createElement('li')
var content = document.createTextNode(event.data)
message.appendChild(content)
messages.appendChild(message)
};
清单 8-11
JavaScript 客户端中的消息监听器
```

最后，提供了“关闭”按钮来断开 WebSocket 连接（清单 8-12）。

```
handleOnClick = () => {
ws.close();
alert("Connection Closed");
}
清单 8-12
关闭 WebSocket 连接
```

当 FastAPI 应用运行时，访问 http://localhost:8000/ 以打开一个聊天窗口。图 8-2 显示了如果点击“关闭”按钮时出现的警告框。

![](img/537660_1_En_8_Fig2_HTML.jpg)

WebSocket 客户端网页的截图。一个弹出窗口显示：“localhost:8000 显示：连接已关闭。”确定按钮位于右下角。

图 8-2
运行中的 WebSocket 客户端



使用 Insomnia 测试 WebSocket
除了使用前端应用程序（如前例所示）之外，还有许多工具可用于测试 WebSocket 服务器通信。开发者经常使用 Postman 和 Insomnia 等应用来测试 WebSocket API 端点。
Insomnia 是一款跨平台桌面应用程序，用于测试 REST、WebSocket 和 GraphQL API。它拥有易于使用的界面，并且对所有人免费。可从 [`https://insomnia.rest/download`](https://insomnia.rest/download) 下载。

要测试前例中定义的 **/ws** 端点，请从 Insomnia GUI 创建一个新的 WebSocket 请求，输入 URL http://localhost:8000/ws，然后点击“连接”按钮。之后，您可以发送消息并获取响应。WebSocket 通信会话的示例如图 8-3 所示。

![](img/537660_1_En_8_Fig3_HTML.jpg)

新 WebSocket 请求的截图。标题栏下方的菜单栏有 6 个选项。工作区在 JSON 下方有 2 行文本，以及事件、标头、Cookie 和时间线列表。

图 8-3
Insomnia WebSocket 请求

多客户端聊天应用
WebSocket 是一种双向通信协议，这一特性使其成为构建实时应用的理想选择。在本节的示例中，我们将扩展前一个示例，实现一个允许多个客户端同时交互的聊天应用。一个客户端提交的消息将广播给所有打开的连接。在本示例中，我们还将处理套接字断开连接的事件。

维护当前活动连接列表以及发送和广播消息的功能由清单 8-13 中的 `Connection_handler` 类处理。

```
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
await connection.send_text(message)
清单 8-13
Connection_handler 类
```

此外，应用程序代码（清单 8-14）使用 `connection_list` 来维护所有 WebSocket 客户端对象的列表。每当接受来自客户端对象的连接请求时，它就会被追加到列表中。同样，当客户端断开连接时，它会从列表中移除。`broadcast()` 方法将消息发送给列表中当前所有可用的客户端。
代码中的 `@app.websocket()` 装饰器将请求 URL 中的路径参数解析为 `client_id`，并将其传递给其下方的操作函数。
在该函数内部，接受传入的连接请求，并将消息发送给所有活动连接。`Connection_handler` 也会更新其活动连接列表。

当服务器检测到某个客户端已断开连接时，所有其他客户端都会收到相应的通知。清单 8-14 展示了 WebSocket 操作函数的代码。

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
清单 8-14
WebSocket 处理协程
```

FastAPI 代码中用于 **"/"** URL 路由的 `hello()` 函数保持与之前示例相同。

我们需要修改 socket.xhtml（清单 8-15）中的 JavaScript 代码。我们需要生成一个随机的客户端 ID，将其显示在聊天页面上，并将其作为参数包含在请求 URL 中。

```
var client_id = Math.floor(Math.random() * 100);
document.querySelector("#wsID").textContent = client_id;
var ws = new WebSocket(`ws://localhost:8000/ws/${client_id}`);
清单 8-15
获取客户端 ID
```

其余 JavaScript 功能保持不变。在 HTML 的 body 部分，提供一个 ID 为 **wsID** 的 span 元素，如清单 8-16 所示。

```
WebSocket 客户端
您的 ID：

关闭

清单 8-16
修改后的客户端表单
```

运行 Uvicorn 来提供 FastAPI 应用服务。打开多个浏览器窗口，并在每个窗口中输入 http://localhost:8000/ 网址。每个窗口都会显示一个唯一的、随机的客户端 ID（图 8-4）。尝试从每个窗口发送消息，并观察消息广播到所有窗口。从其中一个浏览器中，点击**关闭**按钮（或直接关闭窗口）。其余打开的窗口将收到有客户端离开的通知。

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
清单 8-17
GraphQL 中的类型定义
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
清单 8-18
GraphQL 查询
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
清单 8-19
带载荷的查询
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
清单 8-20
GraphQL 变更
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
清单 8-21
GraphQL 订阅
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

FastAPI 的最新版本推荐使用 **Strawberry** 库来处理 GraphQL。Strawberry 利用了 Python 的 `dataclasses`、类型提示和 ASGI 标准，所有这些也是 FastAPI 的基础。

首先，使用 PIP 命令安装 Strawberry 包：

```
pip install strawberry-graphql[fastapi]
```

我们现在声明一个 Book 类（清单 8-22），其中包含 title、author 和 price 字段，并在其顶部使用 @strawberry.type 装饰器。

```
import strawberry

@strawberry.type
class Book:
    title: str
    author: str
    price: int
清单 8-22
Strawberry-GraphQL 中的 Book 类型
```

接下来，我们需要在我们的模式中添加一个 Query 类型（清单 8-23）。

```
@strawberry.type
class Query:
    @strawberry.field
    def book(self) -> Book:
        return Book(title="The Godfather", author="Mario Puzo", price=750)
清单 8-23
Strawberry-GraphQL 中的 Query Book 类型
```

Query 类中的 `book()` 方法返回一个 Book 类的实例。

如前所述，GraphQL 模式由 Query、Mutation 和 Subscription 组成。目前，我们有了 Query 类。将其作为参数用于 Schema 构造函数，并从模式中获取 GraphQL 应用程序对象（清单 8-24）。

```
from strawberry.asgi import GraphQL

schema = strawberry.Schema(query=Query)
graphql_app = GraphQL(schema)
清单 8-24
GraphQL 对象
```

最后，声明 FastAPI 对象，并添加 URL 路由 `"/book"`（如清单 8-25 所示），该路由将调用可调用的 GraphQL 对象。

```
from fastapi import FastAPI

app = FastAPI()
app.add_route("/book", graphql_app)
清单 8-25
GraphQL 的 FastAPI 路由
```

在 Uvicorn 服务器上启动 FastAPI 应用程序，并在你喜欢的浏览器中访问 http://localhost:8000/book 网址。一个名为 **GraphiQL** 的浏览器内工具会启动（图 8-6）。GraphiQL 是一个基于浏览器的用户界面，你可以使用它交互式地针对 GraphQL API 执行查询。

![](img/537660_1_En_8_Fig6_HTML.jpg)

网页截图，标题为 strawberry Graphi Q L code。屏幕显示 21 行文本和代码。第 1 行显示 welcome to graph i Q L。变量和标头选项位于底部。

图 8-6
GraphiQL IDE

向下滚动到注释部分下方，并使用 GraphiQL IDE 的 Explorer 栏输入清单 8-26 中的查询。

```
query MyQuery {
  book {
    title
    author
    price
  }
}
清单 8-26
GraphiQL IDE 中的查询

运行查询，结果将显示在 IDE 的输出窗格中，如图 8-7 所示。

![](img/537660_1_En_8_Fig7_HTML.jpg)

网页截图，标题为 strawberry Graphi Q L。屏幕包含 3 个面板。1. explorer 包含查询和我的查询，涉及书的作者、价格和标题。2. Graphi Q L 的 MyQuery 选项卡包含 7 行代码，底部有变量和标头选项。3. 一个 9 行程序代码。

图 8-7
GraphiQL 中的查询结果

我们之前使用过 Insomnia 工具来测试 WebSocket 通信。Insomnia 也支持测试 GraphQL 端点（图 8-8）。

![](img/537660_1_En_8_Fig8_HTML.jpg)



一张失眠症 GraphQL 测试的截图，包含三个面板：
1.  新建请求选项以浅色高亮显示。
2.  在 GraphQL 操作下方有一段 7 行程序代码。
3.  一段 9 行预览代码。

图 8-8
用于 GraphQL 测试的
Insomnia

要执行创建、更新和删除操作，我们需要在 GraphQL 模式中添加变更（mutations）。

在 FastAPI 应用中添加 Mutation 类代码，如代码清单 8-27 所示。

```
@strawberry.type
class Mutation:
@strawberry.mutation
def add_book(self, title: str, author: str, price:int) -> Book:
return Book(title=title, author=author, price=price)
代码清单 8-27
Mutation 类
```

当浏览器访问 GraphQL 端点 **/book** 时，使用代码清单 8-28 中的代码片段在 **GraphiQL** IDE 中运行该变更。

```
mutation {
addBook(
title: "Harry Potter Collection",
author: "J.K.Rowling",
price:2500) {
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

一张标题为 strawberry Graphi Q L 的网页截图。屏幕包含三个面板：
1.  资源管理器包含 mutation 和我的查询（my query），用于添加带有作者、价格和标题的书籍。
2.  Graphi Q L 的 MyQuery 选项卡包含 10 行代码，底部有变量和标头选项。
3.  一段 9 行程序代码。

图 8-9
变更的 GraphiQL

你始终可以提供用于更新和删除功能的变更。在 GraphQL API 的典型用例中，当然会有一个后端数据库来持久化地执行这些操作。你可以实现本书前面章节讨论过的数据库操作。

FastAPI 事件
如果你仔细观察命令终端（启动 Uvicorn 服务器的那个终端）中的活动，你会发现应用程序启动和关闭的事件都会在那里回显。你可以为这两个事件分别附加一个处理函数。FastAPI 为此提供了两个装饰器——`@app.on_event("startup")` 和 `@app.on_event("shutdown")`。
被装饰的函数会在这些事件发生时触发。显然，每次运行期间这两个事件各发生一次。此特性可有效用于在应用程序启动时和服务器停止前执行强制性活动。一个典型的用例是打开和关闭数据库连接。
在代码清单 8-29 的示例中，FastAPI 应用程序使用一个文本文件来记录服务器的启动和关闭时间。当应用程序启动时，启动时间被记录到文件中。同样，当用户通过按 **Ctrl+C** 停止服务器时，关闭时间会被追加到文件中。

代码清单 8-29 展示了应用程序代码。

```
from fastapi import FastAPI
import datetime
app = FastAPI()
@app.on_event("startup")
def startup_event():
print('Server started\n')
log= open("log.txt", mode="a")
log.write("Application startup at {}\n".format(datetime.datetime.now()))
log.close()
@app.on_event("shutdown")
async def shutdown_event():
print('server Shutdown :', datetime.datetime.now())
log= open("log.txt", mode="a")
log.write("Application shutdown at {}\n".format(datetime.datetime.now()))
log.close()
代码清单 8-29
FastAPI 事件
```

代码中当然还会定义其他路径操作。然而，每次 Uvicorn 服务器启动时，`startup_event()` 函数都会将时间写入文件。同样，每当服务器停止时，时间戳也会被记录到文件中：

```
Application startup at 2022-12-19 00:08:32.585333
Application shutdown at 2022-12-19 00:11:01.776408
```

请注意，你应该在生产环境中启动 Uvicorn 服务器，而不是在调试模式（不带 `--reload` 标志）下启动；否则，关闭事件将不会被触发。

挂载 WSGI 应用程序
Python 的 Web 应用框架 Flask、Django 等被广泛使用。你可以将现有的 Flask/Django 应用程序作为子应用程序与 FastAPI 一起使用。Flask 和 Django 框架实现了 WSGI。要挂载一个 Flask 应用程序，需要使用 **WSGIMiddleware** 对其进行包装。

让我们看一个基本示例来理解 WSGIMiddleware 是如何工作的（代码清单 8-30）。安装 flask 并编写一个简单的路由来渲染“Hello World”消息。

```
from flask import Flask
flask_app = Flask(__name__)
@flask_app.route("/")
def index_flask():
return "Hello World from Flask!"
代码清单 8-30
Flask 子应用程序
```

FastAPI 的一个类似路径操作函数很简单，请参考代码清单 8-31。

```
from fastapi import FastAPI
app = FastAPI()
@app.get("/")
def index():
return {"message": "Hello World from FastAPI!"}
代码清单 8-31
主 FastAPI 应用程序
```

我们现在使用 WSGIMiddleware 类来包装 Flask 应用程序对象，并将其作为子应用程序挂载到 /flask 端点（代码清单 8-32）。

```
from fastapi.middleware.wsgi import WSGIMiddleware
app.mount("/flask", WSGIMiddleware(flask_app))
代码清单 8-32
挂载 Flask 应用
```

主 FastAPI 应用程序的响应在 http://localhost:8000/ URL 上提供：

```
{"message":"Hello World from FastAPI!"}
```

访问 http://localhost:8000/flask 以获取由 Flask 应用程序渲染的消息：

```
Hello World from Flask!
```

总结
至此，我们结束了对 FastAPI 框架一些高级特性的讨论。我们了解到 FastAPI 不仅仅局限于 REST，它还支持最新的 API 技术——即 WebSockets 和 GraphQL。我们现在也了解了 FastAPI 事件以及如何将 Flask 应用与 FastAPI 一起使用。
在下一章中，我们将通过学习安全措施以及如何运行测试，来探索使我们的 FastAPI 代码更健壮、更可靠的技术。

9. 安全与测试

由于 API 暴露了服务器资源的端点供其他第三方应用程序使用，确保只有授权用户才能访问成为开发人员的首要任务。同样，在将代码发布给用户之前，对其进行适当的测试也很重要。

在本章中，我们将讨论以下重要主题：

*   异常处理

*   安全性

*   测试

*   AsyncClient

异常处理
在任何软件中，一个恰当的异常处理机制至关重要，这一点再怎么强调也不为过。异常是一种运行时错误情况，通常会导致进程异常终止。与其让用户对终止原因一无所知，不如提供适当的反馈来告知用户异常的原因。
对于 API 而言，异常可能由多种原因引起。例如，客户端（对于 API，客户端可以是 Web 浏览器、桌面应用、移动应用等）试图访问的资源不存在。通常，即使资源存在，客户端也可能没有访问它所需的凭证。
HTTP 协议有一个完善的系统，可以在服务器的响应中包含适当的状态码。由于这些情况（例如资源不存在）是由客户端引起的，因此响应中包含相应的 **4XX** 状态码。
每当 FastAPI 操作函数遇到运行时错误时，它会引发 `HTTPException`。它继承自 Python 的 `Exception` 类，并带有一个 API 特定的参数 `status_code`，该参数指代客户端错误响应的类型。

代码清单 9-1 展示了一个在 FastAPI 代码中引发 `HTTPException` 的简单示例。



```
from fastapi import FastAPI, HTTPException
app = FastAPI()
names = [{"A01": "Alice"}, {"B01": "Bob"}, {"C01": "Christie"}]
@app.get("/names/{id}")
async def get_name(id: str):
for name in names:
if id in name.keys():
return {"name": name[id]}
else:
raise HTTPException(status_code=404, detail="Name not found")
Listing 9-1
HTTPException
```

如果 `get_name()` 函数发现从 URL 中获取的 id 参数确实存在于 names 数据库中（例如 http://localhost:8000/names/B01），它会向客户端返回一个有效的响应。然而，如果未找到该 id，则会引发 `HTTPException`。detail 参数的字符串值会用于 JSON 响应中，如图 9-1 所示。

![](img/537660_1_En_9_Fig1_HTML.jpg)

一个窗口的截图，顶部显示请求 URL，随后是本地主机的服务器响应代码和详细信息。它显示了响应正文和响应标头的错误信息。

图 9-1
HTTP 错误响应

用户自定义异常
FastAPI 中定义的 Exception 类（除了前面讨论的 `HTTPException`，还有 `WebSocketException` 类可用）继承自 Python 的 `Exception` 类。因此，完全可以定义一个自定义异常类，作为 Exception 的子类。

首先，定义一个简单的 `MyException` 类（清单 9-2）。

```
class MyException(Exception):
def __init__(self, msg:str):
self.msg=msg
Listing 9-2
用户自定义异常
```

现在，我们需要定义一个异常处理器来处理 FastAPI 对象与客户端交互时发生的此类异常。这个异常处理函数由 `@app.exception_handler()` 装饰。它返回一个 JSON 响应，状态码为 406（Not Acceptable），并附带适当的错误消息（清单 9-3）。

```
@app.exception_handler(MyException)
async def myexceptionhanlder(request:Request, e:MyException):
return JSONResponse(status_code=406, content={"message": "{} was encountered".format(e)})
Listing 9-3
异常处理器
```

现在，我们将这个自定义异常应用到前面示例中的路径操作函数 `get_name()` 中。如果该函数未找到给定 id 路径参数对应的名称，我们首先检查它是否等于 **'end'**，如果是，则引发新定义的 `MyException`。如果不是，则像之前一样引发 `HTTPException`。清单 9-4 提供了 `get_name()` 函数的修改定义。

```
@app.get("/names/{id}")
async def get_name(id: str):
for name in names:
if id in name.keys():
return {"name": name[id]}
else:
if id=='end':
raise MyException(id)
else:
raise HTTPException(status_code=404, detail="Name not found")
Listing 9-4
引发用户自定义异常
```

这里有三种可能的情况。第一种，路径操作正常完成，响应 id 参数存在的情况（图 9-2）。

![](img/537660_1_En_9_Fig2_HTML.jpg)

一个窗口的截图，显示来自本地主机的服务器命令，其中响应正文代码包含 name 变量 Alice。

图 9-2
正常路径操作

第二种，未找到 id，且它等于 **end**（图 9-3）。

![](img/537660_1_En_9_Fig3_HTML.jpg)

一个窗口的截图，显示来自本地主机的服务器命令。它在响应正文详细信息中显示了一个代码和“Not Acceptable”错误，并附带消息变量，内容为“end was encountered”。

图 9-3
带状态码的错误

第三种，未找到 id，但它也不是 end，如图 9-4 所示。

![](img/537660_1_En_9_Fig4_HTML.jpg)

一个窗口的截图，显示来自本地主机的服务器命令，它在响应正文详细信息中显示了一个代码和“Not Found”错误，并附带 detail 变量“name not found”。

图 9-4
404 错误码

安全性
我们知道，API 充当两个不同应用程序之间传输数据的接口（API 实际上是 **Application Programming Interface** 的缩写）。当一个应用程序允许外部世界访问其服务器资源时，最终用户需要经过身份验证并拥有适当的授权。保护 API 安全是开发过程中的重要部分，其重要性不亚于应用程序逻辑本身的开发。

在此背景下，我们经常会遇到两个术语——身份验证（authentication）和授权（authorization）。它们看似相似，但执行不同的功能，共同为 API 提供完整的安全体系。身份验证指的是验证用户的身份，而授权则是确定用户权限的过程。

基本访问认证
HTTP 协议本身提供了一种非常基本的认证机制。它最初包含在 HTTP 1.0 规范中，后来在 2015 年被 **RFC 617** 取代。这种认证方案的实现要求浏览器在发送请求时同时发送用户名和密码。凭证使用 **Base64** 编码进行格式化。请求中会包含一个标头，格式为 **Authorization: Basic <credentials>**。

`HTTPBasic` 类是 FastAPI 支持 BA（基本访问）认证的核心。它的对象在路径操作函数中作为依赖项使用。`HTTPBasicCredentials` 类的对象包含客户端提供的用户名和密码。

请查看清单 9-5，它展示了一个带有 BA 安全依赖项的简单路径操作函数。

```
from fastapi import Depends, FastAPI
from fastapi.security import HTTPBasic, HTTPBasicCredentials
app = FastAPI()
scheme = HTTPBasic()
@app.get("/")
def index(logininfo: HTTPBasicCredentials = Depends(scheme)):
return {"message": "Hello {}".logininfo.username}
Listing 9-5
基本安全依赖项
```

当客户端浏览器首次访问 **“/”** URL 端点时，会弹出一个对话框，如图 9-5 所示，提示用户提供用户名和密码。

![](img/537660_1_En_9_Fig5_HTML.jpg)

一个浏览器弹出一个登录框，要求输入用户名和密码以访问本地主机服务器。

图 9-5
使用用户名和密码的基本认证

虽然这里没有实现密码认证逻辑，但你始终可以在返回响应之前，将其与后端数据库进行核对。如果认证失败，该函数可以返回一个状态码为 **401** 的 `HTTPException`。

OAuth
FastAPI 对 **OAuth2** 安全标准规范提供了开箱即用的支持。OAuth 代表 **Open Authorization**。OAuth 2.0 版本为 Web 应用程序、桌面和移动应用程序等提供了简单的授权流程。

OAuth 的一个重要特性是，它允许在不暴露密码的情况下与另一个服务共享信息。OAuth 使用“访问令牌”。访问令牌是一个由字母数字字符组成的随机字符串。Bearer 令牌（图 9-6）是最常用的一种。一旦 OAuth 客户端拥有了 Bearer 令牌，它就能够向服务器请求关联的资源。

![](img/537660_1_En_9_Fig6_HTML.jpg)

一个框图说明了客户端与服务器之间的通信。它包括认证请求、Bearer 令牌、资源请求以及资源访问。

图 9-6
Bearer 令牌



在 OAuth 规范中，术语“**授权类型**”指的是应用程序获取访问令牌的机制。授权类型有时也被称为流程。存在多种授权类型：授权码、客户端凭证、隐式授权和密码授权。在本次讨论中，我们将探讨密码流程，这是实现令牌认证最简单的方式。

让我们首先定义一个映射到名为 Users 的 **SQLAlchemy** 模型的用户 **Pydantic** 模型。
在之前的章节中，我们已经学习了 SQLAlchemy 模型结构如何转换为数据库表。

Pydantic 模型及对应的 SQLAlchemy 模型的定义如代码清单 9-6 所示。

```
class User(BaseModel):
id: int
username: str
password: SecretStr
token: str
class Config:
orm_mode = True
class Users(Base):
__tablename__ = 'user'
id = Column(Integer, primary_key=True, nullable=False)
username = Column(String(50), unique=True)
password = Column(String(200))
token = Column(String(200))
代码清单 9-6
User 类 – Pydantic 和 SQLAlchemy 模型
```

这里需要注意的是，当使用密码流程时，OAuth 标准要求客户端必须将用户数据作为 **username** 和 **password** 字段的值发送以进行验证，不得有任何其他变体（这意味着你不能将模型属性设置为诸如 userId 或 user-name 之类的名称，也不接受使用 pwd 代替 password）。

**OAuth2PasswordBearer**
让我们创建一个简单的 GET 路径操作，仅渲染一条“Hello World”消息（代码清单 9-7）。为了强制进行身份验证，将 `OAuth2PasswordBearer()` 函数作为依赖项应用于路径操作函数。

`OAuth2PasswordBearer` 类定义在 `fastapi.security` 模块中。其构造函数有一个必需的参数 `tokenUrl`，该参数设置为一个返回 bearer 令牌的 URL 路由。

```
from fastapi.security import OAuth2PasswordBearer
scheme = OAuth2PasswordBearer(tokenUrl='token')
@app.get('/hello')
async def index(token: str = Depends(scheme)):
return {'message' : 'Hello World'}
代码清单 9-7
启用 OAuth
```

仅凭这些代码，尝试运行应用程序。Swagger UI 页面已经显示了其效果，**Authorize** 按钮显著出现，如图 9-7 所示。

![](img/537660_1_En_9_Fig7_HTML.jpg)

一个用于 FastAPI 0.1.0 的 Swagger 用户界面网页。页面底部启用了带有解锁图标的 Authorize 按钮。

图 9-7
OAuth 已启用

你还会看到 `index()` 函数前面有一个锁图标。如果你尝试执行它，服务器会返回一个 **401** 状态码，并附带一条 **Not Authenticated** 消息，如图 9-8 所示。

![](img/537660_1_En_9_Fig8_HTML.jpg)

访问令牌代码平台截图显示参数为无参数，以及针对 curl 的响应，响应体中包含一个未授权错误，其中 detail 变量为 not authenticated。

图 9-8
服务器响应 401 状态码

`index()` 函数（代码清单 9-8）有一个依赖项，即 `OAuth2PasswordBearer` 类的可调用对象。反过来，它会调用 `token()` 函数——一个与 `tokenUrl` 关联的 POST 操作函数。

```
@app.post('/token')
async def token(form_data: OAuth2PasswordRequestForm = Depends()):
token=hash(form_data.password)
return {'Access Token' : token }
代码清单 9-8
调用密码请求表单的函数
```

上述函数也将 `OAuth2PasswordRequestForm` 作为其依赖项。它会渲染一个包含 username 和 password 属性的表单。`token()` 函数接收这两个请求体参数，生成一个令牌并将其作为响应返回。
你可以编写自己的逻辑来生成令牌。这里，我们将用户输入的密码传递给 `hash()` 函数。返回的是哈希后的密码。

在 Swagger UI 页面上，点击锁图标。如图 9-9 所示，会弹出一个请求密码的表单。

![](img/537660_1_En_9_Fig9_HTML.jpg)

授权页面截图包含以下文本框：用户名（值为 admin）、密码（以点显示）、客户端凭证位置、客户端 ID 和客户端密钥。底部有 Authorize 和 Close 按钮。

图 9-9
OAuth2PasswordRequestForm

此时，我们并未应用任何逻辑来验证用户名和密码。稍后我们会将它们与数据库进行核对。目前，当你点击 **Authorize** 按钮时，该函数仅返回哈希后的密码。

这也意味着用户现在已被授权访问受保护的端点（图 9-10）。

![](img/537660_1_En_9_Fig10_HTML.jpg)

Swagger 用户界面 API 的访问授权页面截图。它已填写所有信息，如用户名、密码、客户端凭证位置和客户端密钥。密码和客户端密钥数据以星号显示。底部有 Logout 和 Close 按钮。

图 9-10
访问已授权

继续测试 **/hello** 路由。由于客户端现在拥有授权令牌，你将看到“Hello World”消息作为响应。

让我们扩展这个示例，以提供针对数据库中用户数据的用户名和密码认证（代码清单 9-9）。我们已经定义了模型。使用 SQLAlchemy 的 `declarative_base` 类，在 SQLite 数据库中创建 User 表。

```
##SQLAlchemy Engine
from sqlalchemy import create_engine
from sqlalchemy.dialects.sqlite import *
SQLALCHEMY_DATABASE_URL = "sqlite:///./mydata.sqlite3"
engine = create_engine(
SQLALCHEMY_DATABASE_URL, connect_args={"check_same_thread": False})
#Session object
from sqlalchemy.orm import sessionmaker, Session
session = sessionmaker(autocommit=False, autoflush=False, bind=engine)
##Users model
from sqlalchemy import Column, Integer, String
class Users(Base):
__tablename__ = 'user'
id = Column(Integer, primary_key=True, nullable=False)
username = Column(String(50), unique=True)
password = Column(String(200))
token = Column(String(200))
Base.metadata.create_all(bind=engine)
代码清单 9-9
SQLAlchemy 设置
```

请注意，Users 模型有一个 token 属性，用于存储密码的哈希值。让我们提供一个 POST 操作函数 `add_user()` 来计算 token 字段并在数据库中添加一个新用户（代码清单 9-10）。

```
@app.post('/users', response_model=User)
def add_user(u1: User, db: Session = Depends(get_db)):
u1.token = hash(u1.password)
u1.password=u1.password.get_secret_value()
usrORM=Users(**u1.dict())
db.add(usrORM)
db.commit()
db.refresh(usrORM)
return u1
代码清单 9-10
POST 操作函数
```

上述函数有一个数据库会话依赖项，我们在第 7 章中讨论过。在 Swagger UI 页面中，将 admin 添加为新用户。

我们现在需要在 **/users** 路由上包含一个 GET 操作来生成用户列表（代码清单 9-11）。此外，我们将通过在其中注入授权令牌来保护 `get_users()` 操作函数。



```
@app.get('/users', response_model=List[User])
def get_users(db: Session = Depends(get_db), token: str = Depends(scheme)):
recs = db.query(Users).all()
return recs
代码清单 9-11
安全的 GET 操作函数
```

如果依赖项已解决，将显示数据库中的用户列表。但是，我们需要修改 `token()` 函数（见代码清单 9-12），以检查用户在密码请求表单中输入的用户名和密码。

```
@app.post('/token')
async def token(form_data: OAuth2PasswordRequestForm = Depends(), db: Session = Depends(get_db)):
u1= db.query(Users).filter(Users.username == form_data.username).first()
if u1.password == form_data.password:
return {'access_token' : u1.token }
代码清单 9-12
认证函数
```

确保已完成上述所有修改，并且服务器正在运行。在 Swagger UI 页面中，授权 `get_users()` 函数。服务器的响应将如图 9-11 所示。

![](img/537660_1_En_9_Fig11_HTML.jpg)

访问令牌代码平台的截图显示了 curl 的代码以及响应体，其中 id 值为 1，用户变量为 admin，密码以星号显示，令牌值为 -7192643932723783665。

图 9-11
响应体中的访问令牌

请注意，获取的访问令牌将作为 HTTP 请求中的 Authorization 标头包含在内。

测试
FastAPI 的测试功能基于 **HTTPX** 客户端库。`TestClient` 对象可以向 ASGI 应用发出请求。然后，您可以编写有用的单元测试，并使用 **PyTest** 验证其结果。

作为编写和运行单元测试的先决条件，您需要使用以下命令安装两个库——HTTPX 和 PyTest：

```
pip3 install httpx
pip3 install pytest
```

首先，我们在 main.py 脚本中定义两个路径操作——一个 GET 操作和一个 POST 操作（代码清单 9-13）。`list()` 函数从 Books 列表中检索一个项目。`addnew()` 函数使用 `@app.post()` 装饰器，并向列表中添加一本书。main.py 脚本相当简单。

```
from fastapi import FastAPI
from pydantic import BaseModel
class Book(BaseModel):
title: str
price: int
books=[{"title":"Python", "price":500}, {"title":"FastAPI", "price":750}]
app=FastAPI()
@app.get("/list/{id}")
async def list(id:int):
return books[id-1]
@app.post("/list", status_code=201)
async def add_new(b1:Book):
books.append(b1.dict())
return b1
代码清单 9-13
用于测试的 GET 和 POST 操作函数
```

关于上述代码，特别是 POST 装饰器，需要注意的一点是，它传递了一个 **201** 状态码，以表示成功的 POST 操作创建了一个新资源。
需要记住的是，测试保存在名称以 **test_** 开头的 Python 脚本中。测试函数也应命名为 **test_***。

我们将在 test_main.py 文件中编写测试。该文件与声明了 FastAPI 应用对象的 Python 脚本放在同一个文件夹中。该文件夹必须包含一个空的 **__init__.py** 文件，以便该文件夹被识别为一个包：

```
C:\fastapi\testing
│   main.py
│   test_main.py
│   __init__.py
```

要编写测试，我们应该创建一个 `TestClient` 对象，并将 FastAPI 应用对象作为参数传递给它（代码清单 9-14）。

```
from fastapi.testclient import TestClient
from fastapi import status
from .main import app
client = TestClient(app)
代码清单 9-14
TestClient
```

在代码清单 9-15 中，`test_list()` 函数旨在测试 `list()` 函数。首先，使用 client.get() 方法获取 **/list/1** URL 的响应。使用 assert 关键字检查状态码是否为 200，这通常是成功响应应有的状态。我们将检查 JSON 化的响应是否等于列表中的第一个项目（因为我们将 **1** 作为路径参数传递，所以是第一个）。添加 `test_list()` 函数，如代码清单 9-15 所示。

```
def test_list():
response = client.get("/list/1")
assert response.status_code == status.HTTP_200_OK
assert response.json() == {"title":"Python", "price":500}
代码清单 9-15
测试 GET 操作
```

让我们添加另一个测试函数，以检查 `add_new()` 函数是否正确执行了 POST 操作。`test_add_new()` 函数的代码如代码清单 9-16 所示。对于 POST 调用，我们需要提供 JSON 数据作为参数之一。和之前一样，检查响应的状态码，预期为 **201**（表示已创建新资源）。

```
def test_add_new():
response = client.post("/list", json={"title":"Learn FastAPI", "price":1000})
assert response.status_code == status.HTTP_201_CREATED
代码清单 9-16
测试 POST 操作
```

从命令行运行测试。PyTest 会自动发现测试并告知它们是通过还是失败：

```
(fastenv) C:\fastenv\testing>pytest
================== test session starts ========================
platform win32 -- Python 3.10.7, pytest-7.2.0, pluggy-1.0.0
rootdir: C:\fastenv\testing
plugins: anyio-3.6.2
collected 2 items
test_main.py..                                                 [100%]
===================== 2 passed in 0.46s =======================
```

测试 WebSocket

`TestClient` 对象也能够向 FastAPI 端点设置的 WebSocket 发送连接请求。在服务器端，请求被接受，并向客户端（在本例中为测试函数）发送一条 JSON 消息。FastAPI 代码非常简单（代码清单 9-17）——只需参考我们之前在第八章中关于 WebSockets 模块的讨论。

```
from fastapi import FastAPI
from fastapi.websockets import WebSocket
app = FastAPI()
@app.websocket("/wstest")
async def wstest(websocket: WebSocket):
await websocket.accept()
await websocket.send_json({"msg": "From WebSocket Server"})
await websocket.close()
代码清单 9-17
使用 FastAPI 的 WebSocket
```

与上一主题一样，创建一个空的 **__init__.py** 文件，并将代码清单 9-18 中显示的代码保存在 **test_main.py** 中，该文件应与 **main.py** 脚本放在一起。

```
from fastapi.testclient import TestClient
from .main import app
def test_wstest():
client = TestClient(app)
with client.websocket_connect("/wstest") as websocket:
data = websocket.receive_json()
assert data == {"msg": "WebSocket Server"}
代码清单 9-18
WebSocket 测试函数
```

如您所见，`TestClient` 对象调用 `websocket_connect()` 方法来发送连接请求。assert 语句将从服务器接收到的 JSON 数据与预期数据进行比较。这次，我们预期测试会失败。以下是 **PyTest** 命令的控制台输出：



```
=========================== 失败项 ==========================
__________________________ test_wstest ________________________
def test_wstest():
client = TestClient(app)
with client.websocket_connect("/wstest") as websocket:
data = websocket.receive_json()
>           assert data == {"msg": "WebSocket Server"}
E           AssertionError: assert {'msg': 'From...ocket Server'} == {'msg': 'WebSocket Server'}
E             Differing items:
E             {'msg': 'From WebSocket Server'} != {'msg': 'WebSocket Server'}
E             Use -v to get more diff
test_main.py:7: AssertionError
==================== 测试摘要信息 ==================
FAILED test_main.py::test_wstest - AssertionError: assert {'msg': 'From...ocket Server'} == {'msg': 'WebSocket Server'}
========================== 1 failed in 0.48s ==================
```

测试数据库
API 端点底层的操作函数主要对后端数据库执行 CRUD 操作。因此，你的测试应断言这些操作已成功执行。

通常，你会希望为测试设置一个不同的数据库，而不是使用生产数据库。为此，你需要覆盖用于注入会话对象的依赖项，该会话对象用于执行 CRUD 操作。

覆盖依赖项

为了理解什么是依赖项覆盖及其工作原理，让我们回顾一下第 7 章“查询参数作为依赖项”一节中的示例。在这里，查询参数由 `properties`() 函数注入。相关代码部分在此处重现：

```
async def properties(x: int, y: int):
return {"from": x, "to": y}
@app.get("/persons/")
async def get_persons(params: dict = Depends(properties)):
return persons[params['from']:params['to']]
```

为了编写和运行单元测试，我们更希望定义一个新的依赖项并覆盖应用程序的依赖项。FastAPI 应用程序对象的 `dependency_overrides` 属性允许你执行此操作。将该函数放入 **test_main.py** 文件中（列表 9-19）。

```
from fastapi import Depends
from fastapi.testclient import TestClient
from main import app, properties
async def new_properties(x: int=0, y: int=1):
return {"from": x, "to": y}
app.dependency_overrides[properties] = new_properties
列表 9-19
覆盖依赖项
```

使用这个新的依赖项，你期望 persons 列表只包含第一个条目。现在，我们可以使用列表 9-20 中的测试函数来断言是否确实如此。

```
client = TestClient(app)
def test_overridden_depends():
response = client.get("/persons/")
assert response.status_code == 200
assert response.json() == [
{
"name": "Tom",
"age": 20
}
]
列表 9-20
测试依赖项
```

覆盖 get_db()
在讨论 FastAPI 如何与不同数据库交互时（第 6 章），我们经常使用 `get_db()` 函数作为依赖项，并将数据库会话引用注入到执行 CRUD 操作的操作函数中。

为方便起见，此处重现了 SQLAlchemy 主题中代码的一些重要部分。列表 9-21 包含了 Book 表的 Pydantic 和 SQLAlchemy 模型、一个数据库依赖注入函数以及一个用于添加新书的 POST 操作函数。

```
class Books(Base):
__tablename__ = 'book'
id = Column(Integer, primary_key=True, nullable=False)
title = Column(String(50), unique=True)
price = Column(Integer)
Base.metadata.create_all(bind=engine)
from pydantic import BaseModel
class Book(BaseModel):
id: int
title: str
price:int
class Config:
orm_mode = True
app=FastAPI()
def get_db():
db = session()
try:
yield db
finally:
db.close()
@app.post('/books', response_model=Book)
def add_book(b1: Book, db: Session = Depends(get_db)):
bkORM=Books(**b1.dict())
db.add(bkORM)
db.commit()
db.refresh(bkORM)
return b1
列表 9-21
对 Book 表的 POST 操作
```

导入库、设置 SQLite 数据库 **mydata.sqlite3**、声明 Session 对象和其他操作函数可以在本书的源代码仓库中找到。

让我们专注于将 Session 对象注入到 `add_book()` 函数中的 `get_db()` 函数。如前所述，我们不会使用这个数据库（mydata.sqlite3）来运行测试。相反，我们需要配置另一个数据库 **test.sqlite3** 并注入其会话对象。在 **test_main.py** 文件（列表 9-22）中，定义了生成备用数据库会话对象的函数。

```
SQLALCHEMY_DATABASE_URL = "sqlite:///./test.sqlite3"
engine = create_engine(
SQLALCHEMY_DATABASE_URL, connect_args={"check_same_thread": False}
)
TestingSession = sessionmaker(autocommit=False, autoflush=False, bind=engine)
Base.metadata.create_all(bind=engine)
def test_get_db():
try:
db = TestingSession()
yield db
finally:
db.close()
列表 9-22
设置测试数据库
```

我们现在用这个新定义的依赖函数 `test_get_db()` 来覆盖 `get_db` 依赖项。它在这个指向测试数据库的 `TestingSession` 对象中添加了一个测试数据（列表 9-23）。

```
app.dependency_overrides[get_db] = test_get_db
client = TestClient(app)
def test_add_book():
response = client.post(
"/books/",
json={"id":1,"title": "Jungle Book", "price": 500},
)
assert response.status_code == 200
data = response.json()
assert data["title"] == "Jungle Book"
assert "id" in data
book_id = data["id"]
response = client.get(f"/books/{book_id}")
assert response.status_code == 200
data = response.json()
assert data["title"] == "Jungle Book"
assert data["id"] == book_id
列表 9-23
测试 add_book() 函数
```

当你运行此测试时，会向 **/books** 端点发起一个包含给定数据的 POST 请求，并返回断言结果，判断检索到的实例是否等于测试数据。

AsyncClient
到目前为止，本主题中的所有测试本质上都是同步的，因为测试函数被定义为普通的 Python 函数，而不是协程（带有 async 前缀）。这是因为 `fastapi.TestClient` 类不支持异步调用。幸运的是，我们有 **HTTPX** 库，它的 `AsyncClient` 类允许我们编写异步测试。异步测试在异步处理后端数据库的应用程序中尤其重要。在本书前面，我们已经学习了 FastAPI 如何处理异步数据库操作。

在本节中，我们将使用列表 9-24 中的 FastAPI 代码。这里有一个以书籍列表形式存在的内存数据库，以及异步的 POST 和 GET 操作函数。

```
from fastapi import FastAPI
from pydantic import BaseModel
class Book(BaseModel):
title: str
price: int
books=[{"title":"Python", "price":500}, {"title":"FastAPI", "price":750}]
app=FastAPI()
@app.get("/list/{id}")
async def list(id:int):
return books[id-1]
@app.post("/list", status_code=201)
async def add_new(b1:Book):
books.append(b1.dict())
return b1
列表 9-24
包含 GET 和 POST 操作函数的 FastAPI 代码
```



为了与 Uvicorn ASGI 服务器通信，我们将使用 `AsyncClient` 对象，并等待 API 端点的响应。你还必须使用 PyTest 库的 `anyio` 插件来装饰异步测试函数。

在清单 9-25 中，`AsyncClient` 构造函数接受两个参数——一个作为 FastAPI 应用对象的 `app` 和一个 `base_url`。然后我们断言响应中的状态码是否等于 **200**。

```
import pytest
from httpx import AsyncClient
from .main import app
@pytest.mark.anyio
async def test_list():
async with AsyncClient(app=app, base_url="http://localhost") as ac:
response = await ac.get("/list/1")
assert response.status_code == 200
assert response.json() == {"title":"Python", "price":500}
清单 9-25
使用 AsyncClient 进行测试
```

类似地，你可以添加一个异步协程来测试 POST 操作。你也可以尝试使用 `AsyncClient` 为使用 **aiosqlite**（SQLite 数据库）和 **Motor** 驱动（MongoDB 数据库）执行异步数据库操作的 FastAPI 应用编写测试。

总结
正如本章开头所述，安全性和测试是 API 开发过程中的重要步骤。在本章中，我们学习了一些为 API 提供安全访问的技术。我们还学习了如何借助 PyTest 和 HTTPX 库编写和运行单元测试。
在下一章中，我们将了解部署 FastAPI 应用的不同方法。

10. 部署

当 Web 应用开发之旅以使其对用户公开可用而告终时，便迎来了部署环节。一旦你确信应用已准备好投入生产，就该探索其各种部署选项了。

在本章中，我们将讨论与 FastAPI 应用部署相关的以下主题：

*   Hypercorn

*   Daphne

*   Gunicorn

*   Render cloud

*   Docker

*   Google Cloud Platform

*   Deta cloud

要使任何 Web 应用（或 API）可公开访问，必须将其部署在具有公共 IP 地址的远程机器上。并且必须在其上安装高性能的 HTTP 服务器来提供服务。对于 FastAPI，你需要一个兼容 ASGI 的服务器程序。我们在本书中一直使用 Uvicorn。然而，还有其他替代方案，例如 Hypercorn 和 Daphne。

Hypercorn
ASGI 服务器 Uvicorn 不支持 **HTTP/2** 协议。另一方面，Hypercorn 除了支持 WebSocket（基于 HTTP/1 和 HTTP/2）之外，还支持 HTTP/2 和 HTTP/1 规范。通过使用 `aioquic` 库，还对 HTTP/3 规范提供了实验性支持。
由于多项改进，HTTP/2 比 HTTP/1 提供了更好的效率。首先，它使用二进制传输协议。其次，它采用多路复用技术，通过单个 TCP 连接同时发送多个数据流。例如，如果客户端请求一个 **index.xhtml** 文件（该文件内部使用一个图像文件，比如 **logo.png**，以及一个样式表 **style.css**），所有这三个资源都通过单个连接发送，而不是像 HTTP/1 那样通过三个连接发送。

表 10-1 总结了 HTTP/1 和 HTTP/2 之间的区别。

表 10-1
HTTP/1 与 HTTP/2 对比

-![](img/537660_1_En_10_Figa_HTML.gif)该表格比较了 HTTP/1.1 和 HTTP/2 在发布版本、传输协议、多路复用、服务器推送和头部信息方面的差异。
 |

HTTP/2 还使用了更好的头部压缩技术，并且通过服务器推送机制，资源甚至在客户端请求之前就被发送出去。

要安装 Hypercorn，像往常一样使用 PIP 安装程序：

```
pip3 install hypercorn
```

使用 Hypercorn 服务 FastAPI 应用的方法与 Uvicorn 相同：

```
hypercorn main:app -–reload
```

Swagger UI 文档页面的服务器响应部分将服务器标识为 **hypercorn-h11**，这表示使用的是 HTTP/1.1 协议（图 10-1）。

![](img/537660_1_En_10_Fig1_HTML.jpg)

屏幕显示 curl 请求 URL http://localhost:8000/，以及服务器的响应代码、头部信息和包含消息 "hello world" 的响应体。该响应表明请求成功。

图 10-1
使用 HTTP/1 协议的 Hypercorn 服务器

HTTPS
部署 API 时的一个重要考虑因素是确保服务器只接受来自客户端的加密请求。尽管 HTTPS 使用与 HTTP 相同的 URI 方案，但它向客户端浏览器指示应使用额外的加密层来保护流量。
对于 HTTPS，服务器需要拥有一个证书。我们可以使用 RSA 加密算法创建一个自签名证书。

打开 **Git Bash** 终端并输入以下命令：

```
$ openssl req -x509 -nodes -days 365 -newkey rsa:2048 -keyout privatekey.key -out certificate.pem
正在生成 RSA 私钥
....................+++++.................................+++++
将新私钥写入 'privatekey.key'

系统将提示您输入将包含在证书请求中的信息。
您将要输入的内容称为专有名称或 DN。
有很多字段，但您可以留空一些。
对于某些字段，将有一个默认值，
如果您输入 '.'，该字段将留空。

```

这将生成两个文件——**privatekey.key** 和 **certificate.pem**。我们现在可以将这些文件用作 Uvicorn 和 Hypercorn 的 `keyfile` 和 `certfile` 命令行选项的值。

使用以下命令运行 Uvicorn 服务器：

```
uvicorn main:app --ssl-keyfile=./privatekey.key --ssl-certfile=./certificate.pem --reload
INFO:     将监视这些目录中的更改：['C:\\fastenv\\certificate']
INFO:     Uvicorn 运行在 https://127.0.0.1:8000 (按 CTRL+C 退出)
INFO:     已使用 WatchFiles 启动重载器进程 [4100]
INFO:     已启动服务器进程 [13928]
INFO:     等待应用程序启动。
INFO:     应用程序启动完成。
```

请注意，应用运行的 URL 使用了 HTTPS 方案。

在以下命令行中对 Hypercorn 使用相同的密钥和证书文件以启用 HTTPS 方案：

```
hypercorn --keyfile privatekey.key --certfile certificate.pem main:app
```

返回文档页面 (https://localhost:8000/docs) 并检查响应头部信息（图 10-2）。

![](img/537660_1_En_10_Fig2_HTML.jpg)

屏幕显示 curl 请求 URL http://localhost:8000/，以及服务器的响应代码、头部信息和包含消息 "hello world" 的响应体。该响应表明请求成功。

图 10-2
使用 HTTP/2 协议的 Hypercorn 服务器

服务器名称为 **hypercorn-h2** 意味着正在实现 HTTP/2 协议。

Daphne
另一种广泛用于部署 FastAPI 应用的 ASGI 实现是 **Daphne**。它最初是为了驱动 **Django Channels** 而开发的——Django 框架的一个包装器，用于启用 ASGI 支持。
Daphne 也支持 HTTP/2 和 WebSocket 协议。Uvicorn 依赖于 `uvloop` 库，Hypercorn 依赖于 `trio`，而 Daphne 则使用 twisted 库实现 `async` 循环。

要使用 SSL 证书在 Daphne 上启动 FastAPI 应用，请使用以下语法：

```
daphne -e ssl:8000:privateKey=privatekey.key:certKey=certificate.pem main:app
2023-01-08 10:19:16,339 INFO     正在 ssl:8000:privateKey=privatekey.key:certKey=certificate.pem 启动服务器
2023-01-08 10:19:16,339 INFO     已启用 HTTP/2 支持
2023-01-08 10:19:16,339 INFO     正在配置端点 ssl:8000:privateKey=privatekey.key:certKey=certificate.pem
```

请注意，HTTP/2 支持是自动启用的。



Gunicorn
使用 Uvicorn 时，FastAPI 应用以单进程方式运行。然而，在生产环境中，你可能希望实现进程的复制。如果客户端数量增多，即使服务器机器拥有多核，单进程也无法处理所有请求。可以同时运行多个进程，并将传入的请求分发到这些进程中。单个 API 的这些多进程被称为**工作进程**。
**Gunicorn**
是另一个 HTTP 应用服务器。虽然它是一个符合 WSGI 标准的服务器（这意味着它本身与 FastAPI 不兼容），但其进程管理器类允许用户选择要使用的工作进程类。

Uvicorn 有一个**兼容 Gunicorn 的工作进程**类。Gunicorn 的`进程管理器`将请求委托给工作进程类，以便将传入数据转换为 ASGI 标准，并供 FastAPI 应用进一步消费。

首先，安装 Gunicorn，然后运行以下命令（请注意，Gunicorn 不支持 Windows 操作系统）：

```
gunicorn main:app --workers 4 --worker-class uvicorn.workers.UvicornWorker --bind 0.0.0.0:8000
```

如果你选择使用基于云的托管服务来部署你的 API，即使只有一个 Uvicorn 进程，该服务也会处理复制问题。

在 Render Cloud 上部署 FastAPI
将 API 部署到公共环境以供使用的最简单方法之一是使用众多基于云的服务之一。例如 Heroku、Google Cloud Platform 等。这些服务可以通过付费订阅获得，但大多数都提供免费套餐。
在本节中，我们将学习如何在几分钟内将简单的 FastAPI 应用部署到 Render 云（[`https://render.com`](https://render.com)）上。

Render 的独特功能之一是能够从 GitHub 仓库自动部署应用。因此，你需要在 [`https://github.com`](https://github.com) 上创建一个仓库，并将应用的源代码及其 `requirements.txt` 文件放入其中，如图 10-3 所示。

![](img/537660_1_En_10_Fig3_HTML.jpg)

屏幕显示通过上传文件夹添加的文件，包括 proc 文件、read me dot m d、main dot p y、requirements dot t x t 以及时间。

图 10-3
GitHub 仓库中的 FastAPI 应用源代码

下一步是使用你的 GitHub 账户在 [`http://render.com`](http://render.com) 上注册（图 10-4）。

![](img/537660_1_En_10_Fig4_HTML.jpg)

屏幕显示使用 GitHub、GitLab、Google 以及电子邮件、密码注册 Render，并完成注册。

图 10-4
注册 Render

接下来，连接你的 GitHub 仓库，以便 Render 获取其内容（图 10-5）。

![](img/537660_1_En_10_Fig5_HTML.jpg)

屏幕右侧面板显示 GitHub 个人资料，用于配置账户。左侧面板提供连接仓库的搜索选项，右侧有连接按钮。

图 10-5
将 GitHub 仓库连接到 Render

现在，你需要告诉 Render 以下详细信息：

**环境：** Web 服务的运行时环境 | `Python 3` |

**构建命令：** 安装所需库的脚本 | `pip install -r requirements.txt` |

**启动命令：** | `uvicorn main:app –host 0.0.0.0\. –port 10000` |

部署完成后，Render 仪表板会显示应用的公共 URL（图 10-6）。

![](img/537660_1_En_10_Fig6_HTML.jpg)

屏幕显示 Render Web 服务、我的 FastAPI 应用下载链接以及仪表板。

图 10-6
Render 仪表板

在其他一些云平台（如 Heroku（[`https://heroku.com`](https://heroku.com)）和 Cyclic（[`https://cyclic.sh`](https://cyclic.sh)））上托管应用的过程大致相同。（Heroku 此后已停止提供免费套餐！）

Docker
与采用前述将代码放在云平台上并从那里调用应用服务器的部署方法不同，开发者更倾向于构建一个包含应用所有依赖项的**容器镜像**。然后将该容器镜像部署到服务器机器或云平台上。
与**虚拟机**相比，容器更轻量级。它们易于移植。你可以在本地机器上构建一个容器，并将其部署到任何环境中。
Docker 是用于开发、分发和运行应用程序的最流行平台之一。使用 Docker 构建容器具有许多优势，包括安全性、可复制性、简单性等。

Docker 平台由在主机操作系统之上运行的 Docker 引擎组成，并且可以使用它构建多个容器（图 10-7）。

![](img/537660_1_En_10_Fig7_HTML.png)

Docker 的架构包括容器 A 到 C，其中包含应用 A 到 C，其下方是库，再下面是 Docker 引擎、主机操作系统和硬件。

图 10-7
Docker 容器

现在，让我们为一个简单的 FastAPI 应用构建一个 Docker 镜像。

将你的 `main.py` 文件和 `requirements.txt` 文件放在一个文件夹中。在旁边，将以下文本保存为 **Dockerfile**（此文件没有任何扩展名）：

```
FROM python:3.10
RUN pip3 install -r requirements.txt
copy ./app app
CMD ["uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "80"]
```

我们需要从 [`www.docker.com/products/docker-desktop/`](http://www.docker.com/products/docker-desktop/) 下载并安装 **Docker Desktop** 应用程序。Docker 引擎使用这个 `Dockerfile` 来构建镜像。它基本上告诉引擎使用官方的 Python 镜像作为基础，安装依赖项，从源文件夹复制文件，并使用 Uvicorn 启动应用程序。

打开 Git Bash 终端，导航到你存储 `Dockerfile` 的项目目录，并运行以下命令：

```
$ docker build -t image1 .
```

要启动刚构建的镜像的一个实例，请使用以下命令：

```
$ docker run -d --name mycontainer -p 80:80 image1
```

你的应用程序现在正在 localhost 上运行。

所有构建的镜像都可以在 Docker Desktop 的图形用户界面中查看（图 10-8）。

![](img/537660_1_En_10_Fig8_HTML.jpg)

屏幕显示 Docker Desktop，包含镜像、本地和远程仓库。在本地文件中，它有 image1、python 及其标签、状态、创建时间、日期、大小和操作。

图 10-8
Docker Desktop

“操作”列下的三角形图标表示你可以直接从应用程序内部运行该镜像（图 10-9）。

![](img/537660_1_En_10_Fig9_HTML.jpg)

屏幕显示 Docker Desktop 有一个友好的 Perl 人形图标，运行状态包括日志、检查、终端和统计信息。

图 10-9
运行 Docker 镜像

现在，你可以将 Docker 镜像部署到各种平台，例如 Heroku、AWS、Google Cloud 等。



Google Cloud Platform
互联网巨头谷歌以**Google Cloud Platform**（GCP）之名提供云计算服务。使用包括 Python 在内的多种语言技术开发的 Web 应用都可以部署在 Google Cloud 上。

FastAPI 应用可以通过两种方式托管在 Google Cloud 上。第一种是使用 Docker 镜像并进行部署。第二种是将应用程序代码及其依赖项托管在 GCP 上，并通过 Google Cloud 提供的公共 IP 地址提供服务。我们将简要讨论第二种方法。

第一步是将 FastAPI 应用代码放入 GitHub 仓库，就像我们在部署到 Render 时所做的那样。请确保仓库中包含 `requirements.txt` 文件。

正如你需要 Dockerfile 来构建 Docker 镜像一样，GCP 需要在仓库中有一个名为 **app.yaml** 的文本文件。**YAML** 是一种人类可读的数据序列化语言。运行时和版本号等各种应用程序设置都放在其中。

将以下脚本保存为 `app.yaml` 并放入 GitHub 仓库：

```
runtime: python37
entrypoint: gunicorn -w 4 -k uvicorn.workers.UvicornWorker main:app
```

要在 Google Cloud 上托管你的应用程序，显然你需要注册并登录 [`https://console.cloud.google.com/`](https://console.cloud.google.com/)。（Google Cloud 允许你免费托管应用，但你需要提供包括银行详细信息在内的结算信息。）

登录后，访问 [`https://console.cloud.google.com/cloud-resource-manager`](https://console.cloud.google.com/cloud-resource-manager) 并创建一个新项目（图 10-10）。选择项目名称和项目 ID。

![](img/537660_1_En_10_Fig10_HTML.jpg)

屏幕显示将使用项目名称、项目 ID 和位置创建项目，然后点击创建。

图 10-10
GCP 中的新项目

要执行其余操作，请点击 Google Cloud 仪表板右侧的 ![](img/537660_1_En_10_Figb_HTML.jpg) 图标按钮打开 Cloud Shell。

下一步是克隆 GitHub 仓库（你已将应用程序代码、**requirements.txt** 和 **app.yaml** 文件放入其中）。示例如下（显然，你将在此处使用你的 GitHub 仓库 URL）：

```
git clone https://github.com/lathkar/fastapi.git
```

首先，像之前在本地机器上运行一样运行应用程序。为此，请创建虚拟环境，从 requirements.txt 安装库，然后运行应用程序。

在 Cloud Shell 中执行以下命令：

```
fastapi (fastapi-app-test)$ cd fastapi
fastapi (fastapi-app-test)$ virtualenv venv
fastapi (fastapi-app-test)$ source env/bin/activate
fastapi (fastapi-app-test)$ pip install -r requirements.txt
fastapi (fastapi-app-test)$ gunicorn -w 4 -k uvicorn.workers.UvicornWorker main:app
```

控制台输出的日志应该很熟悉，因为你在运行本书中的代码示例时已经见过：

```
[2023-01-09 03:48:22 +0000] [587] [INFO] Starting gunicorn 20.1.0
[2023-01-09 03:48:22 +0000] [587] [INFO] Listening at: http://127.0.0.1:8000 (587)
[2023-01-09 03:48:22 +0000] [587] [INFO] Using worker: uvicorn.workers.UvicornWorker
```

应用程序现在运行在 localhost 上，如果你愿意，可以通过访问该 URL 进行验证。

现在我们必须部署此应用程序，使其可以公开访问。为此，首先创建应用：

```
$ gcloud config set project VALUE
$ gclud app create
```

将 VALUE 替换为创建项目时生成的项目 ID。系统会要求你选择区域代码。建议选择离你地理位置最近的区域，以优化应用的响应时间：

```
Creating App Engine application in project [fastapi-app-test] and region [asia-southeast2]....done.
Success! The app is now created. Please use `gcloud app deploy` to deploy your first app.
```

最后一步是部署项目。Google Cloud 使用项目目录中的 YAML 文件。它会在请求确认前显示目标 URL：

```
Services to deploy:
descriptor:              [/home/mlathkar/fastapi/app.yaml]
source:                  [/home/mlathkar/fastapi]
target project:          [fastapi-app-test]
target service:          [default]
target version:          [20230109t041024]
target url:              [https://fastapi-app-test.et.r.appspot.com]
target service account:  [App Engine default service account]
Do you want to continue? (y/n)
```

部署过程需要一些时间才能完成。成功完成后，访问目标 URL 以验证部署是否成功。

Deta Cloud
在本章的最后一节，我们将介绍另一个云托管服务——**Deta**（[`https://deta.sh`](https://deta.sh)）。重要的是，在 Deta 上托管你的应用是免费的（至少目前是这样，尽管它声称将永远免费！）。顺便提一下，Deta 是 FastAPI 的赞助商之一。

Deta 提供以下产品：
**Deta Base** 是一个快速、可扩展且安全的 NoSQL 数据库。它可用于无服务器应用程序、应用程序原型设计、有状态集成等场景。
**Deta Micros**（微服务器的简称）是在特定 HTTP 端点运行的 Web 应用。目前，你可以构建基于 Node JS 和 Python 的应用。
**Deta Drive** 是一个文件托管服务，每个 Deta 账户有 10GB 的存储限制。例如，你可能希望构建一个以 FastAPI/Python 应用为前端、Deta Drive 存储图片的图片服务器。

与往常一样，你必须在 Deta 平台上注册，使用你选择的用户名和密码，以及一个需要验证才能使用服务的用户邮箱。

确保你有一个包含 FastAPI 应用且代码无错误的文件夹，并且该文件夹已安装 Python 虚拟环境。同时，在同一文件夹中保存一个 requirements.txt 文件。

要使用 Deta 产品，你必须安装 **Deta CLI**（命令行界面），因为所有操作都是通过这个 CLI 完成的。

你可以在 Mac、Linux 和 Windows 上安装 Deta CLI。对于 Linux/Mac，在终端中执行以下命令：

```
$ curl -fsSL https://get.deta.dev/cli.sh | sh
```

要在 Windows 上安装 Deta CLI，请打开 PowerShell 终端，并在包含 main.py 和 requirements.txt 文件的文件夹中发出以下命令：

```
PS C:\fastapi-app>iwr https://get.deta.dev/cli.ps1 -useb | iex
```

此命令会下载并安装二进制文件，并将 deta 添加到系统路径中。

安装成功后，在 PowerShell/Linux 终端中运行 **deta login** 命令。你将被重定向到 Deta 登录页面。账户凭据验证通过后，控制权会返回终端。

```
PS C:\fastapi-app> deta login
Please, log in from the web page. Waiting...
https://web.deta.sh/cli/64048
Logged in successfully.
```

**deta new** 命令用于构建微服务。由于我们的应用是 Python 应用，请在命令行中指定它以及应用名称：

```
PS C:\fastapi-app> deta new fastapi-app --python
Successfully created a new micro
{
"name": "fastapi-app",
"id": "59a94e9b-ec10-47a3-8623-a78adeb1f291",
"project": "d0cuictl",
"runtime": "python3.9",
"endpoint": "https://vprjh5.deta.dev",
"region": "ap-south-1",
"visor": "disabled",
"http_auth": "disabled"
}
Adding dependencies...
Collecting fastapi
...
Successfully installed anyio-3.6.1 fastapi-0.85.0 idna-3.4 pydantic-1.10.2 sniffio-1.3.0 starlette-0.20.4 typing-extensions-4.3.0
```

你的应用现在可以在端点 URL 上访问。在浏览器中访问该 URL 以获取应用的响应。



默认情况下，HTTP 认证是禁用的。要启用它，请从你的账户设置中生成**访问令牌**（图 10-11）。该令牌有效期为 365 天。

![](img/537660_1_En_10_Fig11_HTML.jpg)

屏幕显示用于访问令牌和创建令牌的设置。

图 10-11
生成访问令牌

将令牌的值导出为 **ACCESS_TOKEN** 环境变量。这使得能够从 Deta CLI 发送经过身份验证的请求，这样你就不必每次都从 CLI 登录。

前往 Deta 仪表盘。你将看到刚刚部署的应用的详细信息，如图 10-12 所示。

![](img/537660_1_En_10_Fig12_HTML.jpg)

屏幕左侧面板显示 Deta 概览，列出了微服务、FastAPI 应用、数据库、驱动器和项目密钥。右侧面板显示 FastAPI 详情、监视器、域名和设置。

图 10-12
Deta 仪表盘

还有其他几个云平台也可用于部署 FastAPI 应用。它们遵循的流程与我们在本章中看到的或多或少相同。因此，为避免重复，此处不再赘述。

总结
这是本书的最后一章。在本章中，你学习了如何使用不同的工具来部署你的 FastAPI 应用。我们解释了替代的 ASGI 服务器。我们以简单且逐步的方式描述了在 Render、GCP 和 Deta 云上部署应用的流程。遵循这些步骤，你应该能够轻松部署自己的应用。

索引

A

Accept-language 标头

访问令牌

add_book() 函数

add_header() 函数

addnew() 函数

aiosqlite 模块

albums/albums.py 模块

albums.py 脚本

anyio

AnyUrl 类型

API 文档

API 文档工具

APIRouter

albums 模块

albums.py 脚本

albums 路由

books API 路由

books 路由器

fastapi 模块

独立的

include_router() 方法

主应用代码

main.py 脚本

REST 操作

路由器包

@app.delete()

@app.get() 装饰器

应用对象

应用程序编程接口 (API)

类比

公司的应用

机电外围设备

社交媒体服务

独立应用

用户注册和认证

“application/schema+json”

@app.post() 装饰器

@app.put()

@app.websocket() 装饰器

ASCII 字符

asdict() 和 astuple() 方法

asgiref 包

asgiref.server 类

async/await 机制

AsyncClient

异步能力

异步依赖函数

异步获取方法

异步处理

ASGI

asyncio 模块

协作式多任务

事件/条件

Python 3.5

异步服务器网关接口 (ASGI)

应用

应用协程

可调用协程

可调用对象

服务器

异步测试

SQLAlchemy 中的 async

异步依赖函数

核心表达式语言

databases 模块

引擎对象

FastAPI 路径操作

GET 操作

元数据对象

PUT 操作

SQLAlchemy Core

表类方法

表对象

asyncio 模块

async 关键字

await 关键字

协程

Python 的 ASGI

Python 脚本

run() 函数

认证函数

await 关键字

B

BaseConfig 类

BaseModel 类

Pydantic 的 BaseModel 类

Bearer 令牌

Body 类构造函数

Body() 函数

Body 参数

branch_id 值

broadcast() 方法

C

可缓存性

__call__() 方法

call_next 函数

客户端-服务器模型

按需代码

colorama

命令行界面创建工具包

条件表达式

Config 属性

connect() 函数

Connection_handler 类

Cookies

定义

机制

参数

set_cookie() 方法

追踪

核心表达式语言

协程

CORS

参见跨域资源共享 (CORS)

CORSMiddleware

create_all() 方法

create_engine() 函数

创建、读取、更新和删除操作

credentials() 函数

跨域资源共享 (CORS)

CRUD 操作

CSS 文件

Curl 命令行工具

/customer 路由

Customers 模型

自定义中间件

自定义验证

基于 Cython 的依赖

D

-d 选项

Daphne

Databases 模块

数据库会话依赖

@dataclass 装饰器

dataclasses 库

Dataclasses 模块

data.get(‘name’)

data.get(‘salary’)



使用 pydantic 的数据模型

DB-API

创建书籍表

游标对象

数据库驱动

数据库操作

删除书籍

插入新书

书籍列表

POST 操作 – SQLite

Python 代码

示例书籍数据

查询所有书籍

查询单本书籍

SQLite

Swagger UI，POST 操作

更新书籍

default_response_class

del_book() 函数

DELETE 方法

DELETE 请求

依赖项

可调用类

可调用对象

类

上下文管理器

数据库会话

装饰器

Depends()

函数

生成器函数

get_db() 函数

全局变量

机制

参数化依赖函数

路径操作函数

查询参数

Depends() 函数

Deta Base

Deta CLI

Deta Cloud

访问令牌

仪表盘

Deta Base

Deta CLI

Deta Drive

deta login 命令

Deta Micros

deta new 命令

FastAPI

Deta Drive

Deta Micros

字典对象

dict() 方法

division() 函数

Docker

优势

容器镜像

容器

桌面版

引擎

运行 Docker 镜像

虚拟机

动态类型

E

elete() 方法

EmailStr

email-validator 模块

Employee 模型

__eq__() 函数

事件处理器

异常处理

get_name() 函数

HTTP 错误响应

HTTPException

HTTP 协议

运行时错误

用户自定义异常

execute() 方法

F

fastapi 模块

FastAPI

应用程序

兼容 ASGI 的框架

异步处理

异步 Web 框架

类

功能

依赖库

事件

文件

GitHub 仓库

“Hello World” 应用

Hello World 消息

交互式 API 文档

对象

操作函数

OpenAPI

路径操作函数

PIP 工具

Render Cloud

Sebastian Ramirez

类型提示

Web 应用框架

WebSockets

FastAPI 依赖项

库

Pydantic

Starlette

Uvicorn

fastapi.Form 类

fastapi.responses 模块

fastapi.templating 模块

fetchone() 方法

Field() 函数

FileResponse

FileResponse 对象

find() 方法

Flask 子应用

/form URL 路径

format() 函数

freeze 子命令

from_orm() 方法

函数 *vs.* 协程

G

get_book() 协程

get_book() 函数

get_collection() 函数

get_cursor() 函数

get_db() 依赖函数

get_db() 函数

get_employee() 函数

getform() 函数

get() 方法

GET 方法

get_name() 函数

GET 操作

get_persons() 操作函数

GET 请求

get_users() 函数

GitHub 仓库

全局依赖

Google Cloud Platform (GCP)

Cloud Shell

Docker 镜像

FastAPI 应用

FastAPI 应用代码，GitHub 仓库

GitHub 仓库

托管应用代码

新项目

YAML

授权类型

GraphQL

架构

Facebook

特性

变更

查询

查询语言，API

REST API

模式

SDL

Strawberry

订阅

类型定义

Gunicorn

H

handleOnClick() 函数

硬编码的 HTML 字符串

hash() 函数

/header URL

Header 参数

Headers

“Content-Language”

HTTP 标头类型

响应标头部分

set_header() 函数

“X-Web-Framework”

hello() 函数

hello.xhtml

Hello World 应用代码

Hello World 消息程序

创建应用对象

外部可见服务器

目标

路径操作装饰器

路径操作函数

Uvicorn 服务器

Hello world 模板

Hello World 文本

h11 包

HTML 响应

HTML 的 H2 样式

基于 HTTP 的客户端-服务器通信

HTTPBasic 类

HTTP DELETE 方法

HTTPException

HTTP 方法

HTTP 协议

HTTPS

HttpUrl

HTTP 动词

DELETE 方法

GET 方法

POST 动词

PUT 方法

Hypercorn

HTTP/1

HTTP/1 *vs.* HTTP/2

HTTP/2

HTTPS

hypercorn-h11

PIP 安装器

I

相同的 POST 请求

include_in_schema 属性

include_router() 方法

index() 函数

index() 操作函数

index() 视图函数

__init__() 构造函数

init_db() 函数

insert() 方法

insert_one() 方法

Insomnia

交互式 API 文档

JSON 模式

OAS

路径参数

查询参数

Redoc

Swagger UI

接口

Inventory_val

IP 地址

ipconfig 命令

IPython

isalnum() 方法

J, K

JavaScript 函数

jinja2

条件与循环语句

条件逻辑

CSS

data.get(‘langs’)

endif 关键字

for 和 endfor 关键字

JavaScript

语言语法

库

包

占位符

profile.xhtml

服务端模板库

静态图片

模板引擎

模板变量

模板网页

url_for() 函数

Jinja2Templates 函数

基于 JSON 的媒体

JSON 响应

JSON 模式

JSONType 类

Jupyter Notebook

L

分层系统

list() 函数

逻辑表达式

M

main()

main.py

max_anystr_length

media_type 参数

元数据属性

中间件

add_header() 函数



@app.middleware(“http”)

`call_next` 函数

自定义

`GZipMiddleware`

插入标头

HTTP

`HTTPSRedirectMiddleware`

`TrustedHostMiddleware`

`min_length`

`ModelB` 类

现代 Web 应用框架

MongoDB

Motor

参见 Motor

PyMongo

参见 PyMongo

MongoDB Compass

MongoDB 查询语言

Motor

`client` 类

`get_collection()` 函数

GET 操作

POST 操作装饰器

PyMongo

`mount()` 函数

挂载子应用

挂载 WSGI 应用

多客户端聊天应用

变更（Mutations）

`myfunction()`

`myFunction`

`mystyle.css` 文件

N

`name` 参数

嵌套模型

数值参数验证

O

OAuth

访问令牌

承载令牌

特性

授权类型

开放授权

密码流程

Pydantic 模型

SQLAlchemy 模型

`OAuth2PasswordBearer`

访问授权

访问令牌，响应体

认证函数

`fastapi.security` 模块

GET 操作函数

`index()` 函数

密码请求表单

POST 操作函数

服务器返回 401 状态码的响应

SQLAlchemy 设置

`token()` 函数

用户模型

`OAuth2PasswordRequestForm`

对象语言

对象关系映射器（ORM）

对象

关系

`open()` 函数

OpenAPI

标准

路径操作

OpenAPI 规范（OAS）

操作函数

可选参数

参数声明顺序

`ORJSONResponse`

`orm_mode`

P

参数化依赖函数

参数替换

参数验证

`fastapi` 模块

元数据

数值参数

可选关键字参数

正则表达式

标准 Python 类型

字符串参数

用户输入

`Path` 和 `Query` 构造器

`Path()` 函数

路径/端点

路径操作装饰器

路径操作函数

路径参数

装饰器

员工

处理函数

IP 地址:端口

操作装饰器

请求 URL

类型提示

类型解析

`pip3 install jinja2` 命令

占位符标识符

`PlainTextResponse`

POST Curl 命令

Postman 应用

POST 方法

POST 操作函数

POST 请求

`prod_alchemy`

产品对象

`ProductORM` 模型

产品模型

`ProductVal` 模型

`profile.xhtml`

PUT 方法

PUT 请求

Pydantic 库

Pydantic 字段

Pydantic 模型

参数

结构

Pydantic 内置验证

Pydantic 类型

PyMongo

`add_book()` 函数

`@app.get()` 装饰器

BSON 表示

`Collection` 对象

文档

`get_book()` 函数

`GET /books` 请求

GET 操作

`insert_one()` 方法

`localhost`

`MongoClient` 类

MongoDB Compass

MongoDB 查询语言

MongoDB Shell

PIP 工具

POST 操作

Pydantic 模型

无模式

启动 MongoDB 服务器

Python

应用框架

内置数据类型

字典对象

动态类型

函数

集成开发环境（IDE）

交互

解释器

`main.py`

现代特性

多线程方法

提示符

标准库

变量

VS Code

`wsgiref` 模块

基于 Python 的 Web 应用

`python-dotenv`

`python-multipart` 包

Q

查询

`Query()` 函数

查询参数

`@app.get()` 装饰器

`get_employee()` 函数

可选参数

顺序

路径装饰器

路径参数

查询字符串

`Query` 的有效载荷

R

`readfile()` 生成器

`RedirectResponse` 类

Redoc

正则表达式

远程过程调用（RPC）

Render Cloud

仪表盘

FastAPI 应用

特性

GitHub 仓库

注册

`__repr__()` 方法

表述性状态转移（REST）

架构

缺点

*对比* WebSocket

`response_model`

`@app.post()` 装饰器

属性

请求体参数

`Inventory_val`

JSON Schema

操作装饰器

输出数据

参数

POST 请求

`response_model_exclude`

`response_model_exclude_unset`

`response_model_include`

`Response` 对象

响应状态码

客户端错误响应

信息性响应

重定向消息

服务器错误响应

`status_code` 参数

成功响应

响应类型

`FileResponse`

`HTMLResponse`

JSON 编码器

`JSONResponse`

媒体类型

`RedirectResponse`

`StreamingResponse`

REST 约束

可缓存性

客户端-服务器

按需代码

实现优势

分层系统

Roy Fielding

无状态性

统一接口

基于路由的版本

`Router` 包

Roy Fielding

`run()` 函数

S

模式

模式定义语言（SDL）

`schema_extra` 属性

`schema_json()` 方法

`SecretStr`

安全

认证

授权

基本访问认证

基本安全依赖

开发流程

OAuth

`OAuth2PasswordBearer`

参见 `OAuth2PasswordBearer`

`select()` 方法

服务器端脚本

`Session` 对象

`Sessionmaker()` 函数

`set_cookie()` 方法

`/setcookie` 路径

简单对象访问协议（SOAP）

单文件应用

`sniffio` 包

SQLAlchemy

`@app.delete()`

`@app.get()`

`@app.post()`

`@app.put()`

`async`

参见 SQLAlchemy 中的 `async`

连接数据库

核心（Core）

CRUD 操作

DB-API 驱动模块

`declarative_base` 类

依赖函数

引擎对象

GET 操作

模型

MySQL

对象关系映射器 API

ORM 模型

POST 操作

PUT 操作

Pydantic 模型

会话对象

SQLite 数据库

SQL 数据类型

SQLite

SQLite Viewer 扩展

`src` 标签

Starlette

Starlette – Python 的 ASGI 工具包

`startup_event()` 函数

无状态性

`/static` 路由

静态资源

`StaticFiles` 类

静态图片

`static-img.xhtml`

`static-js.xhtml`

`status_code` 参数

状态码常量

Strawberry GraphQL

`Book` 类

基于浏览器的用户界面

FastAPI

FastAPI 路由

GraphQL 对象

IDE

Insomnia，GraphQL 测试

变更类

参数，变更函数

PIP 命令

`Query` Book 类型

查询，GraphiQL IDE

查询结果

`StreamingResponse`

字符串搜索算法

`Student` 模型

样式表

订阅

`Suppliers` 模型

Swagger 文档

Swagger 接口

Swagger 工具界面

Swagger UI

Curl 表示

文档工作方式

执行按钮

表单参数

`index()` 函数

JSON 响应

路径操作

路径参数

POST 操作

查询参数

服务器响应

两个 API，单个应用

`user()` 函数

Uvicorn 服务器

T

`Table` 类方法

模板引擎

模板继承

`TemplateResponse()` 方法

`TestClient` 对象

测试

`AsyncClient`

数据库

实时数据库

覆盖依赖

覆盖 `get_db()`

设置

GET 操作函数

HTTPX 客户端库

`__init__.py` 文件

POST 操作函数

PyTest

运行

`test_list()` 函数

`test_main.py` 文件

WebSocket

`test_list()` 函数

顶级域名（TLD）

传统类型

`TypeError` 异常

类型提示

类型解析

`typing-extensions` 模块

U

`UJSONResponse`

未授权用户

统一接口

统一资源标识符（URI）

`update_book()` 函数

`update()` 方法

`url_for()` 函数

URL 验证

用户自定义异常

`@app.exception_handler()`

404 错误码

`MyException` 类

普通路径操作

状态码 406

Uvicorn

包

服务器

`uvicorn.run()` 函数

V

验证

`@validator` 装饰器

虚拟机（VM）

VS Code 编辑器

W

`watchfiles` 包

Web API

Web 服务器网关接口（WSGI）

`websocket_connect()` 方法

WebSocket

`asyncio` 循环

客户端

动作

JavaScript

客户端表单

关闭 WebSocket 连接

连接

事件处理 JavaScript 函数

FastAPI

处理协程

处理函数

`hello()`

Insomnia

多客户端聊天应用

协议

Python

*对比* REST

`serve()` 协程

服务器端代码

支持

URL 路由

测试函数

Web 模板

`WSGIMiddleware`

X

`-X` 选项

XML/JSON 表示

“X-Web-Framework”

Y, Z

YAML

`yield` 语句

```

```

```

```

```

```
