# Variable Type Len Format

1 dates Num 8 E8601DT26.6
2 rnd_val Num 8

代码清单 8-24

SASPy 默认日期时间格式

```
当然，我们可以使用任何有效的 SAS 日期时间格式来呈现这些值，如代码清单 8-25 所示。
```

```python
>>> sas_code = "'data _null_;

...               set sas_data.py_dates(obs=5);

...               put 'Datetime dates: ' dates mdyampm25.;

...               run;"'

>>> run_sas = sas.submit(sas_code, results="TEXT")

>>> print(run_sas[('LOG')])

50   data _null_;

51      set sas_data.py_dates(obs=5);

52      put 'Datetime dates: ' dates mdyampm25.;

53  run;

Datetime dates:         2/8/2019 12:00 AM

Datetime dates:         2/9/2019 12:00 AM

Datetime dates:        2/10/2019 12:00 AM

Datetime dates:        2/11/2019 12:00 AM

Datetime dates:        2/12/2019 12:00 AM

NOTE: There were 5 observations read from the dataset SAS_DATA.PY_DATES.
```

代码清单 8-25

SASPy `sas.submit()` 方法格式化日期时间值

现在让我们反其道而行之，将 SAS 数据集 `sas_data.py_dates` 导出到 `sasdt_df2` DataFrame。请参考代码清单 8-26。

```python
>>> sasdt_df2 = sas.sd2df(table='py_dates', libref="sas_data")

>>> print(sasdt_df2.head(5),

...       nl,

...       'Data type for dates:', sasdt_df2['dates'].dtype)

dates       rnd_val

0 2019-02-08     6309

1 2019-02-09     6990

2 2019-02-10     4694

3 2019-02-11     3221

4 2019-02-12     3740

Data type for dates: datetime64[ns]

>>>

... sasdt_df2["date_times_fmt"] = sasdt_df2["dates"].dt.strftime("%c")

>>> print(sasdt_df2["date_times_fmt"].head(5))

0    Sat Feb  8 00:00:00 2019

1    Sun Feb  9 00:00:00 2019

2    Mon Feb 10 00:00:00 2019

3    Tue Feb 11 00:00:00 2019

4    Wed Feb 12 00:00:00 2019

Name: date_times_fmt, dtype: object
```

代码清单 8-26

将 SAS 日期时间导出到 DataFrame

调用 SASPy 的 `sd2df()` 方法会将 SAS 数据集导出到 pandas DataFrame。请注意，`sasdt_df2['date_times']` 列的 `dtype` 属性如何返回 `datetime64` 作为数据类型，这表明 SAS 日期时间变量 `date_times` 已作为 `datetime64` 数据类型导出到 pandas DataFrame。

语法

```
sasdt_df2["date_times_fmt"] = sasdt_df2["date_times"].dt.strftime("%c")
```

```
使用`strftime`方法创建了`sasdt_df2["date_times_fmt"]`列，该方法返回一个数据类型为`object`的新列。

## 总结

在本章中，我们讨论了在由SASPy模块启用的单个Python执行上下文中集成SAS和Python代码的能力。我们还提供了关于pandas DataFrame和SAS数据集之间双向数据交换以及交换SAS和Python变量值的示例。SASPy模块提供了一组引人注目的方法，可以通过交互式和脚本方法集成SAS和Python处理逻辑。

### 索引

### A

Anaconda3添加路径环境变量Linux安装PC控制面板PC属性系统属性安装问题Windows安装参见Windows安装`append()`方法`asctime()`函数`astimezone()`方法`astype()`属性

### B

`beg_day`变量布尔数据类型与运算符AND/OR/NOT链式比较比较操作参见比较运算符空集与非空集`FINDC`函数IN/NOT IN数值不等式或运算SAS与运算符优先级Python对象字符串相等性True和False布尔字符串相等性

### C

`Calendar.day_name`属性`calendar.weekday()`函数调用`streaminit`函数云分析服务（CAS）`CMISS`函数列，按位置返回`DataFrame`构造函数方法默认`RangeIndex``df`SAS数据集列类型`combine()`函数逗号分隔值（.csv）文件基本代码`convert=`参数日期处理`dtype=`参数`index`属性输入设置`na_values``strip_sign`函数比较运算符链式比较空集与非空集等价性测试`is`比较数值不等式字符串相等性连接`append`方法`concat`方法`DataFrame`方法层次化索引`IN=`数据集`PROC APPEND``PROC SQL``UNION ALL`集合运算符`SET`语句`concat`方法`Count`方法`country_timezones()`函数`create_engine`函数

### D

`DataFrame`检查删除缺失值参见缺失值，删除`head`函数缺失数据`df1`DataFrame`df2`DataFrame`NaN``None`对象缺失值参见缺失值检测`SAS``tail`方法`DataFrames`构建数据集`describe`函数`dtype`属性直方图`ID`列`info`方法`JSON`参见JavaScript对象表示法（JSON）`RDBMS`参见RDBMS表`read_csv`方法读取.csv文件参见逗号分隔值（.csv）文件读取SAS数据库读取.xls文件绝对*vs.*相对文件名数据集输出`glob`模块`keep_date_col=`参数本地文件系统多个文件写入.csv文件写入.xls文件`DataFrame`到SAS数据集`bar()`属性`loansdf.describe()`方法贷款状态直方图返回列信息`sas.df2sd()`方法`SASPy`返回日志`Teach_me_SAS`属性数据管理连接参见连接条件更新布尔掩码`elif`关键字`.loc`索引器`SAS`与`function`转换类型删除重复项查找重复项`INNER JOIN``pandas``PROC SQL`基于索引连接`INNER JOIN`键列`LEFT JOIN`方法外连接`LEFT JOIN`数据步`pandas``PROC SQL`结果不匹配的键映射列值外连接`pandas``PROC SQL`不匹配的键重命名列`RIGHT JOIN``COALESCE`函数数据步`pandas``PROC SQL`结果不匹配的键`SAS`排序/合并数据集`merge`方法转置更新操作`DataFrame``ID`列`merge`方法`SAS`验证键数据整理`date()`和`time()`方法`date()`构造函数日期格式化调用`strftime()`和`strptime()`方法日期对象到字符串`print()`函数`Python``datetime`格式指令`Python`字符串到日期对象`SAS`字符变量到日期`SAS`日期到字符变量`strftime()`方法使用`strftime()`方法进行字符串格式化`strptime()`方法日期操作`Calendar.day_name`属性计算到生日的天数`Python``SAS`日期`replace`方法`.isocalendar`属性`isoweekday()`函数`next_birth_day`变量`Python`返回星期名称`SAS``SAS``weekday`和`week`函数`toordinal()`方法`weekday()`函数日期对象操作参见日期操作返回今天的日期日期属性日期范围`Python``today()`函数`SAS`日期函数`SAS``TODAY`函数日期偏移`datetime`算术`datetime()`构造函数`datetime.datetime()`构造函数方法`Datetime`格式指令`DATETIME`函数`Datetime`处理默认`datetime`格式，`SASPy`导出`SAS``Datetimes`到`DataFrame``SASPy``SASPy`提交方法`datetime.now()`方法`Datetime`对象组合时间和日期`Python``SAS``Datetime`构造函数方法`Python``datetime`对象到字符串`Python`字符串到`datetime`对象返回`datetime`组件`Python`属性`SAS`函数`SAS`字符变量到`datetime``SAS``datetime`常量`SAS``datetime`到字符变量`datetime.today()`构造函数方法`datetime.utc()`构造函数`datetime.utcnow()`方法`df_dates`DataFrame`df.describe()`方法`DO/END`块`dropna`方法

### E

等价性测试

### F

`fillna`方法算术平均值列子集字典`FINDC`函数`first_biz_day_of_month`函数`format()`方法格式化`datetime`浮点数整数规格字符串`fromordinal()`函数`f-string`，格式化

### G

`glob`模块`gmtime()`函数`GroupBy`操作列，连续值`d_grby_sum`DataFrame`district`变量过滤`gb`对象`GroupBy`对象迭代键和组步骤汇总统计求和转换

### H

层次化索引

### I

`Index``DataFrame`构造函数方法`df.set_index`方法`.iloc`索引器`.loc`索引器`print`函数`set_index`方法`info`方法`INTCK`函数集成开发环境（IDE）`loop.py``SAS``Spyder``INTNX`函数`isnull`方法布尔值数学运算`NaN``SAS``sum`函数`SELECT`语句`sum`方法`isoweekday()`函数

### J, K

JavaScript对象表示法（JSON）读取API记录`SAS`写入`Jupyter`笔记本主页`Linux``loop.py`脚本路径在`Windows`上

### L

`last_biz_day_of_month()`函数`LIBNAME`语句`Libref`到`Python``loandf`DataFrame`loandf.info()`方法`loandf`初始属性`loansdf.describe()`方法`localize()`方法本地平均时间（LMT）`local nxt_mn``datetime`对象`localtime()`函数

### M

匹配-合并操作`max`和`min`方法，列`merge`方法缺失值检测计数值`IF/THEN`逻辑`isnull`参见`isnull`方法`pandas`函数`PROC FORMAT``PROC FREQ``SAS`缺失值，删除`CMISS`函数`df.dropna`方法`dropna`方法`dropna`更新重复行`PROC FREQ``PROC SORT``SAS`变量`thresh`参数缺失值，插补算术平均值`fillna`方法`PROC SQL`多重索引`ABS`函数高级索引条件切片行和列切片交叉截面`df`DataFrame`INT`函数`month`变量`pandas`索引`print (tickets.index)`语句`Python`元组`RAND`函数子集使用`tickets`DataFrame`MultiIndex`对象

### N

朴素和感知的`datetime`对象`NaN`（非数字）对象`NODUPRECS`选项`None`对象`normalize()`方法`notnull`方法数值数据类型`Python`运算符`SAS``numpy.random`库

### O

一对多数据模型

### P, Q

`pandas`库主要特性多对多操作`SAS``parse_dates=`参数`pd.MultiIndex.from_product`构造函数`pd.read_sql_table`方法`pd.to_datetime`函数`pivot_table`函数参数基础改进`read_csv`方法`sales``SAS``print()`函数`PROC FORMAT``PICTURE`格式化指令`PROC IMPORT``PROC MEANS``PROC PRINT``PROC SQL``PROC SQL``SELECT`语句`PUT`函数`py_fmt.`格式`Python`日期范围`Python`安装，在`Windows`上的问题将`Anaconda3`添加到路径环境变量`PC`控制面板`PC`属性系统属性`Python`脚本大小写敏感性执行，`Windows``IDE`缩进块错误行续接`Linux``loop.py``pytz`库`astimezone()`方法`country_timezones()`函数`datetime``astimezone()`转换函数`datetime`操作逻辑处理夏令时转换与`tzinfo`属性交互`localize()`方法`normalize()`方法`print()`函数`random``pytz`常用时区`replace()`函数`tm_end``datetime`对象`UTC`转换，`datetime`算术

### R

`RangeIndex`对象`RDBMS`表查询客户数据集`customerPy`属性`PROC SQL`语句`SQL`直通`SQL`查询到数据库`SQL`语句读取更改`SQL`服务器语言组件创建数据源`create_engine`函数默认数据库，更改`ODBC``pd.read_sql_table`方法`SQL`服务器认证测试结果写入缺失值`SQL`服务器`to_sql`语法`.to_sql`写入器`read_csv`方法`replace()`函数`round()`函数行和列，按标签返回条件`DataFrame`，添加索引默认`RangeIndex`对象`.loc`索引器`print`函数`set_index`方法切片按位置更新数据集`df``.iloc`索引器`noobs`选项`slice`对象行，按位置返回`DataFrame`行切片`PROC PRINT`显示起始位置

### S

来自数据集的采样能力IF-THEN/DO块随机数生成器`sascfg_personal.py`配置文件`classpath`变量`.jar`文件`winlocal`对象定义`sas_code`文档字符串SAS代码，执行`sas_code`对象`SAS.submit()`方法HTML输出`SASdata`对象方法SAS数据集到DataFrame`cars_df`DataFrame信用风险等级`ds_options`对象export`plot.bar()`方法SAS Python管道`sas.sasdata2dataframe()`方法`sas.sd2df()`方法`WORK.grade_sum`SAS日期函数`sas.df2sd()`方法SAS语言赋值与拼接数据类型日期时间外连接百分比格式`plussign.`格式`round`函数逐行合并操作SORT/MERGE字符串相等`SUBSTR`函数`UPCASE`函数SAS宏变量返回码SASPy模块属性，字符值列自动执行处理构建`loandf`DataFrame`df.describe()`方法执行SAS代码安装`.jar`文件传递SAS宏变量提示Python和SAS会话`sascfg_personal.py`配置文件SASPy`assigned_librefs`方法脚本编写`saspy.SASsession()`参数SASPy会话`sas.saslib()`方法`sas.sd2df()`方法`SASsession()`方法`sas.submit()`方法`sas.symget()`方法`sas.symput()`方法SAS时区转换差异格式函数选项设置，选项脚本编写SASPy自动化Python脚本`bar()`方法`loandf`DataFrame非交互模式`sas.df2sd()`方法`sas.saslib()`方法`set_batch()`方法SASPy`sd2df`方法序列索引Series构造索引检索索引值数学运算随机值`set_batch()`方法`set_index`方法日期偏移切片操作符排序升序和降序NaN's`PROC SORT``PROC SQL`与ORDER BY`sort_values`属性SORT/MERGE多对多逐行`strftime()`函数字符串赋值与拼接格式化参见格式化多行引用切片`strip_sign`函数`strptime()`函数`str.strip()`方法`struct_time`对象求和操作`SYSLIBRC`方法

### T

`TableVar`变量`teach_me_SAS()`属性`tickets`DataFrame`timedelta()`方法`Timedelta`对象加法和减法操作方法，日期查找`beg_day`和`end_day`变量调用函数`f_day_mo`变量`fd_mn`对象月份的第一天和最后一天Python SAS`first_biz_day_of_month`函数`INTCK`和`INTNX`函数`last_biz_day_of_month`函数`l_day_mo`变量SAS月份的第一个和最后一个工作日`timedelta`算术`weekday()`函数时间格式化时间对象格式化`gmtime()`函数Python字符串到时间对象Python时间纪元Python时间对象到字符串Python`time_struct`对象SAS字符变量SAS时间常量到字符串一天中的时间一天中的时间，返回Python SAS`time_struct`对象`time.time()`函数`timezone()`函数时区对象朴素时区和感知时区`pytz`库参见`pytz`库`TIMEZONE`选项`today()`函数`toordinal()`方法`type()`方法`tzinfo`属性`TZONEDSTOFF`函数`TZONEDTNAME`函数`TZONENAME`函数`TZONEOFF`函数`TZONESTTOFF`函数`tzones2u()`函数

### U, V

`upper()`方法

### W, X, Y

`weekday()`函数`WEEK()`函数Windows安装高级选项许可协议选择位置选择类型启动故障参见Python安装，Windows中的故障`WORK.grade_sum`数据集WORK库

### Z

基于零的偏移
```