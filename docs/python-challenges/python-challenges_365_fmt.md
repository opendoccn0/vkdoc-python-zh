# 中序遍历

`results[level] = results.get(level, 0) + current_node.item`

`traverse_depth_first(current_node.right, level + 1, results)`