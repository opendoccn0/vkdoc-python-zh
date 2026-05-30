# 递归下降

结果 = `power_of_optimized(值 * 值, 指数 // 2)`

**if** `指数 % 2 == 1`:

**return** `值 * 结果`

**return** `结果`

## 第 3 章 递归

### **Python 快捷方式**

当然，通过调用内置功能 `pow()` 或运算符 `**` 可以更直接地实现整个过程。但此任务旨在了解递归计算。

结果 = `pow(值, 指数)`

结果 = `值 ** 指数`

### **解决方案 8c：迭代求幂 (★★✩✩✩)**

编写此求幂功能的迭代版本。

**示例**

| 输入底数 | 输入指数 | 结果 |
| :--- | :--- | :--- |
| | | |

**算法**

与递归版本一样，你可能从两个检查开始。

此外，需要将自调用转换为循环，并将数字与之前的中间结果相乘。此外，在每次迭代中，指数必须递减。然而，仔细一看很快就会发现，两个初始检查已经被一般情况所覆盖，因此不再包含在列表中。

```python
def power_of_iterative(值, 指数):
    结果 = 1
    while 指数 > 0:
        结果 *= 值
        指数 -= 1
    return 结果
```

## 第 3 章 递归

### **验证**

对于测试，使用以下输入，这些输入显示了正确的操作：

```python
@pytest.mark.parametrize("值, 预期",
                         [(2, True), (3, False), (4, True),
                          (10, False), (16, True)])
def test_is_power_of2(值, 预期):
    assert is_power_of_2(值) == 预期

def inputs_and_expected():
    return [(2, 2, 4), (4, 2, 16), (16, 2, 256),
            (4, 4, 256), (2, 8, 256)]

@pytest.mark.parametrize("数字, 指数, 预期",
                         inputs_and_expected())
def test_power_of(数字, 指数, 预期):
    assert power_of(数字, 指数) == 预期

@pytest.mark.parametrize("数字, 指数, 预期",
                         inputs_and_expected())
def test_power_of_iterative(数字, 指数, 预期):
    assert power_of_iterative(数字, 指数) == 预期
```

### **3.3.9 解决方案 9：杨辉三角 (★★✩✩✩)**

编写函数 `print_pascal(n)` 来打印杨辉三角。对于值 5，应生成以下输出：

```
[1]
[1, 1]
[1, 2, 1]
[1, 3, 3, 1]
[1, 4, 6, 4, 1]
```

## 第 3 章 递归

从第三行开始，每一后续行都是基于前一行通过加法计算得出的，如下定义的最后一行所示。

对于每一行，这些值在开头和结尾处都由一个 1 包围。由于这是一个二维结构，递归定义稍微复杂一些。

**提示** 有关背景信息和深入解释，请查阅 [`en.wikipedia.org/wiki/Pascal's_triangle.`](https://en.wikipedia.org/wiki/Pascal's_triangle)

**算法**

按如下方式将递归定义实现为函数：

```python
def calc_pascal(行, 列):
```