# 非常巧妙，元组 `(node, level)`

`to_process.enqueue((start_node, 0))`

**while not** `to_process.is_empty()`:

`current_node_and_level = to_process.dequeue()`

`current_node = current_node_and_level[0]`

`level = current_node_and_level[1]`

**if** `level` **not in** `result`:

`result[level] = 0`

`result[level] += current_node.item`

第 8 章 二叉树

**if** `current_node.left` **is not None**:

`to_process.enqueue((current_node.left, level + 1))`

**if** `current_node.right` **is not None**:

`to_process.enqueue((current_node.right, level + 1))`

**return** `result`

**深度优先搜索算法** 有趣的是，无论遍历类型如何，同样的功能都可以通过深度优先搜索轻松实现。下面以中序遍历实现，前序和后序遍历的变体以注释形式给出：

```python
def level_sum_depth_first(root):
    results = {}
    traverse_depth_first(root, 0, results)
    return dict(sorted(results.items()))

def traverse_depth_first(current_node, level, results):
    if current_node:
```