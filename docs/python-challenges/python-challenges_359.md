# **递归下降**

**if** value1 < current_value **and** value2 < current_value:

**return** find_lca(start_node.left, value1, value2)

第 8 章 二叉树

**if** value1 > current_value **and** value2 > current_value:

**return** find_lca(start_node.right, value1, value2)

