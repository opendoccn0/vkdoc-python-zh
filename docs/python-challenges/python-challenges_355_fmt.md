# 子树或叶子节点的处理

`last_node_visited = nodes_to_process.pop()`

`action(last_node_visited.item)`

该过程的工作原理如下：从根节点开始，将其放入栈中，然后继续处理左子树。重复此步骤，直到找不到左子节点为止。此时，你需要转向右子节点。只有在此之后，才能处理根节点。由于你已将所有节点保存在栈中，现在需要检查栈中的节点。如果该节点没有右子节点，并且你尚未访问过它，则执行传入的操作，并将该节点标记为最后访问的节点。对于另一种情况，即存在右子树，你也需要按照上述方式遍历它。重复此过程，直到栈为空。

| `current_node` | `Stack` | `peek_node` | `Action` |
| :--- | :--- | :--- | :--- |
| `d4` | `[d4]` | | push `d4` |
| `b2` | `[b2, d4]` | | push `b2` |
| `a1` | `[a1, b2, d4]` | | push `a1` |
| `none` | `[a1, b2, d4]` | `a1` | action `a1` |
| `none` | `[b2, d4]` | `b2` | peek + right |
| `c3` | `[c3, b2, d4]` | | push `c3` |
| `none` | `[c3, b2, d4]` | `c3` | action `c3` |
| `none` | `[b2, d4]` | `b2` | action `b2` |
| `f6` | `[f6, d4]` | | push `f6` |
| `e5` | `[e5, f6, d4]` | | push `e5` |
| ( *续*) | | | |

## 第 8 章 二叉树

| `current_node` | `Stack` | `peek_node` | `Action` |
| :--- | :--- | :--- | :--- |
| `none` | `[f6, d4]` | `e5` | action `e5` |
| `none` | `[f6, d4]` | `f6` | peek + right |
| `g7` | `[g7, f6, d4]` | | push `g7` |
| `none` | `[g7, f6, d4]` | `g7` | action `g7` |
| `none` | `[f6, d4]` | `f6` | action `f6` |
| `none` | `[d4]` | `d4` | action `d4` |
| `none` | `[ ]` | | |

**注意：后序遍历的迭代实现**

虽然三种遍历方式的递归变体实现起来都同样简单，且每种都不复杂，但这绝不适用于迭代实现。

前序和中序遍历经过稍加思考，仍然可以毫无困难地实现。

然而，对于后序遍历，你确实需要费一番功夫。因此，需要尝试几次并修正错误并不丢人。

别担心。它并不总是那么棘手。即使是稍后讨论的、逐层遍历的广度优先遍历，在我看来，其实现复杂度也远低于迭代后序遍历。

在某些情况下，递归可能是实现简洁性的关键。然而，有时这会以牺牲运行时间为代价。为了优化，你了解了记忆化技术。不过，对于某些问题，也可以找到非常易于理解的迭代变体。

**验证**

你从入门示例中定义一棵树，然后使用所需的过程分别遍历它：

```python
def main():
    def myprint(item):
        print(item, end=' ')

    root = example_trees.create_example_tree()
    TreeUtils.nice_print(root)
    print("中序迭代:")
    inorder_iterative(root, myprint)
    print("\n 前序迭代:")
    preorder_iterative(root, myprint)
    print("\n 后序迭代:")
    postorder_iterative(root, myprint)
```

如果你执行上述 `main()` 函数，将得到以下输出，这表明你的实现按预期工作：

```
d4
|-----+-----|
b2    f6
|--+--| |--+--|
a1 c3 e5 g7
中序迭代:
a1 b2 c3 d4 e5 f6 g7
前序迭代:
d4 b2 a1 c3 f6 e5 g7
后序迭代:
a1 c3 b2 e5 g7 f6 d4
```

**使用单元测试验证** 作为示例，并且由于实现已经对你提出了相当高的要求，我将展示后序遍历的测试。另外两个测试是类似的，可以在配套项目的源码中找到。在测试中，迭代地将当前值填充到一个列表中。处理完所有值后，将结果列表与预期值进行比较。

```python
def test_postorder_iterative():
    root = example_trees.create_example_tree()
    result = []
    postorder_iterative(root, lambda item: result.append(item))
    assert result == ["a1", "c3", "b2", "e5", "g7", "f6", "d4"]
```

## 第 8 章 二叉树

**令人惊喜的算法**

虽然前序遍历的迭代设计相当容易，但中序遍历就变得有点困难，而后序遍历则真的非常棘手。

但后来我从 Dominik Gruntz 教授博士那里得到了一个关于如何简化整个迭代过程的提示。非常感谢 Dominik 提供的这个绝妙算法建议。你保持与递归算法类似的顺序，但由于使用栈，顺序是相反的。此外，你引入了人工的新树节点。

```python
def inorder_iterative_v2(root):
    stack = Stack()
    stack.push(root)
    while not stack.is_empty():
        current_node = stack.pop()
        if not current_node is None:
            if current_node.is_leaf():
                print(current_node.item, end=" ")
            else:
                stack.push(current_node.right)
                stack.push(BinaryTreeNode(current_node.item))
                stack.push(current_node.left)
    print()
```

更棒的是，你可以将其变成一个通用函数，支持所有三种遍历变体。为此，你首先定义一个枚举，然后定义函数 `traverse()`，该函数在序列中的每个适当位置创建一个包含树节点的人工条目。如前所述，这些特殊节点确保处理发生在正确的位置。

```python
class Order(Enum):
    PREORDER = auto()
    INORDER = auto()
    POSTORDER = auto()

def traverse(root, order):
    stack = Stack()
    stack.push(root)
    while not stack.is_empty():
        current_node = stack.pop()
        if not current_node is None:
            if current_node.is_leaf():
                print(current_node.item, end = " ")
            else:
                if order == Order.POSTORDER:
                    stack.push(BinaryTreeNode(current_node.item))
                stack.push(current_node.right)
                if order == Order.INORDER:
                    stack.push(BinaryTreeNode(current_node.item))
                stack.push(current_node.left)
                if order == Order.PREORDER:
                    stack.push(BinaryTreeNode(current_node.item))
    print()
```

**提示：洞见**

借助这个例子，很容易理解到，对问题进行深入思考可以产生更简单、更易理解且复杂度更低的源代码。此外，如果某个解决方案比预期的更复杂，征求第二或第三意见总是好的。

## 8.3.3 解法 3：树的高度 (★★✩✩✩)

实现函数 `get_height(node)`，用于确定整棵树以及以单个节点为根的子树的高度。

## 第 8 章 二叉树

**示例**

以下高度为 4 的树作为起点：

```
      E
|-----------+-----------|
C           G
|-----|     |-----+-----|
A     F     H
|--|
I
```

**算法** 树的高度计算使用递归算法，该算法确定左子树和右子树的高度。最后，你必须从中计算出最大值，然后为当前层级加上值 1。

```python
def get_height(parent):
```