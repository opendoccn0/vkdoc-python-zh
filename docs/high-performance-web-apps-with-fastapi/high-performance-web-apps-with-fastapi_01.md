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
