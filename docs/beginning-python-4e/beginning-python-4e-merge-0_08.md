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

