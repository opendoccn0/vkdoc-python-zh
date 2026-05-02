# 文件: nova/rpc.py
def if_notifications_enabled(f):
"""仅在版本化通知启用时调用装饰的方法。”
@functools.wraps(f)
def wrapped(*args, **kwargs):
if (NOTIFIER.is_enabled() and
CONF.notifications.notification_format in ('both',
'versioned')):
return f(*args, **kwargs)
else:
return None
return wrapped
```

上面定义的 `wrapped` 函数包含条件执行的逻辑。它通过评估以下两个条件来检查是否启用了版本化通知：

*   `NOTIFIER.is_enabled()`: 这检查通知器是否启用。

*   `CONF.notifications.notification_format in ('both', 'versioned')`: 这检查通知格式是否为“both”或“versioned”。

如果两个条件都满足，则使用提供的参数（`*args` 和 `**kwargs`）调用原始函数 `f`。否则，函数返回 `None`，并且装饰的函数（`f`）不会执行。



### 记录日志

装饰器可以用来为函数添加额外的日志行为，用于记录函数执行细节、处理异常等目的。

在以下来自 *hydra* 的代码中，`log_exceptions` 装饰器被设计用来记录在装饰函数执行过程中发生的任何未捕获的异常：

```
