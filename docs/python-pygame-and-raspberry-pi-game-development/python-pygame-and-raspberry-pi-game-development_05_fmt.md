# 5. 做出决策

到目前为止，我们看到的都是非常线性的程序。这些程序一条语句接着一条语句执行，从不偏离。它们就像一张线性的购物清单：你先拿蔬菜，然后是面包，接着是罐装蔬菜，最后是猫粮。为什么？因为这是这些商品在超市中通常出现的顺序。

但如果你想做一些简单的改变呢？如果你的程序能够根据给定的输入来决定做什么呢？

在计算机科学中，这被称为分支。本质上，是根据给定的数据做出决策，然后执行一个代码块而不是另一个代码块。让我们看一下图 5-1 中的示意图。

![../images/435550_2_En_5_Chapter/435550_2_En_5_Fig1_HTML.png](img/435550_2_En_5_Fig1_HTML.png)

图 5-1. 展示简单“if”语句的流程图

这被称为流程图，它展示了基于我们用于生成输出的输入，在一系列决策中所采取的路径（过程）。在图中，我们问了一个问题：“下雨了吗？”我们的数据要么是“是”，要么是“否”。如果问题的答案是“是”，我们就带一把伞。否则呢？我们什么都不做。

计算机非常擅长这类决策；要么是“是”，要么是“否”；要么开，要么关；要么真，要么假。

事实上，计算机实际上只理解这些二进制决策。

> 二进制意味着某物要么是关，要么是开；要么是真，要么是假。

在 Python 中，我们没有“是”或“否”这样的值，但我们有类似的值：`True` 和 `False`。它们分别对应“开”和“关”的值。那么，我们如何在 Python 中编写这个呢？我们使用 `if` 关键字。用英语我们会说，“如果下雨，我就带伞”；在 Python 中，它写成：

```python
isRaining = True
if isRaining:
    print("I will take my umbrella to work today")
```

第一行将 `True` 常量赋值给 `isRaining`。`True` 是一个特殊的关键字（与 `False` 一起），在 Python 中用于表示布尔测试的结果。

第二行检查 `isRaining` 中包含的值，如果它被设置为 `True`（确实如此），它将打印出文本字符串。请注意，你必须在 `print` 语句的开头按 Tab 键。这是因为这些语句构成了当 `isRaining` 为真时将执行的语句列表。在这个例子中，我们只有一条语句，但如果 `isRaining` 为真时我们还有更多语句要执行，它们都需要使用 Tab 键进行缩进。

> IF 条件总是等于两个值之一：`True` 或 `False`。

我们也可以将那个 `if` 语句写成：

```python
if isRaining == True:
```

这样写更加明确，但并非首选用法。当你有一个以 `is` 或 `has` 开头的变量时，通常假定它包含一个布尔值。务必！务必！在使用该变量之前检查这一点。

`if` 语句的格式是：

```python
if condition: {statement}
```

或者

```python
if condition:
    {block}
```

第二种方法更可取，因为你可能希望返回并添加更多要在 `if` 块内执行的代码行。请注意，对于块中的每一行，你都必须将该行缩进相同的量。

## 关于代码块的说明

代码块是一行或多行 Python 代码。当包含在像 `if`、`for` 或 `while` 这样的控制语句中时，构成该块的语句必须向右缩进一个制表符。这是因为 Python 不使用语法糖或额外的字符来表示块的开始和结束。基于 C 语言的语言使用 `{` 和 `}` 来表示块。Python 则不然。例如，见图 5-2；这是 C 语言风格的等效写法与 Python 版本的对比。

![../images/435550_2_En_5_Chapter/435550_2_En_5_Fig2_HTML.jpg](img/435550_2_En_5_Fig2_HTML.jpg)

图 5-2. 展示显式块字符与 Python 隐式缩进方法之间的区别

我们也可以在 `:` 后面放置多行，如下例所示：

```python
isSunny = True
if isSunny:
    print("It is sunny outside")
    print("I won't need my umbrella")
```

只有当 `isSunny` 为 `True` 时，`if` 块内的两行才会执行。如果我们想在 `isRaining` 不为真时显示一些内容呢？我们可以这样做：

```python
isRaining = True
if isRaining:
    print("I will take my umbrella to work today")
    print("It is nice and sunny")
```

程序运行时显示以下输出：

```
I will take my umbrella to work today.
It is nice and sunny
```

这不是理想的情况，因为我们只希望输出一行。第二行总是会被执行，因为正如我们所知，程序会盲目地逐步执行，直到结束且没有更多行需要处理。我们需要这样做：

```python
isRaining = True
if isRaining:
    print("I will take my umbrella to work today")
else:
    print("It is nice and sunny")
```

注意额外的关键字 `else`。这使我们能够更好地控制在 `isRaining` 为假时我们期望做什么。你不必为每个 `if` 都加上 `else`。有时没有替代方案，你只想针对特定条件运行一组特定的语句。

## 测试相等性

Python 允许程序员测试相等性——我们之前已经见过，当时我们测试某个变量是否等于真值。我们知道 IF 条件必须等于两个值之一：`TRUE` 或 `FALSE`，那么如何测试（不）相等呢？我们可以使用以下关系运算符：

*   等于（`==`）
*   小于（`<`）
*   大于（`>`）
*   小于或等于（`<=`）
*   大于或等于（`>=`）
*   不等于（`!=`）

这些都是数学符号。对于不熟悉这些符号的读者，尤其是小于和大于符号，尖头一端指向较小的值。你不能对包含布尔值 `True` 或 `False` 的变量使用这些运算符；相等运算符只能用于数字或字符串。

以下程序提示用户输入两个字符串值，然后检查哪个字符串更大。我们稍后会详细说明细节，但这个程序确实存在一些缺陷。你能看出是什么吗？

```python
print "This program will take two strings and decide which one is greater"
first = input("First string: ")
second = input("Second string: ")
if first > second:
    tup = (first, second)
else:
    tup = (second, first)
print("%s is greater than %s" % tup)
```

第一行显示一条消息，说明程序的功能。接下来两行提示用户输入两个不同的字符串值，并将它们分别存入变量 `first` 和 `second` 中。`if` 语句的条件是：

```python
if first > second:
```

这用于检查第一个字符串是否大于第二个字符串。如果是，则创建一个名为 `tup` 的元组，并存储 `first` 和 `second`。注意顺序：`first` 在前，`second` 在后。我们稍后会详细讨论元组，现在只需知道它们是包含一个或多个值的集合。

如果第二个字符串大于第一个字符串，则同样创建 `tup` 变量，但顺序相反：`second` 出现在 `first` 之前。

输入上述程序并运行它。输入表 5-1 中的值。

表 5-1. 两个字符串程序的值

| 程序运行次数 | `first` | `second` |
| --- | --- | --- |
| **1** | 小写 a | 大写 A |
| **2** | Aaa | Zzz |
| **3** | 9 | 100 |

你注意到结果有什么问题吗？这符合你的预期吗？

我们这个小示例的问题在于，除非 `first` 绝对大于 `second`，否则就会执行 `else` 块。我们可以通过修改程序来解决这个问题：

```python
print("This program will take two strings and decide which one is greater")
tup = None
first = input("First string: ")
second = input("Second string: ")
if first > second:
    tup = (first, second)
elif second > first:
    tup = (second, first)
if tup != None:
    print("%s is greater than %s" % tup)
else:
    print("The strings were equal")
```

关键字`None`用于初始赋值给`tup`。`None`表示尚未给变量赋值。我们仍然希望有一个名为`tup`的变量，并在稍后为其赋值。因此，在这种情况下，我们先将`tup`设置为`None`，因为在程序的逻辑中它可能根本不会被赋值。如果我们不设置它，那么尝试访问它会导致`not defined`错误。

> *如果你看到 "name 'variable name' not defined" 错误，通常意味着你在使用变量之前没有为其赋值，或者变量名拼写错误！*

修改上述程序，在第二个`if`中使用等号（`==`）。你需要修改`print`语句的文本吗？如果需要，你会改成什么？

比文本相等更常见的是数值相等。数值相等测试用于碰撞检测、判断玩家或敌人是否死亡、剩余燃料量等。

例如，假设我们要检查玩家的角色是否在屏幕上的某个边界内。这需要同时检查玩家的x坐标和y坐标。我们可以使用布尔逻辑将条件组合在一个语句中。

在这个例子中，我们测试玩家的x和y坐标，以确定他们是否位于一个矩形区域内，该区域宽100个单位，高225个单位，位于(0, 25)处，如图5-3所示：

![../images/435550_2_En_5_Chapter/435550_2_En_5_Fig3_HTML.png](img/435550_2_En_5_Fig3_HTML.png)

图5-3. 玩家在矩形区域内的位置

从图中我们可以清楚地看到玩家在矩形内部。我们如何让计算机检查玩家是否在矩形内部并做出相应响应？这是在二维空间中——两个维度：玩家位置的水平分量和垂直分量，即他们的x和y坐标。最简单的方法是将此拆分为两个独立的一维检查，然后将结果结合起来。用自然语言描述：

如果玩家的x坐标在0到100之间（含）并且玩家的y坐标在25到250之间（含），则他们在该区域内。

在代码中，这看起来像：

```
x = 50
y = 50
if x >= 0 and x <= 100 and y >= 25 and y <= 250:
    print("Player is inside the area. Sound the alarm!")
else:
    print("Player is outside the area. Do nothing")
```

## 使用布尔逻辑

正如我们在前一章中看到的，计算机使用布尔逻辑：任何问题只要结果能为`TRUE`或`FALSE`即可。以下布尔关键字可用于创建更复杂的`if`条件：

*   `And`

*   `Or`

*   `Not`

### And

在`if`语句中，`And`仅在两个条件都为真时才为真：

```
isRaining = True
isSunny = True
if isRaining and isSunny:
    print("Sun showers")
```

在游戏环境中，你可能有一个条件来测试玩家是否拥有钥匙并且他或她是否碰到了门，然后打开门：

```
if playerHasKey and playerHitDoor:
    OpenTheDoor()
    RemoveKeyFromInventory()
```

这两个方法`OpenTheDoor()`和`RemoveKeyFromInventory()`是程序员定义的；它们不是Python的一部分。我们将在后面的章节中学习如何创建用户定义的函数。

在布尔逻辑中，真值表用于显示操作（`and`、`or`或`not`）的结果。通常，它显示两个输入（称为`A`和`B`）及其结果的值。

表5-2中显示的`and`真值表如下。

表5-2. `and`真值表

| A | B | 结果 |
| --- | --- | --- |
| **False** | False | False |
| **False** | True | False |
| **True** | False | False |
| **True** | True | True |

这表明对于`and`，`A`和`B`的组合结果只有在`A`和`B`都为真时才为真。

### Or

在`if`语句中，`Or`在其中一个条件为真时即为真：

```
isRaining = True
isSunny = False
if isRaining or isSunny:
    print("Some kind of weather out there")
else:
    print("No weather! How unusual for this time of year")
```

`or`的真值表如表5-3所示：

表5-3. `or`真值表

| A | B | 结果 |
| --- | --- | --- |
| **False** | False | False |
| **False** | True | True |
| **True** | False | True |
| **True** | True | True |

这表明`or`仅在`A`和`B`都为假时才为假。

### Not

`Not`用于否定一个条件：将其从真变为假，反之亦然。这是一个一元运算符，仅作用于单个条件：

```
isRaining = True
isSunny = False
if isRaining and not isSunny:
    print("It's raining and not sunny")
else:
    print("Sun showers")
```

`not`的真值表（表5-4）有所不同，因为它只有一个输入，因为它是一元运算符。因此真值表只有`A`输入。

表5-4. `not`真值表

| A | 结果 |
| --- | --- |
| **False** | True |
| **True** | False |

你可以看到，无论输入是什么，`not`关键字都会将其取反。

## 嵌套if语句

当我们需要基于多个条件做出复杂决策时，可以执行所谓的“嵌套”操作。这意味着将一个`if`代码块放置在另一个`if`代码块内部，例如：

```
isRaining = True
isCloudy = True
if isRaining:
    print("I will take my umbrella to work today")
elif isCloudy:
    print("It looks like it will rain. I'll take my umbrella")
else:
    print("It is sunny. I'll not bother with the brolly")
```

为了使上述示例更清晰，其真值表如表5-5所示。

表5-5. `if`块真值表

| IsRaining | IsCloudy | 输出 |
| --- | --- | --- |
| **True** | True | 我今天会带伞去上班 |
| **True** | False | 我今天会带伞去上班 |
| **False** | True | 看起来要下雨了，我会带伞以防万一 |
| **False** | False | 天气晴朗，我就不带伞了 |

因此，`if`语句的格式为：

```
if condition:
    Action(s)
[else:
    Action(s)]
[elif condition:
    Action(s)]
```

## 关于Switch的说明

对于使用其他语言的用户，请注意Python中没有`switch`语句。它曾被提议加入该语言，但最终被否决了。在像Python这样的面向对象语言中，`switch`可以通过多态调用（我们稍后会讲到！）来替代。Stack Overflow（一个很棒的网站，你应该把它加入书签）上有一篇关于如何绕过`switch`的好文章。

详情请参见[`http://stackoverflow.com/questions/126409/ways-to-eliminate-switch-in-code`](http://stackoverflow.com/questions/126409/ways-to-eliminate-switch-in-code)。`switch`关键字可以很容易地使用`if`语句来实现，如下所示：

```
character = input("Enter command (help, list): ")
if character == "help":
    print("The help screen goes here")
elif character == "list":
    print("List the items here")
else:
    print("Invalid command!")
```

## 结论

计算机非常擅长快速做出简单决策。使用比较运算符和范围运算符，可以判断两个值是否相等，或者它们是否在某个范围内（例如，介于1和10之间）。

这些决策可以使用布尔逻辑运算符（如`And`、`Or`和`Not`）以及`If`关键字组合起来，形成分支代码：如果条件为真则运行某些代码，如果为假则运行其他代码。我们将在后续章节中看到这些小的构建块如何构建复杂的系统。