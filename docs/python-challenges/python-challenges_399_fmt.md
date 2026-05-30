# 递归下降

`traverse_and_mark(start_node.left, node_exists, pos * 2 + 1)`

`traverse_and_mark(start_node.right, node_exists, pos * 2 + 2)`

最后，你需要检查列表中是否存在未被标记为 `True` 的位置。

在这种情况下，你会检测到该树不是完全二叉树。其实现如下：

```python
def all_assigned(node_exists):
    for exists in node_exists:
        if not exists:
            return False
    return True
```

如果你记得内置函数 `all()`，可以缩短实现——我保留辅助函数是因为它能更清晰地传达算法逻辑。

```python
def all_assigned(node_exists):
    return all(node_exists)
```

呼，到目前为止工作量相当大，而且你需要运用几个技巧。从积极的方面看，这个算法是可行的。稍后我会展示该算法，以及基于这些思路完全转换为递归处理的版本。

然而，不利的一面是，根据树的大小，你需要占用相当多的额外内存。让我们看看如何通过使用纯递归变体来避免这个问题。

## 递归算法

目标是消除列表的使用，仅通过递归方式工作。因此，之前创建的 `traverse_and_mark()` 函数是一个很好的起点。由于不允许使用列表作为数据存储，你需要将节点数量作为参数传入。

第 8 章 二叉树

```python
def is_complete_rec(start_node):
    return __is_complete_rec_helper(start_node, 0, count_nodes(start_node))

def __is_complete_rec_helper(start_node, pos, node_count):
    if start_node is None:
        return True
    if pos >= node_count:
        return False
    if not __is_complete_rec_helper(start_node.left, 2 * pos + 1,
                                    node_count):
        return False
    if not __is_complete_rec_helper(start_node.right, 2 * pos + 2,
                                    node_count):
        return False
    return True
```

如果没有中间步骤，要递归地表述这个任务会很有挑战性——至少对我来说是这样，因为位置计算逻辑的技巧很难在脱离列表的情况下推导出来。这几行代码能实现如此功能，着实令人印象深刻。

## 验证

同样，你需要构建树并在测试后对其进行修改。如果单独移除节点 `H` 或 `I`，或者同时移除两者，那么完全性就不再成立。

```python
def main():
    F = create_completness_example_tree()
    TreeUtils.nice_print(F)
    print("is_complete?", is_complete(F))
    print("is_complete_rec?", is_complete_rec(F))
```