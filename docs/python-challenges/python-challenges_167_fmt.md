# 第 6 章 数组

## 访问值

在访问时，指定坐标有两种变体：一种是 `[x][y]`，另一种是 `[y][x]`（如果你更倾向于按行思考的话）。

在不同的开发者之间，这可能会导致误解和讨论。

如果你编写一个访问函数，比如 `get_at(values, x, y)`，并在其中处理各自的偏好，就可以稍微缓解这个问题。在介绍部分，我将使用这个访问函数，之后会切换到直接数组访问：

```python
def get_at(values, x, y):
    return values[y][x]
```

## 入门示例

你的任务是将一个数组向左或向右旋转 90 度。让我们看看向右旋转两次的情况：

```
1111 4321 4444
2222 => 4321 => 3333
3333 4321 2222
4444 4321 1111
```

让我们尝试稍微形式化这个过程。实现旋转最简单的方法是创建一个新数组，然后适当地填充它。为了确定公式，我们使用具体的示例数据，这有助于理解（`xn` 和 `yn` 代表新坐标；在下面的内容中，向左旋转和向右旋转分别显示在左侧/右侧）：

```
x 0123
y ----
0 ABCD
1 EFGH

xn 01 xn 01
yn -- yn --
0 DH 0 EA
1 CG 1 FB
2 BF 2 GC
3 AE 3 HD
```

你可以看到，一个 4 × 2 的数组变成了一个 2 × 4 的数组。

旋转基于以下计算规则，其中 `max_x` 和 `max_y` 是各自的最大坐标：

```
原始 -> 新 _x 新 _y
向左旋转: (x,y) -> y max_x - x
向右旋转: (x,y) -> max_y - y x
```

有了这些知识，你就可以开始实现：首先通过调用 `np.empty()` 创建一个大小合适的数组，然后逐行、逐位置地遍历原始数组。基于上述公式，旋转可以如下实现：

```python
class RotationDirection(Enum):
    LEFT_90 = auto()
    RIGHT_90 = auto()

def rotate(values, dir):
    orig_length_y, orig_length_x = values.shape
    rotated_array = np.empty((orig_length_x, orig_length_y), values.dtype)
    for y in range(orig_length_y):
        for x in range(orig_length_x):
            max_x = orig_length_x - 1
            max_y = orig_length_y - 1
            orig_value = values[y][x]
            if dir == RotationDirection.LEFT_90:
                new_x = y
                new_y = max_x - x
                rotated_array[new_y][new_x] = orig_value
            if dir == RotationDirection.RIGHT_90:
                new_x = max_y - y
                new_y = x
                rotated_array[new_y][new_x] = orig_value
    return rotated_array
```

让我们看看在 Python 命令行中的操作：

```python
def main():
    letters = np.array([["A", "B", "C", "D"],
                        ["E", "F", "G", "H"]])
    left_rotated = rotate(letters, RotationDirection.LEFT_90)
    print(left_rotated)
    right_rotated = rotate(letters, RotationDirection.RIGHT_90)
    print(right_rotated)
```

最后，调用 `print()` 显示了向左和向右旋转 90 度后的数组：

```
[['D' 'H']
 ['C' 'G']
 ['B' 'F']
 ['A' 'E']]

[['E' 'A']
 ['F' 'B']
 ['G' 'C']
 ['H' 'D']]
```

## 建模方向

你会在各种用例中遇到方向。当然，可以简单地使用枚举来建模它们。在二维数组的上下文中，在枚举中定义所有基本方向，并同时定义 x 和 y 方向的偏移量，这非常方便，并且极大地提高了可读性和可理解性。为了更好地管理增量值，我提供了一个 `to_dx_dy()` 函数：

```python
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

    @classmethod
    def provide_random_direction(cls):
        random_index = randrange(len(list(Direction)))
        return list(Direction)[random_index]
```

### 提示：随机数

在示例中，你看到了函数 `randrange()`，它生成范围从 0 到指定边界（不含）的随机数。另一种选择是 `random.randint()`。要获取一个大于或等于 0.0 且小于 1.0 的随机数，请使用调用 `random.random()`。例如，如果你想模拟骰子的点数，可以这样实现：

```python
dice_eyes = random.randint(1, 6)
```

## 示例：随机遍历

为了更深入地探讨方向处理，我们来开发一个游戏场地的遍历方法。每当碰到数组边界时，就随机选择一个与当前方向不同的新方向：

```python
def main():
    world = np.array([list("ABCDEF"),
                      list("GHIJKL"),
                      list("MNOPQR"),
                      list("abcdef"),
                      list("ghijkl")])
    dir = Direction.provide_random_direction()
    print("Direction:", dir.name)
    pos_x = 0
    pos_y = 0
    steps = 0
    while steps < 25:
        print(world[pos_y][pos_x], " ", end="")
        dx, dy = dir.to_dx_dy()
        if not is_on_board(world, pos_x + dx, pos_y + dy):
            dir = select_new_dir(world, dir, pos_x, pos_y)
            dx, dy = dir.to_dx_dy()
            print("\nNew Direction:", dir.name)
        pos_x += dx
        pos_y += dy
        steps += 1

def select_new_dir(world, dir, pos_x, pos_y):
    old_dir = dir
    while True:
        dir = Direction.provide_random_direction()
        dx, dy = dir.to_dx_dy()
        if old_dir != dir and is_on_board(world, pos_x + dx, pos_y + dy):
            break
    return dir
```

在这个任务中，你马上会接触到另一个有用的函数 `is_on_board()`。它的任务是检查传入的 x-y 值对于数组是否有效，这里假设数组是矩形的。

```python
def is_on_board(values, next_pos_x, next_pos_y):
    max_y, max_x = values.shape
    return 0 <= next_pos_x < max_x and 0 <= next_pos_y < max_y
```

如果你启动 `RANDOM_TRAVERSAL_DIRECTION_EXAMPLE.PY` 模块，你会得到类似下面的输出，它很好地展示了方向的变化。输出受限于最大步数 25。因此，最后只找到了 3 个字母。

```
Direction: SE
A H O d k
New Direction: N
e Q K E
New Direction: SW
J O b g
New Direction: N
a M G A
New Direction: E
B C D E F
New Direction: SW
K P c
```

3 虽然这对 NumPy 数组总是成立，但在使用嵌套列表模拟数组时，这并不总是成立。

# 第 6 章 数组

**提示：在边界使用缓冲区的变体**

特别是对于二维数组以及对相邻单元格的访问，在每个边界字段添加一个未使用的元素以避免特殊情况可能很有用，如下所示用 X 表示：

```
XXXXXXXXX
X       X
X       X
X       X
XXXXXXXXX
```

使用这个技巧，你总是有八个相邻的单元格。这有助于避免程序中的特殊处理。例如，在遍历数组时也是如此。你可以不用检查数组边界，而只检查是否到达了边界字段。有时使用一个中性元素（例如值 0）会很方便，因为它不会影响计算。

## 6.1.3 典型错误

不仅在访问数组时，而且尤其是在那里，你会发现大量潜在的错误来源，特别是以下几点：

• **差一错误：** 有时你在访问时会差一个元素，因为，例如，索引计算包含错误，比如加 1 或减 1 来修正索引，或者使用 `<`、`<=`、`>` 或 `>=` 比较位置。

• **数组越界：** 类似地，数组的边界有时会被无意中忽略，例如，在比较长度或下界或上界时错误地使用了 `<`、`<=` 或 `>`、`>=`。4

• **维度：** 如前所述，`x` 和 `y` 的表示方式取决于所选的风格。这很容易导致在二维数组中混淆 `x` 和 `y`。

4 因此，在这两种情况下，都建议进行彻底的测试并精心选择测试用例。

如何实现这一点在我的书 *Der Weg zum Java-Profi* [Ind20] 中有描述。

• **矩形特性：** 尽管一个 n × m 数组被假定为矩形，但在 Python 中使用嵌套列表时，情况未必如此。你可以为每一新行指定不同的长度，但许多

好的，作为一名高级文档工程师和翻译员，我将严格遵循您提供的注意事项和示例，将给定的英文文本翻译成中文。

下面的示例使用了矩形数组,5，特别是因为它们仅受 NumPy 支持。原因在于内存中的排列方式以实现最佳性能。

• **中性元素：** 代表*无值*的元素。是 -1 还是 `None`？如果这些是可能的值，你该如何处理？

## 6.1.4 特殊特性

我想指出一些特别之处。实际上，我们开发的所有程序模块几乎都可以用于 NumPy 数组和列表，而无需对函数的算法部分进行太多更改。通常，只需要确定下面所示的大小。这与 Java 和 C++ 等语言中的算法相比是一个显著的优势，后者必须专门为列表和其他类型开发。

对于许多二维数组的算法，你可以使用函数 `get_dimension(values)` 来确定列表和 NumPy 数组的维度。少数示例需要一些手动工作，但很少需要完全重新实现。

```python
def get_dimension(values):
    if isinstance(values, list):
        return len(values), len(values[0])
    if isinstance(values, np.ndarray):
        return values.shape
    raise ValueError("unsupported type", type(values))
```

5 在求职面试中，你应该通过提问来澄清这一点。

对于嵌套列表，它返回行数和第一行的长度。这正好对应于可以通过 NumPy 的 `shape` 属性作为元组获取的维度：

```python
nested_lists = [[0, 1, 2, 3],
                [4, 5, 6, 7],
                [8, 9, 10, 10]]
nested_lists_array = np.array(nested_lists)
print(get_dimension(nested_lists))
print(get_dimension(nested_lists_array))
```

这将产生以下输出：

```
(3, 4)
(3, 4)
```

### 泛化的特殊处理

有时你希望将功能应用于特殊类型，而是应用于一般情况。在此过程中，你偶尔需要使用空值初始化数组或查询数组是否为空。你将在练习 6 的解决方案部分更详细地了解这一点，在该练习中，你希望能够使用包含字母的数组以及包含数字的数组来模拟游戏场地。例如，一个空字段由数值 0、单个空格字符或空字符串表示。你可以将这个通用检查函数 `is_empty_cell(values2dim, x, y)` 表述如下：

```python
def is_empty_cell(values2dim, x, y):
    return is_empty(values2dim[y][x])

def is_empty(value):
    if type(value) is str:
        return value == " " or len(value) == 0
    return value == 0
```

## 6.1.5 回顾：NumPy

到目前为止，你在各种示例中都使用了 NumPy，但它在处理方式上与列表并没有显著不同。这是一个很大的优点。尽管如此，我还是想明确介绍一些东西并指出其他一些东西。

什么是 NumPy？NumPy 代表 Numerical Python，是一个用于处理数组的模块。除了基本功能外，还有用于线性代数和矩阵的数学扩展。

### 基于列表创建 NumPy 数组

让我们快速看一下从列表创建相应的 NumPy 数组是多么容易：

```python
numbers = [1, 2, 3, 4, 5, 6, 7]
numbers_array = np.array(numbers)
firstprimes = [2, 3, 5, 7, 11, 13, 17]
firstprimes_array = np.array(firstprimes)
print(numbers_array)
print(firstprimes_array)
```

你将收到以下输出：

```
[1 2 3 4 5 6 7]
[ 2 3 5 7 11 13 17]
```

整个过程也可以毫无问题地用于二维嵌套列表：

```python
twodim = np.array([["A1", "A2"],
                   ["B1", "B2"],
                   ["C1", "C2"]])
print(twodim)
print(len(twodim)) # 3
print(twodim.size) # 6
print(twodim.shape) # (3, 2)
```

你将得到数组的以下输出（此处未显示长度）：

```
[['A1' 'A2']
 ['B1' 'B2']
 ['C1' 'C2']]
```

### 使用特定值创建 NumPy 数组

有时你想用特殊值预初始化数组；对于数字，这通常是值 0 或 1。NumPy 为此提供了特定的函数：

• `zeros()`
• `ones()`
• `empty()`

让我们调用这些函数来创建数组。请注意，第一个值对应行数，第二个值对应列数。此外，你可以选择指定数据类型。

```python
array_with_zeros = np.zeros((2, 4), dtype='int')
print(array_with_zeros)
array_with_ones = np.ones((5, 10))
print(array_with_ones)
empty_strings_array = np.empty((3, 3), dtype="str")
print(empty_strings_array)
```

这将导致以下输出，说明默认情况下（此处对于 `ones`）选择 float 作为数据类型：

```
[[0 0 0 0]
 [0 0 0 0]]
[[1. 1. 1. 1. 1. 1. 1. 1. 1. 1.]
 [1. 1. 1. 1. 1. 1. 1. 1. 1. 1.]
 [1. 1. 1. 1. 1. 1. 1. 1. 1. 1.]
 [1. 1. 1. 1. 1. 1. 1. 1. 1. 1.]
 [1. 1. 1. 1. 1. 1. 1. 1. 1. 1.]]
[['' '' '']
 ['' '' '']
 ['' '' '']]
```

这样的初始化也可以使用 Python 的内置工具实现，如下所示，但对我来说 NumPy 变体感觉更易于理解：

```python
zeros_with_lists = [[0 for x in range(4)] for y in range(2)]
print(zeros_with_lists)
ones_with_lists = [[1 for x in range(10)] for y in range(5)]
print(ones_with_lists)
empty_string_with_list = [["" for x in range(3)] for y in range(3)]
print(empty_string_with_list)
```

**注意：使用列表推导式的错误变体**

请注意以下陷阱：你可能想使用列表推导式创建类似于上述内容的东西：

```
width = 10

height = 5
```