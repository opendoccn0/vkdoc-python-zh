# 层级变化

```python
if level != node_level:
    level = node_level
    line_length = subtree_width(tree_height - 1 - level)
    lines.append(node_line)
    lines.append(connection_line)
    for i in range(len(lines)):
        lines[i] = " " + additional_left_spacing + \
            spacing(line_length) + lines[i]
    node_line = ""
    connection_line = ""
    node_line += draw_node(current_node, line_length)
    node_line += spacing_between_nodes(tree_height, level)
    connection_line += draw_connections(current_node, line_length)
    connection_line += spacing_between_connections(tree_height, level)
```