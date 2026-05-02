# 文件：cpython/Lib/contextlib.py
class aclosing(AbstractAsyncContextManager):
"""异步上下文管理器，用于安全地清理异步清理的资源，例如异步生成器，调用其 `aclose()` 方法。
代码如下：
async with aclosing(.fetch()) as agen:

等同于以下代码：
agen = .fetch()
try:

finally:
await agen.aclose()
"""
def __init__(self, thing):
self.thing = thing
async def __aenter__(self):
return self.thing
async def __aexit__(self, *exc_info):
await self.thing.aclose()
```

`aclosing` 上下文管理器在退出时会自动调用传递给上下文管理器初始化方法的对象的 `aclose` 方法。

## 定义上下文管理器的装饰器

### @contextmanager

`contextlib` 模块中的 `@contextmanager` 装饰器为我们提供了一个简单的方法来创建上下文管理器，而无需编写一个具有 `__enter__` 和 `__exit__` 方法的自定义类。它允许我们使用简单的生成器函数（带有 `yield`）来创建上下文管理器。`yield` 之前的代码在设置阶段运行，`yield` 是 `with` 块中定义的代码运行的地方，`yield` 之后的代码作为清理运行。

来自 *transformers* 库的代码片段定义了一个使用装饰器的上下文管理器：

```
