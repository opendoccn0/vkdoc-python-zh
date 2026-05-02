# 线程池在 'with' 块外部自动关闭
```

### SQLite 数据库连接管理

当与数据库交互时，我们需要建立连接、执行操作，然后关闭连接以释放资源。`sqlite3` 模块允许我们使用 `connect()` 函数管理数据库连接，该函数返回一个上下文管理器：

```
import sqlite3
with sqlite3.connect('my_database.db') as conn:
