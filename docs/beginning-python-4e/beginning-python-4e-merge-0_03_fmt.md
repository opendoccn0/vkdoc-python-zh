# 3. 使用字符串

你之前见过字符串，也知道如何创建它们。你还了解了如何通过索引和切片访问它们的单个字符。在本章中，你将了解如何使用它们来格式化其他值（例如打印）以及快速查看你可以使用字符串方法做的有用事情，例如分割、连接、搜索等。

## 基本字符串操作

所有标准的序列操作（索引、切片、乘法、成员资格、长度、最小值和最大值）都与字符串一起工作，正如你在上一章中看到的。然而，请记住，字符串是不可变的，因此所有类型的项或切片赋值都是非法的。

```
>>> website = 'http://www.python.org'
>>> website[-3:] = 'com'
Traceback (most recent call last):
File "", line 1, in ?
website[-3:] = 'com'
TypeError: object doesn't support slice assignment
```

## 字符串格式化：简短版

如果你是 Python 编程的新手，那么你很可能不需要 Python 字符串格式化中可用的所有选项，所以我将在这里提供简短版本。如果你对细节感兴趣，请查看下一节“字符串格式化：详细版”。否则，只需阅读本节，然后跳到“字符串方法”部分。

将值格式化为字符串是一项如此重要的操作，并且必须满足如此多样化的需求，以至于多年来语言中已经添加了多种方法。从历史上看，主要的解决方案是使用（恰如其名）字符串格式化操作符，百分号。此操作符的行为模仿了 C 语言中的经典 `printf` 函数。在 `%` 的左侧放置一个字符串（格式字符串）；在其右侧放置你想要格式化的值。你可以使用单个值（如字符串或数字），可以使用值的元组（如果你想要格式化多个值），或者，如我在下一章中讨论的，你可以使用字典。最常见的情况是元组。

```
>>> format = "Hello, %s. %s enough for ya?"
>>> values = ('world', 'Hot')
>>> format % values
'Hello, world. Hot enough for ya?'
```

格式字符串中的 `%s` 部分称为 `转换说明符`。它们标记了值应插入的位置。`s` 表示值应格式化为字符串；如果不是，它们将使用 `str` 转换。其他说明符会导致其他形式的转换；例如，`%.3f` 将值格式化为具有三个小数的浮点数。

此格式化方法仍然有效，并且在许多代码中仍然非常活跃，所以你可能会遇到它。另一种你可能遇到的解决方案是所谓的模板字符串，它作为简化基本格式化机制的尝试出现，其语法类似于 UNIX shell 等。

```
>>> from string import Template
>>> tmpl = Template("Hello, $who! $what enough for ya?")
>>> tmpl.substitute(who="Mars", what="Dusty")
'Hello, Mars! Dusty enough for ya?'
```

带有等号的参数是所谓的关键字参数——你将在第 6 章节中听到很多关于它们的内容。在字符串格式化的上下文中，你可以将它们视为向命名替换字段提供值的一种方式。

当编写新代码时，首选的机制是 `format` 字符串方法，它结合并扩展了先前方法的优势。每个替换字段都包含在花括号中，并且可以包含一个名称，以及有关如何转换和格式化该字段提供的值的说明。

最简单的情况是字段没有名称，或者每个名称只是索引。

```
>>> "{}, {} and {}".format("first", "second", "third")
'first, second and third'
>>> "{0}, {1} and {2}".format("first", "second", "third")
'first, second and third'
```

尽管索引不需要按此顺序排列：

```
>>> "{3} {0} {2} {1} {3} {0}".format("be", "not", "or", "to")
'to be or not to be'
```

命名字段按预期工作。

```
>>> from math import pi
>>> "{name} is approximately {value:.2f}.".format(value=pi, name="π")
'π is approximately 3.14.'
```

当然，关键字参数的顺序并不重要。在这种情况下，我还提供了一个格式说明符 `.2f`，它与字段名称之间用冒号分隔，这意味着我们想要具有两位小数的浮点数格式。如果没有指定，结果如下：

```
>>> "{name} is approximately {value}.".format(value=pi, name="π")
'π is approximately 3.141592653589793.'
```

最后，在 Python 3.6 中，如果你有与相应替换字段同名变量的快捷方式，你可以使用所谓的 f-strings，它们以前缀 `f` 编写。

```
>>> from math import e
>>> f"Euler's constant is roughly {e}."
"Euler's constant is roughly 2.718281828459045."
```

在这里，名为 `e` 的替换字段简单地提取了同名的变量的值，因为字符串正在构建。这相当于以下稍微更明确的表达式：

```
>>> "Euler's constant is roughly {e}.".format(e=e)
"Euler's constant is roughly 2.718281828459045."
```

## 字符串格式化：长版本

字符串格式化功能非常丰富，因此即使是这个长版本也无法完全探索其所有细节，但让我们看看主要组件。想法是我们对字符串调用 `format` 方法，并给它提供我们想要格式化的值。字符串包含有关如何执行此格式化的信息，这些信息以模板迷你语言的形式指定。每个值都通过几种 `替换字段` 之一插入到字符串中，每个字段都用大括号括起来。如果您想在最终结果中包含字面意义上的大括号，您可以在格式字符串中使用双大括号来指定，即 `{{` 或 `}}`。

```
>>> "{{ceci n'est pas une replacement field}}".format()
"{ceci n'est pas une replacement field}"
```

格式字符串中最激动人心的部分是替换字段的核心，由以下部分组成，所有这些部分都是可选的：

*   `字段名`：一个索引或标识符。这告诉我们哪个值将被格式化并插入到这个特定字段中。除了命名对象本身外，我们还可以命名值的特定 `部分`，例如列表的一个元素。

*   `转换标志`：一个感叹号，后跟一个字符。目前支持的是 `r`（表示 `repr`），`s`（表示 `str`）或 `a`（表示 `ascii`）。如果提供，则此标志将覆盖对象的自身格式化机制，并在任何进一步格式化之前使用指定的函数将其转换为字符串。

*   `格式说明符`：一个冒号，后跟格式说明符迷你语言中的表达式。这让我们可以指定最终格式化的详细信息，包括格式化的类型（例如，字符串、浮点数或十六进制数）、字段的宽度、数字的精度、如何显示符号和千位分隔符，以及各种对齐和填充形式。

让我们更详细地看看这些元素中的几个。

### 替换字段名称

在最简单的情况下，您只需向 `format` 提供未命名的参数，并在格式字符串中使用未命名的字段。字段和参数按给出的顺序配对。您还可以提供带有名称的参数，然后在替换字段中用于请求这些特定值。两种策略可以自由混合。

```
>>> "{foo} {} {bar} {}".format(1, 2, bar=4, foo=3)
'3 1 4 2'
```

未命名的参数的索引也可以用来按顺序请求它们。

```
>>> "{foo} {1} {bar} {0}".format(1, 2, bar=4, foo=3)
'3 2 4 1'
```

但是，不允许混合手动和自动字段编号，因为这可能会很快变得非常混乱。

但是，您不必使用提供的值本身——您可以访问它们的 `部分`，就像在普通 Python 代码中一样。以下是一个示例：

```
>>> fullname = ["Alfred", "Smoketoomuch"]
>>> "Mr {name[1]}".format(name=fullname)
'Mr Smoketoomuch'
>>> import math
>>> tmpl = "The {mod.__name__} module defines the value {mod.pi} for π"
>>> tmpl.format(mod=math)
'The math module defines the value 3.141592653589793 for π'
```

如您所见，我们可以使用索引和点符号来访问导入模块中的方法、属性或变量和函数。（看起来奇怪的 `__name__` 变量包含给定模块的名称。）

### 基本转换

一旦指定了字段应包含的内容，您就可以添加有关如何格式化的说明。首先，您可以提供一个 `转换标志`。

```
>>> print("{pi!s} {pi!r} {pi!a}".format(pi="π"))
π 'π' '\u03c0'
```

三个标志（`s`、`r` 和 `a`）分别导致使用 `str`、`repr` 和 `ascii` 进行转换。`str` 函数通常创建一个看起来自然的字符串版本的值（在这种情况下，它对输入字符串没有任何操作）；`repr` 字符串尝试创建给定值的 Python 表示（在这种情况下，一个字符串字面量），而 `ascii` 函数坚持创建只包含 ASCII 编码中允许的字符的表示。这与 Python 2 中的 `repr` 的工作方式类似。

您还可以指定要转换的值的类型——或者，更确切地说，您希望将其视为哪种类型的值。例如，您可能提供了一个整数，但希望将其视为十进制数。您可以通过在格式说明符中（冒号分隔符之后）使用 `f` 字符（表示 `固定点`）来完成此操作。

```
>>> "The number is {num}".format(num=42)
'The number is 42'
>>> "The number is {num:f}".format(num=42)
'The number is 42.000000'
```

或者，您可能希望将其格式化为二进制数？

```
>>> "The number is {num:b}".format(num=42)
'The number is 101010'
```

存在几种这样的类型说明符。有关列表，请参阅表 3-1。

表 3-1 字符串格式化类型说明符

| 类型 | 含义 |
| --- | --- |
| `b` | 将整数格式化为二进制数。 |
| `c` | 将整数解释为 Unicode 代码点。 |
| `d` | 将整数格式化为十进制数。整数默认值。 |
| `e` | 以 `e` 表示指数的科学记数法格式化十进制数。 |
| `E` | 与 `e` 相同，但使用 `E` 表示指数。 |
| `f` | 以固定的小数位数格式化十进制数。 |
| `F` | 与 `f` 相同，但格式化特殊值（`nan` 和 `inf`）为大写。 |
| `g` | 自动选择固定和科学记数法。十进制数的默认值，除了默认版本至少有一位小数。 |
| `G` | 与 `g` 相同，但将指数指示符和特殊值大写。 |
| `n` | 与 `g` 相同，但插入依赖于位置的数字分隔符字符。 |
| `o` | 将整数格式化为八进制数。 |
| `s` | 将字符串按原样格式化。字符串的默认值。 |
| `x` | 将整数格式化为十六进制数，使用小写字母。 |
| `X` | 与 `x` 相同，但使用大写字母。 |
| `%` | 将数字格式化为百分比（乘以 100，由 `f` 格式化，后跟 `%`）。 |

### 宽度、精度和千位分隔符

在格式化浮点数（或其他更专业的十进制数字类型）时，默认值是在小数点后显示六位数字，并且在所有情况下，默认值是让格式化的值具有恰好显示所需的宽度，没有任何填充。当然，这些默认值可能不是您想要的，您可以通过添加有关宽度和精度的详细信息来增强您的格式说明，以适应您的偏好。

宽度由一个整数表示，如下所示：

```
>>> "{num:10}".format(num=3)
'         3'
>>> "{name:10}".format(name="Bob")
'Bob       '
```

您可以看到，数字和字符串的对齐方式不同。我们将在下一节中回到对齐。

精度也由一个整数指定，但它前面有一个点，暗示着小数点。

```
>>> "Pi day is {pi:.2f}".format(pi=pi)
'Pi day is 3.14'
```

在这里，我明确指定了 `f` 类型，因为默认值对精度处理略有不同。（有关确切规则，请参阅 Python 库参考。）

您当然可以将宽度和精度组合起来。

```
>>> "{pi:10.2f}".format(pi=pi)
'      3.14'
```

实际上，您可以使用精度来格式化其他类型，尽管您可能不太经常需要这样做。

```
>>> "{:.5}".format("Guido van Rossum")
'Guido'
```

最后，您可以通过使用逗号来指示您想要 `千位分隔符`。

```
>>> 'One googol is {:,}'.format(10**100)
'One googol is 10,000,000,000,000,000,000,000,000,000,000,000,000,000,000,000,000,000,000,000,000,000,000,000,000,000,000,000,000,000,000,000,000,000'
```

当与其他格式化元素一起使用时，此逗号应位于宽度和表示精度的点之间。（^(¹⁸))

### 标志、对齐和零填充

相当多的格式化工具都是针对数字进行格式化的，例如，用于打印出整齐对齐的值表。宽度和小数精度已经让我们走得很远，但如果包含负数，我们的漂亮输出可能会受到影响。而且，正如你所看到的，字符串和数字的对齐方式不同；也许我们想要改变这一点，例如，在数字列的中间包含一段文本？在宽度和精度数字之前，你可以放置一个“标志”，它可以是零、加号、减号或空白。零表示数字将被零填充。

```
>>> '{:010.2f}'.format(pi)
'0000003.14'
```

你可以使用`<`、`>`和`^`分别指定左对齐、右对齐和居中对齐。

```
>>> print('{0:10.2f}'.format(pi))
3.14
3.14
3.14
```

你可以通过一个填充字符来增强对齐指定符，该填充字符将用于代替空格字符。

```
>>> "{:$¹⁵}".format(" WIN BIG ")
'$$$ WIN BIG $$$'
```

还有一个更专业的指定符`=`，它将填充字符放置在符号和数字之间。

```
>>> print('{0:10.2f}\n{1:10.2f}'.format(pi, -pi))
3.14
-3.14
>>> print('{0:10.2f}\n{1:=10.2f}'.format(pi, -pi))
3.14
-     3.14
```

如果你想包括正数的符号，你可以使用指定符`+`（在任意对齐指定符之后），而不是默认的`-`。如果你使用空格字符，正数将插入空格而不是`+`。

```
>>> print('{0:-.2}\n{1:-.2}'.format(pi, -pi)) # 默认
3.1
-3.1
>>> print('{0:+.2}\n{1:+.2}'.format(pi, -pi))
+3.1
-3.1
>>> print('{0: .2}\n{1: .2}'.format(pi, -pi))
3.1
-3.1
```

最后一个组件是哈希（`#`）选项，你将其放置在符号和宽度（如果存在）之间。这会触发一种不同的转换形式，具体细节因类型而异。例如，对于二进制、八进制和十六进制转换，会添加一个前缀。

```
>>> "{:b}".format(42)
'101010'
>>> "{:#b}".format(42)
'0b101010'
```

对于各种类型的十进制数字，它强制包含小数点（对于`g`，它还保留小数零）。

```
>>> "{:g}".format(42)
'42'
>>> "{:#g}".format(42)
'42.0000'
```

在图 3-1 所示的示例中，我使用了两次字符串格式化——第一次是将字段宽度插入到最终格式指定符中。因为这项信息是由用户提供的，所以我不能硬编码字段宽度。

```
# 打印具有给定宽度的格式化价格表
width = int(input('请输入宽度: '))
price_width = 10
item_width  = width - price_width
header_fmt = '{{:{}}}{{:>{}}}'.format(item_width, price_width)
fmt        = '{{:{}}}{{:>{}.2f}}'.format(item_width, price_width)
print('=' * width)
print(header_fmt.format('商品', '价格'))
print('-' * width)
print(fmt.format('苹果', 0.4))
print(fmt.format('梨', 0.5))
print(fmt.format('哈密瓜', 1.92))
print(fmt.format('干杏（16 盎司）', 8))
print(fmt.format('梅脯（4 磅）', 12))
print('=' * width)
Listing 3-1
字符串格式化示例
```

如果你运行图 3-1 所示的示例，你将得到一个类似于图 3-1 所示的结果。

![](img/118156_4_En_3_Fig1_HTML.jpg)

一个宽度为 35 个字符的格式化商品和价格列表。列出的商品是苹果 0.40 美元，梨 0.50 美元，哈密瓜 1.92 美元，干杏 16 盎司售价 8.00 美元，梅脯 4 磅售价 12 美元。列表由等号和破折号分隔。

图 3-1

图 3-1 的示例运行

## 字符串方法

你已经在列表中遇到了方法。字符串有一组更丰富的函数，部分原因是因为字符串“继承”了许多方法，这些方法在 Python 早期版本中作为`string`模块中的函数存在（如果你需要，你仍然可以在那里找到它们）。

由于字符串方法很多，这里只描述了一些最有用的方法。有关完整参考，请参阅附录 B。在字符串方法的描述中，你会找到对本章（标记为“参见”）或附录 B 中其他相关字符串方法的引用。

BUT STRING ISN’T DEAD

尽管字符串方法已经完全取代了`string`模块，但该模块仍然包含一些`不`作为字符串方法提供的常量和函数。以下是从`string`模块中可用的几个有用的常量：

*   `string.digits`: 包含数字 0–9 的字符串
*   `string.ascii_letters`: 包含所有 ASCII 字母（大写和小写）
*   `string.ascii_lowercase`: 包含所有小写 ASCII 字母
*   `string.printable`: 包含所有可打印的 ASCII 字符
*   `string.punctuation`: 包含所有 ASCII 标点符号
*   `string.ascii_uppercase`: 包含所有大写 ASCII 字母

尽管明确处理 ASCII 字符，但值实际上是（未编码的）Unicode 字符串。

### center

`center`方法通过在两侧用给定的填充字符（默认为空格）填充来居中字符串。

```
>>> "The Middle by Jimmy Eat World".center(39)
'     The Middle by Jimmy Eat World     '
>>> "The Middle by Jimmy Eat World".center(39, "*")
'*****The Middle by Jimmy Eat World*****'
```

*在附录 B 中：`ljust`、`rjust`、`zfill`。

### find

`find`方法在较大的字符串中查找子字符串。它返回子字符串首次出现时的最左索引。如果没有找到，则返回-1。

```
>>> 'With a moo-moo here, and a moo-moo there'.find('moo')
8
>>> title = "Monty Python's Flying Circus"
>>> title.find('Monty')
0
>>> title.find('Python')
6
>>> title.find('Flying')
13
>>> title.find('Zirquss')
-1
```

在我们第一次遇到成员资格的章节 2 中，我们通过使用表达式`'$$$ in subject'`创建了一个垃圾邮件过滤器的一部分。我们也可以使用`find`。

```
>>> subject = '$$$ Get rich now!!! $$$'
>>> subject.find('$$$')
0
```

注意

字符串方法`find`不返回布尔值。如果`find`返回 0，就像这里一样，这意味着它已经找到了子字符串，在索引零处。

你也可以提供一个搜索的起始点，以及可选的结束点。

```
>>> subject = '$$$ Get rich now!!! $$$'
>>> subject.find('$$$')
0
>>> subject.find('$$$', 1) # 只提供起始点
19
>>> subject.find('!!!')
16
>>> subject.find('!!!', 0, 16) # 提供起始点和结束点
-1
```

注意，由起始和停止值（第二个和第三个参数）指定的范围包括第一个索引但不包括第二个。这是 Python 中的常见做法。

*在附录 B 中：`rfind`、`index`、`rindex`、`count`、`startswith`、`endswith`。

#### join

`join`是一个非常重要的字符串方法，它是`split`的逆操作。它用于连接序列的元素。

```
>>> seq = [1, 2, 3, 4, 5]
>>> sep = '+'
>>> sep.join(seq) # 尝试连接一个数字列表
Traceback (most recent call last):
File "", line 1, in ?
TypeError: sequence item 0: expected string, int found
>>> seq = ['1', '2', '3', '4', '5']
>>> sep.join(seq) # 连接一个字符串列表
'1+2+3+4+5'
>>> dirs = '', 'usr', 'bin', 'env'
>>> '/'.join(dirs)
'/usr/bin/env'
>>> print('C:' + '\\'.join(dirs))
C:\usr\bin\env
```

正如你所看到的，要连接的序列元素必须全部是字符串。注意，在最后两个示例中，我使用了一个目录列表，并使用不同的分隔符（在 DOS 版本中添加一个驱动器名）来根据 UNIX 和 DOS/Windows 的约定格式化它们。

*参见：`split`。

### lower

`lower` 方法返回字符串的小写版本。

```
>>> 'Trondheim Hammer Dance'.lower()
'trondheim hammer dance'
```

这在你想要编写不区分大小写的代码时很有用——也就是说，代码会忽略大写和小写字母之间的区别。例如，假设你想检查一个用户名是否在列表中。如果你的列表包含字符串 `'gumby'`，而用户输入他的名字为 `'Gumby'`，你将找不到它。

```
>>> if 'Gumby' in ['gumby', 'smith', 'jones']: print('Found it!')
...
>>>
```

当然，如果你存储了 `'Gumby'`，而用户输入 `'gumby'` 或 `'GUMBY'`，同样会发生这种情况。解决这个问题的一个方法是在存储和搜索时将所有名称都转换为小写。代码看起来可能像这样：

```
>>> name = 'Gumby'
>>> names = ['gumby', 'smith', 'jones']
>>> if name.lower() in names: print('Found it!')
...
Found it!
>>>
```

*另请参阅*：`islower`、`istitle`、`isupper`、`translate`。

*在附录 B 中*：`capitalize`、`casefold`、`swapcase`、`title`、`upper`。

### 标题化

`lower` 的一个相关方法是 `title` 方法（见附录 B），它将字符串标题化——也就是说，所有单词都以大写字母开头，其他所有字母都小写。然而，单词边界是以可能产生一些不自然结果的方式定义的。

```
>>> "that's all folks".title()
"That'S All, Folks"
```

一个替代方案是来自 `string` 模块的 `capwords` 函数。

```
>>> import string
>>> string.capwords("that's all, folks")
"That's All, Folks"
```

当然，如果你想要一个真正正确的大写标题（这取决于你使用的风格——可能需要将冠词、并列连词、少于五个字母的介词等转换为小写），你基本上只能自己处理。

### replace

`replace` 方法返回一个字符串，其中所有出现的某个字符串都被另一个字符串替换。

```
>>> 'This is a test'.replace('is', 'eez')
'Theez eez a test'
```

如果你曾经使用过文字处理程序的“查找和替换”功能，你无疑会看到这个方法的有用性。

*另请参阅*：`translate`。

*在附录 B 中*：`expandtabs`。

### split

`split` 是一个非常重要的字符串方法，它是 `join` 的逆操作，用于将字符串分割成序列。

```
>>> '1+2+3+4+5'.split('+')
['1', '2', '3', '4', '5']
>>> '/usr/bin/env'.split('/')
['', 'usr', 'bin', 'env']
>>> 'Using the default'.split()
['Using', 'the', 'default']
```

注意，如果没有提供分隔符，默认是在所有连续空白字符（空格、制表符、换行符等）上分割。

*另请参阅*：`join`。

*在附录 B 中*：`partition`、`rpartition`、`rsplit`、`splitlines`。

### strip

`strip` 方法返回一个字符串，其中左端和右端（但不是内部）的空白字符已被移除。

```
>>> '    internal whitespace is kept    '.strip()
'internal whitespace is kept'
```

与 `lower` 一样，`strip` 在比较输入与存储的值时很有用。让我们回到 `lower` 部分中的用户名示例，并假设用户不小心在他的名字后面输入了一个空格。

```
>>> names = ['gumby', 'smith', 'jones']
>>> name = 'gumby '
>>> if name in names: print('Found it!')
...
>>> if name.strip() in names: print('Found it!')
Found it!
>>>
```

您还可以指定要移除的字符，通过在字符串参数中列出它们。

```
>>> '*** SPAM * for * everyone!!! ***'.strip(' *!')
'SPAM * for * everyone'
```

移除仅在两端执行，因此内部的星号不会被移除。

*在附录 B 中*：`lstrip`、`rstrip`。

### translate

与 `replace` 类似，`translate` 替换字符串的一部分，但与 `replace` 不同，`translate` 只对单个字符有效。它的优势在于它可以同时执行多个替换，并且比 `replace` 更高效。

这个方法有很多相当技术性的用途（例如，转换换行符或其他平台相关的特殊字符），但让我们考虑一个更简单（尽管有点愚蠢）的例子。假设你想将普通英语文本翻译成带有德语口音的文本。为此，你必须将字符 *c* 替换为 *k*，将 *s* 替换为 *z*。

在你可以使用 `translate` 之前，你必须制作一个 *转换表*。这个转换表包含有关哪些 Unicode 代码点应该被转换到哪些的信息。你可以使用字符串类型 `str` 上的 `maketrans` 方法来构建这样的表。该方法接受两个参数：两个长度相等的字符串，其中第一个字符串中的每个字符都应该被相同位置上的第二个字符串中的字符替换。在我们的简单示例中，代码如下所示：

```
>>> table = str.maketrans('cs', 'kz')
```

如果我们想查看表格，我们可以这样做，尽管我们只会看到 Unicode 代码点之间的映射。

```
>>> table
{115: 122, 99: 107}
```

一旦你有了转换表，你就可以将其用作 `translate` 方法的参数。

```
>>> 'this is an incredible test'.translate(table)
'thiz iz an inkredible tezt'
```

`maketrans` 可以提供一个可选的第三个参数，指定要删除的字母。例如，如果你想模拟一个说话很快的德国人，你可以删除所有的空格。

```
>>> table = str.maketrans('cs', 'kz', ' ')
>>> 'this is an incredible test'.translate(table)
'thizizaninkredibletezt'
```

*另请参阅*：`replace`、`lower`。

### 我的字符串……

有很多以 `is` 开头的字符串方法，如 `isspace`、`isdigit` 或 `isupper`，它们确定字符串是否具有某些属性（例如，全部为空白、数字或大写），在这种情况下，方法返回 `True`。当然，否则它们返回 `False`。

*在附录 B 中*：`isalnum`、`isalpha`、`isdecimal`、`isdigit`、`isidentifier`、`islower`、`isnumeric`、`isprintable`、`isspace`、`istitle`、`isupper`。

## 摘要

在本章中，你看到了两种处理字符串的重要方法。

`字符串格式化`：可以使用取模运算符（`%`）将值拼接到包含转换标志的字符串中，例如`%s`。你可以使用这种方法以多种方式格式化值，包括右对齐或左对齐、设置特定字段宽度和精度、添加符号（加号或减号）或用零左填充。

`字符串方法`：字符串有很多方法。其中一些非常有用（如`split`和`join`），而其他一些则使用较少（如`istitle`或`capitalize`）。

### 本章新函数

| 函数 | 描述 |
| --- | --- |
| `string.capwords(s[, sep])` | 使用`split`（使用`sep`）分割`s`，将项目大写，并用单个空格连接 |
| `ascii(obj)` | 构造给定对象的 ASCII 表示形式 |

### 接下来是什么？

列表、字符串和字典是 Python 中最重要的数据类型之一。你已经看到了列表和字符串，那么接下来是什么？在下一章中，我们将探讨字典如何支持不仅支持整数索引，还支持其他类型的键（如字符串或元组）。它们也有一些方法，尽管不如字符串多。

脚注 1 2 3