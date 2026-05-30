# 第 2 章 数学问题

**elif** `remainder >= 4` **and** `roman_digit == 'I'`:

`result += "IV"`

`remainder -= 4`

**else**:

`times = remainder / multiplier`

`remainder = remainder % multiplier`

`result += roman_digit * times`

然而，这很快就会变得令人困惑。

更优雅的做法是为特殊情况插入其他查找值：`int_to_roman_digit_map = {1: "I", 4: "IV", 5: "V", 9: "IX", 10: "X", 40: "XL", 50: "L", 90: "XC", 100: "C", 400: "CD", 500: "D", 900: "CM", 1000: "M"}`

使用这个增强的查找字典解决了问题，并且你能得到正确的答案。

## 验证

让我们用不同的值开始单元测试，以展示正确的转换，特别是包含示例中的四个值：17、444、1971 和 2020：

```python
def arabic_to_roman_number_map():
    return [(1, "I"), (2, "II"), (3, "III"), (4, "IV"), (5, "V"), (7, "VII"), (9, "IX"), (17, "XVII"), (40, "XL"), (90, "XC"), (400, "CD"), (444, "CDXLIV"), (500, "D"), (900, "CM"), (1000, "M"), (1666, "MDCLXVI"), (1971, "MCMLXXI"), (2018, "MMXVIII"), (2019, "MMXIX"), (2020, "MMXX"), (3000, "MMM")]
```