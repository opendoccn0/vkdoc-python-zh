# 隐藏边界字段逻辑与转换

**def** to_bool_array(bombs):

width = len(bombs[0])

height = len(bombs)

result = [[False **for** _ **in** range(width + 2)] **for** _ **in** range(height + 2)]

**for** y **in** range(height):

**for** x **in** range(width):

**if** bombs[y][x] == '*':

result[y + 1][x + 1] = True

**return** result

**def** to_int_array(values):

width = len(values[0])

height = len(values)

result = [[0 **for** _ **in** range(width + 2)] **for** _ **in** range(height + 2)]

**for** y **in** range(height):

**for** x **in** range(width):

current_char = values[y][x]

**if** current_char == 'B':

result[y + 1][x + 1] = 9

**else**:

result[y + 1][x + 1] = int(current_char)

**return** result

**提示：测试中的可读性与可理解性**

这两个辅助函数使得测试用例的创建保持简单易懂。这增加了有人扩展测试的可能性。如果编写单元测试相当繁琐甚至困难，那么几乎没有人会费心去扩展它们。

第 6 章 数组

**解决方案 13c (**★★✩✩✩**)**

编写函数 `print_board(bombs, bomb_symbol, bomb_counts)`，使其能够以点和星号以及数字和 B 的形式显示棋盘。

**示例**

以下是上述大小为 16 × 7 的游戏区域，其中包含所有计算出的炸弹邻居值：

B B B 4 B B 3 B 4 B B 3 B 1 0 0

3 B B 5 B 3 3 B 4 B B 4 3 4 3 2

1 3 B 4 3 3 3 3 4 4 4 4 B B B B

2 3 3 B 2 B B 4 B B 3 B B 4 4 3

B B 3 2 3 4 B 6 B 4 4 B 5 3 4 B

3 4 B 3 3 B 4 B B 5 4 B 4 B B B

1 B 3 B B 3 B 4 B B B 2 3 B B 3

**算法** 对于渲染，你使用基于位置的处理。由于你想在此函数中实现基于布尔模型的输出，以及（如果传入）炸弹邻居数量的值，因此除了在 x 方向和 y 方向上嵌套的循环之外，还需要提供一些情况。

**def** print_board(bombs, bomb_symbol, solution):

**for** y **in** range(1, len(bombs) - 1):

**for** x **in** range(1, len(bombs[0]) - 1):

**if** bombs[y][x]:

**print**(bomb_symbol, end=" ")

**elif** solution **is not** None **and** len(solution) != 0:

**print**(solution[y][x], end=" ")

**else**:

**print**(".", end=" ")

**print**()

**print**()

第 6 章 数组

**验证**

让我们将这三个函数结合起来，体验其完整功能：

>>> **import** random

>>> **from enum import** Enum

>>> bombs = place_bombs_randomly(16, 7, 0.4)

>> print_board(bombs, '*', None)

. * * * * . * . * . * . * * . .

. . * . * * . . . * * * . . * *

. . * . . . * . * * * * . . . .

* . . * . . . * * * . * * . * .

. . * . * . . . . . . * * * . *

* . . . . * * * . . * . . * * .

* * * . * . * * * * . . . . . *

>>> solution = calc_bomb_count(bombs)

>>> print_board(bombs, 'B', solution)

1 B B B B 4 B 2 B 4 B 4 B B 3 2

1 4 B 6 B B 3 4 4 B B B 4 3 B B

1 3 B 4 3 3 B 4 B B B B 4 3 3 3

B 3 3 B 2 2 2 B B B 6 B B 4 B 2

2 3 B 3 B 3 4 4 4 3 4 B B B 5 B

B 5 3 4 3 B B B 4 3 B 3 4 B B 3

B B B 2 B 4 B B B B 2 1 1 2 3 B

**总结：你学到了什么**

就像字符串一样，数组是许多编程语言中的基本构建块。在 Python 中，列表通常更受青睐，因为该语言对数组的支持并不好。

然而，NumPy 是一个有效的替代方案，使用它可以轻松定义数组，并且与列表相比，它可以提供显著的性能提升。无论如何，避免棘手的“差一错误”很重要。在本章中，你创建了一些小的辅助函数，如果使用得当，这些函数可以使算法更易于理解。对于二维数组或嵌套列表，你学到了如何建模方向，以及这如何帮助用模式填充区域。更具挑战性的任务是螺旋遍历以及删除和填充宝石或扫雷游戏区域。

本章结束了对基本 Python 语言工具和数据结构的讨论。现在，你将转向更复杂的主题，并从递归的高级技术开始。

**第二部分**

**更高级和**

**棘手的主题**

**第 7 章**

**高级递归**

在本章中，你将探索递归的一些高级方面。你将从一个称为记忆化的优化技术开始。之后，你将研究回溯，这是一种依赖于试错并尝试可能解决方案的问题解决策略。虽然这在性能上不是最优的，但它可以使各种实现保持可理解性。

**7.1 记忆化**

在第 3 章中，你看到递归对于以可理解且优雅的方式描述许多算法和计算是可行的。然而，你也注意到递归有时会导致大量的自我调用，这可能会损害性能。

例如，这适用于计算斐波那契数或帕斯卡三角形。

如何克服这个问题？

为此，有一种有用的技术称为***记忆化***。它遵循与缓存或缓冲先前计算值相同的思路。它通过重用已计算的结果用于后续操作来避免多次执行。

**7.1.1 斐波那契数的记忆化**

方便的是，记忆化通常可以很容易地添加到现有算法中，并且只需要最少的修改。让我们对斐波那契数的计算进行此操作。

让我们简要回顾一下***斐波那契数***的递归定义：1，

*n* 1

*fib* *n* 1，

*n* 2

*fib*

*n* 1 *fib* *n* 2，

*n*

© Michael Inden 2022

M. Inden, *Python Challenges*, [`doi.org/10.1007/978-1-4842-7398-2_7`](https://doi.org/10.1007/978-1-4842-7398-2_7)

第 7 章 高级递归

Python 中的递归实现完全遵循数学定义：**def** fib_rec(n):

**if** n <= 0:

**raise** ValueError("n must be >= 1")

