# 将前驱线条向右缩进

**for** `i` **in** `range(len(lines))`:

`lines[i]` = " " + `spacing(line_length)` + `lines[i]`

`nodes_per_level` = `pow(2, level)`

`node_line` = ""

`connection_line` = ""

**for** `pos` **in** `range(nodes_per_level)`:

`current_node` = `all_nodes[offset + pos]`

`node_line` += `draw_node(current_node, line_length)`

`node_line` += `spacing_between_nodes(tree_height, level)`

第 8 章 二叉树

`connection_line` += `draw_connections(current_node, line_length)`

`connection_line` += `spacing_between_connections(tree_height, level)`

`lines.append(node_line)`

`lines.append(connection_line)`