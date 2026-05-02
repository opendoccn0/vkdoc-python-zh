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

```
import threading
import time
