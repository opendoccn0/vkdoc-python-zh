# 在此块之后，repo 返回到其原始状态
```

### @asynccontextmanager

`asynccontextmanager` 与 `contextmanager` 装饰器类似，唯一的区别是它用于异步上下文管理器（用于 `async with` 语句）。

以下是从 *Ruff* 中摘录的异步上下文管理器代码：

```
