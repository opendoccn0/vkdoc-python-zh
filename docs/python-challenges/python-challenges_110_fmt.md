# 最后一次出现后无分隔符

## 第 4 章 字符串

```python
if i < len(values) - 1:
    result += delimiter
return result
```

**Python 快捷方式** 字符串拼接可以以一种简洁且易于理解的方式编写，并使用适当的函数 `join()` 而无需特殊处理：

```python
result = delimiter.join(values)
```

使用模块 `functools` 中的 `reduce()` 的变体如下所示：

```python
import functools
result = functools.reduce(lambda str1, str2: str1 + delimiter +
    str2, values)
```

顺便提一下，当你想要将列表中的值转换为字符串时，函数 `join()` 也很方便。为此，你可以使用空字符串作为分隔符。

```python
"".join(values)  # 技巧：将列表转换为字符串
```

### 验证

为了测试，请使用以下输入，它们展示了正确的功能：

```python
@pytest.mark.parametrize("values, delimiter, expected",
    [(["hello", "world", "message"], " +++ ",
      "hello +++ world +++ message")])
def test_join(values, delimiter, expected):
    assert join(values, delimiter) == expected
```

## 4.3.3 解法 3：反转字符串（★★✩✩✩）

编写函数 `reverse(text)`，该函数反转字符串中的字母并将其作为结果返回。请自行实现此功能；换句话说，不要使用任何特殊的 Python 功能，例如 `[::-1]`。

### 示例

| 输入 | 结果 |
| :--- | :--- |
| "aBCD" | "DCBa" |
| "OttO" | "OttO" |
| "peter" | "retep" |

### 算法

最初，一个想法可能是从末尾开始逐字符遍历原始字符串，并将相应字符添加到结果中：

```python
def reverse(text):
    reversed_text = ""
    for i in range(len(text) - 1, -1, -1):
        current_char = text[i]
        reversed_text += current_char
    return reversed_text
```

`for` 循环中多次出现的 `-1` 有点混乱。内置功能 `reversed()` 允许你从后向前逐字符遍历文本，这更具可读性：

```python
def reverse_nicer(text):
    reversed_text = ""
    for current_char in reversed(text):
        reversed_text += current_char
    return reversed_text
```

然而，存在一个小问题。使用 `+=` 进行字符串拼接可能代价高昂，因为 Python 中的字符串是不可变的，因此会创建新的字符串对象。通常，每次外部可见的更改都会创建一个新字符串。

### 优化算法

那么，如何才能更节省内存呢？例如，如果需要极其频繁地反转非常长的字符串？

思路是使用 `list()` 将字符串转换为列表，并直接对其进行操作。此外，你使用两个指针，*left* 和 *right*，它们最初分别指向第一个和最后一个字符。现在你交换各个字母，并且位置指针向内移动。只要满足 *left < right*，就重复整个过程；如果 *left >= right*，则终止该过程。

让我们用文本 `ABCD` 来说明这个过程，其中 `l` 代表 *left*，`r` 代表 *right*：

```
A B C D
l     r
D B C A
l   r
D C B A
  r l => 结束
```

你按照如下方式实现所描述的过程：

```python
def reverse_inplace(text):
    original_chars = list(text)
    left = 0
    right = len(original_chars) - 1
    while left < right:
        left_char = original_chars[left]
        right_char = original_chars[right]
        original_chars[left] = right_char
        original_chars[right] = left_char
        left += 1
        right -= 1
```