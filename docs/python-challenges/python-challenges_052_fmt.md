# 递归下降

`return calc_sum_of_digits(remainder) + last_digit`

**Python 快捷方式** 内置函数`divmod()`在这里很有用：

```python
def calc_sum_of_digits(value):
    if value < 0:
        raise ValueError("value must be >= 0")
```