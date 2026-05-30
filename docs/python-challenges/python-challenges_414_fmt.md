# 将当前值与最小值交换

`tmp = values[min_idx]`

`values[min_idx] = values[i]`

`values[i] = tmp`

如果只从这种底层视角观察算法，通常很难理解和掌握它们。当然，框架中最终使用的算法必须尽可能优化。这需要借助大 O 表示法进行估算。在底层进行估算比在高层更容易，因为高层必须考虑所有结构，包括调用的函数或方法。然而，对于学习和入门来说，更合适的方式是先编写易于理解的代码，然后在后续步骤中进行优化。

让我们在下面的 `main()` 函数中执行排序：

```python
def main():
    values = [4, 2, 7, 9, 1]
    selection_sort_min(values)
    print(values)
```

我们得到预期的输出：

```
[1, 2, 4, 7, 9]
```

## 第 9 章 搜索与排序

### 观点：从可理解性入手

如何在更高的抽象层次上描述选择排序？为此，让我们使用一些你为数组创建的辅助函数。在相应章节的介绍中，你学习了用于交换元素的 `swap()` 方法，以及用于查找最小元素位置的 `find_min_pos()` 函数，该函数是第 6.3.11 节练习 11 的解答。方便的是，它们无需修改即可用于列表。

通过使用这些函数，实际过程几乎一目了然。你从数组开头遍历，每次找到剩余部分的最小值，并将其与当前位置的值交换：

```python
def selection_sort_min_readable(values):
    for cur_idx in range(len(values) - 1):
        min_idx = find_min_pos(values, cur_idx, len(values))
        swap(values, min_idx, cur_idx)
```

在代码中，使用了来自 `array_utils` 模块的两个辅助函数。

像往常一样，`array_utils` 模块汇集了在第 6 章中开发的几个辅助函数。

为了便于在命令行中尝试示例，这里再次展示上述代码中调用的两个辅助函数：

```python
def find_min_pos(values, start_pos, end_pos):
    min_pos = start_pos
    for i in range(start_pos + 1, end_pos):
        if values[i] < values[min_pos]:
            min_pos = i
    return min_pos

def swap(values, pos1, pos2):
    temp = values[pos1]
    values[pos1] = values[pos2]
    values[pos2] = temp
```

## 第 9 章 搜索与排序

### 9.2.3 归并排序

归并排序基于分治策略。它递归地将待排序的值分割成越来越小的子部分，每个子部分大小约为原规模的一半，直到子部分只包含一个元素或可能没有元素。之后，再将子部分合并。在这个合并步骤中，通过基于各自值的适当合并来完成排序。该过程如图 9-2 所示。

```
merge_sort (4 2 7 9 1)
拆分
merge_sort (4 2 7)
merge_sort (9 1)
递归
拆分
拆分
拆分
merge_sort (4 2) merge_sort (7) merge_sort (9) merge_sort (1)
拆分
merge_sort (4) merge_sort (2)
合并
合并
2 4
1 9
合并
合并
2 4 7
步骤
合并
1 2 4 7 9
```

*图 9-2. 归并排序过程*

只要允许创建新列表，拆分算法就可以递归地实现，并且易于理解——尽管效率有些低下。函数 `merge(values1, values2)` 的实现已在第 5.3.12 节练习 12 的解答中给出。这里直接使用它：

```python
def merge_sort(to_sort):
```