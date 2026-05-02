# 输入一个浮点数（在 'input' 命令之前输入 'float'）
n = float(input('输入一个数字： '))
Enter a number: 3.8
>>> print(type(n))

>>> print(n )
3.8
```
现在我们可以
手动将数据输入到程序中，我们将查看数据组。

数组
数组是一个包含多个项目的存储区域。因此，从我们之前关于整数的部分，我们可以定义多个整数，它们具有相同的标签。Python 没有默认的数组类型，尽管我们有不同类型的数组。因此，我们可以有一个名为“firstintarr”的整数数组，其中包含数字 2、3、5、7、11 和 13。每个条目都称为“元素”，可以使用数组中的位置引用数组的各个元素。位置称为“索引”。数组中的元素必须是同一类型。类型显示在数组的开头。

必须将数组机制导入到你的程序中，如下所示：

```
from array import *
firstintarr = array('i', [2,3,5,7,11])
```
在定义 firstintarr 中的‘i’表示元素是整数。
我们可以使用索引引用数组的元素，例如：

```
v1 = firstintarr[3]
print(v1)
```
这将输出

```

```
我们还可以通过在数组定义中将“i”替换为“f”来在数组中定义浮点变量。

因此，我们可以定义

```
firstfloatarr = array( 'f', [0.2,4.3,21.9,7.7])
```
现在我们可以写

```
varfloat1 = firstfloatarr[1]
print(varfloat1)
```
这将把 4.3 存储到 varfloat1 中。
必须将数组机制导入到你的程序中。

因此，在每个程序的开始，你需要包含以下代码

```
from array import *
```
一旦我们有了数组，我们就可以向数组中插入、删除、搜索或更新元素。

数组是一个可以固定存储一定数量项目的容器，这些项目应该是同一类型的。大多数数据结构都使用数组来实现它们的算法。以下是要理解数组概念的重要术语：

*   插入

*   删除（移除）

*   搜索

*   更新

*   追加

现在让我们来回顾它们。

向数组中插入
以下代码在文件 array3.py 中：

```
from array import *
myarr = array('i', [2,3,5,7,11])
myarr.insert(1,13) # 这将在数组的第 1 个位置插入 13（从 0 开始计数）
for x in myarr:
print(x)
```
这将输出

```

```
从数组中删除（移除）
以下代码在源代码文件 array4.py 中：

array4.py

```
from array import *
myarr = array('i', [2,3,5,7,11])
myarr.remove(2) # 这将从数组中删除包含 2 的元素
for x in myarr:
print(x)
```
这将输出

```

```
搜索
以下代码在文件 array5.py 中：

```
from array import *
myarr = array('i', [2,3,5,7,11])
print (myarr.index(3))# 这将找到包含 3 的数组索引
```
这将输出

```

```
更新数组
以下代码在文件 array6.py 中：

array6.py

```
from array import *
myarr = array('i', [2,3,5,7,11])
myarr[2] = 17) # 这将使用 17 更新元素 2
for x in myarr:
print(x)
```
这将输出

```

```
向数组中追加
以下代码在文件 array9a.py 中：

array9a.py

```
from array import *
myarr = array('i', [2,3,5,7,11])
for x in myarr:
print(x)
new = int(input("输入一个整数： "))
myarr.append(new)
print(myarr)
```
这将输出

```

```
输入一个整数： 19

```
array('i', [2, 3, 5, 7, 11, 19])
```
本节展示了 Python 中“数组”的使用。

字符串
字符串类似于我们在上一节中讨论的字符数组。它们在引号内定义。这些可以是单引号或双引号。我们可以使用切片运算符（[ ] 和 [:]）指定我们定义的字符串的一部分。与字符数组一样，我们可以使用字符串中的位置（索引）指定字符串中的单个元素，其中索引从 0 开始。
我们可以使用“+”连接两个字符串，并使用“*”重复字符串。
我们无法更新字符串的元素——它们是不可变的。这意味着一旦创建，就无法修改。

以下代码：

```
firststring = 'begin'
print(firststring)
```
给出

```
begin
```

以下代码：

```
one = 1
two = 2
three = one + two
print(three)
```
给出

```

```
以下代码：

```
first = " first "
second= "second"
concat = first + " " + second
print(concat)
```
给出

```
first  second
print("concat: %s" % concat)
```
给出

```
concat:  first  second
```

以下代码在文件 tst13a.py 中

```
secondstring = "second string"
print(secondstring.index("o")) # 给出

print(secondstring.count("s")) # 计算字符串中 s 字符的数量给出

print(secondstring[2:9]) # 打印从 2 到 9 的字符串切片，给出
cond st
print(secondstring[2:9:1]) # 通用形式是 [start:stop:step]，给出
cond st
print(secondstring[::-1]) # 反转字符串，给出
gnirts dnoces
splitup = secondstring.split(" ")
print(splitup) # 给出
['second', 'string']
```

字符串是不可变的，所以如果我们尝试

```
second= "second"
second[0]="q"
```

我们会得到

```
Traceback (most recent call last):

```
File "", line 1, in 
```

TypeError: 'str' object does not support item assignment 
这表明我们尝试更新某些内容（在这种情况下是字符串），而这些内容是不可变的。

列表
列表类似于数组和字符串，因为你定义了一组元素，可以使用索引单独指定。然而，与列表不同，列表中的元素可以是不同类型的，例如，字符、整数和浮点数。

以下代码在文件 alist7.py 中：

```
firstlist = ['k', 97 ,56.42, 64.08, 'bernard']
```

我们指定元素在方括号内。

然后我们可以使用索引访问列表中的单个元素（从 0 开始），例如：

```
print(firstlist[0])
```
给出

```
k
print(firstlist[1:3])
```
给出

```
[97, 56.42]
```

我们可以修改列表中的元素。

```
firstlist[3] = 'plj'
print(firstlist)
```
给出

```
['k', 97, 56.42, 'plj', 'bernard']
```

我们可以从列表中删除元素。

```
del firstlist[3]
print(firstlist)
```
给出

```
['k', 97, 56.42, 'bernard']
```

我们可以向列表中追加元素。

```
firstlist.append(453.769)
print(firstlist)
```
给出

```
['k', 97, 56.42, 'bernard', 453.769]
```

在列表中读取条目
以下代码在文件 alist1a.py 中：

alist1a.py

```
list1 = ['first', 'second', 'third']
list2 = [1, 2, 3, 4, 5 ]
print ("list1: ", list1)
print ("list1[0]: ", list1[0])
print ("list2: ", list2)
print ("list2[3]: ", list2[3])
print ("list2[:3]: ", list2[:3])
print ("list2[2:]: ", list2[2:])
print ("list2[1:3]: ", list2[1:3])
```
这将输出

```
list1:  ['first', 'second', 'third']
list1[0]:  first
list2:  [1, 2, 3, 4, 5]
list2[3]:  4
list2[:3]:  [1, 2, 3]
list2[2:]:  [3, 4, 5]
list2[1:3]:  [2, 3]
```

更新列表

以下代码在文件 alist2a.py 中：

```
alist2a.py
list1 = [1, 2, 3, 4, 5 ]
print ("list1: ", list1)
list1[1] = 26 # 更新第二个项目（从零开始计数）
print ("更新后的 list1: ", list1)
```
这将输出

```
list1:  [1, 2, 3, 4, 5]
更新后的 list1:  [1, 26, 3, 4, 5]
```

从列表中删除元素

以下代码在文件 alist3a.py 中：

```
alist3a.py
list1 = [1,2,3,4,5,6]
print (list1)
del list1[4]
print ("更新后的 list1 : ", list1)
```
这将输出

```
[1, 2, 3, 4, 5, 6]
更新后的 list1 :  [1, 2, 3, 4, 6]
```

向列表中追加

以下代码在文件 alist4aa.py 中：

```
alist4aa.py
list2 = [10,11,12,13,14,15]
print (list2)
new = int(input("输入一个整数： "))
list2.append(new)
print(list2)
```
这将输出（如果你输入 489）

```
[10, 11, 12, 13, 14, 15]
```

输入一个整数： 489

```
[10, 11, 12, 13, 14, 15, 489]
```
这展示了列表的使用。

字典
字典包含一个项目列表，其中一个项目作为下一个项目的键。列表是无序的，可以修改。键值关系是唯一的。字典是可变的。

创建字典

在第一个例子中，我们创建了一个空字典。在第二个例子中，我们有条目。

```
firstdict = {}
```

或

```
firstdict ={'1':'first','two':'second','my3':'3rd'}
```

向字典中追加

以下代码在文件 adict1a.py 中：

```
adict1a.py
# 创建字典
adict1 = {'1':'first','two':'second','my3':'3rd'}
print (adict1)
print (adict1['two'])   # 在字典中 'two' 是 'second' 的键
adict1[4] = 'four' # 我们想添加另一个值，其键为 'four'
print (adict1)
print (len(adict1)) # 这将打印键值对的数量
```
这将输出

```
{'1': 'first', 'two': 'second', 'my3': '3rd'}
second
{'1': 'first', 'two': 'second', 'my3': '3rd', 4: 'four'}

```
如果我们想添加一个键为 'dinsdale' 的值，则指定为 'dinsdale'。

因此

```
adict1['dinsdale'] = 'doug'
print (adict1)
```
输出

```
{'1': 'first', 'two': 'second', 'my3': '3rd', 4: 'four', 'dinsdale': 'doug'}
```

修改字典
以下代码在文件 adict2a.py 中。

这修改了键为 'two' 的值，将其更改为 '2nd'。

```
adict2a.py
adict1 = {'1':'first','two':'second','my3':'3rd'}
adict1['two'] = '2nd'
print(adict1)
```
这将输出

```
{'1': 'first', 'two': '2nd', 'my3': '3rd'}
```

从字典中删除

以下代码在文件 adict3a.py 中：

```
adict3a.py
adict1 = {'1':'first','two':'second','my3':'3rd'}
print(adict1)
del adict1['two'] # 这将删除键为 'two' 的键值对
print(adict1)
```
这将输出

```
{'1': 'first', 'two': 'second', 'my3': '3rd'}
{'1': 'first', 'my3': '3rd'}
```

在字典中搜索
我们想要搜索字典，以查看是否包含特定的键。在这种情况下，我们想查看 'a' 和 'c' 是否是字典中的键。

在 Python 中

```
>>> my_dict = {'a' : 'one', 'b' : 'two'}
>>> 'a' in my_dict
TRUE
>>> 'c' in my_dict
FALSE
```

以下代码在文件 adict5aa.py 中：

```
adict5aa.py
print("输入要测试的键：")
testkey = input()
my_dict = {'a' : 'one', 'b' : 'two'}
print (my_dict.get(testkey, "none"))
```
这将输出（如果你在请求键时输入“a”）

```
Enter key to be tested: a
one
```

或输出（如果你在请求键时输入“x”）

```
Enter key to be tested: x
none
```

我们已经看到了字典可以做什么。现在我们来看看元组。

元组
元组包含不可变的项目。元组的元素可以通过方括号内的逗号分隔或通过逗号分隔的单独引用元素分隔。它们以类似于数组的方式访问，其中元素从 0 开始编号。在本节中，我们将查看创建、连接、读取、删除和搜索元组。

例如，定义两个名为 firsttup 和 secondtup 的元组：

```
firsttup = ('a', 'b', 'c', 1, 2, 3)
secondtup = “a”, “b”, 10,  25
```

以下代码引用 firsttup 的第三个元素：

```
firsttup[2]
```
给出

```
c
```

以下代码引用 firsttup 的第三个元素：

```
firsttup[3]
```
给出

```

secondtup = "a", "b", 10,  25
```

以下代码引用 secondtup 的第二个元素：

```
secondtup[1]
```
给出

```
b
```

以下代码引用 secondtup 的第三个元素：

```
secondtup[2]
```
给出

```

我们还可以使用负索引从末尾选择并向前工作，例如，

```
secondtup[-1]
```
给出

```

secondtup[-2]
```
给出

```

元组不能修改。

因此，如果我们有

```
firsttup = ('a', 'b' 'c', 1, 2, 3)
firsttup[3] = 9
```

我们会得到

```
File "", line 1, in 
```

`TypeError: 'tuple' object does not support item assignment`

创建元组

```



# 空元组
empty_tuple = ()
print (empty_tuple)
()

# 创建非空元组

# 一种创建方式
tup = 'first', 'second'
print(tup)
('first', 'second')

# 另一种相同的方式
tup = ('first', 'second')
print(tup)
('first', 'second')
```

连接两个元组

```

# 连接两个元组的代码
tuple1 = (0, 1, 2, 3)
tuple2 = ('first', 'second')

# 连接上述两个
print(tuple1 + tuple2)
(0, 1, 2, 3, 'first', 'second')
```

创建嵌套元组

```

# 创建嵌套元组的代码
tuple1 = (0, 1, 2, 3)
tuple2 = ('first', 'second')
tuple3 = (tuple1, tuple2)
print(tuple3)
gives
((0, 1, 2, 3), ('first', 'second'))
```

创建重复元组

```

# 创建重复元组的代码
tuple3 = ('first',)*3
print(tuple3)
gives
('first', 'first', 'first')
```

将列表或字符串转换为元组

```

# 将列表和字符串转换为元组的代码
list1 = [0, 1, 2]
print(tuple(list1))
(0, 1, 2)
print(tuple('first')) # 字符串 'first'
('f', 'i', 'r', 's', 't')
```

创建单元素元组

```

# 创建单元素元组（注意我们仍然需要逗号）
t=(1,)
print(t)
gives
(1,)
```

读取元组

```

# 从开始读取（索引从零开始）
tup1=(2,3,4,5,6,7)
tup[3]
gives

# 从末尾读取（索引从-1 开始）
tup1[-1]
gives
```

在元组中搜索

```

# 搜索
tup1=(2,3,4,5,6,7)
print (6 in tup1) # 这测试 6 是否包含在 tup1 中
gives
True
print (9 in tup1)
gives
False
```

删除元组

```

# 删除整个元组
del tup1
print(tup1)
gives
```

`NameError: name 'tup1' is not defined`

使用元组创建变量

```

# 定义我们的元组为
aTuple = (10, 20, 30, 40)

# 现在我们可以将它的每个元素分配给单独的变量
a, b, c, d = aTuple
print(a)
gives

print(b)
gives

print(c)
gives

print(d)
gives
```

在本节中，我们介绍了不同类型变量的定义和用法。接下来，我们将探讨“if”语句的使用。

If Then Else
当程序中需要做出决定，执行一个操作或另一个操作时，我们使用 if 语句。

这些语句相当直接。基本上，我们说

```
if (某个条件为真)
执行一个任务
```

这是 if 的基本形式。

我们可以扩展它来表示

```
if (一个条件为真)
执行一个任务
否则如果它不满足上述条件
执行不同的任务
```

以下是一些演示此点的 Python 代码：

```
number = 5
if number > 3:
print('大于 3')
number = 5
if number > 3:
print('大于 3')
else:
print('不大于 3')
```

将此代码输入程序并运行。输出为“大于 3”并不令人惊讶。

您可以将程序修改为输入要测试的数字，但不要忘记，对于此代码，您需要`number = int(input("输入数字："))`来输入数字。
本节展示了“if”语句在编程中的重要性。现在我们将探讨循环。

循环（for 和 while）
当我们在一个程序中进行许多计算时，对，比如说，十个数字进行类似操作可能有点繁琐。我们可以通过重复类似的代码十次来完成它。我们可以通过编写一段代码然后循环执行相同的代码十次来使这变得更简单。这被称为“for 循环”。我们还将探讨“while”循环。

For 循环
以下是一个 for 循环如何帮助我们示例。

该语句是

```
'for x in 变量
执行一些代码'
```

所以如果我们有一个变量如下
forloopvar1 = [20, 13, 56, 9]

我们可以说

```
for x in forloopvar1: # 遍历 forloop1 并将每个元素放入 x
print(x)  # 这是在循环中的唯一指令
```

输出

```

```

Python 中的“range”指令具有以下通用格式
range(start, stop, step)
其中
“start”是索引的起始值。默认为 0。
“stop”是最后一个要使用的索引减 1。
“step”是索引增加的量。默认为 1。
以下是一个使用“range”指令的示例。
程序从变量 number 和 total 设置为 1 开始循环。

在循环中，它将当前 number 的值乘以运行总。然后它将 1 加到 number 上。因此，它正在计算 1*2*3*4*5*6*7*8*9*10 或“10 的阶乘”（10!）。

```
number = 1
total = 1
for x in range(10): # 这里 start 是 0（默认），stop 是 10-1，step 是 1
total = total * number
number = number + 1
print(total)
```

输出

```

```

你可以用你的科学计算器检查这是 10 的阶乘。

```
for x in range(3, 6): # 从 3 开始到 6-1 结束
print(x)
```

输出

```

```

我们也可以有一个值列表而不是范围，如下一个程序所示。

它遍历值并找到值 46 的索引位置。我们可以看到 46 位于位置 9（从 0 开始计数）。

```
forloopvar1 = [20, 13, 56, 9, 32, 19, 87, 51, 70, 46, 56]
count = 0
for x in forloopvar1:
if x == 46:
break
count = count + 1
print(count)
```

输出

```

```

While 循环
“while”循环的逻辑与我们的 for 循环类似。

在这里，我们说

```
'while x 为真
执行一些代码'
```

因此，我们可以有如下代码，它将不断将 1 加到 count 上，直到 count 不再小于 10。在循环中，用户被要求输入整数。这些整数被添加到一个总和中，在循环结束时打印出来。

```
total = 0;
number = 0

# while 循环循环 10 次
while number < 10 :



# 请用户输入整数
n = int(input('请输入一个数字: '))
total = total + n
number = number + 1
print('总和是 = ', total)
```

所以如果用户输入以下数字，我们将得到总和：

```
请输入一个数字: 1
请输入一个数字: 2
请输入一个数字: 3
请输入一个数字: 4
请输入一个数字: 5
请输入一个数字: 6
请输入一个数字: 7
请输入一个数字: 8
请输入一个数字: 9
请输入一个数字: 10
总和是 =  55
```

在本节中，我们看到了循环的重要性。下一节我们将探讨“switch”语句。

Switch 语句
在 C 编程中，有一个被广泛使用的指令，称为“switch”。然而，由于 Python 中没有 switch 语句，本节将演示一些可以包含到你的程序中以执行相同功能的代码。

switch 语句根据它接收到的变量的值跳转到一段代码。例如，如果你需要对 30 多岁的人、40 多岁的人和 50 多岁的人执行不同的代码，我们可以有以下的代码。这里我们有一个“option”的值，它决定了我们跳转到哪个代码。

这个函数的代码在文件 aswitch3.py 中：

```
aswitch3.py
def switch(option):
    if option == 30:
        print("30 多岁人的代码")
    elif option == 40:
        print("40 多岁人的代码")
    elif option == 50:
        print("50 多岁人的代码")
    else:
        print("选项不正确")
#程序中的主代码部分，在这里输入 30、40 或 50，并调用函数'switch'，该函数使用适当的数字，如下所示。
optionentered = int(input("输入你的选项 (30, 40 或 50 : ) "))
switch(optionentered)
运行此程序并输入'50'给出
输入你的选项 : 50
50 多岁人的代码
```

本节展示了如何在 Python 中执行 switch 语句。我们现在转向 Python 中一个重要的函数库。这个库被称为“numpy”。

使用 Numpy 进行算术运算

Numpy 是一个数学函数库，可以包含到你的 Python 程序中。它在操作数组、读取文本文件和与数学公式一起工作时非常有用。Numpy 可以通过多种方式安装。一种方式是使用命令行中的“pip”，如下所示：

```
pip install numpy
```

它在操作矩阵（或具有额外维度的数组）方面特别有用。我们之前看到的数组是一维数组。在本节中，我们将查看具有更多维度的数组。一维数组也可以称为“秩 1 数组”。

```
onedarray = array('i', [10,20,30,40,50])
```

我们使用“import numpy”将 numpy 导入到我们的程序中，并为我们的程序分配一个链接。在这里，我们将链接定义为“np”，因此完整的代码行是

```
import numpy as np
```

numpy 函数“shape”返回数组的维度。所以如果你的数组被定义为

```
b = np.array([[1,2,3],[4,5,6]])
```

那么这个数组将是一个 2x3 矩阵（两行三列），如下所示：

```
[[1 2 3]
[4 5 6]]
```

所以如果你现在输入

```
print(b.shape)
```

你会得到

```
(2, 3)
```

作为形状。

这个函数的代码在文件 numpy1.py 中：

```
import numpy as np
a = np.array([1, 2, 3])   # 创建一个秩 1 数组
print(type(a))            # 打印 ""
print(a.shape)            # 打印 "(3,)"
print(a[0], a[1], a[2])   # 打印 "1 2 3"
a[0] = 5                  # 修改数组中的一个元素
print(a)                  # 打印 "[5, 2, 3]"
b = np.array([[1,2,3],[4,5,6]])    # 创建一个秩 2 数组
#1 2 3
#4 5 6

#参考元素从 0 开始计数

#所以 b[1, 2]是第 1 行（第 2 行）第 2 列（第 3 列）
#所以如果你打印 b[1, 2]，你得到 6
print("b[1, 2] follows")
print(b[1, 2])
print(b.shape)                     # 打印 "(2, 3)" 2 行 3 列
print(b[0, 0], b[0, 1], b[0, 2])   # 打印 "1 2 3"
print(b[1, 0], b[1, 1], b[1, 2])   # 打印 "4 5 6"
print(b[0, 0], b[0, 1], b[1, 0])   # 打印 "1 2 4"
```

矩阵的正常数学表示如下所示：

![../images/515548_1_En_1_Chapter/515548_1_En_1_Figa_HTML.jpg](img/515548_1_En_1_Figa_HTML.jpg)

这是我们在前面的代码中使用以下代码行定义的：

```
b = np.array([[1,2,3],[4,5,6]])    # 创建一个秩 2 数组
```

矩阵算术可以通过查看现实生活中的例子来理解。以下是一个计算机公司的三个人的销售表。

在店内的销售

```
人员     笔记本电脑     打印机
Joe         4              5
Mary        6              7
Jen         7              9
```

下一个表显示了每个人在线销售了多少笔记本电脑和打印机。

在线销售

```
人员     笔记本电脑     打印机
Joe           6           22
Mary          21          24
Jen           41          17
```

这些表可以表示为以下矩阵。我们将第一个矩阵中的每个项与第二个矩阵中相应的项相加，得到第三个矩阵中显示的总数。

![../images/515548_1_En_1_Chapter/515548_1_En_1_Figb_HTML.jpg](img/515548_1_En_1_Figb_HTML.jpg)

下一个表显示了每个人销售的笔记本电脑和打印机的总数。

总体/总销售

```
人员    笔记本电脑     打印机
Joe         10            27
Mary        27            31
Jen         48            26
```

如果每个人在下一个月将他们的总销售额翻倍，我们只需将他们的当前销售额总数乘以 2，如下所示：

![../images/515548_1_En_1_Chapter/515548_1_En_1_Figc_HTML.jpg](img/515548_1_En_1_Figc_HTML.jpg)

我们现在查看他们第一个月的总额，并有一个包含笔记本电脑和打印机成本的另一个表。

总销售额

```
人员      笔记本电脑     打印机           单价列表及其单价
Joe          10          27                    笔记本电脑          200
Mary         27          31                    打印机          25
Jen          48          26
```

我们可以通过将每个人销售的笔记本电脑总数乘以其成本来计算每个人为公司赚多少钱。然后我们将他们销售的打印机总数乘以其成本，然后将这两个数相加。以下表格和相应的矩阵表示如下所示：

```
销售额成本
Joe         10x200 + 27x25 = 2975
Mary        27x200 + 31x25 = 3875
Jen         48x200 + 26x25 = 4775
```

在矩阵乘法中有一个规则。
第一个矩阵的列数必须等于第二个矩阵的行数。
所以如果我们说一个矩阵是 2x3（两行三列），那么它可以乘以一个 3x2 或 3x3 或 3.4 等矩阵。它不能乘以 2x3 或 2x4 或 4x2 或 4x3 等。

![../images/515548_1_En_1_Chapter/515548_1_En_1_Figd_HTML.jpg](img/515548_1_En_1_Figd_HTML.jpg)

在上面的图中的乘法中，我们看到它是(3x2) x (2x1)产生一个(3x1)矩阵。

Numpy 计算
列表 1-1 到 1-5 是一些程序，展示了使用矩阵进行基本的 numpy 计算。

添加两个 2x2 矩阵。

```
import numpy as np
a = np.array(([3,1],[6,4]))
b = np.array(([1,8],[4,2]))
c = a + b
print('矩阵 a 是')
print(a)
print('矩阵 b 是')
print(b)
print('矩阵 c 是')
print(c)
Listing 1-1
numpmat.py
```

这将输出

```
矩阵 a 是
[[3 1]
[6 4]]
矩阵 b 是
[[1 8]
[4 2]]
矩阵 c 是
[[ 4  9]
[10  6]]
```

添加一个 2x3 矩阵到另一个 2x3 矩阵。



```
import numpy as np
a = np.array(([1,2,3],[4,5,6]))
b = np.array(([3,2,1],[6,5,4]))
d = a + b
c = 2*a
print('矩阵 a 是')
print(a)
print('矩阵 b 是')
print(b)
print('矩阵 d 是')
print(d)
print('矩阵 c 是')
print(c)
列表 1-2
numpmat2.py
```
This outputs

```
矩阵 a 是
[[1 2 3]
[4 5 6]]
矩阵 b 是
[[3 2 1]
[6 5 4]]
矩阵 d 是
[[ 4  4  4]
[10 10 10]]
矩阵 c 是
[[ 2  4  6]
[ 8 10 12]]
```
向一个 2x2 矩阵中添加一个 2x2 矩阵，两者都是浮点数。

```
import numpy as np
a = np.array(([3.1,1.2],[6.3,4.5]))
b = np.array(([1.3,8.6],[4.9,2.8]))
c = a + b
print('矩阵 a 是')
print(a)
print('矩阵 b 是')
print(b)
print('矩阵 c 是')
print(c)
列表 1-3
numpmat3.py
```
This outputs

```
矩阵 a 是
[[3.1 1.2]
[6.3 4.5]]
矩阵 b 是
[[1.3 8.6]
[4.9 2.8]]
矩阵 c 是
[[ 4.4  9.8]
[11.2  7.3]]
```
将一个 3x2 矩阵乘以一个 2x1 矩阵。

```
import numpy as np
a = np.array(([1,2],[4,5],[6,8]))
b = np.array(([3],[6]))
c = np.matmul(a,b) #matmul 是 numpy 的矩阵乘法函数
print('矩阵 a 是')
print(a)
print('矩阵 b 是')
print(b)
print('矩阵 c 是')
print(c)
列表 1-4
numpmat4.py
```
This outputs

```
矩阵 a 是
[[1 2]
[4 5]
[6 8]]
矩阵 b 是
[[3]
[6]]
矩阵 c 是
[[15]
[42]
[66]]
```
将一个 3x2 矩阵乘以一个 2x3 矩阵。
如果你用笔和纸手动做，你会这样做：

![../images/515548_1_En_1_Chapter/515548_1_En_1_Fige_HTML.jpg](img/515548_1_En_1_Fige_HTML.jpg)

注意你手动乘法的方式，第一行乘以第一列，第一行乘以第二列，第一行乘以第三列，然后是第二行，然后是第三行。当然，如果你使用 numpy 的 matmul 函数，所有这些都会为你完成。

```
import numpy as np
a = np.array(([1,2],[3,4],[5,6]))
b = np.array(([7,8,9],[10,11,12]))
c = np.matmul(a,b)
print('矩阵 a 是')
print(a)
print('矩阵 b 是')
print(b)
print('矩阵 c 是')
print(c)
列表 1-5
numpmat5.py
```
This outputs

```
矩阵 a 是
[[1 2]
[3 4]
[5 6]]
矩阵 b 是
[[ 7  8  9]
[10 11 12]]
矩阵 c 是
[[ 27  30  33]
[ 61  68  75]
[ 95 106 117]]
```
本节探讨了 Python 中重要的 numpy 数学函数。

数学绘图函数

以我们向程序中包含 numpy 库的方式，我们还可以包含名为“matplotlib.pyplot”的绘图库，这样我们就可以通过以下代码访问图形函数库：

```
import matplotlib.pyplot as plt
```

在我们的程序中，这使 plt 成为 matplotlib.pyplot 的指针。

您可以使用“pip”指令安装 matplotlib：

```
pip install matplotlib
```

此处的程序将绘制一个图表，显示人们在考试中获得的分数。

此函数的代码在文件 mp1a.py 中：

```
mp1a.py
import matplotlib.pyplot as plt

# x 值：
marks = list(range(0, 100, 10)) #marks (x 值)分为 100 以内的等值
print(marks) #打印前一条指令计算出的值
```

这将产生

```
[0, 10, 20, 30, 40, 50, 60, 70, 80, 90]

# y 值：
people = [4, 7, 9, 17, 22, 25, 28, 18, 6, 2]

# 标记坐标轴
plt.xlabel('marks')
plt.ylabel('people')
plt.plot(marks, people)
plt.show()
```
并输出

```
[0, 10, 20, 30, 40, 50, 60, 70, 80, 90]
```
这些绘制了图 1-1 中所示的图表。

![../images/515548_1_En_1_Chapter/515548_1_En_1_Fig1_HTML.png](img/515548_1_En_1_Fig1_HTML.png)

图 1-1
绘制(x,y)点的示例

从图中我们可以看到，大多数人获得了大约 30 到 70 分的分数，这是预期的。少数人得了低分，只有少数人得了高分。
下一个程序，mp2aa.py，在同一个坐标轴上绘制两个图表。在这里，我们绘制了女性和男性的考试成绩。我们将女性用一种颜色绘制，男性用另一种颜色。

此函数的代码在文件 mp2aa.py 中：

```
mp2aa.py
import matplotlib.pyplot as plt

# x 值：
marks = list(range(0,100,10)) #marks (x 值)分为 100 以内的等值

# y 值（位于每个 x 范围内的学生人数）：
male = [4, 7, 9, 17, 22, 25, 28, 18, 6, 2]
female = [2, 5, 8, 13, 28, 25, 23, 20, 18, 12]
plt.xlabel('marks')
plt.ylabel('number of students')
plt.title('男性和女性考试成绩比较')
#绘制女性图表
plt.plot(marks, female, label="female")
plt.plot(marks, female, "ob")
#绘制男性图表
plt.plot(marks, male, label="male")
plt.plot(marks, male, "or")
plt.legend()
plt.show()
```
这将产生以下图 1-2 中所示的图表。

![../images/515548_1_En_1_Chapter/515548_1_En_1_Fig2_HTML.png](img/515548_1_En_1_Fig2_HTML.png)

图 1-2
绘制两个图表的示例

下一个程序，ml1pj.py，在同一个坐标轴上绘制三个图表。在这里，我们绘制 y = sin(x)，y = 2sin(x)，和 y = cos(x)。我们用不同的颜色绘制每个图表。
这展示了 matplotlib 中可用的一些数学函数。

此函数的代码在文件 ml1pj.py 中：

```
ml1pj.py
import matplotlib.pyplot as plt
import numpy as np
X = np.linspace(0, 2 * np.pi, 50, endpoint=True) #将 x 值设置为 pi 的倍数
F1 = 2 * np.sin(X) #y = 2sin(x)
F2 = np.sin(X) #y = sin(x)
F3 = np.cos(X) #y = cos(x)
plt.plot(X, F1, color="blue", linewidth=2, linestyle="-")
plt.plot(X, F2, color="red", linewidth=2, linestyle="-")
plt.plot(X, F3, color="green", linewidth=2, linestyle="-")
plt.plot(X, F1, label="2sin(x)")
plt.plot(X, F2, label="sin(x)")
plt.plot(X, F3, label="cos(x)")
plt.legend()
plt.show()
```
这将产生图 1-3。

![../images/515548_1_En_1_Chapter/515548_1_En_1_Fig3_HTML.png](img/515548_1_En_1_Fig3_HTML.png)

图 1-3
绘制三个图表

本节展示了 matplotlib 在 Python 中的重要性。

用户编写的函数
除了有为你定义的函数（如 numpy 或 Matlab）之外，你还可以为自己定义函数。

函数的格式如下：

```
def funcname(arguments)
```

其中 funcname 是你想给函数取的名字，参数是你需要传递给函数的信息。参数的实际内容可能会因函数的不同调用而不同。
如果你想将值返回给函数的调用者，你可以使用 return 命令来完成。

此函数的代码在文件 tst16b.py 中：

```

# 定义我们的 3 个函数
def func1():
#基本函数，输出一个字符串
print("This is from func1")
def func2(name, pretax):
#计算某人缴税后的工资
aftertax = pretax * 0.85
print("%s This is from func1, Your salary after tax is %f"%(name,aftertax))
def func3(first,second,third):
#对提交的 3 个数字进行简单算术计算
return 3.5*first + second/2 - third



# 调用 func1
func1()
# 调用 func2
func2("Bernard", 23.78)
# 调用 func3
x = func3(1,2,3)
print(x)
```

This outputs

```
This is from func1
Bernard This is from func1, Your salary after tax is 20.213000
1.5
```

实际上，你将在程序中定义的函数将比之前的更复杂，因为在前面的情况下，在程序的主体中直接编写代码与调用函数一样容易。

文件访问
在 Python 程序中，我们可以创建、读取、写入、更新和删除文件。
我们将使用“数学图函数”部分中描述的 matplotlib 的绘图函数。同样，要在 Python 程序中使用 matplotlib，我们需要在程序开始时添加以下代码行。

以下程序，re11pjc.py，读取 pjfiley.txt 文件，该文件包含以下 11 行数据：

```
#pjfiley.txt
a#This is my linexxxxxxxxxxxxxx
b#second linexxxx
c#third linexx
d#fourth linexxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
e#fifth line
f#sixth
g#seventh
h#eighth
i#nineth
j#tenth
k#eleventh
```

程序打开文件，并将文件指针存储在“fhand”中。然后执行一个 for 循环，从文件中读取每一行，并将当前行存储在“line”中。程序的目标是找到以字符“k”开头的行。当找到时，它将打印出该行的其余部分。它使用“line.split”函数在遇到“#”字符时拆分行。然后，“k”存储在“a”中，行的其余部分存储在“b”中。

```
#re11pjc.py
fhand = open('pjfiley.txt')

# 读取文件中的每一行
for line in fhand:
if line[0]=='k': # 当前行的第一个字符是 'k' 吗？
a,b = line.split('#') # 将行拆分为两部分，由行中的 '#' 分隔
print(b)
fhand.close()
this prints
eleventh
```

由于以 k 开头的行是 k#eleventh，当我们将其在 # 的两边拆分时，我们将“k”存储在存储位置“a”中，将“eleventh”存储在存储位置“b”中。

以下程序读取 Peoplex.txt 文件，该文件包含以下内容：

```
#Peoplex
a-Jones-37-accountant
b-Smith-42-HR
c-Allen-28-Secretary
d-Bradley-26-Programmer
e-Edwards-41-Programmer
f-King-35-S/W engineer
g-Price-39-H/W engineer
h-Roberts-52-Manager
i-Foster-44-Analyst
j-Shannon-24-Programmer
k-Lewis-27-Receptionist
```

这是一个包含公司员工信息的数据文件。每一行用于一个员工。行中的第一个字符是参考字符，它唯一地标识了员工。行中的其他字段标识他们的姓名、年龄和职位。每个字段由“-”字符分隔，我们使用该字符通过 line.split() 函数来分隔字段。

以下程序遍历文件以找到用户指定的 ID 的员工。当程序找到它时，它将行拆分为单独的字段。我们可以通过连接这些字段来打印出这些数据。

```
#re11pjd.py
fhand = open('Peoplex.txt')

# 用户被要求输入他们希望读取的行的 ID 字符。
n = input('Enter an ID: ')
for line in fhand:
if line[0]==n:
a,b,c,d = line.split('-') # 找到指定的行，将其拆分为 4 个部分
print(b+' '+c+' '+d) # 连接第 2、3 和 4 个部分
fhand.close()
```

如果我们输入“d”，我们得到以下输出

```
Enter an ID: d
Bradley 26 Programmer
Amend a field in one of the lines
```

文件 pjfilezi.bin 包含以下数据：

```
a-Jones-37-accountant
b-Smith-33-welder
c-Allen-28-Secretary
d-Bradley-26-Programmer
```

我们想要修改其中一个条目的年龄和职位描述。

以下代码执行此操作。我们想要使用一种更新文件的方法。这种方法读取文件，并将每一行写入另一个文件。当完成此操作后，它将新文件复制到原始文件中。

```
#re11pjdga.py
finphand = open('pjfilezi.bin','r') # 输入文件
fouthand = open('pjfilezo.bin','w') # 输出文件
# 要求用户输入要修改的行的 ID。
n = input('Enter an ID: ')
# 我们想要将年龄和职位描述更新为以下值。
age = input('Enter age: ')
desc = input('Enter job description: ')

# 根据输入的 ID 找到正确的行
for line in finphand:
if line[0]==n:

# 我们找到了正确的行
a,b,c,d = line.split('-') # 将行拆分为其 4 个部分。
print(a) # ID
print(b) # 姓名
print(c) # 年龄
print(d) # 职业
print(b+' '+c+' '+d) # 连接并打印第 2、3 和 4 个部分

# 更新
c=age
d=desc
print(b+' '+c+' '+d) # 打印修改后的行
line=(a+'-'+b+'-'+c+'-'+d+'\n') # 存储修改后的行
fouthand.write(line) # 将行写入输出文件
else:

# 未找到要修改的行，因此将此行写入输出文件
fouthand.write(line)
fouthand.close()
finphand.close()
# 关闭并重新打开文件，并将输出文件复制到输入文件
file1 = open("pjfilezo.bin", "r")
file2 = open("pjfilezi.bin", "w")
l = file1.readline()
while l:
file2.write(l)
l = file1.readline()
file1.close()
file2.close()
```

如果我们运行程序并输入“c”作为 ID，然后更改年龄为 32 并将职位描述更改为 welder，我们得到以下输出

```
Enter an ID: c
Enter age: 32
Enter job description: welder
c
Allen

Secretary
Allen 28 Secretary
Allen 32 welder
```

以下程序从文件中读取数据，并使用 matplotlib 绘制图形。

程序在不同阶段打印出不同的存储位置，以便用户可以监控程序正在做什么。这些内容在图形绘制后显示。以下程序从 output.txt 文件中读取以下内容：

```
2.4*x+7.9
0, 20
```

第一行是要绘制的方程（y = 2.4 * x + 7.9）。

第二行是用于绘图的 x 值范围。

```

#readfilec2.py###################
```

程序读取以下两行：

```
import matplotlib.pyplot as plt
import numpy as np
fhand = open('output.txt','r')
lines = [' ',' ']
count = 0
# 将两行存储在 lines[0] 和 lines[1] 中
for line in fhand:
lines[count] = line
count = count + 1
print('lines[0] The first line read from output.txt')
print(lines[0])
print('lines[1] The second line read from output.txt')
print(lines[1])
# 从每行中删除换行符
l1 = lines[0].rstrip('\n')
l2 = lines[1].rstrip('\n')
print('l1 The first line read from output.txt with newline character removed ')
print(l1)
print('l2 The second line read from output.txt with newline character removed ')
print(l2)
```

```
Import matplot lib is required only when we use this function, try to put the above blocks of code in different modules and import all into another file and plot
def graph(formula, x_range):

# 绘制图形的函数
x = np.array(x_range)
y = eval(formula) # 评估公式以给出 y 值
plt.xlabel('x values')
plt.ylabel('y values')
plt.title('Line Graph ')
plt.plot(x, y)
plt.show()
# 获取第二行并将两个点存储在 aint 和 bint 中
aint=int(l2[3])
#b = 0
bint=int(l2[0])



# 使用方程和范围作为参数调用图形绘制函数
graph(l1, range(bint, aint))
```

程序
生成了如图 1-4 所示的图形。

![../images/515548_1_En_1_Chapter/515548_1_En_1_Fig4_HTML.png](img/515548_1_En_1_Fig4_HTML.png)

图 1-4
y = 2.4x + 7.9 的图像

该程序输出以下内容：

```
lines[0] 从 output.txt 读取的第一行
2.4*x+7.9
lines[1] 从 output.txt 读取的第二行
0, 20
l1 从 output.txt 读取的第一行，已移除换行符
2.4*x+7.9
l2 从 output.txt 读取的第二行，已移除换行符
0, 20
```

回归
下一个程序绘制了回归线和用于回归计算的四个点。
回归是将一系列点近似到一条直线。因此，这里的点是 (1,2)，(2,5)，(3,6) 和 (4,9)。这些点的回归线已经计算为 y = 0 + 2.2x。这些信息已存储到三个文件中，由程序读取。直线和四个点绘制在图上以说明回归。
以下程序从三个文件中获取数据。
第一个文件包含四个点的 x 和 y 坐标。
第二个包含点的回归线。
第三个是点的数量。
程序在不同阶段打印各种存储位置，以便用户可以监控程序正在做什么。这些在图形绘制后显示。

以下程序读取的文件及其内容：

```
capm.bin
1.000000     2.000000
2.000000     5.000000
3.000000     6.000000
4.000000     9.000000
capm2.bin
0.000000+2.200000*x
capm2cnt.bin

```

程序使用两种方法访问文件：

```
fhand = open('capm2.bin','r')
```

和

```
z = np.loadtxt("capm2cnt.bin")
#readfile7a2.py
import matplotlib.pyplot as plt
import numpy as np
fhand = open('capm2.bin','r') #包含计算出的回归方程的文件

# 'capm.bin' 是包含坐标点的文件

# 'capm2cnt.bin' 是包含坐标点数量的文件
z = np.loadtxt("capm2cnt.bin") #读取点数量并存储在 z 中
print("从 capm2cnt.bin 读取的数据")
print("z 以下")
print(z)
a = z # 这是坐标点的数量
zint = int(a) # 将数字转换为 int
print("zint 以下")
print(zint)
count = 0
y = np.loadtxt("capm.bin") # 读取 4 个点并存储在 y 中
print("从 capm.bin 读取的数据")
print(y)

# y 现在包含 4 个点的 x 和 y 值
#[[1\. 2.]

# [2\. 5.]

# [3\. 6.]

# [4\. 9.]]
#使用 zint 作为点的计数来初始化两个数组
xvals = [0]*zint
yvals = [0]*zint
print("xvalsfirst")
print(xvals)
print("yvalsfirst")
print(yvals)
#分离 x 和 y 值
for x in range(zint):
a,b = y[x]
xvals[x] = a
yvals[x] = b
print("xvals")
print(xvals)
print("yvals")
print(yvals)
plt.plot(xvals, yvals, "ob")

# 从 'capm2.bin'（由 fhand 指向）读取计算出的回归方程
count = 0
for line in fhand:
line = line.rstrip() #rstrip() 从字符串末尾删除空格字符
print(line) # 计算出的回归方程

# 设置图形的 x 值
x = np.linspace(-5,5,10)
print('x 以下')
print(x)
print('line 以下')
print(line)
#line 是 0.000000+2.200000*x
a = 'y='
b = a + line # b 是 y = 0.000000+2.200000*x
print(b)

# line 包含回归方程

# The eval command carries out the function contained in 'line'. In this case it is 'y = 0.0 + 2.2*x'

# It takes the values of x from the x = np.linspace(-5,5,10) code above and calculates y values.
y= eval(line) # 使用回归方程从上面的 x 值计算 y 值
print('y 以下')
print(y)
plt.plot(x, y, '-r', label=b)
#绘制回归线和四个点
plt.title(b)
plt.xlabel('x', color='#1C2833')
plt.ylabel('y', color='#1C2833')
plt.legend(loc='upper left')
plt.grid()
plt.show()
```

程序生成了如图 1-5 所示的图形。

![../images/515548_1_En_1_Chapter/515548_1_En_1_Fig5_HTML.png](img/515548_1_En_1_Fig5_HTML.png)

图 1-5
y = 0.0 + 2.2x 的图像

从图中可以看出，所有点都接近直线。我们不仅可以说点接近直线，相当接近直线，或者不太接近直线，我们还可以使用一个数字来告诉我们点有多接近直线。这个数字有一个名字。它被称为“积矩相关系数”，通常缩写为 PMCC。在前面的例子中，如果点在直线上，PMCC 将是 1。由于它们接近直线，PMCC 将类似于 0.92145。我们将在本书的后面部分介绍 PMCC。
该程序的输出如下：

从 capm2cnt.bin 读取的数据

```
z 以下
4.0
zint 以下

```

从 capm.bin 读取的数据

```
[[1\. 2.]
[2\. 5.]
[3\. 6.]
[4\. 9.]]
xvalsfirst
[0, 0, 0, 0]
yvalsfirst
[0, 0, 0, 0]
xvals
[1.0, 2.0, 3.0, 4.0]
yvals
[2.0, 5.0, 6.0, 9.0]
0.000000+2.200000*x
x 以下
[-5\.         -3.88888889 -2.77777778 -1.66666667 -0.55555556  0.55555556
1.66666667  2.77777778  3.88888889  5\.        ]
line 以下
0.000000+2.200000*x
y=0.000000+2.200000*x
y 以下
[-11\.          -8.55555556  -6.11111111  -3.66666667  -1.22222222
1.22222222   3.66666667   6.11111111   8.55555556  11\.        ]
```

本节探讨了 Python 中的文件处理。

总结
本章展示了 Python 编程的基础。它展示了不同的数据类型，它们的定义和属性，执行数学和图形函数的 numpy 和 matplotlib 链接，以及文件处理。
下一章将探讨 C 代码的基础和用法。

练习

1.  在 1.1.1 节的例子中使用与我们的 int 值相同的算术运算

使用

V1 = 2

V2 = 3.5

V3 = 5.1

V4 = 6.75

2.  从 1.1.3 节

创建一个从 1 到 7 的数字列表。打印此列表，然后使用 for 循环（见“For 循环”部分）将下一个七个数字（8 到 14）追加到列表中。

创建一个包含元素 {‘a’ : \one\, ‘b’ :’'two’} 的字典。要求用户输入要测试的键。使用 for 循环（见“For 循环”部分）测试键是否在您的字典中。输出适当的消息以说明是否找到它。

创建一个包含从 2 到 14 的偶数的元组。使用 for 循环（见“For 循环”部分）打印出元素。

3.  从 1.1.10 节

修改文件 workers’ 数据文件程序，以创建一个文件，其中也包含他们的名字后面的初始字母，并在行末添加他们的薪水。

2. C 编程

在本章中，我们将回顾 C 编程语言。如果您计算机上还没有 C 开发环境，您可以免费从 Microsoft 下载它。您可以从 Microsoft 开发工具包 (SDK) 下载。另一种访问 C 的方法是使用 Visual Studio。同样，可以下载其版本。



C 程序格式
列表 2-1 是一个简单的 C 程序，它要求用户输入一个字符，读取该字符，然后将其打印到屏幕上。我们将使用这个程序来展示 C 程序的基本格式。
当你编写了很多程序后，给每个程序一个相关的标题是有帮助的。这个程序被命名为 c1.2readprint.c，"c1.2" 因为它位于第 2 章的第一部分，"readprint" 因为它读取并打印一个字符。程序名称末尾的 ".c" 对于任何 C 程序都是必不可少的。如果没有这个，C 程序将无法编译。编译器将你的程序转换成计算机硬件能理解的机器代码。
在下面的程序中，int main() 将你的代码限定在 {} 和 {} 之间（尽管我们稍后会看到你可以在 main() 部分之外编写一段独立的代码，并从 main() 部分调用它。#include<stdio.h> 是一个命令，告诉编译器将执行 getchar() 和 putchar() 的代码附加到你的可执行程序上。stdio 指的是标准输入输出库。
这个程序中包含了一些注释，展示了/提醒程序中正在执行的操作。它们被写在与 /* 和 */ 之间。正如这里所示，它们可以写在同一行的 C 代码之后，或者写在单独的行上。
代码中的 "printf" 告诉计算机打印双引号之间的任何内容。

getchar 和 putchar 指令读取和打印一个字符。

```
#include 
/* 读取并显示一个数字 */
int main () {
char c; /* 存储读取的字符将被保存在这里 */
printf("Enter character: "); /* 要求用户输入一个字符 */
c = getchar(); /* 读取字符 */
printf("Character entered: "); /* 告诉用户程序读取了什么字符 */
putchar(c); /* 写入字符 */
return(0);
}
列表 2-1
c1.2readprint.c
```

char c; 指令意味着你在程序中预留了一个位置，用于存储读取的字符。c 可以在程序中被称为“变量”。在代码 c=getchar() 中，等号 = 表示“赋值”。所以这条指令的意思是获取字符并将其赋值给变量 c。输入一个字符。你的程序应该回复你输入的字符。现在输入你的第一个名字。会发生什么？getchar() 只读取一个字符，它只会将你输入的第一个字符存储在程序中的 char c 数据存储中。注意程序中的注释，它们告诉你正在发生什么。

加法运算

在列表 2-2 中，我们要求用户输入两个整数。然后我们将这些数相加并打印结果。然后我们要求用户输入两个浮点数，我们将这些数相加并显示结果。

```
#define _CRT_SECURE_NO_WARNINGS
#include
int main()
{
int int_number1, int_number2, itotal; /* 整数存储区域 */
float float_number1, float_number2, ftotal; /* 浮点数存储区域 */
/* 要求用户输入两个整数 */
printf("Please enter an integer number:\n ");
scanf("%d", &int_number1); /* 读取整数 */
printf("You entered %d\n", int_number1);
printf("Please enter another integer number: \n");
scanf("%d", &int_number2); /* 读取整数 */
printf("You entered %d\n", int_number2);
/* 将两个数相加到 'total' 中并显示结果 */
itotal = int_number1 + int_number2; /* 相加两个数 */
printf("total is %d\n", itotal);
/* 要求用户输入两个浮点数（小数） */
printf("Please enter a float number:\n ");
scanf("%f", &float_number1); /* 读取小数 */
printf("You entered %f\n", float_number1);
printf("Please enter another float number: \n");
scanf("%f", &float_number2); /* 读取小数 */
printf("You entered %f\n", float_number2);
/* 将两个数相加到 'total' 中并显示结果 */
ftotal = float_number1 + float_number2; /* 相加两个数 */
printf("total is %f\n", ftotal);
return 0;
}
列表 2-2
c1.2addtwodf.c
```

在这个程序中，我们正在读取整数和浮点数。我们使用 int 在程序开始处定义了每个整数数的存储区域，并使用 float 定义了浮点数。我们还指定了存储区域，用于存储我们相加后的总数。对于整数是 itotal，对于浮点数是 ftotal。注意，我们可以在 int 命令之后并列所有我们的存储名称，只要它们都是 int 类型。"类型" 是我们区分数据的方式，例如，整数是 "整数" 或 "int"，而像 "A"、" $" 和 "？" 这样的字符是 "char" 类型。
在这个程序中，我们使用 scanf 从屏幕读取字符，而不是 getchar()。这是因为我们要相加的数可能包含多个字符。scanf 和 printf 中的 %d 指定要读取或写入的整数。在这里的 printf 中，要打印的答案存储在 itotal 或 ftotal 中。

乘法和除法运算

在列表 2-3 中，我们输入两个浮点数。首先，我们将它们相乘并打印结果；然后我们将第一个数除以第二个数并显示结果。

```
#define _CRT_SECURE_NO_WARNINGS
#include 
/* 乘以两个浮点数 */
int main()
{
float this_is_a_number1, this_is_a_number2, total; /* 数字存储区域 */
/* 要求用户输入两个浮点数（小数） */
printf("Please enter a number:\n ");
scanf("%f", &this_is_a_number1); /* 读取数字 */
printf("You entered %f\n", this_is_a_number1);
printf("Please enter another number: \n");
scanf("%f", &this_is_a_number2); /* 读取数字 */
printf("You entered %f\n", this_is_a_number2);
/* 将两个数相乘到 'total' 中并显示结果 */
total = this_is_a_number1 * this_is_a_number2; /* 相乘两个数 */
printf("product is %f\n", total);
/* 将两个数相除到 'total' 中并显示结果 */
total = this_is_a_number1 / this_is_a_number2; /* 相除两个数 */
printf("quotient is %f\n", total);
return 0;
}
列表 2-3
c1.2multdiv.c
```

本节讨论了基本数据和算术操作。下一节将探讨在编程中使用循环的有用性。

for 循环
当我们进行两个数的程序时，如果要对，比如说，十个数做类似的事情，那会有些麻烦。我们可以通过重复相同的代码十次来完成。我们可以通过编写一段代码，然后循环执行相同的代码十次来使这变得简单一些。这被称为“for 循环”。



列表 2-4 是一个示例，说明了如何使用 for 循环来帮助我们。

```
#define _CRT_SECURE_NO_WARNINGS
#include
/* 展示 for 循环 */
main()
{
float this_is_a_number, total; /* 存储数字的区域 */
int i;
total = 0;
/* for 循环循环 10 次 */
for (i = 0; i < 10; i++)
{
/* 要求用户输入浮点数（小数） */
printf("请输入一个数字：\n ");
scanf("%f", &this_is_a_number); /* 读取数字 */
total = total + this_is_a_number;
}
printf("总和是 = %f\n", total);
}
列表 2-4
c1.2for.c
```

for 语句的语法是
for(初始值; 最终值; 增量)
循环体中的代码包含在 for 语句后的 { 和语句后的 } 之间。
在 for 语句中，变量 i 被用作在循环中递增和测试的变量。i 的初始值为 0，如 for 语句的第一部分所示；然后每次循环内的代码完成，i 的值就加 1（这就是 i++ 所做的）。每次循环后，都会测试 i 的值是否达到 10（这是 i<10 部分）。当它达到时，循环停止。因此，在这种情况下，循环体内的代码执行了 10 次。
在代码中，用户被要求输入一个数字。这个数字在每次循环中被添加到 total 中，然后打印出最终值。

Do While 循环

还有另一种类似于 for 循环的方法，但其格式略有不同。循环说“做” - 然后 {} 内又包含一系列命令，以“while …”结束，其中“…”是一个条件，必须为真。当条件不为真时，它会退出循环。所以使用“do”循环来做与我们的 for 循环相同的事情。do 循环中的 i++ 指令只是将 1 添加到 i 当前包含的任何值。要减 1，只需 i--。

```
#define _CRT_SECURE_NO_WARNINGS
#include
/* 展示 do 循环 */
main()
{
float this_is_a_number, total; /* 存储数字的区域 */
int i;
total = 0;
i = 0;
/* do 循环直到 i 的值达到 10 */
do {
printf("请输入一个数字：\n ");
scanf("%f", &this_is_a_number);
total = total + this_is_a_number;
i++;
} while (i < 10);
printf("总和是 = %f\n", total);
}
```

你应该会发现你得到的结果与你的 for 循环程序相同。

在看到循环的有用性之后，我们现在将查看 switches。

Switch 指令
C 语言中另一个有用的指令是 switch。它根据值跳转到代码中的适当位置。在列表 2-5 中，用户可以输入 1 到 5 之间的任何整数。

switch 指令获取值，如果它是 1，则跳转到 `case 1`:；如果它是 2，则跳转到 `case 2`:；依此类推。如果输入的数字不是 1 到 5 之间的整数，则跳转到 `default`: 语句，输出错误消息。

```
#define _CRT_SECURE_NO_WARNINGS
#include 
/* switch 操作的示例 */
int main()
{
int this_is_a_number; /* 存储数字的区域 */
/* 要求用户输入整数 */
printf("请输入 1 到 5 之间的整数：\n ");
scanf("%d", &this_is_a_number);
/* 跳转到与输入数字相对应的适当 case 语句 */
switch (this_is_a_number)
{
case 1:
printf("Case1: 值是: %d", this_is_a_number);
break;
case 2:
printf("Case2: 值是: %d", this_is_a_number);
break;
case 3:
printf("Case3: 值是: %d", this_is_a_number);
break;
case 4:
printf("Case4: 值是: %d", this_is_a_number);
break;
case 5:
printf("Case5: 值是: %d", this_is_a_number);
break;
default:
printf("错误 值是: %d", this_is_a_number); /* 输入的数字不在 1 到 5 之间，因此报告错误 */
}
return 0;
}
列表 2-5
c1.2swi.c
```

你可以做类似的事情，但使用特定的字符而不是数字。然后使用字符作为 case 名称跳转到适当的位置，例如，如果你输入 a，则跳转到 case a:。
最后一部分展示了如何使用 switch 语句跳转到特定的代码片段。下一部分做类似的事情，但使用“if”和“else”代替。

If Else
当程序中需要做出决定，要么执行一个操作，要么执行另一个操作时，我们使用 if 语句。

这些相当简单。基本上，我们说（以下不是实际代码）

```
if (某事为真)
执行任务
```

这是 if 的基本形式。

我们可以扩展它来说

```
if (某事为真)
执行任务
else
执行不同的任务
```

以下是一些 C 代码来演示这一点：

```
#include 
/* if 操作的示例 */
int main()
{
int this_is_a_number; /* 数字存储区域 */
/* 要求用户输入特定的整数 */
printf( "请输入 1 到 10 之间的整数：\n " );
scanf( "%d", &this_is_a_number );
if (this_is_a_number <6)
printf( "这个数字小于 6；\n " );
/* 要求用户输入另一个特定的整数 */
printf( "请输入 10 到 20 之间的整数：\n " );
scanf( "%d", &this_is_a_number );
if (this_is_a_number <16)
printf( "这个数字小于 16\n " );
else
printf( "这个数字大于 15\n " );
return 0;
}
```

创建并测试你的程序。在测试时，一个好的做法是测试每个极限，甚至输入错误的数据。这里没有检查你是否真的输入了指定的范围内。你可以自己添加测试。
“if then else”类型命令的扩展是“if then else if”，其中添加了一个额外的 if 层级。以下是对你最后程序的扩展。

If Else If

列表 2-6 执行与上一个列表相同的 if，但它不是跟一个 else，而是跟一个 else if 来测试另一个选项。

```
#define _CRT_SECURE_NO_WARNINGS
#include 
/* if then else if 操作的示例 */
int main()
{
int this_is_a_number; /* 数字存储区域 */
/* 要求用户输入特定的整数 */
printf("请输入 1 到 10 之间的整数：\n ");
scanf("%d", &this_is_a_number);
if (this_is_a_number < 6)
printf("这个数字小于 6；\n ");
/* 要求用户输入另一个特定的整数 */
printf("请输入 10 到 20 之间的整数：\n ");
scanf("%d", &this_is_a_number);
if (this_is_a_number < 16)
{
printf("这个数字小于 16\n ");
}
else if (this_is_a_number == 20)
{
printf("这个数字是 20\n ");
}
else
{
printf("这个数字大于 15 但不是 20\n ");
}
return 0;
}
列表 2-6
c1.2if.c
```

因此，在这里，它测试输入的数字是否小于 16。如果是，它打印“这个数字小于 16”；否则，它将测试数字是否等于 20。如果是，它打印出“这个数字是 20”。否则，它打印出“这个数字大于 15 但不是 20”。

在看到“if”语句的有用性之后，我们现在将转向数组。

数据数组
在程序中存储数据还有另一种方法，而不是仅仅在单个位置。这些被称为“数组”。它们可以定义为“int”，其中数组的所有元素都是整数。它们也可以是“char”，其中所有元素都是字符。还有其他类型，我们将在以后看到。我们使用方括号中的数组长度定义一个整数数组，例如，int arr[8] 表示一个包含八个元素的数组。在这种情况下，“arr”是数组的名称。

列表 2-7 展示了如何读取八个整数并将它们存储在数组中。



```
#define _CRT_SECURE_NO_WARNINGS
#include
/* 程序用于展示数组的使用 */
int main()
{
int arr1[8]; /* 定义一个包含 8 个整数的数组 */
int i;
/* 要求用户输入 8 个整数 */
printf("请输入 8 个整数\n");
for (i = 0; i < 8; i++)
{
scanf("%d", &arr1[i]);  /* 将输入的整数读入 arr1[i] */
}
/* 打印数组的所有内容 */
printf("您的 8 个数字是 \n");
for (i = 0; i < 8; i++)
{
printf("%d ", arr1[i]);
}
printf("\n");
}
列表 2-7
c1.2arr.c
```

创建并测试此程序。它将读取您输入的八个字符并将它们存储在数组“arr1”中。然后读取 arr1 并打印其内容。

为了将字符读入和写入我们的数组，我们将其定义为“char”，并注意我们在 scanf 和 printf 中使用%c，因为%c 期望字符，而%d 期望整数。

```
#define _CRT_SECURE_NO_WARNINGS
#include
/* 程序用于展示字符数组的使用 */
int main()
{
char arr2[10]; /* 定义一个包含 10 个字符的数组 */
int i;
/* 要求用户输入 10 个字符 */
printf("请输入 10 个字符 \n");
for (i = 0; i < 10; i++)
{
scanf("%c", &arr2[i]); /* 将输入的每个字符读入数组 */
}
printf("您的 10 个字符是 \n");
/* 打印数组的所有内容 */
for (i = 0; i < 10; i++)
{
printf("%c ", arr2[i]);
}
printf("\n");
}
```

当编写用于解决数学问题的软件时，数组非常有用。我们可以扩展我们刚刚学到的想法。如果我们说我们刚刚使用的 int 数组是一维的（即，一行中的数字），我们可以有一个二维数组（如矩阵中的数字）。

以下是一个允许您将数据输入到二维数组的程序。它在一个部分中最多可以存储八个整数，在另一个部分中最多存储七个整数。这里定义为 int arr1[7][8]。您可以将其想象成这样：

```
1      2     3     4     5     6     7    8
4      3     4     5     6     7     8    9
0      4     5     6     7     8     9   10
9      5     6     7     8     9    10   11
3      7     8     9    10    11    12   13
8      8     9    10    11    12    13   14
6      9    10    11    12    13    14   15
```

这个数组有七行八列，可以称为 7x8 数组（类似于数学中的 7x8 矩阵）。列表 2-8 将数据读入数组。

```
#define _CRT_SECURE_NO_WARNINGS
#include
/* 2D 数组测试示例 */
int main()
{
int arr1[7][8]; /* 2D 数组 */
int i, j, k, l;
/* 要求用户输入要使用的行数和列数（最多 7 行，最多 8 列） */
printf("请输入行数和列数（最多 7 行，最多 8 列） \n");
scanf("%d %d", &k, &l); /* 存储行数和列数 */
/* 测试用户是否超出了行或列的限制 */
if (k > 7 || l > 8)
{
printf("错误 - 行或列的最大值为 8\n");
}
else
{
/* 要求用户输入数组的所有数据 */
printf("输入数组\n");
for (i = 0; i < k; i++)
{
for (j = 0; j < l; j++)
{
scanf("%d", &arr1[i][j]);
}
}
/* 打印 2D 数组 */
printf("您的数组是 \n");
for (i = 0; i < k; i++)
{
for (j = 0; j < l; j++)
{
printf("%d ", arr1[i][j]);
}
printf("\n");
}
}
}
列表 2-8
c1.2arr2D.c
```

在这个程序中，有几个新的想法。除了二维数组外，我们还有前面看到的嵌套 for 循环的示例。我们还看到了在程序中非常有用的东西。这被称为“数据验证”。如果您查看我们数组的定义，其第一部分有七个整数，第二部分有八个整数。如果用户尝试输入超过八个的数字，会导致程序因错误而失败。我们可以通过检查用户没有输入超过每个部分预期最大整数数量来防止这种情况。这就是第一个“if”语句的作用。程序的第一部分将“行数”存储到 k 中，将“列数”存储到 l 中。if 语句表示如果行数大于七或列数大于八，则输出错误消息并终止程序。符号“||”表示“或”。

2D 数组按行存储。因此，如果您输入上面显示的 7x8 矩阵中的数据并打印第一行，那么您应该得到 1 2 3 4 5 6 7 8。
您可以编写一个快速测试程序来完成此操作。

```
#define _CRT_SECURE_NO_WARNINGS
#include
/* 2D 数组测试示例，带有额外功能 */
int main()
{
int arr1[7][8]; /* 2D 数组 */
int i, j, k, l;
/* 要求用户输入要使用的行数和列数（最多 7 行，最多 8 列） */
printf("请输入行数和列数（最多 7 行，最多 8 列） \n");
scanf("%d %d", &k, &l);
if (k > 7 || l > 8)
{
printf("错误 - 行或列的最大值为 8\n");
}
else
{
printf("输入数组\n");
for (i = 0; i < k; i++)
{
for (j = 0; j < l; j++)
{
scanf("%d", &arr1[i][j]);
}
}
printf("您的数组是 \n");
for (i = 0; i < k; i++)
{
for (j = 0; j < l; j++)
{
printf("%d ", arr1[i][j]);
}
printf("\n");
}
}
/* 打印 2D 数组的第 1 行 */
printf("数组的第 1 行\n");
for (j = 0; j < l; j++)
{
printf("%d ", arr1[0][j]);
}
printf("\n");
}
```

这与您的 2D 数组程序相同，只是在最后它执行了一个额外的操作。

```
for(j=0;j<k;j++)
{
printf("%d ",arr1[0][j]);
}
```

这仅仅打印出 arr[0][0]、arr[0][1]、arr[0][2]、arr[0][3]、arr[0][4]、arr[0][5]、arr[0][6]和 arr[0][7]。这就是 2D 数组中数据存储的方式。如果您想得到第二行，只需将最后一个 for 循环中的 printf(“%d”,arr1[0][j]);改为 printf(“%d”,arr1[1][j]);。
当您编写用于对矩阵执行操作的程序时，二维数组至关重要。

![../images/515548_1_En_2_Chapter/515548_1_En_2_Figa_HTML.jpg](img/515548_1_En_2_Figa_HTML.jpg)

在这里，我们正在将两个 3x2 矩阵相加，以产生另一个 3x2 矩阵。如您从前面的图中所示，我们只是将相应的行和列相加，以在第三矩阵的等效位置产生和。列表 2-9 展示了这一点。第一个矩阵是 matarr1，第二个是 matarr2。您可以看到，这些被预定义具有与前面矩阵相同的值。两个的和被放置到 matadd 中。一个嵌套的 for 循环首先将 matadd 清零。另一个嵌套的 for 循环执行加法。
```



```
/* 矩阵程序 */
/* 添加两个矩阵 */
#define _CRT_SECURE_NO_WARNINGS
#include
int main()
{
int matarr1[3][2] = {
{1, 2},
{3, 4},
{5, 6}
};
int matarr2[3][2] = {
{2, 3},
{4, 5},
{6, 7}
};
int matadd[3][2];/* 矩阵答案 (行 x 列)*/
int i,j,k;
int r1,c1,r2,c2;/* 1st 和 2nd 矩阵的行和列 */
r1=3;
c1=2;
r2=3;
c2=2;
for(i=0;i<r1;i++)
{
for(j=0;j<c2;j++)
{
matadd[i][j]=0;/* 清空矩阵 */
}
}
printf("您的第一个矩阵是 \n");
for(i=0;i<r1;i++)
{
for(j=0;j<c1;j++)
{
printf("%d ",matarr1[i][j]);  /* matarr1 中的第一个矩阵 */
}
printf("\n");
}
printf("您的第二个矩阵是 \n");
for(i=0;i<r2;i++)
{
for(j=0;j<c2;j++)
{
printf("%d ",matarr2[i][j]);  /* matarr2 中的第二个矩阵 */
}
printf("\n");
}
/* 将矩阵的对应元素相加到 matadd 中 */
for(i=0;i<r1;i++)
{
for(j=0;j<c2;j++)
{
for(k=0;k<r2;k++)
{
matadd[i][j] = matarr1[i][j]
+ matarr2[i][j];
}
}
}
/* 输出结果 */
printf("您的矩阵加法结果是 \n");
for(i=0;i<r1;i++)
{
for(j=0;j<c2;j++)
{
printf("%d ",matadd[i][j]);
}
printf("\n");
}
}
Listing 2-9
c1.2matadd.c
```
以下图显示了两个矩阵相乘的机制。对于两个矩阵，第一个矩阵的列数必须等于第二个矩阵的行数。对于以下矩阵，第一个矩阵是 3x2（三行两列），第二个矩阵是 2x1（两行一列），因此它们可以相乘。观察图中的第三个矩阵，你可以看到乘法是如何进行的。

![../images/515548_1_En_2_Chapter/515548_1_En_2_Figb_HTML.jpg](img/515548_1_En_2_Figb_HTML.jpg)

Listing 2-10 使用预置的矩阵 matarr1 和 matarr2 执行前面的乘法。乘法的结果存储在矩阵 matmult 中。最初将其清零。

```
/* 矩阵程序 */
/* 乘法两个矩阵 */
#define _CRT_SECURE_NO_WARNINGS
#include
int main()
{
int matarr1[3][2] = {
{10, 27},
{27, 31},
{48, 26}
};
int matarr2[2][1] = {
{200},
{25}
};
int matmult[3][1]; /* 矩阵答案 (行 x 列)*/
int i,j,k;
int r1,c1,r2,c2; /* 1st 和 2nd 矩阵的行和列 */
r1=3;
c1=2;
r2=2;
c2=1;
for(i=0;i<r1;i++)
{
for(j=0;j<c2;j++)
{
matmult[i][j]=0; /* 清空矩阵 */
}
}
printf("您的第一个矩阵是 \n");
for(i=0;i<r1;i++)
{
for(j=0;j<c1;j++)
{
printf("%d ",matarr1[i][j]); /* matarr1 中的第一个矩阵 */
}
printf("\n");
}
printf("您的第二个矩阵是 \n");
for(i=0;i<r2;i++)
{
for(j=0;j<c2;j++)
{
printf("%d ",matarr2[i][j]); /* matarr2 中的第二个矩阵 */
}
printf("\n");
}
/* 将矩阵的对应元素相乘到 matmult 中 */
for(i=0;i<r1;i++)
{
for(j=0;j<c2;j++)
{
for(k=0;k<r2;k++)
{
matmult[i][j] = matmult[i][j] + matarr1[i][k]
* matarr2[k][j];
}
}
}
/* 输出结果 */
printf("您的矩阵乘法结果是 \n");
for(i=0;i<r1;i++)
{
for(j=0;j<c2;j++)
{
printf("%d ",matmult[i][j]);
}
printf("\n");
}
}
Listing 2-10
c1.2matmult4.c
```

您已经看到了能够扩展我们的数据定义以包括数组的重要性。

函数

有时当您编写程序时，您可能会发现您可能需要在程序的不同地方编写相似的代码行。如果您将这些相似的代码行放在一个单独的地方，并在需要时调用它们，这将使您更容易完成这项工作，并且其他人也更容易理解您的代码。这个单独的代码集称为函数。如果函数每次被调用时都必须执行稍微不同的事情，这也是可以的，因为您可以在每次调用时使用不同的参数来调用函数。以下代码将演示这一点。这是一段相当简单的代码，但它说明了这一点。

```
#define _CRT_SECURE_NO_WARNINGS
#include 
/* 此代码演示了函数的作用 */
/* 此处的函数比较两个数字并说明哪个更大 */
/* 用户输入三个数字，并被告知哪个比哪个大 !*/
void myfunction(int a,int b); /* 函数声明及其参数 */
int first , second, third;
main()
{
/* 请求用户输入要比较的三个数字 */
printf( "请输入第一个整数数字: " );
scanf( "%d", &first );
printf( "请输入第二个整数数字: " );
scanf( "%d", &second );
printf( "请输入第三个整数数字: " );
scanf( "%d", &third );
myfunction(first , second); /* 比较第一个和第二个 */
myfunction(first , third); /* 比较第一个和第三个 */
myfunction(second , third); /* 比较第二个和第三个 */
}
void myfunction(int a,int b)
/* 函数定义在程序的主{}部分之外 */
/* 函数仅比较两个参数 a 和 b，并说明哪个更大*/
{
if(a>b)
printf("%d 大于 %d\n", a,b);
else if (a<b)
printf("%d 大于 %d\n", b,a);
else
printf("%d 和 %d 相等\n", a,b);
}
```

此处的函数称为 myfunction。请注意，它是在 main{} 部分之外定义的。它在程序开始时声明。函数接收两个数字，a 和 b。它比较这两个数字，并说明哪个更大。在程序的主要部分，用户被提示输入三个数字。然后这些数字被输入到 main 部分的 myfunction 调用中。
这是一段相当简单的代码，但它说明了函数是如何使用的。

Listing 2-11 也展示了函数是如何使用的。此代码基于本章“数据数组”部分中编写的程序。它打印出二维数组的特定行。一次函数调用请求函数打印出数组的第二行，另一次调用请求打印出第一行。

```
#define _CRT_SECURE_NO_WARNINGS
#include
/* 函数示例*/
void printarow(int row, int cols, int arr[8][8]);
int main()
{
int arr1[8][8];
int i, j, rows, cols;
/* 请求用户输入行数和列数 */
printf("输入行数和列数（最多 8 行，最多 8 列） \n");
scanf("%d %d", &rows, &cols);
if (rows > 8 || cols > 8)
{
printf("错误 - 行或列的最大值为 8\n");
}
else
{
printf("输入数组\n");
for (i = 0;i < rows;i++)
{
for (j = 0;j < cols;j++)
{
scanf("%d", &arr1[i][j]);
}
}
printf("您的数组是 \n");
for (i = 0;i < rows;i++)
{
for (j = 0;j < cols;j++)
{
printf("%d ", arr1[i][j]);
}
printf("\n");
}
}
printarow(2, cols, arr1); /* 此调用请求打印出第二行（假设您至少有 2 行） */
printf("\n");
printarow(1, cols, arr1); /* 此调用请求打印出第一行 */
printf("\n");
}
void      printarow(int row, int cols, int arr[8][8])
/* 这是一个可以从程序中的任何位置调用的函数 */
/* 可以根据需要多次调用该函数 */
/* 如果需要多次执行相同类型的事情，它可以节省您反复编写相同代码的时间。您只需要调用函数即可 */
{
int j;
printf("行 %d 是 ", row);
for (j = 0;j < cols;j++)
{
printf("%d ", arr[row - 1][j]);
}
}
Listing 2-11
c1.2func.c
```

请注意，在函数中使用的数组名称不必与 main{} 中使用的名称相同。在指令 if(rows>7 || cols>8) 中，|| 表示“或”。因此，在这里，我们说如果用户指定的行数超过七行或列数超过八列，则打印错误并停止程序。在本章末尾，列出了 C 中常用的算术和逻辑符号。
创建并测试此程序。代码假设您至少有两行。您可以将代码修改为根据需要多次调用 printarow。

函数可以向调用者返回一个值。以下代码演示了这一点：

```
#define _CRT_SECURE_NO_WARNINGS
#include 
/* 此代码演示了函数如何返回值 */
/* 此函数计算两个整数的和 */
int add(int a, int b)
{
return a + b;
}
int main()
{
int x, y, sum;
printf("请输入两个整数: ");
scanf("%d %d", &x, &y);
sum = add(x, y);
printf("两个整数的和是: %d\n", sum);
}
```
```


```
/* 函数返回一个答案 */
/* 找出学校一年级中成绩最高的学生 */
#include 
double getmarks(double pupils[]);
int main()
{
double pupil;
/* 班级成绩数组在程序的主要部分中预设 */
double marks[] = { 10.6, 23.7, 67.9, 93.0, 64.2, 33.8 ,57.5 ,82.2 ,50.7 ,45.7 };
/* 调用函数 getmarks。该函数返回最高分，然后存储在 pupil 中 */
pupil = getmarks(marks);
printf("最高分是 = %f", pupil);
return 0;
}
double getmarks(double pupils[])
{
int i;
double highest;
highest = 0;
/* 依次遍历所有学生并存储最高分 */
for (i = 0; i < 6; ++i)
{
if (highest < pupils[i])
highest = pupils[i];
}
return highest; /* 将 highest 中的值返回到函数被调用的地方 */
}
```
The function is called getmarks . It returns a value to the point where it was called. In real-life programs, the function will be called many times from different points in the program. This technique is both efficient and makes the program easier to follow.

字符串
C 语言中的字符串
就像我们已经看过的字符数组一样。主要区别在于字符串在末尾有一个 NULL 字符。这只是为了显示字符串的结束，因为我们必须做一些像比较两个字符串或查找字符串长度的事情。为了找到长度，我们在 string.h 库中有一个为我们编写的函数，这需要一个 NULL 字符在末尾。因此，如果我们定义一个预设的字符串为一个具有特定长度的字符数组，我们需要考虑末尾的 NULL。所以如果我们的字符串中有“tokens”，这个单词有六个字符，所以我们的字符串数组在其定义中必须有七个字符来考虑末尾的 NULL 字符。当我们使用 printf 打印字符串时，我们使用%s 来显示它是一个字符串（我们使用%d 来打印整数或使用%f 来打印浮点数）。
列表 2-12 是一个检查字符串长度（strlen）、复制到另一个（strcpy）、连接两个字符串（strcat）和比较两个字符串内容（strcmp）的程序。

两个字符串的连接就是将一个字符串标记到另一个字符串的末尾。

```
#define _CRT_SECURE_NO_WARNINGS
#include 
#include 
/* 展示字符串操作的程序 strlen, strcpy, strcat, strcmp */
int main() {
char borrow[7] = { 't', 'o', 'k', 'e', 'n', 's','\0' };
char string1[32] = "This is string1";
char string2[16] = "This is string2";
char string3[16];
int  len;
/* 打印字符串的长度 */
len = strlen(string1);
printf("strlen(string1) :  %d\n", len);
len = strlen(string2);
printf("strlen(string2) :  %d\n", len);
len = strlen(string3);
printf("strlen(string3) :  %d\n", len);
/* 将 string1 复制到 string3 */
strcpy(string3, string1);
printf("strcpy( string3, string1) :  %s\n", string3);
len = strlen(string3);
printf("strlen(string3) 在将 string1 复制到 string3 之后 :  %d\n", len);
/* 比较 string1 和 string3（这些应该是相同的）*/
if (strcmp(string1, string3) == 0)
printf("字符串相同\n");
/* 连接 string1 和 string2 */
strcat(string1, string2);
printf("strcat( string1, string2):   %s\n", string1);
/* 连接 string2 到 string1 之后的 string1 的总长度 */
len = strlen(string1);
printf("连接 string2 到 string1 之后的 strlen(string1) :  %d\n", len);
printf("预定义的字符串作为预定义的引号字符: %s\n", borrow);
return 0;
}
列表 2-12
c1.2string.c
```

**在 strlen 中，函数返回字符串的长度。**
**在 strcpy 中，函数将命令中的第二个字符串复制到第一个。**
**在 strcmp 中，函数比较两个字符串的内容，如果它们相等则返回 0。**
**在 strcat 中，函数将第二个字符串标记到第一个字符串的末尾。**
**本节展示了 C 语言中字符串的使用。这一点的扩展是“结构”的定义，如下所示。**

结构

到目前为止使用的变量只是某种类型的单个命名的变量。另一种类型的变量是结构。这是一种包含其内部单独变量的变量。如果你想象一个包含大学学生详细信息的文件，每个学生的详细信息可能包括他们的姓名、学生 ID 以及可能的上次考试成绩。因此，在纸质文件中，这些可能如下所示：

```
id
Name
Percent
```

因此，文件中为每个学生会有一个这样的条目。

下面是一个声明这种结构的程序。然后它将变量名称 s1 和 s2 分配为该类型的定义。然后它为每个结构分配值并打印它们。

```
/* 结构示例程序 */
#define _CRT_SECURE_NO_WARNINGS
#include
#include
/* 定义结构 */
struct Student {
int id;
char name[16];
double percent;
};
int main() {
/* 定义两个类型为“学生”的数据位置 */
struct Student s1, s2;
/* 为 s1 结构分配值 */
s1.id = 56;
strcpy(s1.name, "Rob Smith");
s1.percent = 67.400000;
/* 打印结构 s1 */
printf("\nid : %d", s1.id);
printf("\nName : %s", s1.name);
printf("\nPercent : %lf", s1.percent);
/* 为 s2 结构分配值 */
s2.id = 73;
strcpy(s2.name, "Mary Gallagher");
s2.percent = 93.800000;
/* 打印结构 s2 */
printf("\nid : %d", s2.id);
printf("\nName : %s", s2.name);
printf("\nPercent : %lf", s2.percent);
return (0);
}
```

这可以扩展，所以我们不需要定义单独的条目（s1 和 s2），我们可以在一个定义中定义更多的项。在下面的示例中，我们定义了五个 year9 数组中的项。然后我们用 year9[0]引用第一个学生条目，year9[1]引用第二个学生条目等。（列表 2-13）。

```
/* 结构示例程序（扩展结构）*/
#define _CRT_SECURE_NO_WARNINGS
#include
/* 定义结构 */
struct Student {
int id;
char name[16];
double percent;
};
int main() {
int i;
/* 定义 5 个类型为“学生”的数据位置 */
struct Student year9[5];
for(i=0; i<5; i++)
{
/* 为结构分配值 */
printf("输入学生 ID\n");
scanf("%d",&year9[i].id);
printf("输入学生姓名\n");
scanf("%s",year9[i].name);
printf("输入学生百分比\n");
scanf("%lf",&year9[i].percent);
}
for(i=0; i<5; i++)
{
/* 打印结构 year9[i] */
printf("\nid : %d", year9[i].id);
printf("\nName : %s", year9[i].name);
printf("\nPercent : %lf", year9[i].percent);
}
return (0);
}
列表 2-13
c1.2struct.c
```

这种类型的结构定义在设置文件和写入或读取文件时非常重要。你将在处理文件使用的章节中看到更多关于结构的内容。结构在文件处理中得到了广泛的应用。

变量大小
C 语言中有一个有用的函数，可以告诉你机器上变量的字节数。有时，不同的编译器或软件开发工具对不同结构的大小有不同的定义。这个函数叫做 sizeof。你提供你想要知道大小的变量类型，它返回答案作为字节数。

你也可以提供一个结构作为参数，如果你不知道它的大小（列表 2-14）。

```
/* 使用 sizeof 命令的示例程序 */
#include 
#include 
#include 
int main() {
int sizeofint;
unsigned int sizeofunsint;
float sizeoffloat;
double sizeofdouble;
char sizeofchar;
printf("int 的存储大小 : %zd \n", sizeof(sizeofint));
printf("uns int 的存储大小 : %zd \n", sizeof(sizeofunsint));
printf("float 的存储大小 : %zd \n", sizeof(sizeoffloat));
printf("double float 的存储大小: %zd \n", sizeof(sizeofdouble));
printf("char 的存储大小: %zd \n", sizeof(sizeofchar));
return(0);
}
列表 2-14
sizeof
```

这会打印出 int、unsigned int、浮点数和 double 浮点数的存储大小如下所示：



```
整型存储大小：4
无符号整型存储大小：4
浮点型存储大小：4
双精度浮点型存储大小：8
字符型存储大小：1
```

Goto 命令
在某些情况下，你可能想要跳出你的正常代码序列，例如，如果你在一段代码中发现了一个错误。在这种情况下，你可以定义一个标签，并从你的代码序列中跳转到该标签。

Goto 在编程中不常使用，但如果你想要从程序中快速退出，可以使用它（见列表 2-15）。

```
/* 展示 goto 语句 */
/* a:, b:, c:,d:,e:, f:是程序的模拟。我们将通过将 testvalue 设置为 2 来模拟一个错误 */
#define _CRT_SECURE_NO_WARNINGS
#include 
int main()
{
int i, testvalue;
int x1,x2,x3,x4,x5,x6;
printf("请输入一个数字：\n ");
scanf("%d", &testvalue); /* 读取数字 */
x1 = x2 = x3 = x4 = x5 = x6 = 0;
a:
x1 = 1;
b:
x2 = 1;
if(testvalue == 2)
goto f;
c:
x3 = 1;
d:
x4 = 1;
e:
x5 = 1;
f:
x6 = 1;
printf("x1 = %d, x2 = %d, x3 = %d, x4 = %d, x5 = %d, x6 = %d,   \n",x1,x2,x3,x4,x5,x6);
}
列表 2-15
c1.2goto.c
```

如果你输入 0, 3456, 和 2，这将输出：

```
请输入一个数字：

x1 = 1, x2 = 1, x3 = 1, x4 = 1, x5 = 1, x6 = 1,
请输入一个数字：

x1 = 1, x2 = 1, x3 = 1, x4 = 1, x5 = 1, x6 = 1,
请输入一个数字：

x1 = 1, x2 = 1, x3 = 0, x4 = 0, x5 = 0, x6 = 1,
```

常见的数学和逻辑符号

以下是在 C 代码中使用的数学符号及其含义列表：

```
=   赋值
==  等于
!=  不等于
   大于
=  大于等于
&&  逻辑与
||  逻辑或
!   逻辑非
```

文件访问
本节介绍如何将数据移动到文件和从文件中。文件访问的基本命令是 fopen（打开文件）、fclose（关闭文件）、fread（从已打开的文件中读取数据）和 fwrite（将数据写入已打开的文件）。我们稍后会遇到一两个其他文件命令。
我们将在这里查看这些技术。
我们使用指令 FILE *fp 在程序开始时声明指针。星号，*，表示该变量是一个指针，并且每次我们在程序中访问文件时，我们都使用 fp。我们使用 fopen 命令设置指针的值。
“w”表示我们想要写入文件。fopen 中此处的可能值如下：
“r” = 打开用于读取
“w” = 创建用于写入的文件
“a” = 追加到文件
“r+” = 读取和写入
“w+” = 创建用于读取和写入的文件
“a+” = 打开用于读取和追加
fopen 命令返回一个指针，并将其存储在 fp 中。代码如下。

在这个程序中，我们使用 fwrite 命令向文件写入。

```
fwrite(&s10, sizeof(s1), 1, fp);
```

我们将 s10 中的数据写入 fp 指向的文件。当我们已经将所有数据写入文件后，我们调用

```
fclose(fp);
```

这将关闭 fp 指向的文件。

学生记录文件

本章的下一个程序展示了我们如何将包含不同类型数据的结构写入文件。数据包含学生标识符、他们的姓名和他们的考试成绩。结构如下所示：

```
struct student {
int studentID;
char name[13];
int marks;
};
```

每个学生都有一个这样的结构。第一个程序创建一个包含此数据的文件。每个学生的结构数据在程序开始时设置。

我们首先打开文件。指令是

```
fp = fopen("students.bin", "w");
```

其中 students.bin 是文件名，fp 是文件指针。
我们使用几个 fwrite 调用来向文件写入。

我们关闭文件，然后重新打开它以检查我们写入的内容。在我们的读取中，我们有

```
numread=fread(&s2, sizeof(s2), 1, fp);
```

其中 numread 是读取的结构数。我们期望读取一个结构，如我们的 fread 的第三个参数所示。如果它是 1，则打印记录。如果不是 1，我们检查错误。通过调用 feof(fp) 命令，我们可以检查是否遇到了意外的文件结束。如果是这样，则打印出适当的消息。

最后，我们关闭文件（见列表 2-16）。

```
/* 创建文件并写入记录 */
#define _CRT_SECURE_NO_WARNINGS
#include
/* 定义每个学生的数据结构 */
struct student {
int studentID;
char name[13];
int marks;
};
int main()
{
int i, numread;
FILE *fp;
struct student s1;
struct student s2;
/* 预置每个学生的数据 */
struct student s10 = { 10,"Coster      ",15 };
struct student s11 = { 11,"Harris      ",20 };
struct student s12 = { 12,"Frazer      ",25 };
struct student s13 = { 13,"Kirrane     ",30 };
struct student s14 = { 14,"Marley      ",35 };
struct student s15 = { 15,"OBrien      ",40 };
struct student s16 = { 16,"Brown       ",45 };
struct student s17 = { 17,"Tomlinson   ",50 };
struct student s18 = { 18,"Mulcahy     ",55 };
struct student s19 = { 19,"Coyle       ",60 };
struct student s20 = { 20,"Baxter      ",65 };
struct student s21 = { 21,"Weeks       ",70 };
struct student s22 = { 22,"Owens       ",75 };
struct student s23 = { 23,"Cannon      ",80 };
struct student s24 = { 24,"Parker      ",85 };
/* 打开学生文件 */
fp = fopen("students.bin", "w");
/* 将定义的结构中的每个学生的详细信息写入文件 */
fwrite(&s10, sizeof(s1), 1, fp);
fwrite(&s11, sizeof(s1), 1, fp);
fwrite(&s12, sizeof(s1), 1, fp);
fwrite(&s13, sizeof(s1), 1, fp);
fwrite(&s14, sizeof(s1), 1, fp);
fwrite(&s15, sizeof(s1), 1, fp);
fwrite(&s16, sizeof(s1), 1, fp);
fwrite(&s17, sizeof(s1), 1, fp);
fwrite(&s18, sizeof(s1), 1, fp);
fwrite(&s19, sizeof(s1), 1, fp);
fwrite(&s20, sizeof(s1), 1, fp);
fwrite(&s21, sizeof(s1), 1, fp);
fwrite(&s22, sizeof(s1), 1, fp);
fwrite(&s23, sizeof(s1), 1, fp);
fwrite(&s24, sizeof(s1), 1, fp);
/* 关闭文件 */
fclose(fp);
/* 重新打开文件（在文件开始处）*/
fopen("students.bin", "r");
/* 读取并打印文件上的所有记录 */
for (i = 0;i < 15;i++)
{
numread = fread(&s2, sizeof(s2), 1, fp);   /* 读取到结构 s2 */
if (numread == 1)
{
/* 通过 s2.studentID 等引用结构元素 */
printf("\n 学生 ID : %d", s2.studentID);
printf("\n 姓名 : %s", s2.name);
printf("\n 分数 : %d", s2.marks);
}
else {
/* 如果读取时发生错误，则打印消息 */
if (feof(fp))
printf("读取 students.bin 时出错：意外的文件结束 fp 是 %p\n", fp);
else if (ferror(fp))
{
perror("读取 students.bin 时出错");
}
}
}
/* 关闭文件 */
fclose(fp);
}
列表 2-16
c1.2filewrite2.c
```

列表 2-17 读取并显示文件中的数据。同样，我们打开文件，这次作为只读（在打开调用中为“r”）。

以下代码显示了这一点。

我们在 fread 中指定我们想要将数据读取到程序中的结构中。这里结构是 s2，在程序顶部，我们有与文件写入程序相同的结构定义。在我们的 s2 定义中，我们将其标识为“结构 student”类型。这以与 int 为 numread 定义类型相同的方式定义了类型。



```
/* fileread */
/* reads from file */
/* reads and prints sequentially */
#define _CRT_SECURE_NO_WARNINGS
#include
/*define the structure for each student’s data */
struct student {
int studentID;
char name[13];
int marks;
};
int main()
{
FILE *fp;
struct student s2;
int numread, i;
/* Open students file */
fp = fopen("students.bin", "r");
printf("\nAll students\n");
for (i = 0;i < 15;i++)
{
/* Read each student data from file sequentially */
fread(&s2, sizeof(s2), 1, fp);
/* Print student ID, name and Marks for each student */
printf("\nstudentID : %d", s2.studentID);
printf("\n Name : %s", s2.name);
printf("\nmarks : %d", s2.marks);
}
fclose(fp);
}
Listing 2-17
c1.2fileread3.c
```

Listing 2-18 shows how to
update a record in the file. Here we want to update the student’s record
whose ID is 23 and add 10 to their marks. We move through the file until
we find the correct ID. We then add 10 to their marks in their
structure. At this point, the file pointer is pointing to the next
record, so we have to move it back one record, and then our fwrite will
overwrite the correct record. We move back by one record using the
command

```
fseek(fp,minusone*sizeof(s2),SEEK_CUR);
```

The minusone*sizeof(s2) part of this instruction means go backward by
the length of one
record.

```
/* fileupdate */
/* reads and prints sequentially */
/* reads, updates and prints specific records */
#define _CRT_SECURE_NO_WARNINGS
#include
/*define the structure for each student’s data */
struct student {
int studentID;
char name[13];
int marks;
};
int main()
{
FILE *fp;
long int minusone = -1;
struct student s2;
int numread, i;
/* Open students file */
fp = fopen("students.bin", "r");
printf("\nAll students\n");
for (i = 0;i < 15;i++)
{
/* Read each student data from file sequentially */
fread(&s2, sizeof(s2), 1, fp);
/* Print student ID, name and marks for each student */
printf("\nstudentID : %d", s2.studentID);
printf("\n Name : %s", s2.name);
printf("\nmarks : %d", s2.marks);
}
fclose(fp);
/* Re-open the students file */
fp = fopen("students.bin", "r+");  /* r+ is for update */
printf("\nStudent ID=23\n");
for (i = 0;i < 15;i++)
{
/* Search the file for student with ID of 23 */
fread(&s2, sizeof(s2), 1, fp);
if (s2.studentID == 23)
{
/* Found the student. */
/* update their marks */
/* Print their updated details */
s2.marks = s2.marks + 10;
printf("\nName : %s", s2.name);
printf("\nmarks : %d", s2.marks);
fseek(fp,minusone*sizeof(s2),SEEK_CUR);
fwrite(&s2,sizeof(s2),1,fp);
break;
}
}
/* Go back to the beginning of the file */
fseek(fp, sizeof(s2), SEEK_END);
rewind(fp);
printf("\updated file\n");
/* read and display the updated file*/
for (i = 0;i < 15;i++)
{
fread(&s2, sizeof(s2), 1, fp);
printf("\nName : %s", s2.name);
printf("\nmarks : %d", s2.marks);
}
fclose(fp);
}
Listing 2-18
c1.2fileupdate2.c
```

Listing 2-19 shows how we
can select specific records or numbers of records from the file. We open
the file using fp = fopen(“students.bin”, “r”);. The “r” here means
read-only.
We start by reading all of the files and printing out all of the
data. We then close the file and reopen it. We want to find the student
whose ID is 23\. When we find it, we print it out.
Rather than closing our file and reopening it, we can call rewind
which sets the file back to the beginning. We use fseek(fp, sizeof(s2),
SEEK_END); to get to the end of the file and then rewind(fp); to move
the file pointer back to the beginning.
On this pass of the file, we want to find all of the students whose
marks are above
63\. We, again, set up a for loop to look through each structure on the
file. If the marks are over 63, we print out the student’s name. This
time we don’t break from the for loop because there may be more than one
student with marks over 63.

We then rewind to the start of the program and print out the first three
students in the file. This program shows some of the different select
options we have.

```
/* fileupdate */
/* reads from file */
/* reads and prints sequentially */
/* reads and prints specific records */
#define _CRT_SECURE_NO_WARNINGS
#include
/*define the structure for each student’s data */
struct student {
int studentID;
char name[13];
int marks;
};
int main()
{
FILE *fp;
long int minusone = -1;
struct student s2;
int numread, i;
/* Open students file */
fp = fopen("students.bin", "r");
printf("\nAll students\n");
for (i = 0;i < 15;i++)
{
/* Read each student data from file sequentially */
fread(&s2, sizeof(s2), 1, fp);
/* Print student ID, name and marks for each student */
printf("\nstudentID : %d", s2.studentID);
printf("\n Name : %s", s2.name);
printf("\nmarks : %d", s2.marks);
}
fclose(fp);
/* Re-open the students file */
fp = fopen("students.bin", "r+");  /* r+ is for update */
printf("\nStudent ID=23\n");
for (i = 0;i < 15;i++)
{
/* Search the file for student with ID of 23 */
fread(&s2, sizeof(s2), 1, fp);
if (s2.studentID == 23)
{
/* Found the student. */
/* update their marks */
/* Print their updated details */
s2.marks = s2.marks + 10;
printf("\nName : %s", s2.name);
printf("\nmarks : %d", s2.marks);
fseek(fp,minusone*sizeof(s2),SEEK_CUR);
fwrite(&s2,sizeof(s2),1,fp);
break;
}
}
/* Go back to the beginning of the file */
fseek(fp, sizeof(s2), SEEK_END);
rewind(fp);
printf("\updated file\n");
/* read and display the updated file*/
for (i = 0;i < 15;i++)
{
fread(&s2, sizeof(s2), 1, fp);
printf("\nName : %s", s2.name);
printf("\nmarks : %d", s2.marks);
}
fclose(fp);
}
Listing 2-18
c1.2fileupdate2.c
```

Listing 2-19 shows how we
can select specific records or numbers of records from the file. We open
the file using fp = fopen(“students.bin”, “r”);. The “r” here means
read-only.
We start by reading all of the files and printing out all of the
data. We then close the file and reopen it. We want to find the student
whose ID is 23\. When we find it, we print it out.
Rather than closing our file and reopening it, we can call rewind
which sets the file back to the beginning. We use fseek(fp, sizeof(s2),
SEEK_END); to get to the end of the file and then rewind(fp); to move
the file pointer back to the beginning.
On this pass of the file, we want to find all of the students whose
marks are above
63\. We, again, set up a for loop to look through each structure on the
file. If the marks are over 63, we print out the student’s name. This
time we don’t break from the for loop because there may be more than one
student with marks over 63.

We then rewind to the start of the program and print out the first three
students in the file. This program shows some of the different select
options we have.

```
/* fileupdate */
/* reads from file */
/* reads and prints sequentially */
/* reads and prints specific records */
#define _CRT_SECURE_NO_WARNINGS
#include
/*define the structure for each student’s data */
struct student {
int studentID;
char name[13];
int marks;
};
int main()
{
FILE *fp;
long int minusone = -1;
struct student s2;
int numread, i;
/* Open students file */
fp = fopen("students.bin", "r");
printf("\nAll students\n");
for (i = 0;i < 15;i++)
{
/* Read each student data from file sequentially */
fread(&s2, sizeof(s2), 1, fp);
/* Print student ID, name and marks for each student */
printf("\nstudentID : %d", s2.studentID);
printf("\n Name : %s", s2.name);
printf("\nmarks : %d", s2.marks);
}
fclose(fp);
/* Re-open the students file */
fp = fopen("students.bin", "r+");  /* r+ is for update */
printf("\nStudent ID=23\n");
for (i = 0;i < 15;i++)
{
/* Search the file for student with ID of 23 */
fread(&s2, sizeof(s2), 1, fp);
if (s2.studentID == 23)
{
/* Found the student. */
/* update their marks */
/* Print their updated details */
s2.marks = s2.marks + 10;
printf("\nName : %s", s2.name);
printf("\nmarks : %d", s2.marks);
fseek(fp,minusone*sizeof(s2),SEEK_CUR);
fwrite(&s2,sizeof(s2),1,fp);
break;
}
}
/* Go back to the beginning of the file */
fseek(fp, sizeof(s2), SEEK_END);
rewind(fp);
printf("\updated file\n");
/* read and display the updated file*/
for (i = 0;i < 15;i++)
{
fread(&s2, sizeof(s2), 1, fp);
printf("\nName : %s", s2.name);
printf("\nmarks : %d", s2.marks);
}
fclose(fp);
}
Listing 2-19
c1.2fileselect.c
```

Summary
After reading this chapter and running the programs shown, you should
have a good understanding of how C can help you in your work. The
following chapters implement what has been shown in Chapter 1 and here.

Exercises

1.  For your for loop example, in your for loop program, read in an
    integer number and use it in your for instruction as the limit for the
    loop. Test your amendment by giving it the same number as your original
    for loop program.

2.  Write a program to extend the data array program so
    that you enter and store two separate arrays. Then print out the first
    line of the first array and the first line of the second array.

3.  Write a program similar to the one where you return a value from a
    function. In this case, the function is called to find the average of a
    set of marks. Set up an array in the main part of the program and
    initialize it with nine values. Call your function to calculate the
    average of these numbers. Your function should return the average, and
    this value is stored in the main part of the program and then printed
    out.

4.  Write a program to add another student to the file. Do not just add
    it to the list in the c1.2filewrite2.c program, but write a new program
    to append another student to the file.

3. SQL in C

This chapter introduces the reader to the way the database language,
Structured Query Language
(SQL), can be accessed and used from a C program. It will be
demonstrated how to create the database file. When this is done, the
reader will be able to create database tables. Then, it will be shown how to insert data into the table, how to amend data in the table, how to delete data from the table, and how to print out data held in the table.

Review of SQL and SQLite
SQL (Structured Query Language) is used to access a database. The
easiest way to understand this is to look at an example of a database
table. One such table is shown in the following. This is the table we
will use in this chapter.

A typical database table would contain information about a large number
of people working for the same company. The data for one person is
contained in a “row.” This row holds the person’s ID, their surname,
their age, and their job title (occupation).

id |
 surname |
 age |
 occupation |

| --- | --- | --- | --- | --- | --- | --- | --- | --- |

123 |
 Jones |
 37 |
 Accountant |

125 |
 Smith |
 42 |
 HR |

128 |
 Allen |
 28 |
 Secretary |



131 |
 布拉德利 |
 26 |
 程序员 |

132 |
 爱德华兹 |
 41 |
 程序员 |

133 |
 金 |
 35 |
 软件工程师 |

134 |
 普赖斯 |
 39 |
 硬件工程师 |

136 |
 罗伯茨 |
 52 |
 经理 |

138 |
 福斯特 |
 44 |
 分析师 |

139 |
 肖恩 |
 24 |
 程序员 |

141 |
 刘易斯 |
 27 |
 接待员 |

我们将使用 sqlite3，这是一个关系型数据库管理系统。
这是一个 C 库，作为我们与 SQL 的接口。如果 sqlite3 不在您的计算机上，它可以免费下载。

创建数据库

使用以下代码在 C 程序中创建数据库（创建和运行 C 程序在第 2 章中介绍）：

```
dbcreate = sqlite3_open("test.db",&db);
```

在此调用之后，dbcreate 将包含 0（如果数据库成功打开）或非零值。
如果数据库文件已创建或已存在，则此命令将返回其在“db”中的指针。
这将在当前目录中创建名为 test.db 的数据库文件。我们可以为数据库文件及其表使用相同的名称。

我们使用 SQL 来创建表。在前面的例子中，我们将表称为“Personnel”，因此此 SQL 命令将是

```
CREATE TABLE Personnel (id INT PRIMARY KEY, surname TEXT, age INT, occupation);
```

在这种情况下，ID 是“主键”，它唯一地标识了个人。因此，例如，如果两个人有相同的姓氏，那么他们的主键将不同，这将唯一地标识他们。

我们通过为每个人创建一个单独的“INSERT”语句来创建每个人的行。我们表中的第一个人的定义可以是以下语句

```
INSERT INTO Personnel  VALUES (123, 'Jones', 37, 'Accountant');
```

其中 123 是 id，‘Jones’是姓氏，37 是年龄，‘Accountant’是职业。

如果我们想找到公司中所有程序员的姓名，那么我们将使用一个 SELECT SQL 语句，该语句将表示

```
SELECT surname FROM Personnel WHERE occupation = 'Programmer';
```

我们可以使用“HAVING”选项选择特定的组。在以下情况下，我们想选择年龄大于 25 岁的人。在这里，命令中的“*”表示“每个人”。

```
SELECT * FROM Personnel GROUP BY age HAVING age > 25
```

我们可以使用“UPDATE”命令修改行。在以下示例中，我们想将人员的职业更新为“manager”：

```
UPDATE Personnel SET  occupation = 'manager' WHERE id = 123;
```

最后，我们可以通过指定要删除的行的 ID 来删除行，如下面的“DELETE”命令所示：

```
DELETE FROM Personnel WHERE id = 136;
```

我们将使用 sqlite3 标准软件。
本章中的 C 程序使用在下载 sqlite3 时提供的根本 SQL 接口例程。

使用的三个主要接口例程是
**sqlite3_open**、**sqlite3_exec**和
**sqlite3_close**：

1.  sqlite3_open(“test.db”，&db)；连接到 test.db 数据库文件。这返回一个值以表示连接是否成功。

2.  sqlite3_exec(db, sql, callback, 0, &err_msg)；执行“sql”参数中持有的 SQL 命令。“callback”参数可以是 0，也可以是当 sqlite3_exec 函数返回时调用的函数的名称。然后该函数可以处理 sqlite3_exec 检索的行。&err_msg 返回任何错误消息。

3.  sqlite3_close(db)；关闭数据库连接。

当 sqlite3_open 返回对数据库文件的成功连接时，然后我们可以在文件中创建一个新表或访问现有的表。

4.  sqlite3_errmsg(db)给出错误消息。

```
#include 
#include 
```

这是我们在此程序中需要的两个包含文件。
在程序中，char *sql 是一个命令，它设置一个指针，指向程序存储命令（CREATE、SELECT 等）的位置。
在执行 exec 语句后，命令的状态存储在 rc 中。然后检查它，如果有错误，可以使用 err_msg 将其报告给用户。
SQLITE_OK 是零。
程序在出现错误时返回 1，否则返回 0。
在了解了这些基本概念之后，我们现在可以继续编写程序。

创建表
此程序创建前面描述的“Personnel”表。
实际的数据库是文件`"test.db"`。我们的数据库表添加到这个文件中。

在 3-1 列表中，将插入的八行数据编码到程序中。在后面的程序中，我们将允许用户从命令行手动输入数据。

```
#include 
#include 
int main(void)
{
sqlite3 *db;
char *err_msg = 0;
int rc = sqlite3_open("test.db", &db);/* 打开数据库 */
/* 检查数据库打开请求的状态 */
if (rc != SQLITE_OK)
{
/* 数据库无法打开 */
/* 报告错误 */
fprintf(stderr, "Cannot open database: %s\n",
sqlite3_errmsg(db));
sqlite3_close(db);
return 1;
}
/* 数据库存在，因此我们可以创建我们的表并将其 8 行添加到其中 */
/* 'create table'和 8 个'insert'命令可以一起复制到*sql 指针中 */
/* 每行包含 ID、姓名、年龄和职业 */
char *sql = "DROP TABLE IF EXISTS Personnel;"
"CREATE TABLE Personnel(Id INT PRIMARY KEY, Name TEXT,      Age INT, Occupation);"
"INSERT INTO Personnel VALUES(1, 'Brown', 42,      'accountant');"
"INSERT INTO Personnel VALUES(2, 'Jones', 27,      'programmer');"
"INSERT INTO Personnel VALUES(3, 'White', 30,      'engineer');"
"INSERT INTO Personnel VALUES(4, 'Green', 29,      'electrician');"
"INSERT INTO Personnel VALUES(5, 'Smith', 35,      'manager');"
"INSERT INTO Personnel VALUES(6, 'Black', 21,      'secretary');"
"INSERT INTO Personnel VALUES(7, 'Allen', 41,      'cleaner');"
"INSERT INTO Personnel VALUES(8, 'Stone', 21,      'receptionist');";
rc = sqlite3_exec(db, sql, 0, 0, &err_msg); /* 执行创建表和插入，并检查是否有错误 */
if (rc != SQLITE_OK )
{
/* 发生错误 - 报告错误并关闭程序 */
fprintf(stderr, "SQL error: %s\n", err_msg);
sqlite3_free(err_msg);
sqlite3_close(db);
return 1;
}
sqlite3_close(db); /* 关闭数据库连接 */
return 0;
}
列表 3-1
csqlinsert_datax.c
```

您可以使用本章“选择所有行”部分中描述的**Csqlselect_allx2b.c**程序打印整个表。

如果打印出表，它将看起来像这样：

```
Id = 1
Name = Brown
Age = 42
Occupation = accountant
Id = 2
Name = Jones
Age = 27
Occupation = programmer
Id = 3
Name = White
Age = 30
Occupation = engineer
Id = 4
Name = Green
Age = 29
Occupation = electrician
Id = 5
Name = Smith
Age = 35
Occupation = manager
Id = 6
Name = Black
Age = 21
Occupation = secretary
Id = 7
Name = Allen
Age = 41
Occupation = cleaner
Id = 8
Name = Stone
Age = 21
Occupation = receptionist
```

我们将看到如何在“选择所有行”部分中编写代码以打印出表的内容。
在创建了表之后，我们现在将看到如何插入、修改和删除数据。

插入行
现在我们有了我们的数据库表及其行，我们可能想添加另一行（例如，如果公司刚刚招聘了新员工）。

插入预设行

3-2 列表插入预设行。同样，新行的数据编码到程序中。



```
#include <sqlite3.h>
#include <stdio.h>

int main(void)
{
sqlite3 *db;
char *err_msg = 0;
int rc = sqlite3_open("test.db", &db); /* 打开数据库 */
/* 检查数据库打开状态 */
if (rc != SQLITE_OK)
{
fprintf(stderr, "无法打开数据库: %s\n",
sqlite3_errmsg(db));
sqlite3_close(db);
return 1;
}
/* 插入新行，ID=9，姓名=Wells，年龄=49，职业=教师 */
char *sql = "INSERT INTO Personnel VALUES(9, 'Wells', 49, 'teacher');"; /* 设置插入指令 */
rc = sqlite3_exec(db, sql, 0, 0, &err_msg); /* 执行插入 */
if (rc != SQLITE_OK )
{
/* 发生错误 - 报告错误并关闭程序 */
fprintf(stderr, "SQL 错误: %s\n", err_msg);
sqlite3_free(err_msg);
sqlite3_close(db);
return 1;
}
sqlite3_close(db); /* 关闭数据库连接 */
return 0;
}
列表 3-2
csqlinsert_onex.c
```

插入用户输入的行

接下来的程序，如列表 3-3 所示，插入一行用户输入的数据。用户被提示输入 ID、姓名、年龄和职业。假设用户输入“12”作为 ID，"Pickford"作为姓名，"48"作为年龄，"Welder"作为职业。"INSERT INTO Personnel VALUES( 12, 'Pickford', 48, 'Welder' );" 语句通过程序中的四个用户输入的数据项连接在一起。前面 INSERT 语句中的逗号、括号和引号是单独添加的。

```
#include <sqlite3.h>
#include <stdio.h>

int main(void)
{
sqlite3 *db;
char *err_msg = 0;
int idin,agein; /* 存储 ID 和年龄的区域 */
char namein[13]; /* 存储姓名的区域 */
char occupin[15]; /* 存储职业的区域 */
int rc = sqlite3_open("test.db", &db);/* 打开数据库 */
if (rc != SQLITE_OK)
{
fprintf(stderr, "无法打开数据库: %s\n",
sqlite3_errmsg(db));
sqlite3_close(db);
return 1;
}
/* 用户被要求输入此行的字段 */
printf("输入 id \n"); /* ID */
scanf("%d", &idin);
printf("输入姓名 id \n"); /* NAME */
scanf("%s", &namein);
printf("输入年龄 \n"); /* AGE */
scanf("%d", &agein);
printf("输入职业 \n"); /* OCCUPATION */
scanf("%s", &occupin);
/* 设置 INSERT 命令字符串 */
char str1[200] = "INSERT INTO Personnel VALUES( ";
char str2[] = " ); ";
char str3[2];
char str4[6];
char str5[] = ", ";
char str6[] = "'";
sprintf(str4, "%d", idin); /* ID 值作为字符串 */
sprintf(str3, "%d", agein); /* 年龄值作为字符串 */
/* str1 将包含完整的 INSERT 命令字符串 */
strcat(str1,str4); /* ID */
strcat(str1,str5); /* 逗号 */
strcat(str1,str6); /* 引号 */
strcat(str1,namein); /* 姓名 */
strcat(str1,str6); /* 引号 */
strcat(str1,str5); /* 逗号 */
strcat(str1,str3); /* 年龄 */
strcat(str1,str5); /* 逗号 */
strcat(str1,str6); /* 引号 */
strcat(str1,occupin); /* 职业 */
strcat(str1,str6); /* 引号 */
strcat(str1,str2); /* 关闭括号和分号 */
printf(str1); /* 完成的字符串 */
/* 因此，对于 ID=12，姓名=Pickford，年龄=48 和职业=焊工 */
/* 我们完成的字符串将是：- */
/* INSERT INTO Personnel VALUES( 12, 'Pickford', 48, 'Welder' ); */
char *sql = str1; /* 将完成的字符串移动到 *sql */
rc = sqlite3_exec(db, sql, 0, 0, &err_msg);/* 执行插入 */
if (rc != SQLITE_OK )
{
/* 发生错误 - 报告错误并关闭程序 */
fprintf(stderr, "SQL 错误: %s\n", err_msg);
sqlite3_free(err_msg);
sqlite3_close(db);
return 1;
}
sqlite3_close(db); /* 关闭数据库连接 */
return 0;
}
列表 3-3
csqlinsert_onex2.c
```

如果您使用 **ID=12，姓名=Pickford，年龄=48 和职业=焊工** 运行前面的程序，然后再次使用 ID=12，姓名=Rowley，年龄=34 和职业=工程师运行它，您应该在屏幕上看到“**SQL 错误: UNIQUE constraint failed: Personnel.Id**”，因为您不能为两行或多行使用相同的 ID。

选择行
我们现在有一个程序，如列表 3-4 所示，该程序将显示用户指定的 ID 的单行。与之前用户输入的 INSERT 类似，SELECT 字符串在代码中拼接。在这个程序中，我们使用“SELECT name, age, occupation FROM Personnel WHERE id = ”;。因此，我们使用 ID 来确定要选择的行。

选择预设的行

```
#include <sqlite3.h>
#include <stdio.h>

int callback(void *, int, char **, char **);
int main(void)
{
sqlite3 *db;
char *err_msg = 0;
int rc = sqlite3_open("test.db", &db); /* 打开数据库 */
/* 测试‘open’命令的结果 */
if (rc != SQLITE_OK)
{
fprintf(stderr, "无法打开数据库: %s\n",
sqlite3_errmsg(db));
sqlite3_close(db);
return 1;
}
int idin,idnew;
/* 要求用户输入要选择的行的 ID */
printf("输入当前 ID \n");
scanf("%d", &idin);
/* 开始构建 SELECT 字符串 */
char str1[] = "SELECT name, age, occupation FROM Personnel WHERE id = ";
char str4[10];
char str5[] = ";";
printf("idin = %d\n", idin);
sprintf(str4, "%d", idin); /* 将输入的 id 存储在 str4 中 */
strcat(str1,str4); /* 将 ID 连接到上面的 str1 */
strcat(str1,str5); /* 分号 */
printf("选择语句是 \n"); /* 将字符串输出给用户 */
printf(str1);
printf("\n");
/* 因此，对于 ID=12 */
/* str1 中的完成字符串将是：- */
/* SELECT name, age, occupation FROM Personnel WHERE id = 12; */
char *sql = str1; /* 将完成的字符串移动到 *sql */
/* 执行 SELECT */
rc = sqlite3_exec(db, sql, callback, 0, &err_msg);
/* 测试‘sqlite3_exec’命令的结果 */
if (rc != SQLITE_OK )
{
/* 发生错误 - 报告错误并关闭程序 */
fprintf(stderr, "选择数据失败\n");
fprintf(stderr, "SQL 错误: %s\n", err_msg);
sqlite3_free(err_msg);
sqlite3_close(db);
return 1;
}
sqlite3_close(db);
return 0; /* 关闭数据库连接 */
}
/* 此函数从 sqlite3_exec 调用以打印数据 */
int callback(void *NotUsed, int argc, char **argv,
char **azColName)
{
NotUsed = 0;
for (int i = 0; i < argc; i++)
{
printf("%s = %s\n", azColName[i], argv[i] ? argv[i] : "NULL");
}
printf("\n");
return 0;
}
列表 3-4
csqlselect_onex2b.c
```

如果您选择 ID 为 1，输出将是

```
选择语句是
SELECT name, age, occupation FROM Personnel WHERE id = 1;
Name = Brown
Age = 42
Occupation = accountant
```

选择所有行

以下程序，如列表 3-5 所示，选择 Personnel 表中的所有行。这是通过在命令中使用“SELECT *”来指定的。星号表示选择所有行。

```
#include <sqlite3.h>
#include <stdio.h>

int callback(void *, int, char **, char **);
int main(void)
{
sqlite3 *db;
char *err_msg = 0;
int rc = sqlite3_open("test.db", &db);/* 检查数据库 */
if (rc != SQLITE_OK)
{
/* 发生错误 – 报告错误并关闭程序 */
fprintf(stderr, "无法打开数据库: %s\n",
sqlite3_errmsg(db));
sqlite3_close(db);
return 1;
}
/* 'SELECT *'表示选择所有内容 */
char *sql = "SELECT * FROM Personnel";
rc = sqlite3_exec(db, sql, callback, 0, &err_msg);/* 执行命令 */
if (rc != SQLITE_OK )
{
/* 发生错误 – 报告错误并关闭程序 */
fprintf(stderr, "选择数据失败\n");
fprintf(stderr, "SQL 错误: %s\n", err_msg);
sqlite3_free(err_msg);
sqlite3_close(db);
return 1;
}
sqlite3_close(db); /* 关闭数据库连接 */
return 0;
}
/* 此函数从 sqlite3_exec 调用以打印数据 */
int callback(void *NotUsed, int argc, char **argv,
char **azColName)
{
NotUsed = 0;
for (int i = 0; i < argc; i++)
{
printf("%s = %s\n", azColName[i], argv[i] ? argv[i] : "NULL");
}
printf("\n");
return 0;
}
列表 3-5
csqlselect_allx2b.c
```

输出将是



```
Id = 1
Name = Brown
Age = 42
Occupation = accountant
Id = 2
Name = Jones
Age = 27
Occupation = programmer
Id = 3
Name = White
Age = 30
Occupation = engineer
Id = 4
Name = Green
Age = 29
Occupation = electrician
Id = 5
Name = Smith
Age = 35
Occupation = manager
Id = 6
Name = Black
Age = 21
Occupation = secretary
Id = 7
Name = Allen
Age = 41
Occupation = cleaner
Id = 8
Name = Stone
Age = 21
Occupation = receptionist
Id = 9
Name = Wells
Age = 50
Occupation = teacher
```

选择按年龄筛选行

以下程序选择人员表中年龄大于 25 岁的所有行。除了对 SELECT 语句的扩展外，它与前面的程序代码相同。这显示在列表 3-6 中。

```
#include 
#include 
int callback(void *, int, char **, char **);
int main(void)
{
sqlite3 *db;
char *err_msg = 0;
int rc = sqlite3_open("test.db", &db);/* 检查数据库 */
if (rc != SQLITE_OK)
{
/* 发生错误 – 报告错误并关闭程序 */
fprintf(stderr, "无法打开数据库: %s\n",
sqlite3_errmsg(db));
sqlite3_close(db);
return 1;
}
/* 以下 SELECT 语句使用"GROUP BY age HAVING"来限制我们的选择，只针对年龄大于 25 岁的人 */
char *sql = "SELECT * FROM Personnel GROUP BY age HAVING age > 25";
rc = sqlite3_exec(db, sql, callback, 0, &err_msg);/* 执行命令 */
if (rc != SQLITE_OK )
{
/* 发生错误 – 报告错误并关闭程序 */
fprintf(stderr, "选择数据失败\n");
fprintf(stderr, "SQL 错误: %s\n", err_msg);
sqlite3_free(err_msg);
sqlite3_close(db);
return 1;
}
sqlite3_close(db); /* 关闭数据库连接 */
return 0;
}
/* 此函数从 sqlite3_exec 调用以打印数据 */
int callback(void *NotUsed, int argc, char **argv,
char **azColName)
{
NotUsed = 0;
for (int i = 0; i < argc; i++)
{
printf("%s = %s\n", azColName[i], argv[i] ? argv[i] : "NULL");
}
printf("\n");
return 0;
}
列表 3-6
csqlselect_allx2c.c
```

输出将是

```
Id = 2
Name = Jones
Age = 27
Occupation = programmer
Id = 4
Name = Green
Age = 29
Occupation = electrician
Id = 3
Name = White
Age = 30
Occupation = engineer
Id = 5
Name = Smith
Age = 35
Occupation = manager
Id = 7
Name = Allen
Age = 41
Occupation = cleaner
Id = 1
Name = Brown
Age = 42
Occupation = accountant
Id = 9
Name = Wells
Age = 50
Occupation = teacher
```

修改行

在下一个程序中，用户可以修改指定的行。程序会询问用户是否要修改年龄、姓名或职业。对于这三个选项中的每一个，都编写了一组单独的代码来设置 UPDATE 命令字符串。这显示在列表 3-7 中。

```
#include 
#include 
int main(void)
{
int idin,agenew,optin;
char namenew[13];
char occupnew[15];
sqlite3 *db;
char *err_msg = 0;
sqlite3_stmt *res;
int rc = sqlite3_open("test.db", &db); /* 检查数据库 */
if (rc != SQLITE_OK)
{
/* 发生错误 – 报告错误并关闭程序 */
fprintf(stderr, "无法打开数据库: %s\n",
sqlite3_errmsg(db));
sqlite3_close(db);
return 1;
}
/* 开始构建字符串 */
char str3[20];
char str1[80] = "UPDATE Personnel SET ";
char str9[2];
char str15[] = ";";
char str16[] = ", ";
char str17[] = ")";
char str18[] = "\'";
printf("输入 id \n");
scanf("%d", &idin);
/* 用户可以修改指定 id 的行中的年龄、姓名或职业。我们询问他们想修改哪个 */
printf("你想更新年龄、姓名还是职业（1、2 或 3）\n");
scanf("%d", &optin);
if(optin == 1)
{
/* 修改年龄 */
printf("输入新的年龄 \n");
scanf("%d", &agenew);
strcat(str1," age = "); /* 添加年龄 */
strcat(str1,str18);
sprintf(str3, "%d", agenew); /* 将新年龄复制到 str3 */
strcat(str1,str3); /* 添加新年龄 */
strcat(str1,str18); /* 添加引号 */
}
else if(optin == 2)
{
/* 修改姓名 */
printf("输入新的姓名 \n");
scanf("%s", namenew);
strcat(str1," name = ");
strcat(str1,str18);
strcpy(str3, namenew); /* 将新姓名复制到 str3 */
strcat(str1,str3); /* 添加新姓名 */
strcat(str1,str18); /* 添加引号 */
}
else
{
/* 修改职业 */
printf("输入新的职业 \n");
scanf("%s", occupnew);
strcat(str1," Occupation = ");
strcpy(str3,occupnew); /* 将新职业复制到 str3 */
strcat(str1,str18); /* 添加引号 */
strcat(str1,str3); /* 添加新职业 */
strcat(str1,str18); /* 添加引号 */
}
char str2[] = " WHERE id = ";
char str4[6];
strcat(str1,str2); /* 复制 'WHERE id = ' 字符串 */
sprintf(str4, "%d", idin); /* 将 id 复制到 str4 */
strcat(str1,str4); /* 将 id 复制到最终字符串 */
printf(str1);
/* 因此，如果我们想更新 ID 为 12 的职业 */
/* 我们完成的字符串将是：- */
/* UPDATE Personnel SET  Occupation = 'Programmer' WHERE id = 12 */
char *sql = str1;
rc = sqlite3_exec(db, sql, 0, 0, &err_msg); /* 执行插入 */
if (rc != SQLITE_OK )
{
/* 发生错误 – 报告错误并关闭程序 */
fprintf(stderr, "SQL 错误: %s\n", err_msg);
sqlite3_free(err_msg);
sqlite3_close(db);
return 1;
}
sqlite3_close(db); /* 关闭数据库连接 */
return 0;
}
列表 3-7
csqlselect_update11.c
```

删除行

此程序（如列表 3-8 所示）删除用户指定的 ID 的行。您可以在运行此程序后运行“选择所有行”程序，以检查删除是否成功。

```
#include 
#include 
int main(void)
{
sqlite3 *db;
char *err_msg = 0;
sqlite3_stmt *res;
int rc = sqlite3_open("test.db", &db); /* 检查数据库 */
if (rc != SQLITE_OK)
{
/* 打开数据库文件失败 */
fprintf(stderr, "无法打开数据库: %s\n", sqlite3_errmsg(db));
sqlite3_close(db);
return 1;
}
int idin;
/* 询问用户输入要删除的行的 ID */
printf("输入要删除的 id\n");
scanf("%d", &idin);
/* 构建 DELETE 字符串 */
char str1[200] = "DELETE FROM Personnel WHERE id =  ";
char str2[] = " ); ";
char str3[2];
char str4[6];
char str5[] = ", ";
char str6[] = "'";
sprintf(str4, "%d", idin);
strcat(str1,str4); /* 将输入的 id 添加到 str1 上方 */
printf(str1); /* 将完成的字符串打印给用户 */
printf("\n");
/* 因此，如果我们想删除 ID 为 12 的行 */
/* 我们完成的字符串将是：- */
/* DELETE FROM Personnel WHERE id =  12 */
char *sql = str1;
rc = sqlite3_exec(db, sql, 0, 0, &err_msg); /* 执行删除 */
if (rc != SQLITE_OK )
{
/* 发生错误 – 报告错误并关闭程序 */
fprintf(stderr, "SQL 错误: %s\n", err_msg);
sqlite3_free(err_msg);
sqlite3_close(db);
return 1;
}
sqlite3_close(db); /* 关闭数据库连接 */
return 0;
}
列表 3-8
csqlinsert_deletexx.c
```



摘要
本章展示了如何向表中插入行、修改行和删除行。

本章展示了如何使用 C 编程语言实现 SQL 应用程序。通过这样做，读者将能够将 SQL 数据库访问添加到现有的 C 软件中，或者创建新的软件，该软件可以执行 SQL 函数，如数据表的创建、数据的更新、删除和显示。

练习

1.  创建一个程序，用于插入多行。询问用户他们想输入多少行，然后使用这个数字创建一个 for 循环。在 for 循环中，要求用户为每一行输入数据。

2.  使用第 2 章中的读取文件机制，编写一个程序来读取`People3.bin`文件。然后创建一个数据库表，并将文件中的每个记录作为表中的一行写入。然后打印出该表。

4. Python 中的 SQL

本章向读者介绍了如何从 Python 程序中访问和使用数据库语言“结构化查询语言”。将演示如何创建数据库文件。完成此操作后，读者将能够创建数据库表。然后，将展示如何向表中插入数据、如何修改表中的数据、如何从表中删除数据以及如何打印出表中的数据。

SQL 回顾
SQL（结构化查询语言）用于访问数据库。了解它的最简单方法是通过查看数据库表的示例。以下是一个这样的表。

一个典型的数据库表将包含关于为同一家公司工作的许多人的信息。一个人的数据包含在一个“行”中。该行包含此人的 ID、姓氏、年龄和职称（职业）。

id | surname | initial | gender | age | occupation |
--- | --- | --- | --- | --- | --- |
123 | Jones | A | M | 37 | Accountant |
125 | Smith | R | F | 42 | HR |
128 | Allen | S | M | 28 | Secretary |
131 | Bradley | J | F | 26 | Programmer |
132 | Edwards | P | M | 41 | Programmer |
133 | King | B | F | 35 | S/W Engineer |
134 | Price | C | M | 39 | H/W Engineer |
136 | Roberts | M | F | 52 | Manager |
138 | Foster | M | F | 44 | Analyst |
139 | Shannon | M | F | 24 | Programmer |
141 | Lewis | R | M | 27 | Receptionist |

我们将使用**sqlite3**，这是一个关系型数据库管理系统。这是一个 C 库，它作为我们的 SQL 接口。

使用 Python 在命令行中创建数据库。

输入“Python”

```
>>> import sqlite3
>>> conn = sqlite3.connect('bernard3.db')
```

这将在当前目录中创建一个名为 bernard3.db 的数据库文件。它的指针返回在“conn”中。

我们可以使用相同的名称为数据库文件和其中一个表命名。因此，我们可以称它们为“Personnel”。

我们使用 SQL 来创建表。我们将表称为“Personnel”，因此相应的 SQL 命令将是

```
CREATE TABLE Personnel (id INT PRIMARY KEY, surname TEXT, initial TEXT, gender TEXT, age INT, occupation)
```

在这种情况下，ID 是“主键”，它唯一地标识了个人。例如，如果两个人的姓氏、首字母和性别相同，那么由于他们的 ID（主键）将不同，这将唯一地标识他们。

我们将为每个人创建一行，为每个人创建一个单独的“INSERT”语句。我们表中的第一个人的定义可以是以下语句

```
INSERT INTO Personnel VALUES (123, 'Jones', 'A', 'M', 37, 'Accountant')
```

其中 123 是 id，‘Jones’是姓氏，‘A’是首字母，‘M’是性别，37 是年龄，‘Accountant’是职业。

如果我们想获取公司中所有程序员的姓名，那么一个 SQL 语句将说

```
SELECT surname FROM Personnel WHERE occupation = 'Programmer'
```

我们可以使用“HAVING”选项选择特定的组，在这种情况下是年龄大于 25 岁的人。在这里，命令中的“*”表示“所有人”。

```
SELECT * FROM Personnel GROUP BY age HAVING age > 25
```

我们可以使用“ORDER BY”选项选择特定的组。

以下示例选择 Personnel 表中的所有行，并按年龄降序排序：

```
SELECT * FROM Personnel ORDER BY age DESC
```

我们可以使用“UPDATE”命令修改一行。具有 id 为 123 的人的职位已更改为“manager”，如下所示：

```
UPDATE Personnel SET occupation = 'manager' WHERE id = 123
```

最后，我们可以使用以下“DELETE”命令删除一行：

```
DELETE FROM Personnel WHERE id = 136;
```

我们将使用 sqlite3 标准软件，该软件可以免费下载。

Python 程序使用 import sqlite3，这使程序能够访问 sqlite3 库例程。

sqlite3.connect 打开数据库连接并返回连接对象。因此，如果 conn = sqlite3.connect(‘Personnel.db’)，我们可以使用 conn 来访问例程。在这里，我们使用 cur = conn.cursor()来设置 cur，然后它将访问，例如，以下所示的 execute 命令：

```
cur.execute('CREATE TABLE Personnel (id INTEGER PRIMARY KEY, name TEXT, initial TEXT, gender TEXT, age INTEGER, occup TEXT)')
```

conn.close()关闭数据库连接。

在了解了这些基本概念之后，我们现在可以继续编写程序。

创建表
此程序创建前面描述的“Personnel”表。
实际的数据库是文件`Personnel.db`。我们的数据库表添加到其中。

插入行的机制
要插入一行（如前所述），我们设置“INSERT INTO”命令。

在“INSERT INTO”命令中，当我们执行命令时，我们在命令的 VALUES 部分之后有(?, ?, ?, ?, ?, ?)。在此后的括号部分，我们有将替换到问号位置的值。因此

```
'INSERT INTO Personnel (id, name, initial, gender, age, occup) VALUES (?, ?, ?, ?, ?, ?)',
(1, 'Jones', 'A', 'M', 23, 'Accountant'))
```

将生成

```
'INSERT INTO Personnel (id, name, initial, gender, age, occup) VALUES (1, 'Jones', 'A', 'M', 23, 'Accountant'))
```

当用户被要求输入要插入、更新或删除的数据时，这是一个有用的机制，其中 VALUES 后面的括号中的值将是用户输入的值。
前面的方法“预设”了数据到 INSERT 命令字符串中。稍后，我们将有程序允许用户在程序运行时将 ID、姓名、首字母、性别、年龄和职业插入到程序中。

创建表并插入两行预设数据
此程序创建表并插入两行预设数据。然后它选择表中的所有行，以便我们可以看到插入的行。我们使用命令‘DROP TABLE IF EXISTS Personnel’来确保如果我们要创建的表已经存在，则将其删除。否则，我们的程序会因错误“sqlite3.OperationalError: table Personnel already exists”而失败。它显示在列表 4-2 中。



```
import sqlite3
conn = sqlite3.connect('Personnel.db') # 打开到数据库文件 Personnel.db 的连接
cur = conn.cursor()#打开到 'cursor' 的连接，它便于执行 SQL
print ("数据库成功打开")
cur.execute('DROP TABLE IF EXISTS Personnel') # 如果表已存在，则删除该表
cur.execute('CREATE TABLE Personnel (id INTEGER PRIMARY KEY, name TEXT, initial TEXT, gender TEXT, age INTEGER, occup TEXT)') # 创建表，指定每行的项目

# 现在向表中插入两行
cur.execute('INSERT INTO Personnel (id, name, initial, gender, age, occup) VALUES (?, ?, ?, ?, ?, ?)',
(1, 'Jones', 'A', 'M', 23, 'Accountant'))
cur.execute('INSERT INTO Personnel (id, name, initial, gender, age, occup) VALUES (?, ?, ?, ?, ?, ?)',
(2, 'Smith', 'J', 'M', 47, 'Salesman'))
print('Personnel:')

# 选择表中的所有内容
cur.execute('SELECT id, name, initial, gender, age, occup FROM Personnel')
for row in cur:
print(row) # 打印表中的每一行
conn.commit() # 提交这些事务，以便其他程序可以看到
conn.close() # 关闭数据库连接
Listing 4-2
pycretabins2.py
```
输出是

```
数据库成功打开
Personnel:
(1, 'Jones', 'A', 'M', 23, 'Accountant')
(2, 'Smith', 'J', 'M', 47, 'Salesman')
```

插入六个预设行

此程序，如列表 4-3 所示，插入六个预设行。如果您在先前的示例之后运行此程序，则应将这六个行添加到表中。请注意，在下面的程序中我们没有创建表，因为这会删除之前插入的两个行。您只需将六个单独的 cur.execute('INSERT INTO Personnel') 指令插入到程序中。

```
import sqlite3
conn = sqlite3.connect('Personnel.db') # 打开到数据库文件 Personnel.db 的连接
cur = conn.cursor()#打开到 'cursor' 的连接，它便于执行 SQL
print ("数据库成功打开")

# 现在向表中插入六行
cur.execute('INSERT INTO Personnel (id, name, initial, gender, age, occup) VALUES (?, ?, ?, ?, ?, ?)',
(11, 'Jones', 'A', 'M', 23, 'Accountant'))
cur.execute('INSERT INTO Personnel (id, name, initial, gender, age, occup) VALUES (?, ?, ?, ?, ?, ?)',
(12, 'Smith', 'J', 'M', 47, 'Salesman'))
cur.execute('INSERT INTO Personnel (id, name, initial, gender, age, occup) VALUES (?, ?, ?, ?, ?, ?)',
(13, 'Zeiss', 'H', 'F', 38, 'Architect'))
cur.execute('INSERT INTO Personnel (id, name, initial, gender, age, occup) VALUES (?, ?, ?, ?, ?, ?)',
(14, 'Blaine', 'S', 'F', 28, 'SE'))
cur.execute('INSERT INTO Personnel (id, name, initial, gender, age, occup) VALUES (?, ?, ?, ?, ?, ?)',
(15, 'Postlethwaite', 'D', 'M', 63, 'Advisor'))
cur.execute('INSERT INTO Personnel (id, name, initial, gender, age, occup) VALUES (?, ?, ?, ?, ?, ?)',
(16, 'Junkers', 'A', 'M', 59, 'Designer'))
print('Personnel:')
cur.execute('SELECT id, name, initial, gender, age, occup FROM Personnel') # 选择表中的所有内容
for row in cur:
print(row) # 打印表中的每一行
conn.commit()#提交这些事务，以便其他程序可以看到
conn.close() # 关闭数据库连接
Listing 4-3
pyins6.py
```
输出是

```
数据库成功打开
People:
(1, 'Jones', 'A', 'M', 23, 'Accountant')
(2, 'Smith', 'J', 'M', 47, 'Salesman')
(11, 'Jones', 'A', 'M', 23, 'Accountant')
(12, 'Smith', 'J', 'M', 47, 'Salesman')
(13, 'Zeiss', 'H', 'F', 38, 'Architect')
(14, 'Blaine', 'S', 'F', 28, 'SE')
(15, 'Postlethwaite', 'D', 'M', 63, 'Advisor')
(16, 'Junkers', 'A', 'M', 59, 'Designer')
```

插入用户指定的行
现在我们有了包含行的数据库表，我们可能想添加另一行（例如，如果公司刚刚招聘了新员工）。

我们现在有一个程序，它将插入一行，其 ID 和其他字段由用户指定。程序会要求用户依次输入每个字段。程序如列表 4-4 所示。

```
#!/usr/bin/python
import sqlite3
conn = sqlite3.connect('Personnel.db') # 打开到数据库文件 Personnel.db 的连接
cur = conn.cursor()#打开到 'cursor' 的连接，它便于执行 SQL
print ("数据库成功打开")

# 用户被要求输入姓名、ID、首字母、性别、年龄和职业
while True:
namein = input('输入姓名，或退出： ') # 年龄存储在 namein
if(namein == 'quit'): break  # 退出 while 循环
idin = input('输入 ID： ') # id 存储在 'idin'
initial = input('输入首字母： ') # 首字母存储在 'initial'
gender = input('输入性别： ') # 性别存储在 'gender'
agein = input('输入年龄： ') # 年龄存储在 'agein'
occup = input('输入职业： ') # 职业存储在 'occup'

# 现在将使用输入的值将行插入到表中
cur.execute('INSERT INTO Personnel (id, name, initial, gender, age, occup) VALUES (?, ?, ?, ?, ?, ?)',(idin, namein, initial, gender, agein, occup))
break
print('Personnel:')

# 选择表中的所有内容
cur.execute('SELECT id, name, initial, gender, age, occup FROM Personnel')
for row in cur:
print(row) # 打印表中的每一行
conn.commit()#提交这些事务，以便其他程序可以看到
conn.close()#关闭数据库连接
Listing 4-4
pyuserins1.py
```

如果我们输入以下内容

```
输入姓名，或退出： Robinson
输入 ID： 21
输入首字母： C
输入性别： F
输入年龄： 31
输入职业： Engineer
```

我们得到

```
Personnel:
(1, 'Jones', 'A', 'M', 23, 'Accountant')
(2, 'Smith', 'J', 'M', 47, 'Salesman')
(11, 'Jones', 'A', 'M', 23, 'Accountant')
(12, 'Smith', 'J', 'M', 47, 'Salesman')
(13, 'Zeiss', 'H', 'F', 38, 'Architect')
(14, 'Blaine', 'S', 'F', 28, 'SE')
(15, 'Postlethwaite', 'D', 'M', 63, 'Advisor')
(16, 'Junkers', 'A', 'M', 59, 'Designer')
(21, 'Robinson', 'C', 'F', 31, 'Engineer')
```

更新一行

更新预设行

在此程序中，如列表 4-5 所示，我们更新表中的一行，例如，如果我们想更改他们的年龄或工作标题。要更新的值已编码到程序中。我们使用 UPDATE 命令并使用 SET 来指定我们希望更改的行中的哪个项目。使用 ID 来指定我们希望更改的行是最安全的。在此例中，我们已使用姓名来指定行，但如您所注意到的，因为表中有两个人的姓名相同，它已更新了两行。

```
import sqlite3
conn = sqlite3.connect('Personnel.db') # 打开到数据库文件 Personnel.db 的连接
cur = conn.cursor()#打开到 'cursor' 的连接，它便于执行 SQL

# 现在更新表中的行

# 我们想将名为 Smith 的人的年龄设置为 24
try:
cur.execute("UPDATE Personnel SET age = 24 WHERE name = 'Smith'")
except Error as e:
print(e)



# 选择表中的所有内容
cur.execute("SELECT * FROM Personnel")
cur.execute('SELECT id, name, initial, gender, age, occup FROM Personnel')
for row in cur:
print(row)
conn.commit()#提交这些事务，以便其他程序可以看到
cur.close()
列表 4-5
pyup1.py
```

输出结果：

```
(1, 'Jones', 'A', 'M', 23, 'Accountant')
(2, 'Smith', 'J', 'M', 24, 'Salesman')
(11, 'Jones', 'A', 'M', 23, 'Accountant')
(12, 'Smith', 'J', 'M', 24, 'Salesman')
(13, 'Zeiss', 'H', 'F', 38, 'Architect')
(14, 'Blaine', 'S', 'F', 28, 'SE')
(15, 'Postlethwaite', 'D', 'M', 63, 'Advisor')
(16, 'Junkers', 'A', 'M', 59, 'Designer')
(21, 'Robinson', 'C', 'F', 31, 'Engineer')
```

请注意，在这里，我们有两个名叫 Smith 的人，所以 UPDATE 已经改变了这两行。这是你需要警惕的事情。在这里，最安全的方法是使用 ID 而不是名称。

通过用户更新行
在这个程序中，如列表 4-6 所示，我们更新表中的一行。要更新的值由用户输入以更新年龄。

程序使用函数 conn.total_changes，该函数返回自连接以来对表的总更改。因此，如果只有一个更改（INSERT、UPDATE 或 DELETE）并且函数 conn.total_changes 返回零，那么我们知道尝试的更改必须已失败。

```
import sqlite3
conn = sqlite3.connect('Personnel.db') # 打开到数据库文件 Personnel.db 的连接
cur = conn.cursor()#打开到'cursor'的连接，它有助于 SQL

# 我们希望将输入到'namein'中的人的年龄设置为输入到'agein'中的年龄
#以下是一个 while 循环，只能通过用户输入"quit"来退出。
while True:
namein = input('输入一个名字，或退出：')
if(namein == 'quit'): break
print(namein)
agein = input('输入年龄：')

# 使用 while 循环
tot0 = 0

# 现在更新表中的行
try:
cur.execute("UPDATE Personnel SET age = ? WHERE name = ?", (agein,namein,))
except:
print('更新错误')
#conn.total_changes 返回自连接以来的总更改

# 在此更新之前将 tot0 设置为 0，然后只检查此

# 更新
tot = conn.total_changes
print(tot)
if tot == tot0:
print('表未更新')
else

# 选择表中的所有内容
cur.execute('SELECT id, name, initial, gender, age, occup FROM Personnel')
for row in cur:
print(row)
conn.commit()#提交这些事务，以便其他程序可以看到
cur.close()#关闭数据库连接
列表 4-6
pyuserup1.py
```

输出结果（假设我们输入 Junkers 作为名字和 38 作为年龄）

```
(1, 'Jones', 'A', 'M', 23, 'Accountant')
(2, 'Smith', 'J', 'M', 24, 'Salesman')
(11, 'Jones', 'A', 'M', 23, 'Accountant')
(12, 'Smith', 'J', 'M', 24, 'Salesman')
(13, 'Zeiss', 'H', 'F', 38, 'Architect')
(14, 'Blaine', 'S', 'F', 44, 'SE')
(15, 'Postlethwaite', 'D', 'M', 63, 'Advisor')
(16, 'Junkers', 'A', 'M', 38, 'Designer')
(21, 'Robinson', 'C', 'F', 31, 'Engineer')
输入一个名字，或退出：
```

插入和更新行

我们可以在同一个程序中执行插入和更新操作。在这种情况下，插入和更新都在代码中预设。这如列表 4-7 所示。

```
import sqlite3
conn = sqlite3.connect('Personnel.db') # 打开到数据库文件 Personnel.db 的连接
cur = conn.cursor()#打开到'cursor'的连接，它有助于 SQL
# 插入行，指定行中的项目
cur.execute('INSERT INTO Personnel (id, name, initial, gender, age, occup) VALUES (?, ?, ?, ?, ?, ?)',
(25, 'Van der Kirchoff', 'I', 'M', 34, 'plumber'))
# 更新不同的行，指定行中更改的项目
cur.execute("UPDATE Personnel SET age = 28 WHERE name = 'Smith'")

# 选择表中的所有内容
cur.execute("SELECT * FROM Personnel ")

# 打印表中的每一行
cur.execute('SELECT id, name, initial, gender, age, occup FROM Personnel')
for row in cur:
print(row)
conn.commit()#提交这些事务，以便其他程序可以看到
cur.close()#关闭数据库连接
列表 4-7
pyinsup.py
```

输出结果

```
(1, 'Jones', 'A', 'M', 23, 'Accountant')
(2, 'Smith', 'J', 'M', 28, 'Salesman')
(11, 'Jones', 'A', 'M', 23, 'Accountant')
(12, 'Smith', 'J', 'M', 28, 'Salesman')
(13, 'Zeiss', 'H', 'F', 38, 'Architect')
(14, 'Blaine', 'S', 'F', 28, 'SE')
(15, 'Postlethwaite', 'D', 'M', 63, 'Advisor')
(16, 'Junkers', 'A', 'M', 37, 'Designer')
(21, 'Robinson', 'C', 'F', 31, 'Engineer')
(25, 'Van der Kirchoff', 'I', 'M', 34, 'plumber')
```

选择行

在这个程序中，我们从表中选择一行。要用于选择的值已编码到程序中。我们使用 SELECT 命令和 WHERE 指令来指定我们感兴趣的行。按年龄选择的命令将是

```
SELECT * FROM Personnel WHERE age = 28
```

程序如下所示，列表 4-8。

```
import sqlite3
conn = sqlite3.connect('Personnel.db') # 打开到数据库文件 Personnel.db 的连接
cur = conn.cursor()#打开到'cursor'的连接，它有助于 SQL

# 选择表中年龄为 28 的行



# 如果没有使用 LIMIT 1，则所有年龄为 28 的行都会被显示
cur.execute("SELECT * FROM Personnel WHERE age = 28 LIMIT 1")
# 打印选中的行
for row in cur:
    print(row)
conn.commit()# 提交这些事务，以便其他程序可以看到
cur.close()# 关闭数据库连接
列表 4-8
pysel1.py
```

输出结果为

```
(2, 'Smith', 'J', 'M', 28, 'Salesman')
```

选择用户输入的行

在这个程序中，如列表 4-9 所示，我们从表中选择一行。
用于选择的值由用户输入。用户想要找到名为某人的年龄。找到后，会显示出来。

```
import sqlite3
conn = sqlite3.connect('Personnel.db') # 打开到数据库文件 Personnel.db 的连接
cur = conn.cursor()# 打开到 'cursor' 的连接，它有助于执行 SQL
while True:
    namein = input('输入一个名字，或退出：')
    if(namein == 'quit'): break
    print(namein)
    cur.execute('SELECT age FROM Personnel WHERE name = ? LIMIT 1', (namein, ))
    (age, ) = cur.fetchone()
    print(age)
    break
conn.commit()# 提交这些事务，以便其他程序可以看到
cur.close()# 关闭数据库连接
列表 4-9
pyusersel1.py
```

输出结果（如果我们输入名字“Zeiss”）

```
输入一个名字，或退出：Zeiss
Zeiss

```

按年龄降序选择

通过年龄降序选择表中的所有行。这是在 SQL 选择语句中完成的。

```
SELECT * FROM Personnel ORDER BY age DESC
```

这将按年龄降序排列整个表。列表 4-10 展示了代码。

```
import sqlite3
conn = sqlite3.connect('Personnel.db') # 打开到数据库文件 Personnel.db 的连接
cur = conn.cursor()# 打开到 'cursor' 的连接，它有助于执行 SQL
cur.execute("SELECT * FROM Personnel ORDER BY age DESC")
for row in cur:
    print(row)
conn.commit()# 提交这些事务，以便其他程序可以看到
cur.close()# 关闭数据库连接
列表 4-10
pyselorder.py
```

输出结果

```
(15, 'Postlethwaite', 'D', 'M', 63, 'Advisor')
(13, 'Zeiss', 'H', 'F', 38, 'Architect')
(16, 'Junkers', 'A', 'M', 37, 'Designer')
(25, 'Van der Kirchoff', 'I', 'M', 34, 'plumber')
(21, 'Robinson', 'C', 'F', 31, 'Engineer')
(14, 'Blaine', 'S', 'F', 28, 'SE')
(2, 'Smith', 'J', 'M', 24, 'Salesman')
(12, 'Smith', 'J', 'M', 24, 'Salesman')
(1, 'Jones', 'A', 'M', 23, 'Accountant')
(11, 'Jones', 'A', 'M', 23, 'Accountant')
```

用户输入的按年龄选择

这个程序，如列表 4-11 所示，选择表中年龄大于用户指定值的员工。
这是通过在 SELECT 命令中使用“HAVING”来完成的。

```
("SELECT * FROM Personnel GROUP BY age HAVING age > ?",(ageins,))
```

其中，“ageins”是用户指定的年龄。

```
import sqlite3
conn = sqlite3.connect('Personnel.db') # 打开到数据库文件 Personnel.db 的连接
cur = conn.cursor()# 打开到 'cursor' 的连接，它有助于执行 SQL
ageins = input('输入年龄：')
print(ageins)
while True:



# 使用 while 循环
cur.execute("SELECT * FROM Personnel GROUP BY age HAVING age > ?",(ageins,))
for row in cur:
print(row)
break
conn.commit()#提交这些事务以便其他程序可以看到
cur.close()#关闭数据库连接
列表 4-11
pyusersel1hav.py (用户输入年龄)
```

如果您输入 24，输出将是

```
(14, 'Blaine', 'S', 'F', 28, 'SE')
(21, 'Robinson', 'C', 'F', 31, 'Engineer')
(25, 'Van der Kirchoff', 'I', 'M', 34, 'plumber')
(16, 'Junkers', 'A', 'M', 37, 'Designer')
(13, 'Zeiss', 'H', 'F', 38, 'Architect')
(15, 'Postlethwaite', 'D', 'M', 63, 'Advisor')
```

删除一行

此程序，如列表 4-12 所示，从表中删除一行。用户输入要删除行的姓名。您可以在“删除一行”程序之后运行下一节的“读取表”程序，以检查它是否已成功执行。

```
import sqlite3
conn = sqlite3.connect('Personnel.db') # 打开到数据库文件 Personnel.db 的连接
cur = conn.cursor()#打开到'cursor'的连接，它有助于 SQL
print ("数据库成功打开")
namein = input('输入姓名，或退出: ')
cur.execute('DELETE FROM Personnel WHERE name = ?',(namein,))
print('人员:')
cur.execute('SELECT id, name, initial, gender, age, occup FROM Personnel')
for row in cur:
print(row)
conn.commit()#提交这些事务以便其他程序可以看到
conn.close()#关闭数据库连接
用户输入 Blaine
列表 4-12
pydel1.py
```

输出是

```
人员:
(1, 'Jones', 'A', 'M', 23, 'Accountant')
(2, 'Smith', 'J', 'M', 24, 'Salesman')
(11, 'Jones', 'A', 'M', 23, 'Accountant')
(12, 'Smith', 'J', 'M', 24, 'Salesman')
(13, 'Zeiss', 'H', 'F', 38, 'Architect')
(15, 'Postlethwaite', 'D', 'M', 63, 'Advisor')
(16, 'Junkers', 'A', 'M', 38, 'Designer')
(21, 'Robinson', 'C', 'F', 31, 'Engineer')
(25, 'Van der Kirchoff', 'I', 'M', 34, 'plumber')
```

读取表

此程序，如列表 4-13 所示，读取并打印出表中的所有行。执行此操作的代码行可以用于本章中的任何其他程序。因此，如果您已对任何程序进行了修改或插入或删除了任何行，用户可以检查更改是否已生效。

```
import sqlite3
conn = sqlite3.connect('Personnel.db') # 打开到数据库文件 Personnel.db 的连接
cur = conn.cursor()#打开到'cursor'的连接，它有助于 SQL
print ("数据库成功打开")
cur = conn.cursor()#打开到'cursor'的连接，它有助于 SQL
print('人员:')
cur.execute('SELECT id, name, initial, gender, age, occup FROM Personnel')
for row in cur:
print(row)
conn.commit()#提交这些事务以便其他程序可以看到
conn.close()#关闭数据库连接
列表 4-13
pyreadtab.py
```

输出是

```
数据库成功打开
人员:
(1, 'Jones', 'A', 'M', 23, 'Accountant')
(2, 'Smith', 'J', 'M', 24, 'Salesman')
(11, 'Jones', 'A', 'M', 23, 'Accountant')
(12, 'Smith', 'J', 'M', 24, 'Salesman')
(13, 'Zeiss', 'H', 'F', 38, 'Architect')
(15, 'Postlethwaite', 'D', 'M', 63, 'Advisor')
(16, 'Junkers', 'A', 'M', 37, 'Designer')
(21, 'Robinson', 'C', 'F', 31, 'Engineer')
(25, 'Van der Kirchoff', 'I', 'M', 34, 'plumber')
```

总结
本章展示了如何使用 Python 编程语言创建 SQL 数据库表，然后在该表中插入、修改和删除行。它还展示了如何以不同的特定顺序显示表中的数据。这将使用户能够将现有程序修改为包含 SQL 访问或编写新的 Python 程序以用于 SQL 应用程序。

练习

1.  创建两个表，其 SQL 等价表如下：

    CREATE TABLE Personnel (id INTEGER, name TEXT, initial, gender TEXT,
    age INTEGER, occup TEXT)

    和

    CREATE TABLE supply (id INTEGER, coname TEXT, address TEXT, type TEXT)

    然后将六行插入第一个表，四行插入第二个表。第二个表是公司列表。公司的名称在“coname”中提供，他们提供的商品类型在“type”中。

2.  修改插入程序，**pyuserins1.py**，以便您可以将任意多行插入到表中。

5. 嵌入式 Python

C 编程语言自 20 世纪 70 年代初以来一直在使用，并且自那时起一直是计算机软件发展的核心。Python 语言较新，可以执行 C 无法执行的一些功能。因此，能够在 C 程序中嵌入一些 Python 代码（嵌入式）是有用的。这正是本章将要说明的内容。

我们将探讨以下两个可以嵌入到 C 程序中的 Python 代码级别：

*   调用一个简单的 Python 字符串。

*   调用一个 Python 程序。

要将这两个级别嵌入到我们的 C 程序中，我们必须初始化 Python 解释器。主要函数调用是 Py_Initialize()。在 Python 序列结束时，我们调用 Py_Finalize()。
要调用一个简单的字符串，我们使用 PyRun_SimpleString。
要运行一个 Python 程序，我们使用`PyRun_SimpleFile.`

Python 有 matplotlib 和 numpy，它们可以嵌入到 C 程序中。这些将在使用它们的程序部分介绍。列表将标记为“列表 5-1”等，相关的嵌入式 Python 程序将带有扩展名“b”。因此，这里的标记将是“列表 5-1b”。

基本机制

列表 5-1 展示了之前描述的简单字符串选项。
Python 打印“嵌入式 Python 字符串”。

```
#include 
#include "include/Python.h"
int main()
{
Py_Initialize();
PyRun_SimpleString("print('Embedded Python string')");
Py_Finalize();
return 0;
}
列表 5-1
cpyth1.c
```

此程序打印

**嵌入式 Python 字符串**

列表 5-2 展示了第二个嵌入选项。在这里，我们调用 Python 程序 pyemb7.py。我们创建一个名为`char filename[]`的变量，它将存储要调用的文件名。我们定义变量 fp，它是文件指针。

```
#define PY_SSIZE_T_CLEAN
#include 
#include 
#include "include/Python.h"
int main()
{
char filename[] = "pyemb7.py"; /* 存储要调用的 Python 文件名 */
FILE* fp; /* 文件指针 */
Py_Initialize();
fp = _Py_fopen(filename, "r"); /* 将文件指针存储在 fp 中 */
PyRun_SimpleFile(fp, filename);/* 调用 Python 程序 */
Py_Finalize(); /* 结束 Python 链接 */
return 0;
}
列表 5-2
cpyth8.c
```

以下列表 5-2b 是被调用的简单 Python 程序。

```
print('嵌入式 Python 程序在这里')
print('向 C 程序问好')
列表 5-2b
pyemb7.py
```

此程序打印

```
嵌入式 Python 程序在这里
向 C 程序问好
```

我们现在可以继续进行更实际的 Python 嵌入。

绘制 2D 线

下一个 C 程序基本上与上一个程序相同，只是它调用不同的 Python 程序。列表 5-3 展示了这一点。

```
#define PY_SSIZE_T_CLEAN
#include 
#include 
#include "include/Python.h"
int main()
{
char filename[] = "plot6a.py";
FILE* fp;
Py_Initialize();
fp = _Py_fopen(filename, "r");
PyRun_SimpleFile(fp, filename);
Py_Finalize();
return 0;
}
列表 5-3
cpyth17a.c
```

此 Python 程序（列表 5-3b）展示了使用 numpy 和 matplotlib 的使用。Numpy 是一组数值过程，matplotlib 涉及绘图。Python 程序绘制了直线 y = x + 3。我们使用 numpy 函数 np.arange(0,10)设置 x 值。这创建了 0 和 10 之间均匀分布的 x 值。我们使用 y = x + 3 的公式计算每个 x 值的 y 值。

然后我们调用 matplotlib 函数 plt.plot(x,y)来绘制图表。

```
import numpy as np
from matplotlib import pyplot as plt
x = np.arange(0,10) #返回 0 和 10 之间均匀分布的值
y = x + 3 #使用之前指令中给出的 x 值计算 y 值
plt.title("嵌入式 ")  #图表标题
plt.xlabel("x 轴") #x 轴标签
plt.ylabel("y 轴") #y 轴标签
plt.plot(x,y) #绘制图表
plt.show()
列表 5-3b
plot6a.py
```

这产生了图 5-1 中所示的图表。

![../images/515548_1_En_5_Chapter/515548_1_En_5_Fig1_HTML.jpg](img/515548_1_En_5_Fig1_HTML.jpg)

图 5-1
y = x + 3 的基本直线

我们现在可以将两条线绘制在同一个图表上。

绘制两条 2D 线

这种 C 和 Python 的组合展示了 Python 中 matplotlib 的一些灵活性。它在同一个图表上绘制了两条曲线。列表 5-4 展示了这一点。

```
-
列表 5-4b
mp2aa.py
```

```
#define PY_SSIZE_T_CLEAN
#include 
#include 
#include "include/Python.h"
int main()
{
char filename[] = "mp2aa.py";
FILE* fp;
Py_Initialize();
fp = _Py_fopen(filename, "r");
PyRun_SimpleFile(fp, filename);
Py_Finalize();
return 0;
}
列表 5-4
cpyth29.c
```

此程序（列表 5-4b）绘制了两个图表。一个图表显示了女性的考试成绩（以百分比值表示）的分布，另一个图表显示了男性的考试成绩分布。

我们使用**list(range(0,100,10))**函数创建了一组 x 值（分数）用于两个图表。

```
import matplotlib.pyplot as plt



# x 值：
marks = list(range(0,100,10)) # 标记（x 值）在 0 到 100 之间，以 10 为单位

# y 值：
male = [4, 7, 9, 17, 22, 25, 28, 18, 6, 2] # 每个范围内的男性人数
female = [2, 5, 8, 13, 28, 25, 23, 20, 18, 12] # 每个范围内的女性人数

# x 轴标签和 y 轴标签
plt.xlabel('marks')
plt.ylabel('number of students')
# 图表标题
plt.title('男女生考试成绩比较')
# 为男性和女性绘制点并连接线
# 显示图例，说明哪条线是男性，哪条线是女性
plt.plot(marks, female, label="female")
plt.plot(marks, female, "ob")  # ob 表示绘制蓝色圆圈字符
plt.plot(marks, male, label="male")
plt.plot(marks, male, "or") # or 表示绘制红色圆圈字符
plt.legend()
plt.show()
```

此程序绘制了图 5-2 中所示的曲线。

![../images/515548_1_En_5_Chapter/515548_1_En_5_Fig2_HTML.jpg](img/515548_1_En_5_Fig2_HTML.jpg)

图 5-2
男女生考试成绩比较

这两个图表显示了男女生都有类似的分布。这种一般形状被称为“正态分布”。

Matplotlib 还可以绘制以下所示的标准三角函数曲线。

绘制三角函数曲线

列表 5-5 中的下一个组合显示了标准的 matplotlib tan(x) 函数。

```
-
列表 5-5b
mp5ae.py
```

```
#define PY_SSIZE_T_CLEAN
#include 
#include 
#include "include/Python.h"
int main()
{
char filename[] = "mp5ae.py";
FILE* fp;
Py_Initialize();
fp = _Py_fopen(filename, "r");
PyRun_SimpleFile(fp, filename);
Py_Finalize();
return 0;
}
列表 5-5
cpyth32.c
```

在这个程序（列表 5-5b）中，我们使用 np.arange(-2*np.pi, 2*np.pi, 0.1) 来生成一组 x 值，这些值是 π 的倍数。因此，我们可以绘制标准三角函数。

```
import numpy as np
import matplotlib.pyplot as plt

# 选择均匀分布的 x 间隔
x = np.arange(-2*np.pi, 2*np.pi, 0.1)

# 绘制 y = tan(x)
plt.plot(x, np.tan(x))

# 设置坐标轴的范围
plt.axis([-2*np.pi, 2*np.pi, -2, 2])

# 包含标题
plt.title('y = tan(x)')

# 可选的网格线
plt.grid()
plt.xlabel('x values')
plt.ylabel('y values')



# 显示图形
plt.show()
```

此程序绘制了图 5-3 中所示的曲线。

![../images/515548_1_En_5_Chapter/515548_1_En_5_Fig3_HTML.jpg](img/515548_1_En_5_Fig3_HTML.jpg)

图 5-3
y = tan(x) 的标准曲线

网格图是 matplotlib 的一个选项。在正切三角函数曲线的情况下，包含网格很有用，因为它显示了渐近线。

我们可以在下一个示例中允许用户输入要绘制的数据点。

输入绘图数据
下一个示例有一个更重要的 C 程序。该程序计算数学值积矩相关系数。这是衡量图中 x 和 y 值之间关系的一个度量。用户输入 x 和 y 值。C 程序计算这些值的 PMCC 并将其写入文件 `pmccfcnt.bin`，以及 x 和 y 值写入文件 `pmccf.bin`。Python 程序读取这两个文件，并创建一个显示 (x,y) 点和 PMCC 值的图形。如果 x 和 y 值之间的关系是一条正斜率的直线，那么 PMCC 是 +1。如果我们得到一条负斜率的直线，那么 PMCC 是 –1。如果点几乎在一条正斜率的直线上，那么 PMCC 大约是 0.9568。点离直线越远，PMCC 越远离 1，例如，0.7453。

我们来看以下示例，其中我们正在研究一辆汽车在 6 年内的价值如何贬值。在图 5-4 中，x 是年数，y 是以 $1000 为单位的汽车价值。

![../images/515548_1_En_5_Chapter/515548_1_En_5_Fig4_HTML.png](img/515548_1_En_5_Fig4_HTML.png)

图 5-4
汽车贬值的 x,y 点

这个图形在图 5-5 中显示。

![../images/515548_1_En_5_Chapter/515548_1_En_5_Fig5_HTML.png](img/515548_1_En_5_Fig5_HTML.png)

图 5-5
汽车贬值图

```
价值（$1000）
```

汽车贬值的 PMCC 为 0.996961。
PMCC 的公式，**r**，是
r = S[xy / (]S[x *] S[y)          (1)]
其中 S[x] = [√]S[xx       (2)]
和 S[y] = [√]S[yy         (3)]
S[xx =] ∑x² – (∑x)² /
n         (4)
S[yy =] ∑y² – (∑y)² /
n         (5)
S[xy =] ∑xy – (∑x∑y) / n     (6)
**∑x** 表示求所有 x 值的总和。
**∑y** 表示求所有 y 值的总和。
**∑x**^(**2**) 表示将所有 x 值平方然后求和。
**∑y**^(**2**) 表示将所有 y 值平方然后求和。
**∑xy** 表示将每个 x,y 对相乘然后求和。
使用这些值在我们的六个公式中，我们得到
**∑x** = 2.5 + 3.0 + 3.5 + 4.0 + 4.5 + 5.0 + 5.5 + 6.0 =
**∑y** = 11.5 + 10.6 + 9.2 + 7.8 + 6.1 + 4.7 + 3.9 + 1.8
= 55.6
**∑xy** = 2.5*11.5 + 3.0*10.6 + 3.5*9.2 + 4.0*7.8 +
4.5*6.1 + 5.0*4.7 + 5.5*3.9 + 6.0*1.8
= 28.75 + 31.8 + 32.2 + 31.2 + 27.45 + 23.5 + 21.45 + 10.8
= 207.15
**∑x**^(**2**) = 2.5² +
3.0² + 3.5² + 4.0² + 4.5² +
5.0² + 5.5² + 6.0²
= 6.25 + 9 + 12.25 + 16 + 20.25 + 25 + 30.25 + 36
= 155
**∑y**^(**2**) = 11.5² +
10.6² + 9.2² + 7.8² + 6.1² +
4.7² + 3.9² + 1.8²
= 132.25 + 112.36 + 84.64 + 60.84 + 37.21 + 22.09 + 15.21 + 3.24
= 467.84
从我们的 ∑x 和 ∑y 的值中，我们得到
![$$ \overline{x} $$](img/515548_1_En_5_Chapter_TeX_IEq1.png) = ∑x / 8 = 34 /
8 = 4.25
![$$ \overline{y} $$](img/515548_1_En_5_Chapter_TeX_IEq2.png) = ∑y / 8 = 55.6
/ 8 = 6.95
从我们的 ∑x²、∑y² 和 ∑xy 的值中，我们得到
S[xx =] ∑x² – (∑x)² / n
= 155 – 34² / 8 = 10.5
S[yy =] ∑y² – (∑y)² / n
= 467.84 – 55.6² / 8 = 81.42
S[xy =] ∑xy – (∑x∑y) / n
= 207.15 – 34*55.6 / 8 = –29.15
因此，我们现在可以写出
S[x] = [√]S[xx =] 3.24037
S[y] = [√]S[yy =] 9.0233
使用这些值计算 PMCC
r = S[xy / (]S[x *] S[y)]
[**=**] –29.15 / (3.24037 * 9.0233)
[**=**] –0.996961
因此，我们汽车贬值问题的积矩相关系数值为 –0.996961。
这非常接近 –1，这意味着完美的负相关。
如果您不熟悉前面的术语，∑ 是希腊字母“sigma”。因此，在以下程序中，我们将 ∑x 称为“sigmax”，同样适用于前面使用的其他术语。
在程序中，我们使用 sigmax、sigmay、sigmaxsquared、sigmaysquared、xbar、ybar、sigmaxy；。

在以下程序中，如列表 5-6 所示，用户被要求以 x,y 对的形式输入数据点。当你运行此程序时，输入以下点：

```
/*积矩相关系数 */
#define _CRT_SECURE_NO_WARNINGS
#define PY_SSIZE_T_CLEAN
#include 
#include 
#include 
#include "include/Python.h"
main()
{
double xpoints[10], ypoints[10];
double sigmax, sigmay, sigmaxsquared, sigmaysquared, xbar, ybar, sigmaxy;
double sxy, sxx, syy, sx, sy, r;
int i, points;
double fltcnt;
char filename[] = "searchpj3b.py"; /* 要调用的 python 程序 */
FILE* fp2;
FILE *fp;
FILE *fp3;
fp=fopen("pmccf2.bin","w"); /* 存储 (x,y) 值的文件 */
fp3=fopen("pmccfcnt2.bin","w"); /* 存储 PMCC 值的文件 */
/* 用户输入散点图中点的数量 */
/* 最大为 10 */
printf("输入点的数量（最大 10 个）\n");
scanf("%d", &points);
if (points > 10)
{
/* 用户设置的点数超过 10 */
/* 报错 */
printf("错误 - 最大 10 个点\n");
}
else
{
fprintf(fp3,"%d\n",points);
/* 设置存储区域为零 */
sigmax = 0;
sigmay = 0;
sigmaxy = 0;
sigmaxsquared = 0;
sigmaysquared = 0;
/* 用户输入散点图的点 */
for (i = 0;i < points;i++)
{
printf("输入点（x 和 y 由空格分隔）\n");
scanf("%lf %lf", &xpoints[i], &ypoints[i]);
/* 总数增加 x 和 y 点 */
sigmax = sigmax + xpoints[i];
sigmay = sigmay + ypoints[i];
sigmaxy = sigmaxy + xpoints[i] * ypoints[i];
sigmaxsquared = sigmaxsquared + pow(xpoints[i], 2);
sigmaysquared = sigmaysquared + pow(ypoints[i], 2);
}
/* 打印点并将它们写入文件 */
printf("点是 \n");
for (i = 0;i < points;i++)
{
printf(" \n");
printf("%lf %lf", xpoints[i], ypoints[i]);
fprintf(fp,"%lf\t%lf\n",xpoints[i], ypoints[i]);
}
printf(" \n");
fltcnt = points;
/* PMCC 公式中的变量计算 */
xbar = sigmax / fltcnt;
ybar = sigmay / fltcnt;
syy = (1 / fltcnt)*sigmaysquared - ybar * ybar;
sxx = (1 / fltcnt)*sigmaxsquared - xbar * xbar;
sx = sqrt(sxx);
sy = sqrt(syy);
sxy = (1 / fltcnt)*sigmaxy - xbar * ybar;
/* PMCC 值计算 */
r = sxy / (sx*sy);
printf("r 是 %lf", r);
fprintf(fp3,"%lf\n",r);
}
fclose(fp);
fclose(fp3);
/* 调用 python 程序以打印图形 */
Py_Initialize();
fp2 = _Py_fopen(filename, "r");
PyRun_SimpleFile(fp2, filename);
Py_Finalize();
}
列表 5-6
pmccf3.c
```

```
x 值    y 值
1.000000     2.000000
2.000000     3.000000
3.000000     5.000000
4.000000     9.000000
5.000000     10.000000
6.000000     13.000000
```

Python 程序（列表 5-6b）读取数据文件并创建图形。

```
import matplotlib.pyplot as plt
import numpy as np
#if there are 8 entered coordinates then this will be the arrays
#xvals = [0,1,2,3,4,5,6,7]
#yvals = [0,1,2,3,4,5,6,7]
#xvals = [0]*8
#yvals = [0]*8

# 从 pmccf.bin 文件读取数据
y = np.loadtxt("pmccf.bin")
print("从 pmccf.bin 读取数据")
print("y = ",y)



# 从 pmccfcnt.bin 文件读取数据
z = np.loadtxt("pmccfcnt.bin")
print("从 pmccfcnt.bin 读取数据")
print("z = ",z)
a,b = z # a 是输入的坐标数量，b 是 PMCC 值
# zint 是输入的坐标数量
zint = int(a)
print("输入的坐标数量 = ", zint)
print("PMCC = ", b)
float_b = b;
string_b = str(float_b)

# 设置图表的数组
xvals = [0]*zint # 数组的长度是输入的坐标数量
yvals = [0]*zint # 数组的长度是输入的坐标数量

# 从输入的值设置 x 和 y 数组
for x in range(zint):
a,b = y[x]
xvals[x] = a
yvals[x] = b

# 将 x 和 y 值打印给用户
print("xvals = ",xvals)
print("yvals = ",yvals)

# 显示图表
plt.xlabel('x 值')
plt.ylabel('y 值')
plt.title('PMCC 测试图表')
plt.text(1.0, 10, 'PMCC =')
plt.text(2.0, 10, string_b)
plt.plot(xvals, yvals, "ob")
plt.show()
列表 5-6b
searchpj3b.py
```
此输出到命令行

```
输入点数（最大 10 个）

输入点（x 和 y 用空格分隔）
1 2
输入点（x 和 y 用空格分隔）
2 3
输入点（x 和 y 用空格分隔）
3 5
输入点（x 和 y 用空格分隔）
4 9
输入点（x 和 y 用空格分隔）
5 10
输入点（x 和 y 用空格分隔）
6 13
点为
1.000000 2.000000
2.000000 3.000000
3.000000 5.000000
4.000000 9.000000
5.000000 10.000000
6.000000 13.000000
r 是 0.986227
从 pmccf.bin 读取数据
y = [[ 1\.  2.]
[ 2\.  3.]
[ 3\.  5.]
[ 4\.  9.]
[ 5\. 10.]
[ 6\. 13.]]
从 pmccfcnt.bin 读取数据
z = [6\.       0.986227]
输入的坐标数量 =  6
PMCC =  0.986227
xvals = [1.0, 2.0, 3.0, 4.0, 5.0, 6.0]
yvals = [2.0, 3.0, 5.0, 9.0, 10.0, 13.0]
```
这产生了图 5-6 中所示的图表。

![../images/515548_1_En_5_Chapter/515548_1_En_5_Fig6_HTML.jpg](img/515548_1_En_5_Fig6_HTML.jpg)

图 5-6
PMCC 测试图表

在这种情况下，计算出的 PMCC 为 0.986227，非常接近 +1，这将是完美的正相关，其中所有点都恰好位于一条直线上。
接下来，我们将探讨寻找物体质心的机制。

2D 质心绘图
在这里，我们想要找到由 2D U 形曲线 (y = x**2) 和直线 y = 4 围成的区域的质心位置。如果你制作了一个如图 5-7 所示的形状，并用木材或石膏将其制成实心形状，然后将其平放，你应该可以通过将手指放在质心点下方来用手指平衡它。
如果你看下面的图，你可以看到它在 x = 0 的线上是对称的，因此你预计质心将位于那条线上。此外，观察物体，你可以看到形状的上部有更多的物质，因此你预计质心将位于 x = 0 线的上部。我们可以通过使用随机数生成器机制来找出它确切的位置。
计算机上的随机数生成器可以在我们指定的范围内生成随机数。在这里，我们希望我们的数字在曲线 y = x**2 之上和直线 y = 4 之下。我们可以生成 x = –2 和 x = +2 之间的数字和 y = 0 和 y = 4 之间的 y 值。这给我们提供了围绕我们的曲线的方形内的数字。这是 x = –2 和 x = +2 以及 y =0 和 y = 4 之间的方形。当我们为一点生成一个 x 和 y 值时，我们需要检查该点是否位于曲线之上，或者用数学术语来说，y > x**2。我们重复此操作 3500 次。如果 x 和 y 值位于曲线内，则将 x 值相加，将 y 值相加。完成 3500 次后，将 x 总数除以 3500，将 y 总数除以 3500。结果是质心的坐标。我们将所有 3500 个点写入输出文件，以及计算出的质心。

然后，我们将控制权传递给 Python 程序，该程序读取两个文件并在图表上绘制所有生成的点。每个点都是蓝色，质心点是红色。这如图 5-7 所示。

![../images/515548_1_En_5_Chapter/515548_1_En_5_Fig7_HTML.jpg](img/515548_1_En_5_Fig7_HTML.jpg)

图 5-7
我们要找到其质心的形状

C 程序是 cofm5a.c（列表 5-7），嵌入的 Python 程序是 searchpj4.py（列表 5-7b）。

```
# 在此程序中，“质心”缩写为 cofm。
import matplotlib.pyplot as plt
import numpy as np
fhand = open('cofm5a.bin','r') # 由 Cofm5a.c 创建的 (x,y) 值文件
count = 0
#if there are 8 entered coordinates then this will be the arrays
#xvals = [0,1,2,3,4,5,6,7]
#yvals = [0,1,2,3,4,5,6,7]
#xvals = [0]*8
#yvals = [0]*8
y = np.loadtxt("cofm5a.bin") # 读取 x,y 值
print("从 cofm5a.bin 读取数据")
print(y)
z = np.loadtxt("cofm5acnt.bin") # 读取点的数量，xcofm 和 ycofm
print("从 cofm5acnt.bin 读取数据")
print(z)
a,p,j = z # 将 3 个 z 值拆分为单独的变量
zint = int(a)
print("zint 是 ",zint) # 总点数
string_p = str(p)
print("string_p 是 ",string_p ) # 质心的 x 值
string_j = str(j)
print("string_j 是 ",string_j ) # 质心的 y 值
xvals = [0]*zint
yvals = [0]*zint



# 将 x 和 y 坐标存储到 xvals[] 和 yvals[]
for x in range(zint-1):
a,b = y[x]
xvals[x] = a
yvals[x] = b
plt.xlabel('x values')
plt.ylabel('y values')
plt.title('质心图 (红色点为质心)')
plt.plot(xvals, yvals, "ob")
plt.plot(p, j, "or")
plt.show()
列表 5-7b
searchpj4.py
```

```
/*     cofm5a.c
质心计算。
在这个程序中，“质心”被缩写为 cofm。
计算 2D 形状 y = x² 之间的质心，范围在 y = 0 和 y = 4 */
#define _CRT_SECURE_NO_WARNINGS
#define PY_SSIZE_T_CLEAN
#include 
#include 
#include 
#include 
#include 
#include "include/Python.h"
double randfunc();
main()
{
int  I,outcount;
float area,total,count;
FILE *fptr;
char filename[] = "searchpj4.py"; /* python 程序名称 */
FILE* fp2;
FILE *fp3;
time_t t;
/*  本地数组 */
double x, y,xout[3500],yout[3500],xcofm,ycofm;
/* 文件 cofm5a.bin 包含曲线内的所有点 */
/* 文件 cofm5acnt.bin 包含曲线内点的总数以及质心的 x 和 y 位置*/
fptr=fopen("cofm5a.bin","w");
fp3=fopen("cofm5acnt.bin","w");
/* 初始化随机数生成器 */
srand((unsigned) time(&t));
/* 将数组清零 */
for( I = 0; I < pow(x,2))
{
xcofm=xcofm+x;
ycofm=ycofm+y;
total = total+1;
outcount = outcount +1;
xout[outcount] = x;
yout[outcount] = y;
}
count = count+1;
}
area=(total/count)*16;/* 面积是 4x4 或 16 平方单位的正方形的一部分 */
printf("total is %f count is %f\n",total,count);
xcofm=xcofm/total;
ycofm=ycofm/total;
printf("area is %lf\n",area);
printf("cofm is %lf,%lf",xcofm,ycofm);
/*  绘制数据 */
if(outcount >= 2700)
outcount = 2700;
fprintf(fp3,"%d\t%lf\t%lf\n",outcount,xcofm,ycofm);
for(I = 1; I<=outcount-1;I++)
fprintf(fptr,"%lf %lf\n",xout[I],yout[I]);
fclose(fptr);
fclose(fp3);
/* 调用 python 程序读取文件并生成显示质心位置的图表 */
Py_Initialize();
fp2 = _Py_fopen(filename, "r");
PyRun_SimpleFile(fp2, filename);
Py_Finalize();
}
double randfunc()
{
/* 获取 0 到 1 之间的随机数 */
double ans;
ans=rand()%1000;
ans=ans/1000;
return ans; /* 将随机数返回给调用者 */
}
列表 5-7
cofm5a.c
```

此代码在命令行产生以下输出：

```
total is 2331.000000 count is 3500.000000
area is 10.656000
cofm is 0.006847,2.359818Data read from cofm5a.bin
[[-1.548  3.268]
[-0.872  2.716]
[-0.16   0.068]
...
[ 0.136  2.972]
[ 0.18   0.172]
[ 1.484  3.744]]
Data read from cofm5acnt.bin
[2.331000e+03 6.847000e-03 2.359818e+00]
zint is  2331
string_p is  0.006847
string_j is  2.359818
```

此代码产生以下图表，如图 5-8 所示。

![../images/515548_1_En_5_Chapter/515548_1_En_5_Fig8_HTML.jpg](img/515548_1_En_5_Fig8_HTML.jpg)

图 5-8
质心图

质心由红色点表示。你可以猜测这可能是正确的，因为物体的形状关于 x = 0 的线对称，而这个点看起来就在这条线上，形状的顶部有更多的蓝色点，而红色点位于形状的顶部。
这个嵌入的 Python 程序展示了 C 和 Python 的优点，以及嵌入技术的有用性。
我们现在将探讨直方图，因为它们在许多经济学领域都有用。

直方图
直方图是一种表示数据分布的图形方式。它们在外观上类似于条形图，但它们显示的是分布的频率密度，而不是频率。
图中的条形被称为“桶”。

以下程序显示了一个显示数字分布的直方图：

```
1,2,3,4,45,66,67,68,69,70,84.88,91,94
```

程序将这些值分组到十个桶中。我们在程序中指定我们想要十个桶，这个值用于调用 plt.hist 函数，该函数绘制直方图。该函数调用的回复告诉你每个桶中有多少项。然后我们可以将其打印出来，我们看到值如下：

```
4\. 0\. 0\. 0\. 1\. 0\. 1\. 4\. 0\. 3.
```

因此，第一个桶中有四个项（来自我们之前列表中的 1,2,3,4），下一个三个桶中没有，下一个有一个，等等。

在列表 5-8 中，我们然后绘制直方图，如图 5-9 所示。

```
import matplotlib.pyplot as plt
values = [1,2,3,4,45,66,67,68,69,70,84.88,91,94]

# 使用 `values’ 数据绘制 10 个桶的直方图
number_of_bins = 10
n = plt.hist(values, number_of_bins, facecolor='blue')
print(n[0]) # 每个桶中的计数

# 绘制直方图
plt.title('测试直方图')
plt.xlabel('预设的 1 到 100 之间的数字')
plt.ylabel('每个桶中的数字')
plt.show()
This outputs
[4\. 0\. 0\. 0\. 1\. 0\. 1\. 4\. 0\. 3.]
列表 5-8
plot2b.py
```

![../images/515548_1_En_5_Chapter/515548_1_En_5_Fig9_HTML.jpg](img/515548_1_En_5_Fig9_HTML.jpg)

图 5-9
测试直方图

此直方图机制用于本章末尾的练习中。
我们的最后一个示例展示了如何将图片导入到我们的程序中。

导入图片

Python 有 “Image”， “ImageDraw”，和 “ImageFont”，可以从 “PIL” 导入并嵌入到 C 程序中。这些可以通过 Python 程序使用，以读取文件中的照片并打印它。然后我们可以用文本覆盖一些图片。列表 5-9 展示了这一点。

```
#define PY_SSIZE_T_CLEAN
#include 
#include 
#include "include/Python.h"
int main()
{
char filename[] = "embim9.py";
FILE* fp;
Py_Initialize();
fp = _Py_fopen(filename, "r");
PyRun_SimpleFile(fp, filename);
Py_Finalize();
return 0;
}
列表 5-9
cpythim1.c
```

Python 程序（列表 5-9b）读取包含罗马照片的文件，并绘制图像。然后它在图像顶部写上标题“Rome 2016”。这如图 5-10 所示。

```
from PIL import Image, ImageDraw, ImageFont
# 使用 Image 模块打开图像
im = Image.open("5Rome.jpg") # 罗马照片
myFont = ImageFont.truetype(r'C:\Users\System-Pc\Desktop\arial.ttf', 80)
# 代码中路径前的 'r' 字符是必要的，如果路径包含反斜杠，因为反斜杠可能被解释为转义字符。
d1 = ImageDraw.Draw(im)



# 在图片顶部打印文本 "Rome 2016"
d1.text((28, 36), "Rome 2016", font=myFont, fill=(255, 0, 0))
# 显示最终图像
im.show()
列表 5-9b
embim9.py
```

![../images/515548_1_En_5_Chapter/515548_1_En_5_Fig10_HTML.png](img/515548_1_En_5_Fig10_HTML.png)

图 5-10
导入的图片

摘要
本章展示了如何将 Python 代码和完整的 Python 程序嵌入到 C 程序中。我们展示了如果需要执行 Python 比 C 更擅长的任务时，这将是多么宝贵。

练习

1.  编写一个 C 程序，读取用户输入的 20 个考试分数（0 到 100）。将 20 个分数写入文件。编写一个 Python 程序，读取该文件，并从 20 个值中创建直方图。从 C 程序中调用 Python 程序。

6. 套接字

套接字系统允许两个或更多程序通过互联网相互通信。如果需要，程序之间可以双向发送消息。可以传输文件，并且我们可以让一个套接字同时与几个其他套接字通信（这称为“多线程”）。

套接字的更深入了解
使用预定义序列进行通信的两个套接字的术语称为“握手”。这些预定义序列称为“协议”。服务器和客户端都必须遵守相同的协议；否则，它们将无法工作。这有点像两个人说不同的语言，而且他们都不懂对方的语言。他们的沟通很快就会崩溃。
一个相当常用的协议是 TCP/IP，它是“传输控制协议/互联网协议”的缩写。该协议用于互联网。每个使用互联网的设备都有自己的“IP 地址”。这是一个唯一的地址。您可以使用命令行工具“ipconfig”找到您使用的计算机的 IP 地址。
IP 地址具有相同的格式。一个地址可能是“123.456.7.89”。地址始终由四个由句点分隔的数字组成。这种类型的 IP 地址称为 IPv4，地址是 32 位。有一个新的 IP 地址版本称为 IPv6，其中地址是 128 位。在这里，我们将使用 IPv4。

Python 中的套接字系统通过我们熟悉的“**import**”指令访问。在这种情况下，我们使用

```
import socket
```

使用套接字系统的程序被分类为“**服务器**”或“**客户端**”。一般来说，服务器负责通信，客户端请求连接到它。一旦建立连接，就可以从服务器到客户端和从客户端到服务器发送消息。

图 6-1 显示了服务器和客户端的主要代码调用。

![../images/515548_1_En_6_Chapter/515548_1_En_6_Fig1_HTML.png](img/515548_1_En_6_Fig1_HTML.png)

图 6-1
服务器-客户端机制

在每一侧，程序都会发出“**socket**”命令，该命令在程序中启动套接字机制。
在服务器端，下一个命令是“**bind**”。这使发出“bind”的程序成为服务器。在绑定命令中给出了 IP 地址和端口号。
服务器的下一个命令是“**listen**”。在这里，服务器等待来自客户端程序的连接命令。
在客户端，在初始的“**socket**”命令之后，它发出一个“**connect**”命令来与服务器建立连接。然后它调用“**connect**”来连接到特定的服务器（由 IP 地址和端口号标识）。
现在服务器发出一个“**accept**”命令来接受来自客户端的连接命令。
现在连接已经建立，服务器和客户端可以相互发送和接收消息。
当服务器和客户端之间的所有业务都完成时，客户端向服务器发送一个“**close**”命令，并结束它们之间的连接。
通过互联网发送的消息通常使用 UTF-8。
UTF-8 是 Unicode 的一部分，Unicode 是为每个字符分配唯一数字的国际标准。它与 ASCII 类似。它使用 1、2、3 或 4 个字节进行编码（通常只有 1 个字节）。
消息中的数据通常以字符串格式存在，并且使用 .encode() 命令将其转换为 UTF-8。如果服务器程序将其发送到客户端程序，则客户端使用 .decode() 将其转换回字符串格式。
我们现在可以查看不同类型的套接字。

基本客户端-服务器
这是一个基本的单向服务器和客户端组合。有一个基本的连接和通信，如前面图所示。服务器启动并等待来自客户端的连接。客户端启动并连接到服务器。服务器向客户端发送消息。客户端接收此消息并打印它。然后连接终止。
如果您的客户端和服务器在同一台机器上，则可以使用“gethostname”命令获取其标识符，然后使用它与端口号一起使用其完整地址。
如果您的服务器和客户端在不同的机器上，则不能使用“gethostame”，而必须使用它们的 IP 地址。
在这里，我们的服务器和客户端在同一台机器上，因此我们可以使用“gethostame”。如果我们想找到我们的 IP 地址，我们可以使用命令 socket.gethostbyname(hostname)。

列表 6-1 是服务器。

```

# 套接字服务器
import socket               # 加载套接字模块
skt = socket.socket()         # 创建一个套接字（在本程序中将其称为 skt）
hostname = socket.gethostname()  # 获取本地主机机名
print(hostname)  # 打印主机机名
port = 12357                # 预留一个端口（与客户端端口相同）
skt.bind((hostname, port))        # 绑定主机名和端口（建立服务器状态）
skt.listen(5)                 # 等待客户端连接。
while True:
con, accaddr = skt.accept()     # 接受来自客户端的连接。

# 'con' 是服务器和客户端之间的开放连接，'accaddr' 是 IP 地址和端口号
print('con is ', con) # 打印值给用户
print('accaddr is ', accaddr) # 打印值给用户
print('Received connection from', accaddr) # 打印值给用户
message = "Got your connection"
con.send(message.encode()) # 向客户端发送消息以确认连接
con.close()                # 关闭连接
break
服务器输出以下内容：
user-PC
con is  
accaddr is  ('123.456.7.89', 63730)
Received connection from ('123.456.7.89', 63730)
（其中“123.456.7.89”字符是 IP 地址）。
列表 6-1
socser10cx.py
```

第二个程序，列表 6-2，是客户端。

```

# 套接字客户端
import socket               # 加载套接字模块
skt = socket.socket()         # 创建一个套接字
hostname = socket.gethostname() # 获取本地机名
port = 12357                # 预留一个端口（必须与服务器相同）
skt.connect((hostname, port)) # 连接到服务器
data = skt.recv(1024) # 从服务器接收数据
print('data is ',data.decode()) # 打印接收到的数据行
skt.close()                     # 关闭连接
列表 6-2
soccli10bx.py
```

客户端输出以下内容：
**data is Got your connection**
**这展示了基本的套接字操作。我们现在将查看套接字之间的文件传输。**

服务器-客户端对发送-接收文件
以下服务器-客户端对发送/接收文件。
服务器读取文件“pjfile1.txt”的每一行，并将其单独发送到客户端。

“pjfile1.txt”包含

```
这是我的行
第二行
第三行
第四行
最后一行
```

客户端读取从服务器接收到的每一行，将其打印出来，并将其写入输出文件“pjrecfile”。

列表 6-3 显示了文件发送的服务器。

```



# 将文件发送到客户端
import socket                   # 导入 socket 模块
port = 3000                     # 为你的服务保留一个端口。
s = socket.socket()             # 创建一个 socket 对象
host = socket.gethostname()     # 获取本地机器名称
s.bind((host, port))            # 绑定到端口
s.listen(5)                     # 现在等待客户端连接。
print ('服务器正在运行')
while True:
conn, addr = s.accept()     # 与客户端建立连接。
print ('从', addr, '获得连接')
data = conn.recv(1024) # 从客户端接收连接
print('服务器收到', bytes.decode(data)) # 打印收到的数据
filename='pjfile1.txt'  # 要打开的文件名
file = open(filename,'rb') # 打开要发送的文件

# 读取文件中的每一行并发送到客户端
line = file.read(1024)
while (line):
conn.send(line) # 将行发送到客户端
print('服务器收到 ',bytes.decode(line)) # 告诉用户客户端已收到的行
line = file.read(1024) # 读取下一行
file.close() # 发送完毕后关闭文件
print('发送完毕')
conn.send(str.encode('感谢连接')) # 向客户端发送最终消息
conn.close() # 关闭连接
break
列表 6-3
socserfile.py
```
连接后，服务器输出

```
服务器收到 客户端已连接
发送  这是我的行
第二行
第三行
第四行
最后一行
发送完毕
```

下一个程序，如列表 6-4 所示，是相关的客户端程序，它读取并打印文件。然后它创建一个输出文件并将读取的文件写入其中。

```

# Socket 客户端程序

# 从服务器接收文件

# 并将其写入新文件
import socket                   # 导入 socket 模块
s = socket.socket()             # 创建一个 socket 对象
host = socket.gethostname()     # 获取本地机器名称
port = 3000                     # 设置你的服务端口。
s.connect((host, port)) # 连接到服务器
s.send(str.encode("客户端已连接")) # 向用户发送连接确认

# 打开输出文件（pjrecfile）
with open('pjrecfile', 'wb') as file:
print ('文件已打开')
while True:
print('从服务器接收数据')
data = s.recv(1024) # 从服务器接收每行数据（最多 1024 字节）
print('数据是 ',bytes.decode(data)) # 打印收到的数据行
if not data:
break

# 将数据写入文件
file.write(data)
file.close() # 关闭输出文件
print('从服务器接收文件')
print('写入输出文件 pjrecfile')
s.close() # 关闭连接
print('连接关闭')
列表 6-4
socclifile.py
```
连接后，客户端输出

```
文件已打开
从服务器接收数据
数据是  这是我的行
第二行
第三行
第四行
最后一行
从服务器接收数据
数据是  感谢连接
从服务器接收数据
数据是
从服务器接收文件
写入输出文件 pjrecfile
连接关闭
```
pjrecfile 包含

```
这是我的行
第二行
第三行
第四行
最后一行
感谢连接
```
这展示了使用 socket 进行文件传输的方法。到目前为止，我们只看了服务器与一个客户端的通信。现在我们将扩展这个。

线程程序

一个线程化的 socket 系统可以同时有多个客户端程序连接到服务器。客户端可以多次连接和断开连接。服务器在一个循环中等待客户端连接。列表 6-5 显示了线程化服务器的代码**。**

```
import socket     # 导入 socket 模块
from _thread import * # 线程软件
import os
mypid = os.getpid()# 获取此程序的进程 ID (pid)
print('服务器我的 pid 是', mypid) # 打印 pid，以防用户想要'任务管理器'此程序
ServerSocket = socket.socket()
host = socket.gethostname()     # 获取本地机器名称
port = 1234
ThreadCount = 0     # 连接的客户端数量
ServerSocket.bind((host, port))
print('等待客户端连接')
ServerSocket.listen(5) # 等待客户端连接

# 为每个连接的客户端的函数
def threadcli (cliconn):
cliconn.sendall(str.encode('连接'))
while True:
data = cliconn.recv(2048) # 从客户端接收消息
reply = '服务器回复: ' + data.decode() # 设置回复
if not data:
break
cliconn.sendall(str.encode(reply)) # 向客户端发送回复
cliconn.close()

# 等待来自新客户端的连接
while True:
Cli, addr = ServerSocket.accept()
print('连接到: ' + addr [0] + ':' + str(addr [1]))
print(Cli) # 显示服务器和客户端地址
start_new_thread(threadcli, (Cli, )) # 从 '_thread' 导入函数

# 这调用本地函数 'threadcli'

# 每个线程化的客户端都保持在它自己的

# 'threadcli' 函数中
ThreadCount += 1 # 将 1 添加到连接的客户端数量
print('线程号: ' + str(ThreadCount))
ServerSocket.close()
列表 6-5
socserthreadgx2.py
```
连接后，服务器输出

```
服务器我的 pid 是 6296
等待客户端连接
连接到: ..................................(IP 地址和端口号)
线程号: 1
```
第二个程序是客户端。当客户端想要结束连接时，用户输入'windup'并关闭连接。列表 6-6 显示了线程化客户端的代码**。**

```
import socket
import os
mypid = os.getpid() # 获取此程序的进程 ID (pid)
print('客户端我的 pid 是', mypid) # 打印 pid
ClientSocket = socket.socket()
host = socket.gethostname()     # 获取本地机器名称
port = 1234
print('等待连接')
ClientSocket.connect((host, port)) # 连接到服务器
Response = ClientSocket.recv(1024)
print(ClientSocket) # 显示服务器和客户端地址
while True:
Input = input('输入消息: ') # 请求用户输入他们的消息
ClientSocket.send(str.encode(Input)) # 将消息发送到套接字
Response = ClientSocket.recv(1024) # 从服务器获取响应
if( Response.decode()) =='服务器回复: windup':



# 如果客户端想要断开与服务器的连接，用户输入 'windup'
break
print(Response.decode())
ClientSocket.close() # 关闭客户端
列表 6-6
socclithreadgx2.py
```

连接后，客户端输出

```
客户端 我的进程 ID 是 2248
等待连接
输入消息：来自客户端 1 的问候
服务器回复：来自客户端 1 的问候
输入消息：windup
```

这显示了多个客户端连接到单个服务器。由于客户端可以连接、断开连接然后重新连接，这可能会导致冗余服务器出现问题。我们现在将探讨这个问题。

关闭线程化服务器
大多数套接字客户端和服务器可以常规关闭。然而，在多线程套接字的情况下，服务器可能会无限期地运行，因为许多客户端可以在一段时间内连接和断开连接。

如果我们确定所有客户端都已从服务器断开连接，并且我们想要关闭服务器，我们可以使用命令行指令“tasklist”和“taskkill”来实现。

“tasklist”
命令为我们提供了当前正在运行的任务列表。以下是一个示例：

```
C:\Users\user\AppData\Local\Programs\Python\Python37>tasklist
Image Name            PID  Session Name       Session#    Memory Usage
=================== ======== ================ =========== ============
System Idle Process      0 Services            0                    8 K
System                   4 Services            0                   36 K
Registry               100 Services            0               51,384 K
smss.exe               352 Services            0                  648 K
csrss.exe              516 Services            0                2,744 K
wininit.exe            628 Services            0                3,852 K
services.exe           700 Services            0                6,616 K
lsass.exe              708 Services            0               14,688 K
svchost.exe            904 Services            0               22,944 K
fontdrvhost.exe        932 Services            0                1,568 K
svchost.exe             68 Services            0               14,284 K
cmd.exe              12004 Console             3                5,044 K
conhost.exe           9936 Console             3               19,564 K
UserOOBEBroker.exe   11604 Console             3                9,040 K
notepad.exe           1448 Console             3               44,144 K
notepad.exe          10452 Console             3               41,768 K
python.exe            6576 Console             3               10,596 K
cmd.exe               7104 Console             3                5,048 K
conhost.exe           1332 Console             3               19,580 K
cmd.exe              10344 Console             3                5,284 K
conhost.exe           6120 Console             3               19,512 K
Microsoft.Photos.exe   772 Console             3                8,356 K
RuntimeBroker.exe    12072 Console             3               31,176 K
tasklist.exe          4944 Console             3                9,836 K
C:\Users\user\AppData\Local\Programs\Python\Python37>
```

我们看到我们的 python.exe 程序就在这个列表中。我们可以使用以下方式关闭它：

```
C:\Users\user\AppData\Local\Programs\Python\Python37> taskkill /F /IM python.exe
SUCCESS: The process "python.exe" with PID 6576 has been terminated.
C:\Users\user\AppData\Local\Programs\Python\Python37>
或者我们可以使用 PID 来终止它'
```

如果有多个 python.exe 在运行，我们需要确保我们终止的是正确的程序。每个运行程序都有一个唯一的进程 ID 或 PID。我们可以使用 PID 来确保我们终止的是正确的程序。这里，我们展示了一个包含两个 python.exe 程序的任务列表。

```
C:\Users\user\AppData\Local\Programs\Python\Python37>tasklist
Image Name             PID  Session Name      Session#    Memory Usage
=================== ======== ================ =========== ============
System Idle Process      0 Services            0                   8 K
System                   4 Services            0                  36 K
Registry               100 Services            0              52,328 K
smss.exe               352 Services            0                 648 K
csrss.exe              516 Services            0                2,752 K
wininit.exe            628 Services            0                3,852 K
services.exe           700 Services            0                6,600 K
lsass.exe              708 Services            0               14,768 K
svchost.exe            904 Services            0               22,944 K
fontdrvhost.exe        932 Services            0                1,568 K
svchost.exe             68 Services            0               14,268 K
svchost.exe           1056 Services            0               19,188 K
svchost.exe           1084 Services            0               25,116 K
svchost.exe           1120 Services            0               23,404 K
svchost.exe           1288 Services            0               27,984 K
svchost.exe           1344 Services            0               66,208 K
notepad.exe           1448 Console             3               44,144 K
notepad.exe          10452 Console             3               41,800 K
cmd.exe               7104 Console             3                5,052 K
conhost.exe           1332 Console             3               19,620 K
cmd.exe              10344 Console             3                5,284 K
conhost.exe           6120 Console             3               19,956 K
Microsoft.Photos.exe   772 Console             3                8,356 K
RuntimeBroker.exe    12072 Console             3               31,196 K
svchost.exe          12704 Services            0                9,592 K
audiodg.exe           4716 Services            0               11,748 K
smartscreen.exe      12000 Console             3               22,928 K
python.exe            5492 Console             3               10,548 K
python.exe           16648 Console             6               11,100 K
tasklist.exe          2448 Console             3                9,824 K
如果我们知道它是具有 PID 5492 的程序，我们可以输入
C:\Users\user\AppData\Local\Programs\Python\Python37>taskkill /F /PID 5492
```

然后我们会收到

```
SUCCESS: The process with PID 5492 has been terminated.
C:\Users\user\AppData\Local\Programs\Python\Python37>
如果你有两个或更多正在运行的 python.exe 程序（每个程序都有一个不同的 PID），
你可能不知道要终止哪个。如果我们知道我们可能需要从命令行终止我们的进程，
我们可以在程序启动时打印出其 PID。它可以使用 os 库中的 getpid() Python 指令来找到其 PID。

因此，在我们的程序中，我们会包含

```
import os
mypid = os.getpid()
print('My pid is', mypid)
```

所以 os.getpid() 指令会返回程序 PID 到变量“mypid”，然后程序会打印出这个值。用户可以使用“taskkill”命令，如之前所示，使用相关的 PID，例如：

```
C:\Users\user\AppData\Local\Programs\Python\Python37>python Socclithreadg.py
My pid is 4120
等待连接

输入消息：
```

然后在不同的窗口中，我们会使用 taskkill

```
C:\Users\user\AppData\Local\Programs\Python\Python37>taskkill /F /pid 4120 /T
```

然后我们会收到

```
SUCCESS: The process with PID 4120 (child process of PID 16520) has been terminated.
C:\Users\user\AppData\Local\Programs\Python\Python37>
本节展示了如何关闭服务器。这种机制仅在必要时使用。我们现在将探讨“聊天”程序。

聊天程序
聊天套接字程序在两个方向都有发送和接收。服务器仍然启动连接过程，但对话是双向的（因此称为“聊天”）。

第一个程序，如列表 6-7 所示，是服务器。

```

# 服务器端脚本



# Socket 服务器程序
import time, socket, sys
服务器端口号 = 1000
服务器套接字 = socket.socket()
主机名 = socket.gethostname()
服务器套接字.bind((主机名 ,服务器端口号))
服务器套接字.listen(1) # 等待客户端连接
print ("服务器已启动")
连接套接字, 地址 = 服务器套接字.accept() # 接受客户端连接
while True:
句子 = 连接套接字.recv(2048).decode() # 接收传入的消息
print('>> ',句子) # 将消息打印给用户
消息 = input(">> ") # 请求用户输入回复
连接套接字.send(消息.encode()) # 发送回复
if(消息 == 'windup'):
连接套接字.close() # 'windup'消息意味着用户想要断开连接
break
列表 6-7
socsert2x.py
```
服务器输出（检查客户端输出以查看双向聊天）：

```
服务器已启动
>>  来自客户端的问候
>>  来自服务器的问候
>>  windup
>>  windup
```

第二个程序，如
列表 6-8，是客户端。
当客户端想要结束聊天时，用户输入‘windup’，聊天即关闭。

```

# 客户端脚本

# Socket 客户端程序
import time, socket, sys
服务器名称 = socket.gethostname()
服务器端口号 = 1000
客户端套接字 = socket.socket()
主机名 = socket.gethostname()
客户端套接字.connect((服务器名称,服务器端口号)) # 连接到服务器
while True:
句子 = input(">> ") # 输入你的消息
客户端套接字.send(句子.encode())# 发送你的消息
消息 = 客户端套接字.recv(2048) # 接收回复
print (">> ", 消息.decode()) # 打印回复
if(句子 == 'windup'):
客户端套接字.close() # 'windup'命令意味着用户想要断开连接
break
列表 6-8
socclit2x.py
```
客户端输出（检查服务器输出以查看双向聊天）：

```
>> 来自客户端的问候
>>  来自服务器的问候
>> windup
>>  windup
这演示了双向发送和接收套接字。
本章展示了套接字服务器和客户端的交互方式以及它们可以如何以不同的组合使用。
```

总结
本章说明了套接字服务器和客户端如何交互以及它们如何被用于不同的组合。

练习

1.  编写服务器和客户端的聊天程序。然后编写另外两个程序，其中与第一个两个程序唯一的不同是端口号。在不同的窗口上运行所有四个程序。检查具有相同端口号的服务器-客户端对是否可以互相聊天（即，具有一个端口号的服务器不应与具有不同端口号的客户端聊天）。

索引

A

accept 命令

代数规则

修改年龄

算术运算

数组

追加

删除

插入

搜索

更新

B

bind 命令

C

close 命令

connect 命令

conn.total_changes

C 编程语言

添加两个整数

数据数组

do while 循环

文件访问

函数

Goto 命令

if else

if else if

for 循环

数学/逻辑符号

乘除两个数

printf

变量大小

字符串

结构

switch 指令

D

数据类型

DELETE 命令

删除行

字典

修改

追加

创建

删除

搜索

E

嵌入式 Python

输入数据以绘图

直方图

导入图片

机制

绘制 2D 线

绘制三角曲线

绘制两条 2D 线

Python 代码

2D 中心，质量图

encode()命令

执行命令

F

feof(fp)

文件访问

fclose

fopen

学生记录文件

文件更新

fread

numread

结构

fopen 命令

G

getchar 和 putchar 指令

gethostname

getmarks

H

握手

I, J, K

if 语句

import 指令

#include<stdio.h>

INSERT INTO 命令

插入行

预设行

用户输入行

L

line.split()函数

list(range(0,100,10))函数

列表

追加

删除

读取条目

更新

for 循环

循环

for 循环

while 循环

M

数学函数

matmul 函数

matplotlib 和 numpy

matplotlib.pyplot

矩阵算术

矩阵乘法

N, O, P, Q

Numpy

计算

R

回归

S

SELECT 命令

选择行

年龄

所有

预设

Socket

聊天程序

客户端-服务器

定义

主代码调用

服务器-客户端机制

服务器-客户端对发送/接收文件

TCP/IP

线程化服务器，关闭

线程化系统

strcat

strcmp

strcpy

string.h 库

字符串

strlen

结构化查询语言（SQL）

创建数据库

创建表

定义

删除行

插入行，机制

插入两个预设行

六个预设行

用户

读取表

SQLite

sqlite3

典型数据库表

更新行

降序，年龄

插入/更新

预设

选择行

用户

用户输入选择，年龄

开关

T

tasklist 命令

元组

连接两个元组

转换列表/字符串

创建

创建嵌套元组

创建重复元组

创建变量

删除

读取

搜索

单元素元组

U

UPDATE 命令

用户编写的函数

V

变量

字符

读取数据

实数（Float）数字

类型

W, X, Y, Z

while 循环

```
