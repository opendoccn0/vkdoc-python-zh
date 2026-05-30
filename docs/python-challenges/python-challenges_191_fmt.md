# 之前的 main 函数

```python
jewels_test_deletion = [list("AACCDE"),
                        list("AA DE"),
                        list("ABCCDE"),
                        list("AB CCD"),
                        list("ABCDDD")]

print_array(jewels_test_deletion)

while erase_chains(jewels_test_deletion):
    print("---------------------------------")
    fall_down(jewels_test_deletion)
    print_array(jewels_test_deletion)
```

期望得到的结果应如下所示：

```
A A C C D E
A A D E
A B C C D E
A B C C D
A B C D D D
C C
A C C
A C C C D
A
A D
```

实现基于字符的补充处理是以下实用提示的主题。你可能也会突然明白为什么在之前的实现中创建了一些看似不重要的辅助函数。

## 第 6 章 数组

### 提示：使用 STR 类型的变体

一些读者可能想知道，当功能看起来非常简单时，我为什么要实现各种辅助函数。原因是，通过这种方式，可以更容易地几乎不加修改地将算法用于其他类型，只需重新定义相应的辅助函数即可，例如：

```python
def blank_value(values2dim):
    if type(values2dim[0][0]) is str:
        return " "
    return 0

def is_blank(value):
    if type(value) is str:
        return value == " " or value == "_" or len(value) == 0
    return value == 0

def is_same(val1, val2):
    if type(val1) is str:
        return val1.lower() == val2.lower()
    return abs(val1) == abs(val2)

def mark_element_for_removal(value):
    if type(value) is str:
        return value.lower()
    return -value if value > 0 else value

def is_element_marked_for_removal(value):
    if type(value) is str:
        return value.islower()
    return value < 0
```

使用所描述的方法可以确保用于确定要删除的链、实际删除以及宝石下落的高级函数甚至不需要调整。

## 第 6 章 数组

### 6.3.7 解法 7：螺旋遍历（★★★★✩）

编写通用方法 `spiral_traversal(values2dim)`，该方法以螺旋形式遍历一个二维矩形数组（或嵌套列表），并将其准备为一个列表。起点在左上角。首先遍历外层，然后遍历下一个内层。

#### 示例

示例如图 6-5 所示。

```
1  2  3  4
12 13 14 5
11 16 15 6
10 9  8  7
```

*图 6-5. 螺旋遍历的基本过程*

对于以下两个数字和字母序列的嵌套列表，展示了螺旋遍历的结果：

```python
numbers = [[1, 2, 3, 4],
           [12, 13, 14, 5],
           [11, 16, 15, 6],
           [10, 9, 8, 7]]

letter_pairs = [["AB", "BC", "CD", "DE"],
                ["JK", "KL", "LM", "EF"],
                ["IJ", "HI", "GH", "FG"]]
```

=>

```
[1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15, 16]
[AB, BC, CD, DE, EF, FG, GH, HI, IJ, JK, KL, LM]
```

#### 面试技巧：明确假设

在着手解决方案之前，务必通过提问来澄清任何约束或特殊要求。在这种情况下，询问原始数据是否应为矩形。这里我们假设情况如此。

## 第 6 章 数组

### 算法

让我们从一个想法开始。对于螺旋移动，你从向右移动开始，直到到达边界，然后改变方向向下，再次前进直到到达边界。然后转向左，最后向上到达边界。为了使螺旋逐渐缩小，每次改变方向时，相应的边界必须适当地减小。在操作过程中，正确制定终止条件并不容易。以下观察有所帮助：对于一个 4 × 3 大小的数据集，总步数由 *宽度* ∗ *高度 −* 1 给出，因此 4 ∗ 3 *−* 1 = 12 *−* 1 = 11。

基于这些初步考虑，我们按如下方式实现螺旋遍历：

```python
class Direction(Enum):
    RIGHT = (1, 0)
    DOWN = (0, 1)
    LEFT = (-1, 0)
    UP = (0, -1)

def spiral_traversal(values2dim):
    pos_x = 0
    pos_y = 0
    min_x = 0
    min_y = 1
    max_y, max_x = get_dimension(values2dim)
    results = []
    dir = Direction.RIGHT
    steps = 0
    all_steps = max_y * max_x

    while steps < all_steps:
```