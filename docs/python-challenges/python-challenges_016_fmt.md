# 字典推导式

```python
cousin_pairs = {i: i + 4 for i in range(1, max_value) if is_cousin_pair(i)}
sexy_pairs = {i: i + 6 for i in range(1, max_value) if is_sexy_pair(i)}
print("孪生素数对: ", twin_pairs)
print("表亲素数对: ", cousin_pairs)
print("性感素数对: ", sexy_pairs)
```

质数的计算在函数开始时执行一次。因此，你可以实现显著的性能提升。最后，将检查质数的逻辑移至以下函数：

```python
def is_prime(primes, n):
    return n in primes
```

## 漏洞 2：不清晰的程序结构

你的目标是编写更通用的函数。你已经创建了基本的构建模块。然而，素数对的确定应移至函数 `calc_pairs()`。这样，你可以更清晰、更易理解地编写代码，如下所示：

```python
def calc_prime_pairs_improved(max_value):
    twin_pairs = calc_pairs(max_value, 2)
    cousin_pairs = calc_pairs(max_value, 4)
    sexy_pairs = calc_pairs(max_value, 6)
    print("孪生素数对:", twin_pairs)
    print("表亲素数对:", cousin_pairs)
    print("性感素数对:", sexy_pairs)

def calc_pairs(max_value, distance):
    primes = calc_primes_up_to(max_value + distance)
    return {number: number + distance for number in range(1, max_value) if is_prime(primes, number) and is_prime(primes, number + distance)}
```

这种转换也为使用单元测试进行整体测试奠定了基础。

## 第 2 章 数学问题

### 验证

如果你用最大值 50 调用该方法，会得到以下结果：

```
孪生素数对: {3: 5, 5: 7, 11: 13, 17: 19, 29: 31, 41: 43}
表亲素数对: {3: 7, 7: 11, 13: 17, 19: 23, 37: 41, 43: 47}
性感素数对: {5: 11, 7: 13, 11: 17, 13: 19, 17: 23, 23: 29, 31: 37, 37: 43, 41: 47, 47: 53}
```

现在，让我们为每个特殊情况创建一个包含一个测试函数的单元测试：

```python
@pytest.mark.parametrize("n, expected",
    [(2, {3: 5, 5: 7, 11: 13, 17: 19, 29: 31, 41: 43}),
     (4, {3: 7, 7: 11, 13: 17, 19: 23, 37: 41, 43: 47}),
     (6, {5: 11, 7: 13, 11: 17, 13: 19, 17: 23, 23: 29, 31: 37, 37: 43, 41: 47, 47: 53})])
def test_calc_pairs(n, expected):
    max_value = 50
    assert calc_pairs(max_value, n) == expected
```

### 2.3.6 解决方案 6：校验和 (★★✩✩✩)

创建函数 `calc_checksum(digits)`，该函数对以字符串形式给出的任意长度数字执行以下基于位置的校验和计算，其中 *n* 位数字建模为 *z*₁ 到 *zₙ*：

```
z₁ * 1 + z₂ * 2 + z₃ * 3 + ... + zₙ * n % 10
```

**示例**

| 数字 | 总和 | 结果 |
| :--- | :--- | :--- |
| "11111" | 1 + 2 + 3 + 4 + 5 = 15 | 15 % 10 = 5 |
| "87654321" | 8 + 14 + 18 + 20 + 20 + 18 + 14 + 8 = 120 | 120 % 10 = 0 |

### 算法

从前到后遍历所有数字，提取给定位置的数字，并将其数值乘以当前位置。将其加到总和中。最后，取模运算将总和映射为一个数字。

```python
def calc_checksum(digits):
    if not digits.isdigit():
        raise ValueError("非法字符：不仅包含数字")
    crc = 0
    for i, current_char in enumerate(digits):
        value = (int(current_char)) * (i + 1)
        crc += value
    return int(crc % 10)
```

### 验证

对于测试，使用以下输入，这些输入展示了有效输入的正确操作，并检查了对错误输入的错误处理：

```python
@pytest.mark.parametrize("n, expected",
    [("11111", 5),
     ("22222", 0),
     ("111111", 1),
     ("12345678", 4),
     ("87654321", 0)])
def test_calc_checksum(n, expected):
    assert calc_checksum(n) == expected

def test_calc_checksum_with_letters_as_wrong_input():
    with pytest.raises(ValueError) as excinfo:
        calc_checksum("ABC")
    assert "非法字符" in str(excinfo.value)
```

## 第 2 章 数学问题

### 2.3.7 解决方案 7：罗马数字 (★★★★✩)

#### 解决方案 7a：罗马数字 ➤ 十进制数字 (★★★✩✩)

编写函数 `from_roman_number(roman_number)`，该函数根据语法上有效的罗马数字计算出对应的十进制数字。

**示例**

| 阿拉伯数字 | 罗马数字 |
| :--- | :--- |
| 17 | "XVii" |
| 414 | "CDXliV" |
| 1971 | "MCMlXXi" |
| 2020 | "MMXX" |

### 算法

你必须特别注意第 2.1.1 节中描述的加法规则：通常，当较大的字符在较小的字符之前时，相关值是通过从左到右将各个数字的值相加得到的。然而，如果较小的数字字符在较大的字符之前，则减去相应的值。

有了这个知识，你从右到左遍历字符，并在字典中查找相关值。为了决定是加法还是减法，记住最后一个相关的字符。

```python
def from_roman_number(roman_number):
    value = 0
    last_digit_value = 0
```