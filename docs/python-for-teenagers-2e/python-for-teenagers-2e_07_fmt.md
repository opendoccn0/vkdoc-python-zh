# 7. 利用函数、模块和内置功能节省时间

既然我们已经正式创建了第一个完整的 Python 应用程序（如果你在跳着读，那是在第 6 章！），现在是时候开始学习如何真正驾驭我们的编程能力，成为我们能成为的最好的程序员了。

到目前为止，在本书中，我们已经多次提到尽可能高效地编写代码的重要性。高效编码不仅能增加我们一天能完成的工作量，还有其他几个好处。首先，它有助于确保我们的程序尽可能少地使用内存和处理能力；其次，它有助于减少代码中的错误数量。后者之所以能实现，是因为自然而言，我们输入的越少，输错内容或出现编程逻辑或语法错误的机会就越少。

高效工作的一部分涉及在创建新程序时反复重用经过测试和验证的代码片段。这些代码片段通常用于执行常见任务，可能只有几行简单的代码，也可能有数千行。然而，关键点在于我们知道它们能正常工作，并且无需一遍又一遍地输入所有这些代码，我们只需将它们保存在自己的小文件中，并在需要时导入到程序中，从而节省大量时间和避免错误。

当以这种方式使用时，这些代码片段被称为模块。简单来说，模块就是一个包含代码的文件。仅此而已。

到目前为止，我们在本书中已经使用过几个模块，包括 `time` 和 `random`。在本章中，我们不仅将学习如何创建自己的模块，还将了解 Python 提供的一些更流行和常用的模块。毕竟，Python 内置的经过验证的丰富模块库，以及由庞大的 Python 社区创建的模块，正是使 Python 从一开始就成为如此强大且重要的编程语言的原因之一！

所以，放下那些美味的玉米味薯片，擦掉手指上的奶酪粉（确保不要弄到你那件花哨的新斗篷上！），准备好进一步扩展你的编程能力，我们将深入探讨任何超级英雄程序员都拥有的终极武器——模块！

## 定义模块

既然我们已经知道了什么是模块，你可能会好奇，一个模块具体可以包含什么内容。基于我们之前的定义，一个模块可以包含任何代码。它可以是一组函数，可以是一个向用户屏幕写入大量文本的脚本，可以包含一个变量列表，甚至可以是一些将其他模块导入到你程序中的代码行。

只要它是一个 Python 文件（`.py`）并包含代码，它就是一个模块。

从技术上讲，Python 中有三种类型的模块。它们是：

*   内置模块

*   包

*   自定义模块

### 内置模块

*内置模块*指的是那些已经是 Python 库标准组成部分的模块和函数。当你安装 Python 时，这些模块会预装好。它们包含一些有用的函数，例如 `datetime`（用于处理日期和时间数据类型）、`random`（用于随机生成数字）和 `socketserver`（用于创建网络服务器框架）。

你应该已经熟悉一些内置模块了，因为我们在本书的示例中使用过它们。Python 自带了许多标准的内置模块。要查看完整列表，你可以访问 [`https://docs.python.org/3.11/py-modindex.html`](https://docs.python.org/3.11/py-modindex.html)。但请注意，这个列表会随着每个版本而变化，所以在访问 Python.org 网站时，请务必检查你正在使用的 Python 版本。

当然，查看 Python 内置模块列表的一个更简单的方法是直接使用下面这段代码：

```python
# 打印 Python 内置模块列表
print(help("modules"))
```

当你运行这段代码时，Python 会打印出你当前已安装的所有内置模块的列表，类似于这样：

请稍等，我正在收集所有可用模块的列表…

```
BooleanExamples            _testmultiphase     gettext        reprlib
BooleanLogic               _thread             glob           rlcompleter
ConditionalStatements      _threading_local    grep           rpc
Count10                    _tkinter            gzip           rstrip
DoomsdayClock              _tracemalloc        hashlib        run
Example1                   _warnings           heapq          runpy
InfiniteLoop               _weakref            help           runscript
LearningText               _weakrefset         help_about     sched
ListExample                _winapi             history        scrolledlist
LogicalOperatorsExample    abc                 hmac           search
MathIsHard                 aifc                html           searchbase
MultipleElifs              antigravity         http           searchengine
OrExample                  argparse            hyperparser    secrets
PowersWeaknesses           array               idle           select
RandomGenerator            ast                 idle_test      selectors
...
```

当然，看到内置模块列表很棒，但如果不登录互联网去搜索，能知道它们实际是做什么的就更好了。幸运的是，Python 也有两个内置功能可以帮助解决这个问题！

第一个是 `.__doc__`——也称为 *docstring* 或文档字符串。你遇到的每个模块在其定义中都应该有一个 docstring，它基本上充当了“文档”，说明该函数或模块的用途。要读取模块的文档，我们可以通过以下方式调用这个 docstring：

```python
# 首先我们必须导入模块
import time
# 然后我们可以打印出它的文档
print(time.__doc__)
```

你想要查看其文档的模块名称放在 `.__doc__` 命令之前。

如果你把这段代码放在一个文件中并运行它，结果将如下所示：

```
This module provides various functions to manipulate time values.
There are two standard representations of time.  One is the number
of seconds since the Epoch, in UTC (a.k.a. GMT).  It may be an integer
or a floating point number (to represent fractions of seconds).
The Epoch is system-defined; on Unix, it is generally January 1st, 1970.
The actual value can be retrieved by calling gmtime(0).
The other representation is a tuple of 9 integers giving local time.
The tuple items are:
year (including century, e.g. 1998)
month (1-12)
day (1-31)
hours (0-23)
minutes (0-59)
seconds (0-59)
weekday (0-6, Monday is 0)
Julian day (day in the year, 1-366)
DST (Daylight Savings Time) flag (-1, 0 or 1)
If the DST flag is 0, the time is given in the regular time zone;
if it is 1, the time is given in the DST time zone;
if it is -1, mktime() should guess based on the date and time.
```

还有另一种查看文档的方法——事实上，你可能希望两种方法都用，因为这两个命令的文档可能不同。例如，如果你输入这段代码

```python
# 首先我们必须导入模块
import time
# 然后我们可以使用第二种方法打印出它的文档
help(time)
```

并运行它，你会得到一个与使用 `.__doc__` 时不同的、更冗长的响应：

# `time` 模块

## 内置模块 `time` 的帮助信息

```
Help on built-in module time:
NAME
time - This module provides various functions to manipulate time values.
DESCRIPTION
There are two standard representations of time.  One is the number
of seconds since the Epoch, in UTC (a.k.a. GMT).  It may be an integer
or a floating point number (to represent fractions of seconds).
The Epoch is system-defined; on Unix, it is generally January 1st, 1970.
The actual value can be retrieved by calling gmtime(0).
The other representation is a tuple of 9 integers giving local time.
The tuple items are:
year (including century, e.g. 1998)
month (1-12)
day (1-31)
hours (0-23)
minutes (0-59)
seconds (0-59)
weekday (0-6, Monday is 0)
Julian day (day in the year, 1-366)
DST (Daylight Savings Time) flag (-1, 0 or 1)
If the DST flag is 0, the time is given in the regular time zone;
if it is 1, the time is given in the DST time zone;
if it is -1, mktime() should guess based on the date and time.
```

这个结果实际上只是将要打印的整个文档的一小部分。

要查看区别，请尝试同时使用这两种方法。将这段代码输入到一个名为 `printDocumentation.py` 的新 Python 文件中并运行，检查结果以查看差异：

```python
# 首先我们必须导入我们想要查看其文档的模块
import time
# 使用 .__doc__ 或 docstring 打印文档
print (time.__doc__)
# 创建一个分隔线，以便我们可以看到下一组文档从哪里开始
print("以下是使用 HELP 的样子...")
print("######################################")
# 使用 help() 打印文档
help(time)
```

这段代码的结果太大，无法包含在本书中，但请随意自己运行程序以查看所有文档。请务必注意哪个文档属于我们用来读取 docstring 的哪种方法。

## 包

在导入模块之前，你首先需要安装它——前提是该模块未随 Python 安装包预装。安装非标准包（或社区开发的包）的一种方法是使用名为 `pip` 的内置工具。在大多数当前版本的 Python 中，`pip` 会自动安装，因此除非你使用的是旧版 Python，否则应该已经准备就绪。

`pip` 是一个安装程序，随 Python 3.4 及以上版本捆绑提供。要使用该程序，你需要打开命令行窗口（可通过“开始”菜单，运行，然后输入 `CMD` 来打开）。在命令行中，只需输入“`pip`”即可查看可用的 `pip` 命令列表。

目前，你只需要了解一个简单的 `pip` 命令：`install`。但在使用它之前，我们通常需要检查是否已经安装了想要安装的包。

为此，我们回到 IDLE 并输入：

```python
import 
```

例如，如果我们想检查是否安装了 `time` 模块，可以输入：

```python
import time
```

如果收到错误提示，说明该模块尚未安装。

要解决这个问题，我们回到命令行（即 `CMD`）并安装该模块。以 `Pygame` 包为例，这是一个常用于视频游戏开发的流行包（我们将在后续章节中介绍）。

在命令提示符下，只需输入：

```
python -m pip install Pygame
```

几秒钟后，命令行将开始下载并安装该包。安装完成后，你会看到类似图 7-1 的消息。

![](img/468718_2_En_7_Fig1_HTML.jpg)

5 行 Python 代码。中间的文字内容如下：正在安装收集的包：`Pygame`。成功安装 `Pygame` 2.5.1。

图 7-1

恭喜！你已经成功安装了第一个 Python 包。

## 创建你自己的模块

使用现有的内置模块和包是提高程序效率、减少错误的好方法。另一个能帮你节省时间、避免大量敲键盘抓狂（比如深夜调试程序或听*金属乐队*时经常发生的情况）的工具，就是创建你自己的模块，并反复使用。

创建模块的第一步是创建一个函数，该函数可以在另一个程序中被调用或引用。在本练习中，我们需要两个 Python 文件。首先，创建实际模块，供主程序使用。

创建一个名为 `ourFirstModule.py` 的文件，并输入以下代码：

```python
# 使用 def 定义你的函数
def firstFunction():
print("这是我们的第一个函数！")
```

保存文件并尝试运行。虽然你可以看到程序确实执行了，但似乎什么也没发生。这是因为我们只定义了函数的功能，但尚未调用它，也没有让它执行任何操作。

要实际使用这个函数，我们需要从另一个文件中调用它。

创建另一个名为 `testingModule.py` 的文件，并输入以下代码：

```python
# 首先导入我们的模块
# 通过文件名（不含 .py 扩展名）导入模块
import ourFirstModule
# 现在调用函数来使用它
ourFirstModule.firstFunction()
```

运行此文件时，你应该看到以下结果：

```
这是我们的第一个函数！
```

恭喜，你已经创建了第一个模块，并成功在另一个程序中调用了它！

当然，模块中可以包含多个函数，所以让我们再添加几个函数，并练习在文件中调用它们。重新打开 `ourFirstModule.py` 文件，将代码修改为如下形式：

```python
# 定义你的函数
def firstFunction():
print("这是我们的第一个函数！")
# 定义第二个函数
def secondFunction():
print("看，第二个函数！")
# 定义一个变量
a = 2+3
```

接下来，我们需要编辑 `testingModule.py` 文件，以使用新定义的函数和变量。修改代码，使其类似如下：

```python
# 首先导入我们的模块
# 通过文件名（不含 .py 扩展名）导入模块
import ourFirstModule
# 现在调用函数来使用它
ourFirstModule.firstFunction()
# 调用第二个函数
ourFirstModule.secondFunction()
# 调用并打印模块中的变量
print("a 的值是：",ourFirstModule.a)
```

这段代码不仅调用了两个函数，还打印了变量 `a` 的值。我们通过 `print(ourFirstModule.a)` 实现这一点。其中 `ourFirstModule` 引用了 `ourFirstModule.py` 文件，告诉 Python 从何处获取函数，而 `.a` 则指定要打印的变量。例如，如果变量名为 `lastName`，代码将变为：`print(ourFirstModule.lastName)`。

最后，与创建的任何代码一样，我们始终要确保记录我们的工作。之前，我们使用 `.__doc__` 和 `help()` 来打印模块的文档。现在，我们将使用多行注释（即三组双引号）来创建自己的文档。

打开 `ourFirstModule.py` 文件，修改第一个函数 `firstFunction()` 的代码，添加以下注释：

```python
# 定义你的函数
def firstFunction():
""" 这是 firstFunction() 的文档（即文档字符串）
我们可以在此处提供使用示例，或记录函数的作用
这样未来的程序员（或未来的我们自己）可以阅读
firstFunction 的“帮助文件”，了解其用途
"""
print("这是我们的第一个函数！")
```

如前一章所述，第一组缩进的 `"""` 与结束的 `"""` 之间的所有内容都被视为注释或文档。

现在，打开 `testingModule.py` 文件，添加以下代码以打印文档：

```python
# 打印 firstFunction() 的帮助文件
help(ourFirstModule)
```

你可以将此代码放在文件中的任何位置，但我选择将其直接放在打印 firstFunction 的 `print()` 函数下方。

运行程序，你应该看到以下结果：

```
这是我们的第一个函数！
Help on module ourFirstModule:
NAME
ourFirstModule - # 定义你的函数
FUNCTIONS
firstFunction()
这是`firstFunction()`的文档（即文档字符串）
我们可以在此处提供使用示例，或记录函数的作用
这样未来的程序员（或未来的我们自己）可以阅读
`firstFunction`的“帮助文件”，了解其用途
secondFunction()
DATA
a = 5
看，第二个函数！
a的值是：5
```

## 常见内置函数

Python 拥有许多出色的内置函数，本书到目前为止已经介绍了不少。但就像可靠的工具腰带中的物品一样，手头的工具永远不嫌多。当然，一瓶鲨鱼驱避剂可能看起来很荒谬，但等你遇到那个能憋气还能和鲨鱼说话的家伙时，你还会觉得鲨鱼驱避剂可笑吗？

Python 有近 70 个内置函数，其中大部分你作为程序员都会用到。现在，我们将讨论一些之前跳过的常见函数。我们将按类别逐一介绍，先从字符串函数开始。

### 字符串函数

顾名思义，字符串函数就是作用于字符串的函数。我们已经介绍过几个，包括`str.upper()`和`str.lower()`，它们分别用于将字符串转换为大写和小写。

除了实际转换字符串的大小写，你还可以检查字符串内容的大小写状态。例如，你可能想知道用户是否输入了全大写字母。要进行检查，可以使用以下代码：

```python
# 创建一个全大写的字符串
testString = "I AM YELLING!"
print("用户在大喊大叫吗？")
# 检查 testString 的值是否全部由大写字母组成
print(testString.isupper())
```

在这个例子中，我们使用了名为`str.isupper()`的字符串函数来检查字符串是否包含大写字母。如果你运行这段代码，你会得到一个布尔值响应（True 或 False）：

```
用户在大喊大叫吗？
True
```

请注意，如果字符串中有任何一个字符是小写，它将返回`False`值，因为该函数检查的是整个字符串是否包含大写字母。

如果我们想检查字符串是否全为小写，我们会使用字符串函数`str.islower()`，如下所示：

```python
# 创建一个全大写的字符串
testString = "I AM YELLING!"
print("用户在大喊大叫吗？")
# 检查 testString 的值是否全部由大写字母组成
print(testString.islower())
```

当然，在这个例子中，它会返回`False`。

有时我们可能想检查用户输入的是哪种类型的字符。例如，如果用户正在填写表单，我们想知道他们的名和姓，我们不希望他们输入数字值——除非他们是机器人、外星人，或者一个很酷的说唱歌手，你懂的。

要检查一个字符串是否只包含字母（且不含数字），你可以使用`str.isalpha()`：

```python
# 创建一个字符串来检查变量是否只包含字母
firstName = "James8"
# 检查 firstName 的值是否包含任何数字
print("你的名字包含字母吗？")
if firstName.isalpha() == False:
    print("你是什么，机器人吗？")
```

由于字符串`firstName`的值不仅仅包含字母（其中包含一个数字），因此`if`返回`False`值，导致`print()`函数打印出其文本：

```
你的名字包含数字吗？
你是什么，机器人吗？
```

如果`firstName`*只*包含字母字符（A–Z 和 a–z），`if`会返回`True`，并且不会打印任何内容。

我们还可以检查值是否仅为数字或只包含数字。例如，我们可能想确保某人在输入社保号或电话号码字段时没有输入字母。要检查字符串中是否只有数字，我们使用函数`str.isnumeric()`：

```python
# 创建一个字符串来检查变量是否只包含数字
userIQ = "2000"
# 检查 userIQ 的值是否只包含数字且没有字母
if userIQ.isnumeric() == False:
    print("请输入数字！")
else:
    print("恭喜，你分得清数字和字母！")
```

同样，我们检查`userIQ`是否只包含数字的评估结果是`True`还是`False`。由于`userIQ`只包含数字——且没有字母——结果为 True，我们得到结果：

```
恭喜，你分得清数字和字母！
```

我们还可以检查字符串是否只包含空格——也称为空白字符。为此，我们使用函数`str.isspace()`：

```python
# 检查 UserIQ 的值是否全部由空格或空白字符组成
if userIQ.isspace() == True:
    print("请输入空格以外的值，你这个笨蛋！")
```

由于`userIQ`并非全部由空格组成，所以什么也不会发生。如果它全是空格，Python 就会执行我们定义的`print()`函数。

另一个有用的字符串函数是`len()`，它可以让我们计算字符串中的字符数。你可能会问自己：“我到底为什么要这么做？”答案很简单：你可能想限制变量中的字符数，比如密码，或者确保它有足够的字符。

或者，也许你像我一样有强迫症，觉得有必要数一切东西。我认为这是我众多超能力之一……

要计算字符串中的字符数，你可以使用类似这样的代码：

```python
# 使用 len() 创建一个变量来计算其包含的字符数
testPassword = "MyPasswordIsPassword!"
print(len(testPassword))
```

当你运行这段代码时，你会得到结果：

```
23
```

#### 数字函数

现在我们已经学习了一些新的字符串函数，让我们继续学习数字处理。我们之前研究过几个帮助我们处理数字的函数，以及让我们能够进行巧妙数学运算而不伤脑筋的运算符（至少不会太伤脑筋）。

为了让我们的脑子对数字更在行（别告诉你的英语老师我这么写！），让我们来看看更多能提升我们编程技能、让我们看起来像传说中的火箭科学家的函数。

有时在处理数字时，我们会被要求告诉老板哪个数字比其他所有数字都大。要找出一个数字序列中的最大值，我们使用`max()`。

```python
# 创建一个包含一组数字的列表
studentGrades = [100, 90, 80, 70, 60, 50, 0]
# 使用 max() 找出 studentGrades 列表中的最高数字
print("studentGrades 列表中的最高成绩是多少？")
print("答案：")
print(max(studentGrades))
```

如果我们运行这段代码，结果将是：

```
studentGrades 列表中的最高成绩是多少？
答案：
100
```

因为`100`是我们列表`studentGrades`中的最高值。如果我们想找出一个数字列表中的最小值，我们会使用`min()`：

```python
# 创建一个包含一组数字的列表
studentGrades = [100, 90, 80, 70, 60, 50, 0]
# 使用 max() 找出 studentGrades 列表中的最高数字
print("studentGrades 列表中的最高成绩是多少？")
print("答案：")
print(max(studentGrades))
# 使用 min() 找出 studentGrades 列表中的最低数字
print("studentGrades 列表中的最低成绩是多少？")
print("答案：")
print(min(studentGrades))
```

运行后，这段代码输出：

```
studentGrades 列表中的最高成绩是多少？
答案：
100
studentGrades 列表中的最低成绩是多少？
答案：
0
```

我们也可以在不创建列表的情况下使用`min()`和`max()`。要将它们作为独立函数使用，你可以输入：

```python
print(min(100, 90, 80, 70, 60, 50, 0))
print(max(100, 90, 80, 70, 60, 50, 0))
```

> **注意**
> 你也可以对字符串使用`min()`和`max()`——例如，对从 a 到 z 列出的字母表使用 min 会返回“a”，而使用`max()`会返回“z”。

另一个常见的操作是计算给定列表中所有数字的总和。也许你需要计算公司的总工资或总工时。为此，你可以使用`sum()`函数。让我们用以下代码来求和：

```python
# 创建另一个包含更多数字的列表，代表工资总额
totalPayroll = [500, 600, 200, 400, 1000]
# 使用 sum() 计算列表中数字的总和
print("这周我们付给员工多少钱？")
print("工资总额为：")
print(sum(totalPayroll))
```

这个例子的输出将是：

```
这周我们付给员工多少钱？
工资总额为：
2700
```

## 练习你的新函数

我们为你的超级英雄编程实用腰带增添了许多新函数。现在是时候练习所学内容，磨炼你的技能了。下面你将看到我们在本章中学习过的新字符串函数列表，以及我们摆弄过的一些新数字/数学函数列表。

请随意在自己的环境中输入这些代码，并探索使用这些简单而强大的函数的新奇有趣方式。

### 字符串函数示例

```python
# 创建一个全大写字母的字符串
testString = "I am YELLING!"
# 创建一个字符串，用于检查变量是否只包含字母
firstName = "James8"
# 创建一个字符串，用于检查变量是否只包含数字
userIQ = "2000"
# 创建一个变量，使用 len() 计算其包含的字符数
testPassword = "MyPasswordIsPassword!"
# 下面测试一系列函数
print("用户在大喊吗？")
# 检查 testString 的值是否全部由大写字母组成
print(testString.isupper())
# 检查 firstName 的值是否包含任何数字
print("你的名字包含数字吗？")
if firstName.isalpha() == False:
    print("怎么，你是机器人吗？")
# 检查 userIQ 的值是否只包含数字，不含字母
if userIQ.isnumeric() == False:
    print("请只输入数字！")
else:
    print("恭喜，你分得清数字和字母！")
# 检查 UserIQ 的值是否全部由空格或空白字符组成
if userIQ.isspace() == True:
    print("请输入一些内容，而不是一堆空格，笨蛋！")
# 计算密码中的字符数
print("让我们看看 testPassword 有多少个字符！")
print("我数到：")
print(len(testPassword))
```

### 数字函数示例

```python
# 创建一个包含一组数字的列表
studentGrades = [100, 90, 80, 70, 60, 50, 0]
# 创建另一个包含更多数字的列表，代表工资单
totalPayroll = [500, 600, 200, 400, 1000]
# 使用 max() 找出 studentGrades 列表中的最高分
print("studentGrades 列表中的最高分是多少？")
print("答案：")
print(max(studentGrades))
# 使用 min() 找出 studentGrades 列表中的最低分
print("studentGrades 列表中的最低分是多少？")
print("答案：")
print(min(studentGrades))
# 不定义列表，直接使用 min() 和 max()
print(min(100, 90, 80, 70, 60, 50, 0))
print(max(100, 90, 80, 70, 60, 50, 0))
# 使用 sum() 计算列表中数字的总和
print("这周我们付给员工多少钱？")
print("总工资是：")
print(sum(totalPayroll))
```

### 本章小结！

这一章太精彩了！太惊人了！太震撼了！简直是蜘蛛……好吧，我们就说它难以置信，就此打住（嘿，那些大型漫画公司可不拥有这些词！）。

在本章中，你在编程能力上确实向前迈出了一大步，学会了如何创建自己的模块和函数。你还额外学习了一些内置函数，甚至获得了使用 Python 最强大的组件之一——社区创建的包——的能力。

我们涵盖了很多内容，所以，一如既往，以下是本章中我们添加到你的超能力工具箱里的一些精彩内容的总结！

*   模块有三种类型：内置模块、包和自定义模块。

*   内置模块预装在 Python 中，包由第三方供应商/Python 社区创建，自定义模块则是你自己创建的。

*   `help()` 和 `.__doc__` 有助于打印模块的文档或帮助文件：

    *   示例：`help(time)` 和 `print(time.__doc__)`

*   `help("modules")` 列出当前 Python 安装中所有可用的模块。

*   `import` 将模块导入到你的程序中。

    *   示例：`import time`

*   你可以使用命令行上的 `pip` 安装包：

    ```
    python -m pip install <package_name>
    ```

*   `def` 用于定义函数。

    *   示例：

        ```python
        def firstFunction():
            print("Hello!")
        ```

*   `str.upper()` 和 `str.lower()` 分别将字符串转换为大写和小写。

*   `str.isalpha()`、`str.isnumeric()` 和 `str.isspace()` 都用于检查是否使用了正确的数据类型。

*   `len()` 计算字符串中的字符数。

*   `min()` 和 `max()` 用于查找数字列表或字符串值中的最小值和最大值。

*   `sum()` 计算列表中包含的值的总和。