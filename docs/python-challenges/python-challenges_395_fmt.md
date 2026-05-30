# 移除 H 下的叶子节点

`H = F.right`

`H.left = None`

`H.right = None`

第 8 章 二叉树

`TreeUtils.nice_print(F)`

`print("levelorder_is_complete?", levelorder_is_complete(F))`

```python
def create_completness_example_tree():
    F = BinaryTreeNode("F")
    TreeUtils.insert(F, "D")
    TreeUtils.insert(F, "H")
    TreeUtils.insert(F, "B")
    TreeUtils.insert(F, "E")
    TreeUtils.insert(F, "A")
    TreeUtils.insert(F, "C")
    TreeUtils.insert(F, "G")
    TreeUtils.insert(F, "I")
    return F
```

如果执行这个 `main()` 函数，你将得到预期的结果：

```
F
|-----------+-----------|
D           H
|-----+-----| |-----+-----|
B     E     G     I
|--+--|
A   C
levelorder_is_complete? True

F
|-----------+-----------|
D           H
|-----+-----|
B     E
|--+--|
A   C
levelorder_is_complete? False
```

第 8 章 二叉树

## 解法 12d：递归实现完全性检查（★★★★★）

在最后一个子任务中，作为一项特别的挑战，你需要掌握以下任务：在不使用额外数据结构的情况下，纯粹通过递归方式解决检查问题。起初，这听起来几乎不可行，所以我将给出一个提示。

**提示** 逐步开发解决方案。创建一个辅助数据结构，用于模拟某个位置是否存在节点。然后遍历树并适当地标记位置。之后，将此实现转换为一个不使用辅助数据结构的纯递归实现。

**示例**

和之前一样，根据定义，下面的树是完全的：

```
F
|-----------+-----------|
D           H
|-----+-----| |-----+-----|
B     E     G     I
|--+--|
A   C
```

**算法** 事实上，这个任务听起来很难管理，但正因如此，它才是一个艰巨的挑战。像往常一样，值得从开发一个尚未满足所有要求的版本开始，并逐步完善。你从提示中的想法开始。

思路是这样的：你遍历树，对于每个存在的节点，在一个布尔值列表中精确标记它。在此过程中，你按照层序从左到右、从上到下对位置进行编号。为了确定当前节点在列表中的位置，你执行以下计算：对于位置 *i*，左后继的位置是 *i* ∗ 2 + 1，右后继的位置是 *i* ∗ 2 + 2。图 8-12 对此进行了说明。

```
R
R
L
L
F0
F D H B E G I A C
L
D
L
H2
R
R
B
E
4 G5
I6
A7
C8
索引: 0 1 2 3 4 5 6 7 8
```

***图 8-12.** 将树节点映射到列表/数组中的位置*

现在你还需要知道结果列表需要多大。理论上，它最多可以包含 2 *height* 个元素。然而，对于非常深且因此扩展的树，许多叶子可能根本不存在。为了优化内存消耗，你计算节点数量以确定实际所需的大小。这就是练习 12a 可以帮助你的地方。然后，你使用 `traverse_and_mark()` 函数遍历所有树元素。

最后，你使用 `all_assigned()` 汇总数据。

```python
def is_complete(start_node):
    node_count = count_nodes(start_node)
    node_exists = [False] * node_count
```