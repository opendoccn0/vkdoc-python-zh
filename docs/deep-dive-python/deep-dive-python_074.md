# 文件：scrapy/link.py
from typing import Any
class Link:
    """Link 对象代表由 LinkExtractor 提取的链接。
    使用以下锚标签示例来说明参数：
    不跟随此链接
    :param url: 锚标签中链接到的绝对 URL。
    从示例中，这是 ``https://example.com/nofollow.html``。
    :param text: 锚标签中的文本。从示例中，这是 ``Dont follow this one``。
    :param fragment: URL 中哈希符号后的部分。从示例中，这是 ``foo``。
    :param nofollow: 表示锚标签的`rel`属性中是否存在`nofollow`值。
    """
    __slots__ = ["url", "text", "fragment", "nofollow"]
    def __init__(
        self, url: str, text: str = "", fragment: str = "", nofollow: bool = False
    ):
        if not isinstance(url, str):
            got = url.__class__.__name__
            raise TypeError(f"Link urls must be str objects, got {got}")
        self.url: str = url
        self.text: str = text
        self.fragment: str = fragment
        self.nofollow: bool = nofollow
    def __eq__(self, other: Any) -> bool:
        if not isinstance(other, Link):
            raise NotImplementedError
        return (
            self.url == other.url
            and self.text == other.text
            and self.fragment == other.fragment
            and self.nofollow == other.nofollow
        )
    def __hash__(self) -> int:
        return (
            hash(self.url) ^ hash(self.text) ^ hash(self.fragment) ^ hash(self.nofollow)
        )
    def __repr__(self) -> str:
        return (
            f"Link(url={self.url!r}, text={self.text!r}, "
            f"fragment={self.fragment!r}, nofollow={self.nofollow!r})"
        )
```

在`Link`类中，`__slots__`被定义为`["url", "text", "fragment", "nofollow"]`。由于这一点，`Link`类的实例只能有这四个属性。Scrapy 用于网络爬虫，其许多用例可能涉及创建大量的`Link`类实例。由于`Link`被定义为带槽的类，与使用普通类相比，程序的内存占用减少了。



## 使用 `__getattr__` 和 `__getattribute__` 访问属性

Python 提供了几个内置方法来控制类属性的访问方式：

1. `__getattribute__`:

    类的 `__getattribute__` 特殊方法在访问类的属性时自动被调用。它拦截了访问任何属性的每一个尝试，无论该属性实际上是否存在于对象上。它可以被重写以在每次访问属性时实现自定义行为。

2. `__getattr__`:

    与 `__getattribute__` 不同，`__getattr__` 仅在访问的属性不存在于对象上时被调用。它作为一个后备方法来处理那些否则会引发 `AttributeError` 的属性查找。

以下示例展示了 `__getattribute__` 的用法，来自 `Ray` 库，这是一个帮助扩展 AI 工作负载和应用的库：

```
