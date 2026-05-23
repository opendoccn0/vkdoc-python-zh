# 4. 用户自定义函数

软件是一套详细的指令集，用于告诉计算机该做什么。作为人类，我们遵循这类指令集的例子数不胜数。举个简单的例子，宜家的许多家具都附带一套以图片形式呈现的高层次指令。在制作这些指令时，宜家的人员假设用户具备一定的基本工具使用知识，例如如何使用扳手、螺丝刀、锤子等。

但使用工具本身也可以分解成更简单的步骤。使用锤子可以分解为：握住锤柄，将钉子垂直于表面放置，用锤头轻敲钉子使其固定，然后用力敲打钉子，等等。一旦你理解了使用锤子的各个步骤，那么在任何需要用到锤子的指令集中，你都可以运用你的锤子技能，而无需再操心其中的细节。创建详细的底层步骤描述（比如如何使用锤子）与构建软件的方式非常相似。在本章中，你将学习如何创建这类软件分组。

本章涵盖以下主题：

*   以食谱作为构建软件的类比
*   函数的定义
*   构建我们的第一个函数
*   调用用户自定义函数
*   在用户自定义函数中接收数据：参数
*   构建带参数的用户自定义函数
*   构建一个执行加法运算的简单函数
*   构建一个计算平均值的函数
*   从函数返回值：`return` 语句
*   不返回任何值：None
*   返回多个值
*   调用和函数中的具体与通用变量名
*   温度转换函数
*   函数在 Python 文件中的放置位置
*   绝不编写同一代码的多个副本
*   常量
*   变量的作用域：全局变量和局部变量
*   同名的全局变量和局部变量
*   查找函数内部的错误：回溯

## 以食谱作为构建软件的类比

烹饪和烘焙也有详细的指令列表。让我们看一个食谱，了解如何将其作为构建软件的类比。以下是烘焙一个（非常美味的）巧克力蛋糕的食谱：

### 配料

*   1 盒蛋糕粉（巧克力味）
*   1 盒 Jell-O 速溶布丁粉（巧克力味）
*   1/4 磅巧克力豆
*   4 个鸡蛋
*   3/4 杯水
*   1/3 杯油

### 步骤

*   将烤箱预热至 350 华氏度。
*   将鸡蛋打入碗中。
*   搅拌（高速，4 分钟）。
*   加入水。
*   加入油。
*   搅拌（中速，1 分钟）。
*   加入蛋糕粉。
*   加入 Jell-O 布丁粉。
*   搅拌（中速，10 分钟）。
*   加入巧克力豆。
*   搅拌（低速，1 分钟）。
*   给邦特蛋糕模具涂油。
*   将混合物倒入模具中。
*   在 350 华氏度下烘烤 45 分钟。
*   从烤箱中取出。

所有食谱都包含两个基本部分：配料和步骤。与软件的类比是这样的。*配料*（如鸡蛋、水、油）总是名词。将它们视为数据。然后是*步骤*，它们总是动作。步骤总是以动词开头（在这个食谱中：*预热*、*打入*、*搅拌*、*加入*等）。将这些视为作用于数据的代码。

正如使用锤子由许多更小的步骤组成一样，我们食谱中的步骤也可以一步步地分解。这个过程被称为*逐步求精*。例如，“将鸡蛋打入碗中”可以分解如下：

对于每个鸡蛋：

*   从纸盒中取出鸡蛋。
*   在表面上轻轻敲击鸡蛋。
*   将鸡蛋移到碗上方。
*   敲开鸡蛋。
*   将所有蛋液倒入碗中。
*   丢弃蛋壳。

一旦你为“将鸡蛋打入碗中”开发了所需的详细底层步骤，并且测试了这些步骤以确保它们正确运行，你就可以将“将鸡蛋打入碗中”视为一个高层次概念，而无需再担心底层细节。如果我们的蛋糕食谱需要在两个不同的步骤中打入鸡蛋，那么你将在两个地方执行完全相同的指令集。

既然我们有了将鸡蛋打入碗中的详细步骤，如果我们发现另一个食谱也需要将鸡蛋打入碗中，我们就不需要再次描述这些步骤了。将来，如果有人发明了一种激光分蛋器，可以更轻松、更高效地将蛋液从蛋壳中取出，那么我们就可以修改“将鸡蛋打入碗中”所涉及的步骤，以使用激光分蛋器，并且这些新步骤将应用于任何需要打鸡蛋的食谱中。

注意在巧克力蛋糕食谱中，有很多次我们需要用搅拌机搅拌配料。实际上，有四个不同的地方。还要注意，每次搅拌时，我们都会为每次搅拌指定不同的细节。

*   将烤箱预热至 350 华氏度。
*   将鸡蛋打入碗中。
*   搅拌（高速，4 分钟）。
*   加入水。
*   加入油。
*   搅拌（中速，1 分钟）。
*   加入蛋糕粉。
*   加入 Jell-O 布丁粉。
*   搅拌（中速，10 分钟）。
*   加入巧克力豆。
*   搅拌（低速，1 分钟）。
*   给邦特蛋糕模具涂油。
*   将混合物倒入模具中。
*   在 350 华氏度下烘烤 45 分钟。
*   从烤箱中取出。

让我们仔细看看步骤中的*搅拌*这个词。我们可以将*搅拌*分解或定义为如下内容。

`搅拌`，给定电动搅拌器的档位和分钟数：

将电动搅拌器打开到给定档位。

设置定时器为指定的分钟数。

在时间结束前：

*   用刮刀慢慢搅拌。
*   打散任何结块。
*   刮下碗壁。

当你按照食谱操作，它告诉你搅拌某物时，你就执行这个搅拌定义中的步骤。这就是我们编写代码的基本思路。软件通常像这样按行分组构建。这种分组传统上被称为*例程*（也称为*子例程*或*子程序*）。每个这样的例程都被赋予一个唯一的名称。一旦你测试了这些指令并知道它们工作正常，你就可以通过说出例程的名称来使用或调用该例程。当你的程序运行时，任何时候程序执行到包含例程名称的行，该例程内部的语句就会运行，并执行它们该做的事情来完成该任务。

在我们的搅拌示例中，*搅拌*这个词可以分解为更详细的操作列表，例如“拿起刮刀，将其置于混合物下方，将混合物向上朝搅拌器翻转”，等等。软件的工作方式与此类似，一个例程可以调用另一个例程来完成另一个预定义的工作。在食谱或软件中，你可以向下深入任意多个层级，直到某些基本操作无需进一步解释就能被理解。

## 函数的定义

在 Python 中，例程（如上一节中描述的任何一种）被称为*用户自定义函数*，或者更简单地称为*函数*。

### 定义

*函数*是一系列相关步骤（语句）的组合，用于完成一个更大的任务，通常在程序中的多个位置被调用。

以下是 Python 中函数的一般形式：

```
def <函数名>(<可选参数>): # 注意括号和结尾的冒号
    # 函数的“主体”
```

单词 `def` 是 *definition*（定义）的缩写。你正在定义一个函数。`def` 是 Python 中特殊的保留关键字之一。当你输入像 `def` 这样的关键字时，IDLE 会改变其颜色，以表明它识别出了该关键字。接下来，你需要为函数提供一个名称。你可以选择任何名称——尽管建议你继续遵循驼峰命名法。花点时间起一个能清晰表明函数功能的名称是值得的。名称后面跟着一对括号。我们先忽略 `<可选参数>`；稍后会再讨论它。这一行以冒号（`:`）结尾，这一点非常重要。

构成函数的所有语句，称为函数的*主体*，它们相对于 `def` 语句进行了缩进。Python 依靠缩进来表示行的分组。惯例是缩进四个空格。（你可以在 IDLE 的偏好设置中更改此设置，但默认是 4 个空格，并且四个空格是广泛接受的惯例。）如果你曾见过用 C、Java 或 JavaScript 语言编写的代码，你可能知道这些语言使用花括号 `{ }` 来定义类似的代码块。然而，C、Java 和 JavaScript 程序员除了使用花括号外，几乎普遍也会使用缩进。Python 仅使用缩进（没有花括号）的做法是独一无二的，并且有助于使 Python 代码比大多数其他语言更具可读性。

## 构建我们的第一个函数

让我们来构建第一个函数。在 IDLE 中打开一个新文件，并输入以下内容。IDLE 会帮助你进行缩进。当你输入 `def` 语句开始定义一个函数时，IDLE 会自动将下一行（以及所有后续行）缩进默认的空格数。要告诉 IDLE 你不再需要缩进代码，你必须按下 Delete 键（Mac）或 Backspace 键（Windows）。通过按 Backspace 或 Delete 键将光标向后移动四个空格，这被称为 *dedent*（取消缩进）或 *outdent*（减少缩进）：

```
def getGroceries():
    print('milk')
    print('flour')
    print('sugar')
    print('butter')
    print()   # 空行
```

这是一个函数的定义。它是你希望计算机能够执行的某项任务的详细实现。就像我们之前食谱中的“将鸡蛋打入碗中”的步骤。这个函数的名字是 `getGroceries`。它包含一系列构成更大任务的详细指令。这些指令行都进行了缩进。该函数的代码由五个简单的 print 语句组成。输入代码，保存文件，然后运行程序看看效果。

当你运行它时，哇哦！绝对没有任何事情发生！为什么？因为我们没有要求程序做任何事情。你可能知道如何扔球、唱歌、开罐头以及做花生酱三明治。但是，如果你正在读这本书，并且没有人要求你做这些事情，你很可能不会执行这些动作中的任何一个。

如果你想让一个函数运行，你必须告诉计算机去运行它。第 3 章讨论了许多 Python 的内置函数（`type`、`input`、`int`、`float` 和 `str`）。Python 知道每个函数要运行什么代码，但是除非在当前运行的程序中调用了这些内置函数之一，否则它们不会执行任何操作。

## 调用用户自定义函数

就像我们对内置函数所做的那样，当你想要使用一个用户自定义函数时，你需要通过指定函数名，后跟一对括号，并包含任何你希望函数处理的数据（参数）来调用它，如下所示：

```
<函数名>(<参数 1>, <参数 2>, ...)
```

因为我们的 `getGroceries` 函数不处理任何数据，所以调用 `getGroceries` 函数时，我们只需要指定它的名称，后跟一对空括号：

```
getGroceries()  # 调用函数，必须有括号，即使没有参数
```

在我们的 Python 文件中，我们将在函数定义之后添加对该函数的调用。任何函数下方的区域通常被称为*主*代码。保存并运行程序：

```
def getGroceries():
    print('milk')
    print('flour')
    print('sugar')
    print('butter')
    print()   # 空行

# 主代码从这里开始
getGroceries()
```

当你保存并运行这段代码时，你应该在 Shell 中看到以下输出：

```
milk
flour
sugar
butter
```

让我们在主代码中添加对同一个函数的第二次调用：

```
def getGroceries():
    print('milk')
    print('flour')
    print('sugar')
    print('butter')
    print()   # 空行

# 主代码从这里开始：
getGroceries()
getGroceries()
```

做出此更改后，你应该在 Shell 中看到以下内容：

```
milk
flour
sugar
butter
milk
flour
sugar
butter
```

到目前为止，你只见过严格从上到下运行的代码。借助创建和使用函数的能力，我们可以影响程序的“执行顺序”；也就是说，我们可以在程序内部跳转。

让我们稍微修改一下代码，以展示一个函数如何调用另一个函数。以下是实现这一点的另一个程序变体：

```
# 这个函数只打印一行星号，后跟一个空行
def separateRuns():
    print('******************')
    print()      # 空行

def getGroceries():
    print('milk')
    print('flour')
    print('sugar')
    print('butter')
    separateRuns()     # 调用另一个函数

# 主代码从这里开始：
getGroceries()
getGroceries()
```

当我们运行这个版本时，你应该在 Shell 中看到以下内容：

```
milk
flour
sugar
butter
******************
milk
flour
sugar
butter
******************
```

以下是运行这段代码时发生的情况。Python 看到 `separateRuns` 的第一个 `def` 语句，并识别出这是一个函数的定义。Python 记住这个函数的位置，并跳过函数的主体（缩进的行）。接下来，它看到 `getGroceries` 函数的 `def` 语句。同样，它记住这个函数的位置，并跳过这个函数的主体。最终，它找到了可执行代码的第一行实际代码——对 `getGroceries()` 的第一次调用。

当这一行运行时，因为它包含对一个函数的调用，Python 会记住它当前的位置，然后执行跳转到 `getGroceries` 函数的 `def` 语句。函数内部的每个 `print` 语句都会运行，并输出相应的值。在最后一个语句处，Python 发现对另一个函数 `separateRuns` 的调用。Python 记住它来自哪里，并将控制权转移到该函数中。`separateRuns` 函数首先打印一行星号（以表示一次运行的结束），然后打印一个空行（以将输出与其他运行分隔开）。由于该函数没有更多工作要做，控制权被转移回调用它的地方（在 `getGroceries` 内部）。由于这是 `getGroceries` 的最后一行，控制权又被转移回调用该函数的地方（在主代码中）。在下一行，Python 发现对 `getGroceries` 的另一次调用。控制权再次转移到该函数中，并且整个序列重复执行。在第二次调用 `getGroceries` 完成后，Python 发现没有更多代码行需要运行，程序终止。

## 在用户自定义函数中接收数据：参数

我们的 `getGroceries` 函数是一个很好的用户自定义函数示例，但它并不太实用。每次调用 `getGroceries` 时，它都执行完全相同的操作：这就是所谓的*硬编码*示例。如果有一个函数能根据传入的数据执行不同的操作，那将会更有趣、更实用。

回想一下我们之前关于内置函数的讨论，当你调用一个函数时，可以传递数据。你传递的每一段数据都称为一个*参数*。当我们通过函数调用传递参数时，函数可以被编写为根据数据的值执行不同的工作或生成不同的结果。现在，我们可以看看调用的另一面：如何接收传入函数的数据。

### 定义

*形参*是一个变量（在函数的 `def` 语句中定义），当函数启动时会被赋予一个值。（它也被称为*形参变量*。）

回想一下我们巧克力蛋糕食谱的例子。在讨论那个食谱时，我们说过 `blend` 就像一个函数。`blend` 的定义是一系列步骤，这些步骤构成了一个更大的任务；它在我们的食谱中被多次使用。此外，请记住，在我们的巧克力蛋糕食谱中，每当指示我们进行混合时，总会指定两条信息：搅拌器的功率设置和搅拌器需要运行的分钟数。如果你将 `blend` 视为一个 Python 函数，那么每次调用时传入的两条数据都会在函数内部被接收和使用。`blend` 函数的 Python 版本可能如下所示：

```
def blend(powerSetting, nMinutes):
```

在这个 `blend` 的定义中，`powerSetting` 和 `nMinutes` 是形参。它们是变量，其值在另一段代码调用该函数并开始运行时被赋值。以下是调用 `blend` 函数的不同示例。

```
blend('high', 10)
...
blend('medium', 1)
...
blend('low', 1)
...
desiredSetting = 'high'
numberOfMinutes = 8
blend(desiredSetting, numberOfMinutes)
```

在每次对 `blend` 函数的调用中，我们都为功率设置和分钟数传递了不同的值。每次调用发生时，第一个实参的值被放入函数的第一个形参：`powerSetting`。然后第二个实参的值被放入函数的第二个形参：`nMinutes`。当第一次调用发生时，控制权转移到 `blend`，`powerSetting` 被设置为字符串 `'high'`，`nMinutes` 被设置为值 10。在最后一次调用中，我们传递了变量 `desiredSetting` 和 `numberOfMinutes` 的*值*（见图 4-1）。

![images/371269_2_En_4_Fig1_HTML.jpg](img/371269_2_En_4_Fig1_HTML.jpg)

图 4-1

实参的值被赋值给函数中的形参

你可以将其想象为有一条赋值语句，将每个实参的值赋给相应的形参变量。

## 构建带参数的用户自定义函数

让我们在 Python 中实际尝试一下。我们将修改 `getGroceries` 函数，使其使用一个参数。也就是说，我们不总是打印 *milk* 作为购物清单的第一项，而是允许调用者调用 `getGroceries` 并传入一个要获取的物品——但我们仍然希望打印剩余三个硬编码的物品。调用者传入的任何内容都应作为第一项打印出来。为此，在 `getGroceries` 的定义中，我们包含一个参数，将其命名为 `item1`（只是一个示例名称——形参变量可以使用任何合法的变量名）：

```python
def getGroceries(item1):    # 使用一个形参变量
    print(item1)  # 打印 item1 变量的内容
    print('flour')
    print('sugar')
    print('butter')
    separateRuns()
```

以下是一些使用不同实参值调用 `getGroceries` 的示例：

```python
getGroceries('eggs')
getGroceries('beer')
getGroceries('apples')
```

当这些调用中的每一个运行时，`getGroceries` 的第一个 `print` 语句会打印每次调用时传入的值。输出如下所示：

```
eggs
flour
sugar
butter
******************
beer
flour
sugar
butter
******************
apples
flour
sugar
butter
******************
```

注意，每组的第一项是不同的，并且与传入的内容匹配。现在，让我们再次修改 `getGroceries`，这次让它接受四个参数。我们还将每个硬编码的 `print` 语句改为打印相应的形参：

```python
def getGroceries(item1, item2, item3, item4):
    print(item1)
    print(item2)
    print(item3)
    print(item4)
    separateRuns()
```

根据这个定义，我们现在必须用四个实参来调用我们的函数：

```python
# 现在用四个实参调用函数
getGroceries('eggs', 'soap', 'lettuce', 'cat food')
getGroceries('beer', 'milk', 'soda', 'peas')
```

实参和形参的顺序很重要。也就是说，第一个实参的值赋给第一个形参，第二个实参的值赋给第二个形参，依此类推，无论有多少个实参和形参。此外，调用中的实参数量必须与被调用函数中的形参数量匹配。如果数量不匹配，Python 将生成一条错误消息。上述调用的输出如下所示：

```
eggs
soap
lettuce
cat food
******************
beer
milk
soda
peas
******************
```

我们调用的是同一个函数，但由于传递了不同的实参，函数执行了不同的操作；在这种情况下，它打印出了不同的结果。我们也可以使用变量作为任何实参来调用函数：

```python
mustGet = 'paper plates'
mustAlsoGet = 'chocolate candy bars'
getGroceries(mustGet, mustAlsoGet, 'lettuce', 'cat food')
```

这些行生成以下输出：

```
paper plates
chocolate candy bars
lettuce
cat food
******************
```

在最后一次调用中，`mustGet` 和 `mustAlsoGet` 变量被求值，`'paper plates'` 和 `'chocolate candy bars'` 的值与 `'lettuce'` 和 `'cat food'` 一起作为实参传递。

## 构建一个执行加法运算的简单函数

让我们构建一个稍微实用一点的示例。下面，我们将构建一个函数，其目的是接受一个数值形参，将其加二，并打印结果：

```python
def addTwo(startingValue):
    endingValue = startingValue + 2
    print('The sum of', startingValue, 'and 2 is:', endingValue)

# 用不同的实参调用函数两次
addTwo(5)
addTwo(10)
```

每个形参变量都会获取传入的匹配实参的值。在这个示例中，从第一次调用开始，`startingValue` 被赋值为 5。在第二次调用中，`startingValue` 被赋予值 10。这是两次调用 `addTwo` 的输出：

```
The sum of 5 and 2 is: 7
The sum of 10 and 2 is: 12
```

## 构建一个计算平均值的函数

让我们构建一个更实用、更贴近现实的函数。下面这个函数用于计算四个数字的平均值。同样，我们可以为参数变量使用任何合法的变量名——这里为了简单起见，我们只展示像 `param1`、`param2` 这样的名称：

```python
def calculateAverage(param1, param2, param3, param4):
    # 将数字相加，然后除以数字的个数
    total = param1 + param2 + param3 + param4
    average = total / 4.0
    print('平均值是:', average)

calculateAverage(2, 3, 4, 5)
calculateAverage(-3, 5.2, 15, 1000.8)
calculateAverage(1.4, -2.5, 14.3, 200.5)
```

这将生成以下输出：

```
平均值是: 3.5
平均值是: 254.5
平均值是: 53.425
```

这个例子展示了 Python 的一个固有特性。在对 `calculateAverage` 的三次调用中，我们传入了整数和浮点数的不同组合。该函数在所有情况下都计算并打印出了正确的结果。再看第二次调用。第一个参数是整数 -3，第二个参数是值为 5.2 的浮点数。然而，作为函数的编写者，你无需担心这种可能性，也无需做任何特殊处理来让计算适用于不同类型的数据。函数中的每个参数（`param1`、`param2`、`param3` 和 `param4`）都会采用传入参数的值和类型。这在编程语言中非常罕见，也展示了 Python 动态数据类型的灵活性。

## 从函数返回值：return 语句

Python 通过缩进——或者更准确地说，通过缩进的结束——来识别函数的结束。一旦找到与定义函数的 `def` 语句具有相同缩进的行，Python 就知道已经到达了函数定义的末尾。在最后一个缩进的语句执行完毕后，控制权会返回到调用函数位置之后的一点。

在目前展示的小型函数中，每个函数都以执行 `print` 语句打印出一些结果而结束。但在大多数情况下，用户自定义函数通常是为了进行计算以生成答案，并将该答案返回给调用者。请记住，你见过的所有内置函数都是这样运作的。

这个概念或许可以通过一个类比来最好地解释。假设我是一名经理，我有一名员工，她是分析小部件成本的专家。我是一位自豪的经理，因为我雇佣了这名员工，并以最佳方式培训她进行这项分析。这名员工现在可以独立完成成本分析。我已经逐渐信任这名员工工作出色，并且总能给出正确的答案。因此，作为经理，我现在可以从更高的层面思考问题，而不再需要亲自担心分析小部件成本的细节。我知道，任何时候我需要获得小部件的最佳价格，我都可以询问我的员工，并且会得到一个正确的成本答案。

这就是典型函数的工作方式。首先，你必须编写函数的代码（培训你的员工）。但是，一旦你相信函数以正确的方式工作（员工给你正确的结果），你就会开始信任这个函数（员工）。你不再需要担心底层工作是如何完成的。你可以在更高的层面上工作，并假设函数会正确响应。

在 Python 中，当一个函数想要将结果返回给调用者时，它会使用 `return` 语句并指定要返回的值。其通用形式如下：

```python
return
```

调用者可以将返回的值用于任何需要的地方。通常，调用者会获取返回的值并将其存储在一个变量中。例如，下面是之前 `addTwo` 函数的一个修改版本，它返回一个数字值：

```python
def addTwo(startingValue):
    endingValue = startingValue + 2
    return endingValue  # 将结果返回给调用者

sum1 = addTwo(5)
sum2 = addTwo(10)
print('将 2 加到 5 和将 2 加到 10 的结果是:', sum1, '和', sum2)
```

在这个例子中，我们首先用参数 5 调用 `addTwo` 函数。在函数内部，该值被赋给 `startingValue` 参数变量。函数运行并计算出 `endingValue` 为 7。使用 `return` 语句，函数将结果返回给调用者。在主代码的赋值语句中，调用 `addTwo(5)` 的值变为 7，赋值语句的其余部分继续执行，变量 `sum1` 被设置为 7。第二次调用以相同方式运行，变量 `sum2` 被设置为 12。这是代码的输出：

```
将 2 加到 5 和将 2 加到 10 的结果是: 7 和 12
```

让我们修改之前的 `calculateAverage` 函数，使其不打印结果，而是将结果返回给调用者。我们可以这样做：

```python
def calculateAverage(param1, param2, param3, param4):
    # 将数字相加，然后除以数字的个数
    total = param1 + param2 + param3 + param4
    average = total / 4.0
    return average    # 将答案返回给调用者

average1 = calculateAverage(2, 3, 4, 5)
average2 = calculateAverage(-3, 5.2, 15, 1000.8)
average3 = calculateAverage(1.4, -2.5, 14.3, 200.5)
print('三个平均值分别是:', average1, average2, average3)
```

我们调用了 `calculateAverage` 函数三次，每次调用都传入四个值作为参数。对于每次调用，函数都会运行并返回一个值。每次调用 `calculateAverage` 的结果都被存储到一个单独的变量中。这是生成的输出：

```
三个平均值分别是: 3.5 254.5 53.425
```

### 不返回值：None

当我们刚开始讨论函数时，我们看到了函数如何可以简单地结束而不使用任何 `return` 语句。当一个函数没有显式的 `return` 语句时，Python 会构建一个隐式的 `return` 语句，该语句不返回任何值。事实上，你可以编写一个不返回任何值的 `return` 语句：

```python
return   # 未指定返回值
```

但是，当执行一个没有返回任何值的 `return` 语句时，Python 实际上会返回一个特殊值 `None`。`None` 是一个 Python 关键字，意思是*没有值*。下面的函数将一个数字乘以自身（计算数字的平方）：

```python
def square(number):
    answer = number * number
    return     #  注意：这是一个错误，没有返回答案

userNumber = input('输入一个数字: ')
userNumber = float(userNumber)   # 转换为浮点数
numberSquared = square(userNumber)   # 调用函数并保存结果
print('你输入的数字的平方是', numberSquared)
```

当我们运行这段代码并输入任何数字时，输出如下：

```
你输入的数字的平方是 None
```

这当然不是你想要的或期望的结果。但是，如果你理解 `None` 是当函数有一个简单的 `return` 语句时返回的值，那么你就可以轻松地追踪到这种类型的错误并纠正它。以下是修正后的版本：

```python
def square(number):
    answer = number * number
    return answer    #  这会返回正确的答案
```

### 返回多个值

Python 对 `return` 语句进行了进一步扩展。在大多数其他编程语言中，`return` 语句只能返回零个或一个值。而在 Python 中，就像你可以向函数传入任意数量的值一样，你也可以返回任意数量的值：

```python
return , , , ...
```

例如，你可以创建一个返回三个值的函数，如下所示：

```python
def myFunction(parameter1, parameter2):
    #
    # 函数体，进行计算
    # 为 answer1、answer2 和 answer3 赋值
    return answer1, answer2, answer3   # 将三个答案返回给调用者
```

然后，你可以通过如下代码调用 `myFunction`：

```python
variable1, variable2, variable3 = myFunction(argument1, argument2)
```

也就是说，你调用 `myFunction` 并传入两个参数。该函数执行其所需操作并返回三个值。这个调用实际上是赋值语句的一部分。当函数执行完毕并执行其 `return` 语句时，返回的三个值会被存储到赋值运算符（等号）左侧的三个变量中。赋值语句中变量的顺序与函数 `return` 语句中答案变量的顺序一致。

关于 `return` 语句，还有一点需要澄清。无论函数执行何种类型的 `return` 语句（不返回值、返回一个值或多个值），代码的执行都会立即退出该函数，并将控制权返回到调用该函数的位置之后。如果 `return` 语句下方有任何代码，这些代码将不会被执行。这一点常常让新手程序员感到困惑。下面是一个简单的例子：

```python
def sayHello(name):
    print('Hello')
    return
    print(name)
```

当被调用时，此函数会打印单词 `Hello`，然后立即返回。第二个 `print` 语句不会执行。

## 调用和函数中的具体变量名与通用变量名

新手程序员常常难以区分函数外部和内部的变量名。这里提供一种思考此类变量名的通用方法。函数的定义之一就是，函数通常会被程序的不同部分调用。来自不同调用的传入数据可能具有截然不同的含义。然而，通常情况下，函数的代码并不知道，也不需要知道它正在处理的数据的底层含义。

例如，之前我们看到了一个计算平均值的函数。该函数接收一个数字序列，但函数不需要理解这些数字代表什么。它的工作只是计算平均值。只有调用该函数的代码需要知道它传入的值的含义。下面的程序包含了相同的 `calculateAverage` 函数。在主代码中，我们调用该函数来计算一场橄榄球比赛中两种不同的统计数据平均值：前四次冲球进攻获得的码数和前四次传球进攻获得的码数：

```python
def calculateAverage(param1, param2, param3, param4):
    # 将数字相加并除以数字的个数
    total = param1 + param2 + param3 + param4
    average = total / 4.0
    return average # 将答案返回给调用者

yardsOnRun1 = 4
yardsOnRun2 = 6.5
yardsOnRun3 = 2.5
yardsOnRun4 = -2
averageYardsPerRun = calculateAverage(yardsOnRun1, yardsOnRun2, yardsOnRun3, yardsOnRun4)
print('每次冲球平均码数为：', averageYardsPerRun)

yardsOnPass1 = 0
yardsOnPass2 = 25.5
yardsOnPass3 = 0
yardsOnPass4 = 12
averageYardsPerPass = calculateAverage(yardsOnPass1, yardsOnPass2, yardsOnPass3, yardsOnPass4)
print('每次传球平均码数为：', averageYardsPerPass)
```

在主代码中，我们有四个变量，分别设置为前四次冲球每次获得的码数。这些变量的命名表达了它们所代表的数据（`yardsOnRun1`、`yardsOnRun2` 等）。然后，我们调用 `calculateAverage` 函数，传入这些变量的值。在主代码中，变量名（在函数调用中用作参数）是极其具体的。然而，在 `calculateAverage` 函数内部，作为参数接收的值被赋予了通用的参数变量名（`param1`、`param2`、`param3` 和 `param4`）。该函数执行相应的计算，并将其结果存储在一个名为 `average` 的通用变量中。当函数返回结果时，主代码将结果存储到具体命名的变量 `averageYardsPerRun` 中。

这个过程会重复进行，但这次，我们使用的变量名暗示了每次传球进攻获得的码数（`yardsOnPass1`、`yardsOnPass2` 等）。同样，这些非常具体命名的变量通过函数调用传入。函数接收这些值并将它们放入更通用的参数变量中。当函数返回结果时，主代码将此结果存储到具有明确含义的变量 `averageYardsPerPass` 中。这是一个值得遵循的良好模式。

### 提示

在创建参数变量名时，尽量使用仍能暗示其含义的通用名称。但在函数调用中使用变量时，尽量使用尽可能具体的变量名。这样，你通常可以避免在调用和函数定义中使用相同的变量名。

## 温度转换函数

为了将所有内容整合起来，让我们逐步创建两个非常有用的函数。在美国，温度使用华氏温标测量。世界上大多数其他地区使用摄氏（或百分度）温标。这两种温标差异很大，但可以使用两个简单的公式轻松进行转换。公式如下：

华氏度转摄氏度：
*   C = (F – 32) × (5/9)

摄氏度转华氏度：
*   F = (1.8 × C) + 32

以下是两个执行这些转换的 Python 函数。对于这两个函数，我们传入一个温标下的值，每个函数返回另一个温标下的值：

```python
def F2C(nDegreesF):
    nDegreesC = (nDegreesF - 32) * (5.0 / 9.0)
    return nDegreesC

def C2F(nDegreesC):
    nDegreesF = (1.8 * nDegreesC) + 32
    return nDegreesF
```

有了这些函数定义，我们现在可以构建一些主代码来交互式地使用这些函数。我们可以要求用户输入每个温标下的温度，然后将其转换并以另一种温标打印出来：

```python
# 要求用户输入待转换值的代码：
usersTempF = input('请输入华氏度数值：')
usersTempF = float(usersTempF)
convertedTempC = F2C(usersTempF)
print(usersTempF, '华氏度等于：', convertedTempC, '摄氏度。')

usersTempC = input('请输入摄氏度数值：')
usersTempC = float(usersTempC)
convertedTempF = C2F(usersTempC)
print(usersTempC, '摄氏度等于：', convertedTempF, '华氏度。')
```

如果我们输入华氏度值 212（水的沸点）和摄氏度值 0（水的冰点），我们会看到以下输出：

```
请输入华氏度数值：212
212.0 华氏度等于：100.0 摄氏度。
请输入摄氏度数值：0
0.0 摄氏度等于：32.0 华氏度。
```

这些函数产生的结果互为逆运算。以下是对这些函数使用任意值进行的一个有趣测试：

```python
>>> print(F2C(C2F(123.45)))
123.45
```

在这段代码中，最内层的函数调用 `C2F` 首先运行，它将摄氏度值 123.45 转换为其等效的华氏度。然后，该值（无论是什么）被传入 `F2C` 函数，该函数将其转换回华氏度。结果就是我们开始时的数字。

## 函数在 Python 文件中的放置位置

请注意，在所有函数和函数调用的示例中，定义函数的代码始终位于 Python 文件的顶部。程序的主代码（通常包含对这些函数的调用）则写在函数定义的下方。这就是典型故事的写法：在角色登场时，会先给出一些关于其个性的细节——或许会描述角色的外貌，或许会交代背景故事——然后才让角色开口说话。

如果你的主代码试图在函数定义之前调用它，Python 就会报错。请记住，当你运行程序时，Python 会在执行开始前读取所有代码。Python 会记住函数在代码中的定义位置，但不会运行这些函数。相反，它会继续扫描，直到找到第一个不在任何函数内部的语句；这才是实际开始执行的地方。在执行代码时，如果 Python 试图调用一个尚未见过的函数，它将不知道函数在哪里，并会给出错误消息，提示该函数未定义。

## 切勿编写多份相同的代码

软件开发中的一个关键概念是，你永远不应该拥有多份相同的代码。在本书的前面部分，我们编写了用于计算直角三角形斜边（最长边）的 Python 代码。下面是一个示例，展示了我们想要向用户询问两组不同直角三角形边长时的代码可能是什么样子：

```python
firstTriangleSide1 = input('Enter side 1: ')
firstTriangleSide2 = input('Enter side 2: ')
firstTriangleSide1 = float(firstTriangleSide1)
firstTriangleSide2 = float(firstTriangleSide2)
firstTriangleHypot = ((firstTriangleSide1 ** 2) + (firstTriangleSide2 ** 2)) ** 0.5
print('The hypotenuse of the first triangle is:', firstTriangleHypot)

secondTriangleSide1 = input('Enter the first side: ')
secondTriangleSide2 = input('Enter second side: ')
secondTriangleSide1 = float(secondTriangleSide1)
secondTriangleSide2 = float(secondTriangleSide2)
secondTriangleHypot = ((secondTriangleSide1 ** 2) + (secondTriangleSide2 ** 2)) ** 0.5
print('The hypotenuse of the second triangle is:', secondTriangleHypot)
```

每当你发现自己基本上在多个地方编写了相同的代码时，这应该立即触发你将此类代码改写成函数的操作。以下是前面代码的一个变体，但使用了函数并传递了参数：

```python
# 假设传入的值可以是表示字符串的值
def calculateHypotenuse(side1, side2):
    side1 = float(side1)
    side2 = float(side2)
    hypot = ((side1 ** 2) + (side2 ** 2)) ** 0.5
    return hypot

firstTriangleSide1 = input('Enter side 1: ')
firstTriangleSide2 = input('Enter side 2: ')
hypot1 = calculateHypotenuse(firstTriangleSide1, firstTriangleSide2) # 调用函数进行计算

secondTriangeSide1 = input('Enter the first side: ')
secondTriangeSide2 = input('Enter second side: ')
hypot2 = calculateHypotenuse(secondTriangeSide1, secondTriangeSide2) # 调用函数进行计算

print('The hypotenuse of the first triangle is: ', hypot1)
print('The hypotenuse of the second triangle is: ', hypot2)
```

以这种方式构建和使用函数背后的思考有两点。

首先，创建一个函数来执行底层工作，可以让你为一组指令赋予一个名称。在这个例子中，使用像 `calculateHypotenuse` 这样的名称，使得函数的用途极其清晰。正如我之前所描述的，一旦你编写了这样的函数，你就可以通过使用其名称来调用它，而不必担心函数内部的细节。

其次，也是更重要的一点，函数内部的代码是集中管理的。也就是说，如果你需要更改函数的代码，你只需要在一个地方进行修改。如果像前面的代码那样没有放在函数中，并且你有多个副本，请考虑一下要进行更改需要做什么。想象一下，你在斜边公式中发现了一个错误。你将不得不检查所有代码，并在每个执行此计算的地方进行相同的更改。在我们目前构建的小型程序中，这可能看起来不是一项大任务，但当你开始编写大型程序时，只保留一份代码副本对于构建和维护可靠的软件至关重要。

### 注意

这种绝不编写多份相同代码的原则被称为 DRY 原则：不要重复自己（Don't Repeat Yourself）。

## 常量

在程序中，经常需要一个不会改变的数字或字符串。例如，假设你正在开发一个计算餐厅账单价格的项目。假设一个汉堡的价格是三美元。在程序运行期间，这个值永远不会改变。因此，要计算订单中所有汉堡的成本，你可以编写一行代码，将汉堡数量乘以 3.00 来计算汉堡成本。再假设你的餐厅还卖奶昔，奶昔的价格也是三美元。

作为餐厅老板，你决定将汉堡的价格从三美元提高到三美元二十五美分。要更新你的程序，你可以使用 IDLE 并选择“编辑”➤“替换”，将所有出现的 3.00 替换为 3.25。但如果你这样做，你不仅提高了汉堡的价格，还提高了奶昔以及菜单上任何其他价格为三美元的项目的价格。这显然是错误的方法。相反，你必须找到程序中所有出现 3.00 的地方，并逐行判断该 3.00 代表的是汉堡还是其他东西，然后只更改相应的那一处。虽然在一个小型餐厅程序中这可能非常简单，但在大型程序中，这种类型的更改可能会花费大量时间，并且非常容易出错。

在 Python 中，我们可以为这样的数字创建一个变量，以便在整个程序中*通过名称*来引用它。

### 定义

*常量* 是一个其值在整个程序中都不会改变的变量。

常量通过简单的赋值语句创建，通常放在程序的顶部——甚至在任何函数定义之前。示例如下：

```python
costPerHamburger = 3.00
```

创建常量并没有什么特别之处。它实际上只是另一个变量。我们如何确保没有其他代码更改这个值呢？不幸的是，没有办法阻止常量被更改。但是有一个被广泛接受的 Python 命名约定用于常量。当定义一个用作常量的变量时，创建一个所有字母都大写的名称，并用下划线连接单词。以这种方式命名变量，是向你和其他程序员发出信号，表明此变量是一个常量，其值不应被重新赋值。以下是一些可能在我们餐厅程序这样的程序中使用的示例：

```python
COST_PER_HAMBURGER = 3.00
COST_PER_HOT_DOG = 2.00
COST_PER_MILK_SHAKE = 3.00
```

然后，我们将在计算中使用 `COST_PER_HAMBURGER`、`COST_PER_HOT_DOG`、`COST_PER_MILK_SHAKE` 等，而不是使用数字价格。这样，如果某个项目的成本发生变化，只需要更改一行代码：该常量的原始赋值语句。不需要其他任何更改，*并且*你的代码会变得更具可读性。这是应用 DRY 原则的另一个例子。

# 作用域

我们已经讨论过变量具有类型（整数、浮点数、布尔值、字符串）。但变量也有生命周期。让我们从另一个定义开始。

## 定义

*作用域*是指变量处于活动状态的代码范围。

在 Python 中，变量有三种作用域级别。不过，在本书中，我们只讨论两种作用域级别：全局作用域和局部作用域。

全局变量是在程序的主代码顶层创建的。它们具有所谓的*全局作用域*。全局变量会保持其值，并在整个程序中可用。以下是我们最近看过的关于调用函数的代码：

```python
firstTriangleSide1 = input('Enter side 1: ')
firstTriangleSide2 = input('Enter side 2: ')
hypot1 = calculateHypotenuse(firstTriangleSide1, firstTriangleSide2) # 调用函数进行计算
secondTriangeSide1 = input('Enter the first side: ')
secondTriangeSide2 = input('Enter second side: ')
hypot2 = calculateHypotenuse(secondTriangeSide1, secondTriangeSide2) # 调用函数进行计算
print('The hypotenuse of the first triangle is:', hypot1)
print('The hypotenuse of the second triangle is:', hypot2)
```

变量 `firstTriangleSide1`、`firstTriangleSide2`、`hypot1`、`secondTriangleSide1`、`secondTriangleSide2` 和 `hypot2` 都是全局变量。请注意，代码的编写方式假设即使在使用这些变量的代码行之间插入了函数调用，它们也能保持其值。

*全局变量*（在主程序代码中创建）可以在函数内部合法使用。然而，强烈建议*永远不要*这样做。在函数内部使用全局变量会导致一种称为*意大利面条式代码*的不良编程实践，这些变量可以在程序的任何地方被使用和修改。这种编程风格使得代码非常难以理解，并且极难维护和修改，因为对任何函数的调用都可能改变一个或多个全局变量。

与其在函数内部使用全局变量，不如在函数需要某个全局变量中保存的值时，在调用函数时将该值作为参数传递给函数。如果函数想要有效地改变全局变量的值，它应该返回一个值，然后调用者可以将该调用的结果设置为全局变量的新值。

上一节讨论了常量。我建议在程序的顶层创建常量。以这种方式创建时，常量也具有全局作用域。由于常量是全局的，它们可以在程序中的任何函数内部使用。全局常量是好事。常量有助于阐明含义，而不是让“魔法数字”散布在代码中。

考虑以下计算购买一定数量小部件和大部件成本的程序示例。在这个程序中，小部件每个五美元，大部件每个八美元，税率为百分之九：

```python
TAX_RATE = .09  # 9% 的税率
COST_PER_SMALL_WIDGET = 5.00
COST_PER_LARGE_WIDGET = 8.00
def calculateCost(nSmallWidgets, nLargeWidgets):
    subTotal = (nSmallWidgets * COST_PER_SMALL_WIDGET) + (nLargeWidgets * COST_PER_LARGE_WIDGET)
    taxAmount = subTotal * TAX_RATE
    totalCost = subTotal + taxAmount
    return totalCost
total1 = calculateCost(4, 8)  # 4 个小部件和 8 个大部件
print('Total for the first order is', total1)
total2 = calculateCost(12, 15)
print('Total for the second order is', total2)
```

注意程序顶部、任何函数之外的 `TAX_RATE`、`COST_PER_SMALL_WIDGETS` 和 `COST_PER_LARGE_WIDGET` 变量。命名约定表明这些变量旨在作为常量。由于它们具有全局作用域，它们可以在 `calculateCost` 函数内部（正确且清晰地）使用。

*局部变量*是在函数内部创建的。局部变量的作用域从它在函数中首次使用的位置开始，到该函数结束为止。当函数结束时，函数内部使用的任何局部变量都会字面意义上地消失。以下是相同的代码，但用于演示 `calculateCost` 函数内部的局部变量：

```python
TAX_RATE = .09  # 9% 的税率
COST_PER_SMALL_WIDGET = 5.00
COST_PER_LARGE_WIDGET = 8.00
def calculateCost(nSmallWidgets, nLargeWidgets):
    subTotal = (nSmallWidgets * COST_PER_SMALL_WIDGET) + (nLargeWidgets * COST_PER_LARGE_WIDGET)
    taxAmount = subTotal * TAX_RATE
    totalCost = subTotal + taxAmount
    return totalCost
total1 = calculateCost(4, 8)  # 4 个小部件和 8 个大部件
print('Total for first order is', total1)
total2 = calculateCost(12, 15)
print('Total for second order is', total2)
```

在函数内部，我们创建并使用了 `subTotal`、`taxAmount` 和 `totalCost` 局部变量。它们是局部变量，因为它们只在函数内部使用。此外，所有参数变量，即在 `def` 语句中列出的那些，也都是局部变量。参数（或参数变量）在函数被调用时被赋予值，并在函数结束时消失。

你无法在函数外部访问局部变量，因为这些变量已超出作用域且不再存在。在下面的代码中，主代码中多了一行，试图打印在函数内部计算出的税额。任何在程序主代码中访问局部变量的尝试都会导致错误消息：

```python
TAX_RATE = .09  # 9% 的税率
COST_PER_SMALL_WIDGET = 5.00
COST_PER_LARGE_WIDGET = 8.00
def calculateCost(nSmallWidgets, nLargeWidgets):
    subTotal = (nSmallWidgets * COST_PER_SMALL_WIDGET) + (nLargeWidgets * COST_PER_LARGE_WIDGET)
    taxAmount = subTotal * TAX_RATE
    totalCost = subTotal + taxAmount
    return totalCost
total1 = calculateCost(4, 8)  # 4 个小部件和 8 个大部件
print(taxAmount)            # 尝试从上述函数访问局部变量
print('Total for first order is', total1)
total2 = calculateCost(12, 15)
print('Total for second order is', total2)
```

这会生成以下错误：

```python
Traceback (most recent call last):
  File "/Learn to Program with Python/Chapter 4 - User-Defined Functions/CostsWithTaxError.py",
    line 12, in <module>
      print(taxAmount)
NameError: name 'taxAmount' is not defined
```

你可以这样理解：当你从主代码或另一个函数调用一个函数时，调用者的代码有其自己记住的一组变量，而被调用的函数有其自己使用的一组变量。除了全局常量之外，这些变量集应被视为完全独立的。

### 注意

第三种作用域类型称为*类作用域*，它涉及变量在面向对象编程中如何在对象内部使用。不幸的是，这超出了本书的范围。

## 同名全局变量与局部变量

请看以下代码：

```python
def myFunction():
    someVariable = 5
someVariable = 10
myFunction()
print(someVariable)
```

在这段代码中，我们将 10 赋值给一个名为 `someVariable` 的变量。然后我们调用了一个函数。但在函数内部，还有另一条赋值语句将 `someVariable` 设为 5。如果运行这段代码，也许令人惊讶的是，我们会看到输出结果为 10。这是怎么回事呢？

在主代码中，第一条可执行语句创建了一个名为 `someVariable` 的全局变量。然后是一个函数调用。正如我之前所说，函数内部创建的任何变量都是局部变量，其作用域仅限于函数内部。Python 允许你创建与全局变量同名的局部变量。在这个函数内部，局部变量 `someVariable` 被赋值为 5。但当该函数执行完毕后，局部变量 `someVariable` 就消失了。函数返回后，最后的 `print` 语句执行。该 `print` 语句中的 `someVariable` 是全局版本，程序输出其值：10。

尽管 Python *支持* 对全局变量和局部变量使用相同的变量名，但最好从一开始就避免陷入这种情况。对全局变量和局部变量使用相同的名称只会导致后续的混乱。*我本意是要设置局部变量还是全局变量？* 为了明确你的意图，请始终使用不同的名称。

在不同的函数内部重复使用相同的变量名是完全没问题的。因为局部变量在函数内部首次出现时被创建，并在函数结束时被销毁，所以不同函数中使用的同名局部变量之间不会发生名称冲突。

Python 处理此类全局/局部名称冲突的规则非常简单。它总是假定你在函数内部使用的是局部变量。如果你真的想在函数内部使用全局变量——我强烈建议你不要这样做——你可以先使用 `global` 语句告诉 Python 你想使用一个全局变量。以下是一个极不推荐的做法示例：

```python
def myFunction():
    global someVariable    # 告诉 Python 你正在使用一个全局变量
    someVariable = someVariable + 1
someVariable = 20
myFunction()
print(someVariable)
```

运行这段代码会打印出值 21。但如果你想通过函数影响全局变量，更好的写法是：

```python
def myFunction(aVariable):
    aVariable = aVariable + 1  # 修改局部（参数）变量
    return aVariable    # 并返回它
someVariable = 20
someVariable = myFunction(someVariable)  # 传入全局变量，并重新赋值给结果
print(someVariable)
```

## 在函数中查找错误：回溯

在第 2 章中，我演示了当运行时发生错误时，Python 会输出一条称为 *回溯* 的错误消息。如果运行时错误发生在函数内部，通常很难发现和修复，因为一个函数可能在程序中的多个地方被调用。此外，不同的调用通常会传入不同的参数值。

让我们通过一个简单的示例来演示函数中发生的运行时错误。以下是本章前面 `getGroceries` 程序的代码，只是这个版本多了一行导致运行时错误的代码。

```python
def separateRuns():
    print('*****************')
    print(someUndefinedVariable)   # 会导致运行时错误
    print()      # 空行
def getGroceries():
    print('milk')
    print('flour')
    print('sugar')
    print('butter')
    separateRuns()     # 调用另一个函数

# 主代码从这里开始：
getGroceries()
```

主代码调用了 `getGroceries` 函数。该函数打印了一些内容，然后调用了 `separateRuns` 函数。在该函数内部，有一行代码试图打印 `someUndefinedVariable` 的值。由于这个变量从未被定义，它触发了运行时错误。当函数中发生运行时错误时，Python 会显示程序是如何到达导致错误的代码行的。让我们看看 Python 针对这个示例给出的信息。

```python
>>>
milk
flour
sugar
butter
*****************
Traceback (most recent call last):
  File "/Learn to Program with Python/Chapter 4 - User-Defined Functions/Kalb Code Chapter4/Traceback.py", line 15, in <module>
    getGroceries()
  File "/Learn to Program with Python/Chapter 4 - User-Defined Functions/Kalb Code Chapter4/Traceback.py", line 12, in getGroceries
    separateRuns()     # call another function
  File "/Learn to Program with Python/Chapter 4 - User-Defined Functions/Kalb Code Chapter4/Traceback.py", line 4, in separateRuns
    print(someUndefinedVariable)   # will cause a run time error
NameError: global name 'someUndefinedVariable' is not defined
>>>
```

正如你之前所见，实际的错误信息打印在输出的最后一行。因此，首先要做的就是读取这一行，看看是什么错误。在这个回溯中，我们还能看到一串“电子面包屑”，它告诉我们是如何到达导致错误的代码行的。术语 *回溯* 指的是为了进入发生错误的函数而进行的一系列调用。（在其他编程语言中，这通常被称为 *堆栈跟踪*。）

我们从上到下阅读回溯信息。在这个示例中，最上面一行说我们在 `<module>` 的第 15 行。这意味着主代码的源文件第 15 行进行了一次调用。回溯中的下一行告诉我们，代码的第 15 行调用了 `getGroceries` 函数。再下一行回溯信息说，在代码的第 12 行（位于 `getGroceries` 函数内部），我们调用了 `separateRuns` 函数。最后一行回溯信息说，在代码的第 4 行（位于 `separateRuns` 函数内部），`print` 语句中发生了错误。

在大多数开发环境中，每行代码前面都会有一个行号。有了这样的设置，找到回溯中提到的行就很容易了。不幸的是，IDLE 并非如此。相反，IDLE 会在编辑器窗口的右下角显示当前行（光标所在位置）的行号。因此，要在 IDLE 中真正理解回溯，你可能需要大量点击各行代码，并查看右下角来找到与代码行关联的行号（见图 4-2）。

![images/371269_2_En_4_Fig2_HTML.jpg](img/371269_2_En_4_Fig2_HTML.jpg)

图 4-2

当前行号显示在编辑器窗口的右下角

图 4-2 所示的示例非常简单，仅用于说明回溯中可用的信息。当程序变得庞大时，代码通常涉及许多不同的函数调用，执行路径可能会经过多层函数调用。回溯中提供的信息对于追踪导致运行时错误的代码序列变得极其宝贵。

## 本章小结

在本章中，你学习了函数调用的另一面：如何创建用户自定义函数。你看到了遵循食谱如何为构建软件提供了一个很好的类比。我们定义并构建了第一个函数。然后我们学习了如何接收传入函数的数据。我们构建了一些示例函数，以便理解数据如何通过参数在函数调用中传递，以及函数内部如何使用形参接收这些数据。接着，我们讨论了函数如何通过`return`语句返回一个或多个答案。

本章接着讨论了在函数外部使用特定变量名，以及在函数内部使用通用变量名的方法。你看到了一些温度转换函数的示例。我们谈到了应该始终将函数放在 Python 文件的顶部，以及如何编写函数以避免编写多份相同的代码。我向你展示了使用常量如何使代码更易于阅读和修改。我还讨论了作用域：仅在函数内部可用的局部变量和处处可用的全局变量。本章最后解释了如何读取回溯信息中的内容，以找出程序是如何到达运行时错误发生点的。