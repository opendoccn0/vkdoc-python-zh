# **递归下降：在下半部分继续搜索**

lower_half = sorted_values[0: mid_pos]

**return** binary_search(lower_half, search_for)

**if** search_for > sorted_values[mid_pos]:

