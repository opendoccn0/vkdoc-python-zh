# 将 XML 结构构建为三引号字符串
myXML = "'

Keith Emerson

keyboards

Greg Lake

guitar

Carl Palmer

drums

“'
tree = etree.fromstring(myXML)
bandMembersList = tree.findall('member')
for member in bandMembersList:
(print member.find('name').text, member.find('age').text, member.find('instrument').text)
```

XML 代码类似。我们首先将结构转换为一个 XML 树。然后使用 `xml` 包中的一个调用来查找所有乐队成员（每个成员是一个节点）。这会返回一个包含所有乐队成员的列表。与 JSON 代码一样，我们遍历所有乐队成员。在每个乐队成员内部，我们使用 `xml` 包中的 `find` 操作来查找每个成员的姓名、年龄和乐器，并打印出与这些节点关联的文本。

这两段代码的输出完全相同：

```
>>>
Keith Emerson 32 keyboards
Greg Lake 42 guitar
Carl Palmer 35 drums
Keith Emerson 32 keyboards
Greg Lake 42 guitar
Carl Palmer 35 drums
>>>
```

总结

本章介绍了许多可以在 Python 中使用的数据结构。首先展示了元组——一种不可更改的列表。然后，我举例说明了列表的列表的用途，这种结构可用于表示网格、电子表格、冒险游戏的世界，以及任何你能想到的按行和列排列的事物。我们经历了将导出为逗号分隔值文件（`.csv`）的数据导入 Python 程序，并将其作为列表的列表的过程。

我介绍了 Python 字典。在字典中，数据以键/值对的形式组织。你只能使用键来访问数据。使用 `in` 运算符是判断某个键是否存在于字典中的简便方法。然后，我向你提出了一个挑战：构建一个字典并编写一些代码来访问其中的数据。

作为另一个例子，我们构建了一个编程术语字典，其中键是编程术语，每个对应的值是该术语的定义。这演示了向字典添加键和值的能力。接着，我向你展示了如何使用 `for` 循环遍历字典。接下来，我解释了如何将列表和字典结合起来构建高度复杂的数据结构。

最后，我们通过示例了解了 API 如何经常使用 JavaScript 对象表示法（JSON）或可扩展标记语言（XML）返回数据。其中包含了如何将 API 响应转换为这两种数据结构，以及如何从每种结构中检索数据的示例。

12. 下一步该往哪里走

正如我在第 1 章中所说，本书并非旨在面面俱到。相反，目标是让你对使用 Python 语言进行编程有一个总体的理解。好消息是，如果你已经读到这里，你应该对 Python 的大部分语法和结构有了扎实的理解。然而，更令人兴奋的消息是（如果你愿意这样看的话），还有更多内容有待探索。

本章讨论以下主题：

*   Python 语言文档

*   Python 标准库

*   Python 外部包

*   Python 开发环境

*   寻找问题答案的地方

*   项目与实践、实践、再实践

Python 语言文档
Python 软件基金会是 Python 语言的所有者/开发者。除了语言本身，它还提供了大量关于该语言、库以及其他对 Python 开发者有用的信息的文档页面。Python 语言的官方顶级文档可以在 [ `https://docs.python.org/3.6/` ](https://docs.python.org/3.6/) 找到（撰写本文时的当前版本）。



Python 标准库
Python 标准库（在你下载并安装 Python 时即会安装）包含大量内置包，每个包又包含许多内置函数，正等待你去发现和利用。我们仅能浅尝辄止地介绍其中几个包。我们只谈到了少数几个包的一两个函数。每个包所提供的功能都远不止于此。

还有许多其他内置包我们甚至未曾提及。在表 12-1 中，我列出了已提及的包，以及 Python 标准库中你可能感兴趣的其他一些知名包。

表 12-1
Python 内置包

| 包名 | 通用功能 |
| --- | --- |
| `csv` | 读写逗号分隔值 |
| `datetime` | 基本的日期和时间类型 |
| `itertools` | 用于创建高效循环迭代器的函数 |
| `time` | 时间访问与转换 |
| `json` | 创建和处理 JSON 格式数据 |
| `logging` | 日志记录工具 |
| `os` | 多种操作系统功能 |
| `math` | 三角函数（sin、cos、tan 等）和常量（如 pi） |
| `random` | 生成随机数 |
| `re` | 正则表达式操作 |
| `TKInter` | 图形用户界面包 |
| `turtle` | 海龟绘图 |
| `urllib` | 通过 URL 打开任意资源 |
| `xml` | 创建和处理 XML 格式数据 |

整个 Python 标准库的描述位于 [`https://docs.python.org/3.6/library/`](https://docs.python.org/3.6/library/) 。按字母顺序排列的模块索引位于 [`https://docs.python.org/3.6/py-modindex.html`](https://docs.python.org/3.6/py-modindex.html) 。

Python 外部包

Python 的“生态系统”极其庞大且健康，并且持续增长。Python 程序员可以使用数量庞大的外部包。表 12-2 列出了一些最知名的外部包。

表 12-2
Python 外部包

| 包名 | 通用功能 |
| --- | --- |
| `beautifulsoup` | 用于解析 HTML 和 XML 文件的库 |
| `django` | 用于构建基于 Python 的 Web 应用的高级框架 |
| `flask` | 用于构建基于 Python 的 Web 应用的微框架 |
| `Matplotlib` | 2D 绘图库，可生成出版级质量的图形 |
| `MySQL-Python` | Python 连接 MySQL 数据库的连接器 |
| `NumPy` | 增加对大型多维数组和高级数学函数的支持 |
| `SciPy` | 科学家、分析师和工程师用于科学计算的库 |
| `Pandas` | 数据结构与数据分析工具 |
| `PyGame` | 专为编写游戏设计，增加对窗口、鼠标等的支持 |
| `Requests` | 以更人性化的语法发起 HTTP 请求 |
| `Scikit-learn` | 软件机器学习库 |

官方 Python 维基（ [`https://wiki.python.org/moin/UsefulModules`](https://wiki.python.org/moin/UsefulModules) ）列出了其认为最有用的外部模块。
有一个名为 PyPI（Python 包索引）的网站，自称是“Python 编程语言的软件仓库”。在那里找到你想要的东西可能有点困难和令人望而生畏，因为那里收录了超过 80,000 个包。在考虑编写自己的包之前，花点时间检查是否有人已经构建并发布了类似的模块可能是值得的。PyPI 位于 [`https://pypi.python.org/pypi`](https://pypi.python.org/pypi) 。

Python 开发环境

本书演示了使用 Python 自带的免费 IDLE 开发环境。这是一个非常好的起点。然而，如果你想进行“真正的”软件开发，你很快就会发现 IDLE 存在一些不足。如前所述，缺少行号确实令人烦恼。也许最重要的是，IDLE 没有可用的调试器。*调试器*是一种工具，允许程序员在程序中设置一些位置（称为*断点*），程序会在这些位置停止，并允许程序员查看变量的值，还允许程序逐行执行。IDLE 声称有调试器，但其调试器对普通人来说几乎无法使用。如果你决定进行严肃的 Python 开发，你可能希望从 IDLE 升级。有许多替代方案。我将介绍其中一些最流行的。

令人惊讶的是（对我来说），许多人使用任何基本的文本编辑器（例如，Notepad++、TextEdit 等）来开发 Python 代码。许多程序员使用像 Sublime Text 这样的文本编辑器，它（通过设置文件）可以配置为具有一些 Python 特定的设置。文件在文本编辑器中编辑，然后从命令行运行。

有一个著名的、与语言无关的软件开发环境叫 Eclipse，它有一个名为 PyDev 的插件，使 Eclipse 能够用作 Python 开发环境。如果你有设置 Eclipse 环境的经验，这可能是一个不错的选择。

IPython Notebook 现在被称为 Jupyter Notebook。它是一个交互式计算环境，你可以在其中结合代码执行、富文本、数学公式、图表和富媒体。Jupyter Notebook 文件的一个关键特性是，它们可以在单个文件中包含任意数量的中小型 Python 代码片段，并且你可以分别运行其中任何一个。它是演示、课堂教学和代码共享的绝佳环境。它支持多种文档类型，包括特殊字体文本、图像、YouTube 视频等。

PyCharm（由 JetBrains 开发）是一个功能齐全的严肃 Python IDE（*集成开发环境*的缩写）。它有两个版本：社区版（免费）和专业版（付费）。初级程序员应该会发现免费的社区版拥有你需要的一切。专业版具有额外的功能，使其对以 Python 代码开发为生的人有价值。

另一个选择是来自微软的 Visual Studio。Visual Studio 是一个通用的开发环境，其自我定位是“任何语言，任何操作系统”。它通过一个可下载的源代码插件完全支持 Python。



寻找问题答案的地方
官方 Python 文档是获取任何 Python 语法详细信息或任何 Python 标准库调用文档的绝佳去处。
程序员经常访问网站 [`www.stackoverflow.com`](http://www.stackoverflow.com) 来提问和回答编程问题。如果你在尝试用 Python 编写代码时遇到困难，可以尝试去那里搜索问题和答案。通常，你会发现之前已经有人遇到过同样的问题，并且其他程序员已经给出了答案。（当你开始对这门语言感到得心应手时，尝试去回答那里提出的一些问题。）
许多大城市都有当地的“用户组”，程序员们聚在一起进行讨论和/或社交。Python 用户组有时被称为 PIGgies，即 Python 兴趣小组。这些小组的列表可以在 [`https://wiki.python.org/moin/LocalUserGroups`](https://wiki.python.org/moin/LocalUserGroups) 找到。
虽然关于 Python 的本地会议有很多，但 PyCon（Python 大会）自称是“使用和开发开源 Python 编程语言的社区中规模最大的年度聚会”。详情请访问 [`www.pycon.org`](http://www.pycon.org)。

项目与实践，实践，再实践

真正学习编程的唯一方法就是实践。就像学习一门外语一样，熟练掌握一门计算机编程语言需要时间。随着经验的积累，你开始能够识别编程问题和解决方案中的有用模式。为此，我建议你花时间独立开发项目来积累经验。以下是一些项目建议，你应该能够仅使用本书提供的信息来构建它们。这些都是基于文本的项目：

*   *石头、剪刀、布*：用户通过输入首字母来选择石头、剪刀或布，计算机随机选择一种。石头砸碎剪刀，布包住石头，剪刀剪开布。
*   *猜单词*：挑战用户在给定的猜测单个字母的次数内，发现一个随机选择的单词。
*   *21 点*：构建一个 21 点游戏，玩家与庄家对战。加入下注系统，并跟踪玩家赢或输的金额。
*   *双骰子*：规则有点复杂，但这是一个很好的编程挑战。为输赢设置下注系统会让它变得有趣。
*   *闪卡*：构建一个通用的闪卡测试程序。构建一个读取问题和答案文件的程序。读取文件，随机排列问题，向用户提问，并将他们的答案与正确答案进行比较。作为额外挑战，允许程序处理多种形式的正确答案。
*   *冒险游戏*：将我们构建的用于演示列表的列表（表示网格）概念的程序，变成一个真正的游戏。加入与怪物的战斗、寻宝以及任何你喜欢的元素。
*   *使用 API*：就像我们的股票价格信息和天气信息示例一样，找到一个公开可用的 API，它能提供你关心的某个主题的数据。构建一个用户界面，允许用户获取他们感兴趣的信息。

总结
本章更像是一个参考章节，建议了去哪里获取更多关于 Python 的信息。我提供了官方文档的链接，以及在哪里可以找到关于 Python 标准库和外部包的更多信息。我列出了我认为在标准库中一些重要的包，以及一些最重要的外部包。
我讨论了一些在你超越 IDLE 后可以使用的替代开发环境。然后，我列出了一些网站、小组和会议，你可以联系它们以获取关于这门语言最新动态的更多信息。最后，我提出了一些你可以考虑构建的项目建议，以帮助你积累经验。
最重要的是，成为一名优秀的 Python 程序员需要实践、实践、再实践！

索引

A

绝对路径

绝对值程序

加法游戏

添加循环和计分器

join 函数

随机数

split 函数

用户名

版本 3

冒险游戏

构建软件的类比

食谱示例

烘焙巧克力蛋糕

把鸡蛋打到碗里

赋值运算符

赋值语句

B

21 点游戏

blend 函数

布尔表达式

条件逻辑

and 运算符

not 运算符

or 运算符

elif 语句

else 语句

if 语句

编程的构建块

编码

数据

布尔值

定义

浮点数

整数

字符串

内置函数

参数

赋值语句

拼接

动态类型语言

函数调用

概述

真实程序

type 函数

用户输入函数

内置列表操作

字节码

C

驼峰命名法

尖括号提示符

C 语言

类作用域

抛硬币

逗号分隔值 (.csv) 文件

成绩表

if/elif/else 语句

letterGrade 函数

注释

代码行后

整行

多行

比较运算符

编译错误，*参见* 语法错误

拼接运算符

条件逻辑

and 运算符

not 运算符

or 运算符

转换函数

float 函数

int 函数

str 函数

D

数据

布尔值

集合

定义

浮点数

整数

字符串

数据结构

冒险游戏

.csv 文件

成绩表

if/elif/else 语句

letterGrade 函数

字典

houseDict

键/值对

和列表

编程术语

美国各州人口

网格/电子表格

JSON

列表的列表

OpenWeatherMap API

元组

天气数据程序

XML

调试器工具

骰子程序

E

元素

elif 语句

else 语句

空列表

错误

异常

逻辑

语法

异常错误

F

文件输入/输出

数据保存和读取

文件句柄

FileReadWrite.py

导入模块

MultiLineData.txt

os 模块

文本文件路径

从文件读取和写入

可重用函数

保存文件

写入文件和从文件读取

五美元钞票程序

浮点数

流程图

定义

if/else 语句

if 语句（*参见* if 语句）

用于商店结账

用于工作日早晨例程

整行注释

函数调用

G

通用编程语言

getGroceries 函数

参数

def 语句

硬编码

主代码

形参

运行时错误

评分程序

H

硬编码

Hello World 程序

I

IDLE

减少缩进/增加缩进

安装

在多个平台上

打开文件

退出按钮

if/else 语句

if 语句

21 点游戏

布尔表达式

比较运算符

加油站

语法

无限循环

整数

库存游戏

IPython Notebook，*参见* Jupyter Notebook

isEven 函数

isRectangle 函数

isSquare 函数

J

JavaScript 对象表示法 (JSON)

和 XML 格式

join 函数

Jupyter Notebook

K

关键字

L

len 函数

列表

逻辑错误

循环

break 语句

编码挑战

抛硬币

continue 语句

空字符串

错误检查实用函数

流程图

猜数字程序

递增和递减

无限

玩多局游戏

伪代码

Python 内置包

随机数生成

现实生活示例

石头剪刀布

运行程序

目标数字

try/except 块，错误检测

用户视角的游戏

while 语句

while True

M

疯狂填词游戏

choice 函数

chooseRandomFromList 函数

拼接运算符

len 函数

名字池

random 包

句子

魔法 8 球程序

数学游戏

数学运算符

心智模型

对象的方法



取模运算符

MoneyInWallet.py 程序

一美元纸币和五美元纸币

十美元纸币和二十美元纸币

多行注释

选择题

N

命名规范

负索引

negativePositiveZero 函数

嵌套 if 语句

Numbers 列表

计算总和

整数

range 函数

O

一美元纸币程序

One Infinite Loop Drive

OpenWeatherMap API

OpenWeatherMap.org

运算顺序

P, Q

参数

参数变量

括号、指数、乘法、除法、加法、减法
（PEMDAS）

持久化数据

PIGgies

披萨配料程序

打印语句

提示符

伪代码

PyCharm（由 JetBrains 开发）

PyDev 插件

勾股定理

Python

优势

常量

外部包

函数

安装

语言文档

Mac

开源

打印语句

.py 扩展名

运行

保存

Shell

Python 大会（PyCon）

Python 包索引（PyPI）

Python 标准库

R

随机存取存储器（RAM）

随机数程序

相对路径

请求/响应模型

return 语句

addTwo 函数

calculateAverage 函数

通用形式

返回多个值

无返回值

可复用的文件 I/O 函数

直角三角形程序

运行时错误，*参见* 异常错误

S

屏幕抓取方法

脚本语言

发货程序

购物清单

赋值语句

更改值

元素

输入整数

for 循环

for 语句

索引

len 函数

myList 方括号 2 方括号

负索引

打印语句

方括号语法

字符串

while 语句

简写命名规范

split 函数

逐步求精

股票价格

API

密钥

程序代码

用于检索数据

字符串

苹果股票

HTML 文本

名称/值对

屏幕抓取

股票代码

URL

字符串

访问字符

countCharInString

目录风格

findChar

for 循环

字符索引

len 函数

不可更改

操作

切片

面包

列表

月份数字

语法

targetString

while 循环

Sublime Text 编辑器

语法错误

T

温度转换函数

回溯

元组

U

统一资源定位符（URL）

用户自定义函数

blend 函数

计算数字的平均值

定义

getGroceries 函数（*参见* getGroceries 函数）

全局变量

局部变量

startingValue

V

变量

赋值语句

区分大小写

全局

局部

名称

在调用和函数中

约定

非法

Python 的规则

RAM

可视化信封

W

天气数据程序

天气信息程序

空白字符

WidgetsRUs.com

工作工资程序

错误答案，*参见* 逻辑错误

X, Y, Z

XML 数据

```