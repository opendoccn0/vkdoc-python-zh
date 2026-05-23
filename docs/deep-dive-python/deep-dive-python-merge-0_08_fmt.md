# 8. Dunder 方法

在上一章中，我们探讨了 Python 中类和面向对象编程的概念。为了自定义对象的行为，Python 提供了称为 dunder 方法的特殊方法。它们的名字来源于名称开头和结尾的双下划线。这些方法由 Python 隐式调用以处理各种操作。例如，`__init__` dunder 方法在创建对象时自动调用。

从 CPython 文档：

一个类可以通过定义具有特殊名称的方法来实现某些操作，这些操作由特殊语法（如算术操作或索引和切片）调用。这是 Python 对运算符重载的方法，允许类定义自己的行为，以适应语言运算符。例如，如果一个类定义了一个名为`__getitem__()`的方法，并且`x`是这个类的实例，那么`x[i]`大致等同于`type(x).__getitem__(x, i)`。

我们将探讨一些 Python 的 dunder 方法，并在我们的类中实现它们以修改/扩展类功能。

## `__str__` 和 `__repr__` Dunder 方法

`str` 和 `repr` dunder 方法允许我们定义对象转换为字符串表示时的行为：

*   `__str__` 用于创建可读性和用户友好的输出。它由 `str()` 和 `print()` 等函数调用，以获取对象的字符串表示。
*   `__repr__` 用于创建无歧义和开发者友好的输出。它由 Python REPL 用于显示对象。

如果对象上定义了 `__repr__` 且缺少 `__str__`，则将使用 `__repr__` 代替 `__str__`。

以下是从 PySpark 的片段展示了这些方法的用法：

```python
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

在片段中，`__str__` dunder 被定义为返回包含对象父级和名称属性的字符串，而 `__repr__` 方法返回一个字符串，可以用来重新创建 `Param` 对象（包括 `parent`、`name` 和 `doc` 属性）。使用 `%r` 格式说明符来获取对象的 `__repr__`。

## `__add__` 和 `__sub__`：加法和减法操作

`__add__` 方法定义了对象加法操作（`+`）的行为。其他 dunder 方法包括 `__sub__`（减法）、`__mul__`（乘法）、`__truediv__`（真除法）、`__floordiv__`（地板除法）、`__mod__`（取模）和 `__pow__`（指数运算），这些可以根据需要自定义以实现当这些算术运算符应用于对象时的行为。

以下是从 CPython `AddressList` 实现中摘录的代码片段，展示了 `__add__` 和 `__sub__` dunder 的用法：

```python
# 文件：cpython/Lib/email/_parseaddr.py
class AddressList(AddrlistClass):
    """封装解析的 RFC 2822 地址列表。"""
    def __init__(self, field):
        AddrlistClass.__init__(self, field)
        if field:
            self.addresslist = self.getaddrlist()
        else:
            self.addresslist = []
    def __len__(self):
        return len(self.addresslist)
    def __add__(self, other):
        # 集合并集
        newaddr = AddressList(None)
        newaddr.addresslist = self.addresslist[:]
        for x in other.addresslist:
            if not x in self.addresslist:
                newaddr.addresslist.append(x)
        return newaddr
    ...
    def __sub__(self, other):
        # 集合差集
        newaddr = AddressList(None)
        for x in self.addresslist:
            if not x in other.addresslist:
                newaddr.addresslist.append(x)
        return newaddr
```

在这里，`__add__` 方法将两个 `AddressList` 对象的电子邮件地址合并，不包含任何重复项。它创建一个新的 `AddressList` 对象，复制当前对象的地址，然后追加来自另一个对象且不在列表中的任何地址。`__sub__` 方法创建一个新的 `AddressList` 对象，其中包含当前对象中不在另一个对象中的所有地址。

## `__eq__` 和 `__lt__`：等式检查和比较

`__eq__` 方法定义了两个对象之间等式比较（`==`）的行为，而 `__lt__` 方法定义了两个对象之间小于比较（`<`）的行为。

`__eq__` 示例来自 `requests` 库：

```python
# 文件：src/requests/auth.py
class HTTPBasicAuth(AuthBase):
    """将 HTTP 基本身份验证附加到给定的 Request 对象。"""
    def __init__(self, username, password):
        self.username = username
        self.password = password
    def __eq__(self, other):
        return all(
            [
                self.username == getattr(other, "username", None),
                self.password == getattr(other, "password", None),
            ]
        )
    def __ne__(self, other):
        return not self == other
```

在这里，`__eq__` dunder 被定义为逐个比较类属性（用户名和密码），只有当这两个对象中的这些字符串完全相同才返回 `True`。

`__lt__` 示例来自 `ludwig`：

```python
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

`__int__` 方法定义了对象如何转换为整数（在调用 `int()` 函数时）。这应该在可以有意义地将对象表示转换为 `int` 的类中实现。同样，`__float__` 用于将对象转换为浮点数。

以下是从 `hug` 中摘录的代码片段，使用这些 dunder 将 `Timer` 对象转换为 `int` 和 `float`：

```python
# 文件：hug/directives.py
from timeit import default_timer as python_timer
@_built_in_directive
class Timer(object):
    """跟踪自实例化以来经过的时间，通过 float(instance) 输出。"""
    __slots__ = ("start", "round_to")
    def __init__(self, round_to=None, **kwargs):
        self.start = python_timer()
        self.round_to = round_to
    def __float__(self):
        time_taken = python_timer() - self.start
        return round(time_taken, self.round_to) if self.round_to else time_taken
    def __int__(self):
        return int(round(float(self)))
```

在 `__float__` 方法中，计算自实例创建以来经过的时间并将其作为浮点数返回。如果指定了 `round_to`，则将时间四舍五入到指定的十进制位数。`__int__` dunder 使用浮点实现，通过四舍五入然后转换为整数返回。

## `__len__`：长度计算

`__len__` dunder 用于返回对象的长度。它通常用于类似集合的对象，以返回它包含的项目数量。

以下是从 `localstack` 中摘录的类，它作为列表或序列数据的包装器：

```python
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

## `__call__`：可调用对象

`__call__` 双下划线方法可以在类中定义，以赋予其对象类似函数的行为。它允许类的实例像函数一样使用函数调用语法（即使用括号 `()`）被调用。

以下是一个 Pythonic 实现 `partial` 的片段——它用于创建一个具有部分应用给定参数的新部分函数：

```python
# 文件：cpython/Lib/functools.py
class partial:
    """使用给定参数和关键字进行部分应用的新函数。
    """
    __slots__ = "func", "args", "keywords", "__dict__", "__weakref__"
    def __new__(cls, func, /, *args, **keywords):
        if not callable(func):
            raise TypeError("第一个参数必须是可调用的")
        ...
        self = super(partial, cls).__new__(cls)
        self.func = func
        self.args = args
        self.keywords = keywords
        return self
    def __call__(self, /, *args, **keywords):
        keywords = {**self.keywords, **keywords}
        return self.func(*self.args, *args, **keywords)
    ...
```

在片段中，`partial` 类中的 `__new__` 方法用于在新建的实例中存储一个可调用对象（`func`），以及它的参数（`args`）和关键字参数（`keywords`）。当 `partial` 类的实例被当作函数调用时，`__call__` 方法会自动被调用。该方法将实例创建时提供的关键字（`self.keywords`）和调用时提供的关键字（`keywords`）合并，在冲突的情况下后者具有优先级。然后，它使用合并后的参数（`self.args` 和 `args`）和关键字调用原始函数（`self.func`）。这允许对函数进行部分应用：你可以创建一个带有一些参数和关键字的 `partial` 实例，然后稍后用剩余的参数和关键字调用此实例。

## `__hash__`：可哈希性和哈希计算

此方法提供了一种为对象生成哈希值的方法。此哈希值由基于哈希的集合（如集合和字典）使用，以快速比较键并检测重复项。如果我们要将类的实例用作字典键或集合的成员，则应实现 `__hash__` 双下划线方法。

以下是从 Django 模型类中的片段，该类在 Django ORM 使用时表示 SQL 表中的数据：

```python
# 文件：django/db/models/base.py
class Model(AltersData, metaclass=ModelBase):
    def __init__(self, *args, **kwargs):
```

# 将一些内容作为局部变量来避免重复的全局查找

```python
cls = self.__class__
opts = self._meta
_setattr = setattr
...
def __str__(self):
    return "%s object (%s)" % (self.__class__.__name__, self.pk)
def __eq__(self, other):
    if not isinstance(other, Model):
        return NotImplemented
    if self._meta.concrete_model != other._meta.concrete_model:
        return False
    my_pk = self.pk
    if my_pk is None:
        return self is other
    return my_pk == other.pk
def __hash__(self):
    if self.pk is None:
        raise TypeError("没有主键值的模型实例是不可哈希的")
    return hash(self.pk)
```

在 Django 模型类中，`__hash__` 方法用于计算模型实例的哈希值。模型实例存储来自 SQL 表的单行数据。

哈希值是根据模型实例的主键（`pk`）计算的。如果模型实例没有主键，将引发 `TypeError`，表示没有主键值的模型实例是不可哈希的。使用 `pk` 也确保每个模型实例都有一个唯一的哈希值（因为主键在数据库行之间是唯一的）。

## `__contains__`, `__getitem__`, 和 `__setitem__`: 成员检查和项目访问

`__contains__` 方法允许使用 `in` 关键字进行自定义的成员测试行为，使我们能够定义检查项目是否存在于容器中的检查。

`__getitem__` 方法定义了如何使用索引语法（例如，`obj[key]`）从容器中检索项目，而 `__setitem__` 方法允许我们使用索引语法在容器中定义项目设置行为。在这里，`key` 可以是一个单独的索引或一个切片。

*Scrapy* 使用这些双下划线来修改其 `CaselessDict` 的行为，这是一个自定义字典子类，用于使键不区分大小写：

```python
# 文件：scrapy/utils/datatypes.py
class CaselessDict(dict):
    __slots__ = ()
    def __new__(cls, *args, **kwargs):
        from scrapy.http.headers import Headers
        if issubclass(cls, CaselessDict) and not issubclass(cls, Headers):
            warnings.warn(
                "scrapy.utils.datatypes.CaselessDict 已弃用，"
                "请使用 scrapy.utils.datatypes.CaseInsensitiveDict 代替",
                category=ScrapyDeprecationWarning,
                stacklevel=2,
            )
        return super().__new__(cls, *args, **kwargs)
    def __init__(self, seq=None):
        super().__init__()
        if seq:
            self.update(seq)
    def __getitem__(self, key):
        return dict.__getitem__(self, self.normkey(key))
    def __setitem__(self, key, value):
        dict.__setitem__(self, self.normkey(key), self.normvalue(value))
    def __delitem__(self, key):
        dict.__delitem__(self, self.normkey(key))
    def __contains__(self, key):
        return dict.__contains__(self, self.normkey(key))
    has_key = __contains__
    def __copy__(self):
        return self.__class__(self)
    copy = __copy__
    def normkey(self, key):
        """用于规范化字典键访问的方法"""
        return key.lower()
    def normvalue(self, value):
        """在设置之前规范化值的方法"""
        return value
    ...
```

这个字典子类将所有键规范化为小写。`__setitem__`, `__getitem__`, 和 `__contains__` 被定义为在执行修改、访问或成员测试之前将键规范化为小写。

## `__getattr__` 和 `__getattribute__`: 属性访问

Python 提供了 `__getattribute__` 和 `__getattr__` 方法来控制类属性的访问方式：

1.  `__getattribute__`:
    类的 `__getattribute__` 特殊方法在访问类的属性时自动被调用。它拦截了访问任何属性的每一个尝试，无论该属性实际上是否存在于对象上。它可以被重写以在每次访问属性时实现自定义行为。

2.  `__getattr__`:
    与 `__getattribute__` 不同，`__getattr__` 仅在访问的属性不存在于对象上时被调用。它作为一个后备方法来处理那些否则会引发 `AttributeError` 的属性查找。

以下示例说明 `__getattribute__` 的用法来自 *spacy* 库：

```python
# 文件：spacy/errors.py
class ErrorsWithCodes(type):
    def __getattribute__(self, code):
        msg = super().__getattribute__(code)
        if code.startswith("__"):  # python 系统属性如 __class__
            return msg
        else:
            return "[{code}] {msg}".format(code=code, msg=msg)
```

在这里，`ErrorsWithCodes` 是一个元类。这可以用来创建具有自定义行为的其他类。当访问此类（在这种情况下，`code`）的属性时，会调用 `__getattribute__` 方法。它首先调用超类（`type`）的 `__getattribute__` 方法来获取属性的真正值（`msg`）。如果属性名不以 “__” 开头，它返回一个包含属性名及其值的字符串。这种自定义是为了在每次访问属性值时包含属性名。

以下来自 *CPython* 的片段展示了 `__getattr__` 双下划线的用法：

```python
# 文件：Lib/idlelib/debugger_r.py
class FrameProxy:
    def __init__(self, conn, fid):
        self._conn = conn
        self._fid = fid
        self._oid = "idb_adapter"
        self._dictcache = {}
    def __getattr__(self, name):
        if name[:1] == "_":
            raise AttributeError(name)
        if name == "f_code":
            return self._get_f_code()
        if name == "f_globals":
            return self._get_f_globals()
        if name == "f_locals":
            return self._get_f_locals()
        return self._conn.remotecall(self._oid, "frame_attr",
                                     (self._fid, name), {})
```

在这里，`__getattr__` 方法用于动态返回请求的属性值。这些属性不是预先设置在对象上的，而是在运行时计算的。因此，使用 `__getattr__` 来扩展在类默认访问机制中找不到所需属性时的属性解析机制。

## `__setattr__`: 设置属性

`__setattr__` 方法允许对属性赋值进行自定义。它在每次尝试属性赋值时被调用。

以下来自 *openpilot* 的片段使用双下划线来实现属性赋值的检查：

```python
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

```python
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

```python
# 文件：pydantic/root_model.py
object_setattr = object.__setattr__
class RootModel(BaseModel, typing.Generic[RootModelRootType], metaclass=_RootModelMetaclass):
    """使用文档：https://docs.pydantic.dev/2.7/concepts/models/#rootmodel-and-custom-root-types
    Pydantic `BaseModel` 用于模型的根对象。
    属性：
        root: 模型的根对象。
        __pydantic_root_model__: 模型是否是 RootModel。
        __pydantic_private__: 模型中的私有字段。
        __pydantic_extra__: 模型中的额外字段。
    """
    __pydantic_root_model__ = True
    __pydantic_private__ = None
    __pydantic_extra__ = None
    root: RootModelRootType
    ...
    def __copy__(self: Model) -> Model:
        """返回模型的浅拷贝。"""
        cls = type(self)
        m = cls.__new__(cls)
        _object_setattr(m, '__dict__', copy(self.__dict__))
        _object_setattr(m, '__pydantic_fields_set__', copy(self.__pydantic_fields_set__))
        return m
    def __deepcopy__(self: Model, memo: dict[int, Any] | None = None) -> Model:
        """返回模型的深拷贝。"""
        cls = type(self)
        m = cls.__new__(cls)
        _object_setattr(m, '__dict__', deepcopy(self.__dict__, memo=memo))
        # 这一行不需要深拷贝，因为 __pydantic_fields_set__ 是一个字符串集合，
        # 尝试深拷贝会稍微慢一些，而且不必要，因为字符串是不可变的。
        _object_setattr(m, '__pydantic_fields_set__', copy(self.__pydantic_fields_set__))
        return m
```

在这个代码中，`__copy__` 方法创建模型类的新的实例，然后将原始对象的 `__dict__` 和 `__pydantic_fields_set__` 属性从原始对象复制到新对象中。`__deepcopy__` 方法创建模型类的新的实例，然后深拷贝 `__dict__` 属性。`__pydantic_fields_set__` 属性仅浅拷贝，因为它是一个字符串集合，尝试深拷贝会稍微慢一些，而且不必要，因为字符串是不可变的。

## `__instancecheck__` 和 `__subclasscheck__`: 实例和子类检查

`__instancecheck__` 方法自定义了 `isinstance()` 函数的行为，该函数用于检查一个对象是否是某个类或类元组的实例。

以下 `__instancecheck__` 的示例来自 *graphite*，一个实时绘图库：

```python
# 文件：webapp/graphite/singleton.py
class Singleton(object):
    """
    Singleton 类装饰器。
    例如：
    from singleton.singleton import Singleton
    @Singleton
    class IntSingleton(object):
        def __init__(self):
            pass
    使用 IntSingleton.instance() 获取实例
    """
    def __init__(self, cls):
        """
        :param cls: 装饰器类类型
        """
        self.__cls = cls
        self.__instance = None
    def initialize(self, *args, **kwargs):
        """
        如果尚未初始化，则初始化单例对象
        :param args: 类初始化参数
        :param kwargs: 类初始化参数
        """
        if not self.is_initialized():
            self.__instance = self.__cls(*args, **kwargs)
    def is_initialized(self):
        """
        :return: 如果实例已初始化，则返回 true
        """
        return self.__instance is not None
    def instance(self):
        """
        获取单例实例
        :return: 实例对象
        """
        if not self.is_initialized():
            self.initialize()
        return self.__instance
    def __call__(self, *args, **kwargs):
        """
        禁用原始类的新的实例
        :raise TypeError:
        """
        raise TypeError("Singletons must be accessed by instance")
    def __instancecheck__(self, inst):
        """
        isinstance 检查的辅助函数
        """
        return isinstance(inst, self.__cls)
```

在这里，`Singleton` 被用作类装饰器。它将限制它装饰的类的实例化，并且每个类只允许一个实例。

在 `Singleton` 类中，`__instancecheck__` 方法被实现为当实例是 `Singleton` 封装的类类型（`self.__cls`）时返回 `True`。这允许 `Singleton` 在使用 `isinstance()` 时表现得像它封装的类，这在需要检查 `Singleton` 实例的类型时非常有用。

`__subclasscheck__` 方法自定义了 `issubclass()` 函数的行为，该函数用于检查一个类是否是另一个类或类元组的子类。

以下来自 *Amaranth* 的片段展示了 `__subclasscheck__` 方法的用法：

```python
```

# 文件：`amaranth/lib/wiring.py`

## `class MarkupMeta(StructMeta)`

```python
def __new__(mcls, name, bases, dct, ns=None, **kwargs):
    cls = super().__new__(mcls, name, bases, dct, **kwargs)
    cls._markup_ns = ns
    ns_name = [name]
    for base in cls.__mro__:
        try:
            base_ns = base._markup_ns
        except AttributeError:
            pass
        else:
            if base_ns is not None:
                ns_name.append(base_ns)
    cls._markup_name = '.'.join(reversed(ns_name))
    cls._markup_name_safe = '_'.join(reversed(ns_name))
    return cls

def __init__(cls, name, bases, dct, ns=None, **kwargs):
    super().__init__(name, bases, dct, **kwargs)

def __instancecheck__(cls, inst):
    # 我们使 OverflowBarier 和 SerializationError 成为任何 Markup 类的 instanceof 和 subclassof。
    # 这避免了当它们被添加到各种 CheckedList & CheckedDict 集合时出错。
    parent_check = type(RTStruct).__instancecheck__
    if parent_check(cls, inst):
        return True
    return type(inst) in (OverflowBarier, SerializationError)

def __subclasscheck__(cls, subcls):
    parent_check = type(RTStruct).__subclasscheck__
    if parent_check(cls, subcls):
        return True
    return subcls in (OverflowBarier, SerializationError)
```

### 解释

在这里，`__subclasscheck__` 首先执行基于父类的标准 `issubclass` 检查。如果标准检查没有将 `subcls` 识别为 `cls` 的子类，该方法随后检查 `subcls` 是否是两个特定类之一：`OverflowBarier` 和 `SerializationError`。如果 `subcls` 是这两个类之一，则方法返回 `True`；否则，它返回 `False`。在这里，检查被定制为在执行子类检查时允许对象表现得像它们是两个类（`OverflowBarier` 和 `SerializationError`）的子类。

这两个方法（`__subclasscheck__` 和 `__instancecheck__`）通常在元类上定义，因为它们允许控制类（或从它继承的类的实例）的检查方式。

## 结论

在本章中，我们看到了各种 dunder 方法的实现示例，这些方法可以修改对象的行为：

- `__str__` 和 `__repr__`：提供对象的具有意义的字符串表示
- `__add__`：使对象之间的加法操作具有自定义行为
- `__eq__`：定义了两个对象之间相等性的确定方式
- `__lt__`：自定义了对象之间“小于比较”的行为
- `__int__` 和 `__float__`：将对象转换为它的数值表示
- `__len__`：确定对象的长度，通常是集合
- `__call__`：允许实例像函数一样被调用
- `__hash__`：为对象生成一个唯一的哈希值
- `__contains__`：定义了使用 `in` 关键字进行的成员测试的行为
- `__getattr__` 和 `__getattribute__`：自定义了对象上属性的访问方式
- `__setattr__`：控制设置属性值的过程
- `__missing__`：处理字典键缺失的情况或当枚举使用无效值访问时
- `__copy__` 和 `__deepcopy__`：促进对象的浅拷贝和深拷贝
- `__instancecheck__` 和 `__subclasscheck__`：控制 `isinstance()` 和 `issubclass()` 检查的行为

以下概念使用 dunder 方法来提供其功能，将在各自的章节中讨论。

1.  迭代器：dunder 方法 `__iter__` 和 `__next__` 用于创建迭代器，将在第 12 章节中详细介绍。
2.  上下文管理器：dunder 方法 `__enter__` 和 `__exit__` 对于上下文管理器至关重要，将在第 18 章节中探讨。