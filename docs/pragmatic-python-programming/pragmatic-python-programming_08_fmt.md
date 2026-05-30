# 无序的有符号整数

`changes_in_daily_sales = [1, 1, 2, 3]`

清单 5-38

注释序列

## 高级细节

本节主要参考手册风格描述技术细节，以及一些可能需要更多技术背景的高级概念。

### 可迭代对象

可迭代性作为对象的一个特性已被多次提及，但未给出其精确定义。如果一个类能够返回一个所谓的迭代器对象，即它有一个 `__iter__()` 方法，则该类是可迭代的。而迭代器对象是具有 `__next__()` 方法的对象，该方法给出一个“下一个”元素。与可迭代类类似，迭代器对象也有一个方法；该方法能够返回一个迭代器——在这种情况下，它返回自身。清单 5-39 展示了一个示例。

```python
class Items:
    class Item_iter:
        def __init__(self, item):
            self.i = iter(item)

        def __iter__(self):
            return self

        def __next__(self):
            return next(self.i)

    def __init__(self, items):
        self.items = list(items)

    def __iter__(self):
        return Items.Item_iter(self.items)
```

清单 5-39

一个可迭代类

清单 5-40 展示了 `Items` 类的一个实例化。然后，一个 `for` 语句打印了 `items` 对象的元素。

```python
items = Items(('K1', 'K2', 'K3'))
for item in items:
    print(item)
```

清单 5-40

使用 `for` 语句进行迭代

最后，清单 5-41 模拟了 `for` 语句的行为：获取与 `items` 对象对应的迭代器。然后打印此迭代器发出的对象，直到没有引发 `StopIteration` 异常为止。

```python
item_iter = iter(items)
print(next(item_iter))
print(next(item_iter))
print(next(item_iter))
print(next(item_iter))
```

清单 5-41

手动迭代

### 数据结构的深拷贝

若要在修改前完整保留某个数据结构，就必须创建所谓的深拷贝。从技术上讲，这意味着不仅要复制单个对象，还要复制其引用的所有对象。如果被引用的对象又引用了其他对象，则需递归重复此过程。Python 内置了实现此功能的工具，如代码清单 5-42 所示。第一行的含义将在第 6 章中解释。`copy` 函数创建浅拷贝，而 `deepcopy` 函数则创建深拷贝。在代码清单末尾，可以通过打印语句的结果验证，深拷贝的列表并未受到原始数据结构任何修改的影响。

```python
from copy import copy, deepcopy

orig_names = [['XS cube', 'S cube'], 'M cube', ['L cube', 'XL cube']]
shallow_copied_names = copy(orig_names)
deep_copied_names = deepcopy(orig_names)

orig_names.append('+ cube')
orig_names[2].append('XXL cube')

print('Original list:', orig_names)
print('Shallow copied list:', shallow_copied_names)
print('Deep copied list:', deep_copied_names)
```

代码清单 5-42

浅拷贝与深拷贝

### 生成器函数与协程

生成器函数是生成一系列返回值而非单个返回值的函数。从语法上看，它像一个返回值后继续执行的函数。这在技术上是通过函数自身返回一个可迭代的生成器对象来实现的。当从生成器对象请求下一个元素时，函数体才会被执行。生成器对象存储了返回元素时的状态，并利用该状态生成下一个元素。与预先计算的列表相比，生成器函数的优势在于它们无需预留内存，因为它们始终只计算下一个元素。返回最后一个元素后，再请求下一个元素会引发 `StopIteration` 异常。

代码清单 5-43 展示了一个生成器函数，其结果是一个特定 `Product` 对象在不同折扣下的价格值。

```python
def discount_price():
    for discount_value in range(10):
        product = Product('K01', 'cube', 1000)
        product.reduce_price(discount_value)
        yield product.price

for price in discount_price():
    print(price)
```

代码清单 5-43

一个生成器函数

图 5-4 展示了 `discount_price` 生成器函数的实际执行过程。垂直线对应对象，水平线代表函数调用（和返回）。时间从图的上方流向下方。迭代器对象出现在较低的位置，因为它是在调用 `discount_price()` 生成器函数之后才被创建的。

![img/527668_1_En_5_Fig4_HTML.png](img/527668_1_En_5_Fig4_HTML.png)

一个流程图。左侧是 Main，中间是 `discount_price()` 函数，右侧是 `discount_price()` 迭代器。Main 有一个长矩形，上面三次提到打印 price，中间部分有一个小方框。最后一部分有 3 个矩形，它们之间由箭头相互连接。

图 5-4
生成器函数的执行

注意

前面介绍的 `range` 类以及 `enumerate()` 和 `zip()` 函数都是通过生成器函数实现的。其优势在于它们无需预先计算序列中的元素，也不占用内存空间。

生成器函数也可以使用类似于列表推导式的语法来指定。区别在于使用圆括号代替方括号。在代码清单 5-44 中，从一个 `Product` 对象列表生成了一个生成器对象，该对象将生成代码-产品名称对。

```python
((p.code, p.name) for p in products)
```

代码清单 5-44

生成器表达式

协程是一种特殊的生成器函数，它不仅能生成（yield）一个值，还能接收一个值。较新的 Python 版本支持两种协程：基于生成器的协程和原生协程。前者是“较早”的特性，包含 `yield` 表达式或 `yield from` 表达式。本节讨论这种变体，而相对较新的原生协程将在附录 C 中详细讨论。你必须注意，协程是所谓异步行为程序的基础。代码清单 5-45 展示了一个协程，其结果是一个特定 `Product` 对象在不同折扣程度下的价格值。

```python
def discount_price():
    product = Product('K01', 'cube', 1000)
    discount_value = 0
    while True:
        product.reduce_price(discount_value)
        discount_value = yield product.price
        if discount_value is None:
            return
```

代码清单 5-45

一个协程

### 列表的函数式操作

`map` 函数提供了类似于列表推导式的功能。`filter` 函数能够从一个可迭代表达式中创建一个仅包含满足条件元素的列表。在代码清单 5-46 中，`map()` 函数将第一个参数指定的函数应用于第二个参数指定的可迭代表达式的每个元素，并从中生成一个新列表。`filter()` 函数接收一个布尔函数作为第一个参数，一个可迭代对象作为第二个参数。如果该布尔函数对可迭代对象返回的值求值为真，则该值将被包含在要生成的列表中，否则不包含。

```python
(list(filter(lambda p: p.price >= 1000, products)),
 list(map(lambda p: p.name, products)))
```

代码清单 5-46

用于函数式列表处理的函数

### 类图连接的多重性

两个类之间的关系可以表示为多重性属性，即从一个类实例化的对象引用了从另一个类实例化的多个对象。这种多重性属性可以用箭头旁绘制的符号来表示，如图 5-5a 所示。通常，您可能不显示执行数据存储的类，如图 5-5b 所示。这两张图含义相同，但第二种更为常见。

![](img/527668_1_En_5_Fig5_HTML.png)

顶部的流程图以 `Order` 开始，接着是一个列表，最后以 `Product` 结束。`Order` 和列表之间的箭头上写着 `products`。底部的流程图以 `Order` 开始，以 `Product` 结束，它们之间的箭头上写着 `products`。

图 5-5a 和 5-5b
产品与订单之间的关系

### 时序图

时序图可以描绘对象之间如何相互通信。图中所谓的生命线——通常表示一个正在执行的函数对象或一个拥有被调用方法的对象——由矩形及其下方的垂直线表示。带有箭头的水平线显示了生命线之间的通信。通信的时间顺序由箭头的垂直顺序表示，最上面的调用是最早的，最下面的调用是最晚的。垂直线表示对象是可用的，其部分可以加粗以表示它们正在被主动执行。

## 关键要点

*   **列表**是最简单且最常用的数据结构，用于存储具有前后关系的对象。列表中的对象通过其索引号进行引用。

*   **字典**可能是第二重要的数据结构，它将键对象映射到值对象。字典中的对象可以通过键进行引用。**集合**可被视为字典的一种特殊情况，其中没有为键分配值对象；只能查询键的存在与否。

*   **可迭代对象**可以逐个返回元素序列，并在没有更多元素时发出信号。`for` 语句期望使用具有这种属性的对象。本章描述的数据结构可以作为可迭代类使用，其实例可以按某种顺序返回存储对象的序列（对于列表，这根据对象的索引号进行；而对于字典，则按对象的添加顺序进行）。

# 6. 模块：将程序各部分组织成一个单元

……重用已有的组件，从庞大的预制库中组合应用程序，将它们粘合在一起，并确保其正常工作，即使不完全理解其内部机制。尽管许多人会拒绝这种观点，但在当今最大的软件项目背后，这实际上是一种无意识的主流风格。

——Jaroslav Tulach

在开发计算机程序时，最重要的问题之一可能是如何将程序组织成逻辑单元。支持这一目标的三个最重要的结构中的两个，即函数和类，已经讨论过了。尚未讨论的是类之上的下一个组织单元——*模块*。相关的变量名、函数和类通常被组织到一个模块中。在本章中，我们将讨论模块和包的概念、如何导入它们、内置和第三方包、如何创建包，以及哪些工具可以帮助提高包的质量。

## 内置模块

Python 自带超过 200 个内置模块，涵盖从专门的数据结构到关系数据库管理功能的所有内容。这也是 Python 的口号之一“自带电池”背后的原因。

你可以通过使用 `import` 关键字并指定模块名称来引用模块。包含日期类型的模块在代码清单 6-1 的第 1 行被导入，并在第 2 行使用。模块也是对象，因此，例如，可以通过在模块名和类名之间加一个点来访问其中定义的类。

```python
import datetime

datetime.date(2020,2,2).strftime('%Y.%m.%d.')
```

代码清单 6-1
导入模块

当一个模块被频繁使用且其名称较长时，可以在 `as` 关键字后定义一个较短的名称。如代码清单 6-2 所示，示例模块名称被缩短为 `dt`。

```python
import datetime as dt

dt.date(2020,2,2).strftime('%Y.%m.%d.')
```

代码清单 6-2
使用新名称导入模块

变量名、函数和类可以从模块中选择性地导入。在这种情况下，也可以为导入的对象分配另一个名称，如代码清单 6-3 和代码清单 6-4 所示。

```python
from datetime import date as Date

Date(2020,2,2).strftime('%Y.%m.%d.')
```

代码清单 6-4
使用新名称从模块导入对象

```python
from datetime import date

date(2020,2,2).strftime('%Y.%m.%d.')
```

代码清单 6-3
从模块导入对象

在导入过程中，甚至可以在 `from` 关键字后的列表中指定多个类、函数或变量名。日期之间的差是一个时间差对象。代码清单 6-5 展示了如何测试两个日期的差是否超过 30 天。

```python
from datetime import date, timedelta

date(2020,2,2)-date(2020,1,1) > timedelta(days=30)
```

代码清单 6-5
日期类型的操作

到目前为止使用的 `float` 类型不适合存储财务数据，因为它基于数学中常用的标准对小数位进行四舍五入。这就是为什么到目前为止只使用整数类型进行此操作的原因。因此，建议使用 `decimal` 包来存储财务数据。该包定义了可使用的十进制类型，如代码清单 6-6 所示。十进制数通常指定为字符串，十进制对象的值将与字符串描述的数字完全匹配。代码清单 6-7 比较了 `float` 类型和 `decimal` 类型。第一个值将是一个近似为 `1.100000000000000088` 的数字，而第二个值将精确为 `1.1`。

```python
FLOAT_NUM = 1.1

FINANCIAL_NUM = Decimal('1.1')

print(f'{FLOAT_NUM:.50f}, {FINANCIAL_NUM:.50f},')
```

代码清单 6-7
比较数字类型的精度

```python
from decimal import Decimal

VALUE_DEC = Decimal('9.45')
```

代码清单 6-6
导入十进制类型

两个十进制数之间操作的结果（即结果如何四舍五入及其存储的位数）取决于计算的环境。在代码清单 6-8 中，通过 `getcontext()` 函数访问计算环境。该清单展示了如何使用众多设置中的两个实例变量：`prec` 变量指定存储的位数（小数点前后合计），而 `rounding` 变量控制舍入规则（要使用标准舍入或银行家舍入规则，需分别设置 `ROUND_HALF_UP` 或 `ROUND_HALF_EVEN` 值）。这些设置仅影响对十进制数的操作。在操作过程中，计算产生的十进制位数可能会超过原始数字的精度。这可以通过 `quantize()` 方法恢复到参数中指定的精度。

```python
from decimal import getcontext, ROUND_HALF_UP

getcontext().rounding = ROUND_HALF_UP

getcontext().prec=28

PRICE=Decimal('33')

VAT=Decimal('1.1')

total=(PRICE*VAT).quantize(Decimal('0.01'))

print(f'{total:.20f}')
```

代码清单 6-8
十进制类型的操作

另一个重要的模块——包含各种额外数据结构——是 `collections`。代码清单 6-9 中导入了 `deque` 类型——双端队列。这是一种列表类型，经过优化，可以从两端（开头和结尾）添加新元素或移除元素。在代码清单 6-10 的第 1 行，一个包含四个元素的 `deque` 被赋值给变量名 `index_numbers`。在第 2 行，以通常的方式向该列表追加一个新元素。然后，在最后一行，从 `index_numbers` 的开头移除第一个元素（在此示例中其值为 1）。

```python
index_numbers = deque((1, 2, 3, 4))

index_numbers.append(5)

index_numbers.popleft()
```

代码清单 6-10
双端队列类型的操作

```python
from collections import deque
```

代码清单 6-9
导入双端队列类型

Python 首先在内置模块中搜索要导入的模块。如果找不到，则尝试从 `sys` 模块的 `path` 变量中列出的位置加载它。（可以通过在执行 `from sys import path` 语句后打印 `path` 变量名的值来检查其值。）这些位置如下：当前目录（即启动 Python 程序的目录）；操作系统设置的环境变量 `PYTHONPATH` 中的目录；以及安装过程中指定的目录。

## 定义模块

在 Python 中准备自己的模块非常简单，因为包含源代码的文件默认就被视为一个模块。在 Python 中导入一个模块意味着该模块的源代码会被执行。要将一个独立的 Python 脚本转变为可复用的模块，必须通过函数或类使其功能可被访问。此外，当文件作为模块使用时，那些不打算被执行的语句必须用 `if` 语句保护起来。这个 `if` 语句的条件表达式通常是 `__name__=='__main__'`。这个 `if` 语句的确切含义如下：如果文件作为模块被导入，模块的名称会被赋值给 `__name__` 变量名；而如果文件作为脚本直接执行，其值则为 `__main__` 字符串。

从此刻起，后续的代码清单仅包含文件中最为相关的片段。清单 6-11 引用了与 `Order` 类相关的类（见清单 3-7、3-13、3-17 和 3-20），这些类被组织在一个名为 `model.py` 的文件中。你可以下载此模块的完整文件。该片段的第一个行是条件语句，用于确保其余代码仅在作为独立程序启动时运行。

```python
if __name__=='__main__':

customer = Customer('X Y',

'xy@axonmatics.com',

'1/1234567',

Address('1011', 'Budapest',

'Wombat street 1st', 'HUNGARY'))

products = [

Order.Item(Product('A', 'cubE', 1), 2),

Order.Item(Product('B', 'cubF', 3), 5)

]

order = Order(products, customer)

print(order)
```

清单 6-11 `model.py` 文件片段

模块可以通过在 Python 命令后指定文件名来从命令行运行。如果你用 `python model.py` 命令运行新生成的文件，定义的 `Order` 类型对象将会显示在屏幕上。

> **注意**
> 在本章中，有些示例并非由 Python 语言编写的源代码组成，而是可写入操作系统命令提示符或 shell 的命令。我们在引言章节的末尾介绍了如何在特定操作系统上访问命令行。
>
> 需要运行 Python 的命令可能因操作系统和环境而异。安装后，在 Windows 操作系统下，可以使用 `py-3.10` 命令代替 `python` 命令；而在 macOS 和 Linux 下，则必须使用 `python3.10` 命令。

## 包

包是包含其他模块的模块。它们可用于将模块组织成更高级别的单元。一个包通常是一个目录，其中包含模块以及一个名为 `__init__.py` 的文件。这个包也可以被放入另一个包中，并且可以任意重复此过程。如果这个包需要能够直接执行，可以在目录中放置一个 `__main__.py` 文件，该文件将包含仅在这种情况下才执行的代码。

可以根据清单 3-7、3-13、3-17、3-20 和 6-11 中的类定义创建一个 `model.py` 文件。例如，可以通过创建一个名为 `registry` 的目录并将 `model.py` 文件复制到该目录中来构建一个包。还必须在此目录中创建一个空的 `__init__.py` 文件，该文件将来可用于添加文档以及在加载包时要执行的语句。可以使用 `import registry.model` 语句从这个新构建的包中导入 `model` 模块。

## 未来包

Python 语言有一个语句，可以开启或关闭新的语言特性，或改变其行为。这个语句是 `from __future__` import，后跟特性名称，并且只能出现在源文件的开头。此语句与之前介绍的 `import` 语句不同。出于兼容性原因，`__future__` 包是存在的，并且可以与其他形式的 `import` 语句一起使用，但不要与前面的语句混淆。

自 3.7 版本起，唯一可以开启的活跃特性是类型注解的延迟求值，该特性的名称是 `annotations`（参见 PEP563；类型注解将在附录 C 中讨论）。此功能从 3.11 版本开始默认开启，在后续版本中，此语句将不再改变语言的行为。

## 包管理

Python 环境支持使用名为 `pip` 的包管理工具来管理第三方包。该包管理器能够从 Python 包索引下载指定版本的包及其依赖项，并将其安装到你的机器上。

清单 6-12 展示了最重要的包管理命令。

```bash
python -m pip list

python -m pip list --outdated

python -m pip search requests

python -m pip install requests

python -m pip install requests ==2.20

python -m pip install requests --upgrade

python -m pip show requests

python -m pip freeze > requirements.txt

python -m pip install -r requirements.txt
```

清单 6-12 包管理命令

前两个命令分别列出所有已安装的包以及所有有更新版本的包。第 3 行的命令从 Python 包索引中列出与搜索词匹配的包。第 4 行和第 5 行展示了安装一个包是多么简单（在第二种情况下，还指定了版本号；这里也可以使用关系符号来更宽松地表达所需的包版本）。第 6 行的命令显示已安装包的信息，例如该包依赖的包列表。最后两行展示了如何将已安装包的列表保存到文件中，以及如何根据依赖文件安装包。

## 实用的第三方包

本节将介绍使用第三方包的两种场景。第一种场景是下载网页，并从下载的页面中提取信息。另一种场景是处理 Excel 表格。

`requests` 包将用于下载网页，而 HTML 处理将由 `bs4` 包完成。在另一个场景中，`pandas` 包将加载 Excel 表格并回答关于它的查询。该包还可以连接到数据库，并从其他数据格式导入数据。清单 6-13 展示了如何为这两种场景安装相应的包。

```bash
python -m pip install requests

python -m pip install beautifulsoup4

python -m pip install pandas

python -m pip install openpyxl
```

清单 6-13 安装第三方包

> **注意**
> 安装包所需的命令可能取决于操作系统和环境。如果你已经安装了引言中描述的默认环境，这些命令如下：在 Windows 10 的情况下，将命令开头的 `python -m pip` 部分替换为 `py -3.10 -m pip`；在 macOS 和 Linux 的情况下，将命令开头的 `python -m pip` 部分替换为 `sudo python3.10 -m pip` 或 `python3.10 -m pip --user`。

第一个场景的第一步是导入包，如清单 6-14 所示。下一步是下载网页，如清单 6-15 所示，然后打印下载请求的响应码、内容类型和文本编码格式。接着处理下载的网页。清单 6-16 和清单 6-17 分别展示了如何访问处理后的网页的标题元素以及标题元素的文本。

```python
import requests

from bs4 import BeautifulSoup
```

清单 6-14 导入 `requests` 和 `bs4` 包

```python
APRESS = 'https://apress.github.io'

Q = APRESS + 'pragmatic-python-programming/quotes.html'

r = requests.get(Q, timeout=1)

print(r.status_code, r.headers['content-type'],

r.encoding)

site = BeautifulSoup(r.text, 'html.parser')
```

清单 6-15 下载网站

```python
site.head.title
```

清单 6-16 网页的标题元素

```python
site.head.title.text
```

清单 6-17 网页的标题文本

清单 6-18 展示了从网站获取的数据片段。清单 6-19 展示了正在处理的数据。这是通过遍历所有 `tr` 元素实现的；其 class 为 `book`，在此过程中会打印两个 `td` 元素的文本部分。

```python
for row in site.find_all('tr',

class_='book'):
```

cells = `row.find_all('td')`

print(cells[0].text, ': ',

cells[1].text, sep='')

清单 6-19

从网页正文中提取数据

```

```

Donald E. Knuth

TAOCP

清单 6-18

网页片段

```

在第二个场景中，导入 `pandas` 包，并根据清单 6-20 加载 Excel 表格。为了显示加载的表格，打印 `orders` 变量。

```

import pandas as pd

orders = pd.read_excel('orders.xlsx',

index_col=0)

清单 6-20

导入 pandas 包

```

在加载的表格上，可以执行不同类型的查询。清单 6-21 中根据第 1 列对表格进行了排序。接着，清单 6-22 中按客户 ID 对订单值进行了分组。

```

orders.groupby('Customer id').sum()

清单 6-22

按客户 ID 对订单值进行分组

```

```

orders.sort_values(by='Order value')

清单 6-21

按订单值对表格排序

```

## 实践中的模块

模块是 Python 语言中最高级别的组织单元。对于模块的设计，重要的是相关的定义应按照某种组织原则位于同一个模块中。同样重要的是，要记录组织意图（通常称为模块的*职责*）。在清单 6-23 中，展示了 `models.py` 文件的开始和结束片段。在模块的开头，文档包括模块的简短和详细描述，然后介绍了模块的用法。在模块的末尾，有一个类似惯用法的结构，该结构仅在模块被直接启动时运行。当你希望你的模块也能作为独立的命令行程序运行时，通常会使用此部分。此示例还包含模块的版本号，分配给 `__version__` 变量名。

```

"""订单管理模型

订单管理系统的领域模型由这些类建模。

它们可用于表示实际订单。

用法示例：

product = Product('T1', 'A product', 100)

product.reduce_price(10)

"""

__version__ = '1.0.0'

...

if __name__=='__main__':

...

清单 6-23

模型模块的片段

```

模块通常被编写为可重用的，并且当模块的功能可以通过提供简化交互的类来访问时，这会很有帮助。这被称为*外观设计模式*，它有两个好处：模块不必知道模块的确切内部结构，并且使用模块是在一个定义良好的“狭窄”表面上进行的。因此，在内部更改的情况下，使用此模块的其他模块无需更改。开发一个易于重用的模块可能比开发一个仅供一次性使用的模块要多付出三倍的努力。

## 高级概念

本节以参考手册的风格描述了一些技术细节，以及一些可能需要更多技术背景的高级概念。

### Python 项目的结构

关于 Python 项目的结构，存在多种建议，它们在细节上有所不同，例如依赖项的存储格式或包描述文件（通常命名为 `README`）。源文件的推荐位置是 `src` 目录。根据程序包含一个或多个文件的情况，`src` 目录包含一个与包名同名的 Python 源文件，或者一个与包名同名的目录。此外，它通常包含一个用于测试的 `tests` 目录和一个用于文档的 `docs` 目录。此外，项目通常包含一个描述许可证的 `LICENSE` 文件和一个/或包描述文件。该文件根据选择 `markdown` 还是 `reStructuredText` 作为格式，分别命名为 `README.md` 或 `README.rst`。在最简单的情况下，我们模块对第三方包的依赖项存储在 `requirements.txt` 文件中。如果你想分享/发布你的模块，你还需要一个 `setup.py` 文件、`pyproject.toml` 文件或其他也可以替代 `requirements.txt` 功能的文件。

如果你希望其他人也能使用该 Python 包，你可以从中准备一个适用于二进制分发的压缩文件。该文件可以手动分享，也可以上传到包索引服务器。该服务器可以是默认的 `pypi.org` 或任何其他仓库服务器。包可以通过 `setup.py` 文件以经典方式进行配置，该文件以编程方式存储包信息（例如版本、作者、依赖项、许可证等）。新版本的工具支持使用配置文件来替代 `setup.py` 文件，该配置文件名为 `pyproject.toml`，包含描述包所需的信息。

清单 6-24 展示了 `setup.py` 文件的内容。如果使用 `python setup.py bdist` 命令执行此文件，它将在构建目录中生成一个压缩包文件。例如，该文件将被命名为 `registry-1.0.win-amd64.zip`。

```

from setuptools import setup

setup(name='registry',

version='1.0.0',

description='Order Management System',

author='Gabor Guta, PhD',

author_email='info@axonmatics.com',

license='GPL',

packages=['registry'],

package_dir={'':'src'},

python_requires='>=3.10')

清单 6-24

setup.py 文件

```

要过渡到新方法，你需要安装 `build` 包并更新 `setuptools` 包。这可以通过 `pip install --upgrade setuptools build` 命令实现。`pyproject.toml` 和 `setup.cfg` 的内容分别如清单 6-25 和清单 6-26 所示。可以使用 `python -m build` 命令生成 `registry-1.0.0-py2.py3-none-any.whl` 和 `registry-1.0.0.tar.gz` 压缩包文件。

```

[metadata]

name = registry

version = 1.0.0

description = Order Management System

author = Gabor Guta, PhD

author_email = info@axonmatics.com

license = GPL

[options]

package_dir =

= src

packages = find:

python_requires = >=3.10

[options.packages.find]

where=src

清单 6-26

setup.cfg 文件

```

```

[build-system]

requires = ["setuptools"]

build-backend = "setuptools.build_meta"

清单 6-25

pyproject.toml 文件

### 虚拟环境

当环境的确切可重现性很重要，或者你必须并行使用不同的 Python 版本和包版本时，虚拟环境会很有用。虚拟环境可以通过 `python -m venv ENVIRONMENT_NAME` 命令创建，其中 `ENVIRONMENT_NAME` 是要创建的环境的名称。该环境将在与命令中指定的名称相同的目录中创建。该目录将包含一个 `pyvenv.cfg` 配置文件；一个用于 C 头文件的 `include` 目录；一个 `lib` 目录，其中包含用于第三方包的 `site-packages` 目录；最后，还有一个 `bin` 或 `Scripts` 目录——取决于安装环境是 Linux 还是 Windows——其中包含 Python 环境的程序文件。在 Linux 上，可以使用 `source ENVIRONMENT_NAME/bin/activate` 命令激活该环境，而在 Windows 10 上，可以通过 `ENVIRONMENT_NAME\script\activate.bat` 命令实现相同的效果。可以通过 `deactivate` 命令关闭该环境。（macOS 的命令与 Linux 使用的命令相同。）

还有其他工具可用于管理虚拟环境。内置工具最流行的替代品是 `pipenv` 和 `poetry` 工具。

### 测试工具

Python 提供了内置包来简化测试。最重要的包是 `unittest` 包，它支持函数和类的自动测试。一个测试用例类通常包含测试方法，这些方法执行功能并验证功能是否按预期工作。通常使用特殊的 `setUp` 和 `tearDown` 方法来准备测试方法，并在方法执行后清理环境。功能的验证通常通过调用断言方法将实际结果与预期结果进行比较来实现。测试用例可以组织成测试套件。

清单 6-27 展示了一个用于测试 `Product` 类的测试类。第一个方法实例化一个 `Product` 对象。该方法在其他测试方法执行之前每次都会被调用。第二个方法是第一个实际测试：它验证被测试对象的属性是否被正确初始化。第三个函数调用对象的一个方法，并验证 `price` 和 `old_price` 数据属性是否按预期发生了变化。最后，最后一个方法验证在参数值无效的情况下，该方法是否会以异常终止。

```python
from unittest import TestCase

class TestProduct(TestCase):

    def setUp(self):
        self.prod = Product('K01', 'Standard Cube', 1000)

    def test_product_creation(self):
        self.assertEqual(self.prod.code, 'K01')
        self.assertEqual(self.prod.name, 'Standard Cube')
        self.assertEqual(self.prod.price, 1000)
        self.assertEqual(self.prod.old_price, 1000)

    def test_price_reduction(self):
        self.prod.reduce_price(10)
        self.assertEqual(self.prod.price, 900)
        self.assertEqual(self.prod.old_price, 1000)

    def test_invalid_input(self):
        with self.assertRaises(TypeError):
            self.prod.reduce_price("A")
```

清单 6-27：`Product` 类的单元测试

如果你对测试感兴趣，有两个主题可能值得进一步研究：

*   如何使用像 `unittest.mock` 包这样的辅助包，在隔离环境中测试需要复杂环境的功能？
*   有哪些流行的工具可以简化测试，例如 `pytest` 框架？

### 静态分析工具

有多种工具可用于自动识别代码中的疑似错误。本节仅介绍两种有助于确保 Python 代码质量的流行工具。一种是 `pylint`，它主要检查语法模式和 PEP8 中描述的格式化规则。另一种工具是 `mypy`，它可以基于类型注解执行静态类型检查。清单 6-28 展示了如何使用它们。

```bash
python -m pip install pylint
python -m pip install mypy
pylint src/registry
mypy --strict src/registry
```

清单 6-28：静态分析命令

这两个工具都有一个选项，可以在源文件中包含注释，以禁用工具的某些检查。当你出于某种原因有意不想遵守默认检查规则时，这很有用。

### 格式化工具

Python 代码格式化工具可以自动让你的源代码更易读，并符合 PEP8 标准。有几种这样的工具，例如 `autopep8` 或 `yapf`，但最流行的工具可能是 `black`。虽然前两种工具可以进行广泛的自定义，但 `black` 以其开箱即用就能提供良好效果，且几乎不允许对其格式化风格进行任何自定义而闻名。

在清单 6-29 中，你可以看到 `black` 包的安装以及 `model.py` 文件的重新格式化。

```bash
pip install black
black src/registry/model.py
```

清单 6-29：安装并使用 `black` 格式化工具

### 文档准备

可以使用 Sphynx 程序为你的包生成文档。准备文档包括两个步骤：该工具从 Python 源文件中提取文档注释，然后将它们与文档文件合并，并创建你的包的文档。文档文件提供了包文档的框架，它们也可以包含关于包的更多文档。例如，将创建一个包含用户指南的文件。可以使用一种名为 `reStructuredText` 的格式为文档文件中的文本添加格式。一些格式标记示例：文本高亮可以通过在文本周围加星号来表示；章节标题可以通过下划线（在下一行使用与标题文本等长的一系列等号）来标记。

清单 6-30 展示了用于生成文档的命令。第一行的命令用于安装该工具。接下来需要创建文档文件，这可以通过第 2 行和第 3 行的命令来完成。执行 `sphinx-quickstart` 命令后，选择 `no` 选项来回答源和目标目录的问题，将项目命名为 `registry`，为作者姓名设置任意名称，并对最后两个问题确认默认选项。默认的文档和配置文件由这两个命令自动生成。

```bash
python -m pip install sphinx
sphinx-quickstart
sphinx-apidoc -o docs src/registry
make html
```

清单 6-30：执行 Sphinx 的命令

此后，你可以将清单 6-31 中显示的用户指南添加到你的项目中，方法是将该清单的内容复制到 `docs` 目录下的 `userguide.rst` 文件中。默认生成的文件需要进行以下修改：必须在 `index.rst` 文件中添加对文档文件的引用，如清单 6-32 所示；在 `conf.py` 文件中，必须删除前三行前的井号，修正源目录路径，并且第 7–10 行（以 `extensions` 一词开头的部分）应重写为清单 6-33 所示。这些修改对于 Sphynx 能够自动从 Python 源文件中加载注释（docstrings）是必要的。第 4 行的命令将以 HTML 格式生成模块的描述。如果文件发生更改，可以使用最后两个命令重新生成文档。

```python
import os
import sys
sys.path.insert(0, os.path.abspath('./src/'))
```