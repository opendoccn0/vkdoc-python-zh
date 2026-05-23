# 11. 数据结构、对象和类

到目前为止，我们使用了基本的 Python 数据结构，例如字典、元组和列表。这些是表示数据的绝佳方式，但它们也是原始的，如果你需要处理复杂数据——甚至是不那么复杂的数据——仅依赖这些可能会变得很有挑战性。

假设我们有一些需要处理的医疗数据，对于每位患者，我们都有几项测量值。在这个例子中，我们简化一下，假设每位患者都有姓名、身高和体重。为此，我们可以使用一个元组列表：

```python
patients = [
("Henry", 173, 72),
("George", 166, 89),
("Edward", 181, 79)
]
```

身高以厘米为单位，体重以千克为单位，因此从数据中，你大概能猜到身高是第二个索引，体重是第三个索引。要获取 George 的体重，我们可以这样查找：

```python
patients[1][2]
```

你可能会正确地指出，如果我们计划按姓名查找人员，那么映射（字典）可能比列表更好的数据结构，但对于此类数据，通常也会按所有测量值进行查找，例如，提取体重在某个范围内的所有人。将患者放在一个列表中未必有什么问题。

在这个例子中，我真正有意见的是我们提取姓名和测量值的方式。我们需要在代码中访问数据的每个地方都记住，哪个索引对应哪个测量值。而且当我们阅读代码时，我们也必须记住 `patients[1][2]` 是体重而不是身高。患者的数据结构是一个元组，而元组对患者和测量值一无所知，因此它在这里帮不了我们。我们只能通过索引进行查找。

当然，我们可以定义保存索引的变量：

```python
name = 0
height = 1
weight = 2
```

然后写成 `patients[1][weight]`，这缓解了问题。但还有更好的方法。

## 类

你可能会用到的所有编程语言都有创建新数据类型的机制。Python 的机制是类。这是一个在所谓的面向对象语言中使用的概念，而类能做的事情远多于本书中我们将要使用的范围。如果你要进行严肃的 Python 编程，你绝对需要了解类能做什么。不过，我会建议你参考 Python 的官方文档或专门针对 Python 编程的书籍来深入学习。我们在这里只使用类来定义简单的数据类型。

你可以把类看作一种函数，它能为你生成特定类型的对象，同时定义你能对这些类型的对象做些什么。如果我们为病人定义一个类，那么我们就可以用它来创建病人对象。定义类的语法与你定义函数的语法类似。对于我们的 `Patient` 类，我们可以这样做：

```python
class Patient(object):
    pass
```

这里用 `class` 代替了 `def`。然后是类的名称。按照惯例，函数名以小写字母开头，而类名以大写字母开头。Python 并不强制要求这一点，但这是大多数程序员期望的约定，所以除非你有充分的理由不这样做，否则请遵守它。`(object)` 不像函数那样是参数。它是类的一个特性（称为继承）的一部分，我们暂时还不会用到它，所以先忽略它。

在第一行之后，我们缩进并编写类的主体，类似于函数体。它的工作方式与函数体不同，你不应该将两者混淆，但正是在这里，你定义了该类的对象的外观和行为。我在主体中只写了一行 `pass`，这意味着我根本没有定义病人应该是什么样子或有什么行为。

要创建一个 `Patient` 类型的对象，你使用的语法与调用函数相同：

```python
george = Patient()
```

现在 `george` 是一个 `Patient` 类型的对象。如果你打印它，你会得到一些类似乱码的信息，比如：

```python
print(george)
<__main__.Patient object at 0x10fbd62d0>
```

它表明我们在 `__main__` 模块中有一个 `Patient` 类型的对象（当你执行一个文件时，你就在这个模块中；否则，它会显示你所在的模块名称）。`at 0x10fbd62d0` 表示该对象在内存中的位置。除了作为对象的唯一 ID 之外，我们无法用它做任何事情。

到目前为止，这毫无用处。

然而，对象拥有自己的命名空间。这是作用域的另一种说法，只是它们不像函数那样具有嵌套作用域。我们可以给它们内部的变量赋值：

```python
george.name = "George"
george.height = 166
george.weight = 89
```

现在，我们可以像这样创建我们的病人列表：

```python
henry = Patient()
henry.name = "Henry"
henry.height = 173
henry.weight = 72
george = Patient()
george.name = "George"
george.height = 166
george.weight = 89
edward = Patient()
edward.name = "Edward"
edward.height = 181
edward.weight = 79
patients = [
    henry,
    george,
    edward
]
```

现在你可以像这样获取 George 的体重：

```python
patients[1].weight
```

我们放入对象命名空间中的变量被称为属性。

我们摆脱了使用索引来访问测量值的方式，但这付出了高昂的代价。现在创建病人比使用元组时更困难。当然，有更好的方法，否则没人会使用类。

### 构造器

我们可以向类中添加一个称为构造器的东西。它是一个负责初始化新对象的函数。我们将编写一个函数来设置病人的三个值。我们必须将它写在类主体中，并且必须将其命名为 `__init__()`，因为这是 Python 在需要构造器时查找的名称。构造器可以接受任意数量的参数，只要至少有一个参数，并且第一个参数必须是你要初始化的对象。

对于病人，我们更新类：

```python
class Patient(object):
    def __init__(self, name, height, weight):
        self.name = name
        self.height = height
        self.weight = weight
```

现在我们可以像使用元组一样初始化我们的列表，只不过每个元素都需要调用 `Patient()`：

```python
patients = [
    Patient("Henry", 173, 72),
    Patient("George", 166, 89),
    Patient("Edward", 181, 79)
]
```

构造器的 `self` 参数不是你创建对象时提供的。你还没有这个对象；毕竟，你正要创建它。当你创建对象时，Python 首先创建它，然后调用构造器来初始化它。第一个参数始终是对象本身。约定是你应该将其命名为 `self`。其他所有程序员都会期望我们在类定义内部定义的函数，其第一个参数是一个名为 `self` 的参数。这样的函数总是会用一个该类的对象来调用，并且它总是第一个参数——你无法控制这一点。你可以随意命名这个参数，但人们期望它是 `self`。

诚然，我们还没有完全摆脱元组。但现在我们有了无需记住索引就能访问测量值的方法，并且我们为病人提供了一个独立的类型。如果你有一个对象，你可以获取它的类型，对于病人来说，那就是 `Patient`：

```python
print(type(george))
<class '__main__.Patient'>
```

你可以用这个来检查一个对象是否具有正确的类型，但这并不常用，而且通常有更好的方式来编写代码，所以你不需要测试类型。但如果你需要，也可以这样做。如果你对所有数据都使用元组，你就没有这个选项。你没有任何简单的方法来检查一个元组是病人而另一个是汽车。

### 对象表示

当我们打印一个病人对象时，我们会得到一段乱码文本，正如我们之前所见。我们可以通过告诉 Python 如何以文本形式表示对象来解决这个问题。为此，我们需要在类主体中再添加一个函数，这个函数叫做 `__repr__()`。它只接受对象作为输入——记住我们总是把这个对象称为 `self`——然后它应该返回我们想要的文本。一个好的经验法则是返回你用来创建该对象的文本；在这种情况下，我们希望返回看起来像调用 `Patient()` 类的内容：

```python
class Patient(object):
    def __init__(self, name, height, weight):
        self.name = name
        self.height = height
        self.weight = weight
    def __repr__(self):
        return "Patient('{}', {}, {})".format(
            self.name, self.height, self.weight
        )
```

现在，我们得到了更友好的病人输出：

```python
print(george)
Patient('George', 166, 89)
```

实际上，有两种不同的方法可以获得更好的对象文本表示。`__repr__()` 函数应该提供一种“机器可读”的表示，这意味着如果你将输出粘贴到 Python 控制台中，它应该能重新创建该对象。你可以尝试将 `george` 的输出粘贴到控制台中，你应该会得到一个名为 George、身高 166 厘米、体重 89 公斤的病人。出于调试目的，这非常有用。

另一种表示——你通过一个名为 `__str__()` 的函数来实现——应该提供一种“人类可读”的表示。这种表示应该更易于你自己阅读。当你 `print()` 一个对象时，Python 会调用这个函数。我们之前得到 `__repr__()` 字符串的原因在于，当你没有实现 `__str__()` 时，它会调用 `__repr__()`。如果我们实现了 `__str__()`，你会看到不同的打印结果：

```python
class Patient(object):
    def __init__(self, name, height, weight):
        self.name = name
        self.height = height
        self.weight = weight
    def __repr__(self):
        return "Patient('{}', {}, {})".format(
            self.name, self.height, self.weight
        )
    def __str__(self):
        return "Patient {} is {} cm tall and weighs {} kg".format(
            self.name, self.height, self.weight
        )
george = Patient('George', 166, 89)
print(george)
```

现在输出是“Patient George is 166 cm tall and weighs 89 kg”。

如果你在 Python 的命令提示符下直接输入一个对象，你会得到 `__repr__()` 的表示形式；而如果你使用 `print()`，则会得到 `__str__()` 的表示形式。你也可以分别使用 `repr()` 或 `str()` 函数来显式地获取其中一种表示形式。运行以下代码，你就能看到它们的区别：

```python
print(str(george))
print(repr(george))
```

对于像我们刚刚实现的 `Patient` 类这样的简单数据结构，我建议你实现 `__repr__()` 方法，并让 Python 在打印时也使用它。从输出中，你可以轻松地看到对象的结构，并且如果需要，还可以重新创建它。对于复杂的数据，如果输出可能用于重建对象的代码会非常冗长，那么你可能希望实现 `__str__()` 方法，或者两个方法都实现。

为不同类型的数据设置不同的类型，并使用属性来访问与对象关联的数据，是编写软件的一个强大工具。这样做比依赖列表或元组等原始类型更容易理解代码中的逻辑；而如果你的代码更易读，那么当出现问题时，它也更容易扩展、维护和修复。正是出于这个原因，所有语言都有某种定义新数据类型的机制。

## 异常与类

我们在第 6 章中介绍了异常，当时我们可以抛出 `Exception` 类型的对象，并且我承诺会在本章中再次讨论它们。现在就是时候了。异常是对象，对象有类型，而这些类型就是类。我们可以通过创建自己的类来定义自己的异常。

考虑下面这个来自第 6 章的例子，我对其稍作简化：

```python
def raises_error(x):
    if x > 0:
        raise Exception("Positive", x)
    return 42

def g(x):
    try:
        return raises_error(x)
    except Exception as e:
        if e.args[0] == "Negative":
            print("g:", e.args[0])
            return raises_error(0)
        else:
            raise

try:
    print(g(-1))
    print(g(1))
except Exception as e:
    print("Outer")
```

我们有一个函数，它会针对两种错误抛出异常：当输入为负数时和当输入为正数时。函数 `g()` 处理负数的情况，而正数导致的错误则在全局层面处理。

由于我们处理的是两种错误，更好的做法是定义两种异常类型，而不是使用异常类中的一个属性。我们可以像这样定义负数和正数错误类：

```python
class NegativeError(Exception):
    pass

class PositiveError(Exception):
    pass
```

这些定义与其他类定义类似，但我们必须将 `Exception` 放在括号内，而不是 `object`。类定义中的括号语法意味着你定义的类型也属于括号内指定的类型。当我们使用 `object` 时，我们是在说我们的类对象是“对象”；这是最基本的类型，而 Python 中一切都是对象，所以这并没有说明太多信息。如果你想将一个类用作异常，你必须通过声明它是 `Exception` 的一种来定义它，这正是我们在这里所做的。这是面向对象编程语言中所谓的`继承`的一部分，关于这个主题，你可以写满整本书（也确实有人这么做了）。我们只会在下一章中简要介绍它。现在，你只需要知道，如果你在定义异常，应该使用 `Exception`；否则，使用 `object`。

如果我们更新代码以使用新的异常类型，它看起来像这样：

```python
def raises_error(x):
    if x > 0:
        raise PositiveError()
    return 42

def g(x):
    try:
        return raises_error(x)
    except NegativeError:
        print("g: Negative")
        return raises_error(0)

try:
    print(g(-1))
    print(g(1))
except Exception as e:
    print("Outer")
```

代码大致相同，但在 `g()` 中，我们不再测试异常的内容，也不再重新抛出异常。当我们编写 `except NegativeError` 时，我们告诉 Python 我们*只*想捕获这种类型的异常，因此我们知道只有遇到这种错误时才会进入 `except` 块。

Python 会检查我们能处理哪些异常，如果发现我们无法处理 `PositiveError`，它就不会进入 `except` 块，而是继续向上传播异常。在全局代码中，第一次调用 `g()` 会引发 `NegativeError`，`g()` 会处理它；第二次调用会引发 `PositiveError`，`g()` 不会处理它，于是 Python 会执行 `except` 块。为什么当我们在这里期望的是 `Exception` 而不是 `PositiveException` 时，它却能这样做呢？

这是因为我们将 `PositiveException` 定义为 `Exception` 的一种。所有 `PositiveException` 对象也都是 `Exception` 对象，但并非所有 `Exception` 对象都是 `PositiveException` 对象。`Exception` 类型更通用，而 `PositiveException` 类型更具体。

你可以构建完整的异常层次结构——以及一般的类层次结构——这经常被用来捕获整类错误。

现在考虑这段代码，它看起来简单得令人难以置信，但却向你展示了两个新的 Python 特性：

```python
class ErrorOne(Exception):
    pass

class ErrorTwo(Exception):
    pass

class ErrorThree(Exception):
    pass

errors = [ErrorOne, ErrorTwo, ErrorThree]

for error in errors:
    try:
        raise error()
    except ErrorOne:
        print("ErrorOne")
    except ErrorTwo:
        print("ErrorTwo")
    except ErrorThree:
        print("ErrorThree")
```

我们定义了三种异常类型，并将它们放入一个列表中。这是我们之前没见过的一个特性。回想一下，尽管函数在定义时有特殊的语法，但它们只是我们在定义过程中赋值给变量的对象。我们可以将函数赋值给其他变量，可以将它们作为参数传递给其他函数，如果需要，还可以将它们放入列表中。

类也是如此。类是对象，尽管我们使用它们来创建其他类型的对象。Python 中一切都是对象，包括类，因此你可以将它们赋值给变量并放入列表中，只要你有对它们的引用，就可以像使用它们的原始名称一样访问和使用它们。这也意味着，如果你有一个指向类的变量，你可以对该变量使用函数调用语法来创建对象。

在这里，我们将它们放入列表 `errors` 中，并对其进行迭代。在每次迭代中，`error` 指向三个类之一。它们是异常，因此 `error` 指向一个异常，所以我们可以抛出该异常。这就是我们在 `try` 块中所做的。如果你觉得直接在 `try` 块中抛出异常看起来很奇怪，我同意你的看法。这通常不是我们会做的事情。但我们可以在任何地方抛出异常，为了举例说明，我们在这里就这么做了。

现在我们来看第二个新特性。注意，在 `try` 块之后，我们有多个 `except` 块。如果你有一系列 `except` 块，Python 会逐一检查它们，以找到与抛出的异常匹配的异常类型。然后它会执行相应的块（并且只执行该块）。如果找不到匹配的类型，Python 会沿着调用链进一步向上传播异常，或者如果你在到达最外层之前没有捕获异常，程序就会终止。

如果你运行这段代码，你会看到对于每种异常类型，哪个块会被执行，这应该符合你的预期。

## 方法

所有编程语言都有某种机制来定义新的数据结构类型。然而，在使用 Python 这类语言时，你不仅能给自定义数据类型命名，还能做更多事情。你可以为它们添加功能，从而将数据及其操作函数紧密地结合在一起。这是通过`方法`来实现的。

我在上一节中将 `__init__()`、`__repr__()` 和 `__str__()` 称为“函数”，但这在技术上是错误的。它们是类的`方法`。函数和方法之间没有太大区别，除了调用方式不同，而且对于这三个函数，我们并不会显式调用它们。所以当时没必要纠结术语。不过，定义在类内部的函数被称为方法，当我们定义自己的方法并调用它们时，会使用不同的语法。而方法正是我们现在要探索的内容。

假设我们想计算病人的 BMI。计算公式是体重（公斤）除以身高（米）的平方。我们之前用厘米记录病人的身高，所以需要将身高乘以 100 来换算成米。我们可以用这个函数来计算 BMI：

```python
def bmi(patient):
    return patient.weight / (patient.height * 100)**2
```

然后就能得到乔治的 BMI：

```python
bmi(george)
```

你会发现他属于肥胖，如果从他的身高和体重还看不出来的话。

要编写一个*方法*而非函数，我们只需将函数定义移到类体中。当然，此时应该使用 `self` 作为对象的参数，但除此之外，我们不需要修改代码：

```python
class Patient(object):
    # __init__() 和 __repr__() 的代码仍然放在这里
    def bmi(self):
        return self.weight / (self.height / 100)**2
```

我们看到的方法和函数之间的唯一区别在于调用方式。我们用 `bmi(george)` 调用了函数。要调用方法，你需要这样写：

```python
george.bmi()
```

请注意，即使方法接受一个参数，我们在调用方法时也没有提供参数。方法的第一个参数始终是对象本身，Python 知道你想要哪个对象，因为你在调用时将它放在了点号前面。所以以下三种调用是等价的：

```python
bmi(george)
Patient.bmi(george)
george.bmi()
```

区别在于，第一个调用的是函数，而第二个和第三个调用的是方法。其中 `Patient.bmi(george)` 显式地从类中获取方法，而 `george.bmi()` 则隐式地从对象 `george` 中获取方法。

那么，什么时候应该使用方法，什么时候应该使用函数呢？一般来说，这取决于个人偏好，尽管在某些情况下使用方法会更简单，我们将在下一节中探讨原因。根据经验法则，我认为当你提取对象属性的信息或修改对象时，应该始终使用方法。当我对对象进行更复杂的计算时，我通常使用函数。但这只是个人偏好问题，只要你的做法保持一致，就没什么问题。

在本书中，你已经使用过几种方法了。从第 1 章开始，我们看到了用于修改列表的方法：

```python
x.append(42)
x.insert(0, 13)
x.remove(2)
```

等等。这些是列表上的方法。这些方法接收的第一个参数是点号前面的 `x` 列表。它们会修改列表，因此将它们设计为方法是自然而然的。现在你明白了它们为什么看起来与函数不同，以及如何编写自己的方法。

让我们再看一个类的例子。回想一下我们讨论嵌套函数时，创建了一个计数器函数：

```python
def counter():
    x = [0]
    def tick():
        x[0] += 1
        return x[0]
    return tick

c1 = counter()
c2 = counter()
print(c1(), c2(), c1(), c1(), c2())
```

对于它的功能来说，这是一个很好的解决方案；每次调用它时，它都会递增计数器。但我们也创建了一个版本，其中我们得到了两个函数，一个用于递增，一个用于获取当前值：

```python
def counter():
    x = [0]
    def tick():
        x[0] += 1
    def val():
        return x[0]
    return tick, val

tick, val = counter()
```

更自然的实现方式是拥有一个计数器类型，其中包含用于递增和获取计数器值的方法：

```python
class Counter(object):
    def __init__(self):
        self.counter = 0
    def tick(self):
        self.counter += 1
    def value(self):
        return self.counter
    def __repr__(self):
        return "Counter({})".format(self.counter)

c = Counter()
c.tick()
c.tick()
print(c.value())
```

严格来说，我们这里不需要 `value()` 方法。我们可以通过 `c.counter` 获取计数器的值。这对于函数解决方案来说是不可行的——我们无法在不调用函数的情况下访问它们的封闭作用域——但在这里它是一个可接受的解决方案。

然而，有些学派认为永远不应该直接访问属性，而应该始终通过方法来访问。这样做的原因是，你可以对对象的使用者隐藏对象包含的实际数据，从而允许你更改数据的表示方式，而不会破坏任何使用该对象的现有代码。

使用方法，你可以始终确保数据的一致性，并且可以随时更改底层表示。如果直接访问属性，使用者可能会使对象处于不一致的状态，并且如果你更改了表示方式，那么所有使用者都需要更新他们的代码。这在 Python 中不是一个主要问题，因为它有一种机制，可以将属性更改为方法，而无需更改使用者可以访问的对象的接口。出于这个原因，我建议你尽可能直接使用属性；如果以后类发生了变化，还有其他机制可以保留接口。如果你需要将对对象的这种访问替换为方法，请查阅 Python 文档中的`属性（properties）`。

考虑另一个例子：银行账户。它有一个余额，你可以存入和取出金额。一个用于此的类可能如下所示：

```python
class Account(object):
    def __init__(self, initial_balance):
        self.balance = initial_balance
    def insert(self, amount):
        self.balance += amount
    def withdraw(self, amount):
        if self.balance - amount < 0:
            raise Exception("余额不足")
        self.balance -= amount
    def __repr__(self):
        return "Account({})".format(self.balance)
```

这里不允许透支——如果余额不足，我们会引发一个异常。

**练习：** 创建 `Account` 类型的对象，并探索当你存入和取出金额时会发生什么。

另一个例子是一个可用于记录事件的对象：

```python
from datetime import datetime

class Log(object):
    def __init__(self):
        self.log = []
    def add_entry(self, entry):
        now = datetime.now()
        self.log.append("{}: {}".format(now, entry))
    def print_entries(self):
        for entry in self.log:
            print(entry)
```

你可以创建一个对象，向其中添加条目（它们会被标记上记录的时间），并打印所有条目。

**练习：** 编写一个程序，向日志中添加日志条目，并在程序结束前打印日志。

**练习：** 添加一个清除日志的方法，即删除所有条目。

**练习：** 这次我没有编写 `__repr__()` 方法，因为无法从日志条目列表中重建该对象。如果你向构造函数添加一个参数，也许带有一个默认参数，你就可以做到这一点。尝试扩展构造函数，然后编写一个可以重建 `Log` 对象的 `__repr__()` 方法。

## 多态

多态，即“具有多种形态”，是一个简单的概念，尽管实现起来并不总是简单。幸运的是，我们无需担心如何实现它；Python 已经为我们提供了实现。其核心思想是：我们应该能够编写出适用于多种不同数据类型的代码。事实上，我们已经这样做了。我们编写的排序函数可以适用于任何能够比较两个值大小的类型。这适用于浮点数、整数、字符串以及更多类型，因为我们可以用相同的方式比较这些类型。

当我们编写一个函数时，我们对它所操作的对象执行的操作，决定了该函数能处理哪些对象。某些编程语言对函数能接受的类型非常严格，你可能需要费尽周折才能编写出一个多态函数，但在 Python 中，这很简单。你可以编写一个函数，它就能适用于所有支持你所执行操作的对象。

让我们举个例子，通过使用我们自己的类来实现多态。假设我们有一个形状列表，想要计算它们的总面积。这很容易，只要每个形状都有相应的方法：

```
def sum_of_areas(shapes):
    result = 0
    for shape in shapes:
        result += shape.area()
    return result
```

这个函数适用于所有拥有 `area()` 方法的对象。因此，我们需要为我们的形状类型定义 `area` 方法。对于矩形，可以是这样的类：

```
class Rectangle(object):
    def __init__(self, width, height):
        self.width = width
        self.height = height
    def area(self):
        return self.width * self.height
```

而对于圆形，可以是这样的类：

```
import math
class Circle(object):
    def __init__(self, radius):
        self.radius = radius
    def area(self):
        return math.pi * self.radius**2
```

`sum_of_areas()` 函数之所以能工作，是因为我们可以为我们拥有的不同形状类型定义 `area` 方法。它不需要知道我们为哪些形状定义了类型；它只需要知道它可以调用 `shape.area()`。这些方法使我们能够编写一个多态函数。

如果我们没有方法，就需要分别处理不同的形状类型。我们可能不得不编写类似这样的代码：

```
def sum_of_areas(shapes):
    result = 0
    for shape in shapes:
        if type(shape) == Circle:
            result += math.pi * shape.radius**2
        if type(shape) == Rectangle:
            result += shape.width * shape.height
    return result
```

如果我们有许多需要计算形状面积的函数，我们不应该这样做，而是应该将代码移到一个函数中，结果会类似这样：

```
def area(shape):
    if type(shape) == Circle:
        return math.pi * shape.radius**2
    if type(shape) == Rectangle:
        return shape.width * shape.height

def sum_of_areas(shapes):
    result = 0
    for shape in shapes:
        result += area(shape)
    return result
```

这样也能工作。`sum_of_areas()` 看起来几乎一样，但可能还有更多像 `area()` 这样的函数需要处理不同的形状。而且，如果将来我们引入一种新的形状类型，我们需要找到所有这样的函数，并让它们能处理这种新类型。

有了方法，我们可以将特定于类型的代码放在一个类中，所有其他函数都可以使用我们在那里定义的操作。无论我们添加多少次新的形状类型，多态函数都会像往常一样工作，我们永远不需要更新那些检查类型的函数，因为现在它们已经没有必要了。

函数操作对象所需的一组方法有时被称为`接口`，某些编程语言在定义和使用接口方面非常严格。Python 则不然——只要你定义了所需的方法，这就足够了。这给你带来了更多责任，因为你必须确保已经实现了所有需要的方法，而 Python 不会在你的代码运行之前为你检查这一点，你的程序可能会因此崩溃。但只要你小心谨慎，这种灵活性使得编写代码变得简单快捷。

举一个类似的例子，我们可能处理不同种类的动物，并且想听听它们的声音。如果我们给它们都提供一个用于此目的的方法，我们就不需要在任何代码中检查它们的类型；只需调用那个方法：

```
class Duck(object):
    def say(self):
        print("嘎嘎！")

class Dog(object):
    def say(self):
        print("汪汪！")

class Worm(object):
    def say(self):
        print("...")

animals = [
    Duck(),
    Dog(),
    Worm()
]

for animal in animals:
    animal.say()
```

如果你添加一种新的动物，你需要给它一个 `say()` 方法，但除此之外，所有现有的代码都会像以前一样运行。

我没有为这些类编写 `__init__()` 方法，因为我们不需要用任何数据来初始化它们。如果构造函数不做任何事情，你就不需要实现它们。

## 抽象数据结构

`抽象数据结构`是一个比类和多态更古老的概念，可以追溯到早期的算法设计。不过，这些术语本质上含义相同。只是你在阅读算法相关内容时更可能听到“抽象数据结构”这个术语，而在阅读软件设计相关内容时更可能听到`接口`和`多态`。

`具体`数据结构是数据的表示形式，结合了我们可以用来查询和修改这些数据的操作。列表、元组、集合和字典都是数据结构，我们自己定义的类也是。`抽象`数据结构是对一个类型应具有的操作的定义，而不是它们的实现。可以将其视为对象必须拥有的方法的描述，以便我们的多态函数能够工作。它仅仅是对接口的描述。

当我们将抽象数据结构与算法一起使用时，这样做是因为算法可能需要以某种未指定的方式表示数据，只要算法能对数据执行某些操作，具体如何表示并不重要。具体实现在实际复杂度和渐近复杂度上可能有所不同。然而，只要具体实现满足我们对抽象数据结构的要求，算法的正确性就能得到保证。

抽象数据结构与多态相关，尽管作为一个概念，它们要古老得多。它们定义了一个接口，任何满足该接口的实现都可以被算法使用。例如，你可以根据性能需求插入任何实现。如果没有多态，如果你想尝试抽象数据结构的另一种实现，你可能仍然需要修改一些代码；但有了多态，你可以毫不费力地直接将一种实现替换为另一种。

在后续章节中，我们将看到不同的抽象数据结构以及如何实现它们。

## 魔法方法

到目前为止，我们已经看到了三个以双下划线开头和结尾的方法：`__init__()`、`__repr__()` 和 `__str__()`。如果你想初始化从类创建的对象，就需要使用 `__init__()`。这是你用来完成初始化的方法，它会在你构造对象时自动被调用。如果你想要对象的文本表示形式，`__repr__()` 和 `__str__()` 是两种不同的方式，用于不同的目的。但还有更多这样的双下划线方法，它们告诉 Python 如何在各种语法结构中使用你的对象。如果你想编写一个类，让 Python 能够测试它是否包含某个元素：

```
if x in obj:
    pass
```

或者如果你想遍历一个对象：

```
for element in obj:
    pass
```

你需要使用双下划线方法。同样，如果你想对对象进行下标操作：

```
obj[i]
obj[j] = k
```

或者对对象应用算术运算：

```
obj1 + obj2
obj1 * obj2
```

如果你不想使用这些魔法方法，也可以不用，但它们与 Python 的语法紧密相连，并且在许多情况下，它们会使你的类更易于使用。不要仅仅因为你能做到就给类添加一个加法方法，但如果你的对象是可以合理相加的，那么使用 `obj1 + obj2` 语法比使用 `obj1.add(obj2)` 会让代码更易于理解。

我不会列出所有你可以实现以使你的类适配 Python 语法的特殊方法。它们太多了，而且你大部分都会忘记；我知道我自己就是这样。当你觉得需要使用某个方法时，可以在 Python 文档中查找。但实际上，Python 内置类型能做的所有事情，你都可以让你的对象做到。

不要过度使用。你选择的方法以及 Python 语法如何与你的对象交互，会影响代码的可读性；在有助于提高可读性时使用它，否则就避免使用。

作为一个简短的例子，我们可以实现一个用于操作多项式的类。我实现了一个版本，你可以在某个点求多项式的值，并将两个多项式相加：

```
import itertools

class Polynomial(object):
    def __init__(self, coefficients):
        self.coefficients = coefficients

    def __repr__(self):
        return 'Polynomial({})'.format(self.coefficients)

    def __str__(self):
        terms = []
        for pow, coef in enumerate(self.coefficients):
            terms.append("{}*xˆ{}".format(coef, pow))
        return ' + '.join(terms)

    def __call__(self, x):
        res = 0
        for pow, coef in enumerate(self.coefficients):
            res += coef * x**pow
        return res

    def __add__(self, other):
        coefficients_pairs = \
            itertools.zip_longest(self.coefficients,
                                  other.coefficients,
                                  fillvalue = 0)
        new_coefficients = [a + b for a,b in coefficients_pairs]
        return Polynomial(new_coefficients)
```

我们将多项式表示为系数列表，从 `__str__()` 方法中，你应该能明白它是如何工作的。打印一个对象，结果应该很清楚。当存在负系数时，情况会有点难看，因为我们在它们之间写了加号，然后又是减号，但如果你感兴趣，可以修复它：

**练习：** 编写一个更美观的 `__str__()` 方法，使其不会在负系数前添加加号。

`__call__()` 方法告诉 Python 如何像函数一样求值一个对象。因为这里我们定义了 `__call__()`，所以我们可以像 `poly(x)` 这样求多项式的值。`__add__()` 方法实现了加法。将两个用系数列表表示的多项式相加，意味着我们必须按分量相加。如果一个列表比另一个长，我们需要对较长列表中的分量加零。函数 `itertools.zip_longest()` 会返回一对元素，匹配两个输入列表中的索引，并在我们超出较短列表的最后一个元素时，使用 `fillvalue` 参数作为较短列表的值。

试试看：

```
poly1 = Polynomial([1, 2])
poly2 = Polynomial([0, 1, 2])
poly3 = poly1 + poly2
```

**练习：** 从一个多项式中减去另一个多项式就像相加一样简单。在 `__sub__()` 方法中实现这个功能。注意不要修改两个原始多项式中的任何一个。

**练习：** 两个多项式相乘要复杂得多，但请尝试为这个类实现 `__mult__()` 方法。如果很难，那么将你的实现限制为与常数相乘。

**练习：** 猜猜我现在想让你对除法做什么？找出你需要实现哪个魔法方法，然后完成它。

在接下来的章节中，我们会在适合我们目标的地方使用选定的魔法方法。当你认为你的类应该支持你在 Python 中熟悉的其他数据类型的语法时，请记住它们。

## 类变量

当我们编写类似 `obj.attribute = value` 的代码时，就是在向对象中添加属性。因此，当我们编写以下代码时：

```python
class Patient(object):
    def __init__(self, name, height, weight):
        self.name = name
        self.height = height
        self.weight = weight
```

我们定义了一个构造函数，它会用姓名、身高和体重来初始化新对象。虽然不太常用，但你也可以向类本身添加属性。类也有自己的命名空间，你可以在其中放置变量。如果在类定义体内给变量赋值，该变量就会存在于类的命名空间中，例如：

```python
class Patient(object):
    all_patients = []
    def __init__(self, name, height, weight):
        self.name = name
        self.height = height
        self.weight = weight
        self.all_patients.append(self)
```

这里，我们向类添加了一个列表，而不是类的各个独立对象。我们可以通过对象看到类变量，因此可以使用 `self.all_patients` 来获取该列表，但这个列表并不存在于对象中，而是存在于类中。你可以通过类名或类的对象来获取它：

```python
george = Patient("George", 166, 89)
edward = Patient("Edward", 181, 79)
print(Patient.all_patients)
print(george.all_patients)
```

当你希望在类的对象之间共享某些内容，或者想要定义不想放在全局作用域中的常量或类似内容时，就可以使用类变量。

我提出这些内容是为了更详细地探讨定义类时会发生什么。就像定义函数时一样，你可以在一条语句中创建一个对象并为其命名。如果需要，你可以将类和函数赋值给不同的变量，也可以随意将它们传递给函数和方法调用。

对于函数，Python 在定义函数时不会执行函数体。这要等到你调用函数时才会发生。然而，对于类，Python 恰恰相反：它会运行类体内的代码。你在其中定义的每个变量都会成为类变量。这包括你赋值的变量和你定义的方法。方法定义只是创建方法对象并为其命名的组合。你在类中定义的所有内容都存在于该类中，但你也可以通过对象来访问它们。不过，反过来是不行的。你放入对象的值只保存在该对象中，不会在类的所有其他对象之间共享。例如，当我们调用 `__init__()` 并向 `self.x` 写入时，对于任何属性 `x`，我们访问的是对象，而不是类。

考虑以下代码：

```python
class MyClass(object):
    a = "A"
    def __init__(self):
        self.b = "B"
        self.__class__.c = "C"
    d = "D"
```

这里，我们定义了一个类全局变量 `a`，并且只有在创建对象时，我们才在 `__init__()` 中赋予它对象特定的值 `self.b`。如果我们想通过对象写入类变量，不能直接这样做。如果你写入 `obj.x = y`，你写入的是对象 `obj`。但我们可以获取对象的类 `obj.__class__`，然后写入该类。这就是我们对 `c` 所做的操作。如果我们在方法中直接给变量赋值，那么该变量就是局部变量，本例中的 `d` 就是如此，这与函数中的情况一样。

你放入对象的变量，例如 `self.b = "B"`，会进入一个字典，你可以通过 `obj.__dict__` 获取对象 `obj` 的字典：

```python
obj = MyClass("foo")
obj.__dict__
```

在这种情况下，它将是 `{'x': 'foo'}`。它只包含 `x`，因为我们没有将其他变量放入对象，而是放入了类或方法的局部环境中。

类也是一个对象，它也有一个字典，你可以通过以下方式获取：

```python
MyClass.__dict__
```

这个字典中的变量要多得多，因为类比我们自己的对象更复杂，但它会包含我们在类体中赋值或定义的类变量和方法。它们都会进入这个字典。

每个对象都有自己的字典，每个类——因为它们也只是对象——也都有自己的字典。对象共享类变量，因为对于它们来说，只有一个类对象，即我们在定义类时得到的那个。这些类变量并不作为副本存在于对象的字典中，而是存在于类的字典中。对象有各自独立的字典，其他变量就存放在那里，并且这些字典不共享，因为每个不同的对象都有一个不同的字典。然而，你可以使用相同的语法 `obj.x` 来获取对象变量和类变量，因为这种语法所做的不仅仅是查找字典。我们将在本章后面再讨论这个问题。

当你定义一个类时，你会执行类体的代码，你在其中定义的所有内容都会进入类的字典。你不会调用任何方法——你只是定义它们。这与函数的工作方式相同。当你创建一个对象时，你会使用该类的对象来执行 `__init__()`，并且可以在其中设置对象属性。

方法本质上只是定义在类内部的函数。你使用与定义函数相同的语法，尽管你应该始终有一个参数并将其命名为 `self`。将其命名为 `self` 并不是硬性规定，你不必这样做，但你总是需要一个作为对象本身的第一个参数。你同时定义它们并为它们命名。因为你为它们命名了，所以该名称最终会出现在类的命名空间中，并且你可以从对象中获取你的方法。

如果你愿意，也可以简单地将函数放入类中：

```python
def print_func(x, y):
    print(x.x + y)
class MyClass(object):
    def __init__(self, x):
        self.x = x
    def method(self, y):
        print(self.x + y)
    function = print_func
```

这里，我们有一个全局函数 `print_func()`，在 `MyClass` 类的对象中，我们有类变量 `method` 和 `function`。第一个是在类体内定义的，第二个是我们直接赋值的。不过，它们的工作方式相同。如果我们有一个 `MyClass` 类型的对象，那么我们可以获取 `method` 和 `function`，并且可以调用它们：

```python
obj = MyClass("foo")
print_func(obj, "bar")
MyClass.method(obj, "bar")
MyClass.function(obj, "bar")
obj.method("bar")
obj.function("bar")
```

所有五个调用都会打印出 "foobar"。这些调用之间的唯一区别在于我们放置 `obj` 参数的位置。当你调用函数 `print_func(obj, "bar")` 时，你需要给它两个参数，第一个参数应该是一个我们可以从中获取属性 `x` 的对象。你可以从类中获取 method 和 function（实际上没有必要区分函数和方法，所以我们就都叫它们方法吧）。当你从类的命名空间 `MyClass.method` 中获取它们时，你得到的是接受两个参数的函数/方法，就像 `print_func` 一样（毕竟，其中一个就是同一个函数）。

然而，当你从对象中获取方法时，在最后两次调用中，情况有所不同。当你编写 `obj.method` 或 `obj.function` 时，你得到一个可以调用的对象，但它比全局命名空间中的函数或我们从类中获取的函数少一个参数。当我们从*对象*中获取方法时，我们*绑定*了第一个参数，因此当我们调用方法时，`self` 将是 `obj`。这与我们在第 7 章中看到的 `bind1st()` 函数非常相似。因为我们总是将第一个参数绑定到对象本身，所以当我们从中获取函数时，我们将第一个参数称为 `self`。仅此而已。你可以看到，对于我们在类外部定义的函数，它同样有效。

正是在你从对象中获取方法时，你绑定了第一个参数。你不需要在此之前调用它。因此，你可以提取一个带有两个参数的方法，其中第一个是 `self`，现在你得到一个只接受一个参数的函数，因为第一个参数已经被绑定了：

```python
f = obj.function
f("bar")
```

如果你通过类而不是间接通过对象获取方法，则不会绑定第一个参数，此时你需要显式地将一个对象作为第一个参数传递给它：

```python
MyClass.method(obj, "bar")
MyClass.function(obj, "bar")
```

但这并非全部真相。我关于类的规则——你在类中定义变量，如果这些变量持有可调用的对象，那么类似 `obj.method` 的写法会绑定第一个参数——是正确的。但这仅适用于*类变量*，而非对象属性。如果你将一个函数放入对象中：

```python
def f(x,y):
    return x + y
class MyClass(object):
    def __init__(self):
        self.f = f
obj = MyClass()
obj.f(1, 2)
```

那么当你通过 `obj.f` 提取该函数时，它仅仅是一个普通函数。*那个*变量并不位于*类*中，而是位于*对象*中，并且你从对象获取属性时，这些属性不会被修改。

嗯，Python 足够灵活，你可以改变这条规则，但默认情况下，你从对象的字典中获取的就是你放入的内容，而从类的字典中获取的变量则可能表现不同。属性的具体工作机制相当复杂，但我将在下一节描述它们的典型工作方式，并在后续章节中给出完整解释。

无论如何，如果你想要一个始终绑定 `self` 的方法，请在类定义内部定义它，或者编写一个以对象作为第一个参数的函数，并将其赋值给类变量。如果你想要一个无需绑定第一个参数即可获取的函数，那么请将其放入对象中而非类中，或者直接从类中获取该函数，而不是通过对象。

如果你现在感到头晕目眩，觉得这一切过于复杂，我请你深呼吸并冷静下来。你极少会将函数放入类变量中，如果你只编写方法（并记住它们需要 `self` 参数），那么完全无需担心。当你需要类变量和方法时，直接使用它们；当属性不应在对象之间共享时，则将它们放入对象中。

## 属性（简化版）

像获取对象属性 `obj.attribute` 这样简单操作的背后机制，实际上非常灵活且相当复杂。如果你理解了它，就能扎实掌握对象和类背后的面向对象哲学，并理解为何从不同类的对象获取属性，以及访问类属性与对象属性时，属性会有不同的表现。

然而，整个机制可能相当抽象，你当然不需要了解它来实现自己的数据类型。在日常编程中，你几乎不会考虑它。本节将描述访问属性的典型工作方式，这也是你自己的类和对象的默认行为——除非你在接下来的三节中深入探索更底层的魔法。

除非你在开发复杂的框架，否则默认行为将覆盖你 95% 的代码。在剩余的 5% 中，有 4.9% 使用了所谓的*描述符*，读完本节后你可以放心地跳转到那个标题的章节。这些描述符利用了接下来三节中的魔法，但你可以在不理解其工作原理的情况下使用它们。我将接下来的三节纳入本书，是因为它们能让你一窥面向对象编程中我们未涉及的力量和灵活性，但如果你愿意，可以跳过它们，仍然能跟上本书后续内容。

### 属性查找机制

让我们构建一个类并创建一个对象，来看看属性查找是如何工作的：

```python
class MyClass(object):
    x, y = "foo", "bar"
    def m(self):
        pass
    def __init__(self):
        self.x = "qux"
        self.z = "qax"
    def f(x): pass
    self.f = f
obj = MyClass()
```

如果你检查对象和类的字典：

```python
print(obj.__dict__)
print(MyClass.__dict__)
```

你会看到对象拥有 `x`、`z` 和 `f` 的值，而类则拥有 `x`、`y` 和 `m` 等。

当你为属性赋值时：

```python
obj.foo = "bar"
MyClass.baz = "foo"
```

默认行为始终是将值放入相应的字典中——对象字典或类字典。

然而，当你请求一个已存在的属性时，可能会执行更多操作：

1.  如果你请求 `obj.attribute` 且 `attribute` 存在于 `obj.__dict__` 中，你将直接获取字典中的值。你得到的就是它原本的样子，不会被修改。

这意味着 `obj.x`、`obj.z` 和 `obj.f` 会获取 `obj.__dict__` 中的三个值，并且 `obj.f` 是一个函数，而不是绑定方法。`obj.__dict__` 和 `MyClass.__dict__` 中都存在 `x`，但你会获取对象中的那个，因为查找总是先查看对象的字典。如果在那里找到了要找的内容，就不会再去其他地方查找。

对于类也是同样的规则。如果你请求 `MyClass.x`、`MyClass.y` 或 `MyClass.m`，你会从 `MyClass` 的字典中获取值，并且 `MyClass.m` 就是字典中的值；它不会被修改为绑定方法。

2.  如果你请求 `obj.attribute` 且 `attribute` *不*存在于 `obj.__dict__` 中，那么你会转而查找 `obj.__class__.__dict__`，即类的字典。如果在这里找到了你要找的内容，你会得到它，但如果它是一个函数或方法，在返回之前会将第一个参数绑定到 `obj`。

这意味着如果我们请求 `obj.y`，我们会得到与请求 `MyClass.y` 相同的值，因为我们在同一个字典中找到了 `y`。然而，如果我们请求 `obj.m`（这是一个方法），我们会得到*绑定*方法，而当我们直接用 `MyClass.m` 从类中请求 `m` 时，则不会得到绑定方法。

当你访问描述符时，第二条规则会有一个修改，你可以在“描述符”一节中了解。还有另一条规则：如果在类的字典中找不到，你会搜索所谓的超类，我们将在下一章中介绍。如果你在任何字典中都找不到 `attribute`，默认情况下会引发异常。

这些规则是标准行为，也是你在几乎所有编写的代码中使用的规则。但你可以修改这些规则，在极少数情况下，这可能是一个强大的工具。如果你发现自己需要做类似的事情，接下来的三节会给你一些思路。如果你只想继续学习编程和算法，现在可以跳到“描述符”一节。

## 对象、类与元类

获取属性的规则是 Python 特有的，尽管其他语言也有类似规则。其背后的概念模型是面向对象语言中类的终极模型；许多语言只是近似实现，而像 Python 这样完全实现的语言寥寥无几。这并不是你编写 Python 代码`必须`了解的知识——即使从未思考过它，你也能愉快地编程，但如果不具备相应的思维模型来理解，某些 Python 特性可能会显得像魔法一样。如果你愿意接受偶尔发生的神奇现象，完全可以跳过本节；但若继续阅读，你将看到一种优雅的方式来思考对象和类。

对象和类的工作规则既简单又复杂。简单是因为实际上只有一条规则，复杂则是因为这条规则被用来实现复杂的行为。这条规则就是：一切皆对象，所有对象都有定义其行为的类。

这也意味着类也是对象，并且它们也有类（称为元类，因为它们是类的类）。正如类定义了对象的行为，元类定义了类的行为。我们对对象能执行的每个操作都由对象的类定义；我们对类能执行的每个操作都由类的元类定义。

当你请求对象的属性 `obj.attribute` 时，对象的类定义了此操作的含义（下一节将具体说明）。这与类定义两个对象相加 `x + y` 或打印对象 `print(x)` 的含义并无不同，这些操作都是通过魔法方法实现的。同样，如果你请求类的属性 `MyClass.attribute`，则由 `MyClass` 的元类定义其含义。

元类也是一个对象——因为一切皆对象——所以它也有定义*自身*行为的类。这可能导致无限延伸的类的类序列，但语言通过让一个终极元类成为自身的类来解决这个问题。我们无需定义它或做任何事；它是语言的一部分，我们对此无能为力。

因此，当我们定义一个类时，Python 会为其分配一个决定其工作方式的元类。你可以指定不同的元类，也可以定义自己的元类（因为你可以定义类），但这远远超出了本书的讨论范围。

你极少需要编写元类。它们在某些框架中被使用，在这些框架中，重新定义类的行为能极大简化使用框架时必须编写的代码，但除此之外，元类几乎没有其他用途。除了玩弄语言特性之外，我想我这辈子大概只写过一两个元类，甚至不确定那是否是最佳方案。但元类确实存在；它们定义了类的行为，而我们定义的所有类都使用默认的元类，名为 `type`。当我们在 `class` 声明中的括号里写上 `object` 时，就会得到这个默认元类。如果我们使用继承自 `object` 的父类，也会得到它，但关于继承的更多内容将在下一章讨论。`type` 的类（即其元类）就是 `type` 本身，因此在这里，我们就遇到了那个阻止我们无限追溯类的元类的循环。

尝试执行以下代码：
```
class MyClass(object):
    pass
print(type(MyClass))
obj = MyClass()
print(type(obj))
```
第一个 `print` 语句会输出 `<class 'type'>`，第二个会输出 `<class '__main__.MyClass'>`（其中 `__main__` 可能因代码所在文件不同而有所变化）。这意味着 `MyClass` 的类型（即它的类）是 `type`，而实例 `obj` 的类是 `MyClass`。对于你对实例 `obj` 执行的任何操作，Python 都会询问 `MyClass` 如何处理。由于在类定义中包含了 `object`，你会免费获得一些功能，因此你的对象能做的事情比你显式定义在 `MyClass` 中的更多。但 `MyClass` 和 `object` 的联合功能决定了类为 `MyClass` 的对象的行为。在图 11-1 中，你可以看到 `obj`、`MyClass` 和 `type` 如何作为对象和类相互关联。

![../images/511167_1_En_11_Chapter/511167_1_En_11_Fig1_HTML.png](img/511167_1_En_11_Fig1_HTML.png)
图 11-1
类型为 MyClass 的对象的类与元类

当你创建对象时，它的类决定了如何创建。默认情况下，正如我们之前所见，它会通过一些魔法创建对象，然后调用 `__init__()` 以便你进行自己的初始化设置。之后对象创建完成，你就可以获取它了。

类似地，如果你定义一个类，那么你就是在创建一个对象。定义类的语法不同，但你*确实*是在创建一个对象。元类决定了如何创建实际的类对象（它使用魔法方法来完成此操作，就像我们使用 `__init__()` 来创建对象一样）。

一旦你有了一个类，对其执行的操作（如访问属性）会调用元类中的魔法方法——就像对对象的操作会调用对象类中的魔法方法一样。对象/类 与 类/元类 之间的关系是相同的。

本书不会深入探讨元类——它们对于我们所需的内容来说过于高级——但我提及它们是为了解释，即使是像为不同对象获取属性这样简单的操作，也可能产生不同的行为。

## 获取属性

那么，获取和设置属性又是怎么回事？为什么获取方法时行为会不同（并且取决于它是位于类中还是对象中，以及你是通过对象还是类来获取它）？

简单的答案是，获取属性涉及调用一个魔法方法；它被称为 `__getattribute__()`，并且方法可以做任何它们想做的事情。不同的类可以实现不同的版本——我们之前看到的默认行为之所以存在，是因为我们在类定义中写了 `(object)`——而类与对象的行为可以不同，因为它们的元类可以实现不同的 `__getattribute__()` 方法。

尝试实现这个类
```
class MyClass(object):
    foo = "bar"
    def __getattribute__(self, name):
        print(self, "wants", name)
        return 42
```
然后运行这段代码：
```
obj = MyClass()
print(obj.foo)
print(obj.bar)
print(MyClass.foo)
```
你会看到，访问 `obj.foo` 和 `obj.bar` 会分别以名称 `foo` 和 `bar` 调用 `__getattribute__()`，并且你会得到返回值 42。对象字典中是否包含 `foo` 或 `bar` 并不重要，因为我们实现的 `__getattribute__()` 并不会去查找字典。它不必这样做；这只是默认实现的行为。

当我们访问 `MyClass.foo` 时，我们得到的是默认行为。我们向类中添加了 `__getattribute__()`，这改变了 `obj.attribute` 的行为，但类本身仍然使用其元类的实现。

如果你想改变向类请求属性时的行为，你必须修改元类中的 `__getattribute__()`。以下代码实现了这一点：
```
class Meta(type):
    def __getattribute__(self, name):
        print("Your class", self, "is trying to get", name)
        return 13

class MyClass(object, metaclass = Meta):
    def __getattribute__(self, name):
        print(self, "wants", name)
        return 42

obj = MyClass()
print(obj.foo)
print(obj.bar)
print(MyClass.foo)
```
由于我们的 `MyClass` 是一种 `object`，`Meta` 是一种 `type`，而 `type` 正是我们用于元类的对象种类。我们通过在类定义中指定 `metaclass = Meta` 选项，来声明它应该是 `MyClass` 的元类。我不会进一步深入元类的行为。

使用这段代码，最后一行 `print(MyClass.foo)` 会调用 `Meta` 中的 `__getattribute__()` 方法。

考虑到 `__getattribute__()` 的默认行为（我们先在对象的字典中查找，然后在类的字典中查找），我们可能会问自己，第二步是否就是向类请求属性，从而调用它的 `__getattribute__()`。

运行这段代码来找出答案：
```
class Meta(type):
    def __getattribute__(self, name):
        print("Your class", self, "is trying to get", name)
        return 13

class MyClass(object, metaclass = Meta):
    foo = "bar"

obj = MyClass()
print(obj.foo)
```
你会发现，当我们请求 `obj.foo` 时，我们得到了类变量 `foo`，但*并没有*调用 `Meta` 的 `__getattribute__()`。无论默认实现做了什么，它都没有以这种方式向元类请求帮助。当然，它并非必须这样做，但它本可以；然而它没有。

要调用元类的 `__getattribute__()`，我们需要向类本身请求属性，而由于该方法没有被运行，我们并没有这样做。默认的查找实现能够访问类的字典，而完全不需要调用 `__getattribute__()`（因此它甚至不能通过 `self.__class__.__dict__` 来实现，因为那将是在请求属性 `__dict__`）。^(³⁴)

这引出了编写你自己的 `__getattribute__()` 时的一个问题：你*每次*尝试获取属性时都会调用它。如果你试图像下面这样实现类似于默认行为的功能：
```
class MyClass(object):
    foo = "bar"
    def __getattribute__(self, name):
        if name in self.__dict__:
            return self.__dict__[name]
        else:
            return self.__class__.__dict__[name]

obj = MyClass()
print(obj.foo)
```
你会遇到无限递归。当我们尝试查找 `self.__dict__` 时，会调用 `__getattribute__()`，然后它会尝试获取 `self.__dict__`，这又会调用 `__getattribute__()`，如此循环往复。

你可以通过使用绕开这个问题的默认实现来避免它：
```
class MyClass(object):
    foo = "bar"
    def __getattribute__(self, name):
        d = super().__getattribute__("__dict__")
        cls_d = super().__getattribute__("__class__").__dict__
        return d[name] if name in d else cls_d[name]

obj = MyClass()
print(obj.foo)
```
`super().__getattribute__()` 是继承机制的一部分（参见下一章），它告诉 Python 使用我们从类定义中写 `(object)` 所得到的方法，而不是我们自己实现的方法。它使用了“超类实现”。这允许我们访问属性而不调用我们自己的方法，从而避免了无限递归。

如果我们以这种方式实现了自己的属性查找，当然，我们仍然无法获得完整的默认行为。我们可以获取对象字典和类字典中的变量，但我们无法绑定方法。尝试比较以下代码：
```
class MyClass(object):
    def m(self): pass
    def __getattribute__(self, name):
        d = super().__getattribute__("__class__").__dict__
        res = super().__getattribute__(name)
        return d[name], res

obj = MyClass()
print(obj.m)
```
在这里，我们从 `obj.m` 得到两个值：我们在类字典中找到的对象，以及如果我们使用默认的 `__getattribute__()` 会得到的对象。第二个是绑定方法；第一个只是函数 `MyClass.m`。

还有另一种介入属性查找的方法，它不会替换默认的 `__getattribute__()` 方法，但允许我们在查找方法失败时进行捕获。如果属性查找在对象、类或超类（当存在继承时）中找不到该属性，那么它通常会引发异常，但如果我们定义了魔法方法 `__getattr__()`，它就会转而调用该方法。

尝试运行这段代码：
```
class MyClass(object):
    foo = "foo"
    def __init__(self):
        self.bar = "bar"
    def __getattr__(self, name):
        print("You tried to get", name)

obj = MyClass()
obj.foo
obj.bar
obj.baz
```
我们没有实现 `__getattribute__()` 方法，因此我们得到的是默认行为。当我们请求 `obj.foo` 时，我们得到类变量；当我们请求 `obj.bar` 时，我们得到对象变量；而当我们请求 `obj.baz` 时，通常我们会得到一个异常，但相反，Python 调用了 `__getattr__()` 方法。

在极少数情况下，你可能想要改变属性访问的工作方式，通常你可以通过 `__getattr__()` 来处理。如果你想在*常规查找之前*修改行为，这还不够——这时你确实需要 `__getattribute__()`——但 `__getattr__()` 几乎总是两者中更好的选择。话虽如此，你极少需要用到其中任何一个。

现在你应该对为什么根据是从类还是对象获取变量，我们会得到不同的行为有了一些概念。我们*实际上*并没有得到不同的行为；我们调用的是不同的方法。不同的类可以以不同的方式实现它们。这些方法可以根据它们找到的内容以及在哪里找到它们，返回修改后的对象。

## 设置属性

在设置属性时，我们也可以重新定义其行为。与 `__getattribute__()` 和 `__getattr__()` 不同，我们不需要为此准备两个独立的方法，因为同时保留通用方法和字典中未存储属性时调用的方法并无意义。设置属性时也不会遇到递归问题，因为通常很容易避免递归写入。

**切勿这样做**，否则会导致无限递归：
```
def __setattr__(self, name, value):
    print("你试图将", name, "设置为", "value")
    self.do_not_do_this = 42
```
不过，你可以使用对象的字典，因为 `self.__dict__` 是读取属性而非赋值，因此可以这样操作：
```
class MyClass(object):
    def __init__(self):
        self.foo = 42
    def __getattr__(self, name):
        print("你试图获取", name)
        return "没有这个属性！"
    def __setattr__(self, name, value):
        print("你让我将", name, "设置为", value,
              "(但实际设置了'foo')")
        self.__dict__[name] = 'foo'

obj = MyClass()
print(obj.foo)
print(obj.bar)
obj.bar = 42
print(obj.bar)
```
当我们创建 `obj` 时，对 `self.foo` 的赋值会调用 `__setattr__()`。该方法确实将“foo”放入了字典，但它作弊了，忽略了实际传入的值。我们得到的是“foo”而不是 42。当我们获取属性时，`__getattribute__()` 从字典中取出该值（得到“foo”），但不会调用 `__getattr__()`。只有在访问 `obj.bar` 时（且调用返回 `None`），才会调用 `__getattr__()`。随后我们对 `obj.bar` 赋值，`__setattr__()` 将字典中的“bar”映射为“foo”，最终我们获取到的就是这个值（且不会调用 `__getattr__()`）。

**练习：** 请坐下来仔细研读这段代码，画出属性访问和赋值的工作流程，并标注各函数被调用的时机。虽然我已描述过，但逐步推演仍是很好的练习，能确保你真正理解。

## 属性（Properties）

现在你知道了如何改变对象访问属性的方式，但通过 `__getattribute__()` 和 `__setattr__()` 重写所有属性访问逻辑通常有些大材小用。通常我们只想修改个别属性的处理方式，而保持其他属性不受影响。实现这一目标的协议是下一节的主题。本节我将先给出一个激励性示例，引出我们称之为**属性（properties）** 的概念。

想象一下，我们有一个处理几何对象的应用程序，其中一种对象是圆形。出于某种原因，我们需要知道它们的半径和面积。一个不错的实现可能如下：

```python
import math
class Circle(object):
    def __init__(self, radius):
        self.radius = radius
        self.area = math.pi * radius**2
```

我们将这两个属性作为实例属性，并在构造函数中设置。如果从不修改它们，这是一个很好的设计（如果半径从不改变，一次性计算面积也是合理的）。

但假设数月或数年后，我们确实需要修改半径。这时就出现了潜在问题。如果执行以下代码：

```python
circ = Circle(2)
print(circ.radius, circ.area)
circ.radius = 4
print(circ.radius, circ.area)
```

我们当然会发现半径已更改，但面积并未更新。设置新的 `radius` 属性时，`area` 不会自动更新。

我们可以要求类的用户在修改半径时记得同时更新两个属性，但这种方法不安全。容易遗忘，且一旦出错很难调试。更好的做法是更新类，使两个属性始终保持一致。

一种方法是在请求面积时始终重新计算，可以通过方法实现：

```python
class Circle(object):
    def __init__(self, radius):
        self.radius = radius
    def get_area(self):
        return math.pi * self.radius**2
```

另一种方法（如果你需要面积的频率远高于更新半径的频率，并希望节省一点计算时间）是在每次设置半径时更新面积：

```python
class Circle(object):
    def set_radius(self, radius):
        self.radius = radius
        self.area = math.pi * radius**2
    def __init__(self, radius):
        self.set_radius(radius)
```

两种方法都不错，但用户必须为第一个类调用 `get_area()` 而非使用 `area` 属性，为第二个解决方案调用 `circ.set_radius(value)` 而非直接写 `circ.radius = value`。使用第一种方案时，用户访问 `circ.area` 会报错，因为不再有 `area` 属性；使用第二种方案时，`circ.radius = value` 会引发异常，并破坏对象的一致性。无论使用哪个版本，你都需要回到所有现有代码中，将其更新为新接口。这很烦人。

有些编程学派主张始终使用方法访问属性，绝不允许用户直接查看属性，正是为了避免此类问题。如果始终使用方法（即使它们只返回一个属性），你总可以更改方法的实现而保持接口不变。Python 没有采用这种方法，因为我们可以改变属性访问的工作方式，从而保留 `circ.radius` 和 `circ.area` 的接口，并允许通过 `circ.radius = value` 更新半径，同时运行代码确保对象的一致性。

如果我们想修改 `circ.area`，使其始终根据半径计算面积，可以利用 `__getattr__()`：

```python
class Circle(object):
    def __init__(self, radius):
        self.radius = radius
    def __getattr__(self, name):
        if name == 'area':
            return math.pi * self.radius**2
        else:
            return super().__getattribute__(name)
```

在这里，只要 `area` 不在对象的字典中，我们调用 `circ.area` 时就会计算面积。如果你希望确保用户永远不会手动设置 `area`，可以更新 `__setattr__()` 来阻止它：

```python
class Circle(object):
    def __init__(self, radius):
        self.radius = radius
    def __setattr__(self, name, value):
        if name == 'area':
            print("no way!")
        else:
            super().__setattr__(name, value)
    def __getattr__(self, name):
        if name == 'area':
            return math.pi * self.radius**2
        else:
            return super().__getattribute__(name)
```

现在，显式设置 `area` 是不可能的^(³⁵)，但你可以将其作为对象属性 `circ.area` 来请求，并会得到计算后的返回值。

如果我们想采用另一种方法，并介入尝试更新半径时的操作，可以这样写：

```python
class Circle(object):
    def __setattr__(self, name, value):
        if name == 'radius':
            self.__dict__['radius'] = value
            self.__dict__['area'] = math.pi * value**2
        elif name == 'area':
            print("no way!")
        else:
            super().__setattr__(name, value)
    def __init__(self, radius):
        self.radius = radius
```

使用这个类，我们可以设置半径，这将触发面积的计算。该类将同时拥有 `radius` 和 `area` 属性，我们可以像访问普通属性一样访问它们，但除了设置半径之外，无法以任何其他方式更改它们。

尽管这看起来很复杂，但拥有可以介入读写操作的属性其实相当常见。你经常会遇到这样的情况：原本简单的数据对象，现在在读取或写入时必须执行某些代码（这就是为什么有一种学派认为，从一开始就不应该直接访问属性）。我们总是可以通过定义 `__getattr__()` 和 `__setattr__()` 来规定读写属性的行为，但这总会变得像我们刚才看到的那样复杂。更糟糕的是，如果你有一两个以上的属性需要赋予特殊行为，就必须将所有逻辑都添加到这两个方法中，这很快就会变得一团糟。

如果这是我们经常要做的事情，那么可以放心地断言，它并不像前面的例子所暗示的那么复杂。有一种方法可以针对特定属性，独立于所有其他属性，并且无需触碰 `__getattr__()` 和 `__setattr__()`，来指定读写操作的行为。我将在下一节向你展示其完整且复杂的规则，以及你现在作为程序员如何使用它。

下面是我们通常实现始终计算面积的类的方式：

```python
import math
class Circle(object):
    def __init__(self, radius):
        self.radius = radius
    def get_area(self):
        return math.pi * self.radius**2

    # 这就是魔法所在
    area = property(get_area)
```

魔法发生在包含 `property()` 的那一行。在这里，我们说属性 `area`（它是一个类变量，但不必担心这一点）是一个通过调用 `property(get_area)` 创建的对象。`property()` 是一个类，但我们暂时不需要详细研究它。它只是给我们一个对象，我们将其作为 `area` 存储在 `Circle` 类中。当我们访问属性时：

```python
circ = Circle(2)
print(circ.radius, circ.area)
```

`circ.area` 会调用我们传递给 `property` 的方法，即 `get_area()`。因此，通过创建一个 `property` 对象并将其放入我们的类中，我们告诉 Python 在尝试获取该属性时调用我们的方法。如果你尝试写入 `area`，即 `circ.area = 42`，将会得到一个错误。我们创建的 `property` 对象允许我们通过调用方法来读取值，但不允许写入。我们无法写入，因为我们没有告诉它如何写入。如果我们还想支持写入，就需要第二个方法：

```python
import math
class Circle(object):
    def __init__(self, radius):
        self.radius = radius
    def get_radius(self):
        return self._radius
    def set_radius(self, value):
        self._radius = value
        self.area = math.pi * self._radius**2

    # 这就是魔法所在
    radius = property(get_radius, set_radius)
```

这里，我们改为修改了 `radius` 属性。现在它是一个 property，因为我们给了它两个方法，第一个方法会在尝试读取半径时被调用，第二个方法会在写入半径时被调用。在这些方法中，我们使用 `self._radius`（注意下划线）来存储实际值。我们不能使用 `self.radius`，因为那会调用其中一个方法，从而导致无限递归。典型的解决方案是，如果你需要，就将值存储在一个以下划线开头的属性中。

`property` 类实际上允许最多三个方法。第一个是我们读取属性时想要调用的方法，第二个是写入属性时想要调用的方法，第三个是尝试删除属性时想要调用的方法（例如，如果我们写 `del circ.radius`）。如果你没有提供某个方法，或者使用了 `None`，那么尝试执行相应的操作将会导致错误。因此，举例来说，如果我们允许用户写入 `radius` 但不允许读取（无论出于何种奇怪的原因），我们可以将类修改为：

```python
import math
class Circle(object):
    def __init__(self, radius):
        self.radius = radius
    def set_radius(self, value):
        self._radius = value
        self.area = math.pi * self._radius**2

    # 这就是魔法所在
    radius = property(None, set_radius)
```

使用 property，你可以为一个属性定义一到三个方法，让 Python 在读取、写入或删除该属性时调用这些方法。你无需为了做到这一点而修改属性的魔法方法，并且可以独立于所有其他属性来处理每个属性。

property 的工作方式依赖于另一套规则，即 Python 如何使用其默认方法访问属性。这将是下一节的主题。

## 描述符

除了函数和方法之外，还有一类对象，当对象和类将其作为属性请求时，会以不同的方式对待它们。定义了 `__get__()`、`__set__()` 或 `__delete__()` 中任意一个方法的类的对象被称为*描述符*或*数据对象*，或者说它们实现了*数据模型*，并且根据你试图对它们进行的操作，它们会被区别对待。当你获取属性 `obj.attribute` 时，会调用 `__get__()` 方法。当你写入 `obj.attribute` 时，会隐式调用 `obj.attribute.__get__()`。当你给属性赋值时，会调用 `__set__()` 方法，`obj.attribute = value` 相当于 `obj.attribute.__set__(value)`。而 `__delete__()` 方法则用于处理你显式删除属性 `del obj.attribute` 的情况。

如果你使用默认的方法来获取属性，将会发生以下情况：如果你通过类访问一个对象（见图 11-2 (A)），你会使用它的元类方法。那么：

*   `cls.attribute` 会发现该属性有一个 `__get__()` 方法，调用它，并返回值。
*   `cls.attribute = value` 会改变类中的属性变量——它不会调用 `__set__()`。
*   `del cls.attribute` 会从类中删除该属性。它不会调用 `__delete__()`。

如果你通过一个对象（一个普通对象，而不是它的类，图 11-2 (B)）来访问，那么如果该属性在对象本身中：

*   `obj.attribute` 会返回该对象，但不会调用 `get()`。
*   `obj.attribute = value` 会将 `value` 写入属性，而不会调用 `__set__()`。
*   `del obj.attribute` 会删除该属性，而不会调用 `__delete__()`。

最后（图 11-2 (C)），如果你通过一个对象访问，并且该属性在其类中：

*   `obj.attribute` 会调用 `__get__()` 并返回值。
*   `obj.attribute = value` 会调用对象的 `__set__()` 方法。
*   `del obj.attribute` 会调用对象的 `__delete__()` 方法。

请注意，根据对象或类所属的类（是类还是元类）以及你找到属性的位置，行为会有所不同。当然，所有这些行为都可以通过修改我们之前看到的用于获取和设置属性的各种方法来改变。`__get__()`、`__set__()` 和 `__delete__()` 协议的存在，是为了让你无需为类编写新方法就能改变获取属性的行为。

## 装饰器的回归

回顾第 7 章，如果你有一个函数 `f()` 并编写：

```python
def g():
    pass
g = f(g)
```

那么 Python 会为你提供简写形式：

![../images/511167_1_En_11_Chapter/511167_1_En_11_Fig2_HTML.png](img/511167_1_En_11_Fig2_HTML.png)

图 11-2

访问描述符

```python
@f
def g():
    pass
```

这（实际上）意味着相同的事情。这种用于装饰函数的语法同样适用于方法。我们可以编写一个装饰器来记录每个方法调用，如下所示：

```python
from datetime import datetime
def logged(method):
    def other_method(*args, **kwargs):
        now = datetime.now()
        print("{}: calling {}".format(now, method.__name__))
        return method(*args, **kwargs)
    return other_method
```

并像这样使用它：

```python
class Foo(object):
    @logged
    def say_hi(self):
        print("hi")
```

当我们在类定义内部使用装饰器时，我们用它来调用一个方法，但这没有实际区别。我们从 `logged()` 返回一个函数，但我们将该结果写入类中的 `say_hi`，一旦一个函数被放入类中，它就完全是一个方法了。这两种可调用对象类型之间的差异非常微小，你完全无需关心。

## 类装饰器

装饰器不一定非得是函数。你可以使用与函数相同的语法来调用类，并且由于 `@decorator` 表示法只是调用函数并将结果赋值给变量的简写形式，如果调用表示法相同，那么装饰器就能工作。因此，我们也可以编写一个类装饰器。使用装饰器的结果是一个对象，其构造函数将函数或方法作为输入。我们可以重写 `logger` 装饰器，以便将日志条目收集到一个列表中，稍后打印出来：

```python
from datetime import datetime
class logged(object):
    log = []
    def __init__(self, f):
        self.f = f
    def __call__(self, *args, **kwargs):
        now = datetime.now()
        self.log.append(f"{now}: calling {self.f.__name__}")
        return self.f(*args, **kwargs)

@logged
def foo():
    print("hi")

foo()
print(logged.log)
```

`__call__()` 魔术方法用于处理我们调用像 `foo()` 这样的对象的情况。因为 `foo` 是应用装饰器的结果，所以它是一个 `logged` 类型的对象，而不是一个函数。只要它实现了 `__call__()`，这就不重要，因为我们仍然可以调用它。

在这个类中，我将日志列表设为类的一部分，而不是实例变量，这样我就可以通过 `logged.log` 获取它。你也可以将其设为实例变量。使用当前的解决方案，所有被装饰的函数共享一个日志；如果你在 `__init__()` 中将其设置为 `self.log`，从而将日志设为实例变量，那么每个被装饰的函数都会有自己独立的日志。

## 描述符协议

现在你可能会想，既然我们可以对函数和方法都使用装饰器，并且可以返回函数和对象，那么我们也应该能够将新的 `logger()` 装饰器用于方法。恐怕没那么快。回想一下，函数和方法，当它们位于类中并且我们通过类的对象访问它们时，它们的第一个参数会被绑定。其他类型的对象不会以这种方式被绑定。我们定义的 `logger` 是一个类；当我们将其用作装饰器时，我们得到的是该类的一个对象，而不是一个函数或方法。因此，我们不会自动绑定它。如果你尝试这样做，会得到一个错误：

```python
class Foo(object):
    @logged
    def say_hi(self):
        print("hi")

foo = Foo()
foo.say_hi()
```

我们需要告诉 Python 这类对象应该被绑定。为此，我们可以使用描述符规则。我们需要定义一个名为 `__get__()` 的方法，当访问 logger 对象时，该方法会被调用。当你在类中有一个对象 `x`，并写下 `obj.x` 时，Python 会首先检查 `x` 是否实现了 `__get__()`。如果是，则返回调用该方法的结果。只有当它没有 `__get__()` 时，才会返回对象本身。我们可以添加一个 `__get__()` 方法，以便在调用 `logged` 方法时绑定对象：

```python
class logged(object):
    def __init__(self, f):
        self.log = []
        self.f = f
    def __call__(self, *args, **kwargs):
        now = datetime.now()
        self.log.append("{}: calling {}".format(now, self.f.__name__))
        return self.f(*args, **kwargs)
    def __get__(self, obj, cls):
        def bound(*args, **kwargs):
            return self(obj, *args, **kwargs)
        return bound
```

这里，我将 `log` 对象放在实例中，以尝试一些新东西。如果你愿意，也可以将其放回类变量中。`__call__()` 方法没有改变；它按原样工作得很好，而 `__get__()` 方法包装了对对象本身的调用，从而绑定了 `self`。

这对于一个既能用于函数又能用于方法的装饰器来说已经足够了，但 `__get__()` 的一个问题是，该方法的返回值始终是你访问装饰对象时得到的结果。现在你无法通过常规方式获取对象本身。如果你写下

```python
foo = Foo()
foo.say_hi
```

那么 `foo.say_hi` 是一个绑定方法，而不是 `logged` 对象。

你仍然可以获取该对象，例如，通过类的 `__dict__`：

```python
Foo.__dict__['say_hi'].log
```

这绕过了描述符规则，但你无法再直接获取该属性。不过，我们可以利用协议的另一特性，找到一种更优雅的方式来获取日志。如果我们通过类访问属性，仍然会调用 `__get__()` 方法，但 `obj` 参数将为 `None`。因此，我们可以据此判断是通过对象还是通过类访问 logged 方法，从而在第一种情况下返回绑定方法，在第二种情况下返回日志：

```python
from datetime import datetime
class logged(object):
    def __init__(self, f):
        self.log = []
        self.f = f
    def __call__(self, *args, **kwargs):
        now = datetime.now()
        self.log.append(f"{now}: calling {self.f.__name__}")
        return self.f(*args, **kwargs)
    def __get__(self, obj, cls):
        if obj is None: # 我们通过类访问
            return self.log

        # 如果执行到这里，obj 不为 None，因此返回
        # 一个绑定方法。
        def bound(*args, **kwargs):
            return self(obj, *args, **kwargs)
        return bound

class Foo(object):
    @logged
    def say_hi(self):
        print("hi")

x = Foo()
x.say_hi() # 获取并调用绑定方法
print(Foo.say_hi) # 获取日志项列表
```

Python 标准库中有大量用于修改方法和类的装饰器。其中许多利用描述符规则为你的代码实现有用的抽象。本书不会逐一介绍它们，但我们会偶尔使用一些。随着你 Python 经验的增长，你会学到更多。

脚注 1   2