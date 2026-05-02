# 文件：src/deepsparse/benchmark/results.py
from typing import Iterable
class BenchmarkResults(Iterable):
"""
一批批推理运行的基准结果
"""
def __init__(self):
self._results = []  # type: List[BatchBenchmarkResult]
def __len__(self) -> int:
return len(self._results)
def __getitem__(self, index: int) -> BatchBenchmarkResult:
return self._results[index]
def __iter__(self) -> Iterator[BatchBenchmarkResult]:
for result in self._results:
yield result
@property
def results(self) -> List[BatchBenchmarkResult]:
"""
返回记录的批结果列表
"""
return self._results
```

在代码中，`BenchmarkResults` 类实现了 `Iterable` 接口。定义的 `__iter__` 返回一个遍历存储在 `_results` 列表中的 `BatchBenchmarkResult` 对象的迭代器。

### `collections.abc.Iterator`

`Iterator` 抽象基类通过添加 `__next__()` 方法在 `Iterable` 接口的基础上进行了扩展。迭代器不仅支持迭代，还跟踪遍历过程中的当前位置。这使得迭代器在每次调用 `__next__()` 时返回序列中的下一个元素，直到引发 `StopIteration` 异常。

以下是从 *detect_secret*s 库中实现的迭代器类 `BidirectionalIterator` 的片段：

```
