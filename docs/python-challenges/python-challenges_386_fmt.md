# 以错误方式修改左侧树，以正确方式修改右侧树

`_2.left = BinaryTreeNode(13)`

`_6.right = None`

`TreeUtils.nice_print(_4)`

`print("is_bst(_4):", is_bst(_4))`

`print("is_bst(_2):", is_bst(_2))`

`print("is_bst(_6):", is_bst(_6))`

如果执行这个 `main()` 函数，你将同时得到树的输出以及所选单个节点的结果，即这些节点本身（当然包括它们的后继节点）是否代表一棵二叉搜索树。

然而，如果你不小心在左子树中存储了一个较大的值（例如 13），那么整棵树以及以节点 2 为根的部分都将不再是 BST。对于右子树，如果你删除值为 7 的节点，那么以值为 6 的节点为根的右子树仍然是一棵 BST。

```
|-----+-----|
      2     6
  |--+--| |--+--|
  1   3 5   7
```

```
is_bst(_4): True
is_bst(_2): True
is_bst(_6): True
```

```
|-----+-----|
      2     6
  |--+--| |--|
 13   3 5
```

```
is_bst(_4): False
is_bst(_2): False
is_bst(_6): True
```

## 第 8 章 二叉树

### 8.3.12 解法 12：完全性（★★★★★）

在本练习中，你需要检查一棵树的完全性。为此，你首先在练习的前两部分解决基础问题，然后进入更棘手的完全性检查。

#### 解法 12a：节点数量（★✩✩✩✩）

计算任意二叉树中包含多少个节点。为此，编写函数 `count_nodes(node)`。

**示例**

对于所示的二叉树，应确定值为 7。如果移除右子树，则该树仅包含 4 个节点。

```
|-----+-----|
      2     6
  |--+--| |--+--|
  1   3 5   7
```

**算法** 如果用递归方式表达，该算法实际上非常简单。每个节点计为 1，然后继续在其左子树和右子树中计数，并将结果相加，直到遇到叶子节点。

```python
def count_nodes(node):
    if node is None:
        return 0
    return 1 + count_nodes(node.left) + count_nodes(node.right)
```

#### 解法 12b：检查满二叉树/完美二叉树（★★✩✩✩）

对于任意二叉树，检查是否所有节点都有两个后继节点或都是叶子节点，从而判断该树是否为满二叉树。对于完美二叉树，所有叶子节点必须处于同一高度。编写函数 `is_full(node)` 和 `is_perfect(node)`。

## 第 8 章 二叉树

**示例**

所示的二叉树既是完美二叉树又是满二叉树。如果移除节点 2 下方的两个叶子节点，它不再是完美二叉树，但仍然是满二叉树。

```
完美且满          满但不完美
      4               4
|-----+-----|   |-----+-----|
      2     6         2     6
  |--+--| |--+--|   |--+--| |--|
  1   3 5   7       5   7
```

**算法** 如果用递归方式实现，检查一棵树是否为满二叉树并不困难。注意：请不要混淆 *满二叉树* 和 *完全二叉树*（定义见引言）。如果一棵树没有后继节点或有两个后继节点，那么它就是满二叉树。否则，它就不是满二叉树。

```python
def is_full(node):
    if node is None:
        return True
    return __is_full_helper(node.left, node.right)

def __is_full_helper(left_node, right_node):
    if left_node is None and right_node is None:
        return True
    if left_node is not None and right_node is not None:
        return is_full(left_node) and is_full(right_node)
    return False
```

这是一个好的开始。在此基础上，你需要进行一些较小的扩展，以便能够检查完美二叉树。首先，你必须确定整棵树的高度，从根节点开始。这很容易实现，因为你已经在练习 8.3.3 的解法中实现了它。之后，你的处理方式与 `is_full()` 非常相似，但现在每个节点必须有两个后继节点。在叶子节点所在的层级，你还需要额外检查它们是否处于正确的层级。你可能会遇到一个问题：叶子节点的高度为 1。

因此，你仍然需要知道它们所在的层级。为此，你在函数中通过一个额外的参数 `current_level` 来“取巧”。这样就得到了以下实现：

## 第 8 章 二叉树

```python
def is_perfect(node):
    if node is None:
        return True
    height = get_height(node)
    return is_perfect_helper(node.left, node.right, height, 1)

def is_perfect_helper(left_node, right_node, height, current_level):
    if left_node is None or right_node is None:
        return False
    if left_node.is_leaf() and right_node.is_leaf():
        return on_same_height(left_node, right_node, height, current_level)
    return is_perfect_helper(left_node.left, left_node.right, height,
                             current_level + 1) and \
           is_perfect_helper(right_node.left, right_node.right, height,
                             current_level + 1)

def on_same_height(left_node, right_node, height, current_level):
```