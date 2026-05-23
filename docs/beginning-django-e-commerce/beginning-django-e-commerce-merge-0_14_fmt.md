
# 第 15 章 部署

作为网页开发者，我们往往会对将刚刚编写的代码实际部署到生产环境感到不安。我们通常会对将网站上线充满期待，希望其他人能找到它，在杂志上写文章，并使我们一夜成名。但魔鬼藏在细节中。当你开始从开发转向部署时，你开始承担一个更接近系统管理员而不是网页开发者的角色。你停止编写和调试代码，开始担心服务器配置设置、网络安全和带宽成本。这是一顶非常不同的帽子，对于许多开发者来说，这是一个充满问题的领域，我们宁愿让别人去解决。

由于许多开发者将网页项目的部署阶段视为最终步骤，并将其视为向整个互联网社区展示他们开发成果的必要邪恶，他们将其留到最后一刻。在大多数情况下，对于更重大的项目来说，这并不是最有效的方法。就像测试一样，在最佳情况下，你从一开始就应该将你的网站部署到生产环境中。也就是说，在第 2 章，在你第一次为我们的项目配置基本模板之后，你就应该额外走一步，将这些小型模板文件部署到生产环境中。

之所以这样做，是因为部署，就像开发一样，充满了意外和未预见的挑战。我甚至不是指你的网站可能无法处理生产环境中接收到的流量。即使不考虑大量（希望）涌入你的网站页面并给网络服务器带来压力的人，仅仅是从你的开发机器复制文件到你的生产环境，你也会遇到困难。如果你花了几个月开发一个大型应用程序，然后期望在一周内将其全部部署到生产环境中，你将面临巨大的惊喜（或者更准确地说，是一连串的小惊喜）。

不幸的是，无论你使用什么网页框架，部署都是一个高度主观的开发领域。你可能需要将应用程序部署到任何数量的操作系统和硬件配置中。在本章中，我不会谈论系统管理或服务器配置的许多丑陋细节。由于这是一本开发书，我们只将关注你需要采取的额外步骤，以便让你的电子商务网站为野外做好准备。

这包括确保网络服务器可以提供你的 Django 页面，静态媒体不是由你的 Django 应用程序提供，以及你的环境 SSL 配置正确。

在 Django 社区中，有一些工具可以帮助开发者进行部署。其中之一是 Capistrano，它有助于自动化部署过程，还有 virtualenv 和 buildout。

1. http://www.capify.org/
2. http://pypi.python.org/pypi/virtualenv
3. http://www.buildout.org/

这些工具有助于为特定的 Django 项目沙盒化运行环境。我不会在本章中介绍这些工具，因为我对它们的经验非常有限，而且我无法公正地介绍它们。我鼓励你在自己部署网站之前，在网上四处看看并了解更多关于这些工具的信息。

最后，一开始，我想提到，我不是任何提供网页托管、Git 存储库或本章中讨论的任何其他软件的特定供应商的代言人。没有一些具体的例子来谈论部署的如何，你就可以根据自己的需求使用和调整它们。试图在许多抽象的概念中谈论，以便使本章成为所有人的万能药，对任何人来说都不会很有用。因此，为了帮助尽可能广泛的人群，我选择讨论一个非常简单的部署案例，使用一些更常见的软件包。

## Django 哲学

目前，你的 Django 应用程序执行的所有不同功能可能都由一台机器完成。你的开发计算机正在运行数据库服务器、Memcached 后端服务器和 Django 网络应用程序，该应用程序反过来又处理动态网页和静态媒体。你的机器不仅处理你发出的每个请求，还处理所有响应。每次你在浏览器中启动网站时，一切都应该运行得非常快，因为没有任何网络延迟（一切都在你的本地计算机上发生），并且因为只有一个请求者（你）。对于较小的网站，在单个机器上运行所有这些事物在生产环境中并不一定是坏事；如果你的网站足够小，你可以做到这一点，那么我强烈建议你这样做。

当你需要扩展应用程序时，有几个选择。

第一个是垂直扩展。使用这种方法，你试图通过将其放在一个装满了大量 RAM 和多核处理器的巨大计算机上来扩展应用程序。这种方法有几个缺点，最明显的是成本高。尽管内存和硬件的成本一直在下降，但为单台机器增加能力的增量财务成本增长速度比你所购买的能力要快。

一个更好的选择是水平扩展。使用这种方法，你构建你的应用程序，使其可以在多个商品机器上运行。这是谷歌自己专有的数据库存储引擎 BigTable 背后的指导原则。BigTable 是由谷歌工程师设计的，用于在数千台商品机器上管理大量数据。事实上，大多数大型网络应用程序都使用水平扩展作为保持其架构可扩展性的手段。

在横向扩展其网络架构的知名公司中，Facebook、Ebay 和 Amazon 是最著名的例子。

Django 哲学明确站在横向扩展的一边。基本上，Django 的创造者认为，当你部署项目时，你应该通过它们的基本功能将应用程序的不同部分进行逻辑分工。这需要在开发初期进行一些规划，但并不难实现。Django 非常适合部署到大量商品硬件。

事实上，尽管我们迄今为止所做的工作都是在单台机器上完成的，但应用程序的功能相当解耦。如果你明天绝对需要将应用程序拆分到多个小型服务器机器上，你可以很容易地做到这一点。你只需要更改 settings.py 中的配置，各个部分就能在不同的机器之间相互通信。这就是 Django“无共享”哲学的伟大之处。如果你模块化应用程序的功能，那么它将更容易扩展，并且不一定需要服务器机器的援助，这些机器非常昂贵，只有像 NASA 这样的组织才能负担得起。

4. http://labs.google.com/papers/bigtable.html

理想情况下，至少你需要使用四台不同的机器：数据库服务器；Memcached 服务器；用于 CSS、JavaScript 和图形文件的静态媒体服务器；以及用于 Django 动态页面的应用程序服务器。在你设置好这一切之后，你只需要更改 settings.py 文件中的配置设置，并配置你的网络服务器将请求路由到网络上的相应机器。我们不会在本章中采取这种方法：我们只是将所有代码部署到单台机器上。然而，我们将明确调用“水平集成”模型，这样你就可以根据应用程序的需求轻松地移动不同的部分。

我们将分三个阶段处理本章的内容。在第一阶段，我们将设置 Apache 网络服务器来处理对我们网站的所有网络流量，使用 mod_wsgi 使 Apache 能够与我们的 Django 项目接口。在第二阶段，我们将设置 NginX 网络服务器，它将作为前端网络服务器，提供对静态媒体（如样式表和 JavaScript 文件）的请求，并将对动态 Django 页面的请求转发到 Apache 服务器。在最后一阶段，我们将为它们都启用 SSL，以便任何带有 ENABLE_SSL 标志的 URL 页面都可以安全地使用 HTTPS 而不是 HTTP 提供。

本章中的示例将在安装了 Ubuntu Linux Server 8.10 操作系统的机器上进行。我选择使用 Ubuntu，不仅因为它是一个优秀的网络服务器操作系统，而且它很容易获得。如果你选择将 Django 应用程序部署到提供你自己的 VPS 的托管计划（参见下一节“寻找托管计划”），或者部署到亚马逊弹性计算云的机器实例上，你会发现有几种 Ubuntu 版本可供全新安装。此外，它与 Django 的集成非常简单。

当然，Ubuntu 服务器操作系统通常不使用图形用户界面来运行和配置。虽然可以这样做，但出于安全和性能原因，不建议这样做。因此，在本章中，我将从命令行配置托管环境。如果你非常依赖 GUI，并且不喜欢命令行，如果你不熟悉 Unix 系统常见的 ls 和 cd 等基本命令，那么本章中的主题可能很难阅读。

对 Windows 特定要求的部署覆盖将非常有限。我会指出一些与本章中使用的类似解决方案和软件，但警告：根据我的经验，将 Django 与 IIS 集成是一个相当棘手的过程。

## 寻找托管计划

在开始部署之前，你确实有很多决定要做。你将使用哪种网络服务器软件包？你的 Django 应用程序将驻留在什么硬件上？当你为 Django 应用程序寻找托管提供商时，我确实有一些建议：尽量获得 root shell 访问权限。在本书的整个过程中，大多数开发过程都需要我们在系统 shell 中执行命令。

现在有许多托管提供商提供“Python”支持，但这实际上意味着他们提供可以执行 Python 代码的硬件。它们的价格标签非常低，但考虑到你需要花费大量时间和精力才能跳过障碍来获得你想要的东西，这些节省是微不足道的。从长远来看，如果你选择一个提供 root shell 访问权限并允许你配置自己的机器和安装任何你想要的软件的提供商，你会感到更加满意。

幸运的是，在虚拟化的时代，这并不难获得。有几家公司的托管计划提供了虚拟专用服务器（VPS）。你实际上并没有自己的专用物理服务器，但你确实有一个自己的虚拟机，它的行为就像你自己的机器一样。你可以安装自己的操作系统，以及 Django 网站所需的任何其他应用程序。虽然包含 VPS 的托管计划通常比在大量商品 Linux 机器上提供“Python 支持”的共享托管提供商的成本要高一些，但你将节省的时间将远远超过使用共享托管计划所需的时间。

我个人没有调查过所有 VPS 选项，但在 Django 社区中，人们通常对 Webfaction 和 Slicehost 托管 Django 应用程序评价很高。本书的配套网站（http://www.django-ecommerce.com/）就是使用 Slicehost 托管的，我使用他们管理服务器的界面体验非常好。确保你找到一个既经济又满足你其他商业和技术需求的托管计划。

## 第一阶段：Apache 和 mod_wsgi

到目前为止，你很可能一直在使用 Django 内置的开发服务器来运行和预览你的网站，这是通过 manage.py runserver 命令提供的。虽然这对于开发来说很好，但内置服务器从未打算处理网站部署后将要看到的流量量。对于这种负载，你需要使用一个更适合生产使用的更强大的网络服务器。

在这方面，你有几个选择，因为有许多开源网络服务器可供选择，允许你集成 Django 并开始提供页面。在本节中，我们将首先使用 Apache 2.2.8 作为网络服务器。所有对网站的请求都将由 Apache 处理，无论是静态媒体还是动态 Django 驱动的页面。我们在第一阶段创建的架构将类似于图 15-1。

***图 15-1. 客户端的全部请求都由 Apache 和 Django 提供。***

Apache 是互联网上使用最广泛的网络服务器之一，目前托管了绝大多数使用开源技术构建的网站。如果你想知道更多关于 Apache 的信息，请阅读在线文档，或访问 Apache 网站以找到不同的安装方法。

安装 Apache 网络服务器

首先，你需要安装 Apache 2.2.8。在本章中，由于我使用 Ubuntu Linux 服务器进行演示，我将使用名为高级包装工具（APT）的 Debian 软件包管理器来安装 Apache 网络服务器和其他软件。此工具允许你直接从命令行安装软件。因此，为了在 Ubuntu 服务器机器上安装 Apache 2.2.8，你需要在命令行中键入以下内容：

```
$ sudo apt-get install apache2 apache2.2-common apache2-mpm-prefork apache2-utils apache2-threaded-dev
```

此命令安装了五个软件包，在“install”之后逐个列出，以确保你的服务器上可用的所有软件包都可用。

**边栏：关于 Ubuntu 服务器的说明**

出于安全原因，Ubuntu 允许你配置具有不同权限级别的用户帐户。如果你在 Ubuntu 服务器上工作，并在尝试安装 Apache 等软件包时收到“权限不足”的消息，那么你没有足够的权限在你的系统上安装软件。你需要使用 root 帐户登录，或者需要将你的当前用户帐户添加到你的机器上的“sudoers”文件中。这允许你通过在命令前加上 sudo 来安装软件，这将在执行命令之前提示你输入用户帐户密码：

```
$ sudo apt-get install apache2 ...
```

等等...

在本章的其余示例中，我将使用 sudo 作为命令的前缀，希望你的系统配置需要这样做。但是，如果你以 root 用户身份运行，则不需要包含 sudo 来运行命令。

有关如何在 Ubuntu 服务器环境中配置用户帐户以及其他重要安全主题的更多信息，我建议阅读 Sunder van Vugt 的《开始 Ubuntu 服务器管理》（Apress，2007），我发现这是一本非常有用的参考资料，用于配置我的 Ubuntu 服务器。

此外，Linux 系统上的软件包管理器非常有用，但有一个注意事项：当你运行安装命令时，它会扫描可用的软件包列表，并选择具有相同名称的可用软件包。在某些情况下，你可以通过选择正确的名称来明确选择你想要安装的软件包的版本。在其他情况下，你可能不太幸运。例如，你可以通过 apt-get install django 安装 Django，但如果你这样做，那么你无法确定你安装了哪个版本，直到你之后检查安装。

一旦安装了 Apache，你只需要启动你的服务器并测试默认的 Apache 页面是否正常工作。为此，只需运行以下命令：

```
$ sudo /etc/init.d/apache2 start
```

要停止 Apache，只需使用 stop：

```
$ sudo /etc/init.d/apache2 stop
```

要同时启动和停止，只需使用 restart 命令：

```
$ sudo /etc/init.d/apache2 restart
```

一旦你的 Apache 服务器启动并运行，请通过在浏览器中访问 http://[IP Address]/ 来加载默认页面，将你的服务器运行的机器的 IP 地址放入方括号中。如果你运行的是 Debian 版本的 Linux，你应该得到一个非常简单的页面，只有一个用大号标题字母写的“工作正常！”文本。其他发行版可能有默认的 Apache 页面；如果你有任何疑问，请参考你自己的系统上的 Apache 文档，以确保你已正确完成所有操作。

接下来，你需要配置你的环境，以便 Apache 可以与 Django 通信，这是默认情况下不可能的。将 Apache 连接到 Django 有几个选项，其中最受欢迎的是 mod_python 和 mod_wsgi。对于我们的项目，我们将使用 mod_wsgi。

mod_wsgi 是一个 Apache 模块，允许你的 Apache 服务器与 Python 应用程序通信，包括你的 Django 项目。幸运的是，Django 包括将你的项目公开为 WSGI 应用程序的支持，因此连接起来非常简单。

首先，你需要在你的系统上安装 mod_wsgi 模块。在命令行中运行以下内容：

```
$ sudo apt-get install libapache2-mod-wsgi
```

现在我们已经做到了这一点，我们需要将我们的项目复制到这台机器上，然后开始配置 Apache 以开始提供我们的页面。你如何做这取决于你如何管理你的项目的源代码。在第一章中，我提到我假设（乐观地，也是为了你自己的利益）你正在使用一些版本控制软件，如 Git 或 Mercurial，以将你的源代码保存在某个远程存储库中。将源代码复制到你的部署机器上最简单的方法是将远程存储库克隆到你的本地机器上的一个目录中。在我的服务器上，我只是将我的项目克隆到我的用户主目录中，该目录位于 Ubuntu 上的路径 *home*[username]/。

■ **注意** 如果你正在使用 Windows Server 2003 和 IIS 6.0，你可能对 isapi-wsgi 模块感兴趣，该模块是为了帮助将 IIS 与 Python WSGI 应用程序集成而创建的。你可以在以下位置获取源代码并了解更多信息：http://code.google.com/p/isapi-wsgi/。

在进一步操作之前，请记住，你还需要在机器上安装 Django、MySQL 以及你的项目所需的任何其他软件或 Python 模块。你还需要在你的服务器机器上为项目创建数据库。请参阅第 2 章中创建数据库和 MySQL 用户帐户的过程。当然，如果你有一个不在你的本地机器上的专用数据库服务器，那么你不需要这样做。

一旦你在服务器机器上创建了数据库并设置了具有与 settings.py 中匹配的凭据的数据库用户帐户，你只需要运行 manage.py syncdb 实用程序来创建所有数据库表及其在新机器上的索引。

创建 mod_wsgi 文件和 Apache 虚拟主机

首先，我们需要在我们的项目中创建一个 wsgi 脚本，以便将 Apache 与我们的项目集成。此脚本可以位于项目的根目录中，但为了整洁，我们将将其放入一个子目录中。

在你的项目中创建一个名为 apache 的新目录，并在其中创建一个名为 django.wsgi 的新文件。

打开此文件并添加以下代码：

```python
import os, sys

# .wsgi 文件所在目录的路径 ('apache/')
wsgi_dir = os.path.abspath(os.path.dirname(__file__))

# 项目根目录的路径（'apache/'的父目录）
project_dir = os.path.dirname(wsgi_dir)

# 将项目目录添加到系统 PATH
sys.path.append(project_dir)

# 将 settings.py 文件添加到系统 PATH
project_settings = os.path.join(project_dir, 'settings')
```
```


# 明确定义 DJANGO_SETTINGS_MODULE

```python
os.environ['DJANGO_SETTINGS_MODULE'] = 'ecomstore.settings'
```

import django.core.handlers.wsgi

```python
application = django.core.handlers.wsgi.WSGIHandler()
```

当然，如果你在这个例子中的项目名称与我不同，请确保更改 ecomstore。

现在，我们只需要配置 Apache 将请求路由到我们的服务器脚本。为此，我们将在 Ubuntu 服务器上创建一个 Apache 虚拟主机。虚拟主机是在单一机器上维护多个网站的最简单方法。稍后，如果你想在同一服务器上托管另一个 Django 或其他网站，你可以简单地创建一个单独的虚拟主机来处理该网站的流量。

**注意** 你需要做的一件事是确保通过创建 DNS 记录，将你的项目域名指向服务器的 IP 地址。你如何做这主要取决于你的项目托管在哪里，以及你从哪个域名注册商购买了域名。

导航到你的 Apache 2.2 服务器的 ServerRoot，在 Ubuntu 上，位于路径 *etc*apache2\. 在这个目录中，你会看到两个名为 sites-available 和 sites-enabled 的目录。

为了为你的项目创建一个虚拟主机，在 sites-available 内部创建一个新文件，并给它起一个唯一标识你的项目的名字，比如你网站的域名。在这个新文件中，添加新的虚拟主机：

```apache
NameVirtualHost *:80

<VirtualHost *:80>
    ServerAdmin admin@your-domain.com
    # ServerName 对于虚拟主机是必需的
    ServerName www.your-domain.com
    ServerAlias your-domain.com
    Alias /static *path*to/your/project/static
    # DocumentRoot 对于虚拟主机是必需的
    DocumentRoot *path*to/your/project
    WSGIScriptAlias / *path*to/your/project/apache/django.wsgi
    ErrorLog *var*log/apache2/error.log
    LogLevel warn
    CustomLog *var*log/apache2/access.log combined
</VirtualHost>
```

使用基于名称的虚拟主机需要 NameVirtualHost 指令，其参数与虚拟主机匹配。注意，我们已经指定了 ServerName 和 ServerAlias，这样对网站 www 和非 www URL 的请求都会被路由到我们的项目，并由我们在第 11 章中创建的 URLCanonicalizationMiddleware 类进行修正。当然，你需要编辑这些设置，使其适用于你的网站，用你网站的实际域名替换 your-domain，用项目实际路径替换 *path*to/your/project，无论它在你的系统中的哪个位置。

当然，你可能希望更改管理员的电子邮件地址。

此外，我们使用了 Alias 指令，以便将 Apache 指向包含我们的静态媒体文件的目录。任何进入网站的 URL 路径为 /static 的请求都将由 Apache 从这个目录中提供服务，而不会以任何方式涉及 Django。下面是连接 Apache 和 Django 的指令。DocumentRoot 指向包含我们的 Django 项目的目录，WSGIScriptAlias 指向我们之前创建的 django.wsgi 文件。

**注意** 如果你想了解更多关于如何配置虚拟主机或 Apache 整个 Web 服务器的信息，我建议查看 Peter Wainwright 的 *Pro Apache: 第三版*（Apress，2004），这是一本非常有价值的 Apache 所有功能的介绍和概述。

为了启用我们新的虚拟主机，你需要在 sites-enabled 目录内部创建一个指向 sites-available 目录中虚拟主机配置文件的符号链接。

在 Debian 安装中，有一个你可以使用的工具来完成这个任务。运行以下命令以创建此链接。如果你的虚拟主机文件名称不是 ecomstore，请确保使用该名称。

```bash
$ sudo a2ensite ecomstore
```

完成此操作后，导航到你的系统上的 Apache sites-enabled 目录，查看文件夹的内容。你应该在文件夹内看到另一个指向“它工作！”页面的默认符号链接。为了保险起见，现在就删除这个符号链接。你也可以运行以下命令来禁用此默认网站：

```bash
$ sudo a2dissite default
```

为了确保 Apache 正在服务器上监听传入请求，你需要确保 ServerRoot 目录中的 ports.conf 文件包含以下行，指示服务器在 Web 服务器的 80 端口上监听传入的网络请求：

```apache
Listen: 80
```

现在，为了验证你是否正确实现了这一功能，最终的测试是删除当前通过 Django 提供静态媒体服务的 URL 条目。在你的项目根目录的 urls.py 文件中，取消注释或完全删除以下行：

```python
#(r'^static/(?P<path>.*)$', 'django.views.static.serve',
# { 'document_root' : os.path.join(settings.CURRENT_PATH, 'static') }),
```

如果您将这些行条件化，仅在 DEBUG 设置为 True 时才存在，那么您现在不需要担心删除这些行。

![](img/index-355_1.jpg)

完成这些后，您只需重新启动 Apache 网络服务器，以便虚拟主机生效：

```bash
$ sudo /etc/init.d/apache2 restart
```

假设您的项目中没有其他配置错误，您应该能够在浏览器中导航到您网站的域名，您项目的所有请求都将路由到项目目录。

第二阶段：使用 Nginx 处理静态媒体

目前，Apache 正在处理所有静态媒体的请求。理想情况下，您可以在与 Django 应用程序分开的机器上创建一个静态媒体服务器，这样图形和 CSS 样式表文件的请求就会被路由到并在此机器上提供服务。这样，应用程序服务器就可以自由地将其处理能力用于更重要的任务，例如提供 Django 页面。

NginX10（发音为“EngineX”）是一个功能齐全的网络服务器，在服务静态媒体方面可能比 Apache 更合适。在本节中，我们将配置 Nginx 作为我们的公共网络服务器，接受我们项目的所有传入请求。然后，它将把这些请求分配给动态 Django 驱动的页面请求和静态媒体文件请求，将动态页面的请求转发到我们在上一节中设置的 Apache 虚拟主机，并且完全不涉及我们的 Django 项目来处理任何静态媒体请求。架构将类似于图 15-2。

***图 15-2.** NginX 将请求在静态媒体文件和 Apache / Django 之间分配。*

不幸的是，对于我的 Windows 读者来说，如何将 Nginx 与 IIS 集成的完整讨论超出了本书的范围。如果您计划使用 IIS 并通过 Nginx 来服务静态媒体，我建议使用两个单独的服务器，而不是尝试在同一个机器上使用 Nginx 将请求转发到运行的 IIS。

安装和配置 Nginx

当然，在开始使用 Nginx 之前，您需要安装它。幸运的是，有一个 Debian 软件包可以使用 apt-get 语法安装：

```bash
$ sudo apt-get install nginx
```

Nginx 的配置与 Apache 配置的许多方面相似。例如，为了配置我们的单个网站，我们将创建一个 Nginx 虚拟主机文件。为此，导航到 Nginx 的 ServerRoot，与 Apache 类似，位于您的 Ubuntu 路径中的 *etc*nginx。您会在该文件夹中看到相同的两个目录：sites-available 和 sites-enabled。这两个目录在 Nginx 中与在 Apache 中执行的功能相同：您将您的网站虚拟主机配置文件放在第一个目录中，并为每个您想要启用的网站在该第二个目录中创建符号链接。

在 sites-available 中为虚拟主机创建一个新文件，再次给它一个唯一标识您网站的名字。您网站的域名或其他描述性字符串将完全合适。

将以下内容添加到该文件中，以创建虚拟主机：

```nginx
server {
    listen 80;
    server_name www.your-domain.com your-domain.com;
    location / {
        access_log *var*log/nginx/localhost.access.log;
        proxy_pass http://127.0.0.1:8080;
    }
    location /static {
        root *path*to/your/project;
    }
}
```

我们在这里使用的架构非常简单。一旦启用，我们的 Nginx 虚拟主机将监听我们的网络服务器上的 80 端口的所有传入请求。任何以 /static 开头的 URL 路径的请求都将由我们的 Nginx 网络服务器提供服务。我们已将此位置的根设置为我们的项目根。因此，如果请求为 http:*/www.your-domain.com/static/some-image.gif，Nginx 将在 *path*to/your/project/static/some-image.gif 中查找它应该作为响应提供的服务器文件。

然而，任何不以 /static 开头的 URL 路径的请求都是对 Django 动态页面的请求，我们将此请求转发到我们在上一节中创建的 Apache 虚拟主机。这还不会立即工作，因为我们的 Apache 虚拟主机仍在 80 端口上监听传入请求，而这些请求的来源并不局限于来自 127.0.0.1（即 localhost）的请求，但我们将很快解决这个问题。

这种简单方法有一个小小的缺点。目前，所有通过 Nginx 转发到 Apache 的请求似乎都来自 IP 地址 127.0.0.1，即 localhost。从技术上讲，这是准确的，但您不希望日志文件或应用程序中的 IP 地址被这种从 Nginx 到 Apache 的请求代理所吞没。为了解决这个问题，我们需要安装 Apache 的逆向代理和转发模块，简称为 mod_rpaf。

幸运的是，有一个 APT 安装程序可以在您的服务器上提供这个模块。

```bash
$ sudo apt-get install libapache2-mod-rpaf
```

现在，我们需要配置 Nginx，以便将每个传入请求的 IP 地址以及它通过代理发送的每个请求一起转发给 Apache。将以下三行添加到您的 Nginx 虚拟主机文件中的第一个位置设置：

```nginx
location / {
    access_log *var*log/nginx/localhost.access.log;
    proxy_pass http://127.0.0.1:8080;
    proxy_set_header X-Real-IP $remote_addr;
    proxy_set_header Host $host;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
}
```

完成这些后，您只需通过进入 *etc*nginx/sites-enabled 并为您在 sites-available 目录中的虚拟主机文件创建一个符号链接来启用站点。在 *etc*nginx 内部运行以下命令以创建链接：

```bash
$ sudo ln -s sites-available/ecomstore sites-enabled/ecomstore
```

更新 Apache 虚拟主机

现在我们已经设置了 Nginx 虚拟主机，我们需要对我们的 Apache 虚拟主机进行一些编辑，以处理我们对 Nginx 所做的更改。打开您网站的 Apache 虚拟主机文件，并将虚拟主机的开头元素从以下内容更改为：

```apache
<VirtualHost *:80>
```

到以下内容：

```apache
<VirtualHost 127.0.0.1:8080>
```

在文件顶部的虚拟主机配置上方，更新 NameVirtualHost 指令：

```apache
NameVirtualHost 127.0.0.1:8080
```

我们的虚拟主机现在将监听来自 IP 地址 127.0.0.1 的请求，这是所有来自本地机器上的 NginX 的请求，端口为 8080。使用端口号 8080 是一个任意数字。如果您已经使用此端口用于其他应用程序，则可以指定不同的数字。但是，请确保您使用一个大于 1024 的数字，因为操作系统和应用程序为其他用途保留了大多数低于此值的端口号。

当您在 Apache 虚拟主机内部时，在虚拟主机的底部添加以下三行，以便 mod_rpaf 模块可以处理来自 Nginx 代理请求的外部 IP 地址转发：

```apache
CustomLog *var*log/apache2/access.log combined
RPAFenable On
RPAFsethostname On
```



## RPAFproxy_ips 127.0.0.1

</VirtualHost>

并且，作为最后的更改，我们需要确保 Apache 本身正在监听我们虚拟主机中指定的端口号（在我们的例子中，端口号为 8080）上的传入请求。打开上一节中编辑的 `ports.conf` 文件，并更改该行，以便 Apache 现在将监听 8080 端口：

```plaintext
Listen 8080
```

如果一切设置正确，您的网站应该仍然在 `/path/to/static` 路径下提供媒体服务，但只是不是通过 Apache。

完成所有这些后，您只需确保 Apache 和 NginX 服务器都在运行，如果它们正在运行，则重新启动它们以使我们所做的更改生效。您可以使用与 Apache 相同的命令以相同的方式启动、停止和重新启动 NginX。为了重新启动两个服务器，请在命令行上运行以下命令：

```plaintext
$ sudo /etc/init.d/nginx restart
$ sudo /etc/init.d/apache2 restart
```

完成这些后，您应该会看到静态媒体由 NginX 提供服务，动态请求被转发到 Apache 和 Django。

### 第三阶段：配置 SSL

尽管我们的 Web 应用程序非常复杂，但它仍然缺少一个非常关键的功能：SSL。目前，所有页面都是通过 HTTP 协议提供的，这是一个不安全的协议。这意味着如果您从提交订单表单的客户那里接受信用卡信息，在传输过程中没有任何加密或安全措施来保护信息。任何稍有技术能力的人都可以在网络传输过程中嗅探信息包，并且可以毫不费力地窃取客户的信用卡信息。

在互联网上安全传输信息是通过安全套接字层（SSL）和名为 HTTPS 的协议来完成的，这与负责传输大多数页面的普通 HTTP 不同。HTTPS 通信默认情况下在不同于 HTTP 的端口上进行；HTTP 使用默认端口 80，而 HTTPS 在 443 端口上进行通信。更重要的是，HTTPS 使用**非对称加密**加密服务器和客户端之间发送和接收的所有信息。

非对称加密与第 12 章中简要讨论的对称加密协议不同，因为加密和解密功能使用的是两个不同的密钥。使用单个密钥在互联网通信中使用的传统加密的问题在于，您的 Web 服务器可能正在与数百个浏览器进行通信，而这些浏览器之前没有过任何联系，服务器和客户端无法使用单个密钥来加密信息。这是因为服务器无法安全地将密钥传输给客户端。如果您的 Web 服务器需要将加密密钥“明文”发送给每个客户端以与每个客户端建立安全连接，那么密钥可以被拦截并被任何人使用。在这种情况下，您根本就没有保护您的网络流量。为了使对称加密工作，密钥必须是保密的。

非对称加密使用**公钥加密**。使用这种加密形式，有两个密钥：一个公钥和一个私钥。公钥被自由地分发给每个客户端，而私钥安全地存储在服务器上，永远不会与任何人共享。这两个密钥在数学上是相关的，这允许一些非常有趣的行为。首先，在传输之前，消息由服务器使用私钥加密。接收后，它们由客户端使用相应的公钥解密。然后，从客户端发送到服务器的任何通信都使用公钥加密，并在服务器上使用私钥解密。

这不仅意味着信息在传输过程中被安全加密，而且消息的密文也作为验证发送消息的人是谁的一种手段。如果客户端或服务器无法解密从另一端接收到的信息，那么就假设使用了错误的密钥进行加密，发送者不是他们声称的人。这样，加密密钥作为数字签名，允许客户端和服务器验证消息的来源。

关于 SSL 和安全的通信还有更多内容，但这个描述对我们的目的来说已经足够了。这个谜题的第三部分是：证书颁发机构。您知道，任何人都可以简单地为他们自己的 Web 服务器生成一个证书和私钥，并开始提供页面。

然而，普通互联网用户在随机网站上冲浪时，无法确定每个网站是否合法。为了解决这个问题，一个第三方仲裁者，称为证书颁发机构，对服务器的证书进行数字签名。当网站的加密页面被加载时，浏览器会检查该网站的证书是否已被信誉良好的证书颁发机构验证。如果证书未被验证，浏览器会显示有关服务器证书无效的错误消息。

在原则上，这是可行的，因为恶意网站不太可能去麻烦让证书颁发机构验证他们的证书。然而，在现实中，它有其局限性，因为它假设互联网消费者会注意他们的浏览器抛出的错误。

此外，仅仅因为一个网站的证书已被签名，并不意味着该网站是安全的。这只是一种旨在帮助精明的消费者区分合法和潜在的欺诈网站，并减少互联网上总体恶行的措施。

最知名的证书颁发机构可能是 Verisign；11 然而，他们并不是唯一可以验证您的证书的选项。通过像 Verisign 这样的公司验证您的证书的过程相当简单。为了使您的证书由信誉良好的证书颁发机构进行数字签名，您首先需要生成一个包含您和您的网站基本信息的证书签名请求（CSR）（我们稍后将进行此操作）。然后，您将 CSR 提交给您选择的证书颁发机构，证书颁发机构将返回一个证书，然后您可以将该证书安装到您的 NginX 服务器上以处理安全通信。完成此操作后，浏览器应停止显示有关您的网站合法性的警告消息。

为了开发和测试目的，我们可以生成我们自己的私钥以及相应的签名证书请求。这将允许您使用 SSL 测试您的页面。

然而，我们自己的自签名证书不适用于生产使用。您是否曾经尝试通过 HTTPS 访问网页，并收到一条关于当前网站真实性无法验证的神秘消息？如果您没有通过信誉良好的证书颁发机构签名您的证书，用户将看到这个令人恐惧的错误。

为了生成密钥和证书，我们将使用大多数 Linux 发行版上安装的 OpenSSL12 库，包括我们自己的 Ubuntu 服务器。首先，在您的 Ubuntu 服务器上的某个位置创建一个目录，您可以在其中进行实验并生成设置 SSL 所需的文件。在我的情况下，我在服务器的家目录中创建了一个名为 `sandbox` 的目录。首先需要做的事情是生成服务器在通信中使用的私钥。

```plaintext
$ openssl genrsa -des3 -out ecomstore.key 1024
```

执行此命令将提示您输入密码；输入一个简单的密码以生成密钥。

生成过程愉快。这将在目录中名为 `ecomstore.key` 的文件内创建私钥。

下一步是创建证书签名请求。输入以下命令，它使用你刚刚创建的私钥文件来生成一个名为 `ecomstore.csr` 的文件，该文件包含有关证书的详细信息：

```plaintext
$ openssl req -new -key ecomstore.key -out ecomstore.csr
```

运行此命令后，你将收到一系列关于你的站点的问题，例如你开展业务的地方、公司名称和电子邮件地址。这里有一个非常关键的误解，你必须意识到并正确回答。它会询问你的“通用名称”，括号中的文本无助于理解，“(例如 YOUR 名称)”。这不是询问你的名字，这是你出生那天父母给你的。在这里，你需要输入你打算在哪个域名下运行你的站点。这*必须*与你在 URL 中打算使用的域名匹配。如果你打算在 www.your-domain.com 下运行，你必须输入这个，而不是 your-domain.com。如果域名和输入的内容不完全匹配，当你的客户尝试访问你站点的安全页面时，他们将会收到奇怪的浏览器警告。

到此为止，你现在有一个证书签名请求文件，这是你提交给证书颁发机构以获取服务器签名证书的文件。然而，在我们的例子中，我们将继续自己完成这个过程。

11 http://www.verisign.com/
12 http://www.openssl.org/

接下来，我们需要移除我们为密钥文件输入的密码。为此，在同一目录中重命名密钥文件：

```plaintext
$ mv ecomstore.key ecomstore.key.backup
```

然后，使用新的密钥文件生成另一个不需要密码的密钥文件。你需要输入之前输入的密码，以便使以下命令运行：

```plaintext
$ openssl rsa -in ecomstore.key.backup -out ecomstore.key
```

密钥文件上的密码确实为我们提供了一点点额外的安全性，但我们选择移除它的另一个非常好的原因是：如果你留下密码，那么每次你重新启动 NginX 服务器时，你都会被提示输入密码。这也包括服务器机器因任何原因重新启动的情况，例如电源故障或其他服务器应用程序错误。NginX 服务器将会挂起，无法完全重新启动，直到你回到终端并输入你的密码。在这段时间内，客户将无法访问你的站点。因此，我选择完全移除密码。

现在，我们只需要使用私钥文件和证书签名请求创建实际的证书文件：

```plaintext
$ openssl x509 -req -days 365 -in ecomstore.csr -signkey ecomstore.key -out ecomstore.crt
```

这将创建 `ecomstore.crt` 证书文件，有效期一年。为了使这些文件可供我们的服务器使用，我们只需要将它们复制到服务器上相关的目录。它们可以放在你喜欢的任何地方，但在 Ubuntu 服务器上，私钥文件和证书分别保存在 `/etc/ssl/private` 和 `/etc/ssl/certs` 目录中。因此，要完成整个操作，你只需要将这两个文件复制到它们的目录：

```plaintext
$ sudo cp ecomstore.key /etc/ssl/private/
$ sudo cp ecomstore.crt /etc/ssl/certs/
```

到此为止，你现在不需要保留刚刚创建的文件。你可以保留它们直到你确认它们可以正常工作，但请确保你至少从你刚刚使用的目录中移除私钥文件 `ecomstore.key`。你想要保留这个密钥的秘密，并且不希望它在不可靠的地方随意放置。

### **边栏：Windows 服务器上的证书**

为了为在 IIS 6.0 下运行的站点生成证书，你可能想要遵循一个稍微不同的过程...不同的步骤集，无需安装 OpenSSL。为了生成证书，打开 IIS 管理器，并展开网站列表。右键单击您想要创建证书的网站，然后从菜单中选择“属性”。

您应该看到一个名为“目录安全”的选项卡。在此选项卡下，有一个名为“服务器证书”的按钮。单击此按钮，您将进入向导。按照步骤创建新证书，并将其保存到文本文件中。稍后，您可以提交此证书到证书颁发机构。

现在，我们只需确保 NginX 正在监听传入的 HTTPS 请求。

请记住，我们的服务器当前正在端口 80 上监听常规的不安全网络流量，但现在，它不会为 443 端口的流量提供服务，这是我们需要的。为此，我们需要向我们的 NginX 虚拟主机文件中添加另一个服务器条目。

打开文件，在第一个服务器条目下方添加以下内容：

```plaintext
server {
    listen 443;
    ssl on;
    ssl_certificate /etc/ssl/certs/ecomstore.crt;
    ssl_certificate_key /etc/ssl/private/ecomstore.key;
    server_name www.your-domain.com your-domain.com;
    location / {
        access_log /var/log/nginx/localhost.access.log;
        proxy_pass http://127.0.0.1:8080;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header Host $host;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-ssl on;
    }
    location /static {
        root /path/to/your/project;
    }
}
```

与文件中的其他服务器条目相比，这里有几个关键差异。第一个是我们监听传入请求的端口号。紧接着，有三个新条目启用了我们网站的 SSL。这三行配置 `ssl` 设置为开启，并将虚拟主机指向我们机器上证书和私钥文件的位置。

您应该注意的最后一个关键差异是我们添加到代码中的附加 `proxy_set_header` 条目。这是因为我们的服务器配置中 `SSLRedirect` 类出现的一个小错误。目前，我们的 Django 应用程序由 Apache 服务器提供页面服务，而 Apache 服务器目前对我们的 NginX 中设置的任何 SSL 设置一无所知。一个安全的请求通过 HTTPS URL 进入网站时，将被 NginX 转发到 Apache，Apache 将请求发送到我们的 Django 项目。`SSLMiddleware` 将捕获请求，并使用 `request.is_secure()` 方法检查其是否安全。然而，由于来自 NginX 到 Apache 的请求 *不是* 安全的，`SSLRedirect` 将假设请求应该是不安全的，并尝试将我们的请求重定向到不安全的 URL。然而，当发生这种情况时，`SSLRedirect` 将捕获重定向，发现 URL 条目中的 SSL 参数设置为 True，并尝试重定向到安全页面。

我们这里有一个无限循环，会在安全和不可安全之间来回重定向，直到您的 Web 服务器或浏览器厌倦了尝试服务请求。这可以通过向所有来自 NginX 到 Apache 的请求添加标题来修复。如果您打开 `SSLMiddleware.py` 文件并向下滚动到 `is_secure()` 方法，您应该看到以下两行：

```plaintext
if 'HTTP_X_FORWARDED_SSL' in request.META:
    return request.META['HTTP_X_FORWARDED_SSL'] == 'on'
```

这检查每个请求是否有名为 `HTTP_X_FORWARDED_SSL` 的 HTTP 标头。只要我们向从 NginX 代理到 Apache 的每个请求添加此标题，`is_secure()` 方法将返回 True，我们的页面将以安全方式提供服务，并且可以安全地避免无限循环。

现在，您已经将此配置到虚拟主机文件中，进入 `settings.py` 并将 `ENABLE_SSL` 配置变量设置为 True。在重新启动 Apache 和 NginX 之后，您现在应该能够在浏览器中看到通过 HTTPS 服务的安全页面，而不是 HTTP。当然，如果您使用的是自签名证书而不是证书颁发机构，您最初会看到一个相当不友好的错误 337。

### 第 15 章 部署

当你第一次尝试加载页面时，浏览器会显示一条消息。记得在实际上线部署你的网站之前，让你的证书得到签名！

使用 Django 传输数据

你很可能在这本书的其他部分花费了大量时间，将数据添加到本地开发机器上的数据库中，现在，你需要将所有这些信息传输到生产机器上。然而，你不能简单地“复制”一个数据库从一个服务器到另一个服务器。你需要采取额外的步骤在机器之间传输数据。

幸运的是，使用几个内置的 Django 命令，这并不太难。在第 14 章中，我们使用 `manage.py dumpdata` 命令创建了 JSON 固定文件。还有一个命令允许你将 JSON 文件数据加载到你的数据库中：`manage.py loaddata`。因此，你可以在开发机器上使用 `dumpdata` 创建一个包含所有产品目录信息的 JSON 文件，将该文件传输到你的生产服务器，然后使用 `loaddata` 将其加载到你的生产数据库中。

因此，要创建一个包含你的目录应用所有数据的文件，你会这样做：

```plaintext
$ python manage.py dumpdata catalog > catalog_data.json
```

这将在你的项目根目录中创建一个名为 `catalog_data.json` 的 JSON 文件。如果你使用版本控制软件来复制你的文件，你只需要将此文件添加到存储库中。然后，从远程存储库中将此文件拉取到你的生产机器上，并执行 `loaddata` 命令：

```plaintext
$ python manage.py loaddata catalog_data.json
```

这将将从你的开发数据库中的记录安装到你的生产数据库中。

**注意** 如果你一直在你的开发机器和生产机器上维护不同的数据集，你可能会在尝试合并这两个数据集时遇到困难。此示例假设你想要将开发机器上的数据库表中的数据复制到生产数据库中的空表中。

数据库引擎，如 MySQL 和 PostgreSQL，也附带了一些实用程序，允许你将数据库服务器中的数据导出到文件，并将该文件的内容提取到另一个数据库服务器中。

对于 MySQL 用户，你想要使用 `mysqldump`13 实用程序，它允许你使用一些非常简单的命令将模式、一个或多个数据表或整个数据库导出到文件。PostgreSQL 用户可以使用等效的 `pg_dump`14 命令来完成此操作。

管理界面样式

在我们网站的部署中，仍然缺少的是美化 Django 管理界面的 CSS 样式。在你网站部署后，引用管理界面的样式表的链接标签不再指向正确的方向。幸运的是，这是一个非常简单的问题；我们只需要创建一个指向 Django 样式表所在目录的链接，然后设置一个简单的配置变量。

Django 管理界面的媒体文件位于你的 Django 源代码中的 `django/contrib/admin/media`。找到这个目录在你的系统中的位置，并在你的项目静态目录内创建一个指向此文件夹的符号链接。给链接一个描述性的名称，例如 `admin_media`：

```plaintext
$ ln -s /path/to/django/contrib/admin/media admin_media
```

现在，我们只需要告诉我们的管理界面模板查看此位置以获取媒体文件。

打开你的 `settings.py` 文件，找到 `ADMIN_MEDIA_PREFIX` 行，并将其更改为：

```plaintext
ADMIN_MEDIA_PREFIX = '/static/admin_media/'
```

这应该会使你的管理界面模板看起来很漂亮。

### 总结

在本章中，我们简要介绍了如何配置两个最受欢迎的开源 Web 服务器，Apache 和 NginX，通过配置虚拟主机来通过配置虚拟主机来提供你的 Django 页面和静态媒体文件。在本章构建的架构中，你的应用程序的不同部分现在已经足够解耦，以至于你可以实际地将你的应用程序分散到几个不同的服务器机器上，如果你需要扩展它的话。我们还简要介绍了如何为你的服务器创建自己的私钥和自签名证书，以便你的 Django 应用程序现在可以使用 SSL 安全地提供页面。

在下一章中，我们将探讨将 Django Web 应用程序部署到 Google App Engine 所需的内容，Google App Engine 是 Google 为托管 Python 应用程序提供的云基础设施。我们将使用本书中学习的技术构建一个非常简单的购物车应用程序。

**第 16 章**

**■■■**




## Django 在 Google App Engine 上

2008 年中旬，谷歌终于向公众开放了 Google App Engine。Google App Engine 是一个云基础设施，开发者可以在其上部署基于 Java 或 Python 的 Web 应用程序。这是一个令人兴奋的前景；谷歌终于创建了一个可以部署网站的云。与亚马逊自己的弹性云计算服务类似，它是一个将硬件从开发人员和系统管理员抽象到一系列通过互联网进行的网络服务调用的选项。App Engine 云的硬件架构由谷歌的工程师维护，因此你只需要关注部署你的 Django 项目和正确管理数据。

重要的是要指出，在很早的时候，Google App Engine 和 Django 并不是同一回事。Google App Engine 是一个用于 Web 托管的云基础设施，能够托管基于 Django 的应用程序。实际上，App Engine 能够托管使用任何框架创建的网站，只要该框架使用 Python 并支持 Web 服务器网关接口（WSGI）标准接口。App Engine 实际上有自己的框架，开发者可以使用，称为 webapp 框架。我不会在这本书中介绍 webapp，但它的语法和结构在很大程度上借鉴了 Django。

在 webapp 中，模板中的变量被双大括号包围，例如。

本章将不会对 Google App Engine 进行全面介绍。相反，我们将探讨使用部署在 Google App Engine 上的 Django Web 框架来运行基本购物车应用程序所需的内容。我们将以许多方式重复本书中已经做过的许多工作。有些人可能直接跳到本书的这一章，希望我能详细说明如何将 Django 应用程序部署到 Google App Engine 上。我将努力涉及基本概念。不幸的是，我无法涉及本书其他章节中涵盖的所有主题，也不会像以前那样深入探讨主题，或在一个简短的章节中创建一个具有可比复杂性的应用程序。对于已经阅读本书其他章节的读者，请尝试将本章视为使用 App Engine 特定数据存储技术对本书其他章节中 Django 示例的简要回顾。

**注意** 在 Django 术语中，“app”指的是你整体项目的一个子集；项目由几个 app 组成，这些 app 将项目功能分解成不同的部分。在 Google App Engine 文档和本章中，你将部署到 App Engine 的整个项目被称为“app”。如果我说“部署你的 app”，那么我指的是你的整个 Django 项目，这可能包含几个 Django“app”。

![](img/index-365_1.jpg)

### 不方便的真相

所以，从托管选项的角度来看，Google App Engine 听起来相当不错，它甚至支持 Django。这意味着我们只需将项目文件放入他们的云基础设施中，然后从那里开始运行网站吗？

并不完全是这样。虽然 App Engine 确实支持 Django，但它们之间有足够的差异，将我们在本书中创建的项目部署到 App Engine 将远非简单。首先，我们创建的 Django 模型类与我们为了使用 App Engine 的数据存储而需要创建的类不同。这些类必须从不同的 App Engine 数据类中派生，并且每个字段的声明都需要不同的数据类型。其次，在 App Engine 数据存储中选择或操作数据所需的查询也与我们一直使用的 Django ORM 语法大不相同。

由于这些不兼容性的数量和它们在我们项目中的深度，我将从头开始，在本章中创建一个新的购物车应用程序。我们将能够复制本书中的一些逻辑。当然，如果你真的想接受挑战，你只需将我们在本书中创建的 Django 项目上传到 App Engine，并逐个解决你遇到的所有错误。这将很痛苦，但可能作为学习经验有一些价值。如果你有受虐狂的性格，并想这样做，我鼓励你在尝试之前先阅读本章。

### 注册账户

与本书中使用的其他 Google 工具所需的步骤保持一致，在创建我们的应用程序之前，我们首先需要使用谷歌账户注册 App Engine。然而，与我们在本书中使用的其他 Google 好东西不同，注册 App Engine 需要额外的一步：你需要有一部能够接收短信的手机来完成注册。你可以从以下网址开始注册过程：http://appengine.google.com/，如图 16-1 所示。

***图 16-1.** 使用 Google App Engine 注册开发者账户。

![](img/index-366_1.jpg)

***图 16-2.** 通过短信验证你的 App Engine 账户。请随身携带手机。

如图 16-2 所示，使用你的手机号码进行验证的过程。一旦成功注册，你只需要做两件事：创建一个应用程序并下载 SDK。在选择应用程序名称时，请记住它将用于应用程序的 URL 中。例如，如果你决定将你的应用程序命名为 mybluedjango，那么你的应用程序将在以下位置可用：http://mybluedjango.appspot.com/。

接下来，你需要下载适用于 Python 环境的 App Engine SDK。你可以从以下网址下载适当的副本：http://code.google.com/appengine/downloads.html。你可以将实际的 google_appengine 目录放在你系统上的任何位置，但你需要在运行任何 App Engine 项目之前将其添加到系统路径中，使用 manage.py runserver 命令。

### Django App Engine 补丁

在过去的岁月里（例如，2008 年中旬），在 App Engine 上运行 Django 项目相当困难。你需要进行许多额外的配置步骤，仅为了运行一个基本网站，即使你经历了所有这些麻烦，仍然有很多东西缺失。

例如，支持管理界面，Django 身份验证系统与数据存储不兼容。几乎所有的 Django 开箱即用的酷炫功能在 App Engine 上都无法使用。

现在，真正的好消息是，有一个名为 Google App Engine Patch 的项目，这是一个现成的项目，可以轻松使用。Google App Engine Patch 项目是由 Waldemar Kornewald 发起和完成的，目的是在常规 Django 开发和 Google App Engine 环境之间架起桥梁。由于他的努力，现在支持会话、管理界面以及我们一直在本书中使用的许多默认 Django 应用程序。它还支持 Django 测试框架，这样你就可以运行所有项目测试。该项目还包括一个实用程序，可以从 Python 代码中集成 Amazon 的简单队列服务（SQS），当你需要执行密集型计算任务但不想让应用程序变得低效时，这是一个非常有用的功能。

1 http://code.google.com/p/appengine-patch/

实际上，Django App Engine Patch 还添加了许多其他有趣的功能。例如，当你从本地开发机器部署项目到云中时，你将能够...

通常情况下，您会使用 App Engine SDK 分发中提供的 Python 文件 appcfg.py。当您准备好部署项目时，您将运行以下命令：

```
$ python ./appcfg.py update [your_project_dir]/
```

Patch 项目实际上将此命令作为 manage.py 的一部分包含在内，因此当您想要部署代码时，只需从项目根目录中运行以下命令：

```
$ python manage.py update
```

作为一名 Django 开发者，这应该让您感到非常熟悉。不用担心实际上传代码。我们将在下一秒到达这一步。首先，您只需要下载 App Engine Patch 项目的副本。一旦您获得了项目，创建项目的副本，并将其命名为与您在注册后创建的 App Engine 应用程序名称相似的名称。我们将在此项目副本上工作，这样如果您想在 App Engine 上启动其他应用程序，您可以使用未修改的 Patch 项目副本作为起点。

接下来，我们需要编辑 YAML 配置文件。打开项目中的 app.yaml 文件并查看其内容。首先，应该有项目配置变量的列表。您需要将“application”值更改为与您注册后创建的应用程序名称匹配。因此，如果您将项目命名为 mybluedjango，您将输入该名称。

在这些内容下方，有一个标题为“handlers”的部分。它包含可以映射到您网站上的文件的 URL 列表，并允许您设置目录或文件的权限级别。我们需要确保 handlers 部分中存在三件事。首先，一个条目用于连接 SDK 中包含的远程 API 脚本，这将允许我们从本地 Python 命令行远程添加数据到我们的 App Engine 数据存储。其次，一个条目用于指定我们的项目中哪个目录将提供静态媒体。最后，我们需要一个通配符条目，将所有未由任何其他处理器处理的传入请求映射到 common/appenginepath 子目录中的 main.py 文件。

完成所有这些后，您的 app.yaml 文件应包含以下内容：

```
application: [your app name]
version: 1
runtime: python
```



# App Engine Configuration and Development

## Configuration Details

- `api_version`: 1
- `default_expiration`: '3650d'

## Handlers Configuration

- **url**: `/remote_api`
  - **script**: `$PYTHON_LIB/google/appengine/ext/remote_api/handler.py`
  - **secure**: optional
  - **login**: admin
- **url**: `/media`
  - **static_dir**: `*generated*media`
  - **secure**: optional
- **url**: `/.*`
  - **script**: `common/appenginepatch/main.py`
  - **secure**: optional

### Handlers Order Importance

The order of items listed in the `handlers` section is crucial. You should configure them from more specific and restrictive to more general and restrictive. The first entry, which connects to the remote _api script we will use later, is restricted. Only the application's administrator can access it. The next entry tells the project to look for static files in a directory named `*generated*media` at the URL path `/media`. The last entry is designed to handle any requests that do not match other URLs. The `main.py` file is doing a lot of work for your project.

### Django.wsgi File Similarity

It is similar to the `django.wsgi` file we created in the previous chapter, used to interact with Apache and mod_wsgi.

### App Engine Patch Features

App Engine Patch provides some useful features by default. Before you start actively developing your website, you should be aware of these features. First, there is a static media generator; if you remember Chapter 13, we discussed keeping CSS and JavaScript files small and few to minimize the required network bandwidth when your website is first viewed. App Engine Patch comes with a very useful utility. It automatically merges all JavaScript files and CSS style sheets into a single file each time you run the `manage.py update` command. It then uses YUI Compressor (a Java-based tool created by Yahoo!) to compress these files, removing all unnecessary whitespace and comments from your static media files. The output of the compression process is written to the `*generated*media` subdirectory, where your project will look for files. This entire process makes the static media you deploy to App Engine much smaller and significantly improves the overall speed of the website from the user's perspective.

### Using the Utility

If you want to use this utility (I strongly recommend it), you need to take some additional steps to ensure it works as expected. First, you need to have Java installed and available on your development machine so that the YUI Compressor tool can run. If you are using Eclipse as your IDE in this part of the book, you are likely already to have it installed on your system. Second, you need to list all CSS and JavaScript files in the `settings.py` file. Open `settings.py` and you will see a section titled `COMBINE_MEDIA`. This is where you tell the media generator utility about each code file.

### Production Deployment

For production deployment, every time you make any changes to media files, you need to change the `MEDIA_VERSION` version number. This will change the URL path of the static media files so that the cached generated media version will be replaced by the updated version. If you forget to do this, users out in the wild will still experience the old CSS and JavaScript until they expire in their browser cache; this may not be what you want!

### Manual Media Generation

Although static media compression happens automatically every time you run the `manage.py update` command, you can also use another utility to manually generate media. Just run the following command in your project to create the latest version of files in the `*generated*media`:

```
$ python manage.py generatemedia
```

### Blueprintcss Directory

App Engine Patch provides some basic CSS in the `blueprintcss` directory, which contains base styles designed for your HTML. It is intended to reduce your development time. Although I find many default values particularly useful, you can remove it from your project's `INSTALLED_APPS` if you do not plan to use it. Even if you do not intend to use it, remember it is present in your project. When you start creating templates for your website, you may see your HTML pages behave strangely with margins, padding, or other styles you did not create in your own CSS. If this happens, it is likely coming from this application, and you need to override the styles to change them.

### Local Development Data

Finally, if you are developing websites locally, there is an important issue to remember: by default, if you run your website on your development machine, the App Engine SDK writes data to flat files in the operating system's temporary directory. Files in this directory often do not last long; they are usually deleted each time you restart your machine. This means that any product data, session information, or user accounts you create on your local development machine are temporary. When you enter new data into your website, be sure to ensure that it eventually appears in the App Engine data store. In this chapter, when we start adding data, we will make sure to add data to the deployed application version so that important data is not cleared.

### Testing the Project

Let's run a test run on this new project. To deploy your project, you just need to execute the `manage.py update` command seen in the previous section. During the upload process, you should be prompted to enter your Google account email and password. This is just to make sure you are the administrator of the application and have the right to change the content; please continue to enter them. You do not need to do this every time. After the first upload, the `appcfg.py` script will save a cookie on your computer, so you do not need to authenticate every time after that. During the initial upload process, you may also be prompted to create a superuser account for your application. If you plan to use the admin interface to add data (you will), you should create a superuser account now.

Assuming everything goes well and the application is deployed successfully with no errors, you can now view your application through the `appspot.com` URL. It should look like Figure 16-3:

![Figure 16-3. Hello App Engine Path for Django!](img/index-369_1.jpg)

### Google App Engine Store

Since we are starting from scratch, I will abandon the Modern Musician website and create a new e-commerce store focused on selling coffee, tea, and other items to help office workers get through the often tedious days.

The first thing we need to do is edit the basic template file so that the look and feel of the website becomes our own. This is quite straightforward; App Engine Patch comes with a template directory, so the first thing we need to do is create a basic template file. Open the template file named `base.html` in this directory and view its content. We just need to make a few edits. We will replace the rest of the template body with our own content block (named `site_wrapper`). Then, for performance reasons, we will move the block that includes JavaScript includes to the bottom of the page, just before the closing `body` tag. Additionally, update the title tag to reflect the name of your own website. After these edits, `base.html` should look like this:

```html
<!DOCTYPE html
PUBLIC "-//W3C//DTD XHTML 1.0 Transitional//EN"
"http://www.w3.org/TR/xhtml1/DTD/xhtml1-transitional.dtd">
<html
dir="{% if LANGUAGE_BIDI %}rtl{% else %}ltr{% endif %}"
xml:lang="{% firstof LANGUAGE_CODE 'en' %}"
lang="{% firstof LANGUAGE_CODE 'en' %}">
<head>
<title>{% block title %}{% endblock %} - Bleeker Street Coffee</title>
<!-- Other style sheets omitted -->
{% block extra-head %}{% endblock %}
</head>
<body>
{% block site_wrapper %}{% endblock %}
{% block js %}
<script type="text/javascript" src="{{ MEDIA_URL }}combined-{{ LANGUAGE_CODE }}.js"></script>
{% endblock %}
</body>
</html>
```

### Creating a Template

Next, we need to create a template that will contain the website layout, which inherits from `base.html`. Create a template file named `catalog.html` and put the following template code into it:

```html
{% extends "base.html" %}
{% load store_tags %}
{% block title %}{{ page_title }}{% endblock %}
{% block site_wrapper %}
<div id="main">
<div id="middle">
<div id="banner">
<h1>
<a href="/">
Bleeker Street Coffee
</a>
</h1>
<div id="navigation">
<a href="/">Home</a> |
<a href="*cart*">Cart</a>
</div>
</div>
<div id="sidebar">
{% category_list %}
<br><br>
<a href="http://code.google.com/p/appengine-patch/">
<img src="{{ MEDIA_URL }}global/powered-by-appengine-patch.png"
alt="powered by appengine-patch" />
</a>
</div>
<div id="content">
<div id="padderIEcontent">
{% block content %}{% endblock %}
</div>
</div>
</div>
</div>
{% endblock %}
```

### Noticing Points

Firstly, this example is loading a custom template tag named `category_list`. Clearly, since we have not created this tag yet, it cannot run now. We will discuss this issue when we create the app containing the product catalog data in the next section.

Secondly, note that I included an App Engine Patch logo hyperlink as an homage to the App Engine Patch developers. If you allow it in your own project, I encourage you to do so as well.

### Creating the Application

Before we start creating the application, let's look at the root directory of the App Engine Patch project. A simple demonstration Django application is provided for you to use, named `myapp`. If you encounter any difficulties determining how to start adding model classes to the code, you can work on the examples provided in the `models.py` file within this application.

Let's create an application for our catalog data. Create a new application named `store` in your project. The first thing we need to do is create some models that will save catalog information in the data store. Open the newly generated `models.py` file in this new application and add the following code:



```python
# -*- coding: utf-8 -*-

from django.db.models import permalink, signals

from google.appengine.ext import db

from ragendja.dbutils import cleanup_relations

class Category(db.Model):
    name = db.StringProperty()
    description = db.TextProperty()
    created_at = db.DateTimeProperty(auto_now_add=True)
    updated_at = db.DateTimeProperty(auto_now=True)
    is_active = db.BooleanProperty(default=True)

    class Meta:
        verbose_name_plural = 'Categories'

    def __unicode__(self):
        return self.name

    @permalink
    def get_absolute_url(self):
        return ('store_category', (), {'category_key': self.key()})

    @property
    def products(self):
        return Product.gql('WHERE category = :1', self.key())

class Product(db.Model):
    name = db.StringProperty()
    description = db.TextProperty()
    created_at = db.DateTimeProperty(auto_now_add=True)
    updated_at = db.DateTimeProperty(auto_now=True)
    is_active = db.BooleanProperty(default=True)
    is_featured = db.BooleanProperty(default=False)
    price = db.FloatProperty()
    category = db.ReferenceProperty(Category)

    def __unicode__(self):
        return self.name

    @permalink
    def get_absolute_url(self):
        return ('store_product', (), {'product_key': self.key()})

# Django models for Google App Engine

if __name__ == '__main__':
    # Example usage
    pass
```

# Django on Google App Engine

The models in Django for Google App Engine are quite similar to those used in Django. However, there are a few differences. First, note that our model classes are subclasses of `db.Model`, which is the base class for App Engine's datastore. Additionally, the field types we declare on the models are different and are specific to App Engine. For smaller string values, you should use `db.StringProperty`, similar to `models.CharField` on Django models. Similarly, for very long text, you should use `db.TextProperty`, which is similar to `models.TextField`.

There is no corresponding field type for each Django model field type in App Engine, but the basic types are there and should meet most of your needs. One small adjustment we had to make is that the product price is now a float field on the model, rather than a decimal field in Django.

More importantly, the way we specify the relationship between the `Category` and `Product` models. Unfortunately, the App Engine patch does not yet support using the admin interface to create many-to-many relationships between Django models (I hope this will be implemented soon). For simplicity, I have created a basic one-to-many relationship between categories and products; that is, a category can have multiple products, but each product belongs to only one category.

Let's see how to use App Engine syntax to do this work. To understand how it works, we need some background knowledge about the `AppEngine db.Model` class. After each model instance is saved in App Engine's data store, a unique key is generated for each model instance. This key is an instance of `google.appengine.db.Key`. Each key contains the model instance's ID field, the application (e.g., store), and the combined name of the model class, as well as the name of your Django application (e.g., mybluedjango). Therefore, this key ensures that it is unique for all model instances, not just limited to your App Engine application, but also for other applications.

You can get the key instance for a model instance by calling the `key()` method on the instance. We do this to build the page URL. When used in the context of URLs and templates, the key instance is converted to a unicode string. You may wonder why we don't use a slug field with keyword-rich URLs directly; the reason is that you cannot apply a unique constraint to a `db.Model` field. Creating a `StringProperty` field as a slug field is a bad idea because it could cause multiple model instances to have the same key.

To create a relationship, we create a `ReferenceProperty` on the `Product` model that references the `Category` model class. On each `Product` instance, this will act as a foreign key field, referencing the key value of the related category instance. Then, on the `Category` model, we create a custom method named `products`, which retrieves all products assigned to the category. Note that the property decorator is on this function, so this method is actually not callable.

Because we want to use these models through the Django admin interface, we need to register these models with the admin site. To do this, create a file named `admin.py` in your `store` application and input the following code:

```python
from django.contrib import admin

from store.models import Product, Category

class CategoryAdmin(admin.ModelAdmin):
    list_display = ('name', 'description', 'created_at', 'updated_at')
    exclude = ('created_at', 'updated_at')

    admin.site.register(Category, CategoryAdmin)

class ProductAdmin(admin.ModelAdmin):
    list_display = ('name', 'description', 'created_at', 'updated_at')
    exclude = ('created_at', 'updated_at')

    admin.site.register(Product, ProductAdmin)
```

Before proceeding, let's create a list of categories in the left column of the website. In the `store` application, create a directory named `templatetags` and add two files: the standard `__init__.py` and a `store_tags.py` file. In the latter, add the following content:

```python
from django import template

from google.appengine.ext import db

from store.models import Category

register = template.Library()

@register.inclusion_tag("store_category_list.html")
def category_list():
    query = db.Query(Category)
    query.filter('is_active = ', True)
    query.order('name')
    categories = query.fetch(20)
    return {'categories': categories}
```

This references a template file that does not yet exist. Next to `templatetags`, there should also be a directory named `templates`. This is where we place all the template files for the `store` application. In it, create a file named `store_category_list.html` and add the following code for linking:

```html
<h3>Categories</h3>
<ul id="category_list">
    {% for category in categories %}
        <li>
            <a href="{{ category.get_absolute_url }}">
                {{ category.name }}
            </a>
        </li>
    {% endfor %}
</ul>
```

There is nothing new here. For those who have noticed that the template directory we just created is not part of the TEMPLATE_DIRS tuple in our project: that is a good observation. However, don't worry about this issue. I will discuss this further when we create the template files for each application.

Let's go back to the actual code of the `category_list()` function. `db.Query(Category)` generates an instance of `google.appengine.db.Query`, which represents all `Category` instances, from which we can query `Category` instances. Similar to Django syntax, you can also use a method named `filter()` to narrow down the result set of the query object based on certain criteria you specify. We previously used the `filter()` method to create a query object that only returns categories where `is_active` is True.

You can also use the `order()` method and pass a field name to specify how the query object will sort its results. Just like Django, you can add a hyphen (-) before the field name to reverse the order: `>>> query.order('-name')`.

Once you have a query object, you need to call a method that actually executes the query you just built. For example, calling the `get()` method on the query object will return a result: it finds the first result. Since there are more than one category, this is clearly not enough.

When you are interested in a series of results, you should use the `fetch()` method. The `fetch()` method requires you to pass an integer value representing the number of results you want to return. As of the time of writing this article, the maximum number of results that can be queried using the `fetch()` method is 1,000. You cannot simply query every model instance in the data store.

Using the `fetch()` method correctly in a project requires using the second optional parameter, which you can pass an offset parameter. Using it, you can display results on multiple pages, just like we did when building the search results page in Chapter 8. The offset for the first result is always zero. Therefore, to get the first 20 results, you can perform the following query: `>>> query.fetch(20, 0)`

By default, the offset is zero, so this is the same as calling `query.fetch(20)`. Now, if you want to get the next 20 results, you will use the following: `>>> query.fetch(20, 20)`

This will retrieve 20 instances, starting from the 21st result. To get the third page, starting from the 41st result, you will use an offset of 40:

`>>> query.fetch(20, 40)`

And so on. You can automate this process using a very simple mathematical method based on the page number of the records you want to retrieve. The offset is calculated using the following formula:

`OFFSET = RESULTS_PER_PAGE * (PAGE_NUMBER - 1)`

For the simple example in this chapter, I will limit my query to the first 20 results and hard-code the value of 20 in my `fetch()` method. However, for any project of larger scale, you should put in extra effort to implement a pagination system so that the number of results is not scattered across all your `fetch()` method calls in your website.

To complete the basic template file, we need to add some CSS to beautify the basic template we just created. In your project, there should be a directory named `media`. Open the file `look.css` in the directory and clear its content, replacing it with the following CSS:

```css
* {
    padding: 0;
    margin: 0;
}

body {
    font-family: Verdana;
    font-size: 0.9em;
}

.bn {
    border: none;
    border: 0;
}

.fl {
    float: left;
}.fr {
    float: right;
}

.cb {
    clear: both;
}

div#main {
    width: 100%;
}

div#middle {
    width: 900px;
    margin: 0 auto;
}

div#banner {
    height: 100px;
    background-color: green;
    position: relative;
}

div#banner h1 {
    padding-top: 25px;
    padding-left: 10px;
}

div#banner h1 a {
    color: White;
    text-decoration: none;
    font-size: 2em;
}

div#navigation {
    position: absolute;
    bottom: 0;
    right: 0;
    padding: 5px;
}

div#navigation a {
    color: yellow;
    font-weight: bold;
}

div#sidebar {
    float: left;
    width: 200px;
    padding-top: 10px;
    text-align: left;
}

h3 {
    background-color: Maroon;
    color: White;
    font-size: 1.0em;
    padding: 3px;
    font-weight: bold;
}

div#content {
    float: left;
    width: 700px;
}

div#padderIEcontent {
    padding: 10px;
    padding-left: 30px;
}

h1, summary {
    font-size: 1.3em;
    font-weight: bold;
}

ul#category_list {
    list-style: None;
    padding: 0;
    margin: 0;
    padding-left: 5px;
}

ul#category_list li a {
    color: Maroon;
    text-decoration: None;
    font-weight: bold;
}

ul#category_list li a:hover {
    text-decoration: underline;
}
```

Brubeck Shopping Cart Application

We are almost done with a book about using the Python programming language and Django to create websites, and so far, we have not mentioned references to old-time jazz musicians or references to John Christopher. I apologize for this. As an act of atonement, I will name the shopping cart application we will use to manage shopping cart information on App Engine after my favorite jazz musician, Dave Brubeck.

Create an application named `brubeck` in your project. You are now familiar with this step; we will start by creating some model classes in `models.py`:
``` 



# -*- coding: utf-8 -*-

from django.db.models import permalink, signals

from google.appengine.ext import db

from ragendja.dbutils import cleanup_relations

from store.models import Product

class CartItem(db.Model):
    quantity = db.IntegerProperty()
    date_added = db.DateTimeProperty(auto_now_add=True)
    cart_id = db.StringProperty()
    product = db.ReferenceProperty(Product,
                                  collection_name='products')
    
    @property
    def total(self):
        return self.quantity * self.product.price

    @property
    def name(self):
        return self.product.name

    @property
    def price(self):
        return self.product.price

    def get_absolute_url(self):
        return self.product.get_absolute_url()

这是一个相当简单的模型类；这里实际上没有新的概念。我们有一个 `ReferenceProperty` 作为对 `Product` 实例的引用。还有一个用于存储购物车 ID 的字段。

这引发了一个问题：我们将如何生成购物车 ID？在 brubeck 应用中创建一个名为 cart.py 的文件，并添加以下代码：

```python
from google.appengine.ext import db

from brubeck.models import CartItem

from store.models import Product

from decimal import Decimal

import base64

import os

CART_ID_SESSION_KEY = 'cart_id'

def get_cart_id(request):
    cart_id = request.session.get(CART_ID_SESSION_KEY, '')
    if not cart_id:
        cart_id = _generate_cart_id()
        request.session[CART_ID_SESSION_KEY] = cart_id
    return cart_id

def _generate_cart_id():
    return base64.b64encode(os.urandom(36))

def add(request, product_key):
    postdata = request.POST.copy()
    quantity = int(postdata.get('quantity', 1))
    product = Product.get(product_key)
    item = CartItem.all().filter('product = ', product).filter('cart_id = ', get_cart_id(request)).get()
    if not item:
        item = CartItem()
        item.product = product
        item.quantity = quantity
        item.cart_id = get_cart_id(request)
        item.put()
    else:
        item.quantity = item.quantity + quantity
        item.put()

class Cart(object):
    def __init__(self, request):
        cart_id = get_cart_id(request)
        query = CartItem.all().filter('cart_id = ', cart_id)
        self.items = query.fetch(20)
        self.subtotal = Decimal('0.00')
        for item in self.items:
            self.subtotal += Decimal(str(item.total))

    def get(self, request):
        return self

    def update_item(self, item_key, quantity):
        key = db.Key(item_key)
        if item:
            if quantity <= 0:
                item.delete()
            else:
                item.quantity = int(quantity)
                item.put()

    def remove_item(self, item_key):
        key = db.Key(item_key)
        item = CartItem.get(key)
        if item:
            item.delete()
```

这是非常熟悉的。为了跟踪客户购物车中的项目，我们需要一种唯一标识每个客户的方法。我们通过为购物车 ID 生成一个随机字符字符串来实现这一点，并将其写入客户浏览器的 cookie 中。我们存储这个唯一值以及客户添加到购物车中的每个项目。当我们需要获取任何给定客户购物车中的所有项目时，我们只需加载具有与 cookie 中存储的值匹配的购物车 ID 的那些项目。

请注意，当我们保存新生成的购物车项目或更新现有项目时，我们调用实例上的 `put()` 而不是 `save()`。

与我们在第 4 章中创建的 cart.py 模块相比，这两者之间唯一的重大区别是，我们创建了一个自定义的 `Cart` 类来保存小计 `Decimal` 对象和 `CartItem` 对象列表，这是一种稍微更面向对象的在模型和视图之间传递购物车数据的方法。

现在，创建一个名为 forms.py 的文件，并将其添加到其中：

```python
from django import forms

from brubeck.models import CartItem

class ProductAddToCartForm(forms.ModelForm):
    class Meta:
        model = CartItem
        fields = ('quantity',)
        quantity = forms.IntegerField(widget=forms.TextInput(attrs={'size':'2',
                                                                 'value':'1',
                                                                 'class':'quantity'}),
                                     error_messages={'invalid':'请输入有效的数量。'}),
        min_value=1
```

这是我们将用于产品页面模板的表单类。

现在，为了测试事情是否按预期工作，我们需要添加数据到我们的项目中。这可以通过使用为我们提供的 Django 管理界面简单地完成。在您的应用部署到应用引擎后，只需访问 http://your-app-name.appspot.com/admin，使用您之前创建的超级用户账户登录，然后添加一些类别以及相应的产品。

视图和模板

现在我们已经设置了后端，我们需要将注意力集中在界面。让我们从为商店应用创建所需的视图函数和 URL 条目开始。打开 store/views.py 文件，并添加以下内容：

```python
from django.shortcuts import render_to_response
from django.template import RequestContext
from google.appengine.ext import db
from django.core import urlresolvers
from django.http import HttpResponseRedirect
from store.models import Category, Product
from brubeck.forms import ProductAddToCartForm
from brubeck import cart

def index(request, template_name='store_index.html'):
    page_title = '欢迎'
    query = db.Query(Product)
    query.filter("is_featured =", True)
    query.filter("is_active =", True)
    featured_products = query.fetch(20)
    return render_to_response(template_name, locals(), context_instance=RequestContext(request))

def show_category(request, category_key, template_name="store_category.html"):
    key = db.Key(category_key)
    query = Category.gql('WHERE __key__ = :1 AND is_active = True', key)
    category = query.get()
    if not category:
        raise Http404('类别未找到！')
    products = category.products
    page_title = category.name
    return render_to_response(template_name, locals(), context_instance=RequestContext(request))

def show_product(request, product_key, template_name="store_product.html", form_class=ProductAddToCartForm):
    key = db.Key(product_key)
    query = Product.gql('WHERE __key__ = :1 AND is_active = True', key)
    product = query.get()
    if not product:
        raise Http404('产品未找到！')
    page_title = product.name
    if request.method == 'POST':
        postdata = request.POST.copy()
        form = form_class(postdata)
        if form.is_valid():
            cart.add(request, product_key)
            redirect_url = urlresolvers.reverse('show_cart')
            return HttpResponseRedirect(redirect_url)
    else:
        form = form_class()
    return render_to_response(template_name, locals(), context_instance=RequestContext(request))

Now, create a urls.py file inside store, and add the URL entries:

```python
from django.conf.urls.defaults import *
from django.core.urlresolvers import reverse
from brubeck.forms import ProductAddToCartForm
urlpatterns = patterns('store.views',
    (r'^$', 'index', {'template_name':'store_index.html'}, 'store_home'),
    (r'^category/(?P<category_key>.+)/$', 'show_category',
     {'template_name': 'store_category.html'}, 'store_category'),
    (r'^product/(?P<product_key>.+)/$', 'show_product',
     {'template_name': 'store_product.html',
      'form_class': ProductAddToCartForm},
     'store_product'),
)
```

您可能会注意到，在这里我们已将表单类的名称指定为 show_product() 视图函数的关键字参数。这样，如果任何使用此应用的人想要使用不同的表单类，他们只需更改 URL 中的表单类，视图将自动使用新的表单。

暂时切换一下思路，回到 brubeck 购物车应用。在 views.py 中，为购物车页面添加以下单个视图函数：

```python
from django.shortcuts import render_to_response
from django.template import RequestContext
from django.core import urlresolvers
from django.http import HttpResponseRedirect
from brubeck.models import CartItem
from brubeck.forms import ProductAddToCartForm
from brubeck import cart

def show_cart(request, template_name='brubeck_cart.html'):
    if request.method == 'POST':
        postdata = request.POST.copy()
        submit = postdata.get('submit','')
        item_key = postdata.get('cart_item_id')
        if postdata.get('submit','') == 'Update':
            quantity = postdata.get('quantity', 1)
            cart.update_item(item_key, quantity)
        if postdata.get('submit','') == 'Remove':
            cart.remove_item(item_key)
        shopping_cart = cart.get(request)
    else:
        shopping_cart = cart.get(request)
    return render_to_response(template_name, locals(), context_instance=RequestContext(request))

page_title = u'Shopping Cart'

return render_to_response(template_name, locals(),
context_instance=RequestContext(request))

然后，创建一个 urls.py 文件并添加一个 URL 条目：

```python
from django.conf.urls.defaults import *

urlpatterns = patterns('brubeck.views',
    (r'^$', 'show_cart', {'template_name':'brubeck_cart.html'}, 'show_cart'),
)
```

现在，我们需要为每个应用程序创建模板文件。在本书的其余部分，我们为模板创建了一个单独的目录，并将模板文件分成了以创建它们的应用程序命名的子目录。在本章中，我们将采取略微不同的方法。Django 允许你在每个单独的项目应用程序中创建一个名为 templates 的子目录。当你引用模板文件的名称时，它将检查 settings.py 中指定的 TEMPLATE_DIRS 中指定的模板目录。如果在那里找不到，它将转向在您的 INSTALLED_APPS 中找到的每个模板子目录。如果您计划分发您的应用程序，这将特别有用；这样，您可以将默认模板文件包含在您的应用程序中。

这就是我们将为这个项目所做的事情。当然，走这条路，我们必须小心避免模板之间的命名冲突。一群人决定他们应该创建一个 index.html 来作为他们给定应用程序的首页，这种情况很容易发生。在这种情况下，Django 将在需要加载具有此名称的模板文件时加载它找到的第一个模板文件。这意味着当引用 index.html 时，总是使用第一个具有 templates/index.html 的应用程序，而后续应用程序中的 index.html 将实际上被隐藏。此外，如果开发者在列表中的任何一个 TEMPLATE_DIRS 中创建了一个单独的 index.html 文件，这个文件将覆盖在应用程序级别提供的任何其他 index.html。

为了避免这种情况，我建议给您的模板文件命名时，在文件名前加上它们所在的应用程序名称。早些时候，当我们为左侧列的链接类别列表创建模板文件时，我们将其命名为 store_category_list.html。只要我们遵循在模板名称前加上应用程序名称的约定，命名问题的可能性应该会大大降低。
```



# 商店应用程序模板文件创建

商店应用程序需要三个新的模板文件：一个用于主页，一个用于分类页面，一个用于产品页面。首先，创建一个用于主页的名为 `store_index.html` 的文件，并在其中输入以下内容：

```html
{% extends "catalog.html" %}

{% block content %}
<h1>欢迎</h1>

<br />

{% for p in featured_products %}
{% if forloop.first %}
<h3>特色产品</h3>
{% endif %}
<a href="{{ p.get_absolute_url }}">
{{ p.name }}
</a>
<br />
{% endfor %}
{% endblock %}
```

接下来，创建分类页面的一个。创建一个名为 `store_category.html` 的文件并添加以下内容：

```html
{% extends "catalog.html" %}

{% block content %}
<h1>{{ category.name }}</h1>

<br />

{% for p in products %}
<a href="{{ p.get_absolute_url }}">
{{ p.name }}
</a>
<br />
{% endfor %}
{% endblock %}
```

现在，为了完成商店应用程序，添加一个名为 `store_product.html` 的模板文件，并在其中放入以下内容：

```html
{% extends "catalog.html" %}

{% block content %}
<h1>{{ product.name }}</h1>

<br />
价格：${{ product.price }}
<br />
描述：{{ product.description }}
<br><br>

<form action="." method="post">
{{ form }}
<br />
<input type="submit" value="添加到购物车" />
</form>
<br />
{% endblock %}
```

我们几乎完成了所有这些令人厌烦的重复模板代码。我们只需要为购物车页面创建一个模板文件。在 brubeck 应用程序中，创建一个 `templates` 目录，然后，在该目录中创建一个名为 `brubeck_cart.html` 的文件。将以下代码输入到其中，用于购物车页面：

```html
{% extends "catalog.html" %}

{% block content %}
<table width="100%" id="shopping_cart">
<summary>购物车</summary>
<thead>
<tr>
<th>产品</th>
<th>数量</th>
<th></th>
<th></th>
<th>价格</th>
<th>总计</th>
</tr>
</thead>
<tfoot>
<tr>
<td colspan="6" style="text-align:right;">
购物车小计：${{ shopping_cart.subtotal }}
<br><br>
<input type="submit" value="结账" />
</td>
</tr>
</tfoot>
{% if shopping_cart.items %}
{% for item in shopping_cart.items %}
<tr>
<td width="300px">
<a href="{{ item.get_absolute_url }}">
{{ item.name }}
</a>
</td>
<td>
<form action="." method="post">
<input type="text" name="quantity" value="{{ item.quantity }}" size="2" />
<input type="hidden" name="cart_item_id" value="{{ item.id }}" />
</td>
<td>
<form action="." method="post">
<input type="hidden" name="cart_item_id" value="{{ item.id }}" />
<input type="submit" name="submit" value="更新" />
</form>
</td>
<td>
<form action="." method="post">
<input type="hidden" name="cart_item_id" value="{{ item.id }}" />
<input type="submit" name="submit" value="移除" />
</form>
</td>
<td>${{ item.price }}</td>
<td>${{ item.total }}</td>
</tr>
{% endfor %}
{% else %}
<tr>
<td colspan="6">
您的购物车为空。
</td>
</tr>
{% endif %}
</table>
{% endblock %}
```

为了美化购物页面的表格，并展示如何使用 App Engine 补丁中的媒体生成工具，请找到 brubeck 应用中的 `media` 子目录，并在其中添加一个名为 `brubeck.css` 的文件。添加以下 CSS 代码：

```css
table#shopping_cart th {
background-color:Maroon;
color:White;
}

table#shopping_cart td {
height:30px;
}
```

现在，只需确保在运行 `generatemedia.py` 脚本时包含此代码。

在 `settings.py` 中，找到 `COMBINE_MEDIA` 部分，并将 `brubeck.css` 文件添加到 CSS 部分。请注意，您不需要在指定文件的路径中包含媒体目录，因为工具将自动扫描这些目录。

```python
'combined-%(LANGUAGE_DIR)s.css': (
'global/look.css',
**'brubeck/brubeck.css',**
),
```

就这样！确保这两个新应用包含在 `INSTALLED_APPS` 中，并且您为每个应用创建的 URL 模块包含在项目根目录中的 `urls.py` 中的 `urlpatterns` 中。之后，您的应用应该准备好在 App Engine 上部署。运行 `manage.py update` 工具，如果需要，输入您的密码，您的应用应该可以在 `appspot.com` URL 上通过您的应用名称访问。

# 管理数据库索引

当使用 Google 数据存储的模型时，您需要了解*索引*、它们的使用方式以及最重要的是它们是如何创建的。当您对数据存储进行查询时，需要在生产环境中运行的应用程序为每个特定的查询定义索引。

这些查询需要通过在项目根目录中名为 `index.yaml` 的文件来管理。

`index.yaml` 文件包含一个名为 `indexes` 的单个条目，列出了应用程序将对数据存储进行的查询所需的索引。App Engine 补丁附带此 YAML 文件，其中包含为您的应用程序默认定义的一些索引：

```yaml
indexes:
- kind: django_admin_log
  properties:
    - name: content_type
    - name: object_id
    - name: action_time
- kind: django_admin_log
  properties:
    - name: user
    - name: action_time
  direction: desc
```

属于索引的模型使用 `kind` 属性指定，与索引相关的字段使用 `properties` 属性列出，每个要索引的字段都有一个 `name` 属性。

好消息是，对于大多数简单的查询，当您在本地机器上运行开发服务器时，这些索引会自动为您生成。开发服务器会检查每个查询中使用的模型或字段上缺失的任何索引，并自动将它们添加到该文件中。您还可以选择手动管理这些索引。再次查看 `index.yaml` 文件；在索引定义下方，您应该看到一行：

```
# AUTOGENERATED
```

当您的查询执行时，开发服务器会自动添加任何索引，并将它们添加到该行下方，并根据您的应用程序查询或模型字段更改进行更新。您要添加或手动管理的任何索引都应该放在此行上方。您可以选择将任何自动生成的索引从下方移动到上方的手动区域。

棘手的部分是确保在将应用程序部署到生产之前，索引对于您的应用程序是最新的。虽然这会自动为您完成，但这只会发生在您的代码中的每个数据存储查询都在开发服务器上执行的情况下。您可以通过启动开发服务器并每次更改时完整地遍历您的 Web 应用程序来实现这一点，但随着项目的增大，这种方法很快就会变得过于庞大而无法自行处理。

这里的教训是，如果您想在 App Engine 上运行代码，您必须始终拥有良好的测试，并且代码覆盖率足够高。例如，假设您的应用程序中有一段代码如下：

```python
if condition1:
# 这里有一些查询。
elif condition2:
# 这里有一些其他查询。
else:
# 在这里还有一个查询。
```

对于这段代码，你需要创建三个独立的测试用例，分别处理这三种可能的情况，以便这三个查询所需的索引得到更新。正如第 14 章所述，你应该编写自动化测试用例以确保你的应用程序按预期工作。

在 App Engine 上，这个礼貌的建议对于维护大型应用程序的索引几乎成为强制性的。
```


# 在进一步开发你的项目之前，你应该阅读 App Engine 文档 2，了解更多关于索引以及它们如何与你的项目查询相关的内容。

## 注意
如果你注意到那里有`# AUTOGENERATED`，但索引仍然没有添加，你可能遇到了一个问题 3，其中如果文件的行结束符是‘\r\n’，则不会生成索引。这通常发生在你使用一个编辑器在编辑此文件时添加奇特的行结束字符时，例如在 Windows 机器上。如果你遇到这种情况，你应该能够通过删除文件或修复行结束符来生成索引。

## 错误日志、远程数据 API 和网络编程
在开发你的 Django 项目的过程中，你可能会遇到一些服务器错误。幸运的是，App Engine 控制台会记录这些错误，你可以使用这些错误来查看你的代码中到底出了什么问题。回到 [http://appengine.google.com/](http://appengine.google.com/)，使用你的 Google 账户登录。你应该会看到一个包含你的 App Engine 应用程序列表。点击你正在工作的那个，你将被带到该项目的仪表板。

[2](http://code.google.com/appengine/docs/python/datastore/queriesandindexes.html)

[3](http://code.google.com/p/googleappengine/issues/detail?id=1548)

![index-386_1.jpg](img/index-386_1.jpg)

在导航列的最右侧，你会看到仪表板下方几行的链接，标题为“日志”，点击这个链接，你将被带到总结最近服务器错误的页面。

这提供了当你的应用程序遇到错误时的宝贵跟踪信息。

***图 16-4. 包含我们应用程序服务器错误信息的日志页面.*

如果你是一个经验丰富的 Python 开发者，并且习惯了在 Python shell 中使用简单的命令来操作大量模型数据，你可能会对此感到有些失望，因为这不是你可以使用的。事实上，这就像在 `manage.py shell` 命令后使用 `--remote` 参数一样简单：

```python
python manage.py shell --remote
```

这个命令允许你查询和编辑远程数据存储中的模型实例，就像它们在本地机器上一样。

此外，如果你对进行任何网络编程感兴趣，App Engine 通过 `urlfetch` 模块提供了自己的 API。如果你对与第三方支付处理器（如我们在第 5 章中为 Authorize.Net 或 Google Checkout 创建的示例）集成感兴趣，你会使用这个 API。无论你在哪里使用 `urllib2` 或 `httplib` 模块来创建连接和获取响应，你只需将其替换为以下 `urlfetch` 语法：

```python
from google.appengine.api import urlfetch

url = 'http://www.authorize.net/path'

postdata = {'name1': 'value1', 'name2': 'value2'}

response = urlfetch.fetch(url, payload=postdata)

content = response.content

# 在这里对你的内容做些处理。
```

请注意，一旦你超过了免费提供的数量，你从应用程序内部进行网络调用的带宽将按服务条款协议计费。

## 摘要
如果你是第一次使用 Django 在 Google App Engine 上，那么你非常幸运。那些在 2008 年 App Engine 首次发布时与 Django 一起工作的人，对于能够在 App Engine 上托管我们的 Django 项目感到非常兴奋。然而，这种兴奋很快变成了失望，因为我们意识到虽然 App Engine 基础设施在理论上支持 Django，但存在足够的兼容性问题，足以破灭我们的希望。

在缺少管理界面、没有 Django 会话支持以及所有数据模型类都需要更改的情况下，似乎除非几乎完全从头开始重写我们现有的所有代码，否则这是不可能的。

Django 开发者应该感谢 Waldemar Kornewald 和 App Engine Patch 项目的其他开发者。多亏了他们，我们所有人都热爱的 Django 的大部分舒适性在 App Engine 上都是切实可行的可能性。App Engine 不断变化，我怀疑在未来几年里它将继续如此。我邀请你阅读 App Engine 和 Django App Engine Patch 项目的文档，以深入了解它们的功能。向前迈进，创建你自己的应用程序，并在过程中尽可能享受乐趣。

## **索引**
**数字和符号**

在 Django 中使用，165—167

访问程序，40

301 状态码，强制使用 HTTP 重定向，

会计和审计，用于电子商务应用程序，12—13

404 页面未找到错误，36

accounts 目录，转储 auth 数据和自定义，77

用户登录到，315

用于产品评论表单，220

accounts/views.py 模块，添加一个视图以处理 500 内部服务器错误，36。*另见* HTTP 状态码为 500 的 Order Info 页面

ActiveProductManager，测试，312—313

处理，253

添加产品表单，在 Django 管理界面中，*

（星号）字符

在 CSS 中，31

添加购物车表单，，86—88

作为 SQL 查询中的通配符，280

为添加类定义，87—88

-（破折号），用于反转列表顺序，351

代码审查中的代码，94—95

{}（双大括号），在模板中，25

在处理错误消息中，94

% empty %标签，在%循环中使用，162

处理，88

% for %标签，96

将所有内容组合在一起，89—94

% for %循环，使用新语法，161

addClass()，210

addProductReview()函数，创建，217

-（减号）符号，用于逆序排序，52

向视图文件中添加函数定义，223

向产品模型实例添加新标签，222

使用管道字符（|）分隔，进行事务，138

add-to-cart 操作

# (井号)字符，注释代码

向类中添加测试方法以检查错误，

带有，56

317—318

$()语法，用其代替 jQuery()，210

模拟成功的测试代码，315—317

_ (下划线)字符，在函数中使用

admin 类，内部，59

名称，91

admin 界面

%与%标签，使用，102

向其中添加静态页面，105—107

更改域名和显示名称

„**A**

在，105

@字符，作为装饰器，53

CSS 样式，338—339

关于页面，105

控制其的字段，58

抽象基类

移动，266

用于订单信息的用途，165—167

使用注册模型，349

„索引

索引部分，105

Apache 2.2，用作 Web 服务器，326

admin 模型，注册，58

Apache 和 mod_wsgi，第一阶段，326—331

admin.py 文件

Apache 虚拟主机

添加代码以挂钩产品评论模型

创建符号链接以启用，330

到 admin 界面，214

在 Ubuntu 服务器上创建，329—330

添加代码，149—150

使 mod_rpaf 处理转发 IP

类声明，58

地址到 Nginx 请求，333—334

创建并添加代码以查看存储

更新，333—334

搜索短语，185

Apache Web 服务器

在目录应用目录中创建，57

在 Ubuntu 服务器机器上安装，

在结账应用目录中创建，149

326—327

admin.site.register(Model, ModelAdmin),

调用以注册 admin 模型，58

加载默认页面，327

管理员，产品和类别，57—59

重新启动以使虚拟主机生效，331

高级加密标准（AES），数据

在，测试默认 Apache 页面是否正常工作

加密标准（DES）被取代

App Engine 文档，网站地址，

高级集成方法（AIM）

实施指南，网站

App Engine 补丁，用于 Django，343—345

地址，138

App Engine 补丁项目

高级打包工具（APT），安装

下载副本，344

带有 APT 的 Apache Web 服务器，326

由 Waldemar Kornewald 启动，343

Ajax

app.yaml 文件，编辑后，344—345

使用 Ajax 向网站添加功能，205—229

AppCommand，286

添加新产品评论的功能，212—

应用程序，部署，12

*应用密码学*，由 Bruce Schneier 编写，270

其工作原理，207—208

@property 装饰器，在 price()方法中使用

jQuery，208—213

定义，116

Ajax 的主要问题，206—207

apt_get install python-crypto，271

优点和缺点，205—207

as_p()方法，在您的表单变量上调用，

Ajax 请求

93—94

功能，206

assertContains()方法，使用，310

assertFormError()，318

所有项目，调用，64

assertTemplateUsed()测试方法，309

@login_required 装饰器，161

非对称加密，用于加密和解密的密钥

也与该产品一起购买…，添加到

产品页面，194

异步 JavaScript 和 XML。*见*Ajax

Amazon 的弹性云计算，部署

Django 应用程序到，325

authenticate()函数与 login()函数的比较，158

分析界面，内容概览区域，Content Overview area in，



# Django 相关

*auth*user_id，从 Django auth 模块检索，306—307

锚点标签，引用页面上的所有内容，209

认证应用，钩入 Django 的，

Apache

154—165

配置以开始路由请求，329—

authnet.py 文件，创建，137—138

授权，129

配置以与 Django 通信，328

授权和捕获，137—138

钩入 Django，328

Authorize.Net，按日期/时间列出交易，

确保它正在监听传入的请求，330

Authorize.Net 账户，费用，130

“索引”

Authorize.Net API，创建，137—138

“**C**”

Authorize.Net 测试账户

向其中添加配置值，137

缓存

注册网站地址，148

网站地址注册，130

缓存

Django 信号用于失效，291—293

命中，289

缺失，289

在缓存中命名键，289

模板标签，缓存 HTML 输出，288

使用 get_absolute_url()方法为缓存

键值，290

缓存，使用 Memcached，287

缓存应用，创建并添加定义，287

基本模板文件，编辑以使站点成为

您的个人网站，346—353

已取消状态，133

base.html 模板文件

CANON_URL_HOST 站点，启用，238

添加跟踪代码，249—250

规范化的过程，搜索引擎，237

编辑后，346—347

Capistrano，网站地址，323

完成，351—353

捕获/捕获资金，129

《入门数据库设计》，作者克莱尔·丘奇，

无卡支付（CNP）交易，130

卡验证值（CVV）

畅销书，显示，56

安全存储，270

BigTable 数据库存储引擎，网站

CARD_TYPES 函数，136

地址，324

cardLuhnChecksumIsValid() 方法，136

账单应用

购物车应用

在 models.py 中添加模型定义，

为购物车添加 CartItem 类，82—83

创建购物车子目录和 cart.html 文件，

在 forms.py 中创建，274—275

创建，273—278

在目录中创建 cart.py 文件，89—91

账单策略，为您的电子商务网站设置，

创建，81—83

设置 URL，89

billing/tests.py 文件，添加测试类，321

购物车 ID

绑定变量，防止 SQL 注入攻击

购物车模块，85

使用，266

实现生成函数的功能

blueprintcss 目录，基本的 App Engine 补丁

CSS，345

设置值，85

布尔字段

存储，83

添加到应用，55

购物车页面，创建模板文件，359—360

在应用中使用，50

购物车模板，替换标记，98—100

Brubeck 购物车应用，353

cart.py 模块

在购物车页面添加单个视图，357—358

添加函数定义，100—101

创建模型类，353

添加方法，140

生成购物车 ID，354—355

cart_box 模板标签，调用，102

B-tree，MySQL 用于查找的使用，283

cart_box.html，创建，101

*build*xml_shopping_cart() 函数，118

CartItem 模型类

buildout，网站地址，323

添加到购物车应用，82—83

业务需求，电子商务

更改字段值，12—15

创建数据库表，83

业务层（或业务逻辑层），44

摘要，127

CartTestCase 类，添加方法，320—321

大小写敏感性，在数据库引擎中，42

“索引”

目录和产品模型，指定

category.html 文件，添加代码到分类页面

关系，70

目录应用，在目录中创建目录，45

category_list() 包含标签函数，

目录数据，创建应用，348—349

修改以使用缓存优先，291

目录视图，编码，68—69

category_list.html 文件，添加内容，103—

目录.html 文件

添加警告消息，228

cc_expire_months() 方法，创建 Python

列表，136

创建，26—27

cc_expire_years() 方法，136

创建，26—28

证书颁发机构

微调以使用新的模板标签，104

功能，334—335

目录.html 模板文件，创建以容纳

最著名的，335

网站布局，347—348

证书文件

catalog/category.html 文件，添加产品

添加标题到所有来自 NginX 的请求

缩略图，178

catalog/models.py 文件，添加导入和

创建，336

信号连接到，292

证书签名请求（CSR）

catalog/product.html，更改为调用标题

创建，178

生成，335

certificates，在 Windows 服务器上，336

更改密码页面，创建，162—163

字符编码，网站地址，138

catalog/product.html 模板，添加代码

限制产品评论表单显示，

到，143—149

目录和产品管理员，57—59

Category 类，添加 cache_key 属性，

结账视图和 URL，141—143

292—293

checkout.html 文件，添加模板代码到，

类别描述字段，51

144—145

类别链接列表，73

checkout.html 模板，添加重定向到

网站，350

checkout.py 文件

类别列表标签，重新创建，103—104

在类别模型中修改 get_checkout_url() 函数，

类别模型

138—139

编码，50

创建，119

创建，50—54

checkout_tags.py，添加到 templatetags

类别模型类

目录，144

在目录中连接新的 Manager 类，181

CheckoutForm 类，获取到，136—137

为其编写测试类，314

子元素，引用第一个和最后一个，209

类别页面，项目列表，48

Churcher，Clare，《*数据库设计入门*》作者，

类别测试，309—312

“索引”

clean() 方法，88

信用卡信息，添加表单字段到

clean_field_name() 方法，在表单类内部指定

捕获，137

信用卡模型和表单，273—278

Client 实例，创建一个包含项目的实例

信用卡号码，验证，133

购物车，318

信用卡交易，129

Client 测试类，添加到 tests.py，318—319

信用卡验证，Python 函数，134

cloud_for_model() 方法，使用它检索给定模型的全部标签

交叉销售，智能地，193—204

for a given model with，225

跨站请求伪造 (CSRF) 攻击，

cmemcache 模块，网站地址，287

防止，263—265

CNP 交易。*见*卡未出现 (CNP)

跨站脚本攻击

交易

自定义模板过滤器以防止，96

代码，测试，300—301

防止，262—263

注释你的代码，91

测试，262—263

commit 关键字参数，127

CRUD 命令，41

配置，本地设置，259

加密哈希函数，用于存储

联系页面，105

密码，266—268

联系静态 flatpage，添加，106

CSRF。*见*跨站请求伪造 (CSRF)

内容迁移，244—245

攻击

contenttypes 框架，Django 的，221

CSS，添加，29—34

Context 对象，24—25

CSS 和 JavaScript

上下文处理器，67

将其移动到单独的文件中，295

创建有效的，67

减少外部组件的数量，

将其提供给项目，67—68

295—296

context_instance 参数，get_object_or_404，

CSS 文件

添加超链接导航列表到，35

context_processors.py 文件，创建，67

添加样式以定位和样式化新的 div

COOKIE_SESSION_AGE 值，设置，285

cookies

添加样式到，104

检查，87

附加到模板文件，31—32

销毁虚拟的，87

对于非常大的网站，33

在购物车应用程序中启用的重要性，86

CSS 样式定义，在样式表中添加

使其不可读，85

颜色标签链接，224

设置为最后 90 天，85

CSS 样式，管理界面，338—339

使用 CSS 样式跟踪购物车数据，81

css.css 文件

编写一个虚拟测试文件，87

添加 field.checkout 样式到，146—147

添加新的 CSS 类到，72

create_order() 方法，140

CSVs（逗号分隔值），40

create_order() 函数

货币过滤器，创建自定义，96—97

在应用程序中存储货币值，49

更新订单信息页面，170

自定义货币过滤器，创建，96—97

created_at DateTimeField，指定反向

自定义 sale_price() 方法。*见*sale_price() 方法

信用，129

自定义模板标签，添加，101

信用卡数据

客户订单，包含的项目列表，151

从表单提交数据中提取，140

客户注册，重新访问，259—261

安全存储，269—270

基于客户的订单过滤，195

信用卡表单

购买此产品的客户也

示例，276

添加到产品页面，

处理输出，277

“索引”

Cutts，Matt，网站地址，234

描述元标签，推荐的最大长度，234

“**D**”

/diagnose，添加用于调试问题的，121

__dict__ 属性，64-65

Daswani，Neil，《*安全基础*》：*每个开发者

字典攻击，260

都需要知道*》作者，278

请求的头部字典，138

数据

dir() 方法，64

从数据库中删除旧的，284—286

目录，复制密钥文件和证书文件

陈旧数据的优点，287—288

到，336

data, 转移与 Django，338



# distinct() 方法

# 数据加密标准 (DES)，被

# 调用以消除重复项，194

# 高级加密标准 (AES)，

# 使用获取不同产品购买列表

# 数据层，44

# 分布式版本控制系统，Git 作为，6

# 数据仓库原则，247

# 劳动分工，其优势，255—256

*《数据仓库工具箱》，由 Ralph Kimball 编著*

Django

和 Margy Ross，246

管理界面，4

数据库

App Engine 补丁，343—345

对性能的影响，280—286

可用性，4

在数据库中存储机密信息，266—267

配置 Apache 与其通信，328

数据库引擎，排序和大小写敏感性

在，42

创建一个站点，17—18，38

数据库索引，创建，283—284

处理异常，22—23

数据库表，可以在其中执行的基本操作

部署哲学，324—325

下载，4

数据库，从数据库中删除旧数据，284—286

在数据库字段上强制唯一性，

数据库。*另见*关系数据库

介绍，40—44

处理对站点提出的请求，23

规范化，43

将 Apache 连接到，328

为您的产品设置，39—78

安装，8—9

日期，在应用程序中使用，50

DateTime 字段，52

在 Google App Engine 上，341—364

DAVE (删除、添加、查看和编辑)，41

按订单结账，130—151

调试模式，其弊端，258

DEBUG 值，设置为避免安全

设置以避免安全漏洞，258

DEBUG 变量，设置为 True，36

测试，299—321

decimal_places，DecimalField，55

使用其转移数据，338

DecimalFields，在存储货币值中，49

URL 管理，4

装饰器，@ 字符作为，53

定义语言 (DDL)，查看，60

*《MySQL 完全指南，第三版》*，

欢迎来到，17—19

由 Michael Kofler 编著，40

它为项目创造了什么，18—19

DELETE 命令，41

它给你什么，44—45

delete() 函数，从缓存中清除一个项

Django 管理界面，56—65

添加新类别到，62

delete_old_carts.py 文件，调用以删除旧

更改 settings.py 文件，56—57

购物车，285

自定义，63

将应用程序部署到生产环境，323—339

主页，61

登录屏幕，61

django-sphinx，作为第三方搜索解决方案，

Django 应用程序，定义，39

Django 缓存 API，低级，289—291

django-tagging

Django 客户端测试类，创建新实例

将其添加到项目 INSTALLED_APPS

部分，220

Django 内容类型，221

下载和安装，220—221

Django contenttypes 框架，221

dmigrations，175

Django DB Log 中间件模块，22—23

do*auth*capture() 函数，其工作方式，138

Django 异常，记录，22—23

doctests，299

Django 源框架，与 Django 源代码交朋友，153—

Django 源代码，1

Django 模板块，26

使用 Django 网络框架创建，1

Django 模板过滤器，使用，71—72

创建自己的，2—3

Django 模板过滤器，96—97

它是如何工作的，75—77

Django 模板，24—25

if 和 for 标签，96

审查代码，73—75

级别，25—28

Django 模板系统，基础知识，23—25

Django 测试套件，使用，

ecomstore.crt 证书文件，创建，336

299—321

ElementTree 库，网站地址，114

Django TestCase 测试方法，302

加密和解密密钥，安全存储

Django 用户模型，添加字段，155

的，271

Django 用户资料，创建，165—171

加密密钥，创建子目录

Django 网络框架

使用构建网站，1—16

环境，配置以使 Apache 可以与

创建网站，17—18

Django，328

使用原因，4—7

错误日志，远程数据 API 和网络

djangodblog 应用程序，45

编程，362—363

Django 的身份验证应用程序，挂钩，

错误消息，在“添加到购物车”表单中处理，

154—165

example.com，在“站点”部分，105

“索引”

exclude 变量，58

为“订单信息”页面添加代码，167

外部组件

为密码安全添加代码，260—

优化，296—297

减少数量，295—296

为添加自定义下拉菜单，134—

“**F**”

将表单类定义添加到，274—275

将审查表单定义添加到，214

fetch() 方法，用于结果列表，351

创建并添加代码到，355

文件未找到，以及自定义 404，77

*Python 网络编程基础*，

FileField，55

由 John Georzen 编写，151

filter() 函数，164

*安全基础*，由 Neil Daswani，

基于顺序的过滤，194

Christoph Kern 和 Anita Kesevan，

过滤器，链接在一起，182—183

Firebug，Firefox 的插件，7

Firefox，作为浏览器使用，6—7

frequent_search_words() 函数，调用以

获取 Python 列表，199

Firefox 访问性扩展，Firefox 的插件，7

前端工程，293—297

功能规范，在编程之前创建

固定装置

从测试数据库创建，307

功能测试，编写，304—307

使用管理测试状态，307—308

在每个测试类中指定，308

flatpages

“**G**”

添加到管理界面，105—107

使用生成 *cart*id() 方法创建静态内容，

ID，85

flatpages 应用程序

为 Django 创建默认.html

文件，37

文件，345

为静态内容，105—107

hooking up，105

flatpages 子目录，创建 default.html

GET 和 POST，在处理表单时使用，88

get() 函数，在缓存上使用，289

footer_links.html 模板，添加缓存标签

get_absolute_url() 方法，使用以获取缓存

键值，288

外键，43

get_absolute_url() 方法

表单

在订单模型上定义，162

在保存之前检查有效性，127

调用的影响，53

保存，127—128

生成 Product 模型上的链接，244

表单类，继承自 ModelForm，127

将表单类定义添加到 forms.py 文件，274—275

get_checkout_url() 函数，修改，139—140

get_object_or_404，在 Django 中使用，69

表单字段

get_recently_viewed() 函数使用，201

将表单添加以捕获信用卡

信息，137

global_settings.py 文件，打开，67

设置大小属性，136

Google

表单变量，与每个产品

响应提交 sitemap 到，242

Google Adwords 关键字工具，用于检查

关键字，235

Google Analytics，246

forms.py 文件

注册，248

“索引”

Google App Engine

Hello App Engine Path，用于 Django，346

将项目部署到，50

help_text 属性，51

Django 在，341—364

helper 函数（方法）

在 forms.py 文件中，136

注册开发者账户，342

注册账户，342

开始注册过程，342

主页

关于主页的不便事实，342

构建，202—204

通过短信验证账户，343

示例，33

Google App Engine 补丁，网站地址，343

建议，196—202

Google App Engine SDK，下载用于

主页视图函数，从

Python 环境添加数据，343

新统计应用添加，203

Google App Engine Store

水平整合模型，调用

创建新的，346—353

明确用于部署，325

视图和模板，356—361

托管计划，为您的应用部署寻找，

Google Base，网站地址，251

Google Base 产品源，251—252

主机名，规范化，237

Google Checkout API，109—124

HTML 锚标签，提供复制和

用于测试 Google

粘贴到其他网站的沙箱账户，232

Checkout，110—111

HTTP 请求

使用注册，110—111

在 Python 中制作，114—115

提交订单到，111—112

安全的，128—129

Google Checkout 按钮，结账视图和

URLs，141—143

含义，219

Google Checkout 商户账户

使用视图函数进行故障排除，220

注册，110—111

httplib HTTP 常见状态码表，

升级沙箱账户，124

Google Checkout 页面，将用户重定向到，119

httplib 模块，在 Python 中，128

Google Checkout 沙箱账户

HTTPS 协议，为部署 Web

应用程序配置，334

网站地址，110

混合方法方法

Google Checkout XML API，网站地址，

添加到产品页面，196

方法，196

Google 数据存储，管理索引，361—

“**I**

Google Keyczar，271—273

使用后修改导入语句

使用 icontains 字段查找关键字参数，



# easy_install 实用程序
273

# 使用检索产品
180

# Google Sets
用于关键字列表，235

# id 整数字段
41

# Google Webmasters
245—246

# 图片标语
在模板中更改，178

# google_base.xml
创建模板，251

# 图片标签
浏览器处理 alt 文本，

# google_checkout.py 文件
创建，116—118

# Google 的 SEO 指南
网站地址，232

# 图片模板
更改，177—178

# 组
应用权限，257

# ImageField
55

# 图片

# “**H**”
添加新产品页面，176—177

# 处理
173—174

# 哈希盐
用于计算哈希值，268—

# 入站链接
重要性，232—233

# include 指令
使用，35—37

# Haystack 搜索包
192

# 在 catalog_tags.py 文件中添加包含标签
202

# inclusion_tag()函数调用
将模板

# join()函数
使用，34

# 名称传递到，102

# 连接
避免昂贵的，281—283

# IndexError
尝试获取类别时引发，

# jQuery
基础知识，209—211

# 继承
使用高级模板，25—28

# 下载
208—209

# __init__()方法
88

# 用于 Ajax
208—213

# __init__.py 文件
45

# jQuery 函数
链接在一起，210

# 创建
188

# jQuery JavaScript 库
208

# 用于 ecomstore 项目
18

# jQuery 对象
内部 Meta 类，排除值，137

# 使用 jQuery 引用 DOM 中的元素
209

# INSTALLED_APPS
通过$语法，210

# 包括 sitemaps 应用
243

# 安装重定向应用
244

# “**K**”
# INSTALLED_APPS Python 元组
22—23

# 安装
Kern, Christoph，*安全基础*：*每个*
MySql，9

# *每个开发者都需要知道*
278

# PyDev 扩展
9

# Kesevan, Anita，*安全基础*：*每个*
# Python，7—8
软件，7—9

# 密钥文件
生成不需要密码的

# 整数数据类型
在应用程序中使用，50

# 密钥名称
选择值，289

# InvalidSignatureError 异常
由
Keyczar Decrypt()函数引发。*见* Google Keyczar

# 密钥 czar.py 模块
用于创建密钥，272

# 库存管理和采购
用于 e—

# 密钥和证书
使用 OpenSSL 生成，

# is_active 权限
使用控制对站点的访问

# 密钥集
使用 keyczart 模块创建，272

# is_bestseller 字段
55

# is_featured 字段
55

# 关键字列表
生成，235—236

# 在，236
使用 Google Sets，235

# is_staff 权限
使用控制对站点的访问

# is_superuser 权限
使用控制对站点的访问

# keywords
在 URL 中使用，234—235

# is_valid()方法
127

# isapi-wsgi 模块
keywords 元标签，内容，234

# 用于将 IIS 与 Python WSGI
集成

# Kimball, Ralph, *数据仓库工具包，第 2 版：*
*维度应用完整指南*
328 页

# *建模（第二版）* 由，246 页

# 获取源代码的网站地址，

# Kofler, Michael, *MySQL definitive guide*，
第三版由，40 页

# ISUD 助记符，在 SQL 语法中，41 页

# Kornewald, Waldemar, App Engine Patch
项目由，343 页

# JavaScript
完成细节，226—229 页

# JavaScript 函数
用于链接视图函数

# 购物车框链接
创建自定义模板标签

# 和接口，223 页

# 包含，101—102 页

# JavaScript 库
可用性，208 页

# list_display
58 页

# JavaScript 对象表示法（JSON）
211—212 页

# list_display_links
58 页

# 使用返回网站上的所有活动产品，
# list_filter 属性，150 页

# “索引”
# list_per_page，58 页

# Mercurial，6 页

# 本地设置，配置，259 页

# Meta 类
locale 模块，格式化和显示

# 声明，52 页

# 使用它声明货币值，97 页

# 在它上定义两个方法，53 页

# localflavor 模块
用于捕获表单

# 在其他国家/地区的信息，134 页

# meta 标签
对于搜索的重要性，233 页

# locals()函数，69 页

# meta 标签和页面标题，配置，66—68 页

# 位置，位置，位置，项目路径，34 页

# 微格式化数据，示例，239 页

# log_product_view()函数
# 中间件，125 页

# 添加对它的调用，202 页

# MIDDLEWARE_CLASSES Python 元组
22—23 页

# 获取有效 IP 地址的逻辑，311 页

# 减号（-）符号，用于逆序排序，52 页

# logged_out.html，创建模板，160 页

# mod_rewrite
网站地址，37 页

# 登录和注册页面，创建，156—160 页

# mod_rewrite 模块
实现自定义

# 使用中间件类创建登录页面，238 页

# 添加代码，157 页

# mod_rpaf 模块，安装，332 页

# 创建，156 页

# mod_wsgi 文件，创建，328—329 页

# 登录视图，代码，153—154 页

# mod_wsgi 模块
用于将 Apache 钩入

# login()函数与 authenticate()函数的比较，158 页

# Django，328 页

# 日志页面，包含您的服务器错误信息

# app，363 页

# 模型字段数据类型，48—50 页

# 查找，与 Q 对象复杂的，182—183 页

# 模型层，41 页

# Luhn 算法，134 页

# 模型管理器，查询产品数据，
# 180—182 页

# “**M**”
# make*token()函数，调用，317 页

# 模型验证，注意事项，59—60 页

# manage.py 文件
# 添加常用命令，
ModelForm 选项，充分利用，127 页

# 模型，搜索，280—281 页

# manage.py 文件
模型。*另见* Django 模型

# 内容，21 页

# 玩耍结构和数据，64—65 页

# 对于 ecomstore 项目，18 页

# 同步和验证，60—63 页

# Manager 类，创建自定义，181 页

# models.py 文件，45 页

# 多对多关系，42 页

# 向 Product 模型添加代码，
# max_digits 参数，DecimalField，55 页

# MD5 哈希算法，用于计算

# 密码哈希，268 页

# 向 models.py 中添加代码，

# 媒体生成器实用程序
添加 brubeck.css 文件

# 在，360—361 页

# 创建 MEDIA_VERSION 号的重要性

# 更改已部署站点的，345 页

# Modern Musician 应用程序

# Memcache wiki，网站地址，290 页

# 代码在审查中，73—74 页

# Memcached
使用它进行缓存，287 页

# 开始之前要考虑的因素，9—12 页

# Memcached 服务器
一旦安装，连接

# 功能规范，2 页

# 它的工作原理，75—77 页

# 商户 ID 和商户密钥

# 猴子补丁，在 Python 中，155 页

# 添加到 settings.py 模块，115 页

# MooTools
JavaScript 库，208 页

# 用于 Google Checkout，115 页

# 我的账户页面，160—162 页

# 商户密钥和商户 ID
用于 Google

# 添加导入语句到，161 页

# Checkout，115 页

# “索引”

# 订单管理，149—151 页

# 最终示例，160 页

# ORDER BY 子句
在 SELECT 查询中使用，42 页

# 我的产品页面，示例，74—75 页

# 订单结账
Django，130—151 页

# 要求，124—129 页

# MySQL
# 订单详情页面，167—169 页

# 创建，156，163—165 页

# 网站地址，21 页

# 订单过滤
MySQL 数据库
基于客户的，195 页

# 为 Django 项目创建，19—22 页

# 混合方法，195—196

# 在更改密码之前的重要性

# 订单表单和结账模板，143—149

# 使用，20

# 订单信息模型，131—133

# MySQL 存储引擎，20

# 订单模型
mysql utf-8 校对，21

# 其内容，131

# mysqldump 实用程序，网站地址，339

# 在它上定义 get_absolute_url()方法，162

# 订单详情 URL 条目，157

# NameVirtualHost 指令，更新，334

# 导航标签，创建，107—108

# navigation.html 文件

# 基于订单的过滤，194

# 添加额外的链接到，159—160

# 排序变量，58

# 编辑链接列表，107

# 设置，52

# 网络连接，创建，128

# OrderItem 模型，内容，131

# 网络延迟，处理，226—227

# OrderItemInline 类，创建，150

# Nginx
# 订单
配置以转发 IP 地址，332—333

# 用于静态媒体，331

# 安装和配置，331—333

# ORM，在 Django 中，44—45

# 网站地址，331

# NginX 虚拟主机文件，添加条目以
监听 443 上的流量，337

# “**P**”

# NoArgsCommand，创建其子类，286

# 填充类，使用，31

# “不是自己发明的”（NIH）综合症，危险，

# 锁头符号，表示受保护网站，124

# 页面内容，对于搜索的重要性，233

# n-tier 架构，44



# 重要规则

- 不要修改正文内容的语义
- 不要删减有价值的信息
- 确保输出是标准Markdown格式
- 只返回处理后的内容，不要重复输出原文，也不要添加额外说明

## 页面未找到错误

在 Django 中，69

数字，存储，50

页面标题和元标签，配置，66—68

PageRank 算法，搜索引擎使用，

“**O**

搜索结果分页，183—184

偏移，计算公式的，351

pagination_links.html 文件，创建并添加

模板代码到，189

old_price 字段，参数，55

Paginator 实例，在 views.py 文件中创建新的

OLAP（在线分析处理），247

OLTP（在线事务处理），247

一对一关系，42

参数，用于 POST 请求的 URL 编码，

一对多关系，43

打开和关闭表单元素，创建，

Parlar，Jay，创建 SSL 中间件，125

passkey.py 文件，创建并添加代码到，

OpenSSL，网站地址，335

“索引”

密码短语，从密钥文件中删除，335—336

对其进行编辑，174—175

password_change_done.html，添加模板

代码到，163

password_change_form.html，添加模板

代码到，162—163

创建密码，54—56

使密码更安全，260—261

编辑密码，175—176

安全存储客户，267—269

最重要的字段，56

PCI（支付卡行业）合规性，11

从字段中删除字段，175

PCI 安全标准，阅读和遵守

Product 模型类，添加带有 cache_key

属性到，292—293

Product 模型类，将新的

Manager 类与其他 ORM 匹配器连接，281

性能，改进，279—297

Product 模型实例，添加新标签到，

period (.)字符，使用反斜杠转义，

产品订单，使用订单号查找，

权限。*另见* Django 权限

应用于组，257

产品页面

添加新的重定向到，244

添加 RDFa 格式标记到，239—240

POST 和 GET，在处理表单时使用，88

构造 POST 请求的基本知识，114

决定所需信息，47

post()函数

粗略草图，46

接受的参数，212

使用 post()函数进行 Ajax 请求，212

混合方法，195—196

*prepare*words()函数，186

prepareDocument()函数，211

添加事件和行为到响应上下文中，216

产品分页，测试，191

产品评论控件，在动作中的流程，216

prepend()函数，使用它将评论添加到

reviews div 的顶部，219

向产品评论表单添加评论，219—220

prepopulated_fields 变量，58

故障排除，219—220

表示层，44

产品评论，213—220

预览应用，创建，28

在 Ajax 中添加，219—220

主键，41

等式中的 Ajax 部分，216—219

隐私政策，为购物车应用程序创建页面，

产品搜索

创建即时页面，179—180

process() 方法，140

实现，179—192

处理状态，133

产品标签云页面，添加到网站页脚中，

产品和分类管理员，57—59

225—226

产品目录

产品标签，220—226

测试，304—313

启用，222

为其编写功能测试，304—307

产品模板，添加表单变量，92

产品目录模型测试，编写，313—315

product.html 文件，添加代码，71

产品目录标签，220—226

product_list.html 模板文件，创建和

Product 类，添加代码，203

添加代码，202

产品数据，设置，45—56

product_review.html 文件

产品数据库表

添加 CSS 代码，215

添加三个新列，175

创建并添加代码，215

“索引”

product_thumbnail.html，创建，178

“**Q**”

products() 函数，调用以获取搜索

结果，186

Q 对象，使用其进行复杂查询，182—183

profile.py 文件，创建并添加函数

查询，拆分以提高性能，定义到，168

*《编程集体智慧》*，作者 Toby

查询字符串，它包含的内容，263

Segaran，204

Query(Category)，google.appengine.db.Query

促销电子邮件框，122

由其生成，350

属性装饰器，在 Python 中，115—116

查询

原型，JavaScript 库，208

对其应用过滤器，181

公钥密码学，非对称

模型管理器用于产品数据，180—182

公钥密码学使用，334

电子商务应用程序的采购和库存管理，13

随机数生成器，由

操作系统提供，198

put() 方法，调用以保存生成的购物车

items，355

RDFa 格式化标记，添加到产品

PyDev 扩展，安装，9

页面，239—240

Python

ready() 函数，在文档

在 Python 中构建 XML 文档，112—114

body 上调用，210

Python 中的鸭子类型，155

订单后收据页面，148

在 receipt.html 文件中添加模板代码，145—

Python 抽象表示法一库

创建符号链接，272

recommended_from_search() 函数，200

recommended_from_views() 函数，使用，

网站地址，271

Python 和 Django 测试方法，301—303

安装 redirects 应用程序，244

Python 密码学工具包

Django 中的 redirects 框架，244

用于在 Python 内部处理密码学，244

处理退款，124

注册表单

网站地址，271

使其更安全，260—261

Python 装饰器，关于其的注意事项，53

使用隐藏输入字段进行签名，264—265

Python 函数

更新视图函数以提高

作为 Django 视图的作用，23—24

安全，261

注册页面

返回目录作为字符串，34

创建，156

Python httplib 模块，使用提交敏感

设置视图，157

数据，128—129

registration/order_details.html 文件，创建，

Python 图像库 (PIL)，安装，174

Python 列表推导式，使用构建结果

与，136

关系数据库。*另见*数据库

Python 编程语言

使其成为 Python 编程语言的原因，42—44

用 Python 编写的 Django 网络框架，4

--remote 参数，用于查询和编辑

安装，7—8

Python 属性装饰器，115—116

render_to_response() 函数

使用 Django 的 render_to_string() 函数，301

使用 Python unittest.TestCase 测试方法，301

使用 Python-memcached 模块，网站地址，

使用，69

render_to_string() 函数，使用 Django 的，

reorder quantity，13

“索引”

request，请求的标题字典，138

script.aculo.us，JavaScript 库，208

scripts.js 文件，添加自定义 JavaScript 代码到，

resolve() 方法，检索模板 _name 关键字参数

值的

实现搜索，使用，184—185

使用，309—310

搜索应用程序，向 tests.py 文件中添加代码，319

资源描述框架在属性中。

搜索框

*另见*语义网-microformats &

添加到搜索模块，191—192

响应对象，用于测试变量的上下文属性

解决与的问题，211—211

搜索引擎优化，11

重启命令，执行启动和

搜索引擎优化 (SEO), 66, 231—254

停止使用，327

搜索引擎结果页面 (SERPs), 制作

results() 视图函数，添加代码到，191

适合添加到，231

results.html 文件，创建，190—191

搜索引擎

retrieve() 方法，获取当前

规范化过程，237

使用带有认证用户配置文件的，168

做出最佳猜测，237

退货政策页面，105

为搜索引擎创建网站地图，242—243

反向排序，排序在，52

搜索模块，185—187

为 models.py 添加代码的审查模型，213

搜索模板标签，187—189

搜索视图和模板，189—192

审查模型和表单，213—214

search.py 文件，创建，185—187

robots.txt 文件

添加到您的网站，241—242

创建并添加文本，241

search_fields，58

罗斯，玛吉，*数据仓库工具包，第 2 版：维度*

*建模的完整指南*，246

search_tags.py 文件，创建并添加代码

迁移到 Django，175

运行，61

搜索，处理，198—200

运行 App Engine 项目，179—180

SearchTerm 模型，在 search/models.py 内编辑

第 508 条，网络无障碍指南，10

“**S**

安全

对于应用程序的重要性，10

sale_price() 方法

MySQL 数据库，20

使用自定义，72

安全测试，319—321

使用，313—314

塞加恩，托比，*编程集体*

沙盒账户

创建，110—111

SELECT 命令，41

升级到 Google Checkout 商户

语义网-microformats & RDFa，238—240

使用 Google Checkout 按钮，120

save() 方法，在视图中调用，202

可扩展性，对于性能的重要性，279

SEO 指南，Google 网站地址，271

缩放，为了提高性能，279—297

施奈尔，布鲁斯，*应用密码学*

*协议、算法和 C 源代码，第 2 版*，270

“索引”



# SESSION_AGE_DAYS，调用以删除旧的

# 使用 Google Checkout 按钮，120

## 购物车表，添加 CSS 样式定义，97—98

## 会话

## 启用和使用，85—86

## 简介，80—86

## 购物车 XML 示例，112—113

## 从数据库中删除过期的，284

## SessionStore 类，请求会话对象作为

## 使用 Memcached 加载产品，291

## set() 函数，用于在缓存中设置新项，289

## set() 方法，检索当前用户的配置文件

## 注册页面，创建模板文件，158—159

## 使用，168

## simplejson 模块

## settings 文件，在存储每行产品数量，199

## 网站地址，271

## settings.py 文件

## 网站结账和订单，109—151

## 添加配置值，137

## 网站导航包含，35—37

## 添加 Merchant ID 和 Merchant Key 到，

## sitemap.py 文件，创建并添加代码到，

## /sitemap.xml，在浏览器中测试以验证其

## 正常工作，243

## 添加新的购物车应用程序，83

## 网站地图

## 添加新类到

## 为搜索引擎，242—243

## 使视图可见，243

## 添加配置文件到，242

## 更改 Django 管理界面，56—57

## 提交，245

## 定义一个常量变量，189

## 大小属性，为表单字段设置，136

## 为 ecomstore 项目，19

## 跳转链接，添加到代码，31

## settings_local.py 文件，创建配置变量，259

## setup() 方法

## 网站地址，326

## 由 Django 测试运行器调用，305

## slideToggle() 函数，用于将隐藏

## 实例化 Client 类，306

## 元素显示出来，216

## SHA-1（安全哈希算法），用于安全

## 存储密码，267—268

## SlugField 字段类型，48

## 已发货状态，133

## 用于记录查找，49

## 运输选项，添加到 XML 购物车，118

## 软件

## Shopify，在线销售应用的程序，2—

## 安装，7—9

## 在书中使用，5—6

## 购物车

## sort_words() 函数，传递 Python 列表到，

## 创建，79—108

## 命名，79

## 源代码

## 需求，79—80

## 部署到您的部署机器上，328

## 购物车模型，82—83

## 与 Django 的购物车交朋友，153—154

## 需求，82

## 规格，在创建功能之前

## 购物车页面

## 编程，1—2

## 向 CSS 文件添加样式定义，97

## Sphinx 全文搜索引擎，网站地址，

## 创建，95—101

## 打开购物车模板并替换代码

## 蜘蛛，搜索引擎使用，232

## 在，98—100

## split() 方法

## “索引”

## 在字符串上调用，138

## strftime('%B') Python 函数，在 Python 中进行复杂查找的好处，182—183

## 使用，136

## SQL，简介，40—42

## 字符串字段，在您的应用程序中定义，49

## SQL 注入攻击，防止，265—266

## strip_non_numbers() 方法，136

## SQL 语法，基础，40—42

## STRIP_WORDS 常量，186

## SSL（安全套接字层），为

## 结构化查询语言（SQL）。*见* SQL；

## 部署 Web 应用，334—338

## SQL 语法

## SSL 中间件

## 已提交状态，133

## 由 Stephen Zabel 和 Jay Parlar 创建，

## Subversion，6

## Subversion 仓库，代码可用于

## 从，6

## 超级用户账户，为 Django 项目创建，

## 钩入项目，126

## 使用 SSL 保护网站，124

## 供应链管理，用于电子商务

## 网站地址，126

## 应用程序，13

## startapp 搜索应用程序

## 对称加密，270

## 向其中添加模型定义，184

## syncdb 脚本，运行，61

## 创建，184

## HTTP 的无状态性，81

## “**T**”

## 静态内容，在 Windows 上提供服务，33

## 静态媒体生成器，在 App Engine 补丁中，

## 标签云，创建，224—226

## 标签模型，功能，221

## stats 应用程序

## tag.html 模板文件

## 创建模型以记录产品页面查看次数，

## 向其中添加模板代码，225

## 添加 URL 定义，225

## 在 stats.py 文件中创建 stats.py 文件，197

## 创建，229

## 创建以存储跟踪信息的代码，

## tag_link.html 文件，创建并添加代码到，

## 在，197

## TaggedItem 模型，功能，221

## 在添加导入和函数定义，

## 标记模块，注册您想要标记的模型，221

## 向添加导入和函数定义，

## Tamper Data，Firefox 的插件，7

## 200—201

## 任务，每天运行，14

## 在 stats.py 文件中创建，197

## 模板，搜索视图和，189—192

## 状态字段，状态的意义，133

## 模板 & 视图

## store 应用程序

## 基础，23—25

## 创建 store_product.html 模板文件

## 更改，214—216

## 在，359

## 模板缓存，288—289

## 为分类页面创建模板文件，359

## 创建模板文件，69—72，358

## 创建主页模板文件，358

## 模板过滤器，在 Django 中，96—97\. *另见*

## 在添加 URL 条目，357

## 创建模板包含标签，187

## store() 函数，添加代码以跟踪 _id，

## 模板继承，25—28

## 模板标签，添加自定义，101—108

## store/views.py 文件，创建视图函数和

## URL 条目，356—357

## template_name 关键字参数，检索

## store_category_list.html，创建并添加

## 链接代码，350

## 模板。*另见* Django 模板

## 高级继承，25—28

## 与 Django 源一起提供，155

## “索引”

## 模板目录

## 创建一个新的，198

## 在创建 billing 子目录并添加

## 为生成随机字符字符串，276

## 在创建 catalog.html，26—27

## 商标和版权问题，235

## 在创建 checkout 子目录，144

## 故障排除，产品评论表单，219—220

## True/False 字段，51

## 使用管理产品，56

## 模板文件夹，在创建标签目录，35

## try 关键字，检测异常，114

## 模板，URL 和视图，65—73

## Twitter，字典攻击，260

## 模板/标签目录

## 创建 footer.html 文件并添加代码

## 在，107

## 在创建 form_table_row.html，143—144

## Ubuntu Linux Server 8.10 操作系统，

## templatetags 目录

## 部署示例，完成于，325

## 创建，187

## Ubuntu Server，注意事项，327

## 创建并添加模块到，144

## Ubuntu Server 服务器，安装 Apache 网络服务器

## 测试类，解剖，303

## 服务器在，326—327

## 测试代码，用于模拟成功添加到—

## 下划线 (_) 字符，在函数中使用

## 购物车操作，315—317

## 名称，91

## 测试数据库，创建，301

## __unicode__() 方法，检查，314

## 测试方法，编写以确保产品视图正确

## UPDATE 命令，41

## 工作正确，310—311

## update() 方法，添加查询到结果

## 测试订单，示例列表，150

## 带有字典，186

## 测试页面，运行，346

## URL 定义，添加到目录应用的 urls.py

## 测试状态，使用 fixtures 管理，307—308

## 文件，219

## test_add_product() 方法，查看，317

## urlcanon.py 文件，添加重定向中间件到，

## 测试

## 将自动化添加到您的应用程序中，300

## urlfetch 语法，使用，363

## 结账表单，318—319

## forms 和购物车，315—318

## urlpatterns，添加代码，190

## 实现监听器的实现，330

## urlpatterns 元组，更新，65—66

## Web 应用程序的安全性，319—321

## 测试，在项目中为单个应用程序运行，305

## 带有结账页面的，140

## tests.py 文件，45

## URLs

## 将 Client 测试类添加到，318—319

## 关于它的几句话，37

## 为类别测试添加代码，308

## 在 URL 中使用最佳分隔符，234

## 由 Django 创建，303

## URL 中的关键字，234

## 从 URL 中删除占位符代码，304

## 将内容从一个移动到另一个，244

## TextField 字段类型，48

## 提交到 Google 的网站，240—241

## 完成 Google Checkout 后的“感谢”页面，

## urls.py 文件

## 添加代码以导航到主页，

## 第三范式（3NF），43

## 28—29

## 第三方搜索解决方案，192

## 添加代码到，65

## 三层架构，44

## 添加行到 URL 模式列表中，155

## 超时值，为缓存中的项设置，290

## 添加逻辑以包含静态媒体路径，32

## 标题和元标签，233—234

## 添加机器人代码到，242

## 标题标签，充分利用，233

## 添加 URL 定义到，224

## tracking_id

## 添加 URL 定义到，156—156

## 在 store() 函数中添加代码，198

## 创建并添加 URL 条目到，358

## 在新的搜索应用中创建，190

## “索引”

## 创建新的，141

## 在营销应用中创建 URL 条目，添加导入语句和视图

## 创建 URL 条目，添加导入列表和两个视图

## 编辑以导航到管理界面，57

## 添加函数，141—143

## 为 ecomstore 项目，19

## 将产品评论视图函数添加到，217

## 使用 URL 生成和路由链接，53

## 添加标签云函数到，224

## urlset

## 添加用于标签的视图函数到，223

## 在内部创建其他 URL 元素，242

## 在内部添加视图函数，252

## Google 设置的最大值，243

## 更改 show_cart() 视图函数，100

## 用户账户，创建，153—171

## 创建单个视图函数，28

## User 模型，用于创建用户账户，153—

## 创建单个视图函数，275—276

## 创建视图函数，163

## 用户会话信息，跟踪，84

## 在网站根目录下使 robots.txt 文件可用，241

## 更新以处理 POST 请求，91—92

## 用户，应用权限，257

## views.py 模块，在 else 块中添加代码，

## utils 应用，创建并添加到 settings.py 文件，

## 虚拟主机，在 sites—内部创建文件

## uviews.py 文件，在产品视图中添加代码，

## 可用，332

## virtualenv，网站地址，323

## void，129

## “**V**”

## val() 函数，在元素上调用，211

## “**W**”

## 验证，模型的，59—60

## 警告消息，添加到网站顶部，228—229

## value() 方法

## Web 可访问性

## 使用它的缺点，280

## 对于应用程序的重要性，10—11

## 使用它获取一个或几个字段，280

## 监管指南，10

## Verisign

## Web 应用程序项目，使用 appconf.py 部署，

## 用于证书验证，335

## 网站地址，335

## Web 应用程序

## 版本控制，关于的说明，6

## 水平扩展，324

## 视图，简单的用于测试主页，28

## 垂直扩展，324

## 视图函数

## 安全测试，318—321

## 创建以处理搜索请求，180

## 为什么我们要测试它们，299—300

## 创建以处理新提交的标签，

## Web 开发，开始，1

## Web 安全性，概述，255—278

## 视图函数和 URL 条目，为 App Engine 创建

## Web 服务器，使用 Apache 2.2 作为，326

## Web 服务器网关接口 (WSGI) 标准

## 接口，由 Google App

## views

## Engine 支持，341

## 编码目录，68—69

## 创建传递 RequestContext 对象的，

## 将网站投入生产，240—245

## 保护免受外部攻击，258—266

## 从内部保护，255—257

## 在 views.py 文件中添加代码以使用视图函数，189—190

## 验证您拥有它，245

## 添加代码以使用 Memcached 加载

## 产品，290

## 高级集成方法 (AIM)

## 在 views.py 文件中添加数据，203

## 实施指南，138

## Amazon 的弹性云计算，325

## “索引”

## Apache 2.2，326

## mysqldump 工具，339

## App Engine 文档，362

## Nginx，331

## Authorize.Net 测试账户，148

## OpenSSL，335

## buildout，323

## Prototype，208

## Capistrano，323

## Python 密码学工具包，271

## cmemcache 模块，287

## Python 函数用于信用卡验证，

## Django 在线文档，63

## django-sphinx，192

## Python 图像库 (PIL)，174

## dmigrations，175

## Python-memcached 模块，287

## Dojo，208

## Resource Description Framework 在

## 属性中的 duck 类型，238

## ElementTree 库，114

## robots.txt 文件，241

## 关于静态文件的建议，32

## script.aculo.us，208

## 关于开发者性能规则的建议，209

## 关于 Django 软件下载的建议，4

## 关于下载 django-tagging 的建议，220

## Sphinx 全文搜索引擎，192

## 关于下载 Google App Engine 补丁的建议，

## SSL 中间件，126

## strftime('%B') Python 函数，136

## 关于下载 Google App Engine SDK 的建议，

## 用于注册 Authorize.Net 测试账户的建议，

## 用于下载 jQuery 的建议，208

## Verisign，335

## 用于获取 isapi-wsgi

## virtualenv，323

## 模块的源代码，328

## WebFaction，326

## 用于记录 Django 异常的包的建议，22

## YUI，208

## 用于 XML 规范信息的建议，113

## webapp 框架，在 Google App Engine 中，341

## WebFaction，网站地址，326

## WHERE 子句，41

## widget 参数，87

## Google Adwords 关键字工具，235

## 通配符字符 (*)，在 SQL 查询中使用，280

## Google Base，251

## Windows 系统，返回目录

## 作为字符串的功能，34

## Google Checkout 沙盒账户，110

## Google Checkout XML API，111

## “**XYZ**”

## Google Sets，235

## Google Webmasters，245

## XML 文档

## Google 的 BigTable 数据库存储引擎，

## 良好形成的规则，113

## 在 Python 中构建，112—114

## Google 的 SEO 指南，232

## XML 网站地图，示例，242

## Haystack 搜索包，192

## Luhn 算法，134

## Memcache wiki，290

## YAML 配置文件，编辑，344

## Memcached，287

## YUI，JavaScript 库，208

## mod_rewrite，37

## MooTools，208

## Zabel，Stephen，创建的 SSL 中间件，125

## MySQL，21

## 233 Spring Street，纽约，纽约 10013

## 优惠有效至 4/10。
