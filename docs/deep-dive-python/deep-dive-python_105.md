# 8. Dunder 方法

在上一章中，我们探讨了 Python 中类和面向对象编程的概念。为了自定义对象的行为，Python 提供了称为 dunder 方法的特殊方法。它们的名字来源于名称开头和结尾的双下划线。这些方法由 Python 隐式调用以处理各种操作。例如，`__init__` dunder 方法在创建对象时自动调用。

*从 CPython 文档*：

*   一个类可以通过定义具有特殊名称的方法来实现某些操作，这些操作由特殊语法（如算术操作或索引和切片）调用。这是 Python 对运算符重载的方法，允许类定义自己的行为，以适应语言运算符。例如，如果一个类定义了一个名为`__getitem__()`的方法，并且`x`是这个类的实例，那么`x[i]`大致等同于`type(x).__getitem__(x, i)`。

我们将探讨一些 Python 的 dunder 方法，并在我们的类中实现它们以修改/扩展类功能。

## `__str__`和`__repr__` Dunder 方法

`str`和`repr` dunder 方法允许我们定义对象转换为字符串表示时的行为：

*   `__str__`用于创建可读性和用户友好的输出。它由`str()`和`print()`等函数调用，以获取对象的字符串表示。

*   `__repr__`用于创建无歧义和开发者友好的输出。它由 Python REPL 用于显示对象。

如果对象上定义了`__repr__`且缺少`__str__`，则将使用`__repr__`代替`__str__`。

以下是从 PySpark 的片段展示了这些方法的用法：

```
# 文件：python/pyspark/ml/param/__init__.py
class Param(Generic[T]):
    """
    一个具有自包含文档的参数。
    """
    def __init__(
        self,
        parent: Identifiable,
        name: str,
        doc: str,
        typeConverter: Optional[Callable[[Any], T]] = None,
    ):
        if not isinstance(parent, Identifiable):
            raise TypeError(
                "Parent must be an Identifiable but got type %s." % type(parent)
            )
        self.parent = parent.uid
        self.name = str(name)
        self.doc = str(doc)
        self.typeConverter = (
            TypeConverters.identity if typeConverter is None else typeConverter
        )
        ...
        def __str__(self) -> str:
            return str(self.parent) + "__" + self.name
        def __repr__(self) -> str:
            return "Param(parent=%r, name=%r, doc=%r)" % (self.parent, self.name, self.doc)
        ...
```
在片段中，`__str__` dunder 被定义为返回包含对象父级和名称属性的字符串，而`__repr__`方法返回一个字符串，可以用来重新创建`Param`对象（包括`parent`、`name`和`doc`属性）。使用`%r`格式说明符来获取对象的`__repr__`。
```



## `__add__` 和 `__sub__` : 加法和减法操作

`__add__` 方法定义了对象加法操作（+）的行为。其他 dunder 方法包括 `__sub__`（减法）、`__mul__`（乘法）、`__truediv__`（真除法）、`__floordiv__`（地板除法）、`__mod__`（取模）和 `__pow__`（指数运算），这些可以根据需要自定义以实现当这些算术运算符应用于对象时的行为。

以下是从 CPython `AddressList` 实现中摘录的代码片段，展示了 `__add__` 和 `__sub__` dunder 的用法：

```
