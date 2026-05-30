# 特殊字符运算

`return` chr(ord('A') + (n - 10))

`raise` ValueError("value not in range 0 - 15, " + "but is: " + n)

## 提示：可能的优化

虽然上述将单个十六进制数字转换为字符串的实现相当直接，但还有一种非常优雅的变体，既易读又易懂。它通过索引访问 `[n]` 在给定的字符集中进行查找：

```python
def as_hex_digit_optimized(n):
    if 0 <= n <= 15:
        return "0123456789ABCDEF"[n]
    raise ValueError("value not in range 0 - 15, " + "but is: " + n)
```

109

第 3 章 递归

## 验证

使用以下输入进行测试，以验证功能的正确性：

```python
@pytest.mark.parametrize("value, expected",
                         [(5, "101"), (7, "111"), (22, "10110"),
                          (42, "101010"), (256, "100000000")])
def test_to_binary(value, expected):
    assert to_binary(value) == expected

@pytest.mark.parametrize("value, expected",
                         [(42, "52"), (7, "7"), (8, "10")])
def test_to_octal(value, expected):
    assert to_octal(value) == expected

@pytest.mark.parametrize("value, expected",
                         [(77, "4D"), (15, "F"), (16, "10")])
def test_to_hex(value, expected):
    assert to_hex(value) == expected
```

### 3.3.8 解法 8：指数函数（★★✩✩✩）

#### 解法 8a：2 的幂（★★✩✩✩）

编写递归函数 `is_power_of_2(n)`，判断给定的正整数是否为 2 的幂。

**示例**

| 输入 | 结果 |
| :--- | :--- |
| | true |
| | False |
| | true |

第 3 章 递归

**算法** 如果给定的数字小于 2，则只有数值 1 对应一个幂，即 0 次幂（也就是 2⁰）。现在需要检查它是否为奇数。如果是奇数，则不可能是 2 的倍数，因此不是 2 的幂。如果数字是偶数，则用该数字除以 2 后递归检查。

```python
def is_power_of_2(n):
```