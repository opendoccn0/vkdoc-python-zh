# 文件：detect_secrets/audit/iterator.py
from collections.abc import Iterator
class BidirectionalIterator(Iterator):
def __init__(self, collection: Sequence):
self.collection = collection
self.index = -1  # 开始于 -1，因为索引在获取结果之前增加
self.step_back_once = False
def __next__(self) -> Any:
if self.step_back_once:
self.index -= 1
self.step_back_once = False
else:
self.index += 1
if self.index  Any:  # pragma: no cover
return self.__next__()
def step_back_on_next_iteration(self) -> None:
self.step_back_once = True
def can_step_back(self) -> bool:
return self.index > 0
def __iter__(self) -> 'BidirectionalIterator':  # pragma: no cover
return self
```

`BidirectionalIterator` 中的 `__next__` 方法实现了一种独特的双向迭代机制。它使用基于索引的方法，允许在集合中向前和向后移动。该方法检查 `step_back_once` 标志以确定是否递减或递增索引，在需要时启用反向迭代。然后它检索并返回当前索引处的项，如果索引超出范围则引发 `StopIteration`。`__iter__` 方法简单地返回 `self`，使该对象本身可迭代，并允许它在 for 循环和其他迭代上下文中使用。



### `collections.abc.Coroutine`

`Coroutine` ABC 定义了协程对象的接口，用于异步编程。协程必须实现 `__await__()` 方法，使其能够与 `await` 表达式以及其他接口方法（如 `send()`、`throw()` 和 `close()`）一起使用。

虽然我们通常不会直接子类化 `Coroutine`（因为协程通常使用 `async def` 创建），但在处理 Python 中的异步编程时，理解这个 ABC 可能很有帮助。

以下代码来自 *xmanager*，展示了 `WorkUnitCompletedAwaitable`，它是 `Coroutine` ABC 的具体实现：

```
