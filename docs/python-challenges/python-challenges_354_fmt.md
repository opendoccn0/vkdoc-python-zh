# 向右下降

`if` `peek_node.right` `is not None and` \
`last_node_visited != peek_node.right`:

`current_node = peek_node.right`

`else`:

```python
if peek_node.right is not None and \
last_node_visited != peek_node.right:
    current_node = peek_node.right
else:
```