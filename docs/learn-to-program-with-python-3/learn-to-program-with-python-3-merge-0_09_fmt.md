# 9. 文件输入/输出

到目前为止，我们讨论的每个程序，当程序结束时，计算机会忘记程序中发生的一切。你创建的每个变量、使用的每个字符串、每个布尔值、每个列表——全部消失。但是，如果你想保留程序中生成的一些数据，并保存起来以便以后再次运行程序时使用呢？或者，你可能想保存一些数据，以便另一个程序可以使用你生成的数据。

如果你想在程序运行之间保留一些信息，你需要一种称为`持久化`数据的方法——你希望数据在计算机上保持可用。要做到这一点，你需要能够在计算机上读写文件。

本章讨论文件输入/输出，通常简称为`文件 I/O`，并涵盖以下主题：

*   在计算机上保存文件
*   定义文件的路径
*   从文件读取和写入文件
*   文件句柄
*   Python 的 `os` 包
*   构建可重用的文件 I/O 函数
*   使用我们的文件 I/O 函数的示例
*   导入我们自己的模块
*   将数据保存到文件并读回
*   构建一个加法游戏
*   编程挑战 1
*   编程挑战 2
*   向文件写入/从文件读取单条数据
*   向文件写入/从文件读取多条数据
*   `join` 函数
*   `split` 函数
*   加法游戏的最终版本
*   逐行写入和读取文件
*   示例：多项选择测试
*   模块的编译版本

## 在计算机上保存文件

你已经熟悉许多将数据存储在文件中的例子。想想文字处理器或电子表格程序。你在文字处理器或电子表格应用程序中创建一个文档，将其作为文件保存在计算机上，然后退出程序。稍后，你重新打开文字处理器或电子表格程序，重新打开保存的文件，你输入的所有信息都会恢复。

实际上，你编写的 Python 源文件也是以同样的方式工作的。你打开 Python IDLE 编辑器并创建一个 Python 源文件（一个文档）。当你在 IDLE 中编辑源代码时，内容保存在计算机的内存中。当你保存时，内容（实际上只是一个文本字符串）会被写入计算机上的一个文件。然后你可以退出 IDLE。稍后，当你回到 IDLE 并打开该文件时，程序的文本会被读取并显示出来。IDLE 逐行、逐字符地显示文本。每当它遇到一个行尾字符时，就会移动到下一行的第一个字符。内容会显示给你，你可以再次编辑。每当你保存时，程序的当前版本就会被写入文件——同样，作为一个长文本字符串。

但正如我在本章开头所说，当我们运行一个 Python 程序然后停止它或退出 IDLE 时，我们在程序中操作过的任何数据都会消失。为了保存数据，我们需要一种方法将数据从正在运行的程序写入文本文件，并且当我们再次运行程序时，能够将这些数据读回到我们的程序中。Python 允许程序员轻松地读写文本文件。当处理仅包含文本的文件时，惯例是将此类文件命名为带有 `.txt` 扩展名的文件。

## 定义文件的路径

当你想读取或写入一个文本文件时，你必须首先确定你要写入或读取的是哪个文件。

### 定义

`路径`（`path`）是一个字符串，用于在计算机上唯一标识一个文件。（有时也被称为`文件规格`（`filespec`），是`文件规范`（`file specification`）的简称。）

路径是一个字符串。指定路径有两种不同方式：绝对路径和相对路径。`绝对`路径是指从计算机文件系统的顶层开始，以文件名结尾的路径。例如，在 Windows 系统中，绝对路径可能如下所示：

```
C:\MyFolder\MySubFolder\MySubSubFolder\MyFile.txt
```

在 Mac 系统中，它可能如下所示：

```
Macintosh HD/MyFolder/MySubFolder/MySubSubFolderMyFile/MyFile.txt
```

然而，Python 的一大优点在于它被设计为允许程序员编写可移植代码，这些代码可以在不同的计算机和不同的操作系统上使用。由于一台计算机上的路径可能与另一台计算机上的路径不匹配（因为驱动器号或驱动器名称不同，或者位于不同计算机的不同文件夹中），因此大多数使用绝对路径的代码都是不可移植的。

因此，在本次讨论中，我们将使用相对路径。`相对`路径并非从计算机文件系统的顶层开始，而是从包含你的 Python 源文件的文件夹开始。我们说该路径是`相对于源文件位置的`。这意味着我们想要使用或创建的任何文件要么与你的 Python 源文件位于同一文件夹中，要么位于该文件夹下方的某个子文件夹中。

为了理解其工作原理，我们假设一个如图 9-1 所示的文件夹结构。

![images/371269_2_En_9_Fig1_HTML.jpg](img/371269_2_En_9_Fig1_HTML.jpg)

图 9-1 文件夹的示例内容

在此示例中，我们有一个位于计算机上任意位置的父文件夹。在该文件夹中，有一个名为 `PythonSource.py` 的 Python 源文件和一个名为 `MyDataFile.txt` 的文本文件。除了这两个文件外，还有一个名为 `MyFolder` 的文件夹。在 `MyFolder` 内部，有另一个名为 `SomeDataFile.txt` 的数据文件和一个名为 `MySubFolder` 的文件夹。在 `MySubFolder` 内部，有一个名为 `OtherDataFile.txt` 的数据文件和一个子文件夹。从 `PythonSource.py` 文件的角度来看，图 9-2 显示了指向这三个不同数据文件的相对路径。

![images/371269_2_En_9_Fig2_HTML.jpg](img/371269_2_En_9_Fig2_HTML.jpg)

图 9-2 包含指向文本文件的相对路径的文件夹示例内容

在最简单的情况下，如果你正在运行一个 Python 程序，并且想要使用同一文件夹中的文件，那么数据文件的路径就是该文件的名称（作为字符串）。在我们的示例中，如果我们正在运行 `PythonSource.py` 并且想要使用文件 `MyDataFile.txt`，我们会将路径指定为以下字符串：

```
'MyDataFile.txt'
```

但是，如果你想要使用位于 Python 程序所在文件夹内的文件，那么你需要指定文件夹名称、一个`正斜杠`（`/`）——通常简称为`斜杠`——然后是文件名，全部作为一个字符串。从 `PythonSource.py` 出发，我们通过以下路径访问 `SomeDataFile.txt`：

```
'MyFolder/SomeDataFile.txt'
```

要向下进入两级文件夹然后找到文件，请指定第一个文件夹的名称，后跟一个斜杠，然后是下一个子文件夹，后跟一个斜杠，最后是文件名。以下是从 `PythonSource.py` 访问 `OtherDataFile.txt` 文件的路径：

```
'MyFolder/MySubFolder/OtherDataFile.txt'
```

这个过程可以持续任意层级的子文件夹。只需在每个文件夹名称后添加一个斜杠，最后将文件名放在末尾。通过测试，我们发现，尽管 Windows 使用反斜杠（\）作为文件夹分隔符，但在 Python 路径中使用斜杠（/）作为文件夹分隔符可以在不同操作系统上正确工作。这意味着在路径中使用斜杠字符可以让你构建平台无关的相对路径。也就是说，这种方法允许你在 Mac 上构建使用相对路径的程序，并且该程序能够在 Windows 上访问相同相对文件夹中的文件（反之亦然），而无需更改代码。

## 文件的读取与写入

当你想要写入或读取文件时，首先需要告诉操作系统你想要`打开`文件进行读取或写入。对于读取，你将文件内容读入一个字符串变量。对于写入，你获取一个字符串变量的内容并将其写出到文件。完成读取或写入后，你需要关闭文件。

从文件中读取文本需要三个步骤：

1.  打开文件进行读取
2.  从文件中读取（通常读入一个字符串变量）
3.  关闭文件

向文件写入文本需要三个类似的步骤：

1.  打开文件进行写入
2.  将一个字符串（通常来自一个字符串变量）写入文件
3.  关闭文件

## 文件句柄

请注意，每当你处理文件时，首先需要打开文件。在所有操作系统中，当程序打开一个文件时，操作系统会返回一个`文件句柄`。与其给你一个关于文件句柄的正式定义，不如将其想象成图 9-3 所示的示意图。

![images/371269_2_En_9_Fig3_HTML.jpg](img/371269_2_En_9_Fig3_HTML.jpg)

图 9-3 将计算机上的文件想象成一个带手柄的袋子

图 9-3 中的袋子代表一个文件。任何时候你想往袋子里放东西或从袋子里取东西，你都必须抓住手柄。类似地，任何时候你想读取或写入计算机上的文件，你都必须使用操作系统在你打开文件时给你的文件句柄。当你使用完文件后，你必须使用文件句柄关闭文件；这就像松开袋子的手柄。

以下是读取和写入文件所需的核心代码。我们最终会将这段代码`封装`成函数供你使用。现在，只需关注所涉及的基本步骤。

以下是读取文件的代码：

```
fileHandle = open(filePath, 'r')  # r 表示读取
data = fileHandle.read()  # 读入一个变量
fileHandle.close()

# 读取的文本现在存储在名为 data 的变量中
```

以下是向文件写入文本的代码：

```
# 要写入的文本包含在变量 textToWrite 中
fileHandle = open(filePath, 'w')  # w 表示写入
fileHandle.write(textToWrite)  # 从变量写出文本
fileHandle.close()
```

注意 `filePath`（它是一个字符串）和 `fileHandle`（由对 `open` 的调用返回）。我们在调用 `read`、`write` 和 `close` 时使用该文件句柄。

在尝试读取文件之前，还有一件事需要做。显然，你无法读取一个不存在的文件。因此，在尝试读取文件之前，你需要检查你想要读取的文件是否确实存在。

## Python os 包

就像 `random` 模块提供了大量用于处理随机数的代码一样，也有一个模块提供有关操作系统的信息。它被称为 `os` 模块。要使用它，首先需要导入它：

```
import os
```

目前，我们只对一种操作感兴趣，它可以告诉我们文件是否存在。使用方法如下：

```
exists = os.path.exists(filePath)  # 返回一个布尔值
```

调用 `os.path.exists` 如果文件存在则返回 `True`，如果文件不存在则返回 `False`。

### OS 模块

对于任何熟悉 UNIX 或希望编写等效于 shell 脚本（用于自动化）的人来说，`os` 模块都极其重要。`os` 模块允许你将许多 UNIX 命令作为 Python 语句来执行。以下是 `os` 模块允许你执行的部分操作：

*   `os.listdir`：生成包含目录（文件夹）中条目名称的列表
*   `os.mkdir`：创建一个目录（文件夹）
*   `os.rename`：重命名一个文件
*   `os.walk`：生成目录（文件夹）中的文件名
*   `os.getcwd`：获取当前工作目录（文件夹）
*   `os.chmod`：更改路径的模式

如需完整列表和详细信息，请查阅官方 Python 文档：[`https://docs.python.org/2/library/os.html`](https://docs.python.org/2/library/os.html)。

## 构建可复用的文件 I/O 函数

现在，我们已有足够的信息来构建三个非常有用且高度可复用的函数。我们将构建以下函数：

*   `fileExists`：返回一个布尔值，指示给定路径的文件是否存在
*   `writeFile`：接收一个字符串数据，并将其写入到给定路径的文件中
*   `readFile`：读取文件内容并将内容返回给调用者

让我们先创建一个名为 `FileReadWrite.py` 的新 Python 源文件。我们将把以下代码放入其中：

```
# FileReadWrite.py

# 用于检查文件是否存在、从文件读取、向文件写入的函数
import os

def fileExists(filePath):
    exists = os.path.exists(filePath)
    return exists

def writeFile(filePath, textToWrite):
    fileHandle = open(filePath, 'w')
    fileHandle.write(textToWrite)
    fileHandle.close()

def readFile(filePath):
    if not fileExists(filePath):
        print('文件 ' + filePath + ' 不存在 - 无法读取。')
        return ""
    fileHandle = open(filePath, 'r')
    data = fileHandle.read()
    fileHandle.close()
    return data
```

这些函数为相关功能提供了非常便捷的封装。例如，既然我们已经编写了 `fileExists`，就不需要再记住 `os` 模块的细节（即需要使用 `os.path.exists`）。相反，我们构建了一个名称简洁明了的简单函数 `fileExists`。我们可以在任何项目中复用这个函数。

`writeFile` 使用起来非常简单。你向它传递一个要写入的文件路径和一个字符串，它就会将该字符串写入文件。如果文件已存在，旧版本的文件将被新文本完全覆盖。

`readFile` 函数也非常直接。你传入一个文件路径，它会检查确保文件存在，如果存在，则完成所有工作，从文件中读取所有文本，然后将该文本返回给调用者。如果文件不存在，它会打印一条适当的错误消息，并返回空字符串，表示没有文本可读。

## 使用我们的文件 I/O 函数的示例

让我们通过一个示例来演示如何写入和读取文件。首先，使用 Command+A（Mac）或 Control+A（Windows）选中我们在 `FileReadWrite.py` 中刚刚构建的所有代码。选中所有代码后，复制代码。然后打开一个新的 Python 文件。将代码粘贴到这个新窗口中。用你想要的任何名称保存它（确保名称以 `.py` 结尾）。我们把这个文件命名为 `TestFileIO.py`。

现在，我们将编写一些代码来使用这些函数。我们要编写的程序将获取一个示例字符串，将其写入文件，然后再读回来。在你粘贴到该文件中的三个函数之后，添加以下内容：

```
# 之前从 FileReadWrite 粘贴的代码在此处
DATA_FILE_PATH = 'TestData.txt'  # 文件路径作为常量
stringToWriteOutToFile = 'abcdefghijkl'   # 内容可以是任何内容，这只是一个测试
writeFile(DATA_FILE_PATH, stringToWriteOutToFile)
stringReadInFromFile = readFile(DATA_FILE_PATH)
print('读取的内容：', stringReadInFromFile)
```

当我们保存并运行这个程序时，会在 Shell 中看到以下输出：

```
>>>
读取的内容： abcdefghijkl
>>>
```

这里发生的事情是，这段代码调用了我们的 `writeFile` 函数，将一些文本写入文件。然后我们使用 `readFile` 函数从同一个文件中读回文本，并将文本保存在一个不同的变量中。由于我们使用相同的文件路径进行读取和写入，因此我们将文件路径指定为一个常量。

运行程序后，如果我们查看这个 Python 源文件所在的文件夹，会发现现在存在一个名为 `TestData.txt` 的文件。在任何文本编辑器中打开该文本文件，都会看到其内容正是我们写入的字符串。

## 导入我们自己的模块

我们当然可以使用这种复制粘贴的方法，将这三个函数放入任何需要执行文件 I/O 的程序中。但请考虑一下，如果我们在 `FileReadWrite.py` 文件中发现了一个 bug，或者我们想添加更多函数来以不同方式读取文件，会发生什么。无论哪种情况，我们都必须回到每个包含了这三个函数的 Python 源文件中，修改那里的代码来修复 bug 和/或添加功能。有一种更好的方法。

你已经见过如何使用 `import` 语句使内置的 Python 包对我们的程序可用。例如，你可以使用以下语句导入 `random` 包：

```
import random
```

当我们以这种方式导入一个包时，在调用该包中的函数时必须显式指定包的名称。例如，当我们想要获取一个随机数时，我们会这样写：

```
value = random.randrange(0, 10)
```

这非常清晰。它表明在 `random` 包内部，我们想要调用 `randrange` 函数。

除了能够导入像 `random` 和 `os` 这样的内置模块之外，我们还可以使用 `import` 语句导入我们自己的 Python 文件。如果我们在构建一个需要从文件读取或写入文件的程序，我们可以导入我们自己的 `FileReadWrite.py` 文件。我们可以使用相同的 `import` 语句，如下所示：

```
import FileReadWrite
```

### 注意

需要特别留意的是，当指定要导入的 `<moduleName>` 时，你*不要*添加 `.py` 扩展名。我将在本章末尾解释为何如此设计。目前，请记住在指定要导入的文件时去掉 `.py` 扩展名。

按此方式导入后，你可以构造如下代码行来写入文件：

```
FileReadWrite.writeFile('SomeFilePathToWriteTo', 'some test string')
```

不过，`import` 语句还有另一种语法。这种替代语法允许你明确指定要导入哪些函数和/或变量。其形式如下：

```
from <moduleName> import <funcName1>, <funcName2>, ...
```

如果使用 `from` 语法，那么在调用函数时，你*不需要*指定包名，只需使用函数名即可。其优势在于简洁。例如，如果你想调用 `readFile`，可以这样写：

```
from FileReadWrite import readFile
data = readFile('SomePathToAFileToRead')
```

缺点有两方面。首先，如果以这种方式导入多个源文件，可能会发生名称冲突。也就是说，你的主程序文件与一个或多个导入的模块可能包含同名的函数或变量。（在这种情况下，最后使用的那个会覆盖之前的）。其次，如果导入多个模块，可能会混淆函数名或变量名的来源，因为它可能来自多个不同的文件。

对于本书中使用的程序规模，这些都不应被视为严重缺陷。大多数 Python 程序员在导入自己的模块时都会使用 `from` 语法。

作为一种更简单的方法，你可以通过如下代码行告诉 Python 导入整个代码文件：

```
from <moduleName> import *
```

星号（`*`）表示导入该文件的全部内容。例如，要导入 `FileReadWrite` 模块并读取文件，我们可以这样写：

```
from FileReadWrite import *
data = readFile('SomePathToAFileToRead')
```

使用这种语法本质上是在告诉 Python：“将 `FileReadWrite` 文件的完整代码引入，就像我在这里编写了这些代码一样。” 参见图 9-4。

![images/371269_2_En_9_Fig4_HTML.jpg](img/371269_2_En_9_Fig4_HTML.jpg)

图 9-4 使用 `from` 语句导入另一个文件的内容

如果你计划使用外部 Python 文件的大部分或全部代码，请使用星号导入整个文件。当你导入的 Python 文件非常大，且只使用少量函数时，才应单独指定函数名称。

就我们的目的而言，使用星号语法是可行的，并且能确保外部 Python 文件中的所有函数都可供我们的代码使用。

通过这种方式构建和使用外部 Python 文件，程序员可以将大型程序拆分为多个文件。能够导入这类 Python 源文件，让你可以构建可重用代码的文件，并将这些代码整合到多个程序中。此外，在此类文件中查找并修复一个错误，也会修复所有导入该文件的程序中的错误。

## 将数据保存到文件并读回

现在，我们已经在外部文件中构建了三个可重用函数，接下来可以构建一个示例主程序了。我们的目标是编写一个程序，统计它自身运行的次数。为实现这一点，程序会读取一个包含运行次数的数据文件。每次程序运行时，它都应读取文件，将数字加 1，然后重新写入文件。

我们立即遇到了一个问题：第一次运行程序时，文件并不存在。因此，我们需要从一开始就检查文件是否存在。让我们先用伪代码编写方法：

```
如果文件不存在
    写入一个包含数字 1 的文件
否则
    将文件内容读入变量
    变量加 1
    将变量的值写入文件
```

当我们认为方法能解决问题时，就将伪代码转换为真正的 Python 程序。我们将利用已构建的三个可重用函数：`fileExists`、`readFile` 和 `writeFile`。为清晰起见，我们使用一个常量来表示文件路径：

```
# 递增测试
from FileReadWrite import *

# 这是一个常量——我们将全程使用的数据文件名
DATA_FILE_PATH = 'CountData.txt'

# 主程序——从文件读取，递增计数器，写入文件
if not fileExists(DATA_FILE_PATH):
    # 未找到文件，这是第一次运行程序
    print('首次运行——正在创建数据文件。')  # 用于测试
    writeFile(DATA_FILE_PATH, '1')
else:
    # 找到文件，说明之前运行过此程序
    count = readFile(DATA_FILE_PATH)
    print('找到文件，读取的数据为：', count)  # 用于测试
    count = int(count)
    count = count + 1
    textToWrite = str(count)
    writeFile(DATA_FILE_PATH, textToWrite)
    print('这是第', count, '次运行')
```

由于我们已经在 `FileReadWrite.py` 中有了可重用函数，因此首先使用 `import` 语句引入该文件中三个函数的代码。

现在让我们梳理一下程序的逻辑。第一次运行程序时，数据文件不存在。因此，我们显式地将字符串 `'1'` 写入外部数据文件。

此后每次运行程序时，文件都存在，`else` 子句将执行。在 `else` 块的代码中，我们读取文件内容（只是一个数字，以文本形式存在），将读取的内容转换为整数，然后递增它，即加上程序已运行的次数。最后，将数字转换回字符串，并将新值写入文件。

以下是程序多次运行的输出：

```
>>>
首次运行——正在创建数据文件。
这是第 1 次运行
>>> ================================ 重启 ==============================
>>>
找到文件，读取的数据为： 1
这是第 2 次运行
>>> ================================ 重启 ==============================
>>>
找到文件，读取的数据为： 2
这是第 3 次运行
>>> ================================ 重启 ==============================
>>>
找到文件，读取的数据为： 3
这是第 4 次运行
>>> ================================ 重启 ==============================
>>>
找到文件，读取的数据为： 4
这是第 5 次运行
```

从输出可以看出，`if` 后的代码在程序首次运行时执行。在随后的每次运行中，由于程序找到了数据文件，`else` 后的代码都会执行。

## 构建一个加法游戏

让我们将这些概念应用到实际程序中——一个面向儿童的简单加法游戏。我们不会一次性构建一个大型游戏，而是将其拆分为四个版本，逐步增加复杂度。

首先，构建游戏的核心部分：要求用户将两个整数相加，然后判断用户回答是否正确。接着，我们将程序扩展为允许任意数量的问题并记录分数。然后，进一步扩展，在退出程序时将分数写入文件，并在再次启动程序时读回分数。最后，再次修改程序，以写入和读回关于游戏的多个信息片段。

你将作为编程挑战来编写游戏的第一个版本。

### 编程挑战 1

构建一个简单的加法游戏。具体要求如下：

1.  让程序选择两个随机整数，每个整数介于 0 到 10 之间。

2.  使用以下格式为用户构建并呈现一个加法问题：

    ```
    What is <num1> + <num2>?
    ```

3.  将用户的答案与正确答案进行比较。

4.  给出反馈：正确或错误（如果错误，则显示正确答案）。

以下是程序两次运行示例的输出：

```
>>>
What is:  10 + 3?  13
Yes, you got it!
>>>
>>>
What is:  10 + 5?  14
No, sorry, the correct answer was:   15
>>>
```

你的代码应如下所示：

```
# Adding game version 1
import random
firstNumber = random.randrange(0, 11)
secondNumber = random.randrange(0, 11)
correctAnswer = firstNumber + secondNumber
question = 'What is:  ' + str(firstNumber) + ' + ' + str(secondNumber) + '?  '
userAnswer = input(question)
userAnswer = int(userAnswer)
if userAnswer == correctAnswer:
    print('Yes, you got it!')
else:
    print('No, sorry, the correct answer was:  ', correctAnswer)
```

这个程序的关键在于生成两个在适当范围内的随机数，并将它们相加，以便你知道正确答案。然后，你询问用户的答案。最后，你将正确答案与用户的答案进行比较，并给出相应的反馈。

### 编程挑战 2

一旦你成功运行了第一个挑战的代码，下一步就是修改它，使程序能够循环运行并记录分数。具体要求如下：

1.  添加一个分数计数器（从零开始）。

2.  添加一个循环（用于提出多个问题）。

3.  如果用户按下回车键，则退出循环。

4.  如果用户回答正确，则加 2 分。

5.  否则，如果回答错误，则扣 1 分。

6.  打印当前分数。

7.  当用户选择离开程序时，说再见。

以下是该版本程序一次运行示例的输出：

```
What is:  7 + 6?  13
Yes, you got it!
Your current score is:  2
What is:  1 + 4?  5
Yes, you got it!
Your current score is:  4
What is:  4 + 1?  5
Yes, you got it!
Your current score is:  6
What is:  10 + 1?  11
Yes, you got it!
Your current score is:  8
What is:  3 + 8?  9
No, sorry, the correct answer was:   11
Your current score is:  7
What is:  5 + 0?
Thanks for playing
>>>
```

这是该挑战的解决方案：

```
# Adding game version 2
import random
score = 0

# Main loop
while True:
    firstNumber = random.randrange(0, 11)
    secondNumber = random.randrange(0, 11)
    correctAnswer = firstNumber + secondNumber
    question = 'What is:  ' + str(firstNumber) + ' + ' + str(secondNumber) + '?  '
    userAnswer = input(question)
    if userAnswer == "":
        break  # user wants to quit
    userAnswer = int(userAnswer)
    if userAnswer == correctAnswer:
        print('Yes, you got it!')
        score = score + 2
    else:
        print('No, sorry, the correct answer was:  ', correctAnswer)
        score = score - 1
    print('Your current score is: ', score)
    print()
print('Thanks for playing')
```

在这个版本中，改动相对较小。我们通过一个名为 `score` 的变量来记录分数，每答对一题加两分，答错一题扣一分。重要的改动是将代码的主要部分放入一个 `while` 循环中，这样用户就可以想回答多少加法问题就回答多少。我们还检查了无输入（空字符串）的情况，这表示用户想要退出游戏。

## 向文件写入/从文件读取单条数据

在游戏的下一版本中，让我们通过修改程序来增加持久化数据的能力，这样当用户退出程序时，代码会将分数写入一个文件。当用户选择再次启动程序时，从文件中读取分数，程序将使用之前的分数启动。

我将按如下方式展示此版本的代码，然后解释其中的改动：

```python
# Adding game version 3

# Save only the score
import random
from FileReadWrite import *    # means import everything as though it were typed here
DATA_FILE_PATH = 'GameData.txt'

# Start up code
if not fileExists(DATA_FILE_PATH):
    score = 0
    print('Hi, and welcome to the adding game.')
else:
    score = readFile(DATA_FILE_PATH)
    score = int(score)
    print('Welcome back. Your saved score is:', score)

# Main loop
while True:
    firstNumber = random.randrange(0, 11)
    secondNumber = random.randrange(0, 11)
    correctAnswer = firstNumber + secondNumber
    question = 'What is:  ' + str(firstNumber) + ' + ' + str(secondNumber) + '?  '
    userAnswer = input(question)
    if userAnswer == "":
        break
    userAnswer = int(userAnswer)
    if userAnswer == correctAnswer:
        print('Yes, you got it!')
        score = score + 2
    else:
        print('No, sorry, the correct answer was:  ', correctAnswer)
        score = score - 1
    print('Your current score is: ', score)
    print()
    writeFile(DATA_FILE_PATH, str(score))
print('Thanks for playing')
```

在这个版本中，关键的改动在程序的开头和结尾。我们在程序中做的第一件事是引入我们之前开发的代码，这些代码允许我们进行文件 I/O 操作。我们使用以下行导入代码：

```python
from FileReadWrite import *
```

这使我们能够访问之前编写的 `fileExists()`、`readFile()` 和 `writeFile()` 函数。为了使这个 `import` 语句正常工作，我们正在开发的源文件和 `FileReadWrite.py` 文件必须位于同一个文件夹中。

接下来，我们为文件路径定义一个常量。任何文件名都可以，所以我们选择一个非常清晰的名字 `GameData.txt`。由于内容是字符串数据，我们选择使用 `.txt` 扩展名，这意味着它只包含文本。

当程序启动时，类似于我们之前的 `IncrementTest` 程序，我们检查数据文件是否存在（实际上是检查其不存在）。如果数据文件不存在，那么我们知道这是第一次运行程序。在这种情况下，我们欢迎用户进入游戏，并将 `score` 变量设置为 0。如果我们发现文件确实存在，我们将文件内容读取到 `score` 变量中。从文本文件读取的数据以文本形式进入，就像 `input()` 产生文本一样。因此，我们必须将分数转换为整数。然后，我们欢迎用户回到游戏，并告诉他们之前的分数。

代码的核心部分与之前相同。用户想玩多少轮就玩多少轮。当用户准备退出程序时，我们获取当前分数并将其写入数据文件。最后，我们感谢用户的参与。

数据文件创建（或更新）在源文件和 `FileReadWrite.py` 文件所在的同一个文件夹中。你可以轻松地用任何文本编辑器打开并查看其内容。当我们玩完任意轮次后查看文件内容时，我们看到的只是最新分数的文本版本。如果你写入一个已经存在的文件（第一次运行之后的任何一次运行），文件之前的内容将被覆盖。

## 向文件写入/从文件读取多条数据

在游戏的最终版本中，我们将需要跟踪、写入并读回四条信息：

*   用户名
*   分数
*   尝试的问题数量
*   正确回答的问题数量

为了写入和读回多条信息，我们需要两个更多的内置函数：`split()` 和 `join()`。

### join 函数

让我们从 `join()` 函数开始。我们要写入文件的数据必须是一个长文本字符串。如果要写出多条数据，就需要构建一个包含所有数据的字符串。我们将分两步完成：

1.  获取所有要保存的数据（将任何数字转换为字符串版本），然后创建一个包含这些数据的列表。
2.  将列表合并成一个字符串。

`join()` 函数的目的是获取一个（字符串）列表，并将所有元素连接起来，创建一个单一的长字符串。在生成的字符串中，每条原始数据之间都由你选择的字符分隔。逗号是分隔此类数据最常用的字符。`join()` 是一个字符串操作，但它的语法有些奇特。它最常用于赋值语句中，如下所示：

```python
新字符串 = 分隔符.join(列表)
```

`join()` 获取（字符串）列表，并通过连接列表中的所有元素（由给定的分隔符分隔）来创建一个新字符串。以下是一个示例：

```python
>>> myList = ['abc', 'de', '123', 'fghi', '-3.21']
>>> # 使用逗号作为分隔符
>>> myString = ','.join(myList)
>>> print(myString)
abc,de,123,fghi,-3.21
```

在这里你可以看到，`join()` 函数获取了一个字符串数据列表，并创建了一个单一的逗号分隔字符串。

### split 函数

另一个内置函数是 `split()` 函数，它获取一个字符串，并在找到给定分隔符的每个位置将其拆分成列表中的多条数据。`split()` 通常用于赋值语句中，如下所示：

```python
列表 = 字符串.split(分隔符)
```

以下是一个示例：

```python
>>> myString = 'abc,de,123,fghi,-3.21'
>>> myList = myString.split(',')
>>> print(myList)
['abc', 'de', '123', 'fghi', '-3.21']
```

因为 `split()` 是对字符串的操作，我们可以在从文件读取数据后使用它，并分离出写入文件时构成字符串的各个数据片段。

由于语法原因，`split()` 和 `join()` 都被视为字符串操作。`join()` 作用于分隔符，而 `split()` 作用于要被拆分的字符串。但这些操作执行的是互补或相反的动作。可以这样理解：`join()` 接收一个列表并生成一个字符串，而 `split()` 接收一个字符串并生成一个列表。`join()` 常用于写出到文件，而 `split()` 常用于从文件读取数据。

## 加法游戏的最终版本

现在，除了记住分数之外，让我们进一步修改游戏，再跟踪三条数据。第一次玩游戏时，我们会询问并记住用户的姓名。我们还会记住用户已看到的问题数量和用户已正确回答的问题数量。

为了跟踪这些额外信息，我们将添加三个变量：`userName`、`nProblems` 和 `nCorrect`。当用户选择退出程序（按回车键）时，我们将添加一些代码，将我们想要记住的信息写出到一个文件中。作为文件内容的格式，我们将使用以下格式：

```text
用户名,分数,问题数,正确数
```

例如，在玩了一次游戏并正确回答了 15 个问题中的 14 个之后，我们的用户 Joe Schmoe 的文件看起来像这样：

```text
Joe Schmoe,27,15,14
```

以下是实现这些更改的最终版本代码。修改很大，但一切都应该是可以理解的：

```python
# 加法游戏版本 4

# 保存大量数据
import random
from FileReadWrite import *    # 表示导入所有内容，就像在此处键入一样
DATA_FILE_PATH = 'AddingGameData.txt'

#  主程序从这里开始
if not fileExists(DATA_FILE_PATH):
    userName = input('你一定是新用户，请输入你的名字：  ')
    score = 0
    nProblems = 0
    nCorrect = 0
    print('要退出游戏，请按回车键，你的信息将被保存')
    print('好的', userName, "让我们开始吧 ...")
    print()
else:
    savedDataString = readFile(DATA_FILE_PATH)  # 将整个文件读入一个变量
    savedDataList = savedDataString.split(',')  # 将其转换为一个列表
    userName = savedDataList[0]
    score = savedDataList[1]
    score = int(score)
    nProblems = savedDataList[2]
    nProblems = int(nProblems)
    nCorrect = int(savedDataList[3])  # 可以在一个合并步骤中完成
    print('欢迎回来', userName, '很高兴再次见到你！ ')
    print('你当前的分数是： ', score)
    print()

# 主循环
while True:
    firstNumber = random.randrange(0, 11)
    secondNumber = random.randrange(0, 11)
    correctAnswer = firstNumber + secondNumber
    question = '请问：  ' + str(firstNumber) + ' + ' + str(secondNumber) + '?  '
    userAnswer = input(question)
    if userAnswer == "":
        break
    userAnswer = int(userAnswer)
    nProblems = nProblems + 1
    if userAnswer == correctAnswer:
        print('是的，你答对了！')
        score = score + 2
        nCorrect = nCorrect + 1
    else:
        print('不，抱歉，正确答案是：  ', correctAnswer)
        score = score - 1
    print('你当前的分数是： ', score)
    print()
print('感谢游玩')
print()
print('你尝试了', nProblems, '个问题，正确回答了', nCorrect)

# 创建一个包含用户名、用户分数、nProblems、nCorrect 的列表，然后
# 使用 join 从该列表创建一个字符串
dataList = [userName, str(score), str(nProblems), str(nCorrect)]
outputText = ','.join(dataList)
writeFile(DATA_FILE_PATH, outputText)
```

我们选择使用与之前版本不同的文件路径，因为这个版本写出的数据不同。

与之前的版本一样，我们首先检查数据文件是否存在。如果不存在，我们断定这是用户第一次玩游戏。如果文件存在，我们假设用户之前玩过游戏，需要从文件中读取数据。

如果是第一次玩游戏，我们向用户打招呼，询问他们的名字，并将变量 `score`、`nProblems` 和 `nCorrect` 全部初始化为零。

如果用户之前玩过游戏，我们使用之前开发的 `readFile()` 函数读取文件内容，并对读取的数据使用 `split()` 函数。这会生成一个列表。在创建的列表中，我们知道元素 0 包含用户名，元素 1 包含分数，元素 2 包含问题数量，元素 3 包含正确回答的问题数量。我们从列表中提取这些信息，并将它们存储到相同的三个变量中。最后，我们打印一些消息来欢迎用户回来，并告诉他们当前的分数。

游戏的核心部分几乎相同，只是我们添加了代码来增加已问问题数量和正确回答的问题数量。

当用户选择退出程序时，我们告诉他们已看到的问题数量和正确回答的数量。然后，我们获取要保存的数据，从中构建一个列表（同时确保每条信息都转换为字符串），然后使用 `join()` 函数将该列表转换为一个逗号分隔的字符串。最后，我们使用之前开发的 `writeFile()` 函数将该字符串写出到数据文件。

尽管这个程序被设置为写出和读入四条数据，但你可以使用相同的技术写出任意数量的数据，并在以后读回它们。

## 逐行写入和读取文件

在目前开发的代码中，你已经了解了如何从单个变量写入文本文件，或如何将文本文件读取到单个变量中。但有时我们希望逐行向文件写入数据，或逐行从文件读取数据。以下是五个需要添加到之前 `FileReadWrite.py` 文件底部的小函数。这些附加函数使我们能够以这种方式写入和读取文件：

```python
#   (之前的 fileExists、writeFile、readFile 代码)

#
#  用于打开文件、逐行写入和读取以及关闭文件的函数
def openFileForWriting(filePath):
    fileHandle = open(filePath, 'w')
    return fileHandle
def writeALine(fileHandle, lineToWrite):
    # 在末尾添加换行符 '\n' 并写入该行
    lineToWrite = lineToWrite + '\n'
    fileHandle.write(lineToWrite)
def openFileForReading(filePath):
    if not fileExists(filePath):
        print('文件 ' + filePath + ' 不存在 - 无法读取。')
        return ""
    fileHandle = open(filePath, 'r')
    return fileHandle
def readALine(fileHandle):
    theLine = fileHandle.readline()
    # 这是一个特殊检查，用于检测是否尝试读取文件末尾（EOF）之后的内容。
    # 如果发生这种情况，我们返回一个特殊值：False（这不是字符串）
    # 如果调用者希望检查，他们的代码可以很容易地通过这种方式检测文件末尾
    if not theLine:
        return False
    # 如果行尾有换行符 '\n'，则将其去除
    if theLine.endswith('\n'):
        theLine = theLine.rstrip('\n')
    return theLine
def closeFile(fileHandle):
    fileHandle.close()
```

以下是使用这些函数的基本思路。如果你需要逐行写入数据，必须遵循前面概述的三个步骤：打开文件、写入文件、关闭文件。与通过单个调用完成这三个步骤（如我们使用 `writeFile` 时那样）不同，这里我们使用三个独立的函数来实现这三个步骤：

*   `openFileForWriting()`：以写入模式打开文件。
*   `writeALine()`：根据需要多次调用；每次调用写入一行文本。
*   `closeFile()`：关闭文件。

你可以随意阅读这三个函数的代码，但一旦知道它们能正确工作，就不需要记住实现的细节。通过将这些函数添加到之前的 `FileReadWrite.py` 文件中，这些函数就成为可重用库的一部分。正如本章前面所讨论的，要使这些函数在你的 Python 源文件中可用，你需要使用以下语句导入 `FileReadWrite` 包：

```python
from FileReadWrite import *
```

让我们看一个如何使用这些新函数的示例。在下面的代码中，我们将向名为 `MultiLineData.txt` 的文件写入三行文本。`FileReadWrite.py` 文件必须与我们的源文件位于同一文件夹中，因为它会被导入到源文件中：

```python
# 向文件写入多行文本
from FileReadWrite import *
DATA_FILE_PATH = 'MultiLineData.txt'
myFileHandle = openFileForWriting(DATA_FILE_PATH)
data1 = '这里是一些字符串数据'
writeALine(myFileHandle, data1)
data2 = '这里是第二行字符串数据'
writeALine(myFileHandle, data2)

# 可以添加一些代码将多个数据片段拼接成一个字符串
data3 = '123,乔·施莫,123.45,0'
writeALine(myFileHandle, data3)
closeFile(myFileHandle)
```

这段代码应该非常清晰。我们以写入模式打开文件，写入三行文本，然后关闭文件。使用这些函数的关键在于，调用打开文件函数会返回一个文件句柄。然后，你在每次调用 `writeALine()` 时都使用这个文件句柄。写入完成后，通过调用 `closeFile()` 并传入文件句柄来关闭文件。运行此程序会创建一个名为 `MultiLineData.txt` 的文本文件（位于程序所在文件夹），内容如下：

```
这里是一些字符串数据
这里是第二行字符串数据
123,乔·施莫,123.45,0
```

如果我们有一个像 `MultiLineData.txt` 这样的文件，并希望将其读入程序，我们需要执行非常相似的步骤：以读取模式打开文件、读取数据、关闭文件。我们通过调用以下函数来读取数据：

*   `openFileForReading()`：以读取模式打开文件。
*   `readALine()`：根据需要多次调用；每次调用读取一行文本。
*   `closeFile()`：关闭文件。

要读取之前写入 `MultiLineData.txt` 文件的数据，我们可以编写如下程序：

```python
# 读取多行文本
DATA_FILE_PATH = 'MultiLineData.txt'
myFileHandle = openFileForReading(DATA_FILE_PATH)
data1 = readALine(myFileHandle)
print(data1)
data2 = readALine(myFileHandle)
print(data2)
data3 = readALine(myFileHandle)
print(data3)

# 可以添加代码将 data3 拆分成多个不同的数据片段
closeFile(myFileHandle)
```

同样，关键概念是由 `openFileForReading()` 调用生成的文件句柄。我们在每次调用 `readALine()` 时都使用这个文件句柄。读取完成后，我们调用 `closeFile()`，并传入文件句柄。

将所有函数打包到一个单独的文件（`FileReadWrite.py`）中，形成了一个很好的可重用包。我们只需要知道函数的名称以及每个函数需要传入什么数据。

## 示例：多项选择测试

让我们将许多这些概念整合起来，构建一个有用的示例程序。我们将创建一个程序，允许用户进行多项选择测试。这个程序的有趣之处在于，我们将以这样一种方式编写它：它可以用于提出任何主题的任意数量问题。

### 定义

*内容无关性*是指程序使用非内置于程序中的数据的能力。

我们将以内容无关的方式构建多项选择测试程序，将问题和答案放在一个外部文本文件中。如果我们为这个文本文件定义并采用清晰的布局，该程序就可以作为一个通用的“引擎”，运行任何主题的任意数量问题。

我们首先决定每个多项选择题有四个可能的答案。我们将为问题文件定义如下布局：

```
<标题行>
<问题数量>
<问题 1>
<正确答案 1>
<错误答案 1>
<错误答案 2>
<错误答案 3>
<问题 2>
<正确答案 2>
<错误答案 1>
<错误答案 2>
<错误答案 3>
...
```

在这种布局中，文件的第一行是标题行，将呈现给用户。第二行包含一个整数的文本形式，用于告知测试中有多少个问题。

之后，每个问题由五行组成。每组的第一行是问题本身。接下来是问题的正确答案。然后是三个错误答案或“干扰项”。

以下是一个包含四个问题的示例测试文件：

```
愚蠢答案测验

华盛顿的白马是什么颜色？
白色
蓝色
红色
米色
一打中有多少个绿色中国罐子？

阿拉巴马州的州歌是什么？
阿拉巴马
新泽西是我的归宿
我的家在澳大利亚
我喜欢猴子
效忠誓词中的第一个动词是什么？
pledge
I
allegiance
snorkel
```

对于每个问题，程序读取五行，提出问题，随机排列答案，并呈现随机化后的答案。它等待用户响应，检查用户回答是否正确，并给出相应的正确或错误反馈。

在测试过程中，程序会记录并显示实时得分。测试结束时，程序计算正确率。

以下是多项选择测试程序的代码：

```python
# 多项选择题测试
import random
from FileReadWrite import *
FILE_PATH = 'MultipleChoiceQuestions.txt'
LETTERS_LIST = ['a', 'b', 'c', 'd']

# 打开文件进行读取，读取标题行
fileHandle = openFileForReading(FILE_PATH)
titleText = readALine(fileHandle)

# 确定题目数量
nQuestions = readALine(fileHandle)
nQuestions = int(nQuestions)
print('欢迎！本次测试内容为：')
print()
print(titleText)  # 打印从文件中读取的标题
print()
print('共有', nQuestions, '道题。')
print()
print("我们开始吧……")
print()
score = 0

# 每次循环处理一道题
for questionNumber in range(0, nQuestions):
    questionText = readALine(fileHandle)  # 读取一道题的题干
    answers = []
    for i in range(0, 4):
        thisAnswer = readALine(fileHandle)  # 读取每个选项
        answers.append(thisAnswer)
    correctAnswer = answers[0]  # 保存正确答案
    random.shuffle(answers)  # 随机打乱 4 个选项
    indexOfCorrectAnswer = answers.index(correctAnswer) # 查找正确答案所在位置

    # 展示题目和四个随机排序的选项
    print()
    print(str(questionNumber + 1) + '. ' + questionText) # 提问
    for index in range(0, 4):
        thisLetter = LETTERS_LIST[index]
        thisAnswer = answers[index]
        thisAnswerLine = "  " + thisLetter + ')  ' + thisAnswer
        print(thisAnswerLine)
    print()

    # 确保用户输入有效的字母选项
    while True:
        userAnswer = input('请输入你的答案（a, b, c, d）：')
        userAnswer = userAnswer.lower()  # 将用户输入转换为小写
        if userAnswer in LETTERS_LIST:  # 有效答案
            break
        else:  # 无效答案
            print('请输入 a, b, c 或 d')

    # 查找用户答案对应的索引
    # 以下将 a 映射为 0，b 映射为 1，c 映射为 2，d 映射为 3
    indexOfUsersAnswer = LETTERS_LIST.index(userAnswer)

    # 给出反馈
    if indexOfCorrectAnswer == indexOfUsersAnswer:
        score = score + 1
        print('回答正确！')
    else:
        print("抱歉，回答错误。")
        correctLetter = LETTERS_LIST[indexOfCorrectAnswer]
        print('正确答案是：', correctLetter + ')  ' + correctAnswer)
    print()
    print('你的得分是：', score)

# 完成，显示正确率并关闭文件
pctCorrect = (score * 100.) / nQuestions
print()
print('全部完成！你的正确率为：', str(pctCorrect) + '%')
closeFile(fileHandle)
```

我不会详细讲解这个程序的所有细节，因为它的注释已经很清楚了。唯一有点技巧的地方是找到正确答案的索引，并将其与用户所选答案的索引进行匹配。我们使用内置的列表 `index` 操作来查找正确答案在随机打乱后的列表中的位置。我们还使用 `index` 操作将用户输入的字母答案（`a`、`b`、`c` 或 `d`）映射为索引（0、1、2、3）。通过比较用户选择的索引和正确答案的索引，来判断用户是否答对了题目。运行该程序时，输出结果如下：

```
>>>
欢迎！本次测试内容为：
愚蠢答案测验
共有 4 道题。
我们开始吧……
1. 华盛顿的白马是什么颜色？
  a)  红色
  b)  白色
  c)  蓝色
  d)  米色
请输入你的答案（a, b, c, d）：b
回答正确！
你的得分是：1
2. 一打中有多少个绿色中国花瓶？
  a)  10
  b)  -6
  c)  1
  d)  12
请输入你的答案（a, b, c, d）：d
回答正确！
你的得分是：2
3. 阿拉巴马州的州歌是什么？
  a)  新泽西是我的归宿
  b)  我喜欢猴子
  c)  阿拉巴马
  d)  我的家在澳大利亚
请输入你的答案（a, b, c, d）：c
回答正确！
你的得分是：3
4. 效忠誓词中的第一个动词是什么？
  a)  潜水
  b)  效忠
  c)  宣誓
  d)  我
请输入你的答案（a, b, c, d）：a
抱歉，回答错误。
正确答案是：c)  宣誓
你的得分是：3
全部完成！你的正确率为：75.0%
>>>
```

将数据（例如本程序的题目数据）放在外部文件中的能力是一种非常强大的技术。像这样与内容无关的程序具有非常广泛的适用性。

## 模块的编译版本

如果你运行过导入本章构建的 `FileReadWrite` 模块的程序，你可能会注意到，在同一个文件夹中，现在有一个名为 `__pycache__` 的文件夹。该文件夹中有一个名为 `FileReadWrite.cpython-3x.pyc` 的文件。下面我来解释一下这是什么。

之前我说过，当你运行 Python 程序时，Python 编译器会读取你的代码，并将其“编译”成一种更简单的形式，称为*字节码*。实际在计算机上运行的是字节码版本。每当程序导入另一个 Python 文件时，被导入的文件也必须被编译。为了简化，假设我们有一个名为 `A.py` 的程序，它导入了 B（来自 Python 源文件 `B.py`）。在这种情况下，`A.py` 和 `B.py` 都必须被编译。Python 以一种非常智能的方式完成这项工作。由于你通常会在运行前编辑 `A.py`，因此每次运行时重新编译该文件是合理的。但大多数情况下，`B.py` 不会改变。因此，当 Python 看到导入 B 的语句时，它会检查 `__pycache__` 文件夹中是否存在 `B.pyc`。如果该文件不存在，它会编译 `B.py` 并生成一个名为 `B.pyc` 的编译后字节码版本。`.pyc` 扩展名代表 *Python 编译文件*。下次你运行 `A.py` 程序时，Python 会看到 `B.pyc` 文件，并使用这个已经编译好的 B 版本。这可以加快编译时间（即从你点击“运行”到程序实际开始运行之间的时间）。

如果你对 `B.py` 进行了修改，Python 必须重新编译该文件并生成新的 `B.pyc`。Python 知道何时需要重新编译的方法既简单又巧妙。每当 Python 遇到要求导入模块的 `import` 语句时，它会检查是否存在相关的 `.pyc` 文件。如果存在，它会比较 `.py` 文件的最后编辑日期/时间和 `.pyc` 文件的最后编辑日期/时间。如果 `.py` 文件的日期/时间晚于相关 `.pyc` 文件的日期/时间，Python 就知道源文件已被修改，必须重新编译 `.py` 文件以生成新的 `.pyc` 文件。

当你编写一个导入 `FileReadWrite.py` 的程序时，Python 会在 `__pycache__` 文件夹中查找 `FileReadWrite.pyc`。如果该文件夹中不存在该文件，Python 会读取你的 `FileReadWrite.py`，编译它，并生成该文件的字节码版本：`FileReadWrite.pyc`。然后它就会使用该文件的字节码版本。

现在应该更清楚了：当你编写 `import` 语句时，你只需指定模块名称（例如 `FileReadWrite`），而无需包含文件扩展名。

## 总结

在本章中，你学习了如何向文件写入数据和从文件读取数据。要使用文件，首先必须通过将文件路径指定为字符串来标识要使用的文件。读取或写入文件涉及三个步骤：打开文件、读取或写入文件、关闭文件。每当你通过编程方式打开文件时，操作系统都会返回一个文件句柄，你可以在后续调用中使用该句柄来写入或读取数据。操作完成后，必须再次使用该文件句柄关闭文件。你了解到 Python 内置的 `os` 包包含许多有用的操作系统函数。

随后，我们构建了一组三个可复用的函数：`fileExists`、`writeFile` 和 `readFile`。利用这些函数，我们构建了一个小示例，该示例使用这些函数将文本字符串写入文件，然后再将其读回。为了使这些函数真正可复用，我们学习了如何将这些函数保存在一个独立的 Python 源文件中，并使用 `import` 语句将外部文件引入我们的代码中。

接着，我们构建了一个简单儿童加法程序的四个版本。最终版本能够通过写入和读回程序使用的多个数据片段来保存其状态。这使得程序能够从用户上次离开的地方继续运行。在内部，我们使用了两个新函数：`join`（用于在写入文件前将数据合并为单个字符串）和 `split`（用于从文件中读回数据并将其分解为原始数据）。

关于文件 I/O 的最后一个主题是能够一次从文件中读取或写入一行数据。尽管我们仍然必须使用打开文件、读取或写入文件以及关闭文件这三个相同的步骤，但我们为这三个步骤构建了一组函数。你了解了如何使用在打开文件时提供的文件句柄，在后续调用中读取单行数据或写入单行数据，然后关闭文件。这种技术使我们能够使用文本文件读取和写入大量数据。我提供了一个构建通用选择题测试程序的示例，该程序通过将数据移入文本文件，实现了完全的内容无关性。

最后，我们讨论了 Python 如何为导入到其他 Python 源文件中的 Python 模块创建编译版本。