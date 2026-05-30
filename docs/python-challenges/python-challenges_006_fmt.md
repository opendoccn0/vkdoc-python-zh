# 第 2 章 数学问题

**返回** `value_to_text`

## 示例

**输入**

**结果**

“seVeN”

“FoUr tWo”

“tWo FoUr siX eiGht Zero”

“oNe three FiVe seVeN NiNe”

## 2.2.3 练习 3：完全数（★★✩✩✩）

根据定义，如果一个自然数的值等于其所有真因数之和，则称其为完全数。例如，数字 6 和 28 就符合这个定义：

1 + 2 + 3 = 6

1 + 2 + 4 + 7 + 14 = 28

编写函数 `calc_perfect_numbers(max_exclusive)`，用于计算直到某个最大值（例如 10,000）的所有完全数。

### 示例

**输入**

**结果**

[6, 28, 496]

10000 [6, 28, 496, 8128]

## 2.2.4 练习 4：质数（★★✩✩✩）

编写函数 `calc_primes_up_to(max_value)`，用于计算直到给定值的所有质数。提醒一下，质数是大于 1 的自然数，并且只能被 1 和它自身整除。计算质数时，之前已经介绍过埃拉托斯特尼筛法。

### 示例

使用以下值检查你的算法：

**输入**

**结果**

[2, 3, 5, 7, 11, 13]

[2, 3, 5, 7, 11, 13, 17, 19, 23]

[2, 3, 5, 7, 11, 13, 17, 19, 23, 29, 31, 37, 41, 43, 47]

## 2.2.5 练习 5：质数对（★★✩✩✩）

计算所有距离为 2（孪生质数）、4（表亲质数）和 6（性感质数）的质数对，上限为 `n`。对于孪生质数，满足以下条件：

`is_Prime(n) & is_Prime(n+2)`

### 示例

对于上限 50，预期结果如下：

**类型**

**结果**

twin

{3: 5, 5: 7, 11: 13, 17: 19, 29: 31, 41: 43}

cousin

{3: 7, 7: 11, 13: 17, 19: 23, 37: 41, 43: 47}

sexy

{5: 11, 7: 13, 11: 17, 13: 19, 17: 23, 23: 29, 31: 37, 37: 43, 41: 47, 47: 53}

## 2.2.6 练习 6：校验和（★★✩✩✩）

创建函数 `calc_checksum(digits)`，该函数对以字符串形式给出的任意长度数字执行以下基于位置的校验和计算，其中 `n` 位数字建模为 `z₁` 到 `zₙ`：

`z₁ * z₂ * z₃ * ... * zₙ % 10`

### 示例

**输入**

**总和**

**结果**

“11111”

1 + 2 + 3 + 4 + 5 = 15

15 % 10 = 5

“87654321”

8 + 14 + 18 + 20 + 20 + 18 + 14 + 8 = 120

120 % 10 = 0

## 2.2.7 练习 7：罗马数字（★★★★✩）

### 练习 7a：罗马数字 ➤ 十进制数（★★★✩✩）

编写函数 `from_roman_number(roman_number)`，该函数根据一个文本上有效的罗马数字计算出对应的十进制数。

### 练习 7b：十进制数 ➤ 罗马数字（★★★★✩）

编写函数 `to_roman_number(value)`，该函数将一个十进制数转换为一个（有效的）罗马数字。

### 示例

**阿拉伯数字**

**罗马数字**

“XVii”

“CDXliV”

“MCMlXXi”

“MMXX”

对于语法上无效的罗马数字，例如 `IXD`，通过连续两次应用减法规则可能会计算出错误的结果，这里是 489：`0 *−* 1 *−* 10 + 500`。

## 2.2.8 练习 8：组合数学（★★✩✩✩）

### 练习 8a：计算 `a² + b² = c²`

计算所有满足以下公式的 `a`、`b` 和 `c`（每个都从 1 开始且小于 100）的组合：

`a² + b² = c²`

**加分项（★★★✩✩）** 将运行时间从 `O(n³)` 降低到 `O(n²)`。如有需要，请查阅附录 C 了解大 O 表示法的介绍。

### 练习 8b：计算 `a² + b² = c² + d²`

计算所有满足以下公式的 `a`、`b`、`c` 和 `d`（每个都从 1 开始且小于 100）的组合：

`a² + b² = c² + d²`

**加分项（★★★✩✩）** 将运行时间从 `O(n⁴)` 降低到 `O(n³)`。

## 2.2.9 练习 9：阿姆斯特朗数（★★✩✩✩）

本练习涉及三位数的阿姆斯特朗数。根据定义，这些数字的各位数字 `x`、`y` 和 `z`（从 1 到 9）满足以下等式：

`x * 100 + y * 10 + z = x³ + y³ + z³`

编写函数 `calc_armstrong_numbers()`，用于计算所有 `x`、`y` 和 `z`（每个都小于 10）的阿姆斯特朗数。

### 示例

153 1×100 + 5×10 + 3 = 1³ + 5³ + 3³ = 1 + 125 + 27 = 153

371 3×100 + 7×10 + 1 = 27 + 343 + 1 = 371

### 附加题

使用函数或 lambda 表达式找到一个通用版本，然后尝试以下三个公式：

`x * 100 + y * 10 + z = x³ + y³ + z³`

`x * 100 + y * 10 + z = x¹ + y² + z³`

`x * 100 + y * 10 + z = x³ + y² + z¹`

## 2.2.10 练习 10：最大找零计算器（★★★★✩）

假设你有一组不同面值的硬币或数字。编写函数 `calc_max_possible_change(values)`，对于正整数，确定从数值 1 开始，可以*无缝*生成哪些金额。应返回最大金额作为结果。

### 示例

**输入**

**可能的值**

**最大值**

1, 1

1, 2

1, 5

1, 2, 4

1, 2, 3, 4, 5, 6, 7

1, 2, 3, 7

1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13

1, 1, 1, 1, 5, 10, 20, 50

1, 2, 3, 4, 5, 6, ... 30, ... 39

## 2.2.11 练习 11：关联数（★★✩✩✩）

如果两个数 `n1` 和 `n2` 的约数之和等于另一个数，则称它们为友好数（或关联数）：

`sum(divisors(n1)) = n2`

`sum(divisors(n2)) = n1`

编写函数 `calc_friends(max_exclusive)`，计算直到给定最大值为止的所有友好数。

### 示例

**输入**

**约数**

`∑(divisors(220)) = 284`

`div(220) = 1, 2, 4, 5, 10, 11, 20, 22, 44, 55, 110`

`∑(divisors(284)) = 220`

`div(284) = 1, 2, 4, 71, 142`

`∑(divisors(1184)) = 1210`

`div(1184) = 1, 2, 4, 8, 16, 32, 37, 74, 148, 296, 592`

`∑(divisors(1210)) = 1184`

`div(1210) = 1, 2, 5, 10, 11, 22, 55, 110, 121, 242, 605`

## 2.2.12 练习 12：质因数分解（★★★✩✩）

任何大于 1 的自然数都可以表示为质数的乘积。

请记住 2 也是质数。编写函数 `calc_prime_factors(value)`，返回一个质数列表，这些质数的乘积等于给定的数值。

### 示例

**输入**

**质因数**

**结果**

2 * 2 * 2

[2, 2, 2]

2 * 7

[2, 7]

2 * 3 * 7

[2, 3, 7]

3 * 5 * 7 * 11

[3, 5, 7, 11]

2 * 11 * 101

[2, 11, 101]

## 2.3 解答

### 2.3.1 解答 1：基本算术（★✩✩✩✩）

#### 解答 1a：基本算术运算（★✩✩✩✩）

编写函数 `calc(m, n)`，将两个 `int` 类型的变量 `m` 和 `n` 相乘，然后将乘积除以 2，并输出除以 7 的余数。

### 示例

**m**

**n**

**m * n**

**m * n // 2**

**结果 ((n * m // 2) % 7)**

提醒：在整数除法中，余数会被截断。因此 `25 // 2` 的结果是 12。

**算法** 实现直接遵循数学运算：
```python
def calc(m, n):
    return m * n // 2 % 7
```

除了使用特定的运算符 `//`，你也可以通过调用 `int()` 将简单除法的结果转换为整数：
```python
def calc_v2(m, n):
    return int(m * n / 2) % 7
```

**解答 1b：统计（★★✩✩✩）**

统计并求和直到给定最大值（不包含）为止能被 2 或 7 整除的自然数，并将结果输出到控制台。编写函数 `calc_sum_and_count_all_numbers_div_by_2_or_7(max_exclusive)`。将其扩展为返回这两个值，而不是执行控制台输出。

**示例**

| 最大值 | 能被 2 整除 | 能被 7 整除 | 结果 | 计数 | 和 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| -/- | 2, 4, 6 | 2, 4, 6, 8, 10, 12, 14 | 7, 14 | | |

**算法** 实现比之前稍微复杂一些。它使用两个变量分别用于计数和求和，以及一个循环。模运算符有助于检查是否满足整除条件。

第 2 章 数学问题
```python
def calc_sum_and_count_all_numbers_div_by_2_or_7(max_exclusive):
    count = 0
    sum = 0
    for i in range(1, max_exclusive):
        if i % 2 == 0 or i % 7 == 0:
            count += 1
            sum += i
    print("count:", count)
    print("sum:", sum)
```

剩下的需求是返回这两个值。在 Python 中，这是一项简单的任务，因为元组适用于此，例如，使用 `return (sum, count)` 或更简洁的 `return sum, count`。

使用字典则更加清晰。这最终使得单元测试非常易读：
```python
def calc_sum_and_count_all_numbers_div_by_2_or_7_v2(max_exclusive):
    count = 0
    sum = 0
    for i in range(1, max_exclusive):
        if i % 2 == 0 or i % 7 == 0:
            count += 1
            sum += i
    return {"sum": sum, "count": count}
```

**注意：小作用域内对内置函数的遮蔽**

请注意，这两个代码示例中存在一个小问题：局部变量名 `sum` 遮蔽了内置函数 `sum()`。当然，使用 `sum_` 作为变量名很容易解决。但由于作用域很小，我倾向于使用更具可读性但会遮蔽内置函数的名称 `sum`。这应该不会造成实际问题。

如果你的函数变得庞大且复杂，请避免这种遮蔽以防止错误。

第 2 章 数学问题

**注意：使用空行进行结构化**

在 Python 命令行解释器中处理时，空行有时会引起问题。另一方面，在 PyCharm 等 IDE 中，这可以毫无问题地实现。如果空行能使源代码更清晰，我会在示例中使用它们。

**解决方案 1c：偶数或奇数（★✩✩✩✩）**

创建函数 `is_even(n)` 和 `is_odd(n)`，它们将分别检查传入的整数是偶数还是奇数。

**算法** 该实现分别在每种情况下使用取模运算符。如果一个数除以 2 没有余数，则该数为偶数；否则为奇数。
```python
def is_even(n):
    return n % 2 == 0

def is_odd(n):
    return n % 2 != 0
```

**验证**

对于练习 1a 的测试，使用参数化测试和逗号分隔的枚举来指定 *m* 和 *n* 的输入值以及结果。要复习 pytest 的知识，请参考附录 A。
```python
@pytest.mark.parametrize("m, n, expected",
                         [(6, 7, 0), (3, 4, 6), (5, 5, 5)])
def test_calc(m, n, expected):
    assert calc(m, n) == expected
```

要验证练习 1b 部分，请使用 Python 命令行：
```python
>>> calc_sum_and_count_all_numbers_div_by_2_or_7(8)
count: 4
sum: 19
```

对于专业编程，通常建议创建单元测试。在其他语言中，即使是组合返回值也可能是一个障碍。使用 Python 的元组和字典组合，这非常容易：

第 2 章 数学问题
```python
@pytest.mark.parametrize("n, expected",
                         [(3, {"sum": 2, "count": 1}),
                          (8, {"sum": 19, "count": 4}),
                          (15, {"sum": 63, "count": 8})])
def test_calc_sum_and_count_all_numbers_div_by_2_or_7_v2(n, expected):
    assert calc_sum_and_count_all_numbers_div_by_2_or_7_v2(n) == expected
```

测试练习 1c 的偶数或奇数非常简单，我将只将输出限制为 Python 命令行中的两个示例调用：
```python
>>> is_even(2)
True
>>> is_odd(7)
True
```

**2.3.2 解决方案 2：数字转文本（★★✩✩✩）**

编写函数 `number_as_text(n)`，对于给定的正数，将相应的数字转换为对应的文本。

**示例**

| 输入 | 结果 |
| :--- | :--- |
| 7 | "SEVEN" |
| 42 | "FOUR TWO" |
| 24680 | "TWO FOUR SIX EIGHT ZERO" |
| 13579 | "ONE THREE FIVE SEVEN NINE" |

**算法** 始终计算余数（即最后一位数字），将其打印出来，然后除以十。重复此过程，直到没有余数为止。请注意，数字的表示必须附加到文本的前面，因为总是提取最后一位数字。否则，数字会以错误的顺序出现。
```python
def number_as_text(n):
    value = ""
    remaining_value = n
    while remaining_value > 0:
        remainder_as_text = digit_as_text(remaining_value % 10)
        remaining_value = int(remaining_value / 10)
        value = remainder_as_text + " " + value
    return value.strip()
```

使用字典实现从数字到文本的映射，如下所示：
```python
value_to_text_mapping = {
    0: "ZERO", 1: "ONE", 2: "TWO", 3: "THREE", 4: "FOUR",
    5: "FIVE", 6: "SIX", 7: "SEVEN", 8: "EIGHT", 9: "NINE"
}

def digit_as_text(n):
    return value_to_text_mapping[n % 10]
```

**Python 快捷方式** 如引言中所述，Python 内置函数 `divmod()` 通常用于除法和取模。使用它，过程仅发生微小变化：
```python
def number_as_text(n):
    value = ""
    remaining_value = n
    while remaining_value > 0:
        remaining_value, remainder = divmod(remaining_value, 10)
        value = digit_as_text(remainder) + " " + value
    return value.strip()
```

还有另一种变体，它逐个字符地遍历数字。首先将其转换为字符串。要访问字典，需要将其重新转换为数字。
```python
def number_as_text_shorter(n):
    value = ""
    for ch in str(n):
        value += digit_as_text(int(ch)) + " "
    return value.strip()
```

第 2 章 数学问题

**验证**

对于测试，使用参数化测试，可以使用 pytest 优雅地表述：
```python
@pytest.mark.parametrize("n, expected",
                         [(7, "SEVEN"),
                          (42, "FOUR TWO"),
                          (7271, "SEVEN TWO SEVEN ONE"),
```


(24680, "TWO FOUR SIX EIGHT ZERO"),
(13579, "ONE THREE FIVE SEVEN NINE")])

`def` test_number_as_text(n, expected):
`assert` number_as_text(n) == expected

### 2.3.3 解决方案 3：完全数（★★✩✩✩）

根据定义，如果一个自然数的值等于其真因数之和，则称其为完全数。例如，数字 6 和 28 就是如此：1 + 2 + 3 = 6
1 + 2 + 4 + 7 + 14 = 28

编写函数 `calc_perfect_numbers(max_exclusive)`，该函数计算直到最大值（例如 10,000）的完全数。

**示例**

**输入**

**结果**

[6, 28, 496]
10000 [6, 28, 496, 8128]

**算法** 最简单的变体是检查从 2 到所需最大值一半的所有数字，看它们是否是原始数字的除数。如果是，则除数之和正好增加该值。总和从值 1 开始，因为 1 始终是一个有效的除数。最后，只需将确定的总和与初始数字进行比较。

## 第 2 章 数学问题

```python
def is_perfect_number_simple(number):
```
