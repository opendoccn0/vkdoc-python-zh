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

类 `Config` 的初始化器被 `beartype` 装饰器装饰。当在运行时初始化此类时，beartype 将检查传递的参数，并在发生不匹配时引发错误。只有通过这个运行时类型检查后，函数体中的语句才会执行。

## 利用类型提示的库

由于类型提示可以动态访问，库可以利用这一点以更 Pythonic 的方式实现某些功能，例如验证。

本节中提到的两个库都使用元类来支持其功能。有关元类的详细信息，请参阅第 10 章。




### Pydantic

Pydantic 是一个数据验证库。它利用类型注解来定义和验证 Pydantic 模型，这可以被视为 Python 的 dataclasses 的类型强制版本。

考虑以下代码片段：

```
from pydantic import BaseModel
class Foo(BaseModel):
bar: int
foo_obj = Foo(bar="hello")
```

这将引发以下错误：

```
Traceback (most recent call last):
File "... foo.py", line 7, in 
foo_obj = Foo(bar="hello")
^^^^^^^^^^^^^^^^
File "... \venv\Lib\site-packages\pydantic\main.py", line 341, in __init__
raise validation_error
pydantic.error_wrappers.ValidationError: 1 validation error for Foo
bar
value is not a valid integer (type=type_error.integer)
```

Pydantic 使用字段的类型注解（`bar: int`）来验证`foo_obj`的创建。让我们看看这是如何在底层实现的。

Pydantic 模型通常通过从 Pydantic 的`BaseModel`类继承来定义：

```
