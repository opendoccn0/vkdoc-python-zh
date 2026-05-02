# 1. 引言与安装

你即将踏上一段探索 MySQL Connector/Python 世界的旅程。欢迎登船！这是十步指南中的第一章，将带你从安装到故障排除，全面了解一切。在此过程中，你将熟悉连接器及其 API 的特性和工作原理。

本章将通过介绍版本、版本类型和 API 来引入 MySQL Connector/Python。本章中间部分将讨论如何下载和安装连接器，最后部分将介绍 MySQL Server、如何为本书中的示例设置服务器，并对示例本身进行说明。

## 引言

MySQL Connector/Python 是连接 Python 程序与 MySQL Server 数据库的粘合剂。它可用于通过数据定义语言（DDL）语句操作数据库对象，也可通过数据操作语言（DML）语句更改或查询数据。

你也可以将 MySQL Connector/Python 称为数据库驱动程序。它是官方为 Python 提供的 MySQL 连接器，由 Oracle 公司的 MySQL 开发团队开发和维护。它有效支持三种不同的 API，尽管通常只有两种被直接使用。

本节将介绍 MySQL Connector/Python 的版本、版本类型以及这三种 API。

### 版本

在 2012 年之前，没有由 Oracle 维护的 Python 连接器。存在其他第三方连接器，例如 MySQL-python（MySQLdb）接口；然而，它已逐渐老化，仅官方支持到 MySQL 5.5 和 Python 2.7。

MySQL 决定开发自己的连接器：MySQL Connector/Python。它被设计为与 MySQL-python 接口兼容，并与最新的 MySQL Server 和 Python 版本保持同步。最初的通用版本（GA）是 1.0.7，于 2012 年 9 月发布。版本 2.1 带来了重大更新；它引入了 C 扩展，从而实现了更好的性能。截至 2018 年 4 月，最新的 GA 版本是 8.0.11，该版本还引入了 X DevAPI。这是本书主要关注的版本。

### 注意

如果你查看 MySQL Connector/Python 的变更历史，可能会感到有些困惑。8.0 之前的版本系列是 2.1，并附带几个 2.2 版本的预发布版。8.0 版本的列表同样令人费解：最新的预发布版是 8.0.6，而第一个 GA 版本是 8.0.11。为什么会有跳跃？大多数 MySQL 产品的版本号进行了对齐，这导致版本号出现了一些不规律，但现在意味着 MySQL Server 8.0.11 和 MySQL Connector/Python 8.0.11 是同时发布的。

建议使用最新系列中最新补丁版本的 GA 质量版本。只有最新的 GA 系列才能获得所有改进和错误修复。这意味着，在撰写本文时，建议使用最新的 MySQL Connector/Python 8.0 版本。虽然 MySQL Connector/Python 8.0 版本与 MySQL Server 及其他 MySQL 产品的发布是耦合的，^(¹) 但它们向后兼容较旧的 MySQL Server 版本。因此，即使你仍在使用例如 MySQL Server 5.7，也应该使用 MySQL Connector/Python 8.0。

### 提示

使用最新发布系列中 GA 质量的最新版本，以确保你不仅能访问所有最新功能，还能获得最新的可用错误修复。最新的 MySQL Connector/Python 版本可以与较旧的 MySQL Server 版本一起使用。另一方面，较旧版本的 MySQL Connector/Python 可能不兼容最新的 MySQL Server 版本。例如，MySQL Server 8.0 默认使用 `caching_sha2_password` 认证插件，而该插件直到最近才在 MySQL Connector/Python 中得到支持。

与任何正在积极开发的产品一样，新功能会定期添加，错误也会被修复。你可以通过发布说明来跟踪这些变更，发布说明可从 [`https://dev.mysql.com/doc/relnotes/connector-python/en/`](https://dev.mysql.com/doc/relnotes/connector-python/en/) 获取。

除了 MySQL Connector/Python 的各种版本外，（与其他 MySQL 产品一样）还有两种不同的版本类型可供选择。让我们来看看它们。

### 社区版与企业版

MySQL 产品有两种不同的版本类型：社区版和企业版。企业版是 Oracle 提供的商业产品。两种版本类型之间的差异因产品而异。例如，对于 MySQL Server，企业版提供了几个额外的插件。对于 MySQL Connector/Python，差异则更为微妙。

所有产品的一个共同区别是许可证。社区版根据 GNU 通用公共许可证第 2.0 版发布，而企业版则使用专有许可证。此外，企业版包括通过 MySQL 技术支持服务提供的技术支持。目前，这些是 MySQL Connector/Python 本身两个版本类型之间的唯一区别。

本书将适用于这两种版本类型，除了在本章稍后简要讨论下载位置和安装方法时，将不再提及版本类型。所有示例均使用社区版编写和测试。

相比之下，在 API 方面，使用哪种 API 会产生很大的不同。



### API 接口

MySQL Connector/Python 实际上提供了三种不同的 API 接口。如何使用这些 API 是第 2 章至第 9 章的主要内容。在正式开始之前，有必要简要了解一下它们之间的差异。

表 1-1 展示了这三种 API、它们所在的 MySQL Connector/Python 模块、首个包含该 API 支持的 GA 版本，以及讨论这些 API 的章节。

表 1-1

MySQL Connector/Python API 接口

| API | 模块 | 首个版本 | 章节 |
| --- | --- | --- | --- |
| Connector/Python API | `mysql.connector` | 1.0.7 | 2, 3, 4, 5, 9, 10 |
| C 扩展 API | `_mysql_connector` | 2.1.3 | 4 |
| X DevAPI | `mysqlx` | 8.0.11 | 6, 7, 8, 9, 10 |

此外，Connector/Python API 和 X DevAPI 都同时存在纯 Python 实现和底层使用 C 扩展的实现。这两种实现旨在可以互换使用。本书在遇到相关情况时会提及这两种实现之间的一些差异。

如您所见，本书主要关注 Connector/Python API 和 X DevAPI。Connector/Python API 和 C 扩展 API 专门使用 SQL 语句来执行查询。而 X DevAPI 则支持使用 NoSQL 方法来处理 JSON 文档和 SQL 表，同时也支持 SQL 语句。X DevAPI 是一种通用 API，也可用于其他编程语言，包括 JavaScript (Node.js)、PHP、Java、DotNet 和 C++。

那么，您应该选择哪种 API 呢？根据目前的描述，选择 X DevAPI 似乎是不假思索的事情。然而，实际情况要更复杂一些。

如果您专门使用 SQL 语句来执行查询，那么 C 扩展和 C 扩展 API 更为成熟。例如，它们对参数绑定和预处理语句等特性提供了更好的支持。如果您需要连接池，它们也是值得选择的 API。如果您有现有的 Python 程序，它们很可能也在使用 Connector/Python API（无论是否启用了 C 扩展实现）。

另一方面，X DevAPI 是一种全新的 API，从头开始设计以满足现代需求。该 API 也适用于其他编程语言，使得在应用程序需要多种语言时，更容易在不同语言之间切换。该 API 的 NoSQL 部分使得对 SQL 表的简单查询和处理 JSON 文档变得更加简单。新的命令行客户端 MySQL Shell 也支持通过 Python 或 JavaScript 使用 X DevAPI。因此，对于新项目来说，X DevAPI 有很多优势。

由于 X DevAPI 本质上仍处于 1.0 版本（MySQL 8.0 是 X DevAPI 的首个 GA 版本），新功能很可能会在相对较短的时间内陆续推出。如果您缺少某个功能，请关注发行说明以查看该功能是否已可用，或者在 [`https://bugs.mysql.com/`](https://bugs.mysql.com/) 上注册您的兴趣。

是否使用 C 扩展在很大程度上是一个性能与“便利性”之间的权衡问题。C 扩展实现提供了更好的性能，尤其是在处理大型结果集和预处理语句时。然而，纯 Python 实现可在更多平台上使用，在自行构建 MySQL Connector/Python 时更容易处理，并且更容易修改（顾名思义，纯 Python 实现完全用 Python 编写）。

至此，MySQL Connector/Python 的介绍部分结束。现在可以开始安装过程了。第一步是下载 MySQL Connector/Python。

## 下载

下载 MySQL Connector/Python 很简单；不过，仍有一些注意事项。这些注意事项以及执行下载的步骤是本小节的主题。

首先要问的问题是，您需要连接器的社区版还是企业版。这决定了下载和安装选项。社区版可从多个位置获取，并且提供源代码和二进制分发两种形式。企业版仅作为 Oracle 的二进制分发提供。

### 提示

安装 MySQL Connector/Python 社区版的推荐方法是使用 Python 打包管理局 (PyPa)/Python 包索引 (PyPi) 提供的包。这可以通过 `pip` 工具完成，并且无需预先下载任何文件。使用 PyPi 的一个缺点是，从版本发布到其在 PyPi 上可用之间可能存在短暂延迟。

表 1-2 概述了 MySQL Connector/Python 可用的交付方式，以及这些方式是否适用于社区版和企业版。

表 1-2

MySQL Connector/Python 下载选项

| 分发方式 | 社区版 | 企业版 |
| --- | --- | --- |
| Python 包 (`pip`) | 可用；参见安装说明 |   |
| Windows 安装程序 | 可用 | 可用 |
| MSI 安装程序 | 可用 | 可用 |
| APT 仓库 | 可用 |   |
| SUSE 仓库 | 可用 |   |
| Yum 仓库 | 可用 |   |
| RPM 下载 | 可用 | 可用 |
| DEB 包 | 可用 | 可用 |
| Solaris 包 | 可用 | 可用 |
| macOS | 可用 | 可用 |
| 平台无关的 tar 或 zip 文件 | 可用 | 可用 |

如您所见，MySQL Connector/Python 适用于多种平台，并提供不同的分发形式。社区版可直接使用 `pip` 命令行工具获取；也可通过适用于 Red Hat Enterprise Linux、Oracle Linux 和 Fedora Linux 的 MySQL Yum 仓库、适用于 Debian 和 Ubuntu 的 MySQL APT 仓库，以及适用于 SLES 的 MySQL SUSE 仓库获取。`pip` 和包仓库选项仅适用于社区版。



### 提示

针对 Microsoft Windows 平台，MySQL Connector/Python 提供了 MySQL 安装程序和 MSI 安装程序两种选择。若需使用其中一种安装程序，建议选择 **MySQL 安装程序**，因为它还支持大多数其他 MySQL 产品。

表 1-3 列出了各种源码和安装程序的下载地址。在此上下文中，MySQL 仓库也被视为安装程序，尽管它们更像是与安装程序配合使用的定义文件。

表 1-3

下载来源

| 来源/安装程序 | URL |
| --- | --- |
| **社区版：**适用于 Microsoft Windows 的 MySQL 安装程序 | [`https://dev.mysql.com/downloads/installer/`](https://dev.mysql.com/downloads/installer/) |
| APT 仓库 | [`https://dev.mysql.com/downloads/repo/apt/`](https://dev.mysql.com/downloads/repo/apt/) |
| SUSE 仓库 | [`https://dev.mysql.com/downloads/repo/suse/`](https://dev.mysql.com/downloads/repo/suse/) |
| Yum 仓库 | [`https://dev.mysql.com/downloads/repo/yum/`](https://dev.mysql.com/downloads/repo/yum/) |
| MySQL 下载页面 | [`https://dev.mysql.com/downloads/connector/python/`](https://dev.mysql.com/downloads/connector/python/) |
| GitHub | [`https://github.com/mysql/mysql-connector-python`](https://github.com/mysql/mysql-connector-python) |
| **企业版：**My Oracle Support | [`https://support.oracle.com/`](https://support.oracle.com/) |
| Oracle Software Delivery Cloud | [`https://edelivery.oracle.com/`](https://edelivery.oracle.com/) |

社区版相关的下载内容可从 [`https://dev.mysql.com/downloads`](https://dev.mysql.com/downloads) 下的页面获取。如需源代码，可从 MySQL 下载站点和 MySQL 的 GitHub 仓库获取。^(²)

企业版可从 My Oracle Support (MOS) 的 *补丁与更新* 选项卡或 Oracle Software Delivery Cloud（需创建账户并登录）获取。建议 MySQL 客户使用 My Oracle Support，因为它包含更多版本且更新频率高于 Oracle Software Delivery Cloud。另一方面，Oracle Software Delivery Cloud 提供 MySQL 产品企业版的 30 天试用版。适用于 Microsoft Windows 的 MySQL 安装程序也提供企业版；可从 My Oracle Support 或 Oracle Software Delivery Cloud 下载。

下载过程相当直接。图 1-1 展示了下载适用于 Microsoft Windows 的 MySQL 安装程序的界面。

![../images/463459_1_En_1_Chapter/463459_1_En_1_Fig1_HTML.jpg](img/463459_1_En_1_Fig1_HTML.jpg)

图 1-1

下载适用于 Microsoft Windows 的 MySQL 安装程序

点击 *下载* 后，如果您未登录，将跳转到图 1-2 所示的页面。在此页面，您可以选择登录现有 Oracle Web 账户、注册新 Oracle Web 账户，或点击 *不，谢谢，直接开始下载* 跳过账户直接下载。请选择最适合您的选项。Oracle Web 账户也用于 My Oracle Support 和 Oracle Software Delivery Cloud，因此如果您是 Oracle 客户，可以使用现有账户。

![../images/463459_1_En_1_Chapter/463459_1_En_1_Fig2_HTML.jpg](img/463459_1_En_1_Fig2_HTML.jpg)

图 1-2

准备下载

从社区下载页面下载其他 MySQL 产品（包括 MySQL Connector/Python）遵循相同模式。主要区别在于您需要选择操作系统，并可选择指定所使用的操作系统版本。默认选中的操作系统将是您当前浏览所用的系统。图 1-3 展示了下载 MySQL Connector/Python 时如何选择操作系统。

![../images/463459_1_En_1_Chapter/463459_1_En_1_Fig3_HTML.jpg](img/463459_1_En_1_Fig3_HTML.jpg)

图 1-3

为 MySQL Connector/Python 选择平台

选择平台后，您可以选择要下载的具体文件。区别可能在于 MySQL Connector/Python 所适用的 Python 版本，以及是纯 Python 实现还是 C 扩展实现。

关于 C 扩展和下载的一点说明：根据平台不同，C 扩展实现可能与其他下载内容捆绑并自动安装，也可能需要单独下载文件。在 Microsoft Windows 上，如果该 Python 版本支持 C 扩展，则始终会包含它。通常，最新支持的几个 Python 版本会包含 C 扩展；对于较旧的 Python 版本，则不包含。对于 RPM 和 DEB 包，每个 MySQL Connector/Python 版本和受支持的 Python 版本都有两个包：一个包含纯 Python 实现，另一个包含 C 扩展实现。

可下载 MySQL 安装程序企业版和 MySQL Connector/Python 的网站设计不同，但理念相同。本书将不再进一步讨论 My Oracle Support 和 Oracle Software Delivery Cloud 的下载方式。接下来，让我们看看安装过程本身。

## 安装

MySQL Connector/Python 支持多种安装连接器的方式。可用的方法取决于操作系统。如果您习惯安装软件，这些步骤应该不会带来太多意外。

如果您的安装方法包含是否安装 C 扩展的选项（例如 RPM 或 DEB 包），建议包含 C 扩展包。即使您不打算直接使用 `_mysql_connector` 模块，使用其他 API 的 C 扩展实现也能提供更好的性能。

所需的安装类型与下载安装文件的选择密切相关。安装 MySQL Connector/Python 最独特的方式是使用 MySQL 安装程序。本节将介绍使用 `pip` 命令、使用 MySQL 安装程序以及使用 MySQL Yum 仓库进行安装的方法。



### pip – 所有平台

如果你使用的是社区版，安装 MySQL Connector/Python 的推荐方法是使用 `pip` 命令从 Python 打包管理局 (PyPa) 安装该包。这可以确保任何潜在的依赖关系都能自动解决，并且在你需要 MySQL Connector/Python 的所有平台上都可以使用相同的安装方法。

如果你从 [`https://www.python.org/`](https://www.python.org/) 下载了 Python，那么对于 Python 2.7.9 及更高版本，`pip` 命令是正常 Python 安装的一部分。一些明显的例外是某些 Linux 发行版，例如 RedHat Enterprise Linux、Oracle Linux 和 CentOS Linux，它们仍然使用相对较旧版本的 Python。通用安装说明可以在 [`https://pip.pypa.io/en/stable/installing/`](https://pip.pypa.io/en/stable/installing/) 和 [`https://packaging.python.org/guides/installing-using-linux-tools/`](https://packaging.python.org/guides/installing-using-linux-tools/) 找到。侧边栏“在 RedHat 系列 Linux 上安装 pip”包含如何在 RedHat Enterprise Linux、Oracle Linux 和 CentOS 上安装 `pip` 的示例。

当 `pip` 可用时，使用 `install` 命令即可轻松安装最新的 MySQL Connector/Python 版本。安装的确切输出会有所不同，例如，取决于 protobuf 等依赖项是否已经安装。一个示例输出如下：

```
PS: Python> pip install mysql-connector-python
Collecting mysql-connector-python
Downloading https://files.pythonhosted.org/.../mysql_connector_python-8.0.11-cp36-cp36m-win_amd64.whl
(3.0MB)
100% |███████████████| 3.0MB 3.5MB/s
Collecting protobuf>=3.0.0 (from mysql-connector-python)
Using cached https://files.pythonhosted.org/.../protobuf-3.5.2.post1-cp36-cp36m-win_amd64.whl
Requirement already satisfied: six>=1.9 in c:\users\jesper\appdata\local\programs\python\python36\lib\site-packages (from protobuf>=3.0.0->mysql-connector-python)
(1.11.0)
Requirement already satisfied: setuptools in c:\users\jesper\appdata\local\programs\python\python36\lib\site-packages (from protobuf>=3.0.0->mysql-connector-python)
(28.8.0)
Installing collected packages: protobuf, mysql-connector-python
Successfully installed mysql-connector-python-8.0.11 protobuf-3.5.2.post1
```

该示例来自 Microsoft Windows，在 PowerShell 中执行 `pip` 命令。该命令假设 `pip` 命令位于可执行文件的搜索路径中（在 Windows 上安装 Python 时可以启用此功能，在 Linux 上通常也是如此）。如果 `pip` 命令不在搜索路径中，则必须使用完整路径。在其他平台上执行安装时，命令相同，输出也非常相似。

如果你想卸载该包，命令非常相似；只需使用 `uninstall` 命令即可。

因此

```
PS: Python> pip uninstall mysql-connector-python
Uninstalling mysql-connector-python-8.0.11:
```

```
Would remove:
c:\users\jesper\appdata\local\programs\python\python36\lib\site-packages\_mysql_connector.cp36-win_amd64.pyd
c:\users\jesper\appdata\local\programs\python\python36\lib\site-packages\_mysqlxpb.cp36-win_amd64.pyd
c:\users\jesper\appdata\local\programs\python\python36\lib\site-packages\libeay32.dll
c:\users\jesper\appdata\local\programs\python\python36\lib\site-packages\libmysql.dll
c:\users\jesper\appdata\local\programs\python\python36\lib\site-packages\mysql\*
c:\users\jesper\appdata\local\programs\python\python36\lib\site-packages\mysql_connector_python-8.0.11.dist-info\*
c:\users\jesper\appdata\local\programs\python\python36\lib\site-packages\mysqlx\*
c:\users\jesper\appdata\local\programs\python\python36\lib\site-packages\ssleay32.dll
Proceed (y/n)? y
Successfully uninstalled mysql-connector-python-8.0.11
```

### 在 RedHat 系列 Linux 上安装 pip

在 Oracle Linux、RedHat Enterprise Linux 和 CentOS 上安装 `pip` 命令的最佳方法是使用 EPEL Yum 仓库。以下步骤假设你分别使用的是这些 Linux 发行版的版本 7。较旧的版本需要稍有不同的说明。步骤如下：

1.  从 [`https://dl.fedoraproject.org/pub/epel/epel-release-latest-7.noarch.rpm`](https://dl.fedoraproject.org/pub/epel/epel-release-latest-7.noarch.rpm) 下载 EPEL 仓库定义文件。

2.  安装下载的 EPEL RPM 包。

3.  安装 python-pip 和 python-wheel 包。

4.  可选地，让 `pip` 使用 `pip install –upgrade pip` 命令自行升级。

python-wheel 包为 Python 包使用的 wheel 构建包格式提供支持。另请参阅 [`https://pypi.org/project/wheel/`](https://pypi.org/project/wheel/) 。

在 Linux shell 中执行的组合步骤如下：

```
shell$ wget https://dl.fedoraproject.org/pub/epel/epel-release-latest-7.noarch.rpm
...
2018-03-10 20:26:28 (55.3 KB/s) - 'epel-release-latest-7.noarch.rpm' saved [15080/15080]
shell$ sudo yum localinstall epel-release-latest-7.noarch.rpm
...
Downloading packages:
Running transaction check
Running transaction test
Transaction test succeeded
Running transaction
Installing : epel-release-7-11.noarch                      1/1
Verifying  : epel-release-7-11.noarch                      1/1
Installed:
epel-release.noarch 0:7-11
Complete!
shell$ sudo yum install python-pip python-wheel
...
Running transaction check
Running transaction test
Transaction test succeeded
Running transaction
Installing : python-wheel-0.24.0-2.el7.noarch              1/2
Installing : python2-pip-8.1.2-5.el7.noarch                2/2
Verifying  : python2-pip-8.1.2-5.el7.noarch                1/2
Verifying  : python-wheel-0.24.0-2.el7.noarch              2/2
Installed:
python-wheel.noarch 0:0.24.0-2.el7
python2-pip.noarch 0:8.1.2-5.el7
Complete!
shell$ sudo pip install --upgrade pip
Collecting pip
Downloading pip-9.0.1-py2.py3-none-any.whl (1.3MB)
100% |████████████████| 1.3MB 296kB/s
Installing collected packages: pip
Found existing installation: pip 8.1.2
Uninstalling pip-8.1.2:
Successfully uninstalled pip-8.1.2
Successfully installed pip-9.0.1
```

此时，`pip` 命令已安装为 `/usr/bin/pip`。在大多数情况下，可以执行 `/usr/bin` 中的命令而无需指定完整路径。



### Microsoft Windows – MySQL 安装程序

对于因某种原因不希望使用 `pip` 命令的 Microsoft Windows 安装场景，推荐的安装方法是使用 MySQL 安装程序。其优势之一在于，它可以同时安装 MySQL Connector/Python 的社区版和企业版。具体安装哪个版本取决于 MySQL 安装程序的版本。

以下说明假定您的计算机上已安装了 MySQL 安装程序。如果尚未安装，请参阅“适用于 Microsoft Windows 的 MySQL 安装程序”侧边栏中的说明。第一步是启动 MySQL 安装程序。首次使用安装程序时，系统会要求您接受许可条款。随后，您将进入一个屏幕，您可以在其中选择要安装的 MySQL 产品。在讨论图 1-4 之后，我们将从该点继续说明。

如果您已经使用 MySQL 安装程序安装过产品，您将看到图 1-4 所示的屏幕；该屏幕概述了已安装的 MySQL 产品以及可用的操作。

![../images/463459_1_En_1_Chapter/463459_1_En_1_Fig4_HTML.jpg](img/463459_1_En_1_Fig4_HTML.jpg)

图 1-4

显示已安装 MySQL 产品的 MySQL 安装程序屏幕

如果您在不久前安装了 MySQL 安装程序，并且最近没有更新过目录，建议首先点击右下角的 *目录* 操作，以确保您可以从所有最新版本中进行选择。这将带您进入一个可以执行目录更新的屏幕。该更新不会更改任何已安装的产品；它仅更新 MySQL 安装程序用于通知升级以及您在安装新产品时进行选择的列表。

目录更新完成后，您可以使用已安装产品列表右侧的 *添加* 操作来添加新产品。这将带您进入图 1-5 所示的屏幕，该屏幕也是首次启动 MySQL 安装程序时直接进入的屏幕。

![../images/463459_1_En_1_Chapter/463459_1_En_1_Fig5_HTML.jpg](img/463459_1_En_1_Fig5_HTML.jpg)

图 1-5

选择要安装的内容

顶部的筛选器可用于缩小或扩大应包含的产品和版本范围。默认情况下，所有软件的 32 位和 64 位架构均包含最新的 GA 版本。如果您想试用开发里程碑版本或候选发布版本，则需要通过编辑筛选器来包含预发布版本。图 1-6 展示了一个筛选示例，用于在 MySQL 连接器类别下搜索 Connector/Python 的 GA 版本，并要求其为 64 位。

![../images/463459_1_En_1_Chapter/463459_1_En_1_Fig6_HTML.jpg](img/463459_1_En_1_Fig6_HTML.jpg)

图 1-6

筛选产品列表

通过展开 *MySQL 连接器* 组，可以在 *可用产品* 下找到 MySQL Connector/Python。每个受支持的 Python 版本都会列出一个产品。MySQL 安装程序将检查是否安装了正确的 Python 版本。找到正确的版本后，点击指向右侧的箭头，将其添加到要安装的产品和功能列表中，然后点击 *下一步*。

下一个屏幕显示要安装的产品的概述。确认一切正确无误后，点击 *执行* 开始安装。执行过程可能需要一些时间，因为它包括下载连接器。安装完成后，点击 *下一步*。这将允许您将日志复制到剪贴板并完成安装。

### 适用于 Microsoft Windows 的 MySQL 安装程序

适用于 Microsoft Windows 的 MySQL 安装程序是管理各种 MySQL 产品（MySQL NDB Cluster 除外）的入口点。它允许您通过一个界面安装、升级和删除产品及功能。它还提供对配置 MySQL Server 的有限支持。

MySQL 安装程序有两种版本：一种包含某个版本的 MySQL Server，另一种不包含（“Web”下载）。如果您确定要安装 MySQL Server，使用捆绑了 MySQL Server 的下载版本会很方便，因为它可以节省安装时间。无论选择哪种方式，如果您没有准备好本地安装文件，MySQL 安装程序都会在安装过程中下载该产品。

要安装 MySQL 安装程序，请遵循以下步骤：

1.  下载 MySQL 安装程序。如果您使用的是 MySQL 产品的社区版，请从 [`https://dev.mysql.com/downloads/installer/`](https://dev.mysql.com/downloads/installer/) 下载。如果您使用的是企业版，请从 My Oracle Support（[`https://support.oracle.com/`](https://support.oracle.com/)）或 Oracle Software Delivery Cloud（[`https://edelivery.oracle.com/`](https://edelivery.oracle.com/)）下载。企业版的两个位置都需要使用现有的 Oracle 帐户或创建一个新帐户。如果您是现有客户，建议使用 My Oracle Support。

2.  下载的文件是一个 MSI 安装程序，但对于企业版，它会包含在一个 zip 文件中，您可以解压缩该文件，然后执行 MSI 安装程序并按照说明操作。

3.  如果您尚未下载 MySQL 安装程序的最新版本，系统将提供升级机会。建议执行此升级。

4.  安装完成后，MySQL 安装程序会自动启动。

安装程序之后也可以启动，例如通过“开始”菜单启动。



### Linux – MySQL Yum 仓库

在 Linux 发行版上安装社区版 MySQL 产品的最简单方法是使用 MySQL 仓库。对于 RedHat Enterprise Linux、Oracle Linux、CentOS 和 Fedora，这意味着使用 MySQL Yum 仓库。这样，`yum` 命令就能找到这些软件包，并且 Yum 能够自动解决依赖关系。除了使用 `pip` 命令安装 MySQL Connector/Python 之外，如果你希望安装过程得到管理，这是安装 MySQL 软件的推荐方式。

安装过程得到管理意味着安装程序（`pip` 或 `yum`）会为你处理依赖关系，并且可以通过安装程序请求升级。无论是安装还是升级，软件都会自动从仓库下载。

MySQL Yum 仓库是通过 RPM 包安装的，该 RPM 包可以从 [`https://dev.mysql.com/downloads/repo/yum/`](https://dev.mysql.com/downloads/repo/yum/) 下载。请选择与你 Linux 发行版对应的 RPM 包。例如，可以使用 `yum localinstall` 命令安装该 RPM 包：

```
shell$ sudo yum localinstall \
mysql57-community-release-el7-11.noarch.rpm
...
Running transaction
Installing : mysql57-community-release-el7-11.noarch      1/1
Verifying  : mysql57-community-release-el7-11.noarch      1/1
Installed:
mysql57-community-release.noarch 0:el7-11
Complete!
```

MySQL RPM 包使用 GnuPG 签名。为了让 `rpm` 命令（由 `yum` 调用）检查签名并且不因缺少密钥而报错，你需要安装 MySQL 使用的公钥。有几种方法可以做到这一点，如 [`https://dev.mysql.com/doc/refman/en/checking-gpg-signature.html`](https://dev.mysql.com/doc/refman/en/checking-gpg-signature.html) 所述。一种方法是从此页面获取公钥并将其保存到文件中。你需要以 `-----BEGIN PGP PUBLIC KEY BLOCK-----` 开头并以 `-----END PGP PUBLIC KEY BLOCK-----` 结尾的部分（包含所有内容）。将密钥保存到一个文件中，例如命名为 `mysql_pubkey.asc`。然后将该密钥导入 RPM 的密钥环：

```
shell$ sudo rpm --import mysql_pubkey.asc
```

一旦仓库和公钥安装完毕，就可以按照清单 1-1 所示安装 MySQL Connector/Python。

```
shell$ sudo yum install mysql-connector-python \
mysql-connector-python-cext
...
Downloading packages:
(1/2): mysql-connector-python-8.0.11-1.el7.x86_64.rpm | 418 kB 00:00
(2/2): mysql-connector-python-cext-8.0.11-1.el7.x86_6 | 4.8 MB 00:01

Total                                   3.3 MB/s | 5.2 MB 00:01
Running transaction check
Running transaction test
Transaction test succeeded
Running transaction
Installing : mysql-connector-python-8.0.11-1.el7.x86_64   1/2
Installing : mysql-connector-python-cext-8.0.11-1.el7.x86_64   2/2
Verifying  : mysql-connector-python-8.0.11-1.el7.x86_64        1/2
Verifying  : mysql-connector-python-cext-8.0.11-1.el7.x86_64   2/2
Installed:
mysql-connector-python.x86_64 0:8.0.11-1.el7
mysql-connector-python-cext.x86_64 0:8.0.11-1.el7
Complete!
清单 1-1
在 Linux 上使用 Yum 安装 MySQL Connector/Python
```

这段代码同时安装了 MySQL Connector/Python 的纯 Python 实现和 C 扩展（名称中包含 *cext*）实现。在继续之前，让我们验证一下 MySQL Connector/Python 的安装。

### 验证安装

验证 MySQL Connector/Python 安装是否成功的一个简单方法是创建一个小的测试程序，打印 `mysql.connector` 模块的一些属性。如果程序执行无误，则说明安装成功。

清单 1-2 展示了一个获取 MySQL Connector/Python 版本以及其他一些属性的示例。

```
import mysql.connector
print(
"MySQL Connector/Python version: {0}"
.format(mysql.connector.__version__)
)
print("Version as tuple:")
print(mysql.connector.__version_info__)
print("")
print("API level: {0}"
.format(mysql.connector.apilevel))
print("Parameter style: {0}"
.format(mysql.connector.paramstyle))
print("Thread safe: {0}"
.format(mysql.connector.threadsafety))
清单 1-2
验证 MySQL Connector/Python 安装是否正常
```

版本以两种不同的方式打印：字符串形式和元组形式。如果你的应用程序需要兼容两个不同版本的 MySQL Connector/Python，并且需要根据版本执行不同的代码路径，那么元组形式会很有用。

API 级别、参数样式和线程安全属性通常不会改变。它们与 `mysql.connector` 模块所实现的 Python 数据库 API 规范（[`https://www.python.org/dev/peps/pep-0249/`](https://www.python.org/dev/peps/pep-0249/)）相关。这三个属性是该模块必需的全局属性。

使用 MySQL Connector/Python 8.0.11 时的输出如下：

```
PS: Chapter 1> python listing_1_1.py
MySQL Connector/Python version: 8.0.11
Version as tuple:
(8, 0, 11, '', 1)
API Level: 2.0
Parameter style: pyformat
Thread safe: 1
```

## MySQL 服务器

MySQL Connector/Python 本身的价值有限。除非你有一个 MySQL 服务器实例可以连接，否则你只能做一些像上一节示例中检查版本之类的事情。因此，如果你还没有访问 MySQL 服务器安装的权限，你还需要安装它。本节将简要概述安装和配置 MySQL 服务器的过程。

### 安装

如果你使用 MySQL 安装程序或 MySQL Yum 仓库，MySQL 服务器的安装过程与 MySQL Connector/Python 描述的步骤类似。在这两种情况下，安装程序都会为你设置 MySQL。此外，还可以选择在 Microsoft Windows 上使用 zip 归档文件，或在 Linux、macOS、Oracle Solaris 和 FreeBSD 上使用 tar 归档文件进行安装。

### 注意

此讨论假设是全新安装。如果你已经安装了 MySQL，也可以选择升级。但是，如果你当前的 MySQL 安装并非来自 MySQL 仓库，最好先移除现有安装以避免冲突，然后进行全新安装。

由于使用安装程序时，MySQL 服务器的安装步骤与 MySQL Connector/Python 非常相似，因此本讨论将重点介绍使用 zip 或 tar 归档文件进行安装。关于检索为管理员账户（`root@localhost`）设置的密码的讨论，在 Linux 上使用安装程序时也同样适用。由于 MySQL 安装程序是一个交互式安装程序，它会询问你密码应该是什么，并为你设置好。



### 提示

本书中关于 MySQL 服务器安装的讨论仅涵盖部分基础知识。完整的安装说明，请参阅 [`https://dev.mysql.com/doc/refman/en/installing.html`](https://dev.mysql.com/doc/refman/en/installing.html) 和 [`https://dev.mysql.com/doc/refman/en/data-directory-initialization-mysqld.html`](https://dev.mysql.com/doc/refman/en/data-directory-initialization-mysqld.html)。

如果你需要在同一台计算机上安装多个不同版本，使用 zip 或 tar 归档文件会特别有用，因为你可以将安装目录放在任意位置。如果选择此方法，你需要手动初始化数据目录。在 Microsoft Windows 上执行此操作的示例如下：

```
PS: Python> D:\MySQL\mysql-8.0.11-winx64\bin\mysqld
--basedir=D:\MySQL\mysql-8.0.11-winx64
--datadir=D:\MySQL\Data_8.0.11
--log_error=D:\MySQL\Data_8.0.11\error.log
--initialize
```

该命令被分成多行以提高可读性。执行时请确保将所有部分合并为一行。该命令可能需要一些时间才能完成，尤其是在非内存型（即机械）磁盘驱动器上安装时。

在 Linux 和其他类 Unix 系统中，该命令非常相似，只是添加了 `--user` 选项：

```
shell$ /MySQL/base/8.0.11/bin/mysqld \
--basedir=/MySQL/base/8.0.11/ \
--datadir=/MySQL/Data_8.0.11 \
--log_error=/MySQL/Data_8.0.11/error.log \
--user=mysql \
--initialize
```

这两个命令使用了多个参数。它们是：

*   `--basedir`：此选项指定 MySQL 服务器二进制文件、库文件等的安装位置。该目录包含 bin、lib、share 等子目录，以及 MySQL 服务器所需的文件。

*   `--datadir`：此选项指定数据存储位置。这是由命令初始化的目录。该目录必须不存在或为空。如果该目录不存在，则 `--log_error` 选项不能指向数据目录内的文件。

*   `--log_error`：此选项指定日志消息的写入位置。

*   `--user`：在 Linux 和 Unix 上，此选项用于指定 MySQL 将以哪个用户身份运行。仅当以 root 用户身份初始化数据目录时才需要此选项（但通常允许使用）。在这种情况下，MySQL 将确保新创建的文件归 `--user` 参数指定的用户所有。传统上使用的用户是 `mysql` 用户，但对于个人测试实例，你也可以使用自己的普通登录用户。

*   `--initialize`：此选项告诉 MySQL 初始化数据目录。

初始化过程包括设置 `root@localhost` 账户的密码。该密码是随机生成的，可以在错误日志中找到；这也适用于通过 RPM 等方式安装 MySQL 的情况。但是，MySQL 安装程序会在安装过程中询问密码并进行设置。如果你使用的是 macOS，密码也会显示在通知中。包含临时密码的错误日志示例如下：

```
2018-03-11T05:01:08.871014Z 0 [System] [MY-010116] D:\MySQL\mysql-8.0.4-rc-winx64\bin\mysqld.exe (mysqld 8.0.4-rc) starting as process 3964 ...
2018-03-11T05:01:20.240818Z 0 [Warning] [MY-010068] CA certificate ca.pem is self signed.
2018-03-11T05:01:20.259178Z 5 [Note] [MY-010454] A temporary password is generated for root@localhost: fj3dJih6Ao*T
```

首次连接时需要此密码。连接后，你必须更改密码才能执行常规查询，因为安装期间生成的随机密码被标记为已过期。你可以使用 `ALTER USER` 语句更改密码，如清单 1-3 所示。

```
PS: Python> D:\MySQL\mysql-8.0.11-winx64\bin\mysql --user=root --password
Enter password: ************
Welcome to the MySQL monitor.  Commands end with ; org.
Your MySQL connection id is 7
Server version: 8.0.11 MySQL Community Server - GPL
Copyright (c) 2000, 2018, Oracle and/or its affiliates. All rights reserved. Oracle is a registered trademark ofOracle Corporation and/or its affiliates. Other names may be trademarks of their respective owners. Type 'help;' or '\h' for help. Type '\c' to clear the current input statement.
mysql> ALTER USER 'root'@'localhost' IDENTIFIED BY '&lknjJ2lAc1)#';
Query OK, 0 rows affected (0.15 sec)
清单 1-3
更改 root@localhost 账户的密码
```

请确保选择一个他人难以猜测的密码。你也可以使用该命令更改用户的其他设置，例如 SSL 要求、身份验证插件等。

### 提示

MySQL 8.0 中的默认身份验证插件是 `caching_sha2_password` 插件。它基于 sha256 加盐哈希，提供了良好的安全性。同时，缓存机制使其性能良好。但是，由于它是一个新的身份验证插件，较旧的连接器和客户端，包括 MySQL Connector/Python 2.1.7 及更早版本、MySQL Server 5.7 的 MySQL 命令行客户端，以及第三方连接器（例如 PHP 和 Perl 的连接器），在撰写本文时尚不支持 `caching_sha2_password` 插件。如果你需要使用这些连接器或客户端之一进行连接，可以改用较旧的（安全性较低，因为它基于 sha1 且未加盐）`mysql_native_password` 插件。有关 `CREATE USER` 和 `ALTER USER` 语句语法的更多信息，请参阅 [`https://dev.mysql.com/doc/refman/en/create-user.html`](https://dev.mysql.com/doc/refman/en/create-user.html) 和 [`https://dev.mysql.com/doc/refman/en/alter-user.html`](https://dev.mysql.com/doc/refman/en/alter-user.html)。

除非你使用了 MySQL 安装程序，否则该实例将使用默认配置。最后需要考虑的是如何更改配置。

### 配置

在某些情况下，有必要更改新安装的 MySQL 服务器实例的配置。通常，默认值是一个很好的起点。显然，对于生产服务器，需要进行一些更改，但通常少改比多改更好。就本书中的示例而言，默认配置运行良好。

也就是说，在手动初始化数据目录的示例中，你已经看到了一些非默认设置。此外，如果你正在开发一个将部署到生产环境的应用程序，建议使用尽可能接近生产环境的配置，以避免因差异而出现问题。当然，这并不意味着你用于开发的桌面应该能够为 InnoDB 缓冲池分配半 TB 的内存，仅仅因为生产服务器使用了那么多内存，但你可以使用类似但按比例缩小的配置。



### 提示

你可以在参考手册中阅读更多关于配置 MySQL 的内容，包括完整的选项列表，请访问 [`https://dev.mysql.com/doc/refman/en/server-system-variables.html`](https://dev.mysql.com/doc/refman/en/server-system-variables.html) 和 [`https://dev.mysql.com/doc/refman/en/option-files.html`](https://dev.mysql.com/doc/refman/en/option-files.html)。

通常，最好使用 MySQL 配置文件来设置任何必需的选项。这可以避免在启动 MySQL 时遗漏某些选项。然后，你可以使用 `--defaults-file` 选项并指定配置文件的路径来启动 MySQL 守护进程（Linux/Unix 上为 `mysqld`，Microsoft Windows 上为 `mysqld.exe`）。按照惯例，MySQL 配置文件在 Microsoft Windows 上命名为 `my.ini`，在其他平台上命名为 `my.cnf`。

如果你使用的是 Microsoft Windows，并且选择将 MySQL 安装为服务，你将通过控制面板应用程序（或让 Microsoft Windows 自动执行）来启动和停止 MySQL 服务。在这种情况下，配置文件会更有用，因为你可以在服务定义中指定使用它，这样以后想要更改 MySQL 配置时，就无需修改服务。

配置文件遵循 INI 文件格式。以下是一个示例，包含了本节前面部分在 Microsoft Windows 上初始化时的选项以及 TCP 端口号：

```
[mysqld]
basedir   = D:\MySQL\mysql-8.0.11-winx64
datadir   = D:\MySQL\Data_8.0.11
log_error = D:\MySQL\Data_8.0.11\error.log
port      = 3306
```

至此，关于安装和配置 MySQL 服务器的讨论就结束了。一个相关的主题是如何创建应用程序将用于连接 MySQL 的数据库用户。

## 创建应用程序用户

当应用程序连接到 MySQL 时，必须指定用于连接的用户名。此外，MySQL 会考虑连接来源的主机名，因此用户的账户名格式为 `username@hostname`。用户的权限决定了该用户在数据库中允许执行的操作。

MySQL 服务器有一个可用于登录的标准用户，即 `root@localhost` 用户。该用户拥有所有权限；也就是说，它是一个管理员账户。出于多种原因，应用程序不应使用此用户，这些原因将在下面的讨论中解释。

通常，应用程序不应拥有执行所有操作的权限。例如，不应允许应用程序访问它不需要的表，并且应用程序很少需要管理用户。此外，MySQL 对允许的并发连接数有限制（`max_connections` 配置选项）。但是，会为拥有 `CONNECTION_ADMIN`（`SUPER`）权限的用户保留一个额外的连接。因此，如果应用程序用户拥有所有权限，它可能会阻止数据库管理员调查为什么所有连接都在使用中。

详细讨论 MySQL 权限系统超出了本书的范围。主要要点是，你应该为用户分配所需的最低权限，包括在开发阶段，因为根据需求添加新权限比在准备部署应用程序时移除不必要的权限要容易得多。

### 提示

值得熟悉 MySQL 的安全特性，包括访问权限系统和用户账户管理。MySQL 参考手册中的安全章节是一个极好的资源：[`https://dev.mysql.com/doc/refman/en/security.html`](https://dev.mysql.com/doc/refman/en/security.html)。

以下 SQL 语句可用于创建一个测试用户，该用户拥有本书示例所需的权限：

```
mysql> CREATE USER 'pyuser'@'localhost'
IDENTIFIED BY 'Py@pp4Demo';
mysql> GRANT ALL PRIVILEGES
ON world.*
TO 'pyuser'@'localhost';
mysql> GRANT ALL PRIVILEGES
ON py_test_db.*
TO 'pyuser'@'localhost';
```

假设测试程序将在与 MySQL 安装在同一台主机上执行。如果不是这种情况，请将 `localhost` 替换为执行测试程序的主机名。`GRANT` 语句中的 `ALL PRIVILEGES` 授予了模式（数据库）级别上的所有可用权限，但不包括管理权限。这仍然比典型应用程序需要的权限要多，但这里为了简单起见，并为了演示通常不会在应用程序内部执行的查询而使用。

密码已选择为 `Py@pp4Demo`。这不是一个非常强的密码，强烈建议使用一个更难猜测的不同密码。

如果你想使用第 7 章中简要提到的 `world_x` 示例数据库，你还需要以下权限：

```
mysql> GRANT ALL PRIVILEGES
ON world_x.*
TO 'pyuser'@'localhost';
```

然而，本书中讨论的所有示例均未使用 `world_x` 示例数据库。`world_x` 示例数据库的安装说明与下一步非常相似，即安装第 3、4 和 5 章代码示例所需的一些示例数据。

## 安装 world 示例数据库

在本书中，*world 示例数据库* 被用于多个示例。这些示例数据库被视为“其他 MySQL 文档”的一部分，可以从 [`https://dev.mysql.com/doc/index-other.html`](https://dev.mysql.com/doc/index-other.html) 访问。world 数据库可以以 gzip 文件或 zip 文件的形式下载；无论哪种方式，解压缩后，都会得到一个单独的文件：`world.sql`。



### 注意

存在 `world` 数据库和 `world_x` 数据库。第 3、4 和 5 章使用 `world` 数据库。`world_x` 数据库并非必需，但如果您想自行测试，也可以按照此处所示的类似步骤选择安装。

`world.sql` 文件是自包含的。如果 `world` 模式已存在，它会将其删除，并用三个表重新创建：`country`、`countrylanguage` 和 `city`，其中包含一些示例数据。应用 `world.sql` 文件最简单的方法是，在与 `world.sql` 文件相同的目录下，使用 `mysql` 命令行客户端（ [`https://dev.mysql.com/doc/refman/en/mysql.html`](https://dev.mysql.com/doc/refman/en/mysql.html) ）：

```
shell$ mysql --user=pyuser --password \
--host=127.0.0.1 --port=3306 \
--execute="SOURCE world.sql"
Enter password:
```

这假设 `mysql` 二进制文件位于执行搜索路径中；否则，必须使用完整路径。在 Microsoft Windows 上，将整个命令保持在同一行，并删除反斜杠。生成的表在清单 1-4 中概述。

```
mysql> SHOW TABLES FROM world;
+-----------------+
| Tables_in_world |
+-----------------+
| city            |
| country         |
| countrylanguage |
+-----------------+
3 rows in set (0.00 sec)
mysql> SHOW CREATE TABLE world.city\G
*************************** 1\. row ***************************
Table: city
Create Table: CREATE TABLE `city` (
`ID` int(11) NOT NULL AUTO_INCREMENT,
`Name` char(35) NOT NULL DEFAULT '',
`CountryCode` char(3) NOT NULL DEFAULT '',
`District` char(20) NOT NULL DEFAULT '',
`Population` int(11) NOT NULL DEFAULT '0',
PRIMARY KEY (`ID`),
KEY `CountryCode` (`CountryCode`),
CONSTRAINT `city_ibfk_1` FOREIGN KEY (`CountryCode`) REFERENCES `country` (`code`)
) ENGINE=InnoDB AUTO_INCREMENT=4080 DEFAULT CHARSET=latin1
1 row in set (0.00 sec)
mysql> SELECT COUNT(*) FROM world.city;
+----------+
| COUNT(*) |
+----------+
|     4079 |
+----------+
1 row in set (0.00 sec)
mysql> SHOW CREATE TABLE world.country\G
*************************** 1\. row ***************************
Table: country
Create Table: CREATE TABLE `country` (
`Code` char(3) NOT NULL DEFAULT '',
`Name` char(52) NOT NULL DEFAULT '',
`Continent` enum('Asia','Europe','North America','Africa','Oceania','Antarctica','South America') NOT NULL DEFAULT 'Asia',
`Region` char(26) NOT NULL DEFAULT '',
`SurfaceArea` float(10,2) NOT NULL DEFAULT '0.00',
`IndepYear` smallint(6) DEFAULT NULL,
`Population` int(11) NOT NULL DEFAULT '0',
`LifeExpectancy` float(3,1) DEFAULT NULL,
`GNP` float(10,2) DEFAULT NULL,
`GNPOld` float(10,2) DEFAULT NULL,
`LocalName` char(45) NOT NULL DEFAULT '',
`GovernmentForm` char(45) NOT NULL DEFAULT '',
`HeadOfState` char(60) DEFAULT NULL,
`Capital` int(11) DEFAULT NULL,
`Code2` char(2) NOT NULL DEFAULT '',
PRIMARY KEY (`Code`)
) ENGINE=InnoDB DEFAULT CHARSET=latin1
1 row in set (0.00 sec)
mysql> SELECT COUNT(*) FROM world.country;
+----------+
| COUNT(*) |
+----------+
|      239 |
+----------+
1 row in set (0.00 sec)
mysql> SHOW CREATE TABLE world.countrylanguage\G
*************************** 1\. row ***************************
Table: countrylanguage
Create Table: CREATE TABLE `countrylanguage` (
`CountryCode` char(3) NOT NULL DEFAULT '',
`Language` char(30) NOT NULL DEFAULT '',
`IsOfficial` enum('T','F') NOT NULL DEFAULT 'F',
`Percentage` float(4,1) NOT NULL DEFAULT '0.0',
PRIMARY KEY (`CountryCode`,`Language`),
KEY `CountryCode` (`CountryCode`),
CONSTRAINT `countryLanguage_ibfk_1` FOREIGN KEY (`CountryCode`) REFERENCES `country` (`code`)
) ENGINE=InnoDB DEFAULT CHARSET=latin1
1 row in set (0.00 sec)
mysql> SELECT COUNT(*) FROM world.countrylanguage;
+----------+
| COUNT(*) |
+----------+
|      984 |
+----------+
1 row in set (0.00 sec)
清单 1-4
world 示例数据库的表
```

### 提示

有关 world 示例数据库的更多信息（包括安装说明），请参阅 [`https://dev.mysql.com/doc/world-setup/en/world-setup-installation.html`](https://dev.mysql.com/doc/world-setup/en/world-setup-installation.html) 。

在结束本章之前，需要对代码示例做一些说明。

## 代码示例

本书中有许多示例程序。这些程序已在 Python 3.6 上测试过。对于其他 Python 版本，包括来自 Oracle Linux 7/Red Hat Enterprise Linux (RHEL) 7/CentOS 7 的 Python 2.7，这些示例只需稍作修改即可运行。对于 MySQL Connector/Python 特定的部分，无需更改。

在 Python 2 中，建议从 `from__future__` 加载 print 函数：

```
from __future__ import print_function
```

此外，Python 2 中的 UTF-8 字符串处理方式不同，因此可能需要使用 `encode()` 方法来打印字符串。例如：

```
print(
"{0:15s}   {1:⁷s}   {2:4.1f}".format(
city['Name'].encode('utf8'),
city['CountryCode'].encode('utf8'),
city['Population']/1000000
)
)
```

使用 `mysql.connector` 模块的示例假设，在 Python 执行的目录中存在一个名为 `my.ini` 的文件，其中包含连接到 MySQL Server 所需的连接选项。示例配置文件为：

```
[connector_python]
user     = pyuser
host     = 127.0.0.1
port     = 3306
password = Py@pp4Demo
```

使用 `mysqlx` 模块的示例将配置存储在一个名为 `config.py` 的文件中，该文件也位于 Python 执行的同一目录中。示例配置为：

```
connect_args = {
'host': '127.0.0.1',
'port': 33060,
'user': 'pyuser',
'password': 'Py@pp4Demo',
};
```

示例中的编码风格针对打印输出，特别是 Kindle 等电子书阅读器进行了优化。由于这导致可用的显示空间非常有限，因此行长度通常保持在 40 个字符以下，“长”行最多 50 个字符，以尽量减少换行。其缺点是，这意味着实际上无法遵循像 PEP 8（ [`https://www.python.org/dev/peps/pep-0008/`](https://www.python.org/dev/peps/pep-0008/) ）中指定的标准编码风格。建议在您自己的项目中遵循 PEP 8 或其他公认的编码标准。

所有在清单中出现的示例程序均可下载。文件名反映了清单编号；例如，清单 1-2 中的代码可以在文件 `listing_1_2.py` 中找到。有关如何下载源代码的说明，请参阅本书的主页。

至此，安装和准备工作结束。下一步是从 MySQL Connector/Python 创建到 MySQL Server 的连接，这是下一章的主题。



## 摘要

本章将带你快速上手。首先介绍了 MySQL Connector/Python。最新的 GA 发行版系列是 8.0 版本，与大多数其他 MySQL 产品相同。MySQL 产品分为社区版和商业企业版。对于 MySQL Connector/Python，主要区别在于许可证和支持，本书中两个版本均可使用。

MySQL Connector/Python 提供了三种 API：两种仅适用于 SQL 语句的旧版 API，以及一种名为 X DevAPI 的新 API，它同时支持 NoSQL 和 SQL 查询。如何使用这三种 API 是本书其余部分的主题。

为了开始使用，你已下载并安装了 MySQL Connector/Python 和 MySQL Server。本章简要讨论了配置 MySQL Server 的方法，提供了如何创建本书可用的用户、如何安装测试数据的说明，并对代码示例进行了说明。

现在你已经准备好使用 MySQL Connector/Python 了。下一章将展示如何使用 Connector/Python API（`mysql.connector` 模块）中的 API 进行连接。

脚注 1   2

