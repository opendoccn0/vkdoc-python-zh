# 10. 类与对象

类和对象是面向对象编程（OOP）的基础。本章将讨论它们在 Python 编程中的用法。

## 基本概念与常用术语

为了表示现实世界中的实体，我们首先创建一个类，然后从中创建对象。由于我们创建的是特定类的对象，因此我们在类中定义这些对象的共同行为。让我强调以下几点，这有助于你今后避免混淆：

*   类是定义对象结构和行为的建筑蓝图。从一张蓝图可以建造多栋建筑。同样，从一个类可以构造多个对象（或实例）。（在做出此陈述时，我忽略了一些典型的边界情况。例如，真正的单例类不能有多个实例。）

*   开发者经常互换使用术语*函数*和*方法*。按照惯例，在类中定义的函数被称为**方法**。因此，你在练习 OOP 时，之前关于函数的知识同样适用。我们通过这些方法来暴露对象的行为。你可能会注意到，方法可以访问类中包含的数据。

*   我们将从类创建对象的过程称为**实例化**。这就是为什么*对象*和*实例*这两个词经常互换使用的原因。

注意要点

类提供了结构（或模板），而对象是基于该结构创建的实际实体。然而，对象是自包含的，它们持有数据。有趣的是，在 OOP 的讨论中，开发者经常互换使用字段、变量和属性来表示同一概念。方法和函数也是如此。

## 建模一个类

通常，一个类包含变量和方法。首先，让我展示一个只包含方法的简单类。

为了说明，让我们为世界上的任何学生建模一个简单的类。你可以合理地假设学生必须先学习才能参加考试。基于这个假设，你可以创建如下名为 `Student` 的类：

```python
class Student:
    """ 这是一个用于建模学生的简单类"""
    def describe(self):
        """ 一个用于描述学生行为的简单方法。"""
        print(f"学生必须在考试前学习。")
```

从这段代码中，我想请你注意以下几点：

*   你需要使用 **class** 关键字来创建一个类。类有一个名称，并且该行以冒号 (:) 结尾。

*   缩进的代码表示类的主体。

*   在开头，我使用了一个文档字符串，它描述了该类。在实际编程中，文档字符串用于指定类在你的代码中能做什么。

**注意要点**

一旦你深入面向对象编程，你会看到不同类型方法的用法，例如实例方法、静态方法和类方法。在面向对象编程中，实例方法是最常见的。本章和下一章（第 11 章）将只使用实例方法。[PEP 8 – Python 代码风格指南 | peps.​python.​org](https://peps.python.org/pep-0008/%2523function-and-method-arguments) 建议你始终使用 **self** 作为实例方法的第一个参数。在附录 [A](https://doi.org/10.1007/979-8-8688-1516-4) 中，你将学习静态方法和类方法。

## 创建对象

到目前为止，你只有类的定义；它并没有分配任何计算机内存。但是，既然我已经创建了一个名为 `Student` 的类，我可以从中创建一个名为 `sam` 的实例，如下所示：

```python
# 从 Student 类创建一个对象
sam = Student()
```

现在，我可以像这样调用 `describe` 方法：

```python
# 调用方法
sam.describe()
```

这段代码将输出以下内容：

```
学生必须在考试前学习。
```

### 另一种代码写法

你可以用另一种方式调用 `describe` 方法。让我也展示一下：

```python
# 以不同的方式调用方法
Student.describe(sam)
```

这段代码也会产生相同的输出。然而，在大多数情况下，开发者使用我之前讨论过的另一种方法。

#### 问答环节

**问 10.1 describe 方法有一个名为 self 的参数。在第一种方法中，没有传递这个参数，你是如何调用“describe”方法的？**

诚然，在这个阶段，另一种代码写法不会造成任何混淆，但第一种方法可能看起来令人惊讶。当你使用代码 `sam.describe()` 调用实例方法时，在幕后，当前实例（`sam`）会自动作为参数传递。这是可能的，因为 `self` 参数是对实例本身的引用。

你总会注意到，“self”参数出现在方法定义中任何其他参数之前。它很有用，因为 ***Python 方法要求将对象作为第一个参数传递给类，以便将该对象与类的其他对象区分开来。***（对于静态方法，不需要“`self`”。你现在可以跳过这部分。）

**注意要点**

[PEP 8 – Python 代码风格指南 | peps.​python.​org](https://peps.python.org/pep-0008/%2523function-and-method-arguments) 建议如下：

> *始终使用* *self* *作为实例方法的第一个参数。*

**作者注：** 如果你熟悉 Java 或 C#，你会发现 Python 中的 **self** 类似于 Java 或 C# 中的 **this**。

**问 10.2 在代码 sam.describe() 和 Student.describe(sam) 之间，你更喜欢使用哪一个？**

我更喜欢第一个。例如，注意我在第 3 章中如何使用内置方法。这里有一个示例，我调用了在 **str** 类中定义的内置 **isdigit** 方法：`print(f"25 是一个有效的数字吗？ {"25".isdigit()}")`。如果你花点时间研究一下，你会发现其他开发者也都遵循同样的方法。

**问 10.3 在建模一个类时，我需要遵循任何特定的约定吗？**

在类名中，每个单词的首字母大写，并且你不应该使用下划线分隔单词。例如，`MyClass`、`Student` 和 `ColorContainer` 是一些标准类名的例子。实例名使用小写字母，并且单词之间可以使用下划线。此外，更好的做法是在你的类和方法中维护有意义的文档字符串。我建议你遵循这种做法。但是，为了减少输入，在剩余的章节中，我会使用一些没有文档字符串的代码片段。在那里，我专注于类的其他方面。

希望你已经明白了！现在你已经准备好执行你的第一个面向对象程序了。从 Apress 网站下载完整的程序 **ch10_class_and_objects_intro.py** 并运行它。由于程序的每个部分都已讨论过，为了避免重复，我不再展示它。

**要点记忆**

类是一个逻辑实体。一旦你实例化一个类，你就创建了对象。这些对象会占用你系统中的内存。所以对象是物理实体。

## 初始化器

到目前为止，我只从 `Student` 类创建了一个对象。如前所述，你可以从这个类创建任意数量的对象。例如，如果你现在执行以下代码

```python
# 从 Student 类创建另一个对象
kate = Student()
# 调用方法
kate.describe()
```

你会再次看到以下输出：

```
学生必须在考试前学习。
```

请注意，对于这些对象中的每一个，`describe` 方法总是显示相同的输出。换句话说，每个对象描述相同的行为。这在某种程度上是可以的。例如，每个人都会走路，每个玩家都会玩游戏，每个学生都有一个学号，等等。然而，同样真实的是，每个人走路的速度不同，每个玩家以不同的方式玩游戏，每个学生都有唯一的学号。让我们来研究一下如何对这些情况进行建模。

### 使用初始化器

**你可以使用构造器（也称为初始化器）来运行初始化代码并创建对象。** 构造器既可以带参数，也可以不带参数。当你使用带参数的构造器时，可以向其传递必要的参数。

在 Python 中，有一个特殊的方法，叫做 `__init__()`。每当你从类创建实例时，它都会自动运行。按照惯例，这个方法有两个前导下划线和两个尾随下划线。

下面是一个类中无参构造器的例子。理想情况下，“无参”意味着没有参数。但在 Python 中，`__init__(self)` 会自动接收参数 `self`，你不需要在其中传递任何东西。因此，我们通常将以下构造器称为无参构造器：

```python
def __init__(self):
    print("You do not need to supply any parameter.")
```

现在，让我展示一个可以用来初始化两个变量 `name` 和 `roll_number` 的构造器，如下所示：

```python
def __init__(self, name, roll_number):
    self.name = name
    self.roll_number = roll_number
```

**注意点**

我见过一些作者不喜欢在 Python 编程中使用“构造器”这个词。他们通常会避免使用这个词，而是说 `__init__` 为对象添加了新属性。他们还解释了为什么认为 Python 开发者不应该将 `__init__` 称为构造器。然而，“构造器”是著名的面向对象编程语言中的通用术语。我也在官方文档的许多地方看到使用了“构造器”这个词。因此，我也会使用“构造器”这个术语。我相信在目前阶段，你不需要过分担心“构造器”这个术语是否绝对完美。当然，如果你想避免使用“构造器”这个词，你可以称其为“初始化器”。

让我在下面的程序中使用这个构造器。

#### 演示 10.1

让我向你展示一个使用我刚才讨论的构造器的程序。以下是完整的程序：

```python
class Student:
    """ This is a simple class to model a student"""
    def __init__(self,name,roll_number):
        self.name=name
        self.roll_number=roll_number
    def describe(self):
        """ A simple method to describe a student."""
        print(f"{self.name} has been assigned roll number {self.roll_number}")
# Creating two objects from the Student class
sam= Student("Sam", 1)
kate= Student("Kate", 2)
# Describing the students
sam.describe()
kate.describe()
```

#### 输出

当你运行这个程序时，你会看到以下输出：

```
Sam has been assigned roll number 1
Kate has been assigned roll number 2
```

#### 分析

请注意，`Student` 类使用了一个构造器来初始化学生的姓名和学号。这个程序还演示了你可以通过初始化不同的属性值来创建不同的对象。现在让我们仔细看看这个程序的某些部分。

以 `self` 为前缀的变量对于类中的每个方法都是可用的。因此，当我使用这几行代码时

```python
self.name=name
self.roll_number=roll_number
```

与参数 `name` 和 `roll_number` 相关联的值被赋值给了相应的变量名，并附加到正在创建的实例上。**这就是为什么每当我创建一个对象时，这些变量都会被初始化。**

注意

名为 `name` 和 `roll_number` 的元素通常被称为 `Student` 类的**属性**。

此外，你是否注意到我没有在 `Student` 类中预先声明变量 `name` 和 `roll_number`？在 Python 编程中，你可以动态创建数据字段。这就是为什么如果你在构造器内部使用以下代码行

```python
self.name=name
self.roll_number=roll_number
```

即使你之前没有声明`这些变量`，也不会有任何问题。

### 更改属性值

你可以更新对象（或实例）内部的属性值。例如，之前你创建了一个名为 `sam` 的实例，如下所示：

```python
sam= Student("Sam", 1)
```

请注意，在 `sam` 内部，属性 `name` 的值为 `Sam`，属性 `roll_number` 的值为 1。你可以在这个实例中分配不同的值。最简单的方法是直接访问属性，例如 `roll_number`，并更改其值。示例如下：

```python
# Updating the roll_number
sam.roll_number=11
```

注意

我有意更新了学号，但没有更新姓名。你明白 `sam` 是一个比 `object1` 或 `object2` 更好的名字，但如果你将名字 `Sam` 替换为 `Bob`（对于名为 `sam` 的对象），看起来就不太好。因此，我建议你为对象选择一个有意义的名字。

或者，你可以在类内部定义一个方法来更新实例的值。一旦你初始化了对象，就可以使用这个实例方法来更新属性值。

#### 演示 10.2

在这个演示中，我使用前面讨论过的方法多次更新了一个学生的`学号`。让我们看看完整的演示：

```python
class Student:
    """ This is a simple class to model a student"""
    def __init__(self,name,roll_number):
        self.name=name
        self.roll_number=roll_number
    def describe(self):
        """ A simple method to describe a student."""
        print(f"{self.name}'s current roll number is {self.roll_number}")
    def update_roll_number(self, roll_number):
        """ Updating the roll number of a student."""
        self.roll_number=roll_number
        print(f"{self.name}'s roll number has been updated to {self.roll_number}")
# Creating an object and showing the details
sam= Student("Sam", 1)
sam.describe()
print("-"*10)
print("Updating the roll number and showing the details:")
sam.roll_number=11
sam.describe()
print("-"*10)
print("Updating the roll number again and showing the details:")
sam.update_roll_number(21)
sam.describe()
print("-"*10)
```

#### 输出

执行此程序后，你将看到以下输出：

```
Sam's current roll number is 1

Updating the roll number and showing the details:
Sam's current roll number is 11

Updating the roll number again and showing the details:
Sam's roll number has been updated to 21
Sam's current roll number is 21

```

## 默认属性

到目前为止，你看到我一直在传递属性的值。但这并非强制要求。相反，你可以为属性设置一个默认值。让我们看一个例子。

### 应用概念

考虑一种情况，所有这些学生都属于同一所院校。在这里，你不需要重复传递院校名称。例如，假设我们的学生属于一所名为 `St. Stephen` 的学院。在这种情况下，我可以在构造器内部设置这个默认值。

#### 演示 10.3

以下示例展示了这种情况：

```python
class Student:
    """ This is a simple class to model a student"""
    def __init__(self,name,roll_number):
        self.name=name
        self.roll_number=roll_number
        self.institution="St. Stephen's"
    def describe(self):
        """ A simple method to describe a student."""
        print(f"Name: {self.name}")
        print(f"Roll number: {self.roll_number}")
        print(f"Institution: {self.institution}")
# Creating two objects from the Student class
sam= Student("Sam", 1)
kate= Student("Kate", 2)
# Displaying the student details
sam.describe()
print("*"*10)
kate.describe()
```

#### 输出

以下是程序的输出：

```
Name: Sam
Roll number: 1
Institution: St. Stephen's
**********
Name: Kate
Roll number: 2
Institution: St. Stephen's
```

#### 分析

请注意，在创建 `Student` 对象时，你没有传递院校名称。这是因为院校的默认值是在构造器内部设置的。

### 类变量与实例变量

官方文档（[`https://docs.python.org/3/tutorial/classes.html`](https://docs.python.org/3/tutorial/classes.html)）指出：

> *一般来说，实例变量用于每个实例独有的数据，而类变量用于该类所有实例共享的属性和方法。*

在之前的演示中，`name`、`roll_number` 和 `institution` 是实例变量；它们对每个实例来说是唯一的。由于机构名称不会变化，你可以将 `institution` 用作类变量，并重写 `Student` 类，如下所示（我已注释掉旧代码并突出显示新代码；同时用行内注释标记了变量类型，方便你参考）：

```
class Student:
    """ 这是一个用于模拟学生的简单类"""
    institution="St.Stephen's"  # 类变量
    def __init__(self,name,roll_number):
        self.name=name # 实例变量
        self.roll_number=roll_number # 实例变量
        # self.institution="St. Stephen's" # 实例变量
        # 其余代码没有变化
```

#### 问答环节

**Q10.4 在之前的程序（演示 10.3）中，你为什么不将“institution”用作类变量，而是用作实例变量？**

我将 `institution` 用作实例变量，是因为世界上并非所有学生都属于同一所机构。

## 导入类

在复杂的实际应用中，代码量非常庞大。如果你将全部代码写入一个文件，就会创建一个巨大的文件。这种做法通常不被提倡。相反，Python 允许你将代码存储并分隔到模块中。

### 导入单个类

在第 7 章中，我告诉过你，一个模块可以包含许多内容，例如变量、函数和类。本章我们重点关注类。因此，这里我将向你展示如何从模块中导入类。

你在之前的演示中已经见过 `Student` 类。现在让我们将这个类移动到一个名为 `ch10_student_module` 的单独文件中。（我使用了前缀 `ch10_` 来表示这个程序属于第 10 章。）使用模块级文档字符串来描述模块是一个好习惯。因此，我还在文件顶部添加了一个文档字符串。`ch10_student_module.py` 文件内容如下：

```
"""
此模块用于创建学生对象
并显示必要的信息。
"""
class Student:
    """ 这是一个用于模拟学生的简单类"""
    def __init__(self,name,roll_number):
        self.name=name
        # 其余代码未显示
```

#### 演示 10.4

创建一个新的 Python 文件。将其保存为一个新名称，例如 `ch10_d04__importing_single_class.py`，并在其中输入以下代码：

```
from ch10_student_module import Student
# 从 Student 类创建两个对象
sam= Student("Sam", 1)
kate= Student("Kate", 2)
# 显示学生详细信息
sam.describe()
print("*"*10)
kate.describe()
```

#### 输出

该程序将产生与之前演示相同的输出。为避免重复，此处不再展示。

#### 分析

由于我将 `Student` 类移到了一个单独的模块中并导入了该模块，因此该程序产生了相同的输出。然而，这一次，主程序文件更加简洁、精炼且易于阅读。这给你一个提示：你可以分离程序逻辑，并在主程序中专注于更高级别的逻辑。

### 导入多个类

要从一个模块中导入多个类，你的模块中需要有多个类。由于我们导入的模块只有一个类（`Student`），让我们在之前使用的 `ch10_student_module.py` 文件中再添加一个名为 `Stream` 的类：

```
class Stream:
    """ 初始化学生的专业方向 """
    def __init__(self, student, stream):
        self.roll_number=student.roll_number
        self.stream=stream
    def display(self):
        """ 返回学生详细信息。 """
        return f"学号 {self.roll_number} 属于 {self.stream} 专业方向。"
```

#### 演示 10.5

创建一个新的 Python 文件。将其保存为一个新名称（我使用了名称 `ch10_d05_importing_multiple_classes.py`），并在其中输入以下代码：

```
from ch10_student_module import Student, Stream
# 创建一个 Student 实例并显示信息
sam= Student("Sam", 1)
sam.describe()
stream_sam=Stream(sam,"Science")
print(stream_sam.display())
```

#### 输出

执行程序后，你将看到以下输出：

```
Name: Sam
Roll number: 1
Institution: St. Stephen's
Roll number 1 belongs to the Science stream.
```

注意

在我们的示例中，导入的模块包含 `Student` 类和 `Stream` 类。这两个类是相互关联的。建议你创建包含相关类的模块。

### 导入整个模块

你可以导入整个模块。如何访问模块中的类呢？第 7 章已经给了你提示！在这种情况下，你可以使用点号表示法来访问这些类。

#### 演示 10.6

为了说明这一点，请考虑以下示例，它是上一个演示的替代版本（注意关键变化以粗体显示）：

```
import ch10_student_module
# 创建一个 Student 实例并显示信息
sam= ch10_student_module.Student("Sam", 1)
sam.describe()
stream_sam= ch10_student_module.Stream(sam, "Science")
print(stream_sam.display())
```

#### 输出

如果你运行这个程序，你将看到与上一个演示相同的输出。

### 替代代码

让我向你展示从模块中导入类的另一种方式。虽然**这不是推荐的做法**，但为了内容的完整性，我还是将其呈现给你。以下是之前程序的另一个版本：

```
from ch10_student_module import *
# 创建一个 Student 实例并显示信息
sam= Student("Sam", 1)
sam.describe()
stream_sam= Stream(sam, "Science")
print(stream_sam.display())
```

这个程序可以产生与之前演示相同的输出。现在，请看该程序的第一行：在第 7 章中，我也告诉过你不要使用这种 import 语句。让我提醒你一些典型的问题，如下所示：

*   读者很难识别其来源。

*   存在名称冲突的可能性。

#### 问答环节

**Q10.5 如果你能用程序解释前面的要点，那将会很有帮助。**

你知道 `Student` 类已经包含在 `ch10_student_module` 中。让我们在**当前文件**中添加另一个同名的类，如下所示：

```
from ch10_student_module import * # 不推荐的做法
class Student:
    pass
# 在当前文件中添加 Student 类后，将会发生名称冲突
# 创建一个 Student 实例并显示信息
sam= Student("Sam", 1)
# 其余代码…
```

如果你现在运行这个程序，你会看到以下内容：

```
TypeError: Student() takes no arguments
```

**作者注：** 你可以从 Apress 网站下载文件 `ch10_not_recommended.py` 来检查这个错误。

**Q10.6 有没有办法在当前文件中使用这个新的 Student 类？**

你可以导入整个模块，并使用点号表示法来指向正确的类。让我向你展示如何使用以下程序。

#### 演示 10.7

现在我在演示 10.6 中添加了几行代码，并演示了新类的用法，如下所示（注意加粗部分的更改）：

```
import ch10_student_module
class Student:
    def __init__(self):
        print("现在正在使用当前文件中的新 Student 类。")
# 创建一个 Student 实例并显示信息
sam= ch10_student_module.Student("Sam", 1)
sam.describe()
stream_sam= ch10_student_module.Stream(sam, "Science")
print(stream_sam.display())
# 使用当前文件中的 Student 类
jack=Student()
```

#### 输出

执行程序后，你将看到以下输出：

```
Name: Sam
Roll number: 1
Institution: St. Stephen's
Roll number 1 belongs to the Science stream.
现在正在使用当前文件中的新 Student 类。
```

输出的最后一行显示了位于当前文件中的新 `Student` 类的使用情况。

## 总结

类和对象是面向对象编程（OOP）的基础。本章通过不同的代码示例对它们进行了解释。完成本章学习后，你应该能够毫无困难地回答以下问题：
```

# 面向对象编程基础

## 核心概念

*   什么是类？

*   什么是对象？

*   如何使用构造函数？

*   如何更改属性值？

*   如何使用默认属性？

*   如何通过导入类来重用代码？

## 练习 10

让我们来解决以下练习。

### E10.1

**你能预测以下代码段的输出吗？**

```python
class Employee:
    def __init__(self,id,name="Anonymous"):
        self.name=name
        self.id = id
    def describe(self):
        return f"{self.name} is an employee with ID: {self.id}"
mike= Employee(1,"Mike")
print(mike.describe())
```

### E10.2

**现在将** `E10.1` **中的以下行**

```python
mike= Employee(1,"Mike")
```

**替换为以下行：**

```python
mike=Employee(1)
```

**你能预测输出吗？**

### E10.3

**如果你将** `E10.1` **中的以下行**

```python
def __init__(self,id,name="Anonymous"):
```

**替换为以下行**

```python
def __init__(self, name="Anonymous",id):
```

**你能预测输出吗？**

### E10.4

**你能预测以下程序的输出吗？**

```python
class Employee:
    id=0
    def __init__(self, name="Anonymous"):
        self.name=name
    def describe(self):
        return f"{self.name} is an employee with ID: {self.id}"
kate= Employee("Kate")
print(kate.describe())
```

### E10.5

**你能预测以下程序的输出吗？**

```python
class Employee:
    id=0
    def __init__(self, name="Anonymous"):
        self.name=name
    def update_id(self):
        self.id = 100
    def describe(self):
        self.update_id()
        return f"{self.name} is an employee with ID: {self.id}"
jack= Employee("Jack")
print(jack.describe())
```

## 练习 10 答案

以下是本章练习的参考答案集。

### E10.1

程序将产生以下输出：

```
Mike is an employee with ID: 1
```

### E10.2

此代码段使用了默认值。如果你不传递员工姓名，它将接受默认名称“Anonymous”。但是，你需要提供 ID；你不能跳过此操作。以下是输出：

```
Anonymous is an employee with ID: 1
```

### E10.3

在函数定义中，非默认参数不能放在默认参数之后。在这种情况下，你将遇到以下错误：

```
SyntaxError: parameter without a default follows parameter with a default
```

### E10.4

该程序展示了类变量 `id` 的用法，并将产生以下输出：

```
Kate is an employee with ID: 0
```

### E10.5

`update_id` 方法将 ID 更新为 100。由于 `describe` 方法在返回员工信息之前调用了 `update_id` 方法，你将看到以下输出：

```
Jack is an employee with ID: 100
```

## 案例研究

你刚刚开始学习面向对象编程。让我们来研究一些简单的案例，如下所示。

### CS10.1 问题描述

让我们建模一个类来表示汽车。为简化起见，假设该类有两个属性：一个用于显示汽车型号，另一个用于显示制造商名称。创建该类后，创建几个实例并显示详细信息。

### CS10.2 问题描述

一家汽车制造公司可以设计不同的汽车型号。完成上一个案例研究后，我希望你编写一个函数，该函数至少创建来自两家不同公司的两种不同汽车型号。让我们将特定公司的型号存储在一个列表中，然后使用字典将这些型号与制造商名称一起存储。最后，显示汽车详细信息。

## 示例实现

以下是案例研究的示例实现。

### CS10.1 实现

这是一个示例实现：

```python
class Car:
    def __init__(self,company,model):
        self.company=company
        self.model=model
    def display_car(self):
        print(f"Company: {self.company}, Model: {self.model}")
def main():
    glanza= Car("Toyota","Glanza")
    glanza.display_car()
    mustang= Car("Ford", "Shelby Mustang")
    mustang.display_car()
if __name__== "__main__":
    main()
```

**该程序将产生以下输出：**

```
Company: Toyota, Model: Glanza
Company: Ford, Model: Shelby Mustang
```

### CS10.2 实现

以下是一个示例实现：

```python
class Car:
    def __init__(self,company,model):
        self.company=company
        self.model=model
    def display_car(self):
        print(f"Company:{self.company}, Model: {self.model}")
def cars_info():
    # 制造丰田汽车
    glanza= Car("Toyota","Glanza")
    rumion = Car("Toyota", "Rumion")
    # 列出丰田车型
    toyota_models = [glanza.model, rumion.model]
    # 制造福特汽车
    mustang= Car("Ford", "Shelby Mustang")
    gt40=Car("Ford","Ford GT40")
    fiesta=Car("Ford","Ford Fiesta")
    # 列出福特车型
    ford_models=[mustang.model,gt40.model,fiesta.model]
    # 将车型与公司名称一起存储
    cars = {"Toyota": toyota_models,
            "Ford": ford_models}
    # 遍历字典并显示详细信息
    for key,value in cars.items():
        print(f"{key} models: {value}")
if __name__== "__main__":
    cars_info()
```

**该程序将产生以下输出：**

```
Toyota models: ['Glanza', 'Rumion']
Ford models: ['Shelby Mustang', 'Ford GT40', 'Ford Fiesta']
```