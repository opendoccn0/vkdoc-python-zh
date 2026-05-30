# 每个宫格内的值

`box_values = collect_box_values(board, y_box, x_box)`

`if not` `all_desired_numbers(box_values)`:

`return` `False`

`return` `True`

在一个 3 x 3 宫格内提取数字的实现如下：

```python
def collect_box_values(board, y_box, x_box):
    box_values = []
```