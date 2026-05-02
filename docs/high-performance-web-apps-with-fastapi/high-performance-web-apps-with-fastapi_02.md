# main.py
import uvicorn
async def app(scope, receive, send):
await send({
'type': 'http.response.start',
'status': 200,
'headers': [
[b'content-type', b'text/plain'],
],
})
await send({
'type': 'http.response.body',
'body': b'Hello, world!',
})
if __name__ == "__main__":
uvicorn.run("main:app", port=5000, log_level="info")
清单 1-13
main.py
```

从命令行运行此程序（确保在运行前已安装 Uvicorn 包）。Uvicorn 服务器开始为应用程序提供服务，并等待客户端在 localhost 的 5000 端口上发起传入请求。启动您最喜欢的浏览器并访问 http://localhost:5000 URL。浏览器窗口会显示（图 1-3）Hello World 消息作为响应。

![](img/537660_1_En_1_Fig3_HTML.jpg)

一张标题为 localhost colon 5000 U R L 的截图。文本内容为：Hello, World exclamatory mark。

图 1-3
ASGI 应用程序

Python 应用程序框架的一个好处是，它们提供了自己的应用程序函数，人们无需像前面那样手动开发它。FastAPI 是一个符合 ASGI 规范的框架。FastAPI 类的一个对象本身就是 ASGI 可调用对象，因此在上述代码中用作 `uvicorn.run()` 函数调用的参数。

## 关于 REST 架构

根据其官方文档，我们将在本书中详细学习的 FastAPI 库是一个“*用于构建 API 的现代、快速的 Web 框架*”。因此，我们有必要更多地了解 API，特别是 REST 架构。



### 什么是 API？

**API** 一词在 Web 开发者社区中非常常用。它是应用程序编程接口（Application Programming Interface）的缩写。**接口**一词通常指两个孤立且独立的环境之间的共同交汇点。它们之间的交互遵循一套预定义的规则和协议。举个简单的类比，餐厅里的服务员充当着顾客与厨房之间的接口，接受菜单上的菜品订单，将订单传递给厨房工作人员准备菜肴，然后再将菜品端给顾客。图 1-4 描绘了服务员与 API 角色之间的类比关系。

![](img/537660_1_En_1_Fig4_HTML.jpg)

一幅说明服务员与 API 之间类比关系的插图。中心是一个火柴人服务员，与左侧的客户端和右侧的服务器相连。指向左右的两个箭头分别代表响应和请求。

图 1-4
服务员与 API 的类比

在计算机系统中，机电外围设备（如鼠标、打印机等）通过接口（串口、并口、USB 等）与 CPU 通信。而编程接口则是两个软件应用程序之间的接口。一个独立的应用程序旨在以预定义格式接受用户输入，必要时执行数据库读写操作，在后台处理数据，并在可用的输出设备上呈现结果。但如果这个应用程序需要让其他无法访问其安装机器的用户也能使用，该怎么办呢？

假设一家快餐公司（如麦当劳）开发了一个供客户预订订单的 Web 应用程序。客户当然可以访问公司网站，完成注册和身份验证流程，然后订购他们选择的食物。现在，有一家食品配送服务公司（如美国的 Grubhub、印度的 Swiggy）希望让其客户也能使用这个订单预订系统。显然，未经授权的用户访问将被拒绝。（否则，情况就好比餐厅里的每位顾客直接走进厨房，命令厨师准备一道甚至不在菜单上的菜！）

这就是 API 发挥作用的地方。该公司将部署一个系统，授权配送机构的网站，并要求其以指定格式下单。然后，公司的应用程序会适当处理收到的请求，并将结果也以预定义格式发送给该机构，供其进一步使用。这种通过遵循特定标准化格式和协议来促进两个不同应用程序（此处为公司的订单处理应用程序和配送机构的应用程序）之间通信的机制，就是 API 的构成。请参考图 1-5 以便更好地理解。

![](img/537660_1_En_1_Fig5_HTML.jpg)

一个框图，从三个输入（如三个不同的客户端）开始，连接到配送应用，平衡订单预订 API 和订单预订应用程序。

图 1-5
API 示例

不同 Web 应用正广泛采用通过社交平台提供的 API 进行用户注册和身份验证。与其直接用电子邮件/密码或手机号码/验证码在应用上注册，不如使用 Facebook、Twitter 等社交媒体服务的 OAuth API 来得方便。图 1-6 显示了《纽约时报》网站的登录页面。

![](img/537660_1_En_1_Fig6_HTML.jpg)

《纽约时报》门户网站登录界面的截图。它包含一个电子邮件地址输入框。继续按钮位于电子邮件地址文本框下方。底部有三个登录选项。文本如下：使用 Google 继续。使用 Facebook 继续。使用 Apple 继续。

图 1-6
《纽约时报》门户网站的登录界面

Web API 是一种 Web 应用程序，它将其资源暴露出来，供其他 Web/移动应用程序通过互联网访问。它定义了一个或多个端点，客户端应用可以访问这些端点来对宿主资源执行读写操作。多年来，REST 架构已成为构建 API 的事实标准。尽管还有其他开发 API 的方法（例如 RPC，即远程过程调用，以及 SOAP，即简单对象访问协议），但 REST 非常灵活，因此为开发者提供了很大的自由度。

### REST

REST（**RE**presentational **S**tate **T**ransfer 的缩写）是一种软件架构风格，它定义了 Web 应用程序应如何运作。术语 REST 最早由**罗伊·菲尔丁**于 2000 年提出。遵循这种架构风格的 Web API 通常被称为 RESTful API。

与 **RPC** 或 **SOAP** 不同，REST 不是一种协议。此外，REST 是一种基于资源的架构，而非像 RPC 或 SOAP 那样基于动作。REST 服务器上的所有内容都是资源，无论是文件、图像，还是数据库表中的一行。REST API 提供对其资源的受控访问，以便客户端可以检索和修改它们。



### REST 约束

基于 REST 架构的 Web API 必须遵循 Roy Fielding 在其研究论文中提出的特定设计原则，也称为约束。以下是六项 REST 约束。

**统一接口**：此约束本质上意味着，来自任何客户端对服务器上特定资源的请求必须是相同的。换句话说，服务器上的资源必须拥有一个统一资源标识符（URI），并且对资源的请求应该是完整的，即它应包含检索和处理该资源所需的所有信息。

**无状态性**：当服务器收到来自客户端对某个资源的请求时，该请求应完全独立地处理，不带有任何先前事务的上下文。相关资源状态的任何更改都会反馈给客户端。REST 基于 HTTP 实现，而 HTTP 服务器不保留会话信息，从而通过消除服务器负载来提高性能。

**客户端-服务器**：客户端-服务器模型也是 HTTP 的基石。它确保了关注点的分离，使得服务器和客户端应用程序能够彼此独立地演进。只要它们之间的接口不变，服务器和客户端也可以被独立替换和开发。实际上，客户端只需知道服务器上资源的 URI，而无需了解其他任何信息。

**可缓存性**：术语“缓存”指的是将临时数据存储在一个高速缓冲区中，以便后续访问更快。通过将 API 响应标记为可缓存，可以提高客户端的性能以及服务器的可扩展性。

**分层系统**：正如服务器和客户端组件彼此隔离（得益于 REST 的客户端-服务器约束）一样，服务器功能本身可以进一步组成多个层次，每一层彼此独立。某个设计用于执行特定任务的层只能与紧邻的层交互，而不能与其他层交互。这种方法提高了系统的可扩展性，并实现了跨多个网络和处理器的服务负载均衡。

**按需代码**：在大多数情况下，服务器的响应是资源的 HTML 或 XML 表示形式。然而，根据此约束（顺便提一下，这是六项约束中唯一可选的特性），响应可能会返回一些前端可执行组件，例如 JavaScript。客户端可以下载该组件。虽然此特性提高了可扩展性，但也可能带来潜在的安全问题，因此很少实现。

简而言之，实施上述原则（约束）具有以下优势：

*   可扩展性
*   简单性
*   可修改性
*   可靠性
*   可移植性
*   可见性

## HTTP 动词

统一接口原则指出，请求消息必须是自足的，并且应包含处理请求所需的一切内容。它应包括资源的 URI、要对其执行的操作，以及完成操作所需的任何附加数据。请求中的操作部分由 HTTP 动词或方法表示。最常用的 HTTP 方法是 **POST**、**GET**、**PUT** 和 **DELETE**。这些方法对应于对服务器资源的 CREATE、READ、UPDATE 和 DELETE 操作。这些操作通常以其缩写形式 **CRUD** 而闻名。

除了上述方法之外，HTTP 请求类型还可以是其他几种类型（例如 **PATCH**、**HEAD**、**OPTIONS** 等）。然而，它们不太常用，尤其是在 REST 架构的上下文中。

因此，我们可以推断出，客户端发送 POST、GET、PUT 或 DELETE 类型的 HTTP 请求，以对服务器上的某个资源执行 CRUD 操作。该请求由根据前述约束设计的 REST API 拦截，并转发给服务器进行处理。随后，响应返回给客户端以供其进一步使用。

### POST 方法

HTTP 请求中的 POST 动词表示意图在服务器上创建一个新资源。它对应于 CRUD 术语中的 CREATE 操作。由于创建新资源需要某些数据，这些数据作为数据头包含在请求中。如果请求成功，HTTP 响应会返回一个 Location 头，其中包含指向新创建资源的链接，并带有 201 HTTP 状态码。如果操作不成功，状态码为 200 (OK) 或 204 (No Content)。

由于调用两个相同的 POST 请求将导致创建两个包含相同信息的不同资源，因此它不被认为是**幂等**的。

POST 请求示例：

```
HTTP POST http://example.com/users
HTTP POST http://example.com/users/123
```

### GET 方法

CRUD 操作中的 READ 部分通过发送带有 GET 方法的 HTTP 请求来执行。GET 操作的目的是检索服务器上的现有资源，并将其 XML/JSON 表示形式作为响应返回。成功时，响应中包含 200 (OK) 状态码；失败时，状态码为 404 (Not Found) 或 400 (Bad Request)。

GET 操作是无风险的，因为它只检索资源而不修改它。此外，它被认为是幂等操作，因为两个相同的 GET 请求会返回相同的响应。

GET 请求示例：

```
HTTP GET http://example.com/users
HTTP GET http://example.com/users/123
```

### PUT 方法

PUT 方法主要用于更新现有资源（对应于 CRUD 中的 UPDATE 部分）。与 POST 操作一样，更新所需的数据应包含在请求中。成功时返回 200 (OK) 状态码，失败时返回 404 (Not Found) 状态码。

在某些情况下，PUT 操作可能会创建一个新资源，具体取决于 API 业务逻辑的编写方式。在这种情况下，响应包含 201 状态码。PUT 方法的响应通常不包含新创建资源的表示形式。

POST 和 PUT 之间的区别在于，POST 请求是针对资源集合发出的，而 PUT 请求是针对单个资源发出的。

PUT 请求示例：

```
HTTP PUT http://example.com/users/123
HTTP PUT http://example.com/users/123/name/Jeevan
```

### DELETE 方法

顾名思义，DELETE 方法用于删除服务器上的一个或多个资源。成功执行时，会发送 HTTP 响应码 200 (OK)。如果操作已排队，则可能发送 202 (Accepted)；如果操作已执行但响应不包含实体，则可能发送 204 (No Content)。

与 GET 方法一样，DELETE 操作是幂等的。如果一个资源被删除，它就会从资源集合中移除。然而，第二次对同一资源调用 DELETE 将返回 404 (Not Found)，因为它已被移除。

DELETE 请求示例：

```
HTTP DELETE http://example.com/users/123
HTTP DELETE http://example.com/users/123/name/Jeevan
```



## FastAPI 依赖项

FastAPI 是一个异步 Web 框架，融合了 Python 的类型注解特性。它构建在 **Starlette**（Python 的 ASGI 工具包）之上。FastAPI 还使用 **Pydantic** 作为验证数据模型的重要基石。ASGI 应用程序应托管在异步服务器上；目前最快的服务器是 **Uvicorn**。

FastAPI 还与 **OpenAPI**（以前称为 Swagger）无缝集成，用于 API 创建。它还会基于 JSON Schema 自动生成数据模型文档。

图 1-7 展示了各个依赖库之间的关系。

![](img/537660_1_En_1_Fig7_HTML.jpg)

一张图展示了 FastAPI 的依赖关系。HTTP 请求输入连接到 Uvicorn 异步服务器，并导向 FastAPI 的各个组件。这些组件包括 Starlette 路由、Pydantic、OpenAPI 文档，最终输出 HTTP 响应。

图 1-7

FastAPI 依赖项

### Starlette

Starlette 是一个轻量级、符合 ASGI 规范的 Web 框架，非常适合利用 `asyncio` 的优势来构建高性能 API 和 Web 应用。其设计简洁直观，易于扩展。Starlette 的一些重要特性包括：

**WebSocket 支持**：WebSocket 是 HTTP 协议的扩展，用于在客户端和服务器之间提供双向、全双工通信。WebSocket 用于构建实时应用。

**事件处理器**：Starlette 支持拦截和处理 Web 应用中的启动和关闭事件。它们可以有效地用于处理某些初始化和收尾任务，例如在应用启动和关闭时建立和关闭数据库连接。

Starlette 框架拥有构建 Web 应用所需的所有基本功能。它包括路由、模板、静态文件服务、Cookie 和会话支持等。FastAPI 构建在 Starlette 之上。此外，FastAPI 还集成了其他功能，例如依赖注入系统、安全工具、OpenAPI 模式生成等。

### Pydantic

Pydantic 是 FastAPI 用作重要支柱的另一个库。它是一个出色的 Python 数据验证和解析库。FastAPI 使用它来描述 Web 应用的数据部分。它利用 Python 的类型注解特性，在运行时强制执行类型提示。Pydantic 将数据映射到 Python 类。

使用 Pydantic 数据模型可以非常轻松地与关系型数据库 ORM（如 **SQLAlchemy**）和 ODM（如用于 MongoDB 的 **Motor**）进行交互；它能非常高效地处理数据验证方面的工作。

Pydantic 能够验证 Python 的内置类型、用户自定义类型、`typing` 模块中定义的类型（例如 `List` 和 `Dict`），以及涉及 Pydantic 递归模型的复杂数据类型。

我们将在后续章节中更详细地讨论 Pydantic 模型。

### Uvicorn

如前所述，Uvicorn 是一个高性能的异步 Web 服务器。它是根据 `asgiref` 包中定义的 ASGI 规范设计的。该包包含一个用作基础的 `asgiref.server` 类。

为了启用 WebSocket 支持，需要安装标准版本的 Uvicorn。它会引入基于 Cython 的依赖项——`uvloop` 和 `httptools`。`uvloop` 库为 `asyncio` 模块中定义的事件循环提供了更高效的替代方案。而 `httptools` 则用于处理 HTTP 协议。

默认情况下，Uvicorn 服务器会将 TCP 套接字绑定到 **localhost**（127.0.0.1）并监听 8000 端口；如果需要，两者都可以在运行时自定义。

Uvicorn 支持 **HTTP/1.1** 版本。对于 HTTP/2 版本，你需要使用 **Daphne** 或 **Hypercorn** Web 服务器软件。

## FastAPI 的安装

现在我们已经了解了重要的先决条件，是时候介绍 FastAPI Web 应用框架了。FastAPI 是一个基于 Python 现代特性（如类型提示和对异步处理的支持）的 Web 应用框架。与其他 Python Web 框架相比，异步特性使其极其“快速”。

FastAPI 由 **Sebastian Ramirez** 于 2018 年 12 月开发。FastAPI 0.79.0 是当前可用的版本（于 2022 年 7 月发布）。尽管问世时间很短，但它迅速攀升至人气榜，成为最受欢迎的 Web 框架之一。

那么，让我们继续安装 FastAPI（最好在虚拟环境中）。这很简单。只需使用 **PIP** 工具从 PyPI 仓库获取它。确保你使用的是 Python 3.6 或更高版本：

```
pip3 install fastapi
```

由于 FastAPI 构建在两个重要的库 Starlette 和 Pydantic 之上，它们也会与其他一些库一起被安装。

你还需要安装 Uvicorn 包来运行 FastAPI 应用：

```
pip3 install uvicorn[standard]
```

“standard”选项会安装基于 Cython 的依赖项：`uvloop`、`httptools` 和 `websockets`。如果你不打算使用 WebSocket，可以省略此选项。同时还会安装一些额外的支持库。

要获取已安装包的列表，请使用 PIP 工具的 **freeze** 子命令（列表 1-14）。

```
pip3 freeze
anyio==3.6.1
click==8.1.3
colorama==0.4.5
fastapi==0.79.0
h11==0.13.0
httptools==0.4.0
idna==3.3
pydantic==1.9.1
python-dotenv==0.20.0
PyYAML==6.0
sniffio==1.2.0
starlette==0.19.1
typing_extensions==4.3.0
uvicorn==0.18.2
watchfiles==0.16.0
websockets==10.3
列表 1-14
已安装的包
```

*   `anyio` 是一个异步网络和并发库，它在 asyncio 之上实现了结构化并发。
*   `click` 代表**命令行界面创建工具包**。如果你打算使用 **typer** 构建 CLI 而不是 Web API，则需要此包。
*   `colorama` 是一个跨平台库，用于在 Python 终端中渲染彩色文本。
*   `h11` 包由 Uvicorn 服务器内部使用，用于实现 HTTP/1.1 协议。
*   `typing-extensions` 模块充当基于 Python 3.6 的应用程序的反向移植。如果你使用的是较新版本的 Python（3.7+ 版本），则可能不会使用它。
*   `watchfiles` 包是一个简单、现代且高性能的 Python 文件监视和代码重载工具。为了在应用程序已在服务器上运行时自动重载应用代码，需要 `watchfiles` 包。
*   `sniffio` 包用于检测你的代码正在使用哪个异步库。
*   使用 `python-dotenv` 是从 .env 文件加载环境变量的一种便捷方式。

让我们通过使用 FastAPI 编写一个简单的“Hello World”应用来结束本章。将列表 1-15 中的代码保存为新创建的 FastAPI 环境中的 main.py。

```
#main.py
from fastapi import FastAPI
app = FastAPI()
@app.get("/")
async def index():
return {"message": "Hello World"}
列表 1-15
main.py（使用 FastAPI 的 Hello World）
```

无需理解这段代码的工作原理，只需在你的操作系统终端窗口中执行以下命令：

```
uvicorn main:app –reload
```

终端会显示以下日志，有效地告知应用程序正在 localhost 的 8000 端口上提供服务：

```
INFO:     Uvicorn running on http://127.0.0.1:8000 (Press CTRL+C to quit)
INFO:     Started reloader process [28720] using WatchFiles
INFO:     Started server process [28722]
INFO:     Waiting for application startup.
INFO:     Application startup complete.
```

打开浏览器窗口，在地址栏中输入 http://localhost:8000/ 以获取输出，如图 1-8 所示。

![](img/537660_1_En_1_Fig8_HTML.jpg)



一张标题为“localhost:8000”的截图，内容显示：`{"message": "Hello World"}`。

图 1-8

使用 FastAPI 实现 Hello World

你的 FastAPI 应用已成功运行！

## 本章小结

本章为我们学习如何使用 FastAPI 框架构建 API 的旅程拉开了序幕。在本章中，我们学习了 Python 的现代概念（`typing` 和 `asyncio` 模块），这些概念在使用 FastAPI 时至关重要。我们还快速回顾了 REST 架构的原则。在介绍了 FastAPI 的依赖库（即 Starlette、Pydantic 和 Uvicorn）之后，我们实际安装了它，并成功执行了一个 Hello World 应用程序。

在下一章中，我们将详细讨论 FastAPI 应用程序的各个要素，例如路径操作、装饰器和视图。你还将了解交互式 API 文档是如何生成的，以及如何将路径和查询参数传递给视图函数。

# 2. FastAPI 入门

上一章为我们探索 FastAPI Web 框架的强大功能奠定了基础。我们现在已经对 FastAPI 中广泛实现的类型提示和异步处理机制有了足够的了解。它主要是用于开发 Web API 的工具。因此，上一章也对 REST 架构的原则进行了简要讨论。

本章将帮助你迈出构建 API 的第一步。我们还将学习 API 文档和参数。

我们将讨论以下主题：

*   Hello World
*   交互式 API 文档
*   路径参数
*   查询参数
*   参数验证

## Hello World

在上一章的结尾，你看到了一个在浏览器中显示 Hello World 消息的简短 FastAPI 脚本。让我们重新审视该脚本，并详细了解其工作原理。

按照惯例，每当你学习一门新的编程语言或框架时，编写的第一个程序就是显示“Hello World”消息的程序。其目的是验证相应的环境是否已正确安装。它也有助于理解应用程序的基本构建块。

### 创建应用程序对象

首先，我们需要一个可由服务器运行的 ASGI 可调用对象。FastAPI 库本身以 `FastAPI` 类的对象形式提供了该可调用对象。因此，使用以下语句实例化该对象（上一章 main.py 中的前两行；请参考清单 1-15）：

```
from fastapi import FastAPI
app = FastAPI()
```

这个 `app` 对象是 ASGI 服务器和客户端之间的主要交互点，因为它负责将所有传入请求路由到适当的处理程序，并提供适当的响应。

### 路径操作装饰器

在经典的 Web 应用程序中，客户端浏览器请求的 URL 指的是存储在 Web 服务器上作为文件的服务器端脚本。例如，查看 URL [`http://mysite.com/hello.php`](http://mysite.com/hello.php)，服务器运行该脚本文件并将其输出作为响应呈现给客户端。有时，一个或多个参数可能会作为查询字符串附加到 URL，并由脚本处理——例如 [`http://mysite.com/hello.php?name=Rahul&marks=65`](http://mysite.com/hello.php%253Fname%253DRahul%2526marks%253D65)。

现代 Web 应用程序框架使用基于路由的方法来形成 URL，而不是基于文件的 URL。这对用户来说更方便、更容易。应用程序对象将预定义的 URL 模式与某个函数映射起来，该函数的返回值随后成为服务器的响应。

前面显示的 URL 的基于路由的版本变为 [`http://mysite.com/Rahul/65`](http://mysite.com/Rahul/65)。该 URL 有三个不同的部分：协议（例如 http:// 或 https://），后跟 IP 地址或主机名。URL 中主机名之后第一个 / 之后的部分称为路径或端点。

在上一章中，为了获得 Hello World 消息作为结果，我们使用了 URL `http://localhost:8000/`。由于第一个 / 之后没有任何内容，因此它成为路径或端点。

服务器还需要知道客户端用于发送请求的 HTTP 方法（GET、POST、PUT 或 DELETE）。在 FastAPI 中，根据 **OpenAPI** 标准，这些方法被称为操作。因此，GET 操作用于检索资源，POST 操作用于创建新资源，而 PUT 和 DELETE 操作分别用于修改和删除资源。

`FastAPI` 类定义了与前面提到的 HTTP 操作相对应的路径操作方法。它们是 `@app.get()`、`@app.post()`、`@app.put()` 和 `@app.delete()`。这些方法需要一个强制性的路径参数——例如 `@app.get("/")`。前缀 **@** 符号表示它们是装饰器。

Python 中的函数可以接受另一个函数作为参数，就像它可以接受其他数据类型——`int`、`str`、`list` 或另一个类的对象一样。类似地，在一个函数的定义内部，可以包装另一个函数的定义。此外，函数的返回值也可以是一个函数。

装饰器接收另一个函数作为其参数，并通过对其行为进行某些修改来返回该函数。

### 路径操作函数

我们 main.py 代码中的接下来三行如清单 2-1 所示。

```
@app.get("/")
async def index():
return {"message": "Hello World"}
清单 2-1
路径操作函数
```

前面的代码段做了什么？每当应用程序对象发现客户端使用 GET 请求请求了 **“/”** 路径时，就应该调用下面定义的 `index()` 函数。换句话说，URL 路径 **“/”** 与 `index()` 函数（称为路径操作函数）映射。它通常返回一个 `dict` 对象。其 JSON 形式作为响应返回给客户端。

为了方便起见，这里重现了 Hello World 应用程序代码（清单 2-2）。

```
#main.py
from fastapi import FastAPI
app = FastAPI()
@app.get("/")
async def index():
return {"message": "Hello World"}
清单 2-2
Hello World
```



### 启动 Uvicorn

如前所述，在本书中，我们将使用 Uvicorn 服务器来运行 FastAPI 应用程序。它是 Python 的一个 ASGI 实现。你可以通过 Uvicorn 库的命令行界面，或者通过编程方式调用其 `run()` 函数来启动 Uvicorn 服务器。

要从命令行启动服务器，请在操作系统的命令终端中输入以下语句：

```
uvicorn main:app --reload
```

默认情况下，Uvicorn 服务器使用 localhost（相当于 IP 地址 127.0.0.1），并在端口号 8000 上监听传入请求。如果需要，这两个参数都可以更改。

要以编程方式调用服务器，请在代码中导入 `uvicorn`，并以应用程序对象作为参数调用其 `run()` 函数。清单 2-3 中的代码调用了 `run()` 函数。

```
import uvicorn
from fastapi import FastAPI
app = FastAPI()
@app.get("/")
async def index():
return {"message": "Hello World"}
if __name__ == "__main__":
uvicorn.run("main:app", host="127.0.0.1", port=8000, reload=True)
清单 2-3
以编程方式运行 Uvicorn
```

现在，你需要在命令终端中运行上述程序，如下所示：

```
python main.py
```

无论采用哪种方式，清单 2-4 中的日志都表明应用程序正在 localhost 的 8000 端口上运行。

```
INFO:     Uvicorn running on http://127.0.0.1:8000 (Press CTRL+C to quit)
INFO:     Started reloader process [28720] using WatchFiles
INFO:     Started server process [28722]
INFO:     Waiting for application startup.
INFO:     Application startup complete.
清单 2-4
Uvicorn 控制台日志
```

使用浏览器访问 URL http://localhost:8000/。一个针对 **“/”** 路径的 GET 请求被发送到服务器。映射到此 URL 端点的 `index()` 函数被执行。其返回值“Hello World”消息作为响应被发送回来（图 2-1）。

![](img/537660_1_En_2_Fig1_HTML.jpg)

屏幕显示 Web 浏览器的本地主机 8000，其中文本显示消息“hello world”。

图 2-1

浏览器中的 Hello World 消息

### 外部可见服务器

由于 host 参数设置为 localhost（这也是其默认值），因此只能从运行该应用程序的同一台机器上访问该应用程序。要使其对其他设备可用，我们需要执行以下步骤：

在命令行中将 host 参数设置为 0.0.0.0：

```
uvicorn main:app --host 0.0.0.0 –reload
```

或者在 main.py 代码中调用 `run()` 函数时，将 host 参数设置为此值（清单 2-5）。

```
import uvicorn
from fastapi import FastAPI
app = FastAPI()
@app.get("/")
async def index():
return {"message": "Hello World"}
if __name__ == "__main__":
uvicorn.run("main:app", host="0.0.0.0", port=8000, reload=True)
清单 2-5
外部可见服务器
```

现在，同一网络上的任何其他设备都可以访问该应用程序。但是，要访问它，首先需要找到运行该应用程序的机器的 IP 地址。在 Windows 操作系统上，可以通过在终端中运行 **ipconfig** 命令来找到它。

```
Wireless LAN adapter Wi-Fi:
Connection-specific DNS Suffix  . : ib-wrb304n.setup.in
Link-local IPv6 Address . . . . . : fe80::dd10:6074:1eb3:a43a%77
IPv4 Address. . . . . . . . . . . : 192.168.1.211
Subnet Mask . . . . . . . . . . . : 255.255.255.0
Default Gateway . . . . . . . . . : 192.168.1.1
```

在同一网络上的任何其他设备上打开浏览器，并输入前面以粗体显示的 IP 地址（保持端口为 8000，因为它没有更改）。要使用的 URL 是 `http://192.168.1.211:8000`。浏览器会显示与之前相同的 Hello World 消息。

## 交互式 API 文档

FastAPI 的突出特性之一是其自动生成交互式 API 文档的能力。Swagger UI 工具与 FastAPI 无缝集成。它提供了一个用户友好的 Web 界面，用于可视化文档和探索端点。

FastAPI 的设计遵循用于 API 创建以及路径操作、参数等声明的 OpenAPI 规范（**OAS**）。它还会使用 JSON Schema 自动生成数据模型的文档。JSON Schema 定义了一种名为 **“application/schema+json”** 的基于 JSON 的媒体类型。它是一种用于描述 JSON 数据结构的格式。它规定了 JSON 文档应该是什么样子，如何从中提取信息，以及如何与之交互。

Swagger 是一套 API 开发工具，其中 **Swagger UI** 是其中的一部分。它是一个带有 Web 界面的 REST API 开发工具。Swagger 规范现在是 Linux 基金会的一部分，并已更名为 OpenAPI。有许多此类符合 OpenAPI 的工具。默认情况下，FastAPI 包含对 Swagger UI 和 **Redoc** 的支持（图 2-2）。

![](img/537660_1_En_2_Fig2_HTML.jpg)

Swagger 和 Redoc 的徽标。

图 2-2

API 文档工具



### Swagger UI

Swagger UI 的网页界面借助 HTML、JavaScript 和 CSS 资源构建，能够根据 API 代码自动生成交互式文档。此处，我们将它与基于 FastAPI 编写的 REST API 结合使用。

为了理解 Swagger UI 文档的工作原理，我们先在 Hello World 示例中再添加一个路径操作。将 main.py 更新为清单 2-6 所示的代码。

```
from fastapi import FastAPI
app = FastAPI()
@app.get("/")
async def index():
return {"message": "Hello World"}
@app.get("/{name}/{id}")
async def user(name:str, id:int):
return {"name":name, "id":id}
清单 2-6
带参数的路径操作
```

第二个路径操作装饰器 `@app.get()` 的字符串路径参数包含两个用花括号括起来的标识符。这些被称为路径参数。它们会被传递给其下方的操作函数。我们将在下一节中进一步了解路径参数。现在，启动 Uvicorn 服务器（使用与之前相同的命令）后，访问 URL http://localhost:8000/docs。

这将启动 Swagger UI 工具，并根据应用程序代码为路径操作生成文档。图 2-3 展示了每个装饰器的操作、路径以及映射的函数。

![](img/537660_1_En_2_Fig3_HTML.jpg)

屏幕显示 Swagger UI，FastAPI 默认在下拉菜单中显示 Get index 和 Get name, id, and user。

图 2-3

Swagger UI

在这两个操作中，点击右侧的箭头展开与 `index()` 函数对应的第一个操作。它会显示一个 **Try it out** 按钮（参见图 2-4），并显示该函数是否定义了任何参数。由于没有定义参数，因此参数列表为空。

![](img/537660_1_En_2_Fig4_HTML.jpg)

截图显示 Swagger UI，FastAPI 默认在下拉菜单中显示 Get index。参数下方没有参数。Try it out 按钮在右侧。

图 2-4

无参数的操作函数

点击 **Try it out** 按钮。如果有任何参数，你需要提供它们的值（在下一节中，我们将了解如何传递路径参数）。窗口中会出现一个标题为 **Execute** 的按钮（图 2-5）。

![](img/537660_1_En_2_Fig5_HTML.jpg)

Swagger UI 截图，FastAPI 默认在下拉菜单中显示 Get index 和 Get name, id, and user。底部是 Execute 按钮。

图 2-5

测试函数

当你点击 **Execute** 按钮时，Swagger UI 会生成请求和响应对象的文档，如图 2-6 所示。

![](img/537660_1_En_2_Fig6_HTML.jpg)

截图显示了代码的响应、curl、请求 URL http://localhost:8000/ 以及下方列出的带有代码详情的服务器响应。

图 2-6

服务器响应

它显示了该操作的 **Curl** 表示形式。此处没有传递任何参数。因此，请求 URL 中看不到任何参数。如果路径操作确实有参数，它们将反映在 URL 的构成以及 Curl 命令中。

Swagger 还会构建响应体、响应中包含的标头以及状态码。

接下来，展开映射到另一个路径操作的 `user()` 函数。此路径操作函数被定义为从 URL 路径接收两个参数。这些参数会列在浏览器窗口中，如图 2-7 所示。输入它们的值，然后点击 Execute 按钮。

![](img/537660_1_En_2_Fig7_HTML.jpg)

Swagger UI 网页截图，FastAPI 默认在下拉菜单中显示 Get name, id, and user。Name 为 Andy，ID 为 1。底部是 Execute 按钮。

图 2-7

带参数的函数的 API 文档

参数值会被附加到路径的固定部分，如图 2-8 所示。

![](img/537660_1_En_2_Fig8_HTML.jpg)

屏幕显示 curl 请求 URL：http://localhost:8000/andy/1，以及服务器响应代码、标头和包含 name 和 ID 的响应体。响应表明请求成功。

图 2-8

显示参数值的服务器响应

服务器的 JSON 响应也在响应体中包含了参数值。

### Redoc

**Redoc** 是 **Redocly** 提供的另一个开源工具，它根据 OpenAPI 定义生成 API 文档。它具有响应式设计，包含搜索栏、导航菜单、文档以及请求和响应的示例。

输入 URL http://localhost:8000/redoc（启动 Uvicorn 服务器后）以显示 Redoc 文档（参见图 2-9）。我们的代码中有两个路径操作和函数。它们与页面顶部的搜索栏一起显示。

![](img/537660_1_En_2_Fig9_HTML.jpg)

FastAPI ReDoc 截图，包含 Get index 和 Get user，并带有一个搜索栏。

图 2-9

显示路径操作列表的 Redoc 文档

点击 User 函数以进一步探索此函数的参数及其响应（图 2-10）。

![](img/537660_1_En_2_Fig10_HTML.jpg)

屏幕显示 FastAPI ReDoc 文档，其中包含必需的 User 路径参数 name 和 ID。可用的响应包括成功的 200 响应和 422 验证错误。

图 2-10

Redoc 文档中的参数

### JSON Schema

Swagger 和 Redoc 工具实际上翻译了 API 代码的 JSON 表示形式。它们使用特定的 JavaScript 和 CSS 代码来优雅地表示 API 模式所在的原始 JSON 格式。这种表示形式使用 **“application/schema+json”** 媒体类型。如果你想了解原始 OpenAPI 模式的外观，请在浏览器中使用 URL http://localhost:8000/openapi.json。它会显示清单 2-7 中的 JSON 数据。

```
{
"openapi": "3.0.2",
"info": {
"title": "FastAPI",
"version": "0.1.0"
},
"paths": {
"/": {
"get": {
"summary": "Index",
"operationId": "index__get",
"responses": {
"200": {
"description": "Successful Response",
"content": {
"application/json": {
"schema": {}
}
}
}
}
}
}
}
}
清单 2-7
JSON Schema
```

有许多可用的 API 生成工具，类似于 Swagger 和 Redoc。你可以轻松配置 FastAPI 以使用这些工具中的任何一个。然而，这是一个稍微高级的操作，超出了本书的范围。



## 路径参数

在 HTTP 术语中，路径指的是 URL 中位于服务器名称或（**IP 地址:端口**）组合之后的部分。该路径可以是固定部分和可变部分的混合。通常，固定部分指服务器上可用的资源集合，而可变部分（可能包含一个或多个值）用于从该集合中定位或检索特定资源。

考虑请求 URL [`http://mysite.com/employee/Rahul/20`](http://mysite.com/employee/Rahul/20)。其意图是检索名为 Rahul、年龄为 20 的员工的详细信息。这里的 **/employee** 是固定部分，而后面是由两个值组成的可变部分。显然，这些值在每次请求时都可能发生变化。FastAPI 如何识别路径中的可变参数并将其传递给操作函数呢？

如前所述，FastAPI 应用对象充当路由器，将来自客户端的传入请求导向适当的处理函数。它会检查请求 URL 是否与操作装饰器中声明的模式匹配。一旦识别出装饰器，就会执行其映射的操作函数，并将响应返回给客户端。

如果操作装饰器的路径字符串预期包含一个或多个可变值，则每个可变值都有一个占位符。该占位符是放在花括号内的有效 Python 标识符。

在图 2-11 中，对于所考虑的请求 URL – [`http://mysite.com/employee/Rahul/20`](http://mysite.com/employee/Rahul/20) – 装饰器的路径字符串参数必须是 **/employee/{name}/{age}**。每当客户端 URL 与此模式匹配时，数据部分就会被解析为相应的变量，并作为路径参数传递给装饰器下方的操作函数，如图 2-11 所示。

![](img/537660_1_En_2_Fig11_HTML.jpg)

一段代码片段显示：客户端 URL `http://mysite.com/employee/Rahul/20`、装饰器和响应。

图 2-11

解析路径参数

### 使用类型提示

默认情况下，Python 会将 URL 中的变量数据解析为字符串类型的路径参数。当然，你可以使用类型注解功能来声明路径参数的类型。前面例子中的 `get_employee()` 协程在清单 2-8 中被重写。

```
from fastapi import FastAPI
app = FastAPI()
@app.get("/employee/{name}/{age}")
async def user(name:str, age:int):
return {"name":name, "age":age}
清单 2-8
带类型提示的参数
```

该操作函数的 Swagger 文档（图 2-12）显示了两个路径参数 name 和 age，其类型分别为 `str` 和 `int`。

![](img/537660_1_En_2_Fig12_HTML.jpg)

一个显示带有参数 name 和 age 的 GET 方法的截图。右上角有“Try it out”按钮。每个参数都有其描述。

图 2-12

显示类型提示的 Swagger 文档

### 类型解析

由于参数使用了类型提示定义，因此从 URL 中获取的值会尽可能被解析为建议的类型。例如，在前面的例子中，URL 末尾的 20 会作为整数参数传递给 `get_employee()` 函数。但是，如果在浏览器地址栏中输入 URL `http://localhost:8000/employee/Rahul/Kumar`，你将得到清单 2-9 所示的响应。

```
{
"detail": [
{
"loc": [
"path",
"age"
],
"msg": "value is not a valid integer",
"type": "type_error.integer"
}
]
}
清单 2-9
包含转换错误信息的 JSON 响应
```

显然，此响应中的错误是因为第二个参数不是整数，这与操作函数定义中的声明不符。

## 查询参数

如果路径装饰器下方的某个操作函数（也称为视图函数）除了 URL 模式中的占位符之外，还包含一些参数，FastAPI 会将这些参数视为查询参数。

为了理解这一点，让我们重写前面例子中的 `@app.get()` 装饰器，如清单 2-10 所示。

```
from fastapi import FastAPI
app = FastAPI()
@app.get("/employee/{name}")
async def get_employee(name:str, age:int):
return {"name":name, "age":age}
清单 2-10
包含路径和查询参数的函数
```

装饰器将 **/employee** 之后的值解析为名为 name 的路径参数。然而，其映射的函数声明了另一个参数——`age`。路由器如何接收这个参数的值呢？

探索 `get_employee()` 函数的 Swagger 文档。请看图 2-13。

![](img/537660_1_En_2_Fig13_HTML.jpg)

一个截图显示带有参数 name（值为 Rahul）和 age（值为 20）的 GET 方法。底部有执行按钮，顶部有取消按钮。

图 2-13

必需参数

在参数列表中，name 仍然是路径参数，而 age 被识别为查询参数（注意两个参数都被标记为**必需**）。点击 Execute 按钮。图 2-14 显示了自动生成的请求 URL。

![](img/537660_1_En_2_Fig14_HTML.jpg)

一个屏幕显示 curl 请求 URL：`http://localhost:8000/employee/rahul?age=20`，以及服务器的响应代码、标头和包含 name 和 age 的响应体。该响应表示请求成功。

图 2-14

包含查询字符串的 URL

URL `http://localhost:8000/employee/Rahul?age=20` 显示查询字符串附加在路径参数前面的 **?** 符号之后。如果有多个查询参数，则参数=值对之间用 **&** 符号连接。



### 可选参数

路径参数始终是必需的（请求 URL 必须为 URL 模式中的每个标识符包含一个值），而查询参数可以声明为具有默认值，也可以设置为可选。在清单 2-11 中，查询参数`age`有一个默认值。

```
@app.get("/employee/{name}")
async def get_employee(name:str, age:int=20):
return {"name":name, "age":age}
清单 2-11
带默认值的参数
```

该函数的 Swagger 文档（图 2-15）反映了`age`参数上方的“必需”标记已被移除，其默认值为 20（当然，如果需要，你可以分配任何其他值）。

![](img/537660_1_En_2_Fig15_HTML.jpg)

截图显示，获取员工参数为`name`和`age`。`age`的默认值为 20。“试一试”按钮位于右上角。

图 2-15
带默认值的查询参数

因此，即使请求 URL 中没有给出查询字符串（如`http://localhost:8000/employee/Rahul`），FastAPI 也会在内部追加查询参数，并且响应会发送其默认值：

```
{
"name": "Rahul",
"age": 20
}
```

为了让客户端选择是否给任何查询参数赋值，请使用`typing`模块中的`Optional`类型，并将其默认值设置为`None`。在清单 2-12 中，`age`是一个可选参数。

```
From typing import Optional
@app.get("/employee/{name}")
async def get_employee(name:str, age:Optional[int]=None):
return {"name":name, "age":age}
清单 2-12
可选参数
```

在这种情况下，不带查询字符串的 URL（`http://localhost:8000/employee/Rahul`）是完全可接受的，并且响应会显示可选参数的`null`值：

```
{
"name": "Rahul",
"age": null
}
```

### 参数顺序

因此，我们现在可以说，URL 的路径或端点由一个固定部分、一个或多个路径参数组成，后面跟着一个可能包含一个或多个查询参数的查询字符串。虽然查询字符串出现在路径的最后，但路径参数可以穿插在两个固定部分之间。请看图 2-16，它展示了 URL 的各个部分。

![](img/537660_1_En_2_Fig16_HTML.jpg)

一个 URL 显示为`http://localhost:8000/employee/Rahul/branch/101?brname=Mumbai&age=20`。它被标记为固定部分和路径参数（直到`branch`），其余部分为查询字符串。

图 2-16
参数顺序

尽管在 URL 中路径参数位于查询参数之前，但在操作函数的定义中声明它们时，不必遵循此顺序。在清单 2-13 的代码中，参数声明相当随意。

```
from typing import Optional
@app.get("/employee/{name}/branch/{branch_id}")
async def get_employee(name:str, brname:str, branch_id:int,
age:Optional[int]=None):
employee={'name':name, 'Branch':brname,
'Branch ID':branch_id, 'age':age}
return employee
清单 2-13
参数顺序
```

API 文档（图 2-17）也强调了操作函数中参数声明的顺序不必与 URL 路径中的顺序相同。

![](img/537660_1_En_2_Fig17_HTML.jpg)

截图显示`name`、`branch_id`、`brname`和`age`。每个参数都有一个文本框。`name`：Rahul。`branch_id`：101。`Branch name`：Mumbai。`age`：20。底部有“执行”和“清除”按钮。底部还有响应`curl`和 URL。

图 2-17
声明顺序不重要

我们看到，无论`get_employee()`函数中参数的声明顺序如何，URL 都显示查询字符串跟在路径参数之后。

## 参数验证

URL 的路径和查询参数组件是用户输入。因此，在将它们转发到操作函数之前，确保它们的值满足某些预定义标准非常重要，这样服务器就不会抛出不必要的异常。

在本章迄今为止使用的所有代码示例中，路径和查询参数都被声明为标准 Python 类型——我们使用了`int`和`str`，但我们也可以使用`float`和`bool`。然而，FastAPI 操作函数可以将路径或查询参数分别作为`Path`或`Query`类的对象。这两个类都在`fastapi`模块中可用。使用`Path`或`Query`实例作为参数的好处是可以应用一个或多个验证约束，并且可以包含一些额外的元数据，从而使文档更有意义。

`Path`和`Query`对象可以通过向相应的构造函数传递某些参数来实例化。它们的第一个参数是默认值——通常设置为`None`。其余参数都是可选的关键字参数。它们包括数值约束、字符串参数的最大和最小长度，以及路径参数的元数据，用于指定标题、描述、别名等。

### 验证字符串参数

对于字符串类型的路径或查询参数，你可以应用`min_length`和/或`max_length`约束，以确保其字符长度在所需范围内。

让我们修改`get_employee()`函数（来自前面的示例），并对`name`和`brname`参数应用长度验证标准。清单 2-14 给出了修改后的定义。

```
from fastapi import FastAPI, Path, Query
from typing import Optional
app = FastAPI()
@app.get("/employee/{name}/branch/{branch_id}")
async def get_employee(branch_id:int,name:str=Path(None, min_length=10), brname:str=Query(None, min_length=5, max_length=10), age:Optional[int]=None):
employee={'name':name, 'Branch':brname, 'Branch ID':branch_id, 'age':age}
return employee
清单 2-14
长度验证
```

参数的顺序已更改，因为 Python 函数要求非默认参数在具有默认值的参数之前声明。应用的验证检查意味着`name`（路径参数）不应少于 10 个字符，并且`brname`（查询参数）的长度应在 5 到 10 个字符之间。图 2-18 显示了此函数的 Swagger 文档。它突出显示了这些标准。

![](img/537660_1_En_2_Fig18_HTML.jpg)

截图显示获取员工参数：`name`、`branch_id`、`name`、`brname`和`age`。“试一试”按钮位于右上角。每个参数都有一个用于描述的文本框。

图 2-18
API 文档中的验证标准

如果验证失败，预计服务器会返回错误响应，例如 URL `http://localhost:8000/employee/John/branch/101?brname=Secunderabad&age=21`。`name`少于 10 个字符，并且分支名称的字符数不在所需的 5 到 10 之间。清单 2-15 显示了验证失败的错误响应。

```
{
"detail": [
{
"loc": [
"path",
"name"
],
"msg": "ensure this value has at least 10 characters",
"type": "value_error.any_str.min_length",
"ctx": {
"limit_value": 10
}
},
{
"loc": [
"query",
"brname"
],
"msg": "ensure this value has at most 10 characters",
"type": "value_error.any_str.max_length",
"ctx": {
"limit_value": 10
}
}
]
}
清单 2-15
长度验证失败
```



### 使用正则表达式进行验证

正则表达式（或称为**正则**）是一系列字符，用于定义搜索模式。字符串搜索算法会使用这些模式对字符串执行“查找”或“查找并替换”操作，或用于输入验证。Python 标准库中集成的 **re** 模块实现了正则表达式的功能。

FastAPI 中的 `Path()` 和 `Query()` 函数允许定义一个正则表达式参数用于验证，以便根据指定的搜索模式检查路径/查询参数的字符串值。

让我们在 `Path()` 函数中加入正则表达式参数，将 name 的值限制为以 J 开头或以 h 结尾（例如 **John**、**Javed** 或 **Prakash**）。修改后的 `get_employee()` 操作函数定义如代码清单 2-16 所示。

```
@app.get("/employee/{name}/branch/{branch_id}")
async def get_employee(branch_id:int, brname:str, age:int,
name:str=Path(None, regex="^[J]|[h]$")):
employee={'name':name, 'Branch':brname, 'Branch ID':branch_id, 'age':age}
return employee
代码清单 2-16
使用正则表达式进行路径验证
```

启动应用程序后，打开浏览器并输入 URL：http://localhost:8000/employee/Amar/branch/101?brname=London&age=21。由于 name 既不以 **J** 开头，也不以 **h** 结尾，您将收到如代码清单 2-17 所示的错误响应。

```
{
"detail": [
{
"loc": [
"path",
"name"
],
"msg": "string does not match regex \"^[J]|[h]$\"",
"type": "value_error.str.regex",
"ctx": {
"pattern": "^[J]|[h]$"
}
}
]
}
代码清单 2-17
正则表达式验证失败的响应
```

### 验证数值参数

验证检查同样可以应用于具有数值的路径/查询参数。

可以在 `Path()` 或 `Query()` 构造函数中指定以下类型的验证标准：

*   **gt**：大于 (Greater than)
*   **ge**：大于或等于 (Greater than or equal)
*   **lt**：小于 (Less than)
*   **le**：小于或等于 (Less than or equal)

让我们将 `branch_id` 的值限制在 1 到 100 之间。同样，员工的年龄要求限制在 21 到 60 岁之间。`get_employee()` 函数需要修改，如代码清单 2-18 所示。

```
from fastapi import FastAPI, Path, Query
app = FastAPI()
@app.get("/employee/{name}/branch/{branch_id}")
async def get_employee(name:str, brname:str,
branch_id:int=Path(1, gt=0, le=100),
age:int=Query(None, ge=20, lt=61)):
employee={'name':name, 'Branch':brname, 'Branch ID':branch_id, 'age':age}
return employee
代码清单 2-18
数值范围验证
```

为了测试验证是否正确应用，请使用 URL：localhost:8000/employee/Rahul/branch/101?brname=Mumbai&age=15。在代码清单 2-19 中，服务器的响应清楚地表明两个数值参数均未满足条件。

```
{
"detail": [
{
"loc": [
"path",
"branch_id"
],
"msg": "ensure this value is less than or equal to 100",
"type": "value_error.number.not_le",
"ctx": {
"limit_value": 100
}
},
{
"loc": [
"query",
"age"
],
"msg": "ensure this value is greater than or equal to 20",
"type": "value_error.number.not_ge",
"ctx": {
"limit_value": 20
}
}
]
}
代码清单 2-19
数值验证失败的响应
```

### 添加元数据

`Path()` 和 `Query()` 构造函数的元数据相关属性允许为 API 文档添加某些描述性功能。这些属性对验证过程没有任何影响。它们只是为参数添加一些额外的细节——例如标题、描述等。

您可以为参数添加合适的 `title` 和一些解释性文本作为 `description`。如果装饰器中提到的端点占位符标识符与函数中的形式参数不同，则可以使用别名属性。在代码清单 2-20 的示例中，作为路径参数的 name 使用这些元数据属性进行了自定义。

```
from fastapi import FastAPI, Path, Query
app = FastAPI()
@app.get("/employee/{EmpName}/branch/{branch_id}")
async def get_employee(branch_id:int, brname:str,
name:str=Path(None,
title='Name of Employee',
description='Length not more than 10 chars',
alias='EmpName',max_length=10),
age:int=Query(None,include_in_schema=False)):
employee={'name':name, 'Branch':brname, 'Branch ID':branch_id, 'age':age}
return employee
代码清单 2-20
参数元数据
```

`@app.get()` 装饰器中的 URL 模式使用 `EmpName` 作为占位符来解析请求 URL 中的值。为了与之匹配，`name` 参数被赋予了一个别名。

这些元数据属性会显示在 Swagger 文档中，如图 2-19 所示。

![](img/537660_1_En_2_Fig19_HTML.jpg)

一张截图显示了获取员工参数：分支 ID、员工姓名和 b r 名称。右上角是“试用”按钮。每个参数都有描述文本。员工姓名提到长度不超过 10 个字符。

图 2-19
Swagger 文档中的元数据

请注意，我们将 age（查询参数）的 `include_in_schema` 属性设置为 False。因此，它不会出现在该函数的文档中。

## 本章小结

本章帮助您迈出了学习使用 FastAPI 构建 Web 应用的第一步。我们学习了它的基本构建模块。本章还让您熟悉了 API 文档工具——**Swagger** 和 **Redoc**。

在本章中，通过有用的示例和 Swagger 工具，详细解释了路径和查询参数的概念。最后，我们探讨了执行参数验证的条款。

在下一章中，我们将讨论另一个概念，即通过使用 **Pydantic** 模型将参数包含在客户端请求体中。

# 3. 请求体

在上一章中，您学习了 FastAPI 如何处理客户端 GET 请求 URL 中包含的路径和查询参数。在本章中，您将了解如何将所需数据作为客户端 HTTP 请求的请求体部分包含进来。

我们将涵盖本章中的以下主题：

*   POST 方法
*   请求体参数
*   使用 Pydantic 的数据模型
*   模型配置
*   Pydantic 字段
*   验证
*   嵌套模型



## POST 方法

网页浏览器软件只能通过 GET 方法发送请求。我们知道，GET 请求用于检索 HTTP 服务器上的一个或多个资源。请求 URL 中的路径和/或查询参数充当过滤器，用于获取特定资源的数据。

使用 GET 方法通过 HTTP 进行客户端-服务器交互存在某些缺点。首先，它不太安全，因为 URL 及其参数数据会显示在浏览器的地址栏中。其次，通过 GET 请求可以发送到服务器的数据量是有限制的（而且这个限制也不大——只有几千字节！）。此外，要发送的数据必须仅能用 ASCII 字符表示。这意味着任何二进制数据（如图像）都不能成为 GET 请求的一部分。

为了发送在服务器上创建新资源的请求，HTTP 协议要求使用 **POST** 方法。新资源所需的数据被打包在 POST 请求的正文中。这有两个目的。正文部分不会显示在浏览器的地址栏中；因此，这是一种更安全的方法。其次，没有大小限制，并且原始二进制数据也可以成为 HTTP 请求正文的一部分。

由于无法直接使用网页浏览器发起 POST 请求，我们必须寻找其他方法。我们可以使用 HTTP 客户端，例如 **Curl** 命令行工具来发送 POST 请求。清单 3-1 展示了一个典型的 Curl POST 命令示例。

```
curl -i -H "Content-Type: application/json" -X POST -d "{\"prodId\":\"1\",\"prodName\":\"Ceiling Fan\", \"price\":\"2000\", \"stock\":\"50\" }"  http://localhost:8000/product
清单 3-1
用于 POST 方法的 Curl 命令
```

请注意，我们需要使用 **-X** 选项显式设置 POST 方法（请记住，默认的 HTTP 方法是 GET）。**-d** 选项后面跟着 JSON 格式的参数及其值。这些数据填充了 HTTP 请求的正文。

我们也可以使用某些基于 Web 的工具，例如 **Postman** 应用或 **Swagger UI** 来实现此目的，或者制作一个 HTML 表单，通过 POST 方法提交数据来发送请求。

我们现在已经相当熟悉 Swagger UI 了。在本章中，我们将继续使用它来理解 FastAPI 如何处理 HTTP 正文中的数据。在后续章节中，我们将处理 HTML 表单数据。

## 正文参数

在 FastAPI 应用中，POST 请求由 `@app.post()` 装饰器处理。如前所述，路径操作装饰器需要一个强制性的路径字符串参数。（如果 URL 包含任何路径参数，它们的占位符标识符可能会出现在路径字符串中，正如我们在前一章所学到的。）

ASGI 服务器将请求的上下文数据传递给在 `@app.post()` 装饰器下方定义的协程函数（我们称之为操作函数）。它包含请求对象和正文数据。

正文数据的每个参数值都会传递给操作函数定义中声明的相应 **Body** 参数。Body 参数是 FastAPI 中 `Body` 类的一个对象（类似于 `Path` 和 `Query` 类）。

为了处理前面提到的 Curl 命令发起的 POST 请求，让我们在 POST 装饰器下定义 `addnew()` 操作函数（清单 3-2）。

```
from fastapi import FastAPI, Body, Request
app = FastAPI()
@app.post("/product")
async def addnew(request: Request, prodId:int = Body(), prodName:str = Body(), price:float=Body(), stock:int = Body()):
product={'Product ID':prodId, 'product name':prodName,
'Price':price, 'Stock':stock}
return product
清单 3-2
POST 操作函数
```

`addnew()` 函数使用 Body 参数定义——`prodId`、`prodName`、`price` 和 `stock`。它们实际上是 `Body` 类的对象。`Body` 类构造函数的所有参数都是可选的。

运行上述 FastAPI 代码并在 localhost 上启动 Uvicorn 服务器。然后打开一个命令终端并发出前面提到的 POST Curl 命令。如清单 3-3 所示，终端返回了 `addnew()` 函数的 JSON 响应以及 HTTP 头部。

```
HTTP/1.1 200 OK
date: Fri, 26 Aug 2022 17:38:00 GMT
server: uvicorn
content-length: 71
content-type: application/json
{"Product ID":1,"product name":"Ceiling Fan","Price":2000.0,"Stock":50}
清单 3-3
POST 方法的 JSON 响应
```

Swagger UI 比 Curl 工具更方便使用，尤其是在测试 FastAPI 应用路由的响应时（图 3-1）。因此，在服务器运行时，使用网页浏览器访问 http://localhost:8000/docs 链接。

![](img/537660_1_En_3_Fig1_HTML.jpg)

没有参数和请求体的 POST 代码片段包含一个键值对列表：产品 ID、产品名称、价格和库存。

图 3-1
Swagger UI 中的正文参数

由于 `addnew()` 函数的定义中没有路径或查询参数，因此参数列表为空。但是，它下方的请求体部分确实显示了正文参数。为它们分配我们在 Curl 示例中使用的值，并检查服务器的响应。Curl 命令的构造、头部和服务器的响应与使用 Curl 命令时完全相同。

`Body` 类构造函数的参数与我们用于 `Path` 和 `Query` 构造函数的参数类似。在上一章中，我们使用了数字和字符串验证标准以及元数据参数。它们也可以与 Body 参数一起使用。

## 使用 Pydantic 的数据模型

当一个函数定义有很多参数时，在调用时传递这么多参数会变得非常笨拙。在上一节中，我们使用四个 Body 参数（`prodID`、`prodName`、`price` 和 `stock`）定义了 `addnew()` 函数。在其他场景中，参数可能会更多。

一种解决方法是声明一个类（例如 **Product**），该类具有与之前相同的属性，并将其对象用作参数。然而，这又带来了另一个问题：在函数内部处理参数值之前，需要验证参数值。

**Pydantic** 库正是为了解决这个问题。正如我们在第一章中提到的，Pydantic 是一个数据建模、验证和解析库。FastAPI 广泛使用 Pydantic，例如声明用于填充 HTTP 请求体的数据模型，以及在数据库（包括 SQL 和 NoSQL 类型）上高效执行 **CRUD** 操作。



### dataclasses 模块

Pydantic 库的核心功能源于 `BaseModel` 类。从某种程度上说，它类似于 Python 标准库自 3.7 版本起引入的 `dataclasses` 库。

当一个 Python 类的对象被 `@dataclass` 装饰器修饰后，它便成为了一个数据容器。该装饰器会自动为用户类生成 `__init__()` 构造函数，并插入 `__repr__()` 方法用于对象的字符串表示。

被 `@dataclass` 修饰的 `Product` 类声明如代码清单 3-4 所示。由于自动生成了构造函数和字符串表示方法，我们可以直接声明对象。

```
from dataclasses import dataclass
@dataclass
class Product:
prodId:int
prodName:str
price:float
stock:int
p1=Product(1, "Ceiling Fan", 2000, 50)
print (p1)
代码清单 3-4
dataclass 装饰器
```

`@dataclass` 装饰器还会生成诸如 `__eq__()` 之类的魔术方法以实现布尔运算符，并通过 `asdict()` 和 `astuple()` 方法提供类属性的字典和元组表示。

然而，`dataclasses` 模块不具备数据验证机制。因此，无法在运行时对对象数据强制实施模式约束。

这正是 Pydantic 的 `BaseModel` 类发挥作用的地方。

### BaseModel

Pydantic 库功能的核心是 `BaseModel` 类。一个以 `BaseModel` 为父类的类，其作用与 `dataclass` 一样，可作为数据容器。此外，我们还可以对类的属性应用某些自定义的验证标准。

代码清单 3-5 展示了 `BaseModel` 的基本用法。让我们基于 `BaseModel` 声明 `Product` 模型。

```
from pydantic import BaseModel
class Product(BaseModel):
prodId:int
prodName:str
price:float
stock:int
代码清单 3-5
Product 模型
```

该类从 `BaseModel` 继承了 `schema_json()` 方法，该方法可以渲染其 JSON 表示，如代码清单 3-6 所示。

```
{
"title": "Product",
"type": "object",
"properties": {
"prodId": {
"title": "Prodid",
"type": "integer"
},
"prodName": {
"title": "Prodname",
"type": "string"
},
"price": {
"title": "Price",
"type": "number"
},
"stock": {
"title": "Stock",
"type": "integer"
}
},
"required": [
"prodId",
"prodName",
"price",
"stock"
]
}
代码清单 3-6
Product 模式
```

在探索 Pydantic 的验证功能之前，我们先看看它如何影响 FastAPI 代码。

### Pydantic 模型作为参数

让我们在 FastAPI 代码的 `addnew()` 操作函数中声明一个 `Product` 类型的参数。请查看代码清单 3-7 中的脚本。

```
from fastapi import FastAPI
from pydantic import BaseModel
class Product(BaseModel):
prodId:int
prodName:str
price:float
stock:int
app = FastAPI()
@app.post("/product/")
async def addnew(product:Product):
return product
代码清单 3-7
使用 Pydantic 模型作为参数
```

一旦 FastAPI 发现操作函数有一个 Pydantic 模型参数，请求体就会被模型类中的属性填充——在我们的例子中，就是 `Product` 类。类的规范也有助于 Swagger UI 生成 Product 模式。图 3-2 展示了文档的模式部分。

![](img/537660_1_En_3_Fig2_HTML.jpg)

模式 HTTP 验证错误的片段包含产品 ID、产品名称、价格和库存的键值对数据类型列表。

图 3-2

Swagger 中的 Product 模式

通常，POST 方法用于在集合中添加新资源。因此，让我们像代码清单 3-8 那样，维护一个包含所有 `Product` 对象的列表（`productlist`）。每次执行 POST 操作时，该对象都会被追加到列表中。相应地，我们需要修改 `addnew()` 操作函数的定义。

```
productlist=[]
@app.post("/product/")
async def addnew(product:Product):
productlist.append(product)
return productlist
代码清单 3-8
POST 操作函数
```

使用 Swagger UI 的 Web 界面添加几个 Product 对象，并检查服务器的响应，结果如图 3-3 所示。

![](img/537660_1_En_3_Fig3_HTML.jpg)

带有请求体的代码片段包含产品 ID、产品名称、价格和库存的键值对项目列表。响应详情和标头位于底部。

图 3-3

使用 Pydantic 模型的服务器响应

一旦模型被传递，其属性就可以在操作函数内部被访问和修改。在这里，我们希望对价格大于 5000 的商品征收 10% 的税。代码清单 3-9 展示了 `addnew()` 函数如何修改价格属性。

```
@app.post("/product/")
async def addnew(product:Product):
dct=product.dict()
price=dct['price']
if price>5000:
dct['price']=price+price*0.1
product.price=dct['price']
productlist.append(product)
return productlist
代码清单 3-9
函数内的模型属性
```

## 模型配置

`BaseModel` 的 `Config` 属性有助于控制模型的行为。它实际上是 `BaseConfig` 类的一个对象。此配置功能有多种用途。例如，`max_anystr_length` 决定了模型字符串属性的最大长度。你还可以指定是否希望字符串始终以大写或小写形式出现。如果需要，可以将 `anystr_upper` 和/或 `anystr_lower` 设置为 `True`。

一个很酷的 `Config` 设置是包含一个 `schema_extra` 属性（代码清单 3-10）。其值是一个字典对象，提供了模型对象的一个有效示例。这作为模型 JSON 模式文档中的附加信息。

在 `Config` 中定义了 `schema_extra` 的 `Product` 模型在代码清单 3-10 中被重写。

```
from pydantic import BaseModel
class Product(BaseModel):
prodId:int
prodName:str
price:float
stock:int
class Config:
schema_extra = {
"example": {
"prodId": 1,
"prodName": "Ceiling Fan",
"price": 2000,
"stock": 50
}
}
代码清单 3-10
Config 类
```

当 Swagger 界面生成 Product 模式时，此示例数据会出现在其中，如图 3-4 所示。

![](img/537660_1_En_3_Fig4_HTML.jpg)

代码片段包含产品 ID（整数）、产品名称（字符串）、价格（数字）和库存（整数）的键值对数据类型列表。

图 3-4

示例模式



### orm_mode

Pydantic 模型内部的 `Config` 类有一个重要的属性，叫做 **orm_mode**。如果将其设置为 True，则可以从任何 ORM 模型实例创建 Pydantic 模型。

术语 ORM 代表 **对象关系映射器**。它用于一种编程技术，将 SQL 数据库中的表结构与用 Python 等面向对象语言声明的类进行映射。**SQLAlchemy** 是 Python 最流行的 ORM 库之一。其主要优势在于，我们可以通过编程方式与数据库交互，而无需执行原始 SQL 查询。

如果我们将 `orm_mode` 属性设置为 True，则可以从 ORM 类的实例（例如继承自 SQLAlchemy 的 `declarative_base` 类的实例）构建模型。

在我们的 Product 模型中，让我们包含 `orm_mode` 配置属性（清单 3-11）。

```
from pydantic import BaseModel
class Product(BaseModel):
prodId:int
prodName:str
price:float
stock:int
class Config:
orm_mode=True
清单 3-11
启用 ORM 模式
```

接下来，我们将声明一个 SQLAlchemy 模型（清单 3-12）以匹配 Pydantic 模型结构。

```
from sqlalchemy import Column, Integer, Float, String
from sqlalchemy.ext.declarative import declarative_base
Base = declarative_base()
class ProductORM(Base):
__tablename__ = 'products'
prodId = Column(Integer, primary_key=True, nullable=False)
prodName = Column(String(63), unique=True)
price = Column(Float)
stock = Column(Integer)
清单 3-12
SQLAlchemy 模型
```

Pydantic 的 `BaseModel` 的 `from_orm()` 方法允许从 ORM 模型对象构建模型实例。清单 3-13 展示了此方法的用法。

```
prod_alchemy = ProductORM(
prodId=1,
prodName='Ceiling Fan',
price=2000,
stock=50
)
product = Product.from_orm(prod_alchemy)
清单 3-13
来自 SQLAlchemy 的 Pydantic 模型
```

这里，`prod_alchemy` 被初始化，并作为参数传递给 `from_orm()` 方法，以获取 product 作为 Pydantic 模型的对象。

反之，Product BaseModel 的实例可以被解析为 `ProductORM` 模型的实例。`BaseModel` 有一个 `dict()` 方法，返回其字典表示。这个字典被解包到 ORM 对象中，如清单 3-14 所示。

```
product=Product(prodId=2, prodName='LED Bulb', price=250, stock=50)
prod_alchemy=ProductORM(**product.dict())
清单 3-14
来自 Pydantic 的 SQLAlchemy 模型
```

我们将在本书后面讨论如何使用 REST API 使用 SQL 数据库时，再回到 Pydantic 和 SQLAlchemy 模型之间的这种接口。

## Pydantic 字段

FastAPI 中的模型只是一个继承自 Pydantic 的 `BaseModel` 的 Python 类。其类属性成为模型中的字段。前面部分使用的 Product 模型在声明模型中的字段时，使用 Python 的内置数据类型作为类型提示。typing 模块中包含集合数据类型类型提示的数据类型也可以使用。因此，我们可以将 Pydantic 字段声明为 `typing.List`、`typing.Tuple` 和 `typing.Dict` 类型。

让我们定义一个 Student 模型。字段 `StudentID` 和 `name` 分别是 `int` 和 `str` 类型。在清单 3-15 中，我们声明了一个 `typing.Dict` 类型的 marks 字段来存储各科成绩。

```
from pydantic import BaseModel
from typing import Dict
class Student(BaseModel):
StudentID:int
name:str
subjects:Dict[str, int]
清单 3-15
带有 Dict 字段的 Pydantic 模型
```

在 FastAPI 代码（清单 3-16）中，Student 模型被用作 POST 操作函数的参数。

```
from fastapi import FastAPI
from pydantic import BaseModel
from typing import Dict
class Student(BaseModel):
StudentID:int
name:str
subjects:Dict[str, int]
app=FastAPI()
@app.post("/student")
async def addnew(student:Student):
return student
清单 3-16
带有 Student 模型的 FastAPI 应用
```

可以通过在 Swagger 工具的界面中输入请求体的值来测试 URL http://localhost8000/student，如图 3-5 所示。

![](img/537660_1_En_3_Fig5_HTML.jpg)

无参数和请求体的 postcode 片段包含一个键值对列表项：学生 ID、姓名和科目——数学 90、物理 89 和计算机科学 95。

图 3-5

请求体中的 Student 模型

Pydantic 字段的行为可以通过使用 `Field()` 函数进行自定义。它具有与 `Path()`、`Query()` 和 `Body()` 函数相同的属性。对于数字字段，可以应用 `gt, ge, lt, le` 验证标准。要限制字符串字段的长度，有 `min_length` 和 `max_length` 属性。字符串模式可以通过 `regex` 属性进行验证。您可以参考路径参数验证部分中的示例，同样在字段上实现。

除了 Python 的标准数据类型和 typing 模块中的数据类型之外，Pydantic 库还定义了自己的类型。

**HttpUrl**：此字段本质上是一个字符串，内置了对 URL 方案的验证。HttpUrl 类型接受 HTTP 和 HTTPS 方案。它需要一个 TLD（顶级域名）和主机，允许最大长度为 2083 个字符。

`AnyUrl` 类型允许任何方案（不需要 TLD，但需要主机）。FileUrl 字段用于存储文件 URL，不需要主机。

**EmailStr**：它也是一个字符串，并且必须是有效的电子邮件地址。电子邮件字符串表示的验证需要安装 `email-validator` 模块。

**SecretStr**：此数据类型主要用于存储密码或任何其他不应出现在日志或回溯中的敏感信息。转换为 JSON 时，它将格式化为 '**********'。

**Json**：Pydantic 加载原始 JSON 字符串，而不是 Json 类型的字段。您也可以使用它根据 Json 参数化的类型，将加载的对象解析为另一种类型。



## 验证

Pydantic 最重要的特性是能够在将输入数据传递给操作函数之前对其进行验证。它对所有数据类型都内置了验证规则——包括标准类型、来自 `typing` 模块的类型，以及 Pydantic 自身的数据类型。

在示例（清单 3-17）中，`Employee` 模型实现了前面解释过的 Pydantic 数据类型。

```
from fastapi import FastAPI
from pydantic import BaseModel, SecretStr, HttpUrl, Json
from typing import Dict
class Employee(BaseModel):
ID: str
pwd: SecretStr
salary: int
details: Json
FBProfile: HttpUrl
app=FastAPI()
@app.post("/employee")
async def addnew(emp:Employee):
return emp
清单 3-17
模型中的 Pydantic 类型
```

`addnew()` 函数在 Swagger 界面中执行，请求体填充了清单 3-18 所示的数据。

```
{
"ID": "A001",
"pwd": "asdf",
"salary": 25000,
"details":"{\"Designation\": \"Manager\", \"Branch\": \"Mumbai\"}",
"FBProfile": "https://www.facebook.com/dummy.employee/"
}
清单 3-18
示例员工数据
```

`details` 属性被赋值为一个包含 JSON 的字符串，其键为 **Designation** 和 **Branch**。请注意，字符串内部的引号已使用反斜杠（\）字符进行了转义。

服务器的响应如清单 3-19 所示，密码字段被星号屏蔽。

```
{
"ID": "A001",
"pwd": "**********",
"salary": 25000,
"details": {
"Designation": "Manager",
"Branch": "Mumbai"
},
"FBProfile": "https://www.facebook.com/dummy.employee/"
}
清单 3-19
验证后的响应
```

然而，如果 `details` 字段的 JSON 值有误，由于 Pydantic 的内置验证，服务器响应会指出原因（清单 3-20）。

```
{
"detail": [
{
"loc": [
"body",
"details"
],
"msg": "JSON object must be str, bytes or bytearray",
"type": "type_error.json"
}
]
}
清单 3-20
JSON 验证失败的错误响应
```

类似地，如果 URL 验证失败，服务器响应会显示相应的错误消息。请查看清单 3-21。

```
{
"detail": [
{
"loc": [
"body",
"FBProfile"
],
"msg": "invalid or missing URL scheme",
"type": "value_error.url.scheme"
}
]
}
清单 3-21
URL 验证失败的响应
```

### 自定义验证

除了内置验证之外，您还可以提供自己的验证。我们需要使用 Pydantic 中的 `@validator` 装饰器。

在前一个示例使用的 `Employee` 模型中，我们有一个字符串类型的 `ID` 字段。让我们对其允许的值施加一个条件。要求该字符串只能包含字母数字字符。如果任何字符是非字母数字的，验证应该失败，并生成适当的错误消息（清单 3-22）。

Python 的字符串类具有 `isalnum()` 方法，如果字符串中的任何字符是非字母数字的，则返回 `false`。我们在 `Employee` 类内部定义的静态函数中使用相同的方法。该方法由 `@validator` 装饰器装饰。清单 3-22 显示了 `Employee` 模型的新版本。

```
class Employee(BaseModel):
ID: str
pwd: SecretStr
salary: int
details: Json
FBProfile: HttpUrl
@validator('ID')
def alphanum(cls, x):
if x.isalnum()==False:
raise (ValueError('Must be alphanumeric'))
清单 3-22
使用 @validator 装饰器
```

为了测试验证，将 **#001** 作为 `ID` 字段的值。Uvicorn 服务器的响应（清单 3-23）会抛出 `ValueError`，并附带前面代码中提到的错误消息。

```
{
"detail": [
{
"loc": [
"body",
"ID"
],
"msg": "Must be alphanumeric",
"type": "value_error"
}
]
}
清单 3-23
自定义验证错误消息
```

## 嵌套模型

由于 Pydantic 模型实际上是 Python 类，我们总是可以通过将模型的一个属性（字段）定义为已定义模型类的对象来构建类的层次结构。清单 3-24 示意性地表示了模型的嵌套。

```
ModelA:
..
..
ModelB:
ID:int
a1=ModelA
..
清单 3-24
Pydantic 模型的嵌套
```

`ModelB` 类的 `a1` 字段是 `ModelA` 类的对象，`ModelA` 类必须事先定义。

让我们构建一个更真实的模型嵌套结构。`Products` 模型除了 `ProductID`、`Name` 和 `price` 之外，还有一个 `supplier` 字段。它是 `Suppliers` 模型对象的列表（因为一种产品可能由多个供应商处理）。

因此，我们首先定义 `Suppliers` 模型，如清单 3-25 所示。

```
from pydantic import BaseModel
class Suppliers(BaseModel):
supplierID:int
supplierName:str
清单 3-25
Suppliers 模型
```

`Products` 模型的一个字段是 `Suppliers` 的列表（清单 3-26）。

```
from typing import List
class Products(BaseModel):
productID:int
productName:str
price:int
suppler:List[Suppliers]
清单 3-26
Products 模型
```

此外，我们为 `Customers` 创建一个模型（清单 3-27）。除了客户的 ID 和名称之外，该模型还定义了一个 `products` 字段，该字段又是 `Products` 模型对象的列表。当 FastAPI 收到 POST 请求时，让我们使用顶层的 `Customers` 模型来填充请求体。

```
class Customers(BaseModel):
custID:int
custName:str
products:List[Products]
from fastapi import FastAPI
app = FastAPI()
@app.post("/customer")
async def getcustomer(c1:Customers):
return c1
清单 3-27
Customers 模型
```

请求体填充了客户详细信息。假设购买了两个产品。每个产品的详细信息都来自 `Products` 模型。每个产品都有一个供应商列表，其字段来自 `Customers` 模型。

使用清单 3-28 中的示例数据来测试调用 `getcustomer()` 操作函数的 **/customer** 路由。

```
{
"custID": 1,
"custName": "C1",
"products": [
{
"productID": 1,
"productName": "P1",
"price": 100,
"suppler": [
{
"supplierID": 1,
"supplierName": "S1"
},
{
"supplierID": 2,
"supplierName": "S2"
}
]
},
{
"productID": 2,
"productName": "P2",
"price": 200,
"suppler": [
{
"supplierID": 3,
"supplierName": "S3"
},
{
"supplierID": 4,
"supplierName": "S4"
}
]
}
]
}
清单 3-28
Customers 模型的示例数据
```

基于所有模型的 OpenAPI 模式由 Swagger UI 自动生成（图 3-6）。如果我们展开 `Customers` 模式，它会显示此应用程序中声明的三个模型之间的嵌套关系。

![](img/537660_1_En_3_Fig6_HTML.jpg)

代码片段显示了客户详细信息，包括他们的 ID 和名称，以及产品信息，如产品 ID、名称、价格，以及供应商详细信息，如供应商 ID 和名称。

图 3-6
Customers 模式

## 总结

至此，我们对 Pydantic 模型的讨论就结束了。我们学习了 FastAPI 如何使用 Pydantic 来填充请求体。我们还探讨了 Pydantic 字段类型以及如何执行验证。这里解释了启用其 ORM 模式的模型配置的一个重要特性。当我们扩展 REST API 应用程序以连接数据库时，这将非常重要。

在下一章中，我们将学习如何将操作函数中的某些动态数据插入到 Web 模板中，特别是 **Jinja** 模板。



# 4. 模板

FastAPI，顾名思义，主要是一个用于 API 开发的库。然而，它也可以很好地用于构建传统类型的 Web 应用，即那些渲染网页、图片和其他资源的应用。

在本章中，我们将学习 FastAPI 如何借助模板来渲染网页。

本章包含以下主题：

*   HTML 响应
*   模板引擎
*   Hello World 模板
*   带路径参数的模板
*   模板变量
*   提供静态资源
*   HTML 表单模板
*   获取表单数据

## HTML 响应

默认情况下，操作函数返回的响应是 JSON 类型。准确地说，返回的是 `JSONType` 类的对象。但是，可以通过返回不同类型的响应来覆盖它，例如 `HTMLResponse`、`PlainTextResponse`、`FileResponse` 等。它们都是派生自 Response 类的类。其类型取决于构造函数中的 `media_type` 参数（列表 4-1）。

```
from fastapi import Response
resp=Response(content, media_type)
列表 4-1
Response 对象
```

例如，通过将 `media_type` 设置为“**text/html**”，操作函数会将内容作为 HTML 响应返回。

列表 4-2 代码中的 `index()` 函数返回一个 HTML 形式的字符串。该字符串本身包含硬编码的 HTML。

```
from fastapi import FastAPI, Response
app = FastAPI()
@app.get("/")
async def index():
ret='''

Hello World!

'''
return Response(content=ret, media_type="text/html")
列表 4-2
HTML 响应
```

当客户端浏览器访问 http://localhost:8000 URL 时，它会以 HTML 的 H2 样式格式显示 Hello World 字符串。

如前所述，`HTMLResponse` 是 Response 类的一个子类。此情况下的 content 参数是一个字符串（或字节字符串）。该类必须从 `fastapi.responses` 模块导入。此外，我们需要将其设置为 `@app.get()` 装饰器的 `response_class` 参数的值。

列表 4-3 中的示例演示了 `HTMLResponse` 类的用法。在这里，我们还为 `index()` 函数定义了一个路径参数——`name`。其思想是从 URL 路径中解析它，以便如果浏览器中的 URL 是 http://localhost:8000/Rahul，该函数会渲染文本 **Hello Rahul**。

```
from fastapi import FastAPI
from fastapi.responses import HTMLResponse
app = FastAPI()
@app.get("/{name}", response_class=HTMLResponse)
async def index(name):
ret='''

Hello {}!

'''.format(name)
return HTMLResponse(content=ret)
列表 4-3
HTML 响应中的参数替换
```

`str` 类的 `format()` 函数将路径变量的值插入到字符串内的占位符处。浏览器的 HTML 解析引擎负责处理标签及其属性，从而显示如图 4-1 所示的结果。

![](img/537660_1_En_4_Fig1_HTML.jpg)

本地主机 8000 的截图。主页显示 Hello Rahul 感叹号。

图 4-1
浏览器中的 HTML 响应

## 模板引擎

HTML，用于构建网页的语言，本质上是静态的。尽管我们在前面的示例中通过将 HTML 代码的字符串表示与可变部分混合来设法添加了一定的交互性，但这确实是一种非常繁琐的方法。想象一下，如果你必须显示一个表格数据，其中某些列需要根据条件填充，那将会多么困难。

大多数现代 Web 应用程序框架为此目的使用 Web 模板系统。它将动态变化的数据项插入到设计良好的静态网页中的适当位置。一个 Web 模板系统包含三个部分：模板引擎、数据源和 Web 模板。

Web 模板本质上是一个网页，其中包含一个或多个特定模板语言代码块，借助这些代码块，网页可以填充特定的动态数据项。另一方面，要散布在网页中的数据以数据库表、内存数组或 CSV 文件的形式存在于某个数据源中。

模板引擎（也称为模板处理器）接收这两个部分。它从数据源中一次获取一组数据项（例如数据库表中的一行），并将它们放入模板中各自的占位符处，以动态生成多个网页，每个网页对应数据源中的一行。图 4-2 中的示意图解释了模板引擎的功能。

![](img/537660_1_En_4_Fig2_HTML.jpg)

引擎设计模板的流程图。它从 D B M S 表中的姓名和薪水开始，包含三个员工姓名，以及一个 Web 模板，然后进入模板引擎。然后它分成三个页面，分别包含姓名、薪水和税收。

图 4-2
模板引擎

谈到基于 Python 的 Web 应用中的模板化，有几种可用的模板语言。一些框架有自己的模板机制，而另一些则与某个库捆绑在一起。FastAPI 对特定的模板引擎没有任何此类依赖。换句话说，开发者可以自由选择他们喜欢的库，尽管 FastAPI 推荐使用 **jinja2** 包。由于它默认未安装，你需要使用 **pip3 install jinja2** 命令显式安装它。

jinja2 库非常流行。它快速且轻量。由于其沙盒环境，禁止使用任何潜在不安全的数据，并防止了跨站点攻击。模板继承是 jinja2 中的一个强大功能。它有助于保持网页设计的一致性。



## Hello World 模板

如前所述，模板本质上就是一个 HTML 脚本。为了让 FastAPI 应用对象找到模板，必须将其放置在 `templates` 文件夹中，且该文件夹应与 FastAPI 应用对象所在的文件夹位于同一目录。

在本章前面部分，我们曾将硬编码的 HTML 字符串渲染为 HTML 响应。现在，让我们将该字符串内容保存为 **hello.xhtml**（清单 4-4），并放置在 `templates` 文件夹中，与 `app.py` 脚本放在一起。

```

Hello World!

清单 4-4
Hello World 模板
```

FastAPI 对 jinja2 的支持是通过 `fastapi.templating` 模块中定义的 `Jinja2Templates` 函数实现的。因此，我们需要在应用代码中导入它。该函数返回一个模板对象，并且需要指定存储模板网页的目录名称（清单 4-5）。

```
from fastapi.templating import Jinja2Templates
template = Jinja2Templates(directory="templates")
清单 4-5
模板对象
```

和之前一样，将 `@app.get()` 装饰器的 `response_class` 属性设置为 `HTMLResponse`。操作函数需要接收请求对象参数，以便将其作为请求上下文传递给模板。

调用模板对象的 `TemplateResponse()` 方法（参考清单 4-6）。它的第一个参数是要渲染的模板网页，此处为 `hello.xhtml`。第二个参数应为请求上下文。目前，它仅包含从服务器接收到的请求对象。该方法返回要发送给客户端的响应。

```
@app.get("/", response_class=HTMLResponse)
async def index(request: Request):
return templates.TemplateResponse("hello.xhtml", {"request": request})
清单 4-6
TemplateResponse
```

确保应用文件夹结构如下：

```
app/
│   main.py
│
└───templates/
hello.xhtml
```

将代码（清单 4-7）保存为 `main.py`。

```
from fastapi import FastAPI, Request
from fastapi.responses import HTMLResponse
from fastapi.templating import Jinja2Templates
template = Jinja2Templates(directory="templates")
app = FastAPI()
@app.get("/", response_class=HTMLResponse)
async def index(request: Request):
return template.TemplateResponse("hello.xhtml", {"request": request})
清单 4-7
main.py
```

运行此应用时，浏览器页面上应会渲染出 **<h2>** 标签内的 **Hello World** 文本。

## 带路径参数的模板

尽管在上一个示例中 `hello.xhtml` 是作为模板渲染的，但它实际上是一个静态网页。模板机制真正的强大之处在于能够渲染从渲染器（即视图函数）接收到的动态内容。

`TemplateResponse()` 方法的第二个参数是一个 `dict` 对象，通常称为模板上下文。此上下文中必须包含请求对象。此外，视图函数可以在其中包含任意数量的对象。上下文字典中的键将成为要在 HTML 脚本中替换的变量。

jinja2 是一个服务器端模板库。模板网页在 HTML 脚本中使用模板语言的各种元素作为占位符。模板代码被放置在规定的符号中，以与 HTML 内容区分开来。（我们稍后会了解 jinja2 语言的语法。）模板引擎读取 HTML 脚本，将上下文数据插入到 jinja2 占位符中，重新组装 HTML，并将其渲染给客户端。

之前，我们已经了解了路径参数如何在带有 HTML 表示的字符串中被替换。现在，我们将把路径参数（`name`）包含在上下文字典中。修改应用代码中的 `index()` 视图函数，如清单 4-8 所示。

```
@app.get("/{name}", response_class=HTMLResponse)
async def index(request: Request, name:str):
return template.TemplateResponse("hello.xhtml", {"request": request, "name":name})
清单 4-8
请求上下文中的参数
```

使用上下文变量名，并将其放在双花括号内——**{{ name }}**——作为 `hello.xhtml` 中 **World** 位置的 jinja2 占位符（清单 4-9）。模板引擎会在运行时将其替换为接收到的 `name` 路径参数的值。

```

Hello {{ name }}!

清单 4-9
模板中的参数替换
```

因此，完成这些更改后，运行 Uvicorn 服务器，并使用 `http://localhost:8000/Rahul` 作为 URL，浏览器应会像之前一样显示 **Hello Rahul** 文本。

## 模板变量

如前所述，视图函数会将请求对象以及（如果需要）其他任何对象插入到模板上下文中。上下文本身是一个 `dict` 对象。因此，要传递给模板的数据必须具有字符串键。

上下文中的键被视为模板变量。在前面的示例中，“name”键（其值为路径参数名）被放在双花括号中，以便在运行时将其值替换到 HTML 脚本中。

您可以在模板上下文中添加任何 Python 对象。它可以是标准数据类型（`str`、`int`、`list`、`dict` 等）、任何其他 Python 类的对象，甚至是 Pydantic 模型。让我们看一些示例。

### 在模板上下文中传递字典

您可以将 Python 字典对象分配为模板上下文中某个键的值。在模板代码内部，您可以使用 `get()` 方法或 Python dict 类常用的下标（**[]**）语法来处理从视图接收到的数据。

让我们在应用代码中定义一个操作函数（清单 4-10），该函数接收两个路径参数——`name` 和 `salary`。我们不将它们以 JSON 响应返回，而是将它们放入一个字典中，并在模板的上下文中传递。在 `main.py`（当前以调试模式运行）中添加代码，如清单 4-10 所示。

```
@app.get("/employee/{name}/{salary}",response_class=HTMLResponse)
async def employee(request:Request, name:str, salary:int):
data= {"name":name, "salary":salary}
return template.TemplateResponse("employee.xhtml", {"request": request, "data":data})
清单 4-10
字典作为模板上下文
```

要在网页中显示这些值，请使用 `data.get('name')` 和 `data.get('salary')` 获取它们，并将其放在双花括号内。将代码（清单 4-11）保存为 `templates` 文件夹中的 `employee.xhtml`。

```

Employee Details
Name: {{ data.get('name') }} Salary: {{ data.get('salary') }}

清单 4-11
在模板中访问字典
```

如果应用以调试模式运行，请将 URL 更改为 `http://localhost:8000/employee/Rahul/27`。浏览器中应用的响应应如图 4-3 所示。

![](img/537660_1_En_4_Fig3_HTML.jpg)

本地主机 8000 端口 employee Rahul 的截图。它显示员工详细信息，姓名 Rahul，薪资 25000。

图 4-3

包含字典值的网页

除了在运行时替换模板变量外，您还可以在模板中包含 jinja2 语句块，用于条件处理和循环结构。

接下来，让我们学习 jinja2 模板语言的条件语句。



### 模板中的条件块

在 Jinja2 中，有三个关键字用于在模板内实现条件逻辑。它们是 `if`、`elif` 和 `else`——与 Python 中的关键字非常相似。我们知道 Python 使用缩进来标记代码块。在涉及 `if`、`elif` 或 `else` 的表达式之后，一组统一缩进的语句构成了条件块。然而，Jinja2 并不使用这种缩进技术来标记块。相反，它使用 `endif` 关键字来指示块的结束。

条件表达式放置在 **{% %}** 符号之间。它们充当分隔符，以便模板处理器能够将其与 HTML 的其余部分区分开来。下面模板中条件语句的示意性用法将有助于理解其实现：

```
{% if expr1==True %}
HTML 块 1
{% elif expr2==True %}
HTML 块 2
{% else %}
HTML 块 3
{% endif %}
```

逻辑表达式使用模板变量作为操作数。当然，HTML 块可能在双花括号中有一个或多个变量占位符，上下文数据会在这些位置被替换。

在清单 4-12 中，我们有一个 Jinja2 模板网页，其中使用了 `if – else – endif` 语句。

```

员工详情
姓名：{{ data.get('name') }} 
薪资：{{ data.get('salary') }}
{% if data.get('salary')>=25000 %}
所得税：{{ data.get('salary')*0.10 }}
{% else %}
所得税：不适用
{% endif %}

清单 4-12
Jinja2 模板中的条件语句
```

渲染后，模板会在浏览器页面上显示输出（图 4-4）。

![](img/537660_1_En_4_Fig4_HTML.jpg)

本地主机网页的截图。它显示了员工详情。姓名：Rahul。薪资：25000。所得税：2500.0。

图 4-4

模板中的条件输出

### 模板中的循环

如果任何序列对象（即列表、元组或字符串）作为上下文传递，则可以在模板内部使用循环结构对其进行遍历。在 Jinja2 中，你有两个关键字 `for` 和 `endfor` 用于此目的。`for` 语句的语法与 Python 中的类似。关键字 `for` 和 `endfor` 都放在 **{% %}** 符号内。Jinja2 代码中一个典型的 for 循环如下所示：

```
{% for item in sequence %}
HTML 块
{% endfor %}
```

当然，可以在循环内部使用条件块，也可以构建嵌套循环。

在操作函数中，一个列表对象 **langs** 被传递到模板上下文中。将清单 4-13 中的代码保存为 main.py。

```
@app.get("/profile/", response_class=HTMLResponse)
async def info(request:Request):
data={"name":"Ronie", "langs":["Python", "Java", "PHP", "Swift", "Ruby"]}
return template.TemplateResponse("profile.xhtml",
{"request":request, "data":data})
清单 4-13
列表作为模板上下文
```

模板中 `data.get('langs')` 返回的值是一个列表。使用 Jinja2 的 for 语句来遍历它，其项（编程语言的名称）被渲染为 HTML 的无序列表元素。

将清单 4-14 中的代码片段保存为 templates 文件夹中的 **profile.xhtml**。

```

姓名：{{ data.get('name') }} 
编程技能

{% for lang in data.get('langs') %}
 {{ lang }}
{% endfor %}

清单 4-14
Jinja2 模板中的循环
```

http://localhost:8000/profile/ URL 显示的输出如图 4-5 所示。

![](img/537660_1_En_4_Fig5_HTML.jpg)

本地主机网页的截图。它显示了员工的编程技能。姓名：Ronie。编程技能包括 Python、Java、PHP、Swift 和 Ruby。

图 4-5

模板中循环的浏览器输出

## 提供静态资源

Jinja2 模板引擎在占位符标签中替换变量数据，以动态生成网页。然而，为了统一显示内容，HTML 使用样式表。类似地，HTML 会显示某些图像文件，例如产品图片、徽标和图标。HTML 还会调用一些 JavaScript 代码进行客户端处理。这些资源——图片、CSS 样式表和 JavaScript 文件——不会因变量数据而改变。因此，它们被称为网站的静态资源。

FastAPI 支持从为此目的配置的位置使用此类静态文件。这些文件应放在名为 static 的文件夹中。该文件夹应与应用程序代码脚本以及 templates 文件夹位于同一目录中。

指向此 static 文件夹的路径被挂载为一个子应用程序。Application 类的 `mount()` 方法定义了一个映射到其路径的 **/static** 路由：

```
app.mount("/static", StaticFiles(directory="static"), name="static")
```

`StaticFiles` 类（从 `fastapi.staticfiles` 模块导入）将 static 目录映射到 /static 路由。通过挂载一个静态子应用程序，静态内容变得易于交付、处理和缓存。

每当我们想要使用这些静态文件中的任何一个时，都可以通过 Jinja2 模板语言提供的 `url_for()` 函数获取它们的路径。



### 在模板中使用 JavaScript

通常，我们会在 HTML 脚本中使用 `src` 标签引入一个 JavaScript 文件：

```

```

然而，通过本地路径引用文件存在安全隐患。
因此，我们使用 `url_for()` 函数，该函数会在运行时获取路径。
所以，我们应该使用以下语法：

```

```

在服务器端，将操作函数包含在 FastAPI 应用程序文件中
（列表 4-15）。

```
from fastapi.staticfiles import StaticFiles
app.mount("/static", StaticFiles(directory="static"), name="static")
@app.get("/testjs/{name}", response_class=HTMLResponse)
async def jsdemo(request:Request, name:str):
data={"name":name}
return template.TemplateResponse("static-js.xhtml",
{"request":request, "data":data})
列表 4-15
包含 JS 的模板视图
```

众所周知，模板网页（**static-js.xhtml**）
应位于 templates 文件夹中。列表 4-16 提供了所需的 HTML 脚本。

```

我的网站

在模板中使用 JavaScript
 欢迎 {{ data.get('name') }}
提交

列表 4-16
在 jinja2 模板中调用 JavaScript
```

这会渲染一个 HTML 按钮，点击该按钮会调用一个 JavaScript 函数。

列表 4-17 中的 **myscript.js** 文件包含了 myFunction 的定义。请将该脚本保存在 static 文件夹中。

```
function myFunction() {
let text;
if (confirm("您想继续吗\n 选择确定/取消") == true) {
text = "您按下了确定！";
} else {
text = "您按下了取消";
}
document.getElementById("response").innerHTML = text;
}
列表 4-17
由 FastAPI 调用的 JavaScript 函数
```

此函数会弹出一个确认框。用户的响应（确定或取消）会被放置在 ElementId 为 **response** 的段落元素中。

启动 Uvicorn 服务器，并在浏览器中输入 http://localhost:8000/testjs/Andy，如图 4-6 所示。页面会显示该按钮。

![](img/537660_1_En_4_Fig6_HTML.jpg)

本地主机网页的截图。它显示了一个弹出窗口，内容为“您想继续吗，选择确定或取消”。确定和取消按钮位于弹出窗口底部。

图 4-6
确认框

假设用户点击了确定按钮，输出结果如图 4-7 所示。

![](img/537660_1_En_4_Fig7_HTML.jpg)

本地主机网页的截图。它显示“在模板中使用 JavaScript”，欢迎 Andy，提交按钮以及“您按下了确定！”。

图 4-7
确认框的结果

静态图像

要在网页中显示图像，我们通常使用 **<img>** 标签，其常规语法如下：

```

```

然而，正如前一节所述，永远不应使用服务器上文件的本地路径，因为这存在潜在的安全风险。
相反，我们使用 jinja2 的 `url_for()` 函数，让服务器动态检索图像路径：

```

```

FastAPI 徽标将显示在网页上。FastAPI 期望静态图像位于 static 文件夹中。我们需要在应用程序代码文件中添加列表 4-18 中的行作为操作函数。

```
@app.get("/img/", response_class=HTMLResponse)
async def showimg(request:Request):
return template.TemplateResponse("static-img.xhtml",
{"request":request})
列表 4-18
渲染静态图像的视图
```

将模板脚本（列表 4-19）保存为 templates 文件夹中的 **static-img.xhtml**。

```

我的网站

模板中的静态图像

列表 4-19
静态图像的 jinja2 模板
```

在浏览器中访问 http://localhost:8000/img/ URL 会显示徽标，如图 4-8 所示。

![](img/537660_1_En_4_Fig8_HTML.jpg)

本地主机网页的截图。屏幕上的文字显示“模板中的静态图像”，屏幕中央是 FastAPI 徽标。

图 4-8
静态图像



CSS 作为静态资源
样式表用于在网站的所有网页中统一呈现各种 HTML 元素。例如，所有段落应使用相同大小、颜色等的字体。或者，页面主体应具有相同的背景颜色。显然，我们不会在此详细讨论 CSS，因为这超出了本书的范围。我们只需了解 FastAPI 如何提供 CSS 文件即可。

同样，在普通的 HTML 中，CSS 文件通过以下语法链接：

```

然而，在 jinja2 模板中，我们必须使用 `url_for()` 函数来获取 CSS 文件的路径：

```
我们将使用之前演示 jinja2 循环的 **profile.xhtml**。无序列表将使用 mystyle.css 中定义的链接样式显示。

首先，更新后的 profile.xhtml 如清单 4-20 所示。

```

Name: {{ data.get('name') }} 
Programming Proficiency

{% for lang in data.get('langs') %}
 {{ lang }}
{% endfor %}

清单 4-20
Profile.xhtml
```

清单 4-21 中的脚本保存为 mystyle.css 文件，并放置在 **static** 文件夹中。

```
h2 {
text-align: center;
}
ul.a {
list-style-type: circle;
}
ul.b {
list-style-type: square;
}
清单 4-21
mystyle.css
```

如图 4-9 所示，编程语言的项目符号列表显示为方形符号，而不是默认的圆形。

![](img/537660_1_En_4_Fig9_HTML.jpg)

本地主机网页的截图。屏幕上的文字显示：姓名 Ronie，编程熟练度：Python、Java、PHP、Swift 和 Ruby。

图 4-9
在 jinja2 模板中使用 CSS

HTML 表单模板
通常，当访问某个 URL 时，Web 应用程序需要向用户呈现一个表单，供其填写并提交到服务器端进行处理。显然，由相应操作函数（或视图）渲染的模板必须是 HTML 表单。此外，当表单提交后，用户输入的数据应由另一个视图检索并进行相应处理。

为了理解此工作流程，我们使用清单 4-22 设计一个包含两个输入元素和一个下拉菜单的简单表单模板（**form.xhtml**）。

```

Application Form

Name of Applicant

Address

Post

Manager
Cashier
Operator

清单 4-22
form.xhtml
```

当浏览器请求根 URL http://localhost:8000/ 时，将提供此模板（图 4-10）。

![](img/537660_1_En_4_Fig10_HTML.jpg)

本地主机的截图。它显示了一个申请表，包含申请人姓名 Mark Taylor、地址 London, UK 以及职位 Manager。底部有提交按钮。

图 4-10
HTML 表单

检索表单数据
请注意，此表单通过 POST 请求提交到 **/form** URL 路径。现在，我们必须提供一个视图函数来处理用户提交的数据。该视图函数在参数中接收数据，这些参数是 `fastapi.Form` 类的对象。此外，参数名称必须与每个表单元素的 name 属性匹配。
在前面的 HTML 表单中，两个文本输入元素的 name 属性分别为“name”和“add”，而 Select 元素的 name 属性为“Post”。因此，映射到 **/form** 路径的视图函数（我们将定义 `getform()` 函数）应具有这些参数。它们必须是 Form 类的对象。此外，由于表单的 method 属性是 POST，操作装饰器应为 `@app.post()`。

在添加 post 装饰器及其函数之前，我们需要安装 **python-multipart** 包。FastAPI 需要它来处理表单：

```
pip3 install python-multipart
```

导入此包，并在我们的应用程序代码中添加 `getform()` 函数（清单 4-23）。它将用户数据解析为 Form 对象。该函数以字典形式返回值的 JSON 响应。



```
from fastapi import Form
@app.post("/form/")
async def getform(name:str=Form(...), add:str=Form(...), Post:str=Form(...)):
return {"Name":name, "Address":add, "Post Applied":post}
代码清单 4-23
使用表单参数的视图
```

你可以使用 Swagger UI 测试 POST 操作。输入如图 4-11 所示的测试数据。

![](img/537660_1_En_4_Fig11_HTML.jpg)

一张 POST 获取表单参数的截图。它列出了请求体、name、add 和 post。执行按钮位于底部。每个参数都有一个用于描述的文本框。

图 4-11
Swagger UI 中的表单参数

点击**执行**按钮并检查服务器的响应（图 4-12）。

![](img/537660_1_En_4_Fig12_HTML.jpg)

一张服务器响应的截图。它显示了包含 name、address 和 post applied 的响应体代码。响应头包含内容长度、类型、日期和服务器。

图 4-12
Swagger 中的服务器响应

如果你想在真实服务器上检查，请访问 http://localhost:8000/ 来显示表单。输入数据并提交。图 4-13 显示了浏览器输出。

![](img/537660_1_En_4_Fig13_HTML.jpg)

一张本地主机网页的截图。它显示了姓名 Mark Taylor、地址 London U K、申请的职位 manager。

图 4-13
表单数据的响应

总结
至此，我们结束了关于 FastAPI 模板的章节。我们学习了 FastAPI 如何渲染 Jinja2 模板。还通过适当的示例解释了 Jinja2 模板语言中的条件语句和循环语句。最后，我们讨论了如何在视图函数中检索 HTML 表单提交的数据。

5. 响应

任何 Web 应用程序都会向客户端返回一个 HTTP 响应。FastAPI 应用中的操作函数默认返回一个 JSON 响应。在本章中，我们将学习如何操作响应以处理不同的需求。

本章将讨论以下几点：

*   响应模型

*   Cookie

*   请求头

*   响应状态码

*   响应类型

FastAPI 操作函数会将 Python 的基本类型（即数字、字符串、列表、字典等）*JSON 化*作为其响应。它也可以返回一个 Pydantic 模型的对象。
虽然请求对象是由服务器本身传递给操作函数的，但你需要将响应制定为函数处理过程的结果。响应对象除了其内容外，还可以有 `status_code`、`headers` 和 `media_type` 作为附加参数。

响应模型
你可以使用额外的 `response_model` 参数声明任何操作装饰器，以便函数采用对指定 Pydantic 模型的响应。
借助 `response_model`，FastAPI 将输出数据转换为模型类的结构。它会验证数据，并为 OpenAPI 路径操作中的响应添加一个 JSON Schema。

考虑一个名为 Product 的 Pydantic 模型（代码清单 5-1），它具有其字段结构。

```
class Product(BaseModel):
prodId:int
prodName:str
price:float
stock:int
Inventory_val:float
代码清单 5-1
Product 模型
```

`Inventory_val` 是前面类中的一个计算字段。因此，它的值不会来自 POST 请求。FastAPI 可以返回 Product 对象，但假设我们只想返回 Id、Name 和库存价值的计算值。对于这个输出结构，我们声明另一个模型为 `ProductVal`（代码清单 5-2）。

```
class ProductVal(BaseModel):
prodId:int
prodName:str
Inventory_val:float
代码清单 5-2
ProductVal 模型
```

我们将要求 FastAPI 使用这个 `ProductVal` 模型作为其响应类型。为此，使用 `response_model` 属性作为 `@app.post()` 装饰器的参数，并将其设置为我们需要的模型。

客户端请求将 Product 类的属性作为请求体参数带入操作函数。我们必须在函数内部计算 `Inventory_val`（代码清单 5-3）。当我们返回 Product 对象时，`response_model` 被用来制定响应；因此，price 和 stock 属性将不会出现在其中。

```
@app.post("/product/", response_model=ProductVal)
async def addnew(product:Product):
product.Inventory_val=product.price*product.stock
return product
代码清单 5-3
使用 response_model
```

让我们借助 Swagger UI 检查其行为。输入如图 5-1 所示的请求体参数。

![](img/537660_1_En_5_Fig1_HTML.jpg)

一张 Swagger UI 中 Product 的 POST 窗口截图。请求体有一段代码，将 prod ID 赋值为 1，prod name 赋值为 fan，price 赋值为 2000，stock 赋值为 25，inventory val 赋值为 0。没有列出参数。

图 5-1
Product 模型

在图 5-2 中，我们看到 FastAPI 根据操作装饰器中设置的 `response_model` 来制定其对客户端的响应。

![](img/537660_1_En_5_Fig2_HTML.jpg)

一张 Swagger UI 中请求和响应的截图。请求 URL 位于顶部。服务器响应包含代码 200、响应体和响应头。

图 5-2
响应模型

因此，`response_model` 参数能有效地将输出数据限制为该模型的数据。你可以借助操作装饰器的以下附加参数进一步裁剪响应。
**response_model_exclude_unset**：如果设置为 True，输入模型中具有默认值（客户端请求未显式设置值的属性）的属性将不会出现在响应中。
**response_model_include**：你可以将此参数设置为一个列表，其中仅包含你希望出现在响应中的属性。
**response_model_exclude**：列出的属性将被省略，响应中包含其余属性。

Cookie
当服务器首次从任何客户端浏览器收到请求时，有时可能会在响应中插入一些额外的数据。这一小段数据称为 cookie。它作为文本文件存储在客户端机器上。
借助 cookie，Web 应用程序可以跟踪用户的活动、偏好等。在同一个客户端的每次后续访问中，已经存储在其机器上的 cookie 数据也会附加到 HTTP 请求体和参数中。Cookie 机制是一种可靠的方法，Web 应用程序可以通过它存储和检索关于客户端使用情况的有状态信息，尽管 HTTP 是一种无状态协议。
让我们看看如何在 FastAPI 应用程序中设置和检索 cookie。

set_cookie() 方法

Response 对象的 `set_cookie()` 方法使得设置 cookie 非常简单。让我们通过一个例子来理解。请看代码清单 5-4。这是一个简单的登录表单 (form.xhtml)，它将用户 ID 和密码发送到服务器。

```
用户 ID

密码

代码清单 5-4
form.xhtml
```

我们想将用户 ID 以 cookie 的形式存储在客户端的文件系统中。请注意，表单被提交到 **/setcookie** URL 路径。因此，我们将为 `@app.post()` 装饰器提供一个操作函数。

该函数在两个 Form 参数（user 和 pwd）中读取表单数据。当函数返回其 JSON 响应时，我们使用 Response 对象的 `set_cookie()` 方法附加一个 cookie（代码清单 5-5）。

```
from fastapi.responses import Response
Response.set_cookie(key, value)
代码清单 5-5
set_cookie() 函数
```

Cookie 的集合是一个包含键值对的字典对象。`set_cookie()` 方法也可以接受 `max_age` 和 `expires` 作为可选参数。



清单 5-6 中的`setcookie()`函数设置了一个名为“user”的 cookie，其值为表单参数 user。

```
from fastapi import FastAPI, Request, Form
from fastapi.responses import Response
app = FastAPI()
@app.post("/setcookie/")
async def setcookie(request:Request, response: Response,
user:str=Form(...), pwd:str=Form(...)):
response.set_cookie(key="user", value=user)
return {"message":"Hello World"}
清单 5-6
设置 cookie
```

Cookie 参数
服务器如何读取客户端请求中携带的 cookie？`fastapi`模块定义了`Cookie`类。当其实例被声明为操作函数的参数之一时，检索到的 cookie 将存储在其中。

映射到**“/”** URL 路径的`index()`函数将 user 作为 cookie 参数。（参数名称必须与之前设置的 cookie 名称相同。如果不一致，其值将为 None。）此参数作为上下文传递给 HTML 模板（清单 5-7）。

```
from fastapi import Cookie
from fastapi.templating import Jinja2Templates
template = Jinja2Templates(directory="templates")
@app.get("/", response_class=HTMLResponse)
async def index(request: Request, user:str = Cookie(None)):
return template.TemplateResponse("form.xhtml",
{"request": request,"user":user})
清单 5-7
Cookie 参数
```

我们需要在 form.xhtml 的 HTML 脚本中添加模板变量，使其如清单 5-8 所示。

```

{% if user %}
您已登录为 {{ user }}
{% endif %}

用户 ID

密码

清单 5-8
读取 cookie 值
```

因此，当用户首次访问**“/”**时，会显示如图 5-3 所示的登录表单。

![](img/537660_1_En_5_Fig3_HTML.jpg)

URL localhost:8000 登录页面的截图。已输入用户 ID 和密码。提交按钮位于底部。

图 5-3
登录模板

点击**提交**按钮将表单数据发送到**/setcookie**路径。操作函数设置用户 cookie。当客户端再次访问**“/”**路径时，表单会显示在消息下方，该消息显示当前登录用户的名称。图 5-4 展示了其显示效果。

![](img/537660_1_En_5_Fig4_HTML.jpg)

URL localhost:8000 登录页面的截图，用户 ID 和密码的文本框为空。顶部消息显示：您已登录为 admin。

图 5-4
显示 cookie 值的登录模板

标头

与 cookie 类似，Web 应用程序可以将某些元数据以 HTTP 标头的形式推送到其响应中。除了预定义的 HTTP 标头类型外，响应还可以包含自定义标头。要设置自定义标头，其名称应以“X”为前缀。在示例（清单 5-9）中，操作函数在其响应中添加了一个名为“**X-Web-Framework**”的自定义标头和一个预定义标头“**Content-Language**”以及内容。

```
from fastapi.responses import JSONResponse
@app.get("/header/")
async def set_header():
content = {"message": "Hello World"}
headers = {"X-Web-Framework": "FastAPI", "Content-Language": "en-US"}
清单 5-9
设置自定义标头
```

作为对**/header** URL 的响应，浏览器仅显示**Hello World**消息。要检查标头是否正确设置，您需要查看`set_header()`函数的 Swagger 文档，如图 5-5 所示。

![](img/537660_1_En_5_Fig5_HTML.jpg)

Swagger UI 中服务器响应页面的截图。代码为 200，响应体包含消息“hello world”，并列出了 6 个 FastAPI 的响应标头。

图 5-5
响应标头

新添加的标头将出现在文档的响应标头部分。

标头参数
要从客户端请求中读取 HTTP 标头的值，请从 FastAPI 库中导入 Header 类，并将其对象用作操作函数定义中的参数。参数名称应与转换为 camel_case 格式的 HTTP 标头名称匹配。如果您尝试检索“accept-language”标头，标识符名称中的“-”（连字符）将被替换为“_”（下划线）（因为 Python 不允许使用连字符）。

如清单 5-10 所示，在应用程序代码中添加装饰器及其函数。

```
from typing import Optional
from fastapi import Header
@app.get("/read_header/")
async def read_header(accept_language: Optional[str] = Header(None)):
return {"Language": accept_language}
清单 5-10
标头参数
```

您将在响应体中收到**accept-language**标头的值（图 5-6）。

![](img/537660_1_En_5_Fig6_HTML.jpg)

Swagger UI 中服务器响应页面的截图。代码为 200，响应体包含语言值“en-US,en;q=0.9”，并列出了 4 个响应标头。

图 5-6
标头参数

响应状态码
在基于 HTTP 的客户端-服务器通信中，服务器的响应会附带一个数字状态码。它指示了客户端的请求是如何被处理的——是成功完成，还是服务器遇到了任何问题。

状态码是一个三位数字。它们被分为五类：

*   **信息响应**：状态码在 100 到 199 之间，用于“信息”。通常，它们不会被直接设置。任何带有 1XX 状态码的响应都没有响应体。

*   **成功响应**：以 2 开头的状态码表示请求已成功完成。200 是默认状态码。状态码 201 也很常见，通常用于创建新资源之后。

*   **重定向消息**：状态码在 300 到 399 之间，用于从一个 URL 端点重定向到另一个。例如，响应中包含 301，告知用户所请求资源的 URL 已永久更改。307 表示临时重定向。

*   **客户端错误响应**：4XX 代码表示客户端错误响应。最常见的是 404，表示页面未找到错误。

*   **服务器错误响应**：以 5 开头的代码表示服务器错误。例如，响应中的状态码 501 表示服务器遇到了内部错误。

如前所述，默认状态码是 200 OK。要在响应中包含任何其他代码，请在 FastAPI 的操作装饰器中使用`status_code`参数（清单 5-11）。

```
@app.get("/hello/{name}", status_code=201)
async def sayhello(name: str):
return {"message": "Hello "+name}
清单 5-11
向响应添加状态码
```

浏览器仅显示响应的内容部分。要验证响应中的状态码，我们需要查看 Swagger 文档。图 5-7 显示了带有 201 状态码的服务器响应。

![](img/537660_1_En_5_Fig7_HTML.jpg)

Swagger UI 中请求和响应页面的截图。请求 URL 位于顶部。代码为 201，响应体包含消息“hello Mark”，并列出了 4 个响应标头。

图 5-7
带有状态码的服务器响应

FastAPI 还定义了与每个数字状态码对应的状态码常量。例如，状态码 200 等同于 status.HTTP_200_OK。在代码片段（清单 5-12）中，我们使用 status.HTTP_201_CREATED 作为装饰器`status_code`参数的值。



```
from fastapi import status
@app.get("/hello/{name}", status_code=status.HTTP_201_CREATED)
async def sayhello(name: str):
return {"message": "Hello "+name}
代码清单 5-12
状态码常量
```

响应类型
如前所述，FastAPI 默认以 JSON 格式返回响应，它借助 `json-encoder` 自动转换操作函数的返回值。
`JSONResponse` 是 Response 类的子类。你可以直接返回 Response 类的对象，并指定 `media_type`，例如 `media_type="application/xml"`、`"text/html"` 等。

例如，在代码清单 5-13 中，函数将媒体类型设置为“text/html”来渲染响应。

```
from fastapi.responses import Response
app = FastAPI()
@app.get("/html/")
def get_html():
data = """

Hello World

"""
return Response(content=data, media_type="text/html")
代码清单 5-13
使用 media_type
```

为了处理各种类型的响应，FastAPI 提供了 Response 类的其他不同子类。我们来看看其中一些。

HTMLResponse

`HTMLResponse` 类派生自 Response 类，其 media_type 设置为“text/html”。因此，在前面的示例中，我们可以轻松地将 return 语句替换为：

```
return HTMLResponse(content=data)
```

你也可以通过设置操作装饰器的 `response_class` 参数来对响应进行类型转换。在代码清单 5-14 中，`response_class` 被设置为 `HTMLResponse`。

```
@app.get("/html/", response_class=HTMLResponse)
def get_html():
data = """

Hello World

"""
return Response(content=data)
代码清单 5-14
HTMLResponse
```

我们在上一章中已经非常广泛地使用 HTMLResponse 作为 `response_class` 属性来渲染模板。代码清单 5-15 是一个示例。

```
@app.get("/", response_class=HTMLResponse)
async def index(request: Request):
return templates.TemplateResponse("hello.xhtml", {"request": request})
代码清单 5-15
将 HTMLResponse 作为 response_class
```

JSONResponse

JSON 是 FastAPI 响应的默认媒体类型。如果你确定函数返回的数据可以通过 JSON 序列化，你可以直接将其传递给响应类，从而避免额外的开销（代码清单 5-16）。

```
@app.get("/json", response_class=JSONResponse)
def get_html():
data = "Hello World"
return Response(content=data)
代码清单 5-16
JSONResponse
```

FastAPI 还支持 `ORJSONResponse`（一种更快的 JSON 响应替代方案）和 `UJSONResponse` 类型。

StreamingResponse
这是一种特殊类型的 Response 对象，它接受一个异步生成器或普通生成器，并将其 yield 的内容作为响应进行流式传输。
在 Python 中，生成器是一个产生迭代器的函数，每次遇到 `yield` 语句时，迭代器中的下一个值就会被提供给调用环境。因此，它会流式传输迭代器中的一系列值。

在示例（代码清单 5-17）中，generator() 函数是一个协程，它 yield 出一系列数字，这些数字由操作函数作为应用程序的响应进行流式传输。

```
async def generator():
for i in range(1,11):
yield "Line {}\n".format(i)
@app.get("/")
async def main():
return StreamingResponse(generator())
代码清单 5-17
生成器的 StreamingResponse
```

在客户端浏览器上，你将看到流式传输的行号显示。
磁盘文件可以充当流。Python 的文件对象是一个迭代器。你可以创建一个生成器函数，从文件对象中返回一个迭代器。每次执行 `yield` 语句时，它都会流式传输文件中的下一行。这对于较大的文件特别有用，因为无需先将整个文件读入内存。相反，将生成器函数传递给 `StreamingResponse`，然后返回它。

代码清单 5-18 中的代码有一个 `readfile()` 生成器，它从文件中 yield 出行。这个生成器被 `StreamingResponse` 使用。

```
file="large_file.txt"
@app.get("/")
def index():
def readfile():
with open(file, mode="rb") as f:
yield from f
return StreamingResponse(readfile(), media_type="text/plain")
代码清单 5-18
来自文件的 StreamingResponse
```

你甚至可以返回 MP4 视频字节流作为响应。只需将 `media_type` 更改为 **video/mp4** 即可。

FileResponse
请注意，返回文件对象的 `open()` 函数不支持 async 和 `await`。因此，前面示例中的操作函数不是协程，而是一个普通函数。

`FileResponse` 类更适合将文件作为应用程序的响应进行流式传输。实例化 `FileResponse` 对象时，可以提供一些额外的参数：

*   **path**：要流式传输的文件的路径。

*   **headers**：如果需要，可以包含任何自定义标头。

*   **media_type**：一个指定媒体类型的字符串。如果未指定，则根据文件名确定媒体类型。

*   **filename**：如果设置，这将包含在 Content-Disposition 响应中。

在示例（代码清单 5-19）中，Uvicorn 服务器在客户端浏览器上流式传输视频内容。

```
from fastapi.responses import FileResponse
file="wildlife.mp4"
@app.get("/", response_class=FileResponse)
async def index():
return file
代码清单 5-19
FileResponse 示例
```

启动服务器并访问 http://localhost:8000/ URL。视频开始在浏览器中播放。视频截图如图 5-8 所示。

![](img/537660_1_En_5_Fig8_HTML.jpg)

视频截图显示马匹在海滩上奔驰。上方浏览器窗口中的 URL 是 localhost 8000。

图 5-8
使用 FileResponse 流式传输视频

RedirectResponse
HTTP 中的重定向机制（称为 HTTP 重定向）是一种特殊的响应。它要么用于在站点维护或停机期间重定向用户（这是临时重定向），要么用于在更改站点 URL 等情况下的永久重定向。
重定向响应的状态码以 3 开头。在 FastAPI 中，`RedirectResponse` 类实现了 HTTP 重定向。默认情况下，其状态码为 **307**——表示临时重定向。
让我们通过代码清单 5-20 中的示例来看看 `RedirectResponse` 的用法。
这里，我们有一个 index() 函数，它渲染一个登录表单网页模板。但是，表单脚本正在修改中，因此需要阻止用户访问它，而应将其引导至另一个 URL，指示该页面不可用。

`index()` 操作函数如代码清单 5-20 所示。

```
from fastapi import FastAPI, Request
from fastapi.responses import HTMLResponse
from fastapi.responses import Response, RedirectResponse
from fastapi.templating import Jinja2Templates
template = Jinja2Templates(directory="templates")
app = FastAPI()
@app.get("/", response_class=HTMLResponse)
async def index(request: Request):
return RedirectResponse("/redirect")
return template.TemplateResponse("form.xhtml",
{"request": request})
代码清单 5-20
RedirectResponse 示例
```

注意对 `RedirectResponse` 的调用（加粗显示），其中包含原始请求要转向的 URL **（“/redirect”）**。代码清单 5-21 包含了 `redirected()` 操作函数。

**“/redirect”** 在 `@app.get()` 装饰器内部用于重定向后的操作函数。

```
@app.get("/redirect")
def redirected(request:Request):
return "The page you are looking for is temporarily unavailable"
代码清单 5-21
重定向页面
```


好的，作为一名高级文档工程师和翻译员，我将严格遵循您提供的注意事项和示例，将给定的英文文本翻译成中文。


因此，当客户端访问 `http://localhost:8000/` 意图获取登录表单时，应用程序会将其重定向到显示“暂时不可用”消息的页面。

你可以创建自己的自定义响应类，作为 `Response` 类的子类。`FastAPI` 对象在实例化时可以使用 `default_response_class` 来指定哪种类型的响应应该是应用程序的默认响应。

总结
在本章中，你了解了 FastAPI 应用程序可以返回的不同类型的响应。
本章还解释了在响应中包含 Cookie 和 Header 的机制。
在下一章中，你将学习如何在 FastAPI 应用程序中使用数据库。

6. 使用数据库

到目前为止，你一定已经明白 FastAPI 应用程序由各种操作函数组成。每个操作函数都由其映射到的相应 HTTP 方法装饰器调用。HTTP 方法 POST、GET、PUT 和 DELETE 分别用于创建资源、检索服务器上的一个或多个资源，以及更新或删除一个或多个资源。

为了执行持久化的 CRUD 操作，应用程序需要与数据存储和检索系统进行交互。应用程序通常使用关系数据库作为后端。然而，现代 Web 应用程序需要能够处理海量数据并具有动态模式的数据库，通常称为 NoSQL 数据库。在本章中，我们的目标是理解 FastAPI 如何与关系数据库和 NoSQL 数据库交互。

本章涵盖以下主题：

*   DB-API
*   `aiosqlite` 模块
*   `SQLAlchemy`
*   `SQLAlchemy` 中的 `async`
*   用于 MongoDB 的 `PyMongo`
*   用于 MongoDB 的 `Motor`

DB-API
Python 代码几乎可以与任何类型的关系数据库（例如 SQLite、MySQL、PostgreSQL、Oracle 等）进行通信。它需要一个与 DB-API 标准兼容的特定于数据库的驱动程序接口。这确保了执行数据库操作的功能对于任何类型的数据库都是统一的。因此，如果开发人员决定更改后端数据库，则只需要进行最少的更改。

为了理解 FastAPI 如何处理数据库，我们将使用 **SQLite**。它是一个轻量级、无服务器的数据库，并且在 Python 的标准库中以 `sqlite3` 模块（DB-API 的参考实现）的形式提供内置支持。不过，对于其他关系数据库，你需要安装相应的数据库驱动程序，例如用于 MySQL 的 `mysqlclient` 或用于 PostgreSQL 的 `Psycopg`。

在本节中，我们将构建一个 FastAPI 应用程序，用于对 SQLite 数据库中的 **Books** 表执行 CRUD 操作。

创建 Books 表

该过程的第一步是与数据库建立连接并获取 Connection 对象。为此，请使用 `connect()` 函数（清单 6-1）。

```
import sqlite3
conn=sqlite3.connect("mydata.sqlite3")
Listing 6-1
连接到 SQLite
```

`connect()` 函数的字符串参数是代表数据库的文件。如果 **mydata.sqlite3** 数据库尚不存在，它将被创建。

为了执行数据库操作，我们需要一个数据库 `cursor` 来处理所有查询事务（清单 6-2）。

```
cur=conn.cursor()
Listing 6-2
Cursor 对象
```

调用此 cursor 对象的 `execute()` 方法。其字符串参数包含要由 SQL 引擎执行的 SQL 查询。我们的示例所需的 Books 表由清单 6-3 中的代码创建。

```
def init_db():
conn=sqlite3.connect("mydata.sqlite3")
cur=conn.cursor()
qry='''
SELECT count(name) FROM sqlite_master WHERE type='table'
AND name='Books'
'''
cur.execute(qry)
if cur.fetchone()[0]==0: #如果表不存在
qry='''
CREATE TABLE IF NOT EXISTS Books (
id INTEGER (10) PRIMARY KEY,
title STRING (50),
author STRING (20),
price INTEGER (10),
publisher STRING (20)
);
'''
cur.execute(qry)
conn.close()
init_db()
Listing 6-3
创建 Books 表
```

`init_db()` 函数在 Books 表不存在时创建它。我们将 title、author 和 publisher 定义为字符串字段，将 price 定义为整数字段。

如何验证 Books 表是否真的创建成功？你可以通过多种方式验证。你可以使用任何可用的 SQLite GUI 工具（例如 **SQLite Studio**）。如果你更喜欢使用 **VS Code** 构建应用程序，那么安装 **SQLite Viewer 扩展** 是个好主意。然而，最简单的方法是打开 SQLite shell（清单 6-4），打开数据库，并检查 Books 表的模式。

```
sqlite> .open mydata.sqlite3
sqlite> .tables
Books
sqlite> .schema Books
CREATE TABLE Books (
id INTEGER (10) PRIMARY KEY,
title STRING (50),
author STRING (20),
price INTEGER (10),
publisher STRING (20)
);
Listing 6-4
SQLite shell
```

数据库现已创建，让我们对其执行进一步的操作。

插入新书

如前所述，POST 方法用于创建新资源，在本例中是在 Books 表中添加新的图书数据。为了在请求体中包含数据，`Pydantic` 模型声明如清单 6-5 所示。

```
from pydantic import BaseModel
class Book(BaseModel):
id: int
title: str
author: str
price: int
publisher: str
Listing 6-5
作为 Pydantic 模型的 Book 类
```

POST 操作函数使用 Book 模型的一个对象作为参数。此外，该函数还需要数据库上下文——`connection` 和 `cursor` 对象——以便能够执行 INSERT 操作。它们可以被视为操作函数的依赖项。
请注意，操作函数不会被显式调用，而是在客户端输入匹配的 URL 时被触发。因此，应该有一种机制来传递要包含到操作函数中的参数（路径、查询或请求体参数除外）。`Depends()` 函数有助于注入所需的依赖项。（我们将在本书后面详细讨论这个概念。）

让我们定义 `get_cursor()` 函数（清单 6-6），它生成一个包含我们数据库的连接和 cursor 对象的元组。

```
from fastapi import Depends
def get_cursor():
conn=sqlite3.connect("mydata.db")
conn.row_factory = sqlite3.Row
cur=conn.cursor()
yield (conn,cur)
Listing 6-6
依赖函数
```

现在我们可以定义我们的 POST 操作函数了。它使用 Pydantic 模型属性，并通过注入的依赖项借助可用的 cursor 对象执行 **INSERT** 查询。

清单 6-7 包含一个 `add_book()` 函数，该函数接收请求体作为 Pydantic 模型对象，并在参数化的 INSERT 查询中使用其属性，以便在 Books 表中添加新行。

```
from fastapi import FastAPI, Depends, Body
app=FastAPI()
@app.post("/books")
def add_book(book: Book, db=Depends(get_cursor)):
id=book.id
title=book.title
author=book.author
price=book.price
publisher=book.publisher
cur=db[1]
conn=db[0]
ins="INSERT INTO books VALUES (?,?,?,?,?)"
cur.execute(ins,(id,title,author,price,publisher))
conn.commit()
return "Record successfully added"
Listing 6-7
POST 操作 – SQLite
```



请求体可以通过 HTML 表单或任何 HTTP 客户端填充。让我们像本书一直做的那样，使用 Swagger UI 来测试这个路由。启动 Uvicorn 服务器，展开`add_book()`函数。输入一些测试数据并执行该函数（图 6-1）。

![](img/537660_1_En_6_Fig1_HTML.jpg)

Swagger UI 中 POST 选项窗口的截图。请求体包含一段代码，将 id 赋值为 1，title 赋值为 Programming Basics，author 赋值为 Robert Ciesla，price 赋值为 40，publisher 赋值为 Apress。未列出任何参数。

图 6-1
用于 POST 操作的 Swagger UI

继续添加几本书。我们可以在 SQLite 终端中检查 Books 表中的记录，如代码清单 6-8 所示。

```
sqlite> select * from Books;
id       title               author         price    publisher
-------  ------------------  -------------  -------  ----------
1        Programming Basics  Robert Ciesla  40       Apress
2        Decoupled Django    Valentino Gag  30       Apress
3        Pro Python          Marty Alchin   37       Apress
Listing 6-8
示例 Books 数据
```

注意，价格单位是欧元！

选择所有书籍
如我们所知，`@app.get()`装饰器映射到一个操作函数，用于读取所有记录以及获取其唯一 ID 作为路径参数传递的特定记录的详细信息。

首先，让我们开发一个由`@app.get("/books")`装饰的函数。代码清单 6-9 中的`get_books()`函数很直接。它执行“**select * from Books;**”查询并将查询集返回给客户端。

```
@app.get("/books")
def get_books(db=Depends(get_cursor)):
cur=db[1]
conn=db[0]
cur.execute("select * from Books;")
books=cur.fetchall()
return books
Listing 6-9
GET 操作 – SQLite：所有书籍
```

http://localhost:8000/books URL 以字典对象列表的形式显示 JSON 响应（代码清单 6-10），每个字典对应一本书的详细信息。

```
[
{
"id": 1,
"title": "Programming Basics",
"author": "Robert Ciesla",
"price": 40,
"publisher": "Apress"
},
{
"id": 2,
"title": "Decoupled Django",
"author": "Valentino Gagliardi",
"price": 30,
"publisher": "Apress"
},
{
"id": 3,
"title": "Pro Python",
"author": "Marty Alchin",
"price": 37,
"publisher": "Apress"
}
]
Listing 6-10
书籍列表
```

选择单本书

URL 路径**“/books/1”**表示客户端想要获取 ID=1 的书籍的详细信息。路径参数在`@app.get()`装饰器中被捕获，并传递给`get_book()`函数，如代码清单 6-11 所示。它还需要作为依赖项提供的连接上下文。

```
@app.get("/books/{id}")
def get_book(id: int, db=Depends(get_cursor)):
cur=db[1]
conn=db[0]
cur.execute("select * from Books where id=?",(id,))
book=cur.fetchone()
return book
Listing 6-11
GET 操作 – SQLite：单本书
```

该函数执行参数化的 SELECT 查询。通过调用游标对象的`fetchone()`方法获取查询集中的第一行，并将其作为响应返回给客户端。使用 http://localhost:8000/books/1，浏览器将显示表中的第一行。

更新一本书

代码清单 6-12 描述了 UPDATE 查询的 SQL 语法。

```
UPDATE table_name SET col1=val1, col2=val2,.., colN=valN WHERE [expression];
Listing 6-12
SELECT 查询语法

```

让我们定义`update_book()`函数，该函数内部调用此查询（代码清单 6-13）。要更新的书籍的 ID 作为路径参数传递给`@app.put()`装饰器。该函数使用一个 body 参数来接受书籍的新价格。

```
@app.put("/books/{id}")
def update_book(id:int, price:str=Body(), db=Depends(get_cursor)):
cur=db[1]
conn=db[0]
qry="UPDATE Books set price=? where id=?"
cur.execute(qry,(price, id) )
conn.commit()
return "Book updated successfully"
Listing 6-13
PUT 操作 – SQLite
```

将 http://localhost:8000/books/1 作为 URL 发出，并通过 Swagger UI 提交新价格。记录将相应更新。如果在 SQLite shell 中运行 SELECT 查询，它应该显示价格已更新的书籍。

删除一本书

按照惯例，HTTP DELETE 方法用于从服务器移除资源的表示。路径装饰器的 URL 路径模式是**"/books/{id}"**，如代码清单 6-14 所示。ID 被传递给`del_book()`函数。此函数执行 DELETE 查询。

```
@app.delete("/books/{id}")
def del_book(id:int, db=Depends(get_cursor)):
cur=db[1]
conn=db[0]
cur.execute("delete from Books where id=?",(id,))
conn.commit()
return "Book deleted successfully"
Listing 6-14
DELETE 操作 – SQLite
```

在浏览器中输入 http://localhost:8000/books/1。检查 SQLite shell 中 SELECT 查询的输出（或访问**/books**路由）以确认表中相应行已被成功删除。

aiosqlite 模块

你可能已经注意到，前面示例中的操作函数不是协程（协程是在定义开头带有`async`关键字的 Python 函数）。原因是 Python 标准库中的 sqlite3 模块不支持`asyncio`。它的异步兼容替代品是`aiosqlite`模块。由于它不是标准库的一部分，我们需要使用 PIP 工具安装它：

```
pip3 install aiosqlite
```

`aiosqlite`模块的详细文档可以在[`https://aiosqlite.omnilib.dev/en/latest/`](https://aiosqlite.omnilib.dev/en/latest/)找到。该模块中的函数和方法与 sqlite3 模块的命名法相同。但是，它们是异步执行的。因此，连接和游标对象是通过代码清单 6-15 中的语句获得的。

```
conn=await aiosqlite.connect("mydata.sqlite3")
cur=await conn.cursor()
Listing 6-15
使用 aiosqlite 连接 SQLite
```

`execute()`方法以及从查询集中获取行的方法也是`await`able 的（代码清单 6-16）。

```
await conn.execute('SELECT * FROM books)
row = await cur.fetchone()
rows = await cur.fetchall()
Listing 6-16
异步获取方法
```

让我们更改上一节示例中的所有函数，以便它们可以被异步调用。

代码清单 6-17 给出了`get_cursor()`函数的**协程**版本，它将数据库上下文对象注入到操作函数中。

```
import aiosqlite
async def get_cursor():
conn=await aiosqlite.connect("mydata.sqlite3")
conn.row_factory = aiosqlite.Row
cur=await conn.cursor()
yield (conn,cur)
Listing 6-17
异步依赖函数
```

将`async`关键字添加到 POST 操作函数`add_book()`的定义中，如代码清单 6-18 所示。执行**INSERT**查询的语句和对`commit()`的调用都有一个`await`前缀。

```
@app.post("/books")
async def add_book(book: Book, db=Depends(get_cursor)):
id=book.id
title=book.title
author=book.author
price=book.price
publisher=book.publisher
cur=db[1]
conn=db[0]
ins="INSERT INTO books VALUES (?,?,?,?,?)"
await cur.execute(ins,(id,title,author,price,publisher))
await conn.commit()
return "Record successfully added"
Listing 6-18
POST 操作 – aiosqlite
```

同样，其他操作函数（`get_books()`、`update_book()`和`del_book()`）的协程版本可以很容易地构建出来。该应用程序的**aiosqlite**版本的完整代码可以在本书的代码仓库中找到。



SQLAlchemy
前面示例中的 CRUD 操作是在 SQLite 数据库上使用 `sqlite3` 和 `aiosqlite` 模块完成的。对于其他数据库，你需要使用相应的 DB-API 兼容模块（例如，`pymysql` 用于 `mysql`，`aiomysql` 是其兼容 `asyncio` 的版本）。在路径操作函数内部，你基本上是利用请求数据来构建 SQL 查询并执行它。有时，这可能是一项繁琐的任务。各种 ORM（**对象关系映射器**）让开发者的工作变得轻松。

当需要在 Python 程序中使用关系型数据库时，你会面临两个挑战。首先，你必须精通 SQL 语法。其次，需要将数据从 Python 环境转换为 SQL 数据类型。SQL 数据类型本质上是标量（数字、字符串等），而在 Python 中，你拥有可能包含多个基本数据类型的对象。

ORM 技术有助于在这些不兼容的类型系统之间转换数据。ORM 中的**对象**一词指的是 Python 类的对象。你可能还记得，在关系型数据库理论中，表被称为**关系**。一个 Python 类被映射到数据库中具有相应结构的表。因此，映射类的每个对象都反映为数据库表中的一行。

ORM 库使你能够根据面向对象原则操作对象数据。相应的 SQL 语句将由 ORM 发出，CRUD 操作将在后台完成。因此，作为 Python 开发者，你无需编写任何 SQL 查询！

**SQLAlchemy** 是一个非常流行的 SQL 工具包和对象关系映射器 API。在我们的示例中，我们一直在对 Books 表执行 CRUD 操作。使用 SQLAlchemy，我们将拥有一个 Books 类，并通过其对象执行 CRUD 操作。

在继续之前，必须注意 SQLAlchemy 内部使用相应数据库类型的 DB-API 驱动模块。这意味着用于 SQLite 数据库的 SQLAlchemy 会使用已存在的 `sqlite3` 模块。但用于 MySQL 的 SQLAlchemy 需要安装 `pymysql` 或 `mysqlclient` 模块。用于连接数据库的 URI 会引用此模块。例如，SQLite 数据库的 URI 是 **sqlite:///./mydata.sqlite3**，而 MySQL 数据库的 URI 是 **mysql+pymysql://root: root@localhost/mydata**。可以回想一下，SQLite 是一个无服务器数据库，因此不需要用户凭证，但对于 MySQL，必须指定用户凭证以及服务器地址。

对 SQLAlchemy 的详细讨论超出了本书的范围。这里简要说明涉及的步骤：

1.  **连接数据库**

`create_engine()` 建立与数据库的连接。数据库由 **SQLALCHEMY_DATABASE_URL** 常量引用（清单 6-19）。它本质上类似于 Connection 对象。

2.  **ORM 模型**

接下来，我们声明一个继承 `declarative_base` 类的 Books 类（清单 6-20）。Books 类的类属性对应于映射到的数据库表的期望结构。表的名称可以显式指定为 `__tablename__`。

```
from sqlalchemy import create_engine
from sqlalchemy.dialects.sqlite import *
SQLALCHEMY_DATABASE_URL = "sqlite:///./mydata.sqlite3"
engine = create_engine(
SQLALCHEMY_DATABASE_URL, connect_args={"check_same_thread": False})
清单 6-19
SQLAlchemy 引擎对象
```

```
from sqlalchemy.ext.declarative import declarative_base
Base = declarative_base()
from sqlalchemy import Column, Integer, String
class Books(Base):
__tablename__ = 'book'
id = Column(Integer, primary_key=True, nullable=False)
title = Column(String(50), unique=True)
author = Column(String(50))
price = Column(Integer)
publisher = Column(String(50))
Base.metadata.create_all(bind=engine)
清单 6-20
作为 ORM 模型的 Books 类
```

`create_all()` 函数会为所有声明的类创建相应的表。我们只有一个 Books 类，映射到 book 表。

3.  **会话对象**

会话类似于游标对象。它是正在使用的数据库的句柄。所有数据库操作都通过此会话对象完成。`Sessionmaker()` 函数在清单 6-21 中返回会话类。

```
from sqlalchemy.orm import sessionmaker, Session
session = sessionmaker(autocommit=False, autoflush=False, bind=engine)
清单 6-21
会话对象
```

你可能还记得，我们需要将数据库上下文注入到 FastAPI 应用程序的路径操作函数中。我们将使用清单 6-22 中的函数将会话对象注入到所有操作函数中。

4.  **Pydantic 模型**

应用程序的 SQLAlchemy 部分在前三个步骤后就结束了。对于 FastAPI 应用，我们需要一个 Pydantic 模型类，其结构与 ORM 类匹配。清单 6-23 提供了 Book 类的定义。

```
def get_db():
db = session()
try:
yield db
finally:
db.close()
清单 6-22
SQLAlchemy 的依赖函数
```

```
from pydantic import BaseModel
class Book(BaseModel):
id: int
title: str
author:str
price:int
publisher: str
class Config:
orm_mode = True
清单 6-23
Book Pydantic 模型
```

`BaseModel` 配置中的 `orm_mode=True` 设置允许你将 Pydantic 模型对象转换为 SQLAlchemy 对象，反之亦然。
现在，我们将为 POST、GET、PUT 和 DELETE 方法开发路径操作函数。我们将使用与之前示例中相同的 URL 路径端点：

1.  **@app.post()**

你知道 INSERT 操作是由 HTTP POST 方法执行的。为此，使用 Book Pydantic 模型作为 `response_model`，并将其对象作为 `add_book()` 函数的响应体参数，如清单 6-24 所示。

*   POST /books

*   GET /books

*   GET /books/{id}

*   PUT /books/{id}

*   DELETE /books/{id}

```
from fastapi import FastAPI, Depends
from typing import List
app=FastAPI()
@app.post('/books', response_model=Book)
def add_book(b1: Book, db: Session = Depends(get_db)):
bkORM=Books(**b1.dict())
db.add(bkORM)
db.commit()
db.refresh(bkORM)
return "Book added successfully"
清单 6-24
POST 操作 – SQLAlchemy
```

Pydantic 模型对象可以直接解包到 SQLAlchemy 对象中，其 `add()` 方法会在数据库表中插入新行。使用相同的数据插入记录（清单 6-8）。

2.  **@app.get()**

此装饰器与 `get_books()` 函数关联。借助数据库会话对象，查询模型并检索所有当前可用的对象。集合作为 Book（Pydantic `BaseModel`）列表返回。

清单 6-25 还包含了 `get_book()` 函数的代码。URL 中的路径参数解析要检索的对象的 ID。该函数从 Books 模型中获取具有给定 ID 的对象，并将其作为响应返回。

3.  **@app.put()**


好的，作为一名高级文档工程师和翻译员，我将严格遵循您提供的注意事项和示例，将给定的英文文本翻译成中文。


为了执行更新操作，我们将待更新对象的 ID 作为路径参数传递，并将新价格作为主体参数传递。清单 6-26 中的 `update_book()` 函数按照上一步骤中的方式获取对象，并通过将请求体中的新值赋给它来更新价格。

```
@app.get('/books', response_model=List[Book])
def get_books(db: Session = Depends(get_db)):
recs = db.query(Books).all()
return recs
@app.get('/books/{id}', response_model=Book)
def get_book(id:int, db: Session = Depends(get_db)):
return db.query(Books).filter(Books.id == id).first()
清单 6-25
GET 操作 – SQLAlchemy
```

1.  **@app.delete()**

DELETE 操作相当直接（清单 6-27）。`del_book()` 函数从 URL 接收 ID，并对检索到的对象执行 `delete()` 方法。

```
@app.put('/books/{id}', response_model=Book)
def update_book(id:int, price:int=Body(), db: Session = Depends(get_db)):
bkORM = db.query(Books).filter(Books.id == id).first()
bkORM.price=price
db.commit()
return bkORM
清单 6-26
PUT 操作 – SQLAlchemy
```

```
@app.delete('/books/{id}')
def del_book(id:int, db: Session = Depends(get_db)):
try:
db.query(Books).filter(Books.id == id).delete()
db.commit()
except Exception as e:
raise Exception(e)
return "book deleted successfully"
清单 6-27
GET 操作 – SQLAlchemy
```

你可以从代码仓库中获取本节所述示例的完整代码并进行尝试。

SQLAlchemy 中的 `async`
SQLAlchemy ORM 尚未完全支持异步操作。最新版本的 SQLAlchemy（版本 1.4.40）确实具有此功能，但尚处于实验阶段。此外，它尚未扩展到所有类型的数据库。
然而，SQLAlchemy 的另一个分支——称为 **SQLAlchemy Core**——可用于借助 `databases` 模块执行异步数据库操作。
SQLAlchemy Core 包使用以模式为中心的 SQL **表达式语言**。在本节中，我们将简要探讨如何使用表达式语言处理 SQL 查询。

databases 模块

`databases` 模块与 DB-API 标准略有不同。它提供了用于连接数据库、执行查询和获取表数据的函数。这些函数支持 `async/await`。我们需要使用 PIP 安装程序安装 databases 模块：

```
pip3 install databases
```

databases 模块为 PostgreSQL、MySQL 和 SQLite 提供了 `asyncio` 支持。它使用 SQLAlchemy Core 表达式语言来构建 SQL 查询。
你还需要安装与 asyncio 兼容的驱动程序——PostgreSQL 的 `asyncpg` 和 `aiopg`，MySQL 的 `aiomysql` 和 `asyncmy`，以及 SQLite 数据库的 `aiosqlite`。我们在本章前面已经使用过 `aiosqlite` 模块。

要建立与 SQLite 数据库的连接，请导入 databases 模块，设置 Database 对象，并在协程内部调用其 `connect()` 方法（清单 6-28）。

```
import databases
DATABASE_URL = "sqlite:///./mydata.sqlite3"
db = databases.Database(DATABASE_URL)
async def connection():
await db.connect()
清单 6-28
使用 databases 模块进行连接
```

接下来，我们如何在此数据库中创建表？使用 SQLAlchemy 的表达式语言，我们可以使用 Python 代码表示关系数据库结构和表达式。

Core 表达式语言

Engine 类提供了数据库连接和行为的来源。Engine 类的对象使用 `create_engine()` 函数实例化（清单 6-29）。

```
import sqlalchemy
DATABASE_URL = "sqlite:///./mydata.sqlite3"
engine = sqlalchemy.create_engine(DATABASE_URL,
connect_args={"check_same_thread": False})
清单 6-29
Engine 对象
```

在 SQLAlchemy Core 中，`Metadata` 类的对象是 Table 对象及其关联模式构造的集合（清单 6-30）。

```
metadata = sqlalchemy.MetaData()
清单 6-30
MetaData 对象
```

使用清单 6-31 中的代码将 booklist 表添加到 metadata 对象中。

```
booklist = sqlalchemy.Table(
"booklist",
metadata,
sqlalchemy.Column("id", sqlalchemy.Integer, primary_key=True),
sqlalchemy.Column("title", sqlalchemy.String),
sqlalchemy.Column("author", sqlalchemy.String),
sqlalchemy.Column("price", sqlalchemy.Integer),
sqlalchemy.Column("publisher", sqlalchemy.String),
)
metadata.create_all(engine)
清单 6-31
Table 对象
```

`create_all()` 方法创建 metadata 中所有可用的表。

正如我们在前几节中所做的那样，定义一个将 Database 对象注入到路径操作函数中的协程。清单 6-32 定义了 `get_db()` 协程。

```
async def get_db():
db = databases.Database(DATABASE_URL)
await db.connect()
yield db
清单 6-32
异步依赖函数
```

Table 类方法
在我们尝试开发 FastAPI 应用及其路径操作之前，我们需要了解如何使用 Core 表达式语言执行 CRUD 操作。`sqlalchemy` 模块中的 Table 类具有用于执行插入、选择、更新和删除操作的相应方法。

`insert()` 方法返回 SQL **INSERT** 查询的字符串表示形式，该查询随后使用 `execute()` 函数运行（清单 6-33）。

```
query=table.insert().values(field1=value1, field2=value2, ...)
db.execute(query)
清单 6-33
Table 类的 Insert 方法
```

Table 类的 `select()` 方法构造 SELECT 查询。要检索查询集中的一条或所有记录，请根据清单 6-34 中的语法使用 `fetch_one()` 或 `fetch_all()` 函数。

```
query=table.select().where(condition)
rows=db.fetch_all(query)
row=db.fetch_one(query)
清单 6-34
Table 类的 Fetch 方法
```

`update()` 方法在内部发出与 SQL 中相同的 **UPDATE** 查询（清单 6-35）。

```
query=table.update().where(condition).values(field1,value1, ..)
db.execute(query)
清单 6-35
Table 类的 Update 方法
```

最后，`delete()` 方法有助于形成 **DELETE** 查询（清单 6-36）。

```
query=table.delete().where(condition)
db.execute(query)
清单 6-36
Table 类的 Delete 方法
```

这给出了数据库表操作的一般语法。当我们开发 FastAPI 应用的路径操作时，我们将看到这些函数的实际应用。

FastAPI 路径操作
其余步骤与我们之前几节所做的相同。我们的 Pydantic 模型保持不变。让我们从 POST 操作开始。`add_book()` 函数现在是一个协程。（请注意，我们将使用与之前几节相同的 URL 端点和操作函数。）

与前面的章节一样，post 操作函数（实际上是一个协程）使用由 Pydantic 模型对象填充的响应体参数，并将其属性用作要插入的新行的值。清单 6-37 包含了 `add_book()` 协程的代码。

```
@app.post("/books", response_model=Book)
async def add_book(b1: Book, db=Depends(get_db)):
query = booklist.insert().values(id=b1.id, title=b1.title,
author=b1.author, price=b1.price, publisher=b1.publisher)
await db.execute(query)
return "Book added successfully"
清单 6-37
POST 操作 – SQLAlchemy Core
```

请注意，对 `execute()` 的调用是异步的，因为它以 `await` 关键字为前缀。按照前面章节的方式将数据插入表中。



当收到针对 **/books** URL 的 GET 请求时，会调用 `get_books()` 协程（清单 6-38）。它仅返回通过 `select()` 方法获取的查询集。

```
@app.get("/books", response_model=List[Book])
async def get_books(db=Depends(get_db)):
query = booklist.select()
return await db.fetch_all(query)
Listing 6-38
GET 操作 – SQLAlchemy Core – 所有书籍
```

要从表中检索特定记录，需要将其 **id**（即表的主键）作为路径参数传递。在 `get_book()` 协程内部（清单 6-39），当调用 `select()` 方法时，**id** 成为 where 子句的条件。它会获取相应的行，并将其作为响应返回。

```
@app.get("/books/{id}")
async def get_book(id: int, db=Depends(get_db)):
query=booklist.select().where(booklist.c.id==id)
return await db.fetch_one(query)
Listing 6-39
GET 操作 – SQLAlchemy Core – 单本书籍
```

PUT 操作由 `update_book()` 协程处理，如清单 6-40 所示。由于我们打算更新特定记录的价格，因此其 id 作为路径参数包含在 URL 中，而新价格则作为主体参数。

```
@app.put("/books/{id}")
async def update_book(id:int, new_price:int=Body(), db=Depends(get_db)):
query=booklist.update().where(booklist.c.id==id).values(price=new_price)
await db.execute(query)
return "Book updated successfully"
Listing 6-40
PUT 操作 – SQLAlchemy Core
```

`update()` 方法使用路径参数 **id** 来应用 **where** 子句中的过滤器。

最后，`del_book()` 协程被映射到 **DELETE** 操作装饰器（清单 6-41）。它从路径中解析出主键，并调用表类的 `delete()` 方法，如清单 6-41 所示。

```
@app.delete("/books/{id}")
async def del_book(id:int, db=Depends(get_db)):
query=booklist.delete().where(booklist.c.id==id)
Listing 6-41
DELETE 操作 – SQLAlchemy Core
```

通过这种方式，在 FastAPI 应用程序中，借助 SQLAlchemy Core 表达式语言，在 SQLite 数据库上异步处理路径操作。
本节中的所有代码片段都整合在一个完整的 Python 源代码中，该源代码位于本书的代码仓库中。

PyMongo for MongoDB
到目前为止，本章我们学习了如何使用关系数据库（以 SQLite 为例）作为 FastAPI 应用的后端。在本节中，我们将学习使用 MongoDB 数据库。
MongoDB 是一个无模式、面向文档的 **NoSQL** 数据库。它以 **BSON** 格式存储半结构化文档——这是一种类似 JSON 文档的二进制序列化格式。MongoDB 数据库中的文档是一组键值对——类似于 Python 字典对象。一个或多个这样的文档存储在一个集合中。打个比方，你可以将 MongoDB 中的集合视为关系数据库中的表，而文档则类似于基于 SQL 的关系数据库表中的单行。

MongoDB 社区版可在 [`www.mongodb.com/download-center/community`](http://www.mongodb.com/download-center/community) 下载并安装。
假设 MongoDB 安装在 Windows 的 e:\mongodb 文件夹中，请使用清单 6-42 中的命令从命令终端启动 MongoDB 服务器。

```
E:\mongodb\bin>mongod
..
waiting for connections on port 27017
Listing 6-42
启动 MongoDB 服务器
```

现在，您可以通过在另一个终端中使用 Mongo 命令启动 MongoDB shell 来与 MongoDB 服务器交互：

```
E:\mongodb\bin>mongo
MongoDB shell version v4.0.6
connecting to: mongodb://127.0.0.1:27017/?gssapiServiceName=mongodb
Implicit session: session { "id" : UUID("eda5ab88-8ee3-49dd-8469-1545650f68b1") }
MongoDB server version: 4.0.6
Welcome to the MongoDB shell.
For interactive help, type "help".
..
..
>
```

MongoDB 查询语言基于 JavaScript。可以使用 MongoDB 查询来添加数据库、集合和文档。

除了使用查询语法，您还可以使用名为 MongoDB **Compass** 的 GUI 工具。要开始使用它，首先与已运行的 MongoDB 服务器建立连接。图 6-2 显示了“新建连接”对话框屏幕，您需要在此处提供 **localhost** 作为主机名，**27017** 作为端口号。

![](img/537660_1_En_6_Fig2_HTML.jpg)

MongoDB Compass GUI 窗口的屏幕截图。菜单栏包含连接、视图和帮助选项。左侧面板包含新建连接、收藏夹和最近选项。右侧的新建连接屏幕包含主机名和端口的文本框、SRV 记录的滑块按钮以及身份验证的下拉菜单，底部是连接按钮。

图 6-2
MongoDB Compass

一旦成功建立连接，您将看到服务器上的数据库列表（图 6-3）。

![](img/537660_1_En_6_Fig3_HTML.jpg)

建立连接后 MongoDB Compass 窗口的屏幕截图。左侧面板在本地列下列出了主机名、集群和 MongoDB 版本。右侧的表格列出了 5 个数据库名称及其对应的存储大小、集合和索引。

图 6-3
Compass 中显示的 MongoDB 服务器上的数据库

对于关系数据库，我们需要使用符合 DB-API 的驱动程序模块。对于 SQLite，我们使用了 `sqlite3` 和 `aiosqlite` 模块进行异步访问。类似地，我们需要在 Python 应用程序和 MongoDB 之间使用一个接口。`PyMongo` 是 MongoDB 的官方 Python 驱动程序。可以使用 PIP 工具轻松安装它：

```
pip3 install pymongo
```

该模块中 `MongoClient` 类的对象用于建立与 MongoDB 服务器的连接。您可以使用清单 6-43 中的函数创建一个新的数据库及其中的集合。

```
def get_collection():
client=MongoClient()
DB = "mydata"
coll = "books"
bc=client[DB][coll]
yield bc
Listing 6-43
用于注入 Collection 对象上下文的函数
```

实际上，我们将使用此函数将 `Collection` 对象作为依赖项注入到 FastAPI 应用的应用路由中。
我们将使用与前几节相同的 Pydantic 模型、相同的 URL 端点和相同的路径操作函数。

`add_book()` 函数（清单 6-44）从请求体中读取 Pydantic 模型对象。PyMongo `Collection` 对象的 `insert_one()` 方法向集合中添加一个新文档。Pydantic 对象的字典表示形式作为 `insert_one()` 方法的参数。

```
@app.post("/books")
def add_book(b1: Book, bc=Depends(get_collection)):
result = bc.insert_one(b1.dict())
return "Book added successfully"
Listing 6-44
POST 操作 – PyMongo
```

执行 POST 请求操作以添加三个文档。（请参考清单 6-8。）Compass GUI 显示这些文档的 JSON 表示形式，如清单 6-45 所示。



```
{
"_id": {
"$oid": "63734d09d43843bf5a32f0ba"
},
"bookID": {
"$numberInt": "1"
},
"title": "Programming Basics",
"author": "Robert Ciesla",
"price": {
"$numberInt": "40"
},
"publisher": "Apress"
}
{
"_id": {
"$oid": "6373dd6376dbe609ce2a365c"
},
"bookID": {
"$numberInt": "2"
},
"title": "Decoupled Django",
"author": "Valentino Gag",
"price": {
"$numberInt": "30"
},
"publisher": "Apress"
}
{
"_id": {
"$oid": "6373e3d49f5ae7216c810ca2"
},
"bookID": {"$numberInt": "3"},
"title": "Pro Python",
"author": "Marty Alchin",
"price": {...},
"publisher": "Apress"
}
清单 6-45
MongoDB 文档的 BSON 表示
```

请注意，MongoDB 会自动生成 **“_id”** 作为文档的主键。

**GET /books** 请求由 `get_books()` 函数处理（清单 6-46）。它本质上返回集合中可用的文档列表，这些文档由 `find()` 方法获取。

```
@app.get("/books", response_model=List[Book])
def get_books(bc=Depends(get_collection)):
books=list(bc.find())
return books
清单 6-46
GET 操作 – PyMongo – 所有书籍
```

要检索单个文档，我们在 URL 中传递其 BookID。`@app.get()` 装饰器将其捕获为路径参数。在 `get_book()` 函数内部，我们通过调用 `find_one()` 方法（清单 6-47）来检索文档，并将路径参数作为过滤器应用。

```
@app.get("/books/{id}", response_model=Book)
def get_book(id: int, bc=Depends(get_collection)):
"""获取指定频道的所有消息。"""
b1=bc.find_one({"bookID": id})
return b1
清单 6-47
GET 操作 – PyMongo – 单本书籍
```

通过这种方式，路径操作在 FastAPI 应用程序中得以实现。

### 用于 MongoDB 的 Motor

PyMongo 驱动程序不支持 `async`/`await`。MongoDB 本身提供了一个用于 MongoDB 的异步 Python 驱动程序——称为 `Motor`。它是一个基于协程的 API，用于从 `asyncio` 对 MongoDB 进行非阻塞访问。

首先，使用 PIP 在当前 Python 环境中安装 Motor：

```
pip3 install motor
```

Motor 包本身构建在 PyMongo 之上。可以说 Motor 是 PyMongo 的异步版本。因此，大多数 PyMongo API 都被重构以处理现代 Python 的 `async/await` 特性。
Motor 中的客户端类现在是 `AsyncIOMotorClient`，取代了 PyMongo 中的 `MongoClient`。Motor 的客户端类在实例化时不会立即连接到数据库（与 PyMongo 的情况不同）。相反，它会在你首次尝试操作时按需连接。

因此，在清单 6-48 中，我们修改了 `get_collection()` 函数，该函数将集合对象注入到操作函数中。

```
import motor.motor_asyncio
def get_collection():
client=motor.motor_asyncio.AsyncIOMotorClient()
DB = "mydb"
coll = "books"
bc=client[DB][coll]
yield bc
清单 6-48
使用 Motor 连接
```

我们需要对路径操作函数进行两处更改。首先，通过添加 `async` 关键字将它们变成协程；其次，在集合对象的 CRUD 方法中添加 `await`。
再次强调，我们使用与前面章节中相同的 URL 路径端点和相同的路径操作函数（现在它们变成了协程）。

POST 操作装饰器及其路径操作协程现在如清单 6-49 所示。

```
@app.post("/books")
async def add_book(b1: Book, bc=Depends(get_collection)):
result = await bc.insert_one(b1.dict())
return "书籍添加成功"
清单 6-49
POST 操作 – Motor
```

类似地，`get_books()` 的 `asyncio` 兼容版本在清单 6-50 中给出：

```
@app.get("/books", response_model=List[Book])
async def get_books(bc=Depends(get_collection)):
books=await bc.find().to_list(1000)
return books
清单 6-50
GET 操作 – Motor
```

这里值得注意的是，`find()` 方法返回的查询集是同步的，但对其添加 `to_list()` 后，就可以应用 `await` 关键字了。

要检索给定 ID 的单本书籍，我们编写 `get_book()` 函数，如清单 6-51 所示。

```
@app.get("/books/{id}", response_model=Book)
async def get_book(id: int, bc=Depends(get_collection)):
b1=await bc.find_one({"bookID": id})
return b1
清单 6-51
GET 操作 – Motor – 单本书籍
```

你可以看到，使用 Motor 替代 PyMongo 不需要对代码进行太多更改。

### 总结

至此，我们结束了一个关于如何使用关系型数据库和 MongoDB 作为 FastAPI 应用后端的重要讨论。与关系型数据库交互的经典方式是通过 DB-API 驱动程序。对于 SQLite 数据库的异步操作，我们学习了如何使用 aiosqlite 模块。
我们还学习了 FastAPI 如何使用 SQLAlchemy ORM 以及 SQLAlchemy Core（借助 databases 模块）处理数据库，并与 Pydantic 模型进行交互。
最后，我们讨论了在 FastAPI 应用中使用 MongoDB，包括使用 PyMongo 和 Motor 驱动程序。

## 7. 更大的应用程序

到目前为止，在本书中，我们看到 FastAPI Web 应用包含在一个单独的 Python 脚本中（通常为 main.py）。所有路径操作路由、它们各自的操作函数、模型、所有必需的导入等，都放在同一个代码文件中。
如果应用程序涉及处理多个资源，事情会变得混乱。以电商应用为例，需要对书籍和音乐专辑执行 CRUD 操作。将两个产品的所有 HTTP 操作及其模型放在一起，并不是组织应用程序代码的理想方式。

在本章中，我们将学习如何处理包含多个 API 的更大应用程序所带来的挑战。本章将解释以下主题：

*   单文件应用
*   APIRouter
*   挂载应用
*   依赖项
*   中间件
*   CORS

### 单文件应用

首先，让我们从在一个脚本中定义书籍和专辑的所有路径操作开始。应用的结构将如清单 7-1 所示。

```
from fastapi import FastAPI
from pydantic import BaseModel
class book(BaseModel):
id:int
class album(BaseModel):
id:int
app = FastAPI()
@app.get("/")
async def root():
return {"message": "主页"}
