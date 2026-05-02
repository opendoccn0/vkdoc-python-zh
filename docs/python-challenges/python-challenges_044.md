# **注意：故意写错以作演示**

**def** infinite_recursion(value):

infinite_recursion(value)

**def** factorial_no_abortion(number):

**return** number * factorial_no_abortion(number - 1)

第 3 章 递归

有时调用本身也是错误的，仅仅因为没有传递递减后的数值：



