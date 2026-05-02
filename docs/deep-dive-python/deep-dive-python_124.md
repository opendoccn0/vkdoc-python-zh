# 文件：webapp/graphite/singleton.py
class Singleton(object):
"""
Singleton 类装饰器。
例如：
from singleton.singleton import Singleton
@Singleton
class IntSingleton(object):
    def __init__(self):
        pass
使用 IntSingleton.instance() 获取实例
"""
def __init__(self, cls):
"""
:param cls: 装饰器类类型
"""
self.__cls = cls
self.__instance = None
def initialize(self, *args, **kwargs):
"""
如果尚未初始化，则初始化单例对象
:param args: 类初始化参数
:param kwargs: 类初始化参数
"""
if not self.is_initialized():
self.__instance = self.__cls(*args, **kwargs)
def is_initialized(self):
"""
:return: 如果实例已初始化，则返回 true
"""
return self.__instance is not None
def instance(self):
"""
获取单例实例
:return: 实例对象
"""
if not self.is_initialized():
self.initialize()
return self.__instance
def __call__(self, *args, **kwargs):
"""
禁用原始类的新的实例
:raise TypeError:
"""
raise TypeError("Singletons must be accessed by instance")
def __instancecheck__(self, inst):
"""
isinstance 检查的辅助函数
"""
return isinstance(inst, self.__cls)
```

在这里，Singleton 被用作类装饰器。它将限制它装饰的类的实例化，并且每个类只允许一个实例。

在 Singleton 类中，`__instancecheck__` 方法被实现为当实例是 Singleton 封装的类类型（`self.__cls`）时返回 `True`。这允许 Singleton 在使用 `isinstance()` 时表现得像它封装的类，这在需要检查 Singleton 实例的类型时非常有用。

`__subclasscheck__` 方法自定义了 `issubclass()` 函数的行为，该函数用于检查一个类是否是另一个类或类元组的子类。

以下来自 *Amaranth* 的片段展示了 `__subclasscheck__` 方法的用法：

```
