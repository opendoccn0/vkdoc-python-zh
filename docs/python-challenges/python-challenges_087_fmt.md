# 去除前导零...

`remaining_number = (number // 10) % (divisor // 10)`

`return` `left_number == right_number` `and` \

`is_number_palindrome(remaining_number)`

`return` `False`

## 第 3 章 递归

以下展示了计算 10 的幂以及统计位数的辅助函数，它们位于工具模块 `math_utils` 中：

```python
def calc_pow_of_ten(number):
    return count_digits(number) - 1

def count_digits(number):
    count = 0
    while number > 0:
        number = number // 10
        count += 1
    return count
```

所示解法绝非最优，因为需要不断计算因子。此外，即使已经提取了辅助函数，整个流程从源代码来看仍然相当难以理解。

### 优化算法

作为优化，请实现以下版本。

始终分离最后一位数字，除以 10，然后用新值调用函数。

事先，通过将当前值乘以 10 并附加最后一位数字，从当前值和最后一位数字计算出新值。如果是回文，则原始值等于计算出的值。当不存在更多数字或仅剩一位数字时，递归终止。诀窍在于，你从后往前重建数字，最后将其与原始值进行比较。与目前介绍的其他递归辅助函数不同，这里你需要两个缓冲区，一个用于当前值，一个用于剩余值。

```python
def is_number_palindrome_rec(number):
    return __is_number_palindrome_rec_helper(number, 0, number)

def __is_number_palindrome_rec_helper(original_number, current_value, remaining_value):
```