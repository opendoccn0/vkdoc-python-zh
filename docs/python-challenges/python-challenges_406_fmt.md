# 非常巧妙：元组 (节点, 层级)

`to_process.enqueue((start_node, 0))`

第 8 章 二叉树

`tree_height = get_height(start_node)`

`lines = []`

`level = 0`

`node_line = ""`

`connection_line = ""`

`additional_left_spacing = ""`

```
while not to_process.is_empty() and level < tree_height:
```