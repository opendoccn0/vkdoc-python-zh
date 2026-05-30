# 3. 更多 Python 练习

古时候，罗马人从雅典人那里借鉴了一个宝贵的概念，并将其转化为一句永恒的谚语：“Repetito master sturdiorum”，翻译过来就是“重复是学习之母”。在前一章基础知识的基础上，本章将深入介绍一些 Python 练习，通过实际场景来提升你的技能。这些练习与真实应用直接相关，为你后续编写脚本做好准备。请开动脑筋，同时让手指敲出代码。思考每个练习如何帮助你实现工作自动化和流程简化。通过本章的学习，你将巩固 Python 技能，并直观地看到编码如何优化生产力。拥抱重复的力量和相关的练习，成为一名熟练的 Python 程序员。到本章结束时，你将能够自信地应对本书第二部分中的挑战。

![](img/492721_2_En_3_Figa_HTML.jpg)

一张图包含第 1、2、3、4、5 部分，其中第 2 部分有一个蛇形符号。

## 为练习做好准备

本书假设你是 Python 网络自动化领域的新手。比较典型 IT 分析师、系统工程师和网络工程师的日常工作，很明显，他们不需要像 DevOps 工程师那样输入大量代码。DevOps 工程师的工作性质要求他们不断学习、接受新想法、编写代码和创建应用程序。另一方面，阅读本书的大多数非 DevOps IT 人员，他们的时间主要花在规划、实施、安装、配置和排查其 IT 专业领域内的各种问题上。在工作时间找机会练习编码和开发自动化应用程序可能很困难，因为这并非他们的主要职责，而且公司付薪也不是为了让他们做这些。尽管存在这些挑战，大多数企业 IT 团队仍鼓励其工程师学习一门编程语言并实现重复性任务的自动化。许多敬业的 IT 工程师利用工作之余的时间来学习和培养编码技能。然而，必须认识到本书读者与那些从十几岁就开始编码的专业程序员之间，在起点上存在固有的差距。要迎头赶上，可能需要投入多年时间，并在电脑前花费无数个小时。不幸的是，有些人可能会因此感到气馁而放弃，永远无法达到预期目标。**并非每个人都能在第一次或第二次尝试时就掌握编程概念或学会 Python 基础知识。关键在于坚持不懈，不断尝试，直到成功。** 通过更多的练习，克服这些挑战是可能的。每当你遇到特定的 Python 难题时，要养成在 Google、YouTube、ChatGPT 上搜索相关主题，并阅读权威书籍的习惯。

提示

**第 3 章的所有代码和文件均可从作者的 GitHub 页面获取。**

[`https://github.com/pynetauto/apress_pynetauto_ed2.0/tree/main/source_codes/ch03`](https://github.com/pynetauto/apress_pynetauto_ed2.0/tree/main/source_codes/ch03)

现在，让我们通过相关的示例，深入进行更多的 Python 实践。在第 2 章中，你学习了 Python 的基础知识，本章将提供额外的练习，为你进行网络自动化做好准备。请记住，练习得越多，你就会变得越熟练。

### 练习 3-1：将列表和元组合并为一个列表

| # | 练习 | 说明 |
| --- | --- | --- |
| ① | `>>> fruits = ['apple', 'orange', 'mango']`<br>`>>> vegetables = ('broccoli', 'potato', 'spinach')`<br>`>>> favorites = fruits + list(vegetables)`<br>`>>> print(favorites)`<br>`['apple', 'orange', 'mango', 'broccoli', 'potato', 'spinach']` | 创建一个列表变量和另一个元组变量。使用 `list()` 方法将元组转换为列表。最后，将列表和元组合并为一个列表。 |

### 练习 3-2：将 Python 用作计算器

| # | 练习 |
| --- | --- |
| ① | `>>> eigrp, ospf, rip = 90, 110, 120` `# 实际使用的路由协议距离`<br>`>>> path1, path2, path3 = 3, 6, 9`<br>`>>> admin_distance = (eigrp * path1) + (ospf * path2) + (rip * path3)`<br>`>>> print(admin_distance)`<br>`2010` |
|   | 将 Python 用作计算器来计算管理距离。 |

### 练习 3-3：进行一些基本的字符串 format() 练习

| # | 练习 |
| --- | --- |
| ① | `>>> name = 'Hugh'`<br>`>>> age = 18`<br>`>>> detail = 'His name is %s and he is %d.'`<br>`>>> print(detail %(name, age))`<br>`His name is Hugh and he is 18.` |
|   | 这是一个基本的字符串 (`%s`) 和数字 (`%d`) 格式化示例。 |
| ② | `>>> Name, age, height = 'Hugh', 18, 174.5`<br>`>>> detail = ('His name is {}, he is {} and {} cm tall.'.format(name, age, height))` `#1`<br>`>>> print(detail)` `#2`<br>`His name is Hugh, he is 18 and 174.5 cm tall. #3`<br>`>>> detail = ('His name is {0}, he is {1} and {2} cm tall.'.format(name, age, height))` `#4`<br>`>>> print(detail)`<br>`His name is Hugh, he is 18 and 174.5 cm tall.`<br>`>>> detail = ('His name is {name}, he is {age} and {height} cm tall.'.format(name='Joshua', age=20, height=178))`<br>`>>> print(detail)`<br>`His name is Joshua, he is 20 and 178 cm tall.`<br>`>>> detail = ('His name is {0}, he is {age} and {height} cm tall.'.format('Michael', age=14, height=170))`<br>`>>> print(detail)`<br>`His name is Michael, he is 14 and 170 cm tall.` |
|   | `#1. format() 示例：默认参数`<br>`#2. format() 示例：位置参数`<br>`#3. format() 示例：关键字参数`<br>`#4. format() 示例：混合参数` |
| ③ | `>>> person = {'height':174.5, 'name':'Hugh', 'age':18}`<br>`>>> print('{name} is {age} years old and {height} cm tall.'.format(**person))`<br>`Hugh is 18 years old and 174.5 cm tall.` |
|   | 这是一个 `str.format(**mapping)` 示例。这是 Python 中使用的参数解析示例，请特别注意示例中使用的两个星号。 |

### 练习 3-4：询问用户名

为准备练习 3-4，请确保已在计算机上安装了最新版本的 Microsoft Visual Studio Code（VSC）。此外，请下载并安装适用于 VSC 的 Python 插件，具体操作如下方提示所示。

提示

**安装 Microsoft Visual Studio Code 和 Python 插件**

步骤 1. 下载 Visual Studio Code 的 Windows 版本

[`https://code.visualstudio.com/download`](https://code.visualstudio.com/download)

步骤 2. 在计算机上安装 `VSCodeUserSetup-x64-1.81.0.exe` 或更高版本。你的软件版本可能有所不同。

步骤 3. 安装 Visual Studio Code 的 Python 扩展，如图 3-1 所示。

![](img/492721_2_En_3_Fig1_HTML.jpg)

一张来自 Microsoft 的 Python 扩展裁剪截图，包含描述、评分和安装按钮。

图 3-1

查找并安装 Python 插件

在 `C:\Python312\` 下创建一个名为“`ch03`”的新工作文件夹。在本章中，你将在此 `C:\Python312\ch03` 文件夹下进行所有涉及文件创建的练习。

打开 `C:\Python312\ch03` 文件夹，创建一个名为 `ex3_4.py` 的新 Python 代码文件，内容如下方练习 ① 所示。

![img/492721_2_En_3_Fig2_HTML.jpg](img/492721_2_En_3_Fig2_HTML.jpg)

一张窗口截图，左侧为资源管理器面板，右侧为选项卡面板。面板中 `ex3_4.py` 文件被高亮显示。选项卡面板中打开了该 py 文件，包含 4 行代码以及 `print` 和 `name` 函数。下方终端选项卡中高亮显示了 `name John`。

图 3-2

用户输入，感谢用户

| # | 练习 | 说明 |
| --- | --- | --- |
| ① | `# ex3_4.py`<br>`print('Please enter your name: ')`<br>`name = input()`<br>`print('Thank you, ', name)` | 创建一些 Python 代码，用于询问用户的姓名。你将以此为基础开发用户名和密码工具。在询问姓名时，你也会获得一些乐趣。 |
| ② | 如图 3-2 所示，点击右上角的运行图标。然后输入你的姓名并按回车键。输入姓名即可获得感谢。 |  |

### 练习 3-5：获取用户名：版本 1

编写代码，将其保存为 `ex3_5.py`，并在 Notepad++ 中运行代码（见图 3-3）。

![img/492721_2_En_3_Fig3_HTML.jpg](img/492721_2_En_3_Fig3_HTML.jpg)

一张窗口截图，左侧为资源管理器面板，右侧为选项卡面板。面板中有 2 个 py 文件。选项卡面板中打开了 `ex3_5.py` 文件，包含 2 行代码以及 `name` 和 `print` 函数。下方终端选项卡中高亮显示了 `name Chris`。

图 3-3

重构 Python 代码

| # | 练习 |
| --- | --- |
| ① | `name = input('Please enter your name: ')`<br>`print(f'Hi, {name}.')` |
|   | 重新审视 `ex3_4.py`，并在 `ex3_5.py` 中编写简化代码。代码行数减少了。在本练习中，你将学习如何将两行代码缩减为一行，并使用一种简化的格式化方法——f-string 方法。 |
| ② | 在 Visual Studio Code 上运行修改后的脚本。 |

### 练习 3-6：获取用户名：版本 2

![img/492721_2_En_3_Fig4_HTML.jpg](img/492721_2_En_3_Fig4_HTML.jpg)

一张窗口截图，左侧为资源管理器面板，右侧为选项卡面板。面板中 `ex3_6.py` 文件被高亮显示。选项卡面板中打开了该 py 文件，包含 9 行代码以及 `import`、`name`、`while` 等函数。下方终端选项卡中高亮显示了 `name John`。

图 3-4

用户输入，获取格式正确的输入

| # | 练习 | 说明 |
| --- | --- | --- |
| ① | `import re`<br>`name = input("Enter your name: ")`<br>`while True:`<br>    `while not re.match("^[a-zA-Z]+$", name):`<br>        `name = input("Enter your name: ")`<br>    `else:`<br>        `print(name)`<br>    `exit()` | 以 `ex3_5.py` 为基础，创建一个简单的 Python 应用程序，用于询问某人的姓名并附带一些要求。为方便起见，将此文件命名为 `ex3_6.py`。你导入了 Python 内置的 `re`（正则表达式）模块，以强制用户提供以字母开头且仅包含字母的姓名。`^[a-zA-Z]+$` 表示任何以字母开头、包含一个或多个字符并以字母结尾的字符。因此，你不能输入数字或特殊字符作为姓名。如果用户不遵守此规则，脚本会持续询问，直到用户提供符合预期的响应。一旦收到正确的响应，就会打印姓名，用户退出应用程序。你将在第 9 章中了解更多关于正则表达式的知识。整章内容专门用于学习正则表达式以及如何使用 `re` 模块。脚本编写本质上就是数据处理。你必须掌握正则表达式并克服对它的恐惧，才能成为自信的编程工程师。 |
| ② | 运行并测试改进后的 Python 代码，如图 3-4 所示。你必须输入正确的数据类型和格式才能打印姓名。 |  |

### 练习 3-7：获取用户名：版本 3

在 Visual Studio Code 中输入代码，并将文件保存为 `ex3_7.py`。如图 3-5 所示运行代码。

![img/492721_2_En_3_Fig5_HTML.jpg](img/492721_2_En_3_Fig5_HTML.jpg)

一张窗口截图，左侧为资源管理器面板，右侧为选项卡面板。面板中 `ex3_7.py` 文件被高亮显示。选项卡面板中打开了该 py 文件，包含 12 行代码以及 `import`、`def`、`name`、`else` 等函数。下方终端选项卡中高亮显示了 `name Anthony`。

图 3-5

用户输入，将获取用户名的脚本封装成函数

| # | 练习 | 说明 |
| --- | --- | --- |
| ① | `import re`<br>`def get_name():`<br>    `name = input("Enter your name: ")`<br>    `while True:`<br>        `while not re.match("^[a-zA-Z]+$", name):`<br>            `name = input("Enter your name: ")`<br>        `else:`<br>            `print(name)`<br>            `exit()`<br>`get_name()` | 创建 `ex3_7.py` 脚本并运行，以学习如何基于 `ex3_6.py` 创建一个函数并将其转换为函数。最后一条语句 `get_name()` 将触发脚本运行。这与 `ex3_6.py` 是同一个脚本，但我已将其转换为函数，以便你理解重复利用的过程。 |
| ② | 完成代码编写后运行脚本，如图 3-5 所示。你刚刚学习了如何将代码转换为函数并运行它。 |  |

### 练习 3-8：导入并使用自定义模块

打开 Windows 命令行提示符，导航到包含 `ex3_7.py` 文件的文件夹。在我的例子中，该文件夹名为 `C:\Python312\ch03>`。使用 `cd C:\Python312\ch03>` 命令。运行“`python`”并将 `ex3_7.py` 作为模块导入，它将提示你输入姓名。

| # | 练习 |
| --- | --- |
| ① | `C:\Users\brend>`<br>`cd C:\Python312\ch03`<br>`C:\Python312\ch03>`<br>`python`<br>`Python 3.12.0a7 (tags/v3.12.0a7:b861ba4, Apr  4 2023, 16:33:41) [MSC v.1934 64 bit (AMD64)] on win32`<br>`Type "help", "copyright", "credits" or "license" for more information.`<br>`>>>` `import ex3_7.py`<br>`Enter your name:` `Tim`<br>`Tim` |
|   | 如果在 Python 安装过程中选择了“将 Python 3.12.0a7 添加到 PATH”，你应该能够将 Python 脚本作为模块调用，并在 Windows 操作系统的任何位置运行它。你刚刚学习了如何在 Python 解释器中将 Python 作为模块导入。 |

### 练习 3-9：使用逗号在字符串间添加空格并测试方法速度

| # | 练习 |
| --- | --- |
| ① | `>>>` `print('Around' + 'the' + 'World' + 'in' + '100' + 'days.')`<br>`AoundtheWorldin100days. # 默认情况下，使用 '+' 时不会添加空格`<br>`>>>` `print('Around ' + 'the ' + 'World ' + 'in ' + '100 ' + 'days.')` `# 手动在单词间输入空格`<br>`Around the World in 100 days.`<br>`>>>` `print('Around', 'the', 'World', 'in', '100', 'days.')`<br>`Around the World in 100 days. # 自动添加空格` |
|   | 练习前面的练习并比较输出结果。注意，在前面的练习中使用了逗号，输出结果会在字符串之间添加空格。 |

### 练习 3-9：字符串拼接方法

| # | 练习 | 说明 |
| --- | --- | --- |
| ② | `# 方法 1：字符串拼接`<br>`>>> print('Around ' + 'the ' + 'World ' + 'in ' + '100 ' + 'days.')`<br>`Around the World in 100 days.`<br><br>`# 方法 2：字符串格式化`<br>`>>> Print('{} {} {} {} {} {}'.format('Around', 'the', 'World', 'in', '100', 'days.'))`<br>`Around the World in 100 days.`<br><br>`# 方法 3：字符串连接`<br>`>>> print(' '.join(['Around', 'the', 'World', 'in', '100', 'days.']))`<br>`Around the World in 100 days.`<br><br>`# 方法 4：f-字符串`<br>`>>> print(f"{'Around'} {'the'} {'World'} {'in'} {'100'} {'days.'}")`<br>`Around the World in 100 days.`<br><br>`# 方法 5：带空格的字符串字面量`<br>`>>> print('Around the World in 100 days.')`<br>`Around the World in 100 days.` | 这些方法实现了相同的输出，但它们使用了不同的方法来在 Python 3 中拼接/格式化带空格的字符串。 |
| ③ | 你是否好奇每种方法的执行时间？创建一个新的 Python 文件并将其命名为 `ex3_9_speed_test.py`。使用内置的 `timeit` 模块，这段代码将比较前面任务中各种方法的执行时间。提示：以下代码可从作者的 GitHub 页面获取。下载该文件并使用它来节省时间。<br><br>```python<br>import timeit<br><br># 方法 1：字符串拼接<br>method1_time = timeit.timeit("'Around ' + 'the ' + 'World ' + 'in ' + '100 ' + 'days.'", number=1000000)<br><br># 方法 2：字符串格式化<br>method2_time = timeit.timeit("('{} {} {} {} {} {}'.format('Around', 'the', 'World', 'in', '100', 'days.'))", number=1000000)<br><br># 方法 3：字符串连接<br>method3_time = timeit.timeit("' '.join(['Around', 'the', 'World', 'in', '100', 'days.'])", number=1000000)<br><br># 方法 4：f-字符串<br>method4_time = timeit.timeit("'Around' + ' the' + ' World' + ' in' + ' 100' + ' days.'", number=1000000)<br><br># 方法 5：带空格的字符串字面量<br>method5_time = timeit.timeit("'Around the World in 100 days.'", number=1000000)<br><br># 以微秒为单位打印执行时间<br>print("方法 1 时间:", method1_time * 1e6, "微秒")<br>print("方法 2 时间:", method2_time * 1e6, "微秒")<br>print("方法 3 时间:", method3_time * 1e6, "微秒")<br>print("方法 4 时间:", method4_time * 1e6, "微秒")<br>print("方法 5 时间:", method5_time * 1e6, "微秒")<br>``` | 在你的计算机上运行速度测试应用程序，输出结果应类似于以下示例。虽然编写代码没有绝对的对错之分，但 Python 中的某些方法可能比其他方法执行得更快或更慢。<br><br>```<br>C:\Python312\ch03>python ex3_9_speed_test.py<br>方法 1 时间: 59652.2000269033 微秒<br>方法 2 时间: 711086.3999696448 微秒 # 过于复杂，因此最慢<br>方法 3 时间: 200708.79999548197 微秒<br>方法 4 时间: 26748.99995326996 微秒<br>方法 5 时间: 15409.399988129735 微秒 # 最简单，因此最快<br>``` |

### 练习 3-10：练习 if；if 和 else；以及 if、elif 和 else

| # | 练习 | 说明 |
| --- | --- | --- |
| ① | `>>> x = 3`<br>`>>> y = 5`<br>`>>> if x > y:`<br>`...     print('x 大于 y。')`<br>`...`<br>`>>> # 无输出，因为 if 语句为 False` | 你刚刚练习了 `if`；`if 和 else`；以及 `if`、`elif` 和 `else`。这些练习不言自明；Python 不需要太多解释，其入门门槛低于其他编程语言。 |
| ② | `>>> x = 3`<br>`>>> y = 5`<br>`>>> if x < y:`<br>`...     print('x 小于 y。')`<br>`...`<br>`x 小于 y。` # 打印输出，因为 if 语句为 True |
| ③ | `>>> x = 3`<br>`>>> y = 5`<br>`>>> if x >= y:`<br>`...     print('x 大于或等于 y。')`<br>`... else:`<br>`...     print('x 小于 y。')`<br>`...`<br>`x 小于 y。` # 打印 else 语句的输出 |
| ④ | `>>> x = 3`<br>`>>> y = 5`<br>`>>> z = 3`<br>`>>> if x < y > z:`<br>`...     print('y 大于 x 且大于 z。')`<br>`...`<br>`y 大于 x 且大于 z。` # 所有条件都满足 |
| ⑤ | `>>> x = 5`<br>`>>> y = 10`<br>`>>> if x < y:`<br>`...     print('x 小于 y。')`<br>`... elif x > y:`<br>`...     print('x 大于 y。')`<br>`... else:`<br>`...     print('x 等于 y。')`<br>`...`<br>`x 小于 y。` # 如果 if 语句满足条件 |

### 练习 3-11：练习使用 `end=' '` 的 `for ~ in range`

| # | 练习 |
| --- | --- |
| ① | `>>> for n in range (1, 11):`<br>`...         print(n)`<br>`...`<br>`1`<br>`2`<br>`[...为简洁起见省略]`<br>`9`<br>`10`<br><br>`>>> for n in range (1, 11):`<br>`...     print(n, end='')`<br>`...`<br>`12345678910`<br><br>`>>> for n in range (1, 11):`<br>`...     print(n, end=' ')` # 添加空格并水平打印<br>`...`<br>`1 2 3 4 5 6 7 8 9 10`<br><br>`>>> for n in range (1, 11):`<br>`...     print(n, end=',')` # 在输出之间添加逗号<br>`...`<br>`1,2,3,4,5,6,7,8,9,10,`<br><br>`>>> for n in range (1, 11):`<br>`...     print(n, end='/')` # 添加正斜杠<br>`...`<br>`1/2/3/4/5/6/7/8/9/10/`<br><br>`>>> for n in range (1, 11):`<br>`...     print(n, end='&#124;')` # 添加竖线（垂直条）<br>`...`<br>`1&#124;2&#124;3&#124;4&#124;5&#124;6&#124;7&#124;8&#124;9&#124;10&#124;` |
|   | 练习每个带有 `end=` 的 `for ~ in range` 语句，并比较输出结果的变化。 |

### 练习 3-12：练习 `for ~ in range`

| # | 练习 |
| --- | --- |
| ① | `>>> for n in range (2, 11):`<br>`...     print(("创建 VLAN") + str(n))`<br>`...`<br>`创建 VLAN2 创建 VLAN3 创建 VLAN4 创建 VLAN5 创建 VLAN6 创建 VLAN7 创建 VLAN8 创建 VLAN9 创建 VLAN10` |

### 练习 3-13：练习 `for line in ~`

| # | 练习 | 说明 |
| --- | --- | --- |
| ① | `>>>` `txt1 = "回头见，短吻鳄"`<br>`>>>` `for line in txt1:`<br>`...`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`print(line)`<br>`...`<br>`回`<br>`头`<br>`*[...为简洁起见省略]*<br>`鳄`<br>`>>>` `txt1 = "回头见，短吻鳄"`<br>`>>>` `for line in txt1:`<br>`...`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`print(line, end='')`<br>`...`<br>`回头见，短吻鳄` | 对于字符串，你可以使用 `for line in ~` 方法，并且你会得到与数字使用 `for n in range()` 方法相同的效果。 |

### 练习 3-14：使用 `split()` 方法

| # | 练习 | 说明 |
| --- | --- | --- |
| ① | `>>>` `txt1 = "回头见，短吻鳄"`<br>`>>>` `print(txt1.split())` `# 在每个空白处分割`<br>`['回头见，短吻鳄']`<br>`>>>` `print(txt1.split( ))` `# 同上`<br>`['回头见，短吻鳄']`<br>`>>>` `print(txt1.split('见', 1))`<br>`['回头', '，短吻鳄']` `# 在第一个 '见' 实例处分割`<br>`>>>` `txt2 = (txt1.split('见', 1))`<br>`>>>` `print(txt2[0])` `# 你只想提取字符 '回'`<br>`回`<br>`>>>` `txt3 = (txt1.split('鳄', 3))`<br>`>>>` `print(txt3)` `# 在每个 '鳄' 处分割，三次`<br>`['回头见，短', '']`<br>`>>>` `print(txt3[1])` `# 你只想提取第一个字符 ''` | 当与正则表达式一起使用时，充分练习字符串索引和切片将成为强大的工具。不幸的是，要成为一名优秀的程序员，你必须熟悉通用的数据处理：数据收集、数据处理和数据流控制。 |

### 练习 3-15：练习 `lstrip()`、`rstrip()`、`strip()`、`upper()`、`lower()`、`title()` 和 `capitalize()` 方法

| # | 练习 |
| --- | --- |
| ① | `>>>` `australia = ' terra australis incognita '`<br>`>>>` `print(australia.title())` `# title() 方法将首字母大写`<br>`Terra Australis Incognita`<br>`>>>` `print(australia.rstrip().upper())` `# upper() 用于大写转换`<br>`TERRA AUSTRALIS INCOGNITA`<br>`>>>` `x = (australia.lstrip().lower())` `# lower() 用于小写转换`<br>`>>>` `print(x.capitalize())` `# capitalize() 仅将首字母大写`<br>`Terra australis incognita`<br>`>>>` `print(australia.strip().upper())` `# strip() 移除左右两端的空白字符`<br>`TERRA AUSTRALIS INCOGNITA` |

你刚刚完成了大写、小写和去除空白方法的练习。你能想到一些有趣且与你相关的单词来练习吗？通过更换单词使其对你更有意义，为你的练习增添一些乐趣。

### 练习 3-16：创建文件并以四种不同方式读取

| # | 练习 | 说明 |
| --- | --- | --- |
| ① | `>>>` `with open('test123.txt', 'w') as f:`<br>`...`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`f.write('This is line 1.\nThis is line 2.\nThis is line 3.\n')`<br>`...`<br>`48` | 以 `w` 模式创建 `test123.txt` 并写入内容。 |
| ② | `>>>` `with open('test123.txt', 'r') as f:`<br>`...`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`lines = f.readlines()`<br>`...`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`print(lines)`<br>`...`<br>`['This is line 1.\n', 'This is line 2.\n', 'This is line 3.\n']` | 这是使用 `with open` 方法和 `readlines()` 的示例。 |
| ③ | `>>>` `with open('test123.txt', 'r') as f:`<br>`...`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`lines = list(f)`<br>`...`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`print(lines)`<br>`...`<br>`['This is line 1.\n', 'This is line 2.\n', 'This is line 3.\n']` | 这是使用 `with open` 方法和 `list()` 的示例。 |
| ④ | `>>>` `f = open('test123.txt', 'r')`<br>`>>>` `lines = f.readlines()`<br>`>>>` `print(lines)`<br>`['This is line 1.\n', 'This is line 2.\n', 'This is line 3.\n']`<br>`>>>` `f.close()` | 这是一个简单的 `open()` 方法和 `readlines()` 的示例。使用后务必关闭文件。 |
| ⑤ | `>>>` `f = open('test123.txt', 'r')`<br>`>>>` `lines = list(f)`<br>`>>>` `print(lines)`<br>`['This is line 1.\n', 'This is line 2.\n', 'This is line 3.\n']`<br>`>>>` `f.close()` | 这是一个简单的 `open()` 方法和 `list()` 的示例。确保执行 `f.close()` 来关闭文件。 |

### 练习 3-17：读取和输出文件以获得更详细的理解

| # | 练习 | 说明 |
| --- | --- | --- |
| ① | `>>>` `with open('test123.txt', 'w') as f:`<br>`...`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`f.write(' this is a lower casing line.\n')`<br>`...`<br>`33`<br>`>>>` `with open('test123.txt', 'r') as f:`<br>`...`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`print(f.read())`<br>`...`<br>`this is a lower casing line.` | 创建一个新的 `test123.txt` 文件。由于文件以 `w` 模式打开，它将覆盖在练习 3-16 中创建的文件。按照本书所示的方式写入文件。 |
| ② | `>>>` `with open('test123.txt', 'a') as f:`<br>`...`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`f.write('THIS IS AN UPPER CASING LINE. \nThisIsACamelCasingLine.\n')`<br>`...`<br>`58` | 你可以以 `a` 模式向文件写入更多内容。 |
| ③ | `>>>` `with open('test123.txt', 'r') as f:`<br>`...`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`print(f.read())`<br>`...`<br>`this is a lower casing line. THIS IS AN UPPER CASING LINE.`<br>`ThisIsACamelCasingLine.`<br>`>>>` `with open('test123.txt', 'r') as f:`<br>`...`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`print(f.readline())`<br>`...`<br>`this is a lower casing line`<br>`.`<br>`>>>` `with open('test123.txt', 'r') as f:`<br>`...`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`print(f.readlines())`<br>`...`<br>`[' this is a lower casing line. \n', 'THIS IS AN UPPER CASING LINE .\n', 'ThisIsACamelCasingLine.\n']` | 尝试使用三种不同的模式进行读取和打印：`read()`、`readline()` 和 `readlines()`。你看出区别了吗？ |

### 练习 3-18：使用 `getpass()` 模块和用户输入

对于此练习，请打开 Python IDLE（解释器）来编写代码。

| # | 练习 | 说明 |
| --- | --- | --- |
| ① | `>>>` `import getpass`<br>`>>>` `def get_pwd():`<br>`...`     `username = input('Enter username : ')`<br>`...`     `password = getpass.getpass()`<br>`...`     `print(username, password)`<br>`...`<br>`>>>` `get_pwd()`<br>`Enter username :` `admin`<br>`Password:` **************<br>`admin mypassword` | 使用 `import` 加载 `getpass` 库。使用 `def` 将你的密码更改封装成一个函数。然后使用 `input()` 函数询问用户名；接着使用 `getpass.getpass()` 模块询问用户密码。输入密码时，`getpass()` 模块会将其隐藏。仅出于测试目的，我打印出了用户名和密码。在创建针对网络设备的 SSH 和 Telnet 登录请求时，`getpass()` 模块非常有用。 |

### 练习 3-19：理解编码与解码的区别

| # | 练习 | 说明 |
| --- | --- | --- |
| ① | `>>>` `text_1 = 'Network Automation'`<br>`>>>` `print(text_1)`<br>`Network Automation`<br>`>>>` `byte_1 = text_1.encode()`<br>`>>>` `print(byte_1)`<br>`b'Network Automation '` | 计算机以比特（0 和 1）进行通信，并以字节处理文件。但我们人类希望以纯文本与机器通信，因此需要编码和解码。这是一个将字符串转换为字节的简单练习。你将在第 [13](https://doi.org/10.1007/979-8-8688-0146-4_13) 章的 Telnet Python 实验室练习中看到它的实际应用。请特别留意这个练习。 |
| ② | `>>>` `byte_2 = b'Mission completed.'`<br>`>>>` `print(byte_2)`<br>`b'Mission completed. '`<br>`>>>` `text_2 = byte_2.decode()`<br>`>>>` `print(text_2)`<br>`Mission completed.` | 在 Python 3 中，所有字符串都被识别为 Unicode，必须使用 `decode()` 方法来转换字节（即计算机理解的二进制流数据）。在路由器、交换机等设备上执行命令时，要警惕字节与字符串之间的转换，以避免代码执行错误。 |

### 练习 3-20：使用 `csv` 模块在 Python 中处理 CSV 文件

| # | 练习 |
| --- | --- |
| ① | ```python
# 使用以下信息创建一个名为 ex3_20.py 的文件，并将其保存到 ‘C:\Python312\ch03’ 文件夹。
# ex3_20.py
import csv
with open ('C://Python312//ch03//2020_router_purchase.csv', 'w', newline='') as csvfile:
    filewriter = csv.writer (csvfile, delimiter = ',', quotechar = '&#124;', quoting = csv.QUOTE_MINIMAL)
    filewriter.writerow (['Site', 'Router_Type', 'IOS_Image', 'No_of_routers', 'Unit_price($)', 'Purchase_Date'])
    filewriter.writerow(['NYNY', 'ISR4351/K9', 'isr4300-universalk9.16.09.05.SPA.bin', 4, '$ 9100.00', '1-Mar-20'])
    filewriter.writerow(['LACA', 'ISR4331/K9', 'isr4300-universalk9.16.09.05.SPA.bin', 2, '$ 5162.00', '1-Mar- 20'])
    filewriter.writerow(['LDUK', 'ISR4321/K9', 'isr4300-universalk9.16.09.05.SPA.bin', 1, '$ 2370.00', '3-Apr- 20'])
    filewriter.writerow(['HKCN', 'ISR4331/K9', 'isr4300-universalk9.16.09.05.SPA.bin', 2, '$ 5162.00', '17-Apr-20'])
    filewriter.writerow(['TKJP', 'ISR4351/K9', 'isr4300-universalk9.16.09.05.SPA.bin', 1, '$ 9100.00', '15-May-20'])
    filewriter.writerow(['MHGM', 'ISR4331/K9', 'isr4300-universalk9.16.09.05.SPA.bin', 2, '$ 5162.00', '30-Jun-20'])
``` |
|   | 使用这些信息创建一个名为 `ex3_20.py` 的新代码文件。该文件需要保存在 `C:\Python312\ch03` 文件夹中。 |
| ② | 在 Microsoft Visual Studio Code 中打开 `ex3_20.py` 文件并运行代码，以创建你的 CSV 文件（参见图 3-6）。![](img/492721_2_En_3_Fig6_HTML.jpg)一个窗口的截图，左侧是资源管理器面板，右侧是选项卡窗格。面板中高亮显示了 ex3_20.py 文件。窗格中打开了该 py 文件的选项卡，其中包含一个 12 行代码，以及 import、with open、filewriter 等函数。下方是终端选项卡。图 3-6 在 Windows PowerShell 上运行 CSV 脚本以创建 Excel 文件 |
|   | 当你在 Visual Studio Code 中运行 `ex3_20.py` 时，它会在同一文件夹中创建一个名为 `2020_router_purchase.csv` 的 CSV 文件。 |
| ③ | 使用 Microsoft Excel 打开该文件并检查新创建的文件。它应该类似于图 3-7。![](img/492721_2_En_3_Fig7_HTML.jpg)一个 Excel 表格的截图，包含站点、路由器类型、IOS 镜像、路由器数量、单价（$）和购买日期等列，共有 7 行数据。图 3-7 在 Excel 中检查 2020_router_purchase.csv |
|   | 在 Microsoft Excel 中打开新创建的 `2020_router_purchase.csv` 文件进行检查。 |

### 对于 Windows 用户，请从命令行提示符打开 Python 解释器并运行以下命令。

```
C:\Python312\ch03>python
Python 3.12.0a7 (tags/v3.12.0a7:b861ba4, Apr  4 2023, 16:33:41) [MSC v.1934 64 bit (AMD64)] on win32
Type "help", "copyright", "credits" or "license" for more information.
>>> f = open('C://Python312//ch03//2020_router_purchase.csv', 'r')
>>> f
<_io.TextIOWrapper name='C://Python312//ch03//2020_router_purchase.csv' mode="r" encoding="cp1252">
```

对于 Linux 用户（可选）：

```
>>> f = open ('2020_router_purchase.csv', 'r')
>>> f
<_io.TextIOWrapper name = ''2020_router_purchase.csv' mode = 'r' encoding = 'UTF-8'>
```

如果你打开并读取该文件，你会发现 Windows 创建的文件将使用 `cp1252` 编码，而在 Linux 上，`UTF-8` 编码将作为默认解码方法。

```
>>> f = open('C://Python312//ch03//2020_router_purchase.csv', 'r')
>>> routers = f.read()
>>> routers
'Site,Router_Type,IOS_Image,No_of_routers,Unit_price($),Purchase_Date\nNYNY,ISR4351/K9,isr4300-universalk9.16.09.05.SPA.bin,4,$ 9100.00,1-Mar-20\nLACA,ISR4331/K9,isr4300-universalk9.16.09.05.SPA.bin,2,$ 5162.00,1-Mar- 20\nLDUK,ISR4321/K9,isr4300-universalk9.16.09.05.SPA.bin,1,$ 2370.00,3-Apr- 20\nHKCN,ISR4331/K9,isr4300-universalk9.16.09.05.SPA.bin,2,$ 5162.00,17-Apr-20\nTKJP,ISR4351/K9,isr4300-universalk9.16.09.05.SPA.bin,1,$ 9100.00,15-May-20\nMHGM,ISR4331/K9,isr4300-universalk9.16.09.05.SPA.bin,2,$ 5162.00,30-Jun-20\n'
>>> print(routers)
Site,Router_Type,IOS_Image,No_of_routers,Unit_price($),Purchase_Date
NYNY,ISR4351/K9,isr4300-universalk9.16.09.05.SPA.bin,4,$ 9100.00,1-Mar-20
LACA,ISR4331/K9,isr4300-universalk9.16.09.05.SPA.bin,2,$ 5162.00,1-Mar- 20
LDUK,ISR4321/K9,isr4300-universalk9.16.09.05.SPA.bin,1,$ 2370.00,3-Apr- 20
HKCN,ISR4331/K9,isr4300-universalk9.16.09.05.SPA.bin,2,$ 5162.00,17-Apr-20
TKJP,ISR4351/K9,isr4300-universalk9.16.09.05.SPA.bin,1,$ 9100.00,15-May-20
MHGM,ISR4331/K9,isr4300-universalk9.16.09.05.SPA.bin,2,$ 5162.00,30-Jun-20
>>> f.close ()
```

使用 `read()` 读取文件。内容是一个长字符串数据。如果使用 `print()`，换行符将显示为单独的行，这样更容易阅读。

```
>>> with open('C://Python312//ch03//2020_router_purchase.csv', 'r') as f:
...     routers = f.readlines()
...     for router in routers:
...         print(router, end=(" "))
...
Site,Router_Type,IOS_Image,No_of_routers,Unit_price($),Purchase_Date
NYNY,ISR4351/K9,isr4300-universalk9.16.09.05.SPA.bin,4,$ 9100.00,1-Mar-20
LACA,ISR4331/K9,isr4300-universalk9.16.09.05.SPA.bin,2,$ 5162.00,1-Mar- 20
LDUK,ISR4321/K9,isr4300-universalk9.16.09.05.SPA.bin,1,$ 2370.00,3-Apr- 20
HKCN,ISR4331/K9,isr4300-universalk9.16.09.05.SPA.bin,2,$ 5162.00,17-Apr-20
TKJP,ISR4351/K9,isr4300-universalk9.16.09.05.SPA.bin,1,$ 9100.00,15-May-20
MHGM,ISR4331/K9,isr4300-universalk9.16.09.05.SPA.bin,2,$ 5162.00,30-Jun-20
```

如果你不想被结尾的 `f.close()` 语句所困扰，也可以使用 `with open` 命令来打开并读取文件。此示例使用 `f.readlines()` 方法分别读取每一行，然后使用 `for` 循环逐行调用 CSV 文件中的内容。请花些时间仔细研究 `read()`、`readlines()` 和 `readline()` 方法之间的区别。

### 练习 3-21：输出一个 CSV 文件

```
>>> f = open('C://Python312//ch03//2020_router_purchase.csv', 'r')
>>> for line in f:
...     print(line.strip())
...
Site,Router_Type,IOS_Image,No_of_routers,Unit_price($),Purchase_Date NYNY,ISR4351/K9,isr4300-universalk9.16.09.05.SPA.bin,4,$ 9100.00,1-Mar-20 LACA,ISR4331/K9,isr4300-universalk9.16.09.05.SPA.bin,2,$ 5162.00,1-Mar-20 LDUK,ISR4321/K9,isr4300-universalk9.16.09.05.SPA.bin,1,$ 2370.00,3-Apr-20 HKCN,ISR4331/K9,isr4300-universalk9.16.09.05.SPA.bin,2,$ 5162.00,17 -Apr-20
TKJP,ISR4351/K9,isr4300-universalk9.16.09.05.SPA.bin,1,$ 9100.00,15 -May-20
MHGM,ISR4331/K9,isr4300-universalk9.16.09.05.SPA.bin,2,$ 5162.00,30 -Jun-20
>>> f.close()
```

与普通文本文件一样，你可以使用 `for` 循环方法逐行读取并打印每一行。确保使用 `strip()` 方法移除任何前导或尾随的空白字符、换行符或制表符。

### 练习 3-22：从 CSV 文件中查找 Cisco ISR 4331 路由器的价格

| ① | `>>>` `f = open('C://Python312//ch03//2020_router_purchase.csv', 'r')` `>>>` `x = f.read().split('\n')` `#1` `>>>` `x` `['Site,Router_Type,IOS_Image,No_of_routers,Unit_price($),Purchase_Date', 'NYNY,ISR4351/K9,isr4300- universalk9.16.09.05.SPA.bin,4,$ 9100.00,1-Mar-20', 'LACA,ISR4331/K9,isr4300- universalk9.16.09.05.SPA.bin,2,$ 5162.00,1-Mar-20', 'LDUK,ISR4321/K9,isr4300- universalk9.16.09.05.SPA.bin,1,$ 2370.00,3-Apr-20', #2 'HKCN,ISR4331/K9,isr4300- universalk9.16.09.05.SPA.bin,2,$ 5162.00,17 -Apr-20', 'TKJP,ISR4351/K9,isr4300- universalk9.16.09.05.SPA.bin,1,$ 9100.00,15 -May-20', #3 'MHGM,ISR4331/K9,isr4300- universalk9.16.09.05.SPA.bin,2,$ 5162.00,30 -Jun-20', '']` `` `>>>` `y = x[2]` `#4` `>>>` `y` `#5` `'LACA,ISR4331/K9,isr4300-universalk9.16.09.05.SPA.bin,2,$ 5162.00,1-Mar-20'` `` `>>>` `z = y.split(',')` `>>>` `z` `['LACA', 'ISR4331/K9', 'isr4300-universalk9.16.09.05.SPA.bin', '2', '$ 5162.00', '1-Mar-20']` `` `>>>` `price_4331 = z[4]` `>>>` `print(price_4331)` `$ 5162.00` |

|   | 在此示例中，你练习了从 CSV 文件读取数据并提取特定信息。#1\. `read().split()` 方法读取文件，分割项目，并将每行的项目保存到一个列表中。#2\. `x` 的索引 2 被赋值给变量 `y`。#3\. 再次使用 `split()` 将字符串分割成一个列表。该列表被赋值给变量 `z`。#4\. `z` 的第五个元素（即索引 4）被赋值给名为 `price_4331` 的变量。#5\. Cisco 4331 的价格被打印在屏幕上。 |

### 练习 3-23：计算路由器采购总成本：不使用模块

在你的 Visual Studio Code 中创建 `ex3_23.py`。

| # | 练习 |

| --- | --- |

| ① | `# ex3_23.py` `total = 0.0` `with open ('C://Python312//ch03//2020_router_purchase.csv', 'r') as f:`     `headers = next (f)`     `for line in f:`         `line = line.strip ()`         `devices = line.split (',')`         `devices[4] = devices[4] .strip ('$')`         `devices[4] = float (devices[4])`         `devices[3] = int (devices[3])`         `total += devices[3] * devices[4]`         `print('Total cost: $', total)` |

|   | 使用练习 3-23 中学到的方法，创建一个名为 `ex3_23.py` 的程序来计算路由器的总成本。将总和的初始值设为 0.0 美元。使用列表中的索引 3 和 4 来计算路由器采购的总花费。为避免计算过程中可能出现的错误，使用 `header=next(f)` 跳过第一行的标题信息。进行分割、去除空白字符以及各种数据类型之间的转换。将脚本保存在 `Document` 文件夹中，并确保根据你的电脑设置更改文件路径。 |

| ② | `C:\Python312\ch03>` `python ex3_23.py` `Total cost: $ 78842.0` |

|   | 运行 Python 应用程序以计算路由器采购的总成本。你也可以选择在 Visual Studio Code 中运行。根据脚本，总成本为 78,842 美元。这些练习看似繁琐且毫无意义，但在处理有意义的数据和开发实际工作应用程序时会变得非常有用。 |

### 练习 3-24：使用 csv 模块计算路由器采购总成本

| # | 练习 |

| --- | --- |

| ① | `# ex3_24.py` `import csv` `# 使用 csv 模块` `total = 0.0` `with open ('C://Python312//ch03//2020_router_purchase.csv') as f:`     `rows = csv.reader (f)`     `headers = next (rows)`     `for row in rows` `:`         `row [4] = row [4].strip ('$')`         `row [4] = float(row [4])`         `row [3] = int(row [3])`         `total += row[3] * row[4]` `print('Total cost: $', total)` |

|   | 我使用 Python 内置的 `csv` 模块重新创建了相同的应用程序。首先，导入 `csv` 模块，然后遵循相同的去除空白字符和数据类型转换过程。编程界有句名言：“杀鱼的方法不止一种。” |

| ② | `C:\Python312\ch03>` `python ex3_24.py` `Total cost: $ 78842.0` |

|   | 运行新代码，但总成本将保持不变。你也可以选择在 Visual Studio Code 中运行 Python 代码。 |

### 练习 3-25：转换 dd-mmm-yy 格式并计算天数差，再转换为年数差

在网络工作中，你会注意到不同供应商的软件中日期和时间格式各不相同。Cisco 路由器和交换机的日期格式就是一个很好的例子。当我处理从实际 Cisco IOS 软件中收集的数据时，我不得不花一个小时来转换和处理特定格式的 Cisco IOS 发布日期，并计算出该 IOS 镜像自发布以来已经使用了多久。这个练习来自一个真实的生产示例脚本。以下是给定的 IOS 发布日期格式：12-Jul-17。

目标是处理和转换日期为正确的格式，以便 Python 能够计算出 IOS 自发布以来已经使用了多久。请注意，你的日期会与本示例中给出的结果不同，因为它使用 `today()` 作为计算日期。首先按照示例 ① 进行操作，然后继续执行迭代示例 ②。

| # | 练习 |

| --- | --- |

| ① | `# 在 Python IDLE 中跟随此练习` `>>>` `from datetime import datetime` `#1` `>>>` `IOS_rel_date = '12-Jul-17'` `#2` `>>>` `x = IOS_rel_date.replace('-', ' ')` `#3` `>>>` `y = datetime.strptime(x, '%d %b %y')` `#4` `>>>` `y` `#5` `datetime.datetime(2017, 7, 12, 0, 0)` `#6` `>>>` `y_day = y.date()` `#7` `>>>` `datetime.today()` `#8` `datetime.datetime(2023, 12, 22, 11, 34, 11, 903372)` `#9` `>>>` `datetime.today().date()` `#10` `datetime.date(2023, 12, 22)` `#11` `>>>` `t_day = datetime.today().date()` `#12` `>>>` `delta = t_day - y_day` `#13` `>>>` `print(delta.days)` `#14` `2354` `>>>` `years = round(((delta.days)/365), 2)` `#15` `>>>` `years` `#16` `6.45` |

# 从 `datetime` 库中导入 `datetime` 模块。你需要这个库来完成挑战。

# 将 iOS 发布日期作为字符串输入，开始此练习。

# 将 `-` 替换为空格。

# 使用 `datetime` 模块的 `strptime` 方法将 `x` 转换为正确的日期格式。`%d` 代表天数，`%b` 代表缩写的月份（如 JAN、Jun 和 Jul），`%y` 代表不带前两位数字的缩写年份。Python 的 `datetime` 模块期望日期采用特定格式，我们正尝试规范化格式以实现此目标。

# 现在输入 `y` 来检查当前格式。它有两个由逗号分隔的 0，分别代表小时和分钟。你需要去掉这两个零。

# 现在对 `y` 使用 `date()` 方法来丢弃小时和分钟信息。在应用之前先检查一下。这是解决此挑战一半所需的日期格式。你现在完成了 50%。

# 是时候处理今天的日期了。要找出自 iOS 发布以来的天数，你需要确定今天的日期，然后减去发布日期的天数。再次使用 `datetime()` 模块，这次使用 `today()`。

# 如果结果可以接受，则在末尾附加 `.date()` 以删除时间元素。这将返回正确格式的日期。

# 现在将 #9 中的对象赋值给一个名为 `t_day` 的变量。

# 两个日期之间的差值或差异是 `t_day` – `y_day`。

# 打印结果，它将返回以天为单位的差值。

# 现在将差值除以 365 天，将天数转换为年数。使用 `round()` 函数保留最后两位小数。这个练习将让你了解如何处理特定数据，在本例中是日期。

# 13 & 14. 找出差值并以天为单位打印。

# 15 & 16. 计算以年为单位的天数，并以年为单位打印该值。

## 示例 1 的重复和简化版本

```python
>>> from datetime import datetime
>>> x = IOS_rel_date.replace('-', ' ')
>>> y_day = (datetime.strptime(x, '%d %b %y')).date()
>>> t_day = datetime.today().date()
>>> delta = t_day - y_day
>>> years = round(((delta.days)/365), 2)
>>> print(years)
6.45
```

此示例是示例 1 的重复版本。我将一些函数压缩到一行中，以缩短转换过程。这只是数据处理的一个例子，还有许多其他方法可以进行相同的转换。但重要的是理解思考过程，以便你能将其应用到自己的情况中。最后，如果你有 10 分钟时间，请访问以下网站查看可用的 `strftime` 代码格式：[`https://strftime.org/`](https://strftime.org/)。

## 加深对 Python 函数的理解

在 Python 中，有四种类型的函数，每种都有不同的用途。在使用 Python 时，理解这些不同类型的函数至关重要，因为它们提供了广泛的工具和能力，可以简化和增强编程任务。让我们来探索一下：

1.  **内置函数** 已集成到 Python 中，无需任何额外设置即可直接使用。Python 自带丰富的内置函数库，提供各种功能来执行特定任务。

2.  **模块函数**（也称为模块）是包含 Python 定义和语句的文件。它们可以包含函数、变量、类等。开发者和公司创建模块来组织和捆绑相关功能，使其可用于各种项目和应用程序。通过导入模块，Python 用户可以访问并利用其功能。

3.  **用户自定义函数** 由用户或程序员自己定义，以满足特定需求。用户自定义函数允许开发者将一组操作封装到单个函数中，从而提高代码的可重用性和可维护性。

4.  **Lambda 函数**（匿名函数）是没有名称的小型临时函数。它们使用 `lambda` 关键字定义，通常用于不需要完整函数定义的简短任务。

## 练习 3-26：函数的结构

| # | 练习 | 解释 |
| --- | --- | --- |
| ① | `def function_name(argument):`<br>`    code_to_run`<br>`    return value` | 这是一个展示函数基本结构的示例。 |
| ② | `>>> def my_func():`<br>`...     print('Hello Skippy')`<br>`...`<br>`>>> my_func()`<br>`Hello Skippy` | 这是一个函数的示例，打印一行文本。 |
| ③ | `>>> def add(num1, num2):`<br>`...     return num1 + num2`<br>`...`<br>`>>> print(add(2, 3))`<br>`5` | 这是另一个函数示例，返回 `num1` 和 `num2` 的和。 |
| ④ | `>>> def all(num1, num2):`<br>`...     return num1 + num2, num1 - num2, num1 * num2, num1 / num2`<br>`...`<br>`>>> print(all(2, 3))`<br>`(5, -1, 6, 0.6666666666666666)` | 使用函数，你可以在此示例中一次执行多个任务。返回的结果是 `num1` 和 `num2` 的加法、减法、乘法和除法。 |

## 练习 3-27：带列表的随机模块

| # | 练习 | 解释 |
| --- | --- | --- |
| ① | `import module_name` | 有成千上万个预制的模块，这缩短了开发时间。要使用模块，请使用 `import` 命令。 |
| ② | `>>> import random`<br>`>>> animals = ['cat', 'dog', 'horse', 'pig']`<br>`>>> print(random.choice(animals))`<br>`'pig'` | 导入 `random` 模块，代码会从家养动物列表中随机打印一种动物。 |
| ③ | `>>> import random`<br>`>>> animals = ['cat', 'dog', 'horse', 'pig']`<br>`>>> print(random.sample(animals, 2))`<br>`['dog', 'horse']` | 当需要随机选择特定数量的项目时，使用 `sample` 方法。 |

## 练习 3-28：带数字的随机模块

| # | 练习 | 解释 |
| --- | --- | --- |
| ① | `>>> import random`<br>`>>> list = random.sample(range(1, 46), 6)`<br>`>>> print(list)`<br>`[32, 30, 29, 22, 10, 40]` | 提供的代码导入了 `random` 模块，并生成了一个名为 `list` 的列表，其中包含 1 到 45（含）范围内的六个随机且唯一的整数。使用 `random.sample()` 函数来实现这一点。它确保生成的列表中没有重复的数字。 |
| ② | `>>> def lotto():`<br>`...     list = random.sample(range(1, 46), 6)`<br>`...     print(list)`<br>`...`<br>`>>> lotto()`<br>`[32, 8, 21, 19, 44, 20]`<br>`>>> lotto()`<br>`[6, 26, 2, 7, 13, 37]` | 现在使用 `random.sample` 来获取你每周彩票的六个号码。 |

## 练习 3-29：`random.randint` 示例

| # | 练习 | 解释 |
| --- | --- | --- |
| ① | `import random`<br>`random.randint(first_num, last_num)` | `random.randint()` 函数接受两个参数 `first_num` 和 `last_num`，并返回指定范围内的一个随机整数，包括 `first_num` 和 `last_num`。 |
| ② | `>>> import random`<br>`>>> print(random.randint(5, 10))`<br>`5`<br>`>>> print(random.randint(5, 10))`<br>`8`<br>`...` | 如果你只想要第一个数和最后一个数之间的一个数字，可以使用 `random.randint`。 |

## 练习 3-30：使用随机模块玩强力球

在 Visual Studio Code 中，于 `C:\Python312\ch03` 文件夹下创建 `ex3_30.py` 文件，并包含以下代码。

| # | 练习 | 说明 |
| --- | --- | --- |


## 代码示例与运行

| ① | `#ex3_30.py` `import random` `def powerball():` `    main_numbers = random.sample(range(1, 36), 5)` `    pb_number = random.randint(1, 20)` `    print("Main numbers:", main_numbers)` `    print("PowerBall number:", pb_number)` `powerball()` | 此代码可用于玩强力球彩票。它导入了 `random` 模块，定义了一个名为 `powerball()` 的函数，然后使用 `random.sample()` 从 1 到 35 中生成五个随机且唯一的主号码。它还使用 `random.randint()` 从 1 到 21 中生成一个随机的强力球号码。 |

| ② | `C:\Python312\ch03>` `python ex3_30.py` `Main numbers: [3, 14, 35, 20, 7]` `PowerBall number: 11` `C:\Python312\ch03>` `python ex3_30.py` `Main numbers: [25, 1, 3, 32, 18]` `PowerBall number: 7` `...` | 反复运行此代码。你将得到五个随机的主号码和一个强力球号码。 |

如前所述，本章仅关注 Python 的基础和选择性主题，远非全面。为了进一步提升你的 Python 技能，我建议探索其他更深入讲解此处所涉主题的基础 Python 书籍和学习资料。完成这些基础 Python 练习后，你现在已为 Python 网络自动化做好了充分准备。但请记住，更高级的主题将在后续章节中等待着你。拥抱持续学习的旅程，这无疑将引领你更精通和掌握 Python 编程。

## 探索 Python 集成开发环境

完成本章后，你需要开始考虑用于 Python 代码开发的集成开发环境（IDE）。在文本编辑器中工作很直接，但也有其局限性。使用 IDE 并非强制要求，但随着你编写更复杂、更长的 Python 代码，在 Windows 上使用记事本、EditPlus 或 Notepad++，或在 Linux 上使用 vi、Emacs、Gedit 或 Nano 等文本编辑器时，你的编码效率会下降。IDE 提供了标准文本编辑器所不具备的许多功能。当你与团队成员协作时，文档的版本控制变得至关重要。许多组织使用 GitHub 或类似的基于云的 Git 应用程序（带云存储）作为其代码版本控制解决方案。不过，现阶段你无需担心版本控制。你必须先学会爬，才能走。因此，本书除本节外不再讨论此主题。你无需在本书中开始使用 IDE 应用程序，但你已经接触了 Microsoft Visual Studio Code，我鼓励你探索其他 IDE，找到最适合你编码风格的那一款。在企业级 Linux 系统上，你很少看到图形用户界面（GUI），因此这里只讨论兼容 Windows 的 IDE。MacOS 也有数量相当的 IDE 可供选择，但这超出了本书的范围。为了帮助你探索 Windows 上可用的各种 Python IDE，请参见表 3-1。尽管 Jupyter Notebook（Anaconda）不是 IDE，但也被列入表 3-1，以便为你提供另一条学习 Python 的途径。

### 表 3-1 Python IDE 和 Anaconda（Jupyter Notebook）

| 推荐 IDE | 优缺点及下载网址 |
| --- | --- |
| **PyCharm** | **优点**：功能丰富、直观的用户界面、支持跨平台、专为 Python 打造、免费的社区版、对初学者和专家都友好<br>**缺点**：专业版需付费<br>**网址**：[`https://www.jetbrains.com/pycharm-edu/`](https://www.jetbrains.com/pycharm-edu/)（教育版链接） |
| **Microsoft Visual Studio** | **优点**：对 Windows 友好、易于使用（尤其如果你是 Windows 用户）、功能丰富、社区版免费<br>**缺点**：界面启动可能较慢<br>**网址**：[`https://visualstudio.microsoft.com/vs/features/python/`](https://visualstudio.microsoft.com/vs/features/python/) |
| **Eclipse** | **优点**：支持多种编程语言、熟悉的用户界面、免费<br>**缺点**：依赖 JRE（JDK）、对初学者设置较复杂、较老的 IDE<br>**网址**：[`https://www.eclipse.org/downloads/packages/installer`](https://www.eclipse.org/downloads/packages/installer) |
| **Atom** | **优点**：由 GitHub 的 Electron 文本编辑器开发、支持跨平台和多种编程语言、通过扩展和插件实现功能丰富、应用程序编程接口（API）文档完善、免费、易于使用、轻量但功能强大<br>**缺点**：不如 PyCharm 直观；比 PyCharm 更接近文本编辑器<br>**网址**：[`https://sourceforge.net/projects/atom.mirror/files/latest/download`](https://sourceforge.net/projects/atom.mirror/files/latest/download) |
| **Sublime Text 3** | **优点**：流行的代码编辑器，拥有快速、稳定且成熟的用户界面；采用模块化方法，功能众多且可扩展<br>**缺点**：不如其他 IDE 功能全面；感觉仍更像文本编辑器而非 IDE；持续使用需购买许可证；无调试选项<br>**网址**：[`https://www.sublimetext.com/download`](https://www.sublimetext.com/download) |
| **Spyder** | **优点**：专为数据科学和科学计算量身定制、交互式控制台便于快速代码测试、变量浏览器便于轻松检查数据<br>**缺点**：处理大型数据集时资源密集、学习曲线比某些 IDE 陡峭、对非数据科学项目支持有限<br>**网址**：[`https://www.spyder-ide.org/`](https://www.spyder-ide.org/) |
| **Anaconda – Jupyter Notebook** | **优点**：对初学者友好、优秀的 Python 学习工具、基于 Web、被科学界用于数据分析<br>**缺点**：不是 IDE、基于 Web、系统资源占用高<br>**网址**：[`https://jupyter.org/install`](https://jupyter.org/install) |

## 总结

本章提供了比 Python 的 `print()` 函数和语法更实质的内容。它像一次试驾，让你一窥后续章节的内容。你通过探索新的 Python 模块、处理文件以及使用简单的 Python 代码处理数据，学习了更多 Python 基础知识。第 2 章和第 3 章为本书后续及第二部分的 Python 网络自动化实验奠定了坚实基础。如果你觉得某些练习有挑战性，别担心；请随意复习并重复练习两到三次。通过重复来巩固理解是很有益的。如果时间允许，我建议在进入第 11 章之前，将这两章的练习反复练习几次。第 4 章至第 6 章以及第 10 章专注于构建虚拟集成的 Python 网络自动化实验，首先从在 VMware Workstation Pro 上创建 Linux 服务器虚拟机开始。你将在第 4 章深入了解 VMware Workstation Pro 的基础知识和通用虚拟化技术。VMware Workstation 及其虚拟化技术将有助于构建一个全面的虚拟网络实验环境，充当连接虚拟机的粘合剂。我鼓励你完整阅读下一章，继续你的学习之旅。

## 故事时间 2：机器 vs. 人类，首次交锋

![img/492721_2_En_3_Fig8_HTML.jpg](img/492721_2_En_3_Fig8_HTML.jpg)

一张铁路隧道的图片，铁轨使用了不同的图像滤镜。

图 3-8 一条旧火车隧道（仅作示意）

根据历史记载和民间传说，大约在 19 世纪 70 年代，美国发生了一场重要的人机对抗。传奇故事中，一位名叫约翰·亨利的熟练铁路工人，挑战一台自动蒸汽钻孔机来修建铁路隧道，这个故事在美国民间代代相传。尽管故事的具体细节可能存在争议，但它象征着工业革命时期自动化的兴起及其对劳动力产生的影响。在那个时代，铁路工人（包括矿工）必须使用锤子、凿子和钻头等传统工具，配合炸药，手动开凿隧道。蒸汽动力钻孔机的引入代表了技术的一次飞跃，为各行各业的自动化铺平了道路。


快进到当今的技术格局，自动化已成为 IT 行业不可或缺的一部分。虽然自动化确实普遍提高了效率，改善了人类的生活质量，但它也引发了对工作岗位被取代以及需要提升技能以跟上技术发展步伐的担忧。在快速发展的 IT 自动化世界中，现有的工程师和专业人士可能会发现自己面临着与过去约翰·亨利类似的挑战。然而，驾驭这一不断变化格局的关键在于持续学习，并紧跟最新的 IT 技术。拥抱自动化带来的机遇，并在新兴领域发展专长，可以打开新的大门，引领通往充实的职业道路。

总之，自动化在塑造 IT 行业方面持续发挥着重要作用。虽然它可能会取代某些工作岗位，但它也为技能娴熟的专业人士创造了新的机会。这本 IT 书籍旨在探索 IT 自动化的迷人世界，为读者提供在日益自动化的世界中茁壮成长所需的知识和技能。

来源：[`https://en.wikipedia.org/wiki/John_Henry_(folklore)`](https://en.wikipedia.org/wiki/John_Henry_%2528folklore%2529)