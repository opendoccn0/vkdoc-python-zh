# 8. 字符串

除了用它们来格式化输出之外，我们之前对字符串的讨论并不多。在本章和接下来的两章中，我们将深入探讨字符串。我会向你展示如何操作字符串，以及如何在较大的字符串中查找较小的字符串。

我们从第 1 章开始使用字符串，当时用了这条语句：

```
print('Hello World')
```

后来，我们讨论了如何从用户那里获取字符串形式的输入，以及如何将该输入转换为数字：

```
>>>
>>> age = input('请输入你的年龄：')
请输入你的年龄：24
>>> age = int(age)
>>>
```

然后，我向你展示了如何拼接字符串，就像这样：

```
>>>
>>> string1 = 'Hello'
>>> string2 = 'there'
>>> greeting = string1 + ' ' + string2
>>> print(greeting)
Hello there
>>>
```

本章涵盖以下主题：

*   应用于字符串的 `len` 函数
*   字符串中字符的索引
*   访问字符串中的字符
*   遍历字符串中的字符
*   创建子字符串：切片
*   编程挑战 1：创建切片
*   更多切片语法
*   将切片应用于列表
*   字符串是不可变的
*   编程挑战 2：搜索字符串
*   内置字符串操作
*   字符串操作示例
*   编程挑战 3：目录样式

## 应用于字符串的 `len` 函数

虽然可能看起来不明显，但字符串与列表非常相似。可以把字符串看作一个字符列表。这一点值得重复强调：`把字符串看作一个字符列表`。许多可以对列表执行的操作，同样也可以对字符串执行。

例如，和列表一样，字符串可以是任意长度。要找出列表中有多少个元素，可以使用内置的 `len` 函数。但 `len` 也可以用于字符串：

```
>>> state = 'Mississippi'
>>> theLength = len(state)
>>> print(theLength)

>>>
```

## 字符串中字符的索引

再次强调，如果我们把字符串看作一个`字符列表`，那么我们可以把每个字符看作一个`元素`。此外，我们可以像索引数组中的元素一样，使用索引来引用字符串中的字符。根据定义，索引是元素的位置。对于字符串而言，索引就是字符在字符串中的位置。根据之前的赋值语句，我们将变量 `state` 设置为字符串 `'Mississippi'`，图 8-1 展示了该字符串中字符的索引。

![images/371269_2_En_8_Fig1_HTML.jpg](img/371269_2_En_8_Fig1_HTML.jpg)

图 8-1 字符串中字符的索引

图 8-1 中的字符串有 11 个字符。请注意，字符串中字符的编号（或索引）方式与列表中元素的编号方式完全相同。我们人类认为是第一个字符（大写字母 `M`）的，在 Python 中被视为索引为 0 的字符。最后一个字符的索引总是等于字符串长度减一。因为这个字符串有 11 个字符，所以最后一个字符的索引是 10。

与列表的索引类似，你也可以使用负索引来访问字符串中的字符，如图 8-2 所示。

![images/371269_2_En_8_Fig2_HTML.jpg](img/371269_2_En_8_Fig2_HTML.jpg)

图 8-2 字符串中字符的负索引

你可以将负索引视为正索引减去字符串的长度。例如，Mississippi 中的第一个 `p` 位于索引 8。但它也可以通过 –3 来寻址，因为 8 – 11 = –3。在实践中，负索引并不常用。它最有用的用途可能是当你想要获取字符串中的最后一个字符时；它的索引始终是 –1。

## 访问字符串中的字符

与列表一样，我们也可以使用方括号语法来标识字符串中特定索引处的字符：

```
>>> print(state[0])
M
>>> print(state[1])
i
>>> print(state[2])
s
>>>
```

如果你尝试访问超出字符串末尾的字符，Python 会生成相应的错误消息：

```
>>> print(state[1000])   # 只有 11 个字符
Traceback (most recent call last):
File "", line 1, in 
print(state[1000])
IndexError: string index out of range
>>>
```

请记住，有一种特殊情况是`空字符串`——一个不包含任何字符的字符串。它的长度为零，并且索引不适用：

```
>>> myString = "
>>> print(len(myString))

>>>
```

## 遍历字符串中的字符

类似于我们遍历列表中所有元素的方式，我们经常需要遍历字符串中的所有字符。与我最初展示的用于遍历列表的 `while` 循环类似，我们可以构建一个相同的 `while` 循环来遍历字符串：

```
# 遍历一个字符串
# 这是错误的方法，仅用于展示概念！
state = 'Mississippi'
myIndex = 0
while myIndex < len(state):
    print(state[myIndex])
    myIndex = myIndex + 1
```

这段代码会正确地逐行打印字符串中的所有字符。但就像访问列表中的所有元素一样，`for` 语句允许你轻松地循环遍历（或迭代遍历）字符串中的所有字符。图 8-3 是我们之前见过的 `for` 循环流程图，但这次应用于遍历字符串中的字符。

![images/371269_2_En_8_Fig3_HTML.jpg](img/371269_2_En_8_Fig3_HTML.jpg)

图 8-3 `遍历字符串的 for 循环流程图`

这个语法和操作与用于遍历列表的 `for` 循环完全相同：

```
for <characterVariable> in <string>:
```

唯一的区别是，因为我们在遍历字符串，所以 `<characterVariable>` 会被赋予字符串中的下一个字符（而不是列表中的下一个元素）。例如，这段代码

```
myString = 'abcdefg'
for letter in myString:
    print(letter)
```

会打印出：

```
a
b
c
d
e
f
g
```

## 创建子字符串：切片

在处理字符串时，你经常需要从较长的字符串中提取出较短的子串——例如，当你想在字符串中查找特定信息时。在编程中，这通常被称为`创建子字符串`。在 Python 中，我们通过获取字符串的`切片`来实现，在 Python 的世界里，这通常被称为`切片操作`。图 8-4 对此进行了说明。

![images/371269_2_En_8_Fig4_HTML.jpg](img/371269_2_En_8_Fig4_HTML.jpg)

图 8-4 将字符串想象成一条面包，然后从中切下一片

要制作一个字符串切片，我们必须指定想要创建的切片的起始索引和结束索引。如果你把字符串想象成一条面包，那么切片的类比就能让这个概念变得非常清晰。但是，当你在字符串中制作切片时，Python 会复制切片中的字符。它不会从原字符串中移除这些字符。

为了指定一个切片，Python 提供了以下语法：

```
<string>[<startIndex> : <upToButNotIncludingEndingIndex>]
```

我们再次看到了 Python 范围这个一致的概念，其中起始值包含在内，而结束值不包含在内。`<startIndex>` 处的字符*被*包含为子字符串的第一个字符。但结束索引 `<upToButNotIncludingEndingIndex>` 是*不*包含在切片中的第一个字符的索引。例如，我们可以有一个像这样的字符串：

```
myName = 'Joe Schmoe'
```

要只获取名字，我们想要获取从索引 0（字母 `J`）开始，到索引 2（字母 `e`）结束的切片。因此，要创建一个只包含名字的子字符串，我们会请求这个切片：

```
>>> print(myName[0:3])
Joe
>>>
```

要获取姓氏，我们会使用这个切片：

```
>>> nChars = len(myName)
>>> print(nChars)

>>> print(myName[4 : nChars])
Schmoe
>>>
```

请注意，你可以在定义切片的起始值或结束值时使用常量、变量或表达式。

## 编程挑战 1：创建切片

为了检验切片的概念是否已经理解，是时候进行一个编程挑战了。在这个挑战中，我们从以下字符串开始：

```
months = 'JanFebMarAprMayJunJulAugSepOctNovDec'
```

你的任务是编写一个程序，允许用户输入一个月份数字，并打印该月份对应的三个字母缩写。例如，如果用户输入 **1**，程序应打印 `Jan`。如果用户输入 **12**，程序应打印 `Dec`。

为了让你走上正确的方向，我会给你这个任务的“脚手架”，把棘手的部分留给你：

```
# 给定一个月份数字，找出该月份对应的三个字母缩写
months = 'JanFebMarAprMayJunJulAugSepOctNovDec'
monthNumber = input('输入一个月份数字 (1-12): ')
monthNumber = int(monthNumber)

# 一些生成适当起始和结束索引的代码。

# 生成适当的切片
monthAbbrev = months[startIndex : endIndex]
print(monthAbbrev)
```

这个程序可以用两三行代码完成。（不要作弊使用 12 个 `if` 语句！）。

### 提示

思考一下为 `Jan` 创建的切片索引，以及为 `Feb`、`Mar` 和 `Apr` 创建的切片。是否存在某种模式？你能编写一些简单的代码来生成解决这个模式的方案吗？

为了找到解决方案，让我们从一张图表开始（见表 8-1），该图表显示了月份数字与 `months` 字符串中起始索引之间的映射关系。

表 8-1 `月份数字到相关起始索引的映射`

| monthNumber |   | startIndex |
| :--- | :--- | :--- |
| 1 | `Jan` | 0 |
| 2 | `Feb` | 3 |
| 3 | `Mar` | 6 |
| 4 | `Apr` | 9 |
|   | `...` |   |
| 12 | `Dec` | 33 |

思路是寻找一种模式。如果你观察这些数字足够久，你就会开始意识到，起始索引可以通过将月份数字减去 1，然后将结果乘以 3 来计算。用 Python 编写如下：

```
startIndex = (monthNumber – 1) * 3
```

我们可以用两种不同的方式计算结束索引。我们可以查看字符串，找出每个月份的结束字符是哪个。（记住，制作切片时，结束索引是第一个*不*包含在内的字符的索引。）我们可以像表 8-2 那样扩展图表。

表 8-2 `月份数字到相关起始和结束索引的映射`

| monthNumber |   | startIndex | endIndex |
| :--- | :--- | :--- | :--- |
| 1 | `Jan` | 0 | 3 |
| 2 | `Feb` | 3 | 6 |
| 3 | `Mar` | 6 | 9 |
| 4 | `Apr` | 9 | 12 |
|   | `...` |   |   |
| 12 | `Dec` | 33 | 36 |

最后一列的值在逻辑上也是合理的。因为每个缩写都是三个字母长，所以现在可能很明显，结束索引比每个起始索引大 3。让我们为此编写 Python 代码：

```
endIndex = startIndex + 3
```

现在我们将这两行代码插入到我们的程序中，完整的解决方案如下：

```
# 给定一个月份数字，找出该月份对应的三个字母缩写
months = 'JanFebMarAprMayJunJulAugSepOctNovDec'
monthNumber = input('输入一个月份数字 (1-12): ')
monthNumber = int(monthNumber)
startIndex = (monthNumber - 1) * 3
endIndex = startIndex + 3

# 生成适当的切片
monthAbbrev = months[startIndex : endIndex]
print(monthAbbrev)
```

以下是测试我们代码的几次运行：

```
>>>
输入一个月份数字 (1-12): 1
Jan
>>> ================================ RESTART ==============================
>>>
输入一个月份数字 (1-12): 2
Feb
>>> ================================ RESTART ==============================
>>>
输入一个月份数字 (1-12): 12
Dec
>>>
```

## 额外的切片语法

如果你希望切片从字符串的第一个字符开始或在最后一个字符结束，Python 也允许使用额外的语法。你可以像这样省略字符串的起始索引：

```
<string>[: <upToButNotIncludingIndex>]
```

这意味着创建一个从给定字符串的第一个字符开始，一直到但不包含索引 `<upToButNotIncludingIndex>` 处的字符的切片。类似地，你也可以使用这种语法：

```
<string>[<startIndex> :]
```

这意味着从给定的索引开始，包含直到字符串末尾的所有字符。

最后，你可以使用这种语法：

```
<string>[:]
```

这意味着复制整个字符串。以下是一些示例：

```
>>> sample = 'This is a sample string'
>>> print(sample[10:])
sample string
>>> print(sample[:16])
This is a sample
>>> print(sample[:])
This is a sample string
>>>
```

## 切片应用于列表

我在上一章没有提到这一点，但我刚才展示的用于创建子字符串的切片语法也可以用于列表来创建子列表。使用的语法完全相同：

```
<list>[<startIndex> : <upToButNotIncludingEndingIndex>]
```

例如：

```
>>> startingList = [22, 104, 55, 37, -100, 12, 25]
>>> mySubList = startingList[3 : 6]
>>> print(mySubList)
[37, -100, 12]
>>>
```

## 字符串不可更改

列表与字符串之间存在一个重大区别：字符串是*不可*更改的。请记住，我曾说过列表是可更改的，即*可变的*。在 Python 术语中，字符串是*不可变的*。你无法设置或更改字符串中的单个字符。例如，假设你想将字符串中的某个特定字符更改为其他字符。让我们尝试将给定字符串的第二个字符改为另一个字母：

```
>>> someString= 'abcdefghijkl'
>>> someString[2] = 'x'
Traceback (most recent call last):
File "", line 1, in 
someString[2] = 'x'
TypeError: 'str' object does not support item assignment
>>>
```

出现此错误信息是因为字符串不可更改。不过，你始终可以创建一个新字符串，或为现有字符串变量重新赋予一个不同的值。要将字符串的第二个字符改为其他值，你必须重新赋值一个字符串或创建一个新字符串。要完成我们的任务，可以采用以下方法：

```
>>> someString= 'abcdefghijkl'
>>> someString = someString[:2] + 'x' + someString[3:]
>>> print(someString)
abxdefghijkl
>>>
```

我们获取原始字符串，在目标字符之前创建一个切片，拼接上我们想要的字母，然后再拼接一个从要删除字符之后开始的切片。最后，将结果字符串重新赋值给我们的字符串变量。

## 编程挑战 2：搜索字符串

在此挑战中，我要求你编写一个名为 `countCharInString` 的小函数。它接收以下两个参数：

*   `findChar`：要查找的字符
*   `targetString`：要搜索的字符串

该函数应返回 `findChar` 在 `targetString` 中出现的次数。

你可以使用以下调用来测试你的函数：

```
print(countCharInString ('s', 'Mississippi'))  # 预期结果 4
print(countCharInString ('p', 'Mississippi'))  # 预期结果 2
print(countCharInString ('q', 'Mississippi'))  # 预期结果 0
```

以下是一个解决方案：

```
# 在另一个字符串中统计单个字符
def countCharInString(findChar, targetString):
    count = 0
    for letter in targetString:   # 遍历目标字符串中的每个字母
        if findChar == letter:    # 如果匹配
            count = count + 1     # 计数器加一
    return count

print(countCharInString ('s', 'Mississippi'))  # 预期结果 4
print(countCharInString ('p', 'Mississippi'))  # 预期结果 2
print(countCharInString ('q', 'Mississippi'))  # 预期结果 0
```

我们预期的输出如下：

```
>>>

>>>
```

## 内置字符串操作

虽然编写这类函数很有趣，但事实证明我们并不需要这样做。Python 的开发者已经为我们完成了所有这些工作。实际上，Python 内置了一整套字符串操作例程。

与我们之前在第 7 章中讨论列表类似，字符串在 Python 内部也是作为对象实现的。因此，你可以使用与列表操作相同的语法来调用字符串操作：

```
.<操作名>()
```

表 8-3 描述了最常用的内置字符串操作。

**表 8-3 最常用的内置字符串操作**

| 操作 | 描述 |
| --- | --- |
| `<string>.count(<substring>)` | 返回 `<substring>` 在 `<string>` 中出现的次数。 |
| `<string>.find(<subString>)` | 返回 `<substring>` 在 `<string>` 中首次出现的索引。如果未找到 `<substring>`，则返回 –1。 |
| `<string>.index(<subString>)` | 返回 `<substring>` 在 `<string>` 中首次出现的索引。 |
| `<string>.lower()` | 返回 `<string>` 的小写版本。 |
| `<string>.lstrip()` | 返回移除前导（左侧）空白字符后的字符串。 |
| `<string>.replace(<old>, <new>)` | 返回 `<string>` 的一个版本，其中所有 `<old>` 都被替换为 `<new>`。 |
| `<string>.rstrip()` | 返回移除尾部（右侧）空白字符后的字符串。 |
| `<string>.startswith(<prefix>)` | 如果 `<string>` 以 `<prefix>` 开头，则返回 `True`，否则返回 `False`。 |
| `<string>.strip()` | 返回移除前导和尾部空白字符后的字符串。 |
| `<string>.title()` | 返回 `<string>` 的一个版本，其中每个单词的首字母大写，其余字母小写。 |
| `<string>.upper()` | 返回 `<string>` 的大写版本。 |

要查看所有字符串操作的列表，你可以在 Shell 中输入：

```
dir('abc')
```

这将打印出所有字符串操作名称的列表。你可以忽略那些以一个或两个下划线开头的操作。那些看起来可读性强的（位于列表末尾的）才是我们感兴趣的。所有字符串操作的完整文档可以在官方 Python 文档的 5.6.1 节中找到，网址为 [`https://docs.python.org/2/library/stdtypes.html`](https://docs.python.org/2/library/stdtypes.html)。

## 字符串操作示例

在之前的一个编程挑战中，我要求你编写一个函数来统计一个字符在目标字符串中出现的次数。虽然编写这样的函数是很好的练习，但内置的字符串操作可以为你完成大部分类似的工作。例如，`count` 操作不仅能完成我们函数的所有功能，甚至更多。`count` 操作不仅能在另一个字符串中查找单个字符，还能查找任意长度的子字符串：

```
>>> myString = 'Ask not what your country can do for you, ask what you can do for your country.'
>>> print(myString.count('o'))   # 字母 o 的数量
>>> print(myString.count('can do'))
>>>
```

每当你向用户询问一个基于文本的答案时，你永远无法知道用户会输入全小写、全大写还是大小写混合的答案。这是一个问题，因为 Python 的字符串比较是区分大小写的。答案 `OK` 与 `ok` 不同，与 `Ok` 也不同。因此，每当你想检查用户的文本响应时，最好在比较用户输入之前，先使用 `lower` 操作（通常更推荐）或 `upper` 操作来转换用户的答案。例如：

```
>>> userAnswer = input('输入 OK 以继续：')
输入 OK 以继续：OK
>>> if userAnswer.lower() == 'ok':
        # 用户回答了 OK，执行继续所需的操作
```

另一个例子是当你向用户提出一个“是/否”问题时。同样，你无法预先知道用户会输入 `Yes`、`yes`、`yES`，甚至只是字母 `y`。你可以使用两个字符串操作轻松处理所有这些情况：

```
>>> userInput = input('输入 yes 继续，输入 no 退出：')
输入 yes 继续，输入 no 退出：yes
>>> userInput = userInput.lower()
>>> if userInput.startswith('y'):
        # 用户说了 yes，继续执行程序。
```

在这个例子中，我们获取用户输入的任何内容并将其转换为小写。然后我们只查看第一个字符，看用户的答案是否以字母 `y` 开头。

## 编程挑战 3：目录格式

本章的最后一个编程挑战来了。在这个挑战中，你需要让用户以常见的“名 姓”格式输入姓名。你的任务是将姓名转换为目录格式。具体步骤如下：

1.  让用户以 `<名><空格><姓>` 的形式输入姓名。
2.  获取用户输入的姓名，并找到空格所在的索引位置。
3.  根据该索引，将用户输入的字符串拆分为名和姓。
4.  通过重新组合姓名，创建一个新的字符串，使其以目录格式 `<姓>,<空格><名>` 显示，并将其打印出来。

以下是解决方案：

```
# 将“名 姓”转换为目录格式：
fullName = input('请输入您的全名：')
indexOfSpace = fullName.index(' ')
firstName = fullName[:indexOfSpace]
lastName = fullName[indexOfSpace + 1:]
print(lastName + ', ' + firstName)
```

这个挑战相当直接。关键在于找到空格的索引。一旦你找到了字符串中空格字符的位置，就可以使用切片语法来创建名字的切片（从第一个字符开始）和姓氏的切片（一直切到最后一个字符）。

在编程中，为了消除程序可能崩溃的潜在错误，我们经常使用*防御性编程*技术来确保用户提供了有效的输入。在这个编程挑战中，我们最初的解决方案假设用户在姓名之间输入了一个空格字符。但如果用户忘记输入空格，或者输入了多个空格，或者在姓名的开头和/或结尾输入了空格呢？我们可以检查所有这些情况，而不会导致程序崩溃。

以下是代码的另一个版本，它增加了一些防御性编程，以确保程序不会因为这些类型的错误而崩溃：

```
# 读取“名 姓”，生成目录格式，并带有错误检测
while True:
    fullName = input('请输入您的全名：')
    fullName = fullName.strip()     # 移除前后的所有空格
    nSpaces = fullName.count(' ')
    if nSpaces == 1:  # 如果只有一个空格，则通过
        break
    print('请重试。请以“名 空格 姓”的格式输入您的姓名')
    print()
indexOfSpace = fullName.index(' ')
firstName = fullName[:indexOfSpace]
firstName = firstName[0].upper() + firstName[1:]   # 强制首字母大写
lastName = fullName[indexOfSpace + 1:]
lastName = lastName[0].upper() + lastName[1:]   # 强制首字母大写
print(lastName + ', ' + firstName)
```

除了检查不正确的空格外，这段代码还确保了名和姓的首字母都是大写的。以下是一个示例运行，首先输入一个错误格式，然后用户以小写字母输入姓名：

```
>>>
请输入您的全名：joeschmoe
请重试。请以“名 空格 姓”的格式输入您的姓名
请输入您的全名：joe schmoe
Schmoe, Joe
>>>
```

## 总结

在本章中，你学会了将字符串视为一个字符列表。你看到了 `len` 函数、索引以及访问字符串中的字符，与我们在列表中使用它们的方式完全相同。你还学会了可以使用 `for` 循环来遍历字符串中的所有字符。一个关于子串的新概念，在 Python 中称为*切片*，可以通过一种新的括号语法来创建。

你了解到字符串和列表的主要区别在于字符串是不可变的（不可更改），而列表是可变的（易于更改）。我介绍了一些可用于操作字符串数据的内置字符串操作。

接下来的两章将继续讨论字符串，并提供更多关于字符串在现实世界程序中如何使用的示例。