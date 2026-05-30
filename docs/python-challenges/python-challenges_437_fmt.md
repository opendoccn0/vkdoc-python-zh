# 递归下降：在下半部分/上半部分继续搜索

```python
if search_for < values[mid_idx]:
    return binary_search_in_range(values, search_for, left, mid_idx - 1)
else:
    return binary_search_in_range(values, search_for, mid_idx + 1, right)
return False
```

## 解法 3b：迭代二分查找（★★✩✩✩）

你的任务是将递归函数转换为迭代函数。作为修改，它应返回搜索值的位置，如果未找到则返回 -1，而不是返回 True 或 False。此外，它应命名为 `binary_search_iterative(values, search_value)`。

### 第 9 章 搜索与排序

#### 示例

| 输入 | 搜索值 | 结果 |
| :--- | :--- | :--- |
| [1, 2, 3, 4, 5, 7, 8, 9] | 5 | 4 |
| [1, 2, 3, 4, 5, 7, 8, 9] | 6 | -1 |

**算法** 基于刚才展示的递归版本，可以很容易地推导出迭代实现。使用两个位置标记 `left` 和 `right` 分别表示左边界和右边界，它们最初位于开头和结尾（位置 0 和 `len(values) - 1`）。这两个标记决定了进一步搜索的相应索引范围。首先，将中间的值与你要搜索的值进行比较。如果值相等，则返回索引。否则，将搜索区域分成两部分，并继续搜索，直到搜索成功或左右位置标记相互交叉。

```python
def binary_search_iterative(values, search_for):
    left = 0
    right = len(values) - 1
    while right >= left:
        mid_idx = (left + right) // 2
        if search_for == values[mid_idx]:
            return mid_idx
        if search_for < values[mid_idx]:
            right = mid_idx - 1
        else:
            left = mid_idx + 1
    return -1
```

### 第 9 章 搜索与排序

#### 验证

为了测试，你使用以下输入，这些输入显示了正确的操作：

```python
@pytest.mark.parametrize("sorted_values, search_for, expected",
                         [([1, 2, 3, 4, 5, 7, 8, 9], 5, True),
                          ([1, 2, 3, 4, 5, 7, 8, 9], 6, False)])
def test_binary_search(sorted_values, search_for, expected):
    assert binary_search(sorted_values, search_for) == expected

@pytest.mark.parametrize("sorted_values, search_for, expected",
                         [([1, 2, 3, 4, 5, 7, 8, 9], 5, True),
                          ([1, 2, 3, 4, 5, 7, 8, 9], 6, False)])
def test_binary_search_optimized(sorted_values, search_for, expected):
    assert binary_search_optimized(sorted_values, search_for) == expected

@pytest.mark.parametrize("sorted_values, search_for, expected",
                         [([1, 2, 3, 4, 5, 7, 8, 9], 5, 4),
                          ([1, 2, 3, 4, 5, 7, 8, 9], 6, -1)])
def test_binary_search_iterative(sorted_values, search_for, expected):
    assert binary_search_iterative(sorted_values, search_for) == expected
```

## 9.4.4 解法 4：插入排序（★★✩✩✩）

第 9.2.1 节展示了一个简化且易于理解的插入排序实现。在本练习中，目标是通过一次性找到插入位置并执行必要的交换和插入来优化整个过程。编写一个优化版本的 `insertion_sort(values)`。

### 示例

| 输入 | 结果 |
| :--- | :--- |
| [7, 2, 5, 1, 6, 8, 9, 4, 3] | [1, 2, 3, 4, 5, 6, 7, 8, 9] |

**算法** 对所有元素执行以下过程，该过程以值序列 24**3**17 为例进行描述。让我们将 3 视为待插入的值。你需要从其位置开始与左邻元素交换，只要邻元素的值大于当前值，并且尚未到达列表的最前端。在这种情况下，你只需将 3 与 4 交换。接下来，你需要将 1 一路交换到最前面。最后，7 已经处于正确的位置。

```python
def insertion_sort(values):
    for i in range(1, len(values)):
```