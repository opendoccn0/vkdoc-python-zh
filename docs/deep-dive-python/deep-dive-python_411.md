# 文件在 'with' 块外部自动关闭
```

### 线程安全的锁

在多线程程序中，锁有助于防止多个线程访问共享资源时的竞态条件。Python 的 `threading` 模块提供了一个具有上下文管理器接口的 `Lock` 类：

```
import threading
lock = threading.Lock()
with lock:
