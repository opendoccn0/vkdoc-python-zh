# 递归下降：2) + 3) 从左/右检查

`__all_palindrome_parts_rec_optimized_v3(input[1:], results)`

`__all_palindrome_parts_rec_optimized_v3(input[0:len(input) - 1], results)`

## 验证

测试时，使用以下输入，这些输入能正确运行：

```python
def input_and_expected():
    return [("BCDEDCB",
             {"BCDEDCB", "CDEDC", "DED"}),
            ("ABALOTTOLL",
             {"ABA", "LL", "LOTTOL", "OTTO", "TT"}),
            ("racecar",
             {"aceca", "cec", "racecar"})]

@pytest.mark.parametrize("input, expected",
                         input_and_expected())
def test_all_palindrome_parts_recs(input, expected):
    result = all_palindrome_parts_rec(input)
    assert result == expected

@pytest.mark.parametrize("input, expected",
                         input_and_expected())
def test_all_palindrome_parts_recs_optimized(input, expected):
    result = all_palindrome_parts_rec_optimized(input)
    assert result == expected
```

第 7 章 高级递归

```python
@pytest.mark.parametrize("input, expected",
                         input_and_expected())
def test_all_palindrome_parts_recs_optimized_v3(input, expected):
    result = all_palindrome_parts_rec_optimized_v3(input)
    assert result == expected
```

## 附加题：找出所有回文子串中最长的一个

这次对性能没有最高要求。

**算法** 计算出所有回文子串后，找出最长的一个只需遍历这些值，并使用 `len()` 找到最长的那个，如下所示：

```python
def longest_palindrome_part(input):
    all_palindrome_parts = all_palindrome_parts_rec(input)
    longest = ''
    for word in all_palindrome_parts:
        if len(word) > len(longest):
            longest = word
    return longest
```

## 验证

测试时，使用以下输入，这些输入能正确运行：

```python
@pytest.mark.parametrize("input, expected",
                         [("ABALOTTOLL", "LOTTOL"),
                          ("dreh_malam_herd", "dreh_malam_herd"),
                          ("abc_XYZYX_def", "_XYZYX_")])
def test_longest_palindrome(input, expected):
    longest = longest_palindrome_part(input)
    assert longest == expected
```

第 7 章 高级递归

## 7.4.9 解决方案 9：n 皇后问题（★★★✩✩）

在 n 皇后问题中，需要将 n 个皇后放置在一个 n × n 的棋盘上，使得任意两个皇后都不能按照国际象棋规则互相攻击——因此，其他皇后不能放在同一行、同一列或同一对角线上。为此，请扩展第 7.2.1 节中展示的解决方案，并实现函数 `is_valid_position(board, col, row)`。同时编写函数 `print_board(board)` 来显示棋盘，并将解决方案输出到控制台。

### 示例

对于一个 4 × 4 的棋盘，以下是其中一个解决方案，皇后用 Q 表示：

|   | Q |   |   |
|---|---|---|---|
|   |   |   | Q |
| Q |   |   |   |
|   |   | Q |   |

**算法** 让我们回顾并重复引言中介绍的算法。

你尝试将皇后逐个放置在不同的位置上。从第 0 行、第 0 列（左上角）开始放置第一个皇后。每次放置后，检查在垂直方向以及左上和右上对角线方向上，是否与已放置的皇后发生冲突。向下检查在逻辑上是不必要的，因为下方还没有放置任何皇后。毕竟，填充是从上到下进行的。由于你也是一行一行地处理，因此水平方向的检查也是不必要的。

如果位置有效，则移动到下一行，尝试从 0 到 n − 1 的所有位置。

重复此过程，直到最终将皇后放置在最后一行。如果在放置皇后时遇到问题，则使用回溯法：移除最后放置的皇后，并在下一个可能的位置重新尝试。如果到达行末仍未找到解决方案，则说明当前情况无效，必须重新放置前一个皇后。你可以看到，回溯有时会向上回退一行，在极端情况下会回退到第一行。

第 7 章 高级递归

让我们从简单的部分开始，即回顾引言，创建棋盘并调用函数来求解：

```python
def solve_n_queens(size):
    board = initialize_board(size)
```