# **重要，否则最后一个序列可能不会被考虑** **if** len(current_subsequence) >= len(longest_subsequence):

longest_subsequence = current_subsequence

**return** longest_subsequence

务必注意 for 循环之后的额外检查——否则，最后一个序列将无法正确作为结果返回。

**微优化** 应进一步优化检查。如你所见，赋值和将值添加到当前临时列表的操作在每个情况下都会发生。因此，这些操作可以与条件判断分离，并写成如下形式：**for** current_value **in** values:

**if** current_value < last_value:



