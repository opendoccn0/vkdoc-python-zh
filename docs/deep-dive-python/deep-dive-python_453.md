# 文件：plumbum/path/base.py
from abc import ABC, abstractmethod
class Path(str, ABC):
"""文件系统路径的抽象。
这个类是抽象的，有两个实现：:class:`LocalPath ` 和
:class:`RemotePath `。
"""
CASE_SENSITIVE = True
@property
@abstractmethod
def name(self) -> str:
"""此路径的基本名称组件。”
@property
@abstractmethod
def stem(self) -> str:
"""没有扩展名的名称，或路径的最后一个组件。”
@property
@abstractmethod
def dirname(self: _PathImpl) -> _PathImpl:
"""此路径的 dirname 组件。”
...
```

这些在下面的具体 `LocalPath` 实现中定义：

```
