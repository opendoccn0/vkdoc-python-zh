# 暴力破解，四重嵌套循环

```python
def solve_cubic_simple():
    for a in range(1, 100):
        for b in range(1, 100):
            for c in range(1, 100):
                for d in range(1, 100):
                    if a * a + b * b == c * c + d * d:
                        print("a =", a, " / b =", b, " / c =", c,
                              " / d =", d)
```

## 第 2 章 数学问题

### Python 快捷方式

通过使用列表推导式，你可以生成所有元组，尽管这种结构在风格上已经有点问题，因为它略显复杂：

```python
def solve_cubic_shorter():
    return [(a, b, c, d)
            for a in range(1, 100) for b in range(1, 100)
            for c in range(1, 100) for d in range(1, 100)
            if a * a + b * b == c * c + d * d]
```

请注意，这两种变体在性能方面都不是最优的。下一个任务是改进它。

### 附加题：将运行时间从 O(n^4) 降低到 O(n^3) (★★★✩✩)

显而易见，该解法使用了四重嵌套循环，导致运行时间为 O(n^4)。现在你要将其降低到 O(n^3)。为此，请使用变换。首先，分离出 d，然后解出 d：

d^2 = a^2 + b^2 - c^2

基于这种变换或对方程求解 d，你可以计算平方根，然后验证公式。此外，你必须确保该值不为负，并且得到的 d 小于 100。

```python
import math

def solve_cubic():
    for a in range(1, 100):
        for b in range(1, 100):
            for c in range(1, 100):
                value = a * a + b * b - c * c
                if value > 0:
                    d = int(math.sqrt(value))
                    if d < 100 and a * a + b * b == c * c + d * d:
                        print("a =", a, " / b =", b, " / c =", c,
                              " / d =", d)
```

## 第 2 章 数学问题

### 验证

为了测试，调用函数并检查一些值：

```
>>> solve_cubic()
a = 1 / b = 1 / c = 1 / d = 1
a = 1 / b = 2 / c = 1 / d = 2
a = 1 / b = 2 / c = 2 / d = 1
a = 1 / b = 3 / c = 1 / d = 3
a = 1 / b = 3 / c = 3 / d = 1
...
```

## 2.3.9 解法 9：阿姆斯特朗数 (★★✩✩✩)

这个练习涉及三位数的阿姆斯特朗数。根据定义，这些数字的各位数字 x、y 和 z（从 1 到 9）满足以下等式：

x^3 + y^3 + z^3 = 100x + 10y + z

编写函数 `calc_armstrong_numbers()` 来计算所有 x、y 和 z（每个都 < 10）的阿姆斯特朗数。

### 示例

153 = 1^3 + 5^3 + 3^3 = 1 + 125 + 27 = 153
371 = 3^3 + 7^3 + 1^3 = 27 + 343 + 1 = 371

### 算法

使用三重嵌套循环遍历所有三位数的组合。数值根据位置使用公式 x*100 + y*10 + z 计算。同时，计算每个数字的三次方，求和，并检查该和是否与数值匹配。

```python
def calc_armstrong_numbers():
    results = []
    for x in range(1, 10):
        for y in range(1, 10):
            for z in range(1, 10):
                numeric_value = x * 100 + y * 10 + z
                cubic_value = int(pow(x, 3) + pow(y, 3) + pow(z, 3))
                if numeric_value == cubic_value:
                    results.append(numeric_value)
    return results
```

### 注意：为什么循环不从 0 开始？

虽然你也可以使用值 0，但这并不常见。首先，x = 0 且 y = 0 的赋值将对应于值 z。然而，还有另一个原因不从头开始。前导 0 用于标记八进制数，所以我们这里不使用它。顺便提一下，自 Python 3.8 起，八进制数以前缀 `0o` 开头。

### 验证

为了测试，调用上述方法并检查示例中给出的两个值组合是否包含在结果列表中：

```python
def test_calc_armstrong_numbers():
    assert calc_armstrong_numbers() == [153, 371]
```

### 附加题 (★★★✩✩)

找到一个使用函数或 lambda 的通用版本，然后尝试以下三个公式：

1. x^3 + y^3 + z^3 = 100x + 10y + z
2. x^1 + y^2 + z^3 = 100x + 10y + z
3. x^3 + y^2 + z^1 = 100x + 10y + z

### 算法

不进行具体计算，而是调用一个匹配的 `cubic_function`：

```python
def calc_numbers(cubic_function):
    results = []
    for x in range(1, 10):
        for y in range(1, 10):
            for z in range(1, 10):
                numeric_value = x * 100 + y * 10 + z
                cubic_value = int(cubic_function(x, y, z))
                if numeric_value == cubic_value:
                    results.append(numeric_value)
    return results
```

因此，计算可以表示为一个函数或 lambda。请注意，lambda 通常只封装一小段功能，因此你不应该命名它们并将它们赋值给变量。在本书中，我有时会打破这个 PEP-8 规则，以便更好地理解事物的工作原理或更清晰地表达意图。

```python
def special(x, y, z):
    return int(pow(x, 3) + pow(y, 3) + pow(z, 3))

special_as_lambda = lambda x, y, z: int(pow(x, 3) + pow(y, 3) + pow(z, 3))
```

基于这个更通用的解法，你现在可以毫不费力地尝试其他计算规则的变体：

```python
def special2(x, y, z):
    return int(pow(x, 1) + pow(y, 2) + pow(z, 3))
```

同样，你最终定义如下：

```python
def special3(x, y, z):
    return int(pow(x, 3) + pow(y, 2) + pow(z, 1))
```

### 验证

为了测试，你使用不同的计算规则调用上述函数，并查找阿姆斯特朗数，检查示例中给出的两个值组合是否包含在结果列表中：

```
>>> def special(x, y, z):
...     return int(pow(x, 3) + pow(y, 3) + pow(z, 3))
...
>>> print(calc_numbers(special))
[153, 371]

>>> def special2(x, y, z):
...     return int(pow(x, 1) + pow(y, 2) + pow(z, 3))
...
>>> print(calc_numbers(special2))
[135, 175, 518, 598]

>>> special3 = lambda x, y, z: int(pow(x, 3) + pow(y, 2) + pow(z, 1))
>>> print(calc_numbers(special3))
[]
```

## 2.3.10 解法 10：最大找零计算器 (★★★★✩)


假设你有一组不同面值的硬币或数字。编写函数`calc_max_possible_change(values)`，对于正整数，确定从值 1 开始可以*无缝*生成哪些金额。结果应返回最大值。

**示例**

| 输入 | 可能的值 | 最大值 |
| :--- | :--- | :--- |
| 1, 1 | 1, 2 | |
| 1, 5 | 1, 2 | |
| 1, 2, 4 | 1, 2, 3, 4, 5, 6, 7 | |
| 1, 2, 3, 7 | 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13 | |
| 1, 1, 1, 1, 5, 10, 20, 50 | | |
| 1, 2, 3, 4, 5, 6, ... , 30, ... , 39 | | |

**算法**
你可以尝试通过计算数字之和的所有排列的映射来解决这个练习，但这很快就会变得复杂。让我们考虑另一种方法，并首先对值进行排序以便于使用。

| 输入 | 可能的值 | 最大值 |
| :--- | :--- | :--- |
| 1, 2, 3, 7 | 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13 | |
| 1, 2, 3, 8 | 1, 2, 3, 4, 5, 6, => _ <= , 8, 9, 10, 11, 12, 13, 14 | |

第 2 章 数学问题

如果你看一下这两个例子，你可能会认识到对于 `1, 2, 3, 7` 和 `1, 2, 3, 8` 的情况，有简化计算的关键。不必总是计算所有排列然后检查数轴上的间隙（这里用下划线 `_` 表示），可以从第一个数字开始，始终将数字加到之前的和上，并重复此过程，直到 `next_number > sum + 1` 成立。

让我们将其应用到 Python 中。首先，对输入值进行排序。从假设初始无法找零开始，所以 `max_possible_change = 0`。现在检查每个值的以下条件。如果 `current_value > max_possible_change + 1` 成立，则无法找零。否则，将当前值加到 `max_possible_change` 上。重复此过程，直到处理完所有值或满足终止条件。这导致了以下实现：

```python
def calc_max_possible_change(values):
```
