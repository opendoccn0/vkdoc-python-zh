# 将位置`right_index`向左移动，只要值大于基准且右边界大于或等于左边界

**while** `pivot < values[right_index]` and `right_index >= left_index`: `right_index -= 1`

**if** `left_index < right_index`:

`swap_positions(values, left_index, right_index)`