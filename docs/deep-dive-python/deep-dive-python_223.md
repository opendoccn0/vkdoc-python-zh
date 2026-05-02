# 值类型
_VT = typing.TypeVar("_VT")
...
class RecentlyUsedContainer(typing.Generic[_KT, _VT], typing.MutableMapping[_KT, _VT]):
_container: typing.OrderedDict[_KT, _VT]
_maxsize: int
...
def __getitem__(self, key: _KT) -> _VT:
...
def __setitem__(self, key: _KT, value: _VT) -> None:
evicted_item = None
...
```

在这里，`_KT`和`_VT`分别用于表示键和值类型。这些在`RecentlyUsedContainer`类的注释中多次使用。

由于类的`__getitem__`和`__setitem__`双下划线使用相同的类型变量，类型检查器可以假设如果传递给此类对象的`__getitem__`的键是整数类型，则对象的`__setitem__`也应该接收相同类型。

## 静态类型检查

可以在类型注释的代码上运行静态类型检查，以在开发周期的早期阶段捕获错误。以下部分显示了在将类型检查引入流行的开源 HTTP 客户端库 urllib3 时发现的错误。



### urllib3

*示例 1*: **默认参数值不正确**

考虑以下函数，该函数存在于 urllib3 中：

```
