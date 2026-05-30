# 在列表中向前跳转

```python
offset += nodes_per_level

for line in lines:
    print(line)

def spacing_between_nodes(tree_height, level):
    spacing_length = subtree_width(tree_height - level)
    spacing = " " * spacing_length
    if spacing_length > 0:
        spacing += " "
    return spacing

def spacing_between_connections(tree_height, level):
    spacing_length = subtree_width(tree_height - level)
    return " " * spacing_length
```

**内存优化算法** 接下来，我将介绍一种不需要额外内存的改进版本。它通过层序遍历来渲染树的图形化表示。你使用一个包含单行文本的列表，其中节点行和连接行交替出现。在我看来，之前展示的版本更清晰一些。而下面的版本需要对层级变化进行特殊处理，这在第一个版本中处理得更为自然。

不过，总体而言，它仍然是一个清晰的层序遍历，只是在此情况下的操作稍微复杂一些。

```python
def nice_print(start_node):
    if start_node is None:
        return

    to_process = Queue()
```