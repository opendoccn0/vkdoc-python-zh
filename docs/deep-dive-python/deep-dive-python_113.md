# 文件：cpython/Lib/functools.py
class partial:
"""使用给定参数和关键字进行部分应用的新函数。
"""
__slots__ = "func", "args", "keywords", "__dict__", "__weakref__"
def __new__(cls, func, /, *args, **keywords):
if not callable(func):
raise TypeError("第一个参数必须是可调用的")
...
self = super(partial, cls).__new__(cls)
self.func = func
self.args = args
self.keywords = keywords
return self
def __call__(self, /, *args, **keywords):
keywords = {**self.keywords, **keywords}
return self.func(*self.args, *args, **keywords)
...
```

在片段中，`partial` 类中的 `__new__` 方法用于在新建的实例中存储一个可调用对象（`func`），以及它的参数（`args`）和关键字参数（`keywords`）。当 `partial` 类的实例被当作函数调用时，`__call__` 方法会自动被调用。该方法将实例创建时提供的关键字（`self.keywords`）和调用时提供的关键字（`keywords`）合并，在冲突的情况下后者具有优先级。然后，它使用合并后的参数（`self.args` 和 `args`）和关键字调用原始函数（`self.func`）。这允许对函数进行部分应用：你可以创建一个带有一些参数和关键字的 `partial` 实例，然后稍后用剩余的参数和关键字调用此实例。

## `__hash__`: 可哈希性和哈希计算

此方法提供了一种为对象生成哈希值的方法。此哈希值由基于哈希的集合（如集合和字典）使用，以快速比较键并检测重复项。如果我们要将类的实例用作字典键或集合的成员，则应实现 `__hash__` 双下划线方法。

以下是从 Django 模型类中的片段，该类在 Django ORM 使用时表示 SQL 表中的数据：

```
