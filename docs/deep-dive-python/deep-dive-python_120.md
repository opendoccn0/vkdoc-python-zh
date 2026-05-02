# 文件：bowtie/_component.py
class FormatDict(dict):
"""Dict to replace missing keys."""
def __missing__(self, key: str) -> str:
"""Replace missing key with '{key}'."""
return '{' + key + '}'
```

当我们尝试访问字典中不存在的键时，而不是引发 `KeyError`，它返回一个格式为 `'{key}'` 的字符串。这在需要避免在访问不存在的键时引发异常，并希望提供动态默认值的情况下很有用。

`__missing__` 方法还可以在枚举类中使用，以在访问不存在的成员时提供默认值。

## `__copy__` 和 `__deepcopy__`: 复制对象

这些双下划线用于复制对象：

*   `__copy__` 方法用于创建对象的浅拷贝。在浅拷贝中，新对象是一个单独的实例，但其成员/属性是引用原始对象中的相同对象。

*   `__deepcopy__` 方法用于创建对象的深拷贝。在深拷贝中，不仅新对象是一个单独的实例，而且其属性引用的所有对象也被递归地复制，从而产生一个完全独立的克隆。

以下来自 *Pydantic* 的片段展示了这些双下划线的实现示例：

```
