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

上下文管理器

`with`语句实际上是一个相当通用的结构，允许你使用所谓的*上下文管理器*。上下文管理器是一个支持两个方法的对象：`__enter__`和`__exit__`。

`__enter__`方法不接受任何参数。它在进入`with`语句时被调用，并且返回值绑定到`as`关键字之后的变量。

`__exit__`方法接受三个参数：异常类型、异常对象和异常跟踪。它在离开方法时被调用（通过参数提供任何抛出的异常）。如果`__exit__`返回 false，则任何异常都会被抑制。

文件可以用作上下文管理器。它们的`__enter__`方法返回文件对象本身，而它们的`__exit__`方法关闭文件。有关此功能更详细的信息，请参阅 Python 参考手册中关于上下文管理器的描述。还可以查看 Python 库参考中的上下文管理器类型和`contextlib`部分。



### 使用基本文件方法

假设 `somefile.txt` 包含了列表 11-3 中的文本。你能用它做什么呢？

```
欢迎来到这个文件
这里除了
这首愚蠢的俳句
列表 11-3
一个简单的文本文件
```

让我们尝试你已知的方法，从 `read(n)` 开始。

```
>>> f = open("somefile.txt'")
>>> f.read(7)
'欢迎'
>>> f.read(4)
' 到 '
>>> f.close()
```

接下来是 `read()`：

```
>>> f = open("somefile.txt'")
>>> print(f.read())
欢迎来到这个文件
这里除了
这首愚蠢的俳句
>>> f.close()
```

这里是 `readline()`：

```
>>> f = open("somefile.txt'")
>>> for I in range(3):
. . .        print(str(i) + ':' + f.readline(), end'")
0: 欢迎来到这个文件
1: 这里除了
2: 这首愚蠢的俳句
>>> f.close()
```

还有 `readlines()`：

```
>>> import pprint
>>> pprint.pprint(open("'somefile.txt'").readlines())
''欢迎来到这个文件\'',''这里除了\'',''这首愚蠢的俳句\'']
```

注意，在这个例子中，我依赖于文件对象自动关闭。现在让我们尝试写入，从 `write(string)` 开始。

```
>>> f = open('omefile.txt"', '""')
>>> _ = f.write('this\nis no\nhaiku')
>>> f.close()
```

运行此代码后，文件 `somefile.txt` 包含了列表 11-4 中的文本。

```
this
is no
haiku
列表 11-4
修改后的文本文件
```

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
列表 11-5
再次修改的文本文件
```

## 遍历文件内容

现在你已经看到了文件对象向我们提供的一些方法，并且你已经学会了如何获取这样的文件对象。文件上的一个常见操作是遍历其内容，在遍历过程中重复执行某些操作。有很多种方法可以做到这一点，你当然可以找到你最喜欢的方法并坚持下去。然而，其他人可能采取了不同的方法，为了理解他们的程序，你应该知道所有基本技术。

在本节的全部示例中，我使用一个虚构的函数 `process` 来表示对每个字符或行的处理。你可以随意实现它。这里有一个简单的例子：

```
def process(string):
print('Processing:', string)
```

更有用的实现可以执行诸如将数据存储在数据结构中、计算总和、使用 `re` 模块替换模式或添加行号等操作。

此外，为了尝试这些示例，你应该将变量 `filename` 设置为某个实际文件的名称。

### 逐字符（或字节）遍历

遍历文件内容的最基本（但可能最不常见）的方法之一是使用 `read` 方法在 `while` 循环中。例如，你可能想遍历文件中的每个字符（或在二进制模式下，每个字节）。你可以像列表 11-6 中所示那样做。如果你更愿意读取几个字符或字节的块，请向 `read` 提供所需长度。

```
with open(filename) as f:
char = f.read(1)
while char:
process(char)
char = f.read(1)
列表 11-6
使用 read 遍历字符
```

这个程序之所以有效，是因为当你到达文件末尾时，`read` 方法返回一个空字符串，但在那之前，字符串始终包含一个字符（因此具有布尔值 true）。只要 `char` 为 true，你就知道你还没有完成。如果你在 IDLE 中执行此代码，你会得到如图 11-1 所示的结果。

![](img/118156_4_En_11_Fig1_HTML.jpg)

IDLE Shell 的屏幕截图表示 Python 版本、日期和其他详细信息位于顶部。文本文件的处理状态表示在底部。

图 11-1

在 IDLE 中使用 read 遍历字符

如你所见，我重复了赋值 `char = f.read(1)`，代码重复通常被认为是一件坏事。（懒惰是一种美德，记得吗？）为了避免这种情况，我们可以使用第 5 章中介绍的 `while True`/`break` 技巧。列表 11-7 显示了相应的代码。

```
with open(filename) as f:
while True:
char = f.read(1)
if not char: break
process(char)
列表 11-7
以不同的方式编写循环
```

如果你在 IDLE 中执行此代码，你会得到如图 11-2 所示的结果。

如第 5 章所述，你不应该过多地使用 `break` 语句（因为它往往会使代码更难以理解）。即便如此，列表 11-7 中所示的方法通常比列表 11-6 中所示的方法更受欢迎，正是因为你避免了代码重复。

![](img/118156_4_En_11_Fig2_HTML.jpg)

屏幕截图在顶部显示了一段代码。单个句子中每个字符的处理状态表示在下面。

图 11-2

在 IDLE 中使用不同的方法执行

### 逐行遍历

当处理文本文件时，你通常对遍历文件中的 *行* 感兴趣，而不是每个单独的字符。你可以像处理字符一样轻松地这样做，使用前面在“读取和写入行”部分中描述的 `readline` 方法，如图 11-8 所示。

```
with open(filename) as f:
while True:
line = f.readline()
if not line: break
process(line)
列表 11-8
在 while 循环中使用 readline
```

执行列表 11-8 中的代码，你会得到如图 11-3 所示的结果，其中你可以看到文件逐行读取。

![](img/118156_4_En_11_Fig3_HTML.jpg)

屏幕截图在顶部显示了一段代码。每个句子中每个单词的处理状态表示在下面。句子是 this isn't a haiku。

图 11-3

逐行读取文本文件的代码执行



### 阅读一切

如果文件不是太大，你可以直接一次性读取整个文件，使用不带参数的`read`方法（将整个文件作为字符串读取）或`readlines`方法（将文件读取为字符串列表，其中每个字符串都是一行）。列表 11-9 和 11-10 展示了以这种方式读取文件时遍历字符和行是多么容易。请注意，将文件内容读取到字符串或列表中，除了迭代之外，还可以用于其他事情。例如，你可能会对字符串应用正则表达式，或者你可能将行列表存储在某种数据结构中以供进一步使用。

```
with open(filename) as f:
for char in f.read():
process(char)
```

执行列表 11-9 中的代码，你将得到如图 11-4 所示的结果。

![](img/118156_4_En_11_Fig4_HTML.jpg)

屏幕截图显示了顶部的一段代码。下面表示了句子中单个字符的处理状态。句子是“这不是一首俳句”。

图 11-4

使用非常简单的代码遍历文件中的字符

```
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

有时你需要遍历一个非常大的文件中的行，而`readlines`会使用太多内存。当然，你可以使用带有`readline`的`while`循环，但在 Python 中，当可用时，`for`循环更可取。恰好在这种情况下，它们就在这里。你可以使用一种称为“懒惰行迭代”的方法——它之所以懒惰，是因为它只读取文件实际需要的部分（或多或少）。

你已经在第 10 章中遇到了`fileinput`。列表 11-11 展示了你可以如何使用它。请注意，`fileinput`模块负责打开文件。你只需要给它一个文件名。

```
import fileinput as fi
for line in fi.input(filename):
process(line)
```

### 文件迭代器

现在是所有技术中最酷（也是最常见）的技术的时候了。文件实际上是*可迭代的*，这意味着你可以直接在`for`循环中使用它们来遍历它们的行。请参阅列表 11-12 中的示例。

```
with open(filename) as f:
for line in f:
process(line)
```

在这些迭代示例中，我使用了文件作为上下文管理器，以确保我的文件被关闭。虽然这通常是一个好主意，但只要我不写入文件，这并不是绝对必要的。如果你愿意让 Python 处理关闭，你可以进一步简化示例，如列表 11-13 所示。在这里，我没有将打开的文件分配给变量（如我在其他示例中使用的变量`f`），因此我没有明确关闭它的方法。

```
for line in open(filename):
process(line)
```

请注意，`sys.stdin`是可迭代的，就像其他文件一样，所以如果你想遍历标准输入的所有行，你可以使用这种形式：

```
import sys
for line in sys.stdin:
process(line)
```

此外，你可以做所有你可以用迭代器做的一般事情，例如将它们转换为字符串列表（通过使用`list(open(filename))`），这将简单地等同于使用`readlines`。

```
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

*   我使用了`print`来写入文件。这会自动在我提供的字符串后添加换行符。

*   我在打开的文件上使用序列解包，将每一行放入一个单独的变量中。（这并不完全是常见做法，因为你通常不知道文件中的行数，但它展示了文件对象的“可迭代性”）

*   在写入后关闭文件，以确保数据被刷新到磁盘。（正如你所看到的，我在读取后没有关闭它。可能有些草率，但不是关键。）



## CSV 文件

到目前为止，你已经看到了如何打开、读取和写入通用文本文件，但还有许多专门用于处理特定文件格式的模块。在编程和数据存储中，最常用的文本文件格式之一是逗号分隔值（CSV）文件。这是一种用于表示表格数据的格式，常用于在不同应用程序之间交换数据，例如电子表格和数据库。该格式的最大吸引力在于其简单性。CSV 文件与其他文本文件没有太大区别，但内部具有表格结构。条目由分隔符字符分隔，默认情况下是逗号（,），但分号（;）也经常使用，制表符字符（在这种情况下，文件通常被称为 TSV 文件）也是如此。

无论如何，由逗号分隔的数据表示列，每行表示一行，从而形成表格结构。图 11-6 展示了一个示例。

![](img/118156_4_En_11_Fig6_HTML.jpg)

一个插图展示了一个包含 i d、水果名称、数量和价格详情的表格，指向右侧的屏幕截图。文件名 fruits dot c s v 和文件路径在屏幕顶部标出。底部，提供的详情与表格一样，由逗号分隔。

图 11-6

CSV 文件中数据的表格结构

在 Python 中，你可以通过使用一个名为 `csv` 的专用模块来处理 CSV 文件。例如，要创建如图 11-6 所示的 CSV 文件，你可以使用列表 11-14 中的代码。

```
import csv
data = [['id', 'fruit', 'amount', 'price'],
['0124', 'apples', 12, 2.3],
['0233', 'pineapples', 4, 4.4],
['0525', 'strawberries', 16, 6.2], ]
with open('fruits.csv', 'w', newline='') as file_csv:
writer = csv.writer(file_csv)
writer.writerows(data)
列表 11-14
写入新的 CSV 文件
```

运行列表 11-4 中的代码将在你的工作目录中创建一个 `fruits.csv` 文件。读取其内容同样简单。列表 11-15 包含必要的代码。

```
with open('fruits.csv', 'r') as file_csv:
reader = csv.reader(file_csv)
data_read = list(reader)
from pprint import pprint
pprint(data_read)
列表 11-15
读取新的 CSV 文件
```

运行代码将得到以下结果，它是一个包含 CSV 文件中所有数据的列表：

```
[['id', 'fruit', 'amount', 'price'],
['0124', 'apples', '12', '2.3'],
['0233', 'pineapples', '4', '4.4'],
['0525', 'strawberries', '16', '6.2']]
```

为了总结处理 CSV 文件的主题，你将看到一些在列表 11-16 中显示的代码，我们将更改文件中包含的其中一个值。为此，你必须首先加载文件的内容，然后根据列名和行中的参考值执行要修改的值的搜索。例如，我们想更改菠萝的数量。

```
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
列表 11-16
在 CSV 文件中修改值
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

```
import xml.etree.ElementTree as ET
