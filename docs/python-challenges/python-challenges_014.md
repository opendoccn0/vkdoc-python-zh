# **字典推导式**

cousin_pairs = {i: i + 4 **for** i **in** range(1, 50) **if** is_cousin_pair(i)}

sexy_pairs = {i : i + 6 **for** i **in** range(1, 50) **if** is_sexy_pair(i)}

第 2 章 数学问题

**print**("孪生素数:", twin_pairs)

**print**("表亲素数:", cousin_pairs)

**print**("性感素数:", sexy_pairs)

**def** is_prime(n):

primes = calc_primes_up_to(n + 1)

**return** n **in** primes

这里展示的实现使用了已有的功能，原则上这是更可取的，但在本例中有两个缺点：

1.  每次都会重新计算到给定最大值为止的所有素数。这可以通过只计算一次并适当缓存结果来优化。

2.  目前，这些检查仍然是交织在一起的。更清晰的做法是使用一个只检查一个条件并只返回一个结果的验证函数。

**实现优化**

**漏洞 1：重复调用** 首先，你应该只计算一次到最大值的素数。在这种情况下，你需要将上限提高 7，以便能够正确映射所有对。

**def** calc_prime_pairs(max_value):

primes = calc_primes_up_to(max_value + 7)

**def** is_twin_pair(n):

**return** is_prime(primes, n) **and** is_prime(primes, n + 2)

**def** is_cousin_pair(n):

**return** is_prime(primes, n) **and** is_prime(primes, n + 4)

**def** is_sexy_pair(n):

**return** is_prime(primes, n) **and** is_prime(primes, n + 6)

