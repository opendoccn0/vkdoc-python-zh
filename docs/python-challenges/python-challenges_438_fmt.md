# 检查当前元素是否大于前驱元素

```python
current_idx = i

while current_idx > 0 and values[current_idx - 1] > values[current_idx]:
    swap_positions(values, current_idx - 1, current_idx)
    current_idx -= 1
```

```python
def swap_positions(values, pos1, pos2):
    values[pos1], values[pos2] = values[pos2], values[pos1]
```

在 Python 中，使用元组表示法且无需括号，可以非常简洁地编写用于交换两个位置值的函数。

## 验证

使用单元测试验证该实现对给定数字序列是否产生预期结果：

```python
def test_insertion_sort():
    values = [7, 2, 5, 1, 6, 8, 9, 4, 3]
    insertion_sort(values)
    assert values == [1, 2, 3, 4, 5, 6, 7, 8, 9]
```

## 9.4.5 解法 5：选择排序（★★✩✩✩）

编写一种选择排序的变体，该变体使用最大值而非最小值，并具有以下签名：`selection_sort_max_inplace(values)`。

需要修改什么，才能使排序算法保持原始数据不变并返回一个新的已排序列表？在函数 `selection_sort_max_copy(values)` 中实现此要求。

### 第 9 章 搜索与排序

### 示例

**输入**

**结果**

`[7, 2, 5, 1, 6, 8, 9, 4, 3]` `[1, 2, 3, 4, 5, 6, 7, 8, 9]`

### 算法

待排序列表从后向前遍历，同时将每次遇到的最大元素移回当前位置。通过调用函数 `find_max_pos()`，确定剩余未排序子范围中最大值的位置。该函数是为第 6.3.11 节练习 11 针对数组创建的解决方案；它也可以不加修改地用于列表。随后，通过将当前元素与最大元素交换，将最大元素相应地移到后面。这减少了剩余未排序部分的大小，直到它仅由最前面的元素组成。

```python
def selection_sort_max_inplace(values):
    for i in range(len(values) - 1, 0, -1):
        max_pos = find_max_pos(values, 0, i + 1)
        swap_positions(values, max_pos, i)
```

如果你已经创建了前一个函数，那么带有复制功能的函数实现起来很简单：

```python
def selection_sort_max_copy(values):
    copy = list(values)
    selection_sort_max_inplace(copy)
    return copy
```

### 验证

使用单元测试验证该实现对给定数字序列是否产生预期结果：

```python
def test_selection_sort_max_inplace():
    values = [7, 2, 5, 1, 6, 8, 9, 4, 3]
    selection_sort_max_inplace(values)
    assert values == [1, 2, 3, 4, 5, 6, 7, 8, 9]
```

### 第 9 章 搜索与排序

## 9.4.6 解法 6：快速排序（★★★✩✩）

我在介绍性章节 9.2.4 中描述了快速排序。虽然在创建新列表时，将小于或等于基准元素的值分成两个范围可以非常容易地实现，但对于列表进行原地操作时，这更具挑战性。现在，需要使用函数 `partition(values, left, right)` 实现分区。已有的源代码再次展示如下：

```python
def quick_sort_inplace(values):
    quick_sort_in_range(values, 0, len(values) - 1)

def quick_sort_in_range(values, left, right):
```