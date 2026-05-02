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
"""返回具有 ``name`` 的属性，除非 ``name`` 以下划线开头。”
if name.startswith("_"):  # (1)
raise AttributeError(f"访问以下划线开头的私有属性 '{name}' 是禁止的")
return getattr(self.env, name)
```

在提供的代码中，`__getattr__` 方法在 `Wrapper` 类中被重写。

它通过检查属性名称来工作。

1. 如果属性名称以下划线开头，它将引发 `AttributeError`。这用于强制执行以下划线开头的名称的类似私有约定。

2. 如果属性名称不以下划线开头，它将尝试在 `self.env` 对象中访问该属性。它作为访问 `self.env` 属性的包装器。

`__getattr__` 方法可用于

*   创建实现某种“懒”行为的对象，其中某些属性可以在需要时生成

*   实现未指定属性的默认行为或为缺失属性提供有信息性的错误消息

*   实现类似于代理或包装器（如上所示来自 `OpenAI gym` 的示例）的模式

## 数据类

数据类是在 Python 3.7 中引入的，用于简化主要用于存储数据的类的创建。它们将有助于减少类中常用的许多样板代码，并为主要设计用于存储数据的类提供更易读的表示。

以下是用传统方法初始化类并提供 `__repr__` 方法的代码：

```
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

```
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

数据类版本更具有声明性，代码更少，支持 `typing`，并包括自动生成的 (`___repr__` 和 `__init__`) 方法。

### 冻结数据类

数据类装饰器有一个 `frozen` 属性。如果设置为 true，则字段在创建数据类实例后不能被修改。

以下是从 *OpenAI evals* 库中的代码，展示了冻结数据类的用法：

```
