# 文件：Lib/idlelib/debugger_r.py
class FrameProxy:
def __init__(self, conn, fid):
self._conn = conn
self._fid = fid
self._oid = "idb_adapter"
self._dictcache = {}
def __getattr__(self, name):
if name[:1] == "_":
raise AttributeError(name)
if name == "f_code":
return self._get_f_code()
if name == "f_globals":
return self._get_f_globals()
if name == "f_locals":
return self._get_f_locals()
return self._conn.remotecall(self._oid, "frame_attr",
(self._fid, name), {})
```

在这里，`__getattr__` 方法用于动态返回请求的属性值。这些属性不是预先设置在对象上的，而是在运行时计算的。因此，使用 `__getattr__` 来扩展在类默认访问机制中找不到所需属性时的属性解析机制。

## `__setattr__`: 设置属性

`__setattr__` 方法允许对属性赋值进行自定义。它在每次尝试属性赋值时被调用。

以下来自 *openpilot* 的片段使用双下划线来实现属性赋值的检查：

```
