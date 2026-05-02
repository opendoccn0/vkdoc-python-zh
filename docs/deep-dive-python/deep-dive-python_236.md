# 读取重试？
if read is False or method is None or not self._is_method_retryable(method):
raise reraise(type(error), error, _stacktrace)
elif read is not None:
read -= 1
```

这样，当 `method` 为 `None` 时，不会调用 `_is_method_retryable`。

## 运行时类型检查

类型提示也可以在运行时进行检查。但运行时类型检查不如静态类型检查常见或受欢迎。

可以使用以下 `annotations` 双下划线变量在运行时获取类和函数的注解：

```
def foo(bar: int) -> str:
return "Hello"
print(foo.__annotations__)
