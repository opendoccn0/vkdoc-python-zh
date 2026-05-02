# 不要这样做 ...
def get_price(object):
if isinstance(object, tuple):
return object[1]
elif isinstance(object, dict):
return object['price']
else:
return magic_network_method(object)
```

现在，你肯定已经涵盖了所有可能性。但假设有人决定添加一个新的字典类型，价格存储在不同的键下。你现在怎么办？你当然可以再次更新 `get_price`，但你还能这样持续多久？每次有人想要以不同的方式实现定价对象时，你都需要重新实现你的模块。但如果你已经出售了你的模块并转向了其他更酷的项目——客户该怎么办？显然，这是一种不灵活且不实用的编码方式。

那么你该怎么办呢？你让对象自己处理操作。这听起来非常明显，但想想这会使事情变得多么简单。每个新的对象类型都可以检索或计算自己的价格并将其返回给你——你只需要请求它。这正是多态（以及在某种程度上封装）出现的地方。

### 多态和方法

你收到一个对象，不知道它是如何实现的——它可能有多种“形状”。你所知道的是，你可以请求它的价格，这对你来说就足够了。你这样做的方式应该是熟悉的。

```
object.get_price()
```

通过这个调用，你期望得到一个像这样的数值：

```
2.5
```

绑定到对象属性上的函数称为 *方法*。你已经在字符串、列表和字典方法的形式中遇到了它们。在那里，你也看到了一些多态。打开一个简单的 Python 控制台，写下以下命令：

```
>>> 'abc'.count('a')

>>> [1, 2, 'a'].count('a')
```

如果你有一个变量 `x`，你不需要知道它是字符串还是列表来调用 `count` 方法——它将正常工作（只要你提供一个字符作为参数）。

让我们做一个实验。标准库模块 `random` 包含一个名为 `choice` 的函数，该函数从序列中随机选择一个元素。让我们使用它来给变量 `x` 赋值。

```
>>> from random import choice
>>> x = choice(['Hello, world!', [1, 2, 'e', 'e', 4]])
```

执行此操作后，`x` 可以包含字符串 `'Hello, world!'` 或列表 `[1, 2, 'e', 'e', 4]`——你不知道，也不必担心。你所关心的是在 `x` 中找到 `'e'` 的次数，你可以通过调用 `count` 方法来找到这一点。

```
>>> x.count('e')
```

在这种情况下，列表似乎胜出。但重点是，你不需要检查。你的唯一要求是 `x` 有一个名为 `count` 的方法，它接受一个字符作为参数并返回一个整数。如果其他人创建了自己的具有此方法的对象类，这对你就没关系了——你可以像使用字符串和列表一样使用他的对象。



### 多态的多种形式

每当你可以对一个对象“做某事”而不必确切知道它是什么类型的对象时，多态就在发挥作用。这不仅适用于方法——我们已经在内置运算符和函数的形式中大量使用了多态。考虑以下例子：

```
>>> 1 + 2

>>> 'Fish' + 'license'
'Fishlicense'
```

在这里，加号运算符（`+`）对数字（在这种情况下是整数）和字符串（以及其他类型的序列）都工作得很好。为了说明这一点，让我们假设你想要创建一个名为 `add` 的函数，该函数可以将两个东西相加。你可以简单地定义它如下（与 `operator` 模块中的 `add` 函数等效，但效率更低）：

```
>>> def add(x, y):
...     return x + y
...
```

这也可以与许多类型的参数一起工作。

```
>>> add(1, 2)

>>> add('Fish', 'license')
'Fishlicense'
```

这看起来可能有些愚蠢，但重点是参数可以是“支持加法”的任何东西。^(³⁰) 如果你想编写一个打印关于对象长度的消息的函数，所需的所有只是它“有”长度（即 `len` 函数可以对其工作）。

```
>>> def length_message(x):
...     print("The length of", repr(x), "is", len(x))
```

正如你所看到的，该函数也使用了 `repr`，但 `repr` 是多态的大师之一——它可以与任何东西一起工作。让我们看看它是如何做到的：

```
>>> length_message('Fnord')
The length of 'Fnord' is 5
>>> length_message([1, 2, 3])
The length of [1, 2, 3] is 3
```

许多函数和运算符都是多态的——可能你的大多数也将是，即使你并没有打算让它们成为多态。仅仅通过使用多态函数和运算符，多态性就会“传染”。事实上，你几乎唯一能做的事情就是通过使用 `type` 或 `issubclass` 等函数进行显式类型检查来破坏这种多态性。如果你能这样做，你真的应该避免以这种方式破坏多态性。重要的是对象的行为是否符合你的期望，而不是它是否是正确的类型（或类）。然而，反对类型检查的禁令并不像以前那样绝对。随着在本章后面讨论的 *抽象基类* 和 `abc` 模块的引入，`issubclass` 函数本身也变得多态了！

注意

这里讨论的多态形式，这是 Python 编程方式的核心，有时被称为 *鸭子类型*。这个术语来源于短语“如果它像鸭子一样叫……”。有关更多信息，请参阅[`en.wikipedia.org/wiki/Duck_typing`](http://en.wikipedia.org/wiki/Duck_typing)。

### 封装

*封装* 是将不必要的细节隐藏在其余世界之外的原则。这听起来可能像多态——在那里，你也使用一个对象而不了解其内部细节。这两个概念是相似的，因为它们都是 *抽象原则*。它们都帮助你处理程序组件，而不必关心不必要的细节，就像函数一样。

但是封装并不等同于多态。多态使你能够在不知道对象类（对象类型）的情况下调用对象的方法。封装使你能够在不担心其构建方式的情况下使用对象。这听起来还是相似的吗？让我们构建一个既有多态性又没有封装的例子。假设你有一个名为 `OpenObject` 的类（你将在本章后面学习如何创建类），一个假设的命令序列可能是以下内容：

```
>>> o = OpenObject() # 这是创建对象的方式...
>>> o.set_name('Sir Lancelot')
>>> o.get_name()
Sir Lancelot
```

你创建一个对象（通过将类作为函数调用），并将变量 `o` 绑定到它。然后你可以使用 `set_name` 和 `get_name` 方法（假设这些方法是 `OpenObject` 类支持的）。一切似乎都进行得非常顺利。但是，假设 `o` 将其名称存储在全局变量 `global_name` 中。

```
>>> global_name
Sir Lancelot
```

这意味着当你使用 `OpenObject` 类的实例（对象）时，你需要担心 `global_name` 的内容。事实上，你必须确保没有人更改它，如下所示：

```
>>> global_name = 'Sir Gumby'
>>> o.get_name()
Sir Gumby
```

如果你尝试创建多个 `OpenObject`，问题会变得更加严重，因为它们都会干扰同一个变量。

```
>>> o1 = OpenObject()
>>> o2 = OpenObject()
>>> o1.set_name('Robin Hood')
>>> o2.get_name()
Robin Hood
```

正如你所看到的，设置一个对象的名称会自动设置另一个对象的名称——这并不是你想要的。

基本上，你想要将对象视为抽象的。当你调用一个方法时，你不想担心其他任何事情，比如不要干扰全局变量。那么你如何“封装”名称在对象中呢？没问题。你将其制作为一个 *属性*。

属性是对象的一部分变量，就像方法一样；实际上，方法几乎就像绑定到函数的属性。（你将在本章后面的“属性、函数和方法”部分看到方法和函数之间的重要区别。）如果你将类重写为使用属性而不是全局变量，并将其重命名为 `ClosedObject`，它将这样工作：

```
>>> c = ClosedObject()
>>> c.set_name('Sir Lancelot')
>>> c.get_name()
Sir Lancelot
```

到目前为止，一切顺利。但你知道，这仍然可以存储在全局变量中。让我们创建另一个对象。

```
>>> r = ClosedObject()
>>> r.set_name('Sir Robin')
>>> r.get_name()
Sir Robin
```

在这里，你可以看到新对象已正确设置了其名称，这可能是你预期的。但现在第一个对象发生了什么？

```
>>> c.get_name()
Sir Lancelot
```

名称还在那里！这是因为对象有自己的 *状态*。对象的状态由其属性（例如其名称）描述。对象的方法可以更改这些属性。所以这就像将一堆函数（方法）放在一起，并给它们访问一些变量的权限（属性），它们可以在函数调用之间存储值。

你将在本章后面的“隐私重访”部分看到 Python 的封装机制的更多细节。

### 继承

继承是处理懒惰（在积极意义上）的另一种方式。程序员想要避免多次输入相同的代码。我们通过创建函数来避免这一点，但现在我将解决一个更微妙的问题。如果你已经有一个类，你想要创建一个与之非常相似的类，你会怎么做？也许是一个只添加几个方法的类？在创建这个新类时，你不想需要从旧类中复制所有代码到新类。

例如，你可能已经有一个名为 `Shape` 的类，它知道如何在屏幕上绘制自己。现在你想要创建一个名为 `Rectangle` 的类，它也 *知道* 如何在屏幕上绘制自己，但它还可以计算自己的面积。你不想为创建新的 `draw` 方法而做所有的工作，因为 `Shape` 已经有一个工作得很好的 `draw` 方法。那么你该怎么办？你让 `Rectangle` 从 `Shape` 继承方法。你可以这样做，使得当在 `Rectangle` 对象上调用 `draw` 时，会自动调用 `Shape` 类的方法（请参阅本章后面的“指定超类”部分）。

## 类

到现在为止，你应该对类是什么有所了解——或者你可能已经迫不及待地想要我告诉你如何创建这些讨厌的东西了。在深入研究技术细节之前，让我们看看类是什么。



### 究竟什么是类？

我经常使用“类”这个词，在某种程度上它与“种类”或“类型”同义。在许多方面，类确实是一种对象。所有对象都属于一个类，并被说成是该类的实例。

例如，如果你向外看窗外，看到一只鸟，那么这只鸟就是“鸟类”类的实例。这是一个非常一般（抽象）的类，它有几个子类；你的鸟可能属于子类“百灵鸟”。你可以把“鸟类”类看作是所有鸟的集合，而“百灵鸟”类只是这个集合的一个子集。当一个类的对象形成另一个类对象的子集时，第一个类被称为第二个类的子类。因此，“百灵鸟”是“鸟类”的子类。“鸟类”是“百灵鸟”的超类。

注意

在日常用语中，我们用复数名词，如“鸟类”和“百灵鸟”，来表示对象的类。在 Python 中，习惯使用单数、大写的名词，如 Bird 和 Lark。

这样表述，子类和超类很容易理解。但在面向对象编程中，子类关系有重要的意义，因为类是由它支持的方法定义的。一个类的所有实例都有这些方法，所以所有子类的所有实例也必须也有这些方法。定义子类只是定义更多方法（或者，也许，覆盖一些现有的方法）的问题。

例如，`Bird`可能提供`fly`方法，而`Penguin`（`Bird`的子类）可能添加`eat_fish`方法。在创建`Penguin`类时，你可能还想要覆盖超类的一个方法，即`fly`方法。在`Penguin`实例中，这个方法应该什么也不做，或者可能抛出一个异常（见第 8 章），因为企鹅不能飞。

注意

在 Python 的旧版本中，类型和类之间有一个明显的区别。内置对象有类型；你的自定义对象有类。你可以创建类，但不能创建类型。在 Python 2 的较新版本中，这种区别不那么明显，而在 Python 3 中，这种区别已经被取消。

### 创建自己的类

最后，你可以创建自己的类了！打开一个文本编辑器，将以下代码复制到其中。然后将其保存为`person.py`文件，在启动 Python 控制台的工作目录中。

```
class Person:
def set_name(self, name):
self.name = name
def get_name(self):
return self.name
def greet(self):
print("Hello, world! I'm {}.".format(self.name))
```

这个例子包含三个方法定义，它们类似于函数定义，只是它们被写在一个`class`语句中。`Person`当然是类的名称。`class`语句创建了一个自己的命名空间，其中定义了函数。（参见本章后面的“类命名空间”部分。）所有这些都看起来很好，但你可能想知道这个`self`参数是什么。它指的是对象本身。那么，这个对象是什么呢？让我们创建几个实例来看看。

```
>>> from person import Person # 导入 Person 类
>>> foo = Person()
>>> bar = Person()
>>> foo.set_name('Luke Skywalker')
>>> bar.set_name('Anakin Skywalker')
>>> foo.greet()
Hello, world! I'm Luke Skywalker.
>>> bar.greet()
Hello, world! I'm Anakin Skywalker.
```

好的，所以这个例子可能有点明显，但它可能澄清了`self`是什么。当我调用`foo`上的`set_name`和`greet`时，`foo`本身在每种情况下都自动作为第一个参数传递——我恰当地称为`self`的参数。实际上，你可以随意称呼它，但因为它总是指对象本身，所以它几乎总是被称为`self`，这是惯例。

很明显，为什么`self`在这里是有用的，甚至是必要的。没有它，所有的方法都无法访问它们应该操作的对象本身。与之前一样，属性也可以从外部访问。

```
>>> foo.name
'Luke Skywalker'
>>> bar.name = 'Yoda'
>>> bar.greet()
Hello, world! I'm Yoda.
```

提示

另一种看待这个问题的方法是，`foo.greet()`只是以更不具多态性的方式编写`Person.greet(foo)`的一个方便方法，如果你知道`foo`是`Person`的一个实例。

### 属性、函数和方法

（上一节中提到的）`self`参数实际上就是区分方法与函数的东西。方法（或更技术性地，*绑定*方法）将其第一个参数绑定到它所属的实例，因此你不需要提供它。虽然你可以将属性绑定到一个普通函数，但它不会有那个特殊的`self`参数。

```
>>> class Class:
...     def method(self):
...         print('I have a self!')
...
>>> def function():
...     print("I don't...")
...
>>> instance = Class()
>>> instance.method()
I have a self!
>>> instance.method = function
>>> instance.method()
I don't...
```

注意，`self`参数并不依赖于像我之前那样以`instance.method`的方式调用方法，你可以使用另一个引用相同方法的变量。

```
>>> class Bird:
...     song = 'Squaawk!'
...     def sing(self):
...         print(self.song)
...
>>> bird = Bird()
>>> bird.sing()
Squaawk!
>>> birdsong = bird.sing
>>> birdsong()
Squaawk!
```

尽管最后一个方法调用看起来像是一个函数调用，但变量`birdsong`引用的是绑定方法`bird.sing`，这意味着它仍然可以访问`self`参数（也就是说，它仍然绑定到同一个类的实例）。



### 重新审视隐私

默认情况下，您可以从“外部”访问对象的属性。让我们回顾一下之前关于封装的讨论中的例子。

```
>>> c.name
Sir Lancelot
>>> c.name = 'Sir Gumby'
>>> c.get_name()
Sir Gumby
```

一些程序员对此表示可以接受，但有些人（例如 Smalltalk 的创造者，在 Smalltalk 语言中，对象的属性只能由同一对象的方 法访问）认为这违反了封装原则。他们认为对象的状 态应该被*完全隐藏*（不可访问）于外部世界。您可能会 wonder 为什么他们采取如此极端的立场。难道每个对象管理自己的属性还不够吗？为什么您要将其隐藏于世界之外？毕竟，如果您只是直接在`ClosedObject`（在这种情况下`c`的类）上使用`name`属性，您就不需要创建`set_name`和`get_name`方法。

关键是其他程序员可能不知道（也许也不应该知道）您对象内部正在发生什么。例如，`ClosedObject`可能会在对象更改其名称时向某些管理员发送电子邮件消息。这可能是`set_name`方法的一部分。但当你直接设置`c.name`时会发生什么？什么也没有发生——没有发送电子邮件消息。为了避免这种情况，您有*私有*属性。这些属性在对象外部不可访问；它们只能通过*访问器*方法，如`get_name`和`set_name`访问。

注意

在第 9 章中，您将了解*属性*，这是访问器的一个强大替代方案。

Python 不支持直接隐私，但依赖于程序员知道何时可以安全地从外部修改属性。毕竟，在使用对象之前，您应该知道如何使用该对象。然而，通过一些小技巧，您仍然可以实现类似于私有属性的功能。

要使方法或属性私有（从外部不可访问），只需以两个下划线开头。对于此示例，通过将以下代码复制到`secretive.py`文件中来定义一个新的类。

```
class Secretive:
def __inaccessible(self):
print("Bet you can't see me ...")
def accessible(self):
print("The secret message is:")
self.__inaccessible()
```

现在`inaccessible`对外部世界不可访问，但它仍然可以在类内部使用（例如，从`accessible`）。

```
>>> from secretive import Secretive
>>> s = Secretive()
>>> s.__inaccessible()
Traceback (most recent call last):
File "", line 1, in 
AttributeError: Secretive instance has no attribute '__inaccessible'
>>> s.accessible()
The secret message is:
Bet you can't see me ...
```

尽管双下划线有点奇怪，但这（或多或少）像其他语言中的标准私有方法一样工作。如果您只想向其他对象发送远离的信号，您可以使用一个*单个*初始下划线。这主要只是一种约定，但有一些实际效果。例如，带有初始下划线的名称不会在星号导入时导入（`from module import *`）。^(³¹)

### 类命名空间

以下两个语句（或多或少）是等价的：

```
def foo(x): return x * x
foo = lambda x: x * x
```

两者都创建了一个返回其参数平方的函数，并且都将变量`foo`绑定到该函数。`foo`的名称可以在全局（模块）作用域中定义，也可以在某个函数或方法中局部定义。当您定义一个类时，也会发生同样的事情：`class`语句中的所有代码都在一个特殊的命名空间中执行——*类命名空间*。该命名空间后来可由类的所有成员访问。并非所有 Python 程序员都知道类定义只是执行代码段，但这可以是有用的信息。例如，您在类定义块内并不局限于`def`语句。

```
>>> class C:
...     print('Class C being defined...')
...
Class C being defined...
>>>
```

好吧，这有点愚蠢。但考虑以下内容：

```
>>> class MemberCounter:
...     members = 0
...     def init(self):
...         MemberCounter.members += 1
...
>>> m1 = MemberCounter()
>>> m1.init()
>>> MemberCounter.members

>>> m2 = MemberCounter()
>>> m2.init()
>>> MemberCounter.members

```

在前面代码中，一个变量在类作用域中定义，可以由所有成员（实例）访问，在这种情况下用于计算类成员的数量。注意使用`init`初始化所有实例：我将在第 9 章中将其自动化（即将其转换为正确的构造函数）。

此类作用域变量可以从每个实例访问，就像方法一样。

```
>>> m1.members

>>> m2.members

```

当您在实例中重新绑定`members`属性时会发生什么？

```
>>> m1.members = 'Two'
>>> m1.members
'Two'
>>> m2.members

```

新的`members`值已写入`m1`中的属性，覆盖了类级别的变量。这反映了第 6 章中“覆盖问题”侧边栏中讨论的函数中局部和全局变量的行为。

### 指定超类

正如我在本章前面讨论的那样，子类扩展了其超类的定义。您通过在类名后面括号中写入超类来在`class`语句中指定超类。将以下两个类及其代码复制到文件中，并将其保存为`filters.py`：

```
class Filter:
def init(self):
self.blocked = []
def filter(self, sequence):
return [x for x in sequence if x not in self.blocked]
class SPAMFilter(Filter): # SPAMFilter 是 Filter 的子类
def init(self): # 覆盖 Filter 超类的 init 方法
self.blocked = ['SPAM']
```

`Filter`是一个用于过滤序列的通用类。实际上它不过滤任何内容。

```
>>> from filters import Filter, SPAMFilter
>>> f = Filter()
>>> f.init()
>>> f.filter([1, 2, 3])
[1, 2, 3]
```

`Filter`类的有用之处在于它可以作为其他类的基类（超类），例如`SPAMFilter`，它从序列中过滤出`'SPAM'`。

```
>>> s = SPAMFilter()
>>> s.init()
>>> s.filter(['SPAM', 'SPAM', 'SPAM', 'SPAM', 'eggs', 'bacon', 'SPAM'])
['eggs', 'bacon']
```

在`SPAMFilter`的定义中，有两个重要的要点：

*   我通过提供新的定义覆盖了`Filter`的`init`定义。

*   `filter`方法的定义从`Filter`继承而来，因此您不需要再次编写定义。

第二个要点说明了继承的用途：我现在可以创建许多不同的过滤器类，所有这些类都是`Filter`的子类，并且对于每个类，我都可以简单地使用我已经实现的`filter`方法。这真是一种有用的懒惰 . . .. ..



### 调查继承

如果你想找出一个类是否是另一个类的子类，你可以使用内置方法 `issubclass`。

```
>>> issubclass(SPAMFilter, Filter)
True
>>> issubclass(Filter, SPAMFilter)
False
```

如果你有一个类并且想知道它的基类，你可以访问它的特殊属性 `bases`。

```
>>> SPAMFilter.__bases__
(,)
>>> Filter.__bases__
(,)
```

以类似的方式，你可以使用 `isinstance` 来检查一个对象是否是某个类的实例。

```
>>> s = SPAMFilter()
>>> isinstance(s, SPAMFilter)
True
>>> isinstance(s, Filter)
True
>>> isinstance(s, str)
False
```

注意

使用 `isinstance` 通常不是好的做法。依赖多态几乎总是更好的。主要的例外是当你使用抽象基类和 `abc` 模块时。

正如你所见，`s` 是 `SPAMFilter` 类的一个（直接）成员，但它也是 `Filter` 的一个间接成员，因为 `SPAMFilter` 是 `Filter` 的子类。另一种说法是，所有的 `SPAMFilter` 都是 `Filter`。正如前面的例子所示，`isinstance` 也可以与类型一起使用，例如字符串类型（`str`）。

如果你想找出一个对象属于哪个类，你可以使用 `__class__` 属性。

```
>>> s.__class__
```

注意

如果你有一个新式类，无论是通过设置 `__metaclass__ = type` 还是通过继承 `object`，你也可以使用 `type(s)` 来找到实例的类。对于旧式类，`type` 只返回 `instance` 类型，而不管对象是哪个类的实例。

### 多重基类

我敢肯定你注意到了上一节中的一个细节，可能看起来有些奇怪：`bases` 中的复数形式。我说你可以用它来找到类的基类，这意味着它可能有多个。事实上，情况确实如此。为了展示它是如何工作的，让我们创建几个类。将以下代码复制到一个文件中，并将其保存为 `superclasses.py`：

```
class Calculator:
    def calculate(self, expression):
        self.value = eval(expression)
class Talker:
    def talk(self):
        print('Hi, my value is', self.value)
class TalkingCalculator(Calculator, Talker):
    pass
```

子类（`TalkingCalculator`）本身并不做任何事情；它从其超类继承所有行为。重点是它从 `Calculator` 继承了 `calculate`，从 `Talker` 继承了 `talk`，使其成为一个会说话的计算器。

```
>>> from superclasses import TalkingCalculator
>>> tc = TalkingCalculator()
>>> tc.calculate('1 + 2 * 3')
>>> tc.talk()
Hi, my value is 7
```

这被称为 *多重继承*，它可以是一个非常强大的工具。然而，除非你知道你需要多重继承，否则你可能想避免它，因为它在某些情况下可能会导致不可预见的复杂性。

如果你使用多重继承，有一件事你应该注意：如果两个或多个超类以不同的方式实现了同一个方法（即，你有两个具有相同名称的不同方法），你必须注意这些超类的顺序（在类声明中）。早期类中的方法会 *覆盖* 后期类中的方法。所以如果前面的例子中的 `Calculator` 类有一个名为 `talk` 的方法，它将覆盖（并使 `Talker` 的 `talk` 方法不可访问）。将它们的顺序颠倒，如下所示：

```
class TalkingCalculator(Talker, Calculator): pass
```

将使 `Talker` 的 `talk` 方法可访问。如果超类有一个共同的超类，则在查找给定属性或方法时访问超类的顺序称为 *方法解析顺序*（MRO），它遵循一个相当复杂的算法。幸运的是，它工作得很好，所以你可能不需要担心它。

### 接口和内省

“接口”概念与多态相关。当你处理多态对象时，你只关心它的接口（或“协议”）——世界所知的方方法和属性。在 Python 中，你不会明确指定一个对象需要有哪些方法才能作为参数接受。例如，你不会显式编写接口（就像在 Java 中那样）；你只是假设对象可以完成你要求它做的事情。如果它做不到，程序将失败。

通常，你只需要求对象符合某个接口（换句话说，实现某些方法），但如果你愿意，你可以相当灵活地提出要求。与其只是调用方法并寄希望于最好的结果，不如检查是否需要的方法存在，如果不存在，也许可以做一些其他的事情。

```
>>> hasattr(tc, 'talk')
True
>>> hasattr(tc, 'fnord')
False
```

在前面代码中，你发现 `tc`（如本章前面所述的 `TalkingCalculator`）有属性 `talk`（它指向一个方法），但没有属性 `fnord`。如果你想，你甚至可以检查 `talk` 属性是否可调用。

```
>>> callable(getattr(tc, 'talk', None))
True
>>> callable(getattr(tc, 'fnord', None))
False
```

注意，我并不是在 `if` 语句中使用 `hasattr` 并直接访问属性，而是使用 `getattr`，这允许我提供一个默认值（在这种情况下为 `None`），如果属性不存在，则使用该默认值。然后我对返回的对象使用 `callable`。

注意

`getattr` 的逆操作是 `setattr`，它可以用来设置对象的属性：

```
>>> setattr(tc, 'name', 'Mr. Gumby')
>>> tc.name
'Mr. Gumby'
```

如果你想查看对象中存储的所有值，你可以检查它的 `__dict__` 属性。如果你 *真的* 想要知道一个对象由什么组成，你应该看看 `inspect` 模块。它旨在为高级用户提供功能，例如制作对象浏览器（允许你以图形方式浏览 Python 对象的程序）和其他类似程序。有关探索对象和模块的更多信息，请参阅第 10 章中的“探索模块”部分。

抽象基类

你可以做得比手动检查单个方法更好。在 Python 的历史上，Python 几乎完全依赖于鸭子类型和假设你拥有的任何对象都可以完成其工作，可能使用 `hasattr` 进行一些检查以查找某些必需方法的 *some* 检查。在许多其他语言中，例如 Java 和 Go，有第三方模块提供各种实现，明确指定接口的想法。然而，最终，官方 Python 解决方案随着 `abc` 模块的引入而出现。此模块为所谓的抽象基类提供支持。一般来说，一个抽象类就是一个不能，或者至少 *不应该* 实例化的类。其任务是提供一组 *抽象方法*，子类应该实现。以下是一个简单的例子：

```
>>> from abc import ABC, abstractmethod
>>> class Talker(ABC):
...     @abstractmethod
...     def talk(self):
...         pass
```

抽象类（具有抽象方法的类）的最基本属性是它没有实例。

```
>>> Talker()
Traceback (most recent call last):
File "", line 1, in 
TypeError: Can't instantiate abstract class Talker with abstract methods talk
```

假设我们按以下方式对其进行子类化：

```
>>> class Knigget(Talker):
...     pass
```



我们还没有重写`talk`方法，所以这个类也是**抽象的**，不能被实例化。如果你尝试实例化，你会得到一个与上一个类似的错误信息。然而，我们可以重写它来实现所需的方法。

```
>>> class Knigget(Talker):
...     def talk(self):
...         print("Ni!")
```

现在，实例化它将正常工作。这是抽象基类的主要用途之一——也许是在 Python 中`isinstance`的唯一正确用途：如果我们首先检查给定的实例确实是一个`Talker`，那么我们可以确信，当我们需要它时，实例将具有`talk`方法。

```
>>> k = Knigget()
>>> isinstance(k, Talker)
True
>>> k.talk()
Ni!
```

尽管如此，我们仍然缺少图画的一个重要部分——那就是我之前暗示的，使`isinstance`更具多态性的部分。你看，抽象基类机制让我们能够以鸭子类型的精神使用这种实例检查！我们不关心你**是什么**——只关心你**能做什么**（即你实现了哪些方法）。所以如果你实现了`talk`方法，但不是`Talker`的子类，你仍然应该通过我们的类型检查。所以让我们再创建一个类。

```
>>> class Herring:
...     def talk(self):
...         print("Blub.")
...
```

这应该可以作为一个说话者通过——然而，它并不是一个`Talker`。

```
>>> h = Herring()
>>> isinstance(h, Talker)
False
```

当然，你可以简单地从`Talker`派生出一个子类，然后结束，但可能你正在从别人的模块中导入`Herring`，在这种情况下，这不是一个选择。而不是，比如说，创建`Herring`和`Talker`的子类，你可以在将`Herring`注册为`Talker`之后，这样所有的鲱鱼都被正确地识别为说话者。

```
>>> Talker.register(Herring)

>>> isinstance(h, Talker)
True
>>> issubclass(Herring, Talker)
True
```

然而，这里有一个潜在的弱点，它破坏了我们直接从抽象类派生时看到的保证。

```
>>> class Clam:
...       pass
>>> Talker.register(Clam)

>>> issubclass(Clam, Talker)
True
>>> c = Clam()
>>> isinstance(c, Talker)
True
>>> c.talk()
Traceback (most recent call last):
File "", line 1, in 
AttributeError: 'Clam' object has no attribute 'talk'
```

换句话说，`isinstance`返回`True`应该被视为一种**意图**的表达。在这种情况下，`Clam`是**打算**成为一个`Talker`。在鸭子类型的精神下，我们信任它完成其工作——遗憾的是，它失败了。

标准库提供了几个有用的抽象基类，例如在`collections.abc`模块中。有关`abc`模块的更多详细信息，请参阅 Python 标准库参考。

## 对面向对象设计的思考

关于面向对象程序设计已经写了很多书，尽管这不是本书的重点，但我将给你一些提示：

*   收集属于一起的东西。如果一个函数操作一个全局变量，这两个可能最好放在一个类中，作为一个属性和方法。

*   不要让对象变得过于亲密。方法应该主要关注它们自己实例的属性。让其他实例管理它们自己的状态。

*   简单化。保持你的方法小。作为一个经验法则，你应该能够在 30 秒内阅读（并理解）你大多数的方法。对于其余的，尽量保持它们短于一页或一屏。

在确定你需要哪些类以及它们应该有哪些方法时，你可以尝试以下方法：

1.  写下你问题的描述（程序应该做什么？）。在所有名词、动词和形容词下划线。

2.  遍历名词，寻找潜在的类。

3.  遍历动词，寻找潜在的方法。

4.  遍历形容词，寻找潜在属性。

5.  将方法和属性分配给你的类。

现在你有一个面向对象模型的初步草图。你可能还想要考虑类和对象将有什么责任和关系（如继承或合作）。为了完善你的模型，你可以这样做：

1.  写下（或想出）一组*用例*——程序可能被使用的场景。尽量覆盖所有功能。

2.  逐步思考每个用例，确保你的模型涵盖了所有需要的内容。如果有什么缺失，添加它。如果有什么不太对劲，改变它。继续直到你满意。

当你有一个你认为会工作的模型时，你可以开始编写代码。很可能会需要修改你的模型或程序的某些部分。幸运的是，在 Python 中这很容易，所以不要担心。直接开始吧。（如果你需要更多关于面向对象编程的指导，请参阅第 19 章中建议的书籍列表。）

## 摘要

本章不仅提供了关于 Python 语言的信息，还介绍了几个可能对你来说完全陌生的概念。以下是一个总结：

*   **对象**：一个对象由属性和方法组成。属性是对象的一部分变量，方法基本上是存储在属性中的函数。与（绑定）方法和其他函数之间的一个区别是，方法总是接收它们所属的对象作为它们的第一参数，通常称为`self`。

*   **类**：一个类代表一组（或一种）对象，每个对象（实例）都有一个类。类的主要任务是定义其实例将具有的方法。

*   **多态性**：多态性是能够以相同方式处理不同类型和类的对象的特性——你不需要知道对象属于哪个类，就可以调用其方法之一。

*   **封装**：对象可以隐藏（或封装）它们的内部状态。在某些语言中，这意味着它们的（属性）状态只能通过它们的方法访问。在 Python 中，所有属性都是公开可用的，但程序员仍然应该小心直接访问对象的状态，因为他们可能无意中以一种方式使状态不一致。

*   **继承**：一个类可以是一个或多个其他类的子类。子类然后继承所有超类的方法。你可以使用多个超类，并且这个特性可以用来组合正交（独立且无关）的功能部分。实现这种功能的一种常见方法是使用核心超类以及一个或多个*混合*超类。

*   **接口**和**内省**：通常，你不想太深入地检查对象。你依赖于多态性并调用你需要的方法。然而，如果你想找出一个对象有哪些方法或属性，有一些函数会为你做这件事。

*   **抽象基类**：使用`abc`模块，你可以创建所谓的抽象基类，这些类用于标识一个类应该提供的功能类型，而不实际实现它。

*   **面向对象设计**：关于如何（或是否！）进行面向对象设计有很多意见。无论你在这个问题上的立场如何，理解你的问题至关重要，并创建一个易于理解的设计非常重要。



### 本章节的新功能

| 函数 | 描述 |
| --- | --- |
| `callable(object)` | 判断对象是否可调用（例如函数或方法） |
| `getattr(object, name[, default])` | 获取属性的值，可选地提供一个默认值 |
| `hasattr(object, name)` | 判断对象是否有指定的属性 |
| `isinstance(object, class)` | 判断对象是否是类的实例 |
| `issubclass(A, B)` | 判断 `A` 是否是 `B` 的子类 |
| `random.choice(sequence)` | 从非空序列中选择一个随机元素 |
| `setattr(object, name, value)` | 将对象的给定属性设置为 `value` |
| `type(object)` | 返回对象的类型 |

### 接下来是什么？

你已经学到了很多关于创建自己的对象以及这有多么有用。在深入探索 Python 的特殊方法（第 9 章）之前，让我们通过一个小章节来休息一下，关于异常处理。

脚注 1   2

# 8. 异常

在编写计算机程序时，通常可以区分正常流程和异常情况（不寻常的情况）。这些异常事件可能是错误（例如尝试将一个数除以零）或可能不会经常发生的事情。为了处理这些异常事件，你可能会在事件可能发生的地方使用条件语句（例如，让程序检查每次除法中的除数是否为零）。然而，这不仅效率低下且不灵活，还会使程序难以阅读。你可能想忽略这些异常事件，只希望它们不会发生，但 Python 提供了一种强大的替代方案——异常处理机制。

在本章中，你将学习如何创建和引发自己的异常，以及如何以各种方式处理异常。

## 什么是异常？

为了表示异常条件，Python 使用 *异常对象*。当它遇到错误时，它会 *引发* 一个异常。如果这样的异常对象没有被处理（或 *捕获*），程序将终止并显示所谓的 traceback（错误消息）。

```
>>> 1 / 0
Traceback (most recent call last):
File "", line 1, in 
ZeroDivisionError: integer division or modulo by zero
```

如果异常只能用于显示这样的错误消息，它们就不会很有趣。然而，事实上，每个异常都是某个类的实例（在这种情况下是 `ZeroDivisionError`），这些实例可以通过各种方式引发和捕获，允许你捕获错误并对其进行处理，而不是让整个程序失败。

## 按照你的方式制造错误……

正如你所看到的，当出现错误时，异常会自动引发。在查看如何处理这些异常之前，让我们看看你如何自己引发异常——甚至创建你自己的异常类型。

### raise 语句

要引发异常，你使用 `raise` 语句，并带有参数，该参数是类（它应该继承自 `Exception`）或实例。当使用类时，会自动创建一个实例。以下是一个示例，使用内置异常类 `Exception`：

```
>>> raise Exception
Traceback (most recent call last):
File "", line 1, in 
Exception
>>> raise Exception('hyperdrive overload')
Traceback (most recent call last):
File "", line 1, in 
Exception: hyperdrive overload
```

第一个示例 `raise Exception` 引发了一个通用的异常，没有关于错误原因的信息。在上一个示例中，我添加了错误消息 `hyperdrive overload`。

许多内置类都是可用的。表 8-1 描述了一些最重要的类。你可以在 Python 库参考中找到它们的描述，在“内置异常”部分。所有这些异常类都可以用于你的 `raise` 语句中。

表 8-1

*一些* *内置异常*

| **类名** | **描述** |
| --- | --- |
| `Exception` | 几乎所有异常的基类。 |
| `AttributeError` | 当属性引用或赋值失败时引发。 |
| `OSError` | 当 os 特定的系统函数返回与系统相关的错误时引发，包括 I/O 错误，例如“文件未找到”。 |
| `IndexError` | 当在序列中使用不存在的索引时引发。`LookupError` 的子类。 |
| `KeyError` | 当在映射中使用不存在的键时引发。`LookupError` 的子类。 |
| `NameError` | 当找不到名称（变量）时引发。 |
| `SyntaxError` | 当代码格式不正确时引发。 |
| `TypeError` | 当将内置操作或函数应用于错误类型的对象时引发。 |
| `ValueError` | 当将内置操作或函数应用于具有正确类型但值不合适的对象时引发。 |
| `ZeroDivisionError` | 当除法或取模操作的第二个参数为零时引发。 |

```
>>> raise ArithmeticError
Traceback (most recent call last):
File "", line 1, in 
ArithmeticError
```

### 自定义异常类

尽管内置异常涵盖了大量的内容，并且对于许多目的来说已经足够，但有时你可能想创建自己的。例如，在 `hyperdrive overload` 示例中，是否有一个特定的 `HyperdriveError` 类来表示超光速驱动器中的错误条件会更自然？错误消息可能已经足够，但正如你将在下一节（“捕获异常”）中看到的，你可以根据它们的类选择性地处理某些类型的异常。因此，如果你想要使用特殊的错误处理代码来处理超光速驱动器错误，你需要为异常创建一个单独的类。

那么，你如何创建异常类呢？就像任何其他类一样——但请确保继承自 `Exception`（无论是直接还是间接，这意味着继承任何其他内置异常都是可以的）。因此，编写自定义异常基本上相当于以下内容：

```
class SomeCustomException(Exception): pass
```

这实际上并不需要做太多工作，对吧？（如果你想，你当然可以在你的异常类中添加方法。）



## 捕获异常

异常处理不仅对 Python 非常重要，对所有编程语言也是如此。通常在交互式工作，一次执行一行代码时，可能甚至不会使用异常处理。然而，当涉及到程序开发时，必须保证在所有可能的情况下都能完整执行，正确的异常处理是必不可少的。

对于在 Python 中运行和开发较长的程序，交互式模式当然不是最好的选择，因此像 Python 控制台和 iPython 这样的工具并不非常合适。相反，您可以使用通用的文本编辑器，将 Python 代码写入其中，并保存为`.py`文件，然后从命令行以这种方式运行它：

```
python program_name.py
```

另一个选项是由 IDLE 应用程序提供的。（有关最适合开发 Python 代码的应用程序的更多信息，请参阅附录 C。）IDLE 不仅允许您像经典 Python 控制台一样逐行执行 Python 代码，还可以在额外的窗口中并行开发`.py`文件程序，然后在主窗口中直接执行它们，使用菜单命令。

要启动 IDLE 应用程序，只需在命令行中运行以下命令：

```
idle
```

屏幕上会出现一个应用程序窗口，如图 8-1 所示。

![](img/118156_4_En_8_Fig1_HTML.png)

IDLE Shell 3.11.5 应用程序窗口的屏幕截图。包括 Python 3.11.5、Anaconda Inc 打包、v 1916、64 位 win 32 等详细信息。命令行的开始由 3 个右箭头表示。

图 8-1

*IDLE 应用程序窗口*

现在，正如之前提到的，关于异常的有趣之处在于您可以处理它们（通常称为*捕获*或*捕捉*异常）。您使用`try`/`except`语句来完成此操作。假设您创建了一个程序，允许用户输入两个数字，然后将一个除以另一个，如下所示：

```
x = int(input('Enter the first number: '))
y = int(input('Enter the second number: '))
print(x / y)
```

然后在 IDLE 中，选择菜单项文件➤新建文件，您将看到一个文本编辑器窗口出现。输入程序代码，如图 8-2 所示。

![](img/118156_4_En_8_Fig2_HTML.png)

一个标题为 untitled 的窗口覆盖在 IDLE Shell 3.11.5 窗口上。3 行代码为 x = int(input('Enter the first number: '))，y = int(input('Enter the second number: '))，print(x / y)。

图 8-2

*IDLE 应用程序中的程序编辑*

在此，从菜单中选择文件➤另存为，并输入程序名称，如图 8-3 所示。在此阶段，您可以将其保存为`exceptions.py`。

![](img/118156_4_En_8_Fig3_HTML.jpg)

一个标题为 untitled 的窗口，3 行代码覆盖在 IDLE Shell 3.11.5 窗口上。在菜单栏上从文件选项卡中选择保存为，在下拉菜单中选择保存。其他选项包括新建文件、打开、最近文件、保存、另存为副本和打印窗口。

图 8-3

在 IDLE 应用程序中保存程序

现在我们可以运行新程序，使用运行➤运行模块。程序输出将出现在主 IDLE 窗口中，要求您输入两个数值。

此代码将正常工作，直到用户将第二个数字输入为零，如图 8-4 所示。

![](img/118156_4_En_8_Fig4_HTML.png)

IDLE Shell 3.11.5 窗口的屏幕截图。程序以第一个数字为 10，第二个数字为 0 运行。第 3 行代码 print(x / y)抛出除零错误。

图 8-4

*exception.py 程序的执行*

为了捕获异常并执行一些错误处理（在这种情况下，简单地打印一个更友好的错误消息），您可以像这样重写程序：

```
try:
x = int(input('Enter the first number: '))
y = int(input('Enter the second number: '))
print(x / y)
except ZeroDivisionError:
print("The second number can't be zero!")
```

以相同的方式执行修改后的程序，我们将看到异常被正确捕获和处理，如图 8-5 所示。

![](img/118156_4_En_8_Fig5_HTML.png)

2 个级联屏幕截图。exception.py 文件窗口具有 try 块，包含 x 和 y 的输入以及 print x / y，以及 except ZeroDivisionError:，打印第二个数字不能为零。在后面的 Shell 窗口上的执行有输入 10 和 0，消息第二个数字不能为零。

图 8-5

*exception.py 程序的执行*

这看起来可能像是一个简单的`if`语句检查`y`的值会更简单易用，在这种情况下，这确实可能是一个更好的解决方案。但是，如果您在程序中添加了更多的除法，您将需要为每个除法添加一个`if`语句；通过使用`try`/`except`，您只需要一个错误处理器。

注意

异常会从函数中传播到调用它们的地方，如果在那里也没有捕获，异常将“冒泡”到程序的最高级别。这意味着您可以使用`try`/`except`来捕获在其他人的函数中引发的异常。有关更多详细信息，请参阅本章后面的“异常和函数”部分。



### 看看，妈妈，没有参数！

如果你已经捕获了一个异常，但你想再次抛出它（换句话说，传递它），你可以不带任何参数地调用 `raise`。（如果你已经捕获了异常，你也可以明确地提供它，如本章后面的“捕获对象”部分所述。）

作为一个说明这种用法可能很有用的例子，考虑一个具有“抑制” `ZeroDivisionError` 异常能力的计算器类。如果这种行为被打开，计算器会打印出错误消息而不是让异常传播。如果计算器用于与用户的交互会话中，这很有用，但如果它用于程序内部，抛出异常会更好。因此，可以关闭抑制。以下是这样类的代码：

```
class MuffledCalculator:
    muffled = False
    def calc(self, expr):
        try:
            return eval(expr)
        except ZeroDivisionError:
            if self.muffled:
                print('除以零是非法的')
            else:
                raise
```

注意

如果发生除以零的情况并且抑制被打开，`calc` 方法将（隐式地）返回 `None`。换句话说，如果你打开了抑制，你不应该依赖于返回值。

在 IDLE 中打开一个新文件，并将类复制到其中。将其保存为 `MuffledCalculator.py` 并作为模块运行。在 IDLE 窗口中你不会看到太多，但类已经执行并加载到会话中。（这基本上就像你将其导入到代码中一样）。以下是如何使用此类的示例，包括有和无抑制的情况。你可以将此代码交互式地插入到 IDLE 的主会话中：

```
>>> calculator = MuffledCalculator()
>>> calculator.calc('10 / 2')
5.0
>>> calculator.calc('10 / 0') # 无抑制
Traceback (most recent call last):
  File "", line 1, in 
calculator.calc('10 / 0')
  File "MuffledCalculator.py", line 5, in calc
    return eval(expr)
  File "", line 1, in 
ZeroDivisionError: division by zero
>>> calculator.muffled = True
>>> calculator.calc('10 / 0')
除以零是非法的
```

正如你所看到的，当计算器没有抑制时，`ZeroDivisionError` 被捕获但传递了。

在无法处理异常的情况下，在 `except` 子句中使用不带参数的 `raise` 通常是一个好选择。尽管如此，有时你可能想抛出一个 *不同的* 异常。在这种情况下，导致 `except` 子句的原因的异常将被存储为你的异常的 *上下文*，并成为最终错误消息的一部分，例如：

```
>>> try:
...     1/0
... except ZeroDivisionError:
...     raise ValueError
...
```

运行此代码将给出类似于图 8-6 所示的错误消息。

![](img/118156_4_En_8_Fig6_HTML.png)

代码运行的截图。包括尝试 1 除以 0 和 except 零除以错误：raise 值错误。2 个跟踪回，错误消息为，零除以错误：在 1 除以 0 中除以零。在处理此异常时，另一个异常作为 raise 值错误发生。

图 8-6

抛出不同的异常

你可以使用语句的 `raise ... from ...` 版本提供自己的上下文异常，或者使用 `None` 来抑制上下文。

```
>>> try:
...     1/0
... except ZeroDivisionError:
...     raise ValueError from None
...
Traceback (most recent call last):
  File "", line 4, in 
raise ValueError from None
ValueError
```

### 一个以上的 except 子句

如果你再次运行上一节中的程序 `exceptions.py`（你可以很容易地从 IDLE 菜单中的文件➤最近文件中找到它）并在提示符中输入一个非数字值，将发生另一个异常。

```
输入第一个数字：10
输入第二个数字：Hello, world!
Traceback (most recent call last):
  File "exceptions.py", line 3, in 
y = int(input('输入第二个数字： '))
ValueError: invalid literal for int() with base 10: 'Hello, world!'
```

因为 `except` 子句只查找 `ZeroDivisionError` 异常，所以这个异常漏掉了并使程序停止。为了捕获这个异常，你可以在同一个 `try`/`except` 语句中添加另一个 `except` 子句。

```
try:
x = int(input('输入第一个数字： '))
y = int(input('输入第二个数字： '))
print(x / y)
except ZeroDivisionError:
    print("第二个数字不能为零！")
except ValueError:
    print("那不是一个数字，对吗？")
```

这次，当你运行代码时，你会发现这种类型的异常也会被正确处理，如图 8-7 所示。

![](img/118156_4_En_8_Fig7_HTML.png)

代码运行的输出截图。读取以下内容。行 1，输入第一个数字：10。行 2，输入第二个数字：hello, world!。行 3，那不是一个数字，对吗？

图 8-7

处理不正确的文本输入值

这次使用 `if` 语句会更困难。你如何检查一个值是否可以用于除法？有几种方法，但事实上，最好的方法是简单地除以值以查看它是否有效。

还要注意异常处理是如何不使原始代码杂乱无章的。添加大量的 `if` 语句来检查可能出现的错误条件很容易使代码难以阅读。

### 使用一个块捕获两个异常

如果你想用一个块捕获多个异常类型，你可以将它们全部指定在一个元组中，如下所示：

```
try:
x = int(input('输入第一个数字： '))
y = int(input('输入第二个数字： '))
print(x / y)
except (ZeroDivisionError, ValueError, NameError):
    print('你的数字是无效的...')
```

在上面的代码中，如果用户输入一个字符串或不是数字的任何东西，或者第二个数字是零，将打印出相同的错误消息。当然，仅仅打印一个错误消息并不是很有帮助。另一种选择可能是继续请求数字，直到除法有效。我将在本章后面的“一切顺利时”部分向你展示如何做到这一点。

注意，`except` 子句中异常周围的括号很重要。一个常见的错误是省略这些括号，在这种情况下，你可能会得到你不想得到的结果。有关解释，请参阅下一节，“捕获对象”。

### 捕获对象

如果你想在一个 `except` 子句中访问异常对象本身，你可以使用两个参数而不是一个。（注意，即使你正在捕获多个异常，你也只向 `except` 提供一个参数——一个元组。）这可以很有用（例如）如果你想让程序继续运行，但你想以某种方式记录错误（例如，只是将错误打印给用户）。以下是一个示例程序，它会打印出异常（如果发生），但继续运行：

```
try:
x = int(input('输入第一个数字： '))
y = int(input('输入第二个数字： '))
print(x / y)
except (ZeroDivisionError, ValueError) as e:
    print(e)
```

运行代码将给出类似于图 8-8 所示的结果。

![](img/118156_4_En_8_Fig8_HTML.png)

代码运行的输出截图。读取以下内容。行 1，输入第一个数字：10。行 2，输入第二个数字：hello, world!。行 3，invalid literal for int open and close parentheses, with base 10：'hello, world!'。

图 8-8

处理异常而不停止执行

在这个小程序的 `except` 子句中再次捕获两种类型的异常，但因为你还明确地捕获了对象本身，所以你可以将其打印出来，用户可以看到发生了什么。（你将在本章后面的“一切顺利时”部分看到这种应用的更多有用示例。）



### 一个真正的万用
即使程序处理了多种类型的异常，一些异常仍然可能溜走。例如，使用相同的除法程序，只需在提示符下尝试按下 Enter 键，而不输入任何内容。你应该得到一个错误消息和一些关于出错信息（一个 *堆栈跟踪*），大致如下：

```
Traceback (most recent call last):
...
ValueError: invalid literal for int() with base 10: ''
```

这个异常通过了 `try`/`except` 语句——这是正确的。你没有预见这种情况，也没有为此做好准备。在这些情况下，程序立即崩溃（这样你可以看到出了什么问题）比简单地用一个不打算捕获它的 `try`/`except` 语句隐藏异常要好。

然而，如果你 *确实* 想要在一个代码块中捕获 *所有* 异常，你只需省略 `except` 子句中的异常类。

```
try:
x = int(input('输入第一个数字: '))
y = int(input('输入第二个数字: '))
print(x / y)
except:
print('出了点问题...')
```

现在你可以做几乎任何事情。

```
输入第一个数字: "This" is *completely* illegal 123
出了点问题...
```

以这种方式捕获所有异常是危险的，因为它将隐藏你没有想到的错误以及那些你准备好的错误。它还会捕获用户尝试通过 `Ctrl-C` 终止执行、你调用的函数尝试通过 `sys.exit` 终止执行等情况。在大多数情况下，最好使用 `except Exception as e` 并可能对异常对象 `e` 进行一些检查。这样，就可以让那些不 *不* 继承自 `Exception` 的非常少数异常溜走。这包括继承自 `Exception` 本身的超类 `BaseException` 的子类 `SystemExit` 和 `KeyboardInterrupt`。

### 一切顺利时

在某些情况下，有一个代码块在发生错误时执行是有用的；就像条件语句和循环一样，你可以在 `try`/`except` 语句中添加一个 `else` 子句。

```
try:
print('一个简单的任务')
except:
print('什么？出了什么问题？')
else:
print('啊...一切按计划进行。')
```

如果你运行这个程序，你会得到以下输出：

```
一个简单的任务
啊...一切按计划进行。
```

有了这个 `else` 子句，你可以实现本章前面“用一个块捕获两个异常”部分中暗示的循环。所以，让我们再次取 `exceptions.py` 程序代码，并进一步修改如下：

```
while True:
try:
x = int(input('输入第一个数字: '))
y = int(input('输入第二个数字: '))
value = x / y
print('x / y 是', value)
except:
print('无效输入。请重试。')
else:
break
```

在这里，循环只有在没有抛出异常时才会被中断（由 `else` 子句中的 `break` 语句）。换句话说，只要发生错误，程序就会继续请求新的输入。图 8-9 展示了一个示例运行。

![](img/118156_4_En_8_Fig9_HTML.png)

一个代码运行的输出截图。前两次尝试输入为 1 和 0，以及 1 和 hello world 逗号感叹号，显示无效输入，请重试。第一次输入为 foo，给出相同的信息。10 和 2 给出，x 除以 y 是 5.0。

图 8-9

`exceptions.py` 程序的示例运行

如前所述，使用空 `except` 子句的更好替代方案是捕获 `Exception` 类的所有异常（这将捕获任何子类的所有异常）。你不能百分之百确定你会捕获到所有东西，因为你的 `try`/`except` 语句中的代码可能很糟糕，使用了旧式的字符串异常或者可能创建了一个不继承自 `Exception` 的自定义异常。然而，如果你选择 `except Exception` 版本，你可以使用本章前面“捕获对象”部分中的技术，在你的小除法程序中打印出更有指导意义的错误消息。

```
while True:
try:
x = int(input('输入第一个数字: '))
y = int(input('输入第二个数字: '))
value = x / y
print('x / y 是', value)
except Exception as e:
print('无效输入:', e)
print('请重试')
else:
break
```

图 8-10 展示了修改后代码的示例运行。

![](img/118156_4_En_8_Fig10_HTML.png)

一个代码运行的输出截图。第一次尝试输入为 1 和 0，给出无效输入，除以 0，请重试。第一次输入为 x，给出无效输入，无效的 int() 文字符号，以 10 为基数：x。10 和 2 给出，x 除以 y 是 5.0。

图 8-10

*修改后的* *exceptions.py* 程序的示例运行

### 最后……

最后，有 `finally` 子句。你使用它来在可能发生异常之后进行清理。它与 `try` 子句结合使用。

```
x = None
try:
x = 1 / 0
finally:
print('清理中...')
del x
```

将此代码保存为 IDLE 中的 `div.py` 程序。在这种情况下，你可以 *保证* 无论 `try` 子句中发生什么异常，`finally` 子句都将被执行。在 `try` 子句之前初始化 `x` 的原因是因为否则它将永远不会被分配一个值，因为发生了 `ZeroDivisionError`。这将导致在 `finally` 子句中使用 `del` 时抛出异常，而你 *不会* 捕获它。

如果你运行这个程序，清理将在程序崩溃和燃烧之前进行。

```
清理中...
Traceback (most recent call last):
File "div.py", line 3, in <module>
x = 1 / 0
ZeroDivisionError: integer division or modulo by zero
```

虽然使用 `del` 来删除变量是一种相当愚蠢的清理方式，但 `finally` 子句对于关闭文件或网络套接字等操作可能非常有用。（你将在第 14 章节中了解更多关于这些内容。）

你还可以将 `try`、`except`、`finally` 和 `else`（或其中三者）组合在一个单独的语句中。

```
try:
1 / 0
except NameError:
print("未知变量")
else:
print("一切顺利！")
finally:
print("清理中。")
```

## 异常和函数

异常和函数协同工作得相当自然。如果在函数内部抛出异常并且没有在那里处理，它就会传播（*冒泡*）到函数被调用的地方。如果在那里也没有处理，它将继续传播，直到达到主程序（全局作用域），如果没有异常处理程序在那里，程序将停止并显示堆栈跟踪。让我们看看一个例子：

```
>>> def faulty():
...     raise Exception('出了点问题')
...
>>> def ignore_exception():
...     faulty()
...
>>> def handle_exception():
...     try:
...         faulty()
...     except:
...         print('异常已处理')
...
>>> ignore_exception()
Traceback (most recent call last):
File "", line 1, in 
ignore_exception()
File "", line 2, in ignore_exception
faulty()
File "", line 2, in faulty
raise Exception('出了点问题')
Exception: 出了点问题
>>> handle_exception()
异常已处理
```

正如你所看到的，`faulty` 中抛出的异常通过 `faulty` 和 `ignore_exception` 传播，并最终导致堆栈跟踪。同样，它传播到 `handle_exception`，但在那里通过 `try`/`except` 语句处理。 



## 异常处理的禅意

异常处理并不复杂。如果你知道代码的某个部分可能会引发某种异常，而你又不希望程序在发生异常时仅仅终止并显示堆栈跟踪，那么你可以根据需要添加必要的 `try`/`except` 或 `try`/`finally` 语句（或它们的组合）来处理它。

有时，你可以用条件语句完成与异常处理相同的事情，但条件语句可能最终会显得不那么自然，也不那么易于阅读。另一方面，一些看起来像是 `if`/`else` 的自然应用，实际上可能用 `try`/`except` 实现得更好。让我们看看几个例子。

假设你有一个字典，你想要打印存储在特定键下的值，如果有的话。如果没有，你不想做任何事情。代码可能如下所示：

```
def describe_person(person):
    print('Description of', person['name'])
    print('Age:', person['age'])
    if 'occupation' in person:
        print('Occupation:', person['occupation'])
```

将其保存为 `describePerson.py` 并作为模块运行。然后在主 IDLE 会话中，向该函数提供一个包含姓名为 Throatwobbler Mangrove、年龄为 42（但没有职业）的字典。

```
>>> p = {'name': 'Throatwobbler Mangrove', 'age': 42}
>>> describe_person(p)
```

通过执行前两个命令，我们将获得类似于图 8-11 所示的结果。

![](img/118156_4_En_8_Fig11_HTML.png)

代码运行的截图。代码中有一个名为 p 的字典，包含姓名为 Throatwobbler Mangrove、年龄为 42 的两个键值对，并描述了 p 的人。输出显示第 1 行为 Throatwobbler Mangrove 的描述，第 2 行为年龄冒号 42。

图 8-11

describe_person 函数执行的一个示例

如果你在字典中添加“camper”职业，如下所示，你将获得类似于图 8-12 所示的输出。

![](img/118156_4_En_8_Fig12_HTML.jpg)

代码运行的截图。代码中有一个名为 p 的字典，包含姓名为 Throatwobbler Mangrove、年龄为 42 和职业为 camper 的三个键值对，并描述了 p 的人。输出显示第 1 行为 Throatwobbler Mangrove 的描述，第 2 行为年龄冒号 42，第 3 行为职业冒号 camper。

图 8-12

describe_person 函数执行的另一个示例

```
>>> p = {'name': 'Throatwobbler Mangrove', 'age': 42, 'occupation':'camper' }
>>> describe_person(p)
```

代码直观但有点低效（尽管这里的主要关注点是代码的简洁性）。它必须查找键 `'occupation'` 两次——一次是为了查看键是否存在（在条件中），一次是为了获取值（打印它）。另一种定义如下：

```
def describe_person(person):
    print('Description of', person['name'])
    print('Age:', person['age'])
    try:
        print('Occupation:', person['occupation'])
    except KeyError: pass
```

在这里，函数简单地假设键 `'occupation'` 存在。如果你假设它通常存在，这可以节省一些精力。值将被检索并打印——不需要额外的检索来检查它是否确实存在。如果键不存在，将引发 `KeyError` 异常，该异常被 `except` 子句捕获。你还可以在检查对象是否具有特定属性时找到 `try`/`except` 的用途。假设你想检查一个对象是否具有 `write` 属性，例如。然后你可以使用如下代码：

```
try:
    obj.write
except AttributeError:
    print('The object is not writeable')
else:
    print('The object is writeable')
```

在这里，`try` 子句只是访问属性而没有做任何有用的事情。如果引发 `AttributeError`，则对象没有该属性；否则，它有该属性。这是第 7 章中介绍的 `getattr` 解决方案的自然替代品。你更喜欢哪一个在很大程度上取决于个人喜好。

请注意，这里的效率提升并不大。（它更像是 *真的真的很小*。）一般来说（除非你的程序存在性能问题），你不必过于担心这种优化。重点是，在许多情况下，使用 `try`/`except` 语句比使用 `if`/`else` 更自然（更“Pythonic”），你应该养成在可能的情况下使用它们的习惯.^(³²)

## 并非所有都那么特别

如果你只想提供一个 *警告*，说明事情并不完全如预期的那样，你可以使用 `warnings` 模块中的 `warn` 函数。

```
>>> from warnings import warn
>>> warn("I've got a bad feeling about this.")
Warning (from warnings module):
File "", line 1
UserWarning: I've got a bad feeling about this.>>>
```

警告只会显示一次。如果你再次运行最后一行，什么也不会发生。

其他使用你的模块的代码可以使用来自同一模块的 `filterwarnings` 函数抑制你的警告，或仅抑制特定类型的警告，指定几种可能的操作之一，包括 `"error"` 和 `"ignore"`。第一个将在警告发生时引发异常，而第二个将忽略并抑制任何警告。

```
>>> from warnings import filterwarnings
>>> filterwarnings("ignore")
>>> warn("Anyone out there?")
>>> filterwarnings("error")
>>> warn("Something is very wrong!")
Traceback (most recent call last):
File "", line 1, in 
warn("Something is very wrong!")
UserWarning: Something is very wrong!
```

正如你所看到的，引发的异常是 `UserWarning`。你可以在发出警告时指定不同的异常，或 *警告类别*。这个异常应该是 `Warning` 的子类。你提供的异常将在你将警告转换为错误时使用，但你也可以用它来专门过滤掉特定类型的警告。

```
>>> filterwarnings("error")
>>> warn("This function is really old...", DeprecationWarning)
Traceback (most recent call last):
File "", line 1, in 
warn("This function is really old...", DeprecationWarning)
DeprecationWarning: This function is really old..
>>> filterwarnings("ignore", category=DeprecationWarning)
>>> warn("Another deprecation warning.", DeprecationWarning)
>>> warn("Something else.")
Traceback (most recent call last):
File "", line 1, in 
warn("Something else.")
UserWarning: Something else.
```

`warnings` 模块有一些比基本使用更高级的功能。如果你对此好奇，请查阅库参考。




## 快速总结

本章涵盖的主要主题如下：

*   **异常对象**：异常情况（例如发生错误时）由异常对象表示。这些对象可以通过多种方式操作，但如果忽略它们，将终止您的程序。

*   **引发异常**：您可以使用`raise`语句引发异常。它接受异常类或异常实例作为其参数。您还可以提供两个参数（异常和错误消息）。如果您在`except`子句中不带参数调用`raise`，则它将“重新引发”该子句捕获的异常。

*   **自定义异常类**：您可以通过从`Exception`派生来创建自己的异常类型。

*   **捕获异常**：您使用`try`语句的`except`子句来捕获异常。如果您在`except`子句中未指定类，则捕获所有异常。您可以通过将它们放入元组中来指定多个类。如果您向`except`提供两个参数，则第二个参数绑定到异常对象。您可以在同一个`try`/`except`语句中包含多个`except`子句，以针对不同的异常做出不同的反应。

*   **else 子句**：除了`except`之外，您还可以使用`else`子句。如果主`try`块中没有引发异常，则执行`else`子句。

*   **finally**：如果您需要确保某些代码（例如清理代码）执行，无论是否引发异常，则可以使用`try`/`finally`。然后，将此代码放入`finally`子句。

*   **异常与函数**：当您在函数内部引发异常时，它将传播到函数被调用的地方。（对于方法也是如此。）

*   **警告**：警告与异常类似，但通常只会打印出错误消息。您可以指定一个*警告类别*，它是`Warning`的子类。

### 本章新函数

| 函数 | 描述 |
| --- | --- |
| `warnings.filterwarnings(action, category=Warning, ...)` | 用于过滤警告 |
| `warnings.warn(message, category=None)` | 用于发出警告 |

### 接下来是什么？

虽然您可能认为本章的内容非常出色（请原谅这个双关语），但下一章才是真正神奇的。好吧，*几乎*神奇。

脚注 1

# 9. 魔法方法、属性和迭代器

在 Python 中，一些名称以特殊的方式拼写，带有两个前导下划线和两个尾随下划线。例如，您已经遇到了一些这样的名称（例如`__future__`）。这种拼写表示该名称具有特殊的意义——您永远不应该为您的程序发明这样的名称。在语言中，这样一组非常突出的名称是*魔法*（或特殊）方法名称。如果您的对象实现了这些方法之一，Python 将在特定情况下（确切地说取决于名称）调用该方法。很少需要直接调用这些方法。

本章将讨论一些重要的魔法方法（最值得注意的是`__init__`方法和一些与项目访问相关的方 法，允许您创建自己的序列或映射）。它还涉及两个相关主题：属性（在 Python 的先前版本中通过魔法方法处理，但现在由`property`函数处理）和迭代器（它们使用魔法方法`__iter__`来使它们能够在`for`循环中使用）。您将在本章末尾找到一个丰富的示例，它使用您迄今为止学到的一些东西来解决一个相当困难的问题。

## 构造函数

我们将首先查看的魔法方法是构造函数。如果您以前从未听说过“构造函数”这个词，它基本上是我已经在一些示例中使用的初始化方法的华丽名称，名称为`__init__`。然而，将构造函数与普通方法区分开来的是，构造函数在对象创建后立即自动调用。因此，而不是像我现在一直在做的那样：

```
f = FooBar()
f.init()
```

构造函数使您能够简单地这样做：

```
f = FooBar()
```

在用类开发代码时，一种很好的方法是使用 IDLE（如前一章所述）。这允许您与交互式 Python 控制台并行开发和修改类的代码。

在 Python 中创建构造函数非常简单；只需将`init`方法的名称从普通的`init`更改为魔法版本`__init__`。

```
class FooBar:
def __init__(self):
self.somevar = 42
```

复制类代码，将其保存为`foobar.py`，然后像前一章那样直接从 IDLE 作为模块运行（有关更多信息，请参阅附录 C）。

```
>>> f = FooBar()
>>> f.somevar

```

现在，这真是太好了。但您可能想知道如果给构造函数一些参数来处理会发生什么。考虑以下：

```
class FooBar:
def __init__(self, value=42):
self.somevar = value
```

您认为您会如何使用它？因为参数是可选的，您当然可以继续像什么都没发生一样。但如果你想使用它（或者你没有使其可选），我相信你已经猜到了，但让我还是给你看看。

```
>>> f = FooBar('This is a constructor argument')
>>> f.somevar
'This is a constructor argument'
```

在 Python 的所有魔法方法中，`__init__`无疑是您将使用最多的方法之一。

注意

Python 有一个名为`__del__`的魔法方法，也称为*析构函数*。它在对象被销毁（垃圾回收）之前调用，但由于您无法真正知道何时（或是否）发生这种情况，因此我建议您尽可能远离`__del__`。



### 通常情况下重写方法，尤其是构造函数

在第 7 章中，你学习了继承。每个类可能有一个或多个超类，它们从这些超类继承行为。如果在类 `B` 的实例上调用方法（或访问属性）而未找到，则将搜索其超类 `A`。考虑以下两个类：

```
class A:
def hello(self):
print("Hello, I'm A.")
class B(A):
pass
```

类 `A` 定义了一个名为 `hello` 的方法，该方法被类 `B` 继承。以下是如何使用这些类的示例：

```
>>> a = A()
>>> b = B()
>>> a.hello()
Hello, I'm A.
>>> b.hello()
Hello, I'm A.
```

因为 `B` 没有定义自己的 `hello` 方法，所以当调用 `hello` 时会打印出原始消息。

在子类中添加功能的一种基本方法就是简单地添加方法。然而，你可能想通过重写一些超类的方法来自定义继承的行为。例如，`B` 可以重写 `hello` 方法。考虑 `B` 的以下修改定义：

```
class B(A):
def hello(self):
print("Hello, I'm B.")
```

使用这个定义，`b.hello()` 将给出不同的结果。

```
>>> b = B()
>>> b.hello()
Hello, I'm B.
```

重写是继承机制的一个重要方面，对于构造函数来说可能尤为重要。构造函数用于初始化新创建的对象的状态，大多数子类除了需要超类的初始化代码外，还需要自己的初始化代码。尽管重写机制对所有方法都是相同的，但你可能会在处理构造函数时比在重写普通方法时更频繁地遇到一个问题：如果你重写了类的构造函数，你需要调用超类（你继承的类）的构造函数，否则可能会得到一个未正确初始化的对象。

考虑以下类，`Bird`：

```
class Bird:
def __init__(self):
self.hungry = True
def eat(self):
if self.hungry:
print('Aaaah ...')
self.hungry = False
else:
print('No, thanks!')
```

这个类定义了所有鸟类最基本的能力之一：进食。以下是如何使用它的示例：

```
>>> b = Bird()
>>> b.eat()
Aaaah ...
>>> b.eat()
No, thanks!
```

从这个例子中可以看出，一旦鸟儿吃过了，它就不再饿了。现在考虑子类 `SongBird`，它增加了唱歌到行为列表中。

```
class SongBird(Bird):
def __init__(self):
self.sound = 'Squawk!'
def sing(self):
print(self.sound)
```

`SongBird` 类与 `Bird` 类一样容易使用。

```
>>> sb = SongBird()
>>> sb.sing()
Squawk!
```

因为 `SongBird` 是 `Bird` 的子类，它继承了 `eat` 方法，但如果你尝试调用它，你会发现问题。

```
>>> sb.eat()
Traceback (most recent call last):
File "", line 1, in ?
File "birds.py", line 6, in eat
if self.hungry:
AttributeError: SongBird instance has no attribute 'hungry'
```

异常非常清楚地说明了问题所在：`SongBird` 没有名为 `hungry` 的属性。为什么会有呢？在 `SongBird` 中，构造函数被重写，新的构造函数没有包含任何处理 `hungry` 属性的初始化代码。为了纠正这种情况，`SongBird` 构造函数必须调用其超类 `Bird` 的构造函数，以确保进行基本的初始化。基本上有两种方法可以做到这一点：通过调用超类构造函数的无绑定版本或使用 `super` 函数。在下一两个部分中，我将解释这两种技术。

### 调用无绑定超类构造函数

本节中描述的方法可能主要是出于历史原因。在当前版本的 Python 中，使用 `super` 函数（如下一节所述）显然是更好的选择。然而，许多现有的代码使用本节中描述的方法，因此你需要了解它。此外，它非常有教育意义——这是一个很好的例子，说明了绑定方法和无绑定方法之间的区别。

现在，让我们开始吧。如果你觉得这个标题有点令人畏惧，请放松。调用超类的构造函数实际上非常简单（而且很有用）。我将首先给你解决上一节末尾提出的问题的解决方案。

```
class SongBird(Bird):
def __init__(self):
Bird.__init__(self)
self.sound = 'Squawk!'
def sing(self):
print(self.sound)
```

`SongBird` 类中只增加了一行代码，包含 `Bird.__init__(self)`。在我解释这到底是什么意思之前，让我先向你展示这确实有效。

```
>>> sb = SongBird()
>>> sb.sing()
Squawk!
>>> sb.eat()
Aaaah ...
>>> sb.eat()
No, thanks!
```

但为什么这会起作用呢？当你从一个实例检索方法时，方法的 `self` 参数会自动绑定到该实例（所谓的绑定方法）。你已经看到了几个例子。然而，如果你直接从类（如 `Bird.__init__`）检索方法，就没有实例可以绑定。因此，你可以自由地提供任何 `self`。这样的方法被称为无绑定，这也解释了本节的标题。

通过将当前实例作为 `self` 参数提供给无绑定方法，歌鸟从其超类构造函数（这意味着它设置了 `hungry` 属性）得到了全面的治疗。

### 使用 super 函数

`super` 函数使用当前类和实例作为其参数，你可以在返回的对象上调用任何方法，这些方法将从超类而不是当前类中检索。因此，在 `SongBird` 构造函数中，你可以使用 `super(SongBird, self)` 而不是 `Bird`。此外，`__init__` 方法可以以正常（绑定）的方式调用。`super` 函数可以——并且通常应该——不带任何参数调用，并且会像“魔法一样”完成其工作。

以下是对鸟类示例的更新版本：

```
class Bird:
def __init__(self):
self.hungry = True
def eat(self):
if self.hungry:
print('Aaaah ...')
self.hungry = False
else:
print('No, thanks!')
class SongBird(Bird):
def __init__(self):
super().__init__()
self.sound = 'Squawk!'
def sing(self):
print(self.sound)
```

这个新式版本的工作方式与旧式版本相同：

```
>>> sb = SongBird()
>>> sb.sing()
Squawk!
>>> sb.eat()
Aaaah ...
>>> sb.eat()
No, thanks!
```

`SUPER` 函数有什么特别之处？

在我看来，`super` 函数比直接在超类上调用无绑定方法更直观，但这不是它的唯一优点。实际上，`super` 函数非常聪明，所以即使你有多个超类，你只需要使用一次 `super`（前提是所有超类构造函数也使用 `super`）。此外，一些在使用旧式类时难以处理的情况（例如，当你的两个超类共享一个超类时）将由新式类和 `super` 自动处理。你不需要完全理解其内部工作原理，但你应该知道，在大多数情况下，它显然优于调用超类的无绑定构造函数（或其他方法）。

那么，`super` 真的返回了什么呢？通常，你不需要担心它，你只需假装它返回所需的超类即可。实际上，它返回一个 *super 对象*，该对象将为你处理方法解析。当你访问它的属性时，它将遍历所有你的超类（以及超超类等等），直到找到属性，或者引发 `AttributeError`。



## 项目访问

尽管 `__init__` 是你将遇到的最重要的特殊方法，但还有许多其他方法可供你实现许多酷炫的功能。本节中描述的一组有用的魔法方法允许你创建表现得像序列或映射的对象。

基本的序列和映射协议相当简单。然而，为了实现序列和映射的所有功能，有许多魔法方法需要实现。幸运的是，有一些捷径，但我稍后会提到。

注意

在 Python 中，"协议"这个词经常用来描述某种形式行为的规则。这与第 7 章中提到的 *接口* 概念有些相似。协议说明了你应该实现哪些方法以及这些方法应该做什么。由于 Python 中的多态是基于对象的（行为）而不是其 *血统*（例如，其类或超类等），这是一个重要的概念：在其他语言中可能需要对象属于某个类或实现某个接口，而 Python 通常只需要它遵循某些给定的协议。因此，要 *成为* 一个序列，你所要做的只是遵循序列协议。

### 基本的序列和映射协议

序列和映射基本上是 *项目* 的集合。为了实现它们的基本行为（协议），如果你的对象是不可变的，你需要两个魔法方法；如果是可变的，则需要四个。

*   `__len__(self)`: 此方法应返回集合中包含的项目数量。对于序列，这将是元素的数量。对于映射，这将是有键值对的数量。如果 `__len__` 返回零（并且你没有实现 `__nonzero__`，它覆盖了这种行为），则在布尔上下文中将对象视为 *false*（就像空列表、元组、字符串和字典一样）。

*   `__getitem__(self, key)`: 这应返回与给定键对应的值。对于序列，键应是从零到 *n-1* 的整数（或者，它可以是负数，如下文所述），其中 *n* 是序列的长度。对于映射，你可以有任意类型的键。

*   `__setitem__(self, key, value)`: 这应将 `value` 以与 `key` 关联的方式存储，以便以后可以通过 `__getitem__` 检索它。当然，你只为可变对象定义此方法。

*   `__delitem__(self, key)`: 当有人对一个对象的某个部分使用 `__del__` 语句时，将调用此方法，并应删除与 `key` 关联的元素。再次强调，只有可变对象（并且不是所有可变对象——只有那些你想允许删除项的对象）应该定义此方法。

对这些方法有一些额外的要求。

*   对于序列，如果键是负整数，则应从末尾开始计数。换句话说，将 `x[-n]` 视为 `x[len(x)-n]`。

*   如果键的类型不合适（例如，在序列上使用字符串键），可能会引发 `TypeError`。

*   如果序列的索引类型正确，但超出允许的范围，则应引发 `IndexError`。

有关更广泛的接口以及合适的抽象基类（`Sequence`），请参阅 `collections` 模块的文档。

让我们试试看——让我们看看我们是否可以创建一个无限序列。

```
def check_index(key):
"""
检查给定的键是否是一个可接受的索引？
为了可接受，键应该是一个非负整数。如果不是整数，将引发 TypeError；如果是负数，将引发 IndexError（因为序列是无限长的）。
"""
if not isinstance(key, int): raise TypeError
if key < 0: raise IndexError
class ArithmeticSequence:
def __init__(self, start=0, step=1):
"""
初始化算术序列。
start - 序列中的第一个值
step - 两个相邻值之间的差
changed - 用户修改过的值的字典
"""
self.start = start                        # 存储起始值
self.step = step                          # 存储步长值
self.changed = {}                         # 没有项目被修改
def __getitem__(self, key):
"""
从算术序列中获取一个项目。
"""
check_index(key)
try: return self.changed[key]             # 修改过？
except KeyError:                          # 否则 ...
return self.start + key * self.step   # ... 计算值
def __setitem__(self, key, value):
"""
在算术序列中更改一个项目。
"""
check_index(key)
self.changed[key] = value                 # 存储修改过的值
```

这实现了一个 *算术序列*——一个每个数都比前一个数大一个常数的数列。第一个值由构造函数参数 `start`（默认为零）给出，而值之间的步长由 `step`（默认为一）给出。你允许用户通过在名为 `changed` 的字典中保留对一般规则的例外来更改一些元素。如果元素没有被更改，它将计算为 `self.start + key * self.step`。

以下是如何使用此类的示例：

```
>>> s = ArithmeticSequence(1, 2)
>>> s[4]

>>> s[4] = 2
>>> s[4]

>>> s[5]

```

请注意，我想让它非法删除项目，这就是为什么我没有实现 `__delitem__`：

```
>>> del s[4]
Traceback (most recent call last):
File "", line 1, in ?
AttributeError: ArithmeticSequence 实例没有 '__delitem__' 属性
```

此外，该类没有 `__len__` 方法，因为它具有无限长度。

如果使用了非法类型的索引，将引发 `TypeError`，如果索引类型正确但超出范围（在这种情况下，是负数），将引发 `IndexError`。

```
>>> s["four"]
Traceback (most recent call last):
File "", line 1, in ?
File "arithseq.py", line 31, in __getitem__
check_index(key)
File "arithseq.py", line 10, in checkIndex
if not isinstance(key, int): raise TypeError
TypeError
>>> s[-42]
Traceback (most recent call last):
File "", line 1, in ?
File "arithseq.py", line 31, in __getitem__
check_index(key)
File "arithseq.py", line 11, in checkIndex
if key < 0: raise IndexError
IndexError
```

索引检查由我为此目的编写的实用函数 `check_index` 处理。



### 子类化 list、dict 和 str

虽然基本序列/映射协议的四种方法可以让你走得很远，但序列可能还有许多其他有用的魔法和普通方法，包括我在本章后面的“迭代器”部分中描述的 `__iter__` 方法。实现所有这些方法是一项大量工作，而且很难做对。如果你只想在操作中实现自定义行为，那么你需要重新实现所有其他操作，这显然是没有意义的。这只是程序员懒惰（也称为常识）。

那么你应该怎么做呢？魔法词是 *继承*。为什么要在可以继承的情况下重新实现所有这些呢？标准库在 `collections` 模块中提供了抽象和具体基类，但你也可以简单地从内置类型本身进行子类化。所以，如果你想实现一个与内置列表行为相似的序列类型，你只需简单地子类化 `list`。

让我们做一个简单的例子——一个带有访问计数器的列表。

```
class CounterList(list):
    def __init__(self, *args):
        super().__init__(*args)
        self.counter = 0
    def __getitem__(self, index):
        self.counter += 1
        return super(CounterList, self).__getitem__(index)
```

`CounterList` 类在很大程度上依赖于其子类超类（`list`）的行为。任何未被 `CounterList` 覆盖的方法（如 `append`、`extend`、`index` 等）都可以直接使用。在两个被覆盖的方法中，使用 `super` 调用超类版本的方法，仅添加初始化 `counter` 属性（在 `__init__` 中）和更新 `counter` 属性（在 `__getitem__` 中）的必要行为。

注意

覆盖 `__getitem__` 并非捕捉用户访问的万无一失的方法，因为还有其他访问列表内容的方法，例如通过 `pop` 方法。

以下是如何使用 `CounterList` 的一个示例：

```
>>> cl = CounterList(range(10))
>>> cl
[0, 1, 2, 3, 4, 5, 6, 7, 8, 9]
>>> cl.reverse()
>>> cl
[9, 8, 7, 6, 5, 4, 3, 2, 1, 0]
>>> del cl[3:6]
>>> cl
[9, 8, 7, 3, 2, 1, 0]
>>> cl.counter

>>> cl[4] + cl[2]

>>> cl.counter

```

正如你所见，`CounterList` 在大多数方面的工作方式与 `list` 相同。然而，它有一个 `counter` 属性（初始值为零），每次访问列表元素时都会递增。在执行 `cl[4] + cl[2]` 添加操作后，计数器已递增两次，变为 2。

## 更多魔法

存在许多特殊（魔法）名称，用于许多目的——我之前所展示的只是可能性的一个小尝。大多数可用的魔法方法都旨在进行相当高级的使用，所以在这里我不会详细介绍。然而，如果你感兴趣，你可以模拟数字、创建可以像函数一样调用的对象、影响对象比较的方式等等。有关可用哪些魔法方法的更多信息，请参阅 Python 参考手册中的“特殊方法名称”部分。

## 属性

在第 7 章，我提到了 *访问器方法*。访问器是具有 `getHeight` 和 `setHeight` 等名称的简单方法，用于检索或重新绑定某些属性（这些属性可能是类的私有属性——请参阅第 7 章中的“隐私重访”部分）。以这种方式封装状态变量（属性）可能很重要，因为当访问给定的属性时必须执行某些操作。例如，考虑以下 `Rectangle` 类：

```
class Rectangle:
    def __init__(self):
        self.width = 0
        self.height = 0
    def set_size(self, size):
        self.width, self.height = size
    def get_size(self):
        return self.width, self.height
```

以下是如何使用该类的示例：

```
>>> r = Rectangle()
>>> r.width = 10
>>> r.height = 5
>>> r.get_size()
(10, 5)
>>> r.set_size((150, 100))
>>> r.width

```

`get_size` 和 `set_size` 方法是虚构属性 `size` 的访问器——它只是由 `width` 和 `height` 组成的元组。（你可以随意将其替换为更令人兴奋的内容，例如矩形的面积或其对角线的长度。）这段代码本身并没有错误，但它是有缺陷的。使用这个类的程序员不需要担心它的实现（封装）。如果你有一天想更改实现，使 `size` 成为真正的属性，而 `width` 和 `height` 是动态计算的，你需要将它们包裹在访问器中，并且使用该类的任何程序也都需要重写。客户端代码（使用你的代码的代码）应该能够以相同的方式处理你所有的属性。

那么解决方案是什么？你应该将所有属性包裹在访问器中吗？当然，这是一个可能性。然而，如果你有很多简单的属性，这将是不切实际的（而且有点愚蠢），因为你需要编写许多访问器，它们除了检索或设置这些属性外，没有执行任何有用的操作。这闻起来像是 *复制粘贴* 编程，或 *cookiecutter code**，这显然是坏事（尽管在某些语言中对于这个特定问题相当常见）。幸运的是，Python 可以为你隐藏你的访问器，使所有属性看起来都一样。通过访问器定义的属性通常被称为 *属性*。

Python 实际上有两种创建属性的方法。我将重点介绍最新的一种，即 `property` 函数，它仅适用于新式类。然后我将简要介绍如何使用魔法方法实现属性。




### 属性函数

使用 `property` 函数非常简单。如果你已经像上一节那样编写了一个 `Rectangle` 类，你只需要添加一行代码。

```
class Rectangle:
def __init__ (self):
self.width = 0
self.height = 0
def set_size(self, size):
self.width, self.height = size
def get_size(self):
return self.width, self.height
size = property(get_size, set_size)
```

在这个新的 `Rectangle` 版本中，使用 `property` 函数创建了一个属性，并将访问器函数作为参数（首先是 *getter*，然后是 *setter*），然后将名称 `size` 绑定到这个属性上。之后，你不再需要担心实现细节，可以将 `width`、`height` 和 `size` 视为相同。

```
>>> r = Rectangle()
>>> r.width = 10
>>> r.height = 5
>>> r.size
(10, 5)
>>> r.size = 150, 100
>>> r.width

```

正如你所见，`size` 属性仍然受 `get_size` 和 `set_size` 中的计算影响，但它看起来就像一个普通的属性。

注意

如果你的属性表现异常，请确保你正在使用新式类（通过直接或间接地继承 `object`，或者直接设置元类）。如果不是，属性的 *getter* 部分仍然会工作，但 *setter* 可能不会（取决于你的 Python 版本）。这可能会有些令人困惑。

实际上，`property` 函数可以接受零、一、三或四个参数。如果没有参数调用，生成的属性既不可读也不可写。如果只提供一个参数（一个 getter 方法），则属性只可读。第三个（可选）参数是一个用于 *删除* 属性的方法（它不接受任何参数）。第四个（可选）参数是一个文档字符串。参数分别称为 `fget`、`fset`、`fdel` 和 `doc`——如果你想创建一个只可写且有文档字符串的属性，可以使用它们作为关键字参数。

尽管这一节很短（证明了 `property` 函数的简单性），但它非常重要。寓意是：在新式类中，你应该使用 `property` 而不是访问器。

但是它是如何工作的呢？

如果你对属性如何实现其魔法感到好奇，我会在这里给你一个解释。如果你不关心，可以直接跳到下一部分。

事实上，属性并不是一个真正的函数——它是一个具有一些魔法方法的类，这些方法完成了所有工作。相关的方法是 `__get__`、`__set__` 和 `__delete__`。这三个方法共同定义了所谓的描述符协议。实现这些方法之一的对象是一个描述符。描述符的特殊之处在于它们的访问方式。例如，当读取一个属性时（特别是，在实例中访问它，但属性是在类中定义的），如果属性绑定到一个实现了 `__get__` 的对象，那么对象不会被简单地返回；相反，会调用 `__get__` 方法，并返回结果值。这实际上是属性、绑定方法、静态和类方法（见下一节以获取更多信息）以及 `super` 的底层机制。

有关描述符的更多信息，请参阅描述符如何指南（[`https://docs.python.org/3/howto/descriptor.xhtml`](https://docs.python.org/3/howto/descriptor.xhtml)）。

### 静态方法和类方法

在讨论旧式属性实现方法之前，让我们稍微偏离一下，看看另外两个以类似方式实现的功能。静态方法和类方法是通过将方法包装在 `staticmethod` 和 `classmethod` 类的对象中创建的。静态方法没有 `self` 参数，可以直接在类本身上调用。类方法使用类似于 `self` 的参数，通常称为 `cls`。你也可以直接在类对象上调用类方法，此时 `cls` 参数自动绑定到类。以下是一个简单的例子：

```
class MyClass:
def smeth():
print('这是一个静态方法')
smeth = staticmethod(smeth)
def cmeth(cls):
print('这是一个类方法，属于', cls)
cmeth = classmethod(cmeth)
```

手动像这样包装和替换方法的技巧有点繁琐。在 Python 2.4 中，引入了一种新的语法来包装这样的方法，称为 *装饰器*。（实际上，它们可以用作任何可调用对象的包装器，并且可以用于方法和函数。）你通过在方法（或函数）上方列出装饰器（按逆序应用）来指定一个或多个装饰器，使用 `@` 操作符。

```
class MyClass:
@staticmethod
def smeth():
print('这是一个静态方法')
@classmethod
def cmeth(cls):
print('这是一个类方法，属于', cls)
```

一旦定义了这些方法，就可以这样使用它们（即，不实例化类）：

```
>>> MyClass.smeth()
这是一个静态方法
>>> MyClass.cmeth()
这是一个类方法，属于 MyClass
```

静态方法和类方法在 Python 中并不是历史性地很重要，主要是因为你可以始终使用函数或绑定方法来代替，而且在早期版本中支持并不真正存在。因此，尽管你可能没有在当前代码中看到它们被广泛使用，但它们确实有其用途（例如，如果听说过工厂函数），你可能还会想到一些新的用途。

注意

你实际上可以使用装饰器语法与属性一起使用。有关详细信息，请参阅 `property` 函数的文档。



### __getattr__、__setattr__ 及其朋友

可以在对象上拦截每个属性访问。例如，你可以使用这种方法来实现旧式类（其中`property`可能无法按预期工作）的属性。要在属性访问时执行代码，必须使用一些魔术方法。以下四个提供了你所需的所有功能（在旧式类中，你只使用最后三个）：

*   `__getattribute__(self, name)`: 当访问属性`name`时自动调用。（这仅在旧式类中正确工作。）

*   `__getattr__(self, name)`: 当访问属性`name`且对象没有此类属性时自动调用。

*   `__setattr__(self, name, value)`: 当尝试将属性`name`绑定到`value`时自动调用。

*   `__delattr__(self, name)`: 当尝试删除属性`name`时自动调用。

虽然使用起来稍微复杂一些（在某些方面效率较低），但这些魔术方法非常强大，因为你可以在这其中的一种方法中编写处理多个属性的代码。（如果你有选择，尽管如此，还是坚持使用`property`。）

再次以`Rectangle`为例，这次使用魔术方法：

```
class Rectangle:
def __init__ (self):
self.width = 0
self.height = 0
def __setattr__(self, name, value):
if name == 'size':
self.width, self.height = value
else:
self. __dict__[name] = value
def __getattr__(self, name):
if name == 'size':
return self.width, self.height
else:
raise AttributeError()
```

正如你所见，这个版本的类需要处理额外的管理细节。在考虑这个代码示例时，以下注意事项很重要：

*   `__setattr__`方法即使在问题属性不是`size`的情况下也会被调用。因此，该方法必须考虑两种情况：如果属性是`size`，则执行与之前相同的操作；否则，使用魔术属性`__dict__`。它包含一个包含所有实例属性的字典。它使用普通属性赋值而不是魔术属性`__dict__`来避免再次调用`__setattr__`（这会导致程序无限循环）。

*   `__getattr__`方法仅在找不到普通属性时调用，这意味着如果给定的名称不是`size`，则属性不存在，并且该方法引发`AttributeError`。这对于你想让类正确与内置函数（如`hasattr`和`getattr`）一起工作非常重要。如果名称是`size`，则使用之前实现中找到的表达式。

注意

与`__setattr__`相关的“无限循环”陷阱一样，与`__getattribute__`也有一个陷阱。因为`__getattribute__`拦截了所有属性访问（在新式类中），所以它也会拦截对`__dict__`的访问！在`__getattribute__`内部访问`self`属性的唯一安全方法是使用超类（使用`super`）的`__getattribute__`方法。

## 迭代器

在前面的章节中，我简要地提到了迭代器（和可迭代对象）。在本节中，我将详细介绍一些内容。我只介绍了一个魔术方法`__iter__`，它是迭代器协议的基础。

### 迭代器协议

*迭代*意味着重复做某事——你用循环做的事情。到目前为止，我仅在`for`循环中迭代过序列和字典，但事实是，你也可以迭代其他对象：实现了`__iter__`方法的对象。

`__iter__`方法返回一个迭代器，它是一个具有名为`__next__`的方法的对象，该方法不需要任何参数即可调用。当你调用`__next__`方法时，迭代器应该返回其“下一个值”。如果调用该方法且迭代器没有更多值可以返回，则应引发`StopIteration`异常。有一个内置的便利函数`next`，你可以使用它，其中`next(it)`相当于`it.__next__()`。

注意

Python 3 中迭代器协议略有变化。在旧协议中，迭代器对象应该有一个名为`next`的方法，而不是`__next__`。

这有什么意义？为什么不用列表呢？因为那可能是一种过度行为。如果你有一个可以逐个计算值的函数，你可能只需要逐个地而不是一次性地（例如，在列表中）需要它们。如果值的数量很大，列表可能会占用太多内存。但还有其他原因：使用迭代器更通用、更简单、更优雅。让我们看看一个例子，你无法使用列表完成它，仅仅是因为列表需要无限长度！

我们的“列表”是斐波那契数列。这些数的迭代器可以是以下内容：

```
class Fibs:
def __init__(self):
self.a = 0
self.b = 1
def __next__(self):
self.a, self.b = self.b, self.a + self.b
return self.a
def __iter__(self):
return self
```

请注意，迭代器实现了`__iter__`方法，实际上会返回迭代器本身。在许多情况下，你会将`__iter__`方法放在另一个对象中，你会在`for`循环中使用它。然后它会返回你的迭代器。建议迭代器除了实现自己的`__iter__`方法（返回`self`，就像我这里做的那样）外，还应该实现自己的`__iter__`方法，这样它们可以直接在`for`循环中使用。

注意

更正式地说，实现了`__iter__`方法的对象是*可迭代的*，实现`next`的对象是*迭代器*。

首先，创建一个`Fibs`对象。

```
>>> fibs = Fibs()
```

然后你可以用它在一个`for`循环中使用——例如，找到大于 1,000 的最小斐波那契数。

```
>>> for f in fibs:
...       if f > 1000:
...          print(f)
...          break
...
```

在这里，循环停止是因为我在循环内部发出了`break`命令；如果我没有这样做，`for`循环将永远不会结束。

提示

内置函数`iter`可以用来从一个可迭代对象获取迭代器。

```
>>> it = iter([1, 2, 3])
>>> next(it)

>>> next(it)

```

它也可以用来从一个函数或其他可调用对象创建一个可迭代对象（有关详细信息，请参阅库参考）。

### 从迭代器创建序列

除了*迭代*迭代器和可迭代对象（你通常这样做）之外，你还可以将它们转换为序列。在大多数可以使用序列的上下文中（除了索引或切片等操作），你可以使用迭代器（或可迭代对象）。一个有用的例子是使用`list`构造函数显式地将迭代器转换为列表。

```
>>> class TestIterator:
...      value = 0
...      def __next__(self):
...           self.value += 1
...           if self.value > 10: raise StopIteration
...           return self.value
...      def __iter__(self):
...           return self
...
>>> ti = TestIterator()
>>> list(ti)
[1, 2, 3, 4, 5, 6, 7, 8, 9, 10]
```

## 生成器

生成器（由于历史原因也称为*简单生成器*）是 Python 中相对较新的功能，并且（与迭代器一样）可能是多年来最强大的功能之一。然而，生成器概念相当高级，可能需要一段时间才能“点击”并了解它是如何工作的或它对你有什么用。请放心，虽然生成器可以帮助你编写真正优雅的代码，但你当然可以不使用生成器编写任何程序。

生成器是一种用正常函数语法定义的迭代器。生成器是如何工作的，最好的例子是示例。让我们首先看看如何创建和使用它们，然后一探究竟。




### 创建生成器

创建生成器很简单；它就像创建一个函数一样。我相信你现在可能已经开始厌倦那个古老的斐波那契数列了，所以让我来做点别的。我将创建一个函数，它可以平铺嵌套列表。参数是一个可能看起来像这样的列表：

```
>>> nested = [[1, 2], [3, 4], [5]]
```

换句话说，它是一个列表的列表。我的函数应该按顺序给我这些数字。这里有一个解决方案：

```
>>> def flatten(nested):
...      for sublist in nested:
...          for element in sublist:
...              yield element
```

这个函数的大部分内容都很简单。首先，它遍历提供的嵌套列表的所有子列表；然后按顺序遍历每个子列表的元素。如果最后一行是`print(element)`，例如，函数就很容易理解，对吧？

所以这里的新颖之处在于`yield`语句。任何包含`yield`语句的函数都被称为*生成器*。而且不仅仅是命名的问题；它的行为将与普通函数截然不同。区别在于，与使用`return`返回*一个*值不同，你可以一次产生*多个*值。每次产生一个值（使用`yield`），函数就会*冻结*；也就是说，它会在那个确切点停止执行，等待被重新唤醒。当它被唤醒时，它会从停止的地方继续执行。

我可以通过遍历生成器来使用所有这些值。

```
>>> nested = [[1, 2], [3, 4], [5]]
>>> for num in flatten(nested):
...       print(num)
...
```

或者

```
>>> list(flatten(nested))
[1, 2, 3, 4, 5]
```

LOOPY 生成器

在 Python 2.4 中，与列表推导式（见第 5 章）相关的一个概念被引入了：*生成器推导式*（或*生成器表达式*）。它的工作方式与列表推导式相同，只不过不会构造列表（并且“主体”不会立即被循环遍历）。相反，它会返回一个生成器，允许你逐步执行计算。

```
>>> g = ((i + 2) ** 2 for i in range(2, 27))
>>> next(g)
```

正如你所见，这与列表推导式在括号的使用上有所不同。在简单的情况下，我可能更愿意使用列表推导式。然而，如果你想“包装”一个可迭代对象（可能产生大量值），列表推导式会立即实例化一个列表，从而浪费迭代的优势。

一个巧妙的额外好处是，当直接在现有括号内使用生成器推导式时，例如在函数调用中，你不需要添加另一对括号。换句话说，你可以写出这样的漂亮代码：

```
sum(i ** 2 for i in range(10))
```

### 递归生成器

在前一节中设计的生成器只能处理嵌套两层深的列表，并且为了做到这一点，它使用了两个`for`循环。如果你有一组任意深度的嵌套列表呢？也许你使用它们来表示某种树结构，例如。（你也可以使用特定的树类来做这件事，但策略是相同的。）你需要为每一层嵌套使用一个`for`循环，但由于你不知道有多少层，你必须将你的解决方案变得更灵活。现在是时候转向递归的魔力了。

```
def flatten(nested):
try:
for sublist in nested:
for element in flatten(sublist):
yield element
except TypeError:
yield nested
```

当调用`flatten`时，你有两种可能性（处理递归时总是如此）：*基本情况*和*递归情况*。在基本情况中，函数被告知要平铺一个单个元素（例如，一个数字），在这种情况下，`for`循环会引发一个`TypeError`（因为你正在尝试遍历一个数字），生成器简单地产生该元素。

然而，如果你被告知要平铺一个列表（或任何可迭代对象），你需要做一些工作。你遍历所有子列表（其中一些可能实际上不是列表），并对它们调用`flatten`。然后使用另一个`for`循环产生平铺子列表的所有元素。这可能看起来有点神奇，但它确实有效。

```
>>> list(flatten([[[1], 2], 3, 4, [5, [6, 7]], 8]))
[1, 2, 3, 4, 5, 6, 7, 8]
```

然而，这里有一个问题。如果`nested`是一个字符串或类似字符串的对象，它是一个序列，不会引发`TypeError`，但你不想遍历它。

注意

在`flatten`函数中不遍历类似字符串对象有两个主要原因。首先，你希望将类似字符串对象视为原子值，而不是应该被平铺的序列。其次，遍历它们实际上会导致无限递归，因为字符串的第一个元素是长度为 1 的另一个字符串，而这个字符串的第一个元素又是它自己！

为了解决这个问题，你必须在生成器的开头添加一个测试。尝试将对象与字符串连接，并查看是否引发`TypeError`，这是检查对象是否类似字符串的最简单和最快的方法。^(³³) 这里是添加了测试的生成器：

```
def flatten(nested):
try:
