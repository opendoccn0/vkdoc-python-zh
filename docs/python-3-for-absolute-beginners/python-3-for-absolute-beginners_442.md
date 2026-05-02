# 在此处编写你自己的方法

#-- Window1 自定义方法 }

#-- Window1.on_window1_delete_event {

def on_window1_delete_event(self, widget, *args):

print "on_window1_delete_event called with self.%s" % widget.get_name()

#-- Window1.on_window1_delete_event }

#-- Window1.on_new1_activate {

def on_new1_activate(self, widget, *args):

print "on_new1_activate called with self.%s" % widget.get_name()

#-- Window1.on_new1_activate }

#-- Window1.on_open1_activate {

def on_open1_activate(self, widget, *args):

print "on_open1_activate called with self.%s" % widget.get_name()

#-- Window1.on_open1_activate }

#-- Window1.on_save1_activate {

def on_save1_activate(self, widget, *args):

print "on_save1_activate called with self.%s" % widget.get_name()

#-- Window1.on_save1_activate }

#-- Window1.on_save_as1_activate {

def on_save_as1_activate(self, widget, *args):

print "on_save_as1_activate called with self.%s" % widget.get_name()

#-- Window1.on_save_as1_activate }

下载于 WoweBook.Com

第 12 章 ■ 简单的窗口应用程序

#-- Window1.on_quit1_activate {

def on_quit1_activate(self, widget, *args):

print "on_quit1_activate called with self.%s" % widget.get_name()

#-- Window1.on_quit1_activate }

#-- Window1.on_cut1_activate {

def on_cut1_activate(self, widget, *args):

print "on_cut1_activate called with self.%s" % widget.get_name()

#-- Window1.on_cut1_activate }

#-- Window1.on_copy1_activate {

def on_copy1_activate(self, widget, *args):

print "on_copy1_activate called with self.%s" % widget.get_name()

#-- Window1.on_copy1_activate }

#-- Window1.on_paste1_activate {

def on_paste1_activate(self, widget, *args):

print "on_paste1_activate called with self.%s" % widget.get_name()

#-- Window1.on_paste1_activate }

#-- Window1.on_delete1_activate {

def on_delete1_activate(self, widget, *args):

print "on_delete1_activate called with self.%s" % widget.get_name()

#-- Window1.on_delete1_activate }

#-- Window1.on_about1_activate {

def on_about1_activate(self, widget, *args):

print "on_about1_activate called with self.%s" % widget.get_name()

#-- Window1.on_about1_activate }

#-- Window1.on_treeview1_cursor_changed {

def on_treeview1_cursor_changed(self, widget, *args):

print "on_treeview1_cursor_changed called with self.%s" % widget.get_name()

#-- Window1.on_treeview1_cursor_changed }

#-- Window1.on_button1_clicked {

def on_button1_clicked(self, widget, *args):

print "on_button1_clicked called with self.%s" % widget.get_name()

#-- Window1.on_button1_clicked }

#-- main {

def main():

window1 = Window1()

window1.run()

if __name__ == "__main__":

main()

#-- main }

下载于 WoweBook.Com

第 12 章 ■ 简单的窗口应用程序

这种方法使得开发新的图形界面异常快速，尽管你仍然需要深入研究 Gtk 库以充分利用其提供的功能。像这样使用 Glade 和 tepache，你可以创建能够满足你所能想到的大多数需求的复杂界面。

术语解析

以下是本章涉及的术语：

• *Glade*：这个用于 GTK 的用户界面设计器，可在 http://glade.gnome.org/ 获取。

• *GTK*：这是一个跨平台的 GUI 工具包，可在 http://www.gtk.org/ 获取。

• *信号*：一个事件，例如鼠标按下或悬停，会触发一个信号给控件，以调用为该事件适当分配的函数。

• *tepeche*：这个工具能从 Glade 设计生成一个 Python 框架。

• *Tkinter*：这是一个 GUI 界面构建工具包，可在 http://tkinter.unpythonic.net/wiki/FrontPage 获取。

• *控件*：这种图形用户界面（GUI）元素向用户显示信息或提供控制，例如窗口、按钮或文本框。

总结

奖励自己休息半天，或者，退而求其次，享用你最喜欢的饮料和一份小点心。你刚刚完成了本书的最后一章。我们在本章中也涉及了相当多的内容，包括用 Python 构建 GUI 的四个主要工具。很明显，Python 3 还不是用于 GUI 编程的最佳语言，但本章将为你提供足够的信息，以便在 Python 3 为 GUI 做好准备时进行深入研究。

就整本书而言，你已经了解了 Python。与刚开始阅读本书时相比，你可能会更清楚地意识到自己在编程方面还有哪些未知。这是好事。在接下来的几个月里，你会希望熟悉 Python 标准库中那些看起来可能有用的部分。一次只研究一个模块，并构建一个能实现你目标的应用程序。正如我们在本书示例中所做的那样，从伪代码设计或流程图开始，不断改进设计，直到满足所有用户需求。完成之后，再继续下一件事。

你现在知道如何根据一组基本需求，设计具有命令行、窗口和基于 Web 界面的应用程序了。随着你的进步，你将通过经验发展出自己的方法，并接触到更复杂的编程思想，你可能希望将它们整合进来。我希望这本书能成为你编程之路上的第一步，当你想要回顾基础知识时，随时可以回到这里。

祝你编程愉快！

下载于 WoweBook.Com

****索引**

**■**A**

访问, 197

抽象, 109

定义, 219

定义, 123

访问特权信息

■**B**

定义函数, 101—102

反斜杠 (/), 33

概述, 101

BaseException 类, 231

向函数传递未知数量的值

十六进制数, 41—42

进入函数, 103—104

八进制数, 41—42

发送邀请, 102—103

Bash 提示符, 161

使用文档字符串记录函数,

Beautiful Soup, 258—259

二进制（基数为 2）, 定义, 45

访问器方法, 183

二进制 (b) 模式, 142

定义, 219

二进制数, 37

字母数字, 定义, 159

bin 目录, 163

美国信息交换标准码 (ASCII), 125

定义, 159

位, 37

块, 定义, 219

布尔, 乔治, 38

追加 (a) 模式, 142

append() 方法, 81

布尔值, 29

应用, 145, 158

定义, 45

检查和纠正样式, 147, 154

布尔值, 37—38

转换文本, 145, 147

操作, 52—53

定义, 4, 6

Bourne-Again Shell (Bash), 定义, 179

格式化数据, 154, 156

break 关键字, 67—68

存储数据, 156, 158

退出循环, 67

任意, 定义, 99

缓冲区, 文件, 141—142

参数, 19, 24

赋值, 18, 24, 28

内置, 定义, 45

赋值运算符, 53—54

内置元素, 定义, 73

关联数组, 86

内置函数, 重载, 200

定义, 73

Button 控件, Tkinter, 264

字节码, 251

星号 (*), 函数和, 103

定义, 259

属性, 181

字节, 37

下载于 WoweBook.Com

■ 索引

定义, 45

self 参数, 183

术语, 219—220

■**C**

type() 函数, 184

何时使用

缓存, 249

继承, 189—190

调用过程, 105

方法, 190—191

定义, 123

概述, 185, 189

Canvas 控件, Tkinter, 264

类定义, 181

回车符 (CR), 34

close() 方法, 144

大小写转换, 字符串, 128—129

代码, 定义, 3

区分大小写, 28

命令行, 4

字母顺序排序, 51

命令行界面 (CLI), 定义, 6

定义, 45

commands 模块, 268

cgi 目录, 173

注释, 15

cgitb 模块, 176

通用网关接口 (CGI)

链式调用, 定义, 239

定义, 179

CHANGELOG 文件, 114

脚本, 173

字符, 32

比较值, 55

定义, 45

组合条件表达式, 53

使用字符集匹配正则表达式, 138

操作布尔值, 52—53

char not in punctuation 条件构造, 73

运算符优先级, 54—55

概述, 49, 51

使用赋值运算符, 53—54

Checkbutton 控件, Tkinter, 264

比较运算符, 50

chmod 命令, 162

定义, 73

类, 219

编译, 定义, 6

类的应用, 200, 219

复杂数据类型, 定义, 99



创建简单，182—183

连接，定义，45

自定义

连接

属性访问，197

避免，127—128

构造函数，192—193

运算符，32

模拟现有类型，194，196

条件代码，61，64

模拟数值类型，197，199

条件表达式，组合，53

输出，193，194

条件语句，49，55

概述，191—192

定义，73

属性，196

嵌套，69

定义，123，182，219

`connect()` 方法，267

异常相关

常量，91

访问已引发异常的属性

定义，99

异常，229—230

约束，定义，99

创建，225，227，229

构造函数约束，192

异常层次结构，224—225

构造函数，192—193

引发，225，227

`continue` 关键字，67—68

`id()` 函数，184

退出循环，67

命名空间，185

贡献模块，定义，259

概述，181—182

下载于 WoweBook.Com

■ 索引

控制流语句，55，57

识别待解决问题

转换字段，130

操作系统，12

定义，159

概述，10—11

数字转换，40—41

潜在用户，11—12

文本转换，145，147

拟定软件目的，11

`convert` 模块，244

概述，9—10

临界值，定义，73

原因

要问的问题，10

■**D**

使用 Python，10

术语，24—25

数据

`dict.clear()` 方法，89

定义，3

`dict.fromkeys(iterable, value=None)` 方法，88

格式化，154，156

存储，156，158

`dict()` 函数，88

日期戳，114

字典，75，85—86，89

定义，123

定义，86，88

十进制（基数为 10）

从字典中删除项，88—89

定义，45

操作，108

`def` 语句，101

排序，89

`del` 方法，88

使用，89

从字典中删除项，88—89

`dict.popitem()` 方法，88

分隔文本，15

Distutils，定义，260

分隔符，24，126

Distutils Python 标准，255

`del` 关键字，81

数字除法，39—40

双端队列，82

文档字符串，104

设计文档，23

使用文档字符串记录函数，104

设计软件，9，25

制定解决方案

字符串，6

编码设计，18

定义，6

定义可接受结果，14

不要重复自己原则，15

文档，22，24

双星号 (**)，103

可执行代码，18—19

双等号 (==)，50

功能需求，14

双引号，33

缩进，17

双下划线，169

维护，14—15

鸭子类型，184

非功能需求，14

动态类型，29，31

可能的改进说明，22

定义，45

将任务组织成步骤，16—17

概述，13

细化，17，19—20

■**E**

子组，17

“请求原谅比获得许可更容易”（EAFP），238—239

测试，20—21

风格，238

目标

Easy Install，定义，260

概述，12

Easy Install Python 包管理器，255

潜在用户，12—13

字符串编辑，134

下载于 WoweBook.Com

■ 索引

Egg 格式，定义，260

使用 `else` 子句，232，234

`elif` 关键字，55—56

使用 `finally` 子句，231—232

`else` 子句

使用回溯，234—235，237

定义，239

将 `try` 语句与 `except` 子句一起使用，222，224

异常处理，232，234

概述，221

`else` 关键字，55

术语，239，240

`else` 代码块，68

模拟

`exec()` 函数，172—173

现有类型，194，196

可执行文件，定义，179

数值类型，197，199

执行，17

封装，183

现有类型，模拟，194，196

定义，220

`exit()` 函数，4

`Entry` 控件，Tkinter，264

表达式，29，38

`enumerate()` 函数，83，92

定义，46

环境

`extend()` 方法，81

代码块，185

编程，5

■**F**

等号 (=)，53

`equip()` 方法，186

字段名称

错误修正，21—22

定义，159

正则表达式中具有特殊含义的转义字符，137—138

替换，130

Escape Sequences（转义序列），34

FieldStorage

转义，18，24

类，177

序列，34

字典，177

`eval()` 函数，157，172—173

文件扩展名，12

`except` 子句，231

`file.close()` 方法，142，144

定义，240

`file.flush()` 方法，142，144

将 `try` 语句与 `except` 子句一起使用，222，224

`file.readline()` 方法，143

`file.readline([size])` 方法，142

文件，文本

`Exception()` 构造函数，230

关闭，144

异常处理，定义，239

查找路径，143—144

异常，221，240

打开，141，142

异常链，235，237

模式和缓冲区，141—142

异常类

读取和写入，142—143

访问已引发异常的属性



异常，229—230

file.tell() 方法，144

创建，225, 227, 229

file.writelines(sequence) 方法，143

层次结构，224—225

file.write() 方法，144

引发，225, 227

filter() 函数，84

定义，123, 239

finally 子句

处理

定义，239

复杂，231

处理异常，231—232

EAFP 风格，238

Find 函数，109

概述，221

查找字符串，134—135

简单，222

先进先出（FIFO）结构，82

标志，53

在 WoweBook.Com 下载

■ 索引

定义，46

■**G**

flags 参数，139

泛化，108, 123

float，40

定义，123

定义，46

generate() 方法，186

浮点数格式说明符，133

get_args() 函数，172

float(x) 函数，40

get_input() 函数，172

floor 除法，39

get(key,default) 方法，87

流程图，定义，73

get_selection() 方法，275

for 循环字典，86

getvalue(key, default_value) 方法，177

形式参数，102

Glade，279, 282

定义，123

globals() 函数，105

format_info() 函数，148

global 语句，变量作用域与，107

格式说明符，130

全局变量，105, 123

定义，159

图形用户界面（GUI），261

贪婪表达式，136

格式化数据，154, 156

贪婪正则表达式，定义，159

格式化字符串，129, 133

for 语句，69, 73, 85

gtk.Clipboard()，270

分数，40

GtkInfo() 类，269

Frame 控件，Tkinter，264

功能需求，14

函数调用，102

■**H**

定义，123

哈希，86, 99

函数定义，102

井号（#），15

定义，123

Hbox 控件，PyGTK，267

函数，19, 24, 101, 124

创建帮助文件，6

访问特权信息

help() 函数，22—23

定义函数，101—102

十六进制（基数为 16），定义，46

概述，101

hex(x) 函数，42

向函数传递未知数量的值

主目录，定义，179

到函数中，103—104

html 文件夹，173

发送邀请，102—103

使用文档字符串记录函数

■**I**

函数，104

重构 rpcombat.py

标识符，18, 24

矩阵重构，113, 123

选择

概述，108—109

关键字，27—28

可读代码，113

命名约定，28

测试，109, 111

概述，27

术语，123—124

id() 函数，184

变量作用域，105, 108

if 关键字，55

操作列表和字典，

不可变性，35

概述，105, 107

不可变，35

使用 global 语句，107

定义，46

不可变数据类型，86

不可变值，定义，99

实现，24

在 WoweBook.Com 下载

■ 索引

imp 模块，250

■**K**

导入，260

keys() 方法，87

_import_ 方法，246

关键字参数，103

import 语句，170

定义，123

包含性数值运算符，

关键字，27—28

重载，199

缩进，17, 24

索引，75

■**L**

定义，99

Label 控件，Tkinter，264

继承，189—190

lambda 表达式，定义，124

定义，220

后进先出（LIFO）结构，82

初始化，18, 24, 28, 192

len() 函数，51

定义，220

len(seq)，78

换行符（LF），34

input() 函数，20, 34, 43

list.append() 方法，82

安装 Python

Listbox 控件，Tkinter，264

在其他系统上，2

列表推导式，84—85

在 Windows 上，2

list() 函数，157

实例，定义，220

list.pop(i) 方法，81

整数格式说明符，132

list.reverse() 方法，82

整数，38

列表，75, 100

定义，46

创建，80

集成开发环境（IDE），5

字典，85—86, 89

使用 IDE 编码，5

定义，86, 88

交互模式，4

删除项，88—89

交互式 shell，4

排序，89

接口

使用，89

定义，220

列表推导式，84—85

对象，185

操作，108

国际字符，126

修改，80—81

解释器，定义，6

多维，83

int() 函数，62, 157

概述，75

int(x) 函数，40

处理大量数据，83—

发送邀请，102—103

队列，82

IOError，141

角色扮演战斗游戏，89, 98

items() 方法，87

序列

可迭代，定义，99

访问项，75—76

迭代，定义，74

判断项是否在序列中，77, 79

迭代器对象，83

集合，85

迭代器，定义，99

排序，82—83

栈，82

■**J**

术语，99—100

元组，79—80

连接字符串，127—128

更改值，80

join() 方法，78

在 WoweBook.Com 下载

■ 索引

创建，79—80

创建，242—243

list.sort() 方法，82

定义，241—242, 260



列表遍历，83

示例

局部数据，105

CSV，256，257

locals() 函数，105

datetime，257—258

局部变量，定义，124

概述，256

逻辑错误，57，61

urllib，258—259

逻辑运算符，定义，46

灵活导入，244，246

“三思而后行”（LBYL），238

导入，170，172

定义，239

内部机制，250—251

循环体，定义，74

概述，241

循环，65，73

包

定义，74

创建，252，254

概述，65

定义，252

for 语句，69，73

未来，259

while 语句，69

安装第三方包，254—255

break 关键字，67—68

动态重新加载，249—250

continue 关键字，67—68

标准包，254

嵌套条件语句，69

结构化，246，249

概述，65，67

术语，259，260

在其他程序中使用，243—244

■**M**

多维列表，83

可变数据类型，86

魔术方法，184，191

可变列表，75

魔术变量，37

可变序列，195

主要修订，64

可变值，定义，99

操作列表和字典，108

mystring.center(width[, fillchar]) 方法，

map() 函数，84

映射，29

my_string.split([sep[, maxsplit]])，126

定义，46，99

方法，195

矩阵，83

■**N**

定义，99

名称绑定操作，185

max(seq)，79

命名空间，185

Menubutton 控件，Tkinter，264

定义，220

Menu 控件，Tkinter，264

命名约定，函数，102

Message 控件，Tkinter，264

自然语言，定义，6

方法，77，181，190—191

嵌套，15，24

定义，99，220

条件语句，69

次要修订，64

引号，33

min(seq)，79

NoneType 变量，31

模式，文件，141—142

None 值，31

修改过程，108

非功能性需求，14，24

定义，124

非贪婪表达式，136

模块化，定义，124

非贪婪正则表达式，定义，

模块，24，90，241，260

下载于 WoweBook.Com

■ 索引

空语句，67

open(filename[, mode[, buffering]])

定义，74

函数，141

创建数字应用，43，45

open() 函数，142

数字

操作数，32，50

十六进制（基数为 16），41—42

定义，74

八进制（基数为 8），41—42

操作系统，6

八进制（基数为 8）和十六进制

操作，定义，99

（基数为 16），41—42

运算符，32，38，77

基本数学运算，38—39

定义，46

二进制，37

重载，192

布尔值，37—38

运算符优先级，39，54—55

转换，40—41

定义，46

创建数字应用，43，45

组织项目，164

除法，39—40

os.system()，268

分数和小数，40

方法，278

整数，38

重载，32

运算符优先级，39

内置函数，200

概述，37

包含性数值运算符，199

数值运算符，方法

运算符，192

实现，198

富比较运算符，197

数值类型，模拟，197，199

■**P**

■**O**

包，定义，260

object.__contains__(self, item) 方法，

父级，定义，220

object.__delattr__(self, name) 方法，197

括号，元组和，79

object.__delitem__(self, key) 方法，195

加号 (+)，136

object.__getattribute__(self, name)

指针，108

方法，197

定义，124

object.__getattr__(self, name) 方法，197

多态，184

object.__getitem__(self, key)，194

定义，220

object.__len__(self) 方法，194

pop() 方法，82

面向对象，181

位置参数，103

object.__repr__(self) 函数，193

定义，124

对象

print() 函数，18，31，38，127，155

定义，124

访问特权信息

定义函数，101—102

操作列表和字典，108

概述，101

object.__setattr__(self, name, value)

向函数传递未知数量的值

方法，197

103—104

object.__setitem__(self, key, value)

发送邀请，102—103

方法，195

使用文档字符串记录函数，

八进制（基数为 8）

程序，定义，3，7

定义，46

编程环境，5

oct(x) 函数，42

提示符，19，24

下载于 WoweBook.Com

■ 索引

定义，6

quit() 函数，4

属性，196

引号，15

访问引发的异常，229—230

引号

伪代码，17，25

用引号连接文本片段，32—33

定义，10

嵌套，33

样式检查脚本，147

文本转换脚本，145

■**R**

标点符号，139

变量，73

Radiobutton 控件，Tkinter，264

纯函数，108

引发的异常，222

定义，124

定义，240

pydoc 模块，166



random 模块, 92

PyGTK, 282

random.randint() 函数, 108

命令, 272, 279

random.randint(start, end) 方法, 92

复杂界面, 268—269

raw_input() 函数, 20

GUI, 269, 271

可读代码, 111, 113

概述, 265, 267

read_ in() 函数, 157

信号响应, 267—268

从文件读取, 142—143

Python, 1, 7

readline() 方法, 143

编码

读取 (r) 模式, 142

使用 IDE, 5

re.compile(pattern[, flags]) 方法, 139

使用文本编辑器, 5

递归, 13

创建帮助文件, 6

re.escape(pattern) 方法, 139

交互式 shell, 4

重构, 定义, 124

解释器, 4

重构 rpcombat.py

寓教于乐, 4

以减少重复

概述, 1

矩阵重构, 113, 123

运行

概述, 108—109

在各种系统上, 2

可读代码, 111, 113

概述, 1—2

测试, 109, 111

在 Windows 上, 2

软件开发周期, 5

术语, 6—7

精炼, 49

版本, 2—3

定义, 74

pythonic, 定义, 239

正则表达式

Python 包索引 (PyPI), 255

具有特殊含义的字符,

定义, 260

140—141

PYTHONPATH, 250

定义, 159

环境, 260

查找字符串开头或结尾的模式, 138—139

转义字符, 139

■**Q**

使用正则表达式操作字符串, 139, 141

问号 (?), 136

匹配字符集和

问卷, 12

备选方案, 138

队列, 82

匹配子模式, 137—138

定义, 99

对象, 139

下载于 WoweBook.Com

■ 索引

重复

self 参数, 183

通过重构 rpcombat.py 减少重复

哨兵, 定义, 74

矩阵重构, 113, 123

哨兵值, 66

概述, 108—109

separator.join(seq), 77

可读代码, 111, 113

分隔符, 定义, 99

测试, 109, 111

序列解包, 80

替换字段名, 130

定义, 99

repr() 函数, 157

序列, 29

re.split() 方法, 136

访问序列中的项, 75—76

re.split(pattern, string[, maxsplit]) 方法,

定义, 46, 99

判断项是否在序列中, 77, 79

re.sub() 方法, 145

集合, 85

re.subn(pattern, repl, string[, count])

show() 方法, 268

方法, 140

副作用, 定义, 124

结果, 定义, 99

信号, 267, 282

结果 (输出), 101

简化, 10

定义, 124

单等号 (=), 50

返回值, 25

单阶段回溯, 235

return 语句, 102

切片, 76

reversed() 函数, 83, 195

定义, 99

富比较方法, 197

软件开发周期, 5

富文档格式 (RDF), 258

定义, 7

.rjust(width[, fillchar]) 方法, 129

sorted() 函数, 89

角色扮演战斗游戏, 89, 98

sorted(list) 方法, 82

roll() 函数, 103

排序

圆括号 (), 元组和, 79

字典, 89

round() 函数, 59

列表, 82—83

rpcombat.py

源数据, 105

通过重构减少重复

定义, 124

矩阵重构, 113, 123

分割字符串, 126—127

概述, 108—109

栈, 82

可读代码, 111, 113

定义, 100

测试, 109, 111

创建独立应用程序, 161,

rpcombat.py:write_out(), 157

标准库, 251

■**S**

定义, 260

状态, 定义, 220

Scale 控件, Tkinter, 264

语句, 25, 29

作用域, 185

定义, 46

静态类型, 45

脚本, 6

存储数据, 156, 158

Scrollbar 控件, Tkinter, 264

string.capitalize() 方法, 128

“查找和替换” 功能, 109

string.count(sub[, start[, end]]) 方法,

SecurityError 异常, 228

自文档化, 6, 10

代码, 247

下载于 WoweBook.Com

■ 索引

string.format(*args, **kwargs), 129

定义, 124

string.format() 方法, 155

sys.argv 动态对象, 170

string.join() 方法, 127

sys.stderr 动态对象, 170

字符串字面量, 29, 32

sys.stdin 动态对象, 170

定义, 47

sys.stdout 动态对象, 170

string.ljust(width[, fillchar]) 方法, 129

string.partition(sep) 方法, 126

■**T**

string.replace() 方法, 145

string.rindex(sub[, start[, end]]) 方法,

标签, 定义, 159

tarball, 定义, 159

string.rsplit([sep[, maxsplit]]), 126

模板, 181

string.rstrip() 方法, 145

tepache, 279, 282

字符串, 25, 75, 125, 135

tepeche, 282

高级格式化, 129, 133

测试软件, 20—21

更改大小写, 128—129

文本, 125, 160

编辑, 134

应用程序, 145, 158

查找, 134—135

检查和纠正样式, 147,



在字符串开头或结尾查找模式，

138—139

转换文本，145, 147

格式化方法，129

格式化数据，154, 156

连接，127—128

存储数据，156, 158

使用正则表达式操作

文件

表达式，139, 141

关闭，144

拆分，126—127

导航，143—144

string.split() 方法，127, 145

打开，141—142

string.strip([chars]) 方法，134

读写，142—

string.strip() 方法，136

string.swapcase() 方法，128

概述，125

stringToSplit.split(separator,max) 方法，

正则表达式，135, 141

在字符串开头或结尾查找模式

string.upper() 方法，128

使用正则表达式操作字符串，138—139

str(object) 函数，40

匹配字符集和

strptime() 方法，257

替代项，138

str 类型，125

匹配子模式，137—138

样式，文本，检查和纠正，147，

标点符号，139

正则表达式对象，139

时尚代码

字符串，125, 135

概述，165

高级格式化，129, 133

Pythonic 方法，166, 169

避免连接，127—128

子组，17

更改大小写，128—129

使用正则表达式匹配子模式，137—138

编辑，134

套件，定义，74

查找，134—135

super() 函数，192

格式化方法，129

符号表，105

连接字符串，127—128

下载于 WoweBook.Com

■ 索引

拆分，126—127

术语，159

■**U**

文本应用，创建，35, 37

文本编辑器，编码，5

未绑定方法，192

文本片段，连接

创建文本应用，35, 37

Unicode 方法，定义，159

转义序列，34

Unicode 标准，125

不可变性，35

异常值（临界值），57

嵌套引号，33

用例，13

概述，31—32

使用 dict.pop(key[, default]) 方法，88

使用引号，32—33

用户需求文档，13

用户

使用特殊空白字符，

潜在用户

34—35

识别，11—12

文本字符串，15

观察，13

TextView 控件，PyGTK，271

交谈，12—13

Text 控件，Tkinter，264

用户故事，13

Tkinter，261, 264, 282

用户故事，13, 25

令牌，定义，124

UTF8 编码，162

顶层设计，17, 25

Toplevel 控件，Tkinter，264

■**V**

跟踪，定义，74

验证，25, 56

回溯，30

定义，74

定义，240

值，将未知数量传入函数，103—104

处理异常，234—235, 237

values() 方法，87

模块，235

变量，18, 25, 27, 47

单阶段，235

赋值给，28—29

跟踪表，57

定义，74

创建，28—29

跟踪变量，58, 91

标识符，选择

遍历，定义，100

关键字，27—28

三重引号，16, 33

命名约定，28

真值测试，定义，47

概述，27

try 子句，定义，240

概述，27

try 语句

术语，45, 47

定义，240

类型

与 except 子句一起使用，222, 224

动态类型，29, 31

tuple() 函数，157

None 值，31

元组，75, 79—80

数字，37, 45

更改其中的值，80

概述，29

创建，79—80

文本片段，连接，31, 37

TypeError，30

变量作用域，105, 108

消息，225

操作列表和字典，108

type() 函数，184

概述，105, 107

使用 global 语句，107

vars() 函数，105, 107

下载于 WoweBook.Com

■ 索引

版本号，2

Glade，279, 282

定义，7

概述，261

视图，88

PyGTK

命令，272, 279

■**W, X, Y**

复杂界面，268, 269

GUI，269, 271

弱内部使用指示符，定义，260

概述，265, 267

弱内部变量，246

信号响应，267—268

基于 Web 的服务

tepache，279, 282

CGI 表单，177—178

术语，282

概述，173, 176

Tkinter，261, 264

权重变量，244

Windows，在 Windows 上安装 Python，2

whence 参数，144

write_ out(players)，157

while 循环，流程图，67

write (w) 模式，142

while 语句，69

写入文件，142—143

break 关键字，67—68

continue 关键字，67—68

嵌套条件语句，69

**Z**

概述，65, 67

ZeroDivisionError，232

空白字符，34—35, 126

零填充，131

定义，159

ZIP 文件，255

控件，262, 282

zip() 函数，84

通配符，136

ziploy() 函数，11

定义，159

窗口应用程序，261, 282

**295

下载于 WoweBook.Com

下载于 WoweBook.Com

下载于 WoweBook.Com

下载于 WoweBook.Com

下载于 WoweBook.Com

233 Spring Street, New York, NY 10013

优惠有效期至 4/10。

下载于 WoweBook.Com

