# **开始递归求解**

solved = **solve_n_queens_helper**(board, 0)

**return** solved, board # (solved, board)

**def** initialize_board(size):

**return** [[' ' **for** col **in** range(size)] **for** row **in** range(size)]

现在，让我们回到使用递归和回溯法寻找解决方案的主要任务。如前所述，该算法逐行进行，然后尝试相应的列。

**def** solve_n_queens_helper(board, row):

max_row, max_col = get_dimension(board)

