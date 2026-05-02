# 文件：cpython/Tools/jit/_llvm.py
_P = typing.ParamSpec("_P")
_R = typing.TypeVar("_R")
_C = typing.Callable[_P, typing.Awaitable[_R]]
def _async_cache(f: _C[_P, _R]) -> _C[_P, _R]:
cache = {}
lock = asyncio.Lock()
@functools.wraps(f)
async def wrapper(
*args: _P.args, **kwargs: _P.kwargs  # pylint: disable = no-member
) -> _R:
async with lock:
if args not in cache:
cache[args] = await f(*args, **kwargs)
return cache[args]
return wrapper
```

在代码中，`cache` 字典用于存储函数调用的结果。参数元组（`args`）作为缓存键。在每次调用时，`wrapper` 会检查结果是否存在于缓存中，然后再调用装饰函数。




### 时间

装饰器用于计时操作，这在调试时非常有用。

以下是一个来自 *PyTorch* 的计时装饰器的示例：

```
