# 这避免了当它们被添加到各种 CheckedList & CheckedDict 集合时出错。
parent_check = type(RTStruct).__instancecheck__
if parent_check(cls, inst):
return True
return type(inst) in (OverflowBarier, SerializationError)
def __subclasscheck__(cls, subcls):
parent_check = type(RTStruct).__subclasscheck__
if parent_check(cls, subcls):
return True
return subcls in (OverflowBarier, SerializationError)
```

在这里，`__subclasscheck__` 首先执行基于父类的标准 `issubclass` 检查。如果标准检查没有将 `subcls` 识别为 `cls` 的子类，该方法随后检查 `subcls` 是否是两个特定类之一：`OverflowBarier` 和 `SerializationError`。如果 `subcls` 是这两个类之一，则方法返回 `True`；否则，它返回 `False`。在这里，检查被定制为在执行子类检查时允许对象表现得像它们是两个类（OverflowBarier 和 SerializationError）的子类。

这两个方法（`__subclasscheck__` 和 `__instancecheck__`）通常在元类上定义，因为它们允许控制类（或从它继承的类的实例）的检查方式。

## 结论

在本章中，我们看到了各种 dunder 方法的实现示例，这些方法可以修改对象的行为：

*   `__str__` 和 `__repr__`：提供对象的具有意义的字符串表示

*   `__add__`：使对象之间的加法操作具有自定义行为

*   `__eq__`：定义了两个对象之间相等性的确定方式

*   `__lt__`：自定义了对象之间“小于比较”的行为

*   `__int__` 和 `__float__`：将对象转换为它的数值表示

*   `__len__`：确定对象的长度，通常是集合

*   `__call__`：允许实例像函数一样被调用

*   `__hash__`：为对象生成一个唯一的哈希值

*   `__contains__`：定义了使用 `in` 关键字进行的成员测试的行为

*   `__getattr__` 和 `__getattribute__`：自定义了对象上属性的访问方式

*   `__setattr__`：控制设置属性值的过程

*   `__missing__`：处理字典键缺失的情况或当枚举使用无效值访问时

*   `__copy__` 和 `__deepcopy__`：促进对象的浅拷贝和深拷贝

*   `__instancecheck__` 和 `__subclasscheck__`：控制 `isinstance()` 和 `issubclass()` 检查的行为

以下概念使用 dunder 方法来提供其功能，将在各自的章节中讨论。

1.  *迭代器*：dunder 方法 `__iter__` 和 `__next__` 用于创建迭代器，将在第 12 章节中详细介绍。

2.  *上下文管理器*：dunder 方法 `__enter__` 和 `__exit__` 对于上下文管理器至关重要，将在第 18 章节中探讨。

# 9. 装饰器

在上一章中，我们探讨了 Python 的 dunder 方法，并看到了它们如何使我们能够以干净和表达性的方式定义对象行为。

在本章中，我们将重点转向装饰器——Python 最强大和最优雅的特性之一。装饰器是语法糖，允许我们在不更改其内部逻辑的情况下将额外的行为包装在函数周围。我们将了解装饰器在底层是如何工作的，以及如何编写自己的装饰器，并探索常见的使用模式。我们还将查看来自真实代码库的示例，以了解装饰器如何简化和组织我们的代码。

## 闭包

闭包是记住它们被创建的环境的函数。它们可以在其作用域完成后访问其封装作用域中的变量。Python 允许我们定义嵌套函数——一个函数内部嵌套的函数。闭包是一个嵌套函数，它记得它被创建的环境。

以下示例展示了闭包：

```
def outer_function(msg):
    def inner_function():
        print(msg)
    return inner_function
closure = outer_function("Hello, World!")
closure()  # 输出：Hello, World!
```

`inner_function` 是一个闭包，它存储了 `msg` 属性，并在 `outer_function` 执行后保留该值。

当定义装饰器时，会使用闭包的概念。



## 装饰器：语法糖

装饰器通常使用闭包来包装实际函数，如下所示：

```
def my_decorator(func):
    def wrapper():
        print("The function is about to be called.")
        func()
        print("The function was called.")
        return wrapper
    def say_hello():
        print("Hello!")
    say_hello = my_decorator(say_hello)
    say_hello()
    """ 输出:
    The function is about to be called.
    Hello!
    The function was called.
    """
```

在这里，`say_hello` 函数被 `my_decorator` 包装，以便在调用前后打印一些内容。

Python 提供了一种更优雅、更易读的方式来应用装饰器，使用 `@` 符号。这是 Python 对装饰器的语法糖：

```
def my_decorator(func):
    def wrapper():
        print("The function is about to be called.")
        func()
        print("The function was called.")
        return wrapper
    @my_decorator
    def say_hello():
        print("Hello!")
    say_hello()
```

在这个版本中，我们在 `say_hello` 函数定义上方直接使用 `@my_decorator` 语法。这告诉 Python 自动将 `my_decorator` 应用到 `say_hello` 上。结果是相同的，但代码更简洁、更简洁。

## 使用 functools.wraps

在创建装饰器时，使用 `functools.wraps` 是一种良好的做法。此函数有助于保留原始函数的元数据，例如其名称、文档字符串和其他属性。如果没有 `functools.wraps`，装饰后的函数可能会失去其身份，使得调试和内省更加困难。

以下是一个示例，其中我们定义了一个没有使用 `functools.wraps` 的装饰器：

```
def my_decorator(func):
    def wrapper():
        print("The function is about to be called.")
        func()
        print("The function was called.")
        return wrapper
    @my_decorator
    def say_hello():
        "A function that says hello."
        print("Hello!")
    def another_say_hello():
        "Another function that says hello."
        print("Hello!")
    print(another_say_hello.__doc__)  # 输出: Another function that says hello.
    print(another_say_hello.__name__)  # 输出: another_say_hello
    print(say_hello.__doc__)  # 输出: None
    print(say_hello.__name__)  # 输出: wrapper
```

装饰后的函数失去了其身份（例如示例中的名称和文档字符串）并显示了包装器的身份。

以下示例显示了使用 `wraps` 的装饰器定义：

```
import functools
def my_decorator(func):
    @functools.wraps(func)
    def wrapper():
        print("The function is about to be called.")
        func()
        print("The function was called.")
        return wrapper
    @my_decorator
    def say_hello():
        "A function that says hello."
        print("Hello!")
    print(say_hello.__doc__)  # 输出: A function that says hello.
    print(say_hello.__name__)  # 输出: say_hello
```

从片段中可以看出，当我们使用 `wraps` 时，装饰器函数保留了其原始身份。

## 实际装饰器

我们在前面的部分中看到的简单装饰器不是生产就绪的。它们不能用于接受参数且无法返回装饰函数发出的值的函数。

让我们使用前面看到的简单装饰器之一来为一个接受参数的函数：

```
import functools
def my_decorator(func):
    @functools.wraps(func)
    def wrapper():
        print("The function is about to be called.")
        func()
        print("The function was called.")
        return wrapper
    @my_decorator
    def say_hello(name):
        return f"Hello {name}"
    print(say_hello("John"))
```

运行代码片段将引发错误，如下所示：

```
File "...", line 19, in 
print(say_hello("John"))
^^^^^^^^^^^^^^^^^
TypeError: say_hello() takes 0 positional arguments but 1 was given
```

为了解决这个问题，我们可以修改 `wrapper` 以接受任意位置参数和关键字参数：

```
def my_decorator(func):
    @functools.wraps(func)
    def wrapper(*args, **kwargs):
        print("The function is about to be called.")
        func(*args, **kwargs)
        print("The function was called.")
        return wrapper
```

使用装饰器定义，错误将得到修复。但使用 `print(say_hello("John"))` 打印装饰函数的结果将打印 `None`。这是因为我们在包装器内部忽略了装饰函数的返回值。

为了纠正这种行为，我们可以使用以下定义的装饰器：

```
def my_decorator(func):
    @functools.wraps(func)
    def wrapper(*args, **kwargs):
        print("The function is about to be called.")
        result = func(*args, **kwargs)
        print("The function was called.")
        return result
    return wrapper
```

现在，`print(say_hello("John"))` 将按预期打印 `Hello John`。

## 嵌套装饰器

我们可以将多个装饰器应用于函数。在这种情况下，最外层装饰器的主体将首先执行，然后是下一个最外层装饰器，依此类推，直到最内层装饰器被执行。这意味着装饰器是按嵌套方式应用的，最内层装饰器是最后一个应用的。

以下示例说明了这种行为：

```
import functools
def decorator_1(func):
    @functools.wraps(func)
    def wrapper(*args, **kwargs):
        print("Decorator 1 - Before call")
        result = func(*args, **kwargs)
        print("Decorator 1 - After call")
        return result
    return wrapper
def decorator_2(func):
    @functools.wraps(func)
    def wrapper(*args, **kwargs):
        print("Decorator 2 - Before call")
        result = func(*args, **kwargs)
        print("Decorator 2 - After call")
        return result
    return wrapper
@decorator_2
@decorator_1
def say_hello(name):
    print(f"Hello {name}")
say_hello("World")
""" 输出:
Decorator 2 - Before call
Decorator 1 - Before call
Hello World
Decorator 1 - After call
Decorator 2 - After call
"""
```

以下是发生的情况的分解：

1.  `decorator1` 被应用于 `say_hello`，创建了一个新函数，其中包含了 `decorator1` 的行为。

2.  `decorator2` 然后应用于第一次装饰的结果，创建了一个新函数，其中包含了 `decorator2` 和 `decorator1` 的行为。

3.  当调用 `say_hello` 时，`decorator2` 内部的 `wrapper` 函数首先执行，然后调用 `decorator1` 内部的 `wrapper` 函数，最后执行原始的 `say_hello`。

以下是从 *redash*（一个数据探索和可视化框架）中摘录的代码片段，展示了嵌套装饰器的使用：

```
