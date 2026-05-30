# 9. 使用文件编程

文件在许多场景中都非常有用。例如，如果你需要处理大量数据，手动逐个输入会使程序执行变慢。另一种方法是，你可以将输入数据存储在文件中，并让程序从中读取数据。这种方法无疑比前一种方法更快。你也可以通过写入文件来保存数据。在此背景下，日志的使用在实际场景中非常普遍。

文件确实可以有不同的类型。然而，在处理它们时，你会发现大多数情况下，你需要熟悉一些基本操作，例如从文件读取、写入文件、处理各种操作期间的异常等。本章重点介绍这些基本操作，并力求为你简化这个主题。

## 处理文本文件

从高层次来看，你可以考虑两种类型的文件：文本文件和非文本文件，也称为二进制文件（例如图像文件或视频）。前者是人类可读的，而后者则不是。让我们开始讨论如何使用文本文件进行编程。

首先，让我们从一个文本文件中读取内容，我将其保存为 `OriginalFile.txt`，放在我偏好的位置：`E:\TestData`。以下是文件内容：

```
This is a sample text file.
It is stored at E:\TestData in my system.
Let's enjoy learning.
```

**注意要点**

在许多程序中，你可能只看到文件名，而不是带有绝对路径的文件名。如果程序与相应文件位于同一位置，这些程序就能正常工作。为避免混淆，我在本章的所有演示中都提到了完整的文件路径。因此，一旦你下载了这些程序，可能需要调整这些路径。

### 从文件读取

你可以使用文本编辑器读取文本文件的内容。不过，你正在学习编程，所以让我们用 Python 程序来读取内容。

接下来的程序以以下几行代码开始：

```
location="e:\\TestData\\OriginalFile.txt"
file_object = open(location, "r")
```

**注意事项**

许多作者使用单引号（例如 'r' 而不是 "r"）来描述模式。然而，我倾向于使用双引号，以便与模式字面量保持一致。实际上，PyCharm IDE 也建议在双引号内使用模式。

官方文档 [内置函数 – Python 3.13.2 文档](https://docs.python.org/3/library/functions.html#open) 对 `open` 函数及其参数的描述如下：

> `open`(file, mode="r", buffering=-1, encoding=None, errors=None, newline=None, closefd=True, opener=None)

> 打开文件并返回相应的 [文件对象](https://docs.python.org/3/glossary.html#term-file-object)。如果文件无法打开，则会引发 [OSError](https://docs.python.org/3/library/exceptions.html#OSError)。

在接下来的示例中，我只传递了两个参数。但是，你可以看到，在使用 `open` 函数时，第一个参数是必须传递的。在我的示例中，它代表文件的位置。

我还传递了一个可选的字符串，用于表示文件打开的模式。在读取文件时，**你可以省略这个参数，因为默认模式是 'r'，这意味着文件以文本模式打开以供读取。** 不过，我保留它是为了让你熟悉 `mode` 参数。因为在本章的示例中，你会看到我使用不同的模式。

你可以使用 `readline()` 函数从文件中读取一整行。由于 `OriginalFile.txt` 有三行，我在下面的演示中使用了它三次。最后，我使用 `close()` 方法关闭文件。这一点很重要，因为你应该始终关闭你的文件。

#### 演示 9.1

现在让我们看看完整的程序：

```
location="e:\\TestData\\OriginalFile.txt"
file_object = open(location, "r")
# 方法-1：逐行读取文件
first_line = file_object.readline()
print(first_line)
second_line = file_object.readline()
print(second_line)
third_line = file_object.readline()
print(third_line)
file_object.close()
```

**注意事项**

在第 7 章中，你学习了如何将程序作为主程序执行。如果需要，你可以按照这个概念重构本演示以及本书后续的演示。

#### 输出

以下是程序的输出：

```
This is a sample text file.
It is stored at E:\TestData in my system.
Let's enjoy learning.
```

#### 分析

你可以在这个演示中看到两个明显的问题：

*   这个程序使用了三次 `readline` 函数来读取三行。如果文本文件（`OriginalFile.txt`）包含更多行，这种方法就不方便了。

*   **在输出中，你可以看到行与行之间的换行符**。这是因为 `readline()` 会在每行之后插入一个换行符。

让我们通过解决上述问题来改进程序。

#### 演示 9.2

这个程序克服了前一个程序中提到的以下问题：

*   它使用 `for` 循环来避免重复使用 `readline()` 函数。

*   默认情况下，`print` 函数使用换行符（'\n'）。这个程序在 `print` 函数内部使用了 `end` 参数来控制一行的`结束`。

让我们看看更新后的程序：

```
location="e:\\TestData\\OriginalFile.txt"
file_object = open(location, "r")
# 方法-2：使用 for 循环读取文件
for current_line in file_object:
    print(current_line, end=" ")
file_object.close()
```

#### 输出

这一次，你会看到以下输出：

```
This is a sample text file.
It is stored at E:\TestData in my system.
Let's enjoy learning.
```

**警告**

官方文档 [`https://docs.python.org/3/tutorial/inputoutput.html#tut-files`](https://docs.python.org/3/tutorial/inputoutput.html#tut-files) 通过以下陈述向我们发出警告：

*在文本模式下，读取时的默认行为是将特定于平台的行尾（Unix 上为 \n，Windows 上为 \r\n）转换为仅 \n。在文本模式下写入时，默认行为是将出现的 \n 转换回特定于平台的行尾。这种对文件数据的幕后修改对于文本文件来说没问题，但会损坏像 JPEG 或 EXE 文件中的二进制数据。在读取和写入此类文件时，请务必小心使用二进制模式。*

#### 演示 9.3

你也可以使用 `read` 函数来读取整个文件。让我们在下面的程序中看看这一点：

```
location="e:\\TestData\\OriginalFile.txt"
file_object = open(location, "r")
# 方法-3：使用 read() 函数读取文件
content = file_object.read()
print(content)
file_object.close()
```

#### 输出

执行此程序后，你会看到与上一个演示相同的输出。所以我在此不再重复。

#### 使用 `with` 关键字

关闭文件是一项重要的操作。当你关闭文件时，会释放系统资源。此操作还允许其他代码使用该文件。如果你忘记关闭文件，可能不会立即看到效果。但是，如果你打开了太多文件，你可能会看到内存泄漏的影响，这可能导致程序异常终止。这就是为什么**你应该正确关闭文件以避免不必要的情况。**

在之前的演示中，打开文件后，我在退出程序前使用了 `close()` 函数。然而，这种方法有一个潜在的缺点。例如，如果存在阻止执行 `close()` 函数的错误，文件将不会关闭。在这种情况下，数据可能会丢失或损坏。相反，作为预防措施，如果你过早关闭文件，你的程序可能会开始使用一个已关闭的文件。这也会导致意外结果。因此，如果你不确定何时关闭文件，你可以通过使用 `'with'` 关键字将决定权交给 Python。官方文档 [7. 输入与输出 – Python 3.13.2 文档](https://docs.python.org/3/tutorial/inputoutput.html#tut-files) 也指出：

> 在处理文件对象时，使用 [`with`](https://docs.python.org/3/reference/compound_stmts.html%2523with) 关键字是一种良好实践。其优点是，即使在某处引发了异常，文件也会在其代码块结束后被正确关闭。使用 `with` 也比编写等效的 [`try`](https://docs.python.org/3/reference/compound_stmts.html%2523try)-[`finally`](https://docs.python.org/3/reference/compound_stmts.html%2523finally) 代码块要简短得多。

### 演示 9.4

我在演示 9.1 中展示的第一种方法是低效的。所以让我们关注其他方法（在前两个演示中展示的），并按照建议进行设计改进：

```python
# 使用 'with' 关键字，更新之前的方法。
# 现在 Python 在不再需要文件时会关闭它。
location="e:\\TestData\\OriginalFile.txt"
# 方法-2：使用 for 循环读取文件
with open(location, "r") as file_object:
    for current_line in file_object:
        print(current_line, end='')
print("-"*10)
# 方法-3：使用 read() 函数读取文件
with open(location, 'r') as file_object:
    content= file_object.read()
    print(content)
```

### 输出

执行此程序后，你可以验证这两种方法都能成功打印文件内容。

我希望你已经了解了如何在程序中使用 `with` 关键字。**我建议你在程序中也使用 `with` 关键字，让 Python 决定何时关闭文件。**

### 问答环节

**问题 9.1 文件可以以多少种不同的模式打开？**

在 PyCharm IDE 中，如果你右键点击 `open` 函数并查看**声明或用法（Ctrl+B）**，你会跳转到内置的 `_io.py` 文件。该文件描述了以下用于表示不同模式的字符：

```
'r': 以读取模式打开（默认）
'w': 以写入模式打开，会先清空文件内容
'x': 创建一个新文件并以写入模式打开
'a': 以写入模式打开，如果文件存在则追加到文件末尾
'b': 二进制模式
't': 文本模式（默认）
'+': 打开一个磁盘文件以进行更新（读取和写入）
```

你也可以从在线链接 [2. 内置函数 – Python 3.3.7 文档](https://docs.python.org/3.3/library/functions.html%2523open) 中找到这些描述。该链接还提到了另一种模式，即 `'U'`（通用换行模式），该模式本应用于向后兼容，但不应用于新代码。现阶段，你无需记住这些模式。通过实践，你会逐渐熟悉它们。

### 写入文件

到目前为止，你已经了解了如何打开和读取文本文件。在本节中，让我们向文件写入一些内容。**这是一项常见且有用的操作，因为即使在程序执行完毕后，你仍然可以验证结果。**

由于你想要写入文件，你需要以不同的模式打开文件。你已经了解到 `w` 模式可用于写入。让我们在下面的演示中对此进行检验。

**要点提醒**

使用 `"w"` 模式时，如果文件不存在，`open` 函数会创建该文件。但是，如果文件已存在，Python 会擦除文件的当前内容。因此你需要小心。

### 演示 9.5

从宏观上看，以下程序可以分为两部分：首先，你向文件写入内容，然后，你读取其内容。最后一部分对于检查写入操作并非必需，因为你可以前往目标位置并验证文件内容。不过，我保留了这一部分，以便你能立即看到修改结果。以下是完整程序：

```python
location="e:\\TestData\\NewFile.txt"
with open(location, "w") as file_object:
    file_object.write("Python is a programming language.  ")
    file_object.write("It supports object-oriented programming.")
print(f"正在读取 {location} 的内容。")
with open(location, "r") as file_object:
    content = file_object.read()
    print(content)
```

### 输出

该程序产生以下输出。

```
正在读取 e:\TestData\NewFile.txt 的内容。
Python is a programming language. It supports object-oriented programming.
```

### 问答环节

**问题 9.2 在这个程序中，我可以避免重复调用 `open` 函数吗？**

问得好！通过将模式从 `w` 改为 `w+`，可以按如下方式实现：

```python
location="e:\\TestData\\NewFile.txt"
with open(location, "w+") as file_object:
    file_object.write("Python is a programming language.")
    file_object.write("It supports object-oriented programming.")
    file_object.seek(0) # 将指针移动到开头
    print(f"正在读取 {location} 的内容。")
    content= file_object.read()
    print(content)
```

**问题 9.3 在上面的代码中，我可以使用 `r+` 代替 `w+` 吗？**

如果文件已存在，你会看到相同的输出。但是，如果文件不存在，使用 `r+` 会引发错误。例如，使用前面的代码（如**问题 9.2**的答案所示），如果文件（`NewFile.txt`）不存在，你会看到错误。以下是一个供你参考的示例：

```
Traceback (most recent call last):
  File "E:\MyPrograms\PythonBootcamp\chapter09\ch09_d05_writing_to_a_file.py", line 13, in <module>
    with open(location, 'r+') as file_object:
         ^^^^^^^^^^^^^^^^^
FileNotFoundError: [Errno 2] No such file or directory: 'e:\\TestData\\NewFile.txt'
```

现在，如果你将模式从 `r+` 改为 `w+`，该程序将无错误地执行并产生预期的输出：

```
正在读取 e:\TestData\NewFile.txt 的内容。
Python is a programming language. It supports object-oriented programming.
```

现在，再次将模式从 `w+` 改为 `r+`。这次你不会看到任何问题，因为文件已经创建。

**问题 9.4 在输出中，最后两行挤在一起了。这是正确的行为吗？**

是的。但是，没有人阻止你在行末添加换行符。例如，如果我在 Windows 系统中使用以下代码：

```python
file_object.write("Python is a programming language. \n")
file_object.write("It supports object-oriented programming. \n")
```

我可以看到字符串在输出中显示在不同的行。

**问题 9.5 如何在向文件写入新内容之前保留现有内容？**

你可以以追加模式（`a`）打开文件，并将新内容添加到文件末尾。以下是一个供你参考的示例程序（你已经看到了保存在 `E:\TestData` 的 `OriginalFile.txt` 的内容）：

```python
location="e:\\TestData\\OriginalFile.txt"
# 以 'a' 模式打开文件并添加内容
with open(location, 'a') as file_object:
    file_object.write("Python supports object-oriented programming.")
# 现在验证文件内容
with open(location, 'r') as file_object:
    print(f"正在读取 {location} 的内容。")
    content= file_object.read()
    print(content)
```

让我们也验证一下示例输出：

```
正在读取`e:\TestData\OriginalFile.txt`的内容。
This is a sample text file.
It is stored at E:\TestData in my system.
Let's enjoy learning.
Python supports object-oriented programming.
```

**作者注：** 你可以从 Apress 网站下载`ch09_appending_to_a_file.py`来运行该程序。

#### 限制大小

自演示 9.3 以来，你已经看到我多次使用`read`函数，如下所示：`content = file_object.read()`。或者，我可以使用`file_object.read(size)`，其中`size`是一个可选的数字参数。默认情况下，它是`-1`，这意味着读取整个文件。因此，为了读取整个文件内容，我没有在`read`函数内传递任何参数。

在此背景下，官方文档（[7. 输入与输出 – Python 3.13.2 文档](https://docs.python.org/3/tutorial/inputoutput.html)）指出：

> 当`size`被省略或为负数时，将读取并返回文件的全部内容；如果文件大小是机器内存的两倍，那就是你的问题了。否则，最多读取并返回`size`个字符（在文本模式下）或`size`个字节（在二进制模式下）。如果已到达文件末尾，`f.read()`将返回一个空字符串（`''`）。

这对你来说是有用的信息。这是因为如果你一次尝试加载一个大文件，可能会遇到内存不足的问题。为了解决这个问题，在使用`read()`函数时，你可以指定大小限制。

为了说明这一点，在接下来的示例中，我将使用由演示 9.5 创建的文件`NewFile.txt`。现在，我指定每次最多读取十个字符。

#### 演示 9.6

以下是完整程序：

```
location="e:\\TestData\\NewFile.txt"
with open(location, "r") as file_object:
    buffer=10
    content= file_object.read(buffer)
    while content:
        print(content)
        # print(content,end="")
        content = file_object.read(buffer)
```

#### 输出

以下是示例输出：

```
Python is
a programm
ing langua
ge. It sup
ports obje
ct-oriente
d programm
ing.
```

#### 分析

你可以看到每行最多包含十个字符。如果你将`print(content)`替换为`print(content,end="")`，你会看到内容组织方式与输入文件类似，如下所示：

```
Python is a programming language. It supports object-oriented programming.
```

## 处理二进制文件

到目前为止，你一直在处理简单的文本文件。现在让我们来处理一个二进制文件。二进制文件是一种非文本文件，例如图像或视频。为了演示如何从二进制文件中读取数据，我将一张名为`flower.png`的花朵图片存储在了`E:\TestData`路径下。

### 复制图像

让我们复制一份`flower.png`图像。所以，首先，读取图像文件（`flower.png`），然后将内容写入到一个新文件（`new_flower.png`）中。由于我们正在处理二进制文件，这次你会看到我使用的是“`rb`”和“`wb`”模式，而不是“`r`”和“`w`”模式。你应该明白，模式的改变是必要的，因为我们现在处理的是二进制文件。

#### 演示 9.7

以下是完整的程序：

```
# 使用两个文件——一个用于读取，一个用于写入
input_file="e:\\TestData\\flower.png"
output_file="e:\\TestData\\new_flower.png"
with open(input_file, "rb") as input_object:
    content=input_object.read()
with open(output_file, "wb") as output_object:
    output_object.write(content)
```

#### 输出

执行程序，然后转到输出文件所在位置。你会看到一个名为`new_flower.png`的新图像，它是原始图像的副本。我截取了我电脑上的部分截图来展示这一点（见图 9-1）。

![文件资源管理器截图，显示 E 盘上名为“TestData”的文件夹。其中包含两个 PNG 文件：“flower”和“new_flower”，均为 85 KB，修改日期分别为 2025 年 2 月 13 日 19:38 和 20:55。还有两个文本文档：“NewFile”和“OriginalFile”，各 1 KB，修改于 2025 年 2 月 13 日。一个箭头指向“new_flower”。](img/640182_1_En_9_Fig1_HTML.jpg)

图 9-1

新图像已在目标位置创建

### 序列化与反序列化

考虑以下场景：

*   有一个程序持续生成一些随机数，这些随机数会被进一步处理。假设在处理这些数字时，你的应用程序达到了不一致的状态。

*   有一个应用程序会记录每个用户执行的活动。

*   你有一个应用程序会保存用户的偏好设置等等。

从这些例子中，你了解到，出于各种原因，你可能需要存储数据（即使在关闭应用程序之后）。现在的问题是：我们如何存储这些数据？有不同的方法，例如使用文本文件、连接数据库等等。然而，本节讨论的是二进制文件。所以让我们专注于它们。

在接下来的例子中，我将向你展示`pickle`模块的使用。让我们从官方文档（[pickle – Python 对象序列化 – Python 3.13.2 文档](https://docs.python.org/3/library/pickle.html)）中了解它：

> `pickle`模块实现了用于序列化和反序列化 Python 对象结构的二进制协议。“序列化”是将 Python 对象层次结构转换为字节流的过程，而“反序列化”是逆操作，即将字节流（来自二进制文件或类似字节的对象）转换回对象层次结构。序列化（和反序列化）也被称为“编组”或“扁平化”；然而，为避免混淆，此处使用的术语是“序列化”和“反序列化”。

为了说明序列化和反序列化，让我修改之前复制图像的演示。这次，你将看到两个步骤：

*   首先，从输入图像中，你创建一个 pickle 文件（通常使用`.pickle`扩展名创建，以便于理解）。

*   其次，从这个 pickle 文件中，你可以在需要时随时重建图像。

注意要点

我注意到开发者对 pickle 文件使用不同的扩展名，例如`.pickle`、`.pkl`、`.pck`等等。我想让你注意，Python 3 文档（[`https://docs.python.org/3.13/library/pickle.html#examples`](https://docs.python.org/3.13/library/pickle.html%2523examples)）使用的是`.pickle`扩展名。然而，Python 2 使用的是`.pkl`扩展名（参见[`https://docs.python.org/2/library/pickle.html#example`](https://docs.python.org/2/library/pickle.html%2523example)）。

#### 演示 9.8

此程序创建一个 pickle 文件：

```
import pickle
input_file="e:\\TestData\\flower.png"
pickle_file="e:\\TestData\\flower_pickle.pickle"
with open(input_file, "rb") as ifile:
    content=ifile.read()
with open(pickle_file, "wb") as pfile:
    pickle.dump(content,pfile)
```

#### 输出

执行程序，然后转到输出文件所在位置。你会看到一个名为`flower_pickle.pickle`的新文件被创建。这是我电脑上的部分截图（见图 9-2）。
```

![文件资源管理器截图，显示 E 盘上“TestData”文件夹的内容。其中包含一个名为“AdditionalImages”的文件夹和几个文件：“flower.PNG”（PNG 文件，85 KB）、“flower_pickle.pickle”（PICKLE 文件，85 KB）、“new_flower.png”（PNG 文件，85 KB）、“NewFile.txt”（文本文档，1 KB）和“OriginalFile.txt”（文本文档，1 KB）。每个条目都显示其名称、修改日期、类型和大小。](img/640182_1_En_9_Fig2_HTML.jpg)

图 9-2

一个 pickle 文件已在目标位置创建

### 演示 9.9

既然你有了 pickle 文件（`flower_pickle.pickle`），你可以随时重建图像。让我们看看下面的程序：

```python
import pickle
pickle_file="e:\\TestData\\flower_pickle.pickle"
output_file="e:\\TestData\\flower_new.png"
with open(pickle_file, "rb") as pfile:
    content=pickle.load(pfile)
with open(output_file, "wb") as ofile:
    ofile.write(content)
```

### 输出

执行程序，然后转到输出文件所在位置。你会看到一个名为 `flower_reconstructed.png` 的新文件被创建。这是我电脑上的部分截图（见图 9-3）。

![文件资源管理器截图，显示 E 盘上一个名为“TestData”的目录。其中包含一个文件夹“AdditionalImages”和几个文件：“flower.PNG”、“flower_pickle.pickle”、“flower_reconstructed.png”、“new_flower.png”、“NewFile.txt”和“OriginalFile.txt”。这些文件的修改日期范围从 2025 年 2 月 13 日到 2025 年 2 月 15 日，并列出了大小，如图像文件为 85 KB，文本文件为 1 KB。](img/640182_1_En_9_Fig3_HTML.jpg)

图 9-3

图像已在目标位置重建

### 分析

为了演示整个过程，我使用了两个演示而不是一个。在演示 9.8 中，你将源数据存储在一个 pickle 文件（`flower_pickle.pickle`）中，而在演示 9.9 中，你从先前创建的 pickle 文件中重建了图像（`flower_reconstructed.png`）。

通过比较图 9-2 和图 9-3，你还可以注意到 pickle 文件和新建图像文件的创建时间不同。

### 问答环节

**Q9.6 为什么你在本章中使用 pickle 模块而不是 json 模块？**

这是一个选择！从在线链接 [pickle – Python 对象序列化 – Python 3.​13.​2 文档](https://docs.python.org/3/library/pickle.html) 中，你将了解这些模块的优缺点。然而，我想让你注意，由于 pickle 的数据格式是 Python 特有的，你无需担心外部标准（如 JSON）所施加的限制。但同样，非 Python 程序可能无法重建经过 pickle 序列化的 Python 对象。

最后，请注意你正在处理的是一个图像文件（即二进制数据）。你不能直接将图像插入到 `.json` 文件中。是的，有一些变通方法；但是，你已经看到 `pickle` 模块使这个过程变得非常简单。

## 处理异常

为了让程序简短明了，我在之前的演示中没有考虑异常处理。然而，在实际编程中，你不能忽视这一环节。因此，在编写代码时，你应该实现一个恰当的异常处理机制（你在第 8 章中学过）。**这条注释同样适用于本书中的所有程序。**

### FileNotFoundError

在处理文件时，你的程序可能因各种原因找不到文件。以下是一些常见原因：

*   文件位于不同的位置。

*   你拼错了文件名。

*   目标文件根本不存在，等等。

因此，更好的做法是将代码放在 `try-except` 块中，以避免意外结果。

为了说明这一点，如果在演示 9.4 中不使用 `OriginalFile.txt`，而是使用一个不存在的文件（例如 `IncorrectFile.txt`），你将看到 `FileNotFoundError`。示例如下：

```
Traceback (most recent call last):
  File "E:\MyPrograms\PythonBootcamp\chapter09\ch09_d10_exception_handling.py",
line 4, in <module>
    with open(location, 'r') as file_object:
         ~~~~^^^^^^^^^^^^^^^
FileNotFoundError: [Errno 2] No such file or directory: 'e:\\TestData\\IncorrectFile.txt'
```

### 演示 9.10

为了处理这个错误，我们按如下方式更新实现：

```python
location="e:\\TestData\\OriginalFile.txt"
# location="e:\\TestData\\IncorrectFile.txt" # 不正确的文件名
try:
    with open(location, 'r') as file_object:
        content = file_object.read()
except FileNotFoundError as e:
    print(f"The file is not found at {location}")
else:
    print(content+"\n")
```

### 输出

毫无疑问，如果文件找到，程序将打印文件内容。但是，如果你使用了不正确的文件名（如注释代码所示），你将看到一条用户友好的消息：

```
The file is not found at e:\TestData\IncorrectFile.txt
```

## 本章小结

本章详细讨论了文件处理。简而言之，它回答了以下问题：

*   如何处理文本文件和二进制文件？

*   如何在处理文件时避免内存泄漏？

*   如何在处理文件时处理异常（例如 `FileNotFoundError`）？

*   如何使用 `pickle` 模块执行序列化和反序列化？

## 练习 9

**E9.1 编写一个程序，从文本文件中打印前“n”行。用户可以指定“n”的值。**

**E9.2 编写一个程序，生成十个随机整数。创建一个列表来保存这些整数，并将数据转储到一个新文件中，该文件以二进制格式保存数据。然后，再次从该文件中检索列表并显示内容。**

**（提示：使用序列化/反序列化的概念。）**

**E9.3 在第 7 章中，你学习了如何将程序作为主程序执行。你能使用该概念重构演示 9.10 吗？**

**E9.4 你能编写一个程序来统计文本文件中单词的近似数量吗？**

**E9.5 `json` 模块也有 `dump()` 和 `load()` 函数。与 `pickle` 模块类似，`dump()` 函数可用于以 JSON 格式存储数据，`load()` 函数可用于从 JSON 格式检索数据。文件扩展名 `.json` 用于指示维护 JSON 格式的文件。在练习 9.2 中，你尝试了序列化和反序列化。你能使用 `json` 模块及其 `dump()` 和 `load()` 函数进行类似的练习吗？**

### 练习 9 答案

以下是本章练习的示例解答集。

#### E9.1

以下是示例实现（我在此示例中使用了文件 `OriginalFile.txt`。你在本章开头见过这个文件。）：

```
location = "e:\\TestData\\OriginalFile.txt"
def print_lines(input_file, lines):
    """ 此函数从文件中打印前 'n' 行。"""
    try:
        with open(input_file, "r") as file_object:
            count = 0
            while count < lines:
                line_content = file_object.readline()
                print(line_content,end='')
                count += 1
    except FileNotFoundError as ex:
        print(f"The file {input_file} is not found.")
        print(f"Error details:{ex}")
try:
    user_input = input('Enter how many lines you want to print from the file? ')
    number_of_lines = int(user_input)
    print_lines(location,number_of_lines)
except ValueError as e:
    print("Invalid input! Provide the correct input next time!")
    print(f"Error details:{e}")
except Exception as e:
    print("An unknown error occurred.")
    print(f"Error details:{e}")
```

以下是输入为正数时的示例输出：

```
Enter how many lines you want to print from the file? 2
This is a sample text file.
It is stored at E:\TestData in my system.
```

以下是输入为负数时的示例输出：

```
Enter how many lines you want to print from the file? 2.3
Invalid input! Provide the correct input next time!
Error details:invalid literal for int() with base 10: '2.3'
```

**作者注：** 你可以通过将文件名作为用户输入来做出更好的解决方案。我把这个练习留给你。

#### E9.2

以下是示例实现：

```
import pickle
import random
pickle_file="numbers.pickle"
numbers=[]
for i in range(1,11):
    number=random.randint(1,500)
    numbers.append(number)
print("The random numbers are:")
print(numbers)
# 以二进制格式转储/存储数字
with open(pickle_file,"wb") as file:
    pickle.dump(numbers,file)
# 从 pickle 文件检索数据
with open(pickle_file, "rb") as file:
    content=pickle.load(file)
print("The retrieved numbers:")
print(content)
```

以下是示例输出：

```
The random numbers are:
[311, 98, 189, 198, 128, 333, 447, 305, 490, 238]
The retrieved numbers are:
[311, 98, 189, 198, 128, 333, 447, 305, 490, 238]
```

**作者注：** 我将此程序和 pickle 文件（`numbers.pickle`）放在同一目录下。我相信无需多言，你也可以将 pickle 文件存储在你喜欢的位置。通过考虑异常处理，你可以进一步改进此解决方案。

#### E9.3

以下是重构后的代码：

```
def main():
    location="e:\\TestData\\OriginalFile.txt"
    # location="e:\\TestData\\IncorrectFile.txt" # 不正确的文件名
    try:
        with open(location, "r") as file_object:
            content = file_object.read()
    except FileNotFoundError as e:
        print(f"The file is not found at {location}")
    else:
        print(content+"\n")
if __name__ == "__main__":
    main()
```

#### E9.4

我在程序所在目录下创建了一个名为 `sample_text_file.txt` 的小文本文件。该文件包含以下内容：

```
The sky is blue.
Apple is red.
Sam is a good boy.
```

我使用该文件进行了以下实现：

```
def count_words(input_file):
"""
此函数用于统计文本文件中
单词的大致数量。
"""
try:
with open(input_file,"r") as file_object:
file_content = file_object.read()
except FileNotFoundError as e:
print(f"文件 {input_file} 未找到。")
print(f"错误详情：{e}")
else:
separate_words = file_content.split()
word_count = len(separate_words)
print("文件内容：")
print("-" * 20)
print(file_content)
print("-"*20)
print(f" 该文件约有 {word_count} 个单词。")
def main():
count_words("sample_text_file.txt")
if __name__ == "__main__":
main()
```

以下是示例输出：

```
文件内容：

The sky is blue.
Apple is red.
Sam is a good boy.

该文件约有 12 个单词。
```

**作者注：**

在此实现中，你可以避免使用内置的 `len` 函数。怎么做？你可以使用 `for` 循环来计算单词数，如下所示：

```
# word_count = len(separate_words)
# 替代方案
word_count = 0
for word in separate_words:
word_count += 1
# 其余代码不变。
```

**你还可以增强此解决方案**，让用户输入文件名。我把这个练习留给你。

#### E9.5

以下是示例实现，关键行以粗体显示：

```
import json
import random
# json 模块使用示例
json_file="numbers.json"
numbers=[]
for i in range(1,11):
number=random.randint(1,500)
numbers.append(number)
print("随机生成的数字为：")
print(numbers)
# 以 JSON 格式转储/存储数字
with open(json_file,"w") as file:
json.dump(numbers,file)
# 从 json 文件中检索数据
with open(json_file, "r") as file:
content=json.load(file)
print("检索到的数字为：")
print(content)
```

**作者注：**与 E9.2 的解决方案类似，我将此程序和 JSON 文件（`numbers.json`）放在同一目录下。如果需要，你也可以为 JSON 文件选择其他位置。通过考虑异常处理，你可以进一步改进此解决方案。

## 案例研究

让我们尝试为以下案例研究制定解决方案。

### CS9.1 问题描述

创建一个程序，要求用户输入三次以创建三个注册用户 ID。你使用一个列表来保存这些输入。然后，创建一个二进制文件（例如 `registered_users.pickle`）来保存数据。以下是示例输出：

```
输入用户 1：Jack123
输入用户 2：Kate25#
输入用户 3：Bob07$
已保存 3 个注册用户 ID。
```

完成此操作后，创建另一个程序，要求用户输入其 ID。用户输入 ID 后，你再次加载二进制文件以验证它是否为注册 ID。以下是用户 ID 未保存在文件中的示例：

```
输入用户 ID：Sam01#
正在验证用户...
抱歉，您不是注册用户。
```

以下是另一个在文件中找到用户 ID 的示例：

```
输入用户 ID：Bob07$
正在验证用户...
欢迎 Bob07$！您是已验证用户。
```

### CS9.2 问题描述

这次，你要制作一份学生的成绩报告单。假设一名学生参加了 Python 入门课程。要获得成绩单，学生需要满足以下条件：

*   学生需要在参加期末考试（满分 100 分）之前提交两份作业（每份 50 分）。

*   你根据这些作业分数和期末考试分数计算最终得分。考虑作业总分的 25% 和期末考试分数的 75% 来准备成绩单。当学生得分超过 90 分时，他获得 A+，表示优秀。如果得分超过 80 分，他获得 A，表示非常好。如果得分在 70 分或以上，他获得 B，表示良好。得分低于 70 分视为不及格。

*   如果发现任何作业分数大于 50，你的应用程序应报告错误。如果有人输入的期末考试分数大于 100，同样适用此规则。

*   你将这些学生记录保存在文本文件中，文件名类似于 `student_name.txt`。你将这些文件存储在一个单独的文件夹中。你可以将其命名为 `GradeScores`。

让我向你展示三个示例输出：

以下是**示例 1**。用户输入有效输入：

```
输入学生姓名：Ravi S
作业-1 分数：25.5
作业-2 分数：34.5
考试分数：87
最终得分：80.25
等级：A（非常好）
成绩单获取路径：
E:\MyPrograms\PythonBootcamp\chapter09\GradeScores\Ravi S.txt
```

以下是你存储的示例成绩单。文本文件 `Ravi S.txt` 的内容可能如下所示：

```
***成绩报告单***
***课程名称：Python 入门***
==================================================
学生姓名：Ravi S
作业-1 分数：25.5
作业-2 分数：34.5
考试分数：87.0
最终得分：80.25
等级/评语：A（非常好）
```

以下是**示例 2**。用户输入的作业分数高于 50：

```
输入学生姓名：John
作业-1 分数：23
作业-2 分数：51.5
错误：作业 2 分数不能大于 50。
下次请提供正确的输入！
```

以下是**示例 3**。用户输入的期末考试分数高于 100：

```
输入学生姓名：Kate
作业-1 分数：23
作业-2 分数：45.3
考试分数：105
错误：期末考试分数不能大于 100。
下次请提供正确的输入！
```

### 示例实现

让我们看看示例实现。

#### CS9.1 实现

以下是案例研究**第一部分**的示例实现：

```python
import pickle
def main():
    users=[]
    for i in range(1,4):
        name=input(f"输入用户{i}: ")
        users.append(name)
    with open("registered_users.pickle","wb") as f:
        pickle.dump(users,f)
    print(f"已保存 {len(users)} 个注册用户 ID。")
if __name__ == "__main__":
    main()
```

以下是案例研究**第二部分**的示例实现：

```python
import pickle
def verify_user(user):
    print("正在验证用户...")
    with open("registered_users.pickle","rb") as f:
        users=pickle.load(f)
    if user in users:
        print(f"欢迎 {user}！您是已验证用户。")
    else:
        print(f"抱歉，您不是注册用户。")
def main():
    current_user=input("输入用户 ID: ")
    verify_user(current_user)
if __name__ == "__main__":
    main()
```

#### CS9.2 实现

在本实现中，我在代码开头导入了 `os` 模块，并使用了 `makedirs()` 函数。下面是从 PyCharm IDE 中截取的函数文档，供你直接参考：

```python
def makedirs(name, mode=0o777, exist_ok=False):
    """makedirs(name [, mode=0o777][, exist_ok=False])
    超级 mkdir；创建叶子目录及所有中间目录。其工作方式与 mkdir 类似，区别在于如果任何中间路径段（不仅是最右侧的）不存在，则会一并创建。如果目标目录已存在，且 exist_ok 为 False，则抛出 OSError 异常。否则不会抛出异常。该函数是递归的。
    """
```

我添加了一个相对于当前工作目录的路径。虽然并非必要，但我将这些成绩单存放在一个单独的目录中，以保持当前工作目录的整洁。这就是你会看到以下代码段的原因：

```python
# 获取当前工作目录
current_path = os.getcwd()
# 在当前路径上添加相对路径
relative_path = "GradeScores"
new_path = os.path.join(current_path, relative_path)
# 如果目录不存在则创建
if not os.path.exists(new_path):
    os.makedirs(new_path)
new_path = new_path + '\\' + name + '.txt'
print("成绩单位于：")
print(new_path)
```

理解其余代码段对你来说应该没有困难，因为这些内容已在本章及前几章讨论过。以下是完整的实现代码：

```python
import os

class ScoreExceedsError(Exception):
    """ 这是一个自定义异常。"""
    pass

def calculate_grade(a1_score, a2_score, e_score):
    """
    此函数计算最终得分。
    计算规则如下：
    作业占总分的 25%，
    考试占总分的 75%。
    """
    final_score = (a1_score + a2_score) * .25 + e_score * .75
    return final_score

def make_grade(score):
    """ 此函数生成等级。"""
    grade = ""
    if score > 90:
        grade = "A+(优秀)"
    elif score > 80:
        grade = "A(非常好)"
    elif score >= 70:
        grade = "B(良好)"
    else:
        grade = "F(不及格)"
    return grade

def save_scores(name, assign1, assign2, exam, score, grade):
    """
    此函数将结果存储到文本文件中。
    它会获取当前工作目录，然后创建一个名为 GradeScores 的目录（如果不存在）。
    所有记录都作为文本文件存储在此目录中。
    """
    try:
        # 获取当前工作目录
        current_path = os.getcwd()
        # print("当前工作目录：")
        # print(current_path)
        # 在当前路径上添加相对路径
        relative_path = "GradeScores"
        new_path = os.path.join(current_path, relative_path)
        # 如果目录不存在则创建
        if not os.path.exists(new_path):
            os.makedirs(new_path)
        new_path = new_path + '\\' + name + '.txt'
        print("成绩单位于：")
        print(new_path)
        with open(new_path, 'w') as file_object:
            file_object.write("***成绩单***")
            file_object.write("\n***课程名称：Python 入门***\n")
            file_object.write("=" * 50)
            file_object.write(f"\n 学生姓名：{name}")
            file_object.write(f"\n 作业一成绩：{assign1}")
            file_object.write(f"\n 作业二成绩：{assign2}")
            file_object.write(f"\n 考试成绩：{exam}")
            file_object.write(f"\n 最终得分：{score}")
            file_object.write(f"\n 等级/评语：{grade}")
    except FileNotFoundError as e:
        print(f"文件缺失。详细信息：{e}")
    except Exception as e:
        print(f"错误详情：{e}")

def main():
    """
    这是本应用程序的顶层函数。
    """
    try:
        student_name = input("请输入学生姓名：")
        assign1 = float(input("作业一成绩："))
        if assign1 > 50:
            raise ScoreExceedsError("作业一成绩不能大于 50 分。")
        assign2 = float(input("作业二成绩："))
        if assign2 > 50:
            raise ScoreExceedsError("作业二成绩不能大于 50 分。")
        exam = float(input("考试成绩："))
        if exam > 100:
            raise ScoreExceedsError("期末考试成绩不能大于 100 分。")
    except ValueError as e:
        print(f"输入无效。详细信息：{e}")
    except ScoreExceedsError as e:
        print(f"错误：{e}")
        print("下次请提供正确的输入！")
    except Exception as e:
        print(f"错误详情：{e}")
    else:
        final_score = calculate_grade(assign1, assign2, exam)
        print(f"最终得分：{final_score}")
        grade_score = make_grade(final_score)
        print(f"等级：{grade_score}")
        save_scores(student_name, assign1, assign2, exam, final_score, grade_score)

if __name__ == "__main__":
    main()
```