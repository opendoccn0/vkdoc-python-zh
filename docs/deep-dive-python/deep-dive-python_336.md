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

如果由于代码中的错误或疏忽没有正确释放锁，可能会导致死锁，其他线程将无限期地等待锁被释放。死锁的原因包括

*嵌套锁获取*：

如果线程尝试获取它已经持有的锁，则可能会发生死锁。在常规锁中，在同一个线程中多次尝试获取相同的锁会导致线程阻塞自己，这种情况需要外部干预才能解决。

*多次锁获取*：

当使用多个锁并且线程以不一致的顺序获取它们时，死锁尤其可能发生。如果两个线程各自持有一个锁并等待另一个锁，则两个线程都无法继续执行，从而导致死锁。

### RLock

RLock 是一个可重入锁。它不会在持有线程再次请求锁时阻塞。换句话说，`RLock`允许一个线程在释放锁之前多次获取锁。这在递归函数或线程需要重新进入它已经锁定过的资源的情况下很有用。

Calibre 电子书管理器在其`UserManager`类中使用`RLock`：

```
