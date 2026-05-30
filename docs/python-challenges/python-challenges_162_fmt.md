# 向右复制 n 个位置

```python
for i in range(len(values) - 1, adjusted_n - 1, -1):
    values[i] = values[i - adjusted_n]
copy_temp_buffer_to_start(temp_buffer, values)
return values
```

```python
def fill_temp_with_last_n(values, n):
    temp_buffer = np.arange(n)
    for i in range(n):
        temp_buffer[i] = values[len(values) - n + i]
    return temp_buffer
```

```python
def copy_temp_buffer_to_start(temp_buffer, values):
    for i in range(len(temp_buffer)):
        values[i] = temp_buffer[i]
```

这里还有一个提示：刚刚介绍的旋转函数在内存方面可能不是最优的，特别是当 `n` 的值非常大且数组本身也很大时，但对于我们的示例来说，这无关紧要。有趣的是，简单版本在内存方面会更好，尽管由于频繁的复制操作可能相当慢。

## 6.1.2 多维数组

在本节中，我将简要讨论多维数组。由于在实践中更常见且易于直观想象，我将只讨论二维数组。[^2]

使用二维矩形数组，你可以模拟一个游戏场地，例如数独谜题或由字符表示的地形。为了更好地理解和介绍，让我们看一个例子。假设 `#` 代表边界墙，`$` 代表可收集的物品，`P` 代表玩家，`X` 代表关卡的出口。这些字符用于描述如下游戏场地：

[^2]: 在其他语言中，多维数组通常实现为数组的数组，因此不一定是矩形的。在 Python 中，嵌套列表也是如此，但 NumPy 数组并非如此，它们总是矩形的。

```
################
## P ##
#### $ X ####
###### $ ######
################
```

在 Python 中，可以使用二维数组进行处理，你可以基于转换为列表的字符串来构建它，如下所示：

```python
def main():
    world = np.array([list("################"),
                      list("## P ##"),
                      list("#### $ X ####"),
                      list("###### $ ######"),
                      list("################")])
    print_array(world)
```

```python
def print_array(values):
    max_y, max_x = get_dimension(values)
    for y in range(max_y):
        for x in range(max_x):
            value = values[y][x]
            print(value, end=" ")
        print()
```

```python
def get_dimension(values):
    if isinstance(values, list):
        return len(values), len(values[0])
    if isinstance(values, np.ndarray):
        return values.shape
    raise ValueError("unsupported type", type(values))
```

在上面的代码中，你可以看到辅助函数 `get_dimension(values)`，它用于确定列表和 NumPy 数组的维度。这样，无论使用哪种类型，都无需担心。更详细的解释请参见第 6.1.4 小节。

让我们运行模块 `TWO_DIM_ARRAY_WORLD_EXAMPLE.PY` 来查看输出功能的效果。在后续内容中，我会不时地引用类似的内容。除了调试之外，控制台输出非常有用，尤其是对于多维数组。