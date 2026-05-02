# 没有主体？没有数据类型？可能是错误的使用
raise TypeError(
f"{cls} 没有成员；如果您想创建一个新的空枚举，请指定 `names=()`"
)
return cls._create_(
class_name=value,
names=None if names is _not_given else names,
module=module,
qualname=qualname,
type=type,
start=start,
boundary=boundary,
)
def __contains__(cls, value):
"""如果 `value` 在 `cls` 中，则返回 True。
`value` 在 `cls` 中如果：
1) `value` 是 `cls` 的成员之一，或
2) `value` 是 `cls` 的成员之一的值。
"""
if isinstance(value, cls):
return True
try:
return value in cls._value2member_map_
except TypeError:
return value in cls._unhashable_values_
def __getitem__(cls, name):
"""
返回匹配 `name` 的成员。
"""
return cls._member_map_[name]
def __iter__(cls):
"""
以定义顺序返回成员。
"""
return (cls._member_map_[name] for name in cls._member_names_)
def __len__(cls):
"""
返回成员的数量（没有别名）。
"""
return len(cls._member_names_)
...
```

在定义中，我们可以看到以下方法的用法：

1.  `__prepare__` *方法*：

    在类创建之前调用此方法来设置类命名空间。它创建一个特殊的 `EnumDict` 来存储枚举成员，并执行一些初始检查。

2.  `__new__` *方法*：

    大多数枚举创建逻辑都发生在这里。它处理类定义，设置枚举成员，并创建最终的类对象。它处理诸如
    *   移除忽略的属性

    *   验证枚举成员名称

    *   设置枚举的内部结构

3.  元类定义了几个特殊方法，如 `__bool__`、`__call__`、`__contains__`、`__getitem__` 等。这些方法定义了枚举类的行为，而不是其实例的行为。

4.  `__call__` *方法*：

    元类中的 `__call__` 方法允许自定义实例创建逻辑。这用于返回现有的枚举成员或创建新的枚举类（在功能 API 中）。例如，`red = Color('RED')` 这样的用法会调用 `EnumType.__call__`。

使用元类，枚举类型如下定义：

```
class Enum(metaclass=EnumType):
"""
创建一组名称/值对。
"""
def __new__(cls, value):
