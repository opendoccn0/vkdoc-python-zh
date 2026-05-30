# 8. 存储和操作文件

micro:bit 提供了一个持久性文件系统，允许你在闪存中存储文件。为文件系统保留的存储空间大小约为 30KB。然而，micro:bit 提供了一个平面文件系统，因此你不能在目录中存储文件以创建层次结构。存储的文件将保持完整，直到你删除它们或重新闪存设备。

在本章中，你将学习如何在 micro:bit 内部存储中存储文件，并使用一些 OS 函数来操作它们。然后你将了解 MicroFS 工具，它可以用来在 micro:bit 上操作文件以及在 micro:bit 和计算机之间传输文件。

## 创建文件

使用 micro:bit，你可以创建任何扩展名的文件。`open()` 函数允许你使用 `w` 参数创建一个给定名称的文件用于写入。如果文件已存在，此函数还将覆盖文件的内容。`write()` 函数可以用来将一行文本写入文件。

使用 Mu 编辑器将列表 8-1 中的示例代码闪存到你的 micro:bit。闪存完成后，点击文件按钮。Mu 编辑器将在“你的 micro:bit 上的文件”列表视图中显示你的 micro:bit 存储中的所有文件（见图 8-1）。你可以看到，名为 `foo.txt` 的文件已创建在你的 micro:bit 上，并包含给定内容，即一行文本。

![images/A454859_1_En_8_Fig1_HTML.jpg](img/A454859_1_En_8_Fig1_HTML.jpg)

图 8-1 文件窗口

```python
with open('foo.txt', 'w') as myFile:
    myFile.write("This is the first line")
```

列表 8-1 创建文件

## 读取文件

你也可以使用 `open()` 函数读取文件。你必须提供带有扩展名的文件名和可选的 `r` 参数来以文本模式打开文件进行读取。

你可以像这里所示一样读取 `foo.txt` 文件的内容。

1.  再次点击文件按钮以关闭文件窗口。
2.  点击 Repl 按钮以启动一个新的 REPL 会话（一个交互式外壳）。
3.  使用 Repl 窗口运行列表 8-2 中的代码。按 Enter 键后跟每一行。注意：不要将列表 8-2 中的代码闪存到 micro:bit。将新代码闪存到 micro:bit 将破坏 micro:bit 内部存储中所有存储的文件。

    ```python
    with open('foo.txt') as myFile:
        print(myFile.read())
    ```

    列表 8-2 读取文件

4.  当你按 Enter 键后跟最后一行时，你将得到文件的内容作为输出（见图 8-2）。

    ![images/A454859_1_En_8_Fig2_HTML.jpg](img/A454859_1_En_8_Fig2_HTML.jpg)

    图 8-2 读取文件内容

## 在文件中写入多行

当你创建或覆盖文件时，你可以在文件中写入多行。`write()` 函数可以根据你的代码中的每一行文本调用任意次数。列表 8-3 展示了使用 `write()` 函数为每一行文本的示例代码。然而，请记住，在开始新行之前，在每一行的末尾添加一个新行字符 `\n`。

使用 Mu 编辑器将示例代码闪存到 micro:bit。这将创建一个名为 `foo.txt` 的文件，位于 micro:bit 内部存储中，并包含给定内容。

```python
with open('foo.txt', 'w') as myFile:
    myFile.write("This is the first line\n")
    myFile.write("This is the second line")
```

列表 8-3 创建包含多行文本的文件

你也可以像这里所示一样使用单个 `write()` 函数写入两行文本。

```python
myFile.write("This is the first line\nThis is the second line")
```

闪存代码后，你可以使用 `read()` 命令读取 `foo.txt` 文件的内容。通过点击 Repl 按钮并进入 Repl 窗口中的代码来启动一个新的 REPL 会话，如图 8-3 所示。执行完整代码后，你将在 REPL 窗口中得到文件的内容作为输出。

![images/A454859_1_En_8_Fig3_HTML.jpg](img/A454859_1_En_8_Fig3_HTML.jpg)

图 8-3 读取文件内容

## 向文件追加文本

micro:bit 不提供在创建文件后向文件追加文本的函数。然而，有一种方法可以使用一种巧妙的方法向现有文件追加文本。`append` 操作的实现解释如下。

1.  读取现有文件的内容并将其存储在一个变量中。
2.  将新文本添加到存储的内容中。
3.  再次使用相同的名称创建文件（这将覆盖现有文件）并同时在文件中写入存储的内容。

假设你创建了一个名为 `foo.txt` 的文件，其中包含一行文本。现在你将向文件添加另一行文本。图 8-4 展示了如何使用 REPL 会话来完成此操作（不要将其闪存到 micro:bit！）。它还显示了在追加第二行文本后 `foo.txt` 文件的内容。

![images/A454859_1_En_8_Fig4_HTML.jpg](img/A454859_1_En_8_Fig4_HTML.jpg)

图 8-4 向文件追加文本

## 使用.py 扩展名创建文件

如果一个文件以 `.py` 扩展名结尾，它可以被导入到你的代码中。例如，一个名为 `hello.py` 的文件可以这样导入：

```python
import hello
```

这将输出 Python 文件中用 `print` 函数编写的任何语句。

使用 Mu 编辑器创建如列表 8-4 所示的 `foo.py` 文件，并将其烧录到 micro:bit 上。

```python
with open('foo.py', 'w') as myFile:
    myFile.write("i=10\n")
    myFile.write("print('-------------')\n")
    myFile.write("print(i)\n")
    myFile.write("print('-------------')")
```

列表 8-4 创建 `foo.py` 文件

烧录文件后，启动一个新的 REPL 会话，并输入以下语句：

```python
import foo
```

当你按下 Enter 键并输入此语句后，你将得到图 8-5 所示的输出。这表明当你运行 `import` 命令后跟文件名时，文件将被执行（而不是文件内容），结果将打印到控制台。

![images/A454859_1_En_8_Fig5_HTML.jpg](img/A454859_1_En_8_Fig5_HTML.jpg)

图 8-5 `foo.py` 文件在 REPL 会话中的输出

然而，你可以使用 `read()` 函数打印此文件的内容。图 8-6 显示了使用 `read()` 函数获取 `foo.py` 文件内容的完整 REPL 会话。

![images/A454859_1_En_8_Fig6_HTML.jpg](img/A454859_1_En_8_Fig6_HTML.jpg)

图 8-6 使用 `read()` 函数获取 `foo.py` 文件的内容

## 创建自己的库

你现在可以将任何有效的 Python 文件导入到你的代码中。包含函数或函数集的 Python 文件被称为库。在本节中，你将了解如何使用外部 Python 文件中的函数。首先创建一个名为 `greeting.py` 的 Python 文件，并包含一个简单的函数。列表 8-5 显示了创建名为 `greeting.py` 的 Python 库的 MicroPython 代码，其中包含一个名为 `showGreeting()` 的简单函数。

```python
with open('greeting.py', 'w') as myFile:
    myFile.write("def showGreeting():\n")
    myFile.write("  print('Hello Friend!')")
```

列表 8-5 创建 Python 库

你可以使用 Mu 中的 REPL 会话使用此 Python 库，如图 8-7 所示。首先，你必须使用以下命令将存储在内部存储中的 Python 文件导入：

```python
import greeting
```

然后你可以按如下方式调用函数：

![images/A454859_1_En_8_Fig7_HTML.jpg](img/A454859_1_En_8_Fig7_HTML.jpg)

图 8-7 使用 Python 库

```python
greeting.showGreeting()
```

## 文件操作

micro:bit 允许你操作存储在内部存储中的文件。`os` 库提供了一些有用的函数来处理 micro:bit 文件系统。

在处理文件操作中的示例之前，首先使用列表 8-6 中所示的代码在 microbit 内部存储中创建一些文件。

```
with open('foo.txt', 'w') as foo:
    foo.write("foo")
with open('bar.txt', 'w') as bar:
    bar.write("bar")
with open('baz.py', 'w') as baz:
    baz.write("a=5")
with open('qux.py', 'w') as qux:
    qux.write("b=7")
```

**Listing 8-6**
在 micro:bit 存储中创建四个文件

### 列出文件

你可以使用`listdir()`函数列出存储在 micro:bit 中的所有文件。首先，打开一个 REPL 会话并运行以下语句。

```python
import os
os.listdir()
```

`listdir()`函数将返回存储在 micro:bit 存储中的文件列表。图 8-8 显示了包含输出的完整 REPL 会话。

![images/A454859_1_En_8_Fig8_HTML.jpg](img/A454859_1_En_8_Fig8_HTML.jpg)

图 8-8
列出 micro:bit 存储中的文件

### 删除文件

你可以使用`remove()`函数删除文件。现在，你将删除存储在 micro:bit 存储中的`foo.txt`文件。

使用相同的 REPL 会话，运行以下语句：

```python
os.remove('foo.txt')
```

在运行`remove()`函数删除文件后，再次运行`listdir()`函数以验证文件已被删除。图 8-9 显示了包含输出的 REPL 会话。

![images/A454859_1_En_8_Fig9_HTML.jpg](img/A454859_1_En_8_Fig9_HTML.jpg)

图 8-9
删除文件的 REPL 会话

### 获取文件大小

`size()`函数可以用来获取存储在 micro:bit 存储中的文件大小。它以字节为单位返回给定文件的大小。让我们通过在相同的 REPL 会话中运行以下语句来获取名为`bar.txt`的文件的大小。

```python
print(os.size('bar.txt'))
```

`size()`函数返回`bar.txt`文件的大小，为三个字节。

图 8-10 显示了包含输出的 REPL 会话。

![images/A454859_1_En_8_Fig10_HTML.jpg](img/A454859_1_En_8_Fig10_HTML.jpg)

图 8-10
获取文件大小

## 使用 MicroFS 进行文件传输

MicroFS 是一个简单的命令行工具，可以用来与 MicroPython 在 micro:bit 上提供的有限文件系统进行交互。

### 安装 MicroFS

你可以在运行 Windows、Linux 或 Mac 操作系统的计算机上安装 MicroFS。本节中的详细信息可以直接应用于在所有这三个操作系统上安装 MicroFS。

在安装 MicroFS 之前，确定你的计算机上是否已安装 Python 和`pip`作为先决条件。如果你没有 Python 和`pip`，请使用以下来源在计算机上安装它们：

*   Python: [`www.python.org/downloads/`](https://www.python.org/downloads/)
*   pip: [`pip.pypa.io//en/latest/installing/`](https://pip.pypa.io//en/latest/installing/)

从现在起，Windows 命令提示符用于演示 MicroFS 的安装和使用。

设置好一切后，只需从 Windows 命令提示符运行以下命令（见图 8-11）：

```
$ pip install microfs
```

这将花费几分钟在 Windows 计算机上安装 MicroFS。

![images/A454859_1_En_8_Fig11_HTML.jpg](img/A454859_1_En_8_Fig11_HTML.jpg)

图 8-11
安装 MicroFS

### 升级 MicroFS

安装 MicroFS 后，你可以使用以下命令升级它（见图 8-12）：

```
pip install –no-cache –upgrade microfs
```

![images/A454859_1_En_8_Fig12_HTML.jpg](img/A454859_1_En_8_Fig12_HTML.jpg)

图 8-12
升级 MicroFS

现在你已准备好使用 MicroFS 实用程序访问你的 micro:bit。你应该以`ufs`开始每个命令：

```
$ufs [command]
```

#### 列出 micro:bit 上的文件

`ls`命令可以列出 micro:bit 存储中的所有文件：

```
$ufs ls
```

假设你在 micro:bit 存储中创建了三个文件（见图 8-13）。如果你想使用本节中的命令，首先在你的 micro:bit 上创建名为`bar.txt`、`baz.py`和`qux.py`的三个文件。

![images/A454859_1_En_8_Fig13_HTML.jpg](img/A454859_1_En_8_Fig13_HTML.jpg)

图 8-13
在 micro:bit 上创建的三个文件

图 8-14 显示了如何从命令提示符运行`ls`命令。运行`ls`命令后，你应该得到三个文件名称作为结果。

![images/A454859_1_En_8_Fig14_HTML.jpg](img/A454859_1_En_8_Fig14_HTML.jpg)

图 8-14
列出 micro:bit 上的所有文件

#### 从 micro:bit 复制文件

可以使用 `get` 命令将任何文件从 micro:bit 转移到您的计算机：

```
$ufs get bar.txt
```

运行 `get` 命令后，目标文件将保存在您的计算机的本地驱动器上。（您可以通过遵循命令提示符的当前目录在计算机的硬盘上找到复制的文件。）

图 8-15 展示了如何在命令提示符中运行 `get` 命令。运行命令后，可以从命令提示符中运行 `dir` 命令以验证文件是否已复制到计算机。

![images/A454859_1_En_8_Fig15_HTML.jpg](img/A454859_1_En_8_Fig15_HTML.jpg)

图 8-15
从 micro:bit 复制文件并验证

#### 将文件复制到 micro:bit

您可以使用 `put` 命令将任何文件从您的计算机复制到 micro:bit：

```
$ ufs put path/to/file.txt
```

例如，如果您想将计算机上的名为 `led.py` 的文件复制到 micro:bit，请运行以下命令。此示例假设文件当前位于 `D:/microbit/files/` 目录中。

```
$ufs put d:/microbit/files/led.py
```

图 8-16 展示了如何在命令提示符中运行 `put` 命令。运行 `put` 命令后，您可以使用 `ls` 命令进行验证。

![images/A454859_1_En_8_Fig16_HTML.jpg](img/A454859_1_En_8_Fig16_HTML.jpg)

图 8-16
将文件复制到 micro:bit 并验证

#### 删除 micro:bit 上的文件

可以使用 `rm` 命令删除 micro:bit 上的文件。例如，如果您想删除 micro:bit 上的 `qux.py` 文件，请发出此命令。

```
$ ufs rm qux.py
```

图 8-17 展示了如何在命令提示符中运行 `rm` 命令。运行 `rm` 命令后，您可以使用 `ls` 命令进行验证。

![images/A454859_1_En_8_Fig17_HTML.jpg](img/A454859_1_En_8_Fig17_HTML.jpg)

图 8-17
在 micro:bit 上删除文件并验证

## 摘要

在本章中，您学习了如何使用 micro:bit 的文件系统通过 `os` 模块存储和操作文件。您还学习了如何使用 MicroFS 工具操作 micro:bit 上的文件以及如何在 micro:bit 和您的计算机之间传输文件。

在下一章中，您将学习如何基于 micro:bit 的有线和无线（无线电）网络构建应用程序。
```