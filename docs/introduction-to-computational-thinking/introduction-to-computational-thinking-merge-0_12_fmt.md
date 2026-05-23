# 12. 类层次结构与继承

方法和基于方法的多态性是面向对象编程的核心思想，随着你在编程生涯中的进步，你还会学到更多相关知识。但在面向对象中，还有一个额外的特性，用于将一个类的实现继承到另一个类中。你可以构建类型层次结构，其中某些类型可以重用其他类型的代码。这在许多系统背后的软件工程中至关重要，本章我们将初步了解其含义。

## 继承的基本概念

我们已经看到，在类名后的括号中可以放入两个不同的名称：`object` 和 `Exception`，现在是时候看看它们的作用了：

```python
class Patient(object):
    pass

class NegativeError(Exception):
    pass
```

它们实际上做了很多事，是真正意义上的“很多”，我在这里只能让你略窥门径——关于这个主题，有整本书的篇幅比本书还长。这种机制被称为继承，是许多面向对象语言的关键。如果你读到某语言是面向对象的，它就会具备类似的特征。

继承的两个主要目的是指定类型层次结构和重用代码。前者在 Python 中并不那么重要，因为 Python 乐于在不知道对象类型的情况下实现多态性。唯一重要的是你可以在对象上调用哪些方法。其他语言可能对对象的类型非常严格；通常，函数只能针对特定类型的对象调用。由于 Python 并非如此，本书不会深入探讨这一点，但它的工作原理是这样的。你可以定义一个函数应处理的类型，例如水果：

```python
class Fruit(object):
    pass
```

你的程序需要的所有不同水果都应具有此类型，你可以在定义它们的类时，将 `Fruit` 放入括号中：

```python
class Apple(Fruit):
    pass

class Orange(Fruit):
    pass

class Pear(Fruit):
    pass

class Lemon(Fruit):
    pass
```

依此类推。你应该这样理解：“类 `Apple` 是一种 `Fruit`”，“类 `Orange` 是一种 `Fruit`”，等等。同理，你可以说“类 `Fruit` 是一种 `object`”。这四种水果类型各不相同，但它们都属于 `Fruit` 类型。

不过，不要检查它们是否恰好是 `Fruit` 类型：

```python
if type(fruit) == Fruit:
    # 执行某些操作
```

从这种意义上说，它们并不具有该类型；只有当你通过 `fruit = Fruit()` 创建它们时，它们才是 `Fruit` 类型的对象。但这四个类继承自 `Fruit`，或者你可以说它们通过向水果添加更多内容来特化 `Fruit`。你可以使用 `isinstance()` 检查一个对象是否继承自某个类型：

```python
apple = Apple()
print(type(apple) == Fruit)
print(isinstance(apple, Fruit))
```

在这段代码中，第一个测试结果为 `False`，第二个为 `True`。`apple` 是 `Apple` 类型的对象，而不是 `Fruit`，但它是 `Fruit` 的一个实例，因为 `Apple` 是 `Fruit` 的子类型（或子类）。你可以使用 `issubclass` 检查类型之间的关系：

```python
print(issubclass(Apple, Fruit))
print(issubclass(Fruit, Apple))
```

这里，第一个测试结果为 `True`，因为 `Apple` 是一种 `Fruit`，但第二个结果为 `False`，因为 `Fruit` 不一定是 `Apple`。`Fruit` 是一个更通用的类，因此它可以代表许多不同类型的水果，而不仅仅是苹果。

如果你愿意，可以继续特化类型。例如，你可以说金冠苹果是一种苹果：

```python
class GoldenDelicious(Apple):
    pass
```

如果金冠苹果是一种苹果，那么它也是一种水果。这种关系是传递性的：金冠苹果是一种苹果，苹果是一种水果；因此，金冠苹果是一种水果。

## 类型层次结构的思考与取舍

你可以构建任意复杂的类型层次结构，但我不建议将其设计得过于庞大。在某些语言中，由于对类型的严格限制，你无法避免这种复杂性，但在 Python 中，你可以避免，而且复杂的层次结构与复杂的代码一样糟糕——难以维护且扩展麻烦。计算机可以处理，但我们的大脑非常不擅长管理复杂性。

如果这一切听起来令人困惑，你现在完全可以放心地忽略它。你很少需要检查对象的类型——通常通过多态性有更好的解决方案——而且 Python 本身对类型并不严格。我已经用 Python 编程超过 20 年，只担心过几次类层次结构的问题。有些教科书，尤其是那些使用严格类型语言的，会大肆强调类型层次结构。我个人认为，作为程序员，即使不多考虑它们，你也能长久而快乐地编程。

话虽如此，在设计软件时考虑类型层次结构是非常有用的。编写代码时，应该基于某种抽象概念（比如水果）来工作，并对你能对水果做什么有所预期。所有具体的水果都必须提供正确的接口，即正确的方法，因此从概念上讲，你有一个以接口形式存在的水果类型，用于操作水果对象。但你不需要通过类继承在代码中显式地实现这一点。如果你愿意，并且认为这样能让代码更易理解，你可以这样做，但并非必须。我很少费心去做。

## 一个更复杂的例子：算术表达式

让我给你一个稍大一点的例子，但它在计算机程序中更可能有用：算术表达式。对于这些表达式，你有常量，可能有变量，可能有单目运算符（比如“-”），并且肯定有像 `+`、`-`、`*` 和 `/` 这样的双目运算符。我们可以像下面的类那样在代码中表达表达式之间的关系（但正如我接下来要提到的，我们不应该总是如此贴近概念层次结构）：

```python
class Expression(object):
    def evaluate(self):
        raise NotImplementedError()

class Constant(Expression):
    def __init__(self, value):
        self.value = value
    def evaluate(self):
        return self.value
    def __repr__(self):
        return "Constant(" + repr(self.value) + ")"
    def __str__(self):
        return str(self.value)

class UnaryOp(Expression):
    pass

class Minus(UnaryOp):
    def __init__(self, expr):
        self.expr = expr
    def evaluate(self):
        return - self.expr.evaluate()
    def __repr__(self):
        return "Minus(" + repr(self.expr) + ")"
    def __str__(self):
        return "-" + str(self.expr)

import math

class Exp(UnaryOp):
    def __init__(self, expr):
        self.expr = expr
    def evaluate(self):
        return math.exp(self.expr.evaluate())
    def __repr__(self):
        return "Exp(" + repr(self.expr) + ")"
    def __str__(self):
        return "exp(" + str(self.expr) + ")"

class BinaryOp(Expression):
    pass

class Add(BinaryOp):
    def __init__(self, left, right):
        self.left, self.right = left, right
    def evaluate(self):
        return self.left.evaluate() + self.right.evaluate()
    def __repr__(self):
        return "Add(" + repr(self.left) + ", " + repr(self.right) + ")"
    def __str__(self):
        return "(" + str(self.left) + " + " + str(self.right) + ")"

class Sub(BinaryOp):
    def __init__(self, left, right):
        self.left, self.right = left, right
    def evaluate(self):
        return self.left.evaluate() - self.right.evaluate()
    def __repr__(self):
        return "Sub(" + repr(self.left) + ", " + repr(self.right) + ")"
    def __str__(self):
        return "(" + str(self.left) + " - " + str(self.right) + ")"
```

我们有一个通用的表达式类，它有一个 `evaluate()` 方法。如果你调用它，会得到一个错误，因为抽象类并没有实现任何求值逻辑。`NotImplementedError` 是 Python 定义的一个异常。

然后我们有持有值的常量，它们会求值为该值。我添加了以机器可读和人类可读形式打印常量的代码。之后，我们定义了一个抽象的单目运算符类和两个运算符。然后我们定义了一个抽象的双目运算符类和两个双目运算符。

**练习：** 实现 `log` 单目运算符以及乘法和除法双目运算符。

这些类型符合我们的概念层次结构。`Minus` 是一个单目运算符，而单目运算符是表达式。`Add` 是一个双目运算符，双目运算符也是表达式。但抽象类并没有带来任何实际价值。我们在 `UnaryOp` 和 `BinaryOp` 中什么也没做。`Expression` 唯一提供的是一个方法，如果我们在子类中没有实现它，它会引发异常（而且如果我们没有在那里实现该方法，当我们尝试调用它时，无论如何都会出错）。如果我们去掉抽象类，只实现具体的类 `Constant`、`Minus`、`Add` 和 `Sub`，表达式代码也能正常工作。像我们这样从类层次结构的角度思考是没问题的，但通常，如果你有不做任何事情的类，最好将它们省略掉。例如，我们的 `UnaryOp` 和 `BinaryOp` 在这里没有带来任何价值，在实际应用中，我们不会包含它们。

## 抽象类的作用

我不想完全否定抽象类。它们有其用途，你可以告诉 Python，不允许创建未定义所需方法的子类的对象。如果我们想告诉 Python，除非某个类重新定义了 `evaluate()`，否则不能创建该类的表达式实例，你可以这样写：

```python
from abc import ABC, abstractmethod

class Expression(ABC):
    @abstractmethod
    def evaluate(self):
        raise NotImplementedError()
```

`ABC` 超类会做一些魔法操作，阻止你从包含所谓“抽象方法”的类创建对象。`@abstractmethod` 装饰器会创建这样的对象。因此，这里我们定义了一个带有抽象方法 `evaluate()` 的 `Expression` 类，并且因为它继承自 `ABC`，我们不能创建它的实例，也不能创建任何仍然包含抽象方法 `evaluate()` 的子类的实例。然而，如果我们在子类中实现了一个新的 `evaluate()`，那么该类将拥有一个普通方法而不是抽象方法，然后我们就可以实例化它了。所以，如果我们定义 `Minus`，例如：

```python
class Minus(UnaryOp):
    def __init__(self, expr):
        self.expr = expr
    def __repr__(self):
        return "Minus(" + repr(self.expr) + ")"
    def __str__(self):
        return "-" + str(self.expr)

    # 这里，我们重写了 Expression 的 evaluate，所以
    # 在这个类中，它不再是抽象方法
    def evaluate(self):
        return - self.expr.evaluate()
```

那么，当我们重新定义 `evaluate()` 时，我们给该类提供了一个普通方法，因此 `Minus` 类不再有抽象方法，从而我们可以实例化它。

拥有抽象方法会将未实现该方法时的错误从方法可能被调用的位置，转移到创建对象的位置。你更有可能在复杂代码的深处调用方法，而不是创建对象，因此这可以使调试更容易。

尽管如此，我绝不会为像这些表达式这样的东西使用抽象类，仅仅因为它们没有给代码增加任何有用的东西。从概念上讲，是的，这是表达式的层次结构，但显式地实现这些概念只是浪费按键。

**练习：** 这个练习并非专门针对类层次结构，但可能会让你对我们刚刚实现的表达式有更深的体会。将变量作为一种表达式类型添加进来。它们必须有一个名称，这应该足够简单，但你要如何对它们求值呢？你需要一个将变量映射到值的表。你不能将变量硬编码为值；那样会使它们变成常量，那么当你对表达式求值时，如何向表达式提供一个表呢？有几种选择。例如，你可以使用一个持有表的类变量，但这会使所有表达式共享变量，这可能不是我们想要的。另一种解决方案是向每次对 `evaluate()` 的调用提供一个表。考虑一下利弊，实现不同的解决方案，并尝试它们。

**练习：** 这是另一个测试你对 `Expression` 层次结构理解的练习，而不仅仅是类层次结构。如果我们有简单的算术表达式，我们就知道如何计算导数。常数的导数是零；变量对自身的导数是 1；和的导数是导数的和；积的导数是 *f(x)g(x)* = *f ′(x)g(x)* + *f(x)g ′(x)*；对于函数调用，你使用链式法则；等等。对于每个特定的表达式类，你可以编写一个方法来计算导数的表达式，并在需要时对子表达式调用相同的方法。通过这种方式，你应该能够计算整个表达式的导数。尝试实现它。结果应该是一个新的表达式。

## 继承与代码复用

说到继承带给你的第二部分，即代码复用，这确实有好处，即使你使用像 Python 这样对类型要求宽松的语言也是如此。在这里，从超类继承真正发挥了作用，通过继承实现代码复用不仅强大，而且简单。如果你从一个类继承，它定义的所有方法对你都是可用的，就好像它们是在你的子类中定义的一样。

考虑这个有点人为的例子，我们有可以借出和归还的图书馆物品，这些物品可以是书（你可以阅读）或 DVD（你可以观看）：

```python
class LibraryItem(object):
    def __init__(self, name):
        self.name = name
    def loan(self):
        print(f"Loaning {self.name}")
    def ret(self):
        print(f"Returning {self.name}")

class Book(LibraryItem):
    def read(self):
        print(f"Reading {self.name}")

class DVD(LibraryItem):
    def watch(self):
        print(f"Watching {self.name}")

book = Book("John Dies at the End")
book.loan() # LibraryItem 的方法
book.read()
book.ret() # LibraryItem 的方法

dvd = DVD("The Princess Bride")
dvd.loan() # LibraryItem 的方法
dvd.watch()
dvd.ret() # LibraryItem 的方法
```

通用类 `LibraryItem` 定义了书籍和 DVD 都应该有的方法，而子类则定义了只有它们自己才有的方法。当你在子类的对象上调用通用类的方法时，你会得到超类的方法。我们说子类从超类继承了它们。

这种继承——子类至少拥有与超类相同的方法——又回到了将它们视为类型的思考方式。超类代表了一个比其子类更通用的概念，所以一个更抽象的概念能做的事情，更具体的对象也应该能做。汽车是一种交通工具，交通工具可以驾驶，所以汽车必须能够驾驶。汽车可能还能鸣笛或耗尽汽油，这不是所有交通工具都能做到的，但至少，汽车必须能够做到所有交通工具都能做的事情。

子类不必一成不变地接受超类的方法。如果你在子类中重新实现了一个方法，那么当你调用该名称的方法时，Python 将运行这个方法：

```python
class Underwear(LibraryItem):
    def ret(self):
        print("Please don't return used underwear")
```

如果你想要同时使用超类中的代码和新方法中的一些额外代码，那么你可以使用 `super()` 函数：

```python
class Underwear(LibraryItem):
    def ret(self):
        super().ret()
        print("Please don't return used underwear")
```

这里，我们首先执行 `LibraryItem.ret()`，然后打印“Please don't return used underwear”。

## 代码复用的实际应用

举一个更实际的例子，让我们回到上一节的表达式。我们有一个完整的类层次结构，其中一些类除了给我们一个概念上的类型层次结构外，对代码没有任何价值。我们可以很容易地去掉它们，但如果你看看两个一元运算符和两个二元运算符，你会注意到很多相似的代码。我们不希望程序中有相似或更糟的重复代码，因为它会为 bug 隐藏留下不必要的许多地方，而且如果我们必须修复一个 bug，我们需要找到所有复制了代码的地方，以便在那里也修复它。将运算符之间共享的代码提取出来，移到超类中，然后专门化那些我们无法在子类中共享的部分，这是有意义的。

对于常量，我们做不了太多。我们可以在没有 `Expression` 超类的情况下定义它们，但常量的代码不会改变：

## 表达式求值

```
class Constant(object):
    def __init__(self, value):
        self.value = value
    def evaluate(self):
        return self.value
    def __repr__(self):
        return "Constant(" + repr(self.value) + ")"
    def __str__(self):
        return str(self.value)
```

我们保留 `UnaryOp` 类（但我们不需要让它成为 `Expression` 的子类）。在这个类中，我们放入之前 `Minus` 和 `Exp` 类中的大部分代码：

```
from abc import ABC, abstractmethod

class UnaryOp(ABC):
    def __init__(self, format_string, expr):
        self.format_string = format_string
        self.expr = expr
    def evaluate(self):
        return self.apply(self.expr.evaluate())
    @abstractmethod
    def apply(self, value):
        pass # 子类必须提供此方法
    def __repr__(self):
        name = self.__class__.__name__
        return name + "(" + repr(self.expr) + ")"
    def __str__(self):
        return self.format_string.format(str(self.expr))
```

我们添加了一个构造函数，在其中设置了值，但同时还需要一个字符串来帮助我们格式化运算符，以便通过 `__str__()` 将其转换为字符串。该字符串负责显示运算符，我们通过字符串的 `format()` 方法使用它（详见下文）。当调用 `evaluate()` 时，我们从 `self.expr` 获取求值结果，并对其调用 `apply()` 方法。我们尚未实现此方法——这将是子类的职责。子类知道具体的单目运算符应如何对值进行求值，因此 `apply()` 必须在那里定义。对于 `__repr__()`，我们利用了类在定义时会记住自身名称的特性（虽然我之前没提过，但确实如此）。通过 `self.__class__` 获取对象的类。由于调用时是通过子类对象进行的，因此我们得到的是子类。然后从其 `__name__` 属性中获取名称，并用于文本表示。

现在我们可以像这样实现具体的单目运算符：

```
class Minus(UnaryOp):
    def __init__(self, expr):
        super().__init__("-{}", expr)
    def apply(self, value):
        return – value

import math

class Exp(UnaryOp):
    def __init__(self, expr):
        super().__init__("exp({})", expr)
    def apply(self, value):
        return math.exp(value)
```

构造函数通过格式字符串和创建单目运算符对象时传入的值来调用父类构造函数。对于 `Minus`，格式字符串是 `"-{}"`。当使用 `"-{}".format(value)` 调用该字符串时，`value` 的文本表示会被放入花括号所在的位置。对于 `Exp`，格式字符串是 `exp({})`。`apply()` 方法对 `Minus` 返回值的相反数。对于 `Exp`，`apply()` 返回 `math.exp(value)`。

`BinaryOp` 的代码类似。我们为 `__str__` 方法准备了格式字符串，`__repr__` 使用子类的名称，而对于 `apply()`，在调用子类方法之前，我们会先获取左右两个表达式的值：

```
class BinaryOp(ABC):
    def __init__(self, format_string, left, right):
        self.format_string = format_string
        self.left, self.right = left, right
    def evaluate(self):
        return self.apply(self.left.evaluate(),
                          self.right.evaluate())
    @abstractmethod
    def apply(self, left, right)
        pass
    def __repr__(self):
        name = self.__class__.__name__
        return name + "(" + repr(self.left) + ", " \
               + repr(self.right) + ")"
    def __str__(self):
        return self.format_string.format(str(self.left), str(self.right))

class Add(BinaryOp):
    def __init__(self, left, right):
        super().__init__("({} + {})", left, right)
    def apply(self, left, right):
        return left + right

class Sub(BinaryOp):
    def __init__(self, left, right):
        super().__init__("({} + {})", left, right)
    def apply(self, left, right):
        return left - right
```

我们甚至可以进一步简化。抽象运算符的构造函数用于获取底层值和格式字符串，但我们不会为不同对象设置单独的格式字符串。我们可以将这些字符串作为类变量放在子类中，然后抽象类可以从那里获取它们：

```
class UnaryOp(ABC):
    def __init__(self, expr):
        self.expr = expr
    def evaluate(self):
        return self.apply(self.expr.evaluate())
    @abstractmethod
    def apply(self, value):
        pass
    def __repr__(self):
        name = self.__class__.__name__
        return name + "(" + repr(self.expr) + ")"
    def __str__(self):
        format_string = self.format_string
        return self.format_string.format(str(self.expr))

class BinaryOp(ABC):
    def __init__(self, left, right):
        self.left, self.right = left, right
    def evaluate(self):
        return self.apply(self.left.evaluate(),
                          self.right.evaluate())
    @abstractmethod
    def apply(self, left, right):
        pass
    def __repr__(self):
        name = self.__class__.__name__
        return name + "(" + repr(self.left) + ", " \
               + repr(self.right) + ")"
    def __str__(self):
        op = self.op
        return "(" + str(self.left) + op + str(self.right) + ")"
```

如果这样做，我们就不需要在子类中定义构造函数，因为可以直接使用继承来的构造函数。父类的构造函数接受一个或两个表达式作为参数，这与之前子类构造函数的功能一致。我们之前需要子类构造函数，只是为了将格式字符串传递给父类构造函数。现在子类变得非常简单：

```
class Minus(UnaryOp):
    format_string = "-{}"
    def apply(self, value):
        return – value

import math

class Exp(UnaryOp):
    format_string = "exp({})"
    def apply(self, value):
        return math.exp(value)

class Add(BinaryOp):
    op = "+"
    def apply(self, left, right):
        return left + right

class Sub(BinaryOp):
    op = "-"
    def apply(self, left, right):
        return left - right
```

父类现在看起来有些复杂，但只有两个父类，而且添加新的具体表达式变得非常简单，因为只需要设置一个类变量并定义一个方法即可。

代码复用对于所有高效的软件开发都至关重要。我们编写函数，以便通过函数调用复用代码。对于类，我们使用方法继承来复用整个接口。我们刚刚通过这个小表达式示例经历的过程，你将会反复经历。你会在类中开发功能以解决问题，然后很可能会发现存在一些重复的功能。如果将这些代码稍作抽象，提取出需要特化的部分（比如示例中的 `apply()` 方法），就可以将代码移到父类中，并在子类中复用。

## 多重继承

并非所有事物都能完美地融入一个层级结构，其中一种类型是另一种更通用类型的实例。有时，事物属于多个类别。狮子是一种动物，老虎也是一种动物，它们符合“是一种”的关系，即这两种动物与抽象的“动物”概念之间的关系：

```
class Animal(object):
    pass

class Lion(Animal):
    pass

class Tiger(Animal):
    pass
```

但*狮虎兽*是狮子和老虎的杂交后代——它是雄狮和雌虎的后代。我们可以说它是一种动物，而忽略它也是狮子和老虎的一种类型：

```
class Liger(Animal):
    pass
```

这并非完全错误，因为它是一种杂交动物，与狮子和老虎是分开的。另一方面，它也是这两种动物的一种。

我们可以说它是一种狮子，或者说它是一种老虎：

```
class Liger(Lion):
    pass
```

或者

```
class Liger(Tiger):
    pass
```

但这完全不能体现它是一种杂交动物。我们真正想要的可能是说它既是狮子又是老虎，我们可以这样做：

```
class Liger(Lion, Tiger):
    pass
```

这些选择本身都没有错。狮虎兽是一种动物，你不一定非要把它看作狮子或老虎。把它看作狮子或老虎都可以，如果你愿意，也可以把它看作两者兼具。这完全取决于你对这类动物的概念模型。这个例子的目的只是为了向你展示，一个类可以有多个超类。你只需在类名后面的括号中列出多个类型即可。当这样做时，我们称之为*多重继承*。

当我们试图将每一种对象都归入整齐的类别时，多重继承就自然而然地出现了。僵尸是人类，同时也是死亡之物，所以很自然地：

```
class Zombie(Human, DeadThings):
    pass
```

不过请记住，在考虑类型时，我们在编程中使用类和继承的方式是编写操作对象抽象的函数，以实现多态。具体类必须提供能让我们获得正确多态行为的方法。

如果我们说僵尸既是死亡之物又是人类，那么所有僵尸都必须能够做到人类和死亡之物都能做的事情，也就是说，它们必须实现函数期望从这两种类型中获得的方法。这就是我们从方法继承中得到的东西，也是我们在设计类层次结构时必须牢记的。如果你选择从多个类继承，实际上是在说你的新类能够完成其所有超类能做的所有事情——甚至可能更多（比如吃脑子）。

你并不总能得到这样的结果，因为有时你想从一个或多个类继承以获得它们的功能，但同时并不支持它们*所有*的功能。如果是这种情况，那就务实一点。支持你能实现的方法，并注意不要将你的新类用于那些要求超出你提供范围的方法。务实比严格遵守理想规则更重要。这一点既适用于单继承，也适用于多重继承。

许多编程语言不允许多重继承，或者只允许非常受限的多重继承，这是有充分理由的。

多重继承是混乱的根源。当你编写方法很少的小型类层次结构时，问题不大，但随着复杂性的增加，出错的可能性也会增加。而问题主要归结为：当你调用一个方法时，该方法的哪个实现会被执行。

考虑以下代码：

```
class Person(object):
    def __init__(self, name):
        print("Creating", name)
        self.name = name
    def hi(self):
        print("Hi from", self.name)

class Robot(object):
    def hi(self):
        print("0110001010")

class Cyborg(Robot, Person):
    pass
```

这看起来合理，尽管你可能觉得有点傻。人有名字，能打招呼。机器人没有名字，但也能打招呼。我们不应该以任何有意义的方式将 `Person` 和 `Robot` 联系起来，因为一个并不比另一个更抽象（尽管 `Person` 能做的事情和机器人一样，甚至更多）。当我们定义一个半人半机器的 `Cyborg` 时，我们得到了一个属于这两个类别的类，这似乎很合理。然而，当我们执行这段代码时会发生什么？

```
robocop = Cyborg("Alex Murphy")
robocop.hi()
```

当我们构造 `robocop` 时，必须调用一个构造函数。我们没有在 `Cyborg` 中定义构造函数，所以 Python 必须在超类中找到一个。如果你运行这段代码，你会看到它调用了 `Person` 中的构造函数。由于 `Robot` 没有实现 `__init__()`，这大概说得通。但当我们调用 `hi()` 时呢？它会调用 `Robot` 的 `hi()` 方法，但为什么它选择那个方法而不是 `Person` 的呢？而且，如果我们在 `Robot` 中*确实*实现了 `__init__()`，会发生什么？

```
class Robot(object):
    def __init__(self):
        print("rebooting...")
    def hi(self):
        print("0110001010")
```

如果你尝试这个实现，在构造 `robocop` 时会得到一个错误，错误提示你给构造函数多传了一个参数。

Python 会搜索第一个具有正确名称的方法，然后选择它来执行。我们没有在 `Cyborg` 中实现任何方法，所以它必须在超类中搜索。在那里，它会从左到右搜索，所以在第一个实现中，它先在 `Robot` 中查找 `__init__()`，没找到，然后在 `Person` 中找到了。当它搜索 `hi()` 时，在 `Robot` 中找到了一个，就没有继续搜索到 `Person`。因此，虽然我们本意是说半机械人既是机器人也是人，但我们指定类的顺序给了 `Robot` 优先权。在第二个实现中，我们得到了一个错误，因为 Python 在 `Robot` 中找到了 `__init__()` 并调用了那个实现——而那个实现不接受 `name` 作为参数。不过，即使我们给它一个参数，我们仍然会遇到麻烦：

```
class Person(object):
    def __init__(self, name):
        print("Creating", name)
        self.name = name
    def hi(self):
        print("Hi from", self.name)
    def my_name(self):
        return self.name

class Robot(object):
    def __init__(self, name):
        print("rebooting...")
    def hi(self):
        print("0110001010")

class Cyborg(Robot, Person):
    pass

robocop = Cyborg("Alex Murphy")
robocop.hi()
print(robocop.my_name())
```

仅仅因为我们能创建一个对象，并不意味着我们已经初始化了超类所依赖的属性。在这个例子中，我们初始化了 `Cyborg` 的 `Robot` 部分，因为我们执行的是那个 `__init__()`，但我们没有初始化 `Person` 部分，因为*那个*方法*没有*被调用。

这样做会有帮助吗？

```
class Cyborg(Robot, Person):
    def __init__(self, name):
        super().__init__(name)
```

试试看。这没有帮助。我们现在告诉 `Cyborg` 使用其超类的构造函数，但这已经是之前发生的情况了。只是 Python 找到的构造函数是 `Robot` 中的那个。要初始化半机械人的*两个*部分，我们需要修改超类——仅从子类是无法做到的：

# 多重继承的复杂性

```python
class Person(object):
    def __init__(self, name):
        print("Creating", name)
        self.name = name
    def hi(self):
        print("Hi from", self.name)
    def my_name(self):
        return self.name
class Robot(object):
    def __init__(self, name):
        print("rebooting...")
        super().__init__(name)
    def hi(self):
        print("0110001010")
class Cyborg(Robot, Person):
    def __init__(self, name):
        super().__init__(name)
```

通过这个实现，`Cyborg` 的构造函数调用了 `Robot` 的构造函数，而 `Robot` 的构造函数又会调用 `Person` 的构造函数。为什么是 `Person`？毕竟它并不是 `Robot` 的超类！不，但当涉及多重继承时，`super()` 实际上并不像我之前告诉你的那样工作。

当存在多重继承时，`super()` 会告诉 Python 继续在类层级结构中搜索下一个方法。因此，在调用 `Cyborg.__init__()` 之后，我们会依次调用 `Robot.__init__()` 和 `Person.__init__()`。为了让你更紧张一点，请注意我们在 `Person` 中并没有使用 `super().__init__(name)`。如果你在那里添加它，代码会再次出错，因为从层级结构的那个点开始，没有接受一个参数的初始化器。看起来整个层级结构都需要知道子类想要以何种顺序包含父类。

我们甚至还没提到如果父类本身也有父类会发生什么。相信我，添加更大的类层级结构并不会让事情变得更简单。Python 会按照一种称为 C3 线性化的顺序在父类中进行搜索，你可以通过 `mro()` 类方法获取某个给定类的搜索顺序：

```python
Cyborg.mro()
```

对于 `Cyborg`，你会得到：

```python
(<class '__main__.Cyborg'>, <class '__main__.Robot'>, <class '__main__.Person'>, <class 'object'>)
```

你可以尝试移动类的顺序，向层级结构中添加父类等操作，看看会发生什么。请记住，这只是一个非常简单的例子。

在这里，我必须警告你，如果你还使用其他支持多重继承的语言进行编程，情况会变得更糟。不同的语言对于如何在复杂层级结构中确定调用哪个方法有不同的规则。多重继承确实非常混乱。

我意识到在本节中，除了展示多重继承的复杂性之外，我并没有教你任何有用的东西，但教你如何使用多重继承并非我的本意。我的目的是吓唬你。除非你有极其特殊的理由，否则请像躲避瘟疫一样避免使用多重继承。

情况并没有我描述的那么混乱，但多重继承确实很复杂。使用单继承时，你总是知道 Python 会在哪里找到方法。你知道必须如何初始化对象以及继承它们的其他类。你知道它们可以通过 `super()` 安全地调用方法，因为你不会将调用传递到类层级结构中的其他地方。这样的调用只会向上传递到更抽象的类。

避免使用多重继承是有原因的，许多语言都这样做，而你已经对这些原因有了初步的了解。然而，这并不意味着你应该完全避免使用多重继承。有一些安全的使用方法，归根结底在于你如何实现允许在多重继承中使用的类。而这正是下一节的主题。

## 混入类

混入类是一种为子类添加方法的类，你用它来扩展接口或将一个接口适配到另一个接口。它们是为多重继承而设计的，不持有任何属性，没有父类（除了 `object`），并且通常只实现少数几个方法。你永远不会单独使用混入类；它们的存在只是为了服务其他类。

举个简单的例子，考虑最小化一个函数。在众多参数上最小化函数（例如神经网络）的首选方法称为梯度下降。其工作原理如下：你从某个任意点开始搜索最小值。在该点，你计算函数的梯度，即一阶导数向量（关于每个参数的导数）。这个梯度向量指向函数增长最快的方向。因此，为了最小化，你向相反方向迈出一小步。步长的大小取决于梯度向量的长度，因此当函数增长较慢时，你迈出的步长会比增长较快时更小。在你到达的新点上，重复这个过程，并持续移动，直到函数值的变化（或者等价地，梯度向量的大小）小到令你满意为止。这个过程不一定能找到全局最小值，但它会找到你开始搜索位置附近的一个局部最小值。

### 梯度下降示例

我不想花篇幅展示完整的实现，所以我只展示在一维情况下的样子：

```python
def gradient_descent(f, x0,
                     step_rate = 0.01,
                     tolerance = 1e-9,
                     max_steps = 10000):
    x = x0
    for _ in range(max_steps):
        step = step_rate * f.derivative(x)
        x = x - step
        if abs(step) <= tolerance:
            break
    return x, f(x)
```

两个必需的参数是函数 `f` 和起始点 `x0`。`step_rate` 是我们用来确定移动速度的参数，`tolerance` 和 `max_steps` 决定了我们搜索多长时间。我们通过调用方法 `f.derivative()` 来获取某一点的导数。当我们从搜索中返回时，我们返回找到的最小值点 `x` 以及该点的函数值 `f(x)`。

如果我们审视这个函数并思考多态性，我们对函数有什么要求？第一，它必须有一个 `derivative()` 方法，并且我们必须能够对它求值，因为我们调用了 `f(x)`。

有许多统计模型，我们拥有复杂的、通常基于动态规划的算法来计算观测数据的似然，并且我们通常希望最大化似然。如果我们取负对数似然并将其最小化，我们也能得到最大似然，所以看起来这是我们可以利用的。然而，在许多此类模型中，我们可以在某一点评估似然；只是没有导数的解析解。对动态规划表求导并不一定容易。但我们可以通过计算当我们将 `x` 在当前点两侧各变化一个 `ϵ` 时 `y` 值的变化来近似导数。我们可以编写一个通用的方法来实现这一点：

```python
class Derivative(object):
    def derivative(self, x, epsilon = 0.001):
        y1 = self(x - epsilon)
        y2 = self(x + epsilon)
        return (y2 - y1) / (2 * epsilon)
```

这里，`derivative()` 方法在传入 `x` 值时近似计算导数。它使用 `self()` 来获取 `x - epsilon` 和 `x + epsilon` 的值，因此无论 `self` 是什么类，它都必须实现 `__call__()`。

这个类 `Derivative` 为表格添加了一个数值导数函数，但它只有在继承它的子类实现了 `__call__()` 时才有效。如果实现了，那么我们就可以计算导数。`Derivative` 类不做任何其他事情。它只是将这个小小的特性带到表格中。

### 混入类的应用

如果我们现在有一个实现了 `__call__()` 的类，我们可以同时继承该类和 `Derivative`，这样我们就得到了一个可以与 `gradient_descent()` 一起使用的类：

```python
class Poly(Polynomial, Derivative):
    pass
print(gradient_descent(Poly([0, 0, 1]), 1))
```

在这个例子中，我使用了上一章的 `Polynomial` 类。我知道我们可以用解析方法计算多项式的导数，但我不想为了向你展示存在无法解析求导的情况而添加更复杂的代码。

**练习：** 编写一个 `derivative()` 方法，使用解析解来获取 `Polynomial` 的导数。尝试将其与 `gradient_descent()` 配合使用。

`Derivative` 类是一个混入（mixin）的例子。你可以用它来引入一些最小化的功能，前提是你在其子类中实现了它所需要的方法，或者从其他地方继承了这些方法。它没有任何超类来干扰方法的查找，也不太可能遮蔽你从类层次结构中需要的任何其他方法。

当你需要将某些功能添加到多个原本不相关、因此不应共享公共超类的类层次结构中时，就会使用混入。保持混入的简单性，但利用它们将类层次结构适配到你所需的多态代码中。当你将它们混入另一个类层次结构时，可以包含任意多个混入。

如果你坚持使用混入，那么每个方法调用最多只有一个复杂的层次结构，从而避免了多重继承可能带来的问题。如果你的混入只定义了少数几个方法，那么不太可能出现大量名称冲突；但如果出现了，请记住 Python 会按照你继承的类从左到右的顺序搜索方法。如果你希望混入覆盖类层次结构中的方法，请将“真正的”超类放在最右端，并将混入放在其左侧。如果你希望继承的方法覆盖混入带来的方法，则将其放在左侧。