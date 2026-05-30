# 递归下降

`return fib_rec(n - 1) + fib_rec(n - 2)`

## 帕斯卡三角形的装饰器

到目前为止，你的记忆化装饰器被设计为只接受一个参数。但是，如果你需要支持两个参数来计算帕斯卡三角形，甚至更多参数来实现其他功能，该怎么办？

第 7 章 高级递归

每次都定义一个具有合适数量参数的装饰器会显得笨拙且耗时。方便的是，在 Python 中，参数可以被评估并以元组形式传递。因此，你可以使用参数`(*args)`以通用方式实现装饰器，如下所示：

```python
def decorate_with_memo_shorter(func):
    lookup_map = dict()

    @functools.wraps(func)
    def helper(*args):
        if args not in lookup_map:
            lookup_map[args] = func(*args)
        return lookup_map[args]

    return helper
```

让我们快速看一下帕斯卡三角形的用法：

```python
@decorate_with_memo_shorter
def pascal_rec(row, col):
```