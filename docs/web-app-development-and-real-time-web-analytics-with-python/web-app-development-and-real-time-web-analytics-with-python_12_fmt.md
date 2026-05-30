# 12. 在云上部署 Web 应用

本章介绍了一种部署 Web 应用的方法。首先，它总结了一个对开发、测试和调试 Python Web 框架非常有用的集成开发环境（IDE）。随后，它解释了在部署 Web 应用之前如何组织文件结构，并给出了一个改进 Web 应用部署的实践示例。

## 集成开发环境

大多数 Python 程序员、数据科学家和机器学习模型都使用 Jupyter Notebook。尽管 Jupyter Notebook 提供了许多好处，比如易于使用，但它也有其缺点。例如，它不提供强大的调试功能。

如果你打算进行开发、测试和部署，我建议你使用集成开发环境——一个能让程序员编写、组装和编码应用程序的平台。Python 编程有几种 IDE（例如，Microsoft Visual Studios、Eclipse 和 PyCharm 等）。本章使用 PyCharm IDE。首先，请确保你已在计算机上安装了 PyCharm。从 PyCharm 官方网站下载安装文件。它支持 Microsoft Windows、macOS 和 Linux。

### PyCharm

PyCharm 是一种流行的 Python IDE，支持 HTML、JavaScript 和 SQL 等。它的工作方式与其他 IDE（如 Microsoft Visual Studios）类似，但 JetBrains 逐步将其发展为用于虚拟环境管理、调试和组装 Python 编程代码的工具。除此之外，它还能很好地支持像 Anaconda 这样的发行包，Anaconda 是管理 Python 库最流行的发行包。

从 JetBrains 官方网站 ([`www.jetbrains.com/help/pycharm/installation-guide.html`](http://www.jetbrains.com/help/pycharm/installation-guide.html)) 下载 PyCharm 安装程序并安装到你的计算机上。然后，在本地计算机上安装 PyCharm 后，启动 `IDE` 并创建一个新项目。图 12-1 显示了 PyCharm IDE 中的“文件”菜单。

![../images/521065_1_En_12_Chapter/521065_1_En_12_Fig1_HTML.jpg](img/521065_1_En_12_Fig1_HTML.jpg)

图 12-1

创建新项目

## 虚拟环境

在开发更复杂的 Web 应用时，你可能需要将代码分解为相互交互的独立 Python 文件。虚拟环境可以管理脚本和库。创建虚拟环境后，安装关键库。使用 `pip` 命令行安装库。更多信息请访问 [`www.jetbrains.com/pycharm/`](http://www.jetbrains.com/pycharm/)。

图 12-2 显示了 PyCharm IDE 中的“创建项目”窗口。

![../images/521065_1_En_12_Chapter/521065_1_En_12_Fig2_HTML.jpg](img/521065_1_En_12_Fig2_HTML.jpg)

图 12-2

指定解释器：新环境

图 12-2 显示，你应该为项目指定本地目录，包括基础解释器（新的或现有的）。你可以选择创建一个 `main.py` 脚本。点击“创建”按钮后，结果如图 12-3 所示。

![../images/521065_1_En_12_Chapter/521065_1_En_12_Fig3_HTML.jpg](img/521065_1_En_12_Fig3_HTML.jpg)

图 12-3

创建虚拟环境

清单 12-1 初始化一个 Git 仓库，然后构建并激活一个虚拟环境（如果你正在使用 Heroku）。

```
$ virtualenv venv
$ git init
$ source venv/bin/activate
清单 12-1
构建并激活虚拟环境
```

## 文件结构

组织文件夹以部署 `dash` Web 应用有特定的方式。图 12-4 是 Python 虚拟环境中组织好的文件的截图。

![../images/521065_1_En_12_Chapter/521065_1_En_12_Fig4_HTML.jpg](img/521065_1_En_12_Fig4_HTML.jpg)

图 12-4

文件结构

图 12-4 显示，一个名为 `__init__` 的 Python 文件不包含任何代码。

接下来，构建一个名为 `main` 的 Python 文件，其中包含主文件的逻辑代码。然后，构建一个 `apps` 文件夹，该文件夹将包含其他 Python 文件。

## 整合海量 Python 文件

在处理大型项目时，为了更好的代码管理，你需要将代码拆分为多个应用。每个应用都必然包含一个从主应用路由而来的布局。清单 12-1 是整合海量应用的一个示例。

```
from apps import app1
清单 12-2
整合海量 Python 文件
```

清单 12-2 从 `apps` 文件夹中导入了 `app1`（参见图 12-4）。

## 托管 Web 应用

在开发和测试 Web 应用之后，下一步是将其部署到特定的主机上。对于小型 Web 应用，你可以将其托管在本地计算机上。或者，你也可以将 Web 应用托管在在线或离线的 Web 服务器上。

### Dash Enterprise

Dash 有一个名为 Dash Enterprise 的企业版，它以订阅方式提供服务。它允许你在本地 Linux 服务器以及 Google Cloud、Amazon Web Services 和 Microsoft Azure 等云平台上开发和部署 Dash Web 应用。它还提供与 Kubernetes、报告和用户分析相关的服务。

### Heroku

官方的 Heroku 平台是最流行的支持 Python 的免费云平台。它将 Web 应用部署到合适的 Linux 容器中。访问 Heroku 官方网站注册一个免费账户，即可获得 550 小时的使用时长。此外，与免费订阅相比，它还提供付费订阅服务。

其他云平台，如 Microsoft Azure、Amazon Web Services 和 Google Cloud Platform，在应用部署方面也很流行。Heroku 的主要区别在于它适用于中小型项目，而其他平台则适用于中大型项目。

为了正确部署应用，你首先需要将其部署到一个名为 Git 的流行版本控制平台。尽管 Git 通过其易用性充分提供了附加值，但其他平台提供的 Web 服务和计算能力使得扩展项目相对容易。

清单 12-3 通过执行 `$ mkdir` 和 `$ cd` 命令来构建一个文件夹，并指定了文件夹名称。

```
$ mkdir dash_web_app
$ cd dash_web_app
清单 12-3
构建文件夹
```

清单 12-4 安装了关键库。

```
$ pip install dash
$ pip install plotly
清单 12-4
安装关键库
```

清单 12-5 安装了 `gunicorn`，它通常是一个专用的 WSGI HTTP 服务器，通过定位主节点和促进请求来复制文件并安排它们用于 Web 应用部署。

```
$ pip install gunicorn
清单 12-5
安装 Gunicorn
```

清单 12-6 使用 `$ heroku` 初始化了 `dash_web_app`。接着，`$ git add.dash_web_app` 将文件添加到本地 Git 目录。随后，`$ git commit -m` 通常将 Web 应用源代码提交到本地 Git 目录。之后，`$ git push heroku master` 将 Web 应用源代码推送到 Heroku 主分支（或分支）。最后，它扩展了 Web 应用。

```
$ heroku dash_web_app
$ git add.dash_web_app
$ git commit -m
$ git push heroku master
$ heroku ps:scale web=1
清单 12-6
部署 Heroku
```

## 结论

本书到此结束，本书介绍了如何创建作为 Web 应用（集成了机器学习模型）的交互式仪表板。我相信你已经学到了足够的知识，可以将你的代码投入生产环境。

索引 `A` `append()` 方法 `B` 条形图 Bootstrap `box()` 方法 箱线图 箱须图 `Button()` 方法 `C` `Card()` 方法 层叠样式表 (`CSS`) `HTML` 代码引用 `Checklist()` 方法 等值区域图 `create_engine()` 方法 `D, E` `Dash` 部署 `Web` 应用 初始化 `Web` 应用 安装 `Web` 应用代码 `dash_bootstrap_components` `Dash` 引导组件 核心组件 `HTML` 组件 布局 主题方案 `dash_core_components` 库 `Dash Enterprise` `dash_html_components` `Dash` `Web` 应用 `Bootstrap` 图标库 外部 `CSS` 文件 关键依赖项 `DataFrame` 密度图 `Distplot` 分布图 `Div()` 方法 域名托管 托管 `Web` 托管 共享 `Web` 托管 `Web` 服务器 `Dropdown()` 方法 `F` 文件结构 `Flask` 应用代码 初始化 `Web` 应用 安装 `Jinja` `Web` 应用 `Werkzeug` `WSGI` `G` `get_series()` 方法 网格系统 国内生产总值 (`GDP`) 国民总收入 (`GNI`) `H` 热力图 直方图 分布图 `2D` 超文本标记语言 (`HTML`) 元素 按钮 `div` 文件上传 表单 标题 输入 标签 名称 数字输入 段落 `span` 文本区域 文本框 上传文件 超文本传输协议 (`HTTP`) `I` 指标 `Input()` 方法 集成开发环境 (`IDE`) 整合海量应用 交互式图表 `J, K` `Jinja` 联合图 `JupyterDash()` 方法 `JupyterDash` 库 `Jupyter Notebook` `L` 线性回归 描述性统计 算法评估结果 算法截距和系数 算法预测 相关性分析 `Dash` 应用 导航栏 交互式表格 加载因变量 加载自变量 搜索 侧边菜单/`URL` 路由 预测 训练 `Web` 应用 折线图 日志记录 表单 主页 `M` 元标记 `N, O` 导航栏 应用布局 回调函数 `CSS` 代码 `Dash` 应用 数据下载 交互式图表 交互式表格 交互式表格，取消隐藏搜索组件 交互式图表 交互式表格 侧边回调菜单 顶部警报/通知 消息 个人资料 切换按钮 取消隐藏内容 `URL` 路由 `NavItem()` 方法 `NavLink()` 方法 `P, Q` 饼图 `Plotly` 图形 深色模板 `seaborn` 模板 简单白色模板 数据制表 预处理 标准化 训练/测试数据 `PyCharm` `PyLab` 库 `Python` `Web` 框架 `R` `RadioItems()` 方法 范围滑块 范围滑块 `read_excel()` 方法 `regplot()` 方法 回归图 `S` `scatter_3d()` 方法 `scatter_matrix()` 方法 散点矩阵 散点图 安全套接层/传输层安全协议 (`SSL/TLS`) `Select()` 方法 侧边栏导航栏 `StandardScaler()` 方法 图表样式 配色方案 颜色序列 自定义轨迹 子图 旭日图 开关 `T` `Tab()` 方法 数据制表 `DataFrame` 提取 `CSV` 文件 提取 `Excel` 文件 提取 `PostgreSQL` `Pandas` 表格 `Textarea()` 方法 文本区域 `3D` 图表 `to_json()` 方法 顶部导航栏 `2D` 图表 箱线图 箱须图 密度图 热力图 直方图 联合图 折线图 `Matplotlib` 库 `PyLab` 库 回归图 散点图 小提琴图 `2D` 直方图 传输控制协议 (`TCP`) `U` `update_layout()` 方法 `update_yaxes()` 方法 `V` 小提琴图 虚拟环境 `W, X, Y, Z` `Web` 应用认证，`Flask` 库 `Web` 应用，主机 `Dash Enterprise` `Heroku` `Web` 框架 `Web` 页面 `Web` 服务器网关接口 (`WSGI`) 网站 横幅 计费/结账页面 联系页面 创建卡片 页脚 导航 分组卡片 主页 小屏幕 订阅卡片 `Web` 用户 `Werkzeug`