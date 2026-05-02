# 文件：quay/data/registry_model/datatype.py
def datatype(name, static_fields):
"""
定义一个将表示数据库中的行的基类，以抽象形式。
"""
@total_ordering
class DataType(object):
__name__ = name
def __init__(self, **kwargs):
self._db_id = kwargs.pop("db_id", None)
self._inputs = kwargs.pop("inputs", None)
self._fields = kwargs
for name in static_fields:
assert name in self._fields, "Missing field %s" % name
def __eq__(self, other):
return self._db_id == other._db_id
def __lt__(self, other):
return self._db_id < other._db_id
...
return DataType
```

`DataType` 类使用 `total_ordering` 装饰器装饰，装饰器将提供其余的比较方法。



### reduce

`functools`模块中的`reduce`函数允许我们将特定的函数应用于可迭代对象中的所有项，以将其缩减为单个值。

`reduce`具有以下语法：

*   `reduce(function, iterable[, initializer])`

`reduce`通过每次从`iterable`中取出两个项目并应用`function`来工作，然后使用结果与`iterable`中的下一个项目一起，重复此过程，直到所有项目都已处理。

如果存在可选的`initializer`，则将其放置在`iterable`的项目之前进行计算。

在以下来自`redash`的片段中，`reduce`函数用于检查用户是否具有所有必需的权限：

```
