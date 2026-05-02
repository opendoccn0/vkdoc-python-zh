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

上面的生成器函数使用执行器的 `map` 方法将 `bound_downloader` 函数应用于顶级包列表。当我们使用 `submit` 方法在线程中运行函数时，我们需要跟踪 future 并获取它们的结果，以便从线程函数中获取返回值（或检索它们中引发的异常）。当使用 map 时，我们不需要创建 future 列表并单独跟踪它们。`map` 方法直接返回 map 操作的结果迭代器。



## 在线程中处理异常

当使用 Thread 类处理多个线程时，子线程中抛出的异常不会中断主线程的执行。它们只是被记录到标准错误流中。

```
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

在 ThreadPoolExecutor 的情况下，错误默认不会记录。

```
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

```
import concurrent.futures
def delegated_function():
    raise Exception("An error occurred")
with concurrent.futures.ThreadPoolExecutor() as executor:
    future = executor.submit(delegated_function)
    future.result()
print("Threadpool finished")
```

调用 future.result() 将导致在主线程中抛出异常，停止程序执行。

```
Traceback (most recent call last):
File "...", line 11, in 
    future.result()
File "...\Lib\concurrent\futures\_base.py", line 449, in result
    return self.__get_result()
^^^^^^^^^^^^^^^^^^^
File "...\Lib\concurrent\futures\_base.py", line 401, in __get_result
    raise self._exception
File "...\Lib\concurrent\futures\thread.py", line 58, in run
    result = self.fn(*self.args, **self.kwargs)
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
File "...", line 5, in delegated_function
    raise Exception("An error occurred")
Exception: An error occurred
```

请注意，由于上一行抛出了异常，所以在这种情况下不会执行 `print("Threadpool finished")`。可以使用 `future.exception()` 方法来获取在线程函数内部抛出的异常对象。

## 自定义线程类

我们可以通过继承 `Thread` 类并重写 `run` 方法来创建自定义线程类。当调用自定义类的子对象的 `start` 方法时，将在单独的线程控制中调用 `run` 方法。

以下是从 Spotify 的批处理作业流程管理库 Luigi 中的示例，它在其 `KeepAliveThread` 类的实现中继承了 `Thread` 类：

```
