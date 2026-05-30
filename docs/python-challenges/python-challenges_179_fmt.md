# 交换

`values2dim[y][left_idx] = right_value`

`values2dim[y][right_idx] = left_value`

`left_idx += 1`

`right_idx -= 1`

现在让我们看看垂直翻转的相应实现：

```python
def flip_vertically(values2dim):
    max_y, max_x = get_dimension(values2dim)
    for x in range(max_x):
        top_idx = 0
        bottom_idx = max_y - 1
        while top_idx < bottom_idx:
            top_value = values2dim[top_idx][x]
            bottom_value = values2dim[bottom_idx][x]
```