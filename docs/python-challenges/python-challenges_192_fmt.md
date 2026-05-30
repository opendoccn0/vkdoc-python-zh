# 操作

`results.append(values2dim[pos_y][pos_x])`

**if** `dir == Direction.RIGHT`:
    **if** `pos_x < max_x - 1`:
        `pos_x += 1`
    **else**:
        `dir = Direction.DOWN`
        `max_x -= 1`

第 6 章 数组

**if** `dir == Direction.DOWN`:
    **if** `pos_y < max_y - 1`:
        `pos_y += 1`
    **else**:
        `dir = Direction.LEFT`
        `max_y -= 1`

**if** `dir == Direction.LEFT`:
    **if** `pos_x > min_x`:
        `pos_x -= 1`
    **else**:
        `dir = Direction.UP`
        `min_x += 1`

**if** `dir == Direction.UP`:
    **if** `pos_y > min_y`:
        `pos_y -= 1`
    **else**:
        `dir = Direction.RIGHT`
        `min_y += 1`