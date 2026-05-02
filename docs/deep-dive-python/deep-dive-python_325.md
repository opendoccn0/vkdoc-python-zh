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

如（1）所示，创建了一个线程局部存储对象并分配给变量`thread_local`。可以给这个变量分配任意属性，这些属性仅对执行分配的线程是特定的，并且与其他线程隔离。

在示例中，每个线程都在`thread_local`对象中存储自己的`number`属性，并在它们的并发执行期间访问特定于线程的值。

Pewee，一个 Python ORM，在其`ThreadSafeDatabaseMetadata`中利用线程局部数据以支持在多线程应用程序中运行时动态切换数据库：

```
