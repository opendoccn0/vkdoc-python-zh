# 文件：django/utils/timezone.py
class override(ContextDecorator):
"""
暂时设置当前线程的时间区。
这是一个上下文管理器，使用 django.utils.timezone.activate()
在进入时设置时区，并在退出时恢复之前活动的时区。
`timezone` 参数必须是 `tzinfo` 子类的实例、时区名称或 `None`。如果是 `None`，Django 启用默认时区。
"""
def __init__(self, timezone):
self.timezone = timezone
def __enter__(self):
self.old_timezone = getattr(_active, "value", None)
if self.timezone is None:
deactivate()
else:
activate(self.timezone)
def __exit__(self, exc_type, exc_value, traceback):
if self.old_timezone is None:
deactivate()
else:
_active.value = self.old_timezone
```

使用上述定义的 `override` 类作为装饰器时，当函数进入时，会调用 `__enter__` 方法，该方法保存当前时区并然后激活新的时区。当函数退出时，会调用 `__exit__` 方法，该方法恢复旧时区。这在我们需要暂时更改特定代码块或函数的时区，然后自动将其改回时非常有用。

在此定义的 `override` 类可以作为装饰器以及上下文管理器使用，如下面的示例片段所示：

```
