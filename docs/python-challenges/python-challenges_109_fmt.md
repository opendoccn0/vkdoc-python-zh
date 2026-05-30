# |#

## |##

### |###

**4.2.17 练习 17：填充矩形（★★✩✩✩）**

编写函数 `print_box(width, height, fillchar)`，该函数以 ASCII 图形方式绘制指定大小的矩形，并使用传入的填充字符进行填充。

**示例**

下方展示了两个填充方式不同的矩形：

```
+-----+ +-------+
|*****| |$$$$$$$|
|*****| |$$$$$$$|
|*****| |$$$$$$$|
+-----+ |$$$$$$$|
        |$$$$$$$|
        +-------+
```

**4.2.18 练习 18：猜元音（★★✩✩✩）**

编写函数 `translate_vowel(text, replacement)`，将给定文本中的所有元音替换为某个字符或字符串。例如，这可用于制作一个小型猜词游戏，或仅基于辅音来确定单词的相似性。

第 4 章 字符串

**输入**

**替换字符**

**结果**

“guide”

“?”

“g??d?”

“lawnmower” “-”

“l-wnm-w-r”

“quiz”

“_”

“q z”

“lawnmower” “”

“lwnmwr”

**4.3 解答**

**4.3.1 解答 1：数字进制转换（★★✩✩✩）**

基于一个字符串，实现对二进制数的验证以及向十进制数的转换。

对十六进制数重复上述两个操作。

**注意** 该转换可以使用 `int(value, radix)` 解决，二进制数基数为 2，十六进制数基数为 16。但请不要显式使用这些函数；请自行实现它们。

**示例**

**输入**

**方法**

**结果**

“10101” `is_binary_number()` true

“111”

`binary_to_decimal()` 7

“aB ”

`hex_to_decimal()`

**解答 1a（★✩✩✩✩）**

编写函数 `is_binary_number(number)`，检查给定的字符串是否仅由字符 0 和 1 组成（即表示一个二进制数）。

第 4 章 字符串

**算法** 基于暴力遍历和索引的版本会从头到尾逐字符遍历字符串，检查当前字符是否为 0 或 1。如果检测到其他字符，则循环终止并返回 `False`。

```python
def is_binary_number(number):
    is_binary = True
    i = 0
    while i < len(number) and is_binary:
        current_char = number[i]
        is_binary = (current_char == "0" or current_char == "1")
        i += 1
    return is_binary
```

这也可以表述为一个搜索问题，但在返回时需要稍加思考：

```python
def is_binary_number_v2(number):
    i = 0
    while i < len(number) and number[i] in ["0", "1"]:
        i += 1
    return i >= len(number)
```

**Python 快捷方式** 整个功能可以使用 Python 特性以更简单、更易理解的方式实现：

```python
def is_binary_number_short_cut(word):
    for current_char in word:
        if current_char not in ["0", "1"]:
            return False
    return True
```

第 4 章 字符串

**PYTHON 风格：与其请求许可，不如请求原谅**

正如任务中所指出的，仍然可以使用 `int()`。此时你遵循的是 Python 的格言：“与其请求许可，不如请求原谅。” 在这种情况下，这意味着尝试潜在危险的操作，比如使用错误的索引进行访问，并在操作失败时做出适当反应。由于我有很强的 Java 背景，我对这种习惯持相当批判的态度——当然，这种方法通常很实用，但有时也有点风险。不过，让我们看看这个风格上完全可接受的检查变体：

```python
def is_binary_number_v3(number):
    try:
        int(number, 2)
        return True
    except ValueError:
        return False
```

**解答 1b（★★✩✩✩）**

编写函数 `binary_to_decimal(number)`，将一个表示为字符串的（有效）二进制数转换为相应的十进制数。

**算法** 从左到右逐字符遍历字符串，并将每个字符作为二进制位处理。通过将之前转换的值乘以 2 再加上当前值，利用当前字符来计算数值。由于之前实现的函数 `is_binary_number(number)` 确保了输入的有效性，因此可以更清晰地表述该算法，无需特殊处理。

```python
def binary_to_decimal(number):
    if not is_binary_number(number):
        raise ValueError(number + " is not a binary number")
    decimal_value = 0
    for current_char in number:
        value = int(current_char)
        decimal_value = decimal_value * 2 + value
    return decimal_value
```

第 4 章 字符串

**解答 1c（★★✩✩✩）**

再次编写整个转换函数，但这次针对十六进制数。

**算法** 对于十六进制数，因子需要改为 16。此外，现在允许使用字母 A 到 F，包括大写和小写。它们的值通过减法 `ord(current_char.upper()) - ord("A") + 10` 来确定——即将“A”到“F”映射为值 0 到 5，然后加上 10，从而得到正确的值。

```python
def hex_to_decimal(number):
    if not is_hex_number(number):
        raise ValueError(number + " is not a hex number")
    decimal_value = 0
    for current_char in number:
        if current_char.isdigit():
            value = int(current_char)
        else:
            value = ord(current_char.upper()) - ord("A") + 10
        decimal_value = decimal_value * 16 + value
    return decimal_value
```

对有效十六进制数的检查使用了一个巧妙的 `in` 检查，指定了十六进制数所有可能的数字和字母：

```python
def is_hex_number(number):
    for current_char in number:
        if current_char not in "0123456789ABCDEFabcdef":
            return False
    return True
```

**验证**

使用以下输入进行测试，以展示功能的正确性：

```python
@pytest.mark.parametrize("value, expected",
                         [("10101", True), ("222", False), ("12345",
                         False)])
```

第 4 章 字符串

```python
def test_is_binary_number(value, expected):
    assert is_binary_number(value) == expected

@pytest.mark.parametrize("value, expected",
                         [("111", 7), ("1010", 10), ("1111", 15),
                         ("10000", 16)])
def test_binary_to_decimal(value, expected):
    assert binary_to_decimal(value) == expected

@pytest.mark.parametrize("value, expected",
                         [("7", 7), ("A", 10), ("F", 15), ("10", 16)])
def test_hex_to_decimal(value, expected):
    assert hex_to_decimal(value) == expected
```

**4.3.2 解答 2：连接器（★✩✩✩✩）**

编写函数 `join(values, delimiter)`，将字符串列表使用给定的分隔符连接起来，并作为一个字符串返回。请自行实现此功能，不要使用 `str` 类型提供的任何特殊 Python 功能（如 `join()`）。

**示例**

**输入**

**分隔符**

**结果**

`["hello", "world", "message"]`

`" +++ "`

`"hello +++ world +++ message"`

**算法** 从前到后遍历值列表。将文本插入到一个字符串中，添加分隔符字符串，并重复此操作直到最后一个值。作为特殊处理，最后一个值之后不得添加分隔符字符串。

```python
def join(values, delimiter):
    result = ""
    for i, current_value in enumerate(values):
        result += current_value
```