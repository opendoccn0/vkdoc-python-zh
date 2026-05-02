# 文件：superset/reports/notifications/base.py
class BaseNotification:  # pylint: disable=too-few-public-methods
"""
为所有通知提供基础，并为扩展未来实现创建一个简单的插件系统。
子类实现将自动注册，并应识别通知类型
"""
plugins: list[type["BaseNotification"]] = []
type: Optional[ReportRecipientType] = None
"""
子类设置其通知类型，例如：`type = "email"`，此字符串将由 ReportRecipients.type 用于映射到正确的实现
"""
def __init_subclass__(cls, *args: Any, **kwargs: Any) -> None:
super().__init_subclass__(*args, **kwargs)
cls.plugins.append(cls)
```

在这段代码中，`__init_subclass__`方法用于实现通知的简单插件系统。它的工作原理如下：

1.  `BaseNotification`类定义了一个类变量`plugins`，它是一个空列表。

2.  每当创建`BaseNotification`的新子类时，都会自动调用`__init_subclass__`方法。

3.  在`__init_subclass__`内部，新的子类（`cls`）被追加到`plugins`列表中。

4.  这允许`BaseNotification`类跟踪其所有子类，而无需显式注册。

这可以在代码中如下使用：

```
class EmailNotification(BaseNotification):
type = ReportRecipientType.EMAIL
def send(self, recipient, message):
