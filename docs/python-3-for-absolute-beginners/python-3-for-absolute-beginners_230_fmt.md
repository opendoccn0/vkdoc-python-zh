# 程序开始

`person1 = Person()` # 创建类的实例

`person1.setName('Mr. Smith')` # 设置名称

`print(person1.getName())` # 获取名称

现在，这个程序做的事情不多，但它确实通过程序代码解释了我们在本章开头概述的内容。为了继续，试试下一个 `Player` 类的例子，它做的事情更多一些。（如果你对 "self" 感到好奇，请稍等，稍后会解释。）

```python
class Player:
    def setName(self, name):
        self.name = name.title()

    def getName(self):
        return self.name

    def setDesc(self, desc):
        self.desc = desc.capitalize()

    def getDesc(self):
        return self.desc
```

下载于 WoweBook.Com

第 9 章 ■ 类

这段代码只是创建了一种名为 `Player` 的对象类型的可能性。你需要创建一个 `Player` 对象并为其分配一些值才能使用它。

```python
player1 = Player()
player1.setName('inkon')
player1.setDesc('short, stocky and mean')
character_sheet = """
Name: {0!s}
Desc: {1!s}
""".format(player1.getName(), player1.getDesc())
print(character_sheet)
```

■ **提示** 我建议使用简短、单数、首字母大写的名词来命名你的类。

这段代码产生以下结果：

```
Name: Inkon
Desc: Short, stocky and mean
```

首先，`player1` 被创建为 `Player` 的一个实例。注意单词 `Player` 后面的空括号。这导致类定义产生一个你可以使用的对象。我使用之前定义的 `setName()` 方法为 `player1` 赋予了一个名称，并使用 `setDesc()` 方法创建了一个描述字符串。这些值可以使用**访问器**方法 `getName()` 和 `getDesc()` 来检索。访问器方法是访问属性的一种手段，按照惯例，以 `get`、`set` 或 `del` 前缀加上属性名来命名方法。到目前为止，我的 `Player` 类型似乎有点像字典，不同之处在于值在创建时会自动大写。在本章后面，我将向你展示如何让你希望的话，让你的新类型表现得完全像字典一样。

## self 是谁？

方法和方法之间的主要区别是这个额外的参数，称为 **self**；`self` 引用回正在执行操作的对象，因此在这个实例中，`self` 指的是 `player1`。

对象的名称以及任何附加参数都会被传递给调用它的任何方法。它也在类定义中使用，用于将值分配给属性。属性就像对象中包含的变量，例如 `self.name`。这些属性可以从对象外部访问（在此实例中为 `player1.name`）。然而，在大多数情况下，你不希望这样访问它们，因为你通常希望使用类方法（如 `setName()` 或 `getDesc()`）来处理或格式化数据。始终使用方法来访问属性是一种良好的实践（请参阅本章后面的“属性”部分）。其思想是，对象应该像一个黑盒——你不需要知道盒子里有什么，只要你了解（或能够找出）它支持哪些方法。这种黑盒方法被称为**封装**。

下载于 WoweBook.Com

第 9 章 ■ 类

■ **提示** 你可以使用内置函数 `dir()` 来了解对象实例支持哪些方法和属性。在此实例中，`dir(player1)` 将返回该对象**命名空间**内可用名称的列表。

## 身份

对象的身份一旦创建就永远不会改变；你可以使用内置的 `id()` 函数查找对象的身份，并使用 `is` 运算符比较两个对象的身份。

```python
>>> player1 = Player()
>>> player2 = Player()
>>> player1 is player2
False
>>> id(player1)
>>> id(player2)
```

`id()` 函数返回一个表示其身份的整数，你可以将其视为其在内存中的位置。每个对象都有不同的 `id()`。

## 确定对象的类型

对象的类型决定了该对象支持的操作和方法，可以使用内置的 `type()` 函数来发现。

```python
>>> type(player1)
<class 'Player'>
```

`type()` 和 `id()` 函数实际上只应用于调查和调试。在程序内部，推荐的做法是尝试你想要使用的方法，看看它是否有效。这被称为**鸭子类型**。其前提是，如果它看起来像鸭子，叫起来也像鸭子，那么在编程中你就可以假定它是鸭子。这种方法使得处理对象变得异常简单；你真正需要考虑的只是你希望对象支持的方法。当你使用自己的自定义类时，你可以根据需要创建必要的方法。

还可以创建特殊的**魔术方法**，这些方法允许你在自定义类中使用标准运算符，如 `+`、`/`、`<` 和 `==`，并且你可以复制其他现有类型（如列表和字典）的行为，从而支持切片表示法、索引和迭代。因此，你可以让自定义对象的行为方式与你已经遇到的内置对象类似。这种让运算符能够处理多种不同形式对象的重载被称为**多态**。

下载于 WoweBook.Com

第 9 章 ■ 类

■ **注意** 显然，如果你要使用的方法不存在，将会出现错误。在第 10 章中，我将向你展示如何在程序运行时捕获和处理异常。

## 命名空间及其必要性

每个对象都有自己的**命名空间**，它由一个字典对象实现。这对于防止名称冲突非常重要。例如，你可能在程序主体中已经有了名为 `name` 和 `desc` 的变量，但它们不会与 `player1.name` 或 `player1.desc` 冲突。方法和属性可以通过在对象名称后跟一个点，再跟上你想要访问的项目名称来访问。

每个名称都引用一个对象。名称通过一种称为**名称绑定**的操作添加到命名空间中。当你首次使用 `=` 运算符给变量赋值，或者导入模块时，就会发生这种情况。该值被称为**绑定**到特定名称，并且每个名称只能引用一个对象，尽管将多个不同名称绑定到同一个对象是完全合法的。

**作用域**定义了名称在代码块中的可见性。每个块都有自己的命名空间。

命名空间的组织方式类似于家谱或目录结构；一个名称在定义它的代码块所包含的任何代码块中都是有效的，但在任何外部代码块中则无效。就像房间中的房间一样，当你进入一个空间时，你可以看到里面的所有东西，但不再感知到外面的任何东西。

因此，最外层的作用域是全局的；在最外层作用域中定义的名称将在程序世界中的任何位置被识别，只要这些名称没有在子程序中被赋予不同的值而变得*被遮蔽*。此规则的一个例外是，在类定义内部定义的名称不会扩展到该类包含的任何方法中；你必须在类定义中通过 `self` 来引用它们。一个代码块可见的所有作用域的集合称为该块的**环境**。

类属性引用首先在类的直接作用域中查找。当在那里找不到属性名称时，属性搜索会继续在基类中进行。如果根本找不到名称，则会引发 `NameError` 异常。如果该名称引用了一个尚未绑定的局部变量，则会引发 `UnboundLocalError` 异常。

## 何时应该使用类？

你可能会经常发现自己编写多个函数来操作相似的全局变量集合。

如果该函数不用于任何其他数据结构，并且这些变量可以组合成单个对象的各个方面，那么创建一个类可能是可行的方法。在 `rpcombat.py` 的原始版本（首次出现在第 5 章）中，大部分操作涉及操作一个包含每个角色特定变量集合的字典。创建一个名为 `Player` 的新类型对象可能会简化事情，该对象管理自己的**状态**：也就是说，它操作自己的属性，并为其他对象提供与其属性交互的方式。

可供使用的属性和方法的组合被称为对象的**接口**。`rpcombat.py` 中的许多函数可以进一步抽象，以便它们被封装在 `Player` 类中。这意味着程序的其余部分只需要关心对象接口中可用的方法，而 `Player` 对象的内部工作方式则保持不可见。

另一种确定你需要哪些类的方法是通读应用程序的原始需求陈述。名词可能暗示潜在的类；动词可能暗示方法；而规范中的形容词可能暗示属性。`rpcombat.py` 的原始规范是 *“用户必须能够生成多个角色档案，为这些角色装备合适的武器，并模拟角色之间的肉搏战。”* 表 9-1 分解了 `rpcombat.py` 的规范，尽管请注意在这种情况下没有相关的形容词。

***表 9-1.** rpcombat.py 规范分解*

**名词 动词 形容词**

用户 生成

角色档案

装备

战斗

武器

这种分析非常清楚地表明了需要做什么。我将把用户和角色合并为`Player`，因此每个`Player`需要一个`generate()`方法和一个`equip()`方法，此外还需要能够战斗（参见清单 9-1）。在规范中，战斗发生在玩家之间，因此每个玩家都需要类似`attack()`和`defend()`的方法。我们在第 5 章中的原始档案是一个包含以下内容的字典：`{'Name':"", 'Desc':"", 'Gender':"", 'Race':"", 'Muscle':0, 'Brainz':0, 'Speed':0, 'Charm':0, 'life':0, 'magic':0, 'prot':0, 'gold':0, 'inventory':[]}`，因此这些将成为`Player`的属性。用户故事或用例也有助于完善你的设计。逐步检查每个案例，确保所有需求都在你的新类规范中得到覆盖。

**清单 9-1.** 创建`Player`类

```python
class Player:

    def setName(self, name):
        self.name = name.title()

    def getName(self):
        return self.name

    def setDesc(self, desc):
        self.desc = desc.capitalize()

    def getDesc(self):
        return self.desc

    def setGender(self, gender):
        gender = gender.lower()
        if gender.startswith('f'):
            self.gender = 'female'
        elif gender.startswith('m'):
            self.gender = 'male'
        else:
            self.gender = 'neuter'

    def getGender(self):
        return self.gender

    def setRace(self, race):
        race = race.capitalize()
        if race.startswith('P'):
            self.race = 'Pixie'
        elif race.startswith('V'):
            self.race = 'Vulcan'
        elif race.startswith('G'):
            self.race = 'Gelfling'
        elif race.startswith('T'):
            self.race = 'Troll'
        else:
            self.race = 'Goblin'

    def getRace(self):
        return self.race

    def setMuscle(self):
        self.muscle = roll(33,3)

    def getMuscle(self):
        return self.muscle

    def setBrainz(self):
        self.brainz = roll(33,3)

    def getBrainz(self):
        return self.brainz

    def setSpeed(self):
        self.speed = roll(33,3)

    def getSpeed(self):
        return self.speed

    def setCharm(self):
        self.charm = roll(33,3)

    def getCharm(self):
        return self.charm

    def setLife(self):
        self.life = int((self.getMuscle() + (self.getSpeed()/2) + roll(49,1))/2)
        if 0 < self.life < 100:
            pass
        else:
            self.life = int(roll(33,3))

    def getLife(self):
        return self.life

    def setMagic(self):
        self.magic = int((self.getBrainz() + (self.getCharm()/2) + roll(49,1))/2)
        if 0 < self.magic < 100:
            pass
        else:
            self.magic = int(roll(33,3))

    def getMagic(self):
        return self.magic

    def setProt(self):
        self.prot = int((self.getSpeed() + (self.getBrainz()/2) + roll(49,1))/2)
        if 0 < self.prot < 100:
            pass
        else:
            self.prot = int(roll(33,3))

    def getProt(self):
        return self.prot

    def setGold(self):
        self.gold = int(roll(40,4))

    def getGold(self):
        return self.gold

    def setInv(self):
        self.inv = []

    def getInv(self):
        return ", ".join(self.inv)

    def generate(self):
        """角色扮演角色生成器

        不接受任何参数

        返回一个新的 Player 对象

        """
        print()
        print("新的 [测试] 角色")
        print()
```