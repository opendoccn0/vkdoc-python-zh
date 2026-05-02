# 9. 介绍其他数据结构

欢迎回来，初出茅庐的英雄！看起来你度过了漫长的一天，完成了作业、家务，当然还有打击犯罪。现在只剩下吃蔬菜、收拾碗碟，以及——看在上帝的份上，老兄，去刷牙！

当然，你总可以今晚飞快地刷个牙，这样或许能挤出点时间，往你那程序员大脑里再塞进一些打击犯罪的本领！我的意思是，毕竟，如果你能给自己编个应用来帮你嚼食物，谁还需要牙齿呢？

说真的，去刷牙吧……

我们现在已经读完了这本书的一半以上，你已经为良好的编程实践和实用的语言技能打下了坚实牢固的基础，这些技能将伴随你进入职场，或者独自闯荡，开发出你自己的畅销软件。

当然，总有更多东西要学。即使你读完了这本精妙的编程知识宝典，你的旅程也尚未结束。成为一名程序员就像成为一名终身学生——你总是需要磨练自己的技能，学习最新、最伟大的技术。

除了语言更新（我们提过计算机语言更新相当频繁吗？），在某个时候，你还会想要涉足其他编程语言和框架。不过，那是未来另一章的内容了。

与此同时，本章将回顾一下。我们之前讨论过数据结构，学习了如何使用变量和列表。虽然它们都是我们用来存储信息的强大工具，但它们并不是我们可用的唯一数据结构。

我们还需要讨论另外两种：*元组*和*字典*。这些将是本集的话题。我们还将学习一些用于操作这两种存储单元的函数，并将它们整合到一些新程序中。

那么，你知道该做什么——不，不是用你的 X 光视力去偷看这周数学考试的答案。

去刷牙！

然后回到这里，准备学习如何像英雄一样编程。再学一些。

## 更多数据结构

如前所述，我们已经了解了两种数据结构：列表和变量。我们知道数据结构是一个存储容器，用于保存数据或一条/多条信息。我们可以将信息存储在这些数据结构中，可以移除数据，也可以向其中添加不同的数据。我们还可以取出数据，将其用于程序的某一部分（打个比方），然后再放回去（数据实际上从未离开过容器）。

一个变量能够保存一条数据。这条数据可以是一个字母、一个数字或整数、一串字符、一个句子、一个段落等等。此外，变量也可以保存像列表这样的对象，从技术上讲，这意味着它们可以保存不止“一条”数据。而一个列表则可以保存多条信息。可以把变量想象成一个单独的文件夹，把列表想象成一个文件柜。

你可能还记得，要定义一个变量，我们使用如下代码：

```
a = "Hello"
b = 7
c = "Hello, I am being held prisoner in a variable!"
```

要定义一个列表，我们使用这种方法：

```
employees = ['Big E.', 'Bloke Hogan', 'Alfredo the Butler']
priceList = [5, 10, 20, 30, 40, 50]
```

如果我们想从变量中打印内容，我们会写类似这样的代码：

```
print(a)
print("You have this many apples: ", b)
```

你也可以使用格式化符 `%s` 作为变量的占位符。例如，假设你想写句子“You have X apples”，其中 `X` 是变量 `b` 的值。如果你输入以下代码：

```
print("You have %s apples!" , b)
```

运行时会得到如下输出：

```
You have 7 apples!
要打印一个列表，我们可以使用：
print(employees)
```

或者要打印列表中的单个元素，我们使用它的索引（记住：列表中的第一个元素位于索引 `0`）：

```
print(employees[1])
```

这会打印出：

```
Bloke Hogan
```

现在我们已经复习了变量和列表，并重新唤起了对数据结构如何运作的一些记忆，让我们继续学习关于 Python 提供的另外两种数据结构的所有知识吧。



### 什么是元组？

元组与列表和变量一样，是一种数据结构。然而，与变量和列表不同的是，元组被认为是*不可变的*。这只是一个花哨的说法，意思是你不能以常规方式更改它们的值或修改它们。

元组由有序的*元素*序列组成。这些元素（或值）定义在圆括号内，并用逗号分隔。要定义一个元组，你可以使用如下代码：

```
villains = ('Eyebrow Raiser', 'Angry Heckler', 'Not So Happy Man', 'The Heck Raiser')
```

与列表一样，我们可以使用简单的 `print()` 函数打印出元组的内容：

```
print(villains)
```

这将输出：

```
('Eyebrow Raiser', 'Angry Heckler', 'Not So Happy Man', 'The Heck Raiser')
```

同样类似于列表，元组中的元素可以通过它们的`索引`号来引用。元组中的元素从索引 0 开始。例如，如果我们想打印 `villains` 元组中的第一个元素，我们会使用：

```
print(villains[0])
```

这将给我们带来那个可怕的恶棍：

```
Eyebrow Raiser
```

如果我们想将恶棍元组用作句子的一部分，有几种方法可以做到：

```
# 定义我们的元组
villains = ('Eyebrow Raiser', 'Angry Heckler', 'Not So Happy Man', 'The Heck Raiser')
# 打印元组中的元素
print(villains)
# 打印元组中的单个元素
print(villains[0])
print(villains[1])
print(villains[2])
print(villains[3])
# 将元组元素附加到句子的方法
print("第一个恶棍是阴险的", villains[0])
print("第二个恶棍是可怕的 " + villains[1])
```

输出结果为：

```
('Eyebrow Raiser', 'Angry Heckler', 'Not So Happy Man', 'The Heck Raiser')
Eyebrow Raiser
Angry Heckler
Not So Happy Man
The Heck Raiser
第一个恶棍是阴险的 Eyebrow Raiser
第二个恶棍是可怕的 Angry Heckler
```

另一种使用元组元素的方法是*切片*（注意，我们也可以对列表进行切片）。当你对元组进行切片时，你是在挑选出你想要使用的一个值范围。其格式例如 `villains[0:3]`。如果我们运行这段代码：

```
print(villains[0:3])
```

输出将是：

```
('Eyebrow Raiser', 'Angry Heckler', 'Not So Happy Man')
```

我知道你在想什么——索引 `3` 处的元素是 `'The Heck Raiser'`，为什么没有打印出来？

答案很简单：当我们进行切片时，冒号*之前*的第一个数字告诉 Python 从哪里开始；冒号*之后*的数字告诉它在*那个*数字之前结束。

如果我们写成 `print(villains[0:4])`，那么它才会打印出所有四个元素，因为 Python 会搜索索引 `4` 处的元素——而那里没有元素——然后打印它之前的元素。

请注意，索引的起始数字不必是 0。例如，如果我们想跳过打印元组中的第一个元素，我们可以直接使用 `print(villains[1:4])`，它会从第二个元素开始打印：

```
('Angry Heckler', 'Not So Happy Man', 'The Heck Raiser')
```

我们可以对元组进行的另一个技巧是将它们相加。例如，假设你有一个包含闪闪发光的紫色披风的元组，另一个装满圆点披风的元组。也许你厌倦了有太多装满披风的衣柜，所以你想把它们合并起来。如果是这样，你总是可以将你的元组连接起来，创建一个全新的元组。考虑这个例子：

```
# 创建一个紫色披风的元组
purpleCapes = ('Purple Frilly Cape', 'Purple Short Cape', 'Purple Cape with Holes In It')
# 创建一个圆点披风的元组
polkaCapes = ('Black and White Polka Dot Cape', 'White and Beige Polka Dot Cape', 'Blue Polka Dot Cape Missing the Blue Polka Dots')
# 将我的两个披风元组连接（或相加）成一个新元组
allMyCapes = (purpleCapes + polkaCapes)
# 打印新创建元组的值
print(allMyCapes)
```

这段代码将元组 `purpleCapes` 与 `polkaCapes` 中列出的元素合并，并存储在一个名为 `allMyCapes` 的新创建元组中。如果你运行这段代码片段，你会得到：

```
('Purple Frilly Cape', 'Purple Short Cape', 'Purple Cape with Holes In It', 'Black and White Polka Dot Cape', 'White and Beige Polka Dot Cape', 'Blue Polka Dot Cape Missing the Blue Polka Dots')
```

请注意，这不会改变或影响 `purpleCapes` 或 `polkaCapes` 的值；记住——你不能更改或修改元组中的值。

除了在元组上使用 `+` 或连接运算符外，你还可以使用 `*` 或乘法运算符来重复元组中存储的值：

```
print(allMyCapes[1] * 3)
```

这会打印出 `allMyCapes` 元组中索引 `1` 处的元素三次，结果为：

```
Purple Short CapePurple Short CapePurple Short Cape
```

请注意，元组中列出的元素后面没有空格，所以当我们打印它们时，它们没有任何空白字符。



### 元组函数

与列表类似，元组也有一组函数可用于操作其中存储的数据。不过，这些函数并非元组独有，在 Python 代码的其他地方也能使用。

两个熟悉的元组函数应该是 `min()` 和 `max()`；你可能还记得在之前的章节中使用过它们。当在元组中使用这两个函数时，它们会执行常规功能——即返回元组中最小和最大的项。

例如：

```
# 创建一个包含一组数字的元组
lowest_value = (1, 5, 10, 15, 20, 50, 100, 1000)
# 使用最小值函数返回元组中值最小的项
print(min(lowest_value))
```

这段代码将返回：

```

```

因为从技术上讲，它是我们元组中值最小的数字。

如果我们想要最大的数字，可以使用 `max()` 函数：

```
# 创建一个包含一组数字的元组
highest_value = (1, 5, 10, 15, 20, 50, 100, 1000)
# 使用最大值函数返回元组中值最大的项
print(max(highest_value))
```

正如你所料，这将返回：`1000`。

另一个有用的元组函数是 `len()`，你可能还记得，它返回字符串的长度或列表中元素的数量。当用于元组时，它返回元组中包含的项数。

```
# 创建一个包含一些项的元组
super_hair = ('Super Stache', 'Macho Beard', 'Gargantuan Goat-tee', 'Villainous Toupee', 'Unfortunate Baldness')
# 打印出元组中的项数
print(len(super_hair))
```

这将返回 5，因为我们的 `super_hair` 元组中共有五个项。

`len()` 函数的应用场景包括：你需要知道公司员工数量，或者你关在*退休超级坏蛋恶棍金库*中有多少恶棍。如果你有一个包含这些邪恶角色名字的元组，只需对其使用 `len()` 函数，就能快速获得人数统计。

当然，如果我们想快速了解恶棍金库中有多少囚犯，统计恶棍数量是很有帮助的，但如果我们想以某种顺序打印出这个列表呢——要是有一个函数能实现这个功能就好了……

哦，等等，还真有！

```
# 关在恶棍金库中的恶棍列表
villains = ('Naughty Man ', 'Skid Mark ', 'Mister Millenial ', 'Jack Hammer ', 'The Spelling Bee ', 'Drank All The Milk Man ', 'Wonder Wedgie ', 'Escape Goat')
# 打印出恶棍元组的排序列表
print(sorted(villains))
```

要打印元组（或列表）的排序列表，我们使用 `sorted()` 函数，如上述代码所示。有几点需要注意。首先，排序结果按字母顺序返回。其次——也是最重要的一点——`sorted()` 函数只返回排序后的输出，它并不会实际修改元组中的数据。请记住，元组是不可变的，无法更改——即使是像 `sorted()` 这样强大的函数也不行！

如果我们运行上述代码，结果将是：

```
['Drank All The Milk Man ', 'Escape Goat', 'Jack Hammer ', 'Mister Millenial ', 'Naughty Man ', 'Skid Mark ', 'The Spelling Bee ', 'Wonder Wedgie ']
```

当然，我们也可以轻松地对数字进行排序。考虑以下代码：

```
# 一个将要排序的数字元组
numbers_sort = (10, 20, 5, 2, 18)
# 对元组中的数字进行排序
print(sorted(numbers_sort))
```

如果我们运行这段代码，它将返回输出：

```
[2, 5, 10, 18, 20]
```

在我们查看一个充满数字的元组时，让我们再研究另一个有用的函数——`sum()`。与目前展示的其他函数一样，`sum()` 对你来说应该也不陌生。为了唤起你的记忆，它用于对数据结构中的数字进行求和（即总计）。

以下是用于计算元组中项的总和的代码：

```
# 一个将要求和的数字元组
numbers_sum = (10, 20, 5, 2, 18)
# 对元组中的项进行求和
print(sum(numbers_sum))
```

运行这段代码会得到 `numbers_sum` 元组中项的总和：`55`。

最后，我们还可以使用 `tuple()` 函数将其他数据结构（如列表和变量）转换为元组：

```
# 一个将要转换为元组的列表
villainList = ['Naughty Man ', 'Skid Mark ', 'Mister Millenial ', 'Jack Hammer ', 'The Spelling Bee ', 'Drank All The Milk Man ', 'Wonder Wedgie ', 'Escape Goat']
# 使用 tuple() 将 villainList 转换为元组
tuple(villainList)
# 一个将要转换为元组的字符串
villain1 = "Mustached Menace!"
tuple(villain1)
print(villainList)
print(villain1)
```



### 元组的更多乐趣

正当你以为与强大元组的趣味互动已经结束时，却发现进入了奖励关卡！在进入下一种数据结构之前，我们还需要学习更多内容。

在元组的入门介绍中，我们了解到元组与列表有一个非常重要的区别：元组是不可变的，其中包含的数据无法以任何方式更改，而列表则可以被操作、更新和添加。

因此，如果你关心数据结构的数据完整性，元组就是一个强大的工具。如果你有一组绝对不允许更改的项目，将它们存储在元组中是最合适的选择。

话虽如此，在某些情况下你可能需要从程序中删除或移除元组。例如，假设你有一个元组存储了英雄和反派可能拥有的各种胡须类型。如果这些面部装饰突然（但愿如此）过时了，会发生什么？为了确保元组中的项目永远不会再被访问——并保持代码尽可能整洁高效——我们有两种选择。

首先，我们可以简单地使用 `#` 或 `'''` 注释掉所有引用该元组的代码。但这留下了别人取消注释代码的可能性，可能导致错误，或者——天理难容——胡须潮流卷土重来……哦不！

另一种选择是删除或修改引用该元组的代码，然后实际删除元组本身。

有一种方法可以删除整个元组；但我们无法删除元组中的单个项目。以下是删除元组的方法：

```
# 一个存储反派和英雄胡须样式的元组
facial_hair = ('超级胡子', '硬汉胡须', '巨型山羊胡', '脸型鲻鱼头',)
# 打印胡须样式
print(facial_hair)
# 使用 del 完全删除元组
del facial_hair
# 再次打印
print(facial_hair)
```

在这段代码片段中，我们首先创建了 `facial_hair` 元组，并为其分配了一系列项目——其中有一个令人恐惧的项目叫做 `'脸型鲻鱼头'`（我甚至不知道那是什么意思）。

接下来，我们打印出 `facial_hair` 中的项目，以证明创建元组确实成功了。在目睹了人们愿意在脸上生长的这些“恐怖清单”后，我们决定最好删除 `facial_hair` 元组，假装它从未存在过。我们使用 `del` 语句来实现这一点，就像代码行中写的：`del facial_hair`。

最后，为了确认 `facial_hair` 确实已被删除，我们再次打印它。运行这段代码时，输出会出现两种情况。首先，`facial_hair` 中的项目会被打印出来。其次，我们会收到一条错误消息。

为什么会有错误消息？因为我们在第一次打印后删除了 `facial_hair`；当我们第二次尝试打印时，解释器再也找不到它了。这意味着我们成功地从世界中清除了疯狂的 `facial_hair`！

这只是英雄日常生活中的又一天！

以下是运行程序后你会看到的结果：

```
('超级胡子', '硬汉胡须', '巨型山羊胡', '脸型鲻鱼头')
Traceback (most recent call last):
File "C:/Users/James/AppData/Local/Programs/Python/Python311/TupleExamples.py", line 8, in 
print(facial_hair)
NameError: name 'facial_hair' is not defined
```

有时，当我们使用元组存储数据时，可能需要知道某个特定项目在数据结构中出现了多少次。例如，“Mississippi”这个词中包含了数量惊人的字母“i”。字母“s”也是如此。如果我们创建一个包含该单词的元组，就可以统计“i”和“s”在单词中出现的次数，这样当别人让我们说点有趣的事情时，我们就可以说：“你知道吗，Mississippi 里有很多 s 和 i？千真万确，老兄！”

要统计某个项目在元组中出现的次数，或者统计等于某个值的项目数量，我们使用 `count()` 方法。

```
# 包含拼写 Missisisippi 所有字母的元组
state = ('M', "i", "s", "s", "i", "s", "i", "s", "i", "p", "p", "i")
# 注意：从技术上讲，你也可以使用 state = tuple('Missisisippi') 轻松创建元组，tuple() 命令会自动将字符串转换为元组。
# 统计 "i" 在元组中出现的次数并打印结果
print("Missisisippi 中字母 i 的数量是：")
print(state.count('i'))
# 统计 "s" 在 Missisisippi 中出现的次数
print("Missisisippi 中字母 s 的数量是：")
print(state.count('s'))
```

代码 `state.count('i')` 括号中的字符告诉 Python 统计字母“i”在 state 元组中出现的次数。

如果运行这段示例代码，我们会得到以下输出：

```
Missisisippi 中字母 i 的数量是：

Missisisippi 中字母 s 的数量是：

```

我们还可以使用关键字 `in` 在元组中搜索项目（在列表中也可以这样做）。这个关键字本质上是在询问值“x”是否*在*元组中：

```
# 包含拼写 Missisisippi 所有字母的元组
state = ('M', "i", "s", "s", "i", "s", "i", "s", "i", "p", "p", "i")
# 检查 "z" 或 "i" 是否出现在 state 元组中
print('z' in state)
print('i' in state)
```

`in` 关键字在检查项目是否包含在元组中时，会返回一个布尔值（True 或 False）。运行这段代码时，它会返回以下输出：

```
False
True
```

因为它首先检查 `state` 元组中是否有 `'z'`，发现没有（`False`）。然后检查 `state` 元组中是否有 `'i'`，当然找到了一个或多个（`True`）。

### 元组示例

到目前为止，我们在本章中介绍了许多使用元组的方法。为了方便起见，下面你可以找到一个示例 Python 文件，其中包含了本章到目前为止所有与元组相关的代码。

欢迎修改这段代码，看看更改已定义元组中的项目如何影响代码片段及其结果：



```
# 定义我们的元组
villains = ('挑眉者', '愤怒的起哄者', '不太快乐的人', '起哄王')
# 打印元组中的项目
print(villains)
# 打印元组中的单个项目
print(villains[0])
print(villains[1])
print(villains[2])
print(villains[3])
# 将元组项目附加到句子中的方法
print("第一个反派是阴险的", villains[0])
print("第二个反派是可怕的 " + villains[1])
# 从索引 0 开始切片，到索引 3 的项目之前结束
print(villains[0:3])
# 从索引 1 开始切片，到索引 4 的项目之前结束
print(villains[1:4])
# 创建我的紫色披风元组
purpleCapes = ('紫色荷叶边披风', '紫色短披风', '带洞的紫色披风')
# 创建我的波点披风元组
polkaCapes = ('黑白波点披风', '白色和米色波点披风', '缺少蓝色波点的蓝色波点披风')
# 将我的两个披风元组连接（或添加）成一个新元组
allMyCapes = (purpleCapes + polkaCapes)
# 打印新创建元组的值
print(allMyCapes)
# 打印索引 1 处的项目，重复 3 次
print(allMyCapes[1] * 3)
# 创建一个包含一组数字的元组
lowest_value = (1, 5, 10, 15, 20, 50, 100, 1000)
# 使用最小值函数返回元组中值最小的项目
print(min(lowest_value))
# 创建一个包含一组数字的元组
highest_value = (1, 5, 10, 15, 20, 50, 100, 1000)
# 使用最大值函数返回元组中值最大的项目
print(max(highest_value))
# 创建一个包含一些项目的元组
super_hair = ('超级胡子', '硬汉胡须', '巨型山羊胡', '反派假发', '不幸的秃头')
# 打印出我们元组中的项目数量
print(len(super_hair))
# 一个被锁在反派金库中的反派元组
villains = ('淘气鬼 ', '滑痕 ', '千禧先生 ', '杰克锤子 ', '拼写蜜蜂 ', '喝光牛奶的人 ', '神奇内裤恶作剧 ', '替罪羊')
# 打印出我们反派元组的排序列表
print(sorted(villains))
# 一个我们将要排序的数字元组
numbers_sort = (10, 20, 5, 2, 18)
# 排序元组中的数字
print(sorted(numbers_sort))
# 一个我们将要求和的数字元组
numbers_sum = (10, 20, 5, 2, 18)
# 对元组中的项目求和
print(sum(numbers_sum))
# 一个我们将转换为元组的列表
villainList = ['淘气鬼 ', '滑痕 ', '千禧先生 ', '杰克锤子 ', '拼写蜜蜂 ', '喝光牛奶的人 ', '神奇内裤恶作剧 ', '替罪羊']
# 使用 tuple() 将 villainList 转换为元组
tuple(villainList)
# 一个我们将转换为元组的字符串
villain1 = "胡子威胁者！"
tuple(villain1)
# 一个包含反派和英雄面部毛发风格的元组
facial_hair = ('超级胡子', '硬汉胡须', '巨型山羊胡', '面部鲻鱼头',)
# 打印面部毛发
print(facial_hair)
# 使用 del 完全删除一个元组
del facial_hair
# 打印 facial_hair 以显示它现在是空的
# print(facial_hair)
# 包含拼写 Missisisippi 所用所有字母的元组
state = ('M', "i", "s", "s", "i", "s", "i", "s", "i", "p", "p", "i")
# 统计字母 "i" 在元组中出现的次数并打印结果
print("字母 i 在 Missisisippi 中出现的次数为：")
print(state.count('i'))
# 统计字母 "s" 在 Missisisippi 中出现的次数
print("字母 s 在 Missisisippi 中出现的次数为：")
print(state.count('s'))
# 检查 "z" 或 "i" 是否出现在我们的 state 元组中
print('z' in state)
print('i' in state)
# 遍历之前创建的 villainList 元组并打印每个项目
for var in villainList:
    print(var)
```

### 使用字典

Python 还有另一种数据结构，称为*字典*。字典与列表、变量和元组的不同之处相当有趣。列表和元组的数据项存储在特定的索引处——因此可以通过这些索引号（从索引 0 开始）引用——而字典则依赖于所谓的*映射*。

映射是 Python 存储数据的一种方式，Python 将`键`映射到`值`。这被称为键值对。

`键`定义在键值对的左侧，通常关联或描述其右侧的`值`。`键`是不可变的，不能更改，而`值`是可变的，可以由任何数据类型组成。

要定义一个字典，你需要给它一个名字，然后将要存储的数据用两个花括号 {} 括起来：

```
algebro = {'codename': 'Algebro', 'power': 'Mathemagics', 'real-name':
'Al. G. Bro.'}
```

在这个例子中，我们可以说 `algebro` 字典代表了邪恶的反派*阿尔杰布罗，数学魔法大师*！作为我们超级反派数据库的一部分，我们追踪所有不太友好的邻里反派。在我们的字典中，我们有一些信息——即他们的代号、能力和真实姓名。我们通过将键命名为与它们将要配对的数据相匹配的方式，在字典中表示这些数据。

所以，在这个例子中，例如，`codename` 是一个键，而 `Algebro` 是属于该键的值。它们一起构成了我们 `algebro` 字典中的一个键值对。

`algebro` 字典中的其他键值对是：

*   power : mathemagics

*   real-name: Al. G. Bro

如果我们想打印出这个字典，我们会使用：

```
# 创建一个名为 algebro 的字典，并用键值对填充它
algebro = {'codename': 'Algebro', 'power': 'Mathemagics', 'real-name': 'Al. G. Bro.'}
# 打印出 algebro 字典
print(algebro)
```

输出结果为：

```
{'codename': 'Algebro', 'power': 'Mathemagics', 'real-name': 'Al. G. Bro.'}
```

字典中的键值对也可以被称为元素或数据项，并且是无序的。它们也可以像你期望的那样单独打印或调用。假设我们只想知道 Algebro 的真实姓名。要仅打印字典中特定键的值，我们会这样写：

```
print(algebro['real-name'])
```

Python 将返回结果：

```
Al. G. Bro.
```



### 字典方法

字典有一些内置方法，我们可以用它们来与键和值进行交互。假设我们想查看字典中有哪些键。要只打印出这些键，我们可以使用 `dict.keys()` 方法：

```
# 创建一个名为 algebro 的字典，并用键值对填充它
algebro = {'codename': 'Algebro', 'power': 'Mathemagics', 'real-name': 'Al. G. Bro.'}
# 只打印 algebro 字典中的键
print(algebro.keys())
```

运行时，这会输出：

```
dict_keys(['codename', 'power', 'real-name'])
```

如果我们只想访问 `algebro` 字典中的值，可以使用 `dict.values()` 方法，如下所示：

```
# 只打印 algebro 字典中的值
print(algebro.values())
```

输出结果为：

```
dict_values(['Algebro', 'Mathemagics', 'Al. G. Bro.'])
```

但是，如果我们想同时打印键和值呢？也有一个方法可以实现，即 `dict.items()` 方法：

```
# 打印键值对
print(algebro.items())
```

输出是什么？

```
dict_items([('codename', 'Algebro'), ('power', 'Mathemagics'), ('real-name', 'Al. G. Bro.')])
```

以这种方式使用字典方法，在我们需要比较数据或检查字典中包含哪些数据时非常有用。我们还可以将我们的键及其相关数据与其他字典进行比较。例如，反派 Algebro 可能出现在几个`不同的`字典中。一个字典可能存储关于他的超能力和秘密身份的信息，而另一个字典可能包含他的高中记录和他在体育课上获得的成绩（相信我，数学魔法师 Algebro 在高中体育方面*糟糕透顶*！）。

最后，还有另一种打印字典中数据项的方法——我们可以简单地遍历（或循环）字典，在每次迭代时打印出信息。还记得 `for` 循环吗？它在这里会派上用场：

```
# 使用 for 循环遍历并打印我们的字典
for key, value in algebro.items():
    print("键是：", key, " 值是：", value)
```

这段有用的代码片段会产生一个友好得多的输出：

```
键是： codename  值是： Algebro
键是： power  值是： Mathemagics
键是： real-name  值是： Al. G. Bro.
```

### 字典的更多乐趣

与元组不同，字典的值——尽管键不行——是可以修改的。假设我们想给我们的反派 Algebro 添加一个*年龄*。为此，我们可以简单地使用如下代码：

```
# 创建一个名为 algebro 的字典，并用键值对填充它
algebro = {'codename': 'Algebro', 'power': 'Mathemagics', 'real-name': 'Al. G. Bro.'}
# 向字典 'algebro' 添加键 'age' 并为其赋值 '42'
algebro['age'] = 42
# 打印 algebro 以显示新添加的键值对
print(algebro)
```

运行这段代码时，我们得到结果：

```
{'codename': 'Algebro', 'power': 'Mathemagics', 'real-name': 'Al. G. Bro.', 'age': '42'}
```

我们可以在这里看到，我们新的键值对 `'age'` 和 `'42'` 已经被添加。

你可能注意到的问题是 `age` 不是一个静态数字；也就是说，它会随时间变化。每次我们的反派 Algebro 过生日，我们都必须更新这个键值对。

别担心，因为修改键的值和添加新键值对一样简单：

```
# 更新 'age' 键的值
algebro['age'] = 43
# 打印 algebro 字典以查看 'age' 键更新后的值
print(algebro)
```

现在如果我们打印 `age` 的值，它将等于：`43`。

另一种更新字典值的方法是使用 `dict.update()` 方法。例如，我们可以使用 `dict.update()` 方法，以另一种方式添加一个名为 `villainType` 的新键，并为其赋予配对值 `mutate`，如下所示：

```
# 创建一个名为 algebro 的字典，并用键值对填充它
algebro = {'codename': 'Algebro', 'power': 'Mathemagics', 'real-name': 'Al. G. Bro.'}
# 使用 dict.update() 向我们的 'algebro' 字典添加一个键值对
# 注意花括号 {} 与圆括号 () 的混合使用
algebro.update({'villainType': 'mutate'})
# 打印结果
print(algebro)
```

现在如果你运行这段代码，输出将是：

```
{'codename': 'Algebro', 'power': 'Mathemagics', 'real-name': 'Al. G. Bro.', 'age': 43, 'villainType': 'mutate'}
```

注意键值对 `villainType mutate` 的添加。还要注意，你也可以使用相同的方法来更新字典中任何现有的键值对。

使用 `del` 关键字——我们之前见过——我们可以从字典中删除一个键值对。例如，如果由于某种原因，Algebro 失去了他的超能力，我们可以像这样删除整个键值对：

```
# 使用 del 关键字删除一个键值对
del algebro['power']
# 打印 algebro 以验证我们已正确删除该键值对
print(algebro)
```

这会输出：

```
{'codename': 'Algebro', 'real-name': 'Al. G. Bro.', 'age': 43, 'villainType': 'mutate'}
```

验证了我们确实成功删除了键 `power` 及其相关值。

此外，如果我们想删除整个字典，我们也可以使用 `del`：

```
# 使用 del 关键字删除 algebro 字典
del algebro
# 打印已删除的 algebro，这会导致错误
# 发生此错误是因为 algebro 已不存在
print(algebro)
```

如果你运行那段代码，你会收到一条错误消息，因为你正试图打印我们之前已删除的 `algebro` 字典：

```
Traceback (most recent call last):
  File "C:/Users/James/AppData/Local/Programs/Python/Python11/DictionaryExamples.py", line 58, in <module>
    print(algebro)
NameError: name 'algebro' is not defined
```

最后，有时你可能希望删除字典中的所有项或键值对，但*不*删除字典本身。为此，我们使用 `dict.clear()` 方法：

```
# 创建一个名为 algebro 的字典，并用键值对填充它
algebro = {'codename': 'Algebro', 'power': 'Mathemagics', 'real-name': 'Al. G. Bro.'}
algebro.clear()
print(algebro)
```

如果你运行这段代码片段，你会得到输出：

```
{}
```

或者，基本上就是一个空字典。或者，你也可以通过简单地输入 `algebro = {}` 来达到同样的效果。



### 其他字典方法

总共有大约 26 种字典方法可供你使用；限于篇幅，我无法在本书中全部介绍；但我鼓励你自行拓展研究。尝试使用它们，并明智地运用你新获得的能力！

其中一些方法你已经在列表和元组中使用过；包括 `sum()`、`min()`、`max()`、`sorted()` 等。

以下是其他字典方法的列表：大胆去实验吧！

*   `dict.clear()`：删除字典中的所有项
*   `dict.copy()`：返回字典的一个副本
*   `dict.fromkeys()`：用于从序列创建字典
*   `dict.get()`：返回指定键的值
*   `dict.items()`：返回给定字典的键/值对视图
*   `dict.keys()`：以视图形式返回字典中的键
*   `dict.popitem()`：返回并删除一个字典元素
*   `dict.pop()`：返回并删除指定键对应的元素
*   `dict.setdefault()`：检查键是否存在，如果不存在则插入该键（并附带值）
*   `dict.values()`：以视图形式返回字典中的所有值
*   `dict.update()`：用于更新字典

其他可用于字典的方法包括：

*   `any()`：测试可迭代对象中是否有元素为 True
*   `all()`：如果可迭代对象的所有元素都为 True，则返回 True
*   `dict()`：用于创建字典
*   `enumerate()`：创建或返回一个枚举对象
*   `iter()`：返回给定对象的迭代器
*   `len()`：返回对象的长度
*   `max()`：返回最大的元素
*   `min()`：返回最小的元素
*   `sorted()`：返回一个排序后的列表
*   `sum()`：对所有项求和

### 字典代码示例

以下是一个示例文件，包含了本章的所有代码。请随意修改并（大胆地）实验这些代码。注意任何错误，并尝试利用你在本书中学到的知识，以有趣的方式修改它。

记住，要玩得开心并勇于冒险（毕竟，超级英雄还能怎样呢？）：

```
# 创建一个名为 algebro 的字典，并填充键值对
algebro = {'codename': 'Algebro', 'power': 'Mathemagics', 'real-name': 'Al. G. Bro.'}
# 打印 algebro 字典
print(algebro)
# 仅打印 real-name 键的值
print(algebro['real-name'])
# 仅打印 algebro 字典中的键
print(algebro.keys())
# 仅打印 algebro 字典中的值
print(algebro.values())
# 打印键值对
print(algebro.items())
# 使用 for 循环遍历并打印我们的字典
for key, value in algebro.items():
    print("键是：", key, " 值是：", value)
# 向字典 'algebro' 添加键 'age'，并赋值为 '42'
algebro['age'] = '42'
# 打印 algebro 以显示新添加的键值对
print(algebro)
# 更新 'age' 键的值
algebro['age'] = 43
# 打印 algebro 字典以查看 'age' 键更新后的值
print(algebro)
# 使用 dict.update() 向 'algebro' 字典添加一个键值对
# 注意花括号 {} 与圆括号 () 的混合使用
algebro.update({'villainType': 'mutate'})
# 打印结果
print(algebro)
# 使用 del 关键字删除一个键值对
del algebro['power']
# 打印 algebro 以验证我们已正确删除该键值对
print(algebro)
########################################################
# 此部分代码已被注释，因为它会导致所有内容出错
# 使用 del 关键字删除 algebro 字典
# del algebro
# 打印已删除的 algebro，会导致错误
# 这是因为 algebro 已不存在
# print(algebro)
################################################
# 创建一个名为 algebro 的字典，并填充键值对
algebro = {'codename': 'Algebro', 'power': 'Mathemagics', 'real-name': 'Al. G. Bro.'}
algebro.clear()
print(algebro)
```

### 本集小结！

你应该为自己走到这一步感到非常自豪！在这一集中，我们通过向你的记忆库中增加两种新的数据结构——元组和字典——扩展了你的大脑存储容量！

我们涵盖了很多内容，因此，一如既往地，用一个可爱的项目符号列表来总结本章学到的大部分知识是个好主意。那么你猜怎么着？这就是：

*   元组和字典是另外两种存储信息的数据结构，与变量和列表并列。
*   元组与列表类似，但元组是不可变的；也就是说，它们的值不能被更改或修改。
*   元组按如下方式定义：
    *   `villains = ('Eyebrow Raiser', 'Angry Heckler', 'Not So Happy Man', 'The Heck Raiser')`
*   我们可以使用 `print(villains)` 打印元组。
*   我们使用 `print(villains[0])` 打印元组中的一项，这将打印元组中的第一项——即索引为 0 的项。
*   要打印元组中的一系列项，我们使用 `print(villains[0:3])`，这将打印索引为 0、1 和 2 的项；它会在第二个参数（本例中为 3）指定的项之前停止打印。
*   元组函数包括 `min()`、`max()`、`len()`、`sorted()`、`sum()` 和 `tuple()`。
*   `del` 关键字可用于删除整个元组。
*   `count()` 用于统计某个元素在元组中出现的次数。
*   我们可以使用 `in` 来检查某个元素是否存在于元组中；它会返回布尔值 True 或 False。
*   字典使用映射来存储数据。
*   字典包含一个键值对或一组键值对，也称为元素或数据项。
*   键定义在冒号的左侧，而值定义在右侧。
*   字典按如下方式定义：
    *   `algebro = {'codename': 'Algebro', 'power': 'Mathemagics', 'real-name': 'Al. G. Bro.'}`
*   你可以使用 `print(algebro)` 打印字典。
*   你可以使用 `print(algebro['real-name'])` 打印特定键的值。
*   字典方法包括 `dict.keys()`、`dict.items()` 和 `dict.update()`。
*   `del` 关键字也可用于删除字典。
*   `dict.clear()` 允许你清空字典中的元素，而无需删除字典本身（仅删除其键值对）。

```
algebro = {'codename': 'Algebro', 'power': 'Mathemagics', 'real-name': 'Al. G. Bro.'}
```



