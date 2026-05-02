# 文件：python/pyspark/sql/types.py
class DataTypeSingleton(type):
    """DataType 的元类"""
    _instances: ClassVar[Dict[Type["DataTypeSingleton"], "DataTypeSingleton"]] = {}
    def __call__(cls: Type[T]) -> T:
        if cls not in cls._instances:  # type: ignore[attr-defined]
            cls._instances[cls] = super(  # type: ignore[misc, attr-defined]
                DataTypeSingleton, cls
            ).__call__()
        return cls._instances[cls]  # type: ignore[attr-defined]
class NullType(DataType, metaclass=DataTypeSingleton):
    """Null 类型。
    表示 None 的数据类型，用于无法推断的类型。
    """
    @classmethod
    def typeName(cls) -> str:
        return "void"
```

在这里，`DataTypeSingleton` 元类被定义以确保每个数据类型类只有一个实例，实现了单例模式。当类使用 `DataTypeSingleton` 作为其元类时，元类的 `__call__` 方法在实例创建时被调用。此方法检查类在 `_instances` 字典中是否已存在。如果不存在，则使用超类 `__call__` 方法创建新实例并将其存储在字典中。如果实例已存在，则返回该实例而不是创建新实例。`NullType` 类是使用此单例元类的数据类型的一个示例。通过在类定义中指定 `metaclass=DataTypeSingleton`，`NullType` 确保将始终创建其自身的单个实例。这种方法允许 PySpark 在整个应用程序中维护每个数据类型的单个、一致的实例。

### 修改实例特性

元类可用于修改对象的行为或提供额外的功能。在 Django 的 ORM 的以下代码片段中，元类被用来修改特定类的实例检查行为：

```
