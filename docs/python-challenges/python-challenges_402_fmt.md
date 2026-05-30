# 递归下降

`traverse_and_mark(start_node.left, nodes, pos * 2 + 1)`

`traverse_and_mark(start_node.right, nodes, pos * 2 + 2)`

为了绘制图形，需要逐层遍历树和列表，并准备图形化表示。然而，这种方法的缺点是，当树非常庞大时，绘制时需要占用相当多的额外内存，因为树是以数组或列表的形式保存的。

还有一些挑战在等着你：

• 由于从顶部开始绘制，你需要将之前为每一新层准备的线条向右移动适当的位置。

• 节点之间的距离以及连接线的长度需要根据总高度、当前层和位置进行计算和保持。因此，最底层仍需要特殊处理。

图 8-16 示意了网格以及每层节点之间以及层与层之间的不同距离。

第 8 章 二叉树

A

B

C

3 距离

D

E

F

G 3 M 3 I 3 J

`图 8-16. 节点间距`

相关的实现得益于辅助函数的使用：

```python
def nice_print_v1(node):
    if node is None:
        return
    tree_height = get_height(node)
    all_nodes = fill_nodes_into_list(node)
```