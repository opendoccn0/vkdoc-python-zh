# 再次尝试，但这两个字母都不属于结果

`lcs1 = __lcs_with_memo(str1, str2, pos1, pos2 - 1, values)`

`lcs2 = __lcs_with_memo(str1, str2, pos1 - 1, pos2, values)`

`lcs = lcs1` **如果** `len(lcs1) > len(lcs2)` **否则** `lcs2`