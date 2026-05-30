# 组装

返回`sorted_lowers_part + [pivot] + sorted_uppers_part`

对于列表而言，且在不考虑性能优化的情况下，整个过程相当直观。

如果你想实现原地分区（即直接在原始数组或列表本身中进行操作），就会变得相当棘手。稍后你在解决练习 6 时就能亲身体会到这一点。现在，我们先来看一下基本流程。

让我们在下面的`main()`函数中执行排序：

```python
def main():
    unsorted_values = [4, 2, 7, 9, 1]
    sorted_values = quick_sort(unsorted_values)
    print(sorted_values)
```

第 9 章 搜索与排序

我们得到预期的输出：

```
[1, 2, 4, 7, 9]
```

## 原地实现

基本算法可以按如下方式实现，不过正如前面提到的，分区的具体实现将作为练习：

```python
def quick_sort_inplace(values):
    quick_sort_in_range(values, 0, len(values) - 1)

def quick_sort_in_range(values, left, right):
```