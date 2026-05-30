# 复制

`values2dim[ro_y][ro_x] = lo`

`values2dim[ru_y][ru_x] = ro`

`values2dim[lu_y][lu_x] = ru`

`values2dim[lo_y][lo_x] = lu`

`offset += 1`

或者，你可以省略辅助变量，只缓存左上角位置的值。然而，复制会变得有些棘手，因为实现中的顺序必须完全相反。这种环形交换的变体由函数 `rotate_elements()` 实现。依我之见，前一种变体更易于理解。

```python
def rotate_inplace_v2(values2dim):
    side_length, _ = get_dimension(values2dim)
    start = 0
    while side_length > 0:
        for i in range(side_length):
            rotate_elements(values2dim, start, side_length, i)
        side_length = side_length - 2
        start += 1

def rotate_elements(values2dim, start, len, i):
    end = start + len - 1
    tmp = values2dim[start][start + i]
    values2dim[start][start + i] = values2dim[end - i][start]
    values2dim[end - i][start] = values2dim[end][end - i]
    values2dim[end][end - i] = values2dim[start + i][end]
    values2dim[start + i][end] = tmp
```

## 第 6 章 数组

### 解法 4b：递归法（★★★✩✩）

编写递归函数 `rotate_inplace_recursive(values2dim)` 来实现所需的顺时针 90 度旋转。

**算法** 你已经看到，你逐层旋转，从外层向内层进行。这显然适合递归解法：

```python
def rotate_inplace_recursive(values2dim):
    _, max_x = get_dimension(values2dim)
    __rotate_inplace_recursive_helper(values2dim, 0, max_x - 1)
```

*层复制* 部分与之前相同。递归调用仅替换了 `while` 循环。

```python
def __rotate_inplace_recursive_helper(values2dim, left, right):
    if left >= right:
        return
    current_width = right - left
    for i in range(current_width):
        lo = values2dim[left + i][left]
        ro = values2dim[right][left + i]
        ru = values2dim[right - i][right]
        lu = values2dim[left][right - i]
        values2dim[left + i][left] = ro
        values2dim[right][left + i] = ru
        values2dim[right - i][right] = lu
        values2dim[left][right - i] = lo
    __rotate_inplace_recursive_helper(values2dim, left + 1, right - 1)
```

### 验证

你定义开头所示的二维数组。然后执行旋转并将结果与期望值进行比较。

```python
def test_rotation():
    values = [['1', '2', '3', '4', '5', '6'],
              ['J', 'K', 'L', 'M', 'N', '7'],
              ['I', 'V', 'W', 'X', 'O', '8'],
              ['H', 'U', 'Z', 'Y', 'P', '9'],
              ['G', 'T', 'S', 'R', 'Q', '0'],
              ['F', 'E', 'D', 'C', 'B', 'A']]
    rotate_inplace(values)
    expected = [to_list("F G H I J 1"),
                to_list("E T U V K 2"),
                to_list("D S Z W L 3"),
                to_list("C R Y X M 4"),
                to_list("B Q P O N 5"),
```