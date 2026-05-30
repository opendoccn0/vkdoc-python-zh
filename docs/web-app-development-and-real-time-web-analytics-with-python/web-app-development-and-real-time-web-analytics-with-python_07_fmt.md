# 7. Web 应用的样式与主题

本章介绍 Web 应用样式和主题的基础知识。首先，介绍如何为 HTML 网页设置样式。随后，你将了解层叠样式表（CSS），并在 Dash Web 应用的架构中调用 CSS 代码。接着，介绍 Bootstrap 技术，包括通过使用默认主题模板（包括来自外部来源的模板）来统一设置 Dash Web 应用主题的方法。最后，你将熟悉使用 `dash_bootstrap_components` 库设置 Web 应用布局的技术。

## 样式

样式使你能够自定义 HTML 页面的外观和感觉。例如，你可以指定边框、背景颜色、文本颜色、过渡效果和基本响应。第 3 章介绍了 `div` 元素。

清单 7-1 展示了一种创建 `div` 的方法。请注意，它使用 `<style> </style>` 将 `div` 设置为 `5px outset gray`，`background-color` 为 `white`，`text-align` 为 `center`。

```css
.div_1{
border: 5px outset gray;
background-color: white;
text-align: center;
}
```

Apress 图书
由 Apress 为您带来的图书

清单 7-1
Div

## 层叠样式表

CSS 是最流行的样式技术。它与 HTML 一起使用来控制页面的设计。你可以通过在 HTML 页面中包含代码或使用外部 CSS 文件来应用 CSS 进行样式设置。

清单 7-2 展示了一种在 HTML 代码中包含 CSS 代码的方法。

```css
body {background-color: gray;}
h1   {color: navy;}
p    {color: orange;}
```

一本 Apress 图书
本书向您介绍使用 Python Web 框架进行 Web 应用开发和部署的方法

清单 7-2
CSS

清单 7-3 引用了一个外部 CSS 文件。

```html
一本 Apress 图书
本书向您介绍使用 Python Web 框架进行 Web 应用开发和部署的方法
```

清单 7-3
引用 CSS 文件

清单 7-4 包含了 CSS 代码规范。如你所见，大多数参数都是不言自明的。`rem` 指定大小。如果你熟悉像素（`px`），也可以这样指定大小。像素代表填充任何数字设备屏幕的可管理元素。你可以通过操作属性来控制屏幕上的输出。例如，指定 `10px` 显示的内容比指定 `5px` 更大。指定 `10rem` 显示的内容比指定 `5rem` 更大。

```python
css_style = {"position": "fixed",
"top": 0,
"left": 0,
"bottom": 0,
"width": "14rem",
"height": "100%",
"margin-bottom": "0rem",
"padding": "0.5rem 1rem",
"background-color": "#f8f9fa"}
```

清单 7-4
CSS 代码

如果你想将清单 7-4 中的 CSS 代码应用于某个组件，请将其指定为样式（见清单 7-5）。

```python
html = Div([], style=css_style)
```

清单 7-5
调用特定 CSS

## Bootstrap

Bootstrap 是一个用于网页应用主题设计的流行库。它集成了 HTML、CSS 和 JavaScript。你无需具备丰富的 CSS 编程知识或经验。它是一个最初由 Twitter 开发的开源库。它支持响应式网格系统的设计，并提供了大量组件，其中包含一些功能。

创新的 Bootstrap 框架的一个关键特性是，它能使网页应用的特定内容无论设备如何都能进行缩放。它是基于移动设备优先的理念构建的。这一点非常令人印象深刻，因为你通常无需为移动设备重写代码。

Bootstrap 的另一种替代网页技术是 Google 的 Material Design。它专为构建用户交互而开发，更具体地说是屏幕方向。它与 Bootstrap 的主要区别在于，Material Design 更倾向于网页应用的外观。与此同时，Bootstrap 采取了一种更全面的方法，整合了组件和行为控制，包括外观控制。鉴于此，Bootstrap 覆盖的网页开发范围比 Material Design 更广。此外，它非常容易学习。你可以在 [`https://material.io/design/introduction`](https://material.io/design/introduction) 了解更多信息。

清单 7-6 从流行的 Bootstrap 主题库中引用了一个 CSS 文件。更多信息请访问 [`https://getbootstrap.com`](https://getbootstrap.com)。

```python
getbootstrap = "https://cdn.jsdelivr.net/npm/bootstrap@5.0.2/dist/css/bootstrap.min.css" rel="stylesheet" integrity="sha384-EVSTQN3/azprG1Anm3QDgpJLIm9Nao0Yz1ztcQTwFspd3yD65VohhpuuCOmLASjC" crossorigin="anonymous"
app = dash.Dash(external_stylesheets=[getbootstrap])
```

清单 7-6
引用外部 CSS 文件

如果你想使用外部库中的图标，请指定其 URL（参见清单 7-7）。在此示例中，图标来自流行的图标库 Font Awesome。

```python
FA = https://use.fontawesome.com/releases/v5.8.1/css/all.css
app = JupyterDash(external_stylesheets=[dbc.themes.MATERIA, FA])
```

清单 7-7
指定主题模板和图标库

将图标集成到网页应用的最佳方法是将图标名称指定为 `className` 参数，这样无需为每次使用重写代码即可调用 CSS 功能。例如，如果你想使用警报图标，请将 `className` 指定为 "`far fa-bell`"。同样，要包含消息图标，请使用 "`far fa-envelope`"。这适用于所有图标。在 [`https://fontawesome.com/v4.7/icons/`](https://fontawesome.com/v4.7/icons/) 了解更多关于 Font Awesome 图标的信息。

## Dash 引导（Bootstrapping）

本书使用了 `dash_bootstrap_components` 库，该库基于 Bootstrap 技术。因此，创建仪表板和网页应用不再是一件痛苦的事情。你无需具备丰富的 Bootstrap 编程知识或经验。

首先，让我们导入 Dash（参见清单 7-8）。

```python
import dash
```

清单 7-8
导入 Dash

### Dash 核心组件

`dash_core_components` 库实现了 Dash 的关键功能。首先，确保你已在环境中安装了 `dash_core_components` 库。要在 Python 环境中安装它，请使用 `pip install dash-core-components`。同样，要在 conda 环境中安装它，请使用 `conda install -c conda-forge dash-core-components`。

清单 7-9 导入了 `dash_core_components`。

```python
import dash_core_components as dcc
```

清单 7-9
导入 Dash 核心组件

### Dash Bootstrap 组件

`dash_bootstrap_components` 库实现了 Bootstrap 的功能。首先，确保你已在环境中安装了 `dash_bootstrap_components` 库。要在 Python 环境中安装它，请使用 `pip install dash-bootstrap-components`。要在 conda 环境中安装它，请使用 `conda install -c conda-forge dash-bootstrap-components`。

清单 7-10 导入了 `dash_bootstrap_components`。

```python
import dash_bootstrap_components as dbc
```

清单 7-10
Dash Bootstrap 组件

### 实现 Dash Bootstrap 组件主题化

清单 7-11 通过指定 `external_stylesheets` 参数（在此示例中，将其指定为 `BOOTSTRAP`）来获取 Dash 内的主题方案。假设有一个导航栏，结果如图 7-1 所示。

![../images/521065_1_En_7_Chapter/521065_1_En_7_Fig1_HTML.png](img/521065_1_En_7_Fig1_HTML.png)

图 7-1 导航栏

```
app = dash.Dash(external_stylesheets=[dbc.themes.BOOTSTRAP])
清单 7-11 实现 Dash Bootstrap 组件主题化
```

除了 `BOOTSTRAP`，还有其他主题，如 `CERULEAN`, `COSMO`, `CYBORG`, `DARKLY`, `FLATLY`, `JOURNAL`, `LITERA`, `LUMEN`, `LUX`, `MATERIA`, `MINTY`, `PULSE`, `SANDSTONE`, `SIMPLEX`, `SKETCHY`, `SLATE`, `SOLAR`, `SPACELAB`, `SUPERHERO`, `UNITED`, `YETI`。

应用图 7-1 中的示例。假设有一个导航栏，并且主题指定为 `DARKLY`（参见清单 7-12），结果如图 7-2 所示。

![../images/521065_1_En_7_Chapter/521065_1_En_7_Fig2_HTML.png](img/521065_1_En_7_Fig2_HTML.png)

图 7-2 导航栏

```
app = dash.Dash(external_stylesheets=[dbc.themes.DARKLY])
清单 7-12 实现 Dash Bootstrap 组件主题化
```

应用图 7-1 中的示例。假设有一个导航栏，并且主题指定为 `CERULEAN`（参见清单 7-13），结果如图 7-3 所示。

![../images/521065_1_En_7_Chapter/521065_1_En_7_Fig3_HTML.png](img/521065_1_En_7_Fig3_HTML.png)

图 7-3 导航栏

```
app = dash.Dash(external_stylesheets=[dbc.themes.CERULEAN])
清单 7-13 实现 Dash Bootstrap 组件主题化
```

或者，从外部网站提取一个 CSS 文件（参见清单 7-14）。

```
BS = "https://stackpath.bootstrapcdn.com/bootstrap/4.4.1/css/bootstrap.min.css"
app = dash.Dash(external_stylesheets=[BS])
清单 7-14 实现 Dash Bootstrap 组件主题化
```

### Dash HTML 组件

`dash_html_components` 库实现了 HTML 的功能。首先，确保你已在环境中安装了 `dash_html_components` 库。要在 Python 环境中安装它，请使用 `pip install dash-html-components`。要在 conda 环境中安装它，请使用 `conda install -c conda-forge dash-html-components`。

清单 7-15 导入了 `dash_html_components`。

```
import dash_html_components as html
清单 7-15 导入 Dash HTML 组件
```

### Dash 网页应用布局设计

在运行 Dash 网页应用之前，你需要指定其布局结构。清单 7-16 通过实现 `layout()` 方法指定了该结构。

```
from jupyterdash import JupyterDash
app = JupyterDash(__name__)
@app.route("/")
def index():
return "An Apress book"
app.layout = html.Div()
if __name__ == '__main__':
app.run(mode='offline')
清单 7-16 Dash 网页应用布局设计
```

### 响应式网格系统

布局有助于构建响应式网格系统。在构建时，请确保指定行数和列数。Bootstrap 布局包含一个宽度为 12 的行（见图 7-4）。

根据规范，请确保每行的宽度不超过 12。

```
row = html.Div([
dbc.Row(
dbc.Col([html.Div("Width = 12")],
width=12)),
dbc.Row([
dbc.Col(html.Div("Width = 6"),
width=6),
dbc.Col(html.Div("Width = 6"),
width=6)]),
dbc.Row([
dbc.Col(html.Div("Width = 4"),
width=4),
dbc.Col(html.Div("Width = 4"),
width=4),
dbc.Col(html.Div("Width = 4"),
width = 4)])])
代码清单 7-17 网格系统
```

![../images/521065_1_En_7_Chapter/521065_1_En_7_Fig4_HTML.png](img/521065_1_En_7_Fig4_HTML.png)

图 7-4 网格系统

图 7-4 展示了一个包含三行的网格。第一行包含三列，第二行包含两列，第三行包含三列。

或者，你也可以分别指定每一行（见代码清单 7-17）。

```
row1 = dbc.Row([
dbc.Col(html.Div("Width = 12"),
width=12)])
row2 = dbc.Row([
dbc.Col(html.Div("Width = 6"),
width=6),
dbc.Col(html.Div("Width = 6"),
width=6)])
row3 = dbc.Row([
dbc.Col(html.Div("Width = 4"),
width=4),
dbc.Col(html.Div("Width = 4"),
width=4),
dbc.Col(html.Div("Width = 4"),
width = 4)])
rows = html.Div([row1, row2, row3])
代码清单 7-18 网格系统
```

### 结论

本章充分介绍了使用 CSS 进行样式设计的基本要点。此外，它还及时地提供了一种整体方法，即使用 `dash_bootstrap_components` 附带的一些免费 Bootstrap 主题模板来统一设置 Web 应用的主题。

第 8 章重点介绍如何通过将 Dash 库、CSS 和 Plotly 与其他标准 Python 库集成，来开发实时 Web 分析仪表盘和 Web 应用。