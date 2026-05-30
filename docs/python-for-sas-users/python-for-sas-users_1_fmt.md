# 1. 为什么选择 Python？

对于数据科学家来说，有大量实质性的开源软件项目可供选择，那么为什么选择 Python？^(²) 毕竟，还有 R 语言。R 是一种健壮且支持良好的语言，最初由统计学家为统计学家编写。我们的观点并非推崇一种语言而贬低另一种。目标是说明将 Python 添加到 SAS 用户的工具箱中，如何成为一项宝贵的技能增强手段。此外，Bob Muenchen 已经撰写了 *R for SAS and SPSS Users*。^(³)

Python 广泛应用于从 Web 和互联网开发到科学和数值分析的各种计算应用。它源自科学和技术计算领域的血统，使其天然适合数据分析。这也是 Google 如此广泛地使用它，并为程序员开发了出色教程的原因之一。^(⁴)

也许关于“为什么选择 Python”的最佳答案，体现在 Tim Peters 所写的 *Python 之禅* 中。^(⁵) 虽然这些是用于影响像 Python 这类语言开发的设计原则，但它们（大部分）也适用于我们自身的努力。这些格言值得收藏并定期重读。

## 设置 Python 环境

新 Python 用户面临的首要问题之一是使用哪个版本，Python 2 还是 Python 3。在撰写本书时，我们使用了 Python 3.6.4（版本 3.6，维护版本 4）。Python 的当前版本是 3.7.2，于 2018 年 12 月 24 日发布。Python 3.8.0 版本预计于 2019 年 11 月发布。与任何语言一样，随着开发者进行功能改进，语法会发生细微变化，Python 也不例外。我们选择 Python 3.6，因为这是撰写本书时的最新版本，并且 3.7 版本的发布并未影响任何章节。你可以阅读更多关于 Python 2 和 Python 3 之间差异的内容。^(⁶)

Python 的一个吸引人之处在于社区贡献模块的可用性。Python 附带一个基础库或核心模块集，称为标准库。由于 Python 的设计，个人和组织贡献了数千个额外的模块，这些模块大多用 Python 编写。对用于预测任何行星在太空中位置的天文计算感兴趣？那么 `kplr` 包就是你所需要的。^(⁷) 更贴近实际，我们将利用 `python-dateutil` 2.7.3 包来扩展 Python 处理日期时间算术的基础能力。^(⁸)

正如你可以通过多种方式配置 SAS 开发环境一样，Python 也是如此。虽然有各种 Python 实现，例如 `Jython`、`IronPython` 和 `PyPy`，旨在简化生活，但组织会为你打包发行版，这样你就不必理解依赖关系或使用构建脚本来组装自定义环境。在撰写本文时，我们使用的是适用于 Windows 10 的 Anaconda 发行版 5.2.0，可在 Anaconda 的发行页面 [`www.anaconda.com/download/`](http://www.anaconda.com/download/) 找到。

Python 的 Anaconda 发行版也支持 OSX 和 Linux。它们通过提供熟悉的工具来安装、卸载、升级、确定包依赖关系等，方便地为你处理所有细节。但它们所做的远不止提供一个便捷的发行版。它们提供详细的文档，支持一个充满热情的用户社区，并围绕免费发行版提供受支持的企业级产品。

## Windows 系统下 Anaconda3 的安装流程

以下文本描述了安装 Python 3.6 新版本的步骤。如果您已安装旧版本，可以卸载旧版本，或按照 [`https://conda.io/docs/user-guide/tasks/manage-python.html`](https://conda.io/docs/user-guide/tasks/manage-python.html) 上的说明管理多个 Python 安装。

1.  从 [`www.anaconda.com/download/`](http://www.anaconda.com/download/) 下载适用于 Python 3.6 的 Windows 版 `Anaconda3-5.2.0` 安装程序。选择 32 位或 64 位安装程序（取决于您的 Windows 机器架构）。

2.  在您机器上的下载位置，您应该会看到用于启动 Windows 安装程序的文件 `Anaconda3-5.2.0-Windows-x86-64.exe`（假设您的 Windows 机器是 64 位的）。

3.  启动 Windows 安装程序（见图 1-1）。

    ![../images/440803_1_En_1_Chapter/440803_1_En_1_Fig1_HTML.jpg](img/440803_1_En_1_Fig1_HTML.jpg)

    图 1-1

    Windows 安装程序

4.  点击“下一步”查看许可协议，然后点击“我同意”按钮（见图 1-2）。

    ![../images/440803_1_En_1_Chapter/440803_1_En_1_Fig2_HTML.jpg](img/440803_1_En_1_Fig2_HTML.jpg)

    图 1-2

    许可协议

5.  选择安装类型：单用户或多用户（见图 1-3）。

    ![../images/440803_1_En_1_Chapter/440803_1_En_1_Fig3_HTML.jpg](img/440803_1_En_1_Fig3_HTML.jpg)

    图 1-3

    选择安装类型

6.  选择安装位置（见图 1-4）。

    ![../images/440803_1_En_1_Chapter/440803_1_En_1_Fig4_HTML.jpg](img/440803_1_En_1_Fig4_HTML.jpg)

    图 1-4

    选择安装位置

7.  通过确保勾选“将 Anaconda 注册为我的默认 Python 3.6”复选框，将 Anaconda 注册为默认的 Python 3.6 安装。按下“安装”按钮（见图 1-5）。

    ![../images/440803_1_En_1_Chapter/440803_1_En_1_Fig5_HTML.jpg](img/440803_1_En_1_Fig5_HTML.jpg)

    图 1-5

    高级安装选项

8.  开始安装过程（见图 1-6）。系统可能会询问您是否要安装 Microsoft 的 Visual Studio Code。Visual Studio 为构建和调试 Python 脚本提供了可视化界面。这是一个可选组件，本书中不会使用。

    ![../images/440803_1_En_1_Chapter/440803_1_En_1_Fig6_HTML.jpg](img/440803_1_En_1_Fig6_HTML.jpg)

    图 1-6

    开始安装

9.  通过打开 Windows 命令提示符窗口并输入（在 `>` 符号提示符后）来验证安装：

```
> python
```

假设安装正确完成，输出应类似于清单 1-1。

```
C:\Users\randy>python
Python 3.6.5 |Anaconda, Inc.| (default, Mar 29 2018, 13:32:41) [MSC v.1900 64 bit (AMD64)] on win32
Type "help", "copyright", "credits" or "license" for more information.
>>>
清单 1-1
Windows 的 Python 命令
```

这表明安装已完成，包括对 Windows 环境变量 `PATH` 的修改。

### Windows 系统下 Python 安装故障排除

如果您收到错误消息“'Python' 不是内部或外部命令”，请确保 Windows `PATH` 环境变量已更新，以包含 Python 安装目录的位置。

1.  在 Windows 10 上，打开文件资源管理器，为“此电脑”选择“属性”（见图 1-7）。

    ![../images/440803_1_En_1_Chapter/440803_1_En_1_Fig7_HTML.jpg](img/440803_1_En_1_Fig7_HTML.jpg)

    图 1-7

    电脑属性

2.  右键单击“属性”对话框，打开系统控制面板（见图 1-8）。

    ![../images/440803_1_En_1_Chapter/440803_1_En_1_Fig8_HTML.jpg](img/440803_1_En_1_Fig8_HTML.jpg)

    图 1-8

    电脑控制面板

3.  选择系统属性的“高级”选项卡，然后按下“环境变量…”按钮（见图 1-9）。

    ![../images/440803_1_En_1_Chapter/440803_1_En_1_Fig9_HTML.jpg](img/440803_1_En_1_Fig9_HTML.jpg)

    图 1-9

    高级系统属性

4.  高亮选中“Path”环境变量（见图 1-10）。

![../images/440803_1_En_1_Chapter/440803_1_En_1_Fig10_HTML.jpg](img/440803_1_En_1_Fig10_HTML.jpg)

图 1-10

环境变量

5.  通过点击“新建”按钮编辑 `Path` 环境变量（见图 1-11）。

    ![../images/440803_1_En_1_Chapter/440803_1_En_1_Fig11_HTML.jpg](img/440803_1_En_1_Fig11_HTML.jpg)

    图 1-11

    编辑环境变量

6.  添加上文“Windows 系统下 Anaconda3 的安装流程”中步骤 6 指定的 Anaconda Python 安装路径（见图 1-12）。

    ![../images/440803_1_En_1_Chapter/440803_1_En_1_Fig12_HTML.jpg](img/440803_1_En_1_Fig12_HTML.jpg)

    图 1-12

    将 Anaconda3 添加到 `Path`

7.  确保您输入的路径正确，然后点击“确定”。

8.  要验证，请启动一个新的 Windows 命令提示符并输入命令“Python”。输出应类似于清单 1-2 中的内容。

```
C:\Users\randy>python
Python 3.6.5 |Anaconda, Inc.| (default, Mar 29 2018, 13:32:41) [MSC v.1900 64 bit (AMD64)] on win32
Type "help", "copyright", "credits" or "license" for more information.
>>>
清单 1-2
验证 Windows 的 Python
```

三个尖括号 (`>>>`) 是 Python 3 的默认提示符。

## Linux 系统下 Anaconda3 的安装流程

以下是在 Linux 环境中安装 Python 3.6 的步骤。

1.  从 [`www.anaconda.com/download/`](https://www.anaconda.com/download/) 下载适用于 Linux 的 Python 3.6 版 `Anaconda3-5.2.0` 安装程序。这实际上是一个脚本文件。根据你的机器架构选择 32 位或 64 位安装程序。选择“保存文件”并点击“确定”（见图 1-13）。

    ![../images/440803_1_En_1_Chapter/440803_1_En_1_Fig13_HTML.jpg](img/440803_1_En_1_Fig13_HTML.jpg)

    图 1-13

    执行 Linux 安装

2.  打开一个 Linux 终端窗口，并导航到默认目录 `/<用户主目录>/Downloads` 的位置。

3.  使用 `chmod` 命令更改权限，允许脚本执行。

```
$ cd /home/randy/Downloads
```

4.  如果你使用的是 Bash shell，可以在脚本文件名前加上 `./` 来执行该 shell 脚本（见图 1-14）。

```
$ chmod +x Anaconda3-5.2.0-Linux-x86_64.sh
```

```
$ ./Anaconda3-5.2.0-Linux-x86_64.sh
```

或者，你也可以使用以下命令执行脚本（图 1-14）：

![../images/440803_1_En_1_Chapter/440803_1_En_1_Fig14_HTML.jpg](img/440803_1_En_1_Fig14_HTML.jpg)

图 1-14

执行脚本

```
$ sh Anaconda3-5.1.0-Linux-x86_64.sh
```

5.  按 `<enter>` 键继续并显示许可协议（图 1-15）。

    ![../images/440803_1_En_1_Chapter/440803_1_En_1_Fig15_HTML.jpg](img/440803_1_En_1_Fig15_HTML.jpg)

    图 1-15

    许可协议

6.  输入“yes”并按 `<enter>` 键接受许可条款（图 1-16）。

    ![../images/440803_1_En_1_Chapter/440803_1_En_1_Fig16_HTML.jpg](img/440803_1_En_1_Fig16_HTML.jpg)

    图 1-16

    接受许可条款

7.  确认 Anaconda3 安装目录并按 `<enter>` 键（图 1-17）。

    ![../images/440803_1_En_1_Chapter/440803_1_En_1_Fig17_HTML.jpg](img/440803_1_En_1_Fig17_HTML.jpg)

    图 1-17

    确认安装位置

8.  输入“yes”并按 `<enter>` 键，将 Anaconda3 安装目录附加到 `$PATH` 环境变量中（图 1-18）。

    ![../images/440803_1_En_1_Chapter/440803_1_En_1_Fig18_HTML.jpg](img/440803_1_En_1_Fig18_HTML.jpg)

    图 1-18

    附加到 `$PATH` 变量

系统可能会询问你是否要安装 Microsoft 的 Visual Studio。Visual Studio 为构建和调试 Python 脚本提供了可视化界面。它是一个可选组件，本书中不会使用。

9.  关闭用于执行安装脚本的终端窗口，然后打开一个新的终端窗口以确认安装。此操作将执行你主目录中的 `.bashrc` 文件，并“获取”包含 Anaconda3 安装目录的更新后的 `$PATH` 环境变量（图 1-19）。

    ![../images/440803_1_En_1_Chapter/440803_1_En_1_Fig19_HTML.jpg](img/440803_1_En_1_Fig19_HTML.jpg)

    图 1-19

    确认安装

## 在 Windows 上执行 Python 脚本

现在你已经有了一个可用的 Python 3 版本，我们可以开始了。考虑清单 1-3 中的 Python 程序。这是一个简单的脚本，演示了 Python 的 `for` 循环。方括号 `[ ]` 内包含的数字集合构成了 Python 列表的元素。在 Python 中，列表是一种数据结构，用于保存任意集合的项目。变量 `i` 用作循环的索引。变量 `product` 保存来自算术赋值 `product * i` 的整数值。最后，`print` 函数显示输出。

```
# First Python program using a for loop
numbers = [2, 4, 6, 8, 11]
product = 1
for i in numbers:
product = product * i
print('The product is:', product)
清单 1-3
loop.py 程序
```

注意，似乎没有使用任何符号来结束程序语句。行尾字符用于结束 Python 语句。这也有助于通过将每条语句放在单独的物理行上来提高可读性。

巧合的是，与 SAS 一样，Python 也认可分号作为语句结束符。然而，你很少看到这种情况。这是因为在同一物理行上放置多条语句被认为是对程序可读性的冒犯。

第一行的井号 (`#`) 表示该语句是注释。相同的程序逻辑用 SAS 编写，如清单 1-4 所示。它使用一个带有 `DO/END` 循环的 `NULL DATA` 步和 `PUT` 语句将其输出写入 SAS 日志。本书中的所有 SAS 代码示例均使用 SAS 9.4M5 版本执行。

```
data _null_;
array numbers {5} _TEMPORARY_ (2,4,6,8,11);
product=1;
do i=1 to dim(numbers);
product=product*numbers{i};
end;
put 'The product is: ' product;
run;
清单 1-4
用 SAS 编写的 loop.py 等效程序
```

按照以下步骤在 Windows 上执行 `loop.py` 示例：

1.  使用你喜欢的文本编辑器，从清单 1-3 复制 `loop.py` 脚本。建议不要使用 Windows 记事本，因为它不太可能保留 Python 脚本所需的缩进。Windows 的替代编辑器是 Notepad++，如图 1-20 所示。

![../images/440803_1_En_1_Chapter/440803_1_En_1_Fig20_HTML.jpg](img/440803_1_En_1_Fig20_HTML.jpg)

图 1-20

Notepad++ 编辑器中的 `loop.py` 版本

2.  打开 Windows 命令窗口，并导航到你保存 `loop.py` Python 脚本的目录。

3.  在 Windows 命令窗口中输入以下命令来执行 `loop.py` 脚本：

```
> python loop.py
```

这种执行 Python 脚本的方式等同于以非交互模式执行 SAS 程序。与 SAS 的行为类似，Python 脚本执行产生的任何输出或错误都会显示在 Windows 命令窗口中，如清单 1-5 所示。

```
C:\Users\randy\source\python> python loop.py
The product is: 4224
清单 1-5
loop.py 的输出
```

如果你在执行此脚本时收到错误，很可能是你拼写错了 `loop.py` 脚本的路径或文件名，导致出现清单 1-6 中所示的“没有那个文件或目录”错误消息。

```
C:\Users\randy\source\python> python for_loop.py
python: can't open file 'for_loop.py': [Errno 2] No such file or directory
清单 1-6
没有那个文件或目录
```

为了确保 Python 代码的可读性，对缩进有严格的规定。清单 1-7 中的 Python 程序与清单 1-3 中的 `loop.py` 脚本相同，只是所有语句都左对齐了。请注意，修改后的 `loop.py` 脚本在执行时会引发清单 1-8 中所示的 `IndentationError`。

```
# 第一个使用 for 循环的 Python 程序
numbers = [2, 4, 6, 8, 11]
product = 1
for i in numbers:
product = product * i
print('The product is:', product)
清单 1-7
修改后的 loop.py（无缩进）
```

当修改后的 `loop.py` 脚本被执行时，由于缺少缩进，会引发如清单 1-8 所示的错误。

```
C:\Users\randy\source\python> python loop1.py
File "loop1.py", line 6
product = product * i
^
IndentationError: expected an indented block
清单 1-8
期望缩进块错误
```

一旦你从 Python 强制缩进要求的震惊中恢复过来，你就会发现这是创建和维护易读、易懂代码的一个重要特性。标准的编码实践是使用四个空格，而不是使用 `<TAB>` 键。在“Python 集成开发环境 (IDE)”一节中，你将看到这些及其他格式细节是如何自动为你处理的。

## 大小写敏感

自然，语言关键字、变量和对象名称的错误拼写是错误来源。与 SAS 语言不同，Python 名称是大小写敏感的。考虑清单 1-9 中简单的两行 Python 脚本。

```
C:\Users\randy\python> python
Python 3.6.5 |Anaconda, Inc.| (default, Mar 29 2018, 13:32:41) [MSC v.1900 64 bit (AMD64)] on win32
Type "help", "copyright", "credits" or "license" for more information.
>>> Y=201
>>> print(y)
Traceback (most recent call last):
File "", line 1, in 
NameError: name 'y' is not defined
清单 1-9
大小写敏感
```

Python 脚本可以交互式执行。在这个例子中，我们调用了 `python` 命令。这会导致命令行提示符变为默认的 Python 提示符 `>>>`。要结束交互式 Python 会话，请提交语句 `exit()`。

变量 `Y`（大写）被赋值为整数值 201。Python 的 `print()` 函数被调用时使用了变量 `y`（小写）。由于变量 `y` 当前未在 Python 命名空间中定义，因此会引发 `NameError`。

## 行延续符号

如果你发现有一行代码需要超出物理行（即换行），那么请使用反斜杠 (`\`)。这会使 Python 解释器忽略当前行的物理行结束符，并继续扫描下一个行结束符。Python 的行延续符号如清单 1-10 所示。

```
>>> y = 1 + \
...     2
>>> print(y)

清单 1-10
行延续
```

最后，关于命名选择的一点建议。名称应该具有描述性，因为很可能你就是那个需要在明天重新阅读并理解今天所写代码的人。与任何语言一样，避免使用语言关键字作为对象名称是一个好习惯。

> *一种让你难以写出优雅代码的语言，也会让你难以写出好代码。*
>
> ——埃里克·雷蒙德，为什么选择 Python？^(⁹)

## 在 Linux 上执行 Python 脚本

在 Linux 上执行 Python 脚本的步骤与之前描述的 Windows 上的执行步骤类似。

1.  使用 `nano` 或 `vi` 等编辑器，复制图 1-21 中的 `loop.py` Python 程序。将此文件保存为 `loop.py`。注意，`.py` 扩展名用于表示 Python 脚本（图 1-21）。

    ![../images/440803_1_En_1_Chapter/440803_1_En_1_Fig21_HTML.jpg](img/440803_1_En_1_Fig21_HTML.jpg)

    图 1-21

    显示 `loop.py` 的 `vi` 编辑器

2.  打开一个终端窗口，并导航到你保存 `loop.py` Python 脚本的目录。

3.  使用以下命令执行 `loop.py` Python 脚本：

```
$ python loop.py
```

Python 脚本的执行会将其输出和错误消息写入终端窗口。你应该会看到图 1-22 中的输出。

![../images/440803_1_En_1_Chapter/440803_1_En_1_Fig22_HTML.jpg](img/440803_1_En_1_Fig22_HTML.jpg)

图 1-22

Linux 上 `loop.py` 的输出

既然你已经了解了如何在“非交互模式”下执行 Python 脚本，你可能想知道 Python 中与 SAS 显示管理器或 SAS Studio 客户端等价的东西。这将我们引向下一个主题：“Python 集成开发环境 (IDE)”。

## Python 集成开发环境 (IDE)

为了提高我们的 Python 编码效率，我们需要一个用于交互式脚本开发的工具，而不是我们目前讨论的非交互式方法。我们需要与 SAS 显示管理器或 SAS Studio 等价的东西。

SAS 显示管理器、SAS Enterprise Guide 和 SAS Studio 都是集成开发环境（简称 IDE）的例子。除了编辑 SAS 程序之外，这些 IDE 还提供一系列服务，例如提交程序执行、记录执行日志、呈现输出以及管理资源。例如，在 SAS 显示管理器中，打开 `LIBREF` 窗口以查看已分配的 SAS 数据逻辑库，就是 IDE 能够提供一种非编程方法来直观检查当前会话中分配的 SAS `LIBNAME` 语句的属性和成员的例子。

正如你所料，并非所有 IDE 都生而平等。更复杂的 IDE 允许设置检查点，以便能够“逐步”执行代码，并逐行显示变量值和资源状态。它们还提供了将程序集合存储为连贯包的方法。这些包随后可以重新分发给其他人执行。也许最引人注目的特性是 IDE 如何通过允许多个用户协同工作，来创建、测试和记录由这些工件集合组成的项目，从而促进团队协作。

如果你熟悉 R 并且喜欢使用 RStudio，那么你会欣赏 RStudio 和 Spyder 之间的相似之处。Spyder 是 Anaconda 发行版捆绑的一个组件。图 1-23 展示了 Spyder IDE 执行 `loop.py` 的情况。

![../images/440803_1_En_1_Chapter/440803_1_En_1_Fig23_HTML.jpg](img/440803_1_En_1_Fig23_HTML.jpg)

图 1-23

Spyder IDE 执行 `loop.py`

一个专门为数据科学家社区开发的更有趣的 IDE 是 Jupyter notebook。它使用基于 Web 的界面来编写、执行、测试和记录你的代码。Jupyter notebook 支持超过 40 种语言，包括 Python、R、Scala 和 Julia。它还拥有开放的架构，因此供应商和用户可以为其自己的执行引擎（Jupyter 称之为内核）编写插件。SAS 研究所支持一个在 Linux 上为 Jupyter notebook 运行的精简版 SAS 内核。^(¹⁰)


Jupyter notebook 的一个引人注目的特性是能够在网络上开发和共享它们。本书中使用的所有 Python 示例都是使用 Jupyter notebook 开发的。最棒的是，Anaconda 发行版的 Python 捆绑了 Jupyter notebook IDE。

## Jupyter Notebook

图 1-24 展示了 Jupyter notebook 的起始页面。通过 Windows 开始菜单，你可以使用以下路径启动 Jupyter notebook：

```
开始 -> Anaconda3 -> Jupyter Notebook
```

此操作将在默认浏览器中启动 Jupyter notebook。或者，你也可以在 Windows 上使用命令行命令来启动 notebook：

```
> python -m notebook
```

另一个常用的命令是：

```
> jupyter notebook
```

如果你希望将目录更改为用于存储和检索 Python 脚本的 Windows 文件夹位置，这种方法会很方便。这允许你在启动 notebook 之前更改目录。

![../images/440803_1_En_1_Chapter/440803_1_En_1_Fig24_HTML.jpg](img/440803_1_En_1_Fig24_HTML.jpg)

图 1-24 Jupyter Notebook 主页

要开始一个新项目：

1.  在仪表板（标记为“主页”）上，点击右上角的“New”按钮，然后从下拉菜单中选择“Python 3”。这将启动一个新的未命名 notebook 页面。
2.  将之前创建的 `loop.py` 脚本输入到一个单元格中。你也可以复制之前创建的脚本，直接粘贴到 notebook 单元格中。
3.  点击“播放”按钮来执行你复制到单元格中的代码（图 1-25）。

关于如何使用 Jupyter notebook 的文档很简洁，值得一读。请参阅 [`https://jupyter.org/`](https://jupyter.org/) 。

![../images/440803_1_En_1_Chapter/440803_1_En_1_Fig25_HTML.jpg](img/440803_1_En_1_Fig25_HTML.jpg)

图 1-25 包含 `loop.py` 脚本的 Jupyter Notebook

你可以同时打开多个 notebook，每个 notebook 由一个浏览器标签页表示。你也可以同时打开多个 Jupyter notebook 实例（当打开多个 notebook 时，请注意名称以避免意外覆盖）。

## Linux 上的 Jupyter Notebook

打开一个终端窗口并输入命令：

```
$ jupyter notebook &
```

在 Linux 上，当 Jupyter notebook 处于活动状态时，终端窗口保持打开状态。

在某些情况下，发出 Jupyter notebook 命令后，Linux 默认浏览器可能不会自动打开。如果是这种情况：

1.  启动一个新的浏览器实例。
2.  notebook 应该会启动一个浏览器会话。如果它没有启动浏览器，请在 Linux 终端窗口中查找以下消息：

请参见图 1-26，在 Linux 上启动 Jupyter notebook。当你首次连接以使用令牌登录时，请将此 URL 复制/粘贴到你的浏览器中：`http://localhost:8888/?token=<token string>`，并将该 URL 复制到浏览器地址窗口中。

![../images/440803_1_En_1_Chapter/440803_1_En_1_Fig26_HTML.jpg](img/440803_1_En_1_Fig26_HTML.jpg)

图 1-26 在 Linux 上启动 Jupyter Notebook

## 总结

在本章中，我们演示了如何在 Windows 和 Linux 上安装和配置 Python 环境。我们还介绍了执行简单 Python 脚本所需的基本格式和语法规则。并且我们介绍了执行 Python 脚本的不同方法，包括使用 Jupyter notebook。有了一个可用的 Python 环境，我们就可以开始探索 Python 作为一种语言来增强 SAS 的数据探索和分析能力。

脚注 1   2   3   4   5   6   7   8   9
