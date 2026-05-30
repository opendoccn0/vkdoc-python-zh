# 创建所有组合

```python
solutions = {}

current_digit = digits[pos]

left = str(current_digit)

for expression, value in results.items():

    right = str(expression)

    solutions[left + "+" + right] = eval(left + "+" + right)
    solutions[left + "-" + right] = eval(left + "-" + right)
    solutions[left + right] = eval(left + right)

return solutions
```

## 验证

首先，编写一个单元测试来验证引言中展示的值，即输入 1 到 3，以及基于这些输入可以构建哪些组合。

```python
@pytest.mark.parametrize("digits, expected",

[([1, 2, 3],

{"12-3": 9,

"123": 123,

"1+2+3": 6,

"1+2-3": 0,

"1-2+3": 2,

"1-23": -22,

"1-2-3": -4,

"1+23": 24,

"12+3": 15})])

def test_all_combinations(digits, expected):

    result = find_all_combinations(digits)

    assert result == expected
```

此外，还需要验证结果为 100 时的功能。

```python
@pytest.mark.parametrize("digits, value, expected",

[([1, 2, 3, 4, 5, 6, 7, 8, 9], 100,

{"1+23-4+5+6+78-9",

"12+3+4+5-6-7+89",

"123-45-67+89",

"123+4-5+67-89",

"123-4-5-6-7+8-9",

"123+45-67+8-9",

"1+2+3-4+5+6+78+9",

"12+3-4+5+67+8+9",

"1+23-4+56+7+8+9",

"1+2+34-5+67-8+9",

"12-3-4+5-6+7+89"})])

def test_all_combinations_with_value(digits, value, expected):

    result = all_combinations_with_value(digits, value)

    assert result == expected
```

## 7.4.7 解法 7：水壶问题（★★★✩✩）

假设你有两个容量分别为 *m* 升和 *n* 升的水壶。不幸的是，这些水壶上没有标记或刻度来指示水位。挑战在于量出 *x* 升水，其中 *x* 小于 *m* 或 *n*。在过程结束时，一个水壶应装有 *x* 升水，另一个应为空。编写函数 `solve_water_jugs(size1, size2, desired_liters)`，在控制台上显示解法，如果成功则返回 `True`，否则返回 `False`。

### 示例

对于两个水壶，一个容量为 4 升，另一个容量为 3 升，你可以通过以下方式量出 2 升水：

| 状态 | 操作 |
| :--- | :--- |
| 水壶 1：0/水壶 2：0 | 两个水壶初始为空 |
| 水壶 1：4/水壶 2：0 | 装满水壶 1（非必要，但算法如此执行） |
| 水壶 1：4/水壶 2：3 | 装满水壶 2 |
| 水壶 1：0/水壶 2：3 | 倒空水壶 1 |
| 水壶 1：3/水壶 2：0 | 将水壶 2 倒入水壶 1 |
| 水壶 1：3/水壶 2：3 | 装满水壶 2 |
| 水壶 1：4/水壶 2：2 | 将水壶 2 倒入水壶 1 |
| 水壶 1：0/水壶 2：2 | 倒空水壶 1 |
| 已解决 | |

另一方面，用两个容量均为 4 升的水壶无法量出 2 升水。

### 算法

为了解决水壶问题，使用递归结合贪心算法。

在此，每个时间点都有以下可能的下一步操作：

• 完全倒空水壶 1。

• 完全倒空水壶 2。

• 完全装满水壶 1。

• 完全装满水壶 2。

• 将水壶 2 倒入水壶 1，直到源水壶为空或目标水壶满。

• 将水壶 1 倒入水壶 2，直到源水壶为空或目标水壶满。

逐步尝试这六种变体，直到其中一种成功。为此，每次都需要检查是否有一个水壶中有目标升数，且另一个水壶为空。

```python
def is_solved(current_jug1, current_jug2, desired_liters):

    return (current_jug1 == desired_liters and current_jug2 == 0) or \
           (current_jug2 == desired_liters and current_jug1 == 0)
```

由于尝试多种解法可能相当耗时，为了优化，需要记住已经尝试过的组合。这可以大幅加快计算速度，但如果将已计算过的水位建模为元组形式，实现起来只会稍微复杂一点。为了找到解法，从两个空水壶开始。

```python
def solve_water_jugs(size1, size2, desired_liters):

    return __solve_water_jugs_rec(size1, size2, desired_liters, 0, 0, {})

def __solve_water_jugs_rec(size1, size2, desired_liters,

                           current_jug1, current_jug2, already_tried):

    if is_solved(current_jug1, current_jug2, desired_liters):

        print("已解决 水壶 1:", current_jug1, " / 2:", current_jug2)
        return True

    key = (current_jug1, current_jug2)

    if key not in already_tried:

        already_tried[key] = True
```