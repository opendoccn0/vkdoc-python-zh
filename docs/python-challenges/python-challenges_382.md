# **递归下降两个子树**

**返回** check_if_nodes_and_values_are_symmetric(left.right, right.left, check_value) **and** \

check_if_nodes_and_values_are_symmetric(left.left, right.right,

check_value)

第 8 章 二叉树

**验证**

你构建引言中的两棵树，并调用刚刚创建的函数。第一棵树是已知的。另一棵树是专门为此示例使用 `create_symmetric_number_tree()` 显式创建的：之后，你添加值为 4 的节点，这会故意破坏对称性。

**def** main():

root = example_trees.create_number_tree()

TreeUtils.nice_print(root)

**print**("对称:", **is_symmetric**(root))

root2 = create_symmetric_number_tree()

TreeUtils.nice_print(root2)

**print**("对称:", **is_symmetric**(root2))

