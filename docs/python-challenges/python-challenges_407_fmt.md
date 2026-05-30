# 层序遍历

`current_node_and_level = to_process.dequeue()`

`current_node = current_node_and_level[0]`

`node_level = current_node_and_level[1]`

`line_length = subtree_width(tree_height - 1 - level)`