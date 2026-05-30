# 递归下降

`return min_helper`(values, pos + 1, min_value)

**Python 快捷方式** 调用内置函数`min()`会更简单。然而，本任务旨在通过递归方式确定最小值。

```python
result = min(values)
```

**验证**

使用以下输入进行测试，以验证功能的正确性：

```python
@pytest.mark.parametrize("values, expected",
[([7, 2, 1, 9, 7, 1 ], 1), ([1, 2, 3, -7], -7),
([11, 2, 33, 44, 55, 6, 7], 2), ([], sys.maxsize)])
def test_min_rec(values, expected):
    assert min_rec(values) == expected
```

## 3.3.7 解法 7：进制转换（★★✩✩✩）

### 解法 7a：二进制（★★✩✩✩）

编写函数`to_binary(n)`，该函数通过递归方式将给定的正整数转换为文本形式的二进制表示。不得调用`int(x, base)`。

**示例**

| 输入 | 结果 |
| :--- | :--- |
| 22 | "10110" |
| 15 | "111" |
| 22 | "10110" |
| 42 | "101010" |
| 256 | "100000000" |

第 3 章 递归

**算法** 该转换基于第 2.1 节中介绍的提取最后一位数字和求余数的方法。要将十进制数转换为二进制数，需检查传入的数字是否可以用二进制系统中的一位数字表示（即是否小于 2）。

否则，首先使用取模运算符提取最后一位数字以及余数。为此，需递归调用函数，然后拼接最后一位数字的字符串表示。对于数值 22，将得到以下序列：

| 调用 | 过程 | 结果 |
| :--- | :--- | :--- |
| `to_binary(22)` | `to_binary(22/2) + str(22%2)` => `to_binary(11) + "0"` | "10110" |
| `to_binary(11)` | `to_binary(11/2) + str(11%2)` => `to_binary(5) + "1"` | "1011" |
| `to_binary(5)` | `to_binary(5/2) + str(5%2)` => `to_binary(2) + "1"` | "101" |
| `to_binary(2)` | `to_binary(2/2) + str(2%2)` => `to_binary(1) + "0"` | "10" |
| `to_binary(1)` | `str(1)` => "1" | "1" |

现在，我们用 Python 实现整个逻辑如下：

```python
def to_binary(n):
    if n < 0:
        raise ValueError("n must be >= 0")
```