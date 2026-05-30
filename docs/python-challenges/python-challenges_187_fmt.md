# 手动操作大致如下

`list("A 0 9 8 7 6".replace(" ", ""))`

`assert values == expected`

`def to_list(text):`

`return list(text.replace(" ", ""))`

我特意展示了将文本表示转换为二维数组的几种变体。我更喜欢第二种变体，尤其是在使用函数 `to_list(text)` 时，该函数会移除空格，然后将字符串格式化为列表。

## 6.3.5 解法 5：宝石棋盘初始化（★★★✩✩）

### 解法 5a：初始化（★★★✩✩）

初始化一个二维矩形数组，其中包含基于随机数的数值，这些数值代表不同类型的钻石或宝石。约束条件是，初始状态下，水平或垂直方向上不得连续放置三个相同类型的钻石。

![图 15](img/index-353_1.jpg)

第 6 章 数组

编写函数 `init_jewels_board(width, height, num_of_colors)`，该函数将生成一个给定大小和不同类型钻石数量的有效数组。

**示例**

对于四种不同的颜色和形状，由数字表示的钻石随机分布可能如下所示：

```
2 3 3 4 4 3 2
1 3 3 1 3 4 4
4 1 4 3 3 1 3
2 2 1 1 2 3 2
3 2 4 4 3 3 4
```

为了说明这一点，图 6-4 展示了另一个示例。

*图 6-4. 宝石棋盘的图形化表示*

第 6 章 数组

**算法** 首先，创建一个大小合适的数组。然后，使用函数 `select_valid_jewel()` 逐行、逐位置地填充基于随机数的值，该函数返回钻石类型的数值。在此方法中，必须确保刚选择的随机数不会在水平或垂直方向上形成三个一排。

```python
def init_jewels_board(width, height, num_of_colors):
    board = [[0 for x in range(width)] for y in range(height)]
    for y in range(height):
        for x in range(width):
            board[y][x] = select_valid_jewel(board, x, y, num_of_colors)
    return board

def select_valid_jewel(board, x, y, num_of_colors):
    next_jewel_nr = -1
    is_valid = False
    while not is_valid:
        next_jewel_nr = random.randint(1, num_of_colors)
        is_valid = not check_horizontally(board, x, y, next_jewel_nr) and \
                   not check_vertically(board, x, y, next_jewel_nr)
    return next_jewel_nr
```

**注意：关于初始化的要点**

函数 `select_valid_jewel()` 仍需优化。目前，你无法确定某个位置一定能找到有效数字，例如，对于以下只有两种类型且位置为 `*` 的配置，1 和 2 都不是有效值，因为两者都会导致三个一排：

```
11*
```

第 6 章 数组

然而，即使只有两个值，有效分布也是存在的，这一点从棋盘黑白格交替分布中显而易见。解决上述弱点的一种方法是选择更强大的算法，例如使用回溯的算法。

还有另一个弱点：从小范围数值中生成随机数通常会多次产生相同的数字，但这个数字可能已经被检查过了。必须避免这种情况。为此，可以将所有先前选择的随机数存储在一个集合中。此外，还需要检查是否所有预期和可能的数字都已被尝试过。这个简短的列表表明，这比最初预期的要复杂得多。

现在，让我们继续检查水平和垂直方向。起初，你可能会认为需要从当前位置开始，向左、向右以及向上、向下检查。然而，如果你更仔细地重读任务说明，它指出不允许存在长度为三或更长的链。因为你从上到下、从左到右填充游戏区域，所以当前位置的右侧和下方不存在需要检查的钻石。因此，你可以将检查范围限制在左侧和上方。此外，你不需要检查更长的链，因为如果识别出长度为三的链，更长的链就不可能发生。

基于这些初步考虑，你可以使用两个辅助函数来检查水平和垂直方向上的相邻字段，只需验证它们是否都与初始字段具有相同的值。

```python
def check_horizontally(board, x, y, jewel_nr):
    top1 = get_at(board, x, y - 1)
    top2 = get_at(board, x, y - 2)
    return top1 == jewel_nr and top2 == jewel_nr

def check_vertically(board, x, y, jewel_nr):
    left1 = get_at(board, x - 1, y)
    left2 = get_at(board, x - 2, y)
    return left1 == jewel_nr and left2 == jewel_nr
```

第 6 章 数组

在访问数组时，负偏移量可能导致无效的数组索引。因此，你实现了函数 `get_at()`，该函数主要负责检查边界，并在超出游戏区域时返回值 -1。该值在游戏区域中永远不会出现，因此在比较时会被视为没有形成链。

此外，你再次使用了函数 `get_dimension()`。

```python
def get_at(values, x, y):
    max_y, max_x = get_dimension(values)
    if x < 0 or y < 0 or y >= max_y or x >= max_x:
        return -1
    return values[y][x]

def get_dimension(values2dim):
    if isinstance(values2dim, list):
        return (len(values2dim), len(values2dim[0]))
    if isinstance(values2dim, np.ndarray):
        return values2dim.shape
    raise ValueError("unsupported type", type(values2dim))
```

**注意：少量源代码 vs. 小而多的方法**

在这个例子中，我遵循定义小辅助函数的策略，这虽然增加了源代码的数量，但另一方面，功能可以在隔离状态下得到很好的描述和测试。此外，这种方法通常允许在易于理解和概念化的层面上表达源代码。在许多情况下，这使得扩展可以轻松集成。

### 附加任务的解法：检查对角线（★★★✩✩）

添加对角线的检查。这应使示例中的配置无效，特别是因为右下角以粗体标记的数字 3 形成的对角线。

第 6 章 数组

**算法** 从一个位置检查四个对角线似乎比检查水平和垂直方向耗时得多。理论上，每个位置有四个方向。和（几乎）往常一样，多花点时间思考问题是个好主意。如果你遵循这个建议，你可能会找到解决方案：在这种情况下，从一个位置开始，只需检查左上和右上对角线就足够了，因为从上方位置的角度来看，这相当于检查左下和右下对角线，如下所示：

```
X X
X X
X X
```

因此，可以使用两个辅助变量分别表示西北和东北方向的位置，实现对角线检查，并在函数 `select_valid_jewel()` 中调用：

```python
def check_diagonally(board, x, y, jewel_nr):
    up_left1 = get_at(board, x - 1, y - 1)
    up_left2 = get_at(board, x - 2, y - 2)
    up_right1 = get_at(board, x + 1, y - 1)
    up_right2 = get_at(board, x + 2, y - 2)
    return (up_left1 == jewel_nr and up_left2 == jewel_nr) or \
           (up_right1 == jewel_nr and up_right2 == jewel_nr)

def select_valid_jewel(board, x, y, num_of_colors):
    next_jewel_nr = -1
    is_valid = False
    while not is_valid:
        next_jewel_nr = random.randint(1, num_of_colors)
```

is_valid = `not` `check_horizontally(board, x, y, next_jewel_nr)` `and` \
`not` `check_vertically(board, x, y, next_jewel_nr)` `and` \

`not` `check_diagonally(board, x, y, next_jewel_nr)`

`return` `next_jewel_nr`

## 第 6 章 数组

### 验证

为了验证现在是否生成了正确的游戏区域，我们生成并输出一个大小为 5 × 3、包含四种钻石的游戏区域，如下所示：

```python
>>> import random
>>> import numpy as np
>>> board = init_jewels_board(5, 3, 4)
>>> np.array(board)
array([[3, 4, 3, 3, 2],
       [4, 4, 1, 2, 3],
       [1, 1, 3, 3, 2]])
```

### 解决方案 5b：有效性检查（★★★✩✩）

在此子任务中，你需要验证一个现有的游戏区域。作为挑战，必须返回一个违规列表。为矩形数组实现函数 `check_board_validity(board2dim)`。

#### 示例

为了尝试有效性检查，使用引言中的游戏区域，此处已特别标记：

```python
values_with_errors = [[2, 3, 3, 4, 4, 3, 2],
                      [1, 3, 3, 1, 3, 4, 4],
                      [4, 1, 4, 3, 3, 1, 3],
                      [2, 2, 1, 1, 2, 3, 2],
                      [3, 2, 4, 4, 3, 3, 4]]
```

由于对角线问题，应产生以下错误：

```
['Invalid at x=3 y=2 hor=False, ver=False, dia=True',
 'Invalid at x=2 y=3 hor=False, ver=False, dia=True',
 'Invalid at x=4 y=4 hor=False, ver=False, dia=True']
```

## 第 6 章 数组

### 算法

有效性检查可以基于你之前实现的函数轻松开发。你需要检查游戏区域每个位置的水平、垂直和对角线方向是否存在三个连续相同的宝石。如果发现此类违规，则生成相应的错误消息。

```python
def check_board_validity(board2dim):
    errors = []
    max_y, max_x = get_dimension(board2dim)
    for y in range(max_y):
        for x in range(max_x):
            current_jewel = board2dim[y][x]
            has_chain_hor = check_horizontally(board2dim, x, y, current_jewel)
            has_chain_ver = check_vertically(board2dim, x, y, current_jewel)
            has_chain_dia = check_diagonally(board2dim, x, y, current_jewel)
            if has_chain_hor or has_chain_ver or has_chain_dia:
                error_msg = "Invalid at x={} y={} hor={}, ver={}, dia={}".format(
                    x, y, has_chain_hor, has_chain_ver, has_chain_dia)
                errors.append(error_msg)
    return errors
```

### 验证

为了尝试有效性检查，首先使用引言中的游戏区域，并从中创建一个 NumPy 数组：

```python
>>> values_with_errors = [[2, 3, 3, 4, 4, 3, 2],
                          [1, 3, 3, 1, 3, 4, 4],
                          [4, 1, 4, 3, 3, 1, 3],
                          [2, 2, 1, 1, 2, 3, 2],
                          [3, 2, 4, 4, 3, 3, 4]]
>>> array_with_errors = np.array(values_with_errors)
```

## 第 6 章 数组

你的功能应因三个有问题的对角线而产生以下错误消息。两次调用均应如此。

```python
>>> check_board_validity(values_with_errors)
['Invalid at x=3 y=2 hor=False, ver=False, dia=True',
 'Invalid at x=2 y=3 hor=False, ver=False, dia=True',
 'Invalid at x=4 y=4 hor=False, ver=False, dia=True']
>>> check_board_validity(array_with_errors)
['Invalid at x=3 y=2 hor=False, ver=False, dia=True',
 'Invalid at x=2 y=3 hor=False, ver=False, dia=True',
 'Invalid at x=4 y=4 hor=False, ver=False, dia=True']
```

随后，将有问题的数字替换为一个尚未使用的数字，例如数字 5，并重新测试该函数，预期不会产生冲突：

```python
def test_check_board_validity_no_conflicts():
    values = [[2, 3, 3, 4, 4, 3, 2],
              [1, 3, 3, 1, 3, 4, 4],
              [4, 1, 4, 5, 3, 1, 3],
              [2, 2, 5, 1, 2, 3, 2],
              [3, 2, 4, 4, 5, 3, 4]]
    errors = check_board_validity(values)
    assert errors == []
```

### 6.3.6 解决方案 6：宝石盘消除

#### 钻石（★★★★✩）

挑战在于从矩形游戏区域中删除所有水平、垂直或对角线方向上三个或更多连续连接的钻石，然后使用它们上方的钻石填充由此产生的空白区域（即，大致类似于自然界中重力的作用方式）。以下是一个示例，展示了消除和下落过程如何重复多次，直到不再发生变化。为清晰起见，空白处显示为 `_`。

## 第 6 章 数组

**迭代 1：**

```
1 1 1 2 4 4 3   消除   _ _ _ _ 4 4 _   下落   _ _ _ _ _ _ _
1 2 3 4 2 4 3   =>     1 2 3 4 _ 4 _   =>     1 2 3 4 4 4 _
2 3 3 1 2 2 3   2 3 3 1 2 _ _          2 3 3 1 2 4 _
```

**迭代 2：**

```
_ _ _ _ _ _ _   消除   _ _ _ _ _ _ _   下落   _ _ _ _ _ _ _
1 2 3 4 4 4 _   =>     1 2 3 _ _ _ _   =>     1 2 3 _ _ _ _
2 3 3 1 2 4 _   2 3 3 1 2 4 _          2 3 3 1 2 4 _
```

### 解决方案 6a：消除（★★★★✩）

编写函数 `erase_chains(values2dim)`，该函数从矩形游戏区域数组中消除所有水平、垂直和对角线方向上三个或更多连续钻石的行。

#### 示例

调用该方法会将左侧给出的输出数组转换为右侧所示的结果：

**所有无重叠的链**

```
1 2 3 3 3 4   0 0 0 0 0 0
1 3 2 4 2 4   0 3 0 4 2 0
1 2 4 2 4 4   => 0 0 4 0 4 0
1 2 3 5 5 5   0 0 3 0 0 0
1 2 1 3 4 4   0 0 1 3 4 4
```

**特殊情况：重叠**

```
1 1 1 2   0 0 0 2
1 1 3 4   => 0 0 3 4
1 2 1 3   0 2 0 3
```

### 算法：初步考虑

作为第一种暴力变体，你可以在找到值时直接将其消除。在这种情况下，你搜索长度为 3 或更长的链，然后直接消除这些字段。然而，这有一个关键的弱点：单个钻石可能是多个链的一部分，如上面的示例所示。如果立即删除，可能无法找到所有出现的情况；根据首先执行哪个检查，在以下配置中，其他两个检查会失败。

```
XXX
XX
X X
```

## 第 6 章 数组

第二种想法是稍微修改算法，选择一种表示删除请求的中间表示形式，例如负数，而不是直接删除。在处理完数组中的所有条目后，在单独的过程中执行删除。具体来说，你通过将数组中的所有负值替换为数值 0 来移除它们。

**算法** 第二种想法由函数 `erase_chains(values2dim)` 实现。它首先使用函数 `mark_elements_for_removal(values2dim)` 标记所有要删除的字段。然后使用函数 `erase_all_marked(values2dim)` 删除它们。对于这两种方法，你都是逐个位置进行处理。

首先，你必须检测长度为 3 或更长的链。函数 `find_chains(values2dim, x, y)` 负责此操作。一旦找到链，通过调用 `mark_chains_for_removal(values2dim, x, y, dirs_with_chains)` 来标记它。下一步是确定每个字段是否被标记为删除。如果是，则将存储的值替换为值 0（此处通过调用函数 `blank_value(values2dim)` 实现；关于这个看似多余的间接层的细节将在后面讨论）。

```python
def erase_chains(values2dim):
    mark_elements_for_removal(values2dim)
    return erase_all_marked(values2dim)

def mark_elements_for_removal(values2dim):
    max_y, max_x = get_dimension(values2dim)
    for y in range(max_y):
        for x in range(max_x):
            dirs_with_chains = find_chains(values2dim, x, y)
            mark_chains_for_removal(values2dim, x, y, dirs_with_chains)

def erase_all_marked(values2dim):
    erased_something = False
    max_y, max_x = get_dimension(values2dim)
    for y in range(max_y):
        for x in range(max_x):
            if is_element_marked_for_removal(values2dim[y][x]):
                values2dim[y][x] = blank_value(values2dim)
                erased_something = True
    return erased_something

def is_element_marked_for_removal(value):
    return value < 0

def blank_value(values2dim):
    return 0
```

第 6 章 数组

好的，作为高级文档工程师和翻译员，我将严格遵循您提供的注意事项和示例格式，将给定的英文文本翻译成中文。

现在，我们继续讨论两种更复杂的实现，并开始识别三个或更多相似钻石组成的链。为此，你需要检查所有相关方向是否存在链（同样，优化点在于只需检查右下和左下两个对角线方向）。具体做法是，遍历这些字段，统计相似元素的数量，并在遇到不同元素时停止。如果找到三个或更多相同的值，则该方向会被添加到 `dirs_with_chains` 列表中。一个特殊之处在于，你需要在函数开始时检查当前字段是否为空；我们不希望收集空白格的链。

```python
def find_chains(values2dim, start_x, start_y):
    orig_value = values2dim[start_y][start_x]
    if orig_value == 0:  # 注意：要考虑到这种特殊情况
        return []
    dirs_with_chains = []
    relevant_dirs = (Direction.S, Direction.SW, Direction.E, Direction.SE)
    for current_dir in relevant_dirs:
        length = 1
        dx, dy = current_dir.value
        next_pos_x = start_x + dx
        next_pos_y = start_y + dy
        while is_on_board(values2dim, next_pos_x, next_pos_y) and \
              is_same(orig_value, values2dim[next_pos_y][next_pos_x]):
            length += 1
            next_pos_x += dx
            next_pos_y += dy
        if length >= 3:
            dirs_with_chains.append(current_dir)
    return dirs_with_chains

def is_on_board(values2dim, next_pos_x, next_pos_y):
    max_y, max_x = get_dimension(values2dim)
    return 0 <= next_pos_x < max_x and 0 <= next_pos_y < max_y

def is_same(val1, val2):
    return abs(val1) == abs(val2)
```

第 6 章 数组

事实上，你已经快完成了。唯一缺少的是用于标记删除的函数。你一开始有没有想到这个任务会这么复杂？可能没有吧 :-) 让我们开始工作吧。现在，你需要遍历所有链，并将原始值转换为标记为删除的值。为此，你需要依赖辅助函数 `mark_element_for_removal(orig_value)`，为简单起见，该函数将值转换为负数（对于 `str` 类型，例如，你可以将其转换为小写）。

```python
def mark_chains_for_removal(values, start_x, start_y, dirs_with_chains):
    orig_value = values[start_y][start_x]
    for current_dir in dirs_with_chains:
        dx, dy = current_dir.value
        next_x = start_x
        next_y = start_y
        while is_on_board(values, next_x, next_y) and \
              is_same(orig_value, values[next_y][next_x]):
            values[next_y][next_x] = mark_element_for_removal(orig_value)
            next_x += dx
            next_y += dy

def mark_element_for_removal(value):
    return -value if value > 0 else value
```

我想指出的是，这些功能是通过副作用来实现的。在这里，你直接操作传入的数据，这并不坏，因为这些数据不会向外传递。相反，它们都是内部功能。

第 6 章 数组

**验证**

在完成这个令人疲惫的实现之后，让我们也测试一下删除功能：

```python
def test_erase_chains():
    values2dim = [[1, 1, 1, 2, 4, 4, 3],
                  [1, 1, 3, 4, 2, 4, 3],
                  [1, 3, 1, 1, 2, 2, 3]]
    deleted = erase_chains(values2dim)
    expected_board = [[0, 0, 0, 0, 4, 4, 0],
                      [0, 0, 3, 4, 0, 4, 0],
                      [0, 3, 0, 1, 2, 0, 0]]
    assert deleted is True
    assert values2dim == expected_board

def test_erase_chains_example_1():
    values2dim = [[1, 2, 3, 3, 3, 4],
                  [1, 3, 2, 4, 2, 4],
                  [1, 2, 4, 2, 4, 4],
                  [1, 2, 3, 5, 5, 5],
                  [1, 2, 1, 3, 4, 4]]
    deleted = erase_chains(values2dim)
    expected_board = [[0, 0, 0, 0, 0, 0],
                      [0, 3, 0, 4, 2, 0],
                      [0, 0, 4, 0, 4, 0],
                      [0, 0, 3, 0, 0, 0],
                      [0, 0, 1, 3, 4, 4]]
    assert deleted is True
    assert values2dim == expected_board
```

第 6 章 数组

**解决方案 6b：下落 (**★★★✩✩**)**

编写一个原地（inplace）工作的函数`fall_down(values2dim)`，该函数将钻石从上往下落，前提是其位置下方有空间。

**示例**

调用该函数会将左侧给出的输出数组转换为右侧所示的结果：

```
0 1 3 3 0 0 0 0 0 0 0 0
0 1 0 0 0 0 0 0 0 0 0 0
0 0 3 3 0 0 => 0 0 3 3 0 0
0 0 0 3 3 4 0 1 3 3 0 0
0 0 3 0 0 0 0 1 3 3 3 4
```

**算法** 起初，这个任务看起来相对容易解决。然而，由于一些特殊特性，其复杂性增加了。

作为一种可能的实现，让我们从暴力解法开始。从左到右，对所有 x 位置在垂直方向上进行如下检查：从最底行开始，一直到倒数第二行，你测试每一行是否代表一个空白格。如果是这种情况，则使用上一行的值。在这种情况下，上一行的值与空白格进行交换（此处用 `_` 表示，在模型中用值 0 表示）。

```
1 1 _
2 => _ => 1
_ 2 2
```

该过程可以如下实现：

```python
def fall_down_first_try(values2dim):
    max_y, max_x = get_dimension(values2dim)
    for x in range(max_x):
        for y in range(max_y - 1, 0, -1):
            value = values2dim[y][x]
            if is_blank(value):
```

第 6 章 数组