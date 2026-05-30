# 递归下降

`previous_line_values = calc_pascal_with_action(n - 1, 动作)`

第 3 章 递归

`new_line = __calc_line(previous_line_values)`

**if** 动作:

动作(new_line)

**return** new_line

在辅助函数 `__calc_line(previous_line)` 中，你可以找到稍微复杂一点的逻辑，用于基于前一行计算新行的值。重要的是要记住，前一行至少包含两个值，并且你不需要求和到最后一个元素，而只需要求和到倒数第二个元素。然而，借助列表推导式，可以相当易懂且简洁地实现如下：

```python
def __calc_line(previous_line):
```