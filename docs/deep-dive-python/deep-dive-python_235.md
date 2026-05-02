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
