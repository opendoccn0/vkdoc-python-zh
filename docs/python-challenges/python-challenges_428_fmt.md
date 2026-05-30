# 递归下降

`quick_sort_in_range(values, left, partition_index - 1)`

`quick_sort_in_range(values, partition_index + 1, right)`

## 示例

**输入**

**结果**

[5, 2, 7, 1, 4, 3, 6, 8]

[1, 2, 3, 4, 5, 6, 7, 8]

[5, 2, 7, 9, 6, 3, 1, 4, 8]

[1, 2, 3, 4, 5, 6, 7, 8, 9]

[5, 2, 7, 9, 6, 3, 1, 4, 2, 3, 8] [1, 2, 2, 3, 3, 4, 5, 6, 7, 8, 9]

# 第 9 章 搜索与排序

## 9.3.7 练习 7：桶排序（★★✩✩✩）

在引言部分 9.2.5 中，描述了一种桶排序算法。在本练习中，你需要创建一个函数 `bucket_sort(values, expected_max)`，该函数针对一个值列表和一个预期的最大值实现此排序算法。

### 示例

**输入**

**最大值**

**结果**

[10, 50, 22, 7, 42, 111, 50, 7]

[7, 7, 10, 22, 42, 50, 50, 111]

## 9.3.8 练习 8：在旋转数据中搜索（★★★★✩）

在本练习中，你的任务是在一个已排序的整数值序列中实现高效的二分查找。挑战在于这些值是有序的，但内部发生了旋转。因此，最小的元素可能不在数据的最前面。

此外，最大的元素通常也不在数据的末尾（除非是旋转了 0 个位置的特殊情况）。

**提示** 请务必检查旋转了 0 个位置或旋转了数据集长度的整数倍（这同样对应于旋转了 0 个位置）的特殊情况。

### 练习 8a：高效查找转折点（★★★★✩）

编写函数 `find_flank_pos(values)`，该函数能在给定的包含 *n* 个整数值的已排序序列（例如 25, 33, 47, 1, 2, 3, 5, 11）中，以对数时间 *O*( *log*( *n*)) 高效地找到转折点的位置。基于 `find_flank_pos(values)` 编写两个函数 `min_value(values)` 和 `max_value(values)`，它们分别根据函数名从给定的已排序但旋转过的值序列中确定最小值和最大值。

# 第 9 章 搜索与排序

### 示例

**输入**

**转折点位置**

**最小值**

**最大值**

[25, 33, 47, 1, 2, 3, 5, 11]

[5, 11, 17, 25, 1, 2]

[6, 1, 2, 3, 4, 5]

[1, 2, 3, 4, 5, 6]

0（特殊情况）

### 练习 8b：在旋转数据中进行二分查找（★★★★✩）

编写函数 `binary_search_rotated(values, search_for)`，该函数能在已排序的整数值序列（例如数字序列 25, 33, 47, 1, 2, 3, 5, 11）中高效地搜索给定值，并返回其位置，如果未找到则返回 -1。

### 示例

**输入**

**转折点位置**

**搜索值**

**结果**

[25, 33, 47, 1, 2, 3, 5, 11]

[25, 33, 47, 1, 2, 3, 5, 11]

[25, 33, 47, 1, 2, 3, 5, 11]

[1, 2, 3, 4, 5, 6, 7]

0（特殊情况）

[1, 2, 3, 4, 5, 6, 7]

0（特殊情况）

## 9.4 解答

### 9.4.1 解答 1：包含所有元素（★★✩✩✩）

任务是创建函数 `contains_all(values, search_values)`，该函数检查所有传入的值是否都存在于给定的列表中。明确要求不要使用 Python 的标准功能 `all()`。请自行编程实现。

# 第 9 章 搜索与排序

### 示例

**输入**

**搜索值 结果**

[0, 1, 2, 3, 4, 5, 6, 7, 8, 9] [7, 2]

true

[0, 1, 2, 3, 4, 5, 6, 7, 8, 9] [5, 11]

False

**算法** 在你的实现中，你反复调用 `in` 测试，针对所有需要检查是否包含的元素：

```python
def contains_all(values, search_values):
    for current in search_values:
        if current not in values:
            return False
    return True
```

**Python 快捷方式** 当然，借助 `all()` 可以更紧凑地编写。不过，使用一个辅助函数可能有助于使调用源代码尽可能易于理解。

```python
def contains_all_v2(values, search_values):
    return all(elem in values for elem in search_values)
```

**验证**

让我们定义一个包含数字 0 到 9 的列表，并检查值 7 和 2，以及 5 和 11 是否存在于其中：

```python
@pytest.mark.parametrize("values, search_values, expected",
                         [([0, 1, 2, 3, 4, 5, 6, 7, 8, 9], [7, 2], True),
                          ([0, 1, 2, 3, 4, 5, 6, 7, 8, 9], [5, 11], False)])
def test_contains_all(values, search_values, expected):
    assert contains_all(values, search_values) == expected

@pytest.mark.parametrize("values, search_values, expected",
                         [([0, 1, 2, 3, 4, 5, 6, 7, 8, 9], [7, 2], True),
                          ([0, 1, 2, 3, 4, 5, 6, 7, 8, 9], [5, 11], False)])
def test_contains_all_v2(values, search_values, expected):
    assert contains_all_v2(values, search_values) == expected
```

# 第 9 章 搜索与排序

### 9.4.2 解答 2：分区（★★★★✩）

挑战在于，在一次遍历中，将字母 A 和 B 的混合序列进行适当排序或排列，使得所有 A 出现在 B 之前。这也可以扩展到三个字母。

### 示例

**输入**

**结果**

“aBaaBBBaaaBBBa”

“aaaaaaaBBBBBBB”

“aBaCCBBCaaCCBBa” “aaaaaBBBBBCCCCC”

### 解答 2a：两个字母的分区（★★★✩✩）

编写函数 `partition2(text)`，该函数接收一个由字母 A 和 B 组成的给定序列，并将其转换为一个有序序列，其中所有 A 出现在 B 之前。

**算法** 尽管你可能最初倾向于比较所有可能的位置，但存在一个巧妙且高效的解决方案，可以在一次遍历中完成任务。使用两个位置指针，`low` 和 `high`，它们标记前端和后端位置，在这种情况下，有效范围由最靠后的 A 和最靠前的 B 界定。这个区域最初是空的，并随着你到达文本末尾而增长。使用以下过程：当找到一个 A 时，其位置指针（`low`）递增。当找到一个 B 时，将其交换到后面。然后，B 的位置指针（`high`）递减，从而扩展已正确划分的区域。

```python
def partition2(char_values):
    low = 0
    high = len(char_values) - 1
    while low <= high:
        if char_values[low] == 'A':
            low += 1
        else:
            swap_positions(char_values, low, high)
            high -= 1
```