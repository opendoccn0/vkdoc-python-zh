# 10. Dash 构建完整网站

前面的章节介绍了如何构建集成了机器学习模型的仪表板 Web 应用。本章将更进一步。阅读完本章内容后，你应该能够构建一个 Web 应用的重要页面。

代码清单 10-1 安装了本章所使用的库（即 `dash`、`dash_core_components`、`dash_html_components`、`dash_bootstrap_components` 和 `jupyter_dash`），包括 Dash 的依赖项（`Input`、`Output` 和 `State`）。

```python
import dash_table as dt
import dash
import dash_core_components as dcc
import dash_html_components as html
from dash.dependencies import Input, Output, State
import dash_bootstrap_components as dbc
from jupyter_dash import JupyterDash
```

## 首页

首页通常是网站的主页面。它为客户/用户提供与组织/个人相关的基本信息。对于组织而言，首页包含一个导航栏，其中包含指向“关于我们”页面、产品/服务页面的链接。有时，它可能包含一个登录区域。此外，还有一个包含重要信息、产品、服务的页眉，以及包含其他信息和媒体的区域。

本节将逐步说明如何构建首页。您可以单独创建每个组件，以便后续复用。

清单 10-2 通过实现 `JupyterDash()` 方法初始化 Dash 应用。该库有助于在 Jupyter Notebook 中进行原型设计。但是，对于生产环境开发，我建议您使用原始的 Dash 库（参见清单 10-3）。

```python
app = dash.Dash(external_stylesheets=[dbc.themes.MATERIA, font_awesome],
meta_tags=[{"charset":"utf-8",
"name": "viewport",
"content": "width=device-width, initial-scale=1"}])
```

```python
font_awesome = "https://use.fontawesome.com/releases/v5.8.1/css/all.css"
app = JupyterDash(external_stylesheets=[dbc.themes.MATERIA, font_awesome],
meta_tags=[{"charset":"utf-8",
"name": "viewport",
"content": "width=device-width, initial-scale=1"}])
```

清单 10-4 使用 CSS 格式指定页面样式。

```css
-
```

清单 10-5 通过实现 `NavItem()` 方法构建导航项。然后，通过实现 `NavLink()` 方法指定该项包含的名称和链接（使用 `href`）。导航项包括“`Home`”、“`What We Do`”和“`Solutions`”。

```python
nav_item1 = dbc.NavItem(dbc.NavLink("Home",
href = "#"))
nav_item2 = dbc.NavItem(dbc.NavLink("What We Do",
href = "#"))
nav_item3 = dbc.NavItem(dbc.NavLink("Solutions",
href = "#"))
```

除了清单 10-5 中指定的导航项外，我们还要包含其他导航项，其中包括一个用于释放 `DropdownMenu()` 方法的项（见图 10-1）。

![../images/521065_1_En_10_Chapter/521065_1_En_10_Fig1_HTML.jpg](img/521065_1_En_10_Fig1_HTML.jpg)

图 10-1 带有下拉菜单的导航项

```python
dropdown_solutions = dbc.DropdownMenu(
children=[
dbc.DropdownMenuItem("Economic Analysis"),
dbc.DropdownMenuItem(divider = True),
dbc.DropdownMenuItem("Environment Analysis"),
dbc.DropdownMenuItem(divider = True),
dbc.DropdownMenuItem("Forecasting"),
],
nav = True,
in_navbar = True,
label="Solutions",
color="dark",
)
```

清单 10-7 通过实现 `Card()` 方法构建卡片。每张卡片都包含对组织整体情况的一些见解。

```python
app_features1 = dbc.Card([
dbc.CardBody([
html.H4("Insights", className  = "card-title"),
html.P("Gain insights into the market and global economy",
className = "card-text")
])],
className = "col-sm d-flex",)
app_features2 = dbc.Card([
dbc.CardBody([
html.H4("Discover", className = "card-title"),
html.P("Identify, measure economic and social events and factors",
className = "card-text")
])],
className = "col-sm d-flex")
app_features3 = dbc.Card([
dbc.CardBody([
html.H4("Forecast", className = "card-title"),
html.P("Project future market conditions and trends.",
className = "card-text")])],
className = "col-sm d-flex")
```

清单 10-8 对清单 10-7 中创建的卡片进行分组。结果如图 10-2 所示。

![../images/521065_1_En_10_Chapter/521065_1_En_10_Fig2_HTML.png](img/521065_1_En_10_Fig2_HTML.png)

图 10-2 分组的卡片

```python
app_features = dbc.Card([
dbc.CardBody([
dbc.Row([
dbc.Col([], width = 2),
dbc.Col([
html.H1("App Features"),
html.Br(className="my-2"),
html.P("WorldViewers uses cutting-edge to help clients understand world.")],
width = 3)
]
),
dbc.Row([
dbc.Col(
[
app_features1
]
),
dbc.Col(
[
app_features2
]
),
dbc.Col(
[
app_features1
]
)
]
)
]
)
]
)
```

清单 10-9 构建卡片以指定组织的价值主张（见图 10-3）。请注意它如何应用 `Rows()` 和 `Cols()` 来定位项目。

![../images/521065_1_En_10_Chapter/521065_1_En_10_Fig3_HTML.png](img/521065_1_En_10_Fig3_HTML.png)

图 10-3 分组的卡片

```
value_proposition = dbc.Card([
dbc.CardBody([
dbc.Row([
dbc.Col([],width=6),
dbc.Col([
html.H2("Economic and Social Analysis on the go.",
style = {"color":"white"}),
html.P("Gain insights and control assets 24/7 on our app, so you can experience professional-level economic and social analysis features on the move.",
style = {"color":"white"})],
width = 5),
dbc.Col([],
width = "auto")
]
)
]
)
],
color="dark"
)
```

清单 10-9 创建卡片

此外，清单 10-10 构建了一张卡片，用于包含与组织产品/服务相关的部分。

```
subscribe_email_input = dbc.FormGroup(
[
dbc.Col(
dbc.Input(
type = "email",
id = "subscribe-email",
placeholder = "Enter email"
),
width = 10,
),
],
row = True,
)
subscribe_button = html.Div(
[
dbc.Button("Subscribe",
color = "dark",
outline = True),
]
)
```

清单 10-10 创建新闻通讯订阅部分

清单 10-11 对清单 10-10 中创建的输入框和按钮进行分组（见图 10-4）。

![../images/521065_1_En_10_Chapter/521065_1_En_10_Fig4_HTML.png](img/521065_1_En_10_Fig4_HTML.png)

图 10-4 新闻通讯订阅

```
subscribe_card = dbc.Card([
dbc.CardBody([
dbc.Row([
dbc.Col([], width = 5),
dbc.Col([
html.H4("Subscribe to Our Newsletter")],
width = 5)]),
dbc.Row([
dbc.Col([], width = 4),
dbc.Col(
[
subscribe_email_input
],
width = 4),
dbc.Col(
[
subscribe_button
],
width = 2),
html.Br()],
align = "center"),
]
)
],
style = {"padding": "2rem 1rem"})
```

清单 10-11 完成订阅卡片

清单 10-12 构建了一个用于请求演示的按钮和另一个用于登录仪表盘的按钮（见图 10-5）。

![../images/521065_1_En_10_Chapter/521065_1_En_10_Fig5_HTML.jpg](img/521065_1_En_10_Fig5_HTML.jpg)

图 10-5 导航栏上的按钮

```
request_button = html.Div(
[
dbc.Button("Request demo",
color = "light",
outline = False,),
]
)
login_button = html.Div(
[
dbc.Button("Sign in",
color = "primary"),
]
)
```

清单 10-12 要包含在导航菜单中的按钮

清单 10-13 构建了一个导航栏，其中包含前面部分指定的导航项（即 `nav_item1`, `nav_item2`, `dropdown_solutions`, `dropdown_about`, `dropdown_resources`, `request_button`, 和 `login_button`）。图 10-6 显示了结果。

![../images/521065_1_En_10_Chapter/521065_1_En_10_Fig6_HTML.png](img/521065_1_En_10_Fig6_HTML.png)

图 10-6 最终的导航栏

```
default = dbc.NavbarSimple(
children=[nav_item1,
nav_item2,
dropdown_solutions,
request_button,
login_button],
brand="Worldviewer",
brand_href="#",
sticky="top",
className="mb-5",
color="dark",
dark=True
)
```

清单 10-13 导航栏

### 页脚导航栏

本节构建了一个包含导航项的页脚，这些导航项可将用户引导至某些链接。它可以复用预先指定的导航项和/或包含新项。清单 10-14 构建了导航项。

```
about = html.Div(
[
html.H4("关于我们", style={"color":"white"})
]
)
about_item1 = dbc.NavItem(dbc.NavLink("公司介绍",
href = "#",
style = {"color":"white"}
)
)
about_item2 = dbc.NavItem(dbc.NavLink("招贤纳士",
href = "#",
style = {"color":"white"}
)
)
about_item3 = dbc.NavItem(dbc.NavLink("常见问题",
href = "#",
style = {"color":"white"}
)
)
about_fullitems = html.Div(
[
about,
about_item1,
about_item2,
about_item3
]
)
legal = html.Div(
[
html.H4("法律声明", style={"color":"white"})
])
legal_item1 = dbc.NavItem(dbc.NavLink("使用条款",
href = "#",
style = {"color":"white"}
)
)
legal_item2 = dbc.NavItem(dbc.NavLink("反垃圾邮件政策",
href = "#",
style = {"color":"white"}
)
)
legal_item3 = dbc.NavItem(dbc.NavLink("Cookie 政策",
href = "#",
style = {"color":"white"}
)
)
legal_fullitems = html.Div([legal,
legal_item1,
legal_item2,
legal_item3])
resource = html.Div(
[
html.H4("资源中心", style={"color":"white"})
])
resource_item1 = dbc.NavItem(dbc.NavLink("信息与网络研讨会",
href = "#",
style = {"color":"white"}
)
)
resource_item2 = dbc.NavItem(dbc.NavLink("新闻与洞察",
href = "#",
style = {"color":"white"}
)
)
resource_item3 = dbc.NavItem(dbc.NavLink("学习门户",
href = "#",
style = {"color":"white"}
)
)
resource_fullitems = html.Div(
[
resource,
resource_item1,
resource_item2,
resource_item3
]
)
solutions_init = html.Div(
[
html.H4("解决方案", style={"color":"white"})
])
solutions_item1 = dbc.NavItem(dbc.NavLink("经济与金融市场研究",
href = "#",
style = {"color":"white"}
)
)
solutions_item2 = dbc.NavItem(dbc.NavLink("环境分析",
href = "#",
style = {"color":"white"}
)
)
solutions_item3 = dbc.NavItem(dbc.NavLink("预测",
href = "#",
style = {"color":"white"}
)
)
solutions_fullitems = html.Div(
[
solutions_init,
solutions_item1,
solutions_item2,
solutions_item3
]
)
```

清单 10-14 构建导航项

清单 10-15 将导航项分组，用于页脚导航栏。

```python
footer_nav = dbc.NavbarSimple(
    children=[about_fullitems,
              solutions_fullitems,
              resource_fullitems,
              legal_fullitems],
    brand="",
    brand_href="#",
    sticky="bottom",
    className="mb-5",
    color="dark",
    dark=True
)
```

清单 10-15 为页脚导航栏分组导航项。

指定版权保留作为保护知识产权的机制非常重要。清单 10-16 指定了版权部分（见图 10-7）。

![../images/521065_1_En_10_Chapter/521065_1_En_10_Fig7_HTML.jpg](img/521065_1_En_10_Fig7_HTML.jpg)

图 10-7 最终页脚导航栏

```python
copyrights = dbc.Card([
    dbc.CardBody([
        dbc.Row([
            dbc.Col([], width = 5),
            dbc.Col([
                html.P("版权所有 © 2021 WorldViewer 保留所有权利。",
                       style={"color":"dark"})
            ])
        ])
    ])
], color="light")
```

清单 10-16 版权

### 横幅

清单 10-17 构建了一个位于顶部导航栏之前的横幅（见图 10-8）。

![../images/521065_1_En_10_Chapter/521065_1_En_10_Fig8_HTML.png](img/521065_1_En_10_Fig8_HTML.png)

图 10-8 横幅

```python
banner1 = html.Img(src = app.get_asset_url("banner1.png"))
home_jumbotron = dbc.Jumbotron(
    [
        dbc.Row([
            dbc.Col([],width=2),
            dbc.Col([
                html.H4("金融与经济分析",
                        className="display-4"),
                html.H3("基于人工智能的解决方案，助力简化金融与经济分析",
                        className = "lead"),
                html.Hr(className = "my-2"),
                html.H3("革新您对经济分析的思考方式"),
                html.P(dbc.Button("申请演示",
                                  color = "dark",
                                  outline = True),
                       className = "lead")
            ])
        ])
    ]
)
```

清单 10-17 横幅

清单 10-18 指定了应用的内容和布局。

```python
content = html.Div(id = "page-content")
app.layout = html.Div(
    [
        default, home_jumbotron, app_features,
        value_proposition, subscribe_card, footer_nav,
        copyrights, content]
)
```

清单 10-18 指定内容与应用布局

### 小屏幕导航折叠的回调

清单 10-19 构建了一个在小屏幕上折叠的回调。

```python
def toggle_navbar_collapse(n, is_open):
    if n:
        return not is_open
    return is_open

for i in [1, 2, 3]:
    app.callback(
        Output(f"navbar-collapse{i}", "is_open"),
        [Input(f"navbar-toggler{i}", "n_clicks")],
        [State(f"navbar-collapse{i}", "is_open")],
    )(toggle_navbar_collapse)
```

清单 10-19 小屏幕导航折叠的回调

清单 10-20 运行 Dash 应用（见图 10-9）。

```python
app.run_server(mode="external",
               dev_tools_ui=False,
               dev_tools_props_check=False)
```

清单 10-20 运行 Dash 应用

## 主页

![../images/521065_1_En_10_Chapter/521065_1_En_10_Fig9_HTML.jpg](img/521065_1_En_10_Fig9_HTML.jpg)

图 10-9 主页

## 联系我们

联系页面允许用户向组织发送消息。它还允许用户指定其联系方式，以便组织能够做出相应回复。

清单 10-21 对应用进行了初始化。

```python
font_awesome = "https://use.fontawesome.com/releases/v5.8.1/css/all.css"
app = JupyterDash(external_stylesheets=[dbc.themes.MATERIA, font_awesome],
                  meta_tags=[{"charset":"utf-8",
                              "name": "viewport",
                              "content": "width=device-width, initial-scale=1"}])
```

清单 10-21 初始化应用

清单 10-22 使用 CSS 格式指定了页面样式。

```python
CONTENT_STYLE = {
    "margin-left": "16rem",
    "margin-right": "0.5rem",
    "padding": "0.5rem 0.5rem",
    "background-color": "white"
}
```

清单 10-22 内容样式

清单 10-23 指定了各个组件（即 `country_list`、`full_name`、`last_name`、`email_input`、`phone_number` 和 `textareas`）。输入组件包含占位符文本，用于告知用户应执行的操作。

```
country_list = dbc.FormGroup(
[
dbc.Label("国家", html_for="example-password-row", width=3),
dbc.Col(
dbc.Select(
id="select",
options=[
{"label": "南非", "value": "1"},
{"label": "美国", "value": "2"},
{"label": "以色列", "value": "3"},
],
)
),
],
row=True)
email_input = dbc.FormGroup(
[
dbc.Label("电子邮件",
html_for = "email-input",
width=3),
dbc.Col(
dbc.Input(
type="email",
id = "contact-password-input",
placeholder = "输入电子邮件"
),
width=10,
),
],
row=True,
)
full_name = dbc.FormGroup(
[
dbc.Label("全名",
html_for = "fullname-input",
width=3),
dbc.Col(
dbc.Input(
id = "contact-full-name",
placeholder="输入全名",
bs_size="md",
className="mb-3"),
width=10,
),
],
row=True,
)
last_name = dbc.FormGroup(
[
dbc.Label("姓氏",
html_for="example-password-row",
width = 3),
dbc.Col(
dbc.Input(
id = "concat-last-name",
placeholder = "输入姓氏",
bs_size="md",
className="mb-3"),
width=10,
),
],
row=True,
)
phone_number = dbc.FormGroup(
[
dbc.Label("电话",
html_for = "contact-phone-number",
width = 3),
dbc.Col(
dbc.Input(
id = "contact-phone-number",
type = "number",
placeholder = "输入电话号码",
bs_size = "md",
className = "mb-3"),
width = 10,
),
],
row=True,
)
buttons = html.Div(
[
dbc.Button("发送",
id = "conctact-send-button",
color = "primary",
block = True),
]
)
textareas = dbc.FormGroup(
[
dbc.Label("消息",
html_for="contact-textarea",
width = 3),
dbc.Col(
dbc.Textarea(
id = "contact-textarea",
bs_size = "lg",
placeholder = "输入消息"
),
width=10,
),
],
row=True,
)
```

清单 10-23 创建表单

清单 10-24 对清单 10-23 中创建的组件（即 `country_list`、`full_name`、`last_name`、`email_input`、`phone_number` 和 `textareas`）进行了分组。

```
header = html.H2("联系我们")
form = dbc.Form([header,
html.Br(),
country_list,
full_name,
last_name,
email_input,
phone_number,
textareas,
html.Br(),
buttons])
card_form = dbc.Card(dbc.CardBody([form],
),style={"margin-left": "22rem",
"margin-right": "22rem",
"margin-top": "8rem",
"margin-bottom": "3rem",
"padding": "0.5rem 0.5rem",
"background-color": "white"})
copyrights = dbc.Card([
dbc.CardBody([
dbc.Row([
dbc.Col([],width=5),
dbc.Col([
html.P("版权所有 © 2021 Worldviewer 保留所有权利。",
style = {"color":"dark"}
)
]
)
]
)
]
)
],
color="light")
contactus_jumbotron = dbc.Jumbotron(
[
card_form,
]
)
```

清单 10-24 分组“联系我们”组件

清单 10-25 指定了应用的内容和布局。

```
content = html.Div(id = "page-content")
app.layout = html.Div(
[
contactus_jumbotron,
copyrights,
content
]
)
```

清单 10-25 指定内容与应用布局

清单 10-26 运行应用（见图 10-10）。

![../images/521065_1_En_10_Chapter/521065_1_En_10_Fig10_HTML.png](img/521065_1_En_10_Fig10_HTML.png)

图 10-10 联系我们

```
app.run_server(mode = "external",
dev_tools_ui = False,
dev_tools_props_check = False)
```

清单 10-26 运行应用

## 账单/结账

账单/结账页面允许用户提供其银行卡详细信息及支付信息，以便通过支付网关处理交易。如果网站销售产品，这一点至关重要。

清单 10-27 构建了账单/结账页面的组件（即 `header_banking_details`、`name_on_card`、`credit_card_number`、`cvv_input` 和 `buttons`）。每个输入组件都包含一个占位符，告知用户应输入的信息。

```
name_on_card = dbc.FormGroup(
[
dbc.Label("持卡人姓名",
html_for = "bank-card-name",
width = 3),
dbc.Col(
dbc.Input(
id = "bank-card-name",
placeholder = "输入持卡人姓名",
bs_size = "md",
className = "mb-3"),
width=10,
),
],
row = True,
)
credit_card_number = dbc.FormGroup(
[
dbc.Label("卡号",
html_for = "bank-card-number",
width = 3),
dbc.Col(
dbc.Input(
id = "bank-card-number",
placeholder = "输入信用卡号",
bs_size = "md",
className = "mb-3"),
width = 10,
),
],
row  =True,
)
cvv_input = dbc.FormGroup(
[
dbc.Label("CVV",
html_for = "bank-cvv",
width = 3),
dbc.Col(
dbc.Input(
id = "bank-cvv",
placeholder = "月/年",
bs_size = "md",
className = "mb-3"),
width = 10,
),
],
row = True,
)
check_button = html.Div(
[
dbc.Button("结账",
id = "check-out-button",
color = "primary",
block = True),
]
)
radioitems = dbc.FormGroup(
[
dbc.Label("支付选项"),
dbc.RadioItems(
options=[
{"label": "信用卡", "value": 1},
{"label": "借记卡", "value": 2},
],
value = 1,
id = "radioitems-input",
),
]
)
header_billing = html.H2("账单地址")
header_banking_details = html.H2("银行详细信息")
baking_details = dbc.Card([
dbc.CardBody([])])
forgot_password = html.Label(['',
html.A('忘记密码',
href = '#')])
form = dbc.Form(
[
header_billing,
radioitems,
]
)
```

清单 10-27 账单/结账组件

清单 10-28 对账单/结账表单的组件（即 `header_banking_details`、`name_on_card`、`credit_card_number`、`cvv_input` 和 `buttons`）进行了分组。

```
form2 = dbc.Form(
[
header_banking_details,
name_on_card,
credit_card_number,
cvv_input,
html.Br(),
check_button
]
)
card_form = dbc.Card([
dbc.CardBody([form,
html.Br(),
form2]),
style = {"margin-left": "22rem",
"margin-right": "22rem",
"margin-top": "8rem",
"margin-bottom": "3rem",
"padding": "0.5rem 0.5rem",
"background-color": "white"}])
copyrights = dbc.Card([
dbc.CardBody([
dbc.Row([
dbc.Col([], width = 5),
dbc.Col([
html.P("版权所有 © 2021 Worldviewer 保留所有权利。",
style = {"color":"dark"}
)
]
)
]
)
]
)
],
color="light")
checkout_jumbotron = dbc.Jumbotron(
[
card_form,
]
)
```

清单 10-28 分组账单/结账组件

清单 10-29 指定了应用的内容和 Dash Web 应用布局。

```
content = html.Div(id="page-content")
app.layout = html.Div(
[
checkout_jumbotron,
copyrights,
content
]
)
```

清单 10-29 指定内容与应用布局

清单 10-30 运行应用（见图 10-11）。

![../images/521065_1_En_10_Chapter/521065_1_En_10_Fig11_HTML.png](img/521065_1_En_10_Fig11_HTML.png)

图 10-11 结账

```
app.run_server(mode = "external",
dev_tools_ui = False,
dev_tools_props_check = False)
```

清单 10-30 运行应用

## 总结

本章向您介绍了基于 Dash Bootstrap 组件、Dash HTML 组件以及一些基本 CSS 样式功能开发完整网站的基础知识。接下来，您可以加入 JavaScript 和其他语言，包括其他 Web API，来开发理想的网站。W3Schools 是一个理想的入门起点。