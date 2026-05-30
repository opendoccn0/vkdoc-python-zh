# 下落

`values2dim[y][x] = values2dim[y - 1][x]`

`values2dim[y - 1][x] = blank_value(values2dim)`

```python
def is_blank(value):
    return value == 0
```

这个方法效果还不错，但不幸的是，对于以下特殊情况并不完全适用：

```
1 _
_ => 1
_ _
```

你发现缺少了传播机制，因此即使下方有空白位置，数字也不会继续一直下落到底。

作为下一个想法，你可以从顶部开始下落，但这也不是在所有情况下都有效！虽然使用此过程，之前有问题的案例

```
1 _
_ => _
_ 1
```

得到了解决，但现在第一个场景又出现了问题。这些问题在之前的变体中是不会出现的。

```
1 1
2 => _
_ 2
```

你现在知道，所讨论的两种变体都还不能完全正确地工作。

此外，关键在于使用正确的测试数据集来揭示这些特定的问题。

为了纠正这一点，你需要实现石头的持续下落，以便始终移动每列中的所有值。为此，使用 `while` 循环：

## 第 6 章 数组

```python
def fall_down(values2dim):
    max_y, max_x = get_dimension(values2dim)
    for x in range(max_x):
        for y in range(max_y - 1, 0, -1):
            current_y = y
```