# 6. Dash Bootstrap 组件

本章介绍 Dash Bootstrap 组件，这是一个来自 Plotly 家族的 Python 库，它能在 Dash Web 应用上实现关键的 Bootstrap 功能，从而简化 Web 应用的开发。Bootstrap 借鉴了 HTML、CSS 和 JavaScript。图 6-1 展示了 Bootstrap 的构建模块，也就是 `dash_bootstrap_components`。

![../images/521065_1_En_6_Chapter/521065_1_En_6_Fig1_HTML.png](img/521065_1_En_6_Fig1_HTML.png)

图 6-1 Bootstrap

阅读完本章内容后，你应该能够实现关键的 `dash_bootstrap_components` 方法。

Dash Bootstrap 组件。在 Python 环境中使用 `pip install dash-bootstrap-components` 安装。同样，在 conda 环境中使用 `conda install -c conda-forge dash-bootstrap-components` 安装。

```python
import dash
import dash_html_components as html
import dash_bootstrap_components as dbc
import dash_core_components as dcc
```

代码清单 6-1 Dash Bootstrap 组件

## 数字输入

代码清单 6-2 通过实现 `dash_core_components` 库中的 `Input()` 方法构建了一个数字输入（见图 6-2）。

![../images/521065_1_En_6_Chapter/521065_1_En_6_Fig2_HTML.png](img/521065_1_En_6_Fig2_HTML.png)

图 6-2 数字输入

```python
app = JupyterDash(external_stylesheets=[dbc.themes.BOOTSTRAP])
number_input = html.Div(
[
html.P("年龄"),
dbc.Input(type="number", min=0, max=65, step=1),
],
id="styled-numeric-input",
)
app.layout = html.Div([dcc.Location(id="url"), number_input])
app.run_server(mode = "external",
dev_tools_ui = False,
dev_tools_props_check = False)
```

代码清单 6-2 数字输入

## 文本区域

代码清单 6-3 通过实现 `dash_core_components` 库中的 `Textarea()` 方法构建了一个文本区域（见图 6-3）。

![../images/521065_1_En_6_Chapter/521065_1_En_6_Fig3_HTML.png](img/521065_1_En_6_Fig3_HTML.png)

图 6-3 文本区域

```python
app = JupyterDash(external_stylesheets=[dbc.themes.BOOTSTRAP])
textareas = html.Div(
[
dbc.Label("评论"),
html.Br(),
dbc.Textarea(
bs_size="lg",
placeholder="输入评论"
),
]
)
app.layout = html.Div([dcc.Location(id="url"), textareas])
app.run_server(mode = "external",
dev_tools_ui = False,
dev_tools_props_check = False)
```

代码清单 6-3 文本区域

## 选择框

代码清单 6-4 通过实现 `dash_bootstrap_components` 库中的 `Select()` 方法构建了一个选择框（见图 6-4）。

![../images/521065_1_En_6_Chapter/521065_1_En_6_Fig4_HTML.png](img/521065_1_En_6_Fig4_HTML.png)

图 6-4 选择框

```python
app = JupyterDash(external_stylesheets=[dbc.themes.BOOTSTRAP])
select = html.Div([
dbc.Label("选择性别")
dbc.Select(
id="select",
options=[
{"label": "男", "value": "1"},
{"label": "女", "value": "2"}
],
)
])
app.layout = html.Div([dcc.Location(id="url"), select])
app.run_server(mode = "external",
dev_tools_ui = False,
dev_tools_props_check = False)
```

代码清单 6-4 选择框

## 单选按钮

代码清单 6-5 通过实现 `dash_bootstrap_components` 库中的 `RadioItems()` 方法构建了单选按钮（见图 6-5）。

![../images/521065_1_En_6_Chapter/521065_1_En_6_Fig5_HTML.png](img/521065_1_En_6_Fig5_HTML.png)

图 6-5 单选按钮

```python
app = JupyterDash(external_stylesheets=[dbc.themes.BOOTSTRAP])
radioitems = dbc.FormGroup(
[
dbc.Label("选择偏好的编程语言"),
dbc.RadioItems(
options=[
{"label": "Python", "value": 1},
{"label": "R", "value": 2},
],
value=1,
id="radioitems-input",
),
]
)
app.layout = html.Div([dcc.Location(id="url"), radioitems])
app.run_server(mode = "external",
dev_tools_ui = False,
dev_tools_props_check = False)
```

代码清单 6-5 单选按钮

## 复选框

代码清单 6-6 通过实现 `dash_bootstrap_components` 库中的 `Checklist()` 方法构建了一个复选框（见图 6-6）。

![../images/521065_1_En_6_Chapter/521065_1_En_6_Fig6_HTML.png](img/521065_1_En_6_Fig6_HTML.png)

图 6-6 复选框

```python
app = JupyterDash(external_stylesheets=[dbc.themes.BOOTSTRAP])
checklist = dbc.FormGroup(
[
dbc.Label("勾选你熟悉的 Web 技术"),
dbc.Checklist(
options=[
{"label": "HTML", "value": 1},
{"label": "JavaScript", "value": 2},
{"label": "CSS", "value": 3}
],
value=[1],
id="checklist-input",
),
]
)
app.layout = html.Div([dcc.Location(id="url"), checklist])
app.run_server(mode = "external",
dev_tools_ui = False,
dev_tools_props_check = False)
```

代码清单 6-6 复选框

## 开关

代码清单 6-7 通过实现 `dash_bootstrap_components` 库中的 `Checklist()` 方法构建了开关（见图 6-7）。

![../images/521065_1_En_6_Chapter/521065_1_En_6_Fig7_HTML.png](img/521065_1_En_6_Fig7_HTML.png)

图 6-7 开关

# 开关

代码清单 6-7 展示了如何使用 `dash_bootstrap_components` 库中的 `FormGroup`、`Label` 和 `Checklist` 组件构建一个开关。

```python
app = JupyterDash(external_stylesheets=[dbc.themes.BOOTSTRAP])
switches = dbc.FormGroup(
[
dbc.Label("你喜欢阅读编程书籍吗？（否/是）？"),
dbc.Checklist(
options=[
{"label": "是", "value": 1},
],
value=[1],
id="switches-input",
switch=True,
),
]
)
app.layout = html.Div([dcc.Location(id="url"), switches])
app.run_server(mode = "external",
dev_tools_ui = False,
dev_tools_props_check = False)
```

## 选项卡

代码清单 6-8 通过实现 `dash_bootstrap_components` 库中的 `Tab()` 方法构建了选项卡（见图 6-8）。

![../images/521065_1_En_6_Chapter/521065_1_En_6_Fig8_HTML.png](img/521065_1_En_6_Fig8_HTML.png)

图 6-8

选项卡

```python
app = JupyterDash(external_stylesheets=[dbc.themes.BOOTSTRAP])
tab1_content = html.P("选项卡 1 内容")
tab2_content = html.P("选项卡 2 内容")
tabs = dbc.Tabs(
[
dbc.Tab(tab1_content, label="选项卡 1"),
dbc.Tab(tab2_content, label="选项卡 2")
]
)
app.layout = html.Div([dcc.Location(id="url"), tabs])
app.run_server(mode = "external",
dev_tools_ui = False,
dev_tools_props_check = False)
```

## 按钮

代码清单 6-9 通过实现 `dash_bootstrap_components` 库中的 `Button()` 方法构建了一个按钮（见图 6-9）。

![../images/521065_1_En_6_Chapter/521065_1_En_6_Fig9_HTML.png](img/521065_1_En_6_Fig9_HTML.png)

图 6-9

按钮

```python
app = JupyterDash(external_stylesheets=[dbc.themes.BOOTSTRAP])
callback_button = html.Div(
[
dbc.Button("提交",
id = "submit-button",
className = "mr-2",
n_clicks = 0,
color = "light"
)
]
)
app.layout = html.Div([dcc.Location(id="url"), callback_button])
app.run_server(mode = "external",
dev_tools_ui = False,
dev_tools_props_check = False)
```

## 表格

将 `dash_bootstrap_components` 与 `dash_html_components` 结合使用，可以从零开始创建 HTML 表格。清单 6-10 创建了一个 HTML 表格。`Tr` 代表行，`Th` 代表列，`Td` 代表单元格中的输入内容（见表 6-1）。

表 6-1

HTML 表格

| 国家 | 国民总收入 |
| --- | --- |
| 哈萨克斯坦 | 8680 |
| 肯尼亚 | 1760 |
| 吉尔吉斯共和国 | 1160 |
| 柬埔寨 | 1490 |

```python
app = JupyterDash(external_stylesheets=[dbc.themes.BOOTSTRAP])
table_header = [
html.Thead(html.Tr([html.Th("Country"), html.Th("GNI")]))]
row1 = html.Tr([html.Td("Kazakhstan"), html.Td("8680")])
row2 = html.Tr([html.Td("Kenya"), html.Td("1760")])
row3 = html.Tr([html.Td("Kyrgyz Republic"), html.Td("1160")])
row4 = html.Tr([html.Td("Cambodia"), html.Td("1490")])
table_body = [html.Tbody([row1, row2, row3, row4])]
table = dbc.Table(table_header + table_body, bordered=True, hover=True, responsive=True,striped=True)
app.layout = html.Div([dcc.Location(id="url"), table])
app.run_server(mode = "external",
dev_tools_ui = False,
dev_tools_props_check = False)
```

或者，通过实现 `dash_bootstrap_components` 库中的 `from_dataframe` 方法，将 pandas DataFrame 转换为 HTML 表格组件（见清单 6-11 和表 6-2）。

表 6-2

数据框

|   | gdp_by_exp | cpi | m3 | spot_crude_oil | rand |
| --- | --- | --- | --- | --- | --- |
| **日期** |   |   |   |   |   |
| **2009-01-01** | -1.718249 | 71.178127 | 13.831098 | 41.74 | 9.3000 |
| **2009-04-01** | -2.801610 | 73.249160 | 9.774203 | 49.79 | 9.3705 |
| **2009-07-01** | -2.963243 | 74.448179 | 5.931918 | 64.09 | 7.7356 |
| **2009-10-01** | -2.881582 | 74.884186 | 3.194678 | 75.82 | 7.7040 |
| **2010-01-01** | 0.286515 | 75.320193 | 0.961220 | 78.22 | 7.3613 |

```python
import pandas as pd
app = JupyterDash(external_stylesheets=[dbc.themes.BOOTSTRAP])
df = pd.read_csv(r"filepath\data.csv")
table = dbc.Table.from_dataframe(df, striped=True, bordered=True, hover=True)
app.layout = html.Div([dcc.Location(id="url"), table])
app.run_server(mode = "external",
dev_tools_ui = False,
dev_tools_props_check = False)
```

## 结论

本章涵盖了构建功能性 Web 应用时非常有用的关键 Dash Bootstrap 组件。你还可以在应用中包含其他组件。更多信息请访问 Dash Bootstrap 组件官方网站（[`https://dash-bootstrap-components.opensource.faculty.ai/`](https://dash-bootstrap-components.opensource.faculty.ai/)）。第 7 章将介绍如何实现样式和主题，以统一设置组件的外观和感觉。