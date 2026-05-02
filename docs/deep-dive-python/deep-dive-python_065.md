# (cause it's most probably calculated for previous value)
if self.has_header("Content-length"):
self.remove_header("Content-length")
@data.deleter
def data(self):
self.data = None
```

类 `Request` 有两个属性属性：`full_url` 和 `data`。在这里，使用属性方法在访问、设置或删除这些属性时执行相关的操作。对于数据属性，其值存储在 `_data` 属性中，每次修改时，`Content-length` HTTP 头也会被清除。

当在操作属性属性时需要支持动态操作（例如基于类的最新状态的验证或计算）时，会使用属性。这些也用于向后兼容的原因，当我们需要给普通属性方法-like 属性时。

## 私有属性和名称修改

与其它流行的面向对象语言不同，Python 对象没有私有属性，这些属性只能在被类的方法内部访问。每个对象属性都可以从类外部访问。打算内部使用的属性前面加上一个下划线 (_ )，这是开发者的责任来遵守这个约定。许多静态分析工具和 IDE 也警告开发者不要使用这些属性（前面加一个下划线）。我们之前讨论的 `property` 示例片段展示了同样的情况：

```
