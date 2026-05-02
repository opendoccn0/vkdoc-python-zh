# 文件：openpilot/common/utils.py
...
class Freezable:
_frozen: bool = False
def freeze(self):
if not self._frozen:
self._frozen = True
def __setattr__(self, *args, **kwargs):
if self._frozen:
raise Exception("cannot modify frozen object")
super().__setattr__(*args, **kwargs)
```

在这个片段中，`__setattr__` 在 `Freezable` 类中被重写，以防止在对象“冻结”后修改对象。该方法在设置属性之前检查对象是否“冻结”。如果是“冻结”的，它将引发异常。如果不是，它将调用原始的 `__setattr__` 方法来设置属性。

## `__missing__`: 处理缺失键

`__missing__` 方法提供了一种处理字典中缺失键和处理枚举无效访问的方法。

在下面的代码中，定义了一个名为 `FormatDict` 的类，它继承自 Python 的内置 `dict` 类。在这个子类中重写了 `__missing__` 方法：

```
