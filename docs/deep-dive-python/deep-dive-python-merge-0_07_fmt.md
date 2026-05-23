# 7. 类和面向对象编程

在前一章中，我们探讨了函数如何帮助我们以模块化和可重用的方式结构化代码。

在此基础上，本章介绍了使用类在 Python 中的面向对象编程。类允许我们通过将相关数据和行为组合在一起来模拟现实世界实体。我们将学习如何定义类、创建实例以及使用方法和属性来组织代码。我们还将探索继承以及如何设计类层次结构以促进程序中的重用和可扩展性。

## 类方法

`classmethod` 装饰器用于标记一个类的方法为类方法。类方法是一个绑定到类而不是类实例的方法。类方法将访问类状态而不是对象状态。

在以下 Apache Airflow 的代码片段中，`init` 和 `reset` 被定义为类方法：

```python
# 文件：airflow/secrets/cache.py
class SecretCache:
    """一个静态类，用于管理全局密钥缓存。"""
    __manager: multiprocessing.managers.SyncManager | None = None
    _cache: dict[str, _CacheValue] | None = None
    _ttl: datetime.timedelta
    ...

    @classmethod
    def init(cls):
        """
        初始化缓存，如果配置允许的话。
        可以安全地多次调用。
        """
        if cls._cache is not None:
            return
        use_cache = conf.getboolean(section="secrets", key="use_cache", fallback=False)
        if not use_cache:
            return
        if cls.__manager is None:
            # 实际上并不需要保存管理器，但这样做可以在测试之间重用它，这使得测试运行得更快，因为每次这个操作需要 ~300ms
            cls.__manager = multiprocessing.Manager()
        cls._cache = cls.__manager.dict()
        ttl_seconds = conf.getint(section="secrets", key="cache_ttl_seconds", fallback=15 * 60)
        cls._ttl = datetime.timedelta(seconds=ttl_seconds)

    @classmethod
    def reset(cls):
        """仅用于测试目的。"""
        cls._cache = None
```

这些方法被定义为类方法而不是实例方法，因为它们操作的是类级别数据，而不是实例级别数据。在提供的代码中，`_cache`、`__manager` 和 `_ttl` 是类变量，这意味着它们在类的所有实例之间共享。`init` 方法初始化类级别的缓存，而 `reset` 方法重置类级别的缓存。这些操作应该影响类的所有实例，而不仅仅是单个实例，因此使用类方法而不是普通方法。

## 静态方法

`staticmethod` 装饰器用于定义不访问或修改实例或类数据的方法。这些方法不绑定到实例或类。这些方法可以在类本身上调用。

静态方法适用于：

*   不需要访问或修改类或实例特定数据的实用函数。
*   与类逻辑相关但不需要访问类或实例变量的函数。将它们作为静态方法可以使代码更容易阅读和维护，因为相关的函数被分组在类结构中。

以下 Bitcoin Core 的代码将 `build_request` 和 `response_is_error` 方法标记为静态方法：

```python
# 文件：bitcoin/contrib/linearize/linearize-hashes.py
from http.client import HTTPConnection
import json
import base64

settings = {}

class BitcoinRPC:
    def __init__(self, host, port, username, password):
        authpair = "%s:%s" % (username, password)
        authpair = authpair.encode('utf-8')
        self.authhdr = b"Basic " + base64.b64encode(authpair)
        self.conn = HTTPConnection(host, port=port, timeout=30)

    def execute(self, obj):
        try:
            self.conn.request('POST', '/', json.dumps(obj),
                             { 'Authorization' : self.authhdr,
                               'Content-type' : 'application/json' })
        except ConnectionRefusedError:
            ...

    @staticmethod
    def build_request(idx, method, params):
        obj = { 'version' : '1.1',
                'method' : method,
                'id' : idx }
        if params is None:
            obj['params'] = []
        else:
            obj['params'] = params
        return obj

    @staticmethod
    def response_is_error(resp_obj):
        return 'error' in resp_obj and resp_obj['error'] is not None
```

`build_request` 和 `response_is_error` 这两个方法与类状态无关，但与 `BitcoinRPC` 类逻辑相关。因此，这些被定义为静态方法。

## 命名空间字典

Python 中的每个类都维护其命名空间作为字典（除了槽类）。这个字典可以通过类的 `__dict__` 属性访问。

```python
from pprint import pprint

class Car:
    wheels = 4  # 类变量

    def __init__(self, make):
        self.make = make  # 实例变量

    def display_info(self):
        print(f"The {self.make} car has {Car.wheels} wheels.")

pprint(Car.__dict__)
""" 输出：
mappingproxy({'__dict__': <attribute '__dict__' of 'Car' objects>,
              '__doc__': None,
              '__init__': <function Car.__init__ at 0x...>,
              '__module__': '__main__',
              '__weakref__': <attribute '__weakref__' of 'Car' objects>,
              'display_info': <function Car.display_info at 0x...>,
              'wheels': 4})
"""
```

类变量和方法存储在类的命名空间字典中。

命名空间字典通常用于调试期间检查类，以及将动态属性和方法分配给类。

## 属性

`property` 内置函数允许我们定义类的管理属性。属性属性在类外部的行为类似于普通属性，但我们可以定义在每次访问、赋值或删除属性属性时将运行的函数。

以下是 `property` 可调用函数的签名：

`class` property(`fget=None`, `fset=None`, `fdel=None`, `doc=None`)

一个属性可以与其最多四个方法相关联：

1.  `获取器`：检索属性的值
2.  `设置器`：设置属性的值
3.  `删除器`：删除属性
4.  `文档字符串`：为属性提供文档字符串

通常，属性是通过使用 `@property` 装饰器来定义的。

以下是从 `Scrapy` 中的示例展示了只读装饰器。在这种情况下，省略了设置器和删除器的定义，并使用 `@property` 装饰器来装饰获取器方法：

```python
# 文件：scrapy/commands/parse.py
class Command(BaseRunSpiderCommand):
    requires_project = True
    spider = None
    items: Dict[int, List[Any]] = {}
    requests: Dict[int, List[Request]] = {}

    @property
    def max_level(self) -> int:
        max_items, max_requests = 0, 0
        if self.items:
            max_items = max(self.items)
        if self.requests:
            max_requests = max(self.requests)
        return max(max_items, max_requests)
```

`max_level` 属性属性值是根据类的 `items` 和 `requests` 属性动态计算的，每次访问属性时都会计算。如果我们尝试为这个 `max_level` 属性赋值，这将导致 `AttributeError`。

要定义除了获取器方法之外还包含设置器和删除器的属性，我们需要使用它们对应的属性装饰器。一旦初始方法（具有示例名称 `method1`）被 `@property` 装饰，我们将使用装饰器函数 `method1.setter` 来装饰设置器方法，并使用 `method1.deleter` 来装饰删除器。

以下是从 CPython 的 urllib 模块中的代码展示了如何使用具有获取器、设置器和删除器方法的 `property` 属性：

```python
# 文件：cpython/Lib/urllib/request.py
class Request:
    ...

    @property
    def full_url(self):
        if self.fragment:
            return '{}#{}'.format(self._full_url, self.fragment)
        return self._full_url

    @full_url.setter
    def full_url(self, url):
        # unwrap('') --> 'type://host/path'
        self._full_url = unwrap(url)
        self._full_url, self.fragment = _splittag(self._full_url)
        self._parse()

    @full_url.deleter
    def full_url(self):
        self._full_url = None
        self.fragment = None
        self.selector = ''

    @property
    def data(self):
        return self._data

    @data.setter
    def data(self, data):
        if data != self._data:
            self._data = data
            # issue 16464
            # if we change data we need to remove content-length header
            # (cause it's most probably calculated for previous value)
            if self.has_header("Content-length"):
                self.remove_header("Content-length")

    @data.deleter
    def data(self):
        self.data = None
```

类 `Request` 有两个属性属性：`full_url` 和 `data`。在这里，使用属性方法在访问、设置或删除这些属性时执行相关的操作。对于数据属性，其值存储在 `_data` 属性中，每次修改时，`Content-length` HTTP 头也会被清除。

当在操作属性属性时需要支持动态操作（例如基于类的最新状态的验证或计算）时，会使用属性。这些也用于向后兼容的原因，当我们需要给普通属性方法-like 属性时。

## 私有属性和名称修改

与其它流行的面向对象语言不同，Python 对象没有私有属性，这些属性只能在被类的方法内部访问。每个对象属性都可以从类外部访问。打算内部使用的属性前面加上一个下划线 (`_`)，这是开发者的责任来遵守这个约定。许多静态分析工具和 IDE 也警告开发者不要使用这些属性（前面加一个下划线）。我们之前讨论的 `property` 示例片段展示了同样的情况：

```python
# 文件：cpython/Lib/urllib/request.py
class Request:
    ...

    @property
    def data(self):
        return self._data

    @data.setter
    def data(self, data):
        if data != self._data:
            self._data = data
            # issue 16464
            # if we change data we need to remove content-length header
            # (cause it's most probably calculated for previous value)
            if self.has_header("Content-length"):
                self.remove_header("Content-length")
    ...
```

在这里，`_data` 属性打算是私有的，并且不是设计来直接修改的。对这个属性的访问和修改是通过使用 `data` 属性属性代理的。

这个约定在 CPython 文档中有说明：

*   “私有”实例变量，除了在对象内部之外不能访问，在 Python 中不存在。然而，大多数 Python 代码遵循一个约定：以下划线（例如，`_spam`）开头命名的名称应该被视为 API 的非公共部分（无论是函数、方法还是数据成员）。它应该被视为实现细节，并且不受通知即可更改。

# 名称混淆

名称混淆是一种技术，用于保护类私有属性免受意外覆盖或访问。名称混淆应用于以两个下划线字符开头且不以超过一个下划线结尾的标识符。Python 解释器会自动将这些标识符的名称更改为在标识符开头添加`_ClassName`。

*来自 Python 文档*：

*   由于类私有成员有有效的用例（即避免与子类定义的名称冲突），因此对这种称为名称混淆的机制有限支持。任何形式为`__spam`（至少两个前导下划线，最多一个尾随下划线）的标识符在文本上被替换为`_classname__spam`，其中`classname`是当前类名，前导下划线被删除。这种混淆不考虑标识符的语法位置，只要它发生在类的定义中即可。

以下示例使用具有名称混淆的私有属性和私有方法说明了名称混淆：

```python
class MyClass:
    def __init__(self):
        self.__private_attr = "我是私有的"
    def __private_method(self):
        return "这是一个私有方法"
    def access_private_method(self):
        return self.__private_method()
obj = MyClass()
```

当尝试直接访问私有属性和方法时，会引发`AttributeError`，就像类中不存在这样的名称一样。

```python
print(obj.__private_attr)  # 这将引发 AttributeError
print(obj.__private_method())  # 这也将引发 AttributeError
```

然而，要访问这些标识符，我们可以使用`access_private_method`方法或直接使用混淆名称：

```python
# 通过公共方法访问私有方法
print(obj.access_private_method())  # 输出：这是一个私有方法

# 使用混淆名称直接访问私有方法和属性
print(obj._MyClass__private_method())  # 输出：这是一个私有方法
print(obj._MyClass__private_attr)  # 输出：我是私有的
```

名称混淆主要是为了防止意外修改，并且可以通过使用混淆名称来访问属性。

在继承的情况下，名称混淆有助于防止意外覆盖私有属性：

```python
class BaseClass:
    def __init__(self):
        self.__private_attr = "基类私有属性"
    def __private_method(self):
        return "基类私有方法"
    def access_private_method(self):
        return self.__private_method()
class SubClass(BaseClass):
    def __init__(self):
        super().__init__()
        self.__private_attr = "子类私有属性"
    def __private_method(self):
        return "子类私有方法"
    def access_subclass_private_method(self):
        return self.__private_method()
obj = SubClass()

# 尝试访问私有属性和方法
print(obj.access_private_method())  # 输出：基类私有方法
print(obj.access_subclass_private_method())  # 输出：子类私有方法

# 直接访问混淆名称
print(obj._BaseClass__private_attr)  # 输出：基类私有属性
print(obj._SubClass__private_attr)  # 输出：子类私有属性
```

使用名称混淆有助于我们保持基类和子类的私有属性和方法分开。每个基类和子类都存储自己的私有属性副本。让我们看看不使用名称混淆时的行为。

下面的代码片段显示了与上面类似的一个继承模式，唯一的区别是私有属性名称没有混淆（因为它们只以单个下划线开头）：

```python
class BaseClass:
    def __init__(self):
        self._private_attr = "基类私有属性"
    def _private_method(self):
        return "基类私有方法"
    def access_private_method(self):
        return self._private_method()
class SubClass(BaseClass):
    def __init__(self):
        super().__init__()
        self._private_attr = "子类私有属性"
    def _private_method(self):
        return "子类私有方法"
    def access_subclass_private_method(self):
        return self._private_method()
obj = SubClass()
print(obj.access_private_method())  # 输出：子类私有方法
print(obj.access_subclass_private_method())  # 输出：子类私有方法
print(obj._private_attr)  # 输出：子类私有属性
```

在这里，基类的私有属性和方法被子类中的定义覆盖。名称混淆在开发大型或复杂系统时非常有用，在这些系统中，子类可能会无意中重新定义私有属性或方法。

请注意，如果名称以双下划线开头和结尾（如 dunder 方法的情况），则不会应用名称混淆。

# 带槽的类

在 Python 中，`__slots__`是一个类属性，用于为类定义一组固定的属性。

*来自 CPython 文档*：

*   `__slots__`允许我们显式声明数据成员（如属性）并拒绝创建`__dict__`和`__weakref__`（除非在`__slots__`中显式声明或在父类中可用。）

*   使用`__dict__`节省的空间可能很大。属性查找速度也可以显著提高。

如果`__dict__`变量不在槽中，则实例不能分配除在槽中定义的任何新变量。

以下代码来自 Scrapy，一个网络爬虫库。类`Link`被定义为带槽的类：

```python
# 文件：scrapy/link.py
from typing import Any
class Link:
    """Link 对象代表由 LinkExtractor 提取的链接。
    使用以下锚标签示例来说明参数：
    <a href="https://example.com/nofollow.html" rel="nofollow">Dont follow this one</a>
    :param url: 锚标签中链接到的绝对 URL。
    从示例中，这是 ``https://example.com/nofollow.html``。
    :param text: 锚标签中的文本。从示例中，这是 ``Dont follow this one``。
    :param fragment: URL 中哈希符号后的部分。从示例中，这是 ``foo``。
    :param nofollow: 表示锚标签的`rel`属性中是否存在`nofollow`值。
    """
    __slots__ = ["url", "text", "fragment", "nofollow"]
    def __init__(
        self, url: str, text: str = "", fragment: str = "", nofollow: bool = False
    ):
        if not isinstance(url, str):
            got = url.__class__.__name__
            raise TypeError(f"Link urls must be str objects, got {got}")
        self.url: str = url
        self.text: str = text
        self.fragment: str = fragment
        self.nofollow: bool = nofollow
    def __eq__(self, other: Any) -> bool:
        if not isinstance(other, Link):
            raise NotImplementedError
        return (
            self.url == other.url
            and self.text == other.text
            and self.fragment == other.fragment
            and self.nofollow == other.nofollow
        )
    def __hash__(self) -> int:
        return (
            hash(self.url) ^ hash(self.text) ^ hash(self.fragment) ^ hash(self.nofollow)
        )
    def __repr__(self) -> str:
        return (
            f"Link(url={self.url!r}, text={self.text!r}, "
            f"fragment={self.fragment!r}, nofollow={self.nofollow!r})"
        )
```

在`Link`类中，`__slots__`被定义为`["url", "text", "fragment", "nofollow"]`。由于这一点，`Link`类的实例只能有这四个属性。Scrapy 用于网络爬虫，其许多用例可能涉及创建大量的`Link`类实例。由于`Link`被定义为带槽的类，与使用普通类相比，程序的内存占用减少了。

# 使用 `__getattr__` 和 `__getattribute__` 访问属性

Python 提供了几个内置方法来控制类属性的访问方式：

1.  `__getattribute__`:
    类的 `__getattribute__` 特殊方法在访问类的属性时自动被调用。它拦截了访问任何属性的每一个尝试，无论该属性实际上是否存在于对象上。它可以被重写以在每次访问属性时实现自定义行为。

2.  `__getattr__`:
    与 `__getattribute__` 不同，`__getattr__` 仅在访问的属性不存在于对象上时被调用。它作为一个后备方法来处理那些否则会引发 `AttributeError` 的属性查找。

以下示例展示了 `__getattribute__` 的用法，来自 `Ray` 库，这是一个帮助扩展 AI 工作负载和应用的库：

```python
# 文件：python/ray/tune/tuner.py
class Tuner:
...
@classmethod
def restore(
cls,
path: str,
trainable: Union[str, Callable, Type[Trainable], "BaseTrainer"],
resume_unfinished: bool = True,
resume_errored: bool = False,
restart_errored: bool = False,
param_space: Optional[Dict[str, Any]] = None,
storage_filesystem: Optional[pyarrow.fs.FileSystem] = None,
_resume_config: Optional[ResumeConfig] = None,
) -> "Tuner":
"""在之前失败的运行后恢复 Tuner。"""
...
def __getattribute__(self, item):
if item == "restore":
raise AttributeError(
"`Tuner.restore()` 是一个类方法，不能在实例上调用。请使用 `tuner = Tuner.restore(...)` 来实例化 Tuner。"
)
return super().__getattribute__(item)
```

在这里，`__getattribute__` 被用来检查对象上的属性访问，并在尝试访问 `restore` 方法时引发错误。

重写 `__getattribute__` 需要谨慎处理，以避免无限递归和其他问题。通常，为了在自定义 `__getattribute__` 中安全地访问实例的其他属性而不引起递归，我们可以在其中使用 `super().__getattribute__(attr_name)`，如上所示。

```python
# 文件：gym/core.py
class Wrapper(Env[ObsType, ActType]):
def __init__(self, env: Env):
"""包装环境以允许对 :meth:`step` 和 :meth:`reset` 方法进行模块化转换。
Args:
env: 要包装的环境
"""
self.env = env
...
self._metadata: Optional[dict] = None
def __getattr__(self, name):
"""返回具有 ``name`` 的属性，除非 ``name`` 以下划线开头。"""
if name.startswith("_"):  # (1)
raise AttributeError(f"访问以下划线开头的私有属性 '{name}' 是禁止的")
return getattr(self.env, name)
```

在提供的代码中，`__getattr__` 方法在 `Wrapper` 类中被重写。它通过检查属性名称来工作。

1.  如果属性名称以下划线开头，它将引发 `AttributeError`。这用于强制执行以下划线开头的名称的类似私有约定。
2.  如果属性名称不以下划线开头，它将尝试在 `self.env` 对象中访问该属性。它作为访问 `self.env` 属性的包装器。

`__getattr__` 方法可用于：

*   创建实现某种“懒”行为的对象，其中某些属性可以在需要时生成
*   实现未指定属性的默认行为或为缺失属性提供有信息性的错误消息
*   实现类似于代理或包装器（如上所示来自 `OpenAI gym` 的示例）的模式

# 数据类

数据类是在 Python 3.7 中引入的，用于简化主要用于存储数据的类的创建。它们将有助于减少类中常用的许多样板代码，并为主要设计用于存储数据的类提供更易读的表示。

以下是用传统方法初始化类并提供 `__repr__` 方法的代码：

```python
class Application:
def __init__(self, name, requirements, constraints=None, path='', executable_links=None, executables_dir=()):
self.name = name
self.requirements = requirements
self.constraints = {} if constraints is None else constraints
self.path = path
self.executable_links = [] if executable_links is None else executable_links
self.executables_dir = executables_dir
self.additional_items = []
def __repr__(self):
return f'Application({self.name!r},{self.requirements!r},{self.constraints!r},{self.path!r},{self.executable_links!r},{self.executables_dir!r},{self.additional_items!r})'
```

使用数据类可以简化上述代码，如下所示：

```python
@dataclass
class Application:
name: str
requirements: List[Requirement]
constraints: Dict[str, str] = field(default_factory=dict)
path: str = ''
executable_links: List[str] = field(default_factory=list)
executable_dir: Tuple[str] = ()
additional_items: List[str] = field(init=False, default_factory=list)
```

数据类版本更具有声明性，代码更少，支持 `typing`，并包括自动生成的 (`__repr__` 和 `__init__`) 方法。

### 冻结数据类

数据类装饰器有一个 `frozen` 属性。如果设置为 `true`，则字段在创建数据类实例后不能被修改。

以下是从 `OpenAI evals` 库中的代码，展示了冻结数据类的用法：

```python
# 文件：openai/evals/elsuite/hr_ml_agent_bench/schema.py
@dataclass(frozen=True)
class ActionInfo:
    name: str
    description: str
    usage: dict
    return_value: str
    function: str
    is_primitive: bool = False

@dataclass(frozen=True)
class Action:
    name: str
    args: Union[dict[str, Any], str]

@dataclass(frozen=True)
class Step:
    action: Action
    observation: str  # What was returned
    timestamp: float  # When the action was taken
```

这里使用的数据类旨在存储基准测试相关的数据，并且它们被设置为冻结，以防止在实例化后意外修改。

### 数据类字段

数据类的字段定义为类属性，可以使用 `field()` 函数自定义这些字段的行为。这可以用来指定默认值、分配任意元数据等。

以下是从 `homeassistant` 库中的代码片段，它使用 `dataclasses.field` 来指定属性的默认值：

```python
# 文件：homeassistant/components/zha/core/helpers.py
@dataclasses.dataclass(kw_only=True, slots=True)
class ZHAData:
    """ZHA 组件数据存储在 `hass.data` 中。"""
    yaml_config: ConfigType = dataclasses.field(default_factory=dict)
    platforms: collections.defaultdict[Platform, list] = dataclasses.field(
        default_factory=lambda: collections.defaultdict(list)
    )
    gateway: ZHAGateway | None = dataclasses.field(default=None)
    device_trigger_cache: dict[str, tuple[str, dict]] = dataclasses.field(
        default_factory=dict
    )
    allow_polling: bool = dataclasses.field(default=False)
```

可以看到，通过指定 `field()` 的 `default` 和 `default_factory` 参数，为属性分配了默认值。

### Post Init

`__post_init__` 方法可以在数据类初始化后执行验证/修改等操作。

以下代码片段展示了如何使用 `__post_init__` 进行验证：

```python
# 文件：raiden/transfer/state_change.py
@dataclass(frozen=True)
class ContractReceiveNewTokenNetwork(ContractReceiveStateChange):
    """在令牌网络注册表中注册了一个新令牌。"""
    token_network_registry_address: TokenNetworkRegistryAddress
    token_network: TokenNetworkState

    def __post_init__(self) -> None:
        super().__post_init__()
        typecheck(self.token_network, TokenNetworkState)
```

在这里，`__post_init__` 用于检查数据类中的 `token_network` 字段的类型。该函数将在使用 `token_network_registry_address` 和 `token_network` 字段值初始化数据类后自动调用。然后它调用自定义函数 `typecheck` 来验证 `token_network` 属性是否提供了正确的类型。

## 继承

继承是面向对象编程中的一个概念，允许一个类（称为子类或派生类）从另一个类（称为超类或父类）继承属性和方法。

### Python 中的继承

Python 通过简单灵活的语法支持继承。Python 支持复杂的继承类型，如多重继承和多级继承。

#### 多重继承

当一个类从多个父类继承时，就发生了多重继承。这允许子类访问多个父类的属性和方法。

`Django` 使用多重继承来定义其 `BaseDeleteView` 类。它是一个基类，有助于创建支持项目删除的 Django 视图。它从三个类继承：`DeletionMixin`、`FormMixin` 和 `BaseDetailView`。

*父类 1—`DeletionMixin`*：删除对象的基类。

```python
# 文件：django/views/generic/edit.py
class DeletionMixin:
    """提供删除对象的能力。"""
    success_url = None

    def delete(self, request, *args, **kwargs):
        """
        在获取的对象上调用 delete() 方法，然后重定向到成功 URL。
        """
        self.object = self.get_object()
        success_url = self.get_success_url()
        self.object.delete()
        return HttpResponseRedirect(success_url)

    # 为现在仅接受 GET 和 POST 的浏览器添加支持。
    def post(self, request, *args, **kwargs):
        return self.delete(request, *args, **kwargs)

    def get_success_url(self):
        if self.success_url:
            return self.success_url.format(**self.object.__dict__)
        else:
            raise ImproperlyConfigured("没有要重定向的 URL。提供 success_url。")
```

*父类 2—`FormMixin`*：帮助显示表单的基类。

```python
# 文件：django/views/generic/edit.py
class FormMixin(ContextMixin):
    """提供在请求中显示和处理表单的方法。"""
    initial = {}
    form_class = None
    success_url = None
    prefix = None

    def get_initial(self):
        """返回用于此视图的表单的初始数据。"""
        return self.initial.copy()

    def get_prefix(self):
        """返回用于表单的前缀。"""
        return self.prefix

    def get_form_class(self):
        """返回要使用的表单类。"""
        return self.form_class

    def get_form(self, form_class=None):
        """返回用于此视图的表单实例。"""
        if form_class is None:
            form_class = self.get_form_class()
        return form_class(**self.get_form_kwargs())

    def get_form_kwargs(self):
        """返回用于实例化表单的关键字参数。"""
        kwargs = {
            "initial": self.get_initial(),
            "prefix": self.get_prefix(),
        }
        if self.request.method in ("POST", "PUT"):
            kwargs.update(
                {
                    "data": self.request.POST,
                    "files": self.request.FILES,
                }
            )
        return kwargs

    def get_success_url(self):
        """返回处理有效表单后重定向到的 URL。"""
        if not self.success_url:
            raise ImproperlyConfigured("没有要重定向的 URL。提供 success_url。")
        return str(self.success_url)  # success_url 可能是延迟的
    ...
```

*父类 3—`BaseDetailView`*：显示单个对象的基类。它从两个父类继承。

```python
# 文件：django/views/generic/detail.py
class BaseDetailView(SingleObjectMixin, View):
    """显示单个对象的基视图。"""
    def get(self, request, *args, **kwargs):
        self.object = self.get_object()
        context = self.get_context_data(object=self.object)
        return self.render_to_response(context)
```

`BaseDeleteView` 类从三个父类继承，以获取和显示对象，获取删除确认，并从数据库执行实际的删除操作。

```python
# 文件：django/views/generic/edit.py
class BaseDeleteView(DeletionMixin, FormMixin, BaseDetailView):
    """
    删除对象的基视图。
    使用此基类需要子类化以提供响应混合。
    """
    form_class = Form

    def post(self, request, *args, **kwargs):
        # 在常规表单处理流程之前设置 self.object。
        # 内联，因为将 DeletionMixin 作为第一个基类，对于 get_success_url()，
        # 使用 super() 与 ProcessFormView 结合会过于复杂。
        self.object = self.get_object()
        form = self.get_form()
        if form.is_valid():
            return self.form_valid(form)
        else:
            return self.form_invalid(form)

    def form_valid(self, form):
        success_url = self.get_success_url()
        self.object.delete()
        return HttpResponseRedirect(success_url)
```

在这里，子类从多个父类组合功能以实现所需的行为。

# 多级继承

当一个类从一个类派生，而这个类又从一个类派生时，就发生了多级继承。这创建了一个继承链，每个级别都从上一个级别继承。

ORM 库 `SQLAlchemy` 利用多级继承来定义通用基类并为每个支持的数据库实现创建专门的子类。

方言是 SQLAlchemy 用于与各种数据库实现通信的系统。以下代码片段展示了如何使用多重继承来定义 MariaDB 方言，该方言用于通过库连接 MariaDB 数据库。

## 代码示例

`Dialect` 作为接口，定义了子类应实现的所有可能的属性和方法：

```python
# 文件：lib/sqlalchemy/engine/interfaces.py
class Dialect(EventTarget):
    """定义特定数据库和 DB-API 组合的行为。
    任何与数据库相关的元数据定义、SQL 查询生成、执行、结果集处理或其他任何在不同数据库之间有所不同的方面，都在 Dialect 的一般类别下定义。
    Dialect 充当其他特定数据库对象实现（包括 ExecutionContext、Compiled、DefaultGenerator 和 TypeEngine）的工厂。
    .. note:: 第三方方言不应直接继承自 :class:`.Dialect`。
             相反，应继承自 :class:`.default.DefaultDialect` 或其子类。
    """
    CACHE_HIT = CacheStats.CACHE_HIT
    CACHE_MISS = CacheStats.CACHE_MISS
    CACHING_DISABLED = CacheStats.CACHING_DISABLED
    NO_CACHE_KEY = CacheStats.NO_CACHE_KEY
    NO_DIALECT_SUPPORT = CacheStats.NO_DIALECT_SUPPORT
    dispatch: dispatcher[Dialect]
    name: str
    """从 DBAPI 中立的视角识别方言的名称（例如 'sqlite'）
    """
    driver: str
    """识别方言 DBAPI 的名称"""
    dialect_description: str
    dbapi: Optional[ModuleType]
    """对 DBAPI 模块对象的引用。
    SQLAlchemy 方言使用 classmethod :meth:`.Dialect.import_dbapi` 导入 DBAPI 模块。
    其理由是，任何方言模块都可以导入并用于生成 SQL 语句，而无需安装实际的 DBAPI 驱动程序。
    只有在使用 :func:`.create_engine` 构造 :class:`.Engine` 时，才会导入 DBAPI；
    在那个时刻，创建过程将分配 DBAPI 模块到该属性。
    因此，方言应实现 :meth:`.Dialect.import_dbapi`，该实现将导入必要的模块并返回它，然后在方言代码中通过 ``self.dbapi`` 来引用 DBAPI 模块的内容。
    .. versionchanged:: :attr:`.Dialect.dbapi` 属性仅用于每个 :class:`.Dialect` 实例对 DBAPI 模块的引用。
       之前未完全记录的 ``.Dialect.dbapi()`` classmethod 已弃用，并由 :meth:`.Dialect.import_dbapi` 取代。
    """
    supports_alter: bool
    """如果数据库支持 ``ALTER TABLE``，则为 ``True`` - 仅在特定情况下用于生成外键约束
    """
    max_identifier_length: int
    """标识符名称的最大长度"""
    supports_server_side_cursors: bool
    """指示方言是否支持服务器端游标"""
    supports_default_values: bool
    """方言支持 INSERT... DEFAULT VALUES 语法"""
    ...
    default_sequence_base: int
    """将作为 CREATE SEQUENCE DDL 语句中 "START WITH" 部分的默认值。
    """
    ...
    def get_isolation_level(
        self, dbapi_connection: DBAPIConnection
    ) -> IsolationLevel:
        """给定一个 DBAPI 连接，返回其隔离级别。
        当与 :class:`_engine.Connection` 对象一起工作时，
        相应的 DBAPI 连接可以通过 :attr:`_engine.Connection.connection` 访问器获取。
        请注意，这是一个方言级别的函数，它用于实现 :class:`_engine.Connection` 和 :class:`_engine.Engine` 隔离级别功能的一部分；
        这些 API 应适用于大多数典型用例。
        .. seealso::
            :meth:`_engine.Connection.get_isolation_level`
            - 查看当前级别
            :attr:`_engine.Connection.default_isolation_level`
            - 查看默认级别
            :paramref:`.Connection.execution_options.isolation_level` -
            为每个 :class:`_engine.Connection` 隔离级别设置
            :paramref:`_sa.create_engine.isolation_level` -
            为每个 :class:`_engine.Engine` 隔离级别设置
        """
        raise NotImplementedError()
    def get_default_isolation_level(
        self, dbapi_conn: DBAPIConnection
    ) -> IsolationLevel:
        """给定一个 DBAPI 连接，返回其隔离级别，或
        如果无法检索，则返回默认隔离级别。
        此方法可能只能引发 NotImplementedError 并
        **不得引发任何其他异常**，因为它在首次连接时隐式使用。
        对于支持隔离级别设置的字节码，此方法**必须返回一个值**，
        因为这个级别是在进行每个连接的隔离级别更改时将回滚到的级别。
        此方法默认使用 :meth:`.Dialect.get_isolation_level` 方法，除非方言覆盖它。
        .. versionadded:: 1.3.22
        """
        raise NotImplementedError()
```

通过继承此接口，创建了一个 `DefaultDialect` 类，它由多个实现中的常见默认行为组成：

```python
# 文件：lib/sqlalchemy/engine/default.py
class DefaultDialect(Dialect):
    """Dialect 的默认实现"""
    statement_compiler = compiler.SQLCompiler
    ddl_compiler = compiler.DDLCompiler
    type_compiler_cls = compiler.GenericTypeCompiler
    preparer = compiler.IdentifierPreparer
    supports_alter = True
    supports_comments = False
    ...
    connection_characteristics = util.immutabledict(
        {
            "isolation_level": characteristics.IsolationLevelCharacteristic(),
            "logging_token": characteristics.LoggingTokenCharacteristic(),
        }
    )
    engine_config_types: Mapping[str, Any] = util.immutabledict(
        {
            "pool_timeout": util.asint,
            "echo": util.bool_or_str("debug"),
            "echo_pool": util.bool_or_str("debug"),
            "pool_recycle": util.asint,
            "pool_size": util.asint,
            "max_overflow": util.asint,
            "future": util.asbool,
        }
    )

    # 如果 NUMERIC 类型
    # 返回 decimal.Decimal。
    # 不是 FLOAT 类型。
    supports_native_decimal = False
    name = "default"

    # 截断任何标识符的长度。
    max_identifier_length = 9999
    _user_defined_max_identifier_length: Optional[int] = None
    isolation_level: Optional[str] = None

    # max_identifier_length 的子类别。
    # 目前这些适用于 MySQL，它允许别名名称为 255，但 DDL 名称仅为 64。
    max_index_name_length: Optional[int] = None
    max_constraint_name_length: Optional[int] = None
    supports_sane_rowcount = True
    supports_sane_multi_rowcount = True
    colspecs: MutableMapping[Type[TypeEngine[Any]], Type[TypeEngine[Any]]] = {}
    default_paramstyle = "named"
    supports_default_values = False
    """方言支持 INSERT... DEFAULT VALUES 语法"""
    ...
    def __init__(
        self,
        paramstyle: Optional[_ParamStyle] = None,
        isolation_level: Optional[IsolationLevel] = None,
        dbapi: Optional[ModuleType] = None,
        implicit_returning: Literal[True] = True,
        supports_native_boolean: Optional[bool] = None,
        max_identifier_length: Optional[int] = None,
        label_length: Optional[int] = None,
        insertmanyvalues_page_size: Union[_NoArg, int] = _NoArg.NO_ARG,
        use_insertmanyvalues: Optional[bool] = None,

        # util.deprecated_params decorator cannot render the
        # Linting.NO_LINTING constant
        compiler_linting: Linting = int(compiler.NO_LINTING),  # type: ignore
        server_side_cursors: bool = False,
        **kwargs: Any,
    ):
        if server_side_cursors:
            if not self.supports_server_side_cursors:
                raise exc.ArgumentError(
                    "Dialect %s does not support server side cursors" % self
                )
            else:
                self.server_side_cursors = True
        if getattr(self, "use_setinputsizes", False):
            util.warn_deprecated(
                "The dialect-level use_setinputsizes attribute is "
                "deprecated.  Please use "
                "bind_typing = BindTyping.SETINPUTSIZES",
                "2.0",
            )
            self.bind_typing = interfaces.BindTyping.SETINPUTSIZES
        self.positional = False
        self._ischema = None
        self.dbapi = dbapi
        ...
```

特定的方言，如 `MySQLDialect`，继承自 `DefaultDialect`，并覆盖必要的属性和方法：

```python
# 文件：lib/sqlalchemy/dialects/mysql/base.py
class MySQLDialect(default.DefaultDialect):
    """MySQL 方言的详细信息。
    不直接用于应用程序代码。
    """
    name = "mysql"
    supports_statement_cache = True
    supports_alter = True
    div_is_floordiv = False
    supports_native_enum = True
    returns_native_bytes = True
    supports_sequences = False  # MySQL 的默认值 ...
    # ... 在 initialize()中可能更新为 True，适用于 MariaDB 10.3+
    sequences_optional = False
    supports_for_update_of = False  # MySQL 的默认值 ...
    # ... 在 initialize()中可能更新为 True，适用于 MySQL 8+
    ...
    supports_comments = True
    inline_comments = True
    default_paramstyle = "format"
    colspecs = colspecs
    cte_follows_insert = True
    statement_compiler = MySQLCompiler
    ddl_compiler = MySQLDDLCompiler
    type_compiler_cls = MySQLTypeCompiler
    ischema_names = ischema_names
    preparer = MySQLIdentifierPreparer
    is_mariadb = False
    _mariadb_normalized_version_info = None
    ...
    def __init__(
        self,
        json_serializer=None,
        json_deserializer=None,
        is_mariadb=None,
        **kwargs,
    ):
        kwargs.pop("use_ansiquotes", None)  # 旧版
        default.DefaultDialect.__init__(self, **kwargs)
        self._json_serializer = json_serializer
        self._json_deserializer = json_deserializer
        self._set_mariadb(is_mariadb, None)
    def get_isolation_level_values(self, dbapi_conn):
        return (
            "SERIALIZABLE",
            "READ UNCOMMITTED",
            "READ COMMITTED",
            "REPEATABLE READ",
        )
    def set_isolation_level(self, dbapi_connection, level):
        cursor = dbapi_connection.cursor()
        cursor.execute(f"SET SESSION TRANSACTION ISOLATION LEVEL {level}")
        cursor.execute("COMMIT")
        cursor.close()
    ...
```

MariaDB 数据库是 MySQL 的一个分支，因此其方言基于 `MySQLDialect` 构建，并根据需要覆盖行为：

```python
# 文件：lib/sqlalchemy/dialects/mysql/mariadb.py
class MariaDBDialect(MySQLDialect):
    is_mariadb = True
    supports_statement_cache = True
    supports_native_uuid = True
    _allows_uuid_binds = True
    name = "mariadb"
    preparer = MariaDBIdentifierPreparer
    colspecs = util.update_copy(MySQLDialect.colspecs, {Uuid: _MariaDBUUID})
    def initialize(self, connection):
        super().initialize(connection)
        self.supports_native_uuid = (
            self.server_version_info is not None
            and self.server_version_info >= (10, 7)
        )
    def loader(driver):
        dialect_mod = __import__(
            "sqlalchemy.dialects.mysql.%s" % driver
        ).dialects.mysql
        ...
```

`MariaDBDialect` 从 `MySQLDialect` 中覆盖了很少的方法和属性，因为它们共享许多共同的行为。

### 方法解析顺序

方法解析顺序（MRO）指定了在执行方法或访问属性时搜索基类的顺序。类的 MRO 是一个有序的类列表（包括子类及其超类），用于在子类对象中考虑方法调用和属性查找。

可以使用类的`__mro__`属性和`mro`方法来获取其方法解析顺序。用于 MRO 计算的算法遵循以下规则：

1.  类总是先于其父类。
2.  父类的顺序被保留（如它们出现在子类定义中）。

下面的代码片段展示了在多重继承的情况下 MRO 的计算：

```python
class A:
    def method1(self):
        print("A")
    def method2(self):
        print("A")
    def method3(self):
        print("A")
class B(A):
    def method1(self):
        print("B")
class C(A):
    def method1(self):
        print("C")
    def method2(self):
        print("C")
class D(B, C):
    pass
d = D()
print(D.mro())

# 输出：[<class '__main__.D'>, <class '__main__.B'>, <class '__main__.C'>, <class '__main__.A'>, <class 'object'>]

# MRO 是 D -> B -> C -> A
d.method1()  # 输出：B
d.method2()  # 输出：C
d.method3()  # 输出：A
```

上面的例子显示，方法根据 MRO 规则以`D -> B -> C -> A`的顺序解析。

### 内置的 super

`super`内置函数用于调用父类的方法。它对于访问在类中已覆盖的继承方法非常有用。

在下面的示例代码片段中，来自`Scrapy`的`JsonLinesItemExporter`使用`super()`初始化其基类`BaseItemExporter`：

```python
# 文件：scrapy/exporters.py
class BaseItemExporter:
    def __init__(self, *, dont_fail: bool = False, **kwargs: Any):
        self._kwargs: Dict[str, Any] = kwargs
        self._configure(kwargs, dont_fail=dont_fail)
    def _configure(self, options: Dict[str, Any], dont_fail: bool = False) -> None:
        """通过从`options`字典中弹出选项来配置导出器。
        如果设置了 dont_fail，则不会在遇到意外的选项时引发异常
        （对于在子类的`__init__`方法中使用关键字参数很有用）
        """
        self.encoding: Optional[str] = options.pop("encoding", None)
        self.fields_to_export: Union[Mapping[str, str], Iterable[str], None] = (
            options.pop("fields_to_export", None)
        )
        ...
    def export_item(self, item: Any) -> None:
        raise NotImplementedError
    ...
    def serialize_field(
        self, field: Union[Mapping[str, Any], Field], name: str, value: Any
    ) -> Any:
        serializer: Callable[[Any], Any] = field.get("serializer", lambda x: x)
        return serializer(value)
    def _get_serialized_fields(
        self, item: Any, default_value: Any = None, include_empty: Optional[bool] = None
    ) -> Iterable[Tuple[str, Any]]:
        """返回要导出的字段作为元组的可迭代对象
        (name, serialized_value)
        """
        item = ItemAdapter(item)
        ...
        for field_name in field_iter:
            if isinstance(field_name, str):
                item_field, output_field = field_name, field_name
            else:
                item_field, output_field = field_name
            if item_field in item:
                field_meta = item.get_field_meta(item_field)
                value = self.serialize_field(field_meta, output_field, item[item_field])
            else:
                value = default_value
            yield output_field, value
class JsonLinesItemExporter(BaseItemExporter):
    def __init__(self, file: BytesIO, **kwargs: Any):
        super().__init__(dont_fail=True, **kwargs)
        self.file: BytesIO = file
        self._kwargs.setdefault("ensure_ascii", not self.encoding)
        self.encoder: JSONEncoder = ScrapyJSONEncoder(**self._kwargs)
    def export_item(self, item: Any) -> None:
        itemdict = dict(self._get_serialized_fields(item))
        data = self.encoder.encode(itemdict) + "\n"
        self.file.write(to_bytes(data, self.encoding))
```

在这里，`JsonLinesItemExporter`类的`__init__`方法也使用`super().__init__`初始化其基类，以便可以利用从基类`BaseItemExporter`继承的方法。这也可以通过以下调用完成：

`BaseItemExporter.__init__(self, dont_fail=True, **kwargs)`

#### 在多重继承中使用 super

`super()`在多重继承场景中也非常有用。

从 Python 文档中，`super`的签名如下：

`class super(type, object_or_type=None)`

*   返回一个代理对象，将方法调用委托给`type`的父类或兄弟类。
*   `object_or_type`确定要搜索的方法解析顺序。搜索从紧随`type`之后的类开始。

下面的代码片段展示了多重继承的一个例子，其中类 C 从类`A`和`B`继承：

```python
class A:
    def __init__(self):
        print("初始化类 A")
        self.a = "类 A"
    def display(self):
        print("来自类 A 的方法调用")
class B:
    def __init__(self):
        print("初始化类 B")
        self.b = "类 B"
    def display(self):
        print("来自类 B 的方法调用")
class C(A, B):
    def __init__(self):
        super().__init__()  # 由于 MRO 调用 A 的 __init__
        super(A, self).__init__()  # 由于 MRO 在 A 之后调用 B 的 __init__
        print("初始化类 C")
        self.c = "类 C"
    def display(self):
        super().display()  # 由于 MRO 调用 A 的 display
        super(A, self).display()  # 由于 MRO 在 A 之后调用 B 的 display
        print("来自类 C 的方法调用")
c_instance = C()
c_instance.display()
"""输出：
初始化类 A
初始化类 B
初始化类 C
来自类 A 的方法调用
来自类 B 的方法调用
来自类 C 的方法调用
"""
```

如上例所示，不带参数的`super()`调用将根据 MRO 调用类`A`的方法。要专门访问类`B`的方法，使用`super(A, self)`，因为`B`在 MRO 中紧随类`A`之后。

### 内置对象

`object`是 Python 中所有类的基类。`object`上的方法可以直接在任何类中调用。

在其他超类的情况下，这种行为是相同的。使用超类名称，可以在子类内部调用其方法，例如`Superclass.method(self, *args, **kwargs)`。

使用`object`的调用通常是为了通过调用在最终基类中找到的未修改的方法定义来覆盖当前类中的某些行为或限制。

这种用法的一个例子是在`celery`，一个任务队列中：

```python
# celery/local.py
class Proxy:
    """Proxy to another object."""
    __slots__ = ('__local', '__args', '__kwargs', '__dict__')
    def __init__(self, local,
                 args=None, kwargs=None, name=None, __doc__=None):
        object.__setattr__(self, '_Proxy__local', local)
        object.__setattr__(self, '_Proxy__args', args or ())
        object.__setattr__(self, '_Proxy__kwargs', kwargs or {})
        if name is not None:
            object.__setattr__(self, '__custom_name__', name)
        if __doc__ is not None:
            object.__setattr__(self, '__doc__', __doc__)
        ...
```

`Proxy`类被定义为槽类。为了添加一些不在类槽中的属性，使用了`object.__setattr__`。调用`self.attribute`或`setattr(self, attribute_name)`将导致错误，因为该类是槽化的。这是通过使用`object`基类调用来重写的。

### 继承的替代方案

有时，继承可能导致如下复杂性：

*   *紧密耦合*：基类与其子类之间的强依赖关系
*   *子类爆炸*：随着需求的增长，子类的数量增加，以适应微小的行为变化

根据情况，还可以采用各种其他设计方法。其中一些包括：

1.  *组合*：而不是创建子类，我们可以将其他类的实例作为属性包含在内。
2.  *使用混合*：这些是用于向子类提供专用功能的专用类。
3.  *委托*：在委托中，一个对象通过将其传递给另一个（受委托者）来处理请求。

## 混合

混合是用于向其他类提供常用功能的类。这些类不打算被实例化。

混合类概念在 Python 文档中没有正式定义；相反，它是一种用于促进代码重用的设计模式。这种模式在开源项目和各种 CPython 模块中很普遍。它们通过继承扩展类功能，提供了一种灵活的重用代码的方式。

Django 提供了混合来强制执行访问控制和权限检查。这些被使用 Django 的项目用于实现授权：

```python
# 文件：django/contrib/auth/mixins.py
class AccessMixin:
    """
    抽象 CBV 混合，为访问混合提供相同可定制的功能。
    """
    login_url = None
    permission_denied_message = ""
    raise_exception = False
    redirect_field_name = REDIRECT_FIELD_NAME
    def get_login_url(self):
        """
        覆盖此方法以覆盖 login_url 属性。
        """
        login_url = self.login_url or settings.LOGIN_URL
        if not login_url:
            raise ImproperlyConfigured(
                f"{self.__class__.__name__} 缺少 login_url 属性。定义 "
                f"{self.__class__.__name__}.login_url，settings.LOGIN_URL，或覆盖 "
                f"{self.__class__.__name__}.get_login_url()."
            )
        return str(login_url)
    def get_permission_denied_message(self):
        """
        覆盖此方法以覆盖 permission_denied_message 属性。
        """
        return self.permission_denied_message
    def handle_no_permission(self):
        if self.raise_exception or self.request.user.is_authenticated:
            raise PermissionDenied(self.get_permission_denied_message())
        ...
        return redirect_to_login(
            path,
            resolved_login_url,
            self.get_redirect_field_name(),
        )
        ...
class PermissionRequiredMixin(AccessMixin):
    """验证当前用户是否具有所有指定的权限。"""
    permission_required = None
    def get_permission_required(self):
        """
        覆盖此方法以覆盖 permission_required 属性。必须返回一个可迭代对象。
        """
        if self.permission_required is None:
            raise ImproperlyConfigured(
                f"{self.__class__.__name__} 缺少 permission_required 属性。定义 "
                f"{self.__class__.__name__}.permission_required，或覆盖 "
                f"{self.__class__.__name__}.get_permission_required()."
            )
        if isinstance(self.permission_required, str):
            perms = (self.permission_required,)
        else:
            perms = self.permission_required
        return perms
    def has_permission(self):
        """
        覆盖此方法以自定义检查权限的方式。
        """
        perms = self.get_permission_required()
        return self.request.user.has_perms(perms)
    def dispatch(self, request, *args, **kwargs):
        if not self.has_permission():
            return self.handle_no_permission()
        return super().dispatch(request, *args, **kwargs)
```

Django 提供了以下：

*   `AccessMixin`用于处理基于当前用户的访问控制。
*   `PermissionRequiredMixin`基于`AccessMixin`来检查用户是否具有所有必需的权限（通常用于基于角色的访问控制系统）。

可以看出，在`PermissionRequiredMixin`中，重写了`dispatch`方法，并且只有在权限检查成功完成后才调用父`dispatch`。在 Django 中，`dispatch`方法负责处理来自前端的前端 HTTP 请求。

Pretalx，一个流行的基于 Django 的事件管理系统，从 Django 继承了`PermissionRequiredMixin`：

# 文件：src/pretalx/common/mixins/views.py
```python
class PermissionRequired(PermissionRequiredMixin):
    def __init__(self, *args, **kwargs):
        super().__init__(*args, **kwargs)
        if not hasattr(self, "get_permission_object"):
            for key in ("permission_object", "object"):
                if getattr(self, key, None):
                    self.get_permission_object = lambda self: getattr(self, key)  # noqa
    def has_permission(self):
        result = super().has_permission()
        if not result:
            request = getattr(self, "request", None)
            if request and hasattr(request, "event"):
                key = f"pretalx_event_access_{request.event.pk}"
                if key in request.session:
                    sparent = SessionStore(request.session.get(key))
                    parentdata = []
                    with suppress(Exception):
                        parentdata = sparent.load()
                    return "event_access" in parentdata
        return result
    def get_login_url(self):
        """我们这样做是为了避免泄露现有页面的数据。"""
        raise Http404()
    def handle_no_permission(self):
        request = getattr(self, "request", None)
        if (
            request
            and hasattr(request, "event")
            and request.user.is_anonymous
            and "cfp" in request.resolver_match.namespaces
        ):
            params = "&" + request.GET.urlencode() if request.GET else ""
            return redirect(
                request.event.urls.login + f"?next={quote(request.path)}" + params
            )
        raise Http404()
```
一些方法根据应用需求进行了重写。

此混入类用于实现以下 Django 视图的访问控制，用于显示活动主页：

# 文件：src/pretalx/cfp/views/event.py
```python
class EventPageMixin(PermissionRequired):
    permission_required = "cfp.view_event"
    def get_permission_object(self):
        return getattr(self.request, "event", None)
class EventStartPage(EventPageMixin, TemplateView):
    template_name = "cfp/event/index.html"
    @context
    def has_submissions(self):
        return (
            not self.request.user.is_anonymous
            and self.request.event.submissions.filter(
                speakers__in=[self.request.user]
            ).exists()
        )
    @context
    def has_featured(self):
        return self.request.event.submissions.filter(is_featured=True).exists()
    @context
    def submit_qs(self):
        params = [
            (key, self.request.GET.get(key))
            for key in ["track", "submission_type", "access_code"]
            if self.request.GET.get(key) is not None
        ]
        return f"?{urlencode(params)}" if params else ""
```
在视图文件中，创建了一个 `EventPageMixin` 类，并定义了请求页面的权限（`cfp.view_event`）。`EventStartPage` Django 视图继承了这个混入类。Django 调用视图的 `dispatch` 方法来响应用户访问页面的请求，因此，每当访问此视图时，都会调用 `PermissionRequiredMixin` 的 `dispatch` 方法。在成功检查 `cfp.view_event` 权限后，视图将被渲染。

## 不应使用类的情况
类可以帮助我们利用面向对象编程范式在代码中模拟现实世界的实体。Python 不是纯粹的面向对象语言，我们可以不使用类来编写 Python 代码。

以下是一些可能不是最佳选择的情况：

1.  `简短、简单的脚本`：只有一两个相关方法的简短脚本可能可以用函数而不是类来建模。
2.  `重点是数据`：当重点是数据（而不是其操作）时，我们应该使用适当的数据结构、`namedtuples` 或 `dataclasses` 来表示数据，而不是选择传统的类。
3.  `性能至关重要`：与使用函数相比，类会增加一些开销。当脚本需要权衡性能与可读性或可维护性时，应首选使用函数。

## 结论
我们已经探讨了 Python 类的各种功能，探讨了改进代码组织、数据管理和灵活性的技术。

以下概念与类和面向对象编程相关，但本章未涉及。我们将在各自的章节中探讨每个概念：

*   `元类（第 10 章）`：介绍自定义类创建过程
*   `Dunder 方法（第 8 章）`：可以覆盖对象行为的特殊方法
*   `抽象基类（第 19 章）`：包含基于继承的模式的抽象基类