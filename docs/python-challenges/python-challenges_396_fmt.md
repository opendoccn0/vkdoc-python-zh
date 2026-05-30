# 现在你从根节点向下遍历树

`traverse_and_mark(start_node, node_exists, 0)`

`return all_assigned((node_exists)`

接下来，我们继续遍历树并填充列表。有趣的是，这里使用前序、中序还是后序遍历并不重要。唯一重要的是根据上述计算规则确定位置。

## 第 8 章 二叉树

```python
def traverse_and_mark(start_node, node_exists, pos):
```