# 锁在 'with' 块外部自动释放
```

### 管理线程池

线程池对于并发执行任务非常有用。Python 的 `concurrent.futures` 模块提供了一个 `ThreadPoolExecutor`，它可以与上下文管理器一起使用：

```
from concurrent.futures import ThreadPoolExecutor
with ThreadPoolExecutor(max_workers=4) as executor:
