# 注册完成处理
with _global_lock:
_processing_files.remove(obj)
...
```

信号量`_job_semaphore`的计数器值初始化为允许并行运行的最多构建作业数。在`single_compile`闭包内部，当进入`with _job_semaphore`语句时调用信号量的`acquire()`方法，并且它将阻塞，直到当前正在执行的作业数小于允许的并行构建作业数。当上下文管理器退出时，`release()`方法将自动调用，增加计数器。

## 事件：信号

事件用于信号。它允许一个线程通知一个或多个线程某些操作已发生。事件维护一个内部标志，可以使用`set()`方法将其设置为 true，并使用`clear()`方法将其重置为 false。线程可以使用`wait()`方法等待标志变为 true。

以下是从`IPython`中摘取的代码片段，它使用`Event`来同步`HistorySavingThread`线程与父线程的执行：

```
