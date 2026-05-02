# 11. 数据结构

让我们用一个定义来开始本章。

### 定义

*数据结构*是多个数据片段的集合，其排列方式使得数据可以被高效访问。

到目前为止，我们讨论过的唯一数据结构是列表。列表允许我们使用索引来引用多个数据片段中的任何一个。Python 还有几个内置的数据结构。

本章涵盖以下主题：

*   元组

*   列表的列表

*   表示网格或电子表格

*   表示冒险游戏的世界

*   读取逗号分隔值（`.csv`）文件

*   字典

*   在字典上使用 `in` 运算符

*   编程挑战

*   用 Python 字典表示编程字典

*   遍历字典

*   结合列表和字典

*   JSON：JavaScript 对象表示法

*   获取天气数据的示例程序

*   XML 数据

*   访问 JSON 和 XML 中的重复分组



## 元组

Python 有一个内置的数据结构叫做元组（tuple）。（关于它应该读作“toople”还是“tuhpple”，一直存在争议。后者与“quintuple”的发音类似，似乎更流行，但两种读法都可以接受。）*元组*本质上是一个不可更改的列表。我们将回顾列表的一些基本操作，然后看看元组与列表有何不同。我们先创建一个列表：

```
>>> friendsList = ['Joe', 'Martha', 'John', 'Susan']
>>> print(friendsList)
['Joe', 'Martha', 'John', 'Susan']
>>>
```

我们可以使用 `len` 函数获取列表的长度，并使用索引访问列表中的任意元素：

```
>>> print(len(friendsList))

>>> print(friendsList[0])
Joe
>>> print(friendsList[3])
Susan
>>>
```

我们还可以更改列表中某个元素的值，并向列表中添加（append）一个元素：

```
>>> friendsList[2] = 'Greg'
>>> print(friendsList)
['Joe', 'Martha', 'Greg', 'Susan']
>>> friendsList.append('Diane')
>>> print(friendsList)
['Joe', 'Martha', 'Greg', 'Susan', 'Diane']
>>>
```

我们可以设置新值并执行 `append` 操作，因为列表是可变的（可更改的）。相比之下，元组是不可变的（不可更改的）。

元组的定义语法与列表类似，但略有不同。列表使用左右方括号定义，而元组使用左右圆括号定义：

```
(, , ... )
```

与列表一样，元组通常在赋值语句中创建：

```
 = (, , ... )
```

假设我们想创建一个朋友列表。如果我们知道在程序运行期间这个朋友列表不会改变，我们就会创建一个朋友元组，并在程序开始时将其初始化，如下所示：

```
>>> friendsTuple = ('Joe', 'Martha', 'John', 'Susan')
>>> print(friendsTuple)
('Joe', 'Martha', 'John', 'Susan')
>>>
```

到目前为止，它看起来和我们之前的 `friendsList` 一样，只是使用了圆括号而不是方括号。我们可以使用 `len` 函数查看元组中有多少个元素，并使用方括号语法获取元组中的单个元素：

```
>>> print(len(friendsTuple))

>>> print(friendsTuple[0])
Joe
>>> print(friendsTuple[3])
Susan
>>>
```

但是，如果我们尝试修改 `friendsTuple` 中的某个元素，就会收到一条错误消息：

```
>>> friendsTuple[2] = 'George'
Traceback (most recent call last):
File "", line 1, in 
friendsTuple[2] = 'George'
TypeError: 'tuple' object does not support item assignment
>>>
```

如果我们尝试向元组中追加一个新名字，也会收到一条错误消息：

```
>>> friendsTuple.append('Diane')
Traceback (most recent call last):
File "", line 1, in 
friendsTuple.append('Diane')
AttributeError: 'tuple' object has no attribute 'append'
>>>
```

这两条错误消息都表明元组的内容不能被更改。

你可能会问：“这有什么用？为什么我要用元组而不是列表？”答案是速度。当列表以元组形式表示时，Python 会在内部以一种比列表更快地访问每个单独元素的方式来组织数据。因此，如果你希望编写尽可能快速运行的代码，那么请查找程序中任何永远不会改变的列表。你可以通过将方括号改为圆括号，将其从列表重新定义为元组。最终，这个概念会变得习以为常。你会开始将不变的列表视为元组，并从一开始就用这种方式定义它们。

使用元组还有一个额外的小好处。如果你有一个数据列表，并且希望确保没有任何代码对其进行任何更改，请使用元组。任何试图追加、删除或修改元组元素的代码都会生成错误消息。这样就可以快速识别并纠正有问题的代码。

### 注意

如果你曾经使用 PyGame（Python 的一个扩展，允许你在屏幕上显示图形）编写过任何代码，你会注意到屏幕坐标几乎总是写成 x, y 元组，格式为 `(<xValue>, <yValue>)`。此外，PyGame 中的矩形通常写成四元素元组：`(<xValue>, <yValue>, <width>, <height>)`。

## 列表的列表

在我们之前关于列表的讨论中，我提到列表的一个有趣之处在于其内容——列表内部的数据——可以是任何数据类型。事实证明，数据不仅可以是整数、浮点数、字符串或布尔类型，列表中的任何元素也可以是列表。例如，考虑以下列表：

```
>>> myList = [5, -1, [23, 45, 14], 62]
>>> print(myList)
[5, -1, [23, 45, 14], 62]
```

要找出这个列表中有多少个元素，我们使用 `len` 函数：

```
>>> print(len(myList))

```

这个列表有四个元素，但元素 2 本身也是一个列表：

```
>>> print(myList[2])
[23, 45, 14]
>>>
```

如果我们想获取这个列表中的列表里的某个值，有两种方法。首先，我们可以将内部列表赋值给一个新的列表变量，然后引用该列表中我们想要的特定元素：

```
>>>
>>> innerList = myList[2]
>>> print(innerList)
[23, 45, 14]
>>> print(innerList[1])

>>>
```

或者我们可以使用不同的语法。要获取列表中的列表里的一个元素，我们可以这样做：

```
[][]
```

例如：

```
>>> myList = [5, -1, [23, 45, 14], 62]
>>> print(myList[2][1])

>>>
```

这个语法深入到 `myList` 中，获取元素 2（即内部列表 [23, 45, 14]）。因为它是一个列表，所以我们接着获取该列表的元素 1（即值 45）并打印出来。（你很快就会看到，这个概念可以扩展到列表的列表的列表，以此类推。）

## 表示网格或电子表格

列表中的列表是表示网格、电子表格或任何需要行和列的应用程序中数据的绝佳方式。网格可以用来表示许多游戏的棋盘。例如，我们可以将井字棋棋盘表示为一个三行三列的网格，如下所示：

```
EMPTY = "
X = 'x'
O = 'o'
# 构建一个 3x3 的网格
grid = [\
[EMPTY, EMPTY, EMPTY],\
[EMPTY, EMPTY, EMPTY],\
[EMPTY, EMPTY, EMPTY]\
]
```

当每个玩家在游戏中走一步时，我们会编写代码将 X 或 O 放入网格中的适当位置。例如，如果玩家决定在右上角方格放置一个 X，我们会使用以下代码修改该单元格：

```
# 通常根据用户输入设置行和列，此处仅为演示：
row = 0
col = 2
grid[row][col] = X
```

任何由任意行数和列数组成的游戏棋盘都可以用这种方式表示。例如，你可以构建一个八乘八的网格来表示国际跳棋或国际象棋的棋盘。



## 表示冒险游戏的世界

冒险游戏是一种非常流行的基于文本的游戏形式。在冒险游戏中，用户被置于一个也可以用网格表示的世界中。下面是一个构建六乘六网格的程序示例的开头部分：

```
#  Adventure game demo
import random
EMPTY = 'e'
TREASURE = 't'
MONSTER = 'm'
# Build 6 by 6 grid
NROWS_IN_GRID = 6
NCOLS_IN_GRID = 6
grid = [\
[EMPTY, TREASURE, EMPTY, EMPTY, EMPTY, MONSTER],\
[EMPTY, EMPTY, EMPTY, EMPTY, EMPTY, EMPTY],\
[EMPTY, EMPTY, EMPTY, EMPTY, MONSTER, EMPTY],\
[EMPTY, MONSTER, EMPTY, EMPTY, EMPTY, EMPTY],\
[EMPTY, EMPTY, EMPTY, EMPTY, TREASURE, EMPTY],\
[EMPTY, TREASURE, EMPTY, EMPTY, EMPTY, EMPTY],\
]
# Find a random starting cell that is empty
while True:
locRow = random.randrange(NROWS_IN_GRID)
locCol = random.randrange(NCOLS_IN_GRID)
if grid[locRow][locCol] == EMPTY:
break   # found an empty cell, we will place the player here
print('Starting at  row:', locRow, '  col:', locCol)
print()
while True:  # move around the grid
direction = input('Press L, U, R, or D to move: ')
direction = direction.lower()
print()
if direction == 'l':
locCol = locCol - 1
elif direction == 'u':
locRow = locRow - 1
elif direction == 'r':
locCol = locCol + 1
elif direction == 'd':
locRow = locRow + 1
else:
print('Oops - staying where we are ... ')
foundInCell = grid[locRow][locCol]
print('Now at row:', locRow, '   col:', locCol, '    cell contains:', foundInCell)
# Add code here to do whatever you want with the contents of the current cell
#  (e.g., fight, run, pick up, etc.)
```

这段代码是创建和填充网格所表示的世界，以及处理其中导航的良好开端。为了让它变得有趣，你需要添加代码来处理玩家在世界上导航时遇到的任何事物之间的交互。此外，添加代码来检查并处理可能移出所有边界的情况也很重要。例如，用户可能位于第一列（第 0 列），然后按下 `l` 键表示他们想向左移动。在这种情况下，你可以编写一些代码给用户一条消息，告诉他们不能去那里，或者允许像这样的操作环绕网格。也就是说，如果用户试图从世界的左边缘移出，他们会从同一行的右边缘重新出现。对于试图移出任何边缘的操作，也可以做类似的处理。

前面的代码运行良好，但每次玩游戏时，网格的布局都是相同的。下面是一些代码，每次玩游戏时都会生成一个随机网格：

```
# Adventure game demo dynamic
import random
# Define some constants for items that will be found in the grid
EMPTY = 'e'
TREASURE = 't'
MONSTER = 'm'
SWORD = 's'
POTION = 'p'
addInToGrid = (TREASURE, TREASURE, TREASURE, MONSTER, MONSTER, MONSTER,\
SWORD, SWORD, POTION, POTION)
NROWS_IN_GRID = 6
NCOLS_IN_GRID = 8
# Find a random cell that is empty
def findEmptyCell(aGrid, nRows, nCols):
while True:
aRow = random.randrange(nRows)
aCol = random.randrange(nCols)
if aGrid[aRow][aCol] == EMPTY:
return aRow, aCol
# Build grid, start it off all empty
grid = []
for r in range(0, NROWS_IN_GRID):
aRow = []
for c in range(0, NCOLS_IN_GRID):
aRow.append(EMPTY)
grid.append(aRow)
# Add in items randomly
for item in addInToGrid:
locRow, locCol = findEmptyCell(grid, NROWS_IN_GRID, NCOLS_IN_GRID)
grid[locRow][locCol] = item
# For testing, print the grid, row by row
for thisRow in grid:
print(thisRow)
print()
locRow, locCol = findEmptyCell(grid, NROWS_IN_GRID, NCOLS_IN_GRID)
# For testing, print out the starting location so we know where we are in the grid
print('Starting at  row:', locRow, '  col:', locCol)

```

这段代码的重要区别在于网格是动态构建的。为此，我们首先将 `grid` 变量初始化为一个空列表。然后我们使用一个 `for` 循环来遍历网格中所有可能的行。请注意，我们使用常量来定义网格中的行数和列数，并且在 `for` 循环中使用了这些常量。每次执行外层循环时，我们都会将 `aRow` 变量初始化为空列表。然后我们有一个嵌套的 `for` 循环，将 `EMPTY` 值追加到 `aRow` 中。在内层循环结束时，我们已经构建了网格的一行，表示为一个全部为 `EMPTY` 的列表。每次执行外层循环（针对每一行）时，我们都会将这个列表追加到我们的网格中。这最终将 `grid` 构建为一个列表的列表。

接下来，我们遍历一个要添加到网格中的物品元组，该元组存储在一个名为 `addInToGrid` 的变量中。对于该元组中的每个物品，我们调用 `findEmptyCell`。这个函数返回网格中一个空单元格的行和列。我们使用方括号中两个索引的语法来标识我们将要存储值的单元格的外层索引（行）和内层索引（列）。代码调用同一个函数来为用户在网格中找到一个随机的起始点。

仅出于演示目的，让我们逐行打印生成的网格，以便你可以看到构建的结果。以下是典型运行时的输出：

```
['e', 'p', 'e', 'e', 't', 'm', 'e', 'e']
['e', 'e', 'e', 'e', 'e', 'p', 'e', 'e']
['e', 'e', 'e', 'e', 'e', 't', 'e', 'e']
['e', 'e', 'e', 'e', 'm', 'm', 's', 'e']
['e', 'e', 'e', 'e', 'e', 'e', 'e', 'e']
['t', 's', 'e', 'e', 'e', 'e', 'e', 'e']
Starting at  row: 5   col: 5
Press L, U, R, or D to move:
```

## 读取逗号分隔值 (.csv) 文件

另一个可以表示为列表的列表的数据示例是来自电子表格程序的数据。我们将通过一个示例来了解如何将从 Microsoft Excel（可能还有其他电子表格程序）创建的电子表格中的数据导入到 Python 程序中。

图 11-1 显示了一个教师可能构建的用于跟踪家庭作业、期中考试和期末考试分数的电子表格。

![images/371269_2_En_11_Fig1_HTML.jpg](img/371269_2_En_11_Fig1_HTML.jpg)

图 11-1

成绩电子表格

在这门课程中，每次家庭作业最高 20 分，期中考试最高 40 分，期末考试最高 60 分。因此，该课程的最高总分是 200 分。如果学生没有交作业，代表该作业的单元格将留空。

像这样的电子表格文件通常以默认格式保存，扩展名为 `.xls` 或 `.xlsx`。这些是 Microsoft Excel 的标准文件格式。但是，作为一种选择，你可以单击“另存为”并选择将文件保存为 `.csv` 文件，它代表*逗号分隔值*。如果你选择将电子表格保存为 `.csv` 文件，数据将以纯文本形式逐行写出，其中每个单元格的数据通过插入一个逗号字符与相邻单元格的数据分隔开。我已将图 11-1 中显示的电子表格保存为 `.csv` 格式；生成的文件看起来如图 11-2 所示。

![images/371269_2_En_11_Fig2_HTML.jpg](img/371269_2_En_11_Fig2_HTML.jpg)

图 11-2

保存为逗号分隔值文件的成绩电子表格数据

第一行包含列标题。之后是每个学生一行。如你所见，这些行中的数据值由逗号分隔。还要注意，任何为空的单元格在文本行中都表示为零个字符——也就是说，缺失的条目由两个逗号表示。现在我们需要一种方法将这种格式的数据读入 Python 程序。



### 定义

*解析*是指获取信息并将其分解为更易处理的组成部分。例如，Python 编译器会解析你编写的代码，并将其拆分为每一行中的各个单词和符号，以便将代码转换为可在计算机上运行的字节码形式。

为了帮助读取和解析数据，让我们使用 Python 众多内置包中的另一个。有一个专门设计用于读取 CSV 格式文件的包（毫不意外，它叫做 `csv` 包）。

在以下代码中，我们从这个 `.csv` 文件中读取数据，计算每个学生的分数，然后将该分数转换为字母等级（转换为字母等级的代码来自我们之前使用 `if`/`elif`/`else` 语句开发的代码）：

```
# 从 csv 文件读取成绩，计算课程的字母等级
import csv   # 逗号分隔值包
DATA_FILE_NAME = 'GradesExample.csv'
# 将数字分数转换为字母等级：
def letterGrade(score):
if score >= 90:
letter = 'A'
elif score >= 80:
letter = 'B'
elif score >= 70:
letter = 'C'
elif score >= 60:
letter = 'D'
else:
letter = 'F'  # 兜底或默认情况
return letter
# 以“通用读取”（返回字符）模式打开文件
# 这允许处理由 Excel 等电子表格程序创建的文件
fileHandle = open(DATA_FILE_NAME, 'rU')
# 让 csv 读取器将文件解析为行
csvParsed = csv.reader(fileHandle)
# 将每一行（代表单个学生的数据）视为一个列表
readingHeaderLine = True
for row in csvParsed:   # 遍历每一行
if readingHeaderLine:  # 第一行？
readingHeaderLine = False
continue   # 跳过标题行
# 这是数据进入程序时的样子
#print('原始数据：', row)
name = row[0]  # 保存学生姓名
total = 0  # 准备累加
for index in range(1, 8):   # 元素 1 到 7 是分数
thisGrade = row[index]
if thisGrade == ":
thisGrade = 0.0  # 将空值改为零
else:
thisGrade = float(thisGrade)  # 将分数从字符串转换为浮点数
total = total + thisGrade
percent = (total  * 100.)/ 200\.  # 满分 200 分
gradeToReport = letterGrade(percent)
print(name, '   百分比：', percent, '  字母等级：',  gradeToReport)
fileHandle.close()  # 关闭文件
```

这段代码首先导入了 `csv` 包。在主代码中，我们以一种新的方式打开文件，将打开模式指定为 `'rU'`，这代表*通用读取*。这种模式允许程序读取在任何操作系统上创建的文本文件，因为这些文件可能包含各种不同的行尾和/或换行符。文件打开后，我们调用 `csv.reader`。这是 `csv` 包中的一个操作，它会读取整个文件并修改数据，使文件的每一行都表示为一个 Python 列表。（在内部，它很可能调用了 Python 的 `split` 函数来分隔各个数据片段。）完成后，我们的代码进入一个循环，遍历原始文件中的每一行。

我们在循环开始前将一个 `readingHeaderLine` 布尔变量设置为 `True`。在循环内部，我们将每一行视为一个列表。第一行是一个包含标题信息（`姓名`、`作业 1`、`作业 2`，等等）的列表。我们不想对这一行做任何处理，所以只将 `readingHeaderLine` 布尔变量设置为 `False`，以表示我们不再处理标题行。然后我们使用 `continue` 语句将控制权返回到循环顶部。

对于后续的每一行，我们现在可以处理代表单个学生的数据。该数据由一个包含八个元素的列表组成：元素 0 是学生姓名，元素 1 到 7 是分数值，每个值都是一个字符串。我们构建另一个循环来累加所有作业分数和两次测试分数。如果发现某个值缺失（在程序中会以空字符串形式出现），则给该学生此项记为零分。当该循环结束时，我们得到了该学生的总分。然后我们调用 `letterGrade` 函数将分数转换为字母等级。作为循环中的最后一步，我们输出该学生的姓名、百分比和字母等级。完成后，我们关闭文件。

运行该程序会生成以下输出：

```
Joe       百分比：89.0    字母等级：B
Mariah    百分比：91.5    字母等级：A
John      百分比：83.5    字母等级：B
Mary      百分比：85.5    字母等级：B
Fred      百分比：69.0    字母等级：D
Martha    百分比：98.0    字母等级：A
Craig     百分比：98.0    字母等级：A
Kathy     百分比：75.5    字母等级：C
Miles     百分比：92.0    字母等级：A
Stacey    百分比：83.0    字母等级：B
George    百分比：59.5    字母等级：F
Sue       百分比：80.0    字母等级：B
Tom       百分比：96.5    字母等级：A
```

如果我们愿意，可以轻松修改代码以写入一个新的 `.csv` 文件，其中每个学生行可以包含现有信息以及额外的百分比和/或字母等级信息（用逗号分隔）。生成的 `.csv` 文件随后可以在 Microsoft Excel 等电子表格程序中打开。

此外，如果我们想对分数数据进行更多分析——例如，对学生排名或按作业/测试排名——我们可以将所有信息保存在一个更大的列表的列表数据结构中。换句话说，我们可以创建一个空列表，如下所示：

```
allScores = [ ]
```

然后，每次遍历循环时，我们都可以将当前行数据追加到该列表中，如下所示：

```
allScores.append(row)
```

通过这种方法，我们可以将原始 `.csv` 文件中的所有数据保存在一个 Python 列表的列表中，并且可以进行任何我们想要的分析。



## 字典

Python 中另一个极其重要的数据结构是字典。*字典*与列表类似，都允许你通过单个变量名来引用一组数据。然而，它与列表有一个根本区别。在列表中，顺序很重要，且列表中元素的顺序永远不会改变（除非你明确地这样做）。由于列表中元素的顺序很重要，你需要使用索引（元素在列表中的位置）来引用列表中的每个元素。

在字典中，数据以所谓的*键/值*对的形式呈现。字典的语法如下所示：

```
{<键 1>: <值 1>, <键 2>: <值 2>, ..., <键 N>: <值 N>}
```

请注意，这是 Python 中唯一使用花括号 `{` 和 `}` 的地方。

我将向你展示一个示例来说明其工作原理。假设我们想用 Python 表示一个物理对象的几个属性或特性。我们可以为每个属性创建一个单独的变量。例如，让我们尝试用几个变量来描述一所房子：

```
color = 'blue'
style = 'colonial'
numberOfBedrooms = 4
garage = True
burglarAlarm = False
streetNumber = 123
streetName = 'Any Street'
city = 'Anytown'
state = 'CA'
price = 625000
```

像这样的变量可以正常工作。但是这些变量中的数据都是相关的——每个变量都是单栋房子的一个属性。我们可以构建一个字典来表示关于这栋房子的相关数据。用字典构建的相同信息如下所示：

```
houseDict = {'color' : 'blue', 'style' : 'colonial', 'numberOfBedrooms' : 4,\
'garage' : True, 'burglarAlarm' : False, 'streetNumber' : 123,\
'streetName' : 'Any Street', 'city' : 'Anytown', 'state' : 'CA',\
'price' : 625000}
```

我们将这个字典命名为 `houseDict`，以明确这是一个字典。再次强调，这不是必须的；我们使用这样的名称是作为我们命名约定的扩展。在这个例子中，字典的所有键都是字符串，这是一种非常常见的做法。然而，字典中的键可以是任何不可变数据类型——整数、浮点数、布尔值和元组也可以用作键。无论你使用什么数据类型作为键，字典中的每个键都必须是唯一的。字典中的值可以是任何类型。

让我们打印出 `houseDict` 来展示 Python 理解字典数据结构：

```
print(houseDict)
{'color': 'blue', 'style': 'colonial', 'numberOfBedrooms': 4, 'garage': True, 'burglarAlarm': False, 'streetNumber': 123, 'streetName': 'Any Street', 'city': 'Anytown', 'state': 'CA', 'price': 625000}
```

字典依赖于键/值对关系，而不是位置。因此，当我们想要访问字典中的任何数据时，我们通过使用键作为索引（而不是我们与列表一起使用的位置索引）来实现。以下是一些示例：

```
>>> print(houseDict['color'])
blue
>>> print(houseDict['state'])
CA
>>> print(houseDict['numberOfBedrooms'])

>>>
```

要为字典中现有的键分配新值，我们使用赋值语句，如下所示：

```
>>> houseDict['price'] = 575000  # 更改现有键的值
>>> print(houseDict)
{'color': 'blue', 'style': 'colonial', 'numberOfBedrooms': 4, 'garage': True, 'burglarAlarm': False, 'streetNumber': 123, 'streetName': 'Any Street', 'city': 'Anytown', 'state': 'CA', 'price': 575000}
>>>
```

要向字典中添加新的键/值对，我们以相同的方式使用赋值语句。如果我们指定的键在字典中不存在，那么该键/值对就会被添加到字典中：

```
>>> houseDict['numberOfBathrooms'] = 2.5  # numberOfBathrooms 尚不在字典中
>>> print(houseDict)
{'color': 'blue', 'style': 'colonial', 'numberOfBedrooms': 4, 'garage': True, 'burglarAlarm': False, 'streetNumber': 123, 'streetName': 'Any Street', 'city': 'Anytown', 'state': 'CA', 'price': 575000, 'numberOfBathrooms': 2.5}
>>>
```

注意，`numberOfBathrooms` 键已被添加到字典中。

你还可以对字典使用另外两个操作（函数）。如果需要，你可以通过调用 `<dictionary>.keys()` 来查找字典中定义的所有键。你可以通过调用 `<dictionary>.values()` 来查找所有值。这两个调用都返回一个可迭代的列表——非常适合在 `for` 语句中使用。以下是使用我们之前定义的字典的示例：

```
>>> print(houseDict.keys())
dict_keys(['color', 'style', 'numberOfBedrooms', 'garage', 'burglarAlarm', 'streetNumber', 'streetName', 'city', 'state', 'price', 'numberOfBathrooms'])
>>> print(houseDict.values())
dict_values(['blue', 'colonial', 4, True, False, 123, 'Any Street', 'Anytown', 'CA', 575000, 2.5])
>>>
```

## 在字典上使用 in 运算符

当我们尝试访问列表中的元素时，需要确保我们使用的任何索引都是有效的数字。也就是说，索引的值必须在 0 到列表长度减 1 之间。（请记住，如果一个列表有 *N* 个元素，那么有效的索引是 0 到 *N* – 1。）

当访问字典中的项时，我们必须确保使用的是有效的键；也就是说，我们必须使用字典中存在的键。如果我们使用的键在字典中，我们会得到与该键关联的值。但是，如果我们尝试使用字典中不存在的键，就会得到一个错误：

```
>>> print(houseDict)
{'color': 'blue', 'style': 'colonial', 'numberOfBedrooms': 4, 'garage': True, 'burglarAlarm': False, 'streetNumber': 123, 'streetName': 'Any Street', 'city': 'Anytown', 'state': 'CA', 'price': 575000, 'numberOfBathrooms': 2.5}
>>>
>>> print(houseDict['streetName'])
Any Street
>>>
>>> print(houseDict['roofType'])
Traceback (most recent call last):
File "<stdin>", line 1, in <module>
print(houseDict['roofType'])
KeyError: 'roofType'
>>>
```

这类似于我们尝试对列表使用过大或过小的索引时发生的情况。在这种情况下，我们会得到一个“索引超出范围”的错误。对于字典，我们会得到一个 `KeyError`，意味着该键在字典中不存在。

为了确保我们使用的是有效的键，我们可以在尝试在字典中使用键之前使用 `in` 运算符。`in` 运算符的使用方式如下：

```
<键> in <字典>
```

如果键在字典中找到，则返回 `True`；如果未找到键，则返回 `False`：

```
>>> print('city' in houseDict)
True
>>> print('roofType' in houseDict)
False
>>>
```

在任何我们认为可能找不到键的代码中，最好添加一些防御性编码来检查并确保键在字典中，然后再尝试在字典上使用它。通常，我们使用 `if` 语句来构建这种检查：

```
if myKey in myDict:
    # 好的，我们现在可以成功使用 myDict[myKey]
else:
    # 未找到键，打印一些错误消息或采取其他操作
```

有时，编写反向测试在逻辑上可能更有意义。我们可以使用 `not in` 来测试键是否不在字典中：

```
if myKey not in myDict:
    # 未找到键，执行你需要做的任何操作
```



## 编程挑战

本挑战要求你构建一个字典，并使用该字典的键来提取信息。信息以表格形式给出，包含州名（键）和每个州的人口（值）。程序应允许用户输入一个州的名称。如果在字典中找到该州，则程序应报告该州的人口。如果未找到，则程序应输出类似“抱歉，我们没有该州的信息。”的消息。程序应在循环中运行，允许用户输入任意数量的州，并在用户按下 Return（Mac）或 Enter（Windows）时退出。截至 2018 年，人口最多的 12 个州的数据如表 11-1 所示。

表 11-1

美国人口最多的州

| 州名 | 人口 |
| --- | --- |
| 加利福尼亚州 | 39776830 |
| 得克萨斯州 | 28704330 |
| 佛罗里达州 | 21312211 |
| 纽约州 | 19862512 |
| 宾夕法尼亚州 | 12823989 |
| 伊利诺伊州 | 12768320 |
| 俄亥俄州 | 11694664 |
| 佐治亚州 | 10545138 |
| 北卡罗来纳州 | 10390149 |
| 密歇根州 | 9991177 |
| 新泽西州 | 9032872 |
| 弗吉尼亚州 | 8525660 |

以下是使用字典的解决方案：

```
# 获取指定州的人口
statesDict = {
'California':39776830, 'Texas':28704330, 'Florida':21312211, 'New York':19862512,\
'Pennsylvania': 12823989, 'Illinois': 12768320, 'Ohio':11694664, 'Georgia': 10097000,\
'North Carolina': 10390149, 'Michigan':9991177, 'New Jersey': 9032872, 'Virginia': 8525660}
while True:
usersState = input('请输入一个州名: ')
if usersState == ":
break
if usersState in statesDict:
population = statesDict[usersState]
print(usersState, '的人口是', population)
else:
print('抱歉，我们没有关于', usersState, '的任何信息')
print()
```

该程序的代码基于一个州/人口键值对字典。主循环允许用户输入州名。程序使用 `in` 运算符检查给定州是否在字典中。如果找到该州，则程序查找该州的人口并报告。否则，程序会提示没有该州的信息。

## 用 Python 字典表示编程词典

使用字典的另一个示例是一个充当真实词典的程序。在此示例中，它将包含本书中介绍的一些编程术语。在以下程序中，编程术语用作键，其对应的定义指定为值：

```
# 使用字典表示编程术语词典
programmingDict = {
'variable': '一个保存值的命名内存位置',
'loop' : '重复执行直到满足特定条件的代码块。',
'function' : '一系列相关步骤，构成一个更大的任务，通常从程序中的多个位置调用',
'constant' : '值不会改变的变量',
'Boolean' : '一种只能取 True 或 False 值的数据类型'}
while True:
print()
usersWord = input('请输入要查找的单词（或按 Return 键退出）: ')
if usersWord == ":
break
if usersWord in programmingDict:
definition = programmingDict[usersWord]
print(usersWord, '的定义是:')
print(definition)
else:
print()
print('单词', usersWord, '不在我们的词典中。')
yesOrNo = input('是否要为 ' + usersWord + ' 添加定义 (y/n) ')
if yesOrNo.lower() == 'y':
usersDefinition = input('请为 ' + usersWord + ' 提供一个定义: ')
programmingDict[usersWord] = usersDefinition
print('谢谢，已收到！')
print('完成。')
```

这个例子与之前的挑战非常相似。它从一个编程术语字典开始，其中单词是键，值是定义。然而，这个程序有一个额外的变化。如果用户输入了一个字典中没有的单词，它会询问用户是否想为他们输入的单词添加定义。如果用户选择添加定义，程序允许用户输入定义，并将该键值对添加到字典中。

## 遍历字典

如果需要遍历字典中的所有元素，类似于列表，你可以使用 `for` 循环。然而，对于字典，你在 `for` 语句中指定的变量在每次循环时都会被赋予字典中一个键的值。以下是使用之前州人口字典的示例：

```
>>> statesDict = {
'California':39776830, 'Texas':28704330, 'Florida':21312211, 'New York':19862512,\
'Pennsylvania': 12823989, 'Illinois': 12768320, 'Ohio':11694664, 'Georgia': 10097000,\
'North Carolina': 10390149, 'Michigan':9991177, 'New Jersey': 9032872, 'Virginia': 8525660}
>>> for state in statesDict:
print(state)
California
Texas
Florida
New York
Pennsylvania
Illinois
Ohio
Georgia
North Carolina
Michigan
New Jersey
Virginia
>>>
```

你可以放心，以这种方式使用 `for` 循环将遍历字典中的每一个键。如果在遍历字典时需要每个匹配的值，你可以在循环体中使用当前键来访问字典。例如：

```
>>> statesDict = {
'California':39776830, 'Texas':28704330, 'Florida':21312211, 'New York':19862512,\
'Pennsylvania': 12823989, 'Illinois': 12768320, 'Ohio':11694664, 'Georgia': 10097000,\
'North Carolina': 10390149, 'Michigan':9991177, 'New Jersey': 9032872, 'Virginia': 8525660}
>>> for state in statesDict:
population = statesDict[state]
print(state, population)
California 39776830
Texas 28704330
Florida 21312211
New York 19862512
Pennsylvania 12823989
Illinois 12768320
Ohio 11694664
Georgia 10097000
North Carolina 10390149
Michigan 9991177
New Jersey 9032872
Virginia 8525660
>>>
```


## 组合列表与字典

到目前为止，你已经见过列表的列表，也能构建字典的字典。但通过混合搭配列表和字典，可以构建出高度复杂的数据结构。你可以拥有一个字典列表，或者一个所有值都是列表的字典。更进一步，每个子列表或子字典本身也可以是字典或列表。虽然这看起来可能非常复杂，但像这样的数据结构在表示分层数据时极其有用。

在第一个示例中，我们想要表示多辆汽车的信息。这些数据可以指我们拥有的汽车、我们有意购买的汽车，甚至是在二手车经销商处等待出售的汽车：

```
carsList = [\
{
'make':'Toyota', 'model':'Prius', 'year': 2006, 'color':'gold', 'doors':4, 'leather':False, 'license': 'ABC123', 'mileage': 777777},\
{
'make':'Honda', 'model':'Civic', 'year': 2010, 'color':'red', 'doors':2, 'leather':False, 'license': 'DEF444', 'mileage': 54321},\
{
'make':'Ford', 'model':'Fusion', 'year': 2012, 'color':'blue', 'doors':4, 'leather':True, 'license': 'GHI999', 'mileage': 24680},\
{
'make':'Chevy', 'model':'Volt', 'year': 2015, 'color':'black', 'doors':4, 'leather':False, 'license': 'JKL444', 'mileage': 7890}\
]
```

在这个例子中，列表中的每个元素都是一个字典。每个字典都有一组相同的键。有了这种结构，就可以轻松地遍历所有汽车，搜索符合给定条件的所有汽车。例如，如果我们想搜索汽车列表，找出所有四门且里程数低于 50,000 英里的汽车，可以使用以下代码：

```
for carDict in carsList:
if (carDict['doors'] == 4) and (carDict['mileage'] < 50000):
print(carDict['make'], carDict['model'], carDict['license'])
```

这将产生以下结果：

```
Ford Fusion GHI999
Chevy Volt JKL444
```

下面的例子稍微复杂一些：

```
personalDataDict = {
'Joe': {'height':73, 'weight': 200, 'sex':'M', 'age':35, 'allergies':['tree pollen', 'carrots', 'onions']},\
'Sally':{'height':58, 'weight': 100, 'sex':'F', 'age':32, 'allergies':['bee stings']},\
'John': {'height':36, 'weight': 75, 'sex':'M', 'age':8, 'allergies':['peanuts']},\
'Mary': {'height':35, 'weight': 60, 'sex':'F', 'age':7, 'allergies':[]}\
}
```

在这个例子中，我们有一个关于人的字典。我们使用他们的名字作为键。每个人被表示为一个键/值对的字典。但如果你查看 `allergies` 键，你会发现每个人的值是一个列表，列出了该人过敏的所有东西。这个列表可以有任意数量的元素，包括零个。我们可以通过这种方式找到特定人的过敏列表：

```
joesData = personalDataDict['Joe']
joesAllergies = joesData['allergies']
print(joesAllergies)
marysData = personalDataDict['Mary']
marysAllergies = marysData['allergies']
print(marysAllergies)
```

这段代码产生以下输出：

```
['tree pollen', 'carrots', 'onions']
[]
```

使用人名作为键，可以得到一个关于该人的信息字典。在该字典中，如果你使用 `allergies` 作为键，就会得到该人过敏的东西列表。以 Joe 为例，我们看到他对树花粉、胡萝卜和洋葱过敏。Mary 的过敏列表是空的，意味着她不过敏任何东西。

如果我们想生成一份所有人及其过敏情况的打印输出，可以使用以下代码：

```
for personName in personalDataDict:
onePersonDict = personalDataDict[personName]
allergyList = onePersonDict['allergies']
if allergyList == []:
print(personName, 'is not allergic to anything')
else:
print(personName, 'is allergic to the following:')
for allergy in allergyList:
print('    ', allergy)
```

这将产生以下输出：

```
John is allergic to the following:
peanuts
Sally is allergic to the following:
bee stings
Joe is allergic to the following:
tree pollen
carrots
onions
Mary is not allergic to anything
```

将列表和字典结合使用，使我们能够构建高度复杂的数据结构。只要你理解了构成数据结构的各个层级，就可以用非常直接的方式编写 Python 代码来获取你想要的特定信息。如所示，通过使用适当的索引和/或键序列，就可以提取出对你重要的数据。



## JSON：JavaScript 对象表示法

在第 10 章中，有一个显示股票报价信息的程序示例。该程序要求用户输入股票代码，通过 API 调用获取该股票的当前信息，并从返回的字符串中提取股票价格。例如，当我们请求苹果公司（股票代码 AAPL）的价格时，返回的字符串如下所示：

```
{
"Meta Data": {
"1\. Information": "Batch Stock Market Quotes",
"2\. Notes": "IEX Real-Time Price provided for free by IEX (https://iextrading.com/developer/).",
"3\. Time Zone": "US/Eastern"
},
"Stock Quotes": [
{
"1\. symbol": "AAPL",
"2\. price": "165.7500",
"3\. volume": "65336628",
"4\. timestamp": "2018-04-20 16:59:43"
}
]
}
```

既然我们已经讨论了 Python 的字典，那么这个字符串的布局应该看起来更熟悉了。这些信息以一种称为 JSON（*JavaScript Object Notation* 的缩写）的特殊格式返回。JSON 格式是一种通用的、基于文本的数据结构化格式。JSON 格式的数据通常用作一种机制，用于在响应发送到服务器的请求时传输分层数据。

JSON 格式与 Python 的数据结构几乎完全相同。事实上，它非常相似，以至于有一个 Python `json` 包允许我们将 JSON 格式的字符串转换为 Python 列表和字典。如果我们像之前那样进行相同的 API 调用，就可以使用 `json` 包中的单个调用将返回的字符串转换为 Python 字典。然后，我们可以更轻松、更清晰、用更少的代码来挑选出我们正在寻找的特定信息，而不是使用切片。

如果你查看前面的响应，你会发现返回的字符串相当于一个 Python 字典。在顶层，有两个键/值对。键是 `Meta Data` 和 `Stock Quotes`。有趣的是，与 `Stock Quotes` 键关联的值是一个列表。这是因为 API 允许在查询中包含多个股票代码。但是，我们的程序在每个请求中只提供一个股票代码。在 `Stock Quotes` 列表中，每个元素都是一个包含一个股票代码信息的字典。现在，我们可以通过请求与键 `"2\. price"` 关联的数据来轻松获取我们股票的股价。

以下是我们的完整程序，它发出相同的请求，但将返回的数据作为 JSON 格式的数据处理：

```
# 获取股票报价
import urllib.request
import json
API_KEY = 'xxxxx'    # 
def getStockData(symbol):
baseURL = 'https://www.alphavantage.co/query?function=BATCH_STOCK_QUOTES&symbols='
ending = '&apikey=' + API_KEY
fullURL = baseURL + symbol + ending
print()
print('正在发送 URL:', fullURL)
# 打开 URL
connection = urllib.request.urlopen(fullURL)
# 读取并转换为字符串
responseString = connection.read().decode()
print('响应是: ', responseString)
responseDict = json.loads(responseString) # 从 JSON 转换为 Python 字典
print('作为字典的响应是:', responseDict)
# 字典有一个键为 Stock Quotes 的条目
stockList = responseDict['Stock Quotes']
# 每个股票代码我们都会得到一个字典
# 由于我们只提供了 1 个股票代码，我们查看元素 0
stockDict = stockList[0]
# 进入股票字典并提取价格
price = stockDict['2\. price']
return price
while True:
print()
userSymbol = input('请输入一个股票代码（或按 ENTER 键退出）: ')
if userSymbol == ":
break
thisStockPrice = getStockData(userSymbol)
print()
print(userSymbol, '的当前价格是:', thisStockPrice)
print()
print('好的，再见')
```

该程序的主要代码与第 10 章中介绍的代码相同。所有更改都在 `getStockData` 函数中完成。在该函数中，调用 `json.loads`（`s` 表示输入来自字符串）将返回的 JSON 数据转换为其 Python 形式，在本例中是一个字典。然后，理解了字典的结构，我们获取与 `Stock Quotes` 键关联的值。这给了我们另一个列表。但是因为我们知道它只有一个元素，所以我们可以提取第零个元素，它是一个字典。最后，我们使用键 `2\. price` 作为键来获取价格。

许多不同 API 的响应都以 JSON 格式返回。通常，响应字符串由列表和字典的组合构成。应用此处演示的技术使我们能够深入这些复杂的数据结构以获取所需的信息。

## 获取天气数据的示例程序

在上一章中，我们展示了一个使用 [OpenWeatherMap.​org](http://openweathermap.org) 的 API 检索天气信息的程序。OpenWeatherMap API 可以以多种不同的文本格式返回数据。以下是请求波士顿市当前天气信息并以 JSON 字符串形式返回的结果示例：

```
{"coord":{"lon":-71.06,"lat":42.36},"weather":[{"id":800,"main":"Clear","description":"clear sky","icon":"01d"}],"base":"stations","main":{"temp":288.53,"pressure":1026,"humidity":13,"temp_min":286.15,"temp_max":290.15},"visibility":16093,"wind":{"speed":4.1,"deg":310,"gust":7.7},"clouds":{"all":1},"dt":1524423120,"sys":{"type":1,"id":1296,"message":0.004,"country":"US","sunrise":1524390672,"sunset":1524440080},"id":4930956,"name":"Boston","cod":200}
```

以这种形式，这些数据可能看起来相当令人生畏。快速扫一眼，你可以看出有许多嵌套的字典和列表。让我们通过添加一些换行符使其更具可读性。这应该更容易理解数据作为字典的整体结构：

```
{"coord":{"lon":-71.06,"lat":42.36},
"weather":[{"id":800,
"main":"Clear",
"description":"clear sky",
"icon":"01d"}],
"base":"stations",
"main":{"temp":288.53,
"pressure":1026,
"humidity":13,
"temp_min":286.15,
"temp_max":290.15},
"visibility":16093,
"wind":{"speed":4.1,
"deg":310,
"gust":7.7},
"clouds":{"all":1},
"dt":1524423120,
"sys":{"type":1,"id":1296,
"message":0.004,
"country":"US",
"sunrise":1524390672,
"sunset":1524440080},
"id":4930956,
"name":"Boston",
"cod":200}
```

你可以看到这里提供了大量的天气信息。要获取温度值，我们首先必须使用 `main` 键。在那里找到的值是另一个字典。在该字典中，你可以看到 `temp` 键（你还可以看到关于最低和最高温度、湿度、气压等信息）。

以下代码用于获取用户指定的任何城市的温度。要运行此代码，你需要获取自己的 API 密钥并将其分配给 `API_KEY` 常量。请注意，在构建的 URL 中，我们指定了 `json`（作为 `mode` 参数）以表明我们希望数据以 JSON 格式返回：

```
# 获取指定城市的温度
import urllib
import json
# API 文档来自： http://openweathermap.org/API
# 前往 openweathermap.org，获取一个 API 密钥，并将其粘贴到下面的引号之间'
API_KEY = 'xxxxxx'   # <- 替换为你的 API 密钥
def getTemperature(city):
urlAndParams = 'http://api.openweathermap.org/data/2.5/weather?q=' + city + '&mode=json'+ '&APPID=' + API_KEY
# 发出请求并将响应保存为字符串。
response = urllib.urlopen(urlAndParams).read()
responseDict = json.loads(response)  # 从 JSON 转换为 Python 字典
mainDict = responseDict['main']  # 获取与 main 键关联的信息
degrees = mainDict['temp']   # 从该字典中获取温度
return float(degrees)
# 从开尔文度转换为华氏度
def convertKToF(degreesK):
degreesF = (1.8 * (degreesK - 273.)) + 32
return degreesF
while True:
city = input('你想查询哪个城市的温度？ ')
if city == ":
break
tempK = getTemperature(city)
tempF = convertKToF(tempK)
print(tempF)
print()
```



主代码是一个循环，持续要求用户选择一个城市。然后它会调用一个名为 `getTemperature` 的函数，并将该城市作为参数传入。`getTemperature` 函数构建 URL 并发出请求。一旦我们获取到返回的数据，就将响应从 JSON 格式的字符串转换为 Python 字典。接下来，只需使用相应的字典键即可。首先，我们使用 `main` 键获取主字典。在该字典中，我们使用 `temp` 键获取温度。（你可以看到，我们现在同样可以轻松地提取任何其他天气信息。）我们将温度字符串转换为浮点数，并将其返回给主代码。最后，我们将温度从开尔文转换为华氏度，并将结果报告给用户。

## XML 数据

在我们刚刚使用的 OpenWeatherMap API 中，我们将 `mode` 参数设置为以 `json` 格式返回数据。另一个选项是 `xml`（*eXtensible Markup Language* 的缩写）。在许多方面，XML 与 HTML（用于定义网页的超文本标记语言）相似。XML 被设计为一种自文档化的格式，允许计算机交换数据。与 HTML 类似，要交换的信息使用标签（开始标签和结束标签）进行格式化。HTML 有一套定义明确的可用标签，而 XML 允许你创建自己的标签来描述数据。

有整本书专门解释 XML 的复杂性，我当然不会试图在这里涵盖所有细节。相反，我将展示一个 XML 格式数据的示例，并解释如何在 Python 中访问这些数据。

如果我们发出相同的请求来获取波士顿的温度，但将 `mode` 指定为 `xml`，则 XML 格式的响应如下所示：

```
US
```

让我们获取该 XML 数据并稍微重新格式化，通过添加换行符和一些缩进使其更易于人类阅读：

```

US

```

XML 数据的格式看起来与 HTML 数据非常相似。每个分组都有开始和结束标签（例如，`<current>` 和 `</current>`，`<city>` 和 `</city>`，等等）。像这样的每个分组被称为一个*元素*或*节点*。我们在这里使用术语*节点*，以免与列表中的元素混淆。然后是节点内的节点，每个节点都有自己的开始和结束标签。当一个节点内部只有文本时，它被称为*节点的文本*。例如，在城市节点内，有一个国家节点，如下所示：

```
US
```

此外，节点可以具有单独的键值对。例如，`coord` 节点具有 `lon`（经度）和 `lat`（纬度）的值：

```
In XML, items like these are called *attributes*.

幸运的是，Python 提供了一个包（毫不奇怪，名为 `xml`），允许程序员从 XML 格式的数据中提取信息。要使用该包，我们首先必须使用 `import` 语句将 `xml` 包引入到我们的程序中。我们不需要导入整个 `xml` 包（其中包括编写和修改 XML 文档的功能），我们只需要能够将 XML 字符串转换为 XML 文档并检索信息的那部分。该部分称为 `xml.etree.ElementTree`。这是一个相当长的名称——Python 提供了一种导入包并为其指定简写名称的方法。你可以使用以下 `import` 语句的变体来实现：

```
import  as 
```

在以下代码中，我们使用此 `import` 语句的变体，并使用简写名称 `etree`。这不是必需的，但程序员经常为了方便而这样做，这样在指定包中的函数时就不必输入长名称。

XML 数据通常被视为一棵树。使用我们的示例数据，尝试以侧躺的树的形式来思考这些数据。树的根是名为 `current` 的节点。从该节点，我们看到以下节点：`city`、`temperature`、`humidity`、`pressure`、`wind`、`clouds`、`visibility`、`precipitation`、`weather` 和 `lastupdate`。从 `city` 节点分支出 `coord`、`country` 和 `sunrise` 节点。`coord` 和 `sunrise` 节点各有两个属性。我们需要一种方法，将我们拥有的字符串数据转换为树状结构的文档。这可以通过调用 `xml` 包中的一个函数来完成，如下所示：

```
tree = etree.fromstring(XMLAsAString)
```

调用之后，我们得到的数据形式允许我们从树形结构的 XML 中获取任何我们想要的信息。`xml` 包有许多函数，可用于轻松找到我们想要的任何单个信息片段。

以下是基于 XML 版本的程序代码：

```

