# 将一列的所有值收集到一个列表中

`column_values = [board[row][x] for row in range(9)]`

如果未`all_desired_numbers(column_values)`:

返回`False`

返回`True`

## 第 7 章 高级递归

```python
def check_boxes(board):
    for y_box in range(3):
        for x_box in range(3):
            box_values = collect_box_values(board, y_box, x_box)
            if not all_desired_numbers(box_values):
                return False
    return True
```

以下辅助函数仍然起着重要作用：

```python
def collect_box_values(board, y_box, x_box):
    box_values = []
    for y in range(3):
        for x in range(3):
            real_y = y_box * 3 + y
            real_x = x_box * 3 + x
            box_values.append(board[real_y][real_x])
    return box_values

def all_desired_numbers(all_collected_values):
    relevant_values = list(all_collected_values)
```