# 技巧 2：边有重叠，结束字段 = 下一个开始字段

`pos -= 1`

`return` `sum_of_sides[0] == sum_of_sides[1]` `and` \
`sum_of_sides[1] == sum_of_sides[2]`

## 验证

验证使用与之前类似的单元测试进行，因此不再展示。

## 5.3.10 解决方案 10：出现频率最高的元素 (★★✩✩✩)

编写函数 `value_count(values)`，该函数确定一个直方图（即给定列表中数字的频率分布）。同时，编写函数 `sort_dict_by_value(dictionary)`，按值而不是按键对字典进行排序。这里实现的是降序排序，以便较小的值排在前面。

### 示例

**输入**

**结果**

**出现频率最高的元素**

`[1, 2, 3, 4, 4, 4, 3, 3, 2, 4]`

`{4=4, 3=3, 2=2, 1=1}`

`4=4`

`[1, 1, 1, 2, 2, 2, 3, 3, 3]`

`{1=3, 2=3, 3=3}`

根据查询，逻辑上所有元素都是

### 算法

基于输入值，你计算一个以频率值为值的字典作为直方图：

```python
def value_count(values):
    value_to_count = {}
    for elem in values:
        if elem not in value_to_count:
            value_to_count[elem] = 0
        value_to_count[elem] += 1
    return value_to_count
```

作为最后一步，你仍然需要按值对结果字典进行排序。方便的是，这可以通过 `sorted()` 并指定如何访问和反转值来实现。然而，这会返回一个值对列表，你可以使用 `dict()` 将其转换为字典。

```python
def sort_dict_by_value(dictionary):
    return dict(sorted(dictionary.items(), key=itemgetter(1),
                       reverse=True))
```

### 验证

像往常一样，使用引言中的值通过单元测试来检查你刚刚实现的功能：

```python
@pytest.mark.parametrize("values, expected",
                         [([1, 2, 3, 4, 4, 4, 3, 3, 2, 4],
                           {1: 1, 2: 2, 3: 3, 4: 4}),
                          ([1, 1, 1, 2, 2, 2, 3, 3, 3],
                           {1: 3, 2: 3, 3: 3})])
def test_value_count(values, expected):
    result = value_count(values)
    assert result == expected

@pytest.mark.parametrize("dictionary, expected",
                         [({1: 1, 2: 2, 3: 3, 4: 4},
                           {4: 4, 3: 3, 2: 2, 1: 1})])
def test_sort_dict_by_value(dictionary, expected):
    result = sort_dict_by_value(dictionary)
    assert result == expected
```

## 5.3.11 解决方案 11：数字加法 (★★★✩✩)

考虑两个要相加的十进制数。听起来很简单，但在这个任务中，数字有趣地表示为数字列表。编写函数 `list_add(values1, values2)`。同时，考虑存在溢出的特殊情况。

### 解决方案 11a：加法 (★★★✩✩)

在任务的第一部分，数字需要按照它们在列表中出现的顺序存储。

#### 示例

**输入 1**

**输入 2**

**结果**

`123 = [1, 2, 3]`

`456 = [4, 5, 6]`

`579 = [5, 7, 9]`

`927 = [9, 2, 7]`

`135 = [1, 3, 5]`

`1062 = [1, 0, 6, 2]`

#### 算法

从一个简化开始，即数字具有相同的位数。类似于在黑板上做加法，你从后往前逐位处理，并在每种情况下将数字相加。可能会有进位，你必须在随后的加法中考虑这个进位。如果在处理结束时（即对于你来说在最前面的位置）也有进位，你必须在结果的最前面位置加上值 1。参见图 5-1。

***图 5-1.** 带进位的加法示例*

你将此过程应用于两个数字列表，并从后往前遍历——起初仍然简化处理长度相等的列表，这避免了特殊处理。

```python
def list_add(values1, values2):
    result = []
    carry = 0
    for i in range(len(values1) - 1, -1, -1):
        sum = values1[i] + values2[i] + carry
        result.insert(0, sum % 10)
        carry = 1 if sum >= 10 else 0
```