# 文件：django/db/models/query.py
class InstanceCheckMeta(type):
    def __instancecheck__(self, instance):
        return isinstance(instance, QuerySet) and instance.query.is_empty()
class EmptyQuerySet(metaclass=InstanceCheckMeta):
    """
    检查查询集是否为空的标记类。
    isinstance(qs.none(), EmptyQuerySet) -> True
    """
    def __init__(self, *args, **kwargs):
        raise TypeError("EmptyQuerySet can't be instantiated")
```

该代码由一个元类 `InstanceCheckMeta` 和使用此元类的 `EmptyQuerySet` 组成。

*元类定义（`InstanceCheckMeta`）*：

*   `InstanceCheckMeta` 类是一个元类，它覆盖了 `__instancecheck__` 方法。这个特殊方法在调用 `isinstance()` 时被调用，以确定一个对象是否是某个类的实例。

*   `InstanceCheckMeta` 中 `__instancecheck__` 的自定义实现检查给定的 `instance` 是否既是 `QuerySet` 又有一个空查询（`instance.query.is_empty()`）。这允许进行更细致的实例检查，而不仅仅是简单的类继承。

*使用元类的类（`EmptyQuerySet`）*：

*   `EmptyQuerySet` 是一个使用 `InstanceCheckMeta` 作为其元类的类。这意味着任何对 `EmptyQuerySet` 的实例检查都将使用 `InstanceCheckMeta.__instancecheck__` 中定义的逻辑。

*   `EmptyQuerySet` 类被设计为标记类，用于识别空查询集，特别是那些通过查询集的 `.none()` 方法返回的查询集。

*   `EmptyQuerySet` 的 `__init__` 方法引发 `TypeError`，表示此类不能直接实例化。它的目的是仅用于实例检查。

这种设置允许开发人员使用 `isinstance(qs.none(), EmptyQuerySet)` 来确定查询集是否实际上为空。



### 在 Enum 中的使用

元类在 Python 标准库的多个地方被使用，例如在 `abc` 模块和定义枚举时。以下是从 CPython 源代码中摘录的片段，展示了如何使用元类 `EnumType` 在 Python 中实现 `Enum` 类型：

```
