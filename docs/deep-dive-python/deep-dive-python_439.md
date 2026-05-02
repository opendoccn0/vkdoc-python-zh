# 文件：reflex/app_mixins/lifespan.py
class LifespanMixin(AppMixin):
    """一个混入，允许任务在整个应用程序生命周期中运行。"""
    # 计划在整个应用程序生命周期中运行的任务。
    lifespan_tasks: Set[Union[asyncio.Task, Callable]] = set()
    @contextlib.asynccontextmanager
    async def _run_lifespan_tasks(self, app: FastAPI):
        running_tasks = []
        try:
            async with contextlib.AsyncExitStack() as stack:
                for task in self.lifespan_tasks:
                    if isinstance(task, asyncio.Task):
                        running_tasks.append(task)
                    else:
                        signature = inspect.signature(task)
                        if "app" in signature.parameters:
                            task = functools.partial(task, app=app)
                        _t = task()
                        if isinstance(_t, contextlib._AsyncGeneratorContextManager):
                            await stack.enter_async_context(_t)
                        elif isinstance(_t, Coroutine):
                            running_tasks.append(asyncio.create_task(_t))
                yield
        finally:
            cancel_kwargs = (
                {"msg": "lifespan_cleanup"} if sys.version_info >= (3, 9) else {}
            )
            for task in running_tasks:
                task.cancel(**cancel_kwargs)
```

在提供的代码中，`AsyncExitStack` 用于管理 FastAPI 应用程序的生命周期任务。这些任务可以是 `asyncio.Task` 实例或返回协程或异步上下文管理器的可调用函数。

以下是代码的分解：

1.  使用 `async with` 语句进入 `AsyncExitStack`。这为管理生命周期任务设置了上下文。

2.  检查 `self.lifespan_tasks` 中的每个任务。如果它是一个 `asyncio.Task`，则将其添加到 `running_tasks` 列表中。

3.  如果任务是一个可调用函数，则检查它是否需要 `app` 参数。如果需要，则使用 `functools.partial` 将 `app` 绑定到任务。

4.  调用可调用任务。如果它返回一个异步上下文管理器，则使用 `stack.enter_async_context` 进入。如果它返回一个协程，则创建一个新的 `asyncio.Task` 并将其添加到 `running_tasks` 列表中。

5.  在启动所有任务后，将控制权返回给调用者。这允许调用者在生命周期任务运行时运行代码。

6.  当控制流离开上下文（无论是正常还是由于异常）时，将执行 `finally` 块。这取消所有正在运行的任务。

## 内置上下文管理器 **contextlib.suppress** 从

`contextlib.suppress` 上下文管理器允许我们暂时忽略特定的异常。这在已知可能会发生异常但不想中断程序执行的情况下非常有用。

以下是一个说明其用法的代码片段：

```
