# 闭合三角形

`values_with_loop.append(values[0])`

`side1 = values_with_loop[0: side_length]`

`side2 = values_with_loop[side_length - 1: side_length * 2 - 1]`

`side3 = values_with_loop[(side_length - 1) * 2: side_length * 3 - 2]`

`return` `compare_sum_of_sides(side1, side2, side3)`

## 第 5 章 基本数据结构：列表、集合和字典 验证

让我们用以下单元测试来检查实现：

```python
@pytest.mark.parametrize("values, expected",
                         [([1, 5, 3, 4, 2, 6], True),
                          ([1, 2, 3, 4, 5, 6], False),
                          ([2, 5, 9, 1, 6, 7, 3, 4, 8], True),
                          ([1, 2, 3, 4, 5, 6, 7, 8, 9], False)])
def test_is_magic_triangle(values, expected):
    result = is_magic_triangle(values)
    assert result == expected
```

## 替代算法

基于已经完成的泛化，可以省略提取子列表的步骤。因此，你再次使用位置计数器的思想，并在两个循环中遍历原始列表。外层循环代表当前边；在内层循环中，处理相应的位置。这里使用了两个技巧：

1.  变量 `pos` 模拟列表中的当前位置。新位置通过加 1 来确定。但是，你需要在列表末尾重新访问列表的第一个值，因此这里使用了取模运算。
2.  在累加完一条边的值之后，你必须后退一个位置，因为三角形一条边的结束值也是下一条边的起始值。

像往常一样，在方法开头添加一个健全性检查。这将防止你处理可能无效的数据组合。

```python
def is_magic_triangle_v2(values):
    if len(values) % 3 != 0:
        raise ValueError("Not a triangle: " + len(values))

    side_length = 1 + len(values) // 3
    pos = 0
    sum_of_sides = [0, 0, 0]

    for current_side in range(3):
        for _ in range(side_length):
            sum_of_sides[current_side] += values[pos]
```