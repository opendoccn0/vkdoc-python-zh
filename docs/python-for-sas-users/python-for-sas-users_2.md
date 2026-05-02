# 2. Python 类型与格式化

在本章中，我们将讨论 Python 的“类型”以及字符串和数字的格式化。Python 有不同的“类型”，其中一些是语言内置的，一些由第三方添加，还有一些由 Python 代码创建。这些类型可以表示各种数据，并允许 Python 除了用作数据处理语言之外，还能用作通用编程语言。通常来说，SAS 程序员无需关心数据类型。这是因为用于在 Foundation SAS 数据集 (.sas7bdat) 中存储变量的数据模型很简单。SAS 的“数据类型”要么是数值型，要么是字符型。在内部，SAS 使用浮点表示法来表示数值。

在读取或写入数值或字符数据时，SAS 语言无需用户干预即可处理大量细节。例如，SAS 输入格式（包括 SAS 提供的和用户定义的）为读取数值和字符数据输入的各种数据类型提供了映射。类似地，SAS 输出格式提供了写入各种数据类型所需的映射。我们将从讨论数值开始，然后是字符串（SAS 中的字符变量值）。在本章后续部分，我们将研究 Python 如何格式化数值和字符数据类型。

我们首先研究数值，其中包括用于真值测试的布尔类型运算符。接着概述 Python 所称的字符串（SAS 所称的字符变量）。最后，我们将讨论数值和字符串的格式化。



## 数值类型

Python 有三种不同的数值数据类型：

1.  整数

2.  浮点数

3.  复数

此外，布尔值是整数的一个子类型，这一点将详细讨论。复数不在本书讨论范围之内，因此不予讨论。在 Python 中，数字要么是数值字面量，要么是内置运算符或函数的运算结果。任何包含指数符号或小数点的数值字面量都会被映射为浮点类型。整数，包括十六进制、八进制和二进制数，都会被映射为整数类型。

Python 允许“混合”算术运算，这意味着表达式中可以混合使用不同类型的数值。在代码清单 2-1 中，内置函数 `type()` 用于返回对象的数据类型。（在本书中，我们将广泛依赖内置的 `type()` 函数来获取 Python 对象的信息。）

```
>>> nl = '\n'
>>>
>>> x = 1
>>> y = 1.5
>>> z = x * y
>>>
>>> print(nl                     ,
...       'x type is:' , type(x) , nl,
...       'y type is:' , type(y) , nl,
...       'z type is:' , type(z))
x type is: 
y type is: 
z type is: 
代码清单 2-1
混合类型
```

在这个例子中，`x` 是整数，`y` 是浮点数。`x` 和 `y` 的乘积被赋值给 `z`，Python 随后将其转换为浮点数。这说明了 Python 用于混合算术运算的规则。这个例子也很好地展示了 Python 作为一门语言的简洁性。与 SAS 语言类似，无需声明变量及其关联的数据类型，因为它们会从使用中推断出来。

相比之下，Base SAS 语言不区分整数和浮点数。较新的 SAS 语言实现，如 DS2 和云分析服务（CAS），定义了一系列数值数据类型，例如整数和浮点数。这些较新的语言实现不在本书讨论范围之内。代码清单 2-2 展示了用 SAS 编写的相同程序逻辑。其中包含了 SAS 日志中的行号。

```
4   data types;
5      x = 1;
6      y = 1.5;
7      z = x*y;

9      Put "x is: " x /
10         "y is: " y/
11         "z is: " z;

13 title "SAS Reported 'type' for numeric variables";
14 proc print data=sashelp.vcolumn(where=(libname='WORK' and
15                                 memname='TYPES'));
16    id name;
17    var type;
18 run;
OUTPUT:
x is: 1
y is: 1.5
z is: 1.5
代码清单 2-2
SAS 数据类型
```

这个 SAS 程序创建了临时 SAS 数据集 `WORK.TYPES`。创建 SAS 数据集后，我们可以搜索 SAS 字典表 `SASHELP.VCOLUMN`，并返回与 SAS 变量 `x`、`y` 和 `z` 关联的“类型”。`PROC PRINT` 的结果显示在图 2-1 中。它显示变量 `x`、`y` 和 `z` 被定义为 `num`，表明它们是数值型。

![../images/440803_1_En_2_Chapter/440803_1_En_2_Fig1_HTML.jpg](img/440803_1_En_2_Fig1_HTML.jpg)

图 2-1

SAS 数值数据类型

在使用 SAS 和 Python 时，你不太可能遇到与数据类型差异相关的问题。在大多数情况下，与数据类型映射相关的问题出现在从外部环境（尤其是关系型数据库）读取数据时。我们将在第 6 章“pandas 读写器”中详细讨论这些问题。

### Python 运算符

与 SAS 类似，Python 解释器允许将各种数学表达式和函数组合在一起。Python 的表达式语法与 SAS 语言非常相似，分别使用运算符 +、–、* 和 / 进行加法、减法、乘法和除法运算。并且与 SAS 一样，括号 (()) 用于对操作进行分组以控制优先级。

表 2-1 展示了 Python 浮点数和数值类型运算的优先级（不包括复数）。

表 2-1

Python 算术运算优先级^(¹¹)

| 优先级 | 操作 | 结果 |
| --- | --- | --- |
| 1 | x ** y | x 的 y 次幂 |
| 2 | divmod(x, y) | 对 (x // y, x % y) |
| 3 | float(x) | x 转换为浮点数 |
| 4 | int(x) | x 转换为整数 |
| 5 | abs(x) | x 的绝对值 |
| 6 | +x | x 不变 |
| 7 | –x | x 取负 |
| 8 | x  %  y | x / y 的余数 |
| 9 | x // y | x 和 y 的向下取整除法 |
| 10 | x  *  y | x 和 y 的乘积 |
| 11 | x / y | x 除以 y 的商 |
| 12 | x – y | x 和 y 的差 |
| 13 | x  +  y | x 和 y 的和 |

## 布尔值

如前所述，Python 的布尔数据类型是整数的一个子类型。由于其在数据清洗任务和通用测试中的实用性，我们将详细讨论这种数据类型。Python 的两个布尔值是 `True` 和 `False`，大小写如所示。在数值上下文中，例如，当用作算术运算的参数时，它们的行为类似于整数，`False` 的值为 0，`True` 的值为 1。这在代码清单 2-3 中进行了说明。

```
>>> print(bool(0))
False
>>> print(bool(1))
True
代码清单 2-3
0 和 1 的布尔值测试
```

相比之下，SAS 没有布尔数据类型。因此，SAS 数据步代码通常被构建为一系列级联的 `IF-THEN/DO` 块，用于执行布尔风格的真值测试。不过，SAS 确实有隐式的布尔测试运算符。例如，`SET` 语句上的 `END=` 变量选项。当读取 SAS 数据集时，此功能用作文件结束指示符。`END=` 变量选项的值初始化为 0，当 `SET` 语句读取 SAS 数据集中的最后一条观测时，该值被设置为 1。

其他 SAS 函数也使用隐式布尔逻辑。例如，用于在字符串中搜索字符的 `FINDC` 函数，如果在目标字符串中未找到搜索片段，则返回 0 或 false。每个 Python 对象都可以被解释为布尔值，并且要么是 True，要么是 False。

以下 Python 对象始终为 False：

*   None

*   False

*   0（对于整数、浮点数和复数）

*   空字符串

*   空集合，例如 “ ”、( )、[ ]、{ }



### 比较运算符

Python 有八个比较运算符，如表 2-2 所示。它们都具有相同的优先级，高于表 2-1 中布尔运算符的优先级。

表 2-2

Python 比较操作

| 操作 | 含义 |
| --- | --- |
| < | 严格小于 |
| <= | 小于或等于 |
| > | 严格大于 |
| >= | 大于或等于 |
| == | 等于 |
| != | 不等于 |
| is | 对象身份 |
| is not | 否定对象身份 |

最后两个 Python 比较运算符 `is` 和 `is not` 在 SAS 中没有直接对应的运算符。你可以将 Python 的 `is` 和 `is not` 视为测试对象身份，即两个或多个对象是否相同。换句话说，两个对象是否指向同一个内存位置？Python 对象可以被视为一个保存数据值和一组相关操作的内存位置。这个概念在代码清单 2-4 和 2-5 中得到了进一步说明。

```
>>> x = 32.0
>>> y = 32
>>> if (x == y):
...   print ("True. 'x' and 'y' are equal")
... else:
...   print("False. 'x' and 'y' are not equal")
...
True. 'x' and 'y' are equal
代码清单 2-4
Python 等价性测试
```

在此示例中，`x` 被赋值为 32.0，`y` 被赋值为 32。第 3 到第 6 行展示了 Python 的 `IF/ELSE` 结构。正如预期，`x` 和 `y` 的计算结果具有相同的算术值。请注意，Python 使用 `==` 来测试相等性，而 SAS 使用 `=`。

代码清单 2-5 展示了 Python 对 `x` 和 `y` 的 `is` 身份测试。

```
>>> x = 32.0
>>> y = 32
>>> x is y
False
代码清单 2-5
Python IS 比较
```

`is` 运算符并非测试赋给 `x` 和 `y` 的值是否等价（我们已在代码清单 2-4 中证明它们是等价的），而是测试 Python 对象 `x` 和 `y` 是否为同一个对象。换句话说，`x` 和 `y` 是否指向同一个内存位置？代码清单 2-6 有助于进一步说明这一点。

```
>>> x = 32.0
>>> y = x
>>> x is y
True
代码清单 2-6
Python IS 比较 2
```

在前面的示例中，`x` 和 `y` 通过赋值语句 `y = x` 成为同一个对象。

让我们进一步检查 Python 布尔比较运算符的示例，并与 SAS 示例进行对比。如前所述，Python 中的空集返回 `False`。这在代码清单 2-7 中进行了说明。

```
>>> print(bool("))
False
>>> print(bool(' '))
True
>>> print(bool('Arbitrary String'))
True
代码清单 2-7
空集和非空集的布尔测试
```

第一个布尔测试返回 `False`，因为字符串为空或 null。第二个布尔测试的结果返回 `True`。这与 SAS 处理缺失字符变量的方式不同。在 SAS 中，分配给字符变量的零个或多个空格（ASCII 32）被视为缺失值。

第 3 章“pandas 库”将进一步详细讨论缺失值检测和替换。

接下来，让我们检查简单的布尔比较操作。在 Python 中，布尔比较操作可以链接在一起。这在代码清单 2-8 中进行了说明。

```
>>> x = 20
>>> 1 < x < 100
True
代码清单 2-8
布尔链式比较
```

布尔比较是在每对项之间执行的。在代码清单 2-8 中，`1 < x` 计算结果为 `True`，`x < 100` 计算结果为 `True`，因此整个表达式为 `True`。

```
>>> x = 20
>>> 10 < x < 20
False
代码清单 2-9
布尔链式比较 2
```

在代码清单 2-9 中，`10 < x` 计算结果为 `True`，`x < 20` 计算结果为 `False`，因此整个表达式为 `False`。

一种相当常见的布尔表达式类型是测试数字和字符串之间的相等性和不等性。对于 Python，不等性比较使用 `!=` 进行评估，而 SAS 语言使用 `^=`。代码清单 2-10 展示了一个简单的示例。

```
>>> x = 2
>>> y = 3
>>> x != y
True
代码清单 2-10
Python 数值不等性
```

代码清单 2-11 展示了相同的程序。

```
4   data _null_;
5   /* inequality comparison */
6   x = 2;
7   y = 3;

9   if x ^= y then
10       put 'True';
11   else put 'False';
12  run;
OUTPUT:
True
代码清单 2-11
SAS 数值不等性
```

使用 NULL 数据步，变量 `x` 和 `y` 分别被赋值为数值 2 和 3。`IF-THEN/ELSE` 语句与 `PUT` 语句一起使用，以写入 SAS 日志。由于值 2 不等于 3，使用 `^=` 的不等性测试计算结果为 true，并写入 'True'。`ELSE` 条件未执行。

在本章后面，我们将更详细地讨论字符串和字符串格式化。Python 对字符串相等性和不等性的布尔测试遵循与数值相同的模式。代码清单 2-12 使用了布尔比较运算符“==”，与 SAS 的比较运算符“=”形成对比。

```
>>> s1 = 'String'
>>> s2 = 'string'
>>> s1 == s2
False
代码清单 2-12
布尔字符串相等性
```

此布尔比较返回 `False`，因为对象 `s1` 中的第一个字符是“S”，而对象 `s2` 中的第一个字符是“s”。

代码清单 2-13 展示了用 SAS 编写的相同 Python 程序。

```
4   data _null_;

6    /* string equality comparison */
7    s1 = 'String';
8    s2 = 'string';

10   if s1 = s2 then
11      put 'True';
12   else put 'False';
13   run;
OUTPUT:
False
代码清单 2-13
SAS 字符串相等性
```

使用 NULL 数据步，变量 `s1` 和 `s2` 分别被赋值为字符值 'String' 和 'string'。`IF-THEN/ELSE` 语句与 `PUT` 语句一起使用，以写入 SAS 日志。由于字符变量 `s1` 的值 'String' 与字符变量 `s2` 的值 'string' 不匹配，`IF` 语句计算结果为 false。执行 `ELSE` 语句，导致将 'False' 写入 SAS 日志。

### IN/NOT IN

我们可以通过代码清单 2-14 来说明 `in` 和 `not in` 成员运算符。

```
>>> 'on' in 'Python is easy to learn'
True
>>> 'on' not in 'Python is easy to learn'
False
代码清单 2-14
IN 和 NOT IN 比较
```

如果在目标字符串中找到指定的序列，`IN` 计算结果为 `True`。否则计算结果为 `False`。如果在字符串中找到指定的序列，`not in` 计算结果为 `False`。否则计算结果为 `True`。



### 与/或/非

Python 中 `and`、`or` 和 `not` 的布尔运算顺序如表 2-3 所示。Python 对 `and` 和 `or` 运算符的求值规则如下。

表 2-3

Python 布尔运算优先级

| 优先级 | 运算 | 结果 |
| --- | --- | --- |
| 1 | not x | 如果 x 为假，则结果为 True；否则为 False。 |
| 2 | x and y | 如果 x 为假，则返回其值；否则对 *y* 求值并返回结果值 False。 |
| 3 | x or y | 如果 x 为真，则返回其值；否则对 y 求值并返回结果值。 |

运算符 `not` 在其参数为假时返回 `True`；否则返回 `False`。

表达式 `x and y` 首先对 `x` 求值；如果 `x` 为 `False`，则返回其值；否则对 `y` 求值并返回结果值。

表达式 `x or y` 首先对 `x` 求值；如果 `x` 为 `True`，则返回其值；否则对 `y` 求值并返回结果值。

让我们来考察布尔运算优先级是如何工作的。这在清单 2-15 中进行了说明。

```
>>> True and False or True
True
>>> (True or False) or True
True
清单 2-15
布尔与/或优先级
```

布尔 `and` 运算符的优先级高于 `or`。在第一对中，`True and False` 求值为 `False`。因此，第二次求值变为 `False or True`，其结果为 `True`。清单 2-15 中的第二个示例说明了使用括号来进一步明确布尔运算。括号具有最高的优先级顺序。

如果两个谓词都求值为 `True`，则 Python 布尔 `and` 运算符返回 `True`。否则返回 `False`。清单 2-16 测试了在 Python 序列（字符串）中同时查找字符 'r' 和空格的条件的示例。

```
>>> s3 = 'Longer String'
>>> 'r' and " " in s3
True
清单 2-16
Python 布尔与
```

使用 SAS 实现的相同逻辑如清单 2-17 所示。

```
4   data _null_;

6     /* SAS 'and' 运算符 */
7     s3 = 'Longer String';

9     if findc(s3,'r') ^= 0 and findc(s3,' ') ^= 0 then
10           put 'True';
11     else put 'False';
12   run;
输出:
True
清单 2-17
SAS 布尔与运算符
```

`FINDC` 函数从左到右搜索字符变量 `s3` 中的字符 'r'。该函数返回首次找到字符 'r' 的位置，在本例中为位置 6。这使得 `IF` 谓词的前半部分求值为真。`AND` 之后是 `IF` 谓词的后半部分，它使用 `FINDC` 函数搜索一个空格字符（ASCII 32），该字符在位置 7 被找到。此谓词求值为真。由于两个 `IF` 谓词都求值为真，这导致执行 `THEN` 后面的语句，并将 'True' 写入 SAS 日志。

当其中一个谓词求值为 `True` 时，Python 的 `or` 布尔运算符返回 `True`。清单 2-18 说明了布尔 `or` 运算。

```
>>> s4 = 'Skinny'
>>> s5 = 'Hunger'
>>> 'y' in s4 or s5
True
清单 2-18
Python 布尔或
```

使用 SAS 实现的相同逻辑如清单 2-19 所示。

```
4   data _null_;

6   /* 与 'or 运算符的等价比较 */
7     s4 = 'Skinny';
8     s5 = 'hunger';

10   if findc(s4,'y') ^= 0 or findc(s5,'y') ^= 0 then
11      put 'True';
12   else put 'False';
13   run;
输出:
True
清单 2-19
SAS 布尔或
```

`FINDC` 函数从左到右搜索字符变量 `s4` 中的字符 'y'。该函数返回首次找到字符 'y' 的位置，在本例中为位置 6。这使得 `IF` 谓词的前半部分求值为真。由于第一个 `IF` 谓词求值为真，这导致执行 `THEN` 语句后面的语句，并将 'True' 写入 SAS 日志。`ELSE` 语句不会被执行。



## 数值精度

从数学上讲，0.1 乘以 10 等于 1（当然，这是在十进制下）。请参考清单 2-20。

```
>>> x = [.1] * 10
>>> x == 1
False
清单 2-20
布尔等价性
```

那么，这怎么可能呢？让我们从仔细检查程序的第一行开始。`x` 定义了一个 Python 列表。列表是一种包含有序元素集合的数据结构。在本例中，我们的列表包含十个值为 0.1 的浮点数。当 Python 解释器执行程序的第一行时，列表 `x` 被扩展为包含十个元素（浮点数），每个元素的值都是 0.1。这一点在清单 2-21 中得到了说明，我们使用 `print()` 函数来显示该列表。

```
>>> x = [.1] * 10
>>> print(x)
[0.1, 0.1, 0.1, 0.1, 0.1, 0.1, 0.1, 0.1, 0.1, 0.1]
清单 2-21
列表 x 的内容
```

这个中间求和步骤在清单 2-22 中进行了说明。

```
>>> .1 + .1 + .1 + .1 + .1 + .1 + .1 + .1 + .1 + .1
0.9999999999999999
清单 2-22
Python 求和运算
```

顺便提一下，你可以看到另一个说明 Python 简洁性的例子。这里没有需要声明的变量，也没有表达式或赋值操作。

这些结果的原因在于浮点数在计算机硬件中是以二进制分数形式表示的。而事实证明，0.1 无法精确地表示为二进制分数。它是一个无限循环小数。^(¹²)

幸运的是，针对这个难题有直接的解决方法。与 SAS 类似，Python 标准库内置了许多数值函数，例如 `round()`。^(¹³) 内置函数意味着它对 Python 解释器可用，并且不需要导入任何额外的包。

Python 的 `round()` 函数返回一个数字，该数字被四舍五入到小数点后指定的精度。如果*函数调用中省略了小数点后的位数*或该参数为 `None`，则该函数返回最接近其输入值的整数。

清单 2-23 是对清单 2-20 中 Python 程序的重写。

```
>>> nl = '\n'
>>>
>>> total = 0
>>> list = [.1] * 10
>>>
>>> for i in list:
...     total += i
...
>>> print(nl,
...       "布尔表达式: 1 == total 的结果是:       ", 1 == total,
...       nl,
...       "布尔表达式: 1 == round(total) 的结果是:", 1 == round(total),
...       nl,
...       "total 的值是:", total,
...       nl,
...   "total 的类型是:", type(total))
布尔表达式: 1 == total 的结果是:        False
布尔表达式: 1 == round(total) 的结果是: True
total 的值是: 0.9999999999999999
total 的类型是: 
清单 2-23
Python round 函数
```

对象 `total` 是在 `for` 循环中使用的累加器。作为累加一部分的 `+=` 结构等同于 SAS 表达式

```
total = total + i;
```

`print()` 函数包含一个布尔比较操作，类似于清单 2-20 中的操作。如果不使用内置的 `round()` 函数，这个布尔等价性测试将返回 `False`。

`round()` 函数将 `total` 对象四舍五入到最接近的整数。与上面一行相比，这里的布尔相等运算符 `==` 返回 `True`，因为 0.999… 已被四舍五入为整数值 1。

这里提出的数值精度问题并非 Python 独有。SAS 或任何其他使用浮点运算的语言（也就是说几乎所有计算机语言）都存在同样的挑战。清单 2-24 使用相同的逻辑来说明数值精度。

```
4   data _null_;
5   one = 1;
6   total = 0;
7   inc = .1;

9   do i = 1 to 10;
10      total + inc;
11      put inc ', ' @@;
12   end;

14   put;
15   if total = one then put 'True';
16     else put '比较 "one = total" 的结果为 False';

18   if round(total) = one then put '比较 "one = round(total)" 的结果为 True';
19      else put 'False';

21   put 'Total 的值是: ' total 8.3;
22   run;
输出:
0.1 , 0.1 , 0.1 , 0.1 , 0.1 , 0.1 , 0.1 , 0.1 , 0.1 , 0.1 ,
比较 "one = total" 的结果为 False
比较 "one = round(total)" 的结果为 True
Total 的值是:    1.000
清单 2-24
SAS Round 函数
```

这个 SAS 程序使用 `DO/END` 循环将值累加到 `total` 变量中。`inc` 变量被设置为数值 0.1，它代表了 Python 列表中的各个元素。第 15 行的第一个 `IF` 语句将累加到变量 `total` 中的值与数值变量 `one`（其整数值为 1）进行比较。与 Python 示例类似，这个 `IF` 谓词的前半部分 (.999… = 1) 计算结果为假，因此执行了 `IF` 谓词的后半部分，表明比较结果为假。

第 18 行的 `IF` 语句使用 `ROUND` 函数将变量 `total` 的值 (.999…) 四舍五入到最接近的整数值 (1)。现在这个 `IF` 谓词计算结果为真，并将结果写入日志。第 19 行未执行。

程序的最后一行使用 SAS 提供的 `8.3` 格式写入变量 `total` 的值，该格式显示值为 1.000。变量 `total` 的内部表示仍然是 .9999999999。



## 字符串

在 Python 中，字符串被视作 Unicode 字符的有序序列。字符串是不可变的，这意味着它们无法在原处更新。任何应用于字符串的方法，例如用于修改字符串的 `replace()` 或 `split()`，都会返回修改后字符串的一个副本。字符串用单引号（'）或双引号（"）括起来。

如果字符串需要将引号作为字符串字面量的一部分包含在内，则使用反斜杠（\）作为转义字符。或者，像 SAS 一样，可以混合使用单引号（'）和双引号（"），前提是它们成对出现。

让我们从一些简单的 Python 及其 SAS 对应示例开始。清单 2-25 展示了一个“Hello World”示例。

```
>>> s5 = 'Hello'
>>> s6 = "World"
>>>
>>> print(s5,s6)
Hello World
>>> print(s5 + s6)
HelloWorld
>>> print('Type() for s5 is:', type(s5))
Type() for s5 is: 
清单 2-25
Python 字符串赋值与拼接
```

Python 使用加号（+）进行字符串拼接操作。SAS 提供了一套丰富的字符串拼接函数集，以便对输出外观进行更精细的控制。

清单 2-26 使用 `CAT` 函数来拼接字符变量 `s5` 和 `s6`。

```
4  data _null_;
5     s5 = 'Hello';
6     s6 = 'World';

8  concat1 = cat(s5, s6);
9  concat2 = cat(s5, ' ', s6);

11  put s5= s6= /
12  concat1= /
13  concat2=;
14  run;
s5=Hello s6=World
concat1=HelloWorld
concat2=Hello World
清单 2-26
SAS 字符赋值与拼接
```

与 SAS 类似，Python 也有一套丰富的字符串操作方法。清单 2-27 展示了 Python 的 `upper()` 方法。

```
>>> print(s5 + " " + s6.upper())
Hello WORLD
清单 2-27
Python upper() 方法
```

清单 2-28 中的 SAS 程序展示了相同的程序逻辑。

```
4   data _null_;
5      s5 = 'Hello';
6      s6 = 'World';

8      upcase = cat(s5, ' ', upcase(s6));

10   put upcase;
11   run;
OUTPUT:
Hello WORLD
清单 2-28
SAS UPCASE 函数
```

清单 2-29 展示了创建保留空格的字符串的能力。

```
>>> s7 = "'Beautiful is better than ugly.
... Explicit is better than implicit.
... Simple is better than complex.
... Complex is better than complicated.
... Flat is better than nested.
... Sparse is better than dense.
... Readability counts, and so on..."'
>>> print(s7)
Beautiful is better than ugly.
Explicit is better than implicit.
Simple is better than complex.
Complex is better than complicated.
Flat is better than nested.
Sparse is better than dense.
Readability counts, and so on...
清单 2-29
Python 多行字符串
```

注意，定义多行字符串需要三个连续的单引号（'）。文档字符串（Docstring）会保留字符串字面量中的空格和换行符。

继续使用清单 2-29 中的 Python 程序，清单 2-30 展示了如何使用 `count()` 方法来统计目标字符串中某个片段（本例中为 'c'）的出现次数。

```
>>> print('Occurrences of the letter "c":', s7.count('c'))
Occurrences of the letter "c": 6
清单 2-30
Python count 方法
```

前面示例中演示的 `count()` 方法是 Python 用于执行复杂字符串处理任务的众多方法之一。你可以将这些方法视为类似于 SAS 函数。在 Python 中，方法与特定对象相关联并作用于该对象。在前面的示例中，`s7` 是一个用于保存文档字符串值的字符串对象。在本书的其余部分，当提及被赋值的代码元素时，我们将使用 Python 术语“对象”而非“变量”。

内置字符串对象可用的方法可以在 Python 标准库 3.7 文档中找到，网址为 [`https://docs.python.org/3/library/stdtypes.html#string-methods`](https://docs.python.org/3/library/stdtypes.html%2523string-methods) 。



### 字符串切片

Python 对许多具有相似行为的不同对象使用索引方法，具体行为取决于对象类型。对于字符序列（字符串），Python 会自动创建一个索引，序列中第一个字符的起始位置为零（0），并递增到字符串的结束位置（长度 –1）。可以将该索引视为一维数组。

Python 字符串切片的一般形式为：

```
string[start : stop : step]
```

Python 字符串切片是一种高级的解析形式。通过使用冒号分隔的偏移量对字符串进行索引，Python 会返回一个由这些偏移量标识的新对象。`start` 标识字符串的下界位置（包含该位置）；`stop` 标识字符串的上界位置（不包含该位置）；Python 允许使用负索引值从右向左计数；`step` 表示每隔 n 个元素取一个，默认值为一（1）。看几个例子有助于理解。

有时，你可能会发现引用字符串末尾的字符更容易。Python 提供了一个“从尾到头”的索引器，字符串最后一个字符的起始位置为 –1，并递减到起始位置。

表 2-4 说明了这一概念。

表 2-4

Python 序列索引

| 字符 | H | e | l | l | o | W | o | r | l | d |
| 索引值 | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 |
| 从右到左的索引值 | –11 | –10 | –9 | –8 | –7 | –6 | –5 | –4 | –3 | –2 | –1 |

许多 SAS 字符处理函数都有修饰符，可以启用从右向左扫描，而不是默认的从左向右扫描行为。

清单 2-31 演示了如何查找序列中的第一个字符（索引 0 位置）。

```
>>> s = 'Hello World'
>>> s[0]
'H'
清单 2-31
Python 字符串切片，示例 1
```

在此示例中，切片操作不包含冒号，因此默认“起始”位置为索引值 0，返回字符串的第一个字母。

清单 2-32 是使用 `SUBSTR` 函数从变量“s”中提取第一个字母的类比示例。

```
4   data _null_;
5      s = 'Hello World';
6      extract = substr(s, 1, 1);

8    put extract;
9    run;
输出:
H
清单 2-32
SAS SUBSTR 函数
```

与 Python 的索引起始位置为 0 不同，SAS 使用的索引起始位置为 1。SAS 的 `SUBSTR` 函数扫描字符变量 `s`（第一个参数），从位置 1（第二个参数）开始，并提取 1 个字符位置（第三个参数）。

再考虑另一个示例，清单 2-33，其中没有 `start` 位置，因此默认为 0。冒号（:）后面的 `stop` 位置会一直取到索引位置 5，但不包含该位置。

```
>>> s = 'Hello World'
>>> s[:5]
'Hello'
清单 2-33
Python 字符串切片，示例 2
```

换句话说，在此示例中，索引位置 5 映射到分隔两个单词的空格（空白），因此不会被返回。

清单 2-34 说明了当索引 `start` 值大于被切片序列长度时会发生什么。

```
>>> s = 'Hello World'
>>> print(len(s))

>>> empty = s[12:]
>>> print(empty)
>>>
>>> bool(empty)
False
清单 2-34
Python 字符串切片，示例 3
```

当索引 `start` 值大于被切片序列的长度时，Python 不会引发错误，而是返回一个空（null）字符串。回顾前面关于布尔比较的讨论，空对象的计算结果为 `False`。

现在考虑清单 2-35，它说明了字符串切片的 `stop` 值大于实际字符串长度的情况。

```
>>> s = 'Hello World'
>>> s[:12]
'Hello World'
清单 2-35
Python 字符串切片，示例 4
```

当索引 `stop` 值大于被切片序列的长度时，将返回整个序列。

清单 2-36 指定了包含在内的 `start` 索引位置 3，以及不包含在内的 `stop` 索引位置 –1（表示序列中的最后一个字符）。

```
>>> s = 'Hello World'
>>> s[3:-1]
'lo Worl'
清单 2-36
Python 字符串切片，示例 5
```

由于 `stop` 索引位置不包含在内，因此序列中的最后一个字符不会被包含。

如果我们想包含此序列中的最后一个字母，那么应将 `stop` 索引值留空。清单 2-37 说明了如何返回从起始位置 3 开始到被切片序列末尾的序列。

```
>>> s = 'Hello World'
>>> s[3:]
'lo World'
清单 2-37
Python 字符串切片，示例 6
```

清单 2-38 说明了如何从右向左扫描序列。

```
>>> s = 'Hello World'
>>> s[-11]
'H'
>>> s[-12]
IndexError: string index out of range
清单 2-38
Python 字符串切片，示例 7
```

在第一个切片操作中，由于只有一个索引值，因此它默认为 `start` 值。使用负值时，切片操作从序列的末尾开始，从右向左进行，索引值每次递减 1（假设 `step` 值保持默认值 1）。

在第二个切片操作中，负的 `start` 值大于要切片的序列长度，超出了范围，因此会引发 `IndexError`。

清单 2-39 说明了如何使用反斜杠（\）转义单引号（'），使其成为返回序列的一部分。

```
>>> q = 'Python\'s capabilities'
>>> print(q)
Python's capabilities
>>> q1 = "Python's features"
>>> print(q1)
Python's features
清单 2-39
Python 字符串引用

### 格式化

在数据分析的日常工作中，很大一部分精力都花在了报告和分析中的数字和字符串格式化上。我们经常需要对程序输出中使用的值进行格式化，以获得更美观的呈现效果。这通常包括对齐文本和数字、添加货币单位符号以及将数字映射为字符串。在本节中，我们将介绍 Python 字符串格式化的基础知识。在本书的其余部分，我们还会遇到更多示例。

在前面的示例中，我们看到了基本字符串操作方法的演示。Python 也提供了字符串格式化方法调用和方法。



#### 格式化字符串

格式化 Python 字符串涉及定义一个包含一个或多个格式代码的字符串常量。格式代码是用花括号（`{ }`）括起来的待替换字段。不在替换字段内的任何内容都被视为字面文本，输出时保持不变。要替换到替换字段中的格式参数可以使用关键字参数（例如 `{gender}`）或位置参数（例如 `{0}`、`{1}`）。

清单 2-40 展示了一个使用位置参数调用 `format()` 方法的简单示例。

```
>>> 'The subject\'s gender is {0}'.format("Female")
"The subject's gender is Female"
清单 2-40
使用位置参数的格式方法
```

来自 `format()` 方法的参数 “Female” 被替换到由字符串常量字面文本中包含的 `{0}` 所指定的替换字段中。同时请注意使用反斜杠（\）来转义单引号，以表示字符串字面量 ‘subject’ 中的所有格撇号。

由冒号（:）分隔的格式说明符用于进一步增强和控制输出外观。这在清单 2-41 中进行了说明。

```
>>> 'The subject\'s gender is {0:>10}'.format("Female")
"The subject's gender is     Female"
清单 2-41
格式方法说明符
```

在清单 2-41 中，替换字段中的格式说明符使用了对齐选项 `{0:>10}`，强制替换字段右对齐，宽度为十个字符。默认情况下，字段宽度与用于填充它的字符串大小相同。在后续示例中，我们使用相同的模式作为格式说明符来控制字段宽度和数字的外观。

清单 2-42 展示了多个位置参数。此外，这些位置参数可以按任意顺序调用。

```
>>> scale = 'Ratings are: {0} {1} or {2}'
>>> scale.format('1\. Agree', '2\. Neutral', '3\. Disagree')
'Ratings are: 1\. Agree 2\. Neutral or 3\. Disagree'
>>>
>>> scale = 'Ratings are: {2} {0} {1}'
>>> scale.format('1\. Agree', '2\. Neutral', '3\. Disagree')
'Ratings are: 3\. Disagree 1\. Agree 2\. Neutral'
清单 2-42
使用位置参数的格式方法
```

以下语法调用字符串的 `format()` 方法来创建三个位置参数：

```
scale.format('1\. Agree', '2\. Neutral', '3\. Disagree')
```

`format()` 方法也接受 `keyword=value` 形式的参数，如清单 2-43 所示。

```
>>> location = 'Subject is in {city}, {state} {zip}'
>>> location.format(city='Denver', state="CO", zip="80218")
'Subject is in Denver, CO 80218'
清单 2-43
使用关键字参数的格式方法
```

清单 2-44 展示了如何将位置参数和关键字参数组合使用。

```
>>> location = 'Subject is in {city}, {state}, {0}'
>>> location.format(80218, city="Denver", state="CO")
'Subject is in Denver, CO, 80218'
清单 2-44
组合使用格式方法的关键字和位置参数
```

请注意，当组合使用位置参数和关键字参数时，关键字参数列在前面，后面跟着位置参数。

从 Python 3.6 开始，引入了格式化字符串字面量（即 f-strings）作为一种改进的格式化方法。f-strings 以 `f` 开头，并用花括号包含替换表达式。f-strings 在运行时求值，允许在字符串内使用任何有效的表达式。请参考清单 2-45。

***清单 2-45*** f-string 格式化

```
>>> radius = 4
>>> pi     = 3.14159
>>>
>>> print("Area of a circle with radius:", radius,
...       '\n',
...   f"is: {pi * radius **2}")
Area of a circle with radius: 4
is: 50.26544
```

在此示例中，计算圆面积的公式被包含在一组花括号（`{ }`）内。在执行时，计算结果会被计算出来，并作为调用 `print()` 函数的结果打印出来。


好的，作为一名高级文档工程师和翻译员，我将遵循您提供的注意事项和示例，将给定的英文文本翻译成中文。


#### 格式化整数

对整数应用格式的模式与对字符串类似。主要区别在于替换字段处理的是数值的格式化。如前所述，某些格式规范具有独立于要格式化数据类型的值。例如，字段填充是所有数据类型共有的，而逗号分隔符（用于表示千位）仅应用于整数和浮点数。

请参考清单 2-46。

```
>>> int = 123456789
>>> nl  = '\n'
>>> print(nl,
...       'int unformatted:', int,
...       nl,
...       'int formatted:' , "{:,d}".format(int))
int unformatted: 123456789
int formatted: 123,456,789
Listing 2-46
Decimal Right Aligned
```

在此示例中，我们为 `format()` 方法使用了一个位置参数，以及格式规范 `{`:`>20}` 来表示我们希望十进制值右对齐，字段宽度为 20。

清单 2-47 演示了如何组合多个格式规范以达到所需的外观。

```
>>> print("{:>10,d}\n".format(123456789),
... "{:>10,d}".format(1089))
123,456,789
1,089
Listing 2-47
Combining Format Specifications
```

在此示例中，格式规范 `{:>10,d}` 表示字段右对齐，宽度为 10。规范中的 `,d` 部分表示数字使用逗号作为千位分隔符。此示例使用单个 `print()` 函数，需要在第一个数字后添加换行符 `\n` 指示符，以便看到对齐效果。

整数可以显示为其对应的八进制、十六进制和二进制表示形式。此功能在清单 2-48 中进行了说明。

```
>>> int = 99
>>> nl = '\n'
>>>
>>> print (nl,
...        'decimal:    ', int,
...        nl,
...        'hexidecimal:', "{0:x}".format(int),
...        nl,
...        'octal:      ', "{0:o}".format(int),
...        nl,
...        'binary:     ', "{0:b}".format(int))
decimal:     99
hexidecimal: 63
octal:       143
binary:      1100011
Listing 2-48
Python Displaying Different Base Values
```

对应的 SAS 程序如清单 2-49 所示。

```
4   data _null_;
5     input int 8.;
6     int_left = left(put(int, 8.));
7     put 'int:      ' int_left /
8         'hex:      ' int hex2\. /
9         'octal:    ' int  octal. /
10        'binary:   ' int binary8\. /
11        'Original: ' _infile_;
12  list;
13  datalines;
OUTPUT:
int:      99
hex:      63
octal:    143
binary:   01100011
Original: 99
RULE:      ----+----1----+----2----+----3----+----4----+----5
14         99
244  ;;;;
245  run;
Listing 2-49
SAS Displaying Different Base Values
```

此示例读取输入中的数值 99，并使用 `PUT` 语句，通过 `8.`、`hex2.`、`octal.` 和 `binary8.` 格式将此值写入日志。

对于 Python 和 SAS，默认情况下，显示整数值时不带前导零或加号 (+) 来表示正整数。清单 2-50 说明了如何更改这些默认行为。

```
>>> 'Integer 99 displayed as {:04d}'.format(99)
'Integer 99 displayed as 0099'
Listing 2-50
Python Format for Leading 0’s
```

格式说明符 `:04d` 表示要在宽度为 4 的字段中添加前导零 (0)。对应的 SAS 程序如清单 2-51 所示。

```
4  data _null_;
5    input int 8.;
6    /* display_int is a character variable */
7    display_int = put(int, z4.);
8    put 'int:      ' display_int/
9        'Original: ' _infile_;
10  list;
11  datalines;
int:      0099
Original: 99
RULE:      ----+----1----+----2----+----3----+----4----+----5
12         99
13   ;;;;
14   run;
Listing 2-51
SAS Format for Leading 0’s
```

此示例使用了第 7 行所示的 SAS 提供的 z4. 格式。

为了在 Python 中显示整数的加号 (+)，请参考清单 2-52。

```
>>> '{:+3d}'.format(99)
'+99'
Listing 2-52
Python Leading Plus Sign
```

格式规范 `{:+3d}` 表示使用宽度为 3 的字段添加前导加号 (+)。

清单 2-53 中相应的 SAS 程序演示了如何创建和调用用户定义的 plussign. 格式。

```
4  proc format;
5     picture plussign
6             0 - 99 = '  00' (prefix='+');
NOTE: Format PLUSSIGN has been output.

8  data _null_;
9     input int 8.;

11  put 'int:     ' int plussign. /
12      'Original: ' _infile_;
13  list;
14  datalines;
int:      +99
Original: 99
RULE:      ----+----1----+----2----+----3----+----4----+----5
15         99
16  ;;;;
17  run;
Listing 2-53
SAS Leading Plus Sign
```

`PROC FORMAT` 用于创建一个 `PICTURE` 格式，并在第 11 行被调用。

#### 格式化浮点数

请参考清单 2-54。此示例演示了浮点数的格式规范，使用 `{0:.1f}` 显示小数点后一位，或使用 `{0:.4f}` 显示小数点后四位。无论使用小数点后一位还是四位来显示该值，该值的内部表示形式都保持不变。

```
>>> "precision: {0:.1f} or {0:.4f}".format(3.14159265)
'precision: 3.1 or 3.1416'
Listing 2-54
Python Decimal Places
```

清单 2-55 演示了百分比的格式规范。对于 Python 和 SAS，百分比格式都会将结果数字乘以 100，并附加一个百分号 (%)。

```
>>> "6.33 as a Percentage of 150: {0:.2%}".format(6.33/150)
'6.33 as a Percentage of 150: 4.22%'
Listing 2-55
Python Percent Format
```

清单 2-56 中对应的 SAS 程序使用了 SAS 提供的 percent8.2 格式，表示显示小数点后两位，后跟百分号 (%)。

```
4  data _null_;
5     pct = 6.33 / 150;

7  put '6.33 as a percentage of 150: ' pct percent8.2;
8  run;
OUTPUT:
6.33 as a percentage of 150:   4.22%
Listing 2-56
SAS Percent Format
```



#### 日期时间格式化

严格来说，日期时间并非 Python 的内置类型，而是指 `datetime` 模块及其对应的对象，这些对象提供了用于操作日期和日期时间值的类。以下示例演示了如何使用 `strftime(format)` 来处理日期、日期时间和时间。Python 的 `date`、`datetime` 和 `time` 对象都支持 `strftime(format)` 方法，该方法用于从日期和时间对象中派生出表示日期或时间的字符串。然后，通过指令对该字符串进行处理，以在显示输出时产生所需的外观。换句话说，`strftime(format)` 方法是从 `date`、`datetime` 和 `time` 对象构建字符串，而不是直接操作这些对象。

我们将在第 7 章“日期和时间”中更详细地讨论日期和时间的算术运算。现在，请先查看代码清单 2-57。

```
>>> from datetime import datetime, date, time
>>> now = datetime.now()
>>> print(now)
2018-08-01 12:19:47.326261
>>> print(type(now))

Listing 2-57
Python Import Datetime
```

到目前为止，我们看到的所有 Python 示例都是使用内置解释器执行的。我们不需要依赖额外的 Python 模块或程序。为了加载其他 Python 程序或模块，我们使用 `import` 语句。在这里，示例的第一行从 Python 模块 `datetime` 中导入了 `datetime`、`date` 和 `time` 对象。

在我们的示例中，我们还在第 2 行创建了 `now` 对象。在我们的程序中，与 `now` 对象关联的值就像时间的一个快照（假设我们没有再次执行第 2 行）。

对 `now` 对象调用 `print()` 方法会显示该程序执行时的当前日期和时间。

请查看代码清单 2-58。这里我们介绍了用于日期和时间格式化的格式化指令。

```
>>> from datetime import datetime, date, time
>>>
>>> nl = '\n'
>>> now = datetime.now()
>>>
>>> print('now: ' , now,
...       nl      ,
...       'Year:' , now.strftime("%Y"),
...       nl      ,
...       'Month:' , now.strftime("%B"),
...       nl       ,
...       'Day:  ' , now.strftime("%d"),
...       nl, nl   ,
...       'concat1:'    , now.strftime("%A, %B %d, %Y A.D."),
...       nl,
...       'datetime:'   , now.strftime("%c"))
now:   2019-02-19 17:14:17.752075
Year:  2019
Month: February
Day:   19
concat1: Tuesday, February 19, 2019 A.D.
datetime: Tue Feb 19 17:14:17 2019
Listing 2-58
STRFTIME(format)
```

`strftime(format)` 指令用于控制与代码清单 2-57 中创建的 `now` 对象关联值的外观。`now` 对象保存了从 `datetime.now()` 函数返回的日期时间。这些格式化指令能够解析、格式化并控制输出的外观。

另外，请注意本例中使用的 `nl` 对象被赋值为 `'\n'`。这是 `print()` 函数的一个换行指示符，使其能够换行，从而允许单次调用 `print()` 函数打印多行物理输出。

例如，格式化指令 `%Y` 返回世纪和年份，例如 2018。表 2-5 列出了上述示例中使用的格式化指令及其对应的行号位置。^(¹⁴)

表 2-5

代码清单 2-58 中使用的格式化指令

| 指令 | 含义 |
| --- | --- |
| %A | 星期几 |
| %B | 月份 |
| %d | 月份中的第几天 |
| %Y | 世纪和年份 |
| %c | 日期和时间 |

代码清单 2-59 是与 Python 示例对应的程序。

```
4         data _null_;

6         * Get Year;
7         date = today();
8         year_pt = year(date);

10        * Get Month;
11        month_nm = put(date, monname.);
12        month_pt2 = put(date, monname3.);

14        * Get Day;
15        day_pt = put(day(date), z2.);
16        date2 = day(date);
17        dow1 = put(date, downame.);
18        dow2 = put(date, downame3.);

20        * Get time;
21        now = time();
22        tm = put(now, time8.);

24        * whitespace, comma, suffix;
25        ws = ' ';
26        comma = ',';
27        ad = 'A.D.';

29        put 'Default output: ' date ' for time ' now;
30        put 'Year: ' year_pt;
31        put 'Month: ' month_nm;
32        put 'Day: ' day_pt ;

34        concat1 = cat(dow1, comma, month_nm, ws, day_pt, comma, ws, year_pt, ws, ad);
35        concat2 = cat(dow2, ws, month_pt2, ws, date2, ws, tm, ws, year_pt);

37        put 'concat1: ' concat1;
38        put 'current datetime: ' concat2;
39        run;
OUTPUT:
Default output: 20736  for time 71660.228
Year: 2016
Month: October    Day: 09
concat1: Sunday,  October 09, 2016 A.D.
current datetime: Sun Oct 9 19:54:20 2016
Listing 2-59
SAS Datetime Example
```

SAS 变量 `date` 的输出 20736 显然不是实际日期，而是表示自 1960 年 1 月 1 日（SAS 使用的纪元起点）以来的天数。同样，SAS 变量 `now` 的输出 71660.228 是自纪元起点以来的秒数。

## 总结

在本章中，我们介绍了 Python 的类型和基本格式化。我们了解了 Python 和 SAS 的变量赋值如何无需声明即可进行，并且类型无需声明，因为它们会被推断。我们还介绍了 Python 的字符串切片和格式化。在本书的其余部分，我们将基于这些概念进行构建。

到目前为止，我们已经讨论了 Python 标准库中与数据分析相关的各种特性。第 3 章“pandas 库”描述了 pandas 数据结构。pandas 库是一种“更高级”的功能，它使 Python 成为执行实际数据分析任务的出色语言。

脚注 1   2   3   4



# 3. pandas 库

本章将介绍一个名为 pandas 的新库，它提供了 DataFrame 数据结构。pandas 库源于 Python 的 NumPy 包中用于数学和科学计算应用的数组使用。pandas 库为数据分析开辟了一个全新的可能性世界。pandas 库的主要结构是 Series 和 DataFrame，它们提供了一种将不同类型的数据（字符串、整数和浮点数）组织到单一数据结构中的方式，并且能够轻松地将方法或函数应用于全部或部分数据。

pandas 库的一些关键特性包括：

*   提供两种类似数组的数据结构：Series 和 DataFrame
*   轻松检测和处理缺失数据
*   简便的切片和子集操作
*   多个 DataFrame 的合并与连接
*   自动为行和列提供索引对象，支持多层/层次化索引
*   支持时间序列分析中自定义日期频率的日期范围功能
*   输入/输出加载器，接受多种表格数据源
*   广泛的内置分析方法
*   用于滚动平均值、滚动标准差等的移动窗口统计

在许多方面，pandas DataFrame 与 SAS 数据集非常相似，行为也类似。参见表 3-1。

表 3-1

pandas 与 SAS 术语对照

| pandas | SAS |
| --- | --- |
| DataFrame | 数据集 |
| 行 | 观测 |
| 列 | 变量 |
| Groupby | 分组 |
| NaN | . (句点) |
| 切片 | 子集 |

在本书的其余部分，pandas 对于理解数据分析背景下的 Python 至关重要。pandas 并非 Python 标准库的内置部分，必须像清单 3-1 所示那样导入。为了介绍 pandas，我们导入了 `numpy` 和 `pandas` 库。我们还导入了 `numpy.random.randn` 随机数生成器，以便从“标准正态”分布中抽取样本。^(¹⁵)

```
>>> import numpy as np
>>> import pandas as pd
>>> from numpy.random import randn
清单 3-1
导入库
```

前两个 `import` 语句后面跟着关键字 `as`，再后面是一个标识符，作为调用与该库相关的方法和函数的简写。第三个 `import` 语句从 `numpy.random` 库中加载了 `randn` 随机数生成器。`numpy.random` 库提供了大量用于创建分布和排列的生成器。在第 3 行，`from` 语句仅导入了 `randn` 生成器功能。稍后，如果我们需要使用二项分布抽取样本，则使用的导入语句是：

```
from numpy.random import binomial
```

我们首先研究 Series 数据结构，然后详细研究 DataFrame。Series 是一个一维数组容器，用于存储一组数值或字符串（但不能同时包含两者）。在 Series 中，数值必须是相同的数据类型。DataFrame 是 Series 的容器。DataFrame 可以包含不同数据类型的字符串和数值。

## 列类型

在详细研究 Series 和 DataFrame 之前，先概述一下列类型会很有帮助。之前在第二章“Python 类型与格式化”中，我们讨论了 Python 类型。pandas 库构建在 Python 的 NumPy 库之上，并继承了 NumPy 的许多类型。表 3-2 列出了本书中遇到的列类型。

表 3-2

常见的 pandas 类型

| pandas 数据类型 | Python 数据类型 | 用途 |
| --- | --- | --- |
| Object | Str | 文本序列 |
| int64 | Int | 整数值 |
| float64 | Float | 浮点数值 |
| bool | Boolean | 真/假 |
| datetime64 | 不适用 | 日期和时间值 |
| timedelta | 不适用 | 两个日期时间之间的差值 |
| category | 不适用 | 对应统计分类变量，例如性别 |

通常，我们不需要关心类型。偶尔，程序会因类型不匹配的非法操作而引发错误。一个例子是对来自两个不同列的数值求和，而您却不知道这两列的类型都是“object”。结果不是数值求和，而是拼接后的值，因为加号 (+) 符号用于字符串拼接。这显然不是您期望的结果。在本书后面，我们会遇到用于转换类型的 DataFrame `astype()` 方法。

在以下示例中，我们会遇到 `object`、`int64` 和 `float64` 类型。在第七章“日期与时间”中，我们将讨论 `datetime64` 和 `timedelta` 类型。pandas 的 `object` 类型类似于用于操作字符串值的 SAS 字符变量。`int64` 和 `float64` 分别是 pandas 中用于整数和浮点数的类型。这两种类型都类似于 SAS 数值类型。



## 序列

在 SAS 语境下，序列（Series）可被视为带有标签的一维数组。序列包含一个默认索引，用作定位元素值的键。让我们先构建一个包含十个随机生成数值元素的序列。清单 3-2 通过调用 `numpy.random` 函数 `randn()` 演示了序列的构建。`randn()` 函数从“标准正态”分布中抽取样本。为了使序列结果可复现，随机数生成器使用初始值 54321 进行种子设定。

在此示例中，`s1` 是序列名称，包含十个类型为 float64 的数值元素。请注意第二行的赋值语句。`pd.Series` 的调用使用了 `pd` 作为标识符，该标识符是在清单 3-1 的 `import` 语句中 `as` 关键字后指定的。

`print()` 方法与 `head()` 函数结合使用，参数为 `5`，用于显示序列中的前五个元素。序列从位置 0 开始自动索引。该索引位置显示在元素值的左侧。

```
>>> np.random.seed(54321)
>>> s1 = pd.Series(randn(10))
>>> print(s1.head(5))
0    0.223979
1    0.744591
2   -0.334269
3    1.389172
4   -2.296095
dtype: float64
清单 3-2
创建随机值序列
```

将清单 3-2 中创建的序列与清单 3-3 进行对比。

```
4 data _null_;
5    call streaminit(54321);

7  array s2 {10};
8     do i = 1 to 10;
9       s2{i} = rand("Normal");
10      if i <= 5 then put s2{i};
11    end;
12 run;
OUTPUT:
-1.364866914
1.9696792198
0.5123294653
-0.597981097
-0.895650739
清单 3-3
SAS 随机值数组
```

与大多数其他编程语言不同，SAS 语言中的数组并非数据结构。相反，SAS 中的数组用于方便地遍历分配给数组元素的相似变量或值的组。虽然我们的类比并不完美，但它对于对比这两种语言仍然有用。

在清单 3-3 中，我们使用带有 `DO/END` 循环的 `_NULL_` 数据步，从 `normal` 随机数生成器生成十个随机值。与前面的 Python 示例类似，`call STREAMINIT` 函数用于提供种子值，以实现可复现的随机数流。

第 7 行

```
array s2 {10};
```

定义了一个名为 s2 的一维数组，包含十个元素。

第 9 行

```
s2{i} = rand("Normal");
```

遍历数组，其中 `i` 是循环索引变量，调用 SAS 的 `rand("Normal")` 函数，并将生成的值加载到十个数组元素中。

清单 3-4 演示了创建序列并带有用户定义索引的过程。序列中的元素可以通过索引值返回，如下所示。

使用 Python 列表（`[ ]`）结构作为容器，将索引值分配给序列。Python 列表是一种可变结构，用于保存一组项目。在此示例中，语法

```
index=['a', 'b', 'c', 'd', 'e', 'f', 'g', 'h', 'i', 'j']
```

创建了一个名为 `index` 的 Python 列表来保存这些值。

```
>>> np.random.seed(54321)
>>> s2 = pd.Series(randn(10), index=['a', 'b', 'c', 'd', 'e', 'f', 'g', 'h', 'i', 'j'])
>>> print(s2.head(5))
a    0.223979
b    0.744591
c   -0.334269
d    1.389172
e   -2.296095
dtype: float64
清单 3-4
序列索引标签
```

序列元素可以通过其默认索引位置或用户定义的索引值返回，如清单 3-5 所示。在此示例中，返回序列的第一个元素。

```
>>> print(s2[0])
0.22397889127879958
>>> print(s2['a'])
0.22397889127879958
清单 3-5
返回序列元素
```

相比之下，SAS 中的数组必须使用非零索引起始位置来检索元素。清单 3-6 使用 SAS 展示了相同的逻辑。

```
4 data _null_;
5   call streaminit(54321);

7 array s2 {10} ;
8    do i = 1 to 10;
9      s2{i} = rand("Normal");
10     if i = 1 then put s2{i};
11   end;
12 run;
OUTPUT:
-1.364866914
清单 3-6
SAS 数组索引检索
```

`DO/END` 块根据 `IF` 语句执行一次，并将数组元素值写入 SAS 日志。

从序列中检索值遵循第 2 章“Python 类型与格式化”中介绍的字符串切片模式。清单 3-7 演示了这种语法。

```
>>> print(s2[:3])
a    0.223979
b    0.744591
c   -0.334269
dtype: float64
>>> print(s2[:'c'])
a    0.223979
b    0.744591
c   -0.334269
dtype: float64
清单 3-7
序列返回前三个元素
```

冒号（:）分隔符左侧的值是序列索引位置的起始位置，右侧的值标识元素位置的停止位置。起始位置为空值则默认为第一个元素（位置 0），停止位置为空值则默认为最后一个元素（序列长度 – 1）。

清单 3-8 是逻辑相似的 SAS 程序。它在 `DO/END` 块内使用 `IF` 语句返回前三个数组元素，并将其值打印到 SAS 日志。

```
4 data _null_;
5   call streaminit(54321);

7 array s2 {10} ;
8    do i = 1 to 10;
9      s2{i} = rand("Uniform");
10     if i <= 3 then put s2{i};
11    end;
12 run;
OUTPUT:
0.4322317771
0.5977982974
0.7785986471
清单 3-8
数组返回前三个元素
```

pandas 允许将数学运算与布尔比较相结合，作为从序列返回元素的条件。这在清单 3-9 中进行了说明。

```
>>> s2[s2 < s2.mean()]
2   -0.334269
4   -2.296095
7   -0.082760
8   -0.651688
9   -0.016022
dtype: float64
清单 3-9
序列数学运算
```

在前面的示例中，布尔运算符 `<` 用于返回序列中值小于所有序列元素算术平均值的任何元素。

## 数据框

你可以将 pandas 数据框视为一系列序列的集合，形成一个带有标签的类关系型结构。创建数据框有多种不同的构造方法。数据框有多种不同的读取器，可以从广泛的输入源加载值，包括 .csv 文件、DBMS 表、网页抓取、REST API 和 SAS 数据集（.sas7bdat 文件）等。这些数据框读取器类似于 SAS/Access 产品线。

以下是对数据框读取器 `read_csv()` 方法的基本介绍。第 6 章“pandas 读取器与写入器”将更详细地介绍此主题。此示例使用了 2015 年 1 月 1 日至 2015 年 12 月 31 日期间公开可用的英国事故报告数据，该数据可从以下网址获取：

[`https://data.gov.uk/dataset/cb7ae6f0-4be6-4935-9277-47e5ce24a11f/road-safety-data`](https://data.gov.uk/dataset/cb7ae6f0-4be6-4935-9277-47e5ce24a11f/road-safety-data)

清单 3-10 演示了其语法。



### 注意

自本文撰写以来，该网站提供的数据已发生变化，后续示例将使用此数据的副本，该副本位于：

[`https://raw.githubusercontent.com/RandyBetancourt/PythonForSASUsers/master/data/uk_accidents.csv`](https://raw.githubusercontent.com/RandyBetancourt/PythonForSASUsers/master/data/uk_accidents.csv)

```
>>> import pandas as pd
>>> file_loc = "C:\\Data\\uk_accidents.csv"
>>> df = pd.read_csv(file_loc)
Listing 3-10
DataFrame read_csv Method, Example 1
```

此示例中的第 2 行定义了 `the file_loc object`，用于标识从本地文件系统读取 .csv 文件的路径位置。请注意路径名中的双反斜杠（`\\`），用于规范化 Windows 路径名。如果没有双反斜杠，则会引发语法错误。第 3 行通过调用 `read_csv()` 方法构建了 DataFrame `df`。与 SAS 不同，除非引发错误，否则读取操作是静默的，读取完成后不会返回任何状态信息。

清单 3-11 演示了如何直接读取同一个 .csv 文件，而无需手动下载。

```
>>> df = pd.read_csv("https://raw.githubusercontent.com/RandyBetancourt/PythonForSASUsers/master/data/uk_accidents.csv")
>>> print(df.shape)
(266776, 27)
Listing 3-11
DataFrame read_csv Method, Example 2
```

本章其余示例均依赖于执行清单 3-11。

`print()` 函数显示 DataFrame `shape` 属性的值，以指示 DataFrame 中的行数和列数。

清单 3-12 演示了 Base SAS 软件中 `PROC IMPORT` 的语法，用于读取存储在 GitHub 上的英国事故 .csv 文件。

```
4  filename git_csv temp;
5  proc http
6     url="https://raw.githubusercontent.com/RandyBetancourt/PythonForSASUsers/master/data/uk_accidents.csv"
7     method="GET"
8     out=git_csv;

10 proc import datafile = git_csv
11      dbms=csv
12      out=uk_accidents;
13  run;
NOTE: 266776 records were read from the infile GIT_CSV.
The minimum record length was 65.
The maximum record length was 77.
NOTE: The dataset WORK.UK_ACCIDENTS has 266776 observations and 27 variables.
266776 rows created in WORK.UK_ACCIDENTS from GIT_CSV.
NOTE: WORK.UK_ACCIDENTS dataset was successfully created.
Listing 3-12
SAS PROC IMPORT
```

第 4 行的 `filename` 语句将文件引用 `git_csv` 定义为本地文件系统上的一个临时位置，用于输出 .csv 文件。语法

```
proc import datafile = git_csv
```

读取由 `PROC HTTP` 下载的 .csv 文件。

### DataFrame 验证

pandas 提供了多种方法来启动验证过程。例如，`shape` 属性返回 DataFrame 的行数和列数。这在清单 3-13 中进行了说明。

```
>>> print(df.shape)
(266776, 27)
Listing 3-13
DataFrame Characteristics
```

在此示例中，DataFrame `df` 有 266,777 行和 27 列。

为了了解数据的物理组织方式，请使用 `info()` 方法显示列名、列数、索引结构等信息。

清单 3-14 演示了如何使用 `info()` 方法返回 DataFrame 内容的详细信息。DataFrame 的 `info()` 方法返回的输出类似于 `PROC CONTENTS` 的输出，用于了解 SAS 数据集的物理特征。

```
>>> print(df.info())

RangeIndex: 266776 entries, 0 to 266775
Data columns (total 27 columns):
Accident_Severity               266776 non-null int64
Number_of_Vehicles              266776 non-null int64
Number_of_Casualties            266776 non-null int64
Day_of_Week                     266776 non-null int64
Time                            266752 non-null object
Road_Type                       266776 non-null int64
Speed_limit                     266776 non-null int64
Junction_Detail                 266776 non-null int64
Light_Conditions                266776 non-null int64
Weather_Conditions              266776 non-null int64
Road_Surface_Conditions         266776 non-null int64
Urban_or_Rural_Area             266776 non-null int64
Vehicle_Reference               266776 non-null int64
Vehicle_Type                    266776 non-null int64
Skidding_and_Overturning        266776 non-null int64
Was_Vehicle_Left_Hand_Drive_    266776 non-null int64
Sex_of_Driver                   266776 non-null int64
Age_of_Driver                   266776 non-null int64
Engine_Capacity__CC_            266776 non-null int64
Propulsion_Code                 266776 non-null int64
Age_of_Vehicle                  266776 non-null int64
Casualty_Class                  266776 non-null int64
Sex_of_Casualty                 266776 non-null int64
Age_of_Casualty                 266776 non-null int64
Casualty_Severity               266776 non-null int64
Car_Passenger                   266776 non-null int64
Date                            266776 non-null object
dtypes: int64(25), object(2)
memory usage: 55.0+ MB
None
Listing 3-14
Examining the DataFrame’s Organization
```

输出的第一行标识该 DataFrame 属于对象类 `pandas.core.frame.DataFrame`。

接下来，显示有关 RangeIndex 对象的信息。RangeIndex 对象用作行标签。与 SAS 数据集一样，DataFrame 可以按行、按列或两者的组合进行子集划分。DataFrame 行标签是执行某些基于行的子集操作（类似于 SAS 自动变量 `_N_` 的行为）的标识符。第 5 章“数据管理”将更详细地讨论此主题。

当构建 DataFrame 且未将任何列或列集合定义为索引时，默认情况下，会使用起始位置 0 和结束位置 DataFrame 长度 -1 创建 RangeIndex 对象。或者，可以使用以下语法构建 DataFrame，将一列或列集合指定为索引：

```
df = pd.read_csv('d:\\data\\Customers.csv', index_col = ['Last_Name, First_Name'])
```

此外，DataFrame 索引可以动态更改。DataFrame 方法 `set_index()` 用于在创建 DataFrame 后将任何列或列集合指定为索引。



`info()` 方法的大部分输出内容显示的是列属性信息。其输出的最后一列显示的是 DataFrame 的列类型。在此示例中，有 25 个 int64 类型的数值列和 2 个 object 类型的列，类似于 SAS 数据集中的字符变量。

`dtype` 属性用于返回任何 DataFrame 列的类型，如清单 3-15 所示。

```
>>> df['Date'].dtype
dtype('O')
清单 3-15
DataFrame 的 dtype 属性
```

这个相当简洁的输出表明，`df` DataFrame 中的 `Date` 列是 object 类型；换句话说，该列的值是字符串。当然，为了对 `Date` 列进行任何有意义的基于时间的分析，其类型必须是 `datetime64`。

在清单 3-10 和清单 3-11 的示例中，`read_csv()` 方法在从 `.csv` 文件构建 DataFrame 时使用了默认的类型映射。在第 6 章“pandas 读写器”中，我们将详细说明如何利用日期解析器，将存储为字符串的 datetime 值直接加载到具有 `datetime64` 类型的 DataFrame 列中。

例如，语法

```
file_loc = "C:\\Data\\uk_accidents.csv"
df = pd.read_csv(file_loc, parse_dates=['Date'])
```

使用了 `parse_dates=` 列表数据结构来指定：读取名为 `Date` 的 `.csv` 列时，使用默认的日期解析器，并直接生成 `datetime64` 类型的 DataFrame 列，无需中间转换步骤。

### DataFrame 检查

检查是指显示 DataFrame 所包含的部分值，以增进对数据内容理解的任务。在 SAS 中，这可以通过 `PROC PRINT` 和 `PROC SQL` 等功能实现。`head()` 和 `tail()` 函数默认分别显示 DataFrame 的前十行和后十行。如果你熟悉 Unix，你会注意到这些 DataFrame 函数名源自 `head` 命令（用于显示文件的前五行）和 `tail` 函数（用于显示文件的后五行）。你可以向 `tail()` 函数传递一个整数参数，例如：

```
df.tail(24)
```

显示 `df` DataFrame 的最后 24 行。

清单 3-16 演示了使用整数参数 10 来返回最后十行。

```
>>> df.tail(10)
Accident_Severity     ...            Date
266766                  2     ...       8/30/2015
266767                  3     ...      11/29/2015
266768                  3     ...      11/29/2015
266769                  3     ...      11/29/2015
266770                  3     ...       7/26/2015
266771                  3     ...       7/26/2015
266772                  3     ...      12/31/2015
266773                  3     ...       7/28/2015
266774                  3     ...       7/28/2015
266775                  3     ...       7/15/2015
[10 rows x 27 columns]
清单 3-16
DataFrame 的 tail() 方法
```

注意，`tail(10)` 函数输出的第一列显示的是 RangeIndex 值。作为类比，SAS 在大多数过程中使用 `FIRSTOBS` 和 `OBS` 数据集选项，后跟 `_N_` 的值，以此来确定要包含哪些观测值进行处理。

例如，考虑清单 3-17。

```
4 proc print data = uk_accidents (firstobs = 266767);
5   var Accident_Severity Date;
6 run;
NOTE: There were 10 observations read from the dataset WORK.UK_ACCIDENTS.
清单 3-17
PROC PRINT Firstobs =
```

`FIRSTOBS=` 数据集选项被设置为 `266767`，以便显示在清单 3-12 中创建的 SAS 数据集 `WORK.uk_accidents` 的最后十个观测值。SAS 注释表明从数据集中读取了十行。图 3-1 显示了输出结果。

![../images/440803_1_En_3_Chapter/440803_1_En_3_Fig1_HTML.jpg](img/440803_1_En_3_Fig1_HTML.jpg)

图 3-1

打印最后十个观测值

注意，清单 3-16（DataFrame 的 tail 函数）中 DataFrame 的最后一行标签是 266775，而 SAS 输出中的最后一个观测编号是 266776。回想一下，DataFrame 的默认行索引值从 0 开始，而 SAS 的自动变量 `_N_` 从 1 开始。

正如所料，`head(5)` 函数返回 DataFrame 的前五行，如清单 3-18 所示。

```
>>> df.head(5)
Accident_Severity    ...           Date
0                  3    ...       1/9/2015
1                  3    ...       1/9/2015
2                  3    ...      2/23/2015
3                  3    ...      2/23/2015
4                  3    ...      2/23/2015
[5 rows x 27 columns]
清单 3-18
DataFrame 的 head() 函数
```

在 SAS 数据集中显示前五个观测值的语法是：

```
proc print data=uk_accidents (obs = 5);
```

清单 3-19 演示了 DataFrame 的 `describe()` 函数，该函数报告所有数值类型的集中趋势、离散程度和形状的度量。由于篇幅限制，仅显示输出的前两列。`describe()` 函数的显示类似于 SAS 中 `PROC MEANS` 产生的输出。



```
>>> df.describe()
Accident_Severity  Number_of_Vehicles      ...
count      266776.000000       266776.000000      ...
mean            2.871529            4.103994      ...
std             0.361889            4.388495      ...
min             1.000000            1.000000      ...
25%             3.000000            2.000000      ...
50%             3.000000            2.000000      ...
75%             3.000000            3.000000      ...
max             3.000000           37.000000      ...
[8 rows x 25 columns]
清单 3-19
DataFrame 的 describe() 函数
```

清单 3-20 返回的输出与 `describe()` 函数类似。

```
4 proc means data = uk_accidents;
5    var Accident_Severity Number_of_Vehicles;
6 run;
清单 3-20
PROC MEANS
```

清单 3-20 的输出如图 3-2 所示。

![../images/440803_1_En_3_Chapter/440803_1_En_3_Fig2_HTML.jpg](img/440803_1_En_3_Fig2_HTML.jpg)

图 3-2

PROC MEANS 输出

DataFrame 有多种方法可以对数据进行切片和切块（子集化）。我们将在第 4 章“索引与 GroupBy”中详细讨论这些功能。现在，我们先介绍切片操作符 `[[ ]]`，用于从 DataFrame 中选择一组行和/或列。

清单 3-21 演示了 `[[ ]]` 切片操作符如何通过标签返回列，并与 `head()` 函数链式调用以显示前 10 行。

```
>>> df[['Sex_of_Driver', 'Time']].head(10)
Sex_of_Driver   Time
0              1  19:00
1              1  19:00
2              1  18:30
3              2  18:30
4              1  18:30
5              1  17:50
6              1  17:50
7              1   7:05
8              1   7:05
9              1  12:30
清单 3-21
DataFrame 列切片
```

在 SAS 中，显示 Sex_of_Driver 和 Time 变量前 10 个观测值的语法为：

```
proc print data=uk_accidents (obs = 10);
var Sex_of_Driver Time;
```

正如所料，有大量的统计和可视化技术可以应用于 DataFrame 的全部或部分数据，以获取有意义的信息和见解。其中一个例子是使用 `hist()` 方法绘制直方图。

清单 3-22 展示了用于创建图 3-3 中直方图的 Python 代码。

![../images/440803_1_En_3_Chapter/440803_1_En_3_Fig3_HTML.jpg](img/440803_1_En_3_Fig3_HTML.jpg)

图 3-3

按性别划分的事故率直方图

```
>>> import matplotlib.pyplot as plt
>>> df.hist(column='Sex_of_Driver', grid=False)
>>> plt.show()
清单 3-22
按性别划分的事故率直方图
```

根据提供的元数据，我们知道变量 `Sex_of_Driver` 的值 1 对应男性，2 对应女性，3 对应未知，-1 对应数据缺失或超出范围。

从这个简单的直方图中，我们可以看到男性的事故率是女性的两倍以上。

#### 缺失数据

数据分析中更具挑战性的方面之一是缺失数据的处理。数据可能因多种原因而缺失。可能是数据不可用，或者数据未被收集。有时数值记录不准确。无论遇到缺失数据的原因是什么，我们都需要一个好的策略来应对这一挑战。

pandas 使用两个内置值或哨兵值来处理缺失数据：Python 的 `None` 对象和 `NaN`（非数字）对象。`None` 对象通常用于在 Python 代码中指示缺失值。`None` 对象用作类型为 `object`（字符串）的 DataFrame 列的缺失值指示符。相比之下，`NaN` 是一种特殊的浮点值，用于指示 `float64` 类型的缺失值。这意味着 `NaN` 专门用于浮点值，对于字符串、整数或其他 pandas 类型没有等效项。

然而，这通常不是问题。要在整数列中使用缺失数据，该列会被向上转换为浮点类型。如果你将 `None` 对象赋值给一个 int 类型的数据列，pandas 会透明地为你完成此转换。

例如，请同时参考清单 3-23 和清单 3-24。

```
>>> import pandas as pd
>>> df1 = pd.DataFrame([['cold', 9],
...                     ['warm', 4],
...                     [None  , 4]],
...                     columns=['Strings', 'Integers'])
>>> print(df1)
Strings  Integers
0    cold         9
1    warm         4
2    None         4
>>> print(df1.dtypes)
Strings     object
Integers     int64
清单 3-23
构建 df1 DataFrame
```

清单 3-23 创建了 `df1` DataFrame，其中包含两列，分别标记为 `Strings` 和 `Integers`。`Strings` 列的类型是 `object`，`Integers` 列的类型是 `int64`。

第一个 `print()` 函数显示 `df1` DataFrame。第二个 `print()` 函数返回列类型。由于 `Integers` 列的所有值都是整数值，因此该列的类型自然为 `int64`。在第 2 行，`Strings` 列的值缺失，如其值由 `None` 对象指示。

现在考虑清单 3-24。此示例说明了 pandas 如何自动将 DataFrame 的 `Integers` 列从 `int64` 向上转换为 `float64`，以便将值 9 更新为 `None` 以指示缺失值。

```
>>> df1.loc[df1.Integers == 9, 'Integers'] = None
>>> print(df1)
Strings  Integers
0    cold       NaN
1    warm       4.0
2    None       4.0
>>> print(df1.dtypes)
Strings      object
Integers    float64
清单 3-24
更新 df1 DataFrame
```

此示例的第一行使用 DataFrame 的 `loc()` 索引器和布尔逻辑来定位并更新 `Integers` 列中值为 9 的行，并使用 `None` 对象将此值更新为缺失。在 SAS 的 Data Step 中，将数值更新为缺失的对应语法是：

```
if integers = 9 then integers = .;
```

在清单 3-23 中，`Integers` 列的类型是 `int64`。由于将值 9 原地更新为 Python 对象 `None`，该列的类型现在变为 `float64`。还要注意，清单 3-24 中 `print()` 函数的输出如何将更新后的值显示为 `NaN`（即 `float64` 的缺失值指示符），即使赋值的是 `None` 对象。这是自动向上转换列类型以适应缺失值的结果，以及 `NaN` 如何用作类型为 float64 的列的缺失数据指示符。

为了进一步理解 pandas 对缺失值的处理，请参考清单 3-25 来创建 `df2` DataFrame。



```
>>> import pandas as pd
>>> df2 = pd.DataFrame([['cold','slow', None, 2.7, 6.6, 3.1],
...                   ['warm', 'medium', 4.2, 5.1, 7.9, 9.1],
...                   ['hot', 'fast', 9.4, 11.0, None, 6.8],
...                   ['cool', None, None, None, 9.1, 8.9],
...                   ['cool', 'medium', 6.1, 4.3, 12.2, 3.7],
...                   [None, 'slow', None, 2.9, 3.3, 1.7],
...                   [None, 'slow', None, 2.9, 3.3, 1.7]],
...                   columns=['Temp', 'Speed', 'Measure1', 'Measure2', 'Measure3', 'Measure4'])
>>> print(df2)
Temp   Speed  Measure1  Measure2  Measure3  Measure4
0  cold    slow       NaN       2.7       6.6       3.1
1  warm  medium       4.2       5.1       7.9       9.1
2   hot    fast       9.4      11.0       NaN       6.8
3  cool    None       NaN       NaN       9.1       8.9
4  cool  medium       6.1       4.3      12.2       3.7
5  None    slow       NaN       2.9       3.3       1.7
6  None    slow       NaN       2.9       3.3       1.7
>>> print(df2.dtypes)
Temp         object
Speed        object
Measure1    float64
Measure2    float64
Measure3    float64
Measure4    float64
清单 3-25
pandas 缺失值
```

在此示例中，Python 的 `None` 对象用于表示类型为 `object`（字符数据）和类型为 `float64`（数值数据）的列中的 NA 或缺失值。尽管我们使用 Python 的 `None` 对象来表示 `Measure1`–`Measure4` 列的缺失值，但实际使用哨兵值 `NaN` 来表示这些缺失值。这是因为 `Measure1`–`Measure4` 列的类型为 `float64`。

#### 缺失值检测

掌握了 pandas 中缺失值的基本知识后，下一步是理解缺失值检测以及缺失值替换。表 3-3 列出了应用于 pandas DataFrame 或 Series 以检测和替换缺失值的函数。

表 3-3

pandas 缺失值替换函数

| 函数 | 执行的操作 |
| --- | --- |
|  isnull( ) | 生成一个布尔掩码，指示缺失值 |
|  notnull( ) | 与 isnull( ) 相反 |
| dropna( ) | 返回原始 DataFrame 的过滤副本 |
| fillna( ) | 返回原始 DataFrame 的副本，其中缺失值已被填充或插补 |

以下文本将详细讨论每个函数。

在 SAS 中，有多种不同的方法可用于缺失值检测和替换。一种方法是编写一个 Data Step 来遍历变量，并使用 `IF/THEN` 逻辑来测试并替换缺失值，逐条读取整个数据集。

Python 允许使用类似的方法，即使用 `isnull()` 函数，如清单 3-26 所示。

```
>>> for col_name in df2.columns:
...      print (col_name, end="---->")
...      print (sum(df2[col_name].isnull()))
...
Temp---->2
Speed---->1
Measure1---->4
Measure2---->1
Measure3---->1
Measure4---->0
清单 3-26
迭代计算缺失值数量
```

在此示例中，Python 的 `for` 循环遍历 `df2` DataFrame（在清单 3-25 中创建）中的列，并使用 `sum()` 方法与 `isnull()` 方法结合，返回每列的缺失值计数。虽然此示例返回了正确的结果，但有一种更 Pythonic 的方法可以达到相同的结果。

顺便提一下，如果你发现自己正在使用迭代方法在 Python 中设计编程算法，请停下来花些时间进行研究。很可能该对象（在此例中为 DataFrame）已经存在一个方法或函数。

清单 3-27 就是一个很好的例子。与其像清单 3-26 所示那样遍历 `df2` DataFrame 中的列，更直接、更高效的方法是针对整个 `df2` DataFrame 使用 DataFrame 的 `isnull()` 方法与 `sum()` 方法结合。

```
>>> df2.isnull().sum()
Temp        2
Speed       1
Measure1    4
Measure2    1
Measure3    1
Measure4    0
清单 3-27
isnull 返回缺失值计数
```

清单 3-26 中仅用了三行 Python 代码来遍历 `df2` 列并调用 `isnull()` 方法与 `sum()` 方法结合。相比之下，清单 3-27 只需要一行代码。

清单 3-28 演示了使用 SAS 识别缺失值的方法。在此示例中，`PROC FORMAT` 将所有值分入缺失和非缺失“桶”中。默认情况下，SAS 使用句点 (.) 表示数值缺失值，使用空格（ASCII 32）表示字符变量的缺失值。因此，需要为数值变量和字符变量都定义用户自定义格式。

```
4  data df;
5     infile cards;
6     input temp $4.
7           speed $7.
8       @14 measure1
9       @18 measure2
10      @23 measure3
11      @28 measure4 ;
12  list;
13  datalines;
RULE:      ----+----1----+----2----+----3----+----4----+----5
14         cold slow    .   2.7  6.6  3.1
15         warm medium  4.2 5.1  7.9  9.1
16         hot  fast    9.4 11.0 .    6.8
17         cool         .   .    9.1  8.9
18         cool medium  6.1 4.3  12.2 3.7
19              slow    .   2.9  3.3  1.7
20              slow    .   2.9  3.3  1.7
NOTE: 数据集 WORK.DF 有 7 个观测值和 6 个变量。
21  ;;;;
22  proc print;
NOTE: 从数据集 WORK.DF 中读取了 7 个观测值。
23  proc format;
24    value $missfmt ' '='Missing' other='Not Missing';
NOTE: 格式 $MISSFMT 已输出。
25    value  missfmt  . ='Missing' other='Not Missing';
NOTE: 格式 MISSFMT 已输出。
26 proc freq data=df;
27    format _CHARACTER_ $missfmt.;
28    tables _CHARACTER_ / missing missprint nocum nopercent;

30    format _NUMERIC_ missfmt.;
31    tables _NUMERIC_ / missing missprint nocum nopercent;
32 run;
清单 3-28
使用 PROC FORMAT 识别缺失值
```

用户自定义的 `$missfmt.` 格式将字符变量值分入两个桶：值为空格（ASCII 32）的标记为“Missing”，所有其他值标记为“Not Missing”。类似地，用户自定义的 `missfmt.` 格式将数值变量分入两个桶：值为句点 (.) 的标记为“Missing”，所有其他值标记为“Not Missing”。

图 3-4 显示了 `PROC PRINT` 的输出。字符变量 `temp` 和 `speed` 使用空格（ASCII 32）表示缺失值。数值变量 `measure1`–`measure4` 使用句点 (.) 表示缺失值。

![../images/440803_1_En_3_Chapter/440803_1_En_3_Fig4_HTML.jpg](img/440803_1_En_3_Fig4_HTML.jpg)

图 3-4

SAS 数据集 df

图 3-5 显示了 `PROC FREQ` 调用用户自定义的 `$missfmt.` 格式（用于分箱缺失/非缺失字符变量）和 `missfmt.` 格式（用于分箱缺失/非缺失数值变量）的输出。`table` 语句的 `missing` 选项是必需的，以便 `PROC FREQ` 在输出中包含缺失值。

![../images/440803_1_En_3_Chapter/440803_1_En_3_Fig5_HTML.jpg](img/440803_1_En_3_Fig5_HTML.jpg)

图 3-5

使用 PROC FREQ 进行 SAS 缺失值检测



##### isnull() 方法

调用 `isnull()` 方法会返回一个包含布尔值的 DataFrame。如代码清单 3-29 所示。

```
>>> print(df2)
Temp   Speed  Measure1  Measure2  Measure3  Measure4
0  cold    slow       NaN       2.7       6.6       3.1
1  warm  medium       4.2       5.1       7.9       9.1
2   hot    fast       9.4      11.0       NaN       6.8
3  cool    None       NaN       NaN       9.1       8.9
4  cool  medium       6.1       4.3      12.2       3.7
5  None    slow       NaN       2.9       3.3       1.7
6  None    slow       NaN       2.9       3.3       1.7
>>> df2.isnull()
Temp  Speed  Measure1  Measure2  Measure3  Measure4
0  False  False      True     False     False     False
1  False  False     False     False     False     False
2  False  False     False     False      True     False
3  False   True      True      True     False     False
4  False  False     False     False     False     False
5   True  False      True     False     False     False
6   True  False      True     False     False     False
代码清单 3-29
isnull() 布尔掩码
```

`isnull()` 方法返回一个包含布尔值的 DataFrame，其中 `None` 对象和 `NaN` 返回 `True`，而非缺失值则返回 `False`。与 SAS 不同，对象类型的 DataFrame 列中的空值或空白值不被视为缺失值。

`notnull()` 方法是 `isnull()` 方法的逆操作。它生成一个布尔掩码，其中空值或缺失值返回 `False`，非缺失值返回 `True`。

在数学运算和函数中使用的 DataFrame 的缺失值行为与 SAS 类似。对于 DataFrame：

*   对缺失数据进行的逐行操作会传播缺失值。
*   对于方法和函数，缺失值被视为零。
*   如果所有数据值都缺失，则方法和函数的结果将为 0。

为了说明这一点，请考虑以下示例。代码清单 3-30 演示了创建新列 `Sum_M3_M4` 的语法，该列通过对 `Col4` 和 `Col5` 列进行逐行求和得到。

```
>>> df2['Sum_M3_M4'] = df2['Measure3'] + df2['Measure4']
>>> print(df2[['Measure3', 'Measure4', 'Sum_M3_M4']])
Measure3  Measure4  Sum_M3_M4
0       6.6       3.1        9.7
1       7.9       9.1       17.0
2       NaN       6.8        NaN
3       9.1       8.9       18.0
4      12.2       3.7       15.9
5       3.3       1.7        5.0
6       3.3       1.7        5.0
代码清单 3-30
包含 NaN 的加法数据
```

在逐行算术运算中，缺失值（`NaN`）会被传播。同时注意用于显示 DataFrame `df2` 列子集的 `print()` 函数。第 5 章“数据管理”详细介绍了 DataFrame 的索引和切片操作。语法

```
print(df2[['Measure3', 'Measure4', 'Sum_M3_M4']])
```

是 DataFrame 切片 `[[ ]]` 的一种形式，在此例中，列 `Measure3`、`Measure4` 和 `Sum_M3_M4` 作为一个 DataFrame 返回，然后传递给 `print()` 方法。

这类似于 SAS 中 PROC PRINT 的 var 语句：

```
proc print data=df2;
var measure3 measure4 sum_m3_m4;
```

还要注意 Python 中的变量名是区分大小写的，而 SAS 中不区分大小写。

代码清单 3-31 返回名为 `Sum_M3_M4` 列的算术和。`sum()` 方法应用于列 `Sum_M3_M4`，在此操作中，`NaN` 被映射为零。通常，Python 方法会忽略缺失数据；但情况并非总是如此。

```
>>> print(df2[['Sum_M3_M4']])
Sum_M3_M4
0        9.7
1       17.0
2        NaN
3       18.0
4       15.9
5        5.0
6        5.0
>>> df2['Sum_M3_M4'].sum()
70.6
代码清单 3-31
包含 NaN 的求和函数，示例 1
```

在此示例中，`sum()` 方法与列 `df2[Sum_M3_M4]` 结合使用，返回值 70.6。严格来说，`df2[Sum_M3_M4]` 是一个 Series。

代码清单 3-32 展示了关于缺失值的相同行为。

```
4  proc sql;
5    create table df_sum as
6       select *
7              , (measure3 + measure4) as Sum_M3_M4
8      from df;
NOTE: Table WORK.DF_SUM created, with 7 rows and 7 columns.

10      select Sum_M3_M4
11      from df_sum;
NOTE: Writing HTML Body file: sashtml.htm

13      select 'Sum Function Applied to Measure 5'
14             ,sum(Sum_M3_M4)
15      from df_sum;
16 quit;
代码清单 3-32
包含缺失值的 SAS 求和函数
```

`PROC SQL SELECT` 语句在 SAS 数据集 `df_sum` 上创建了变量 `Sum_M3_M4`。注意此求和操作与代码清单 3-31 类似。与 Python 示例一样，SAS 对观测值 3 执行的加法操作

```
(measure3 + measure4) as Sum_M3_M4
```

作为 `SELECT` 语句中的第二个变量，传播了一个缺失值。对于观测值 3，`measure3` 缺失，而 `measure4` 的值为 6.8，导致变量 `Sum_M3_M4` 的值为缺失，如图 3-6 中的第一段输出所示。

第二个 `SELECT` 语句显示变量 `Sum_M3_M4` 的值。第三个 `SELECT` 语句使用 `SUM` 函数对列 `Sum_M3_M4` 中的值进行求和。输出显示为图 3-6 中的第二段输出。

![../images/440803_1_En_3_Chapter/440803_1_En_3_Fig6_HTML.jpg](img/440803_1_En_3_Fig6_HTML.jpg)

图 3-6

包含缺失值的 SAS SUM 函数

考虑代码清单 3-33。如前所述，`sum()` 方法的默认行为是将第 2 行的 `NaN` 值映射为 0。代码清单 3-33 演示了如何覆盖此默认行为。

```
>>> print(df2[['Sum_M3_M4']])
Sum_M3_M4
0        9.7
1       17.0
2        NaN
3       18.0
4       15.9
5        5.0
6        5.0
>>> df2['Sum_M3_M4'].sum(skipna=False)
nan
代码清单 3-33
包含 NaN 的求和函数，示例 2
```

参数 `skipna=False` 强制 `sum()` 方法在操作中遇到 `NaN` 值时返回 `NaN`。

代码清单 3-34 演示了如何使用 `None` 对象将名为 `Measure5` 的列添加到 DataFrame `df2` 中，并将其所有值设置为缺失。对 `Measure5` 应用 `sum()` 方法返回零 (0)，因为此列中的所有值都缺失。

```
>>> df2['Measure5'] = None
>>> print(df2['Measure5'])
0    None
1    None
2    None
3    None
4    None
5    None
6    None
Name: Measure5, dtype: object
>>> df2['Measure5'].sum()

代码清单 3-34
所有值均缺失的求和函数
```

同样，SAS `SUM` 函数在所有输入值都缺失的情况下返回零。考虑代码清单 3-35。

```
4   data _null_;
5     do i= 1 to 7;
6        measure5 = .;
7        put measure5;
8        sum_m5 = sum(measure5);
9        sum_0_m5 = sum(0, measure5);
10    end;
11    put 'SUM(measure5) Returns:' sum_m5;
12    put 'SUM(0, measure5) Returns:' sum_0_m5;
OUTPUT:
.
.
.
.
.
.
.
SUM(measure5) Returns:.
SUM(0, measure5) Returns:0
代码清单 3-35
所有值均缺失的 SAS 求和函数
```

一个 `_NULL_` 数据步迭代七次，将变量 `measure5` 的所有实例设置为缺失值，并将 SAS 默认的数值型缺失值标记（句点 .）打印到日志。第 8 行的语句

```
sum_m5 = sum(measure5);
```

演示了 SAS `SUM` 函数的默认行为，即由于变量 `measure5` 的所有值都设置为缺失，因此返回缺失值 (.)。语法

```
sum_0_m5 = sum(0, measure5);
```

演示了覆盖此默认行为，当函数的所有输入值都缺失时，使 `SUM` 函数返回零 (0)。



#### 删除缺失值

处理缺失值的一种方法是删除包含缺失值的行或列。这种方法在代码清单 3-36 中进行了说明。

```
>>>df2['Measure5'] = 0
>>>df3 = df2.dropna()
>>> print(df3)
Temp   Speed  Measure1  Measure2  Measure3  Measure4
1  warm  medium       4.2       5.1       7.9       9.1
4  cool  medium       6.1       4.3      12.2       3.7
代码清单 3-36
dropna() 方法
```

调用不带任何参数的 `dropna()` 方法会删除那些一个或多个值缺失的行，无论列的类型如何。`dropna()` 的默认行为是沿着行（即轴 0）进行操作，并返回一个新的 DataFrame，原始 DataFrame 保持不变。在此示例中，DataFrame `df3` 源自 DataFrame `df2`，并排除了 `df2` 中被删除的值。或者，可以将默认参数 `inplace=False` 设置为 `True`，以便对原始 DataFrame 执行就地更新。

代码清单 3-37 演示了 `dropna()` 方法删除包含缺失值的行的就地更新。

```
>>> import pandas as pd
>>> df4 = pd.DataFrame([['cold','slow', None, 2.7, 6.6, 3.1],
...                   ['warm', 'medium', 4.2, 5.1, 7.9, 9.1],
...                   ['hot', 'fast', 9.4, 11.0, None, 6.8],
...                   ['cool', None, None, None, 9.1, 8.9],
...                   ['cool', 'medium', 6.1, 4.3, 12.2, 3.7],
...                   [None, 'slow', None, 2.9, 3.3, 1.7],
...                   [None, 'slow', None, 2.9, 3.3, 1.7]],
...                   columns=['Temp', 'Speed', 'Measure1',
'Measure2', 'Measure3', 'Measure4'])
>>> print(df4)
Temp   Speed  Measure1  Measure2  Measure3  Measure4
0  cold    slow       NaN       2.7       6.6       3.1
1  warm  medium       4.2       5.1       7.9       9.1
2   hot    fast       9.4      11.0       NaN       6.8
3  cool    None       NaN       NaN       9.1       8.9
4  cool  medium       6.1       4.3      12.2       3.7
5  None    slow       NaN       2.9       3.3       1.7
6  None    slow       NaN       2.9       3.3       1.7
>>> df4.dropna(inplace=True)
>>> print(df4)
Temp   Speed  Measure1  Measure2  Measure3  Measure4
1  warm  medium       4.2       5.1       7.9       9.1
4  cool  medium       6.1       4.3      12.2       3.7
代码清单 3-37
dropna() 就地更新
```

与代码清单 3-34 不同，此示例没有通过赋值来创建新的 DataFrame。相反，原始 DataFrame `df4` 通过 `inplace=True` 参数进行了就地更新。

SAS 的 `CMISS` 函数可用于检测并删除包含一个或多个缺失值的观测，如代码清单 3-38 所示。

```
4   data df4;
5      set df;
6      if cmiss(of _all_) then delete;

NOTE: There were 7 observations read from the dataset WORK.DF.
NOTE: The dataset WORK.DF4 has 2 observations and 6 variables.
8   proc print data = df4;
9   run;
代码清单 3-38
CMISS 删除包含任何缺失值的观测
```

`CMISS` 函数的参数使用了 SAS 自动变量 `_ALL_` 来指定数据集中的所有变量。在这种情况下，`CMISS` 函数的 `of` 参数是必需的；否则，代码会产生错误：

```
Cannot use _all_ as a variable name.
```

图 3-7 显示了生成的 SAS 数据集 `df4`。

![../images/440803_1_En_3_Chapter/440803_1_En_3_Fig7_HTML.jpg](img/440803_1_En_3_Fig7_HTML.jpg)

图 3-7

CMISS 函数的结果

`dropna()` 方法也可以沿着列轴工作。DataFrame 将行称为 `axis 0`，将列称为 `axis 1`。`dropna()` 方法的默认行为是沿着 `axis 0`（即行）进行操作。

代码清单 3-39 演示了删除任何包含缺失值的列。

```
>>> print(df2)
Temp   Speed  Measure1  Measure2  Measure3  Measure4
0  cold    slow       NaN       2.7       6.6       3.1
1  warm  medium       4.2       5.1       7.9       9.1
2   hot    fast       9.4      11.0       NaN       6.8
3  cool    None       NaN       NaN       9.1       8.9
4  cool  medium       6.1       4.3      12.2       3.7
5  None    slow       NaN       2.9       3.3       1.7
6  None    slow       NaN       2.9       3.3       1.7
>>> df2.dropna(axis=1)
Measure4
0       3.1
1       9.1
2       6.8
3       8.9
4       3.7
5       1.7
6       1.7
代码清单 3-39
沿轴 1 使用 dropna()
```

此示例通过删除任何包含一个或多个缺失值的列来返回一个 DataFrame。使用以下语法也可以达到相同的结果。

```
df2.dropna(axis = 'columns')
```

参数 `axis = 'columns'` 是 `axis = 1` 的另一种写法。

代码清单 3-40 演示了删除任何包含一个或多个缺失值的变量。一种方法是：

*   使用 `PROC FREQ NLEVELS` 选项创建一个 ODS 输出表，以识别 SAS 数据集中包含一个或多个缺失值的变量。图 3-8 显示了此步骤的结果。

*   执行 `PROC SQL SELECT INTO :` 来创建宏变量 `&drop`，其中包含用空格（ASCII 32）分隔的、具有缺失值的变量名。`FROM` 子句标识由 `PROC FREQ` 创建的 ODS 表输出所生成的数据集。

*   一个 SAS 数据步骤通过读取输入数据集 `df`，并使用 SAS 数据集选项 `DROP` 后跟宏变量 `&drop`（其中包含在 `PROC SQL` 步骤中创建的 DROP 列表）来创建输出数据集 `df2`。图 3-9 显示了生成的 SAS 数据集。

```
4 ods output nlevels=nlvs;
5   proc freq data=df nlevels;
6      tables _all_;
7 ods select nlevels;
NOTE: The dataset WORK.NLVS has 6 observations and 4 variables.
NOTE: There were 7 observations read from the dataset WORK.DF.
8 proc print data=nlvs;run;
NOTE: There were 6 observations read from the dataset WORK.NLVS.
9  proc sql noprint ;
10    select tablevar into :drop separated by ' '
11        from nlvs
12     where NMissLevels ne 0;
13 quit;

15 data df2;
16    set df(drop=&drop);
NOTE: There were 7 observations read from the dataset WORK.DF.
NOTE: The dataset WORK.DF2 has 7 observations and 1 variables.
17  proc print data=df2;run;
NOTE: There were 7 observations read from the dataset WORK.DF2.
代码清单 3-40
删除包含缺失值的 SAS 变量
```

SAS 语句

```
ods output nlevels=nlvs;
proc freq data=df nlevels;
tables _all_;
ods select nlevels;
```

打开一个名为 `nlvs` 的 SAS 数据集。执行带有 `NLEVELS` 选项的 `PROC FREQ` 以生成所需的输出。默认情况下，`PROC FREQ` 会生成多个不同的表格输出。语句 `ODS SELECT NLEVELS` 从 `PROC FREQ` 中选择 `NLEVELS` 对象，并将其值作为一系列观测和变量输出到 SAS 数据集 `nlvs` 中。

图 3-8 展示了执行以下语法的结果：

![../images/440803_1_En_3_Chapter/440803_1_En_3_Fig8_HTML.jpg](img/440803_1_En_3_Fig8_HTML.jpg)

图 3-8

来自 PROC FREQ 的 ODS 表输出

```
proc print data=nlvs;
run;
```

PROC SQL 步骤使用

```
select tablevar into :drop separated by ' '
```

来构建宏变量 `&drop`，其中包含要删除的变量名，并用空格（ASCII 32）分隔。`WHERE` 子句

```
NMissLevels ne 0
```

选择那些包含一个或多个缺失值的变量名。变量 `tablevar` 保存了 SAS 数据集 `df` 中的变量名。

图 3-9 显示了 SAS 数据集 `df2` 的 PROC PRINT 输出，该数据集是通过删除宏变量 `&drop` 中保存的包含缺失值的变量而创建的。



![../images/440803_1_En_3_Chapter/440803_1_En_3_Fig9_HTML.jpg](img/440803_1_En_3_Fig9_HTML.jpg)

图 3-9

删除含缺失值变量的结果

清单 3-41 演示了如何删除 DataFrame 中的重复行。

```
>>> df6 = df2.drop_duplicates()
>>> print(df6)
Temp   Speed  Measure1  Measure2  Measure3  Measure4
0  cold    slow       NaN       2.7       6.6       3.1
1  warm  medium       4.2       5.1       7.9       9.1
2   hot    fast       9.4      11.0       NaN       6.8
3  cool    None       NaN       NaN       9.1       8.9
4  cool  medium       6.1       4.3      12.2       3.7
5  None    slow       NaN       2.9       3.3       1.7
清单 3-41
drop_duplicates()
```

此示例通过对 `df2` DataFrame 应用 `drop_duplicates()` 方法创建了 DataFrame `df6`。在 DataFrame `df2` 中，第 5 行和第 6 行具有相同的值。

SAS 中的 `PROC SORT` 提供了多种不同的选项来处理 SAS 数据集中的重复观测。清单 3-42 演示了 `PROC SORT` 的 `NODUPRECS` 选项。

```
4       proc sort data = df
5          out = df6
6          noduprecs;
7       by measure1;
NOTE: 7 observations were read from "WORK.df"
NOTE: 1 duplicate observation were found
NOTE: Dataset "WORK.df6" has 6 observation(s) and 6 variable(s)
8       proc print data=df6;run;
NOTE: 6 observations were read from "WORK.df6"
清单 3-42
使用 SAS 删除重复记录
```

`NODUPRECS` 选项会识别所有变量值均相同的观测，并将其从输出数据集中移除。

从前面的示例可以看出，`dropna()` 方法会丢弃相当数量的“好”数据。`dropna()` 方法并非在遇到缺失值时直接删除整行或整列，而是使用 `thresh=` 参数来指定在删除缺失值时，一行或一列至少需要保留的非缺失值数量。清单 3-43 演示了这一特性。

```
>>> print(df2)
Temp   Speed  Measure1  Measure2  Measure3  Measure4
0  cold    slow       NaN       2.7       6.6       3.1
1  warm  medium       4.2       5.1       7.9       9.1
2   hot    fast       9.4      11.0       NaN       6.8
3  cool    None       NaN       NaN       9.1       8.9
4  cool  medium       6.1       4.3      12.2       3.7
5  None    slow       NaN       2.9       3.3       1.7
6  None    slow       NaN       2.9       3.3       1.7
>>> df7 = df2.dropna(thresh=4)
>>> print(df7)
Temp   Speed  Measure1  Measure2  Measure3  Measure4
0  cold    slow       NaN       2.7       6.6       3.1
1  warm  medium       4.2       5.1       7.9       9.1
2   hot    fast       9.4      11.0       NaN       6.8
4  cool  medium       6.1       4.3      12.2       3.7
5  None    slow       NaN       2.9       3.3       1.7
6  None    slow       NaN       2.9       3.3       1.7
清单 3-43
dropna(thresh=4)
```

该示例通过将 `thresh=` 参数设置为 4 来创建 DataFrame `df7`。`thresh=4` 参数会遍历所有行，并保留至少包含四个非缺失值的行。第 3 行被删除，因为它只包含三个非缺失值。

#### 插补

当然，除了删除整行或整列，还可以使用数学和统计函数来替换或插补缺失值。`fillna()` 方法通过用推导出的值替换缺失值，返回一个 Series 或 DataFrame。一种方法是将所有缺失的数值（`NaN`）替换为零。清单 3-44 演示了 `fillna()` 方法。

```
>>> print(df2)
Temp   Speed  Measure1  Measure2  Measure3  Measure4
0  cold    slow       NaN       2.7       6.6       3.1
1  warm  medium       4.2       5.1       7.9       9.1
2   hot    fast       9.4      11.0       NaN       6.8
3  cool    None       NaN       NaN       9.1       8.9
4  cool  medium       6.1       4.3      12.2       3.7
5  None    slow       NaN       2.9       3.3       1.7
6  None    slow       NaN       2.9       3.3       1.7
>>> df8 = df2.fillna(0)
>>> print(df8)
Temp   Speed  Measure1  Measure2  Measure3  Measure4
0  cold    slow       0.0       2.7       6.6       3.1
1  warm  medium       4.2       5.1       7.9       9.1
2   hot    fast       9.4      11.0       0.0       6.8
3  cool       0       0.0       0.0       9.1       8.9
4  cool  medium       6.1       4.3      12.2       3.7
5     0    slow       0.0       2.9       3.3       1.7
6     0    slow       0.0       2.9       3.3       1.7
清单 3-44
用零替换 NaN
```

在此示例中，`fillna()` 方法应用于整个 DataFrame。`Temp` 和 `Speed` 列中的 `None` 对象被替换为字符串零（‘0’）。`Measure1` 到 `Measure4` 列中的 `NaN` 被替换为数值零（0）。

清单 3-45 演示了仅对数值列映射 `NaN` 的处理。

```
>>> print(df2)
Temp   Speed  Measure1  Measure2  Measure3  Measure4
0  cold    slow       NaN       2.7       6.6       3.1
1  warm  medium       4.2       5.1       7.9       9.1
2   hot    fast       9.4      11.0       NaN       6.8
3  cool    None       NaN       NaN       9.1       8.9
4  cool  medium       6.1       4.3      12.2       3.7
5  None    slow       NaN       2.9       3.3       1.7
6  None    slow       NaN       2.9       3.3       1.7
>>> df9 = df2[['Measure1', 'Measure2', 'Measure3', 'Measure4']].fillna(0)
>>> print(df9)
Measure1  Measure2  Measure3  Measure4
0       0.0       2.7       6.6       3.1
1       4.2       5.1       7.9       9.1
2       9.4      11.0       0.0       6.8
3       0.0       0.0       9.1       8.9
4       6.1       4.3      12.2       3.7
5       0.0       2.9       3.3       1.7
6       0.0       2.9       3.3       1.7
清单 3-45
在列子集上应用 fillna() 方法
```

参数值为零（0）的 `fillna(0)` 方法会将 `Measure1` 到 `Measure4` 列中的 `NaN` 替换为数值零（0）。

清单 3-46 将一组不同的替换值传入单个 DataFrame 以处理缺失值。`fillna()` 方法接受一个字典作为参数。

Python 字典是 `key:value` 对的集合，其中键在字典内具有唯一值。一对大括号创建一个空字典：`{ }`。在大括号内放置逗号分隔的 `key:value` 对列表，即可向字典添加 `key:value` 对。



```
>>> df10 = df2.fillna({
...     'Temp'  : 'cold',
...     'Speed' : 'slow',
...     'Measure1' : 0,
...     'Measure2' : 0,
...     'Measure3' : 0,
...     'Measure4' : 0,
... })
>>> print(df10)
Temp   Speed  Measure1  Measure2  Measure3  Measure4
0  cold    slow       0.0       2.7       6.6       3.1
1  warm  medium       4.2       5.1       7.9       9.1
2   hot    fast       9.4      11.0       0.0       6.8
3  cool    slow       0.0       0.0       9.1       8.9
4  cool  medium       6.1       4.3      12.2       3.7
5  cold    slow       0.0       2.9       3.3       1.7
6  cold    slow       0.0       2.9       3.3       1.7
代码清单 3-46
使用字典的 fillna() 方法
```

在 `Temp` 列中，字符串 `'cold'` 替换了 `None` 对象；在 `Speed` 列中，字符串 `'slow'` 替换了 `None` 对象。`Measure1`–`Measure4` 列将 `NaN` 映射为零（0）。

另一种插补方法是使用缺失值较少或没有缺失值的列的算术平均值来替换 `NaN`。这假设各列的离散程度大致相等。代码清单 3-47 演示了这种方法。

```
>>> print(df2)
Temp   Speed  Measure1  Measure2  Measure3  Measure4
0  cold    slow       NaN       2.7       6.6       3.1
1  warm  medium       4.2       5.1       7.9       9.1
2   hot    fast       9.4      11.0       NaN       6.8
3  cool    None       NaN       NaN       9.1       8.9
4  cool  medium       6.1       4.3      12.2       3.7
5  None    slow       NaN       2.9       3.3       1.7
6  None    slow       NaN       2.9       3.3       1.7
>>> df11 = df2[["Measure1", "Measure2", "Measure3"]].fillna(df2.Measure4.mean())
>>> print(df11)
Measure1  Measure2  Measure3
0       5.0       2.7       6.6
1       4.2       5.1       7.9
2       9.4      11.0       5.0
3       5.0       5.0       9.1
4       6.1       4.3      12.2
5       5.0       2.9       3.3
6       5.0       2.9       3.3
代码清单 3-47
使用算术平均值的 fillna() 方法
```

在此示例中，`Measure1`–`Measure3` 列中的 `NaN` 被替换为从 `Measure4` 列（其值为 5.0）派生的算术平均值。

代码清单 3-48 演示了 SAS 中的相同逻辑。

```
4 data df2;
5   infile cards dlm=',';
6   input Temp $
7         Speed $
8          Measure1
9          Measure2
10         Measure3
11         Measure4 ;
12 list;
13 datalines;
RULE:      ----+----1----+----2----+----3----+----4----+----5-
14         cold, slow, ., 2.7, 6.6, 3.1
15         warm, medium, 4.2, 5.1, 7.9, 9.1
16         hot, fast, 9.4, 11.0, ., 6.8
17         cool, , ., ., 9.1, 8.9
18         cool, medium, 6.1, 4.3, 12.2, 3.7
19          , slow, ., 2.9, 3.3, 1.7
20          , slow, ., 2.9, 3.3, 1.7
NOTE: The dataset WORK.DF2 has 7 observations and 6 variables.
21 ;;;;
22 proc sql noprint;
23    select mean(Measure4) into :M4_mean
24    from df2;
25  quit;
26 data df11(drop=i);
27    set df2;
28 array x {3} Measure1-Measure3;
29   do i = 1 to 3;
30      if x(i) = . then x(i) = &M4_mean;
31   end;
32 format Measure1-Measure4 8.1;
NOTE: There were 7 observations read from the dataset WORK.DF2.
38 proc print data = df11; run;
NOTE: There were 7 observations read from the dataset WORK.DF11.
代码清单 3-48
用算术平均值替换缺失值
```

此示例使用 `PROC SQL SELECT INTO :` 语法创建宏变量 `&M4_mean`。第 26 至 31 行的 SAS 数据步创建了一个包含变量 `Measure1`–`Measure3` 作为元素的 `ARRAY`。`DO/END` 块遍历 `ARRAY` 并执行语句

```
if x(i) = . then x(i) = &M4_mean;
```

如果变量 `Measure1`–`Measure3` 中的任何观测值等于缺失值，则该变量的观测值将被赋值为宏变量 `&M4_mean`（即 5.0）中的值。

该程序的结果显示在图 3-10 中。

![../images/440803_1_En_3_Chapter/440803_1_En_3_Fig10_HTML.jpg](img/440803_1_En_3_Fig10_HTML.jpg)

图 3-10

使用 PROC SQL 替换缺失值

## 总结

在本章中，我们介绍了 pandas 库以及 DataFrame 的作用，这对于使用 Python 执行数据分析任务至关重要。我们涵盖了关键主题，例如列类型以及 pandas 如何处理缺失值，同时讨论了检测和替换缺失值的方法。有了这个基础，我们就可以开始探索新方法，以扩展数据探索和分析的技能。

脚注 1

# 4. 索引与 GroupBy

SAS 用户通常认为对 SAS 数据集建立索引是为了提高查询性能或避免数据集排序。使用 SAS 索引的另一个用例是提供对数据集中特定观测值的直接访问。例如，要检索变量 `name` 值为 'Lassiter' 的观测值，如果没有索引，SAS 会从数据集中的第一个观测值开始顺序读取。SAS 通常从观测值 1 开始，按顺序读取数据集以查找 `name =` 'Lassiter'，直到读取完所有观测值。

或者，如果变量 `name` 上存在索引，SAS 可能会使用该索引直接访问包含这些值的观测值，而无需对数据集进行顺序读取。SAS 索引按升序存储特定变量或多个变量的值，并管理如何定位数据集中给定观测值的信息。

相比之下，pandas 在创建 DataFrame 时会自动为行和列创建索引结构。在第 3 章“pandas 库”中，我们遇到了用作默认行索引的 `RangeIndex` 对象。这些索引对象负责保存轴标签和其他元数据，例如基于整数的位置标识符、轴名称等。

DataFrame 中的一个或多个列可用于定义索引。将多个列指定为索引会创建一个 `MultiIndex` 对象，本章稍后将对此进行讨论。pandas 的新用户常常对索引的作用感到困惑，因为他们之前的大多数经验都将索引视为列的辅助结构。

我们倾向于将 pandas 索引视为一种标记 DataFrame 行的方法。回顾第 3 章“pandas 库”，在创建 DataFrame 时，`RangeIndex` 对象会作为默认索引创建，类似于 SAS 在创建数据集时自动建立的 `_N_` 变量。在 DataFrame 中，一个或多个列的值可以用作索引，为行标签提供值，从而增强 `RangeIndex` 对象分配的默认整数值。正如您可以使用自动变量 `_N_` 返回 SAS 数据集观测值一样，DataFrame 的默认 `RangeIndex` 用于使用基于零的偏移量返回行。通过显式地从单个列或多个列的值设置 DataFrame 索引，除了使用 `RangeIndex` 对象返回行之外，您还可以使用这些列的值来返回行。



## 创建索引

当 DataFrame 被分配了一个索引后，仍然可以通过提供整数集合来访问行，也可以通过索引定义的行标签来访问行。清单 4-1 演示了使用 `ID` 列的 `set_index()` 方法。在此示例中，`ID` 列中的值为 DataFrame 的行提供了标签。

```
>>> import pandas as pd
>>> df = pd.DataFrame([['0071', 'Patton'  , 17,  27],
...                    ['1001', 'Joyner'  , 13,  22],
...                    ['0091', 'Williams', 111, 121],
...                    ['0110', 'Jurat'   , 51,  55]],
...          columns = ['ID',   'Name', 'Before', 'After'])
>>> print(df)
ID      Name  Before  After
0  0071    Patton      17     27
1  1001    Joyner      13     22
2  0091  Williams     111    121
3  0110     Jurat      51     55
>>> df.set_index('ID', inplace=True)
>>> print(df)
Name  Before  After
ID
0071    Patton      17     27
1001    Joyner      13     22
0091  Williams     111    121
0110     Jurat      51     55
清单 4-1
创建 DataFrame 索引
```

DataFrame `df` 是使用 `DataFrame()` 构造方法构建的。第一个 `print()` 函数返回所有行，这些行使用默认的 RangeIndex 对象进行标记，该对象从整数 0 开始标记行，直到轴（长度 –1）。语法

```
df.set_index('ID', inplace = True)
```

选择 `ID` 列作为索引，并执行由参数 `inplace = True` 指示的原地操作：`inplace = True` 会原地更新索引，而不是创建一个新的 DataFrame。`set_index()` 方法的默认值是 `inplace = False`。当 `inplace=` 参数为 `False` 时，必须将结果赋值给一个新的 DataFrame。例如，

```
df_idx = df.set_index('ID', inplace=False)
```

创建了以 `ID` 列作为索引的 `df_idx` DataFrame。原始的 `df` DataFrame 保持不变。

第二个 `print()` 函数展示了 DataFrame 的行如何用 `ID` 列中的值进行标记。创建和删除索引的开销很小，在单个 Python 程序中重复执行此操作并不罕见。

接下来，我们考虑对 DataFrame 进行子集选择。按行和/或列对数据进行子集选择是任何形式数据分析的基本任务。pandas DataFrame 提供了三种子集选择操作的选择。它们是：

1.  `[ ]` 运算符支持按列或按行进行选择。

2.  `loc()` 索引器使用行和列标签进行子集选择。列标签是列名，行标签通过索引分配（可以在创建 DataFrame 时使用 `index=` 参数，也可以使用 `set_index()` 方法）。如果没有显式分配索引，则默认使用基于整数的 RangeIndex 对象。如果没有为列分配名称，则 RangeIndex 对象会将第一列标记为 0，第二列标记为 1，依此类推。

3.  `iloc()` 索引器使用整数位置（从 0 到轴（长度 - 1））对行和列进行子集选择。即使定义了用户自定义索引或 MultiIndex，此方法仍然可用。MultiIndex 或分层索引将在本章后面讨论。

`loc()` 和 `iloc()` 索引器都接受布尔逻辑来执行复杂的子集选择。`[ ]` 运算符和 `iloc()` 索引器可以使用默认的 RangeIndex 对象访问行，即表示索引位置的整数值。`loc()` 索引器需要用户自定义索引来创建行标签才能运行。

所有三个索引器都返回一个 DataFrame。

## 按位置返回列

考虑清单 4-2。此示例使用单个 `print()` 函数构建 `i` DataFrame，以显示 DataFrame 的值、默认行索引和默认列索引。`'\n'` 语法插入一个新行以显示所需结果。

```
>>> i = pd.DataFrame([['Patton'   , 17,  27],
...                   ['Joyner'   , 13,  22],
...                   ['Williams' , 111, 121],
...                   ['Jurat'    , 51,  55],
...                   ['Aden'     , 71,  70]])
>>> print(i)
0    1    2
0    Patton   17   27
1    Joyner   13   22
2  Williams  111  121
3     Jurat   51   55
4      Aden   71   70
>>>
>>> print(' Row Index:   ',    i.index, '\n', 'Column Index:', i.columns)
Row Index:    RangeIndex(start=0, stop=5, step=1)
Column Index: RangeIndex(start=0, stop=3, step=1)
清单 4-2
DataFrame 默认索引
```

我们从使用 `[ ]` 运算符进行子集选择开始。请注意，DataFrame `i` 中的列和行都使用默认的 RangeIndex 作为它们的标签。

默认的 RangeIndex 用于使用整数选择行或列，以定位它们在索引中的位置。考虑清单 4-3。

```
>>> i[0]
0      Patton
1      Joyner
2    Williams
3       Jurat
4        Aden
清单 4-3
从 DataFrame 返回第 0 列
```

对 `[ ]` 运算符的调用返回 DataFrame `i` 的第一列（0）。在大多数情况下，DataFrame 的列会有标签来返回感兴趣的列。

`[ ]` 运算符也接受一个 Python 列名列表来返回。回想一下，Python 列表是一种可变的数据结构，用于保存一组项目。列表字面量写在方括号 `[ ]` 内，并使用逗号 (,) 表示列表中的多个项目。

考虑清单 4-4。提供给 `DataFrame()` 构造方法的每个值都是一个 Python 列表，而 `columns=` 参数传递了一个列表。

```
>>> df = pd.DataFrame([['I','North', 'Patton', 17, 27],
...                    ['I', 'South','Joyner', 13, 22],
...                    ['I', 'East', 'Williams', 111, 121],
...                    ['I', 'West', 'Jurat', 51, 55],
...                    ['II','North', 'Aden', 71, 70],
...                    ['II', 'South', 'Tanner', 113, 122],
...                    ['II', 'East', 'Jenkins', 99, 99],
...                    ['II', 'West', 'Milner', 15, 65],
...                    ['III','North', 'Chang', 69, 101],
...                    ['III', 'South','Gupta', 11, 22],
...                    ['III', 'East', 'Haskins', 45, 41],
...                    ['III', 'West', 'LeMay', 35, 69],
...                    ['III', 'West', 'LeMay', 35, 69]],
...                    columns=['District', 'Sector', 'Name', 'Before', 'After'])
>>>
>>> df[['Name', 'After']].head(4)
Name  After
0    Patton     27
1    Joyner     22
2  Williams    121
3     Jurat     55
清单 4-4
创建 df DataFrame
```

在此示例中，语法

```
df[['Name', 'After']].head(4)
```

是一个列子集选择操作，返回 `Name` 和 `After` 列。请注意，DataFrame 切片运算符内部的 Python 列表 `['Name', 'After']` 如何导致一对双括号 `[[ ]]`。外括号是 DataFrame `[ ]` 运算符的语法，而内括号包含字面值以形成列名的 Python 列表。

显然，使用列名列表而不是列整数索引位置列表是一种更方便的子集选择方法。

等效的 SAS 程序显示在清单 4-5 中。它将在本章的后续示例中使用。



```
4 data df;
5 length region $ 6
6        name $ 8
7        district $ 3;
8 infile cards dlm=',';
8 input district $
10       region $
11       name $
12       before
13       after;
14 list;
15 datalines;
RULE:      --+--1--+--2--+--3--+--4--+--5
16        I,   North, Patton,   17,  27
17        I,   South, Joyner,   13,  22
18        I,   East,  Williams, 111, 121
19        I,   West,  Jurat,    51,  55
20        II,  North, Aden,     71,  70
21        II,  South, Tanner,   113, 122
22        II,  East,  Jenkins,  99,  99
23        II,  West,  Milner,   15,  65
24        III, North, Chang,    69,  101
25        III, South, Gupta,    11,  22
26        III, East,  Haskins,  45,  41
27        III, West,  LeMay,    35,  69
28        III, West,  LeMay,    35,  69
NOTE: 数据集 WORK.DF 包含 13 个观测值和 5 个变量。
29 ;;;;
30 proc print data = df(obs=4);
31    var name after;
32 run;
NOTE: 从数据集 WORK.DF 中读取了 4 个观测值。
清单 4-5
创建 df SAS 数据集
```

`PROC PRINT with data=df(obs=4)` 的输出如图 4-1 所示。

![../images/440803_1_En_4_Chapter/440803_1_En_4_Fig1_HTML.jpg](img/440803_1_En_4_Fig1_HTML.jpg)

图 4-1

`PROC PRINT` 显示 df SAS 数据集的输出

## 按位置返回行

使用 `[ ]` 运算符进行 DataFrame 行切片（子集行）的通用语法是

```
df:[start : stop : step]
```

`start` 位置包含在输出中，而 `stop` 位置不包含在输出中。

例如，请参考清单 4-6。

```
>>> df[:3]
  District Sector      Name  Before  After
0        I  North    Patton      17     27
1        I  South    Joyner      13     22
2        I   East  Williams     111    121
清单 4-6
DataFrame 行切片，示例 1
```

此示例返回 `df` DataFrame 的前三行。起始位置为空值，默认为 `start` 位置零 (0)。冒号 (:) 后面的值表示 `stop` 位置，切片操作会处理到该行，但不包括该行。

清单 4-7 演示了从 `df` DataFrame 中每隔一行返回数据。

```
>>> df[::2]
  District Sector      Name  Before  After
0         I  North    Patton      17     27
2         I   East  Williams     111    121
4        II  North      Aden      71     70
6        II   East   Jenkins      99     99
8       III  North     Chang      69    101
10      III   East   Haskins      45     41
12      III   West     LeMay      35     69
清单 4-7
DataFrame 行切片，示例 2
```

`start` 和 `stop` 位置为空，导致切片 `df[::2]` 分别默认为 DataFrame 中的第一行和最后一行。`step` 位置的值为二 (2)，表示每隔一行返回数据。

相同的逻辑在清单 4-8 中展示。

```
4 data df1;
5    set df;
6    if mod(_n_, 2) ^= 0 then output;
7 run;
NOTE: 从数据集 WORK.DF 中读取了 13 个观测值。
NOTE: 数据集 WORK.DF1 包含 7 个观测值和 5 个变量。
清单 4-8
选择每隔一行
```

该示例创建了 df1 数据集，并使用子集 IF 语句对分配给每个观测值的自动 SAS `_N_` 变量执行模 2 除法。对偶数整数执行模 2 除法返回 0（零）。通过使用 IF 语句的不等式判断 `^= 0`，每个奇数 `_N_` 值（1, 3, 5 等）判断为真，并被写入输出 df1 数据集。

调用 `PROC PRINT` 显示的输出如图 4-2 所示。

![../images/440803_1_En_4_Chapter/440803_1_En_4_Fig2_HTML.jpg](img/440803_1_En_4_Fig2_HTML.jpg)

图 4-2

“选择每隔一行”的输出

## 按标签返回行和列

`loc()` 索引器是一种主要使用标签返回行和列的方法。`loc()` 允许的输入包括：

*   单个标签，例如 12 或 `'Name'`。请注意，12 被解释为行标签，而不是索引上的整数位置。
*   标签的 Python 列表 `['A', 'B', 'C']`。
*   带有标签 `'a' : 'z'` 的切片对象。当 `start`（本例中为 `'a'`）和 `stop`（`'z'`）存在于索引中时，它们都会被包含在内。
*   条件判断。

下面将演示每种方法。

到目前为止，`df` DataFrame 的索引依赖于默认的 `RangeIndex` 对象，通过索引上的整数位置返回行。为了按标签从 `df` DataFrame 中检索行，将 `Name` 列设置为 DataFrame 的索引。此操作将 `Name` 列的值分配为 DataFrame 行的标签。换句话说，DataFrame 索引将列值作为标签映射到行上。

`set_index()` 方法的语法和默认值是：

```
df.set_index(keys, drop=True, append=False, inplace=False, verify_integrity=False)
```

清单 4-9 演示了为现有 DataFrame 定义索引。

```
>>> print(df)
  District Sector      Name  Before  After
0         I  North    Patton      17     27
1         I  South    Joyner      13     22
2         I   East  Williams     111    121
3         I   West     Jurat      51     55
4        II  North      Aden      71     70
5        II  South    Tanner     113    122
6        II   East   Jenkins      99     99
7        II   West    Milner      15     65
8       III  North     Chang      69    101
9       III  South     Gupta      11     22
10      III   East   Haskins      45     41
11      III   West     LeMay      35     69
12      III   West     LeMay      35     69
>>> print(df.index)
RangeIndex(start=0, stop=13, step=1)
>>>
>>> df.set_index('Name', inplace = True, drop = True)
>>> print(df.head(4))
         District Sector  Before  After
Name
Patton          I  North      17     27
Joyner          I  South      13     22
Williams        I   East     111    121
Jurat           I   West      51     55
>>> print(df.index)
Index(['Patton', 'Joyner', 'Williams', 'Jurat', 'Aden', 'Tanner', 'Jenkins','Milner', 'Chang', 'Gupta', 'Haskins', 'LeMay', 'LeMay'],
dtype='object', name="Name")
清单 4-9
向 DataFrame 添加索引
```

在此示例中，第一个 `print()` 函数显示 `df` DataFrame 中的所有行。语法

```
print(df.index)
```

返回当前用于行的默认 `RangeIndex`，其整数值介于 0 和 13 之间。语法

```
df.set_index('Name', inplace=True, drop=True)
```

选择 `Name` 列标签的值作为行标签。参数 `inplace=True` 就地更新 `df` DataFrame，参数 `drop=True` 从 DataFrame 中删除 `Name` 列。

有了这个定义的索引，`loc()` 索引器使用 `Name` 列的值来返回行，而不是使用行位置。

注意第三个 `print()` 函数如何将 `Name` 列的值显示为输出最左侧列中的行标签。语法

```
print(df.index)
```

将索引值作为 Python 列表返回。索引可能包含非唯一值，我们通过此示例进行说明。某些 DataFrame 操作要求索引键按排序顺序排列，而其他操作可能要求唯一值。我们将在第 5 章“数据管理”中详细介绍排序。第 7 章“日期和时间”涵盖了唯一索引值的详细信息。

将索引作为行标签就位后，我们可以使用 `loc()` 索引器对行进行切片。同样，由于列具有标签（即名称），因此也可以使用 `loc()` 索引器对列进行切片。

`loc()` 索引器的语法是：

```
df.loc[row selection, column selection]
```



行选择在前，用逗号（,）分隔，后跟列选择。对于行和列的选择，都使用冒号（:）来指定范围。请参考代码清单 4-10。

```
>>> df.loc['Patton': 'Aden', ]
District Sector  Before  After
Name
Patton          I  North      17     27
Joyner          I  South      13     22
Williams        I   East     111    121
Jurat           I   West      51     55
Aden           II  North      71     70
Listing 4-10
返回行切片
```

此示例对行进行切片，范围从标签为 `'Patton'` 的行开始，到标签为 `'Aden'` 的行结束（包含两端）。逗号（,）后面的列选择器为空值，表示选择所有列。也可以通过显式指定列选择器来返回相同的 DataFrame，语法如下：

```
df.loc['Patton' : 'Aden', 'District' : 'After']
```

代码清单 4-11 演示了向行选择器提供一个标签，然后向列选择器提供一个 Python 标签列表。

```
>>> df.loc['LeMay', ['Before','After']]
Before  After
Name
LeMay      35     69
LeMay      35     69
Listing 4-11
返回行和列切片

```

请注意行标签并非唯一。

### 条件语句

代码清单 4-12 演示了如何基于布尔比较返回行和列。

```
>>> df.loc[(df['Sector'] == 'West') & (df['Before'] > 20)]
District Sector  Before  After
Name
Jurat        I   West      51     55
LeMay      III   West      35     69
LeMay      III   West      35     69
Listing 4-12
按条件返回行
```

布尔比较用括号 `( )` 括起来，并使用第 2 章“Python 类型与格式化”中表 2-2 列出的任意比较运算符。在此示例中，布尔比较包含两个谓词：第一个是 `(df['Sector'] == 'West')`，第二个是 `(df['Before'] > 20)`。布尔运算符 `&`（与）连接这两个谓词，因此两者都必须返回 `True` 才能满足行选择条件。

请注意代码清单 4-11 和代码清单 4-12 之间的语法差异。前者基于标签对行进行切片。后者使用 `df['Sector']` 和 `df['Before']` 来指定条件表达式中的列名。

假设我们想根据 `Name` 列值的最后一个字母是否为 'r' 来筛选行的子集。代码清单 4-13 将 `loc()` 索引器与 `.str.endswith` 属性结合使用来满足此需求。

```
df.loc[df['Name'].str.endswith("r"), ['District', 'Sector']]
KeyError: 'the label [Name] is not in the [index]'
Listing 4-13
使用字符串操作按条件返回行
```

不幸的是，此示例引发了 `KeyError`，因为在代码清单 4-9 中最初创建 `df.index` 时，`Name` 列已被删除。请注意，此处的错误消息已被截断。解决此 `KeyError` 的一种方法是使用代码清单 4-14 中所示的 `reset_index()` 函数“恢复”`Name` 列。

```
>>> df.reset_index(inplace = True)
>>> df.loc[df['Name'].str.endswith("r"), ['Name', 'Before', 'After']]
Name  Before  After
1  Joyner      13     22
5  Tanner     113    122
7  Milner      15     65
Listing 4-14
删除 DataFrame 索引
```

在此示例中，语法

```
df.reset_index(inplace = True)
```

调用 `reset_index()` 方法来“删除”索引，并将 `Name` 列恢复为 `df` DataFrame 中的一列。`inplace = True` 参数表示就地执行操作。程序中的第二行将 `.str.endswith("r")` 属性链接到 `Name` 列，对于序列中最后一个字母为 'r' 的任何值，返回 `True`。

此示例的目的仅仅是说明如何使用 `reset_index()` 方法重置索引。对于代码清单 4-13 中演示的 `KeyError`，更 Pythonic 的解决方法是：

```
df.loc[df.index.str.endswith('r'), ['District', 'Sector']]
```

对应的 SAS 程序如代码清单 4-15 所示。

```
4  proc sql;
5    select name
6           ,before
7           ,after
8    from df
9    where substr(reverse(trim(name)),1,1) = 'r';
10 quit;
Listing 4-15
使用字符串操作按条件返回观测
```

`WHERE` 子句中的嵌套函数由内向外执行：

1.  调用 `TRIM` 函数去除尾部空格
2.  调用 `REVERSE` 函数反转变量 `name` 中的字母
3.  调用 `SUBSTR`（等号左侧）函数测试第一个字母是否为 'r'

图 4-3 显示了 `PROC SQL` 的输出。

![../images/440803_1_En_4_Chapter/440803_1_En_4_Fig3_HTML.jpg](img/440803_1_En_4_Fig3_HTML.jpg)

图 4-3

姓氏以 'r' 结尾

另一种条件测试的方法是将 `loc()` 索引器与 `isin` 属性结合使用。`isin` 属性返回一个布尔值，指示 DataFrame 列中的元素是否包含在 Python 值列表中。例如，请参考代码清单 4-16。

```
>>> df.set_index('Name', inplace=True)
>>> df.loc[df['Sector'].isin(['North', 'South'])]
District Sector  Before  After
Name
Patton        I  North      17     27
Joyner        I  South      13     22
Aden         II  North      71     70
Tanner       II  South     113    122
Chang       III  North      69    101
Gupta       III  South      11     22
Listing 4-16
使用 isin 值列表选择行
```

由于索引在代码清单 4-14 中被“删除”，因此这里再次设置索引，这次使用语法：

```
df.set_index('Name', inplace=True)
```

以便能够使用 `loc()` 索引器通过标签进行切片。

代码清单 4-17 演示了使用 `IN` 运算符实现相同的功能。`IN` 运算符通过包含与 `sector` 变量值匹配的列表中的值来执行隐式真值测试。`IN` 运算符在数据步中的 `IF` 语句中也有效。图 4-4 显示了筛选后的行子集。

![../images/440803_1_En_4_Chapter/440803_1_En_4_Fig4_HTML.jpg](img/440803_1_En_4_Fig4_HTML.jpg)

图 4-4

IN 运算符结果

```
4 proc sql;
5   select *
6   from df
7 where sector in ('North', 'South');
8 quit;
Listing 4-17
SAS IN 运算符
```



### 更新

`loc()` 索引器可以更新或设置值（这是 pandas 文档中使用的术语）。请参考清单 4-18。

```
>>> df.loc[['Patton', 'Jurat', 'Gupta'], 'After']
Name
Patton    27
Jurat     55
Gupta     22
Name: After, dtype: int64
>>> df.loc[['Patton', 'Jurat', 'Gupta'], ['After']] = 100
>>> df.loc[['Patton', 'Jurat', 'Gupta'], 'After']
Name
Patton    100
Jurat     100
Gupta     100
Name: After dtype: int64
清单 4-18
设置与标签列表匹配的值
```

第一次调用 `loc()` 索引器时，提供了一个包含三个个体的 `Name` 标签的 Python 列表及其对应的 `After` 值，并返回一个 Series。回想一下，Series 类似于单个 DataFrame 列。第二次调用 `loc()` 索引器时，为 Python 列表中的每个标签设置（更新）了 `After` 列。

```
['Patton', 'Jurat', 'Gupta']
```

SAS 中的对应操作如清单 4-19 所示。

```
4  data df;
5      set df;
6  if _n_ = 1 then put
7     'Name     After';
8  if name in ('Patton', 'Jurat', 'Gupta') then do;
9     after = 100;
10     put @1 name @10 after;
11     end;
12  run;
清单 4-19
IN 运算符条件选择行
```

输出：

```
Name     After
Patton   100
Jurat    100
Gupta    100
NOTE: There were 13 observations read from the dataset WORK.DF.
NOTE: The dataset WORK.DF has 13 observations and 5 variables.
```

此示例使用 `IN` 运算符配合 `IF/THEN DO/END` 块，有条件地更新 `After` 变量。

为整个 DataFrame 列设置值的方法如清单 4-20 所示。

```
>>> df.loc[: , 'After'] = 100
>>> print(df.head(5))
District Sector  Before  After
Name
Patton          I  North      17    100
Joyner          I  South      13    100
Williams        I   East     111    100
Jurat           I   West      51    100
Aden           II  North      71    100
清单 4-20
为列设置值
```

调用 `loc()` 索引器时，由于未提供起始和停止值（由冒号 `:` 表示），因此会切片 `df` DataFrame 中的所有行。列切片 `After` 被设置为 100。

## 按位置返回行和列

`iloc()` 索引器使用整数位置（从 0 到轴长度减 1）来切片行和列。`iloc()` 允许的输入包括：

*   一个整数，例如 12。
*   一个整数 Python 列表，例如 `[4, 2, 22]`。
*   一个整数切片对象，例如 `2 : 22`。起始位置（本例中为 2）是包含的，停止位置 22 是不包含的。

`iloc()` 索引器的停止位置是不包含的，即不包括在内。这与 `loc()` 索引器（包含停止位置）形成对比。

`iloc()` 索引器的语法是：

```
df.iloc[行选择, 列选择]
```

逗号 `,` 用于分隔行切片和列切片的请求。冒号 `:` 用于请求一个范围的项目。如果缺少列选择器或行选择器，则分别隐式请求所有列或所有行。

这些特性在介绍 `iloc()` 索引器的清单 4-21 中进行了说明。

```
>>> df.iloc[[0, -1]]
District Sector    Name  Before  After
Name
Patton        I  North  Patton      17    100
LeMay       III   West   LeMay      35     69
清单 4-21
返回 df 的第一行和最后一行
```

在此示例中，一个基于行位置的 Python 列表被传递给 `iloc()` 索引器。行 0 是 `df` DataFrame 的第一行，行 -1 是最后一行。

SAS 中的相同逻辑如清单 4-22 所示。

```
4  data df1;
5    set df end = last;

7  if name in ('Patton', 'Jurat', 'Gupta') then after = 100;
8  if _n_  = 1 then output;
9  if last = 1 then output;
10 run;
NOTE: There were 12 observations read from the dataset WORK.DF.
NOTE: The dataset WORK.DF1 has 2 observations and 5 variables.
11 proc print data = df1 noobs;
12 run;
清单 4-22
返回第一个和最后一个观测值
```

输入数据集 `df` 使用 `END=` 数据集选项来检测读取 `df` 数据集时的最后一个观测值。`END=` 数据集选项将一个变量的值初始化为 0，并在读取到最后一个观测值时将其设置为 1。使用子集化 `IF` 语句将第一个和最后一个观测值输出到输出数据集 `df1`。输出数据集如图 4-5 所示。`PROC PRINT` 的 `NOOBS` 选项禁止显示自动 SAS 变量 `_N_` 中包含的 SAS 观测编号。

![../images/440803_1_En_4_Chapter/440803_1_En_4_Fig5_HTML.jpg](img/440803_1_En_4_Fig5_HTML.jpg)

图 4-5

第一个和最后一个观测值

`iloc()` 索引器可以接受整数 Python 列表以及切片对象来定义行和列的选择。清单 4-23 演示了如何组合这些选择器。

```
>>> df.reset_index(inplace = True)
>>> df.iloc[[2, 10, 12], :2]
Name District
2   Williams        I
10   Haskins      III
12     LeMay      III
清单 4-23
使用列表和切片对象的 iloc()
```

虽然可以在索引预设的情况下调用 `iloc()` 索引器，但为了理解其效果，我们使用以下代码删除了 `Name` 索引：

```
df.reset_index(inplace = True)
```

行选择器使用一个整数 Python 列表选择第 2、10 和 12 行，后跟一个逗号 `,` 来定义列切片器。列切片器 `0:2` 选择两列（第 0 列和第 1 列）。请记住，对于 `iloc()` 索引器，用作行和列值切片器的 `stop` 值会一直取到但不包括该 `stop` 值。

选择 DataFrame 中前三列和所有行的语法是：

```
df.iloc[ : , :3]
```

如果列切片器的停止位置超过了 DataFrame 中的列数，则返回所有列。

`iloc()` 索引器接受值 -1 来表示序列中的最后一个对象，-2 表示倒数第二个，依此类推。清单 4-24 演示了此特性。

```
>>> df.iloc[-1, -1]

清单 4-24
返回最后一行的最后一列
```

此示例返回 DataFrame df 中最后一行的最后一列。



## 多重索引

到目前为止，索引的使用涉及用单个列来标记 DataFrame 的行。请参见代码清单 4-9 作为示例。本节将介绍多重索引，也称为分层索引。通常，用于分析的数据是在细节层面捕获的。作为探索性分析的一部分，多重索引 DataFrame 提供了一种有用的多维数据“视图”。

这些操作是通过 pandas 的 `MultiIndex` 对象来`完成`的。简单来说，多重索引允许在单个索引中包含多个索引层级。高维数据可以用一维的 Series 或二维的 DataFrame 来表示。

在 DataFrame 中，行和列都可以拥有使用 MultiIndex 对象定义的多个索引层级。

在本章后面，我们将看到多重索引在“透视”DataFrame 方面的好处，这与 Excel 电子表格的透视方式非常相似。我们还将讨论“堆叠”数据作为“展平”DataFrame 的一种手段，以及“取消堆叠”来执行反向操作。

首先，请参考代码清单 4-25。该示例为 `df` DataFrame 的列创建了一个分层索引。

```
>>> import pandas as pd
>>> import numpy as np
>>> pd.options.display.float_format = '{:,.2f}'.format
>>> cols = pd.MultiIndex.from_tuples([ (x,y) for x in ['Test1','Test2','Test3'] for y in ['Pre','Post']])
>>>
>>> nl = '\n'
>>> np.random.seed(98765)
>>> df = pd.DataFrame(np.random.randn(2,6),index = ['Row 1','Row 2'],columns = cols)
>>>
>>> print(nl,
...       df)
Test1      Test2       Test3
Pre Post   Pre  Post   Pre  Post
Row 1 -0.65 0.85  1.08 -1.79  0.94 -0.76
Row 2  0.72 1.02  0.97 -0.04 -0.07  0.81
代码清单 4-25
多重索引详情，第 1 部分
```

为了控制输出，`options.display.float_format=` 将浮点数显示为小数点后两位。定义 MultiIndex 有几种不同的构造方法。此示例使用 `MultiIndex.from_tuples()` 为 DataFrame 的列定义分层索引。

Python 元组是一种类似于列表的数据结构，用于保存不同类型的项，例如字符串、整数、浮点数等。与列表不同，元组是不可变的，并使用一对圆括号 `( )` 定义。在此示例中，`for` 循环是创建字符串以填充元组的快捷方式。如果不使用 `for` 循环，语法如下：

```
pd.MultiIndex.from_tuples([('Test1', 'Pre'), ('Test1', 'Post'), ('Test2', 'Pre'), ('Test2', 'Post'), ('Test3', 'Pre'), ('Test3', 'Post')])
```

此示例中的 `df` DataFrame 使用 `DataFrame()` 构造函数，通过 `index=['Row 1','Row 2']` 分配行标签，并通过 `columns = col` 创建多重索引或分层列。

在构建了具有分层列和行标签的 `df` DataFrame 之后，让我们通过代码清单 4-26 仔细检查其组成部分。

```
>>> print(nl,
...       'Index:      '  , df.index,
...   nl              ,
...       'Columns:    '  , df.columns,
...   nl              ,
...       'Col Level 1:'  , df.columns.levels[0],
...   nl              ,
...       'Col Level 2:'  , df.columns.levels[1])
Index:       Index(['Row 1', 'Row 2'], dtype="object")
Columns:     MultiIndex(levels=[['Test1', 'Test2', 'Test3'], ['Post', 'Pre']],
codes=[[0, 0, 1, 1, 2, 2], [1, 0, 1, 0, 1, 0]])
Col Level 1: Index(['Test1', 'Test2', 'Test3'], dtype="object")
Col Level 2: Index(['Post', 'Pre'], dtype="object")
代码清单 4-26
多重索引详情，第 2 部分
```

从索引开始。回想一下，pandas 索引只是一种为行分配标签的方法。在此示例中，`df.index` 返回行标签 `'Row1'` 和 `'Row2'`。

语句 `df.columns` 返回 DataFrame 的列标签。在这种情况下，它是一个 Python 列表的列表，其中包含分配给列的多重索引的唯一层级。这些标签返回一个 Python 列表的列表，引用索引上的这些层级。

此 `df` DataFrame 的 MultiIndex 有两个层级。语句

```
df.columns.levels[0]
```

返回一个 Python 列表，其中包含分层索引最外层使用的列标签。语句 `df.columns.levels[1]` 返回分层索引的最内层。无论是分配给 DataFrame 的行还是列，分层索引都可以有任意数量的层级。

为了进一步理解多重索引，我们构建一个更复杂的 DataFrame。代码清单 4-27 演示了 DataFrame 的行和列的分层索引。列的多重索引深度为 2，以 `Area` 和 `When` 作为层级。行的第二个分层索引深度也为 2，以 `Year` 和 `Month` 值作为层级。`tickets` DataFrame 保存交通违章罚单的值。

由于我们的目标是理解分层索引，因此创建 tickets DataFrame 的 Python 代码的解释见本书末尾的附录 A。请注意，必须执行附录 A 中的脚本，作为本节示例的一部分。

```
>>> import pandas as pd
>>> import numpy as np
>>> np.random.seed(654321)
>>> idx = pd.MultiIndex.from_product([[2015, 2016, 2017, 2018],
...                          [1, 2, 3]],
...                  names = ['Year', 'Month'])
>>> columns=pd.MultiIndex.from_product([['City' , 'Suburbs', 'Rural'],
...                          ['Day' , 'Night']],
...                  names = ['Area', 'When'])
>>>
>>> data = np.round(np.random.randn(12, 6),2)
>>> data = abs(np.floor_divide(data[:] * 100, 5))
>>>
>>> tickets = pd.DataFrame(data, index=idx, columns = columns).sort_index().sort_index(axis=1)
>>> print(tickets)
Area        City       Rural       Suburbs
When         Day Night   Day Night     Day Night
Year Month
2015 1      15.0  18.0   9.0   3.0     3.0   3.0
2      11.0  18.0   3.0  30.0    42.0  15.0
3       5.0  54.0   7.0   6.0    14.0  18.0
2016 1      11.0  17.0   1.0   0.0    11.0  26.0
2       7.0  23.0   3.0   5.0    19.0   2.0
3       9.0  17.0  31.0  48.0     2.0  17.0
2017 1      21.0   5.0  22.0  10.0    12.0   2.0
2       5.0  33.0  19.0   2.0     7.0  10.0
3      31.0  12.0  19.0  17.0    14.0   2.0
2018 1      25.0  10.0   8.0   4.0    20.0  15.0
2      35.0  14.0   9.0  14.0    10.0   1.0
3       3.0  32.0  33.0  21.0    24.0   6.0
代码清单 4-27
创建 tickets DataFrame
```

注意代码清单 4-27 中 `print` 函数的输出。结果显示分层列 `Area` 为外层，`When` 为内层。同样，分层行索引中，`Year` 是外层，`Month` 是内层。

`print(tickets.index)` 语句返回分配给行的 MultiIndex 层级和标签。要对 DataFrame 的行进行子集选择，我们引用

```
[2015, 2016, 2017, 2018]
```

作为 MultiIndex 的外层来表示 `Year`，并引用

```
[1, 2, 3]
```

作为 MultiIndex 的内层来表示 `Month`，以构成行切片。

类似地，要对列进行子集选择，我们引用

```
['City', 'Rural', 'Suburbs']
```

作为 MultiIndex 的外层来表示 `Area`，并引用

```
['Day', 'Night']
```

作为 MultiIndex 的内层来表示 `When`，以构成列切片。

行切片和列切片共同决定了 DataFrame 的子集。

代码清单 4-28 使用 `PROC TABULATE` 生成了类似的 `tickets` SAS 数据集，其输出形状与 `tickets` DataFrame 相似。由于 Python 代码和 SAS 代码调用了不同的随机数生成器，因此创建的值虽然相似，但在 DataFrame 和 SAS 数据集之间有所不同。



```
4  data tickets;
5  length Area $ 7
6         When $  9;
7  call streaminit(123456);
8  do year = 2015, 2016, 2017, 2018;
9    do month = 1, 2, 3;
10        do area = 'City', 'Rural', 'Suburbs';
11           do when = 'Day', 'Night';
12              tickets = abs(int((rand('Normal')*100)/5));
13              output;
14         end;
15        end;
16     end;
17  end;
NOTE: 数据集 WORK.TICKETS 包含 72 个观测值和 5 个变量。
18 proc tabulate;
19    var tickets;;
20    class area when year month;
21          table year * month ,
22                area=' ' * when=' ' * sum=' ' * tickets=' ';
23  run;
列表 4-28
来自 PROC TABULATE 的票务数据集
```

数据步使用嵌套的 `DO/END` 块生成分类变量 `area`、`when`、`year` 和 `month`。`tickets` 变量通过从内到外工作的嵌套函数创建：

1.  `RAND` 函数从正态分布随机数生成器中抽取数值。这些数值随后乘以 100，乘积再除以 5。

2.  `INT` 函数返回数值的整数部分。

3.  `ABS` 函数返回绝对值。

图 4-6 展示了 `TABLE` 语句的语法

```
table year * month ,
area=' ' * when=' ' * sum=' ' * tickets=' ';
```

该语法构建了这一特定的输出。

行维度将 `month` 变量与 `year` 变量进行交叉（*）。列维度将 `tickets` 的值与 `area` 变量进行交叉（*），而 `area` 变量又与 `when` 变量进行交叉（*），并且它们一起与 `tickets` 变量的求和值进行交叉。

![../images/440803_1_En_4_Chapter/440803_1_En_4_Fig6_HTML.jpg](img/440803_1_En_4_Fig6_HTML.jpg)

图 4-6

PROC TABULATE 输出

### 使用多重索引进行基本子集操作

由于 `tickets` DataFrame 的行和列具有分层索引，我们可以应用一系列方法进行子集选择，以及应用基于条件的逻辑作为过滤标准。

分层索引的一个重要特性是能够通过标识数据中子组的“部分”标签来选择数据。部分选择会使用类似于常规 DataFrame 的行和列切片方法，从结果中“删除”分层索引的层级。

请参考列表 4-29。

```
>>> tickets['Rural']
When         Day  Night
Year Month
2015 1       9.0    3.0
2       3.0   30.0
3       7.0    6.0
2016 1       1.0    0.0
2       3.0    5.0
3      31.0   48.0
2017 1      22.0   10.0
2      19.0    2.0
3      19.0   17.0
2018 1       8.0    4.0
2       9.0   14.0
3      33.0   21.0
列表 4-29
使用多重索引识别子组，示例 1
```

在此示例中，`[ ]` 运算符从 `Rural` 层级返回 `tickets` DataFrame 的一个子集。在这种情况下，`Rural` 指定了列分层索引外层三个值中的一个。由于没有显式的行选择，因此返回所有行。

列表 4-30 回答了这个问题：每个月在城市夜间发出了多少张罚单？

```
>>> tickets['City', 'Night']
Year  Month
2015  1        18.0
2        18.0
3        54.0
2016  1        17.0
2        23.0
3        17.0
2017  1         5.0
2        33.0
3        12.0
2018  1        10.0
2        14.0
3        32.0
列表 4-30
使用多重索引识别子组，示例 2
```

此示例说明了使用列多重索引的两个层级进行选择。`City` 来自分层索引的最外层，`Night` 来自最内层。

回想一下，大多数子集选择和切片操作都会返回一个 DataFrame。列表 4-31 说明了如何创建一个新的 DataFrame。在此示例中，`sum()` 函数应用于 `tickets` DataFrame 的元素，返回按年份计算的所有罚单总和。这些求和值创建了新的 DataFrame `sum_tickets`。

```
>>> sum_tickets = tickets.sum(level = 'Year')
>>> print(sum_tickets)
Area   City        Rural      Suburbs
When   Day  Night  Day  Night Day  Night
Year
2015  31.0  90.0  19.0  39.0  59.0  36.0
2016  27.0  57.0  35.0  53.0  32.0  45.0
2017  57.0  50.0  60.0  29.0  33.0  14.0
2018  63.0  56.0  50.0  39.0  54.0  22.0
列表 4-31
将罚单求和到新的 DataFrame
```

使用 `axis = 1` 参数，通过以下语法沿列应用 `sum()` 函数：

```
sum_tickets2 = tickets.sum(level = 'Area', axis=1)
```

列表 4-32 说明了如何使用 PROC TABULATE 生成与列表 4-29 相同的报告，以及使用 `ODS OUTPUT TABLE=` 创建 `sum_tickets` 数据集。

```
4 ods output
5     table = sum_tickets (keep = area
6                                  when
7                                  year
8                                  tickets_sum);
9 proc tabulate data=tickets;
10    var tickets;
11    class area when year;
12          table year,
13          area=' ' * when=' ' * sum=' ' * tickets=' ';run;
NOTE: 数据集 WORK.SUM_TICKETS 包含 24 个观测值和 4 个变量。
NOTE: 从数据集 WORK.TICKETS 中读取了 72 个观测值。
14 ods output close;
15 proc print data = sum_tickets;
16 run;
NOTE: 从数据集 WORK.SUM_TICKETS 中读取了 24 个观测值。
列表 4-32
PROC TABULATE 报告和新数据集
```

`PROC TABULATE` 的默认统计量是求和，并通过 `VAR` 语句应用于变量 `tickets`。`TABLE` 语句将输出排列得类似于列表 4-30 中的输出。PROC TABULATE 的输出如图 4-7 所示。

![../images/440803_1_En_4_Chapter/440803_1_En_4_Fig7_HTML.jpg](img/440803_1_En_4_Fig7_HTML.jpg)

图 4-7

使用 PROC TABULATE 对罚单求和

为了创建输出数据集 `sum_tickets`，使用以下语法：

```
ods output
table = sum_tickets (keep = area
when
year
tickets_sum);
```

这将打开 ODS 目标 `sum_tickets`，作为一个带有 `KEEP` 变量列表的输出 SAS 数据集。这种汇总方法是调用 `PROC SUMMARY/MEANS` 或 `PROC SQL` 的替代方案。

列表 4-33 说明了生成相同“汇总”或摘要数据集的更传统方法。

```
4  proc summary data = tickets
5               nway
6               noprint;
7     class area
8           when
9           year;
10     output out=sum_tickets(keep=area when year tickets_sum)
11            sum(tickets)=tickets_sum;
NOTE: 从数据集 WORK.TICKETS 中读取了 72 个观测值。
NOTE: 数据集 WORK.SUM_TICKETS 包含 24 个观测值和 4 个变量。
列表 4-33
使用 PROC SUMMARY 汇总 tickets 数据集
```

`NWAY` 选项请求对 `CLASS` 语句中列出的变量值的所有层级组合进行组合。然后，`SUM(tickets)=tickets_sum` 选项对每个 `NWAY` 交叉组合的罚单数量进行求和。



### 使用多重索引进行高级索引

在本章前面部分，我们详细介绍了使用 `loc()` 索引器对带索引的 DataFrame 进行行和列的切片操作。请参阅本章中的“按标签返回行和列”一节。使用 `loc()` 索引器对行和列进行切片，同样可以应用于具有多重索引的 DataFrame，其语法类似。`loc()` 索引器支持使用布尔逻辑作为筛选条件。

`loc()` 索引器允许使用分层索引的行和/或列进行部分切片。首先，返回清单 4-34 所示的 DataFrame 及其索引和列信息。

```
>>> print(tickets.index)
MultiIndex(levels=[[2015, 2016, 2017, 2018], [1, 2, 3]],
codes=[[0, 0, 0, 1, 1, 1, 2, 2, 2, 3, 3, 3], [0, 1, 2, 0, 1, 2, 0, 1, 2, 0, 1, 2]],
names=['Year', 'Month'])
>>> print(tickets.columns)
MultiIndex(levels=[['City', 'Rural', 'Suburbs'], ['Day', 'Night']],
codes=[[0, 0, 1, 1, 2, 2], [0, 1, 0, 1, 0, 1]],
names=['Area', 'When'])
Listing 4-34
返回票务索引和列层级
```

`loc()` 索引器接受切片器作为参数，以确定感兴趣的 DataFrame 子集。考虑清单 4-35，它演示了如何返回 2018 年的所有行。

```
>>> tickets.loc[2018]
Area   City       Rural       Suburbs
When    Day Night   Day Night     Day Night
Month
1      25.0  10.0   8.0   4.0    20.0  15.0
2      35.0  14.0   9.0  14.0    10.0   1.0
3       3.0  32.0  33.0  21.0    24.0   6.0
Listing 4-35
年份切片 2018
```

在这个例子中，行被切片，只返回那些多重索引中 `Year` 层级等于 `2018` 的行。由于没有提供列切片器，因此返回所有列。

我们可以对 `Year` 层级切片 `2018`，并对 `Month` 层级切片 `3`，如清单 4-36 所示。

```
>>> tickets.loc[2018, 3, :]
Area       City       Rural       Suburbs
When        Day Night   Day Night     Day Night
Year Month
2018 3      3.0  32.0  33.0  21.0    24.0   6.0
Listing 4-36
切片年份 2018 和月份 3
```

在这个例子中，层级 `2018` 表示外层行切片，`3` 表示内层行切片。这个子集通过返回每年中第 3 个月的数据来设置 DataFrame。列切片位于第二个逗号之后。同样，由于没有提供列切片（用冒号 `:` 表示），因此返回所有列。

#### 对行和列进行切片

考虑清单 4-37。在这个例子中，我们希望返回每年中的第三个月。根据我们目前学到的关于行和列切片的知识，很自然地会认为以下语句

```
tickets.loc[(:,3),:]
```

是合适的语法。然而，这种语法会引发错误，因为在元组构造器内部使用冒号是非法的。回想一下，元组是由圆括号括起来的不可变序列。为了方便，Python 内置的 `slice(None)` 函数可以选择某个层级的所有内容。在这个例子中，我们希望返回所有年份中月份层级为 `3` 的数据。

```
>>> tickets.loc[(slice(None), 3), :]
Area        City       Rural       Suburbs
When         Day Night   Day Night     Day Night
Year Month
2015 3       5.0  54.0   7.0   6.0    14.0  18.0
2016 3       9.0  17.0  31.0  48.0     2.0  17.0
2017 3      31.0  12.0  19.0  17.0    14.0   2.0
2018 3       3.0  32.0  33.0  21.0    24.0   6.0
Listing 4-37
切片所有年份的第 3 个月
```

语法 `slice(None)` 是 `Year` 列的切片器，它包含给定层级的所有值，在本例中为 `2015` 到 `2018`，后面跟着 `3` 来指定月份层级。由于没有提供列切片器，因此返回所有列。

请求相同子集的另一种方式是

```
tickets.loc[(slice(None), slice(3,3)), :]
```

考虑请求所有年份以及月份 `2` 和 `3` 作为行切片器，如清单 4-38 所示。

```
>>> tickets.loc[(slice(None), slice(2,3)), :]
Area        City       Rural       Suburbs
When         Day Night   Day Night     Day Night
Year Month
2015 2      11.0  18.0   3.0  30.0    42.0  15.0
3       5.0  54.0   7.0   6.0    14.0  18.0
2016 2       7.0  23.0   3.0   5.0    19.0   2.0
3       9.0  17.0  31.0  48.0     2.0  17.0
2017 2       5.0  33.0  19.0   2.0     7.0  10.0
3      31.0  12.0  19.0  17.0    14.0   2.0
2018 2      35.0  14.0   9.0  14.0    10.0   1.0
3       3.0  32.0  33.0  21.0    24.0   6.0
Listing 4-38
切片所有年份的第 2 和第 3 个月

或者，使用以下语法也能达到相同的结果：

```
idx_obj = ((slice(None), slice(2,3)), slice(None))
tickets.loc[idx_obj]
```

这种语法有助于进一步理解切片操作的具体执行方式。第一个 `slice(None)` 请求外层行标签（年份 2015 到 2018）的所有行。`slice(2,3)` 返回内层行标签（月份 2 和 3）。最后一个 `slice(None)` 请求所有列，即外层列 `Area` 和内层列 `When`。

然而，很快我们就会发现，为 `loc()` 索引器提供一组元组作为切片器会变得困难。幸运的是，pandas 提供了 `IndexSlice` 对象来处理这种情况。

考虑清单 4-39 作为清单 4-38 的替代方案。

```
>>> idx = pd.IndexSlice
>>> tickets.loc[idx[2015:2018, 2:3], :]
>>>
Area        City       Rural       Suburbs
When         Day Night   Day Night     Day Night
Year Month
2015 2      11.0  18.0   3.0  30.0    42.0  15.0
3       5.0  54.0   7.0   6.0    14.0  18.0
2016 2       7.0  23.0   3.0   5.0    19.0   2.0
3       9.0  17.0  31.0  48.0     2.0  17.0
2017 2       5.0  33.0  19.0   2.0     7.0  10.0
3      31.0  12.0  19.0  17.0    14.0   2.0
2018 2      35.0  14.0   9.0  14.0    10.0   1.0
3       3.0  32.0  33.0  21.0    24.0   6.0
Listing 4-39
IndexSlice 对象
```

`IndexSlice` 对象为对多重索引的行和列进行切片操作提供了更自然的语法。在这个例子中，切片

```
tickets.loc[idx[2015:2018, 2:3], :]
```

返回行的多重索引外层级别中从 `2015` 到 `2018`（包含）的年份，以及内层级别中月份 `2` 和 `3`（包含）。冒号 (`:`) 指定了这些行标签的起始和结束位置。行切片器后面跟着一个逗号 (`,`)，用于指定列切片器。由于没有明确定义列切片，因此返回所有列。

考虑清单 4-40。

```
>>> idx = pd.IndexSlice
>>> tickets.loc[idx[2018:, 2:3 ], 'City' : 'Rural']
Area        City       Rural
When         Day Night   Day Night
Year Month
2018 2      35.0  14.0   9.0  14.0
3       3.0  32.0  33.0  21.0
Listing 4-40
对行和列进行切片，示例 1
```

行切片器返回多重索引外层级别中 `Year` 的 `2018` 层级，以及内层级别中 `Month` 的 `2` 和 `3` 层级。列切片器返回多重索引外层级别中 `Area` 的 `City` 和 `Rural` 层级。在这个例子中，列切片器没有对多重索引中 `When` 的内层级别进行切片。

清单 4-41 演示了列切片的细节。

```
>>> idx = pd.IndexSlice
>>> tickets.loc[idx[2018:, 2:3 ], idx['City', 'Day' : 'Night']]
Area        City
When         Day Night
Year Month
2018 2      35.0  14.0
3       3.0  32.0
Listing 4-41
对行和列进行切片，示例 2
```

行切片器返回多重索引外层级别中 `Year` 的 `2018` 层级，以及内层级别中 `Month` 的 `2` 和 `3` 层级。列切片器返回多重索引外层级别中 `Area` 的 `City` 层级，以及内层级别中 `When` 的 `Day` 和 `Night` 层级。



#### 条件切片

我们经常需要根据条件标准来筛选数据子集。pandas 允许 `loc()` 索引器使用布尔掩码，基于应用于 DataFrame 中值的条件进行切片。我们在第 3 章“pandas 库”中关于 `isnull()` 的部分介绍了布尔掩码的概念。

我们可以通过创建一个布尔掩码，并使用 `loc()` 索引器将其应用于 DataFrame，来识别罚单数量与给定阈值相关的实例。具体来说，我们想知道城市在白天开出的罚单数量何时大于 25。

列表 4-42 演示了这一功能。

```
>>> mask = tickets[('City' ,'Day' )] > 25
>>> tickets.loc[idx[mask], idx['City', 'Day']]
Year  Month
2017  3        31.0
2018  2        35.0
Name: (City, Day), dtype: float64
列表 4-42
条件切片
```

在此示例中，我们使用列切片语法，后跟布尔运算符大于号（`>`）和阈值 `25` 来定义 `mask` 对象。使用 `mask` 对象通过条件对行进行切片。列则使用 `Area` 中的 `City` 层级和 `When` 中的 `Day` 层级进行切片。`Area` 是列 MultiIndex 的外层，`When` 是内层。

另一种条件切片形式使用 pandas 的 `where` 属性。`where` 属性返回一个与原始 DataFrame 大小相同的 DataFrame，当条件为 `True` 时，返回对应的值。当条件为 `False` 时，默认行为是返回 `NaN`。此功能在列表 4-43 中演示。

```
>>> missing = "XXX"
>>> tickets.where(tickets> 30, other = missing)
Area       City       Rural       Suburbs
When        Day Night   Day Night     Day Night
Year Month
2015 1      XXX   XXX   XXX   XXX     XXX   XXX
2      XXX   XXX   XXX   XXX      42   XXX
3      XXX    54   XXX   XXX     XXX   XXX
2016 1      XXX   XXX   XXX   XXX     XXX   XXX
2      XXX   XXX   XXX   XXX     XXX   XXX
3      XXX   XXX    31    48     XXX   XXX
2017 1      XXX   XXX   XXX   XXX     XXX   XXX
2      XXX    33   XXX   XXX     XXX   XXX
3       31   XXX   XXX   XXX     XXX   XXX
2018 1      XXX   XXX   XXX   XXX     XXX   XXX
2       35   XXX   XXX   XXX     XXX   XXX
3      XXX    32    33   XXX     XXX   XXX
列表 4-43
DataFrame 的 where 属性
```

`other =` 参数为 `False` 条件分配了一个任意值，在此例中为 'missing'。还要注意返回的 DataFrame 与原始 DataFrame 形状相同。

### 横截面

pandas DataFrame 提供了一种名为 `xs` 的横截面方法，作为从索引 DataFrame 或 MultiIndexed DataFrame 中返回行和列（或部分数据）的另一种方式。`xs()` 方法提供的简洁语法使得筛选 MultiIndexed DataFrame 相当容易。`xs()` 方法是只读的。

请参考列表 4-44。

```
>>> tickets.xs((1), level="Month")
Area  City       Rural       Suburbs
When   Day Night   Day Night     Day Night
Year
2015  15.0  18.0   9.0   3.0     3.0   3.0
2016  11.0  17.0   1.0   0.0    11.0  26.0
2017  21.0   5.0  22.0  10.0    12.0   2.0
2018  25.0  10.0   8.0   4.0    20.0  15.0
列表 4-44
xs 横截面，示例 1
```

`xs()` 横截面方法有两个参数。此示例中的第一个参数是层级 `1`，第二个参数是 `level = 'Month'`，返回所有年份中月份为 1 的行以及所有列。回想一下，`Month` 列是构成行标签的 MultiIndex 的一个组成部分。

`xs()` 横截面方法也可以沿列轴工作，如列表 4-45 所示。

```
>> tickets.xs(('City'), level="Area", axis = 1)
When         Day  Night
Year Month
2015 1      15.0   18.0
2      11.0   18.0
3       5.0   54.0
2016 1      11.0   17.0
2       7.0   23.0
3       9.0   17.0
2017 1      21.0    5.0
2       5.0   33.0
3      31.0   12.0
2018 1      25.0   10.0
2      35.0   14.0
3       3.0   32.0
列表 4-45
xs() 横截面，示例 2
```

在此示例中，我们返回了 `City` 层级的所有行。`axis = 1` 参数仅返回 `City` 层级的列。

由于 `xs()` 横截面方法返回一个 DataFrame，我们可以将数学和统计函数作为属性应用。列表 4-46 返回了三个区域在白天时段开出的所有罚单的总和。

```
>>> tickets.xs(('Day'), level="When", axis = 1).sum()
Area
City       178.0
Rural      164.0
Suburbs    178.0
列表 4-46
xs() 横截面，示例 3
```

列表 4-47 是列表 4-46 的对应程序。

```
4 proc sql;
5 select unique area
6      , sum(tickets) as Sum_by_Area
7 from tickets
8     where when = 'Day'
9 group by area;
10 quit;
列表 4-47
按区域汇总白天罚单数
```

`WHERE` 子句选择 `when` = `'Day'` 的那些行。查询结果显示在图 4-8 中。

![../images/440803_1_En_4_Chapter/440803_1_En_4_Fig8_HTML.jpg](img/440803_1_En_4_Fig8_HTML.jpg)

图 4-8

每个区域在白天开出的罚单

`GROUP BY` 子句将变量 ticket 汇总到 `area` 变量的唯一层级中。正如我们将在下一节中看到的，分组操作对于数据分析至关重要。



## GroupBy

SAS 用户熟悉的一种常见数据分析模式是 BY 组处理。SAS 将 BY 组处理定义为：

> *一种处理来自一个或多个 SAS 数据集中的观测值的方法，这些观测值根据一个或多个共同变量的值进行分组或排序。在 DATA 步中，BY 组处理最常见的用途是通过将 BY 语句与 SET、MERGE、MODIFY 或 UPDATE 语句结合使用，来合并两个或多个 SAS 数据集。* ^(¹⁶)

pandas 使用术语“Group By”来描述此任务，并将其分为三个步骤：

*   根据某些标准将值拆分为组

*   对每个组应用一个函数

*   将结果合并到一个数据结构中

在“应用”步骤中，我们通常希望执行以下一个或多个操作：

*   聚合以计算汇总统计量，例如
    *   计算组总和或均值。

*   计算组计数。

*   转换以执行特定于组的计算，例如
    *   在组内对数据进行标准化。

*   使用从每个组派生的值替换缺失值。

*   过滤以根据组级计算丢弃某些组，例如
    *   删除值稀疏的数据。

*   根据组统计量过滤掉数据。

为了完成这些类型的操作，pandas 库包含一个 `GroupBy` 对象。

当创建一个 `GroupBy` 对象时，它包含将行和列映射到命名组的指令。`GroupBy` 的一个关键优势是无需显式处理每个生成的分裂或子组。相反，`GroupBy` 通常只需一次数据传递即可对整个 DataFrame 应用操作。其好处在于用户无需关注组处理细节，而是受益于一种更抽象的处理方法。

定义 GroupBy 对象的语法是：

```
DataFrame.groupby(by=None, axis=0, level=None, as_index=True,
sort=True, group_keys=True, squeeze=False, observed=False,
**kwargs)
```

例如，请参考清单 4-48。

```
>>> import numpy as np
>>> import pandas as pd
>>> df = pd.DataFrame(
...     [['I',  'North', 'Patton',   17,  27,  22],
...     ['I',   'South', 'Joyner',   13,  22,  19],
...     ['I',   'East',  'Williams', 111, 121, 29],
...     ['I',   'West',  'Jurat',    51,  55,  22],
...     ['II',  'North', 'Aden',     71,  70,  17],
...     ['II',  'South', 'Tanner',   113, 122, 32],
...     ['II',  'East',  'Jenkins',  99,  99,  24],
...     ['II',  'West',  'Milner',   15,  65,  22],
...     ['III', 'North', 'Chang',    69,  101, 21],
...     ['III', 'South', 'Gupta',    11,  22,  21],
...     ['III', 'East',  'Haskins',  45,  41,  19],
...     ['III', 'West',  'LeMay',    35,  69,  20],
...     ['III', 'West',  'LeMay',    35,  69,  20]],
...      columns=['District', 'Sector', 'Name', 'Before', 'After', 'Age'])
>>> gb = df.groupby(['District'])
>>> print(gb)

清单 4-48
创建 GroupBy 对象 gb
```

`gb` 对象被定义为一个 `GroupBy` 对象，使用 `District` 列作为 `by =` 参数。在这种情况下，`District` 列中的三个唯一值定义了这些组。注意返回的是一个 DataFrameGroupBy 对象，而不是一个 DataFrame。`gb` 对象类似于一个 SQL 视图，其中包含用于执行 SQL 语句的指令，以便在应用视图时具体化行和列。

SQL 类比是：

```
CREATE VIEW GB as
SELECT distinct District
, mean(Before)
, sum(After)
FROM DF
GROUP BY District
```

只有在应用 `GroupBy` 对象时才会产生结果。请参考清单 4-49。

```
>>> d_grby_sum = df.groupby(['District']).sum()
>>> print(d_grby_sum)
Before  After  Age
District
I            192    225   92
II           298    356   95
III          195    302  101
>>> print(d_grby_sum.index)
Index(['I', 'II', 'III'], dtype="object", name="District")
清单 4-49
在 GroupBy 上应用 sum( )
```

底层 `df` DataFrame 中的所有数值列都按 `District` 列的唯一级别进行分组，然后在每个组内求和。当然，`sum()` 方法只是这里的一种可能性。在本章后面，我们将举例说明如何选择单个列、应用不同的聚合方法以及应用几乎任何有效的 DataFrame 操作。

还要注意 `District` 列的输出如何看起来像使用索引 DataFrame 定义行标签时所看到的那样。

一个 `GroupBy` 对象返回一个 DataFrame。观察在清单 4-50 中从 GroupBy 对象创建 `d_grby_sum` DataFrame 时会发生什么。

```
>>> d_grby_sum = df.groupby(['District']).sum()
>>> print(d_grby_sum)
Before  After  Age
District
I            192    225   92
II           298    356   95
III          195    302  101
>>> print(d_grby_sum.index)
Index(['I', 'II', 'III'], dtype="object", name="District")
清单 4-50
从 GroupBy 对象创建 DataFrame
```

`d_grby_sum` DataFrame 使用 `District` 列的值作为索引。GroupBy 对象还具有允许检查其键和组的属性。这些对象属性在清单 4-51 中进行了说明。

```
>>> gb = df.groupby(['District'])
>>> gb.groups.keys()
dict_keys(['I', 'II', 'III'])
>>>
>>> gb.groups
{'I': Int64Index([0, 1, 2, 3], dtype="int64"),
'II': Int64Index([4, 5, 6, 7], dtype="int64"),
'III': Int64Index([8, 9, 10, 11, 12], dtype="int64")}
清单 4-51
GroupBy 对象的键和组
```

语法 `groups.keys()` 返回一个包含键值的 Python 列表。语法 `gb.groups` 返回一个 Python 字典，其中包含每个键的键值对，映射到一个组，以及一个对应的值列表，指示哪些行构成了一个给定的组。在此示例中，第 0、1、2 和 3 行定义了 `District` = '`I`' 的 `groupby` 级别。

清单 4-52 说明了调用 `PROC SUMMARY` 创建“分组”数据集的类似逻辑，该数据集按 `district` 对数值变量求和。

```
4 data df;
5  infile cards dlm = ',';
6  length district $ 3
7         sector   $ 5
8         name     $ 8;
9  input  district $
10        sector   $
11        name     $
12        before
13        after
14        age;
15 list;
316 datalines;
RULE:       --+--1--+--2--+--3--+--4--+--
17          I,   North, Patton,   17,  27,  22
18          I,   South, Joyner,   13,  22,  19
19          I,   East,  Williams, 111, 121, 29
20          I,   West,  Jurat,    51,  55,  22
21          II,  North, Aden,     71,  70,  17
22          II,  South, Tanner,   113, 122, 32
23          II,  East,  Jenkins,  99,  99,  24
24          II,  West,  Milner,   15,  65,  22
25          III, North, Chang,    69,  101, 21
26          III, South, Gupta,    11,  22,  21
27          III, East,  Haskins,  45,  41,  19
28          III, West,  LeMay,    35,  69,  20
29          III, West,  LeMay,    35,  69,  20
NOTE: 数据集 WORK.DF 有 13 个观测值和 6 个变量。
30 ;;;;

32 proc summary data=df nway;
33     class district;
34     var before after age;
35     output out=gb_sum (drop = _TYPE_ _FREQ_)
36        sum=;
37  run;
NOTE: 从数据集 WORK.DF 读取了 13 个观测值。
NOTE: 数据集 WORK.GB_SUM 有 3 个观测值和 4 个变量。
清单 4-52
按 District 汇总
```

图 4-9 显示了使用 PROC SUMMARY 创建的“组”结果。CLASS 语句定义了 district 变量的唯一级别。

![../images/440803_1_En_4_Chapter/440803_1_En_4_Fig9_HTML.jpg](img/440803_1_En_4_Fig9_HTML.jpg)

图 4-9

按 District 分组汇总



### 遍历分组

`GroupBy` 对象支持遍历已定义的分组。例如，请参考代码清单 4-53。

```
>>> gb = df.groupby(['District'])
>>> for name, group in gb:
...     print('Group Name===> ',name)
...     print(group)
...     print('='*47)
...
Group Name===>  I
District Sector      Name  Before  After  Age
0        I  North    Patton      17     27   22
1        I  South    Joyner      13     22   19
2        I   East  Williams     111    121   29
3        I   West     Jurat      51     55   22
===============================================
Group Name===>  II
District Sector     Name  Before  After  Age
4       II  North     Aden      71     70   17
5       II  South   Tanner     113    122   32
6       II   East  Jenkins      99     99   24
7       II   West   Milner      15     65   22
===============================================
Group Name===>  III
District Sector     Name  Before  After  Age
8       III  North    Chang      69    101   21
9       III  South    Gupta      11     22   21
10      III   East  Haskins      45     41   19
11      III   West    LeMay      35     69   20
12      III   West    LeMay      35     69   20
===============================================
代码清单 4-53
遍历分组
```

在此示例中，一个 `for` 循环遍历 `GroupBy` 对象以生成自定义报告。正如我们之前所见，手动遍历对象可能很有用；然而，本章后面讨论的 `apply()` 方法可能是将方法或函数应用于 DataFrame 中分组值的更高效替代方案。

在 SAS 中，使用 Data Step 的 By 组处理可以轻松生成相同的报告，如代码清单 4-54 所示。虽然我们可以在此示例中调用 `PROC PRINT`，但本示例的目的是说明 `FIRST.district` 和 `LAST.district` 在 By 组处理中的行为。

```
4  proc sort data = df presorted;
5     by district;

NOTE: Sort order of input dataset has been verified.
NOTE: There were 13 observations read from the dataset WORK.DF.
7 data _null_;
8 file print;
9    set df;
10   by district;

12 if first.district then
13    put 'Group Name====> ' district /
14         'District Sector    Name     Pre  Post  Age';
15 put @1 district @10 sector @20 name
16     @29 pre @34 post @40 age;

18 if last.district then
19    put '=========================================';
20 run;
NOTE: 22 lines were written to file PRINT.
代码清单 4-54
迭代式 By 组处理
```

通常，SAS 的 By 组处理通过 `PROC SORT` 或 `PROC SQL` 中的 `ORDER BY` 语句建立。当 Data Step 处理遇到 `BY` 语句时，SAS 会创建自动变量 `FIRST.<by_variable>` 和 `LAST.<by_variable>`，以允许通过将观测值标识为 By 组中的第一个或最后一个来进行真值测试，从而控制逻辑。语句片段

```
if first.district then
```

是一个真值测试，其隐含的布尔求值结果为 0（假）或 1（真）。在我们的示例中，上述语句也可以写成

```
if first.distrct = 1 then
```

图 4-10 显示了报告输出。

![../images/440803_1_En_4_Chapter/440803_1_En_4_Fig10_HTML.jpg](img/440803_1_En_4_Fig10_HTML.jpg)

图 4-10

SAS By 组处理

类似地，pandas 为 `GroupBy` 对象提供了 `first()` 和 `last()` 方法，如代码清单 4-55 所示，分别返回每个组的第一行和最后一行。

```
>>> df.groupby('District').first()
Sector    Name  Before  After  Age
District
I         North  Patton      17     27   22
II        North    Aden      71     70   17
III       North   Chang      69    101   21
>>> df.groupby('District').last()
Sector    Name  Before  After  Age
District
I          West   Jurat      51     55   22
II         West  Milner      15     65   22
III        West   LeMay      35     69   20
代码清单 4-55
从 GroupBy 返回第一行和最后一行
```

### GroupBy 汇总统计

如前所述，`GroupBy` 的一个特性是能够接受大多数适用于 DataFrame 的方法，通过将这些方法应用于各个组来实现。请考虑代码清单 4-56。

```
>>> pd.options.display.float_format = '{:,.2f}'.format
>>> gb.describe()
Age                                           ...
count  mean  std   min   25%   50%   75%   max  ...
District                                                 ...
I         4.00 23.00 4.24 19.00 21.25 22.00 23.75 29.00  ...
II        4.00 23.75 6.24 17.00 20.75 23.00 26.00 32.00  ...
III       5.00 20.20 0.84 19.00 20.00 20.00 21.00 21.00  ...
[3 rows x 24 columns]
代码清单 4-56
按组汇总统计
```

此示例说明了如何将未专门为 `GroupBy` 对象实现的方法传递下去，从而允许各组调用该方法。这里，DataFrame 的 `describe()` 方法执行聚合，描述每个组的值。由于页面宽度限制，此处仅显示实际输出的一部分。

我们可以将不同的聚合方法应用于由 `GroupBy` 对象定义的不同列。在代码清单 4-49 中，`sum()` 方法应用于所有数值列。相比之下，代码清单 4-57 说明了应用于不同列的不同统计量。

```
>>> gb = df.groupby(['District'])
>>> gb.agg({'Age' : 'mean',
...      'Before' : 'median',
...       'After' : ['sum', 'median', 'std']
...            })
Age Before After
mean median   sum median   std
District
I        23.00     34   225  41.00 45.54
II       23.75     85   356  84.50 26.62
III      20.20     35   302  69.00 30.20
代码清单 4-57
分组列上的不同统计量
```

在此示例中，`agg()` 函数应用于 `gb` GroupBy 对象，使用 Python 字典来标识应用于指定列的聚合方法。回想一下，Python 字典是一种用于保存键值对的数据结构。为了适应给定列的多个统计量，我们将一个方法列表作为字典的值传递。例如，`After` 列的值是一个包含聚合方法 `sum()`、`median()` 和 `std()` 的 Python 列表。

代码清单 4-58 使用 SAS 说明了相同的方法。

```
4 proc summary data=df nway;
5    class district;
6    output out=gb_sum (drop = _TYPE_ _FREQ_)
7       mean(age)       = age_mean
8       median(before)  = bfr_median
9       sum(after)      = aft_sum
10      median(after)   = aft_median
11      std(after)      = aft_std;
12 run;
NOTE: There were 13 observations read from the dataset WORK.DF.
NOTE: The dataset WORK.GB_SUM has 3 observations and 6 variables.
13 proc print data = gb_sum noobs;
14 run;
代码清单 4-58
不同变量上的 By 组统计量
```

图 4-11 显示了由 `PROC SUMMARY` 创建的输出。

![../images/440803_1_En_4_Chapter/440803_1_En_4_Fig11_HTML.jpg](img/440803_1_En_4_Fig11_HTML.jpg)

图 4-11

不同变量的 By 组统计量输出

`OUTPUT OUT=` 语法将汇总统计量应用于输入变量，并允许命名生成的输出变量。



### 按组筛选

数据分析中一种常见的编码模式是基于组的统计量对一组数据应用操作。例如，请参考清单 4-59。

```
>>> print(df)
District Sector      Name  Before  After  Age
0         I  North    Patton      17     27   22
1         I  South    Joyner      13     22   19
2         I   East  Williams     111    121   29
3         I   West     Jurat      51     55   22
4        II  North      Aden      71     70   17
5        II  South    Tanner     113    122   32
6        II   East   Jenkins      99     99   24
7        II   West    Milner      15     65   22
8       III  North     Chang      69    101   21
9       III  South     Gupta      11     22   21
10      III   East   Haskins      45     41   19
11      III   West     LeMay      35     69   20
12      III   West     LeMay      35     69   20
>>> def std_1(x):
...    return x['Age'].std() >> df.groupby(['District']).filter(std_1)
District Sector      Name  Before  After  Age
0         I  North    Patton      17     27   22
1         I  South    Joyner      13     22   19
2         I   East  Williams     111    121   29
3         I   West     Jurat      51     55   22
8       III  North     Chang      69    101   21
9       III  South     Gupta      11     22   21
10      III   East   Haskins      45     41   19
11      III   West     LeMay      35     69   20
12      III   West     LeMay      35     69   20
清单 4-59
基于统计量的分组筛选
```

此示例移除了 `Age` 列组标准差小于五 (5) 的组。为此，我们定义了包含筛选条件的 `std_1` 函数，如下所示：

```
def std_1(x):
return x['Age'].std() < 5
```

`def` 用于定义一个 Python 函数，后跟函数名，此处为 `std_1()`。在此函数定义中，`x` 是一个局部变量，用于保存调用时传入的组。

通过将 `std_1()` 函数传递给 GroupBy 对象的 `filter` 方法，可以创建一个新的 DataFrame。

请注意，`District` 列中值为 '`II`' 的行没有返回任何结果。

### 按连续值列分组

有时我们希望将包含连续值的列用作 GroupBy 对象。考虑年龄这种连续值的情况。要创建一个有意义的 GroupBy 对象，第一步是将连续值映射到“桶”中，然后将这些分箱后的值应用于 GroupBy 操作。使用 `apply()` 方法映射分箱后的值，从而创建 GroupBy 对象。此操作允许基于由 `Age` 列形成的分箱范围所确定的组值执行聚合。

这里我们使用 pandas 的 `cut()` 方法来说明这种模式，该方法用于将数据值分段并排序到分箱中。请参考清单 4-60。

```
>>> def stats(group):
...     return {'count' : group.count(),
...             'min'   : group.min(),
...             'max'   : group.max(),
...             'mean'  : group.mean()}
...
>>> bins = [0, 25, 50, 75, 200]
>>> gp_labels = ['0 to 25', '26 to 50', '51 to 75', 'Over 75']
>>>
>>> df['Age_Fmt'] = pd.cut(df['Age'], bins, labels=gp_labels)
>>> df['Age'].groupby(df['Age_Fmt']).apply(stats).unstack()
>>>
count   max  mean   min
Age_Fmt
0 to 25   11.00 24.00 20.64 17.00
26 to 50   2.00 32.00 30.50 29.00
51 to 75   0.00   nan   nan   nan
Over 75    0.00   nan   nan   nan
清单 4-60
包含连续值的 GroupBy 列
```

在此示例中，我们首先使用 `def` 语句定义 `stats()` 函数，并将其命名为 `stats`。该函数简单地返回一个聚合方法的 Python 字典，作为将字典传递给 `apply()` 方法以创建 GroupBy 对象时的便利方式。

语法

```
bins = [0, 25, 50, 75, 200]
gp_labels = ['0 to 25', '26 to 50', '51 to 75', 'Over 75']
```

将“切分点”分配给 `bins` 对象，该对象是一个 Python 值列表，表示使用 `cut()` 方法创建的分箱的上下界。`gp_labels` 对象是另一个 Python 值列表，包含分配给这些分箱的标签。这些对象通过以下语法传递给 `cut()` 方法：

```
df['Age_Fmt'] = pd.cut(df['Age'], bins, labels=gp_labels)
```

在 `df` DataFrame 中定义了 `Age_Fmt` 列。此赋值通过为 `df['Age']` 列调用 `cut()` 方法（使用已定义的 bins 和 labels）来创建列值。请注意，`pd.cut()` 使用语法 `pd` 来引用 pandas 库的名称，该库通过以下方式加载到命名空间中：

```
import pandas as pd
```

语法

```
df['Age'].groupby(df['Age_Fmt']).apply(stats).unstack()
```

使用 `Age_Fmt` 列中的唯一值作为组的层级来创建 GroupBy 对象，并将其附加到 `df['Age']` 列。`apply()` 方法调用已定义的函数 `stats()`，在每个组内应用统计列值。`unstack()` 方法将返回的对象从堆叠形式（此处为 Series 对象）重塑为非堆叠形式（一个“宽”DataFrame）。

SAS 中的相同逻辑如清单 4-61 所示。在此示例中，使用 `PROC SQL` 生成 `age` 变量统计量的聚合函数。

```
4 proc format cntlout = groups;
5     value age_fmt
6         0  - 25   = '0-25'
7         26 - 50   = '26-50'
8         51 - 75   = '51-75'
9         76 - high = 'Over 75';
NOTE: Format AGE_FMT has been output.
NOTE: The dataset WORK.GROUPS has 4 observations and 21 variables.
10 proc sql;
11    select fmt.label      label = 'Group'
12         , count(dat.age) label = 'Count'
13         , min(dat.age)   label = 'Min'
14         , max(dat.age)   label = 'Max'
15         , mean(dat.age)  label = 'Mean'
16 from
17    groups as fmt
18       left join df as dat
19       on fmt.label = put(dat.age, age_fmt.)
20 group by fmt.label;
21 quit;
清单 4-61
按连续变量分组
```

`PROC FORMAT` 提供了与清单 4-59 中 Python 示例的 `cut()` 方法类似的分箱逻辑。`CNTLOUT = groups` 选项输出一个数据集，其中包含多个变量，包括保存用户自定义 `agefmt.` 格式值标签的 `label` 变量。使用 `PROC SQL` 对 `age` 变量应用聚合函数。`PROC SQL` 使用 `left` 连接，将 `groups` 表（通过 `CNTLOUT =` 创建）中 `label` 列的行与 `df` 数据集中 `age` 列应用聚合函数后的行进行合并。`PROC SQL` 的输出如图 4-12 所示。

![../images/440803_1_En_4_Chapter/440803_1_En_4_Fig12_HTML.jpg](img/440803_1_En_4_Fig12_HTML.jpg)

图 4-12

按连续值分组



### 基于分组统计量的变换

到目前为止，GroupBy 对象返回的 DataFrame 行数少于原始 DataFrame。这是符合预期的，因为 GroupBy 对象通常用于聚合操作。但在某些情况下，你可能希望基于分组统计量应用变换，并将变换后的版本与原始 DataFrame 合并。计算 z 分数就是这样一个例子，如代码清单 4-62 所示。

```
>>> z = df.groupby('District').transform(lambda x: (x - x.mean()) / x.std())
>>> z.columns
Index(['Before', 'After', 'Age'], dtype="object")
>>>
>>> z = z.rename \
...      (columns = {'Before' : 'Z_Bfr',
...                  'After'  : 'Z_Aft',
...                  'Age'    : 'Z_Age',
...                 })
>>> df1 = pd.concat([df, z], axis=1)
>>> pd.options.display.float_format = '{:,.2f}'.format
>>> print(df1[['Name', 'Before', 'Z_Bfr', 'After', 'Z_Aft', 'Age', 'Z_Age']].head(6))
Name  Before  Z_Bfr  After  Z_Aft  Age  Z_Age
0    Patton      17  -0.68     27  -0.64   22  -0.24
1    Joyner      13  -0.77     22  -0.75   19  -0.94
2  Williams     111   1.39    121   1.42   29   1.41
3     Jurat      51   0.07     55  -0.03   22  -0.24
4      Aden      71  -0.08     70  -0.71   17  -1.08
5    Tanner     113   0.89    122   1.24   32   1.32
代码清单 4-62
基于 GroupBy 统计量的变换
```

计算 z 分数的逻辑是通过使用 GroupBy 对象创建 `z` DataFrame 来实现的，其语法如下：

```
z = df.groupby('District').transform(lambda x: (x - x.mean()) / x.std())
```

在此示例中，使用 `lambda` 表达式创建了一个匿名或内联函数，用于定义 z 分数的计算。与 `def` 表达式类似，该表达式创建了一个函数，但并未为其提供名称。因此，它被称为匿名函数。

`transform()` 函数使用每个组内计算出的均值和标准差，计算组内各行的 z 分数。`transform()` 函数返回一个与输入 DataFrame 形状相同的 DataFrame，这使得将两者合并变得非常方便。

由于 pandas 允许多个列使用相同的名称，因此对 `z` DataFrame 应用了 `rename` 属性，并传入了一个 Python 字典，其中键值对中的键是旧列名，值是新列名。语法如下：

```
df1 = pd.concat([df, z], axis = 1)
```

通过使用 `axis = 1` 参数，将 `df` 和 `z` 这两个 DataFrame 沿列方向拼接，从而创建了 `df1` DataFrame。我们将在第 5 章“数据管理”中详细介绍 pandas 的拼接与连接操作。

代码清单 4-63 展示了在 SAS 中实现相同逻辑的方法。调用 `PROC SUMMARY` 来创建用于计算 z 分数的中间变量。调用 `PROC SORT`，以变量 `district` 作为排序键，对 `df` 数据集和由 `PROC SUMMARY` 生成的 `z_out` 数据集进行排序。

```
4 proc summary nway data = df;
5    class district;
6    var pre post age;
7    output out=z_out (drop = _TYPE_ _FREQ_)
8       mean(age)   = age_mean
9       mean(pre)   = pre_mean
10      mean(post)  = post_mean
11      std(age)    = age_std
12      std(pre)    = pre_std
13      std(post)   = post_std;
NOTE: There were 13 observations read from the dataset WORK.DF.
NOTE: The dataset WORK.Z_OUT has 3 observations and 7 variables.
14 proc sort data = df presorted;
15    by district;

NOTE: Sort order of input dataset has been verified.
NOTE: There were 13 observations read from the dataset WORK.DF.
17 proc sort data = z_out presorted;
18    by district;

NOTE: Sort order of input dataset has been verified.
NOTE: There were 3 observations read from the dataset WORK.Z_OUT.
20 data z_df (drop = age_mean pre_mean post_mean
21                   age_std pre_std post_std);
22    merge df
23          z_out;
24    by district;

26 z_pre  = (pre - pre_mean)   / pre_std;
27 z_post = (post - post_mean) / post_std;
28 z_age  = (age - age_mean)   / age_std;
29 format z_pre z_post z_age 8.2;

NOTE: There were 13 observations read from the dataset WORK.DF.
NOTE: There were 3 observations read from the dataset WORK.Z_OUT.
NOTE: The dataset WORK.Z_DF has 13 observations and 9 variables.
31 proc print data=z_df(obs=6) noobs;
32    var name pre z_pre post z_post age z_age;
33 run;
NOTE: There were 6 observations read from the dataset WORK.Z_DF.
代码清单 4-63
基于分组统计量的变换
```

最后一步使用数据步骤（Data Step）将 `df` 和 `z_out` 数据集按 `district` 排序键进行合并，并执行 z 分数计算。通过 `DROP` 列表丢弃来自 `z_out` 数据集的中间变量。图 4-13 显示了 `PROC PRINT` 生成的输出。

![../images/440803_1_En_4_Chapter/440803_1_En_4_Fig13_HTML.jpg](img/440803_1_En_4_Fig13_HTML.jpg)

图 4-13

使用 BY 分组统计量的变换



## 数据透视表

pandas 提供了 `pivot_table()` 函数来创建电子表格风格的数据透视表。`pivot_table()` 函数能够跨行和列维度对数据值进行聚合。稍后我们将看到，`这个函数`不仅提供了数据的多维视图，而且也是向 DataFrame 应用 MultiIndex 的一种便捷方法。

首先，使用 `read_csv()` 方法读取清单 4-64 中收集的 2016 年至 2017 年间的详细销售交易数据。该输入数据是交易明细，也称为堆叠格式或长格式。每笔交易占一行。

请注意，`read_csv()` 方法使用了参数 `na_filter = False`。如果不调用此参数，`Territory` 列将不包含值为“`NA`”的行。在我们的案例中，“`NA`”表示北美洲的值，而不是缺失值。稍后在第 6 章“pandas 读写器”中，我们将详细探讨 `read_csv()` 函数的众多参数。

```
>>> url = "https://raw.githubusercontent.com/RandyBetancourt/PythonForSASUsers/master/data/Sales_Detail.csv"
>>> df2 = pd.read_csv(url, na_filter = False)
>>> df2.info()

RangeIndex: 2823 entries, 0 to 2822
Data columns (total 10 columns):
OrderNum       2823 non-null int64
Quantity       2823 non-null int64
Amount         2823 non-null float64
Status         2823 non-null object
ProductLine    2823 non-null object
Country        2823 non-null object
Territory      2823 non-null object
SalesAssoc     2823 non-null object
Manager        2823 non-null object
Year           2823 non-null int64
dtypes: float64(1), int64(3), object(6)
memory usage: 220.6+ KB
>>>
>>> df2.pivot_table(index =   ['Year', 'ProductLine'],
...                 columns = ['Territory'],
...                  values = ['Amount'])
Amount
Territory             APAC     EMEA       NA
Year ProductLine
2016 Classic Cars 3,523.60 4,099.44 4,217.20
Motorcycles  3,749.53 3,309.57 3,298.12
Planes       3,067.60 3,214.70 3,018.64
Ships             nan 3,189.14 2,827.89
Trains       1,681.35 2,708.73 2,573.10
Trucks       3,681.24 3,709.23 3,778.57
Vintage Cars 2,915.15 2,927.97 3,020.52
2017 Classic Cars 3,649.29 4,062.57 3,996.12
Motorcycles  2,675.38 3,736.90 3,649.07
Planes       2,914.59 3,047.34 3,645.51
Ships        2,079.88 3,030.86 3,067.40
Trains            nan 3,344.41 2,924.96
Trucks       3,695.36 4,344.76 3,326.99
Vintage Cars 3,399.04 2,998.96 3,662.24
清单 4-64
数据透视表基础
```

为了理解 `pivot_table()` 函数提供的灵活性，脚本包含了 `info()` 方法的输出，表明该 DataFrame 有 2823 行和 10 列。

在此示例中，`pivot_table()` 函数使用了三个参数：

*   `index`：包含一个 Python 列表，列表中的列构成行标签，其中 Year 为外层，`ProductLine` 为内层。

*   `columns`：包含一个 Python 列表，列表中的列作为对数据透视表列进行 GroupBy 的键。`columns` 参数中的唯一值构成了数据透视表中的列。在此示例中，`Territory` 列的值有“APAC”、“EMEA”和“NA”（代表北美洲），每个值都作为数据透视表的列。

*   `values`：要聚合的列或 Python 列列表，在此示例中为 `Amount` 列。默认的聚合方法是 `np.mean`。

请注意行标签是如何使用 `Year` 列的值作为外层、`ProductLine` 作为内层形成的。换句话说，`pivot_table()` 函数的 `index` 参数会根据指定的列数创建一个索引（如果指定一列）或一个 MultiIndex 对象（如果指定多列）。`columns =` 参数也是如此。

让我们改进在清单 4-64 中创建的数据透视表。请注意，在该报告中返回了 `NAN`，表示缺失值。此外，我们希望通过汇总 `Quantity` 列的值，将所有列的默认 `np.mean` 聚合方法替换为求和。最后，我们可以添加行和列总计，以获得小计和总计。这些功能在清单 4-65 中进行了说明。

```
pd.pivot_table(df2,values     = ['Amount', 'Quantity'],
columns    = 'Territory',
index      = ['Year', 'ProductLine'],
fill_value = 0,
aggfunc    = {'Amount'  : np.mean,
'Quantity' : np.sum},
margins=True)
清单 4-65
数据透视表的改进
```

参数 `fill_value = 0` 将原始输出中的 `NaN` 替换为零。`aggfunc()` 函数传递一个 Python 字典，将列名（键）与相应的聚合方法（值）关联起来。在此示例中，`Amount` 列使用 `np.mean` 聚合，`Quantity` 列使用 `np.sum` 聚合。图 4-14 展示了数据透视表的改进。

![../images/440803_1_En_4_Chapter/440803_1_En_4_Fig14_HTML.jpg](img/440803_1_En_4_Fig14_HTML.jpg)

图 4-14

展示了数据透视表的改进

`pivot_table()` 函数的语法易于理解，并为各种分析问题提供了直接的解决方案。请参考清单 4-66。

```
pd.pivot_table(df2,values     = ['Amount'],
columns    = ['Territory'],
index      = ['Year', 'Status'],
fill_value = 0,
aggfunc    = (np.sum))
清单 4-66
按年份和地区划分的销售额
```

图 4-15 显示，EMEA 地区的取消金额异常高，超过了其他地区。

![../images/440803_1_En_4_Chapter/440803_1_En_4_Fig15_HTML.jpg](img/440803_1_En_4_Fig15_HTML.jpg)

图 4-15

按年份和状态划分的地区数据透视表

要使用 SAS 生成相同的报告，需要在用 `PROC IMPORT` 读取 .csv 文件后执行多个步骤。任务是汇总 `amount` 变量，并将 `territory` 变量的唯一值转置为变量。步骤如下：

1.  按 `territory` 变量对使用 `PROC IMPORT` 创建的 `sales_detail` 数据集进行排序。

2.  使用 `PROC SUMMARY` 按 `territory` 汇总 `sales_detail` 数据集的 `amount` 变量。将汇总结果输出为 `sales_sum` 数据集。

3.  按变量 `year` 和 `status` 对 `sales_sum` 数据集进行排序。

4.  使用 `PROC TRANSPOSE` 按 `year` 和 `status` 对 `sales_sum` 数据集的 `territory` 变量（ID）进行转置。创建一个名为 `sales_trans` 的转置数据集。

5.  使用 SAS 提供的 `dollar13.2` 格式打印 `sales_trans` 数据集。

清单 4-67 说明了这一逻辑。



```
4  filename git_csv temp;
5  proc http
6       url="https://raw.githubusercontent.com/RandyBetancourt/PythonForSASUsers/master/data/Sales_Detail.csv"
7     method="GET"
8     out=git_csv;
NOTE: 200 OK
9  proc import datafile = git_csv
10      dbms=csv
11      out=sales_detail
12      replace;
13 run;
NOTE: 数据集 WORK.SALES_DETAIL 包含 2823 个观测值和 10 个变量。
14 proc sort data=sales_detail;
15    by territory;
16 run;
NOTE: 从数据集 WORK.SALES_DETAIL 中读取了 2823 个观测值。
17 proc summary data=sales_detail nway;
18    by territory;
19    class year status;
20    var amount;
21    output out=sales_sum (drop = _TYPE_ _FREQ_)
22       sum(amount)    = amount_sum;
23 run;
NOTE: 从数据集 WORK.SALES_DETAIL 中读取了 2823 个观测值。
NOTE: 数据集 WORK.SALES_SUM 包含 14 个观测值和 4 个变量。
24 proc sort data=sales_sum;
25    by year status;
26 run;
NOTE: 从数据集 WORK.SALES_SUM 中读取了 14 个观测值。
NOTE: 数据集 WORK.SALES_SUM 包含 14 个观测值和 4 个变量。
27 proc transpose data = sales_sum
28                  out = sales_trans(drop=_name_);
29                  id territory;
30 by year status;
31 run;
NOTE: 从数据集 WORK.SALES_SUM 中读取了 14 个观测值。
NOTE: 数据集 WORK.SALES_TRANS 包含 6 个观测值和 5 个变量。
32 proc print data=sales_trans;
33    var apac emea na ;
34    id status year;
35 format apac emea na dollar13.2;
36 run;
列表 4-67
SAS 按年份和状态统计的区域销售额
```

`PROC PRINT` 的输出显示在图 4-16 中。

![../images/440803_1_En_4_Chapter/440803_1_En_4_Fig16_HTML.jpg](img/440803_1_En_4_Fig16_HTML.jpg)

图 4-16

SAS 区域转置

创建此报告的关键在于调用 `PROC TRANSPOSE`。详细数据集 `sales_detail` 中的区域值是按行排列的。`ID` 语句将 `territory` 变量的唯一值映射为 `sales_trans` 输出数据集中的变量。并且，由于汇总依据的是 `status` 和 `year` 变量，因此对 `PROC TRANSPOSE` 的调用也按 `status` 和 `year` 进行分组。

## 总结

在本章中，我们讨论了索引和层次索引作为为 DataFrame 行和列提供标签的作用。我们介绍了三种索引器以及切片器，用于从 DataFrame 返回子集：

1.  `[ ]` 运算符

2.  `loc()` 索引器，用于按标签对行和列进行切片

3.  `iloc()` 索引器，用于根据索引中的值位置对行和列进行切片

我们研究了如何将一系列方法应用于子集 DataFrame，以执行常见的数据操作方法进行分析。

我们详细讨论了用于“拆分-应用-合并”操作的 GroupBy 对象。我们还对数据透视表进行了概括性介绍。这些示例共同为第 5 章“数据管理”奠定了基础，在该章中，我们将研究通过连接和合并方法来合并 DataFrame。

脚注 1

