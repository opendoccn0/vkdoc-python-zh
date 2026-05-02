# PEP 8 不推荐使用 `len(values) == 0`

**if not** preorder_values **or not** inorder_values:

**return None**

root_value = preorder_values[0]

root = BinaryTreeNode(root_value)

