# 在批次中挑选元素
chunk = list(itertools.islice(iterator, batch))
current_chunk.extend(chunk)
if len(chunk) < batch:
break
used_memory = get_used_memory()
...
```

在这段代码中，`islice(iterator, batch)` 用于从 `iterator` 获取下一个 `batch` 数量的项目。这在一个循环中完成，直到迭代器中剩余的项目数量少于 `batch`，此时循环中断。

## pairwise

`itertools.pairwise` 从可迭代对象生成连续元素对。例如，`list(pairwise([1, 2, 3, 4]))` 将生成 `[(1, 2), (2, 3), (3, 4)]`。

以下来自 *cloudnetpy* 的示例说明了 `pairwise` 的用法：

```
