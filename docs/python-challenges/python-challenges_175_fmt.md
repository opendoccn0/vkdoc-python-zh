# 奇数，跳过所有奇数，直到遇到第一个偶数

`j = i + 1`

**while** `j < len(numbers)` **and not** `is_even(numbers[j])`:

`j += 1`

**if** `j < len(numbers)`:

`swap(numbers, i, j)`

第 6 章 数组

**else**: