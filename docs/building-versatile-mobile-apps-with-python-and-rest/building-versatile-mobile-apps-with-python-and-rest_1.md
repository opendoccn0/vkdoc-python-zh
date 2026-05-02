# 1. 从 Django 开始

“你可以完全不使用 Swift 就创建一个移动应用程序吗？”我的客户惊讶地问我。我们坐在一家咖啡馆里，我正在向他推销使用 Python 和 Django 为他创建移动应用程序的想法。“是的，这就是我们的想法，”我回答。

我不会在这里详细描述我和客户之间的整个机密对话。但你可以知道，当他得知他可以节省一些钱，不必为 iOS 和 Android 应用程序分别雇佣两个团队时，他非常兴奋。此外，作为额外的好处，我向他承诺，将有一个运行在相同 Django 引擎上并共享相同数据库的 Web 应用程序桌面版本。

在本书中，我将与你分享使用 Django 构建真正通用移动应用程序的整个过程。对我来说，Python 听起来是任何任务的天然选择。Python 因其功能性和简单性而近年来需求量很大。

如果你以前从未开发过 Web 应用程序，或者可能使用过 Django 以外的解决方案，你可能会想知道高级 Python 网络框架的所有主要特性。这就是为什么我想在本章中解释是什么让 Django 如此受欢迎，以及它为什么与其他 Web 框架相比更优越。

同时，我们将为理解 Web 应用程序的工作原理打下坚实的基础。为了做到这一点，我们将探讨 HTTP 协议和请求方法。

我保证，到第一章结束时，你将在你的电脑上运行一个 Django Web 应用程序。此外，你将很好地了解如何开始使用 Django 和 Django REST 框架。



## Django 是构建 Web 应用的最佳选择

每天有 4 亿活跃用户的 Instagram、年收入超过 40 亿美元的 Spotify、Dropbox 和 Uber，它们之间有什么共同点？答案是 Python。所有这些流行的应用程序都由易于学习和处理的 Python 驱动，Python 是 2020 年最受欢迎的编程语言。如果我们想技术上正确，我们可能应该提到 Django，这是一个用 Python 编写的、不均衡先进且灵活的 Web 框架。

Django 究竟是什么？Django 是一组 Python 模块，我们称之为 Web 框架，旨在构建 Web 应用程序。它是一个免费、开源的程序，任何人都可以使用。我经常被问到这个问题，“框架与软件库或包有什么不同？”。软件库是一组函数，但框架要更多。例如，Django 框架将 URL 映射到函数，并渲染 HTML 页面，包括处理 cookies、会话和 Web 安全性等活动。Django 于 2005 年首次公开发布，^(³) 因其“包含电池”的方法，迅速在 Web 开发者中获得了人气。

Django 的便利性在于内置的 ORM（对象关系映射），它支持关系型数据库。任何 Web 应用程序都需要的四个基本任务——创建记录、读取或检索记录、更新记录和删除记录——都需要数据库。与其他 Web 框架相比，Django 提供了一个内置的解决方案，用于组织数据集合——SQLite。尽管它的名字叫 SQLite，但它相当强大。Facebook 的第一个版本就是运行在 SQLite 上的。如果你已经有了数据库或想使用其他解决方案，Django 可以轻松处理 PostgreSQL、MySQL 和 Oracle。我听说有些人甚至使用 Django 与 NoSQL 数据库一起使用，但据我所知，Django 不支持 NoSQL。

与其他 Web 框架相比，Django 提供了诸如身份验证和授权等基本工具，仅举几个例子。相信我，你不想花时间构建自己的身份验证模块，尤其是如果你独自工作或资源有限。在 Django 中，只需几行代码，你就可以验证用户并分配角色权限。此外，Django 还提供了任何 Web 应用程序所需的特性：CSRF（跨站请求伪造）防止不希望的行为，XSS（跨站脚本）保护网页上的未授权代码脚本，以及 SQL 注入（一种代码注入技术）和阻止盗版 SQL 语句。大多数其他框架都会使用第三方解决方案来处理安全和身份验证。

正如你将在本章后面看到的那样，Django 非常容易设置和使用。Django 非常可扩展，可以处理任何规模的项目；这就是为什么它被 Instagram、YouTube、Spotify 等行业巨头广泛使用。无论你的团队规模大小，你都可以使用 Django 构建看起来专业的现代 Web 应用程序。

有一种误解认为 Django 难以理解，你必须先从一个较小的框架如 Flask 开始。在我看来，这根本不是真的，随着我们的进展，我会向你展示如何轻松开始使用 Django。

## MVC 设计模式

Django 使用 MVC（模型-视图-控制器）设计模式，这是一种传统的代码组织方式。图 1-1 展示了典型的 MVC 结构。MVC 将你的代码分为三个部分。模型是项目的核心；这是数据来源的地方。视图是应用程序与用户通信、接收输入和显示数据的部分。控制器是处理用户请求、在模型中操作数据并在视图中渲染模板的管理模块。

![../images/492392_1_En_1_Chapter/492392_1_En_1_Fig1_HTML.jpg](img/492392_1_En_1_Fig1_HTML.jpg)

图 1-1

模型-视图-控制器模式

在我们下一章开始为我们的应用程序设计模型和视图时，你将看到在 Django 中，控制器被称为视图模块。有些人发现这很令人困惑；这就是为什么官方 Django 文档在常见问题解答中有解释：“嗯，标准名称是可争议的。在我们对 MVC 的解释中，‘视图’描述的是呈现给用户的数据。这并不一定是数据看起来如何，而是哪些数据被呈现。视图描述了你看到哪些数据，而不是你如何看到它。”^(⁴)

这不会造成太大的影响。如果你是 MVC 模式的新手，或者如果你是一位经验丰富的开发者，在你尝试 Django 并看到框架如何处理和呈现数据后，你会习惯这种用法。

Django 究竟是如何工作的？我想从 URL 分派器开始。在 Django 中，它被称为 urls.py 模块，其中你配置项目中所有可能的 URL（统一资源定位符）模式和端点。当用户在屏幕顶部输入 URL 到浏览器中时，例如，[`http://yourbestapp.com/nyc`](http://yourbestapp.com/nyc)，浏览器通过互联网向你的应用程序部署的服务器发送请求，服务器将响应发送回浏览器。我们将在本章后面更详细地了解响应。

但是，当服务器收到请求时会发生什么？服务器会将你的 URL 转发到 urls.py，也称为 URL 分派器，并将 yourbestapp.com/nyc 与应用程序中的所有 URL 模式进行匹配。如果没有匹配项，则它会返回一个 404 页面未找到错误。然而，如果有完美的匹配项，它会将其映射并调用特定的视图。视图可以设计为函数或类。视图必须在 view.py 文件中定义，在 MVC 模式中扮演控制器的角色。视图将查询数据到数据库，操作这些数据，并将其作为 Web 响应返回。模型通常在 models.py 中定义为类。简单来说，模型代表数据库中的数据集合。models.py 中模型类的每个属性都代表一个数据库字段。因此，yourbestapp.com/nyc URL 将触发视图查询数据库，假设包含餐厅信息，并筛选出位于纽约市的信息。作为下一步，这些信息将作为 Web 响应发送。



## HTTP 协议

在前面的例子中，我提到了请求和网页响应，这是计算机之间相互通信的方式。通常，请求方被称为客户端，而响应方是服务器。客户端可以是网页浏览器、网页应用或试图连接到服务器的移动设备。客户端和服务器之间的通信是通过消息完成的。客户端发送一条消息，服务器用另一条消息回复，称为响应。

这种网页消息系统，请求-响应，是通过 HTTP 协议（超文本传输协议）实现的。⁵ 你可能已经注意到，在你的浏览器中，所有的网页地址都以 http:// 前缀开始。

所有 HTTP 消息都指定了它们打算执行的操作；这些操作被称为方法或有时称为动词。共有八个，但最常用的是 GET 和 POST。表 1-1 展示了 HTTP 请求方法的列表。

表 1-1

HTTP 请求方法⁶

| 方法 | 描述 |
| --- | --- |
| GET | GET 方法用于使用给定的 URI 从给定服务器检索信息。使用 GET 的请求应仅检索数据，不应对数据产生其他影响。 |
| HEAD | 与 GET 相同，但只传输状态行和头部部分。 |
| POST | POST 请求用于通过 HTML 表单将数据发送到服务器，例如客户信息、文件上传等。 |
| PUT | 用上传的内容替换目标资源的所有当前表示形式。 |
| DELETE | 根据 URI 移除目标资源的所有当前表示形式。 |
| CONNECT | 建立到由给定 URI 指定的服务器的隧道。 |
| OPTIONS | 描述目标资源的通信选项。 |
| TRACE | 在通往目标资源的路径上执行消息回环测试。 |

当客户端发送请求以读取或从服务器检索信息时，使用 GET，而当客户端向服务器发送信息时，使用 POST。例如，填写并提交表单或在社交网络上创建帖子需要使用 POST 方法。另一方面，响应消息发送状态码，指示请求是否成功，以及资源数据。最知名的状态码是 404 页面未找到，这意味着根据你的请求，内容已被移动或删除。403 代码表示用户没有权限访问信息，而 201 代码表示一切正常。你不需要知道所有状态码来构建一个网络应用。然而，了解主要组别是有益的。表 1-2 展示了 HTTP 状态码的列表。

表 1-2

HTTP 状态码列表⁷

| 代码 | 状态 |
| --- | --- |
| 1xx | 信息响应 |
| 2xx3xx4xx5xx | 成功重定向客户端错误服务器错误 |

如我之前提到的，响应消息还包括请求的数据，这些数据可能以不同的格式出现。最常用的格式是 HTML 或 JSON（JavaScript 对象表示法）。

最近，我在购买一台新冰箱时惊讶地发现，现在你可以得到一台可以在线订购食物的冰箱。这种类型的客户端，冰箱，向在线商店发送请求，不需要带有颜色和图像的 HTML。对于冰箱或任何连接到 Wi-Fi 的设备来说，纯 JSON 文本格式就足够了。另一方面，我作为客户端，会使用浏览器查看以 HTML 格式传入的数据，带有描述性的图片。

Django 是一个服务器端网络框架，这意味着它在服务器上生成一个 HTML 模板，并通过 HTTP 响应将其发送到客户端。HTML 模板对网页浏览器来说效果很好，但我们正在构建一个移动应用，我们的前端需要可网页浏览的 API（应用程序编程接口）。我们需要以文本或图像的形式在浏览器中查看信息；然而，设备和网络应用使用 API 互相交互。作为浏览器，应用程序也通过 HTTP 协议发送数据消息。设备可以通过多种方式在 WWW（万维网）上发送数据；最流行且我们将用于我们的应用的是 REST（表示状态转换）。

## RESTful API

什么是 REST？如果你在谷歌上搜索，你会找到许多文章，它们引用了 Roy Fielding 和他的博士论文，他在其中介绍了 REST 这个术语，并解释了它作为一种软件架构结构。我会尽力用简单的语言解释这个概念。

通过 HTTP 协议在客户端和服务器之间进行通信的过程，如果网络应用根据某些规则设计——称为架构风格——可能会更加高效和灵活。为了构建真正的 RESTful API，你必须遵循架构风格，并考虑一些约束。⁸ 其中最重要的是统一的接口，这意味着应用应该以清晰的方式构建，每个 URI（统一资源标识符）应该是特定的，并定义一个资源。换句话说，每个请求操作都应该有其自己的目的。

例如，如果客户端想要写一篇新帖子，那么社交媒体应用应该提供一个带有 POST 方法的端点，以创建一个新的资源。同样，当客户端发送 GET 请求时，API 会返回该资源的状态，包括标题、创建日期、实际帖子以及与该对象相关的任何其他信息，以 JSON 格式。

JSON 是目前 API 通信中最流行的格式，被所有互联网用户采用，并用于大多数 API。JSON 是一种轻量级格式，在某种程度上类似于 Python 内置的字典数据结构。如果你不熟悉字典数据结构，我肯定会推荐你学习它。

REST 架构是无状态的。无状态简单地说，客户端和服务器之间的 HTTP 消息不相互依赖，并且独立处理。服务器不保存客户端状态，并单独处理每个请求；这使得整个架构更加简单。

REST 架构和可调用的 API 将使我们的 Django 后端引擎更加灵活，能够适应所有 UI（用户界面）。如果以后需要添加桌面版本，可以使用我们在下一章将要创建的相同代码轻松实现这一点。

为了在 Django 上构建 RESTful 结构，我们将使用一个强大且易于使用的 Django REST 框架。Django REST 将处理 API 流程的基本部分——序列化或将我们的数据转换为 JSON 格式。除此之外，Django REST 还负责授权和路由。换句话说，Django REST 是专门设计来构建 RESTful 网络应用的。这正是我们为移动应用所需要的。

理论就到这里。我们已经到达了安装 Django 和 Django REST 框架的阶段。

注意

这里描述的安装过程应该适用于 Mac 和 Windows。请记住，这里提到的命令是针对 Unix 和 Linux 平台的。Windows 命令提示符可能不接受它们。我会尽力为 Windows 复制命令。我想如果你是 Windows 用户，你比我更了解它们。此外，稍后，我们需要在 iOS 模拟器或 Android 模拟器上测试我们的 React Native 移动应用。如果你计划开发 iOS 应用，你需要使用 Xcode。据我所知，无法在 Windows 上安装 Xcode。你可以在你的 PC 上运行虚拟机，但那时你仍然会使用 macOS。



## Django 安装

首先，我们需要在您的机器上启动一个虚拟环境。您可能熟悉医学术语“无菌室”；在电视剧中，如 ER，他们总是在手术前设置一个无菌室，一个控制环境。遵循同样的逻辑，我们需要隔离一个目录来安装所有我们的包。虚拟环境的优点是防止不同库之间的依赖冲突。例如，您可以使用不同版本的 Django 和/或其他包运行多个项目。此外，对于每个项目，您应该创建一个 requirements.txt 文件，其中将包含所有已安装的包及其确切版本。这将简化将项目部署到服务器的设置过程，并帮助其他协作者在他们的机器上安装相同的包。

现在，让我们为我们的项目创建一个新的文件夹。打开一个终端窗口，使用 Linux 命令`mkdir`（创建目录）或 Windows CMD 命令`md`，创建一个名为 pizzavspizza 的文件夹，如下所示：

```
mkdir pizzavspizza
```

然后，使用命令`cd`（更改目录），切换到 pizzavspizza 目录：

```
cd pizzavspizza
```

在我们的新创建的目录中，让我们设置一个虚拟环境。

注意

对于我们的项目，我们将使用 Python 3。如果您没有 Python 3，请在 Mac 或 Windows 上安装它。转到[`www.python.org`](http://www.python.org)，从菜单栏选择下载，并下载最新版本。对于 Mac 来说，这个过程相当简单。对于 Windows，我建议选择“添加到 PATH”选项，以便能够在计算机上的任何地方运行 Python。

在我们开始安装包之前，我想退一步说几句关于我们将为我们的项目使用的 Python 版本的话。

苹果曾将预装的 Python 2.7 的 Mac 发货；在终端中尝试`python`命令：

```
python
```

如果您使用的是较旧的 Mac，此命令应启动 Python 2.7。如果您最近购买了 Mac 并自行安装了 Python，则`python`命令将启动 Python 3.x。

在我们的项目中，我们将使用 Python 3。我们是从零开始构建一个应用程序，因此最好使用 Python 的最新版本。最后一个仍然支持 Python 2.7 的 Django 版本是 1.11，这对我们来说太老了。

注意

在我写这本书的时候，苹果发布了一个新的版本 OS Catalina，其中 Python 2 的默认版本已被弃用。如果您最近购买了带有 macOS Catalina 的 Mac，则`python`命令将启动您从[`www.python.org`](http://www.python.org)下载的新版本 Python，或者如果您尚未安装 Python，则返回错误消息。如果您在计算机上安装了两个不同版本的 Python，Python 2.7 和 Python 3.x，则您需要继续使用 python3 命令。同样，对于 PIP。PIP3 命令将用于安装包。

Python 环境中的所有包安装都由 PIP，包安装程序或包管理器处理。不要在没有 PIP 的情况下安装 Python 包。从可疑来源下载库可能会导致安装病毒。PIP 知道如何找到包的最新版本以及如何安装它。PIP 默认随 Python 一起提供，您可以通过运行 pip 命令找到所有可用的 PIP 命令，如下所示：

```
pip
```

尽管 PIP 随 Python 一起提供，但有时您可能会遇到以下错误：

```
pip 命令未找到
```

在这种情况下，您需要使用以下命令在 Mac 上启动它：

```
sudo apt-get install python3-pip
```

sudo 命令为您提供了在 Mac 上安装包的行政权限，并提示输入密码。

注意

sudo apt-get 在 Windows 上不会工作。要在 Windows 上启动 PIP，您需要下载 get-pip.py 文件，网址为[`https://pip.pypa.io/en/stable/installing/#do-i-need-to-install-pip`](https://pip.pypa.io/en/stable/installing/%2523do-i-need-to-install-pip)，并使用 python 命令执行 get-pip.py：`python get-pip.py`。之后，重新启动命令提示符。

下一步是使用 PIP 命令安装虚拟环境，该命令应适用于 Mac 和 Windows：

```
pip install virtualenv
```

安装虚拟环境后，我们可以使用以下命令启动它：

```
virtualenv venv
```

venv 是所有依赖项和虚拟环境文件将被安装的文件夹名称；您可以将其命名为任何名称。然而，venv 被认为是保存虚拟环境文件的名称的最佳实践。

如果由于某种原因，您在 virtualenv 命令后跳过目录名称，所有文件都将安装到当前目录。我们将所有 virtualenv 文件封装在一个文件夹中的原因是，我们不希望在部署项目到服务器时将这些文件带到远程存储库。

在生产中，我们将设置一个新的虚拟环境在服务器上，并从我们的 requirements.txt 文件中安装所有包。

作为下一步，我们需要使用以下命令为 Mac 激活我们的虚拟环境：

```
source venv/bin/activate
```

对于 Windows，使用

```
venv\Scripts\activate
```

如果您在主目录名称之前看到(venv)，则您已激活虚拟环境，并准备好安装和运行 Django。

如果您想检查虚拟环境中的 Python 版本，可以运行以下命令：

```
python --version
```

我正在使用 Python 3.8.0。如果您有不同的 Python 版本而不是 3.8，请不要担心；所有 Python 3 版本都或多或少相似，可以互换使用。在以后的生产中，在实时服务器上部署我们的应用程序时，我们可能会使用不同的 Python 3.x 版本。只要您使用任何 Python 3.x 版本，就没有问题。我想我说的所有内容都适用于未来的 Python 新版本。

现在我们已准备好安装 Django。在我写这本书的时候，最新的官方版本是 Django 3.1。请记住，任何其他版本可能工作方式不同。在安装 Django 之前，我肯定会建议参考受支持的版本页面：[`www.djangoproject.com/download/`](https://www.djangoproject.com/download/)。在那里，您可以找到当前版本以及发布日期和支持期。无论如何，如果您理解 Django 的主要原则，从一种版本切换到另一种版本相当简单。Django 项目由一支志愿者团队运营，他们正在做一件了不起的工作，使文档保持最新状态，网址为[`www.djangoproject.com`](https://www.djangoproject.com)。

因此，如果您想安装我在本书中使用的版本，可以指定 Django 版本 3.1 并使用此命令：

```
pip install django==3.1
```

否则，使用 PIP 安装 Django 的当前版本：

```
pip install django
```

有一个选项可以查看所有可用的 Django 安装版本；运行 PIP 并留空版本参数，如下所示：

```
pip install django==
```

![../images/492392_1_En_1_Chapter/492392_1_En_1_Fig2_HTML.jpg](img/492392_1_En_1_Fig2_HTML.jpg)

图 1-2

所有可用的 Django 版本列表

此命令将产生错误，因为我们没有指定版本，并将列出如图 1-2 所示的所有可安装版本。

为了确保 Django 已安装并将其保存到 requirements.txt 中，请运行以下命令：

```
pip freeze
```

freeze 命令将显示当前虚拟环境中安装的所有包；您可以在图 1-3 中看到它们。



![../images/492392_1_En_1_Chapter/492392_1_En_1_Fig3_HTML.jpg](img/492392_1_En_1_Fig3_HTML.jpg)

图 1-3

已安装所有包的列表

如果您除了 Django 之外还安装了其他包，请不要担心；根据您的环境和 Django 版本，您可能还会安装像 pytz 这样的库，这是一个用于准确和跨平台时区计算的库，以及 sqlparse，一个 SQL 解析模块。Asgiref 是最新添加的，用于平滑异步函数。我们将在后面讨论异步函数。只需记住，pip install django 命令可能会根据 Django 版本添加其他依赖项。

现在，使用以下命令

```
pip freeze > requirements.txt
```

创建一个名为 requirements.txt 的新文件，并将所有已安装包的名称写入该文件。

下一步重大步骤将是启动我们的后端项目。在 Django 中，项目一词意味着模块和应用的集合。Django 项目将成为我们的网络应用程序引擎。

使用以下命令，让我们创建我们的披萨项目，并将其命名为 pizzaproject：

```
django-admin startproject pizzaproject
```

命令 startproject 为 pizzaproject 形成了 Django 项目目录结构。让我们仔细看看在这个目录中创建的文件（图 1-4）。

![../images/492392_1_En_1_Chapter/492392_1_En_1_Fig4_HTML.jpg](img/492392_1_En_1_Fig4_HTML.jpg)

图 1-4

startproject 命令创建的目录，列出 Django 项目中的所有默认文件

## Django 项目中的主要模块

对于初学者来说，最令人困惑的部分是在 pizzaproject 目录中还有一个名为 pizzaproject 的文件夹。让我提醒您，startproject 命令为我们未来的网络应用创建了一系列元素，pizzaproject 目录继承了名称并作为我们 Django 项目的核心运行。让我们快速浏览一下我们在 pizzaproject 目录中的所有文件。

## __init__ 模块

首先，__init__.py 是所有 Python 目录的标准文件。如果您不小心从目录中删除了此文件，Python 就不会将该文件夹视为 Python 包的一部分。

## Settings 模块

Settings.py 是我们项目的总控制塔；这是您配置应用程序的地方。设置文件包含所有可用的应用。好吧，这可能一开始会让人困惑。我使用了“应用”这个词来描述我们在这里的初步工作。然而，Django 附带了一组称为应用的内置功能。在 Django 中，应用是根据其目的封装代码的特定部分。我知道一开始它听起来可能太复杂了，因为我们把整个项目视为一个应用，但在 Django 中，应用只是一个部分，一个项目可以有多个应用，分别负责不同的任务。在 settings.py 文件（图 1-5）中，我们可以找到默认情况下所有已安装应用的列表。顺便说一下，您可以根据需要始终添加更多应用。稍后，我们将安装 django-cors-headers 包并将其添加到 INSTALLED_APPS 列表中。Django 将独立包视为应用。让我们简要回顾一下列表中我们已有的应用。稍后，我们将创建一个应用并将其添加到 INSTALLED_APPS 中。

![../images/492392_1_En_1_Chapter/492392_1_En_1_Fig5_HTML.jpg](img/492392_1_En_1_Fig5_HTML.jpg)

图 1-5

settings.py 文件中已安装应用的列表

### Admin 应用

Admin 应用负责管理界面；我们将在定义第一个 Model 时看到它的实际应用。

### Auth 应用

Auth 应用处理用户身份验证和授权，这是 Django 非常受欢迎的诸多优点之一。

### Contenttypes 应用

Contenttypes 应用可以被视为一个框架本身。它是一个非常强大的数据库管理系统，它管理 Django 项目中所有模型中的通用关系、外键实例。我将通过一个例子来说明通用关系是如何工作的。

假设我们有一个名为 Pizzeria 的 Model，它存储有关披萨店的所有数据，还有一个单独的 Model 用于中国餐馆。为了存储评论和评价，我们需要一个 Comment Model。将它们全部连接起来以根据不同的查询有效地检索数据，最好的方法是什么？一种方法是将 Comment Model 复制并分别连接到 Pizzeria Model 和中国餐馆 Model。因此，Pizzeria Model 将有自己的 Comment Model，专门用于披萨店。另一种选择是创建一个专门用于评论和评价的新应用。我们将在该应用中有一个 Comment Model。我们可以将所有评论和评价放在一个地方，并将它们与 Pizzerias 和中国餐馆的实例相关联。这种解决方案会更可取。我们将能够根据披萨店或中国餐馆的任何实例或可能是由留下评价的用户来过滤评论和评价。此外，我们可以检索所有餐馆的评论并根据最佳评价进行排序。这将是 Contenttypes 应用所能实现的。Contenttypes 应用默默地收集 Django 项目中使用的所有模型的信息。这个 Django 功能使模型更具可重用性。

### Sessions 应用

Sessions 应用通过 HTTP 协议在客户端和服务器之间处理通信。它识别每个客户端并管理 cookie、服务器发送的信息，并将其保存在客户端的浏览器中。

### Messages 应用

正如其名所示，messages 应用负责通过显示通知消息与用户进行通信。它主要使用 Django HTML 模板通过发送 SUCCESS 或 ERROR 消息来增强用户体验。我们不打算在我们的应用中使用 Django 模板，所以我们就这样吧。

### Staticfiles 应用

Staticfiles 应用用于处理所有类型的静态文件，如图像、JavaScript 文件和 CSS 文件。在生产模式下使用，并作为静态文件的服务器。在本书的最后一章，当我们部署我们的后端项目到服务器时，我们将更多地讨论静态文件。

我们现在完成了 INSTALLED_APPS，可以回到 settings.py 文件中的其他关键元素。

### Secret key

默认情况下，Django 创建一个密钥来访问项目。它定义在设置文件中为一个长字符串。最佳实践是将此密钥以及所有其他敏感信息保存在一个单独的文件中，并在设置中导入它。

### Allowed hosts

Allowed hosts 是一个列表，用于保存我们项目的所有允许的主机。默认情况下，它是空的，我们可以在开发模式下运行 Django 项目时将其保留为空。然而，在部署到服务器后，我们需要指定网站的 IP 地址或域名。有时，人们会在 Allowed hosts 列表中使用“*”，表示允许所有主机。这可能适合开发过程，但我强烈建议在为项目获得一个确切的 IP 地址后立即将其替换为您的 IP 地址。

```
ALLOWED_HOSTS = ['*']
```

### Middleware

Middleware 是一组代码组件，编译为类，用于修改客户端和 Web 应用之间的 HTTP 请求和响应。Django 文档表示 Middleware 是 Django 请求/响应处理的钩子框架。Middleware 通过安全、会话、CSRF、身份验证和消息类处理请求/响应数据，每段代码执行其任务。例如，我们之前讨论过的 Sessions 应用是通过中间件实现的。当用户向我们的 Web 应用发送 POST 请求时，通过中间件调用 CSRF 类。Middleware 中的所有组件都是可定制的，您可以根据需要修改会话管理或加密。



### WSGI 应用

WSGI 代表 Web 服务器网关接口，发音为“Whisky”。^(¹²) 简而言之，它是服务器和 Web 应用，即我们的 Django 项目之间的联络员。我将展示如何在部署阶段使用 WSGI。

### 数据库

在这里，您将 Django 项目连接到数据库。我们尚未初始化一个。要创建数据库，我们将运行 migrate 命令，我们的数据库将在默认名称 db.sqlite3 下创建。默认情况下，Django 使用 SQLite3 数据库；正如我之前提到的，尽管它的名字是 lite，但它相当强大。如果您想使用 PostgreSQL 或 Oracle 数据库，这将是在 Django 项目中声明它们的地方。

### 身份验证密码验证器

身份验证密码验证器是一个列表，您在其中保留密码验证器。正如我之前提到的，Django 自带强大的身份验证和授权功能。内置的 Auth 应用有一个默认的用户模型，该模型要求用户在注册时创建密码。这个注册功能不是玩具；它不会允许选择像 12345 这样的基本密码。当我们创建超级用户，即我们的 Django 项目的管理员时，您将有机会测试它。尽管默认验证器做得很好，但 Django 非常可定制，您始终可以创建并添加自己的验证器。您可能希望用户密码中至少包含一个特殊字符和一个数字。

### 静态

静态部分是您定义静态文件路径的地方。在开发模式下，所有静态文件都存储在您计算机上的 static 目录中。当您部署项目时，您必须在服务器上提供静态文件的完整路径。这就是 Staticfiles 应用在部署中找到所有静态文件的地方。同样，我们将在第 8 章中再次回到静态文件。

### 其他设置

除了我们之前讨论的所有内容之外，settings.py 文件还包含语言和时间设置。这些对我们项目不是必需的。如果您的未来项目需要其他内容，例如支付接受、第三方身份验证或整个项目的任何其他通用设置，您应该在 settings.py 中定义它们。

## URL 模块

我们项目目录中的下一个文件是 urls.py。这是主要的 URL 分发系统，其中包含所有 URL 模式。我们之前简要讨论过；当用户在浏览器中输入 URL 并发送 HTTP 请求时，Django 会在 urls.py 中定义的 URL 模式中查找匹配项，如果找到类似项，则调用相应的视图。

## WSGI 和 ASGI 模块

当我们讨论中间件时，我们简要地提到了 WSGI。WSGI 代表 Web 服务器网关接口。它是服务器和您的应用程序之间的接口。WSGI 的主要任务是传递客户端请求到您的应用程序，即通往万维网的门户。

startdjangoproject 命令为我们应用程序创建了一个默认接口，这对于大多数情况来说应该是相当充分的；然而，就像 Django 中的所有东西一样，WSGI 可以根据您的托管服务器要求进行自定义。

Django 的最新版本附带了一个新的 ASGI 模块。ASGI 模块支持异步事件驱动架构。在部署到生产环境时，您将服务器指向 WSGI.py 或 ASGI.py 模块。我们将在第 8 章中再次回到这些模块。

## 管理模块

manage.py，就像我们之前看到的其他模块一样，在 Django 项目的任何地方都会自动创建。它是一个运行管理任务的服务文件。每次您需要启动一个任务时，您都需要使用此文件。确保您在 manage.py 所在的目录，即 pizzaproject 目录中。如果您运行以下命令，您可以看到所有可用命令的列表（图 1-6）：

![../images/492392_1_En_1_Chapter/492392_1_En_1_Fig6_HTML.jpg](img/492392_1_En_1_Fig6_HTML.jpg)

图 1-6

使用 manage.py 文件调用的命令列表

```
python manage.py
```

我们将使用并讨论我们在项目工作中使用的大多数这些命令。我只是想指出，您可以创建自己的任务。这可以通过 BaseCommand 类实现；任何保存在特殊管理目录中的文件都会被添加到命令列表中，并通过 manage.py 调用。

我总是被问到这个问题：如何在 Django 中自动化任务？嗯，我们可以创建一个特殊的任务，该任务将由 Django 运行。我们还可以设置任务应该被调用的时间。例如，如果我们想向所有订阅者发送包含最近添加的所有新披萨店列表的电子邮件，我们可以创建一个任务来执行此操作。在专门创建的目录 commands 中，我们将编译一个模块，该模块将获取所有新记录并电子邮件发送。该模块在 commands 目录中的名称将成为一个新命令。

好的，我们已经涵盖了大量的理论，我们准备采取一些实际行动。首先，我们需要初始化一个数据库，我们将在这里存储所有 Web 应用程序的数据。正如我们之前讨论的，除非您想在 settings.py 中更改它，否则我们的数据库默认名称将是 db.sqlite3。我们的初始 SQLite 数据库将使用内置应用的默认模式：Admin、Auth 和 Contenttypes。我们项目需要的任何其他表都应该在 models.py 中作为模型设计。在此期间，我们可以通过从管理列表中运行 migrate 任务来初始化一个新的数据库，其中包含必要的模型，如 User 和 Permission。确保您在 manage.py 文件所在的正确目录中。

```
python manage.py migrate
```

migrate 命令将创建一个新的文件 db.sqlite3。通常，在 migrate 之前运行 makemigrations 命令。我将在下一章解释 makemigrations。最初，当您第一次初始化数据库时，有默认的必要模型蓝图；这就是为什么我们现在可以跳过 makemigrations 命令。您可以在运行 migrate 命令后看到结果；为以下默认应用创建了数据库模型：Admin、Auth、Contenttypes 和 Sessions（图 1-7）。

![../images/492392_1_En_1_Chapter/492392_1_En_1_Fig7_HTML.jpg](img/492392_1_En_1_Fig7_HTML.jpg)

图 1-7

通过应用迁移，我们创建了一个数据库和来自默认应用 Admin、Auth、Contenttypes 和 Sessions 的表

如果您在 Mac 终端中运行命令`ls`（代表列表）或 Windows 的 dir 命令

```
ls
或 dir 命令
```

您将看到当前目录中的所有文件，以及一个新添加的 db.sqlite3 文件，该文件将存储所有我们的数据。

在我们初始化数据库后，我们可以使用命令 createuser 创建第一个具有管理权限的用户。让我们为我们的应用程序创建一个管理员。

```
python manage.py createsuperuser
```

createuser 命令会提示您输入用户名、电子邮件和密码。身份验证密码验证器将确保我们不会使用 12345 作为密码；Django 非常重视安全和授权，您必须提供一个强大的密码。如果您密码强大且正确地输入了两次，您将看到“Superuser created successfully”（图 1-8)。

![../images/492392_1_En_1_Chapter/492392_1_En_1_Fig8_HTML.jpg](img/492392_1_En_1_Fig8_HTML.jpg)

图 1-8

创建超级用户成功




![../images/492392_1_En_1_Chapter/492392_1_En_1_Fig8_HTML.jpg](img/492392_1_En_1_Fig8_HTML.jpg)

图 1-8

The createsuperuser command prompts you to create a username and password

At this point, we can launch our application using a developer server and go through administrative functions of Django. To launch our application, we need to run our project on a server, and Django provides a built-in server for the development mode.

Using the command runserver, we will launch the internal server:

```
python manage.py runserver
```

Now, you should see a running server at `http://127.0.0.1:8000/` (Figure 1-9).

![../images/492392_1_En_1_Chapter/492392_1_En_1_Fig9_HTML.jpg](img/492392_1_En_1_Fig9_HTML.jpg)

图 1-9

The runserver command will start the Django internal server

You can copy the `http://127.0.0.1:8000/` IP address and pass it into the browser. This will redirect us to the Django landing page (Figure 1-10).

![../images/492392_1_En_1_Chapter/492392_1_En_1_Fig10_HTML.jpg](img/492392_1_En_1_Fig10_HTML.jpg)

图 1-10

Django landing page

If you see this web page in the browser, then you have your Django project running successfully. Now, Django is running in the development mode locally on your computer. Later, to make changes to our project, we would need to exit the server mode by pressing keys Control and C on your keyboard.

```
control c
```

While our server is running, let’s take a closer look at the Django admin page and examine the User model. In your browser, where you have the lending page running, add a sub-URL /admin to your http://127.0.0.1:8000/ address.

```
http://127.0.0.1:8000/admin/
```

This should take you to the admin login page where you can enter your username, the one you have created before, and the password (Figure 1-11).

![../images/492392_1_En_1_Chapter/492392_1_En_1_Fig11_HTML.jpg](img/492392_1_En_1_Fig11_HTML.jpg)

图 1-11

Django admin login

Afterward, we should be redirected to the Django Admin Index page (Figure 1-12).

![../images/492392_1_En_1_Chapter/492392_1_En_1_Fig12_HTML.jpg](img/492392_1_En_1_Fig12_HTML.jpg)

图 1-12

Django Admin Index page

Built-in Admin works like a backdoor to your web application. You can save some time building admin HTML templates and Views and start using Admin features that are already there. Usually, I would recommend creating your own custom HTML templates and Views for administrative functions if you have more than 50 administrators entering and altering data. Otherwise, the Admin built-in solution is totally fine. The Admin Index page is highly customizable. You can customize the HTML template and admin any way you like.

Presently, on the Admin page, we see two database models Groups and Users; they were created by the migrate command and came from the Auth app. Click Users and you’ll see your record (Figure 1-13). You do not have to add users in the command prompt any more. You can add them in the Admin menu with the ADD USER button. In the next chapter, we will create our own custom Model and will include it in the Django administration.

![../images/492392_1_En_1_Chapter/492392_1_En_1_Fig13_HTML.jpg](img/492392_1_En_1_Fig13_HTML.jpg)

图 1-13

Django Admin Index page, Users table

## Django REST framework installation

We have our Django back-end set up successfully, and it is time to add the Django REST framework to our project. Adding Django REST is no different than installing any other Python package. For all libraries, we would use the `pip install` command (Figure 1-14). Make sure your development server is not running. You can stop it with the Ctrl+C command.

```
pip install djangorestframework
```

The Django REST framework is easy to use, and we will cover all the major components in the course of this book.

![../images/492392_1_En_1_Chapter/492392_1_En_1_Fig14_HTML.jpg](img/492392_1_En_1_Fig14_HTML.jpg)

图 1-14

Django REST framework installation process

Do not forget to add djangorestframework to requirements.txt because later when we go into production, we would need to install the version we used in the development mode.

```
pip freeze > requirements.txt
```

As a Django extension, Django REST has to be added to the INSTALLED_APPS list, `rest_framework`, in the settings.py file (Figure 1-15).

![../images/492392_1_En_1_Chapter/492392_1_En_1_Fig15_HTML.jpg](img/492392_1_En_1_Fig15_HTML.jpg)

图 1-15

Adding the Django REST framework to Installed Apps in the settings.py file

When I add something to the INSTALLED_APPS list, I usually leave a trailing comma, for apps that might be added in the future. Do not forget to save your settings.py after the alteration.

In this chapter, we have covered all steps of setting up a back-end project. I hope by now you have an understanding of how to launch a Django project. We will start building our pizza vs. pizza application in the next chapter. With the back-end platform in place, we will construct the essential components of MVC. Also, we will continue working with the Django REST framework and building a solid foundation for our mobile app.

脚注 1 2 3 4 5 6 7 8 9 10

