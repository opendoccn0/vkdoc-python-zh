# 对于值为 1, 2 的两个元素，重要的是 => 那么 1 将成为基准元素，不要交换！

**如果** `reference_value > values[high]`:

`swap(values, 0, high)`

请记住，此函数是原地操作（即直接对传入的数据进行操作），因此不返回结果。

## 验证

像往常一样，使用引言中的输入来测试功能：

### 第 6 章 数组

```python
>>> values = [2, 14, 10, 1, 11, 12, 3, 4]
>>> array_split(values, 7)
[2, 1, 3, 4, 7, 14, 10, 11, 12]
>>> array_split_inplace(values, 7)
[2, 4, 3, 1, 7, 12, 10, 14]
```

让我们看看快速排序变体的实际运行情况：

```python
>>> values2 = [7, 2, 14, 10, 1, 11, 3, 12, 4]
>>> array_split_qs(values2)
[2, 1, 3, 4, 7, 14, 10, 11, 12]
>>> array_split_qs_inplace(values2)
>>> values2
[1, 2, 4, 3, 7, 11, 10, 12, 14]
```

由于算法略有不同，第一个变体中的元素保持其在原始数组中的出现顺序。原地变体会交换元素，因此会重新排列。然而，所有较小的值仍然位于基准元素的左侧，所有较大的值位于右侧。

## 6.3.13 解决方案 13：扫雷棋盘（★★★✩✩）

你很可能以前玩过扫雷。提醒一下，这是一款带有解谜元素的有趣小游戏。游戏内容是什么？地雷面朝下放置在游戏区域中。玩家可以选择棋盘上的任意格子。如果揭开一个格子，它会显示一个数字。这个数字表示相邻格子中隐藏了多少颗地雷。然而，如果你运气不好，踩到了地雷格子，就会输掉游戏。你的任务是初始化这样一个游戏区域，并为后续游戏做好准备。

### 解决方案 13a（★★✩✩✩）

编写函数 `place_bombs_randomly(width, height, probability)`，该函数通过前两个参数指定游戏区域的大小，并根据传入的 0.0 到 1.0 之间的概率，随机填充地雷。

### 第 6 章 数组

#### 示例

以下是一个大小为 16 × 7 的游戏区域，其中随机放置了地雷。地雷用星号（`*`）表示，空格用点号（`.`）表示。

```
* * * . * * . * . * * . * . . .
. * * . * . . * . * * . . . . .
. . * . . . . * * * *
. . . * . * * . * * . * * . . .
* * . . . . * . * . . * . . . *
. . * . . * . * * . . * . * * *
. * . * * . * . * * * . . * * .
```

#### 算法

在游戏区域中随机分布地雷的方法如下。

对于每个位置，使用 `random.random()` 生成的随机数和给定的概率来决定是否在该位置放置地雷。

结果会生成一个合适的嵌套列表。这里有一个特殊之处，即游戏区域在四个方向上都扩展了一个位置，如下面的实用提示所述。

```python
def place_bombs_randomly(width, height, probability):
    bombs = [[False for x in range(width + 2)] for y in range(height + 2)]
    for y in range(1, len(bombs) - 1):
        for x in range(1, len(bombs[0]) - 1):
            bombs[y][x] = random.random() < probability
    return bombs
```

**注意：带边界的游戏区域**

对于许多二维算法，需要在边界处进行特殊检查。在某些情况下，在游戏区域周围放置一个特殊的人工边界（一个位置宽）会很有帮助。特别是，这通常可以简化与所有方向相邻单元格的计算，就像这里处理地雷的情况一样。但你必须为边界单元格分配一个中性值。这里简单地使用值 0。不过，有时对于基于字符串的游戏区域，可以使用像 `#` 这样的特殊字符。

### 第 6 章 数组

有了这个人工边界单元格，一些计算会变得更容易。但是，你必须注意边界范围是从 1 到 `len() - 1`——这是另一个容易导致数组常见的差一错误的陷阱。

#### 验证

我们在此省略显式测试，因为一方面你处理的是随机数，单元测试对此没有直接意义。另一方面，算法非常简单，其功能将在后续间接测试。

### 解决方案 13b（★★★✩✩）

编写函数 `calc_bomb_count(bombs)`，该函数根据传入的地雷数组计算相邻格子的地雷数量，并返回相应的数组。

#### 示例

对于大小为 3 × 3 和 5 × 5 的游戏区域（包括随机分布的地雷），计算结果如下：

```
* . . B 2 1 . * * . . 2 B B 3 1
. . * => 1 3 B * . * * . B 6 B B 1
. . * 0 2 B * * . . . => B B 4 3 2
* . . * . B 6 4 B 1
* * * . . B B B 2 1
```

#### 算法

要计算相邻格子中地雷的数量，你需要依次考虑每个格子。这里利用了特殊的边界，因此无需进行范围检查或特殊处理。首先，你初始化一个适当大小的二维数组，所有值设为 0，假设相邻格子中没有地雷。如果一个格子代表地雷，则使用值 9 作为指示。如果格子中没有地雷，则必须检查所有八个相邻格子，看它们是否有地雷。在这种情况下，地雷计数器增加 1。利用已知的罗盘方向枚举及其在 x 和 y 方向上的增量值，可以简化计算。

### 第 6 章 数组

```python
def calc_bomb_count(bombs):
    max_y, max_x = get_dimension(bombs)
    bomb_count = [[0 for x in range(max_x)] for y in range(max_y)]
    for y in range(1, max_y - 1):
        for x in range(1, max_x - 1):
            if not bombs[y][x]:
                for current_dir in Direction:
                    dx, dy = current_dir.to_dx_dy()
                    if bombs[y + dy][x + dx]:
                        bomb_count[y][x] += 1
            else:
                bomb_count[y][x] = 9
    return bomb_count
```

为了更好地理解，这里再次展示枚举 `Direction`：

```python
from enum import Enum

class Direction(Enum):
    N = (0, -1)
    NE = (1, -1)
    E = (1, 0)
    SE = (1, 1)
    S = (0, 1)
    SW = (-1, 1)
    W = (-1, 0)
    NW = (-1, -1)

    def to_dx_dy(self):
        return self.value
```

#### 验证

为了检查实现，使用 3 × 3 的分布，但你必须相应地考虑边界单元格。到目前为止，地雷的建模基于一个二维的布尔值嵌套列表。使用图形表示并进行相应转换不是更实用吗？让我们将其视为一个单元测试。

### 第 6 章 数组

```python
def create_bomb_array_and_expected():
    bombs1 = ["*..",
              "..*",
              "..*"]
    result1 = ["B21",
               "13B",
               "02B"]
    bombs2 = [".**..",
              "*.**.",
              "**...",
              "*..*.",
              "***.."]
    result2 = ["2BB31",
               "B6BB1",
               "BB432",
               "B64B1",
               "BBB21"]
    return [(to_bool_array(bombs1), to_int_array(result1)),
            (to_bool_array(bombs2), to_int_array(result2))]

@pytest.mark.parametrize("bombs, expected",
                         create_bomb_array_and_expected())
def test_calc_bomb_count(bombs, expected):
    result = calc_bomb_count(bombs)
    assert result == expected
```

让我们再看看辅助函数。首先，你有一个地雷分布的文本表示，使用`to_bool_array()`将其转换为所需的数组数据结构。在此过程中，你无需担心生成边界字段。辅助函数`to_int_array()`更进一步，将文本数字转换为相应的`int`值，并特别将地雷表示为`B`。

## 第 6 章 数组

辅助函数如下所示：