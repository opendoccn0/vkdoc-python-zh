# **递归终止：检查是否为十六进制系统中的一位数字**

**if** n <= 15:

**return** as_hex_digit(n)

remainder, last_digit = **divmod**(n, 16)

