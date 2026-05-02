# 文件：src/calibre/srv/users.py
class UserManager:
lock = RLock()
@property
def conn(self):
with self.lock:
if self._conn is None:
self._conn = connect(self.path)
with self._conn:
c = self._conn.cursor()
...
c.close()
return self._conn
def __init__(self, path=None):
self.path = (
os.path.join(config_dir, "server-users.sqlite") if path is None else path
)
self._conn = None
def get_session_data(self, username):
with self.lock:
for (data,) in self.conn.cursor().execute(
"SELECT session_data FROM users WHERE name=?", (username,)
):
return load_json(data)
return {}
def set_session_data(self, username, data):
with self.lock:
conn = self.conn
c = conn.cursor()
data = as_json(data)
if isinstance(data, bytes):
data = data.decode("utf-8")
c.execute("UPDATE users SET session_data=? WHERE name=?", (data, username))
```

`UserManager`类使用锁（`self.lock`）来锁定数据库访问，并允许只有一个线程同时执行 DB 操作。在这种情况下需要`RLock`，因为单个方法，如`set_session_data`，需要多次获取锁。`set_session_data`最初获取锁，然后访问`conn`属性，该属性将调用`conn`方法。由于`conn`方法也需要获取锁，这可能会导致简单的`Lock`类出现死锁。



## 信号量：限制访问

当资源数量有限且多个线程尝试访问这些有限资源时，信号量非常有用。它使用一个计数器来限制多个线程对临界区的访问。与锁类似，信号量有`acquire`和`release`方法，可以用作上下文管理器。每次`acquire`调用都会将信号量的计数器减 1，当计数器达到零时，进一步的`acquire`调用将被阻塞。在用作上下文管理器的情况下，在成功（自动）`acquire`调用之后进入上下文管理器块，一旦控制退出`with`块，`release`方法将自动调用。

以下是从`numpy`中摘取的代码片段，它使用信号量来限制最大并发构建作业数：

```
