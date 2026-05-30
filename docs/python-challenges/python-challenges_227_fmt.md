# 记忆化并非显而易见

```python
def decorate_with_memo_shorter_one_param(func):
    lookup_map = dict()

    @functools.wraps(func)
    def helper(n):
        if n not in lookup_map:
            lookup_map[n] = func(n)
        return lookup_map[n]

    return helper
```

该示例使用了装饰器的概念，附录 B 中对此进行了简要介绍。通常，装饰器的工作方式类似于面向切面编程或代理，用自身的一些功能来包装原始功能。因此，原始函数被传递给装饰器，装饰器返回一个修改后的函数。

**注意：可用类型**

由于你使用字典来管理数据，因此存储的键必须是不可变的。因此，参数只能使用不可变类型，例如数字、字符串或元组。

**斐波那契数列的装饰器** 在附录 B 中，我解释了如何使用装饰器进行参数检查，同时保持实际函数代码不受影响。因此，需要解决的问题会尽可能贴近地反映出来，无需特殊处理。

有了这些知识，你可以按如下方式实现记忆化优化版本——源代码反映了数学（递归）定义。参数检查和记忆化这些横切关注点被分别实现为独立的装饰器。

```python
@check_argument_is_positive_integer
@decorate_with_memo_shorter_one_param
def fib_rec(n):
```