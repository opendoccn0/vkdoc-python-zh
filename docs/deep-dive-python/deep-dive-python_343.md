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

1.  *acquire()*

    此方法用于获取与条件关联的底层锁。在线程可以等待或通知条件之前，必须调用此方法。

2.  *release()*

    此方法释放底层锁。

3.  *wait(timeout=None)*

    `wait()`用于阻塞线程，直到收到通知或直到指定的超时发生。在阻塞之前，该方法会释放锁，并在通知或超时到期时重新获取锁。当线程需要在继续之前等待特定条件为真时，会使用此方法。

4.  *notify(n=1)*

    如果有线程正在等待条件，此方法将唤醒其中一个线程。如果有多个线程正在等待，该方法将随机选择一个线程进行通知。

5.  *notify_all()*

    此方法唤醒所有等待条件的线程。这是处理通知的最广泛方式，确保所有等待线程都被通知。当更改影响所有等待线程或所有线程都需要重新检查它们等待的条件时，此方法很有用。

以下来自`Horovod`深度学习训练框架的示例使用`Condition`创建了一个 Pipe 类，该类可以以线程安全的方式并发写入和读取：

```
