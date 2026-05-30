# B 被交换到前面

第 9 章 搜索与排序

`return "".join(char_values)`

`def swap_positions(list, pos1, pos2):`

`list[pos1], list[pos2] = list[pos2], list[pos1]`

因为在交换时，B 也可能移动到前面，所以较低的位置指针必须保持不变。在接下来的某一步中，该 B 将再次被移回后面。

这个巧妙的算法使得在一次遍历中将所有 A 排列在 B 之前成为可能。

## 解答 2b：三个字母的分区（★★★★✩）

编写函数 `partition3(text)`，该函数将一个由字母 A、B 和 C 组成的给定序列（以字符串形式给出）分区为一个有序序列，其中所有 A 出现在 B 之前，而 B 又出现在 C 之前。除了字母，这也可以想象成旗帜的颜色。那么它被称为荷兰国旗问题。

**算法** 从两个字母（或颜色）扩展到三个字母采用了类似的想法，但需要更多技巧和特殊处理。你再次从数组或列表的开头开始，但使用三个位置标记：`low`、`mid` 和 `high`。

最初，第一个和中间字符的位置标记位于位置 0，`high` 的位置标记位于末尾位置。如果找到一个 A，则 `low` 和 `mid` 的位置向右移动一位。

在此之前，较低范围内的最后一个字符与当前（中间）字符交换。如果你读取到一个 B，则只有中间位置向末尾移动。如果当前字符是 C，则将其交换到后面。然后，上部区域的位置标记减 1。

```python
def partition3(char_values):
    low = 0
    mid = 0
    high = len(char_values) - 1

    while mid <= high:
        if char_values[mid] == 'A':
            swap_positions(char_values, low, mid)
            low += 1
            mid += 1
        elif char_values[mid] == 'B':
            mid += 1
        else:
            swap_positions(char_values, mid, high)
            high -= 1
```

第 9 章 搜索与排序