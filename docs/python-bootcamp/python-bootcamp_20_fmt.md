# 11. 继承

你不需要每次都从头开始建模一个类。相反，你可以考虑一个已有的类，并通过继承创建它的特化版本。继承的主要目的是促进代码复用并消除冗余。它还展示了子类如何获取其父类的特性（或特征）。本章将重点讨论这一主题。

## 基本概念与术语

让我们通过一些示例来理解这个概念。假设你已经有一个 `Vehicle` 类来表示世界上的任何车辆。随后，你需要设计一个 `Bus` 类来表示世界上的任何公交车。然而，你知道公交车不过是车辆的一种特殊类型。因此，与其从头设计，不如创建一个 `Vehicle` 的特化版本，并将其命名为 `Bus`。这样做可以减少输入量，并避免程序中大量重复的代码。

开发者可能会用不同的名称来指代已有类和新创建的特化类。在我们的示例中，由于 `Bus` 类（新类）派生自 `Vehicle` 类（已有类），因此 `Vehicle` 类被称为**父类**、**基类**或**超类**（C# 程序员常称父类为基类，而 Java 程序员则称之为超类），而 `Bus` 类被称为**子类**或**派生类**。

> **注意**
> 继承体现了 **IS-A**（是一种）关系。请注意，在我们的示例中，公交车**是一种**车辆，但反过来则不一定成立。

在编码时，你将父类放在层次链中比派生类高一级的位置。然后，你可以在派生类中添加或修改功能（方法）。当你在子类中修改父类的功能时，可以说“我正在子类中**重写**该功能”。理想情况下，这些修改应当有意义，并且不应改变原有的架构。

在某些场景下，派生类可以不替换父类的特定功能，而是**扩展**该功能。如何做到呢？它可以在为该功能添加新内容之前，先调用基类的功能。别担心！稍后你将看到代码示例。

> **要点记忆**
> 通过继承，你无需从头编写代码。相反，你可以创建父类的特化版本，并使用父类的属性和方法。子类可以使用父类的任意数量的属性或方法，也可以定义自己的新属性和新方法。

## 继承的类型

继承有多种类型。让我们逐一了解。

### 单继承

在继承的最简单形式中，一个子类派生自一个父类。在上一章（第 10 章）的演示 10.3 中，你看到了以下类：

```python
class Student:
    """ 这是一个用于建模学生的简单类 """
    def __init__(self,name,roll_number):
        self.name=name
        self.roll_number=roll_number
        self.institution="St. Stephen's"
    def describe(self):
        """ 一个描述学生的简单方法。"""
        print(f"Name: {self.name}")
        print(f"Roll number: {self.roll_number}")
        print(f"Institution: {self.institution}")
```

我们知道，在大学或学院中，学生可以注册到不同的院系。**因此，让我们建模一个场景：除了之前的信息外，你还需要打印学生所属的院系。** 下图（图 11-1）将帮助你可视化该模型。

![流程图展示了"Student"和"Department"之间的关系。一个箭头从"Department"指向"Student"，表示方向性流动或依赖关系。](img/640182_1_En_11_Fig1_HTML.jpg)

图 11-1 单继承

#### 理解 `super` 调用

在接下来的程序中，你将看到 `super` 方法的使用。它允许你调用父类的方法。例如，请看以下代码：

```python
class Department(Student):
    def __init__(self, name, roll_number, dept):
        """ 初始化父类属性。 """
        super().__init__(name, roll_number)
        self.dept=dept
```

这段代码告诉我们以下几点：

*   `Department` 类继承自 `Student` 类。

*   在初始化特化属性 `dept` 之前，它先初始化了 `Student` 类的其他属性（`name` 和 `roll_number`）。

现在，你应该不难理解下面的程序了。

#### 演示 11.1

由于 `Student` 类没有变化，为避免重复，此处不再展示。现在让我们关注新的代码段：

```python
# Student 类没有变化
class Department(Student):
    def __init__(self, name, roll_number, dept):
        super().__init__(name, roll_number)
        self.dept=dept
    def describe(self):
        """ 一个描述学生的特化方法。"""
        super().describe()
        print(f"Department: {self.dept}")

# 从 Student 类创建两个对象
sam= Department("Sam", 1,"Physics")
kate= Department("Kate", 2,"Computer Science")

# 显示学生详细信息
sam.describe()
print("*"*10)
kate.describe()
```

#### 输出

这次，执行程序后，你将能够看到院系信息：

```
Name: Sam
Roll number: 1
Institution: St. Stephen's
Department: Physics
**********
Name: Kate
Roll number: 2
Institution: St. Stephen's
Department: Computer Science
```

#### 分析

除了初始化父类属性外，`Department` 类还重写了父类的 `describe()` 方法。这就是为什么你能够看到学生详细信息以及院系信息的原因。

#### 问答环节

**问 11.1 方法覆盖是什么意思？**

请注意，父类（`Student`）和子类（`Department`）都包含同名方法：`describe()`。从编程角度来说，当子类重新定义父类的方法时，我们称之为方法覆盖。

**问 11.2 为什么你选择覆盖 `describe` 方法，而不是定义一个新方法？**

当描述相似的行为时，这样做更有意义。因此，执行以下代码是没有问题的：

```python
sam= Student("Sam", 1)
sam.describe()
sam= Department("Sam", 1,"Physics")
sam.describe()
```

然而，如果你使用一个特定于 `Department` 类的不同方法名，那么 `Student` 类的实例将无法调用该方法。

**问 11.3 如果能解释一下上一个回答的最后一行，会很有帮助。**

让我们在 `Department` 类中添加以下方法：

```python
def show_elective_paper(self,subject):
    """ 一个专门用于提及选修课的方法。"""
    print(f"{self.name} 已将 {subject} 选为选修课。")
```

现在，以下代码可以正常工作：

```python
sam= Department("Sam", 1,"Physics")
sam.show_elective_paper("Nuclear Physics")
```

**但是，以下代码将无法工作：**

```python
sam= Student("Sam", 1)
sam.show_elective_paper("Nuclear Physics") # 错误
```

这是因为 `show_elective_paper` 方法在 `Student` 类中不可用。

**问 11.4 在我看来，我可以避免使用 `super` 调用。例如，在演示 11.1 中，如果你将 `super().__init__(name, roll_number)` 这一行替换为 `Student.__init__(self,name, roll_number)`，你可以得到相同的输出。这样对吗？**

这不是标准做法，从长远来看也不合适。因为你硬编码了继承的类名，将来重构代码可能会变得困难（你可能需要重构代码以适应设计或继承层次结构的变化，原因多种多样）。

这就是为什么专业程序员更喜欢在他们的代码中调用 `super` 函数。这种方法促进了间接性，因为我们不需要显式地提及委托类。

### 多重继承

在多重继承的情况下，一个子类可以从多个父类派生。这里有一个示例图（见图 11-2）供你参考。

![流程图描绘了家庭关系。顶部有两个分别标注为“父亲”和“母亲”的矩形。箭头从“父亲”和“母亲”指向底部标注为“孩子”的矩形，表示亲子关系。](img/640182_1_En_11_Fig2_HTML.jpg)

图 11-2 多重继承

像 C# 和 Java 这样的编程语言不直接支持多重继承（通过类），以避免歧义和复杂性。这些语言使用不同的机制来处理这种情况（你需要理解接口）。然而，Python 允许这样做。让我们讨论一下 Python 如何处理多重继承可能带来的挑战。

#### 演示 11.2

首先，执行以下程序，并分析输出：

```python
class Father:
    def describe(self):
        print("父亲是一名雇员。")
class Mother:
    def describe(self):
        print("母亲是一名家庭主妇。")
class Child(Father,Mother):
    def describe(self):
        print("孩子是一名学生。")
child=Child()
child.describe()
```

#### 输出

该程序将产生以下输出：

```
孩子是一名学生。
```

#### 分析

让我们将 `Child` 类中的 `describe` 方法替换为 `pass` 语句，如下所示：

```python
class Child(Father,Mother):
    # def describe(self):
    #     print("孩子是一名学生。")
    pass
```

并再次执行程序。当语法上需要一条语句，但你的程序不需要执行任何操作时，你可以使用 `pass` 语句。你可以将其视为一个占位符，将来可以用代码块替换。这次，你将看到以下输出：

```
父亲是一名雇员。
```

#### 方法解析顺序

现在让我问你：为什么你会看到这个输出？这个输出是随机的吗？或者为什么你在输出中没有看到“`母亲是一名家庭主妇。`”这一行？要回答这些问题，你需要理解方法解析顺序（MRO）。简单来说，它是 Python 在继承层次结构中搜索方法的顺序。基本方案是**深度优先，从左到右**。

注意要点

如果你有以下代码

```python
class DerivedClassName(Base1, Base2, Base3):
    <statements>
```

官方文档（[`https://docs.python.org/3/tutorial/classes.html#inheritance`](https://docs.python.org/3/tutorial/classes.html%2523inheritance)）指出：

*在大多数情况下，对于最简单的例子，你可以将搜索从父类继承的* *属性* *的过程视为深度优先、从左到右，并且在层次结构存在重叠时，不会在同一个类中搜索两次。因此，如果在 `DerivedClassName` 中找不到某个属性，它会在 `Base1` 中搜索，然后（递归地）在 `Base1` 的基类中搜索，如果在那里也找不到，则会在 `Base2` 中搜索，依此类推。*

关于这个主题有很多文章/博客，但我建议你先阅读 Guido 的帖子：[`https://python-history.blogspot.com/2010/06/method-resolution-order.html`](https://python-history.blogspot.com/2010/06/method-resolution-order.html)。

为了说明这一点，在我们的程序中，当你使用 `child.describe()` 这一行时：

*   首先，它会在 `Child` 类中搜索 `describe` 方法（因为 `child` 是一个 `Child` 类对象）。

*   如果找不到，它将在父类中搜索。然而，在我们的例子中，`Child` 类有两个父类，名为 `Father` 和 `Mother`。遵循“**深度优先，从左到右**”的规则，它将开始在 `Father` 内部搜索 `describe` 方法。如果在 `Father` 类中找不到该方法，它将在 `Mother` 类中搜索该方法。

你也可以通过执行 `print(Child.mro())` 这一行来验证这一说法，它将打印输出：

```
[<class '__main__.Child'>, <class '__main__.Father'>, <class '__main__.Mother'>, <class 'object'>]
```

#### 问答环节

**问 11.5 有没有办法改变搜索顺序？例如，如果在 `Child` 类中找不到 `describe` 方法，我希望在检查 `Father` 类之前先检查 `Mother` 类。**

你可以将 `class Child(Father,Mother)` 这一行替换为以下内容：

```python
class Child(Mother,Father):
```

以满足你的需求。你可能还会注意到，在此更改之后，`print(Child.mro())` 将打印以下内容：

```
[<class '__main__.Child'>, <class '__main__.Mother'>, <class '__main__.Father'>, <class 'object'>]
```

**问 11.6 为什么我在之前的输出中看到了 `<class 'object'>`？**

它是类层次结构中的最终父类。你可以通过研究 `builtins.py` 来验证这一点。在那里，你还会看到以下文档：

```python
class object:
    """
    类层次结构的基类。
    当被调用时，它不接受任何参数，并返回一个
    没有实例属性且无法赋予任何属性的新无特征实例。
    """
    # 其余部分未显示
```

### 探究 super 调用

值得注意的是，`super` 调用并不会直接跳转到对象的父类；它会将控制权传递给对象 MRO（方法解析顺序）中的下一个元素。如何验证这一点？让我们运行以下程序。

#### 演示 11.3

为了讨论这个话题，我引入了一个名为 `Grandfathers` 的新类。`Father` 和 `Mother` 类都继承自该类。其余代码与之前的演示几乎相同，只是这次 `Father` 类的 `describe` 方法进行了 `super` 调用，而 `Mother` 类的 `describe` 方法没有进行此类调用。以下是完整程序：

```python
class Grandfathers:
    def describe(self):
        print("Both grandfathers are artists.")
class Father(Grandfathers):
    def describe(self):
        print("The father is an employee.")
        super().describe()
class Mother(Grandfathers):
    def describe(self):
        print("The mother is a housewife.")
class Child(Father,Mother):
    pass
child=Child()
child.describe()
print(Child.mro())
```

#### 输出

该程序将产生以下输出：

```
The father is an employee.
The mother is a housewife.
[<class '__main__.Child'>, <class '__main__.Father'>, <class '__main__.Mother'>, <class '__main__.Grandfathers'>, <class 'object'>]
```

#### 分析

这次，输出结果很有趣。由于 `Child` 类没有 `describe` 方法，控制权需要在其父类（`Father` 和 `Mother`）中搜索该方法。然而，根据 MRO，它先搜索 `Father` 类，然后才搜索 `Mother` 类，最终找到了该方法并显示了内容。因此，理解输出的第一行没有问题。

**然而，输出中的第二行很有趣**：请注意，从 `Father` 类发出的 `super` 调用并没有跳转到其父类 `Grandfathers`；相反，它跳转到了 `Mother` 类。为什么？再次查看 MRO，你就会明白这是预期的行为。

你可能还会注意到，`Mother` 类的 `describe` 方法没有再进行任何 `super` 调用；因此，`child.describe()` 的调用不会再产生任何输出。

`然而，如果你在 Mother 类的 describe 方法中添加一个 super 调用，如下所示（添加了粗体行）`

```python
class Mother(Grandfathers):
    def describe(self):
        print("The mother is a housewife.")
        super().describe()
```

你将看到以下输出（注意粗体部分的变化）：

```
The father is an employee.
The mother is a housewife.
Both grandfathers are artists.
[<class '__main__.Child'>, <class '__main__.Father'>, <class '__main__.Mother'>, <class '__main__.Grandfathers'>, <class 'object'>]
```

通过查看 MRO，你知道这次新的 `super` 调用应该从 `Mother` 类跳转到 `Grandfathers` 类。因此，没有混淆之处！

记住要点

现在你明白了，`super` 调用不一定跳转到对象的父类；它会将控制权传递给对象 MRO 中的下一个元素。

### 层次继承

在层次继承中，多个子类可以从一个父类派生。例如，你知道公交车是一种交通工具。同样，火车是另一种交通工具。因此，你可以通过从 `Vehicle` 类派生来设计一个 `Bus` 类和一个 `Train` 类。这里有一个示例图供你参考（见图 11-3）。

![流程图展示了交通工具的分类。顶部标有“Vehicle”的方框分支为两个类别：“Bus”和“Train”。箭头将“Vehicle”方框连接到“Bus”和“Train”方框，表示层次关系。](img/640182_1_En_11_Fig3_HTML.jpg)

图 11-3

层次继承

### 多层继承

在多层级继承中，一个子类从一个父类派生，而该父类又从另一个父类派生。换句话说，子类有一个“祖父类”。例如，“`货物列车`”不同于“`客运列车`”，但它们都满足`火车`的基本标准，而火车本身又是一种交通工具。为了设计这个场景，你可以从一个`Vehicle`类开始。然后创建一个名为`Train`的子类，它从`Vehicle`类派生。最后，你可以派生一个子类，比如`GoodsTrain`或`PassengerTrain`，它从`Train`类派生。这里有一个示例图（见图 11-4）供你参考。

![流程图展示了层次关系。图表由三个矩形框组成，通过向上的箭头连接。底部的框标有“GoodsTrain”，连接到中间的框“Train”，再进一步连接到顶部的框“Vehicle”。该流程图表示从具体到一般的分类或归类过程。](img/640182_1_En_11_Fig4_HTML.jpg)

图 11-4

多层继承

### 混合继承

还有另一种类型的继承，称为混合继承。它是两种或多种继承类型的组合。

注意要点

如果你能建模单继承和多继承，那么建模其他类型（如层次继承或多层继承）应该不会有任何困难。同样的评论也适用于建模混合继承。我把这些练习留给你。如果你在实现这些概念时仍然遇到任何困难，可以参考本章的练习 E11.3 和 E11.4。

## 私有变量和方法

如果你熟悉 Java、C#、C++ 等面向对象编程语言，你会注意到公有、私有和受保护变量（和方法）的使用。如果不熟悉，让我用简单的例子给你解释一下。

想想你的 ATM 卡或信用卡凭证。你不会与任何人分享这些信息。这些是你的私有数据。

你必须将这些卡放在外人不知道的地方。然而，你的配偶可能知道这些卡以及你存放它们的地方。你可以把这个地方视为你卡片的受保护区域。在像 Java 这样的编程语言中，除了包含该变量的类本身，子类也可以访问受保护的变量（和方法）。简单来说，你将可见性扩展到一定程度，但不是对所有人。

另一方面，任何人都可以访问公有信息。例如，报纸上的广告或医院公告牌上列出的探视时间代表公有数据。在编程中，公有数据具有最大的可见性。

### Python 有私有变量吗？

在 Java、C# 或 C++ 中，声明一个变量是 `public`、`private` 还是 `protected` 非常简单。例如，你可以使用关键字“`private`”来声明一个私有变量。然而，**Python 并没有真正的私有变量**。官方文档 [9. 类 – Python 3.13.3 文档](https://docs.python.org/3/tutorial/classes.html) 指出：

> 在 Python 中，不存在除了对象内部之外无法访问的“私有”实例变量。

有趣的是，这个链接也承认在某些场景下我们可能需要类私有成员。如何处理这些情况？官方文档 [6. 表达式 – Python 3.13.3 文档](https://docs.python.org/3/reference/expressions.html%2523private-name-mangling) 指出：

> 当一个在类定义中出现的标识符以两个或更多下划线字符开头，并且不以两个或更多下划线结尾时，它被视为该类的私有名称。

一旦你按照这个建议将变量（或方法）标记为私有，你就无法以常规方式访问该变量（或方法）。

现在你找到线索了！**你可以在类似上下文中使用下划线来获得接近私有变量概念的行为。** 让我们通过一个例子来检验这一点。

如果你执行以下代码

```
class Person:
    def __init__(self,name):
        self.name=name
        self.designation= "Teacher"
        self.__salary = 10000.5  # 行为类似于私有变量
amit=Person("Amit")
print(amit.name) # 正常
print(amit.designation) # 正常
```

你会看到以下输出，这并不意外：

```
Amit
Teacher
```

然而，如果你编写以下代码

```
print(amit.__salary) # 错误
```

你会看到以下内容：

```
AttributeError: 'Person' object has no attribute '__salary'
```

### 访问私有数据

那么，你如何访问`__salary`属性呢？让我向你展示一些方法：

你可以在`Person`类内部引入一个能够访问`__salary`属性的方法。示例如下：

```
def display_salary(self):
    print(f"{self.name} earns ${self.__salary} per month.")
```

现在，代码`amit.display_salary()`可以在输出中显示所需信息：`Amit earns $10000.5 per month.`

**还有一种替代方法！** `官方文档` [9. 类 – Python 3.13.3 文档](https://docs.python.org/3/tutorial/classes.html) `指出：`

> 由于类私有成员有一个有效的用例（即避免名称与子类定义的名称冲突），因此对此类机制提供了有限的支持，称为**名称修饰**。任何形式为 `__spam`（至少两个前导下划线，至多一个尾随下划线）的标识符在文本上都会被替换为 `_classname__spam`，其中 `classname` 是当前类名，并去掉了前导下划线。

现在你明白了，你也可以使用以下代码

```
print(amit._Person__salary)
```

来显示 Amit 的薪水。让我们通过下面的演示来回顾所有这些概念。

#### 演示 11.4

现在我提供一个带有辅助注释的完整演示。如果你取消注释相应的代码，将会出现错误。我保留它们供你参考：

```
class Person:
    def __init__(self,name):
        self.name =name
        self.designation = "Teacher"
        self.__salary = 10000.5  # 行为类似于私有变量
    def display_salary(self):
        print(f"{self.name} earns ${self.__salary} per month.")
amit=Person("Amit")
print(amit.name) # 正常
print(amit.designation) # 正常
# print(amit.__salary) # 错误
amit.display_salary() # 正常
print(amit._Person__salary) # 也正常
```

#### 输出

以下是输出结果：

```
Amit
Teacher
Amit earns $10000.5 per month.
10000.5
```

#### 问答环节

**Q11.7 名称修饰有什么帮助？**

它有助于避免父类与其派生类之间的名称冲突。特别是，它帮助你的子类重写方法，而不会破坏类内部的方法调用。

**Q11.8 你能给我展示一个解释上一条回答最后一行的程序吗？**

`考虑以下程序（你可以从 Apress 网站下载` **ch10_understanding_name_mangling.py**），其中父类和派生类都包含一个名为`display`的方法：

```
class Parent:
    def __init__(self):
        print("Invoking the display method...")
        self.display()
    def display(self):
        print("The parent.display is called.")
class Child(Parent):
    def display(self):
        print("The child.display is called.")
child=Child()
```

如果你执行这个程序，你会看到以下输出：

```
Invoking the display method...
The child.display is called.
```

请注意，由于`Child`类没有构造函数，控制权会到达父类构造函数。然而，父类构造函数调用了派生类的`display`方法，尽管它本应调用自己的`display`方法（注意父类中的代码是`self.display()`）。

现在对`Parent`类进行一些修改，如下所示：

```
class Parent:
    def __init__(self):
        print("Invoking the display method...")
        # self.display()
        self.__display()
    def display(self):
        print("The parent.display is called.")
    __display=display
# 其余代码没有变化
```

执行修改后的程序后，你会看到以下输出：

```
Invoking the display method...
The parent.display is called.
```

你可以看到，这次`Parent`类的`display`方法是从`Parent`类构造函数中调用的，这意味着现在“类内部方法调用”没有被破坏。

你可能还会注意到，目前子类实例无法使用以下代码行调用父类的`display`：

```
child.__display()  # 错误
```

**作者注：** 尽管名称修饰是一个庞大而复杂的话题，但我希望给你一个概述。通常，修饰规则的设计是为了避免意外。你可以在网上找到许多关于此话题的讲座。如果感兴趣，你可以去学习那些讲座。不过，我建议你访问在线链接[`https://www.youtube.com/watch?v=0hrEaA3N3lk`](https://www.youtube.com/watch%253Fv%253D0hrEaA3N3lk)来探索与此相关的一些有趣案例。通常，为了简化问题，我会尽量避免在代码中使用双下划线前缀。

## 最终思考

继承无疑是有帮助的。然而，滥用继承并创建不相关的层次结构也是可能的。此外，将系统分解成许多小片段，可能会使集成和测试过程复杂化。随着你学习更多知识，你也会发现，在许多不同的场景中，特别是当你研究设计模式时，“has-a”关系（组合）比“is-a”关系（继承）更能为你服务。尽管存在这些挑战，继承仍有其重要性和实用性。没有人可以忽视这个事实！

## 总结

本章为你概述了继承，并回答了以下问题：

*   继承在面向对象编程中如何帮助你？
*   继承有哪些不同类型？如何实现它们？
*   什么是方法重写？
*   Python 中的方法解析顺序（MRO）是什么？
*   Python 中的名称修饰是如何工作的？

## 练习 11

**E11.1 你能预测以下代码段的输出吗？**

```
class Vehicle:
    def __init__(self):
        print("A vehicle is created.")
class Bus(Vehicle):
    def __init__(self):
        super().__init__()
        print("A bus is created.")
vehicle=Bus()
```

**E11.2 如果你在上一题（E11.1）中注释掉`super().__init__()`这一行，输出会是什么？**

**E11.3 你能预测以下代码段的输出吗？**

```
class Grandfather:
    def __init__(self,grandfather):
        print(f"Grandfather: {grandfather}")
class Father(Grandfather):
    def __init__(self, father, grandfather):
        super().__init__(grandfather)
        print(f"Father: {father}")
class Child(Father):
    def __init__(self,name,father,grandfather):
        super().__init__(father,grandfather)
        print(f"Child: {name}")
jack=Child("Jack","Robert","Smith")
```

**E11.4 你能预测以下代码段的输出吗？**

```
class Car:
    def __init__(self):
        print("It is a car.")
class ElectricCar(Car):
    def __init__(self):
        super().__init__()
        print("It uses an electric motor. ")
class DieselCar(Car):
    def __init__(self):
        super().__init__()
        print("It uses a diesel engine. ")
first_car= ElectricCar()
print("-"*10)
second_car= DieselCar()
```

**E11.5 你能预测以下代码段的输出吗？**

```
class Quadrilateral:
    def show(self):
        print("I am a quadrilateral.")
class Parallelogram(Quadrilateral):
    def show(self):
        print("I am a parallelogram.")
shape=Parallelogram()
shape.show()
```

**E11.6 你能预测以下代码段的输出吗？**

```
class Parent:
    pass
class Child(Parent):
    def display(self):
        print("Child.display")
parent=Parent()
parent.display()
```

**E11.7 你能预测以下代码段的输出吗？**

```
class A:
    def display(self):
        print("A.display")
class B(A):
    def display(self):
        print("B.display")
        super().display()
class C(A):
    def display(self):
        print("C.display")
class D(C, B):
    pass
d=D()
d.display()
print(D.mro())
```

**E11.8 预测当你在上一题（E11.7）中使用以下`D`类的定义时的输出：**

```
class D(B,C):
    pass
```

**E11.9 你能预测以下代码段的输出吗？**

```
class Calculator:
    def sum(self,a,b):
        return a+b
class AdvancedCalculator(Calculator):
    def sum(self, a, b,c):
        return a+b+c
calc = AdvancedCalculator()
print(f"2 + 3.5 + 7 = {calc.sum(2,3.5,7)}")
print(f"2 + 3.5 = {calc.sum(2,3.5)}")
```

**E11.10 给定以下代码**

```
class A:
    a=1
    _b=2
    __c=3
    __d_=4
    __e__=5
```

**你能指出以下代码段中的错误行吗？**

```
object1=A()
print(object1.a)
print(object1._b)
print(object1.__c)
print(object1._A__c)
print(object1.__d_)
print(object1._A__d_)
print(object1.__e__)
```

**E11.11 你能预测以下代码段的输出吗？**

```
class Parent:
    def show(self):
        return "Parent.show"
    __show=show
class Child(Parent):
    def show(self):
        return "Child.show"
child=Child()
print(child.show())
print(child._Parent__show())
```

### 练习 11 答案

以下是本章练习的参考答案集。

#### E11.1

该程序将产生以下输出：

```
A vehicle is created.
A bus is created.
```

#### E11.2

由于你没有在派生类构造函数中使用`super`调用，这次你将看到以下输出：

```
A bus is created.
```

#### E11.3

该程序展示了一个多层继承的例子。以下是输出：

```
Grandfather: Smith
Father: Robert
Child: Jack
```

#### E11.4

该程序展示了一个层次继承的例子。以下是输出：

```
It is a car.
It uses an electric motor.

It is a car.
It uses a diesel engine.
```

请注意，当你创建一个`ElectricCar`实例时，它不提供任何关于柴油车的信息。同样，当你创建一个`DieselCar`实例时，它也不提供任何关于电动汽车的信息。

#### E11.5

如果你理解了方法重写，理解以下输出就不会有任何困难：

```
I am a parallelogram.
```

#### E11.6

你将看到以下错误：

```
AttributeError: 'Parent' object has no attribute 'display'
```

**解释**：在 Q11.3 中，你已经看到父类对象无法访问子类特有的方法。同样的概念也适用于此。换句话说，派生类可以访问父类的特性，但反之则不然。

#### E11.7

如果你理解了方法解析顺序（MRO），理解以下输出就不会有任何困难：

```
C.display
[, , , , ]
```

**解释**：请注意，`D` 类本身没有 `display` 方法。因此，控制流需要在其父类（`C` 和 `B`）中搜索此方法。然而，根据 MRO，它在 `B` 类之前搜索了 `C` 类，并最终找到了该方法并显示了内容。

#### E11.8

如果你理解了方法解析顺序（MRO），理解这次程序将产生以下输出就不会有任何困难：

```
B.display
C.display
[, , , , ]
```

**附加说明：** 然而，如果你在此程序中按如下方式重新定义 `C` 类（添加了粗体行）

```
class C(A):
    def display(self):
        print("C.display")
        super().display()
```

你将看到以下输出（注意粗体部分的变化）：

```
B.display
C.display
A.display
[, , , , ]
```

通过查看 MRO，你知道这次 `super` 调用应该被移动到 `A` 类。

#### E11.9

你知道 Python 不支持方法重载。因此，程序的最后一行将引发错误。以下是供你参考的示例输出：

```
2 + 3.5 + 7= 12.5
Traceback (most recent call last):
  File "E:\MyPrograms\PythonBootcamp\chapter11\ch11_e09.py", line 11, in <module>
    print(f"2+3.5= {calc.sum(2,3.5)}") # Error
          ~~~~~~~~~^^^^^^^
TypeError: AdvancedCalculator.sum() missing 1 required positional argument: 'c'
```

但是，你可以通过在子类（`AdvancedCalculator`）中按如下方式重新定义 `sum` 方法来提供一种变通方法：

```
def sum(self, a, b, c=0):
    return a+b+c
```

做出此更改后，程序可以无问题地执行并产生以下输出：

```
2 + 3.5 + 7= 12.5
2 + 3.5 = 5.5
```

你可以通过使此 `sum` 方法能够处理可变数量的参数来使其更好，如下所示：

```
def sum(self, *numbers):
    total=0
    for number in args:
        total += number
    return total
```

#### E11.10

错误行已用粗体标出。对于其余行，相应的输出显示在内联注释中：

```
print(object1.a) # 输出 1
print(object1._b) # 输出 2
print(object1.__c) # 错误
print(object1._A__c) # 输出 3
print(object1.__d_) # 错误
print(object1._A__d_) # 输出 4
print(object1.__e__) # 输出 5
```

#### E11.11

该程序将显示以下输出：

```
Child.show
Parent.show
```

## 案例研究

让我们尝试为以下案例研究制定解决方案。

### CS11.1 问题陈述

让我们创建一个动物层次结构并描述它们。首先，在层次结构的顶部创建一个 `Animal` 类。假设该类有两个属性，名为 `type` 和 `sound`。为了描述动物的行为，我们也在该类中创建一个名为 `describe` 的方法。

一旦 `Animal` 类准备就绪，从中派生出两个类，名为 `Dog` 和 `Tiger`，并更新属性以及行为。现在从每个特化类中创建一个实例并显示详细信息。以下是供你参考的示例输出：

```
Dogs are domestic animals.
They prefer barking.
Tigers are wild animals.
They prefer roaring.
```

### CS11.2 问题陈述

创建一个能够设计计算机科学课程的应用程序，该课程可因院校而异。以下是相关假设：

*   课程包含三个科目。其中两个科目是所有院校共有的。我们假设这两个科目是数学和人工智能。然而，第三个科目是选修课，可因院校而异。

*   在初始化课程时，用户需要提供院校名称以及选修课名称。为减少代码量，你可以假设无需考虑无效的用户输入。

以下是一个示例输入：

```
Enter the institution name: St. Stephens College
Enter the elective paper: Python Programming
```

以下是一个示例输出：

```
**********
Institution name: St. Stephens College
Computer science course includes:
1:Mathematics.
2:Artificial Intelligence.
3:Python Programming
**********
```

## 示例实现

让我们看看示例实现。

### CS11.1 实现

以下是一个示例实现：

```
class Animal:
    def __init__(self):
        self.type = "unknown"
        self.sound = "unknown"
    def describe(self):
        print(f"Different animals make different sounds.\n")
class Dog(Animal):
    def __init__(self):
        self.type = "domestic"
        self.sound = "barking"
    def describe(self):
        print(f"Dogs are {self.type} animals. ")
        print(f"They prefer {self.sound}.\n")
class Tiger(Animal):
    def __init__(self):
        self.type = "wild"
        self.sound = "roaring"
    def describe(self):
        print(f"Tigers are {self.type} animals. ")
        print(f"They prefer {self.sound}.\n")
animal=Dog()
animal.describe()
animal=Tiger()
animal.describe()
```

### CS11.2 实现

以下是一个示例实现：

```
class Engineering:
    """ Engineering is the parent class. """
    def __init__(self, institution):
        # Initializes the common subjects
        self.institution = institution
        self.subject_1 = "Mathematics."
        self.subject_2 = "Artificial Intelligence."

class ComputerScience(Engineering):
    """
    The ComputerScience class inherits from
    the Engineering class.
    """
    def __init__(self, institution, elective):
        """ Initialize starts from parent class."""
        super().__init__(institution)
        self.subject_3 = elective

    def course_details(self):
        """ Prints the course details of an institution. """
        print("*" * 10)
        print(f"Institution name: {self.institution}")
        print("Computer science course includes:")
        print(f"1:{self.subject_1}")
        print(f"2:{self.subject_2}")
        print(f"3:{self.subject_3}")
        print("*" * 10)

# Supply the institution name
institution_name = input("Enter the institution name: ")
# Enter the elective paper
elective_paper = input("Enter the elective paper: ")

cs_course = ComputerScience(institution_name, elective_paper)
cs_course.course_details()
```

**温馨提示：** 通过考虑异常处理机制，你可以改进这些实现。此外，在实现本章案例研究时，我并未使用 `if __name__ == "__main__":` 结构。但是，如果需要，你始终可以使用此结构来控制程序执行。我将这些练习留给你。