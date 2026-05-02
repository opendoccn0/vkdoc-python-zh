# 数据库属性存储在线程局部。
self._database = None
self._local = threading.local()
super(ThreadSafeDatabaseMetadata, self).__init__(*args, **kwargs)
def _get_db(self):
return getattr(self._local, "database", self._database)
def _set_db(self, db):
if self._database is None:
self._database = db
self._local.database = db
database = property(_get_db, _set_db)
```

在多线程应用程序中使用`peewee` ORM 时，如果不使用`ThreadSafeDatabaseMetadata`在运行时切换数据库，可能会导致错误。如果多个线程并行工作，这可能导致写入错误数据库、不一致的写入（在非原子数据库操作的情况下）等错误。

`ThreadSafeDatabaseMetadata`通过将数据库属性存储在线程局部对象（self._local）中解决了这个问题。这样，数据库的动态更改只会影响进行更改的线程。其他线程将继续使用它们现有的数据库。

## threading.Timer

threading 模块中的`Timer`类是`Thread`类的子类。它在经过一定时间后执行操作。

其签名如下：

```
class threading.Timer(interval, function, args=None, kwargs=None)
```

定时器对象将在等待`interval`秒后在一个新线程中运行`function`。由于`Timer`是`Thread`的子类，其对象应该使用`start`方法类似地启动。

以下来自 Apache Airflow 的示例使用定时器对象处理操作超时：

```
