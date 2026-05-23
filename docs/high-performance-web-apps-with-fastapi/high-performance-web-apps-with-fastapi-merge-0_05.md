# 5. 响应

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

