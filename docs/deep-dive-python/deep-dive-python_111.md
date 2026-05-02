# 文件：hug/directives.py
from timeit import default_timer as python_timer
@_built_in_directive
class Timer(object):
"""跟踪自实例化以来经过的时间，通过 float(instance) 输出。"""
__slots__ = ("start", "round_to")
def __init__(self, round_to=None, **kwargs):
self.start = python_timer()
self.round_to = round_to
def __float__(self):
time_taken = python_timer() - self.start
return round(time_taken, self.round_to) if self.round_to else time_taken
def __int__(self):
return int(round(float(self)))
```

在 `__float__` 方法中，计算自实例创建以来经过的时间并将其作为浮点数返回。如果指定了 `round_to`，则将时间四舍五入到指定的十进制位数。`__int__` dunder 使用浮点实现，通过四舍五入然后转换为整数返回。

## `__len__`：长度计算

`__len__` dunder 用于返回对象的长度。它通常用于类似集合的对象，以返回它包含的项目数量。

以下是从 *localstack* 中摘录的类，它作为列表或序列数据的包装器：

```
