# 交换

`values2dim[top_idx][x] = bottom_value`

`values2dim[bottom_idx][x] = top_value`

`top_idx += 1`

`bottom_idx -= 1`

## 第 6 章 数组

以下是用于确定二维数组维度的函数，该函数能针对嵌套列表和 NumPy 数组都返回正确数据，此处再次列出以供参考：

```python
def get_dimension(values2dim):
    if isinstance(values2dim, list):
        return (len(values2dim), len(values2dim[0]))
    if isinstance(values2dim, np.ndarray):
        return values2dim.shape
    raise ValueError("unsupported type", type(values2dim))
```

### 改进后的算法

实际上，翻转操作的实现可以稍微简化。在这两种情况下，步数都可以直接计算得出：即 `width/2` 或 `height/2`。对于奇数长度，中间元素不被考虑，从而实现正确的翻转。

基于以上初步考虑，下面以水平翻转为例，给出使用 `for` 循环的实现。在此过程中，我们使用了引言中开发的辅助方法 `swap()` 来交换两个元素。

```python
def flip_horizontally_v2(values2dim):
    max_y, max_x = get_dimension(values2dim)
    for y in range(max_y):
        row = values2dim[y]
        for x in range(max_x // 2):
            swap(row, x, max_x - x - 1)
```

### 优化后的算法（仅适用于列表）

虽然到目前为止展示的解决方案都是在单个元素层面进行交换，但对于垂直翻转，你可以通过重新分配整行来获益。这在复杂度和工作量方面，以及源代码的数量方面都显著更简单，同时也极大地提高了可理解性。

```python
def flip_vertically_just_for_lists(values2dim):
    max_y, _ = get_dimension(values2dim)
    for y in range(max_y // 2):
        swap(values2dim, y, max_y - y - 1)
```

## 第 6 章 数组

### 提示：局限性

此优化不适用于 NumPy 数组，因为 NumPy 数组纯粹在连续的内存块上操作。你可以逐行读取其中的数据，但不能相互交换这些行的引用。另一方面，你可以使用 `reshape()` 快速将一个 4 × 4 的数组转换为 2 × 8 或 8 × 2 的数组。

### 验证

为了测试功能，使用引言示例中的输入，这些输入能展示正确的操作：

```python
def test_flip_horizontally():
    hori_values = [[1, 2, 3],
                   [4, 5, 6],
                   [7, 8, 9]]
    flip_horizontally(hori_values)
    expected = [[3, 2, 1],
                [6, 5, 4],
                [9, 8, 7]]
    assert hori_values == expected

def test_flip_vertically():
    vert_values = [[1, 1, 4, 4],
                   [2, 2, 5, 5],
                   [3, 3, 6, 6]]
    flip_vertically(vert_values)
    expected = [[3, 3, 6, 6],
                [2, 2, 5, 5],
                [1, 1, 4, 4]]
    assert vert_values == expected
```

## 第 6 章 数组

另外两个函数的测试方式与前面完全相同，因此此处不再展示相关的测试函数。

### 6.3.3 解法 3：回文（★★✩✩✩）

编写函数 `is_palindrome(values)`，用于检查一个字符串数组中的值是否构成回文。

#### 示例

| 输入 | 结果 |
| :--- | :--- |
| `["One", "test", " – ", "test", "One"]` | `true` |
| `["Max", "Mike", "Mike", "Max"]` | `true` |
| `["tim", "tom", "Mike", "Max"]` | `False` |

#### 算法

回文检查可以很容易地用递归方式表达。同样，使用两个位置指针，它们初始时分别位于数组的开头和结尾。检查这两个指针所引用的值是否相同。如果相同，则继续递归检查，并在每次递归步骤中，将两个指针都向中间移动一个位置，直到指针重叠。

```python
def is_palindrome_rec(values):
    return is_palindrome_rec_in_range(values, 0, len(values) - 1)

def is_palindrome_rec_in_range(values, left, right):
```