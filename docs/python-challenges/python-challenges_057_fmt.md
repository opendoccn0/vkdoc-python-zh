# 此处适用于 `b == 0` 的情况

返回 `a`

## 验证

为了进行测试，请使用以下输入，这些输入展示了正确的操作：

```python
@pytest.mark.parametrize("a, b, expected",
[(42, 7, 7), (42, 28, 14), (42, 14, 14)])
def test_gcd(a, b, expected):
    assert gcd(a, b) == expected

@pytest.mark.parametrize("a, b, expected",
[(42, 7, 7), (42, 28, 14), (42, 14, 14)])
def test_gcd_iterative(a, b, expected):
    assert gcd_iterative(a, b) == expected
```

## 解法 3c：最小公倍数（LCM）（★✩✩✩✩）

编写函数 `lcm(a, b)`，用于计算最小公倍数（LCM）。对于两个自然数 `a` 和 `b`，你可以基于最大公约数（GCD）使用以下公式进行计算：

`lcm(a, b) = a * b / gcd(a, b)`

### 示例

| 输入 1 | 输入 2 | 结果 |
| :--- | :--- | :--- |
| | | |

### 算法

只要你已经完成了 GCD 的功能，LCM 的计算也可以直接根据数学定义来实现：

```python
def lcm(a, b):
    return a * b // gcd(a, b)
```

### Python 快捷方式

当然，通过调用 `math` 模块中的内置功能 `lcm()`，可以更直接地完成此任务：

```python
>>> import math
>>> math.lcm(2, 7)
```

## 验证

为了进行测试，请使用以下输入，这些输入展示了正确的操作：

```python
@pytest.mark.parametrize("a, b, expected",
[(2, 7, 14), (7, 14, 14), (42, 14, 42)])
def test_lcm(a, b, expected):
    assert lcm(a, b) == expected
```

### 提示：不使用 GCD 计算 LCM

如果不计算 GCD，可以按以下步骤进行。首先确定两个数中的最大值和最小值。从较大的数开始，不断自增，直到较小的数能整除结果数（即余数为零）。

```python
def lcm_iterative(a, b):
    larger = max(a, b)
    smaller = min(a, b)
    value = larger
    while value % smaller != 0:
        value += larger
    return value
```

# 第 3 章 递归

## 3.3.4 解法 4：反转字符串（★★✩✩✩）

编写递归函数 `reverse_string(text)`，用于翻转传入文本中的字母顺序。

### 示例

| 输入 | 结果 |
| :--- | :--- |
| "a" | "a" |
| "aBC" | "CBa" |
| "abcdefghi" | "ihgfedcba" |

### 算法

提取第一个字符，直到得到一个长度为 1 的字符串，然后按相反顺序拼接整个字符串：

```python
def reverse_string(text):
```