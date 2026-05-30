# 尝试所有 6 种变体

```python
print("水壶 1:", current_jug1, " / 2: ", current_jug2)
min_2_1 = min(current_jug2, (size1 - current_jug1))
min_1_2 = min(current_jug1, (size2 - current_jug2))

result = __solve_water_jugs_rec(size1, size2, desired_liters,
                                0, current_jug2, already_tried) or \
         __solve_water_jugs_rec(size1, size2, desired_liters,
                                current_jug1, 0, already_tried) or \
         __solve_water_jugs_rec(size1, size2, desired_liters,
                                size1, current_jug2, already_tried) or \
         __solve_water_jugs_rec(size1, size2, desired_liters,
                                current_jug1, size2, already_tried) or \
         __solve_water_jugs_rec(size1, size2, desired_liters,
                                current_jug1 + min_2_1,
                                current_jug2 - min_2_1,
                                already_tried) or \
         __solve_water_jugs_rec(size1, size2, desired_liters,
                                current_jug1 - min_1_2,
                                current_jug2 + min_1_2,
                                already_tried)
already_tried[key] = result
return result
return False
```

## 第 7 章 高级递归

### 注意：可能的陷阱

在实现此功能时，你可能会想到简单地独立检查所有六种变体，就像你为了确定迷宫的所有出口所做的那样。然而，恐怕这是不对的，因为这样会允许在一个步骤中执行多个操作。因此，每次只能检查一个步骤。只有在失败的情况下，才继续尝试另一个步骤。

因此，下面展示的变体是不正确的——它能检测到解决方案，但会执行额外的、部分令人困惑的步骤：

```c
// 直观，但错误，因为可能执行 2 个或更多步骤
action_empty1 = __solve_water_jugs_rec(size1, size2, desired_liters,
                                       0, current_jug2, already_tried);
action_empty2 = __solve_water_jugs_rec(size1, size2, desired_liters,
                                       current_jug1, 0, already_tried);
action_fill1 = __solve_water_jugs_rec(size1, size2, desired_liters,
                                      size1, current_jug2, already_tried);
action_fill2 = __solve_water_jugs_rec(size1, size2, desired_liters,
                                      current_jug1, size2, already_tried);
min_2_1 = min(current_jug2, (size1 - current_jug1))
action_fillup1_from2 = __solve_water_jugs_rec(size1, size2, desired_liters,
                                              current_jug1 + min_2_1,
                                              current_jug2 - min_2_1,
                                              already_tried);
min_1_2 = min(current_jug1, (size2 - current_jug2))
action_fillup2_from1 = __solve_water_jugs_rec(size1, size2, desired_liters,
                                              current_jug1 - min_1_2,
                                              current_jug2 + min_1_2,
                                              already_tried);
```

### 验证

让我们在 Python 命令行中确定示例组合的解：

```python
>>> print(solve_water_jugs(4, 3, 2))
水壶 1: 0 / 2: 0
第 7 章 高级递归
水壶 1: 4 / 2: 0
水壶 1: 4 / 2: 3
水壶 1: 0 / 2: 3
水壶 1: 3 / 2: 0
水壶 1: 3 / 2: 3
水壶 1: 4 / 2: 2
已解决 水壶 1: 0 / 2: 2
True
```

让我们尝试一个反例，使用两个 4 升的水桶，目标为 2 升：

```python
>>> print(solve_water_jugs(4, 4, 2))
水壶 1: 0 / 2: 0
水壶 1: 4 / 2: 0
水壶 1: 4 / 2: 4
水壶 1: 0 / 2: 4
False
```

## 7.4.8 练习 8：所有回文子串（★★★★✩）

在此任务中，你需要确定一个给定的单词是否包含回文，如果包含，则找出是哪些。编写递归函数 `all_palindrome_parts_rec(input)`，该函数确定传入字符串中所有至少包含两个字母的回文，并按字母顺序排序后返回。2

### 示例

| 输入 | 结果 |
| :--- | :--- |
| "BCdedCB" | ["BCdedCB", "CdedC", "ded"] |
| "aBaLottoLL" | ["aBa", "LL", "LottoL", "otto", "tt"] |
| "racecar" | ["aceca", "cec", "racecar"] |

2 当然，在此任务中，你对空字符串和单个字符不感兴趣，尽管严格来说，根据定义它们也是回文。

### 第 7 章 高级递归

#### 算法

对于长度至少为 2 的文本，此问题分解为三个子问题：

1.  整个文本是回文吗？
2.  左侧缩短的部分是回文吗（针对从右侧开始的所有位置）？
3.  右侧缩短的部分是回文吗（针对从左侧开始的所有位置）？

为了更好地理解，请看初始值 `LOTTOL` 的处理过程：
1) `LOTTOL`
2) `OTTOL`, `TTOL`, `TOL`, `OL`
3) `LOTTO`, `LOTT`, `LOT`, `LO`

之后，将左右两侧同时向内移动一个字符，并重复检查以及此过程，直到位置重叠。对于此示例，检查继续如下：
1) `OTTO`
2) `TTO`, `TO`
3) `OTT`, `OT`

最后，在最后一步中，只剩下一个检查，因为其他子串仅由一个字符组成：
1) `TT`
2) `T`
3) `T`

如前所述多次应用的那样，这里使用了一个两步变体。在这种情况下，第一个方法主要初始化结果对象，然后适当地启动递归调用。

基于这个逐步的过程，让我们如下实现回文子串的检查：

```python
def all_palindrome_parts_rec(input):
    results = set()
    __all_palindrome_parts_rec(input, 0, len(input) - 1, results)
    return results
```

### 第 7 章 高级递归

```python
def __all_palindrome_parts_rec(input, left, right, results):
```