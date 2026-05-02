# 发送 Slack 消息的实现
print(f"Sending Slack message to {recipient}: {message}")
```

现在，BaseNotification.plugins 将自动包含[EmailNotification, SlackNotification]。

以下是从 CPython 提供的`__init_subclass__`的另一个示例：

```
