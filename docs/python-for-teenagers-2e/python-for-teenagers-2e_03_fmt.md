# 3. 字符串处理

欢迎回来，勇敢的英雄！关于超级英雄和反派（尤其是反派），有一点你应该知道——他们往往喜欢喋喋不休。谢天谢地，本章将专注于提升你的能力，并赋予你处理所有文本及文本相关事务的新超能力！

我们将学习处理和操作文本的基础知识，包括常见的文本函数和关于文本数据类型的细节。我们还将介绍格式化文本以及将文本转换为不同数据类型的方法。最后，我们将讨论良好文档的重要性，以及如何为你的代码添加注释，以节省你——以及未来的程序员——大量的麻烦。

所以，穿上你那鲜绿色的紧身衣，戴上那副荧光橙色的面具。擦掉你“神奇小子”（或“神奇女孩”）标志上的番茄酱污渍，让你的手指变得灵活起来。

准备开始编码吧！

## 把你的注释留在门口

在我们进一步深入编程语言之前，有必要先讨论一个我们之前暗示过但一直回避的话题。就像正确的命名约定一样，*注释*（或文档化）代码的艺术是优秀程序员始终会实践的最佳实践之一。这有点像出门前熨烫你的披风。当然，你可以跳过这一步，但那样你就有被宿敌嘲笑的风险。

为代码添加注释有几个原因。首先，程序员经常需要在编写代码之后的某个时间点回顾自己的代码。这可能是几天、几周、几个月甚至几年之后。回顾成千上万行代码可能非常费力，尤其是当你需要识别每个部分的功能时。如果你的代码部分都有标签并附有简短描述，那么导航和查找问题区域或将来可能需要更新的部分就会变得更容易。

你应该练习编写代码文档的另一个原因是，其他程序员很可能需要在某个时间点审查你的代码。这些程序员可能是你的老板、同事，或者未来某个需要对你入职前编写的代码进行修改的程序员。

最后，有时你会将一个程序中的代码复用到另一个程序中——我们称之为效率（当然，前提是你的公司允许你这样做！）。在这些情况下，如果你已经为你的工作添加了注释/文档，那么找到你需要的代码片段将会快得多。

程序员留下注释的方式有很多种——每个人都有自己风格。有些公司可能要求你以非常具体、格式化的风格来编写代码文档，而其他公司则让你自行决定。

还有一点：虽然注释是写在你的代码中的，但解释器或编译器会隐式地忽略它们。这意味着它们完全不会影响你的代码——除非你使用了错误的语法。

要添加注释，你需要使用井号或 `#` 符号。在该行中，`#` 之后出现的任何内容都被视为注释。以下是一个注释示例：

```
# 这段代码随机计算英雄的属性。
```

如果你运行这段代码，什么也不会发生，再次强调，因为 Python 会忽略注释。它们不是为计算机准备的，而是仅供人类和亚人类（也就是程序员）阅读。

让我们看看注释在代码旁边是什么样子。还记得上一章中的 `RandomGenerator.py` 文件吗？打开它，并将以下文本添加到文件中：

```
import random
# 这段代码随机计算英雄的属性。
strength = random.randint(1,20)
intelligence = random.randint(1,20)
endurance = random.randint(1,20)
wisdom = random.randint(1,20)
print("你的角色属性是：")
print("力量：", strength)
print("智力：", intelligence)
print("耐力：", endurance)
print("智慧：", wisdom)
```

如你所见，这使得查看那段代码的具体用途变得更加容易。我们可以在代码片段的末尾添加另一个注释，使其更加清晰：

```
import random
# 这段代码随机计算英雄的属性。
strength = random.randint(1,20)
intelligence = random.randint(1,20)
endurance = random.randint(1,20)
wisdom = random.randint(1,20)
# 随机计算代码结束
print("你的角色属性是：")
print("力量：", strength)
print("智力：", intelligence)
print("耐力：", endurance)
print("智慧：", wisdom)
```

这里的想法是标记出每个执行不同功能的代码段的起点和终点。可以想象，这种文档化工作很容易做得过火，但它确实有其好处。注释多少或注释频率由你自己决定，但作为一条规则，有文档总比没有好。

### 块注释

除了常规注释外，还有一种注释形式称为*块注释*。当你需要多行来解释一段代码时，就会使用这种注释。它也可以用于记录诸如代码编写日期、编写者等信息。请看下面演示块注释的代码：

```
# 导入随机函数
import random
# 此代码由 James Payne 编写
# 将发表在 Apress 出版社的《Python for Teenagers》一书中
# 此代码块随机计算角色的属性值。
strength = random.randint(1,20)
intelligence = random.randint(1,20)
endurance = random.randint(1,20)
wisdom = random.randint(1,20)
# 随机数生成代码结束
# 打印玩家属性
print("你的角色属性为：")
print("力量：", strength)
print("智力：", intelligence)
print("耐力：", endurance)
print("智慧：", wisdom)
```

如你所见，进行块注释只需在你打算注释的每一行开头添加一个井号（`#`）即可。

### 行内注释

另一种注释方式称为*行内注释*。这意味着你在代码的同一行留下注释。它们不如其他注释形式常见，但在需要说明某行代码的具体功能时非常有用。例如，在我们的 `RandomGenerator.py` 文件中，我们首先导入了 `random`。虽然对于查看你代码的程序员来说，这行代码的含义显而易见，但我们*可以*留下一个行内注释来解释它。

效果如下：

```
import random      # 导入 random 模块
```

作为规则，除非你觉得需要解释某一行代码的作用，否则尽量避免使用行内注释。

### 注释的其他用途

在代码中留下注释的最后一个用途：查找错误。虽然这听起来可能不太常规，但实际上非常实用。有时你的代码可能会报错，你需要缩小范围找出是哪部分代码出了问题。与其大段删除 Python 代码，你完全可以先将部分代码注释掉。请记住，当 Python 看到 `#` 符号时，它会忽略该行中 `#` 之后的所有字符。

如果我们注释掉以下代码，它的运行结果将与之前不同：

```
import random
strength = random.randint(1,20)
intelligence = random.randint(1,20)
endurance = random.randint(1,20)
wisdom = random.randint(1,20)
print("你的角色属性为：")
# print("力量：", strength)
# print("智力：", intelligence)
print("耐力：", endurance)
print("智慧：", wisdom)
```

使用这段代码，我们将不会在屏幕上看到角色的力量或智力属性被打印出来，因为我们注释掉了那部分代码。相反，只会显示耐力和智慧属性。

要让程序恢复正常状态，我们只需移除 `#` 符号即可。请随意为你的代码添加注释，并尝试注释掉部分代码，看看它对程序产生什么影响。

## 文本处理——无需手机

既然我们已经理解了注释的重要性以及如何编写注释来记录代码，我们可以继续学习下一种数据类型——*字符串*。

字符串数据类型包含你可以键入的任何字符，只要它们被包含在引号“ ”内即可。本质上，它可以是任何字母、数字或特殊符号。它可以是一个单独的字母、一个句子，或者是字母、数字和特殊符号的混合体。

让我们创建一个名为 `LearningText.py` 的新文件。将以下文本添加到文件中：

```
# 这是打印文本的方法
print("天哪，是烧烤大师！")
```

如果你愿意，也可以选择使用单引号来编写代码：

```
# 这是打印文本的方法
print('天哪，是烧烤大师！')
```

然而，如果你运行第二个版本的代码，将会得到一个*无效语法错误*。你能找出为什么会发生这种情况吗？让我们更仔细地检查一下代码。我们知道 `print()` 函数会打印引号内的任何内容。虽然我们的句子以单引号开头和结尾，但如果你仔细看，会发现第三个引号——在单词“it’s”中。

当我们在 `print` 函数中使用单引号时，必须小心，因为 Python 无法区分引号和缩写中的撇号。当它看到单词“Holy”之前的第一个引号时，会开始解析参数。然后，当它在单词“it’s”中遇到撇号时，解释器会感到困惑，将其视为结束引号。最后，它遇到第三个单引号，就会抛出错误。

有几种方法可以避免这类问题。首先，作为规则，始终使用双引号。其次，在需要或想要使用单引号的情况下，*转义*可以解决你的问题。

转义键本质上是一个反斜杠（`\`）字符，它告诉 Python 将单引号视为普通字符。要使用它，你只需将其添加在你希望 Python 视为纯文本的字符之前。以下是编码方式：

# 这是打印文本的方法
```python
print('天哪，是烧烤大师！') # 注意转义键的使用
```

现在如果你运行代码，将会得到如图 3-1 所示的结果：

![](img/468718_2_En_3_Fig1_HTML.png)

一张截图显示以下文本：天哪是烧烤大师。

图 3-1

使用转义键格式化打印语句

为简单起见，我们现在暂时恢复使用双引号来编写代码。请继续做出这个修改——我会在这里等着。

完成了？很好。让我们再添加几行文本：

```python
# 这是打印文本的方法
print("天哪，是烧烤大师！")
print("他滋滋作响的烤肉让人无法抗拒！")
print("快，神奇小子！拿些神奇面包给我做个三明治！")
print("引用一位天才的话：'人不能只靠面包和水活着！'")
```

这段代码有两个目的。首先，它向你展示了如何打印多行文本。其次，它展示了一个你可能交替使用双引号和单引号的实例。在使用正确语法时，当引用某人的话时，你必须使用单引号。

在这个例子中，单引号不需要转义。这是因为我们*以*双引号*开始*了 `print()` 函数。只有当我们以单引号开始时，才需要担心转义另一个不打算结束函数的单引号。

## 处理字符串与变量

与数字一样，字符串也可以存储在变量中。其方法与存储数字类似，只是略有不同：

```python
name = "Grillmaster"
print(name)
```

我们首先创建了一个名为“name”的变量，然后向其中添加了一些文本。请注意，与处理数字不同，我们使用引号将值括了起来。这表示我们正在向变量中添加一个字符串。接下来，我们使用 `print()` 函数将变量打印到用户屏幕上。

有趣的地方来了。创建一个新文件，尝试运行以下代码：

```python
age = "42"
graduation = 27
print(age + graduation)
```

如果你尝试运行这段代码，将会收到一条错误信息。为什么？原因很简单：当我们声明名为“age”的变量时，我们为其赋值为“42”。然而，由于我们将该值用引号括了起来，Python 将数据解释为字符串数据类型。而“graduation”变量则被赋值为数字数据类型。当我们尝试对这两个变量进行数学运算时，操作会失败，因为你不能对字符串执行数学运算。

有趣的是，你*可以*对字符串使用某些数学运算符。在 Python 以及其他语言中，有一种称为*拼接*的概念。拼接是指将一个字符串添加到另一个字符串，或将它们连接在一起。我们使用加法（`+`）运算符（在用于字符串时也称为*连接运算符*）来实现这一点。代码如下：

```python
print("Wonder" + "Boy")
```

当你测试这段代码时，结果将是：

*   *WonderBoy*

如果你对两个包含字符串的变量使用 `+` 运算符，也会发生同样的情况：

```python
firstName = "Wonder"
lastName = "Boy"
print(firstName + lastName)
```

结果呢？

*   *WonderBoy*

重要提示：如果你想将两个字符串相加，可能需要考虑在它们之间添加一个空格。这可以通过简单地在要连接的第一个字符串末尾添加一个空格来实现：

```python
print("Wonder " + "Boy")
```

或者在要连接的第二个字符串前添加一个空格：

```python
print("Wonder" + " Boy")
```

当然，你也可以插入一个包含空格的第三个字符串：

```python
print("Wonder" + " " + "Boy")
```

这样做是可行的，因为在 Python 看来，即使是空格也被视为一个字符串或字符。

另一个可以对字符串使用的数学运算符是乘法（`*`）运算符——在处理文本时，它也被称为*字符串复制运算符*。尝试在 Python Shell 中输入以下代码：

```python
print("WonderBoy" * 20)
```

结果如图 3-2 所示：

![](img/468718_2_En_3_Fig2_HTML.png)

一组文本展示了字符串复制。

图 3-2

字符串复制的示例结果

如果你创建一个包含此代码的文件，对包含字符串的变量执行字符串重复操作，你会得到类似的结果，如图 3-3 所示：

![](img/468718_2_En_3_Fig3_HTML.png)

5 行文本。它展示了字符串复制。

图 3-3

对变量执行字符串复制

```python
sidekick="WonderBoy"
print("You ruined the Grill Master's barbeque!")
print("The crowd is chanting your name!")
print(sidekick *20)
```

## 更长的字符串

如果字符串仅限于单个字符或单个单词，那么它们的功能就不会很强大。如前所述，字符串可以由整个句子组成，我们声明它们的方式与声明单个单词的变量相同：

```python
joke = "Why did Spiderman get in trouble with Aunt May?"
punchline = "He was spending too much time on the web."
print(joke)
print(punchline)
```

## 多行字符串

有时，你可能希望以特定方式打印文本，或者像诗歌或歌词那样组织文本。在这种情况下，你可以创建一个多行字符串。要做到这一点，你只需要使用三个双引号（`"""`）或三个单引号（`'''`）。以下是一个代码示例。你可以随意创建一个新文件并亲自测试。你应该会看到与图 3-4 中展示的相同结果：

![](img/468718_2_En_3_Fig4_HTML.png)

5 行文本。它展示了字符串复制。

图 3-4

创建多行字符串打印语句

```python
print("""My name is Grill Master
and I have an appetite
For destruction
That is well done!""")
```

使用三个单引号也可以达到同样的效果：

```python
print('''My name is Grill Master
and I have an appetite
For destruction
That is well done!''')
```

## 格式化字符串

虽然使用多行字符串可以帮助你格式化文本和字符串，但还有其他——可以说更好的——方法可供使用。也许你想邀请一位心仪的姑娘或小伙参加“助手赞赏舞会”，并递上一份精美的邀请函；或者你正忙于为新主题曲创作歌词。无论哪种情况，如果没有合适的*字符串格式化工具*，你的文字都会显得平淡乏味、毫无新意。

而平淡乏味恰恰是英雄最不该有的特质。

之前我们讨论过*转义字符*（`\`）。我们学会了如何使用它让 Python 将撇号视为普通字符，而不是 `print()` 函数的结束标志。实际上，有几种不同的转义字符，每种都能以特定方式格式化文本。它们如下所示：

*   `\` 允许你在多行字符串中创建新行

*   `\\` 用于格式化反斜杠

*   `\n` 创建换行

*   `\t` 创建制表符或缩进

*   `\'` 或 `\"` 用于单引号或双引号

为了更好地理解表格中列出的转义字符的用法，让我们先看看“`\n`”或换行转义符。这个转义字符允许我们在文本中插入它时创建一个新行。

创建一个新的 Python 文件，并将其命名为 `WonderBoyTheme.py`。将以下代码输入到文件中：

```python
print("My name is\nWonder Boy\nAnd it is a wonder\nThat I can fit in these tights!")
```

乍一看，这段代码显得非常杂乱和令人困惑。然而，当我们运行程序时，就能清楚地看到 `\n` 是如何工作的（图 3-5）。

![](img/468718_2_En_3_Fig5_HTML.png)

5 行文本。它展示了单个 print 函数的结果。

图 3-5

在单个 `print()` 函数中格式化字符串

通常，当我们看到这行代码时，会期望 `print()` 函数内的所有内容都打印在一行上。然而，每次 Python 遇到 `\n` 时，它都会强制换行，并将我们的文本格式化为显示在单独的行上。

`\t` 转义符的工作方式类似，但它不会创建新行；而是在文本中创建一个缩进或制表符。让我们在 `WonderBoyTheme.py` 文件中添加一些文本：

```python
print("My name is\nWonder Boy\nAnd it is a wonder\nThat I can fit in these tights!")
print("There trunks are \ttight")
print("tight \ttight \ttight \tso very tight!")
```

如果你运行这段代码，它将返回如图 3-6 所示的结果。

![](img/468718_2_En_3_Fig6_HTML.png)

7 行文本。它展示了转义字符的一个示例。

图 3-6

使用转义字符的更多示例

蜘蛛侠*多希望*自己也能有这样一首主题曲啊！

注意示例图中“tight tight tight so very tight”这些词是如何全部用制表符空格缩进的？这全都归功于 `\t`。

最后，让我们重新审视 `\"` 和 `\'` 转义字符。如前所述，有时你可能希望将引号用作实际打印到屏幕上的文本的一部分，这会导致一个问题，因为 Python 无法区分你*意图*将引号用于何种目的——*除非你告诉它*。

为了让 Python 知道你想在语法意义上使用引号，而不是在编程意义上，你只需对它们进行转义。让我们在 `WonderBoyTheme.py` 文件中添加更多文本。确保你的代码与我的匹配：

```
print("My name is\nWonder Boy\nAnd it is a wonder\nThat I can fit in these tights!")
print("There trunks are \ttight")
print("tight \ttight \ttight \tso very tight!")
print("\n")
print("And when the people see me they all shout and agree:")
print("\"Boy, those tights are too tight for he!\"")
```

运行这个程序，查看结果，如图 3-7 所示。

![](img/468718_2_En_3_Fig7_HTML.jpg)

9 行文本。它展示了转义反斜杠 t 函数的程序结果。

图 3-7

使用转义符 `\t` 创建制表符缩进

请特别注意代码的这一部分：

```
print("\"Boy, those tights are too tight for he!\"")
```

第一个双引号（"）告诉 Python，其后所有内容都将打印到屏幕上。然后，Python 遇到反斜杠（\），并知道将其后的字符视为普通文本。接着，Python 遇到另一个反斜杠（\），并再次将其后的字符视为普通文本。最后，它遇到最后一个双引号，由于前面没有转义字符或反斜杠，Python 知道你的意图是让它表示要打印的文本的结束。

请注意，如果我们将所有双引号替换为单引号（'），这段代码的工作方式将完全相同。

### 为你的武器库添置新装备：列表

让我们面对现实吧——打击犯罪可不是件轻松的活儿。一位超级英雄（或者助手……新手，咱们先别急！）有时需要依赖的不仅仅是勇气、主题曲和与生俱来的超能力。每一位名副其实的英雄，都拥有某种超级武器或小工具，在万不得已时可以依靠。为此，我们需要开始为你那“无用腰带”（类似于蝙蝠侠的多功能腰带，只不过，嗯，你那条是在跳蚤市场买的）配备更多工具。

我们的首批小工具之一就是*列表*。就像变量是一种数据结构一样，列表也是如此。然而，与变量不同的是，列表可以包含多条数据。如果说变量可以看作是一个标签或一个盒子，那么列表则更像是一个装满许多盒子的壁橱。

我们可以用与变量相同的数据类型来填充列表，包括字符串、数字、整数、浮点数等等。要为列表赋值，我们需要将值放在两个`方括号 [ ]`之间，并用逗号`(,)`将它们分隔开。

让我们创建一个列表：

```
superPowers = ['flight', 'cool cape', '20/20 vision', 'Coding Skillz']
```

在这段代码中，我们创建了一个名为 `superPowers` 的列表，并为其分配了四条独立的信息——在本例中，是字符串值：flight、cool cape、20/20 vision 和 Coding Skillz。

如果我们想打印这个列表，只需使用我们方便的 `print( )` 函数：

```
print(superPowers)
```

当我们打印这个列表时，会发生一件有趣的事情——它并没有像我们预期的那样只打印列表的内容，而是打印了整个结构（见图 3-8）：

![](img/468718_2_En_3_Fig8_HTML.png)

2 行文本。文本内容如下：Flight。Cool cape。20 by 20 vision。Coding skill。

图 3-8

打印列表

请记住，列表是一组单独存储的项目。列表中的每个项目都对应一个所谓的*索引号*。所有列表都从索引号 0 开始，然后按顺序递增。因此，在我们的列表中，“flight”位于索引 0，“cool cape”位于索引 1，“20/20 vision”位于索引 2，以此类推。

例如，如果我们只想打印索引号为 3 的项目，可以这样做：

```
superPowers = ['flight', 'cool cape', '20/20 vision', 'Coding Skillz']
print(superPowers[3])
```

这将在屏幕上打印出 *Coding Skillz*，因为它位于我们列表的第三个位置（记住，列表从位置 0 开始）。为了更好地理解，让我们逐个打印列表中的每个项目：

```
superPowers = ['flight', 'cool cape', '20/20 vision', 'Coding Skillz']
print(superPowers[0])
print(superPowers[1])
print(superPowers[2])
print(superPowers[3])
```

图 3-9 显示了结果。

![](img/468718_2_En_3_Fig9_HTML.png)

5 行文本。文本内容如下：Flight。Cool cape。20 by 20 vision。Coding skills。

图 3-9

打印列表中的值

或者，你也可以将 `print( )` 函数写在一行，像这样：

```
superPowers = ['flight', 'cool cape', '20/20 vision', 'Coding Skillz']
print(superPowers[0], superPowers[1], superPowers[2],superPowers[3])
```

并且达到同样的效果。

让我们创建一个文件并将其命名为 `ListExample.py`。将以下代码添加到文件中，然后运行程序（结果如图 3-10 所示）：

![](img/468718_2_En_3_Fig10_HTML.png)

5 行文本。它展示了打印列表中值的另一种方法。

图 3-10

打印列表中值的另一种方法

```
superPowers = ['flight', 'cool cape', '20/20 vision', 'Coding Skillz']
print(superPowers[0], "is located at Index 0")
print(superPowers[1], "is located at Index 1")
print(superPowers[2], "is located at Index 2")
print(superPowers[3], "is located at Index 3")
```

在这个例子中，我们在 `print( )` 函数的末尾追加或添加了一些文本。请注意，我们用逗号分隔第一个打印参数，然后定义 `print( )` 函数的第二部分。如果我们想在列表中的值之前打印一些文本，也可以使用这种方法：

```
print("The item located at index 0 is", superPowers[0])
```

这将输出：*The item located at index 0 is flight*。

最后，有一种更简单、更高效的方法可以打印出列表中的所有项目。让我们再创建一个文件，命名为 `PowersWeaknesses.py`。将以下代码添加到其中：

```
superPowers = ['flight', 'cool cape', '20/20 vision', 'Coding Skillz']
superWeaknesses = ['bologna', 'lactose intolerance', 'social settings', 'tight trunks']
print("Behold our fledgling hero/sidekick, \"Wonder Boy!")
print("His super powers include:", *superPowers)
print("And his weaknesses are:", *superWeaknesses)
```

在列表名称前加上 `*` 符号，是告诉 Python 使用整个列表。例如，如果你输入：`print(*superPowers)`，程序将打印出 `superPowers` 列表中的每一个项目。我们之前代码的结果如图 3-11 所示。

![](img/468718_2_En_3_Fig11_HTML.png)

4 行文本。它列出了给定项目的全部内容。

图 3-11

打印列表的全部内容

### 修改列表

列表和变量一样，是可以改变的。我们可以向其中添加内容、删除内容、重新排列等等。例如，在我们的 `PowersandWeaknesses.py` 文件中，有一个超级弱点的列表，其中之一就是可怕的“乳糖不耐受”（无法食用乳制品或冰淇淋——哦，不！）。幸运的是，有一种方法可以消除这个特定的弱点：有一种药物可以帮助你消化牛奶中的酶。所以现在你可以再次尽情享用冰淇淋棒了——万岁！

掌握了这个知识后，我们可能想从 `superWeaknesses` 列表中删除那个特定的弱点。要实现这一点，我们可以使用 `del` 语句。

```python
superWeaknesses = ['bologna', 'lactose intolerance', 'social settings', 'tight trunks']
del superWeaknesses[1]
print(*superWeaknesses)
```

这将删除索引为 1 的项目——在我们的例子中，就是“lactose intolerance”。当我们打印出 `superWeaknesses` 的内容时，现在会看到 `bologna`、`social settings` 和 `tight trunks`。

我们也可以使用 `remove` 方法从列表中删除一个值。我们不需要告诉 Python 项目的位置，只需提供它的值即可：

```python
superWeaknesses = ['bologna', 'lactose intolerance', 'social settings', 'tight trunks']
superWeaknesses.remove('lactose intolerance')
```

这会得到与使用 `del` 语句相同的结果。

除了从列表中删除项目，我们还可以添加它们。有几种方法可以做到这一点。第一种是使用 `append` 语句。这个方法会将项目追加（或添加）到列表的末尾：

```python
superWeaknesses = ['bologna', 'lactose intolerance', 'social settings', 'tight trunks']
del superWeaknesses[1]
superWeaknesses.append('Taco Meat')
print(*superWeaknesses)
```

在这个例子中，我们首先创建了 `superWeaknesses` 列表，然后像之前一样使用 `del` 语句删除位置 1 的项目（记住列表从位置或索引 0 开始）。然后我们发现了一个新的敌人——会导致胃痉挛的“Taco Meat”——于是我们使用 `append` 语句将其添加到列表中。当我们打印结果时，会得到：

`bologna social settings tight trunks Taco Meat`

此外，我们还可以使用 `insert` 方法向列表中插入一个项目。`insert` 方法的工作方式与 `append` 略有不同。它允许我们将项目添加到列表中的任意位置，而 `append` 只能将其放在最末尾。以下是它的使用示例：

```python
superWeaknesses = ['bologna', 'lactose intolerance', 'social settings', 'tight trunks']
del superWeaknesses[1]
superWeaknesses.insert(1,'Taco Meat')
print(*superWeaknesses)
```

`insert` 方法使用两个参数。第一个参数告诉 Python 将你要添加的项目放在列表中的哪个位置——也就是你希望它所在的索引位置。第二个参数告诉 Python 你要向列表中添加什么值。运行上述代码会打印出：

`bologna Taco Meat social settings tight trunks`

### 其他列表方法

总共有十一个——数一数，11 个——列表方法。每个方法都允许你对存储在列表中的数据执行一些神奇的操作。虽然我们已经介绍了其中不少方法，但限于篇幅，本章无法涵盖所有方法。不过，下面你可以看到一个表格，列出了不同的列表方法及其用途。请随意将它们作为练习自己尝试一下。

*   `list.pop()`：`pop` 方法允许你从列表中返回（或打印）一个值，然后将其移除。这可以让你确认你正在删除正确的项目。示例：

    ```python
    print(superWeaknesses.pop(1))
    print(*superWeaknesses)
    ```

*   `list.reverse()`：可以对列表中的项目进行排序。一种方法是使用 `reverse` 方法。这会改变项目的顺序，将第一个项目移到末尾，最后一个项目移到开头，以此类推，本质上颠倒了它们的顺序。示例：

    ```python
    superWeaknesses.reverse()
    print(*superWeaknesses)
    ```

*   `list.sort`：另一种改变项目顺序的方法是使用 `sort` 方法。这个方法会简单地将列表中的项目按字母顺序排序。示例：

    ```python
    superWeaknesses.sort()
    print(*superWeaknesses)
    ```

*   `list.count()`：此方法用于计算给定值在列表中出现的次数。例如，你可能想知道有多少个助手对“Taco Meat”有弱点。我们可以使用 `count` 来找出答案。示例：

    ```python
    print(superWeaknesses.count('Taco Meat'))
    ```

    这将返回“Taco Meat”在我们的列表中出现的次数。在这个例子中，只有一次。

*   `list.extend()`：这个方法的用法非常直接。它用于将一个列表合并到另一个列表中。例如，如果你有一个名为 `moreSuperWeaknesses` 的表格，列出了更多可以击败我们英雄的东西，你可以将它与我们旧的列表 `superWeaknesses` 合并。这样你就只需要处理一个列表了。示例：

    ```python
    superWeaknesses.extend(moreSuperWeaknesses)
    ```

*   `list.copy()`：有时你可能想复制一个列表并保留一个副本。也许是为了测试目的，或者如果你有名称相似的数据，编辑文本比重新编写更快。无论出于何种原因，你都可以使用 `copy` 方法来复制一个列表。示例：

    ```python
    superWeaknesses2 = superWeaknesses.copy()
    ```

    注意：`list.copy` 仅在 Python 3.3 及更高版本中可用。使用较早版本的 Python 会导致 `AttributeError`。

*   `list.index()`：我们经常需要知道列表中某个特定项目的位置，以便在需要时调用它。你可以使用 `index` 方法来查找一个值在列表中的位置，而无需回头查看你的代码。示例：

    ```python
    print(superWeaknesses.index('Taco Meat'))
    ```

    这将返回数字 3，因为“Taco Meat”在我们的列表中位于位置 3。（注意：如果你一直在尝试这些方法——特别是排序方法——“Taco Meat”在你那里可能位于不同的位置。）

*   `list.clear()`：我们要介绍的最后一个方法是 `clear` 方法。我们把它留到最后，因为如果你练习使用它，它就会像听起来那样：清除列表中的所有数据。有时可能需要擦除列表中的所有数据——这就是这个方法的用途。示例：

    ```python
    superWeaknesses.clear()
    ```

### 本集内容提要！

在这一激动人心的剧集中，我们覆盖了大量内容。现在，你的能力正在——恕我直言——突飞猛进！很快你就能开着自己的超级英雄座驾——也许是“神奇快艇”，或者更好的是，“神奇战车”——驰骋四方了！

当然，前提是你已经拿到了“学习许可证”。如果没有，那你就只能回到“神奇自行车”或“神奇溜冰鞋”上去了。

让我们回顾一下本章所学的内容，好吗？

*   注释允许我们为代码添加文档，以便将来参考——无论是我们自己还是其他程序员。

*   我们通过使用井号 `#` 加一个空格来创建注释。在此之后的任何文本都会被 Python 忽略。

*   如果觉得某行代码需要进一步说明，我们可以在该行代码后面留下行内注释。请谨慎使用。

*   注释掉代码有助于我们在不删除现有代码的情况下定位错误。一旦我们确定某段代码不是问题所在，只需取消注释即可。

*   转义字符允许你打印通常不被视为文本的特殊字符。它们还允许你格式化字符串。

*   转义字符包括 `\t`、`\n`、`\'`、`\"` 和 `\\`。

*   字符串是一种数据类型，可以由字母、数字或符号组成。

*   你可以使用 `+` 符号将一个或多个字符串连接在一起——这称为拼接。

*   你可以使用 `*` 符号复制字符串——创建它们的多个副本。

*   列表是存储单元，就像一个装满盒子的壁橱；与变量只能存储一个项目不同，你可以在列表中存储多个项目。你可以这样定义它们：`superPowers = ['flight', '20/20 vision']` 等等。

*   列表包含带有索引的项目（数据片段）。项目从索引 0 开始，依次排列。

*   你可以通过多种方式打印列表，包括 `print(superPowers[1])`（用于打印单个值），或者如果你想打印整个列表，可以使用 `print(*superPowers)`。

*   `del` 语句允许你从列表中删除一个项目。

*   有 11 种列表方法，包括 `insert()`、`append()`、`pop()`、`reverse()`、`sort()`、`count()`、`extend()`、`copy()`、`index()`、`clear()` 和 `remove()`。