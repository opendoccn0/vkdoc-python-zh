# 向装饰函数添加一个有效负载更新器
value = f(*args, add_extra_log_payload=log, **kwargs)
else:
value = f(*args, **kwargs)
return value
return wrapper
def log_this(self, f: Callable[..., Any]) -> Callable[..., Any]:
"""使用函数名称作为操作的装饰器"""
return self._wrapper(f)
```

在代码片段中，`log_this` 是装饰器，`_wrapper` 是包装函数，`log_context` 是上下文管理器。

`log_context` 函数使用请求上下文记录事件，并带有附加信息。它接受如 `action`、`object_ref` 等参数，并产生一个辅助函数来更新带有附加数据的有效负载。一旦执行完成，上下文管理器计算操作的持续时间，并连同提供的上下文一起记录。

装饰器可以使用如下方式使用：

```
@log_this
def some_function():
