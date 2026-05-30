# 从 2 开始遍历所有数字，优化为只遍历到一半

```python
for number in range(2, max_value // 2 + 1):
    if is_potentially_prime[number]:
        erase_multiples_of_current(is_potentially_prime, number)
return build_primes_list(is_potentially_prime)
```

划掉或消除倍数的操作被提取到辅助函数 `erase_multiples_of_current()` 中。作为一个技巧，一方面使用 `i` 的步长，另一方面第一个倍数由起始值相加确定。对于初次尝试，带注释的控制台输出可能会有所帮助。

## 第 2 章 数学问题

```python
def erase_multiples_of_current(values, number):
    for n in range(number + number, len(values), number):
        values[n] = False
```