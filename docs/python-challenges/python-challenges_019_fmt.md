# 降序排列 => 从最大值开始

```python
for i in sorted(int_to_roman_digit_map.keys(), reverse=True):
    if remainder > 0:
        multiplier = i
        roman_digit = int_to_roman_digit_map[i]
        times = remainder // multiplier
        remainder = remainder % multiplier
        result += roman_digit * times
return result
```

`int_to_roman_digit_map = {1: "I", 5: "V", 10: "X", 50: "L", 100: "C", 500: "D", 1000: "M"}`

这里，函数`divmod()`是一个不错的选择。那么调用

```python
times = remainder // multiplier
remainder = remainder % multiplier
```

可以简化为以下一行代码：

```python
times, remainder = divmod(remainder, multiplier)
```

然而，上面显示的转换还不是 100% 正确的，因为它没有遵守“不超过三次”的规则，并且会重复数字四次。尝试使用 147 作为输入，结果会是`CXXXXVII`。要解决这个问题，你可以考虑实现一些特殊处理，下面仅作提示：

```python
multiplier = i
roman_digit = int_to_roman_digit_map[i]
if remainder >= 900 and roman_digit == 'D':
    result += "CM"
    remainder -= 900
```