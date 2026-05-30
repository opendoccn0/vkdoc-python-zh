# 稳定顺序

`no_duplicates2 = list(dict.fromkeys(list_with_duplicates))`

**Python 快捷方式** 利用这一知识，创建以下用于去除重复项的函数实现：

```python
def remove_duplicates_with_dict(values):
    return list(dict.fromkeys(values))
```

**验证**

同样，你使用引言示例中的值来验证实现。下面未展示两个优化版本的测试，因为除了函数调用外，它们完全相同。

```python
def inputs_and_expected():
    return [([1, 1, 2, 3, 4, 1, 2, 3], [1, 2, 3, 4]),
            ([7, 5, 3, 5, 1], [7, 5, 3, 1]),
            ([1, 1, 1, 1], [1])]

@pytest.mark.parametrize("inputs, expected",
                         inputs_and_expected())
def test_remove_duplicates(inputs, expected):
    result = remove_duplicates(inputs)
    assert result == expected
```

第 5 章 基本数据结构：列表、集合和字典

```python
@pytest.mark.parametrize("inputs, expected",
                         inputs_and_expected())
def test_remove_duplicates_with_dict(inputs, expected):
    result = remove_duplicates_with_dict(inputs)
    assert result == expected
```

## 5.3.5 解决方案 5：最大利润（★★★✩✩）

假设你有一个按时间排序的价格序列，想要计算最大利润。挑战在于确定在哪个时间点（或此处的数值）买入和卖出最为理想。为此编写函数 `max_revenue(prices)`，其中时间顺序由列表中的索引表示。

**示例**

| 输入 | 结果 |
| :--- | :--- |
| `[250, 270, 230, 240, 222, 260, 294, 210]` | `[0, 10, 20, 30, 40, 50, 60, 70]` |
| `[70, 60, 50, 40, 30, 20, 10, 0]` | `[ ]` |

**算法** 最初，你可能会倾向于找出最小值和最大值，然后直接返回差值。稍加思考便会发现，这种情况下必须考虑时间维度。首先必须买入，然后以更高的价格卖出，才能实现盈利。

下一个想法是遍历列表两次。首先，通过检查当前值是否小于当前最小值，来确定所有最小值。然后将该最小值添加到当前时间点有效的最小值列表中。在第二次遍历中，通过逐元素比较来确定最大差值。如果当前值大于当前有效的最小值，则由此获得的利润就是当前值与当前位置确定的最小值之差。最后，从当前最大值和当前利润的最大值中计算出最大利润。对于上述示例 1，结果如下：233

第 5 章 基本数据结构：列表、集合和字典

| 值 | 最小值 | 差值 | 最大差值 |
| :--- | :--- | :--- | :--- |
| 0 | | | |

根据这个思路，你首先确定所有相关的最小值，然后基于这些最小值计算最大值，用 Python 表达如下：

```python
def max_revenue(prices):
    relevant_mins = calc_relevant_mins(prices)
    return calc_max_revenue(prices, relevant_mins)
```

实际工作由以下两个辅助函数完成：

```python
def calc_relevant_mins(prices):
    relevant_mins = []
    current_min = sys.maxsize
    for current_price in prices:
        current_min = min(current_min, current_price)
        relevant_mins.append(current_min)
    return relevant_mins

def calc_max_revenue(prices, relevant_mins):
    max_revenue = 0
    for i, price in enumerate(prices):
        if price > relevant_mins[i]:
            current_revenue = price - relevant_mins[i]
            max_revenue = max(max_revenue, current_revenue)
    return max_revenue
```

**优化算法** 刚刚展示的变体需要两次遍历。只要访问操作在内存中进行，这对性能的影响微乎其微。但如果数据每次都需要通过 REST 调用或从数据库获取，情况就有所不同了。

第 5 章 基本数据结构：列表、集合和字典 实际上，可以减少必要的调用次数和循环迭代次数。然而，这种优化可能只有在先完成之前的实现后才能实现。

```python
def max_revenue_optimized(prices):
    current_min = sys.maxsize
    max_revenue = 0
    for current_price in prices:
        current_min = min(current_min, current_price)
        current_revenue = current_price - current_min
        max_revenue = max(max_revenue, current_revenue)
    return max_revenue
```

**验证**

为了测试，你再次使用引言示例中的值：

```python
def prices_and_expected():
    return [([0, 10, 20, 30, 40, 50, 60, 70], 70),
            ([70, 60, 50, 40, 30, 20, 10], 0),
            ([], 0)]

@pytest.mark.parametrize("prices, expected", prices_and_expected())
def test_max_revenue(prices, expected):
    result = max_revenue(prices)
    assert result == expected
```

## 5.3.6 解决方案 6：最长序列（★★★✩✩）

假设你通过一个数字列表来模拟股票价格或轨迹的海拔高度。找出数值递增或至少保持不变的最长数字序列。编写函数 `find_longest_growing_sequence(values)`。

第 5 章 基本数据结构：列表、集合和字典

**示例**

| 输入 | 结果 |
| :--- | :--- |
| `[7, 2, 7, 1, 2, 5, 7, 1]` | `[1, 2, 5, 7]` |
| `[7, 2, 7, 1, 2, 3, 8, 1, 2, 3, 4, 5]` | `[1, 2, 3, 4, 5]` |
| `[1, 1, 2, 2, 2, 3, 3, 3, 3]` | `[1, 1, 2, 2, 2, 3, 3, 3, 3]` |

**算法** 这里使用了所谓的***贪心***算法。其思路是从一个元素开始收集后续元素，直到下一个元素小于当前元素。为此使用一个临时列表和一个结果列表。两者初始都为空，并逐步填充：临时列表在每次读取到大于或等于前一个元素的元素时填充，而结果列表则在遇到更小的后继值时填充。如果某个值更小，则清空临时列表，并以当前值作为单元素列表重新开始。如果在转折点处结果列表比包含先前收集元素的临时列表更短，则将临时列表设为新的结果列表。重复此过程，直到到达初始列表的末尾。

让我们看一下输入 `1272134572` 的处理过程：

| 输入 | 当前字符 | 临时列表 | 结果列表 |
| :--- | :--- | :--- | :--- |
| **1**272134572 | 1 | [1] | [] |
| 1**2**72134572 | 2 | [1, 2] | [1, 2] |
| 12**7**2134572 | 7 | [1, 2, 7] | [1, 2, 7] |
| 127**2**134572 | 2 | [2] | [1, 2, 7] |
| 1272**1**34572 | 1 | [1] | [1, 2, 7] |
| 12721**3**4572 | 3 | [1, 3] | [1, 2, 7] |
| 127213**4**572 | 4 | [1, 3, 4] | [1, 2, 7] |
| 1272134**5**72 | 5 | [1, 3, 4, 5] | [1, 2, 7] |
| 12721345**7**2 | 7 | [1, 3, 4, 5, 7] | [1, 3, 4, 5, 7] |
| 127213457**2** | 2 | [2] | [1, 3, 4, 5, 7] |

第 5 章 基本数据结构：列表、集合和字典

```python
def find_longest_growing_sequence(values):
    longest_subsequence = []
    current_subsequence = []
    last_value = sys.maxsize
    for current_value in values:
        if current_value >= last_value:
            last_value = current_value
            current_subsequence.append(current_value)
        else:
```