# (cause it's most probably calculated for previous value)
if self.has_header("Content-length"):
self.remove_header("Content-length")
...
```

在这里，`_data` 属性打算是私有的，并且不是设计来直接修改的。对这个属性的访问和修改是通过使用 `data` 属性属性代理的。

这个约定在 CPython 文档中有说明：

*   “私有”实例变量，除了在对象内部之外不能访问，在 Python 中不存在。然而，大多数 Python 代码遵循一个约定：以下划线（例如，_spam）开头命名的名称应该被视为 API 的非公共部分（无论是函数、方法还是数据成员）。它应该被视为实现细节，并且不受通知即可更改。



### 名称混淆

名称混淆是一种技术，用于保护类私有属性免受意外覆盖或访问。名称混淆应用于以两个下划线字符开头且不以超过一个下划线结尾的标识符。Python 解释器会自动将这些标识符的名称更改为在标识符开头添加`_ClassName`。

*来自 Python 文档*：

*   由于类私有成员有有效的用例（即避免与子类定义的名称冲突），因此对这种称为名称混淆的机制有限支持。任何形式为`__spam`（至少两个前导下划线，最多一个尾随下划线）的标识符在文本上被替换为`_classname__spam`，其中`classname`是当前类名，前导下划线被删除。这种混淆不考虑标识符的语法位置，只要它发生在类的定义中即可。

以下示例使用具有名称混淆的私有属性和私有方法说明了名称混淆：

```
class MyClass:
    def __init__(self):
        self.__private_attr = "我是私有的"
    def __private_method(self):
        return "这是一个私有方法"
    def access_private_method(self):
        return self.__private_method()
obj = MyClass()
```

当尝试直接访问私有属性和方法时，会引发 AttributeError，就像类中不存在这样的名称一样。

```
print(obj.__private_attr)  # 这将引发 AttributeError
print(obj.__private_method())  # 这也将引发 AttributeError
```

然而，要访问这些标识符，我们可以使用`access_private_method`方法或直接使用混淆名称：

```
