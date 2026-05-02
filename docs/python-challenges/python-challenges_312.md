# **尝试下一个数字**

board[row][col] = 0

**返回** False

**def** is_valid_position(board):

**返回** check_horizontally(board) **且** \

check_vertically(board) **且** \

check_boxes(board)

看到这个实现，即使不了解下面展示的辅助函数的细节，你可能已经开始怀疑这个变体是否真的最优。为什么？因为你在每一步都在检查整个游戏场地的有效性，更糟糕的是，这还是在结合回溯的情况下进行的！我稍后会详细讨论这一点。

让我们先考虑三个函数 `check_horizontally(board)`、`check_vertically(board)` 和 `check_boxes(board)`。你在第 6.3.9 节的练习 9 中实现了它们。为了完整性，这里再次展示它们：

**def** check_horizontally(board):

**对于** row **在** range(9) 范围内:

