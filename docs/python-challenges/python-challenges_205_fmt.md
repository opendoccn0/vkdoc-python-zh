# 仅包含 1 到 9？

`one_to_nine = {1, 2, 3, 4, 5, 6, 7, 8, 9}`

`return one_to_nine.issuperset(values_set)`

`def remove_all_occurences(values, item):`

`return list(filter(lambda x: x != item, values))`

压轴好戏来了。这个函数既适用于完全填满的数独谜题，也适用于包含空白的谜题！

## 第 6 章 数组

### 验证

再次，按照之前所示，定义带有空白的数独盘面。之后，检查一个稍作修改的盘面，其中第一行第三列插入了值 2。

因此，该盘面变为无效。

```python
def create_initialized_board():
    return [[1, 2, 0, 4, 5, 0, 7, 8, 9],
            [0, 5, 6, 7, 0, 9, 0, 2, 3],
            [7, 8, 0, 1, 2, 3, 4, 5, 6],
            [2, 1, 4, 0, 6, 0, 8, 0, 7],
            [3, 6, 0, 8, 9, 7, 2, 1, 4],
            [0, 9, 7, 0, 1, 4, 3, 6, 0],
            [5, 3, 1, 6, 0, 2, 9, 0, 8],
            [6, 0, 2, 9, 7, 8, 5, 3, 1],
            [9, 7, 0, 0, 3, 1, 6, 4, 2]]
```

```python
def test_is_sudoku_valid():
    board = create_initialized_board()
    is_valid_sudoku = is_sudoku_valid(board)
    assert is_valid_sudoku is True
```

```python
def test_is_sudoku_valid_for_invalid_board():
    board = create_initialized_board()
```