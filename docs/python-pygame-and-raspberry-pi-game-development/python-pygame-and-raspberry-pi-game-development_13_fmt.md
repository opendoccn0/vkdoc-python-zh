# 13. 文件输入与输出

能够从磁盘保存和加载文件是游戏开发的重要环节。关卡、玩家精灵等资源都是从磁盘存储的文件中加载的。游戏进度会被保存到磁盘，以便玩家从上次游戏处继续游玩。

在本节中，我们将学习文件输入输出的基础知识，并介绍一种存储有序数据的方法，类似于我们在第 7 章介绍的字典容器。

要保存和加载数据，脚本必须导入`os`（Operating System 的缩写）模块才能访问磁盘上的文件。

## 从磁盘读取文件

以下程序从磁盘读取自身源代码并显示到屏幕上：

```python
import os
f = open('readmyself.py', 'r')
for line in f:
    print(line)
f.close() # 始终记得关闭打开的文件
```

`open`关键字的第一个参数是要访问的文件，第二个参数是访问模式：

*   `'r'` – 读取文件内容

*   `'w'` – 向文件写入数据

*   `'a'` – 向文件追加数据（在现有文件末尾添加内容）

默认模式为`'r'`（读取），因此本例中可以省略该参数。最后，这仅适用于文本模式。这意味着如果传入`'\n'`，它将被转换为平台特定的换行符。在 UNIX 和 Raspbian 系统中是`'\n'`，但在 Windows 系统中是`'\r\n'`。

你可以在访问模式参数中添加`'b'`（例如`'rb'`或`'wb'`）来指定二进制模式。此模式通常用于图像或复杂存档数据等场景。

`open`关键字返回一个文件对象。我们可以用它来从文件读取信息或写入数据，具体取决于我们的需求。

> *不要忘记对打开的任何文件调用 `close()`！*

将程序保存为`pygamebook`文件夹内`ch13`子文件夹中的`readmyself.py`，然后运行。程序会显示内容，但每行代码之间会出现空行：

```python
import os
f = open('readmyself.py', 'r')
for line in f:
    print(line)
f.close()
```

文件中并没有这些空行，那么它们从何而来？实际上，在磁盘上每行都以`'\n'`（换行符）结尾，而`print`关键字会添加自己的换行符，从而产生了这些空行。

要解决这个问题，可以在每个`print`语句中添加`.rstrip('\n')`，如下所示：

```python
print(line.rstrip('\n'))
```

`rstrip()`函数返回字符串的副本，其中所有指定的字符已从字符串末尾移除（剥离）。默认情况下会移除所有空白字符，但本例中我们只想移除"换行"字符。

## 向文件写入数据

向文件写入文本需要使用文件对象的`write`方法。以下程序获取一个高分列表并将其写入文本文件。

```python
players = ['Anna,10000', 'Barney,9000', 'Jane,8000', 'Fred,7000']
```

该列表包含玩家姓名及其分数，用逗号分隔。

```python
f = open('highscores.txt', 'w')
```

文件以"写入"模式打开，因为我们要向文件发送数据。文件名可以任意命名，但应具有实际意义，甚至不必以`.txt`结尾。

```python
for p in players:
    f.write(p + '\n')
```

循环遍历列表中的所有值，并调用文件对象的`write`方法，传入列表项后跟`'\n'`。如果不添加换行符，所有姓名和分数将挤在同一行中。

```python
f.close()
```

使用完文件后必须始终记得关闭它。在编写文件读写代码时，我总是先写`open`和`close`行，然后再编写对文件的具体操作代码。这样我就永远不会忘记关闭文件。

在磁盘上找到`highscores.txt`文件，输入以下命令：

```bash
$ more highscores.txt
```

你应该看到以下输出：

```
Anna,10000
Barney,9000
Jane,8000
Fred,7000
```

虽然这是我们想要的结果，但数据的内部结构是错误的。我们通常不会将玩家姓名和分数存储为单个字符串，而是使用某种容器来存储。

## 将容器读写至文件

将复杂数据读写至文件有两种方法。第一种方法将演示手动编写自定义格式。第二种方法将使用 JSON 格式来组织数据，以便在文件中保持数据结构。

将内存中的数据写入文件称为**序列化**，而将文件中的数据读回内存称为**反序列化**。将数据写入磁盘的代码称为序列化器，从磁盘读取数据的代码称为反序列化器。我们将先学习编写自己的序列化器和反序列化器，然后使用 Python 提供的 JSON 库，更轻松地将复杂数据读写至磁盘。

> *将内存中的数据写入文件称为序列化*

> *将文件中的数据读入内存称为反序列化*

通常，当你拥有专有的数据结构或格式，或者想要混淆（打乱和搅乱）存储内容以隐藏游戏数据、防止潜在黑客攻击时，你会编写自己的序列化方法。

### 编写你自己的序列化器

玩家及其分数是相关联的，但不应将它们存储在一个单独的字符串中。相反，高分表将是一个字典，包含玩家姓名（键）及其分数（值）：

```python
players = { 'Anna': 10000, 'Barney': 9000, 'Jane': 8000, 'Fred': 7000 }
```

我们可以使用`for`关键字遍历字典中的值，并依次获取每个元素的键。有了键，我们就可以像这样解锁对应的值：

```python
for p in players:
    print(p, players[p])
```

这将显示以下（几乎熟悉的）输出：

```
Anna 10000
Barney 9000
Jane 8000
Fred 7000
```

创建一个名为`serializer.py`的新程序，并输入以下代码：

```python
def serialize(fileName, players):
    f = open(fileName, 'w')
    for p in players:
        f.write(p + ',' + str(players[p]) + '\n')
    f.close()
```

序列化方法接受两个参数。第一个参数是高分表将要写入的文件名，第二个参数是包含玩家姓名和分数的字典。将分数包裹在`str()`函数内可以将值转换为字符串，以便我们使用字符串拼接（将两个或多个字符串连接在一起）。

```python
players = { 'Anna': 10000, 'Barney': 9000, 'Jane': 8000, 'Fred': 7000 }
serialize('highscores.txt', players)
```

`players`字典在调用`serialize`函数之前创建——函数内部也无需添加`global`，因为代码不会更改`players`字典，并且我们将其作为参数传递。

这为我们提供了之前拥有的格式，因为相同的信息被写入了文件：

```
Anna,10000
Barney,9000
Jane,8000
Fred,7000
```

现在，我们如何将数据从文件读回内存呢？

### 编写你自己的反序列化器

反序列化有一个难点，因为数据是字符串格式——毕竟我们写入的是字符串文件——并且姓名和分数由逗号 (,) 分隔。逗号分隔值非常常见，有一个名为`split()`的函数可以使分隔字符串值更容易。分割字符串会返回一个字符串数组：

`'my,string,here'`将被分割成`[ 'my', 'string', 'here' ]`

为了确保我们的分数以正确的数据类型存储，使用了`int()`函数。综合以上所有内容，我们的反序列化函数如下所示：

```python
def deserialize(fileName, players):
    f = open(fileName, 'r')
    for entry in f:
        split = entry.split(',')
        name = split[0]
        score = int(split[1])
        players[name] = score
```

该函数接受两个参数；第一个是包含高分数据的文件名，第二个是玩家字典。

从文件中逐行读取内容，并使用逗号 (,) 作为分隔符调用`split()`函数。这将把值分割成玩家姓名和分数。然后向字典中添加一个条目，其中姓名是键，分数的整数版本是值。

```python
players = { }
deserialize('highscores.txt', players)
print(players)
```

`players`变量被设置为一个空字典。调用函数并显示内容：

```
{'Anna': 10000, 'Barney': 9000, 'Jane': 8000, 'Fred': 7000}
```

## JSON

JSON 代表 JavaScript 对象表示法，是系统之间序列化和反序列化数据以进行存储或网络传输的常见方式。JSON 对象的格式与 Python 字典的外观非常相似。事实上，它们几乎完全相同。这是高分表格式化为 JSON 字符串的样子：

```json
{"Anna": 10000, "Barney": 9000, "Jane": 8000, "Fred": 7000}
```

很神奇，对吧！？

Python 提供了 `json` 模块，通过 `json` 对象的 `dump()` 和 `load()` 方法，使读写 JSON 对象更加容易。

要使用 JSON，你必须在程序顶部与其他导入语句一起添加以下行：

```python
import json
```

### JSON 序列化

JSON 序列化只需一行代码即可完成。回顾之前的序列化器，我们可以重写 `serialize()` 函数：

```python
import json
def serialize(fileName, players):
    f = open(fileName, 'w')
    json.dump(players, f)
    f.close()
```

我们无需编写自己的格式，而是让 `json` 对象来完成繁重的工作。`dump()` 方法将对象（无论它是什么）以 JSON 格式的字符串写入文件 `f`。

```python
players = { 'Anna': 10000, 'Barney': 9000, 'Jane': 8000, 'Fred': 7000 }
serialize('jsonhiscore.txt', players)
```

调用 `serialize()` 方法的部分没有改变；它仍然传入两个值，但这次我更改了文件的位置。函数真是方便！

要查看文件内容：

```bash
$ more jsonhiscore.txt
```

这将显示以下内容：

```json
{"Anna": 10000, "Barney": 9000, "Jane": 8000, "Fred": 7000}
```

### JSON 反序列化器

`deserialize()` 函数将略有变化，因为我们将返回 `player` 字典，因此不需要将其作为参数传入。`deserialize()` 方法程序如下所示：

```python
import json
def deserialize(fileName):
    f = open(fileName, 'r')
    players = json.load(f)
    f.close()
    return players
```

调用 `json` 对象的 `load()` 方法，并传入文件句柄。此函数获取文件的字符串内容，并构建相应的 Python 数据结构。该函数的输出存储在变量 `players` 中，并返回给调用者。

```python
players = deserialize('jsonhiscore.txt')
print (players)
```

在函数调用处，我们可以看到 `deserialize()` 方法减少了一个参数，但增加了一个返回值。返回值是一个字典，这由 `print()` 的输出所证明：

```python
{'Anna': 10000, 'Barney': 9000, 'Jane': 8000, 'Fred': 7000}
```

### 处理错误

文件访问有时可能是一项棘手的操作，因为文件可能被系统（如病毒扫描程序）锁定，或者你期望存在的文件可能并不存在。为了处理这种情况，你可以使用结构化错误处理（简称 SEH）。你的程序不会崩溃，但你应该优雅地处理这一事件。

在“ch13”文件夹中创建一个名为“filenotfound.py”的新程序。它演示了一个可用于判断文件是否存在的函数。该函数尝试读取文件。如果成功，函数返回 `True`，否则返回 `False`：

```python
import os
def fileExists(fileName):
    try:
        f = open(fileName, 'r')
        f.close()
        return True
    except IOError:
        return False
```

我们想要“尝试”执行的代码被放置在“try”块中。如果出现问题，则运行“except”块中的代码。“try”块中的代码一旦遇到问题就会停止执行，因此如果你在其中进行了大量处理，部分代码可能不会执行，所以最好让“try”块尽可能简短。

```python
print (fileExists('filenotfound.py'))
print (fileExists('this-does-not-exist.txt'))
```

该程序的输出为：

```python
True
False
```

### 结论

你现在应该了解如何读取和写入文件了。请记住在操作完成后关闭文件。不要不必要地长时间保持文件打开状态；只需打开它，完成所需操作，然后尽快关闭它。

序列化是将内存中变量的内容写入磁盘文件的过程。负责写入磁盘的代码称为序列化器。反序列化则是读取磁盘文件内容并从中构建内存中对象的过程。负责从磁盘读取数据的代码称为反序列化器。

你可以编写自己的序列化/反序列化方法，但使用像 JSON 这样的预定义格式来执行这些操作通常更简单。

磁盘访问有时容易出错，因为你正在调用操作系统。偶尔文件可能正在被使用，你将无法访问它。请务必使用结构化错误处理（简称 SEH）来安全地访问文件。