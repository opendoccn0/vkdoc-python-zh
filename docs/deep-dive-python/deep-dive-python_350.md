# 检查并等待
...
```

使用`with`使代码更容易阅读且更安全。

### 共享状态与消息传递

在多进程使用中，通常最好完全避免共享状态。相反，传递消息（例如，使用队列或管道）更容易推理，并导致更少的错误。

尽管如此，在某些情况下，共享状态是有用或必要的。例如

*   一个共享计数器或标志

*   应该为了性能原因共享的只读数据结构

*   多个进程更新共享的日志或字典

在这些情况下，上述同步工具帮助我们安全地管理访问。

## 结论

Python 的`multiprocessing`模块为我们提供了一种在多个 CPU 核心上真正并行运行代码的方法。与受全局解释器锁（GIL）限制的线程不同，每个进程都在自己的 Python 解释器和内存空间中运行。这使我们能够充分利用多核系统进行 CPU 密集型任务，如数据处理、计算或模拟。当任务独立且可以跨核心分割以提高执行速度时，多进程特别有用。

在本章中，我们介绍了使用`Process`类创建和管理进程的基本知识。我们探讨了如何使用共享内存（`Value`、`Array`）、管道、队列和管理器对象来共享数据。我们研究了同步工具，如`Lock`、`Semaphore`、`Event`、`Condition`和`Barrier`及其使用场景。我们还考察了进程池（`Pool`、`ProcessPoolExecutor`）如何有效地分配任务到工作者，以及如何处理结果和异常。最后，我们讨论了不同的进程启动方法——`spawn`、`fork`和`forkserver`——以及如何根据平台和程序需求选择正确的方法。

多进程最适合 CPU 密集型工作。对于 I/O 密集型任务，线程或异步代码通常更适合。在某些项目中，结合不同的并发模型是有意义的——例如，使用进程来并行化 CPU 任务，使用线程来处理网络或文件 I/O。正确的选择取决于手头的任务。在下一章中，我们将探索`asyncio`，Python 的异步编程库，并了解它在不同场景下与多进程和线程的比较。

# 16. Asyncio

在前一章中，我们探讨了多进程作为在多个 CPU 核心上实现真正并行的一种方式。虽然多进程对于 CPU 密集型任务来说很棒，但它带来了创建和管理单独进程的开销。

在本章中，我们将重点转向异步编程，这是一种使单个线程能够高效地处理多个任务的技术。我们不是按顺序执行每个任务，而是在任务等待（如网络响应或文件读取）时暂停任务，并在同时切换到另一个任务。这种非阻塞方法对于 I/O 密集型操作特别有用，它允许我们编写既快又响应的代码，即使在处理许多并发任务时也是如此。我们将深入了解 Python 的`asyncio`模块，了解事件循环的工作原理，并学习如何有效地编写和构建异步代码。

## 异步编程是什么？

与同步编程相比，任何等待（如读取文件或发起网络请求）的函数都会停止其他所有操作，直到它完成。相比之下，异步编程允许我们在等待操作时启动操作并继续做其他事情。当操作完成时，我们会收到通知，并可以继续之前的位置。在 Python 的`asyncio`中，这个通知系统由事件循环处理。

## 事件循环和协作多任务

事件循环是驱动异步程序的动力引擎。当我们启动一个异步操作时，我们将它注册到事件循环中。循环会不断检查操作是否完成，并在准备好时恢复它。

`asyncio`依赖于协作多任务。这意味着任务必须通过使用`await`自愿地放弃控制权。与线程或进程不同，操作系统可以在任何时候中断它们，异步任务除非它们明确选择停止，否则不会停止。这种可预测性使得调试更容易，因为协程将在没有中断的情况下运行，直到它遇到`await`。

## `async`和`await`关键字

Python 引入了`async`和`await`来使异步编程更容易阅读和编写。

*   `async def`：将函数标记为协程，它可以暂停和恢复执行

*   `await`：暂停协程直到另一个协程或可等待对象完成

调用`async def`函数返回一个协程对象。此对象不会运行，直到我们等待它或将其调度到事件循环中。



## 当何时使用 Asyncio（I/O Bound 与 CPU Bound）

Asyncio 在处理 I/O-bound 任务时表现最佳。这些任务包括：

*   发起网络请求

*   读写文件或套接字

*   查询数据库或远程服务

在这些情况下，当一个任务等待时，其他任务可以运行。这使得单个线程的利用效率更高。

Asyncio 不适合 CPU-bound 任务。这些任务会让处理器忙于进行大量计算。由于 asyncio 在一个线程上运行所有任务，CPU-bound 任务会阻塞其他任务，除非我们明确地将它们卸载到单独的线程或进程中。对于这种情况，最好使用 `multiprocessing` 或类似选项。

## Asyncio 的优势

以下是 asyncio 可以成为好选择的原因：

*   使用一个线程处理许多任务，减少内存使用。

*   任务切换仅在 `await` 点发生，使得行为更容易预测。

*   I/O 等待不会冻结程序；其他任务可以继续。

*   提供了高级 API 和低级控制，以实现灵活性。

## Asyncio 中的上下文切换

Asyncio 的并发依赖于协作上下文切换。每个 `await` 都标记了一个事件循环可以暂停一个任务并运行另一个任务的地方。这确保了任务可以有效地共享执行时间。

与线程不同，切换可以在任何时候发生，异步任务仅在 `await` 处切换。这避免了共享数据和竞态条件中的许多问题。

然而，这也意味着我们必须将 `await` 放在正确的位置。没有 `await` 的长时间运行循环会阻塞其他任务。我们应该在这些循环中插入 `await`（甚至像 `asyncio.sleep(0)` 这样的东西）以保持程序响应。

## 创建和运行 Asyncio 程序

要开始编写 asyncio 程序，我们定义异步函数（协程）并使用 asyncio 事件循环来运行它们。

### `async def` 用于协程

协程是 asyncio 程序的构建块。我们使用 `async def` 定义协程。当调用此类函数时，它不会立即执行。相反，它返回一个协程对象。该对象表示一个待定任务，该任务必须被等待或安排运行。

```
async def my_coroutine():
print("Hello")
await asyncio.sleep(1)
print("World")
```

在这个例子中，调用 `my_coroutine()` 只会创建一个协程对象。要实际运行它，我们必须从另一个协程等待它或安排它运行。

### 使用 `asyncio.run()` 启动事件循环

执行 asyncio 程序的最简单方法是使用 `asyncio.run()`。此函数接受一个协程，启动一个新的事件循环，运行协程直到完成，然后关闭循环。它隐藏了手动管理事件循环所需的样板代码。

```
async def main():
print("Starting main")
await asyncio.sleep(1)
print("Finishing main")
if __name__ == "__main__":
asyncio.run(main())
```

在这里，`asyncio.run(main())` 创建一个事件循环，执行 `main` 协程，并在完成后进行清理。这是自 Python 3.7 以来首选的方法。在旧版本中，我们必须手动获取循环并使用 `loop.run_until_complete(main())`。

此函数应在程序的入口点中调用一次。在协程内部，我们应该使用 `await` 或安排新任务。在现有事件循环中调用 `asyncio.run()` 将引发错误。

### 基本示例：并发网络请求

为了了解 asyncio 的好处，让我们看看一个基本的例子，即并发地发起多个 HTTP 请求。我们将使用 `aiohttp` 库并行获取几个网页。

```
import asyncio
import aiohttp
import time
async def fetch_url(session, url):
print(f"Fetching {url}")
async with session.get(url) as response:
data = await response.text()
return data[:50]  # 返回响应的前 50 个字符
async def main():
urls = [
"http://example.com",
"http://httpbin.org/delay/1",
"http://example.org"
]
start_time = time.time()
async with aiohttp.ClientSession() as session:
coros = [fetch_url(session, url) for url in urls]
results = await asyncio.gather(*coros)
duration = time.time() - start_time
for url, result in zip(urls, results):
print(f"{url}: {result}...")
print(f"Fetched {len(urls)} URLs in {duration:.2f} seconds")
if __name__ == "__main__":
asyncio.run(main())
```

在这个例子中

*   使用单个 `aiohttp.ClientSession` 来高效地管理 HTTP 连接。

*   我们使用 `fetch_url` 构建一个协程对象列表。这些协程尚未运行。

*   `asyncio.gather(*coros)` 安排它们并发运行。事件循环在 `await` 点并行处理它们。

*   最慢的请求决定了总时间。因为事件循环重叠了等待时间，所以程序比逐个请求完成得更快。

*   打印结果和所用时间。这显示了我们可以如何通过不在一个任务完成之前开始下一个任务来提高效率。

这种扇出/扇入模式——同时启动许多任务并等待它们一起完成——是 I/O-bound 应用程序的一个强大工具。当我们处理多个网络或文件操作时，我们将频繁使用这种模式。

## 与任务一起工作

在 asyncio 中，任务是一个包装协程并安排它在事件循环上运行的对象。当我们创建任务时，我们告诉事件循环：在后台运行此协程，并让我们继续。事件循环处理调度，并在达到 `await` 点时运行任务。

如果我们直接 `await` 协程，程序会在继续之前等待它完成。但如果我们想在协程执行时运行其他代码，我们需要将其转换为任务。

### 使用 **asyncio.create_task()** 创建任务

安排协程最常见的方法是使用 `asyncio.create_task()`。此函数将协程包装在任务中，并将其注册到事件循环中。该函数立即返回一个任务对象。

```
import asyncio
async def work(task_id):
print(f"Task {task_id}: starting")
await asyncio.sleep(2)
print(f"Task {task_id}: finished")
return f"result{task_id}"
async def main():
task1 = asyncio.create_task(work(1))
task2 = asyncio.create_task(work(2))
print("Tasks created, now waiting for results...")
results = await asyncio.gather(task1, task2)
print("Both tasks done, results:", results)
asyncio.run(main())
```

在这个例子中

*   使用 `create_task()` 将两个协程包装为任务。

*   一旦创建，事件循环就可以开始执行它们。

*   `gather` 调用等待它们完成并收集它们的结果。

这种模式在我们要立即启动任务但稍后等待它们时很有用。如果我们从不等待任务，它们仍然会运行，但任何异常都会作为未处理的错误打印出来。



### 任务取消

在任务完成之前，我们可能需要取消一个任务。这是通过使用 `.cancel()` 方法来完成的。当我们取消一个任务时，在协程的下一个 `await` 处会引发一个 `CancelledError`。

```
import asyncio
async def long_task():
try:
print("long_task: started")
await asyncio.sleep(5)
print("long_task: completed")
except asyncio.CancelledError:
print("long_task: cancelled!")
raise
async def main():
task = asyncio.create_task(long_task())
await asyncio.sleep(1)
print("main: cancelling long_task")
task.cancel()
try:
await task
except asyncio.CancelledError:
print("main: long_task was cancelled")
asyncio.run(main())
```

在这个例子中

*   `long_task` 在运行了一秒钟后被取消。

*   当它到达其 `await` 时，事件循环注入一个 `CancelledError`。

*   任务处理错误并退出。主协程在等待任务后捕获了相同的错误。

任务取消是协作式的：任务必须达到一个 `await` 点才能被取消。没有 `await` 的长时间运行的协程可能会阻止取消。为了保持事件循环的响应性，协程应该包括定期的 `await` 调用，即使等待时间很短。

如果一个取消的任务没有被等待，事件循环将警告该异常从未被检索。跟踪任务并妥善处理它们的完成或失败是良好的实践。

## 同步原语

当多个协程并发运行时，有时我们需要协调它们的行为或保护共享数据。Asyncio 提供了常见同步原语的异步版本：`Lock`、`Semaphore`、`Event` 和 `Condition`。这些设计为不阻塞线程而工作，与它们的 `threading` 对应物不同。

### Asyncio 锁

`asyncio.Lock` 是一个互斥原语。它确保一次只有一个协程可以进入受保护的区域。任何尝试在锁已被持有时获取锁的协程都将暂停，直到锁被释放。

这在我们需要安全地更新共享状态而不产生竞争条件时很有用。

以下是一个简化的示例，说明了如何使用 asyncio 锁来保护共享状态：

```
import asyncio
lock = asyncio.Lock()
shared_state = 0
async def critical_task(name):
global shared_state
async with lock:
current = shared_state
print(f"{name}: read shared_state = {current}")
await asyncio.sleep(0.1)
shared_state = current + 1
print(f"{name}: updated shared_state to {shared_state}")
async def main():
await asyncio.gather(*(critical_task(f"Task{i}") for i in range(5)))
asyncio.run(main())
```

锁确保一次只有一个任务修改 `shared_state`。没有锁，任务可能会以导致不一致更新的方式交错。

在内部，`asyncio.Lock` 在无法获取锁时挂起协程，并在锁变得可用时恢复它。使用 `async with lock:` 是推荐的模式，以提高清晰度和安全性。

这种类型的锁定机制在 `aiobotocore` 等库中常用，确保一次只有一个协程创建或销毁共享 AWS 客户端会话。

### Asyncio 信号量

`Semaphore` 是比锁更灵活的同步原语。它允许固定数量的协程同时访问共享部分。例如，`Semaphore(3)` 允许三个并发访问。

信号量在我们需要限制并发性时很有用，例如限制并发 HTTP 请求或数据库查询。

以下是一个使用 `aiohttp` 库（一个流行的异步 HTTP 客户端）的实际情况示例：

```
import asyncio
import aiohttp
URL = "https://httpbin.org/delay/2"
sem = asyncio.Semaphore(3)
async def fetch_with_limit(session, idx):
async with sem:
print(f"Task {idx}: starting request")
async with session.get(URL) as response:
data = await response.text()
print(f"Task {idx}: got response (length {len(data)})")
async def main():
async with aiohttp.ClientSession() as session:
tasks = [asyncio.create_task(fetch_with_limit(session, i)) for i in range(1, 7)]
await asyncio.gather(*tasks)
asyncio.run(main())
```

在这个设置中，我们启动了六个获取任务，但将并发限制为每次三个。这种技术在像网络爬虫、API 客户端或机器人这样的实际项目中很有用，这些项目需要尊重速率限制或避免过载服务。

### Asyncio 事件

`Event` 在协程之间充当一个简单的标志。最初，它未设置。协程可以使用 `await event.wait()` 等待它被设置。另一个协程可以调用 `event.set()` 来向所有等待的协程发出信号。

事件在设置或配置场景中常用。例如，一个服务可能需要在其他组件开始之前完成初始化：

```
import asyncio
config_loaded = asyncio.Event()
async def worker(name):
print(f"{name}: waiting for config...")
await config_loaded.wait()
print(f"{name}: config is loaded! Working...")
async def main():
w1 = asyncio.create_task(worker("Worker1"))
w2 = asyncio.create_task(worker("Worker2"))
print("Main: loading config (sleeping 2s)...")
await asyncio.sleep(2)
print("Main: setting event now.")
config_loaded.set()
await asyncio.sleep(1)
asyncio.run(main())
```

在这个例子中，两个工作者开始并等待配置加载。当 `config_loaded.set()` 被调用时，两者立即恢复。这种类型的信号在具有启动阶段的程序中很常见，如等待初始化步骤完成的后台工作者。

### Asyncio 条件

`Condition` 结合了锁和通知等待协程的能力。协程可以使用 `await condition.wait()` 等待条件为真，其他协程可以使用 `condition.notify()` 或 `condition.notify_all()` 来唤醒它们。

这种模式在共享状态随时间变化且多个消费者等待某些条件继续的情况下很有用。

以下是一个使用 `asyncio.Condition` 模拟生产者-消费者模式的示例。这种模式也用于像 Home Assistant 这样的开源项目，用于协调实体状态更新：

```
import asyncio
import random
buffer = []
condition = asyncio.Condition()
async def consumer(name):
while True:
async with condition:
while not buffer:
await condition.wait()
item = buffer.pop(0)
print(f"{name} consumed {item}")
await asyncio.sleep(random.uniform(0.5, 1.0))
async def producer(count):
for i in range(1, count + 1):
await asyncio.sleep(random.uniform(0.1, 0.5))
async with condition:
buffer.append(i)
print(f"Producer added item {i}")
condition.notify(1)
async with condition:
buffer.append(None)
condition.notify_all()
async def main():
consumers = [asyncio.create_task(consumer(f"Consumer{n}")) for n in (1, 2)]
prod = asyncio.create_task(producer(5))
await prod
await asyncio.gather(*consumers)
asyncio.run(main())
```

生产者创建项目并将它们添加到共享缓冲区。消费者等待项目出现，然后处理它们。一旦所有项目都生产出来，就会添加一个哨兵值（`None`）来表示终止。

这种基于条件的协调对于控制依赖于共享状态变化的多个任务之间的交互非常有用。它特别适用于设计内部事件系统、自定义任务队列或缓冲机制。

## 上下文变量

在处理并发时，尤其是在异步应用程序中，经常需要在多层函数调用中携带上下文特定的信息——如请求 ID 或用户身份。在多线程程序中，这通常使用线程局部存储来处理。但在 asyncio 中，由于任务是在单个线程上多路复用的，这种方法不起作用。这就是 Python 的 `contextvars` 模块发挥作用的地方。

上下文变量提供任务局部存储。每个协程都可以有自己的变量版本，即使所有任务共享相同的线程。这使得在异步代码中干净地管理上下文成为可能。



### 异步编程中上下文变量的需求

在多线程应用程序中，通常使用线程局部变量来存储特定请求的数据，而无需显式地通过每个函数传递。然而，这种方法在异步编程中失败，因为所有协程都在单个线程上运行。任何全局或线程局部状态都会在任务之间共享，导致不正确或不安全的行为。

上下文变量通过为每个任务提供变量的独立副本来解决此问题。这些变量会自动在 `await` 边界处传播，并且与其他任务隔离。

一个常见的实际场景涉及像 FastAPI 或 Starlette 这样的 Web 框架。这些框架使用上下文变量来存储像当前请求或数据库会话这样的数据。中间件可以在请求开始时设置这些变量，而代码库的深层代码可以访问它们，而无需显式地将它们传递到堆栈中。

### 创建和使用上下文变量

我们使用 `contextvars` 模块中的 `ContextVar` 类创建上下文变量。我们可以使用 `.set()` 和 `.get()` 来设置和检索其值。

```
from contextvars import ContextVar
current_request = ContextVar("current_request", default=None)
current_db = ContextVar("current_db_session", default=None)
async def request_handler(request):
token_req = current_request.set(request)
db_session = object()  # 数据库会话的占位符
token_db = current_db.set(db_session)
try:
print("处理请求，当前请求:", current_request.get())
await process_request()
finally:
current_db.reset(token_db)
current_request.reset(token_req)
async def process_request():
db = current_db.get()
req = current_request.get()
print("处理请求:", req, "使用数据库会话:", db)
```

在这个片段中，`request_handler` 为请求和数据库会话设置了上下文变量。然后可以在堆栈的深层访问它们，而无需显式传递。这对于日志记录、错误处理或事务管理等非常有用。

FastAPI 使用类似的模式将请求或身份验证上下文等对象与当前执行的任务关联起来。

### 上下文变量和任务层次结构

当创建任务时，它会继承当前上下文的副本。这意味着如果在创建任务之前设置了变量，该任务将看到相同的初始值。任务对变量所做的任何更改都仅限于该任务。

以下是一个示例：

```
from contextvars import ContextVar
import asyncio
var = ContextVar("var", default="initial")
async def subtask():
print("子任务看到 var =", var.get())
var.set("subtask-val")
print("子任务将 var 更改为", var.get())
async def main():
var.set("main-val")
print("主任务设置 var 为", var.get())
t = asyncio.create_task(subtask())
await t
print("回到主任务，var =", var.get())
asyncio.run(main())
```

以下是输出：

```
主任务设置 var 为 main-val
子任务看到 var = main-val
子任务将 var 更改为 subtask-val
回到主任务，var = main-val
```

这表明 `subtask` 从主任务继承了 `var` 的值，但 `subtask` 内部的更改不会影响主任务的视图。

### 默认值和令牌管理

当我们对上下文变量调用 `.set()` 时，它返回一个令牌对象。此令牌存储以前的值（或指示未设置值）。我们可以稍后通过 `.reset()` 将此令牌传递以将变量恢复到其早期状态。这在嵌套上下文中非常有用，可以避免在协程边界之间泄漏值。

如果我们尝试对未设置值且没有默认值的上下文变量调用 `.get()`，它将引发错误。因此，在创建时提供默认值通常是好主意。

正确管理令牌确保上下文变量不会相互干扰，尤其是在涉及多个任务或请求时。

## 异步编程中的并发模式

Asyncio 提供了构建并发应用程序的灵活工具。随着时间的推移，一些并发模式在现实世界的用例中频繁出现。通过理解这些模式，我们可以设计出更容易推理且在负载下表现更好的系统。

### 扇出/扇入

扇出/扇入是一种模式，其中一个协程触发多个并发任务（扇出），等待它们完成，并收集它们的结果（扇入）。

此模式在需要同时运行多个独立的 I/O 密集型操作时特别有用，例如从多个 API 或加载多个文件中获取数据。

```
import asyncio
import aiohttp
async def fetch(session, url):
async with session.get(url) as response:
data = await response.text()
print(f"获取 {url}")
return data
async def main():
urls = [
"https://api.github.com",
"https://httpbin.org/delay/2",
"https://www.python.org"
]
async with aiohttp.ClientSession() as session:
tasks = [asyncio.create_task(fetch(session, url)) for url in urls]
print("启动获取任务，现在等待结果...")
results = await asyncio.gather(*tasks)
print("获取所有结果。大小：", [len(r) for r in results])
asyncio.run(main())
```

此示例演示了：

*   同时启动多个获取操作（扇出）

*   使用 `asyncio.gather()` 等待它们全部完成（扇入）

该模式通常用于在从多个服务收集数据以构建响应的 Web 应用程序中。

Python 3.11 引入了 `asyncio.TaskGroup` 以结构化任务管理，该模式正式化了此模式。

### 生产者-消费者

在此模式中，一个或多个生产者任务创建数据并将其放入队列中。一个或多个消费者任务检索并处理该数据。Asyncio 通过 `asyncio.Queue` 使这变得容易，该队列在底层处理同步。

这在生产者和消费者以不同速度运行或我们想要解耦数据的生成与其处理时非常有用。

```
import asyncio
import random
async def producer(queue, count):
for i in range(1, count + 1):
await asyncio.sleep(random.uniform(0.1, 0.5))
item = f"item-{i}"
await queue.put(item)
print(f"生产 {item}")
for _ in range(num_consumers):
await queue.put(None)
async def consumer(queue, name):
while True:
item = await queue.get()
if item is None:
print(f"{name}: 没有更多项目。退出。")
queue.task_done()
break
print(f"{name}: 获取 {item}")
await asyncio.sleep(random.uniform(0.2, 0.5))
print(f"{name}: 完成处理 {item}")
queue.task_done()
num_consumers = 2
async def main():
queue = asyncio.Queue()
consumers = [asyncio.create_task(consumer(queue, f"消费者{i}")) for i in range(1, num_consumers + 1)]
await producer(queue, count=5)
await queue.join()
for c in consumers:
if not c.done():
c.cancel()
asyncio.run(main())
```

此模型在事件驱动系统、数据处理管道或任何需要由多个工作者缓冲和处理工作的地方都很有用。



### 工作池

工作池是生产者-消费者模式的一种特定形式。在这里，我们有一个固定数量的消费者任务（工作者）和一个工作项流推入队列。这限制了并发性，同时仍然允许最终处理所有任务。

这种方法在网页抓取、批量处理以及需要速率限制或资源池化的系统中被广泛使用。

```
import asyncio
import aiohttp
import random
async def worker(name, session, queue):
while True:
url = await queue.get()
if url is None:
queue.task_done()
print(f"{name}: exiting")
break
try:
print(f"{name}: fetching {url}")
async with session.get(url) as response:
data = await response.text()
print(f"{name}: fetched {url} (size {len(data)})")
finally:
queue.task_done()
async def main():
urls = [f"https://httpbin.org/delay/{random.randint(1,3)}" for _ in range(10)]
queue = asyncio.Queue()
async with aiohttp.ClientSession() as session:
workers = [asyncio.create_task(worker(f"Worker{i}", session, queue)) for i in range(1, 4)]
for url in urls:
await queue.put(url)
for _ in workers:
await queue.put(None)
await queue.join()
for w in workers:
await w
asyncio.run(main())
```

在这个例子中，尽管有十个 URL 需要抓取，但一次只运行三个工作者。这减少了内存使用，并避免了压倒远程服务器。

这种模式通常用于实现爬虫、作业调度器或后台处理器的开源库中。它在并行性和控制之间提供了良好的平衡。

## Asyncio 中的错误处理

在 asyncio 代码中处理错误需要考虑一些独特的问题。因为任务可能独立运行，异常可能不会立即传播，所以我们需要有意识地制定策略来捕获和响应失败。在本节中，我们将探讨管理异步应用程序中错误的一些常见模式和最佳实践。

### 协程中的 Try-Except 块

在协程内部，错误处理与同步代码中的方式相同：我们使用 `try`/`except` 块。例如，在执行 I/O 操作，如 HTTP 请求或数据库调用时，捕获在现实世界条件下预期的异常非常重要。

```
import asyncio
import aiohttp
async def fetch_data(session, url):
try:
async with session.get(url, timeout=5) as resp:
return await resp.text()
except asyncio.TimeoutError:
print(f"Timeout fetching {url}")
return None
except aiohttp.ClientError as e:
print(f"Network error fetching {url}: {e}")
return None
async def main():
async with aiohttp.ClientSession() as session:
content = await fetch_data(session, "http://example.com/delay/10")
if content is None:
...  # 处理失败
asyncio.run(main())
```

在这个例子中，我们显式地处理超时和一般网络错误。这确保了我们的应用程序可以优雅地响应瞬态失败。

这种模式在像 `redis-py` 这样的开源库中被广泛使用，它将低级套接字超时或 I/O 错误包装在应用程序特定的异常中，确保高级逻辑免受网络波动的影响。

### 任务中的异常

当使用 `asyncio.create_task()` 调度任务且不立即等待时，它们引发的任何异常可能不会被注意到，除非我们显式地处理它。这可能导致像“任务异常从未检索”这样的警告信息。

为了防止这种情况，我们必须

*   在稍后等待任务。

*   使用 `task.add_done_callback()` 来检查结果。

*   使用 `asyncio.gather()` 包装多个任务。

以下是一个使用 `gather` 并捕获异常的示例：

```
async def failing_task():
raise RuntimeError("Something went wrong")
async def main():
results = await asyncio.gather(
failing_task(),
return_exceptions=True
)
for result in results:
if isinstance(result, Exception):
print("Caught exception:", result)
asyncio.run(main())
```

这确保了即使任务以并行方式启动和管理，也会捕获和处理异常。

### 处理 `asyncio.CancelledError`

任务取消是 asyncio 协作并发的一个核心部分。当使用 `.cancel()` 取消任务时，事件循环在下一个 `await` 点在协程内部引发 `asyncio.CancelledError`。这个异常从 `BaseException` 继承（而不是 `Exception`），所以它不会被 `except Exception:` 捕获。

重要的是要么允许这个异常传播，要么捕获它并在执行任何必要的清理后重新抛出它。

```
async def upload_file(session, file):
try:
await session.upload(file)
finally:
await session.close()
```

在这个例子中，即使任务在 `upload()` 期间被取消，`finally` 块也会运行，确保资源得到清理。

如果我们捕获 `CancelledError`，我们通常应该重新抛出它：

```
async def handler():
try:
await some_long_task()
except asyncio.CancelledError:
log("Task was cancelled")
raise  # 重新抛出以便任务被正确取消
```

如果我们忘记重新抛出，取消将被吞没，程序可能表现得像任务正常完成一样。

### 最佳实践

*   总是在已知失败点周围使用 `try/except` 块，特别是 I/O。

*   使用 `finally` 确保释放资源，如连接或锁。

*   如果创建后台任务，跟踪它们或附加回调来处理失败。

*   让 `CancelledError` 传播，除非我们正在执行清理——并且当捕获到时重新抛出它。

现实世界的 asyncio 应用程序——特别是网络服务器、抓取工具和消息系统——必须能够抵御部分失败。良好的错误处理确保我们的代码不会因意外问题而静默失败或挂起，并且清理和恢复以可预测的方式进行。

## 多线程与多进程与 Asyncio

选择正确的并发模型取决于工作负载的性质。Python 提供了三种实现并发的主要方法：多线程、多进程和 asyncio。每种方法都有其权衡，适用于不同的场景。

### 多线程

Python 的 `threading` 模块允许多个线程并发运行。然而，由于全局解释器锁（GIL），一次只能有一个线程执行 Python 字节码。这使得多线程主要适用于 I/O 密集型任务，而不是 CPU 密集型工作负载。

**当需要以下情况时使用多线程**

*   我们需要执行阻塞 I/O（文件操作、网络调用）并希望重叠它们。

*   我们正在使用释放 GIL 的库（如许多 C 扩展）。

*   我们需要与基于线程的遗留代码或 API 集成。

**限制**：线程共享内存和状态，因此必须小心使用锁定来防止竞争条件。由于抢占式上下文切换，调试线程程序可能很复杂。

### 多进程

Python 的 `multiprocessing` 模块会生成并行运行的独立进程。每个进程都有自己的内存空间。这使得多进程非常适合 CPU 密集型工作负载。

**当需要以下情况时使用多进程**

*   我们需要执行 CPU 密集型计算（图像处理、科学计算）。

*   我们想利用多个核心以实现真正的并行性。

**限制**：进程间通信比线程慢，因为需要序列化（例如，`pickle`）并且默认情况下没有共享内存。启动新进程的成本也可能很高。



### 异步编程

Asyncio 允许使用协程和事件循环进行协作式多任务处理。它旨在用于高吞吐量的 I/O 密集型应用程序，在这些应用程序中，任务花费大量时间等待。

**何时使用 asyncio**

*   程序是 I/O 密集型的：进行 HTTP 请求、与数据库通信或处理用户输入。
*   我们希望在单个线程中高效地管理数千个并发操作。
*   我们需要精细控制任务调度和取消。
*   **限制**：Asyncio 不使用多个 CPU 核心。对于 CPU 密集型任务，必须与线程或进程结合使用。学习 async/await 模型以及调试异步流程可能需要思维方式的转变。

### 摘要表

| 模型 | 适用于 | GIL 影响 | 并行性 | 内存共享 | 适用于 |
| --- | --- | --- | --- | --- | --- |
| 多线程 | I/O 密集型 | GIL 限制 | 否 | 是 | 网络爬虫、文件/网络 I/O |
| 多进程 | CPU 密集型 | 无 GIL | 是 | 否（默认） | 数据分析、机器学习训练 |
| Asyncio | I/O 密集型、高并发 | GIL 适用 | 否 | N/A | 网络服务器、事件循环 |

在许多现实世界的系统中，混合方法效果最佳：使用 asyncio 管理 I/O 并发，将后台任务卸载到线程或进程池。`concurrent.futures`、`asyncio.to_thread()` 或 `Celery` 等库以及外部工具有助于连接这些范式。

## 结论

Asyncio 为在 Python 中编写并发 I/O 密集型程序提供了一个强大的模型。通过其事件循环、基于协程的设计和协作式多任务处理，它为我们提供了处理数千个并发操作的工具，而无需线程的开销。

我们探讨了事件循环如何协调异步任务，`async` 和 `await` 如何使异步代码易于阅读，以及任务、锁、信号量和上下文变量等结构如何使我们能够编写健壮的并发系统。我们还研究了现实世界的模式，如扇出/扇入、工作池和生产者-消费者队列——所有这些都是构建可扩展应用程序所必需的。

理解如何构建异步代码、管理取消和处理错误对于构建可靠的 asyncio 应用程序至关重要。通过实践，我们可以设计出既高效又易于维护的系统。Asyncio 不是线程或进程的直接替代品——它在特定场景中表现出色，尤其是在并发是 I/O 密集型且协调至关重要的场景中。

# 17. 数据序列化和持久化

在前一章中，我们探讨了使用 `asyncio` 的异步编程，学习了如何在单个线程中高效地处理多个 I/O 密集型操作。

现在，我们将注意力转向数据序列化和持久化——存储、传输和恢复数据时的两个关键概念。序列化是指将数据结构或对象状态转换为可以存储或通过网络发送的格式，稍后可以重建。另一方面，持久化意味着即使在创建它的程序结束后，数据仍然可用。

当我们想要保存应用程序状态、在系统之间共享数据或缓存对象以供以后使用时，这些技术是必不可少的。在本章中，我们将深入了解 Python 为这些任务提供的几个内置工具：

*   *JSON*：一种轻量级、基于文本的格式，既易于人类阅读和编写，也易于机器解析和生成。它广泛用于 API、Web 应用程序、配置文件和数据存储中的数据交换。

*   *Pickle*：一种 Python 特定的二进制格式，能够序列化复杂的 Python 对象。

*   *Shelve*：一个模块，提供类似字典的 API，用于在文件中持久化 Python 对象。

*   *Marshal*：Python 内部使用的低级格式，主要用于序列化代码对象。

*   *CSV*：一种简单的文本格式，用于处理表格数据，与许多工具兼容。

*   *XML*：一种结构化、可扩展的标记格式，常用于数据交换和配置文件。

在本章结束时，我们将了解根据用例和数据可移植性需求，何时以及如何有效地使用这些工具。

## JSON

Python 中的 `json` 模块提供了一种简单高效的方式来处理 JSON（JavaScript 对象表示法）数据。JSON 是一种轻量级的数据交换格式，易于人类阅读和编写，也易于机器解析和生成。它广泛用于 API、Web 应用程序、配置文件和数据存储中的数据交换。

`json` 模块提供了将 Python 对象序列化为 JSON 格式字符串以及将 JSON 字符串反序列化为 Python 对象的方法。在接下来的部分中，我们将探讨模块提供的各种函数和类。



### json.dumps()

`json.dumps()` 方法将 Python 对象序列化为 JSON 格式的字符串。

函数的签名如下：

```
json.dumps(obj, *, skipkeys=False, ensure_ascii=True, check_circular=True, allow_nan=True, cls=None, indent=None, separators=None, default=None, sort_keys=False)
```

*参数*:

*   `obj`: 要序列化的 Python 对象。

*   `skipkeys` *(默认:* `False`*)*: 如果为 `True`，则跳过不是基本类型（str、int、float、bool、None）的字典键，而不是引发 `TypeError`。

*   `ensure_ascii` *(默认:* `True`*)*: 如果为 `True`，输出将仅包含 ASCII 字符，非 ASCII 字符将被转义。如果为 `False`，输出可以包含非 ASCII 字符。

*   `check_circular` *(默认:* `True`*)*: 如果为 `True`，函数将检查循环引用，如果找到任何循环引用，则引发 `ValueError`。如果为 `False`，循环引用将导致 `OverflowError` 或更坏的情况。

*   `allow_nan` *(默认:* `True`*)*: 如果为 `True`，`NaN`、`Infinity` 和 `-Infinity` 将被序列化为这样的值。如果为 `False`，如果遇到这些值，将引发 `ValueError`。

*   `cls` *(默认:* `None`*)*: 用于序列化对象的自定义 `JSONEncoder` 子类。如果没有提供，则使用默认的 `JSONEncoder`。

*   `indent` *(默认:* `None`*)*: 如果提供了非负整数或字符串，则将使用它以该缩进级别美化打印 JSON 输出。如果为 `None`，则使用最紧凑的表示形式。

*   `separators` *(默认:* `None`*)*: 一个元组，指定如何分隔 JSON 输出中的项。默认为 `(',', ': ')`。对于最紧凑的表示形式，我们可以使用 `(',', ':')`。

*   `default` *(默认:* `None`*)*: 一个函数，在无法使用默认方式序列化对象时被调用。它应该返回对象的序列化版本或引发 `TypeError`。

*   `sort_keys` *(默认:* `False`*)*: 如果为 `True`，输出将按字典键排序。

以下是一些在开源项目中使用 `json.dumps()` 的示例：

```
