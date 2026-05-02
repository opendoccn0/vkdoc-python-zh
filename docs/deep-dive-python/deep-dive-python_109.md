# 文件：src/requests/auth.py
class HTTPBasicAuth(AuthBase):
"""将 HTTP 基本身份验证附加到给定的 Request 对象。"""
def __init__(self, username, password):
self.username = username
self.password = password
def __eq__(self, other):
return all(
[
self.username == getattr(other, "username", None),
self.password == getattr(other, "password", None),
]
)
def __ne__(self, other):
return not self == other
```

在这里，`__eq__` dunder 被定义为逐个比较类属性（用户名和密码），只有当这两个对象中的这些字符串完全相同才返回 True。

`__lt__` *示例来自* `ludwig`：

```
