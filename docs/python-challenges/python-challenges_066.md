# **递归终止：检查是否为二进制系统中的一位数字**

**if** n <= 1:

**return** str(n)

remainder, last_digit = **divmod**(n, 2)

