# 7. 列表

在本章之前，我们已经讨论了四种数据类型：整数、浮点数、字符串和布尔值。但想象一下，你想要表示大量数据——例如，一个班级中所有学生的名字，或者更好的是，一所学校、一个城市或一个州的所有学生的名字。到目前为止，我们对变量的定义只允许我们表示单个数据。因此，如果我们想表示一组学生的名字，我们会这样做：

```
student1 = 'Joe Schmoe'
student2 = 'Sally Smith'
student3 = 'Henry Jones'
student4 = 'Betty Johnson'
student5 = 'Chris Smith'
```

每当我们有新学生时，都需要创建一个新变量来表示该学生的名字。但更重要的是，每当我们添加一个新变量时，都必须修改所有操作所有学生的代码。正如你可能猜到的，这很快就会变得难以管理。在本章中，我将介绍一种新的数据类型，它允许我们存储、访问、检索和操作数据集合。

本章讨论以下主题：

*   数据集合
*   列表
*   元素
*   列表的 Python 语法
*   空列表
*   列表中元素的位置：索引
*   访问列表中的元素
*   使用变量或表达式作为列表的索引
*   更改列表中的值
*   使用负索引
*   构建一个简单的 Mad Libs 游戏
*   向我们的 Mad Libs 游戏添加列表
*   确定列表中元素的数量：`len` 函数
*   编程挑战 1
*   在函数中使用列表参数
*   访问列表中的所有元素：迭代
*   `for` 语句和 `for` 循环
*   编程挑战 2
*   生成数字范围
*   编程挑战 3
*   科学模拟
*   列表操作
*   列表操作：一个库存示例
*   披萨配料示例

## 数据集合

表示一组学生只是现实世界中存储数据组的众多例子之一。以下是一些相关数据集合的更多示例：

*   保存高分排行榜的电脑游戏
*   维护你书签网站的浏览器程序
*   记录你所有信用卡消费的信用卡公司
*   你手机中的所有联系人和电话号码
*   团队成员
*   锦标赛中的队伍
*   图书馆中的书籍
*   学校俱乐部的名称

## 列表

大多数编程语言允许你使用单个名称来表示这种类型的数据，而不是使用单独命名的变量来表示一组相关数据。在 Python 中，它被称为`列表`。列表是一种新的数据类型。

### 定义

`列表`是一个有序的数据集合，通过单个变量名来引用。（在大多数其他计算机语言中，相同的概念被称为`数组`。）

这是一个由所有字符串组成的购物清单：

```
'apples'
'bananas'
'cherries'
'dates'
'eggplant'
```

这是一个测试分数列表：

```

```

## 元素

列表中的每一项都有一个特殊的名称。

### 定义

`元素`（`element`）是列表中的单个成员。（在列表中也被称为`项`。）

让我们再看一下购物清单：

```
'apples'
'bananas'
'cherries'
'dates'
'eggplant'
```

列表中的每个字符串都是该列表的一个元素：`'apples'` 是一个元素，`'bananas'` 是一个元素，以此类推。

## 列表的 Python 语法

让我们看看这在 Python 中是如何呈现的。当我们创建一个列表时，就像在纸上写购物清单一样，我们通常垂直书写元素，每行一个。在计算机语言中，我们需要一些特殊的语法来表明我们在谈论一个列表。在 Python 中，我们使用方括号字符 `[` 和 `]`。一个列表由一个左方括号、用逗号分隔的元素以及一个右方括号表示，如下所示：

```
[ , , ... ]
```

与任何其他数据类型一样，列表是通过赋值语句创建的。也就是说，你先写一个变量名，后面跟一个等号，然后定义你的列表。

```
<列表名> = [ , , ... ]
```

一个列表本质上可以有任意数量的元素。实际元素数量仅受可用内存量的限制。以下是一些示例：

```
shoppingList = ['apples', 'bananas', 'cherries', 'dates', 'eggplant']
scoresList = [24, 33, 22, 45, 56, 33, 45]
```

也可以使用混合数据类型创建一个列表：

```
mixedList = [True, 5, 'some string', 123.45]
```

请注意，我们展示的表示列表的变量名形式为 `<名称>List`。这不是必须的，但这种形式的名称清楚地表明该变量代表一个列表，而不是单个数据。我们将在本书的其余部分使用这种命名约定。

列表是一种新的数据类型。为了证明列表是 Python 中的标准数据类型，让我们创建一个列表，打印它，并使用 `type` 函数来找出它是什么数据类型：

```
>>> mixedList = [True, 5, 'some string', 123.45]
>>> print(mixedList)
[True, 5, 'some string', 123.45]
>>> print(type(mixedList))
<class 'list'>
>>>
```

所以，列表的类型是 `list`，与其内容的数据类型无关。列表之所以特殊，是因为它由多个数据组成，其中每个数据可以是任何数据类型。

## 空列表

虽然列表可以有任意数量的元素，但还有一种特殊的列表，它由零个元素组成。这被称为`空列表`：

```
>>> someList = []  # 将列表变量为空列表 – 没有元素
>>> print(someList)
[]
>>>
```

你可以将空列表与其他列表的关系，想象为零与其他数字的关系。我们稍后会用到它，通过创建一个空列表，然后动态地向其中添加元素。

## 列表中元素的位置：索引

你已经看到我们可以使用方括号语法创建列表，并且可以使用 `print` 语句打印列表，但列表的强大之处在于能够使用列表中的单个元素。因此，我们需要一种方法来`引用`（获取）列表中的任意单个元素。让我们再看一下我们的购物清单示例：

```
>>> shoppingList = ['apples', 'bananas', 'cherries', 'dates', 'eggplant']
>>> print(shoppingList)
['apples', 'bananas', 'cherries', 'dates', 'eggplant']
>>>
```

你可以将任何物理列表（如购物清单）视为一个编号列表。也就是说，我们可以为每个元素分配一个连续的整数，并使用该数字引用购物清单中的任何元素。事实上，这个标识数字有一个明确的定义。

### 定义

`索引`（`index`）是列表中元素的位置（或编号）。（有时被称为`下标`。）

索引始终是一个整数值。因为每个元素都有一个索引（编号），我们可以通过使用其关联的编号或列表中的位置来引用列表中的任何元素。

对我们人类来说，在我们的购物清单中，苹果是元素 1，香蕉是元素 2，樱桃是元素 3。这是我们通常对事物进行编号的方式：

```
示例 shoppingList：
人类
编号    元素
1        'apples'
2        'bananas'
3        'cherries'
4        'dates'
5        'eggplant'
```

在 Python（以及大多数其他计算机语言）中，列表中的元素也是连续编号的——但计数从零开始。也就是说，所有列表都从索引零开始。前面列表的索引是 0、1、2、3 和 4。`'apples'` 是元素 0，`'bananas'` 是元素 1，一直到 `'eggplant'`，它是元素 4：

```
Python
索引    元素
0        'apples'
1        'bananas'
2        'cherries'
3        'dates'
4        'eggplant'
```

这个列表有五个元素，但它们被编号为 0 到 4。

### 注意

这种从零开始计数的概念非常重要，在你完全理解它之前，它会给你带来很多麻烦！

## 访问列表中的元素

现在我们有一种方法可以用单个变量表示一个数据列表：将列表括在方括号中，用逗号分隔元素。但是我们需要某种方法来`获取`列表中的单个元素。我们这样做的方法是使用以下语法：

```
<列表名>[<索引>]
```

此语法会得到列表中给定索引处的元素的值。假设一个用以下赋值语句定义的数字列表：

```
numbersList = [20, -34, 486, 3129]
```

我们可以像这样访问 `numbersList` 中的每个元素：

```
numbersList[0]     # 计算结果为 20
numbersList[1]     # 计算结果为 -34
numbersList[2]     # 计算结果为 486
numbersList[3]     # 计算结果为 3129
```

我将在 Shell 中使用我们的购物清单和一些简单的 print 语句来演示这一点：

```
>>> shoppingList = ['apples', 'bananas', 'cherries', 'dates', 'eggplant']
>>> print(shoppingList)
['apples', 'bananas', 'cherries', 'dates', 'eggplant']
>>> print(shoppingList[2])
cherries
>>> print(shoppingList[4])
eggplant
>>> print(shoppingList[0])
apples
>>>
```

以下是一些关于如何阅读带有索引值的列表变量的建议。假设你看到类似这样的内容：

```
myList[2]
```

与其将其读作“`myList` 括号 2 括号”，不如将其读作以下任何一种，可能会更清晰：

*   `myList` 元素 2
*   `myList` 中位置 2 的元素
*   `myList` 的元素 2
*   `myList` 的第三个元素
*   `myList` sub 2（“老派”对下标的引用）

第一个——“`myList` 元素 2”——可能是最直接的。

## 使用变量或表达式作为列表的索引

索引也可以写成变量或表达式。事实上，大多数情况下，我们都是通过这种方式访问列表中的元素。下面是一个简单的代码片段，演示了这种方法。我们将要求用户输入一个整数，并将其作为购物列表的索引：

```
>>> shoppingList = ['apples', 'bananas', 'cherries', 'dates', 'eggplant']
>>> myIndex = input('Enter an index: ')
Enter an index: 3
>>> myIndex = int(myIndex)    # 转换为整数
>>> myElement = shoppingList[myIndex]    # 用作列表的索引
>>> print('The element at index', myIndex, 'is', myElement)
The element at index 3 is dates
```

让我们用一个带循环的简单程序来展示这一点。我们将使用第 6 章的概念，允许用户多次运行该程序：

```
shoppingList = ['apples', 'bananas', 'cherries', 'dates', 'eggplant']
while True:
    myIndex = input('Enter a number to use as an index: ')
    if myIndex == "":
        break
    myIndex = int(myIndex)
    myElement = shoppingList[myIndex]
    print('The element at index', myIndex, 'is', myElement)
print('Bye')
```

输入 0 到 4 之间的任意值，都会得到相应的结果：

```
Enter a number to use as an index: 0
The element at index 0 is apples
Enter a number to use as an index: 1
The element at index 1 is bananas
Enter a number to use as an index: 2
The element at index 2 is cherries
Enter a number to use as an index: 3
The element at index 3 is dates
Enter a number to use as an index: 4
The element at index 4 is eggplant
```

现在再次运行它，但这次我们看看如果输入 100 作为索引会发生什么：

```
Enter a number to use as an index: 100
Traceback (most recent call last):
  File "/Learn to Program with Python/Chapter 7 Lists/Kalb Chapter 7 Code/IndexAsVariable.py", line 10, in <module>
    myElement = shoppingList[myIndex]
IndexError: list index out of range
```

同样，当你遇到运行时错误或回溯时，应该先看最后一行。它会告诉你发生了哪种类型的错误。这条错误信息显示：“Index Error: list index out of range”（索引错误：列表索引超出范围）。这非常清楚。你试图访问一个超出列表索引有效范围的元素。没有元素 100，所以当你尝试将其用作索引时，就会出错。Python 内置了范围检查功能，以确保你在尝试索引列表时使用的是有效数字。

### 注意

许多其他语言不进行范围检查。如果你在这些语言中使用超出范围的索引，代码会访问计算机内存中不属于该列表的部分，并从中检索到某个任意值。稍后，当你尝试使用该值时，程序可能会莫名其妙地崩溃。追踪此类错误可能极其困难。

## 修改列表中的值

到目前为止，我展示的都是将列表索引引用放在赋值语句的右侧。这是你从列表中`获取`（或`检索`）值的方式。你也可以`设置`列表中的值——即通过将带有索引的列表变量放在赋值语句的左侧，来替换列表中某个元素的当前内容，如下所示：

```
>>> shoppingList = ['apples', 'bananas', 'cherries', 'dates', 'eggplant']
>>> shoppingList[2] = 'cucumbers'
>>> print(shoppingList)
['apples', 'bananas', 'cucumbers', 'dates', 'eggplant']
>>>
```

这会将给定索引处的元素值更改为一个新值。注意，元素 2 原来是 `'cherries'`，但已被更改为 `'cucumbers'`。

现在你知道了如何更改给定元素的值。稍后，我将向你展示如何更改列表中元素的数量。Python 开发者常说列表是`可变的`，这意味着它是可以更改的。

## 使用负索引

除了索引从 0 开始，一直到元素数量减 1 之外，还有另一种索引列表元素的方法。Python 允许你使用负整数作为列表的索引。负索引意味着从末尾开始倒数，末尾就是列表中的元素数量。以下是一个包含五个元素的列表的正索引和对应的负索引：

```
0       -5       
1       -4       
2       -3       
3       -2       
4       -1       
```

让我们用购物列表来演示一下：

```
>>> shoppingList = ['apples', 'bananas', 'cherries', 'dates', 'eggplant']
>>> print(shoppingList[-1])
eggplant
>>> print(shoppingList[-2])
dates
>>> print(shoppingList[-3])
cherries
```

当使用负数作为索引时，Python 会获取列表中的元素数量，然后加上这个负数，从而得到正索引。以我们的购物列表为例，元素 –2 就是 5（列表中的元素数量）减去 2，等于 3，对应的值是 `'dates'`。负索引很少使用，但它的主要用法是将 –1 作为索引，这是一种快速获取列表中最后一个元素的方法。

## 构建一个简单的疯狂填词游戏

让我们来构建一个古老而流行的游戏：疯狂填词。我们将从获取用户输入开始，就像真正的疯狂填词游戏一样，并在我们的故事中使用用户的回答。这个游戏的初始版本与列表无关，但一旦我们构建了基础游戏，我们将对其进行修改以使用列表。

这个程序的初始版本完全是关于字符串的。请记住，当我们想要将字符串拼接在一起时，这被称为`拼接`。而拼接运算符是字符串之间的加号。就像我们可以将一长串数字相加一样，我们也可以拼接多个字符串。在这个版本的疯狂填词中，我们的故事只是一个使用拼接构建的句子。我们的一句话故事如下：

`<name> <verb>` 穿过森林，希望能逃脱 `<adjective> <noun>`。

```python
# MadLib (version 1)
while True:
    name = input('Enter a name: ')
    verb = input('Enter a verb: ')
    adjective = input('Enter an adjective: ')
    noun = input('Enter a noun: ')
    sentence = name + ' ' + verb + ' through the forest, hoping to escape the ' + adjective + ' ' + noun + '.'
    print()
    print(sentence)
    print()

    # See if the user wants to quit or continue
    answer = input('Type "q" to quit, or anything else (even Return/Enter) to continue: ')
    if answer == 'q':
        break
print('Bye')
```

程序要求用户输入四个词性，然后拼接句子并打印出来。以下是程序运行时的样子：

```
>>>
Enter a name: Weird Al Yankovic
Enter a verb: screams
Enter an adjective: orange
Enter a noun: dinosaur
Weird Al Yankovic screams through the forest, hoping to escape the orange dinosaur.
Return/Enter to continue, "q" to quit:
Enter a name: The Teenage Mutant Ninja Turtles
Enter a verb: burped
Enter an adjective: frilly
Enter a noun: Frisbee
The Teenage Mutant Ninja Turtles burped through the forest, hoping to escape the frilly Frisbee.
Return/Enter to continue, "q" to quit: q
Bye
>>>
```

### 为我们的疯狂填词游戏添加列表

现在，我们要修改程序。不再让用户输入名字，而是构建一个名字池，并从中随机选择一个名字给用户。这个预定义的名字池将以列表的形式构建。我们可以使用任何名字，但为了让疯狂填词游戏更有趣，我们的列表将如下所示：

```python
namesList = ['怪人奥尔·扬科维奇', '忍者神龟', '超级女孩', \
             '棉花糖鬼', '史莱克', '夏洛克·福尔摩斯', \
             '披头士乐队', '飞天小女警', '皮尔斯伯里面团男孩']
```

接下来，我们要从这个列表中随机选择一个名字。这个列表包含九个元素。为了从列表中随机选择一个元素，我们需要生成一个介于 0 到 8 之间的随机索引（记住，列表索引从 0 开始）。在第 6 章中，我们了解到要生成随机数，需要使用 `random` 包中的 `randrange` 函数：

```python
import random
randomIndex = random.randrange(, )
```

再次强调，我们的目标是选择一个随机数作为列表中元素的索引。对于包含九个名字的列表，我们会调用 `random.randrange`，并传入 0 和 9。它将返回一个 0 到 8 之间的随机整数（最大到 8，不包括 9）。最终的程序如下所示：

```python
# 疯狂填词（版本 2）
import random
namesList = ['怪人奥尔·扬科维奇', '忍者神龟', '超级女孩', \
             '棉花糖鬼', '史莱克', '夏洛克·福尔摩斯', \
             '披头士乐队', '飞天小女警', '皮尔斯伯里面团男孩']
while True:
    nameIndex = random.randrange(0, 9)  # 为 namesList 选择一个随机索引
    name = namesList[nameIndex]  # 使用索引选择一个随机名字
    verb = input('输入一个动词：')
    adjective = input('输入一个形容词：')
    noun = input('输入一个名词：')
    sentence = name + ' ' + verb + ' 穿过森林，希望能逃脱 ' + adjective + ' 的 ' + noun + '。'
    print()
    print(sentence)
    print()

    # 查看用户是否想退出或继续
    answer = input('输入 "q" 退出，或输入其他任意内容（甚至直接按回车/换行）继续：')
    if answer == 'q':
        break
print('再见')
```

在这个版本中，我们添加了名字列表，并将要求用户输入名字的代码替换为从提供的列表中随机选取名字的代码。

### 确定列表中的元素数量：len 函数

名字列表可以包含任意数量的名字。理想情况下，我们不想在代码中硬编码列表中的名字数量，而是希望编写能够处理列表中任意数量元素的代码。因此，我们需要一种方法来找出列表中有多少个元素。Python 有一个内置函数可以实现这一点，叫做 `len`（`length` 的缩写）。

```python
len()
```

要找出列表的长度——即列表中元素的数量——你需要调用 `len` 函数，并传入存储列表的变量名：

```python
>>> shoppingList = ['苹果', '香蕉', '樱桃', '枣子', '茄子']
>>> nElements = len(shoppingList)
>>> print('我们的购物清单上有', nElements, '件商品。')
我们的购物清单上有 5 件商品。
>>>
```

我们的购物清单上有五个元素，但同样，这些元素的编号是从 0 到 4。如果我们想使用 `random.randrange` 来随机选择一个元素，我们肯定希望使用 0 作为下限值，因为索引总是从 0 开始。但 `random.randrange` 还需要一个 `<上限值（不包含）>` 参数。列表的 `len` 非常适合作为此调用的上限值，因为它给出的值恰好比列表的最后一个索引大 1。让我们将 `len` 函数整合到我们的疯狂填词程序中：

```python
# 疯狂填词（版本 3）
import random
namesList = ['怪人奥尔·扬科维奇', '忍者神龟', '超级女孩', \
             '棉花糖鬼', '史莱克', '夏洛克·福尔摩斯', \
             '披头士乐队', '飞天小女警', '皮尔斯伯里面团男孩', '我是山姆']
nNames = len(namesList)  # 找出名字列表中有多少个名字
while True:
    nameIndex = random.randrange(0, nNames)  # 为 namesList 选择一个随机索引
    name = namesList[nameIndex]  # 使用索引选择一个随机名字
    verb = input('输入一个动词：')
    adjective = input('输入一个形容词：')
    noun = input('输入一个名词：')
    sentence = name + ' ' + verb + ' 穿过森林，希望能逃脱 ' + adjective + ' 的 ' + noun + '。'
    print()
    print(sentence)
    print()

    # 查看用户是否想退出或继续
    answer = input('输入 "q" 退出，或输入其他任意内容（甚至直接按回车/换行）继续：')
    if answer == 'q':
        break
print('再见')
```

请注意，在这个版本中，我们在名字列表里又添加了一个名字。同时，我们使用了 `len` 函数来设置一个变量 `nNames`，使其等于名字列表中元素的数量。最后，我们在调用 `randrange` 时使用了这个变量。通过这种方法，我们可以在列表中添加任意数量的名字，代码会在运行时自动为我们进行调整。

### 编程挑战 1

类似于修改程序以使用名字列表，让我们修改程序，使其包含一个动词列表、一个形容词列表和一个名词列表。程序应随机选择一个名字、一个动词、一个形容词和一个名词。你可以在每个列表中放入任意数量的元素，程序应创建并打印一个完全随机化的疯狂填词。

以下是我们使用名字、动词、形容词和名词列表的疯狂填词程序。我尽量选择了滑稽的词语来生成幽默的句子：

```python
# 疯狂填词（版本 4）
import random
namesList = ['怪人奥尔·扬科维奇', '忍者神龟', '超级女孩', \
             '棉花糖鬼', '史莱克', '夏洛克·福尔摩斯', \
             '披头士乐队', '飞天小女警', '皮尔斯伯里面团男孩', '我是山姆']
nNames = len(namesList)  # 找出名字列表中有多少个名字
verbsList = ['尖叫着', '打嗝', '奔跑', '笨重地走', '滚动', '吃', '大笑', '抱怨', '吹口哨']
nVerbs = len(verbsList)
adjectivesList = ['紫色的', '巨大的', '懒惰的', '卷发的', '无线电动', '十英尺高']
nAdjectives = len(adjectivesList)
nounsList = ['食人魔', '恐龙', '飞盘', '机器人', '钉枪', '热狗小贩', '乌龟', '牛仔小丑', '独角兽', '圣诞帽', '垃圾桶']
nNouns = len(nounsList)
while True:
    nameIndex = random.randrange(0, nNames)  # 为 namesList 选择一个随机索引
    name = namesList[nameIndex]  # 使用索引选择一个随机名字
    verbIndex = random.randrange(0, nVerbs)
    verb = verbsList[verbIndex]
    adjectiveIndex = random.randrange(0, nAdjectives)
    adjective = adjectivesList[adjectiveIndex]
    nounIndex = random.randrange(0, nNouns)
    noun = nounsList[nounIndex]
    sentence = name + ' ' + verb + ' 穿过森林，希望能逃脱 ' + adjective + ' 的 ' + noun + '。'
    print()
    print(sentence)
    print()

    # 查看用户是否想退出或继续
    answer = input('输入 "q" 退出，或输入其他任意内容（甚至直接按回车/换行）继续：')
    if answer == 'q':
        break
print('再见')
```

这段代码生成了以下示例输出——无需用户提供任何建议：

```
皮尔斯伯里面团男孩 打嗝 穿过森林，希望能逃脱 巨大的 的 飞盘。
输入 "q" 退出，或输入其他任意内容（甚至直接按回车/换行）继续：
我是山姆 抱怨 穿过森林，希望能逃脱 无线电动 的 食人魔。
输入 "q" 退出，或输入其他任意内容（甚至直接按回车/换行）继续：
披头士乐队 吃 穿过森林，希望能逃脱 懒惰的 的 钉枪。
输入 "q" 退出，或输入其他任意内容（甚至直接按回车/换行）继续：
披头士乐队 大笑 穿过森林，希望能逃脱 十英尺高 的 独角兽。
输入 "q" 退出，或输入其他任意内容（甚至直接按回车/换行）继续：
棉花糖鬼 笨重地走 穿过森林，希望能逃脱 巨大的 的 独角兽。
输入 "q" 退出，或输入其他任意内容（甚至直接按回车/换行）继续： q
再见
```

### 将列表作为函数参数使用

在前面的代码中，你可能已经注意到一种模式。对于四个列表（`nounsList`、`verbsList`、`adjectivesList` 和 `nounsList`），我们编写的代码本质上是相同的。每当我们想要选择一个随机元素时，都会选择一个随机索引，然后找到该索引对应的元素。虽然这显然可行，但每当我们看到重复的相同代码时，这通常是一个信号，表明它很可能适合改造成一个函数。在这种情况下，与其重复四次相同的操作，不如构建一个从列表中随机选择元素的函数，然后调用它四次：

```python
# 疯狂填词（版本 5）
import random
def chooseRandomFromList(aList):
    nItems = len(aList)
    randomIndex = random.randrange(0, nItems)
    randomElement = aList[randomIndex]
    return randomElement
namesList = ['怪人奥尔·扬科维奇', '忍者神龟', '超级女孩', \
             '棉花糖人', '史莱克', '夏洛克·福尔摩斯', \
             '披头士乐队', '飞天小女警', '皮尔斯伯里面团男孩', '山姆-我是']
verbsList = ['尖叫', '打嗝', '奔跑', '笨重地走', '滚动', '吃', '大笑', '抱怨', '吹口哨']
adjectivesList = ['紫色的', '巨大的', '懒惰的', '卷发的', '无线的', '十英尺高的']
nounsList = ['食人魔', '恐龙', '飞盘', '机器人', '钉枪', '热狗小贩', '乌龟', '牛仔小丑', '独角兽', '圣诞帽', '垃圾桶']
while True:
    name = chooseRandomFromList(namesList)
    verb = chooseRandomFromList(verbsList)
    adjective = chooseRandomFromList(adjectivesList)
    noun = chooseRandomFromList(nounsList)
    sentence = name + ' ' + verb + ' 穿过森林，希望能逃离 ' + adjective + ' ' + noun + '。'
    print()
    print(sentence)
    print()

    # 查看用户是否想退出或继续
    answer = input('输入 "q" 退出，或输入其他任何内容（甚至直接按回车/换行）继续：')
    if answer == 'q':
        break
print('再见')
```

在这个版本中，我们构建了一个名为 `chooseRandomFromList` 的小函数。它被设计为在调用时需要传入一个参数。预期传入的是一个列表。`aList` 参数变量会接收传入列表的值。我们在这里使用了一个非常通用的名称，因为我们不知道列表的内容是什么，而且在函数内部，我们也不关心。该函数使用 `len` 函数查看列表中有多少项，选择一个随机索引，找到该索引处的元素，并返回该元素。在主代码中，我们现在调用该函数四次，每次传入不同的列表。这个版本的代码生成与之前版本相同类型的疯狂填词句子，但它更易于阅读，并且更不容易出错。

事实证明，Python 实际上在 `random` 包中提供了一个内置函数来实现这个功能。这个函数叫做 `choice`。要从列表中获取随机选择，你可以像这样调用：

```python
random.choice()
```

下面是一个简单的例子：

```python
>>> optionsList = ['石头', '布', '剪刀', '蜥蜴', '斯波克']
>>> anOption = random.choice(optionsList)
>>> print(anOption)
布
>>>
```

### 访问列表的所有元素：迭代

使用诸如 `someList[someIndex]` 这样的括号语法，我们可以访问列表中的任何元素。但我们还需要一种方法来访问列表中的*所有*元素。作为一个简单的例子，假设我们只想打印出列表中所有元素的值。我们可以这样写：

```python
print(myList)
```

这没问题。但它会以 Python 列表语法（包括方括号和逗号）打印列表，并且所有元素都是水平打印的。如果我们想每行打印一个元素呢？或者如果列表包含数字，我们想将它们相加呢？我们需要某种方法来获取列表中的所有元素，但一次只获取一个。这被称为迭代。

#### 定义

`迭代` 意味着遍历或访问列表中的所有元素。

使用我们已经知道的代码，我们可以使用 `while` 语句构建一个循环来完成这项工作。以下是一些代码，用于逐行打印我们的购物清单。（这仅用于演示目的——它*不是*最佳方法。）

```python
shoppingList = ['苹果', '香蕉', '樱桃', '枣子', '茄子']
nItems = len(shoppingList)
myIndex = 0  # 从第零个元素的索引开始
while myIndex < nItems:
    print(shoppingList[myIndex])
    myIndex = myIndex + 1  # 递增索引
```

这里的思路是创建一个从零开始的 `myIndex` 变量。每次循环时，我们使用该变量作为索引，获取该位置的元素并打印它。然后我们递增该变量，为下一次循环做准备。这段代码产生了正确的结果，但看起来有点“笨拙”。你需要记住很多细节并确保它们都正确，才能使这个循环正常工作。

## for 语句和 for 循环

Python 的设计者想出了一种更好的方法来处理列表的迭代。作为经验丰富的程序员，他们注意到这种循环并对列表中的每个元素执行某些操作的模式非常常见。因此，他们提出了一种额外的语句和一种新型循环，让你能够以极其简单的方式遍历列表。它被称为 `for` 语句。以下是其通用形式：

```
for <元素变量> in <列表>:
    <语句块>
```

`for` 语句由新关键字 `for`、一个变量名、另一个新关键字 `in` 以及你想要遍历的列表组成。该语句以冒号结尾。冒号后面是一个缩进的语句块，称为循环的*主体*。`for` 语句和缩进的语句块一起被称为 `for` 循环。

`for` 循环的关键在于 `<元素变量>`。它的工作原理如下：`for` 语句会导致循环主体为 `<列表>` 中的每个元素执行一次。每次循环时，你指定的 `<元素变量>` 都会被设置为列表中下一个元素的值。

当你看到 `for` 语句时，可以将其理解为“对于列表中的每个元素”。注意新的 `in` 关键字，它使 `for` 语句非常像英语，并且可读性强。例如，假设你看到这样一个 `for` 语句：

```
for name in namesList:
```

你可以将其理解为“对于 `namesList` 列表中的每个 `name`”——也就是说，它会遍历 `namesList`，并且在每次迭代中，将变量 `name` 设置为 `namesList` 中的下一个名字。

`for` 循环的流程图如图 7-1 所示。

![images/371269_2_En_7_Fig1_HTML.jpg](img/371269_2_En_7_Fig1_HTML.jpg)
图 7-1 `for` 循环的流程图

请注意，你不需要使用任何索引来获取列表中每个元素的值。`for` 循环会自动为你完成这项工作。它处理了繁琐的记账工作。这种语法极其优雅且简单。

让我们构建一个简单的例子。假设你想逐行打印你的购物清单：

```
shoppingList = ['苹果', '香蕉', '樱桃', '枣子', '茄子']
for anItem in shoppingList:
    print(anItem)
```

在这个例子中，每次循环时，`anItem` 变量都会被赋予 `shoppingList` 中下一个元素的值，并且循环主体会在单独的一行上打印每个元素。

这是另一个简单的例子。在这段代码中，我们有一个队友列表，我们想对每个人说“祝你好运”：

```
teammatesList = ['乔', '苏', '玛西娅', '莎莉']
for teammate in teammatesList:
    print('祝你好运 ' + teammate)
```

这段代码遍历了 `teammatesList`。每次遍历列表时，`teammatesList` 的下一个元素会被放入 `teammate` 变量中。在循环主体中，会为每个人打印一条单独的问候信息：

```
祝你好运 乔
祝你好运 苏
祝你好运 玛西娅
祝你好运 莎莉
>>>
```

## 编程挑战 2

在此挑战中，你将有机会使用 `for` 循环遍历一个列表。编写一个程序，从一个数字列表开始。例如，编写如下列表：

```
numbersList = [23, -10, 37, 4.5, 0, 123.4]
```

然后使用 `for` 循环将列表中的所有数字相加，并打印总和。

以下是解决方案：

```
# 计算列表中数字的总和
numbersList = [23, -10, 37, 4.5, 0, 123.4]
total = 0
for number in numbersList:
    total = total + number
print('所有数字的总和是：', total)
```

编写此代码的关键在于创建一个名为 `total` 的变量并将其初始化为零。然后构建一个 `for` 循环来遍历数字列表。每次循环时，`number` 变量都会被赋予列表中下一个数字的值。在循环体中，将每个值加到之前的累计总和上。最后，打印总和：

```
>>>
所有数字的总和是： 177.9
```

## 生成数字范围

在许多情况下，你需要一个连续有序的整数序列。例如，假设你在进行一些数学运算，比如计算从 1 到 *n* 的数字之和。为了帮助解决此类问题，Python 内置了一个名为 `range` 的函数，它可以创建一个有序的整数序列。调用 `range` 函数的典型方式如下：

```
range(<lowEnd>, <upToButNotIncludingHighEnd>)
```

`range` 函数会生成一个数字集合，该集合包含 `<lowEnd>` 的值，并依次递增到 `<upToButNotIncludingHighEnd>` 的值，但不包含该值。这种定义数字范围的方式与 `random.randrange` 的工作方式相同。

### 注意

由于 `range` 经常与列表一起使用，你可以只用一个参数而不是两个参数来调用 `range` 函数。当以这种方式调用时，单个参数仅表示范围的高端。范围的低端默认为零。例如，指定 `range(25)` 等同于指定 `range(0, 25)`，两者都会创建一个从 0 到 24 的数字集合。为了明确起见，我们始终使用两个参数来调用 `range` 函数。

`range` 函数的一个有趣用例是在 `for` 语句中。请记住，`for` 语句旨在让你轻松遍历一个集合（通常是列表）。`range` 函数可以在 `for` 语句中无缝使用。以下是一个很好的示例：

```
for number in range(0, 10):
    print(number)
```

这个 `for` 语句会遍历从 0 到 9 的数字集合。每次循环时，它都会将下一个值赋给变量 `number`。这段代码会打印数字 0 到 9，每个数字单独占一行。

## 编程挑战 3

此挑战让你练习在 `for` 循环中使用 `range` 函数。挑战要求编写一个程序，允许用户输入一个整数。程序应计算并打印从 1 到用户输入的数字（包括该数字）的所有整数的总和。例如，如果用户输入 3，则程序应计算 1 + 2 + 3 并打印总和 6。如果用户输入 10，则程序应计算 1 + 2 + 3 + ... + 10 的总和，并输出总和 55。

以下是该挑战的解决方案：

```
# 计算从 1 到用户输入数字的总和
usersNumber = input('请输入一个整数：')
usersNumber = int(usersNumber)
highEndOfRange = usersNumber + 1
total = 0
for number in range(1, highEndOfRange):
    total = total + number
print('从 1 到', usersNumber, '的数字总和是', total)
```

这使用了与之前编程挑战中类似的列表数字求和方法（从零开始累加，然后逐个相加）。但在此挑战中，要相加的数字并非预定义的。相反，你必须通过调用 `range` 函数来生成这些数字。为了获得调用 `range` 时正确的上界，你需要在用户输入的数字上加 1，因为 `highEndOfRange` 的值本身不包含在范围内。以下是该程序几次运行的输出：

```
>>>
请输入一个整数：3
从 1 到 3 的数字总和是 6
>>> ================================ RESTART ==============================
>>>
请输入一个整数：10
从 1 到 10 的数字总和是 55
>>> ================================ RESTART ==============================
>>>
请输入一个整数：100
从 1 到 100 的数字总和是 5050
>>> ================================ RESTART ==============================
>>>
请输入一个整数：1000
从 1 到 1000 的数字总和是 500500
>>>
```

### 注意

在 Python 2 中，`range` 函数的工作方式不同。它会创建并返回一个列表。如果请求的范围很大，该列表可能会占用大量内存。在 Python 3 中，`range` 函数不会返回列表。相反，`range` 已成为一种称为生成器的新类型。*生成器*会在需要下一个数字时生成序列中的下一个数字。因此，在 Python 3 的 `for` 循环中使用 `range` 时，你的循环很可能比 Python 2 中的等效代码运行得更快。（Python 2 中的 `xrange` 函数相当于 Python 3 中的 `range` 函数。）

## 科学模拟

在科学界，计算机常被用于模拟大量试验的结果。在每次试验中，一个或多个数据会从所有可能值中被赋予随机值。科学家随后观察多次试验的结果，以判断是否能识别出某种模式。

考虑一个掷骰子的模拟。在我们的模拟中，我们将进行多轮投掷两个六面骰子的操作，然后统计骰子掷出*双数*（即两个骰子显示相同数值或*点数*）的次数。

首先，让我们做一点数学计算，看看预期的答案是多少。在每一轮中，第一个骰子可以取 1 到 6 之间的任何值，第二个骰子也是如此。图 7-2 展示了两个骰子所有可能的投掷结果。

![images/371269_2_En_7_Fig2_HTML.jpg](img/371269_2_En_7_Fig2_HTML.jpg)
图 7-2 两个骰子的可能投掷结果

在这张图中，左侧显示第一个骰子可能的点数，顶部显示第二个骰子可能的点数。在 36 种可能的组合中，有 6 种结果是双数。这意味着我们预期有 6/36，即 1/6，或 16.6666666%的投掷结果是双数。

以下是执行此模拟的代码。我们将要求用户输入轮数，并为每一轮模拟投掷两个骰子：

```
# Dice: count doubles in user-defined number of rounds
import random

# simulate rolling a six-sided die and return its value
def rollOneDie():
    # generate a random numbers between 1 and 6
    thisFace = random.randrange(1, 7)
    return thisFace

nDoubles = 0
maxRounds = input('How many rounds do you want to do? ')
maxRounds = int(maxRounds)
for roundNumber in range(0, maxRounds):
    die1 = rollOneDie()
    die2 = rollOneDie()
    if die1 == die2:
        nDoubles = nDoubles + 1
percent = (nDoubles * 100.0) / maxRounds
print('Out of', maxRounds, 'you rolled', nDoubles, 'doubles, or', percent, '%')
```

在这个程序中，用户指定投掷两个骰子的轮数。举例来说，假设用户想要运行 10 轮骰子投掷。我们接收用户输入的 10，将其转换为整数，并在调用 `range` 函数时使用它。将 0 和 10 传递给 `range` 会构建一个从 0 到 9 的数字集合。这是从零开始计数的例子；0 到 9 共十个数字，因此代码将循环执行十次。`roundNumber` 变量被赋予集合中下一个数字的值，但我们从未在此循环中使用该变量。（如果我们想报告每一轮的结果，可以在每次循环时打印该值。）这里的关键概念是，我们利用 `range` 函数来帮助我们以正确的次数执行循环。本质上，`for` 循环充当了我们的计数器。

在每一轮（每次循环）中，我们调用 `rollOneDie` 函数两次。`rollOneDie` 如其名所示，模拟单个骰子的投掷。我们将结果赋值给两个不同的变量：`die1` 和 `die2`。如果这两个变量值相同，则说明掷出了双数，我们就增加双数的计数。循环结束后，我们计算百分比（乘以 100.0 确保这是浮点数计算），并打印结果。

以下是示例运行的输出：

```
>>>
How many rounds do you want to do? 1000
Out of 1000 you rolled 158 doubles, or 15.8 %
>>>
```

如果我们想再次运行模拟，就必须重新运行程序。相反，让我们对代码进行修改，允许用户继续输入不同的轮数值：

```
# Dice - count doubles in user-defined number of rounds ... repeated
import random

# simulate rolling a six-sided die and return its value
def rollOneDie():
    # generate a random numbers between 1 and 6
    thisFace = random.randrange(1, 7)
    return thisFace

while True:
    nDoubles = 0
    maxRounds = input('How many rounds do you want to do? (Or ENTER to quit): ')
    if maxRounds == "":
        break
    try:
        maxRounds = int(maxRounds)
    except:
        print('Please enter an integer number.')
        continue  #  go back to the while statement
    for roundNumber in range(0, maxRounds):
        die1 = rollOneDie()
        die2 = rollOneDie()
        if die1 == die2:
            nDoubles = nDoubles + 1
    percent = (nDoubles * 100.0) / maxRounds
    print('Out of', maxRounds, 'you rolled', nDoubles, 'doubles, or', percent, '%')
print('OK Bye')
```

在这个版本中，代码已被修改，主体部分现在位于一个更大的 `while` 循环内。每次进入外层 `while` 循环时，我们询问用户想要进行多少轮。程序还包含一个 `try/except` 块，以确保用户输入的值是整数。程序会持续运行模拟，直到用户按下 Enter（Windows）或 Return（Mac）键退出。

以下是输入逐渐增大数值时的运行输出：

```
>>>
How many rounds do you want to do? (Or ENTER to quit): 1000
Out of 1000 you rolled 164 doubles, or 16.4 %
How many rounds do you want to do? (Or ENTER to quit): 10000
Out of 10000 you rolled 1690 doubles, or 16.9 %
How many rounds do you want to do? (Or ENTER to quit): 100000
Out of 100000 you rolled 16638 doubles, or 16.638 %
How many rounds do you want to do? (Or ENTER to quit): 1000000
Out of 1000000 you rolled 166751 doubles, or 16.6751 %
How many rounds do you want to do? (Or ENTER to quit): 10000000
Out of 10000000 you rolled 1666941 doubles, or 16.66941 %
How many rounds do you want to do? (Or ENTER to quit):
OK Bye
>>>
```

这里有两件有趣的事情值得注意。首先，这些模拟运行得非常快。即使是最后一轮，我们进行了一千万次投掷，程序也只花了短短几秒钟。其次，请注意，我们运行的轮数越多，答案就越精确——它越来越接近预测值 16.6666666。

由于这两个原因，Python 在科学界越来越受欢迎。科学家们经常设置这样的随机模拟，然后大量运行以检验理论。此外，结果的随机分布极其均匀。我们得到的结果非常接近 16.666666，这正证明了这一点。

## 列表操作

让我们再次回到购物清单的例子，但这次考虑一下典型家庭中购物清单会发生什么。一次购物之旅结束后，你可能会在冰箱上贴一张新的空白购物清单。当你注意到杂货快用完时，就会往清单上添加物品。所以，也许你某天添加了三件物品，第二天又添加了两件，第三天又添加了一件。后来，你在食品储藏室移动一盒麦片时，发现了一盒藏起来的饼干，而它正好在你的清单上。你回到清单上，划掉了饼干。如果你的清单变长了，你可能希望在添加物品之前先检查该物品是否已存在于清单中。你可能还想统计某个物品出现的次数，看看它是否出现不止一次。

Python 提供了许多内置操作，允许你操作和搜索列表。这些操作的语法与我们之前看到的略有不同。以下是通用语法：

```
.<方法名>()
```

### 计算机科学中的“对象”

在计算机科学领域，有一个重要的概念叫做*对象*。我对对象的定义是：*随时间变化的数据——以及作用于这些数据的代码*。虽然对象超出了本书的讨论范围，但我可以告诉你，在 Python 内部，所有列表都是作为对象实现的。*数据*（根据我的定义）是列表的内容——即元素的集合。*代码*（根据我的定义）是作用于任何列表的操作。这些列表操作之所以适用于任何列表，正是因为它们都是列表。从这个意义上说，每个列表对象都“知道”如何执行这些操作。通常，每个对象的代码都由函数提供，但这些函数有另一个名称。当函数应用于对象时，它们被称为*对象的方法*。以下是调用对象方法的语法：

```
.<方法名>()
```

这就是为什么表 7-1 中的列表操作语法看起来是这样的。

表 7-1

*内置列表操作*

| 操作 | 描述 |
| --- | --- |
| `` `<list>.append(<thing>)` `` | 将 `<thing>` 添加到列表末尾 |
| `` `<list>.count(<thing>)` `` | 返回 `<thing>` 在 `<list>` 中出现的次数 |
| `` `<list>.extend(<otherList>)` `` | 将 `<otherList>` 中的所有元素追加到 `<list>` 中 |
| `` `<list>.index(<thing>)` `` | 返回 `<thing>` 在 `<list>` 中首次出现的索引 |
| `` `<list>.insert(<thing>, <index>)` `` | 将 `<thing>` 插入到 `<list>` 的 `<index>` 位置 |
| `` `<list>.pop()` `` | 移除并返回 `<list>` 中的最后一个元素 |
| `` `<list>.pop(<index>)` `` | 移除并返回 `<list>` 中指定 `<index>` 处的元素 |
| `` `<list>.remove(<thing>)` `` | 查找 `<thing>` 在 `<list>` 中首次出现的位置并移除它 |
| `` `<list>.reverse()` `` | 反转 `<list>` 中所有元素的位置 |
| `` `<list>.sort()` `` | 将 `<list>` 中的元素从低到高排序 |

所有列表操作的完整文档可以在官方 Python 文档的第 5.1 节中找到，网址为 [`https://docs.python.org/3/tutorial/datastructures.html`](https://docs.python.org/3/tutorial/datastructures.html)。

关键字 `in` 也可以作为运算符与列表一起使用：

```
<值> in <列表>
```

此语法定义了一个布尔表达式，如果该值在列表中找到，则生成 `True`，如果未找到，则生成 `False`。这种类型的表达式可以在 `if` 语句或 `while` 循环中使用。关键字 `not in` 可用于反转结果。

## 列表操作示例：一个库存示例

设想一个冒险游戏，你在其中四处游荡。这类游戏通常允许你管理一个库存。游戏开始时，你一无所有，即一个空库存。当你在环境中移动时，你会找到不同的物品，并将它们添加到你的库存中。在游戏后期，你可能会发现自己需要用到库存中的某些物品来摆脱困境。以下是一个模拟这些操作的代码示例——首先，让我们从头开始建立一个库存：

```
>>> inventoryList = []  # 从一个空列表开始。
>>>
>>> inventoryList.append('treasure')
>>> print(inventoryList)
['treasure']
>>>
>>> inventoryList.append('magic stones')
>>> print(inventoryList)
['treasure', 'magic stones']
>>>
>>> inventoryList.append('potion')
>>> print(inventoryList)
['treasure', 'magic stones', 'potion']
>>>
```

我们从空列表开始，每找到一件物品，就将其追加到列表中。现在我们的列表有三个元素。在游戏后期，我们得知要杀死一条龙，需要向它投掷一些魔法石：

```
>>> print('magic stones' in inventoryList)
True
>>>
>>> indexOfStones = inventoryList.index('magic stones')
>>> itemToThrow = inventoryList.pop(indexOfStones)
>>> print(inventoryList)
['treasure', 'potion']
>>> print(itemToThrow)
magic stones
>>>
```

首先，我们使用 `in` 运算符检查库存中是否有魔法石。确认有魔法石后，我们使用 `index` 操作查找魔法石在库存中的位置。一旦找到它们的索引，我们就使用 `pop` 操作将魔法石从库存列表中移除，并将其放入一个变量中，以便随后向龙投掷。

## 披萨配料示例

让我们通过构建一个创建和修改列表的程序来结束本章，该程序将使用许多内置列表操作、`while` 循环和 `for` 循环。

在这个示例程序中，你经营一家披萨店。顾客可以在披萨上添加任何他们想要的配料。你的程序需要满足他们的需求。该程序将处理以下操作：

*   `a` *或* `add`：添加一种配料
*   `c` *或* `change`：更改一种配料
*   `o` *或* `order`：订购当前披萨
*   `q` *或* `quit`：退出程序
*   `r` *或* `remove`：移除一种配料
*   `s` *或* `startover`：重新开始制作当前披萨

以下是程序的伪代码：

```
函数 显示披萨配料
如果没有配料，则说明没有配料
否则
将每种配料单独打印在一行上
打印欢迎信息、说明和菜单的大格式
无限循环
显示菜单的短格式
询问用户想要做什么：
如果 "add"
询问用户要添加什么配料，添加它
否则如果 "change"
找到要更改的配料
询问用户要更改为哪种配料，更改它
否则如果 "order"
显示正在订购的披萨
感谢用户
询问是否要再订一个
如果是，重新开始
否则退出
否则如果 "remove"
询问用户要移除哪种配料
如果找到该配料则移除它
否则如果 "startover"
重置为初始状态
否则
告诉用户我们无法理解
显示当前披萨
```

基于这种方法，我们可以用 Python 编写代码。驱动此程序的一个关键概念是，我们将用户的配料选择维护为一个 Python 列表。代码的每个部分都使用不同的列表操作来操作该列表。这是迄今为止我们看到的最长的程序。如果你慢慢阅读代码，看看它如何与伪代码匹配，应该不难理解：

```
# 披萨配料程序

# 显示配料列表的函数
def showPizzaToppings(theList):
    print()
    if len(theList) == 0:
        print('您的披萨没有配料。')
    else:
        print('您的披萨配料如下：')
        print()
        for thisItem in theList:  # 遍历列表，打印每一项
            print('   ' + thisItem)
        print() # 空行

# 主代码
print('欢迎来到我的披萨店，您可以在这里选择配料。')
print('根据提示，输入您想执行操作的首字母或完整单词。')
print()
print('---- 操作列表 ----')
print('a/add           添加配料')
print('c/change      更改配料')
print('o/order         订购披萨')
print('q/quit           退出')
print('r/remove       移除配料')
print('s/startover    重新开始')
print()
toppingsList = [ ]  # 初始化为空列表
while True:
    print('您想做什么？')
    menuChoice = input('   add, change, order, quit, remove, startover: ')
    if (menuChoice == 'a') or (menuChoice == 'add'):  # 添加配料
        newTopping = input('输入要添加的配料：')
        toppingsList.append(newTopping)  # append 将元素添加到列表末尾
    elif (menuChoice == 'c') or (menuChoice == 'change'):  # 更改配料
        oldTopping = input('您想更改哪种配料：')
        if oldTopping in toppingsList:  # 检查配料是否在列表中
            index = toppingsList.index(oldTopping)  # 找到它在列表中的位置
            newTopping = input('新的配料是什么：')
            toppingsList[index] = newTopping   # 在该索引处设置新值
        else:
            print(oldTopping, '未找到。')
    elif (menuChoice == 'o') or (menuChoice == 'order'):  # 订购披萨
        showPizzaToppings(toppingsList)
        print()
        print('感谢您的订单！')
        print()
        another = input('您还想再订一个披萨吗 (y/n) ? ')
        if another == 'y':
            toppingsList = [ ]  # 重置为空列表
        else:
            break
    elif (menuChoice == 'q') or (menuChoice == 'quit'): # 退出
        break
    elif (menuChoice == 'r') or (menuChoice == 'remove'):  # 移除配料
        delTopping = input('您想移除哪种配料：')
        if delTopping in toppingsList:  # 检查配料是否在列表中
            index = toppingsList.index(delTopping)  # 找到它的位置
            toppingsList.pop(index)    # 移除它
            # 以上代码仅移除该配料的第一个出现项。
        else:
            print(delTopping, '未找到')
    elif (menuChoice == 's') or (menuChoice == 'startover'):  # 重置为无配料
        print("好的，我们重新开始。")
        toppingsList = [ ]  # 重置为空列表
    else:
        print("呃……抱歉，我不确定您说了什么，请再试一次。")
    showPizzaToppings(toppingsList)  # 显示披萨上的配料列表
print()
print('再见')
```

这个程序的关键在于主代码部分的 `toppingsList` 列表变量。它初始化为空列表，代表一个没有配料的披萨。然后用户可以添加配料，程序会使用 `append` 操作将配料添加到列表末尾。对于更改操作，我们首先使用 `in` 运算符确保要更改的配料存在于配料列表中。如果存在，我们通过找到旧配料所在的索引，用新配料替换旧配料。订购操作最终会将 `toppingsList` 重置为空列表。如果用户要求移除配料，程序会检查该配料是否在列表中，如果在，则找到该配料的索引并使用 `pop` 操作将其移除。重新开始操作则直接重置为空列表。

程序顶部是一个打印配料列表的小函数。如果没有配料，函数会打印相应信息。否则，它会使用 `for` 循环遍历披萨配料列表，并将每个配料单独打印在一行上。一次典型运行的输出可能如下所示：

```
Welcome to my Pizzeria, where you get to choose your toppings.
When prompted, enter the first letter or the full word what you want to do.
---- Operations ----
a/add           Add a topping
c/change      Change a topping
o/order         Order the pizza
q/quit           Quit
r/remove       Remove a topping
s/startover    Start over
What would you like to do?
add, change, order, quit, remove, startover: add
Type in a topping to add: mushrooms
The toppings on your pizza are:
   mushrooms
What would you like to do?
add, change, order, quit, remove, startover: a
Type in a topping to add: pineapples
The toppings on your pizza are:
   mushrooms
   pineapples
What would you like to do?
add, change, order, quit, remove, startover: uvwxyz
Uh ... sorry, I'm not sure what you said, please try again.
The toppings on your pizza are:
   mushrooms
   pineapples
What would you like to do?
add, change, order, quit, remove, startover: add
Type in a topping to add: bacon
The toppings on your pizza are:
   mushrooms
   pineapples
   bacon
What would you like to do?
add, change, order, quit, remove, startover: change
What topping would you like to change: bacon
What is the new topping: pepperoni
The toppings on your pizza are:
   mushrooms
   pineapples
   pepperoni
What would you like to do?
add, change, order, quit, remove, startover: r
What topping would you like to remove: pineapples
The toppings on your pizza are:
   mushrooms
   pepperoni
What would you like to do?
add, change, order, quit, remove, startover: o
The toppings on your pizza are:
   mushrooms
   pepperoni
Thanks for your order!
Would you like to order another pizza (y/n) ? n
Goodbye
>>>
```

## 总结

在本章中，你学习了如何存储、访问、检索和操作称为*列表*的有序数据集合。你了解到列表由元素组成，每个元素都有一个称为*索引*的位置。在 Python 中，列表使用方括号定义，元素之间用逗号分隔。我们可以通过使用方括号语法并指定所需元素的索引来引用列表中的单个元素。索引可以是常量、变量或表达式。

我们构建了一个有趣的 Mad Libs 游戏，然后将其修改为使用列表。程序从多个列表中随机选择单词。我们使用 `len` 函数来查找列表中有多少个元素。你看到了如何将列表作为函数调用中的参数使用。

然后我们探讨了迭代的主题——即访问列表中所有元素的能力。为此，我们使用了 `for` 语句并构建了一个 `for` 循环。我们使用迭代来对列表中的数字求和。我们发现 `range` 函数可用于生成连续整数的列表，并且经常在 `for` 循环中使用。我们演示了如何使用 `range` 函数通过设定迭代次数来运行循环。

最后，我们介绍了一些可用于修改和搜索列表内容的列表操作。我们以一个演示程序结束，该程序将披萨配料列表维护为一个列表，并使用这些列表操作来实现功能。