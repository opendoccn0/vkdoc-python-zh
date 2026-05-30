# 余数不是质数，进一步检查

**while** `remaining_value` > 1:

第 2 章 数学问题

**for** `current_prime` **in** `all_primes`:

**if** `remaining_value % current_prime == 0`:

`remaining_value = remaining_value // current_prime`

`prime_factors.append(current_prime)`