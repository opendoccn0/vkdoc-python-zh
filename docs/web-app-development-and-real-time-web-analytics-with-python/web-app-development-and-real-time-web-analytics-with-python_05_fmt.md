# 5. Python Web 框架与应用

第 4 章向您介绍了使用 Plotly 进行交互式可视化。本章将介绍关键的 Python Web 框架（即 Flask 和 Dash）以及它们之间的区别。除此之外，本章还提供了实用的示例，帮助您开始 Python Web 应用的开发。

首先，您必须安装 Flask 和 Dash。要在 Python 环境中安装 Flask，请使用 `pip install flask`。同样，在 conda 环境中，请使用 `conda install -c anaconda flask`。

要在 Python 环境中安装 Dash，请使用 `pip install dash`。在 conda 环境中，请使用 `conda install -c conda-forge dash`。

您还必须安装 Dash HTML 组件。在 Python 环境中，请使用 `pip install dash-html-components`。在 conda 环境中，请使用 `conda install -c conda-forge dash-html-components`。

## Web 框架

Web 框架通常由一组代码组成，用于无需大量编程即可设计和部署 Web 应用。它据称包含在后台运行的代码，从而避免您重复造轮子。有许多 Python 库（例如 Flask 和 Dash）。它们的使用取决于具体场景。本书通常使用 Dash 库来设计和部署 Web 应用。除了本书涵盖的内容之外，还有其他有用的框架（例如 Streamline 和 Bokeh）。

## Web 应用

*Web 应用*这个术语不言自明。它本质上是一个在 Web 上运行的应用。与传统应用不同，您可以通过任何能够通过 Web 浏览器有意义地连接到 Web 的设备，在任何地方访问 Web 应用。这充分展示了一种使用 Python 编程语言开发包含交互式图表和机器学习模型的 Web 应用的整体方法。

## Flask

Flask 是最流行的 Python Web 框架。它易于使用，并具有允许您在 HTML、JavaScript 和其他语言基础上进行构建的功能和元素。

### WSGI

Flask 实现了最流行的 Python 标准，用于建立 Web 浏览器与 Web 服务器之间的连接——即 Web 服务器网关接口（WSGI）。WSGI 包含两端：服务器/网关端和应用程序/框架端。

服务器/网关端负责建立与 Apache 或 Nginx Web 服务器的连接。Apache 是一个开源平台，为大数据处理、流处理和机器学习提供了许多框架。Nginx 是另一种流行的 Web 服务器。除了提供 Web 路由的网关功能外，它还执行缓存（临时存储事件输入、媒体和文件以供重用）、负载均衡（稳定流量负载的行为）和反向代理（验证缓存中信息可见性的行为）。

应用程序/框架端则构成了 Python Web 应用程序或框架的一端。

### Werkzeug

Werkzeug 基于 WSGI 构建，这意味着它建立在上述的服务器/网关端和应用程序/框架端之上。它是一个引擎，负责选择处理请求和响应的模板，以及其他任务。

### Jinja

Jinja 是 Flask Web 应用的另一个模板引擎。你的环境中应该已经安装了它。要安装 Jinja，请使用 `pip install jinja`。清单 5-1 通过实现 `template()` 方法展示了 Jinja 的基本结构。

```python
from jinja2 import Template
name = "Tshepo"
middle_name = "Chris"
tm = Template("My name is {{ name }} and my second name is {{ middle_name }}")
names = tm.render(name=name, middle_name = middle_name)
print(names)
```

Listing 5-1: Jinja Basic Structure

本书不会实现 Jinja，因为 Jinja 基于 Flask 框架，因此涵盖 Flask 就能让你理解它。无需深入了解该库。更多关于 Jinja 的信息，请访问 [`https://jinja.palletsprojects.com/en/3.0.x/`](https://jinja.palletsprojects.com/en/3.0.x/)。

### 安装 Flask

首先，导入 Flask 库及其关键依赖项，如清单 5-2 所示。

```python
from flask import Flask
```

Listing 5-2: Importing Flask

### 初始化 Flask Web 应用

在运行 Flask 应用之前，你必须先初始化它，如清单 5-3 所示。

```python
app = Flask(__name__)
```

Listing 5-3: Initializing a Flask Web App

### Flask 应用代码

导入 Flask 依赖项后，编写应用代码。清单 5-4 编写了一个 Flask 应用的 Python 代码。

```python
@app.route("/")
def index():
    return "An Apress book"
```

Listing 5-4: Flask App Code

### 部署 Flask Web 应用

编写完 Flask Web 应用的结构后，将应用部署到本地主机或云主机上。代码因主机而异。清单 5-5 支持在本地主机上部署 Flask Web 应用。将模式设置为 `offline` 可以让你离线部署 Flask Web 应用。

```python
if __name__ == '__main__':
    app.run_server(debug=True)
```

Listing 5-5: Deploy a Flask Web App on Local Host

如果打算将应用部署到外部主机并指定主机 ID，Flask 应用的端口号是 8050（`https://localhost:8050`）。

清单 5-6 将 Flask 应用部署到特定主机。

```python
if __name__ == '__main__':
    app.run_server(host='127.0.0.1', port=8050)
```

Listing 5-6: Deploy a Flask Web App on a Specific Host

## Dash

Dash 是 Plotly 家族中的一个 Web 框架。它是一个流行的 Python Web 框架，用于设计和部署仪表板。它的工作方式与 Flask 类似，但比 Flask 库更简单。本书将 Dash 库与 Plotly 一起使用。

### 安装 Dash 依赖项

导入 Flask 依赖项后，编写应用代码。清单 5-7 编写了一个 Flask 应用的 Python 代码。

```python
import dash
```

Listing 5-7: Initializing a Dash app

### 初始化 Dash Web 应用

在运行 Dash 应用之前，你必须先初始化它，如清单 5-8 所示。

```python
import dash
app = dash.Dash(__name__)
```

Listing 5-8: Initializing a Dash Web App

### Dash Web 应用代码

导入 Dash 依赖项后，编写应用代码。清单 5-9 编写了一个 Dash 应用的 Python 代码。

```python
import dash
import dash_html_components as html
from jupyter_dash import JupyterDash
from dash.dependencies import Input, Output, State
app = JupyterDash(__name__)
app.layout = html.Div(
    [
        html.H2(id = 'book-output',
                children = ''),
        html.Button('Click to here learn about what this book is about',
                    id='button')
    ],
    className = 'container')
@app.callback(
    Output('book-output', 'children'),
    [Input('button', 'n_clicks')])
def this_is_about(n_clicks):
    if n_clicks:
        return "This a book about web app development with Python"
if __name__ == '__main__':
    app.run_server(debug = True)
```

Listing 5-9: Dash App Code

### 部署 Dash Web 应用

编写完 Dash Web 应用的结构后，将应用部署到本地主机或云主机上。代码因主机而异。清单 5-10 支持在本地主机上部署 Dash 应用。

```
import dash
app = dash.Dash(__name__)
if __name__ == '__main__':
    app.run_server(debug=True)
```

**Listing 5-10: Deploy a Dash Web App on Local Host**

假设你想将应用部署到外部主机并指定主机 ID。清单 5-11 将 Dash 应用部署到特定主机。

```
if __name__ == '__main__':
    app.run_server(host='127.0.0.1', port=8050)
```

**Listing 5-11: Deploy a Dash Web App on a Specific Host**

## Jupyter Dash

Jupyter Notebook 是 Python 项目中最流行的内联笔记本。它在 Anaconda 发行平台中非常实用。像 IBM Cloud、Amazon Web Services 和 Microsoft Azure 这样的云平台也使用 Jupyter Notebook。

Jupyter Dash 是一个 Python 库，它允许你从 Jupyter Notebook 或 JupyterLab 设计 Dash 应用。首先，在你的 Python 环境中使用 `pip install jupyter-dash` 安装 Jupyter Dash。然后，要让它运行起来，请使用以下命令：`jupyter lab build`。

清单 5-12 导入 Jupyter Dash，初始化一个 Dash Web 应用，并编写代码。随后，它指定了布局。最后，部署了一个 Web 应用。

```
from jupyterdash import JupyterDash
app = JupyterDash(__name__)
app.layout = html.Div()
if __name__ == '__main__':
    app.run_server(mode="jupyterlab")
```

**Listing 5-12: Deploy a Dash Web App on a Specific Host**

默认情况下，Dash 库以调试模式运行应用，这意味着当你运行它时，它会调试代码。在开发阶段，请将 `dev_tools_ui` 设置为 `False`，并将 `dev_tools_props_check` 设置为 `False`（参见清单 5-13）。

```
app.run_server(mode = "external",
               dev_tools_ui = False,
               dev_tools_props_check = False)
```

**Listing 5-13: Deploy a Dash Web App on a Specific Host**

## 结论

本章让你熟悉了两个 Python Web 框架——Flask 和 Dash。后续章节将使用 Plotly 库和 Dash 库来创建用于 Web 应用的交互式仪表板。在继续学习后续章节之前，请确保你理解了本章中的 Dash。