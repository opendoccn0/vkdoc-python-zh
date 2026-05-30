# 操作

```python
results.append(values2dim[pos_y][pos_x])

dx, dy = dir.value

if is_outside(pos_x + dx, pos_y + dy, min_x, max_x, min_y, max_y):
    if dir == Direction.RIGHT:
        min_y += 1
    if dir == Direction.DOWN:
        max_x -= 1
    if dir == Direction.LEFT:
        max_y -= 1
    if dir == Direction.UP:
        min_x += 1

dir = dir.next()
dx, dy = dir.value
pos_x += dx
pos_y += dy
steps += 1

return results
```

```python
def is_outside(x, y, min_x, max_x, min_y, max_y):
    return x < min_x or x >= max_x or y < min_y or y >= max_y
```

## 验证

检查你的算法及其优化变体是否真的能针对上述示例的输入，在数组或嵌套列表上执行预期的遍历：

```python
def values_and_expected():
    return [([["A", "B", "C", "D"],
              ["J", "K", "L", "E"],
              ["I", "H", "G", "F"]],
             list("ABCDEFGHIJKL")),
            ([[1, 2, 3, 4],
              [12, 13, 14, 5],
              [11, 16, 15, 6],
              [10, 9, 8, 7]],
             [1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15, 16])]

@pytest.mark.parametrize("values, expected", values_and_expected())
def test_spiral_traversal(values, expected):
    result = spiral_traversal(values)
    assert result == expected

@pytest.mark.parametrize("values, expected", values_and_expected())
def test_spiral_traversal_optimized(values, expected):
    result = spiral_traversal_optimized(values)
    assert result == expected
```

# 6.3.8 解法 8：数组加一（★★✩✩✩）

考虑一个由数字组成的数组或列表，这些数字代表一个十进制数的各位数字。编写函数 `add_one(digits)`，该函数执行加 1 操作，并且只允许使用数组作为数据结构。

## 示例

| 输入 | 结果 |
| :--- | :--- |
| `[1, 3, 2, 4]` | `[1, 3, 2, 5]` |
| `[1, 4, 8, 9]` | `[1, 4, 9, 0]` |
| `[9, 9, 9, 9]` | `[1, 0, 0, 0, 0]` |

## 算法

你可能还记得学生时代的方法，采用面向数字的处理方式：从后向前遍历这些值，然后将上一次加法产生的进位值加到相应的数字上。最初，你假设存在一个进位。如果再次达到值 10，则必须进一步传播进位。在进位传播到最前面的特殊情况下，数组必须增加一个位置来容纳新的前导 1。

```python
def add_one(digits):
    if len(digits) == 0:
        raise ValueError("必须是一个有效的非空数组/列表")

    result = []
```