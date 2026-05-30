# 回溯法，若无解

若未求解成功：

`__remove_queen(board, col, row)`

`col += 1`

返回 `solved`

为了提高可读性，你可以适当修改以下函数：

```python
def __placeQueen(board, col, row):
    if len(board) != row:
        raise ValueError("无效行" + str(row) + " 列: " + str(col))
    board.append(col)
```

```python
def __removeQueen(board, col, row):
    if board[row] != col:
        raise ValueError("无效列" + str(col) + " 行: " + str(row))
    board.remove(col)
```

检查布局是否有效的实现变得极其简化。对于垂直方向，只需检查列表中是否已包含相同的列。只有对角线的检查仍在单独的辅助方法中完成。

```python
def __is_valid_position(board, col, row, size):
    yfree = col not in board
    return yfree and __check_diagonally(board, col, row, size)
```

## 第 7 章 高级递归

同样，对于对角线，你可以应用以下技巧：位于对角线上的皇后，其 x 方向的差值必须等于 y 方向的差值。为此，只需从当前位置开始计算并比较坐标：

```
(x - 2, y - 2) X X (x + 2, y - 2)
\ /
(x - 1, y - 1) X X (x + 1, y - 1)
\ /
X
(x,y)
```

你可以按如下方式实现整个逻辑：

```python
def __check_diagonally(board, col, row, size):
    diag_lu_free = True
    diag_ru_free = True
    for y in range(row):
        x_pos_lu = col - (row - y)
        x_pos_ru = col + (row - y)
        if x_pos_lu >= 0:
            diag_lu_free = diag_lu_free and board[y] != x_pos_lu
        if x_pos_ru < size:
            diag_ru_free = diag_ru_free and board[y] != x_pos_ru
    return diag_ru_free and diag_lu_free
```

输出带有 `n × n` 个方格的风格化棋盘，需对新数据结构稍作调整：

```python
def print_board(board, size):
    line = "-" * (size * 2 + 1)
    print(line)
    for y in range(size):
        print("|", end='')
        for x in range(size):
            value = 'Q' if x == board[y] else ' '
            print(value, end='|')
        print("\n" + line)
```

## 验证

同样，对于两个棋盘，我们使用 `solve_n_queens()` 计算 n 皇后问题的解，该函数返回一个元组，形式为：一个布尔变量指示是否存在解，以及一个包含解的列表（如果存在）。然后将结果输出到控制台：

```python
def solve_and_print(size):
    solved_and_board = solve_n_queens(size)
    if solved_and_board[0]:
        print_board(solved_and_board[1], size)
```

```python
def main():
    solve_and_print(4)
    solve_and_print(8)
```

结果与之前相同，因此不再展示。

## 7.5 总结：你学到了什么

基础递归是一种非常棒的技术。当更深入地使用它时，你会发现简单递归除了优点之外，有时也会因为运行时间长而需要一些耐心。

在本章关于递归的高级内容中，你通过记忆化和回溯法极大地扩展了你的工具箱。记忆化可以提高性能，而回溯法有助于解决有趣且引人入胜的谜题，例如数独谜题或 n 皇后问题。它还可以用于寻找走出迷宫的道路。

既然你已经熟练掌握了递归，那么你已经做好了充分的准备，可以将你的知识扩展并应用于各种树算法。树是一种特殊、非常有帮助且令人兴奋的数据结构，适用于各种挑战。让我们开始吧。

# 第 8 章 二叉树

虽然 Python 提供了列表、集合和字典等丰富多样的实用数据结构，但遗憾的是，它没有直接包含树供使用。然而，树对于各种用例都很有帮助，因此是可取的。由于树的主题相当广泛，且不想超出本书的范围，我将主要讨论二叉树和二叉搜索树作为特例。

在更详细地研究树之前，我想提一下一些使用领域：

• 文件系统是分层结构的，可以建模为一棵树。这里，节点对应目录，叶子对应文件。

• 数学计算可以用树来表示。你将在后面的练习中探索这一点。

• 在数据库领域，B 树 1 用于高效存储和搜索。

• 在编译器构造中，你可以使用抽象语法树 (AST) 来表示源代码。2

## 8.1 引言

在本引言中，你将首先学习一些术语，然后简要探讨二叉树和二叉搜索树。之后，我将讨论树的遍历和一些性质。

最后，我将介绍三个在文本和作业中反复使用的树。

1 关于 B 树的更多信息，请查阅教科书或互联网。一个好的起点是以下页面：[www.geeksforgeeks.org/introduction-of-b-tree-2/](http://www.geeksforgeeks.org/introduction-of-b-tree-2/)

2 更准确地说，它用于表示源代码的抽象语法结构——而不是源代码本身。

© Michael Inden 2022

M. Inden, *Python 挑战*, [`doi.org/10.1007/978-1-4842-7398-2_8`](https://doi.org/10.1007/978-1-4842-7398-2_8)

### 8.1.1 结构、术语和使用示例

树允许对其中管理的数据进行结构化存储和高效访问。为此，***树*** 是严格分层的，并且像真实的树一样，没有分支会长回树干。分支点称为***节点***，并存储一个值。分支末端的节点称为***叶子***——那里也存储着值。连接分支的部分称为***边***。图 8-1 给出了初步印象。

***图 8-1.** 一棵带有一些节点和叶子的树*

该图说明树由分层组织的节点组成。它们从一个根节点开始（有趣的是，在计算机科学中，根节点位于顶部），分支成多个子节点，这些子节点又可以拥有任意数量的子节点。

因此，它们是父节点，并代表子树的根。每个节点恰好被另一个节点引用。

### 8.1.2 二叉树

二叉树是一种特殊的树，其中每个节点存储一个值，并且每个节点最多有两个后继节点，通常称为左节点和右节点。这种限制使得许多算法更容易表达。因此，二叉树在计算机科学中被广泛使用。它也是下面介绍的二叉搜索树的基础。

**自制二叉树** 可以通过一个名为 `BinaryTreeNode` 的类轻松实现二叉树：

```python
class BinaryTreeNode:
    def __init__(self, item):
        self.left = None
        self.right = None
        self.item = item

    def is_leaf(self):
        return self.left is None and self.right is None

    def __str__(self):
        return "BinaryTreeNode [item=%s, left=%s, right=%s]" % (self.item, self.left, self.right)
```

对于本书中的示例，你不需要将二叉树建模为一个名为 `BinaryTree` 的独立类，而是始终使用一个特殊节点作为上述 `BinaryTreeNode` 类型的根。然而，为了在你自己的、尤其是更复杂的业务应用中进一步简化处理，定义一个 `BinaryTree` 类是个好主意。在那里你还可以提供各种有用的功能。

### 8.1.3 有序二叉树：二叉搜索树

有时“二叉树”和“二叉搜索树”（简称 BST）这两个术语可以互换使用，但这并不正确。二叉搜索树确实是一种二叉树，但它具有额外的属性：节点根据其值进行排列。约束条件是根节点的值大于其左后继节点，且小于其右后继节点。此约束递归地应用于所有子树，如图 8-2 所示。因此，BST 不包含任何重复的值。

```
D
/ \
B   G
/ \ / \
A  C E  X
```

***图 8-2.** 一个包含字母的二叉搜索树示例*

在 BST 中搜索由于值的排序，在 BST 中搜索可以在对数时间内完成。为此，你实现了函数 `find(startNode, searchFor)`。根据值与当前节点值的比较结果，搜索在树的相应部分继续进行，直到找到该值。如果未找到，则返回 `None`。

```python
def find(current_node, search_for):
```