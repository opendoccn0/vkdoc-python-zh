# 注意：逆序：最大的圆盘优先

```python
for i in range(n, 0, -1):
    source.push(i)
    action = lambda: print_towers(n + 1, source, helper, destination)
    action()
    move_tower_v2(n, source, helper, destination, action)
```

`move_tower_v2()` 的实现只是多了一个 `action` 参数。这使得在递归终止时可以执行一个动作。

```python
def move_tower_v2(n, source, helper, destination, action):
    if n == 1:
        elem_to_move = source.pop()
        destination.push(elem_to_move)
        print("移动圆盘:", elem_to_move, ":", source, "->", destination)
        action()
    else:
        move_tower_v2(n - 1, source, destination, helper, action)
        move_tower_v2(1, source, helper, destination, action)
        move_tower_v2(n - 1, helper, source, destination, action)
```

## Tower 类

我们来创建 `Tower` 类，它使用一个字符串进行标识，并使用一个栈来存储圆盘：

```python
class Tower:
    def __init__(self, name):
        self.name = name
        self.__values = Stack()

    def __str__(self):
        return "Tower [" + self.name + "]"

    def push(self, item):
        self.__values.push(item)

    def pop(self):
        return self.__values.pop()
```

## 在 Stack 类中的新增内容

你可以重用第 5.3.2 节中构建的 `Stack` 类，但还需要添加两个函数：

```python
def size(self):
    return len(self.__values)

def get_at(self, pos):
    return self.__values[pos]
```

## 塔的控制台输出

在第 4 章关于字符串的内容中，你在第 4.2.16 节的练习 16 中学习了绘制塔的第一种变体。利用在那里学到的知识，你可以适当地修改实现。首先，用 `draw_top()` 绘制塔的顶部。然后，用 `draw_slices()` 绘制圆盘，最后用 `draw_bottom()` 绘制底部边界线。

```python
def print_tower(self, max_height):
    height = self.values.size() - 1
    visual = self.draw_top(max_height, height)
    visual += self.draw_slices(max_height, height)
    visual += self.draw_bottom(max_height)
    return visual

def draw_top(self, max_height, height):
    visual = [" " * max_height + self.name + " " * max_height]
    for i in range(max_height - height - 1, 0, -1):
        visual.append(" " * max_height + "|" + " " * max_height)
    return visual

def draw_slices(self, max_height, height):
    visual = []
    for i in range(height, -1, -1):
        value = self.values.get_at(i)
        padding = max_height - value
        visual.append(" " * padding + "#" * value + "|" +
                      "#" * value + " " * padding)
    return visual

def draw_bottom(self, height):
    return ["-" * (height * 2 + 1)]
```

## 输出所有塔

最后，你将输出功能整合到以下函数中，以并排打印表示为三个列表的塔：

```python
def print_towers(max_height, source, helper, destination):
    tower1 = source.print_tower(max_height)
    tower2 = helper.print_tower(max_height)
    tower3 = destination.print_tower(max_height)
    for (a, b, c) in zip(tower1, tower2, tower3):
        print(a + " " + b + " " + c)
```

## 验证

为了测试，调用该函数。输出显示了正确的操作：

```
>>> solve_tower_of_hanoi_v2(2)
Tower Of Hanoi 2
A B C
| | |
#|# | |
##|## | |
------- ------- -------
移动圆盘：1: 柱 [A] -> 柱 [B]
A B C
| | |
| | |
##|## #|# |
------- ------- -------
移动圆盘：2: 柱 [A] -> 柱 [C]
A B C
| | |
| | |
| #|# ##|##
------- ------- -------
移动圆盘：1: 柱 [B] -> 柱 [C]
A B C
| | |
| | #|#
| | ##|##
------- ------- -------
```

## 7.4.2 解法 2：编辑距离（★★★★✩）

对于两个字符串，计算它们之间（不区分大小写）需要多少次修改；也就是说，如何通过一次或多次应用以下任一操作将一个字符串转换为另一个字符串：

• 添加一个字符（`+`），

• 删除一个字符（`-`），或

• 更改一个字符（`~`）。

编写函数 `edit_distance(str1, str2)`，该函数逐个字符地尝试这三种操作，并递归地检查剩余部分。

### 示例

对于所示的输入，需要进行以下修改：

| 输入 1 | 输入 2 | 结果 | 操作 |
| :--- | :--- | :--- | :--- |
| “Micha” | “Michael” | Micha Michae Michael | e l |
| “rapple” | “tables” | *UDSSOH* N o *UDSSOHV* N o *UDSEOHV* N o *UDEOHV* N o *WDEOHV* *V* | |

### 算法

让我们开始考虑如何继续。如果两个字符串匹配，则编辑距离为 0。如果其中一个字符串不包含（更多）字符，则到另一个字符串的距离就是另一个字符串中剩余的字符数。这意味着需要多次插入相应的字符。这定义了递归终止条件。

否则，从两个字符串的开头开始检查，并逐个字符进行比较。如果它们相同，则向字符串末尾移动一个位置。如果它们不同，则检查三种不同的修改：

1. **插入**：对下一个字符进行递归调用

2. **删除**：对下一个字符进行递归调用

3. **替换**：对下一个字符进行递归调用

你检查三种可能的路径，然后从这三个值中计算出最小值。

实现方式如下：

```python
def edit_distance(str1, str2):
    return __edit_distance_helper(str1.lower(), str2.lower(),
                                  len(str1) - 1, len(str2) - 1)

def __edit_distance_helper(str1, str2, pos1, pos2):
```