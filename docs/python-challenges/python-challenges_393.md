# **包含子元素，如果不完整则标记**

**if** current.left **is not None**:

to_process.enqueue(current.left)

**else**:

missing_node = True

**if** current.right **is not None**:

to_process.enqueue(current.right)

**else**:

missing_node = True

