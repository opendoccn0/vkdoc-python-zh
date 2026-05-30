# 递归下降

`root.left = reconstruct_from_preorder_bst(left_values)`

`root.right = reconstruct_from_preorder_bst(right_values)`

`return root`

这是可行的，因为在二叉搜索树中，前序遍历的值首先是根节点的值，然后是小于根节点的值，最后是右子树的值，这些值也都大于根节点的值。这个条件也递归适用。

借助两个过滤条件，可以轻松提取所有左、右子树的值——如上所示——并将它们用作递归调用的输入。

尝试使用以下数据集进行重建：

```python
inputs = [[4, 2, 1, 3, 6, 5, 7],
          [5, 4, 2, 1, 3, 7, 6, 8]]

for values in inputs:
    root = reconstruct_from_preorder_bst(values)
    TreeUtils.nice_print(root)
```

第一个输入数据生成以下树：

```
      2       6
     / \     / \
    1   3   5   7
```

## 8.3.9 解法 9：数学表达式求值 (★★✩✩✩)

考虑使用一棵树来建模包含四种运算符 `+`、`-`、`/` 和 `*` 的数学表达式。你的任务是计算每个节点的值，特别是根节点的值。为此，请编写函数 `evaluate(node)`。

### 示例

用下面的树表示表达式 `3 + 7 * (7 - 1)`，计算得到根节点的值为 45：

```
        +
       / \
      3   *
         / \
        7   1
```

### 算法

这个问题可以通过递归调用结合适当的运算符简单清晰地解决，如下所示。由于在 Python 3.9 之前没有 `switch` 语句，代码略显笨拙。

```python
def evaluate(node):
    value = node.item;
    if value == "+":
        return evaluate(node.left) + evaluate(node.right)
    if value == "-":
        return evaluate(node.left) - evaluate(node.right)
    if value == "*":
        return evaluate(node.left) * evaluate(node.right)
    if value == "/":
        return evaluate(node.left) / evaluate(node.right)
    else:
        return int(value)
```

Python 3.10 引入了 `match` 作为新关键字，它比其他编程语言中已知的 `switch` 更强大。结合动态求值，你可以将整个代码写成如下形式：

```python
def evaluate_v2(node):
    value = node.item
    match value:
        case "+" | "-" | "*" | "/":
            val1 = evaluate_v2(node.left)
            val2 = evaluate_v2(node.right)
            return eval(str(val1) + value + str(val2))
        case _:
            return int(value)
```

### 验证

让我们从示例中构建树并调用上述函数：

```python
def main():
    plus = BinaryTreeNode("+")
    _3 = BinaryTreeNode("3")
    mult = BinaryTreeNode("*")
    _7 = BinaryTreeNode("7")
    minus = BinaryTreeNode("-")
    _1 = BinaryTreeNode("1")

    plus.left = _3
    plus.right = mult
    mult.left = _7
    mult.right = minus
    minus.left = _7
    minus.right = _1

    tree_utils.nice_print(plus)
    print("+:", evaluate(plus))
    print("*:", evaluate(mult))
    print("-:", evaluate(minus))
    print("+:", evaluate_v2(plus))
    print("*:", evaluate_v2(mult))
    print("-:", evaluate_v2(minus))
```

如果你执行这个 `main()` 函数，你将得到树的输出以及所选单个节点的结果：

```
        +
       / \
      3   *
         / \
        7   1
+: 45
*: 42
-: 6
+: 45
*: 42
-: 6
```

## 8.3.10 解法 10：对称性 (★★✩✩✩)

检查任意二叉树在其结构上是否对称。编写函数 `is_symmetric(node)`。除了结构检查外，你还可以检查值的相等性。

### 示例

为了检查对称性，你使用一棵结构对称的二叉树（左图）和一棵在值上也对称的二叉树（右图）。

```
    4           1
   / \         / \
  2   6       2   2
 / \ / \     / \ / \
1  3 5  7   3  3 3  3
```

**注意：对称性属性**

在一棵对称二叉树中，左子树和右子树通过根节点沿一条假想的垂直线（用 `|` 表示）镜像对称：

```
    /|\
   2 | 2
  / | \
 3  |  3
```

根据定义，对称性可以省略值的比较。在这种情况下，只有结构组织被认为是相关的。

### 算法

你再次受益于扎实的递归基础知识。

从根节点开始，你检查两个相对的后续节点。最简单的情况是某个节点没有后续节点。这种组合总是对称的。

然而，如果两个后续节点中只有一个存在，那么这棵树就不是对称的。

因此，只需要考虑两个后续节点都存在的情况。在这种情况下，各自的左子树和右子树必须镜像反转。为此，你递归地检查左节点的右子树和右节点的左子树在结构上是否匹配，以及右节点的左子树和左节点的右子树是否匹配。

```python
def is_symmetric(node):
    if node is None:
        return True
    return check_if_nodes_are_symmetric(node.left, node.right)

def check_if_nodes_are_symmetric(left, right):
    if left is None and right is None:
        return True
    if left is None or right is None:
        return False
```