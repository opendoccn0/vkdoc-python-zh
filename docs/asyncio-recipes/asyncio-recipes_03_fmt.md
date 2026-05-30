# 3. 使用协程和 Async/Await

*协程* 是事件循环/调度程序的工作单元，可以理解为可挂起的函数。"co" 在协程中并不是来自并发这个词，而是来自 *合作* 这个词。

协程 "合作" 与调度协程的事件循环。如果协程 "逻辑上阻塞"，意味着它等待某种 I/O，协程可以将控制权交回事件循环。然后循环可以决定如何使用释放的资源（CPU 时间）来调度其他 "等待和就绪" 的协程。循环可以决定如何使用释放的资源（CPU 时间）来调度其他挂起的协程。

在 asyncio 中，我们区分 *协程* 和 *协程函数*。协程是协程函数返回的对象，可以是运行、完成、取消或挂起的状态。如果我们这样做不会引起歧义，我们可以互换使用这些术语。

## 基于生成器的协程函数编写

### 问题

我们无法在 3.5 之前的 Python 解释器中使用使用 `async` 关键字定义的协程。

### 解决方案

使用 `@asyncio.coroutine` 装饰器定义的函数称为 *生成器*，它们提供了在 3.5 之前的 Python 解释器中编写协程的方法。

```python
import asyncio
@asyncio.coroutine
def coro():
value = yield from inner()
print(value)
@asyncio.coroutine
def inner():
return [1, 2, 3]
asyncio.run(coro()) # 将打印 [1, 2, 3]
```

### 工作原理

可以使用 `@asyncio.coroutine` 装饰器来编写基于生成器的协程。

在它们的主体中，我们只能使用 `yield from` 关键字来调用其他协程或挂起它们——使用 `await` 将引发 `SyntaxError`。

然而，在非协程生成器中使用 `yield from` 调用原生协程对象（如 `asyncio.sleep(1)`），将引发 `TypeError`：

```python
import asyncio
def main():
yield from asyncio.sleep(1)
asyncio.run(main())
```

### 注意

基于生成器的协程自 Python 版本 3.7 起已弃用，并将从 Python 版本 3.10 中删除。

此外，装饰器不是严格强制执行的。这意味着我们也可以在事件循环上运行函数体内部包含 `yield from` 的函数！

## 编写原生协程

### 问题

能够编写协程是使用 `asyncio` 的高效方式的第一步。

### 解决方案

原生协程函数是返回协程的函数，而协程是协同调度的 asyncio 原语。它们是编写协程函数的首选方式。原生协程函数使用 `async def` 语法定义。

它们在功能上与已弃用的基于生成器的协程函数相当。`async def` 转移了定义协程函数所需的所有语义。在协程函数体内部不需要包含 `await` 关键字。

```python
import asyncio
async def coroutine(*args, **kwargs):
pass
assert asyncio.iscoroutine(coroutine())
assert asyncio.iscoroutinefunction(coroutine)
```

### 工作原理

既然你有一个带有 `async` 关键字的协程函数，你可以在其体中使用 `await` 关键字来等待其他协程。

使用谓词函数 `inspect.iscoroutine` 和 `inspect.iscoroutinefunction`，我们可以确定一个对象是否真的是原生协程（函数）。

协程在 asyncio 提供的循环实现上运行，并且仅使用 `await` 关键字将控制权委托给其他协程。

### 注意

每次你可以在基于生成器的协程中使用 `yield from` 时，现在你必须在协程函数体内部使用 `await` 关键字。

## 运行协程并阻塞/等待其完成

### 问题

需要一个语法机制来精确地确定协程何时完成。此机制还必须是可挂起和可恢复的。

### 解决方案

使用 `await` 关键字，我们具备了以预期方式处理等待原生协程的工具。

```python
import asyncio
async def coroutine(*args,**kwargs):
print("等待下一个协程...")
await another_coroutine(*args,**kwargs)
print("这将跟随 '完成'")
async def another_coroutine(*args,**kwargs):
await asyncio.sleep(3)
print("完成")
```

### 如何工作

名为 `coroutine` 的协程函数在其体内有一个名为 `await another_coroutine(*args,**kwargs)` 的语句，该语句使用 `await` 关键字向事件循环发出信号，表明它正在等待 `another_coroutine` 的完成。

相同的机制在 `await asyncio.sleep(3)` 语句中使用，以停止包含的协程的执行。

基本上，await 是一个带有额外的可等待类型检查和更直观的操作符优先级的 `yield from`，这反映在下表中的以下表格中：

| 操作符 | 描述 |
| --- | --- |
| `yield x, yield from x` | Yield 表达式 |
| `lambda` | Lambda 表达式 |
| `if -- else` | 条件表达式 |
| `or` | 布尔 `OR` |
| `and` | 布尔 `AND` |
| `not x` | 布尔 `NOT` |
| `in, not in, is, is not, <, <=, >, >=, !=, ==` | 比较运算符，包括成员测试和身份测试 |
| `&#124;` | 位 `OR` |
| `^` | 位 `XOR` |
| `&` | 位 `AND` |
| `<<, >>` | 移位 |
| `+, -` | 加法和减法 |
| `*, @, /, //, %` | 乘法、矩阵乘法、除法、余数 |
| `+x, -x, ~x` | 正数、负数、位 `NOT` |
| `**` | 幂运算 |
| `await x` | Await 表达式 |
| `x[index], x[index:index], x(arguments...),x.attribute` | 订阅、切片、调用、属性引用 |
| `(expressions...), [expressions...], {key:value...}, {expressions...}` | 绑定或元组显示、列表显示、字典显示、集合显示 |

更新优先级使得 `return await` 这样的结构成为可能。之前，你必须将 `yield from` 和随后的协程放入括号中才能做到这一点：

```python
return (yield from asyncio.sleep(1))
# vs.
return await asyncio.sleep(1)
```

## 运行协程并等待其完成

### 问题

我们已经学会了如何阻塞直到协程执行完成。但我们希望将等待推迟到某个地方，以解耦协程的调度。我们还想能够确定它何时完成，并在那时安排回调。

### 解决方案

使用 `await` 关键字与 `asyncio.create_task` 结合使用，我们可以将运行协程与等待它解耦。

```python
import asyncio
async def coroutine_to_run():
print(await asyncio.sleep(1, result="I have finished!"))
async def main():
task = asyncio.create_task(coroutine_to_run())
await task
asyncio.run(main())
```

### 如何工作

这个解决方案与上一个非常相似。它使用 `asyncio.create_task` 安排协程 `coroutine_to_run`，并返回一个可以用来等待已安排的协程的任务。

### 注意

协程在调用 `asyncio.create_task` 后不久就开始运行。

由于将任务调度和等待分开，我们有了创建具有序列保证的代码的灵活性，同时也能够安排更多的工作或附加回调，以便在消费时执行。

### 注意

不建议使用回调，因为回调的调度顺序是未定义的，并且是实现细节。

## 使用超时等待协程

### 问题

给定一个需要安排的协程和一个以秒为单位的超时，如果在该时间段内没有完成，我们如何取消已安排的例程？

### 解决方案

理想情况下，我们不想安排另一个协程来取消例程。在“安排时间”上指定这一点会更好。

```
import asyncio
async def delayed_print(text, delay):
    print(await asyncio.sleep(delay, text))
async def main():
    delay = 3
    on_time_coro = delayed_print(f"I will print after {delay} seconds", delay)
    await asyncio.wait_for(on_time_coro, delay + 1)
    try:
        delayed_coro = delayed_print(f"I will print after {delay+1} seconds", delay + 1)
        await asyncio.wait_for(delayed_coro, delay)
    except asyncio.TimeoutError:
        print(f"I timed out after {delay} seconds")
asyncio.run(main())
```

### 如何工作

正如我们所看到的，`asyncio` 提供了 `asyncio.wait_for` 函数。

它安全地从给定在时间边界内运行的协程的调用中返回，否则抛出 `asyncio.TimeoutError`。

## 取消协程

### 问题

设计一个复杂的并发系统可能需要取消你在事件循环上安排的工作负载。

考虑以下执行场景：你想要向客户数据库发送个性化的电子邮件。个性化需要网络查询，发送电子邮件需要数据库查询。

这些查询可以并发运行。如果其中任何一个查询导致错误，另一个查询需要被取消。

我们将学习如何线程安全地取消已安排的协程，以及如何非线程安全地取消。

### 解决方案 #1

使用从 `asyncio.create_task` 收到的任务对象，可以控制底层协程的执行状态。

```
import asyncio
async def cancellable(delay=10):
    loop = asyncio.get_running_loop()
    try:
        now = loop.time()
        print(f"Sleeping from {now} for {delay} seconds ...")
        await asyncio.sleep(delay, loop=loop)
        print(f"Slept {delay} seconds ...")
    except asyncio.CancelledError:
        print(f"Cancelled at {now} after {loop.time()-now} seconds")
async def main():
    coro = cancellable()
    task = asyncio.create_task(coro)
    await asyncio.sleep(3)
    task.cancel()
asyncio.run(main())
```

### 如何工作

第一个解决方案是最明显的。任务是一个未来子类的实例，因此有一个 `cancel` 方法，可以调用它来取消对应协程的事件循环中的调度，并中止它（如果它在运行）。

这不受当前线程的影响。如果你知道你的应用程序是单线程的，或者你绝对确信你正在处理的循环实际上是在同一线程上，你可以这样做。

### 解决方案 #2

另一种线程安全地取消协程的方法是使用 `loop.call_soon_threadsafe` API 与 `handle.cancel` 方法结合使用。

```
import asyncio
async def cancellable(delay=10):
    loop = asyncio.get_running_loop()
    try:
        now = loop.time()
        print(f"Sleeping from {now} for {delay} seconds ...")
        await asyncio.sleep(delay)
        print(f"Slept for {delay} seconds without disturbance...")
    except asyncio.CancelledError:
        print(f"Cancelled at {now} after {loop.time()-now} seconds")
async def main():
    coro = cancellable()
    task = asyncio.create_task(coro)
    await asyncio.sleep(3)
    def canceller(task, fut):
        task.cancel()
        fut.set_result(None)
    loop = asyncio.get_running_loop()
    fut = loop.create_future()
    loop.call_soon_threadsafe(canceller, task, fut)
    await fut
asyncio.run(main())
```

### 如何工作

如果你在另一个线程上，你不能安全地使用 `loop.call_soon` 或 `loop.call_at` 安排回调。

你需要使用 `loop.call_threadsafe` 方法，这实际上是一个异步安排。

为了能够知道安排的协程何时完成，你可以传递一个未来对象，并在正确的时间调用它，然后在外部等待它。

## 取消多个协程

### 问题

如果我们想一次性取消多个已安排的协程怎么办？例如，协程迭代构建一些结果。我们要么完全接收结果，要么停止程序，因为结果已经变得无关紧要。

在这里，我们将学习如何利用 `asyncio.gather` 和 `asyncio.CancelledError` 构建一个优雅的解决方案，它可以做到这一点。

### 解决方案

`asyncio.gather` 方法是一个高级工具，可以用来组合协程，同时抑制抛出的异常，并将它们作为结果值返回。通过使用关键字参数 `return_exceptions` 来返回异常。

```
import asyncio
async def cancellable(delay=10, *, loop):
    try:
        now = loop.time()
        print(f"Sleeping from {now} for {delay} seconds ...")
        await asyncio.sleep(delay)
        print(f"Slept for {delay} seconds without disturbance...")
    except asyncio.CancelledError:
        print(f"Cancelled at {now} after {loop.time()-now} seconds")
def canceller(task, fut):
    task.cancel()
    fut.set_result(None)
async def cancel_threadsafe(gathered_tasks, loop):
    fut = loop.create_future()
    loop.call_soon_threadsafe(canceller, gathered_tasks, fut)
    await fut
async def main():
    loop = asyncio.get_running_loop()
    coros = [cancellable(i, loop=loop) for i in range(10)]
    gathered_tasks = asyncio.gather(*coros)
    # 在这里添加延迟，以便我们可以看到前三个协程运行不受干扰
    await asyncio.sleep(3)
    await cancel_threadsafe(gathered_tasks, loop)
    try:
        await gathered_tasks
    except asyncio.CancelledError:
        print("Was cancelled")
asyncio.run(main())
```

### 工作原理

使用 `asyncio.gather`，我们可以做以下事情：

*   并发调度传递给它的所有协程

*   接收一个 `GatheringFuture`，可以用来同时取消所有协程

如果成功等待，`asyncio.gather` 返回一个包含所有结果的列表。`asyncio.gather` 支持一个名为 `return_exceptions` 的关键字参数，它可以改变 `GatheringFuture` 上的结果集。

如果在计划中的协程中发生异常，它要么向上冒泡，要么作为参数返回。

### 注意

无论 `return_exceptions` 参数设置为 `True` 还是 `False`，从 Python 3.7 开始，`GatheringFuture` 的取消总是被传播。

## 防止协程被取消

### 问题

一些协程对于系统的完整性至关重要，因此我们不允许它们意外被取消。例如，一些系统初始化钩子需要在我们可以运行其他任何内容之前执行。因此，我们不允许它们意外被取消。

### 解决方案

如果您想确保协程不能从外部被取消，可以使用 `asyncio.shield`。

```python
import asyncio
async def cancellable(delay=10):
    now = asyncio.get_running_loop().time()
    try:
        print(f"Sleeping from {now} for {delay} seconds ...")
        await asyncio.sleep(delay)
        print(f"Slept for {delay} seconds without disturbance...")
    except asyncio.CancelledError:
        print("I was disturbed in my sleep!")
    def canceller(task, fut):
        task.cancel()
        fut.set_result(None)
    async def cancel_threadsafe(task, *, delay=3, loop):
        await asyncio.sleep(delay)
        fut = loop.create_future()
        loop.call_soon_threadsafe(canceller, task, fut)
        await fut
    async def main():
        complete_time = 10
        cancel_after_secs = 3
        loop = asyncio.get_running_loop()
        coro = cancellable(delay=complete_time)
        shielded_task = asyncio.shield(coro)
        asyncio.create_task(cancel_threadsafe(shielded_task, delay=cancel_after_secs, loop=loop))
        try:
            await shielded_task
        except asyncio.CancelledError:
            await asyncio.sleep(complete_time - cancel_after_secs)
    asyncio.run(main())
```

### 工作原理

在保护任务之后，您可以安全地调用受保护任务上的 `cancel`，而不用担心受保护的协程/任务也会被取消。

请注意，您不能使用 `asyncio.shield` 来保护协程不被其自身取消。鉴于 `asyncio.shield` 的实现方式（在 Python 3.7 版本中），它会在全局任务列表中添加另一个任务。

因此，如果您有类似于 `gather(*all_tasks()).cancel()` 的关闭逻辑，您可能会取消受保护操作的内层任务。

## 链接协程

### 问题

使用并发并不意味着我们的代码免于对顺序和结果的假设。事实上，有一个简单易懂的方式来表达它们甚至更为重要。

### 解决方案

为此，我们可以使用 `await` 关键字，它可以用来阻塞执行直到可等待对象返回或被取消。

```python
import asyncio
async def print_delayed(delay, text):
    print(await asyncio.sleep(delay, text))
async def main():
    await print_delayed(1, "Printing this after 1 second")
    await print_delayed(1, "Printing this after 2 seconds")
    await print_delayed(1, "Printing this after 3 seconds")
    asyncio.run(main())
```

### 工作原理

由于协程也运行在 GIL 下，因此同一时间只有一个协程可以在循环上运行。

我们使用 `await` 关键字来在循环上调度一个 *可等待对象*，前提是在可等待对象执行完毕或被取消时返回。

可等待对象可以是以下之一：

*   从原生协程函数返回的原生协程对象。

*   从用 `@asyncio.coroutine()` 装饰的函数返回的基于生成器的协程对象。

*   具有返回迭代器的 `__await__` 方法的对象（futures 属于这一类）。

您可以通过 `inspect.isawaitable` 来检查可等待对象。

## 等待多个协程

### 问题

我们想要同时等待多个协程。

### 解决方案

我们有两种等待多个协程的方法：

*   `asyncio.gather`

*   `asyncio.wait`

两者都有其用例。`asyncio.gather` 函数提供了一种在同时分组和等待/取消多个协程的方法，如前例所示。

如果您唯一的用例是同时调度多个协程，您可以安全地假设 `asyncio.gather` 足以完成这项工作。

```python
import asyncio
async def print_delayed(delay, text, result):
    print(await asyncio.sleep(delay, text))
async def main():
    workload = [
        print_delayed(1, "Printing this after 1 second", 1),
        print_delayed(1, "Printing this after 1 second", 2),
        print_delayed(1, "Printing this after 1 second", 3),
    ]
    results = await asyncio.gather(*workload)
    print(results)
    asyncio.run(main())
```

### 工作原理

`asyncio.gather` 使用 `asyncio.ensure_future` 调度和执行多个协程或未来。此 API 保留在 Python 3.7 中以实现向后兼容。它使用 `asyncio.get_event_loop` 在协程的情况下查询当前事件循环，在未来的情况下使用 `asyncio.Future.get_loop`，然后将它们都传递给 `asyncio.ensure_future` 以进行调度。

### 注意

入口顺序不一定是协程/未来的调度顺序。

所有未来都必须共享相同的事件循环。如果所有任务都成功完成，返回未来的结果是一个结果列表（按原始序列顺序，不一定按结果顺序）。

此外，还有一个名为 `return_exception` 的关键字参数，我们在“如何取消多个协程”部分中讨论过。

## 使用不同启发式方法等待多个协程

### 问题

回想一下，我们讨论了等待多个协程的两种方法：

*   `asyncio.gather`

*   `asyncio.wait`

我们还没有讨论的是 `asyncio.wait`，它可以用来使用不同的启发式方法等待多个协程。

### 解决方案 #1

我们将使用 `asyncio.wait` 和 `asyncio.ALL_COMPLETED` 等待多个协程。

```
import asyncio
async def raiser():
    raise Exception("一个异常被抛出")
async def main():
    raiser_future = asyncio.ensure_future(raiser())
    hello_world_future = asyncio.create_task(asyncio.sleep(1.0, "我回来了！"))
    coros = {raiser_future, hello_world_future}
    finished, pending = await asyncio.wait(coros, return_when=asyncio.ALL_COMPLETED)
    assert raiser_future in finished
    assert raiser_future not in pending
    assert hello_world_future in finished
    assert hello_world_future not in pending
    print(raiser_future.exception())
    print(hello_world_future.result())
asyncio.run(main())
```

### 解决方案 #2

我们将使用 `asyncio.wait` 和 `asyncio.FIRST_EXCEPTION` 等待多个协程。

```
import asyncio
async def raiser():
    raise Exception("一个异常被抛出")
async def main():
    raiser_future = asyncio.ensure_future(raiser())
    hello_world_future = asyncio.create_task(asyncio.sleep(1.0, "我回来了！"))
    coros = {raiser_future, hello_world_future}
    finished, pending = await asyncio.wait(coros, return_when=asyncio.FIRST_EXCEPTION)
    assert raiser_future in finished
    assert raiser_future not in pending
    assert hello_world_future not in finished
    assert hello_world_future in pending
    print(raiser_future.exception())
    err_was_thrown = None
    try:
        print(hello_world_future.result())
    except asyncio.InvalidStateError as err:
        err_was_thrown = err
    assert err_was_thrown
asyncio.run(main())
```

### 解决方案 #3

我们将使用 `asyncio.wait` 和 `asyncio.FIRST_COMPLETED` 等待多个协程。

```
import asyncio
async def raiser():
    raise Exception("一个异常被抛出")
async def main():
    raiser_future = asyncio.ensure_future(raiser())
    hello_world_future = asyncio.create_task(asyncio.sleep(1.0, "我回来了！"))
    coros = {raiser_future, hello_world_future}
    finished, pending = await asyncio.wait(coros, return_when=asyncio.FIRST_COMPLETED)
    assert raiser_future in finished
    assert raiser_future not in pending
    assert hello_world_future not in finished
    assert hello_world_future in pending
    print(raiser_future.exception())
    err_was_thrown = None
    try:
        print(hello_world_future.result())
    except asyncio.InvalidStateError as err:
        err_was_thrown = err
    assert err_was_thrown
asyncio.run(main())
```

### 工作原理

本节的不同解决方案展示了 `asyncio.wait` 在不同 `return_when` 参数值下的行为。

`asyncio.wait` 比起 `asyncio.gather` 来说更底层，因为它可以用来分组协程，但不能用于取消操作。它接受一个关键字参数 `return_when`，用于指定等待策略。它返回两个值——两个集合，分别包含已完成和待完成的任务。

`return_when` 参数的允许值如下：

*   `FIRST_COMPLETED`：当任何未来对象完成或被取消时返回。

*   `FIRST_EXCEPTION`：当任何未来对象通过抛出异常完成时返回。如果没有未来对象抛出异常，则此值等同于 `ALL_COMPLETED`。

*   `ALL_COMPLETED`：当所有未来对象完成或被取消时返回。

### 注意

您不应直接将协程传递给 `asyncio.wait`，而应首先通过 `asyncio.create_task` 或 `loop.create_task` 将其包装在任务中。这样做的原因是协程在 `asyncio.wait` 中是通过 `ensure_future` 包装的。`ensure_future` 不会改变未来实例。无法使用协程检查 `asyncio.wait` 返回的集合（（完成，待完成））中的状态。

我们添加了 `assert` 来说明 `asyncio.wait` 在 `return_when` 参数的可能值下的行为。

### 注意

仅调用 `raiser_future.exception()` 并不是一个安全的选择，因为它可能会抛出 `CancelledError`。

## 等待多个协程并忽略异常

### 问题

到目前为止，我们知道有两种运行多个协程并等待它们的方法，分别是：

*   `asyncio.gather`

*   `asyncio.wait`

在这两种情况下，我们需要确保收集所有协程/任务的未来对象不会被取消。

我们也知道如何实现取消安全性，即使用 `asyncio.shield`。

### 解决方案

现在我们学习如何结合所有这些知识来使用 `asyncio.gather` 和 `asyncio.shield` 等待多个协程并忽略异常：

```
import asyncio
import sys
async def print_delayed(delay, text):
    print(await asyncio.sleep(delay, text))
async def raise_delayed(delay, text):
    raise Exception(await asyncio.sleep(delay, text))
async def main():
    workload = [
        print_delayed(5, "5 秒后打印此内容"),
        raise_delayed(5, "5 秒后抛出此内容"),
        print_delayed(5, "5 秒后打印此内容"),
    ]
    res = None
    try:
        gathered = asyncio.gather(*workload, return_exceptions=True)
        res = await gathered
    except asyncio.CancelledError:
        print("收集的任务被取消", file=sys.stderr)
    finally:
        print("结果:", res)
asyncio.run(main())
```

### 工作原理

我们使用 `asyncio.gather` 函数安排我们的工作负载；请注意，我们还安排了一个将抛出异常的协程。

为了防止我们的 `GatheringFuture` 提前取消，我们将所有内容包装在一个 `try except` 块中，因为 `asyncio.shield` 没有作用。

注意：`try except` 块只是阻止 `CancelledError` 向上冒泡，而 `GatheringFuture` 后面的协程仍然会被取消。

然而，将 `return_exceptions` 设置为 `True`，则将所有异常（包括 `CancelledErrors`）转换为返回值。您可以在返回列表的相应位置找到它们。

## 等待特定条件

### 问题

我们想要创建一个简单的 API，允许我们等待一个协程，如果选择的条件无效。理想情况下，该 API 将允许我们传递我们的条件作为谓词函数。

### 解决方案

`asyncio` 提供了条件变量的实现，这是一种同步原语。它们使协程能够等待直到条件发生。

```python
import asyncio

async def execute_on(condition, coro, predicate):
    async with condition:
        await condition.wait_for(predicate)
        await coro

async def print_coro(text):
    print(text)

async def worker(numbers):
    while numbers:
        print("数字:", numbers)
        numbers.pop()
        await asyncio.sleep(0.25)

async def main():
    numbers = list(range(10))
    condition = asyncio.Condition()
    is_empty = lambda: not numbers
    await worker(numbers)
    await execute_on(condition, print_coro("完成！"), is_empty)

asyncio.run(main())
```

### 工作原理

我们可以使用 `condition` 变量来监控我们的工作协程的完成情况，该协程逐个弹出数字列表中的数字。

条件变量为我们提供了隐式和显式通知。它们可以监控一个反复调用的谓词，直到它变为真，或者通过调用 `condition_variable.notify` 或 `condition_variable.notify_all` 来通知等待者。

示例使用 `implicit notifying`。因此，我们的谓词函数 `is_empty = lambda: not numbers` 必须返回 `True`，以便条件变量的锁被释放。

我们定义了辅助协程函数 `execute_on`，它正确地设置了条件变量中的锁。这发生在我们使用 `wait_for` 协程方法等待谓词为真并调度传递的协程之前。

### 注意

如果您在多个协程中使用条件变量，则需要传递自己的 `asyncio.Lock` 实例！