# 7. 异步组件之间的同步

Asyncio 使我们能够编写协作并发系统。没有机制来确保它们在*安全性*和*活性*方面的正确性。在这个上下文中，*安全性*意味着保持“预期”状态，不偏离它。在这个上下文中，*活性*意味着“取得进展”，基本上是指程序的目标状态得到实现。

一个程序由执行的关键路径和非关键路径组成。关键路径的特点是访问共享资源。在我们的上下文中，同步意味着我们确保一个协程对共享资源的互斥访问。具有讽刺意味的是，在关键路径内对共享资源进行独占控制是 Coffman 条件之一。我们需要小心，不要在尝试修复同步问题时遇到死锁。

确保代码演示命名属性是开发者的责任。我们希望将 asyncio 中并发领域的安全性理解缩小到一个非常实际的层面：

我们的（关键）路径允许访问共享数据；允许一个协程从协程的开始直到协程的结束，独占访问共享数据。

为了确保 asyncio 程序的生命活性，我们需要确保我们不构建会导致死锁的代码。*死锁*可以理解为在时间上满足四个 Coffman 条件的同时：

*   任务声称对它们所需的资源拥有独占控制权（*互斥*条件）。

*   任务在等待额外资源的同时持有已分配给它们的资源（*等待*条件）。

*   在资源被完全使用之前，不能从持有它们的任务中强制移除资源（*不可抢占*条件）。

*   存在一个任务循环链，其中每个任务都持有下一个任务在链中请求的一个或多个资源（*循环等待*条件）。

### 注意

这些是死锁的必要但不充分条件。但是，移除它们就足以避免死锁，即确保程序的生命活性。

## 使用锁以实现共享资源的互斥访问

### 问题

你想要为协程提供对共享资源的互斥访问。

### 解决方案

利用对异步上下文管理器的了解，我们可以使用`asyncio.Lock`在上下文中独占地为一个协程访问某些资源：

```python
import asyncio
NON_ATOMIC_SUM_KEY = 'non_atomic_sum'
ATOMIC_SUM_KEY = 'atomic_sum'
DATABASE = {ATOMIC_SUM_KEY: 0, NON_ATOMIC_SUM_KEY: 0}
async def add_with_delay(key, value, delay):
    old_value = DATABASE[key]
    await asyncio.sleep(delay)
    DATABASE[key] = old_value + value
async def add_locked_with_delay(lock, key, value, delay):
    async with lock:
        old_value = DATABASE[key]
        await asyncio.sleep(delay)
        DATABASE[key] = old_value + value
async def main():
    # An asyncio lock can be used to guarantee exclusive access to a shared resource
    lock = asyncio.Lock()
    atomic_workers = [
        add_locked_with_delay(lock, ATOMIC_SUM_KEY, 1, 3),
        add_locked_with_delay(lock, ATOMIC_SUM_KEY, 1, 2),
    ]
    non_atomic_workers = [
        add_with_delay(NON_ATOMIC_SUM_KEY, 1, 3),
        add_with_delay(NON_ATOMIC_SUM_KEY, 1, 2),
    ]
    await asyncio.gather(*non_atomic_workers)
    await asyncio.gather(*atomic_workers)
    assert DATABASE.get(ATOMIC_SUM_KEY) == 2
    assert DATABASE.get(NON_ATOMIC_SUM_KEY) != 2
asyncio.run(main())
```

### 工作原理

CPython 解释器有一个全局锁，它影响解释器的进程并行性。一次只能有一个原生线程有效地操作，这意味着执行字节码。这意味着自从 asyncio 以来，Python 中有三种方式会遇到同步问题/数据竞争：

*   被非协作抢占（挂起）的线程代码

*   多进程代码

*   在访问共享内存的关键路径中使用`await asyncio.sleep(n)`将控制权交还给事件循环的 asyncio 代码

Asyncio 为协程（事件循环和`async def`关键字）、多进程（使用子进程）和线程（使用事件循环的执行器 API）提供了接口。

在 asyncio 中，`asyncio.Lock`异步上下文管理器是提供对共享资源互斥访问的正确方式。

### 注意

直接通过等待`acquire`和`release`协程方法使用锁接口被认为是过时的！threading 模块和 multiprocessing 模块提供了它们自己的锁上下文管理器版本，以确保线程和进程对共享资源的互斥访问。

asyncio 版本允许只有一个协程进入其作用域。我们比较了有锁和无锁的访问，并看到锁是如何出现以实现无数据竞争的访问。

### 注意

每次访问资源都必须在同一个锁下进行，以确保无数据竞争。如果你进入异步上下文管理器锁的作用域，它将在`__aenter__`钩子中为你调用`acquire`。这个调用会阻塞，直到所有尝试调用`acquire`的其他方都返回。为了向锁发出信号，它再次空闲，锁在`__aexit__`中调用`release`协程方法。这将确保`dequeue`中的第一个等待者得到通知。这样，在任何时候只有一个协程“在”锁的上下文中。

在我们的例子中，我们构建了两个协程函数——`add_with_delay`和`add_locked_with_delay`。它们通过相同的键访问字典值，使用`asyncio.sleep`挂起自己，并在添加传递给它们的参数的值的同时将读取的初始值写入字典。它们的行为差异基于它们在这个关键路径中的行为。`add_with_delay`不关心同步，而`add_locked_with_delay`锁定了整个关键路径。这样，只有一个协程可以在同一时间读取和写入字典。

### 注意

这里有趣的是，锁的存在表明上下文切换是无用的。我们也可以选择一个更复杂的例子——分割、获取并将值添加到两个协程中——但我们选择不这样做，因为这两个例子都证明了同样的原则。

## 使用事件进行通知

### 问题

你想要通知等待的任务，它们等待的事件已经发生。

### 解决方案

asyncio 事件旨在向多个协程发出信号，因此协程方法可以重复使用，并且会阻塞，直到事件被“设置”。我们展示了如何使用事件循环构建一个（服务）清理模式。

```python
import asyncio
import logging
import random
logging.basicConfig(level=logging.INFO)
async def busy_loop(interval, work, worker, shutdown_event):
    while not shutdown_event.is_set():
        await worker(work)
        await asyncio.sleep(interval)
    logging.info("Shutdown event was set..")
    return work
async def cleanup(mess, shutdown_event):
    await shutdown_event.wait()
    logging.info("Cleaning up the mess: %s...", mess)
    # Add cleanup logic here
async def shutdown(delay, shutdown_event):
    await asyncio.sleep(delay)
    shutdown_event.set()
async def add_mess(mess_pile, ):
    mess = random.randint(1, 10)
    logging.info("Adding the mess: %s...", mess)
    mess_pile.append(mess)
async def main():
    shutdown_event = asyncio.Event()
    shutdown_delay = 10
    work = []
    await asyncio.gather(*[
        shutdown(shutdown_delay, shutdown_event),
        cleanup(work, shutdown_event),
        busy_loop(1, work, add_mess, shutdown_event),
    ])
asyncio.run(main())
```

### 如何工作

在我们的主方法中，我们等待三个协程：

*   `shutdown(shutdown_delay, shutdown_event)`

*   `cleanup(work, shutdown_event)`

*   `busy_loop(1, work, add_mess, shutdown_event)`

关闭是一个辅助协程方法，它将我们传递的事件实例“设置”为所有协程。换句话说，它通知所有当前正在等待或通过`event.is_set`检查其状态的协程，它已经完成。由于`busy_loop`需要定期执行工作，因此等待事件信号没有意义，因此在开始调用工作之前，它通过`event.is_set`轮询它。另一方面，`cleanup`协程演示了您如何通过等待事件的`event.wait()`协程来设置事件。

## 使用条件变量进行控制流

### 问题

您想要授予对共享资源的互斥访问权限。

### 解决方案

条件变量在前一章中已介绍，但不是作为同步机制。基本上，条件变量可以最好地理解为与事件变量耦合的锁。以下示例展示了如何使用共享一个锁实例的多个条件变量构建股票观察器：

```python
import asyncio
import random

STOCK_MARKET = {
    "DAX": 100,
    "SPR": 10,
    "AMAZON": 1000,
}

INITIAL_STOCK_MARKET = STOCK_MARKET.copy()

class MarketException(BaseException):
    pass

async def stock_watcher(on_alert, stock, price, cond):
    async with cond:
        print(f"等待 {stock} 低于 {price}$")
        await cond.wait_for(lambda: STOCK_MARKET.get(stock) < price)
        await on_alert()

def random_stock():
    while True:
        yield random.choice(list(STOCK_MARKET.keys()))

async def twitter_quotes(conds, threshold):
    for stock in random_stock():
        STOCK_MARKET[stock] -= random.randint(1, 10)
        new_value = STOCK_MARKET[stock]
        print(f"{stock} 的新股票市场价值：{new_value}")
        if new_value < threshold:
            cond = conds.get(stock)
            async with cond:
                cond.notify()
        await asyncio.sleep(.1)

async def governmental_market_surveillance():
    raise MarketException()

async def main():
    lock = asyncio.Lock()
    conditions = {stock: asyncio.Condition(lock) for stock in STOCK_MARKET}
    threshold = -50
    stock_watchers = [
        stock_watcher(
            governmental_market_surveillance,
            stock,
            threshold,
            conditions.get(stock)
        ) for stock in STOCK_MARKET
    ]
    await asyncio.gather(*[twitter_quotes(conditions, threshold), *stock_watchers], return_exceptions=False)

try:
    asyncio.run(main())
except MarketException:
    print("恢复股票市场..")
    STOCK_MARKET = INITIAL_STOCK_MARKET.copy()
```

### 如何工作

该解决方案演示了我们可以如何等待动态计算的条件。我们为每种股票创建一个`stock_watcher`实例，并传递一个具有相同锁实例的条件变量。

使用相同的锁很重要，否则等待`condition.wait_for`将无限期地阻塞！条件变量的`acquire`、`release`和`locked`方法只是锁方法的直接传递。如果您不使用相同的锁，协程将不会由相同的上下文控制，因此不会同步。

`condition.wait_for`传递一个可调用对象。只要可调用对象返回一个假值，`condition.wait_for`协程就会阻塞。尽管如此，条件变量需要通过`cond.notify`来通知何时检查条件。

要调用该方法，我们需要首先通过在条件变量上使用异步上下文管理器协议来获取锁：

```python
async with cond:
    cond.notify()
```

### 注意

此检查是多余的：`if new_value < threshold:`。它可以删除，因为我们使用`cond.wait_for`而不是`cond.wait`。通过`await asyncio.sleep(.1)`调用`cond.notify`后的上下文切换是必要的，因为它给条件变量机会检查条件是否变为真。

延迟不重要，只要它大于或等于零。等于零将跳过正好一个循环迭代。

## 使用信号量限制并发资源访问

### 问题

您想要允许仅有限数量的协程在上下文中操作。

### 解决方案

在这个例子中，我们看到如何使用`asyncio.Semaphores`最多有 10 个并发工作者：

```python
import asyncio

async def run(i, semaphore):
    async with semaphore:
        print(f"{i} 正在工作..")
        return await asyncio.sleep(1)

async def main():
    semaphore = asyncio.Semaphore(10)
    await asyncio.gather(*[run(i, semaphore) for i in range(100)])

asyncio.run(main())
```

### 如何工作

*信号量*在意义上类似于锁，因为它们允许仅有限数量的协程在其上下文中操作（它们也实现为异步上下文管理器）。这样，我们可以轻松实现分页或限制并发连接等技术。

我们可以通过将信号量添加到`async with`子句来轻松限制并发连接：

```python
async with semaphore, connect as connection:
    # continue...
```

信号量有一个“等待者”队列。它们让队列填满，直到达到其上限。如果当前正在执行的一个协程完成并退出上下文范围，`__aexit__`将唤醒下一个等待者（如果有的话）。这样，我们总是有最多 10 个工作者同时操作。

### 注意

直接通过等待`acquire`和`release`协程方法使用信号量接口被认为是过时的！

## 使用有界信号量以更严格的释放启发式限制并发资源访问

### 问题

我们想要使用`asyncio.Semaphore`的替代品，具有更严格的释放启发式。

### 解决方案

*有界信号量*与信号量相同，但在其释放方法中有一个额外的检查：

```python
def release(self):
    if self._value >= self._bound_value:
        raise ValueError('BoundedSemaphore 释放次数过多')
    super().release()
```

### 注意

由于不建议直接使用`acquire`和`release`方法，这种情况极不可能发生，除非您手动篡改值。

我们看到了如何使用`asyncio.BoundedSemaphores`在示例中最多有 10 个并发工作者：

```python
import asyncio

async def run(i, semaphore):
    async with semaphore:
        print(f"{i} 正在工作..")
        return await asyncio.sleep(1)

async def main():
    semaphore = asyncio.BoundedSemaphore(10)
    await asyncio.gather(*[run(i, semaphore) for i in range(100)])

asyncio.run(main(),debug=True)
```

### 如何工作

我们展示了`asyncio.BoundedSemaphore`可以用于我们的目的作为`asyncio.Semaphore`的替代品，因为它实际上是从它继承的，并在释放方法中添加了一个检查。

## 检测可能存在竞争条件的 asyncio 代码

### 问题

鉴于关于竞争条件和 asyncio 应用程序中可能的竞争条件向量的事先说明，我们想要了解我们的应用程序中数据竞争的确切位置。

### 解决方案 #1

此解决方案提供了一个可重现的数据竞争案例——类似于本章中我们看到的一个——我们可以注释出数据竞争发生的确切位置。

```
import asyncio
import typing
async def delayed_add(delay, d: typing.Dict, key: typing.Hashable, value: float):
    last = d[key] # 这是关键路径的开始，d 是共享资源，这是一个读访问
    await asyncio.sleep(delay)
    d[key] = last + value # 这是关键路径的结束，d 是共享资源，这是一个写访问
async def main():
    d = {"value": 0}
    await asyncio.gather(delayed_add(2, d, "value", 1.0), delayed_add(1.0, d, "value", 1.0))
    print(d)
    assert d["value"] != 2
asyncio.run(main())
```

### 如何工作

这个案例属于由上下文切换（`asyncio.sleep`）引起的协程数据竞争的范畴。我们提到，我们的`delayed_add`示例是为了教育目的而设计的，而不是一个现实生活中的例子。它不现实的原因在于应用程序的关键路径。没有涉及协程的链式调用，因此我们可以很容易地看到共享资源的访问发生在哪里。

使用`asyncio.sleep`是可能存在 asyncio 竞争条件的强烈迹象。

使用`asyncio.sleep`破坏了（协程）函数体完全执行的不变量。

这意味着其他协程可能会改变第一个协程访问的资源。

换句话说，`asyncio.sleep`有可能使对共享资源的访问非独占，对应于第一个 Coffman 条件。

因此，检查所有使用`asyncio.sleep`进行上下文切换的协程函数/方法，并跟踪所有对`asyncio.ensure_future`、`asyncio.create_task`、`loop.create_task`的调用，以及与共享资源交互时使用`await`关键字的使用，是至关重要的。

### 解决方案 #2

下一个示例演示了一个涉及循环的执行器 API 和`ThreadPoolExecutor`的数据竞争案例。

```
import asyncio
import threading
import time
from concurrent.futures.thread import ThreadPoolExecutor
def add_from_thread(delay, d, key, value):
    print(f"Thread {threading.get_ident()} started...")
    old = d[key]
    print(f"Thread {threading.get_ident()} read value {old}")
    time.sleep(delay)
    print(f"Thread {threading.get_ident()} slept for {delay} seconds")
    d[key] = old + value
    print(f"Thread {threading.get_ident()} wrote {d[key]}")
async def main():
    loop = asyncio.get_running_loop()
    d = {"value": 0}
    executor = ThreadPoolExecutor(10)
    futs = [loop.run_in_executor(executor, add_from_thread, 1, d, "value", 1),
            loop.run_in_executor(executor, add_from_thread, 3, d, "value", 1)]
    await asyncio.gather(*futs)
    assert d["value"] != 2
asyncio.run(main())
```

### 如何工作

这个案例属于由执行器 API 引起的线程数据竞争的范畴。线程由非合作抢占管理。这意味着调度器（在原生线程的情况下是操作系统）决定何时挂起线程。

此外，如果我们线程内调用`time.sleep`，可能会发生抢占。检查我们是否有两个代理同时访问相同的共享资源（字典“d”）的一个简单方法是添加带有当前线程标识符和当前执行操作的`print`语句。

### 注意

`print`操作的开销可能会歪曲我们观察结果，因为它使用了全局锁定。

在这种情况下，我们可以清楚地看到线程以干预、易发生竞争的方式访问共享资源：

```
Thread 123145539575808 started...
Thread 123145539575808 read value 0
Thread 123145544830976 started...
Thread 123145544830976 read value 0
Thread 123145539575808 slept for 1
Thread 123145539575808 wrote 1
Thread 123145544830976 slept for 3
Thread 123145544830976 wrote 1
```

两个线程在其中一个线程成功读取并写入字典之前开始读取值。因此，初始值`0`被用于两个地方写入字典，而不是`1`（在成功读取顺序的情况下写入）。

在一个完全顺序的例子中，我们会假设计算的结果是`2`，而在这个例子中它是`1`。