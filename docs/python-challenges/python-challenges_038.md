# **递归下降**

**return is_palindrome_simple_recursive**(remainder)

**return** False

然而，所描述和实现的方法会导致许多子数组或子列表的复制和提取。通过保留思路但使用一个技巧对算法进行最小修改，可以避免这种开销。

第 3 章 递归

**优化算法** 不使用副本，而是仍然使用原始数据结构。你包含两个位置标记 `left` 和 `right`，它们最初覆盖整个数组或列表。现在检查由这些位置引用的左右值是否匹配。如果匹配，则将位置标记向内侧各移动一个位置，并递归调用整个过程。重复此过程，直到左侧位置指针到达或越过右侧位置指针。

实现更改如下：

**def** is_palindrome_recursive_optimized(values):

**return** is_palindrome_recursive_in_range(values, 0, len(values) - 1) **def** is_palindrome_recursive_in_range(values, left, right):

