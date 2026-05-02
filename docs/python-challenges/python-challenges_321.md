# **4a) 检查包含该数字的整个游戏区域是否仍然有效**

**if is_valid_position(board, row, col, num)**

**board[row][col] = num**

**优化结果** 得益于你的优化——顺便提一句，这些优化并未导致可读性或可理解性方面的任何限制——你可以避免尝试许多永远无法达到目标的求解路径。即使对于更复杂的游戏区域，在我的 iMac（i7 4Ghz）上，也总能在大约 1 分钟内确定解。

采用朴素实现方式（每一步都进行全局棋盘检查）时，对于更复杂的棋盘，运行时间超过了 20 分钟。而第一次优化在大约 3.5 分钟后找到解，结合思路 2 和思路 3 后，运行时间缩短至大约 1 分钟。

**7.4.6 解法 6：数学运算符检查器（★★★★✩）**

本任务涉及一个数学倾向的谜题。给定一组数字和另一组可能的运算符，你需要找出所有能得到目标值的组合。数字的顺序不能改变。不过，可以在数字之间插入任意一个来自可能运算符集合的运算符（第一个数字之前除外）。

编写函数 `all_combinations_with_value(n)`，用于确定所有能得到作为参数传入的值的组合。针对数字 1 到 9 以及运算符 +、− 和数字拼接进行测试。从函数 `find_all_combinations(values)` 开始，该函数接收相应的数字作为参数。

**示例**

仅以数字 1、2 和 3 为例，考虑两种组合：

1 + 2 + 3 = 6

1 + 23 = 24

总的来说，这些数字允许以下不同的组合：

**输入**

**结果（all_combinations()）**

[1, 2, 3]

{12−3=9, 123=123, 1+2+3=6, 1+2−3=0, 1−2+3=2, 1−23=−22, 1−2−3=−4,

1+23=24, 12+3=15}

第 7 章 高级递归

假设你想从给定的数字 1 到 9 以及可用的运算符集合（+、− 和数字拼接）中生成值 100。例如，可以这样实现：1 + 2 + 3 − 4 + 5 + 6 + 78 + 9 = 100

总共应确定以下变体：

**输入**

**结果（allCombinationsWithValue()）**

[1+23−4+5+6+78−9, 123+4−5+67−89, 123−45−67+89, 12+3−4+5+67+8+9,

1+23−4+56+7+8+9, 12−3−4+5−6+7+89, 123−4−5−6−7+8−9, 1+2+34−5+67−8+9,

12+3+4+5−6−7+89, 123+45−67+8−9, 1+2+3−4+5+6+78+9]

**算法** 首先，在高层面上对问题进行细分：通过调用函数 `all_combinations()` 计算出所有可能的组合，然后使用 `find_by_value()` 搜索那些计算结果为目标值的组合：

**def** all_combinations_with_value(base_values, desired_value):

    all_combinations = **find_all_combinations**(base_values)

    **return find_by_value**(all_combinations, desired_value)

**def** find_by_value(all_combinations, desired_value):

    **return** {key **for** key, value **in** all_combinations.items() **if** value == desired_value}

为了计算组合，将输入拆分为左侧部分和右侧部分。这产生了三个需要解决的子问题，即 *l* + *r*、*l − r* 和 *lr*，其中 *l* 和 *r* 代表输入的左侧和右侧部分。使用函数 `eval()` 计算结果。

如果只剩下一个数字，这就是结果，并且构成递归终止条件。

**def** find_all_combinations(digits):

    # **递归终止**

    **if** len(digits) == 0:

        **return** {}

    **if** len(digits) == 1:

        last_digit = digits[0]

        **return** {last_digit: last_digit}

    # **递归下降**

    left = digits[0]

第 7 章 高级递归

    right = digits[1:]

    results = find_all_combinations(right)

    # **创建所有组合**

    solutions = {}

    **for** expression, value **in** results.items():

        right_expr = str(expression)

        solutions[str(left) + "+" + right_expr] = \

            eval(str(left) + "+" + right_expr)

        solutions[str(left) + "-" + right_expr] = \

            eval(str(left) + "-" + right_expr)

        solutions[str(left) + right_expr] = \

            eval(str(left) + right_expr)

    **return** solutions

这种变体相当容易理解，但缺点是这里再次生成了各种部分列表。由于数字列表可能相当短，这并不重要。尽管如此，作为一个小优化，让我们来看一个使用位置指针的变体。

**def** find_all_combinations(digits):

    **return** __all_combinations_helper(digits, 0)

**def** __all_combinations_helper(digits, pos):

    # **递归终止：最后一个数字**

    # **无需计算，直接返回数字**

    **if** pos == len(digits) - 1:

        last_digit = digits[len(digits) - 1]

        **return** {last_digit: last_digit}

    # **递归下降**

    results = __all_combinations_helper(digits, pos + 1)



