# 将进位 1 添加到“前端”

如果进位 == 1：

`result.append(1)`

返回 `result`

## 第 5 章 基本数据结构：列表、集合与字典 验证

考虑两个以列表形式表示的数字，每个元素为一位数字——其值的排列顺序与数字本身相反。这种表示方式特别适用于对不同长度的数字进行加法运算，而无需处理两个索引值。

```python
@pytest.mark.parametrize("values1, values2, expected",
                         [([3, 2, 1], [6, 5, 4], [9, 7, 5]),
                          ([7, 2, 9], [5, 3, 1], [2, 6, 0, 1])])
def test_list_add_inverse(values1, values2, expected):
    result = list_add_inverse(values1, values2)
    assert result == expected
```

## 5.3.12 解法 12：列表合并（★★✩✩✩）

给定两个已按升序排列的数字列表，将它们按顺序合并成一个结果列表。编写函数 `merge(values1, values2)`。

### 示例

| 输入 1 | 输入 2 | 结果 |
| :--- | :--- | :--- |
| 1, 4, 7, 12, 20 | 10, 15, 17, 33 | 1, 4, 7, 10, 12, 15, 17, 20, 33 |
| 2, 3, 5, 7 | 11, 13, 17 | 2, 3, 5, 7, 11, 13, 17 |
| 2, 3, 5, 7, 11 | 7, 11, 13, 17 | 2, 3, 5, 7, 7, 11, 11, 13, 17 |
| [1, 2, 3] | ∅ = [] | [1, 2, 3] |

### 算法

起初，这个问题看起来很容易解决。你从两个列表的开头开始，然后比较当前位置的值，将较小的值插入结果列表，并递增取出该元素的列表的位置指针。

具体实现如下：

```python
def merge_first_try(values1, values2):
    pos1 = 0
    pos2 = 0
    result = []
    while pos1 < len(values1) or pos2 < len(values2):
        value1 = values1[pos1]
        value2 = values2[pos2]
        if value1 < value2:
            result.append(value1)
            pos1 += 1
        else:
            result.append(value2)
            pos2 += 1
    return result
```

尽管这个解法看起来直观且不错，但它仍然存在问题。为了找出问题，我们尝试用第二组数值来运行这个函数：

```
>>> merge_first_try([2, 3, 5, 7], [11, 13, 17])
...
IndexError: list index out of range
```

作为快速修复，你可以将 `or` 替换为 `and`，这能消除异常问题。但这又会导致另一个问题：两个列表中的元素不再全部被处理，而且通常根据值的分布，未处理的元素数量也会不同。因此，这并非一个通用的解法，但仍然是一个好的起点。你只需恰当地处理某个列表中剩余元素的特殊情况即可。为此，将这些剩余元素添加到结果列表中。

```python
def merge(values1, values2):
    pos1 = 0
    pos2 = 0
    result = []
    while pos1 < len(values1) and pos2 < len(values2):
        value1 = values1[pos1]
        value2 = values2[pos2]
        if value1 < value2:
            result.append(value1)
            pos1 += 1
        else:
            result.append(value2)
            pos2 += 1
    add_remaining(result, values1, pos1)
    add_remaining(result, values2, pos2)
    return result
```

我们将追加剩余元素的功能移入函数 `add_remaining()` 中。有趣的是，在调用该函数之前无需进行特殊检查。这是通过提供相应的索引以及 `for` 循环中的终止条件间接实现的。

```python
def add_remaining(result, values, idx):
    for i in range(idx, len(values)):
        result.append(values[i])
```

### `add_remaining()` 的 Python 快捷方式

实际上，使用切片可以更简短、更清晰地添加剩余元素，如下所示：

```python
def add_remaining(result, values, idx):
    result += values[idx:]
```

### Python 快捷方式

两个列表的有序合并可以借助 `+` 运算符和 `sorted()` 轻松实现：

```python
def merge(values1, values2):
    return sorted(values1 + values2)
```

### 替代算法

另一种变体是预先创建结果数据结构。但这会导致更多的索引变量，使整个代码变得混乱。如何避免索引访问呢？

与其使用容易出错的索引访问，不如尝试一种基于迭代器的变体。你从前往后遍历两个列表，并像往常一样插入元素。此外，剩余部分的追加也可以很容易地转移到迭代器上。

```python
def merge_with_iter(values1, values2):
    result = []
    iterator1 = iter(values1)
    iterator2 = iter(values2)
    while True:
        try:
            value1, iterator1 = peek(iterator1)
            value2, iterator2 = peek(iterator2)
            if value1 < value2:
                result.append(value1)
                next(iterator1)
            else:
                result.append(value2)
                next(iterator2)
        except StopIteration:
            break
    add_remaining_with_iter(result, iterator1)
    add_remaining_with_iter(result, iterator2)
    return result
```

最后要实现的是剩余元素的添加。然而，对于迭代器来说，这比前面展示的两种变体要稍微复杂一些。

```python
def add_remaining_with_iter(result, it):
    while True:
        try:
            value = next(it)
            result.append(value)
        except StopIteration:
            break
```

另一个难点在于，你不能简单地通过 `next()` 读取两个元素，因为每次只有一个元素被转移到结果中。因此，你使用了一个技巧，创建了 `peek()` 函数，它首先确定下一个元素，然后重建迭代器。在上述算法中，你首先查看各自的元素，在比较值之后，再从匹配的输入数据中消耗该元素。

```python
def peek(it):
    first = next(it)
    return first, itertools.chain([first], it)
```

这里使用了内置函数 `chain()`，它将两个可迭代对象连接在一起（即，将两个合并为一个）。这里用它来恢复迭代器的原始数据集。

### 验证

使用引言中的值组合测试功能：

```python
def inputs_and_expected():
    return [([1, 4, 7, 12, 20], [10, 15, 17, 33],
             [1, 4, 7, 10, 12, 15, 17, 20, 33]),
            ([2, 3, 5, 7], [11, 13, 17],
             [2, 3, 5, 7, 11, 13, 17]),
            ([2, 3, 5, 7, 11], [7, 11, 13, 17],
             [2, 3, 5, 7, 7, 11, 11, 13, 17]),
            ([1, 2, 3], [], [1, 2, 3])]

@pytest.mark.parametrize("values1, values2, expected",
                         inputs_and_expected())
def test_merge(values1, values2, expected):
    result = merge(values1, values2)
    assert result == expected
```


```python
@pytest.mark.parametrize("values1, values2, expected",
                         inputs_and_expected())
def test_merge_with_iter(values1, values2, expected):
    result = merge_with_iter(values1, values2)
    assert result == expected
```

## 5.3.13 解决方案 13：Excel 魔术选择 (★★✩✩✩)

如果你用过一点 Excel，那么你可能用过魔术选择功能。

它会根据先前的值，持续地用值填充选定的区域。

例如，这适用于数字、工作日或日期。为了自己实现类似的功能，编写函数 `generate_following_values(current_value, sequence_length)`，为数字实现此功能。创建一个适用于工作日的变体，其签名如下：`generate_following_values_for_predefined(predefined_values, current_value, sequence_length)`。

### 示例

| 初始值 | 计数 | 结果 |
| :--- | :--- | :--- |
| [1, 2, 3, 4, 5, 6, 7] | [5, 6, 7, 8] | |
| 星期五 | | [星期五, 星期六, 星期日, 星期一, 星期二, 星期三, 星期四, 星期五] |

### 算法

起初，你可能会认为这基于某种非常复杂的东西。但当你再次思考这个算法时，你会很快意识到，你所需要的只是一个列表作为结果数据结构和一个循环来填充它：

```python
def generate_following_values(current_value, sequence_length):
    result = []
    while sequence_length > 0:
        result.append(current_value)
        current_value += 1
        sequence_length -= 1
    return result
```

### Python 快捷方式

使用列表推导式，你可以简洁地写成如下形式：

```python
def generate_following_values_v2(start_value, sequence_length):
    return [value for value in range(start_value,
                                     start_value + sequence_length)]
```

或者，这可以通过组合 `itertools` 模块的各种功能来实现。不过，就可读性和易理解性而言，我更喜欢前两种变体。

```python
def generate_following_values_built_in(start_value, sequence_length):
    return list(itertools.islice(itertools.count(start_value), sequence_length))
```

### 修改后的算法

用星期几或通过预定义值列表来填充同样简单，与数值不同，它们会根据序列的长度不断重复。

有了这个认识，你只需对之前使用的算法进行最小程度的修改：

```python
def generate_following_values_for_predefined(predefined_values,
                                             current_value,
                                             sequence_length):
    result = []
    current_pos = predefined_values.index(current_value)
    while sequence_length > 0:
        result.append(current_value)
        current_value, current_pos = next_cyclic(predefined_values,
                                                 current_pos)
        sequence_length -= 1
    return result
```

这个函数旨在允许列表在向前方向上进行循环遍历，即在最后一个元素之后重新从开头开始：

```python
def next_cyclic(values, current_pos):
    next_pos = (current_pos + 1) % len(values)
    return values[next_pos], next_pos
```

### 验证

为了跟踪完成情况，你使用参数化测试，其中一项测试从星期五开始，生成八个值：

```python
@pytest.mark.parametrize("start_value, sequence_length, expected",
                         [(1, 7, [1, 2, 3, 4, 5, 6, 7]),
                          (5, 4, [5, 6, 7, 8])])
def test_generate_following_values(start_value, sequence_length, expected):
    result = generate_following_values(start_value, sequence_length)
    assert result == expected

def predefined_values():
    return ["星期一", "星期二", "星期三", "星期四",
            "星期五", "星期六", "星期日"]

@pytest.mark.parametrize("predefined_values, current_value, "
                         "sequence_length, expected",
                         [(predefined_values(), "星期一", 3,
                           ["星期一", "星期二", "星期三"]),
                          (predefined_values(), "星期五", 8,
                           ["星期五", "星期六", "星期日", "星期一",
                            "星期二", "星期三", "星期四",
                            "星期五"])])
def test_generate_following_values_for_predefined(predefined_values, current_value,
                                                  sequence_length,
                                                  expected):
    result = generate_following_values_for_predefined(predefined_values,
                                                      current_value,
                                                      sequence_length)
    assert result == expected
```

## 5.3.14 解决方案 14：基于栈的队列 (★★✩✩✩)

你在引言中了解了栈和队列数据结构，并基于列表实现了一个队列。然后在练习 2 中，你自己实现了一个栈。现在要求你基于栈数据结构构建一个队列。

### 示例

请使用以下过程检查功能：

```python
def main():
    waiting_persons = Queue()
    waiting_persons.enqueue("Marcello")
    waiting_persons.enqueue("Michael")
    waiting_persons.enqueue("Karthi")
    while not waiting_persons.is_empty():
        if waiting_persons.peek() == "Michael":
```
