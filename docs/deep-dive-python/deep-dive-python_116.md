# 文件：scrapy/utils/datatypes.py
class CaselessDict(dict):
__slots__ = ()
def __new__(cls, *args, **kwargs):
from scrapy.http.headers import Headers
if issubclass(cls, CaselessDict) and not issubclass(cls, Headers):
warnings.warn(
"scrapy.utils.datatypes.CaselessDict 已弃用，"
"请使用 scrapy.utils.datatypes.CaseInsensitiveDict 代替",
category=ScrapyDeprecationWarning,
stacklevel=2,
)
return super().__new__(cls, *args, **kwargs)
def __init__(self, seq=None):
super().__init__()
if seq:
self.update(seq)
def __getitem__(self, key):
return dict.__getitem__(self, self.normkey(key))
def __setitem__(self, key, value):
dict.__setitem__(self, self.normkey(key), self.normvalue(value))
def __delitem__(self, key):
dict.__delitem__(self, self.normkey(key))
def __contains__(self, key):
return dict.__contains__(self, self.normkey(key))
has_key = __contains__
def __copy__(self):
return self.__class__(self)
copy = __copy__
def normkey(self, key):
"""用于规范化字典键访问的方法"""
return key.lower()
def normvalue(self, value):
"""在设置之前规范化值的方法"""
return value
...
```

这个字典子类将所有键规范化为小写。`__setitem__`, `__getitem__`, 和 `__contains__` 被定义为在执行修改、访问或成员测试之前将键规范化为小写。



## **__getattr__** 和 **__getattribute__**: 属性访问

Python 提供了 `__getattribute__` 和 `__getattr__` 方法来控制类属性的访问方式：

1.  `__getattribute__`:

    类的 `__getattribute__` 特殊方法在访问类的属性时自动被调用。它拦截了访问任何属性的每一个尝试，无论该属性实际上是否存在于对象上。它可以被重写以在每次访问属性时实现自定义行为。

2.  `__getattr__`:

    与 `__getattribute__` 不同，`__getattr__` 仅在访问的属性不存在于对象上时被调用。它作为一个后备方法来处理那些否则会引发 `AttributeError` 的属性查找。

以下示例说明 `__getattribute__` 的用法来自 *spacy* 库：

```
