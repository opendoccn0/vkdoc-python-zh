# 8. 生产

为了使我们的后端可访问，我们需要将其部署到服务器上。此外，我们还将为苹果应用商店和谷歌应用商店生成 iOS 应用和 Android 应用。我们将从 Django 部署开始。

市场上有很多托管 Django 应用程序的选项：AWS、Heroku 和 A2 托管，仅举几例。对于我的项目，我使用 DigitalOcean。我并不是在这里进行定价分析或深入比较优缺点。我使用 DigitalOcean 的原因很简单：它们位于纽约。我想支持当地社区。此外，DigitalOcean 为新用户提供 100 美元的信用额度，这对于我们的项目来说已经足够了。您需要使用此链接注册以获取此优惠：[`m.do.co/c/7b96bd81f2d1`](https://m.do.co/c/7b96bd81f2d1)。

如果您计划托管大型可扩展项目，您应该进行更深入的研究。我即将使用的部署概念可以转移到任何其他 Linux 平台。在我们部署后端应用程序之后，我们将构建两个独立的应用程序。一个将是苹果应用商店的 iOS 应用，另一个将是谷歌应用商店的 Android 应用。

> **注意**
>
> 如果您使用此链接注册，DigitalOcean 将为新用户提供 100 美元的 60 天信用额度：[`m.do.co/c/7b96bd81f2d1`](https://m.do.co/c/7b96bd81f2d1)。

## Django 项目部署

> **注意**
>
> 为了部署 Django 项目，我将使用 Git 和 GitHub。如果您不熟悉 Git，请查看 Git 基础知识[`git-scm.com/doc`](https://git-scm.com/doc)，并确保它已安装在您的计算机上。Git 是 Xcode 的标准功能。

### 准备部署

在开始此过程之前，我们需要为 Django 项目准备部署。

首先，我想将 Django 的本地存储应用中的所有 URL 都添加到`/api/`。正如我们之前讨论的，使用 Django 作为后端的主要优势是灵活性和拥有多个前端选项。通过将所有我们的 API URL 与`/api/`前缀分组，我们将表明这些端点将服务于 API 端点。同时，如果我们未来需要为 HTML 模板创建 URL，我们将有更多的选择。例如，稍后，我们可能希望为借阅页面使用空白 URL 模式。在主 URL 分发器 `pizzaproject/urls.py` 中，将`/api/`路径插入 `stores.url` 的 `urlpatterns`。

```
path('api/', include('stores.urls'))
```

如果您稍后想在 Django 项目中创建新应用程序，可以为每个应用程序设置自定义 URL 前缀。

第二，Django 将作为静态文件提供图像、JavaScript 和 CSS 文件。通常，您有两套设置，一套用于开发服务器，这是我们迄今为止一直在使用的，另一套用于生产。转到我们的 Django 项目中的 `settings.py` 文件，在文件的底部，您可以找到文档链接[`docs.djangoproject.com/en/3.1/howto/static-files/`](https://docs.djangoproject.com/en/3.1/howto/static-files/)。

为了帮助服务器获取对静态文件的访问权限，我们需要提供静态和媒体路径。在主 `urls.py` 文件中，我们需要导入 `settings` 和 `static` 函数。

```
from django.conf.urls.static import static
from django.conf import settings
```

为了使 `static` 函数正常工作，我们需要添加静态文件和媒体文件的路径（图 8-1）。

![../images/492392_1_En_8_Chapter/492392_1_En_8_Fig1_HTML.jpg](img/492392_1_En_8_Fig1_HTML.jpg)

图 8-1 将静态和媒体路径添加到 `urlpatterns`

```
+ static(settings.MEDIA_URL, document_root=settings.MEDIA_ROOT)
+static(settings.STATIC_URL, document_root=settings.STATIC_ROOT)
```

翻回到 `pizzaproject` 目录中的 `settings.py` 文件。我们在第 1 章中讨论了许多设置，您可能还记得在生产模式下，`DEBUG` 应该设置为 `False`。

```
DEBUG = False
```

`ALLOWED_HOSTS` 列表应包含此项目的所有域名和 IP 地址。由于我们还没有，我们可以使用`"*"`，这意味着项目可以托管在任何域名或 IP 上。出于安全原因，这不是一个好的选择，您应该在获得一个后立即将其替换为域名或 IP 地址。

```
ALLOWED_HOSTS = [ '*' ]
```

在 `settings.py` 文件的底部，我们需要提供 Django 应该查找静态文件的设置。之前，我们从个人计算机上提供静态文件；现在，我们即将在远程服务器上部署我们的项目，因此静态文件的路径将不同。通常，我有两种选项用于开发和生产模式，并使用 `DEBUG` 在它们之间切换。当我想要更新我的项目时，我会在我的机器上的本地开发服务器上运行它。为了更快地调试，我将 `DEBUG` 变量设置为 `True`，并从我的 Mac 上提供静态文件。当我将代码推送到服务器时，为了安全起见，我将 `DEBUG` 切换为 `False`。将 `DEBUG` 设置为 `False` 将为静态和媒体文件提供不同的路径。

```
if DEBUG is True:
STATIC_URL = '/static/'
STATICFILES_DIRS = [
Path(BASE_DIR, "/static/")
]
MEDIA_URL = '/media/'
MEDIA_ROOT = Path(BASE_DIR, 'media')
else:
STATIC_ROOT = '/var/www/static/'
STATICFILES_DIRS = [
Path(BASE_DIR, '/var/www/static/')
]
MEDIA_URL = '/media/'
MEDIA_ROOT = Path(BASE_DIR, '/var/www/ /media/')
```

我们还没有在服务器上为静态文件指定确切的路径；因此，目前我使用`STATIC_ROOT = '/var/www/static/'`。

`SECRET_KEY` 是您项目中的一个非常重要的元素，您不应该让它对除您的团队外任何人可访问。您可以将它保存在一个单独的文件中，然后只需导入它。

### 部署步骤

部署项目的经典方式是使用 Git。Git 是一个版本控制和跟踪您对代码所做的所有更改的标准工具。如果您经常使用 Git，您就永远不会丢失代码片段。此外，将您的代码保存在远程仓库中以便与您的团队共享可能是个好主意。为此，您可以使用 GitHub 或 Bitbucket。对于这个项目，我创建了一个 GitHub 仓库：[`github.com/programwithus/BookProject`](https://github.com/programwithus/BookProject)。您可以在那里找到我的代码，我将使用它来在服务器上部署我的后端项目。如果我在将来添加了其他内容，如着陆页，您也可以在那里找到它。如果您没有 GitHub 或 Bitbucket 账户，请创建一个。它是免费的。创建一个新的仓库。如果您想精确地跟随我的代码，那么您应该将您的仓库命名为 `BookProject`。如果您不确定如何创建一个新的仓库，请探索 GitHub 或 Bitbucket；它们有大量的教程，介绍如何开始使用它们的服务和 Git。

我喜欢 GitHub 的一个小地方。当您创建一个新的仓库时，它们会提供一个`.gitignore`文件。这是一个重要的部分，用于将本地虚拟环境和数据库排除在远程仓库之外。如果您在创建仓库时没有获得它，请自己创建一个。只需创建一个新文件，并将其命名为`.gitignore`。确保您在文件名前有那个点。虚拟环境文件、数据库和包含敏感信息的文件不应被带到远程仓库中。我们也不需要在服务器上使用它们。我们将在服务器上初始化虚拟环境和新的数据库。在`.gitignore`文件中，您列出所有您不希望 Git 跟踪并带到远程仓库的文件。至少，将这些文件放在您的`.gitignore` 文件中。

```
venv/
db.sqlite3
__pycache__/
```

现在让我们回到我们的 Django 项目；在终端或 CMD 中打开它。确保 `requirements.txt` 文件包含所有已安装的依赖项。

```
pip freeze > requirements.txt
```

还要检查您是否有`.gitignore`文件。在 Mac 上运行 `ls` 命令或 Windows 上的 `dir` 时，文件名前的点使其不可见。您需要使用

```
ls -a
```

在 Mac 上查看所有隐藏文件或运行

```
dir /ah
```

在 MS-DOS 和 Windows 的命令提示符中。

使用以下命令在主文件夹 `pizzavspizza` 中初始化 Git：

```
git init
```

首先，添加`.gitignore`文件并提交更改。

# Git 初始化与服务器配置

## Git 初始化

首先，初始化 Git 仓库并提交 `.gitignore` 文件。

```
git add .gitignore
git commit -m "gitignore"
```

然后对其他所有文件重复这两个步骤。

```
git add *
git commit -m "initial commit"
```

现在所有文件都已本地保存，我们可以添加远程地址；提供从 GitHub 或 Bitbucket 获取的 repo URL 作为 `your_remote_repo_url`。

```
git remote add origin your_remote_repo_url
```

确保已添加。

```
git remote -v
```

执行此命令后，您应该会看到用于获取和推送操作的远程 origin。

最后一步是将您的代码发送到远程仓库。

```
git push origin master
```

执行此命令后，代码应出现在 GitHub 上，您可以在您的仓库中看到它。

## 在 DigitalOcean 上配置 Droplet

现在，是时候在 DigitalOcean 上配置一个 droplet 了。请确保您已注册并可以登录到 [`www.digitalocean.com`](https://www.digitalocean.com)。

如果您已登录，则可以在页面顶部看到创建按钮；点击它并选择 droplets。“创建 Droplets”菜单提供了一组服务器配置选项。我们将使用 Ubuntu Linux，基本最便宜的计划，并且距离最近的数据中心。在我的情况下，将是纽约（图 8-2）。显然，如果您在欧洲或亚洲，您将选择距离您应用程序潜在用户最近的数据中心。

![../images/492392_1_En_8_Chapter/492392_1_En_8_Fig2_HTML.jpg](img/492392_1_En_8_Fig2_HTML.jpg)

**图 8-2** DigitalOcean 上的 Droplet 配置，第 1 部分

为您的服务器选择一个强大的密码和一个简单的主机名。我将使用“`pizza`”作为我的 droplet 的名称，足够简单，不会在以后处理错误输入。我通过艰难的方式学到的一件事是始终备份您的应用程序。我将标记启用备份选项，但对你来说，这将是可选的（图 8-3）。点击创建 Droplet，在一分钟或两分钟后，您应该有一个具有唯一 IP 地址的工作服务器（图 8-4）。

![../images/492392_1_En_8_Chapter/492392_1_En_8_Fig4_HTML.jpg](img/492392_1_En_8_Fig4_HTML.jpg)

**图 8-4** DigitalOcean 上的具有唯一 IP 地址的 Droplet Pizza

![../images/492392_1_En_8_Chapter/492392_1_En_8_Fig3_HTML.jpg](img/492392_1_En_8_Fig3_HTML.jpg)

**图 8-3** DigitalOcean 上的 Droplet 配置，第 2 部分

## 连接服务器与安装环境

有了 IP 地址，您可以通过命令行访问您的 droplet。

要连接到 droplet，我们将使用 SSH 协议和您的唯一 IP（您可以在 DigitalOcean 管理页面上找到它，图 8-4）。

```
ssh root@your_IP_adress
```

系统将询问您是否要连接到服务器；键入 `yes`。这将提示您输入我们在配置 droplet 时创建的密码。

在我们安装 Apache2 服务器、Python 和 Django 之前，我们需要更新 Ubuntu。在您的命令行中，在 `root@pizza:~#` 后键入以下命令：

```
sudo apt-get update
sudo apt-get upgrade
```

`sudo` 命令将赋予您在 Linux 上安装包的超级用户权限，而 `apt-get` 将简化安装过程。在安装过程中，系统可能会询问您是否要继续；选择“Y”表示是。更新可能需要一些时间；请确保您等待直到看到以 `root@pizza:~#` 开头的空命令行。

我们需要安装 Git。

```
sudo apt-get install git
```

现在我们需要安装 Apache HTTP 服务器平台。

```
sudo apt-get install apache2
```

当然，我们还需要安装 Python 和虚拟环境。

```
sudo apt-get install python-pip python-virtualenv
```

为了使 Django 和 Apache2 之间的通信更加顺畅，我们需要安装一些 Python 库。其中一些可能会询问您是否要继续；只需选择“Y”选项。

```
sudo apt-get install python-setuptools python-dev build-essential
sudo apt-get install libapache-mod-wsgi-py3
sudo apt-get build-dep python-imaging
sudo apt-get install python3-pip apache2 libapache2-mod-wsgi-py3
```

## 设置 Django 项目

Django 需要虚拟环境，因此我们需要创建一个特殊的目录。请注意，Apache 已经建立了一个基础设施，我们需要将我们的项目种子放入 `www` 文件夹。

```
cd /var/www
mkdir venv && cd venv
```

在 `venv` 文件夹中，我们将使用 Python3 初始化和激活虚拟环境。

```
virtualenv -p python3 .
source bin/activate
```

`python3` 命令后面的点号不是打字错误。它意味着在 `venv` 文件夹内初始化虚拟环境。如果你的虚拟环境已激活，你可以检查 Python 版本。

```
python --version
```

如果 Python 版本低于最新的版本，不用担心；我们只需要 Python 3，不管小数点后面的数字是多少。目前，我的显示为 Python 3.6.9。

我们可以从远程仓库克隆代码到服务器。但在那之前，我们可以更新 `settings.py` 文件以设置静态和媒体路径。现在我们知道了。路径看起来像这样：

```
/var/www/venv/your_remote_repo_name/pizzaproject/static/
```

- `/var/www/venv` 是我们已经有的。
- `your_remote_repo_name` 应与 GitHub 或 Bitbucket 上的远程仓库名称匹配。
- `pizzaproject` 是我们项目的家目录。在未来的项目中，这应该与主项目目录匹配。
- `Static` 和 `media` 目录应放置在服务器上的主项目目录中。我们还没有它们，但我们即将创建它们。

有了这些更新，我的 `settings.py` 将看起来像这样：

```
if DEBUG is True:
    STATIC_URL = '/static/'
    STATIC_ROOT = '/static/'
    STATICFILES_DIRS = [
        Path(BASE_DIR, "static")
    ]
    MEDIA_URL = '/media/'
    MEDIA_ROOT = Path(BASE_DIR, 'media')
else:
    STATIC_URL = '/static/'
    STATIC_ROOT = '/var/www/venv/BookProject/pizzaproject/static/'
    MEDIA_URL = '/media/'
    MEDIA_ROOT = Path(BASE_DIR, '/var/www/venv/BookProject/pizzaproject/media/')
```

由于更改，我们需要更新我们的远程仓库。运行 `git status` 命令，你会看到所有修改过的文件都显示为红色。

```
git status
```

在 `git status` 之后，你应该会看到 `pizzaproject/pizzaproject/settings.py` 以红色打印出来。

然后你需要添加所有已更改的文件，可以使用“*”代表所有文件，或者添加一个特定的文件，例如，`settings.py`。

```
git add *
```

如果你再次运行 `git status`，你会看到 `pizzaproject/pizzaproject/settings.py` 的颜色已变为绿色。绿色表示它已被添加，现在 Git 正在跟踪该文件。下一个命令应该是“提交”我们的更改。

```
git commit -m "updates to settings.py"
```

一般来说，`commit` 命令后面的消息应该反映你提交的更改。稍后，如果你想重置仓库，这个消息将帮助你识别你正在寻找的提交。

在你的电脑上的最后一步是将更改发送到远程仓库。

```
git push origin master
```

在我们更新了远程仓库之后，我们可以将其克隆到服务器上。在激活的虚拟环境 `venv` 文件夹中，克隆你的远程仓库。

```
git clone you_remote_git_repo
```

如果你想使用我的代码，那么你应该运行

```
git clone https://github.com/programwithus/BookProject.git
```

进入你的项目文件夹；在我的情况下，它是

```
cd BookProject
```

# Django 项目部署指南

## 安装依赖与准备目录

从`requirements.txt`安装所有依赖项。

```
pip install -r requirements.txt
```

对于我们的静态和媒体文件，我们需要在`pizzaproject`目录中创建特殊的文件夹。

```
cd pizzaproject
mkdir static staticfiles media
```

## 获取与验证路径

Linux `pwd`命令可以获取文件或文件夹的确切路径。Windows 命令`cd`打印当前目录。

```
/var/www/venv/BookProject/pizzaproject
```

确保这个路径——或者如果你使用不同的命名约定，你的路径——与`settings.py`文件中的路径匹配（图 8-5）。

![../images/492392_1_En_8_Chapter/492392_1_En_8_Fig5_HTML.jpg](img/492392_1_En_8_Fig5_HTML.jpg)

图 8-5 `settings.py`中静态文件的最终设置

## 初始化数据库与用户

现在我们需要创建一个数据库和一个超级用户。

```
cd pizzaproject
python manage.py migrate
python manage.py createsuperuser
```

这个步骤与我们在第 1 章节中启动 Django 项目时所做的没有区别。

> **注意**
>
> 每次你对项目进行更改并且想要更新服务器上的代码时，你都需要遵循以下步骤：
>
> 1.  `git add files-you-want-to-add`（在你的机器上的本地 git 仓库中）
> 2.  `git commit -m "message"`
> 3.  `git push origin master`
> 4.  使用`ssh root@your-ip`登录到服务器
> 5.  `cd /var/www/venv`（进入 venv 目录并激活虚拟环境）
> 6.  `git pull origin master`（在服务器上的项目目录中运行此命令以从远程仓库获取更新）
> 7.  `python manage.py collectstatic`（如果你需要更新服务器上的静态文件，请确保你在服务器上的 Django 项目中运行此命令）
> 8.  `service apache2 restart`

## 配置 Apache 与 WSGI

在我们将 Django 项目克隆到服务器之后，我们需要将 Apache 与 WSGI 连接起来。默认情况下，Apache 有一个虚拟主机文件`000-default.conf`。我们需要更改配置并将 Apache 指向`pizzaproject`目录中的`wsgi.py`。在服务器上的 Nano 或 Vim 文本编辑器中编辑文件真的很困难。我的建议是使用 Sublime、Atom 或 Visual Studio 编译文件，然后将`000-default.conf`中的默认代码替换为你的配置。在`000-default.conf`中，我们需要提供路径并授权访问静态和媒体文件。指定 Python 的版本和路径。最后，将 Apache 指向`wsgi.py`文件。

```
ServerName localhost
ServerAdmin webmaster@localhost
Alias /static /var/www/venv/BookProject/pizzaproject/static

    Require all granted

Alias /media /var/www/venv/BookProject/pizzaproject/media

    Require all granted

    Require all granted

WSGIDaemonProcess home python-path=/var/www/venv/BookProject/pizzaproject/:/var/www/venv/lib/python3.6/site-packages
WSGIProcessGroup home
WSGIScriptAlias / /var/www/venv/BookProject/pizzaproject/pizzaproject/wsgi.py
ErrorLog ${APACHE_LOG_DIR}/error.log
CustomLog ${APACHE_LOG_DIR}/access.log combined
```

行`/var/www/venv/BookProject/pizzaproject/pizzaproject/wsgi.py`中有`pizzaproject`两次；这不是错误，而是`wsgi.py`文件的正确路径。

复制此代码，确保路径与你的服务器匹配，然后使用 Nano 编辑器，使用以下命令在服务器上打开`000-default.conf`文件：

```
sudo nano /etc/apache2/sites-available/000-default.conf
```

现在用我们的设置替换默认配置；确保使用“Y”保存更改。

## 设置文件权限

我们几乎完成了。最后一步是提供写入数据库的权限。`sudo chown`是更改文件或文件夹所有权的命令。`Chown`代表 change file owner。`sudo chmod 755`命令将允许每个人读取和执行文件。`sudo chmod 777`的意思是使文件对所有人都可读、可写和可执行。安全专家可能会争论我们需要将权限限制为特定用户，我会同意他们。然而，在这里，我们使用`777`代码仅仅是因为 Linux 设置超出了本书的范围，我们只是在学习如何在服务器上部署 Django 项目。按照以下命令提供写入和读取数据库的权限。

```
sudo adduser $USER www-data
sudo chown www-data:www-data /var/www/venv/BookProject/pizzaproject
sudo chown www-data:www-data /var/www/venv/BookProject/pizzaproject/db.sqlite3
sudo chmod -R 775 /var/www/venv/BookProject/pizzaproject
```

根据我们的模型，所有比萨店图片都应该存储在媒体目录中的`pizzariaImages`文件夹中；创建`pizzariaImages`。

```
cd media
mkdir pizzariaImages
```

然后给予添加图片的权限。

```
sudo chmod 777 /var/www/venv/BookProject/pizzaproject/media/pizzeriaImages
```

## 收集静态文件与重启服务

我们需要收集静态目录中的所有 HTML、JavaScript 和图片文件。确保你在`manage.py`文件所在的`pizzaproject`目录中，并运行`collectstatic`命令。

```
python manage.py collectstatic
```

最后一步是重新启动 Apache 以使更改生效。

```
service apache2 restart
```

## 部署后验证与故障排除

部署后，你应该能够使用 IP 地址在浏览器中打开你的项目。500 错误消息通常意味着`000-default.conf`文件中存在问题。回到`000-default.conf`文件并确保你已经提供了正确的路径。另一种找到错误来源的方法是运行命令`python manage.py check`。

目前，我们的应用程序渲染得不多，因为我们创建了一个全新的数据库。所有记录都保留在本地数据库中。你可以登录并创建一些记录，就像我们在第 2 章节中所做的那样。

```
http://your-ip-address/admin/
```

如果你以后想用域名替换 IP 地址，获取一个域名，并使用他们提供的说明将域名指向 IP 地址。你还可以在 DigitalOcean 控制台中找到“添加域名”选项（图 8-4）。

正如我之前提到的，你可以在`http://pizzavspizza.com/api/`（图 8-6）找到我的 Django 应用。

![../images/492392_1_En_8_Chapter/492392_1_En_8_Fig6_HTML.jpg](img/492392_1_En_8_Fig6_HTML.jpg)

图 8-6 已部署到服务器上的 Django 项目

## 转换为独立应用程序

在这里，我们将我们的前端项目转换为 iOS 和 Android 应用程序。我们的后端在服务器上运行，为了进行 API 调用，我们需要提供一个新的 IP 地址（来自托管提供商，图 8-4）或如果你有一个域名，则使用域名。我将使用`http://pizzavspizza.com/api/`作为后端 API。

我们可以在`client.js`文件中简单地用域名替换本地服务器。然而，将后端域名或 IP 设置为环境变量会更好，类似于我们在第 4 章节末尾所做的那样。为了在 React Native 应用程序中实现环境变量，我们需要安装`react-native-dotenv`库。

```
npm install react-native-dotenv
```

导航到`babel.config.js`文件，它位于`App.js`旁边。将`react-native-dotenv`添加到`babel.config.js`文件中的`module.exports`函数，如下所示：

```
module.exports = function (api) {
api.cache(true);
return {
presets: ["babel-preset-expo", "module:react-native-dotenv"],
};
};
```

`react-native-dotenv` 模块允许你从 `.env` 文件中导入环境变量。在 `.gitignore` 文件旁边创建 `.env` 和 `.babelrc` 文件（你可以使用 `ls -a` 命令查看所有隐藏文件）（图 8-7）。如果你在未来的项目中使用私有密钥作为环境变量，请将 `.env` 文件添加到 `.gitignore` 文件中。这将防止敏感数据从远程仓库中泄露出去。`.babelrc` 文件用于运行我们不希望被 `babel` 转换的插件和库。

![图 8-7](img/492392_1_En_8_Fig7_HTML.jpg)

图 8-7
新的 `.env` 和 `.babelrc` 文件。要查看所有文件，请使用 `ls -a` 命令

在 `.env` 文件中，我们将定义 `API_URL`。

```
API_URL=http://pizzavspizza.com
```

确保没有关闭的“/”。

在 `.babelrc` 文件中，添加 `"module:react-native-dotenv"` 作为插件。

```
{
"plugins": [
["module:react-native-dotenv"]
]
}
```

同样，您可能需要考虑为开发、预发布和生产设置多个环境。然后，您只需创建更多文件，`.env.development`、`.env.staging` 和 `.env.production`。在这本书中，我们将使用 `.env` 文件。

我们 `client.js` 文件中的旧 IP 地址可以用来自 `.env` 的导入替换。

```
import axios from "axios";
import { API_URL } from "@env";
export default axios.create({
baseURL: API_URL,
});
```

由于我们所有的 URL 都有一个新的前缀“api”，我们需要更新我们的 `ListView` 和 `AddPizzeria` 组件，特别是调用 API 的 `Axios` 客户端。

让我们更新 `ListView` 组件在 `function_list_view.js` 中的 `getList` 函数，并在 `get` 方法中传递“/api”。

```
const getList = async () => {
console.log(client);
const response = await client.get("/api");
setData(response.data);
};
```

现在我们可以转到 `AddPizzeria` 组件，并在 `post` 方法中添加“api”。同样，所有调用 API 的其他组件都应该更新为 `/api/` 前缀。

```
try {
const response = await client.post("/api/create/", data);
postedAlert();
} catch (error) {
console.log(error);
}
```

在将您的应用程序作为独立的 iOS 或 Android 应用程序发布之前，先对其进行测试并在 Expo 上发布是个好主意。我们在第 5 章介绍了在物理设备上运行项目的流程。

注意

在发布您的应用程序之前，请考虑用 CDN（内容分发网络）上的 `npm` 模块替换已安装的依赖项；这将大大减少您应用程序的大小。

如果您的应用程序在 Expo 上运行且没有错误，^(⁴²)，那么我们可以开始为构建过程设置我们的应用程序。我们将使用 Expo 来构建 iOS 和 Android 应用程序。整个过程在这里有很好的描述：[`https://docs.expo.io/distribution/building-standalone-apps/`](https://docs.expo.io/distribution/building-standalone-apps/)。

我将从 `App.js` 中的 iOS 和 Android 设置开始。为“ios”添加信息。

```
"ios": {
"supportsTablet": true,
"bundleIdentifier": "com.programwithus.pizzavspizza",
"buildNumber": "1.0.0"
}
```

`bundleIdentifier` 应该使用反向域名命名约定来唯一标识我们在 App Store 中的应用程序。`programwithus.com` 是我的域名。您应该使用您自己的唯一名称。如果您没有域名，那完全没问题；您可以使用任何唯一的名称。`buildNumber` 是我们上传的版本。每次您上传一个新版本时，都应该增加这个数字。

对于“android”，我们需要提供类似的信息。`package` 也使用反向域名命名约定，而 `versionCode` 作为应用程序版本。如果由于某种原因您跳过了在 Expo 中运行您的应用程序的互联网部分，请确保在 `app.json` 文件中（图 8-8）有“name”和“slug”的值。

![图 8-8](img/492392_1_En_8_Fig8_HTML.jpg)

图 8-8
在 `app.json` 文件中的最终配置

```
"android": {
"package": "com.programwithus.pizzavspizza",
"versionCode": 1
}
```

最后但同样重要的是应用程序图标。对此有严格的指南。图标应该是一个 1024px x 1024px 尺寸的 `png` 文件。我们使用 Expo，它负责我们应用程序的各个方面。您只需将正确尺寸的 `png` 文件放入我们的 React Native 应用程序的 `assets` 文件夹中。确保您将其命名为 `icon.png`。我们可能需要为 App Store 和 Google Play Store 生成图标。您可以在 App Icon Generator 资源（[`https://appicon.co`](https://appicon.co)）上免费生成图标。App Icon Generator 会确保您的图像根据当前的 iOS 和 Android 标准进行裁剪和保存。

注意

在将您的应用程序发布到 App Store 或 Play Store 之前，请确保在将项目发布到互联网并在手机上的 Expo 应用程序中运行时没有错误。

### iOS 应用程序和 App Store

要构建独立的 iOS 应用程序，您需要注册 Apple 开发者计划 ([`https://developer.apple.com`](https://developer.apple.com)) 并购买 99 美元的年度会员资格。注册过程可能需要几天时间。他们还可能要求您提交您的身份证以验证您的身份。注册过程很简单，当您的注册获得批准时，您就可以开始使用 Expo 构建 iOS 应用程序了。

在 React Native 目录中，运行 `expo build` 命令。

```
expo build:ios
```

Expo 会询问您是否想为 App Store 使用 `archive` 选项或使用 `simulator` 在 iOS 模拟器上运行您的应用程序。由于我计划将我的应用程序部署到 Apple App Store，我将选择 `archive`。接下来，它会询问您是否可以访问 Apple App Store。是的，我已经注册了 Apple 开发者计划。然后您需要提供您的 Apple ID 和密码。在所有信息验证完毕后，Expo 会提供生成 Apple 分配证书的选项。我将选择此选项。之后，Expo 会生成 Apple 推送通知服务密钥，除非您想上传自己的文件。我将让 Expo 生成一个新的密钥。同样，对于 Apple Provisioning Profile 也是如此。在完成此过程后，Expo 会将我们的应用程序放入队列（图 8-12）。您可以通过打开终端中可见的 URL 或登录到 Expo.io（图 8-9）来打开 Expo 仪表板，并遵循此流程。如果您急于完成，您始终可以通过将账户升级到每月 29 美元的优先级构建来从免费社区计划切换到优先级构建。您可以在 Expo 账户设置中找到此选项。

![图 8-9](img/492392_1_En_8_Fig9_HTML.jpg)

图 8-9
您可以在 Expo.io 上监控您的 iOS 应用程序构建状态

构建过程完成后，您可以下载您的 iOS 应用程序作为文件（图 8-9）。我们之前开始的过程已经完成，结果是 iOS 应用程序。
```

要将您的 iOS 应用程序与全世界分享，需要提交到 Apple App Store。在 Apple 开发者中，您将找到 App Store Connect 的链接。点击“我的应用程序”按钮，然后点击加号添加新应用程序。App Store Connect 中的新应用程序窗口将要求您提供应用程序的初始信息。`SKU` 和 `Bundle id` 最初可能听起来很复杂。对于 `SKU`，您应该提供 `"bundleIdentifier": "com.programwithus.pizzavspizza"` 的值（图 8-10）。

![../images/492392_1_En_8_Chapter/492392_1_En_8_Fig10_HTML.jpg](img/492392_1_En_8_Fig10_HTML.jpg)

图 8-10
通过 App Store Connect 上传 iOS 应用程序

在 Expo 的帮助下，`Bundle id` 将会存在；您需要从下拉列表中选择它。将应用程序提交到 Apple App Store 的过程相对简单，App Store Connect 将从这里引导您。

# Android 应用程序和 Google Play 商店

如果您已经在 `app.json` 文件中为 Android 设置了所有必要的设置（图 8-8），那么我们可以转到构建独立的 Android 应用程序部分。在构建 Android 应用程序后，我们可以将其作为文件下载并提交到 Google Play 商店。在我们的 React Native 应用程序的主要文件夹中，运行以下命令：

```
expo build:android
```

在执行此命令后，Expo 会为你提供两个选项：`apk` 和 `app-bundle`。如果你正准备进入生产阶段，那么你应该选择 `app-bundle`；然而，如果你只想看看你的应用在 Android 设备上运行的效果，那么请选择 `apk`。我将选择 `app-bundle`。接下来，Expo 会询问关于 `Keystore` 的问题。`Keystore` 是一种加密密钥的系统。你将需要一个 `Keystore` 来更新你未来的应用。你可以自己生成密钥，或者让 Expo 帮你生成。我将让 Expo 生成我的密钥。这个过程可能会得到一个错误信息。Expo 会要求你安装 `JDK`。`JDK` 代表 Java SE 开发工具包，你可以在 Oracle 网站上免费下载它（[`www.oracle.com/java/technologies/javase-jdk11-downloads.html`](https://www.oracle.com/java/technologies/javase-jdk11-downloads.html)）。

在 Expo 生成你的密钥后，Android 应用的构建只是时间问题。Expo 会将你的请求放入队列中，如果你打开 Expo 仪表板（图 8-11），就可以看到进度，无论是通过登录到 Expo.io 还是使用你在终端中找到的 URL。目前，在我前面有 69 个 Android 应用在队列中（图 8-12）。如果你很着急，你可以随时将免费社区计划切换到优先构建，如果你每月升级账户 29 美元。你可以在 Expo 账户设置中找到这个选项。

![../images/492392_1_En_8_Chapter/492392_1_En_8_Fig12_HTML.jpg](img/492392_1_En_8_Fig12_HTML.jpg)

图 8-12
Expo.io 提供了关于你前面在队列中有多少 Android 和 iOS 应用构建的信息

![../images/492392_1_En_8_Chapter/492392_1_En_8_Fig11_HTML.jpg](img/492392_1_En_8_Fig11_HTML.jpg)

图 8-11
你可以在 Expo.io 上监控你的 Android 应用构建状态

在 Expo 完成构建你的独立 Android 应用后，你可以从 Expo 构建详情中将其作为文件下载。使用之前在终端中相同的 URL 打开 Expo 构建详情或登录到 Expo.io。我们之前启动的过程已经完成，结果是 Android 应用。

要将你的 Android 应用上传并更新到 Google Play 商店，你需要使用密钥。Expo 为我们生成的 `Keystore`。要查看它们，请在主 React Native 应用目录中运行以下命令：

```
expo fetch:android:keystore
```

此命令将获取你的 Android 应用的密钥和密码。你还可以在主目录中的 `.jks`（`yourAppName.jks`）文件中找到相同的密钥和密码；默认情况下，它将被添加到 `.gitignore` 文件中。确保你将它们保存在安全的地方。

从技术上讲，我们已经完成了这里的工作；最后一步是将 Android 应用文件上传到 Google Play 商店。你可以在[`https://play.google.com/apps/publish/signup/`](https://play.google.com/apps/publish/signup/)这里创建一个新的开发者账户。Google Play 将要求支付 25 美元的注册费。在成功注册（图 8-13）后，你将能够将你的 Android 应用上传到 Google Play 商店。我们用 App Icon Generator 创建的应用图标在这里会很有用。

![../images/492392_1_En_8_Chapter/492392_1_En_8_Fig13_HTML.jpg](img/492392_1_En_8_Fig13_HTML.jpg)

图 8-13
Google Play 控制台，你可以在这里上传你的 Android 应用

# 总结

我们已经来到了这本书的结尾，现在是时候总结一下我们在这次旅程中学到的东西。首先，我想看一下大局。我们开发了一个由 Django 驱动的移动应用。我们涵盖了 Django 的所有主要组件。使用 RESTful 架构，我们创建了后端 Web 应用。我希望到现在为止，你对如何启动你的下一个 Django 项目有了坚实的理解。借助 React 和 React Native，我们设计了三个不同的 UI。第一个 UI 将作为一个桌面 Web 应用运行。iOS 和 Android 将是两个独立的智能手机应用。

这本书的目的是给你一个推动，使用我们在这里学到的现代技术来开发更多酷炫的应用。显然，Django 和 React 将来会发布更多更新，增加更多功能。这就是为什么我认为我的角色是解释这些技术背后的主要概念，并教你如何自己构建酷炫且多功能的应用。不要害怕实验，并关注我们讨论过的官方文档，以构建更复杂的 Web 应用。

# 脚注

# 索引

## A

`absolute_url` 属性

`AddPizza` 组件

`AddPizzeria` 组件

`addPizzeria.js` 文件

`addPizzeria_styles.js`

`addPizzeria_valid.js`

`Admin` 应用

`Administration Authtoken`

`admin.site.register` 命令

`Alert` 组件

`Alert` 消息

`Allowed hosts`

Android 应用

Android 模拟器

Android 虚拟设备管理器

`App.js`

`App.js` React Native

App 商店

`ASGI` 模块

`as_view()` 方法

异步函数

`Async` 关键字

`Auth` 应用

身份验证

`create()` 和 `save()` 方法

`Formik` 表单

`get_user_model` 方法

`handleSubmit` 函数

`JavaScript alert()` 函数

`LoginForm`

`loginForm_styles.js`

`loginForm_valid.js`

`regForm.js`

`required()` 方法

`rest_framework.authtoken`

`token`

URL 分发 `pizzaproject/urls.py`

URL 模式

`UserCreateView`

`UserCreateView` 和 `UserSerializer`

`validationSchema` 和 `styles`

`Auth Password Validators`

`Authtoken` 应用

`axios.delete()`

`Axios get` 方法

`axios.patch()` 方法

`axios.post()` 方法

## B

`Babel` 工具

后端，`pizzavspizza` Web 应用

`Create View`

CRUD 视图，编写

`DeleteAPIView`

设计，Django 应用

`Detail View`

模型，定义

`UpdateAPIView`

URLs，设计

内置命令，React

内置 `onChange` 事件处理程序

`bundleIdentifier`

`Button` 组件

## C

`Card` 组件

`Card` 元素

`Card` 列表视图屏幕

`Class Component` API 调用

命令行界面（CLI）

命令行工具

`componentDidMount` 方法

`componentDidUpdate`

`Component PizzaUpdate`

`componentWillUnmount` 方法

`concat()` 方法

`console.log()`

构造函数方法

`Contenttypes` 应用

`CORS_ORIGIN_WHITELIST`

`createBottomTabNavigator` 函数

`createDrawerNavigator()` 函数

`create()` 方法

`Create View`

# Web 开发术语与概念

## Django

### 核心概念
*   **服务器端 Web 框架**：`Django` 是一个高级 `Python` `Web` 应用框架。
*   **设计模式**：遵循 `MVC`（模型-视图-控制器）设计模式。
*   **ORM**：对象关系映射（`ORM`）系统。
*   **中间件**：`Django` 中间件。
*   **`WSGI`**：`Web` 服务器网关接口（`WSGI`）。

### 项目与应用
*   **项目部署**：部署 `Django` 项目。
*   **应用设计**：设计 `Django` 应用。
*   **项目结构**：`pizzaproject` 目录。
*   **管理文件**：`manage.py` 文件。
*   **设置文件**：`settings.py` 文件，包含：
    *   `SECRET_KEY`
    *   `ALLOWED_HOSTS`
    *   `INSTALLED_APPS`
    *   `MIDDLEWARE`
    *   `DATABASES`
    *   `AUTH_PASSWORD_VALIDATORS`
    *   `STATIC`
    *   `CORS` 配置
*   **`URL` 设计**：`urls.py` 文件，定义 `URL` 模式。
*   **`WSGI` 应用**：`WSGI_APPLICATION`。

### 数据库与模型
*   **模型定义**：在 `models.py` 文件中定义模型。
*   **`Pizzeria` 模型**：包含 `logo_image` 字段、`description` 字段。
*   **`__str__()` 方法**：模型的 `__str__()` 方法。
*   **迁移命令**：`makemigrations` 和 `migrate` 命令。
*   **管理界面**：`admin.py` 文件，用于注册模型到 `Django Admin` 索引页面。
*   **超级用户**：`createsuperuser` 命令。

### 视图与序列化
*   **视图编写**：编写 `CRUD` 视图。
*   **`Detail View`**：详情视图。
*   **`Delete` 视图**：删除视图。
*   **检索视图**：检索视图。
*   **`Django REST framework`**：
    *   **安装**：`REST` 框架安装。
    *   **序列化器**：`ModelSerializer` 序列化器，如 `PizzeriaDetailSerializer`、`PizzeriaListSerializer`、`ImageSerializer`、`UserSerializer`。
    *   **`SerializerMethodField()`**：用于自定义字段。
    *   **`HyperlinkedModelSerializer` 类**。
    *   **视图类**：`DestroyAPIView`、`RetrieveUpdateAPIView`、`UpdateAPIView`、`PizzeriaCreateAPIView`、`PizzeriaDestroyAPIView`、`PizzeriaListAPIView`、`PizzeriaRetrieveAPIView`、`PizzeriaRetrieveUpdateAPIView`。
    *   **解析器**：`MultiPartParser`。
    *   **权限**：`getPermission` 函数，相机访问权限。
*   **`URL` 模块**：`urls.py` 文件。

### 管理命令
*   **开发服务器**：`runserver` 命令。
*   **项目命令**：`pizzavspizza_app` 命令，位于 `pizzavspizza` 目录。

## React 与 React Native

### React 核心
*   **`JavaScript` 库**：`React` 是一个用于构建用户界面的 `JavaScript` 库。
*   **虚拟 `DOM`**。
*   **组件**：`React` 组件。
*   **状态**：`React` 状态。
*   **属性**：`React` 属性。
*   **`map()` 函数**：用于渲染列表。
*   **环境变量**：`React` 环境变量。
*   **表单**：`React` 表单。
*   **`Babel` 工具**。
*   **`create-react-app` 命令**。
*   **`npm` 命令**：`npm start`、`npm test`、`npm run build`、`npm run eject`。

### React Native 开发
*   **移动应用框架**：`React Native`。
*   **开发环境设置**。
*   **项目结构**。
*   **物理设备运行项目**。
*   **发布项目到互联网**。
*   **核心组件**：
    *   `View` 组件
    *   `Text` 组件
    *   `Image` 组件
    *   `FlatList` 组件
    *   `TouchableOpacity` 组件
    *   `TouchableWithoutFeedback` 组件
    *   `StyleSheet` 组件
    *   `SafeAreaView` 组件
    *   `Drawer` 组件
    *   `TextInput` 组件
*   **`ImagePicker` 组件**：用于选择图片。
*   **`PhotoPicker` 组件**。
*   **`Expo CLI`**：`Expo` 客户端可在 `Apple App store` 下载。
*   **`Expo` 文档**。
*   **`iOS` 模拟器**与**`Android` 模拟器**。
*   **`Metro Bundler`**。
*   **`react-native-dotenv` 模块**。

### React Navigation
*   **导航库**：`React Navigation`。
*   **安装**。
*   **`NavigationContainer`**。
*   **`Stack.Navigator`**：堆栈导航器。
*   **`createBottomTabNavigator`**：底部标签导航。
*   **标签导航**。
*   **目录抽屉**。
*   **过渡模式**。
*   **组件**：`ScreenA` 组件。
*   **`src/screens` 目录**。
*   **`App.js`**：包含按钮组件。
*   **`ListView` 组件**：位于 `list_view.js` 文件。
*   **`DetailView` 组件**：位于 `detail_view.js` 文件。
*   **`renderTabComponents`**。
*   **`renderScreenComponents` 函数**。

### 状态与生命周期
*   **`useState` 钩子**。
*   **`useEffect` 钩子**。
*   **组件的生命周期**。
*   **`setState`**。

### 网络与数据
*   **`Fetch API with Axios`**。
*   **`FormData` 对象**。
*   **`HTTP` 请求**：`GET`、`POST`、`PATCH`、`DELETE` 方法。
*   **`POST` API 调用**。
*   **`Function` 组件 `API` 调用**。
*   **类组件 `API` 调用**。
*   **向 `API` 发送数据**。
*   **`DummyData`**：来自 `dummydata.json` 文件。
*   **从 `JSON` 渲染数据**。
*   **`image from db.sqlite3`**。

### 表单处理
*   **`Formik`**：用于处理表单。
    *   `handleChange` 方法
    *   `handleSubmit` 函数
    *   `values`
    *   `initialValues`
    *   `onSubmit`
    *   `validationSchema`
*   **`Yup`**：用于验证模式。
    *   `email()` 验证器方法
    *   `required()` 方法
    *   `string()` 方法
    *   `Yup.object()` 函数
*   **`PizzaForm` 组件**：内置 `onSubmit` 处理程序。
*   **登录表单**：`loginForm_styles.js`、`loginForm_valid.js`。
*   **`RegForm` 组件**。

### 组件示例
*   **`App` 组件**：`function App()`。
*   **`Card` 组件**。
*   **`PizzaList` 组件**：位于 `pizzeriaslist.js` 文件。
*   **`PizzaDetail` 组件**。
*   **`PizzaCreate` 组件**。
*   **`PizzaUpdate` 组件**。
*   **`FlatList` 元素渲染 `Card` 组件**。

## API 与数据交互

### `RESTful` 架构
*   **`RESTful API`**。
*   **`RESTful` 架构**。
*   **`CRUD` 操作**：创建、读取、更新、删除。
*   **`HTTP` 协议**。
*   **`HTTP` 状态码**。
*   **`HTTP` 请求方法**：`GET`、`POST`、`PATCH`、`DELETE`。
*   **基于令牌的 `HTTP` 身份验证**：`Token` 模型在 `UserSerializer` 中，`Tokens` 模型。
*   **`CORS`**：跨源资源共享。

### 数据格式与验证
*   **`JSON` 格式**。
*   **可扩展标记语言**。
*   **文档对象模型（`DOM`）**。
*   **验证模式**。
*   **验证传入数据**。
*   **验证数据**。

## 移动应用界面

### 屏幕与导航
*   **详情屏幕**：`Detail view screen`。
*   **卡片列表视图屏幕**。
*   **详情视图屏幕**。
*   **屏幕间传递数据**。
*   **导航**：`SeeReact Navigation`。

### 图像处理
*   **图像组件**。
*   **图像模型字段**：在 `models.py` 中。
*   **图像序列化器**：`ImageSerializer`。
*   **`OnPressPhoto`**。
*   **`selectPhoto()` 函数**。
*   **`launchImageLibraryAsync()` 方法**。
*   **`requestCameraRollPermissionAsync()`**。
*   **上传中状态**。
*   **`postedAlert` 函数**。
*   **在添加比萨饼店表单中的相机胶卷**。
*   **`photo.js` 文件**。
*   **图片图标**。
*   **`logo_image` 字段**：放入 `PizzeriaDetailSerializer` 字段。
*   **`width` 和 `height` 属性**。

### 列表与详情视图
*   **`FlatList` 结构**。
*   **`FlatList` 元素渲染图像**。
*   **`DetailView` 组件**。
*   **`detail_view.js` 文件**。
*   **`detail screen rendering image`**。
*   **`detail screen rendering information`**。
*   **`function_list_view.js`**。
*   **`list_view.js` 文件**：类组件。
*   **`showPizzeriaDetails` 方法**。
*   **`render()` 方法**。
*   **`render` 方法**。

## 工具与命令

### 开发工具
*   **`Postman` 应用**。
*   **`Linux` 命令**：`touch`、`pwd`、`sudo`。
*   **`npm` 命令**：安装 `Yup` 等。
*   **`npx` 命令**。
*   **`keyExtractor`**。
*   **密钥存储**。

### 项目文件
*   **`App.js`**。
*   **`pizzeriaslist.js` 文件**。
*   **`pizzeriaform.js`**。
*   **`pizzeriaupdate.js` 文件**。
*   **`loginForm_styles.js`**。
*   **`loginForm_valid.js`**。
*   **`detail_view.js`**。
*   **`function_list_view.js`**。
*   **`list_view.js`**。
*   **`serializers.py` 文件**。
*   **`views.py` 文件**。

### 比萨饼店应用特定
*   **`pizzavspizza_app` 命令**。
*   **`pizzavspizza` 目录**。
*   **`Pizzeria` 模型**。
*   **`PizzeriaCreateAPIView`**。
*   **`PizzeriaDestroyAPIView`**。
*   **`PizzeriaDetailSerializer`**。
*   **`PizzeriaListAPIView`**。
*   **`PizzeriaListSerializer`**。
*   **`PizzeriaRetrieveAPIView`**。
*   **`PizzeriaRetrieveUpdateAPIView`**。
*   **`deletePizzeria` 方法**。
*   **`updatePizzeriaDetails` 方法**。
*   **`getPizzaDetail()`**。
*   **`get_absolute_url`**。
*   **`get_user_model` 方法**。
*   **`PizzaDetail` 中的 `render` 方法**。
*   **`pizzeria_images` 字段**。
*   **`__init__` 模块**。
*   **`getPermission` 函数**。
*   **`showComponent` 值**。
*   **`onPress` 函数**。
*   **`OnPress` 处理程序**。
*   **`event.preventDefault()`**。
*   **`JavaScript` `toString()` 方法**。
*   **`Meta` 类**。
*   **`get_absolute_url`**。
*   **`return()` 函数**。
*   **`reverse()` 函数**。
*   **`RegexValidator`**。
*   **`UserCreateView`**。
*   **`Virtual` 设备**。
*   **`警告消息`**。
*   **`详细信息文本`**。
*   **`错误文本`**。
*   **`事件处理程序`**。
*   **`存储应用目录**：`存储目录`。
*   **`存储应用`**。
*   **`静态文件应用`**。
*   **`管理应用`**。
*   **`会话应用`**。
*   **`内容类型应用`**。
*   **`认证应用`**。
*   **`消息应用`**。
*   **`独立应用程序`**。
*   **`iOS` 应用程序**。
*   **`消息应用`**。
*   **`虚拟设备`**。
*   **`Django` 管理员登录**。
*   **`Django` 登录页面**。
*   **`登录表单`**。
*   **`条件渲染`**。
*   **`借入页面`**。
*   **`单值`**。
*   **`更改我们的属性`**。
*   **`对象作为属性`**。
*   **`构造函数`**。
*   **`输入信息`**。
*   **`属性值`**。
*   **`添加事件处理程序`**。
*   **`组件 PizzaDetail`**。
*   **`描述字段`**。
*   **`“更新”按钮`**。
*   **`内置 onSubmit 处理程序`**。
*   **`对象`**。
*   **`管理界面`**。
*   **`元数据`**。
*   **`字段`**。
*   **`组件`**。
*   **`条件渲染`**。
*   **`ImagePicker 组件`**。
*   **`OnPressPhoto`**。
*   **`权限，相机访问`**。
*   **`photo.js 文件`**。
*   **`PhotoPicker 组件`**。
*   **`图片图标`**。
*   **`postedAlert 函数`**。
*   **`selectPhoto()`**。
*   **`上传中`**。
*   **`useEffect 钩子`**。
*   **`useState 钩子`**。
*   **`宽度和高度属性`**。
*   **`ImageSerializer`**。
*   **`__init__ 模块`**。
*   **`iOS 应用程序`**。
*   **`iOS 模拟器`**。
*   **`JavaScript toString()方法`**。
*   **`JSX React 表单`**。
*   **`keyExtractor`**。
*   **`密钥存储`**。
*   **`launchImageLibraryAsync()方法`**。
*   **`组件的生命周期`**。
*   **`Linux 触摸命令`**。
*   **`ListView 组件`**。
*   **`list_view.js，类组件`**。
*   **`list_view.js 文件`**。
*   **`登录表单`**。
*   **`loginForm_styles.js`**。
*   **`loginForm_valid.js`**。
*   **`makemigrations 命令`**。
*   **`manage.py 文件`**。
*   **`命令`**。
*   **`命令目录`**。
*   **`createsuperuser 命令`**。
*   **`目录`**。
*   **`Django Admin 索引页面`**。
*   **`Django 管理员登录`**。
*   **`Django 登录页面`**。
*   **`migrate 命令`**。
*   **`runserver 命令`**。
*   **`消息应用`**。
*   **`Meta 类`**。
*   **`Metro Bundler`**。
*   **`中间件`**。
*   **`移动应用程序`**。
*   **`卡片列表视图屏幕`**。
*   **`类组件 API 调用`**。
*   **`详情视图屏幕`**。
*   **`函数组件 API 调用`**。
*   **`来自 HTTP URL 的图像`**。
*   **`网络`**。
*   **`屏幕间传递数据`**。
*   **`模型，定义`**。
*   **`ModelSerializer 序列化器`**。
*   **`models.py 文件`**。
*   **`模型-视图-控制器（MVC）设计模式`**。
*   **`MultiPartParser`**。
*   **`NavigationContainer`**。
*   **`npm run build 命令`**。
*   **`npm run eject 命令`**。
*   **`npm start 命令`**。
*   **`npm test 命令`**。
*   **`对象关系映射（ORM）`**。
*   **`on_delete 参数`**。
*   **`onPress 函数`**。
*   **`OnPress 处理程序`**。
*   **`OnPressPhoto`**。
*   **`PATCH 方法`**。
*   **`PATCH 请求`**。
*   **`PhotoPicker 组件`**。
*   **`PizzaCreate 组件`**。
*   **`PizzaDetail 组件`**。
*   **`deletePizzeria 方法`**。
*   **`描述字段`**。
*   **`PizzaUpdate 组件`**。
*   **`“更新”按钮`**。
*   **`PizzaForm 组件`**。
*   **`内置 onSubmit 处理程序`**。
*   **`构造函数`**。
*   **`输入信息`**。
*   **`pizzeriaform.js`**。
*   **`render()方法`**。
*   **`PizzaList 组件`**。
*   **`属性`**。
*   **`pizzeriaslist.js`**。
*   **`属性值`**。
*   **`render()`**。
*   **`render 方法`**。
*   **`showPizzeriaDetails 方法`**。
*   **`PizzaUpdate 组件`**。
*   **`添加事件处理程序`**。
*   **`更改我们的属性`**。
*   **`组件 PizzaDetail`**。
*   **`描述字段`**。
*   **`对象作为属性`**。
*   **`pizzeriaupdate.js`**。
*   **`PizzaDetail 中的 render 方法`**。
*   **`pizzavspizza_app 命令`**。
*   **`pizzavspizza 目录`**。
*   **`PizzeriaCreateAPIView`**。
*   **`PizzeriaDestroyAPIView`**。
*   **`PizzeriaDetailSerializer`**。
*   **`pizzeriaform.js`**。
*   **`pizzeria_images 字段`**。
*   **`PizzeriaListAPIView`**。
*   **`PizzeriaListSerializer`**。
*   **`Pizzeria 模型`**。
*   **`管理界面`**。
*   **`admin.py`**。
*   **`JSON 格式`**。
*   **`models.py 文件`**。
*   **`对象`**。
*   **`__str__()方法`**。
*   **`PizzeriaRetrieveAPIView`**。
*   **`PizzeriaRetrieveUpdateAPIView`**。
*   **`pizzeriaslist.js 文件`**。
*   **`pizzeriaupdate.js 文件`**。
*   **`POST API 调用`**。
*   **`postedAlert 函数`**。
*   **`Postman 应用`**。
*   **`POST 方法`**。
*   **`post()请求`**。
*   **`Linux pwd 命令`**。
*   **`React`**。
*   **`Babel 工具`**。
*   **`内置命令`**。
*   **`npm run build`**。
*   **`npm run eject`**。
*   **`npm start`**。
*   **`npm test`**。
*   **`内置文件`**。
*   **`组件`**。
*   **`条件渲染`**。
*   **`create-react-app 命令`**。
*   **`跨源资源共享`**。
*   **`删除视图，组件`**。
*   **`设计，前端应用`**。
*   **`详情视图`**。
*   **`handleChange 方法`**。
*   **`安装 Node.js`**。
*   **`JavaScript 库`**。
*   **`npm 命令`**。
*   **`npx 命令`**。
*   **`属性`**。
*   **`详情组件`**。
*   **`借入页面`**。
*   **`map()函数`**。
*   **`PizzaDetail 组件`**。
*   **`PizzaList 组件`**。
*   **`单值`**。
*   **`状态`**。
*   **`更新视图，组件`**。
*   **`虚拟 DOM`**。
*   **`React 组件`**。
*   **`DummyData`**。
*   **`文件 pizzeriaslist.js`**。
*   **`map()`**。
*   **`PizzaList`**。
*   **`pizzeriaslist.js`**。
*   **`pizzeriaslist.js 文件`**。
*   **`从 JSON 渲染数据`**。
*   **`render()方法`**。
*   **`React 环境变量`**。
*   **`React 表单`**。
*   **`React Native`**。
*   **`alert 核心组件`**。
*   **`Android 模拟器`**。
*   **`CLI`**。
*   **`开发环境，设置`**。
*   **`图像组件`**。
*   **`iOS 模拟器`**。
*   **`导航`**。
*   **`SeeReact Navigation`**。
*   **`物理设备，项目运行`**。
*   **`项目结构`**。
*   **`将项目发布到互联网`**。
*   **`StyleSheet 组件`**。
*   **`文本组件`**。
*   **`TouchableWithoutFeedback 组件`**。
*   **`视图组件`**。
*   **`react-native-dotenv 模块`**。
*   **`React Navigation`**。
*   **`App.js`**。
*   **`按钮组件`**。
*   **`App.js 中的组件`**。
*   **`createBottomTabNavigator`**。
*   **`DetailView 组件`**。
*   **`detail_view.js 文件`**。
*   **`目录抽屉`**。
*   **`安装`**。
*   **`ListView 组件`**。
*   **`list_view.js 文件`**。
*   **`ListView 到 App.js 文件`**。
*   **`renderTabComponents`**。
*   **`返回函数`**。
*   **`SafeAreaView 组件`**。
*   **`ScreenA 组件`**。
*   **`src/screens 目录`**。
*   **`Stack`**。
*   **`StyleSheet 组件`**。
*   **`过渡模式`**。
*   **`更新 ListView 组件`**。
*   **`React Navigation 的堆栈导航器`**。
*   **`RegexValidator`**。
*   **`RegForm 组件`**。
*   **`关系数据库`**。
*   **`render()方法`**。
*   **`renderScreenComponents 函数`**。
*   **`renderTabComponents`**。
*   **`requestCameraRollPermissionAsync()`**。
*   **`required()方法`**。
*   **`REST 框架安装`**。
*   **`RESTful API`**。
*   **`RESTful 架构`**。
*   **`RetrieveUpdateAPIView`**。
*   **`检索视图`**。
*   **`return()函数`**。
*   **`reverse()函数`**。
*   **`SafeAreaView`**。
*   **`SECRET_KEY`**。
*   **`selectPhoto 函数`**。
*   **`向 API 发送数据`**。
*   **`SerializerMethodField()`**。
*   **`serializers.py 文件`**。
*   **`会话应用`**。
*   **`setState`**。
*   **`settings.py 文件`**。
*   **`管理应用`**。
*   **`允许的主机`**。
*   **`认证应用`**。
*   **`认证密码验证器`**。
*   **`内容类型应用`**。
*   **`CORS 配置`**。
*   **`静态文件的最终设置`**。
*   **`数据库`**。
*   **`已安装的应用程序`**。
*   **`消息应用`**。
*   **`中间件`**。
*   **`密钥`**。
*   **`会话应用`**。
*   **`静态`**。
*   **`静态文件应用`**。
*   **`WSGI 应用程序`**。
*   **`showComponent 值`**。
*   **`showPizzeriaDetails 方法`**。
*   **`Stack.Navigator`**。
*   **`独立应用程序`**。
*   **`静态文件应用`**。
*   **`存储应用目录`**。
*   **`存储目录`**。
*   **`urls.py 文件`**。
*   **`string()方法`**。
*   **`__str__()方法`**。
*   **`StyleSheet 组件`**。
*   **`sudo 命令`**。
*   **`标签导航`**。
*   **`文本组件`**。
*   **`文本元素`**。
*   **`TextInput 组件`**。
*   **`TextInput 元素`**。
*   **`TextInput 字段`**。
*   **`基于令牌的 HTTP 身份验证`**。
*   **`UserSerializer 中的 Token 模型`**。
*   **`Tokens 模型`**。
*   **`TouchableOpacity`**。
*   **`TouchableOpacity 组件`**。
*   **`TypeScript`**。
*   **`UpdateAPIView`**。
*   **`更新记录`**。
*   **`updatePizzeriaDetails 方法`**。
*   **`URL 模块`**。
*   **`URL 设计`**。
*   **`urls.py 文件`**。
*   **`pizzaproject 目录`**。
*   **`存储应用`**。
*   **`存储目录`**。
*   **`URL 模式`**。
*   **`useEffect`**。
*   **`UserCreateView`**。
*   **`UserSerializer`**。
*   **`useState 钩子`**。
*   **`验证模式`**。
*   **`视图组件`**。
*   **`views.py 文件`**。
*   **`虚拟设备`**。
*   **`警告消息`**。
*   **`Web 服务器网关接口（WSGI）`**。
*   **`Yup`**。
*   **`email()验证器方法`**。
*   **`错误消息`**。
*   **`models.py 文件`**。
*   **`npm 命令，安装`**。
*   **`选项`**。
*   **`验证数据`**。
*   **`验证传入数据`**。
*   **`验证`**。
*   **`Yup.object()函数`**。