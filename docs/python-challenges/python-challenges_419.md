# **递归下降：分成两半**

mid_pos = len(to_sort) // 2

left = to_sort[0: mid_pos]

第 9 章 搜索与排序

result_left = **merge_sort**(left)

right = to_sort[mid_pos: len(to_sort)]

result_right = **merge_sort**(right)

