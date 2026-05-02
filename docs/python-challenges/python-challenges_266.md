# **递归下降：检查插入、删除和修改**

insert = __edit_distance_memo(str1, str2, pos1, pos2 - 1, values)

delete = __edit_distance_memo(str1, str2, pos1 - 1, pos2, values)

change = __edit_distance_memo(str1, str2, pos1 - 1, pos2 - 1, values)

