# 修改后的树：添加一个 4

`root2.right.left = BinaryTreeNode("4")`

`TreeUtils.nice_print(root2)`

`print("对称:", is_symmetric((root2))`

在 `create_symmetric_number_tree()` 中，你创建一个根节点，然后创建具有值为 2 和 3 的节点的对称结构。

```python
def create_symmetric_number_tree():
    root = BinaryTreeNode("1")
    root.left = BinaryTreeNode("2")
    root.right = BinaryTreeNode("2")
    root.left.left = BinaryTreeNode("3")
    root.right.right = BinaryTreeNode("3")
    return root
```

如果你执行这个 `main()` 函数，你将得到预期的结果：

```
|-----+-----|
      2 6
  |--+--| |--+--|
  1 3 5 7
```

第 8 章 二叉树

```
对称: True
|-----+-----|
      2 2
  |--+ +--|
  3 3
对称: True
|-----+-----|
      2 2
  |--+ |--+--|
  3 4 3
对称: False
```

## 附加题：镜像树

在提示框中，我指示了一条穿过根节点的镜像轴。创建函数 `invert(node)`，该函数在此隐含的穿过根节点的线上镜像树的节点。

### 示例

镜像操作如下所示：

```
    4 4
|-----+-----| |-----+-----|
    2 6 => 6 2
|--+--| |--+--| |--+--| |--+--|
1 3 5 7 7 5 3 1
```

### 算法

起初，你可能再次认为这个挑战很难解决。但实际上，借助递归实现起来比你最初想象的要容易得多。

该算法从根节点向下进行，并交换左右子树。为此，你将这两个子树存储在临时变量中，然后将它们分配给另一侧。仅此而已！

第 8 章 二叉树

你在 Python 中实现如下：

```python
def invert(root):
    if root is None:
        return None
    inverted_right = invert(root.right)
    inverted_left = invert(root.left)
    root.left = inverted_right
    root.right = inverted_left
    return root
```

### Python 快捷方式

使用元组表示法，你可以更紧凑地实现整个过程，如下所示：

```python
def invert_clearer(root):
    if root is None:
        return None
    root.left, root.right = invert(root.right), invert(root.left)
    return root
```

### 验证

你构建引言中的左树，并调用刚刚创建的函数：

```python
def main():
    root = example_trees.create_number_tree()
    newroot = invert(root)
    TreeUtils.nice_print(newroot)
    newroot = invert_clearer(newroot)
    TreeUtils.nice_print(newroot)
```

第 8 章 二叉树

如果你执行这个 `main()` 函数，你将得到预期的镜像，并且再次执行镜像操作将恢复原状：

```
|-----+-----|
      6 2
  |--+--| |--+--|
  7 5 3 1
|-----+-----|
      2 6
  |--+--| |--+--|
  1 3 5 7
```

## 8.3.11 解法 11：检查二叉搜索树（★★✩✩✩）

在此练习中，你检查任意二叉树是否满足二叉搜索树（BST）的性质，即左子树中的值小于根节点的值，右子树中的值大于根节点的值——并且这对于从根节点开始的每个子树都成立。为简化起见，假设值为 `int` 类型。编写函数 `is_bst(node)`。

### 示例

使用以下二叉树，它也是一个二叉搜索树。例如，如果你在左侧将数字 1 替换为一个更大的数字，它就不再是二叉搜索树了。然而，6 下面的右子树仍然是一个二叉搜索树。

```
|-----+-----|
      2 6
  |--+--| |--+--|
  1 3 5 7
```

第 8 章 二叉树

### 算法

从任务中，你可以看出这是一个递归设计。只有一个节点的树总是二叉搜索树。如果存在左后继或右后继，或者两者都存在，则检查它们的值是否符合值关系，并对其后继（如果存在）递归执行此操作。

```python
def is_bst(node):
```