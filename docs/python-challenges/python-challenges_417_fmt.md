# 将部分结果合并成更大的有序数据集

`return` `merge(result_left, result_right)`

让我们在下面的 `main()` 函数中执行排序：

```python
def main():
    unsorted_values = [4, 2, 7, 9, 1]
    sorted_values = merge_sort(unsorted_values)
    print(sorted_values)
```

你得到预期的输出：

```
[1, 2, 4, 7, 9]
```

## 提示：现实生活中的类比引导优化

整理一副牌的类比同样适用于归并排序。如果你需要整理一大堆牌，可以将其分成许多小堆，分别排序，然后依次合并。然而，与其将牌堆减少到只剩一张牌，不如使用另一种方法（通常是插入排序）对小堆进行排序，对于规模小且理想情况下近乎有序的数据，插入排序的运行时间为 *O*(*n*)。这对于微调很有用。

巧妙的是，归并排序让这变得易如反掌：

```python
def merge_sort_with_insertion_sort(to_sort):
```