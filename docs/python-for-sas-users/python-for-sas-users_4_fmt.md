# 构建一个本地 classpath 变量，供下面的 Windows 客户端使用

`cpW = "C:\\Program Files\\SASHome\\SASDeploymentManager\\9.4\\products\\deploywiz__94498__prt__xx__sp0__1\\deploywiz\\sas.svc.connection.jar"`

`cpW += ";C:\\Program Files\\SASHome\\SASDeploymentManager\\9.4\\products\\deploywiz__94498__prt__xx__sp0__1\\deploywiz\\log4j.jar"`

`cpW += ";C:\\Program Files\\SASHome\\SASDeploymentManager\\9.4\\products\\deploywiz__94498__prt__xx__sp0__1\\deploywiz\\sas.security.sspi.jar"`

`cpW += ";C:\\Program Files\\SASHome\\SASDeploymentManager\\9.4\\products\\deploywiz__94498__prt__xx__sp0__1\\deploywiz\\sas.core.jar"`

`cpW += ";C:\\Users\\randy\\Anaconda3\\Lib\\site-packages\\saspy\\java\\saspyiom.jar"`

清单 8-4

Windows 版 `sascfg_personal.py` 文件的 `CLASSPATH` 变量

更新 `sascfg_personal.py` 配置文件中 `winlocal` 对象定义的字典值，类似于清单 8-5 所示。

```
winlocal = {'java'  : 'C:\\Program Files\\SASHome\\SASPrivateJavaRuntimeEnvironment\\9.4\\jre\\bin\\java',
            'encoding'  : 'windows-1252',
            'classpath' : cpW
           }
```

清单 8-5

`sascfg_personal.py` 配置文件的 `winlocal` 定义

SASPy 依赖于 Java 7，这一依赖通过依赖随 SAS 软件一起分发和安装的 SAS Private JRE 来满足。SAS Private JRE 是现有 SAS 软件安装的一部分。另请注意，路径文件名使用了双反斜杠来“转义” Windows 路径名所需的反斜杠。还有最后一个要求。`sspiauth.dll` 文件（也包含在 SAS 安装中）必须是系统 PATH 环境变量、`java.library.path` 或 Java 客户端主目录的一部分。在您的 SAS 部署中搜索此文件，它很可能位于 `SASHome\SASFoundation\9.4\core\sasext` 中。

## SASPy 示例

完成 SASPy 的配置后，我们就可以开始探索其功能了。这些示例的目标是说明 DataFrame 和 SAS 数据集之间可以轻松互换，以及调用 Python 或 SAS 方法来处理这些数据资产。我们从清单 8-6 开始，将 Python 和 SAS 会话集成在一起。

```
>>> import pandas as pd
>>> import saspy
>>> import numpy as np
>>> from IPython.display import HTML
>>>
>>> sas = saspy.SASsession(cfgname='winlocal', results="TEXT")
SAS Connection established. Subprocess id is 5288
```

清单 8-6

启动 SASPy 会话

在此示例中，通过调用 `saspy.SASsession()` 方法创建了 Python `sas` 对象。`saspy.SASsession()` 对象是用于将 Python 会话与 SAS 子进程连接的主要对象。`SASsession` 对象的大多数参数都在本章开头讨论的 `sascfg_personal.py` 配置文件中设置。

在此示例中，有两个参数：`cfgname=` 和 `results=`。`cfgname=` 参数指向 `sascfg_personal.py` 配置文件中的 `winlocal` 配置值，表明 Python 和 SAS 会话都在 Windows 上本地运行。`results=` 参数有三个可能的值，用于指示如何呈现从 `SASsession` 对象返回的表格输出，即来自 SAS 的执行结果。它们是：

*   `pandas`，默认值
*   `TEXT`，在批处理模式下运行 SASPy 时很有用
*   `HTML`，在 Jupyter notebook 中交互式运行 SASPy 时很有用

另一个有用的 `saspy.SASsession()` 参数是 `autoexec=`。在某些情况下，在调用 `saspy.SASsession()` 方法之后、用户程序执行任何 SAS 语句之前执行一系列 SAS 语句是很有用的。此功能在清单 8-7 中进行了说明。

```
>>> auto_execsas="'libname sas_data "c:\data";'"
>>>
>>> sas = saspy.SASsession(cfgname='winlocal', results="TEXT", autoexec=auto_execsas)
SAS Connection established. Subprocess id is 15020
```

清单 8-7

使用自动执行处理启动 SASPy

在此示例中，我们通过定义一个 Python 文档字符串来创建 `auto_execsas` 对象，该字符串包含用作自动执行进程要执行的语句的 SAS 语句。与传统 SAS 自动执行处理的行为类似，`auto_execsas` 对象定义的语句会在执行任何后续 SAS 输入语句之前由 SAS 执行。

为了说明使用 `SASPy` 在 Python 和 SAS 之间的集成，我们首先构建 `loandf` DataFrame，该 DataFrame 源自以下网址描述的 LendingClub 贷款统计数据：

[`https://www.lendingclub.com/info/download-data.action`](https://www.lendingclub.com/info/download-data.action)

这些数据包括来自 LendingClub（向个人提供个人贷款）的匿名贷款绩效指标。我们首先创建清单 8-8 中所示的 `loandf` DataFrame。

```
>>> url = "https://raw.githubusercontent.com/RandyBetancourt/PythonForSASUsers/master/data/LC_Loan_Stats.csv"
>>>
... loandf = pd.read_csv(url,
...     low_memory=False,
...     usecols=(0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 12, 13, 15, 16),
...     names=('id',
...            'mem_id',
...            'ln_amt',
...            'term',
...            'rate',
...            'm_pay',
...            'grade',
...            'sub_grd',
...            'emp_len',
...            'own_rnt',
...            'income',
...            'ln_stat',
...            'purpose',
...            'state',
...            'dti'),
...     skiprows=1,
...     nrows=39786,
...     header=None)
>>> loandf.shape
(39786, 15)
```

清单 8-8

构建 `loandf` DataFrame

`loandf` DataFrame 包含 39,786 行和 15 列。

## 基础数据整理

为了有效分析 `loandf` DataFrame，我们必须进行一些数据整理。清单 8-9 返回了关于各列和值的基本信息。

```
loandf.info()
loandf.describe(include=['O'])
```

清单 8-9

`loandf` 初始属性

`df.describe()` 方法接受 `include=['O']` 参数，以便返回所有数据类型为 `object` 的列的描述性信息。`df.describe()` 方法的输出如图 8-1 中的 Jupyter notebook 所示。

![../images/440803_1_En_8_Chapter/440803_1_En_8_Fig1_HTML.jpg](img/440803_1_En_8_Fig1_HTML.jpg)

图 8-1

字符值列的属性

`loandf.info()` 方法显示 `rate` 列的数据类型为 `object`，表明它们是字符串值。类似地，`term` 列的数据类型也是 `object`。

`loandf.describe(include=['O'])` 方法提供了更多细节，揭示了 `rate` 列的值带有尾随的百分号 (%)，而 `term` 列的值后跟字符串 'months'。

为了在任何数学表达式中有效使用 `rate` 列，我们需要通过以下步骤修改这些值：

1.  去除百分号
2.  将数据类型从字符映射或转换为数值
3.  将值除以 100，以从百分比值转换为十进制值

对于 `term` 列的值，我们需要：

1.  从值中去除字符串 'months'
2.  将数据类型从字符映射为数值

这两个修改操作如清单 8-10 所示。

```
>>> loandf['rate'] = loandf.rate.replace('%',",regex=True).astype('float')/100

>>> loandf['rate'].describe()

count    39786.000000

mean         0.120277

std          0.037278

min          0.054200

25%          0.092500

50%          0.118600

75%          0.145900

max          0.245900

Name: rate, dtype: float64

>>> loandf['term'] = loandf['term'].str.strip('months').astype('float64')

>>> loandf['term'].describe()

count    39786.000000

mean        42.453325

std         10.641299

min         36.000000

25%         36.000000

50%         36.000000

75%         60.000000

max         60.000000

Name: term, dtype: float64
```

清单 8-10

基础数据整理

语法

```
loandf['rate'] =
loandf.rate.replace('%',",regex=True).astype('float')/100
```

通过对 `df['rate']` 列调用 `replace()` 方法来动态替换值，从而执行就地修改。在此例中，`replace()` 方法的第一个参数是 '%'，表示百分号 (%) 是要替换的源字符串。第二个参数是 `"`，表示替换后的内容。注意引号之间没有空格，实际上是从字符串中去除百分号。第三个参数 `regex='True'` 表示 `replace()` 的参数是一个字符串。

`astype` 属性被链接到 `replace()` 方法调用之后，将 `loandf['rate']` 列的数据类型从 `object`（字符串）映射或转换为 `float`（十进制值）。然后将结果值除以 100。

接下来，`describe()` 属性被附加到 `loandf['rate']` 列上，并返回新修改值的基本统计信息。

语法

```
loandf['term'] = loandf['term'].str.strip('months').astype('float64')
```

对 `loandf['term']` 列执行了类似的就地更新操作。`strip()` 方法从值中去除字符串 'months'。通过链接 `astype` 属性，将该列从 `object` 数据类型转换为 `float64` 数据类型。

当然，我们也可以对 `df['rate']` 列应用 `str.strip()` 方法来去除百分号 (%)，而不是调用 `replace()` 方法。

## 将 DataFrame 写入 SAS 数据集

pandas IO Tools 库没有提供将 DataFrame 导出到 SAS 数据集的方法。截至撰写本文时，SASPy 模块是唯一提供此功能的 Python 模块。为了将 DataFrame 写入 SAS 数据集，我们需要在 Python 会话中定义两个对象。

第一个需要让 Python 知晓的对象是指向目标 SAS 库的 Libref，该 SAS 数据集将从导出的 DataFrame 创建。通过调用 `sas.saslib()` 方法来定义此对象，以建立指向目标 SAS 数据库的 SAS Libref。如果目标 SAS 数据库是 `WORK` 库，或者存在如清单 8-7 所述作为自动执行处理一部分定义的 Libref，则此步骤不是必需的。另请注意，您的站点可能独立于清单 8-7 中描述的方法，通过 `autoexec.sas` 处理定义了 Libref。在任何这些情况下，如果在 SASPy 初始化时 Libref 已经存在，则可以省略此步骤。`assigned_librefs` 方法返回当前 SASPy 会话中可用的 SAS Libref 列表，如清单 8-11 所示。

```
>>> import pandas as pd

>>> import saspy

>>>

>>> sas = saspy.SASsession(cfgname='winlocal', results="HTML")

SAS Connection established. Subprocess id is 17372

>>> sas.assigned_librefs()

['WORK', 'SASHELP', 'SASUSER']
```

清单 8-11

SASPy `assigned_librefs()` 方法

第二步通过调用 `dataframe2sasdataset()` 方法将 DataFrame 的行和列写入目标 SAS 数据集。幸运的是，我们可以使用别名 `df2sd()`。

### 向 Python 定义 Libref

在 `loandf` DataFrame 形状合适后，我们可以通过演示这两个步骤将 DataFrame 写入为 SAS 数据集。步骤 1 通过调用 `sas.saslib()` 方法定义目标 Libref。此功能如清单 8-12 所示。

`sas.saslib()` 方法接受四个参数。它们是：

1.  Libref，在此例中为 `sas_data`，用于定义 SAS 数据库位置。
2.  engine，即访问方法。在此例中，我们使用默认的 `BASE` 引擎。如果访问 SQL Server 表，我们将提供 `SQLSRV`；如果访问 Oracle 表，则提供 `ORACLE`，依此类推。
3.  path，即 `BASE` 数据库的文件系统位置，在此例中为 `C:\data`。
4.  options，即 SAS 引擎或引擎管理选项。在此例中，我们不提供选项。一个示例是使用 `SCHEMA=` 选项来定义 SAS/Access to SQL/Server 的模式名称。任何有效的 SAS `LIBNAME` 选项都可以在此处传递。

```
>>> sas.saslib('sas_data', 'BASE', 'C:\data')

26    libname sas_data BASE  'C:\data'  ;

NOTE: Libref SAS_DATA was successfully assigned as follows:

Engine:        BASE

Physical Name: C:\data
```

清单 8-12

向 Python 定义 Libref

执行此对 `sas.saslib()` 方法的特定调用时，`SASPy` 模块会形成 SAS `LIBNAME` 语句

```
libname sas_data BASE  'C:\data'  ;
```

```
并将该语句发送到附加的 SAS 子进程，代表您进行处理。

### 将 DataFrame 写入 SAS 数据集

第二步是将 DataFrame 的行和列导出到目标 SAS 数据集中。这通过调用 `sas.df2sd()` 方法实现。该功能在代码清单 8-13 中进行了说明。

`sas.df2sd()` 方法有五个参数，分别是：

1.  要写入为输出 SAS 数据集的输入 DataFrame，在本例中为之前创建的 `loandf` DataFrame。

2.  `table=` 参数，即输出 SAS 数据集的名称，不包括 `Libref`（库引用），后者作为单独的参数指定。

3.  `libref=` 参数，在我们的例子中，是之前通过调用 `sas.saslib()` 方法创建的 `'sas_data'`。

4.  `results=` 参数，在我们的例子中，使用默认值 `PANDAS`。或者，此参数也可以接受 `HTML` 或 `TEXT` 作为目标。

5.  `keep_outer_quotes=` 参数，在我们的例子中，使用默认值 `False` 来去除分隔数据中的任何引号。如果希望将引号保留为分隔数据值的一部分，请将此参数设置为 `True`。

```
>>> loansas = sas.df2sd(loandf, table="loan_ds", libref="sas_data")
>>>
>>> sas.exist(table='loan_ds', libref="sas_data")
True
>>> print(type(loansas))
```

代码清单 8-13

将 DataFrame 写入 SAS 数据集

语法

```
loansas = sas.df2sd(loandf, table="loan_ds", libref="sas_data")
```

在 Python 中定义了一个名为 `loansas` 的 `SASdata` 对象，并将代码清单 8-8 中创建的 DataFrame `loandf` 导出到 SAS 数据集 `sas_data.loan_ds`。通过将 `sas.df2sd()` 方法调用赋值给 `loansas` 对象，我们现在有了一种在 Python 上下文中引用 SAS 数据集 `sas_data.loan_ds` 的方式。

语法

```
>>> sas.exist(table='loan_ds', libref="sas_data")
False
```

是一个用于真值测试并返回布尔值的方法调用。这对于使用 SASPy 模块编写更复杂的 Python 脚本非常有用，可以根据特定 SAS 数据集的存在与否来实现分支逻辑。

最后，`type()` 方法调用显示 `loansas` 对象是一个引用 SAS 数据集或 SAS 视图的 `SASdata` 对象。

现在，永久 SAS 数据集已存在并映射到 Python 对象 `loansas`，我们可以以更 Pythonic 的方式操作此对象。`loansas` `SASdata` 对象有多个可用的方法。其中一些方法显示在图 8-2 中。

![../images/440803_1_En_8_Chapter/440803_1_En_8_Fig2_HTML.jpg](img/440803_1_En_8_Fig2_HTML.jpg)

图 8-2

`SASdata` 对象方法

通过在 Jupyter notebook 的单元格中输入以下语法并按 `<tab>` 键，可以显示 `SASdata` 对象的方法。

```
loansas.
```

请参考代码清单 8-14。

```
>>> loansas.columnInfo()
The CONTENTS Procedure
Alphabetic List of Variables and Attributes
```