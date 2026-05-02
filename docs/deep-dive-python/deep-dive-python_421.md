# 文件：pymongo/_csot.py
from contextlib import AbstractContextManager
from contextvars import ContextVar, Token
TIMEOUT: ContextVar[Optional[float]] = ContextVar("TIMEOUT", default=None)
RTT: ContextVar[float] = ContextVar("RTT", default=0.0)
DEADLINE: ContextVar[float] = ContextVar("DEADLINE", default=float("inf"))
...
class _TimeoutContext(AbstractContextManager):
"""内部超时上下文管理器。
使用 :func:`pymongo.timeout` 代替::
with pymongo.timeout(0.5):
client.test.test.insert_one({})
"""
def __init__(self, timeout: Optional[float]):
self._timeout = timeout
self._tokens: Optional[
tuple[Token[Optional[float]], Token[float], Token[float]]
] = None
def __enter__(self) -> _TimeoutContext:
timeout_token = TIMEOUT.set(self._timeout)
prev_deadline = DEADLINE.get()
next_deadline = (
time.monotonic() + self._timeout if self._timeout else float("inf")
)
deadline_token = DEADLINE.set(min(prev_deadline, next_deadline))
rtt_token = RTT.set(0.0)
self._tokens = (timeout_token, deadline_token, rtt_token)
return self
def __exit__(self, exc_type: Any, exc_val: Any, exc_tb: Any) -> None:
if self._tokens:
timeout_token, deadline_token, rtt_token = self._tokens
TIMEOUT.reset(timeout_token)
DEADLINE.reset(deadline_token)
RTT.reset(rtt_token)
```

在这段代码中，`_TimeoutContext` 类用于管理代码块的超时设置。当使用此类的实例与 "with" 语句一起使用时，它会在代码块运行之前设置某些超时设置，并在代码块完成后确保这些设置得到适当的清理，无论它是否正常完成或出现错误。



### 抽象异步上下文管理器

以下是从 *CPython* 中摘录的代码片段，展示了 `aclosing` 的定义，这是一个从 `AbstractAsyncContextManager` 基类定义的上下文管理器：

```
