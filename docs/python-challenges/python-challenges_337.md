# **开始递归求解**

solved = __**solve_n_queens_helper**(board, 0)

**return** solved, board

**def** initialize_board(size):

**return** [[' ' **for** col **in** range(size)] **for** row **in** range(size)]

为了模拟棋盘，你使用一个嵌套列表。Q 代表皇后，空格代表空位。为了使算法易于理解，你提取出下面两个函数：`place_queen()` 和 `remove_queen()`，用于放置和移除皇后：

**def** __solve_n_queens_helper(board, row):

max_row, max_col = get_dimension(board)

