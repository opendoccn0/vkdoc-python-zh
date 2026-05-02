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

```
import threading
import time
