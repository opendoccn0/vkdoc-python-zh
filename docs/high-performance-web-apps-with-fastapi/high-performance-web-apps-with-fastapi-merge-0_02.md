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

