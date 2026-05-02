# 文件：pyspider/database/mongodb/taskdb.py
def status_count(self, project):
if project not in self.projects:
self._list_project()
if project not in self.projects:
return {}
collection_name = self._collection_name(project)
...
def _count_for_status(collection, status):
total = collection.find({"status": status}).count()
return {"total": total, "_id": status} if total else None
c = self.database[collection_name]
ret = filter(
lambda x: x,
map(
lambda s: _count_for_status(c, s), [self.ACTIVE, self.SUCCESS, self.FAILED]
),
)
...
```

`map()` 函数将 `_count_for_status(c, s)` 函数应用于列表 `[self.ACTIVE, self.SUCCESS, self.FAILED]` 中的每个元素。如果某个状态的总计数为零，则该函数返回 `None`。

`filter()` 函数与 lambda 函数 `lambda x: x` 一起使用。这过滤掉了 `map()` 函数中的任何 `None` 结果，只留下 `ret` 迭代器中状态计数不为零的计数。

## 函数内省

函数内省允许我们在运行时检查函数的各种属性。内省对于调试、构建开发工具和实现动态功能很有用。

### 访问函数签名

Python 中的 inspect 模块提供了一些工具来检查活动对象，包括函数。`inspect.signature()` 函数返回一个 `Signature` 对象，其中包含有关函数参数的信息。

```
import inspect
def sample_function(x, y=2, *, z=3):
pass
sig = inspect.signature(sample_function)
print(sig)
