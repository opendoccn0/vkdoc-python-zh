# **尝试所有 4 个基本方向**

up = find_way_out(values, x, y - 1)

left = find_way_out(values, x + 1, y)

down = find_way_out(values, x, y + 1)

right = find_way_out(values, x - 1, y)

found_a_way = up **or** left **or** down **or** right



