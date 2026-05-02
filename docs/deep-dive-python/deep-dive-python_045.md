# 日志 API
def _log_message(self, level: int, msg: str, **params):
frame_info = getframeinfo(currentframe().f_back)
logger_info = (frame_info.filename, frame_info.lineno)
self.track(
LogRecord(msg, level, logger_info=logger_info, **params),
name="__log_records",
)
block = level > logging.WARNING
self._checkins.check_in(flag_name="new_logs", block=block)
log_error = partialmethod(_log_message, logging.ERROR)
log_warning = partialmethod(_log_message, logging.WARNING)
log_info = partialmethod(_log_message, logging.INFO)
log_debug = partialmethod(_log_message, logging.DEBUG)
```

在这里，`partialmethod`用于定义如`log_error`之类的函数，其中第一个参数（`level`）被固定为提供的`logging.ERROR`级别。



### lru_cache

`lru_cache` 是一个内存缓存装饰器，用于缓存昂贵的函数调用。当同一个参数多次调用耗时或 I/O 密集型函数时，它可以用来加速操作。

最大缓存大小可以通过 `maxsize` 参数传递。"LRU" 代表最近最少使用，表示当缓存满时，缓存策略会首先移除最少访问的项。

以下是从 `Wagtail` 的片段中，`lru_cache` 用于缓存 `get_content_languages` 和 `get_supported_content_language_variant` 函数的结果：

```
