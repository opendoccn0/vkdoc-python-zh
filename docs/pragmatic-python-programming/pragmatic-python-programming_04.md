# 4. 控制结构：如何描述工作流程

“编程语言的特性，无论是语法上的还是语义上的，都是语言用户界面的一部分。而一个用户界面只能处理有限的复杂性，否则就会变得不可用。”

——吉多·范罗苏姆

如果需要根据不同的条件执行不同的语句，或者需要重复执行某些语句，那么就可以使用所谓的控制结构。它们允许根据例如布尔表达式的值来执行不同的语句。这些控制结构是使程序能够表达复杂行为的另一个重要工具。在本章中，你将学习 Python 语言的四种主要控制结构：`if` 语句、`match` 语句、`while` 语句和 `for` 语句。所有这些语句都可以任意地相互嵌套。



## if 语句

最简单的控制结构是 `if` 语句。`if` 语句允许根据布尔表达式中的条件来决定是否执行一系列语句。该控制结构由一个 `if` 语句后跟依赖于条件的语句块（通过缩进表示）组成。`if` 语句以 `if` 关键字开头，后跟布尔表达式，并以冒号结尾。

可选地，还可以为该控制结构连接另一个分支，当条件不满足时执行该分支。这通过一个与 `if` 语句处于相同缩进级别的 `else` 关键字来表示，后跟一个冒号；如果条件不满足，则执行其后的语句。

你应记得 `Product` 类是在清单 3-20 中定义的。如果折扣值在可接受范围内（即大于 0 且小于 99），则产品价格将降低。否则，将显示一条错误消息。图 4-1 展示了该流程。

![](img/527668_1_En_4_Fig1_HTML.png)

一个简单 if 语句的算法。流程从定义产品和减少折扣金额开始。如果折扣值介于 0 和 99 之间，则降低价格；否则，显示消息“折扣值太低或太高”。流程以从折扣值中降低价格结束。

图 4-1
简单 if 语句

在清单 4-1 的前两行中，实例化了一个 `product` 对象，并将询问折扣幅度。

```
product = Product('K01', 'cube', 1000)
discount_value = int(input('Amount of the discount (in %)?'))
if discount_value > 0 and discount_value <= 99:
product.reduce_price(discount_value)
else:
print('Discount value is too low or too high')
清单 4-1
简单 if 语句
```

`if` 语句可以包含由不同条件保护的多个分支。第一个分支之后的分支以 `elif` 关键字开头，后跟一个布尔表达式和一个冒号，以及缩进的语句（当条件满足时执行）。这可以重复任意多次。对于由不同条件保护的多个语句，首先满足的条件对应的语句将执行。在这种情况下，也可以在最后定义一个 `else` 分支，如果没有任何条件满足，则执行该分支。

图 4-2 展示了所有类型的无效值都被作为单独的分支处理，并显示相应的错误消息。

![](img/527668_1_En_4_Fig2_HTML.png)

一个具有多个分支的语句的算法。流程从定义产品和读取折扣金额开始。根据不同的折扣率对组件进行区分和分支。所有分支汇聚于降低价格，流程结束。

图 4-2
具有多个分支的 if 语句

清单 4-2 展示了相应的 Python 代码。

```
product = Product('K01', 'cube', 1000)
discount_value = int(input('Amount of the discount (in %)?'))
if 0 < discount_value <= 99:
product.reduce_price(discount_value)
elif discount_value < 0:
print('Discount value is negative')
elif discount_value == 0:
print('No discount')
elif 99 < discount_value <= 100:
print('Discount value is too high')
else:
print('Price will be negative')
清单 4-2
具有多个分支的 if 语句
```

如前所述，控制结构可以相互嵌套。在清单 4-3 中，顶层 `if` 语句有一个对应于 `discount_value` 不在预期范围内的情况的分支。该分支包含一个 `if` 语句，用于检查该值是太低还是太高。

```
product = Product('K01', 'cube', 1000)
discount_value = int(input('Amount of the discount (in %)?'))
if discount_value > 0 and discount_value <= 99:
product.reduce_price(discount_value)
else:
if discount_value <= 0:
print('Discount value is too low')
else:
print('Discount value is too high')
清单 4-3
包含嵌套 if 语句的 if 语句
```



## match 语句

`match` 语句与 `if` 语句类似。主要区别在于，它通过将表达式的计算结果对象与模式进行匹配来选择要执行的分支，而不是计算布尔表达式。`match` 语句是在 Python 3.10 中引入的。该语句以 `match` 关键字开头，后跟要与模式进行比较的表达式。在冒号之后，代码块包含模式列表。在最简单的情况下，模式可以是字符串、整数、布尔值或 `None`。多个模式可以用 `|` 符号连接列出，这表示“或”连接（即，至少有一个模式必须匹配）。模式写在 `case` 关键字和冒号之间，后跟匹配成功时将执行的代码块。

模式可以包含变量名，以及后跟守卫条件（一个布尔表达式）的 `if` 关键字，该守卫条件可以引用这些变量名。这种守卫条件的表示法使得简单匹配与比较能够实用地结合，如 `if` 语句所示。还有哪些内容可以作为模式，将在“高级细节”部分详细说明。

您还可以在图 4-3 中了解其功能。在第一种情况下，`discount_value` 必须等于 0，在这种情况下，将显示“No discount”文本。在第二种情况下，`discount_value` 必须等于 1，在这种情况下，将显示“Only 1%”文本，并且价格将降低 1%。第三种情况与第二种情况类似，区别在于这里的 `discount_value` 必须等于 5 或 10，并且显示的文本会略有不同。最后一种情况包含下划线字符，这意味着它将匹配任何值。

![](img/527668_1_En_4_Fig3_HTML.png)

一个使用 match 语句的算法流程图。该过程从定义产品和读取折扣金额开始。根据不同的折扣率对组件进行区分和分支。所有分支最终汇聚到价格降低这一步，然后流程结束。

图 4-3

带有字面量的 match 语句

在代码清单 4-4 中，您可以看到一个 `match` 语句，其中可以从四种情况中选择一种。

```
product = Product('K01', 'cube', 1000)
discount_value = int(input('Amount of the discount (in %)?'))
match discount_value:
case 0:
print('No discount')
case 1:
print('Only 1%')
product.reduce_price(discount_value)
case 5|10:
print(f'{discount_value}% is reasonable')
product.reduce_price(discount_value)
case _:
print('We allow only 0%, 1%, 5% or 10% discounts')
代码清单 4-4
带有字面量的 match 语句
```

图 4-4 展示了一个带有更复杂守卫条件的类似示例。这也可以通过 `match` 语句来实现。

![](img/527668_1_En_4_Fig4_HTML.png)

一个使用守卫条件的算法流程图。该过程从定义产品和读取折扣金额开始。根据不同的折扣率对组件进行区分和分支。如果折扣在范围内，则降低价格，而其他分支则不进行降价，然后流程结束。

图 4-4

带有守卫条件的 match 语句

在代码清单 4-5 中，您可以看到固定模式与守卫条件的组合，这使得处理更复杂的情况成为可能。在第二、第三和第四种情况下，变量名 `x` 被赋值为预期在守卫条件中进行评估的整数。

```
product = Product('K01', 'cube', 1000)
discount_value = int(input('Amount of the discount (in %)?'))
match discount_value:
case 0:
print('No discount')
case x if 0 < x <= 99:
print(f'Within allowed range: {x}%')
product.reduce_price(discount_value)
case x if x <= 0:
print('Discount value is negative')
case x if 99 < x <= 100:
print('Discount value is too high')
case _:
print('Price will be negative')
代码清单 4-5
带有守卫条件的 match 语句
```



## while 语句

`while` 语句旨在重复执行一系列语句，直到满足某个条件。此类条件可以是，例如，达到某个值或发生某个特定事件。其共同特性是，你事先不知道需要重复多少次才能达到期望的结果。

图 4-5 展示了一个可以用 Python 的 `while` 语句实现的示例。

![](img/527668_1_En_4_Fig5_HTML.png)

一个简单语句的算法。该过程从定义产品和读取折扣金额开始。如果折扣值在 0 到 99 之间，则显示消息并读取折扣金额，然后重复此步骤。如果折扣为其他值，则降低价格，过程结束。

图 4-5

简单的 while 语句

在代码清单 4-6 中，重复读取折扣幅度，直到读取的值落在预期范围内。当这种情况发生时，重复将结束，并执行第 6 行。

```
product = Product('K01', 'cube', 1000)
discount_value = int(input('Amount of the discount (in %)?'))
while not 0 < discount_value <= 99:
print('Discount abount is too low or too high')
discount_value = int(input('Amount of the discount (in %)?'))
product.reduce_price(discount_value)
代码清单 4-6
简单的 while 语句
```

在前面的示例中，有两行代码用于读取数据：值在开始时总是被读取一次，第二次仅在第一次尝试未能获得满足条件的值时才会被读取。如果你只想在一个位置读取数据，则读取语句必须放在循环内部。此外，条件的求值方式必须使其值在读取之后确定。图 4-6 直观地展示了这个过程。

![](img/527668_1_En_4_Fig6_HTML.png)

一个带有状态变量的 while 语句算法。该过程从定义产品开始，并且需要读取新值 true。如果需要读取新值，则读取折扣金额。如果折扣在 0 到 99 之间，则读取新值；如果折扣为其他值，则显示消息。对于其他价格，则降低价格。

图 4-6

带有状态变量的 while 语句

在代码清单 4-7 中，循环的条件已被修改，现在它依赖于一个 `read_next` 变量。该变量最初为 true；然后，如果发现读取的值在范围内，则将其更改为 false。如果其值为 false，则下一次重复将不会运行。如果不在范围内，其值仍为 true；因此，读取操作会重复进行。

```
product = Product('K01', 'cube', 1000)
read_next = True
while read_next:
discount_value = int(input('Amount of the discount (in %)?'))
if 0 < discount_value <= 99:
read_next = False
else:
print('Discount abount is too low or too high')
product.reduce_price(discount_value)
代码清单 4-7
带有状态变量的 while 语句
```

赋值表达式（别名*海象表达式*）是在 Python 3.8 中引入的，它为前面展示的问题提供了一种优雅的解决方案。在代码清单 4-8 中，位于表达式中的折扣级别赋值守护着 `while` 循环。代码将更加透明；因此，无需在两个地方重复给出该值的语句，也无需引入新变量来延迟条件的求值。

```
product = Product('K01', 'cube', 1000)
while not 0 < (discount_value
:= int(input('Amount of the discount (in %)?'))) <= 99:
print('Discount abount is too low or too high')
product.reduce_price(discount_value)
代码清单 4-8
带有赋值表达式的 while 语句
```

请注意，赋值表达式可以在 `while` 语句、`if` 语句及类似上下文中使用，但不能在独立语句中使用（作为一种技巧，它可以以带括号的形式使用，但不推荐）。

循环可以通过 `break` 语句中断。这通常在我们希望基于另一个条件中断循环，或者循环默认无限重复时使用。可以通过使用一个始终求值为 true 的布尔表达式（例如，常量 `true`）作为条件表达式，而不是一个在执行过程中某个时刻变为 false 的实际变量，来构造一个无限重复的循环。图 4-7 展示了一个示例。

![](img/527668_1_En_4_Fig7_HTML.png)

一个作为无限循环的语句算法。该过程从定义产品和读取折扣金额开始。如果金额在 0 到 99 之间，则过程结束；如果比率是其他值，则显示消息，过程继续。

图 4-7

作为无限循环的 while 语句

代码清单 4-9 展示了此示例的 Python 代码。

```
product = Product(‘K01’, ‘cube’, 1000)
while True:
discount_value = int(input(‘Amount of the discount (in %)?’))
if 0 < discount_value <= 99:
break
else:
print(‘Discount abount is too low or too high’)
product.reduce_price(discount_value)
代码清单 4-9
作为无限循环的 while 语句
```

循环内语句的执行也可以被 `continue` 语句中断。这会中止后续语句的执行，并开始循环的新一轮迭代。这会导致重新评估循环条件，如果条件仍然为 true，则语句将再次开始执行。`continue` 语句通常用于必须跳过其余语句的情况；循环条件必须基于已更改的环境进行评估，或者用于继续一个无限循环。

图 4-8 展示了一个以此方式实现的解决方案示例。

![](img/527668_1_En_4_Fig8_HTML.png)

一个作为无限循环的语句算法。该过程从定义产品和读取折扣金额开始。如果金额在 0 到 99 之间，则过程结束；如果比率是其他值，则显示消息，过程继续。过程通过降低价格结束。

图 4-8

作为无限循环的 while 语句（第二个版本）

代码清单 4-10 展示了该示例的实现。这演示了在借助 `continue` 语句实现 `if` 分支执行后，循环如何重新开始。

```
product = Product('K01', 'cube', 1000)
while True:
discount_value = int(input('Amount of the discount (in %)?'))
if discount_value  99:
print('Discount abount is too high')
continue
break
product.reduce_price(discount_value)
代码清单 4-10
作为无限循环的 while 语句（第二个版本）
```

在 `while` 语句之后，可以有一个 `else` 关键字和一个代码块，该代码块在条件不满足时运行一次。如果循环以 `break` 语句结束，则 `else` 分支不会执行。代码清单 4-11 展示了这一点。

```
product = Product('K01', 'cube', 1000)
tries = 0
while tries < 3:
discount_value = int(input('Amount of the discount (in %)?'))
if 0 < discount_value <= 99:
break
else:
print('Discount abount is too low or too high')
tries += 1
else:
print('No more try')
discount_value = 0
product.reduce_price(discount_value)
代码清单 4-11
带有 else 分支的 while 语句
```



## for 语句

在 `for` 循环中，你可以指定一个与某个值范围（该范围甚至可以是无限的）相对应的重复操作。该语句以 `for` 关键字开头，后跟一个目标变量名；接着是 `in` 关键字，后跟一个生成值并赋给该变量的表达式；最后是一个冒号以及需要重复执行的缩进语句块。最简单且最常用的迭代器是 `range` 函数。该函数使循环按固定次数重复，目标变量名将从固定的数字范围中取值。`range` 函数可以接受一个、两个或三个整数作为参数。

*   当只有一个参数时，该数字表示重复次数（从 0 到 n-1）。
*   当有两个参数时，指定范围的起始值和结束值（从 a 到 b-1）。
*   当有三个参数时，还可以指定步长。

第 5 章将介绍在 `for` 语句中可以使用何种表达式来代替 `range` 函数。`for` 语句可以包含一个 `else` 分支，其行为与之前介绍过的类似。

接下来的示例将展示，在特定范围内，产品的价格变化是如何针对每个折扣值进行计算的。图 4-9 展示了这一行为的本质。

![](img/527668_1_En_4_Fig9_HTML.png)

固定循环次数语句的算法。该过程从读取下一个折扣金额开始。如果折扣金额可用，则定义产品、降低价格并显示新价格。该过程重复进行。如果该过程不再可用，则结束。

图 4-9

一个具有固定步数的 for 语句

代码清单 4-12 展示了一个折扣值在 0 到 9 之间变化的示例。这是通过一个只有一个参数（表示步数）的 `range` 函数实现的。在这种情况下，赋给 `discount_value` 的第一个值是 0。

```
for discount_value in range(10):
product = Product('K01', 'cube', 1000)
product.reduce_price(discount_value)
print('Cost of the product:', product.price)
代码清单 4-12
一个具有固定步数的 for 语句
```

代码清单 4-13 展示了折扣值在 1 到 10 之间变化的示例。这是通过向 `range` 函数提供两个参数实现的：第一个值和最后一个值之后的值。

```
for discount_value in range(1,11):
product = Product('K01', 'cube', 1000)
product.reduce_price(discount_value)
print('Cost of the product:', product.price)
代码清单 4-13
一个具有固定步数和范围参数的 for 语句
```

需要强调的是，在两个参数的情况下，第二个参数不是步数，而是不在该范围内的第一个数字。

代码清单 4-14 展示了折扣为 1%、3%、5%、7% 和 9% 的情况。在这种情况下，`range` 函数被调用时带有三个参数：第一个值、最后一个值之后的值以及步长。

```
for discount_value in range(1,11, 2):
product = Product('K01', 'cube', 1000)
product.reduce_price(discount_value)
print('Cost of the product:', product.price)
代码清单 4-14
一个具有固定步数和步长的 for 语句
```

需要强调的是，在两个参数的情况下，第二个参数不是步数，而是不在该范围内的第一个数字。

代码清单 4-15 展示了一个 `for` 语句的 `else` 分支的示例。它将在 `for` 循环成功遍历指定范围内的每个值后执行。如果推断出的价格被认为过低，`if` 语句将中断循环，并且 `else` 分支将不会执行。

```
TOO_LOW_PRICE = 900
for discount_value in range(10):
product = Product('K01', 'cube', 1000)
product.reduce_price(discount_value)
if product.price < TOO_LOW_PRICE:
break
print('Cost of the product:', product.price)
else:
print('All discount values are acceptable')
代码清单 4-15
一个带有 else 分支的 for 语句
```

## 异常处理

异常处理有助于单独管理错误或异常情况。因此，你不必在正常执行期间的语句之间插入错误处理部分。这有助于清晰地区分哪些语句属于正常操作，哪些属于异常或故障操作的处理。错误范围可以从“除以零”到“文件未找到”。在处理异常时，系统通过实例化一个异常对象（或者程序自身也可以创建这样的对象）来指示错误或问题的类型。

异常处理围绕四个关键字构建：在 `try` 关键字之后的代码块中，是尝试执行的代码；在 `except` 关键字之后的代码块中，是管理异常情况的语句；在 `else` 关键字之后的代码块中，包含管理非异常情况的语句；而 `finally` 关键字之后的代码块中的语句始终会执行。`except` 关键字后面可以跟一个确定异常类型的类。然后，仅当异常属于该特定类时，该分支才会执行；否则，它可以为任何异常执行。让我们从最简单的情况开始，即只存在一个 `try` 和一个 `except` 分支。

图 4-10 说明了这一概念。

![](img/527668_1_En_4_Fig10_HTML.png)

异常处理算法。该过程从读取折扣金额开始，并在之后结束。如果该值无效，则折扣值为 0，然后过程结束。

图 4-10

异常处理

在代码清单 4-16 中，读取的字符串被转换为整数。如果此转换不成功（因为字符串包含数字以外的字符），则执行异常处理块，将折扣值设置为 0。

```
try:
discount_value = int(input('Amount of the discount (in %)?'))
except ValueError as e:
print(f'Error: {e}')
discount_value = 0
代码清单 4-16
一种简单的异常处理方法
```

`except` 及其后面的代码块可以针对不同的异常类型重复出现，但必须将它们组织成更具体的类在前的方式。如果未发生异常，则执行 `else` 关键字后面的代码块。即使属于 `try` 语句的代码块被 `break`、`continue` 或 `return` 语句中断，`finally` 代码块也会运行。

代码清单 4-17 展示了一个完整的 `try` 语句。它可以有三种不同的执行路径。

*   输入一个有效的整数，对应于 `try` 的代码块无中断地执行。然后，`else` 和 `finally` 分支也按此顺序执行。
*   输入一个非整数字符串，对应于 `try` 的代码块将因 `ValueError` 异常而中止。然后，执行第一个 `except` 和 `finally` 分支。
*   解释器内部发生错误（实际上这种情况几乎不可能发生），并引发 `SystemError` 异常。然后，执行第二个 `except` 和 `finally` 分支。

```
try:
discount_value = int(input('Amount of the discount (in %)?'))
except ValueError as e:
print(f'Error converting the input: {e}')
discount_value = 0
except Exception as e:
print(f'Error: {e}')
discount_value = 0
else:
print(f'The input value is a valid integer')
finally:
print(f'The amount of discount will be {discount_value}')
代码清单 4-17
一种完整的异常处理方法
```



可以通过 `raise` 关键字后跟异常类型的实例化来触发异常。在异常处理块中，如果期望复用当前已处理的异常对象，则可以省略该实例化过程。异常对象可以从基类为 `ExceptionBase` 的类中实例化。异常可能在程序的任何位置发生，这意味着程序会在该处停止，并回退到外层代码块或调用该函数的语句块，直到找到处理该异常的位置。如果整个过程中没有找到这样的处理点，程序将退出并显示错误信息。

清单 4-18 演示了如何从函数中抛出异常。如果因任何原因无法对商品进行折扣，该函数会抛出一个异常。为了处理字符串到数字的转换错误，函数内部包含了一个异常处理块。最外层的异常处理块则位于函数调用的周围。

```
def reduce_price(product):
try:
amount = input('折扣金额（百分比）？')
discount_value = int(amount)
except ValueError as e:
raise ValueError('不是整数')
if discount_value > 0 and discount_value <= 99:
product.reduce_price(discount_value)
else:
raise ValueError('折扣金额过低或过高')
try:
product = Product('K01', 'cube', 1000)
reduce_price(product)
except ValueError as e:
print('修改失败，原因如下：', str(e))
清单 4-18
抛出异常的异常处理
```

## 上下文管理

程序中经常需要先预留某些资源，然后再释放它们。这类资源可以是打开后需要关闭的文件或网络连接。由于资源预留和释放的配对操作容易出错，上下文管理机制可以自动提供这一功能。`with` 关键字后跟创建代表待预留和释放资源的对象。在随后的代码块中，可以使用该资源；当离开该代码块时，资源会被自动关闭或释放。

清单 4-19 展示了如何打开一个用于写入的文件；离开代码块后，文件将自动关闭。

```
with open('orders.txt', 'wt') as orders_doc:
orders_doc.write('Orders:')
清单 4-19
上下文管理
```

`open` 函数接受两个参数：文件名和文件模式（`wt` 表示以文本模式写入）。它返回一个文件对象，该对象将被赋值给变量名 `orders_doc`。在第二行中，字符串 `Orders:` 将被写入已打开的文件。如果没有使用上下文管理语句，则必须在 `write` 语句之后调用方法 `order_doc.close()` 来显式关闭文件。

提示

文件对象可用于操作文件。默认情况下打开文件时，是以文本模式进行读取。文件可以以读取（用 `r` 表示）、读写（用 `+` 表示）或写入（用 `w` 表示截断现有文件、`a` 表示追加到现有文件、或 `x` 表示创建新文件）模式打开。模式决定了文件对象所期望的对象类型：在文本模式（用 `t` 表示）下，读写的是字符串；在二进制模式（用 `b` 表示）下，读写的是字节。

以下是文件对象最重要的五种方法：

- `read(n)` 方法从文件中读取 `n` 个字符或字节，如果省略参数，则读取整个文件。
- `readline()` 方法从文件中读取一行，但仅适用于以文本模式打开的文件。
- `write(v)` 方法将 `v` 写入文件。
- `seek(n)` 方法将文件中的位置更改为 `n`。
- `tell()` 方法返回文件中的当前位置。

## 递归

递归与控制结构一同介绍，因为其行为与使用 `while` 语句所能实现的效果类似；只需结合函数调用和 `if` 语句即可。在函数中，不仅可以调用其他函数，还可以调用自身。这种用法通常适用于任务可以描述为初始步骤和重复执行参数变化的步骤的情况。清单 4-20 递归地解决了以下问题：一个商品可以打九折多少次，才能使其价格低于给定的金额？计算此问题的函数必须检查商品的当前价格是否低于预期价格。如果低于，则无需再打折；如果不满足条件，则需要对打折后的价格重复这些步骤（即结果将是商品价格再降低一次）。在第二种情况下，函数使用修改后的参数调用自身。经过若干次调用后，参数中的这些修改预计会达到一个值，使得商品价格低于预期价格；因此，递归将终止。如果条件指定不当，或者步骤未能使值足够快地收敛以满足条件，则递归将在一定次数的调用后终止（允许的函数调用深度默认值通常为 1000）。

```
def how_many(single_pass_value, total_value,
actual_value=None, count=0):
print(actual_value, count)
if actual_value is None:
actual_value = single_pass_value
if actual_value>=total_value:
return count
else:
return how_many(single_pass_value, total_value,
actual_value*single_pass_value, count+1)
print(how_many(1.1, 1.5))
清单 4-20
递归
```

## 循环实践

对于 `for` 循环，在注释中解释其预期终止的原因以及循环不变量（一个布尔表达式，在执行循环时始终为真）是值得的。如清单 4-21 所示，一旦指定了可用的折扣金额，循环就会终止。在循环执行期间，可以确信如果循环没有重复更多次，折扣金额的值将处于有效范围内。这个不变量有助于理解或调试循环。

```
product = Product('K01', 'cube', 1000)
read_next = True
attempts = 0
while read_next and attempts < 3:
# 停止条件：将在 3 次尝试后终止
# 不变量：0 < discount_value <= 99
#           或 read_next
discount_value = int(input('折扣金额（百分比）？'))
if 0 < discount_value <= 99:
read_next = False
else:
print('折扣值过高/过低')
attempts += 1
product.reduce_price(discount_value)
清单 4-21
循环中的注释
```

如果不确定循环是否会终止，可以考虑引入一个计数器来指定尝试次数的上限，如清单 4-22 所示。

```
product = Product('K01', 'cube', 1000)
read_next = True
attempts = 1
while read_next:
# 停止条件：最坏情况下将在 3 次尝试后终止
# 不变量：0 < discount_value <= 99
#           或 read_next
discount_value = int(input('折扣金额（百分比）？'))
if 0 < discount_value <= 99:
read_next = False
else:
print('折扣值过高/过低')
if attempts >= 3:
raise ValueError('3 次尝试后未获得有效折扣值')
attempts += 1
product.reduce_price(discount_value)
清单 4-22
带计数器的循环
```

需要注意的是，在尝试失败后，循环通过抛出异常退出；这可以防止执行循环后的语句，该语句期望 `discount_value` 具有有效值。当然，带计数器的循环也可以用 `for` 语句来表达。

## 高级细节

本节主要以参考手册的风格描述技术细节，以及一些可能需要更多技术背景的高级概念。



### 匹配类与其他类型的模式

在类模式中，你可以指定能够匹配特定对象的模式。该模式包含类名，并在括号内指定位置参数或关键字参数。这种语法类似于对象实例化语法，但在当前情况下不会创建任何对象。此语法的唯一目的是描述预期对象属于某个特定类，并指定其预期的数据属性值。参数以关键字参数的形式列出，或者在使用位置参数的情况下，类定义中必须包含一个特殊的 `__match_args__` 类变量。该变量必须包含匹配过程中相关的属性列表及其在模式中的预期顺序。

清单 4-23 展示了 `Product` 类包含 `__match_args__` 变量，用于指定 `code`、`name` 和 `price` 属性可以按此顺序进行匹配。在第一种情况下，你期望一个对象，其所有三个属性都与模式中指定的值匹配。第二种模式匹配一个具有固定 `code` 和 `value` 属性，但 `name` 任意的对象。第三种模式匹配一个具有固定 `code` 和 `name` 属性，但 `value` 任意的对象。第四种模式在对象不满足上述任何条件，但至少包含 `K01` 代码时匹配。

```
class Product:
__match_args__ = ("code", "name", "price")
def __init__(self, code, name, price):
self.code = code
self.name = name
self.price = price
self.old_price = price
product = Product('K01', 'cube', 1000)
product.name = input('Default name?')
product.price = int(input('Default price?'))
match product:
case Product('K01', 'cube', 1000):
print('No changes')
case Product('K01', name, 1000):
print('Has new name')
case Product('K01', 'cube', value):
print('Same old name, but different price:', value)
case Product('K01', name, value):
print('Everything has changed')
清单 4-23
使用类模式的 match 语句
```

还可以使用其他类型的模式：列表和字典（这些类型将在下一章中解释）。清单 4-24 和清单 4-25 分别展示了与清单 4-23 类似但使用列表和字典的示例。

```
default_product_values = {'id': 'K01', 'name': 'cube', 'price': 1000}
default_product_values['id'] = input('Default name?')
default_product_values['name'] = int(input('Default price?'))
match default_product_values:
case {'id': 'K01', 'name': 'cube', 'price': 1000}:
print('No changes')
case {'id': 'K01', 'name': name, 'price': 1000}:
print('Has new name')
case {'id': 'K01', 'name': 'cube', 'price': value}:
print('Same old name, but different price:', value)
case {'id': 'K01', 'name': name, 'price': value}:
print('everything is changed')
清单 4-25
使用字典模式的 match 语句
```

```
default_product_values = ['K01', 'cube', 1000]
default_product_values[1] = input('Default name?')
default_product_values[2] = int(input('Default price?'))
match default_product_values:
case ['K01', 'cube', 1000]:
print('No changes')
case ['K01', name, 1000]:
print('Has new name')
case ['K01', 'cube', value]:
print('Same old name, but different price:', value)
case ['K01', name, value]:
print('everything is changed')
清单 4-24
使用列表模式的 match 语句
```

### 异常类

如前所述，异常也是对象。异常由类实例化而来，其基类是 `BaseException` 类或其派生类 `Exception`。在清单 4-26 中，定义了一个名为 `ProductcodeError` 的类，它包含两个额外的实例变量（code 和 message），用于存储错误特定信息。最后一行是必要的，用于将 `message` 实例变量设置为异常的字符串表示形式。

```
class ProductCodeError(Exception):
def __init__(self, code):
self.code = code
self.message = f'Code {code} does not exists'
super().__init__(self.message)
清单 4-26
自定义异常类
```

清单 4-26 中定义的异常类可以像清单 4-27 所示那样被引发。示例中也捕获了引发的异常。清单的最后一行演示了如何打印异常的字符串表示形式。

```
try:
raise ProductCodeError('B1')
except ProductCodeError as e:
print(f'Error: {e}')
清单 4-27
引发自定义异常
```

### 上下文管理器类

创建上下文时，必须指定一个能生成上下文管理器类的表达式。上下文管理器类包含两个特殊方法：`__entry__()` 和 `__exit__()`。前者创建上下文，后者销毁上下文。

在清单 4-28 中，定义了 `DiscountAttempt` 类，它在实例化时存储对 `Product` 类型对象的引用。当进入上下文管理的代码块时，它会保存产品对象的实例变量；当退出上下文时，它会恢复保存的值。

```
class PriceReductionTry:
def __init__(self, product):
self.product = product
def __enter__(self):
self.price = self.product.price
self.old_price = self.product.old_price
return self.product
def __exit__(self, exc_type, exc_val, exc_tb):
self.product.price = self.price
self.product.old_price = self.old_price
sub_cube = Product('T01', 'Substitute cube', 300)
with PriceReductionTry(sub_cube):
sub_cube.reduce_price(20)
print(sub_cube)
print(sub_cube)
清单 4-28
上下文管理器
```

### 字符串求值

Python 语言包含一个内置工具，用于计算以任意字符串形式存储的表达式。清单 4-29 演示了对第 1 章中介绍的表达式进行求值。它可以用于将要计算的表达式存储在配置文件或其他形式中。由于 `eval()` 可以计算任意表达式，因此应谨慎对待待计算字符串的来源，以免给运行恶意代码提供机会。

```
eval('5000 * 2 + 2000')
清单 4-29
字符串求值
```

### 活动图

活动图是 UML 标准中的工作流图。图中的活动（通常表示函数调用或操作执行）用圆角矩形表示。流程的开始和结束分别用实心圆和空心圆表示。这些元素可以用一端带有开放箭头的实线连接，表示元素的先后顺序。箭头指向时间上更晚的元素。分支用矩形表示，条件写在方括号内，并带有指向外部的箭头。



## 关键要点

*   `if` 和 `match` 语句允许你根据环境状态执行程序的不同部分。`if` 语句会计算一个布尔表达式，如果结果为真，则执行一个代码块。此外，`if` 语句可以附加任意数量的 `elif` 分支和一个 `else` 分支。`match` 语句根据模式与指定对象的匹配情况来选择分支，并且会选择包含第一个匹配模式的分支。

*   其他重要的控制结构是循环，即 `while` 语句和 `for` 语句。它们使得程序步骤的重复成为可能。`while` 语句根据布尔表达式的结果执行下一个代码块。`for` 语句需要一个表达式，该表达式定义了下一个代码块必须执行的次数以及对应的值。

*   还有一些用于特殊目的的控制结构。异常处理有助于仅在发生错误或意外情况时执行程序块。触发此类块的对象被称为*异常*，开发者可以使用带有异常对象的 `raise` 语句来指示错误或意外情况。

