# 3. 简单数据类型

Python 有许多数据类型。在第 2 章中，你已经了解了一些。作为初学者，为了继续深入学习，你需要非常熟悉字符串、数字（特别是整数和浮点数）以及布尔值。这些是基本数据类型，你几乎在每个程序中都会看到它们。本章将快速介绍这些内容，以及一些有用的内置函数。

注意要点

在本书中，当提到数字时，我指的是数值类型：整数和浮点数的统称。本章还展示了使用布尔值的代码片段，布尔值是整数的子类型。请记住，Python 还支持另一种称为复数的数值类型。有数学背景的学生知道复数有实部和虚部。此外，标准库还支持其他数值类型，例如用于有理数的 `fractions.Fraction`，以及用于用户可定义精度的浮点数的 `decimal.Decimal`。然而，为了简化问题，本章仅讨论涉及字符串、整数、浮点数和布尔值的代码示例。

## 字符串

字符串可以使用单引号、双引号或三引号创建。它们本质上是一系列字符。它们还可以包含符号、数字、空白，甚至引号之间的空字符。也可以将一种引号嵌入到另一种引号中。让我给你展示一些例子：

*   **使用单引号**：'This is truly beautiful'

*   **使用双引号**："This is truly beautiful"

*   **使用三单引号**：'''This is truly beautiful'''

*   **使用三双引号**："""This is truly beautiful"""

*   **在单引号内使用双引号**：'This is "truly" beautiful'

*   **在双引号内使用单引号**："This is 'truly' beautiful"

### 玩转字符串

现在，我将向你展示一些字符串的常见用法。让我们来看下面的代码片段，其目标已在注释中说明。

注意

请从 Apress 网站下载 `ch03_string_usage_file.py` 来验证这些代码段。我没有为每个小代码段创建单独的文件，而是将它们放在一个文件中。我还保留了注释供你参考。如果你愿意，可以将每个代码段写在单独的文件中，或者直接在 Python shell 中执行它们。这些方式都可以。

**代码：**

```python
# 我想打印一个字符，比如井号(#)10 次。
print("#"*10)
```

**输出：**

```
##########
```

**补充说明：**

在本书的各种示例和项目中，我使用这种方法来装饰顶部边框和底部边框。这条语句会打印井号 (#) 十次。同样地，你可以使用 `print("-"*15)` 来打印字符“–”15 次。这样做的好处是什么？你可以用更少的输入写出简洁的代码。

**代码：**

```python
# 我想在字符串中使用一些控制码（例如，\t 和 \n）。
print("How\tare\you?")
print("Hello\nWorld!")
```

**输出：**

```
How are you?
Hello
World!
```

**补充说明：**

字符串可以包含由反斜杠 (`\`) 引导的特殊字符（通常称为**控制码**）。这个例子向你展示了 `\t` 和 `\n` 的用法。你可以看到，当我在字符串 `Hello\nWorld!` 中使用 `\n` 时，字符“`n`”被转义了，文本光标向下移动到了下一行。类似地，当我想在字母之间打印一个制表符时，我使用了 `\t`。

`\n` 和 `\t` 在代码中非常常见。除此之外，还有其他功能。例如，你可以使用 `\b` 表示退格，使用 `\a` 表示发出蜂鸣声。但是 `\b` 和 `\a` 的行为可能会有所不同。为了说明这一点，我们先使用一个 Python 命令 shell：

```python
>>> print("Abc\bd")
Abd
```

现在，在 IDLE 中执行同一行代码。在这种情况下，你会看到 'c' 和 'd' 之间多了一个字符。

**代码：**

```python
# 我想在单引号内打印单词 KFC。
print("'KFC'")
```

**输出：**

```
'KFC'
```

**代码：**

```python
# 我想在双引号内打印单词：HelloWorld!
# 这是一个展示转义字符用法的例子。
print(" \"Hello World!\"")
```

**输出：**

```
"Hello World!"
```

**解释：**

这里，你只是告诉 Python 在反斜杠后面插入该字符（本例中是一个双引号）。

**补充说明：**

这里有一个打印相同内容的替代代码：

```python
print(' "Hello World!" ')
```

然而，如果你尝试以下代码：

```python
print(""HelloWorld""); # 错误
```

你会看到一个语法错误。示例如下：

```
File "", line 1
print(""HelloWorld"")
^^^^^^^^^^^^
SyntaxError: invalid syntax. Perhaps you forgot a comma?
```

**代码：**

```python
# 我想使用一个字符串变量来打印句子 "Baseball is my favorite game"。
fav_game = "Baseball is my favorite game"
print(fav_game)
```

**输出：**

```
Baseball is my favorite game
```

### 使用内置函数

函数是一段可重复使用的代码块，用于执行特定任务，它接收输入（参数）、处理这些输入，并可选地返回结果。现在，我将向你展示一些内置函数（更具体地说是方法）的用法。你可以编写自己的函数，也可以使用 Python 中已经编写好的内置函数。使用“内置函数”这个词，意味着它们已经可供你使用以满足需求。

注意

你将在本书的第 7 章中看到关于函数的详细讨论。

现在显而易见的问题是：你如何知道有哪些可用的函数？在这种情况下，使用 IDE 可以为你提供帮助。你知道我在本书中使用的是 PyCharm IDE。当我调用函数时，它会给我一些特殊的支持。假设你有以下代码：

```python
text1= "Python"
```

现在，如果你输入 `text1`，然后输入一个**点号(.)**，你就可以看到可用的函数。这里有一张截图供你参考（见图 3-1）。

![代码编辑器截图，显示文本对象的字符串方法列表。这些方法包括 `upper()`、`lower()`、`capitalize()` 等，每个方法后面都跟着 `(self)` 并返回字符串类型。界面提示按 Enter 键插入或按 Tab 键替换，并显示“下一个提示”选项。](img/640182_1_En_3_Fig1_HTML.jpg)

图 3-1

当你输入一个字符串变量并加上点号 (.) 时，显示内置函数

让我们使用其中的一些函数。

**代码：**

```python
# 我想用不同的方法连接多个字符串。
text1= "Python"
text2 = "programming language."
print(text1+" is a "+text2) # 使用 + 连接
print(text1,"is a",text2) # 使用逗号连接
# 使用内置的 format 方法
print("{} is a {}".format(text1, text2))
print(f"{text1} is a {text2}") # 使用 f-strings
```

**输出：**

```
Python is a programming language.
Python is a programming language.
Python is a programming language.
Python is a programming language.
```

**解释：**

**你可以用不同的方式连接字符串。在这个代码示例中，我向你展示了四种不同的方法**。前两种方法很直接，我向你展示了加号 (+) 和逗号 (,) 的用法。

在早期，开发者使用内置的 `format` 方法。你可以看到我在字符串中使用了花括号 `{}` 并创建了占位符，`format` 方法会用提供的值填充这些占位符。

最后，我使用了 Python 3.6 中引入的 f-strings。在这种方法中，你在字符串前面加上字母“**f**”，然后将变量注入其中。要将变量注入字符串内部，你需要像本例所示那样，将其包裹在花括号内。

**代码：**

```python
# 我想以大写和小写形式打印单词 Cricket。
game = "Cricket"
print("原始字符串是:" + game)
# 打印大写形式
print(game.upper())
# 打印小写形式
print(game.lower())
```

**输出：**

```
原始字符串是: Cricket
CRICKET
cricket
```

**解释：**

你可以看到 `upper()` 函数将原始字符串转换为大写字符，而 `lower()` 则执行相反的操作。

**代码：**

# 我想同时使用多个函数

```python
hello_text = " Hello, Reader!"
print(f"原始字符串是:{hello_text}")
print(hello_text.upper().islower()) # False
print(hello_text.upper().isupper()) # True
```

**输出：**

```
原始字符串是: Hello, Reader!
False
True
```

**解释：**

这段代码片段表明你可以同时使用多个函数。例如，`hello_text.upper().islower()` 执行了两件事：

首先，它执行了 `hello_text.upper()`，将字符串转换为大写字符，然后在结果字符串上调用了 `islower()` 函数。`islower()` 函数验证了字符串是否是小写。由于原始字符串已被转换为大写字符，因此它返回了 `False`。

下一行代码验证了相反的情况。`isupper()` 函数用于测试结果字符串是否为大写。在你调用此函数之前，你已经将字符串转换为大写字符。这就是为什么这次你在输出中看到 `True` 的原因。

**代码：**

```python
# 我想计算字符串的长度。
text = "Python"
print(f" 字符串 {text} 的长度是 {len(text)}")
```

**输出：**

```
字符串 Python 的长度是 6
```

**解释：**

`len` 函数用于计算字符串的长度。

**代码：**

```python
# 我想检查字符串中字符的索引位置。
fruit = "Mango"
print(f"水果名称是: {fruit}")
# 打印字符串中的单个字符
print(f"索引 0 包含: {fruit[0]}")
print(f"索引 1 包含: {fruit[1]}")
print(f"索引 2 包含: {fruit[2]}")
print(f"索引 3 包含: {fruit[3]}")
print(f"索引 4 包含: {fruit[4]}")
```

**输出：**

```
水果名称是: Mango
索引 0 包含: M
索引 1 包含: a
索引 2 包含: n
索引 3 包含: g
索引 4 包含: o
```

**解释：**

这里，我向你展示了从 0 到 4 的所有索引位置。请注意，数组索引从第 0 个位置开始。因此，`M`、`a`、`n`、`g` 和 `o` 分别存储在索引位置 `0`、`1`、`2`、`3` 和 `4`。这就是为什么 `fruit[0]` 打印第一个字符 `M`，`fruit[1]` 打印下一个字符，依此类推。你在许多其他高级语言（如 Java 和 C++）中也会看到类似的行为。

**代码：**

```python
# 我想获取字符串中某个字符（或单词）的首次出现位置。
text = "abcABc"
print(f"文本是: {text}")
# 打印字符串中的单个字符
print(f"'A' 的首次出现位置在索引: {text.index("A")}")
print(f"'c' 的首次出现位置在索引: {text.index("c")}")
print(f"'bcA' 的首次出现位置在索引: {text.index("bcA")}")
```

**输出：**

```
文本是: abcABc
'A' 的首次出现位置在索引: 3
'c' 的首次出现位置在索引: 2
'bcA' 的首次出现位置在索引: 1
```

**解释：**

如图所示，你可以使用 `index()` 函数来检索字符串中特定字符的首次出现位置。请注意，在字符串内部，我们有两个 c；一个在索引 `2`，另一个在 `5`。但该函数返回了索引位置 `2`。此外，我还搜索了组合字符 `bcA` 的索引位置。因此，你也可以使用相同的函数来查找字符串中的特定单词。

如果特定的字符（或子字符串）不存在于字符串中，你也会看到错误。例如，如果你尝试执行以下代码行

```python
print(text.index("z")) # 此行会导致错误
```

你会看到错误。示例如下：

```
Traceback (most recent call last):
File "E:\MyPrograms\PythonBootcamp\chapter3\string_usage_file.py", line 96, in 
print(text.index("z"))
~~~~~~~~~~^^^^^
ValueError: substring not found
```

错误信息不言自明。你看到这个错误是因为字符 `z` 不存在于字符串 `abcABc` 中。

**代码：**

```python
# 我想检查一个接受多个参数的函数。
# 在这个例子中，我使用 replace 函数。
text = " Hello, John!"
print(f"初始文本是:{text}")
print("现在将名字 'John' 替换为 'Bob'。")
text = text.replace("John", "Bob")
print(f"更改后的文本是:{text}")
```

**输出：**

```
初始文本是: Hello, John!
现在将名字 'John' 替换为 'Bob'。
更改后的文本是: Hello, Bob!
```

**解释：**

请注意，`replace` 函数接受两个参数。我使用第一个参数表示要替换的字符串，使用第二个参数表示反映更改后值的字符串。因此，要将名字 `John` 更改为 `Bob`，我使用了 `text.replace("John", "Bob")`，并将这个更改后的值保存到同一个字符串变量 `text` 中。

#### 问答环节

**问题 3.1 我应该优先使用单引号字符串还是双引号字符串（或者反之）？**

官方文档（请参阅在线链接 [`https://peps.python.org/pep-0008/#string-quotes`](https://peps.python.org/pep-0008/%2523string-quotes)）中说明如下：

> *在 Python 中，单引号字符串和双引号字符串是相同的。本 PEP 对此不做推荐。请选择一个规则并坚持使用。但是，当字符串包含单引号或双引号字符时，请使用另一种引号以避免在字符串中使用反斜杠。这可以提高可读性。*

对于三引号字符串，请始终使用双引号字符，以与 PEP 257 中的文档字符串约定保持一致。

**问题 3.2 你展示了多种字符串拼接的方法。其中，你最喜欢哪一种？**

我最喜欢的方法是使用 f-string。对我来说，它易于阅读和理解。

## 数字

与字符串类似，要打印不带变量的数字，你只需在 `print()` 函数内输入数字即可。请参阅以下带有行内注释的代码段：

```python
print(1) # 打印 1
print(5.7) # 打印 5.7
print(-6.789) # 打印 -6.789
```

以下代码展示了如何使用数字变量（注意，在将数字赋值给变量时没有使用引号）：

```python
# 使用数字类型
number_of_pens=15
print(number_of_pens) # 打印 15
weight=65.3
print(weight) # 打印 65.3
```

### 数字的运用

让我们检查一些数字的常见用例。请阅读以下代码片段，其目标在注释中已说明。

注意

你可以从 Apress 网站下载 **ch03_numbers_usage_file.py** 来验证这些代码段。

**代码：**

```python
# 执行一些基本的算术运算
# 相应的输出在注释中显示
print(1+2) # 打印 3
print(100-79) # 打印 21
print(25* 3) # 打印 75
print(12.88/4) # 打印 3.22
```

**代码：**

```python
# 执行一些复杂的算术运算
# 相应的输出在注释中显示
print(1+2*3) # 打印 7
print((1+2)*3) # 打印 9
print(4/2**3)  # 打印 0.5
print((4/2)**3)  # 打印 8.0
```

**解释：**

在第 2 章中，你学习了运算符的优先级和结合性。在那里，你了解到 `*` 的优先级高于 `+`，而 `**` 的优先级高于 `/`。但是，如图所示，可以使用括号来控制执行顺序。

**代码：**

```python
# 展示数字和字符串之间的区别
string1="10"
string2 = "22"
number1=10
number2=22
print(string1+string2) # 打印 1022
print(number1+number2) # 打印 32
```

**输出：**

```
1022
32
```

**解释：**

加号 `(+)` 运算符用于拼接字符串，但对于数字，它执行加法运算。

**代码：**

```python
# 提高大数字的可读性（使用下划线）
annual_income=12_000_000
print(annual_income)
```

**输出：**

```
12000000
```

**解释：**

你可以看到打印出的数字不包含下划线。

**代码：**

# 我想使用不同的方法拼接字符串和数字。

```python
text1= "Python 版本:"
version=13.0
print("我正在使用",text1, version) # 使用逗号拼接
# 使用 + 进行拼接
print("我正在使用 "+text1+" "+ str(version))
# 使用内置方法
print("我正在使用 {} {}".format(text1, version))
print(f"我正在使用 {text1} {version}") # 使用 f-string
```

**输出：**

```
我正在使用 Python 版本: 13.0
我正在使用 Python 版本: 13.0
我正在使用 Python 版本: 13.0
我正在使用 Python 版本: 13.0
```

**解释：**

你已经看到了字符串拼接的不同方法。这次，你遵循相同的方法，将字符串与数字进行了拼接。

**代码：**

```python
# 我想将字符串转换为整数
# 这里我测试十进制、二进制和十六进制数字
decimal_number_string="8"
binary_number_string="101"
hexadecimal_number_string="B"
print(int(decimal_number_string)) # 打印 8
print(int(decimal_number_string,10)) # 打印 8
print(int(binary_number_string,2)) # 打印 5
print(int(hexadecimal_number_string,16)) # 打印 11
```

**输出：**

```
8
8
5
11
```

**解释：**

这个示例向你展示了如何使用 `int` 函数将字符串转换为数字。你还可以看到这个函数可以处理不同进制的数字。

**附加说明：**

然而，并非所有字符串都可以转换为整数。例如，请看以下内容：

```python
>>> invalid_number="abc"
>>> print(int(invalid_number, 10))
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
    print(int(invalid_number, 10))
          ^^^^^^^^^^^^^^^^^^^^^
ValueError: invalid literal for int() with base 10: 'abc'
```

## 使用内置函数

现在让我们检查一些其他用于数字的内置函数。

**代码：**

```python
# 测试给定的字符串是否为数字字符串
print(f"25 是有效的数字吗？ {"25".isdigit()}")
print(f"'abc' 是有效的数字吗？ {"abc".isdigit()}")
```

**输出：**

```
25 是有效的数字吗？ True
'abc' 是有效的数字吗？ False
```

**解释：**

你可以使用 `isdigit()` 函数来测试字符串是否为数字字符串。例如，如果你执行以下代码段

```python
print(f"25 是有效的数字吗？ {"25".isdigit()}")
print(f"'abc' 是有效的数字吗？ {"abc".isdigit()}")
```

你将收到以下输出：

```
25 是有效的数字吗？ True
'abc' 是有效的数字吗？ False
```

如果你使用 PyCharm IDE，当将光标移到函数上时，可以轻松查看函数定义。为了方便你参考，让我从该 IDE 中截取一张我将光标移到 `isdigit()` 函数上时的截图（见图 3-2）。

![代码编辑器截图，显示 `isdigit()` 的 Python 方法工具提示。工具提示说明 `isdigit(self) -> bool` 如果字符串是数字字符串则返回 `True`，否则返回 `False`。它将数字字符串定义为所有字符都是数字且至少有一个字符的字符串。其中包含一个指向 Python 文档的链接。](img/640182_1_En_3_Fig2_HTML.jpg)

图 3-2

从 PyCharm IDE 中检索 `isdigit` 函数的详细信息

或者，你可以按下键盘快捷键 **Ctrl+Alt+B**，从 `builtins.py` 文件中检索详细信息，如下图所示（见图 3-3）。

![Python 代码编辑器截图，显示字符串类中 `isdigit` 的方法定义。该方法检查字符串是否完全由数字组成，如果是则返回 true。代码包含一个解释函数用途的文档字符串。编辑器采用深色主题并带有语法高亮，以不同颜色显示关键字。](img/640182_1_En_3_Fig3_HTML.jpg)

图 3-3

使用快捷键检索 `isdigit` 函数的详细信息

这种简单的活动可以让你的编程生活变得轻松。**这是另一个有效的用例，展示了 IDE 相对于普通 Python shell 的高效性。** 让我们继续练习。

**代码：**

```python
# 对几个数字进行四舍五入
print(round(2.51))
print(round(5.32))
```

**输出：**

```
3
5
```

**代码：**

```python
# 查找最大值
print(f"1,2,3,4 和 5 的最大值是: {max(1,2,3,4,5)}")
# 查找最小值
print(f"1,2,3,4 和 5 的最小值是: {min(1,2,3,4,5)}")
```

**输出：**

```
1,2,3,4 和 5 的最大值是: 5
1,2,3,4 和 5 的最小值是: 1
```

**解释：**

你可以看到 `max` 函数用于查找数字中的最大值，而 `min` 函数用于查找数字中的最小值。

## 导入 math 模块

在第 7 章中，你将学习**模块**并看到 **import** 语句。使用 `import` 语句，你可以让当前文件中使用之前编写的代码。由于你正在学习一些常用函数的使用，让我先导入数学函数并练习其中一些函数。这些数学函数位于 `math` 模块中。要使用这些函数，请在练习文件的顶部编写以下代码：

```python
from math import *
```

你明白上一行代码很重要。否则，你将无法使用（或访问）这些函数。让我们在以下代码片段中使用其中一些函数。

**代码：**

```python
# 打印 25 的平方根
print(f"25 的平方根是：{sqrt(25)}")
# 打印 6.24 的平方根
print(f"6.24 的平方根是：{sqrt(6.24)}")
```

**输出：**

```
25 的平方根是：5.0
6.24 的平方根是：2.4979991993593593
```

**代码：**

```python
# 查找向上取整值
# 这是大于或等于给定数字的最小整数。
print(f"39.3 的向上取整值是：{ceil(39.3)}")
# 查找向下取整值
# 这是小于或等于给定数字的最大整数。
print(f"39.3 的向下取整值是：{floor(39.3)}")
```

**输出：**

```
39.3 的向上取整值是：40
39.3 的向下取整值是：39
```

**代码：**

```python
# 查找 4 和 14 的最大公约数 (gcd)
print(f"4 和 14 的最大公约数是：{gcd(4,14)}")
# 查找 14 和 63 的最大公约数
print(f"14 和 63 的最大公约数是：{gcd(63,14)}")
```

**输出：**

```
4 和 14 的最大公约数是：2
63 和 14 的最大公约数是：7
```

**代码：**

```python
# 查找 5 的阶乘
print(f"5 的阶乘是：{factorial(5)}")
# 查找 7 的阶乘
print(f"7 的阶乘是：{factorial(7)}")
```

**输出：**

```
5 的阶乘是：120
7 的阶乘是：5040
```

**解释：**

```
5 的阶乘是：5*4*3*2*1=120
7 的阶乘是：7*6*5*4*3*2*1=5040
```

## 布尔值

布尔数据类型可以具有 `True` 或 `False` 值。你可以将其视为一个开关，要么打开，要么关闭。让我们来看一下：

```python
>>> a=True
>>> b=False
>>> type(a)
<class 'bool'>
>>> type(b)
<class 'bool'>
```

你可以看到 `a` 和 `b` 都是 `bool` 类型，用于表示布尔变量。

### 玩转布尔值

让我们从以下非常容易理解的代码片段开始：

```python
>>> a=10
>>> b=5
>>> a>b
True
>>> a<b
False
```

一旦你在下一章学习了条件语句，你就可以编写以下程序：

```python
a=10
b=5
if a>b:
    print(f"{a} 大于 {b}")
else:
    print(f"{a} 小于或等于 b")
```

执行该程序后，你将看到以下输出：

```
10 大于 5
```

很容易理解，因为 `if` 语句（`a>b`）的结果为 `True`，所以你看到了这个输出。

你可以直接将`True`（或`False`）赋值给一个变量。例如，如果你执行以下代码

```
a=True
if a:
    print("你好，读者！")
```

你将看到输出

```
你好，读者！
```

现在，如果你将上一段代码中的`a=True`替换为`a=False`，你将看不到任何输出。

#### 问答环节

**问 3.3 你能讨论一下布尔类型的其他一些用例吗？**

我已经向你展示了一个可以使用此类型的例子。随着你学习的深入，你会发现布尔变量非常有用，并且可以通过多种方式使用它们。为了回答你的问题，让我再举一个例子：假设在一个程序中，你不断递增一个变量的值，并且你想知道递增后的值何时大于 100。为了实现这个想法，你可以设置一个标志变量，一旦条件满足，该变量就会变为`True`。

**问 3.4 我见过一些程序，其中`True`和`False`的行为类似于 1 和 0。例如，以下代码**

```
a=0
if a:
    print("你好，读者！")
else:
    print("条件为假！")
```

**输出“条件为假！”这是正确的行为吗？**

不要忘记`bool`是`int`的一个子类型。在某些代码片段中，你确实可能会观察到这种行为。然而，官方文档（参见[内置类型 – Python 3.​13.​3 文档](https://docs.python.org/3/library/stdtypes.html)）对此提出了警告，内容如下：

> *在许多数值上下文中，`False`和`True`的行为分别类似于整数 0 和 1。但是，不鼓励依赖于此；请改用`int()`进行显式转换。*

## 制作交互式程序

到目前为止，你看到的代码段和程序都不接受用户输入。然而，现实世界的应用程序要灵活得多，并且能够处理用户输入。本节将让你了解如何编写这类程序。

### 接受用户输入

Python 有一个名为`input`的内置函数。你可以使用此函数暂停程序执行并等待用户输入。一旦提供了输入，你就可以将其赋值给你方便使用的变量。

#### 演示 3.1

为了测试这一点，让我们编写一个简单的程序，用户可以在其中提供他的姓名和年龄。我将这些输入存储在一些变量中。然后，我打印这些信息并附带一些附加消息。让我们在你的 Python 文件中输入以下行并保存内容。然后运行程序：

```
# 提供姓名
user_name = input("请输入你的姓名：")
# 输入年龄
user_age = input("请输入你的年龄：")
# 显示预期消息
print(f"欢迎，{user_name}！你现在 {user_age} 岁了")
```

#### 输出

一旦你开始运行程序，你将看到以下内容：

```
请输入你的姓名：
```

一旦你提供了`姓名`，程序会询问年龄，如下所示：

```
请输入你的姓名：John
请输入你的年龄：
```

现在让我们输入`年龄`。以下是用户提供年龄后的示例输出：

```
请输入你的姓名：John
请输入你的年龄：21
欢迎，John！你现在 21 岁了
```

**作者注：** 在提示符末尾添加一个空格是一个好习惯。你可以看到我在冒号后面添加了一个空格，以明确在哪里输入文本。

#### 分析

一旦用户提供了所需信息，`input`函数就会将该输入作为字符串返回。因此，如果你尝试在之前的演示中追加以下行

```
# 尝试将年龄增加 1，如下所示：
user_age=user_age + 1 # 错误
```

你将看到以下错误：

```
user_age=user_age + 1 # 错误
~~~~~~~~~^~~
TypeError: can only concatenate str (not "int") to str
```

要解决此错误，你可以使用`int()`函数将字符串转换为整数。请参见以下代码行中的粗体部分，它们可以为你工作：

```
# 尝试将年龄增加 1，如下所示：
# user_age=user_age + 1 # 错误
user_age=int(user_age)
user_age=user_age + 1 # 现在可以了
```

同样，你可以使用`float`函数将字符串变量转换为浮点变量。示例如下：

```
user_age=float(user_age)
```

好的。我想你已经了解了如何在程序中处理用户输入。

## 总结

本章讨论了字符串、整数、浮点数和布尔值。这些是编程中最常见的原始数据类型。本章还讨论了如何制作允许用户提供输入的交互式程序。

## 练习 3

**注意事项**

部分练习/作业要求用户输入。在开发解决方案时，你可以假设用户仅提供有效输入。一旦你在第 8 章学习了输入验证，就可以更新这些解决方案。

**E3.1 你能打印出下面这行内容吗？**

```
The height of Andrew is 6'9"
```

**E3.2 给定以下赋值语句：** **`x, y = 10, 2.5`，你能预测以下 Python 语句的输出吗？**

```
print(x+y)
print(x/y)
print("The difference between x and y is:", x-y)
print("x*y=:"+ x*y)
print(x+ "is stored in x.")
```

**E3.3 编写一个程序来计算圆的面积和周长。程序应接受用户输入的半径。**

### 练习 3 答案

以下是练习的参考答案集。

#### E3.1

以下任意一行代码都能产生预期的输出：

```
print("The height of Andrew is 6'9\"")
# 替代方案
print('The height of Andrew is 6\'9"')
```

#### E3.2

前三行没有问题。然而，后续几行会导致问题。让我们在 Python shell 中逐行执行：

```
>>> x,y=10,2.5
>>> print(x+y)
12.5
>>> print(x/y)
4.0
>>> print("The difference between x and y is:", x-y)
The difference between x and y is: 7.5
>>> print("x*y=:"+ x*y)
Traceback (most recent call last):
File "", line 1, in 
print("x*y=:"+ x*y)
~~~~~~~^~~~~
TypeError: can only concatenate str (not "float") to str
>>> print(x+ "is stored in x.")
Traceback (most recent call last):
File "", line 1, in 
print(x+ "is stored in x.")
~^~~~~~~~~~~~~~~~~~~
TypeError: unsupported operand type(s) for +: 'int' and 'str'
```

#### E3.3

这是一个示例程序：

```
# 从用户获取半径并将其转换为浮点数
radius = float(input("请输入圆的半径："))
# 圆的面积 = (22/7) * r * r，其中 r 是半径
area = (22/7)*radius*radius
perimeter=2*(22/7)*radius
print(f"圆的面积为：{area} 平方单位。")
print(f"圆的周长为：{perimeter} 单位。")
```

以下是示例输出：

```
请输入圆的半径：7.7
圆的面积为：186.34 平方单位。
圆的周长为：48.4 单位。
```

## 案例研究

从现在开始，你将看到案例研究（或项目）。在实现它们之前，我希望你注意以下几点：

*   你将在章节末尾看到完整的代码以及辅助注释。我还在这类项目中添加了一些有用的信息，以帮助你更好地理解代码的重要部分。

*   我在本章或之前的章节中已经讨论过这些代码（或类似的代码）。因此，如果你不理解某行代码，请重新阅读本章。这个简单的活动有助于你巩固知识。

*   我在开始时向你展示了简单的解决方案。这是因为你最初的目标是满足基本要求。当你第一次实现它们时，可以忽略其余的边缘情况。

*   例如，在 Python 编程中，你经常使用函数来组织代码。你调用它们来执行预期的任务，并使你的代码更 Pythonic。在第 7 章中，你将详细了解函数。一旦你学会了它们，就可以美化我在本书中向你展示的初始实现。

*   你需要保护你的应用程序免受不必要的用户输入/场景的影响。第 8 章向你展示了如何做到这一点。因此，你可以进一步改进之前的实现。

### CS3.1 问题陈述

欢迎来到你的第一个项目。我希望你开发一个公司目录。假设这家公司销售三种不同的干果——杏子、椰枣和杏仁。卖家可以销售单个商品或这些商品的组合。礼品包是一种包含所有三种商品的特殊组合。以下是一些特殊注意事项：

*   如果客户购买单个商品，则不享受任何折扣。

*   如果客户购买包含两种不同商品的套餐包，则可享受 10% 的折扣。

*   如果客户购买礼品包，则可享受 25% 的折扣。

最终输出可能如下所示（见图 3-4）。

![表格显示来自 ABC Retail 的产品价格，地址为 200, Xyz Street, NJ-12345-6789。列出的产品包括：杏子 30，椰枣 40，杏仁 50，套餐-1 63.0，套餐-2 81.0，套餐-3 72.0，礼品盒 90.0。如需免费送货，请联系 987-654-321。](img/640182_1_En_3_Fig4_HTML.jpg)

图 3-4

CS3.1 的最终输出

你能实现这个项目吗？

### CS3.2 问题陈述

设想一位餐厅经理为顾客生成账单。假设在生成最终账单之前，经理还需要输入服务税金额（以百分比计）。示例如下：

```
请输入税前账单金额：$ 150
请输入服务税百分比：12
应付金额：$168.0
```

你能编写一个满足此条件的程序吗？

## 示例实现

以下是案例研究的示例实现。

### CS3.1 实现

在这里，我使用 f-string 来打印卖家名称、地址等。因此你会看到以下代码：

```
print(f"{seller_name}")
print(f"{seller_address}")
```

在这个实现中，你并不需要这些 f-string。我可以使用硬编码的字符串，例如：

```
seller_name = " ABC Retail"
seller_address = " 200, Xyz street,\n NJ-12345-6789"
```

但问题是，当你需要更新卖家信息时，你需要在每个地方都反映更改。因此，我建议你在类似的地方使用变量，以便于维护。在这种情况下，一旦你可以在一个地方更新变量，效果就会反映到其余地方。现在，请通读完整的实现：

```
# 卖家信息
seller_name = " ABC Retail"
seller_address = " 200, Xyz street,\n NJ-12345-6789"
seller_contact = "987-654-321"
# 装饰顶部区域
print("-" * 50)
print(f"{seller_name}")
print(f"{seller_address}")
print("-" * 50)
apricot_pack = 30
dates_pack = 40
almonds_pack = 50
apricot_dates_combo = (apricot_pack + dates_pack) * .9
dates_almond_combo = (dates_pack + almonds_pack) * .9
almond_apricot_combo = (almonds_pack+ apricot_pack) * .9
gift_pack = (apricot_pack + dates_pack + almonds_pack) * .75
print("产品 \t\t 价格（每包）")
print(f"杏子\t\t{apricot_pack}")
print(f"椰枣\t\t{dates_pack}")
print(f"杏仁\t\t{almonds_pack}")
print(f"套餐-1\t\t{apricot_dates_combo}")
print(f"套餐-2\t\t{dates_almond_combo}")
print(f"套餐-3\t\t{almond_apricot_combo}")
print(f"礼品盒\t\t{gift_pack}")
# 装饰底部区域。
# 包含联系信息。
print("*" * 50)
print(f"如需免费送货，请联系 {seller_contact} ")
print("*" * 50)
```

### CS3.2 实现

```
bill_before_tax=float(input("请输入税前账单金额：$ "))
service_tax=float(input("请输入服务税百分比："))
amount_to_be_paid = bill_before_tax + bill_before_tax * service_tax/100
print(f"应付金额：${amount_to_be_paid}")
```