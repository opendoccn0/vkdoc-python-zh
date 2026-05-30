# print(checked_factorial(-5)) # => ValueError

**注意：高阶函数**

在此示例中，装饰器是使用函数或嵌套函数创建的。还有高阶函数，即一个函数接收另一个函数作为参数，并返回一个函数作为结果。

## B.2 装饰器的语法糖

在 Python 中，有一种使用 `@` 的变体。这允许你将装饰器名称直接放在函数定义的上方：

```python
@check_argument_is_positive_integer
def factorial(n):
    if n <= 0:
        raise ValueError("n must be >= 1")
    if n == 1:
        return 1
    return n * factorial(n - 1)
```

现在你可以省略这两行

```python
if n <= 0:
    raise ValueError("n must be >= 1")
```

并以更简短、更清晰的方式编写函数，如下所示：

```python
@check_argument_is_positive_integer
def factorial(n):
    if n == 1:
        return 1
    return n * factorial(n - 1)
```

**注意：装饰类型的区别**

对于 `@<decorator>`，装饰总是会执行。如果你调用 `<decorator>(function)`，你也可以正常调用该函数，并在之后显式地启用装饰器。对于此示例，你按如下方式调用检查，其中第二次调用会产生一个 `ValueError`：