# 提示用户输入自定义信息（姓名、描述、性别、种族）

```python
name = input('你叫什么名字？ ')
desc = input('描述一下你自己： ')
gender = input('你的性别是？（男/女/不确定）： ')
race = input('你的种族是？ - (精灵/瓦肯人/格夫林/巨魔)： ')
```

188

Download at WoweBook.Com

第 9 章 ■ 类

```python
self.setName(name)
self.setDesc(desc)
self.setGender(gender)
self.setRace(race)
self.setMuscle()
self.setBrainz()
self.setSpeed()
self.setCharm()
self.setLife()
self.setMagic()
self.setProt()
self.setGold()
```

这看起来可能很复杂，但请考虑一下，我已经将旧的 `generate_rpc()` 函数的功能完全移到了 `Player` 类型中。现在，在主程序中只需两行代码就能生成新角色。

```python
player1 = Player()
player1.generate()
```

## 父类与子类——继承

简单来说，子类继承父类的特性。因此，类似地，你可能有一个类对象，它继承自其基类的属性。使用前面的例子，让我们看看这是如何实现的。

我需要创建一个 `Weapon` 类，并且转念一想，我可能还需要一个 `Armour` 类。还有一些 `Player` 可以与之交互但不属于 `Weapon` 或 `Armour` 类别的东西。我可以创建三个独立的类：`Weapon`、`Armour` 和通用 `Things`，但现在我想了想，`Weapons` 和 `Armour` 是 `Things` 的具体实例，所以我将创建一个名为 `Thing` 的基类。每个 `Thing` 需要三个基本属性：价格（`price`）、强度（`strength`）和速度（`speed`）。这些属性需要在创建对象时进行赋值（可能来自预定义值的表格）。现在我将给它们赋予默认值。

```python
>>> class Thing:
...     price = 0
...     strength = 0
...     speed = 0
...
>>> box = Thing()
>>> box.price
>>> box.lid
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
AttributeError: 'Thing' object has no attribute 'lid'
```

我创建了一个 `box`，它是 `Thing` 的一个实例。它有价格、强度和速度，但没有盖子。

现在我可以像这样创建一个 `Weapon` 的子类：

Download at WoweBook.Com

第 9 章 ■ 类

```python
>>> class Weapon(Thing):
...     print("武器已制造。")
...
武器已制造。
>>> axe = Weapon()
>>> axe.price
```

我可以费力地逐个为 `Weapon` 赋值。

```python
>>> axe.price = 75
>>> axe.strength = 60
>>> axe.speed = 50
```

但在实践中，我希望能够一次性完成所有赋值。

### 使用方法

实现这一点的方法是创建一个方法，该方法将这三个值作为参数，并为你将它们分配给正确的属性。这是一个封装的好例子。在原始版本中，这些值以元组的形式表达得相当隐晦，没有解释这些值的含义。一个合适的方法可以自动处理这个元组。

```python
>>> class Thing:
...     def setValues(self, price, strength, speed):
...         self.price = price
...         self.strength = strength
...         self.speed = speed
...     def printValues(self):
...         print("""价格: {0!s}
...         强度: {1!s}
...         速度: {2!s}
...         """.format(self.price, self.strength, self.speed))
...
>>> class Weapon(Thing):
...     print("新武器已制造")
...
新武器已制造
>>> axe = Weapon()
>>> axe.setValues(75, 60, 50)
>>> axe.printValues()
价格: 75
强度: 60
速度: 50
```

子类 `Weapon` 从超类 `Thing` 继承了其方法和属性。如果你希望你的 `Weapon` 类与普通的 `Thing` 行为不同，可以通过在 `Weapon` 类定义中重新定义方法来覆盖 `Thing` 的方法。

Download at WoweBook.Com

第 9 章 ■ 类

```python
>>> class Weapon(Thing):
...     def setValues(self, price, strength, speed):
...         self.price = price
...         self.strength = strength
...         self.damage = strength
...         self.speed = speed
...     def printValues(self):
...         print("""价格: {0!s}
...         伤害: {1!s}
...         速度: {2!s}
...         """.format(self.price, self.damage, self.speed))
...
>>> axe = Weapon()
>>> axe.setValues(75, 60, 50)
>>> axe.printValues()
价格: 75
伤害: 60
速度: 50
>>> box = Thing()
>>> box.setValues(0, 0, 0)
>>> box.printValues()
价格: 0
强度：0
速度：0
```

这是一个非常粗略的例子。其原理是所有事物（`Thing`）都拥有 `setValues()` 和 `printValues()` 方法。无论它是 `Thing` 的哪个子类，如果我们想知道某个 `Thing` 是否是一种武器，只需做一个简单的测试——它是否具有伤害（`damage`）属性？

```python
>>> box.damage
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
AttributeError: 'Thing' object has no attribute 'damage'
>>> axe.damage
```

显然，斧头（`axe`）可以用作武器，而盒子（`box`）则不能。这与字符串、列表和字典共享一些通用方法，但不共享其他方法的情况类似。例如，如果你想判断当前处理的是否是一个列表，可以尝试对其调用 `append()` 方法。我也可以用类似的方式对 `Player` 进行子类化，以支持不同的职业，例如战士、法师、牧师或兜帽客；它们可能共享一些方法，但在战斗方式和可使用的武器上有所不同。

## 自定义类

类还支持一些被称为*魔法*方法的特殊方法，这类似于你在本书中遇到的魔法变量。这些是预定义的名称，允许你覆盖自定义类型在 Python 各种标准代码结构中的行为。这些特殊方法使用的名称是编程语言的一部分，因此你不能使用任意名称。

下载于 WoweBook.Com

第 9 章 ■ 类

魔法方法很容易识别，其名称前后都有双下划线。每个魔法方法都有特定的用途，并且需要在对象的类定义中定义才能生效。例如，你可以使用数学运算符和比较运算符来操作你的类型，或者让它模仿整数或列表的行为。这是 Python 实现一种称为运算符**重载**的技术的方式，该技术在多态性中扮演着重要角色。

如果你想模拟内置类型的方法，那么这些方法对于被建模的对象来说必须是有意义的。例如，某些序列可能适合检索单个元素，但提取切片可能毫无意义。

### 构造函数

大多数类定义中第一个要使用的特殊方法是 `object.__init__(self[, ...])` 方法。该方法在对象创建后立即被调用。**构造函数**的一个特殊限制是：不能返回任何值；否则会导致 `TypeError`。构造函数的全部功能就是设置新对象，因此返回值无论如何都是没有意义的。我的基类 `Thing` 有一个名为 `setValues()` 的方法，它设置一系列内部属性并且不返回任何值。这个过程被称为**初始化**，并且可以很容易地转换为构造函数方法。

```python
class Thing:
    def __init__(self, price, strength, speed):
        self.price = price
        self.strength = strength
        self.speed = speed
```

现在，只需一条指令，传入三个必需的参数，就可以创建 `Thing` 类型的新对象。

```python
box = Thing(0, 0, 0)
```

这多酷啊？

现在，我希望我的 `Weapon` 子类的设置方式略有不同，因此我也需要为其创建一个 `__init__()` 方法。在前面的例子中，`Weapon` 有自己的 `setValues()` 方法，该方法覆盖了其父对象上设置的方法，但这涉及相当多的重复代码。如果我能调用超类 `Thing` 的 `__init__()` 方法，然后添加需要不同的一行代码，那会好得多。

```python
class Weapon(Thing):
    def __init__(self, price, strength, speed):
        Thing.__init__(self, price, strength, speed)
        self.damage = strength
```

注意，我需要将相同的参数传递给 `Thing.__init__()`。像这样直接引用带有双下划线的名称来调用特殊方法，被称为引用*未绑定*方法。

还有一种更推荐使用的替代方法 `super()`。`super()` 函数比调用未绑定方法更智能，并且在处理特殊情况（例如从多个超类继承）时通常能做出正确的处理。注意，`self` 不包含在传递给 `__init__()` 的参数中。

```python
class Weapon(Thing):
    def __init__(self, price, strength, speed):
        super().__init__(price, strength, speed)
        self.damage = strength
```

现在，我也可以用一条指令来创建武器了。

```python
axe = Weapon(75, 60, 50)
```

## 自定义输出

类似地，也可以自动化类的输出格式。`str(object)` 和 `print(object)` 函数都会查找一个名为 `object.__str__(self)` 的特殊方法，用于计算对象的*非正式*字符串表示。该方法必须返回一个字符串对象。`Thing.printValues(self)` 可以很容易地为此目的进行转换。

```python
def __str__(self):
    stats = """\tPrice\tDamage\tSpeed
    {price!s}\t{damage!s}\t{speed!s}\t""".format(**vars(self))
    return stats
```

我使用 `vars()` 函数将 `Thing` 对象的内部值字典发送给 `string.format()` 方法。

对象的*官方*字符串表示由 `object.__repr__(self)` 创建，该函数由内置的 `repr()` 函数调用。这应该看起来像一个有效的 Python 表达式，可以用来重新创建具有相同值的对象；如果不可能，则应返回一个包含某些有用值的字符串。无论哪种情况，返回值都必须是字符串对象。如果类没有提供 `__str__()` 方法，`__repr__()` 也可能用于*非正式*表示。

```python
def __repr__(self):
    stats = 'Weapon({price!s}, {strength!s}\
, {speed!s})'.format(**vars(self))
    return stats
```

一旦我很好地设置了 `Thing` 类，程序主体中的代码就变得非常简单。

我可以在创建库存字典的同时创建所需对象的实例。

```python
inventory = {"box":Thing(0, 1, 0),
             "axe":Weapon(75, 60, 50),
             "shield":Armour(60, 50, 23)}
```

然后，我只需几行代码就可以打印出整个库存。

```python
print("\n::Inventory::\n-------------")
for key, item in inventory.items():
    print(key, item, repr(item))
print()
```

这将给出格式良好的结果：

```
::Inventory::
-------------
box Price Str Speed
0 1 0 Thing(0, 1, 0)
shield Price Str Speed
60 50 23 Armour(60, 50, 23)
axe Price Damage Speed
75 60 50 Weapon(75, 60, 50)
```

现在我们进展神速！

## 模拟现有类型

Python 提供了大量其他魔法方法，允许你模拟现有类型。在 `rpcombat.py` 中，我最初将 `Player` 类型实现为字典；为了便于转换，我希望我的新 `Player` 类能够像字典一样通过索引符号引用其属性，这样我就不必为了让它与这个新类一起工作而重写整个程序。

为了模拟容器类型（如列表或字典），你需要包含某些可识别的方法，具体取决于你想要模拟该类型的程度。

> **提示** 如果你想创建一个与标准类型仅有细微差别的类型，最好对该类型进行子类化，并覆盖你需要以不同方式工作的方法。

为了实现基本的容器类行为，你需要包含两个特定的方法。

- `object.__len__(self)`：此方法应返回对象的长度，即对象中包含的项目数，表示为整数 >= 0。该整数由内置的 `len()` 函数返回。如果你没有定义 `__bool__()` 方法或 `__nonzero__()` 方法，则该对象在布尔上下文中将返回 `False`。
- `object.__getitem__(self, key)`：此方法应返回与给定键对应的值，如 `self[key]`。对于序列类型，接受的键应为整数和切片对象。对于映射，你可以使用任何类型的键。

> **注意** 负索引的特殊解释由 `__getitem__()` 方法决定。

我为我的 `Thing` 类型实现了这两个方法，因为我希望能够像使用字典一样访问元素。然而，我需要我的 `Thing` 是不可变的；一旦设置，值就不能更改。

我的 `Weapon` 和 `Armour` 类型也会继承此行为，但只需在父类（`Thing`）中指定一次。

```python
def __len__(self):
    return len(vars(self))

def __getitem__(self, key):
    names = vars(self)
    try:
        item = names[key]
    except:
        item = 0
    return item
```

如果我想创建一个可变类型，我需要再实现另外两个方法：

- `object.__setitem__(self, key, value)`：此方法允许对 `self[key]` 进行赋值，以便可以通过 `object.__getitem__()` 检索该值。
- `object.__delitem__(self, key)`：此方法允许删除 `self[key]`。当对对象的一部分使用 `del` 语句时，会调用此方法，并应删除与该键关联的元素。

显然，只有在适合允许使用索引表示法修改值的情况下，才需要包含这些方法。使用访问器方法——`get*()` 和 `set*()`——或使用 `properties()` 函数（稍后会讲到）可能更合适。

我的 `Player` 类型需要允许使用索引设置值，因此我像这样实现了 `__setitem__()`。

```python
def __setitem__(self, key, value):
    self.__dict__[key] = value
    return
```

对于旨在模拟容器的类型，还推荐使用一些额外的方法。映射和序列都应实现 `object.__iter__(self)` 方法，以允许对容器进行高效迭代。当容器需要迭代器时，会调用此方法。它应返回一个新的迭代器对象，该对象可以遍历容器中的所有对象。对于映射，它应遍历容器的键，并且还应作为方法 `keys()` 提供；对于序列，它应遍历值。

你还应该包含 `object.__reversed__(self)` 方法作为补充。内置函数 `reversed()` 会调用此方法来实现反向迭代。它应返回一个新的迭代器对象，该对象以相反顺序遍历容器中的所有对象。

成员资格测试运算符（`in` 和 `not in`）通常作为对序列的迭代来实现。然而，容器对象可以通过更高效的实现提供以下特殊方法，并且该方法不要求对象是序列。

`object.__contains__(self, item)` 方法被调用来实现成员资格测试运算符。如果 `item` 在 `self` 中，则应返回 `True`，否则返回 `False`。对于映射对象，它应考虑映射的键，而不是值或键-项对；对于序列，它应搜索值。

如果你想创建一个完全类似字典的对象，你还需要包含标准的映射方法：`keys()`、`values()`、`items()`、`get()`、`clear()`、`setdefault()`、`pop()`、`popitem()`、`copy()` 和 `update()`。这些方法的行为应与 Python 标准字典对象中包含的方法类似。可变序列应提供方法 `append()`、`count()`、`index()`、`extend()`、`insert()`、`pop()`、`remove()`、`reverse()` 和 `sort()`，就像 Python 的标准列表对象一样。

下载于 WoweBook.Com

## 第 9 章 ■ 类

最后，序列类型应通过定义方法 `__add__()`、`__radd__()`、`__iadd__()`、`__mul__()`、`__rmul__()` 和 `__imul__()` 来实现连接（使用加法运算符 `+`）和重复（使用乘法运算符 `*`）；它们不应定义其他数值运算符。我将在本章后面解释这些特殊的数值方法。

### 属性

有几种不同的方式来访问对象的属性；你已经看到使用了访问器方法 `get*()` 和 `set*()`。通常，你会希望确保在获取和设置值时执行额外的操作，例如验证，而不是分配和检索任意的原始数据。然而，使用此对象的代码不需要了解这些细节。这就是 `property([fget][, fset][, fdel][, doc])` 函数的用武之地。

> **注意** 实际上它不是一个函数，而是一个类，但现阶段我们不必纠结于此。

```python
class Player:
    def setName(self, name):
        self.__name = name.capitalize() # 前面双下划线

    def getName(self):
        return self.__name # 前面双下划线

    name = property(getName, setName)
```

这允许你像这样使用 `name` 属性：

```python
>>> player1 = Player()
>>> player1.name = 'inkon'
>>> player1.name
Inkon
```

`property()` 函数会自动包装属性访问，因此你可以确保每次都会执行额外的操作（本例中为大写）。`property` 函数接受四个可选参数。你可以不包含任何参数，这将使该属性不可访问。如果你希望该属性是只读的，只需使用一个参数——get 方法。如果你想要读/写访问权限，则必须定义两个参数——get 和 set。第三个参数用于删除该属性，第四个参数（也是可选的）用于为属性提供文档字符串。如果你希望例如在只读属性中包含文档字符串，你可以将这些作为关键字参数提供。

下载于 WoweBook.Com

### 自定义属性访问

有时可能不适合使用属性（例如，如果你使用的是旧式类）。在这种情况下，可以定义以下方法来定制属性访问的含义：

- `object.__getattr__(self, name)`：当属性查找在通常位置未找到该属性时调用此方法，其中 `name` 是属性名称。此方法应返回（计算出的）属性值或引发 `AttributeError` 异常。
- `object.__getattribute__(self, name)`：当访问属性 `name` 时自动调用此方法。它不适用于较旧版本的 Python。
- `object.__setattr__(self, name, value)`：当尝试进行属性赋值时调用此方法，其中 `name` 是属性名称，`value` 是要赋给它的值。
- `object.__delattr__(self, name)`：当尝试删除属性 `name` 时调用此方法。

### 模拟数值类型

可以定义表 9-2 中列出的方法来模拟数值对象。我在这里只给你一个简要的概述，因为一次性吸收大量信息。还有更多可用的方法，但这足以让你入门。对于特定类型的数值不支持的操作，相应的方法应保持未定义。

**表 9-2.** 重载富比较运算符

| 魔术方法 | 操作 |
| :--- | :--- |
| `object.__lt__(self, other)` | `self < other` |
| `object.__le__(self, other)` | `self <= other` |
| `object.__eq__(self, other)` | `self == other` |
| `object.__ne__(self, other)` | `self != other` |
| `object.__gt__(self, other)` | `self > other` |
| `object.__ge__(self, other)` | `self >= other` |

这些被称为*富比较*方法，并且对于比较运算符，它们优先于 `__cmp__()` 被调用。如果富比较方法未实现对给定参数对的操作，它可以返回单例 `NotImplemented`。按照惯例，成功比较返回 `False` 和 `True`。然而，这些方法可以返回任何值，因此如果比较运算符在布尔上下文中使用（例如，在 `if` 语句的条件中），Python 将对该值调用 `bool()` 以确定结果是真还是假。

下载于 WoweBook.Com

> **注意** 比较运算符之间不存在隐含关系。`x==y` 为真并不意味着 `x!=y` 为假。因此，你需要定义所有这些方法，以确保所有形式的比较都能正确工作。

- `object.__cmp__(self, other)`：如果未定义富比较，则比较操作会调用此方法。如果 `self < other`，应返回负整数；如果 `self == other`，返回零；如果 `self > other`，返回正整数。
- `object.__bool__(self)`：此方法用于实现真值测试和内置操作 `bool()`；应返回 `False` 或 `True`。当未定义此方法时，如果定义了 `__len__()`，则会调用它，且当长度不为零时返回 `True`。如果一个类既未定义 `__len__()` 也未定义 `__bool__()`，则其所有实例都被视为真。

表 9-3 展示了实现数值运算符的方法。

**表 9-3.** 实现数值运算符的方法

| 魔术方法 | 操作 |
| :--- | :--- |
| `object.__add__(self, other)` | `self + other` |
| `object.__sub__(self, other)` | `self - other` |
| `object.__mul__(self, other)` | `self * other` |
| `object.__div__(self, other)` | `self / other` |
| `object.__floordiv__(self, other)` | `self // other` |
| `object.__mod__(self, other)` | `self % other` |
| `object.__divmod__(self, other)` | `divmod(self, other)` |
| `object.__pow__(self, other[, modulo])` | `self ** other` 或 `pow(self, other[, modulo])` |
| `object.__lshift__(self, other)` | `self << other` |
| `object.__rshift__(self, other)` | `self >> other` |
| `object.__and__(self, other)` | `self & other` |
| `object.__xor__(self, other)` | `self ^ other` |
| `object.__or__(self, other)` | `self \| other` |

下载于 WoweBook.Com

如果这些方法中的某一个不支持所提供的参数操作，则应返回 `NotImplemented`。

表 9-4 展示了重载复合赋值数值运算符的方法。

**表 9-4.** 重载复合赋值数值运算符

| 魔术方法 | 操作 |
| :--- | :--- |
| `object.__iadd__(self, other)` | `self += other` |
| `object.__isub__(self, other)` | `self -= other` |
| `object.__imul__(self, other)` | `self *= other` |
| `object.__idiv__(self, other)` | `self /= other` |
| `object.__itruediv__(self, other)` | `self /= other` |
| `object.__ifloordiv__(self, other)` | `self //= other` |
| `object.__imod__(self, other)` | `self %= other` |
| `object.__ipow__(self, other[, modulo])` | `self **= other` |

`object.__ilshift__(self, other)`

`self <<= other`

`object.__irshift__(self, other)`

`self >>= other`

`object.__iand__(self, other)`

`self &= other`

`object.__ixor__(self, other)`

`self ^= other`

`object.__ior__(self, other)`

`self |= other`

这些方法应尝试就地执行操作（修改 `self`）并返回结果（结果可以是 `self`，但不一定必须是）。如果未定义特定方法，则复合赋值操作会回退到普通方法。表 9-5 展示了重载某些内置函数的方法。

下载于 WoweBook.Com

第 9 章 ■ 类

### 表 9-5. 重载某些内置函数

| 魔术方法 | 操作 | 应用 |
| :--- | :--- | :--- |
| `object.__neg__(self)` | `-self` | |
| `object.__pos__(self)` | `+self` | |
| `object.__abs__(self)` | `abs(self)` | |
| `object.__invert__(self)` | `~self` | |
| `object.__complex__(self)` | `complex(self)` | |
| `object.__int__(self)` | `int(self)` | |
| `object.__float__(self)` | `float(self)` | |
| `object.__index__(self)` | `operator.index()` 必须返回一个整数。 | |

当我开始审视我的小型角色扮演游戏代码，看看还有什么需要抽象化时，我注意到了一些有趣的异常现象。我不得不在类定义之后才设置库存字典，因为它包含了其中一些类的对象。我突然想到，商店也可以是一种对象，是玩家可以身处其中而非捡起使用的东西。顺着这个思路推到逻辑极致，我认为我所有的自定义对象都可以通过共享一些属性而受益，于是我开始设计“一个统领所有类的类”。我将这个类命名为 `GameObject`，并用它来设置游戏对象可能需要的所有属性。接着，我将 `GameObject` 子类化为 `Player`、`Thing` 和 `Location` 类型。之前位于函数中的大部分代码都被移走了。例如，`generate_rpc()` 被移入 `Player.__init__()`，这样我既可以从头生成一个 `Player`，也可以通过提供一个包含合适值的字典作为参数来加载已存储的详细信息。旧的 `buy_equipment()` 函数大部分被移入 `Player` 对象，成为 `Player.buy(item)`，部分功能则移入 `Shop` 对象。类似地，`calc_velocity()` 变成了 `Player.strike(target)`。这个最终的抽象阶段尽可能多地将操作移入自包含的对象中。当某个结果是两个对象交互的结果时，你必须决定哪个对象运行代码，哪个对象是执行者，哪个是接收者。如果你设计得当，事件的流程可能会很明显。在这个例子中，`Player` 必须能够购买，但 `Shop` 也必须愿意出售。

突然间，程序的整个动态发生了变化。如果你研究一下清单 9-2，就会发现页面上的代码仅仅是在设置大量对象并为它们做好准备。游戏本身直到倒数第四行才开始。

我将 `Thing` 对象标准化，使其与 `GameObject` 上使用的名称保持一致。现在，`Thing`、`Weapon` 和 `Armour` 之间的唯一区别在于它们在技术上属于不同类型——我利用这一特性，通过内置的 `issubclass()` 函数来过滤库存列表。

接下来，我填充了 `Location` 对象的细节。一个游戏地点实际上只需要一个名称、一个描述，以及一个重要的库存，我用它来表示该地点的物理内容。为了能够对新对象使用 `in` 运算符，我定义了 `Location.__contains__(item)`，使其在 `Location.inventory` 中查找匹配项；该库存将在所有意图和目的上被视为对象的内容。它还有一个额外的属性——`Location.commands`，这是一个将命令词映射到可执行字符串的字典。我还包含了一个从存储值中检索 `Location` 的机制，以备将来需要。

我决定，游戏中的大部分指令都应当与地点（`Location`）相关联。为此，我为 `Location` 类型定义了几个方法。首先，玩家必须能够进入某个对象，因此 `Location.enter(player)` 将玩家添加到 `Location.inventory` 中，并启动一个迷你命令行。该命令行由 `Location.interpret(command, player)` 处理，它会在 `Location.commands` 中查找相关指令，用任何附加参数进行格式化，然后将整个内容发送给 `exec()` 执行。（关于 `try: ... except:` 语句的包装将在第 10 章中介绍。）由此可知，所有战斗指令也应放在 `Location` 中，因此我将主体中的大部分战斗部分移到了 `Location.combat()`（控制主循环）和 `Location.resolve_conflict(attacker, target)`（处理单个回合）中。`calc_damage()` 函数变成了 `Location.damage(attacker, target, velocity)`。使用属性（properties）大大简化了物品访问，之前版本中的 `players[target]['Name']` 在此版本中变成了 `target.life`。最后，`Location.exit(player)` 将玩家从 `Location.inventory` 中移除。

我创建了一个名为 `Shop` 的子类，用于实现一些不同的游戏指令，并提供带有价格的物品列表。在大多数细节上，商店与其他 `Location` 并无二致，唯一的区别在于可以进行交易（而无法进行战斗）。

现在，程序只有七个全局函数，其中一些还可以进一步抽象。我添加了 `trace(text)` 函数作为 `print()` 函数的包装，以便在 `trace_on` 设置为 `True` 时提供详细的调试输出。

程序的主体现在被包裹在 `if __name__ == '__main__':` 条件中，以防止在将 `rpcombat` 作为模块导入时执行主体。主体仅处理事件概览。首先，提示用户输入玩家数量，然后通过创建两个 `Location` 对象 `arena` 和 `shop` 来设置地点，并为它们填充数值。接着生成角色扮演角色，最后游戏以 `arena.enter(players[0])` 开始。此时，所有加载到内存中的代码开始生效，由于不再受脚本中语句顺序的限制，游戏的动作可以按任意顺序进行（至少理论上如此）。现在的限制仅仅是游戏 `Location` 的迷你命令行所识别的指令。

### 清单 9-2. rpcombat-0.6.py

```python
#! /usr/bin/env python
```