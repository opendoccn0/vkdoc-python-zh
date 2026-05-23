
# 10. 部署

当 Web 应用开发之旅以使其对用户公开可用而告终时，便迎来了部署环节。一旦你确信应用已准备好投入生产，就该探索其各种部署选项了。

在本章中，我们将讨论与 FastAPI 应用部署相关的以下主题：

*   Hypercorn
*   Daphne
*   Gunicorn
*   Render cloud
*   Docker
*   Google Cloud Platform
*   Deta cloud

要使任何 Web 应用（或 API）可公开访问，必须将其部署在具有公共 IP 地址的远程机器上。并且必须在其上安装高性能的 HTTP 服务器来提供服务。对于 FastAPI，你需要一个兼容 ASGI 的服务器程序。我们在本书中一直使用 Uvicorn。然而，还有其他替代方案，例如 Hypercorn 和 Daphne。

## Hypercorn

ASGI 服务器 Uvicorn 不支持 **HTTP/2** 协议。另一方面，Hypercorn 除了支持 WebSocket（基于 HTTP/1 和 HTTP/2）之外，还支持 HTTP/2 和 HTTP/1 规范。通过使用 `aioquic` 库，还对 HTTP/3 规范提供了实验性支持。

由于多项改进，HTTP/2 比 HTTP/1 提供了更好的效率。首先，它使用二进制传输协议。其次，它采用多路复用技术，通过单个 TCP 连接同时发送多个数据流。例如，如果客户端请求一个 **index.xhtml** 文件（该文件内部使用一个图像文件，比如 **logo.png**，以及一个样式表 **style.css**），所有这三个资源都通过单个连接发送，而不是像 HTTP/1 那样通过三个连接发送。

表 10-1 总结了 HTTP/1 和 HTTP/2 之间的区别。

| HTTP/1 与 HTTP/2 对比 |
| --- |
| 该表格比较了 HTTP/1.1 和 HTTP/2 在发布版本、传输协议、多路复用、服务器推送和头部信息方面的差异。 |
| ![](img/537660_1_En_10_Figa_HTML.gif) |

HTTP/2 还使用了更好的头部压缩技术，并且通过服务器推送机制，资源甚至在客户端请求之前就被发送出去。

要安装 Hypercorn，像往常一样使用 PIP 安装程序：

```bash
pip3 install hypercorn
```

使用 Hypercorn 服务 FastAPI 应用的方法与 Uvicorn 相同：

```bash
hypercorn main:app --reload
```

Swagger UI 文档页面的服务器响应部分将服务器标识为 **hypercorn-h11**，这表示使用的是 HTTP/1.1 协议（图 10-1）。

![](img/537660_1_En_10_Fig1_HTML.jpg)

屏幕显示 curl 请求 URL http://localhost:8000/，以及服务器的响应代码、头部信息和包含消息 "hello world" 的响应体。该响应表明请求成功。

图 10-1 使用 HTTP/1 协议的 Hypercorn 服务器

## HTTPS

部署 API 时的一个重要考虑因素是确保服务器只接受来自客户端的加密请求。尽管 HTTPS 使用与 HTTP 相同的 URI 方案，但它向客户端浏览器指示应使用额外的加密层来保护流量。

对于 HTTPS，服务器需要拥有一个证书。我们可以使用 RSA 加密算法创建一个自签名证书。

打开 **Git Bash** 终端并输入以下命令：

```bash
$ openssl req -x509 -nodes -days 365 -newkey rsa:2048 -keyout privatekey.key -out certificate.pem
正在生成 RSA 私钥
....................+++++.................................+++++
将新私钥写入 'privatekey.key'

系统将提示您输入将包含在证书请求中的信息。
您将要输入的内容称为专有名称或 DN。
有很多字段，但您可以留空一些。
对于某些字段，将有一个默认值，
如果您输入 '.'，该字段将留空。
```

这将生成两个文件——**privatekey.key** 和 **certificate.pem**。我们现在可以将这些文件用作 Uvicorn 和 Hypercorn 的 `keyfile` 和 `certfile` 命令行选项的值。

使用以下命令运行 Uvicorn 服务器：

```bash
uvicorn main:app --ssl-keyfile=./privatekey.key --ssl-certfile=./certificate.pem --reload
INFO:     将监视这些目录中的更改：['C:\\fastenv\\certificate']
INFO:     Uvicorn 运行在 https://127.0.0.1:8000 (按 CTRL+C 退出)
INFO:     已使用 WatchFiles 启动重载器进程 [4100]
INFO:     已启动服务器进程 [13928]
INFO:     等待应用程序启动。
INFO:     应用程序启动完成。
```

请注意，应用运行的 URL 使用了 HTTPS 方案。

在以下命令行中对 Hypercorn 使用相同的密钥和证书文件以启用 HTTPS 方案：

```bash
hypercorn --keyfile privatekey.key --certfile certificate.pem main:app
```

返回文档页面 (https://localhost:8000/docs) 并检查响应头部信息（图 10-2）。

![](img/537660_1_En_10_Fig2_HTML.jpg)

屏幕显示 curl 请求 URL http://localhost:8000/，以及服务器的响应代码、头部信息和包含消息 "hello world" 的响应体。该响应表明请求成功。

图 10-2 使用 HTTP/2 协议的 Hypercorn 服务器

服务器名称为 **hypercorn-h2** 意味着正在实现 HTTP/2 协议。

## Daphne

另一种广泛用于部署 FastAPI 应用的 ASGI 实现是 **Daphne**。它最初是为了驱动 **Django Channels** 而开发的——Django 框架的一个包装器，用于启用 ASGI 支持。

Daphne 也支持 HTTP/2 和 WebSocket 协议。Uvicorn 依赖于 `uvloop` 库，Hypercorn 依赖于 `trio`，而 Daphne 则使用 twisted 库实现 `async` 循环。

要使用 SSL 证书在 Daphne 上启动 FastAPI 应用，请使用以下语法：

```bash
daphne -e ssl:8000:privateKey=privatekey.key:certKey=certificate.pem main:app
2023-01-08 10:19:16,339 INFO     正在 ssl:8000:privateKey=privatekey.key:certKey=certificate.pem 启动服务器
2023-01-08 10:19:16,339 INFO     已启用 HTTP/2 支持
2023-01-08 10:19:16,339 INFO     正在配置端点 ssl:8000:privateKey=privatekey.key:certKey=certificate.pem
```

请注意，HTTP/2 支持是自动启用的。

## Gunicorn

使用 Uvicorn 时，FastAPI 应用以单进程方式运行。然而，在生产环境中，你可能希望实现进程的复制。如果客户端数量增多，即使服务器机器拥有多核，单进程也无法处理所有请求。可以同时运行多个进程，并将传入的请求分发到这些进程中。单个 API 的这些多进程被称为**工作进程**。

**Gunicorn** 是另一个 HTTP 应用服务器。虽然它是一个符合 WSGI 标准的服务器（这意味着它本身与 FastAPI 不兼容），但其进程管理器类允许用户选择要使用的工作进程类。

Uvicorn 有一个**兼容 Gunicorn 的工作进程**类。Gunicorn 的 `进程管理器`将请求委托给工作进程类，以便将传入数据转换为 ASGI 标准，并供 FastAPI 应用进一步消费。

首先，安装 Gunicorn，然后运行以下命令（请注意，Gunicorn 不支持 Windows 操作系统）：

```bash
gunicorn main:app --workers 4 --worker-class uvicorn.workers.UvicornWorker --bind 0.0.0.0:8000
```

如果你选择使用基于云的托管服务来部署你的 API，即使只有一个 Uvicorn 进程，该服务也会处理复制问题。



# 在 Render Cloud 上部署 FastAPI

将 API 部署到公共环境以供使用的最简单方法之一是使用众多基于云的服务之一。例如 Heroku、Google Cloud Platform 等。这些服务可以通过付费订阅获得，但大多数都提供免费套餐。

## Render 云部署

在本节中，我们将学习如何在几分钟内将简单的 FastAPI 应用部署到 Render 云（[https://render.com](https://render.com)）上。

Render 的独特功能之一是能够从 GitHub 仓库自动部署应用。因此，你需要在 [https://github.com](https://github.com) 上创建一个仓库，并将应用的源代码及其 `requirements.txt` 文件放入其中，如图 10-3 所示。

![图 10-3](img/537660_1_En_10_Fig3_HTML.jpg)

屏幕显示通过上传文件夹添加的文件，包括 proc 文件、read me dot m d、main dot p y、requirements dot t x t 以及时间。

图 10-3 GitHub 仓库中的 FastAPI 应用源代码

## 注册 Render

下一步是使用你的 GitHub 账户在 [http://render.com](http://render.com) 上注册（图 10-4）。

![图 10-4](img/537660_1_En_10_Fig4_HTML.jpg)

屏幕显示使用 GitHub、GitLab、Google 以及电子邮件、密码注册 Render，并完成注册。

图 10-4 注册 Render

## 连接 GitHub 仓库

接下来，连接你的 GitHub 仓库，以便 Render 获取其内容（图 10-5）。

![图 10-5](img/537660_1_En_10_Fig5_HTML.jpg)

屏幕右侧面板显示 GitHub 个人资料，用于配置账户。左侧面板提供连接仓库的搜索选项，右侧有连接按钮。

图 10-5 将 GitHub 仓库连接到 Render

## 配置 Render

现在，你需要告诉 Render 以下详细信息：

**环境：** Web 服务的运行时环境 | `Python 3` |

**构建命令：** 安装所需库的脚本 | `pip install -r requirements.txt` |

**启动命令：** | `uvicorn main:app –host 0.0.0.0\. –port 10000` |

部署完成后，Render 仪表板会显示应用的公共 URL（图 10-6）。

![图 10-6](img/537660_1_En_10_Fig6_HTML.jpg)

屏幕显示 Render Web 服务、我的 FastAPI 应用下载链接以及仪表板。

图 10-6 Render 仪表板

## 其他云平台

在其他一些云平台（如 Heroku（[https://heroku.com](https://heroku.com)）和 Cyclic（[https://cyclic.sh](https://cyclic.sh)））上托管应用的过程大致相同。（Heroku 此后已停止提供免费套餐！）

## Docker

与采用前述将代码放在云平台上并从那里调用应用服务器的部署方法不同，开发者更倾向于构建一个包含应用所有依赖项的**容器镜像**。然后将该容器镜像部署到服务器机器或云平台上。

与**虚拟机**相比，容器更轻量级。它们易于移植。你可以在本地机器上构建一个容器，并将其部署到任何环境中。

Docker 是用于开发、分发和运行应用程序的最流行平台之一。使用 Docker 构建容器具有许多优势，包括安全性、可复制性、简单性等。

Docker 平台由在主机操作系统之上运行的 Docker 引擎组成，并且可以使用它构建多个容器（图 10-7）。

![图 10-7](img/537660_1_En_10_Fig7_HTML.png)

Docker 的架构包括容器 A 到 C，其中包含应用 A 到 C，其下方是库，再下面是 Docker 引擎、主机操作系统和硬件。

图 10-7 Docker 容器

## 构建 Docker 镜像

现在，让我们为一个简单的 FastAPI 应用构建一个 Docker 镜像。

将你的 `main.py` 文件和 `requirements.txt` 文件放在一个文件夹中。在旁边，将以下文本保存为 **Dockerfile**（此文件没有任何扩展名）：

```Dockerfile
FROM python:3.10
RUN pip3 install -r requirements.txt
COPY ./app app
CMD ["uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "80"]
```

我们需要从 [http://www.docker.com/products/docker-desktop/](http://www.docker.com/products/docker-desktop/) 下载并安装 **Docker Desktop** 应用程序。Docker 引擎使用这个 `Dockerfile` 来构建镜像。它基本上告诉引擎使用官方的 Python 镜像作为基础，安装依赖项，从源文件夹复制文件，并使用 Uvicorn 启动应用程序。

打开 Git Bash 终端，导航到你存储 `Dockerfile` 的项目目录，并运行以下命令：

```
$ docker build -t image1 .
```

要启动刚构建的镜像的一个实例，请使用以下命令：

```
$ docker run -d --name mycontainer -p 80:80 image1
```

你的应用程序现在正在 localhost 上运行。

所有构建的镜像都可以在 Docker Desktop 的图形用户界面中查看（图 10-8）。

![图 10-8](img/537660_1_En_10_Fig8_HTML.jpg)

屏幕显示 Docker Desktop，包含镜像、本地和远程仓库。在本地文件中，它有 image1、python 及其标签、状态、创建时间、日期、大小和操作。

图 10-8 Docker Desktop

## 运行 Docker 镜像

“操作”列下的三角形图标表示你可以直接从应用程序内部运行该镜像（图 10-9）。

![图 10-9](img/537660_1_En_10_Fig9_HTML.jpg)

屏幕显示 Docker Desktop 有一个友好的 Perl 人形图标，运行状态包括日志、检查、终端和统计信息。

图 10-9 运行 Docker 镜像

## Google Cloud Platform

互联网巨头谷歌以**Google Cloud Platform**（GCP）之名提供云计算服务。使用包括 Python 在内的多种语言技术开发的 Web 应用都可以部署在 Google Cloud 上。

FastAPI 应用可以通过两种方式托管在 Google Cloud 上。第一种是使用 Docker 镜像并进行部署。第二种是将应用程序代码及其依赖项托管在 GCP 上，并通过 Google Cloud 提供的公共 IP 地址提供服务。我们将简要讨论第二种方法。

第一步是将 FastAPI 应用代码放入 GitHub 仓库，就像我们在部署到 Render 时所做的那样。请确保仓库中包含 `requirements.txt` 文件。

正如你需要 Dockerfile 来构建 Docker 镜像一样，GCP 需要在仓库中有一个名为 **app.yaml** 的文本文件。**YAML** 是一种人类可读的数据序列化语言。运行时和版本号等各种应用程序设置都放在其中。

将以下脚本保存为 `app.yaml` 并放入 GitHub 仓库：

```yaml
runtime: python37
entrypoint: gunicorn -w 4 -k uvicorn.workers.UvicornWorker main:app
```

要在 Google Cloud 上托管你的应用程序，显然你需要注册并登录 [https://console.cloud.google.com/](https://console.cloud.google.com/)。（Google Cloud 允许你免费托管应用，但你需要提供包括银行详细信息在内的结算信息。）

登录后，访问 [https://console.cloud.google.com/cloud-resource-manager](https://console.cloud.google.com/cloud-resource-manager) 并创建一个新项目（图 10-10）。选择项目名称和项目 ID。

![图 10-10](img/537660_1_En_10_Fig10_HTML.jpg)

屏幕显示将使用项目名称、项目 ID 和位置创建项目，然后点击创建。

图 10-10 GCP 中的新项目

要执行其余操作，请点击 Google Cloud 仪表板右侧的 ![图 10-10](img/537660_1_En_10_Figb_HTML.jpg) 图标按钮打开 Cloud Shell。

下一步是克隆 GitHub 仓库（你已将应用程序代码、**requirements.txt** 和 **app.yaml** 文件放入其中）。示例如下（显然，你将在此处使用你的 GitHub 仓库 URL）：

```
git clone https://github.com/lathkar/fastapi.git
```



# 运行应用程序

首先，像之前在本地机器上运行一样运行应用程序。为此，请创建虚拟环境，从 `requirements.txt` 安装库，然后运行应用程序。

在 Cloud Shell 中执行以下命令：

```bash
fastapi (fastapi-app-test)$ cd fastapi
fastapi (fastapi-app-test)$ virtualenv venv
fastapi (fastapi-app-test)$ source env/bin/activate
fastapi (fastapi-app-test)$ pip install -r requirements.txt
fastapi (fastapi-app-test)$ gunicorn -w 4 -k uvicorn.workers.UvicornWorker main:app
```

控制台输出的日志应该很熟悉，因为你在运行本书中的代码示例时已经见过：

```
[2023-01-09 03:48:22 +0000] [587] [INFO] Starting gunicorn 20.1.0
[2023-01-09 03:48:22 +0000] [587] [INFO] Listening at: http://127.0.0.1:8000 (587)
[2023-01-09 03:48:22 +0000] [587] [INFO] Using worker: uvicorn.workers.UvicornWorker
```

应用程序现在运行在 localhost 上，如果你愿意，可以通过访问该 URL 进行验证。

# 部署应用程序

现在我们必须部署此应用程序，使其可以公开访问。为此，首先创建应用：

```bash
$ gcloud config set project VALUE
$ gclud app create
```

将 `VALUE` 替换为创建项目时生成的项目 ID。系统会要求你选择区域代码。建议选择离你地理位置最近的区域，以优化应用的响应时间：

```
Creating App Engine application in project [fastapi-app-test] and region [asia-southeast2]....done.
Success! The app is now created. Please use `gcloud app deploy` to deploy your first app.
```

最后一步是部署项目。Google Cloud 使用项目目录中的 YAML 文件。它会在请求确认前显示目标 URL：

```
Services to deploy:
descriptor:              [/home/mlathkar/fastapi/app.yaml]
source:                  [/home/mlathkar/fastapi]
target project:          [fastapi-app-test]
target service:          [default]
target version:          [20230109t041024]
target url:              [https://fastapi-app-test.et.r.appspot.com]
target service account:  [App Engine default service account]
Do you want to continue? (y/n)
```

部署过程需要一些时间才能完成。成功完成后，访问目标 URL 以验证部署是否成功。

# Deta Cloud

在本章的最后一节，我们将介绍另一个云托管服务——**Deta**（[https://deta.sh](https://deta.sh)）。重要的是，在 Deta 上托管你的应用是免费的（至少目前是这样，尽管它声称将永远免费！）。顺便提一下，Deta 是 FastAPI 的赞助商之一。

Deta 提供以下产品：
- **Deta Base** 是一个快速、可扩展且安全的 NoSQL 数据库。它可用于无服务器应用程序、应用程序原型设计、有状态集成等场景。
- **Deta Micros**（微服务器的简称）是在特定 HTTP 端点运行的 Web 应用。目前，你可以构建基于 Node JS 和 Python 的应用。
- **Deta Drive** 是一个文件托管服务，每个 Deta 账户有 10GB 的存储限制。例如，你可能希望构建一个以 FastAPI/Python 应用为前端、Deta Drive 存储图片的图片服务器。

与往常一样，你必须在 Deta 平台上注册，使用你选择的用户名和密码，以及一个需要验证才能使用服务的用户邮箱。

确保你有一个包含 FastAPI 应用且代码无错误的文件夹，并且该文件夹已安装 Python 虚拟环境。同时，在同一文件夹中保存一个 `requirements.txt` 文件。

要使用 Deta 产品，你必须安装 **Deta CLI**（命令行界面），因为所有操作都是通过这个 CLI 完成的。

你可以在 Mac、Linux 和 Windows 上安装 Deta CLI。对于 Linux/Mac，在终端中执行以下命令：

```bash
$ curl -fsSL https://get.deta.dev/cli.sh | sh
```

要在 Windows 上安装 Deta CLI，请打开 PowerShell 终端，并在包含 `main.py` 和 `requirements.txt` 文件的文件夹中发出以下命令：

```bash
PS C:\fastapi-app>iwr https://get.deta.dev/cli.ps1 -useb | iex
```

此命令会下载并安装二进制文件，并将 deta 添加到系统路径中。

安装成功后，在 PowerShell/Linux 终端中运行 `deta login` 命令。你将被重定向到 Deta 登录页面。账户凭据验证通过后，控制权会返回终端。

```bash
PS C:\fastapi-app> deta login
Please, log in from the web page. Waiting...
https://web.deta.sh/cli/64048
Logged in successfully.
```

**deta new** 命令用于构建微服务。由于我们的应用是 Python 应用，请在命令行中指定它以及应用名称：

```bash
PS C:\fastapi-app> deta new fastapi-app --python
Successfully created a new micro
{
"name": "fastapi-app",
"id": "59a94e9b-ec10-47a3-8623-a78adeb1f291",
"project": "d0cuictl",
"runtime": "python3.9",
"endpoint": "https://vprjh5.deta.dev",
"region": "ap-south-1",
"visor": "disabled",
"http_auth": "disabled"
}
Adding dependencies...
Collecting fastapi
...
Successfully installed anyio-3.6.1 fastapi-0.85.0 idna-3.4 pydantic-1.10.2 sniffio-1.3.0 starlette-0.20.4 typing-extensions-4.3.0
```

你的应用现在可以在端点 URL 上访问。在浏览器中访问该 URL 以获取应用的响应。

默认情况下，HTTP 认证是禁用的。要启用它，请从你的账户设置中生成**访问令牌**（图 10-11）。该令牌有效期为 365 天。

![](img/537660_1_En_10_Fig11_HTML.jpg)

屏幕显示用于访问令牌和创建令牌的设置。

图 10-11 生成访问令牌

将令牌的值导出为 **ACCESS_TOKEN** 环境变量。这使得能够从 Deta CLI 发送经过身份验证的请求，这样你就不必每次都从 CLI 登录。

前往 Deta 仪表盘。你将看到刚刚部署的应用的详细信息，如图 10-12 所示。

![](img/537660_1_En_10_Fig12_HTML.jpg)

屏幕左侧面板显示 Deta 概览，列出了微服务、FastAPI 应用、数据库、驱动器和项目密钥。右侧面板显示 FastAPI 详情、监视器、域名和设置。

图 10-12 Deta 仪表盘

还有其他几个云平台也可用于部署 FastAPI 应用。它们遵循的流程与我们在本章中看到的或多或少相同。因此，为避免重复，此处不再赘述。

# 总结

这是本书的最后一章。在本章中，你学习了如何使用不同的工具来部署你的 FastAPI 应用。我们解释了替代的 ASGI 服务器。我们以简单且逐步的方式描述了在 Render、GCP 和 Deta 云上部署应用的流程。遵循这些步骤，你应该能够轻松部署自己的应用。




# albums.py 脚本

anyio

# AnyUrl 类型

API 文档

# API 文档工具

# APIRouter

# albums 模块

# albums.py 脚本

# albums 路由

# books API 路由

# books 路由器

# fastapi 模块

独立的

# include_router() 方法

# 主应用代码

# main.py 脚本

REST 操作

# 路由器包

@app.delete()

@app.get() 装饰器

# 应用对象

# 应用程序编程接口 (API)

类比

公司的应用

机电外围设备

社交媒体服务

独立应用

用户注册和认证

“application/schema+json”

@app.post() 装饰器

@app.put()

@app.websocket() 装饰器

ASCII 字符

# asdict() 和 astuple() 方法

# asgiref 包

# asgiref.server 类

async/await 机制

# AsyncClient

异步能力

# 异步依赖函数

异步获取方法

# 异步处理

# ASGI

# asyncio 模块

协作式多任务

事件/条件

Python 3.5

# 异步服务器网关接口 (ASGI)

应用

# 应用协程

# 可调用协程

# 可调用对象

服务器

# 异步测试

# SQLAlchemy 中的 async

# 异步依赖函数

# 核心表达式语言

# databases 模块

# 引擎对象

# FastAPI 路径操作

# GET 操作

# 元数据对象

# PUT 操作

# SQLAlchemy Core

# 表类方法

# 表对象

# asyncio 模块

# async 关键字

# await 关键字

# 协程

# Python 的 ASGI

# Python 脚本

# run() 函数

# 认证函数

# await 关键字

# B

# BaseConfig 类

# BaseModel 类

# Pydantic 的 BaseModel 类

# Bearer 令牌

# Body 类构造函数

# Body() 函数

# Body 参数

# branch_id 值

# broadcast() 方法

# C

# 可缓存性

# __call__() 方法

# call_next 函数

# 客户端-服务器模型

# 按需代码

# colorama

# 命令行界面创建工具包

# 条件表达式

# Config 属性

# connect() 函数

# Connection_handler 类

# Cookies

# 定义

# 机制

# 参数

# set_cookie() 方法

# 追踪

# 核心表达式语言

# 协程

# CORS

# 参见跨域资源共享 (CORS)

# CORSMiddleware

# create_all() 方法

# create_engine() 函数

# 创建、读取、更新和删除操作

# credentials() 函数

# 跨域资源共享 (CORS)

# CRUD 操作

# CSS 文件

# Curl 命令行工具

# /customer 路由

# Customers 模型

# 自定义中间件

# 自定义验证

# 基于 Cython 的依赖

# D

# -d 选项

# Daphne

# Databases 模块

# 数据库会话依赖

# @dataclass 装饰器

# dataclasses 库

# Dataclasses 模块

# data.get(‘name’)

# data.get(‘salary’)

# 使用 pydantic 的数据模型

# DB-API

# 创建书籍表

# 游标对象

# 数据库驱动

# 数据库操作

# 删除书籍

# 插入新书

# 书籍列表

# POST 操作 – SQLite

# Python 代码

# 示例书籍数据

# 查询所有书籍

# 查询单本书籍

# SQLite

# Swagger UI，POST 操作

# 更新书籍

# default_response_class

# del_book() 函数

# DELETE 方法

# DELETE 请求

# 依赖项

# 可调用类

# 可调用对象

# 类

# 上下文管理器

# 数据库会话

# 装饰器

# Depends()

# 函数

# 生成器函数

# get_db() 函数

# 全局变量

# 机制

# 参数化依赖函数

# 路径操作函数

# 查询参数

# Depends() 函数

# Deta Base

# Deta CLI

# Deta Cloud

# 访问令牌

# 仪表盘

# Deta Base

# Deta CLI

# Deta Drive

# deta login 命令

# Deta Micros

# deta new 命令

# FastAPI

# Deta Drive

# Deta Micros

# 字典对象

# dict() 方法

# division() 函数

# Docker

# 优势

# 容器镜像

# 容器

# 桌面版

# 引擎

# 运行 Docker 镜像

# 虚拟机

# 动态类型

# E

# elete() 方法

# EmailStr

# email-validator 模块

# Employee 模型

# __eq__() 函数

# 事件处理器

# 异常处理

# get_name() 函数

# HTTP 错误响应

# HTTPException

# HTTP 协议

# 运行时错误

# 用户自定义异常

# execute() 方法

# F

# fastapi 模块

# FastAPI

# 应用程序

# 兼容 ASGI 的框架

# 异步处理

# 异步 Web 框架

# 类

# 功能

# 依赖库

# 事件

# 文件

# GitHub 仓库

# “Hello World” 应用

# Hello World 消息

# 交互式 API 文档

# 对象

# 操作函数

# OpenAPI

# PIP 工具

# Render Cloud

# Sebastian Ramirez

# 类型提示

# Web 应用框架

# WebSockets

# FastAPI 依赖项

# 库

# Pydantic

# Starlette

# Uvicorn

# fastapi.Form 类

# fastapi.responses 模块

# fastapi.templating 模块

# fetchone() 方法

# Field() 函数

# FileResponse

# FileResponse 对象

# find() 方法

# Flask 子应用

# /form URL 路径

# format() 函数

# freeze 子命令

# from_orm() 方法

# 函数 *vs.* 协程

# G

# get_book() 协程

# get_book() 函数

# get_collection() 函数

# get_cursor() 函数

# get_db() 依赖函数

# get_db() 函数

# get_employee() 函数

# getform() 函数

# get() 方法

# GET 方法

# get_name() 函数

# GET 操作

# get_persons() 操作函数

# GET 请求

# get_users() 函数

# GitHub 仓库

# 全局依赖

# Google Cloud Platform (GCP)

# Cloud Shell

# Docker 镜像

# FastAPI 应用

# FastAPI 应用代码，GitHub 仓库

# GitHub 仓库

# 托管应用代码

# 新项目

# YAML

# 授权类型

# GraphQL

# 架构

# Facebook

# 特性

# 变更

# 查询

# 查询语言，API

# REST API

# 模式

# SDL

# Strawberry

# 订阅

# 类型定义

# Gunicorn

# H

# handleOnClick() 函数

# 硬编码的 HTML 字符串

# hash() 函数

# /header URL

# Header 参数

# Headers

# “Content-Language”

# HTTP 标头类型

# 响应标头部分

# set_header() 函数

# “X-Web-Framework”

# hello() 函数

# hello.xhtml

# Hello World 应用代码

# Hello World 消息程序

# 创建应用对象

# 外部可见服务器

# 目标

# 路径操作装饰器

# 路径操作函数

# Uvicorn 服务器

# Hello world 模板

# Hello World 文本

# h11 包

# HTML 响应

# HTML 的 H2 样式

# 基于 HTTP 的客户端-服务器通信

# HTTPBasic 类

# HTTP DELETE 方法

# HTTPException

# HTTP 方法

# HTTP 协议

# HTTPS

# HttpUrl

# HTTP 动词

# DELETE 方法

# GET 方法

# POST 动词

# PUT 方法

# Hypercorn

# HTTP/1

# HTTP/1 *vs.* HTTP/2

# HTTP/2

# HTTPS

# hypercorn-h11

# PIP 安装器

# I

# 相同的 POST 请求

# include_in_schema 属性

# include_router() 方法

# index() 函数

# index() 操作函数

# index() 视图函数

# __init__() 构造函数

# init_db() 函数

# insert() 方法

# insert_one() 方法

# Insomnia

# 交互式 API 文档

# JSON 模式

# OAS

# 路径参数

# 查询参数

# Redoc

# Swagger UI

# 接口

# Inventory_val

# IP 地址

# ipconfig 命令

# IPython

# isalnum() 方法

# J, K

# JavaScript 函数

# jinja2

# 条件与循环语句

# 条件逻辑

# CSS

# data.get(‘langs’)

# endif 关键字

# for 和 endfor 关键字

# JavaScript

# 语言语法

# 库

# 包

# 占位符

# profile.xhtml

# 服务端模板库

# 静态图片

# 模板引擎

# 模板变量

# 模板网页

# url_for() 函数

# Jinja2Templates 函数

# 基于 JSON 的媒体

# JSON 响应

# JSON 模式

# JSONType 类

# Jupyter Notebook

# L

# 分层系统

# list() 函数

# 逻辑表达式

# M

# main()

# main.py

# max_anystr_length

# media_type 参数

# 元数据属性

# 中间件

# add_header() 函数

# @app.middleware(“http”)

# `call_next` 函数

# 自定义

# `GZipMiddleware`

# 插入标头

# HTTP

# `HTTPSRedirectMiddleware`

# `TrustedHostMiddleware`

# `min_length`

# ModelB 类

# 现代 Web 应用框架

# MongoDB

# Motor

#参见 Motor

# PyMongo

#参见 PyMongo

# MongoDB Compass

# MongoDB 查询语言

# Motor

# `client` 类

# `get_collection()` 函数

# GET 操作

# POST 操作装饰器

# PyMongo

# `mount()` 函数

# 挂载子应用

# 挂载 WSGI 应用

# 多客户端聊天应用

# 变更（Mutations）

# `myfunction()`

# `myFunction`

# `mystyle.css` 文件

# N

# `name` 参数

# 嵌套模型

# 数值参数验证

# O

# OAuth

# 访问令牌

# 承载令牌

# 特性

# 授权类型

# 开放授权

# 密码流程

# Pydantic 模型

# SQLAlchemy 模型

# `OAuth2PasswordBearer`

# 访问授权



# 访问令牌，响应体

# 认证函数

# `fastapi.security` 模块

# GET 操作函数

# `index()` 函数

# 密码请求表单

# POST 操作函数

# 服务器返回 401 状态码的响应

# SQLAlchemy 设置

# `token()` 函数

# 用户模型

# `OAuth2PasswordRequestForm`

# 对象语言

# 对象关系映射器（ORM）

# 对象

# 关系

# `open()` 函数

# OpenAPI

# 标准

# 路径操作

# OpenAPI 规范（OAS）

# 操作函数

# 可选参数

# 参数声明顺序

# `ORJSONResponse`

# `orm_mode`

# P

# 参数化依赖函数

# 参数替换

# 参数验证

# `fastapi` 模块

# 元数据

# 数值参数

# 可选关键字参数

# 正则表达式

# 标准 Python 类型

# 字符串参数

# 用户输入

# `Path` 和 `Query` 构造器

# `Path()` 函数

# 路径/端点

# 路径操作装饰器

# 路径操作函数

# 路径参数

# 装饰器

# 员工

# 处理函数

# IP 地址:端口

# 操作装饰器

# 请求 URL

# 类型提示

# 类型解析

# `pip3 install jinja2` 命令

# 占位符标识符

# `PlainTextResponse`

# POST Curl 命令

# Postman 应用

# POST 方法

# POST 操作函数

# POST 请求

# `prod_alchemy`

# 产品对象

# `ProductORM` 模型

# 产品模型

# `ProductVal` 模型

# `profile.xhtml`

# PUT 方法

# PUT 请求

# Pydantic 库

# Pydantic 字段

# Pydantic 模型

# 参数

# 结构

# Pydantic 内置验证

# Pydantic 类型

# PyMongo

# `add_book()` 函数

# `@app.get()` 装饰器

# BSON 表示

# `Collection` 对象

# 文档

# `get_book()` 函数

# `GET /books` 请求

# GET 操作

# `insert_one()` 方法

# `localhost`

# `MongoClient` 类

# MongoDB Compass

# MongoDB 查询语言

# MongoDB Shell

# PIP 工具

# POST 操作

# Pydantic 模型

# 无模式

# 启动 MongoDB 服务器

# Python

# 应用框架

# 内置数据类型

# 字典对象

# 动态类型

# 函数

# 集成开发环境（IDE）

# 交互

# 解释器

# `main.py`

# 现代特性

# 多线程方法

# 提示符

# 标准库

# 变量

# VS Code

# `wsgiref` 模块

# 基于 Python 的 Web 应用

# `python-dotenv`

# `python-multipart` 包

# Q

# 查询

# `Query()` 函数

# 查询参数

# `@app.get()` 装饰器

# `get_employee()` 函数

# 可选参数

# 顺序

# 路径装饰器

# 路径参数

# 查询字符串

# `Query` 的有效载荷

# R

# `readfile()` 生成器

# `RedirectResponse` 类

# Redoc

# 正则表达式

# 远程过程调用（RPC）

# Render Cloud

# 仪表盘

# FastAPI 应用

# 特性

# GitHub 仓库

# 注册

# `__repr__()` 方法

# 表述性状态转移（REST）

# 架构

# 缺点

# *对比* WebSocket

# `response_model`

# `@app.post()` 装饰器

# 属性

# 请求体参数

# `Inventory_val`

# JSON Schema

# 操作装饰器

# 输出数据

# 参数

# POST 请求

# `response_model_exclude`

# `response_model_exclude_unset`

# `response_model_include`

# `Response` 对象

# 响应状态码

# 客户端错误响应

# 信息性响应

# 重定向消息

# 服务器错误响应

# `status_code` 参数

# 成功响应

# 响应类型

# `FileResponse`

# `HTMLResponse`

# JSON 编码器

# `JSONResponse`

# 媒体类型

# `RedirectResponse`

# `StreamingResponse`

# REST 约束

# 可缓存性

# 客户端-服务器

# 按需代码

# 实现优势

# 分层系统

# Roy Fielding

# 无状态性

# 统一接口

# 基于路由的版本

# `Router` 包

# Roy Fielding

# `run()` 函数

# S

# 模式

# 模式定义语言（SDL）

# `schema_extra` 属性

# `schema_json()` 方法

# `SecretStr`

# 安全

# 认证

# 授权

# 基本访问认证

# 基本安全依赖

# 开发流程

# OAuth

# `OAuth2PasswordBearer`

# 参见 `OAuth2PasswordBearer`

# `select()` 方法

# 服务器端脚本

# `Session` 对象

# `Sessionmaker()` 函数

# `set_cookie()` 方法

# `/setcookie` 路径

# 简单对象访问协议（SOAP）

# 单文件应用

# `sniffio` 包

# SQLAlchemy

# `@app.delete()`

# `@app.get()`

# `@app.post()`

# `@app.put()`

# `async`

# 参见 SQLAlchemy 中的 `async`

# 连接数据库

# 核心（Core）

# CRUD 操作

# DB-API 驱动模块

# `declarative_base` 类

# 依赖函数

# 引擎对象

# GET 操作

# 模型

# MySQL

# 对象关系映射器 API

# ORM 模型

# POST 操作

# PUT 操作

# Pydantic 模型

# 会话对象

# SQLite 数据库

# SQL 数据类型

# SQLite

# SQLite Viewer 扩展

# `src` 标签

# Starlette

# Starlette – Python 的 ASGI 工具包

# `startup_event()` 函数

# 无状态性

# `/static` 路由

# 静态资源

# `StaticFiles` 类

# 静态图片

# `static-img.xhtml`

# `static-js.xhtml`

# `status_code` 参数

# 状态码常量

# Strawberry GraphQL

# `Book` 类

# 基于浏览器的用户界面

# FastAPI

# FastAPI 路由

# GraphQL 对象

# IDE

# Insomnia，GraphQL 测试

# 变更类

# 参数，变更函数

# PIP 命令

# `Query` Book 类型

# 查询，GraphiQL IDE

# 查询结果

# `StreamingResponse`

# 字符串搜索算法

# `Student` 模型

# 样式表

# 订阅

# `Suppliers` 模型

# Swagger 文档

# Swagger 接口

# Swagger 工具界面

# Swagger UI

# Curl 表示

# 文档工作方式

# 执行按钮

# 表单参数

# `index()` 函数

# JSON 响应

# 路径操作

# 路径参数

# POST 操作

# 查询参数

# 服务器响应

# 两个 API，单个应用

# `user()` 函数

# Uvicorn 服务器

# T

# `Table` 类方法

# 模板引擎

# 模板继承

# `TemplateResponse()` 方法

# `TestClient` 对象

# 测试

# `AsyncClient`

# 数据库

# 实时数据库

# 覆盖依赖

# 覆盖 `get_db()`

# 设置

# GET 操作函数

# HTTPX 客户端库

# `__init__.py` 文件

# POST 操作函数

# PyTest

# 运行

# `test_list()` 函数

# `test_main.py` 文件

# WebSocket

# `test_list()` 函数

# 顶级域名（TLD）

# 传统类型

# `TypeError` 异常

# 类型提示

# 类型解析

# `typing-extensions` 模块

# U

# `UJSONResponse`

# 未授权用户

# 统一接口

# 统一资源标识符（URI）

# `update_book()` 函数

# `update()` 方法

# `url_for()` 函数

# URL 验证

# 用户自定义异常

# `@app.exception_handler()`

# 404 错误码

# `MyException` 类

# 普通路径操作

# 状态码 406

# Uvicorn

# 包

# 服务器

# `uvicorn.run()` 函数

# V

# 验证

# `@validator` 装饰器

# 虚拟机（VM）

# VS Code 编辑器

# W

# `watchfiles` 包

# Web API

# Web 服务器网关接口（WSGI）

# `websocket_connect()` 方法

# WebSocket

# `asyncio` 循环

# 客户端

# 动作

# JavaScript

# 客户端表单

# 关闭 WebSocket 连接

# 连接

# 事件处理 JavaScript 函数

# FastAPI

# 处理协程

# 处理函数

# `hello()`

# Insomnia

# 多客户端聊天应用

# 协议

# Python

# *对比* REST

# `serve()` 协程

# 服务器端代码

# 支持

# URL 路由

# 测试函数

# Web 模板

# `WSGIMiddleware`

# X

# `-X` 选项

# XML/JSON 表示

# “X-Web-Framework”

# Y, Z

# YAML

# `yield` 语句
