# 输出：{'x': , 'y': , 'return': }
```

可以看到，函数的返回类型被添加到注解字典的 `return` 键中。

### 函数属性和文档字符串

每个函数都携带一组属性，可以提供有关其属性的信息。以下列出了一些属性：

*   `__name__`：函数的名称

*   `__qualname__`：一个有资格的名称，用于显示函数的作用域

*   `__module__`：定义函数的模块的名称

*   `__doc__`：包含函数的文档字符串，它作为函数体中的第一个未分配字符串编写

```
def outer_function():
def my_function():
"""这是一个简单的函数。”
pass
print(my_function.__name__)  # 输出：'my_function'
print(my_function.__qualname__)  # 输出：'outer_function..my_function'
print(my_function.__module__)  # 输出：'__main__'
print(my_function.__doc__)  # 输出：'这是一个简单的函数。'
outer_function()
```

## functools 模块

Python 中的 `functools` 模块是一组作用于或返回其他函数的高阶函数。在接下来的章节中，我们将探讨一些 `functools` 成员。



### partial

`functools`模块中的`partial`函数允许我们冻结一个函数的一定数量的参数，并生成一个具有较少参数的新函数。

以下来自`setuptools`的代码使用`partial`从`os.path.relpath`创建了一个新的函数`make_rel`：

```
