# 如果我们有可用的异常计数器，则增加异常计数
if stats:
stats.exceptions += 1
return wrapper
```

在这里，`log_exceptions` 装饰器在发生异常时使用自定义记录器为装饰函数添加额外的日志。对于除 `SystemExit` 之外的异常，`except` 块使用 `log.exception("未捕获的异常")` 记录异常。这些添加的日志信息将有助于定位和修复应用程序的 bug 和错误。

### 异常处理

我们可以将异常处理委托给装饰器，以便在多个函数中复制这种行为。

以下来自 *yt-dlp*（一个 YouTube 视频下载库）的示例展示了用于处理异常的装饰器（`_handle_extraction_exceptions`）：

```
