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

**并发**指的是同时管理多个任务的能力。

**并行性**涉及多个任务的并发执行。这是关于同时执行两个或更多任务，利用多个处理单元（CPU 核心的问题）。

GIL 限制了并行性，但通过允许多个线程并发运行，它允许并发。

*   从 Python 3.13 开始，将提供 GIL 免费的 Python 版本。默认 Python 解释器将具有 GIL，但可以根据构建时标志将其禁用。

以下示例显示了在多个线程上运行的 CPU 密集型任务的执行时间与单线程执行时间的比较：

```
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
