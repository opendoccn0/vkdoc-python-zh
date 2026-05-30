# 为了先处理左子树，此处顺序是相反的

`nodes_to_process.push(current_node.right)`

`nodes_to_process.push(current_node.left)`

为了尽可能保持类比的一致性，集合能够存储 `None` 值会很有帮助。这样你就可以在从栈中取出元素时进行一次 `None` 检查，而其余源代码则无需特殊处理。

## 后序遍历算法（★★★★✩）

在后序遍历中，你也使用一个栈来临时存储稍后需要处理的节点。然而，在这三种遍历算法中，该算法面临的挑战最大，实现起来也颇为棘手，因为后序遍历虽然从根节点开始，但必须在访问完左子树和右子树之后才能执行操作。因此，与前两种算法相比，这里有一个有趣的变化。在前两种算法中，元素一旦从栈中取出，就会被处理且不再触碰。而在后序遍历的实现中，一个元素可能会通过 `peek()` 被检查两次或更多次，之后才会被移除。

这次，我们先看源代码，然后再做进一步解释：

```python
def postorder_iterative(start_node, action):
    if start_node is None:
        return

    nodes_to_process = Stack()
    current_node = start_node
    last_node_visited = None

    while not nodes_to_process.is_empty() or current_node is not None:
        if current_node is not None:
```