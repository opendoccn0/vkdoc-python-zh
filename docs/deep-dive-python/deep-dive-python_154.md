# 文件: pytorch/tools/nightly.py
@contextlib.contextmanager
def timer(logger: logging.Logger, prefix: str) -> Iterator[None]:
"""计时上下文管理器"""
start_time = time.time()
yield
logger.info("%s took %.3f [s]", prefix, time.time() - start_time)
F = TypeVar("F", bound=Callable[..., Any])
def timed(prefix: str) -> Callable[[F], F]:
"""用于计时的装饰器"""
def dec(f: F) -> F:
@functools.wraps(f)
def wrapper(*args: Any, **kwargs: Any) -> Any:
global LOGGER
logger = cast(logging.Logger, LOGGER)
logger.info(prefix)
with timer(logger, prefix):
return f(*args, **kwargs)
return cast(F, wrapper)
return dec
```

在这里，提供的代码中的 `timed` 装饰器旨在测量和记录函数的执行时间。上下文管理器使用（`with timer(logger, prefix)`）处理函数执行时间的计时和记录。

### 注册

装饰器可用于注册，即填充相关函数的注册表，以便可以在以后从注册表中检索并使用这些函数。注册在程序中遇到装饰语法（`@decorator`）时立即发生，因此装饰的函数在模块导入或脚本执行时立即添加到注册表中。这允许集中收集函数，可以根据特定标准或事件动态访问和使用。

SQLAlchemy 中的 `listens_for` 装饰器用于注册事件监听器：

```
