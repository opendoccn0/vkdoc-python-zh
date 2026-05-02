# 使用混淆名称直接访问私有方法和属性
print(obj._MyClass__private_method())  # 输出：这是一个私有方法
print(obj._MyClass__private_attr)  # 输出：我是私有的
```

名称混淆主要是为了防止意外修改，并且可以通过使用混淆名称来访问属性。

在继承的情况下，名称混淆有助于防止意外覆盖私有属性：

```
class BaseClass:
    def __init__(self):
        self.__private_attr = "基类私有属性"
    def __private_method(self):
        return "基类私有方法"
    def access_private_method(self):
        return self.__private_method()
class SubClass(BaseClass):
    def __init__(self):
        super().__init__()
        self.__private_attr = "子类私有属性"
    def __private_method(self):
        return "子类私有方法"
    def access_subclass_private_method(self):
        return self.__private_method()
obj = SubClass()
