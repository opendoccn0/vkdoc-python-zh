# Variable Type Len

| # | Variable | Type | Len |
|---|----------|------|-----|
| 15 | `dti` | Num | 8 |
| 9 | `emp_len` | Char | 9 |
| 7 | `grade` | Char | 1 |
| 1 | `id` | Num | 8 |
| 11 | `income` | Num | 8 |
| 3 | `ln_amt` | Num | 8 |
| 12 | `ln_stat` | Char | 18 |
| 6 | `m_pay` | Num | 8 |
| 2 | `mem_id` | Num | 8 |
| 10 | `own_rnt` | Char | 8 |
| 13 | `purpose` | Char | 18 |
| 5 | `rate` | Char | 6 |
| 14 | `state` | Char | 2 |
| 8 | `sub_grd` | Char | 2 |
| 4 | `term` | Char | 10 |

## 代码清单 8-14 返回列信息

### 语法

```
loansas.columnInfo()
```

通过代表你调用 `PROC CONTENTS` 来返回 SAS 数据集的元数据，类似于 `loansdf.describe()` 方法返回 DataFrame 列属性的方式。回想一下，`loansas` 对象映射到了永久 SAS 数据集 `sas_data.loan_ds`。

图 8-3 演示了调用 `SASdata` 对象的 `bar()` 属性来为贷款状态变量（本例中为 `ln_stat`）渲染直方图。对于此示例，请在 Jupyter notebook 中执行代码清单 8-15 中的代码。要在 Windows 上启动 Jupyter notebook，请在终端会话中输入命令：

```
> python -m notebook
```

要在 Linux 上启动 Jupyter notebook，请在终端会话中输入命令：

```
$ jupyter notebook &
```

将代码清单 8-15 中的程序复制到一个单元格中，然后按 `>|Run` 按钮。

![../images/440803_1_En_8_Chapter/440803_1_En_8_Fig3_HTML.jpg](img/440803_1_En_8_Fig3_HTML.jpg)

图 8-3 `ln_stat` 列的直方图

```python
import pandas as pd
import saspy

url = url  = "https://raw.githubusercontent.com/RandyBetancourt/PythonForSASUsers/master/data/LC_Loan_Stats.csv"

loandf = pd.read_csv(url,
    low_memory=False,
    usecols=(0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 12, 13, 15, 16),
    names=('id',
           'mem_id',
           'ln_amt',
           'term',
           'rate',
           'm_pay',
           'grade',
           'sub_grd',
           'emp_len',
           'own_rnt',
           'income',
           'ln_stat',
           'purpose',
           'state',
           'dti'),
    skiprows=1,
    nrows=39786,
    header=None)

sas = saspy.SASsession(cfgname='winlocal', results="HTML")
sas.saslib('sas_data', 'BASE', 'C:\data')
loansas = sas.df2sd(loandf, table="loan_ds", libref="sas_data")
loansas.bar('ln_stat')
```

代码清单 8-15 贷款状态直方图

从直方图中我们可以看到，大约有 5000 笔贷款被核销，这意味着客户违约了。由于数据集中有 39,786 行，这代表核销率约为 12.6%。

在开发用于调用 SASPy 模块的 Python 脚本时，你需要访问 SAS 日志以进行调试。

### 语法

```
print(sas.saslog())
```

返回整个 SAS 子进程的日志，此处已截断。图 8-4 显示了在 Jupyter notebook 中执行该语句时 SAS 日志的一部分。

![../images/440803_1_En_8_Chapter/440803_1_En_8_Fig4_HTML.jpg](img/440803_1_En_8_Fig4_HTML.jpg)

图 8-4 SASPy 返回日志

`saspy.SASsession()` 对象具有 `teach_me_SAS` 属性，当设置为 `True` 时，会返回所调用的任何方法生成的 SAS 代码。代码清单 8-16 演示了此功能。

```python
sas.teach_me_SAS(True)
loansas.bar('ln_stat')
sas.teach_me_SAS(False)
```

代码清单 8-16 教我 SAS

图 8-5 显示了在 Jupyter notebook 中执行的输出。

![../images/440803_1_En_8_Chapter/440803_1_En_8_Fig5_HTML.jpg](img/440803_1_En_8_Fig5_HTML.jpg)

图 8-5 Teach_me_SAS 属性

## 执行 SAS 代码

`saspy.SASsession()` 对象的另一个有用功能是 `submit()` 方法。此功能使您能够提交任意 SAS 代码块，并返回一个 Python 字典，其中包含 SAS 日志和任何输出，键分别为 'LOG' 和 'LST'。请参考清单 8-17。

```python
sas_code='''options nodate nonumber;
proc print data=sas_data.loan_ds (obs=5);
var id;
run;'''

results = sas.submit(sas_code, results="TEXT")
print(results['LST'])
```

清单 8-17 SAS submit() 方法

`sas_code` 对象被定义为一个 Python 文档字符串，使用三个引号 `'''` 来标记文档字符串的开始和结束。在我们的例子中，文档字符串包含了一段有效的 SAS 代码文本。

### 语法

```
results = sas.submit(sas_code, results="TEXT")
```

通过传递包含 SAS 语句的 `sas_code` 对象来调用 `sas.submit()` 方法，这些语句将由 SAS 子进程执行。`results` 对象接收输出，输出形式为 SAS 进程创建的文本或 HTML。

在我们的例子中，我们将 `PROC PRINT` 的输出分配给 `results` 字典，并使用 "LST" 键调用 `print()` 方法来返回 SAS 输出，如下所示：

```
print(results['LST'])
```

`results` 字典的另一个键是 '`LOG`'，它返回与所提交代码块相关的 SAS 日志部分（而非整个日志）。这些示例在 Jupyter notebook 中的显示如图 8-6 所示。

![../images/440803_1_En_8_Chapter/440803_1_En_8_Fig6_HTML.jpg](img/440803_1_En_8_Fig6_HTML.jpg)

图 8-6 SAS.submit() 方法输出

您也可以使用 HTML 来渲染 SAS 输出（列表文件）。此功能在清单 8-18 中进行了说明。

```python
from IPython.display import HTML
results = sas.submit(sas_code, results="HTML")
HTML(results['LST'])
```

清单 8-18 使用 HTML 的 SAS.submit() 方法

在此示例中，在清单 8-17 中创建的同一个 `sas_code` 对象被传递给 `sas.submit()` 方法，并使用参数 `results='HTML'`。

来自 Jupyter notebook 的 HTML 结果如图 8-7 所示。

![../images/440803_1_En_8_Chapter/440803_1_En_8_Fig7_HTML.jpg](img/440803_1_En_8_Fig7_HTML.jpg)

图 8-7

带有 HTML 输出的 `SAS.submit()` 方法

## 将 SAS 数据集写入 DataFrame

SASPy 提供了 `sas.sasdata2dataframe()` 方法，用于将 SAS 数据集写入 pandas DataFrame。其别名是 `sas.sd2df()`。`sas.sd2df()` 方法预示着多种可能性，因为 SAS 数据集本身就是一个逻辑引用，映射到组织中任意数量的物理数据源。根据您从 SAS 获得许可的产品，SAS 数据集可以指本地文件系统、远程文件系统上的 SAS 数据集，或附加到 RDBMS 表、视图、文件等的 SAS/Access 视图。

`sas.sd2df()` 方法有五个参数。它们是：

1.  `table`：要导出到目标 DataFrame 的 SAS 数据集的名称。

2.  `Libref`：SAS 数据集的 `libref`。

3.  `dsopts`：一个 Python 字典，包含以下 SAS 数据集选项：
    1.  `WHERE` 子句

2.  `KEEP` 列表

3.  `DROP` 列表

4.  `OBS`

5.  `FIRSTOBS`

6.  `FORMAT`

4.  `Method`：默认值为 `MEMORY`。如果 SAS 数据集很大，使用 `CSV` 方法可能会获得更好的性能。

5.  `Kwargs`：表示 `sas.sd2df()` 方法可以接受传递给它的任意数量的有效参数。

请参考清单 8-19。

```python
>>> import pandas as pd

>>> import saspy

>>> sas = saspy.SASsession(cfgname='winlocal')

SAS Connection established. Subprocess id is 17876

>>> ds_options = {'where'   : 'make = "Ford"',

...              'keep'     : ['msrp enginesize Cylinders Horsepower Make'],

...              }

>>> cars_df = sas.sd2df(table='cars', libref="sashelp", dsopts=ds_options, method="CSV")

>>> print(cars_df.shape)

(23, 5)

>>> cars_df.head()

Make   MSRP  EngineSize  Cylinders  Horsepower

0  Ford  41475         6.8         10         310

1  Ford  34560         4.6          8         232

2  Ford  29670         4.0          6         210

3  Ford  22515         3.0          6         201

4  Ford  13270         2.0          4         130
```

清单 8-19

将 SAS 数据集导出到 DataFrame

`ds_options` 对象使用字典来传递有效的 SAS 数据集选项，在本例中，是一个 `WHERE` 子句和一个 `KEEP` 列表。请注意与 `where` 键关联的值所需的引号：

```python
'make = "Ford"'
```

外层的单引号是必需的，因为此字符串是为 Python 字典定义的值。内层的双引号是必需的，因为 SAS `WHERE` 子句应用于字符变量 `make`。

语法

```python
cars_df = sas.sd2df(table='cars', libref="sashelp", dsopts=ds_options, method="CSV")
```

调用 `sas.sd2df()` 方法，并将 SAS 数据集 `SASHELP.CARS` 导出到名为 `cars_df` 的 pandas DataFrame。在调用时，SAS `KEEP` 列表和 `WHERE` 子句都会被应用，从而在创建输出 `cars_df` DataFrame 时对变量和观测进行子集化。

到目前为止，示例都集中在 SASPy 方法上。下一个示例演示了一个简单的管道，用于在单个脚本中集成 SAS 和 Python 处理逻辑。

此示例的目标是说明以下步骤：

1.  使用 SAS 通过 `sas.submit()` 方法对现有 SAS 数据集 `IN.LOAN_DS` 执行聚合。

2.  将 SAS 数据集导出到 DataFrame。

3.  调用 pandas 的 `plot.bar()` 方法，根据生成的 DataFrame 创建信用风险等级的直方图。

此逻辑在清单 8-20 中进行了说明。

```python
>>> import pandas as pd

>>> import saspy

>>> sas = saspy.SASsession(cfgname='winlocal', results="Text")

SAS Connection established. Subprocess id is 13540

>>> sascode="'libname sas_data "c:\data";

... proc sql;

... create table grade_sum as

... select grade

...        , count(*) as grade_ct

... from sas_data.loan_ds

... group by grade;

... quit;"'

>>>

>>> run_sas = sas.submit(sascode, results="TEXT")

>>> df = sas.sd2df('grade_sum')

>>> df.head(10)

grade  grade_ct

0     A     10086

1     B     12029

2     C      8114

3     D      5328

4     E      2857

5     F      1054

6     G       318

>>> df.plot.bar(x='grade', y="grade_ct", rot=0,

...         title='Histogram of Credit Grades')
```

清单 8-20

SAS Python 管道

在此示例中，`sas_code` 对象是一个包含 SAS 语句的文档字符串：

```sas
libname sas_data "c:\data";

proc sql;

create table grade_sum as

select grade

, count(*) as grade_ct

from in.loan_ds

group by grade;

quit;
```

这些语句执行 `group by` 聚合，对 `sas_data.loan_ds` SAS 数据集中的 `grade` 列进行分组，并将汇总结果集输出到 SAS 数据集 `WORK.grade_sum`。

语法

```python
df = sas.sd2df('grade_sum')
```

通过调用`sas.sd2df()`方法创建`df` DataFrame。调用的参数是输入时打开的 SAS 数据集的名称；在此示例中，我们指定了`WORK.grade_sum`数据集。

将`WORK.grade_sum`数据集写入为`df` DataFrame 后，我们可以利用任何 pandas 方法进行后续处理。

接下来，从 SAS 数据集`WORK.grade_sum`创建的`df` DataFrame 调用`plot.bar()`方法来生成一个简单的直方图。y 轴列`grade_ct`是作为`PROC SQL group by`逻辑的一部分创建的。生成的直方图如图 8-8 所示。

![../images/440803_1_En_8_Chapter/440803_1_En_8_Fig8_HTML.jpg](img/440803_1_En_8_Fig8_HTML.jpg)

图 8-8 信用风险等级

## 将 SAS 宏变量传递给 Python 对象

SASPy 的另一个实用功能是能够在 SAS 宏变量与 Python 对象之间传递值。SASPy 的`SASsession`对象提供了两种传递值的方法。`sas.symget()`方法使用以下语法将 SAS 宏变量的值赋给一个 Python 对象：

```python
py_obj = sas.symget(existing_sas_macro_var)
```

使用`sas.symput()`方法将 Python 对象的值传递给 SAS 宏变量，语法如下：

```python
sas.symput(sas_macro_variable, py_obj)
```

请参考清单 8-21。

在此示例中，`sas_code`对象是一个 Python 文档字符串，包含一个 SAS Data Step 和一个 SAS PROC Step 的语句。`sas_code`文档字符串被传递给`sas.submit()`方法以供 SAS 执行。在 Data Step 代码中，自动 SAS 宏变量`&SYSERR`的值被赋给宏变量`&STEP1_RC`。类似地，在 PROC step 中，`&SYSERR`被赋给 SAS 宏变量`&STEP2_RC`。`&SYSERR`是一个自动的、只读的宏变量，包含 Data Step 和大多数 PROC step 的执行返回码。

```python
>>> import pandas as pd
>>> import saspy
>>> sas = saspy.SASsession(cfgname='winlocal')
SAS Connection established. Subprocess id is 16836
>>>
>>> sas_code="'data _null_;
... yes = exist('sashelp.class');
... if yes  = 1 then put
...    'Table Exists';
... else put
...    'Table Does NOT Exist';
... %let step1_rc = &syserr;
... run;
...
... proc summary data=sashelp.class;
... var weight;
... run;
... %let step2_rc = &syserr;
... "'
>>> run_sas = sas.submit(sas_code, results="TEXT")
>>>
>>> rc = []
>>> rc.append(sas.symget('step1_rc'))
>>> rc.append(sas.symget('step2_rc'))
>>> for i, value in enumerate(rc):
...     if value==0:
...         print ("Normal Run for Step {}.".format(i, value))
...     else:
...         print("Abnormal Run for Step {}. RC={}".format(i, value))
...
Normal Run for Step 0.
Abnormal Run for Step 1\. RC=1012
>>> print(run_sas[('LOG')])
```

清单 8-21 `sas.symget` 方法

将每个 SAS 执行步骤的 SAS 宏变量返回码传递给 Python 对象是通过调用`sas.symget()`方法完成的。语法

```python
rc = []
rc.append(sas.symget('step1_rc'))
rc.append(sas.symget('step2_rc'))
```

创建了一个空列表，然后`append()`方法调用`sas.symget()`方法。`sas.symget()`方法调用返回这些代码并将它们追加到`rc`列表中。`for`循环使用`if/else`逻辑遍历`rc`列表以打印 SAS 返回码。

语句

```python
print(run_sas[('LOG')])
```

返回仅与上次`sas.submit()`方法执行的语句相关的 SAS 日志片段。这与以下语句形成对比：

```python
print(sas.saslog())
```

后者返回整个会话的 SAS 日志。检查日志，我们可以轻松地看到错误。

```
35         proc summary data=sashelp.class;
36         var weight;
37         run;
ERROR: Neither the PRINT option nor a valid output statement has been given.
NOTE: The SAS System stopped processing this step because of errors.
```

## 提示

SASPy 支持交互式提示。第一种提示方式是隐式的。例如，当运行`SASsession()`方法时，如果连接方法所需的任何参数未在`SAScfg_personal.py`配置文件中指定，则连接过程会暂停，并提示用户输入缺失的参数。

第二种提示方式是显式的，这意味着作为应用程序构建者的您可以控制提示的显示位置和方式。`sas.submit()`方法和`sas.saslib()`方法都接受一个额外的提示参数。提示参数在运行时呈现给用户，并连接到您直接在 SAS 代码中提供或作为方法调用参数提供的 SAS 宏变量。

提示参数以 Python 字典的形式提供。键是 SAS 宏变量名，值是布尔值`True`或`False`。系统会提示用户输入键值，这些输入的值会被赋给宏变量。宏变量名取自字典的键。

在 SAS 执行时，宏变量会被解析。如果您为键值对指定了`False`作为值，则用户可以看到输入到提示区域的值。在 SAS 日志中，用户输入的值会以明文形式显示。如果您为键值对指定了`True`作为值，则用户看不到输入的值，宏变量的值也不会在 SAS 日志中显示。

此功能在分配`LIBNAME`语句以连接到关系数据库时，对于隐藏密码字符串非常有用。图 8-9 展示了此功能。

![../images/440803_1_En_8_Chapter/440803_1_En_8_Fig9_HTML.jpg](img/440803_1_En_8_Fig9_HTML.jpg)

图 8-9 SASPy 提示

在此示例中，`prompt=`参数是一个 Python 字典：

```python
{'user' : False, 'pw' : True}
```

在 Jupyter notebook 的单元格下方，您可以观察到最终用户的提示输入。在此例中，它定义了两个 SAS 宏变量：`&user`（其值为 'Randy'）和 `&pw`（其值为 SAS ODBC 连接到 SQL Server 数据库 AdventureWorksDW 所需的密码字符串）。另请注意，在 SAS 日志中，`&pw` 的 `%let` 赋值并未显示。

## 编写 SASPy 脚本

到目前为止，本章遇到的所有示例都是以交互方式执行的，其输出要么写入 Python 控制台，要么写入 Jupyter notebook。一旦 Python 脚本从开发和测试阶段进入生产环境，我们就需要使其可调用。换句话说，就是以“批处理”模式执行脚本。SASPy 提供了 `set_batch()` 方法，用于自动化调用 SASPy 的 Python 脚本执行。请参考清单 8-22。

结合本章之前创建的一些示例，该 Python 脚本以非交互模式执行，其逻辑如下：

1. 使用 `read.csv()` 方法创建 `loandf` DataFrame。
2. 执行清单 8-10 中说明的基本 Python 数据整理操作。
3. 调用 `sas.saslib()` 方法，将 SAS Libref 暴露给 Python 环境。
4. 调用 `sas.df2sd()` 方法，将 `loandf` DataFrame 转换为 SAS 数据集 `sas_data.loan_ds`。
5. 使用以下语法将 `SASPy` 执行设置为批处理模式：

```python
sas.set_batch(True)
```

6. 调用 SASPy SASdata 对象的 `bar()` 方法，使用以下语法生成直方图：

```python
out=loansas.bar('ln_stat', title="Historgram of Loan Status", label='Loan Status')
```

`out` 对象是一个包含两个键值对的字典。第一个键值对的键是 `'LOG'`，其值是 SAS 日志的内容。第二个键值对的键是 `'LST'`，其值是 SAS 列表输出的内容。SAS 列表输出包含用于渲染直方图的 html 语句。由于 `sas.set_batch()` 被设置为 True，此 html 不会被渲染，而是被路由到一个文件中。在此例中，我们使用

```
C:\data\saspy_batch\sas_output.html
```

作为 SAS 生成的 html 输出的目标文件位置。

7. 将 SAS 列表输出（html 源代码语句）赋值给对象 `html_out`。

```python
html_out = out['LST']
```

我们只需要 html 源代码。回想一下，`out` 字典包含两个键值对。如果将 SAS 日志语句和 SAS 列表输出都写入输出文件，那么我们的 HTML 输出文件将是无效的。

8. 使用 Python 标准库中的 `open()`、`write()` 和 `close()` 调用，将 `html_out` 对象中保存的 html 源代码语句写入文件系统上的一个文件。

```python
>>> #! /usr/bin/python3.5
>>> import pandas as pd
>>> import saspy
>>> url = url = "https://raw.githubusercontent.com/RandyBetancourt/PythonForSASUsers/master/data/LC_Loan_Stats.csv"
>>>
... loandf = pd.read_csv(url,
...     low_memory=False,
...     usecols=(0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 12, 13, 15, 16),
...     names=('id',
...           'mem_id',
...           'ln_amt',
...           'term',
...           'rate',
...           'm_pay',
...           'grade',
...           'sub_grd',
...           'emp_len',
...           'own_rnt',
...           'income',
...           'ln_stat',
...           'purpose',
...           'state',
...           'dti'),
...     skiprows=1,
...     nrows=39786,
...     header=None)
>>> loandf['rate'] = loandf.rate.replace('%',",regex=True).astype('float')/100
>>> loandf['term'] = loandf['term'].str.strip('months').astype('float64')
>>>
>>> sas = saspy.SASsession(cfgname='winlocal')
SAS Connection established. Subprocess id is 1164
>>> sas.saslib('sas_data', 'BASE', 'C:\data')
26         libname sas_data BASE  'C:\data'  ;
NOTE: Libref SAS_DATA was successfully assigned as follows:
Engine:        BASE
Physical Name: C:\data
>>> loansas = sas.df2sd(loandf, table="loan_ds", libref="sas_data")
>>>
>>> sas.set_batch(True)
>>> out=loansas.bar('ln_stat', title="Historgram of Loan Status", label='Loan Status')
>>> html_out = out['LST']
>>> f = open('C:\\data\\saspy_batch\\sas_output.html','w')
>>>
... f.write(html_out)
>>> f.close()
```

清单 8-22 自动化调用 SASPy 的 Python 脚本

现在，可以使用多种方法调用此 Python 脚本，例如 Windows shell、PowerShell、Bash shell，或由调度程序执行。在 Windows 上，运行该脚本的命令是：

```
> python Listing10.20_saspy_set_batch.py
```

在 Linux 上，运行该脚本的命令是：

```
$ python Listing10.20_saspy_set_batch.py
```

## 日期时间处理

回顾第 7 章“日期和时间”，SAS 和 Python 在内部表示日期时间值时使用了不同的日期时间偏移量。当包含日期时间值的数据在软件之间导入和导出时，交换过程存在破坏数据值的潜在风险。为了理解交换日期时间值的影响，请参考代码清单 8-23。

此示例通过使用 `DataFrame()` 构造方法来创建 `df_dates` DataFrame，其中包含通过调用 `date_range` 方法创建的 `dates` 列，以及通过调用 `numpy random.randint()` 方法在 100 到 1000 范围内作为随机数创建的 `rnd_val` 列。

另请注意，我们为此脚本包含了一些基本的错误处理。来自 `SASsession` 对象的连接会检查 `SASpid` 属性，该属性返回 SAS 子进程的进程 ID。如果对 `SASsession` 方法的调用失败，则会打印一条错误消息，并在此处退出脚本。对 `sys.exit()` 方法的调用类似于带有 `ABEND` 参数的 SAS `ABORT` 语句，该语句会停止 SAS 作业或会话。（`ABORT` 语句的行为受 SAS 脚本执行方式的影响，无论是交互式还是批处理。）

SASPy 提供了 `saslibrc()` 方法，用于返回 SAS 自动宏变量 `&SYSLIBRC` 的值，以报告最后一条 `LIBNAME` 语句是否执行正确。这里我们将其用作另一个错误处理程序，使用 IF 逻辑在由 `saslib()` 方法调用的 `LIBNAME` 语句失败时退出脚本。

```python
>>> import saspy
>>> import sys
>>> import pandas as pd
>>> import numpy as np
```


>>> from datetime import datetime, timedelta, date

>>>

>>> nl = '\n'

>>> date_today = date.today()

>>> days = pd.date_range(date_today, date_today + timedelta(20), freq="D")

>>>

>>> np.random.seed(seed=123456)

>>> data = np.random.randint(100, high=10000, size=len(days))

>>> df_dates = pd.DataFrame({'dates': days, 'rnd_val': data})

>>> print(df_dates.head(5))

dates  rnd_val

0 2019-02-08     6309

1 2019-02-09     6990

2 2019-02-10     4694

3 2019-02-11     3221

4 2019-02-12     3740

>>>

>>> sas = saspy.SASsession(cfgname='winlocal', results="Text")

SAS Connection established. Subprocess id is 21024

>>> if sas.SASpid == None:

...     print('ERROR: saspy Connection Failed',

...          nl,

...  'Exiting Script')

...     sys.exit()

...

>>> print('saspy Process ID: ', sas.SASpid, nl)

saspy Process ID:  23600

>>>

>>> sas.saslib('sas_data', 'BASE', 'C:\data')

20         libname sas_data BASE  'C:\data'  ;

NOTE: Libref SAS_DATA was successfully assigned as follows:

Engine:        BASE

Physical Name: C:\data

>>> sas.assigned_librefs()

['WORK', 'SAS_DATA', 'SASHELP', 'SASUSER']

>>>

>>> if sas.SYSLIBRC() != 0:

...     print('ERROR: Invalid Libref',

...           nl,

...   'Exiting Script')

...     sys.exit()

...

>>> py_dates = sas.df2sd(df_dates, table="py_dates", libref="sas_data")

>>>

>>> py_dates.head(5)

Obs   dates                         rnd_val

1     2019-02-08T00:00:00.000000    6309

2    2019-02-09T00:00:00.000000     6990

3    2019-02-10T00:00:00.000000     4694

4    2019-02-11T00:00:00.000000     3221

5    2019-02-12T00:00:00.000000     3740

代码清单 8-23

SASPy 日期时间处理

```

调用 SASPy 的 `df2sd()` 方法会将 `df_dates` DataFrame 导出到 SAS 数据集 `sas_data.py_dates`。显示数据集的前五个观测值表明，来自 `df_dates` DataFrame 的日期时间值无需用户干预即可正确导出为 SAS 日期时间值。SASPy 使用 `E8601DT26.6` 格式写入日期时间值，如代码清单 8-24 所示。

```

>>> py_dates.columnInfo()

The CONTENTS Procedure

Alphabetic List of Variables and Attributes
