# 文件：localstack/utils/collections.py
class ImmutableDict(Mapping):
"""创建给定列表或序列的不可变视图的包装类。"""
def __init__(self, seq=None, **kwargs):
self._dict = dict(seq, **kwargs)
def __len__(self) -> int:
return self._dict.__len__()
def __iter__(self) -> Iterator:
return self._dict.__iter__()
...
```

`ImmutableDict` 使用 `_dict` 属性存储提供给它的序列。`__len__` dunder 实现用于代理对字典属性 `__len__` dunder 的调用。



## `__call__`: 可调用对象

`__call__` 双下划线方法可以在类中定义，以赋予其对象类似函数的行为。它允许类的实例像函数一样使用函数调用语法（即使用括号 `()`）被调用。

以下是一个 Pythonic 实现 `partial` 的片段——它用于创建一个具有部分应用给定参数的新部分函数：

```
