# 列表

`sequence2 = [1, 2, 3]`

我将在下一章中向你全面展示如何充分使用和构建列表与元组。然后，`for` 语句使得仅用几行代码就能处理多条数据成为可能。因此，在下面的示例中，当 `for` 循环遍历每次迭代时，变量 `banana` 会依次包含 `splits` 序列中的每个元素。

```python
>>> splits = ['Fleagle', 'Beagle', 'Drooper', 'Snorky']

>>> for banana in splits:

...     print(banana)

...

Fleagle

Beagle

Drooper

Snorky
```

使用 `for` 语句使我们无需在循环条件中使用变量，这意味着我们可以简单地遍历一个序列，并依次对该序列的每个成员执行相同的操作。事实证明这非常有用；例如，我们可以遍历一行文本，并将每个字符单独打印在一行上。

```python
text = input("输入一些文字: ")

for character in text:

    print(character)
```

或者，我们可以遍历一个数据项列表，并分别处理每一个。

```python
sequence = ['Just','a','list','of','words']

for word in sequence:

    print(word)
```

**注意** 与 `while` 一样，`for` 也可以带一个 `else` 语句，该语句在循环结束时执行，除非循环被 `break` 语句退出。

对于本章的最后一个示例，我想解决从用户输入的一行文本中移除所有标点符号的问题。这又将是一个简单的命令行应用程序。用伪代码勾勒出的顶层设计可能如下所示：

```
输入一个文本字符串

遍历文本字符串中的字符

    如果字符不是 #()*+,-/:;<=>?@\^_`{|}~[] 之一

        写出该字符

    elif 字符 == '.'

        换行
```

为了测试这个示例，我需要想出一个包含所有常见标点符号的合适文本字符串。类似下面的内容可能就很好：

```
"(One long string)*+with various punctuation - like this / this: and a list; of

< arithmetic = and comparison symbols> including, dubious? email@addresses and

[Stuff \ that] might be ^ Python_code, which èvaluatesàs {something|other}~

you don't want. Another sentence. Blah97635o98q6v4ib5uq."
```

我们设计的第一个问题是，如果字符是句点，它会被写出而不是被转换为新行，所以我需要颠倒 `if` 和 `elif` 语句的顺序。其次，如果我能用空格替换所有标点符号，那会更简洁；有一种简单的方法可以做到这一点，但最终单词之间会出现奇怪数量的空格，而我只需要一个空格。我必须想出某种方法来检查最后一个字符是否是空格。对于这个示例，我选择设置一个标志，如果写出空格则设为 `True`，如果写出任何其他字符则设为 `False`。然后，在写出空格字符之前，我会检查这个标志是否被设置。改进后的设计如下：

```
输入一个文本字符串

遍历文本字符串中的字符

    if 字符 == '.':

        换行

    elif 字符 == ' ':

        if space_flag:

            什么都不做

        else:

            将字符添加到输出字符串

            space_flag = True

    elif 字符不是 #()*+,-/:;<=>?@\^_`{|}~[ ] 之一:

        写出字符

        space_flag = False

    else:

        if space_flag == False

            将空格添加到输出字符串

            space_flag = True
```

`else` 部分应该捕获标点符号集合中的所有字符，所以我想检查最后一个字符是否是空格，如果不是，我可以在输出中添加一个空格。实际上，这个设计有点重复，稍微动点脑筋，也许可以将 `elif character == ' ':` 和 `else:` 的代码块合并。

```
输入一个文本字符串

遍历文本字符串中的字符

    if 字符 == '.':

        换行

    elif 字符不是 #()*+,-/:;<=>?@\^_`{|}~[ ] 之一:

        写出字符

        space_flag = False

    else:

        if not space_flag:

            将空格添加到输出字符串

            space_flag = True
```

这样更简洁了，所以现在是时候编写代码了（参见清单 4-8）。

**清单 4-8.** `stringclean.py`

```python
#! /usr/bin/env python

"""

清理文本字符串，用空格替换标点符号。

目标系统：GNU/Linux

接口：命令行

功能需求：

    遍历字符串中的字符

    移除所有非字母数字字符

    在句号处换行

    最好每个单词之间只有一个空格。

测试：运行测试

测试值：

(One long string)*+with various punctuation - like this / this: and a list; of < arithmetic = and comparison symbols> including, dubious? email@addresses and

[Stuff \ that] might be ^ Python_code, which èvaluatesàs {something|other}~

you don't want. Another sentence. Blah97635o98q6v4ib5uq. test

预期结果：

One long string with various punctuation like this this and a list of arithmetic and comparison symbols including dubious email addresses and Stuff that might be Python code which evaluates as something other you don't want

Another sentence

Blah97635o98q6v4ib5uq

"""

__version__ = "0.1"

__maintainer__ = "maintainer@website.com"

__status__ = "Prototype"

punctuation = "#()*+,-/:;<=>? \\@^_`{|}~[]"

print()

print("***")

print()

input_string = input("输入一个文本字符串: ")

output_string = ' '

space_flagged = False

for char in input_string:

    if char == '.':

        print(output_string)

        output_string = ' '

    elif char not in punctuation:

        output_string += char

        space_flagged = False

    else:

        if not space_flagged:

            output_string += ' '

            space_flagged = True

print(output_string)

print()

print("***")

print()
```

变量 `punctuation` 是一个字符串，包含我想要移除的所有标点符号，包括空格。我将用它来包含所有我想用空格替换的值。我需要在开始时初始化 `output_string` 和 `space_flagged`，这样解释器在遇到它们时就知道它们是什么。接下来，程序提示用户输入，并遍历字符串检查标点符号和空格。这里的主要工作由条件结构 `char not in punctuation` 完成。这个条件表达式检查字符 `char` 是否与 `punctuation` 字符串中的任何单个内容匹配，如果匹配则输出一个空格，如果不匹配则将该字符串添加到 `output_string` 中。

这是一种相当冗长的分析句子的方法。Python 有多种方法可以使这类任务简单得多。在下一章中，我将向你展示如何优化这个脚本，以利用 Python 的列表操作功能。即使使用你目前学到的有限命令，也可以进一步优化清单 4-7 中的设计，或者对其进行定制，以不同的方式处理其他特殊的标点符号情况。

## 术语解析

本章介绍的术语如下：

*   **赋值运算符**：单等号 (`=`) 是赋值运算符。它可以与其他运算符结合，执行更复杂的赋值操作。

*   **内置**：内置元素是编程语言本身固有的一部分，与必须从模块导入的内容相对。内置元素是 Python 标准库的一部分。

*   **比较运算符**：这些运算符比较两个值：

    *   `<`：小于

    *   `<=`：小于或等于

    *   `>`：大于

    *   `>=`：大于或等于

    *   `==`：等于

    *   `!=`：不等于

    *   `is`：测试对象身份

    *   `is not`：测试对象身份

*   **条件语句**：如果某个条件评估为 `True`，则执行这段代码。条件语句是控制流语句的一种形式。

*   **临界值**：这些值存在于为应用程序设置的允许范围的边界上。特别是，这些值会导致程序正常运行发生变化或产生意外结果。

*   **流程图**：这是一种设计和分析程序控制流的图形化方法。

*   **迭代**：迭代是循环的一次运行。

*   **循环**：循环是一种重复执行的代码结构。

*   **循环体**：循环体是循环中要重复执行的指令集。

*   **空语句**：`pass` 关键字创建一个空语句，它告诉解释器继续执行下一条语句。

*   **操作数**：这些是运算符两侧的表达式。

*   **优化**：这指的是改进和简化程序设计的过程。

*   **哨兵值**：这个循环条件控制变量的值是需要被控制的过程（如用户输入）的结果。

*   **代码块**：代码块是在条件语句中执行的一组命令，并且都具有相同的缩进量。

*   **追踪**：这指的是在程序执行过程中检查其内部值和状态的过程。

*   **追踪表**：通过执行追踪输出的数据表。

*   **验证**：这指的是检查你的数据是否符合预期的过程。

## 总结

现在你知道了如何让你的程序真正做一些事情。程序的大部分基本操作都是通过使用比较运算符、逻辑运算符、赋值运算符以及前一章介绍的算术运算符，并遵循运算符优先级规则来控制的。

你已经了解了用于决策（`if`、`elif`、`else`）和循环（`while`、`else` 和 `for...in...else`）的基本控制结构，以及如何使用 `break` 和 `continue` 干净地退出循环。你也已经开始学习如何使用追踪表和流程图来优化设计和处理逻辑错误。

在下一章中，我将介绍第一个更复杂的数据类型——列表——并向你展示如何一次操作整个数据序列。

Download at WoweBook.Com

# 第 5 章 使用列表

在本章中，你将学习如何通过按顺序处理多个数据项来应对它们。

首先，我将向你概述 Python 提供的可以包含多个项的数据结构。这些包括字符串、元组、列表和字典。有一些操作可以应用于所有这些数据类型，所以我将在详细介绍如何分别创建和操作每种类型之前介绍它们。在本章的后半部分，你将制作一个简单的角色扮演战斗游戏。你将使用这些数据结构来包含你的玩家的统计数据和库存，并将战斗计算的数值结果转换为描述性短语。你将使用上一章学到的关于循环的知识来处理这些数据结构中的各个项。在此过程中，我将介绍在创建更复杂的应用程序时可能必须面对的一些设计和开发问题，你将看到如何使用 Python 使重复的数字运算和文本操作不仅快速、无痛，而且有趣！

## 使用 Python 数据结构

到目前为止，你已经学会了使用单个数据项来产生一些简单的结果。现实世界中的数据通常是成块或成组的，能够处理这些组而无需在代码中编写大量重复语句将非常有用。幸运的是，Python 提供了多种数据类型，可以使处理数据组变得简单得多。

Python 中最常用的数据类型是字符串、元组、列表和字典。这些统称为数据结构。

字符串只是文本片段。元组和列表是单个数据项的有序组。字典是键值对的组。

字符串、元组和列表是称为序列的特定数据模型的示例。用于访问序列中数据的方法是相同的，你将在本章后面看到。

还有另一种看待这些数据类型的方式——根据它们是否可以被修改，这被称为可变性。字符串和元组是不可变的，这意味着我们无法修改现有的字符串或元组，尽管我们可以分别使用它们来创建新的字符串和元组。列表是**可变的**，这意味着我们可以向列表中添加或删除项。

### 访问序列中的项

我们可以使用**索引**从序列中获取单个项，索引是元素的位置。索引被指定为紧跟在变量名后面的方括号内的整数（整数）。因此 `s[i]` 将检索序列 `s` 中位置 `i` 处的项。这允许你访问字符串中的单个字符：

```python
>>> fruit = 'apple'

>>> fruit[0]

'a'
```

或者列表或元组中的项：

```python
>>> fruits = ['avocados', 'bananas', 'oranges', 'grapes', 'mangos']

>>> fruits[2]

'oranges'
```

你首先会注意到索引是从零开始的；这意味着你从 0 开始计数。索引 `[2]` 访问列表中的第三项，第一项将用 `[0]` 引用。因此，你可以使用从 0 到序列中元素数量减一（0 到 n – 1）的整数作为索引。

负索引从末尾开始倒数：

```python
>>> fruits[-1]

'mangos'
```

你可以使用**切片**来获取序列的一部分。切片用于从序列中获取多个项。切片使用与索引相同的表示法编写，但这次使用两个或三个由冒号分隔的整数。第一个值是切片的包含起始点，第二个数字是切片的排他结束点。因此 `s[0:2]` 表示切片将从索引 0 开始，并在索引 2 之前停止（即，获取位置 0 和 1 处的项）。

第三个值是可选的，指定一个额外的步长值，该值可以是负数，因此你可以每隔一个或每隔 *n* 个项检索一次，而不是挑选一个连续的列表，如果需要，你也可以反向检索它们。所以 `s[i:j:step]` 将检索从 `i` 开始到 `j` 结束（但不包括 `j`）的 `s` 切片，并采用指定的步长。

```python
>>> fruits = ['avocados', 'bananas', 'oranges', 'grapes', 'mangos']

>>> fruits[2:-2]

['oranges']

>>> fruits[2:4]

['oranges', 'grapes']

>>> fruits[1:4:2]

['bananas', 'grapes']
```

如果起始点 `i` 大于或等于结束点 `j`，则返回的切片将是空的。

```python
>>> fruits[4:4:2]

[]
```

如果你省略起始点，切片将从原始序列的开头开始；如果你省略结束点，切片将一直运行到原始序列的末尾。

索引和切片不会修改原始序列；它们从原始序列创建一个新序列。但是，实际的单个数据项是相同的。因此，如果你修改序列中的单个项，你也会看到该项在序列的切片中发生变化。

Download at WoweBook.Com

第 5 章 ■ 使用列表

> **注意** `list_alias = sequence` 不会复制列表。相反，`list_alias` 和 `sequence` 是同一个（即，它们是两个名称——引用——指向同一个列表）。因此，如果你对 `list_alias` 执行任何操作，你也会在 `sequence` 中看到变化。如果你执行 `new_sequence = sequence[:]`，那么对 `new_sequence` 的操作不会影响 `sequence`。请注意这个区别！

### 如果你不在列表中，就不能进来

通常，你会想知道某个特定的数据项是否在序列中。在 Python 中，这是通过使用关键字 `in` 实现的，它是一个布尔运算符，用于测试序列中的成员资格。如果 `x` 在序列 `s` 中，则测试 `x in s` 返回 `True`；否则返回 `False`。

```python
>>> 'apple' in fruits

False
```

可以将 `not` 与 `in` 结合使用来产生相反的结果。

```python
>>> 'apple' not in fruits

True
```

你也可以在字符串上使用此运算符来查找 `x` 是否包含在（即，是子字符串）字符串 `s` 中。

```python
>>> 'ana' in 'banana'

True
```

你可以使用 `+` 运算符组合序列以创建新序列。

```python
>>> 'pine' + 'apple'

'pineapple'
```

你也可以对序列使用 `*` 运算符来创建多个副本粘合在一起。

```python
>>> 'heart'*5

'heartheartheartheartheart'
```

连接序列中字符串的最佳方法是 `separator.join(seq)`。它使用一种看似奇怪的表示法，值得进一步解释。到目前为止，你已经了解到不同的数据类型都有一组不同的操作可以与它们一起使用。这些操作可以通过*运算符*或*方法*来执行。

*运算符*是作为符号（`+`、`-` 等）或关键字（`in`、`and`、`or` 等）写在两个操作数之间的命令。**方法**是使用紧跟在变量名后面、位于句点（点）之后并以括号结尾的命令来访问的，括号内可能包含也可能不包含更多参数。在 `separator.join(seq)` 中，`join()` 是方法。方法是特定于对象（例如，此实例中的数据类型）的函数（对象将在第 9 章和第 10 章中介绍）。目前，对象是数据类型的特定实例。

Download at WoweBook.Com

第 5 章 ■ 使用列表

字符串类型具有方法 `join()`，它接受一个序列作为参数，并返回一个由序列元素连接而成的单个字符串，元素之间是原始字符串的副本。写成 `sequence.join(separator)` 可能看起来更符合逻辑，但这将是属于**分隔符**类型的方法。如果你觉得难以理解，可以尝试反向阅读该语句：

```python
>>> ", ".join(fruit)

'avocados, bananas, oranges, grapes, mangos'
```

如果你愿意，你可以先分配 `sep = ", "`，然后调用 `sep.join(fruit)` 来美化它；如果你在其他地方使用相同的分隔符，并且希望确保使用相同的分隔符来分割和连接所有列表，这可能会很有用。代码的可读性是一个重要的考虑因素。在下面的示例中，赋值可能是 `vegetables.split(sep)`。

将字符串分割成列表可以使用 `stringToSplit.split(separator,max)` 完成，这样写起来更符合逻辑。这是一个字符串方法，因此它作用于字符串变量。此方法接受一个额外的参数，该参数指定允许的最大分割次数。

```python
>>> vegetables = "carrots, potatoes, onions, leeks, celery"

>>> vegetables = vegetables.split(", ")

>>> vegetables

['carrots', 'potatoes', 'onions', 'leeks', 'celery']
```

前面的代码允许你分别处理句子中的每个单词，这可以证明是一种有用的技术。

有一些有用的内置方法可以将序列转换为不同类型的序列。首先，`list(seq)` 将任何序列转换为列表；如果你对字符串执行此操作，你将获得单个字符的列表：

```python
>>> list('banana')

['b', 'a', 'n', 'a', 'n', 'a']

>>> list(vegetables)

['carrots', 'potatoes', 'onions', 'leeks', 'celery']
```

如果你想将序列转换为元组，同样的规则适用于 `tuple(seq)`。

```python
>>> tuple(vegetables)

('carrots', 'potatoes', 'onions', 'leeks', 'celery')
```

将列表转换为字符串将生成列表的可读文本表示。

```python
>>> str(vegetables)

"['carrots', 'potatoes', 'onions', 'leeks', 'celery']"
```

如果你想知道一个序列有多少个元素，请使用 `len(seq)`。

```python
>>> len(vegetables)
```

序列中等于 `x` 的项数可以用 `sequence.count(x)` 来统计。换句话说，它计算每个满足 `x == item` 为真的项。

Download at WoweBook.Com

第 5 章 ■ 使用列表

```python
>>> vegetables.count('carrot')
```

如果你想检索序列中最大的项，请使用 `max(seq)`。

```python
>>> max(vegetables)

'potatoes'
```

最小的项可以用 `min(seq)` 类似地访问。

```python
>>> min(vegetables)

'carrots'
```

花点时间思考最后两个示例的结果可能是值得的。它们是你期望的吗？结果是基于字母顺序的。似乎序列具有某种隐式的排序顺序，即使它们还没有被排序。事实证明，可以使用这种隐含的顺序，使用与比较基本数据类型相同的比较运算符来比较序列。

```python
>>> fruits > vegetables

False

>>> vegetables > fruits

True

>>> vegetables == fruits

False
```

序列 `fruits` 和 `vegetables` 都包含五个成员。尽管如此，Python 解释器能够确定这两个序列不相同，并决定其中一个作为一个整体比另一个大。

请注意，在布尔表达式中测试时，空序列总是返回 `False`。

这就是字符串、元组和列表之间相似之处结束的地方。

## 元组

元组是一个不可变的、有序的项或元素组。将元组视为有用的小型密封信息包。

元组被指定为一个逗号分隔的值列表，可以用括号括起来。在某些情况下，需要括号，所以如果有疑问，请使用括号。这些值不必都是同一类型。一个值也可以是另一个元组。

### 创建元组

你可以使用一对空圆括号 `()` 创建一个包含零个项的元组。

```python
>>> blank_tuple = ()
```

如果你想创建一个只包含一个项的元组，你必须在项后面跟一个逗号 `(item,)`。

Download at WoweBook.Com

第 5 章 ■ 使用列表

```python
>>> single_tuple = ('item',)
```

元组通常通过将逗号分隔的值序列分配给一个变量来创建，这被称为**序列打包**。请注意，在此示例中我们不需要括号，因为它明确是一个元组：

```python
>>> t = 'blah1', 'blah2', 'blah3'
```

可以通过反向操作来解包序列：

```python
>>> blah1, blah2, blah3 = t
```

### 更改元组中的值

你不能更改。这不是它们的用途。还记得我们说它们是有用的小型*密封*信息包吗？它们主要用于需要将一组值传递到另一个地方而不用担心它们被弄乱的情况。你也可以使用它们来提供字典键。如果你想要一个可以更改的数据序列，那么你需要一个列表。

## 列表

**列表**是一个有序的、逗号分隔的项列表，用方括号括起来。项不必都是同一类型。一个项也可以是另一个列表。

列表可以像任何其他类型的序列一样进行切片、连接和索引。与不可变的字符串和元组不同，可以更改列表中的单个项。如果说元组更像一个固定菜单，那么列表则更灵活。可以将数据分配给切片，这可以改变列表的大小或完全清除它。

### 创建列表

列表很容易创建：

```python
>>> inventory = ['pole', ['another', 'list'], 'silver mirror', '10 gold coins',

'potion']
```

### 修改列表

可以使用赋值运算符 `sequence[i] = x` 为列表项分配新值。

```python
>>> inventory[1] = 'wax'

>>> inventory

['pole', 'wax', 'silver mirror', '10 gold coins', 'potion']
```

你可以使用 `list[i:j:step] = sequence` 将列表的一个切片替换为另一个序列。

```python
>>> inventory[::2] = ['shield', 'scroll', 'oil']

Download at WoweBook.Com

第 5 章 ■ 使用列表

>>> inventory

['shield', 'wax', 'scroll', '10 gold coins', 'oil']
```

在这里，我指定了一个没有起点或终点且步长为 2 的切片，因此整个列表中的每隔一个项都会受到此更改的影响。

你可以使用 `append()` 或 `extend()` 方法向列表添加元素，`append()` 方法添加单个项；`extend()` 方法用于添加另一个列表中的项：

```python
>>> inventory.append('skull')

>>> inventory

['shield', 'wax', 'scroll', '10 gold coins', 'oil', 'skull']

>>> inventory.extend(['sword', 'oil'])

>>> inventory

['shield', 'wax', 'scroll', '10 gold coins', 'oil', 'skull', 'sword', 'oil']
```

关键字 `del` 可用于删除整个变量或列表的切片。请记住，这只会从列表中移除引用；如果项仍在其他数据结构中使用，则实际项本身不受影响。

```python
>>> del inventory[4:]

>>> inventory
```

# 第 5 章 使用列表

## 栈和队列

因为列表是一种有序的数据类型，所以可以使用它们以特定的顺序存储和检索数据项。执行此操作的两种主要模型在传统的编程术语中被称为“栈”和“队列”。

**栈**是一种后进先出（LIFO）结构，使用方式类似于纸牌游戏中的弃牌堆。你把牌放在堆的顶部，然后从顶部取回它们。你可以使用 `list.append()` 将项推入栈，并使用 `pop()` 将它们弹出。请注意，这里没有额外的索引参数，因此弹出的是列表的最后一个项。

```python
>>> inventory.append('ring')

>>> inventory.pop()

'ring'

>>> inventory

['shield', 'wand', 'scroll', '10 gold coins', 'emerald', 'potion']
```

另一种方法涉及创建一个先进先出（FIFO）结构，称为**队列**。它的工作方式更像一个管道，你将项从一端推入，你放入管道的第一个东西从另一端弹出。同样，我们可以使用 `append()` 将项推入管道，并使用 `pop(0)` 检索它们——这次使用索引 0 来表示数据项应从列表的开头弹出。

```python
>>> inventory.append('ring')

>>> inventory.pop(0)

'shield'

>>> inventory

['wand', 'scroll', '10 gold coins', 'emerald', 'potion', 'ring']
```

> **注意** 还有另一种称为 `deque`（发音为“deck”）的数据类型，它的工作方式与列表非常相似，但设计有额外的功能，以方便双端堆叠和排队操作。

## 排序列表

你可以使用列表方法 `list.sort()` 对列表进行排序，该方法直接修改原始列表；或者使用 `sorted(list)`，它返回一个新的已排序列表，因此不会修改原始列表。

```python
>>> sorted(inventory)

['10 gold coins', 'emerald', 'potion', 'ring', 'scroll', 'wand']

>>> inventory.sort()
```

反转列表的顺序可以使用 `list.reverse()` 方法完成，该方法会反转原始列表。

```python
>>> reversed(inventory)

<listreverseiterator object at 0x81abf0c>

>>> inventory.reverse()

>>> inventory

['wand', 'scroll', 'ring', 'potion', 'emerald', '10 gold coins']
```

许多序列操作函数不是返回另一个序列，而是返回另一个对象，在上面的示例中，返回了一个**迭代器**对象。这个对象可以在 `for` 循环中使用，就像序列一样。`reversed()` 函数返回一个新的反转列表迭代器对象。

```python
>>> for item in reversed(inventory):

...     print item

...

wand

scroll

ring

potion

emerald

10 gold coins
```

## 多维列表

列表可以是多维的，也就是说，嵌套在其他列表内部。包含其他列表的列表可以用作存储**矩阵**或信息表的一种方式。可以通过将列表的列表分配给一个变量来创建一个 3×3 矩阵。

```python
>>> matrix = [[11,12,13],[21,22,23],[31,32,33]]
```

## 轻松处理大量数据

通常的做法是使用 `for` 循环**遍历**一个列表。这种 `for var in list` 结构被称为列表**遍历**。使用 `for` 循环是合适的，因为即使你不知道列表有多长，你的计算机肯定知道——使用内置的 `len()` 函数。顺便提一下，像前面示例中的矩阵，需要两个嵌套的 `for` 循环，每个维度一个。

可以使用另一个内置函数 `enumerate()` 同时检索位置索引和值。

```python
>>> for i, value in enumerate(fruits):

...     print i, value

...

0 avocados

1 bananas

2 oranges

3 grapes

4 mangos
```

让我们对我们的矩阵示例做同样的事情：

```python
>>> for row in matrix:

...     for i, value in enumerate(row):

...         print i, value,

...     print

...

0 11 1 21 2 31

0 21 1 22 2 32

0 31 1 32 2 33
```

要一次循环遍历两个或多个序列，可以使用 `zip()` 将条目配对。

```python
>>> for fru, veg in zip(fruits, vegetables):

...     if fru < veg:

...         print fru, "are better than", veg

...     else:

...         print veg, "are better than", fru

...

avocados are better than carrots

bananas are better than potatoes

onions are better than oranges

grapes are better than leeks

celery are better than mangos
```

## 列表推导式

在你可以对列表执行的操作列表中，最后要介绍的精妙技巧是列表推导式。列表推导式对列表中的每个项计算一个表达式，并返回结果列表。可以将其视为将操作应用于列表中的每个元素并返回一个新列表的快捷方式，而无需创建临时列表的痛苦。

列表推导式通常比使用像 `map()` 或 `filter()` 这样的内置函数产生更清晰的代码，但如果你包含太多额外的 `for` 循环和 `if` 语句，也可能导致构建笨重的一行代码。

最基本的构造是 `[expression for var in list[for...|if...]]`。这意味着你可以在初始构造之后有多个 `for` 和 `if` 语句。如果表达式部分是一个元组，那么这是它*必须*放在括号中的一种情况。

```python
>>> [fruit.upper() for fruit in fruits]

['AVOCADOS', 'BANANAS', 'ORANGES', 'GRAPES', 'MANGOS']
```

让我们看看两个 `for` 语句。在这里，我们提取每个整数并将其与每个字母配对：

```python
>>> int_list = [0, 1]

>>> char_list = ['a', 'b', 'c']

>>> [(an_int, a_char) for an_int in int_list for a_char in char_list]

[(0, 'a'), (0, 'b'), (0, 'c'), (1, 'a'), (1, 'b'), (1, 'c')]
```

请注意，`(an_int, a_char)` 是对两个 `for` 表达式的结果进行操作的配对表达式。

列表推导式很酷，而且非常强大。表达式部分可以是你能编码的任何表达式，你也可以使该表达式的计算成为有条件的。如果矩阵被修改为包含不同的值，则可以使用列表推导式仅检索更改后的值。请注意数据分配给嵌套列表单元格的方式。

Download at WoweBook.Com

## 第 5 章 ■ 使用列表

```python
>>> matrix = [['data', 'data', 'data'], ['data', 'data', 'data'],
['data', 'data', 'data']]

>>> matrix[0][0] = 'one'

>>> matrix[1][1] = 'two'

>>> matrix[2][2] = 'three'

>>> matrix
[['one', 'data', 'data'], ['data', 'two', 'data'], ['data', 'data', 'three']]

>>> [value for row in matrix for value in row if value is not 'data']
['one', 'two', 'three']
```

列表推导式中的 `for` 语句必须按照你使用嵌套循环时的顺序出现。因此 `for row in matrix` 在 `for value in row` 之前，这给出了一种相当反直觉的阅读顺序。左侧表达式的*结果*值成为新列表中的数据项，其后的 `for` 和 `if` 语句应按它们要处理的顺序运行。如果你感到困惑，请尝试寻找可以减少所需嵌套级别的方法。

### 集合

有时，你可能需要使用数据结构来测试成员资格。例如，我们正在处理一组名称，我们如何知道是否已经遇到过相同的名称？这时我们可以使用集合，使用 `if item in set` 语句。请注意，创建集合会自动删除任何重复条目。

类似地，找出两组项之间共同或不同的内容也很有用。

```python
>>> a = set(['apples', 'oranges', 'bananas', 'apples', 'oranges'])

>>> b = set(['avocados', 'mangos', 'apples', 'grapes', 'mangos'])

>>> a
set(['apples', 'oranges', 'bananas'])

>>> b
set(['avocados', 'apples', 'grapes', 'mangos'])

>>> a-b # 'a' 中有而 'b' 中没有的是什么？
set(['bananas', 'oranges'])

>>> b-a # 'a' 中有而 'b' 中没有的是什么？
set(['avocados', 'grapes', 'mangos'])

>>> a|b # 'a' 或 'b' 中有什么？
set(['apples', 'grapes', 'mangos', 'avocados', 'oranges', 'bananas'])

>>> a&b # 'a' 和 'b' 的共同点是什么？
set(['apples'])

>>> a[1]
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
TypeError: 'set' object is unindexable
```

由于集合的成员没有特定的顺序，你不能用索引来引用它们。

Download at WoweBook.Com

## 第 5 章 ■ 使用列表

■ **注意** 你也可以使用花括号创建集合。所以你可以输入 `b = {'avocados', 'mangos', 'apples', 'grapes', 'mangos'}`。你仍然需要使用 `set()` 来创建一个空列表，因为 `{}` 会创建一个新的字典（参见“字典”部分）。

### 字典

字典就像地址簿：如果你知道这个人的名字，你就可以得到这个人的所有详细信息。名字在技术上被称为键，任何相应的详细信息被称为值。

键必须是不可变类型，即字符串、数字或元组；值几乎可以是任何你喜欢的东西。字典本身是一种可变数据类型，这意味着你可以添加、删除和修改键值对。键被称为映射到对象，因此字典被称为“映射”，以提醒我们它们的行为与序列有些不同。

■ **注意** 类似字典的结构在其他一些语言中被称为关联数组或哈希，因为用于定义键的值必须是可哈希的值。**哈希**键是从实际键计算出来的小值，是存储潜在大型键的有效方式。这使得值查找更快。Python 根据这些哈希值而不是字母顺序列表来组织字典中的信息。因此，如果你更改了可哈希值的内容，生成的哈希也会更改，计算机将无法再定位它包含的值。现在你知道为什么键必须是不可变数据类型了。

#### 定义字典

字典是通过在花括号 `{}` 内指定键值对（用冒号分隔）来创建的。

```python
>>> profile = {'Name':"",'Desc':"", 'Race':"",
'Gender':"",'Muscle':0,'Brainz':0,'Speed':0,'Charm':0}

>>> profile['Name'] = "Adam"

>>> print profile['Name'], "has", profile['Brainz'], "Brainz"
Adam has 0 Brainz
```

你可以使用熟悉的方括号表示法引用字典中的项。请记住，我们访问列表中的项是 `item[i]`，其中 `i` 是项的位置。在字典中，没有位置，因为我们只有键及其各自的值。因此，我们只需使用键本身来访问字典中对应的值：`dictionary[key] = value`。不要忘记将键名括在引号中，否则解释器会将其视为变量。

字典也可以使用 `for` 循环遍历，但循环只会遍历键。

Download at WoweBook.Com

## 第 5 章 ■ 使用列表

```python
>>> for key in profile:
...     print key,
...
Brainz Name Gender Race Charm Muscle Speed Desc
```

如果你想要值，请像之前看到的那样使用 `profile[key]`。但是，如果你需要确保键存在于字典中，你可以使用 `key in profile` 进行检查，它会返回 `True` 或 `False`。否则，Python 会抛出一个错误。

如果你不知道键是否已经存在，最好的方法是使用 `get(key,default)` 方法。此方法接受两个参数，你要查找的键以及如果未找到该键时的默认值。

```python
>>> profile.get('Name')
'Adam'

>>> profile.get('Gender','not known')
''

>>> profile.get('Life','not present')
'not present'
```

请注意，如果键存在，但只包含一个空字符串，你将返回空值，而不是默认消息。

```python
>>> for item in profile:
...     profile.get(item,'not present')
...
'Adam'
''
''
''
```

我们可以使用 `keys()`、`values()` 和 `items()` 方法整体访问字典的内容，这些方法分别返回键、值和键值对。你会注意到这些项以看似随机但一致的顺序呈现（请参阅关于哈希的说明）。

```python
>>> profile.keys()
['Brainz', 'Name', 'Gender', 'Race', 'Charm', 'Muscle', 'Speed', 'Desc']

>>> profile.values()
[0, 'Adam', '', '', 0, 0, 0, '']

>>> profile.items()
[('Brainz', 0), ('Name', 'Adam'), ('Gender', ''), ('Race', ''), ('Charm', 0), ('Muscle', 0), ('Speed', 0), ('Desc', '')]
```

Download at WoweBook.Com

## 第 5 章 ■ 使用列表

■ **注意** 这三个方法返回的是*视图*而不是列表。视图可以被迭代，并且支持成员资格测试，方式与列表大致相同。

字典也可以使用内置的 `dict()` 函数创建。不带参数时，该函数将创建一个空字典。此外，该函数将接受参数，从其他可迭代实体（如列表、关键字参数或其他字典）创建字典。也可以使用 `dict.fromkeys(iterable, value=None)` 方法创建字典的空白副本。

```python
>>> new_profile = profile.fromkeys(profile)

>>> new_profile
{'Brainz': None, 'Name': None, 'Gender': None, 'Race': None, 'Charm': None,
'Muscle': None, 'Speed': None, 'Desc': None}

>>> profile
```


{'Brainz': 0, 'Name': 'Adam', 'Gender': '', 'Race': '', 'Charm': 0, 'Muscle': 0, 'Speed': 0, 'Desc': ''}

字典也会响应内置函数 `len()`、`max()` 和 `min()`。

```python
>>> max(profile)
'Speed'
>>> min(profile)
'Brainz'
>>> len(profile)
```

## 删除项

要从字典中删除单个项，请使用 `del`：

```python
>>> profile
{'Name': 'Adam', 'Gender': '', 'Race': '', 'Charm': 0, 'Muscle': 0, 'Speed': 0, 'Desc': ''}
>>> del profile['Gender']
>>> profile
{'Name': 'Adam', 'Race': '', 'Charm': 0, 'Muscle': 0, 'Speed': 0, 'Desc': ''}
```

如果你想获取值并将其从字典中移除，可以使用 `dict.pop(key[, default])`。或者 `dict.popitem()` 将从字典中移除一个随机项，并将键值对作为元组返回。

```python
>>> profile.popitem()
('Brainz', 0)
>>> profile
{'Name': 'Adam', 'Gender': '', 'Race': '', 'Charm': 0, 'Muscle': 0, 'Speed': 0, 'Desc': ''}
```

Download at WoweBook.Com

第 5 章 ■ 使用列表

如果你想要一个全新的开始，`dict.clear()` 会移除字典中的所有项。

```python
>>> profile.clear()
>>> profile
{}
```

## 排序字典

你可以使用内置的 `sorted()` 函数对任何字典方法的输出进行排序。

```python
>>> sorted(profile.items())
[('Brainz', 82), ('Charm', 64), ('Desc', 'Tall'), ('Gender', 'female'), ('Muscle', 43), ('Name', 'Ez'), ('Race', 'Pixie'), ('Speed', 76), ('gold', 109), ('life', 45), ('magic', 73), ('prot', 63)]
```

## 使用字典

字典用于任何我们想要存储描述某个概念或实体的属性和值的地方。例如，我们可以使用字典来统计特定对象或状态的实例。因为每个键必须有一个唯一的标识符，所以同一个键不能有重复的值。因此，我们可以使用键来存储输入数据项，让值部分来存储我们计算的结果。例如，假设我想找出每个字母在像“The quick brown fox jumps over the lazy dog.”这样的句子中出现的次数。我可以遍历句子中的字符，并将每个字符分配给字典中的一个键。

```python
>>> sentence = "The quick brown fox jumps over the lazy dog."
>>> characters = {}
>>> for character in sentence:
...     characters[character] = characters.get(character,0) + 1
...
>>> characters
{' ': 8, '.': 1, 'T': 1, 'a': 1, 'c': 1, 'b': 1, 'e': 3, 'd': 1, 'g': 1, 'f': 1, 'i': 1, 'h': 2, 'k': 1, 'j': 1, 'm': 1, 'l': 1, 'o': 4, 'n': 1, 'q': 1, 'p': 1, 's': 1, 'r': 2, 'u': 2, 't': 1, 'w': 1, 'v': 1, 'y': 1, 'x': 1, 'z': 1}
```

## 一个简单的角色扮演战斗游戏

对于本章的特殊嘉宾应用程序，我将介绍一个非常简单的角色扮演战斗游戏，以演示字典和序列的实际应用。这是 `chargen.py` 的扩展，即我在第 3 章开始设计的角色扮演角色生成脚本。从顶层设计开始，这个程序将有三个主要部分。

*   生成角色统计数据。
*   购买一些装备。
*   战斗。

每个步骤都需要分别细化：

Download at WoweBook.Com

第 5 章 ■ 使用列表

1.  我们需要一个容器来存放我们的角色统计数据；字典非常适合这个目的。我们希望用户定义 'Name'、'Desc'、'Gender' 和 'Race' 字段。主要统计数据 'Muscle'、'Brainz'、'Speed'、'Charm' 和 'gold' 需要随机生成。战斗统计数据 'life'、'magic' 和 'prot'（防护）需要从主要统计数据中推导出来。为了生成随机数，我将不得不使用 `random` 模块。由于我直到第 9 章才介绍模块，我应该解释一下，**模块**是你可以调用来执行特定工作的额外函数的集合。它们需要在脚本开头导入，然后可以使用其中包含的函数，其语法与我们迄今为止用于操作字符串和列表的对象方法类似。

2.  接下来，我希望角色能够用他们的金币购买一些装备。这意味着我必须建立一个商店。我可以通过创建一个名为 `stock` 的字典来实现这一点，其中库存物品的名称是键，对应的值是价格。

3.  最后，我们进入战斗阶段。每个角色必须选择一种武器，并轮流攻击对手。我不想使用一些无聊的数值分数，而是想将伤害结果转换为描述性文本。为此，我将创建一些包含合适短语的元组。我需要计算出如何计算每次攻击是否命中，如果命中，会造成多少伤害。为了帮助计算，我想在我现有的库存列表中添加两个数据项，分别代表武器伤害和武器速度。为此，`stock` 字典中的每个值将由一个包含三个值的元组（价格、伤害和速度）表示。这些计算都可以在脚本开始时设置好，因为我不希望这些值改变。最后，我希望战斗部分循环，直到其中一个战斗者被击败。

接下来，我用伪代码勾勒了整个内容，如清单 5-1 所示。

***清单 5-1.** 角色扮演游戏的伪代码*

`rpcombat.py`

目的：简单的角色扮演战斗游戏。

目标系统：GNU/Linux

接口：命令行

功能需求：用户必须能够生成多个角色档案，为这些角色配备合适的武器，并模拟角色之间的肉搏战。

测试值：(Ez, Tall, Pixie, female), (Inkon, Small, Troll, male)

预期结果：所有统计数据应为 (1-99) 范围内的整数。

限制：不胜枚举。
