# 11. 将机器学习算法集成到 Web 应用中

本章介绍一种集成机器学习模型的方法。它概述了线性回归，包括数据预处理和生成预测的方法。本章最后演示了一种在 Web 应用中实现机器学习的技术。

## 线性回归简介

线性回归是一种机器学习模型，它基于一组独立特征来预测一个连续的依赖特征（也称为*因变量*）。变量或特征代表任何连续过程。

公式 11-1 是一个线性函数。

![$$ \hat{y}={\beta}_0+{\beta}_1{X}_1+{\varepsilon}_i $$](img/521065_1_En_11_Chapter_TeX_Equ1.png)

（公式 11-1）

![$$ \hat{y} $$](img/521065_1_En_11_Chapter_TeX_IEq1.png) 代表线性回归算法估计的依赖特征的值。*β*[0] 代表截距（当独立特征保持不变时，依赖特征的均值）。*β*[1] 代表斜率。*X*[1] 代表独立特征，并构成依赖特征的实际值与预测值之间的差异。

图 11-1 说明了该算法的工作原理。

![../images/521065_1_En_11_Chapter/521065_1_En_11_Fig1_HTML.png](img/521065_1_En_11_Fig1_HTML.png)

图 11-1

线性函数

图 11-1 显示了散布在图表上的数值。一条直线穿过这些数值。

## sklearn 简介

sklearn 是解决机器学习问题最流行的 Python 库。本章使用 sklearn 对数据进行预处理并训练算法。首先，请确保你的环境中已安装 sklearn 库。要在 Python 环境中安装 sklearn 库，请使用 `pip install sklearn`。要在 conda 环境中安装该库，请使用 `conda install -c anaconda scikit-learn`。

首先，将数据导入 pandas DataFrame。本章应用了第 1 章和第 2 章中使用的数据（见表 11-1）。

表 11-1

DataFrame

|   | gdp_by_exp | cpi | m3 | spot_crude_oil | rand |
| --- | --- | --- | --- | --- | --- |
| **DATE** |   |   |   |   |   |
| **2009-01-01** | –1.718249 | 71.178127 | 13.831098 | 41.74 | 9.3000 |
| **2009-04-01** | –2.801610 | 73.249160 | 9.774203 | 49.79 | 9.3705 |
| **2009-07-01** | –2.963243 | 74.448179 | 5.931918 | 64.09 | 7.7356 |
| **2009-10-01** | –2.881582 | 74.884186 | 3.194678 | 75.82 | 7.7040 |
| **2010-01-01** | 0.286515 | 75.320193 | 0.961220 | 78.22 | 7.3613 |

## 数据预处理

导入数据后，下一步是预处理数据。首先，对数据进行插补（用某些值替换特征中的缺失值）。本章使用均值策略对数据进行插补。均值是特征中数值的算术平均值。代码清单 11-1 通过实现均值插补策略来插补数据。

```
df["gdp_by_exp"] = df["gdp_by_exp"].fillna(df["gdp_by_exp"].mean())
df["cpi"] = df["cpi"].fillna(df["cpi"].mean())
df["m3"] = df["m3"].fillna(df["m3"].mean())
df["spot_crude_oil"] = df["spot_crude_oil"].fillna(df["spot_crude_oil"].mean())
df["rand"] = df["rand"].fillna(df["rand"].mean())
代码清单 11-1
使用均值插补策略插补数据
```

插补后，分配特征。在此示例中，支出法 GDP、消费者价格指数和货币供应量是独立特征，rand 是依赖特征。

代码清单 11-2 分配了 `x`（独立特征）和 `y`（依赖特征）。

```
x = df.iloc[::,0:4]
y = df.iloc[::,-1]
代码清单 11-2
分配独立特征和依赖特征
```

### 将数据拆分为训练数据和测试数据

让我们将数据拆分为训练数据和测试数据。算法学习训练数据并预测数据。代码清单 11-3 使用 sklearn 库中 `model_selection` 函数的 `train_test_split()` 方法将数据拆分为训练数据和测试数据。

```
from sklearn.model_selection import train_test_split
x_train, x_test, y_train, y_test = train_test_split(x, y, test_size=0.2)
代码清单 11-3
将数据拆分为训练数据和测试数据
```

### 标准化

让我们使用 `StandardScaler()` 方法对数据进行标准化。标准化通过中心化数据来进行变换，使得均值为 0，标准差为 1。代码清单 11-4 通过实现 sklearn 中 `preprocessing` 函数的 `StandardScaler()` 方法来标准化数据。

```
from sklearn.preprocessing import StandardScaler
scaler = StandardScaler()
x_train = scaler.fit_transform(x_train)
x_test = scaler.transform(x_test)
代码清单 11-4
标准化数据
```

## 训练算法

接下来，让我们训练线性回归算法。调用 sklearn 库中 `linear_model` 函数的 `LinearRegression()` 方法。代码清单 11-5 训练该算法。

```
from sklearn.linear_model import LinearRegression
linear_model = LinearRegression()
linear_model.fit(x_train, y_train)
代码清单 11-5
训练线性回归算法
```

### 预测

训练后，生成算法预测的依赖特征的值。代码清单 11-6 通过实现 sklearn 的 `predict()` 方法生成线性回归算法预测的依赖特征的值，然后通过实现 pandas 将值制成表格（见表 11-2）。

表 11-2

兰特的实际值与预测值

|   | 预测的兰特值 |
| --- | --- |
| **DATE** |   |
| **2009-01-01** | 13.901479 |
| **2009-04-01** | 7.854847 |
| **2009-07-01** | 8.660124 |
| **2009-10-01** | 15.219995 |
| **2010-01-01** | 13.793463 |
| **2010-04-01** | 14.648314 |
| **2010-07-01** | 7.854163 |
| **2010-10-01** | 19.729906 |
| **2011-01-01** | 13.516257 |
| **2011-04-01** | 12.587248 |

```
y_pred_dates = df[:10].index
y_pred = pd.DataFrame(linear_model.predict(x_test), columns = ["Predicted rand"])
y_pred.index = y_pred_dates
y_pred
代码清单 11-6
预测依赖特征的值
```



## 将算法集成到 Web 应用中

之前，你了解了如何使用 scikit-learn 库训练机器学习算法。本节将从头开发一个应用，并将算法集成到该应用中，该应用根据用户选择的股票预测未来的实例。

清单 11-7 通过实现 pandas 库中的 `read_excel()` 方法来提取数据。随后，通过实现 pandas 库中的 `append()` 方法，将列表中的股票代码捕获为 Dash 应用搜索下拉菜单中的选项。

表 11-3 突出显示了 Microsoft Excel 文件文档中包含的数据。

表 11-3

股票列表

|   | 股票代码 | 名称 |
| --- | --- | --- |
| **0** | MMM | 3M 公司 |
| **1** | AOS | A.O. Smith 公司 |
| **2** | ABT | 雅培实验室 |
| **3** | ABBV | 艾伯维公司 |
| **4** | ABMD | ABIOMED 公司 |
| **...** | ... | ... |
| **501** | ZBRA | 斑马技术公司 |
| **502** | ZBH | 捷迈邦美控股公司 |
| **503** | ZION | 锡安银行 |
| **504** | ZTS | 硕腾公司 |
| **505** | Tata Motors Limited | 塔塔汽车有限公司 |

```
stock_ticker = pd.read_excel(r"filepath\allassets.xlsx")
stock_ticker = stock_ticker.set_index("Symbol")
options = []
for tic in stock_ticker.index:
options.append({"label":"{} {}".format(tic,stock_ticker.loc[tic]["Name"]), "value":tic})
清单 11-7
提取国家搜索选项
```

清单 11-8 从广泛使用的 CSS 提供商 Bootstrap 中提取了一个 CSS 文件。

```
get_bootstrap_css = "https://cdn.jsdelivr.net/npm/bootstrap@5.0.0-beta2/dist/css/bootstrap.min.css"
清单 11-8
加载外部 CSS 文件
```

清单 11-9 从 Bootstrap 中提取了图标库。

```
get_bootsrap_icon = "https://cdn.jsdelivr.net/npm/bootstrap-icons@1.4.0/font/bootstrap-icons.css"
清单 11-9
加载图标库
```

### 初始化 Web 应用

清单 11-10 通过实现 JupyterDash 库来初始化应用。

```
app = JupyterDash(external_stylesheets=[get_bootstrap_css, get_bootsrap_icon],
meta_tags=[{"name" : "viewport",
"charset" :"utf-8",
"content" : "width=device-width,initial-scale=1, shrink-to-fit=no"}])
清单 11-10
初始化 Web 应用
```

## 导航栏

清单 11-11 指定了导航栏。代码与第 8 章中包含的代码类似。

```
alerts_notif = dbc.Row(
[
dbc.Col(
[dbc.NavLink(className="bi bi-bell",
href = "/page-2/1",
style = {"font-size" : "20px", "color" : "gray"}),],
width = "auto"
),
],
no_gutters = True,
className = "ml-auto flex-nowrap mt-3 mt-md-0",
align = "right",
id = "responsivemenu-3-collapse"
)
messages = dbc.Row(
[
dbc.Col(
dbc.NavLink(className = "bi bi-envelope",
href = "/page-3/1",
style = {"font-size" : "20px", "color" : "gray"}),
width="auto"
),
],
no_gutters = True,
className = "ml-auto flex-nowrap mt-3 mt-md-0",
align = "right",
style = {"font-size" : "16px"},
id = "responsivemenu-4-collapse"
)
profile = dbc.DropdownMenu(
children=[
dbc.DropdownMenuItem("编辑个人资料",
href = "/page-4/1"),
dbc.DropdownMenuItem("隐私与安全",
href = "/page-4/2"),
dbc.DropdownMenuItem("账户设置",
href = "/page-4/3"),
dbc.DropdownMenuItem("账单",
href = "/page-4/4"),
dbc.DropdownMenuItem(divider = True),
dbc.DropdownMenuItem("退出登录",
href = "/page-4/5"),
],
nav = True,
in_navbar = True,
className = "bi bi-person",
direction = "left",
style = {"font-size" : "20px"},
id = "responsivemenu-5-collapse"
)
navbar = dbc.Navbar(
[
dbc.Col([],width=2),
dbc.Col([
dbc.Button(id = "toggle-button",
n_clicks = 0,
children = "",
outline = True,
className = "navbar-toggler-icon")],
width = 1),
dbc.Col([],
width = 3),
dbc.Col([messages],
width = "auto"),
dbc.Col([alerts_notif],
width = "auto"),
dbc.Col([], width = 2),
dbc.Col([profile],
width = 2)],
color = "white",
style={"margin-right" : "0rem",
"margin-top" : "0rem",
"margin-bottom" : "0.5rem",
"padding" : "1rem 0rem"})
RESPONSIVE_MENU_STYLE = {
"position" : "fixed",
"top" : 0,
"left" : 0,
"bottom" : 0,
"width" : "14rem",
"height" : "100%",
"margin-top" : "0rem",
"margin-bottom" : "0rem",
"z-index" : 1,
"overflow-x" : "hidden",
"transition" : "all 0.5s",
"padding" : "0.5rem 1rem"
}
RESPONSIVE_MENU_HIDEN = {
"position" : "fixed",
"top" : 0,
"left" : "-16rem",
"bottom" : 0,
"width" : "14rem",
"height" : "100%",
"z-index" : 1,
"overflow-x" : "hidden",
"transition" : "all 0.5s",
"padding" : "0rem 0rem",
}
APP_CONTENT_STYLE = {
"transition" : "margin-left .5s",
"margin-left" : "14.5rem",
"margin-right" : "0.5rem",
"margin-bottom" : "0.5rem",
"padding" : "0rem 0rem"
}
APP_CONTENT_STYLE1 = {
"transition" : "margin-left .5s",
"margin-left" : "0.5rem",
"margin-right" : "0.5rem",
"margin-bottom" : "0.5rem",
"padding" : "0rem 0rem"
}
RESPONSIVE_RESPONSIVEMENU_1 = [
html.Li(
dbc.Row(
[
dbc.Col(dbc.NavLink("预测指标",
href = "/page-1/1",
style = {"color" : "#616161"})),
],
className = "my-1",
),
style = {"cursor" : "pointer"},
id = "responsivemenu-1",
)
]
RESPONSIVE_SIDE_NAVIGATION_BAR = html.Div(
[
dbc.Card(
[
dbc.CardBody(
[
html.H4("WorldViewer",
className = "btn btn-outline-primary"),
html.Hr(),
html.P(
"",
className = "lead"),
dbc.Nav(
RESPONSIVE_RESPONSIVEMENU_1,
vertical = True)
]
)
],
id = "responsivesidebar")
]
)
清单 11-11
指定导航栏
```

### 搜索功能

清单 11-12 通过实现 `dash_core_components` 库中的 `Dropdown()` 方法来开发搜索组件。这两个组件用于搜索自变量和因变量。它还包含一个按钮，点击后可显示结果。

```
INPUT_CARD = dbc.Card([
dbc.CardBody([
dbc.Row([
dbc.Col([
dbc.FormGroup([
dbc.Label("选择自变量（超过 3 只股票）"),
dcc.Dropdown(id = "independent-variable-input",
className = "border-bottom",
options = options,
multi = True,
value = [],
placeholder = "搜索股票（自变量）")])],
width = 6),
dbc.Col([
dbc.FormGroup([
dbc.Label("选择因变量"),
dcc.Dropdown(id = "dependent-variable-input",
className = "border-bottom",
options = options,
multi = False,
placeholder = "搜索股票（因变量）")])],
width = 6)]),
html.Br(),
dbc.Row([
dbc.Col([], width=5),
dbc.Col([
dbc.Button("显示结果",
id = "worldviewer-submit-button",
color = "primary")],
width = 4)])])])
清单 11-12
搜索功能
```



### 包含结果交互式表格

清单 11-13 包含了结果交互式表格。这些表格包括描述性统计表、相关性矩阵、预测表、截距与系数表以及模型评估表。

```
OUTPUT_CARD = html.Div([dbc.Card([
dbc.CardBody([
html.H4("Statistical summary",
className="card-title",
style={"text-align": "center"})]),],
style={"width": "auto","background-color": "#FAFAFA"}),
html.Br(),
dbc.Row([dbc.Col([html.Div(id="descriptive-statistics")])]),
html.Br(),
dbc.Card([
dbc.CardBody([
html.H4("Correlation",
className="card-title",
style={"text-align": "center"})]),],
style={"width": "auto","background-color": "#FAFAFA"},),
html.Br(),
dbc.Row([dbc.Col([html.Div(id="pearson-correlation")])]),
html.Br(),
dbc.Card([
dbc.CardBody([
html.H4("Prediction",
className="card-title",
style={"text-align": "center"})]),],
style={"width": "auto","background-color": "#FAFAFA"},),
html.Br(),
dbc.Row([dbc.Col([html.Div(id="linear-model-predictions")])]),
html.Br(),
dbc.Card([
dbc.CardBody([
html.H4("Coefficients and intercept",
className="card-title",
style={"text-align": "center"})]),],
style={"width": "auto","background-color": "#FAFAFA"},),
html.Br(),
dbc.Row([dbc.Col([html.Div(id="linear-model-intercept-and-coefficients")])]),
html.Br(),
dbc.Card([
dbc.CardBody([
html.H4("Model evaluation",
className="card-title",
style={"text-align": "center"})]),],
style={"width": "auto","background-color": "#FAFAFA"},),
html.Br(),
dbc.Row([dbc.Col([html.Div(id="linear-model-evaluation")])]),
])
清单 11-13
包含结果交互式表格
```

### 指定响应式侧边菜单和 URL 路由的应用布局与回调函数

清单 11-14 指定了响应式侧边菜单和 URL 路由的应用布局与回调函数。该代码与第 8 章中指定的代码类似。此外，还有一些改动。例如，应用布局包含以下组件：`dcc.Store(id='independent-variables-values')`（用于存储与自变量相关的数据）和 `dcc.Store(id='dependent-variable-value')`（用于存储与因变量相关的数据），以及 `dcc.Location(id = "url")`。这种方法使应用能够将数据临时存储在浏览器上，而不是存储在某个数据库中。

```
WORDVIEWER_SUMMARY = html.Div([
dbc.Row([dbc.Col([OUTPUT_CARD])])],
id="collapse-worldviewer-page")
WORDVIEWER_LAYOUT = html.Div([
html.Br(),
dbc.Row([
dbc.Col([INPUT_CARD],width=12)]),
html.Br(),
dbc.Row([
dbc.Col([],width=5),
dbc.Col([])]),
dbc.Collapse([WORDVIEWER_SUMMARY],
id="collapse-worldviewer-menu")])
content = html.Div(
id = "app-content",
style=APP_CONTENT_STYLE)
app.layout = html.Div(
[
dcc.Store(id = "responsive-sidebar-click"),
dcc.Store(id='independent-variables-values'),
dcc.Store(id='dependent-variable-value'),
dcc.Location(id = "url"),
navbar,
RESPONSIVE_SIDE_NAVIGATION_BAR,
content
]
)
@app.callback(
[
Output("responsivesidebar", "style"),
Output("app-content", "style"),
Output("responsive-sidebar-click", "data"),
],
[Input("toggle-button", "n_clicks")],
[
State("responsive-sidebar-click", "data"),
]
)
def toggle_responsivesidebar(n, nclick):
if n:
if nclick == "SHOW":
RESPONSIVE_MENU_style = RESPONSIVE_MENU_HIDEN
APP_CONTENT_style = APP_CONTENT_STYLE1
NO_OF_CURRENT_CLICKS = "HIDDEN"
else:
RESPONSIVE_MENU_style = RESPONSIVE_MENU_STYLE
APP_CONTENT_style = APP_CONTENT_STYLE
NO_OF_CURRENT_CLICKS = "SHOW"
else:
RESPONSIVE_MENU_style = RESPONSIVE_MENU_STYLE
APP_CONTENT_style = APP_CONTENT_STYLE
NO_OF_CURRENT_CLICKS = "SHOW"
return RESPONSIVE_MENU_style, APP_CONTENT_style, NO_OF_CURRENT_CLICKS
def toggle_collapse(n, is_open):
if n:
return not is_open
return is_open
def set_navitem_class(is_open):
if is_open:
return "open"
return ""
path_name_map = {"/": WORDVIEWER_LAYOUT,
"/page-1/1": WORDVIEWER_LAYOUT,
"/page-2/1": "Forecast Indicators",
"/page-3/1": "Profile",
"/page-4/1": "Edit Profile",
"/page-4/2": "Privacy & Safety",
"/page-4/3": "Account Settings",
"/page-4/4": "Billing",
"/page-4/5": "Sign Out"}
for i in range(0, 4):
app.callback(
Output(f"responsivemenu-{i}-collapse", "is_open"),
[Input(f"responsivemenu-{i}", "n_clicks")],
[State(f"responsivemenu-{i}-collapse", "is_open")],
)(toggle_collapse)
app.callback(
Output(f"responsivemenu-{i}", "className"),
[Input(f"responsivemenu-{i}-collapse", "is_open")],
)(set_navitem_class)
@app.callback(Output("app-content", "children"), [Input("url", "pathname")])
def render_page_content(pathname):
return html.P(path_name_map[pathname])
清单 11-14
指定响应式侧边菜单和 URL 路由的应用布局与回调函数
```

清单 11-15 指定了一个回调函数，用于在用户点击“显示结果”按钮时取消隐藏内容。

```
@app.callback(Output("collapse-worldviewer-menu", "is_open"),
[Input("worldviewer-submit-button", "n_clicks")])
def toggle_collapse_worldviewer_menu(n):
return n
清单 11-15
指定用于取消隐藏内容的回调函数
```

### 指定加载自变量数值的回调函数

清单 11-16 指定了用于加载自变量数值的回调函数。它指定了 `start` 日期和 `end` 日期，然后使用 `pandas-datareader` 库收集与所选股票相关的数据。最后，使用 `to_json()` 方法加载数据。

```
@app.callback(Output("independent-variables-values", "data"),
[Input("independent-variable-input", "value")])
def independepnt_variables_dataset(stock_ticker):
start = "2018-01-01"
end = "2021-09-01"
df = web.get_data_yahoo(stock_ticker, start = start, end = end)
ind_variable_data = pd.DataFrame(df.Close)
ind_variable_data = ind_variable_data.dropna()
return ind_variable_data.to_json(date_format = "iso", orient = "split")
清单 11-16
指定加载自变量数值的回调函数
```

### 指定加载因变量数值的回调函数

清单 11-17 指定了用于加载因变量数值的回调函数。它指定了 `start` 日期和 `end` 日期，然后使用 `pandas-datareader` 库收集与所选股票相关的数据。最后，使用 `to_json()` 方法加载数据。

```
@app.callback(Output("dependent-variable-value", "data"),
[Input("dependent-variable-input", "value")])
def dependent_variable_dataset(stock_ticker):
start = "2018-01-01"
end = "2021-09-01"
trace = []
for tic in stock_ticker:
df = web.get_data_yahoo(stock_ticker, start = start, end = end)
ind_variable_data = pd.DataFrame(df.Close)
ind_variable_data = ind_variable_data.dropna()
labels = stock_ticker
ind_variable_data.columns = [labels]
return ind_variable_data.to_json(date_format = "iso", orient = "split")
清单 11-17
指定加载因变量数值的回调函数
```



## 为描述性统计指定回调函数

清单 11-18 为算法的截距和系数指定了一个回调函数。首先，它通过执行 `read_json()` 方法加载自变量和因变量。然后，它识别出包含均值、中位数和标准差的描述性统计量，并将这些值传入一个表格。

```
@app.callback(Output("descriptive-statistics", "children"),
[Input("independent-variables-values", "data")],
[State("dependent-variable-value", "data")])
def descriptive_statistics(independent_variable, dependent_variable):
ind_variable = pd.read_json(independent_variable, orient = "split")
dep_variable = pd.read_json(dependent_variable, orient = "split")
ind_dep_variable = pd.concat([ind_variable, dep_variable], axis = 1)
descritpive_statistics = ind_dep_variable.describe()
descritpive_statistics = descritpive_statistics.reset_index()
data = descritpive_statistics.to_dict("rows")
columns = [{"name": i, "id": i} for i in (descritpive_statistics.columns)]
return dt.DataTable(data = data, columns = columns, style_table = {"overflow": "auto",
"striped":"True",
"bordered":"True",
"hover":"True"})
清单 11-18
为描述性统计指定回调函数
```

### 为相关性分析结果指定回调函数

清单 11-19 为相关性分析结果指定了一个回调函数。首先，它通过执行 `read_json()` 方法加载自变量和因变量。然后，它使用皮尔逊相关方法识别相关系数，并将这些系数传入一个表格。

```
@app.callback(Output("linear-model-predictions", "children"),
[Input("independent-variables-values", "data")],
[State("dependent-variable-value", "data")])
def linear_model_predictions(independent_variable, dependent_variable):
ind_variable = pd.read_json(independent_variable, orient = "split")
dep_variable = pd.read_json(dependent_variable, orient = "split")
ind_dep_variables = pd.concat([ind_variable, dep_variable], axis = 1)
x = ind_dep_variables.iloc[:,0:-1].values
y = ind_dep_variables.iloc[::,-1].values
y = np.array(y)
x_train, x_test, y_train, y_test = train_test_split(x , y, test_size = 0.2, shuffle = False)
linear_model = LinearRegression(n_jobs = -1)
linear_model.fit(x_train, y_train)
linear_model_predictions = pd.DataFrame(linear_model.predict(x_test), columns = ["Forecast"])
linear_model_predictions = linear_model_predictions.head(20)
linear_model_predictions = linear_model_predictions.reset_index()
data = linear_model_predictions.to_dict("rows")
columns = [{"name": i, "id": i,} for i in (linear_model_predictions.columns)]
return dt.DataTable(data = data, columns = columns, style_table = {"overflow": "auto",
"striped":"True",
"bordered":"True",
"hover":"True"})
清单 11-19
为描述性统计指定回调函数
```

### 为算法预测结果指定回调函数

清单 11-20 为算法的预测结果指定了一个回调函数。首先，它通过执行 `read_json()` 方法加载自变量和因变量。接着，它对数据进行预处理，训练普通最小二乘算法，生成预测结果，并将其传入一个表格。

```
@app.callback(Output("linear-model-predictions", "children"),
[Input("independent-variables-values", "data")],
[State("dependent-variable-value", "data")])
def linear_model_predictions(independent_variable, dependent_variable):
ind_variable = pd.read_json(independent_variable, orient = "split")
dep_variable = pd.read_json(dependent_variable, orient = "split")
ind_dep_variables = pd.concat([ind_variable, dep_variable], axis = 1)
x = ind_dep_variables.iloc[:,0:-1].values
y = ind_dep_variables.iloc[::,-1].values
y = np.array(y)
x_train, x_test, y_train, y_test = train_test_split(x , y, test_size = 0.2, shuffle = False)
linear_model = LinearRegression(n_jobs = -1)
linear_model.fit(x_train, y_train)
linear_model_predictions = pd.DataFrame(linear_model.predict(x_test), columns = ["Forecast"])
linear_model_predictions = linear_model_predictions.head(20)
linear_model_predictions = linear_model_predictions.reset_index()
data = linear_model_predictions.to_dict("rows")
columns = [{"name": i, "id": i,} for i in (linear_model_predictions.columns)]
return dt.DataTable(data = data, columns = columns, style_table = {"overflow": "auto",
"striped":"True",
"bordered":"True",
"hover":"True"})
清单 11-20
为算法预测结果指定回调函数
```

### 为算法的截距和系数指定回调函数

清单 11-21 为算法的截距和系数指定了一个回调函数。首先，它通过执行 `read_json()` 方法加载自变量和因变量。然后，它对数据进行预处理，训练普通最小二乘算法，生成截距和系数，并将其传入一个表格。

```
@app.callback(Output("linear-model-intercept-and-coefficients", "children"),
[Input("independent-variables-values", "data")],
[State("dependent-variable-value", "data")])
def linear_model_intercept_and_coefficients(independent_variable, dependent_variable):
ind_variable = pd.read_json(independent_variable, orient = "split")
dep_variable = pd.read_json(dependent_variable, orient = "split")
ind_dep_variables = pd.concat([ind_variable, dep_variable], axis = 1)
x = ind_dep_variables.iloc[:,0: -1].values
y = ind_dep_variables.iloc[::, -1].values
y = np.array(y)
x_train, x_test, y_train, y_test = train_test_split(x , y, test_size = 0.2, shuffle = False)
linear_model = LinearRegression(n_jobs = -1)
linear_model.fit(x_train, y_train)
linear_model_predictions = linear_model.predict(x_test)
labels = str("Coef_") + ind_variable.columns
intercept = pd.DataFrame(pd.Series(linear_model.intercept_))
intercept.columns = ["Intercept"]
coefficients = pd.DataFrame(linear_model.coef_).transpose()
coefficients.columns = labels
intercept_coefficients = pd.concat([intercept, coefficients],axis=1).transpose()
intercept_coefficients.columns = ["Values"]
intercept_coefficients = intercept_coefficients.reset_index()
data = intercept_coefficients.to_dict("rows")
columns = [{"name": i, "id": i,} for i in (intercept_coefficients.columns)]
return dt.DataTable(data = data, columns = columns, style_table = {"overflow": "auto",
"striped":"True",
"bordered":"True",
"hover":"True"})
清单 11-21
为算法的截距和系数指定回调函数
```



### 为算法的评估结果指定回调函数

清单 11-22 为算法的评估结果指定了一个回调函数。首先，它通过实现 `read_json()` 方法来加载自变量和因变量。之后，它对数据进行预处理，训练普通最小二乘算法并生成预测结果。最后，它构建了一个包含算法性能相关结果的表格。

```
@app.callback(Output("linear-model-evaluation", "children"),
[Input("independent-variables-values", "data")],
[State("dependent-variable-value", "data")])
def linear_model_evaluation(independent_variable, dependent_variable):
ind_variable = pd.read_json(independent_variable, orient = "split")
dep_variable = pd.read_json(dependent_variable, orient = "split")
ind_dep_variables = pd.concat([ind_variable, dep_variable], axis = 1)
date = ind_dep_variables.index
x = ind_dep_variables.iloc[:,0: -1].values
y = ind_dep_variables.iloc[::, -1].values
y = np.array(y)
x_train, x_test, y_train, y_test = train_test_split(x , y, test_size = 0.2, shuffle = False)
linear_model = LinearRegression(n_jobs = -1)
linear_model.fit(x_train, y_train)
linear_model_predictions = linear_model.predict(x_test)
mean_absolute_error = metrics.mean_absolute_error(y_test, linear_model_predictions)
mean_squared_error = metrics.mean_squared_error(y_test, linear_model_predictions)
root_mean_squared_error = np.sqrt(MSE)
R2 = metrics.r2_score(y_test, linear_model_predictions)
explained_variance_score = metrics.explained_variance_score(y_test, linear_model_predictions)
mean_gamma_deviance = metrics.mean_gamma_deviance(y_test, linear_model_predictions)
mean_poisson_deviance = metrics.mean_poisson_deviance(y_test, linear_model_predictions)
linear_model_evaluation = [[mean_absolute_error, mean_squared_error, root_mean_squared_error,
R2, explained_variance_score, mean_gamma_deviance, mean_poisson_deviance]]
linear_model_evaluation_data = pd.DataFrame(linear_model_evaluation,
index = ["Values"],
columns = ["Mean absolute error", "Mean squared error", "Root mean squared error",
"R2", "Explained variance score", "Mean gamma deviance", "Mean Poisson deviance"])
data = linear_model_evaluation_data.to_dict("rows")
columns = [{"name": i, "id": i,} for i in (linear_model_evaluation_data.columns)]
return dt.DataTable(data = data, columns = columns, style_table = {"overflow": "auto",
"striped":"True",
"bordered":"True",
"hover":"True"})
清单 11-22
为算法的评估结果指定回调函数
```

### 运行 Dash 应用

清单 11-23 通过实现 `run_server()` 方法并指定模式为“`external`”，同时将 `dev_tools_ui` 和 `dev_tools_props_check` 设置为 `False` 来运行 dash 应用，这样在运行应用之前不会对其进行调试。

```
app.run_server(mode="external",
dev_tools_ui = False,
dev_tools_props_check = False)
清单 11-23
为 URL 路由指定回调函数
```

## 结论

本章介绍了如何将机器学习算法集成到 Web 应用中。它解释了开发算法的流程（即插补和预处理，包括数据分割和缩放）。请注意，线性回归算法对数据做出了强假设（即线性和正态性）。本章并未检验这些关键假设。更多信息请访问 [`www.apress.com/gp/book/9781484268698`](http://www.apress.com/gp/book/9781484268698)。

