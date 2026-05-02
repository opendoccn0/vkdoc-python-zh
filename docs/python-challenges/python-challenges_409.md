# **层序遍历**

**if** current_node **is not None**:

to_process.enqueue((current_node.left, level + 1))

to_process.enqueue((current_node.right, level + 1))

第 8 章 二叉树

**else**:



