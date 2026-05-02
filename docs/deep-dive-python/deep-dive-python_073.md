# 直接访问混淆名称
print(obj._BaseClass__private_attr)  # 输出：基类私有属性
print(obj._SubClass__private_attr)  # 输出：子类私有属性
```

使用名称混淆有助于我们保持基类和子类的私有属性和方法分开。每个基类和子类都存储自己的私有属性副本。让我们看看不使用名称混淆时的行为。

下面的代码片段显示了与上面类似的一个继承模式，唯一的区别是私有属性名称没有混淆（因为它们只以单个下划线开头）：

```
class BaseClass:
    def __init__(self):
        self._private_attr = "基类私有属性"
    def _private_method(self):
        return "基类私有方法"
    def access_private_method(self):
        return self._private_method()
class SubClass(BaseClass):
    def __init__(self):
        super().__init__()
        self._private_attr = "子类私有属性"
    def _private_method(self):
        return "子类私有方法"
    def access_subclass_private_method(self):
        return self._private_method()
obj = SubClass()
print(obj.access_private_method())  # 输出：子类私有方法
print(obj.access_subclass_private_method())  # 输出：子类私有方法
print(obj._private_attr)  # 输出：子类私有属性
```

在这里，基类的私有属性和方法被子类中的定义覆盖。名称混淆在开发大型或复杂系统时非常有用，在这些系统中，子类可能会无意中重新定义私有属性或方法。

请注意，如果名称以双下划线开头和结尾（如 dunder 方法的情况），则不会应用名称混淆。

## 带槽的类

在 Python 中，`__slots__`是一个类属性，用于为类定义一组固定的属性。

*来自 CPython 文档*：

*   `__slots__`允许我们显式声明数据成员（如属性）并拒绝创建`__dict__`和`__weakref__`（除非在`__slots__`中显式声明或在父类中可用。）

*   使用**dict**节省的空间可能很大。属性查找速度也可以显著提高。

如果`__dict__`变量不在槽中，则实例不能分配除在槽中定义的任何新变量。

以下代码来自 Scrapy，一个网络爬虫库。类`Link`被定义为带槽的类：

```
