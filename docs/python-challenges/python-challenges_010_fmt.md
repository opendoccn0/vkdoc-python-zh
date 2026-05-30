# print("Eliminating:", n)

最后，你需要从布尔值列表中重建一个数字列表。至关重要的是，你必须从值 2 开始，因为低于此值的两个值没有被设置为 False（虽然是个小失误，但这里没有负面影响）：

```python
def build_primes_list(is_potentially_prime):
    primes = []
    for number in range(2, len(is_potentially_prime)):
        if is_potentially_prime[number]:
            primes.append(number)
    return primes
```

**Python 快捷方式** 借助列表推导式，在 Python 中可以写得更简洁、更优雅：

```python
def build_primes_list(is_potentially_prime):
    return [number for number in range(2, len(is_potentially_prime)) if is_potentially_prime[number]]
```

**Python 快捷方式** 我想展示另一种基于 `itertools` 模块中 `compress()` 的变体。这允许你从一个数据序列和一个布尔值形式的选择器序列中，仅获取选择器值为 True 或 1 的那些值所组成的新序列：

```python
>>> import itertools
>>> print(list(itertools.compress("ABCDEF", [1, 0, 1, 0, 1, 0])))
['A', 'C', 'E']
```

对于质数计算，你可以这样使用它：

```python
import itertools

def calc_primes_up_to_v2(max_value):
    is_potentially_prime = [True for _ in range(1, max_value + 2)]
    for number in range(2, int(max_value / 2) + 1):
        # 第 2 章 数学问题
        if is_potentially_prime[number]:
            erase_multiples_of_current(is_potentially_prime, number)
```