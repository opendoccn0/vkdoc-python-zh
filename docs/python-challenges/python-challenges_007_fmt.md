# 始终能被 1 整除

`sum_of_multipliers = 1`

**for** `i` **in** `range(2, int(number / 2) + 1)`:

**if** `number % i == 0`:

`sum_of_multipliers += i`

**return** `sum_of_multipliers == number`

基于此，实际函数的实现就很简单了：

```python
def calc_perfect_numbers(max_exclusive):
    results = []
    for i in range(2, max_exclusive):
        if is_perfect_number_simple(i):
            results.append(i)
    return results
```

**Python 快捷方式** 使用列表推导式，可以写得更简洁、更优雅：

```python
def calc_perfect_numbers_comprehension(max_exclusive):
    return [i for i in range(2, max_exclusive) if is_perfect_number_simple(i)]
```

**验证**

为了测试，请使用以下输入，它们展示了针对特定数字的正确运算：

```python
@pytest.mark.parametrize("n, expected",
                         [(6, True), (28, True),
                          (496, True), (8128, True)])
def test_is_perfect_number_simple(n, expected):
    assert is_perfect_number_simple(n) == expected
```

现在你已经测试了检验的基本构建块。但是，你仍然需要确保没有提供完全数以外的其他值——实际上，只有 42

第 2 章 数学问题

这些值——用于测试，因此前四个完全数就是数字 6、28、496 和 8128：

```python
@pytest.mark.parametrize("n, expected", [(50, [6, 28]),
                                         (1000, [6, 28, 496]),
                                         (10000, [6, 28, 496, 8128])])
def test_calc_perfect_numbers(n, expected):
    assert calc_perfect_numbers(n) == expected
```

**实现优化**

基于本章引言部分介绍的用于查找所有真因子的函数 `find_proper_divisors(n)`，你可以将检查简化为：

```python
def is_perfect_number_based_on_proper_divisors(number):
    divisors = find_proper_divisors(number)
    return sum(divisors) == number
```

方便的是，Python 中有一个内置功能可以对列表元素求和。这就是你在这里使用的函数 `sum()`。

**2.3.4 解法 4：质数（★★✩✩✩）**

编写函数 `calc_primes_up_to(max_value)` 来计算给定值以内的所有质数。提醒一下，质数是大于 1 的自然数，并且只能被 1 和它本身整除。为了计算质数，之前已经描述过所谓的埃拉托斯特尼筛法。

**示例**

使用以下值检查你的算法：

**输入 结果**

`[2, 3, 5, 7, 11, 13]`

`[2, 3, 5, 7, 11, 13, 17, 19, 23]`

`[2, 3, 5, 7, 11, 13, 17, 19, 23, 29, 31, 37, 41, 43, 47]`

![图片 9](img/index-70_1.png)

![图片 10](img/index-70_2.png)

第 2 章 数学问题

**算法** 该算法遵循埃拉托斯特尼筛法。首先，创建一个布尔值列表并初始化为 `True`，因为所有数字都被视为潜在的质数。在思维上，这类似于最初写下从 2、3、4、... 直到给定最大值的数字：

`2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15`

现在，从数字 2 开始，“筛选”就开始了。因为数字 2 没有被划掉，所以它被包含在质数列表中。之后，它的每个倍数都被划掉，因为它们不可能是质数：

你反复寻找下一个未被消除的数字。在这种情况下，它是 3，这是第二个质数。再次，这个数字的所有倍数都被消除：重复这个过程，直到达到最大值的一半。这个质数计算在 Python 中实现如下：

```python
def calc_primes_up_to(max_value):
```