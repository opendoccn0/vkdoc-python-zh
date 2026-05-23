# 14. 多线程

在前一章中，我们探讨了 `itertools` 模块，并学习了如何使用强大的迭代器工具编写更干净、更内存高效的循环。

在计算机科学中，并发表示程序执行多个计算的能力。在 Python 中，`threading` 模块提供了一个框架，通过线程的概念实现并发——单个进程内的轻量级子进程。目前，Python 的线程可用于加速 I/O 阻塞的程序。这对于受 I/O 操作限制的程序很有用，例如可能需要多个网络调用来获取数据或需要读取多个文件的脚本。

线程可以通过并发运行代码的部分来加速程序，但它们带来了额外的开销（线程的创建和管理）并需要额外的注意，以避免出现竞争条件。我们将探讨使用线程时可能出现的竞争条件，并学习使用同步原语来避免它们。

## 创建线程的 Thread 类

来自 Python 文档：

- `Thread` 类表示在单独的控制线程中运行的活动。您可以通过将可调用对象传递给构造函数或通过在子类中重写 `run()` 方法来指定活动。

`threading` 模块中的 `Thread` 类可用于创建一次性线程。线程对象的 `start` 方法可用于启动线程的执行，而 `join` 方法会阻塞等待任务执行。

以下示例使用多个线程并发执行多个网络请求：

```python
import threading
import time
import requests
def perform_get(url):
    print(f"任务 {threading.current_thread().ident} 开始。")
    requests.get(url)
    print(f"任务 {threading.current_thread().ident} 完成")
if __name__ == "__main__":
    start = time.perf_counter()
    for path_ in range(1, 4):
        perform_get(f"http://example.org/{path_}")
    end = time.perf_counter()
    print(f"非线程调用时间：{end-start} \n")
    start = time.perf_counter()
    task1 = threading.Thread(target=perform_get, args=("http://example.org/1",))
    task2 = threading.Thread(target=perform_get, args=("http://example.org/2",))
    task3 = threading.Thread(target=perform_get, args=("http://example.org/3",))
    task1.start()
    task2.start()
    task3.start()
    task1.join()
    task2.join()
    task3.join()
    end = time.perf_counter()
    print(f"线程调用时间：{end-start}")

# 输出
"""
任务 12372 开始。
任务 12372 完成
任务 12372 开始。
任务 12372 完成
任务 12372 开始。
任务 12372 完成
非线程调用时间：1.4105191999988165
任务 14696 开始。
任务 13040 开始。
任务 13464 开始。
任务 14696 完成
任务 13464 完成
任务 13040 完成
线程调用时间：0.512633399994229
"""
```

可以看出，使用多个线程显著提高了程序的执行时间。

## GIL 对线程的影响

全局解释器锁（GIL）是一个互斥锁，用于保护对 Python 对象的访问，防止多个线程同时执行 Python 字节码。GIL 允许在任何给定时间只有一个线程执行。如果我们尝试在 CPU 密集型程序中使用多线程，这可能会导致性能损失。

`并发`指的是同时管理多个任务的能力。

`并行性`涉及多个任务的并发执行。这是关于同时执行两个或更多任务，利用多个处理单元（CPU 核心的问题）。

GIL 限制了并行性，但通过允许多个线程并发运行，它允许并发。

- 从 Python 3.13 开始，将提供 GIL 免费的 Python 版本。默认 Python 解释器将具有 GIL，但可以根据构建时标志将其禁用。

以下示例显示了在多个线程上运行的 CPU 密集型任务的执行时间与单线程执行时间的比较：

```python
import threading
import time
def cpu_blocked_task(number):
    print(f"任务 {threading.current_thread().ident} 开始。")
    _ = number**number
    print(f"任务 {threading.current_thread().ident} 完成")
if __name__ == "__main__":
    start = time.perf_counter()
    for number in range(10000, 10003):
        cpu_blocked_task(number=number)
    end = time.perf_counter()
    print(f"单线程调用时间：{end-start} \n")
    start = time.perf_counter()
    task1 = threading.Thread(target=cpu_blocked_task, args=(10000,))
    task2 = threading.Thread(target=cpu_blocked_task, args=(10001,))
    task3 = threading.Thread(target=cpu_blocked_task, args=(10002,))
    task1.start()
    task2.start()
    task3.start()
    task1.join()
    task2.join()
    task3.join()
    end = time.perf_counter()
    print(f"多线程调用时间：{end-start}")

# 输出：
"""
任务 16200 开始。
任务 16200 完成
任务 16200 开始。
任务 16200 完成
任务 16200 开始。
任务 16200 完成
单线程调用时间：0.0038736999995307997
任务 21916 开始。
任务 21916 完成
任务 22228 开始。
任务 22228 完成
任务 19184 开始。
任务 19184 完成
多线程调用时间：0.00466700000106357
"""
```

在上面的代码片段中，使用多个线程执行了 CPU 阻塞任务。与简单线程的性能相比，性能有所下降。这是因为管理线程的额外开销。这部分是由于切换间隔。Python 中的切换间隔指定了解释器允许 Python 线程运行多长时间，之后它将强制进行上下文切换。由于 GIL 的存在，一次只有一个线程运行，因此解释器会尝试在此间隔后切换线程。如果线程正在等待（例如，进行 I/O 操作），这种切换允许并行执行的效果。如果线程正在运行任何 CPU 密集型操作，这种上下文切换会导致性能损失。可以使用 `sys.getswitchinterval` 和 `sys.setswitchinterval` 方法检索和设置切换间隔。但是，更改切换间隔很少需要，并且如果误用可能会导致微妙的错误或性能问题。

## 守护线程

可以通过传递 `Thread` 构造函数的 `daemon` 关键字参数将线程标记为守护线程。如果没有传递参数，守护属性将从创建线程继承。

来自 Python 文档：

- 此标志的重要性在于，当只剩下守护线程时，整个 Python 程序将退出。初始值是从创建线程继承的。可以通过 `daemon` 属性或 `daemon` 构造函数参数设置此标志。

程序在所有非守护线程完成执行后退出。因此，守护线程可以突然关闭。

如果线程没有独立的生命周期，除了主线程之外，我们可以将其标记为守护线程。

以下来自 `httpie-cli` CLI 工具的示例使用守护线程确保在用户退出主线程后不会阻塞创建新的子线程：

```python
# 文件：cli/httpie/uploads.py
def observe_stdin_for_data_thread(
    env: Environment, file: IO, read_event: threading.Event
) -> None:
    ...
def worker(event: threading.Event) -> None:
    if not event.wait(timeout=READ_THRESHOLD):
        env.stderr.write(
            f"> warning: no stdin data read in {READ_THRESHOLD}s "
            f"(perhaps you want to --ignore-stdin)\n"
            f"> See: https://httpie.io/docs/cli/best-practices\n"
        )

# 将其标记为守护线程确保如果用户从主程序退出
#（例如，无论是正常退出还是使用 Ctrl-C），线程不会阻止他们。
thread = threading.Thread(target=worker, args=(read_event,), daemon=True)  # <-- (1)
thread.start()
```

该函数创建了一个等待 `stdin` 数据的线程。由于这是一个 CLI 工具，并且此线程仅支持主线程的功能，因此当主进程退出时，没有必要保持其运行。因此，此线程使用 `daemon=True` 初始化，如注释 `# <-- (1)` 中所示。

## 线程局部数据

线程共享其父进程的内存空间。这使我们能够无缝地在线程之间访问和共享变量、数据结构等。但这也带来了自己的挑战。可能存在需要隔离变量并可能需要存储特定于每个线程的数据的场景。在这种情况下，可以利用线程局部数据。

```python
import threading
import time

# 创建一个线程局部存储对象（1）
thread_local = threading.local()
def init_data(number):
    thread_local.number = number * 100
def show_data():
    print(f"Thread {threading.current_thread().name} has number {thread_local.number}")
def worker(number):
    init_data(number)
    for _ in range(3):
        time.sleep(1)
        show_data()
thread1 = threading.Thread(target=worker, name="A", kwargs={"number": 1})
thread2 = threading.Thread(target=worker, name="B", kwargs={"number": 2})
thread1.start()
thread2.start()
thread1.join()
thread2.join()
""" 输出：
Thread A has number 100
Thread B has number 200
Thread A has number 100
Thread B has number 200
Thread A has number 100
Thread B has number 200
"""
```

如（1）所示，创建了一个线程局部存储对象并分配给变量 `thread_local`。可以给这个变量分配任意属性，这些属性仅对执行分配的线程是特定的，并且与其他线程隔离。

在示例中，每个线程都在 `thread_local` 对象中存储自己的 `number` 属性，并在它们的并发执行期间访问特定于线程的值。

Pewee，一个 Python ORM，在其 `ThreadSafeDatabaseMetadata` 中利用线程局部数据以支持在多线程应用程序中运行时动态切换数据库：

```python
# 文件：peewee/playhouse/shortcuts.py
class ThreadSafeDatabaseMetadata(Metadata):
    """
    Metadata 类，允许在多线程应用程序中运行时切换数据库。使用方法：
    class Base(Model):
        class Meta:
            model_metadata_class = ThreadSafeDatabaseMetadata
    """
    def __init__(self, *args, **kwargs):
        # 数据库属性存储在线程局部。
        self._database = None
        self._local = threading.local()
        super(ThreadSafeDatabaseMetadata, self).__init__(*args, **kwargs)
    def _get_db(self):
        return getattr(self._local, "database", self._database)
    def _set_db(self, db):
        if self._database is None:
            self._database = db
        self._local.database = db
    database = property(_get_db, _set_db)
```

在多线程应用程序中使用 `peewee` ORM 时，如果不使用 `ThreadSafeDatabaseMetadata` 在运行时切换数据库，可能会导致错误。如果多个线程并行工作，这可能导致写入错误数据库、不一致的写入（在非原子数据库操作的情况下）等错误。

`ThreadSafeDatabaseMetadata` 通过将数据库属性存储在线程局部对象（`self._local`）中解决了这个问题。这样，数据库的动态更改只会影响进行更改的线程。其他线程将继续使用它们现有的数据库。

## threading.Timer

`threading` 模块中的 `Timer` 类是 `Thread` 类的子类。它在经过一定时间后执行操作。

其签名如下：

```python
class threading.Timer(interval, function, args=None, kwargs=None)
```

定时器对象将在等待 `interval` 秒后在一个新线程中运行 `function`。由于 `Timer` 是 `Thread` 的子类，其对象应该使用 `start` 方法类似地启动。

以下来自 Apache Airflow 的示例使用定时器对象处理操作超时：

```python
# 文件：airflow/utils/timeout.py
from threading import Timer
_timeout = ContextManager[None]
class TimeoutWindows(_timeout, LoggingMixin):
    """Windows 超时版本：在 `with` 块中超时其内容。"""
    def __init__(self, seconds=1, error_message="Timeout"):
        super().__init__()
        self._timer: Timer | None = None
        self.seconds = seconds
        self.error_message = error_message + ", PID: " + str(os.getpid())
    def handle_timeout(self, *args):
        """记录信息并引发 AirflowTaskTimeout。"""
        self.log.error("Process timed out, PID: %s", str(os.getpid()))
        raise AirflowTaskTimeout(self.error_message)
    def __enter__(self):
        if self._timer:
            self._timer.cancel()
        self._timer = Timer(self.seconds, self.handle_timeout) # <-- (1)
        self._timer.start()
    def __exit__(self, type_, value, traceback):
        if self._timer:
            self._timer.cancel()
        self._timer = None
if IS_WINDOWS:
    timeout: type[TimeoutWindows | TimeoutPosix] = TimeoutWindows
```

上述代码创建了一个上下文管理器，用于处理操作超时。在注释 `# <-- (1)` 中可以看到，在进入上下文管理器时，创建并启动定时器对象。如果执行在超时（`self.seconds`）后仍然在上下文管理器内部，则 `handle_timeout` 函数将被调用，导致异常。

这用于 Airflow 代码，如下所示：

```python
dagbag_import_timeout = settings.get_dagbag_import_timeout(filepath)
...
with timeout(dagbag_import_timeout, error_message=timeout_msg):
    return parse(mod_name, filepath)
```

在这里，解析操作应在 `dagbag_import_timeout` 内完成，否则将引发 `AirflowTaskTimeout` 异常。

## ThreadPoolExecutor

`ThreadPoolExecutor` 属于 `concurrent.futures` 模块，该模块在 Python 3.2 的标准库中引入。它提供了一种更简单、更高效的方式来利用线程池进行并发执行。它自动管理一个工作线程池，将线程生命周期管理的复杂性从用户那里移除。任务（要并发运行的调用函数）作为可调用对象提交给 `ThreadPoolExecutor`。提交后，返回一个 `Future` 对象，代表可调用执行的最终完成及其结果。

`ThreadPoolExecutor` 对象的关键方法：

- `submit(fn, *args, **kwargs)`: 将一个可调用函数提交给执行，并使用给定的参数和关键字参数。它返回一个 `Future` 对象。
- `map(func, *iterables, timeout=None, chunksize=1)`: 这与内置的 `map` 函数类似。它将给定的函数（`func`）并行应用于每个可迭代对象。

`ThreadPoolExecutor` 类的签名如下：

```python
class concurrent.futures.ThreadPoolExecutor(
    max_workers=None,
    thread_name_prefix='',
    initializer=None,
    initargs=()
)
```

`ThreadPoolExecutor` 使用最多 `max_workers` 个线程的线程池来异步执行调用。`max_workers` 的值应仔细选择，以免超载系统。`initializer` 参数接受一个可调用对象，该对象将在每个工作线程的开始时被调用。`initargs` 可以用来向初始化器可调用对象提供参数。

以下是一个使用 `ThreadPoolExecutor` 执行多个并发网络请求的示例：

```python
import concurrent.futures
import threading
import requests

def perform_request(url):
    with threading.Lock():
        print(f"Thread {threading.current_thread().native_id} requesting {url}")
    result = requests.get(url)
    with threading.Lock():
        print(f"Thread {threading.current_thread().ident} completed the request: {url}")
    return result

with concurrent.futures.ThreadPoolExecutor(max_workers=2) as executor:
    futures = []
    for path in range(5):
        future = executor.submit(perform_request, url=f"https://example.org/{path+1}")
        futures.append(future)

    for future in concurrent.futures.as_completed(futures):
        print(f"Got result from the `Future`: {future.result().url}")
```

输出：

```
Thread 23512 requesting https://example.org/1
Thread 19984 requesting https://example.org/2
Thread 19984 completed the request: https://example.org/2
Thread 19984 requesting https://example.org/3
Got result from the `Future`: https://example.org/2
Thread 23512 completed the request: https://example.org/1
Thread 23512 requesting https://example.org/4
Got result from the `Future`: https://example.org/1
Thread 19984 completed the request: https://example.org/3
Thread 19984 requesting https://example.org/5
Got result from the `Future`: https://example.org/3
Thread 23512 completed the request: https://example.org/4
Got result from the `Future`: https://example.org/4
Thread 19984 completed the request: https://example.org/5
Got result from the `Future`: https://example.org/5
```

我们使用了 `concurrent.futures` 模块中的 `as_completed` 函数。它接受一个 future 对象的可迭代对象作为第一个参数，并返回一个迭代器，该迭代器在 future 对象（从其提供的 future 中提供）完成时产生。

直接调用 `Future` 对象的 `result` 方法类似于调用线程的 `join` 方法。当前线程会阻塞，直到线程执行完成。

以下是从库 `ray` 中的示例，它使用 `ThreadPoolExecutor` 从远程节点获取数据并将其添加到存档中：

```python
# 文件：ray/python/ray/autoscaler/_private/cluster_dump.py
def create_archive_for_remote_nodes(
    archive: Archive, remote_nodes: Sequence[Node], parameters: GetParameters
):
    """创建一个存档，结合来自远程节点的数据。
    这将并行化从远程节点获取数据的调用。
    """
    if not archive.is_open:
        archive.open()

    with ThreadPoolExecutor(max_workers=MAX_PARALLEL_SSH_WORKERS) as executor:
        for remote_node in remote_nodes:
            executor.submit(
                create_and_add_remote_data_to_local_archive,
                archive=archive,
                remote_node=remote_node,
                parameters=parameters,
            )

    return archive
```

程序流程仅在所有提交的任务完成后才退出 `ThreadPoolExecutor` 的上下文管理器。如果我们不关心在线程中执行的函数的返回值（或它们引发的异常），我们可以忽略 future 对象，如上述示例所示。

`ThreadPoolExecutor` 还有一个 `map` 方法，其结构与内置的 `map` 函数类似。它接受一个函数和一个可迭代对象作为其参数，并返回一个迭代器。该函数将单独并行调用每个可迭代对象成员。

以下是从 `black` 中的示例，它利用执行器的 `map` 方法来加载 PyPI 上的顶级 Python 包：

```python
# 文件：black/gallery/gallery.py
def download_and_extract_top_packages(
    directory: Path,
    workers: int = 8,
    limit: slice = DEFAULT_SLICE,
) -> Generator[Path, None, None]:
    with ThreadPoolExecutor(max_workers=workers) as executor:
        bound_downloader = partial(get_package, version=None, directory=directory)
        for package in executor.map(bound_downloader, get_top_packages()[limit]):
            if package is not None:
                yield package
```

上面的生成器函数使用执行器的 `map` 方法将 `bound_downloader` 函数应用于顶级包列表。当我们使用 `submit` 方法在线程中运行函数时，我们需要跟踪 future 并获取它们的结果，以便从线程函数中获取返回值（或检索它们中引发的异常）。当使用 `map` 时，我们不需要创建 future 列表并单独跟踪它们。`map` 方法直接返回 map 操作的结果迭代器。

### 在线程中处理异常

当使用 `Thread` 类处理多个线程时，子线程中抛出的异常不会中断主线程的执行。它们只是被记录到标准错误流中。

```python
import threading

def delegated_function():
    raise Exception("An error occurred")

t = threading.Thread(target=delegated_function)
t.start()
t.join()
print("Execution completed")
```

上述代码运行时将产生以下输出。

```
Execution completed
Exception in thread Thread-1 (delegated_function):
Traceback (most recent call last):
  File "...\Lib\threading.py", line 1045, in _bootstrap_inner
    self.run()
  File "...\Lib\threading.py", line 982, in run
    self._target(*self._args, **self._kwargs)
  File "...exc.py", line 5, in delegated_function
    raise Exception("An error occurred")
Exception: An error occurred
```

尽管异常是在子线程中抛出的，但主线程的执行并未中断。

在 `ThreadPoolExecutor` 的情况下，错误默认不会记录。

```python
import concurrent.futures

def delegated_function():
    raise Exception("An error occurred")

with concurrent.futures.ThreadPoolExecutor() as executor:
    executor.submit(delegated_function)

print("Threadpool finished")
```

这将给出以下输出：

```
Threadpool finished
```

一旦任务提交给执行器，返回的 future 对象将允许我们获取任务的结果以及它们中发生的异常。

```python
import concurrent.futures

def delegated_function():
    raise Exception("An error occurred")

with concurrent.futures.ThreadPoolExecutor() as executor:
    future = executor.submit(delegated_function)
    future.result()

print("Threadpool finished")
```

调用 `future.result()` 将导致在主线程中抛出异常，停止程序执行。

```
Traceback (most recent call last):
  File "...", line 11, in <module>
    future.result()
  File "...\Lib\concurrent\futures\_base.py", line 449, in result
    return self.__get_result()
           ^^^^^^^^^^^^^^^^^^
  File "...\Lib\concurrent\futures\_base.py", line 401, in __get_result
    raise self._exception
  File "...\Lib\concurrent\futures\thread.py", line 58, in run
    result = self.fn(*self.args, **self.kwargs)
             ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "...", line 5, in delegated_function
    raise Exception("An error occurred")
Exception: An error occurred
```

请注意，由于上一行抛出了异常，所以在这种情况下不会执行 `print("Threadpool finished")`。可以使用 `future.exception()` 方法来获取在线程函数内部抛出的异常对象。

## 自定义线程类

我们可以通过继承 `Thread` 类并重写 `run` 方法来创建自定义线程类。当调用自定义类的子对象的 `start` 方法时，将在单独的线程控制中调用 `run` 方法。

以下是从 Spotify 的批处理作业流程管理库 Luigi 中的示例，它在其 `KeepAliveThread` 类的实现中继承了 `Thread` 类：

```python
# File: luigi/worker.py
class KeepAliveThread(threading.Thread):
    """
    定期告诉调度器工作进程仍然存活。
    """
    def __init__(self, scheduler, worker_id, ping_interval, rpc_message_callback):
        super(KeepAliveThread, self).__init__()
        self._should_stop = threading.Event()
        self._scheduler = scheduler
        self._worker_id = worker_id
        self._ping_interval = ping_interval
        self._rpc_message_callback = rpc_message_callback
    def stop(self):
        self._should_stop.set()
    def run(self):
        while True:
            self._should_stop.wait(self._ping_interval)
            if self._should_stop.is_set():
                logger.info("Worker %s was stopped. Shutting down Keep-Alive thread" % self._worker_id)
                break
            with fork_lock:
                response = None
                try:
                    response = self._scheduler.ping(worker=self._worker_id)
                except BaseException:  # httplib.BadStatusLine:
                    logger.warning('Failed pinging scheduler')
                # handle rpc messages
                if response:
                    for message in response["rpc_messages"]:
                        self._rpc_message_callback(message)
    def rpc_message_callback(fn):
        fn.is_rpc_message_callback = True
        return fn
class Worker:
    """
    工作对象与调度器通信。
    简单类，与调度器通信并：
    * 告诉调度器它需要做什么 + 其依赖项
    * 请求要执行的任务（循环拉取并运行）
    """
    def __init__(self, scheduler=None, worker_id=None, worker_processes=1, assistant=False, **kwargs):
        if scheduler is None:
            scheduler = Scheduler()
        ...
    def __enter__(self):
        """
        启动 KeepAliveThread。
        """
        self._keep_alive_thread = KeepAliveThread(self._scheduler, self._id,
        self._config.ping_interval,
        self._handle_rpc_message)
        self._keep_alive_thread.daemon = True
        self._keep_alive_thread.start()
        return self
    def __exit__(self, type, value, traceback):
        """
        停止 KeepAliveThread 并终止仍在运行的任务。
        """
        self._keep_alive_thread.stop()
        self._keep_alive_thread.join()
        for task in self._running_tasks.values():
            if task.is_alive():
                task.terminate()
        self._task_result_queue.close()
        return False  # 不要抑制异常
```

自定义的 `KeepAliveThread` 类用于定期向调度器发送 ping 消息，告知调度器工作进程仍然存活。它扩展了 `threading.Thread` 类并重写了 `run` 方法来定义线程的行为。

`KeepAliveThread` 类的 `run` 方法在循环中执行。它等待指定的 `ping_interval`，然后使用调度器对象的 `ping` 方法向调度器发送 ping 消息。如果收到响应，该方法将遍历响应中的 RPC 消息，并对每个消息调用 `rpc_message_callback` 函数。

`Worker` 类在其 `__enter__` 方法中使用 `KeepAliveThread` 类来启动保持活动线程。它使用必要的参数创建 `KeepAliveThread` 实例并启动线程。`__exit__` 方法用于停止保持活动线程并终止任何仍在运行的任务。

## 线程安全

线程安全是指算法或程序在多个线程同时执行时能够正确工作的属性。我们必须记住，线程没有独立的内存，当多个线程试图操作共享的可变数据时，可能会出现错误。如前所述，为了存储特定于单个线程的数据，我们可以使用线程局部存储。但是，如果需要跨线程共享可变数据，我们可能需要使用线程安全的数据结构（如 `queue.Queue`）或同步原语来强制执行线程安全。

### 竞态条件

竞态条件发生在程序的结果依赖于不可控事件（如线程执行顺序）的序列或时间时。如果有两个线程同时读取和写入一个共享变量而没有适当的同步，它们可能会相互干扰，导致结果和行为不正确。

以下示例显示了一段线程不安全的代码，它可能会产生意外的结果：

```python
import threading
import time

# 账户余额
balance = 2000
def withdraw(amount):
global balance
if balance >= amount:
new_balance = balance - amount
time.sleep(0.1)  # 模拟任何 I/O 操作。例如：数据库读取、网络调用等。
balance = new_balance
else:
raise Exception("余额不足")
thread1 = threading.Thread(target=withdraw, args=(500,))
thread2 = threading.Thread(target=withdraw, args=(700,))
thread1.start()
thread2.start()
thread1.join()
thread2.join()
print(f"最终账户余额：{balance}")
```

当多次运行脚本时，该脚本的输出在 1500 和 1300 之间交替，而不是期望的 800。这是由于线程在访问和修改共享数据（在这种情况下，`balance`变量）时同步不当而导致的竞态条件的示例。

在代码片段中，`thread1`和`thread2`几乎同时尝试从同一个账户余额中取款。关键问题是，在`balance`的检查和更新周围没有锁定机制。两个线程都基于它们进入`withdraw`函数时读取的全局状态进行操作，而这个状态在睡眠延迟之后可能不再有效。假设`thread1`读取余额为 2000，然后在计算`new_balance`为 1500 之后被抢占（暂时暂停），但在更新全局余额之前。在这个暂停期间，`thread2`运行，读取余额仍然为 2000，并继续扣除 700，将余额设置为 1300。当`thread1`恢复时，它将余额设置为之前计算的`new_balance` 1500，而不知道`thread2`已经将余额修改为 1300。因此，对余额的最后写入（由`thread1`执行）将其设置为 1500，覆盖了`thread2`的更新。值在 1500 和 1300 之间交替，这取决于哪个线程最后完成其执行。

在接下来的章节中，我们将探讨各种同步原语，这些原语将帮助我们强制执行线程安全并协调线程。

## 锁：互斥

锁可以用于对资源的独占访问。一旦一个线程获取了锁，其他线程就无法获取它（并继续执行），除非锁被释放。

### 锁

我们可以使用锁来包装应该原子执行的语句或语句组。

以下是一个使用锁来强制上述有问题的脚本线程安全的示例代码片段：

```python
import threading
import time

# 账户余额
balance = 2000

# 用于同步线程的锁
lock = threading.Lock()
def withdraw(amount):
global balance
lock.acquire()  # (1) 获取锁
if balance >= amount:
new_balance = balance - amount
time.sleep(0.1)  # 模拟 I/O 操作
balance = new_balance
else:
raise Exception("余额不足")
lock.release()
thread1 = threading.Thread(target=withdraw, args=(500,))
thread2 = threading.Thread(target=withdraw, args=(700,))
thread1.start()
thread2.start()
thread1.join()
thread2.join()
print(f"最终账户余额：{balance}")

# 输出：最终账户余额：800
```

在脚本中，如注释`#(1)`所示，我们在进入代码的关键部分之前获取了锁。现在对`balance`变量的读取和修改操作将并发运行，并且只有一个线程将在锁的`acquire`和`release`方法调用之间执行这个关键部分。我们不需要单独调用`acquire`和`release`方法，而是可以使用锁变量作为上下文管理器，将代码的关键部分放在`with`语句中。

以下来自`cachecontrol`库的示例使用`threading.Lock`来使`DictCache`的写操作线程安全：

```python
# 文件：cachecontrol/cache.py
from threading import Lock
class DictCache(BaseCache):
def __init__(self, init_dict: MutableMapping[str, bytes] | None = None) -> None:
self.lock = Lock()
self.data = init_dict or {}
def get(self, key: str) -> bytes | None:
return self.data.get(key, None)
def set(
self, key: str, value: bytes, expires: int | datetime | None = None
) -> None:
with self.lock:
self.data.update({key: value})
def delete(self, key: str) -> None:
with self.lock:
if key in self.data:
self.data.pop(key)
```

`DictCache`将其缓存数据存储在其`data`属性中，该属性是一个字典。默认情况下，字典操作不是线程安全的。如果没有使用锁由并发线程进行修改，可能会导致数据不一致。在这里，通过使用锁对象（`self.lock`）来修改操作（`set`和`delete`方法），可以缓解这个问题。

### 死锁

如果由于代码中的错误或疏忽没有正确释放锁，可能会导致死锁，其他线程将无限期地等待锁被释放。死锁的原因包括：

*嵌套锁获取*：
如果线程尝试获取它已经持有的锁，则可能会发生死锁。在常规锁中，在同一个线程中多次尝试获取相同的锁会导致线程阻塞自己，这种情况需要外部干预才能解决。

*多次锁获取*：
当使用多个锁并且线程以不一致的顺序获取它们时，死锁尤其可能发生。如果两个线程各自持有一个锁并等待另一个锁，则两个线程都无法继续执行，从而导致死锁。

### RLock

`RLock` 是一个可重入锁。它不会在持有线程再次请求锁时阻塞。换句话说，`RLock`允许一个线程在释放锁之前多次获取锁。这在递归函数或线程需要重新进入它已经锁定过的资源的情况下很有用。

Calibre 电子书管理器在其`UserManager`类中使用`RLock`：

```python
# 文件：src/calibre/srv/users.py
class UserManager:
lock = RLock()
@property
def conn(self):
with self.lock:
if self._conn is None:
self._conn = connect(self.path)
with self._conn:
c = self._conn.cursor()
...
c.close()
return self._conn
def __init__(self, path=None):
self.path = (
os.path.join(config_dir, "server-users.sqlite") if path is None else path
)
self._conn = None
def get_session_data(self, username):
with self.lock:
for (data,) in self.conn.cursor().execute(
"SELECT session_data FROM users WHERE name=?", (username,)
):
return load_json(data)
return {}
def set_session_data(self, username, data):
with self.lock:
conn = self.conn
c = conn.cursor()
data = as_json(data)
if isinstance(data, bytes):
data = data.decode("utf-8")
c.execute("UPDATE users SET session_data=? WHERE name=?", (data, username))
```

`UserManager`类使用锁（`self.lock`）来锁定数据库访问，并允许只有一个线程同时执行 DB 操作。在这种情况下需要`RLock`，因为单个方法，如`set_session_data`，需要多次获取锁。`set_session_data`最初获取锁，然后访问`conn`属性，该属性将调用`conn`方法。由于`conn`方法也需要获取锁，这可能会导致简单的`Lock`类出现死锁。

## 信号量：限制访问

当资源数量有限且多个线程尝试访问这些有限资源时，信号量非常有用。它使用一个计数器来限制多个线程对临界区的访问。与锁类似，信号量有`acquire`和`release`方法，可以用作上下文管理器。每次`acquire`调用都会将信号量的计数器减 1，当计数器达到零时，进一步的`acquire`调用将被阻塞。在用作上下文管理器的情况下，在成功（自动）`acquire`调用之后进入上下文管理器块，一旦控制退出`with`块，`release`方法将自动调用。

以下是从`numpy`中摘取的代码片段，它使用信号量来限制最大并发构建作业数：

```python
# 文件：numpy/distutils/ccompiler.py
def CCompiler_compile(self, sources, output_dir=None, macros=None,
                      include_dirs=None, debug=0, extra_preargs=None,
                      extra_postargs=None, depends=None):
    """
    编译一个或多个源文件。
    """
    global _job_semaphore
    jobs = get_num_build_jobs()

    # 设置信号量以防止在扩展级别并行化时超过编译作业数（python >= 3.5）
    with _global_lock:
        if _job_semaphore is None:
            _job_semaphore = threading.Semaphore(jobs)
    ...
    def single_compile(args):
        obj, (src, ext) = args
        ...
        try:
            # 从我们的#job 信号量中检索槽位并构建
            with _job_semaphore:
                self._compile(obj, src, ext, cc_args, extra_postargs, pp_opts)
        finally:
            # 注册完成处理
            with _global_lock:
                _processing_files.remove(obj)
    ...
```

信号量`_job_semaphore`的计数器值初始化为允许并行运行的最多构建作业数。在`single_compile`闭包内部，当进入`with _job_semaphore`语句时调用信号量的`acquire()`方法，并且它将阻塞，直到当前正在执行的作业数小于允许的并行构建作业数。当上下文管理器退出时，`release()`方法将自动调用，增加计数器。

## 事件：信号

事件用于信号。它允许一个线程通知一个或多个线程某些操作已发生。事件维护一个内部标志，可以使用`set()`方法将其设置为 true，并使用`clear()`方法将其重置为 false。线程可以使用`wait()`方法等待标志变为 true。

以下是从`IPython`中摘取的代码片段，它使用`Event`来同步`HistorySavingThread`线程与父线程的执行：

```python
# 文件：IPython/core/history.py
class HistoryManager(HistoryAccessor):
    """一个类，用于将所有与历史相关的功能组织在一个地方。"""
    save_thread = Instance("IPython.core.history.HistorySavingThread", allow_none=True)
    ...
    def __init__(self, shell=None, config=None, **traits):
        """Create a new history manager associated with a shell instance."""
        ...
        self.save_flag = threading.Event()  # (1)
        self.db_input_cache_lock = threading.Lock()
        ...
        if self.enabled and self.hist_file != ":memory:":
            self.save_thread = HistorySavingThread(self)
            self.save_thread.start()

    def store_output(self, line_num):
        """如果启用了数据库输出日志记录，则将指示提示号的所有输出保存到数据库。它在代码执行后由 run_cell 调用。
        参数
            line_num : int
                从该行号开始保存输出
        """
        if (not self.db_log_output) or (line_num not in self.output_hist_reprs):
            return
        output = self.output_hist_reprs[line_num]
        with self.db_output_cache_lock:
            self.db_output_cache.append((line_num, output))
            if self.db_cache_size <= 1: # (2)
                self.save_flag.set()

class HistorySavingThread(threading.Thread):
    """这个线程负责将历史写入数据库，以便在写入过程中不会阻塞 UI。
    它等待 HistoryManager 的 save_flag 被设置，然后写入历史缓存。主线程负责在缓存大小达到定义的阈值时设置标志。”
    daemon = True
    stop_now = False
    enabled = True

    def __init__(self, history_manager):
        super(HistorySavingThread, self).__init__(name="IPythonHistorySavingThread")
        self.history_manager = history_manager

    @only_when_enabled
    def run(self):
        atexit.register(self.stop)

        # 我们需要为每个线程创建一个单独的数据库连接：
        try:
            self.db = sqlite3.connect(
                str(self.history_manager.hist_file),
                **self.history_manager.connection_options,
            )
            while True:
                self.history_manager.save_flag.wait() # (3)
                if self.stop_now:
                    self.db.close()
                    return
                self.history_manager.save_flag.clear() # (4)
                self.history_manager.writeout_cache(self.db)
        except Exception as e:
            print(
                (
                    "The history saving thread hit an unexpected error (%s)."
                    "History will not be written to the database."
                )
                % repr(e)
            )
        finally:
            atexit.unregister(self.stop)

    def stop(self):
        """可以从主线程中调用此方法来安全地停止此线程。”
        self.stop_now = True
        self.history_manager.save_flag.set()
        self.join()
```

在`HistoryManager`类中，创建了一个`Event`实例并将其分配给`save_flag`属性（注释`# (1)`）。在`HistoryManager`类的`store_output`方法中，使用`set()`方法设置`save_flag`（注释`# (2)`）。

在`HistorySavingThread`类中，线程使用`wait()`方法等待`save_flag`被设置（注释`# (3)`）。由于`HistoryManager`类在初始化时启动`HistorySavingThread`，因此线程将阻塞，等待此标志被设置。当`save_flag`被设置（当`db_cache_size`变得理想低时）时，线程将写入历史缓存，然后使用`clear()`方法清除`save_flag`（注释`# (4)`）。这个过程在循环中发生，线程等待写入下一组历史日志。

`Event`类允许父/主线程向`HistorySavingThread`线程发出信号，执行特定操作，在这种情况下是写入历史缓存。

## 条件：条件等待

条件对象建立在`Lock`或`RLock`对象之上，并支持额外的方法，允许线程等待某些条件满足，并通知其他线程这些条件已改变。

条件对象始终与一个锁相关联。`Condition`构造函数中使用的`lock`参数接受一个`Lock`或`RLock`对象。如果省略此参数，将创建一个新的`RLock`对象并用作底层锁。`Condition`通常用于生产者-消费者场景。

与`Condition`相关的方法有：

1.  `acquire()`
    此方法用于获取与条件关联的底层锁。在线程可以等待或通知条件之前，必须调用此方法。

2.  `release()`
    此方法释放底层锁。

3.  `wait(timeout=None)`
    `wait()`用于阻塞线程，直到收到通知或直到指定的超时发生。在阻塞之前，该方法会释放锁，并在通知或超时到期时重新获取锁。当线程需要在继续之前等待特定条件为真时，会使用此方法。

4.  `notify(n=1)`
    如果有线程正在等待条件，此方法将唤醒其中一个线程。如果有多个线程正在等待，该方法将随机选择一个线程进行通知。

5.  `notify_all()`
    此方法唤醒所有等待条件的线程。这是处理通知的最广泛方式，确保所有等待线程都被通知。当更改影响所有等待线程或所有线程都需要重新检查它们等待的条件时，此方法很有用。

以下来自`Horovod`深度学习训练框架的示例使用`Condition`创建了一个 Pipe 类，该类可以以线程安全的方式并发写入和读取：

```python
# 文件：horovod/runner/util/streams.py
import threading

class Pipe:
    """
    一个可以并发写入和读取的管道。
    适用于字符串和字节。仅缓冲最后写入的字符串/字节。
    """
    def __init__(self):
        self._buf = None
        self._offs = None
        self._wait_cond = threading.Condition()  # (1)
        self._closed = False

    def write(self, buf):
        self._wait_cond.acquire()  # (2)
        try:
            while self._buf is not None and not self._closed:
                self._wait_cond.wait()  # (3)
            if self._closed:
                raise RuntimeError("Pipe is closed")
            self._buf = buf
            self._offs = 0
        finally:
            self._wait_cond.notify_all()  # (4)
            self._wait_cond.release()

    def read(self, length=-1):
        self._wait_cond.acquire()
        try:
            while self._buf is None and not self._closed:
                self._wait_cond.wait()
            if self._buf is None:
                return None
            if 0 < length < len(self._buf) - self._offs:
                end = self._offs + length
                buf = self._buf[self._offs : end]
                self._offs = end
            else:
                buf = self._buf[self._offs :]
                self._buf = None
            return buf
        finally:
            self._wait_cond.notify_all()
            self._wait_cond.release()
    ...
```

在`Pipe`构造函数中，创建了一个`Condition`对象并将其分配给`_wait_cond`属性。在`write`方法中，如注释`# (2)`所示，获取了锁。然后线程等待直到缓冲区为空（`self._buf is None`），然后才将新数据写入缓冲区。`self._wait_cond.wait()`释放锁并阻塞线程，直到由同一条件变量的`notify()`或`notify_all()`调用唤醒。一旦唤醒，它重新获取锁并继续。数据写入缓冲区后，注释`# (4)`中的`notify_all()`调用唤醒所有等待此条件的线程。请注意，这不会释放锁；被唤醒的线程将在锁释放之前不会运行。

在`read`方法中，线程等待直到缓冲区不为空（`self._buf is not None`），然后从缓冲区读取数据。这确保了`write`和`read`操作不会相互干扰，即使它们从不同的线程调用。

## 结论

多线程可以帮助我们加快 I/O 密集型任务的执行速度。在未来的 Python 版本中，这将发生变化，届时将出现无 GIL 的 Python。在这种情况下，多线程将能够加快 CPU 密集型和 I/O 密集型任务的执行速度。

多线程有其自身的挑战。线程程序中错误的一个主要来源是共享可变数据。如果多个线程在不适当的同步下同时修改可变数据，可能会导致竞态条件和数据不一致。不应盲目信任外部库代码是线程安全的，因为并非所有外部库都设计为线程安全。在使用多线程环境时，应格外小心以确认它们是否安全使用。

在接下来的章节中，我们将探讨 Python 中的其他并发框架，包括多进程和 asyncio，并讨论根据应用程序和环境选择其中之一。