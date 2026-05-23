# 11. 文件及其他

到目前为止，我们主要使用的是位于解释器内部的几种数据结构。我们的程序与外部世界的交互主要通过 `input` 和 `print` 完成。在本章中，我们将更进一步，让我们的程序窥见一个更广阔的世界：文件和流的世界。本章中描述的函数和对象将使您能够在程序调用之间存储数据，并从其他程序处理数据。

## 打开文件

您可以使用 `open` 函数打开文件，该函数位于 `io` 模块中，但会自动为您导入。它只接受一个文件名作为其唯一必需的参数，并返回一个文件对象。假设您有一个名为 `somefile.txt` 的文本文件（可能是使用您的文本编辑器创建的），存储在当前目录中，您可以像这样打开它：

```
>>> f = open('somefile.txt')
```

您也可以指定文件的完整路径，如果它位于其他位置。如果您使用的是在路径中使用反斜杠的系统，您可以选择转义它们或使用原始字符串。

```
>>> f = open(r'C:\temp\somefile.txt')
```

但是，如果文件不存在，您将看到如下异常跟踪信息：

```
Traceback (most recent call last):
File "", line 1, in 
FileNotFoundError: [Errno 2] No such file or directory: 'somefile.txt'
```

如果您想通过向文件写入文本来 `创建` 文件，这并不完全令人满意。解决方案在于 `open` 的第二个参数。

### 文件模式

如果您只使用文件名作为 `open` 的参数，您将获得一个可以从中读取的文件对象。如果您想向文件写入，您必须明确地声明，提供 `模式`。`open` 函数的模式参数可以有几个值，如表 11-1 所示。

表 11-1

`open` 函数模式参数的常见值

| **值** | **描述** |
| --- | --- |
| `'r'` | 读取模式（默认） |
| `'w'` | 写入模式 |
| `'x'` | 独占写入模式 |
| `'a'` | 追加模式 |
| `'b'` | 二进制模式（添加到其他模式） |
| `'t'` | 文本模式（默认，添加到其他模式） |
| `'+'` | 读写模式（添加到其他模式） |

显式指定读取模式与不提供模式字符串的效果相同。写入模式允许您向文件写入，如果文件不存在，则会创建文件。`独占` 写入模式更进一步，如果文件已存在，则会引发 `FileExistsError`。如果您以写入模式打开现有文件，现有内容将被删除，或`截断`，并从文件开头重新开始写入；如果您想只在现有文件末尾继续写入，请使用追加模式。

`'+'` 可以添加到任何其他模式中，以表示允许读取和写入。例如，当打开一个用于读写文本文件时，可以使用 `'r+'`。（为了使其有用，您可能还需要使用 `seek`；请参阅本章后面的“随机访问”侧边栏。）请注意，`'r+'` 和 `'w+'` 之间存在一个重要的区别：后者将截断文件，而前者不会。

默认模式是 `'rt'`，这意味着您的文件被视为编码的 Unicode 文本。解码和编码将自动执行，默认编码为 UTF-8。可以使用 `encoding` 和 `errors` 关键字参数设置其他编码和 Unicode 错误处理策略。（有关 Unicode 的更多信息，请参阅第 1 章。）还有一些自动转换换行符。默认情况下，行以 `'\n'` 结尾。在读取时，其他行结束符（`'\r'` 或 `'\r\n'`）会自动替换。在写入时，`'\n'` 将被替换为系统的默认行结束符（`os.linesep`）。

通常，Python 使用所谓的 `通用换行符模式`，其中任何有效的换行符（`'\n'`、`'\r'` 或 `'\r\n'`）都被识别，例如，通过后面的 `readlines` 方法。如果您想保持此模式但想防止自动转换为和从 `'\n'`，您可以在 `newline` 关键字参数中提供一个空字符串，例如 `open(name, newline='')`。如果您想指定只有 `'\r'` 或 `'\r\n'` 被视为有效的行结束符，请提供您首选的行结束符。在这种情况下，在读取时不会转换行结束符，但在写入时，`'\n'` 将被替换为适当的行结束符。

如果您的文件包含 `非文本` 二进制数据，例如音频剪辑或图像，您当然不希望执行任何这些自动转换。在这种情况下，您只需使用二进制模式（例如 `'rb'`）来关闭任何特定于文本的功能。

还有一些其他更高级的可选参数，用于控制缓冲区并更直接地与文件描述符一起工作。请参阅 Python 文档，或在交互式解释器中运行 `help(open)` 以获取更多信息。

## 基本文件方法

现在您已经知道如何打开文件。下一步是做一些有用的操作。在本节中，您将了解一些基本文件对象的方法，以及一些其他 `类似文件` 对象，有时称为 `流`。类似文件对象是指支持一些与文件相同的方法的对象，最值得注意的是读取或写入或两者都支持。`urlopen` 返回的对象（请参阅第 14 章）是此类的一个好例子。它们支持 `read` 和 `readline` 等方法，但不支持 `write` 和 `isatty` 等方法。

### 三个标准流

在第 10 章中，关于 `sys` 模块的章节中，我提到了三个标准流。这些是类似文件对象，您可以将您学到的关于文件的大部分内容应用于它们。

数据输入的标准来源是 `sys.stdin`。当程序从标准输入读取时，您可以通过键入文本来提供文本，或者您可以使用 `管道` 将其与另一个程序的标准输出链接起来，如“管道输出”部分所示。

您提供给 `print` 的文本将出现在 `sys.stdout` 中。`input` 的提示也将出现在那里。写入 `sys.stdout` 的数据通常会出现在您的屏幕上，但可以使用管道将其重定向到另一个程序的标准输入，如前所述。

错误消息（例如堆栈跟踪）将写入 `sys.stderr`，它与 `sys.stdout` 类似，但可以单独重定向。

### 读取和写入

文件最重要的功能是提供和接收数据。如果您有一个名为 `f` 的类似文件对象，您可以使用 `f.write` 写入数据，并使用 `f.read` 读取数据。与大多数 Python 功能一样，在用作数据的内容方面有一些灵活性，但基本类分别是 `str` 和 `bytes`，分别用于文本和二进制模式。

每次调用 `f.write(string)` 时，您提供的字符串将被写入到文件中，紧随之前写入的内容之后。

```
>>> f = open('somefile.txt', 'w')
>>> f.write('Hello, ')

>>> _ = f.write('World!')
>>> f.close()
```

请注意，我在完成文件后调用了 `close` 方法。您将在本章后面的“关闭文件”部分了解更多关于它的信息。读取同样简单。只需记住告诉流您想读取多少字符（或二进制模式中的字节）即可。以下是一个示例（继续我之前的地方）：

```
>>> f = open('somefile.txt', 'r')
>>> f.read(4)
'Hell'
>>> f.read()
'o, World!'
```

首先，我指定要读取的字符数（4），然后简单地读取文件的其余部分（通过不提供数字）。请注意，我可以从 `open` 调用中省略模式指定，因为 `'r'` 是默认值。

### 管道输出

在 bash 这样的 shell 中，你可以连续写几个命令，通过`管道`连接起来，如下例所示：

```
$ cat somefile.txt | python somescript.py | sort
```

在 Windows `CMD.exe`提示符中，你可以使用等效的命令，如下所示：

```
> type somefile.txt | python somescript.py | sort
```

这个管道由三个命令组成。

*   `cat somefile.txt`：这个命令简单地将文件`somefile.txt`的内容写入标准输出（`sys.stdout`）。
*   `python somescript.py`：这个命令执行 Python 脚本`somescript`。脚本可能从其标准输入读取，并将结果写入标准输出。
*   `sort`：这个命令从标准输入（`sys.stdin`）读取所有文本，按字母顺序排序，并将结果写入标准输出。

但是，这些管道字符（`|`）有什么作用，`somescript.py`又做了什么？管道将一个命令的标准输出链接到下一个命令的标准输入。聪明，对吧？所以你可以安全地猜测`somescript.py`从其`sys.stdin`（即`cat somefile.txt`写入的内容）读取数据，并将一些结果写入其`sys.stdout`（即`sort`获取数据的地方）。

列表 11-1 显示了一个简单的脚本（`somescript.py`），它使用了`sys.stdin`。列表 11-2 显示了文件`somefile.txt`的内容。

```
Your mother was a hamster and your
father smelled of elderberries.
```
Listing 11-2
包含一些无意义文本的文件

```
# somescript.py
import sys
text = sys.stdin.read()
words = text.split()
wordcount = len(words)
print('Wordcount:', wordcount)
```
Listing 11-1
一个简单的脚本，用于计算 `sys.stdin` 中的单词数

如果你执行`cat somefile.txt | python somescript.py`（或等效命令），你会得到以下结果：

```
Wordcount: 11
```

这个数字是文本文件 somefile.txt 中的单词数。

### 随机访问

在本章中，我将文件仅视为流——你可以从开始到结束严格按顺序读取数据。实际上，你也可以在文件中移动，只访问你感兴趣的部分（称为`随机访问`），通过使用两个文件对象方法`seek`和`tell`。

方法`seek(offset[, whence])`将当前位置（执行读取或写入的地方）移动到由`offset`和`whence`描述的位置。`offset`是字节（字符）计数。`whence`默认为`io.SEEK_SET`或`0`，这意味着偏移量从文件开始（偏移量必须为非负数）。`whence`也可以设置为`io.SEEK_CUR`或`1`（相对于当前位置移动；偏移量可以是负数）或`io.SEEK_END`或`2`（相对于文件末尾移动）。考虑以下示例：

```
>>> f = open('somefile.txt', 'w')
>>> _ = f.write('01234567890123456789')
>>> _ = f.seek(5)
>>> _ = f.write('Hello, World!')
>>> f.close()
>>> f = open("somefile.txt")
>>> f.read()
'01234Hello, World!89'
```

方法`tell()`返回当前文件位置，如下例所示：

```
>>> f = open("somefile.txt")
>>> f.read(3)
'012'
>>> f.read(2)
'34'
>>> f.tell()
```

### 读取和写入行

实际上，我到目前为止所做的是有点不切实际。我完全可以像读取字母一样读取流中的行。你可以使用`readline`方法读取单行（从你所在的位置开始，直到并包括遇到的第一个行分隔符的文本）。你可以使用此方法不带任何参数（在这种情况下，简单地读取并返回一行）或使用非负整数，然后是`readline`允许读取的最大字符数。所以如果`some_file.readline()`返回`'Hello, World!\n'`，那么`some_file.readline(5)`返回`'Hello'`。要读取文件的所有行并将它们作为列表返回，请使用`readlines`方法。

方法`writelines`是`readlines`的反义词：给它一个字符串列表（实际上，任何序列或可迭代对象），它将所有字符串写入文件（或流）。请注意，不会添加换行符；你需要自己添加。此外，没有`writeline`方法，因为你可以直接使用`write`。

### 关闭文件

你应该记得通过调用它们的`close`方法来关闭你的文件。通常，当你退出程序时（可能在此之前），文件对象会自动关闭，并且不关闭你从其中读取的文件并不是真的那么重要。然而，关闭这些文件不会有害，并且可能有助于避免在某些操作系统和设置中将文件无用地“锁定”以供修改。它还避免了使用系统可能有的任何打开文件配额。

你应该始终关闭你写入的文件，因为 Python 可能会`缓冲`（出于效率原因暂时存储在某个地方）你写入的数据，如果由于某种原因你的程序崩溃，数据可能根本不会写入文件。安全的方法是在完成文件后关闭它们。如果你想重置缓冲区并使你的更改在磁盘上的实际文件中可见，但又不希望关闭文件，你可以使用`flush`方法。但是请注意，`flush`可能不允许同时运行的程序由于锁定考虑而访问文件，这些考虑取决于你的操作系统和设置。每次你可以方便地关闭文件时，那都是首选。

如果你想确保你的文件已关闭，可以使用`try`/`finally`语句，并在`finally`子句中调用`close`。

```
# 在这里打开你的文件
try:
    # 向你的文件写入数据
finally:
    file.close()
```

实际上，有一种专门为这种情况设计的语句——`with`语句。

```
with open('somefile.txt') as somefile:
    do_something(somefile)
```

`with`语句让你打开一个文件并将其分配给一个变量名（在这种情况下，`somefile`）。然后你在语句的主体中向文件写入数据（也许还会做其他事情），当语句结束时，文件会自动关闭，即使这是由异常引起的。

### 上下文管理器

`with`语句实际上是一个相当通用的结构，允许你使用所谓的`上下文管理器`。上下文管理器是一个支持两个方法的对象：`__enter__`和`__exit__`。

`__enter__`方法不接受任何参数。它在进入`with`语句时被调用，并且返回值绑定到`as`关键字之后的变量。

`__exit__`方法接受三个参数：异常类型、异常对象和异常跟踪。它在离开方法时被调用（通过参数提供任何抛出的异常）。如果`__exit__`返回 false，则任何异常都会被抑制。

文件可以用作上下文管理器。它们的`__enter__`方法返回文件对象本身，而它们的`__exit__`方法关闭文件。有关此功能更详细的信息，请参阅 Python 参考手册中关于上下文管理器的描述。还可以查看 Python 库参考中的上下文管理器类型和`contextlib`部分。

### 使用基本文件方法

假设 `somefile.txt` 包含了列表 11-3 中的文本。你能用它做什么呢？

```
欢迎来到这个文件
这里除了
这首愚蠢的俳句
```
列表 11-3
一个简单的文本文件

让我们尝试你已知的方法，从 `read(n)` 开始。

```
>>> f = open("somefile.txt")
>>> f.read(7)
'欢迎来'
>>> f.read(4)
'到这个'
>>> f.close()
```

接下来是 `read()`：

```
>>> f = open("somefile.txt")
>>> print(f.read())
欢迎来到这个文件
这里除了
这首愚蠢的俳句
>>> f.close()
```

这里是 `readline()`：

```
>>> f = open("somefile.txt")
>>> for i in range(3):
...     print(str(i) + ':' + f.readline(), end='')
0:欢迎来到这个文件
1:这里除了
2:这首愚蠢的俳句
>>> f.close()
```

还有 `readlines()`：

```
>>> import pprint
>>> pprint.pprint(open("somefile.txt").readlines())
['欢迎来到这个文件\n', '这里除了\n', '这首愚蠢的俳句']
```

注意，在这个例子中，我依赖于文件对象自动关闭。现在让我们尝试写入，从 `write(string)` 开始。

```
>>> f = open('somefile.txt', 'w')
>>> _ = f.write('this\nis no\nhaiku')
>>> f.close()
```

运行此代码后，文件 `somefile.txt` 包含了列表 11-4 中的文本。

```
this
is no
haiku
```
列表 11-4
修改后的文本文件

最后，这里是 `writelines(list)`：

```
>>> f = open('somefile.txt')
>>> lines = f.readlines()
>>> f.close()
>>> lines[1] = "isn't a\n"
>>> f = open('somefile.txt', 'w')
>>> f.writelines(lines)
>>> f.close()
```

运行此代码后，文件包含列表 11-5 中的文本。

```
this
isn't a
haiku
```
列表 11-5
再次修改的文本文件

## 遍历文件内容

现在你已经看到了文件对象向我们提供的一些方法，并且你已经学会了如何获取这样的文件对象。文件上的一个常见操作是遍历其内容，在遍历过程中重复执行某些操作。有很多种方法可以做到这一点，你当然可以找到你最喜欢的方法并坚持下去。然而，其他人可能采取了不同的方法，为了理解他们的程序，你应该知道所有基本技术。

在本节的全部示例中，我使用一个虚构的函数 `process` 来表示对每个字符或行的处理。你可以随意实现它。这里有一个简单的例子：

```python
def process(string):
    print('Processing:', string)
```

更有用的实现可以执行诸如将数据存储在数据结构中、计算总和、使用 `re` 模块替换模式或添加行号等操作。

此外，为了尝试这些示例，你应该将变量 `filename` 设置为某个实际文件的名称。

### 逐字符（或字节）遍历

遍历文件内容的最基本（但可能最不常见）的方法之一是使用 `read` 方法在 `while` 循环中。例如，你可能想遍历文件中的每个字符（或在二进制模式下，每个字节）。你可以像列表 11-6 中所示那样做。如果你更愿意读取几个字符或字节的块，请向 `read` 提供所需长度。

```python
with open(filename) as f:
    char = f.read(1)
    while char:
        process(char)
        char = f.read(1)
# 列表 11-6
# 使用 read 遍历字符
```

这个程序之所以有效，是因为当你到达文件末尾时，`read` 方法返回一个空字符串，但在那之前，字符串始终包含一个字符（因此具有布尔值 true）。只要 `char` 为 true，你就知道你还没有完成。如果你在 IDLE 中执行此代码，你会得到如图 11-1 所示的结果。

![](img/118156_4_En_11_Fig1_HTML.jpg)

IDLE Shell 的屏幕截图表示 Python 版本、日期和其他详细信息位于顶部。文本文件的处理状态表示在底部。

图 11-1

在 IDLE 中使用 read 遍历字符

如你所见，我重复了赋值 `char = f.read(1)`，代码重复通常被认为是一件坏事。（懒惰是一种美德，记得吗？）为了避免这种情况，我们可以使用第 5 章中介绍的 `while True`/`break` 技巧。列表 11-7 显示了相应的代码。

```python
with open(filename) as f:
    while True:
        char = f.read(1)
        if not char: break
        process(char)
# 列表 11-7
# 以不同的方式编写循环
```

如果你在 IDLE 中执行此代码，你会得到如图 11-2 所示的结果。

如第 5 章所述，你不应该过多地使用 `break` 语句（因为它往往会使代码更难以理解）。即便如此，列表 11-7 中所示的方法通常比列表 11-6 中所示的方法更受欢迎，正是因为你避免了代码重复。

![](img/118156_4_En_11_Fig2_HTML.jpg)

屏幕截图在顶部显示了一段代码。单个句子中每个字符的处理状态表示在下面。

图 11-2

在 IDLE 中使用不同的方法执行

### 逐行遍历

当处理文本文件时，你通常对遍历文件中的 `行` 感兴趣，而不是每个单独的字符。你可以像处理字符一样轻松地这样做，使用前面在“读取和写入行”部分中描述的 `readline` 方法，如图 11-8 所示。

```python
with open(filename) as f:
    while True:
        line = f.readline()
        if not line: break
        process(line)
# 列表 11-8
# 在 while 循环中使用 readline
```

执行列表 11-8 中的代码，你会得到如图 11-3 所示的结果，其中你可以看到文件逐行读取。

![](img/118156_4_En_11_Fig3_HTML.jpg)

屏幕截图在顶部显示了一段代码。每个句子中每个单词的处理状态表示在下面。句子是 this isn't a haiku。

图 11-3

逐行读取文本文件的代码执行

### 阅读一切

如果文件不是太大，你可以直接一次性读取整个文件，使用不带参数的 `read` 方法（将整个文件作为字符串读取）或 `readlines` 方法（将文件读取为字符串列表，其中每个字符串都是一行）。列表 11-9 和 11-10 展示了以这种方式读取文件时遍历字符和行是多么容易。请注意，将文件内容读取到字符串或列表中，除了迭代之外，还可以用于其他事情。例如，你可能会对字符串应用正则表达式，或者你可能将行列表存储在某种数据结构中以供进一步使用。

```python
with open(filename) as f:
    for char in f.read():
        process(char)
```

执行列表 11-9 中的代码，你将得到如图 11-4 所示的结果。

![](img/118156_4_En_11_Fig4_HTML.jpg)

屏幕截图显示了顶部的一段代码。下面表示了句子中单个字符的处理状态。句子是“这不是一首俳句”。

图 11-4

使用非常简单的代码遍历文件中的字符

```python
with open(filename) as f:
    for line in f.readlines():
        process(line)
```

执行列表 11-10 中的代码，你将得到如图 11-5 所示的结果。

![](img/118156_4_En_11_Fig5_HTML.jpg)

屏幕截图显示了顶部的一段代码。下面提供了句子中单个单词的处理状态。句子是“这不是一首俳句”。

图 11-5

使用非常简单的代码遍历文件中的行

### 使用 fileinput 懒惰地遍历行

有时你需要遍历一个非常大的文件中的行，而 `readlines` 会使用太多内存。当然，你可以使用带有 `readline` 的 `while` 循环，但在 Python 中，当可用时，`for` 循环更可取。恰好在这种情况下，它们就在这里。你可以使用一种称为“懒惰行迭代”的方法——它之所以懒惰，是因为它只读取文件实际需要的部分（或多或少）。

你已经在第 10 章中遇到了 `fileinput`。列表 11-11 展示了你可以如何使用它。请注意，`fileinput` 模块负责打开文件。你只需要给它一个文件名。

```python
import fileinput as fi
for line in fi.input(filename):
    process(line)
```

### 文件迭代器

现在是所有技术中最酷（也是最常见）的技术的时候了。文件实际上是 `可迭代的`，这意味着你可以直接在 `for` 循环中使用它们来遍历它们的行。请参阅列表 11-12 中的示例。

```python
with open(filename) as f:
    for line in f:
        process(line)
```

在这些迭代示例中，我使用了文件作为上下文管理器，以确保我的文件被关闭。虽然这通常是一个好主意，但只要我不写入文件，这并不是绝对必要的。如果你愿意让 Python 处理关闭，你可以进一步简化示例，如列表 11-13 所示。在这里，我没有将打开的文件分配给变量（如我在其他示例中使用的变量 `f`），因此我没有明确关闭它的方法。

```python
for line in open(filename):
    process(line)
```

请注意，`sys.stdin` 是可迭代的，就像其他文件一样，所以如果你想遍历标准输入的所有行，你可以使用这种形式：

```python
import sys
for line in sys.stdin:
    process(line)
```

此外，你可以做所有你可以用迭代器做的一般事情，例如将它们转换为字符串列表（通过使用 `list(open(filename))`），这将简单地等同于使用 `readlines`。

```python
>>> f = open('somefile.txt', 'w')
>>> print('First', 'line', file=f)
>>> print('Second', 'line', file=f)
>>> print('Third', 'and final', 'line', file=f)
>>> f.close()
>>> lines = list(open('somefile.txt'))
>>> lines
['First line\n', 'Second line\n', 'Third and final line\n']
>>> first, second, third = open('somefile.txt')
>>> first
'First line\n'
>>> second
'Second line\n'
>>> third
'Third and final line\n'
```

在这个例子中，以下内容很重要：

*   我使用了 `print` 来写入文件。这会自动在我提供的字符串后添加换行符。
*   我在打开的文件上使用序列解包，将每一行放入一个单独的变量中。（这并不完全是常见做法，因为你通常不知道文件中的行数，但它展示了文件对象的“可迭代性”）
*   在写入后关闭文件，以确保数据被刷新到磁盘。（正如你所看到的，我在读取后没有关闭它。可能有些草率，但不是关键。）

## CSV 文件

到目前为止，你已经看到了如何打开、读取和写入通用文本文件，但还有许多专门用于处理特定文件格式的模块。在编程和数据存储中，最常用的文本文件格式之一是逗号分隔值（CSV）文件。这是一种用于表示表格数据的格式，常用于在不同应用程序之间交换数据，例如电子表格和数据库。该格式的最大吸引力在于其简单性。CSV 文件与其他文本文件没有太大区别，但内部具有表格结构。条目由分隔符字符分隔，默认情况下是逗号（`,`），但分号（`;`）也经常使用，制表符字符（在这种情况下，文件通常被称为 TSV 文件）也是如此。

无论如何，由逗号分隔的数据表示列，每行表示一行，从而形成表格结构。图 11-6 展示了一个示例。

![](img/118156_4_En_11_Fig6_HTML.jpg)

一个插图展示了一个包含 i d、水果名称、数量和价格详情的表格，指向右侧的屏幕截图。文件名 fruits dot c s v 和文件路径在屏幕顶部标出。底部，提供的详情与表格一样，由逗号分隔。

图 11-6

CSV 文件中数据的表格结构

在 Python 中，你可以通过使用一个名为 `csv` 的专用模块来处理 CSV 文件。例如，要创建如图 11-6 所示的 CSV 文件，你可以使用列表 11-14 中的代码。

```python
import csv
data = [['id', 'fruit', 'amount', 'price'],
        ['0124', 'apples', 12, 2.3],
        ['0233', 'pineapples', 4, 4.4],
        ['0525', 'strawberries', 16, 6.2], ]
with open('fruits.csv', 'w', newline='') as file_csv:
    writer = csv.writer(file_csv)
    writer.writerows(data)
# 列表 11-14
# 写入新的 CSV 文件
```

运行列表 11-4 中的代码将在你的工作目录中创建一个 `fruits.csv` 文件。读取其内容同样简单。列表 11-15 包含必要的代码。

```python
with open('fruits.csv', 'r') as file_csv:
    reader = csv.reader(file_csv)
    data_read = list(reader)
from pprint import pprint
pprint(data_read)
# 列表 11-15
# 读取新的 CSV 文件
```

运行代码将得到以下结果，它是一个包含 CSV 文件中所有数据的列表：

```
[['id', 'fruit', 'amount', 'price'],
 ['0124', 'apples', '12', '2.3'],
 ['0233', 'pineapples', '4', '4.4'],
 ['0525', 'strawberries', '16', '6.2']]
```

为了总结处理 CSV 文件的主题，你将看到一些在列表 11-16 中显示的代码，我们将更改文件中包含的其中一个值。为此，你必须首先加载文件的内容，然后根据列名和行中的参考值执行要修改的值的搜索。例如，我们想更改菠萝的数量。

```python
fieldnames = ''
with open('fruits.csv', 'r') as file:
    reader = csv.DictReader(file)
    fieldnames = reader.fieldnames
    rows = list(reader)
    for row in rows:
        if row['fruit'] == 'pineapples':
            row['amount'] = '6'
with open('fruits.csv', 'w', newline='') as file:
    writer = csv.DictWriter(file, fieldnames=fieldnames)
    writer.writeheader()
    writer.writerows(rows)
# 列表 11-16
# 在 CSV 文件中修改值
```

你可以在代码中注意到，在这种情况下，提取第一行非常重要，其中包含标题的 `fieldnames` 变量，然后将其重写在修改后的 CSV 文件中，因为后者将被完全覆盖。运行代码将在图 11-7 所示的 `fruits.csv` 文件中更新菠萝的数量。

![](img/118156_4_En_11_Fig7_HTML.jpg)

一个屏幕截图表示文件名 fruits dot c s v 和其在顶部的位置。i d、水果名称、数量和价格详情在工作区域中提供。详情由逗号分隔。

图 11-7

修改后的 CSV 文件

## XML 文件

如果 CSV 文件适合包含表格形式的数据，那么 XML 文件则专门用于包含层次结构形式的数据。可扩展标记语言（XML）是一种用于存储和交换结构化数据的标记语言。它由万维网联盟（W3C）开发，常用于以层次方式表示数据，这使得以人类和机器都可读的格式存储和传输复杂信息变得更容易。

图 11-8 展示了一个简单的 XML 文件示例。

![](img/118156_4_En_11_Fig8_HTML.jpg)

一个 x m l 文件的屏幕截图表示了两种水果，苹果和梨的详情。文件展示了家庭和商店的不同数量。

图 11-8

一个示例 XML 文件

为了处理此类文件，有一个名为 `xml` 的专用模块。此模块提供了一系列工具来创建层次标签结构。这些标签从层次结构的根开始逐个创建。对于每个定义的标签，你将能够定义属性和内容值。在列表 11-17 中，你可以找到创建如图 11-8 所示的 `fruits.xml` 文件结构的代码。

```python
import xml.etree.ElementTree as ET

# 创建 XML 结构
root = ET.Element('fruits')
fruit1 = ET.SubElement(root, 'fruit')
fruit1.set('name','apples')
home1 = ET.SubElement(fruit1, 'location')
home1.set('type','home')
amount_home1 = ET.SubElement(home1, 'amount')
amount_home1.text = '14'
shop1 = ET.SubElement(fruit1, 'location')
shop1.set('type','shop')
amount_shop1 = ET.SubElement(shop1, 'amount')
amount_shop1.text = '6'
fruit2 = ET.SubElement(root, 'fruit')
fruit2.set('name','pears')
home2 = ET.SubElement(fruit2, 'location')
amount_home2 = ET.SubElement(home2, 'amount')
amount_home2.text = '11'
home2.set('type','home')
shop2 = ET.SubElement(fruit2, 'location')
shop2.set('type','shop')
amount_shop2 = ET.SubElement(shop2, 'amount')
amount_shop2.text = '8'

# 创建 XML 树
tree = ET.ElementTree(root)

# 将树写入 XML 文件
tree.write("fruits.xml")
```

列表 11-17
创建具有层次内容的 XML 文件

通过运行列表 11-18 中的代码，将在你的工作目录中创建一个 `fruits.xml` 文件。

提示

使用浏览器查看 XML 文件的内容是一个好方法。树以缩进显示每个级别，并且可以在任何级别最小化标签以隐藏较低级别的内容，从而只显示相关部分。

现在我们已经有一个包含层次数据的 XML 文件，我们可以使用列表 11-18 中报告的代码读取内容。

```python
import xml.etree.ElementTree as ET
tree = ET.parse('fruits.xml')
root = tree.getroot()
def print_element(element, indent=""):
    print(f"{indent}Tag: {element.tag}, Attributes: {element.attrib}, Text: {element.text}")
    for child in element:
        print_element(child, indent + " ")
print_element(root)
```

列表 11-18
读取 XML 文件的内容

运行代码将给出以下结果：

```
Tag: fruits, Attributes: {}, Text: None
Tag: fruit, Attributes: {'name': 'apples'}, Text: None
Tag: location, Attributes: {'type': 'home'}, Text: None
Tag: amount, Attributes: {}, Text: 14
Tag: location, Attributes: {'type': 'shop'}, Text: None
Tag: amount, Attributes: {}, Text: 6
Tag: fruit, Attributes: {'name': 'pears'}, Text: None
Tag: location, Attributes: {'type': 'home'}, Text: None
Tag: amount, Attributes: {}, Text: 11
Tag: location, Attributes: {'type': 'shop'}, Text: None
Tag: amount, Attributes: {}, Text: 8
```

XML 文件通常不会这么小。它们通常具有非常复杂的结构，包含多层嵌套的层次结构，以及多个属性，其中并非所有属性都有值。然而，`xml` 模块非常强大，提供了一系列用于不同任务的工具。例如，如果我们想修改标签树中的特定值，有一个 `find` 方法接受一个搜索路径作为参数。这是一个类似于在文件系统中使用的字符串，但也可以接受属性描述。这个最后的功能可以用来避免如果你只使用标签可能会得到冗余的结果。在列表 11-19 中，我们有一些示例代码来说明这一点。

```python
import xml.etree.ElementTree as ET
tree = ET.parse('fruits.xml')
root = tree.getroot()
element = root.find(".//fruit[@name='pears']/location[@type='shop']/amount")
if element is not None:
    element.text = '0'
tree.write('fruits.xml')
```

Listing 11-19
在 XML 文件中查找特定元素并修改其值

运行此代码，你将得到如图 11-9 所示的更新后的 XML 文件。只有梨的数量已被修改。

![](img/118156_4_En_11_Fig9_HTML.jpg)

一个 x m l 文件的截图显示了家庭和商店中苹果和梨的不同数量。商店位置的 0 个梨的数量在文件底部突出显示。

图 11-9

XML 文件中的修改值

## HTML 文件

XML 是一个非常通用、可扩展的语言，其中可以自由发明标签。与 XML 有相关血统但具有固定、定义良好的标签集的特定格式是 HTML（超文本标记语言）。XML 文件的内容可以在浏览器中很好地查看，这并非巧合。事实上，这些是理解此类语言非常强大和高效的工具。XML 和 HTML 都是 SGML 的后代（XML 以其定义）。HTML 的早期版本在技术上是以 XML 的术语定义的，但当前版本不是。HTML 是一种用于创建和结构化 Web 内容的标记语言，它以 .xhtml 文件的形式保存或动态生成。

作为一个工作示例，我们可以使用本章开头看到的工具生成并读取一个简单的 HTML 文件，如图 11-20 中的代码所示。

```python
with open('example.xhtml', 'w') as file_html:
    file_html.write("""
<html>
<head>
    <title>Document</title>
</head>
<body>
    <h1>Hello! This is an example</h1>
    <p>This is a paragraph of the HTML page.</p>
</body>
</html>
""")
with open('example.xhtml', 'r') as file_reading:
    content_html = file_reading.read()
    print(content_html)
```

Listing 11-20
创建和读取 HTML 文件

运行此代码，你将得到 HTML 文件的确切内容。

```
<html>
<head>
    <title>Document</title>
</head>
<body>
    <h1>Hello! This is an example</h1>
    <p>This is a paragraph of the HTML page.</p>
</body>
</html>
```

也有用于处理 HTML 文件的工具。其中之一是 BeautifulSoup4。要安装它，请在终端中运行以下命令：

```
$ pip install beautifulsoup4
```

此模块允许我们在 HTML 文件中执行各种操作，直接对特定的标签、属性或值进行操作。在列表 11-21 中有向现有 HTML 页面添加具有特定内容的 `<div>` 标签的代码。

```python
from bs4 import BeautifulSoup

# 读取现有的 HTML 文件
with open('example.xhtml', 'r') as file_reading:
    content_html = file_reading.read()

# 创建一个 BeautifulSoup 对象
soup = BeautifulSoup(content_html, 'html.parser')

# 向 body 添加一个新的标签
new_tag = soup.new_tag('div')
new_tag.string = 'This is the new tag!'
soup.body.append(new_tag)

# 将更新的 HTML 写入一个新的文件
with open('example_updated.xhtml', 'w') as file_writing:
    file_writing.write(str(soup))
```

Listing 11-21
向 HTML 文件添加标签及其内容

在新生成的 HTML 文件 example.xhtml 上运行此代码，我们将得到如图 11-10 所示的结果。

![](img/118156_4_En_11_Fig10_HTML.jpg)

一个截图显示了右侧的 h t m l 代码片段，突出显示 h 1、段落和 d i v 标签内的文本。在左侧提供了不同格式和样式的相应标签的文本。

图 11-10

浏览器显示的更新后的 HTML 文件及其源代码

## JSON 文件

我们已经看到了包含表格或树形结构数据的文本文件。JSON（JavaScript 对象表示法）文件包含类似于 Python 列表和字典的结构化文本数据。也有针对此格式的特定模块，称为 `json`。列表 11-22 包含一个使用此模块创建小型 JSON 文件的非常简单的示例。要安装模块，您可以在终端中输入以下命令：

```python
import json
data = {'name': 'John Smith', 'age': 30, 'city': "Rome"}
with open("file.json", "w") as file_json:
    json.dump(data, file_json)
```

Listing 11-22
创建 JSON 文件

```
$ pip install json
```

要读取新创建的 JSON 文件的全部内容，您可以使用列表 11-23 中的代码。

```python
import json
with open("file.json", "r") as file_json:
    data = json.load(file_json)
    print(data)
```

Listing 11-23
读取 JSON 文件

运行此代码，您将得到 JSON 文件的内容作为结果。

```
{"name": "John Smith", "age": 30, "city": "Rome"}
```

与上述其他模块不同，json 仅用于通用地加载和写入文件内容。一旦加载了 JSON 文件的内容，返回的值可以像正常的 Python 字典、列表、数字或字符串一样使用。一旦修改，它可以再次保存为 JSON 文件。

JSON 是语言无关的，并在各种环境中使用，包括 Web 开发、API、应用程序配置，甚至在某些 NoSQL 数据库中的数据存储。它还常用于基于 REST（表示状态传输）的 API，在客户端和服务器之间传输数据。

## Apache Parquet

最近最受欢迎的格式之一是 Apache Parquet，这是一种针对数据分析优化的列式存储格式。它通常用于数据工程和大数据环境中。以下是一个 Parquet 文件可能结构的简化示例。

假设我们有一组表格数据，表示有关人员的信息，包括“姓名”、“年龄”和“城市”等列。Parquet 文件的结构可能如下所示：

```
root
|-- Name: string (nullable = true)
|-- Age: integer (nullable = true)
|-- City: string (nullable = true)
```

这表示 Parquet 文件包含一个具有三个列的表：“姓名”为字符串类型，“年龄”为整数类型，“城市”为字符串类型。当您使用 Parquet 特定的工具或库探索或描述文件时，通常会看到这种 Parquet 文件结构信息。

Parquet 格式是列式的，这意味着数据是按列而不是按行组织的。这为某些分析操作提供了性能优势，尤其是在您只需要选择数据的一小部分列时。

需要注意的是，Parquet 文件中的实际数据表示是二进制格式，并针对压缩和读写效率进行了优化。上面提供的结构描述更多的是数据的语义表示，而不是 Parquet 文件中数据的物理表示。

对于这种新型数据，有一个名为 pyarrow 的特定模块。您可以使用以下命令从终端安装它：

```
$ pip install pyarrow
```

一旦您下载并安装了`pyarrow`模块，您就可以运行第 11-24 节中所示的示例代码。在它里面，定义了一个简单的字典，然后将其保存到 Parquet 文件中。格式的转换是隐式发生的。

```python
import pyarrow as pa
import pyarrow.parquet as pq
data = [
    {'name': 'Alice', 'age': 25},
    {'name': 'Bob', 'age': 30},
    {'name': 'Charlie', 'age': 35}
]
data_structured = {col: [row[col] for row in data] for col in data[0]}
table = pa.table(data_structured)
pq.write_table(table,'file.parquet')
```

Listing 11-24
在 Parquet 文件中写入数据

代码执行后，在您的当前工作目录中会生成一个新的 file.parquet 文件。现在您可以使用第 11-25 节中包含的代码读取您刚刚创建的文件的内容。

```python
import pyarrow as pa
import pyarrow.parquet as pq
table = pq.read_table('file.parquet')
compress_data = {col: table[col].to_pylist() for col in table.column_names}
data = [dict(zip(compress_data.keys(), row)) for row in zip(*compress_data.values())]
print(data)
```

Listing 11-25
在 Parquet 文件中读取数据

运行此代码后，将打印出我们最初保存的相同字典：

```
[{'name': 'Alice', 'age': 25}, {'name': 'Bob', 'age': 30}, {'name': 'Charlie', 'age': 35}]
```

在这个例子中，字典列表被转换为列表字典，然后用于创建 pyarrow 表。将此表写入 Parquet 文件后，从 Parquet 文件中读取表，并将数据转换回字典列表。

## 摘要

在本章中，您了解了如何通过文件和类似文件的对象与环境交互，这是 Python 中 I/O 最重要的技术之一。以下是本章的一些亮点：

*   类似文件的对象：类似文件的对象是一个（非正式地）支持一组方法的对象，例如`read`和`readline`（以及可能的`write`和`writelines`）。
*   打开和关闭文件：您可以使用`open`函数通过提供文件名来打开一个文件。如果您想确保文件已关闭，即使发生错误，您也可以使用`with`语句。
*   模式和文件类型：当打开文件时，您还可以提供一种模式，例如`'r'`用于读取模式或`'w'`用于写入模式。通过在模式后附加`'b'`，您可以以二进制文件打开文件，关闭 Unicode 编码和新行替换。
*   标准流：`sys`模块中的三个标准文件（`stdin`、`stdout`和`stderr`）是类似文件的对象，它们实现了 UNIX 标准 I/O 机制（在 Windows 中也可用）。
*   读取和写入：您使用`read`方法从文件或类似文件的对象中读取。您使用`write`方法写入。
*   读取和写入行：您可以使用`readline`和`readlines`从文件中读取行。您可以使用`writelines`写入文件。
*   遍历文件内容：有许多遍历文件内容的方法。最常见的是遍历文本文件的行，您可以通过简单地遍历文件本身来实现这一点。还有其他方法，例如使用`readlines`，这些方法与 Python 的较旧版本兼容。
*   专用文件格式：有几种专用文件格式，Python 中有相应的模块，例如 CSV、XML、HTML、JSON 和 Apache Parquet。

### 本章新函数

| 函数 | 描述 |
| --- | --- |
| `open(name, ...)` | 打开一个文件并返回一个文件对象 |

### 接下来是什么？

现在您已经知道如何通过文件与环境交互，但如何与用户交互呢？到目前为止，我们只使用了`input`和`print`，除非用户在文件中写入程序可以读取的内容，否则您实际上没有其他创建用户界面的工具。下一章将改变这种情况，我将介绍图形用户界面（GUI），包括窗口、按钮和文本字段等。

脚注 1