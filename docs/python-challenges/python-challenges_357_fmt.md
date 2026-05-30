# 递归下降

`left_height = get_height(parent.left)`

`right_height = get_height(parent.right)`

`return 1 + max(left_height, right_height)`

## 验证

你根据示例构建树，然后计算选定节点的高度：

```python
def main():
    e = BinaryTreeNode("E")
    insert(e, "C")
    insert(e, "A")
    insert(e, "G")
    insert(e, "F")
    insert(e, "H")
    insert(e, "I")

    TreeUtils.nice_print(e)
    print_infos(e.left, e, e.right, e.right.right.right)

def print_infos(c, e, g, i):
    print("\n 根节点 E 的高度：", get_height(e))
    print("左父节点 C 的高度：", get_height(c))
    print("右父节点 G 的高度：", get_height(g))
    print("右子节点 I 的高度：", get_height(i))
```

输出结果如下：

```
E
|-----------+-----------|
C           G
|-----+     |-----+-----|
A     F     H
      +--|
          I
根节点 E 的高度：4
左父节点 C 的高度：2
右父节点 G 的高度：3
右子节点 I 的高度：1
```

## 8.3.4 解法 4：最低公共祖先（★★★✩✩）

计算任意二叉搜索树中两个节点 A 和 B 的最低公共祖先（LCA）。LCA 指的是同时是 A 和 B 的祖先，且在树中位置尽可能深的节点——根节点始终是 A 和 B 的祖先。编写函数 `find_lca(start_node, value1, value2)`，该函数除了接收搜索的起始节点（通常是根节点）外，还接收下限和上限，这两个值间接描述了最接近这些值的节点。如果限定的值超出范围，则不存在 LCA，函数应返回 `None`。

### 示例

以下是一棵二叉树。如果确定值为 1 和 5 的节点的最低公共祖先，则该节点是值为 4 的节点。在图中，相关节点已用圆圈标出，祖先节点额外以粗体标记。

```
        ➃ 7
       |-----+-----|
      2       ➄
     |--+--|
    ➀   3
```

### 算法

直观上，你可能会尝试从两个节点向上移动，直到路径相交。然而，当节点中没有指向父节点的反向指针时（就像这里的情况），这是不可能的。但是，在使用 `BinaryTreeNode` 类对树进行建模时，你只使用了指向子节点的引用，而没有使用指向父节点的引用。

不过，有一种从根节点开始的直接实现方法。从根节点开始，按如下步骤进行：设 `current_value` 为当前节点的值。此外，设 `value1` 和 `value2` 为传入的节点值（即两个潜在后继节点的值）。如果 `value1` 和 `value2` 都小于 `current_value`，那么根据二叉搜索树中的排序特性，这两个节点必定位于左子树中——继续在左子树中搜索。如果 `value1` 和 `value2` 都大于 `current_value`，则继续在右子树中搜索。否则，对于 `value1 < current_value < value2` 或 `value2 < current_value < value1` 的情况，你已经找到了 LCA；它就是当前节点。

```python
def find_lca(start_node, value1, value2):
```