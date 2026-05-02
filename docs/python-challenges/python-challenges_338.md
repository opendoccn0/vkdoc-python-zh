# **递归终止条件**

**if** row >= max_row:

**return** True

solved = False

col = 0

**while** col < max_col **and not** solved:

**if is_valid_position**((board, col, row):

**place_queen**(board, col, row)

