# 文件：python/ruff-ecosystem/ruff_ecosystem/cli.py
def excepthook(type, value, tb):
    if hasattr(sys, "ps1") or not sys.stderr.isatty():
        # 我们处于交互模式或没有连接到终端，因此调用默认处理
        sys.__excepthook__(type, value, tb)
    else:
        import pdb
        import traceback
        traceback.print_exception(type, value, tb)
        print()
        pdb.post_mortem(tb)

def entrypoint():
    args = parse_args()
    if args.pdb:
        sys.excepthook = excepthook
    if args.verbose:
        logging.basicConfig(level=logging.DEBUG)
    else:
        logging.basicConfig(level=logging.INFO)
```

该片段的工作原理如下：

*   在 `entrypoint` 函数中，条件性地将自定义 `excepthook` 设置为 `sys.excepthook = excepthook`。

*   `excepthook` 检查程序是否处于交互模式（`hasattr(sys, "ps1")`）或标准错误是否未连接到终端（`not sys.stderr.isatty()`）。在这些情况下，它回退到使用 `sys.__excepthook__` 的默认异常处理行为。

*   如果程序不是交互模式且 stderr 连接到终端，它提供增强的异常处理：
    *   它导入 `pdb`（Python Debugger）和 `traceback` 模块。

    *   使用 `traceback.print_exception` 打印异常跟踪信息。

    *   然后使用 `pdb.post_mortem(tb)` 启动一个事后调试会话。

## 零成本异常

在编程中，“零成本”通常意味着当该功能未被使用时不会增加任何开销。Python 3.11 引入了对异常处理的一个重大性能提升，称为“零成本异常”。此功能使 Python 中的异常处理更加高效，尤其是在不抛出异常的代码中。让我们深入了解这意味着什么以及为什么它很重要。

当处理异常时，在 Python 3.11 及更高版本中，我们可以期待以下事情：

1.  *无（显著）性能损失*：不抛出异常的代码现在运行速度与完全没有异常处理一样快。

2.  *更快的正常执行*：当没有异常发生时，try–except 块的存在不再会减慢其内部代码的执行速度。

传统上，在 Python 中设置异常处理的开销可能会影响性能，即使实际上没有抛出异常。这是由于需要维护额外的状态和堆栈帧来管理潜在的异常。

在 Python 中，处理潜在错误的两种常见编程风格是“先检查后跳”（LBYL）和“请求原谅比请求许可更容易”（EAFP）。LBYL 涉及在执行操作之前检查可能导致错误的条件，通常使用 `if` 语句。例如，在访问字典键之前，我们可能会检查该键是否存在。另一方面，EAFP 接受使用异常处理，其中我们直接执行操作并处理出现的任何异常。

随着 Python 高效的异常处理，尤其是在引入零成本异常之后，EAFP 风格变得更加吸引人。它通常会导致更清晰、更易于阅读的代码，而现在，有了零成本异常，当没有异常发生时，它不会带来性能损失。这种改进加强了 Python 在许多情况下更喜欢 EAFP 的哲学，因为它与 Python 的目标——编写清晰、表达力强的代码而不牺牲性能——相吻合。然而，LBYL 和 EAFP 之间的选择仍然取决于具体上下文和开发者对每种风格在特定情况下使代码更易于阅读和维护的判断。

## 结论

在本章中，我们探讨了 Python 中的异常处理领域，并研究了诸如内置异常、异常链、基类、跟踪信息和创建自定义异常等概念。通过利用 Python 丰富的异常处理机制，我们可以确保我们的程序具有弹性，提供有意义的错误消息，即使在出现错误的情况下也能保持流畅的用户体验。通过谨慎实现 try–except 块、使用特定的异常类以及在必要时创建自定义异常，我们可以构建既对用户友好又对开发者友好的库和应用程序。

# 6. 函数和 Functools

在上一章中，我们探讨了 Python 如何使用异常和跟踪信息处理错误，帮助我们编写更安全、更可预测的代码。

现在，我们将重点转向函数——任何 Python 程序的核心构建块。函数允许我们将复杂逻辑分解成更小、可重用的部分，使我们的代码更容易理解和维护。在本章中，我们将探讨 Python 函数的工作原理，从定义到调用，并涵盖函数行为，如默认参数、闭包和变量作用域。我们还将深入了解 `functools` 模块，它提供了增强、包装和更有效地操作函数的工具。

## 位置参数和关键字参数

在调用函数时，可以通过位置参数或关键字参数传递参数。关键字参数允许我们通过显式指定参数名称来传递参数，而不管它们在函数定义中的顺序如何。这可以提高代码的可读性。我们可以限制参数传递为仅位置或仅关键字。

### 仅位置参数

仅位置参数通过在函数定义中所有位置参数之后放置一个 `/` 符号来指定。在 `/` 之前的参数必须按位置提供。

```
def greet(name, /, greeting):
    return f"{greeting}, {name}!"
print(greet("Alice", greeting="Hello"))
```

在这个函数中，参数 `name` 必须按位置提供，而参数 `greeting` 可以按位置或关键字提供。

这些参数应用于以下情况：

*   参数的含义从上下文中很清楚，参数名称不会增加代码的可读性价值。

*   函数参数的名称仅用于内部。

### 仅关键字参数

仅关键字参数通过在函数参数中使用 `*` 符号来指定，这强制任何跟在它后面的参数都必须作为关键字参数提供。

```
def greet(*, name, greeting):
    return f"{greeting}, {name}!"
print(greet(name="Alice", greeting="Hello"))
```

在这里，`name` 和 `greeting` 都必须按名称指定，并且不能作为位置参数传递。

这些参数应用于以下情况：

*   函数复杂且具有大量参数；因此，可读性是一个问题。

*   函数执行关键的业务逻辑操作，最好让调用者明确知道他们正在传递的参数，以避免混淆。

## Python 中的参数传递模型

Python 使用名为“按赋值传递”或“按对象引用传递”的模型进行参数传递。



### 传递不可变对象

当一个不可变对象（如整数、浮点数、元组或字符串）传递给函数时，该函数内部对该对象所做的任何更改都不会影响函数外部的原始对象。

```
def modify(x):
    x = 15
    print("Inside modify():", x)
a = 10
modify(a)
print("Outside modify():", a)
""" 输出：
Inside modify(): 15
Outside modify(): 10
"""
```

外部作用域中的变量 `a` 保持不变。

### 传递可变对象

当传递一个可变对象（如列表、字典或集合）时，函数接收对该同一对象的引用。

```
def modify(lst):
    lst.append(4)
    print("Inside modify():", lst)
my_list = [1, 2, 3]
modify(my_list)
print("Outside modify():", my_list)
""" 输出：
Inside modify(): [1, 2, 3, 4]
Outside modify(): [1, 2, 3, 4]
"""
```

在此例中，函数内部对 `my_list` 的更改也影响了函数外部的 `my_list`。

Python 中传递参数的行为与该语言中正常赋值语句的行为一致（因此称为按值传递）。

## 参数解包和解包

参数解包允许函数从序列（如列表或元组）或字典中动态接收参数。

### 参数解包

我们可以使用 `*` 操作符将序列（如列表或元组）解包为函数的位置参数。

```
def add(a, b, c):
    return a + b + c
numbers = [1, 2, 3]
print(add(*numbers))  # 输出：6
```

在此示例中，列表 `numbers` 被解包到函数 `add` 中。列表的每个元素对应于函数的一个参数。

`**` 操作符允许我们将字典解包为函数的关键字参数。键必须与函数的参数名称匹配。

```
def describe_pet(name, species):
    print(f"{name} is a {species}.")
pet_info = {"name": "Baxter", "species": "dog"}
describe_pet(**pet_info)
