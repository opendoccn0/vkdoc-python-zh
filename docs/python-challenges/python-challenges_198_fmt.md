# 将列中的所有值收集到一个列表中

```python
column_values = [board[row][x] for row in range(9)]

if not all_desired_numbers(column_values):
    return False

return True
```

你可能想知道，将值收集到一个集合中是否更可取。虽然这对于完全填满的数独谜题来说显而易见且效果良好，但如果你也允许空字段存在，那么将数据收集到集合中会使后续检查变得复杂。

无论如何，这两种检查都依赖于以下辅助函数：

```python
def all_desired_numbers(all_collected_values):
    if len(all_collected_values) != 9:
        raise ValueError("不是 9 个待处理的值")

    one_to_nine = {1, 2, 3, 4, 5, 6, 7, 8, 9}
    values_set = set(all_collected_values)
    return one_to_nine == values_set
```

我想明确指出辅助函数 `all_desired_numbers()` 的优雅之处。它用简洁的方式统一了多种情况：实际上，你需要检查收集到的值不包含重复项，并且恰好有九个不同的数字。

根据你的实现，你不需要检查长度。但你还是这么做了，以便通过异常来防范粗心导致的错误。通过将值转换为集合，并与期望值的集合进行比较，这个过程既简洁又高效。

接下来，你需要检查每个大小为 3 × 3 的九宫格。这乍听起来并不容易。但稍微思考一下：你可以使用两个嵌套循环来遍历 3 × 3 的宫格。再用两个嵌套循环来遍历每个宫格内对应的 x 和 y 值。通过简单的乘法和加法，就可以推导出原始数组中相应的索引值。

通过遵循之前提出的将值收集到列表中的思路，最后再与期望的目标数字集（1 到 9）进行比较，实现过程就不再那么令人望而生畏了。

第 6 章 数组

```python
def check_boxes(board):
```