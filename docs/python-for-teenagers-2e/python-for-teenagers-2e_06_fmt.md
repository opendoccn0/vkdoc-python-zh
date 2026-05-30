# 6. 运用所学

到目前为止，你已经取得了长足的进步。当你犯下不幸的错误，试图去抓一位放射性程序员的微波炉披萨饼时，你被他咬了。从那时起，你的能力开始绽放，你证明了自己是一个称职的助手。但现在，是时候真正考验你的知识和你的“精英程序员”技能了。你准备好迎接挑战了吗？

在本章中，我们将回顾你到目前为止学到的所有知识，并将其用于创建你自己的完整程序。此外，你还将学到一些新的技巧，到本章结束时，你将从一个忠实的助手毕业，晋升为真正的英雄。

你仍然是“神奇男孩”，但至少你不再需要给“神奇老爸”擦鞋了！

## 创建你的第一个真正程序

在我们开始创建第一个功能完整的应用程序（我们将它命名为“超级英雄生成器 3000”）之前，我们必须首先明确我们到底希望这个程序做什么。基本概念很简单：我们想要一个能为我们随机生成一个超级英雄角色的应用——没什么大不了的，对吧？

这是一个开始，但显然，我们需要比这更多的细节。例如，什么构成了一个英雄？他们有属性吗？有超能力吗？名字呢？所有这些问题的答案都是：是的。

作为优秀、英勇的程序员，我们总是希望对我们创建的任何程序进行规划。我们需要知道程序的目的、它将如何运行，以及任何有助于我们在编码和构建过程中保持正轨的细节。

例如，我们知道在这个程序中，我们需要以下内容：

*   超级英雄的名（随机生成）

*   超级英雄的姓（随机生成）

*   将超级英雄的名和姓连接成一个字符串的代码

*   在给定范围内随机生成一组统计数据（STATS）的代码

*   一个随机能力生成器

此外，我们将需要变量来保存我们所有的统计数据；我们的名、姓和组合后的名字；以及我们的超能力。我们还需要一个数据结构——在本例中是`列表`——来保存我们的名字和超能力的值，我们将从中随机选择名字/能力赋予我们的英雄。

听起来复杂吗？别担心——并不复杂。我们将一步一步地讲解程序的每个部分，并对我们已经涵盖的所有内容进行复习。话不多说，让我们戴上斗篷和面具，开始“超级英雄生成器 3000”的第一部分吧！

### 导入模块

首先，我们的程序将依赖于两个*模块*——预先编写好的代码片段，旨在执行常见任务，我们可以使用它们来节省时间并减少人为错误。第一个是`random`，我们已经使用过它了。为了唤起你的记忆，`random`可用于随机生成数字。它还可以让你从列表中随机选择一个值（或多个值）——以及其他功能。我们在程序中同时使用了它的这两种用途。

我们导入的第二个模块叫做`time`，这是我们到目前为止还没有涉及过的。它的主要功能之一是允许我们在程序执行中创建一个“暂停”。你可能有很多理由想要延迟执行某部分代码。就我们的目的而言，我们使用`time`来制造悬念，让程序看起来像是在计算某些复杂的东西。

让我们创建一个名为`SuperheroGenerator3000.py`的新文件，并向其中添加以下代码：

```
# 导入 random 模块，用于后续随机化数字和字符串
import random
# 导入 time 模块，用于创建延迟
import time
```

### 创建变量

如前所述，本程序将依赖相当多的变量和列表来存储数据。为了保存 STATS（即统计数据），我们将使用变量来满足存储需求。现在，你应该已经熟悉了变量的用法及其定义方式。话不多说，让我们将以下代码添加到 `SuperheroGenerator3000.py` 文件中，紧接在导入 `time` 和 `random` 模块的代码下方：

```
brains = 0
braun = 0
stamina = 0
wisdom = 0
power = 0
constitution = 0
dexterity = 0
speed = 0
answer = ' '
```

第一组变量将用于保存角色的各项属性，例如智力、力量等。请注意，所有初始值都设置为 `0`。在后续的应用程序中，我们将使用 `random` 来改变这些值。不过，目前我们必须为它们赋一个值，所以就用 `0` 吧！

你可能会注意到，在属性组之外还有一个名为 `answer` 的变量。程序运行后，它会向用户提问以决定是否继续——我们将使用字符串变量 `answer` 来存储用户的回答。目前，我们将其赋值为空；用户的输入将在后续填充它。

### 定义列表

列表用于存储多个数据。`SuperheroGenerator3000.py` 应用依赖于三个列表：一个用于存储可能的超能力列表——命名为 `superPowers`——另外两个则用于存储可能的姓氏和名字列表。

在程序的后续部分，我们将使用 `random` 从这些列表中随机选取值，为我们的英雄赋予名字和超能力。现在，我们需要先创建列表并为其赋予一些值。

目前，请使用我提供的值。不过，在你多次测试程序后，可以随意向这些列表中添加你自己古怪的名字组合和超能力——发挥创意，享受乐趣！

以下是列表的代码——请将其添加到文件中变量列表的下方：

```
# 创建可能的超能力列表
superPowers = ['飞行', '超级力量', '心灵感应', '超级速度', '能吃很多热狗', '擅长跳绳']
# 创建可能的姓氏和名字列表
superFirstName = ['神奇', '什么', '狂犬', '不可思议', '惊人', '不错', '绝妙', '中上', '那家伙', '不太可能']
superLastName = ['男孩', '男人', '野狗', '猛男', '女孩', '女人', '家伙', '英雄', '马克斯', '梦想', '猛男', '种马']
```

现在我们已经准备好了数据结构，接下来可以进入代码的下一部分了。

### 介绍文本与接收用户输入

代码的下一部分旨在向用户打招呼并接收一些输入。正如我们在第 5 章中学到的，我们可以通过 `input()` 函数接收用户输入。请将以下代码添加到你的文件中，紧接在新创建的列表下方：

```
# 介绍文本
print("你准备好用超级英雄生成器 3000 创建一位超级英雄了吗？")
# 向用户提问并提示他们输入答案
# input() 会“监听”他们在键盘上输入的内容
# 然后我们使用 upper() 将用户的回答转换为大写字母
print("输入 Y/N:")
answer = input()
answer = answer.upper()
```

为了方便起见，在接收用户输入后，我们将他们的 `answer` 转换为大写字母。为什么要这样做？为了避免在检查用户回答时，需要同时检查大小写组合。如果我们不将文本转换为大写，就必须检查“yes”、“Yes”、“yEs”、“yeS”等各种情况。将字符串转换后，只需检查简单的“YES”（或本例中的“Y”）要容易得多——也更高效。

我们通过一个 `while` 循环来检查用户的回答，该循环在 `answer` 的值 *不等于* “YES” 时重复执行。一旦条件满足，循环退出，程序继续运行，真正的乐趣就开始了！

请将 `while` 循环添加到你的代码中，紧接在介绍文本和 `input()` 部分的下方：

```
# While 循环用于检查答案是否为 "Y"
# 当 answer 的值不等于 "Y" 时，此循环会持续执行
# 只有当用户输入 "Y" 时，循环才会退出，程序继续运行
while answer != "Y":
    print("抱歉，你必须选择 Y 才能继续！")
    print("选择 Y/N:")
    answer = input()
    answer = answer.upper()
print("太好了，让我们开始吧！")
```

### 制造悬念！

就像在真实写作中一样，有时在计算机编程中，我们也想增加悬念或戏剧性地暂停，让用户觉得有什么很酷的事情正在发生。或者，我们可能希望间歇性地暂停程序，给用户留出时间阅读屏幕上的文本，而不是让文本滚动得太快。

无论哪种情况，我们都可以通过使用一个你尚未学过的新模块来实现这种戏剧效果：`time()`。

虽然我们会在代码中使用 `time()`，但暂时不会全面介绍这个函数——目前我们只想利用这个便捷新工具的一个方面，即它的 `sleep` 函数。

与其他方法一样，`time.time()` 函数接受参数——六个常用参数以及其他一些不太常用的参数。`sleep` 会在程序中创建一个以秒为单位的暂停，用法如下：

```
time.sleep(3)
```

括号中的数字是你希望暂停的秒数。我们可以直接这样写就完事了，但——如前所述——我们想要一些戏剧性的效果！因此，我们不单独使用 `time.sleep()`，而是希望在用户屏幕上打印一些省略号（...）来模拟等待时间。这样看起来更酷！

为此，我们将把 `time()` 函数放在一个重复三次的 `for` 循环中。每次循环时，程序都会向用户屏幕打印内容。

请将以下代码添加到你的 `.py` 文件中：

```
print("正在随机化名字...")
# 使用 time() 函数制造悬念
for i in range(3):
    print("...........")
    time.sleep(3)
print("（我打赌你受不了这种悬念！）")
print("")
```

理论上，如果此时运行我们的程序，屏幕上会看到以下输出：

```
你准备好用超级英雄生成器 3000 创建一位超级英雄了吗？
输入 Y/N:
y
太好了，让我们开始吧！
正在随机化名字...
...........
...........
...........
（我打赌你受不了这种悬念！）
```

当 `time()` 函数生效时，每一行“.........”都需要恰好三秒钟才能打印出来，从而营造出我们的“戏剧性暂停”。

现在，我们已经有了介绍文本，了解了如何在程序中暂停或制造停顿，并且已经准备好了初始变量/列表——以及导入的模块——是时候进入应用程序的核心部分了！

在下一部分中，我们将创建代码中用于随机化生成超级英雄各个不同部分的部分。为此，我们将依赖老牌的 `random()` 模块。

### 随机生成超级英雄名字

每位超级英雄都需要具备以下五样东西：

*   酷炫的服装

*   超能力

*   一份不起眼的收入来源，让他们永远不用去上班

*   纸巾，用来擦去独自吃微波炉晚餐时流下的眼泪（超级英雄可没时间约会！）

*   当然，还有一个响亮的名字

`SuperheroGenerator3000` 代码的下一步是编写名字生成部分。你可能还记得，我们之前创建了两个列表，分别存放超级英雄的名和姓。提醒一下，这两个列表如下：

```
superFirstName = ['Wonder','Whatta','Rabid','Incredible', 'Astonishing', 'Decent', 'Stupendous', 'Above-average', 'That Guy', 'Improbably']
superLastName = ['Boy', 'Man', 'Dingo', 'Beefcake', 'Girl', 'Woman', 'Guy', 'Hero', 'Max', 'Dream', 'Macho Man','Stallion']
```

我们名字生成代码的思路是：从这两个列表中各取一个名字，然后将它们组合成一个完整的英雄名字。实现这一目标的方法有很多，但我们的目的是随机选择这两个值——这样每次运行程序时，都会生成一个独一无二的名字组合。

在深入探讨之前，我们先来看看实现这一效果的代码。将以下代码添加到你的 `SuperheroGenerator3000.py` 文件中，放在 `time()` 代码的正下方：

```
# 随机生成超级英雄名字
# 方法是从两个名字列表中各选一个名字
# 并将其添加到变量 superName 中
superName = random.choice(superFirstName)+ " " +random.choice(superLastName)
print("你的超级英雄名字是：")
print(superName)
```

这段代码很容易理解。我们首先创建一个名为 `superName` 的变量，它的作用是存放英雄组合后的名和姓（这些名字来自 `superFirstName` 和 `superLastName` 这两个列表）。

接下来，我们使用 `random()`——具体来说是 `random.choice`——从 `superFirstName` 列表和 `superLastName` 列表中各随机选择一个值。

代码行中这部分：

```
+ " " +
```

可能看起来令人困惑，但它的目的很简单。在这里，`+` 符号用于*拼接*——或者说连接——我们的两个字符串。因为我们希望在名和姓之间有一个空格，所以还需要通过添加 `" "` 来添加（或者说拼接）一个空格。否则，我们本可以直接写成 `random.choice(superFirstName) + random.choice(superLastName)`。

最后，我们通过使用 `print(superName)` 打印出新创建的 `superName` 变量的值，来完成程序的这一部分。

现在，如果我们运行程序，结果会像这样：

```
你准备好用超级英雄生成器 3000 创建一位超级英雄了吗？
请输入 Y/N：
y
太好了，我们开始吧！
正在随机生成名字...
...........
...........
...........
（我猜你等不及了吧！）
你的超级英雄名字是：
Improbably Max
```

或者

```
你准备好用超级英雄生成器 3000 创建一位超级英雄了吗？
请输入 Y/N：
y
太好了，我们开始吧！
正在随机生成名字...
...........
...........
...........
（我猜你等不及了吧！）
你的超级英雄名字是：
Stupendous Hero
```

注意

由于这些值是随机生成的，你的超级英雄名字很可能与我提供的示例不同。

### 快速检查

在继续之前，让我们检查一下你的代码是否与我在这个阶段的代码一致。如果你一直跟着做，并且代码顺序正确，你的程序应该如下所示。如果不是，也没关系——只需修改你的代码以匹配我的代码，然后重新阅读相关部分，找出问题所在！

你的代码目前应该如下所示：

```
# 导入 random 模块，用于后续随机生成数字和字符串
import random
# 导入 time 模块，用于创建延迟
import time
# 创建（或初始化）用于保存角色属性的变量
brains = 0
braun = 0
stamina = 0
wisdom = 0
power = 0
constitution = 0
dexterity = 0
speed = 0
answer = ''
# 创建可能的超能力列表
superPowers = ['飞行', '超级力量', '心灵感应', '超级速度',
'能吃很多热狗', '擅长跳绳']
# 创建可能的名和姓列表
superFirstName = ['Wonder','Whatta','Rabid','Incredible', 'Astonishing', 'Decent', 'Stupendous', 'Above-average', 'That Guy', 'Improbably']
superLastName = ['Boy', 'Man', 'Dingo', 'Beefcake', 'Girl', 'Woman', 'Guy', 'Hero', 'Max', 'Dream', 'Macho Man','Stallion']
# 介绍文本
print("你准备好用超级英雄生成器 3000 创建一位超级英雄了吗？")
# 向用户提问并提示他们回答
# input() 会“监听”他们在键盘上输入的内容
# 然后我们使用 upper() 将用户的回答转换为大写字母
print("请输入 Y/N：")
answer = input()
answer = (answer.upper())
# While 循环用于检查答案是否为 "Y"
# 只要 answer 的值不是 "Y"，这个循环就会继续
# 只有当用户输入 "Y" 时，循环才会退出，程序继续执行
while answer != "Y":
print("抱歉，你必须选择 Y 才能继续！")
print("请选择 Y/N：")
answer = input()
answer = answer.upper()
print("太好了，我们开始吧！")
print("正在随机生成名字...")
# 使用 time() 函数制造悬念
for i in range(3):
print("...........")
time.sleep(3)
print("（我猜你等不及了吧！）")
print("")
# 随机生成超级英雄名字
# 方法是从两个名字列表中各选一个名字
# 并将其添加到变量 superName 中
superName = random.choice(superFirstName)+ " " +random.choice(superLastName)
print("你的超级英雄名字是：")
print(superName)
```

### 随机生成超能力

现在到了最有趣的部分——随机生成我们英雄的超能力！毕竟，如果他不能从鼻子里射出激光束，或者不到一天就能长出浓密的胡子，那他还算什么超级英雄呢，对吧？

还记得我们之前创建的 `superFirstName` 和 `superLastName` 列表吗？同样，我们已经创建了一个名为 `superPowers` 的列表来存放超能力。我们将从这个列表中为我们的超级英雄选择他拥有的能力。

注意

在完成整个程序并多次测试后，你可以随意向 `superPowers` 列表中添加自己组合的超能力——尽情发挥，越有创意越好！

将以下代码添加到你的 `SuperheroGenerator3000.py` 文件中，直接放在随机生成英雄名字的那部分代码下方：

```
print("")
print("Now it's time to see what super power you have!)")
print("(generating super hero power...)")
# 再次制造戏剧效果
for i in range(2):
    print("...........")
    time.sleep(3)
print("(nah...you wouldn't like THAT one...)")
for i in range(2):
    print("...........")
    time.sleep(3)
print("(almost there....)")
# 从 superPowers 列表中随机选择一个超能力
# 并将其赋值给变量 power
power = random.choice(superPowers)
# 打印变量 power 和一些文本
print("Your new power is:")
print(power)
print("")
```

如你所见，这段代码首先在用户屏幕上打印一些文本，告知他们英雄的超能力即将生成。之后，我们不止一次，而是两次使用`time.sleep()`来制造更多戏剧效果并减慢程序运行速度。这次，每次执行`for`循环时，我们只打印两行“`.......`”——每行持续三秒钟。

代码的下一部分

```
power = random.choice(superPowers)
```

创建了一个名为`power`的新变量，然后从`superPowers`列表中为其分配一个随机值。最后，这部分代码通过打印`power`的值来结束，这样用户就能看到选择了什么超能力。

如果此时运行程序，理论上我们会得到类似以下的结果：

```
Are you ready to create a super hero with the Super Hero Generator 3000?
Enter Y/N:
y
Great, let's get started!
Randomizing name...
...........
...........
...........
(I bet you can't stand the suspense!)
Your Super Hero Name is:
Astonishing Dingo
Now it's time to see what super power you have!)
(generating super hero power...)
...........
...........
(nah...you wouldn't like THAT one...)
...........
...........
(almost there....)
Your new power is:
Flying
```

或者

```
Are you ready to create a super hero with the Super Hero Generator 3000?
Enter Y/N:
y
Great, let's get started!
Randomizing name...
...........
...........
...........
(I bet you can't stand the suspense!)
Your Super Hero Name is:
Astonishing Stallion
Now it's time to see what super power you have!)
(generating super hero power...)
...........
...........
(nah...you wouldn't like THAT one...)
...........
...........
(almost there....)
Your new power is:
Can Eat a Lot of Hot Dogs
```

请记住，你的结果可能会有所不同，因为超能力和超级英雄名字都是随机生成的。

## 完成我们的程序

我们即将完成你的第一个完整程序！用无与伦比的斯坦·李的话来说——Excelsior（精益求精）！

我们应用程序的最后一部分将随机生成英雄的属性。你可能还记得，在代码的开头，我们创建了七个变量（`brains`, `braun`, `stamina`, `wisdom`, `constitution`, `dexterity`和`speed`），并将它们每个都赋值为`0`。

在下面的代码中，我们将为这七个代表英雄属性的变量分别分配一个 1 到 20 之间的随机整数值。我们使用`random.randint()`函数来实现这一点，该函数我们在第 2 章中讨论过。

将以下内容添加到你的`SuperheroGenerator3000.py`文件中：

```
print("Last but not least, let's generate your stats!")
print("Will you be super smart? Super strong? Super Good Looking?")
print("Time to find out!")
# 制造戏剧效果并再次减慢程序运行速度
for i in range(3):
    print("...........")
    time.sleep(3)
# 为以下每个变量随机分配一个新值
# 新值的范围是 1-20
brains = random.randint(1,20)
braun = random.randint(1,20)
stamina = random.randint(1,20)
wisdom = random.randint(1,20)
constitution = random.randint(1,20)
dexterity = random.randint(1,20)
speed = random.randint(1,20)
# 打印属性值
print("Your new stats are:")
print("")
print("Brains: ", brains)
print("Braun: ", braun)
print("Stamina: ", stamina)
print("Wisdom: ", wisdom)
print("Constitution: ", constitution)
print("Dexterity: ", dexterity)
print("Speed: ", speed)
print("")
# 打印生成的超级英雄的完整摘要
# 包括英雄的名字、超能力和属性
print("Here is a summary of your new Super Hero!")
print("Thanks for using the Super Hero Generator 3000!")
print("Tell all your friends!")
print("")
print("Character Summary:")
print("")
print("")
print("Super Hero Name: ", superName)
print("Super Power: ", power)
print("")
print("Brains: ", brains)
print("Braun: ", braun)
print("Stamina: ", stamina)
print("Wisdom: ", wisdom)
print("Constitution: ", constitution)
print("Dexterity: ", dexterity)
print("Speed: ", speed)
```

如果我们检查这段新代码中的这一部分

```
brains = random.randint(1,20)
braun = random.randint(1,20)
stamina = random.randint(1,20)
wisdom = random.randint(1,20)
constitution = random.randint(1,20)
dexterity = random.randint(1,20)
speed = random.randint(1,20)
```

我们可以看到，为变量随机分配一个整数值是多么容易。括号中的数字分别代表允许范围的最小值和最大值；这个数字将始终在 1 到 20 之间。

## SuperheroGenerator3000 代码——完成！

现在是时候为我们完成的第一个程序而自豪了！拍拍自己的肩膀，然后跑去告诉所有朋友，我是一个多么了不起的老师，这本书是自切片奶酪以来最棒的东西！开个玩笑——大块奶酪也同样美味！

我们最后需要做的是确保你的代码与本书中的代码完全一致。一旦完成，你就可以反复运行程序，更改列表中的值，并邀请你所有的朋友和老师来生成他们自己的超级英雄！

以下是`SuperheroGenerator3000.py`的完整代码——请对照你的代码，确保一致：

# 超级英雄生成器 3000

## 代码实现

```python
# 导入 random 模块，用于后续随机生成数字和字符串
import random
# 导入 time 模块，用于创建延迟效果
import time
# 创建（或初始化）用于保存角色属性的变量
brains = 0
braun = 0
stamina = 0
wisdom = 0
power = 0
constitution = 0
dexterity = 0
speed = 0
answer = ''
# 创建一个可能的超能力列表
superPowers = ['飞行', '超级力量', '心灵感应', '超级速度', '能吃很多热狗', '擅长跳绳']
# 创建可能的姓氏和名字列表
superFirstName = ['神奇', '厉害', '狂怒', '不可思议', '惊人', '像样', '绝妙', '中等偏上', '那家伙', '不可能']
superLastName = ['男孩', '男人', '丁哥', '猛男', '女孩', '女人', '家伙', '英雄', '麦克斯', '梦想', '猛男', '种马']
# 介绍性文本
print("你准备好用超级英雄生成器 3000 来创建一位超级英雄了吗？")
# 向用户提问并等待回答
# input() 会“监听”用户在键盘上输入的内容
# 然后我们使用 upper() 将用户的回答转换为大写字母
print("请输入 Y/N：")
answer = input()
answer = answer.upper()
# While 循环用于检查回答是否为 "Y"
# 只要 answer 的值不是 "Y"，循环就会继续
# 只有当用户输入 "Y" 时，循环才会退出，程序继续执行
while answer != "Y":
    print("抱歉，你必须选择 Y 才能继续！")
    print("请选择 Y/N：")
    answer = input()
    answer = answer.upper()
print("太好了，我们开始吧！")
print("正在随机生成名字...")
# 使用 time() 函数制造悬念
for i in range(3):
    print("...........")
    time.sleep(3)
print("（我打赌你等不及了！）")
print("")
# 随机生成超级英雄名字
# 方法是从两个名字列表中各选一个名字
# 并将其赋值给变量 superName
superName = random.choice(superFirstName) + " " + random.choice(superLastName)
print("你的超级英雄名字是：")
print(superName)
print("")
print("现在是时候看看你拥有什么超能力了！")
print("（正在生成超能力...）")
# 再次制造戏剧效果
for i in range(2):
    print("...........")
    time.sleep(3)
    print("（嗯...你不会喜欢那个的...）")
for i in range(2):
    print("...........")
    time.sleep(3)
print("（快好了...）")
# 从 superPowers 列表中随机选择一个超能力
# 并将其赋值给变量 power
power = random.choice(superPowers)
# 打印变量 power 和一些文本
print("你的新超能力是：")
print(power)
print("")
print("最后但同样重要的是，让我们生成你的属性！")
print("你会超级聪明吗？超级强壮吗？超级好看吗？")
print("马上揭晓！")
# 制造戏剧效果并再次减慢程序速度
for i in range(3):
    print("...........")
    time.sleep(3)
# 为以下每个变量随机赋予一个新值
# 新值的范围是 1 到 20
brains = random.randint(1,20)
braun = random.randint(1,20)
stamina = random.randint(1,20)
wisdom = random.randint(1,20)
constitution = random.randint(1,20)
dexterity = random.randint(1,20)
speed = random.randint(1,20)
# 打印属性值
print("你的新属性是：")
print("")
print("智力：", brains)
print("力量：", braun)
print("耐力：", stamina)
print("智慧：", wisdom)
print("体质：", constitution)
print("敏捷：", dexterity)
print("速度：", speed)
print("")
# 打印生成的超级英雄的完整摘要
# 包括英雄的名字、超能力和属性
print("以下是你的新超级英雄的摘要！")
print("感谢使用超级英雄生成器 3000！")
print("告诉你的所有朋友！")
print("")
print("角色摘要：")
print("")
print("")
print("超级英雄名字：", superName)
print("超能力：", power)
print("")
print("智力：", brains)
print("力量：", braun)
print("耐力：", stamina)
print("智慧：", wisdom)
print("体质：", constitution)
print("敏捷：", dexterity)
print("速度：", speed)
```

## 运行结果示例

当你运行这个程序时，应该会看到类似下面的结果，请记住超级英雄的名字、超能力和属性都会不同，因为它们都是随机生成的——我知道，我听起来像在重复说同样的话！

可能的结果：

```
Are you ready to create a super hero with the Super Hero Generator 3000?
Enter Y/N:
y
Great, let's get started!
Randomizing name...
...........
...........
...........
(I bet you can't stand the suspense!)
Your Super Hero Name is:
Wonder Man
Now it's time to see what super power you have!)
(generating super hero power...)
...........
...........
(nah...you wouldn't like THAT one...)
...........
...........
(almost there....)
Your new power is:
Good At Skipping Rope
Last but not least, let's generate your stats!
Will you be super smart? Super strong? Super Good Looking?
Time to find out!
...........
...........
...........
Your new stats are:
Brains:  8
Braun:  13
Stamina:  5
Wisdom:  15
Constitution:  20
Dexterity:  11
Speed:  9
Here is a summary of your new Super Hero!
Thanks for using the Super Hero Generator 3000!
Tell all your friends!
Character Summary:
Super Hero Name:  Wonder Man
Super Power:  Good At Skipping Rope
Brains:  8
Braun:  13
Stamina:  5
Wisdom:  15
Constitution:  20
Dexterity:  11
Speed:  9
```