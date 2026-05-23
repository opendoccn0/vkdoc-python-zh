# 1. FastAPI 简介

Python 作为一种编程语言最近人气飙升，主要归功于其在数据科学应用领域使用的库。然而，Python 也因其丰富的 Web 应用框架而被广泛用于 Web 应用开发。

**FastAPI**是 Python 众多 Web 应用框架中的最新成员。然而，它并非又一个普通框架，因为它呈现出一些区别于其他框架的显著优势。FastAPI 被认为是“最快”的框架之一，它充分利用了现代 Python 的能力。在本章中，我们将熟悉 FastAPI 库所构建的重要特性。

本章涵盖以下主题：

*   类型提示

*   异步处理

*   REST 架构

*   HTTP 动词

*   FastAPI 依赖项

*   FastAPI 安装

## 类型提示

Python 是一种动态类型语言。相比之下，C/C++ 和 Java 是静态类型语言，其中变量的类型必须在赋值之前声明。在 C/C++/Java 程序的生命周期中，一个变量只能保存其声明类型的数据。而在 Python 中，情况则相反。变量的类型由赋给它的值决定，并且可能在每次赋值时动态改变。清单 1-1 中 Python 控制台的交互展示了 Python 的动态类型特性。

```
>>> x=10
>>> #x 是一个 int 变量
>>> x=(1,2,3)
>>> type(x)

>>> x=[1,2,3]
>>> #x 现在是一个 list
>>> type(x)

>>> x="Hello World"
>>> #x 现在变成了一个 str 变量
>>> type(x)

清单 1-1
动态类型
```

尽管这种动态类型特性使编程更简单，但它也更容易遇到运行时错误，因为 Python 解释器在执行前不会强制执行任何类型检查。请看清单 1-2 中的示例。

```
#hint.py
def division(num, den):
return num/den
清单 1-2
Python 函数
```

让我们导入这个函数，并从 Python 提示符中调用它，如清单 1-3 所示。

```
>>> from hint import division
>>> division(10,2)
5.0
>>> division(10,2.5)
4.0
>>> division("Python",2)
Traceback (most recent call last):
File "", line 1, in 
division("Python",2)
File "F:\python36\hint.py", line 3, in division
return num/den
TypeError: unsupported operand type(s) for /: 'str' and 'int'
清单 1-3
函数中的 TypeError
```

前两次对 `division()` 函数的调用是成功的，但第三次调用抛出了 `TypeError` 异常，因为对数值操作数与非数值操作数进行除法运算失败了。

Python 标准安装自带的默认 Python 解释器（Python shell）本质上相当简陋。更高级的 Python 运行时环境，如 IPython 和 Jupyter Notebook，以及许多 Python IDE（如 VS Code、PyCharm，包括标准库附带的 IDLE 这个基础 IDE）则更加智能，具备自动补全、语法高亮和提前输入帮助等实用功能。图 1-1 展示了 IPython 的自动补全功能。

![](img/537660_1_En_1_Fig1_HTML.jpg)

一张标题为“I Python C colon users forward slash acer”的截图，解释了 IPython 的自动补全功能。

图 1-1

IPython shell

类型提示特性是在 Python 3.5 版本中引入的。当使用一个变量时，其期望的类型现在可以在变量前面的 `:`（冒号）符号后注明。下面 `division()` 函数的定义指明了其参数的数据类型：

```
def division(num:int, den:int):
return num/den
```

尽管 Python 解释器仍然不强制执行类型检查，但带有数据类型的参数注解会被 Python IDE 识别。IDE 会在调用函数时告知用户需要传递什么类型的值作为参数。

让我们看看 **VS Code**（一款不仅在 Python 开发中，也在许多其他语言开发中非常流行的 IDE）对类型提示的反应。在图 1-2 中，我们发现定义了前面的函数，并显示了其返回值。

![](img/537660_1_En_1_Fig2_HTML.jpg)

一张 VS Code 编辑器用户界面的截图，定义了类型提示。活动栏在左侧，右侧的编辑器组中显示了程序的返回值。

图 1-2

VS Code 编辑器中的类型提示

当调用 `division()` 函数时，一旦输入左括号键，VS Code 就会弹出该函数的签名，向用户提示（暗示）该函数需要两个 int 类型的参数。

我们还可以为函数的返回值提供类型提示。在函数定义的右括号后放置一个 `->` 箭头符号，并在开始函数代码块之前在其后注明期望的类型。让我们在清单 1-4 的代码片段中，为 `division()` 函数的定义添加 `float` 作为返回类型的类型提示。

```
def division(num:int, den:int) -> float:
return num/den
清单 1-4
带有类型提示的函数
```

所有标准类型、在导入模块中定义的类型以及用户自定义类型都可以用作提示（清单 1-5）。类型提示可用于全局变量、函数和方法参数，以及它们内部的局部变量。

```
#hintexample.py
arg1: int = int(input("Enter a number.."))
arg2: int = int(input("Enter a number.."))
def division(num:int, den:int) -> float:
result:float = num/den
return result
print (division(arg1, arg2))
清单 1-5
hintexample.py
```

如前所述，使用类型提示并不会导致解释器在运行时强制执行类型检查。不过，我们可以使用像 **mypy** 这样的静态类型检查工具，在运行前检测类型不匹配错误。

### typing 模块

该模块是 Python 标准库的新增内容。它通过引入一组特殊的数据类型——`List`、`Tuple` 和 `Dict`（注意每种类型的首字母大写），分别对应 Python 的内置类型 `list`、`tuple` 和 `dict`，从而增强了类型提示功能。内置的集合对象可以包含任何 Python 类型的项。另一方面，我们可以以提示的形式为集合中的项指定类型。清单 1-6 中的语句可以看出这种区别。

```
>>> l1:list = ["Python", 10, 1.5E2, True]
>>> import typing
>>> l2:typing.List[float]= [100, 25.50, 2.2E-2]
清单 1-6
list 和 List 的区别
```

这里，`l1` 是一个标准列表，是不同类型项的集合。而 `l2` 是 `typing.List` 类型，期望只保存 float 类型的项。不用说，如果附加了一个非 float 类型的对象而没有报错，Python 运行时会忽略这个提示，如清单 1-7 所示。

```
>>> l2.append("hello")
>>> l2
[100, 25.5, 0.022, 'hello']
清单 1-7
typing.List 的 append 操作

typing 模块还定义了 `Union`、`Any` 和 `Optional` 类型。`Union` 类型应作为提示使用，为对象提供可能的数据类型列表。考虑清单 1-8 中的情况，其中此列表中的每个项都期望是 `int` 或 `str` 类型。

```
>>> from typing import Tuple, Union
>>> l3:Tuple[Union[int, str]]=[5, "Python", 100]
清单 1-8
typing 模块中的 Union 类型
```

使用 `typing.Any` 表示对变量的类型没有约束。`Optional` 类型意味着对象可以是指定的类型，也可以是 None，如清单 1-9 所示。

```
>>> from typing import Optional
>>> obj=Optional[str]
>>> obj="Hello World"
>>> obj=None
清单 1-9
typing 模块中的 Optional 类型
```

你当然可以分配任何其他值；静态类型检查工具（linters）会检测到不匹配。

我们在这里简要讨论了类型提示机制，主要是因为 FastAPI 非常广泛地使用了这个特性。你会在视图函数定义中的路径和查询参数声明中看到这种类型提示语法。它也被用于 **Pydantic** 模型声明中。FastAPI 的一个重要特性——API 文档的自动生成——也依赖于 Python 的类型提示特性。

## 异步处理

Python 从早期版本开始就支持通过多线程方法进行并发处理。从 Python 3.5 版本开始，Python 增加了对异步处理的支持。在多线程应用程序中，程序中有许多独立的操作线程，CPU 协调它们的并发执行。另一方面，在异步方法中，只有一个线程运行，但它能够在函数之间切换。

每当一个异步函数遇到某个事件或条件时，它会主动让出执行权给另一个函数。在从另一个函数获得结果的同时，原始函数可以处理其他操作。这样，应用程序中的多个进程可以在没有操作系统干预的情况下并发运行。此外，由于只有一个运行线程，它不会占用大量的处理器资源。异步处理有时（也很恰当地）被称为协作式多任务处理。

### asyncio 模块

Python 的异步能力来自于内置的 `asyncio` 模块中定义的功能以及两个新增的关键字——`async` 和 `await`。`asyncio` 模块是 Python 的 ASGI（**异步服务器网关接口**）兼容 Web 应用框架（如 FastAPI）的基础。

在异步应用程序中，处理逻辑被组织在协程中，而不是传统的函数中。协程类似于函数，但可以让出执行权给另一个协程，并等待其完成。**协程** 是一个在定义时以 `async` 关键字作为前缀的函数。

协程的调用方式与普通的 Python 函数不同。如果我们尝试调用它，它只会返回一个协程对象。要调用协程，请使用 `asyncio` 模块中的 `run()` 函数。

清单 1-10 中的代码片段展示了函数和协程之间的区别。

```
>>> #这是一个普通函数
>>> def hello():
print ("Hello World")
>>> #这是一个协程
>>> async def sayhello():
print ("Hello Python")
>>> hello()
Hello World
>>> sayhello()

>>> import asyncio
>>> asyncio.run(sayhello())
Hello Python
清单 1-10
函数与协程的区别
```

当一个协程“等待”另一个协程时，协作式多任务处理就发挥作用了。当在子程序的执行路径中遇到 `await` 关键字时，其操作会被挂起，直到另一个协程完成。

清单 1-11 中的示例演示了 `async/await` 机制是如何工作的。名为 `main()` 的协程有一个 for 循环。在每次迭代中，它都会等待另一个名为 `myfunction()` 的协程。第二个协程打印迭代次数，暂停两秒钟，然后返回到 `main()`。然后，外部协程打印该数字，并进入下一次迭代。

```
#coroutines.py
import asyncio
import time
async def main():
for i in range(1,6):
await myfunction(i)
print ('In main', i)
async def myfunction(i):
print ('In myfunction', i)
time.sleep(2)
asyncio.run(main())
清单 1-11
coroutines.py
```

继续执行这个 Python 脚本。输出显示了两个协程如何并发地轮流执行：

```
In myfunction 1
In main 1
In myfunction 2
In main 2
In myfunction 3
In main 3
In myfunction 4
In main 4
In myfunction 5
In main 5
```

### ASGI

许多知名的 Python Web 应用框架（如 **Django** 和 **Flask**）都是在引入异步能力之前开发的。这些框架实现了 WSGI（**Web 服务器网关接口**）规范。客户端和服务器之间的请求-响应循环本质上是同步的，因此效率不高。

为了利用 `asyncio` 模块的功能，已经以 ASGI 的形式为 Web 服务器、框架和应用程序设计了新的规范，ASGI 代表 **异步服务器网关接口**。一个 ASGI 可调用对象实际上是一个具有三个参数的协程：

*   **scope**：一个字典，包含服务器提供的特定连接的详细信息。
*   **send**：一个异步可调用对象，通过它可以将事件消息发送到客户端。
*   **receive**：另一个异步可调用对象。应用程序可以从客户端接收事件消息。

清单 1-12 展示了一个非常简单的 ASGI 可调用协程。它调用 send 协程作为一个可等待对象，以将 HTTP 头部和正文插入到客户端的响应中。这些调用本质上是非阻塞的，以便服务器可以同时与许多客户端交互。

```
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
清单 1-12
ASGI 应用程序协程
```

为了服务这个应用程序，我们需要一个具有异步能力的 Web 服务器。Python 的 `wsgiref` 模块确实有一个内置的开发服务器来启动 WSGI 应用程序。然而，Python 的标准库并未附带相应的 ASGI 服务器。因此，我们需要使用一个名为 **Uvicorn** 的第三方 ASGI 服务器。借助它，我们可以启动我们的 ASGI 应用程序。将清单 1-13 中的代码保存为 `main.py`。

```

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

