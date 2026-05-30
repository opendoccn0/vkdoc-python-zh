# 递归下降

`is_left_bst = True`

`is_right_bst = True`

**if** `node.left` **is not None**:

`is_left_bst = node.left.item < node.item and is_bst(node.left)`

**if** `node.right` **is not None**:

`is_right_bst = node.right.item > node.item and is_bst(node.right)` **返回** `is_left_bst and is_right_bst`

## 验证

你构建示例中的树，并调用刚刚创建的函数。你还应用两个修改并再次检查。

```python
def main():
    _4 = create_integer_number_tree()
    _2 = _4.left
    _6 = _4.right
    TreeUtils.nice_print(_4)
    print("is_bst(_4):", is_bst(_4))
    print("is_bst(_2):", is_bst(_2))
    print("is_bst(_6):", is_bst(_6))
```

第 8 章 二叉树