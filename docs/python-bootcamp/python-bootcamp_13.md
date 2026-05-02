# 6. 高级数据类型

列表、元组和字典是三种高级数据类型。在使用它们的过程中，编程中的一些基本概念会变得非常清晰。这就是本章重点介绍它们的原因。

## 列表

我相信，除了字符串、整数、浮点数和布尔值之外，你在程序中会最常使用列表。在上一章中，我快速介绍了列表。在那里，你学会了如何通过方括号内用逗号分隔值来定义列表，如下所示：`list_name=[value1,value2,value3,..]`。这种结构可以帮助你将多个值存储在一个变量中。你还了解到列表元素可以是任何类型。接下来，让我向你展示列表的其他一些常见用法。



### 玩转列表

让我们来看以下代码片段，其目标和辅助说明已在注释中提及。

**代码：**

```
# 我想显示一个列表的内容
numbers = [1,2.5,3,5.7,9.1]
print(f"列表的内容是：{numbers}")
```

**输出：**

```
列表的内容是：[1, 2.5, 3, 5.7, 9.1]
```

**补充说明：**

你可以看到列表可以包含不同的数据类型。

**代码：**

```
# 使用索引打印列表元素。索引从最左侧的 0 开始。（用法与字符串类似。）
names = ["John", "Sam", "Kate"]
print(names[0])
print(names[1])
print(names[2])
# 错误：列表索引超出范围
# print(names[3])
```

**输出：**

```
John
Sam
Kate
```

**解释：**

请注意，`print(name[3])` 这一行被注释掉了。`names` 中当前在索引位置 3 处没有元素。因此，如果你现在尝试使用 `names[3]`，将会收到一个错误。此错误类似于以下内容：

```
Traceback (most recent call last):
File "E:\MyPrograms\PythonBootcamp\chapter6\lists_usage.py", line 13, in 
print(names[3])
~~~~~^^^
IndexError: list index out of range
```

我在同一个文件中放置了几个代码段。因此，在前一个代码段中，第 13 行指示了我文件中的错误位置，在你的情况下可能不同。**同样的说明也适用于本书中类似的错误消息。**

**代码：**

```
# 从最右侧打印列表元素。在这种情况下，从 -1 开始
names = ["John", "Sam", "Kate"]
print(names[-1])
print(names[-2])
print(names[-3])
```

**输出：**

```
Kate
Sam
John
```

**代码：**

```
# 让我展示一些反转列表的方法
contents = ["John", 12, "Sam", True, 50.7]
print(f"原始列表：{contents}")
print("正在反转列表。")
contents.reverse()
print(f"修改后的列表是：{contents}")
print("再次使用 reversed 函数反转列表")
rev_contents=list(reversed(contents))
print(f"现在列表是：{rev_contents}")
print("-"*10)
```

**输出：**

```
原始列表：['John', 12, 'Sam', True, 50.7]
正在反转列表。
修改后的列表是：[50.7, True, 'Sam', 12, 'John']
再次使用 reversed 函数反转列表
现在列表是：['John', 12, 'Sam', True, 50.7]
```

**解释：**

反转列表有很多不同的方法。此代码段向你展示了两种以相反顺序打印列表元素的不同方法。

**代码：**

```
# 演示列表的切片
contents = ["John", 12, "Sam", True, 50.7]
print(f"原始列表是：{contents}")
print("打印从索引位置 2 到末尾的元素：")
print(contents[2:])
print("打印从索引位置 1 到 3（即 4-1）的元素：")
print(contents[1:4])
```

**输出：**

```
原始列表是：['John', 12, 'Sam', True, 50.7]
打印从索引位置 2 到末尾的元素：
['Sam', True, 50.7]
打印从索引位置 1 到 3（即 4-1）的元素：
[12, 'Sam', True]
```

**解释：**

此代码段向你展示了切片的示例。当你使用 `contents[2:]` 时，你考虑的是从索引 2 开始到列表末尾的元素。当你使用 `contents[1:4]` 时，你考虑的是从索引 `1` 到索引 `4-1`（即 `3`）的元素。

**代码：**

```
# 展示更多切片示例
contents = ["John", 12, "Sam", True, 50.7]
print("省略第一个索引以从开头开始切片。")
print(contents[:4])
print("同时省略两个索引也是允许的。")
print(contents[:])
print("打印第一个元素，同时跳过每隔一个元素。")
print(contents[0::2])
print("反转列表如下：")
print(contents[::-1])
```

**输出：**

```
省略第一个索引以从开头开始切片。
['John', 12, 'Sam', True]
同时省略两个索引也是允许的。
['John', 12, 'Sam', True, 50.7]
打印第一个元素，同时跳过每隔一个元素。
['John', 'Sam', 50.7]
反转列表如下：
[50.7, True, 'Sam', 12, 'John']
```

**解释：**

你可以看到省略第一个索引是允许的。在这种情况下，切片从开头开始。当你省略两个索引时，切片是整个列表的副本。此输出中的下一个片段显示，通过使用步长值 (2)，你可以跳过列表中的每隔一个元素。最后一个片段很有趣：**它展示了另一种反转列表的技巧**。

**代码：**

```
# 你可以在列表内重新赋值一个新值
list_contents = ["John", 12, "Sam", True, 50.7]
print(f"原始列表：{list_contents}")
print("更改索引 2 处的元素。")
list_contents [2] = "Bob"
print(f"现在列表是：{list_contents}")
```

**输出：**

```
原始列表：['John', 12, 'Sam', True, 50.7]
更改索引 2 处的元素。
现在列表是：['John', 12, 'Bob', True, 50.7]
```

**解释：**

列表是可变的。你可以看到我在索引位置 2 设置了一个新值。因此，在这个修改后的列表中，你看到的是 `'Bob'` 而不是 `'Sam'`。

**代码：**

```
# 连接示例
contents1 = ["John", 12, 50.7]
contents2 = ["Sam", 25, "John", False, 100.2]
print("原始列表是：")
print(contents1)
print(contents2)
print("连接列表后，你得到以下列表：")
print(contents1 + contents2)
```

**输出：**

```
原始列表是：
['John', 12, 50.7]
['Sam', 25, 'John', False, 100.2]
连接列表后，你得到以下列表：
['John', 12, 50.7, 'Sam', 25, 'John', False, 100.2]
```

**解释：**

有多种方法可以连接多个列表。其中最简单的方法是使用“+”运算符。示例中展示了其一种用法。

连接后的列表可以包含重复项；例如，一旦你连接列表，请注意来自两个列表的 `'John'` 都出现在新列表中。

**代码：**

```
# 从末尾打印列表的特定数量元素。
sample_list = ["John", 12, "Sam", True, 50.7]
print(f"原始列表是：{sample_list}")
print(f"列表的最后 3 个元素是：{sample_list[-3:]}")
print(f"列表的最后 2 个元素是：{sample_list[-2:]}")
print(f"列表的最后一个元素是：{sample_list[-1]}")
```

**输出：**

```
原始列表是：['John', 12, 'Sam', True, 50.7]
列表的最后 3 个元素是：['Sam', True, 50.7]
列表的最后 2 个元素是：[True, 50.7]
列表的最后一个元素是：50.7
```

**代码：**

```
# 使用三种不同的方法移除列表元素
contents = ["John", 12, "Sam", True, 50.7,12]
print(f"原始列表是：{contents}")
print("使用 del 函数移除索引 2 处的元素。")
del(contents[2])
print(f"现在列表是：{contents}")
print("使用 pop 函数移除索引 3 处的元素。")
contents.pop(3)
print(f"现在列表是：{contents}")
print("使用 remove 函数移除 12 的第一次出现。")
contents.remove(12)
print(f"现在列表是：{contents}")
```

**输出：**

```
原始列表是：['John', 12, 'Sam', True, 50.7, 12]
使用 del 函数移除索引 2 处的元素。
现在列表是：['John', 12, True, 50.7, 12]
使用 pop 函数移除索引 3 处的元素。
现在列表是：['John', 12, True, 12]
使用 remove 函数移除 12 的第一次出现。
现在列表是：['John', True, 12]
```

**补充说明：**

此示例展示了使用 `del`、`pop` 和 `remove` 函数来修改列表。最初，数字 12 在列表中出现了两次。你可以看到 `remove` 函数移除了 12 的第一次出现。请注意，此修改后的列表中仍然存在另一个 12。

**代码：**

```
# 检查元素是否存在于列表中
names = ["John", "Sam","Bob", "Ester"]
print(f"'Sam' 是否在列表中？{'Sam' in names} ")
print(f"'sam' 是否在列表中？{'sam' in names} ")
# 检查元素是否不在列表中
print(f"'Jeniffer' 是否不在列表中？{'Jennifer' not in names}")
```

**输出：**

```
'Sam' 是否在列表中？True
'sam' 是否在列表中？False
'Jeniffer' 是否不在列表中？True
```

**解释：**

列表元素是区分大小写的。因此元素 'Sam' 与元素 'sam' 不同。你还可以看到使用了“**not in**”来执行反向检查。这就是为什么语句 `print('Jennifer' not in names)` 输出 `True` 的原因。

**代码：**

```
# 从数字列表中查找最大值和最小值
numbers = [1, 23, 56.2, -3.7, 999]
print("原始列表是：")
print(numbers)
print(f"最大的数字是：{max(numbers)}")
print(f"最小的数字是：{min(numbers)}")
```

**输出：**

```
原始列表是：
[1, 23, 56.2, -3.7, 999]
最大的数字是：999
最小的数字是：-3.7
```

**补充说明：**如果列表包含数字和字符串的混合，`max()` 和 `min()` 函数将**无法**工作。例如，如果你尝试执行以下代码段

```
# max 函数无法处理以下列表
contents = [1, 23, -3.7, 999, "abc", "bob"]
print("原始列表是：")
print(contents)
print(f"最大的数字是：{max(contents)}")
```

你会看到错误 `TypeError: '>' not supported between instances of 'str' and 'int'`。

**代码：**

```
# 使用 max() 和 min() 测试布尔值
contents = [0.75, True, False, 0.5, 0.6, 1, 0]
print(f"原始列表：{contents}")
print(f"最大的数字：{max(contents)}")
print(f"最小的数字：{min(contents)}")
```

**输出：**

```
原始列表：[0.75, True, False, 0.5, 0.6, 1, 0]
最大的数字：True
最小的数字：False
```

**解释：**

根据设计，如果你在数值上下文中使用这些布尔值，则不会出错；`True` 被视为 1，`False` 被视为 0。因此，在这种情况下，你可以看到最大的数字是 `True`，最小的数字是 `False`。

为了验证这一事实，让我们考虑以下列表：`contents = [0.75, 1, 0, 0.5, 0.6, True, False]`。请注意，我在此列表中交换了 True 和 1 的位置。同时，我也交换了 False 和 0 的位置。

一旦你运行这个修改后的代码段，你可以看到以下输出：

```
原始列表：[0.75, 1, 0, 0.5, 0.6, True, False]
最大的数字：1
最小的数字：0
```

你可以看到 False 和 True 的行为类似于 0 和 1。然而，官方链接 [内置类型 – Python 3.​13.​3 文档](https://docs.python.org/3/library/stdtypes.html) 不鼓励你依赖于此。在第 3 章中，我已经提到在线链接希望你在需要时使用 `int()` 进行显式转换。

**代码：**

```
# 你可以在列表末尾添加一个元素或一个元素列表
contents = ["John", 12, "Sam"]
print(f"原始列表是：{contents}")
print("在列表末尾追加 25。")
contents.append(25)
print(f"添加 25 后，列表是：{contents}")
print("在列表末尾追加一个元素列表 ['Kate', 20]。")
contents.append(['kate',20])
print(f"现在列表是：{contents}")
# contents.append(10,20) # 错误
```

**输出：**

```
原始列表是：['John', 12, 'Sam']
在列表末尾追加 25。
添加 25 后，列表是：['John', 12, 'Sam', 25]
在列表末尾追加一个元素列表 ['Kate', 20]。
现在列表是：['John', 12, 'Sam', 25, ['Kate', 20]]
```

**补充说明：**

使用 `append()`，你一次只能添加一个元素。如果你尝试追加多个元素，例如 `contents.append(10,20)`，你会看到一个错误，内容如下：`TypeError: list.append() takes exactly one argument (2 given).` 但是，你可以使用此函数添加一个包含多个元素的列表。

**作者注：** 稍后，你将在 Q6.2 中看到我比较 `append()` 和 `extend()` 函数。

**代码：**

```
# 使用 insert 函数，你可以将元素添加到特定位置
contents = ["John", 12, "Sam", True, 50.7]
print("原始列表是：")
print(contents)
print("在索引 3 处插入元素 'Jack'。")
contents.insert(3, "Jack")
print(f"现在列表是：{contents}")
```

**输出：**

```
原始列表是：
['John', 12, 'Sam', True, 50.7]
在索引 3 处插入元素 'Jack'。
现在列表是：['John', 12, 'Sam', 'Jack', True, 50.7]
```

**代码：**

```
# 排序列表
numbers = [33, 11, 555, 77, 111, 333]
print(f"原始列表是：{numbers}")
numbers.sort()
print(f"按升序排序的列表：{numbers}")
print("现在按降序排序列表。")
numbers.sort(reverse = True)
print(f"现在列表是：{numbers}")
```

**输出：**

```
原始列表是：[33, 11, 555, 77, 111, 333]
按升序排序的列表：[11, 33, 77, 111, 333, 555]
现在按降序排序列表。
现在列表是：[555, 333, 111, 77, 33, 11]
```

**补充说明：**

使用 `sort()` 函数时，请记住以下信息：

**它会改变原始列表。如果你想避免修改原始列表，可以参考** **sorted()** **函数，我将在接下来讨论。**

如果所有元素都是相同的数据类型，你可以对列表进行排序。如果你的列表中有混合数据类型，并且你对这些元素应用 `sort()`，你会遇到错误。例如，如果你执行以下代码段

```
contents = ["John", 12, "Sam", True, 50.7]
contents.sort() # 现在出错
```

你会看到以下错误：TypeError: `'<'` not supported between instances of `'int'` and `'str'`。



#### 问答环节

**问 6.1 我理解列表是可变的。我也知道排序在某些场景下很有用。但是，在对列表进行排序时，有没有办法防止修改原始列表？**

从编程角度来说，你总是可以做一个备份。不过，让我也告诉你，通过使用 `sorted` 函数，你可以防止对原始列表的修改。让我们看看下面的代码：

```
numbers = [33, 11, 555, 77, 111, 333]
print(f"数字列表为：{numbers}")
print(f"排序后的列表：{sorted(numbers)}")
print(f"当前数字列表为：{numbers}")
```

执行这段代码后，你可以得到以下输出：

```
数字列表为：[33, 11, 555, 77, 111, 333]
排序后的列表：[11, 33, 77, 111, 333, 555]
当前数字列表为：[33, 11, 555, 77, 111, 333]
```

`简而言之，你可以从官方文档中注意以下几点（参见` [排序技巧 – Python 3.​13.​3 文档](https://docs.python.org/3/howto/sorting.html)`）：`

*   [`list.sort()`](https://docs.python.org/3/library/stdtypes.html%2523list.sort) 方法会就地修改列表（并返回 `None` 以避免混淆）。通常，它不如 [`sorted()`](https://docs.python.org/3/library/functions.html%2523sorted) 方便——但如果你不需要原始列表，它的效率会稍高一些。

*   此外，[`list.sort()`](https://docs.python.org/3/library/stdtypes.html%2523list.sort) 方法仅适用于列表。相比之下，[`sorted()`](https://docs.python.org/3/library/functions.html%2523sorted) 函数可以接受任何可迭代对象。

最后，请记住，你应该在相同的数据类型上使用这个函数。

**问 6.2 当你使用 append 函数时，你得到的修改后的列表是** **['John', 12, 'Sam', 25, ['Kate', 20]]**，**其中最后一个元素本身是一个列表。但是，我想知道是否可以通过某种方式添加元素，从而得到一个扁平的列表。**

你可以使用 `extend` 函数向列表添加多个元素：

```
contents = ["John", 12, "Sam"]
print(f"原始列表为：{contents}")
print("在列表末尾添加 25、'Kate' 和 100.2。")
contents.extend([25, 'Kate', 20])
print(f"现在列表为：{contents}")
```

执行这段代码后，你可以得到以下输出：

```
原始列表为：['John', 12, 'Sam']
在列表末尾添加 25、'Kate' 和 20。
现在列表为：['John', 12, 'Sam', 25, 'Kate', 20]
```

你可以看到，当你使用 `append` 函数时，你得到的修改后的列表是 `['John', 12, 'Sam', 25, ['Kate', 20]]`，其中最后一个元素本身是一个列表。然而，在使用 `extend` 函数后，你得到了一个扁平列表：`['John', 12, 'Sam', 25, 'Kate', 20]`。

## 元组

元组是另一种重要的数据类型，与列表类似。但存在一些显著的区别。让我们来看看：

首先，**元组是不可变的**。这意味着一旦创建，你就无法对它们进行修改。然而，你已经看到列表是可以修改的。例如，你可以重新赋值列表中的某个值，可以扩展列表等等。所以列表是可变的。

其次，声明元组的方式与列表类似，但这次，你需要将元素放在**圆括号**内（而不是方括号），如下所示：

```
contents = ("John", 12, "Sam", True, 50.7)
```

不过，你可能注意到，在创建元组时，圆括号的使用是可选的。为了验证这一点，让我们看看下面的代码片段及其相关输出：

```
>>> contents="Sam",1,"Bob"
>>> type(contents)

```

最后，**并非所有适用于列表的函数都适用于元组**。例如，如果你编写以下代码：

```
contents = ("John", 12, "Sam", True, 50.7)
contents.remove(12) # 错误
```

你会看到如下错误信息：

```
AttributeError: 'tuple' object has no attribute 'remove'
```

或者，如果你编写以下代码：

```
contents.append("Jack") # 错误
```

你会看到如下错误信息：

```
AttributeError: 'tuple' object has no attribute 'append'
```

然而，元组与列表也存在一些相似之处。例如，请看下面的代码：

```
>>> contents = ("John", 12, "Sam", True, 50.7)
>>> contents[1]

```

或者像下面这样使用切片运算符：

```
>>> contents[0:3]
('John', 12, 'Sam')
```

你也可以将列表转换为元组。



### 元组操作

让我们来了解一些元组的内置函数。

**代码****：**

```
# 创建一个元组并打印其中的元素。
contents = ("John", 12, "Sam", True, 50.7)
print(f"元组的内容是：{contents}")
```

**输出****：**

```
元组的内容是：('John', 12, 'Sam', True, 50.7)
```

**代码****：**

```
# 访问元组元素（索引方式与列表类似）
contents = ("John", 12, "Sam", True, 50.7)
print(f"元组的内容是：{contents}")
print(f"第一个元素是：{contents[0]}")
print(f"最后一个元素是：{contents[-1]}")
print(f"索引 1 到 3 的元素：{contents[1:4]}")
print(f"索引 2 到末尾的元素：{contents[2:]}")
```

**输出****：**

```
元组的内容是：('John', 12, 'Sam', True, 50.7)
第一个元素是：John
最后一个元素是：50.7
索引 1 到 3 的元素：(12, 'Sam', True)
索引 2 到末尾的元素：('Sam', True, 50.7)
```

**代码****：**

```
# 你不能重新赋值元组内的元素。
my_tuple = ("John", 12, "Sam", True, 50.7)
print("my_tuple 的内容是：")
print(my_tuple)
print("尝试将 'Sam' 替换为 'Bob'：")
my_tuple[2]= 'Bob' # 错误
```

**输出****：**

这段代码的最后一行会引发以下错误：

```
TypeError: 'tuple' object does not support item assignment
```

**解释：**

元组在设计上是不可变的。这就是为什么你不能修改它们。

**代码****：**

```
# 使用内置的 tuple() 函数将列表转换为元组
list_sample = ["John", 12, "Sam", True, 50.7]
print(f"列表的内容是：{list_sample}")
# 将列表转换为元组
tuple_sample = tuple(list_sample)
print(f"元组的内容是：{tuple_sample}")
```

**输出****：**

```
列表的内容是：['John', 12, 'Sam', True, 50.7]
元组的内容是：('John', 12, 'Sam', True, 50.7)
```

**解释：**

你可以使用内置的 `tuple()` 函数将列表转换为元组。实际上，你也可以使用这个函数创建一个空元组。示例如下：

```
>>> sample_tuple=tuple()
>>> sample_tuple
()
>>> type(sample_tuple)

```

**代码****：**

```
# 反转元组元素
sample_tuple = (1, 2, 3, 4, 5)
print(f"元组的内容是：{sample_tuple}")
print("现在反转元组。")
rev_tuple = tuple(reversed(sample_tuple))
print(f"rev_tuple 的内容是：{rev_tuple}")
```

**输出****：**

```
元组的内容是：(1, 2, 3, 4, 5)
现在反转元组。
rev_tuple 的内容是：(5, 4, 3, 2, 1)
```

**代码****：**

```
# 用一个元组替换另一个元组
sample_tuple = (1, 2, 3, 4, 5)
print(f"sample_tuple 的内容是：{sample_tuple}")
sample_tuple = ("a","b") + sample_tuple[2:]
print(f"sample_tuple 的内容是：{sample_tuple}")
```

**输出****：**

```
sample_tuple 的内容是：(1, 2, 3, 4, 5)
sample_tuple 的内容是：('a', 'b', 3, 4, 5)
```

**解释：**

由于元组是不可变的，你不能修改元素。然而，这个例子演示了你可以用一个元组替换另一个元组。在这种情况下，你创建了一个新元组，而 `sample_tuple` 现在指向这个新元组。

**代码****：**

```
# 测试关系运算符
tuple_sample1 = (1, 2, 3)
tuple_sample2 = (1,1,250)
tuple_sample3 = (0,50,500)
print(f"tuple_sample1 的内容是：{tuple_sample1}")
print(f"tuple_sample2 的内容是：{tuple_sample2}")
print(f"tuple_sample3 的内容是：{tuple_sample3}")
print(f"tuple_sample1  tuple_sample3 ? {tuple_sample2 > tuple_sample3}")
```

**输出****：**

```
tuple_sample1 的内容是：(1, 2, 3)
tuple_sample2 的内容是：(1, 1, 250)
tuple_sample3 的内容是：(0, 50, 500)
tuple_sample1  tuple_sample3 ? True
```

**解释：**

你可以使用关系运算符来比较元组（以及其他序列）。这里，比较从每个序列的第一个元素开始。如果它们相等，则检查下一个元素，依此类推，直到找到差异。一旦找到差异，后续元素将不再被考虑（即使它们很大）。

#### 问答环节

**问 6.3 你说过创建元组时，括号是可选的。但是，如果我写 content="a"，终端显示它是一个字符串类型。示例如下：**

```
>>> content="a"
>>> type(content)

```

**我还看到括号内的值不是元组。请看下面：**

```
>>> content=("a")
>>> type(content)

```

**我观察到的现象是正确的吗？**

是的，你观察到的现象是正确的。

**问 6.4 如果之前的代码显示的是正确行为，我想知道如何创建一个只包含单个元素的元组。**

你需要使用一个尾随逗号。请看下面的代码：

```
>>> content="a",
>>> type(content)

```

同样地，你可以验证另一段代码：

```
>>> content=("a"),
>>> type(content)

```

**问 6.5 什么时候应该优先使用元组而不是列表？**

你应该优先使用元组来表示常量，例如

```
days_of_week = ("Monday", "Tuesday", "Wednesday", "Thursday", "Friday", "Saturday", "Sunday")
```

由于它们是不可变的，因此能提供更快的性能。

## 字典

现在，你将看到另一种重要数据类型 `dictionary`（字典）的用法。以下是该数据类型的一些显著特征：

*   它是一个键值对（key–value pair）的集合。这些键和值可以是任何类型。
*   键是唯一的。
*   字典通过其键进行索引。
*   创建字典时，你需要将键值对用花括号括起来，如下所示：`dictionary_sample = {1: "John", 2: 12, 3: "Sam"}`。

### 字典操作

现在让我们来研究它们。

**代码****：**

```
# 打印一个包含三个键值对的字典的详细信息
dictionary_sample = {1: "John", 2: 12, 3: "Sam"}
print(f"字典包含：{dictionary_sample}")
```

**输出****：**

```
字典包含：{1: 'John', 2: 12, 3: 'Sam'}
```

**代码****：**

```
# 字典的键和值可以是不同的类型
dictionary_sample  = {1: "John", 2: 12, "third": "Sam", }
print(f"字典包含：{dictionary_sample}")
```

**输出****：**

```
字典包含：{1: 'John', 2: 12, 'third': 'Sam'}
```

**代码****：**

```
# 我想打印特定键的值
dictionary_sample = {1: "John", 2: 12, "three": "Sam"}
print(f"字典包含：{dictionary_sample}")
print("键 1 的值：", dictionary_sample[1])
print("键 2 的值：", dictionary_sample[2])
print("键 three 的值：", dictionary_sample["three"])
```

**输出****：**

```
字典包含：{1: 'John', 2: 12, 'three': 'Sam'}
键 1 的值：John
键 2 的值：12
键 three 的值：Sam
```

**代码****：**

```
# 查找字典中元素的总数。
dictionary_sample = {1: "John", 2: 12}
print(f"字典包含：{dictionary_sample}")
print(f"元素数量：{len(dictionary_sample)}")
```

**输出****：**

```
字典包含：{1: 'Bob', 2: 12}
元素数量：2
```

**解释：**

输出显示你可以使用 `len()` 函数来确定字典中元素的总数。

#### 问答环节

**问 6.6 我可以为字典的键重新赋一个不同的值吗？**

可以。但是，在这种情况下，字典将保留最后赋值的那个值。例如，如果你执行以下代码

```
dictionary_sample = {1: "John", 2: 12, 1: "Bob"}
print(f"字典包含：{dictionary_sample}")
print("键 1 的值：", dictionary_sample[1])
```

你会看到以下输出：

```
字典包含：{1: 'Bob', 2: 12}
键 1 的值：Bob
```

你可以看到，字典为键 `1` 保留了最后赋值的值 `Bob`。



## 摘要

本章通过多种代码片段、实用的内置函数及其相关输出，讨论了列表、元组和字典。在第 3 章中，你学习了字符串、数字和布尔值。这些是 Python 编程中最常见的数据类型。

## 练习 6

**E6.1 创建一个包含至少三个元素的列表。然后，从列表中**移除**最后两个元素。**

**E6.2 以下代码是否存在问题？**

```
sample_tuple = (1, 2, 3, "Sam", 5)
print(sample_tuple[2:6])
```

**E6.3 预测以下代码的输出：**

```
sample_tuple = (1, 2, 3, 4, 5)
first=sample_tuple[0]
print(f"Got first: {first}")
last=sample_tuple[-1]
print(f"Got last: {last}")
print(f"first+last: {first+last}")
```

**E6.4 预测以下代码的输出：**

```
sample_tuple = (1, 2, 3, 4, 5)
first=sample_tuple[:1]
print(f"Got first: {first}")
last=sample_tuple[-1:]
print(f"Got last: {last}")
print(f"first+last: {first+last}")
```

**E6.5 考虑以下字典：**

```
sample_dictionary = {1:"One", 5:"Five", 3:"Three", 2:"Two"}
```

**你能按键的排序顺序遍历并显示对应的值吗？**

**E6.6 预测以下代码的输出：**

```
dictionary_sample = {1: "John", 2: 12, 1:"Bob"}
print(f"The dictionary contains: {dictionary_sample}")
print(f"Number of items: {len(dictionary_sample)}")
```

### 练习 6 答案

以下是一组示例解答。

#### E6.1

```
contents = ["John", 12, 25,"Sam", True, 50.7]
print(f"The original list is: {contents}")
# 从列表中移除最后两个元素
del(contents[-2:])
print(f"Now the list is: {contents}")
```

输出如下：

```
The original list is: ['John', 12, 25,'Sam', True, 50.7]
Now the list is: ['John', 12, 25,'Sam']
```

#### E6.2

有趣的是，这段代码不会引发任何错误，你会看到以下输出：

```
(3, 'Sam', 5)
```

但是，请记住，当你使用单个索引时，不能超出边界。例如，以下代码

```
# print(sample_tuple[5]) # 错误
```

会引发一个错误，提示 `IndexError: tuple index out of range`。所以你可以看到，如果你尝试检索一个切片，Python 会更加宽容。

#### E6.3

你应该看到以下输出：

```
Got first: 1
Got last: 5
first+last: 6
```

#### E6.4

你会看到以下输出：

```
Got first: (1,)
Got last: (5,)
first+last: (1, 5)
```

**附加说明：** 比较 E6.3 和 E6.4 的输出。你能看出区别吗？当你执行切片操作时，返回的是相同类型。例如，对列表切片会得到一个列表，对元组切片会得到一个元组，依此类推。但是，如果你从序列中检索单个元素，你将得到存储在该位置的任何内容——它不保证是序列类型。

#### E6.5

以下是一个示例解答：

```
sample_dictionary={1:"One", 5:"Five", 3:"Three", 2:"Two"}
print(f"The given dictionary is: {sample_dictionary}")
keys_sorted=sorted(sample_dictionary)
print(f"Traversing the keys in the sorted order.")
for key in keys_sorted:
print(key,sample_dictionary[key])
```

以下是一个示例输出：

```
The given dictionary is: {1: 'One', 5: 'Five', 3: 'Three', 2: 'Two'}
Traversing the keys in the sorted order.
1 One
2 Two
3 Three
5 Five
```

#### E6.6

你应该看到以下输出：

```
The dictionary contains: {1: 'Bob', 2: 12}
Number of items: 2
```

**作者注：** 因为你为同一个键 (1) 重新赋值了 ('Bob')，所以字典中的项数是 2，而不是 3。

## 案例研究

让我们关注以下案例研究。

### CS6.1 问题陈述

创建一个应用程序，用户可以在其中持续输入他最喜欢的名字。一旦用户输入“quit”，应用程序将显示至少包含四个字符的名字。

### CS6.2 问题陈述

让我们设计一个多项选择题库。每个问题有四个选项。用户需要从这些选项中选出正确答案。测试结束后，他可以查看得分。

为了更好地理解，让我为你提供一些示例输出：

```
Welcome to the MCQ test.
=========================
Q1.What is the value of the expression:2*3-4?
(a)1
(b)2
(c)3
(d)None.
Type your answer(a/b/c/d): b
Q2.What is the value of the expression:1+(2*3)/4?
(a)1.5
(b)3
(c)2.5
(d)None.
Type your answer(a/b/c/d): d
Q3.The list data type can hold duplicate values. The statement is:
(a)True
(b)False
(c)Partially correct.
(d)None.
Type your answer(a/b/c/d): a
Your Score: 2 out of 3
```

**作者评论：** 一旦你理解了思路，你可以向这个测试中添加更多问题。当你不是选择一组固定的问题时，测试会更具挑战性。相反，你可以从一个庞大的问题集中随机选择特定数量的问题。在这个阶段，你只能处理固定数量的问题。你现在也可以避免输入验证。

## 示例实现

让我们看看案例研究的示例实现。

### CS6.1 实现

以下是一个示例实现：

```
flag = ""
long_names=[]
while flag != 'quit':
user_input = input("Enter a name (type quit to end): ")
if user_input =='quit':
flag = 'quit'
break
elif len(user_input) > 3:
long_names.append(user_input)
print(f"The names with at least four characters: {long_names}")
```

**以下是一个示例输出：**

```
Enter a name (type quit to end): Sam
Enter a name (type quit to end): Jack
Enter a name (type quit to end): Shyam
Enter a name (type quit to end): Jo
Enter a name (type quit to end): Jennifer
Enter a name (type quit to end): Ron
Enter a name (type quit to end): quit
The names with at least four characters: ['Jack','Shyam', 'Jennifer']
```

### CS6.2 实现

我使用一个字典来存储问题的答案。我还使用了 `len()` 函数来获取这个题库中的问题总数。为了美化输出，我将问题和相应的选项打印在新行上。以下是一个为你准备的示例实现：

```
# 所有问题
question1 = "Q1.What is the value of the expression:2*3-4?" \
"\n(a)1" \
"\n(b)2" \
"\n(c)3" \
"\n(d)None."
question2 = "\nQ2.What is the value of the expression:1+(2*3)/4?" \
"\n(a)1.5" \
"\n(b)3" \
"\n(c)2.5" \
"\n(d)None."
question3 = "\nQ3.The list data type can hold duplicate values." \
"The statement is:" \
"\n(a)True" \
"\n(b)False" \
"\n(c)Partially correct." \
"\n(d)None."
# 将问题及其答案键存储在以下字典中
question_bank = {question1: "b",
question2: "c",
question3: "a"}
print("Welcome to the MCQ test.")
print("="*25)
score = 0  # 初始值
for key in question_bank:
print(key)
user_input = input("Type your answer(a/b/c/d): ")
if user_input == question_bank[key]:
score += 1
print(f"\nYour Score: {score} out of {len(question_bank)}")
```

#### 可能的改进

**为了改进实现**，你可以使用函数来做出更好的实现。在第 7 章中，你将学习函数。在第 7 章的末尾，你将看到一个更好的解决方案。

**为了改进项目**，你可以考虑存储更多问题，并从中随机选取一个子集。你可能还注意到 CS4.​2 的实现向你展示了如何在表达式中动态更改数据。你也可以将这个概念引入到这里。

