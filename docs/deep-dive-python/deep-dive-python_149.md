# 文件：superset/utils/log.py
@contextmanager
def log_context(
self,
action: str,
object_ref: str | None = None,
log_to_statsd: bool = True,
**kwargs: Any,
) -> Iterator[Callable[..., None]]:
"""
记录带有请求上下文附加信息的活动。
:param action: 用于识别事件的名称
:param object_ref: 触发此操作的 Python 对象的引用
:param log_to_statsd: 是否更新 statsd 计数器以记录操作
"""
payload_override = kwargs.copy()
start = datetime.now()
