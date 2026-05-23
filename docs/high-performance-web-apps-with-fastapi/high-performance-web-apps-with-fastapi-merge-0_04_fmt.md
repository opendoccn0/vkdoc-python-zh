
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

```python
from fastapi import Response
resp = Response(content, media_type)
```

例如，通过将 `media_type` 设置为“**text/html**”，操作函数会将内容作为 HTML 响应返回。

列表 4-2 代码中的 `index()` 函数返回一个 HTML 形式的字符串。该字符串本身包含硬编码的 HTML。

```python
from fastapi import FastAPI, Response
app = FastAPI()
@app.get("/")
async def index():
    ret = '''
    Hello World!
    '''
    return Response(content=ret, media_type="text/html")
```

当客户端浏览器访问 http://localhost:8000 URL 时，它会以 HTML 的 H2 样式格式显示 Hello World 字符串。

如前所述，`HTMLResponse` 是 Response 类的一个子类。此情况下的 content 参数是一个字符串（或字节字符串）。该类必须从 `fastapi.responses` 模块导入。此外，我们需要将其设置为 `@app.get()` 装饰器的 `response_class` 参数的值。

列表 4-3 中的示例演示了 `HTMLResponse` 类的用法。在这里，我们还为 `index()` 函数定义了一个路径参数——`name`。其思想是从 URL 路径中解析它，以便如果浏览器中的 URL 是 http://localhost:8000/Rahul，该函数会渲染文本 **Hello Rahul**。

```python
from fastapi import FastAPI
from fastapi.responses import HTMLResponse
app = FastAPI()
@app.get("/{name}", response_class=HTMLResponse)
async def index(name):
    ret = '''
    Hello {}!
    '''.format(name)
    return HTMLResponse(content=ret)
```

`str` 类的 `format()` 函数将路径变量的值插入到字符串内的占位符处。浏览器的 HTML 解析引擎负责处理标签及其属性，从而显示如图 4-1 所示的结果。

![](img/537660_1_En_4_Fig1_HTML.jpg)

本地主机 8000 的截图。主页显示 Hello Rahul 感叹号。

图 4-1

## 模板引擎

HTML，用于构建网页的语言，本质上是静态的。尽管我们在前面的示例中通过将 HTML 代码的字符串表示与可变部分混合来设法添加了一定的交互性，但这确实是一种非常繁琐的方法。想象一下，如果你必须显示一个表格数据，其中某些列需要根据条件填充，那将会多么困难。

大多数现代 Web 应用程序框架为此目的使用 Web 模板系统。它将动态变化的数据项插入到设计良好的静态网页中的适当位置。一个 Web 模板系统包含三个部分：模板引擎、数据源和 Web 模板。

Web 模板本质上是一个网页，其中包含一个或多个特定模板语言代码块，借助这些代码块，网页可以填充特定的动态数据项。另一方面，要散布在网页中的数据以数据库表、内存数组或 CSV 文件的形式存在于某个数据源中。

模板引擎（也称为模板处理器）接收这两个部分。它从数据源中一次获取一组数据项（例如数据库表中的一行），并将它们放入模板中各自的占位符处，以动态生成多个网页，每个网页对应数据源中的一行。图 4-2 中的示意图解释了模板引擎的功能。

![](img/537660_1_En_4_Fig2_HTML.jpg)

引擎设计模板的流程图。它从 DBMS 表中的姓名和薪水开始，包含三个员工姓名，以及一个 Web 模板，然后进入模板引擎。然后它分成三个页面，分别包含姓名、薪水和税收。

图 4-2

谈到基于 Python 的 Web 应用中的模板化，有几种可用的模板语言。一些框架有自己的模板机制，而另一些则与某个库捆绑在一起。FastAPI 对特定的模板引擎没有任何此类依赖。换句话说，开发者可以自由选择他们喜欢的库，尽管 FastAPI 推荐使用 **jinja2** 包。由于它默认未安装，你需要使用 **pip3 install jinja2** 命令显式安装它。

jinja2 库非常流行。它快速且轻量。由于其沙盒环境，禁止使用任何潜在不安全的数据，并防止了跨站点攻击。模板继承是 jinja2 中的一个强大功能。它有助于保持网页设计的一致性。

## Hello World 模板

如前所述，模板本质上就是一个 HTML 脚本。为了让 FastAPI 应用对象找到模板，必须将其放置在 `templates` 文件夹中，且该文件夹应与 FastAPI 应用对象所在的文件夹位于同一目录。

在本章前面部分，我们曾将硬编码的 HTML 字符串渲染为 HTML 响应。现在，让我们将该字符串内容保存为 **hello.xhtml**（清单 4-4），并放置在 `templates` 文件夹中，与 `app.py` 脚本放在一起。

```html
Hello World!
```

清单 4-4

Hello World 模板

FastAPI 对 jinja2 的支持是通过 `fastapi.templating` 模块中定义的 `Jinja2Templates` 函数实现的。因此，我们需要在应用代码中导入它。该函数返回一个模板对象，并且需要指定存储模板网页的目录名称（清单 4-5）。

```python
from fastapi.templating import Jinja2Templates
template = Jinja2Templates(directory="templates")
```

清单 4-5

模板对象

和之前一样，将 `@app.get()` 装饰器的 `response_class` 属性设置为 `HTMLResponse`。操作函数需要接收请求对象参数，以便将其作为请求上下文传递给模板。

调用模板对象的 `TemplateResponse()` 方法（参考清单 4-6）。它的第一个参数是要渲染的模板网页，此处为 `hello.xhtml`。第二个参数应为请求上下文。目前，它仅包含从服务器接收到的请求对象。该方法返回要发送给客户端的响应。

```python
@app.get("/", response_class=HTMLResponse)
async def index(request: Request):
    return template.TemplateResponse("hello.xhtml", {"request": request})
```

清单 4-6

TemplateResponse

确保应用文件夹结构如下：

```
app/
│   main.py
│
└───templates/
    hello.xhtml
```

将代码（清单 4-7）保存为 `main.py`。

```python
from fastapi import FastAPI, Request
from fastapi.responses import HTMLResponse
from fastapi.templating import Jinja2Templates
template = Jinja2Templates(directory="templates")
app = FastAPI()
@app.get("/", response_class=HTMLResponse)
async def index(request: Request):
    return template.TemplateResponse("hello.xhtml", {"request": request})
```

清单 4-7

main.py

运行此应用时，浏览器页面上应会渲染出 **<h2>** 标签内的 **Hello World** 文本。

## 带路径参数的模板

尽管在上一个示例中 `hello.xhtml` 是作为模板渲染的，但它实际上是一个静态网页。模板机制真正的强大之处在于能够渲染从渲染器（即视图函数）接收到的动态内容。

`TemplateResponse()` 方法的第二个参数是一个 `dict` 对象，通常称为模板上下文。此上下文中必须包含请求对象。此外，视图函数可以在其中包含任意数量的对象。上下文字典中的键将成为要在 HTML 脚本中替换的变量。

jinja2 是一个服务器端模板库。模板网页在 HTML 脚本中使用模板语言的各种元素作为占位符。模板代码被放置在规定的符号中，以与 HTML 内容区分开来。（我们稍后会了解 jinja2 语言的语法。）模板引擎读取 HTML 脚本，将上下文数据插入到 jinja2 占位符中，重新组装 HTML，并将其渲染给客户端。

之前，我们已经了解了路径参数如何在带有 HTML 表示的字符串中被替换。现在，我们将把路径参数（`name`）包含在上下文字典中。修改应用代码中的 `index()` 视图函数，如清单 4-8 所示。

```python
@app.get("/{name}", response_class=HTMLResponse)
async def index(request: Request, name: str):
    return template.TemplateResponse("hello.xhtml", {"request": request, "name": name})
```

清单 4-8

请求上下文中的参数

使用上下文变量名，并将其放在双花括号内——**{{ name }}**——作为 `hello.xhtml` 中 **World** 位置的 jinja2 占位符（清单 4-9）。模板引擎会在运行时将其替换为接收到的 `name` 路径参数的值。

```html
Hello {{ name }}!
```

清单 4-9

模板中的参数替换

因此，完成这些更改后，运行 Uvicorn 服务器，并使用 `http://localhost:8000/Rahul` 作为 URL，浏览器应会像之前一样显示 **Hello Rahul** 文本。

## 模板变量

如前所述，视图函数会将请求对象以及（如果需要）其他任何对象插入到模板上下文中。上下文本身是一个 `dict` 对象。因此，要传递给模板的数据必须具有字符串键。

上下文中的键被视为模板变量。在前面的示例中，“name”键（其值为路径参数名）被放在双花括号中，以便在运行时将其值替换到 HTML 脚本中。

您可以在模板上下文中添加任何 Python 对象。它可以是标准数据类型（`str`、`int`、`list`、`dict` 等）、任何其他 Python 类的对象，甚至是 Pydantic 模型。让我们看一些示例。

### 在模板上下文中传递字典

您可以将 Python 字典对象分配为模板上下文中某个键的值。在模板代码内部，您可以使用 `get()` 方法或 Python dict 类常用的下标（**[]**）语法来处理从视图接收到的数据。

让我们在应用代码中定义一个操作函数（清单 4-10），该函数接收两个路径参数——`name` 和 `salary`。我们不将它们以 JSON 响应返回，而是将它们放入一个字典中，并在模板的上下文中传递。在 `main.py`（当前以调试模式运行）中添加代码，如清单 4-10 所示。

```python
@app.get("/employee/{name}/{salary}", response_class=HTMLResponse)
async def employee(request: Request, name: str, salary: int):
    data = {"name": name, "salary": salary}
    return template.TemplateResponse("employee.xhtml", {"request": request, "data": data})
```

清单 4-10

字典作为模板上下文

要在网页中显示这些值，请使用 `data.get('name')` 和 `data.get('salary')` 获取它们，并将其放在双花括号内。将代码（清单 4-11）保存为 `templates` 文件夹中的 `employee.xhtml`。

```html
Employee Details
Name: {{ data.get('name') }} Salary: {{ data.get('salary') }}
```

清单 4-11

在模板中访问字典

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

```jinja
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

```html
员工详情
姓名：{{ data.get('name') }} 
薪资：{{ data.get('salary') }}
{% if data.get('salary')>=25000 %}
所得税：{{ data.get('salary')*0.10 }}
{% else %}
所得税：不适用
{% endif %}
```

清单 4-12

Jinja2 模板中的条件语句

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

在操作函数中，一个列表对象 `langs` 被传递到模板上下文中。将清单 4-13 中的代码保存为 main.py。

```python
@app.get("/profile/", response_class=HTMLResponse)
async def info(request:Request):
    data={"name":"Ronie", "langs":["Python", "Java", "PHP", "Swift", "Ruby"]}
    return template.TemplateResponse("profile.xhtml",
                                        {"request":request, "data":data})
```

清单 4-13
列表作为模板上下文

模板中 `data.get('langs')` 返回的值是一个列表。使用 Jinja2 的 for 语句来遍历它，其项（编程语言的名称）被渲染为 HTML 的无序列表元素。

将清单 4-14 中的代码片段保存为 templates 文件夹中的 `profile.xhtml`。

```html
姓名：{{ data.get('name') }} 
编程技能

{% for lang in data.get('langs') %}
 {{ lang }}
{% endfor %}

清单 4-14
Jinja2 模板中的循环
```

http://localhost:8000/profile/ URL 显示的输出如图 4-5 所示。

![图 4-5](img/537660_1_En_4_Fig5_HTML.jpg)

本地主机网页的截图。它显示了员工的编程技能。姓名：Ronie。编程技能包括 Python、Java、PHP、Swift 和 Ruby。

图 4-5
模板中循环的浏览器输出

## 提供静态资源

Jinja2 模板引擎在占位符标签中替换变量数据，以动态生成网页。然而，为了统一显示内容，HTML 使用样式表。类似地，HTML 会显示某些图像文件，例如产品图片、徽标和图标。HTML 还会调用一些 JavaScript 代码进行客户端处理。这些资源——图片、CSS 样式表和 JavaScript 文件——不会因变量数据而改变。因此，它们被称为网站的静态资源。

FastAPI 支持从为此目的配置的位置使用此类静态文件。这些文件应放在名为 `static` 的文件夹中。该文件夹应与应用程序代码脚本以及 `templates` 文件夹位于同一目录中。

指向此 `static` 文件夹的路径被挂载为一个子应用程序。Application 类的 `mount()` 方法定义了一个映射到其路径的 `/static` 路由：

```python
app.mount("/static", StaticFiles(directory="static"), name="static")
```

`StaticFiles` 类（从 `fastapi.staticfiles` 模块导入）将 `static` 目录映射到 `/static` 路由。通过挂载一个静态子应用程序，静态内容变得易于交付、处理和缓存。

每当我们想要使用这些静态文件中的任何一个时，都可以通过 Jinja2 模板语言提供的 `url_for()` 函数获取它们的路径。

### 在模板中使用 JavaScript

通常，我们会在 HTML 脚本中使用 `src` 标签引入一个 JavaScript 文件：

```html
<script src="myscript.js"></script>
```

然而，通过本地路径引用文件存在安全隐患。因此，我们使用 `url_for()` 函数，该函数会在运行时获取路径。所以，我们应该使用以下语法：

```html
<script src="{{ url_for('static', filename='myscript.js') }}"></script>
```

在服务器端，将操作函数包含在 FastAPI 应用程序文件中（列表 4-15）。

```python
from fastapi.staticfiles import StaticFiles
app.mount("/static", StaticFiles(directory="static"), name="static")
@app.get("/testjs/{name}", response_class=HTMLResponse)
async def jsdemo(request:Request, name:str):
    data={"name":name}
    return template.TemplateResponse("static-js.xhtml",
                                        {"request":request, "data":data})
```

列表 4-15
包含 JS 的模板视图

众所周知，模板网页（**static-js.xhtml**）应位于 `templates` 文件夹中。列表 4-16 提供了所需的 HTML 脚本。

```html
我的网站

在模板中使用 JavaScript
 欢迎 {{ data.get('name') }}
提交

列表 4-16
在 jinja2 模板中调用 JavaScript
```

这会渲染一个 HTML 按钮，点击该按钮会调用一个 JavaScript 函数。

列表 4-17 中的 `myscript.js` 文件包含了 `myFunction` 的定义。请将该脚本保存在 `static` 文件夹中。

```javascript
function myFunction() {
    let text;
    if (confirm("您想继续吗\n 选择确定/取消") == true) {
        text = "您按下了确定！";
    } else {
        text = "您按下了取消";
    }
    document.getElementById("response").innerHTML = text;
}
```

列表 4-17
由 FastAPI 调用的 JavaScript 函数

此函数会弹出一个确认框。用户的响应（确定或取消）会被放置在 ElementId 为 `response` 的段落元素中。

启动 Uvicorn 服务器，并在浏览器中输入 http://localhost:8000/testjs/Andy，如图 4-6 所示。页面会显示该按钮。

![图 4-6](img/537660_1_En_4_Fig6_HTML.jpg)

本地主机网页的截图。它显示了一个弹出窗口，内容为“您想继续吗，选择确定或取消”。确定和取消按钮位于弹出窗口底部。

图 4-6
确认框

假设用户点击了确定按钮，输出结果如图 4-7 所示。

![图 4-7](img/537660_1_En_4_Fig7_HTML.jpg)

本地主机网页的截图。它显示“在模板中使用 JavaScript”，欢迎 Andy，提交按钮以及“您按下了确定！”。

图 4-7
确认框的结果

静态图像

要在网页中显示图像，我们通常使用 `<img>` 标签，其常规语法如下：

```html
<img src="image.png" alt="描述">
```

然而，正如前一节所述，永远不应使用服务器上文件的本地路径，因为这存在潜在的安全风险。相反，我们使用 jinja2 的 `url_for()` 函数，让服务器动态检索图像路径：

```html
<img src="{{ url_for('static', filename='fastapi-logo.png') }}" alt="FastAPI 徽标">
```

FastAPI 徽标将显示在网页上。FastAPI 期望静态图像位于 `static` 文件夹中。我们需要在应用程序代码文件中添加列表 4-18 中的行作为操作函数。

```python
@app.get("/img/", response_class=HTMLResponse)
async def showimg(request:Request):
    return template.TemplateResponse("static-img.xhtml",
                                        {"request":request})
```

列表 4-18
渲染静态图像的视图

将模板脚本（列表 4-19）保存为 `templates` 文件夹中的 `static-img.xhtml`。

```html
我的网站

模板中的静态图像

列表 4-19
静态图像的 jinja2 模板
```

在浏览器中访问 http://localhost:8000/img/ URL 会显示徽标，如图 4-8 所示。

![图 4-8](img/537660_1_En_4_Fig8_HTML.jpg)

本地主机网页的截图。屏幕上的文字显示“模板中的静态图像”，屏幕中央是 FastAPI 徽标。

图 4-8
静态图像

CSS 作为静态资源
样式表用于在网站的所有网页中统一呈现各种 HTML 元素。例如，所有段落应使用相同大小、颜色等的字体。或者，页面主体应具有相同的背景颜色。显然，我们不会在此详细讨论 CSS，因为这超出了本书的范围。我们只需了解 FastAPI 如何提供 CSS 文件即可。

同样，在普通的 HTML 中，CSS 文件通过以下语法链接：

```html
<link rel="stylesheet" href="styles.css">
```

然而，在 jinja2 模板中，我们必须使用 `url_for()` 函数来获取 CSS 文件的路径：

```html
<link rel="stylesheet" href="{{ url_for('static', filename='mystyle.css') }}">
```

我们将使用之前演示 jinja2 循环的 `profile.xhtml`。无序列表将使用 `mystyle.css` 中定义的链接样式显示。

首先，更新后的 `profile.xhtml` 如清单 4-20 所示。

```html
Name: {{ data.get('name') }} 
编程技能

{% for lang in data.get('langs') %}
 {{ lang }}
{% endfor %}

清单 4-20
Profile.xhtml
```

清单 4-21 中的脚本保存为 `mystyle.css` 文件，并放置在 `static` 文件夹中。

```css
h2 {
    text-align: center;
}
ul.a {
    list-style-type: circle;
}
ul.b {
    list-style-type: square;
}
```

清单 4-21
mystyle.css

如图 4-9 所示，编程语言的项目符号列表显示为方形符号，而不是默认的圆形。

![图 4-9](img/537660_1_En_4_Fig9_HTML.jpg)

本地主机网页的截图。屏幕上的文字显示：姓名 Ronie，编程熟练度：Python、Java、PHP、Swift 和 Ruby。

图 4-9
在 jinja2 模板中使用 CSS

HTML 表单模板
通常，当访问某个 URL 时，Web 应用程序需要向用户呈现一个表单，供其填写并提交到服务器端进行处理。显然，由相应操作函数（或视图）渲染的模板必须是 HTML 表单。此外，当表单提交后，用户输入的数据应由另一个视图检索并进行相应处理。

为了理解此工作流程，我们使用清单 4-22 设计一个包含两个输入元素和一个下拉菜单的简单表单模板（**form.xhtml**）。

```html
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

![图 4-10](img/537660_1_En_4_Fig10_HTML.jpg)

本地主机的截图。它显示了一个申请表，包含申请人姓名 Mark Taylor、地址 London, UK 以及职位 Manager。底部有提交按钮。

图 4-10
HTML 表单

检索表单数据
请注意，此表单通过 POST 请求提交到 `/form` URL 路径。现在，我们必须提供一个视图函数来处理用户提交的数据。该视图函数在参数中接收数据，这些参数是 `fastapi.Form` 类的对象。此外，参数名称必须与每个表单元素的 name 属性匹配。
在前面的 HTML 表单中，两个文本输入元素的 name 属性分别为“name”和“add”，而 Select 元素的 name 属性为“Post”。因此，映射到 `/form` 路径的视图函数（我们将定义 `getform()` 函数）应具有这些参数。它们必须是 Form 类的对象。此外，由于表单的 method 属性是 POST，操作装饰器应为 `@app.post()`。

在添加 post 装饰器及其函数之前，我们需要安装 **python-multipart** 包。FastAPI 需要它来处理表单：

```shell
pip3 install python-multipart
```

导入此包，并在我们的应用程序代码中添加 `getform()` 函数（清单 4-23）。它将用户数据解析为 Form 对象。该函数以字典形式返回值的 JSON 响应。

```python
from fastapi import Form
@app.post("/form/")
async def getform(name:str=Form(...), add:str=Form(...), Post:str=Form(...)):
    return {"Name":name, "Address":add, "Post Applied":post}
```

代码清单 4-23
使用表单参数的视图

你可以使用 Swagger UI 测试 POST 操作。输入如图 4-11 所示的测试数据。

![图 4-11](img/537660_1_En_4_Fig11_HTML.jpg)

一张 POST 获取表单参数的截图。它列出了请求体、name、add 和 post。执行按钮位于底部。每个参数都有一个用于描述的文本框。

图 4-11
Swagger UI 中的表单参数

点击**执行**按钮并检查服务器的响应（图 4-12）。

![图 4-12](img/537660_1_En_4_Fig12_HTML.jpg)

一张服务器响应的截图。它显示了包含 name、address 和 post applied 的响应体代码。响应头包含内容长度、类型、日期和服务器。

图 4-12
Swagger 中的服务器响应

如果你想在真实服务器上检查，请访问 http://localhost:8000/ 来显示表单。输入数据并提交。图 4-13 显示了浏览器输出。

![图 4-13](img/537660_1_En_4_Fig13_HTML.jpg)

一张本地主机网页的截图。它显示了姓名 Mark Taylor、地址 London U K、申请的职位 manager。

图 4-13
表单数据的响应

总结
至此，我们结束了关于 FastAPI 模板的章节。我们学习了 FastAPI 如何渲染 Jinja2 模板。还通过适当的示例解释了 Jinja2 模板语言中的条件语句和循环语句。最后，我们讨论了如何在视图函数中检索 HTML 表单提交的数据。
