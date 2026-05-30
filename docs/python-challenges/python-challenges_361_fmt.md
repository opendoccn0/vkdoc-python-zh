# value2 < current_value < value1

`return` start_node

## 验证

你构建示例中所示的树，并调用你的方法：

```python
@pytest.mark.parametrize("value1, value2, expected",
                         [(1, 3, 2), (1, 5, 4), (2, 5, 4),
                          (3, 5, 4), (1, 7, 6)])
def test_find_lca(value1, value2, expected):
    root = create_lca_example_tree()
    result = find_lca(root, value1, value2)
    assert result.item == expected

def test_find_lca_special():
    root = create_lca_example_tree()
    result = find_lca(root, 1, 2)
    assert result.item == 2
```

如果你只检查那些相当明显的情况，一切都会正常。如果你考虑检查父子关系中的两个节点，即值为 1 和 2 的节点，你直观上会期望得到值为 4 的节点。然而，计算出的结果是值为 2 的节点。根据定义（例如在维基百科[（https://en.wikipedia.org/wiki/Lowest_common_ancestor）](https://en.wikipedia.org/wiki/Lowest_common_ancestor)中），每个节点也被视为其自身的后继节点。因此，在这种情况下，值为 2 的节点确实是 LCA。

为完整起见，树的构建过程如下所示：

```python
def create_lca_example_tree():
    _6 = BinaryTreeNode(6)
    insert(_6, 7)
    insert(_6, 4)
    insert(_6, 5)
    insert(_6, 2)
    insert(_6, 1)
    insert(_6, 3)
    return _6
```

## 8.3.5 解法 5：广度优先（★★★✩✩）

在本练习中，你需要使用函数 `levelorder(start_node, action)` 实现广度优先搜索，也称为层序遍历。广度优先搜索从给定节点（通常是根节点）开始，然后逐层遍历树。

**注意** 使用队列来存储待访问节点的数据。迭代版本比递归版本更容易实现。

### 示例

对于以下两棵树，应分别得到序列 1 2 3 4 5 6 7（左侧树）和 M I C H A E L（右侧树）作为结果。

```
      1                M
    /   \            /   \
   2     3          I     C
  / \   / \        / \   / \
 4   5 6   7      H   A E   L
```

### 算法

对于广度优先搜索，你使用一个队列作为待处理节点的缓存。首先，将根节点插入队列。然后，只要队列中还有元素，就处理这些元素。处理过程分为几个步骤。首先，对每个元素执行所需操作。然后，将左子节点和右子节点（如果存在）放入队列。该算法在处理时会检查队列中的值是否不等于 `None`。这避免了在添加子节点时对缺失子节点进行特殊处理。

```python
def levelorder(start_node, action):
    if start_node is None:
        return
    to_process = Queue()
    to_process.enqueue(start_node)
    while not to_process.is_empty():
        current = to_process.dequeue()
        if current is not None:
            action(current.item)
            to_process.enqueue(current.left)
            to_process.enqueue(current.right)
```

为了尽可能避免源代码中的特殊处理和 `None` 检查，你可以利用 `None` 值可以存储在容器中这一事实。这样，你可以在从队列中取出元素时进行一次 `None` 检查，而在添加子节点时则无需检查。

除了使用 `while` 循环，你也可以通过递归调用来解决这个问题。如果你感兴趣，可以研究配套项目中的源代码。

让我们详细说明一下处理过程。

| 队列 | 操作 |
| :--- | :--- |
| [1] | |
| [3, 2] | |
| [5, 4, 3] | |
| [7, 6, 5, 4] | |
| [7, 6, 5] | |
| [7, 6] | |
| [7] | |
| [ ] | 结束 |

### 验证

你构建包含数字的树（示例中的左侧树），并调用你刚刚创建的函数来执行层序遍历：

```python
def create_level_order_example_tree():
    _1 = BinaryTreeNode("1")
    _2 = BinaryTreeNode("2")
    _3 = BinaryTreeNode("3")
    _4 = BinaryTreeNode("4")
    _5 = BinaryTreeNode("5")
    _6 = BinaryTreeNode("6")
    _7 = BinaryTreeNode("7")
    _1.left = _2
    _1.right = _3
    _2.left = _4
    _2.right = _5
    _3.left = _6
    _3.right = _7
    return _1

def main():
    root = create_level_order_example_tree()
    tree_utils.nice_print(root)
    print("层序遍历：")
    levelorder(root, lambda item: print(item, end=' '))
    print("\n 递归层序遍历：")
    levelorder_recursive(root, lambda item: print(item, end=' '))
```

随后你将得到如下输出——请注意，项目源码中也包含层序遍历的递归实现：

```
      1
    /   \
   2     3
  / \   / \
 4   5 6   7

层序遍历：
1 2 3 4 5 6 7
递归层序遍历：
1 2 3 4 5 6 7
```

### 单元测试验证

这也可以非常简洁地表示为单元测试：

```python
def test_levelorder():
    root = create_level_order_example_tree()
    result = []
    levelorder(root, lambda item: result.append(item))
    assert result == ["1", "2", "3", "4", "5", "6", "7"]
```

## 8.3.6 解法 6：层级求和（★★★★✩）

在前一个练习中，你实现了广度优先搜索。现在你需要对树的每一层节点值进行求和。为此，我们假设节点值均为`int`类型的自然数。请编写函数`level_sum(start_node)`。

### 示例

对于图示的树，需要计算每一层节点值的总和，并返回如下结果：`{0=4, 1=8, 2=17, 3=16}`。

```
           4
       /       \
      2         6
    /   \     /   \
   1     3   5     8
        / \
       7   9
```

| 层级 | 节点值 | 结果 |
| :--- | :--- | :--- |
| 0 | 4 | 4 |
| 1 | 2, 6 | 8 |
| 2 | 1, 3, 5, 8 | 17 |
| 3 | 7, 9 | 16 |

### 算法

广度优先搜索提供了良好的基础。你还需要一个合适的数据结构以及确定当前层级的方法来完成解决方案。

稍加思考，你会想到使用字典作为结果数据结构。

当前层级作为键，值由元组构成。你按照层序遍历的方式遍历树。为了确定层级，这里采用一个取巧的方法。由于从（子树的）根节点开始，你可以假定层级为 0。每向下一层，层级值增加 1。为此，你使用元组中的第二个值。这样，你就能始终知道当前处理的节点位于哪一层。有了这个信息，求和操作就很容易实现了：

```python
def level_sum(start_node):
    if start_node is None:
        return {}
    result = {}
    to_process = Queue()
```