# 将一行的所有值收集到一个列表中

`row_values = [board[row][x] **for** x **in** range(9)]`

**if not** `all_desired_numbers(row_values)`:

**return** `False`

**return** `True`

**def** `check_vertically(board)`:

**for** `x` **in** `range(9)`: