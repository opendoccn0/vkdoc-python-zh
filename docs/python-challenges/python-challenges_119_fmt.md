# 处理 3.1 和 3.1.7 这类开头相同的情况

```python
if compare_result == "=":
    return compare(len(v1_numbers), len(v2_numbers))
return compare_result
```

## 第 4 章 字符串

```python
def compare(val1, val2):
    if val1 < val2:
        return "<"
    if val1 > val2:
        return ">"
    return "="
```

### 验证

使用以下输入进行参数化测试，测试版本号的比较功能：

```python
@pytest.mark.parametrize("version1, version2, expected",
[("1.11.17", "2.3.5", "<"),
 ("2.3.5", "2.4", "<"),
 ("2.1", "2.1.3", "<"),
 ("3.1", "2.4", ">"),
 ("3.3", "3.2.9", ">"),
 ("7.2.71", "7.2.71", "=")])
def test_compare_versions(version1, version2, expected):
    assert compare_versions(version1, version2) == expected
```

### 提示：处理尾随零

任务中没有指定一个特殊情况，即处理版本号中额外的零，例如 `3.1` 和 `3.1.0` 或 `3` 和 `3.0.0`。你可以在随附的源代码中找到处理这些特殊情况的扩展。

## 4.3.15 解决方案 15：转换 `str_to_number`（★★✩✩✩）

将一个字符串转换为整数。为此，请自行编写函数 `str_to_number(text)`。

### 第 4 章 字符串

**注意** 使用 `int(value)` 可以轻松实现转换。但请不要显式使用它，而是自行实现整个转换过程。

### 示例

| 输入 | 结果 |
| :--- | :--- |
| `"+123"` | |
| `"-123"` | |
| `"7271"` | |
| `"aBC"` | `ValueError` |
| `"0123"` | `83`（针对附加任务） |
| `"-0123"` | `-83`（针对附加任务） |
| `"0128"` | `ValueError`（针对附加任务） |

### 算法

让我们先不深究所有细节，采用暴力方法。因此，第一步是检查第一个字符是否为 `+/-`，并相应地设置标志 `is_negative`。同时检查第一个字符是否为符号（`+` 或 `-`），以便在必要时从后一个位置开始处理数字。然后遍历所有字符并将其转换为数字。每次将之前的值乘以 `10`，最后得到相应的数值。

```python
def str_to_number_first_try(text):
    is_negative = text[0] == "-"
    value = 0
    startpos = 1 if starts_with_sign(text) else 0
    for pos in range(startpos, len(text)):
        digit_value = ord(text[pos]) - 48
        value = value * 10 + digit_value
    return -value if is_negative else value

def starts_with_sign(text):
    return text[0] in ["-", "+"]
```

### 第 4 章 字符串

**修正后的算法** 即使没有进行更深入的分析，也很明显上述变体在字母与数字混合时无法正常工作。在这种情况下，当使用 `isdigit()` 检查失败时，抛出 `ValueError` 是合理的：

```python
def str_to_number(text):
    is_negative = text[0] == "-"
    value = 0
    startpos = 1 if starts_with_sign(text) else 0
    for pos in range(startpos, len(text)):
        if not text[pos].isdigit():
            raise ValueError(text + " contains not only digits")
        digit_value = ord(text[pos]) - 48
        value = value * 10 + digit_value
    return -value if is_negative else value
```

### 提示：变体

一种变体是在找到第一个非数字字符时中止处理，例如在 `perl` 中实现的那样。那么数字字符串 `"123ab4567"` 将变成 `123`。

### 验证

为了测试功能，使用三个数字：一个带正号，一个带负号，一个不带符号。正号在转换过程中应被忽略。单独检查输入包含字母而非数字时的反应，并预期会抛出 `ValueError`。

```python
@pytest.mark.parametrize("input, expected",
[("+123", 123), ("-123", -123),
 ("123", 123), ("7271", 7271)])
def test_str_to_number(input, expected):
    assert str_to_number(input) == expected

def test_str_to_number_invalid_input():
    with pytest.raises(ValueError):
        str_to_number("ABC")
```

### 第 4 章 字符串

**附加任务：启用八进制数的解析**

八进制数在 Python 中通过前缀 `0` 或（自 Python 3.8 起）`0o` 来标识，顾名思义，其基数为 `8` 而非 `10`。要支持八进制数，首先必须判断是否存在此前缀。如果存在，则数位位置的权重因子必须改为 `8`。最后，在基数为 `8` 的情况下，数字 `8` 和 `9` 不再允许出现。因此，你需要在处理数值的循环中添加另一项检查。总而言之，由于这些特殊处理，源代码会显得有些臃肿。

复杂度尚在可控范围内，尤其是因为你在此处使用了具有描述性名称的、针对问题定制的辅助函数。

```python
def str_to_number_bonus(text):
    is_negative = text[0] == "-"
    is_octal = text[0:2] == '0o' or \
               (starts_with_sign(text) and text[1:3] == "0o")
    value = 0
    factor = 8 if is_octal else 10
    startpos = calc_start_pos(text, is_octal)
    for pos in range(startpos, len(text)):
        if not text[pos].isdigit():
            raise ValueError(text + " contains not only digits")
        digit_value = ord(text[pos]) - 48
        if is_octal and digit_value >= 8:
            raise ValueError(text + " found digit >= 8")
        value = value * factor + digit_value
    return -value if is_negative else value

def calc_start_pos(text, is_octal):
    pos = 0
    if is_octal:
        pos = 3 if starts_with_sign(text) else 2
    elif starts_with_sign(text):
        pos = 1
    return pos
```

### 第 4 章 字符串

### 验证

要测试功能，请使用三个数字：一个带正号，一个带负号，一个不带符号。正号在转换过程中应被忽略。此外，检查一个正八进制数和一个负八进制数。在单独的测试中，确保八进制数中不得出现大于或等于 `8` 的数字。

```python
@pytest.mark.parametrize("input, expected",
[("+123", 123), ("-123", -123),
 ("123", 123), ("7271", 7271),
 ("+0o77", 63), ("-0o77", -63),
 ("0o77", 63), ("+0o123", 83),
 ("-0o123", -83), ("0o123", 83)])
def test_str_to_number_bonus(input, expected):
```


`assert` `str_to_number_bonus(input) == expected`

`def` `test_str_to_number_bonus_invalid_input()`:

`with` `pytest.raises(ValueError)` `as` `excinfo`:

`str_to_number_bonus("0o128")`

`assert` `str(excinfo.value).find("found digit >= 8") != -1`

### 4.3.16 解法 16：打印塔（★★★✩✩）

编写函数 `print_tower(n)`，该函数将 *n* 片堆叠在一起的切片以 ASCII 图形表示，用字符 `#` 象征。同时，绘制一条底部边界线。

**示例**

高度为三的塔应如下所示：

```
   |
  #|#
 ##|##
###|###
```

第 4 章 字符串

**算法** 你可以将绘制过程分为三步：绘制顶部横条、绘制切片、然后绘制底部边界。因此，该算法可以通过三个函数调用来描述：

```python
def print_tower(height):
    draw_top(height)
    draw_slices(height)
    draw_bottom(height)
```

你将在几个辅助函数中实现该塔各个组件的绘制，正如上文所示：

```python
def draw_top(height):
    print(" " * (height + 1) + "|")

def draw_bottom(height):
    print("-" * ((height + 1) * 2 + 1))
```

由于切片大小不同，并且需要计算左右两侧的空白区域，绘制塔的切片部分稍微复杂一些：

```python
def draw_slices(height):
    for i in range(height - 1, -1, -1):
        value = height - i
        padding = i + 1
        print(" " * padding + "#" * value + "|" + "#" * value)
```

显而易见，问题是如何被分解成越来越小的子问题的。每个函数因此变得简短，并且通常也易于测试（如果不涉及控制台输出，而是通过返回值进行计算的话）。

**使用递归的算法** 有趣的是，塔的各个切片的绘制也可以递归地表示如下：

```python
def draw_slices_rec(slice, height):
    if slice > 1:
        draw_slices_rec(slice - 1, height)
    print(" " * (height - slice + 1) + "#" * slice + "|" + "#" * slice)
```

然后，调用方式必须稍作修改：

第四章 字符串

```python
def print_tower_rec(height):
    draw_top(height)
    draw_slices_rec(height, height)
    draw_bottom(height)
```

**验证**

要检查功能，请再次使用 Python 命令行解释器——

此处打印一个高度为四的塔：

```python
>>> print_tower(4)
    |
   #|#
  ##|##
 ###|###
####|####
```

### 4.3.17 解法 17：填充框架（★★✩✩✩）

编写函数 `print_box(width, height, fillchar)`，该函数绘制一个指定大小的矩形作为 ASCII 图形，并用传入的填充字符填充它。

**示例**

下面你会看到两个填充方式不同的矩形：

```
+-----+ +-------+
|*****| |$$$$$$$|
|*****| |$$$$$$$|
|*****| |$$$$$$$|
+-----+ |$$$$$$$|
        |$$$$$$$|
        +-------+
```

**算法** 要绘制填充框架，你需要遍历所有行以及 x 方向上的所有位置。在本练习中，主要关注点是正确解决角部和边缘处索引位置的特殊处理。此外，使用 `print()` 时，关键是要将结束字符设置为空，以避免通常的换行。

第四章 字符串

```python
def print_box(width, height, fillchar):
    for y in range(height):
        for x in range(width):
            if x == 0 and (y == 0 or y == height - 1):
                print("+", end="")
            elif x == width - 1 and (y == 0 or y == height - 1):
                print("+", end="")
            elif y == 0 or y == height - 1:
                print("-", end="")
            elif x == 0 or x == width - 1:
                print("|", end="")
            else:
                print(fillchar, end="")
        print()
```

**验证**

要检查功能，请再次使用 Python 命令行解释器：

```python
>>> print_box(9, 7, "$")
+-------+
|$$$$$$$|
|$$$$$$$|
|$$$$$$$|
|$$$$$$$|
|$$$$$$$|
+-------+
```

### 4.3.18 解法 18：猜元音（★★✩✩✩）

编写函数 `translate_vowel(text, replacement)`，该函数将给定文本中的所有元音替换为一个字符或字符串。例如，这可以用于一个小型猜谜游戏，或者仅基于辅音来确定单词的相似性。

第四章 字符串

**输入**

**替换结果**

“guide”

“?”

“g??d?”

“lawnmower” “-”

“l-wnm-w-r”

“quiz”

“_”

“q__z”

“lawnmower” “”

“lwnmwr”

**算法** 要转换给定的文本，你需要从头到尾逐字符遍历它。你将结果收集到一个新字符串中。如果找到元音，则插入给定的替换字符串，否则插入辅音（更准确地说，是原始字符，也可能是数字或标点符号）。

```python
def translate_vowel(text, replacement):
    translated = ""
    for letter in text:
        if is_vowel(letter):
            translated += replacement
        else:
            translated += letter
    return translated

def is_vowel(letter):
    return letter in "AÄEIOÖUüaäeioöuü"
```

**Python 快捷方式** 有趣的是，Python 中的字符串提供了方法 `maketrans()` 来创建映射字典，以及函数 `translate()` 来根据传入的映射进行转换。接下来，你可以按如下方式实现转换：

```python
def translate_vowel_shorter(text, replacement):
    vowels = "AÄEIOÖUüaäeioöuü"
    trans_dict = text.maketrans(vowels, replacement * len(vowels))
    return text.translate(trans_dict)
```

第四章 字符串

**验证**

要检查功能，请使用 Python 命令行解释器：

```python
>>> print(translate_vowel("guide", "?"))
... print(translate_vowel("guide", "-"))
... print(translate_vowel("table tennis", "_"))
... print(translate_vowel("quiz", "_"))
... print(translate_vowel("lawnmower", ""))
g??d?
g--dt_
bl_ t_nn_s
q__z
lwnmwr
```

所选算法甚至能够转换整个句子：

```python
>>> print(translate_vowel("the guide recommends Java", "-"))
th- g--d- r-c-mm-nds J-v-
>>>
>> print(translate_vowel("fit through the Python challenge", "-"))
f-t thr--gh th- Pyth-n ch-ll-ng-
```

### 4.4 总结：你学到了什么


字符串几乎是每个程序不可或缺的一部分。通过解决回文检查、字符串反转等简单任务，你已经打下了扎实的基础。而借助合适的辅助数据结构（如集合或字典），其他任务也能得到显著简化。它们在检查括号是否匹配、将单词转换为摩尔斯电码等任务中都能派上用场。我希望你感受到，随着你在不同领域（尤其是数据结构方面）基础知识的积累，解决问题正变得越来越容易。

正因如此，你将在下一章更深入地探讨这一主题，届时将更详细地介绍列表、集合和字典。

# 第 5 章 基本数据结构：列表、集合与字典

在 Python 中，列表、集合和键值映射（字典）作为*容器类*直接内置于语言中。它们管理着其他类（也可能包含不同数据类型）的对象。

## 5.1 引言

接下来，我将首先介绍序列数据类型及其操作。

之后，你将简要了解列表、集合和字典。

### 5.1.1 序列数据类型

在 Python 中，序列数据类型是各种数据容器（如列表、元组和字符串）的基础。其名称源于这些数据容器组合了元素的序列。这意味着元素具有确定的顺序，并且可以通过索引进行访问。其中定义了以下操作：

• `in`：`elem in values` 检查元素是否在序列中。

• `not in`：`elem not in values` 检查元素是否*不在*序列中。

• `+/+=`：`values1 + values2` 和 `values1 += values2` 将序列 `values2` 追加到另一个序列，并返回一个新序列。

• `*`：将序列重复 n 次。

• `[index]`：`values[index]` 进行索引访问，并返回 `values` 中的第 i 个元素。特别地，可以使用 `[-1]` 访问最后一个元素。

• `[start:end]`：`values[start:end]` 执行切片操作，并返回 `values` 中从位置 `start` 到（但不包括）`end` 的元素，作为一个新序列。有两种有趣的变体。一方面，`[:]`（即不指定范围）返回整个序列的副本。另一方面，`[start:]` 和 `[:end]` 分别返回从 `start` 开始到末尾的部分，或从开头到（但不包括）索引 `end` 的部分。

• `[start:end:step]`：`values[start:end:step]` 执行切片操作，并返回 `values` 中从位置 `start` 到（但不包括）`end`、步长为 `step` 的元素，作为一个新序列。有一种有趣的变体 `[::-1]`，不指定范围且步长为负数，它会创建一个与原序列顺序相反的新序列。

• `len()`：`len(values)` 返回大小（即数据容器中元素的数量）。

• `min()/max()`：调用 `min(values)` 或 `max(values)` 分别获取 `values` 中最小或最大的元素。

• `sum()`：`sum(values)` 对 `values` 中的值求和。

#### 示例

让我们看一个这些操作的示例，因为理解它们对于在 Python 中解决问题和日常编程至关重要。首先，定义一些列表，然后对其执行索引访问和切片操作：

```python
names1 = ["Micha", "Tim", "Tom", "Willi"]
names2 = ["Marcello", "Karthi", "Michael"]
names = names1 + names2

print(names)
print(names[-1])
print(names[::-1])
print(names[::2])
print("len: %d, min: %s, max: %s" % (len(names), min(names), max(names)))
```

这将产生以下输出：

```
['Micha', 'Tim', 'Tom', 'Willi', 'Marcello', 'Karthi', 'Michael']
Michael
['Michael', 'Karthi', 'Marcello', 'Willi', 'Tom', 'Tim', 'Micha']
['Micha', 'Tom', 'Marcello', 'Michael']
len: 7, min: Karthi, max: Willi
```

#### 自定义实现 `rindex()`

一个实用的功能，即从末尾开始搜索的 `rindex()`，可惜只能在字符串中找到，而顺序容器中却没有。不过，你可以通过反转顺序容器并获取其位置，轻松地将其实现为函数或 lambda，如下所示：

```python
def rindex(values, item):
    reversed_values = values[::-1]
    return len(values) - reversed_values.index(item) - 1

last_index_of = lambda values, item: len(values) - values[::-1].index(item) - 1
```

### 5.1.2 列表

列表是按位置排序的元素序列。允许重复元素。列表提供高性能的索引访问。由于列表是一种顺序数据类型，它拥有前面描述的所有序列运算符。此外，还可以对列表执行以下基于索引（从 0 开始）的访问和操作：

• `pop(i)` 返回列表的第 i 个元素并将其从列表中移除。默认情况下（即不指定索引时），返回第一个元素。

• `list[i] = element` 将位置 i 处的元素替换为传入的元素。

• `append(element)` 将元素追加到列表末尾。

• `insert(i, element)` 在列表的索引 i 处插入元素。

• `extend(other_list)` 将 `other_list` 中的元素追加到列表末尾。

• `count(value)` 统计值 `value` 在列表中出现的次数。

• `index(value)` 返回值 `value` 在列表中首次出现的索引。

• `remove(value)` 从列表中移除值为 `value` 的元素。如果存在多个具有该值的元素，则仅删除第一个。如果不存在该值，则会引发 `ValueError`。

• `reverse()` 反转列表中元素的顺序。

• `sort()` 对列表进行升序排序。使用 `sort(reverse=True)` 可实现降序排序。

#### 示例

让我们来看一个这些操作的示例。首先，定义两个列表，然后添加元素。同时，移除一个元素并添加多个元素。

```python
numbers = [1, 2, 3, 4]
names = ["Peter", "Tim", "Mike", "Tom", "Mike"]
names.append("Tom")
names.insert(1, "Carsten")
names.remove("Tom")
print(names)
names.extend(numbers)
names.reverse()
print(names)
print("pop:", names.pop())
print("Tom idx:", names.index("Tom"))
print("Mike count:", names.count("Mike"))
```

这将产生以下输出：

```
['Peter', 'Carsten', 'Tim', 'Mike', 'Mike', 'Tom']
[4, 3, 2, 1, 'Tom', 'Mike', 'Mike', 'Tim', 'Carsten', 'Peter']
pop: Peter
Tom idx: 4
Mike count: 2
```

#### 列表推导式

Python 提供了*推导式*作为创建新数据结构的优雅方式。

列表推导式是一种表达式，它基于一个值序列和一个计算规则生成一个新的结果列表：

```python
>>> even = [n **for** n **in** range(10) **if** n % 2 == 0]
>>> even
[0, 2, 4, 6, 8]
```

也可以指定更复杂的表达式，例如创建元组：

```python
>>> [(x, y) **for** x **in** range(3) **for** y **in** range(5)]
[(0, 0), (0, 1), (0, 2), (0, 3), (0, 4), (1, 0), (1, 1), (1, 2), (1, 3),
(1, 4), (2, 0), (2, 1), (2, 2), (2, 3), (2, 4)]
```

>>> [(x, y, z) **for** x **in** range(3) **for** y **in** range(3) **for** z **in** range(3)]

[(0, 0, 0), (0, 0, 1), (0, 0, 2), (0, 1, 0), (0, 1, 1), (0, 1, 2), (0, 2, 0), (0, 2, 1), (0, 2, 2), (1, 0, 0), (1, 0, 1), (1, 0, 2), (1, 1, 0), (1, 1, 1), (1, 1, 2), (1, 2, 0), (1, 2, 1), (1, 2, 2), (2, 0, 0), (2, 0, 1), (2, 0, 2), (2, 1, 0), (2, 1, 1), (2, 1, 2), (2, 2, 0), (2, 2, 1), (2, 2, 2)]

此外，你在最初的示例中看到了条件的指定。通常，你应该避免复杂性过大。这有助于确保可理解性和可维护性。

无论如何，推导式是 Python 一个引人注目且有用的特性，你无疑应该掌握它。

## 第 5 章 基本数据结构：列表、集合和字典

### 变体：集合与字典推导式

集合和字典也存在类似的可能性。下面有两个示例，一个用于确定 10 以内的所有奇数，另一个用于将偶数映射到其平方：

```python
>>> {i **for** i **in** range(10) **if** i % 2 != 0}

{1, 3, 5, 7, 9}

>>> {n: n ** 2 **for** n **in** range(10) **if** n % 2 == 0}

{0: 0, 2: 4, 4: 16, 6: 36, 8: 64}
```

### 示例：自定义实现 `remove_all()`

从集合中移除所有匹配某个值的元素是一个不幸没有内置的功能。下面展示了解决此问题的不同变体。

**原地变体** 首先，从原地变体开始，这意味着原始列表会被修改，因此不返回任何内容。因此，你反复调用 `remove()`，直到在找不到要删除的值时引发 `ValueError`。