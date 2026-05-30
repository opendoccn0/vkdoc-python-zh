# 3. 类：如何为世界建模

“像对象一样思考。当然，这句话的真正含义是与典型的软件开发方法对比而得出的：像计算机一样思考。”

David West

在设计编程语言时，一个重要目标是能够以尽可能接近现实世界解决方案描述的方式来编写程序。面向对象编程或范式试图通过允许在程序文本中创建与现实世界中存在的对象相关的对象来实现这一目标。这些对象可以是根据图 3-1a 表示程序中实际、现有产品的对象，也可以是更抽象的技术对象，例如根据图 3-1b 表示计算机中文件的对象。在本章中，你将理解对象和类是什么，以及你能用它们做什么。

![](img/527668_1_En_3_Fig1_HTML.png)

不同对象的集合。所有对象都表示为方框，其下方列出了内容。产品对象下的对象是产品 1、2 和 3。文件对象下的对象是程序、文档、描述和文档。

图 3-1a 和 3-1b

## 对象

对象拥有实例变量和方法。实例变量是绑定到对象的变量名。方法则是描述对象特征行为的函数。沿用之前的例子，`Product` 对象的实例变量可以是代码、名称、价格和旧价格，以及对象的行为，例如，产品可以打折。

注意

在 Python 语言的文档中，经常使用术语*属性*，指的是点号后的名称。对象的属性既包括其实例变量，也包括其方法。类似地，模块的属性是在该模块中定义的变量名、函数和类。除了术语*实例变量*，*数据属性*这个名称也经常被使用。

## 什么是类？

类描述了相似对象的通用蓝图。在 Python 语言中，这些类就是对象的类型。例如，在一个订单管理程序中，如果产品要用对象来表示，就必须定义一个 `Product` 类。这个类的定义描述了新对象的实例变量是如何形成的，并且读取或写入这些实例变量的方法也在此定义。

在开发过程中确定类至关重要：如果一个类的职责清晰，即它要模拟现实的哪些方面，那么程序将更容易理解。指定类的职责只能在文档中以非正式的方式表示，但正是这个决策的后果决定了类中会出现什么样的实例变量和方法。例如，如果程序管理的是化学品，并且除了名称之外，还需要将材料的危险等级或存储要求表示为产品的实例变量，那么产品类将会大不相同。参见图 3-2。

![](img/527668_1_En_3_Fig2_HTML.png)

不同产品对象及对应类的示意图。图中展示了产品 1、2 和 3，每个产品的内容如下所列。这三个不同的产品各自通过“实例 of”命令连接到一个公共产品。公共产品列也有其内容如下所列。

图 3-2

产品对象和类

## 创建对象

在迄今为止引用的示例中，特定类的对象是通过将其定义为表达式的值或结果来创建的。对象也可以从类中显式创建。对象的形成被称为*实例化*，因为它就像是从一个抽象概念/类别/泛化中创建一个实际的表示/实例。当要从一个类生成对象时，需要在类名后面加上括号，就像调用函数一样。根据类的不同，可以指定参数，这些参数通常会影响生成对象的实例变量的值。

例如，当实例化 `int` 类时，会形成一个值为 0 的 `int` 类型对象。在实例化 `int` 类型时，可以传入一个字符串作为参数——如果该字符串包含数字，则会得到一个具有相同值的整数。清单 3-1 展示了这些示例。

```
INTEGER_NUMBER_0 = int()
INTEGER_NUMBER_5 = int('5')
清单 3-1
从整数类型实例化对象
```

## 使用实例变量和方法

在前面已经讨论过的类型中，复数具有 `real` 和 `imag` 实例变量。例如，复数的一个重要方法是 `conjugate()`。图 3-3 展示了整个类。

![](img/527668_1_En_3_Fig3_HTML.png)

复数类的内容。所列出的内容包括 imag float、real float 和 conjugate complex。

图 3-3

复数类

实例变量可以通过以下方式引用：在引用复数的变量名后面加上一个点，然后给出实例变量的名称（如清单 3-2 中所示的 `x.real` 和 `x.imag`）。

```
I = complex(0, 1) # 0+1j
real_part = I.real
imaginary_part = I.imag
清单 3-2
使用复数类
```

对于方法，在点和方法名之后会跟着一对括号。这些括号可以为空（如函数所示），也可以在括号中包含参数。

```
conjugate_value = I.conjugate()
```

## 定义类

你之前已经看到了如何使用类构造。让我们看一个如何定义自己类的示例。图 3-4 中所示的产品类在清单 3-3 中定义。该类的实例化在清单 3-4 中演示。

![](img/527668_1_En_3_Fig4_HTML.png)

产品类的内容如下所列。内容包括 code、name、old price、price，以及一个关联 code、name、price 和 amount 的命令。

图 3-4

产品类

类的定义以关键字 `class` 和冒号开头，后面跟着包含类元素定义的代码块。该类通常有一个名为 `__init__()` 的初始化方法，用于设置实例的默认状态（这类似于其他编程语言中构造函数的概念）。类的定义包含一个 `discount()` 方法，该方法在应用折扣时修改 `Product` 类型对象的 `price` 实例变量。

类中定义的第一个参数总是指向对象本身，通常称为 `self`。要从类的方法中访问或修改对象的实例变量，必须使用 `self` 参数。在清单 3-3 中，第 3 行到第 6 行展示了 `Product` 对象的实例变量定义。在第 9 行，`price` 实例变量的值被赋给了 `old_price` 实例变量。在第 10 行，`new_price` 变量将接收计算后价格的值。`new_price` 变量只是一个“普通”的方法变量，它不会以任何形式赋值给对象。最后一行将这个方法变量的值赋给了 `price` 实例变量。对象的方法可以像引用实例变量一样被调用：可以从同一类的另一个方法中调用 `reduce_price` 方法，例如 `self.reduce_price(0)`。

```
class Product:
    def __init__(self, code, name, price):
        self.code = code
        self.name = name
        self.price = price
        self.old_price = price
    def reduce_price(self, percent):
        self.old_price = self.price
        new_price = self.price * (1 - percent/100)
        self.price = round(new_price)
清单 3-3
Product 类的定义
```

初始化方法通过为其赋初始值来定义新形成对象的实例变量。该方法的参数将是类名后面括号中指定的值，如清单 3-4 所示。

```
k01 = Product('K01', 'cube', 1000)
清单 3-4
从 Product 类实例化
```

你可以在清单 3-5 的第一行看到如何定义一个新的 `c02` 对象。第二行打印了之前定义的 `c01` 对象以及新定义的 `c02` 对象的价格和名称。第三行更改了 `c01` 对象的价格，第四行更改了 `c02` 的名称。最后一行打印了两个对象的名称和值。这个例子很好地说明了，尽管两个对象的实例变量都在同一个类定义中描述，但它们的值是特定于对象的，并且可以独立更改。

```
k02 = Product('K02', 'small cube', 500)
print(k01.name, k01.price, k02.name, k02.price)
k01.price = 1100
k02.name = 'mid cube'
print(k01.name, k01.price, k02.name, k02.price)
清单 3-5
实例变量使用示例
```

在清单 3-6 的第 1 行，也打印了对象的名称和值。实现折扣的方法在第 2 行被调用。这只会更改 `c01` 的实例变量，根据最后一行 print 语句的结果可以验证这一点。

```
print(k01.name, k01.price, k02.name, k02.price)
k01.reduce_price(30)
print(k01.name, k01.price, k02.name, k02.price)
代码清单 3-6
方法使用示例
```

还有一种极端情况：一个类只包含实例变量。这种情况的一个典型例子是图 3-5 中所示的 `Address` 类，因为它只包含实例变量：国家、邮政编码、城市和地址。代码清单 3-7 展示了该类的定义。

![](img/527668_1_En_3_Fig5_HTML.png)

地址类的内容被列出。它由地址、城市、国家和邮政编码组成。

图 3-5

地址类

```
class Address:
def __init__(self, country, zip_code, city, address):
self.country = country
self.zip_code = zip_code
self.city = city
self.address = address
代码清单 3-7
地址类
```

对象具有唯一的标识符，该标识符在创建后不会改变。可以通过 `id()` 函数查询此标识符，其返回结果为整数。如果两个对象的标识符相等，则它们是同一个对象。可以通过 `dir()` 函数查询对象的方法和实例变量。代码清单 3-8 展示了上述两个函数的调用及其结果的输出。

```
product = Product('K01', 'cube', 1000)
print(id(product), dir(product))
代码清单 3-8
打印对象的标识符和属性
```

## 类之间的关系

图 3-6 中的示例展示了一个场景：客户有一个账单地址和一个送货地址。这两个地址的类型（即它们的类）都是 `Address`。

![](img/527668_1_En_3_Fig6_HTML.png)

客户类的内容被列出。它由两个组件组成：客户和地址。客户组件包括电子邮件、姓名和电话。它通过两个箭头（分别表示发票地址和送货地址）连接到地址组件。地址组件的内容包括地址、城市、国家和邮政编码。

图 3-6

客户类

`Address` 类的定义已在代码清单 3-7 中展示。从代码清单 3-9 中 `Customer` 类的定义可以看出，对地址的引用是通过简单的实例变量实现的。

```
class Customer:
def __init__(self, name, email, phone,
shipping_address,
billing_address=None):
self.name = name
self.email = email
self.phone = phone
self.shipping_address = shipping_address
self.billing_address = billing_address
代码清单 3-9
客户类
```

现在，我们希望用类来对企业系统中的订单进行建模，如图 3-7 所示。

![](img/527668_1_En_3_Fig7_HTML.png)

订单及相关类的关联和内容。它由四个组件组成：订单、产品、客户和地址。订单组件通过产品连接到产品组件，也通过客户连接到客户组件。客户组件通过送货地址和发票地址连接到地址。

图 3-7

订单及相关类

为简单起见，我们假设单个订单中只订购一种产品，数量不限。代码清单 3-10 展示了订单类的定义。其他类的定义已在之前的示例中给出。

```
class Order:
def __init__(self, product, quantity, customer):
self.product = product
self.quantity = quantity
self.customer = customer
self.state = 'CREATED'
def close(self):
self.state = 'READYTOPOST'
def post(self):
self.state = 'SENT'
代码清单 3-10
订单类
```

代码清单 3-11 展示了如何使用这些类。

```
address = Address(1020, 'Budapest', '1 Wombat Street', "HUNGARY")
customer = Customer("Alice", "alice@wombatcorp.nowehere", "0123456789", address)
product = Product('C01', 'Chocolate', 1000)
order = Order(product, 2, customer)
print(order.state)
order.post()
print(order.state)
order.close()
print(order.state)
代码清单 3-11
类模型的使用
```

首先，从代码清单 3-7 中定义的 `Address` 类实例化一个对象。然后，从代码清单 3-9 中定义的 `Customer` 类实例化一个对象，该对象引用了 `address` 对象。在第 3 行，实例化了一个 `Product` 类。最后，从代码清单 3-3 中定义的 `Order` 类实例化一个对象，该对象引用了 `customer` 和 `product` 对象。在第 5、7 和 9 行，打印了 `order` 的 `state` 实例变量。在第 6 行和第 8 行，分别调用了 `order` 对象的 `post` 和 `close` 方法，以实现状态之间的转换。

## 属性

在查询实例变量值或赋值时，可能需要在操作发生前由对象执行一些操作。在这些情况下，可以定义所谓的属性。

属性可以像对象的实例变量一样返回值，但后台会调用一个方法，属性的值将是该方法的输出。这在两种典型情况下很有用：1）我们不想存储该值，因为它可以根据其他实例变量的值计算得出；2）实例变量引用了一个可被修改的对象，而我们不希望它发生变化，因此会返回一个副本。清单 3-12 展示了表示完整地址的 `full_address` 属性是如何根据对象的其他实例变量计算得出的。属性的名称与计算该属性的方法名称相同，并且在方法定义前放置了一个 `@property` 装饰器。当需要给对象的这个属性赋值时，将会发生错误。

```
class Address:
def __init__(self, zip_code, city, address, country):
self._zip_code = zip_code
self.city = city
self.address = address
self.country = country
@property
def full_address(self):
return (f'{self.zip_code} {self.city}, '
+ f'{self.address}, {self.country}')
清单 3-12
只读属性
```

为了定义可写属性，除了执行读取操作的方法外，还需要定义另一个同名方法，其装饰器为该方法的名称，并通过点号与 `setter` 名称分隔。如清单 3-13 所示，其中邮政编码从字符串转换为数字，反之亦然。可写属性使您能够检查传入值的类型，例如。当要删除实例变量时，需要第三个函数，其名称与已定义的方法名称相同；其装饰器也以相同的名称开头，并在点号后以 `deleter` 结尾。

```
class Address:
def __init__(self, zip_code, city, address, country):
self._zip_code = zip_code
self.city = city
self.address = address
self.country = country
@property
def full_address(self):
return (f'{self._zip_code} {self.city}, '
+ f'{self.address}, {self.country}')
@property
def zip_code(self):
return str(self._zip_code)
@zip_code.setter
def zip_code(self, zip_code):
self._zip_code = int(zip_code)
清单 3-13
可读/可写属性
```

清单 3-14 展示了如何使用属性。它们像实例变量一样被访问和修改。实际上，会调用带有 `property` 装饰器的方法来获取值。调用带有 `zip_code.setter` 装饰器的方法来设置 `zip_code` 属性的值，并将实际值赋给 `_zip_code` 实例变量。

```
address = Address(1020, 'Budapest', '1 Wombat Street', "HUNGARY")
print(address.full_address)
print(address.zip_code)
address.zip_code='1011'
print(address.zip_code)
清单 3-14
获取和设置属性
```

## 继承

继承主要用于重用已编写的代码。如果一个新类与现有类仅因额外的实例变量和方法而不同，则无需再次定义重复的部分；相反，可以引用现有的类。在这种情况下，现有类将被称为*基类*（或超类），而新指定的类将被称为*派生类*（或子类）。这种连接的本质是继承，可以说基类是派生类的泛化。反之则是特化。

如图 3-8 所示，以及之前在清单 3-13 中演示的那样，`Product` 类被扩展以存储产品的数量。

![](img/527668_1_En_3_Fig8_HTML.png)

不同组件及类之间的继承方向。继承从可量化产品类指向产品类。可量化产品类的内容是数量和单位。产品类的内容是代码、名称、原价和价格。

图 3-8

类之间的继承

原始的 `Product` 类在清单 3-3 中定义。派生类通过在 `class` 关键字和类名之后的括号中指定基类的名称来定义。当未指定基类时，`object` 类将成为所定义类的基类。`object` 类实现了默认功能，并且它是所有类的直接或间接基类。可以通过 `super()` 函数访问基类。在清单 3-15 所示的示例中，使用此函数来调用基类的初始化方法。

```
class QuantifiableProduct(Product):
def __init__(self, code, name, price,
quantity, unit):
super().__init__(code, name, price)
self.quantity = quantity
self.unit = unit
清单 3-15
带数量的产品类
```

在定义继承时，派生类在概念上也应该是基类的特化。测试这一点的最简单方法是确定派生类在基类出现的任何地方是否具有相似的行为。这种行为必须是可传递的；也就是说，它应该可以替换到基类的基类的位置。清单 3-16 中显示的两个函数支持这一原则。`isinstance()` 函数调用有助于判断一个对象是否是特定类或其任何派生类的实例。而 `issubclass()` 函数调用有助于判断另一个类是否是特定类的派生类。在清单 3-16 中，所有查询的特性都为真。

```
m = QuantifiableProduct('C01', 'Chocolate', 1000, 500, 'g')
print('m 是 QuantifiableProduct 类的实例：',
isinstance(m, QuantifiableProduct))
print('m 是 Product 类的实例：',
isinstance(m, Product))
print('QuantifiableProduct 是 Product 类的子类：',
issubclass(QuantifiableProduct, Product))
清单 3-16
isinstance/issubclass 函数
```

在 Python 语言中，类的概念可替换性是基于对协议（所需方法和属性的隐式列表）的符合性来决定的，而不仅仅是基于基类（鸭子类型）。如果一个类拥有协议所需的方法，那么它就足以被替换。这些协议类型也可以集成到类型系统中。

Python 语言支持多重继承。可以指定多个基类，用逗号分隔。由于基类的顺序是动态确定的，因此在指定此列表时会考虑基类的指定顺序。此列表存储在类的 `__mro__` 实例变量中，基于此，`super()` 函数将知道在特定情况下特定对象类的基类是什么。

## 嵌套类

与函数类似，类的定义也可以出现在其他类内部。这些嵌套类（有时称为*内部类*）通常用于存储包含类的某些内部数据，如清单 3-17 所示。

```
class Order:
class Item:
def __init__(self, product, quantity):
self.product = product
self.quantity = quantity
def __init__(self, product,
quantity, customer):
self.item = self.Item(product, quantity)
self.customer = customer
self.state = 'CREATED'
def close(self):
self.state = 'CLOSED'
def post(self):
self.state = 'SENT'
清单 3-17
嵌套类
```

嵌入类也可以从外部实例化，如清单 3-18 所示。此清单中使用的 `Product` 类已在清单 3-3 中定义。

```
product = Product('C01', 'Chocolate', 1000)
item = Order.Item(product, 2)
print(item.product, item.quantity)
清单 3-18
实例化嵌入类
```

注意

在 Python 语言中，类也是对象，它们是 `type` 类的实例。能够创建其他类的类称为*元类*。元类是 `type` 的派生类，而不是 `object` 的派生类。

## 特殊方法

你之前看到，当使用 `print()` 函数指定数字或布尔值时，该值会以某种方式变成字符串。到目前为止，当我们定义一个对象时，它在屏幕上打印为包含类名和标识符的字符串，但不包含其实例变量。你将看到如何让自己的对象能够返回信息丰富的字符串。在清单 3-19 中，定义了执行字符串表示转换的 `__str__()` 方法。`__str__()` 方法有一个对应的 `__repr__()` 方法，当结果字符串将显示给开发者时，会调用该方法。

```
class Product:
def __init__(self, code, nev, price):
self.code = code
self.name = nev
self.price = price
self.old_price = price
def reduce_price(self, percentage):
self.old_price = self.price
new_price = self.price * (1 - percentage/100)
self.price = round(new_price)
def __str__(self):
return (f'{self.name} ({self.code}): '
+ f'{self.old_price}=>{self.price}')
def __repr__(self):
return (f'')
清单 3-19
用于字符串转换的特殊方法
```

像前面这些方法一样，以双下划线开头和结尾的方法在 Python 语言中被称为*特殊方法*。当这些方法与应用于该类对象的内置函数或运算符一起使用时，它们通常决定类的行为。一个重要的方法是 `__eq__()`，它执行两个对象的比较。当我们编写 `a == b` 时，实际上对象 `a` 正在执行一个操作，该操作以对象 `b` 为参数（如第 1 章所述），并生成一个新的布尔类型对象作为结果。前面的比较执行起来就像是在其位置调用了 `a.__eq__(b)` 方法一样。清单 3-20 中的 `__eq__()` 方法的工作原理是，在比较产品时仅比较单个实例变量：产品代码。由于产品的确切描述和当前价格与匹配无关，因此这些实例变量将被忽略。当对象被移除时，可能会调用类的 `__del__()` 方法，这类似于其他编程语言中的析构函数。Python 不保证在程序完成之前会调用此方法；因此，建议在实现此方法时考虑到这一点。

```
class Product:
def __init__(self, code, name, price):
self.code = code
self.name = name
self.price = price
self.old_price = price
def discount(self, percent):
self.old_price = self.price
new_price = self.price * (1 - percent/100)
self.price = round(new_price)
def __str__(self):
return (f'{self.name} ({self.code}): '
+ f'{self.old_price}=>{self.price}')
def __repr__(self):
return (f'{self.price}>')
def __eq__(self, other):
if isinstance(other, self.__class__):
return (self.code == other.code)
return False
清单 3-20
相等性特殊方法
```

## 实践中的类

图 3-9 展示了我们迄今为止定义的带有类型信息的类模型。在较大的系统中，正确选择类的职责非常重要。

![](img/527668_1_En_3_Fig9_HTML.png)

订单及其关联类的关联关系和内容。它由 4 个组件组成：订单、产品、客户和地址。订单组件通过产品链接到产品组件，也通过客户链接到客户组件。客户组件通过送货地址和发票地址链接到地址。

图 3-9

订单及其关联类（带类型）

与函数类似，类可以用类型注解和文档进行扩展。你可以在清单 3-21 的第 13 行到第 16 行看到实例变量的类型注解。

你应该为类编写文档，并记录指定类职责的设计决策，如引言中所述。你可以在清单 3-21 中看到此文档：注释的第一行是类的单行描述，然后在一个段落中跟随类的详细信息，最后是以单词 `Attributes` `:` 开头的实例变量列表。

```
class Order:
    """属于订单的数据和状态
    此订单仅包含单个产品。
    属性:
    product: 订购的产品
    quantity: 产品的数量
    customer: 客户
    state: 订单状态；'CREATED'、
    'SENT' 或 'CLOSED'
    """
    product: Product
    quantity: int
    customer: Customer
    allapot: str

    def __init__(self, product: Product, quantity: int,
                 customer: Customer):
        """订单状态已创建"""
        self.product = product
        self.quantity = quantity
        self.customer = customer
        self.state = 'CREATED'

    def send(self) -> None:
        """订单已由供应商发送"""
        self.state = 'SENT'

    def close(self) -> None:
        """订单已由供应商关闭"""
        self.state = 'CLOSED'

清单 3-21
带有类型注解和文档的类
```

## 高级细节

本节以参考手册的风格描述了一些技术细节，以及可能需要更多技术背景的高级概念。

### 类变量、类方法和静态方法

Python 与其他面向对象语言类似，允许你将变量和方法分配给类。这些类变量将直接在类定义块中指定，而类方法在方法定义前包含一个 `@classmethod` 装饰器，并且按照惯例，第一个参数被命名为 `cls`。

从参数名也可以推断出，对于类方法而言，方法的第一个参数指的是代表类本身的对象，并且无法访问实例变量。在类中定义的变量对于该类的对象来说，就像是与该类相关的全局变量。Python 语言还允许你定义分配给同一个类的静态方法，但它们无法访问实例变量或类变量。流行的面向对象编程语言中的静态方法和静态实例变量的概念，分别对应于 Python 中的类方法和类变量的概念。这些编程语言中没有与 Python 中的静态方法类似的概念。

清单 3-22 展示了类方法和静态方法。一个单一的计数器被定义为一个类变量，它将在初始化方法中不断增加。这就是我们的类方法可以返回的类变量的值。而我们的静态方法则根据指定的参数准备一个字符串，该字符串将在被转换为字符串的方法中使用。可以观察到，为了生成结果，静态方法只处理在其调用中作为参数传递给它的对象。

```
class Product:
    counter = 1

    def __init__(self, code, name, price):
        self.code = code
        self.__class__.counter += 1
        self.name = name
        self.price = price
        self.old_price = price

    def reduce_price(self, percentage):
        self.old_price = self.price
        new_price = self.price * (1 - percentage/100)
        self.price = round(new_price)

    @classmethod
    def product_count(cls):
        return cls.counter

    @staticmethod
    def generate_str(code, name, price, old_price):
        return f'{name} ({code}): {old_price}=>{price}'

    def __str__(self):
        product_str = self.generate_str(self.code, self.name,
                                        self.price, self.old_price)
        return f'{product_str}'

    def __repr__(self):
        product_str = self.generate_str(self.code, self.name,
                                        self.price, self.old_price)
        return f''

    def __eq__(self, other):
        if isinstance(other, self.__class__):
            return (self.price == other.price
                    and self.code == other.code)
        return False

清单 3-22
包含类方法和静态方法的 Order 类
```

### 抽象基类

抽象基类（`ABC` 类）的目的是，即使在多个类的公共基类不适合实例化的情况下，也能实现类定义。操作所必需的缺失属性或方法被标记为抽象。这意味着，作为此抽象基类特化版本的类，必须定义被标记为抽象的特性和方法。Python 主要将这种表示法保留给框架开发者使用。当尝试实例化一个抽象类时，会发生错误。`ABC` 类旨在帮助框架开发者进行工作。

清单 3-23 展示了一个 `Sales` 抽象基类，它可以使用确定折扣率的方法来计算产品的新价格。然而，这个方法是抽象的；如何计算结果只有在实现特定销售的类中才会知道。一个销售类的例子叫做 `Sales4p1`，它实现了“买四送一”，并继承了 `Sales` 类中计算产品价格的方法。继承的方法将使用新定义的方法进行计算。第一行的确切含义将在第 6 章中解释。目前，只需知道 `ABC` 类和 `abstractmethod` 装饰器在代码中是可用的即可。

```
from abc import ABC, abstractmethod

class Sales(ABC):
    @abstractmethod
    def calculate_discount(self, price, pieces):
        ...

    def discount_price(self, price, pieces):
        value = price * pieces
        discount = self.calculate_discount(price, pieces)
        return value * (1-discount)

class Sales4p1(Sales):
    def calculate_discount(price, pieces):
        return ((pieces//5) / pieces)

清单 3-23
抽象基类
```

### 不可变对象和数据类

如果一个类有 `__hash__()` 方法，它就可以用作键。要求是该类必须是不可变的，并且对于两个对象相等的每种情况，`__hash__()` 方法必须提供相同的结果（不要求满足此要求的逆命题）。在清单 3-24 中，你可以看到 `Address` 类的一个修改版本，它是不可变的，并且具有 `__eq__()` 和 `__hash__()` 方法。由于编写一个正确且高效的哈希函数并非易事，我们将重用 Python 的内置哈希函数：将认为与比较相关的实例变量打包成一个元组，然后返回这个元组的哈希值。

```
class Address:
    def __init__(self, zip_code, city, address, country):
        self._zip_code = zip_code
        self._city = city
        self._address = address
        self._country = country

    @property
    def full_address(self):
        return (f'{self._zip_code} {self.city}, '
                + f'{self.address}, {self.country}')

    @property
    def zip_code(self):
        return str(self._zip_code)

    @property
    def city(self):
        return str(self._city)

    @property
    def address(self):
        return str(self._address)

    @property
    def country(self):
        return str(self._country)

    def __eq__(self, other):
        if isinstance(other, self.__class__):
            return (self.zip_code == other.zip_code
                    and self.city == other.city
                    and self.address == self.address
                    and self.country == self.country)
        return False

    def __hash__(self):
        return hash((self.zip_code, self.city, self.address, self.country))

清单 3-24
实现哈希函数
```

那些仅用于存储数据且没有任何行为（即没有任何方法）的类被称为*数据类*。通过 `@dataclass` 装饰器，可以自动创建初始化、字符串转换和其他特殊方法。清单 3-25 展示了 `Address` 类的一个版本，其中使用了 `@dataclass` 装饰器。

```
from dataclasses import dataclass, field
@dataclass(frozen=True)
class Address:
    postcode: int
    city: str
    address: str
    country: str = field(default='HUNGARY')
    @property
    def full_address(self):
        return (f'{self.postcode} {self.city}, '
                + f'{self.address}, {self.country}')
address1 = Address(1020, 'Budapest', '1 Wombat Street')
```

清单 3-25 数据类

这个装饰器根据第 7-10 行显示的类型注解构建了 `__init__` 和所有其他必要的方法。生成的类将类似于前面清单 3-24 中显示的类。装饰器的参数 `frozen=True` 意味着 `Address` 类的实例在创建后不能被更改。`country` 实例变量演示了如何使用 `field` 函数指定默认值。定义数据类所需的装饰器以及后一个提到的函数，可以通过示例的第一行使其可用（详情见第 6 章）。

### 识别类的方法

面向对象建模过程中的关键问题之一是如何识别与程序相关的对象。一种方法是分析现有文档的文本：在文本中搜索名词，然后对列表进行精炼。精炼意味着识别同义词，然后删除不相关、过于笼统或过于具体的名称。接着，分析已识别类之间的关联，并找出缺失的类（大多数情况下，这些类表示在特定领域中被视为理所当然的概念，因此文本中未提及）。该方法的详细描述可在名为“对象建模技术（OMT）”的方法论中找到。作为最后一步，该方法论建议根据技术要求对在此形成的类进行优化。

CRC 卡是识别类的另一种工具。该缩写来源于*类*、*职责*和*协作者*这三个词。在卡片上，类名位于顶部，特定类的职责范围位于左侧，协作类的列表位于右侧。卡片的小尺寸限制了特定类上可写的内容，从而有助于保持类的职责以及与其协作的类数量都较少。该方法的优势在于它明确了类的职责，并将类视为不仅仅是数据和行为的集合。

在面向对象开发的初始阶段，通常只识别出对业务或领域特定概念进行建模的抽象类。稍后（在实现阶段），技术类会与这些类混合在一起，业务/领域特定类的职责可能会发生变化。

### 类图

类图是最著名且最广泛使用的 UML 图类型。图中最基本的元素是代表类的矩形；它通常被分为三个部分。这三个部分包含以下文本内容：类名、其实例变量及其方法。实例变量和方法通常各自写成一行，并像编程语言中常见的定义那样指明其类型。这些行可以附加额外的信息，例如变量的默认值。

类之间的关联在类图中呈现。在图中，关联用实线标记。而继承则用带有空心闭合箭头的实线标记。如果关联具有方向（该连接仅对其中一个类至关重要），则线的末端会有一个开放箭头。除了上述两种关系外，类之间还存在两种重要的连接类型：依赖和包含。依赖意味着一个类以某种方式引用另一个类。这用虚线表示，其末端有一个指向被引用的类的开放箭头。包含表示一个类对另一个类的某部分进行建模。这用一条实线表示，在包含类的末端有一个菱形。包含的强度由实心或空心菱形标记，分别取决于连接是永久性的（聚合）还是临时性的（组合）。

## 要点总结

*   在 Python 中，一切都是对象：整数、字符串、函数、文件，或任何由开发者建模的概念。对象最初被构造时所依据的定义称为*类*。在 Python 中，*类*和*类型*是同义词。此外，类本身也是一个对象。

*   对象代表某个概念系统或物理系统的元素。对象在实践中包含表示元素属性的实例变量，以及与此类变量相关联的方法。实例变量和方法被称为对象的*属性*。从同一个类实例化出来的对象拥有相同的属性集。

*   类之间可能存在多种关联。一个类可以被定义为现有类的细化。这种关联称为*继承*，因为新类继承了现有类的属性。类之间可能存在依赖关系，即一个类引用其他类的属性。类之间最常见的关联形式是，一个类作为另一个类属性的类型。这在概念上可能意味着关联或聚合关系（尽管它们的技术实现并无区别）。如果一个类定义被嵌入到另一个类定义中，这意味着被嵌入的类旨在其定义处使用。

*   对象通过特殊属性实现特定于语言的行为。例如，这就是对象之间运算符的行为被定义的方式。