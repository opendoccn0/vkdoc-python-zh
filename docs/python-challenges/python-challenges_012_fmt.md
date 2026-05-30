# 值的合并/选择

返回`list(itertools.compress(range(len(is_potentially_prime)), is_potentially_prime))`

## 验证

为了测试，请使用以下能展示正确操作的输入：

```python
def input_and_expected():
    return [(2, [2]),
            (3, [2, 3]),
            (10, [2, 3, 5, 7]),
            (15, [2, 3, 5, 7, 11, 13]),
            (20, [2, 3, 5, 7, 11, 13, 17, 19]),
            (25, [2, 3, 5, 7, 11, 13, 17, 19, 23]),
            (50, [2, 3, 5, 7, 11, 13, 17, 19, 23, 29, 31, 37, 41, 43, 47])]

@pytest.mark.parametrize("n, expected",
                         input_and_expected())
def test_calc_primes_up_to(n, expected):
    assert calc_primes_up_to(n) == expected

@pytest.mark.parametrize("n, expected",
                         input_and_expected())
def test_calc_primes_up_to_v2(n, expected):
    assert calc_primes_up_to_v2(n) == expected
```

## 2.3.5 解法 5：素数对（★★✩✩✩）

计算所有距离为 2（孪生素数）、4（表亲素数）和 6（性感素数）的素数对，上限为`n`。对于孪生素数，满足以下条件：

`Is_Prime(n) && is_Prime(n + 2)`

第 2 章 数学问题

### 示例

对于上限 50，预期结果如下：

| 类型 | 结果 |
| :--- | :--- |
| 孪生素数 | `{3: 5, 5: 7, 11: 13, 17: 19, 29: 31, 41: 43}` |
| 表亲素数 | `{3: 7, 7: 11, 13: 17, 19: 23, 37: 41, 43: 47}` |
| 性感素数 | `{5: 11, 7: 13, 11: 17, 13: 19, 17: 23, 23: 29, 31: 37, 37: 43, 41: 47, 47: 53}` |

### 算法

第一步，你需要定义这些对的条件。这可以通过显式的`if`语句来实现，或者更优雅地，通过定义合适的谓词来实现。对于从 2 开始到所需上限的所有数字，必须检查该数字本身以及加上 2、4 或 6 后的对应数字是否为素数。为此，你可以调用函数`is_prime(n)`，该函数反过来使用之前编写的用于确定素数的函数。对于孪生素数，我仍然使用了不太符合 Python 风格的带有`if`检查的`for`循环。对于另外两种，则使用了字典推导式。有关孪生素数的更多详细信息，请参[见 https://en.wikipedia.org/wiki/Twin_prime](https://en.wikipedia.org/wiki/Twin_prime)。

```python
def main():
    def is_twin_pair(n):
        return is_prime(n) and is_prime(n + 2)

    def is_cousin_pair(n):
        return is_prime(n) and is_prime(n + 4)

    def is_sexy_pair(n):
        return is_prime(n) and is_prime(n + 6)
```