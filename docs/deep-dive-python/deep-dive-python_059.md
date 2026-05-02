# 文件：bitcoin/contrib/linearize/linearize-hashes.py
from http.client import HTTPConnection
import json
import base64
settings = {}
class BitcoinRPC:
def __init__(self, host, port, username, password):
authpair = "%s:%s" % (username, password)
authpair = authpair.encode('utf-8')
self.authhdr = b"Basic " + base64.b64encode(authpair)
self.conn = HTTPConnection(host, port=port, timeout=30)
def execute(self, obj):
try:
self.conn.request('POST', '/', json.dumps(obj),
{ 'Authorization' : self.authhdr,
'Content-type' : 'application/json' })
except ConnectionRefusedError:
...
@staticmethod
def build_request(idx, method, params):
obj = { 'version' : '1.1',
'method' : method,
'id' : idx }
if params is None:
obj['params'] = []
else:
obj['params'] = params
return obj
@staticmethod
def response_is_error(resp_obj):
return 'error' in resp_obj and resp_obj['error'] is not None
```

`build_request` 和 `response_is_error` 这两个方法与类状态无关，但与 `BitcoinRPC` 类逻辑相关。因此，这些被定义为静态方法。

## 命名空间字典

Python 中的每个类都维护其命名空间作为字典（除了槽类）。这个字典可以通过类的 `__dict__` 属性访问。

```
from pprint import pprint
class Car:
wheels = 4  # 类变量
def __init__(self, make):
self.make = make  # 实例变量
def display_info(self):
print(f"The {self.make} car has {Car.wheels} wheels.")
pprint(Car.__dict__)
""" 输出：
mappingproxy({'__dict__': ,
'__doc__': None,
'__init__': ,
'__module__': '__main__',
'__weakref__': ,
'display_info': ,
'wheels': 4})
"""
```

类变量和方法存储在类的命名空间字典中。

命名空间字典通常用于调试期间检查类，以及将动态属性和方法分配给类。



## 属性

`property` 内置函数允许我们定义类的管理属性。属性属性在类外部的行为类似于普通属性，但我们可以定义在每次访问、赋值或删除属性属性时将运行的函数。

以下是 `property` 可调用函数的签名：

*   *class* property(*fget=None*, *fset=None*, *fdel=None*, *doc=None*)

一个属性可以与其最多四个方法相关联：

1.  *获取器*：检索属性的值

2.  *设置器*：设置属性的值

3.  *删除器*：删除属性

4.  *文档字符串*：为属性提供文档字符串

通常，属性是通过使用 `@property` 装饰器来定义的。

以下是从 `Scrapy` 中的示例展示了只读装饰器。在这种情况下，省略了设置器和删除器的定义，并使用 `@property` 装饰器来装饰获取器方法：

```
