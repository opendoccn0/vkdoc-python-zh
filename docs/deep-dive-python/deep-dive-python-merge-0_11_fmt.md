# 11. 类型注解

在上一章中，我们探讨了元类，并看到了它们如何让我们在深度级别自定义类创建和行为——实际上给了我们控制 Python 对象模型本身的能力。

Python 是一种动态类型语言。类型仅在运行时分配；一个变量可以在运行时改变其类型。但是，在某些情况下，显式指定类型可能是有益的，类似于 C 或 Java 这样的语言。

类型注解或类型提示可以用来表示函数/方法的变量、参数和返回值的类型。类型注解只是我们理解的提示，Python 解释器不会检查这些。

类型注解是在 Python 3.5 中引入的（PEP 483 和 484）。

从 PEP 484，该 PEP 正式化了类型注解：

> 此 PEP 旨在提供类型注解的标准语法，使 Python 代码更容易进行静态分析、重构，以及在可能的情况下进行运行时类型检查和（在某些情况下）利用类型信息进行代码生成。

如前所述，类型注解对于在开发过程中早期发现错误、在运行时检查类型等非常有用。在接下来的章节中，我们将看到类型提示用于各种目的的案例。

## 类型检查

```
# 文件：script.py
number = input("你最喜欢的数字是什么？")
print("它是", number + 1)
```

此代码将导致错误，因为 `input()` 返回一个字符串，尝试将数字添加到字符串是不支持的。

我们可以使用像 mypy 这样的静态类型检查库来检查此代码的类型。在安装 mypy 后，运行 `mypy script.py` 将生成以下错误消息：

```
error: 不支持的操作类型 + ("str" 和 "int")
```

由于 mypy 是一个静态类型检查器，上述命令运行时不会执行代码。Mypy 知道 `input` 的返回类型（因为它属于 Python 标准库的一部分），并分析其返回值的用法，以指出潜在的错误。这样，我们捕捉到了可能在运行时引发错误的错误。

## 变量注释

以下是从 mypy 的 cheatsheet 中摘录的一些类型注释变量的示例：

```
# 对于大多数类型，只需在注释中使用类型的名称

# 注意，mypy 通常可以从变量的值中推断出变量的类型，

# 因此，从技术上讲，这些注释是多余的
x: int = 1
x: float = 1.0
x: bool = True
x: str = "test"

# 对于 Python 3.9+上的集合，集合项的类型在括号中
x: list[int] = [1]
x: set[int] = {6, 7}

# 对于映射，我们需要键和值的类型
x: dict[str, float] = {"field": 2.0}  # Python 3.9+

# 对于固定大小的元组，我们指定所有元素的类型
x: tuple[int, str, float] = (3, "yes", 7.5)  # Python 3.9+

# 对于可变大小的元组，我们使用一个类型和省略号
x: tuple[int, ...] = (1, 2, 3)  # Python 3.9+

# 在 Python 3.8 及之前版本，集合类型的名称是大写的，

# 并且类型是从'typing'模块导入的
from typing import List, Set, Dict, Tuple
x: List[int] = [1]
x: Set[int] = {6, 7}
x: Dict[str, float] = {"field": 2.0}
x: Tuple[int, str, float] = (3, "yes", 7.5)
x: Tuple[int, ...] = (1, 2, 3)
from typing import Union, Optional

# 在 Python 3.10+，当某个值可以是几种类型之一时，使用|运算符
x: list[int | str] = [3, 5, "test", "fun"]  # Python 3.10+

# 在早期版本中，使用 Union
x: list[Union[int, str]] = [3, 5, "test", "fun"]

# 使用 Optional[X]表示可能为 None 的值

# Optional[X]与 X | None 或 Union[X, None]相同
x: Optional[str] = "something" if some_condition() else None
if x is not None:

# Mypy 理解由于 if 语句，x 在这里不会是 None
print(x.upper())
```

## 协议

协议是在 Python 3.8 中引入的（PEP 544）。

协议是为类型注释而定义的类，它们使 Python 程序中的鸭子类型（结构子类型化）成为可能。通过定义对象所需的属性和方法，协议使 Python 能够通过结构子类型化进行类型检查。任何具有这些（属性和方法）的对象都可以通过类型检查。

下面的代码来自“Rich”库，该库用于在终端中进行文本格式化：

```
# 文件：rich/rich/_ratio.py
import sys
from typing import List, Optional, Sequence
if sys.version_info >= (3, 8):
from typing import Protocol
else:
from typing_extensions import Protocol  # pragma: no cover
class Edge(Protocol):  #  List[int]:
"""将总空间分割以满足大小、比例和最小大小约束。”
...

# 此函数的 edges 参数接受符合 Edge 协议的对象序列
```

由于 `Protocol` 是在 Python 3.8 中在 typing 模块中引入的，代码中可以看到版本检查。对于较低版本，协议类是从 `typing_extensions` 库导入的，这应该通过 pip 单独安装。

定义了一个名为 `Edge` 的协议，它有三个属性：*size*、*ratio*和*minimum_size*。任何具有匹配属性的对象都可以通过 `Edge` 协议的类型检查。

可以看到，定义的协议类被用来注释一个名为 `ratio_resolve` 的函数，该函数接受一个 `Edge` 类型的序列。序列是一个容器，如列表或元组，它允许通过整数索引访问。

在库的以下测试文件中，我们可以看到 `ratio_resolve` 函数被调用：

```
# 文件：rich/test/test_ratio.py
import pytest
from typing import NamedTuple, Optional
from rich._ratio import ratio_reduce, ratio_resolve
class Edge(NamedTuple):
size: Optional[int] = None
ratio: int = 1
minimum_size: int = 1
def test_ratio_resolve():
...
assert ratio_resolve(100, [Edge(size=100), Edge(ratio=1)]) == [100, 1]
assert ratio_resolve(100, [Edge(ratio=1), Edge(ratio=1)]) == [50, 50]

# 这些将通过类型检查，因为 namedtuple Edge 定义了所有协议属性
```

将 namedtuple (`Edge`) 对象的列表传递给 `ratio_resolve` 函数的 `edges` 参数。由于这个 namedtuple 具有 `Edge` 协议的所有三个必需属性，这种用法将通过类型检查。

除了定义属性外，协议还可以定义作为其成员的函数，并且这些成员函数的存在也将由类型检查器验证。

## TypeVar

类型变量或 typevars 用于在类型注释中表示泛型。它们可以是任何类型（int、str 等），但一旦分配，类型变量就保留其类型信息。

想象一个函数返回 `inp * 3`，其中 `inp` 是函数的参数。这个函数可以与整数和字符串一起工作，因为两者都支持 `*` 操作。当我们传递一个 int 时，返回其数学乘积。传递一个字符串时，它被重复三次，并返回重复后的字符串。在这些变量接受泛型参数的情况下，可以使用 `TypeVar`。注意，在上述情况下，当作为参数传递 int 时，返回 int，而字符串输入则返回字符串输出。Typevars 可以完美地模拟这种情况。

以下示例来自 urllib3，它使用 `TypeVar` 来定义映射的关键和值类型：

```
# 文件：src/urllib3/_collections.py

# 关键类型
_KT = typing.TypeVar("_KT")

# 值类型
_VT = typing.TypeVar("_VT")
...
class RecentlyUsedContainer(typing.Generic[_KT, _VT], typing.MutableMapping[_KT, _VT]):
_container: typing.OrderedDict[_KT, _VT]
_maxsize: int
...
def __getitem__(self, key: _KT) -> _VT:
...
def __setitem__(self, key: _KT, value: _VT) -> None:
evicted_item = None
...
```

在这里，`_KT` 和 `_VT` 分别用于表示键和值类型。这些在 `RecentlyUsedContainer` 类的注释中多次使用。

由于类的 `__getitem__` 和 `__setitem__` 双下划线使用相同的类型变量，类型检查器可以假设如果传递给此类对象的 `__getitem__` 的键是整数类型，则对象的 `__setitem__` 也应该接收相同类型。

## 静态类型检查

可以在类型注释的代码上运行静态类型检查，以在开发周期的早期阶段捕获错误。以下部分显示了在将类型检查引入流行的开源 HTTP 客户端库 urllib3 时发现的错误。

### urllib3

*示例 1*: **默认参数值不正确**

考虑以下函数，该函数存在于 urllib3 中：

```
# 文件：src/urllib3/poolmanager.py

# 添加 mypy 之前的函数签名
def connection_from_pool_key(self,
pool_key,
request_context=None):  # <-----
"""
根据提供的池键获取一个 :class:`urllib3.connectionpool.ConnectionPool`。
``pool_key`` 应该是一个只包含不可变对象的 namedtuple。至少它必须包含 ``scheme``、``host`` 和 ``port`` 字段。
"""
with self.pools.lock:

# 如果方案、主机或端口与现有打开的连接不匹配，则打开一个新的 ConnectionPool。
pool = self.pools.get(pool_key)
if pool:
return pool

# 创建一个所需类型的全新 ConnectionPool
scheme = request_context["scheme"]  # <----
host = request_context["host"]
port = request_context["port"]
...
```

当库开始采用类型注解并使用 mypy 进行类型检查时，他们发现这个函数中存在一个错误。

代码中省略了 `request_context` 参数的必选性。但实际上，该参数是必需的（因为它在函数体内部使用，而没有检查其是否存在），这会导致运行时错误。

在类型检查中使用 mypy 时，由于这个原因报告了一个错误，并按以下方式修复了该错误：

```
# 文件：src/urllib3/poolmanager.py

# 添加 mypy 之后的函数
def connection_from_pool_key(
self, pool_key: PoolKey, request_context: Dict[str, Any]
) -> HTTPConnectionPool:
...
return pool
```

函数体在两种实现之间保持不变。由于 `request_context` 变量在代码中直接使用（没有对它是否为 None 进行任何额外的检查），mypy 检测到错误，并通过将此参数设置为必需的来修复问题。

*示例 2*: **缺少 None 检查**

以下 `increment` 函数用于 urllib3 的重试函数：

```
# 文件：src/urllib3/util/retry.py

# 添加类型注解之前的 increment 函数
def increment(
self,
method=None,
url=None,
response=None,
error=None,
_pool=None,
_stacktrace=None,
):
"""返回一个具有增加重试计数器的新的 Retry 对象。
:param response: 一个响应对象，或 None，如果服务器没有返回响应。
:type response: :class:`~urllib3.response.HTTPResponse`
:param Exception error: 请求过程中遇到的一个错误，或 None，如果响应成功接收。
:return: 一个新的 ``Retry`` 对象。
"""
...
elif error and self._is_read_error(error):

# 读取重试？
if read is False or not self._is_method_retryable(method):
raise reraise(type(error), error, _stacktrace)
elif read is not None:
read -= 1
```

可以看出，`method` 参数默认值为 `None`。

代码通过传递 `method` 作为其参数调用 `_is_method_retryable`。该函数的定义如下：

```
# 文件：src/urllib3/util/retry.py
def _is_method_retryable(self, method):
""" 检查给定的 HTTP 方法是否应该重试，这取决于它是否包含在方法白名单中。
"""
if self.method_whitelist and method.upper() not in self.method_whitelist:
return False
return True
```

可以看出，这里的 `method` 参数期望一个字符串（因为函数体中调用了 `method.upper()`）。在添加类型提示后使用 mypy 检查后，发现了这个错误，并在 `increment` 函数中添加了以下 null 检查：

```
# 文件：src/urllib3/util/retry.py

# 添加类型注解之后的 increment 函数
def increment(
self,
method: Optional[str] = None,
url: Optional[str] = None,
response: Optional["HTTPResponse"] = None,
error: Optional[Exception] = None,
_pool: Optional["ConnectionPool"] = None,
_stacktrace: Optional[TracebackType] = None,
) -> "Retry":
...
elif error and self._is_read_error(error):

# 读取重试？
if read is False or method is None or not self._is_method_retryable(method):
raise reraise(type(error), error, _stacktrace)
elif read is not None:
read -= 1
```

这样，当 `method` 为 `None` 时，不会调用 `_is_method_retryable`。

## 运行时类型检查

类型提示也可以在运行时进行检查。但运行时类型检查不如静态类型检查常见或受欢迎。

可以使用以下 `__annotations__` 双下划线变量在运行时获取类和函数的注解：

```python
def foo(bar: int) -> str:
    return "Hello"
print(foo.__annotations__)
# {'bar': <class 'int'>, 'return': <class 'str'>}

class Bar:
    attr: list[int] = []
    def method(self, foo: int) -> str:
        pass
print(Bar.__annotations__)
# {'attr': list[int]}
```

`beartype` 是一个运行时类型检查器，它提供了一个装饰器，可以用来装饰需要类型检查的函数或方法。

你可能认为，如果提供了错误的参数，它们仍然会导致运行时错误，所以为什么还要使用运行时类型检查器？以 `beartype` 为例，它将检查装饰的函数在调用时是否接收了正确的参数类型。如果没有，它将引发错误，并且不会运行函数体。

这可以用于处理我们不可信的数据/输入时，例如，当编写依赖于外部 API 数据的程序或接受用户数据作为输入的库。

让我们从一个例子开始：

```python
import time

def scream(text: str):
    print('doing a sensitive operation\n')
    time.sleep(1)
    print(text.upper())

scream(10)
"""
doing a sensitive operation
Traceback (most recent call last):
  File "...", line 9, in <module>
    scream(10)
  File "...", line 7, in scream
    print(text.upper())
           ^^^^^^^^^^
AttributeError: 'int' object has no attribute 'upper'
"""
```

上面的函数在函数体最后一行运行时返回错误，该行期望一个字符串参数。

现在添加 `beartype`：

```python
from beartype import beartype
import time

@beartype
def scream(text: str):
    print('doing a sensitive operation\n')
    time.sleep(1)
    print(text.upper())

scream(10)
"""
Traceback (most recent call last):
  File "...", line 11, in <module>
    scream(10)
  File "<string>", line 21, in scream
beartype.roar.BeartypeCallHintParamViolation: Function __main__.scream() parameter text=10 violates type hint <class 'str'>, as int 10 not instance of str.
"""
```

当添加 `beartype` 时，当参数的类型检查失败时，函数体中的任何行都不会运行。

### Nebuly

`Nebuly` 是一个用于使 AI 模型更好的工具包。`Nebuly` 使用 `beartype` 进行运行时类型检查：

```python
# 文件：nebuly/optimization/chatllama/chatllama/rlhf/config.py
class Config:
    "存储整个管道的配置参数"
    @beartype
    def __init__(
        self,
        path: str,
        device: Optional[torch.device] = None,
        debug: Optional[bool] = False,
    ) -> None:
        ...
```

类 `Config` 的初始化器被 `beartype` 装饰器装饰。当在运行时初始化此类时，`beartype` 将检查传递的参数，并在发生不匹配时引发错误。只有通过这个运行时类型检查后，函数体中的语句才会执行。

## 利用类型提示的库

由于类型提示可以动态访问，库可以利用这一点以更 Pythonic 的方式实现某些功能，例如验证。

本节中提到的两个库都使用元类来支持其功能。有关元类的详细信息，请参阅第 10 章。

### Pydantic

`Pydantic` 是一个数据验证库。它利用类型注解来定义和验证 `Pydantic` 模型，这可以被视为 Python 的 `dataclasses` 的类型强制版本。

考虑以下代码片段：

```python
from pydantic import BaseModel

class Foo(BaseModel):
    bar: int

foo_obj = Foo(bar="hello")
```

这将引发以下错误：

```python
Traceback (most recent call last):
  File "... foo.py", line 7, in <module>
    foo_obj = Foo(bar="hello")
              ^^^^^^^^^^^^^^^^^
  File "... \venv\Lib\site-packages\pydantic\main.py", line 341, in __init__
    raise validation_error
pydantic.error_wrappers.ValidationError: 1 validation error for Foo
bar
  value is not a valid integer (type=type_error.integer)
```

`Pydantic` 使用字段的类型注解（`bar: int`）来验证 `foo_obj` 的创建。让我们看看这是如何在底层实现的。

`Pydantic` 模型通常通过从 `Pydantic` 的 `BaseModel` 类继承来定义：

```python
# Pydantic BaseModel 类
# 文件：pydantic/v1/main.py
class BaseModel(Representation, metaclass=ModelMetaclass):
    ...
    def __init__(__pydantic_self__, **data: Any) -> None:
        """
        通过解析和验证从关键字参数输入的数据来创建一个新的模型。
        如果输入数据无法解析为有效的模型，则引发 ValidationError。
        """
        # 使用除`self`之外的其他参数作为第一个参数，以便将"self"作为可设置的属性
        values, fields_set, validation_error = validate_model(__pydantic_self__.__class__, data)
        if validation_error:
            raise validation_error
        ...
```

从上面的代码片段中可以看出，在创建新对象时，会调用 `validate_model` 函数：

```python
# 函数 validate_model
# 文件：pydantic/main.py
def validate_model(  # noqa: C901 (忽略复杂性)
    model: Type[BaseModel], input_data: 'DictStrAny', cls: 'ModelOrDc' = None
) -> Tuple['DictStrAny', 'SetStr', Optional[ValidationError]]:
    """
    根据模型验证数据。
    """
    values = {}
    errors = []
    # input_data 的名称，可能是别名
    names_used = set()
    # 字段名称，永远不会是别名
    fields_set = set()
    ...
    for name, field in model.__fields__.items():
        value = input_data.get(field.alias, _missing)
        ...
        v_, errors_ = field.validate(value, values, loc=field.alias, cls=cls_)  # <----
        if isinstance(errors_, ErrorWrapper):
            errors.append(errors_)
        elif isinstance(errors_, list):
            errors.extend(errors_)
        else:
            values[name] = v_
        ...
    if errors:
        return values, fields_set, ValidationError(errors, cls_)
    else:
        return values, fields_set, None
```

该函数遍历模型中定义的每个字段（属性），并调用该字段的 `validate` 函数（在我们的例子中，导致错误的字段是 `bar`）。

`Pydantic` 模型中的每个字段都是 `ModelField` 类的实例，上面使用的 `validate` 方法的代码可以在其定义中看到：

```python
# 文件：pydantic/fields.py
# class ModelField - 在 BaseModel 中定义的每个字段都存储为这个类的实例
class ModelField(Representation):
    ...
    def __init__(
        self,
        *,
        name: str,
        type_: Type[Any],
        class_validators: Optional[Dict[str, Validator]],
        model_config: Type['BaseConfig'],
        default: Any = None,
        default_factory: Optional[NoArgAnyCallable] = None,
        required: 'BoolUndefined' = Undefined,
        final: bool = False,
        alias: Optional[str] = None,
        field_info: Optional[FieldInfo] = None,
    ) -> None:
        self.name: str = name
        self.has_alias: bool = alias is not None
        self.alias: str = alias if alias is not None else name
        self.annotation = type_
        ...
        self.allow_none: bool = False
        self.validate_always: bool = False
        ...
        self.validators: 'ValidatorsList' = []
        self.pre_validators: Optional['ValidatorsList'] = None
        self.post_validators: Optional['ValidatorsList'] = None
        ...
        self.shape: int = SHAPE_SINGLETON
        ...
        self.prepare()
        ...

    def validate(
        self, v: Any, values: Dict[str, Any], *, loc: 'LocStr', cls: Optional['ModelOrDc'] = None
    ) -> 'ValidateReturn':
        ...
        if self.shape == SHAPE_SINGLETON:  # <----
            v, errors = self._validate_singleton(v, values, loc, cls)
        elif self.shape in MAPPING_LIKE_SHAPES:
            v, errors = self._validate_mapping_like(v, values, loc, cls)
        elif self.shape == SHAPE_TUPLE:
            v, errors = self._validate_tuple(v, values, loc, cls)
        elif self.shape == SHAPE_ITERABLE:
            v, errors = self._validate_iterable(v, values, loc, cls)
        elif self.shape == SHAPE_GENERIC:
            v, errors = self._apply_validators(v, values, loc, cls, self.validators)
        else:
            # 顺序，列表，集合，生成器，带省略号的元组，冻结集合
            v, errors = self._validate_sequence_like(v, values, loc, cls)
        if not errors and self.post_validators:
            v, errors = self._apply_validators(v, values, loc, cls, self.post_validators)
        return v, errors
```

每个字段都有一个 `shape` 属性和自己的验证器集合。由于我们定义的字段 `bar` 是整数，其形状是 `SHAPE_SINGLETON`，`int_validator` 被添加为 `self.validators` 中的验证器。我们看到的错误是由这个验证器在 `bar` 属性上执行时创建的。

> 当解释器遇到“BaseModel”子类的定义时（在我们的例子中，当解释器看到类“Foo”时），会执行解析在“BaseModel”中定义的注解和填充验证器的操作。子类注册背后的机制在第 10 章中详细解释。

### SQLModel

SQLModel 是一个由类型提示驱动的 ORM 库。底层，它使用 Pydantic（用于验证）和 SQLAlchemy，另一个高度强大且可定制的 ORM。它可以被视为 SQLAlchemy ORM 的包装器。它允许我们使用类型提示定义 SQL 列类型。

以下是一个使用 SQLAlchemy ORM 定义表的示例：

```python
from sqlalchemy import Column, Integer, String
class Hero(Base):
    id = Column(Integer, primary_key=True, nullable=True)
    name = Column(String(255))
    secret_name = Column(String(255))
    age = Column(Integer, nullable=True, default=None)
```

在这种情况下，使用 sqlalchemy 定义的 `Integer` 和 `String` 类用于定义列类型。

同样可以使用 SQLModel 和类型注解来定义：

```python
from typing import Optional
from sqlmodel import Field, SQLModel
class Hero(SQLModel, table=True):
    id: Optional[int] = Field(default=None, primary_key=True)
    name: str
    secret_name: str
    age: Optional[int] = None
```

模型定义现在看起来更简洁。

底层，SQLModel 将其所有子类转换为 SQLAlchemy 类：

```python
# 文件：sqlmodel/main.py

# class SQLModelMetaclass，SQLModel 的元类
@__dataclass_transform__(kw_only_default=True, field_descriptors=(Field, FieldInfo))
class SQLModelMetaclass(ModelMetaclass, DeclarativeMeta):
    ...

    # 从 Pydantic
    def __new__(
        cls,
        name: str,
        bases: Tuple[Type[Any], ...],
        class_dict: Dict[str, Any],
        **kwargs: Any,
    ) -> Any:
        ...
        config_table = get_config("table")
        if config_table is True:
            # 如果通过 kwargs 传递，确保也在配置中设置
            new_cls.__config__.table = config_table
        for k, v in new_cls.__fields__.items():
            col = get_column_from_field(v) # <-----
            setattr(new_cls, k, col)
        ...
        return new_cls
```

上面的代码在遇到模型定义时运行，并将定义的列转换为 SQLAlchemy 风格。请参见代码中的指示行。对于每个定义的列，都会调用 `get_column_from_field` 函数。

```python
# 文件：sqlmodel/main.py
from sqlalchemy import Column
def get_column_from_field(field: ModelField) -> Column:  # type: ignore
    sa_column = getattr(field.field_info, "sa_column", Undefined)
    if isinstance(sa_column, Column):  # 检查是否已经是 SQLAlchemy 列
        return sa_column
    sa_type = get_sqlachemy_type(field)  # <----
    primary_key = getattr(field.field_info, "primary_key", False)
    index = getattr(field.field_info, "index", Undefined)
    ...
    return Column(sa_type, *args, **kwargs)  # type: ignore
```

上面的函数调用了 `get_sqlachemy_type` 函数，该函数将列转换为相应的 `sqlalchemy` 类型，如果尚未转换。

```python
# 文件：sqlmodel/main.py

# 函数 get_sqlachemy_type：将 Python 类型映射到 sqlalchemy 类型
from sqlalchemy import Float, Integer, Numeric
from sqlalchemy import Boolean, Column, Date, DateTime
from datetime import datetime, date
from decimal import Decimal
def get_sqlachemy_type(field: ModelField) -> Any:
    ...
    if issubclass(field.type_, float):
        return Float
    if issubclass(field.type_, bool):
        return Boolean
    if issubclass(field.type_, int):
        return Integer
    if issubclass(field.type_, datetime):
        return DateTime
    if issubclass(field.type_, date):
        return Date
    ...
    if issubclass(field.type_, Decimal):
        return Numeric(
            precision=getattr(field.type_, "max_digits", None),
            scale=getattr(field.type_, "decimal_places", None),
        )
    ...
    raise ValueError(f"The field {field.name} has no matching SQLAlchemy type")
```

此函数用于将 Python 类型定义映射到 SQLAlchemy 类型。`type_` 属性由 Pydantic 提供，并返回根 Python 类型。例如，带有 `Optional[int]` 注解的字段的 `type_` 属性将是 `int`（此解析由 Pydantic 完成），这有助于 `issubclass` 检查。这样，带有 `Optional[int]` 注解的列将被转换为 `sqlalchemy.Integer` 类型。

## 类型存根

如果我们的程序严重依赖于其他开源库，而我们无法控制这些库的源代码，那么最好让这些库具有类型注解，这样我们就可以检查是否向这些库提供的接口传递了正确的参数。在这种情况下，类型存根非常有用。

类型存根可以用于为无类型包/模块提供类型信息。它们以 `.pyi` 文件扩展名存储。

以下代码来自 CPython 源代码：

```python
# 文件：cpython/Lib/logging/config.py
class ConvertingDict(dict, ConvertingMixin):
    """A converting dictionary wrapper."""
    def __getitem__(self, key):
        value = dict.__getitem__(self, key)
        return self.convert_with_key(key, value)
    def get(self, key, default=None):
        value = dict.get(self, key, default)
        return self.convert_with_key(key, value)
    def pop(self, key, default=None):
        value = dict.pop(self, key, default)
        return self.convert_with_key(key, value, replace=False)
```

以下是从 Python typeshed 库中的类型存根，包含上述代码的类型信息：

```python
# 文件：stdlib/logging/config.pyi
class ConvertingMixin:  # 未记录
    def convert_with_key(self, key: Any, value: Any, replace: bool = True) -> Any: ...
    def convert(self, value: Any) -> Any: ...
class ConvertingDict(dict[Hashable, Any], ConvertingMixin):  # 未记录
    def __getitem__(self, key: Hashable) -> Any: ...
    def get(self, key: Hashable, default: Any = None) -> Any: ...
    def pop(self, key: Hashable, default: Any = None) -> Any: ...
```

如您所见，存根仅保留类型信息，函数的定义可以省略在 `pyi` 存根文件中。

我们可以为库添加存根文件，并将类型检查器（如 `mypy`）指向读取类型存根路径的注解。

## 在您的项目中采用类型注解

类型注解将使我们能够在开发周期的早期发现错误，并有助于其他开发人员更容易地理解代码。在引入之后，类型注解被 Python 程序员广泛采用。虽然类型注解提供了许多好处，但在采用之前需要考虑一些成本。首先，类型提示引入了必须随着代码的演变而维护的额外代码。在快速发展的代码库中，保持注解更新可能需要大量的努力，尤其是在类型复杂或经常变化的情况下。此外，类型提示可能会使一些重视动态性和简洁性的 Python 开发人员认为代码更僵硬和冗长。

在实践中，大多数人发现，在大型和复杂的代码库的背景下，好处超过了成本。它们的实用性和普及性显而易见，因为几家主要科技公司已经开发了它们自己的类型检查工具。值得注意的是，Meta 创建了“Pyre”，而微软开发了“Pyright”，两者都是开源的。

当向现有项目添加类型注解时，您可以逐步进行，最初从几个文件开始，并维护要检查类型检查器的文件列表。一旦您完全准备好，您可以将此类型检查添加到您的持续集成/持续部署 (CI/CD) 工作流程中，并将其作为 pre-commit 钩子。

## 结论

类型提示不再是“锦上添花”，在大型 Python 代码库中，它们已经成为一种实际需求。随着项目的增长，对清晰度、可维护性和早期错误检测的需求也在增加。类型注解带来了所有这些以及更多，弥合了 Python 动态特性和静态类型安全网之间的差距。无论我们是编写库、团队合作，还是仅仅为了编写更干净的代码，类型提示都为我们提供了一种表达意图和捕捉错误的方法，防止它们变成 bug。

在本章中，我们探讨了 Python 类型化的核心概念和构建块。我们从注解的基础开始，进而讨论了像 `Protocol` 和 `TypeVar` 这样的高级特性。我们看到了如何使用 `mypy` 和 `Nebuly` 等工具进行静态和运行时类型检查，以及像 `Pydantic` 和 `SQLModel` 这样的库如何使用类型提示来增强开发者体验。