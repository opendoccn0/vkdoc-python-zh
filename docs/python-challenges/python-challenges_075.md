# **递归下降**

**return is_power_of_2**(n // 2)

对于初始检查，使用了一个小技巧 `return n==1`，其效果如下：

*n* < 0 : False（负数，因此永远不等于 1）

*n* = 0 : False（0 ≠ 1）

*n* = 1 : True（1 = 1）

让我们看一下该实现的简短版本。在我看来，上面的版本更易于理解。此外，在第一个版本中，递归终止和递归下降更加清晰。

**def** is_power_of_2_short(n):

**return** n == 1 **or** n > 0 **and** n % 2 == 0 **and** is_power_of_2_short(n // 2)

**解法 8b：递归求幂（★★✩✩✩）**

编写递归函数 `power_of(value, exponent)`，将给定的正整数以第二个参数指定的正数为指数进行乘方运算。例如，调用 `power_of(4, 2)` 应返回 4 的平方，即计算 4² = 16。不得使用内置功能 `pow()` 或运算符 `**`。

**算法** 递归调用该方法，并将该数字与自身调用的结果相乘，直到指数达到 0 或 1。此外，每次调用时需将指数减 1。

第 3 章 递归

**def** power_of(value, exponent):

**if** exponent < 0:

**raise** ValueError("exponent must be >= 0")

