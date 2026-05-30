# 非最优方案

```python
def remove_all_inplace_improved(values, item):
    while item in values:
        values.remove(item)
```

起初这些方案看起来不错，但两种变体都使用了外层循环（`while true/in`）和一个隐藏的内层循环（由 `remove()` 的实现提供），导致运行时间为 *O*(*n*²)。

## 性能更优的方案

有一种方案能提供 *O*(*n*) 的运行时间：遍历列表，对于每个值，检查它是否与要删除的值匹配。如果不是，则继续处理下一个条目。如果找到要删除的条目，则将后继元素复制到写入计数器所指示的位置。

如果未找到匹配项，写入计数器始终会递增。最后，写入计数器之前的所有值即为所需结果。通过切片提取这些值。

```python
def remove_all_fast(values, item):
    write_idx = 0
    for value in values:
        if value != item:
            values[write_idx] = value
            write_idx += 1
    return values[:write_idx]
```

## 改进方案

接下来，使用列表推导式，仅保留满足 `if` 中指定条件的值。这不会改变原始列表，而是创建一个新的结果列表。同样，此方案提供 *O*(*n*) 的运行时间，但会占用稍多的内存。

```python
def remove_all_v2(values, item):
    return [value for value in values if value != item]
```

这也适用于以下变体。这里使用了内置函数 `filter()`。在 Python 2 中，它返回一个列表，而在 Python 3 中，仅得到一个提供函数 `iter()` 的 `filter` 对象，因此它是可迭代的。因此，可以轻松地将其包装在列表中——请参阅以下关于其影响的实用提示。

```python
def remove_all_v3(values, item):
    return list(filter(lambda x: x != item, values))
```

### 注意：为什么 `filter()` 不再返回列表？

尽管对于较小的数据集，以列表形式获取数据很方便，但对于大型数据集，这样做并不可行，原因如下。首先，它可能需要大量内存。其次，并非所有值都需要保留用于不同的计算。因此，在 Python 3 中改为惰性求值模式有助于节省内存并提高性能。如果需要直接处理数据并需要一个列表，如上所示，进行简单的包装即可。

`filter` 描述的数据集被转换为列表。

## 第 5 章 基本数据结构：列表、集合和字典

### 示例：`collect_all()` 的自定义实现

另一个有用的功能是收集满足特定条件的元素。可以通过以下方式解决：