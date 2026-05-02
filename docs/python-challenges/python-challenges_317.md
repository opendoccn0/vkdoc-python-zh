# 只有 1 到 9 吗？

**return** {1, 2, 3, 4, 5, 6, 7, 8, 9}.issuperset(values_set)

**def** remove_all_occurences(values, val):

**return** [value **for** value **in** values **if** value != val]

第 7 章 高级递归

**def** print_array(values):

**for** y **in** range(len(values)):

**for** x **in** range(len(values[y])):

**print**(values[y][x], end=" ")

**print**()

**验证**

用引言中的示例测试此实现：

**def** main():

board = [[1, 2, 0, 4, 5, 0, 7, 8, 9],

[0, 5, 6, 7, 0, 9, 0, 2, 3],

[7, 8, 0, 1, 2, 3, 4, 5, 6],

[2, 1, 4, 0, 6, 0, 8, 0, 7],

[3, 6, 0, 8, 9, 7, 2, 1, 4],

[0, 9, 7, 0, 1, 4, 3, 6, 0],

[5, 3, 1, 6, 0, 2, 9, 0, 8],

[6, 0, 2, 9, 7, 8, 5, 3, 1],

[9, 7, 0, 0, 3, 1, 6, 4, 2]]

**if** solve_sudoku(board):

**print**("已解决！")

print_array(board)

这将得到以下结果：

已解决！

1 2 3 4 5 6 7 8 9

4 5 6 7 8 9 1 2 3

7 8 9 1 2 3 4 5 6

2 1 4 3 6 5 8 9 7

3 6 5 8 9 7 2 1 4

8 9 7 2 1 4 3 6 5

5 3 1 6 4 2 9 7 8

6 4 2 9 7 8 5 3 1

9 7 8 5 3 1 6 4 2

第 7 章 高级递归

解决方案在零点几秒内就显示出来了。到目前为止，一切运行良好。但如果给定的游戏面板几乎没有任何数字，而是包含大量空单元格，会发生什么？

**更多空白的游戏面板** 当你尝试解决只有少量给定数字的游戏面板时，需要尝试多种可能性，并且会涉及大量的回溯。假设你想解决如下所示的游戏面板：

board2 = [

[6, 0, 2, 0, 5, 0, 0, 0, 0],

[0, 0, 0, 0, 0, 4, 0, 3, 0],

[0, 0, 0, 0, 0, 0, 0, 0, 0],

[4, 3, 0, 0, 0, 8, 0, 0, 0],

[0, 1, 0, 0, 0, 0, 2, 0, 0],

[0, 0, 0, 0, 0, 0, 7, 0, 0],

[5, 0, 0, 2, 7, 0, 0, 0, 0],

[0, 0, 0, 0, 0, 0, 0, 8, 1],

[0, 0, 0, 6, 0, 0, 0, 0, 0],

]

原则上，你的算法已经可以解决这个问题，但需要几分钟时间。

虽然这已经相当耗时，但你可能无法在这段时间内手动解出困难的谜题——而用计算机，它应该能更快。那么，你能改进什么呢？

**合理的优化**

**思路 1：检查的优化** 在每一步都检查整个游戏面板的有效性既不实用、不必要，也不高效。作为优化，你修改了检查方式，使其每次只检查单个列、行以及相关的宫格。为此，你首先稍微修改了函数 `is_valid_position()`，使其接收列和行作为参数：

**def** is_valid_position(board, row, col):

**return** check_single_horizontally(board, row) **and** \

check_single_vertically(board, col) **and** \

check_single_box(board, row, col)

第 7 章 高级递归

然后你创建了如下具体的测试方法：

**def** check_single_horizontally(board, row):

column_values = [board[row][col] **for** col **in** range(9)]

**return** all_desired_numbers(column_values)

**def** check_single_vertically(board, col):

row_values = [board[row][col] **for** row **in** range(9)]

**return** all_desired_numbers(row_values)

这一优化使得运行时间缩短到几秒——对于复杂的游戏面板，大约在 20 到 50 秒之间。这已经好多了，但性能还可以进一步提升。

**思路 2：更巧妙的测试** 如果你观察整个过程，会发现你尝试了所有数字——这有点违背常识。只使用潜在有效的路径，并提前检查当前数字在上下文中是否可用，不是更有意义吗？这样你就可以直接排除那些已经存在于某行、某列或某宫格中的数字。为此，你需要按如下方式修改检查，并将潜在数字作为参数传递。

**def** is_valid_position(board, row, col, num):

**return** check_num_not_in_column(board, col, num) **and** \

check_num_not_in_row(board, row, num) **and** \

check_num_not_in_box(board, row, col, num)

**def** check_num_not_in_column(board, col, num):

**for** row **in** range(9):

**if** board[row][col] == num:

**return** False

**return** True

**def** check_num_not_in_row(board, row, num):

**for** col **in** range(9):

**if** board[row][col] == num:

**return** False

**return** True

第 7 章 高级递归

**def** check_num_not_in_box(board, row, col, num):

adjusted_row = row // 3 * 3

adjusted_col = col // 3 * 3

**for** y **in** range(3):

**for** x **in** range(3):

**if** board[adjusted_row + y][adjusted_col + x] == num:

**return** False

**return** True

**思路 3：优化设置与检查的顺序** 最后，你修改了试错过程，使得只有在确定数字有效后，才将其放置到游戏面板上。

到目前为止，在 `solve_sudoku()` 函数的第 4 步中，你尝试了所有数字，如下所示：

**def** __solve_sudoku_helper(board, start_row, start_col):

...

solved = False

