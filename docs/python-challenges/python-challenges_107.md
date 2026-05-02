# **替换（全部）**

**print**("replace by info:", strange_message.replace("message", "info")) 这将输出以下结果：

mid_chars: containing / last_seven_chars: message

a count: 5

第 4 章 字符串

message count: 2

find message: 2

find next message: 28

replace by info: a info containing only a info

**4.1.5 将字符串转换为字符列表**

有时你需要将文本作为单个字符来处理。调用 list() 可以对此有所帮助：

**print**(list("Text als Liste"))

这将输出以下结果：

['T', 'e', 'x', 't', ' ', 'a', 'l', 's', ' ', 'L', 'i', 's', 't', 'e']

**4.1.6 迭代**

在遍历字符串的单个字符时，有几种不同的方式。

首先，可以使用 for 循环配合 len() 和 range() 进行索引操作。然而，在 Python 中，这是最不推荐的方式。更好的做法是使用 enumerate()，它可以同时访问索引和值。有时你根本不需要访问索引，这时推荐使用第三种方式，即直接使用 in。

message = "Python has several loop variants"

**for** i **in** range(len(message)):

**print**(i, message[i], end=',')

**print**()

**for** i, current_char **in** enumerate(message):

**print**(i, current_char, end=',')

**print**()

**for** current_char **in** message:

**print**(current_char, end=',')

**print**()

这些循环会产生以下输出：

第 4 章 字符串

0 P,1 y,2 t,3 h,4 o,5 n,6 ,7 h,8 a,9 s,10 ,11 s,12 e,13 v,14 e,15 r,16 a,17 l

,18 ,19 l,20 o,21 o,22 p,23 ,24 v,25 a,26 r,27 i,28 a,29 n,30 t,31 s,

0 P,1 y,2 t,3 h,4 o,5 n,6 ,7 h,8 a,9 s,10 ,11 s,12 e,13 v,14 e,15 r,16 a,17 l

,18 ,19 l,20 o,21 o,22 p,23 ,24 v,25 a,26 r,27 i,28 a,29 n,30 t,31 s,

P,y,t,h,o,n, ,h,a,s, ,s,e,v,e,r,a,l, ,l,o,o,p, ,v,a,r,i,a,n,t,s,

**4.1.7 格式化输出**

以下对 capitalize() 和 title() 的调用

text = "this is a very special string"

**print**(text.capitalize())

**print**(text.title())

会产生以下输出：

This is a very special string

This Is A Very Special String

Python 提供了多种使用占位符进行格式化输出的方式。最简单的情况下，你可以在 print() 中以逗号分隔的方式指定值。或者，你可以在文本中使用 {} 指定占位符，这些占位符随后会被 format() 调用的值填充。还有一种方式是使用类似 %s 和 %d 的占位符，并结合提供值的元组以及取模运算符。最后，还可以使用带有 f"text" 和命名参数的显式格式化字符串。

product = "Apple iMac"

price = 3699


好的，作为一名高级文档工程师和翻译员，我将严格遵循您提供的注意事项和示例，将给定的英文文本翻译成中文。


