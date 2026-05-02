# **递归下降**

**return reverse_string**(remaining) + first_char

**Python 快捷方式** 通过以下调用可以更简单地实现： reversed_text = text[::-1]

reversed_text = "".join(reversed(text))

然而，此任务旨在让你了解递归。

**验证**

为了进行测试，请使用以下输入，这些输入展示了正确的操作：

第 3 章 递归

@pytest.mark.parametrize("input, expected",

[("A", "A"), ("ABC", "CBA"),

("abcdefghi", "ihgfedcba")])

**def** test_reverse_string(input, expected):

**assert** reverse_string(input) == expected

**3.3.5 解法 5：列表求和（**★★✩✩✩**）**

编写函数 sum_rec(values)，用于递归计算给定列表中所有值的总和。不允许调用内置功能 sum()。

**示例**

**输入**

**结果**

[1, 2, 3]

[1, 2, 3, -7]

**算法** 使用递归定义计算部分和，只要 *sum*( *values*( *0*)) = *values*[0]

*sum*( *values*( *0* ... *n*))

= *values*[0] + *sum*( *values*(1 ... *n*))

直到只剩下一个元素。如引言所述，使用一个辅助函数很有用，它包含实际的处理逻辑。这里将列表中的当前值加到递归确定的结果上：

**def** sum_rec(values):

**return** sum_helper(values, 0)

**def** sum_helper(values, pos):

