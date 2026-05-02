# 读取重试？
if read is False or not self._is_method_retryable(method):
raise reraise(type(error), error, _stacktrace)
elif read is not None:
read -= 1
```

可以看出，`method` 参数默认值为 `None`。

代码通过传递 `method` 作为其参数调用 `_is_method_retryable`。该函数的定义如下：

```
