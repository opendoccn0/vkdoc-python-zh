# “移位”一个位置

`fib_n_2 = fib_n_1`

`fib_n_1 = fib_n`

`return` `fib_n`

## 验证

为了测试，使用以下输入，这些输入显示了正确的功能：

```python
def input_and_expected():
    return [(1, 1), (2, 1), (3, 2), (4, 3),
            (5, 5), (6, 8), (7, 13), (8, 21)]

@pytest.mark.parametrize("n, expected", input_and_expected())
def test_fib_rec(n, expected):
    assert fib_rec(n) == expected

@pytest.mark.parametrize("n, expected", input_and_expected())
def test_fib_iterative(n, expected):
    assert fib_iterative(n) == expected
```

## 3.3.2 解决方案 2：处理数字（★★✩✩✩）

### 解决方案 2a：计算位数（★★✩✩✩）

编写递归函数 `count_digits(value)`，用于计算一个正自然数的位数。你在前一章的第 2.1 节中已经了解了如何提取数字。

第 3 章 递归

### 示例

**输入**

**位数 数字和**

`1 + 2 + 3 + 4 = 10`

`1234567` `7`

`1 + 2 + 3 + 4 + 5 + 6 + 7 = 28`

### 算法

如果数字小于 10，则返回值 1，因为这对应一位数。否则，通过将数字除以 10 来计算剩余值。然后递归调用计数方法，如下所示：

```python
def count_digits(value):
    if value < 0:
        raise ValueError("value must be >= 0")
```