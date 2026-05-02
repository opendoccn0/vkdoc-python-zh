# find_sender.py
import fileinput, re
pat = re.compile('From: (.*) $')
for line in fileinput.input():
m = pat.match(line)
if m: print(m.group(1))
Listing 10-10
寻找电子邮件发送者的程序
```

然后您可以像这样运行程序（假设电子邮件消息在文本文件 `message.eml` 中）：

```
$ python find_sender.py message.eml
Foo Fie
```

您应该注意以下关于此程序的内容：

*   我编译正则表达式以提高处理效率。

*   我将想要提取的子模式括在括号中，使其成为一个组。

*   我使用非贪婪模式，以便电子邮件地址仅匹配最后一对尖括号（以防姓名中包含一些括号）。

*   我使用美元符号来表示我想要模式匹配整行，直到行尾。

*   我使用 `if` 语句来确保在尝试提取特定组的匹配项之前，我确实匹配到了某些内容。

要列出头信息中提到的所有电子邮件地址，您需要构造一个匹配电子邮件地址但不匹配其他内容的正则表达式，如图 10-11 所示。然后您可以使用 `findall` 方法在每行中找到所有匹配项。为了避免重复，您将地址保存在一个集合中（在本章前面已描述）。最后，您提取键，排序并打印它们。复制图 10-11 中的代码并将其保存为 find_`addresses.py`。

```
import fileinput, re
pat = re.compile(r'[a-z\-\.]+@[a-z\-\.]+', re.IGNORECASE)
addresses = set()
for line in fileinput.input():
for address in pat.findall(line):
addresses.add(address)
for address in sorted(addresses):
print(address)
Listing 10-11
寻找电子邮件地址的程序
```

让我们使用之前使用的相同 `message.eml` 文件运行这个新程序。

```
$ python find_addresses.py message.eml
```

运行此程序（以图 10-9 中的电子邮件消息作为输入）的结果如下：

```
Mr.Gumby@bar.baz
foo@bar.baz
foo@baz.com
magnus@bozz.floop
```

请注意，在排序时，大写字母排在小写字母之前。

注意

在这里，我没有严格遵循问题规范。问题是找到头信息中的地址，但在这个例子中，程序找到了整个文件中的所有地址。为了避免这种情况，如果您找到一个空行，可以调用 `fileinput.close()`，因为头信息不能包含空行。或者，如果您有多个文件，可以使用 `fileinput.nextfile()` 来开始处理下一个文件。



#### 一个示例模板系统

*模板* 是一个你可以放入特定值以获得某种完成文本的文件。例如，你可能有一个只需要插入收件人姓名的邮件模板。Python 已经有一个高级模板机制：字符串格式化。然而，使用正则表达式，你可以使系统更加高级。假设你想用 Python 中表达式 `something` 的结果替换所有 `'[something]'`（“字段”）的出现。因此，这个字符串：

```
'The sum of 7 and 9 is [7 + 9].'
```

应该翻译成这个：

```
'The sum of 7 and 9 is 16.'
```

此外，你希望能够在这些字段中执行赋值，以便这个字符串：

```
'[name="Mr. Gumby"]Hello, [name]'
```

可以翻译成这个：

```
'Hello, Mr. Gumby'
```

这可能听起来像是一个复杂的任务，但让我们回顾一下可用的工具。

*   你可以使用正则表达式来匹配字段并提取其内容。

*   如果内容是赋值，你可以使用 `exec` 执行赋值字符串（和其他语句），并将模板的作用域存储在字典中。

*   如果内容是变量，你可以用其值的字符串替换它。可以从调用它的作用域中获取这个值。该值必须转换为字符串。如果出现问题，将引发异常。在这种情况下，返回一个空字符串。

*   你可以使用 `re.sub` 将评估结果替换到正在处理的字符串中。突然间，它看起来不再那么令人生畏，对吧？

提示

如果一个任务看起来令人畏惧，几乎总是有助于将其分解成更小的部分。此外，评估你手头的工具，以获得解决问题的想法。

参见列表 10-12 以获取一个示例实现。

```
