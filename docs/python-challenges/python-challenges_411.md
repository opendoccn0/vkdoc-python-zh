# Python 简写

**if** "Karthi" **in programmers**:

**print**("Karthi is here II")

**if** "C++" **in** programmers. **values**():

**print**("someone knows C++")

**if** ("Michael", "Python") **in** programmers. **items**(): **print**("Michael knows Python")

此外，`all()` 可用于检查是否包含一组元素。使用 `any()` 可以判断是否存在匹配项。

**print**(all(elem **in** [2, 3, 5, 7, 9] **for** elem **in** [7, 2])) # => True **print**(any(elem **in** [2, 3, 5, 7, 9] **for** elem **in** [7, 2])) # => True **print**(any(elem **in** [2, 3, 5, 7, 9] **for** elem **in** [4])) # => False 558

第 9 章 搜索与排序

**9.1.2 使用 rindex() 和 rfind() 进行搜索**

对于字符串，有 `rindex()` 和 `rfind()` 函数，用于从字符串末尾查找所需元素的位置：

**print**("Hello".rindex("l")) # => 3

**print**("Hello".rfind("l")) # => 3

**print**("Hello".rfind("x")) # => -1



