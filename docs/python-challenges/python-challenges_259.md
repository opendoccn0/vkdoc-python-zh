# **递归下降：检查插入、删除和修改**

insert_in_first = __edit_distance_helper(str1, str2, pos1,

pos2 - 1)

delete_in_first = __edit_distance_helper(str1, str2, pos1 - 1,

pos2)

change = __edit_distance_helper(str1, str2, pos1 - 1, pos2 - 1)

