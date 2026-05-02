# 输出：Hello, Alice!
```

此示例演示了如何解包列表和字典以将参数传递给函数。

### 参数打包

参数打包可以在函数定义中使用，以接受任意数量的位置或关键字参数。

*   `*args` 将传递给函数的所有位置参数收集到一个元组中。

*   `**kwargs` 将传递给函数的所有关键字参数收集到一个字典中。

    ```
    def do_something(*args, **kwargs):
        print("Positional arguments:", args)
        print("Keyword arguments:", kwargs)
        # 使用混合位置和关键字参数调用函数
        do_something(1, 2, "three", first="apple", second="banana")
    """ 输出：
    Positional arguments: (1, 2, 'three')
    Keyword arguments: {'first': 'apple', 'second': 'banana'}
    """
    ```

参数打包在以下情况下很有用：

*   输入的数量可以根据情况而变化。在这种情况下，可以使用可变长度的参数，而不是使用重载来简化。

*   函数充当包装器，并将参数传递给包装的函数。

此外，在面向对象编程中，`**kwargs` 可以在构造函数中使用，以动态设置对象的属性。

## 递归

编程中的递归是一种技术，其中函数在其执行过程中调用自身。它通常用于解决可以分解为相同类型更简单、更小的问题的问题。Python 支持递归，但递归深度有限制，以防止堆栈溢出错误。

以下用于计算数字阶乘的递归示例对较小的数字有效，但当达到递归限制时会导致错误：

```
def factorial(n):
    if n == 0:
        return 1
    else:
        return n * factorial(n - 1)
print(factorial(5)) # 输出：120
print(factorial(3000))
""" 堆栈跟踪
...
File "...\recursion.py", line 5, in factorial
return n * factorial(n - 1)
^^^^^^^^^^^^^^^^
[Previous line repeated 996 more times]
RecursionError: maximum recursion depth exceeded
"""
```

当递归深度超过限制时，会引发 `RecursionError`。

要手动覆盖默认限制，`sys` 模块提供了 `setrecursionlimit(limit)` 函数，将最大递归深度设置为 `limit`，它必须是一个正整数。

## 默认参数

默认参数允许函数以比其定义接受的参数更少的参数调用。缺失的参数值将用定义的默认值替换。

默认值仅在函数定义时评估和分配一次，而不是每次调用函数时。由于这个原因，将可变对象用作默认参数可能会导致令人困惑的错误。如果将列表或字典等可变对象用作默认参数，并且在函数执行期间对其进行修改，则默认值将永久更改。未来的函数调用将引用修改后的值。

以下代码片段说明了使用可变默认值会导致令人困惑的行为的情况：

```
def append_to(element, my_list=[]):
    my_list.append(element)
    return my_list
print(append_to(1))  # 输出：[1]
print(append_to(2))  # 输出：[1, 2]
```

在第一次调用 `append_to` 函数后，`my_list` 已变为 `[1]`，后续对该函数的调用将使用 `my_list` 的新值作为默认值。

在这种情况下，应使用非可变值，如 None。以下示例展示了正确的做法：

```
def append_to(element, my_list=None):
    if my_list is None:
        my_list = []
    my_list.append(element)
    return my_list
print(append_to(1))  # 输出：[1]
print(append_to(2))  # 输出：[2]
```

## 嵌套函数/闭包

Python 中的嵌套函数是在其他函数内部定义的函数。它们通常用于组织目的，将特定逻辑封装在另一个函数中。嵌套函数可以访问封装函数作用域中的变量。当嵌套函数记住封装作用域中的值，即使该作用域已执行完毕时，这被称为“闭包”。

装饰器利用闭包来实现其功能。这将在第 9 章节中更详细地探讨。



### 非局部关键字

`nonlocal` 关键字最常用于嵌套函数中，当我们需要修改外部函数中定义的变量时。它与全局关键字类似，允许修改外部作用域中定义的变量。

以下来自 `sentry` 的代码，用于将依赖树写入文件，使用了 `nonlocal` 关键字来修改嵌套函数内部的 `indentation` 变量：

```
