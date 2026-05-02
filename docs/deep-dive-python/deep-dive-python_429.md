# 对克隆的仓库进行一些操作
print(f"Cloned repository: {cloned_repo}")
```

## 将上下文管理器作为装饰器使用

通过结合上下文管理器和装饰器的功能，我们可以将相同的资源管理逻辑应用于多个函数或方法，而无需编写大量的样板代码。`contextlib` 中的 `ContextDecorator` 基类帮助我们实现这一点，并允许我们定义可以作为装饰器使用的上下文管理器。

以下是从 *Django* 中摘录的代码片段，展示了通过从 `ContextDecorator` 类继承来定义的类：

```
