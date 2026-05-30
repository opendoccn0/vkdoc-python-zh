# results[level] = results.get(level, 0) + current_node.item

和之前一样，你使用字典作为数据结构，键为层级。如果该层级已有条目，则加上当前节点的值。否则，通过在`get(level, 0)`调用中指定默认值 0 的技巧，确保起始值为 0。

## 第 8 章 二叉树

### 验证

我们像往常一样构建示例中的树，并调用你刚刚实现的函数：

```python
def main():
    root = create_example_level_sum_tree()
    result = level_sum(root)
    print("\n 层级求和：", result)

def create_example_level_sum_tree():
    _4 = BinaryTreeNode(4)
    insert(_4, 2)
    insert(_4, 1)
    insert(_4, 3)
    insert(_4, 6)
    insert(_4, 5)
    insert(_4, 8)
    insert(_4, 7)
    insert(_4, 9)
    return _4
```

然后你将得到如下输出：

```
|-----------+-----------|
2           6
|-----+-----| |-----+-----|
1     3     5     8
|--+--|
7  9
层级求和：{0=4, 1=8, 2=17, 3=16}
```

### 单元测试验证

这也可以非常简洁地表示为单元测试：

```python
def test_level_sum():
    root = create_example_level_sum_tree()
    result = level_sum(root)
    assert result == {0: 4, 1: 8, 2: 17, 3: 16}

def test_level_sum_depth_first():
    root = create_example_level_sum_tree()
    result = level_sum_depth_first(root)
    assert result == {0: 4, 1: 8, 2: 17, 3: 16}
```

## 8.3.7 解法 7：树的旋转（★★★✩✩）

二叉树，特别是二叉搜索树，如果仅按升序或降序插入值，可能会退化为链表。这种不平衡可以通过旋转树的部分节点来解决。请编写函数`rotate_left(node)`和`rotate_right(node)`，它们分别围绕作为参数传入的节点向左或向右旋转树。

### 示例

图 8-10 展示了向左旋转和向右旋转，中间是平衡的起始位置。

```
      f6              d4              b2
     / \             / \             / \
    d4  g7          b2  f6          a1  d4
   / \             / \                 / \
  b2  e5          a1  d4              c3  f6
 / \                 / \                 / \
a1  c3              c3  e5              e5  g7
                        \                 \
                         g7                c3
```

***图 8-10.** 向左旋转、原始状态、向右旋转*

### 算法

起初，你可能会被预期的（实际上只是假想的）复杂性吓到。通常，用一个简单的例子（比如上面的例子）在脑海中过一遍流程是个好主意。很快你就会意识到，涉及的节点和需要执行的操作远比预期的要少。要执行相应的旋转，实际上只需要考虑根节点及其左或右邻居，以及下一层的一个节点，如图 8-11 所示。

```
向左旋转                    向右旋转
    RC                        Root
   /                         /
  Root                      LC
 /                         / \
LC                       LLC  RLC
/ \                           / \
LLC RLC                     LRC  RRC
```

***图 8-11.** 旋转过程中受影响的节点*

图 8-11 说明，你只需要重新分配树中的两个链接即可完成旋转。为了更好地理解这一点，相关节点已相应命名。图中，`LC`和`RC`代表左子节点和右子节点，`LLC`和`LRC`代表左左子节点和左右子节点，`RLC`和`RRC`代表右左子节点和右右子节点。

基于这些初步考虑，旋转的实现完全遵循图中所示的顺序：

```python
def rotate_left(node):
    if node.right is None:
        raise ValueError("无法向左旋转，没有有效的根节点")
    rc = node.right
    rlc = node.right.left
    rc.left = node
    node.right = rlc
    return rc

def rotate_right(node):
    if node.left is None:
        raise ValueError("无法向右旋转，没有有效的根节点")
    lc = node.left
    lrc = node.left.right
    lc.right = node
    node.left = lrc
    return lc
```

请记住，这些函数会更改子树的引用，因此可能会影响之前缓存的节点。根节点突然不再是根节点，而是位于下一层。

### 验证

首先，在中间定义一棵树，就像示例那样。然后先将其向左旋转一次，再向右旋转两次，这应该等同于从中间这棵树开始进行一次简单的右旋。

```python
def main():
    root = example_trees.create_example_tree()
    TreeUtils.nice_print(root)
    print("\n 向左旋转")
    left_rotated_root = rotate_left(root)
    TreeUtils.nice_print(left_rotated_root)
    print("\n 向右旋转")
    right_rotated_root = rotate_right(rotate_right(left_rotated_root))
    TreeUtils.nice_print(right_rotated_root)
```

执行程序，查看旋转是否正常工作：

```
    d4
   |-----+-----|
   b2    f6
   |--+--| |--+--|
   a1 c3 e5 g7

向左旋转
    f6
   |-----------+-----------|
   d4          g7
   |-----+-----|
   b2    e5
   |--+--|
   a1 c3

向右旋转
    b2
   |-----------+-----------|
   a1          d4
   |-----+-----|
   c3    f6
   |--+--|
   e5 g7
```

### 使用单元测试进行验证

我们来思考一下如何用单元测试来测试这一点。

同样，这取决于合适的数据结构和思路。从结构上检查结果树的一致性既困难又代价高昂。如果将遍历结果与期望值进行比较，则会容易得多。但要注意。这样做时，必须避免使用中序遍历，因为对于任意二叉搜索树，无论其结构如何，中序遍历总是产生相同的节点顺序！这里适合使用前序遍历、后序遍历，或者更好的方式是层序遍历。层序遍历的一大优势是，其顺序可以很容易地从树的图形表示中推导出来，因此最适合用于单元测试，因为它仍然清晰易懂。你已经在第 8.1.4 节的开头将转换实现为方法`convert_to_list()`。

```python
def test_rotate_left():
    root = example_trees.create_example_tree()
    result = rotate_left(root)
    as_list = convert_to_list(result)
    assert as_list == ["f6", "d4", "g7", "b2", "e5", "a1", "c3"]

def test_rotate_right():
    root = example_trees.create_example_tree()
    result = rotate_right(root)
    as_list = convert_to_list(result)
    assert as_list == ["b2", "a1", "d4", "c3", "f6", "e5", "g7"]
```

提醒一下，这里再次展示了基于层序遍历将树转换为列表的函数。

```python
def convert_to_list(node):
    result = []
    levelorder(node, lambda item: result.append(item))
    return result
```

## 8.3.8 解法 8：重构（★★★✩✩）

### 解法 8a：从列表重构（★★✩✩✩）

在这个练习中，你需要从一个升序排列的自然数列表中重构一棵尽可能平衡的二叉搜索树。

### 示例

例如，使用以下值：

```python
values = [1, 2, 3, 4, 5, 6, 7]
```

那么应该从它们重构出下面这棵树：

```
      4
   |-----+-----|
   2     6
   |--+--| |--+--|
   1 3 5 7
```

**算法** 从一个升序排列的列表重构二叉搜索树并不难。由于列表已排序，你可以将列表对半分割，并使用中间的值作为新节点的基准。然后分别从列表的左半部分和右半部分递归地构建左子树和右子树。继续二分，直到子列表的大小为 0 或 1。

```python
def reconstruct(values):
```