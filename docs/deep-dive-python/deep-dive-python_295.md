# 文件：Lib/concurrent/futures/process.py
class ProcessPoolExecutor(_base.Executor):
def map(self, fn, *iterables, timeout=None, chunksize=1):
"""返回与 map(fn, iter) 等效的迭代器。””
if chunksize = 1.")
results = super().map(partial(_process_chunk, fn),
itertools.batched(zip(*iterables), chunksize),
timeout=timeout)
return _chain_from_iterable_of_lists(results)
```

在这里，`zip(*iterables)` 用于将输入可迭代对象组合成一个可迭代对象，其中每个项目都是一个包含来自每个输入可迭代对象的一个项目的元组。

然后 `batched` 函数接受这个组合的可迭代对象和 `chunksize` 作为输入，并返回一个迭代器，该迭代器以 `chunksize` 的大小产生组合可迭代对象中的项目。这些块随后被传递给父类 `_base.Executor` 的 `map` 函数，以及要应用于每个块的函数 `fn`。

这种对 `batched` 的使用允许对大型可迭代对象进行有效的并行处理，因为数据可以被分成可管理的块，这些块可以独立处理。

## 连接

`itertools` 模块中的 `chain` 函数用于将多个可迭代对象连接成一个单独的可迭代对象。它有效地从多个输入序列创建一个单一序列，允许我们像处理一个序列一样遍历它们。

以下是从 *bridgy* 的示例展示了 `chain` 的用法：

```
