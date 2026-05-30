# 处理（`left_index == right_index`）以及末尾的常规情况

最后

如果`values[right_index] < pivot`:

`swap_positions(values, left, right_index)`

返回`right_index`

## 第 9 章 搜索与排序

### 验证

让我们用引言示例中的三个列表来检验快速排序的实现：

```python
@pytest.mark.parametrize("values, expected",

[([5, 2, 7, 1, 4, 3, 6, 8],

[1, 2, 3, 4, 5, 6, 7, 8]),

([5, 2, 7, 9, 6, 3, 1, 4, 8],

[1, 2, 3, 4, 5, 6, 7, 8, 9]),

[[5, 2, 7, 9, 6, 3, 1, 4, 2, 3, 8],

[1, 2, 2, 3, 3, 4, 5, 6, 7, 8, 9]]])

def test_quick_sort_inplace(values, expected):

quick_sort_inplace(values)

assert values == expected
```

### 9.4.7 解法 7：桶排序（★★✩✩✩）

在引言部分 9.2.5 节中，我们描述了一种桶排序算法。在本练习中，你需要创建一个函数`bucket_sort(values, expected_max)`，该函数针对一个值列表和一个预期的最大值实现此排序算法。

#### 示例

| 输入 | 最大值 | 结果 |
| :--- | :--- | :--- |
| `[10, 50, 22, 7, 42, 111, 50, 7]` | | `[7, 7, 10, 22, 42, 50, 50, 111]` |

**算法** 桶排序是最容易实现的排序算法之一，也是线性运行时间最快的算法之一——但前提是值的范围有限。

首先，创建用于存储值计数的桶。然后，桶排序分两步实现：

1. 遍历所有输入值，并将它们分配到对应的桶中。如果有多个相同元素，则需要递增计数器。
2. 最后一步是根据计数器值重建值序列。

上述过程在 Python 中实现如下：

```python
def bucket_sort(values, expected_max):

buckets = [0] * (expected_max + 1)

collect_into_buckets(values, buckets)

results = [0] * len(values)

fill_result_from_buckets(buckets, results)

return results
```

该算法由此描述了其基本特征。剩下的只是两个辅助函数的实现，这同样可以直接完成。为了计算各个数字的计数，你需要遍历原始值，并递增当前值对应桶中的计数器。

```python
def collect_into_buckets(values, buckets):

for current in values:

buckets[current] += 1
```

基于桶中的数量，生成结果的过程稍微复杂一些。为此，你需要遍历所有桶。如果索引`i`包含的数量大于 0，则需要将该索引值按指定次数复制到目标数组中——这里通过`while`循环解决。你只需单独记录目标列表中的位置。

```python
def fill_result_from_buckets(buckets, results):

result_pos = 0

for i, count in enumerate(buckets):

while count > 0:

results[result_pos] = i

count -= 1

result_pos += 1
```

#### 验证

编写一个简短的测试函数，用一些值来检查桶排序的实现：

```python
@pytest.mark.parametrize("values, max, expected",

[([10, 50, 22, 7, 42, 111, 50, 7], 150,

[7, 7, 10, 22, 42, 50, 50, 111]),

([10, 50, 22, 7, 42, 111, 50, 7], 120,

[7, 7, 10, 22, 42, 50, 50, 111]),

[[5, 2, 7, 9, 6, 3, 1, 4, 2, 3, 8], 10,

[1, 2, 2, 3, 3, 4, 5, 6, 7, 8, 9]]])

def test_bucket_sort(values, max, expected):

result = bucket_sort(values, max)

assert result == expected
```

### 9.4.8 解法 8：在旋转数据中搜索（★★★★✩）

在本练习中，你的任务是在一个已排序的整数值序列中实现高效的二分搜索。挑战在于这些值是有序的，但内部发生了旋转。因此，最小的元素可能不在数据的最前面。

同样，最大的元素通常也不在数据的末尾（除非是旋转 0 位的特殊情况）。

**提示** 注意检查旋转 0 位或旋转长度倍数的特殊情况，这相当于旋转 0 位。

#### 解法 8a：高效查找转折点（★★★★✩）

编写函数`find_flank_pos(values)`，该函数能在给定的`n`个整数值的已排序序列（例如 25, 33, 47, 1, 2, 3, 5, 11）中，以对数时间`O(log(n))`高效地找到转折点的位置。基于`find_flank_pos(values)`编写两个函数`min_value(values)`和`max_value(values)`，它们分别从给定的已排序但旋转的序列中确定最小值和最大值。

#### 示例

| 输入 | 转折点位置 | 最小值 | 最大值 |
| :--- | :--- | :--- | :--- |
| `[25, 33, 47, 1, 2, 3, 5, 11]` | | | |
| `[5, 11, 17, 25, 1, 2]` | | | |
| `[6, 1, 2, 3, 4, 5]` | | | |
| `[1, 2, 3, 4, 5, 6]` | 0（特殊情况） | | |

**算法初步考虑** 让我们从线性搜索的暴力版本开始，以便之后与优化版本进行对比。对于搜索，你只需从头到尾检查每个元素，判断某个值的后继是否小于当前元素：

```python
def find_flank_pos_simple(values):

for i, value in enumerate(values):

next_idx = (i + 1) % len(values)

if value > values[next_idx]:

return next_idx

raise Exception("不应执行到这里！")
```

当然，在遍历时，你还需要考虑转折点发生在列表末尾的特殊情况。此时，你得到的是一个未旋转的列表。

**算法** 那么，如何实现对数运行时间呢？在这种情况下，你可以利用值序列已排序的事实。遵循二分搜索的思路，搜索范围可以始终对半分割。但由于存在旋转，你必须小心处理索引。

需要进行三种比较：

• **情况 A：与前一个元素比较**：如果前一个元素更大，则找到了转折点。

• **情况 B：与最左侧元素比较**：如果最左侧元素大于当前元素，则转折点一定发生在两者之间。因此，可以排除右半部分。

• **情况 C：与最右侧元素比较**：如果最右侧元素更小，则转折点一定在右侧。可以排除左半部分。

在最开始，检查未旋转的初始数据集这一特殊情况至关重要。这可以通过最左侧的值小于最右侧的值来判断。

基于这些初步考虑，得到以下实现：

```python
def find_flank_pos(values):

return find_flank_pos_in_range(values, 0, len(values) - 1)

def find_flank_pos_in_range(values, left, right):

mid_pos = left + (right - left) // 2

mid_value = values[mid_pos]
```