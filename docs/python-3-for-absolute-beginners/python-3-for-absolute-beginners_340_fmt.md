# 使用 `*` 通配符形式导入 "convert"

`__all__ = ["convert"]`

让我们来试试看：

```python
>>> import pirate

>>> dir(pirate)

['__all__', '__builtins__', '__doc__', '__file__', '__name__', '__package__',

'__path__', 'convert', 'strings']

>>> from pirate import *

>>> convert

<module 'convert' from 'convert.py'>

>>> strings

Traceback (most recent call last):

File "<stdin>", line 1, in <module>

NameError: name 'strings' is not defined
```

请注意，正如我们讨论 Python 执行过程和 Python 内部机制时所述，当 Python 导入包时，`__init__.py` 脚本中的任何内容都会被执行。这一点可以从示例中看出：`__init__.py` 中 `import` 语句的变量结果会传播到最终代码中。但请尝试在 `__init__.py` 中添加 `print("foo")`，并观察以下输出：

```python
>>> from pirate import convert

foo

>>> # 现在导入包的根目录不会执行任何操作

... import pirate

>>> # 因此我们显式地重新加载它

... import imp

>>> imp.reload(pirate)

foo

<module 'pirate' from 'pirate/__init__.py'>
```

下载于 WoweBook.Com

第 11 章 ■ 使用模块和包复用代码

```python
>>> # 重新导入子模块不会执行任何操作

... from pirate import convert

>>> # 重新加载它也不会

... imp.reload(convert)

<module 'convert' from 'convert.py'>

>>>
```

这与包和模块的其他行为一致：只有在首次导入（需要读取 `__init__.py`）时，`__init__.py` 才会实际执行；要再次执行它，必须显式地重新加载 `pirate`。与模块文件一样，`__init__.py` 文件并没有什么特殊之处：Python 会像执行普通代码一样执行它们。因此，它们可以包含类或方法定义、包级变量，甚至控制流（如 `if...else` 语句或异常处理）。所有这些内容都会在首次从包中导入任何内容时被执行。

## Python 包的世界

正如本章所述，包是提供可复用代码的绝佳方式，而 Python 本身也附带了许多能让开发更轻松的包。我们将在下一节中介绍它们，然后探讨一些由 Python 社区贡献的第三方包。

### 标准模块

Python 附带了一个标准库模块，提供实用（尽管基础）的功能。具体模块列表因操作系统而异，主要体现在系统模块上，例如：Unix 和 Linux 的 Python 发行版支持 POSIX 系统调用、Unix 用户和组以及终端（命令提示符）函数，而 Microsoft Windows 的 Python 则包含访问 Windows 注册表和 Windows 安装程序文件的模块。

不过，总体而言，标准模块列表在不同发行版中基本相同，而且相当庞大！这意味着你拥有一个庞大的工具包可供使用。在编写自己的代码或下载他人贡献的代码之前，请务必先检查标准模块提供的功能。

从标准库导入与从自己编写的模块导入一样简单：标准库位于 `sys.path` 中，因此 Python 的 `import` 语句总能找到其中的模块。事实上，我在清单 11-2 中悄悄使用了标准库中的 `random` 模块。

为了帮助你找到标准库中所需的功能，Python 的官方在线文档提供了所有模块的完整且最新的列表。其中包含支持字符串格式化和正则表达式的代码，以及进程间通信和操作系统相关的代码。还有一个大型库，包含用于日期和时间解析、格式化以及处理日历的函数。你可以使用多媒体功能处理音频和视频，如果你正在处理网站、API 和类似的混搭技术，还有一长串模块可用于与 HTTP、FTP 和电子邮件等技术进行交互。

### 安装贡献包

最终，你会觉得核心库提供的功能不够用，而自己编写又需要花费大量时间。幸运的是，活跃且分布广泛的 Python 开发者社区很可能已经解决了你遇到的问题。他们编写的大部分代码都是免费提供的，并且许多代码都采用开源许可证发布，因此你可以自由地查看开发者的成果，在某些情况下还可以进行编辑。但请注意：你做出的任何更改很可能不会得到社区的支持，除非你将更改贡献回去并被接受。支持选项将严重依赖于软件所采用的许可证。

最简单的贡献包是一个单独的模块文件。下载后，它可以放在 Python 的 `sys.path` 中的任何位置——甚至放在程序自己的目录中（如果你不需要在其他地方使用它，或者不介意保留多个副本）——然后立即通过 `import` 语句使用。

存储下载模块的公认位置是 `sys.path` 上的 `site-packages` 目录之一。

大型、复杂的包通常会附带安装说明。最基本的发行形式是某种压缩文件，如 zip、GZip 或 BZip。解压后通常会提供一个包目录层次结构，每个子目录中都有 `__init__.py` 文件。有时你只需将顶层目录放在 `sys.path` 的某个位置，包就会被 `import` 发现。Python 包也经常使用 `.egg` 格式，通常可以像解压后的包一样直接放入 `sys.path` 的目录中。

有时 ZIP 文件会包含一个 `setup.py` 文件，或者 eggs 需要特殊安装：请检查包中包含的任何 README 文件。在第一种情况下，包已按照 Distutils Python 标准准备，你通常需要运行 `setup.py` 文件（确保你使用的是正确版本的 Python）：

```bash
% cd unpacked_zipfile_directory

% python setup.py install
```

Eggs 可以通过 Easy Install Python 包管理器安装。这是一个用于安装 Python 包的独立基础设施，包括按名称搜索在线 Python 包索引 (PyPI) 的功能。以下是 Easy Install 语法的一些示例：

```bash
% # 通过指定名称安装 PyPI 中的包

% easy_install pylint

% # 从网络上的 zip 文件或 egg 安装包

% easy_install http://example.com/NewPackage-1.2.3.tgz

% # 安装已下载的 egg

% easy_install Desktop/Documents/NewPackage.egg
```

包也可能以特定操作系统的安装程序形式分发。开发者可能提供 Windows 安装程序、RedHat Linux 包或 Debian/Ubuntu 包。这些安装起来也很简单，但你应该遵循操作系统的说明。

请注意，安装 eggs 和运行任何 `setup.py` 文件可能需要你拥有机器的完全管理员权限：如果你在共享的 Web 主机上进行开发，可能需要与系统管理员讨论安装此类包，因为它们可能会对服务器上所有 Python 用户产生连锁影响。

一如既往，你只应安装来自可信来源的软件。请检查你下载的软件是否来自该来源，并且没有意外点击到不可信网站的链接。如有疑问，请与软件开发者确认。此外，考虑使用校验和软件来确保你的下载内容与原始开发者预期的一致。许多开源项目都会发布其包的校验和，其开发者社区也会有文档解释其工作原理。

下载于 WoweBook.Com

第 11 章 ■ 使用模块和包复用代码

### 来自 Python 世界的三个示例

为了让你了解现有解决方案的类型，下面我们将讨论三个简单但特别精巧的模块。选择它们并非因为它们是最令人印象深刻的模块，而是因为它们免费、易用，并且能解决常见（且在某种程度上相当枯燥）的问题，否则你可能会花费大量时间自己解决！

#### csv

该模块用于处理逗号分隔值（CSV）文件格式。大多数电子表格数据都可以导出为 CSV，生成纯文本文件。然而，CSV 没有公认的标准，因此该模块与其他操作一起，让你不必过多担心你的 Python 文件是否在处理某种特定变体。

确实存在许多其他模块可以处理更复杂的电子表格文件类型，但 `csv` 模块是核心 Python 发行版的一部分。鉴于它可以立即使用，并且电子表格中的大部分数据都可以导出为 CSV 格式，因此 `csv` 是从程序中导入或导出结构化数据的有用工具。

清单 11-6 包含一个示例 CSV 电子表格，代表一些购买记录。第一列是商品名称；第二列是商品数量，第三列是每件商品的价格。将其保存到名为 `purchases.csv` 的文件中。

**清单 11-6.** 用于与清单 11-7 一起解析的示例 CSV 电子表格

```
Gromit,5,0.57

Widget,2,1.20

Splatchet,10,0.27

Snorklet,3,0.99
```

你可以使用清单 11-7 中的代码操作此 CSV 文件。将此文件保存为`csv_demo.py`，并从命令行运行它：你应该会看到清单 11-7 之后所示的输出。

**清单 11-7.** `csv`模块

```python
import csv
```