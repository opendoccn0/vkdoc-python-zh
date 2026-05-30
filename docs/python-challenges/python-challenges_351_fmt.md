# 继续处理右后继

`current_node = current_node.right`

前序遍历算法（★★✩✩✩）有趣的是，前序遍历相当简单，因为子树的根节点总是最先被处理，然后才处理左子树和右子树。

为此，你再次使用一个栈，初始时将当前节点压入栈中。只要栈不为空，就取出栈顶元素并执行所需操作。然后，如果左右子节点存在，则将它们压入栈中。需要注意的是，压入的顺序与读取的顺序相反。为了让左子树先被处理，你必须先将右节点压入栈中，再压入左节点。重复此过程直到栈为空。对于示例中的树，将得到以下序列：

| `current_node` | `Stack` | `Action(s)` |
| :--- | :--- | :--- |
| `d4` | `[d4]` | 开始：压入 `d4` |
| `d4` | `[b2, f6]` | 弹出并处理 `d4`，压入 `f6`，压入 `b2` |
| `b2` | `[a1, c3, f6]` | 弹出并处理 `b2`，压入 `c3`，压入 `a1` |
| `a1` | `[c3, f6]` | 弹出并处理 `a1` |
| `c3` | `[f6]` | 弹出并处理 `c3` |
| `f6` | `[e5, g7]` | 弹出并处理 `f6`，压入 `g7`，压入 `e5` |
| `e5` | `[g7]` | 弹出并处理 `e5` |
| `g7` | `[ ]` | 弹出并处理 `g7` |
| 无 | `[ ]` | 结束 |

由此得到以下迭代式前序遍历实现，其结构与递归版本非常相似：

```python
def preorder_iterative(start_node, action):
    if start_node is None:
        return

    nodes_to_process = Stack()
    nodes_to_process.push(start_node)

    while not nodes_to_process.is_empty():
        current_node = nodes_to_process.pop()
        if current_node is not None:
            action(current_node.item)
```