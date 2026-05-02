# 17. 扩展 Python

你几乎可以在 Python 中实现任何东西；它是一种强大的语言，但有时它可能会变得有点慢。例如，如果你正在编写某种形式的核反应的科学模拟，或者你正在渲染下一部*星球大战*电影的图形，那么在 Python 中编写高性能代码可能不是一个好选择。Python 旨在易于使用并帮助加快开发速度。为此所需的灵活性是以效率为代价的。它当然足够快，可以处理大多数常见的编程任务，但如果你需要真正的速度，C、C++、Java 或 Julia 等语言通常可以比它快几个数量级。



## 两种世界的最佳结合

现在，我不想鼓励你们中的速度狂热者开始只用 C 语言进行开发。尽管这可能会加快程序本身的速度，但它肯定会减慢你的编程速度。所以你需要考虑什么是最重要的：快速完成程序，还是最终（在遥远的未来）得到一个真正、真正快的程序。如果 Python 足够快，那么使用像 C 这样的低级语言所带来的额外痛苦将使这个选择变得毫无意义（除非你有其他要求，比如在无法运行 Python 的嵌入式设备上运行，或者类似的情况）。

本章讨论的是你确实需要额外速度的情况。在这种情况下，最好的解决方案可能不是完全切换到 C（或某些其他低级或中级语言）；相反，我建议以下方法，这种方法对许多工业级速度狂热者都有效（以某种形式）：

1.  用 Python 开发一个原型。（有关原型设计的材料，请参阅第 19 章。）

2.  分析你的程序并确定瓶颈。（有关测试的材料，请参阅第 16 章。）

3.  将瓶颈重写为 C（或 C++、C#、Java、Fortran 等）扩展。

这种架构——一个包含一个或多个 C 组件的 Python 框架——是非常强大的，因为它结合了两个世界的最佳之处。这是一个选择适合每项工作的正确工具的问题。它让你能够在高级语言（Python）中开发复杂的系统，同时让你能够在低级语言（C）中开发你的较小（并且可能更简单）的速度关键组件。

注意

使用 C 还有其他原因。例如，如果你想为与奇怪的硬件接口的低级代码编写代码，你实际上几乎没有其他选择。

如果你在开始之前就了解你系统的瓶颈，你可以（并且可能应该）设计你的原型，以便轻松替换关键部分。我认为我最好把这个作为一条提示来说明：

提示

封装潜在的瓶颈。

你可能发现你不需要用 C 扩展替换瓶颈（也许你突然得到了一台更快的计算机），但至少这个选项是有的。

还有另一种情况，这也是扩展的常见用例：遗留代码。你可能想使用仅在 C 中存在的某些代码。然后你可以“包装”这段代码（编写一个小型 C 库，为你提供一个合适的接口），并从你的包装器创建一个 Python 扩展库。

在以下几节中，我将为你提供一些起点，无论是通过自己编写所有代码还是使用一个名为 SWIG 的工具来扩展经典的 C 语言实现的 Python，还是扩展其他两种实现：Jython 和 IronPython。你还会找到一些关于访问外部代码的其他选项的提示。请继续阅读……

反方向

在这一章中，我专注于用编译语言编写 Python 程序的扩展。但是，反过来——用编译语言编写程序并嵌入 Python 解释器以进行少量脚本和扩展——也有其用途。在这种情况下，当你嵌入 Python 时，你追求的不是速度——而是灵活性。在许多方面，这与用于编写编译扩展的“两种世界的最佳结合”论点是相同的；只是焦点转移了。

嵌入方法被用于许多现实世界的系统中。例如，许多计算机游戏（几乎总是用编译语言编写的，代码库主要是为了最大速度而开发的）使用 Python 这样的动态语言来描述高级行为（如游戏中角色的“智能”），而主代码引擎则负责图形等。

主文本中引用的文档（对于 CPython、Jython 和 IronPython）也讨论了嵌入选项，以防你想走这条路。

如果你想使用快速的高级语言 Julia（[`http://julialang.org`](http://julialang.org)）但仍然想访问现有的 Python 库，你可以使用`PyCall.jl`库（[`https://github.com/stevengj/PyCall.jl`](https://github.com/stevengj/PyCall.jl)）。




## 真正简单的方法：Jython 和 IronPython

如果你恰好在使用 Jython ([`http://jython.org`](http://jython.org)) 或 IronPython ([`http://ironpython.net`](http://ironpython.net))，扩展 Python 以使用原生模块相当简单。之所以如此，是因为 Jython 和 IronPython 允许你直接访问底层语言（Jython 为 Java，IronPython 为 C# 和其他 .NET 语言）的模块和类，因此你不需要遵守某些特定的 API（正如扩展 CPython 时必须遵守的那样）。你只需实现所需的功能，就像魔法一样，它将在 Python 中工作。作为一个例子，你可以在 Jython 中直接访问 Java 标准库，在 IronPython 中直接访问 C# 标准库。

列表 17-1 展示了一个简单的 Java 类。

```
public class JythonTest {
public void greeting() {
System.out.println("Hello, world!");
}
}
```

在开始用 Java 编译和运行此程序（以及其他程序）之前，你需要检查它是否已经存在于你的系统上。你应该已经在系统上安装了 Java 开发工具包（JDK）。如果不是这种情况，请访问官方 Java 下载页面 ([`https://www.oracle.com/java/technologies/downloads/`](https://www.oracle.com/java/technologies/downloads/))，并下载适用于你的操作系统的最新版本（见图 17-1)。

![](img/118156_4_En_17_Fig1_HTML.jpg)

Java 下载窗口的截图。下面的文本显示，Java 21 和 Java 17 现已可用。以下是 Linux、Mac OS 和 Windows 的 JDK 开发工具包下载链接。

图 17-1

每个操作系统的最新版本的 Java 下载页面

安装非常简单。选择离线版本，将可执行文件下载到你的系统上，然后启动安装。接受 Oracle 许可协议，然后在一两分钟后安装完成。现在，你可以使用 Java 编译器 `javac` 编译列表 17-1 中的代码。

```
$ javac JythonTest.java
```

一旦编译了类，你需要安装 Jython。访问下载页面 ([`https://www.jython.org/download`](https://www.jython.org/download)) 并下载 Jython 安装程序（一个 JAR 文件）。一旦下载了文件，双击它以使用 Java 运行它。安装过程如图 17-2 所示。

![](img/118156_4_En_17_Fig2_HTML.jpg)

Jython 安装窗口的截图。顶部显示的文本为“欢迎使用 Jython”。下面有一个语言选择下拉菜单，默认选择英语。下一步和取消按钮位于底部。

图 17-2

Jython 安装

单击“下一步”按钮并接受条款和条件以继续。在安装过程中，选择你想要安装 Jython 的目录。完成后，你需要将此目录添加到操作系统的 PATH 环境变量中，以便从文件系统的任何位置访问 Jython 可执行文件。在 macOS 和其他类 UNIX 系统中，这通常涉及编辑家目录中的一个“点文件”。在 Windows 中，在“设置”中搜索“编辑账户的系统环境变量”。环境变量窗口将打开。将新目录添加到账户的 PATH 变量中，如图 17-3 所示。

![](img/118156_4_En_17_Fig3_HTML.jpg)

编辑环境变量窗口的截图。左侧突出显示了 Jython 的下载路径。确定和取消按钮位于底部。

图 17-3

将 Jython 目录添加到 PATH 变量

此外，如果尚不存在，创建一个新的 CLASSPATH 变量，并将编译的 `.class` 文件所在的目录路径添加到其中，例如，`C:\user\yourusername.`

提示

每次全局更改环境变量时，都必须重新启动所有终端或会话以应用新更改。

```
$ jython
```

Jython 会话（类似于 Python 会话）将从终端打开，如图 17-4 所示。

![](img/118156_4_En_17_Fig4_HTML.jpg)

Jython 会话终端窗口的截图。顶部显示 Jython 文件路径，下一行显示 Java 热点信息。

图 17-4

Jython 会话

现在你可以直接导入类，即使它是用 Java 编写的。

```
>>> import JythonTest
>>> test = JythonTest()
>>> test.greeting()
Hello, world!
```

看？这很简单。

JYTHON 属性魔法

当与 Java 类交互时，Jython 有几个非常实用的技巧。其中最明显的一个是，它允许你通过普通属性访问来访问所谓的 JavaBean 属性。在 Java 中，你使用访问器方法来读取或修改它们。这意味着如果 Java 实例 `foo` 有一个名为 `setBar` 的方法，你可以简单地使用 `foo.bar = baz` 而不是 `foo.setBar(baz)`。同样，如果实例有一个名为 `getBar` 或 `isBar`（对于布尔属性）的方法，你可以使用 `foo.bar` 访问值。使用 Jython 文档中的一个示例，而不是这个：

```
b = awt.Button()
b.setEnabled(False)
```

你可以使用这个：

```
b = awt.Button()
b.enabled = False
```

实际上，所有属性都可以通过构造函数中的关键字参数来设置。所以，实际上，你可以简单地写这个：

```
b = awt.Button(enabled=False)
```

这对于多个参数的元组以及 Java 习惯用法（如事件监听器）的函数参数也适用。

```
def exit(event):
java.lang.System.exit(0)
b = awt.Button("Close Me!", actionPerformed=exit)
```

在 Java 中，你需要实现一个具有正确 `actionPerformed` 方法的单独类，然后使用 `b.addActionListener` 添加它。

现在让我们看看 IronPython，并遵循与 Jython 相同的方法。首先，让我们创建一个类似于列表 17-2 的 C# 文件。

```
using System;
namespace FePyTest {
public class IronPythonTest {
public void greeting() {
Console.WriteLine("Hello, world!");
}
}
```

C# 非常以 Windows 为中心，所以为了简单起见，我们只关注如何在 Windows 上使用它（以及 IronPython）。在其他平台上设置它可能不会那么直接，但有关如何操作的信息应该很容易在网上找到。要编译我们的 C# 代码，我们可以使用 `csc.exe` 编译器，它是 Microsoft .NET Framework 的一部分，通常安装在 `C:\Windows\Microsoft.NET` 中。将框架的最新版本目录添加到 PATH 环境变量中，如图 17-5 所示。

![](img/118156_4_En_17_Fig5_HTML.jpg)

编辑环境变量窗口的截图。左侧突出显示了 Windows 框架路径。确定和取消按钮位于底部。

图 17-5

将 C# 编译器目录添加到 PATH 变量

现在，你可以编译列表 17-2 中的代码。在 `IronPythonTest.cs` 所在的目录中打开一个终端，并输入以下命令：

```
$ csc /t:library IronPythonTest.cs
```

在 IronPython 中使用 C# 类的一种方法是将它编译为动态链接库（DLL；有关详细信息，请参阅你的 C# 安装文档），并根据需要更新相关环境变量（如 `PATH`）。现在，你应该有一个名为 `IronPythonTest.dll` 的新文件，你可以在 IronPython 交互式解释器中使用它。



要在您的系统上安装 IronPython，请访问官方网站([`https://ironpython.net/`](https://ironpython.net/))，并选择最新版本（对于 Windows，目前是`IronPython-3.4.1.msi`）进行下载。下载完成后，单击它进行安装。将出现一个设置窗口，如图 17-6 所示。单击“下一步”按钮并接受许可协议以开始安装。

![](img/118156_4_En_17_Fig6_HTML.jpg)

这是 IronPython 设置窗口的截图。顶部显示的文本为“欢迎使用 IronPython 设置向导”。下一步和取消按钮位于底部。

图 17-6

IronPython 安装

安装需要一分钟左右。然后，就像之前一样，我们需要将安装目录添加到 PATH 环境变量中，以便`ipy.exe`（IronPython 解释器）可以在所有目录中执行（见图 17-7）。

![](img/118156_4_En_17_Fig7_HTML.jpg)

这是编辑环境变量窗口的截图。左侧突出显示了 IronPython 的文件路径。确定和取消按钮位于底部。

图 17-7

将 IronPython 目录添加到 PATH 变量

现在，您已经安装了所有必需的组件，可以开始 IronPython 会话。

```
$ ipy
```

同样，一切都非常类似于 Python 和 Jython，如图 17-8 所示。

![](img/118156_4_En_17_Fig8_HTML.jpg)

这是 IronPython 会话终端窗口的截图。顶部显示了 IronPython 的文件路径，下面是版本和框架信息。

图 17-8

IronPython 会话

到此为止，您可以从 DLL 文件中导入并使用类。请记住，将 DLL 文件所在目录的路径替换为您系统的路径。

```
>>> import clr
>>> import sys
>>> sys.path.append(r"C:\Users\yourusername")
>>> clr.AddReferenceToFile("IronPythonTest.dll")
>>> import FePyTest
>>> f = FePyTest.IronPythonTest()
>>> f.greeting()
Hello, world!
```

有关这些 Python 实现的更多详细信息，请访问 Jython 网站([`http://jython.org`](http://jython.org))和 IronPython 网站([`http://ironpython.net`](http://ironpython.net))。

## 编写 C 扩展

扩展 Python 通常意味着扩展 CPython，这是 Python 的标准版本，用 C 语言实现。

C 语言并不像 Java 或 C#那样动态，如果你只是向 Python 提供编译后的 C 代码，Python 自己很难理解这些代码。因此，在为 Python 编写 C 扩展时，你需要遵循严格的 API。我将在稍后的“自己动手”部分讨论这个 API。尽管如此，有几个项目试图使编写 C 扩展的过程更容易，其中之一是 SWIG，我将在下一节讨论。有关其他方法，请参阅侧边栏“其他方法”。

其他方法

如果你使用的是 CPython，有很多工具可以帮助你加快程序的速度，无论是通过生成和使用 C 库，还是通过实际加快 Python 代码的速度。以下是一些选项的概述：

*   ***Cython*** ***(***[***http://cython.org***](http://cython.org)***):*** 这实际上是一个 Python 编译器！它还提供基于 Greg Ewing 的较老 Pyrex 项目的扩展 Cython 语言，允许你使用类似 Python 的语法添加类型声明并定义 C 类型。结果是高度高效的，并且与 C 扩展模块（包括 Numpy）交互良好。

*   ***PyPy*** ***(***[***http://pypy.org***](http://pypy.org)***):*** 这是对 Python 的一种雄心勃勃且前瞻性的实现——*用 Python 实现的*。虽然这听起来可能非常慢，但实际上，通过相当先进的代码分析和编译，它通常比 CPython 更快。根据网站上的说法，“传言称其秘密目标是比 C 语言更快，这显然是胡说八道，对吧？”PyPy 的核心是 RPython，这是一种 Python 的受限方言。RPython 适合自动类型推断等操作，允许将其转换为静态语言或本地机器代码，或者转换为其他动态语言（如 JavaScript）。

*   ***Weave*** ***(***[***http://scipy.org***](http://scipy.org)***):*** Weave 是 SciPy 分布的一部分，但也可以单独使用。Weave 是一个工具，可以直接在 Python 代码中包含 C 或 C++代码（作为字符串），并使代码无缝编译和执行。例如，如果你有一些需要快速计算的数学表达式，那么这可能是一个不错的选择。Weave 还可以通过使用数值数组来加速表达式（参见下一条）。

*   ***NumPy*** ***(***[***http://numpy.org***](http://numpy.org)***):*** NumPy 为你提供了访问数值数组的功能，这对于分析许多形式的数值数据（从股票价格到天文图像）非常有用。一个优点是简单的接口，它减轻了需要显式指定许多底层操作的需求。然而，主要优点是速度。在数值数组的每个元素上执行许多常见操作，比使用列表和`for`循环执行等效操作要快得多，因为隐式循环是在 C 语言中直接实现的。数值数组与 Cython 和 Weave 都很好地协同工作。

*   ***ctypes*** ***(***[***https://docs.python.org/library/ctypes.xhtml***](https://docs.python.org/library/ctypes.xhtml)***):*** ctypes 模块最初是 Thomas Heller 的一个独立项目，但现在它是标准库的一部分。它采取了一种非常直接的方法——它只是让你导入现有的（共享）C 库。虽然有一些限制，但这可能是访问 C 代码的最简单方法之一。不需要包装器或特殊的 API。你只需导入库并使用它。




*   ***subprocess*** ***(***[***https://docs.python.org/3/library/subprocess.xhtml***](https://docs.python.org/3/library/subprocess.xhtml)***):*** 好吧，这个模块有点不同。`subprocess` 模块可以在标准库中找到，与一些功能相似的旧模块和函数一起。它允许你让 Python 运行外部程序，并通过命令行参数以及标准输入、输出和错误流与它们进行通信。如果你的代码速度关键，大部分工作可以在几个长时间运行的批处理作业中完成，那么启动程序和与之通信所花费的时间将非常少。在这种情况下，将你的 C 代码放在一个完全独立的程序中，并以子进程的方式运行，可能是所有解决方案中最干净的一种。

*   ***PyCXX*** ***(***[***http://cxx.sourceforge.net***](http://cxx.sourceforge.net)***):*** 之前被称为 CXX 或 CXX/Objects，这是一个用于编写 Python 扩展的 C++ 工具集。例如，它包括大量对引用计数的支持，以减少出错的可能性。

*   ***SIP*** ***(***[***http://www.riverbankcomputing.co.uk/software/sip***](http://www.riverbankcomputing.co.uk/software/sip)***):*** SIP（对 SWIG 的双关语？）最初是为了开发 GUI 包 PyQt 而创建的工具，它包括一个代码生成器和 Python 模块。它使用规范文件的方式类似于 SWIG。

*   ***Boost.Python*** ***(***[***http://www.boost.org/libs/python/doc***](http://www.boost.org/libs/python/doc)***):*** Boost.Python 设计用于实现 Python 和 C++ 之间的无缝互操作性，并且可以在引用计数和 C++ 中操作 Python 对象等问题上提供很大帮助。使用它的主要方法之一是使用类似 Python 风格的 C++ 代码（由 Boost.Python 的宏启用）编写代码，然后使用你喜欢的 C++ 编译器将其直接编译成 Python 扩展。作为 SWIG 的一个相当不同但非常可靠的替代品，这绝对值得一看。

### SWIG 的一口…SWIG

SWIG ([`http://www.swig.org`](http://www.swig.org))，即 Simple Wrapper and Interface Generator 的缩写，是一个与多种语言一起工作的工具。一方面，它允许你用 C 或 C++ 编写扩展代码；另一方面，它自动包装这些代码，以便你可以在多种高级语言（如 Tcl、Python、Perl、Ruby 和 Java）中使用它们。这意味着，如果你决定将你的系统的一部分作为 C 扩展来编写，而不是直接在 Python 中实现，那么使用 SWIG，C 扩展库也可以提供给许多其他语言。如果你希望用不同语言编写的多个子系统协同工作，那么你的 C（或 C++）扩展就可以成为合作的核心。

安装 SWIG 的方式与其他 Python 工具类似：

*   你可以从网站 [`www.swig.org`](http://www.swig.org) 获取 SWIG（见图 17-9）。

*   许多 UNIX/Linux 发行版都自带 SWIG。许多包管理器允许你直接安装它（例如，使用 `brew install swig` 或 `sudo apt install swig`）。

*   Windows 有二进制安装程序。

*   自己编译源代码只需调用 `configure` 和 `make install`。

如果你在安装 SWIG 时遇到问题，你应该能在网站上找到有用的信息。

![](img/118156_4_En_17_Fig9_HTML.jpg)

下载 Swig 的网页截图。信息和关联细节在左侧面板中给出。右侧面板提供了一个 Swig 使用调查。底部有一个提交按钮。

图 17-9

从网页下载 Swig 时选择你想要的配置

### 它能做什么？

使用 SWIG 是一个简单的过程，前提是你有一些 C 代码。

1.  为你的代码编写一个 *接口文件*。这与 C 头文件非常相似（在简单情况下，你可以直接使用你的头文件）。

2.  在接口文件上运行 SWIG，以自动生成一些更多的 C 代码（*包装代码*）。

3.  将原始 C 代码与生成的包装代码一起编译，以生成共享库。

在以下内容中，我将讨论这些步骤中的每一个，从一些 C 代码开始。

### 我更喜欢 Pi

回文（如本节标题）是一个句子，当忽略空格和标点符号等时，读起来与原句相同。假设你想识别巨大的回文，不允许空格和类似的东西。也许你需要它来分析蛋白质序列或类似的东西。（当然，如果这是一个纯 Python 程序的问题，字符串必须非常大，但这将是问题所在。让我们假设字符串非常大，你需要做大量的这些检查。）你决定编写一段 C 代码来处理它（或者你可能找到了一些现成的代码——如前所述，使用现有的 C 代码在 Python 中是 SWIG 的主要用途之一）。列表 17-3 显示了一个可能的实现，将代码复制到文本编辑器中，并将其保存为新空目录中的 `palindrome.c`。

```
#include 
int is_palindrome(char *text) {
int i, n=strlen(text);
for (i = 0; i <= n/2; ++i) {
if (text[i] != text[n-i-1]) return 0;
}
return 1;
}
列表 17-3
检测回文的简单 C 函数（palindrome.c）
```

仅供参考，列表 17-4 显示了一个等效的纯 Python 函数。

```
def is_palindrome(text):
n = len(text)
for i in range(len(text) // 2):
if text[i] != text[n-i-1]:
return False
return True
列表 17-4
Python 中的回文检测
```

你将在稍后了解如何编译和使用 C 代码。

### 接口文件

假设你将列表 17-3 中的代码放入一个名为 `palindrome.c` 的文件中，你现在应该在名为 `palindrome.i` 的文件中放入接口描述。在许多情况下，如果你定义了一个头文件（即 `palindrome.h`），SWIG 可能能够从那里获取所需的信息。所以如果你有一个头文件，请随意尝试使用它。明确编写接口文件的一个原因是你可以调整 SWIG 实际包装代码的方式；最重要的调整是排除某些内容。例如，如果你正在包装一个庞大的 C 库，你可能只想导出几个函数到 Python。在这种情况下，你只需在接口文件中放入你想要导出的函数即可。

在接口文件中，你只需声明你想要导出的所有函数（和变量），就像在头文件中一样。此外，在顶部有一个部分（由 `%{` 和 `%}` 分隔），你指定包含的头文件（例如，在我们的例子中是 `string.h`），在它之前，有一个 `%module` 声明，给出模块的名称。（其中一些是可选的，并且你可以在接口文件中做更多的事情；有关更多信息，请参阅 SWIG 文档。）列表 17-5 显示了这个接口文件。

```
%module palindrome
%{
#include 
%}
int is_palindrome(char *text);
列表 17-5
回文库的接口（palindrome.i）
```



### 运行 SWIG

运行 SWIG 可能是整个过程中最简单的一部分。尽管有许多命令行选项可用（尝试运行 `swig -help` 以获取选项列表），但唯一需要的选项是 `python` 选项，以确保 SWIG 包装您的 C 代码，以便您可以在 Python 中使用它。另一个您可能发现有用的选项是 `-c++`，如果您正在包装 C++ 库，则使用它。在这种情况下，还需要将 Swig 安装目录的路径添加到 PATH 环境变量中，就像前面几节中为其他编译器所做的那样。

现在，在您保存 `palindrome.i` 和 `palindrome.c` 文件的同目录下，您可以使用接口文件（或者，如果您愿意，一个头文件）运行 SWIG，如下所示：

```
$ swig -python palindrome.i
```

在此之后，您应该有两个新文件：一个名为 `palindrome_wrap.c`，另一个名为 `palindrome.py`。

### 编译、链接和使用

如果您认为编译过程可能有点神秘，您并不孤单。如果您自动化编译（例如，使用 makefile），则用户需要通过指定他们的 Python 安装位置、与他们的编译器一起使用的特定选项以及，最重要的是，要使用的编译器来配置设置。您可以通过使用 `setuptools` 来优雅地避免这种情况。实际上，它直接支持 SWIG，因此您甚至不需要手动运行它！您只需编写代码和接口文件，将它们作为源文件添加，然后运行您的设置脚本。

为此，我们需要一个名为 `setup.py` 的文件，我们将放置生成模块所需的指令。将列表 17-6 中的代码复制并保存为与 C 源文件相同的目录中的 `setup.py`。

```
"""
setup.py 文件用于 SWIG
"""
from setuptools import setup, Extension
palindrome_module = Extension('_palindrome',
sources=['palindrome.i', 'palindrome.c'],
)
setup (name        = 'palindrome',
version     = '0.1',
author      = "SWIG Docs",
description = """简单的 swig 示例来自文档""",
ext_modules = [palindrome_module],
py_modules  = ["palindrome"],
)
Listing 17-6
使用 setuptools 编译模块的 setup.py 文件
```

请注意，该脚本使用 `setuptools` 库（将在下一章中讨论）。为了使您的代码正常工作，您需要安装它，如下所示：

```
$ pip install setuptools
```

文件保存后，打开终端并转到包含所有源文件的目录。从这里运行以下命令：

```
$ python setup.py build_ext --inplace
```

所有源文件的编译将立即开始，然后开始组件的链接。最后，将生成库文件。这种方法的美妙之处在于它适应不同的操作系统，隐藏了用户不需要了解的细节。例如，在 Windows 上，您最终会得到一个名为类似 `_palindrome.cp311-win_amd64.pyd` 的文件，其中名称显示了 Python 版本、操作系统和使用的处理器。在 Ubuntu 上，您将得到类似 `_palindrome.cpython-310-x86_64-linux-gnu.so` 的文件。

另一种方法是逐个手动执行单个编译和链接命令。为了正确执行，您需要知道您在哪里保存了 Python 分发的源代码（或者至少是名为 `pyconfig.h` 和 `Python.h` 的头文件；您可能可以在 Python 安装根目录和 `Include` 子目录中找到这些文件）。您还需要找出正确的开关，以便使用您选择的 C 编译器将您的代码编译成共享库。

让我们首先看看如何在 Linux 中使用 `gcc` 编译器来完成这项工作。假设所有必要的包含文件都位于一个地方，例如 `/usr/include/python3.10`（根据需要更新版本号），以下命令应该可以解决问题：

```
$ gcc -c palindrome.c
$ gcc -I/usr/include/python3.10 -fPIC -c palindrome_wrap.c
$ gcc -shared palindrome.o palindrome_wrap.o -L/usr/lib/python3.10 -lpython3.10 -o _palindrome.so
```

在 Windows 上，您可以通过安装 MinGW-w64（从 `https://winlibs.com/` 下载最新版本）来使用 `gcc` 编译器，它是 GNU 编译器集合（GCC）的本地 Windows 端口，具有可自由分发的导入库和头文件，用于构建本地 Windows 应用程序。安装完成后，将安装目录（`C:/mingw64/bin`）添加到 PATH 环境变量中。

首先，您应该准备系统上安装的 Python 版本的库，以便它可以由 MinGW-w64 的 GCC 编译器使用。以下是需要运行的命令序列以获取 `libpython.a` 库，您可以使用它进行所有涉及 Python 的 DLL 编译：

```
> gendef C:\Python311\python311.dll
> dlltool -D python311.dll -d python311.def -l libpython311.a
```

记住，根据您的系统更改命令中的路径。

现在，只需将 `libpython311.a` 库复制到包含您当前 Python 版本库的目录中。在我的情况下，这将是在 `C:\Python311\libs`。现在，您应该能够使用以下命令创建共享库：

```
> gcc -c palindrome.c
> gcc -I C:\Python311\include -c palindrome_wrap.c
> gcc -shared palindrome.o palindrome_wrap.o -L C:\Python311\libs -lpython311 -o _palindrome.pyd
```

在 macOS 上，您可以执行以下操作（其中 `PYTHON_HOME` 如果您使用的是官方 Python 安装，则为 `/Library/Frameworks/Python.framework/Versions/Current`）：

```
$ gcc -dynamic -I$PYTHON_HOME/include/python3.5 -c palindrome.c
$ gcc -dynamic -I$PYTHON_HOME/include/python3.5 -c palindrome_wrap.c
$ gcc -dynamiclib palindrome_wrap.o palindrome.o -o _palindrome.so -Wl, -undefined, dynamic_lookup
```

注意

如果您正在使用包管理器（这在许多 Linux 平台上很常见），您可能需要安装一个单独的包（例如 `python-dev`），以获取编译扩展所需的头文件。

在这些神秘的黑魔法咒语之后，您应该得到一个非常有用的文件名为 `_palindrome.so`（或 `_palindrome.pyd`）。这是您的 *共享库*，可以直接导入到 Python 中（如果它放在您的 `PYTHONPATH` 中，例如当前目录）：

```
>>> import palindrome
>>> dir(palindrome)
['_SwigNonDynamicMeta', '__builtin__', '__builtins__', '__cached__', '__doc__', '__file__', '__loader__', '__name__', '__package__', '__spec__', '_palindrome', '_swig_add_metaclass', '_swig_python_version_info', '_swig_repr', '_swig_setattr_nondynamic_class_variable', '_swig_setattr_nondynamic_instance_variable', 'is_palindrome']
>>> alpal.is_palindrome('ipreferpi')

>>> palindrome.is_palindrome('notlob')

```

### 在自己的项目中修改

SWIG 在幕后执行了很多魔法，但并非所有这些魔法都是绝对必要的。如果您想接近金属并咬紧牙关，换句话说，您当然可以自己编写包装代码，或者简单地编写使用 Python C API 的 C 代码。

Python C API 有自己的手册，即 Python/C API 参考手册（[`docs.python.org/3/c-api`](https://docs.python.org/3/c-api)）。在标准库手册的相关部分中可以找到更温和的介绍（[`docs.python.org/3/extending`](https://docs.python.org/3/extending)）。我会尽量更温和（更简短）地介绍。如果您对我在这里省略的内容（相当多）感到好奇，您应该查看官方文档。



### 引用计数

如果你之前没有使用过它，引用计数可能是你在本节中遇到的最陌生的概念之一，尽管它实际上并不那么复杂。在 Python 中，内存使用是自动处理的——你只需创建对象，当它们不再被使用时就会消失。在 C 中，情况并非如此。你必须明确地*释放*不再使用的对象（或者更确切地说，是释放内存块）。如果不这样做，你的程序可能会开始占用越来越多的内存，这就是所谓的*内存泄漏*。

当编写 Python 扩展时，你可以访问 Python 在“幕后”用于管理内存的相同工具，其中之一就是引用计数。其想法是，只要你的代码的某些部分有对对象的引用（即在 C 术语中，指向它的指针），它就不应该被释放。然而，一旦对象的引用数达到零，这个数字就不再增加——没有代码可以创建新的引用，它只是在内存中“自由浮动”。在这个时候，可以安全地释放它。引用计数自动化了这个过程。你遵循一系列规则，在各种情况下增加或减少对象的引用计数（通过 Python API 的一部分），如果计数达到零，对象将自动释放。这意味着没有单个代码片段有管理对象的唯一责任。你可以创建一个对象，从函数中返回它，然后忘记它，安全地知道当它不再需要时它会消失。

你使用两个宏，分别称为 `Py_INCREF` 和 `Py_DECREF`，来增加和减少对象的引用计数。你可以在 Python 文档中找到有关如何使用这些宏的详细信息，但这里的关键是：

*   你不能*拥有*一个对象，但你可以说拥有一个*引用*。对象的引用计数是该对象拥有的引用数量。

*   如果你拥有一个引用，你负责在不再需要引用时调用 `Py_DECREF`。

*   如果你临时*借用*一个引用，当你完成对象时不应调用 `Py_DECREF`；这是所有者的责任。

**注意**

你绝对不应该在所有者处理完引用之后使用借用的引用。请参阅文档中的“薄冰”部分，以获取更多有关保持安全的一些建议。

*   你可以通过调用 `Py_INCREF` 将借用的引用转换为拥有的引用。这创建了一个*新的*拥有的引用；原始所有者仍然拥有原始引用。

*   当你将对象作为参数接收时，取决于你是否想要将其引用的所有权转移（例如，如果你打算将其存储在某个地方）或者你只是想要借用它。这应该被清楚地记录。如果你的函数从 Python 调用，简单地借用是安全的——对象将在函数调用期间存在。然而，如果你的函数从 C 调用，这不能保证，你可能想要创建一个拥有的引用，然后在完成时释放它。

理想情况下，当我们稍后通过具体的例子来解释时，这一切都会变得更加清晰。

更多垃圾回收

引用计数是一种*垃圾回收*形式，其中术语*垃圾*指的是对程序不再有用的对象。Python 还使用更复杂的算法来检测*循环*垃圾；即只引用彼此（因此具有非零引用计数）但没有其他对象引用它们的对象。

你可以在你的 Python 程序中通过 `gc` 模块访问 Python 垃圾回收器。你可以在 Python 库参考中找到更多关于它的信息（[`https://docs.python.org/3/library/gc.xhtml`](https://docs.python.org/3/library/gc.xhtml)）。

### 扩展框架

编写 Python C 扩展需要大量的通用代码，这就是为什么像 SWIG 和 Cython 这样的工具如此受欢迎。自动化通用代码是前进的方向。虽然手动操作可以是一个很好的学习经历，但确实如此。你实际上在代码结构上有相当大的自由度。我只会向你展示一种可行的方法。

首先，要记住的是，`Python.h` 头文件必须首先包含，在其他标准头文件之前。这是因为，在某些平台上，它可能会执行一些应该由其他头文件使用的重定义。所以，为了简单起见，只需将以下内容：

```
#include 
```

作为你代码的第一行。

你的函数可以命名为任何你想要的名字。它应该是 `static`，返回一个指向 `PyObject` 类型对象的指针（一个拥有的引用），并接受两个参数，这两个参数也是指向 `PyObject` 的指针。这些对象通常被称为 `self` 和 `args`（其中 `self` 是 self 对象，或 `NULL`，而 `args` 是参数的元组）。换句话说，函数应该看起来像这样：

```
static PyObject *somename(PyObject *self, PyObject *args) {
PyObject *result;
/* 在这里做些事情，包括分配 result。 */
Py_INCREF(result); /* 只有在需要时！ */
return result;
}
```

`self` 参数实际上只在绑定方法中使用。在其他函数中，它将简单地是一个 `NULL` 指针。

请注意，对 `Py_INCREF` 的调用可能不是必需的。如果对象在函数中创建（例如，使用像 `Py_BuildValue` 这样的实用函数），函数将*已经*拥有对该对象的引用，并可以简单地返回它。然而，如果你想要从你的函数返回 `None`，你应该使用现有的对象 `Py_None`。在这种情况下，函数*不*拥有对 `Py_None` 的引用，因此应该在返回之前调用 `Py_INCREF(Py_None)`。

`args` 参数包含你的函数的所有参数（除非存在，则为 `self` 参数）。要提取对象，你使用函数 `PyArg_ParseTuple`（用于位置参数）和 `PyArg_ParseTupleAndKeywords`（用于位置和关键字参数）。我将坚持使用位置参数。

`PyArg_ParseTuple` 函数具有以下签名：

```
int PyArg_ParseTuple(PyObject *args, char *format, ...);
```

格式字符串描述了你期望的参数，然后你提供你想要填充的变量的地址。返回值是一个布尔值。如果它是真的，那么一切顺利；否则，发生了错误。如果发生错误，将已准备好引发异常的正确准备工作（你可以在文档中了解更多关于这一点），你只需要返回 `NULL` 来启动这个过程。所以，如果你不期望任何参数（一个空的格式字符串），以下是一个处理参数的有用方法：

```
if (!PyArg_ParseTuple(args, "")) {
return NULL;
}
```

如果代码在这一点之后继续执行，你知道你有了你的参数（在这种情况下，没有参数）。格式字符串可以像 `"s"` 一样是字符串，像 `"i"` 一样是整数，像 `"o"` 一样是 Python 对象，可能的组合如 `"iis"` 表示两个整数和一个字符串。有许多更多的格式字符串代码。有关如何编写格式字符串的完整参考可以在 Python/C API 参考手册中找到（[`https://docs.python.org/3/c-api/arg.xhtml`](https://docs.python.org/3/c-api/arg.xhtml)）。

注意

你还可以在扩展模块中创建自己的内置类型和类。这实际上并不难，但仍然是一个相当复杂的话题。如果你主要需要将瓶颈代码分解到 C 中，使用函数可能已经足够满足你的大部分需求。如果你想了解如何创建类型和类，Python 文档是一个很好的信息来源。

一旦你放置了你的函数，还需要一些额外的包装来使你的 C 代码作为一个模块运行。



## 摘要

扩展 Python 是一个庞大的主题。本章提供的微小视角包括以下内容：

*   **扩展哲学**：Python 扩展主要用于两件事：使用现有的（遗留）代码或加快瓶颈。如果你从头开始编写自己的代码，尝试在 Python 中进行原型设计，找到瓶颈，并在需要时将其作为扩展提取出来。事先封装潜在的瓶颈可能很有用。

*   **Jython 和 IronPython**：扩展这些 Python 实现相当容易。你只需将你的扩展作为底层实现（Jython 的 Java 和 IronPython 的 C# 或其他 .NET 语言）中的库来实现，代码就可以立即从 Python 中使用。

*   **扩展方法**：有许多工具可用于扩展或加快你的代码。你可以找到使 C 代码更容易集成到你的 Python 程序中的工具，用于加快常见的操作，如数值数组操作，以及加快 Python 本身。这些工具包括 SWIG、Cython、Weave、NumPy、ctypes 和 subprocess。

*   **SWIG**：SWIG 是一个用于自动生成 C 库包装代码的工具。包装代码负责处理 Python C API，因此你不必处理它。SWIG 是扩展 Python 最简单、最流行的方法之一。

*   **使用 Python/C API**：你可以自己编写可以导入到 Python 中的共享库的 C 代码。为此，你必须遵循 Python/C API。对于每个函数，你需要注意的事项包括引用计数、提取参数和构建返回值。还需要一定量的代码才能使 C 库作为模块工作，包括列出模块中的函数和创建模块初始化函数。

### 本章新功能

| 函数 | 描述 |
| --- | --- |
| `Py_INCREF(obj)` | 增加对象 `obj` 的引用计数 |
| `Py_DECREF(obj)` | 减少对象 `obj` 的引用计数 |
| `PyArg_ParseTuple(args, fmt, ...)` | 提取位置参数 |
| `PyArg_ParseTupleAndKeywords(args, kws, fmt, kwlist)` | 提取位置 *和* 关键字参数 |
| `PyBuildValue(fmt, value)` | 从 C 值构建 `PyObject` |

### 接下来是什么？

现在你应该有一些真正酷的程序，或者至少有一些真正酷的程序想法。一旦你有了想要与世界分享的东西（而且你确实想与世界分享你的代码，不是吗？），下一章可以成为你的下一步。

