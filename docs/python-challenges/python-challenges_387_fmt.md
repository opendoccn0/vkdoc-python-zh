# 问题：节点的高度为 1，因此这里必须考虑当前层级

`return` `get_height(left_node) + current_level == height` `and` `get_height(right_node) + current_level == height`

## 验证

你用引言中的数字构建树，并调用刚刚创建的方法。此外，你通过删除对右子树的引用来修改树。然后再次调用这些函数。

```python
def main():
    _4 = example_trees.create_number_tree()
    TreeUtils.nice_print(_4)
    print("#nodes:", count_nodes(_4))
    print("is_full?:", is_full(_4))
    print("is_perfect?:", is_perfect(_4))
    print()
```

# 第 8 章 二叉树