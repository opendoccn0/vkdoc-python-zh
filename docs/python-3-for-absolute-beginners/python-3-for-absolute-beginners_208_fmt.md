# print("\t", item, stock[item][0])

#print("<==|#|==\@@@@/==|#|==>")

#print()

#print("You have", profile['gold'], "gold.")

###

stock_list = [" {0!s:10}{1: >3}".format(item, stock[item][0]) for item in stock]

shop = """

<==|#|==\SHOP/==|#|==>

{0}

<==|#|==\@@@@/==|#|==>

Download at WoweBook.Com

第 7 章 ■ 文本处理

You have {1} gold

""".format('\n'.join(stock_list), profile['gold']) print(shop)

我分两部分完成：首先，使用列表推导式单独格式化库存列表。

其次，我将这个推导式放入商店格式中。现在，我可以更精确地控制所有内容的对齐方式，如下面的角色表和商店列表输出所示：

<~~==|#|==~~++**\@/**++~~==|#|==~~>

Ez

Pixie, female

Tall and wild

<~~==|#|==~~++**\@/**++~~==|#|==~~>

Muscle: 46 life: 30

Brainz: 37 magic: 30

Speed: 28 protection: 23

Charm: 46 gold: 67

<==|#|==\SHOP/==|#|==>

dagger 25

shield 15

club 15

armour 101

pole 10

halberd 80

hammer 99

cuirass 30

flail 50

rope 10

sword 60

lantern 10

<==|#|==\@@@@/==|#|==>

You have 67 gold

## 存储数据

最后两个 `TODO`（位于第 291 行和第 332 行）是相互关联的。我想要一个“从文件读取角色的替代选项”，并“将 `rpcharacters` 保存到文件”。“这能有多难？”我心想。

我就不细数这些年来我为了搞懂这些任务烧死了多少脑细胞，直接切入正题。从文本文件中检索数据有一个主要的陷阱：无论你的数据最初是什么格式，一旦写入文本文件，*它就会变成文本字符串*。

明白了吗？我再给你说一遍。

在这个例子中，我想将玩家角色字典列表保存到一个文件中。这些字典包含多种数据类型：两个元组、一个列表、几个字符串和大量整数。一旦保存到文本文件，*所有这些都会变成字符串值*，对 Python 解释器来说没有任何特殊含义。实际上，所有这些数据会变成一个巨大的字符串。我可以编写一个非常复杂的函数来隔离不同类型的数据，对某些数据类型执行 `int()`、`list()` 和 `tuple()` 转换，并将它们分别赋值给正确的变量名。但如果能直接将整个字典加载回原位，生活就会简单得多。这也能减少潜在错误，因为我知道我的数据与程序上次运行时使用的数据完全相同。

解决这个难题的最简单方法是使用两个内置函数：`repr()` 和 `eval()`。在某种程度上，`repr()` 之于 `eval()` 就像 `str()` 之于 `print()`。换句话说，`repr()` 以 `eval()` 期望的格式输出变量，然后 `eval()` 将这些字符串变回合法的 Python 表达式并求值。这不是一个完美的解决方案，但它简单、可行，并且解决了这个 `TODO` 项。

我在 `rpcombat.py` 中创建了两个新函数：`write_out()` 和 `read_in()`。第一个函数 `write_out(players)` 如清单 7-7 所示。它以写入模式打开 `data_file`，并遍历 `players` 列表，将每个字典的 `repr()` 形式写入文件 `rpcharacters.rpg` 中的单独一行。

我本可以给它一个 `.txt` 扩展名，但如果你想，没有什么能阻止你创建自己的文件扩展名。该文件仍然是一个纯文本文件，但这是一种表明其中包含的数据具有特定格式的方式。

### 清单 7-7. 将数据写入文件的函数

```python
def write_out(players):
    print("正在保存角色表")
    data_file = open('rpcharacters.rpg', 'w')
    lines = []
    for player in players:
        lines.append(repr(player) + '\n')
    data_file.writelines(lines)
    data_file.close
    return
```

以下是数据文件本身（`rpcharacters.rpg`）：

```python
{'life': 30, 'Name': 'Ez', 'gold': 7, 'Gender': 'female', 'armour': (0, 0, 50),
'Race': 'Pixie', 'Muscle': 46, 'Brainz': 37, 'magic': 30, 'weapon': (60, 60, 50), 'prot': 23, 'Charm': 46, 'inventory': ['sword'], 'Speed': 28,
'Desc': 'Tall and wild'}

{'life': 20, 'Name': 'Inkon', 'gold': 9, 'Gender': 'male', 'armour': (0, 0, 50),
'Race': 'Troll', 'Muscle': 35, 'Brainz': 45, 'magic': 31, 'weapon': (50, 60, 55),
'prot': 16, 'Charm': 34, 'inventory': ['flail'], 'Speed': 11, 'Desc': 'Small and clever'}
```

我创建的第二个函数 `read_in()` 如代码清单 7-8 所示。它只需遍历文件（以只读模式打开）中的各行，将求值后的行赋值给 `player`，然后再将其打包回 `players` 列表。每次操作后不要忘记调用 `close()` 关闭文件，以防止意外损坏数据。

下载于 WoweBook.Com

第 7 章 ■ 文本处理

### 代码清单 7-8. 从文件读取数据的函数

```python
def read_in():
    print("Reading in data")
    data_file = open('rpcharacters.rpg')
    for line in data_file:
        player = eval(line)
        players.append(player)
    data_file.close()
    print(players)
    return
```

为了给本章画上句号，我将再次对 `rpcombat.py` 运行 `fix_style.py`，以确认已清除所有 `TODO` 注释。

```
$ python fix_style.py
Python script to be checked:-> rpcombat.py
Looks like a Python file. [OK]
#===(*)===# TODO #===(*)===#
17-10-2008 TODO: rpcombat.py line 18
*** 修复解释器调用和文件编码 ***
#===(*)===# 应用程序详情 #===(*)===#
文件: rpcombat.py
版本: 0.3 - 原型
最后修改日期: 17-10-2008
#===(*)===# 作者 #===(*)===#
作者: maintainer@website.com
维护者: maintainer@website.com
致谢:
#===(*)===#===(*)===#===(*)===#
```

事实上，还有一个 `TODO` 未处理，我将在下一章中解决它。

下载于 WoweBook.Com

第 7 章 ■ 文本处理

## 术语解析

让我们来看看本章引入的新术语：

•   *字母数字*：指字母或数字字符，等价于正则表达式 `[a-zA-Z0-9_]`。

•   *美国信息交换标准码 (ASCII)*：这种计算机字符编码方法仅使用 7 位信息。共有 128 个值，范围从 0 到 127，其中 95 个是可打印字符，33 个是不可见控制字符。ASCII 编码仅涵盖英语中常见的字符以及计算机专门使用的少数其他字符。

•   *转换字段*：这是替换字段中感叹号 (`!`) 之后的部分，用于强制将某个项表示为特定类型，而忽略其自身类型的格式规则。

•   *字段名称*：替换字段是格式化文本中变量值的占位符。字段名称会被其引用的变量的值所替换。

•   *格式说明符*：格式说明符字段包含关于替换字段中的值应如何呈现的规范。

•   *贪婪*：这种类型的正则表达式会匹配尽可能多的字符。

•   *非贪婪*：这种类型的正则表达式会匹配尽可能少的字符。

•   *正则表达式*：指一种可以匹配一段文本的模式。

•   `标签`：这些附加标记被添加到文本文件中，以指定格式化的方式。标记语言使用标签来表示段落、标题、粗体和斜体文本等。

•   `Tarball`：指一个或多个文件的归档组。这些文件不一定需要压缩。归档并压缩后的文件可能以`.tar.gz`结尾。

•   `Unicode`：这种定义字符的方法适用于世界各地的语言。它允许表示构成国际字符集（即字母表）所需的许多不同字符。

•   `空白字符`：指在文本中打印为空格的所有字符，包括制表符（`\t`）、换行符（`\n`）等，以及实际的空格字符。这等价于正则表达式`[ \t\n\r\f\v]`。

•   `通配符`：`*`字符可以在模式匹配中匹配任何其他字符。

下载于 WoweBook.Com

## 第 7 章 ■ 文本处理

### 总结

如你所见，文本是大多数 Python 程序不可或缺的一部分，并且你看到了我们的示例中有多么频繁地使用它。我们从用户那里获取文本输入，操作这些文本，并显示消息作为响应。这就是 Python 自带如此多文本相关特性的原因。

在本章中，你学习了如何分割和连接字符串；格式化、编辑和搜索字符串；使用正则表达式在字符串中搜索模式；以及处理文件系统中的文件。然后，我们在示例应用程序中应用了其中的大部分内容。

下载于 WoweBook.Com

## 第 8 章 ■ ■ ■ 可执行文件、组织以及 Web 上的 Python

到目前为止，你一直通过 Python 解释器运行脚本。这固然很好，但如果能让脚本像真正的程序一样自行运行就更好了，这正是我们首先要探讨的内容。接着，我将介绍如何组织和美化你的代码，因为整洁、有组织的代码能让你更高效，并为你留出时间编写更多可爱的 Python 代码。

这将引导我们了解 Python 的一些动态特性：模块以及`exec()`和`eval()`函数。这些特性在编写 Python 应用程序时为你提供了更大的灵活性和选择。

本章的最后一个主题，也是另一个充满选择的全新领域，是 Web 上的 Python。我将介绍一个简单的 CGI 表单，向你展示如何处理 Web 表单上的数据。

### 使程序可作为独立应用程序执行

假设你使用的是兼容 Unix 的计算机，需要在脚本中添加一些内容才能直接运行它（你仍然需要安装正确版本的 Python 才能使其工作）。

如果你想为兼容 Windows 的计算机创建独立的 Python 应用程序，则需要获取`py2exe`编译器。本节中的说明仅适用于兼容 Unix 的计算机。

首先，如果尚未添加，你需要在脚本的最开头添加以下两行之一（选择你的 Python 发行版所在的那一行）：

```
#! /usr/bin/env python
```

或

```
#! /usr/bin/python
```

这告诉操作系统在哪里寻找 Python **可执行文件**。第一个版本让操作系统决定使用哪个 Python 版本；第二个版本直接指向你想要的 Python 可执行文件。你可以使用`which`命令检查可执行文件的位置。在这些示例中，我假设你可以通过终端访问 **Bash** 提示符。不同操作系统（或平台）设置运行 Python 程序的方式存在一些重要差异，因此你可能需要查阅系统特定的详细信息。

下载于 WoweBook.Com

## 第 8 章 ■ 可执行文件、组织以及 Web 上的 Python

```
$ which python

/usr/bin/python
```

如果你安装了其他版本的 Python，你可能想改用以下内容：

```
#! /usr/bin/python3.0
```

这样，你可以在系统上保留使用不同 Python 版本的脚本，而无需在运行它们时反复检查你正在使用哪个版本的解释器。