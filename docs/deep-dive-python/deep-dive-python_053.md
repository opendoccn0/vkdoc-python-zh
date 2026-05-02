# 文件：redash/models/users.py
from functools import reduce
class PermissionsCheckMixin(object):
def has_permission(self, permission):
return self.has_permissions((permission,))
def has_permissions(self, permissions):
has_permissions = reduce(
lambda a, b: a and b,
[permission in self.permissions for permission in permissions],
True,
)
return has_permissions
```

要传递给`reduce`的可迭代对象是通过使用列表推导式创建的，生成一个布尔值列表。每个布尔值指示特定权限是否包含在`self.permissions`中。

`reduce`应用一个 lambda 函数（`lambda a, b: a and b`），在每个元素对之间执行逻辑与操作。这确保了最终结果仅在列表中的所有项目都是`True`时为`True`。使用`initializer`值`True`来启动缩减过程。这是因为如果`permissions`为空，缩减的结果在逻辑上应该是`True`（即，不需要权限意味着不需要检查权限）。

### singledispatch

`singledispatch`装饰器允许我们在 Python 中实现函数重载。它允许我们定义根据接收到的第一个参数的类型而表现不同的函数。

当一个函数被`@singledispatch`装饰时，它被转换为一个通用函数。这个基本函数处理默认情况。然后我们可以通过使用通用函数的`register()`方法添加其他情况，将其他类型与其他函数关联起来。

以下来自`OpenMetaData`的片段使用`singledispatch`来为不同类型的数据库连接初始化 SSL：

```
