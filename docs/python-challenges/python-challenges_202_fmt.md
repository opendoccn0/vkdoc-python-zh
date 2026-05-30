# 实际的索引值

`real_y = y_box * 3 + y`

`real_x = x_box * 3 + x`

`box_values.append(board[real_y][real_x])`

`return` `box_values`

为了完成完整的数独检查，你需要通过逻辑与将这些值组合起来：

```python
def is_sudoku_valid(board):
    return check_horizontally(board) and \
           check_vertically(board) and \
           check_boxes(board)
```

## 第 6 章 数组

### 验证

首先，按照引言中所示定义数独游戏盘面，然后测试所有三种变体。

```python
def main():
    board = [[1, 2, 3, 4, 5, 6, 7, 8, 9],
             [4, 5, 6, 7, 8, 9, 1, 2, 3],
             [7, 8, 9, 1, 2, 3, 4, 5, 6],
             [2, 1, 4, 3, 6, 5, 8, 9, 7],
             [3, 6, 5, 8, 9, 7, 2, 1, 4],
             [8, 9, 7, 2, 1, 4, 3, 6, 5],
             [5, 3, 1, 6, 4, 2, 9, 7, 8],
             [6, 4, 2, 9, 7, 8, 5, 3, 1],
             [9, 7, 8, 5, 3, 1, 6, 4, 2], ]

    print("H: ", check_horizontally(board))
    print("V: ", check_vertically(board))
    print("B: ", check_boxes(board))
    print("S: ", is_sudoku_valid(board))
```

正如预期，你会得到四次结果值 `True`。

### 进阶

虽然能够检查一个完全填满数字的数独盘面是否有效很不错，但能够预测一个带有空缺（即仍有缺失数字）的盘面是否能产生有效解则更佳。如果你想开发一个解决数独谜题的算法，这一点尤其重要。

### 示例

基于上面给出的有效数独盘面示例，我随机删除了一些位置的数字。这当然会得到一个有效的解。

## 第 6 章 数组

### 算法

如果以前面的实现为基础，检查一个部分填充的盘面是否有效是相当容易的。首先，你需要对空白字段进行建模。在这种情况下，值 `0` 是一个不错的选择。基于此，你可以保持水平、垂直和宫格内收集值的实现不变。你只需要稍微修改最终检查是否包含所有 `1` 到 `9` 的数字的逻辑。首先，从收集到的值中移除值 `0`（如果有的话）。然后，确保没有重复项。最后，检查收集到的值是否是 `1` 到 `9` 的子集。

```python
def all_desired_numbers(all_collected_values):
```