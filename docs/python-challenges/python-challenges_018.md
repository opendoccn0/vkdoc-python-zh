# roman_digit = roman_number[i]

**for** roman_digit **in** reversed(roman_number):

digit_value = value_map[roman_digit]

add_mode = digit_value >= last_digit_value

**if** add_mode:

5 对于语法无效的罗马数字，例如 IXD，可以通过连续应用两次减法规则计算出错误的结果，此处为 489：0 *−* 1 *−* 10 + 500。

第 2 章 数学问题

value += digit_value

last_digit_value = digit_value

**else**:

value -= digit_value

**return** value

value_map = {"I": 1, "V": 5, "X": 10, "L": 50,

"C": 100, "D": 500, "M": 1000}

在代码中，我使用了一种更优雅的遍历方式。使用标准功能 reversed()，你可以得到一个以相反方向遍历数据并提供对相应元素访问的迭代器。注释中显示的是基于索引的处理方式，这种方式不太符合 Python 风格（Pythonic）。

**解决方案 7b：十进制数字** ➤ **罗马数字 (**★★★★✩**)**

编写函数 to_roman_number(value)，该函数将十进制数字转换为（有效的）罗马数字。

**算法** 将十进制数字转换为罗马数字时，你再次使用字典。你按降序排序，以便最大值（1000）位于开头。当前数字值除以这个因子。这得到了该值所需的重复次数。现在通过取模确定余数。重复该过程，直到检查完所有值且余数大于 0。下面以数字 7 为例展示该过程：

7 => 7 / 1000 => 0 => 0 个 'M'

...

7 / 5 = 1 => 1 个 'V'

7 % 5 = 2

2 / 1 = 2 => 2 个 'I'

2 % 1 = 0

=> 'VII'

该过程在 Python 中实现如下（请注意，其中包含一个小陷阱）：

**def** to_roman_number(value):

result = ""

第 2 章 数学问题

remainder = value

