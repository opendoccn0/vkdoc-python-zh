# 从后向前运行并相加，检查进位

```python
overflow = 1

for current_digit in reversed(digits):
    current_digit += overflow
    overflow = 1 if current_digit >= 10 else 0
    result.insert(0, current_digit % 10)

if overflow == 1:
    result.insert(0, 1)

return result
```

在进位一直传播到最前面的特殊情况下，数组必须增加一个位置来容纳新的前导 1。

## 验证

为了检查你的实现，请使用引言示例中的三种值组合，它们涵盖了无传播、传播一位数字以及传播所有数字这三种主要情况。此外，再添加一个传播两位数字的测试用例。

```python
def values_and_expected():
    return [([1, 3, 2, 4], [1, 3, 2, 5]),
            ([1, 4, 8, 9], [1, 4, 9, 0]),
            ([1, 3, 9, 9], [1, 4, 0, 0]),
            ([9, 9, 9, 9], [1, 0, 0, 0, 0])]

@pytest.mark.parametrize("values, expected", values_and_expected())
def test_add_one(values, expected):
    result = add_one(values)
    assert result == expected
```

## 6.3.9 解法 9：数独检查器（★★★✩✩）

在这个挑战中，需要检查一个数独谜题是否为有效解。假设有一个 9 × 9 的整数数组。根据数独规则，每一行和每一列必须包含所有 1 到 9 的数字。此外，每个 3 × 3 的子数组中也必须依次出现所有 1 到 9 的数字。编写函数 `is_sudoku_valid(board)` 进行检查。

### 示例

以下是一个有效的解：

### 算法

在数独中，需要执行三种不同类型的检查。它们可以很好地划分到三个相应的函数中。首先是函数 `check_horizontally()` 和 `check_vertically()`，它们分别确保在水平方向和垂直方向上，每一行或每一列中所有 1 到 9 的数字都恰好出现一次。为了检查这一点，你将相应排列中的所有数字收集到一个列表中，并在函数 `all_desired_numbers()` 中比较它们是否包含所需的数字。

```python
def check_horizontally(board):
    for row in range(9):
```