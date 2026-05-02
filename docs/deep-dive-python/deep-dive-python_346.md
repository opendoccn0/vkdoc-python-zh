# 创建多个进程来增加计数器
processes = [Process(target=increment, args=(counter,)) for _ in range(5)]
for p in processes: p.start()
for p in processes: p.join()
print("最终计数器值：", counter.value)
```

在这个例子中，五个进程各自增加一个共享计数器。`Value`附带的锁确保更新不会同时发生，这会导致结果不正确。如果没有锁，由于竞争条件，进程可能会覆盖彼此的更新。

#### **示例**：使用 **Array** 来共享数字列表

```
from multiprocessing import Array, Process
