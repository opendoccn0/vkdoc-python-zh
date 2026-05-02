# 不要遍历类似字符串对象：
try: nested + ''
except TypeError: pass
else: raise TypeError
for sublist in nested:
for element in flatten(sublist):
yield element
except TypeError:
yield nested
```

正如你所见，如果表达式`nested + ''`引发`TypeError`，则会被忽略；然而，如果表达式没有引发`TypeError`，则内层`try`语句的`else`子句会引发它自己的`TypeError`。这会导致类似字符串对象以原样产生（在外层`except`子句中）。明白了吗？

这里有一个示例来演示这个版本也可以处理字符串：

```
>>> list(flatten(['foo', ['bar', ['baz']]]))
['foo', 'bar', 'baz']
```

请注意，这里没有进行类型检查。我不测试`nested`是否是字符串，只测试它是否表现得像字符串（即它可以与字符串连接）。这个测试的一个自然替代方案是使用`isinstance`与字符串和类似字符串对象的某个抽象超类，但不幸的是，没有这样的标准类。并且对`str`的类型检查甚至对`UserString`也不起作用！

### 生成器概述

如果你到目前为止已经跟随了这些示例，你或多或少知道如何使用生成器。你已经看到，生成器是一个包含关键字`yield`的函数。当它被调用时，函数体中的代码不会执行。相反，返回一个迭代器。每次请求一个值时，生成器中的代码会执行，直到遇到`yield`或`return`。`yield`意味着应该产生一个值。`return`意味着生成器应该停止执行（不产生更多值；`return`只能在生成器内部使用时无参数调用）。

换句话说，生成器由两个独立的组件组成：*生成器函数*和*生成器迭代器*。生成器函数是由包含`yield`的`def`语句定义的。生成器迭代器是这个函数返回的。在不太精确的术语中，这两个实体通常被当作一个整体，统称为*生成器*。

```
>>> def simple_generator():
yield 1
...
>>> simple_generator

>>> simple_generator()
```

生成器函数返回的迭代器可以像任何其他迭代器一样使用。



### 生成器方法

我们可以在生成器开始运行后，通过生成器和“外部世界”之间的通信通道向生成器提供值，以下有两个端点：

*   外部世界可以访问生成器上的一个名为 `send` 的方法，它的工作方式与 `next` 类似，但只接受一个参数（要发送的“消息”——一个任意对象）。

*   在暂停的生成器内部，`yield` 现在可以用作一个 *表达式*，而不是一个 *语句*。换句话说，当生成器被恢复时，`yield` 返回一个值——通过 `send` 从外部发送的值。如果使用 `next`，则 `yield` 返回 `None`。

请注意，使用 `send`（而不是 `next`）只有在生成器被暂停后（即，在它遇到第一个 `yield` 之后）才有意义。如果你需要在之前向生成器提供一些信息，你可以简单地使用生成器函数的参数。

提示

如果你 *真的* 想在刚启动的生成器上使用 `send`，你可以用 `None` 作为其参数。

以下是一个相当愚蠢的示例，说明了这种机制：

```
def repeater(value):
while True:
new = (yield value)
if new is not None: value = new
```

以下是一个使用示例：

```
>>> r = repeater(42)
>>> next(r)

>>> r.send("Hello, world!")
"Hello, world!"
```

请注意 `yield` 表达式周围的括号。虽然在某些情况下不是必需的，但为了安全起见，如果你以某种方式使用返回值，最好始终将 `yield` 表达式放在括号中。

生成器还有两个其他方法。

*   `throw` 方法（使用异常类型、可选值和跟踪对象调用）用于在生成器内部（在 `yield` 表达式处）引发异常。

*   `close` 方法（不带参数调用）用于停止生成器。

`close` 方法（在需要时由 Python 垃圾收集器调用）也是基于异常的。它在 `yield` 点引发 `GeneratorExit` 异常，因此如果你想在生成器中添加一些清理代码，你可以将你的 `yield` 包裹在 `try`/`finally` 语句中。如果你愿意，你也可以捕获 `GeneratorExit` 异常，但然后你必须重新引发它（可能是在清理一些之后），引发另一个异常，或者简单地返回。在调用 `close` 之后尝试从生成器中产生值将导致 `RuntimeError`。

提示

有关生成器方法及其如何将生成器转换为简单的 *协程* 的更多信息，请参阅 PEP 342 ([`www.python.org/dev/peps/pep-0342/`](http://www.python.org/dev/peps/pep-0342/))。

### 模拟生成器

如果你需要使用较旧的 Python 版本，生成器是不可用的。以下是一个使用普通函数模拟生成器的简单方法。

从生成器的代码开始，首先在函数体开始处插入以下行：

```
result = []
```

如果代码已经使用了 `result` 这个名字，你应该想出一个其他的。（使用一个更具描述性的名字可能是个好主意。）然后替换所有这种形式的行：

```
yield some_expression
```

`with this:`

```
result.append(some_expression)
```

最后，在函数的末尾添加以下行：

```
return result
```

虽然这可能不适用于所有生成器，但它适用于大多数。（例如，它无法处理无限生成器，因为当然它们不能将它们的值放入一个列表中。）

以下是 `flatten` 生成器重写为普通函数的示例：

```
def flatten(nested):
result = []
try:
