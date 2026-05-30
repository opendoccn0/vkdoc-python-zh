# 修改：移除 H 下的叶子节点

`H = F.right`

`H.left = None`

`H.right = None`

`TreeUtils.nice_print(F)`

第 8 章 二叉树

`print("is_complete?", is_complete(F))`

`print("is_complete_rec?", is_complete_rec(F))`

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

如果你运行这个 `main()` 函数，你会得到预期的结果——而且，对于函数的变体，结果也是一致的：

```
F
|-----------+-----------|
D           H
|-----+-----| |-----+-----|
B     E     G     I
|--+--|
A   C
is_complete? True
is_complete_rec? True
F
|-----------+-----------|
D           H
|-----+-----|
B     E
|--+--|
A   C
is_complete? False
is_complete_rec? False
```

第 8 章 二叉树

## 8.3.13 解法 13：树打印机（★★★★★）

在本练习中，你将实现二叉树的图形化输出，正如你在之前的示例中看到的那样。因此，你首先需要完成作业前三部分的基础内容，然后进入更棘手的树图形化展示部分。

**提示** 使用宽度为三的固定网格块。这极大地有助于实现平衡的表示，并降低复杂性。

### 示例

下面的树应该涵盖各种特殊情况：

```
F
|-----------+-----------|
D           H
|-----+     +-----|
B           I
|--+--|
A   C
```

### 解法 13a：子树的宽度（★★✩✩✩）

在本部分练习中，你需要使用函数 `subtree_width(height)` 找出给定高度的子树的最大宽度。为简单起见，假设节点最多由三个字符表示。此外，节点之间至少有三个字符的距离。当树是满树时，叶子节点也是如此。在更高的层级上，两个子树的节点之间自然会有更多的空间。

#### 示例

左侧是一棵高度为 2 的树，右侧是一棵高度为 3 的树。基于三字符网格，你得到的宽度分别为 9 和 21。见图 8-13。

```
树
    A           A
   / \         / \
  B   C       B   C
 / \ / \     / \ / \
B1 B2 C1 C2

宽度 = 21
```

**图 8-13.** 树的宽度

| 高度 | 总宽度 | 子树的宽度 |
| :--- | :--- | :--- |
| 0（不存在子树） | | |

**算法** 在图中，你可以看到二叉树的最底层最多可以包含 2^n 个节点，其中 n 是树的高度。为了不超出范围，你希望忽略节点宽度的变化。为了确定给定高度的最大宽度，总宽度如下：

*最大叶子数* ∗ *叶子宽度 + (最大叶子数 −* 1 *)* ∗ *间距*

这是以下实现的基础。也许最后的计算有点棘手。你需要减去间距并除以二，因为你只想确定子树的最大宽度。

```python
def subtree_width(height):
    if height <= 0:
        return 0
    leaf_width = 3
    spacing = 3
    max_num_of_leaves = pow(2, height - 1)
    width_of_tree = max_num_of_leaves * leaf_width + \
                    (max_num_of_leaves - 1) * spacing
    width_of_subtree = (width_of_tree - spacing) // 2
    return width_of_subtree
```

第 8 章 二叉树

### 解法 13b：绘制节点（★★✩✩✩）

编写函数 `draw_node(current_node, line_length)`，该函数创建节点的图形化输出，并适当地生成给定数量的空格。节点值最多应为三个字符，并居中放置。

**提示** 请记住，如果当前节点有左后继节点，则下一层的表示将从左侧以字符串 ` |-` 开始。

#### 示例

该示例显示了一个间距为五个字符的单个节点。此外，节点值在一个三字符的框中居中对齐。见图 8-14。

```
draw_node (“A“, 5)
    A
初始
节点值
间距
间距
(line_length)
```

**图 8-14.** 绘制节点时的尺寸

**算法** 像往常一样，通过将任务细分为几个更小的子任务来降低复杂性是一个好主意。使用函数 `spacing()` 可以在节点表示的左侧和右侧创建所需的间距。其准备工作首先检查节点不存在或节点没有值的特殊情况。然后，这在图形上对应于三个字符的空白空间。否则，如果值短于三个字符，则用空格填充转换为字符串的值。如果更长，则将文本截断为三个字符。这是在函数 `stringify_node_value(node)` 中完成的。因为如果存在左后继节点，后续行将以文本 `|-` 开头，所以你需要在字符串表示的前面再添加三个空格。

```python
def draw_node(current_node, line_length):
    str_node = "   "
    str_node += spacing(line_length)
    str_node += stringify_node_value(current_node)
    str_node += spacing(line_length)
    return str_node

def stringify_node_value(node):
    if node is None:
        return "   "
    if node.item is None:
        return "   "
    node_value = str(node.item)
    if len(node_value) == 1:
        return " " + node_value + " "
    if len(node_value) == 2:
        return node_value + " "
    return node_value[0:3]

def spacing(line_length):
    return " " * line_length
```

第 8 章 二叉树

### 解法 13c：绘制连接线（★★✩✩✩）

编写函数 `draw_connections(node, line_length)` 来构建节点与其两个后继节点之间连接线的图形化输出。必须正确处理缺失的后继节点。

**提示** `line_length` 指的是节点表示之间的字符数。

表示端点的部分以及中间的连接器仍需在每种情况下适当地附加。

#### 示例

下图可视化了绘制中所有相关的情况，包括没有后继节点、有一个后继节点和有两个后继节点的情况。

```
F
|-----------+-----------|
D           H
|-----+     +-----|
B           I
|--+--|
A   C
```

图 8-15 再次显示了一个示意图。

```
draw_connections (node, line_length)
line_length
line_length
左
连接点
右
起始
结束
```

**图 8-15.** 连接线的示意图

**算法** 在绘制节点下方的连接线时，需要涵盖所有三种变体：没有左或右后继节点、有左或右后继节点。更有趣的一点是，不存在的节点也必须产生相应的空白输出。如果左侧没有子节点，则需要这样做。否则，右侧的节点将无法正确缩进。

你将绘制过程细分为三个部分。首先，使用 `draw_left_connection_part()` 准备输出的左侧部分。然后，在 `draw_junction(node)` 中，你创建连接点，并考虑所有特殊情况。最后，使用 `draw_right_connection_part()` 准备右侧部分。

```python
def draw_connections(node, line_length):
    if node is None:
        return " " + spacing(line_length) + \
               " " + spacing(line_length) + " "
    connection = draw_left_connection_part(node, line_length)
```

第 8 章 二叉树


`connection += draw_junction(node)`

`connection += draw_right_connection_part(node, line_length)`

`return` `connection`

`def` `draw_left_connection_part(node, line_length)`:

`if` `node.left` `is None`:

`return` `" " + spacing(line_length)`

`else`:

`return` `" |-" + draw_line(line_length)`

`def` `draw_right_connection_part(node, line_length)`:

`if` `node.right` `is None`:

`return` `spacing(line_length) + " "`

`else`:

`return` `draw_line(line_length) + "-| "`

`def` `draw_junction(node)`:

`if` `node.left` `is None and` `node.right` `is None`:

`return` `" "`

`elif` `node.left` `is None`:

`return` `" +-"`

`elif` `node.right` `is None`:

`return` `"-+ "`

`else`:

`return` `"-+-"`

`def` `draw_line(line_length)`:

`return` `"-" * line_length`

**解法 13d：树的表示（★★★★★）**

结合本练习所有部分的解法，并完成必要的步骤，以便能够在控制台上适当地打印任意二叉树。为此，编写函数 `nice_print(node)`。

第 8 章 二叉树

**示例**

通过 `nice_print()` 输出的介绍性示例中所示的树，应该看起来像这样：

```
F
|-----------+-----------|
D           H
|-----+     +-----|
B     I     |     |
|--+--|     |     |
A     C     |     |
```

此外，用一个真正的“巨无霸”树来检查你的算法，你可以在源代码中找到它。这里是一个大幅精简的代表：

```
BIG
|-----------------------+-----------------------|
b2                      f6
|-----------+-----------| |-----------+-----------|
a1          d4          d4          g7
|-----+-----|           |-----+-----|
c3    f6      b2          e5
|--+--|       |--+--|
e5    g7       a1    c3
```

**算法** 在前面的任务中，你学习了如何将二叉树映射到列表或数组。在这里，这需要稍作修改，因为在树中，节点可能在不完整的地方任意缺失。为了计算列表的大小，你需要树的高度。这对于计算相应的距离和线长也很重要。在这种情况下，这个技巧也有助于确定子树的最大宽度并适当地使用它。

前面提到的这些想法可以用来创建一个合适的列表，其中节点以分散的方式存储。以下函数将帮助你做到这一点：

```python
def fill_nodes_into_list(start_node):
    height = get_height(start_node)
    nodes = [None] * pow(2, height)
    traverse_and_mark(start_node, nodes, 0)
    return nodes

def traverse_and_mark(start_node, nodes, pos):
    if start_node is None:
        return
    if pos >= len(nodes):
        return
```

第 8 章 二叉树
