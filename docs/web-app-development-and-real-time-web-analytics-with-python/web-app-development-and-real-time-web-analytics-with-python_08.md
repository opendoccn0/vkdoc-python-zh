# 8. 构建实时 Web 应用

本章将及时介绍如何使用 Python 构建表面上的实时交互式 Web 应用，其中包含响应式导航栏、侧边栏、图表、表格、回调和 URL 路由。在阅读本章的独特内容后，您应能熟练地通过实现以 HTML 和 Bootstrap 技术（即 Dash、Dash Core Components、Dash HTML Components 和 Dash Bootstrap Components）为核心的关键 Web 框架，并结合 Plotly 交互式图表库，来开发功能完善且响应迅速的仪表盘式 Web 应用。它充分介绍了使用 CSS 进行自定义 Web 应用的整体方法。并且包含了搜索、报告生成和下载等功能。

请使用以下提示来学习本章。

提示

确保为每个组件分配一个 ID，以便可以重复使用它。

合并一个 CSS 文件或在 Dash 应用中指定它，以控制组件的样式和行为，而无需为每个组件重写 CSS 代码。或者，使用 Bootstrap 主题模板。

要安装此示例所需的依赖项，请访问源代码文件夹，并使用 `pip install -r requirements.txt`。另请参阅代码清单 8-1。

## Dash 应用结构

图 8-1 展示了一种为 Dash Web 应用构建代码的方法。

![../images/521065_1_En_8_Chapter/521065_1_En_8_Fig1_HTML.png](img/521065_1_En_8_Fig1_HTML.png)

图 8-1

构建 Dash 应用代码

图 8-1 展示了以下步骤：导入关键依赖项，初始化 Dash Web 应用并指定主题，构建组件，指定应用布局和内容，然后运行应用。

## 导入关键依赖项

构建 Dash Web 应用的第一步涉及导入关键依赖项。

代码清单 8-1 导入关键依赖项以设计一个最优的 Web 应用。

```
import pandas as pd
import dash_table as dt
import plotly
import plotly.express as px
import plotly.graph_objects as go
import plotly.io as pio
pio.templates.default = "simple_white"
import dash
import dash_core_components as dcc
import dash_html_components as html
from dash.dependencies import Input, Output, State
import dash_bootstrap_components as dbc
from dash_extensions import Download
from dash_extensions.snippets import send_data_frame
from jupyter_dash import JupyterDash
from pandas_datareader import wb
import wbdata
import re
代码清单 8-1
导入关键依赖项
```

下一部分介绍了一种将搜索功能集成到应用中的策略，该组件允许用户从源自 Microsoft Excel 文件文档的选项列表中搜索并选择一个国家以及一个指标。

代码清单 8-2 通过使用 pandas 库的 `read_excel()` 方法提取数据。它捕获列表中国家的符号和名称，通过使用 pandas 库的 `append()` 方法，将其作为 Dash 应用搜索下拉菜单中的 `options`。

表 8-1 突出显示了 Microsoft Excel 文件文档中包含的数据。

表 8-1

国家列表

|   | Unnamed: 0 | Name |
| --- | --- | --- |
| **Symbol** |   |   |
| **ABW** | 0 | Aruba |
| **AFG** | 1 | Afghanistan |
| **AFR** | 2 | Africa |
| **AGO** | 3 | Angola |
| **ALB** | 4 | Albania |
| **...** | ... | ... |
| **XZN** | 292 | Sub-Saharan Africa excluding South Africa and ... |
| **YEM** | 293 | Yemen, Rep. |
| **ZAF** | 294 | South Africa |
| **ZMB** | 295 | Zambia |
| **ZWE** | 296 | Zimbabwe |

```
country_ticker = pd.read_excel(r"filepath\list_of_countries.xlsx")
country_ticker = country_ticker.set_index("Symbol")
country_options = []
for country_tic in country_ticker.index:
country_options.append({"label":"{} {}".format(country_tic, country_ticker.loc[country_tic]["Name"]), "value":country_tic})
代码清单 8-2
提取国家搜索选项
```

代码清单 8-3 通过使用 pandas 库的 `read_excel()` 方法提取数据。随后，它捕获列表中指标的符号和名称，通过使用 pandas 库的 `append()` 方法，将其作为 Dash 应用搜索下拉菜单中的选项。

表 8-2 突出显示了 Microsoft Excel 文件文档中包含的数据。

表 8-2

指标列表

|   | Name |
| --- | --- |
| **Symbol** |   |
| **AG.AGR.TRAC.NO** | Agricultural machinery, tractors |
| **AG.CON.FERT.PT.ZS** | Fertilizer consumption (% of fertilizer produc... |
| **AG.CON.FERT.ZS** | Fertilizer consumption (kilograms per hectare ... |
| **AG.LND.AGRI.K2** | Agricultural land (sq. km) |
| **AG.LND.AGRI.ZS** | Agricultural land (% of land area) |
| **...** | ... |
| **VC.IDP.TOCV** | Internally displaced persons, total displaced ... |
| **VC.IHR.PSRC.FE.P5** | Intentional homicides, female (per 100,000 fem... |
| **VC.IHR.PSRC.MA.P5** | Intentional homicides, male (per 100,000 male) |
| **VC.IHR.PSRC.P5** | Intentional homicides (per 100,000 people) |
| **VC.PKP.TOTL.UN** | Presence of peace keepers (number of troops, p... |

```
global_ind_ticker = pd.read_excel(r"filepath\global_ind.xlsx")
global_ind_ticker = global_ind_ticker.set_index("Symbol")
global_ind_options = []
for global_ind_tic in global_ind_ticker.index:
global_ind_options.append({"label":"{} {}".format(global_ind_tic, global_ind_ticker.loc[global_ind_tic]["Name"]), "value":global_ind_tic})
代码清单 8-3
提取指标搜索选项
```



### 加载外部 CSS 文件

清单 8-4 从流行的 CSS 提供商 Bootstrap（[`https://getbootstrap`.`com/docs/5.1/getting-started/introduction/`](https://getbootstrap.com/docs/5.1/getting-started/introduction/)）中提取了一个 CSS 文件。或者，使用其他 CSS 提供商，例如 Font Awesome（[`https://use.fontawesome.com/releases/v5.8.1/css/all.css`](https://use.fontawesome.com/releases/v5.8.1/css/all.css)）。

```
get_bootstrap_css = "https://cdn.jsdelivr.net/npm/bootstrap@5.0.0-beta2/dist/css/bootstrap.min.css"
清单 8-4
加载外部 CSS 文件
```

## 加载 Bootstrap 图标库

为了让 Dash Web 应用更具吸引力，你可以加入图标。清单 8-5 提取了 Bootstrap 图标库。你可以在 [`https://icons.getbootstrap`.`com`](https://icons.getbootstrap.com) 查看它。

```
get_bootstrap_icon = "https://cdn.jsdelivr.net/npm/bootstrap-icons@1.4.0/font/bootstrap-icons.css"
清单 8-5
加载 Bootstrap 图标库
```

### 初始化 Web 应用

在导入关键的 Python 库、加载 CSS 文件和图标库之后，下一步是初始化 Dash Web 应用。首先，清单 8-6 通过实现 JupyterDash 库来初始化应用。接着，它将 `external_stylesheets` 指定为清单 8-4 中加载的 Bootstrap CSS 文件和清单 8-5 中加载的图标库。

它将 `meta_tags` 指定为 “`name`”`:` “`viewport`”, “`charset`”`:`“`utf-8`”`,`“`content`”`:` “`width=device-width,initial-scale=1, shrink-to-fit=no`”，以使 Web 应用适配移动设备。

```
app = JupyterDash(external_stylesheets=[get_bootstrap_css, get_bootsrap_icon],
meta_tags=[{"name": "viewport",
"charset":"utf-8",
"content": "width=device-width,initial-scale=1, shrink-to-fit=no"}])
清单 8-6
初始化 Web 应用
```

## 导航栏

Web 应用包含一个导航栏，它使用户能够在应用中浏览。本章演示了如何正确构建顶部导航栏和侧边导航栏的示例。首先，它构建了一个嵌入了图标的顶部导航栏。

### 顶部导航栏

本章的顶部导航栏包含三个导航项：警报和通知（将用户路由到“警报和通知”页面）、消息（将用户路由到收件箱）和个人资料（释放一个下拉菜单，包含编辑个人资料、账户设置、账单和退出等项；每个项都有自己的链接）。除此之外，它还包含一个用于隐藏和显示侧边导航栏的切换开关。

#### 警报和通知

清单 8-7 通过实现 `dash_bootstrap_components` 库中的 `NavLink()` 方法来构建警报和通知。它将 `className` 指定为 “`bi bi-alarm`” 以从 Bootstrap 图标库中提取一个图标，然后将 `font-size` 指定为 “`20px`”，`color` 指定为 “`gray`”，`width` 指定为 “`auto`” 以根据用户设备启用自动缩放（见图 8-2）。同样，它将 URL 指定为 `page-1/1`。请注意，ID 被指定为 “`submenu-1-collapse`”，下一个导航项被指定为 “`submenu-2-collapse`”。指定 ID 使您能够一次性对所有组件进行 URL 路由，而不是为每个组件编写单独的代码行。

![../images/521065_1_En_8_Chapter/521065_1_En_8_Fig2_HTML.png](img/521065_1_En_8_Fig2_HTML.png)

图 8-2

警报和通知

```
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
清单 8-7
警报和通知
```

#### 消息

清单 8-8 通过实现 `dash_bootstrap_components` 库中的 `NavLink()` 方法来构建消息。首先，它将 `className` 指定为 “`bi bi-envelope`” 以从 Bootstrap 图标库中提取一个图标。接下来，它将 `font-size` 指定为 “`20px`”，`color` 指定为 “`gray`”，`width` 指定为 “`auto`” 以根据用户设备启用自动缩放（见图 8-3）。此外，它将 URL 指定为 `page-1/2`。

![../images/521065_1_En_8_Chapter/521065_1_En_8_Fig3_HTML.png](img/521065_1_En_8_Fig3_HTML.png)

图 8-3

消息

```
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
清单 8-8
消息
```

#### 个人资料

清单 8-9 通过实现 `dash_bootstrap_components` 库中的 `dbc.DropdownMenu()` 方法来构建一个名为*个人资料*的导航项（见图 8-4）。下拉菜单包含以下项：编辑个人资料、隐私与安全、账户设置、账单和退出，每个项都包含自己的链接（参见 `href`）。下拉菜单的方向是 “`left`”。

![../images/521065_1_En_8_Chapter/521065_1_En_8_Fig4_HTML.png](img/521065_1_En_8_Fig4_HTML.png)

图 8-4

个人资料

```
profile = dbc.DropdownMenu(
children=[
dbc.DropdownMenuItem("Edit Profile",
href = "/page-4/1"),
dbc.DropdownMenuItem("Privacy & Safety",
href = "/page-4/2"),
dbc.DropdownMenuItem("Account Settings",
href = "/page-4/3"),
dbc.DropdownMenuItem("Billing",
href = "/page-4/4"),
dbc.DropdownMenuItem(divider = True),
dbc.DropdownMenuItem("Sign Out",
href = "/page-4/5"),
],
nav = True,
in_navbar = True,
className = "bi bi-person",
direction = "left",
style = {"font-size" : "20px"},
id = "responsivemenu-5-collapse"
)
清单 8-9
个人资料
```



#### 带切换按钮的导航栏

本节将开发一个带切换按钮的导航栏。*切换*按钮可以折叠项目（即响应式侧边导航栏）。它使用户能够轻松地通过移动设备导航应用，而无需在屏幕上显示所有组件，因为笔记本电脑/台式机显示器与移动设备的屏幕宽度不同。在本章中，它用于隐藏和显示响应式侧边导航栏（见图 8-5）。

![../images/521065_1_En_8_Chapter/521065_1_En_8_Fig5_HTML.png](img/521065_1_En_8_Fig5_HTML.png)

图 8-5

导航栏

清单 8-10 通过实现 `dash_bootstrap_components` 库中的 `Navbar()` 方法，完成了带切换按钮的顶部导航栏（见图 8-5）。它将 `className` 指定为“`navbar-toggler-icon`”，并将 `n_clicks`（点击次数）指定为 `0`。将 `n_clicks` 指定为 `0` 可确保在用户点击按钮之前不会发生任何操作。除此之外，它还通过将“`padding`”指定为“`1rem 0rem`”来在下拉菜单中的项目之间创建间距，并将导航栏的颜色指定为“`white`”。

注意

存在用于间距的空列。Bootstrap 构建在响应式网格系统之上，该系统使用列（最大宽度为 12）和行来定位应用中的组件。

```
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
清单 8-10
导航栏
```

### 指定响应式侧边导航栏

除了顶部导航栏之外，还在应用中包含一个侧边导航栏，其中包含顶部导航栏中未包含的项目。首先，指定 CSS。清单 8-11 指定了侧边导航栏的 CSS 代码。它还将 `background-color` 指定为“`#f8f9fa`”（浅灰色），并将 `padding`（元素之间的间距）指定为“`0.5rem 1rem`”。

```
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
清单 8-11
可见侧边导航栏 CSS 代码
```

确保侧边导航栏在点击切换按钮时隐藏和显示的最佳方法是为侧边指定单独的 CSS 代码。本章的回调部分将确保侧边导航栏在点击切换按钮时隐藏和显示。

清单 8-12 指定了用于隐藏和显示侧边导航栏的 CSS 代码。清单 8-11 和清单 8-12 中 CSS 代码的主要区别在于，清单 8-12 将“`left`”指定为“`-16rem`”，这会隐藏侧边导航栏。

```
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
清单 8-12
隐藏侧边导航栏 CSS 代码
```

## 指定 Web 应用 CSS 代码

导入关键依赖项、初始化应用以及开发导航栏之后，接着开发应用的内容。内容可能包含交互式表格和图表，包括组件。

清单 8-13 指定了 Dash 应用内容的 CSS 代码。

```
APP_CONTENT_STYLE = {
"transition" : "margin-left .5s",
"margin-left" : "14.5rem",
"margin-right" : "0.5rem",
"margin-bottom" : "0.5rem",
"padding" : "0rem 0rem"
}
清单 8-13
内容 CSS 代码
```

本节开发一个 `toggle`，用于触发侧边导航栏的隐藏或显示。

为了在侧边导航栏隐藏时拉伸应用内容，将“`margin-left`”从“`14rem`”替换为“`0rem`”（见清单 8-14）。

```
APP_CONTENT_STYLE1 = {
"transition" : "margin-left .5s",
"margin-left" : "0.5rem",
"margin-right" : "0.5rem",
"margin-bottom" : "0.5rem",
"padding" : "0rem 0rem"
}
清单 8-14
内容 CSS 代码
```

## 侧边导航栏菜单和子菜单

指定侧边导航栏的 CSS 代码后，下一步是开发它必须包含的项目。

图 8-6 展示了包含子菜单的侧边导航栏菜单的结构。

![../images/521065_1_En_8_Chapter/521065_1_En_8_Fig6_HTML.png](img/521065_1_En_8_Fig6_HTML.png)

图 8-6

侧边导航栏菜单

清单 8-15 通过实现 `dash_html_components` 库中的 `NavLink()` 方法，开发了菜单和子菜单。

请注意，市场菜单的 ID 被指定为“`responsivemenu-1`”，预测器菜单的 ID 被指定为“`responsivemenu-2`”。此外，包含在“`Forecaster`”的 `Collapse()` 方法中的子菜单的 ID 是“`responsivemenu-2-collapse`”。

```
RESPONSIVE_RESPONSIVEMENU_1 = [
html.Li(
dbc.Row(
[
dbc.Col(dbc.NavLink("搜索指标",
href = "/page-1/1",
style = {"color" : "#616161"})),
],
className = "my-1",
),
style = {"cursor" : "pointer"},
id = "responsivemenu-1",
)
]
RESPONSIVE_RESPONSIVEMENU_2 = [
html.Li(
dbc.Row(
[
dbc.Col("预测器"),
dbc.Col(
[html.I(className = "bi bi-chevron-down")],
width = "auto")],
className = "my-1"),
style = {"cursor" : "pointer"},
id = "responsivemenu-2"
),
dbc.Collapse(
[
dbc.NavLink("预测指标",
href = "/page-2/1",
style = {"color" : "#616161"}),
],
id = "responsivemenu-2-collapse"
),
]
清单 8-15
开发子菜单
```

指定子菜单后，完成侧边导航栏。

清单 8-16 通过实现 `dash_bootstrap_components` 库中的 `Nav()` 并将其包含在 `Card()` 方法中，完成了侧边导航栏（见图 8-7）。

注意

它将 `vertical` 指定为 `True`，以确保项目垂直放置。

```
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
vertical = True),
html.Hr(),
dbc.Nav(
RESPONSIVE_RESPONSIVEMENU_2,
vertical = True
),
]
)
],
id = "responsivesidebar")
]
)
清单 8-16
开发侧边导航栏
```

![../images/521065_1_En_8_Chapter/521065_1_En_8_Fig7_HTML.png](img/521065_1_En_8_Fig7_HTML.png)

图 8-7

侧边导航栏



## 搜索功能

清单 8-17 通过实现 `dash_core_components` 库中的 `Dropdown()` 方法，开发了一个搜索组件。它将 `options` 指定为“`options`”，该参数已在清单 8-3 中定义。此方法的目的是避免独立创建 `options` 列表。

它将 `multi` 设置为 `False`，这意味着用户每次搜索只能选择一个国家和一个指标。同样，它将占位符（组件上显示以告知用户所需输入类型的文本）指定为“`Search country`”（`id =` “`country-symbol`”）和“`Search indicator`”（`id =` “`country-indicator`”`）。`

```
INPUT_CARD = dbc.Card([dbc.CardBody([
dbc.Row([
dbc.Col([
dbc.Label("Select country"),
html.Br(),
dcc.Dropdown(id="country-symbol",
className="border-bottom",
options=country_options,
multi=False,
placeholder="Search country")]),
dbc.Col([
dbc.Label("Select indicator"),
html.Br(),
dcc.Dropdown(id = "country-indicator",
className=  "border-bottom",
options = global_ind_options,
multi = False,
placeholder = "Search indicator")])]),
html.Br(),
dbc.Row([
dbc.Col([], width=5),
dbc.Col([
dbc.Button("Show results",
id = "worldviewer-submit-button",
color = "primary")],
width=4)])])])
清单 8-17
开发搜索组件
```

![../images/521065_1_En_8_Chapter/521065_1_En_8_Fig8_HTML.jpg](img/521065_1_En_8_Fig8_HTML.jpg)

图 8-8

搜索栏

### 创建交互式图表

为了简化用户的数据查看体验，在应用中包含交互式图表。

清单 8-18 通过实现 `dash_core_components` 库中的 `Graph()` 方法，并将其包含在 `dash_bootstrap_components` 库的 `Card()` 方法中，开发了一个基础图表。当用户选择国家和指标并点击“Show results”按钮时，该图表会更新。

本章的 `callback` 部分负责更新图表。为确保用户在操作前图表保持基础状态，它将 `displayModeBar` 设置为 `False`。

图 8-9 展示了用户选择国家和指标并点击“Shows results”按钮后的输出示例。

![../images/521065_1_En_8_Chapter/521065_1_En_8_Fig9_HTML.jpg](img/521065_1_En_8_Fig9_HTML.jpg)

图 8-9

包含交互式图表

```
INTERACTIVE_CHARTS = dbc.Row([
dbc.Col([
dbc.Card([
dbc.CardBody([
dbc.Row([
dbc.Col([
dcc.Graph(id = "worldviewer-lineplot",
figure = {"data" : [{"x" : [1 , 2], "y" : [3 , 1]}]},
config = {"displayModeBar" : False})],
width = 12)]),
dbc.Row([
dbc.Col([
dcc.Graph(id = "worldviewer-histogram",
figure = {"data" : [{"x" : [1 , 2], "y" : [3 , 1]}]},
config = {"displayModeBar" : False})],
width = 6),
dbc.Col([
dcc.Graph(id = "worldviewer-boxplot",
figure = {"data" : [{"x" : [1 , 2], "y" : [3 , 1]}]},
config = {"displayModeBar" : False})],
width = 6)],
align = "center")])],
style={"width" : "auto"})],
width=12)],
align = "center")
清单 8-18
包含交互式图表
```

### 包含交互式表格并支持生成报告和下载

另一种常见的数据展示方式是将数据制成表格。清单 8-19 通过实现 `dash_html_components` 库中的 `Div()` 方法，开发了一个空组件，并将其 `id` 指定为“`worldviewer-table`”。随后，它开发了另一个 `id` 为“`share-market-series-and-data`”的 `Div()` 方法，其中包含了清单 8-18 中的交互式图表和表格。当用户选择国家、指标并点击“Show results”按钮时，`callback` 部分会更新表格。

它通过实现 `dash_bootstrap_components` 库中的 `Button()` 方法，开发了一个用于生成报告并支持下载的按钮，并将其 `id` 指定为 `"download-original-data-button"`。按钮下方的 `dash_extensions` 库中的 `Download()` 方法（`id =` “`download-worldviewer-results`”）负责实现下载功能。

图 8-10 展示了用户点击“Show Data”按钮后的输出示例。

```
INTERACTIVE_TABLE = dbc.Row([
dbc.Col([
dbc.Button(id = "collapsemarket-worldviewer-results-button",
n_clicks = 0,
children = "Show descriptive statistics",
className = "mr-1",color="primary"),
dbc.Collapse(
dbc.Card([
dbc.CardBody([
html.Div(id = "worldviewer-table"),
html.Br(),
dbc.Row([
dbc.Col([
dbc.Button(id = "download-worldviewer-results-button",
n_clicks = 0,
children = "Download descriptive statistics",
className = "mr-1",color="primary"),
Download(id = "download-worldviewer-results")],
width = 3)])])],
style={"width" : "12",
"paper_bgcolor" : "rgba(0,0,0,0)"}),
id = "collapse-worldviewer-results")],
width = 12)])
清单 8-19
包含交互式表格并支持生成报告和下载
```

清单 8-20 使用 `Div()` 方法合并了这些组件。

```
WORDVIEWER_SUMMARY = html.Div([
dbc.Row([dbc.Col([INTERACTIVE_CHARTS])]),
dbc.Row([
dbc.Col([INTERACTIVE_TABLE])])],
id="collapse-worldviewer-page")
清单 8-20
合并组件
```

清单 8-21 使用 `Div()` 方法完成了搜索导航栏。

```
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
清单 8-21
完成搜索导航栏
```

![../images/521065_1_En_8_Chapter/521065_1_En_8_Fig10_HTML.jpg](img/521065_1_En_8_Fig10_HTML.jpg)

图 8-10

包含交互式表格

## 指定应用布局

完成 Dash 应用设计后，需要指定应用布局。为此，使用 `app.layout` 配合一个包含 `Store()` 和 `Location()` 方法的 `Div()` 方法，以使侧边导航栏具有响应式特性。

清单 8-22 指定了 Dash 应用布局。

```
content = html.Div(
id = "app-content",
style=APP_CONTENT_STYLE)
app.layout = html.Div(
[
dcc.Store(id = "responsive-sidebar-click"),
dcc.Location(id = "url"),
navbar,
RESPONSIVE_SIDE_NAVIGATION_BAR,
content,
],
)
清单 8-22
指定应用布局
```



## 指定回调函数

Dash Web 应用最关键的部分是*回调函数*，其工作原理类似于“`get-post`”方法。它包含三个关键依赖项，即：用于指定输入的 `Input()` 方法、用于指定执行操作状态的 `State()` 方法（`Input()` 方法依赖该状态来执行操作），以及用于指定输出的 `Output()` 方法。

图 8-11 简化了回调函数，它构建了一个侧边导航栏，当用户点击切换按钮时，该导航栏会隐藏或显示。

![../images/521065_1_En_8_Chapter/521065_1_En_8_Fig11_HTML.png](img/521065_1_En_8_Fig11_HTML.png)

图 8-11

回调函数示例

图 8-11 展示了当用户点击切换按钮时，侧边导航栏会隐藏或显示。

回调代码以 `@app.callback()` 开头，并在其中包含 `Input()`、`State()` 和 `Output()` 方法。对于每个方法，需要指定组件 ID 和用于操作的参数。

清单 8-23 展示了 `Input()` 方法中的组件（切换按钮）ID 为“`btn_sidebar`”，参数为“`n_clicks`”（表示点击次数）。`Output()` 方法的 ID 分别为“`sidebar`”、“`page-content`”和“`side_click`”。前两个的参数是“`style`”，最后一个的参数是“`data`”。

提示

在指定 `app.layout` 之后指定回调函数。通过将定义函数指定为 `def (): return` 来结束回调函数。

### 响应式侧边导航栏的回调函数

清单 8-23 构建了一个 `callback`，用于根据用户点击切换按钮来隐藏和显示侧边导航栏。请注意，`def()` 函数包含条件语句（`if else`）来实现侧边导航栏的隐藏和显示。

```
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
清单 8-23
响应式侧边导航栏的回调函数
```

### URL 路由的回调函数

在进行大规模 Web 应用开发时，将所有源代码放在一个 `.py` 文件中是不明智的。这会使项目管理变得困难。此外，一行代码的微小错误会影响整个文件。解决这个问题的最佳方法是将不同页面放在不同的 `.py` 文件中，并通过 URL 路由在它们之间建立连接，从而指定一个 `URL` 链接，将用户带到应用内的特定区域。

清单 8-24 通过实现 `callback()` 方法来指定 URL 路由，该方法包含一个 ID 为“`url`”、参数为“`pathname`”的 `Input()` 方法，以及一个 ID 为“`page-content`”、参数为“`children`”的 `Output()` 方法。同样，它包含一个包含条件语句（`if elif`）的 `def()` 函数，该函数将用户引导至特定的 URL。如果用户指定了无效的 URL，则会显示 404 消息。

```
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
清单 8-24
URL 路由的回调函数
```

### 为内容显示指定回调函数

清单 8-25 指定了一个回调函数，用于在用户点击“显示结果”按钮时显示内容。

```
@app.callback(Output("collapse-worldviewer-menu", "is_open"),
[Input("worldviewer-submit-button", "n_clicks")])
def toggle_collapse_worldviewer_menu(n):
return n
清单 8-25
为内容显示指定回调函数
```



### 为交互式图表指定回调函数

本节将开发一个回调函数，当用户选择一个国家、一个指标并点击搜索按钮时，更新图表。共有三个图表，因此有三个回调函数。

请注意，`def()` 函数从 `pandas-datareader` 库中提取股票数据，并将预定义日期设为当天日期。

清单 8-26 为交互式折线图指定了一个回调函数。

```
@app.callback(Output("worldviewer-lineplot", "figure"),
[Input("country-indicator", "value")],
[State("country-symbol", "value")])
def draw_worldviewer_lineplot(indicator, country):
df = wb.download(indicator = indicator, country = [country], start = 2000, end = 2021)
df_country = pd.DataFrame(df)
df_country = df_country.reset_index()
country_name = [df_country.country[0]]
ind = wbdata.get_indicator(indicator)
text = ind[0]["name"]
title = text[:text.find("(")-1]
df.columns = [title]
figure = go.Figure(data=go.Scatter(x = df_country.year,
y = df_country.iloc[::,-1],
mode = "lines",
line = dict(color = "#1266F1",
width = 4)))
figure['layout'] = {"title":  "".join(country_name) + " " + "".join(title),
"xaxis": {"anchor": "y", "domain": [0.0, 1.0],
"title": "Year"},
"yaxis": {"anchor": "x", "domain" : [0.0, 1.0],
"title": "".join(title)}}
figure['layout'].update(autosize=True,
template="simple_white",
showlegend=False)
figure.update_xaxes(rangeslider_visible=True)
return figure
清单 8-26
为交互式折线图指定回调函数
```

清单 8-27 为交互式直方图指定了一个回调函数。

```
@app.callback(Output("worldviewer-histogram", "figure"),
[Input("country-indicator", "value")],
[State("country-symbol", "value")])
def draw_worldviewer_histogram(indicator, country):
df = wb.download(indicator = indicator, country = [country], start = 2000, end=2021)
df_country = pd.DataFrame(df)
df_country = df_country.reset_index()
country_name = [df_country.country[0]]
ind = wbdata.get_indicator(indicator)
text = ind[0]["name"]
title = text[:text.find("(")-1]
df.columns = [title]
figure = px.histogram(df,
color_discrete_sequence = ["lightskyblue"])
figure['layout'] = {"title":  "",
"xaxis": {"anchor": "y", "domain": [0.0, 1.0],
"title": "".join(title)},
"yaxis": {"anchor": "x", "domain" : [0.0, 1.0],
"title": "Frequency"}}
figure["layout"].update(showlegend=False)
return figure
清单 8-27
为交互式直方图指定回调函数
```

清单 8-28 为交互式箱线图指定了一个回调函数。

```
@app.callback(Output("worldviewer-boxplot", "figure"),
[Input("country-indicator", "value")],
[State("country-symbol", "value")])
def draw_worldviewer_boxplot(indicator, country):
df = wb.download(indicator = indicator, country = [country], start = 2000, end = 2021)
df_country = pd.DataFrame(df)
df_country = df_country.reset_index()
country_name = [df_country.country[0]]
ind = wbdata.get_indicator(indicator)
text = ind[0]["name"]
title = text[:text.find("(")-1]
df.columns = [title]
figure = px.box(df,
color_discrete_sequence=["darkorange"],
points="all")
figure["layout"].update(showlegend=False)
figure['layout'] = {"title":  "",
"xaxis": {"anchor": "y", "domain": [0.0, 1.0],
"title": ""},
"yaxis": {"anchor": "x", "domain" : [0.0, 1.0],
"title": "Count"}}
return figure
清单 8-28
为交互式箱线图指定回调函数
```

### 为取消隐藏交互式表格指定回调函数

清单 8-29 为取消隐藏交互式表格指定了一个回调函数。

```
@app.callback(Output("collapse-worldviewer-results", "is_open"),
[Input("collapsemarket-worldviewer-results-button", "n_clicks")],
[State("collapse-worldviewer-results", "is_open")])
def toggle_collapse_worldviewer_results_table(n, is_open):
if n:
return not is_open
return is_open
清单 8-29
为取消隐藏交互式表格指定回调函数
```

### 为交互式表格指定回调函数

清单 8-30 开发了一个回调函数，当用户选择一个国家、一个指标并点击“显示描述性统计”按钮时，更新表格。请注意，`def()` 函数从 `pandas-datareader` 库中提取指标数据，并将预定义日期设为当天日期。

为了更新表格，它使用了 `dash_table` 库。

```
@app.callback(Output("worldviewer-table", "children"),
[Input("country-indicator","value")],
[State("country-symbol","value")])
def draw_worldviewer_table(indicator, country):
df = wb.download(indicator = indicator, country = [country], start = 2000, end = 2021)
df_country = pd.DataFrame(df)
df_country = df_country.reset_index()
country_name = [df_country.country[0]]
ind = wbdata.get_indicator(indicator)
text = ind[0]["name"]
title = text[:text.find("(")-1]
df.columns = [title]
descriptive_statistics = df.describe().transpose()
data = descriptive_statistics.to_dict("rows")
columns = [{"name": i, "id": i,} for i in (descriptive_statistics.columns)]
return dt.DataTable(data=data,columns=columns,style_table={"overflow": "auto",
"striped":"True",
"bordered":"True",
"hover":"True"})
清单 8-30
为交互式表格指定回调函数
```

### 为数据下载的回调函数指定回调函数

清单 8-31 开发了一个回调函数，当用户点击“下载描述性统计”按钮时，下载一个 Microsoft Excel 文件。请注意，`def()` 函数从 `pandas-datareader` 库中提取指标数据，并将预定义日期设为当天日期。它还应用了 `dash_extensions` 库中的 `send_frame()` 方法来启用下载功能。

```
@app.callback(Output("download-worldviewer-results", "data"),
[Input("download-worldviewer-results-button", "n_clicks")],
[State("country-indicator","value"),
State("country-symbol","value")])
def download_worldviewer_results_data(n_clicks, indicator, country):
df = wb.download(indicator = indicator, country = [country], start = 2000, end = 2021)
df_country = pd.DataFrame(df)
df_country = df_country.reset_index()
country_name = [df_country.country[0]]
ind = wbdata.get_indicator(indicator)
text = ind[0]["name"]
title = text[:text.find("(")-1]
df.columns = [title]
describe = df.describe().transpose()
return send_data_frame(df.to_excel,
filename = "".join(country_name) + " " + "".join(title) + " descriptive statistics.xlsx")
清单 8-31
为数据下载的回调函数指定回调函数
```

## 运行 Dash 应用

清单 8-32 通过实现 `run_server()` 方法并指定 `mode` 为“`external`”，同时将 `dev_tools_ui` 和 `dev_tools_props_check` 设置为 `False`，从而在运行应用前不进行调试，来运行 Dash 应用。

```
app.run_server(mode="external",
dev_tools_ui = False,
dev_tools_props_check = False)
清单 8-32
为 URL 路由指定回调函数
```

## 结论

本章介绍了一种创建 Web 应用的功能性方法，该应用包含一个顶部和侧边导航栏，能够响应用户输入。首先，介绍了一种获取 CSS 脚本以使用图标的技术。然后，提出了一种创建带有超链接的图标的方法，使用户能够从一个页面跳转到另一个页面。接着，展示了侧边栏中的战术性子菜单。除此之外，还揭示了一种在点击特定组件时折叠项目的方法。最重要的是，它让你熟悉了 `callback()` 方法，以便于实现交互响应。



