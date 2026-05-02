# 文件：airflow/utils/timeout.py
from threading import Timer
_timeout = ContextManager[None]
class TimeoutWindows(_timeout, LoggingMixin):
"""Windows 超时版本：在`with`块中超时其内容。"""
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

上述代码创建了一个上下文管理器，用于处理操作超时。在注释`#` *<--* `(1)`中可以看到，在进入上下文管理器时，创建并启动定时器对象。如果执行在超时（`self.seconds`）后仍然在上下文管理器内部，则`handle_timeout`函数将被调用，导致异常。

这用于 Airflow 代码，如下所示：

```
dagbag_import_timeout = settings.get_dagbag_import_timeout(filepath)
...
with timeout(dagbag_import_timeout, error_message=timeout_msg):
return parse(mod_name, filepath)
```

在这里，解析操作应在 dagbag_import_timeout 内完成，否则将引发`AirflowTaskTimeout`异常。



## ThreadPoolExecutor

ThreadPoolExecutor 属于 `concurrent.futures` 模块，该模块在 Python 3.2 的标准库中引入。它提供了一种更简单、更高效的方式来利用线程池进行并发执行。它自动管理一个工作线程池，将线程生命周期管理的复杂性从用户那里移除。任务（要并发运行的调用函数）作为可调用对象提交给 ThreadPoolExecutor。提交后，返回一个 `Future` 对象，代表可调用执行的最终完成及其结果。

*ThreadPoolExecutor 对象的关键方法*：

*   `submit(fn, *args, **kwargs)`: 将一个可调用函数提交给执行，并使用给定的参数和关键字参数。它返回一个 `Future` 对象。

*   `map(func, *iterables, timeout=None, chunksize=1)`: 这与内置的 `map` 函数类似。它将给定的函数（`func`）并行应用于每个可迭代对象。

ThreadPoolExecutor 类的签名如下：

```
class concurrent.futures.ThreadPoolExecutor(
max_workers=None,
thread_name_prefix='',
initializer=None,
initargs=()
)
```

ThreadPoolExecutor 使用最多 *max_workers* 个线程的线程池来异步执行调用。`max_workers` 的值应仔细选择，以免超载系统。`initializer` 参数接受一个可调用对象，该对象将在每个工作线程的开始时被调用。`initargs` 可以用来向初始化器可调用对象提供参数。

以下是一个使用 ThreadPoolExecutor 执行多个并发网络请求的示例：

```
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

我们使用了 concurrent.futures 模块中的 `as_completed` 函数。它接受一个 future 对象的可迭代对象作为第一个参数，并返回一个迭代器，该迭代器在 future 对象（从其提供的 future 中提供）完成时产生。

直接调用 `Future` 对象的 `result` 方法类似于调用线程的 `join` 方法。当前线程会阻塞，直到线程执行完成。

以下是从库 `ray` 中的示例，它使用 ThreadPoolExecutor 从远程节点获取数据并将其添加到存档中：

```
