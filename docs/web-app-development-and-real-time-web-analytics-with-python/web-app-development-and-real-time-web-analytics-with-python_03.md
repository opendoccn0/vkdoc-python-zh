# 3. 交互式图表的功能与样式封装

本章将扩展第 2 章的内容，介绍一种更新交互式图表以改善用户体验的方法。例如，你将学习如何添加按钮和范围滑块等功能。此外，本章还将描述如何将多个图表整合为一个具有交互功能的图表。

## 更新图表布局

更新 Plotly 图表主要有两种方法。第一种是使用 `update_layout()` 方法，第二种是使用 `["layout"]` 并指定一个包含控制图表行为值的字符串。代码清单 3-1 导入了 Plotly 的关键依赖项并指定了模板。

```
import plotly.express as px
from plotly.subplots import make_subplots
import plotly.io as pio
pio.templates.default = "simple_white"
代码清单 3-1
导入 Plotly 关键依赖项
```

### 更新 Plotly 坐标轴

`Plotly` 允许你通过使用 `update_xaxes()` 和 `update_yaxes()` 方法来更新 x 轴和 y 轴。代码清单 3-2 更新了 x 轴和 y 轴，包括其标题。

```
figure = px.line(df, x=df.index, y="cpi",
title="South African consumer price index series")
figure.update_xaxes(title_text="Date ")
figure.update_yaxes(title_text="Consumer price index")
代码清单 3-2
更新图表布局
```

使用 `["layout"]` 需要指定一个包含 `x`、`y`、`title`、`xaxis`、`yaxis`、`anchor` 和 `domain` 值的字符串。代码清单 3-3 应用 `["layout"]` 来更新 x 轴、y 轴、标题和域。

```
figure = px.line(df,
x=df.index,
y="cpi")
figure["layout"] = {"title": "South African consumer price index series",
"xaxis": {"anchor": "y", "domain": [0.0, 1.0],
"title": "Date"},
"yaxis": {'anchor': "x", "domain": [0.0, 1.0],
"title": "Consumer price index"}}
代码清单 3-3
更新图表布局
```

### 包含范围滑块

范围滑块允许用户选择查看的范围。缩小范围滑块可以让你查看短时间范围内的观测数据。代码清单 3-4 通过将 `rangeslider_visible` 设置为 `True` 来将范围滑块集成到图表中（见图 3-1）。

![../images/521065_1_En_3_Chapter/521065_1_En_3_Fig1_HTML.jpg](img/521065_1_En_3_Fig1_HTML.jpg)

图 3-1

带有范围滑块的折线图

```
figure = px.line(df, x=df.index, y="rand", title="South African rand line plot")
figure.update_xaxes(rangeslider_visible=True)
figure.show()
代码清单 3-4
包含范围滑块
```

图 3-1 展示了一个带有范围滑块的序列，该滑块允许用户放大或缩小图表，从而将序列限定在特定的日期范围内。

### 为图表添加按钮

你可以为图表添加按钮以实现某些功能。代码清单 3-5 通过使用 `update_layout()` 方法添加了用于选择时间段的按钮。其中 `"1m"` 代表一个月，`"6m"` 代表六个月，`"1yr"` 代表一年，`"YTD"` 代表当前日期。要指定时间段，请使用 `step`（即 `"day"`、`"week"`、`"month"` 或 `"year"`），并将 `stepmode` 指定为 `"backward"`（见图 3-2）。

![../images/521065_1_En_3_Chapter/521065_1_En_3_Fig2_HTML.jpg](img/521065_1_En_3_Fig2_HTML.jpg)

图 3-2

带有范围滑块的折线图

```
figure = px.line(df, x=df.index, y="cpi",
title="South African consumer price index series")
figure.update_xaxes(title_text="Date ")
figure.update_yaxes(title_text="Consumer price index")
figure.update_xaxes(rangeslider_visible=True,
rangeselector=dict(
buttons=Listing([
dict(count=1, label="1m",
step="month", stepmode="backward"),
dict(count=6, label="6m",
step="month", stepmode="backward"),
dict(count=1, label="YTD",
step="year",
stepmode="todate"),
dict(count=1, label="1y",
step="year",
stepmode="backward"),
dict(step="all")])))
figure.show()
代码清单 3-5
为图表添加按钮
```

图 3-2 展示了一个带有多个按钮的序列。1m 按钮将序列限制为一个月，6m 按钮限制为六个月，1yr 按钮限制为一年，而 YTD 按钮则限制为当前日期。



## 子图

要创建子图，需要从 Plotly 库的 `subplots` 函数中实现 `make_subplots()` 方法。下面的示例集成了三个折线图。除此之外，它还包含一些按钮，可将用户引导至特定的折线图。

有时，您可能希望将不同的图表合并到一个图形中。在实现 Plotly 库时，请使用 `subplots` 函数中的 `make_subplot()` 方法。为此，您必须指定每个图表所属的 `rows` 和 `cols`（列）。

清单 3-6 构建了一个包含多个轨迹的图表（见图 3-3）。

![../images/521065_1_En_3_Chapter/521065_1_En_3_Fig3_HTML.jpg](img/521065_1_En_3_Fig3_HTML.jpg)

图 3-3

单个图表中的轨迹

```
from plotly.subplots import make_subplots
import plotly.graph_objects as go
figure = make_subplots(rows=1,
cols=1)
figure.add_trace(go.Scatter(x=df.index,
y=df.cpi,
name="Consumer price index",
mode="lines"),
row=1,col=1)
figure.add_trace(go.Scatter(x=df.index,
y=df.gdp_by_exp,
name="GDP per expenditure",
mode="lines"),
row=1,col=1)
figure.add_trace(go.Scatter(x=df.index,
y= df.rand,
mode="lines",
name="Rand",),
row=1,col=1)
figure.update_layout(paper_bgcolor = "rgba(0,0,0,0)",
plot_bgcolor = "rgba(0,0,0,0)",
showlegend=True)
figure.update_yaxes(title_text="Consumer price index", row=1,col=1)
figure.update_xaxes(title_text="Date", row=1,col=1)
figure.update_yaxes(title_text="Rand", row=1,col=1)
figure.show()
清单 3-6
单个图表中的轨迹
```

图 3-3 展示了一个包含几个轨迹（即消费者价格指数、按支出计算的国内生产总值和兰特）且颜色各异的序列。

清单 3-7 构建了多个上下堆叠的图表（见图 3-4）。

![../images/521065_1_En_3_Chapter/521065_1_En_3_Fig4_HTML.jpg](img/521065_1_En_3_Fig4_HTML.jpg)

图 3-4

子图

```
figure = make_subplots(rows=2,
cols=1,
row_heights=[0.7, 0.3],
subplot_titles=("Consumer price index",
"Rand"))
figure.add_trace(go.Scatter(x=df.index,
y=df.cpi,
name="Consumer price index",
mode="lines"),
row=1,col=1)
figure.add_trace(go.Scatter(x=df.index,
y= df.rand,
mode="lines"),
row=2,col=1)
figure.update_layout(paper_bgcolor = "rgba(0,0,0,0)",
plot_bgcolor = "rgba(0,0,0,0)",
showlegend=False)
figure.update_yaxes(title_text="Consumer price index", row=1,col=1)
figure.update_xaxes(title_text="Date", row=2,col=1)
figure.update_yaxes(title_text="Rand", row=2,col=1)
figure.show()
清单 3-7
创建子图
```

图 3-4 展示了两个子图。顶部的子图与消费者价格指数序列相关，下方的子图与兰特序列相关。

清单 3-8 构建了一个包含多个并排图表的图形（见图 3-5）。

![../images/521065_1_En_3_Chapter/521065_1_En_3_Fig5_HTML.jpg](img/521065_1_En_3_Fig5_HTML.jpg)

图 3-5

子图

```
figure = make_subplots(rows=1,
cols=2,
subplot_titles=("Consumer price index",
"Rand"))
figure.add_trace(go.Scatter(x=df.index,
y=df.cpi,
name="Consumer price index",
mode="lines"),
row=1,col=1)
figure.add_trace(go.Scatter(x=df.index,
y= df.rand,
mode="lines"),
row=1,col=2)
figure.update_layout(paper_bgcolor = "rgba(0,0,0,0)",
plot_bgcolor = "rgba(0,0,0,0)",
showlegend=False)
figure.update_yaxes(title_text="Consumer price index", row=1,col=1)
figure.update_xaxes(title_text="Date", row=1,col=1)
figure.update_yaxes(title_text="Rand", row=1,col=2)
figure.update_xaxes(title_text="Date", row=1,col=2)
figure.show()
清单 3-8
创建子图
```

图 3-5 展示了一个包含两个并排子图的图形；左侧的子图与消费者价格指数序列相关，右侧的子图与兰特序列相关。

## 图表样式

要更改颜色，请指定 `plot_bgcolor` 和 `paper_bgcolor`。清单 3-9 通过实现 Plotly 库中的 `update_layout()` 方法来更改绘图背景颜色和纸张背景颜色（见图 3-6）。

![../images/521065_1_En_3_Chapter/521065_1_En_3_Fig6_HTML.jpg](img/521065_1_En_3_Fig6_HTML.jpg)

图 3-6

具有黑色绘图背景和橙色纸张背景的图形

```
figure = px.line(df, x=df.index, y="cpi",
title="South African consumer price index series")
figure.update_layout(plot_bgcolor= "white",
paper_bgcolor= "gray")
figure.show()
清单 3-9
背景颜色和纸张背景颜色
```

### 更改配色方案

您可以使用十六进制颜色代码或 RGB 颜色编码来更改图表中轨迹的颜色。例如，使用十六进制颜色代码，您可以将颜色指定为 `"#757575"`，或者使用 RGB 颜色编码样式，将其指定为 “`rgb(117, 117, 117)`”。

### 颜色序列

您可以更改图表中数据点的颜色序列。这样做时，颜色会随着数据点的变化而变化。清单 3-10 通过在直方图中指定 `color_continuous_scale` 来引入一个名为 `Inferno` 的颜色序列（见图 3-7）。

![../images/521065_1_En_3_Chapter/521065_1_En_3_Fig7_HTML.jpg](img/521065_1_En_3_Fig7_HTML.jpg)

图 3-7

带有颜色序列的散点图

```
figure = px.imshow(df,color_continuous_scale=px.colors.sequential.Inferno,
title="South African economic data heatmap")
figure.show()
清单 3-10
引入颜色序列
```

清单 3-11 通过在 `color_continuous_scale` 中指定一个名为 `Viridis` 的颜色序列，将其引入直方图（见图 3-8）。

![../images/521065_1_En_3_Chapter/521065_1_En_3_Fig8_HTML.jpg](img/521065_1_En_3_Fig8_HTML.jpg)

图 3-8

带有颜色序列的散点图

```
figure = px.imshow(df,color_continuous_scale=px.colors.sequential.Viridis,
title="South African economic data heatmap")
figure.show()
清单 3-11
引入颜色序列
```

清单 3-12 通过在 `color_continuous_scale` 中指定一个名为 `Plotly3` 的颜色序列，将其引入直方图（见图 3-9）。

![../images/521065_1_En_3_Chapter/521065_1_En_3_Fig9_HTML.jpg](img/521065_1_En_3_Fig9_HTML.jpg)

图 3-9

带有颜色序列的散点图

```
figure = px.imshow(df,color_continuous_scale=px.colors.sequential.Plotly3,
title="South African economic data heatmap")
figure.show()
清单 3-12
引入颜色序列
```

除了提到的颜色序列（例如，暗薄荷色、电光色和灰色等）之外，还有其他颜色序列。请访问 Plotly 官方网站 [`https://plotly.com/python/builtin-colorscales/`](https://plotly.com/python/builtin-colorscales/) 了解更多信息。



### 自定义轨迹

你可能希望自定义图表中的轨迹以提升吸引力。最简单的方法是操作 `fillcolor`（见图 3-10）。

![../images/521065_1_En_3_Chapter/521065_1_En_3_Fig10_HTML.jpg](img/521065_1_En_3_Fig10_HTML.jpg)

图 3-10

自定义轨迹

```
figure = make_subplots(rows=2,
cols=1,
row_heights=[0.7, 0.3],
subplot_titles=("Consumer price index",
"Rand"))
figure.add_trace(go.Scatter(x=df.index,
y=df.cpi,
name="Consumer price index",
mode="lines",
fill="tonexty",
fillcolor = "#1266F1",
line = dict(color = "#1266F1")),
row=1,col=1)
figure.add_trace(go.Scatter(x=df.index,
y= df.rand,
mode="lines",
fill="tonexty",
fillcolor =  "rgb(117, 117, 117)",
line = dict(color = "rgb(255, 111, 0)")),
row=2,col=1)
figure.update_layout(paper_bgcolor = "rgba(0,0,0,0)",
plot_bgcolor = "rgba(0,0,0,0)",
showlegend=False)
figure.update_yaxes(title_text="Consumer price index", row=1,col=1)
figure.update_xaxes(title_text="Date", row=2,col=1)
figure.update_yaxes(title_text="Rand", row=2,col=1)
figure.show()
代码清单 3-13
自定义轨迹
```

## 结论

本章介绍了一种更新交互式图表的方法。它讲解了如何更新图表的布局、坐标轴和颜色序列，并演示了如何在图表上添加按钮以实现响应功能。

