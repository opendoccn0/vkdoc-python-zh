# 8. 使用类和对象

到目前为止，我们已经介绍了一些相当标准的编程语言特性和实践。本章将继续这一传统；不过，主题内容乍一看可能有点难以理解。但别担心——你已经走到了这一步，我们看着你从一个跌跌撞撞的助手，蜕变成了一个强大威猛的英雄。

你的父母会为你感到骄傲——如果他们能在来自戈尔贡星球的黏液人的攻击中幸存下来的话，他们会的。继续前进吧……

本章将重点介绍一个名为 `OOP` 的概念——即面向对象编程。你将学习到所谓的`类`和`对象`、`构造器`、`超类`、`子类`，以及一个名为`继承`的强大工具。然后，我们将使用这些新的、强大的概念和方法，来制作我们在第 6 章中创建的程序的一个版本。

没错——就在你以为我们无法再改进那个老旧的超级英雄生成器 3000 时，在下我出其不意，让你大吃一惊！我希望你戴着头盔，因为我可不想清理那些脑浆！

## 什么是 OOP？

说实话，Python 实际上是一种面向对象的编程语言。并非所有人都这样使用它，也并非所有人都喜欢或真正理解 OOP 的真正威力。

有些人会争辩说，以 OOP 方式编写代码会让 Python 变得不那么“Pythonic”；也就是说，他们认为使用面向对象编程核心的方法、类和对象，会降低 Python 的可读性和用户友好性。

这种论点可能有些道理，但总的来说，程序员在可读性上失去的，会在效率、错误减少以及良好的编程习惯上得到弥补。此外，如果你遵循良好代码文档的实践（正如我们反复讨论过的），你的代码将非常易读，因为你会在程序的每个部分清晰地说明你的意图。

面向对象编程（OOP）的核心在于创建可重用的代码。还记得我们讨论过函数和模块的好处吗？同样的规则也适用于使用 OOP 实践。它非常适合更复杂或更长的程序，因为它允许你重用代码片段，并将所有内容保持在一个整洁、紧凑、易于访问的包中。

到目前为止，我们主要依赖于一种称为过程式编程的方法。过程式代码本质上是按顺序出现且大多按顺序使用的代码行。在本章中，我们将彻底改变这一切！

OOP 编程的核心概念——顺便说一句，这个概念也存在于许多其他编程语言中——涉及所谓的类和对象。

### 什么是类（以及我会被评分吗？）

别担心——我知道“类”这个词让你害怕，让你想起关于数学乐趣的冗长讲座，或者关于早期伊特鲁里亚人经济体系的引人入胜的故事。在 Python 中，类要有趣得多；不过，说实话，在享用一块美味的派时，确实能找到很多乐趣。

*一片寂静*

但我跑题了。

类最好被描述为对象的 DNA；更准确地说，你可以把它想象成对象的蓝图，甚至是一个模板。这样来理解类：如果你要造一辆车，你不会随便把一些金属和橡胶轮胎锤在一起，然后指望最好的结果。如果你那样做，你的车可跑不了多远，也不会看起来多好看！

相反，你会创建一个蓝图——或者说一个类——其中包含你希望你的车拥有的某些细节或特性。此外，由于我们这些英雄程序员追求效率，我们会想要创建一个在构建任何车时都能使用的蓝图（类）。这样，当我们再去制造另一种车型时，就不必从头再画设计图了。

例如，如果我们为汽车创建一个类，我们可能会规定每辆车都有四个轮胎、一个挡风玻璃、车门、一个引擎等等。这些是所有车都会有的共同点。颜色、油漆、车门数量、轮胎尺寸等等可能不同，但这些基本特征会存在于每辆车上。

所以，总结一下，类基本上就是一个蓝图，让我们能够创建多个具有相同基本特征的对象。我们不必在每次创建新对象时都编写或定义这些特征，只需调用我们类的一个实例，然后“砰”的一下——所有工作都已经完成了。

如果这个概念还没有完全在你脑海中扎根，别担心——当我们开始在真正的代码中使用它时，它会变得非常清晰。现在，只需了解基本概念：

类。就是。蓝图。

### 什么是对象

如果类是蓝图，那么对象就是，嗯，我们根据它们创建出来的东西！在编程术语中，当我们创建一个对象时，我们就是在创建类的一个实例。

对象可以用来表示程序中一大堆东西。如前所述，你可以用它们来创建一辆车，例如。或者它们可以代表一种狗，或者一种类型的员工。

当然，这是一本超级英雄编程书，所以还有什么比创建我们自己的超级英雄（对象）蓝图（类）更好的方式来介绍类和对象的概念——以及如何使用它们呢？

### 创建我们的第一个类

创建一个类是一件相对简单的事情。事实上，它和创建函数非常相似。当我们创建一个类时——就像函数一样——这被称为定义类。我们使用 `class` 关键字来这样做：

```
class Superhero():
    ...(编写一些代码)
    ....(这里还有更多代码)
```

这个例子展示了如何创建一个名为 `Superhero` 的类。注意类的命名约定是首字母大写。如果名称中有两个或更多单词，每个单词的首字母都要大写。例如，如果你想创建一个代表“美国超级英雄”的类，你会使用：

```
class AmericanSuperhero():
    ...(编写一些代码)
    ...(再编写一些代码)
```

当然，这些类从技术上讲并不做任何事情。为了让它们有用并执行其功能，我们需要向它们添加代码，告诉它们该做什么，或者帮助定义我们将要从它们创建的对象。

当我们向类添加一个函数时，这个函数被称为 `method`（方法）。方法必须缩进在其所属的类下面。

```
class Superhero():
    def fly(self):
        print("看我，我太酷了！")
```

这段代码创建了一个名为 `Superhero` 的类，其中包含一个名为 `fly` 的方法，该方法会打印出文本“看我，我太酷了！”

当我们定义方法时，我们使用 `def`，后面跟着方法名。方法包含参数，用括号括起来。类的每个方法至少必须包含 `self` 参数；它们也可以包含任意数量的其他参数（稍后会详细介绍！）。

`self` 用于引用你创建的对象的实例。再次强调，当我们实际创建类并让它们工作时，这会更有意义。

还要注意，方法定义下面的代码也必须相对于它所属的方法进行缩进。

我们可以在一个类中放置任意数量的方法，并且可以向它们添加各种代码，包括变量等等。

例如，如果我们想向我们的 `Superhero` 类添加两个方法——一个让他飞，另一个让他吃很多热狗——我们可以这样定义我们的类：

```
class Superhero():
    def fly(self):
        print("看我，我太酷了！")
    def hotDog(self):
        print("我确实很喜欢热狗！")
```

如果我们运行这段代码，什么也不会发生，因为我们所做的只是定义我们的 `Superhero` 类。要实际使用这个类，我们必须创建该类的一个实例——或者说一个对象。

### 创建我们的第一个对象

现在我们有了一个通过 `Superhero` 类创建的超级英雄的基本蓝图，我们可以创建我们的第一个英雄，或者更准确地说，我们的第一个英雄对象。

为了创建一个对象（或者说类的一个实例），我们必须初始化——或者说创建——该类的一个副本，类似于创建一个变量并给它赋值：

```
HotDogMan = Superhero()
```

创建对象就是这么简单。现在，对象 `HotDogMan` 拥有了我们 `Superhero` 类的所有特征。`Superhero` 类的实例/对象被存储在 `HotDogMan` 中，包括我们在创建类时定义的所有属性和方法。

要看到它的实际效果，我们可以调用我们在 `Superhero` 类中定义的两个方法，它们现在是 `HotDogMan` 对象的一部分。*调用*意味着执行或运行部分代码：

```
HotDogMan.fly()
HotDogMan.hotDog()
```

这段代码的第一行告诉 Python 访问 `HotDogMan` 对象并查找名为 `fly` 的方法，找到后执行它。第二行做同样的事情，只是它查找的是 `hotDog` 方法并运行那部分代码。

为了更好地理解我们目前所涵盖的所有内容，让我们创建一个名为 `SampleClassandObject.py` 的新文件，并向其中添加以下代码（注意：这段代码具体是我们本章到目前为止讨论过的代码，收集到一个文件中）：

```
class Superhero():
    def fly(self):
        print("看我，我太酷了！")
    def hotDog(self):
        print("我确实很喜欢热狗！")

HotDogMan = Superhero()
HotDogMan.fly()
HotDogMan.hotDog()
```

当我们运行这段代码时，我们得到以下结果：

```
看我，我太酷了！
我确实很喜欢热狗！
```

这一切都很好，但实际上，这些例子并没有展示出类、对象以及面向对象编程所能提供的真正力量。既然我们已经理解了类和对象的基本概念，让我们以更实用、更贴近现实的方式使用它们。

### 改进超级英雄生成器 3000！

如果你还记得第 6 章的内容，我们曾创建过一个随机生成超级英雄的程序。具体来说，我们随机生成了一个超级英雄的名字、一项超能力以及一些属性值。为此，我们让用户运行程序，在显示结果前回答几个简单问题。

我们当时是以非常顺序化的方式创建那个程序的；也就是说，我们编写的代码会被 Python 解释器以及任何查看它的程序员逐行读取。虽然程序运行得（我得补充一句，完美无缺！），但如果我们想创建第二个、甚至第一千个超级英雄呢？在程序当前的状态下，用户必须一遍又一遍地运行程序才能做到这一点。

效率不高。

如果用户需要不止一个英雄，我们本可以创建一个循环来持续进行英雄选择过程，或者我们也可以不断添加更多代码来支持更多超级英雄。但同样，我们希望尽可能减少代码行数，以使程序运行得更好，并降低出错的可能性。

这样想吧：我们旧的超级英雄生成器 3000 程序是一个手工打造每个超级英雄的系统。如果我们改用类和对象，我们就拥有了一座高科技工厂，可以批量打印出成千上万个超级英雄，而且不必过多担心人为错误。此外，它还能节省大量时间，因为我们不必编写那么多代码。

考虑到所有这些，让我们尝试重新创建超级英雄生成器 3000，这次使用类和对象。

如果你还记得，在我们程序的原始版本中，每个英雄都有一组定义其身体和心理特征的属性。这些属性包括：

*   **智力**：英雄有多聪明

*   **力量**：英雄有多强壮

*   **耐力**：英雄有多少精力

*   **智慧**：英雄有多睿智以及有多少现实生活经验

*   **体质**：英雄的身体从伤病中恢复和抵抗疾病的能力

*   **敏捷**：英雄的灵活性和敏捷程度

*   **速度**：英雄的速度有多快

我们可以将这些属性中的每一个都分配给一个 `Superhero` 类，这样，当我们从该类创建对象时，我们创建的任何英雄都将拥有相同的属性集。我们这样做，是因为我们知道每个英雄至少应该具备一些智力、力量、敏捷等——这些都是标准英雄的共同特征，因此将成为我们英雄蓝图或模板的一部分。

让我们创建一个名为 `SuperheroClass.py` 的新文件，并向其中添加以下代码：

```python
# 导入 random 模块，以便我们可以随机生成数字
import random
# 创建一个 Superhero 类，它将作为我们创建的任何英雄的模板
class Superhero():
    # 初始化我们的类并设置其属性
    def __init__(self):
        self.superName = " "
        self.power = " "
        self.braun = braun
        self.brains = brains
        self.stamina = stamina
        self.wisdom = wisdom
        self.constitution = constitution
        self.dexterity = dexterity
        self.speed = speed
        # 使用 random() 模块为每个属性添加随机值
        braun = random.randint(1,20)
        brains = random.randint(1,20)
        stamina = random.randint(1,20)
        wisdom = random.randint(1,20)
        constitution = random.randint(1,20)
        dexterity = random.randint(1,20)
        speed = random.randint(1,20)
```

在这段代码中，我们接触到了一个名为 `构造函数` 的新方法。我们用它来初始化属于该类的任何新数据。`构造函数` 方法也被称为 `__init__` 方法，并且当我们需要在开始时向任何变量添加数据时，它总是我们在类中创建的第一个方法。

如果我们有参数，我们会将它们放在 `__init__` 方法的括号中。在这里，我们将每个 `self` 引用设置为等于每个参数。例如：

```python
self.brains = brains
```

将 `self.brains` 设置为等于 `brains`。这样，在程序后面创建对象时，我们就可以引用不同的参数（在本例中代表英雄属性），并在程序中使用它们。

接下来，在本例中，我们想要创建英雄模板，并且我们希望每个英雄属性都是随机化的，因此我们对每个代表英雄属性的参数使用 `random()` 模块。例如：

```python
braun = random.randint(1,20)
```

为 `braun` 添加一个介于 1 到 20 之间的随机值。

再次强调，类、对象和方法对于初学者来说可能是一个难以掌握的主题，所以请保持耐心，并确保跟随代码，即使一开始不能 100% 理解；有时你需要看到代码实际运行才能完全理解它的意图。

既然我们已经设置好了初始的 `Superhero` 类，并决定了我们创建的任何超级英雄的模板样式，那么让我们继续尝试创建该类的一个实例（也称为创建对象）。然后，我们将打印出英雄的属性。将以下代码添加到你的 `SuperheroClass.py` 文件中：

```python
# 导入 random 模块，以便我们可以随机生成数字
import random
# 创建一个 Superhero 类，它将作为我们创建的任何英雄的模板
class Superhero():
    # 初始化我们的类并设置其属性
    def __init__(self):
        self.superName = ""
        self.power = ""
        self.braun = braun
        self.brains = brains
        self.stamina = stamina
        self.wisdom = wisdom
        self.constitution = constitution
        self.dexterity = dexterity
        self.speed = speed
        # 使用 random() 函数为每个属性添加随机值
        braun = random.randint(1,20)
        brains = random.randint(1,20)
        stamina = random.randint(1,20)
        wisdom = random.randint(1,20)
        constitution = random.randint(1,20)
        dexterity = random.randint(1,20)
        speed = random.randint(1,20)
    print("请输入你的超级英雄名字：")
    # 创建 Superhero 对象
    hero = Superhero()
    # 使用用户的输入为 superName 赋值
    hero.superName = input('>')
    # 我们打印出所创建对象的结果，包括其参数
    print("你的名字是 %s。" % (hero.superName))
    print("你的新属性是：")
    print("")
    print("智力：", hero.brains)
    print("力量：", hero.braun)
    print("耐力：", hero.stamina)
    print("智慧：", hero.wisdom)
    print("体质：", hero.constitution)
    print("敏捷：", hero.dexterity)
    print("速度 ", hero.speed)
    print("")
```

在这个版本的程序中，我们让用户为自己的超级英雄输入名字，而不是像原始超级英雄生成器 3000 程序那样随机生成一个。别担心——我们很快就会随机化那个值。目前，我们想保持简单，让用户使用 `input()` 函数输入自己的名字。`input()` 函数的值被放入英雄对象的 `superName` 参数中。这一切通过以下代码行实现：

```python
hero.superName = input('>')
```

你可能注意到我们这里使用 `input()` 的方式与之前略有不同。括号中的 `'>'` 只是在用户屏幕上放置一个 `>` 提示符，以便他们知道在哪里输入。

接下来，我们使用例如下面这样的代码行打印出 `hero` 对象每个参数的随机生成值：

```python
print("智力：", hero.brains)
```

然后，该行中的 `hero.brains` 部分告诉 Python 打印存储在 `hero` 对象的 `brains` 参数中的值——类似于变量的工作方式。

如果你运行该程序，你会得到类似这样的结果——请记住，你的值会不同，因为它们是随机生成的：

```
请输入你的超级英雄名字：
>超级力量酷炫行动侠
你的名字是 超级力量酷炫行动侠。
你的新属性是：
智力：  10
力量：  10
耐力：  5
智慧：  17
体质：  1
敏捷：  19
速度  15
```

到目前为止完美！现在，让我们添加代码来随机生成英雄的名字和超能力。对于这一部分，我们将添加以下代码行：

# 创建一个可能的超能力列表
`superPowers = ['飞行', '超级力量', '心灵感应', '超级速度', '能吃很多热狗', '擅长跳绳']`
# 从 `superPowers` 列表中随机选择一个超能力
# 并将其赋值给变量 `power`
`power = random.choice(superPowers)`
# 创建可能的姓氏和名字列表
`superFirstName = ['奇迹', '什么', '狂犬', '不可思议', '惊人', '体面', '绝妙', '中上', '那家伙', '不太可能']`
`superLastName = ['男孩', '男人', '野狗', '猛男', '女孩', '女人', '家伙', '英雄', '麦克斯', '梦想', '猛男', '种马']`
# 随机生成超级英雄名字
# 我们通过从两个名字列表中各选一个名字来实现
# 并将其添加到变量 `superName` 中
`superName = random.choice(superFirstName)+ " " +random.choice(superLastName)`

就在我们定义超级英雄属性的代码下方。由于我们现在是随机生成超级英雄的名字，就不再需要询问用户输入了，因此我们删除以下代码行：

```
print("请输入你的超级英雄名字：")
```

以及

```
# 使用用户输入为 superName 赋值
hero.superName = input('>')
```

我们不再需要这些代码，因为我们现在是基于 `superFirstName` 和 `superLastName` 列表随机生成 `superName`，就像我们在程序原始版本中所做的那样。

所以现在，你的完整代码应该与以下内容一致；如果不一致，请重新阅读本节并修改你的代码，使其与我的代码匹配：

```
# 导入 random 模块，以便我们可以随机生成数字
import random
# 创建一个 Superhero 类，作为我们创建任何英雄的模板
class Superhero():
# 初始化我们的类并设置其属性
def __init__(self):
self.superName = superName
self.power = power
self.braun = braun
self.brains = brains
self.stamina = stamina
self.wisdom = wisdom
self.constitution = constitution
self.dexterity = dexterity
self.speed = speed
# 使用 random() 函数为每个属性添加随机值
braun = random.randint(1,20)
brains = random.randint(1,20)
stamina = random.randint(1,20)
wisdom = random.randint(1,20)
constitution = random.randint(1,20)
dexterity = random.randint(1,20)
speed = random.randint(1,20)
# 创建一个可能的超能力列表
superPowers = ['飞行', '超级力量', '心灵感应', '超级速度', '能吃很多热狗', '擅长跳绳']
# 从 superPowers 列表中随机选择一个超能力
# 并将其赋值给变量 power
power = random.choice(superPowers)
# 创建可能的姓氏和名字列表
superFirstName = ['奇迹', '什么', '狂犬', '不可思议', '惊人', '体面', '绝妙', '中上', '那家伙', '不太可能']
superLastName = ['男孩', '男人', '野狗', '猛男', '女孩', '女人', '家伙', '英雄', '麦克斯', '梦想', '猛男', '种马']
# 随机生成超级英雄名字
# 我们通过从两个名字列表中各选一个名字来实现
# 并将其添加到变量 superName 中
superName = random.choice(superFirstName)+ " " +random.choice(superLastName)
# 创建 Superhero 对象
hero = Superhero()
# 使用用户输入为 superName 赋值
# hero.superName = input('>')
# 我们打印出创建对象的结果，包括其参数
print("你的名字是 %s。" % (hero.superName))
print("你的超能力是：", power)
print("你的新属性是：")
print("")
print("智力：", hero.brains)
print("力量：", hero.braun)
print("耐力：", hero.stamina)
print("智慧：", hero.wisdom)
print("体质：", hero.constitution)
print("敏捷：", hero.dexterity)
print("速度 ", hero.speed)
print("")
```

如果你现在运行这个程序，你将得到以下结果（同样，由于是随机生成，你的数值会有所不同）：

```
请输入你的超级英雄名字：
你的名字是 不可思议 梦想。
你的超能力是： 擅长跳绳
你的新属性是：
智力： 1
力量： 1
耐力： 5
智慧： 11
体质： 6
敏捷： 9
速度 13
```

所以现在，我们的程序运行起来几乎与原始版本的“超级英雄生成器 3000”相同，只是代码行数更少，出错几率也更低。一些提示信息也有所不同——例如，我们还没有询问用户是否想创建一个英雄，也没有在生成数值时插入戏剧性的暂停效果。不过，基本框架已经搭建好了，在下一节中，我们将添加一些原有的花哨功能，以及一些真正酷炫的新特性，来展示类和对象的*真正*威力！

### 继承、子类与更多内容！

类的伟大之处在于，你可以利用它们来创建其他类，并通过一种名为`继承`的机制，将属性传递给新创建的类，而无需编写大量冗长的代码。这就像父母将基因密码传递给你一样，只不过在 Python 中，我们可以指定一个类具体继承什么。

当我们基于另一个类创建新类时，这个新创建的类被称为`子类`。默认情况下，这些子类会继承其创建所基于的类（即所谓的父类或超类）的方法和参数。

与所有代码相关的事物一样，有时通过实际程序来演示这一概念的工作原理是最好的方式。

到目前为止，超级英雄生成器 3000 只允许我们创建普通的超级英雄。然而，众所周知，并非所有英雄都是平等的。例如，超人严格来说只是一个来自其他星球的外星人，他能看穿衣服，靠吃阳光（像个强壮的植物）来变强。而蝙蝠侠则根本没有超能力；或者说，他的超能力包括拥有巨额财富、一辆超酷的车，以及一个掌握着某些不可思议的计算机编程技能的管家。我的意思是，真的吗？我爸妈连发短信都搞不定，而阿尔弗雷德却在操作世界上最强大的超级计算机。

但我跑题了。

为了让我们的程序更真实一些，我们将为超级英雄引入一个新属性：超级英雄类型。对于创建的每种类型，我们都会给予他们某种加成。现在，让我们专注于创建两个子类，来代表我们新的“类型”的英雄。一个用于代表机器人超级英雄，另一个用于代表变异超级英雄。

以下是代码实现方式：

```
# 创建名为 Mutate 的 Superhero 子类
# Mutate 英雄的速度值将获得 +10 加成。
class Mutate(Superhero):
def __init__(self):
Superhero.__init__(self)
print("你创建了一个变异英雄！")
self.speed = self.speed + 10
self.superName = random.choice(superFirstName)+ " " +random.choice(superLastName)
# 创建名为 Robot 的 Superhero 子类
# Robot 英雄的武力值将获得 +10 加成。
class Robot(Superhero):
def __init__(self):
Superhero.__init__(self)
print("你创建了一个机器人英雄！")
self.braun = self.braun + 10
self.superName = random.choice(superFirstName)+ " " +random.choice(superLastName)
```

这里，我们创建了两个新类，它们实际上都是`Superhero`类的子类。实现这一点的方法是将父类的名称放在新创建类的括号中。例如，`class Mutate(Superhero)`告诉 Python 解释器创建一个类，它是 Superhero 的子类，并继承其方法和参数。

然后，我们使用`def` `__init__(self)`初始化新的子类，并使用`Superhero.``__init__(self)`重新初始化`Superhero`类，因为从技术上讲，我们将基于类和子类两者来创建新对象。

最后，我们想根据英雄的类型给予他们加成。变异角色将获得速度加成，如以下代码行所示：

```
self.speed = self.speed + 10
```

而机器人将通过以下代码行获得武力加成：

```
self.braun = self.braun + 10
```

所有其他英雄属性将保持不变，因为它们最初是在`Superhero`类中生成的；如果我们想再次修改它们的值，则必须在新创建的子类中显式地进行修改。

现在我们已经创建了两个新类，我们需要实际创建一个基于它们的实例/对象，以便看到它们的效果。基于子类创建对象的代码与基于任何类创建对象的代码相同；如果我们想创建一个新的变异英雄和一个新的机器人英雄，我们将使用以下代码行：

```
hero2 = Robot()
hero3 = Mutate()
```

让我们创建一些代码来打印普通超级英雄、机器人和变异英雄的属性：

```
# 创建 Superhero 对象
hero = Superhero()
# 我们打印出所创建对象的结果，包括其参数
print("你的名字是 %s。" % (hero.superName))
print("你的超能力是：", hero.power)
print("你的新属性是：")
print("")
print("智力：", hero.brains)
print("武力：", hero.braun)
print("耐力：", hero.stamina)
print("智慧：", hero.wisdom)
print("体质：", hero.constitution)
print("敏捷：", hero.dexterity)
print("速度 ", hero.speed)
print("")
# 创建 Mutate 对象
hero2 = Mutate()
print("你的名字是 %s。" % (hero2.superName))
print("你的超能力是：", hero2.power)
print("你的新属性是：")
print("")
print("智力：", hero2.brains)
print("武力：", hero2.braun)
print("耐力：", hero2.stamina)
print("智慧：", hero2.wisdom)
print("体质：", hero2.constitution)
print("敏捷：", hero2.dexterity)
print("速度 ", hero2.speed)
print("")
# 创建 Robot 角色
hero3 = Robot()
print("你的名字是 %s。" % (hero3.superName))
print("你的超能力是：", hero3.power)
print("你的新属性是：")
print("")
print("智力：", hero3.brains)
print("武力：", hero3.braun)
print("耐力：", hero3.stamina)
print("智慧：", hero3.wisdom)
print("体质：", hero3.constitution)
print("敏捷：", hero3.dexterity)
print("速度 ", hero3.speed)
print("")
```

如果你将所有这段新代码添加到你的文件中（我们稍后会做）并运行它，你的结果将类似于这样：

```
你的名字是 Above-average Boy。
你的超能力是： Flying
你的新属性是：
智力： 16
武力： 4
耐力： 4
智慧： 18
体质： 16
敏捷： 12
速度 2
你创建了一个变异英雄！
你的名字是 Above-average Boy。
你的超能力是： Flying
你的新属性是：
智力： 16
武力： 4
耐力： 4
智慧： 18
体质： 16
敏捷： 12
速度 12
你创建了一个机器人英雄！
你的名字是 Above-average Boy。
你的超能力是： Flying
你的新属性是：
智力： 16
武力： 14
耐力： 4
智慧： 18
体质： 16
敏捷： 12
速度 2
```

注意，普通超级英雄的速度是 2，机器人也是 2。然而，变异英雄的速度是 12。同样，普通英雄和变异英雄的武力都是 4，而机器人的武力是 14——正如预期的那样。

此时，如果你添加了新代码，你的`SuperheroClass.py`文件应该看起来像这样——如果不是，请花点时间确保它一致：

# 导入 random 模块，以便我们能够随机生成数字
import random
# 创建一个 Superhero 类，它将作为我们创建任何英雄的模板
class Superhero():
    # 初始化我们的类并设置其属性
    def __init__(self):
        self.superName = superName
        self.power = power
        self.braun = braun
        self.brains = brains
        self.stamina = stamina
        self.wisdom = wisdom
        self.constitution = constitution
        self.dexterity = dexterity
        self.speed = speed
        # 使用 random() 函数为每个属性添加随机值
        braun = random.randint(1,20)
        brains = random.randint(1,20)
        stamina = random.randint(1,20)
        wisdom = random.randint(1,20)
        constitution = random.randint(1,20)
        dexterity = random.randint(1,20)
        speed = random.randint(1,20)
        # 创建一个可能的超能力列表
        superPowers = ['飞行', '超级力量', '心灵感应', '超级速度',
                       '能吃很多热狗', '擅长跳绳']
        # 从 superPowers 列表中随机选择一个超能力
        # 并将其赋值给变量 power
        power = random.choice(superPowers)
        # 创建可能的姓氏和名字列表
        superFirstName = ['神奇', '厉害', '狂怒', '不可思议', '惊人', '不错', '绝妙', '中等偏上', '那家伙', '不太可能']
        superLastName = ['男孩', '男人', '野狗', '猛男', '女孩', '女人', '家伙', '英雄', '麦克斯', '梦想', '猛男', '种马']
        # 随机生成超级英雄名字
        # 我们通过从两个名字列表中各选一个名字来实现
        # 并将其添加到变量 superName 中
        superName = random.choice(superFirstName)+ " " +random.choice(superLastName)
# 创建 Superhero 的子类，名为 Mutate
# Mutate 英雄的速度属性将获得 +10 的加成。
class Mutate(Superhero):
    def __init__(self):
        Superhero.__init__(self)
        print("你创建了一个变异英雄！")
        self.speed = self.speed + 10
        self.superName = random.choice(superFirstName)+ " " +random.choice(superLastName)
# 创建 Superhero 的子类，名为 Robot
# Robot 英雄的体力属性将获得 +10 的加成。
class Robot(Superhero):
    def __init__(self):
        Superhero.__init__(self)
        print("你创建了一个机器人！")
        self.braun = self.braun + 10
        self.superName = random.choice(superFirstName)+ " " +random.choice(superLastName)
# 创建 Superhero 对象
hero = Superhero()
# 我们打印出创建对象的结果，包括其参数
print("你的名字是 %s。" % (hero.superName))
print("你的超能力是：", hero.power)
print("你的新属性是：")
print("")
print("智力：", hero.brains)
print("体力：", hero.braun)
print("耐力：", hero.stamina)
print("智慧：", hero.wisdom)
print("体质：", hero.constitution)
print("敏捷：", hero.dexterity)
print("速度：", hero.speed)
print("")
# 创建一个 Mutate 对象
hero2 = Mutate()
print("你的名字是 %s。" % (hero2.superName))
print("你的超能力是：", hero2.power)
print("你的新属性是：")
print("")
print("智力：", hero2.brains)
print("体力：", hero2.braun)
print("耐力：", hero2.stamina)
print("智慧：", hero2.wisdom)
print("体质：", hero2.constitution)
print("敏捷：", hero2.dexterity)
print("速度：", hero2.speed)
print("")
# 创建一个 Robot 角色
hero3 = Robot()
print("你的名字是 %s。" % (hero3.superName))
print("你的超能力是：", hero3.power)
print("你的新属性是：")
print("")
print("智力：", hero3.brains)
print("体力：", hero3.braun)
print("耐力：", hero3.stamina)
print("智慧：", hero3.wisdom)
print("体质：", hero3.constitution)
print("敏捷：", hero3.dexterity)
print("速度：", hero3.speed)
print("")

## 添加锦上添花的功能

我们现在需要做的最后一件事，就是为我们的程序添加一些锦上添花的功能。请记住，本章的目标是学习如何使用面向对象编程，用这些原则来重制我们的“超级英雄生成器 3000”程序；我们最初的版本有一些戏剧性的停顿，并向用户提出了一些问题。在这里，我们将把这些功能全部重新添加到程序中，并让用户可以选择英雄类型。

我们将使用本书到目前为止学到的原则，包括`if-elif-else`语句、`random()`、`input()`和`time()`模块，当然还有本章的面向对象编程原则。

作为练习，我不会一步步重新讲解代码，而是重点介绍我们即将添加的代码的一些主要功能，然后将完整的程序输入，供你自行研读和编码。

首先，我们希望为用户提供一个选择，就像我们在最初程序中所做的那样——主要是询问他们是否想使用“超级英雄生成器 3000”。如果他们选择“Y”，程序继续；否则，循环会继续询问他们是否要继续：

```python
# 介绍性文本
print("你准备好用超级英雄生成器 3000 创建超级英雄了吗？")
# 向用户提问并提示他们回答
# input() 会“监听”他们在键盘上输入的内容
# 然后我们使用 upper() 将用户的回答转换为全部大写字母
print("输入 Y/N：")
answer = input()
answer = answer.upper()
# While 循环用于检查答案是否为 "Y"
# 只要 answer 的值不是 "Y"，这个循环就会继续
# 只有当用户输入 "Y" 时，循环才会退出，程序继续执行
while answer != "Y":
    print("抱歉，你必须选择 Y 才能继续！")
    print("选择 Y/N：")
    answer = input()
    answer = (answer.upper())
print("太好了，让我们开始吧！")
```

同样，这是我们最初版本程序中的代码，我们只是将其添加到了新版本中，所以你应该熟悉它的用法。

接下来，我们要添加一些全新的代码。这段新代码的目的是让用户选择他们想要创建的英雄*类型*。我们给他们提供了三个选项：普通英雄、变异英雄或机器人英雄。

```python
# 让用户选择要创建的英雄类型
print("从以下英雄选项中选择：")
print("按 1 选择普通超级英雄")
print("按 2 选择变异超级英雄")
print("按 3 选择机器人超级英雄")
answer2 = input()
```

接下来是一个`if-elif-else`代码块，它将检查用户回答的值——我们将其存储在变量`answer2`中——并做出相应响应。例如，如果用户选择选项 1，则会创建一个普通超级英雄；选项 2，则创建一个变异英雄；以此类推。

以下是该代码块：

```
if answer2=='1':
    # 创建超级英雄对象
    hero = Superhero()
    # 打印创建对象的结果，包括其参数
    print("你创建了一个普通的超级英雄！")
    print("正在生成属性、姓名和超能力。")
    # 制造戏剧效果
    for i in range(1):
        print("...........")
        time.sleep(3)
        print("（嗯……你不会喜欢那个的……）")
    for i in range(2):
        print("...........")
        time.sleep(3)
        print("（快好了……）")
    print(" ")
    print("你的名字是 %s。" % (hero.superName))
    print("你的超能力是：", hero.power)
    print("你的新属性是：")
    print("")
    print("智力：", hero.brains)
    print("力量：", hero.braun)
    print("耐力：", hero.stamina)
    print("智慧：", hero.wisdom)
    print("体质：", hero.constitution)
    print("敏捷：", hero.dexterity)
    print("速度：", hero.speed)
    print("")
elif answer2=='2':
    # 创建变异体对象
    hero2 = Mutate()
    print("正在生成属性、姓名和超能力。")
    # 制造戏剧效果
    for i in range(1):
        print("...........")
        time.sleep(3)
        print("（嗯……你不会喜欢那个的……）")
    for i in range(2):
        print("...........")
        time.sleep(3)
    print("你的名字是 %s。" % (hero2.superName))
    print("你的超能力是：", hero2.power)
    print("你的新属性是：")
    print("")
    print("智力：", hero2.brains)
    print("力量：", hero2.braun)
    print("耐力：", hero2.stamina)
    print("智慧：", hero2.wisdom)
    print("体质：", hero2.constitution)
    print("敏捷：", hero2.dexterity)
    print("速度：", hero2.speed)
    print("")
elif answer2=='3':
    # 创建机器人角色
    hero3 = Robot()
    print("正在生成属性、姓名和超能力。")
    # 制造戏剧效果
    for i in range(1):
        print("...........")
        time.sleep(3)
        print("（嗯……你不会喜欢那个的……）")
    for i in range(2):
        print("...........")
        time.sleep(3)
    print("你的名字是 %s。" % (hero3.superName))
    print("你的超能力是：", hero3.power)
    print("你的新属性是：")
    print("")
    print("智力：", hero3.brains)
    print("力量：", hero3.braun)
    print("耐力：", hero3.stamina)
    print("智慧：", hero3.wisdom)
    print("体质：", hero3.constitution)
    print("敏捷：", hero3.dexterity)
    print("速度：", hero3.speed)
    print("")
else:
    print("你没有选择正确的选项！程序即将自毁！")
```

最后，我们还需要`import time`，否则我们的戏剧效果就无法生效！我们在代码的最顶部，`import random`语句的下方添加它。

### 全新改进版超级英雄生成器 3000 代码！

现在我们已经编写了所有代码片段，让我们确保它们顺序正确。将你的代码与以下代码进行比对，确保一切匹配。然后，多次运行程序，尝试所有选项，看看程序是如何工作的：

# 导入 random 模块，以便我们能够随机生成数字
# 导入 time 模块，用于制造戏剧性的暂停效果
import random
import time

# 创建一个 Superhero 类，它将作为我们创建的任何英雄的模板
class Superhero():
    # 初始化我们的类并设置其属性
    def __init__(self):
        self.superName = superName
        self.power = power
        self.braun = braun
        self.brains = brains
        self.stamina = stamina
        self.wisdom = wisdom
        self.constitution = constitution
        self.dexterity = dexterity
        self.speed = speed

    # 使用 random() 函数为每个属性添加随机值
    braun = random.randint(1,20)
    brains = random.randint(1,20)
    stamina = random.randint(1,20)
    wisdom = random.randint(1,20)
    constitution = random.randint(1,20)
    dexterity = random.randint(1,20)
    speed = random.randint(1,20)

    # 创建一个可能的超能力列表
    superPowers = ['飞行', '超级力量', '心灵感应', '超级速度', '能吃很多热狗', '擅长跳绳']

    # 从 superPowers 列表中随机选择一个超能力
    # 并将其赋值给变量 power
    power = random.choice(superPowers)

    # 创建可能的姓氏和名字列表
    superFirstName = ['神奇', '厉害', '狂犬', '不可思议', '惊人', '像样', '绝妙', '中等偏上', '那家伙', '不太可能']
    superLastName = ['男孩', '男人', '野狗', '猛男', '女孩', '女人', '家伙', '英雄', '麦克斯', '梦想', '猛男', '骏马']

    # 随机生成超级英雄名字
    # 我们通过从两个名字列表中各选一个名字来实现
    # 并将其添加到变量 superName 中
    superName = random.choice(superFirstName)+ " " +random.choice(superLastName)

# 创建 Superhero 的子类，名为 Mutate
# Mutate 英雄的速度属性将获得 +10 的加成。
class Mutate(Superhero):
    def __init__(self):
        Superhero.__init__(self)
        print("你创建了一个变异人！")
        self.speed = self.speed + 10

# 创建 Superhero 的子类，名为 Robot
# Robot 英雄的力量属性将获得 +10 的加成。
class Robot(Superhero):
    def __init__(self):
        Superhero.__init__(self)
        print("你创建了一个机器人！")
        self.braun = self.braun + 10

# 介绍性文字
print("你准备好用超级英雄生成器 3000 来创建一个超级英雄了吗？")

# 向用户提问并提示他们输入答案
# input() 会'监听'他们在键盘上输入的内容
# 然后我们使用 upper() 将用户的答案转换为全大写字母
print("输入 Y/N:")
answer = input()
answer = answer.upper()

# While 循环用于检查答案是否为 "Y"
# 只要 answer 的值不是 "Y"，这个循环就会继续
# 只有当用户输入 "Y" 时，循环才会退出，程序继续执行
while answer != "Y":
    print("抱歉，你必须选择 Y 才能继续！")
    print("选择 Y/N:")
    answer = input()
    answer = answer.upper()

print("太好了，我们开始吧！")

# 让用户选择要创建哪种类型的英雄
print("从以下英雄选项中选择：")
print("按 1 创建普通超级英雄")
print("按 2 创建变异超级英雄")
print("按 3 创建机器人超级英雄")
answer2 = input()

if answer2=='1':
    # 创建 Superhero 对象
    hero = Superhero()
    # 我们打印出创建对象的结果，包括其参数
    print("你创建了一个普通超级英雄！")
    print("正在生成属性、名字和超能力。")
    # 制造戏剧性效果
    for i in range(1):
        print("...........")
        time.sleep(3)
        print("（嗯...你不会喜欢那个的...）")
    for i in range(2):
        print("...........")
        time.sleep(3)
    print("（快好了....）")
    print(" ")
    print("你的名字是 %s。" % (hero.superName))
    print("你的超能力是：", hero.power)
    print("你的新属性是：")
    print("")
    print("智力：", hero.brains)
    print("力量：", hero.braun)
    print("耐力：", hero.stamina)
    print("智慧：", hero.wisdom)
    print("体质：", hero.constitution)
    print("敏捷：", hero.dexterity)
    print("速度：", hero.speed)
    print("")

elif answer2=='2':
    # 创建 Mutate 对象
    hero2 = Mutate()
    print("正在生成属性、名字和超能力。")
    # 制造戏剧性效果
    for i in range(1):
        print("...........")
        time.sleep(3)
        print("（嗯...你不会喜欢那个的...）")
    for i in range(2):
        print("...........")
        time.sleep(3)
    print("你的名字是 %s。" % (hero2.superName))
    print("你的超能力是：", hero2.power)
    print("你的新属性是：")
    print("")
    print("智力：", hero2.brains)
    print("力量：", hero2.braun)
    print("耐力：", hero2.stamina)
    print("智慧：", hero2.wisdom)
    print("体质：", hero2.constitution)
    print("敏捷：", hero2.dexterity)
    print("速度：", hero2.speed)
    print("")

elif answer2=='3':
    # 创建 Robot 角色
    hero3 = Robot()
    print("正在生成属性、名字和超能力。")
    # 制造戏剧性效果
    for i in range(1):
        print("...........")
        time.sleep(3)
        print("（嗯...你不会喜欢那个的...）")
    for i in range(2):
        print("...........")
        time.sleep(3)
    print("你的名字是 %s。" % (hero3.superName))
    print("你的超能力是：", hero3.power)
    print("你的新属性是：")
    print("")
    print("智力：", hero3.brains)
    print("力量：", hero3.braun)
    print("耐力：", hero3.stamina)
    print("智慧：", hero3.wisdom)
    print("体质：", hero3.constitution)
    print("敏捷：", hero3.dexterity)
    print("速度：", hero3.speed)
    print("")

else:
    print("你没有选择正确的答案！程序即将自毁！")

### 本集内容！

在本章中，我们取得了令人难以置信的飞跃，因为我们攻克了可以说是本书所有主题中最难掌握的概念。没错——相比之下，剩下的内容就是一帆风顺了！

作为简要提醒/未来的速查表，以下是本章内容的总结：

*   OOP 代表面向对象编程。

*   面向对象编程是一种实践，我们练习创建可在程序中重复使用的代码。

*   过程式编程涉及编写旨在（大部分情况下）逐行或以线性方式执行的代码。

*   OOP 的核心围绕类、对象和方法展开。

*   类就像一个蓝图或模板。

*   对象是类的一个实例。例如，如果类是房子的蓝图，那么对象就是根据该蓝图建造的实际房子。

*   在类内部使用的函数称为方法。

*   要定义一个类，我们输入


`class Superhero:`

`...一些代码...`

`def`语句用于在类内部定义方法。例如：

`def Fly:`

`...代码...`

*   `__init__(self)`用于初始化一个对象。

*   `self`用于在创建类的实例时引用参数。

*   我们通过将对象赋值给一个变量来定义它，如下所示：

    `hero = Superhero()`

*   类本质上是分层的；我们可以有一个主类（父类），然后是一个子类（子类）。

*   子类继承父类或超类的方法和参数。

*   要定义一个子类，你可以使用如下代码：

    `class Mutate (Superhero)`
