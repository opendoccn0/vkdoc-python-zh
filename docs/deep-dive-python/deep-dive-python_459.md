# 文件：colour/io/luts/sequence.py
from __future__ import annotations
import re
from collections.abc import MutableSequence
from copy import deepcopy
from colour.hints import (
Any,
ArrayLike,
List,
NDArrayFloat,
ProtocolLUTSequenceItem,
Sequence,
)
from colour.utilities import as_float_array, attest, is_iterable
class LUTSequence(MutableSequence):
"""
定义 *LUT* 序列的基类，即一系列 *LUT*、*LUT* 操作符或实现
:class:`colour.hints.ProtocolLUTSequenceItem` 协议的对象。
"""
def __init__(self, *args: ProtocolLUTSequenceItem) -> None:
self._sequence: List[ProtocolLUTSequenceItem] = []
self.sequence = args
@property
def sequence(self) -> List[ProtocolLUTSequenceItem]:
return self._sequence
@sequence.setter
def sequence(self, value: Sequence[ProtocolLUTSequenceItem]):
"""**self.sequence** 属性的设置器。”
for item in value:
attest(
isinstance(item, ProtocolLUTSequenceItem),
'"value" 项必须实现 "ProtocolLUTSequenceItem" 协议！'
)
self._sequence = list(value)
def __getitem__(self, index: int | slice) -> Any:
return self._sequence[index]
def __setitem__(self, index: int | slice, value: Any):
for item in value if is_iterable(value) else [value]:
attest(
isinstance(item, ProtocolLUTSequenceItem),
'"value" 项必须实现 "ProtocolLUTSequenceItem" 协议！'
)
self._sequence[index] = value
def __delitem__(self, index: int | slice):
del self._sequence[index]
def __len__(self) -> int:
return len(self._sequence)
def __str__(self) -> str:
...
def __eq__(self, other) -> bool:
if not isinstance(other, LUTSequence):
return False
if len(self) != len(other):
return False
return all(self[i] == other[i] for i in range(len(self)))
def __ne__(self, other) -> bool:
return not (self == other)
def insert(self, index: int, value: ProtocolLUTSequenceItem):
attest(
isinstance(value, ProtocolLUTSequenceItem),
'"value" 项必须实现 "ProtocolLUTSequenceItem" 协议！'
)
self._sequence.insert(index, value)
def apply(self, RGB: ArrayLike, **kwargs: Any) -> NDArrayFloat:
RGB = as_float_array(RGB)
RGB_o = RGB
for operator in self:
RGB_o = operator.apply(RGB_o, **kwargs.get(operator.__class__.__name__, {}))
return RGB_o
def copy(self) -> LUTSequence:
return deepcopy(self)
```

`MutableSequence` 抽象基类要求实现以下方法：

1.  `__getitem__(self, index)`

2.  `__setitem__(self, index, value)`

3.  `__delitem__(self, index)`

4.  `__len__(self)`

5.  `insert(self, index, value)`

具体的类 `LUTSequence` 实现了所有这些：

1.  `__getitem__(self, index: int | slice) -> Any`：

此方法实现以允许对序列进行索引和切片。它直接访问内部的 `_sequence` 列表。

```
    def __getitem__(self, index: int | slice) -> Any:
    return self._sequence[index]
    ```

2.  `__setitem__(self, index: int | slice, value: Any)`：

此方法允许通过索引或切片设置序列中的项目。它包括类型检查以确保添加的项实现了 `ProtocolLUTSequenceItem` 协议。

3.  `__delitem__(self, index: int | slice)`：

此方法允许通过索引或切片从序列中删除项目。

4.  `__len__(self) -> int`：

此方法返回序列的长度。

```
    def __len__(self) -> int:
    return len(self._sequence)
    ```

5.  `insert(self, index: int, value: ProtocolLUTSequenceItem)`：

此方法在序列的指定索引处插入一个项。它还包括对插入项的类型检查。

通过实现这五个方法，`LUTSequence` 满足了 `MutableSequence` 抽象基类的要求。这使得 `LUTSequence` 可以像可变序列一样行为，支持索引、切片、项目赋值、删除和插入等操作。

### `collections.abc.Iterable`

`Iterable` 抽象基类代表任何能够一次返回其成员的对象。在 Python 中，如果一个对象实现了 `__iter__()` 方法，则该对象是可迭代的。通过从 `Iterable` 继承，我们表明我们的类可以在 for 循环、列表推导式和其他期望迭代的环境中使用。

以下是在 *deepsparse* 库中的 `Iterable` 实现示例：

```
