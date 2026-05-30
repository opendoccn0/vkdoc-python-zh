# 下落

`values2dim[current_y][x] = values2dim[current_y - 1][x]`

`values2dim[current_y - 1][x] = blank_value(values2dim)`

`current_y += 1`

## 验证

让我们将之前删除操作得到的结果作为下落的起点：

```python
def test_fall_down():
    values2dim = [[0, 1, 3, 3, 0, 0],
                  [0, 1, 0, 0, 0, 0],
                  [0, 0, 3, 3, 0, 0],
                  [0, 0, 0, 3, 3, 4],
                  [0, 0, 3, 0, 0, 0]]
    fall_down(values2dim)
    expected_board = [[0, 0, 0, 0, 0, 0],
                      [0, 0, 0, 0, 0, 0],
                      [0, 0, 3, 3, 0, 0],
                      [0, 1, 3, 3, 0, 0],
                      [0, 1, 3, 3, 3, 4]]
    assert values2dim == expected_board
```

## 整体验证

要体验所有函数协同工作的效果，请使用之前用于删除操作的示例：

第 6 章 数组

```python
def main():
    example_board = [[1, 1, 1, 2, 4, 4, 3],
                     [1, 1, 3, 4, 2, 4, 3],
                     [1, 3, 1, 1, 2, 2, 3]]
    print_array(example_board)
    while erase_chains(example_board):
        print("---------------------------------")
        fall_down(example_board)
        print_array(example_board)
```

使用引言中开发的以下辅助函数 `print_array(values)`：

```python
def print_array(values2dim):
    max_y, max_x = get_dimension(values2dim)
    for y in range(max_y):
        for x in range(max_x):
            value = values2dim[y][x]
            print(str(value) + " ", end='')
        print()
```

得到预期的输出：

```
1 1 1 2 4 4 3
1 1 3 4 2 4 3
1 3 1 1 2 2 3
0 0 0 0 0 0 0
0 0 0 4 4 4 0
0 3 3 1 2 4 0
0 0 0 0 0 0 0
0 0 0 0 0 0 0
0 3 3 1 2 4 0
```

第 6 章 数组

## 修改为字符

现在让我们更进一步，使用字母作为数字的替代来进行建模。你在一个预先准备好的字母数组上执行操作，这样可以很好地观察到不同的删除和迭代过程。但是，你必须适当地调整某些针对 `str` 类型的函数（参见下面的实用提示）。按照注释的指示，将以下几行添加到上述 `main()` 函数中：