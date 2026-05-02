# 5. 数据管理

在本章中，我们将讨论常见的数据管理任务，从合并 DataFrame 开始。其他讨论的任务包括排序、查找重复值、抽样和转置。每个分析任务都需要将数据组织成特定形式，然后才能用于呈现有意义的结果。数据通常来自多个来源，格式各异。这要求您逻辑地关联和组织数据以适应分析任务。事实上，任何数据分析的大部分工作都是“整理”数据，使其形状合适。

pandas 有两个主要工具用于合并 DataFrame，它们具有各种类型的集合逻辑和关系/代数能力，用于连接/合并操作。`concat()` 方法执行按行或按列的连接操作，并对 DataFrame 执行并集和交集集合逻辑。本章探讨的示例类似于 SAS 数据步的 `SET` 语句和 `PROC APPEND`。

`merge()` 方法提供了一个类似 SQL 的接口，用于执行 DataFrame 的连接/合并操作。SAS 的 `MERGE` 语句和 `PROC SQL` 是用于介绍 `merge()` 方法的类比对象。

`merge()` 方法类似于 SAS 的匹配合并操作。并且，由于数据很少是整洁的，我们还将探讨推断键列以及处理具有不同名称的键列，然后进行包含缺失键值的合并的情况。

首先构建列表 5-1 中所示的 `left` 和 `right` DataFrame。在此示例中，DataFrame 使用 `ID` 列作为公共键。

```
>>> import pandas as pd
>>> url_l = "https://raw.githubusercontent.com/RandyBetancourt/PythonForSASUsers/master/data/Left.csv"
>>> left = pd.read_csv(url_l)
>>> url_r = "https://raw.githubusercontent.com/RandyBetancourt/PythonForSASUsers/master/data/Right.csv"
>>> right = pd.read_csv(url_r)
>>>
>>> print(left)
ID       Name Gender   Dept
0  929     Gunter      M    Mfg
1  446  Harbinger      M    Mfg
2  228     Benito      F    Mfg
3  299   Rudelich      M  Sales
4  442  Sirignano      F  Admin
5  321   Morrison      M  Sales
6  321   Morrison      M  Sales
7  882     Onieda      F  Admin
>>> print(right)
ID  Salary
0  929  45,650
1  446  51,290
2  228  62,000
3  299  39,800
4  442  44,345
5  871  70,000
列表 5-1
构建左和右 DataFrame
```

请注意，`left` DataFrame 在 `ID` 列中有一个重复值 '321'，这在 DataFrame 之间形成了多对一的关系。还要注意，`right` DataFrame 中有一个 `ID` 值 '871' 在 `left` DataFrame 中不存在。这些是在执行合并/连接操作时可能导致意外结果的问题类型。这两个 DataFrame 将在本章的多个示例中使用。

列表 5-2 在 SAS 中将相同的输入数据构建到 `left` 和 `right` 数据集中。通过 SAS 示例，我们探讨了如何使用数据步和 `PROC SQL` 逻辑作为 DataFrame 的 `merge()` 和 `concat()` 方法的类比。

```
4 data left;
5 infile datalines dlm=',';
6        length name $ 12 dept $ 5;
7        input name $
8              id
9              gender $
10             dept;
11 list;
12 datalines;
RULE:      --+--1--+--2--+--3--+--4--+--5
13        Gunter,    929, M, Mfg
14        Harbinger, 446, M, Mfg
15        Benito,    228, F, Mfg
16        Rudelich,  299, M, Sales
17        Sirignano, 442, F, Admin
18        Morrison,  321, M, Sales
19        Morrison,  321, M, Sales
20        Oniedae,   882, F, Admin
NOTE: 数据集 WORK.LEFT 包含 8 个观测值和 4 个变量。
21 ;;;;

23 data right;
24    input id
25          salary;
26 list;
27 datalines;
RULE:      --+--1--+--2--+--3--+--4--+--5
28         929 45650
29         446 51290
30         228 62000
31         299 39800
32         442 44345
33         871 70000
NOTE: 数据集 WORK.RIGHT 包含 6 个观测值和 2 个变量。
34 ;;;;

36 proc print data=left;
NOTE: 从数据集 WORK.LEFT 中读取了 8 个观测值。
37 proc print data=right;
38 run;
列表 5-2
创建左和右数据集
```

图 5-1 使用 `PROC PRINT` 显示 `left` 数据集。

![../images/440803_1_En_5_Chapter/440803_1_En_5_Fig1_HTML.jpg](img/440803_1_En_5_Fig1_HTML.jpg)

图 5-1

左数据集

图 5-2 使用 `PROC PRINT` 显示 `right` 数据集。

![../images/440803_1_En_5_Chapter/440803_1_En_5_Fig2_HTML.jpg](img/440803_1_En_5_Fig2_HTML.jpg)

图 5-2

右数据集



## SAS 排序/合并

首先，请参考清单 5-3，该程序也被称为匹配合并。此程序是一种常见模式，用于匹配合并两个包含共同键的 SAS 数据集。在此示例中，`left` 和 `right` SAS 数据集都按 `id` 变量排序，以便进行 SAS 按组处理。排序后，匹配合并通过 `id` 变量将数据集连接起来。

有经验的 SQL 用户知道，当表关系为一对一或多对一时，此匹配合并的结果与 `PROC SQL` 中的 FULL OUTER 连接相同。当表关系为多对多时，Data Step 和 `PROC SQL` 的结果会有所不同。SAS 和 pandas 的多对多用例详见本书末尾的附录 B。在本章的其余部分，我们的示例将处理由清单 5-1 和清单 5-2 中创建的 `left` 和 `right` DataFrame 及数据集所代表的一对一或一对多连接关系。

清单 5-3 根据在两个数据集中找到的 `id` 变量的值，将 `left` 和 `right` 数据集中的观测值合并到新的 `merge_lr` 数据集中的单个观测值中。

```
4 proc sort data=left;
5     by id;
6 run;
NOTE: There were 8 observations read from the dataset WORK.LEFT.
NOTE: The dataset WORK.LEFT has 8 observations and 4 variables.
7 proc sort data=right;
8      by id;
9 run;
NOTE: There were 6 observations read from the dataset WORK.RIGHT.
NOTE: The dataset WORK.RIGHT has 6 observations and 2 variables.
10 data merge_lr;
11    merge left
12          right;
13    by id;
14 run;
NOTE: There were 8 observations read from the dataset WORK.LEFT.
NOTE: There were 6 observations read from the dataset WORK.RIGHT.
NOTE: The dataset WORK.MERGE_LR has 9 observations and 5 variables.
15 proc print data=merge_lr;
16    id id;
17 run;
NOTE: There were 9 observations read from the dataset WORK.MERGE_LR.
清单 5-3
SAS 排序/合并
```

图 5-3 使用 `PROC PRINT` 显示生成的 `merge_lr` 数据集。

![../images/440803_1_En_5_Chapter/440803_1_En_5_Fig3_HTML.jpg](img/440803_1_En_5_Fig3_HTML.jpg)

图 5-3

SAS 排序/合并的结果

为了介绍 pandas 的 `merge()` 方法，请参考清单 5-4。该程序使用单个 Data Step 创建了七个输出数据集。每个连接都说明了以下操作：

*   内连接

*   右连接

*   左连接

*   外连接

*   无匹配键的左连接

*   无匹配键的右连接

*   无匹配键的外连接

```
4 data inner
5      right
6      left
7      outer
8      nomatch_l
9      nomatch_r
10     nomatch;

12 merge left(in=l)
13       right(in=r);
14 by id;

16 if (l=l and r=1) then output inner; *内连接;

18 if r = 1 then output right; * 右连接;

20 if l = 1 then output left;  * 左连接;

21 if (l=1 or r=1) then output outer; *全外连接;

24 if (l=1 and r=0) then output nomatch_l;

26 if (l=0 and r=1) then output nomatch_r;

28 if (l=0 or r=0) then output nomatch;

30 run;
NOTE: There were 8 observations read from the dataset WORK.LEFT.
NOTE: There were 6 observations read from the dataset WORK.RIGHT.
NOTE: The dataset WORK.INNER has 6 observations and 5 variables.
NOTE: The dataset WORK.RIGHT has 6 observations and 5 variables.
NOTE: The dataset WORK.LEFT has 8 observations and 5 variables.
NOTE: The dataset WORK.OUTER has 9 observations and 5 variables.
NOTE: The dataset WORK.NOMATCH_L has 3 observations and 5 variables.
NOTE: The dataset WORK.NOMATCH_R has 1 observations and 5 variables.
NOTE: The dataset WORK.NOMATCH has 4 observations and 5 variables .
清单 5-4
创建七个输出数据集
```

这七种连接/合并操作中的每一种都将与其对应的 pandas 操作一起详细探讨。

## 内连接

内连接仅选择键值在两个表中都存在的那些行。另一种说法是匹配键值的交集。用于内连接的 SAS Data Step 如清单 5-5 所示。两个数据集中的 `id` 列必须具有匹配的值才能包含在结果集中。

```
4  data inner;
5  merge left(in=l)
6        right(in=r);
7  by id;

9  if (l=1 and r=1) then output;
10 run;
NOTE: There were 8 observations read from the dataset WORK.LEFT.
NOTE: There were 6 observations read from the dataset WORK.RIGHT.
NOTE: The dataset WORK.INNER has 5 observations and 5 variables.
清单 5-5
Data Step 内连接
```

数据集 IN= 选项创建布尔变量，以指示哪个数据集为正在读取的当前观测值贡献了值。IF 语句应用了一个真值测试，仅选择那些 `id` 变量在 `left` **和** `right` 数据集中都具有匹配值的观测值。

以 SAS 示例为模板，我们演示了 pandas 的 `merge()` 方法。`merge()` 方法的签名是

```
pd.merge(left, right, how="inner", on=None, left_on=None,
right_on=None,
left_index=False, right_index=False, sort=False
suffixes=('_x', '_y'), copy=True, indicator=False,
validate=None)
```

清单 5-6 使用 `on='ID'` 参数来指示 ID 列是两个 DataFrame 中都存在的键列。事实证明，在此示例中不需要 `on='ID'` 参数，因为 `merge()` 方法会检测两个 DataFrame 中是否存在名为 ID 的列，并自动将其断言为键列。`how='inner'` 参数执行内连接，这是默认设置。`sort=` 参数设置为 `False`。毫不奇怪，对大型 DataFrame 执行 `merge()` 操作时，无需按排序顺序返回行可以显著提高性能。

```
>>> inner = pd.merge(left, right, on="ID", how="inner", sort=False)
>>> print(inner)
ID       Name Gender   Dept  Salary
0  929     Gunter      M    Mfg  45,650
1  446  Harbinger      M    Mfg  51,290
2  228     Benito      F    Mfg  62,000
3  299   Rudelich      M  Sales  39,800
4  442  Sirignano      F  Admin  44,345
清单 5-6
pandas 内连接
```

清单 5-7 演示了用于内连接的 `PROC SQL` 查询。

```
4 proc sql;
5    select *
6 from left
7     ,right
8 where left.id = right.id;
9 quit;
清单 5-7
PROC SQL 内连接
```

另一种语法使用 `PROC SQL` 关键字 `INNER JOIN`。连接谓词 `l.id = r.id` 必须为真才能包含在结果集中。

```
proc sql;
select *
from left as l
inner join
right as r
on l.id = r.id;
quit;
```

图 5-4 显示了 `PROC SQL` 的结果集。

![../images/440803_1_En_5_Chapter/440803_1_En_5_Fig4_HTML.jpg](img/440803_1_En_5_Fig4_HTML.jpg)

图 5-4

PROC SQL 内连接结果



## 右连接

右连接返回`right`数据集中的所有观测，以及`left`数据集中`id`变量与`right`数据集中`id`变量匹配的所有观测。在这种情况下，将返回`right`数据集中的所有观测，以及`left`数据集中`id`值与`right`数据集匹配的所有观测。

SAS 数据步中实现右连接的等效代码如清单 5-8 所示。

```
4  data r_join;
5     merge left(in=l)
6           right(in=r);
7     by id;

9  if r=1 then output;
10 run;
NOTE: There were 8 observations read from the dataset WORK.LEFT.
NOTE: There were 6 observations read from the dataset WORK.RIGHT.
NOTE: The dataset WORK.R_JOIN has 6 observations and 5 variables.
Listing 5-8
Data Step Right Join
```

数据集`IN=`选项创建布尔变量，以指示数据集是否为当前观测贡献了值。`IF`语句应用一个真值测试，选择右表中的所有观测以及左数据集中`id`变量与`right`数据集中的值匹配的那些观测。如果右数据集中存在左数据集中没有匹配`id`的观测，则这些值将被设置为缺失值。

清单 5-9 展示了`merge()`方法的简洁性。

```
>>> r_join = pd.merge(left, right, how="right", sort=True)
>>> print(r_join)
ID       Name Gender   Dept  Salary
0  228     Benito      F    Mfg  62,000
1  299   Rudelich      M  Sales  39,800
2  442  Sirignano      F  Admin  44,345
3  446  Harbinger      M    Mfg  51,290
4  871        NaN    NaN    NaN  70,000
5  929     Gunter      M    Mfg  45,650
Listing 5-9
pandas Right Join
```

`merge()`方法会自动将两个 DataFrame 中的 ID 列值合并到返回的`r_join` DataFrame 中的单个列中。如果右 DataFrame 中存在左 DataFrame 中没有匹配`id`的行，则这些值将被设置为 NaN。

清单 5-10 展示了使用`PROC SQL`进行右连接。

```
4  proc sql;
5     select coalesce(left.id, right.id) as id
6           ,name
7           ,dept
8           ,gender
9           ,salary
10      from left
11  right join
12      right
13  on left.id = right.id;
14  quit;
Listing 5-10
PROC SQL Right Join
```

`COALESCE`函数强制将两个表中的`id`列合并为一个列。如果没有`COALESCE`函数，结果集将返回来自`right`和`left`表的标记为`ID`的列，其中`left`表的`ID`列对于在`right`表的`ID`列中未找到匹配项的行将包含空值。

图 5-5 显示了右连接创建的结果集。

![../images/440803_1_En_5_Chapter/440803_1_En_5_Fig5_HTML.jpg](img/440803_1_En_5_Fig5_HTML.jpg)

图 5-5

右连接结果

如输出所示，返回`right`表中的所有行，并且`PROC SQL`为`right`表中在`left`表的`id`列中没有匹配值的行分配缺失值。

## 左连接

左连接返回`left`数据集中的所有行，以及`right`表中连接谓词为真的所有行。在这种情况下，返回`left`中的所有行，以及`right`中`id`值与`left`匹配的所有行。清单 5-11 展示了左连接。

```
4  data l_join;
5  merge left(in=l)
6        right(in=r);
7  by id;

9  if l=1 then output;
10 run;
NOTE: There were 8 observations read from the dataset WORK.LEFT.
NOTE: There were 6 observations read from the dataset WORK.RIGHT.
NOTE: The dataset WORK.L_JOIN has 8 observations and 5 variables.
Listing 5-11
Data Step Left Join
```

清单 5-12 展示了在`left`和`right`表上的左连接。

```
>>> l_join = pd.merge(left, right, how="left", sort=False)
>>> print(l_join)
ID       Name Gender   Dept  Salary
0  929     Gunter      M    Mfg  45,650
1  446  Harbinger      M    Mfg  51,290
2  228     Benito      F    Mfg  62,000
3  299   Rudelich      M  Sales  39,800
4  442  Sirignano      F  Admin  44,345
5  321   Morrison      M  Sales     NaN
6  321   Morrison      M  Sales     NaN
7  882     Onieda      F  Admin     NaN
Listing 5-12
pandas Left Join
```

与清单 5-9 中的 pandas 右连接示例类似，`merge()`方法会自动将两个 DataFrame 中的`ID`列值合并到返回的`l_join` DataFrame 中的单个列中。输出显示返回`left` DataFrame 中的所有行，`merge()`方法为`right` DataFrame 中在`left` DataFrame 的`id`列中没有匹配值的列分配`NaN`。

清单 5-13 展示了使用`PROC SQL`进行左连接。

```
4 proc sql;
5 select coalesce(left.id, right.id) as id
6          ,name
7          ,dept
8          ,gender
9          ,salary
10     from left
11 left join
12     right
13 on left.id = right.id;
14 quit;
Listing 5-13
PROC SQL Left Join
```

与清单 5-10 类似，此示例使用`COALESCE`函数强制将两个表中的`id`列合并为一个列。图 5-6 显示了`PROC SQL`的输出。

![../images/440803_1_En_5_Chapter/440803_1_En_5_Fig6_HTML.jpg](img/440803_1_En_5_Fig6_HTML.jpg)

图 5-6

左连接结果

## 外连接

之前我们提到，在表关系为一对一或一对多的情况下，SAS 排序/合并返回的结果集与`PROC SQL`外连接的结果集相同。此示例的结果与 SAS 排序/合并的结果相同。数据步源程序请参见清单 5-3。

清单 5-14 演示了如何使用`how='outer'`参数选择`left`和`right`表中的所有行来执行外连接。

```
>>> merge_lr = pd.merge(left, right, on="ID", how="outer", sort=True)
>>> print(merge_lr)
ID       Name Gender   Dept  Salary
0  228     Benito      F    Mfg  62,000
1  299   Rudelich      M  Sales  39,800
2  321   Morrison      M  Sales     NaN
3  321   Morrison      M  Sales     NaN
4  442  Sirignano      F  Admin  44,345
5  446  Harbinger      M    Mfg  51,290
6  871        NaN    NaN    NaN  70,000
7  882     Onieda      F  Admin     NaN
8  929     Gunter      M    Mfg  45,650
Listing 5-14
pandas Outer Join
```

清单 5-15 展示了`PROC SQL`外连接。

```
4  proc sql;
5     select coalesce(left.id, right.id)
6           ,name
7           ,dept
8           ,salary
9      from left
10 full join
11      right
12 on left.id=right.id;
13 quit;
Listing 5-15
PROC SQL Outer Join
```

返回`left`和`right`表中的所有行。如果`id`变量没有匹配的值，则这些值将被设置为缺失值。

图 5-7 显示了使用`PROC SQL`对`left`和`right`表进行外连接的结果集。

![../images/440803_1_En_5_Chapter/440803_1_En_5_Fig7_HTML.jpg](img/440803_1_En_5_Fig7_HTML.jpg)

图 5-7

PROC SQL 外连接



## 右连接不匹配键

到目前为止，示例均基于在待连接数据中查找匹配的键值。接下来的三个示例将说明键值不匹配时的数据连接情况。

每个 SQL 连接要么是笛卡尔积连接，要么是笛卡尔积连接的子集。在涉及不匹配键值的情况下，需要某种形式的 `WHERE` 处理。SAS 的 DATA 步及其 `IN=` 和相关的 `IF` 处理逻辑，是此类过滤的常见模式。使用带有 `WHERE` 子句的 `PROC SQL` 也是一种常用方法。

接下来的三个示例将说明 pandas 的 `merge()` 方法中的 `indicator=` 参数，作为 SAS 的 `IN=` 数据集选项的对应物。对于 pandas，过滤过程基于 `indicator=` 的值进行布尔比较。

请参考清单 5-16。

```
4  data r_join_nmk;
5  merge left(in=l)
6         right(in=r);
7  by id;

9  if (l=0 and r=1) then output;
10 run;
NOTE: There were 8 observations read from the dataset WORK.LEFT.
NOTE: There were 6 observations read from the dataset WORK.RIGHT.
NOTE: The dataset WORK.R_JOIN_NMK has 1 observations and 5 variables.
清单 5-16
右表中不匹配键的 DATA 步
```

语句

```
if (l=0 and r=1) then output;
```

充当一个 `WHERE` 过滤器，在两个数据集的 `id` 列上进行匹配，结果是从 `right` 数据集中选出在 `left` 数据集中没有匹配值的行。

要在 DataFrame 上执行不匹配键的右连接，请使用 `merge()` 方法的 `indicator=` 参数。此参数会向输出的 DataFrame 添加一列，默认列名为 `_merge`，作为每行来源的指示器。其返回值为

```
left_only
right_only
both
```

通过对 `indicator=` 的值应用布尔过滤器，我们复制了 SAS 的 `IN=` 数据集选项在合并操作中的行为。请参考清单 5-17。

```
>>> nomatch_r = pd.merge(left, right, on="ID", how="outer", sort=False, indicator="in_col")
>>> print('\n',
...       nomatch_r,
...       '\n')
ID       Name Gender   Dept  Salary      in_col
0  929     Gunter      M    Mfg  45,650        both
1  446  Harbinger      M    Mfg  51,290        both
2  228     Benito      F    Mfg  62,000        both
3  299   Rudelich      M  Sales  39,800        both
4  442  Sirignano      F  Admin  44,345        both
5  321   Morrison      M  Sales     NaN   left_only
6  321   Morrison      M  Sales     NaN   left_only
7  882     Onieda      F  Admin     NaN   left_only
8  871        NaN    NaN    NaN  70,000  right_only
>>> nomatch_r[(nomatch_r['in_col'] == 'right_only')]
ID Name Gender Dept  Salary      in_col
8  871  NaN    NaN  NaN  70,000  right_only
清单 5-17
pandas 右连接不匹配键
```

在此示例中，`indicator=` 参数将 `in_col` 列添加到了 `nomatch_r` DataFrame 中。我们打印 `nomatch_r` DataFrame 作为中间步骤，以显示由 `indicator=` 参数添加的 `in_col` 列的值。

布尔表达式

```
nomatch_r[(nomatch_r['in_col'] == 'right_only')]
```

是一个子集操作，用于创建 `nomatch_r` DataFrame，其布尔测试为

```
(nomatch_r['in_col'] == 'right_only')
```

选择 `in_col` 列值为 `'right_only'` 的行。

清单 5-17 示例的 SAS 对应物，只需在清单 5-10 的示例中添加一个 `WHERE` 过滤器即可生成。如清单 5-18 所示。

```
4  proc sql;
5     select coalesce(left.id, right.id) as id
6           ,name
7           ,dept
8           ,gender
9           ,salary

11  from left
12      right join right on left.ID = right.ID
13  where left.ID is NULL;
14  quit;
清单 5-18
PROC SQL RIGHT JOIN 不匹配键
```

`WHERE` 子句返回 `right` 表中那些在 `left` 表中没有匹配 `id` 值的行。从 `left` 表返回的列被设置为缺失值。

图 5-8 显示了结果集。

![../images/440803_1_En_5_Chapter/440803_1_En_5_Fig8_HTML.jpg](img/440803_1_En_5_Fig8_HTML.jpg)

图 5-8

PROC SQL 右连接无匹配键

## 左连接不匹配键

要查找 `left` 表中不匹配的键值，请参考清单 5-19。

```
4  data l_join_nmk;
5  merge left(in=l)
6        right(in=r);
7  by id;

9  if (l=1 and r=0) then output;
10 run;
NOTE: There were 8 observations read from the dataset WORK.LEFT.
NOTE: There were 6 observations read from the dataset WORK.RIGHT.
NOTE: The dataset WORK.L_JOIN_NMK has 3 observations and 5 variables.
清单 5-19
左表中不匹配键的 DATA 步
```

语句

```
if (l=1 and r=0) then output;
```

与清单 5-16 中的情况相反。`IF` 语句充当一个 `WHERE` 过滤器，在两个数据集的 `id` 列上进行匹配，结果仅从 `left` 数据集中选出在 `right` 数据集中没有匹配 `id` 值的观测。

在 `left` DataFrame 中查找不匹配的键值如清单 5-20 所示。请注意，对 `merge()` 方法的调用与清单 5-17 中所示相同；但是，在此例中，我们创建了 `nomatch_l` DataFrame，并且后续的过滤逻辑有所不同。

```
>>> nomatch_l = pd.merge(left, right, on="ID", how="outer", sort=False, indicator="in_col")
>>> nomatch_l = nomatch_l[(nomatch_l['in_col'] == 'left_only')]
>>>
>>> print('\n',
...        nomatch_l,
...       '\n')
ID      Name Gender   Dept Salary     in_col
5  321  Morrison      M  Sales    NaN  left_only
6  321  Morrison      M  Sales    NaN  left_only
7  882    Onieda      F  Admin    NaN  left_only
清单 5-20
pandas 左连接不匹配键
```

语句

```
nomatch_l = nomatch_l[(nomatch_l['in_col'] == 'left_only')]
```

是创建 `nomatch_l` DataFrame 的子集逻辑，其布尔测试为

```
(nomatch_l['in_col'] == 'left_only')
```

选择 `in_col` 列值为 `'left_only'` 的行。

同样的结果集只需在清单 5-13 的示例中添加一个 `WHERE` 过滤器即可生成。如清单 5-21 所示。

```
4 proc sql;
5 select coalesce(left.id, right.id) as id
6          ,name
7          ,dept
8          ,gender
9          ,salary
10      from left
11 left join
12     right
13 on left.id = right.id
14 where right.id is null;
15 quit;
清单 5-21
PROC SQL 左连接不匹配键
```

`WHERE` 子句返回 `left` 表中那些在 `right` 表中没有匹配 `id` 值的行。从 `right` 表返回的列被设置为缺失值。

图 5-9 显示了结果集。

![../images/440803_1_En_5_Chapter/440803_1_En_5_Fig9_HTML.jpg](img/440803_1_En_5_Fig9_HTML.jpg)

图 5-9

PROC SQL 左连接不匹配键



## 外连接不匹配键

外连接不匹配键会返回每个数据集中与另一个数据集键不匹配的行。要查找 `left` **或** `right` 数据集中不匹配的键值，请参考代码清单 5-22。

```
4  data outer_nomatch_both;
5      merge left (in=l)
6            right (in=r);
7      by id;

9  if (l=0 or r=0) then output;
10 run;
NOTE: There were 8 observations read from the dataset WORK.LEFT.
NOTE: There were 6 observations read from the dataset WORK.RIGHT.
NOTE: The dataset WORK.OUTER_NOMATCH_BOTH has 4 observations and 5 variables.
代码清单 5-22
数据步外连接两个数据集中的不匹配键
```

语句

```
if (l=0 or r=0) then output;
```

其作用类似于一个 `WHERE` 过滤器，它匹配两个数据集中的 `id` 列，返回 `left` 数据集中与 `right` 数据集无匹配值的行，**或**返回 `right` 数据集中与 `left` 数据集无匹配值的行。

要在两个 DataFrame 中查找不匹配的键，需要执行外连接，并使用相应的过滤器来识别空值或缺失值。请参考代码清单 5-23。

```
>>> nomatch_both = pd.merge(left, right, on="ID", how="outer", sort=False, indicator="in_col")
>>> print('\n',
...       nomatch_both,
...       '\n')
ID       Name Gender   Dept  Salary      in_col
0  929     Gunter      M    Mfg  45,650        both
1  446  Harbinger      M    Mfg  51,290        both
2  228     Benito      F    Mfg  62,000        both
3  299   Rudelich      M  Sales  39,800        both
4  442  Sirignano      F  Admin  44,345        both
5  321   Morrison      M  Sales     NaN   left_only
6  321   Morrison      M  Sales     NaN   left_only
7  882     Onieda      F  Admin     NaN   left_only
8  871        NaN    NaN    NaN  70,000  right_only
>>>
>>> nomatch_both[(nomatch_both['in_col'] == 'right_only') |
...              (nomatch_both['in_col'] == 'left_only')]
ID      Name Gender   Dept  Salary      in_col
5  321  Morrison      M  Sales     NaN   left_only
6  321  Morrison      M  Sales     NaN   left_only
7  882    Onieda      F  Admin     NaN   left_only
8  871       NaN    NaN    NaN  70,000  right_only
代码清单 5-23
pandas 外连接两个数据集中的不匹配键
```

`nomatch_both` DataFrame 保存了外连接产生的行。`indicator=` 参数向 DataFrame 添加了 `in_col` 列，该列包含的值可通过布尔测试来识别空值。

语句

```
nomatch_both[(nomatch_both['in_col'] == 'right_only') |
(nomatch_both['in_col'] == 'left_only')]
```

是用于创建 `nomatch_both` DataFrame 的过滤逻辑，其中的布尔测试

```
(nomatch_both['in_col'] == 'right_only') |
(nomatch_both['in_col'] == 'left_only')
```

会选择 `in_col` 列值为 `'left_only'` **或** `in_col` 列值为 `'right_only'` 的行。

另一种更 Pythonic 的布尔表达式是

```
nomatch_both = nomatch_both[nomatch_both["in_col"] != 'both']
```

它会选择 `in_col` 列值**不是** `'both'` 的行。

代码清单 5-24 演示了如何在 `right` 和 `left` 两个表中查找不匹配的键值。

```
4 proc sql;
5    select coalesce(left.id, right.id)
6          ,name
7          ,dept
8          ,salary
9     from left
10 full join
11    right
12 on left.id=right.id
13 where left.id ne right.id;
14 quit;
代码清单 5-24
PROC SQL 外连接两个表中的不匹配键
```

`WHERE` 子句返回 `left` 表中在 `right` 表中没有匹配 `id` 值的行，**以及** `right` 表中在 `left` 表中没有匹配 `id` 值的行。图 5-10 显示了 `PROC SQL` 的输出。

![../images/440803_1_En_5_Chapter/440803_1_En_5_Fig10_HTML.jpg](img/440803_1_En_5_Fig10_HTML.jpg)

图 5-10

在两个表中找到的外连接不匹配键

## 验证键

作为任何数据管理任务的一部分，必须理解被连接或合并的表之间的关系。例如，如果原本认为具有唯一键值的表实际上包含非唯一键值，那么预期的连接结果可能不正确。幸运的是，pandas 库和 SAS 都有方法可以在需要时检测并强制连接键的唯一性。请参考代码清单 5-25。

```
>>> dups = pd.merge(left, right, on="ID", how="outer", sort=False, validate="one_to_one" )
pandas.errors.MergeError: Merge keys are not unique in left dataset; not a one-to-one merge
代码清单 5-25
pandas 验证 1:1 关系
```

在此示例中，`validate=` 参数用于确定合并是否为指定类型的关系。`validate=` 的有效值包括：

*   `one_to_one` 或 `1:1`：检查左右两个 DataFrame 中的键是否唯一。
*   `one_to_many` 或 `1:m`：检查左侧 DataFrame 中的键是否唯一。
*   `many_to_one` 或 `m:1`：检查右侧 DataFrame 中的键是否唯一。
*   `many_to_many` 或 `m:m`：允许，但不会进行检查。

默认值为 `None`。在此示例中，`validate=`“`one_to_one`” 会引发 `pandas.errors.MergeError`，并报告左侧 DataFrame 中的合并键 `ID` 不唯一。



## 基于索引的连接

回顾第 4 章“索引与分组”，我们详细介绍了将索引用作 DataFrame 行标签的方法。pandas 库实现了 `join()` 方法，用于将两个不同索引的 DataFrame 的列合并到一个 DataFrame 中。实际上，`join()` 方法是在 DataFrame 缺少索引（除了默认的 RangeIndex）或键列名称不同的情况下，调用 `merge()` 方法的一种便捷方式。

请参考代码清单 5-26。在此示例中，`left` 和 `right` DataFrame 使用索引来标记行。

```
>>> import pandas as pd
>>> left = pd.DataFrame(
...    { 'Style'  :  ['S1', 'S2', 'S3', 'S4'],
...      'Size'   :  ['SM', 'MD', 'LG', 'XL']},
...      index =     ['01', '02', '03', '05'])
>>> right = pd.DataFrame(
...    { 'Color' :  ['Red', 'Blue', 'Cyan', 'Pink'],
...      'Brand' :  ['X', 'Y', 'Z', 'J']},
...      index =    ['01', '02', '03', '04'])
>>> print(left)
Style Size
01    S1   SM
02    S2   MD
03    S3   LG
05    S4   XL
>>> print(right)
Color Brand
01   Red     X
02  Blue     Y
03  Cyan     Z
04  Pink     J
>>>
>>> df1 = left.join(right, how="left")
>>> print(df1)
Style Size Color Brand
01    S1   SM   Red     X
02    S2   MD  Blue     Y
03    S3   LG  Cyan     Z
05    S4   XL   NaN   NaN
代码清单 5-26
对带索引的 DataFrame 执行左连接
```

此示例创建了 `left` DataFrame，使用一个 Python 值列表，并将值 '01'、'02'、'03' 和 '05' 分配为行标签。类似地，`right` DataFrame 创建时也带有一个索引作为行标签，即 '01' 到 '04'。`df1` DataFrame 通过调用 `join()` 方法创建，该方法可以基于索引（如本例所示）或指定的键列进行连接。

在此示例中，对 `join()` 方法的调用执行了默认的左连接，参数为 `how='left'`。

两个 DataFrame 的索引都会根据所调用的连接类型，保留在新的 `df1` DataFrame 中。请注意 `print()` 函数如何在 `df1` DataFrame 中将索引列显示为行标签。

我们可以体会到 `join()` 方法作为 `merge()` 方法的便捷替代，减少了所需的输入量，因为要产生相同结果，对应的语法是：

```
df1 = left.merge(right, how="left", left_index=True, right_index=True)
```

`join()` 方法提供了四种连接方式：

*   **左连接**：使用调用 DataFrame 的索引，如果指定了键列，则使用该键列。这是默认的 join() 方法。
*   **右连接**：使用另一个 DataFrame 的索引。
*   **外连接**：返回调用 DataFrame 索引与另一个 DataFrame 索引的并集，并对索引进行排序。
*   **内连接**：返回调用 DataFrame 索引与另一个 DataFrame 索引的交集，并保留调用 DataFrame 索引的顺序。

请参考代码清单 5-27。

```
>>> df2 = left.join(right, how="outer")
>>> print(df2)
Style Size Color Brand
01    S1   SM   Red     X
02    S2   MD  Blue     Y
03    S3   LG  Cyan     Z
04   NaN  NaN  Pink     J
05    S4   XL   NaN   NaN
代码清单 5-27
对带索引的 DataFrame 执行外连接
```

参数 `how='outer'` 启用了外连接。

对带索引的 DataFrame 执行内连接操作如代码清单 5-28 所示。

```
>>> df3 = left.join(right, how="inner")
>>> print(df3)
Style Size Color Brand
01    S1   SM   Red     X
02    S2   MD  Blue     Y
03    S3   LG  Cyan     Z
代码清单 5-28
对带索引的 DataFrame 执行内连接
```

在代码清单 5-27 和代码清单 5-28 中，标记行的索引都是连接键，并且仍然是连接后 DataFrame 的一部分。

## 将键列与索引连接

在 DataFrame 没有索引的情况下，使用 `on=` 参数来标识连接操作中使用的键列。请注意代码清单 5-29 中，左侧 DataFrame 没有索引，而右侧 DataFrame 有索引。

```
>>> left = pd.DataFrame(
...    {'Style'  :  ['S1', 'S2', 'S3', 'S4'],
...     'Size'   :  ['SM', 'MD', 'LG', 'XL'],
...     'Key'    :  ['01', '02', '03', '05']})
>>> right = pd.DataFrame(
...    {'Color' :  ['Red', 'Blue', 'Cyan', 'Pink'],
...     'Brand' :  ['X', 'Y', 'Z', 'J']},
...      index =   ['01', '02', '03', '04'])
>>> print(left)
Style Size Key
0    S1   SM  01
1    S2   MD  02
2    S3   LG  03
3    S4   XL  05
>>> print(right)
Color Brand
01   Red     X
02  Blue     Y
03  Cyan     Z
04  Pink     J
>>>
>>> df4 = left.join(right, on="Key", how="outer")
>>> print(df4)
Style Size Key Color Brand
0    S1   SM  01   Red     X
1    S2   MD  02  Blue     Y
2    S3   LG  03  Cyan     Z
3    S4   XL  05   NaN   NaN
3   NaN  NaN  04  Pink     J
代码清单 5-29
将键列与索引进行外连接
```

`on=` 参数将右侧 DataFrame 中名为 `Key` 的列标识为连接键，该键与左侧 DataFrame 的索引一起用作连接键。

如前所述，`join()` 方法是调用 `merge()` 方法将带索引的 DataFrame 与不带索引的 DataFrame 进行连接的便捷方式。代码清单 5-29 的相同结果集也可以通过代码清单 5-30 生成。

```
>>> df5 = pd.merge(left, right, left_on="Key", how="outer", right_index=True)
>>>
>>> print(df5)
Style Size Key Color Brand
0    S1   SM  01   Red     X
1    S2   MD  02  Blue     Y
2    S3   LG  03  Cyan     Z
3    S4   XL  05   NaN   NaN
3   NaN  NaN  04  Pink     J
代码清单 5-30
将键列与索引进行合并
```

在此示例中，参数 `how='outer'` 要求执行外连接，使用 `left_on='Key'` 参数指定左侧 DataFrame 上的连接键。参数 `right_index=True` 指定右侧 DataFrame 上的索引作为连接键。



## 更新操作

当存在包含原始数据值的主表时，会使用更新操作。事务数据集通常与主数据集形状相同，包含用于更新主数据集的新值。在 SAS 中，事务数据集中与主数据集中任何观测都不匹配的观测将成为新观测。首先观察清单 5-31 中 SAS UPDATE 语句的行为。

```
4 data master;
5    input ID salary;
6 list;
7 datalines;
RULE:       --+--1--+--2--+--3--+--4--+--
8           023 45650
9           088 55350
10          099 55100
11          111 61625
NOTE: 数据集 WORK.MASTER 包含 4 个观测和 2 个变量。
12 ;;;;

14 data trans;
15 infile datalines dlm=',';
16 input ID
17       salary
18       bonus;
19 list;
20  datalines;
RULE:       --+--1--+--2--+--3--+--4--+--
21        023, 45650, 2000
22        088, 61000,
23        099, 59100,
24        111, 61625, 3000
25        121, 50000,
NOTE: 数据集 WORK.TRANS 包含 5 个观测和 3 个变量。
26 ;;;;
27 data new_pay;
28    update master(rename=(salary = old_salary))
29    trans (rename=(salary = new_salary));
30 by id;
31 run;
NOTE: 从数据集 WORK.MASTER 读取了 4 个观测。
NOTE: 从数据集 WORK.TRANS 读取了 5 个观测。
NOTE: 数据集 WORK.NEW_PAY 包含 5 个观测和 4 个变量。

33 proc print data=new_pay;
34    id ID;
35 run;
清单 5-31
SAS 更新操作
```

SAS 的 `UPDATE` 语句通过将 `transact` 数据集中的事务值应用到 `master` 数据集来创建 `new_pay` 数据集。需要一个 `BY` 变量。由于 `ID` 值在输入时已按排序顺序读取，因此在此示例中无需调用 `PROC SORT`。

`transact` 数据集中变量的所有非缺失值都会替换 `master` 数据集中的相应值。使用 `RENAME` 语句重命名 `salary` 变量，以显示 `UPDATE` 操作的效果。生成的 `new_pay` 数据集如图 5-11 所示。

![../images/440803_1_En_5_Chapter/440803_1_En_5_Fig11_HTML.jpg](img/440803_1_En_5_Fig11_HTML.jpg)

图 5-11

SAS 更新结果

在此示例中，`master` 数据集不包含 `bonus` 变量。由于 `transact` 数据集包含 `bonus` 变量，因此它会被应用到 `new_pay` 数据集。

pandas 的 `update()` 方法用于使用另一个 DataFrame 中的非 `NA` 值来修改 DataFrame 的值。与 SAS 不同，`update()` 方法对调用它的 DataFrame（在本例中为 `master` DataFrame）执行就地更新。SAS 的 `UPDATE` 语句强制创建一个新数据集，并且不会修改 `master` 数据集。要理解这些差异，请参考清单 5-32。

```
>>> import numpy as np
>>> master = pd.DataFrame({'ID': ['023', '088', '099', '111'],
...                'Salary': [45650, 55350, 55100, 61625]})
>>> trans = pd.DataFrame({'ID': ['023', '088', '099', '111', '121'],
...          'Salary': [45650, 61000, 59100, 61625, 50000],
...           'Bonus': [2000, np.NaN , np.NaN, 3000, np.NaN]})
>>> print(master)
ID  Salary
0  023   45650
1  088   55350
2  099   55100
3  111   61625
>>> print(trans)
ID  Salary   Bonus
0  023   45650  2000.0
1  088   61000     NaN
2  099   59100     NaN
3  111   61625  3000.0
4  121   50000     NaN
>>> master.update(trans)
>>> print(master)
ID  Salary
0  023   45650
1  088   61000
2  099   59100
3  111   61625
清单 5-32
DataFrame update() 方法
```

`master` DataFrame 调用 `update()` 方法，使用 `trans` DataFrame 中的值来更新非 `NA` 值。`update()` 方法的默认连接操作是左连接，这解释了为什么 `ID` 为 121 的行不在更新后的 `master` DataFrame 中。该行仅存在于 `trans` DataFrame 中。这也解释了为什么 `trans` DataFrame 中的 `Bonus` 列不是 `master` DataFrame 更新的一部分。

另一种方法是尝试调用 DataFrame 的 `update()` 方法，并将 `how=` 参数设置为 `outer`。不幸的是，这会引发 `NotImplementedError: Only left join is supported` 错误，如清单 5-33 所示。（要运行此示例，请从清单 5-32 复制并粘贴用于定义 `left` 和 `right` DataFrame 的代码。）请记住，`update()` 方法执行就地更新。

```
>>> master.update(trans, join="outer")
NotImplementedError: Only left join is supported
清单 5-33
DataFrame update() 外连接
```

正确的替代方法是调用 `merge()` 方法，如清单 5-34 所示。

```
>>> master = pd.DataFrame({'ID2': ['023', '088', '099', '111'],
...           'Salary2': [45650 , 55350, 55100, 61625]})
>>> trans = pd.DataFrame({'ID2': ['023' , '088', '099', '111', '121'],
...           'Salary2': [45650 , 61000, 59100, 61625, 50000],
...                     'Bonus2': [2000 , np.NaN, np.NaN, 3000, np.NaN]})
>>> df6 = pd.merge(master, trans,
...                on='ID2', how="outer",
...                suffixes=('_Old','_Updated' ))
>>> print(df6)
ID2  Salary2_Old  Salary2_Updated  Bonus2
0  023      45650.0            45650  2000.0
1  088      55350.0            61000     NaN
2  099      55100.0            59100     NaN
3  111      61625.0            61625  3000.0
4  121          NaN            50000     NaN
清单 5-34
使用 merge() 方法更新 DataFrame
```

`on='ID2'` 参数使用 `master` 和 `trans` DataFrame 共有的 `ID` 列作为连接键。`how='outer'` 参数执行外连接，`suffixes=('_Old','_Updated' )` 为两个 DataFrame 中同名的列添加后缀，以消除 DataFrame 列贡献的歧义。



## 条件更新

在某些情况下，需要根据条件进行更新。SAS 用户习惯于使用 IF/THEN/ELSE 逻辑进行条件更新。为了帮助理解这种逻辑在 pandas 中的运作方式，我们使用两个示例。第一个示例定义了一个 Python 函数，用于根据 `df6` DataFrame 中的 `Salary2_Updated` 列有条件地计算税率。这个示例对 SAS 用户来说会非常熟悉。它使用带有 if/else 逻辑的行迭代来计算新的 `Taxes` 列。

第二种方法是性能更优的方式，即使用 `loc()` 索引器将计算值应用到 DataFrame。

从代码清单 5-35 开始。第一步是将代码清单 5-34 中创建的 `df6` DataFrame 复制到一个名为 `df7` 的 DataFrame。

```
>>> #将 df6 复制到 df7，用于第二个示例
... df7 = df6.copy()
>>> print(df6)
ID2  Salary2_Old  Salary2_Updated  Bonus2
0  023      45650.0            45650  2000.0
1  088      55350.0            61000     NaN
2  099      55100.0            59100     NaN
3  111      61625.0            61625  3000.0
4  121          NaN            50000     NaN
>>> def calc_taxes(row):
...     if row['Salary2_Updated'] <= 50000:
...         val = row['Salary2_Updated'] * .125
...     else:
...         val = row['Salary2_Updated'] * .175
...     return val
...
>>> df6['Taxes'] = df6.apply(calc_taxes, axis=1)
>>> print(df6)
ID2  Salary2_Old  Salary2_Updated  Bonus2      Taxes
0  023      45650.0            45650  2000.0   5706.250
1  088      55350.0            61000     NaN  10675.000
2  099      55100.0            59100     NaN  10342.500
3  111      61625.0            61625  3000.0  10784.375
4  121          NaN            50000     NaN   6250.000
代码清单 5-35
使用函数进行条件性 DataFrame 列更新
```

此示例定义了 `calc_taxes` 函数，该函数将被应用于遍历 DataFrame 的行。`row` 变量是函数定义中的局部变量，在调用时返回 `val` 对象的值。该函数包含两个条件：`if` 和 `else`。如果需要级联一系列 `if` 语句，则在第一个 `if` 语句之后使用 `elif` 关键字。

`if` 和 `else` 语句定义了 `Taxes` 列：当 `Salary2_Updated` 的值小于或等于 50,000 美元时，按 12.5% 的税率计算。否则，税率为 17.5%。

语句

```
df6['Taxes'] = df6.apply(calc_taxes, axis=1)
```

通过调用 `apply` 函数并传入 `calc_taxes` 函数，在 `df6` DataFrame 中创建了 `Taxes` 列，其中 `axis=1` 参数表示该函数沿列方向应用。

第二种条件更新的方法使用 `.loc` 索引器，如代码清单 5-36 所示。

```
>>> df7.loc[df7['Salary2_Updated'] <= 50000, 'Taxes'] = df7.Salary2_Updated * .125
>>> df7.loc[df7['Salary2_Updated'] >  50000, 'Taxes'] = df7.Salary2_Updated * .175
>>> print(df7)
ID Salary2_Old Salary2_Updated  Bonus2      Taxes
0  023     45650.0           45650  2000.0   5706.250
1  088     55350.0           61000     NaN  10675.000
2  099     55100.0           59100     NaN  10342.500
3  111     61625.0           61625  3000.0  10784.375
4  121         NaN           50000     NaN   6250.000
代码清单 5-36
使用 loc() 索引器进行条件性 DataFrame 更新
```

这里有两个条件：对于 `Salary2_Updated` 列小于或等于 50,000 美元的情况，税率为 12.5%，对应代码为：

```
df7.loc[df7['Salary2_Updated'] <=50000, 'Taxes'] = df7.Salary2_Updated * .125
```

理解这条语句的一种方式是，将逗号 (,) 左侧的语法视为类似于 `WHERE` 子句。`df7` DataFrame 调用 `loc()` 索引器来查找条件 `df7['Salary2_Updated']` 小于或等于 50,000 美元的行。逗号右侧是当条件为 `True` 时的赋值操作：`Taxes` 列（在 DataFrame 上创建）的值按 `Salary2_Updated` 列中值的 12.5% 计算。

第二个条件，对于 `Salary2_Updated` 列大于 50,000 美元的情况，税率为 17.5%，对应代码为：

```
df7.loc[df7['Salary2_Updated'] >50000, 'Taxes'] = df7.Salary2_Updated * .175
```

其工作方式类似。

具体来说，`loc()` 索引器会创建一个布尔掩码，用于索引 DataFrame 并返回满足逻辑条件的那些行。这在代码清单 5-37 中进行了说明。对于逻辑条件 `df7['Salary2_Updated'] <= 50000`，仅当布尔掩码返回 `True` 时，该值才乘以 0.125。同样，对于逻辑条件 `df7['Salary2_Updated'] > 50000`，该值乘以 0.175。

```
>>> nl = '\n'
>>>
>>> print(nl,
...       "布尔掩码 'Salary2_Updated' <= 50000",
...       nl,
...       df7['Salary2_Updated'] <= 50000,
...       nl,
...       "布尔掩码 'Salary2_Updated' > 50000",
...       nl,
...   df7['Salary2_Updated'] > 50000)
布尔掩码 'Salary2_Updated' <= 50000
0     True
1    False
2    False
3    False
4     True
Name: Salary2_Updated, dtype: bool
布尔掩码 'Salary2_Updated' > 50000
0     False
1     True
2     True
3     True
4     False
Name: Salary2_Updated, dtype: bool
代码清单 5-37
逻辑条件的布尔掩码
```

使用 SAS Data Step 进行条件更新的示例见代码清单 5-38。

```
4 data calc_taxes;
5    set new_pay;
6    if new_salary <= 50000 then
7       taxes = new_salary * .125;
8    else taxes = new_salary * .175;
9 run;
NOTE: 从数据集 WORK.NEW_PAY 中读取了 5 个观测值。
NOTE: 数据集 WORK.CALC_TAXES 包含 5 个观测值和 5 个变量。
10 proc print data=calc_taxes;
11    id ID;
12 run;
代码清单 5-38
SAS 条件更新
```

SAS 的 `IF/ELSE` 语句类似于代码清单 5-35 中定义 `calc_taxes` 函数的 Python 函数。

图 5-12 使用 `PROC PRINT` 显示新创建的 `taxes` 变量。

![../images/440803_1_En_5_Chapter/440803_1_En_5_Fig12_HTML.jpg](img/440803_1_En_5_Fig12_HTML.jpg)

图 5-12

SAS 条件更新



## 拼接

pandas 库实现的 `concat()` 方法，其行为类似于 SAS 的 `SET` 语句。它用于在行方向和列方向上“粘合”DataFrame，类似于 SAS 的 `MERGE` 语句。这里我们考察它作为 SAS `SET` 语句类比时的行为。

`concat()` 方法的签名是

```
pd.concat(objs, axis=0, join="outer", join_axes=None,
ignore_index=False, keys=None, levels=None,
names=None, verify_integrity=False,
sort=None, copy=True)
```

首先创建清单 5-39 中所示的示例 DataFrame。

```
>>> loc1 = pd.DataFrame({'Onhand': [21, 79, 33, 81],
...                       'Price': [17.99, 9.99, 21.00, .99]},
...                        index = ['A0', 'A1', 'A2', 'A3'])
>>>
>>> loc2 = pd.DataFrame({'Onhand': [12, 33, 233, 45],
...                       'Price': [21.99, 18.00, .19, 23.99]},
...                        index = ['A4', 'A5', 'A6', 'A7'])
>>>
>>> loc3 = pd.DataFrame({'Onhand': [37, 50, 13, 88],
...                       'Price': [9.99, 5.00, 22.19, 3.99]},
...                        index = ['A8', 'A9', 'A10', 'A11'])
>>> frames = [loc1, loc2, loc3]
>>> all = pd.concat(frames)
>>> print(all)
Onhand  Price
A0       21  17.99
A1       79   9.99
A2       33  21.00
A3       81   0.99
A4       12  21.99
A5       33  18.00
A6      233   0.19
A7       45  23.99
A8       37   9.99
A9       50   5.00
A10      13  22.19
A11      88   3.99
清单 5-39
用于 concat() 方法的 DataFrame
```

此示例使用 `DataFrame()` 方法创建了三个 DataFrame：`loc1`、`loc2` 和 `loc3`。这些对象被放入一个 Python 列表，并通过以下语法赋值给 `frames` 对象：

```
frames = [loc1, loc2, loc3]
```

通过以下语法调用 `concat()` 方法来拼接这三个 DataFrame：

```
all = pd.concat(frames)
```

从而创建输出 DataFrame `all`。

对应的 SAS 程序如清单 5-40 所示。它创建了三个 SAS 数据集 `loc1`、`loc2` 和 `loc3`，并使用 `SET` 语句将它们拼接在一起，生成数据集 `all`。

```
4 data loc1;
5 length id $ 3;
6 input id $
7       onhand
8       price;
9 list;
10 datalines;
RULE:       --+--1--+--2--+--3--+--4--+--
12          A0 21 17.19
13          A1 79 9.99
14          A2 33 21
15          A3 81 .99
NOTE: 数据集 WORK.LOC1 有 4 个观测值和 3 个变量。
16  ;;;;
17 data loc2;
18 length id $ 3;
19  input id $
20       onhand
21       price;
22 list;
23 datalines;
RULE:       --+--1--+--2--+--3--+--4--+--
24          A4 12 21.99
25          A5 33 18
26          A6 233 .19
27          A7 45 23.99
NOTE: 数据集 WORK.LOC2 有 4 个观测值和 3 个变量。
28  ;;;;
29  data loc3;
30  length id $ 3;
31  input id $
32        onhand
34        price;
35  list;
36  datalines;
RULE:       --+--1--+--2--+--3--+--4--+--
37          A8 37 9.99
38          A9 50 5
39          A10 13 22.19
40          A11 88 3.99
NOTE: 数据集 WORK.LOC3 有 4 个观测值和 3 个变量。
41 ;;;;
42 data all;

44    set loc1
45        loc2
46        loc3;
47  run;
NOTE: 从数据集 WORK.LOC1 读取了 4 个观测值。
NOTE: 从数据集 WORK.LOC2 读取了 4 个观测值。
NOTE: 从数据集 WORK.LOC3 读取了 4 个观测值。
NOTE: 数据集 WORK.ALL 有 12 个观测值和 3 个变量。
48 proc print data=all;
49   run;
清单 5-40
SAS SET 语句
```

`PROC SQL UNION ALL` 集合运算符是 SAS `SET` 语句的替代方案，用于创建 `all` 表。此示例在清单 5-41 中说明。

```
4 proc sql;
5    create table all as
6 select * from loc1
7    union all
8 select * from loc2
9    union all
10 select * from loc3;
NOTE: 表 WORK.ALL 已创建，包含 12 行和 3 列。

12  select * from all;
13  quit;
清单 5-41
PROC SQL UNION ALL
```

`PROC SQL` 的输出如图 5-13 所示。

![../images/440803_1_En_5_Chapter/440803_1_En_5_Fig13_HTML.jpg](img/440803_1_En_5_Fig13_HTML.jpg)

图 5-13

PROC SQL 创建 ALL 表

`concat()` 方法能够通过提供 `keys=` 参数来构建分层索引，以形成最外层。清单 5-42 说明了此特性。

```
>>> all = pd.concat(frames, keys=['Loc1', 'Loc2', 'Loc3'])
>>> print(all)
Onhand  Price
Loc1 A0       21  17.99
A1       79   9.99
A2       33  21.00
A3       81   0.99
Loc2 A4       12  21.99
A5       33  18.00
A6      233   0.19
A7       45  23.99
Loc3 A8       37   9.99
A9       50   5.00
A10      13  22.19
A11      88   3.99
>>> all.loc['Loc3']
Onhand  Price
A8       37   9.99
A9       50   5.00
A10      13  22.19
A11      88   3.99
清单 5-42
来自 concat() 方法的分层索引
```

有了分层索引，我们可以使用第 4 章“索引和 GroupBy”中讨论的 `loc()` 索引器轻松识别子集。在此示例中，`loc()` 索引器切片出属于原始 `loc3` DataFrame 的那些行。

`IN=` 数据集选项能够唯一标识由特定 SAS 数据集贡献的观测值，如清单 5-43 所示。

```
4 data all;
5 length id $ 3;
6    set loc1 (in=l1)
7        loc2 (in=l2)
8        loc3 (in=l3);
9  if l1 then location = 'Loc1';
10 if l2 then location = 'Loc2';
11 if l3 then location = 'Loc3';
12 run;
NOTE: 从数据集 WORK.LOC1 读取了 4 个观测值。
NOTE: 从数据集 WORK.LOC2 读取了 4 个观测值。
NOTE: 从数据集 WORK.LOC3 读取了 4 个观测值。
NOTE: 数据集 WORK.ALL 有 12 个观测值和 4 个变量。

14  proc print data = all(where=(location='Loc3'));
15     id id;
16     var onhand price;
17  run;
清单 5-43
使用 IN= 的 SET 语句
```

`IF` 语句通过使用 `IN=` 数据集选项来识别哪个数据集贡献了观测值，从而创建 `location` 变量。要识别来自 `loc3` 数据集的观测值，应用 `WHERE=` 过滤器。在此示例中，在调用 `PROC PRINT` 时应用了 `WHERE=(location='Loc3')`。结果显示在图 5-14 中。

![../images/440803_1_En_5_Chapter/440803_1_En_5_Fig14_HTML.jpg](img/440803_1_En_5_Fig14_HTML.jpg)

图 5-14

带有 IN= 选项的 SET 语句

与 SAS `PROC APPEND` 类似，pandas 库提供了一个 `append()` 方法。请考虑清单 5-44。此方法是调用 `concat()` 方法的一种便捷方式。对于 SAS 用户来说，`append()` 方法的语法可能更自然。

```
>>> all_parts = loc1.append([loc2, loc3])
>>> print(all_parts)
Onhand  Price
A0       21  17.99
A1       79   9.99
A2       33  21.00
A3       81   0.99
A4       12  21.99
A5       33  18.00
A6      233   0.19
A7       45  23.99
A8       37   9.99
A9       50   5.00
A10      13  22.19
A11      88   3.99
清单 5-44
pandas append() 方法
```

DataFrame `loc1` 调用 `append()` 方法来追加 `loc2` 和 `loc3` DataFrame。对于此示例，使用 `concat()` 方法的等效语法是：

```
all_parts = pd.concat([loc1, loc2, loc3], join="outer")
```

SAS 使用 `PROC APPEND` 将数据集中的观测值追加到一个基础数据集，如清单 5-45 所示。



```
4 proc append base = loc1
5             data = loc2;
6 run;
NOTE: Appending WORK.LOC2 to WORK.LOC1.
NOTE: There were 4 observations read from the dataset WORK.LOC2.
NOTE: 4 observations added.
NOTE: The dataset WORK.LOC1 has 8 observations and 3 variables.
7 proc append base = loc1
8             data = loc3;
NOTE: Appending WORK.LOC3 to WORK.LOC1.
NOTE: There were 4 observations read from the dataset WORK.LOC3.
NOTE: 4 observations added.
NOTE: The dataset WORK.LOC1 has 12 observations and 3 variables.
9  proc print data=loc1;
10 run;
列表 5-45
SAS PROC APPEND
```

当需要追加多个数据集时，需要多次调用 `PROC APPEND`。在某些情况下，将较小的数据集追加到较大的数据集时，使用追加操作比使用 `SET` 语句性能更佳。`PROC APPEND` 通过将记录指针定位到 `BASE=` 数据集的末尾，从而避免读取该数据集中的观测值。来自 `DATA=` 数据集的观测值会被添加到 `BASE=` 数据集的末尾。图 5-15 显示了追加操作后的 `loc1` 数据集。

![../images/440803_1_En_5_Chapter/440803_1_En_5_Fig15_HTML.jpg](img/440803_1_En_5_Fig15_HTML.jpg)

图 5-15

PROC APPEND 结果

## 查找列的最小值和最大值

一个常见的任务是查找列中的最小值和最大值。pandas 的 `max()` 和 `min()` 方法分别返回列的最小值和最大值。这在列表 5-46 中进行了说明。

```
>>> all_parts['Price'].max()
23.99
>>> all_parts['Price'].min()
0.19
>>> all_parts[all_parts['Price']==all_parts['Price'].max()]
Onhand  Price
A7      45  23.99
列表 5-46
返回 DataFrame 列的最小值和最大值
```

脚本的前两行返回 `all_parts` DataFrame 中 `Price` 列的最大值和最小值。脚本中的那一行使用 `[ ]` 索引器后跟布尔比较，返回 Price 最大值的行。

列表 5-47 使用 `PROC SQL` 演示了相同的逻辑。

```
4 proc sql;
5 select min(price) as Price_min
6      , max(price) as Price_max
7 from loc1;
8 quit;
列表 5-47
返回数据集列的最小值和最大值
```

图 5-16 显示了 `PROC SQL` 的结果集。

![../images/440803_1_En_5_Chapter/440803_1_En_5_Fig16_HTML.jpg](img/440803_1_En_5_Fig16_HTML.jpg)

图 5-16

返回的列最小值和最大值

## 排序

pandas 库和 SAS 都提供了排序方法和用于控制值排序方式的选项。查看列表 5-48。它创建了 df DataFrame，并调用 `sort_values` 属性，该属性使用一个包含列名的 Python 列表来指示多键排序。

```
>>> df = pd.DataFrame({'ID': ['A0', 'A1', 'A2', 'A3', 'A4', '5A', '5B'],
...                   'Age': [21, 79, 33, 81, np.NaN, 33, 33],
...                  'Rank': [1, 2, 3, 3, 4, 5, 6]})
>>> print(df)
ID   Age  Rank
0  A0  21.0     1
1  A1  79.0     2
2  A2  33.0     3
3  A3  81.0     3
4  A4   NaN     4
5  5A  33.0     5
6  5B  33.0     6
>>> df.sort_values(by=['Age', 'Rank'])
ID   Age  Rank
0  A0  21.0     1
2  A2  33.0     3
5  5A  33.0     5
6  5B  33.0     6
1  A1  79.0     2
3  A3  81.0     3
4  A4   NaN     4
列表 5-48
pandas sort_values 属性
```

`sort_values` 属性和 `PROC SORT` 都默认使用升序作为排序顺序。列表 5-49 是使用多键排序调用 `PROC SORT` 的类比示例。当然，也可以使用 `PROC SQL` 和 `ORDER BY` 语句生成相同的数据集。

```
4  data df;
5  length id $ 2;
6  input id $
7        age
8        rank;
9  list;
10  datalines;
RULE:       --+--1--+--2--+--3--+--4--+--
11          A0 21 1
12          A1 79 2
13          A2 33 3
14          A3 81 3
15          A4 .  4
16          5A 33 5
17          5B 33 6
NOTE: The dataset WORK.DF has 7 observations and 3 variables.
18  ;;;;

20 proc sort data = df;
21   by age rank;
22 run;
NOTE: There were 7 observations read from the dataset WORK.DF.
23 proc print data = df;
24    id id;
25 run;
列表 5-49
SAS PROC SORT
```

图 5-17 显示了排序操作的结果。

![../images/440803_1_En_5_Chapter/440803_1_En_5_Fig17_HTML.jpg](img/440803_1_En_5_Fig17_HTML.jpg)

图 5-17

PROC SORT 结果

`PROC SORT` 将缺失值排序为最小的数值。pandas `sort_values` 属性的默认行为是将 `NaN` 排序为最大的数值。`sort_values` 属性具有 `na_position=` 参数，该参数使用 `'first'` 或 `'last'` 值，分别将 `NaN` 放置在 DataFrame 的开头或结尾。

列表 5-50 演示了使用 `sort_values` 属性将默认行为 `'last'` 覆盖为 `'first'`。

```
>>> df.sort_values(by=['Age', 'Rank'], na_position="first")
ID   Age  Rank
4  A4   NaN     4
0  A0  21.0     1
2  A2  33.0     3
5  5A  33.0     5
6  5B  33.0     6
1  A1  79.0     2
3  A3  81.0     3
列表 5-50
将 NaN 排序到 DataFrame 开头
```

`sort_values` 属性和 `PROC SORT` 在排序发生的位置上行为不同。默认情况下，`sort_values` 属性返回一个新的 DataFrame，其 `inplace=` 参数设置为 `False`。相比之下，`PROC SORT` 对数据集进行原地排序，除非使用 `OUT=` 选项指定了输出数据集。

对于使用 `sort_values` 属性的多键排序，升序或降序排序顺序通过 `ascending=` 参数指定，该参数使用 `True` 或 `False`，其数量与 `by=` 参数中列出的值数量相同。例如，查看列表 5-51。

```
>>> df.sort_values(by=['Age', 'Rank'], na_position="first", ascending = (True, False))
ID   Age  Rank
4  A4   NaN     4
0  A0  21.0     1
6  5B  33.0     6
5  5A  33.0     5
2  A2  33.0     3
1  A1  79.0     2
3  A3  81.0     3
列表 5-51
多键升序和降序排序

在这个例子中，`Age` 列按升序排序，`Rank` 列按降序排序。

`PROC SQL` 使用关键字 `DESCENDING` 跟在列名后面，以指示与 `ORDER BY` 一起使用的降序排序顺序。列表 5-52 演示了使用 `DESCENDING` 关键字来改变默认排序顺序。

```
4 proc sql;
5    select * from df
6 order by age, rank descending;
7 quit;
列表 5-52
PROC SQL ORDER BY
```

使用多键排序的 `PROC SQL` 结果如图 5-18 所示。

![../images/440803_1_En_5_Chapter/440803_1_En_5_Fig18_HTML.jpg](img/440803_1_En_5_Fig18_HTML.jpg)

图 5-18

PROC SQL 多键 ORDER BY



## 查找重复项

在某些情况下，数据录入错误会导致重复的数据值、非唯一键值或重复行。在清单 5-25 中，我们讨论了验证表之间的连接关系。`merge()` 方法的验证参数用于验证连接是否为特定类型。这引出了如何查找和删除重复键值的问题。

请参考清单 5-53。该示例演示了如何使用 `duplicated` 属性查找重复的键值。

```
>> print(df)
ID   Age  Rank
0  A0  21.0     1
1  A1  79.0     2
2  A2  33.0     3
3  A3  81.0     3
4  A4   NaN     4
5  5A  33.0     5
6  5B  33.0     6
>>> dup_mask = df.duplicated('Age', keep="first")
>>> df_dups = df.loc[dup_mask]
>>> print(df_dups)
ID   Age  Rank
5  5A  33.0     5
6  5B  33.0     6
清单 5-53
查找 DataFrame 中的重复键
```

`duplicated` 属性返回布尔值，指示重复的行，在此示例中，它仅限于 `Age` 列中的重复值。默认情况下，`duplicated` 属性应用于所有 DataFrame 列。换句话说，其默认行为是识别重复的行。

语句

```
dup_mask = df.duplicated('Age', keep="first")
```

为 `duplicated` 属性定义了一个布尔掩码，使用了 `keep='first'` 参数。`keep=` 参数具有以下三个值：

*   `first`：将除第一次出现之外的重复项标记为 `True`。
*   `last`：将除最后一次出现之外的重复项标记为 `False`。
*   `False`：将所有重复项标记为 `True`。

语句

```
df_dups = df.loc[dup_mask]
```

创建了包含 `Age` 列重复值的 `df_dups` DataFrame。这种条件切片形式在第 4 章“索引与 GroupBy”的“条件切片”部分有详细说明。

## 删除重复项

`drop_duplicates` 属性根据其参数值返回一个去重后的 DataFrame。此功能在清单 5-54 中进行了说明。

```
>> print(df)
ID   Age  Rank
0  A0  21.0     1
1  A1  79.0     2
2  A2  33.0     3
3  A3  81.0     3
4  A4   NaN     4
5  5A  33.0     5
6  5B  33.0     6
>>> df_deduped = df.drop_duplicates('Age', keep = 'first')
>>> print(df_deduped)
ID   Age  Rank
0  A0  21.0     1
1  A1  79.0     2
2  A2  33.0     3
3  A3  81.0     3
4  A4   NaN     4
清单 5-54
删除重复的列值
```

`keep=` 参数的值和行为与 `duplicated` 属性的 `keep=` 参数相同。

类似地，在 SAS 中，`PROC SORT` 的 `NODUPKEY` 和 `NODUPRECS` 选项用于检测和删除重复值。`NODUPKEY` 选项会删除具有重复 `BY` 值的观测。这类似于带有列参数的 `drop_duplicates` 属性。

`PROC SORT NODUPRECORDS` 类似于将 `keep=` 参数设置为 `False` 的 `drop_duplicates` 属性。在这两种情况下，如果发现重复的观测或行，它们都会被消除。

请参考清单 5-55。此示例复现了清单 5-53 和清单 5-54 的逻辑。

```
4 proc sort data = df nodupkey
5    out = df_deduped
6    dupout = df_dups;
7    by age;

9 run;
NOTE: There were 7 observations read from the dataset WORK.DF.
NOTE: 2 observations with duplicate key values were deleted.
NOTE: The dataset WORK.DF_DEDUPED has 5 observations and 3 variables.
NOTE: The dataset WORK.DF_DUPS has 2 observations and 3 variables.
10 proc print data = df;
11    id id;
12 run;
NOTE: There were 7 observations read from the dataset WORK.DF.
13 proc print data = df_dups;
14    id id;
15 run;
NOTE: There were 2 observations read from the dataset WORK.DF_DUPS.
16 proc print data = df_deduped;
17    id id;
18 run;
NOTE: There were 5 observations read from the dataset WORK.DF_DEDUPED.
清单 5-55
SAS 查找并删除重复项
```

在此示例中，`OUT=` 数据集选项创建了 `df_deduped` 数据集，该数据集删除了在 `df` 数据集中找到的 `age` 变量的重复值。如果没有 `OUT=` 选项，`PROC SORT` 将执行原地排序，覆盖 `df` 数据集。`NODUPKEY` 选项会删除 `age` 变量中具有重复 `BY` 值的观测。`DUPOUT=` 选项指定了用于输出重复值的输出数据集。

图 5-19 使用 `PROC PRINT` 显示了包含重复 `age` 值的原始数据集。

![../images/440803_1_En_5_Chapter/440803_1_En_5_Fig19_HTML.jpg](img/440803_1_En_5_Fig19_HTML.jpg)

图 5-19

原始 df 数据集

图 5-20 使用 `PROC PRINT` 显示了使用 `NODUPKEY` 选项找到并通过 `DUPOUT=` 选项写入 `df_dups` 数据集的重复观测。

![../images/440803_1_En_5_Chapter/440803_1_En_5_Fig20_HTML.jpg](img/440803_1_En_5_Fig20_HTML.jpg)

图 5-20

重复的 Age 观测

图 5-21 使用 `PROC PRINT` 显示了去重后的数据集 `df_deduped`。

![../images/440803_1_En_5_Chapter/440803_1_En_5_Fig21_HTML.jpg](img/440803_1_En_5_Fig21_HTML.jpg)

图 5-21

去重后的观测



## 抽样

抽样通常是数据分析中的一项需求。其思路是从总体中选取一个样本，通过分析样本来推断总体情况。在无放回简单随机抽样过程中，每一行被选中的概率相等。一旦被选中，该观测值便无法再次被抽取。清单 5-56 展示了这一概念。

```
>>> np.random.seed(987654)
>>> df = pd.DataFrame({'value': np  .random.randn(360)},
...      index=pd.date_range('1970-01-01', freq="M", periods=360))
>>> print(df.head(5))
value
1970-01-31 -0.280936
1970-02-28 -1.292098
1970-03-31 -0.881673
1970-04-30  0.518407
1970-05-31  1.829087
>>>
>>> samp1 = df.sample(n= 100, replace=False)
>>> samp1.head(5)
value
1993-10-31 -0.471982
1998-04-30 -0.906632
1980-09-30 -0.313441
1986-07-31 -0.872584
1975-01-31  0.237037
>>> print(samp1.shape)
(100, 1)
清单 5-56
从 DataFrame 中进行简单随机抽样
```

`df` DataFrame 是使用 numpy 的 `random.randn` 随机数生成器构建的，它生成了 360 个服从标准正态分布的值，并放入 `value` 列中。`samp1` DataFrame 是通过调用 `sample` 属性并传入 `n=` 参数来设置无放回抽取的行数而创建的。`replace=` 参数默认为 `False`，表示无放回抽样。

清单 5-57 展示了无放回简单随机抽样的相同逻辑。

```
4  data df;
5  do date = '01Jan1970'd to '31Dec2000'd by 31;
6     value = rand('NORMAL');
7     output;
8  end;
9  format date yymmdd10.;
10 run;
NOTE: The dataset WORK.DF has 366 observations and 2 variables.
11 data samp1 (drop = k n);
12 retain k 100 n;
13 if _n_ = 1 then n = total;
14   set df nobs=total;

16  if ranuni(654321) <= k/n then do;
17    output;
18       k = k -1;
19    end;
20 n = n -1;

22 if k = 0 then stop;
23 run;
NOTE: There were 360 observations read from the dataset WORK.DF.
NOTE: The dataset WORK.SAMP1 has 100 observations and 2 variables.
24 proc print data = samp1 (obs=5);
25    id date;
26    var value;
27 run;
清单 5-57
从数据集中进行简单随机抽样
```

`df` 数据集是使用 `DO/END` 块生成的。赋给 `value` 变量的值是从标准正态分布中随机生成的。

`samp1` 数据集是通过读取 `df` 数据集并保留 `k` 变量至所需样本量 100 来创建的。`total` 变量保存了从输入 `df` 数据集中读取的观测值数量，这是通过在 `SET` 语句上使用 `NOBS=` 数据集选项实现的。当从 `df` 数据集中读取第一个观测值时，`n` 变量被赋值为 `total` 变量的值。

`IF-THEN/DO` 块基于这样的逻辑：输入数据集中的每个观测值被选为样本中第一个观测值的概率相等，均为 `k/n`（100/360）。`k` 和 `n` 变量的值每次减一，以达到所需的样本量。如果 `RANUNI` 函数生成的随机数小于或等于 `k/n`，则该观测值被包含在样本中。当 `k`（初始保留值为 100）递减到零 (0) 时，迭代停止。

pandas 的 `sample` 属性使用 `frac=` 参数来包含一部分行，例如，将 30% 的行纳入样本。此功能在清单 5-58 中展示。

```
>>> samp2 = df.sample(frac=.3, replace=True)
>>> print(samp2.head(5))
value
1971-05-31  0.639097
1997-10-31  1.779798
1971-07-31  1.578456
1981-12-31  2.114340
1980-11-30  0.293887
>>> print(samp2.shape)
(108, 1)
清单 5-58
从 DataFrame 中进行有放回的比例抽样
```

`replace=True` 参数表示抽样是有放回的。

## 转换类型

有时，分配给 DataFrame 列的值可能不适合所需的操作。例如，日期值可能被读取为字符串，或者数值被读取为字符串。

pandas 提供了用于转换类型的属性。此功能在清单 5-59 中展示。DataFrame 的 `dtypes` 属性返回列的类型。

```
>>> df8 = pd.DataFrame({'String': ['2', '4', '6', '8'],
...                     'Ints'  : [1, 3, 5, 7]})
>>> df8.dtypes
String    object
Ints       int64
dtype: object
>>> df8['String'] = df8['String'].astype(float)
>>> df8['Ints']  = df8['Ints'].astype(object)
>>> df8.dtypes
String    float64
Ints       object
dtype: object
清单 5-59
转换类型
```

在此示例中，DataFrame `df8` 包含两列，`String` 和 `Ints`，其类型分别为 `object` 和 `int64`。在调用 `astype` 属性后，`String` 和 `Ints` 列的数据类型分别变为 `float64` 和 `object`。第 3 章“pandas 库”中的“列类型”部分提供了有关常见 pandas 类型的更多详细信息。

## 重命名列

清单 5-60 展示了如何调用 DataFrame 的 `rename` 属性来重命名列标签。

```
>>> df8.rename(columns={"String": "String_to_Float",
...                     "Ints": "Ints_to_Object"},
... inplace=True)
>>> print(df8)
String_to_Float Ints_to_Object
0              2.0              1
1              4.0              3
2              6.0              5
3              8.0              7
清单 5-60
重命名列
```

DataFrame 的 `rename` 属性接受字典键值对，其中键是现有的列名，值是新名称。`inplace=` 参数的默认值是 `False`。

## 映射列值

映射列值类似于 PROC FORMAT 提供的功能。映射允许将 DataFrame 列的值转换为关联值，如清单 5-61 所示。

```
>>> dow = pd.DataFrame({"Day_Num":[1,2,3,4,5,6,7]})
>>> dow_map={1:'Sunday',
...        2:'Monday',
...        3:'Tuesday',
...        4:'Wednesday',
...        5:'Thursday',
...        6:'Friday',
...        7:'Saturday'
...       }
>>>
>>> dow["Day_Name"] = dow["Day_Num"].map(dow_map)
>>> print(dow)
Day_Num   Day_Name
0        1     Sunday
1        2     Monday
2        3    Tuesday
3        4  Wednesday
4        5   Thursday
5        6     Friday
6        7   Saturday
清单 5-61
映射列值
```

`dow` DataFrame 的构建方式是其 `Day_Num` 列包含值 1 到 7。`dow_map` 定义了一个字典键值对，其中键与 `Day_Num` 列中的值相对应。字典的值是要映射到这些键的值，在此例中，是星期几的名称。语句

```
dow["Day_Name"] = dow["Day_Num"].map(dow_map)
```

通过为 `Day_Num` 列调用带有 `dow_map` 字典的 `map` 属性，在 `dow` DataFrame 中创建了 `Day_Name` 列。



## 转置

转置通过重新排列 DataFrame 中的值，将列转换为行来创建一个新的 DataFrame。默认情况下，DataFrame 会被原地转置。在大多数情况下，会通过赋值语句创建一个输出的 DataFrame。通过转置现有 DataFrame 来创建新 DataFrame 的方法如代码清单 5-62 所示。

```
>>> uni = {'School'  :  ['NCSU',   'UNC',         'Duke'],
...        'Mascot'  :  ['Wolf',   'Ram',         'Devil'],
...       'Students' :  [22751,     31981,         19610],
...       'City'     :  ['Raleigh', 'Chapel Hill', 'Durham']}
>>> df_uni = pd.DataFrame(data=uni)
>>> print (df_uni)
School Mascot  Students         City
0   NCSU   Wolf     22751      Raleigh
1    UNC    Ram     31981  Chapel Hill
2   Duke  Devil     19610       Durham
>>> df_uni.dtypes
School      object
Mascot      object
Students     int64
City        object
dtype: object
>>>
>>> t_df_uni = df_uni.T
>>> print(t_df_uni)
0            1       2
School       NCSU          UNC    Duke
Mascot       Wolf          Ram   Devil
Students    22751        31981   19610
City      Raleigh  Chapel Hill  Durham
>>> t_df_uni.dtypes
0    object
1    object
2    object
dtype: object
>>>
>>> t_df_uni[0]
School         NCSU
Mascot         Wolf
Students      22751
City        Raleigh
Name: 0, dtype: object
代码清单 5-62
转置一个 DataFrame
```

该示例首先定义了字典 `uni`。语句

```
df_uni = pd.DataFrame(data=uni)
```

使用 `uni` 字典创建了 `df_uni` DataFrame。

创建转置后的 DataFrame 并生成输出 `t_df_uni` DataFrame 的调用语句是

```
t_df_uni = df_uni.T
```

当 DataFrame 包含混合数据类型时（如此例所示），转置后的 DataFrame 列会以对象（字符串）类型返回。原始 `df_uni` DataFrame 中的 `Students` 列是 int64 类型。而转置后 DataFrame 中的 0–2 列则是对象数据类型。

在此示例中，使用 `[ ]` 索引器返回了第 0 列。

代码清单 5-63 演示了如何转置一个 SAS 数据集。

```
4 data df_uni;
5 infile datalines dlm=',';
6        length school $ 4
7               mascot $ 5
8               city $ 11;
9        input school $
10              mascot $
11              students
12              city $;
13  list;
14  datalines;
RULE:       --+--1--+--2--+--3--+--4--+--5
2922        NCSU, Wolf, 22751, Raleigh
2923        UNC, Ram, 31981, Chapel Hill
2924        Duke, Devil, 19610, Durham
NOTE: 数据集 WORK.DF_UNI 包含 3 个观测值和 4 个变量。
15  ;;;;

17 proc print data = df_uni;
18    id school;
19 run;
NOTE: 从数据集 WORK.DF_UNI 中读取了 3 个观测值。

21 proc transpose data = df_uni
22                out = t_df_uni;
23 var school mascot students city;
24 run;
NOTE: 输入数据集中的数值变量将在输出数据集中转换为字符型。
NOTE: 从数据集 WORK.DF_UNI 中读取了 3 个观测值。
NOTE: 数据集 WORK.T_DF_UNI 包含 4 个观测值和 4 个变量。

26 proc print data = t_df_uni;
27    run;
NOTE: 从数据集 WORK.T_DF_UNI 中读取了 4 个观测值。

29 proc sql;
30    select name
31         , type
32    from dictionary.columns
33 where libname="WORK" and memname="T_DF_UNI";
34 quit;
代码清单 5-63
SAS 转置
```

调用 `PROC TRANSPOSE` 会转置输入数据集 `df_uni`，并通过 `OUT=` 选项创建转置后的 `t_df_uni` 数据集。请注意 SAS 日志中的注释

```
输入数据集中的数值变量将在输出数据集中转换为字符型。
```

该注释表明，在此例中，数值变量（即 `student` 变量）被转换为了字符型。`PROC SQL` 代码查询了 SAS 字典表 `COLUMNS`，以显示转置后 `t_df_uni` 数据集的列名和数据类型。

图 5-22 使用 `PROC PRINT` 显示了输入数据集。图 5-23 使用 `PROC PRINT` 显示了转置后的数据集。图 5-24 显示了来自 `DICTIONARY.COLUMNS` 表的 `PROC SQL` 结果。

![../images/440803_1_En_5_Chapter/440803_1_En_5_Fig24_HTML.jpg](img/440803_1_En_5_Fig24_HTML.jpg)

图 5-24

转置数据集的变量类型

![../images/440803_1_En_5_Chapter/440803_1_En_5_Fig23_HTML.jpg](img/440803_1_En_5_Fig23_HTML.jpg)

图 5-23

转置后的输出数据集

![../images/440803_1_En_5_Chapter/440803_1_En_5_Fig22_HTML.jpg](img/440803_1_En_5_Fig22_HTML.jpg)

图 5-22

待转置的输入数据集

## 总结

在本章中，我们探讨了重塑和组织数据所需的各种基本数据管理任务。主要重点是帮助理解如何连接/合并和重塑 DataFrame。这些原则为下一章的主题“pandas 读写器”奠定了基础。

# 6. pandas 读写器

在本章中，我们将讨论从各种输入数据源（例如逗号分隔值 (.csv) 文件、数据库表、JSON 以及其他输入源）读取数据以创建 DataFrame 的方法。pandas 读写器是一组用于将值写入和加载到 DataFrame 的输入/输出方法。这些输入/输出方法类似于 SAS 用于将数据值读入 SAS 数据集以及将 SAS 数据集写入目标输出格式的 SAS/Access 软件系列。

pandas 用于 DataFrame 输入和输出的主要工具是诸如 `read_csv()`、`read_json()` 和 `read_sql_table()` 等读取器，我们将详细介绍这些方法。这些读取器使用相似的语法。第一个参数是目标的路径或位置，可以是完全限定的文件名、相对文件名（相对于执行 Python 的当前工作目录）、数据库表、URL（包括 HTTPS、SFTP 和 S3 访问方法）等。在许多情况下，读取器参数的默认值足以满足读写操作。

读取器方法具有用于指定以下内容的参数：

*   输入和输出位置

*   列和索引的位置及名称

*   处理传入数据的解析规则

*   缺失数据规则

*   日期时间处理

*   引号规则

*   压缩和文件格式

*   错误处理

我们首先从简单的示例开始，研究一系列读取 .csv 文件的用例，然后通过结合各种参数来启用更复杂的解析规则集，提供更多示例。



## 读取 .csv 文件

请参考清单 6-1。

```
>>> import pandas as pd
>>> url = "https://raw.githubusercontent.com/RandyBetancourt/PythonForSASUsers/master/data/messy_input.csv"
>>> df1 = pd.read_csv(url, skiprows=2)
>>> print(df1)
ID       Date   Amount  Quantity   Status Unnamed: 5
0    42  16-Oct-17  $23.99      123.0   Closed     Jansen
1  7731  15-Jan-17  $49.99        NaN  Pending        Rho
2  8843   9-Mar-17      129      45.0      NaN      Gupta
3  3013  12-Feb-17               15.0  Pending   Harrison
4  4431   1-Jul-17  $99.99        1.0   Closed       Yang
>>> print(df1.dtypes)
ID              int64
Date           object
Amount         object
Quantity      float64
Status         object
Unnamed: 5     object
dtype: object
清单 6-1
基本 .csv 读取
```

在此示例中，对 `read_csv()` 读取器的调用使用了两个参数。`URL` 对象保存了要读取的输入位置的字符串值，其后是 `skiprows=` 参数。从图 6-1 中可以看到，列标题位于第 3 行。

![../images/440803_1_En_6_Chapter/440803_1_En_6_Fig1_HTML.jpg](img/440803_1_En_6_Fig1_HTML.jpg)

图 6-1

.csv 文件输入

另请注意，列“A”的 `ID` 值左对齐，这是 Excel 中字符串的默认对齐方式。列“F”缺少其标题标签，并且存在多个缺失值。

清单 6-1 显示了列类型。这些类型是根据从 .csv 文件读取的输入数据推断出来的。此示例中的 `read_csv()` 读取器将 `ID` 列映射为 `int64` 类型，尽管这些值在 .csv 文件中存储为字符串。在后续示例中，我们将看到如何在将值读入 DataFrame 或从 DataFrame 卸载值时显式控制类型映射。

清单 6-1 将 `Date` 列的类型显示为 object，表明这些值在 `df1` DataFrame 中存储为字符串。

`read_csv()` 读取器提供了 `na_values=` 参数，用于定义在输入时如何处理缺失值。`na_values=` 参数允许定义任何值来表示字符和数字列类型的缺失。此功能在清单 6-2 中进行了说明。

```
>>> miss = {'Amount' : [' ', 'NA']}
>>> df2 = pd.read_csv(url, skiprows=2, na_values=miss)
>>> print(df2)
ID       Date   Amount  Quantity   Status Unnamed: 5
0    42  16-Oct-17  $23.99      123.0   Closed     Jansen
1  7731  15-Jan-17  $49.99        NaN  Pending        Rho
2  8843   9-Mar-17      129      45.0      NaN      Gupta
3  3013  12-Feb-17      NaN      15.0  Pending   Harrison
4  4431   1-Jul-17  $99.99        1.0   Closed       Yang
>>> print(df2.dtypes)
ID              int64
Date           object
Amount         object
Quantity      float64
Status         object
Unnamed: 5     object
dtype: object
>>>
>>> df1[3:4]
ID       Date Amount  Quantity   Status Unnamed: 5
3  3013  12-Feb-17             15.0  Pending   Harrison
>>> df2[3:4]
ID       Date Amount  Quantity   Status Unnamed: 5
3  3013  12-Feb-17    NaN      15.0  Pending   Harrison
清单 6-2
为 read_csv() 设置 na_values
```

在此示例中，语法

```
miss = {'Amount' : [' ', 'NA']}
```

将 `miss` 对象创建为一个字典键值对，其中键值 `Amount` 是 DataFrame 列名，后跟值空白 (`''`) 和 `NA`，用于将两者都指定为缺失值。参数 `na_values=` 使用此 `miss` 字典，当在 `Amount` 列中遇到这些值时，将其映射为缺失。

与清单 6-1 相比，`df1` DataFrame 中第 3 行 `Amount` 列的值是空白的

```
>>> df1[3:4]
ID       Date Amount  Quantity   Status Unnamed: 5
3  3013  12-Feb-17             15.0  Pending   Harrison
```

而在清单 6-2 中，`df2` DataFrame 中第 3 行 `Amount` 列的值是 `NaN`。这些值通过行切片操作显示

```
>>> df2[3:4]
ID       Date Amount  Quantity   Status Unnamed: 5
3  3013  12-Feb-17    NaN      15.0  Pending   Harrison
```

`read_csv()` 读取器有两个参数用于显式设置列类型：`dtype=` 和 `converters=` 参数。这两个参数都接受字典键值对，其中键标识目标列，值是用于将读取的值转换为其对应列类型的函数。`dtype=` 参数允许您指定如何处理传入的值，例如，作为字符串或数字类型。`converters=` 参数允许您调用一个转换函数，该函数根据其逻辑将数据映射到所需的列类型，例如，解析一个字符串值以作为日期时间读取。如果同时使用这两个参数，`converters=` 参数的优先级高于 `dtype=` 参数。

清单 6-3 演示了如何使用 `dtype=` 参数将 `ID` 列类型映射为 `object`，换句话说，即字符序列。

```
>>> df3 = pd.read_csv(url, skiprows=2, na_values=miss, dtype={'ID' : object})
>>> print(df3)
ID       Date   Amount  Quantity   Status Unnamed: 5
0  0042  16-Oct-17  $23.99      123.0   Closed     Jansen
1  7731  15-Jan-17  $49.99        NaN  Pending        Rho
2  8843   9-Mar-17      129      45.0      NaN      Gupta
3  3013  12-Feb-17      NaN      15.0  Pending   Harrison
4  4431   1-Jul-17  $99.99        1.0   Closed       Yang
>>> print(df3.dtypes)
ID             object
Date           object
Amount         object
Quantity      float64
Status         object
Unnamed: 5     object
dtype: object
>>>
>>> print(df2['ID'].dtype)
int64
>>> print(df3['ID'].dtype)
object
清单 6-3
为 read_csv() 读取器显式映射类型
```

在此示例中，`df3` DataFrame 中的 `ID` 列类型为 `object`，而 `df2` DataFrame 中的 `ID` 列类型为 `int64`。

`converters=` 参数允许使用一个函数来转换传入的数据，函数的结果决定列的类型。在此示例中，无论 `ID` 列的传入值是数字类型还是字符类型，它们都将作为字符串存储在目标 DataFrame 中。

为了进一步说明这一点，请参考清单 6-4。这里我们定义了 `strip_sign()` 函数，用于从 `Amount` 列的传入值中移除美元符号 ($)。`converters=` 参数包含字典键值对，其中键标识 `Amount` 列，对应的值指定转换函数的名称，在本例中为 `strip_sign`。

```
>>> import math
>>>
>>> def strip_sign(x):
...         y = x.strip()
...         if not y:
...             return math.nan
...         else:
...             if y[0] == '$':
...                 return float(y[1:])
...             else:
...                 return float(y)
...
>>> df4 = pd.read_csv(url, skiprows=2, converters={'ID' : str, 'Amount': strip_sign})
>>>
>>> print(df4,
... '\n', '\n',
... 'Amount dtype:', df4['Amount'].dtype)
ID       Date  Amount  Quantity   Status Unnamed: 5
0  0042  16-Oct-17   23.99     123.0   Closed     Jansen
1  7731  15-Jan-17   49.99       NaN  Pending        Rho
2  8843   9-Mar-17  129.00      45.0      NaN      Gupta
3  3013  12-Feb-17     NaN      15.0  Pending   Harrison
4  4431   1-Jul-17   99.99       1.0   Closed       Yang
Amount dtype: float64
清单 6-4
使用 convert= 的 read_csv()
```

`strip_sign()` 函数在传入值缺失时返回一个浮点数或 `NaN`。由于 `strip_sign()` 函数返回数值，因此 `df4` DataFrame 中 `Amount` 列的结果类型为 float64。



清单 6-5 演示了如何将 `ID` 列映射为字符串，并在读取/解析操作结束时将该列设置为 DataFrame 的索引。第 4 章“索引与分组”详细介绍了如何高效使用 DataFrame 索引。

```
>>> df5 = pd.read_csv(url, skiprows=2, na_values=miss, converters={'ID' : str}).set_index('ID')
>>> print(df5)
Date   Amount  Quantity   Status Unnamed: 5
ID
0042  16-Oct-17  $23.99      123.0   Closed     Jansen
7731  15-Jan-17  $49.99        NaN  Pending        Rho
8843   9-Mar-17      129      45.0      NaN      Gupta
3013  12-Feb-17      NaN      15.0  Pending   Harrison
4431   1-Jul-17  $99.99        1.0   Closed       Yang
>>> print(df5.dtypes)
Date           object
Amount         object
Quantity      float64
Status         object
Unnamed: 5     object
dtype: object
>>>
>>> df5.loc['0042']
Date          16-Oct-17
Amount          $23.99
Quantity            123
Status           Closed
Unnamed: 5       Jansen
Name: 0042, dtype: object
清单 6-5
read_csv() 的 set_index 属性
```

将 `ID` 列设为索引后，即可通过其标签值对行进行切片：

```
df5.loc['0042']
Date          16-Oct-17
Amount          $23.99
Quantity            123
Status           Closed
Unnamed: 5       Jansen
Name: 0042, dtype: object
```

## .csv 文件中的日期处理

读取数据输入时，一个常见需求是保留日期和日期时间值，而不是将其视为字符串。这可以通过 `converters=` 参数实现，但也有一些内置的转换器。`read_csv()` 读取器具有专门用于日期时间处理的参数。在大多数情况下，默认的日期时间解析器只需知道哪些列或列列表构成了输入的日期或日期时间值。当日期或日期时间值不符合标准格式时，`parse_dates=` 参数可以接受一个自定义函数来处理特定的日期和日期时间格式指令。

清单 6-6 演示了 `read_csv()` 方法中的 `parse_dates=` 参数。

```
>>> miss = {'Amount' : [' ', 'NA']}
>>> df5 = pd.read_csv(url, skiprows=2, na_values=miss, converters={'ID' : str}).set_index('ID')
>>>
>>> df6 = pd.read_csv(url, skiprows=2, na_values=miss, converters={'ID' : str}, parse_dates=['Date']).set_index('ID')
>>> print(df6)
Date   Amount  Quantity   Status Unnamed: 5
ID
0042 2017-10-16  $23.99      123.0   Closed     Jansen
7731 2017-01-15  $49.99        NaN  Pending        Rho
8843 2017-03-09      129      45.0      NaN      Gupta
3013 2017-02-12      NaN      15.0  Pending   Harrison
4431 2017-07-01  $99.99        1.0   Closed       Yang
>>>
>>> print(df6.dtypes)
Date          datetime64[ns]
Amount                object
Quantity             float64
Status                object
Unnamed: 5            object
dtype: object
>>>
>>> print(df5['Date'].dtype)
object
>>> print(df6['Date'].dtype)
datetime64[ns]
清单 6-6
使用 parse_dates= 解析日期
```

`parse_dates=` 参数接受一个包含列名的 Python 列表，在本例中为 `Date` 列。在清单 6-5 中，`df5` DataFrame 的 `Date` 列具有默认的 `object` 类型，如下所示：

```
>>> print(df5['Date'].dtype)
object
```

相比之下，在本例中，由于使用了 `parse_dates=` 参数，`Date` 列被映射为 `datetime64` 列类型。

```
>>> print(df6['Date'].dtype)
datetime64[ns]
```

第 7 章“日期与时间”详细介绍了日期和日期时间类型及其操作方法。

清单 6-7 演示了为列标题使用自定义标签的功能。

```
>>> cols=['ID', 'Trans_Date', 'Amt', 'Quantity', 'Status', 'Name']
>>> df7 = pd.read_csv(url, skiprows=3, na_values=miss,
converters={'ID' : str},
parse_dates=['Trans_Date'], header=None, names=cols,
usecols=[0, 1, 2, 3, 4, 5]).set_index('ID')
>>> print(df7)
Trans_Date      Amt  Quantity   Status      Name
ID
0042 2017-10-16  $23.99      123.0   Closed    Jansen
7731 2017-01-15  $49.99        NaN  Pending       Rho
8843 2017-03-09      129      45.0      NaN     Gupta
3013 2017-02-12               15.0  Pending  Harrison
4431 2017-07-01  $99.99        1.0   Closed      Yang
>>> print(df7.dtypes)
Trans_Date    datetime64[ns]
Amt                   object
Quantity             float64
Status                object
Name                  object
dtype: object
清单 6-7
控制列标题
```

该示例首先按照从 `.csv` 文件中读取的顺序，定义一个包含列标题的 Python 列表，语法如下：

```
cols=['ID', 'Trans_Date', 'Amt', 'Quantity', 'Status', 'Name']
```

`names=` 参数接受 `cols` 对象来标记 DataFrame 的列。必须将 `header=` 参数设置为 `None`，以告知读取器不要使用 `.csv` 文件中的列标签。接下来，`usecols=` 参数指定要读取的输入列。请记住，Python 使用基于 0 的索引作为起始位置，因此 `.csv` 文件中的默认列 A 映射到 DataFrame 中的列 0，`.csv` 文件中的列 B 映射到 DataFrame 中的列 1，依此类推。

最后，请注意，由于我们没有读取 `.csv` 文件中的列标签，因此在本示例中将 `skiprows=` 参数设置为 3，即数据值第一行所在的位置（`.csv` 文件中的第 4 行）。由于 Python 使用基于 0 的索引作为起始位置，因此 `.csv` 文件中的第 1 行映射到 DataFrame 中的第 0 行，`.csv` 文件中的第 2 行映射到 DataFrame 中的第 1 行，依此类推。



## 读取 .xls 文件

正如你所料，pandas 提供了 `read_excel()` 读取器来读取 Microsoft `.xls` 文件。`read_excel()` 读取器的参数和自变量与 `read_csv()` 读取器类似。

请查看清单 6-8。

```
df8 = pd.read_excel('C:\\data\\messy_input.xlsx', sheet_name="Trans1", skiprows=2, converters={'ID' : str}, parse_dates={'Date' :['Month', 'Day’,
'Year']}, keep_date_col=True).set_index('ID')
print(df8)
print(df8.dtypes)
清单 6-8
将 .xls 文件读取到 DataFrame 中
```

结果如图 6-2 所示，该图在 Jupyter notebook 中执行。要执行此示例，请从以下位置下载 `messy_input.xlsx` 文件：

[`https://github.com/RandyBetancourt/PythonForSASUsers/blob/master/data/messy_input.xlsx`](https://github.com/RandyBetancourt/PythonForSASUsers/blob/master/data/messy_input.xlsx)

并将其复制到本地文件系统上具有读写权限的位置。在此示例中，我们选择了“C:\data\messy_input.xlsx”。

![../images/440803_1_En_6_Chapter/440803_1_En_6_Fig2_HTML.jpg](img/440803_1_En_6_Fig2_HTML.jpg)

图 6-2

读取 .xls 文件 DataFrame 输出

在此示例中，我们使用 `parse_dates=` 参数通过以下语法定义 `Date` 列：

```
parse_dates={'Date' :['Month', 'Day', 'Year']}
```

`parse_dates=` 参数接受一个字典键值对，其中键是正在定义的输出日期时间 DataFrame 列的名称，在本例中为 `Date`。字典值指定构成 `Date` 列值的输入列。在本例中，`Year`、`Month` 和 `Day` 列被一起解析以定义 `Date` 列。

我们还通过以下语法演示了保留 `Year`、`Month` 和 `Day` 列：

```
keep_date_col=True
```

`keep_date_col=` 参数决定了与 `parse_dates=` 参数一起使用的列的保留方式。在本例中，`Year`、`Month` 和 `Day` 列保留在 `df8` DataFrame 上。

将多个 Excel 文件一起读取以形成一个 DataFrame 的情况并不少见。清单 6-9 说明了此用例。

假设该月的销售交易存储在单独的 Excel 文件中，每个文件具有相同的布局。在此示例中，我们引入了 Python 标准库中的 `glob` 模块。`glob` 模块根据 Unix shell 使用的规则查找所有与指定模式匹配的文件名。当您需要使用字符串表达式和通配符搜索文件名时，这非常有用。

此示例的三个 .xlsx 文件位于：

[`https://github.com/RandyBetancourt/PythonForSASUsers/tree/master/data`](https://github.com/RandyBetancourt/PythonForSASUsers/tree/master/data)

在本例中，它们被复制到文件夹 `C:\data`。

```
>>> import glob
>>> input = glob.glob('C:\\data\*_2*.xlsx')
>>> print(input)
['C:\\data\\February_2018.xlsx', 'C:\\data\\January_2018.xlsx', 'C:\\data\\March_2018.xlsx']
>>>
>>> final = pd.DataFrame()
>>> for f in glob.glob('C:\\data\*_2*.xlsx'):
...     df = pd.read_excel(f, converters={'ID' : str}).set_index("ID")
...     final = final.append(df, ignore_index=False, sort=False)
...
>>> print(final)
Amount  Quantity
ID
1042   99.89        21
3311   59.99        12
9846   12.99        25
2222   19.19       115
8931   79.99         2
0044  199.89        10
8731   49.99         2
7846  129.00        45
1111   89.19        15
2231   99.99         1
0002   79.89        43
2811   19.99        19
8468  112.99        25
3333  129.99        11
9318   69.99        12
清单 6-9
将多个 .xls 文件追加到 DataFrame 中
```

`input` 对象通过调用 `glob` 模块使用模式搜索文件名来定义：

```
'C:\\data\*_2*.xlsx'
```

此调用返回一个与我们的模式匹配的 Python 文件名列表，随后通过调用第一个 `print()` 方法显示。要追加在一起的文件是：

```
['C:\\data\\February_2018.xlsx', 'C:\\data\\January_2018.xlsx', 'C:\\data\\March_2018.xlsx']
```

为了在单个操作中读取这些 .xls 文件，使用以下语法定义了一个名为 `final` 的空 DataFrame：

```
final = pd.DataFrame()
```

接下来，使用一个 `for` 循环调用 `glob` 模块来返回我们三个输入文件的 Python 列表，然后调用 `read_excel()` 读取器将 Python 列表中的当前 .xls 文件读取到 `df` 数据框中。最后，调用 `final` DataFrame 的 pandas `.append` 属性，将每个 `df` 数据框追加到 `final` DataFrame 的末尾。还要注意，在 for 循环内部，使用了 `set_index()` 方法将 `ID` 列映射为 DataFrame 索引。

对于这种类型的迭代处理，获取完全限定路径名的 Python 列表的另一种方法是检索相对于执行 Python 会话的当前工作目录的输入文件名。这涉及从 Python 标准库导入 `os` 模块，首先确定 Python 当前工作目录的位置，然后调用更改当前工作目录到新位置。此操作在清单 6-10 中说明。

```
>>> import os
>>>
>>> wd = os.getcwd()
>>> print (wd)
C:\Users\randy\Desktop\Py_Source
>>> os.chdir('C:\\data')
>>> wd = os.getcwd()
>>> print(wd)
C:\data
>>> csv_files = glob.glob('*.csv')
>>> print(csv_files)
['dataframe.csv', 'dataframe2.csv', 'Left.csv', 'messy_input.csv', 'Right.csv', 'Sales_Detail.csv', 'School_Scores.csv', 'scores.csv', 'Tickets.csv']
清单 6-10
绝对文件名与相对文件名
```

语法

```
wd = os.getcwd()
```

创建了 `wd` 对象，该对象保存执行 Python 会话的当前工作目录的位置值，在本例中为：

```
C:\Users\randy\Desktop\Py_Source
```

语法

```
os.chdir('C:\\data')
```

调用 `os.chdir` 属性，并将当前 Python 会话的工作目录更改为：

```
C:\data
```

对 `glob` 模块的调用使用 `*.csv` 作为参数来定义 `csv_files` 对象，该对象保存当前目录中所有文件扩展名为 `.csv` 的文件名的 Python 列表。

使用 SAS 读取和追加多个 .csv 文件的类似方法在清单 6-11 中说明。此示例中的 `.csv` 文件可以从 [`https://github.com/RandyBetancourt/PythonForSASUsers/tree/master/data`](https://github.com/RandyBetancourt/PythonForSASUsers/tree/master/data) 下载。

SAS `FILENAME` 语句调用 `FILENAME PIPE` 访问方法，以返回在目录中找到的完全限定 `.csv` 文件：

```
1    filename tmp pipe 'dir "c:\data\*_2*.csv" /s/b';

3    data _null_;
4      infile tmp;
5      length file_name $ 128;
6      input file_name $;

8      length imported $500;
9      retain imported ' ';

11     imported = catx(' ',imported,cats('temp',put(_n_,best.)));
12     call symput('imported',strip(imported));



14     call execute('proc import datafile="'
15                  || strip(file_name)
16                  || '" out=temp'
17                  || strip(put(_n_,best.))
18                  || ' dbms=csv replace; run;'
19                 );
20   run;
NOTE: 输入文件 TMP 是：
未命名管道访问设备，
PROCESS=dir "c:\data\*_2*.csv" /s/b,RECFM=V,
LRECL=32767
NOTE: 从输入文件 TMP 中读取了 3 条记录。
最小记录长度为 22。
最大记录长度为 25。
从 c:\data\February_2018.csv 在 WORK.TEMP1 中创建了 5 行。
从 c:\data\January_2018.csv 在 WORK.TEMP2 中创建了 5 行。
从 c:\data\March_2018.csv 在 WORK.TEMP3 中创建了 5 行。
94   data final;
95      set &imported;
96      format amount dollar8.2;
97   run;
NOTE: 从数据集 WORK.TEMP1 中读取了 5 条观测。
NOTE: 从数据集 WORK.TEMP2 中读取了 5 条观测。
NOTE: 从数据集 WORK.TEMP3 中读取了 5 条观测。
NOTE: 数据集 WORK.FINAL 有 15 条观测和 3 个变量。
列表 6-11
将多个 .csv 文件追加到一个数据集
```

```
c:\data
```

`_null_` 数据步骤读取 `FILENAME PIPE` 语句的文件名列表，并将这些完全限定的文件名值赋给 `file_name` 变量。`CALL SYMPUT` 语句创建宏变量 `&imported`。在数据步骤的每次迭代中，它会连接值 “temp1”、“temp2” 等。该宏变量值成为第 95 行用于创建输出数据集 `final` 的输入数据集列表。

语法

```
call execute('proc import datafile="'
|| strip(file_name)
|| '" out=temp'
|| strip(put(_n_,best.))
|| ' dbms=csv replace; run;'
);
```

构建了 `PROC IMPORT` 语句及相应选项，作为 `CALL EXECUTE` 语句的参数。`CALL EXECUTE` 语句执行对 `PROC IMPORT` 的调用三次，每次对应从 `FILENAME PIPE` 语句读取的一条记录。

图 6-3 使用 `PROC PRINT` 显示 `final` 数据集的内容。

![../images/440803_1_En_6_Chapter/440803_1_En_6_Fig3_HTML.jpg](img/440803_1_En_6_Fig3_HTML.jpg)

图 6-3

最终数据集输出

## 写入 .csv 文件

在某些情况下，您需要将 DataFrame 的内容导出到 `.csv` 文件或 `.xls` 文件。在这些情况下，请使用 `to_csv()` 写入器和 `to_excel()` 写入器。`to_csv()` 写入器在列表 6-12 中进行了说明。

```
>>> final.to_csv('C:\\data\\final.csv', header=True)
列表 6-12
将 DataFrame 输出到 .csv
```

该写入器不会向控制台返回任何信息来指示操作是否成功。图 6-4 显示了输出文件的前五行，在本例中为 `C:\data\final.csv`。

![../images/440803_1_En_6_Chapter/440803_1_En_6_Fig4_HTML.jpg](img/440803_1_En_6_Fig4_HTML.jpg)

图 6-4

to_csv() 的结果

使用 `PROC EXPORT` 将 SAS 数据集的内容写入 .csv 文件。此功能在列表 6-13 中进行了说明。

```
4  filename out_csv "c:\data\final_ds.csv";
5  proc export data = final
6              outfile = out_csv
7              dbms = csv;
8  run;
NOTE: 文件 OUT_CSV 是：
文件名=c:\data\final_ds.csv，
RECFM=V,LRECL=32767，文件大小（字节）=0，
最后修改时间=12Nov2018:10:13:47，
创建时间=12Nov2018:10:13:47
NOTE: 向文件 OUT_CSV 写入了 16 条记录。
最小记录长度为 11。
最大记录长度为 18。
NOTE: 从数据集 WORK.FINAL 中读取了 15 条观测。
从 FINAL 在 OUT_CSV 中创建了 15 条记录。
NOTE: 文件 "OUT_CSV" 已成功创建。
列表 6-13
将 SAS 数据集输出到 .csv
```

SAS 日志指示了输出 `.csv` 文件的位置和物理文件特征，以及成功写入的记录数。

## 写入 .xls 文件

您可以使用 `to_excel()` 写入器将 DataFrame 写入 Excel 工作表，或将多个 DataFrame 写入一个工作簿的多个工作表。其参数与 `to_csv()` 写入器基本相同。此功能在列表 6-14 中进行了说明。

```
>>> final.to_excel('C:\\data\\final.xls', merge_cells=False)
列表 6-14
将 DataFrame 输出到 .xls 文件
```

`to_excel()` 操作的结果显示在图 6-5 中。

![../images/440803_1_En_6_Chapter/440803_1_En_6_Fig5_HTML.jpg](img/440803_1_En_6_Fig5_HTML.jpg)

图 6-5

write_excel() 的结果

有多种方法可以将 SAS 数据集输出到 .xls 文件。`PROC EXPORT` 提供了一种便捷的方法；但是，它限制了您对输出 .xls 文件外观的格式控制。或者，如果您希望对 Excel 中的输出格式进行更精细的控制，则可以使用 ODS `tagsets.ExcelXP`。列表 6-15 演示了调用 `tagsets.ExcelXP` 将 SAS 数据集的内容写入 Excel 文件。

```
4 ods tagsets.ExcelXP
5     file="c:\data\final_ds.xls"
6     style=statistical
7     options(frozen_headers='1'
8                  embedded_titles='yes'
9                  default_column_width='18');
NOTE: 正在写入 TAGSETS.EXCELXP 主体文件：c:\data\final_ds.xls
NOTE: 这是 Excel XP 标签集（兼容 SAS 9.1.3 及以上版本，v1.131，2015 年 4 月 23 日）。在 ods 语句中添加
options(doc='help') 以获取更多信息。

11 proc print data=final;
12 run;
NOTE: 从数据集 WORK.FINAL 中读取了 15 条观测。
NOTE: 使用了 PROCEDURE PRINT（总处理时间）：
实际时间           0.08 秒
CPU 时间            0.01 秒
13 ods tagsets.excelxp close;
14 run;
列表 6-15
将最终数据集输出到 .xls
```

请注意，如果您使用 SAS 显示管理器生成此示例，您可能需要禁用“生成结果时查看结果”功能。这可以通过转到显示管理器选项中的 SAS 工具菜单，选择选项 ➤ 首选项，然后选择结果选项卡来找到。取消选中标记为“生成结果时查看结果”的复选框，如图 6-6 所示。

![../images/440803_1_En_6_Chapter/440803_1_En_6_Fig6_HTML.jpg](img/440803_1_En_6_Fig6_HTML.jpg)

图 6-6

SAS 首选项菜单



## 读取 JSON

JSON 是 JavaScript 对象表示法的缩写，是一种在不同应用程序之间交换数据的结构良好的格式。JSON 设计为人类可读且易于程序解析。它被广泛用于通过 RESTful Web 服务和 API 传输数据。

清单 6-16 展示了调用 REST API 获取数据的灵活性。此示例通过使用 `read_json()` 读取器通过 HTTPS 调用 GitHub Jobs API 来创建 `jobs` DataFrame，返回一组已发布的职位及其详细的职位描述。

GitHub Jobs API 的详细信息位于

[`https://jobs.github.com/api`](https://jobs.github.com/api)

```
>>> jobs = pd.read_json("https://jobs.github.com/positions.json?description=python")
>>> print(jobs.shape)
(41, 11)
>>> print(jobs.columns)
Index(['company', 'company_logo', 'company_url', 'created_at', 'description',
'how_to_apply', 'id', 'location', 'title', 'type', 'url'],
dtype='object')
>>> print(jobs[['company', 'location']].head(5))
company                  location
0                       Sesame          New York; Berlin
1                     BlueVine          Redwood City, Ca
2          New York University  New York, New York 10001
3      University of Cambridge             Cambridge, UK
4  Norwegian Block Exchange AS    Oslo, Norway or Remote
清单 6-16
panda 读取 JSON API
```

在此示例中，`read_json()` 读取器通过 `HTTPS` 调用 GitHub Jobs API，返回职位字段包含字符串 'Python' 的记录。在执行此脚本时，共有 41 个已发布的职位。这通过调用 `shape` 属性显示，该属性显示 `jobs` DataFrame 中有 41 行和 11 列。

类似地，SAS 提供了几种不同的方法来读取 JSON 文件。到目前为止，最简单的方法是使用 `JSON LIBNAME` 访问方法，如清单 6-17 所示。

```
4  filename response temp;

6  proc http
7   url="https://jobs.github.com/positions.json?description=python"
8   method= "GET"
9   out=response;
10  run;
NOTE: 200 OK

12  libname in_json JSON fileref=response;
NOTE: JSON data is only read once.  To read the JSON again, reassign the JSON LIBNAME.
NOTE: Libref IN_JSON was successfully assigned as follows:
Engine:        JSON
Physical Name: C:\Users\randy\AppData\Local\Temp\SAS
Temporary Files\_TD9088_RANDY-PC_\#LN00063
13  proc copy in=in_json
14            out=work;run;
NOTE: Copying IN_JSON.ALLDATA to WORK.ALLDATA (memtype=DATA).
NOTE: There were 462 observations read from the dataset IN_JSON.ALLDATA.
NOTE: The dataset WORK.ALLDATA has 462 observations and 4 variables.
NOTE: Copying IN_JSON.ROOT to WORK.ROOT (memtype=DATA).
NOTE: There were 42 observations read from the dataset IN_JSON.ROOT.
NOTE: The dataset WORK.ROOT has 42 observations and 12 variables.

16  proc print data=work.root (obs=5);
17     id company;
18     var location;
19  run;
NOTE: There were 5 observations read from the dataset WORK.ROOT.
清单 6-17
SAS 读取 JSON 访问方法
```

图 6-7 使用 `PROC PRINT` 显示从 GitHub Jobs API 读取的前五个观测值。

![../images/440803_1_En_6_Chapter/440803_1_En_6_Fig7_HTML.jpg](img/440803_1_En_6_Fig7_HTML.jpg)

图 6-7

SAS 读取 JSON 记录

SAS 程序需要三个步骤才能将 JSON 记录加载到 SAS 数据集中。它们是：

1.  调用 `PROC HTTP` 使用以下查询获取记录：

[`https://jobs.github.com/positions.json?description=python`](https://jobs.github.com/positions.json%253Fdescription%253Dpython)

2.  同时使用 `GET` 方法将记录返回到 SAS 会话。`OUT=response` 语句将传入的记录存储在与 `response` FILEREF 关联的临时文件中。

3.  将传入的 `JSON.ROOT` 和 `JSON.ALLDATA` 数据集复制到 `WORK` 目录。显然，您可以将这些数据集复制到永久 SAS 数据库中。需要执行复制操作，因为 JSON 访问方法只读取一次传入的记录。

4.  继续处理逻辑以操作由 `JSON LIBNAME` 引擎创建的 `ROOT` 数据集。在我们的例子中，我们简单地调用 `PROC PRINT` 来显示数据集中的前五个观测值。

为了使这个特定示例正常工作，SAS 会话必须以 UTF-8 编码执行。默认情况下，在 Windows 下执行的 SAS 会话使用 WLATIN1 编码，这在调用 `JSON LIBNAME` 引擎读取 UTF-8 格式的记录时可能导致转码错误。使用以下 `PROC OPTIONS` 语句来确定 SAS 会话使用的编码方法：

```
proc options option=encoding; run;
SAS (r) Proprietary Software Release 9.4  TS1M5
ENCODING=UTF-8    Specifies the default character-set encoding for the SAS session.
```

请注意，编码选项只能在 SAS 初始化时更改。这通常由 `sasv9.cfg` 配置文件控制。Windows 上的默认位置是

```
C:\Program Files\SASHome\SASFoundation\9.4\nls\en\sasv9.cfg
```

## 写入 JSON

pandas 库提供了 `to_json()` 写入器，用于将 DataFrame 的内容写入 JSON 文件。此功能在清单 6-18 中进行了说明。

```
>>> df8.drop(columns = ['Day', 'Month', 'Year'], inplace = True)
>>> df8.to_json("c:\\data\\df8_output.json", orient="records", lines=True)
清单 6-18
将 DataFrame 写入 JSON
```

将 `df8` DataFrame 写入 JSON 格式文件的结果如图 6-8 所示。

![../images/440803_1_En_6_Chapter/440803_1_En_6_Fig8_HTML.jpg](img/440803_1_En_6_Fig8_HTML.jpg)

图 6-8

将 DataFrame 写入 JSON

为了将 SAS 数据集写入一系列 JSON 记录，请使用 `PROC JSON`，如清单 6-19 所示。`PROC JSON` 是在 Base SAS 9.4 版本中引入的。

```
4  proc json out='c:\data\sas_final.json' pretty
5                                         nosastags;
6     export final;
7  run;
清单 6-19
将 SAS 数据集输出为 JSON
```

前两条 JSON 记录如图 6-9 所示。

![../images/440803_1_En_6_Chapter/440803_1_En_6_Fig9_HTML.jpg](img/440803_1_En_6_Fig9_HTML.jpg)

图 6-9

将 SAS 数据集写入 JSON



## 读取 RDBMS 表

数据分析的常见输入源是关系型数据库表。`pandas.io.sql` 模块提供了一组查询封装器，用于在最小化对特定 RDBMS API 依赖的前提下实现数据检索。换句话说，那些开发 pandas 的聪明人也意识到他们可以避免重复造轮子，因此他们利用了一个名为 SQLAlchemy 的库，作为需要读取的各种数据库的抽象层。这种方法减少了 pandas 内部使用符合 ODBC 标准的引擎（即几乎所有数据库）读写数据时所需的数据库相关代码量。

通过使用 SQLAlchemy 库读取 RDBMS 表（和查询），你可以向目标数据库传递与数据库无关的 SQLAlchemy 表达式语言结构。这类似于 `PROC SQL` 的行为，它使用通用的 SAS SQL 结构，这些结构会为你自动转换为特定数据库的语法，而无需你了解该 RDBMS 的 `SQL` 方言。

为了执行这些读取 RDBMS 表的示例，你需要设置三个组件。它们是：

1.  SQLAlchemy 库
2.  相应的 RDBMS 驱动程序库，在本例中为 `pyodbc` 库
3.  配置正确的 Windows ODBC 客户端，用于连接到目标数据库

以下示例使用 Microsoft SQL Server 2017 for Windows 作为读写操作的目标 RDBMS。稍加努力，你就可以将这些示例转换为在本地或远程运行的其他 RDBMS 上执行。

SQLAlchemy 库是第 1 章“为什么选择 Python？”中描述的 Anaconda 发行版的一部分。

要确认 SQLAlchemy 库的版本是否可用，请启动一个 Python 会话并输入：

```
>>> import sqlalchemy
>>> sqlalchemy.__version__
'1.2.7'
```

注意 `version` 字符串前后各有两个连续的下划线。

设置的第二部分是客户端库，在本例中为 `pyodbc` 库。要确认 pyodbc 库的版本是否可用，请启动一个 Python 会话并输入：

```
>>> import pyodbc
>>> pyodbc.version
'4.0.23'
```

我们的设置中，Python 3.6 和 SQL Server 2017 都在同一台 Windows 10 机器上运行。如果 SQL Server 实例是远程运行的，你需要进行相应的调整。

第三步也是最后一步是配置一个 ODBC DSN 以连接到目标 RDBMS。为了在 Windows 10 上设置相应的 ODBC 客户端接口，请通过 Windows 开始菜单启动 ODBC 数据源管理器，点击：

开始 ➤ Windows 管理工具 ➤ ODBC 数据源（64 位）以启动图 6-10 所示的 ODBC 数据源管理器。

![../images/440803_1_En_6_Chapter/440803_1_En_6_Fig10_HTML.jpg](img/440803_1_En_6_Fig10_HTML.jpg)

图 6-10

ODBC 数据源管理器

如果你使用的是 Windows 7，请导航至控制面板 ➤ 系统和安全 ➤ 管理工具，然后选择数据源（ODBC）。这些示例演示了 Windows 10 上的 ODBC 设置。

确保选中“系统 DSN”选项卡，然后单击“添加...”按钮以选择 SQL Server 数据库的驱动程序。见图 6-11。

![../images/440803_1_En_6_Chapter/440803_1_En_6_Fig11_HTML.jpg](img/440803_1_En_6_Fig11_HTML.jpg)

图 6-11

创建新数据源

按下“完成”按钮，将显示图 6-12 所示的“创建到 SQL Server 的新数据源”对话框。

![../images/440803_1_En_6_Chapter/440803_1_En_6_Fig12_HTML.jpg](img/440803_1_En_6_Fig12_HTML.jpg)

图 6-12

创建到 SQL Server 的新数据源

对于“名称：”，我们选择 `AdventureWorksDW`，以表明我们正在使用 SQL Server 附带的 `AdventureWorksDW2017` 数据库作为其分析服务的示例。对于“服务器：”，提供你要连接的 SQL Server 数据库的实例名称。在我们的例子中，SQL Server 实例名称是一个名为 `RANDY-PC` 的本地实例。请注意，我们使用 `AdventureWorksDW` 作为 ODBC 源名称，该名称进而连接到 SQL Server `AdventureWorksDW2017` 数据库。

有关 AdventureWorks2017 示例数据库的更多信息，请参阅：

[`https://github.com/Microsoft/sql-server-samples/releases/tag/adventureworks`](https://github.com/Microsoft/sql-server-samples/releases/tag/adventureworks)

按下“下一步 >”对话框，你将看到图 6-13 所示的身份验证对话框。

![../images/440803_1_En_6_Chapter/440803_1_En_6_Fig13_HTML.jpg](img/440803_1_En_6_Fig13_HTML.jpg)

图 6-13

SQL Server 身份验证

在我们的例子中，我们选择使用网络登录 ID 的 Windows 身份验证。按下“下一步 >”对话框。此操作将显示图 6-14 所示的“更改默认数据库”对话框菜单。

如果你的对话框显示“master”为默认数据库，则选中“将默认数据库更改为：”复选框，并选择 `AdventureWorksDW2017`，假设该数据库可用并且你的帐户已被授予读取权限。

![../images/440803_1_En_6_Chapter/440803_1_En_6_Fig14_HTML.jpg](img/440803_1_En_6_Fig14_HTML.jpg)

图 6-14

更改默认数据库

选中“更改默认数据库”复选框，并提供数据库名称 `AdventureWorksDW2017`。如图 6-15 所示。

![../images/440803_1_En_6_Chapter/440803_1_En_6_Fig15_HTML.jpg](img/440803_1_En_6_Fig15_HTML.jpg)

图 6-15

更改默认数据库

按下“完成 >”将出现“将 SQL Server 系统消息的语言更改为：”复选框。在我们的例子中，我们选择记录 ODBC 驱动程序统计信息。如图 6-16 所示。

![../images/440803_1_En_6_Chapter/440803_1_En_6_Fig16_HTML.jpg](img/440803_1_En_6_Fig16_HTML.jpg)

图 6-16

更改 SQL Server 语言

按下“完成 >”将出现图 6-17 所示的 ODBC 数据源配置面板。

![../images/440803_1_En_6_Chapter/440803_1_En_6_Fig17_HTML.jpg](img/440803_1_En_6_Fig17_HTML.jpg)

图 6-17

确认连接详情

按下“测试数据源...”框以测试 ODBC 连接。你应该会看到图 6-18 所示的测试结果对话框。

![../images/440803_1_En_6_Chapter/440803_1_En_6_Fig18_HTML.jpg](img/440803_1_En_6_Fig18_HTML.jpg)

图 6-18

确认测试结果

为了使用 SQLAlchemy 连接到 SQL Server `AdventureWorksDW2017` 数据库，我们使用 `create_engine` 函数从数据库 URI 创建一个引擎对象。`create_engine` 函数和 URI 格式的数据库特定信息位于：

[`https://docs.sqlalchemy.org/en/latest/core/engines.html`](https://docs.sqlalchemy.org/en/latest/core/engines.html)

每个要连接的数据库实例只需创建一次引擎。包含 SQL Server 数据库 URI 的 `create_engine` 函数如代码清单 6-20 所示。

```
>>> import pyodbc
>>> from sqlalchemy import create_engine, MetaData, Table, select
>>>
>>> ServerName = "RANDY-PC"
>>> Database = "AdventureWorksDW2017?driver=SQL+Server"
>>> TableName = "DimCustomer"
>>>
>>> engine = create_engine('mssql+pyodbc://' + ServerName + '/' + Database)
>>> print(engine)
Engine(mssql+pyodbc://RANDY-PC/AdventureWorksDW2017?driver=SQL Server)
代码清单 6-20
create_engine 函数
```



`engine` 对象通过元组定义，将 `ServerName` 和 `Database` 对象拼接起来，形成数据库连接信息：

```
mssql+pyodbc://RANDY-PC/AdventureWorksDW2017?driver=SQL Server
```

当 SQL Server 实例与 Python 会话位于不同主机时，engine 对象字符串将类似于：

```
mssql+pyodbc://USER:PW@SERVER/AdventureWorksDW?driver=ODBC+Driver+13+for+SQL+Server
```

其中 USER:PW 是用户 ID 和密码对，SERVER 是运行 SQL Server 实例的远程主机名或 IP 地址。另请注意，ODBC 驱动程序名称可能因所使用的驱动程序而异。你可能需要联系数据库管理员以获取更多信息。

一旦正确定义了 `engine` 对象，就可以使用 `read_sql_table()` 方法读取数据库对象（如表和视图）的全部或子集。请参考清单 6-21，该方法仅需两个参数：目标数据库表（此处为 `DimCustomer` 表）以及定义目标数据库实例连接字符串的 `engine` 对象。

```
>>> import pandas as pd
>>> t0 = pd.read_sql_table('DimCustomer', engine)
>>> t0.info()

RangeIndex: 18484 entries, 0 to 18483
Data columns (total 29 columns):
CustomerKey             18484 non-null int64
GeographyKey            18484 non-null int64
CustomerAlternateKey    18484 non-null object
Title                   101 non-null object
FirstName               18484 non-null object
MiddleName              10654 non-null object
LastName                18484 non-null object
NameStyle               18484 non-null bool
BirthDate               18484 non-null datetime64[ns]
MaritalStatus           18484 non-null object
Suffix                  3 non-null object
Gender                  18484 non-null object
EmailAddress            18484 non-null object
YearlyIncome            18484 non-null float64
TotalChildren           18484 non-null int64
NumberChildrenAtHome    18484 non-null int64
EnglishEducation        18484 non-null object
SpanishEducation        18484 non-null object
FrenchEducation         18484 non-null object
EnglishOccupation       18484 non-null object
SpanishOccupation       18484 non-null object
FrenchOccupation        18484 non-null object
HouseOwnerFlag          18484 non-null object
NumberCarsOwned         18484 non-null int64
AddressLine1            18484 non-null object
AddressLine2            312 non-null object
Phone                   18484 non-null object
DateFirstPurchase       18484 non-null datetime64[ns]
CommuteDistance         18484 non-null object
dtypes: bool(1), datetime64ns, float64(1), int64(5), object(20)
memory usage: 4.0+ MB
清单 6-21
使用 pd.read_sql_table 进行基本读取
```

`t0` DataFrame 的 `info` 属性显示了从数据库表中读取的所有列的名称、非空值的行数以及各列对应的类型。例如，`BirthDate` 列被映射为 `datetime64` 类型。这表明 `BirthDate` 列可以直接用于日期时间算术表达式，而无需使用 `the to_datetime()` 函数将其转换为 `datetime64` 类型。

如有需要，`read_sql_table()` 读取器接受 `parse_dates=` 参数，通过以下方式将日期和日期时间列强制转换为 `datetime64` 类型：

```
parse_dates={'BirthDate': {'format': '%Y-%m-%d'}}
```

该参数使用嵌套的字典键值对：键是列名，后跟另一个字典，其中键为 `'format'`，值为日期解析指令（也称为格式指令）。

`to_datetime()` 函数及其格式指令将在第 7 章“数据与时间”中详细讨论。

要从数据库表中返回列的子集，请使用 `columns=` 参数，如清单 6-22 所示。

对 `read_sql_table()` 方法的调用包含三个参数。第一个参数是目标表 `DimCustomer`；第二个参数是包含访问 SQL Server 数据库实例所需连接信息的 `engine` 对象；第三个参数是 `columns=`，它构成了 `SELECT` 列表，该列表最终将在 SQL Server 实例上作为 T-SQL 查询执行。

```
>>> col_names = ['FirstName', 'LastName', 'BirthDate', 'Gender', 'YearlyIncome', 'CustomerKey']
>>> tbl = 'DimCustomer'
>>> t1 = pd.read_sql_table(tbl, engine, columns=col_names)
>>> t1.info()

RangeIndex: 18484 entries, 0 to 18483
Data columns (total 6 columns):
FirstName       18484 non-null object
LastName        18484 non-null object
BirthDate       18484 non-null datetime64[ns]
Gender          18484 non-null object
YearlyIncome    18484 non-null float64
CustomerKey     18484 non-null int64
dtypes: datetime64ns, float64(1), int64(1), object(3)
memory usage: 866.5+ KB
清单 6-22
返回列子集
```

使用 `index_col=` 参数将输入列映射为 DataFrame 的索引，以创建行标签。此功能如清单 6-23 所示。该示例在清单 6-22 的基础上增加了第四个参数 `index_col=`，用于调用 `read_sql_table` 读取器。

```
>>> t2 = pd.read_sql_table(tbl, engine, columns=col_names, index_col="CustomerKey")
>>> print(t2[['FirstName', 'LastName', 'BirthDate']].head(5))
FirstName LastName  BirthDate
CustomerKey
11000              Jon     Yang 1971-10-06
11001           Eugene    Huang 1976-05-10
11002            Ruben   Torres 1971-02-09
11003          Christy      Zhu 1973-08-14
11004        Elizabeth  Johnson 1979-08-05
>>> t2.index
Int64Index([11000, 11001, 11002, 11003, 11004, 11005, 11006, 11007, 11008, 11009,
. . .
29474, 29475, 29476, 29477, 29478, 29479, 29480, 29481, 29482,
29483],
dtype='int64', name="CustomerKey", length=18484)
清单 6-23
将列映射为索引
```

请注意，从数据库中读取的 `CustomerKey` 列现在成为了 `t2` DataFrame 的行标签。



## 查询关系型数据库表

在分析工作中，我们经常需要针对目标数据集构建 SQL 查询，以返回行和列来构建 DataFrame。使用 `read_sql_query()` 读取器向数据库发送 SQL 查询，并从返回的结果集中形成 DataFrame。此功能在清单 6-24 中进行了说明。

```
>>> q1 = pd.read_sql_query('SELECT FirstName, LastName, Gender, BirthDate, YearlyIncome '
...                  'FROM dbo.DimCustomer '
...                  'WHERE YearlyIncome > 50000; '
...                         , engine)
>>> print(q1[['FirstName', 'LastName', 'BirthDate']].tail(5))
FirstName LastName   BirthDate
9853     Edgar    Perez  1964-05-17
9854     Alvin      Pal  1963-01-11
9855    Wesley    Huang  1971-02-10
9856     Roger    Zheng  1966-03-02
9857    Isaiah  Edwards  1971-03-11
清单 6-24
从查询关系型数据库得到的 DataFrame
```

在此示例中，`read_sql_query()` 的第一个参数是适用于 SQL Server 的有效 T-SQL 查询。紧随其后的是 `engine` 对象，该对象保存了先前创建的数据库连接信息。此调用创建了 `q1` DataFrame。请注意 SQL 查询的每一行如何在结束引号前使用单引号和一个空格。

清单 6-25 展示了清单 6-22 中的 SAS 对应实现。此示例具有与清单 6-22 相同的 `SELECT` 列表。使用 `PROC PWENCODE` 对密码字符串进行编码，以确保密码字符串不以明文形式存储。或者，您可以将编码后的密码字符串分配给一个 SAS 宏变量，如下所示：

```
proc pwencode in="YOUR_PASSWORD_HERE" out=pwtemp;
run;
```

这定义了保存编码后密码字符串的宏变量 `&pwtemp`。

```
4   proc pwencode in=XXXXXXXXXXX;
5   run;
{SAS002}XXXXXXXXXXXXXXXXXXXXXXXXXXXXA2522
6   libname sqlsrvr odbc
7           uid=randy
8           pwd={SAS002}XXXXXXXXXXXXXXXXXXXXXXXXXXXXA2522
9           datasrc=AdventureWorksDW
10          bulkload=yes;
注意：库引用 SQLSRVR 已成功分配如下：
引擎：        ODBC
物理名称： AdventureWorksDW
11 title1 "默认输入格式和输出格式";
12 proc sql;
13    create table customers as
14    select FirstName
15           ,LastName
16           ,BirthDate
17           ,Gender
18           ,YearlyIncome
19           ,CustomerKey
20        from sqlsrvr.DimCustomer;
注意：表 WORK.CUSTOMERS 已创建，包含 18484 行和 6 列。
21     select name
22           ,informat
23           ,format
24        from DICTIONARY.COLUMNS
25        where libname = 'WORK' &
26              memname = 'CUSTOMERS';
27 quit;
清单 6-25
SAS 通过 ODBC 访问 SQL Server
```

第二组 `PROC SQL` 语句（第 21–26 行）查询 SAS 维护的表 `DICTIONARY.COLUMNS`，以返回分配给 `WORK.CUSTOMERS` 列的格式和输入格式。SAS 的格式和输入格式类似于列类型，输入格式指示如何读取输入值，而格式指示如何写入输出值。

在此例中，传入的 SQL Server 表中 `BirthDate` 列的值使用 SAS 的 `$10.` 输入格式读取，将该值视为一个 10 字节长的字符串。`PROC SQL` 的输出显示在图 6-19 中。

![../images/440803_1_En_6_Chapter/440803_1_En_6_Fig19_HTML.jpg](img/440803_1_En_6_Fig19_HTML.jpg)

图 6-19

SAS 分配的客户表默认格式和输入格式

为了在 SAS 日期时间表达式中使用传入的 `BirthDate` 变量，需要后续的数据步（Data Step）将 `BirthDate` 变量的值复制到另一个为日期时间处理而格式化的变量中。清单 6-26 演示了复制 `customers` 数据集，并使用 `INPUT` 函数将 `BirthDate` 变量的原始字符值加载到一个数值变量中，并为其分配一个永久的 `YYMMDD10` 格式。

与 Python 不同，现有的 SAS 变量无法重新转换类型。要输出 `BirthDate` 变量具有日期时间格式的 `customers` 数据集，需要复制该数据集，将传入的 `BirthDate` 变量重命名（本例中重命名为 `dob`），然后使用 `INPUT` 函数将 `dob` 的值赋给输出的 `BirthDate` 变量。

```
4  data customers(drop = dob);
5     set customers(rename=(BirthDate = dob));
6  length BirthDate 8;

8  BirthDate = input(dob,yymmdd10.);
9  format BirthDate yymmdd10.;
10  run;
注意：从数据集 WORK.CUSTOMERS 中读取了 18484 个观测值。
注意：数据集 WORK.CUSTOMERS 包含 18484 个观测值和 6 个变量。
11  title1 "修改后的输入格式和输出格式";
12  proc sql;
13     select name
14           ,informat
15           ,format
16        from DICTIONARY.COLUMNS
17        where libname = 'WORK' &
18           memname = 'CUSTOMERS';
19  quit;
清单 6-26
将 BirthDate 变量映射为日期时间变量
```

图 6-20 使用 `PROC SQL` 查询 SAS DICTIONARY 表，以显示分配给修改后的 `customers` 数据集的输入格式和输出格式。

![../images/440803_1_En_6_Chapter/440803_1_En_6_Fig20_HTML.jpg](img/440803_1_En_6_Fig20_HTML.jpg)

图 6-20

客户数据集修改后的格式和输入格式

并非所有 SQL 查询都会返回结果集。清单 6-27 演示了 `sql.execute()` 函数的使用。这对于不返回结果集的查询（例如 `CREATE TABLE`、`DROP`、`INSERT` 语句等）非常有用。这些 SQL 语句特定于目标关系型数据库。

```
>>> from pandas.io import sql
>>> sql.execute('USE AdventureWorksDW2017; ', engine)

>>> sql.execute('DROP TABLE CustomerPy', engine)

>>> sql.execute("CREATE TABLE CustomerPy (ID int,           \
...             Name nvarchar(255),                         \
...             StartDate date);", engine)

清单 6-27
sql.execute() 语句
```

在此例中，针对 SQL Server 的 T-SQL 语法通过以下语句 `DROP` 了 `CustomerPy` 表：

```
sql.execute('DROP TABLE CustomerPy', engine)
```

随后是一条 `CREATE TABLE` 语句来定义 `CustomerPy` 表：

```
sql.execute("CREATE TABLE CustomerPy (ID int,
Name nvarchar(255),
StartDate date);", engine)
```

图 6-21 显示了使用 `sql.execute()` 语句创建的 SQL Server 表 `CustomerPy` 的物理属性。

![../images/440803_1_En_6_Chapter/440803_1_En_6_Fig21_HTML.jpg](img/440803_1_En_6_Fig21_HTML.jpg)

图 6-21

sql.execute() 结果

清单 6-28 演示了如何使用 SQL 直通（pass-thru）工具作为包装器，通过 ODBC API 将 T-SQL 语句直接传递给 SQL Server。此示例是清单 6-27 的对应实现，用于将不返回结果集的 SQL 传递给数据库。

```
4  proc sql;
5     connect to odbc as sqlsrvr
6                     (dsn=AdventureWorksDW
7                      uid=randy
8                      password=
8!                 {SAS002}XXXXXXXXXXXXXXXXXXXXXXXXXXXXA2522);

10       exec
11        (CREATE TABLE CustomerPy (ID int,
12                  Name nvarchar(255),
13                  StartDate date)) by sqlsrvr;

15    %put 注意：SQL Server 的返回代码为：&sqlxrc;
注意：SQL Server 的返回代码为：0
16     %put 注意：SQL Server 的返回消息为：&sqlxmsg;
注意：SQL Server 的返回消息为：



18     select * from connection to sqlsrvr
19        (ODBC::SQLTables (,,"CustomerPy",));
20      disconnect from sqlsrvr;

22     %put Note:  Return Code for SQL Server is: &sqlxrc;
Note:  Return Code for SQL Server is: 0
23     %put Note:  Return Message for SQL Server is: &sqlxmsg;
Note:  Return Message for SQL Server is:
24     quit;
清单 6-28
SAS 直通至 SQL Server
```

使用 SAS SQL 直通技术时，括号表达式内的任何语句都会直接传递给数据库库 API，此处为 ODBC。

```
(CREATE TABLE CustomerPy (ID int,
Name nvarchar(255),
StartDate date)
```

SAS/Access to ODBC 支持对 `ODBC::SQLAPI.` 的调用。该接口充当查询 RDBMS 目录表的替代方法。在此示例中

```
select * from connection to sqlsrvr
(ODBC::SQLTables (,,"CustomerPy",));
```

返回有关已创建的 `CustomerPy` 表的信息。图 6-22 显示了查询结果。

![../images/440803_1_En_6_Chapter/440803_1_En_6_Fig22_HTML.jpg](img/440803_1_En_6_Fig22_HTML.jpg)

图 6-22

CustomerPy 属性

## 读取 SAS 数据集

组织通常会在文件系统上存储大量永久 SAS 数据集。pandas 提供了 `read_sas()` 读取器，用于通过读取永久 SAS 数据集来创建 DataFrame。永久 SAS 数据集通常被称为 .sas7bdat 文件（以 SAS 在 Windows 和 Unix 文件系统上命名数据集文件时使用的扩展名命名）。清单 6-29 使用数据步创建永久 SAS 数据集 `out_data.to_df`，其中 `out_data` 映射到文件系统位置 `C:\data`，`to_df` 是数据集的名称，Windows 将其识别为文件：`C:\data\to_df.sas7bdat`。

```
4 libname out_data 'c:\data';
NOTE: Libref OUT_DATA was successfully assigned as follows:
Engine:        V9
Physical Name: c:\data
5 data out_data.to_df;
6    length even_odd $ 4;
7    call streaminit(987650);
8    do datetime = '01Dec2018 00:00'dt to '02Dec2018 00:00'dt by 60;
9       amount = rand("Uniform", 50, 1200);
10       quantity = int(rand("Uniform", 1000, 5000));
12       if int(mod(quantity,2)) = 0 then even_odd = 'Even';
12          else even_odd = 'Odd';
13       output;
14    end;
15 format datetime datetime16.
16        amount dollar12.2
17        quantity comma10.;
18 run;
NOTE: The dataset OUT_DATA.TO_DF has 1441 observations and 4 variables.
19 proc contents data=out_data.to_df;
20 run;
21 proc print data=out_data.to_df(obs=5);
22 run;
NOTE: There were 5 observations read from the dataset OUT_DATA.TO_DF.
清单 6-29
为 read_sas() 创建 SAS 数据集
```

SAS 的 `datetime` 变量格式化为日期时间常量；`amount` 变量格式化为在值前添加美元符号 ($)，`quantity` 变量格式化为在其值中嵌入逗号 (,)。图 6-23 使用 `PROC CONTENTS` 显示数据集的属性信息。请注意，由于我们使用的是 Windows，写入文件系统的 SAS 数据集使用 `wlatin1` 编码。

![../images/440803_1_En_6_Chapter/440803_1_En_6_Fig23_HTML.jpg](img/440803_1_En_6_Fig23_HTML.jpg)

图 6-23

OUT_DATA.TO_DF 的属性

图 6-24 使用 `PROC PRINT` 显示数据集的前五个观测值。

![../images/440803_1_En_6_Chapter/440803_1_En_6_Fig24_HTML.jpg](img/440803_1_En_6_Fig24_HTML.jpg)

图 6-24

OUT_DATA.TO_DF 的输出

将 `OUT_DATA.TO_DF SAS` 数据集写入文件系统后，它可以作为输入用于调用 `read_sas()` 读取器以创建 DataFrame。清单 6-30 演示了创建 `from_sas` DataFrame 的过程。

```
>>> from_sas = pd.read_sas("c:\\Data\\to_df.sas7bdat",
...                        format='SAS7BDAT',
...                        encoding = 'latin-1')
>>> from_sas.info()

RangeIndex: 1441 entries, 0 to 1440
Data columns (total 4 columns):
even_odd    1441 non-null object
datetime    1441 non-null datetime64[ns]
amount      1441 non-null float64
quantity    1441 non-null float64
dtypes: datetime64ns, float64(2), object(1)
memory usage: 45.1+ KB
>>> print(from_sas.head(5))
even_odd            datetime       amount  quantity
0      Odd 2018-12-01 00:00:00   340.629296    3955.0
1     Even 2018-12-01 00:01:00  1143.526378    1036.0
2     Even 2018-12-01 00:02:00   209.394104    2846.0
3     Even 2018-12-01 00:03:00   348.086155    1930.0
4     Even 2018-12-01 00:04:00   805.929860    3076.0
清单 6-30
从 SAS 数据集创建 DataFrame
```

对 `read_sas()` 读取器的调用，其第一个参数是 `OUT_DATA.TO_DF` 数据集（SAS 中的名称）的完整 Windows 路径。第二个参数 `format=` 的值为 `SAS7BDAT`。如果 SAS 数据集是传输格式，则此值设置为 `XPORT`。第三个参数 `encoding=` 设置为 `latin-1`，以匹配 `to_df.sas7bdat` 数据集（Windows 中的名称）的编码。

`read_sas()` 读取器会为目标输入文件发出文件锁，以便读取 SAS 数据集。如果在执行 `read_sas()` 读取器后尝试打开 SAS 数据集进行输出，这可能会导致文件争用问题。SAS 日志将发出以下错误：

```
ERROR: A lock is not available for OUT_DATA.TO_DF.DATA.
NOTE: The SAS System stopped processing this step because of errors.
WARNING: The dataset OUT_DATA.TO_DF was only partially opened and will not be saved.
```

如果遇到这种情况，结束用于调用 `read_sas()` 读取器的 Python 会话即可释放文件锁。

pandas 库不提供 write_sas 写入器。在第 8 章“SASPy 模块”中，我们将详细介绍如何使用 SAS 研究所的开源 SASPy 模块在 pandas DataFrame 和 SAS 数据集之间执行双向数据交换。



## 编写关系型数据库表

pandas 库提供了使用 `to_sql()` 写入器将 DataFrame 写入为关系型数据库表的能力。参考清单 6-31，它使用了在清单 6-30 中创建的 `from_sas` DataFrame。在此示例中，`from_sas` DataFrame 调用了 `to_sql()` 方法，尝试创建 `SQLTableFromDF` SQL Server 表。此调用返回了一个 ODBC 错误，表明 `to_sql()` 语法正确，但底层 SQLAlchemy 对 ODBC API 的调用失败。

```
>>> from_sas.to_sql('SQLTableFromDF', engine, if_exists="replace", index=False)
pyodbc.ProgrammingError: ('42000', '[42000] [Microsoft][ODBC SQL Server Driver][SQL Server]The incoming request has too many parameters. The server supports a maximum of 2100 parameters. Reduce the number of parameters and resend the request. (8003)
清单 6-31
将 DataFrame 写入表
```

如果你使用的 ODBC 驱动程序与此处使用的 SQL Server 驱动程序不同，你可能会遇到不同的错误消息，指示 SQL 插入被拒绝。幸运的是，通过为 `to_sql()` 写入器使用 `chunksize=` 参数，可以轻松消除此错误，如清单 6-32 所示。

```
>>> from_sas.to_sql('SQLTableFromDF', engine, if_exists="replace", chunksize=100, index=False)
清单 6-32
分块将 DataFrame 写入表
```

`to_sql()` 方法调用的参数如下：

1.  要写入的关系型数据库目标表，此处为 `SQLTableFromDF`。
2.  包含关系型数据库连接字符串的 `engine` 对象，该字符串在清单 6-20 中定义。
3.  `if_exists='replace'` 消除了在目标表已存在时显式执行 `DROP` 操作的需要。
4.  `chunksize=100` 允许以 100 行为增量进行写入，以避免在尝试将较大的 DataFrame 加载到关系型数据库表时出现大小限制问题。
5.  `index=False` 在将 DataFrame 值加载到关系型数据库表时，不会定义主键列。

与 SAS 不同，当 `to_sql()` 写入器写入关系型数据库表时，它不会返回消息或提供返回码来指示成功。当然，我们可以向关系型数据库发送查询来验证 `SQLTableFromDF` SQL Server 表是否存在，这正是清单 6-33 的目的。

```
>>> confirm1 = pd.read_sql_query("SELECT column_name as 'COL_NAME', "
...            "data_type as 'Data_Type', "
...            "IS_NULLABLE as 'Nulls Valid' "
...            "FROM information_schema.columns "
...            "WHERE table_name = 'SQLTableFromDF' ", engine)
>>> print(confirm1)
COL_NAME Data_Type Nulls Valid
0  even_odd   varchar         YES
1  datetime  datetime         YES
2    amount     float         YES
3  quantity     float         YES
清单 6-33
确认 to_sql() 写入
```

请注意引号的使用。在调用 `read_sql_query()` 读取器时，每个物理行都需要双引号。单引号用于在 T-SQL `AS` 关键字之后标记列标题，并且 T-SQL `WHERE` 子句中也使用了单引号。这些单引号会被传递给关系型数据库引擎，因为它们是有效 T-SQL 查询的必要元素。

图 6-25 显示了在 SQL Server Management Studio 中执行此查询的输出。

![../images/440803_1_En_6_Chapter/440803_1_En_6_Fig25_HTML.jpg](img/440803_1_En_6_Fig25_HTML.jpg)

图 6-25

SQL Server 表写入确认

在清单 6-32 的情况下，`from_sas` DataFrame 中没有缺失值。不同数据格式之间的缺失值有时可能具有挑战性，因为每种数据格式使用不同的哨兵值来表示“缺失”。

在 DataFrame 的情况下，缺失值可以是 `float64` 类型的 `NaN` 和 `datetime64` 类型的 `NaT`（表示非时间）。参考清单 6-34。此示例的目标是将生成的 `to_mssql` DataFrame 加载到 SQL Server 表中，以确保后续的 `SQL` 查询能够正确处理这些缺失值。

```
>>> import numpy as np
>>> from_sas.loc[from_sas['quantity'] >> from_sas.loc[from_sas['quantity'] >>
>>> to_mssql = from_sas.copy()
>>>
>>> from_sas.isnull().sum()
even_odd      0
datetime    363
amount      363
quantity      0
dtype: int64
>>> print(to_mssql.head(5))
even_odd            datetime      amount  quantity
0      Odd 2018-12-01 00:00:00  340.629296    3955.0
1     Even                 NaT         NaN    1036.0
2     Even 2018-12-01 00:02:00  209.394104    2846.0
3     Even                 NaT         NaN    1930.0
4     Even 2018-12-01 00:04:00  805.929860    3076.0
清单 6-34
向 DataFrame 中插入缺失值
```

此示例使用 `loc()` 索引器查找满足 `quantity` 列值小于 2000 这一逻辑条件的行。如果找到，则将 `amount` 列和 `datetime` 列的值设置为 `np.NaN`。有关使用 `loc()` 索引器按条件更新值的更多详细信息，请参阅第 5 章“数据管理”中的“条件更新”部分。

在此示例中，请注意 `datetime` 列（其类型为 `datetime64`）的缺失值是 `NaT`。在这两种情况下，链式属性 `.isnull().sum()` 表明 `to_mssql` DataFrame 中存在包含缺失值的行。

参考清单 6-35。在此示例中，我们将 `from_sas` DataFrame 复制到 `to_mssql` DataFrame。随后调用 `to_sql()` 写入器，将 `to_mssql` DataFrame 加载到 `SQLTableFromDF2` SQL Server 表中。

```
>>> to_mssql = from_sas.copy()
>>>
>>> to_mssql.to_sql('SQLTableFromDF2', engine, if_exists="replace", chunksize=100, index=False)
>>> confirm2 = pd.read_sql_query("SELECT TOP 5 * "
...                              "FROM SQLTableFromDF2 "
...                              "WHERE amount is NULL ", engine)
>>>
>>> print(confirm2)
even_odd datetime amount  quantity
0     Even     None   None    1036.0
1     Even     None   None    1930.0
2      Odd     None   None    1677.0
3     Even     None   None    1352.0
4     Even     None   None    1876.0
清单 6-35
验证读取缺失值
```

语法

```
to_mssql.to_sql('SQLTableFromDF2', engine, if_exists="replace", chunksize=100, index=False)
```

创建了 `SQLTableFromDF2` SQL Server 表。语法

```
confirm2 = pd.read_sql_query("SELECT TOP 5 * "
...                          "FROM SQLTableFromDF2 "
...                          "WHERE amount is NULL ", engine)
```

执行了一个 T-SQL 查询，使用 T-SQL `WHERE` 子句从表中返回前五行，以创建 `confirm2` DataFrame

```
WHERE amount is NULL
```

对 `confirm2` DataFrame 调用 `print()` 函数，显示了 `datetime` 和 `amount` 列的值，这些值从 DataFrame 到 SQL Server 表再回到 DataFrame 完成了一个往返，同时保持了两种数据格式之间缺失值的完整性。

## 总结

数据分析任务通常需要构建一个数据处理管道，以在多种不同数据格式之间获取和格式化数据。本章为用户提供了扎实的基础，使其能够使用不同的 pandas 读取器获取数据并将其加载到 DataFrame 中，并演示了如何将 DataFrame 值写入 .csv、.xls、.sas7bdat 和关系型数据库表。通过将这些知识添加到自己的技能库中，用户能够构建更复杂的脚本来处理一系列数据分析任务。



# 7. 日期与时间

日期和时间数据可能会令人困惑，因为存在许多不同的格式，它们可能表示相同或不同的值，具体取决于我们所处的位置和所做的事情。日期和时间值的处理在每个领域都很重要，并且在计算持续时间、GPS 三角定位、优步行程以及能否与世界各地同事安排会议等方面都至关重要。此外，正如我们将看到的，Python 和 SAS 等语言对日历函数使用了不同的偏移量。由于处理来自全球不同时区的日期和日期时间值，常常会引发额外的混淆。

不同的 Python 模块定义了多种日期和时间对象及函数。在本章中，我们将从 Python 内置的 `datetime` 模块开始。这里涵盖的主题包括：

*   `date`

*   `time`

*   `datetime`

*   `timedelta`

*   `tzinfo`

我们还将简要介绍一些有用的第三方日期相关模块。

## 日期对象

Python 的 `date` 对象表示基于当前公历的、由日历年份、月份和日期组成的日期值。公元 1 年 1 月 1 日是第 1 天，公元 1 年 1 月 2 日是第 2 天，依此类推。Python 日期值的范围从公元 0001 年 1 月 1 日到公元 9999 年 12 月 31 日。在内部，日期对象由年、月、日的值组成。

相比之下，SAS 对日期、日期时间和时间值使用了三个计数器。SAS 日期常量使用从 1960 年 1 月 1 日偏移的天数，有效 SAS 日期值的范围是从公元 1582 年 1 月 1 日到公元 20000 年 12 月 31 日。SAS 日期时间常量使用从 1960 年 1 月 1 日午夜偏移的秒数。SAS 时间常量从午夜开始，递增到 86,400，即一天中的秒数。SAS 时间常数的分辨率为 1 秒。

### 返回今天的日期

我们首先回顾 Python 和 SAS 的 `today()` 函数，它们都用于返回当前的本地日期。从代码清单 7-1 开始。

```
>>> from datetime import date
>>> now = date.today()
>>> print('\n', 'Today is:     ', now,
...       '\n', 'now Data Type:', type(now))
Today is:      2019-01-06
now Data Type: 
代码清单 7-1
Python today() 函数
```

对于 Python，通过调用 `today()` 函数创建了 `now` 对象，该函数返回当前日期，并使用默认显示格式打印。在本章后面，我们将探讨如何更改默认显示格式。`now` 对象是一个 datetime 对象。Python datetime 对象可以使用简单和复杂的方法进行日期和时间操作。Python 的 date 对象类似于 SAS 的日期常量。

类似地，Python 和 SAS 都提供了许多用于操作日期值的函数。SAS 的 `TODAY` 函数与其 Python 对应函数的行为相同，都返回当前日期。代码清单 7-2 演示了与代码清单 7-1 相同的逻辑。

```
4 data _null_;
5    now = today();
6    put 'Today is: ' now yymmdd10.; ;
7 run;
OUTPUT:
Today is: 2019-01-06
代码清单 7-2
SAS TODAY 函数
```

Python 和 SAS 之间的另一个区别是，Python 以默认格式显示日期对象，而 SAS 则将日期常量显示为数值。SAS 日期常量必须始终附带 SAS 提供的或用户提供的格式，才能将值输出为人类可读的形式。Python 的默认日期格式对应于 SAS 提供的 `yymmdd10.` 格式。

Python 的 `date` 对象提供了诸如 `.year`、`.month` 和 `.day` 等属性，分别用于返回年、月、日的值。这些属性返回整数值。这些属性类似于 SAS 中用于从 SAS 日期常量分别返回年、月、日的 `YEAR`、`MONTH` 和 `DAY` 函数。请参见代码清单 7-3。

```
>>> from datetime import date
>>>
>>> nl    = '\n'
>>>
>>> d1    = date(1960, 1, 2)
>>> day   = d1.day
>>> month = d1.month
>>> year  = d1.year
>>>
>>> print(nl, 'd1:             '  , d1,
...       nl, 'd1 data type:   '  , type(d1),
...       nl, 'day:            '  , day,
...       nl, 'day data type:  '  , type(day),
...       nl, 'month:          '  , month,
...       nl, 'month data type:'  , type(month),
...       nl, 'year:           '  , year,
...   nl, 'year data type: '  , type(year))
d1:              1960-01-02
d1 data type:    
day:             2
day data type:   
month:           1
month data type: 
year:            1960
year data type:  
代码清单 7-3
Python 日期属性
```

`d1` 对象是通过调用 `date()` 构造函数创建的日期对象。`date()` 构造函数的规则是：所有参数都是必需的，值必须是整数，并且它们必须在以下范围内：

*   1 <= 年份 <= 9999

*   1 <= 月份 <= 12

*   1 <= 日 <= 给定月份和年份中的有效天数

代码清单 7-4 分别演示了 Python 日期对象的 `.min`、`.max` 和 `.res` 属性，用于表示最早日期、最晚日期和分辨率。

```
>>> import datetime
>>>
>>> nl       = '\n'
>>>
>>> early_dt = datetime.date.min
>>> late_dt  = datetime.date.max
>>> res      = datetime.date.resolution
>>>
>>> print(nl, 'Earliest Date:' ,early_dt,
...       nl, 'Latest Date:'   ,late_dt,
...       nl, 'Resolution:'    ,res)
Earliest Date: 0001-01-01
Latest Date: 9999-12-31
Resolution: 1 day, 0:00:00
代码清单 7-4
Python 日期范围

与代码清单 7-4 对应的是代码清单 7-5 中所示的 SAS 程序。该程序演示了 `YEAR`、`MONTH` 和 `DAY` 函数。回想一下，SAS 日期常量用引号括起来（类似于字符串），并在值的末尾连接“D”或‘d’以表示字面日期常量。SAS 日期字面量的“数据类型”是数值，表示从 1960 年 1 月 1 日开始的偏移量。

```
4 data _null_;
5   d1    = '2jan1960'd;
6   day   = day(d1);
7   month = month(d1);
8   year  = year(d1);

10 put 'Day:   ' day   /
12     'Month: ' month /
13     'Year:  ' year;
14   run;
OUTPUT:
Day:   2
Month: 1
Year:  1960
代码清单 7-5
SAS 日期函数
```



### 日期操作

Python 的 `date` 类允许将日期值分配给对象，这些对象可以进行算术运算。请参考代码清单 7-6。这里我们想要计算两个日期之间的间隔天数：1960 年 1 月 2 日和 2019 年 7 月 4 日。

```
>>> from datetime import date
>>>
>>> nl  = '\n'
>>>
>>> d1  = date(1960, 1, 2)
>>> d2  = date(2019, 7, 4)
>>> dif = d2 - d1
>>>
>>> print(nl                    , d1,
...       nl                    , d2,
...       nl,
...       nl, 'Difference:'     , dif,
...       nl, 'dif data type:'  , type(dif))
1960-01-02
2019-07-04
Difference: 21733 days, 0:00:00
dif data type: 
Listing 7-6
Python Date Manipulation
```

在这个例子中，对象 `d1` 和 `d2` 是通过调用 `date()` 构造函数形成的日期对象。作为日期对象，`d1` 和 `d2` 可以用于日期算术运算，例如计算两个日期之间的间隔。生成的 `dif` 对象是一个 `Timedelta`，我们将在本章后面探讨。在本例中，两个日期之间相隔 21,733 天。

代码清单 7-7 是代码清单 7-6 的类比。由于 SAS 日期常量是相对于 1960 年 1 月 1 日的偏移量，因此它们可以用于简单的日期算术运算。

```
4 data _null_;
5   d1  =  '2jan1960'd;
6   d2  =  '4jul2019'd;
7   dif =  d2 - d1;

9  put d1  yymmdd10\.  /
10     d2  yymmdd10\.  /
11     dif 'days';
12 run;
OUTPUT:
1960-01-02
2019-07-04
21733 days
Listing 7-7
SAS Date Manipulation
```

在这个例子中，SAS 变量 `d1` 和 `d2` 被分配了任意的日期字面常量。`dif` 变量返回这两个日期之间的天数。

与任何语言一样，解决给定问题可以使用多种方法。例如，考虑代码清单 7-8，它是确定两个日期之间间隔天数的另一种方法，类似于代码清单 7-6。

这个例子引入了 `toordinal()` 方法来创建 `d1` 和 `d2` 对象，这些对象是方法调用返回的整数，用于计算两个日期之间的间隔天数。

```
>>> from datetime import date
>>>
>>> nl  = '\n'
>>>
>>> d1  = date(1960, 1, 2).toordinal()
>>> d2  = date(2019, 7, 4).toordinal()
>>> dif = d2 - d1
>>>
>>> print(nl, 'Ordinal for 02Jan1960:' ,d1,
...       nl, 'Ordinal for 07Jul2019:' ,d2,
...       nl, 'Difference in Days:'    ,dif)
Ordinal for 02Jan1960: 715511
Ordinal for 07Jul2019: 737244
Difference in Days: 21733
Listing 7-8
Python toordinal() Function
```

`toordinal()` 方法返回 1960 年 1 月 2 日的序数值，并将其分配给 `d1` 对象。同样，`toordinal()` 方法返回 2019 年 7 月 4 日的序数值，并将其分配给 `d2` 对象。`dif` 对象被分配了 `d1` 和 `d2` 对象之间的差值。结果是这两个日期之间的天数。与代码清单 7-6 不同，`dif` 对象的类型是 int，而不是返回一个 Timedelta。

Python 提供了解析日期对象并返回其组成成分的方法。请参考代码清单 7-9。在这个例子中，`dow1` 对象被分配了调用 `weekday()` 函数返回的整数值，在本例中，返回整数值 2。`weekday()` 函数使用从零 (0) 开始的索引，其中零 (0) 代表星期一，一 (1) 代表星期二，依此类推。

```
>>> from datetime import datetime, date
>>>
>>> nl      = '\n'
>>>
>>> d1      = datetime(year=2019, month =12, day=25)
>>> dow1    = d1.weekday()
>>>
>>> dow2    = d1.isoweekday()
>>> iso_cal = date(2019, 12, 25).isocalendar()
>>>
>>> print(nl, 'Day of Week:'     ,dow1,
...       nl, 'ISO Day of Week:' ,dow2,
...       nl, 'ISO Calendar:'    ,iso_cal)
Day of Week: 2
ISO Day of Week: 3
ISO Calendar: (2019, 52, 3)
Listing 7-9
Python weekday() Function
```

其中 `dow1` 对象调用了 `weekday()` 函数，相比之下，`dow2` 对象调用了 `isoweekday()` 函数，返回的整数值中，一 (1) 代表星期一，7 代表星期日。

本例中演示了 `.isocalendar` 属性，它解析 `d1` 日期对象，返回一个包含 ISO 年份、ISO 周数和 ISO 星期几的三元组值。

对应的 SAS 程序如代码清单 7-10 所示。

```
4  data _null_;
5     d1  = '25Dec2019'd;
6     dow = weekday(d1);
7     week1 = week(d1, 'u');
8     week2 = week(d1, 'v');
9     year  = year(d1);

12 put 'Day of Week: ' dow /
13     'Week1: ' week1     /
14     'Week2: ' week2     /
15     'Year:  ' year;
16 run;
OUTPUT:
Day of Week: 4
Week1: 51
Week2: 52
Year:  2019
Listing 7-10
SAS WEEKDAY and WEEK Functions
```

在这个例子中，对 SAS `WEEKDAY` 函数的调用结果被分配给 `dow` 变量，并返回值 4。`WEEKDAY` 函数使用一 (1) 代表星期日，二 (2) 代表星期一，依此类推。

`WEEK` 函数返回一个介于 1 到 53 之间的整数值，表示一年中的第几周。`week1` 变量被分配了调用 `WEEK` 函数时返回的值，该调用使用 `d1` 变量作为其第一个参数，后跟可选的 '`u`' 描述符。此描述符是默认值，使用星期日作为一周的第一天。

`week2` 变量被分配了调用 `WEEK` 函数时返回的值，后跟可选的 `'v'` 描述符。此描述符使用星期一作为一周的第一天，并将 1 月 4 日和一年中的第一个星期四纳入第 1 周。如果一月的第一个星期一是 2 日、3 日或 4 日，那么这些天被认为属于前一年的最后一周。

虽然 Python 和 SAS 的 `WEEKDAY` 函数都很有用，但如果将返回的整数值映射到星期几的名称，它们通常更有意义。对于 Python，我们引入了 calendar 模块。与 date 模块一样，calendar 模块使用公元 1 年 1 月 1 日作为第 1 天，并提供日历日期处理函数并支持格式化。默认情况下，`firstweekday()` 函数返回零 (0) 并映射到星期一。

首先考虑 `calendar.day_name` 属性是如何工作的。代码清单 7-11 演示了 `calendar.day_name` 作为一个 Python 列表，可以通过提供 0 到 6 之间的整数值作为索引来查询。

```
>>> import calendar
>>> list(calendar.day_name)
['Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday', 'Sunday']
>>>
>>> calendar.day_name[6]
'Sunday'
Listing 7-11
Calendar.day_name Attribute
```

在这个例子中，我们提供索引值 6 以返回字符串 'Sunday'。

现在我们有了 calendar 模块，我们可以使用它，其方式类似于 SAS 格式将值映射到其他表示形式。

代码清单 7-12 演示了这个概念。`dow2` 对象被分配了调用 `calendar.weekday()` 函数为 2019 年 12 月 25 日返回的整数值。

```
>>> import calendar
>>>
>>> nl   = '\n'
>>>
>>> dow2 = calendar.weekday(2019, 12, 25)
>>> nod2 = calendar.day_name[dow2]
>>>
>>> print(nl, 'Day of Week:' , dow2,
...       nl, 'Name of Day:' , nod2)
Day of Week: 2
Name of Day: Wednesday
Listing 7-12
Python Return Week Day Name
```

`dow2` 对象被用作 `calendar.day_name` 的索引，返回字符串 'Wednesday'。回想一下，Python 使用从零开始的索引。在这种情况下，0 映射到星期一。

对应的 SAS 示例如代码清单 7-13 所示。

```
4 data _null_;
5    d2   = '25Dec2019'd;
6    dow2 = weekday(d2);
7    nod2 = put(d2, weekdate9.);

9  put 'Day of Week: ' dow2 /
10     'Name of Day: ' nod2;
11 run;
OUTPUT:
Day of Week: 4
Name of Day: Wednesday
Listing 7-13
SAS Return Week Day Names
```



在本例中，`d2` 变量是一个日期变量，作为参数传递给 `WEEKDAY` 函数，返回值为 4。`WEEKDAY` 函数返回一个整数值，其中 1 代表星期日，2 代表星期一，以此类推。`PUT` 函数通过将 `dow2` 变量的值 4 作为第一个参数，并将 SAS 提供的 `WEEKDATE9.` 格式作为第二个参数，创建了 `nod2` 变量。`nod2` 变量保存的值为 ‘Wednesday’。

默认的 Python `weekday()` 函数是一个基于 0 的索引，将星期一映射为一周的开始，而 SAS 的 `WEEKDAY` 函数是一个基于 1 的索引，将星期日映射为一周的开始。

日期运算中的另一个常见任务是基于持续时间计算日期。Python 的 `replace()` 方法提供了一种替换日期对象的 `year`、`month` 和 `day` 参数并返回修改后日期的方式。

请参考清单 7-14。在此示例中，我们将一个任意日期向前回拨六天。

```
>>> from datetime import datetime, date
>>> d1 = date(2018, 12, 31)
>>> if d1 == date(2018, 12, 31):
...     d2 = d1.replace(day=25)
...
>>> print('\n', 'Before replace():', d1,
...       '\n', 'After replace(): ', d2)
Before replace(): 2018-12-31
After replace():  2018-12-25
Listing 7-14
Python Date replace() Method
```

`replace()` 函数将日期值 31 替换为新值 25，实际上是将 `d1` 日期对象的值向前回拨了六 (6) 天。`replace()` 方法对于基本的日期运算（例如计算距离未来事件的天数）非常有用。

请参考清单 7-15。此示例计算从今天到未来日期的天数。它还说明了处理未来日期落在当前年份或未来日期落在下一年份的情况的条件逻辑。

```
>>> today = date.today()
>>> birth_day = date(today.year, 1, 24)
>>>
>>> if birth_day < today:
...     birth_day = birth_day.replace(year=today.year + 1)
...
>>> days_until = abs(birth_day - today)
>>>
>>> print(nl, 'Birthday:'             ,birth_day,
...       nl, 'birth_day Data Type:'  ,type(birth_day), nl,
...       nl, 'Days until Next:'      ,days_until,
...       nl, 'days_until Data Type:' ,type(days_until))
Birthday: 2020-01-24
birth_day Data Type: <class 'datetime.date'>
Days until Next: 240 days, 0:00:00
days_until Data Type: <class 'datetime.timedelta'>
Listing 7-15
Python Count Days Until Birthday
```

在此示例中，`date()` 构造函数的第一个参数是 `today.year` 参数，它返回当前年份，后跟整数 1 表示一月，再后跟整数 24 表示第 24 天。`if` 条件测试输入的生日是否发生在当前年份。

如果生日在当前年份已经过去，则 `if` 条件为 `False` 且不执行。如果生日在当前年份尚未到来，则条件为 `True`，并调用 `replace()` 方法将年份参数增加为 year + 1。

语句

```
days_until = abs(birth_day - today)
```

计算输入生日与今天之间的天数。

相同的逻辑在清单 7-16 中使用 SAS 进行了说明。

```
4    data _null_;

6    today = today();

8    birth_day = '24Jan19'd;

10   if birth_day < today then do;
11      next_birth_day = intnx('year', birth_day, 1, 'sameday');
12      days_until = abs(next_birth_day - today);
13      put 'Next birthday is: ' next_birth_day yymmdd10.;
14   end;

16   else do;
17      next_birth_day = birth_day;
18      put 'Next birthday is: ' next_birth_day yymmdd10.;
19      days_until = abs(next_birth_day - today);
20   end;

22      put days_until ' days';
23   run;
Next birthday is: 2020-01-24
240  days
Listing 7-16
SAS Count Days Until Birthday
```

`IF-THEN/DO-END` 块测试输入的生日是否发生在当前年份。如果评估为真，我们将生日年份增加 1。此代码块类似于清单 7-15 中的 `replace()` 函数。在 SAS 中，递增或递减日期值是使用 `INTNX` 函数完成的。在这种情况下，语法

```
next_birth_day = intnx('year', birth_day, 1, 'sameday');
```

将 `INTNX` 函数返回的日期常量赋值给 `next_birth_day` 变量，该函数有四个参数；它们是：

1.  ‘`year`’ 是间隔值，即按年增量递增日期值。

2.  `birth_day` 指定开始日期。

3.  1 是用于递增开始日期的整数值，在本例中为 1 年，因为 ‘`year`’ 是间隔值。此参数可以是负值，用于从开始日期递减。

4.  ‘`SAMEDAY`’ 是一个可选的对齐参数。

通过在此代码部分计算出的 `next_birth_day`，可以计算出剩余天数并将其赋值给 `days_until` 变量。

在另一种情况下，当输入的生日大于当前日期（`IF-THEN/DO-END` 的假条件）时，执行 `ELSE/DO-END` 条件来计算剩余天数。

### 日期偏移

另一组用于按给定间隔偏移日期的有用 Python 函数是配对的 `fromordinal()` 和 `toordinal()` 方法。当提供一个在允许的 Python 日期范围内的整数时，`fromordinal()` 方法返回一个日期对象。`fromordinal()` 方法从 Python 日期对象返回整数值。这两种方法都在清单 7-17 中进行了说明。

```
>>> from datetime import datetime, date
>>>
>>> nl     = '\n'
>>>
>>> d1     = date(2019, 1, 1)
>>> to_ord = d1.toordinal()
>>>
>>> inc    = to_ord + 1001
>>> d2     = date.fromordinal(inc)
>>>
>>> print(nl, 'd1 Original Date:'    , d1,
...       nl, 'd1 Data Type:'        , type(d1), nl,
...       nl, 'Shifted Date:'        , d2,
...       nl, 'd2 Data Type:'        , type(d2), nl,
...       nl, 'to_ord Object:'       , to_ord,
...       nl, 'to_ord Data Type:'    , type(to_ord))
d1 Original Date: 2019-01-01
d1 Data Type: <class 'datetime.date'>
Shifted Date: 2021-09-28
d2 Data Type: <class 'datetime.date'>
to_ord Object: 737060
to_ord Data Type: <class 'int'>
Listing 7-17
Python Date Shifted 1,001 Days
```

在此示例中，调用 `date()` 构造函数，将 `d1` 日期时间对象的值赋值为 2019 年 1 月 1 日。为了确定 1,001 天后的日历日期，`d1` 日期时间对象调用 `toordinal()` 方法，该方法返回从序数起始日期（公元 1 年 1 月 1 日）到 `d1` 对象日期值的天数，并将此值赋值给 `to_ord` 对象。然后，`to_ord` 对象增加 1,001，并赋值给 `inc` 对象。最后，以 `inc` 对象作为参数调用 `fromordinal()` 函数，将递增后的日期返回给 `d2` 对象。

类似的 SAS 程序逻辑使用 `INTNX` 函数，该函数按给定间隔递增日期、时间或日期时间值，并返回递增或递减后的日期、时间或日期时间。请参见清单 7-18。

```
4 data _null_;
5    d1 = '01Jan2019'd;
6    d2 = intnx('day', d1, 1001);
7 put 'Original Date: ' d1 yymmdd10\. /
8     'Shifted Date:  ' d2 yymmdd10.;
9 run;
OUTPUT:
Original Date: 2019-01-01
Shifted Date:  2021-09-28
Listing 7-18
SAS Date Shifted 1,001 Days
```



## 日期格式化

现在我们来探讨日期和时间的格式化。SAS 和 Python 都提供了多种日期格式以满足大多数需求。Python 使用两种方法来格式化日期时间值：`strftime()` 和 `strptime()`。

Python 的 date、datetime 和 time 对象使用 `strftime()` 方法，通过排列一组格式指令来控制输出外观，从而显示日期时间值。使用 `strftime()` 方法格式化 Python datetime 对象以控制外观，类似于 SAS 或用户自定义格式控制 SAS 日期时间常量显示的方式。`strftime()` 方法还能将 Python datetime 对象转换为字符串。这类似于使用 SAS 的 `PUT` 函数将数值型的 SAS 日期时间常量转换为字符变量。调用 `strftime()` 方法的结果是一个 Python 格式化的日期、时间或日期时间字符串。

相反，`strptime()` 方法则从一个表示日期时间值的字符串创建 datetime 对象，并使用相应的格式指令来控制其外观。这类似于使用 SAS 的 `INPUT` 函数及相关的输入格式，从 SAS 日期常量创建一个字符变量。调用 `strptime()` 方法的结果是一个 Python datetime 对象。

一个有助于记忆它们行为差异的助记符是：

*   `strftime()` 类似于字符串-格式-时间（string-format-time）。
*   `strptime()` 类似于字符串-解析-时间（string-parse-time）。

表 7-1 展示了用于控制 Python datetime 值输出显示的常用格式指令。

表 7-1

常用 Python Datetime 格式指令 ^(¹⁷)

| 指令 | 含义 | 示例 |
| --- | --- | --- |
| %a | 星期几的缩写名称 | Sun, Mon, 等 |
| %A | 星期几的全称 | Sunday, Monday, 等 |
| %w | 星期几的十进制数，0 表示星期日 | 0, 1, …, 6 |
| %b | 月份的缩写名称 | Jan, Feb, … Dec |
| %B | 月份的全称 | January, February, 等 |
| %d | 月份中的第几天，零填充十进制数 | 01, 02, …, 31 |
| %Y | 带世纪的年份，零填充十进制数 | 00, 01, …, 99 |
| %j | 年份中的第几天，零填充十进制数 | 001, 002, …, 366 |
| %H | 小时，24 小时制，零填充十进制数 | 00, 01, …, 23 |
| %I | 小时，12 小时制，零填充十进制数 | 01, 02, …, 12 |
| %p | 上午或下午 | AM, PM |
| %M | 分钟，零填充十进制数 | 00, 01, …, 59 |
| %S | 秒，零填充十进制数 | 00, 01, …, 59 |
| %c | 日期和时间 | Tue Aug 16 21:30:00 1988 |

查看实际运行的示例有助于进一步解释这些概念。从代码清单 7-19 开始。该示例首先调用 `date()` 构造函数，将日期 2019 年 1 月 24 日赋值给 `dt` datetime 对象。

```
>>> from datetime import date, time, datetime
>>>
>>> nl         = '\n'
>>> dt         = date(2019, 1, 24)
>>>
>>> dt_str     = dt.strftime('%d%B%Y')
>>> dt_frm_str = datetime.strptime(dt_str, '%d%B%Y')
>>>
>>> fmt = '%A, %B %dth, %Y'
>>>
>>> print(nl, 'dt Object:'             , dt,
...       nl, 'dt Data Type:'          , type(dt),
...       nl,
...       nl, 'dt_str Object:'         , dt_str,
...       nl, 'dt_str Data Type:'      , type(dt_str),
...       nl,
...       nl, 'dt_frm_str Object:'     , dt_frm_str,
...       nl, 'dt_frm_str Data Type:'  , type(dt_frm_str),
...       nl,
...       nl, 'Display dt_frm_str as:' , dt_frm_str.strftime(fmt),
...       nl, "Using Format Directive, '%A, %B %dth, %Y'")
dt Object: 2019-01-24
dt Data Type: 
dt_str Object: 24January2019
dt_str Data Type: 
dt_frm_str Object: 2019-01-24 00:00:00
dt_frm_str Data Type: 
Display dt_frm_str as: Thursday, January 24th, 2019
Using Format Directive, '%A, %B %dth, %Y'
代码清单 7-19
调用 strftime() 和 strptime() 方法
```

语法

```
dt_str = dt.strftime('%d%B%Y')
```

创建了 `dt_str` 字符串对象，它使用格式指令 `%d%B%Y` 将 `dt` 的日期时间值赋值给它，指示该字符串对象将显示为 24January2019。在 SAS 中，将日期时间对象转换为字符串类似于使用 `PUT` 函数以及关联的格式将数值变量转换为字符变量。

作为 `print()` 函数一部分的语法

```
dt_frm_str.strftime('%A, %B %dth, %Y')
```

将 `dt_frm_str` 字符串对象显示为

```
Thursday, January 24th, 2019
```

我们定义了 `fmt = '%A, %B %dth, %Y'`，并将其用作 `strftime()` 函数的参数

```
dt_frm_str.strftime(fmt)
```

在 SAS 中，这类似于为变量分配一个格式以控制其外观。还要注意，任意字符都可以作为格式指令的一部分包含在内。在此例中，`%dth` 使用 `%d` 指令将月份中的第几天显示为零填充十进制数，后跟字符 `th,`，从而形成字符 `24th,`。

当使用 `strftime()` 方法将 Python datetime 对象转换为字符串时，格式指令的行为类似于 SAS 格式。而当使用 `strptime()` 方法将字符串转换为 datetime 对象时，格式指令的行为类似于 SAS 输入格式。



### 日期转字符串

请参考清单 7-20，其中调用了 `strftime()` 方法将 Python 日期对象转换为字符串。

```
>>> from datetime import date, time, datetime, timedelta
>>>
>>> nl      = '\n'
>>> d3      = date(2019, 12, 25)
>>>
>>> dt_str3 = date.strftime(d3,'%y-%m-%d')
>>> dt_str4 = date.strftime(d3,'%Y-%m-%d')
>>> dt_str5 = date.strftime(d3,'%Y-%B-%d')
>>>
>>> print(nl, 'Date Object d3:'    , d3,
...       nl, 'd3 Data Type:'      , type(d3),
...       nl,
...       nl, 'dt_str3:'           , dt_str3,
...       nl, 'dt_str3 Data Type:' , type(dt_str3),
...       nl,
...       nl, 'dt_str4:'           , dt_str4,
...       nl, 'dt_str4 Data Type:' , type(dt_str4),
...       nl,
...       nl, 'dt_str5:'           , dt_str5,
...       nl, 'dt_str5 Data Type:' , type(dt_str5))
Date Object d3: 2019-12-25
d3 Data Type: 
dt_str3: 19-12-25
dt_str3 Data Type: 
dt_str4: 2019-12-25
dt_str4 Data Type: 
dt_str5: 2019-December-25
dt_str5 Data Type: 
清单 7-20
Python 日期对象转字符串
```

这里多次调用了 `strftime()` 方法，以演示如何使用模式从 datetime 对象返回的字符串进行格式化。

```
dt_str = date.strftime(dN, format_directive)
```

通过调用 `date()` 构造函数创建 `d3` datetime 对象，将其日期设置为 2019 年 12 月 25 日。随后，通过调用 `strftime()` 方法并传入不同的格式指令，返回了三个日期时间格式化的字符串。`format directive` 作为第二个参数传递给 `strftime()` 方法调用，由表 7-1 中列出的指令组成。虽然这些示例使用连字符 (-) 作为字段分隔符，但您可以使用任何分隔符，例如百分号 (%)、斜杠 (/)、冒号 (:)、空格 (ASCII 32) 等，也可以包含任意字符。格式指令需要用引号括起来。

对应的 SAS 程序如清单 7-21 所示。`d3` 变量被赋值为一个日期常量，`VTYPE` 函数返回 `N` 以指示此变量是数值型。程序以 `d3` 变量作为 `PUT` 函数调用的第一个参数，演示了不同的 SAS 格式以呈现不同的输出样式，类似于清单 7-20 中使用的 Python 格式指令。

```
4 data _null_;
5 length tmp_st $ 16;
6    d3        = '25Dec2019'd;
7    date_type = vtype(d3);

9    dt_str3 = put(d3,yymmdd8.);
10   ty_str3 = vtype(dt_str3);

12   dt_str4 = put(d3,yymmdd10.);
13   ty_str4 = vtype(dt_str4);

15   tmp_st  = strip(put(d3,worddatx.));
16   dt_str5 = translate(tmp_st,'-',' ');
17   ty_str5 = vtype(dt_str3);

19 put 'Date Variable d3:  ' d3 date9\.  /
20     'd3 Date Type:      ' date_type  //
21      'dt_str3:           ' dt_str3   /
22      'dt_str3 Data Type: ' ty_str3   //
23      'd2_str4:           ' dt_str4   /
24      'dt_str4 Data Type: ' ty_str4   //
25      'dt_str5:           ' dt_str5   /
26   'dt_str5 Data Type: ' ty_str5;
27 run;
Date Variable d3:  25DEC2019
d3 Date Type:      N
dt_str3:           19-12-25
dt_str3 Data Type: C
d2_str4:           2019-12-25
dt_str4 Data Type: C
dt_str5:           25-December-2019
dt_str5 Data Type: C
清单 7-21
SAS 日期转字符变量
```

调用 `PUT` 函数将数值变量转换为字符变量。`PUT` 函数使用函数调用中指定的格式返回一个值，在此例中，使用的是 SAS 提供的 `YYMMDD8.`、`YYMMDD10.` 和 `WORDDATX.` 格式。`VTYPE` 函数返回变量类型，`C` 表示字符型，`N` 表示数值型。

清单 7-22 演示了如何将 `strftime()` 方法与 `format()` 函数结合使用，以动态格式化字符串。

```
>> from datetime import date
>>>
>>> d4 = date(2019, 12, 25)
>>>
>>> 'In 2019, Christmas is on day {0} and falls on {1}'.format(date.strftime(d4, '%j'),date.strftime(d4, '%A'))
'In 2019, Christmas is on day 359 and falls on Wednesday'
清单 7-22
使用 strftime() 方法进行字符串格式化
```

传递给 `format()` 函数的第一个位置参数 `{0}` 使用了指令

```
date.strftime(d4, '%j')
```

以十进制数形式返回一年中的第几天。第二个位置参数 `{1}` 使用了指令

```
date.strftime(d4, '%A')
```

返回星期几的全名。

### 字符串转日期

现在让我们执行反向过程，将 Python 字符串对象转换为 datetime 对象。使用 `strptime()` 方法从字符串返回一个 datetime 对象。此功能在清单 7-23 中进行了演示。

```
>>> from datetime import datetime, date
>>>
>>> nl     = '\n'
>>> in_fmt = '%Y-%m-%d'
>>>
>>> dt_str = '2019-01-01'
>>> d5 = datetime.strptime(dt_str, in_fmt )
>>>
>>> print(nl, 'dt_str String:'    , dt_str,
...       nl, 'dt_str Data Type:' , type(dt_str),
...       nl,
...       nl, 'd5 Date is:'       , d5,
...       nl, 'd5 Data Type:'     , type(d5))
dt_str String: 2019-01-01
dt_str Data Type: 
d5 Date is: 2019-01-01 00:00:00
d5 Data Type: 
清单 7-23
Python 字符串转日期对象
```

`dt_str` 对象被赋值为字符串 `'2019-01-01'`。`d5` datetime 对象被赋值为调用以下函数的结果：

```
d5 = datetime.strptime(dt_str, '%Y-%m-%d')
```

其中第一个参数是 `dt_str` 对象，第二个参数是与该字符串匹配的指令。

请注意，`strptime()` 方法返回的是一个 datetime 对象，即使我们提供的是日期字符串和相关的指令。顾名思义，datetime 对象同时保存日期和时间值，这将在本章后面讨论。由于我们没有定义时间部分，因此生成的 `d5` datetime 对象被设置为午夜零点。

清单 7-24 是清单 7-23 的对应版本，演示了如何将用于表示日期的字符串的字符变量转换为 SAS 日期常量。

```
4 data _null_;
5    dt_str      = '2019-01-01';
6    d5          = input(dt_str,yymmdd10.);
7    dt_str_type = vtype(dt_str);
8    d5_type     = vtype(d5);

10 put 'Original String: ' dt_str /
11     'Data Type: ' dt_str_type  //
12     'Date is: ' d5 yymmdd10\.   /
13     'Data Type: ' d5_type ;
14  run;
OUTPUT:
Original String: 2019-01-01
Data Type: C
Date is: 2019-01-01
Data Type: N
清单 7-24
SAS 字符变量转日期
```

与清单 7-21 相比，此示例使用 `INPUT` 函数将分配给 `dt_str` 变量的日期字符串映射为日期常量。`VTYPE` 函数返回 `d5` 和 `dt_str` 变量的数据类型。



## 时间对象

在 Python 中，时间对象表示一天中的本地时间，与特定日期无关，并且会根据 `tzinfo` 对象的变化而改变。`tzinfo` 对象将在本章稍后的时区部分进行讨论。`time` 模块使用从 1970 年 1 月 1 日午夜开始的纪元起点（或偏移量）。这一点在代码清单 7-25 中进行了说明。请记住，`datetime` 模块也提供了处理时间的方法和函数。我们将在本章稍后的 `datetime` 对象部分看到更多 Python 时间处理技术。

返回 Python 纪元起点的方法如代码清单 7-25 所示。

```
>>> import time
>>> time.gmtime(0)
>>>
time.struct_time(tm_year=1970, tm_mon=1, tm_mday=1, tm_hour=0, tm_min=0, tm_sec=0, tm_wday=3, tm_yday=1, tm_isdst=0)
代码清单 7-25
Python 时间纪元
```

`gmtime()` 函数将一个以秒数表示的时间值（此处为零）转换为 Python 的 `struct_time` 对象，实际上是将一个时间戳值零 (0) 传递给 `gmtime()` 函数。返回的 `struct_time` 对象包含一系列时间和日期值，这些值可以通过索引值和属性名称进行访问。可以将 `struct_time` 对象视为 `time` 模块使用的一种数据结构，用于提供对时间相关组件的访问，类似于 SAS 时间值。

一旦创建了 `struct_time` 对象，它就会暴露索引和属性来返回时间相关的组件，类似于 SAS 函数用于从 SAS 时间常量中返回时间相关组件的方式。

表 7-2 显示了用于返回时间值组成成分的索引和属性名称。

表 7-2

Python struct_time 对象 ^(¹⁸)

| 索引 | 属性 | 值 |
| --- | --- | --- |
| 0 | tm_year | 例如，2018 |
| 1 | tm_mon | 1 代表一月，2 代表二月，以此类推。1–12 |
| 2 | tm_mday | 1 代表第一天，2 代表第二天，以此类推。1–31 |
| 3 | tm_hour | 0 代表午夜，1, 2, 以此类推。0–23 |
| 4 | tm_min | 0, 1, 2, …, 59 |
| 5 | tm_sec | 0, 1, 2, …, 59 |
| 6 | tm_wday | 0 代表星期一，1 代表星期二，…，6 代表星期日 |
| 7 | tm_yday | 1, 2,…, 366 |

请注意 `struct_time` 对象如何返回年、月和日值。Python 时间值的精度可以达到微秒，即百万分之一秒，而 SAS 时间值的精度为 1 秒。还要注意，`tm_mon`、`tm_mday` 和 `tm_day` 是基于 1 的索引，而不是传统的基于 0 的索引。

代码清单 7-26 演示了如何返回构成分配给 `t` 时间对象的时间值的组成成分。此示例调用了 `gmtime()` 函数，时间戳值为零，与代码清单 7-25 类似。

```
>>> import time
>>>
>>> nl = '\n'
>>> t  = time.gmtime(0)
>>>
>>> print(nl, 'Hour:        '  , t.tm_hour,
...       nl, 'Minute:      '  , t.tm_min,
...       nl, 'Second:      '  , t.tm_sec,
...       nl, 'Day of Month:'  , t.tm_mday,
...       nl, 'Day of Week: '  , t.tm_wday,
...       nl, 'Day of Year: '  , t.tm_yday,
...       nl, 'Year:        '  , t[0])
Hour:         0
Minute:       0
Second:       0
Day of Month: 1
Day of Week:  3
Day of Year:  1
Year:         1970
代码清单 7-26
Python struct_time 对象
```

除了年份之外，都使用属性名称从 `struct_time` 对象返回值。年份值使用索引值零 (0) 返回。

代码清单 7-27 是代码清单 7-26 中 Python 示例的对应版本。此示例说明了 SAS 时间偏移量，即从 1960 年 1 月 1 日午夜开始的秒数。它还演示了几个用于返回日期和时间组成成分的 datetime 函数。

```
4  data _null_;
5    t  = '00:00:00't;
6   hr  = hour(t);
7   mn  = minute(t);
8   sc  = second(t);
9   mo  = month(t);
10  dy  = day(t);
11  yr  = year(t);

13 put "'00:00:00't is: " t datetime32\. /
14     'Hour:         ' hr /
15     'Minute:       ' mn /
16     'Second:       ' sc /
17     'Day of Month: ' mo /
18     'Day of Week:  ' dy /
19     'Year:         ' yr;
20  run;
OUTPUT:
'00:00:00't is:               01JAN1960:00:00:00
Hour:         0
Minute:       0
Second:       0
Day of Month: 1
Day of Week:  1
Year:         1960
代码清单 7-27
SAS 时间示例
```

在此示例中，SAS 日期时间偏移量（1960 年 1 月 1 日午夜）被分配给变量 `t`。该变量被用作多个 SAS 日期和时间函数的参数，以返回此时间常量的组成成分。



### 时刻

在某些情况下，我们执行的分析需要考虑从独立于当前日期的起始时间开始的经过时间。为此，Python 和 SAS 提供了返回当前时刻的函数。这些函数会调用底层操作系统，从处理器时钟返回当前时刻。在本章后面，我们将探讨如何处理受时区因素影响的报告时间变化。

现在，我们先了解获取当前时间的基本方法，如代码清单 7-28 所示。回顾一下，在代码清单 7-25 中，我们使用 `gmtime()` 函数，通过提供从 Python 时间偏移量（此处为零）开始的秒数来创建一个 `struct_time` 对象。在本例中，我们调用不带参数的 `time.time()` 函数来返回本地时间。

在 Python 中，调用 `time.time()` 函数会以时间戳的形式返回当前时刻，即从 Python 时间偏移量开始的秒数。为了以人类可读的形式返回本地时间，我们需要将 `time.time()` 函数调用嵌入到 `localtime()` 函数调用中。请注意代码清单 7-28 中，`t_stamp` 对象如何被赋值为 `time.time()` 函数返回的值，并返回一个浮点数，即时间戳值。为了创建时间的 `struct_time` 对象，我们使用 `localtime()` 函数，并将 `time.time()` 函数作为参数传入。

```
>>> import time
>>>
>>> nl      = '\n'
>>> t_stamp = time.time()
>>>
>>> now     = time.localtime(time.time())
>>> dsp_now = time.asctime(now)
>>>
>>> print(nl, 't_stamp Object:'    , t_stamp,
...       nl, 't_stamp Data Type:' , type(t_stamp),
...       nl,
...       nl, 'now Object:'        , now,
...       nl,
...       nl, 'dsp_now Object:'    , dsp_now,
...       nl, 'dsp_now Data Type:' , type(dsp_now))
t_stamp Object: 1548867370.6703455
t_stamp Data Type: 
now Object: time.struct_time(tm_year=2019, tm_mon=1, tm_mday=30, tm_hour=11, tm_min=56, tm_sec=10, tm_wday=2, tm_yday=30, tm_isdst=0)
dsp_now Object: Wed Jan 30 11:56:10 2019
dsp_now Data Type: 
代码清单 7-28
Python 返回时刻
```

具体来说，语法

```
now = time.localtime(time.time())
```

通过调用 `localtime()` 函数，并将 `time.time()` 作为参数传入，创建了 `now` 对象，该参数将当前时间戳返回给 `localtime()` 函数。结果是将 `struct.time` 对象赋值给 `now` 对象。

语法

```
dsp_now = time.asctime(now)
```

将 `time.struct` 对象（由 `localtime()` 函数调用创建）转换为一个字符串，显示星期几、日期、时间和年份。`asctime()` 函数将 Python 的 `struct_time` 对象转换为字符串。

代码清单 7-29 是代码清单 7-28 的对应版本。它使用 SAS 的 `DATETIME` 函数返回当前日期和时间。

```
4  data _null_;

6     now = datetime();
7     dow = put(datepart(now), weekdate17.);
8     tm  = put(timepart(now), time9.);
9     yr  = year(datepart(now));
10    bl  = ' ';
11    all = cat(tranwrd(dow,',',' '), tm, bl, yr);

13 put 'all Variable: ' all;
14 run;
all Variable: Tue  Jan 15  2019 13:50:18 2019
代码清单 7-29
SAS 返回时刻
```

`now` 变量是一个时间常量，其值来自当前日期和时间。`PUT` 函数将此数值变量转换为字符变量，在本例中，使用 `DATEPART`、`TIMEPART` 和 `YEAR` 函数返回构成日期时间的各个组成部分。`TRANWRD` 函数去除星期名称后面的逗号 (,)。

### 时间格式化

时间值的格式化遵循本章前面讨论的日期值格式化模式，使用与日期和 datetime 对象相同的格式指令。此外，`strftime()` 方法将 `struct_time` 对象转换为表示时间组成部分的字符串。

相反，`strptime()` 方法通过使用相应的格式指令来控制其外观，从表示时间值的字符串创建一个时间对象。调用 `strptime()` 函数的结果是一个 datetime 对象，其输出由相应的格式指令控制。

通常情况下，时间和 datetime 值需要转换为字符串，或者我们拥有表示时间和 datetime 值的字符串，需要转换为时间或 datetime 对象和变量。接下来的四个示例将说明这些转换以及时间和 datetime 的格式化示例。



### 时间转换为字符串

我们从清单 7-30 开始，它调用 `strftime()` 函数来转换一个 Python 时间对象，具体来说是将 `struct_time` 对象的组件转换为字符串。

```
>>> import time
>>>
>>> nl  = '\n'
>>>
>>> now = time.localtime(time.time())
>>> n1  = time.asctime(now)
>>>
>>> n2  = time.strftime("%Y/%m/%d %H:%M"       , now)
>>> n3  = time.strftime("%I:%M:%S %p"          , now)
>>> n4  = time.strftime("%Y-%m-%d %H:%M:%S %Z" , now)
>>>
>>> print(nl, 'Object now:' , now,
...       nl,
...       nl, 'Object n1:'  , n1,
...       nl, 'Object n2:'  , n2,
...       nl, 'Object n3:'  , n3,
...       nl, 'Object n4:'  , n4)
Object now: time.struct_time(tm_year=2019, tm_mon=1, tm_mday=30, tm_hour=12, tm_min=21, tm_sec=8, tm_wday=2, tm_yday=30, tm_isdst=0)
Object n1: Wed Jan 30 12:21:08 2019
Object n2: 2019/01/30 12:21
Object n3: 12:21:08 PM
Object n4: 2019-01-30 12:21:08 Eastern Standard Time
清单 7-30
Python 时间对象转换为字符串
```

如前所述，我们通过调用 `time.time()` 获取当天本地时间，该函数返回一个时间戳，然后将其传递给 `localtime()` 函数，返回一个 `struct_time` 对象。这是通过以下语法实现的：

```
now = time.localtime(time.time())
```

`n1` 对象调用了 `asctime()` 函数，该函数返回一个默认格式的字符串，如下所示：

```
Tue Jan 15 15:48:28 2019
```

无需提供格式指令。

对象 `n2`、`n3` 和 `n4` 使用不同的格式指令显示相同的日期时间。格式指令作为单个参数提供，该参数由表 7-1 中列出的指令组成，在本例中，使用了不同的分隔符，例如连字符 (-)、斜杠 (/) 和冒号 (:)，以及任意字符。

相应的 SAS 程序如清单 7-31 所示。结果是创建了变量 `n1`、`n2`、`n3` 和 `n4`，它们的值是与清单 7-30 中的 Python 字符串对象 `n1`、`n2`、`n3` 和 `n4` 相匹配的字符串。

```
5 data _null_;

7    now = datetime();
8    dt  = put(datepart(now), weekdate17.);
9    tm  = put(timepart(now), time9.);
10   yr  = year(datepart(now));

12   bl  = ' ';
13   n1  = cat(tranwrd(dt,',',' '), tm, bl, yr);
14   n2  = cat(put(datepart(now), yymmdds10.), put(timepart(now), time6.));
15   n3  = put(timepart(now), timeampm11.);
16   n4  = cat(put(datepart(now), yymmddd10.), put(timepart(now), time6.), bl, tzonename());

18 put 'Variable n1: ' n1 /
19     'Variable n2: ' n2 /
20     'Variable n3: ' n3 /
21     'Variable n4: ' n4;
22 run;
OUTPUT:
Variable n1: Wed  Jan 30  2019 12:27:24 2019
Variable n2: 2019/01/30 12:27
Variable n3: 12:27:24 PM
Variable n4: 2019-01-30 12:27 EST
清单 7-31
SAS 时间常量转换为字符串
```

此示例调用 `DATETIME` 函数返回当前日期和时间，类似于 Python 的 `time()` 函数。Python 的 `time()` 函数返回 `struct_time` 对象，而 SAS 的 `TIME` 函数返回一个时间常量，例如 '`12:34:56`'`t`，表示从午夜开始的秒数。

为了复现清单 7-30 中的结果，此示例使用了不同的 SAS 函数，例如 `DATEPART` 和 `TIMEPART`，分别从当前日期和时间中提取组成元素。`TZONENAME` 函数是 9.4 版本引入的一个相对较新的函数，用于返回时区名称（假设已设置此选项）。默认情况下，此选项未设置，需要使用 `OPTIONS` 语句进行设置。我们将在本章后面提供处理时区的更多详细信息。

### 字符串转换为时间

当你有表示日期或时间值的字符串时，可以使用 `strptime()` 函数将它们转换为 Python 时间对象。此功能在清单 7-32 中进行了说明。严格来说，此示例将一个表示时间值的字符串转换为 `struct_time` 对象。

```
>>> import time
>>>
>>> nl  = '\n'
>>> t   = time.strptime("12:34:56 PM", "%I:%M:%S %p")
>>>
>>> hr  = t.tm_hour
>>> min = t.tm_min
>>> sec = t.tm_sec
>>>
>>> print(nl, 't Object:   '    , t,
...       nl, 't Data Type:'    , type(t),
...       nl,
...       nl, 'hr Object:   '   , hr,
...       nl, 'hr Data Type:'   , type(hr),
...       nl,
...       nl, 'min Object:   '  , min,
...       nl, 'min Data Type:'  , type(min),
...       nl,
...       nl, 'sec Object:   '  , sec,
...       nl, 'sec Data Type:'  , type(sec))
t Object:    time.struct_time(tm_year=1900, tm_mon=1, tm_mday=1, tm_hour=12, tm_min=34, tm_sec=56, tm_wday=0, tm_yday=1, tm_isdst=-1)
t Data Type: 
hr Object:    12
hr Data Type: 
min Object:    34
min Data Type: 
sec Object:    56
sec Data Type: 
清单 7-32
Python 字符串转换为时间对象
```

语法

```
t = time.strptime("12:34:56 PM", "%I:%M:%S %p")
```

将字符串 `"12:34:56 PM"` 转换为一个名为 `t` 的 `struct_time` 对象。附加到 `t` 对象上的属性 `tm_hour`、`tm_min` 和 `tm_sec` 分别返回表示小时、分钟和秒的整数值。

类似的 SAS 程序如清单 7-33 所示。

```
4 data _null_;

6    t_str = '12:34:56';
7    t     = input(t_str,time9.);

9    hr    = hour(t);
10   hr_t  = vtype(hr);

12   min   = minute(t);
13   min_t = vtype(min);

15   sec   = second(t);
16   sec_t = vtype(sec);

18 put 't Variable:    ' t timeampm11\. //
19     'hr Variable:   ' hr            /
20     'hr Data Type:  ' hr_t          //
21     'min Variable:  ' min           /
22     'min Data Type: ' min_t         //
23     'sec Variable:  ' sec           /
24     'sec Data Type: ' sec_t;
25 run;
t Variable:    12:34:56 PM
hr Variable:   12
hr Data Type:  N
min Variable:  34
min Data Type: N
sec Variable:  56
sec Data Type: N
清单 7-33
SAS 字符变量转换为时间常量
```

在此示例中，字符 `'12:34:56'` 被赋值给变量 `t_str`。`INPUT` 函数将此字符串映射为一个数值，并赋值给变量 `t`，从而创建一个 SAS 时间常量。`HOUR`、`MINUTE` 和 `SECOND` 函数分别从变量 `t` 返回表示小时、分钟和秒的数值。



## 日期时间对象

Python 的 `datetime` 模块提供了一系列函数和方法，用于创建、操作和格式化日期时间对象。这些方法和函数的行为与之前讨论的 `date` 和 `time` 模块中的类似。与 `date` 和 `time` 模块不同，这里我们讨论的是 `datetime` 对象，以便将日期和时间值作为一个单一对象进行处理。需要指出的是，本章“日期对象”一节中的 Python 示例导入了 `date` 模块，而“时间对象”一节中的示例则导入了 `time` 模块。因此，在本节中，我们自然要导入 `datetime` 模块。

与 Python 的 `date` 对象类似，`datetime` 对象假定当前公历在前后两个方向上都是扩展的；与 `time` 对象类似，`datetime` 对象假定每天恰好有 3600*24 秒。

同样，虽然 SAS 区分日期和时间常量，但 SAS 日期时间常量提供了一种一致的方法，将组合的日期和时间值作为一个单一常量进行处理。

Python 的 `datetime` 模块提供了 `datetime()` 构造方法，其中：

*   minyear <= year <= maxyear

*   1 <= month <= 12

*   1 <= day <= 给定月份和年份的天数

*   0 <= hour < 24

*   0 <= minute < 60

*   0 <= second < 60

*   0 <= microsecond < 1000000

*   tzinfo = None

我们从构造一个日期时间对象开始。`datetime()` 构造方法需要 year、month 和 day 参数，其余参数是可选的。

清单 7-34 演示了使用不同的构造方法创建日期时间对象，每种方法都返回一个日期时间对象。此示例演示了 `datetime.datetime()`、`datetime.datetime.now()` 和 `datetime.datetime.utcnow()` 构造方法。

```
>>> import datetime as dt
>>>
>>> nl       = '\n'
>>> dt_tuple = (2018, 10, 24, 1, 23, 45)
>>>
>>> dt_obj   = dt.datetime(* dt_tuple[0:5])
>>> dt_now1  = dt.datetime.utcnow()
>>> dt_now2  = dt.datetime.now()
>>>
>>> print(nl, 'dt_obj Object:    '  , dt_obj,
...       nl, 'dt_obj Data Type: '  , type(dt_obj),
...       nl,
...       nl, 'dt_now1 Object:   '  , dt_now1,
...       nl, 'dt_now1 Data Type:'  , type(dt_now1),
...       nl,
...       nl, 'dt_now2 Object:   '  , dt_now2,
...       nl, 'dt_now2 Data Type:'  , type(dt_now2))
dt_obj Object:     2018-10-24 01:23:00
dt_obj Data Type:  
dt_now1 Object:    2019-01-30 18:13:15.534488
dt_now1 Data Type: 
dt_now2 Object:    2019-01-30 13:13:15.534488
dt_now2 Data Type: 
清单 7-34
Python 日期时间构造方法
```

`datetime.datetime()` 构造方法接受一个值元组，这些值需符合前面描述的范围。`datetime.utc()` 构造方法返回基于 UTC 时区的当前日期，而 `datetime.now()` 返回当前日期和本地时间。由于调用 `datetime.now()` 方法意味着默认的 `tz=None` 参数，因此该构造方法等同于调用 `datetime.today()` 构造方法。这些方法中的每一个都返回一个日期时间对象。

同样，我们可以构造一个 SAS 日期时间常量序列。清单 7-35 是清单 7-34 的模拟。此示例的第一部分创建了用户定义的 `py_fmt.` 格式，以与默认 Python 日期时间对象相同的方式显示 SAS 日期时间常量。

`PROC FORMAT PICTURE` 格式化指令^(¹⁹) 主要遵循表 7-1 中显示的 Python 格式化指令。PICTURE 语句的参数

```
(datatype=datetime)
```

是必需的，表示 `PICTURE` 格式应用于日期时间变量。除了年份格式指令 `%Y` 之外，其余格式指令都包含一个零 (0) 作为指令的一部分，以便在日期时间值返回个位数时在左侧填充零。这与默认的 Python 格式指令行为相同。

```
4 proc format;
5    picture py_fmt (default=20)
6     low - high = '%Y-%0m-%0d %0I:%0M:%0s' (datatype=datetime);

NOTE: Format PY_FMT has been output.
8 run;

10 data _null_;

12    dt_str     = '24Oct2018:01:23:45';
13    dt_obj     = input(dt_str, datetime20.);
14    dt_obj_ty  = vtype(dt_obj);

16    dt_now1    = datetime();
17    dt_now1_ty = vtype(dt_now1);

19    dt_now2     = tzones2u(dt_now1);
20    dt_now2_ty  = vtype(dt_now2);;

22 put 'dt_obj Variable: '   dt_obj py_fmt.  /
23    'dt_obj Data Type: '  dt_obj_ty       //
24    'dt_now1 Variable: '  dt_now1 py_fmt. /
25    'dt_now1 Data Type: ' dt_now1_ty      //
26    'dt_now2 Variable: '  dt_now2 py_fmt. /
27    'dt_now2 Data Type: ' dt_now2_ty;
28 run;
OUTPUT:
dt_obj Variable:  2018-10-24 01:23:45
dt_obj Data Type: N
dt_now1 Variable:  2019-01-30 07:57:27
dt_now1 Data Type: N
dt_now2 Variable:  2019-01-31 12:57:27
dt_now2 Data Type: N
清单 7-35
构造 SAS 日期时间常量
```

`DATETIME` 函数类似于 Python 的 `datetime.datetime.now()` 函数，它从处理器时钟返回当前日期时间。为了显示基于 UTC 时区的当前日期时间，请调用 `TZONES2U` 函数将 SAS 日期时间转换为 UTC。我们将在本章后面的“时区对象”一节中进一步讨论时区。

### 组合时间和日期

有时，要分析的数据集包含由单独的日期和时间值组成的列，而分析需要一个单一的日期时间列。要组合日期和时间列，请使用 `combine()` 函数形成一个单一的日期时间对象。此功能在清单 7-36 中展示。

```
>>> from datetime import datetime, date, time
>>>
>>> nl      = '\n'
>>> fmt     = '%b %d, %Y at: %I:%M %p'
>>>
>>> d1      = date(2019, 5, 31)
>>> t1      = time(12,  34, 56)
>>> dt_comb = datetime.combine(d1,t1)
>>>
>>> print(nl, 'd1 Object:'        , d1,
...       nl, 't1 Object:'        , t1,
...       nl,
...       nl, 'dt_comb Object:'    , dt_comb.strftime(fmt),
...       nl, 'dt_comb Data Type:' , type(dt_comb))
d1 Object: 2019-05-31
t1 Object: 12:34:56
dt_comb Object: May 31, 2019 at: 12:34 PM
dt_comb Data Type: 
清单 7-36
Python 日期和时间的 combine() 方法
```

正如所料，`dt_comb` 对象返回的数据类型是 `datetime`。

在 SAS 中，使用 `DHMS` 函数来组合日期和时间变量。此逻辑在清单 7-37 中说明。

```
4 data _null_;
5    time     = '12:34:56't;
6    date     = '31May2019'd;
7    new_dt   = dhms(date,12,34,56);

9    new_dt_ty = vtype(new_dt);

11    put 'new_dt Variable:  ' new_dt py_fmt. /
12        'new_dt Data Type: ' new_dt_ty;
13 run;
new_dt Variable:   2019-05-31 12:34:56
new_dt Data Type: N
清单 7-37
组合 SAS 日期和时间常量
```

调用 `DHMS` 函数会返回一个表示 SAS 日期时间值的数值。`py_fmt.` 格式是在清单 7-35 中创建的。

现在，让我们将注意力转向从 `datetime` 对象中提取组成成分。Python 和 SAS 都提供了提取日期时间成分的方法，并将这些值作为整数和字符串返回。



### 返回日期时间组件

首先，我们调用 Python 的 `datetime` 属性，以整数形式返回日期和时间组件。参见代码清单 7-38。在此示例中，`date()` 和 `time()` 方法被附加到 `dt_obj` 对象上，分别返回 `date` 和 `time` 对象。Python 的 datetime 对象具有 `year`、`month`、`day`、`hour`、`minute` 和 `second` 属性，用于返回整数值。

```
>>> import datetime as dt
>>>
>>> nl = '\n'
>>> in_fmt = '%Y-%m-%d %I:%M%S'
>>>
>>> dt_obj = dt.datetime(2019, 1, 9, 19, 34, 56)
>>> date   = dt_obj.date()
>>> time   = dt_obj.time()
>>>
>>> print(nl, 'Date:    '  , date           ,
...       nl, 'Time:    '  , time           ,
...       nl, 'Year:    '  , dt_obj.year    ,
...       nl, 'Month:   '  , dt_obj.month   ,
...       nl, 'Day:     '  , dt_obj.day     ,
...       nl, 'Hour:    '  , dt_obj.hour    ,
...       nl, 'Minute:  '  , dt_obj.minute  ,
...       nl, 'Seconds: '  , dt_obj.second)
Date:     2019-01-09
Time:     19:34:56
Year:     2019
Month:    1
Day:      9
Hour:     19
Minute:   34
Seconds:  56
Listing 7-38
Python Attributes Returning Datetime Components
```

此示例中未显示 `microsecond` 和 `tzinfo` 属性，它们在此情况下返回 `None`。

代码清单 7-39 执行与代码清单 7-38 相同的操作。`DATEPART` 和 `TIMEPART` 函数分别以日期和时间常量的形式返回日期和时间。

```
4 data _null_;

6 dt_obj = '09Jan2019:19:34:56'dt;

8     date   = datepart(dt_obj);
9     time   = timepart(dt_obj);

11    year   = year(datepart(dt_obj));
12    month  = month(datepart(dt_obj));
13    day    =   day(datepart(dt_obj));

15    hour   = hour(dt_obj);
16    minute = minute(dt_obj);
17    second = second(dt_obj);

19 put 'Date:    ' date yymmdd10\.  /
20     'Time:    ' time time8\.     /
21     'Year:    ' year            /
22     'Month:   ' month           /
23     'Day:     ' day             /
24     'Hour:    ' hour            /
25     'Minute:  ' minute          /
26     'Seconds: ' second;
27 run;
OUTPUT:
Date:    2019-01-09
Time:    19:34:56
Year:    2019
Month:   1
Day:     9
Hour:    19
Minute:  34
Seconds: 56
Listing 7-39
SAS Functions Returning Datetime Components
```

此示例中的所有变量均为数值型。

### 字符串转日期时间

接下来的两个示例演示了如何将 Python 和 SAS 字符串转换为日期时间。将表示日期时间值的 Python 字符串转换为 `datetime` 对象，遵循我们之前看到的通过调用 `strptime()` 函数转换日期和时间字符串对象的相同模式。从代码清单 7-40 开始。`strptime()` 函数接受两个参数：第一个是表示日期时间值的输入字符串，第二个参数是与输入字符串匹配的格式指令。

```
>>> import datetime as dt
>>>
>>> nl = '\n'
>>>
>>> str = 'August 4th, 2001 1:23PM'
>>> dt_obj = dt.datetime.strptime(str, '%B %dth, %Y %I:%M%p')
>>>
>>> tm = dt_obj.time()
>>>
>>> print(nl, 'str Object:'       , str,
...       nl, 'str Data Type:'    , type(str),
...       nl,
...       nl, 'tm_obj Object:'    , dt_obj,
...       nl, 'tm_obj Data Type:' , type(dt_obj),
...       nl,
...       nl, 'tm Object:'        , tm,
...       nl, 'tm Data Type:'     , type(tm))
str Object: August 4th, 2001 1:23PM
str Data Type: 
tm_obj Object: 2001-08-04 13:23:00
tm_obj Data Type: 
tm Object: 13:23:00
tm Data Type: 
Listing 7-40
Python Strings to Datetime Objects
```

将 SAS 字符变量转换为日期时间常量，类似于本章前面将字符变量转换为日期和时间常量的示例。考虑说明此转换的代码清单 7-41。在这种情况下，如果 SAS 变量值 `'August 4, 2001 1:23PM'` 在日期和时间值之间有分隔符，我们可以使用 `ANYDTDTM.` 输入格式。

另一种方法是创建一个用户自定义格式来匹配该值的形式。此过程的步骤如下：

1.  使用 `PROC FORMAT` 创建用户自定义输入格式。
2.  为 `PROC FORMAT` 生成 `CNTLIN=` SAS 数据集，并将此数据集中的 `TYPE` 变量指定为 `I`，以指示构建一个 `INFORMAT`。
3.  调用 `PROC FORMAT`，通过加载 `CNTLIN=` 输入数据集来构建用户自定义输入格式。
4.  调用 `INPUT` 函数，并配合用户自定义输入格式，从表示日期时间值的字符变量值创建日期时间变量。

```
4 proc format;
5    picture py_infmt (default=20)
6    low - high = '%B %d, %Y %I:%0M%p' (datatype=datetime);
NOTE: Format PY_INFMT has been output.
7 run;
8 data py_infmt;
9    retain fmtname "py_infmt"
10          type "I";
11    do label = '04Aug2001:00:00'dt to
12               '05Aug2001:00:00'dt by 60;
13      start  = put(label, py_infmt32.);
14      start  = trim(left (start));
15     output;
16 end;
17 run;
NOTE: The dataset WORK.PY_INFMT has 1441 observations and 4 variables.
18 proc format cntlin = py_infmt;
NOTE: Informat PY_INFMT has been output.
19 run;
NOTE: There were 1441 observations read from the dataset WORK.PY_INFMT.
20 data _null_;
21    str        = 'August 4, 2001 1:23PM';
22    dt_obj     = input(str, py_infmt32.);
23    dt_obj_ty  = vtype(dt_obj);
24    tm         = timepart(dt_obj);
25    tm_ty      = vtype(tm);
26    yr         = year(datepart(dt_obj));
27    yr_ty      = vtype(yr);

29   put  'dt_obj Variable: '   dt_obj py_infmt32\. /
30        'dt_obj Data Type: '  dt_obj_ty          //
31        'yr Variable: '       yr                 /
32        'yr Data Type: '      yr_ty              //
33        'tm Variable: '       tm time8\.          /
34        'tm Data Type: '      tm_ty;
35   run;
OUTPUT:
dt_obj Variable: August 4, 2001 1:23PM
dt_obj Data Type: N
yr Variable: 2001
yr Data Type: N
tm Variable: 13:23:00
tm Data Type: N
Listing 7-41
Converting SAS Character Variable to Datetime Variable
```

`PICTURE` 语句上的格式指令 `'%B %d, %Y %I:%0M%p'` 与输入字符变量值 `'August 4, 2001 1:23PM'` 匹配。创建 `py_infmt` 数据集的 SAS 数据步骤包含了定义 `PROC FORMAT` 所需的 `CNTLIN=` 数据集的最小变量集，包括 `type`、`label` 和 `start` 变量。为了被识别为 `cntlin=` 数据集，这些变量名是必需的。SAS 日期时间值的粒度为 1 秒，由于用户自定义输入格式处理的是分钟间隔，因此生成日期时间标签的 `DO` 循环除以 60。

在 `_null_` 数据步骤中，语法

```
dt_obj = input(str, py_infmt32.);
```

通过调用 `INPUT` 函数并使用用户自定义的 `py_infmt32.` 输入格式，将 SAS 日期时间常量赋值给 `dt_obj` 变量。



### 日期时间对象转字符串

现在我们来演示反向转换：将`datetime`对象转换为字符串。与`time`和`date`对象的示例类似，将`datetime`对象转换为字符串需要调用`strptime()`函数。清单 7-42 演示了如何使用 Python 格式化字符串字面量（简称 f-string）。f-string 包含由花括号{ }指定的替换字段，并由运行时计算的表达式组成。

```
>>> import datetime as dt
>>>
>>> nl     = '\n'
>>> fmt    = '%Y-%m-%d %I:%M%S'
>>>
>>> dt_obj = dt.datetime(2019, 7, 15, 2, 34, 56)
>>> dt_str = dt_obj.strftime(fmt)
>>>
>>> wkdy_str    = f"{dt_obj:%A}"
>>> mname_str   = f"{dt_obj:%B}"
>>> day_str     = f"{dt_obj:%d}"
>>> yr_str      = f"{dt_obj:%Y}"
>>> hr_str      = f"{dt_obj:%I}"
>>> mn_str      = f"{dt_obj:%M}"
>>> sec_str     = f"{dt_obj:%S}"
>>>
>>> print(nl                     ,
...       'Weekday: ' ,wkdy_str  ,
...       nl                     ,
...       'Month:   ' , mname_str,
...       nl                     ,
...       'Day:     ' , day_str  ,
...       nl                     ,
...       'Year:    ' , yr_str   ,
...       nl                     ,
...       'Hours:   ' , hr_str   ,
...       nl                     ,
...       'Minutes: ' , mn_str   ,
...       nl,
...       'Seconds: ' , sec_str)
Weekday:  Monday
Month:    July
Day:      15
Year:     2019
Hours:    02
Minutes:  34
Seconds:  56
Listing 7-42
Python 日期时间对象转字符串
```

格式说明符附加在冒号（`:`）之后，虽然格式说明符可以是多种有效的格式说明符，但由于我们处理的是日期时间，因此我们在表 7-1 中进行了演示。

在 SAS 中，提取日期时间组件使用与清单 7-43 中相同的函数，并结合`PUT`函数将返回的数值转换为字符变量。

```
4 data _null_;

6 dt_obj      = '15Jul2019:02:34:56'dt;

8  wkdy_str   = put(datepart(dt_obj), downame9.);
9  mnname_str = put(datepart(dt_obj), monname.);

11  day_str   = put(day(datepart(dt_obj)), 8.);
12  yr_str    = put(year(datepart(dt_obj)), 8.);

14  hr_str    = cat('0',left(put(hour(dt_obj), 8.)));
15  mn_str    = put(minute(dt_obj), 8.);
16  sec_str   = put(second(dt_obj), 8.);

18  put 'Weekday: ' wkdy_str   /
19      'Month:   ' mnname_str /
20      'Day:     ' day_str    /
21      'Year:    ' yr_str     /
22      'Hours:   ' hr_str     /
23      'Minutes: ' mn_str     /
24      'Seconds: ' sec_str    /;
25  run;
OUTPUT:
Weekday: Monday
Month:   July
Day:     15
Year:    2019
Hours:   02
Minutes: 34
Seconds: 56
Listing 7-43
SAS 日期时间转字符变量
```

为了使输出与清单 7-42 中的 Python 示例一致，调用了`CAT`函数，在`hr_str`变量的值左侧用零（0）进行填充。

## Timedelta 对象

顾名思义，Python 的`Timedelta`对象表示两个`date`或`time`对象之间的持续时间，精度为 1 微秒。在 SAS 中，与之大致对应的是`INTCK`和`INTNX`函数。SAS 的`INTCK`返回两个日期、时间或日期时间之间间隔的日期时间区间数。`INTNX`函数将日期、时间或日期时间值按给定间隔递增或递减，并返回一个日期、时间或日期时间值。

`Timedelta`对象的签名如下：

```
datetime.timedelta(days=0, seconds=0, microseconds=0, milliseconds=0, minutes=0, hours=0, weeks=0)
```

其中所有参数都是可选的，参数值可以是整数或浮点数，正负均可。`Timedelta`对象支持使用 date 和 datetime 对象进行某些加法和减法运算。

让我们从清单 7-44 开始看一些示例。它首先将`now`对象赋值为当前的本地`datetime`。然后调用`timedelta()`方法，通过减去一个`Timedelta`间隔，将`now`对象持有的日期时间值向后移动。类似地，通过向`now`对象添加一个`Timedelta`间隔，可以将日期时间值向前移动。

```
>>> import datetime as dt
>>>
>>> nl        = '\n'
>>> fmt       = '%b %d %Y %I:%M %p'
>>> now       = dt.datetime.now()
>>>
>>> dy_ago1   = now - dt.timedelta(days = 1)
>>> dy_ago2   = now - dt.timedelta(days = 1001)
>>>
>>> wk_ago    = now - dt.timedelta(weeks = 1)
>>> yr_fm_now = now + dt.timedelta(weeks = 52)
>>>
>>> new_td    = dt.timedelta(days = 730, weeks = 52, minutes = 60)
>>>
>>> print (nl, 'Today is:        ' , now.strftime(fmt),
...        nl, 'Day ago:         ' , dy_ago1.strftime(fmt),
...        nl, '1001 Days ago:   ' , dy_ago2.strftime(fmt),
...        nl, '1 Week ago:      ' , wk_ago.strftime(fmt),
...        nl, 'In 1 Year:       ' , yr_fm_now.strftime(fmt),
...        nl, 'In 3 Yrs, 1 Hour:' , new_td)
Today is:         Feb 04 2019 03:51 PM
Day ago:          Feb 03 2019 03:51 PM
1001 Days ago:    May 09 2016 03:51 PM
1 Week ago:       Jan 28 2019 03:51 PM
In 1 Year:        Feb 03 2020 03:51 PM
In 3 Yrs, 1 Hour: 1094 days, 1:00:00
Listing 7-44
基本 Timedelta 算术运算
```

对象`dy_ago1`、`dy_ago2`、`wk_ago`和`yr_fm_now`是通过不同的`Timedelta`参数在时间上移动后的`datetime`对象。`new_td`则只是一个`Timedelta`对象。

日期时间算术运算中一个常见的挑战是查找某个月份的第一天和最后一天。这里，可以使用`Timedelta`对象通过以下方法找到这些日期：

1.  获取目标日期。
2.  将日期的序数值替换为 1，从而找到该月的第一天。
3.  找到下个月的第一天，然后减去一天，从而找到当前月份的最后一天。

该方法在清单 7-45 中进行了演示。

```
>>> import datetime as dt
>>>
>>> nl    = '\n'
>>> fmt   = '%A, %b %d %Y'
>>>
>>> date  = dt.date(2016, 2, 2)
>>> fd_mn = date.replace(day=1)
>>>
>>> nxt_mn = date.replace(day=28) + dt.timedelta(days=4)
>>> ld_mn  = nxt_mn - dt.timedelta(nxt_mn.day)
>>>
>>> print(nl, 'date Object:'       , date,
...       nl, 'nxt_mn date:'       , nxt_mn,
...       nl, 'Decrement value:'   , nxt_mn.day,
...       nl,
...       nl, '1st Day of Month:'  , fd_mn.strftime(fmt),
...       nl, 'Lst Day of Month:'  , ld_mn.strftime(fmt))
date Object: 2016-02-02
nxt_mn date: 2016-03-03
Decrement value: 3
1st Day of Month: Monday, Feb 01 2016
Lst Day of Month: Monday, Feb 29 2016
Listing 7-45
Python 月份的第一天和最后一天
```



`fd_mn` 对象被定义为当月的第一天，其实现方式是通过 `replace()` 函数将当前日期的天数序号替换为数值 1。查找当月的最后一天包含两个步骤：首先，找到输入日期下个月的第一天；其次，从这个日期减去一天。对于步骤 1，我们使用每月的 28 号作为逻辑上的最后一天来查找“下一个”月，以便处理二月的情况。语法如下：

```
nxt_mn = date.replace(day=28) + datetime.timedelta(days=4)
```

该语法将实际的天数序号替换为 28，并增加一个 4 天的 Timedelta，确保 `nxt_mn` 日期时间对象始终包含“下一个”月的日期值。在步骤 2 中，我们使用 `nxt_nm.day()` 属性从“下一个”月返回天数序号。这个返回的序号就是我们使用以下语法从 `nxt_nm` 日期时间对象中减去的天数：

```
ld_mn = nxt_mn - datetime.timedelta(nxt_mn.day)
```

从而创建包含“当前”月最后一天的 `ld_mn` 日期时间对象。

SAS 的 `INTNX` 函数类似于 Python 的 `timedelta()` 函数，能够使用日期时间常量，并通过按日期或日期时间间隔递增或递减来移动数值。此功能在代码清单 7-46 中进行了说明。使用 `DO/END` 循环，以 31 为 `BY` 值生成日期常量。它简单地生成了 12 个日期常量，每个值都落在一年中的不同月份。

```
4 data _null_;

6 put 'First Day of the Month   Last Day of the Month' /
7     '==============================================' /;
8 do date_idx = '01Jan2019'd to '31Dec2019'd by 31;
9    f_day_mo = intnx("month", date_idx, 0, 'Beginning');
10   l_day_mo = intnx("month", date_idx, 0, 'End');
11    put f_day_mo weekdate22\.  l_day_mo weekdate22.;
12 end;

14 run;
First Day of the Month   Last Day of the Month
==============================================
Tue, Jan 1, 2019     Thu, Jan 31, 2019
Fri, Feb 1, 2019     Thu, Feb 28, 2019
Fri, Mar 1, 2019     Sun, Mar 31, 2019
Mon, Apr 1, 2019     Tue, Apr 30, 2019
Wed, May 1, 2019     Fri, May 31, 2019
Sat, Jun 1, 2019     Sun, Jun 30, 2019
Mon, Jul 1, 2019     Wed, Jul 31, 2019
Thu, Aug 1, 2019     Sat, Aug 31, 2019
Sun, Sep 1, 2019     Mon, Sep 30, 2019
Tue, Oct 1, 2019     Thu, Oct 31, 2019
Fri, Nov 1, 2019     Sat, Nov 30, 2019
Sun, Dec 1, 2019     Tue, Dec 31, 2019
代码清单 7-46
SAS 中每月的第一天和最后一天
```

语句

```
f_day_mo = intnx("month", date_idx, 0, 'Beginning');
```

通过调用带有四个参数的 `INTNX` 函数，返回当月的第一天，并将此日期常量赋值给 `f_day_mo` 变量，其中：

*   `"month"` 是一个关键字，用于指示在开始日期和结束日期之间移动的间隔。
*   `date_idx` 指示要移动的开始日期或日期时间常量。
*   `0` 用于指示将开始日期或日期时间常量移动多少个间隔。在这种情况下，我们并不移动 `date_idx` 日期常量，而是查找该间隔的 `'Beginning'`（开始），即该月的开始。
*   `'Beginning'` 是一个可选参数，用于控制日期或日期时间常量在间隔内的位置，在此例中，是月份的开始或第一天。

类似地，在调用 `INTNX` 函数时，`l_day_mo` 变量的行为与 `f_day_mo` 变量相同，唯一的区别是最后一个参数为 `'End'`，用于查找该月的最后一天。

当然，我们可以轻松地将查找每月第一天和最后一天的逻辑扩展到查找每月第一个和最后一个工作日。这在代码清单 7-47 和代码清单 7-49 中进行了说明。这四个函数在被调用时，每个都接受两个位置参数：年份和月份。

我们从 Python 函数开始。由于我们已经有了查找每月第一天和最后一天的 Python 程序，因此可以轻松地将它们转换为名为 `first_day_of_month` 和 `last_day_of_month` 的函数。请参见代码清单 7-47。

接下来，我们创建函数 `first_biz_day_of_month`（返回当月的第一个工作日）和 `last_biz_day_of_month`（返回当月的最后一个工作日）。所有四个函数都使用一个名为 `any_date` 的 `datetime` 对象，其作用域局限于每个函数定义内部。它在函数内部的作用有两个。首先，当这些函数被调用时，它接收年份和月份输入参数，将“锚点”日期设置为输入月份和年份的第一天；其次，它通过 `datetime` 算术运算来操作这个“锚点”日期，以返回适当的日期。

```
import datetime as dt
def first_day_of_month(year, month):
any_date = dt.date(year, month, 1)
return any_date
def last_day_of_month(year, month):
any_date = dt.date(year, month, 1)
nxt_mn = any_date.replace(day = 28) + dt.timedelta(days=4)
return nxt_mn - dt.timedelta(days = nxt_mn.day)
def first_biz_day_of_month(year, month):
any_date=dt.date(year, month, 1)
#如果是星期六，则增加 2 天
if any_date.weekday() == 5:
return any_date + dt.timedelta(days = 2)
#如果是星期日，则增加 1 天
elif any_date.weekday() == 6:
return any_date + dt.timedelta(days = 1)
else:
return any_date
def last_biz_day_of_month(year, month):
any_date = dt.date(year, month, 1)
#如果是星期六，则减少 3 天
if any_date.weekday() == 5:
nxt_mn = any_date.replace(day = 28) + dt.timedelta(days = 4)
return nxt_mn - dt.timedelta(days = nxt_mn.day) \
- abs((dt.timedelta(days = 1)))
#如果是星期日，则减少 3 天
elif any_date.weekday() == 6:
return nxt_mn - dt.timedelta(days = nxt_mn.day) \
- abs((dt.timedelta(days = 2)))
else:
nxt_mn = any_date.replace(day = 28) + dt.timedelta(days = 4)
return nxt_mn - dt.timedelta(days = nxt_mn.day)
代码清单 7-47
用于查找每月第一天、最后一天、第一个工作日和最后一个工作日的 Python 函数
```

对于 `first_biz_day_of_month` 和 `last_biz_day_of_month` 函数，`weekday()` 函数测试返回的星期序号是 5（代表星期六）还是 6（代表星期日）。

当 `weekday()` 函数返回 5 时，本地的 `any_date` 日期时间对象通过增加 2 天的 `Timedelta` 向前移动到下一个星期一。同样的逻辑适用于星期日，即当 `weekday()` 函数返回序号 6 时，`any_date` 对象通过增加 1 天的 `Timedelta` 移动到下一个星期一。

对于 `last_biz_day_of_month()` 函数，我们可以使用代码清单 7-45 中描述的两步过程来查找最后一天。

`last_biz_day_of_month()` 函数需要能够检测本地的 `any_date` 日期时间对象是否落在星期六或星期日，并相应地减少天数。查找当月的最后一个工作日涉及处理三种情况：默认情况、星期六情况和星期日情况。

1.  默认情况
    1.  使用 `replace()` 函数，将本地的 `nxt_mn` 日期时间对象创建为逻辑上的当月最后一天（即 28 号），以处理二月的情况。
    2.  向本地的 `nxt_mn` 日期时间对象增加一个 4 天的 Timedelta，确保此日期值的月份是“锚点”日期月份的下一个月。通过将此天数序号替换为 28 并增加 4 天，您现在得到了下个月的第一天。减去 1 天则返回“锚点”月份的最后一天。

2.  星期六情况使用与默认情况相同的逻辑，并包括：
    1.  使用 `weekday()` 函数测试返回的序号是否为 5。如果为 `True`，则将本地的 `nxt_mn` 日期时间对象减少 1 天，回到前一个星期五。



3.  星期日条件使用与默认条件相同的逻辑，并包含：
    1.  使用 `weekday()` 函数来测试返回的序数值是否为 6。如果为 `True`，则将本地 `nxt_mn` 日期时间对象减去 2 天，调整到前一个星期五。

定义了这四个函数后，可以像清单 7-48 所示那样调用它们。此示例仅在当前 Python 执行环境中已执行清单 7-47 中定义这些函数的代码时才有效。

```
>>> nl    = '\n'
>>> fmt   = '%A, %b %d %Y'
>>> year  = 2020
>>> month = 2
>>>
>>> print(nl, '1st Day    :' , first_day_of_month(year, month).strftime(fmt),
...       nl, '1st Biz Day:' , first_biz_day_of_month(year, month).strftime(fmt),
...       nl,
...       nl, 'Lst Day    :' , last_day_of_month(year, month).strftime(fmt),
...       nl, 'Lst Biz Day:' , last_biz_day_of_month(year, month).strftime(fmt))
1st Day    : Saturday, Feb 01 2020
1st Biz Day: Monday, Feb 03 2020
Lst Day    : Saturday, Feb 29 2020
Lst Biz Day: Friday, Feb 28 2020
清单 7-48
调用函数获取月份首日、月末日、首个工作日和最后一个工作日
```

这四个函数均使用年份和月份参数进行调用，本例中为 2020 年 2 月。这些函数展示了基本概念，但既没有针对格式错误输入的错误处理逻辑，也没有考虑工作日落在节假日（例如元旦）的情况。

清单 7-49 扩展了清单 7-46 的逻辑。在此例中，我们使用 `WEEKDAY` 函数返回星期几的序数值。回想一下，`WEEKDAY` 函数返回 1 代表星期日，2 代表星期一，以此类推。

```
4 data _null_;
5 put 'First Biz Day of Month   Last Biz Day of Month' /
6      '==============================================' /;
7 do date_idx  = '01Jan2019'd to '31Dec2019'd by 31;
8    bf_day_mo = intnx("month", date_idx, 0, 'Beginning');
9    bl_day_mo = intnx("month", date_idx, 0, 'End');

11    beg_day  = weekday(bf_day_mo);
12    end_day  = weekday(bl_day_mo);

14    /* 如果是星期日，则增加 1 天 */
15    if beg_day = 1 then bf_day_mo + 1;
16       /* 如果是星期六，则增加 2 天 */
17       else if beg_day = 7 then bf_day_mo + 2;

19    /* 如果是星期日，则减少 2 天 */
20    if end_day = 1 then bl_day_mo + (-2);
21      /* 如果是星期六，则减少 1 天 */
22       else if end_day = 7 then bl_day_mo + (-1);

24    put bf_day_mo weekdate22\.  bl_day_mo weekdate22\. ;
25 end;
26 run;
输出：
First Biz Day of Month   Last Biz Day of Month
==============================================
Tue, Jan 1, 2019     Thu, Jan 31, 2019
Fri, Feb 1, 2019     Thu, Feb 28, 2019
Fri, Mar 1, 2019     Fri, Mar 29, 2019
Mon, Apr 1, 2019     Tue, Apr 30, 2019
Wed, May 1, 2019     Fri, May 31, 2019
Mon, Jun 3, 2019     Fri, Jun 28, 2019
Mon, Jul 1, 2019     Wed, Jul 31, 2019
Thu, Aug 1, 2019     Fri, Aug 30, 2019
Mon, Sep 2, 2019     Mon, Sep 30, 2019
Tue, Oct 1, 2019     Thu, Oct 31, 2019
Fri, Nov 1, 2019     Fri, Nov 29, 2019
Mon, Dec 2, 2019     Tue, Dec 31, 2019
清单 7-49
SAS 月份首个和最后一个工作日
```

`beg_day` 变量返回代表当月第一天是星期几的序数值，`end_day` 变量返回代表当月最后一天是星期几的序数值。

`IF-THEN/ELSE` 块使用 `beg_day` 和 `end_day` 变量来判断日期是否落在星期六。如果是月初的星期六，我们增加 2 天，将其调整到下一个星期一。如果是月末的星期六，我们减少 1 天，将其调整到前一个星期五。

类似地，我们需要逻辑来检测日期是否落在星期日。如果是月初的星期日，我们增加 1 天，将其调整到下一个星期一。如果是月末的星期日，我们减少 2 天，将其调整到前一个星期五。

## 时区对象

事实证明，我们可以用整整一章甚至一整本书来讨论与时区和时间、日期时间对象相关的内容。考虑一下处理任何日期时间对象时面临的挑战：2018 年 11 月 4 日，美国时钟回拨至标准时间。在美国东部时区，发生了以下事件：

*   01:00 EDT 出现。

*   一小时后，本应是 02:00 EDT 的时刻，时钟被回拨至 01:00 EST。

结果，当天 01:00 到 02:00 之间的每一瞬间都出现了两次。在这种情况下，如果你使用标准 datetime 库在美国东部时区创建了一个时间对象，你将无法区分这次转换之前和之后的时间。

而这仅仅是具有日期时间值的数据分析任务所面临的永恒挑战的开端。通常，时区偏移量以整小时为单位偏离 UTC，这通常是正确的，但印度标准时间（比 UTC 快 5 小时 30 分钟）等例外情况除外。相比之下，美国纽约比 UTC 慢 5 小时，但这只持续到 2019 年 3 月 10 日，届时 EST 将转换为 DST。

随着我们周围的世界变得更加仪器化，数十亿设备发出带有时间戳的数据需要分析，以“感知”时区的方式处理日期时间的需求变得更加迫切。



### 朴素与感知日期时间对象

Python 的 datetime 标准库包含两种类型的 `date` 和 `datetime` 对象：“朴素”和“感知”。到目前为止，我们示例中使用的 Python `date` 和 `datetime` 示例都是“朴素”的，这意味着需要由程序逻辑来确定日期和日期时间值所代表的上下文。这与计算出的线性距离值可以用英里、米或公里来表示的方式非常相似。使用“朴素”`datetime` 类型的好处是操作简单且易于理解。缺点是它们没有足够的信息来处理民用时间调整或其他时间偏移，例如前面描述的那些。

在本节中，我们将介绍 Python 的 `timezone` 对象，作为表示与 UTC 有偏移的时间和日期时间对象的一种手段。我们还将介绍 `pytz` 模块，以提供一致的跨时区时间和日期时间处理。`pytz` 模块通过公开由互联网名称与数字地址分配机构（ICANN）管理的 tz 数据库^(²⁰)的接口，增强了处理“感知”时间和 `datetime` 对象的能力。tz 数据库是一个包含世界各地民用时间调整规则的集合。

作为一般实践，日期时间函数和算术运算应使用 UTC 时区执行，然后转换为本地时区以生成人类可读的输出。UTC 没有夏令时，这使其成为执行日期时间算术运算的有用时区，更不用说几乎所有科学日期时间测量都使用 UTC 而不是本地时区。

如果 `datetime` 对象的 `.tzinfo` 属性返回 `None`，则该对象是“朴素”的。以下示例说明了“朴素”和“感知”`datetime` 对象之间的区别。

首先考虑清单 7-50。即使是简单的通过函数调用请求时间也需要考虑。作为最佳实践，需要当前时间的应用程序应请求当前的 UTC 时间。在当今虚拟化和基于云的服务器环境中，请求本地时间有时取决于服务器的物理位置，而服务器本身通常位于世界各地的不同位置。调用 datetime 的 `utcnow()` 函数来返回当前日期时间可以消除这种不确定性。

```
>>> import datetime as dt
>>>
>>> nl            = '\n'
>>> fmt           = "%Y-%m-%d %H:%M:%S (%Z)"
>>>
>>> dt_local      = dt.datetime.now()
>>> dt_naive      = dt.datetime.utcnow()
>>> dt_aware      = dt.datetime.now(dt.timezone.utc)
>>>
>>> print(nl, 'naive dt_local:     ' , dt_local.strftime(fmt),
...       nl, 'tzinfo for dt_local:' , dt_local.tzinfo,
...       nl,
...       nl, 'naive  dt_naive:    ' , dt_naive.strftime(fmt),
...       nl, 'tzinfo for dt_naive:' , dt_naive.tzinfo,
...       nl,
...       nl, 'aware  dt_aware:    ' , dt_aware.strftime(fmt),
...       nl, 'tzinfo for dt_aware:' , dt_aware.tzinfo)
naive dt_local:      2019-02-02 18:02:29 ()
tzinfo for dt_local: None
naive  dt_naive:     2019-02-02 23:02:30 ()
tzinfo for dt_naive: None
aware  dt_aware:     2019-02-02 23:02:30 (UTC)
tzinfo for dt_aware: UTC
清单 7-50
Python 朴素与感知日期时间对象
```

在此示例中，我们使用 Python 标准库，三次请求当前时间，并将返回值分配给 `datetime` 对象。第一次请求调用 `datetime.now()` 方法，将当前本地时间返回给“朴素”的 `datetime` 对象 `dt_local`。在这种情况下，当前本地时间来自美国东部时区，尽管时区是推断出来的，因为我们在调用时没有提供时区。从 `dt_local` 对象返回的 `tzinfo` 属性值通过返回 `None` 确认这是一个“朴素”的日期时间。

第二次请求使用 `datetime.utcnow()` 方法调用，从 UTC 时区返回当前时间并将其分配给 `dt_naive` 对象。有趣的是，当我们从 UTC 时区请求当前时间时，返回的是一个“朴素”的 `datetime` 对象。并且由于 `dt_local` 和 `dt_naive` 对象都是“朴素”的日期时间，这就解释了为什么在打印时使用 `(%Z)` 格式指令请求时区值会返回空值。

第三次请求说明了如何返回当前 UTC 时区，并通过调用 `datetime.now(dt.timezone.utc)` 方法将值分配给“感知”的 `dt_aware` 日期时间对象。在这种情况下，`.tzinfo` 属性返回 `UTC`，表明这个 `datetime` 对象是“感知”的。

使用标准库，我们可以将“朴素”的 `datetime` 对象转换为“感知”的日期时间对象，但只能通过使用 `timezone.utc` 参数调用 `replace()` 方法转换为 UTC 时区。将“朴素”转换为“感知”的 `datetime` 对象的过程在清单 7-51 中进行了说明。

此示例首先通过调用 `strptime()` 方法将 `dt_str` 对象转换为 `dt_naive` 日期时间对象。接下来，我们调用 `replace()` 方法，实际上是将 `dt_obj_naive` 对象的 `tzinfo` 属性的 `None` 值替换为 UTC，并保留 `datetime` 对象的其余值，然后将结果分配给 `dt_obj_aware` 对象。

```
>>> from datetime import datetime, timezone
>>>
>>> nl       = '\n'
>>> fmt      = "%Y-%m-%d %H:%M:%S (%Z)"
>>> infmt    = "%Y-%m-%d %H:%M:%S"
>>>
>>> dt_str   = '2019-01-24 12:34:56'
>>> dt_naive = datetime.strptime(dt_str, infmt )
>>> dt_aware = dt_naive.replace(tzinfo=timezone.utc)
>>>
>>> print(nl, 'dt_naive:           '  , dt_naive.strftime(fmt),
...       nl, 'tzinfo for dt_naive:'  , dt_naive.tzinfo,
...       nl,
...       nl, 'dt_aware:           '  , dt_aware.strftime(fmt),
...       nl, 'tzinfo for dt_aware:'  , dt_aware.tzinfo)
dt_naive:            2019-01-24 12:34:56 ()
tzinfo for dt_naive: None
dt_aware:            2019-01-24 12:34:56 (UTC)
tzinfo for dt_aware: UTC
清单 7-51
将朴素转换为感知日期时间对象
```

因此，`dt_aware` 对象的 `tzinfo` 属性返回 `UTC`。



### pytz 库

显然，在某些情况下，我们需要将“朴素”对象转换为具有 UTC 以外时区属性的“感知”对象。为此，我们需要使用一个第三方库，例如广泛使用的 pytz 库。^((21)) 在代码清单 7-52 中，我们将没有时区属性的日期时间字符串 `2019-01-24 12:34:56` 转换为美国东部时区的“感知”日期时间对象。pytz 库提供了 `timezone()` 函数，该函数是一个方法，用于通过提供的时区标识修改日期时间对象的 `tzinfo` 属性。

```
>>> from datetime import datetime
>>> from pytz import timezone
>>>
>>> nl       = '\n'
>>> in_fmt   = "%Y-%m-%d %H:%M:%S"
>>> fmt      = '%b %d %Y %H:%M:%S (%Z) %z'
>>>
>>> dt_str   = '2019-01-24 12:34:56'
>>> dt_naive = datetime.strptime(dt_str, in_fmt)
>>> dt_est   = timezone('US/Eastern').localize(dt_naive)
>>>
>>> print(nl, 'dt_naive:          ' , dt_naive.strftime(fmt),
...       nl, 'tzino for dt_naive:' , dt_naive.tzinfo,
...       nl,
...       nl, 'datetime dt_est:   ' , dt_est.strftime(fmt),
...       nl, 'tzinfo for dt_est: ' , dt_est.tzinfo)
dt_naive:           Jan 24 2019 12:34:56 ()
tzino for dt_naive: None
datetime dt_est:    Jan 24 2019 12:34:56 (EST) -0500
tzinfo for dt_est:  US/Eastern
代码清单 7-52
使用 timezone.localize 的 Python 感知日期时间对象
```

在这个例子中，我们从日期时间字符串创建了“感知”的 `datetime` 对象。语法

```
dt_est = timezone('US/Eastern').localize(dt_naive)
```

通过调用 pytz 的 `timezone()` 函数创建了 `dt_est` 这个“感知”的 `datetime` 对象，该函数的作用是将此对象的 `tzinfo` 属性设置为“US/Eastern”。`localize()` 方法被链接到此调用，以将“朴素”的 `dt_naive` 日期时间对象转换为“感知”对象。`localize()` 方法会考虑夏令时的转换。

在进一步讨论之前，自然会产生一个问题：在哪里可以找到有效的时区值列表？幸运的是，pytz 库提供了返回此信息的数据结构。其中一个结构是 `common_timezones`，它以 Python 列表的形式返回，如代码清单 7-53 所示。在撰写本文时，它返回了 439 个可供 `timezone()` 函数使用的有效时区值。

```
>>> import random
>>> from pytz import common_timezones
>>> print('\n', len(common_timezones), 'entries in the common_timezone list', '\n')
439 entries in the common_timezone list
>>> print('\n'.join(random.sample(common_timezones, 10)))
America/Martinique
America/Costa_Rica
Asia/Ust-Nera
Asia/Dhaka
Africa/Mogadishu
America/Maceio
America/St_Barthelemy
Pacific/Bougainville
America/Blanc-Sablon
America/New_York
代码清单 7-53
随机 pytz 通用时区
```

在这个例子中，我们从 `common_timezones` 列表中返回了十个时区值的随机样本。另一个时区值来源是 `all_timezones` 列表，它是 pytz 的 `timezone()` 函数可用的时区的详尽列表。

另一个有用的列表是 `country_timezones`。通过提供一个 ISO 3166^((22)) 两位字母的国家代码，可以返回该国使用的时区。代码清单 7-54 演示了如何从此列表中返回瑞士时区。

```
>>> import pytz
>>> print('\n'.join(pytz.country_timezones['ch']))
Europe/Zurich
代码清单 7-54
pytz country_timezones 列表
```

更好的是 `country_timezones()` 函数，它接受 ISO 3166 两位字母的国家代码，并返回该国使用的时区，如代码清单 7-55 所示。

```
>>> from pytz import country_timezones
>>>
>>> print('\n'.join(country_timezones('ru')))
Europe/Kaliningrad
Europe/Moscow
Europe/Simferopol
Europe/Volgograd
Europe/Kirov
Europe/Astrakhan
Europe/Saratov
Europe/Ulyanovsk
Europe/Samara
Asia/Yekaterinburg
Asia/Omsk
Asia/Novosibirsk
Asia/Barnaul
Asia/Tomsk
Asia/Novokuznetsk
Asia/Krasnoyarsk
Asia/Irkutsk
Asia/Chita
Asia/Yakutsk
Asia/Khandyga
Asia/Vladivostok
Asia/Ust-Nera
Asia/Magadan
Asia/Sakhalin
Asia/Srednekolymsk
Asia/Kamchatka
Asia/Anadyr
代码清单 7-55
pytz country_timezones() 函数
```

回到 pytz 的 `timezone()` 函数，让我们看一些额外的例子和需要避免的陷阱。

在代码清单 7-51 中，我们使用了 datetime 的 `replace()` 方法，将 `tzinfo` 属性替换为 UTC，从而返回一个“感知”的 `datetime` 对象。那么，当你将这种方法与 pytz 库一起使用时会发生什么？代码清单 7-56 说明了将 datetime 的 `replace()` 方法与 pytz 库的时区一起使用的陷阱。不幸的是，使用来自 pytz 库的 tzinfo 参数调用 datetime 的 `replace()` 函数是行不通的。

```
>>> from datetime import datetime, timedelta
>>> from pytz import timezone
>>> import pytz
>>>
>>> nl       = '\n'
>>> fmt      = "%Y-%m-%d %H:%M:%S (%Z) %z"
>>>
>>> new_york = timezone('US/Eastern')
>>> shanghai = timezone('Asia/Shanghai')
>>>
>>> dt_loc   = new_york.localize(datetime(2018, 12, 23, 13, 0, 0))
>>> dt_sha   = dt_loc.replace(tzinfo=shanghai)
>>> tm_diff   = dt_loc - dt_sha
>>> tm_bool  = dt_loc == dt_sha
>>>
>>> print(nl, 'dt_loc datetime: ' , dt_loc.strftime(fmt),
...       nl, 'dt_loc tzinfo:   ' , dt_loc.tzinfo,
...       nl,
...       nl, 'dt_sha datetime: ' , dt_sha.strftime(fmt),
...       nl, 'dt_sha tzinfo:   ' , dt_sha.tzinfo,
...       nl,
...       nl, 'Time Difference: ' ,tm_diff)
...       nl, 'dt_loc == dt_sha:' , tm_bool)
dt_loc datetime: 2018-12-23 13:00:00 (EST) -0500
dt_loc tzinfo:   US/Eastern
dt_sha datetime: 2018-12-23 13:00:00 (LMT) +0806
dt_sha tzinfo:   Asia/Shanghai
Time Difference: 13:06:00
dt_loc == dt_sha: False
代码清单 7-56
pytz 与 tzinfo 属性的交互
```

在这种情况下，`dt_sha` 对象是一个“感知”对象，但返回的是地方平均时间 (LMT)，纽约和上海之间的时差为 13 小时 6 分钟。显然，如果两个时间相同但由不同时区表示，则不存在时差。

为了正确地将时间从一个时区转换到另一个时区，请改用 datetime 的 `astimezone()` 方法。`astimezone()` 方法返回一个“感知”的 `datetime` 对象，该对象将日期和时间调整为 UTC 时间，并以本地时区报告。请参考代码清单 7-57。

```
>>> from datetime import datetime, timedelta
>>> from pytz import timezone
>>> import pytz
>>>
>>> nl       = '\n'
>>> fmt      = "%Y-%m-%d %H:%M:%S (%Z) %z"
>>> new_york = timezone('US/Eastern')
>>> shanghai = timezone('Asia/Shanghai')
>>>
>>> dt_loc   = new_york.localize(datetime(2018, 12, 23, 13, 0, 0))
>>>
>>> dt_sha2  = dt_loc.astimezone(shanghai)
>>> tm_diff  = dt_loc - dt_sha2
>>> tm_bool  = dt_loc == dt_sha2
>>>
>>> print(nl, 'dt_loc datetime: '  , dt_loc.strftime(fmt),
...       nl, 'dt_sha2 datetime:'  , dt_sha2.strftime(fmt),
...       nl,
...       nl, 'Time Difference: '  , tm_diff,
...       nl, 'dt_loc == dt_sha2:' , tm_bool)
dt_loc datetime:  2018-12-23 13:00:00 (EST) -0500
dt_sha2 datetime: 2018-12-24 02:00:00 (CST) +0800
Time Difference:  0:00:00
dt_loc == dt_sha2: True
代码清单 7-57
Datetime astimezone() 转换函数
```



如果需要在本地日期时间中进行`datetime`操作，必须使用`normalize()`方法来正确处理夏令时和标准时间的转换。请参考清单 7-58，其中对象`dt_loc`调用`localize()`方法创建了一个表示 2018 年 11 月 4 日凌晨 1 点的`datetime`对象，这正是美国从夏令时转换到标准时间的日期和时间。

```
>>> from datetime import datetime, timedelta
>>> from pytz import timezone
>>> import pytz
>>>
>>> nl        = '\n'
>>> fmt       = "%Y-%m-%d %H:%M:%S (%Z) %z"
>>> new_york  = timezone('US/Eastern')
>>>
>>> dt_loc    = new_york.localize(datetime(2018, 11, 4, 1, 0, 0))
>>> minus_ten = dt_loc - timedelta(minutes=10)
>>>
>>> before    = new_york.normalize(minus_ten)
>>> after     = new_york.normalize(before + timedelta(minutes=20))
>>>
>>> print(nl, 'before:' , before.strftime(fmt),
...       nl, 'after: ' , after.strftime(fmt))
before: 2018-11-04 01:50:00 (EDT) -0400
after:  2018-11-04 01:10:00 (EST) -0500
清单 7-58
处理夏令时转换
```

`before`日期时间对象通过使用`normalize()`方法，从`dt_loc`日期时间对象中减去 10 分钟的`Timedelta`而创建，返回了一个东部夏令时的`datetime`。而通过在`before`日期时间对象上增加 20 分钟的`Timedelta`，则返回了一个东部标准时间的`datetime`。

尽管如此，处理日期时间操作的首选方法是先将日期时间转换为 UTC 时区，执行操作，然后再转换回本地时区以发布结果。清单 7-59 展示了这一建议。此示例说明了当时间段包含从夏令时到标准时间的转换日期时，计算两个日期时间之间时长的问题。

我们首先调用`localize()`方法创建`tm_end`日期时间对象，然后减去一周（1 week）的`Timedelta`来创建`tm_start_est`日期时间对象。日期时间操作逻辑很直接，但请注意，`tm_start_est`对象的`tzinfo`属性返回的是东部标准时间，而不是正确地返回东部夏令时。这一点通过程序中第一个`print()`函数的输出可以显示。

```
>>> nl           = '\n'
>>> fmt          = "%Y-%m-%d %H:%M:%S (%Z) %z"
>>> new_york     = timezone('US/Eastern')
>>>
>>> tm_end       = new_york.localize(datetime(2018, 11, 8, 0, 0, 0))
>>>
>>> tm_start_est = tm_end - timedelta(weeks=1)
>>>
>>> print(nl, 'Datetime arithmetic using local time zone',
...       nl, 'tm_start_est: ' , tm_start_est.strftime(fmt),
...       nl, 'tm_end:       ' , tm_end.strftime(fmt))
Datetime arithmetic using local time zone
tm_start_est:  2018-11-01 00:00:00 (EST) -0500
tm_end:        2018-11-08 00:00:00 (EST) -0500
>>>
... tm_end_utc   = tm_end.astimezone(pytz.utc)
>>>
>>> tm_delta_utc = tm_end_utc - timedelta(weeks=1)
>>>
>>> tm_start_edt = tm_delta_utc.astimezone(new_york)
>>>
>>> print(nl, 'Datetime arithmetic using UTC time zone',
...       nl, 'tm_start_edt: ' , tm_start_edt.strftime(fmt),
...       nl, 'tm_end :      ' , tm_end.strftime(fmt))
Datetime arithmetic using UTC time zone
tm_start_edt:  2018-11-01 01:00:00 (EDT) -0400
tm_end :       2018-11-08 00:00:00 (EST) -0500
清单 7-59
转换为 UTC 进行日期时间运算
```

解决此问题的首选方法是将`tm_end`日期时间对象转换为 UTC 时区，减去一周（1 week）的`Timedelta`，然后将新的日期时间对象转换回美国东部时区。这些步骤通过以下语法完成：

```
tm_end_utc = tm_end.astimezone(pytz.utc)
tm_delta_utc = tm_end_utc - timedelta(weeks=1)
tm_start_edt = tm_delta_utc.astimezone(new_york)
```

现在，从`tm_start_edt`对象返回了正确的开始日期时间，如程序中第二个`print()`函数的输出所示。

### SAS 时区

如我们所见，Python 通过为`tzinfo`属性（该属性是`datetime`对象本身的组成部分）赋值来处理日期时间对象的时区。SAS 的时区实现是通过使用 SAS 系统选项`TIMEZONE`为执行环境设置选项来处理的。除非另行设置，否则默认值为空（ASCII 32），表示 SAS 使用从底层操作系统调用的时区值。在本例中，是一台运行 Windows 10 且时区设置为美国东部的 PC。

清单 7-60 演示了调用`PROC OPTIONS`来返回`TIMEZONE`选项的当前值。从 9.4 版本开始，SAS 实现了一系列时区选项和函数，其中之一是`TZONENAME`函数，它返回 SAS 执行环境生效的本地时区。在此示例中，它返回一个空白，表示未设置 SAS `TIMEZONE`选项。某些 SAS 环境可能将此选项设置为受限选项，无法覆盖。

```
4   proc options option=timezone;
5   run;
SAS (r) Proprietary Software Release 9.4  TS1M5
TIMEZONE=         指定一个时区。

7  data _null_;
8     local_dt = datetime();
9     tz_name  = tzonename();
10     put '默认本地日期时间: ' local_dt e8601LX. /
11         '默认时区:       ' tz_name;
12  run;
输出:
默认本地日期时间:  2019-02-04T10:54:52-05:00
默认时区:
清单 7-60
SAS 时区选项
```

尽管显式的 SAS `TIMEZONE`选项并未生效，但调用`DATETIME`函数返回的日期时间仍代表美国东部的本地时间。这可以通过使用 SAS 提供的 ISO 8601 `e8601LX.`日期时间格式来体现，该格式会写入日期时间并附加本地时间与 UTC 之间的时区差。ISO 8601 是表示日期、时间和间隔值的国际标准。SAS 支持基本和扩展的 ISO 8601 日期、时间、日期时间和间隔值。

设置 SAS `TIMEZONE`选项会影响以下日期时间函数的行为：

*   `DATE`

*   `DATETIME`

*   `TIME`

*   `TODAY`

同样受 SAS `TIMEZONE`选项影响的还有以下 SAS 时区函数：

*   `TZONEOFF`

*   `TZONEID`

*   `TZONENAME`

*   `TZONES2U`

*   `TZONEU2S`

以及以下与时区相关的格式也会受到影响：

*   `B8601DX` *w* `.`

*   `E8601DX` *w* `.`

*   `B8601LX` *w* `.`

*   `E8601LX` *w* `.`

*   `B8601TX` *w* `.`

*   `E8601TX` *w* `.`

*   `NLDATMZ` *w* `.`

*   `NLDATMTZ` *w* `.`

*   `NLDATMWZ` *w* `.`

我们需要理解`TIMEZONE`选项的行为及其与上述函数和格式的交互，因为日期时间值可能会以不可预见的方式被改变。让我们从清单 7-61 开始，它涵盖了与`TIMEZONE`相关的函数。^(²³) `TZONEID`、`TZONENAME`、`TZONEDSTNAME`和`TZONESTTNAME`函数返回表示时区 ID、名称、时区夏令时名称和时区标准时间名称的字符串。`TZONEOFF`、`TZONESTTOFF`和`TZONEDSTOFF`函数返回数值，分别表示本地时区相对于 UTC 的偏移量、标准时间生效时的本地 UTC 偏移量以及夏令时生效时的 UTC 偏移量。在不实行夏令时的情况下，例如中国，`TZONEDTNAME`函数返回空白，`TZONEDSTOFF`返回缺失值（.）。

```
4  options tz='America/New_York';

6  data _null_;
7     tz_ny_id       = tzoneid();
8     tz_ny_name     = tzonename();
9     tz_ny_dst_name = tzonedstname();
10    tz_ny_st_name  = tzonesttname();
11    tz_ny_off      = tzoneoff();
12    tz_ny_off_dst  = tzonesttoff();
13    tz_ny_off_st   = tzonedstoff();



15 put 'TZ ID:                 ' tz_ny_id       /
16     'TZ Name:               ' tz_ny_name     /
17     'Daylight Savings Name: ' tz_ny_dst_name /
18     'Standard Time Name:    ' tz_ny_st_name   //
19     'TZ Offset from UTC:    ' tz_ny_off      /
20     'TZ DST Offset from UTC ' tz_ny_off_st   /
21     'TZ STD Offset from UTC ' tz_ny_off_dst  /;
22 run;
输出结果：
TZ ID:                 AMERICA/NEW_YORK
TZ Name:               EST
Daylight Savings Name: EDT
Standard Time Name:    EST
TZ Offset from UTC:    -18000
TZ DST Offset from UTC -14400
TZ STD Offset from UTC -18000
程序清单 7-61
SAS 时区函数
```

我们可以使用 `TZONEOFF` 函数来查找时区之间的时间差，如程序清单 7-62 所示。由于本初子午线（UTC 所在地）以西的时区偏移量为负，以东的时区偏移量为正，因此我们计算 UTC 偏移量之间的差值并取绝对值。

```
4 options tz=“;

6 data _null_;

8   local_utc_offset = tzoneoff();
9   dn_frm_utc       = tzoneoff('America/Denver');
10  mo_frm_utc       = tzoneoff('Africa/Mogadishu');

12  diff_tz_hr       = abs((dn_frm_utc) - (mo_frm_utc)) / 3600;

14  put 'Denver UTC Offset:  ' dn_frm_utc    /
15      'Mogadishu UTC Offset: ' mo_frm_utc    /
16      'Timezone Difference:  ' diff_tz_hr ' Hours' //
17      'Local UTC Offset:     ' local_utc_offset;
18  run;
输出结果：
Denver UTC Offset:  -25200
Mogadishu UTC Offset: 10800
Timezone Difference:  10  Hours
Local UTC Offset:     -18000
程序清单 7-62
SAS 时区差异
```

无论 SAS 实例是显式设置了 `TIMEZONE` 选项，还是隐式使用，`TZONEOFF` 函数始终返回本地时区（未显式设置时从操作系统获取）与 UTC 之间的秒数。在此例中，本地 UTC 偏移量对应美国东部时区。正如我们稍后将看到的，`TZONEOFF` 函数会自动考虑夏令时和标准时间之间的转换。

请参考程序清单 7-63 来理解日期时间值如何在不同的 `TIMEZONE` 选项生效时被写入和随后读取。此示例首先将 `TIMEZONE` 选项设置为美国东部时区来创建一个 SAS 日期时间值，随后更改选项以在亚洲上海时区创建另一个日期时间值。SAS 的 `TIMEZONE` 选项（别名 `TZ`）通过提供时区 ID 或时区名称来设置。该程序执行了三个数据步。第一个数据步执行以下操作：

*   将 `TIMEZONE` 选项设置为 `'America/New_York'`

*   创建包含两个变量的 `NY` 数据集：
    *   `ny_dt` 通过调用 `DATETIME` 函数初始化，返回该时区的本地时间

*   `ny_tz` 通过调用 `TZONENAME` 函数创建，返回生效的时区 ID，在此例中为 EST（东部标准时间）

*   使用 `PUT` 语句将这些值写入日志。

第二个数据步执行类似的逻辑：

*   将 `TIMEZONE` 选项设置为 `'Asia/Shanghai'`

*   创建包含两个变量的 `sha` 数据集：
    *   `sha_dt` 通过调用 `DATETIME` 函数初始化，返回该时区的本地时间

*   `sha_tz` 通过调用 `TZONENAME` 函数创建，返回生效的时区 ID，在此例中为 CST（中国标准时间）

*   使用 `PUT` 语句将这些值写入日志。

第三个数据步将 `TIMEZONE` 选项设置为 `'America/New_York'`，合并 `ny` 和 `sha` 数据集，计算时区之间的时间差，并使用 `PUT` 语句将这些日期时间值写入 SAS 日志。

```
4 %let dt_fmt = dateampm.;

6 options tz='America/New_York';
7    data ny;
8    ny_dt = datetime();
9    ny_tz = tzonename();

11 put 'Time Zone in Effect: ' ny_tz /
12     'Local Date Time:     ' ny_dt &dt_fmt;
13 run;
输出结果：
Time Zone in Effect: EST
Local Date Time:     05FEB19:03:24:08 PM
注意：数据集 WORK.NY 包含 1 个观测值和 2 个变量。

15 options tz='Asia/Shanghai';
16 data sha;
17    sha_dt = datetime();
18    sha_tz = tzonename();

20 put 'Time Zone in Effect: ' sha_tz /
21      'Local Date Time:    ' sha_dt &dt_fmt;
22 run;
输出结果：
Time Zone in Effect: CST
Local Date Time:     06FEB19:04:24:08 AM
注意：数据集 WORK.SHA 包含 1 个观测值和 2 个变量。

24 options tz='America/New_York';
25 data both;
26    merge ny
27          sha;
diff_tz = abs(tzoneoff('America/New_york', ny_dt) -
28                 tzoneoff('Asia/Shanghai', sha_dt)) /3600;

30 put 'New York Datetime Read:     ' ny_dt   &dt_fmt  /
31     'Shanghai Datetime Read:     ' sha_dt  &dt_fmt / /
32 'Time Difference NY and SHANGHAI: ' diff_tz ' Hours';
33 run;
输出结果：
New York Datetime Read:      05FEB19:03:24:08 PM
Shanghai Datetime Read:      06FEB19:04:24:08 AM
Time Difference NY and SHANGHAI: 12  Hours
程序清单 7-63
设置 SAS 时区选项
```

首先要注意的是，`DATETIME` 函数返回的值取决于生效的 `TIMEZONE` 选项。其次，在某个 `TIMEZONE` 选项生效时写入的日期时间值，随后使用不同的 `TIMEZONE` 选项读取时，其值不会改变。

这就引出了一个问题：如何将在某个 `TIMEZONE` 选项生效时写入的 SAS 日期时间值转换为另一个时区的日期时间值？一种方法是利用 `TZONEOFF` 函数和 `INTNX` 函数，如程序清单 7-64 所示。此示例的目的是说明如何使用 `INTCK` 函数根据时区偏移量来移动日期时间值，从而实现日期时间转换。

程序清单 7-64 执行了两个数据步。第一个数据步执行以下操作：

*   将 `TIMEZONE` 选项设置为 `'Asia/Shanghai'`

*   创建包含一个变量的 `sha` 数据集：
    *   `sha_dt_loc` 通过 `DO/END` 块初始化，创建两个日期时间值，分别为当地时间 11 月 3 日和 4 日的午夜。`BY` 值 86400 是一天中的秒数，返回两个日期时间值。

第二个数据步：

*   将 `TIMEZONE` 选项设置为 `'Asia/Shanghai'`

*   创建以下变量：
    *   `ny_utc` 调用 `TZONEOFF` 函数，以秒为单位查找日期时间对应的东部时区相对于 UTC 的偏移量。将此值除以 3600 可转换为小时。此变量仅用于说明，不参与计算。

*   `sha_utc` 调用 `TZONEOFF` 函数，以秒为单位查找日期时间对应的上海时区相对于 UTC 的偏移量。将此值除以 3600 可转换为小时。此变量仅用于说明，不参与计算。

*   `diff_tz` 两次调用 `TZONEOFF` 函数，以计算东部时区偏移量与上海偏移量之间的差值。由于返回的偏移量可能为负，我们取其绝对值。

*   `sha_2_ny_tm` 调用 `INTNX` 函数，将日期时间从上海时区转换为美国东部时区，该函数包含以下四个参数：
        1.  `'seconds'` 表示用于移动日期时间值的间隔。

2.  `sha_dt_loc` 是要移动的日期时间变量。其值是在 `TIMEZONE` 选项设置为上海时区时创建的。

3.  `diff_tz` 变量包含 `sha_dt_loc` 变量需要移动的秒数。

4.  `'same'` 是可选的对齐参数，在此例中，每个日期时间值都对齐到午夜。

*   `diff_tz_hr to convert` 是将 `diff_tz` 变量从秒转换为小时的结果。此变量仅用于说明，不参与计算。

```
4 %let dt_fmt = dateampm.;



6 options tz='Asia/Shanghai';
7 data sha;
8    do sha_dt_loc = '03Nov2019:00:00'dt to
9                    '04Nov2019:00:00'dt by 86400;
10        output;
11        put 'Shanghai Datetime Local:  ' sha_dt_loc &dt_fmt;
12    end;
13 run;
OUTPUT:
Shanghai Datetime Local:  03NOV19:12:00:00 AM
Shanghai Datetime Local:  04NOV19:12:00:00 AM
NOTE: The dataset WORK.SHA has 2 observations and 1 variables.
14  options tz='America/New_York';
15  data ny;
16      set sha;

18  ny_utc      = tzoneoff('America/New_york',
sha_dt_loc)/3600;
19  sha_utc     = tzoneoff('Asia/Shanghai', sha_dt_loc)/3600;

21 diff_tz    = abs(tzoneoff('America/New_york', sha_dt_loc) -
22              tzoneoff('Asia/Shanghai', sha_dt_loc)) ;

24 sha_2_ny_tm = intnx('seconds', sha_dt_loc, diff_tz, 'same');

26 diff_tz_hr  = diff_tz / 3600;

28 put 'Sha Local DT Read:    ' sha_dt_loc   &dt_fmt /
29     'Sha DT to NY DT:      ' sha_2_ny_tm  &dt_fmt /
30     'Time zone Difference: ' diff_tz_hr /
31     'New York UTC Offset:  ' ny_utc /
32     'Shanghai UTC Offset:  ' sha_utc //;

34 run;
OUTPUT:
Sha Local DT Read:    03NOV19:12:00:00 AM
Sha DT to NY DT:      03NOV19:12:00:00 PM
Time zone Difference: 12
New York UTC Offset:  -4
Shanghai UTC Offset:  8
Sha Local DT Read:    04NOV19:12:00:00 AM
Sha DT to NY DT:      04NOV19:01:00:00 PM
Time zone Difference: 13
New York UTC Offset:  -5
Shanghai UTC Offset:  8
清单 7-64
SAS 时区转换

本示例选择的日期说明了 `TZONEOFF` 函数在处理包含东部时区夏令时向标准时间过渡日期的日期时间值时的行为。

## 总结

随着来自高度仪器化世界的数据越来越多，分析任务将需要有效处理日期时间数据。在本章中，我们讨论了与许多数据分析任务相关的日期、时间和日期时间。理解 Python 标准库如何处理日期时间，为理解 pandas 库如何处理日期奠定了基础。我们还详细介绍了如何跨时区有效处理日期和日期时间。

脚注 1   2   3   4   5   6   7

# 8. SASPy 模块

在本章中，我们讨论由 SAS 研究所贡献的开源 SASPy 模块。SASPy 向 SAS 系统公开了 Python API。该模块允许 Python 会话执行以下操作：

*   在 Python 会话内启动并连接到本地或远程 SAS 会话
*   实现 SAS 变量与 Python 对象之间的双向值传输
*   实现 pandas DataFrame 与 SAS 数据集之间的双向数据交换
*   实现 SAS 宏变量与 Python 对象之间的双向交换
*   在单个执行上下文中集成 SAS 和 Python 程序逻辑，以交互方式或批处理（脚本）模式执行

要开始使用，您需要执行以下步骤：

*   安装 SASPy 模块。
*   设置 `sascfg_personal.py` 配置文件。
*   使 SAS 提供的 Java `.jar` 文件可供 SASPy 使用。

## 安装 SASPy

在 Windows 上，要安装 SASPy，请在 Windows 终端会话中发出以下命令：

```
python -m pip install saspy
```

安装过程会下载 SASPy 及其所有依赖包。清单 8-1 显示了在 Windows 终端上安装 SASPy 的输出。

```
c:\>python -m pip install saspy
Collecting saspy
Downloading https://files.pythonhosted.org/packages/bb/07/3fd96b969959ef0e701e5764f6a239e7bea543b37d2d7a81acb23ed6a0c5/saspy-2.2.9.tar.gz (97kB)
100% |███████████████████| 102kB 769kB/s
Successfully built saspy
distributed 1.21.8 requires msgpack, which is not installed.
Installing collected packages: saspy
Successfully installed saspy-2.2.9
清单 8-1
在 Windows 上安装 SASPy
```

您应该看到以下语句：

```
Successfully installed saspy-2.2.9
```

## 设置 `sascfg_personal.py` 配置文件

完成安装后，下一步是修改 `saspy.SAScfg` 文件，以确定 Python 用于连接到 SAS 会话的访问方法。

在此示例中，我们配置了一个 IOM（集成对象模型）连接方法，以便在 Windows 上运行的 Python 会话连接到在同一台 Windows 机器上运行的 SAS 会话。如果您有不同的设置，例如，在 Windows 上运行 Python 并连接到在 Linux 上执行的 SAS 会话，则使用 STDIO 访问方法。详细说明位于：

[`https://sassoftware.github.io/saspy/install.html#configuration`](https://sassoftware.github.io/saspy/install.html%2523configuration)

对于此步骤，首先找到 `saspy.SAScfg` 配置文件。清单 8-2 说明了定位 SASPy 配置文件所需的 Python 语法。

```
>>> import saspy
>>> saspy.SAScfg

清单 8-2
定位 saspy.SAScfg 配置文件
```

作为最佳实践，您应该将 `sascfg.py` 配置文件复制到 `sascfg_personal.py`。这样做可以确保在以后安装后续版本的 SASPy 时，任何配置更改都不会被覆盖。`sascfg_personal.py` 可以存储在文件系统的任何位置。如果它存储在 Python 仓库之外，则必须始终在 `SASsession` 参数中包含完全限定的路径名，如下所示：

```
sas = SASSession(cfgfile='C:\\qualified\\path\\sascfg_personal.py)
```

或者，如果在 `PYTHONPATH` 环境变量定义的搜索路径中找到 `sascfg_personal.py` 配置文件，则在调用 SASPy 时可以避免提供此参数。使用 Python 的 `sys.path` 语句返回由 `PYTHONPATH` 环境变量定义的搜索路径，如清单 8-3 所示。

```
>>> import sys
>>> sys.path
[", 'C:\\Users\\randy\\Anaconda3\\python36.zip', 'C:\\Users\\randy\\Anaconda3\\DLLs', 'C:\\Users\\randy\\Anaconda3\\lib', 'C:\\Users\\randy\\Anaconda3', 'C:\\Users\\randy\\Anaconda3\\lib\\site-packages', 'C:\\Users\\randy\\Anaconda3\\lib\\site-packages\\win32', 'C:\\Users\\randy\\Anaconda3\\lib\\site-packages\\win32\\lib', 'C:\\Users\\randy\\Anaconda3\\lib\\site-packages\\Pythonwin', 'C:\\Users\\randy\\Anaconda3\\lib\\site-packages\\IPython\\extensions']
清单 8-3
查找 PYTHONPATH 搜索路径
```

在我们的例子中，我们选择将 `sascfg_personal.py` 配置文件存储在与 `sascfg.py` 配置文件相同的目录中。

复制

```
C:/Users/randy/Anaconda3/lib/site-packages/saspy/sascfg.py
```

到

```
C:/Users/randy/Anaconda3/lib/site-packages/saspy /personal_sascfg.py
```

根据您如何将 Python 环境连接到 SAS 会话，决定了 `sascfg_personal.py` 配置文件中需要进行的更改。

在我们的例子中，Python 和 SAS 执行环境都在同一台 Windows 10 机器上。因此，我们修改了 `sascfg_personal.py` 配置文件的以下部分：

从原始的 `sascfg.py` 配置文件中的

```
SAS_config_names=['default']
```

在 `sascfg_personal.py` 配置文件中更改为

```
SAS_config_names=['winlocal']
```



## 使 SAS 提供的 .jar 文件可用

SASPy 需要以下四个 Java .jar 文件，这些文件由 `sascfg_personal.py` 配置文件中的 `classpath` 变量定义。

```
sas.svc.connection.jar
log4j.jar
sas.security.sspi.jar
sas.core.jar
```

这四个 .jar 文件是现有 SAS 部署的一部分。根据 SAS 在 Windows 上的安装位置，路径类似于：

```
C:\Program Files\SASHome\SASDeploymentManager\9.4\products\deploywiz__94498__prt__xx__sp0__1\deploywiz\
```

第五个 .jar 文件 `saspyiom.jar` 随 SASPy 仓库一起分发，也需要在 `sascfg_personal.py` 配置文件中作为 `classpath` 变量的一部分进行定义。在我们的案例中，这个 jar 文件位于：

```
C:/Users/randy/Anaconda3/Lib/site-packages/saspy/java
```

一旦确认了这五个 .jar 文件的位置，请修改 `sascfg_personal.py` 文件，类似于清单 8-4 所示。请务必修改特定于您环境的路径。

```
