# 技巧：将列表转换为字符串

返回`"".join(original_chars)`

**Python 快捷方式** 当然，整个操作可以通过以下两次调用更简单地实现。不过，本练习的目的是让你了解逐字符处理以及可能的优化方法。

```python
reversed_text = text[::-1]
reversed_text = "".join(reversed(text))
```

## 第 4 章 字符串

### 验证

让我们编写一个单元测试来验证所需功能：

```python
def input_and_expected():
    return [("ABCD", "DCBA"), ("OTTO", "OTTO"), ("PETER", "RETEP")]

@pytest.mark.parametrize("input, expected",
                         input_and_expected())
def test_reverse(input, expected):
    assert reverse(input) == expected

@pytest.mark.parametrize("input, expected",
                         input_and_expected())
def test_reverse_inplace(input, expected):
    assert reverse_inplace(input) == expected
```

### 4.3.4 解决方案 4：回文 (★★★✩✩)

#### 解决方案 4a (★★✩✩✩)

编写函数`is_palindrome(text)`，检查给定字符串是否为回文，忽略大小写。回文是指正读反读都一样的单词。

**注意** 你可以使用`[::-1]`轻松完成验证。但请明确不要使用 Python 组件；请自行实现该功能。

**示例**

| 输入 | 结果 |
| :--- | :--- |
| "Otto" | true |
| "aBCBX" | False |
| "aBCXcba" | true |

## 第 4 章 字符串

### 面试技巧

在面试中，你可以提出以下问题来明确任务范围：

• 是否区分大小写？
  答案：不区分

• 空格是否相关？
  答案：先相关，后不相关，最后忽略

### 算法

与练习 3 类似，将字符串表示为列表，从左侧和右侧各向内移动一个位置，只要字符匹配且左侧位置仍小于右侧位置，就继续移动：

```python
def is_palindrome(text):
    left = 0
    right = len(text) - 1
    lower_input = text.lower()
    is_same_char = True
    while left < right and is_same_char:
        is_same_char = (lower_input[left] == lower_input[right])
        left += 1
        right -= 1
    return is_same_char
```

**Python 快捷方式** 当然，整个操作可以通过调用内置功能`[::-1]`直接实现。但这会生成一个额外的字符串。

```python
def is_palindrome_short(text):
    adjusted_input = text.lower()
    return adjusted_input == adjusted_input[::-1]
```

### 递归算法

如何递归地解决回文问题，而不使用列表作为辅助数据结构？在阅读第 3 章并完成其中一些递归练习后，你应该能够轻松实现这一点。牢记辅助函数的策略或惯用法，可以得出以下递归实现，该实现从外部开始，始终检查两个字符。只要字符匹配且左侧位置小于右侧位置，就继续向内进行。

```python
def is_palindrome_rec(text):
    return is_palindrome_rec_in_range(text.lower(), 0, len(text) - 1)

def is_palindrome_rec_in_range(text, left, right):
    if left >= right:
        return True
    if text[left] == text[right]:
        return is_palindrome_rec_in_range(text, left + 1, right - 1)
    return False
```

另一种方法是始终通过字符来缩短字符串。为什么这个逻辑上合理的解决方案在实践中不太好？答案显而易见：这会导致创建许多临时字符串对象。此外，还需要进行大量的复制操作。

#### 解决方案 4b (★★★✩✩)

编写一个扩展，不考虑空格和标点符号，从而可以检查整个句子，例如：
`Was it a car or a cat I saw?`

### 算法

你可以在算法中加入对空格的特殊检查。不过，更简单的方法是创建一个函数版本，在调用原始函数之前，替换掉所有不需要的标点符号和空格。

```python
def is_palindrome_special(text, ignore_spaces_and_punctuation):
    adjusted_input = text.lower()
    if ignore_spaces_and_punctuation:
        adjusted_input = adjusted_input.replace(" ", "")
        adjusted_input = adjusted_input.replace("!", "")
        adjusted_input = adjusted_input.replace(".", "")
    return is_palindrome_rec(adjusted_input)
```

## 第 4 章 字符串

请注意，`replace()`不支持使用正则表达式来移除特殊字符。这里针对空格、感叹号和句点进行了处理。因此，你只需相应地调用三次。

**提示：PYTHON 中的正则表达式**

如果你更倾向于使用正则表达式，可以按如下方式使用`re`模块：

```python
import re

def is_palindrome_special_with_reg_ex(text, ignore_spaces_and_punctuation):
    adjusted_input = text.lower()
    if ignore_spaces_and_punctuation:
        adjusted_input = re.sub(r"[ !\.\?]", "", adjusted_input)
    return is_palindrome_rec(adjusted_input)
```

### 验证

为了验证，你再次编写一个单元测试，使用以下输入来展示正确的操作：

```python
def palindrome_inputs_and_expecteds():
    return [("Otto", True),
            ("ABCBX", False),
            ("ABCXcba", True)]

@pytest.mark.parametrize("input, expected",
                         palindrome_inputs_and_expecteds())
def test_is_palindrome(input, expected):
    assert is_palindrome(input) == expected

@pytest.mark.parametrize("input, expected",
                         palindrome_inputs_and_expecteds())
def test_is_palindrome_rec(input, expected):
    assert is_palindrome_rec(input) == expected
```

## 第 4 章 字符串

```python
@pytest.mark.parametrize("input, expected",
                         [("Was it a car or a cat i saw.", True),
                          ("This is not a Palindrome!", False)])
def test_is_palindrome_special(input, expected):
    ignore_spaces_and_punctuation = True
    assert is_palindrome_special(input,
                                 ignore_spaces_and_punctuation) == expected
```

### 发现：注重可理解性

对于字符串，由于其 API 和基于位置/索引的访问，选择迭代解决方案是非常自然的。如果你需要判断一个数字的各位数字是否为回文，这种方法就不再方便了。这可以通过递归和一些思考来实现，而无需像第 3.3.10 节练习 10 所示的那样通过转换来绕弯子。

在前一个练习中开发了`reverse()`功能后，你可以在此处按如下方式利用它：

```python
def is_palindrome_with_reverse(text):
```

adjusted_input = text.lower()

`return` adjusted_input == reverse(adjusted_input)

这表明，面向问题和上下文的编程能够创建可理解且可维护的解决方案。可理解性、可维护性和可变更性在实践中非常重要，因为源代码通常因需求变更或新增而被修改的频率远高于从头创建。

### 4.3.5 解决方案 5：无重复字符 (★★★✩✩)

判断给定字符串是否包含重复字母。大小写字母不应有区别。为此编写函数 `check_no_duplicate_chars(text)`。

第 4 章 字符串

**示例**

| 输入 | 结果 |
| :--- | :--- |
| "Otto" | False |
| "adrian" | False |
| "Micha" | true |
| "aBCDeFg" | true |

**算法**
在解决任务时，你可能会想到将单个字符存储在一个集合中。你从头到尾逐字符遍历输入。对于每个字符，检查它是否已经在集合中。如果是，则说明遇到了重复字符，并中止处理。否则，将该字符插入集合，并继续处理下一个字符，直到到达输入末尾或检测到重复字符。

```python
def check_no_duplicate_chars(text):
    contained_chars = set()
    for current_char in text.upper():
        if current_char in contained_chars:
            return False
        contained_chars.add(current_char)
    return True
```

**Python 快捷方式**
尽管所示的实现相当直接，但还存在其他更紧凑的替代方案。它们利用了任何字符串都可以使用 `list()` 或 `set()` 函数转换为列表或集合这一事实。如果没有重复项，字符数必须等于字符串的长度。话虽多，指令却少……整个事情可以表述如下：

```python
def check_no_duplicate_chars_v2(text):
    upper_case_input = text.upper()
    return len(upper_case_input) == len(set(upper_case_input))
```

第 4 章 字符串

**验证**
你再次使用单元测试来验证所需功能：

```python
@pytest.mark.parametrize("input, expected",
[("Otto", False), ("Adrian", False),
("Micha", True), ("ABCDEFG", True)])
def test_check_no_duplicate_chars(input, expected):
    assert check_no_duplicate_chars(input) == expected
```

### 4.3.6 解决方案 6：移除重复字母 (★★★✩✩)

编写函数 `remove_duplicates(text)`，在给定文本中每个字母只保留一次，从而删除所有后续重复项，忽略大小写。但是，字母的原始顺序应保持不变。

**示例**

| 输入 | 结果 |
| :--- | :--- |
| "bananas" | "bans" |
| "lalalamama" | "lam" |
| "MiChaeL" | "MiChaeL" |
| "aaBbcCdD" | "aBcd" |

**算法**
再次，你逐字符遍历字符串，并将相应的字母存储在一个名为 `already_seen` 的集合中。如果当前字符尚未包含在其中，则将其同时包含在集合和结果文本中。但是，如果此类字符已存在，则继续处理输入的下一个字符。

```python
def remove_duplicates(text):
    result = ""
    already_seen = set()
    for current_char in text:
        if not current_char.lower() in already_seen:
            already_seen.add(current_char.lower())
            result += current_char
    return result
```

第 4 章 字符串

**验证**
使用以下单元测试检查重复字母的移除：

```python
@pytest.mark.parametrize("input, expected",
[("bananas", "bans"),
("lalalamama", "lam"),
("MICHAEL", "MICHAEL"),
("AaBbcCdD", "ABcd")])
def test_remove_duplicates(input, expected):
    assert remove_duplicates(input) == expected
```

### 4.3.7 解决方案 7：首字母大写 (★★✩✩✩)

**练习 7a (★★✩✩✩)**

编写函数 `capitalize(text)`，将给定文本转换为英文标题格式，其中每个单词以大写字母开头。你明确不得使用 `str` 类型的内置函数 `title()`。

**示例**

| 输入 | 结果 |
| :--- | :--- |
| "this is a very special title" | "this is a Very Special title" |
| "effective java is great" | "effective Java is great" |

**算法**
由于字符串是不可变的，你首先将内容复制到一个列表中进行修改。你从前往后遍历此列表，寻找新单词的开头。作为一个指示器，你使用一个布尔标志 `capitalize_next_char`。这表示下一个单词的第一个字母需要大写。最初，此标志为 `True`，因此当前（第一个）字符被转换为大写字母。这仅适用于字母，不适用于数字。转换后，标志被重置，并跳过字母，直到找到一个空格。然后你将标志重置为 `True`。重复此过程，直到到达列表末尾。最后，从包含修改的列表中创建一个新字符串。

```python
def capitalize(text):
    input_chars = list(text)
    capitalize_next_char = True
    for i, current_char in enumerate(input_chars):
        if current_char.isspace():
            capitalize_next_char = True
        elif capitalize_next_char and current_char.isalpha():
            input_chars[i] = current_char.upper()
            capitalize_next_char = False
    return "".join(input_chars)
```

让我们在 Python 命令行中尝试一下：

```python
>>> capitalize("seems to be okay")
'Seems To Be Okay'
```

现在，你可能会对数字或其他非字母字符后的字母应该发生的行为感到疑惑：

```python
>>> capitalize("what should happen with -a +b 1c")
'What Should Happen With -A +B 1C'
```

**提示：特殊处理变体**
刚才，我提出了一个特殊情况。如何处理它取决于定义。如果特殊字符后的字母不应转换为大写，这可以轻松实现。与之前的区别很微妙：你移除了 `isalpha()` 检查，并在所有情况下调用 `upper()`。这是可能的，因为该函数不仅可以处理字母，还可以处理其他字符。

```python
def capitalize_special(text):
    input_chars = list(text)
    capitalize_next_char = True
    for i, current_char in enumerate(input_chars):
        if current_char.isspace():
            capitalize_next_char = True
        elif capitalize_next_char:
            input_chars[i] = current_char.upper()
            capitalize_next_char = False
    return "".join(input_chars)
```

这将产生以下输出：

```python
>>> capitalize_special("what should happen with -a +b 1c")
'What Should Happen With -a +b 1c'
```

**空白字符的行为**
观察空白字符的处理方式也很有趣：

```python
print(capitalize("This is a text"))
print(capitalize("This \t is a text"))
```

这将返回以下结果，并非完全出乎意料——这不会在你的任务中进一步考虑：

```
This is a text
This is a text
```

**Python 快捷方式** 所需功能可以通过列表推导式和 `split()` 实现如下：

```python
def capitalize_shorter(text):
    converted = [word[0].upper() + word[1:] for word in text.split()]
    return " ".join(converted)
```

对于两个输入，这提供了相同的结果：

```python
>>> print(capitalize_shorter("This is a text"))
This Is A Text

>>> print(capitalize_shorter("This \t is a text"))
This Is A Text
```

## 第 4 章 字符串

### 练习 7b：修改 (★★✩✩✩)

现在假设输入是一个字符串列表，并且应返回一个字符串列表，其中各个单词以大写字母开头。

**算法** 首先，创建一个列表来存储转换后的单词。然后遍历给定列表的所有元素，并通过调用函数 `capitalize_word()` 处理每个元素。要将第一个字符转换为大写字母，使用 `[0]` 索引获取它，然后调用 `upper()`。剩余字符通过切片 `[1:]` 返回。从两者形成一个新单词，并插入到结果中。为了使函数 `capitalize_word()` 具有容错性，它通过健全性检查处理空输入。

```python
def capitalize_words(words):
    return [capitalize_word(word) for word in words]

def capitalize_word(word):
    if not word:
        return ""
    return word[0].upper() + word[1:]
```

### 练习 7c：特殊处理 (★★✩✩✩)

在标题中，经常会遇到对单词的特殊处理。例如，“is”和“a”不大写。将此实现为函数 `capitalize_special_2(words, ignorable_words)`，该函数将排除在转换之外的单词作为第二个参数。

**示例**

| 输入 | 例外 | 结果 |
| :--- | :--- | :--- |
| `["this", "is", "a", "title"]` | `["is", "a"]` | `["this", "is", "a", "title"]` |

**算法** 之前开发的功能通过一个不应转换的单词列表进行了扩展。在遍历时，你检查当前单词是否在否定列表中。如果是，则将其添加到结果中而不进行修改。否则，你执行与之前相同的操作。

```python
def capitalize_special_2(words, ignorable_words):
    capitalized_words = []
    for word in words:
        if word in ignorable_words:
            capitalized_words.append(word)
        else:
            capitalized_words.append(capitalize_word(word))
    return capitalized_words
```

**验证**

对于测试，使用以下输入，这些输入展示了正确的功能：

```python
@pytest.mark.parametrize("input, expected",
    [("this is a very special title",
      "This Is A Very Special Title"),
     ("effective java is great",
      "Effective Java Is Great")])
def test_capitalize(input, expected):
    assert capitalize(input) == expected

@pytest.mark.parametrize("words, expected",
    [(["this", "is", "a", "very", "special", "title"],
      ["This", "Is", "A", "Very", "Special", "Title"]),
     (["effective", "java", "is", "great"],
      ["Effective", "Java", "Is", "Great"])])
def test_capitalize_words(words, expected):
    assert capitalize_words(words) == expected

@pytest.mark.parametrize("words, expected",
    [(["this", "is", "a", "very", "special", "title"],
      ["This", "is", "a", "Very", "Special", "Title"]),
     (["effective", "java", "is", "great"],
      ["Effective", "Java", "is", "Great"])])
def test_capitalize_special_2(words, expected):
    assert capitalize_special_2(words, ["a", "is"]) == expected
```

### 4.3.8 解决方案 8：旋转 (★★✩✩✩)

考虑两个字符串 `str1` 和 `str2`，其中第一个字符串应比第二个长。判断第一个字符串是否包含第二个字符串。在此过程中，第一个字符串中的字符也可以旋转。字符可以从开头或结尾移动到相反的位置（甚至可以重复移动）。为此，创建函数 `contains_rotation(str1, str2)`，该函数在检查时不区分大小写。

**示例**

| 输入 1 | 输入 2 | 结果 |
| :--- | :--- | :--- |
| `"aBCD"` | `"aBC"` | `true` |
| `"aBCDeF"` | `"eFaB"` | `true` (`"aBCDeF"` < x 2 ⇒ `"CDeFaB"` contains `"eFaB"`) |
| `"BCDe"` | `"eC"` | `False` |
| `"Challenge"` | `"geCh"` | `true` |

**面试技巧：可能的问题和解决方案思路**

在面试中，你可以提出以下问题来明确任务：

• 旋转方向是已知的 ← / → 吗？
答案：未知，任意

• 旋转检查是否区分大小写？
答案：不区分，视为相同

**思路 1：暴力法** 作为第一个想法，你可以尝试所有组合。从无旋转开始。然后将字符串 `str1` 向左旋转，并检查这个旋转后的字符串是否包含在 `str2` 中。在最坏的情况下，此过程最多重复 n 次。这是极其低效的。

**思路 2：首先检查旋转是否有意义** 解决此问题的另一个想法是预先为每个字符串将所有字符收集到一个集合中，然后使用 `issubset()` 检查是否包含所有需要的字母。但即使这样也很费力，并且不能很好地反映要解决的问题。

**思路 3：实际过程** 思考一下，考虑如何在纸上解决这个问题。在某个时刻，你会想到将单词写两次：

```
ABCDEF EFAB
ABCD**EFAB**CDEF EFAB
```

**算法** 检查一个字符串是否可以通过旋转出现在另一个字符串中，可以通过将较长的字符串写在另一个后面的简单技巧来非常优雅地解决。在组合中，你检查要搜索的字符串是否包含在其中。通过这种方法，解决方案既出奇地短，又极其简单：

```python
def contains_rotation(str1, str2):
    new_doubled_str1 = (str1 + str1).lower()
    return str2.lower() in new_doubled_str1
```

**验证**

对于测试，使用以下输入，这些输入展示了正确的操作：

```python
@pytest.mark.parametrize("str1, str2, expected",
    [("ABCD", "ABC", True),
     ("ABCDEF", "EFAB", True),
     ("BCDE", "EC", False),
     ("Challenge", "GECH", True)])
def test_contains_rotation(str1, str2, expected):
    assert contains_rotation(str1, str2) == expected
```

### 4.3.9 解决方案 9：格式良好的括号 (★★✩✩✩)

编写函数 `check_braces(text)`，检查作为字符串传递的圆括号序列是否包含匹配的（正确嵌套的）括号对。

**示例**

| 输入 | 结果 | 注释 |
| :--- | :--- | :--- |
| `"(( ))"` | `true` | |
| `"( )( )"` | `true` | |
| `"(( ))**)**"` | `False` | 尽管左右括号数量相同，但嵌套不正确 |
| `"(( ))"` | `False` | 没有合适的括号 |
| `"((( )"` | `False` | |

# 没有合适的括号

## 算法

不经思考，你可能会倾向于尝试所有可能的组合。经过一些思考，你可能会得出以下优化：你只计算左括号的数量，并将其与右括号的数量进行比较。你必须考虑右括号出现在左括号之前的细节。按如下步骤进行：从前往后遍历字符串。如果当前字符是左括号，则将左括号计数器加一。如果是右括号，则将计数器减一。如果计数器低于 0，则遇到了一个没有对应左括号的右括号。最后，计数器必须等于 0，这样才代表正确的括号匹配。

```python
def check_braces(text):
    opening_count = 0
    for ch in text:
        if ch == "(":
            opening_count += 1
        elif ch == ")":
            opening_count -= 1
        if opening_count < 0:
            return False
    return opening_count == 0
```

# 第 4 章 字符串

## 验证

使用以下输入对你新开发的括号匹配检查进行参数化测试——使用一个额外的提示参数作为技巧，该参数不用于测试，仅用于准备信息性输出：

```python
@pytest.mark.parametrize("input, expected, hint",
                         [("(())", True, "ok"),
                          ("()()", True, "ok"),
                          ("(()))(())", False, "嵌套不正确"),
                          ("(()", False, "没有匹配的括号"),
                          (")()", False, "以右括号开头")])
def test_check_braces(input, expected, hint):
    assert check_braces(input) == expected
```

## 4.3.10 解决方案 10：变位词 (★★✩✩✩)

术语“变位词”用于描述两个包含相同字母且频率相同的字符串。这里，大小写不应有区别。编写函数 `is_anagram(str1, str2)`。

### 示例

| 输入 1 | 输入 2 | 结果 |
| :--- | :--- | :--- |
| "Otto" | "toto" | true |
| "Mary" | "army" | true |
| "ananas" | "Bananas" | False |

### 算法

任务描述提供了如何进行的提示。首先，你使用函数 `calc_char_frequencies(text)` 将单词转换为直方图。在这里，你逐字符遍历各个单词并填充一个字典。对两个单词都执行此操作。然后，为了找出差异，将得到的两个字典进行比较。

```python
def is_anagram(str1, str2):
    char_counts1 = calc_char_frequencies(str1)
    char_counts2 = calc_char_frequencies(str2)
    return char_counts1 == char_counts2

def calc_char_frequencies(text):
    char_counts = {}
    for current_char in text.upper():
        if current_char in char_counts:
            char_counts[current_char] += 1
        else:
            char_counts[current_char] = 1
    return char_counts
```

### Python 快捷方式

创建直方图（即计算字母频率）可以写得更紧凑一些——但依我之见，可读性稍差。因此，让我们利用 `setdefault()` 返回键的当前值，或者在键不存在时返回此处给定的默认值这一事实。

```python
def calc_char_frequencies_shorter(text):
    char_counts = {}
    for current_char in text.upper():
        char_counts[current_char] = char_counts.setdefault(current_char, 0) + 1
    return char_counts
```

### 验证

对于测试，使用以下输入，这些输入展示了正确的功能：

```python
@pytest.mark.parametrize("str1, str2, expected",
                         [("Otto", "Toto", True),
                          ("Mary", "Army", True),
                          ("Ananas", "Bananas", False)])
def test_is_anagram(str1, str2, expected):
    assert is_anagram(str1, str2) == expected
```

# 第 4 章 字符串

## 4.3.11 解决方案 11：摩尔斯电码 (★★✩✩✩)

编写函数 `to_morse_code(text)`，能够将给定文本翻译成摩尔斯电码字符。它们由每个字母一到四个短音和长音序列组成，用点 (`.`) 或短横 (`-`) 表示。为了更容易区分，每个音调之间放置一个空格，每个字母音调序列之间放置三个空格。否则，`S` (`...`) 和 `EEE` (`---`) 将无法区分。

为简单起见，将范围限制在字母 `E`、`O`、`S`、`T`、`W`，并使用以下编码：

| 字母 | 摩尔斯电码 |
| :--- | :--- |
| e | . |
| O | - - - |
| S | . . . |
| t | - |
| W | . - - |

### 示例

| 输入 | 结果 |
| :--- | :--- |
| SOS | . . . - - - . . . |
| tWeet | - . - - . . - |
| WeSt | . - - . . . . - |

### 算法

逐字符遍历字符串，并将当前字符映射到相应的摩尔斯电码。函数 `convert_to_morse_code(current_char)` 执行此任务。

```python
def to_morse_code(text):
    converted_msg = ""
    for current_char in text.upper():
        converted_letter = convert_to_morse_code(current_char)
        converted_msg += converted_letter
        converted_msg += " "
    return converted_msg.strip()
```

在其他编程语言中，单个字母的映射使用 `switch` 完成，而在 Python 中，有一个使用字典的技巧：

```python
def convert_to_morse_code(current_char):
    chars_to_morse = {"E": ".",
                      "O": "- - -",
                      "S": ". . .",
                      "T": "-",
                      "W": ". - -"}
    return chars_to_morse[current_char]
```

### 现代 Python 和 match

在许多语言中，可以使用 `if` 语句以及 `switch` 语句来表达情况区分。后者在 Python 中长期以来一直缺失。随着 Python 3.10 的到来，出现了 `match`，一个更强大的用于情况区分的变体，我们现在终于可以用它来实现 `switch` 语句。更多细节请参考附录 D 中的 D.2 节。

如前所述，你可以使用新的关键字 `match` 和 `case` 来制定如下情况区分：

```python
def convert_to_morse_code(current_char):
    value = "?"
    match current_char:
        case "E": value = "."
        case "O": value = "- - -"
        case "S": value = ". . ."
        case "T": value = "-"
        case "W": value = ". - -"
    return value
```

### 额外内容

进行一些实验和研究，找出字母表中所有字母对应的摩尔斯电码，以便转换你的名字。你可以在 [`en.wikipedia.org/wiki/Morse_code`](https://en.wikipedia.org/wiki/Morse_code) 找到必要的提示。

### 验证

让我们使用单元测试进行检查，如下所示：

```python
@pytest.mark.parametrize("input, expected",
                         [("SOS", ". . . - - - . . ."),
                          ("TWEET", "- . - - . . -"),
                          ("OST", "- - - . . . -"),
                          ("WEST", ". - - . . . . -")])
def test_to_morse_code(input, expected):
    assert to_morse_code(input) == expected
```

**4.3.12 解决方案 12：模式检查器 (★★★✩✩)**

编写函数 `matches_pattern(pattern, text)`，检查一个以空格分隔的字符串（第二个参数）是否符合以单个字符形式作为第一个参数传递的模式结构。

**示例**

| 输入模式 | 输入文本 | 结果 |
| :--- | :--- | :--- |
| "xyyx" | "tim mike tim" | true |
| "xyyx" | "tim mike tom tim" | False |
| "xyxx" | "tim mike tim" | False |
| "xxxx" | "tim tim tim" | true |

第 4 章 字符串

**面试技巧：问题解决策略**

对于此类练习，你应该始终提出一些问题来澄清上下文并获得更好的理解。对于此示例，可能的问题包括：

1.  模式是否仅限于字符 x 和 y？
    答案：否，但每个占位符只有一个字母
2.  模式是否总是只有四个字符长？
    答案：否，任意长度
3.  模式中是否包含空格？
    答案：否
4.  输入是否总是恰好用一个空格分隔？
    答案：是

**算法**
与往常一样，首先理解问题并确定合适的数据结构非常重要。你可能将模式规范识别为字符序列，将输入值识别为空格分隔的单词。它们可以使用 `split()` 转换为相应的单个值列表。最初，你检查模式长度和输入值列表的长度是否匹配。只有在这种情况下，你才像之前多次做的那样逐字符遍历模式。作为辅助数据结构，你使用一个字典，将模式的单个字符映射到单词。现在你检查是否已经为某个模式字符插入了另一个单词。借助这个技巧，你可以轻松检测到映射错误。

```python
def matches_pattern(pattern, text):
```