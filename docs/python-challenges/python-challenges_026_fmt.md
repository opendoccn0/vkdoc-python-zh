# 包装/复制必要内容，以免对原始列表进行排序

```python
sorted_numbers = list(values)

sorted_numbers.sort()

max_possible_change = 0

for current_value in sorted_numbers:

    if current_value > max_possible_change + 1:

        break

    max_possible_change += current_value

return max_possible_change
```

## 验证

测试时，请使用以下输入，这些输入展示了正确的运算结果：

```python
@pytest.mark.parametrize("coins, max_change",

[([1], 1),

([1, 1], 2),

([1, 5], 1),

([1, 2, 4], 7),

([1, 2, 3, 7], 13),

([1, 2, 3, 8], 6),

([1, 1, 1, 1, 5, 10, 20, 50], 39)])

def test_calc_max_possible_change(coins, max_change):

    assert calc_max_possible_change(coins) == max_change
```

## 2.3.11 解法 11：关联数（★★✩✩✩）

如果两个数 `n1` 和 `n2` 的约数之和等于对方，则称它们为友好数（或关联数）：

`sum(divisors(n1)) = n2`

`sum(divisors(n2)) = n1`

编写方法函数 `calc_friends(max_exclusive)`，用于计算不超过给定最大值范围内的所有友好数。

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

### 算法

通过确定每个数的约数及其约数之和，可以轻松检查两个数是否为友好数。然后，根据这个和确定其约数，再将它们相加。如果第二个和等于原始数，那么这两个数就是友好数。

```python
def calc_friends(max_exclusive):

    friends = {}

    for i in range(2, max_exclusive):

        divisors1 = find_proper_divisors(i)

        sum_div1 = sum(divisors1)

        divisors2 = find_proper_divisors(sum_div1)

        sum_div2 = sum(divisors2)

        if i == sum_div2 and sum_div1 != sum_div2:

            friends[i] = sum_div1

    return friends
```

在实现中，你还需要使用函数 `find_proper_divisors()` 来查找所有真约数。该函数已在引言中介绍过。这再次体现了将软件细分为更小、独立功能模块的优势。

### 验证

在这种情况下，你再次使用参数化测试，该测试同时返回最大值和一个包含两个数的字典：

```python
@pytest.mark.parametrize("max, friends",

[(250, {220: 284}),

(300, {220: 284, 284: 220}),

(2_000, {220: 284, 284: 220,

1_184: 1_210, 1_210: 1_184})])

def test_calc_friends(max, friends):

    assert calc_friends(max) == friends
```

对于某些数字，我使用了下划线分隔数字的表示法，这是一种模拟千位分隔符的绝佳方式。这对于较大的数字尤其有用，此处仅用于演示。

## 2.3.12 解法 12：质因数分解（★★★✩✩）

任何大于 1 的自然数都可以表示为若干个质数的乘积。

请记住，2 也是质数。编写函数 `calc_prime_factors(value)`，该函数返回一个质数列表，这些质数的乘积等于给定的数字。

### 示例

**输入**

**质因数**

**结果**

`2 * 2 * 2`

`[2, 2, 2]`

`2 * 7`

`[2, 7]`

`2 * 3 * 7`

`[2, 3, 7]`

`3 * 5 * 7 * 11`

`[3, 5, 7, 11]`

`2 * 11 * 101`

`[2, 11, 101]`

### 算法

首先，只要数字是偶数且大于 2，就反复除以 2。然后，在某个时刻，你会得到一个奇数。如果这个奇数是 1，则计算完成（参见数字 8 的情况）。否则，检查这个奇数是否为质数，并将其收集起来。在这种情况下，计算完成（例如，上面数字 14 的情况）。

如果不是，则需要进一步分解这个奇数。以 50 为例。首先，除以 2，得到 25，而 25 不是质数。对于这种情况，你需要检查所有质数，看它们是否是除数。重复此过程，直到数字变为 1，这意味着所有除数都已被收集。更多信息，请参阅 [`en.wikipedia.org/wiki/Integer_factorization.`](https://en.wikipedia.org/wiki/Integer_factorization)

```python
def calc_prime_factors(value):

    all_primes = calc_primes_up_to(value)

    prime_factors = []

    remaining_value = value
```