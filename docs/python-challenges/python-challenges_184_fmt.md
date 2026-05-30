# 检查左右是否相等，并重复直到出现差异

`same_value = values[left] == values[right]`

`left += 1`

`right -= 1`

**return** `same_value`

除了这种变体，你还可以利用已知最大步数这一事实，并在违反回文性质时直接终止循环：

```python
def is_palindrome_short(values):
    for i in range(len(values) // 2):
        if values[i] != values[len(values) - 1 - i]:
            return False
    return True
```

**Python 快捷方式** 当然，通过调用内置功能 `[::-1]` 可以更简单地实现整个过程：

```python
def is_palindrome_shorter(values):
    return values == values[::-1]
```

请记住，对于这种方法，在极少数数据量非常大的情况下，会生成原始数据的逆序变体，因此需要两倍的内存。

## 第 6 章 数组

### 验证

对于单元测试（此处仅展示递归变体的部分内容），请使用上述示例中的输入。输入和期望值被提取为一个函数，因为它们也用作其他两个变体的参数化。

```python
def values_and_expected():
    return [(["A", "Test", " -- ", "Test", "A"], True), (["Max", "Mike", "Mike", "Max"], True), (["Tim", "Tom", "Mike", "Max"], False)]

@pytest.mark.parametrize("values, expected", values_and_expected())
def test_is_palindrome_rec(values, expected):
    result = is_palindrome_rec(values)
    assert result == expected
```

### 6.3.4 解法 4：原地旋转（★★★✩✩）

#### 解法 4a：迭代法（★★★✩✩）

在引言部分，我展示了如何旋转数组。现在尝试原地旋转（即不创建新数组）。你的任务是顺时针旋转一个二维正方形数组 90 度。编写通用函数 `rotate_inplace(values2dim)` 来迭代实现此操作。

**示例**

对于一个 6 × 6 的数组，可视化效果如下：

```
1 2 3 4 5 6    F G H I J 1
J K L M N 7    E T U V K 2
I V W X O 8 => D S Z W L 3
H U Z Y P 9    C R Y X M 4
G T S R Q 0    B Q P O N 5
F E D C B A    A 0 9 8 7 6
```

### 算法

定义四个角的位置 `TL`、`TR`、`BL` 和 `BR`，分别对应各自的角。从左到右、从上到下移动，并按图 6-3 所示逻辑复制。

```
copy
TL
move
TR
BL
BR
```

***图 6-3.** 原地旋转的过程*

对 `TL` 的所有邻居逐层重复此过程，直到到达 `TR`（其他角的邻居同理）。然后每次向内移动一个位置，直到 `BL` 和 `BR` 相交。让我们逐步阐明这个过程。

**起点** 给定以下数组：

```
1 2 3 4 5 6
J K L M N 7
I V W X O 8
H U Z Y P 9
G T S R Q 0
F E D C B A
```

**步骤 1：** 首先，通过将所有值复制到各自的目标位置来旋转外层，如下所示：

```
F G H I J 1
E K L M N 2
D V W X O 3
C U Z Y P 4
B T S R Q 5
A 0 9 8 7 6
```

**步骤 2：** 继续向内一层：

```
F G H I J 1
E T U V K 2
D S W X L 3
C R Z Y M 4
B Q P O N 5
A 0 9 8 7 6
```

**步骤 3：** 继续直到达到最内层：

```
F G H I J 1
E T U V K 2
D S Z W L 3
C R Y X M 4
B Q P O N 5
A 0 9 8 7 6
```

对于所示的处理步骤，变量 `offset` 决定了你所在的层，因此需要 `width/2` 步。根据层数，可以获取要复制的位置数量，这通过一个内层循环实现。数组中的相应位置根据其位置计算，如图所示。使用辅助变量也使复制变得容易。

```python
def rotate_inplace(values2dim):
    max_y, max_x = get_dimension(values2dim)
    height = max_y - 1
    width = max_x - 1
    offset = 0
    while offset <= width // 2:
        current_width = width - offset * 2
        for idx in range(current_width):
```