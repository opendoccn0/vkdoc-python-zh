# 文件：ludwig/utils/version_transformation.py
class VersionTransformation:
"""包装类，用于转换配置字典。"""
def __init__(
self,
transform: Callable[[Dict], Dict],
version: str,
prefixes: List[str] = None,
):
"""构造函数。
Args:
transform: 一个从 Dict -> Dict 的函数或其他可调用对象，它返回配置的修改版本。
该可调用对象可以就地更新配置并返回它，或返回一个新的字典。
version: Ludwig 版本，应该是需要此转换的第一个版本。
prefixes: 应应用于此转换的配置前缀列表，例如 ["hyperopt"]。如果没有指定，
transform 将使用整个配置字典调用。
"""
self.transform = transform
self.version = version
self.pkg_version = pkg_version.parse(version)
self.prefixes = prefixes if prefixes else []
@property
def max_prefix_length(self):
"""返回最长前缀的长度。"""
return (
max(len(prefix.split(".")) for prefix in self.prefixes)
if self.prefixes
else 0
)
@property
def longest_prefix(self):
"""返回最长前缀，如果没有指定前缀，则返回空字符串。"""
prefixes = self.prefixes
if not prefixes:
return ""
max_index = max(range(len(prefixes)), key=lambda i: prefixes[i])
return prefixes[max_index]
def __lt__(self, other):
"""定义版本转换的排序顺序。排序依据：
- version（升序）
- max_prefix_length（升序）先处理外部配置转换，再处理内部。
- longest_prefix（升序）如果 max_prefix_length 相等，按前缀字母顺序排序。
"""
return (self.pkg_version, self.max_prefix_length, self.longest_prefix) < (
other.pkg_version,
other.max_prefix_length,
other.longest_prefix,
)
```

在 `VersionTransformation` 类中，`__lt__` 方法定义了类的实例的排序顺序。当比较两个 `VersionTransformation` 实例时，它们根据以下顺序排序：

1.  `pkg_version`（升序）

2.  `max_prefix_length`（升序），这是一个属性属性

3.  `longest_prefix`（升序），也是一个属性属性

Python 的内置排序函数，如 `sorted()` 和 `list.sort()`，使用比较 dunder 方法（`__lt__`、`__le__`、`__gt__`、`__ge__`、`__eq__` 和 `__ne__`）来确定对象的顺序。

为了避免手动定义所有六个比较 dunder 方法，我们可以使用 `functools.total_ordering` 装饰器自动生成缺失的方法。为此，我们应该将 `@functools.total_ordering` 装饰器应用于类，并定义至少一个基本方法（`__eq__` 和另一个比较方法 `__lt__`、`__le__`、`__gt__` 或 `__ge__`），装饰器将填充其余部分。`total_ordering` 装饰器在第六章中介绍。

## `__int__` 和 `__float__`：转换为数字

`__int__` 方法定义了对象如何转换为整数（在调用 `int()` 函数时）。这应该在可以有意义地将对象表示转换为 int 的类中实现。同样，`__float__` 用于将对象转换为浮点数。

以下是从 *hug* 中摘录的代码片段，使用这些 dunder 将 `Timer` 对象转换为 int 和 float：

```
