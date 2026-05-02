# **将一列的所有值收集到一个列表中**

column_values = [board[row][x] **对于** row **在** range(9) 范围内]

**如果未** all_desired_numbers(column_values):

**返回** False

**返回** True

第 7 章 高级递归

**def** check_boxes(board):

**对于** y_box **在** range(3) 范围内:

**对于** x_box **在** range(3) 范围内:

box_values = collect_box_values(board, y_box, x_box)

**如果未** all_desired_numbers(box_values):

**返回** False

**返回** True

以下辅助函数仍然起着重要作用：

**def** collect_box_values(board, y_box, x_box):

box_values = [ ]

**对于** y **在** range(3) 范围内:

**对于** x **在** range(3) 范围内:

real_y = y_box * 3 + y

real_x = x_box * 3 + x

box_values.append(board[real_y][real_x])

**返回** box_values

**def** all_desired_numbers(all_collected_values):

relevant_values = list(all_collected_values)

