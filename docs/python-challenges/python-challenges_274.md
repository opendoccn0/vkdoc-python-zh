# **但这两个字母都不属于结果**

lcs1 = __lcs_helper(str1, str2, pos1, pos2 - 1)

lcs2 = __lcs_helper(str1, str2, pos1 - 1, pos2)

**return** lcs1 **if** len(lcs1) > len(lcs2) **else** lcs2

**修改后的算法** 或者，你可以从前向后运行，直到到达字符串末尾。有趣的是，几乎总是产生相同的结果，因为对于从末尾开始的变体，只有对于第二个输入组合，你会得到 XY 而不是 AB 作为结果。

在这个变体中，如果字母相同，你必须将它们添加到前面。此外，现在必须通过增加相应位置来模拟跳过不匹配的字符。总而言之，实现变化如下：

**def** lcs_from_start(str1, str2):

**return** __lcs__from_start_helper(str1, str2, 0, 0)

**def** __lcs__from_start_helper(str1, str2, pos1, pos2):

