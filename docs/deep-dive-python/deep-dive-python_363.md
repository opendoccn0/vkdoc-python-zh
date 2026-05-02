# 文件：dill/_dill.py
from pickle import Unpickler as StockUnpickler
class Unpickler(StockUnpickler):
    """python's Unpickler 扩展到解释器会话和更多类型"""
    from .settings import settings
    _session = False
    def find_class(self, module, name):
        if (module, name) == ("__builtin__", "__main__"):
            return self._main.__dict__  # XXX: above set w/save_module_dict
        elif (module, name) == ("__builtin__", "NoneType"):
            return type(None)  # XXX: 特殊情况：NoneType 缺失
        if module == "dill.dill":
            module = "dill._dill"
        return StockUnpickler.find_class(self, module, name)
    def __init__(self, *args, **kwds):
        settings = Pickler.settings
        _ignore = kwds.pop("ignore", None)
        StockUnpickler.__init__(self, *args, **kwds)
        self._main = _main_module
        self._ignore = settings["ignore"] if _ignore is None else _ignore
    def load(self):  # NOTE: 如果设置更改，需要更新属性
        obj = StockUnpickler.load(self)
        if type(obj).__module__ == getattr(_main_module, "__name__", "__main__"):
            if not self._ignore:
                # 将对象类指向主模块
                try:
                    obj.__class__ = getattr(self._main, type(obj).__name__)
                except (AttributeError, TypeError):
                    pass  # 定义在一个文件中
                # _main_module.__dict__.update(obj.__dict__) #XXX: 应该更新全局变量？
        return obj
    load.__doc__ = StockUnpickler.load.__doc__
    pass
```

在这个例子中，自定义 unpickler 类继承自 `pickle` 模块的标准 `Unpickler` 类，并添加了几个增强和自定义。

在这个代码中，`find_class` 和 `__init__` 方法被重写。

*   `__init__` 方法初始化自定义 `Unpickler` 并包含额外的设置：

    *   它从 `Pickler` 类检索设置。

    *   它包含一个 `ignore` 关键字参数，用于控制在 unpickling 过程中是否应忽略某些对象。

*   `find_class` 方法

    *   `find_class` 方法负责在 unpickling 过程中定位和返回给定模块和名称的类对象。自定义实现包括对某些情况的特殊处理：

        *   如果模块和名称是 `("__builtin__", "__main__")`，则返回主模块的字典。

        *   如果模块和名称是 `("__builtin__", "NoneType")`，则返回 `NoneType`。

        *   如果模块是 `dill.dill`，则调整模块名称为 `dill._dill` 以实现兼容性。

*   `load` 方法负责从 pickle 数据流中读取和重建下一个对象。自定义实现包括对在主模块中定义的对象的额外处理：

    *   它调用标准的 `StockUnpickler.load` 方法来加载对象。

    *   如果对象的类型定义在主模块中，并且 `_ignore` 设置未启用，则尝试将对象的类指向主模块中的类定义。



### 可序列化

以下是 Python 中可以序列化的类型列表：

*   *内置常量*：`None`、`True`、`False`、`Ellipsis` 和 `NotImplemented`

*   *数字*：整数、浮点数和复数

*   *序列和集合*：字符串、字节、字节数组、元组、列表、集合和仅包含可序列化对象的字典

*   *函数*：可以从模块顶层访问的内置和用户定义函数（使用 `def` 定义，而不是 `lambda`）

*   *类*：可以从模块顶层访问的类

*   *类实例*：调用 `__getstate__()` 的结果可序列化的此类实例

尝试序列化不可序列化的对象将引发 `PicklingError` 异常。

以下是一些示例，说明可以序列化什么：

*示例 1*：**序列化基本数据类型**

```
import pickle
data = {
"integer": 42,
"float": 3.14,
"string": "hello",
"list": [1, 2, 3],
"dict": {"key": "value"},
}
