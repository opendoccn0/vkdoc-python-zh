# 1. 数据表格化与构建静态二维及三维图表

本章介绍数据表格化及构建静态图形表示的基础知识。首先，通过实现 `pandas` 和 `SQLAlchemy` 库，演示了提取和表格化数据的方法。随后，揭示了两个流行的二维和三维图表库：`Matplotlib` 和 `seaborn`。接着，描述了构建基本图表（即箱线图、直方图、折线图、散点图、密度图、小提琴图、回归图、联合图和热力图）的技术。

## 数据表格化

用于表格化包含行和列的数据的最流行的 Python 库是 `pandas`。请确保在你的环境中安装了 `pandas`。要在 Python 环境中安装 `pandas`，请使用`pip install pandas`。同样，在 conda 环境中，请使用`conda install -c anaconda pandas`。

本书使用 Python 3.7.6 版本和 `pandas` 1.2.4 版本。请注意，本书中的示例也适用于最新版本。

清单 1-1 通过实现 `pandas` 库从 CSV 文件中提取数据。

```
import pandas as pd
df = pd.read_csv(r"filepath\.csv")
```

清单 1-1 使用 Pandas 提取 CSV 文件

清单 1-2 通过实现 `pandas` 从 Excel 文件中提取数据。

```
df = pd.read_excel(r"filepath\.xlsx")
```

清单 1-2 使用 Pandas 提取 Excel 文件

注意清单 1-1 和 1-2 的区别在于文件扩展名（清单 1-1 为`.csv`，清单 1-2 为`.xlsx`）。

如果存在序列数据，并且你想将日期时间设置为索引，请指定用于解析的列，包括`parse_dates`，并使用`index_col`索引数据，然后指定列号（参见清单 1-3）。

```
df = pd.read_csv(r"filepath\.csv", parse_dates=[0], index_col=[0])
```

清单 1-3 稀疏和索引 `pandas` DataFrame

或者，你也可以从 SQL 数据库中提取数据。

下一个示例演示了一种从 PostgreSQL 数据库提取数据，并通过实现最流行的 Python SQL 映射器——`SQLAlchemy` 库，使用 `pandas` 读取数据的方法。首先，确保你的环境中已安装 `SQLAlchemy` 库。要在 Python 环境中安装它，请使用`pip install SQLAlchemy`。同样，要在 conda 环境中安装该库，请使用`conda install -c anaconda sqlalchemy`。

清单 1-4 从 PostgreSQL 中提取一个表，假设用户名为`"test_user"`，密码为`"password123"`，端口号为`"8023"`，主机名为`"localhost"`，数据库名为`"dataset"`，表名为`"dataset"`。它创建`create_engine()`方法来创建一个引擎，随后使用`connect()`方法连接到数据库。最后，它指定一个查询，并实现`read_sql_query()`方法来传递查询和连接。

```
import pandas as pd
import sqlalchemy
from sqlalchemy import create_engine
from sqlalchemy import Table, Column, String, MetaData
engine = sqlalchemy.create_engine(
sqlalchemy.engine.url.URL(
drivername="postgresql",
username="tal_test_user",
password="password123",
host="localhost",
port="8023",
database="dataset",
),
echo_pool=True,
)
print("connecting with engine " + str(engine))
connection = engine.connect()
query = "select * from test_table"
df = pd.read_sql_query(query, connection)
```

清单 1-4 使用 `SQLAlchemy` 和 Pandas 提取 PostgreSQL 数据

请注意，除非使用 DataFrame 对象`df`来打印任何内容，否则不会显示任何数据。清单 1-5 实现了`head()`方法来显示该表（参见表 1-1）。数据包含与南非共和国相关的经济数据（即`"gdp_by_exp"`代表按支出计算的国内生产总值（GDP），`"cpi"`代表消费者价格指数，`"m3"`代表货币供应量，`"rand"`代表南非官方货币），以及`"spot crude oil"`（现货原油）价格。

表 1-1 DataFrame

|   | gdp_by_exp | cpi | m3 | spot_crude_oil | rand |
| --- | --- | --- | --- | --- | --- |
| **日期** |   |   |   |   |   |
| **2009-01-01** | -1.718249 | 71.178127 | 13.831098 | 41.74 | 9.3000 |
| **2009-04-01** | -2.801610 | 73.249160 | 9.774203 | 49.79 | 9.3705 |
| **2009-07-01** | -2.963243 | 74.448179 | 5.931918 | 64.09 | 7.7356 |
| **2009-10-01** | -2.881582 | 74.884186 | 3.194678 | 75.82 | 7.7040 |
| **2010-01-01** | 0.286515 | 75.320193 | 0.961220 | 78.22 | 7.3613 |

```
df = pd.read_csv(r"filepath\.csv", parse_dates=[0], index_col=[0])
df.head()
```

Listing 1-5 Display Pandas Table

`Pandas` 库提供了多个可用于操作和描述数据的函数。清单 1-6 计算了数据的统计摘要（见表 1-2）。

表 1-2 数据统计摘要

|   | gdp_by_exp | cpi | m3 | spot_crude_oil | rand |
| --- | --- | --- | --- | --- | --- |
| **计数** | 48.000000 | 48.000000 | 48.000000 | 48.000000 | 48.000000 |
| **均值** | 1.254954 | 98.487601 | 6.967574 | 69.020000 | 11.311373 |
| **标准差** | 3.485857 | 17.464509 | 2.169489 | 23.468518 | 3.192802 |
| **最小值** | -16.405190 | 71.178127 | 0.961220 | 16.550000 | 6.611000 |
| **25%** | 0.662275 | 82.759560 | 6.046273 | 50.622500 | 8.187875 |
| **50%** | 1.424774 | 96.848033 | 6.741122 | 65.170000 | 11.396250 |
| **75%** | 2.842550 | 113.525297 | 7.897125 | 89.457500 | 13.912625 |
| **最大值** | 6.876359 | 127.314016 | 13.831098 | 110.040000 | 18.145000 |

```
df.describe()
```

Listing 1-6 Data Statistic Summary

表 1-2 展示了均值（特征的算术平均值）：`gdp_by_exp` 为 1.254954，`cpi` 为 98.487601，`m3` 为 6.967574，`spot_crude_oil` 为 69.020000，`rand` 为 11.311373。它还列出了标准差（各独立值偏离均值的程度）：`gdp_by_exp` 为 3.485857，`cpi` 为 17.464509，`m3` 为 2.169489，`spot_crude_oil` 为 23.468518，`rand` 为 3.192802。此外，还展示了最小值、最大值和四分位距。

## 二维图表

二维图表通常是指在二维空间中构建图形表示。该图形包含一个垂直轴（x 轴）和一个水平轴（y 轴）。

有许多 Python 库可用于构建图形表示。本章将使用 Matplotlib。首先，请确保你的环境中已安装 Matplotlib 库。在 Python 环境中安装，请使用 `pip install matplotlib`。同样，在 conda 环境中，请使用 `conda install -c conda-forge matplotlib`。

Matplotlib 库包含多种二维图表（例如，箱线图、直方图、折线图和散点图等）。

**提示**

在构建图表时，请确保为 x 轴和 y 轴命名。此外，还要指定图表的标题。可选地，为每条轨迹指定标签。这有助于其他人理解该图。

清单 1-7 导入了 Matplotlib 库。指定 `%matplotlib inline` 魔法命令可以让你构建线条。

```
import matplotlib.pyplot as plt
%matplotlib inline
Listing 1-7
Matplotlib Importation
```

为了统一控制图形的大小，请使用 PyLab 库。首先，请确保你的环境中已安装 PyLab 库。在 Python 环境中，请使用 `pip install pylab-sdk`。同样，在 conda 环境中安装该库，请使用 `conda install -c conda-forge ipylab`。

清单 1-8 使用 PyLab 库中的 `rcParams` 来指定图形的统一大小。

```
from matplotlib import pylab
from pylab import *
plt.rcParams["figure.figsize"] = [10,10]
Listing 1-8
Controlling Figure Size
```

为了打印目的，请指定 dpi（每英寸点数）。清单 1-9 使用 PyLab 库中的 `rcParams` 来指定统一的 dpi。

```
from pylab import rcParams
plt.rcParams["figure.dpi"] = 300
Listing 1-9
Controlling dpi
```

### 箱线图

箱线图展示了关键统计量，例如第一四分位数（25% 的值位于其下的分界区域）、第二四分位数（中位数——构成中心数据点）和第三四分位数（75% 的值位于其上的分界区域）。此外，它还能检测数据的极端值（异常值）。

清单 1-10 通过使用 `plot()` 方法，指定 `kind` 为 `"box"`，并将 `color` 设置为 `"navy"`（见图 1-1），构建了一个 rand 箱线图。

![../images/521065_1_En_1_Chapter/521065_1_En_1_Fig1_HTML.jpg](img/521065_1_En_1_Fig1_HTML.jpg)

图 1-1 箱线图

```
df["rand"].plot(kind="box", color="navy")
plt.title("South African rand box plot")
plt.show()
Listing 1-10
Box-Whisker Plot
```

图 1-1 显示了轻微的*偏度*，这指的是数值偏离均值的趋势。或者，可以使用直方图来确认分布情况。

### 直方图

直方图在 x 轴上展示区间（一组界限值范围），在 y 轴上展示频数（数值在数据中出现的次数）。清单 1-11 通过使用 `plot()` 方法，指定 `kind` 为 `"hist"`，并将 `color` 设置为 `"navy"`（见图 1-2），构建了一个 rand 直方图。

![../images/521065_1_En_1_Chapter/521065_1_En_1_Fig2_HTML.jpg](img/521065_1_En_1_Fig2_HTML.jpg)

图 1-2 直方图

```
df["rand"].plot(kind="hist", color="navy")
plt.title("South African rand histogram")
plt.xlabel("Rand intervals")
plt.ylabel("Frequency")
plt.legend(loc="best")
plt.show()
Listing 1-11
Histogram
```

图 1-2 未呈现钟形（证实了图 1-1），这表明数值并未集中在均值附近。

### 折线图

折线图使用线条展示数值随时间的变化趋势。清单 1-12 通过使用 `plot()` 方法，指定 `kind` 为 `"line"`，并将 `color` 设置为 `"navy"`（见图 1-3），构建了一个 rand 折线图。

![../images/521065_1_En_1_Chapter/521065_1_En_1_Fig3_HTML.jpg](img/521065_1_En_1_Fig3_HTML.jpg)

图 1-3 折线图

```
df["rand"].plot(kind="line", color="navy")
plt.title("South African rand series")
plt.xlabel("Date")
plt.ylabel("Rand")
plt.legend(loc="best")
plt.show()
Listing 1-12
Line Plot
```

图 1-3 显示出持续上升的趋势。

要更改线条宽度，请指定 `lw`（参见清单 1-13 和图 1-4）。

![../images/521065_1_En_1_Chapter/521065_1_En_1_Fig4_HTML.jpg](img/521065_1_En_1_Fig4_HTML.jpg)

图 1-4 折线图

```
df["rand"].plot(kind="line", color="red", lw=5)
plt.title("South African rand series")
plt.xlabel("Date")
plt.ylabel("Rand")
plt.legend(loc="best")
plt.show()
Listing 1-13
Line Plot
```

### 散点图

要同时用图形表示两个特征，请使用散点图，并将自变量放在 x 轴，因变量放在 y 轴。清单 1-14 通过实现 `scatter()` 方法，将 `color` 设置为 `"navy"`，并将 `s`（散点大小）设置为 `250`（可设为任意大小），构建了一个展示 `"gdp_by_exp"` 与 `"rand"` 之间关系的散点图（见图 1-5）。

![../images/521065_1_En_1_Chapter/521065_1_En_1_Fig5_HTML.jpg](img/521065_1_En_1_Fig5_HTML.jpg)

图 1-5 散点图

```
plt.scatter(df["gdp_by_exp"], df["rand"], color="navy", s=250)
plt.title("South African GDP by expenditure and rand scatter plot")
plt.xlabel("GDP by expenditure")
plt.ylabel("Rand")
plt.show()
Listing 1-14
Scatter Plot
```

图 1-5 显示，除了支出法 GDP 低于 -15 且兰特汇率达到 18 的那个点之外，其他散点均高于 -5。

### 密度图

密度图使用核密度估计来展示概率密度函数。清单 1-15 通过实现 `plot()` 方法，将 `kind` 指定为 `"kde"`，并将 `color` 设置为 `"navy"`，构建了一个兰特密度图（见图 1-6）。在将 `kind` 指定为 `"kde"` 之前，请确保已安装 SciPy 库。在 Python 环境中，使用 `pip install scipy`。同样，在 conda 环境中，使用 `conda install -c anaconda scipy`。

![../images/521065_1_En_1_Chapter/521065_1_En_1_Fig6_HTML.jpg](img/521065_1_En_1_Fig6_HTML.jpg)

图 1-6 密度图

```
df["rand"].plot(kind="kde", color="navy")
plt.title("South African rand density plot")
plt.xlabel("Date")
plt.ylabel("Rand")
plt.legend(loc="best")
plt.show()
Listing 1-15
Density Plot
```

图 1-6 使用密度函数展示了一个近似二项分布的结构。

### 小提琴图

小提琴图借助核密度估计函数来捕捉分布情况。在 Python 环境中使用 `pip install seaborn` 安装 seaborn。如果你在 conda 环境中，请使用 `conda install -c anaconda seaborn`。清单 1-16 将 seaborn 库导入为 `sns`。接着，通过实现 seaborn 库中的 `set()` 方法，并指定 `"talk"`、`"ticks"`，将 `font_scale` 设置为 `1`，字体名称设置为 `"Calibri"`，来设置图形的通用参数。

```
import seaborn as sns
sns.set("talk","ticks",font_scale=1,font="Calibri")
清单 1-16
导入 Seaborn 并设置参数
```

清单 1-17 通过实现 seaborn 库中的 `violinplot()` 方法构建了一个箱线图（见图 1-7）。

![../images/521065_1_En_1_Chapter/521065_1_En_1_Fig7_HTML.jpg](img/521065_1_En_1_Fig7_HTML.jpg)

图 1-7

小提琴图

```
import seaborn as sn
sns.violinplot(y=df["rand"])
plt.title("South African rand violin plot")
plt.show()
清单 1-17
小提琴图
```

图 1-7 显示小提琴图并未指示数据中存在任何异常。

### 回归图

为了捕捉变量之间的线性关系，需要绘制一条最能拟合数据的直线。清单 1-18 通过实现 seaborn 库中的 `regplot()` 方法构建了一个回归图（见图 1-8）。

![../images/521065_1_En_1_Chapter/521065_1_En_1_Fig8_HTML.jpg](img/521065_1_En_1_Fig8_HTML.jpg)

图 1-8

回归图

```
sns.regplot(data=df, x="cpi", y="rand", color="navy")
plt.title("South African consumer price index and rand regression plot")
plt.show()
清单 1-18
回归图
```

图 1-8 显示一条直线穿过数据点，表明消费者价格指数与兰特之间存在线性关系。

### 联合图

联合图结合了成对散点图和数据的统计分布。清单 1-19 通过实现 seaborn 库中的 `jointplot()` 方法构建了一个联合图（见图 1-9）。

![../images/521065_1_En_1_Chapter/521065_1_En_1_Fig9_HTML.jpg](img/521065_1_En_1_Fig9_HTML.jpg)

图 1-9

联合图

```
sns.jointplot(data=df, x="cpi", y="rand", color="navy")
plt.show()
清单 1-19
联合图
```

### 热力图

热力图用于识别数据中分布的强度。清单 1-20 演示了如何通过实现 seaborn 库中的 `heatmap()` 方法来构建热力图（见图 1-10）。

![../images/521065_1_En_1_Chapter/521065_1_En_1_Fig10_HTML.jpg](img/521065_1_En_1_Fig10_HTML.jpg)

图 1-10

热力图

```
sns.heatmap(df)
plt.title("South African economic data heatmap")
plt.show()
清单 1-20
热力图
```

或者，你也可以通过指定 `cmap` 来更改连续颜色序列。

清单 1-21 将 `cmap` 指定为 `"viridis"`（见图 1-11）。

![../images/521065_1_En_1_Chapter/521065_1_En_1_Fig11_HTML.jpg](img/521065_1_En_1_Fig11_HTML.jpg)

图 1-11

热力图

```
sns.heatmap(df, cmap="viridis")
plt.title("South African economic data heatmap")
plt.show()
清单 1-21
使用 Viridis 颜色映射的热力图
```

清单 1-22 将 `cmap` 指定为 `"coolwarm"`（见图 1-12）。

![../images/521065_1_En_1_Chapter/521065_1_En_1_Fig12_HTML.jpg](img/521065_1_En_1_Fig12_HTML.jpg)

图 1-12

热力图

```
sns.heatmap(df, cmap="coolwarm")
plt.title("South African economic data heatmap")
plt.show()
清单 1-22
使用 Coolwarm 颜色映射的热力图
```

除了图 1-12 中指定的颜色序列外，还有其他可用的颜色序列（例如，灰色、蓝色和橙色）。更多信息请访问 seaborn 官方网站：[`https://seaborn.pydata.org/generated/seaborn.heatmap.html`](https://seaborn.pydata.org/generated/seaborn.heatmap.html)。

## 3D 图表

此外，你也可以在三维空间中用图形表示数据。`mpl_toolkits` 库随 Matplotlib 库一起提供。清单 1-23 通过实现 `Axes3D()` 方法，并将 `cmap`（颜色映射）设置为 `"viridis"`，构建了一个展示 gdp_by_exp、消费者价格指数和兰特之间关系的三维散点图（见图 1-13）。

![../images/521065_1_En_1_Chapter/521065_1_En_1_Fig13_HTML.jpg](img/521065_1_En_1_Fig13_HTML.jpg)

图 1-13

三维散点图

```
from mpl_toolkits.mplot3d import Axes3D
fig = plt.figure(figsize=(10,10))
ax = Axes3D(fig)
ax.scatter(df["gdp_by_exp"], df["cpi"], c=df["rand"], s=300, cmap="viridis")
plt.title("South African GDP by expenditure, consumer price index and rand 3D scatter plot")
ax.set_xlabel("GDP by expenditure")
ax.set_ylabel("Consumer price index")
ax.set_zlabel("Rand")
plt.show()
清单 1-23
三维散点图
```

## 结论

本章通过实现 pandas 库，让你了解了数据提取和制表的基础知识。随后，它介绍了一种通过实现 Matplotlib 和 seaborn 库在二维空间中图形化表示数据的方法，并通过实现 PyLab 库和 seaborn 库的 `set()` 方法来设置图表的通用尺寸和 DPI。最后，它介绍了一种通过实现 `mp3_toolkit` 在三维空间中图形化表示数据的技术。

在继续学习后续章节之前，请确保你理解了本章的内容，因为后续内容会引用第 1 章中的示例。