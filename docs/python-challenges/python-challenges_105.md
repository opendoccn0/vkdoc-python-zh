# **递归下降**

**return** count_substrings_v2(remaining, value_to_find) + count

第 3 章 递归

**优化算法** 在原始算法中，调用 `text[len(value_to_find):]` 和 `text[1:]` 会不断生成新的字符串。对于较短的输入值，这影响不大。但对于非常长的文本，这可能是不利的。

那么，优化方案可能是什么样的呢？你仍然从左到右遍历输入。但与其缩短输入，不如使用一个位置指针 `left` 更为可行。这导致了以下调整：

1.  由于文本不会变短，现在必须从原始长度中减去 `left` 的值。
2.  你使用 `startswith()` 来比较是否匹配。方便的是，有一个变体允许提供偏移量。
3.  如果匹配，则必须将位置指针移动搜索模式中的字符数，否则移动一个位置。

这产生了以下实现：

**def** count_substrings_optimized(text, value_to_find):
    **return** count_substrings_helper(text, value_to_find, 0)

**def** count_substrings_helper(text, value_to_find, left):
    **if** len(text) - left < len(value_to_find):
        **return** 0
    count = 1 **if** text.startswith(value_to_find, left) **else** 0
    **if** text.startswith(value_to_find, left):
        left += len(value_to_find)
    **else**:
        left += 1
    **return** count_substrings_helper(text, value_to_find, left) + count

**Python 快捷方式** 方便的是，这个功能已经内置于 Python 中。因此，调用内置的字符串 `count()` 功能会简单得多。然而，这里的重点是查看变体，并了解如何避免过多的临时字符串。

第 3 章 递归

在实践中，请使用如下调用，这里以本任务示例中的输入为例：

**print**("xhixhix".count("x"))
**print**("xhixhix".count("hi"))
**print**("mic".count("mic"))
**print**("haha".count("ho"))
**print**("xxxxyz".count("xx"))

**验证**

以下输入显示了三种变体的正确操作。你会在第一个和最后一个测试用例中找到相同的条目。因此，你已经将其外包到一个函数中以避免重复。

**def** create_inputs_and_expected():
    **return** [("xhixhix", "x", 3), ("xhixhix", "hi", 2), ("mic", "mic", 1), ("haha", "ho", 0), ("xxxxyz", "xx", 2), ("xxxx", "xx", 2), ("xx-xxx-xxxx-xxxxx-xxxxxx", "xx", 9),
            ("xx-xxx-xxxx-xxxxx-xxxxxx", "xxx", 5)]

@pytest.mark.parametrize("input, search_for, expected",
                         create_inputs_and_expected())
**def** test_count_substrings(input, search_for, expected):
    **assert** count_substrings(input, search_for) == expected

@pytest.mark.parametrize("input, search_for, expected",
                         [("xhixhix", "x", 3), ("xhixhix", "hi", 2), ("mic", "mic", 1), ("haha", "ho", 0), ("xxxxyz", "xx", 3), ("xxxx", "xx", 3), ("xx-xxx-xxxx-xxxxx-xxxxxx", "xx", 15),
                          ("xx-xxx-xxxx-xxxxx-xxxxxx", "xxx", 10)])
**def** test_count_substrings_v2(input, search_for, expected):
    **assert** count_substrings_v2(input, search_for) == expected

@pytest.mark.parametrize("input, search_for, expected",
                         create_inputs_and_expected())
**def** test_count_substrings_optimized(input, search_for, expected):
    **assert** count_substrings_optimized(input, search_for) == expected

第 3 章 递归

**3.3.13 解决方案 13：标尺（★★✩✩✩）**

在引言中，我展示了如何使用递归绘制一个简单的标尺形状以及一个风格化的雪花（见图 3-3）。在这个练习中，你要模仿一种英式标尺。这涉及将一英寸的区域划分为 1/2、1/4 和 1/8。在此过程中，刻度的长度每次减少 1。

**示例**

输出应该类似于下面这样：

---- 0
-
--
-
-
--
-
---- 1
-
--
-
-
--
-
---- 2

**算法** 完整英寸标记的绘制在一个循环中完成。中间线在函数 `draw_interval()` 中生成。这反过来利用了线条分布的递归性质。在每个稍长的中心线周围绘制一条较短的线。只要线长大于或等于 1，就重复此过程。

第 3 章 递归

**def** draw_ruler(major_tick_count, max_length):
    draw_line(max_length, "0")
    **for** i **in** range(1, major_tick_count + 1):
        draw_interval(max_length - 1)
        draw_line(max_length, i)

最后，你需要两个辅助函数来绘制指定长度的间隔和线条，包括一个可选的标记（用于完整的英寸数字）：
**def** draw_interval(center_length):
    **if** center_length > 0:
        draw_interval(center_length - 1)
        draw_line(center_length, "")
        draw_interval(center_length - 1)

**def** draw_line(count, label):
    **print**(("-" * count) + " " + str(label))

**验证**

为了测试，你按如下方式调用 `draw_ruler()` 函数：

>>> draw_ruler(3, 4)
---- 0
-
--
-
-
--
-
---- 1
-
--
-
第 3 章 递归
--
-
---- 2
-
--
-
-
--
-
---- 3

**3.4 总结：你学到了什么**

这个入门章节为很好地理解递归奠定了基础。这些练习扩展了你关于如何使用递归解决问题的知识。这对于能够在后续章节中高效且基于坚实基础实现递归解决方案至关重要。

现在让我们继续讨论字符序列，也称为字符串。很少有程序能离开它们——是时候深入了解了。

**第 4 章**

**字符串**

字符串模拟字符序列，并拥有类型 `str`，它提供了多种函数。在本章中，你将通过各种练习了解这个主题。

**4.1 引言**

字符串由单个字符组成，并且像列表一样，是序列数据类型（见 5.1.1 节），这就是为什么许多操作可以类似地执行，例如切片。与其他语言不同，Python 没有用于单个字符的数据类型，因此它们简单地表示为长度为 1 的字符串。

字符串可以作为字符序列用双引号或单引号创建，如下两行所示：

str1 = "DOUBLE QUOTED STRING"
str2 = 'SINGLE QUOTED STRING'

**4.1.1 实际相关的函数**

对于字符串，我将介绍实践中最有用的常见函数。假设变量 `str` 是一个字符串。那么你可以调用以下函数：

• **len(str)** 获取字符串的长度。这是一个通用的 Python 函数，用于查询序列数据类型（如列表或元组等）的长度，但也适用于字符串。
• **str[index]** 提供基于索引对单个字母的访问。

© Michael Inden 2022
M. Inden, *Python Challenges*, [`doi.org/10.1007/978-1-4842-7398-2_4`](https://doi.org/10.1007/978-1-4842-7398-2_4)

第 4 章 字符串

• **str[start:end]/str[start:end:step]** 提取位置 `start` 和 `end - 1` 之间的字符。作为一个特殊功能，可以指定步长。有趣的是，甚至可以省略范围说明，并且使用 `[::-1]` 仅使用负步长，从而生成一个包含原始字符串反向字母顺序的新字符串。
• **str[:end]** 提取开头和位置 `end - 1` 之间的字符。
• **str[start:]** 提取位置 `start` 和字符串末尾之间的字符。
• **str.lower()/str.upper()** 创建一个由小写或大写字母组成的新字符串。数字和标点符号不会被转换。
• **str.strip()** 移除文本开头和结尾的空白，并将其作为新字符串返回。作为一个特殊功能，你可以传递一个字符，该字符将被移除而不是空白。
• **str.isalpha()**/**str.isdigit()/...** 检查字符串的所有字符是否为字母、数字等。
• **str.startswith(other)/str.endswith(other)** 检查字符串是否以给定的字符串开头或结尾。
• **str.find(other)/str.rfind(other)** 搜索提供的字符串并返回第一次出现的索引，如果不存在则返回 -1。函数 `rfind()` 从末尾开始搜索。作为一个特殊功能，在这两种情况下都可以指定索引范围。
• **str.index(other, start, end)**/**str.rindex(other, start, end)** 返回 `other` 第一次或最后一次出现的索引。与 `find()` 不同，如果索引不存在，则会抛出异常。
• **str.count(text)** 计算 `text` 在字符串中出现的次数。
• **str.replace(old, new)** 创建一个新字符串，其中所有出现的 `old` 都被替换为 `new`。

第 4 章 字符串

• **str.split(delim)** 返回一个子字符串列表，这些子字符串来自分割原始字符串。分隔符*不是*正则表达式 1. W。如果不指定分隔符，则文本会根据空白进行分割。
• **str.join(list)** 执行与 `split()` 相反的操作。具体来说，作为列表传递的元素以字符串作为分隔符连接起来。
• **str.capitalize()/str.title()** 将第一个字符转换为大写。使用 `title()` 时，在字符串内部，每个新单词的开头也会被转换为大写。

**4.1.2 转换和提取示例**

让我们初步了解一下对字符串的简单操作，例如转换为小写或大写以及分割：

name = "Carl Heinz Miller"
**print**(name.lower())
**print**(name.upper())
**print**(name.split())

time = '20:26:45'
hrs, mins, secs = time.split(':')
**print**(hrs, mins, secs)

这将产生以下输出：

carl heinz miller
CARL HEINZ MILLER
['Carl', 'Heinz', 'Miller']
20 26 45

此外，你可以使用 `*` 重复文本，并使用 `strip()` 从边缘移除文本组件（通常是空白）。如你所见，你甚至可以传入字符。

**print**("-repeater-" * 3)

1 [`en.wikipedia.org/wiki/Regular_expression`](https://en.wikipedia.org/wiki/Regular_expression)

第 4 章 字符串

with_whitespace = " --CONTENT-- "
stripped1 = with_whitespace.strip()
stripped2 = stripped1.strip("-")
**print**("strip1:", stripped1, "length:", len(stripped1))
**print**("strip2:", stripped2, "length:", len(stripped2))

这将产生以下输出：

-repeater--repeater-repeater-
strip1: --CONTENT-- length: 11
strip2: CONTENT length: 7

**4.1.3 相等性**

现在让我们看看两个字符串的定义以及如何比较它们，特别是 `==`（内容相等）和 `is`（引用相等）的效果：

str1 = 'String with same contents but different quotes'
str2 = "String with same contents but different quotes"
str3 = "String with same contents but XXX quotes".replace("XXX",
                                                           "different")

**print**("str1:", str1)
**print**("str2:", str2)
**print**("str3:", str3)

**if** str1 == str2:
    **print**("same content")
**if** str1 **is** str2:
    **print**("same reference str1 / str2")
**if** str1 == str3:
    **print**("same content")
**if** str1 **is** str3:
    **print**("same reference str1 / str3")

你会得到以下输出：

str1: String with same contents but different quotes
str2: String with same contents but different quotes

第 4 章 字符串

str3: String with same contents but different quotes
same content
same reference str1 / str2
same content

引用 `str1` 和 `str2` 的输出相同，这可能一开始令人惊讶。这是为什么呢？作为一种优化，Python 有时会将相同的对象分组在一起。然而，这种行为并不能保证。最晚当对字符串执行操作时，比如上面的 `replace()`，引用就不再相同，但内容在这种情况下当然是相同的。

**4.1.4 切片——访问单个字符和子字符串**

在下面的代码中，你使用强大的切片操作来访问单个字符、整个组件，甚至是不连续的范围。之后，你计算出现次数并模拟搜索和重新搜索。最后，你替换一个文本组件。

strange_message= "a message containing only a message"
mid_chars = strange_message[10:20]
last_seven_chars = strange_message[-7:]
**print**("mid_chars:", mid_chars, " / last_seven_chars:", last_seven_chars)
first_char = strange_message[0]
**print**(first_char, "count:", strange_message.count(first_char))
**print**(last_seven_chars, "count:", strange_message.count(last_seven_chars))



