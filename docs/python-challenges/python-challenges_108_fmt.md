# 格式化输出的变体

`print("the", product, "costs", price)`

`print("the {} costs {}".format(product, price))`

`print(f"the %s costs %d" % (product, price))`

`print(f"the {product} costs {price}")`

所有四种变体都会产生以下输出：

the Apple iMac costs 3699

## 第 4 章 字符串

### 4.1.8 字符处理

如果需要处理单个字符，可以使用函数 `ord()` 和 `chr()`。

`chr()` 将一个数值转换为长度为 1 的字符串，而 `ord()` 则将这样一个字符串转换为一个 `int` 值：

```python
>>> ord("A")
>>> chr(65)
'A'
>>> ord("0")
>>> chr(48)
'0'
```

### 4.1.9 示例：字符串处理

作为字符串处理的最后一个示例，你想要统计一个字符串中每个字母出现的次数，并且不区分大小写。对于文本 “Otto”，由于转换为小写字母，你期望得到 2 个 t 和 2 个 o。这种处理方式也称为 ***直方图***。这是一种对象（通常是数值）分布的表示方法。在摄影中，它也用于表示图片的亮度分布。以下内容是关于文本中字母频率的分布或确定。为此，你首先使用 `lower()` 将输入转换为小写，然后遍历这个字符串。通过调用 `isalpha()`，你确保只统计字母。

```python
from operator import itemgetter

def generate_character_histogram(word):
    char_count_map = {}
    for current_char in list(word.lower()):
        if current_char.isalpha():
            if current_char in char_count_map:
                char_count_map[current_char] += 1
            else:
                char_count_map[current_char] = 1
    return dict(sorted(char_count_map.items(), key=itemgetter(0)))
```

让我们在 Python 命令行中尝试一下：

```python
>>> generate_character_histogram("Otto")
{'o': 2, 't': 2}
>>> generate_character_histogram("Hello Micha")
{'a': 1, 'c': 1, 'e': 1, 'h': 2, 'i': 1, 'l': 2, 'm': 1, 'o': 1}
>>> generate_character_histogram("Python Challenges, Your Python Training")
{'a': 2, 'c': 1, 'e': 2, 'g': 2, 'h': 3, 'i': 2, 'l': 2, 'n': 5, 'o': 3,
 'p': 2, 'r': 2, 's': 1, 't': 3, 'u': 1, 'y': 3}
```

## 4.2 练习

### 4.2.1 练习 1：数字转换 (★★✩✩✩)

基于一个字符串，实现对二进制数的验证及其转换。

对十六进制数重复上述操作。

**注意** 可以使用 `int(value, radix)` 并指定基数为 2（二进制）或 16（十六进制）来解决转换问题。但请不要显式使用这些函数；请自行实现。

**示例**

| 输入 | 方法 | 结果 |
| :--- | :--- | :--- |
| “10101” | `is_binary_number()` | `true` |
| “111” | `binary_to_decimal()` | |
| “aB” | `hex_to_decimal()` | |

#### 练习 1a (★✩✩✩✩)

编写函数 `is_binary_number(number)`，检查给定的字符串是否仅由字符 0 和 1 组成（即表示一个二进制数）。

#### 练习 1b (★★✩✩✩)

编写函数 `binary_to_decimal(number)`，将以字符串形式表示的（有效的）二进制数转换为相应的十进制数。

#### 练习 1c (★★✩✩✩)

再次编写整个转换函数，但这次是针对十六进制数。

### 4.2.2 练习 2：连接器 (★✩✩✩✩)

编写函数 `join(values, delimiter)`，使用给定的分隔符连接一个字符串列表，并将其作为一个字符串返回。请自行实现此功能，不要使用 `str` 类型提供的任何特殊 Python 功能，如 `join()`。

**示例**

| 输入 | 分隔符 | 结果 |
| :--- | :--- | :--- |
| [“hello”, “world”, “message”] | “ +++ ” | “hello +++ world +++ message” |

### 4.2.3 练习 3：反转字符串 (★★✩✩✩)

编写函数 `reverse(text)`，反转字符串中的字母并返回结果。请自行实现；换句话说，不要使用任何特殊的 Python 功能，例如 `[::-1]`。

**示例**

| 输入 | 结果 |
| :--- | :--- |
| “aBCD” | “DCBa” |
| “OttO” | “OttO” |
| “peter” | “retep” |

### 4.2.4 练习 4：回文 (★★★✩✩)

#### 练习 4a (★★✩✩✩)

编写函数 `is_palindrome(text)`，检查给定的字符串是否为回文，不区分大小写。回文是指正读反读都一样的单词。

**注意** 你可以使用 `[::-1]` 轻松解决验证问题。但请明确不要使用 Python 组件；请自行实现该功能。

**示例**

| 输入 | 结果 |
| :--- | :--- |
| “Otto” | `true` |
| “aBCBX” | `False` |
| “aBCXcba” | `true` |

#### 练习 4b (★★★✩✩)

编写一个扩展函数，忽略空格和标点符号，从而可以检查整个句子，例如：

Was it a car or a cat I saw?

### 4.2.5 练习 5：无重复字符 (★★★✩✩)

判断一个给定的字符串是否包含重复的字母。大写和小写字母不应有区别。为此，编写函数 `check_no_duplicate_chars(text)`。

**示例**

| 输入 | 结果 |
| :--- | :--- |
| “Otto” | `False` |
| “adrian” | `False` |
| “Micha” | `true` |
| “aBCDeFg” | `true` |

### 4.2.6 练习 6：移除重复字母 (★★★✩✩)

编写函数 `remove_duplicates(text)`，在给定的文本中每个字母只保留一次，从而删除所有后续的重复项，不区分大小写。但是，字母的原始顺序应保持不变。

**示例**

| 输入 | 结果 |
| :--- | :--- |
| “bananas” | “bans” |
| “lalalamama” | “lam” |
| “MiChaeL” | “MiChaeL” |
| “aaBbcCdD” | “aBcd“ |

### 4.2.7 练习 7：首字母大写 (★★✩✩✩)

#### 练习 7a (★★✩✩✩)

编写函数 `capitalize(text)`，将给定的文本转换为英文标题格式，其中每个单词以大写字母开头。你明确不能使用 `str` 类型的内置函数 `title()`。

**示例**

| 输入 | 结果 |
| :--- | :--- |
| “this is a very special title” | “this is a Very Special title” |
| “effective java is great” | “effective Java is great” |

#### 练习 7b：修改 (★★✩✩✩)

现在假设输入是一个字符串列表，并且应返回一个字符串列表，其中每个单词以大写字母开头。

#### 练习 7c：特殊处理 (★★✩✩✩)

在标题中，经常会遇到对单词的特殊处理。例如，“is” 和 “a” 不大写。将此实现为函数 `capitalize_special_2(words, ignorable_words)`，该函数将排除在转换之外的单词作为第二个参数。

**示例**

| 输入 | 例外 | 结果 |
| :--- | :--- | :--- |
| [“this”, “is”, “a”, “title”] | [“is”, “a”] | [“this”, “is”, “a”, “title”] |

### 4.2.8 练习 8：旋转 (★★✩✩✩)

考虑两个字符串 `str1` 和 `str2`，其中第一个字符串应比第二个长。判断第一个字符串是否包含第二个字符串。在此过程中，第一个字符串中的字符也可以旋转。字符可以从开头或结尾移动到相反的位置（甚至可以重复移动）。为此，创建函数 `contains_rotation(str1, str2)`，该函数在检查时不区分大小写。

**示例**

| 输入 1 | 输入 2 | 结果 |
| :--- | :--- | :--- |
| "aBCD" | "aBC" | true |
| "aBCDeF" | "eFaB" | true ("aBCDeF" < x 2 ⇒ "CDeFaB" 包含 "eFaB") |
| "BCDe" | "eC" | False |
| "Challenge" | "geCh" | true |

## 4.2.9 练习 9：格式良好的括号 (★★✩✩✩)

编写函数 `check_braces(text)`，检查作为字符串传递的圆括号序列是否包含匹配的（正确嵌套的）括号对。

**示例**

| 输入 | 结果 | 注释 |
| :--- | :--- | :--- |
| "(( ))" | true | |
| "( )( )" | true | |
| "(( ))**)**" | False | 尽管左右括号数量相同，但嵌套不正确 |
| "**(**(( ))" | False | |
| "((( )" | False | 没有合适的括号 |

## 4.2.10 练习 10：变位词 (★★✩✩✩)

术语 ***变位词*** 用于描述两个包含相同字母且频率相同的字符串。这里，大小写不应有区别。编写函数 `is_anagram(str1, str2)`。

**示例**

| 输入 1 | 输入 2 | 结果 |
| :--- | :--- | :--- |
| "Otto" | "toto" | true |
| "Mary" | "army" | true |
| "ananas" | "Bananas" | False |

## 4.2.11 练习 11：摩尔斯电码 (★★✩✩✩)

编写函数 `to_morse_code(text)`，能够将给定的文本翻译成摩尔斯电码字符。它们由每个字母一到四个短音和长音组成，用点 (`.`) 或短横 (`-`) 表示。为了更容易区分，建议在每个音之间放置一个空格，在每个字母的音序之间放置三个空格。否则，S (`...`) 和 EEE (`...`) 将无法区分。

为简单起见，将范围限制在字母 E, O, S, T, W，并使用以下编码：

| 字母 | 摩尔斯电码 |
| :--- | :--- |
| e | . |
| O | - - - |
| S | . . . |
| t | - |
| W | . - - |

**示例**

| 输入 | 结果 |
| :--- | :--- |
| SOS | . . . - - - . . . |
| tWeet | - . - - . . - |
| WeSt | . - - . . . . - |

**附加题** 尝试找出字母表中所有字母对应的摩尔斯电码，以便转换你的名字。你可以在 [https://en.wikipedia.org/wiki/Morse_code](https://en.wikipedia.org/wiki/Morse_code) 找到必要的提示。

## 4.2.12 练习 12：模式检查器 (★★★✩✩)

编写函数 `matches_pattern(pattern, text)`，检查一个以空格分隔的字符串（第二个参数）是否符合以单个字符形式传递的模式（第一个参数）的结构。

**示例**

| 输入模式 | 输入文本 | 结果 |
| :--- | :--- | :--- |
| "xyyx" | "tim mike tim" | true |
| "xyyx" | "tim mike tom tim" | False |
| "xyxx" | "tim mike tim" | False |
| "xxxx" | "tim tim" | true |

## 4.2.13 练习 13：网球比分 (★★★✩✩)

编写函数 `tennis_score(score, player1_name, player2_name)`，根据两个球员 PL1 和 PL2 的文本比分，以熟悉的风格进行播报，例如 Fifteen Love、Deuce 或 Advantage Player X。比分以 `<PL1 points>:<PL2 points>` 的格式给出。

以下计数规则适用于网球比赛中的一局：

• 当一名球员达到四分或更多分并且领先至少两分时，该局获胜（Game <PlayerX>）。

• 零到三分分别称为 Love、Fifteen、Thirty 和 Forty。

• 如果至少三分且平局，则称为 Deuce。

• 如果至少三分且分差为一分，则对于多得一分的球员称为 Advantage <PlayerX>。

**示例**

| 输入 | 比分 |
| :--- | :--- |
| "1:0", "Micha", "tim" | "Fifteen Love" |
| "2:2", "Micha", "tim" | "thirty thirty" |
| "2:3", "Micha", "tim" | "thirty Forty" |
| "3:3", "Micha", "tim" | "Deuce" |
| "4:3", "Micha", "tim" | "advantage Micha" |
| "4:4", "Micha", "tim" | "Deuce" |
| "5:4", "Micha", "tim" | "advantage Micha" |
| "6:4", "Micha", "tim" | "game Micha" |

## 4.2.14 练习 14：版本号 (★★✩✩✩)

编写函数 `compare_versions(version1, version2)`，比较格式为 *MAJOR*.*MINOR*.*PATCH* 的版本号。其中 *PATCH* 的指定是可选的。特别是，返回值应以字符 `<`、`=` 和 `>` 的形式表示。

**示例**

| 版本 1 | 版本 2 | 结果 |
| :--- | :--- | :--- |
| 1.11.17 | 2.3.5 | < |
| 2.1 | 2.1.3 | < |
| 2.3.5 | 2.4 | < |
| 3.1 | 2.4 | > |
| 3.3 | 3.2.9 | > |
| 7.2.71 | 7.2.71 | = |

## 4.2.15 练习 15：转换 `str_to_number` (★★✩✩✩)

将一个字符串转换为整数。为此，请自行编写函数 `str_to_number(text)`。

**注意** 可以使用 `int(value)` 轻松实现转换。但请不要显式使用它，而是自行实现整个转换。

**示例**

| 输入 | 结果 |
| :--- | :--- |
| "+123" | 123 |
| "-123" | -123 |
| "7271" | 7271 |
| "aBC" | ValueError |
| "0123" | 83 (附加题) |
| "-0123" | -83 (附加题) |
| "0128" | ValueError (附加题) |

**附加题** 启用对八进制数的解析。

## 4.2.16 练习 16：打印塔 (★★★✩✩)

编写函数 `print_tower(n)`，用 ASCII 图形表示一个由 *n* 个切片堆叠而成的塔，用字符 `#` 表示。同时，绘制一条底部边界线。

**示例**

一个高度为三的塔应该看起来像这样：

```
  #
 ###
#####
```