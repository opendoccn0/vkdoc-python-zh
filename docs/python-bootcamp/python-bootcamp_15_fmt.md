# 8. 异常管理

编程充满乐趣。在程序执行过程中，你会不断面临挑战，也会遇到突如其来的意外。有些问题在程序执行前就能发现。例如，如果你编写了 `print("Hello)`，`PyCharm` IDE 会立即通过高亮提示你缺少右引号，从而帮你发现语法错误。这类错误很常见，但有时在初期很难用肉眼发现。因此，解析器或像 `PyCharm` 这样的 IDE 能在这些情况下为你提供帮助。发现这类错误相对容易。

还有另一类问题会在程序执行过程中出现。以下是一些典型示例：

*   整数除以 0。

*   尝试将无效字符串转换为整数。

*   预期的文件未找到，或文件根本不存在，等等。

程序员将这些异常情况称为*异常*。处理这些异常是一项具有挑战性的工作。其核心概念并不新鲜，事实上已经存在了一段时间。Python 拥有自己的一套异常，可供你直接使用。你也可以编写自定义异常来处理特定情况。本章将讨论这一主题。

## 总体理念

你可以将异常定义为在程序运行期间中断正常执行流程的事件。因此，异常处理的主要目的是处理这些错误。然而，考虑一下这种情况：你有一个包含许多小功能的大型应用程序。如果你需要在每个代码段中考虑所有可能的错误，这项任务既枯燥又重复。

让我给你举个简单的例子。假设你的应用程序执行某些计算，并定期将结果存储到磁盘上。这些操作可能会以多种方式被中断。以下是一些可能性：

*   用户提供了一个或多个无效输入。

*   在某个阶段，你遇到了不希望发生的情况，例如除以零的操作。

*   磁盘空间不足。

*   磁盘功能不完整，因此你无法保存结果。

你明白处理这些意外情况（即异常）非常重要。否则，任何这些意外情况都足以中断正常的执行流程。你将在演示 8.1 中很快看到一个示例。

为了确保应用程序的安全，假设你预先检查了所有可能的错误条件。在这种方法下，错误检测和错误处理代码将成为整个程序的重要组成部分。这些代码可能既重复又分散，因此并不可取。异常处理机制可以在这些可能性之间架起一座桥梁。

为了说明这一点，对于所讨论的示例，在高层面上，你可以考虑两种可预见的错误类型——一种用于检测计算错误，另一种用于检测磁盘错误。现在，你使用两个处理程序来处理这些情况。然后，你以这样一种方式组织代码：如果发生这些错误中的任何一个，就引用相应的错误处理程序。

**要点提示**

通常，可能导致异常的问题各不相同。例如，除以零这样的算术问题与磁盘内存不足的问题完全不同。因此，你需要使用特定的处理程序来管理相应类型的问题。

## 常用术语

Python 会创建一些称为 `exceptions` 的特殊对象来管理运行时错误。在深入探讨 Python 特定的术语之前，让我先介绍一些你在讨论异常时经常听到的通用术语。

我们说某个特定的代码块***引发***（或抛出）了一个异常。我们将响应异常的行为称为***捕获***异常。我们将处理异常的代码称为***异常处理程序***。你可以在一个程序中看到多个异常处理程序。它们帮助你捕获代码中不同类型的异常。也有可能不同的处理程序处理同一个异常，但通常它们不会存在于同一个地方。

如果你有正确的异常处理程序，你的程序将继续运行。**否则，程序可能会提前停止并崩溃**。在这些情况下，请遵循回溯信息，其中包含关于该情况的详细报告。

## Python 中的异常处理

Python 使用 `raise` 语句生成一个异常对象。一旦异常被引发，Python 会遵循常见的异常处理机制，即不再继续执行下一条语句，而是由当前的调用链搜索能够处理该情况的处理程序。如果找到这样的处理程序，它可以访问异常对象以获取更多信息。否则，程序将中止并显示错误消息。

Python 的异常处理理念与某些传统编程语言（如 C）略有不同。举例来说，开发人员可能会尝试在执行关键操作之前检查所有可能的错误，以避免运行时异常。我们将这种风格称为***三思而后行***（LBYL）。而 Python 倾向于在异常发生后处理它们。是的，这有风险。但他们鼓励你编写更简洁、更易读的代码。我们将这种方法称为***请求原谅比请求许可更容易***（EAFP）。

> *请求原谅往往比请求许可更容易。*
>
> — 格蕾丝·霍珀，美国计算机科学家

### 层次结构

Python 拥有自己的一套异常体系，并采用层次结构。在撰写本文时，Python 3.13 刚刚发布。因此，你可以从链接 [`bit.ly/python-exceptions`](http://bit.ly/python-exceptions) 获取最新的异常列表。为了避免用完整的异常列表填满页面，我更倾向于展示其中一部分，以便让你有个概念：

```
BaseException
SystemExit
...
Exception
ArithmeticError
FloatingPointError
ZeroDivisionError
AssertionError
...
ValueError
UnicodeError
...
...
```

请注意这里的缩进，这是有意为之。每个异常类型都是一个类，这些类遵循继承层次结构。这种层次结构有助于我们确定父子关系。类、对象和继承构成了面向对象编程（OOP）的核心。你可能对 OOP 还不熟悉，但别担心，这没关系。我在本书的最后部分已经包含了关于这些内容的讨论。

**要点提示**

Python 的异常处理机制遵循面向对象编程（OOP）风格。本书的第 10 章和第 11 章讨论了 OOP。你无需深入学习 OOP 就能理解本章内容。

看完上面的列表，你只需知道 `ZeroDivisionError` 是 `ArithmeticError` 的一种类型，而 `ArithmeticError` 又是 `Exception` 的一种类型。但 `SystemExit` 不是 `Exception` 类型，它是 `BaseException` 类型。你可以从 Python 文档中了解每种类型的完整含义。随着你继续阅读本章并编写程序，你会逐渐熟悉它们。

你可以通过一些现实世界的例子来更容易地理解这种层次结构。例如，你可以将“车辆”视为“公交车”和“火车”的基类。因此，当我们谈论公交车或火车时，我们知道公交车不过是车辆的一种特定类型。同样，火车也不过是车辆的一种特定类型。类似地，`ZeroDivisionError` 不过是 `ArithmeticError` 的一种特定类型。

#### 演示 8.1

让我们来考察一下当你不处理异常情况时会发生什么。相反，你将处理错误的决定留给 Python。

下面的程序期望你提供两个有效的整数。然后，它会显示除法的结果。一开始一切看起来都很好，因为你没有看到任何语法错误。让我们看看这个程序：

```
a = input("请输入被除数: ")
b = input("请输入除数: ")
c = int(a)/int(b)
print(f"a/b 的结果是 {c}")
print("程序成功完成。")
```

#### 输出

现在，针对一些有效和无效的输入来分析这个程序。如果你输入 `7` 和 `2`，一切似乎都能正常工作。以下是输出结果。

```
请输入被除数: 7
请输入除数: 2
a/b 的结果是 3.5
程序成功完成。
```

**现在，用一些不同的输入来分析这个程序。** 如果你输入 7 作为被除数，0 作为除数，应用程序会引发一个运行时错误，如下所示：

```
请输入被除数: 7
请输入除数: 0
Traceback (most recent call last):
  File "E:\MyPrograms\PythonBootcamp\chapter8\ch08_d01_exception_demo.py", line 3, in <module>
    c = int(a)/int(b)
        ~~~~~~^~~~~~~
ZeroDivisionError: division by zero
```

请注意，Python 为你生成了一个回溯信息。根据这个报告，你可以识别出在第 3 行遇到了问题。这是因为存在一个除以零的尝试。一旦引发了这个错误，Python 就不会再执行下一条语句。因此，你在这个输出中看不到“`程序成功完成。`”这一行。如输出所示，Python 将这种错误命名为 `ZeroDivisionError`。

**现在，当你传入一个无效的被除数时，再次分析这个程序。** 让我们输入 `abc` 和 `2`。由于你无法将 `abc` 转换为有效的整数，应用程序会产生一个不同的运行时错误，如下所示：

```
请输入被除数: abc
请输入除数: 2
Traceback (most recent call last):
  File "E:\MyPrograms\PythonBootcamp\chapter8\ch08_d01_exception_demo.py", line 3, in <module>
    c = int(a)/int(b)
        ~~~^^^
ValueError: invalid literal for int() with base 10: 'abc'
```

请注意，这次你看到的是 `ValueError`。同样，一旦引发了这个错误，Python 就不会再执行下一条语句。因此，你在这个输出中看不到“`程序成功完成。`”这一行。

#### 问答环节

**问 8.1 为什么我们会看到异常？**

这类问题可能由多种原因引起，例如实现了不正确的程序逻辑，或者绕过了代码中的典型漏洞。

**问 8.2 为什么你认为异常处理是一项具有挑战性的活动？**

由于你看不到语法（或解析）错误，一切看起来都很好。然而，在程序执行过程中你仍然会发现一些问题。

**作者注：** 有时，你看不到语法错误或异常。但是，程序仍然可能产生不正确的输出。这种类型的错误被称为语义错误。识别语义错误可能很棘手。在这种情况下，要找出问题，你需要通过查看程序的输出来反向推导。语义错误的例子包括：在期望字符值的地方传递了数值变量，或者遇到了竞态条件。一些开发者也把这种类型的错误当作异常来处理。

**问 8.3 内置函数会引发异常吗？**

会的。例如，请看下面的代码：

```
>>> mylist=[1,2,3,4]
>>> mylist
[1, 2, 3, 4]
>>> mylist[5]
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
    mylist[5]
    ~~~~~~^^^
IndexError: list index out of range
```

**问 8.4 是否有可能强制发生异常？**

是的，你可以使用 `raise` 语句来强制发生指定的异常。例如，如果两个变量（`x` 和 `y`）的和大于 5，以下代码段会引发一个异常：

```
x,y = 2,4
if x+y > 5:
    raise ArithmeticError("总和大于 5")
else:
    print(f"x+y 是 {x+y}")
```

**作者注：** 你可以从 Apress 网站下载 `ch08_raising_exception.py` 来验证这个程序。

### 关键要点

在本节中，我将重点介绍异常处理机制的一些关键点。你可以根据需要重新回顾这些要点：

*   当发生运行时错误时，会创建一个异常对象。它用于描述错误情况。

*   异常在程序执行期间被引发。每当出现这种情况时，用编程术语来说，就是应用程序引发（或抛出）了一个异常。

*   你可以使用 `try-except` 块来保护代码免受异常影响。将可能引发异常的代码放在 `try` 块中，并在 `except` 块中处理异常情况。

*   演示 8.1 表明，同一个程序可能产生多种异常。因此，你可能会注意到程序中一个 `try` 块后面跟着多个 `except` 块。

*   如果 `try` 块中的代码执行时没有发生异常，程序控制流将跳过 `except` 块。

*   当某个特定的 `except` 块处理了一个异常时，我们通常说该 `except` 块捕获了该异常。

*   你需要为所有可能的异常做好准备。例如，假设在某个程序中，你可能有一段代码用于处理 `ZeroDivisionError`，但没有 `except` 块来处理 `ValueError`。在这种情况下，如果 `ValueError` 在 `try` 块内部发生，你的程序就会提前终止。

*   当异常发生时，Python 会向你显示一份错误报告。你可以利用这份报告来了解错误的位置及其详细信息。

*   `try...except` 语句可以有一个可选的 `else` 子句。如果存在该子句，它必须放在所有 `except` 子句之后。通常，它有助于编写简洁的 `try` 块。

*   不过，如果你有 C#或 Java 背景，有个好消息！你也可以使用 `finally` 块来执行清理操作。

别担心！我们将逐一探讨所有这些可能性。

#### 问答环节

**问 8.5 else 块在异常处理中如何帮助我？**

如前所述，它有助于你编写简洁的 `try` 块。稍后你将看到具体的实现。现在，你可以参考官方文档（参见[8. 处理异常 – Python 3.13.3 文档](https://docs.python.org/3/tutorial/errors.html)），其中指出：

> *使用 else 子句比向 try 子句添加额外代码更好，因为它可以避免意外捕获并非由 try...except 语句保护的代码所引发的异常。*

### 使用 try-catch-finally

在接下来的演示中，你将看到 `try`、`except` 和 `finally` 块的使用。**该程序是演示 8.1 的修改版本。** 因此，它要求你在显示除法结果之前提供两个有效的整数。同样，我们将通过提供有效和无效的输入来讨论该程序。

#### 演示 8.2

以下是完整的程序：

```
print("以下程序可以处理两种不同的错误。")
a = input("请输入被除数：")
b = input("请输入除数：")
try:
    result = int(a) / int(b)
    print(f"除法的结果是：{result}")
except ZeroDivisionError as e:
    print("输入无效！你的除数变成了零！")
    print(f"错误详情：{e}")
except ValueError as e:
    print("输入无效！下次请提供正确的输入！")
    print(f"错误详情：{e}")
finally:
    print("程序成功完成。")
```

#### 输出

如果你提供有效的输入，例如 `7` 和 `2`，一切似乎都运行正常。以下是输出：

```
以下程序可以处理两种不同的错误。
请输入被除数：7
请输入除数：2
除法的结果是：3.5
程序成功完成。
```

现在让我们输入 7 和 0。由于除法操作前除数为 0，应用程序会引发一个异常（`ZeroDivisionError`），但你已经使用 `except` 块处理了这种情况。以下是输出：

```
以下程序可以处理两种不同的错误。
请输入被除数：7
请输入除数：0
输入无效！你的除数变成了零！
错误详情：division by zero
程序成功完成。
```

请注意，这次程序正常结束。你还会在输出中看到“`程序成功完成`”这一行。**这是因为这行代码本应在所有情况下都执行。** 这就是为什么 `finally` 块通常包含清理操作、应用程序关闭消息等。

注意要点

你可能还会注意到，你可以使用 `except` 块打印一些自定义消息，而不是显示详细的错误报告。这样做可以为你的应用程序提供更好的安全性。因为你不会泄露重要的细节，比如程序文件名、文件位置等。熟练的黑客可能会利用这些信息进行非法活动。

**现在，当你传入一个无效的除数，例如 'abc' 时，再次分析该程序。** 这会导致引发 `ValueError`。不过，这种情况在另一个 `except` 块中得到了处理。以下是输出：

```
以下程序可以处理两种不同的错误。
请输入被除数：5
请输入除数：abc
输入无效！下次请提供正确的输入！
错误详情：invalid literal for int() with base 10: 'abc'
程序成功完成。
```

同样，由于程序正常结束，你可以在输出中看到“`程序成功完成`”这一行。再次，你通过不泄露文件的重要细节，成功地阻止了熟练的攻击者。

#### 问答环节

**问 8.6 我理解你使用 except 块隐藏了错误详情。但是，在这个演示中，如果我想查看回溯信息，我该如何看到呢？**

在这个演示中，如果你不处理异常情况，你就会看到回溯信息。例如，如果你不处理 `ZeroDivisionError` 并且传入了除数 0，你就会看到回溯信息。然而，在使用 `except` 块时，你也可以显示它。例如，让我们导入 `traceback` 模块并按如下方式修改 `except` 块：

```
except ZeroDivisionError as e:
    print("输入无效！你的除数变成了零！")
    print(f"错误详情：{e}")
    print(traceback.print_exc())
```

这次，如果你传入 0 作为除数，你可以再次看到回溯信息。以下是一个示例：

```
以下程序可以处理两种不同的错误。
请输入被除数：7
请输入除数：0
输入无效！你的除数变成了零！
错误详情：division by zero
Traceback (most recent call last):
  File "E:\MyPrograms\PythonBootcamp\chapter8\ch08_d02_modified_demo1.py", line 6, in <module>
    result = int(a) / int(b)
             ~~~~~~~^~~~~~~~
ZeroDivisionError: division by zero
None
程序成功完成。
```

### 使用 else 块

请注意前一个程序中的逻辑，并再次考虑除法运算。你明白，如果在除法运算期间发生运行时错误，程序不会打印结果。这个逻辑是正确的，但你可以美化你的代码。更好的做法是将除法的结果放在一个 `else` 块中。它可以显示 `try` 块中的代码是否能顺利通过。作为下一步，程序控制权会进入 `else` 块。因此，在这个例子中，我将 `print(f"The result of the division is: {result}")` 这行代码移到了 `else` 块中。

### 演示 8.3

以下是完整的演示，关键更改以粗体显示：

```python
print("The following program can handle two different errors.")
a = input("Enter the dividend: ")
b = input("Enter the divisor: ")
try:
    result = int(a) / int(b)
except ZeroDivisionError as e:
    print("Invalid input! Your divisor becomes zero!")
    print(f"Error details: {e}")
except ValueError as e:
    print("Invalid input! Provide a correct input next time!")
    print(f"Error details: {e}")
else:
    print(f"The result of the division is: {result}")
finally:
    print("The program completes successfully.")
```

### 输出

如果你使用（在演示 8.2 中使用的）不同输入来测试这个修改后的程序，你会注意到相同的行为。

### 要点记忆

当你假设某段特定代码可能引发运行时错误或异常时，你将这段代码放入 `try` 块中。为了处理特定的运行时错误，你放置一个相应的 `except` 块来处理该错误，打印用户友好的消息，并抑制重要细节以防止恶意攻击。最后，如果有依赖于 `try` 块成功完成的代码，你将它们放入 `else` 块中。简而言之，记住这些信息，你可以设计一个 `try-except-else` 块。

### 问答环节

**问 8.7 `else` 块与 `finally` 块有何不同？**

如果 `try` 块没有引发任何异常，则执行 `else` 块。你希望使用此块将“成功执行”逻辑与“潜在错误”逻辑和“清理”逻辑分开。相反，`finally` 块总是执行。因此，你将清理代码放在 `finally` 块中。

### 使用 `pass` 语句

如果需要，你可以隐藏异常细节并允许程序静默失败。你可以这样做，给用户一种一切正常的印象。

为了说明这一点，接下来的程序计算两个有效数字的总和。如果用户输入任何无效输入，你会捕获异常，但通过使用 `pass` 语句静默地跳过异常细节。

#### 演示 8.4

以下演示描述了这样一个场景：

```python
total = 0  #default value
try:
    a = float(first_input)
    b = float(second_input)
except ValueError as e:
    pass
else:
    total = a + b
    print(f"The sum of numbers: {total}")
finally:
    print("The program completes successfully.")
```

#### 输出

如果你提供有效的输入，例如 25.5 和 12，一切似乎都能正常工作。以下是输出：

```
This program prints the sum of two valid numbers.
Enter a valid number: 25.5
Enter another valid number: 12
The sum of numbers: 37.5
The program completes successfully.
```

现在让我们输入 27 和 `abc`。以下是输出：

```
This program prints the sum of two valid numbers.
Enter a valid number: 27
Enter another valid number: abc
The program completes successfully.
```

#### 分析

请注意，之前的输出没有显示总和。程序逻辑告诉我们，如果 `try` 块内一切顺利，我们会在 `else` 块内计算有效数字的总和。但这里并非如此，因为你提供了一个字符串 `abc`，它无法被转换为有效的浮点数。

### 安排多个 `except` 块

在一个程序中，你可能会预期不同的错误，并用相应的 `except` 块来防范它们。但你不可能预先预料到所有情况。因此，你可能希望有一个通用的 `except` 块来处理其余的特殊情况。例如，在演示 8.2 中，你处理了 `ZeroDivisionError` 和 `ValueError`，但如果你的程序中发生了不同的异常会怎样？在这种情况下，你可以使用一个通用的 `except` 块来捕获其余的错误。下面是一个示例，我在所有预期的 `except` 块之后捕获了**所有内置的非系统退出异常**，如下所示：

```python
try:
    # Some code
except ZeroDivisionError as e:
    print(f"Error details:{e}")
except ValueError as e:
    print(f"Error details:{e}")
except Exception as e:
    print(f"Error details:{e}")
```

这种安排很重要。如果你在特定的 `except` 块之前放置了一个更通用或更宽泛的 `except` 块，你的代码将**不会**到达特定的 `except` 块。就像如果你已经认出了一辆公交车，你就不需要再去测试它是否是一辆车了。

#### 问答环节

**问 8.8 “如果你在特定的 `except` 块之前放置了一个更通用或更宽泛的 `except` 块，你的代码将无法执行到特定的 `except` 块。” 你能举个例子吗？**

让我们执行以下程序，其中 `except` 块的排列顺序是不正确的：

```python
print("以下程序可以处理非系统退出的异常。")
a = input("请输入被除数：")
b = input("请输入除数：")
try:
    result = int(a) / int(b)
# except 块的错误排列顺序
except Exception as e:
    print(f"发生了意外错误。错误详情：{e}")
except ZeroDivisionError as e:
    print("输入无效！你的除数为零！")
    print(f"错误详情：{e}")
except ValueError as e:
    print("输入无效！下次请提供正确的输入！")
    print(f"错误详情：{e}")
# except Exception as e:
#     print(f"发生了意外错误。错误详情：{e}")
else:
    print(f"除法的结果是：{result}")
finally:
    print("程序成功执行完毕。")
```

让我们用输入 7 和 0 来运行这个程序。输出如下：

```
以下程序可以处理非系统退出的异常。
请输入被除数：7
请输入除数：0
发生了意外错误。错误详情：division by zero
程序成功执行完毕。
```

让我们再次执行这个程序，但这次你输入 5 和 `abc`。输出如下：

```
以下程序可以处理非系统退出的异常。
请输入被除数：5
请输入除数：abc
发生了意外错误。错误详情：invalid literal for int() with base 10: 'abc'
程序成功执行完毕。
```

在这两种情况下，程序都正常终止了。然而，你在输出中看到的不是像“`输入无效！你的除数为零！`”或“`输入无效！下次请提供正确的输入！`”这样的具体错误信息，而是一条通用信息“**发生了意外错误...**”。这是因为顶层的 `except` 块能够处理这两种错误。所以，如果你想看到那些具体的错误信息，你需要正确地排列 `except` 块的顺序。例如，下面是一个正确的排列顺序：

```python
except ZeroDivisionError as e:
    print("输入无效！你的除数为零！")
    print(f"错误详情：{e}")
except ValueError as e:
    print("输入无效！下次请提供正确的输入！")
    print(f"错误详情：{e}")
except Exception as e:
    print(f"发生了意外错误。错误详情：{e}")
```

**作者注：** 你可以从 Apress 网站下载文件 `ch08_arranging_multiple_except_blocks.py` 来查看完整的程序。

**要点记忆**

当你处理多个`except`块时，你需要首先放置更具体的`except`块。换句话说，你应该按照从最具体到最通用的顺序来排列`except`块。

**问 8.9 我可以创建自定义异常吗？**

可以。由于我还没有讨论类和继承，所以这里暂不展开讨论。在线链接 [`https://docs.python.org/3/tutorial/errors.html#user-defined-exceptions`](https://docs.python.org/3/tutorial/errors.html%2523user-defined-exceptions) 提供了一些关于使用用户自定义异常的有用指南。让我列出其中重要的几点：

*   你应该从`Exception`类派生你的异常类。

*   你应该保持简单。

*   在命名异常时，你应该使用后缀“**Error**”，类似于内置异常。

为了说明，让我演示一个简单的程序如下（一旦你理解了第 11 章中讨论的继承，这个程序对你来说应该会非常简单）。

#### 演示 8.5

以下程序要求用户输入。为了使示例简短明了，我假设用户需要提供一个小于或等于 100 的整数。否则，程序会引发一个名为`GreaterThan100Error`的自定义异常。在上一章中，你学习了如何将程序作为主程序执行。在实现这个程序时，让我们也再次复习一下这个概念。以下是完整的演示。

```python
# 以下示例使用了自定义异常
class GreaterThan100Error(Exception):
    """ 这是一个自定义异常。"""
    pass

def test_custom_exception():
    try:
        usr_input = float(input("请输入一个小于 100 的数字："))
        if usr_input >= 100:
            raise GreaterThan100Error(f"输入 {usr_input} 不小于 100。")
    except GreaterThan100Error as e:
        print(f"自定义异常被触发：{e}")
    except ValueError as e:
        print(f"错误详情：{e}")
    else:
        print(f"做得好。你输入了：{usr_input}")

if __name__=="__main__":
    test_custom_exception()
```

#### 输出

以下是用户输入一个小于 100 的数字时的示例输出：

```
请输入一个小于 100 的数字：75.7
做得好。你输入了：75.7
```

以下是另一个示例输出。这次用户输入了一个大于 100 的整数：

```
请输入一个小于 100 的数字：721
自定义异常被触发：输入 721.0 不小于 100。
```

以下是另一个示例输出。这次用户没有输入数字：

```
请输入一个小于 100 的数字：abc
错误详情：could not convert string to float: 'abc'
```

希望你喜欢这一章。现在是做练习和项目的时候了。

## 总结

本章详细讨论了异常处理。简而言之，它回答了以下问题：

*   如何在 Python 编程中处理异常？

*   如何使用`try`、`except`和`finally`块？

*   `else`块如何帮助你编写简洁的`try`块？

*   如何在你的代码中使用自定义异常？

*   如何使用`pass`语句？

*   应该如何排列多个`except`块？

## 练习 8

**E8.1 预测执行以下代码时的输出：**

```python
try:
    result = 15/0
except ArithmeticError:
    print("捕获到 ArithmeticError。你的除数为零。")
except ZeroDivisionError:
    print("捕获到 ZeroDivisionError。除数为零。")
```

**E8.2 你能执行以下程序吗？**

```python
print("以下程序可以处理两种不同的错误。")
a = input("请输入被除数：")
b = input("请输入除数：")
try:
    result = int(a) / int(b)
except (ZeroDivisionError,ValueError) as e:
    print(f"错误详情：{e}")
else:
    print(f"除法的结果是：{result}")
finally:
    print("程序成功执行完毕。")
```

**E8.3 预测以下程序的输出：**

```python
try:
    raise BaseException("触发了 BaseException。")
except Exception as e:
    print("捕获到 BaseException")
```

**E8.4 编写一个程序，要求你持续输入有效的整数。但是，即使用户提供了无效输入，程序也应该继续运行。用户可以输入“q”来退出程序。程序必须评估每次输入并同时显示结果。**

### 练习 8 参考答案

以下是一份示例解答集。

#### E8.1

你将看到如下输出：

```
Caught the ArithmeticError.Your divisor is zero.
```

**解释：** `ArithmeticError` 是一个内置异常。当代码引发算术错误时，它可以处理这些异常。内置异常 [`ZeroDivisionError`](https://docs.python.org/3/library/exceptions.html%2523ZeroDivisionError)、`OverflowError` 和 [`FloatingPointError`](https://docs.python.org/3/library/exceptions.html%2523FloatingPointError) 都是 `ArithmeticError` 的子类。

由于我将 `ArithmeticError` 放在了 `ZeroDivisionError` 之前，程序在 `ArithmeticError` 块中捕获了错误。如果你调换这些 `except` 块的顺序，你会看到不同的输出：

```
Caught ZeroDivisionError.The divisor is zero.
```

我已经向你展示了如何在代码中排列多个 `except` 块。你可以重新阅读那一节内容。

#### E8.2

是的，这是一个有效的程序，它使用单个 `except` 块来处理 `ZeroDivisionError` 和 `ValueError`。

#### E8.3

这个 `except` 块无法捕获异常。这是因为 `BaseException` 是 `Exception` 的父类。以下是一个示例输出：

```
Traceback (most recent call last):
  File "E:\MyPrograms\PythonBootcamp\chapter8\ch08_e03.py", line 2, in 
    raise BaseException("BaseException raised.")
BaseException: BaseException raised.
```

#### E8.4

以下是一个示例程序：

```python
print("Exercise-8.4")

def test_input():
    flag = True
    while flag:
        user_input = input("Keep entering integers. (Type q to quit):")
        if user_input == 'q':
            break
        try:
            display_input = int(user_input)
        except Exception as e:
            print(f"Invalid input: {e}")
        else:
            print(f"Correct. You entered:{display_input}")

    # This statement is placed outside the while loop
    print("End of the exercise.")

if __name__=="__main__":
    test_input()
```

以下是一个示例输出：

```
Exercise-8.4
Keep entering integers. (Type q to quit):3
Correct. You entered:3
Keep entering integers. (Type q to quit):5.7
Invalid input: invalid literal for int() with base 10: '5.7'
Keep entering integers. (Type q to quit):abc
Invalid input: invalid literal for int() with base 10: 'abc'
Keep entering integers. (Type q to quit):105
Correct. You entered:105
Keep entering integers. (Type q to quit):q
End of the exercise.
```

## 案例研究

是时候进行案例研究了。**我希望你不要尝试实现一个新的案例，而是更新之前所有的实现，加入异常处理机制。** 首先，你可以尝试实现以下内容。

### CS8.1 问题描述

在 CS7.1 中，你制作了一个执行基本运算的计算器：加法、减法、乘法和除法。在那里，你保护了应用程序免受无效运算符的影响。现在你已经学习了异常处理。所以我希望你利用这些知识做出更好的实现。

你明白，对于有效输入，输出不应改变。但对于无效输入，应用程序应引发异常。让我给你三个示例输出，以便更好地理解。

以下是**用例 1**。用户输入了一个无效数字。由于数字无效，你无需询问运算符。在这种情况下，你可以立即报告问题：

```
=========================
This is a simple calculator.
It supports the following operations:
i) Addition
ii) Subtraction
iii) Multiplication and
iv) Division.
=========================
Enter the first number:23
Enter the next number:asc
Invalid input.Details: could not convert string to float: 'asc'
```

以下是**用例 2**。用户输入了一个无效运算符：

```
# 顶层输出没有变化。此处省略以避免重复。
=========================
Enter the first number:12.5
Enter the next number:3
Enter an operator(+,-,*,/): >?
Error details: Invalid operator.
```

以下是**用例 3**。用户尝试执行无效操作：

```
# 顶层输出没有变化。此处省略以避免重复。
=========================
Enter the first number:27.3
Enter the next number:0
Enter an operator(+,-,*,/): /
Invalid Operation.Details: float division by zero
```

## 示例实现

让我们看看案例研究的示例实现。

### CS8.1 实现

以下是 CS8.1 的解答。你可以将其视为 CS7.1 的改进版，因为它能报告更广泛的无效输入。

以下是 CS7.1 的一个改进且组织良好的解答。初始部分未显示以避免重复。这次，你将看到 `try...except` 语句的使用。让我用粗体展示关键变化：

```python
# 即你在 CS7.1 实现中看到的初始部分没有变化
def main():
    """
    这是顶层函数。
    它调用 compute() 函数。
    """
    try:
        usr_input1 = input("Enter the first number: ")
        first_number = float(usr_input1)
        usr_input2 = input("Enter the next number: ")
        second_number = float(usr_input2)
        usr_opr = input("Enter an operator(+,-,*,/): ")
        if usr_opr not in valid_operators:
            raise Exception("Invalid operator.")
        compute(first_number, usr_opr, second_number)
    except ZeroDivisionError as e:
        print(f"Invalid Operation.Details: {e}")
    except ValueError as e:
        print(f"Invalid input.Details: {e}")
    except Exception as e:
        print(f"Error details: {e}")

if __name__ == "__main__":
    main()
```

**注意** 请从 Apress 网站下载 **ch08_cs01.py** 以查看完整实现。