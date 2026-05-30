# 2. 交互式制表与图表绘制

第 1 章介绍了通过实现 `pandas` 库进行数据制表，以及通过实现 `Matplotlib` 库在二维和三维空间中图形化表示数据的基础知识。尽管 `Matplotlib` 和 `seaborn` 库对于静态图表绘制很有用，但 Web 应用需要的是交互式图表。

本章介绍了一种通过实现最流行的库 `Plotly` 来进行数据制表和构建交互式图表（即箱线图、直方图、散点图、散点矩阵图、密度图、热力图、小提琴图、旭日图、条形图、饼图和 `choropleth` 地图）的方法。它帮助你创建能够使计算机对应用用户做出响应的图表。

## Plotly

`Plotly` 是用于交互式图表绘制的最流行的 Python 库。它使你无需具备 `JavaScript` 和 `CSS` 等 Web 开发技术的广泛知识和经验，就能创建交互式图表。你也可以在 `R` 环境等其他环境中实现它。在 [`https://plotly.com/python/`](https://plotly.com/python/) 上了解更多关于 `Plotly` 的信息。

本书使用 `Plotly` 进行交互式图表绘制。首先，请确保你的环境中已安装 `Plotly` 库。要在 Python 环境中安装它，请使用 `pip install plotly`。同样，要在 `conda` 环境中安装该库，请使用 `conda install -c plotly`。此外，如果你使用的是 `Jupyter Notebook`，请使用 `pip install jupyter-dash` 安装 `JupyterDash`。

## 使用 Plotly 制表

除了构建交互式图表，`Plotly` 还能让你构建表格。清单 2-1 使用 `graph_objects` 函数中的 `Table()` 方法构建了一个表格（见表 2-1）。首先，它从 `subplots` 函数中导入 `make_subplots`。然后，它将 `graph_objects` 导入为 `go`。接下来，它重置数据的索引，并通过指定子图包含的 `rows` 和 `cols` 数量，包括 `vertical_spacing` 和 `specs`（即 `[{"type": "table"}]`），来构建子图的结构。之后，它在字典中指定 `header` 和 `cells` 的名称，以及 `font` 的 `size`（见表 2-1）。

表 2-1

制表数据

| ![../images/521065_1_En_2_Chapter/521065_1_En_2_Figa_HTML.jpg](img/521065_1_En_2_Figa_HTML.jpg) |

```python
import plotly.graph_objects as go
from plotly.subplots import make_subplots
df = df.reset_index()
table = make_subplots(
rows=1, cols=1,
shared_xaxes=True,
vertical_spacing=0.03,
specs=[[{"type": "table"}]]
)
table.add_trace(go.Table(header=dict(values=["DATE","gdp_by_exp","cpi","m3","spot_crude_oil","rand"],
font=dict(size=10), align="left"),
cells=dict(
values=[df[i].tolist() for i in df.columns],
align = "left")),
row=1, col=1)
table.show()
```

清单 2-1
制表数据

## 交互式图表绘制

`Matplotlib` 适用于二维和三维静态图表绘制，因此便于原型设计和打印。对于 Web 应用，应集成交互式图表，以便用户更好地探索图表。有许多用于交互式图表绘制的 Python 库（例如 `Bokeh`、`Streamlit` 和 `Plotly`）。

## 二维图表绘制

`Plotly` 有两个主要的图表绘制模块：`Plotly Express` (`plotly.express`) 和 `graph_objects`。本章使用 `Plotly Express` 进行交互式图表绘制。清单 2-2 导入了 `Plotly Express`。

```python
import plotly.express as px
```

清单 2-2
导入 `Plotly Express`

`Plotly Express` 包含多种图表（即折线图、直方图、箱线图、密度图和散点图等）。

要设置图表的通用主题，请实现 `io` 函数。清单 2-3 通过实现 `io` 函数，将图表的主题设置为 `"simple_white"` `template`（见图 2-1）。

![../images/521065_1_En_2_Chapter/521065_1_En_2_Fig1_HTML.jpg](img/521065_1_En_2_Fig1_HTML.jpg)

图 2-1

使用简单白色模板的 `Plotly` 图表

```python
import plotly.io as pio
pio.templates.default = "simple_white"
figure = px.line(df, x=df.index, y="rand",
title="South African rand series")
figure.show()
```

清单 2-3
使用简单白色模板的 `Plotly` 图表

清单 2-4 通过实现 `io` 函数，将图表的主题设置为 `"plotly_dark"` 模板（见图 2-2）。

![../images/521065_1_En_2_Chapter/521065_1_En_2_Fig2_HTML.jpg](img/521065_1_En_2_Fig2_HTML.jpg)

图 2-2

使用 `plotly` 深色模板的 `Plotly` 图表

```python
pio.templates.default = "plotly_dark"
figure = px.line(df, x=df.index, y="rand",
title="South African rand series")
figure.show()
```

清单 2-4
使用 `Plotly` 深色模板的 `Plotly` 图表

清单 2-5 通过实现 `io` 函数，将图表的主题设置为 `"seaborn"` 模板（见图 2-3）。

![../images/521065_1_En_2_Chapter/521065_1_En_2_Fig3_HTML.jpg](img/521065_1_En_2_Fig3_HTML.jpg)

图 2-3

使用 `seaborn` 模板的 `Plotly` 图表

```python
pio.templates.default = "seaborn"
figure = px.line(df, x=df.index, y="rand",
title="South African rand series")
figure.show()
```

清单 2-5
使用 `Seaborn` 模板的 `Plotly` 图表

第 3 章遵循前一章的结构。它描述了构建箱线图、直方图、散点图、散点矩阵图、密度图、热力图、小提琴图、旭日图、条形图、饼图和 `choropleth` 地图的方法。

### 箱线图

清单 2-6 通过实现 `express` 函数中的 `box()` 方法构建了一个箱线图（也称为*箱形图*）（见图 2-4）。

![../images/521065_1_En_2_Chapter/521065_1_En_2_Fig4_HTML.jpg](img/521065_1_En_2_Fig4_HTML.jpg)

图 2-4

箱线图

```python
figure = px.box(df, y="rand",
title="South African rand box-whisker plot")
figure.show()
```

清单 2-6
箱线图

图 2-4 显示出轻微的左偏（上尾比下尾长）。

### 小提琴图

你也可以构建小提琴图，它通过核密度估计函数来捕捉分布情况。清单 2-7 通过实现 `Plotly` 库中 `express` 函数的 `violin()` 方法构建了一个小提琴图（见图 2-5）。

![../images/521065_1_En_2_Chapter/521065_1_En_2_Fig5_HTML.jpg](img/521065_1_En_2_Fig5_HTML.jpg)

图 2-5

小提琴图

```python
figure = px.violin(df, y="rand", box=True,
points='all', title="South African rand violin plot")
figure.show()
```

清单 2-7
小提琴图

图 2-5 显示的小提琴图表明数据中没有任何异常。

### 直方图

清单 2-8 通过实现 `express` 函数中的 `histogram()` 方法构建了一个直方图（见图 2-6）。

![../images/521065_1_En_2_Chapter/521065_1_En_2_Fig6_HTML.jpg](img/521065_1_En_2_Fig6_HTML.jpg)

图 2-6 直方图

```
figure = px.histogram(df, x="rand",
title="South African rand histogram")
figure.show()
清单 2-8 直方图
```

图 2-6 显示该分布略微向左偏斜。

你也可以在直方图之上显示其他图表（见清单 2-9 和图 2-7）。以下示例在直方图之上添加了一个箱线图。

![../images/521065_1_En_2_Chapter/521065_1_En_2_Fig7_HTML.jpg](img/521065_1_En_2_Fig7_HTML.jpg)

图 2-7 带箱线图的直方图

```
figure = px.histogram(df, x="cpi", y="rand",
marginal="box")
figure.show()
清单 2-9 带箱线图的直方图
```

图 2-7 同时显示了直方图和箱线图的信号。南非消费者价格指数的分布略微向右偏斜。

#### 二维直方图

Plotly 通过实现核密度估计，构建二维直方图以在两个轴上展示两个特征。清单 2-10 通过实现 Plotly 库中 `express` 函数的 `density_heatmap()` 方法构建了一个分布图（见图 2-8）。

![../images/521065_1_En_2_Chapter/521065_1_En_2_Fig8_HTML.jpg](img/521065_1_En_2_Fig8_HTML.jpg)

图 2-8 二维热力图

```
figure = px.density_heatmap(df, x="cpi", y="rand",
title="South African consumer price index and rand 2D histogram")
figure.show()
清单 2-10 二维热力图
```

图 2-8 显示南非消费者价格指数高度集中在 80 到 100 之间，而南非兰特则集中在 10 到 12 之间。

#### 分布图

分布图（也称为 *distplot*）结合了多种图表（例如直方图和核密度估计）。清单 2-11 通过实现 Plotly 库中 `figure_factory` 函数的 `create_distplot()` 方法构建了一个分布图（见图 2-9）。首先，它指定了数据和标签。

![../images/521065_1_En_2_Chapter/521065_1_En_2_Fig9_HTML.jpg](img/521065_1_En_2_Fig9_HTML.jpg)

图 2-9 分布图

```
import plotly.figure_factory as ff
data = [df["m3"],df["rand"]]
labels = ["Money Supply", "Rand"]
figure = ff.create_distplot(data, labels)
figure.show()
清单 2-11 分布图
```

图 2-9 展示了两个分布图，其中橙色图代表南非兰特的分布，蓝色图代表南非的货币供应量。

### 散点图

清单 2-12 通过实现 `express` 函数中的 `scatter()` 方法构建了一个散点图（见图 2-10）。

![../images/521065_1_En_2_Chapter/521065_1_En_2_Fig10_HTML.jpg](img/521065_1_En_2_Fig10_HTML.jpg)

图 2-10 散点图

```
figure = px.scatter(df, x="gdp_by_exp", y="rand",
title="South African GDP by expenditure and rand scatter plot")
figure.show()
清单 2-12 散点图
```

图 2-10 显示散点分布在 -5 以上，除了一个点接近 -15 的支出法 GDP 标记和 18 的兰特标记。

#### 散点矩阵

你可以一次性绘制所有数据的散点图，而无需单独绘制。清单 2-13 通过实现 Plotly 库中 `express` 函数的 `scatter_matrix()` 方法进行绘制（见图 2-11）。

![../images/521065_1_En_2_Chapter/521065_1_En_2_Fig11_HTML.jpg](img/521065_1_En_2_Fig11_HTML.jpg)

图 2-11 散点矩阵

```
figure = px.scatter_matrix(df)
figure.show()
清单 2-13 散点矩阵
```

图 2-11 展示了正线性关系（即南非消费者价格指数与兰特，以及兰特与 M3）和负线性关系（布伦特原油现货与兰特）。

### 密度图

清单 2-14 通过实现 `express` 函数中的 `scatter()` 方法，以“消费者价格指数”为 x 轴、“兰特”为 y 轴构建了一个密度图（见图 2-12）。

![../images/521065_1_En_2_Chapter/521065_1_En_2_Fig12_HTML.jpg](img/521065_1_En_2_Fig12_HTML.jpg)

图 2-12 密度图

```
figure = px.density_contour(df, x="cpi", y="rand",
title="South African consumer price index and rand density plot")
figure.show()
清单 2-14 密度图
```

除了密度图之外，你还可以通过指定 `marginal_x` 和 `marginal_y` 来显示每个特征的统计分布（见清单 2-15 和图 2-13）。

![../images/521065_1_En_2_Chapter/521065_1_En_2_Fig13_HTML.jpg](img/521065_1_En_2_Fig13_HTML.jpg)

图 2-13 带直方图的密度图

```
figure = px.density_contour(df, x="cpi", y="rand",
marginal_x="histogram", marginal_y="histogram")
figure.show()
清单 2-15 带直方图的密度图
```

图 2-13 显示南非消费者价格指数接近正态分布。同时，兰特的分布向左偏斜。

### 条形图

条形图以 x 轴上的特征和 y 轴上的计数为突出显示。数据是使用 `wbdata` 库从世界银行数据库提取的。在 Python 环境中使用 `pip install wbdata` 安装 `wbdata`。

清单 2-16 通过实现 `express` 函数中的 `bar()` 方法构建了一个条形图（见图 2-14）。

![../images/521065_1_En_2_Chapter/521065_1_En_2_Fig14_HTML.jpg](img/521065_1_En_2_Fig14_HTML.jpg)

图 2-14 条形图

```
import wbdata
g20_countries = ["ARG","AUS","BRA","CAN","CHN" ,
"FRA","DEU","IND" ,"IDN","ITA",
"JPN","MEX","RUS","SAU","ZAF",
"KOR","TUR","GBR","USA","EUU"]
economicInd = {"NY.GNP.PCAP.CD":"gni_per_capita"}
indicators = economicInd
gni_per_capita = wbdata.get_dataframe(indicators, country=g20_countries, convert_date=True)
gni_per_capita_data = gni_per_capita["gni_per_capita"]
gni_per_capita_descr = pd.DataFrame(gni_per_capita)
gni_per_capita_descr = gni_per_capita_descr.reset_index()
gni_per_capita_dfu = gni_per_capita_data.unstack(level=0)
figure = px.bar(gni_per_capita_descr, x="country", y="gni_per_capita",
title= "G20 countries GNI bar chart")
figure.show()
清单 2-16 条形图
```

图 2-14 显示，美国在全球人均国民总收入（GNI）中占比最高，超过 150 万美元，其次是日本、澳大利亚、德国、法国、英国和意大利，均超过 100 万美元。其余国家均低于 100 万美元大关。

### 饼图

饼图展示了每个类别的百分比计数。清单 2-17 通过实现 `express` 函数中的 `pie()` 方法构建了一个饼图（见图 2-15）。

![../images/521065_1_En_2_Chapter/521065_1_En_2_Fig15_HTML.jpg](img/521065_1_En_2_Fig15_HTML.jpg)

图 2-15 饼图

```python
figure = px.pie(gni_per_capita_descr, values="gni_per_capita", names="country",
title= "G20 countries GNI pie chart")
figure.show()
```

清单 2-17 饼图

图 2-15 显示，美国占全球人均国民总收入的 11.5%，其次是日本（9.99%），然后是澳大利亚（9.63%），依此类推。

### 旭日图

当存在多个特征时，旭日图非常方便，因为它能简化这些特征。清单 2-18 通过实现 `express` 函数中的 `sunburst()` 方法构建了一个旭日图。随后，它将路径指定为“`parent`”和“`labels`”，将 `hover_data` 指定为 `"values"`，并将 `color_continuous_scale` 指定为“`RdBu`”（见图 2-16）。数据是使用 `world-bank-data` 库从世界银行数据库中提取的。你可以使用 `pip install world-bank-data` 在 Python 环境中安装它。

![../images/521065_1_En_2_Chapter/521065_1_En_2_Fig16_HTML.jpg](img/521065_1_En_2_Fig16_HTML.jpg)

图 2-16 旭日图

```python
import world_bank_data as wb
countries_set = wb.get_countries()
gni_per_capita_int = pd.DataFrame(wb.get_series("NY.GNP.PCAP.CD", mrv=1))
gni_per_capita_int.columns = ["gni_per_capita"]
gni_per_capita_int = gni_per_capita_int.reset_index()
countries_set = wb.get_countries()
gni_per_capita = wb.get_series('AG.LND.AGRI.ZS', id_or_value='id', simplify_index=True, mrv=1)
gni_per_capita_df = countries_set[['region', 'name']].rename(columns={'name': 'country'}).loc[
countries_set.region != 'Aggregates']
gni_per_capita_df['gni_per_capita'] = gni_per_capita
columns = ['parents', 'labels', 'values']
level1 = gni_per_capita_df.copy()
level1.columns = columns
level1['text'] = level1['values'].apply(lambda pop: '{:,.0f}'.format(pop))
level2 = gni_per_capita_df.groupby('region').gni_per_capita.sum().reset_index()[['region', 'region', 'gni_per_capita']]
level2.columns = columns
level2['parents'] = 'World'
level2['text'] = level2['values'].apply(lambda pop: '{:,.0f}'.format(pop))
level2['values'] = 0
level3 = pd.DataFrame({'parents': [''], 'labels': ['World'],
'values': [0.0], 'text': ['{:,.0f}'.format(gni_per_capita.loc['WLD'])]})
sunburst_gni_per_capita_all_levels = pd.concat([level1, level2, level3], axis=0).reset_index(drop=True)
gni_per_capita_sunburst = px.sunburst(sunburst_gni_per_capita_all_levels, path=['parents', 'labels'], values='values',
color='text', hover_data=['values'],
color_continuous_scale='RdBu')
gni_per_capita_sunburst.update_layout(margin=dict(t=10, l=10, r=10, b=10))
gni_per_capita_sunburst.show()
```

清单 2-18 旭日图

## 等值区域图

如果你处理的是来自不同国家或地区的海量数据，你会希望使用等值区域图。等值区域图展示了数据在不同地理边界上的分布情况。本节展示了几个国家的国民总收入（GNI）分布。

清单 2-19 构建了一个等值区域图（见图 2-17）。首先，它将 `world_bank_data` 库导入为 `wb`，然后获取世界银行数据库中所有国家的列表。随后，它实现 `world_bank_data` 库中的 `get_series()` 方法来获取每个国家的序列。接着，它指定了国家名称和区域。之后，它实现了一个字典来指定 Plotly 图形的设置（`colorscale`、`reversescale`、`locations` 和 `locationmode` 等）。

![../images/521065_1_En_2_Chapter/521065_1_En_2_Fig17_HTML.jpg](img/521065_1_En_2_Fig17_HTML.jpg)

图 2-17 等值区域图

```python
gni_per_capita_chro_data = dict(type = 'choropleth',
colorscale = 'Inferno',
reversescale = True,
locations = gni_per_capita_df['country'],
locationmode = "country names",
z = gni_per_capita_df['gni_per_capita'],
text = gni_per_capita_df['country'],
marker = dict(line = dict(color = 'rgb(255,255,255)',width = 1)),
colorbar = {'title' : ''})
gni_per_capita_map = go.Figure(data=[gni_per_capita_chro_data])
gni_per_capita_map.show()
```

清单 2-19 等值区域图

### 热力图

热力图可用于显示数据在特定范围内的强度。清单 2-20 通过实现 Plotly 中 `express` 函数的 `imshow()` 方法对比了一个热力图（见图 2-18）。

![../images/521065_1_En_2_Chapter/521065_1_En_2_Fig18_HTML.jpg](img/521065_1_En_2_Fig18_HTML.jpg)

图 2-18 热力图

```python
figure = figure = px.imshow(df,color_continuous_scale=px.colors.sequential.Inferno,
title="South African economic data heatmap")
figure.show()
```

清单 2-20 热力图

## 3D 图表

或者，你也可以在三维空间中用图形表示数据。清单 2-21 通过实现 `express` 函数中的 `scatter_3d()` 方法构建了一个三维散点图，展示了“gdp_by_exp”、“消费者价格指数”和“rand”之间的关系（见图 2-19）。

![../images/521065_1_En_2_Chapter/521065_1_En_2_Fig19_HTML.jpg](img/521065_1_En_2_Fig19_HTML.jpg)

图 2-19 散点图

```
figure = px.scatter_3d(df, x="gdp_by_exp", y="cpi", z="rand",
color="rand",
title="South African GDP by expenditure, consumer price index and rand 3D scatter plot")
figure.show()
```

清单 2-21 三维散点图

## 指示器

除了目前展示的图表外，指示器用于简化数据的变化。指示器使你能够衡量数据的动态变化。清单 2-22 通过实现 Plotly 库中 `graph_objects` 函数的 `Indicator()` 方法创建了一个指示器（见图 2-20）。首先，它通过实现 pandas 的 `min()` 方法找到“rand”特征的最小值，并通过实现 `tail()` 方法和 `iat[]` 找到当前值。然后，它指定了增量的值和参考值。

![../images/521065_1_En_2_Chapter/521065_1_En_2_Fig20_HTML.jpg](img/521065_1_En_2_Fig20_HTML.jpg)

图 2-20 指示器

```
mininum_rand = df["rand"].min()
current_rand = pd.DataFrame(df["rand"].tail(2))
current_rand = df["rand"].tail(2).iat[-2]
fig_indicator = go.Figure()
fig_indicator.add_trace(go.Indicator(
mode = "number+delta",
value = current_rand,
title = {"text": "South African rand"},
delta = {'reference': mininum_rand, 'relative': True},
domain = {'x': [0, 1], 'y': [0.5, 1]}))
fig_indicator.show()
```

清单 2-22 指示器

## 结论

本章介绍了如何通过实现最流行的 Python 库 Plotly 来构建交互式二维和三维图表。它展示了基本图表（即箱线图、直方图、散点图、散点矩阵图、密度图、热力图、小提琴图、旭日图、条形图、饼图和等值区域图）。

第 3 章将向你介绍使用 `express` 或 `graph_objects` 函数创建的交互式功能。