# 递归下降

`quick_sort_in_range(values, left, partition_index - 1)`

`quick_sort_in_range(values, partition_index + 1, right)`

## 示例

### 输入

### 结果

`[5, 2, 7, 1, 4, 3, 6, 8]`

`[1, 2, 3, 4, 5, 6, 7, 8]`

`[5, 2, 7, 9, 6, 3, 1, 4, 8]`

`[1, 2, 3, 4, 5, 6, 7, 8, 9]`

`[5, 2, 7, 9, 6, 3, 1, 4, 2, 3, 8]` `[1, 2, 2, 3, 3, 4, 5, 6, 7, 8, 9]`

## 算法

你的目标是通过传递较低的起始索引和较高的结束索引，并选择一个特殊位置（例如，最前面的元素）的值作为基准元素，将数组或列表（或其范围）细分为两部分。现在，对这两部分进行重新排列。

所有值小于或等于基准元素的元素应位于较低的部分。此外，所有值大于基准元素的元素应位于较高的部分。这里，两个索引 `left_index` 和 `right_index` 分别向内移动，只要左侧满足条件 `values[left_index] <= pivot`，右侧满足条件 `pivot < values[right_index]`。如果在左侧发现一个顺序不当的元素，则开始检查右侧。如果在右侧也发现一个顺序不当的元素，则将两者交换。只要位置标记没有相互交叉，就重复此过程。最后，将 `right_index` 位置的元素与基准元素交换。还有一种特殊情况，即数组或列表只有两个元素。在这种情况下，你还必须确保右侧的值实际上大于基准值。

```python
def partition(values, left, right):
    pivot = values[left]
    left_index = left + 1
    right_index = right

    while left_index < right_index:
```