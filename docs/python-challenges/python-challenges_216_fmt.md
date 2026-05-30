# 向 4 个方向递归下降

```python
for dir in Direction:
    dy, dx = dir.value
    flood_fill_with_pattern(values2dim, x + dx, y + dy, pattern)
```

```python
class Direction(Enum):
    UP = (-1, 0)
    DOWN = (1, 0)
    LEFT = (0, -1)
    RIGHT = (0, 1)
```

现在，我们根据当前位置相对于游戏区域数组的宽度或高度，使用简单的模运算来确定填充字符：

```python
def find_fill_char(y, x, pattern):
    max_y, max_x = get_dimension(pattern)
    return pattern[y % max_y][x % max_x]
```

## 第 6 章 数组

### 验证

与之前类似，我们希望使用前面展示的图案来填充引言中给出的带分隔符的数组。因此，我们提供生成图案的函数：

```python
def generate_pattern():
    return [list(".|."),
            list("-*-"),
            list(".|.")]
```

```python
def generate_big_world():
    return [[" ", " ", " ", " ", " ", " ", "x", " ", " "],
            [" ", " ", " ", " ", "#", " ", " ", "#", " "],
            [" ", " ", " ", "#", "#", "#", " ", " ", "#"],
            ["#", " ", " ", "#", "#", "#", " ", " ", "#"],
            ["#", " ", " ", " ", "#", " ", " ", " ", "#"],
            [" ", "#", " ", "#", " ", " ", " ", "#", " "],
            [" ", " ", "#", " ", " ", " ", "#", " ", " "]]
```

为了测试，我们生成初始图案并调用带图案的泛洪填充：

```python
>>> world = generate_big_world()
>>> flood_fill_with_pattern(world, 1, 1, generate_pattern())
```

为了控制目的，我们现在打印出数组。这样你就可以检查使用相应图案的填充结果。

```python
>>> print_array(world)
.|..|.x
-*--#--#
.|.###.|#
#|.###.|#
#*--#--*#
#.#|..#
#.|.#
```

```python
def print_array(values2dim):
    max_y, max_x = get_dimension(values2dim)
    for y in range(max_y):
        for x in range(max_x):
            value = values2dim[y][x]
            print(str(value) + " ", end='')
        print()
```

### 6.3.11 解决方案 11：数组最小值和最大值 (★★✩✩✩)

#### 解决方案 11a：最小值和最大值 (★✩✩✩✩)

编写两个函数 `find_min(values)` 和 `find_max(values)`，它们使用自行实现的搜索来查找给定非空数组的最小值和最大值，从而避免使用像 `min()` 和 `sort()` 这样的内置函数。:-)

**示例**

**输入**

**最小值 最大值**

`[2, 3, 4, 5, 6, 7, 8, 9, 1, 10]` 1

**算法** 从头开始遍历数组。在两种情况下，都假设第一个元素是最小值或最大值。从前往后遍历数组，寻找更小或更大的元素。如果找到这样的候选元素，则重新赋值最小值或最大值。

```python
def find_min(values):
    if len(values) == 0:
        raise ValueError("find_min not supported for empty input")
    min = values[0]
    for i in range(1, len(values)):
        if values[i] < min:
            min = values[i]
    return min
```

```python
def find_max(values):
    if len(values) == 0:
        raise ValueError("find_max not supported for empty input")
    max = values[0]
    for i in range(1, len(values)):
        if values[i] > max:
            max = values[i]
    return max
```

由于非空输出数组的边界条件，你总是可以从第一个元素开始作为最小值或最大值。

#### 解决方案 11b：最小值和最大值位置 (★★✩✩✩)

实现两个辅助函数 `find_min_pos(values, start, end)` 和 `find_max_pos(values, start, end)`，它们分别查找并返回最小值和最大值的位置。同样，假设数组非空，并且额外指定了左右边界的索引范围。如果最小值或最大值有多个相同的值，则应返回第一个出现的位置。

为了分别查找最小值和最大值，编写两个函数 `find_min_by_pos(values, start, end)` 和 `find_max_by_pos(values, start, end)`，它们使用上述辅助函数。

**示例**

| 方法 | 输入 | 范围 | 结果 | 位置 |
| :--- | :--- | :--- | :--- | :--- |
| `find_min_xyz()` | `[5, 3, 4, 2, 6, 7, 8, 9, 1, 10]` | 0, 10 | | |
| `find_min_xyz()` | `[5, 3, 4, 2, 6, 7, 8, 9, 1, 10]` | 0, 7 | | |
| `find_min_xyz()` | `[5, 3, 4, 2, 6, 7, 8, 9, 1, 10]` | 2, 7 | | |
| `find_max_xyz()` | `[1, 22, 3, 4, 5, 10, 7, 8, 9, 49]` | 0, 10 | | |
| `find_max_xyz()` | `[1, 22, 3, 4, 5, 10, 7, 8, 9, 49]` | 0, 7 | | |
| `find_max_xyz()` | `[1, 22, 3, 4, 5, 10, 7, 8, 9, 49]` | 2, 7 | | |

**算法** 基于已确定的最小值或最大值的位置，可以轻松实现相应元素的返回：

```python
def find_min_by_pos(values, start, end):
    min_pos = find_min_pos(values, start, end)
    return values[min_pos]
```

```python
def find_max_by_pos(values, start, end):
    max_pos = find_max_pos(values, start, end)
    return values[max_pos]
```

要完成该过程，你还需要确定最小值和最大值的位置。为此，请按以下步骤操作：要找到最小值和最大值各自的位置，遍历所有元素，与当前的最小值或最大值进行比较，如果值更小或更大，则更新位置。

```python
def find_min_pos(values, start, end):
    if len(values) == 0:
        raise ValueError("find_min_pos not supported for empty input")
    if start < 0 or start > end or end > len(values):
        raise ValueError("invalid range")
    min_pos = start
    for i in range(start + 1, end):
        if values[i] < values[min_pos]:
            min_pos = i
    return min_pos
```

```python
def find_max_pos(values, start, end):
    if len(values) == 0:
        raise ValueError("find_max_pos not supported for empty input")
    if start < 0 or start > end or end > len(values):
        raise ValueError("invalid range")
    max_pos = start
```

# 第 6 章 数组

## 验证

像往常一样，使用引言中的输入来测试功能：

```python
def test_find_min_and_max():
    values = [ 2, 3, 4, 5, 6, 7, 8, 9, 1, 10 ]
    assert find_min(values) == 1
    assert find_max(values) == 10

@pytest.mark.parametrize("lower, upper, expected_pos, expected_value",
                         [(0, 10, 8, 1), (2, 7, 3, 2), (0, 7, 3, 2)])
def test_find_min_pos(lower, upper, expected_pos, expected_value):
    values = [ 5, 3, 4, 2, 6, 7, 8, 9, 1, 10 ]
    result_pos = find_min_pos(values, lower, upper)
    assert result_pos == expected_pos
    assert values[result_pos] == expected_value

@pytest.mark.parametrize("lower, upper, expected_pos, expected_value",
                         [(0, 10, 9, 49), (2, 7, 5, 10), (0, 7, 1, 22)])
def test_find_max_pos(lower, upper, expected_pos, expected_value):
    values = [ 1, 22, 3, 4, 5, 10, 7, 8, 9, 49 ]
    result_pos = find_max_pos(values, lower, upper)
    assert result_pos == expected_pos
    assert values[result_pos] == expected_value
```

## 6.3.12 解法 12：数组分割（★★★✩✩）

假设你有一个由任意整数组成的数组（或列表）。必须重新排列该数据结构，使得所有小于某个特殊参考值的值都放在左侧。所有大于或等于参考值的值都放在右侧。子范围内的顺序无关紧要，可以变化。

### 示例

| 输入 | 参考元素 | 示例结果 |
| :--- | :--- | :--- |
| `[4, 7, 1, 20]` | `9` | `[1, 4, 7, 9, 20]` |
| `[3, 5, 2]` | `7` | `[2, 3, 5, 7]` |
| `[2, 14, 10, 1, 11, 12, 3, 4]` | `7` | `[2, 1, 3, 4, 7, 14, 10, 11, 12]` |
| `[3, 5, 7, 1, 11, 13, 17, 19]` | `11` | `[1, 3, 5, 7, 11, 11, 13, 17, 19]` |

### 解法 12a：数组分割（★★✩✩✩）

编写函数 `array_split(values, reference_element)` 来实现上述功能。在本练习的第一部分中，允许创建新的数据结构，例如列表。

**算法** 要根据参考值将数组分割成两个部分，一部分的值小于参考值，另一部分的值大于或等于参考值，你需要定义两个结果列表，分别命名为 `lesser` 和 `bigger_or_equal`。然后，遍历数组。

根据当前元素与参考元素的比较结果，将元素填充到两个列表之一。最后，你只需要将这两个列表和参考元素合并成一个结果列表。

```python
def array_split(values, reference_element):
    lesser = []
    bigger_or_equal = []
    for current in values:
        if current < reference_element:
            lesser.append(current)
        else:
            bigger_or_equal.append(current)
    return lesser + [reference_element] + bigger_or_equal
```

**Pythonic 算法** 在所示的解法中，带有 `if` 和 `else` 的 `for` 循环在风格上有些令人不适。使用列表推导式，可以更优雅地实现如下。不过，这种替代方案会遍历列表两次。

```python
def array_split_nicer(values, reference_element):
    lesser = [value for value in values
              if value < reference_element]
    bigger_or_equal = [value for value in values
                       if value >= reference_element]
    return lesser + [reference_element] + bigger_or_equal
```

### 解法 12b：原地数组分割（★★★✩✩）

编写函数 `array_split_inplace(values, reference_element)`，在源数组内部（即原地）实现所述功能。明确不希望创建新的数据结构。为了能将参考元素包含在结果中，允许为结果创建一次数组。由于必须返回该结果，因此允许原地函数返回一个值；实际上，这里它只是部分地原地操作。

**算法** 在完成更简单的版本（这能加深你对过程的理解）之后，尝试挑战原地版本吧！这里你不能使用辅助数据结构。相反，你需要通过多次交换元素来实现逻辑。两个位置标记指示哪些元素需要交换。第一个位置标记从开头开始，只要遇到比参考元素小的值，就递增。对于上半部分的位置标记，也做同样的操作。只要值大于或等于参考元素，就递减该位置。最后，交换找到的索引位置上的两个值，但前提是位置标记尚未交叉。当它们交叉时，就找不到不匹配的元素了。最后要做的是，根据重新排列后的值，将参考元素插入到正确的位置。如果较高元素序列为空，则需要特别小心。

```python
def array_split_inplace(values, reference_element):
    low = 0
    high = len(values) - 1
    while low < high:
        while low < high and values[low] < reference_element:
            low += 1
        while high > low and values[high] >= reference_element:
            high -= 1
        if low < high:
            swap(values, low, high)
    if len(values[high + 1:]) == 0:
        return values[:high + 1] + [reference_element]
    else:
        return values[:high] + [reference_element] + values[high:]
```

### 解法 12c：数组分割快速排序分区（★★★✩✩）

对于快速排序，你需要一个类似于刚才开发的分区功能。不过，通常使用数组最前面的元素作为参考元素。

基于之前两个使用显式参考元素的实现，你的任务是创建相应的替代方案，例如函数 `array_split_qs(values)` 和 `array_split_qs_inplace(values)`。

#### 示例

| 输入 | 参考元素 | 示例结果 |
| :--- | :--- | :--- |
| `[9, 4, 7, 1, 20]` | `9` | `[1, 4, 7, 9, 20]` |
| `[7, 3, 5, 2]` | `7` | `[2, 3, 5, 7]` |
| `[7, 2, 14, 10, 1, 11, 12, 3, 4]` | `7` | `[2, 1, 3, 4, 7, 14, 10, 11, 12]` |
| `[11, 3, 5, 7, 1, 11, 13, 17, 19]` | `11` | `[1, 3, 5, 7, 11, 11, 13, 17, 19]` |

**算法 1** 当位置 0 的元素作为参考元素时，实现中只需考虑这一点。因此，处理从索引 1 开始。

```python
def array_split_qs(values):
    reference_value = values[0]
    lesser = [values[i] for i in range(1, len(values))
              if values[i] < reference_value]
```


`bigger_or_equal = [values[i] for i in range(1, len(values)) if values[i] >= reference_value]`

`return lesser + [reference_value] + bigger_or_equal`

**算法 2** 原地变体同样使用两个位置标记，并在必要时多次交换元素。只要位置标记尚未交叉，就重复此过程。在这种特定情况下，你再也找不到不合适的元素了。最后要做的是，将参考元素从位置 0 移动到交叉点（即匹配的位置）。

```python
def array_split_qs_inplace(values):
    reference_value = values[0]
    low = 1
    high = len(values) - 1
    while low < high:
        while values[low] < reference_value and low < high:
            low += 1
        while values[high] >= reference_value and high >= low:
            high -= 1
        if low < high:
            swap(values, low, high)
```
