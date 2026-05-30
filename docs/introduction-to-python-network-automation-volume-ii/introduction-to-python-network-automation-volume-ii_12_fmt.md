# 12. 使用 Python 安装 NetBox (IPAM/DCIM)

本章深入探讨了安装 NetBox 的基本过程，NetBox 是一个全面的 IP 地址管理（IPAM）和数据中心基础设施管理（DCIM）工具，基于 Python 的 Django Web 框架构建。本章首先概述了 NetBox 的重要性及其基本特性，同时阐明了它不是什么。本章详细阐述了 NetBox 运行所必需的服务器规格、依赖项和核心功能。它聚焦于 NetBox “站点”的核心概念，并对其 IP 地址管理能力进行了高层概述。此外，它还探讨了 NetBox 向多租户 IPAM 的转变，提供了通过 Python 脚本在 Ubuntu 22.04 LTS 上手动和自动安装 NetBox 3.6 的见解。本章作为一份全面指南，帮助你理解、配置并在 Ubuntu 系统上有效部署 NetBox，从而增强网络管理能力。这将为你利用从零开始构建的工具掌握 REST API 概念奠定成功的基础。

![](img/563130_2_En_12_Figa_HTML.jpg)

一系列标有 1 到 5 的盒子。一个盘成箭头形状的蛇形图标位于 4 的上方。

## 什么是 NetBox，为什么需要它？

IP 地址管理（IPAM）和数据中心基础设施管理（DCIM）软件工具对于简化任何企业网络的 IP 地址和数据中心基础设施管理至关重要。它们使网络管理员能够自动发现未分配和可分配的 IP 地址，从而轻松地为网络上的设备配置 IP 地址。如果你的公司一直使用单个 Excel 电子表格来管理 IP 地址，并且正在寻找一个适合其工程师和管理员的可行 IP 地址管理解决方案，那么 NetBox 可以作为所有 IP 地址需求的单一事实来源。一些 IPAM 仅支持单租户，而其他一些则可以容纳多租户。单租户通常是为单个组织设计的，而多租户功能旨在支持单个品牌下的多个组织，或服务于托管服务提供商（MSP）的多个客户。

2015 年，一位名叫 Jeremy Stretch 的网络工程师开发了 NetBox，用于在 Digital Ocean 实现网络配置自动化。认识到其潜力后，Digital Ocean 于 2016 年 6 月将 NetBox 作为开源项目发布（[`https://netbox.dev/`](https://netbox.dev/)）。是的，这个神奇的工具是免费的。换句话说，NetBox 是一个由工程师为工程师创建的工具。自那时起，全球数千个组织已采用 NetBox 作为其网络的中央事实来源，赋能网络运维人员和自动化流程。NetBox 基于 Django Python 框架构建，并使用 PostgreSQL 数据库。它在你选择的 HTTP 服务器后面作为 WSGI 服务运行。在撰写本书时，开发者发布的最新 NetBox 版本是 3.7.0，发布日期为 2023 年 12 月 29 日。它提供了几个适合 MSP 用例的有价值功能。NetBox 的最新迭代版本 3.6.3 或更新版本，需要 Python 3.8.6 或更新版本、PostgreSQL 11 或更新版本，以及 Redis 4.0 或更新版本。

根据 Digital Ocean 的主页，NetBox 是建模和记录现代网络的领先解决方案。它将传统的 IPAM 和 DCIM 学科与强大的 API 和扩展相结合。NetBox 为驱动网络自动化提供了理想的“事实来源”。首页（仪表板）如图 12-1 所示，一个填充好的机架图例如图 12-2 所示，供你参考。

![](img/563130_2_En_12_Fig2_HTML.jpg)

一个显示设备正面和背面视图的 DC 机架图。在正面部分，矩形块代表服务器、交换机、路由器和其他带有文本和符号的网络设备。背面部分包括布线、电源连接、线缆管理面板和配电单元。

图 12-2

一个完全填充的 DC 机架图

![](img/563130_2_En_12_Fig1_HTML.jpg)

Net Box 窗口的屏幕截图列出了包括组织、设备、连接、无线、IPAM、覆盖、虚拟化、电路、电源等选项。右侧窗格列出了一个搜索栏，其后是组织、电路、电源、IPAM、连接、虚拟化、库存和无线等部分。

图 12-1

NetBox 仪表板示例

### NetBox 的一些特性

NetBox 是专门为满足工程师和管理员的特定需求而构建的。有关 NetBox 提供的完整功能列表，请参阅此链接的官方 NetBox 文档：[`https://docs.netbox.dev/en/stable/introduction/`](https://docs.netbox.dev/en/stable/introduction/)

NetBox 的核心设计原则包括：

*   真实世界复制

*   作为“事实来源”

*   使用和设计简单

*   应用栈优化

### NetBox 不是什么

虽然 NetBox 支持众多功能，但明确它不打算成为什么也很重要：

*   网络监控工具

*   DNS 服务器

*   RADIUS 服务器

*   配置管理系统

*   设施管理平台

### 服务器规格、依赖项与功能

要为您的组织安装和部署最新版本的 NetBox，您的 Linux 服务器需要满足所有最低依赖项要求。虽然您可以使用多种 Linux 发行版来搭建 NetBox 服务器，但为方便本章讲解，您将使用一台 Ubuntu 服务器（具体为 `u22s1`）来托管 NetBox 服务。Ubuntu 和 NetBox 服务器均为开源软件，无需支付任何商业服务费用。管理员可以根据需要自由升级操作系统和软件。

首先，创建一个表格来记录一些重要的服务器规格，供您参考，并判断您的服务器是否满足最低要求。请参考表 12-1、12-2 和 12-3，了解您的 IPAM 服务器构建的详细信息。

表 12-3

NetBox 3.6.3 功能与组件

| 功能 | 组件 |
| --- | --- |
| HTTP 服务 | Nginx 或 Apache |
| WSGI 服务 | Gunicorn 或 uWSGI |
| 应用程序 | Django/Python |
| 数据库 | PostgreSQL 11+ |
| 任务队列 | Redis/Django-rq |
| 实时设备访问 | NAPALM（可选） |

表 12-2

NetBox 3.6.3 依赖项

| 依赖项 | 最低版本 | 作用 |
| --- | --- | --- |
| Python | 3.8 | 最新的 Django 是一个基于 Python 3.8 构建的 Web 框架。 |
| PostgreSQL | 11 | PostgreSQL 11 用于保存 NetBox 3.6.3 的数据。 |
| Redis | 4.0 | Redis 4.0 用于内存键值存储、后台任务和队列。 |

表 12-1

主机详细信息

| 主机名 | IP 地址 | 操作系统发行版 | 操作系统版本 | 内核版本 |
| --- | --- | --- | --- | --- |
| `u22s1` | 192.168.127.20 | Ubuntu Server (Jammy Jellyfish) | 22.04.3 LTS | 5.15.0-84-generic |

## NetBox 概念：“站点”是 NetBox 的核心

从 IP 地址设计和网络架构的角度来看，根据组织的性质，有多种不同的方式来建模您的网络。通常，一个站点等同于一个建筑或园区。每个站点需要一个唯一的名称，并且可以分配给一个区域和/或租户。如图 12-3 所示，“站点”是 NetBox 的核心。站点通常与地理属性相关联，例如区域和位置、租户或客户以及物理机架。另一方面，站点还与配置信息（CI）相关的问题相关联，例如设备、网络接口、VLAN 和其他通用 IP 地址管理信息，如图 12-3 所示。

![](img/563130_2_En_12_Fig3_HTML.jpg)

一张图表，其中位置或区域、租户或客户、机架、IPAM、VLAN、设备和接口都指向位于中心的站点。

图 12-3

站点是 NetBox 的核心

## NetBox IP 地址管理（IPAM）：高级概述

NetBox 的主要功能是 IPAM，它应作为网络上所有 IP 地址的权威数据源。如图 12-4 所示，一个 IP 地址通常直接与一个接口（物理/虚拟）以及父前缀和子前缀相关联，其中 IP 地址的接口属于一个 IP 设备，而父前缀则与聚合网络相关联。

![](img/563130_2_En_12_Fig4_HTML.jpg)

NetBox 中 IP 地址属性的流程图如下：聚合、父前缀、IP 地址、接口和设备。父前缀也延伸至子前缀，子前缀遵循相同的路径。

图 12-4

NetBox 中的 IP 地址属性

## 将 NetBox 转变为多租户 IPAM

如果您的组织是一个拥有自主网络的单一实体，并且整个网络中的 IP 地址是一致的，那么即使在同一组织网络内，将事物保持在可接受的标准水平以下也是一项挑战。现在，如果您的组织是一个由多个公司或不同组织组成的实体，那么这将使事情变得更加复杂。最具挑战性的情况是，您为一家管理多个客户网络的 MSP（管理服务提供商）工作，并且必须处理数十乃至数百个 IP 地址方案，其中包含冲突的 IP 地址和子网。稍加想象，您可以调整区域来托管多个租户/组织。以 MSP 为例，如图 12-5 所示，您可以将客户用作区域，然后将每个国家（或每个州）用作子区域，然后这些区域将与站点相关联。在 MSP 环境中，这种模型是合适的，因为多个组织的信息将保存在同一个数据库中。如果在单一企业环境中使用 NetBox，则可以根据地理位置信息简化此模型。

![](img/563130_2_En_12_Fig5_HTML.jpg)

MSP 建模的块状图从区域开始，并细分为组织，包括 MSP、客户 1、客户 2 到客户 n。每个组织进一步划分为三个国家和多个州。

图 12-5

在 NetBox 中使用区域进行 MSP 建模

现在是时候在您的 Ubuntu 服务器上安装 NetBox 了。启动您的 `u22s1`（`192.168.127.20`）服务器，并按照每个任务逐步操作，为您的团队和组织搭建您的第一个 NetBox 服务器。

## 在 Ubuntu 22.04 LTS 上手动安装 NetBox 3

为了简化说明并加深您对 NetBox 安装过程的理解，您将在一台可以访问互联网的 Ubuntu 22.04.1 LTS 服务器上进行操作。然而，在其他 Linux 系统上安装 NetBox 的过程几乎相同。以下步骤概述了完整的 NetBox 安装过程，您可以使用这些步骤来重建或排查任何 NetBox 问题。实际上，如果您熟悉 Linux，应该能在 30 分钟内完成此服务器的搭建；如果您是 Linux 环境的新手，则可能需要两个小时。对于任何升级程序，请遵循 NetBox 官方文档（[`https://docs.netbox.dev/en/stable/introduction/`](https://docs.netbox.dev/en/stable/introduction/)）。

图 12-6 显示，本实验只需要一台连接到互联网的 Ubuntu 服务器。在本章中，您将使用手动方式和 Python 自动化方式在 `u22s1` 服务器上安装 NetBox。或者，如果您更倾向于在专用服务器上设置 NetBox，您可以关闭当前服务器，创建一个完整的克隆，将其重命名为 `u22s2` 或您偏好的服务器名称，然后构建一个专用的 IPAM/DCIM 服务器。在生产环境中安装 NetBox 与这里展示的过程几乎相同，只是需要对您的 Linux 服务器进行更多的安全加固。

![](img/563130_2_En_12_Fig6_HTML.jpg)

NetBox 构建实验设备的流程图，从 `u22s1`、`VMnet8` 网络和 VMware 虚拟化网络中的网关开始，通过主机 PC（Windows 11）中的 `VMnet8` 和以太网，最后连接到互联网。

图 12-6

正在使用的 NetBox（IPAM/DCIM）构建实验设备

在开始之前，请为您的 Ubuntu 服务器的当前状态拍摄快照。如果您想多次练习 NetBox 安装，那么在开始 NetBox 安装之前拍摄快照以保留初始状态总是一个好主意（见图 12-7）。

| **#** | **任务** |
| --- | --- |
| ① | 开始前请验证您的 Python 版本，然后运行 `apt update` 命令更新软件包仓库。您的 Python 版本必须至少为 3.8 才能继续。`jdoe@u22s1:~$` **python -V**`Python 3.10.12``jdoe@u22s1:~$` **sudo apt update**`[sudo] password for jdoe: ***************` |
| ② | 在您的 Linux 服务器上安装 PostgreSQL。`jdoe@u22s1:~$` **sudo apt install -y postgresql**`[sudo] password for jdoe: ***************` |
| ③ | 检查 PostgreSQL 版本。`jdoe@u22s1:~$` **psql -V**`psql (PostgreSQL) 14.9 (Ubuntu 14.9-0ubuntu0.22.04.1)` |
| ④ | 启动、启用并检查 PostgreSQL 服务。`jdoe@u22s1:~$` **sudo systemctl start postgresql**`jdoe@u22s1:~$` **sudo systemctl enable postgresql**`jdoe@u22s1:~$` **sudo systemctl status postgresql**Synchronizing state of postgresql.service with SysV service script with /lib/systemd/systemd-sysv-install.`Executing: /lib/systemd/systemd-sysv-install enable postgresql``jdoe@u22s1:~$ sudo systemctl status postgresql`● `postgresql.service - PostgreSQL RDBMS``Loaded: loaded (/lib/systemd/system/postgresql.service; enabled; vendor preset: enabled)``Active: active (exited) since Mon 2023-10-02 15:29:33 AEDT; 3min 10s ago``Main PID: 5389 (code=exited, status=0/SUCCESS)``CPU: 11ms` |
|   | `Oct 02 15:29:33 u22s1.pynetauto.com systemd[1]: Starting PostgreSQL RDBMS...``Oct 02 15:29:33 u22s1.pynetauto.com systemd[1]: Finished PostgreSQL RDBMS.` |
| ⑤ | 创建一个名为 `netbox` 的数据库和一个 SQL 用户，并设置密码，然后将该数据库的权限授予此用户。`jdoe@u22s1:~$` **sudo -u postgres psql**`postgres=#` **CREATE DATABASE netbox;**`CREATE DATABASE``postgres=#` **CREATE USER netbox WITH PASSWORD 'P0stgr3SQLP@ss!';**`CREATE ROLE``postgres=#` **GRANT ALL PRIVILEGES ON DATABASE netbox TO netbox;**`GRANT``postgres=#` **exit** |
| ⑥ | 测试登录并确认其功能正常。`jdoe@u22s1:~$` **psql --username netbox --password --host localhost netbox**`Password:` **P0stgr3SQLP@ss!**`psql (14.9 (Ubuntu 14.9-0ubuntu0.22.04.1))``SSL connection (protocol: TLSv1.3, cipher: TLS_AES_256_GCM_SHA384, bits: 256, compression: off)``Type "help" for help.``netbox=>` |

| ⑦ | 接下来，安装 Redis（用于内存键值存储、后台任务和队列）。`jdoe@u22s1:~$` `sudo apt install -y redis-server`*[...为简洁起见省略]*`jdoe@u22s1:~$` `redis-server -v` `Redis server v=6.0.16 sha=00000000:0 malloc=jemalloc-5.2.1 bits=64 build=a3fdef44459b3ad6` `jdoe@u22s1:~$` `sudo service redis-server start` `jdoe@u22s1:~$` `redis-cli ping` `PONG` `jdoe@u22s1:~$` `sudo service redis-server status` ● `redis-server.service - Advanced key-value store` `Loaded: loaded (/lib/systemd/system/redis-server.service; enabled; vendor preset: enabled)` `Active: active (running) since Mon 2023-10-02 15:42:11 AEDT; 1min 45s ago` `Docs:` [`http://redis.io/documentation`](http://redis.io/documentation)`,` `man:redis-server(1)` `Main PID: 6024 (redis-server)` `Status: "Ready to accept connections"` `Tasks: 5 (limit: 4509)` `Memory: 2.6M` `CPU: 374ms` `CGroup: /system.slice/redis-server.service` └─`6024 "/usr/bin/redis-server 127.0.0.1:6379" "" "" "" "" "" "" "" "" "" "" "" "" "" "" "" "" "" "" "" "" "" "" "" "" "" "" "" "" ""` `Oct 02 15:42:11 u22s1.pynetauto.com systemd[1]: Starting Advanced key-value store...` `Oct 02 15:42:11 u22s1.pynetauto.com systemd[1]: Started Advanced key-value store.` |

| ⑧ | 安装 NetBox 的依赖项。`jdoe@u22s1:~$` `sudo apt install -y python3 python3-pip python3-venv python3-dev build-essential libxml2-dev libxslt1-dev libffi-dev libpq-dev libssl-dev zlib1g-dev` |

| ⑨ | 在 `/opt` 目录下创建一个名为 `netbox` 的新目录。将工作目录更改为 `/opt/netbox`。下载 NetBox（此处使用 `git` 方法，但您也可以使用更简单的 `.tar` 方法）。`jdoe@u22s1:~$` `sudo mkdir -p /opt/netbox/` `jdoe@u22s1:~$` `cd /opt/netbox/` 安装 git: `jdoe@u22s1:/opt/netbox$` `sudo apt install -y git` 在当前路径安装当前版本的 NetBox：`jdoe@u22s1:/opt/netbox$` `sudo git clone -b master --depth 1` [`https://github.com/netbox-community/netbox.git`](https://github.com/netbox-community/netbox.git) `.` `jdoe@u22s1:/opt/netbox$` `ls` CHANGELOG.md  CONTRIBUTING.md  LICENSE.txt  NOTICE  README.md  SECURITY.md  base_requirements.txt  contrib  docs  mkdocs.yml  netbox  pyproject.toml  requirements.txt  scripts  upgrade.sh |

| ⑩ | 创建一个 NetBox 系统用户，并更改媒体目录的所有权，以便使用任何设备镜像。`jdoe@u22s1:/opt/netbox$` `sudo adduser --system --group netbox`*[...为简洁起见省略]*`jdoe@u22s1:/opt/netbox$` `sudo chown --recursive netbox /opt/netbox/netbox/media/` `#<<<保存所有上传的文件，如图像等。` |

| ⑪ | 更改目录，复制示例配置文件，然后修改它。`jdoe@u22s1:/opt/netbox$` `cd /opt/netbox/netbox/netbox/` `jdoe@u22s1:/opt/netbox/netbox/netbox$` `sudo cp configuration_example.py configuration.py` `jdoe@u22s1:/opt/netbox/netbox/netbox$` `sudo nano configuration.py` `...` `ALLOWED_HOSTS` `jdoe@u22s1:/opt/netbox/netbox/netbox$ sudo nano configuration.py` `ALLOWED_HOSTS = ['*']` `...` `DATABASE = {` `'NAME': 'netbox',               # 数据库名称` `'USER': 'netbox',               # PostgreSQL 用户名` `'PASSWORD': 'P0stgr3SQLP@ss!',  # PostgreSQL 密码` `'HOST': 'localhost',            # 数据库服务器` `'PORT': '',                     # 数据库端口（留空使用默认值）` `'CONN_MAX_AGE': 300,            # 最大数据库连接时间（秒）` `}` `...` |

| ⑫ | 使用 Python 为您生成一个密钥。`jdoe@u22s1:/opt/netbox/netbox/netbox$` `python3 ../generate_secret_key.py` `RDqld)zethPs2$hx@iVM$cT7sH=d@)OrL=n87W@x!V8x$ux%nw` 这需要输入到 `configuration.py` 的 `'SECRET_KEY'` 中，该字段为空，您需要更新它。`jdoe@u22s1:/opt/netbox/netbox/netbox$` `sudo nano configuration.py` `SECRET_KEY = 'RDqld)zethPs2$hx@iVM$cT7sH=d@)OrL=n87W@x!V8x$ux%nw'` |

| ⑬ | （可选）在 `local_requirements.txt` 文件中添加您需要安装的软件包。这将在下一阶段安装任何必需的软件包。这里，我添加了一个 `napalm` 模块，因为我可能在后续的网络自动化阶段需要它。`jdoe@u22s1:~$` `sudo sh -c "echo 'napalm' >> /opt/netbox/local_requirements.txt"` |

| ⑭ | 运行 `upgrade` 脚本。这可能需要一些时间才能完成。`jdoe@u22s1:~$` `sudo /opt/netbox/upgrade.sh` 或者 `jdoe@u22s1:~$` `sudo PYTHON=/usr/bin/python3.10 /opt/netbox/upgrade.sh` |

| ⑮ | 激活虚拟环境，更改工作目录，然后创建一个带有密码（`admin/admin`）的超级用户。为了方便，您将在虚拟环境中运行 NetBox。`jdoe@u22s1:~$` `source /opt/netbox/venv/bin/activate` `(venv) jdoe@u22s1:~$` `cd /opt/netbox/netbox` `(venv) jdoe@u22s1:/opt/netbox/netbox$` `python3 manage.py createsuperuser` `Username (leave blank to use 'jdoe'):` `admin` `Email address:` `admin@pynetauto.com` `Password:` `admin` `Password (again):` `admin` `Superuser created successfully.` |

| ⑯ | 安排日常维护任务（仍在虚拟环境中），如果提示，提供 `jdoe` 的 `sudo` 密码。`(venv) jdoe@u22s1:/opt/netbox/netbox$` `sudo ln -s /opt/netbox/contrib/netbox-housekeeping.sh /etc/cron.daily/netbox-housekeeping` `[sudo] password for jdoe:` `MySuperSecretPassword1` |

| ⑰ | 为了允许客户端连接到 Django 服务器，您必须修改 `settings.py` 文件中的 `ALLOWED_HOSTS` 设置，以允许所有连接。禁用原始行并添加新行 `ALLOWED_HOSTS = ['*']`，表示您希望允许所有流量访问此 NetBox 服务器。`(venv) jdoe@u22s1:/opt/netbox/netbox$` `sudo nano /opt/netbox/netbox/netbox/settings.py` `...` `# 设置必需参数` `#ALLOWED_HOSTS = getattr(configuration, 'ALLOWED_HOSTS')` `ALLOWED_HOSTS = ['*']` `...` |

| ⑱ | 此时，NetBox 已准备好运行。使用 `runserver`（Django）命令测试 Web 的基本功能以进行测试。（在此阶段仅用于开发。）`(venv) jdoe@u22s1:/opt/netbox/netbox$` `python3 manage.py runserver 0.0.0.0:8000 --insecure` `Performing system checks...` `System check identified no issues (0 silenced).` `October 02, 2023 - 05:20:07` `Django version 4.2.5, using settings 'netbox.settings'` `Starting development server at http://0.0.0.0:8000/` `Quit the server with CONTROL-C.` `[02/Oct/2023 05:20:37] "GET / HTTP/1.1" 200 29120` `[02/Oct/2023 05:20:37] "GET /static/setmode.js HTTP/1.1" 200 3506` `[02/Oct/2023 05:20:37] "GET /static/netbox-light.css?v=3.6.3 HTTP/1.1" 200 232824` `[02/Oct/2023 05:20:37] "GET /static/netbox-external.css?v=3.6.3 HTTP/1.1" 200 349159` `[02/Oct/2023 05:20:37] "GET /static/netbox-dark.css?v=3.6.3 HTTP/1.1" 200 375651` |

|   | `[02/Oct/2023 05:20:37] "GET /static/netbox.js?v=3.6.3 HTTP/1.1" 200 529868` `[02/Oct/2023 05:20:37] "GET /static/netbox_logo.svg HTTP/1.1" 200 4719` `[02/Oct/2023 05:20:37] "GET /static/netbox_icon.svg HTTP/1.1" 200 835` `[02/Oct/2023 05:20:37] "GET /static/netbox-print.css?v=3.6.3 HTTP/1.1" 200 728021` `[02/Oct/2023 05:20:38] "GET /static/materialdesignicons-webfont-ER2MFQKM.woff2?v=7.0.96 HTTP/1.1" 200 385360` `[02/Oct/2023 05:20:38] "GET /static/netbox.ico HTTP/1.1" 200 1174` `^C(venv) jdoe@u22s1:/opt/netbox/netbox^C` `(venv) jdoe@u22s1:/opt/netbox/netbox$ sudo nano /opt/netbox/netbox/netbox/settings.py` `(venv) jdoe@u22s1:/opt/netbox/netbox$ python3 manage.py runserver 0.0.0.0:8000 --insecure` `Performing system checks...` `System check identified no issues (0 silenced).` `October 02, 2023 - 05:28:07` `Django version 4.2.5, using settings 'netbox.settings'` `Starting development server at http://0.0.0.0:8000/` `Quit the server with CONTROL-C.` |

| ⑲ | 打开 Web 浏览器并访问 NetBox 开发服务器页面。如果一切顺利，您应该能够使用 `admin/admin` 作为用户名和密码登录。参见图 12-8。`http://192.168.127.20:8000/` ![](img/563130_2_En_12_Fig8_HTML.jpg) Net Box 窗口的屏幕截图列出了包括组织、设备、连接、无线、IPAM、覆盖、虚拟化、电路、电源、配置、自定义、操作和管理在内的选项。右侧窗格列出了书签、电路、组织、IPAM、DCIM、Net Box 新闻和虚拟化等部分。图 12-8 NetBox 测试登录页面 |

| ⑳ | 您还需要做一些工作才能使此服务器完全正常运行。使用 `Ctrl+C` (`^C`) 停止 NetBox DevOps 服务器。 |

| ![](img/563130_2_En_12_Figb_HTML.gif) 一个带有数字 21 的圆圈。 | 在 Gunicorn 服务器（位于 HTTP 之后并允许长时间运行服务器的 uWSGI 服务器）中，将 `gunicorn.py` 文件从 `/opt/netbox/contrib/gunicorn.py` 复制到 `/opt/netbox/gunicorn.py`。`(venv) jdoe@u22s1:/opt/netbox/netbox$` `sudo cp /opt/netbox/contrib/gunicorn.py /opt/netbox/gunicorn.py` `(venv) jdoe@u22s1:/opt/netbox/netbox$` `cd ..` `(venv) jdoe@u22s1:/opt/netbox$` `cat gunicorn.py` `# NetBox WSGI 进程应监听的 IP 地址（通常是 localhost）和端口` `bind = '127.0.0.1:8001'` `# 要生成的 gunicorn 工作进程数。通常应为 2n+1，其中` `# n 是 CPU 核心数。` `workers = 5` `# 每个工作进程的线程数` `threads = 3` `# 请求完成的超时时间（秒）` `timeout = 120` `# 一个工作进程在被重新生成之前可以处理的最大请求数` `max_requests = 5000` `max_requests_jitter = 500` |

| ![](img/563130_2_En_12_Figc_HTML.gif)一个带有数字 22 的圆圈。 | 使用 `sudo systemd` (`systemctl`) 命令 `setup`、`start` 和 `enable` 配合 NetBox。`(venv) jdoe@u22s1:/opt/netbox$` `sudo cp -v /opt/netbox/contrib/*.service /etc/systemd/system/` `'/opt/netbox/contrib/netbox-housekeeping.service' -> '/etc/systemd/system/netbox-housekeeping.service'` `'/opt/netbox/contrib/netbox-rq.service' -> '/etc/systemd/system/netbox-rq.service'` `'/opt/netbox/contrib/netbox.service' -> '/etc/systemd/system/netbox.service'` `(venv) jdoe@u22s1:/opt/netbox$` `sudo systemctl daemon-reload` `(venv) jdoe@u22s1:/opt/netbox$` `sudo systemctl start netbox netbox-rq` `(venv) jdoe@u22s1:/opt/netbox$` `sudo systemctl enable netbox netbox-rq` |

| ![](img/563130_2_En_12_Figd_HTML.gif)一个带有数字 23 的圆圈。 | 现在快速检查 NetBox 服务的状态。`(venv) jdoe@u22s1:/opt/netbox$` `sudo systemctl status netbox.service` ● `netbox.service - NetBox WSGI Service` `Loaded: loaded (/etc/systemd/system/netbox.service; enabled; vendor preset: enabled)` `Active: active (running) since Mon 2023-10-02 16:35:15 AEDT; 17s ago` `Docs:` [`https://docs.netbox.dev/`](https://docs.netbox.dev/) `Main PID: 7636 (gunicorn)` `Tasks: 6 (limit: 4509)` `Memory: 513.6M` `CPU: 9.900s` `CGroup: /system.slice/netbox.service` ├─`7636 /opt/netbox/venv/bin/python3 /opt/netbox/venv/bin/gunicorn --pid /var/tmp/netbox.pid --pythonpath /opt/netbox/netbox --config /opt/netbox/gunicorn.py netbox.wsgi` ├─`7638 /opt/netbox/venv/bin/python3 /opt/netbox/venv/bin/gunicorn --pid /var/tmp/netbox.pid --pythonpath /opt/netbox/netbox --config /opt/netbox/gunicorn.py netbox.wsgi` |

|   | ├─`7639 /opt/netbox/venv/bin/python3 /opt/netbox/venv/bin/gunicorn --pid /var/tmp/netbox.pid --pythonpath /opt/netbox/netbox --config /opt/netbox/gunicorn.py netbox.wsgi` ├─`7640 /opt/netbox/venv/bin/python3 /opt/netbox/venv/bin/gunicorn --pid /var/tmp/netbox.pid --pythonpath /opt/netbox/netbox --config /opt/netbox/gunicorn.py netbox.wsgi` ├─`7641 /opt/netbox/venv/bin/python3 /opt/netbox/venv/bin/gunicorn --pid /var/tmp/netbox.pid --pythonpath /opt/netbox/netbox --config /opt/netbox/gunicorn.py netbox.wsgi` └─`7642 /opt/netbox/venv/bin/python3 /opt/netbox/venv/bin/gunicorn --pid /var/tmp/netbox.pid --pythonpath /opt/netbox/netbox --config /opt/netbox/gunicorn.py netbox.wsgi` `Oct 02 16:35:15 u22s1.pynetauto.com systemd[1]: Started NetBox WSGI Service.` `[... 为简洁起见省略]` |

| ![](img/563130_2_En_12_Fige_HTML.gif)一个带有数字 24 的圆圈。 | 为前端安装 HTTP。（自签名，您可以从 Let's Encrypt 或 Verisign 获取付费 SSL 证书。）`(venv) jdoe@u22s1:/opt/netbox$` `sudo openssl req -x509 -nodes -days 365 -newkey rsa:2048 -keyout /etc/ssl/private/netbox.key -out /etc/ssl/certs/netbox.crt` |


|   | `.+....+++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++*...+....+......+.........+...............+...........+....+...........+...+......+++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++*.+..............+....+...............+..+...+.+...+...+...+...........+.........+.........+.......+...........+.........+.+...+............+...+..+.............+.....+....+...+........+.+...............+.....+...+......+.+.....+...+......+.+...+..+....+..+.......+...+..+...............+......+....+...............+....................+.+............+..............+.+...+..+..........+..+.+.........+..+...+.+..+.............+..+...+.+.....+.........+......+..........+...+.....+...+.......+...+...+..+.........+.+.................+......+....+...+........+......................+..+.+............+..+.......+...+........+...+.........+.+......+...............+.........+..+...+.......+...+.......................................+..+.+........+......+.+.................+...+....+...+...+...+..+...+.+++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++``.+...+......+.......+++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++*........+.+........+.+........+.+..+.........+...+.......+.....+.+++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++*.+.+..+....+...........+...+.+......+++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++``-----``您即将被要求输入将包含在证书请求中的信息。``您即将输入的内容称为专有名称或 DN。``有相当多的字段，但您可以留空一些。``对于某些字段，将有一个默认值，``如果您输入 '.'，该字段将留空。``-----` |

|   | `国家名称（2 字母代码）[AU]:``州或省名称（全名）[Some-State]:`**NSW**`地区名称（例如，城市）[]:Sydney``组织名称（例如，公司）[Internet Widgets Pty Ltd]:`**pynetauto.com**`组织单位名称（例如，部门）[]:`**DevOps**`通用名称（例如，服务器 FQDN 或您的名称）[]:``电子邮件地址 []:`**admin@pynetauto.com** |

| ![](img/563130_2_En_12_Figf_HTML.gif)一个带有数字 25 的圆圈。 | 为 GUI 安装 `nginx` 服务器。`(venv) jdoe@u22s1:/opt/netbox$` **sudo apt install -y nginx** |

| ![](img/563130_2_En_12_Figg_HTML.gif)一个带有数字 26 的圆圈。 | 在 `/etc/ngix/sites-available` 目录下创建一个名为 `netbox` 的新站点文件，并添加以下内容。`(venv) jdoe@u22s1:/opt/netbox$` **sudo nano /etc/nginx/sites-available/netbox**`server {``listen [::]:443 ssl ipv6only=off;``# 将此更改为您的服务器名称``server_name` **192.168.127.20**`;``ssl_certificate /etc/ssl/certs/netbox.crt;``ssl_certificate_key /etc/ssl/private/netbox.key;``client_max_body_size 25m;``location /static/ {``alias /opt/netbox/netbox/static/;``}` |

|   | `location / {``proxy_pass http://127.0.0.1:8001;``proxy_set_header X-Forwarded-Host $http_host;``proxy_set_header X-Real-IP $remote_addr;``proxy_set_header X-Forwarded-Proto $scheme;``}``}``server {``# 将 HTTP 流量重定向到 HTTPS``listen [::]:80 ipv6only=off;``server_name _;``return 301 https://$host$request_uri;``}` |

| ![](img/563130_2_En_12_Figh_HTML.gif)一个带有数字 27 的圆圈。 | 删除 Nginx 默认配置，并创建一个指向新活动文件的符号链接。`(venv) jdoe@u22s1:/opt/netbox$` **sudo rm /etc/nginx/sites-enabled/default**`(venv) jdoe@u22s1:/opt/netbox$` **sudo ln -s /etc/nginx/sites-available/netbox /etc/nginx/sites-enabled/netbox** |

| ![](img/563130_2_En_12_Figi_HTML.gif)一个带有数字 28 的圆圈。 | 重启 Nginx 服务以完成手动安装。`(venv)` **bchoi@u2204s:/**`opt/netbox$` **sudo systemctl restart nginx** |

| ![](img/563130_2_En_12_Figj_HTML.gif)一个带有数字 29 的圆圈。 | 最新的 NetBox 3.6.3 版本现已成功安装。如图 12-9 所示，使用 `https` 登录。您的 IPAM 服务器正在使用自签名证书，因此系统会提示您接受风险。因为这是您自己的环境并且您正在使用 HTTPS，您可以信任此站点并继续访问 192.168.127.20。URL: `https://192.168.127.20/`![](img/563130_2_En_12_Fig9_HTML.jpg)隐私错误页面的屏幕截图显示警告消息，内容为您的连接不是私密的。底部有两个按钮，分别标记为隐藏高级和返回安全。图 12-9 接受并继续访问 192.168.127.20（不安全） |

|   | 使用 `admin` 用户名和密码登录您的 NetBox 仪表板。图 12-10 显示了首次登录页面。![](img/563130_2_En_12_Fig10_HTML.jpg)Net Box 窗口的屏幕截图列出了包括组织、设备、连接、无线、IPAM、覆盖、虚拟化、电路、电源、配置、自定义、操作和管理在内的选项。右侧窗格列出了书签、电路、组织、IPAM、DCIM、Net Box 新闻和虚拟化等部分。图 12-10NetBox 仪表板，首页 |

| ![](img/563130_2_En_12_Figk_HTML.gif)一个带有数字 30 的圆圈。 | 在此阶段，请转到您的 DNS 服务器，为主机名和 IP 地址添加 DNS 解析记录。[`https://github.com/netbox-community/devicetype-library`](https://github.com/netbox-community/devicetype-library) |

![](img/563130_2_En_12_Fig7_HTML.jpg)


一个标题为“u 22 s 1，拍摄快照”的对话框截图，附注说明：拍摄快照可以保存虚拟机的状态，以便日后恢复到相同状态。下方有名称和描述字段。下方是“拍摄快照”和“取消”按钮。

图 12-7

为你的 Ubuntu Server 拍摄快照

你已经成功学会了如何安装组织的第一个 IPAM/DCIM 服务器。NetBox 是一款深受资深工程师青睐的开源软件，用于高效管理网络和数据中心基础设施，它正是你选择的工具。NetBox 提供与其他配置项（CI）和客户关系管理（CRM）软件的 API 集成，用于数据共享。在牢固掌握手动安装方法后，下一步是将这些复杂的任务转化为 Python 脚本。目标是什么？简化流程，在极短的时间内——几分钟而非通常所需的数小时——完成 IPAM 服务器的配置。

提示

**幕后：IT 工作的双面性**

网络学院在 LinkedIn 上发布的帖子“进入 IT 行业前我希望知道的 3 件事”在 2023 年 12 月引起了广泛共鸣。它强调了终身学习、专业技能发展以及通过志愿服务、项目和认证获取经验的重要性。这并非新观点，你现在也已知晓。

然而，这种理想化的描绘巧妙地回避了 IT 职业中蕴含的残酷现实。认证考试仅仅是个开始——一个需要投入大量个人时间学习、几乎没有个人生活和爱好空间的阶段。对奉献精神的无尽需求超出了合理限度，将 IT 专业人员束缚在永无止境的 24/7 待命状态中，侵蚀着家庭纽带和个人福祉。这种持续压力带来的影响远不止工作本身，常常导致关系破裂甚至离婚。此外，企业同事情谊的表象掩盖了一个严酷的现实：公司尽管标榜人际关系，却往往将员工视为可替换的零件。在生病或倦怠时，几乎得不到支持，员工就像发生故障的机器一样被丢弃。更复杂的是，行业中的人性因素具有双刃剑效应。虽然许多 IT 专业人士体现了协作与支持，但相当一部分人恰恰相反，营造出有毒的工作环境。除此之外，IT 领域还潜藏着其他风险——倦怠文化盛行，多样性和包容性仍遥不可及，持续的技术变革要求不断学习。驾驭这个多层面的领域需要韧性和适应能力，促使我们重新审视工作文化和支持机制。IT 的光环常常掩盖了这些复杂的挑战，凸显了在该行业建立平衡视角和强大支持结构的必要性。

这就是网络学院未能提及的现实。从事 IT 工作可能充满挑战、要求严苛，有时甚至令人心碎。但对于那些充满热情、坚韧不拔且脸皮够厚的人来说，它也能带来难以置信的回报。因此，如果你正在考虑 IT 职业，请带着清醒的认知和现实的期望前行。记住，前路或许艰难，但回报值得奋斗。努力去学习、成长并与他人分享吧。

## 在 Ubuntu 22.04 LTS 上使用 Python 脚本自动化安装 NetBox 3

本节开始本书的最后一次编码课程，并讲解如何编写最后的代码。在这里，你将使用 shell 模块将手动安装 NetBox 的任务转化为简单的 Python 代码。如果你一直跟着学习，这应该比你刚开始 Python 自动化之旅时稍微容易一些。让我们按照逐步流程，为在 Ubuntu Server 上安装 NetBox 编写功能完善的 Python 代码。

提示

**寻找本章使用的源代码？**

本书中展示的所有源代码均可通过作者的 GitHub 或 Apress 的 GitHub 仓库访问和下载。请查看 `ch12_ipam_dcim` 文件夹。

作者 GitHub：[`https://github.com/pynetauto/apress_pynetauto_ed2.0/tree/main/source_codes/Part2/ch12_ipam_dcim`](https://github.com/pynetauto/apress_pynetauto_ed2.0/tree/main/source_codes/Part2/ch12_ipam_dcim)

Apress GitHub：[`https://github.com/Apress/`](https://github.com/Apress/)

| **#** | **任务** |
| --- | --- |
| ① | 首先，确保已保存所有工作，并已恢复到本章开始时拍摄的快照 2。你必须回到快照 2 才能开始你的最终实验。 |
| ② | 以 root 用户身份登录你的 Ubuntu 服务器。你必须以 root 用户身份运行脚本才能成功安装 NetBox。 |
| ③ | 现在创建一个工作目录来保存你的 NetBox 安装 Python 文件。 |
| ④ | 对于你的安装，你需要两个必需的模块 `os` 和 `subprocess`，以及另一个用于测量时间的 `time` 模块。添加 `start_time` 变量来标记安装的开始。 |
| ⑤ | 接下来，你必须依赖 Linux Shell 来运行你的命令，这些命令在之前的手动安装过程中使用过。为了使你的代码更高效，将其封装成一个名为 `run_command(command)` 的函数。 |
| ⑥ | 从这里开始，你只需要按正确的顺序添加 Linux 命令，以便所需的软件按正确顺序安装。首先，更新 `apt` 包管理器并运行它。 |
| ⑦ | 在你的 Ubuntu 服务器上安装 PostgreSQL。 |
| ⑧ | 启动并启用 PostgreSQL 服务。 |
| ⑨ | 创建数据库和用户并授予权限。 |

```bash
jdoe@u22s1:~$ python -V
Python 3.10.12
jdoe@u22s1:~$ su -
Password: *******************
root@u22s1:~# pwd
/root
```

```bash
root@u22s1:~# mkdir ch12_ipam_dcim && cd ch12_ipam_dcim
root@u22s1:~/ch12_ipam_dcim# nano install_netbox.py
```

```python
import os
import subprocess
import time
# 记录开始时间
start_time = time.time()
```

```python
# 运行 shell 命令并打印其输出的函数
def run_command(command):
    try:
        result = subprocess.run(command, shell=True, stdout=subprocess.PIPE, stderr=subprocess.PIPE, text=True, check=True)
        output = result.stdout.strip()  # 获取命令输出
        print(output)
        print(f"命令执行成功: {command}")
        return output  # 返回输出
    except subprocess.CalledProcessError as e:
        print(f"执行命令时出错: {command}")
        print(f"错误详情: {e.stderr}")
        return None
    except Exception as e:
        print(f"发生错误: {e}")
        return None
```

```python
update_command = "sudo apt update"
run_command(update_command)
```

```python
install_postgresql_command = "sudo apt install -y postgresql"
run_command(install_postgresql_command)
```

```python
start_postgresql_command = "sudo systemctl start postgresql"
enable_postgresql_command = "sudo systemctl enable postgresql"
run_command(start_postgresql_command)
run_command(enable_postgresql_command)
```

```python
create_db_user_command = '''
sudo -u postgres psql -c "CREATE DATABASE netbox;"
sudo -u postgres psql -c "CREATE USER netbox WITH PASSWORD 'P0stgr3SQLP@ss!';"
sudo -u postgres psql -c "GRANT ALL PRIVILEGES ON DATABASE netbox TO netbox;"
'''
run_command(create_db_user_command)
```


| ⑩ | 安装 Redis。`install_redis_command = "sudo apt install -y redis-server"` `run_command(install_redis_command)` `# 5a. 启动 Redis 服务` `start_redis_command = "sudo service redis-server start"` `run_command(start_redis_command)` `# 5b. 启用 Redis 服务开机自启` `enable_redis_service_command = "sudo systemctl enable redis-server"` `run_command(enable_redis_service_command)` `# 5c. 检查 Redis 版本` `check_redis_version_command = "redis-server -v"` `run_command(check_redis_version_command)` |

| ⑪ | 安装 NetBox 依赖项。`install_dependencies_command = '''` `sudo apt install -y python3 python3-pip python3-venv python3-dev build-essential libxml2-dev libxslt1-dev libffi-dev libpq-dev libssl-dev zlib1g-dev` `'''` `run_command(install_dependencies_command)` |

| ⑫ | 创建 NetBox 目录并克隆仓库。`create_netbox_directory_command = "sudo mkdir -p /opt/netbox/"` `run_command(create_netbox_directory_command)` `# 7a. 将工作目录更改为 '/opt/netbox'` `os.chdir("/opt/netbox/")` `# 7b. 安装 Git` `install_git_command = "sudo apt install -y git"` `run_command(install_git_command)` `# 7c. 克隆 NetBox 仓库（最新版本）` `clone_netbox_command = "sudo git clone -b master --depth 1` [`https://github.com/netbox-community/netbox.git`](https://github.com/netbox-community/netbox.git) `."` `run_command(clone_netbox_command)` |

| ⑬ | 创建一个 NetBox 系统用户，并更改媒体目录的所有权，以便使用任何设备镜像。`create_netbox_user_command = "sudo adduser --system --group netbox"` `change_media_ownership_command = "sudo chown --recursive netbox /opt/netbox/netbox/media/"` `run_command(create_netbox_user_command)` `run_command(change_media_ownership_command)` |

| ⑭ | 更改目录，复制示例配置文件，然后修改它。`os.chdir("/opt/netbox/netbox/netbox/")` `copy_config_file_command = "sudo cp configuration_example.py configuration.py"` `run_command(copy_config_file_command)` |

| ⑮ | 使用 SQL 用户和密码更新 `configuration.py` 文件。`print("# 10a. 使用 SQL 用户和密码更新 configuration.py 文件。")` `# 定义 configuration.py 文件的路径` `config_file_path = '/opt/netbox/netbox/netbox/configuration.py'` `# 读取现有的 configuration.py 文件` `with open(config_file_path, 'r') as config_file:` `lines = config_file.readlines()` `# 更新 'USER' 和 'PASSWORD' 值（仅第一个实例）` `updated_lines = []` `user_updated = False` `password_updated = False` `for line in lines:` `if not user_updated and line.strip().startswith("'USER':"):` `updated_lines.append(f"    'USER': 'netbox',\n")` `user_updated = True` |

|   | `elif not password_updated and line.strip().startswith("'PASSWORD':"):` `updated_lines.append(f"    'PASSWORD': 'P0stgr3SQLP@ss!',\n")` `password_updated = True` `else:` `updated_lines.append(line)` `# 将更新后的行写回 configuration.py 文件` `with open(config_file_path, 'w') as config_file:` `config_file.writelines(updated_lines)` `# 使用 Python 生成密钥并将其附加到 configuration.py 文件` `print("# 10b. 正在生成密钥...")` `generate_secret_key_command = "python3 /opt/netbox/netbox/generate_secret_key.py"` `generated_secret_key = run_command(generate_secret_key_command)` `if generated_secret_key is not None:` `print("# 生成的密钥:", generated_secret_key)` `# 将 "SECRET_KEY = generated_secret_key" 附加到 configuration.py 文件末尾` `print("# 正在将 SECRET_KEY 附加到 configuration.py 文件...")` `# 替换为实际生成的密钥` `append_secret_key_command = f"sudo echo 'SECRET_KEY = \"{generated_secret_key}\"' >> /opt/netbox/netbox/netbox/configuration.py"` `run_command(append_secret_key_command)` |

| ⑯ | 将 `napalm` 附加到 `local_requirements.txt`。`append_napalm_command = "sudo sh -c \"echo 'napalm' >> /opt/netbox/local_requirements.txt\""` `run_command(append_napalm_command)` |

| ⑰ | 运行 `upgrade` 脚本。`run_upgrade_script_command = "sudo /opt/netbox/upgrade.sh"` `run_command(run_upgrade_script_command)` |

| ⑱ | 激活虚拟环境。`activate_venv_command = "source /opt/netbox/venv/bin/activate"` `subprocess.run(activate_venv_command, shell=True, text=True)` `change_dir = "cd /opt/netbox/netbox"` `subprocess.run(change_dir, shell=True, text=True)` |


| ⑲ | 定义创建超级用户的命令。`createsuperuser_command = "python3 manage.py createsuperuser"` `# 定义响应` `responses = {` `"Username (leave blank to use 'root'): ": "admin\n",` `"Email address: ": "admin@pynetauto.com\n",` `"Password: ": "admin\n",` `"Password (again): ": "admin\n",` `}` `try:` `# 运行命令并以交互方式提供响应` `process = subprocess.Popen(` `createsuperuser_command,` `stdin=subprocess.PIPE,` `stdout=subprocess.PIPE,` `stderr=subprocess.PIPE,` `text=True,` `shell=True,` `)` `for prompt, response in responses.items():` `response_str = f"{response}"` `process.stdin.write(response_str)` `process.stdin.flush()` |

|   | `stdout, stderr = process.communicate()` `if process.returncode == 0:` `print("超级用户创建成功。")` `else:` `print(f"创建超级用户时出错: {stderr}")` `except Exception as e:` `print(f"发生错误: {e}")` |

| ⑳ | 定义 `settings.py` 文件的路径。`settings_file_path = '/opt/netbox/netbox/netbox/settings.py'` |

| ![](img/563130_2_En_12_Figl_HTML.gif)带数字 21 的圆圈。 | 定义新的 `ALLOWED_HOSTS` 行。`new_allowed_hosts_line = "ALLOWED_HOSTS = ['*']\n"` `try:` `# 读取 settings.py 的现有内容` `with open(settings_file_path, 'r') as file:` `lines = file.readlines()` `updated_lines = []` `found_allowed_hosts = False` `print("#17. 遍历各行并更新 ALLOWED_HOSTS。")` `for line in lines:` `if line.strip().startswith('ALLOWED_HOSTS'):` `updated_lines.append(new_allowed_hosts_line)` `found_allowed_hosts = True` `else:` `updated_lines.append(line)` |

|   | `# 如果未找到 ALLOWED_HOSTS，则将其附加到文件末尾` `if not found_allowed_hosts:` `updated_lines.append(new_allowed_hosts_line)` `print("#18. 将修改后的内容写回 settings.py。")` `with open(settings_file_path, 'w') as file:` `file.writelines(updated_lines)` `print("ALLOWED_HOSTS 更新成功。")` `except Exception as e:` `print(f"发生错误: {e}")` |

| ![](img/563130_2_En_12_Figm_HTML.gif)带数字 22 的圆圈。 | 复制 `gunicorn.py` 文件。`copy_gunicorn_command = "sudo cp /opt/netbox/contrib/gunicorn.py /opt/netbox/gunicorn.py"` `try:` `# 复制 gunicorn.py 文件` `subprocess.run(copy_gunicorn_command, shell=True, text=True, check=True)` `print("gunicorn.py 文件复制成功。")` `except subprocess.CalledProcessError as e:` `print(f"复制 gunicorn.py 文件时出错: {e.stderr}")` `except Exception as e:` `print(f"发生错误: {e}")` |

| ![](img/563130_2_En_12_Fign_HTML.gif)带数字 23 的圆圈。 | 复制 `.service` 文件，然后重新加载 `systemd`，并 `启动` 和 `启用` NetBox 服务。`copy_service_files_command = "sudo cp -v /opt/netbox/contrib/*.service /etc/systemd/system/"` `reload_systemd_command = "sudo systemctl daemon-reload"` `start_netbox_command = "sudo systemctl start netbox netbox-rq"` `enable_netbox_command = "sudo systemctl enable netbox netbox-rq"` `try:` `# 复制 .service 文件` `subprocess.run(copy_service_files_command, shell=True, text=True, check=True)` `print("服务文件复制成功。")` `# 重新加载 systemd` `subprocess.run(reload_systemd_command, shell=True, text=True, check=True)` `print("Systemd 重新加载成功。")` `# 启动 NetBox 服务` `subprocess.run(start_netbox_command, shell=True, text=True, check=True)` `print("NetBox 服务启动成功。")` `# 启用 NetBox 服务开机自启` `subprocess.run(enable_netbox_command, shell=True, text=True, check=True)` `print("NetBox 服务启用成功。")` `except subprocess.CalledProcessError as e:` `print(f"错误: {e.stderr}")` `except Exception as e:` `print(f"发生错误: {e}")` |

| ![](img/563130_2_En_12_Figo_HTML.gif)带数字 24 的圆圈。 | 创建一个本地 SSL 证书，并使用提示的默认值定义 `openssl` 命令。`openssl_command = (` `"sudo openssl req -x509 -nodes -days 365 -newkey rsa:2048 "` `"-keyout /etc/ssl/private/netbox.key "` `"-out /etc/ssl/certs/netbox.crt"` `)` `# 创建一个响应字典，为提示提供默认值` `responses = {` `"Country Name (2 letter code) [AU]:": "\n",` `"State or Province Name (full name) [Some-State]:": "\n",` `"Locality Name (eg, city) []:": "\n",` `"Organization Name (eg, company) [Internet Widgets Pty Ltd]:": "\n",` `"Organizational Unit Name (eg, section) []:": "\n",` `"Common Name (e.g. server FQDN or YOUR name) []:": "\n",` `"Email Address []:": "\n",` `}` `try:` `# 运行 openssl 命令并以交互方式提供响应` `process = subprocess.Popen(` `openssl_command,` `stdin=subprocess.PIPE,` `stdout=subprocess.PIPE,` `stderr=subprocess.PIPE,` `text=True,` `shell=True,` `)` |


## 安装 Nginx

安装 Nginx 时，系统会提示你选择要重启的服务。选择 37. 以上都不是。

```python
install_nginx_command = "sudo apt install -y nginx"
try:
    # 运行安装 Nginx 的命令
    subprocess.run(install_nginx_command, shell=True, text=True, check=True)
    print("Nginx 安装成功。")
except subprocess.CalledProcessError as e:
    print(f"安装 Nginx 时出错: {e.stderr}")
except Exception as e:
    print(f"发生错误: {e}")
```

## 创建并配置 Nginx 站点文件

```python
nginx_config_content = '''
server {
    listen [::]:443 ssl ipv6only=off;
    # 将此更改为你的服务器名称
    server_name 192.168.127.20;
    ssl_certificate /etc/ssl/certs/netbox.crt;
    ssl_certificate_key /etc/ssl/private/netbox.key;
    client_max_body_size 25m;
    location /static/ {
        alias /opt/netbox/netbox/static/;
    }
    location / {
        proxy_pass http://127.0.0.1:8001;
        proxy_set_header X-Forwarded-Host $http_host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
server {
    # 将 HTTP 流量重定向到 HTTPS
    listen [::]:80 ipv6only=off;
    server_name _;
    return 301 https://$host$request_uri;
}
'''
# 创建并写入 Nginx 站点配置文件
nginx_config_path = '/etc/nginx/sites-available/netbox'
with open(nginx_config_path, 'w') as nginx_config_file:
    nginx_config_file.write(nginx_config_content)
# 打印成功消息
print("Nginx 站点配置创建成功。")
```

## 处理过时守护程序消息

如果你收到如图 12-11 所示的过时守护程序消息，请选择取消并继续。

![图 12-11 取消并忽略过时的守护程序消息](img/563130_2_En_12_Fig11_HTML.jpg)

## 删除默认站点并创建符号链接

```python
delete_default_nginx_site_command = "sudo rm /etc/nginx/sites-enabled/default"
create_symlink_command = "sudo ln -s /etc/nginx/sites-available/netbox /etc/nginx/sites-enabled/netbox"
# 删除默认站点并创建符号链接
run_command(delete_default_nginx_site_command)
run_command(create_symlink_command)
# 打印成功消息
print("默认 Nginx 站点已删除，符号链接创建成功。")
```

## 重启 Nginx 服务

```python
restart_nginx_command = "sudo systemctl restart nginx"
run_command(restart_nginx_command)
# 打印成功消息
print("Nginx 服务重启成功。")
```

## 打印脚本执行时间

最后，编写代码来打印运行安装脚本所经过的时间。

```python
# 记录结束时间
end_time = time.time()
# 计算经过的时间
elapsed_time = end_time - start_time
# 打印经过的时间
print(f"脚本执行时间: {elapsed_time} 秒")
```



### 完成脚本与执行

完成脚本后，再保存一次文件。现在可以执行脚本了。

```
root@u22s1:~/ch12_ipam_dcim# python3 install_netbox.py
```

你必须使用 `python3`。

```
#1. 更新 Linux 服务器。
Hit:1 http://au.archive.ubuntu.com/ubuntu jammy InRelease
Hit:2 http://au.archive.ubuntu.com/ubuntu jammy-updates InRelease
Hit:3 http://au.archive.ubuntu.com/ubuntu jammy-backports InRelease
Hit:4 http://au.archive.ubuntu.com/ubuntu jammy-security InRelease
Reading package lists...
Building dependency tree...
Reading state information...
133 packages can be upgraded. Run 'apt list --upgradable' to see them.
Command executed successfully: sudo apt update
```

```
#2. 安装 PostgreSQL。
Waiting for cache lock: Could not get lock /var/lib/dpkg/lock-frontend. It is held by process 3482 (unattended-upgr)...
Waiting for cache lock: Could not get lock /var/lib/dpkg/lock-frontend. It is held by process 3482 (unattended-upgr)...
```

*[...为简洁起见，省略了安装输出]*

```
systemctl restart user@1000.service
systemctl restart user@126.service
systemctl restart wpa_supplicant.service
No containers need to be restarted.
No user sessions are running outdated binaries.
No VM guests are running outdated hypervisor (qemu) binaries on this host.
Nginx installed successfully.
```

```
#23. 创建并配置 Nginx 站点文件。
Nginx site configuration created successfully.
```

```
#24. 删除 Nginx 默认站点并为新的活动文件创建符号链接。
Command executed successfully: sudo rm /etc/nginx/sites-enabled/default
Command executed successfully: sudo ln -s /etc/nginx/sites-available/netbox /etc/nginx/sites-enabled/netbox
Default Nginx site deleted and symlink created successfully.
```

```
#25. 重启 Nginx 服务。
Command executed successfully: sudo systemctl restart nginx
Nginx service restarted successfully.
Script execution time: 443.284708738327 seconds # 大约 7.5 分钟完成安装
```

### 激活虚拟环境与创建超级用户

这是极其重要的一步。你必须激活虚拟环境，将工作目录更改为 `/opt/netbox/netbox`，并创建一个密码为 (`admin/admin`) 的超级用户。然后你将退出 NetBox 虚拟环境。

Ctrl+D 将完全注销你的 SSH 会话。

```
root@u22s1:~# logout
```

```
jdoe@u22s1:~$ # 你需要注销 root 用户，然后以 jdoe 用户身份重新登录。
jdoe@u22s1:~$ source /opt/netbox/venv/bin/activate
(venv) jdoe@u22s1:~$ cd /opt/netbox/netbox
(venv) jdoe@u22s1:/opt/netbox/netbox$ python3 manage.py createsuperuser
Username (leave blank to use 'jdoe'): admin
Email address: admin@pynetauto.local
Password: admin
Password (again): admin
Superuser created successfully.
(venv) root@u22s1:/opt/netbox/netbox# # 使用 Ctrl+D 退出虚拟环境
logout
```

### 登录 NetBox

你已成功安装 NetBox。此演示安装的版本是 v3.6.6（发布日期：2023 年 11 月 29 日）。打开 NetBox 并选择“高级”。然后选择“继续前往 192.168.127.20（不安全）”（见图 12-12）。

NetBox URL：`https://192.168.127.20/`

![图 12-12 在 Chrome 中打开 NetBox](img/563130_2_En_12_Fig12_HTML.jpg)

点击右上角的“登录”按钮（见图 12-13）。

![图 12-13 点击“登录”按钮](img/563130_2_En_12_Fig13_HTML.jpg)

输入管理员名称和密码。为了简化初始登录，使用 `admin/admin`（见图 12-14）。

![图 12-14 使用管理员用户名和密码登录](img/563130_2_En_12_Fig14_HTML.jpg)

登录后，NetBox 的第一个页面应如图 12-15 所示。

![图 12-15 首次登录后的屏幕](img/563130_2_En_12_Fig15_HTML.jpg)



| ![](img/563130_2_En_12_Figab_HTML.gif)带数字 37 的圆圈。 | 从左侧菜单中选择“管理” ➤ “API 令牌”，并创建一个新的 API 令牌以进行一些 API 练习（见图 12-16）。![](img/563130_2_En_12_Fig16_HTML.jpg)NetBox 窗口的屏幕截图，左侧窗格中在“管理”选项下选择了“API 令牌”。右侧窗格标题为“添加新令牌”，列出了需要填写的空白框，包括“用户”、“密钥”、“到期日期”、“描述”、“允许的 IP”，以及“创建”、“创建并添加另一个”和“取消”按钮。图 12-16 转到“管理”并选择“API 令牌”。然后选择“+添加”以添加新的 API 令牌 |
| --- | --- |
| ![](img/563130_2_En_12_Figac_HTML.gif)带数字 38 的圆圈。 | 在页面底部，点击“REST API 文档”按钮（见图 12-17）以导航到 REST API 文档页面。![](img/563130_2_En_12_Fig17_HTML.jpg)水平菜单栏的屏幕截图，列出了多个图标，其中“REST API 文档”按钮被高亮显示。图 12-17 点击“REST API 文档”按钮 |
| ![](img/563130_2_En_12_Figad_HTML.gif)带数字 39 的圆圈。 | 现在，在从 YouTube 学习 NetBox 视频之前，先检查 NetBox REST API 页面（见图 12-18）。![](img/563130_2_En_12_Fig18_HTML.jpg)NetBox REST API 窗口的屏幕截图，选择“NetBox”作为服务器，右侧是“授权”按钮。下方是一个列表，列出了“电路”，并带有以下前缀：GET、POST、PUT、PATCH 和 DELETE。图 12-18 学习如何使用 NetBox REST API |
| ![](img/563130_2_En_12_Figae_HTML.gif)带数字 40 的圆圈。 | 从以下页面下载 Postman 并安装，为 NetBox 和 API 课程做好准备。URL：[`https://www.postman.com/`](https://www.postman.com/) |
| ![](img/563130_2_En_12_Figaf_HTML.gif)带数字 41 的圆圈。 | 观看 YouTube 上的 NetBox Zero to Hero 视频，以掌握如何使用 NetBox。频道链接：[`https://www.youtube.com/@NetBoxLabs`](https://www.youtube.com/@NetBoxLabs)NetBox Zero to Hero 视频系列：[`https://www.youtube.com/watch?v=zT82jOUCcW4&list=PL7sEPiUbBLo_iTds-NV-9Tu05Gg2Aj8N7`](https://www.youtube.com/watch?v=zT82jOUCcW4&list=PL7sEPiUbBLo_iTds-NV-9Tu05Gg2Aj8N7) |

本附加章节专注于安装 DigitalOcean 提供的一款用于管理 IP 地址和数据中心基础设施（IPAM/DCIM）的开源工具。该工具的核心采用 Python 代码编写，并利用了 Django Web 框架。我决定引导你通过手动和 Python 脚本两种方式来安装 NetBox，这主要基于三个关键原因。首先，掌握手动和自动化工作对于在你的领域保持竞争力至关重要。通常，具有软件背景的程序员缺乏动手经验，这会导致误解，进而产生不准确的代码。这就是为什么我相信，编写代码和开发网络自动化脚本的网络工程师，能够比不熟悉网络和安全设备的软件工程师取得远为优越的结果。其次，如果你所在的工作场所没有 IPAM/DCIM 服务器，安装一个将有助于你为团队的能力贡献宝贵的资源。目前仍有许多团队在使用 Excel 电子表格和 Google Sheets 进行管理。最后，这种实践经验能让你通过学习 NetBox 和你的网络设备来掌握 REST API。你将在一个熟悉的环境中舒适地学习 REST API，从而促进更顺畅的学习过程。祝贺每一位读到最后一章这一页的人。坚持下去，努力提升你的 IT 技能。在 IT 世界里，只要你保持技术性，学习之旅就必须继续。

## 总结

在这最后一章中，你已掌握了部署 NetBox 的基础步骤——NetBox 是一个基于 Python 并使用 Django Web 框架构建的全方位 IPAM 和 DCIM 工具。你的旅程始于了解 NetBox 的重要性及其定义性特征，同时澄清了一些误解。你深入探讨了关键的服务器规格、依赖关系以及实现 NetBox 无缝运行所必需的关键功能。本章强调了 NetBox 中关键的“站点”概念，并探讨了其高级 IP 地址管理能力。此外，你还涉足了将 NetBox 转变为多租户 IPAM 的过程，并通过 Python 脚本揭开了在 Ubuntu 22.04 LTS 上手动和自动安装 NetBox 3.6 的神秘面纱。本章作为一份详尽的路线图，使你能够熟练地在 Ubuntu 系统上理解、配置和部署 NetBox，从而提升网络管理能力。通过利用你精心构建的工具，本章为后续全面掌握 REST API 概念奠定了基础。

编码、编写代码或与代码打交道，与配置或排查路由器、交换机或防火墙的故障有着根本不同的体验。它需要一种独特的思维方式——更高层次的想象力和更集中的注意力。要成为一名熟练的程序员，你必须掌握编码技能，并将你的通用知识应用于编程任务。虽然 IT 技术人员习惯于阅读技术书籍，但编程的成功取决于通过探索多样化的文学和艺术作品来拓展你的想象力。我希望你迄今为止的首次 Python 网络自动化之旅是愉快的，并且你渴望继续你的学习旅程。你在这本书中已经涉猎了相当多的内容，但总有提升的空间。精通任何事物都需要时间和努力。掌握 Python 编程不会一蹴而就；这是一段需要奉献和毅力的旅程。正如约瑟夫·M·马歇尔所言：“生命是一个循环。一段旅程的结束意味着另一段旅程的开始。”是时候在这些书页中道别了，只留下最后一个故事时间供你闲暇时阅读。祝你在 Python 编码和未来的职业生涯中好运！

## 故事时间 4：开启 Python 编程奥德赛：网络自动化与职业进阶之旅

对于许多渴望提升职业生涯的人来说，学习一门新的编程语言可能是一个令人生畏的飞跃。这就像踏上一段通往未知的、未经探索的旅程，充满了兴奋和忧虑。虽然许多技术布道者鼓励拥抱一门编程语言并投身编码，常常吹捧 Python 是适用于所有人的通用语言，但我礼貌但强烈地不同意。编程并非适合所有人的技能。它需要一种独特的思维方式，融合了分析性思维、创造力和解决问题的能力。然而，对于那些长时间沉浸在电脑前的人来说，掌握像 Python 这样的高级语言可以在他们的专业领域创造奇迹。它打开了通往无限可能世界的大门，提高了生产力，简化了任务，并实现了流程自动化。对于从事 IT 服务或基础设施支持的人来说，几乎没有理由不去探索 Python 编码。它已成为 IT 武器库中不可或缺的工具，使 IT 工程师能够以更高的效率和精度管理复杂的基础设施。尽管 Python 以易于学习著称，但对于达到一定熟练程度之后会发生什么，却并未给予足够的关注。

就像任何其他编程语言一样，Python 的卓越性取决于代码背后的人。力量并非源于语言本身，而在于程序员有效运用它的能力。学习一门语言不应标志着旅程的结束，而应标志着一段没有明确终点的持续奥德赛的开始。这是一个持续学习、寻找机会应用新获得的技能、并不断磨练自己编码能力的过程。而且没有捷径可走，你必须通过艰苦的方式学习它。在编程世界里，程序员的地点和薪资水平可能各不相同，但竞技场是平等的。衡量程序员真正价值的标准在于他们编写优雅、高效且可扩展代码的能力，而无关外部因素。这是一个精英统治的领域，才华和奉献精神至高无上，使世界各地的程序员能够通过创新的解决方案塑造未来并改善生活。

本书旨在为新手和经验丰富的网络工程师创建一本实践性的 Python 网络自动化指南。它旨在涵盖从零开始构建基础设施以及开发用于高效网络管理的实用应用程序所必需的、关键的 IT 管理技能。通过动手练习和真实场景，我努力使读者具备驾驭不断发展的网络自动化领域的知识和技能。我希望你已经对各种技术有了全面的理解，为精通企业网络管理奠定了坚实的基础。无论你是一位寻求扩展技能组合的经验丰富的工程师，还是一位刚刚踏上 IT 职业生涯之旅的新手，我相信本书为你进入 Python 网络自动化的世界提供了宝贵的垫脚石。祝贺每一位在完成最后一个实验后达到这一点的读者。通过这本书，你已经取得了巨大的成就，现在已准备好将你的职业生涯提升到下一个水平。拥抱前方的挑战，继续学习和成长，让 Python 成为你革新网络管理世界的工具。


索引 A aaa 配置 抽象 `add_lo_ospf1.py` `add_vlans_for_loop.py` `add_vlans_for_range.py` `add_vlans_single.py` `add_vlans_while_loop.py` AES 类型密钥交换方法 代理（客户端） 代理 AI 伦理与问责 AI 驱动的助手 Ansible AAP 控制器 网络自动化 网络配置管理 主要优势 编程语言 Red Hat `virtualenv` `virtualenv` 安装 参见 `virtualenv` 安装，Ansible YAML YAML 文件，端点自动化 Ansible 自动化平台（AAP） `ansible_venv` Ansible `virtualenv` 实验室 API 文档 按钮 应用程序编程接口（API） ASN.1（抽象语法记法一） 认证方法 AWS Lambda AWX Azure 函数 B `~/.bashrc` 命令 `/.bashrc` 文件 `.bashrc` 文件 Bing AI 字节 免费 C `c8kv01` `c8kv01` 和 `c8kv02` `c8kv01` 调试 `c8kv02` `c8kv02` 调试 `c8000v` 平台 Cacti 资本支出（CAPEX） `cast()` 函数 `ch11_r1_cf1.py` `ch11_upgrade_ios` ChatGPT `check_flash1.py` 脚本 Checkmk `check_port()` 函数 `check_rsa_key_entries.py` 杞人忧天者 `chmod` 命令 `chmod +x` 命令 `chrony.conf` 文件 `chronyd` 服务 Cisco 2621XM/2651XM 路由器 Cisco `c8000v` 路由器 Cisco Catalyst 8000v IOS XE 软件版本 虚拟机 VMware Workstation 17 Pro Cisco CML 镜像集成，GNS3 Cisco CML 集成，Python 网络自动化 Cisco CML L2 镜像集成，GNS3 Cisco CML L2 交换机安装，GNS3 添加模板弹出窗口 设备，服务器 设备窗口弹出 Cisco IOSvL2 交换机 创建和操作虚拟交换实验室 关键工具 新模板 `pynetauto-lab` 拓扑 Qemu 设置 所需文件 服务器 运行 `show version` 命令，SW1 交换机图标 SW1 使用 Cisco CML L3 镜像安装，GNS3 设备 服务器选择 Cisco IOSv（自定义） `cisco-iosv` 文件 `cisco-iosv` GNS3 设备文件 CML L3 镜像 错误 CML 路由器 完成消息 自定义镜像文件 删除 CML 模板 GNU GRUB 版本 2.00 导入设备 安装 Cisco IOSv + 新模板方法 `ping` 测试，L3 路由器 `pynetauto-lab` 项目 服务器 摘要窗口 拓扑摘要窗口 `pynetauto-lab` 拓扑 Qemu 设置 选择 R2，`pynetauto-lab` 拓扑 所需文件 路由器图标 使用 Cisco 设备 MIB Cisco 设备 MIB SNMP 代理 参见 SNMP 代理，Cisco 设备 SSH 版本 1.99 Cisco 设备的闪存 `c8kv01` 和 `c8kv02` 命令验证和比较 MD5 创建 `debug ip scp` 从 `c8kv01` 删除 Dev-File-Only IOS 文件 `dir` 或 `show flash` GigabitEthernet1 IOS 上传脚本 MD5 值 关键任务网络 重新运行 Python 脚本 `python upload_ios3_parallel.py` `u22s1` 和安全设备 验证命令 验证 `IOS_file` 命令 Cisco 功能导航器 Cisco IOS（IOS/IOS XE/IOS-XR） Cisco IOS 升级 Cisco 路由器 Cisco TAC 建议 企业网络设备 零信任安全 Cisco IOS 升级 应用程序 Cisco IOS 升级 Cisco IOS-XE 升级 应用程序 应用程序开发 备份 接口状态 路由表 运行配置 Cisco 路由器 编码效率和所有权 预检和 `post-check` 命令 CSV 文件 参见 CSV 文件 开发阶段 企业网络 闪存大小 GitHub IaC 原则 登录凭据 MD5 值 关键任务设备 网络连接 网络供应商 新 IOS MD5 值 在 Cisco 设备的闪存上 路径 预检工具 重新加载设备 套接字验证 停止/重新加载路由器 `u22s1` Python 服务器 用户输入收集器 Cisco Modeling Labs–Personal (CML) Cisco 学习网络商店 Cisco 专有软件 基于订阅的 CML Cisco Prime Infrastructure 管理平台 Cisco 路由器 闪存大小 SCP SCP 文件传输 Cisco 的方法 Cisco Secure ACS Cisco TAC C 语言 时钟命令 云计算 云服务 CML 实验室拓扑 添加 sw2 和 r3 最终拓扑 IP 地址 网络设备 `pynetauto-lab` GNS3 项目 R1 R2 的配置 r3 服务器 摘要 sw1 配置 拓扑摘要 CML L2 镜像集成 CML L2 交换机镜像 CML L3 镜像集成 CML L3 路由器，`ping` 测试输出，本地网络 R2 程序员练习 命令行界面（CLI） 命令行方法 常见漏洞和暴露（CVE） `config_aaa_all.py` `config_rsa_telnet.py` 文件 配置信息（CI） 配置项（CI） 配置验证测试 连接验证工具 控制台连接 `construct_object_types` 函数 容器 `copy running-config tftp/ftp` 核心/骨干交换机 CPU 利用率 启用 API 的 SMS `debug all` Gauge32 数字 监控脚本 OID ID 过载 实验室拓扑 Python 应用程序和调度 REST API SMS 消息工具 R2 脚本 一条 SMS 消息 无响应设备 触发 SMS 消息 cron Linux Python 网络 `cron.log` 文件 `crontab` 另请参见 Ubuntu LTS 任务调度器（`crontab`） `crontab-e` 命令 `crontab-l` 命令 CSV 文件 MD5 值 新 IOS 名称 自定义开发的企业 剪切粘贴方法 CVE 条目 D 数据中心基础设施管理（DCIM） `deactivate` 命令 `debug ip scp` `.decode(‘encoding_type’)` 方法 解码 部署方法 `device_info.csv` `device_list` `device_list_netmiko` 设备类 `devices_info.csv` `device_uptime_graph.py` `diffie-hellman-group1-sha1` SSH 算法 Diffie-Hellman 密钥交换 `difflib` 库 `dir` 命令 Django Python 框架 Django Web 框架 `dnf` Docker 优势 CAPEX 容器 CPU 利用率 参见 CPU 利用率 财务影响 Hub 充当 Kubernetes OPEX 资源节约型工具 沙盒环境 Sendmail 电子邮件通知 Sendmail 实验室 参见 Sendmail Docker 实验室 Sendmail Python 实验室 Twilio 参见 Twilio 虚拟机 Docker 宣称 Docker Compose Docker Engine Docker Hub Docker 镜像 `docker pull` 命令 E 边缘路由器 `email.mime.text` 封装 `.encode (‘encoding_type’)` 方法 编码 端到端 IOS 升级应用程序 最终用户许可协议 企业级网络设备配置备份解决方案 企业网络设备供应商 企业网络环境 企业网络 外部 Python 模块 F `f38s1` 服务器 Fedora 38 Fedora 任务调度器（`crond`） `chmod +x` 命令 `cron.log` 文件 `/etc/crontab` `f38s1` IP 地址 Python 脚本 shell 命令/Python 脚本 `systemctl status crond` 命令 *对比* Ubuntu 的 `crontab` 用户友好 `fetch` 函数 文件完整性验证 FileZilla 贴切类比 闪存 闪存大小，在 Cisco 路由器上 流程控制和用户输入管理 缺陷 `getpass` 模块 迭代过程 最优建议 Python 应用程序 正则表达式 脚本收集两组 网络管理员 ID 和密码 `while` 循环 `yes_or_no1.py` `for` 循环 `fping` FTP/SFTP/TFTP 服务器 G Gauge32 数字 Genie `genie parse` 命令 `get_credentials()` 行 获取凭据 `get_cred3.py` `get()` 函数 `getpass` GigabitEthernet1 `git clone` 命令 GitHub GitHub 站点 GNS3 Cisco CML 镜像集成 Cisco CML L2 镜像集成 Cisco CML L2 交换机安装 参见 Cisco CML L2 交换机安装，GNS3 Cisco CML L3 镜像安装 参见 Cisco CML L3 镜像安装，GNS3 Cisco CML L3 镜像集成 市场 Cisco IOSv2 设备图标 IOSv 设备图标 Python 网络自动化 GNS3 网络设备 GNS3 项目 删除冗余项目 复制桌面图标 增加 RAM，GNS3 虚拟机 `netmiko` 实验室 1 `netmiko` 库 网络设备，已关机 新项目 打开项目，磁盘 项目导出方法，克隆复制，`pynetauto-lab` 文件夹 `pynetauto-devops` 项目 `save_config.py` 脚本 保存项目 vRouter GNS3 拓扑 Google Cloud Functions Google Sheets Grafana 图形用户界面（GUI） H `hello-world` 命令 `/home/jdoe/ch2_telnet` 目录 人类网络工程师 虚拟机监控程序 运行 I Icinga ICMP 和 NMAP 工具 ICMP 应用程序 ICMP（`ping`） ICMP 测试 `if-else` 语句 基础设施即代码（IaC） 基础设施管理 继承 在 VMware Workstation 17 上安装 Catalyst 8000v `c8kv01` `c8kv01` 和 `c8kv02` 虚拟路由器 `c8kv02` 完成过程 部署选项设置 开发阶段 文件选择 接口 IOS 升级应用程序开发 网络适配器配置 PuTTY 安全警报 PuTTY SSH 客户端 RSA 密钥，安全密钥交换 设置选项 快照 `u22s1` 服务器 虚拟路由器 交互方法 互联网控制消息协议（ICMP） 互联网操作系统（IOS） IOS MD5 值，Cisco 设备的闪存 IOS 名称和 MD5 值 IOS 升级任务分解 IOSv IOS 验证 IOSv L2 交换机 IOS（XE/XR） `ip_addresses.txt` IP 地址管理（IPAM） `ip address show` 命令 ITIL 驱动的组织 ITIL 流程 J JavaScript 对象表示法（JSON） `jdoe` `jdoe` 用户 Jeremy Stretch 开发了 NetBox JSON 数据 `json.dumps()` 方法 JSON 格式数据 跳板机 K 关键绩效指标 `known_hosts` 文件 Kubernetes L 实验 实验前任务，删除 VPCS 添加交换机 配置 扩展 `ping`/`traceroute` 请求 Google DNS R2，`ping` IP 安全性较低的应用程序 LibreNMS 链路抖动 Linux 命令行界面（CLI） Linux `cp` 命令 Linux cron Linux NTP 服务器 Linux 调度器，cron 示例 Fedora 任务调度器 参见 Fedora 任务调度器（`crond`） 作业定义 作业定义，示例 现成的任务调度器 Python 应用程序（脚本） Python 脚本 Ubuntu LTS 任务调度器 参见 Ubuntu LTS 任务调度器（`crontab`） Wikipedia Linux 服务器 Linux Shell Linux 到 CML 路由器/交换机 SSH 密钥交换 登录凭据 前瞻方法 循环 `ls ansible_venv/bin/ansible*` M 托管服务提供商（MSP） 管理信息库（MIB） 匹配 kex（密钥交换）算法 `matplotlib` MD5 `md5sum` Linux `md5_validate2.py` MD5 值 CSV 文件 服务器上的 IOS 目录创建 `device_info.csv` 双重检查 `for` 循环 `if-else` 语句 `md5sum filename` `os.path` 和 `hashlib` 模块 运行脚本 SCP 文件夹 TFTP/FTP 服务器 `tool4_md5_linux` 目录 上传 用户提供的 MFA 在 Gmail 账户上 应用密码 首页 `netstat–tuna` `pynetauto_ubuntu20` `sendmailconfig` Sendmail 安装 已发送文件夹 登录 SMTP 服务器 基于 Microsoft Windows 的 NTP 服务器 关键任务网络 `mkdir` 模块化方法 多云环境 多因素认证（MFA） `mygenie` 目录 N Nagios NAPALM NetBox `ALLOWED_HOSTS` 行 在 Chrome 上 概念 核心仪表板 DC 机架图 依赖关系 Digital Ocean 的首页 目录 特性 函数和组件 安装 安装过程 IPAM 登录页面 MSP MSP 建模 NetBox，IP 地址属性 PostgreSQL 版本 11 REST API 概念 服务文件 服务 `settings.py` 文件 版本 `vversion` 3.6.3 NetBox REST API `netmiko` 应用程序 字典 字典格式 导入模块 安装 库 Python 库 脚本 超时异常 `netmiko` 友好的字典 `netmiko` 实验室 1 `netmiko` 实验室 2 脚本 `netmiko` 的 `SCPConn` 文件传输方法 SSH `netmiko` 实验室 3 数据 模块 `difflib` 库 现代替代方案 NAPALM 库 Notepad++，比较 实际应用 GitHub 仓库 `.xhtml` 文件 `netmiko_compare_config.py` 端口扫描工具 `python` 命令 `python netmiko_compare_config.py` WinSCP/FileZilla `u22s1` Python 服务器 `netmiko` `session_log` `net-snmp-utils` 网络自动化 网络自动化工程师 网络自动化工程 `NetworkAutomation-1` 服务器 网络配置管理器（NCM） 网络连接 网络 DevOps 工程师 网络设备供应商 网络中断 网络时间协议（NTP） 下一代包管理 Nginx NMAP 端口 Nornir NTP 关联和同步 NTP 问题 NTP 服务器 O 对象 对象标识符（OID） 面向对象编程（OOP） 抽象 类 封装 企业网络 继承 语言 对象 多态性 路由器和交换机 理论 Observium `-oHostkeyAlgorithms=ssh-rsa -oKexAlgorithms=+` 命令 OOP，网络类创建 层次类构建 `oop_task1.py` Python 解释器 Python 脚本输出 路由器和交换机类 `show()` 方法 打开 HTML 文件 开源任务调度器 运营支出（OPEX） 操作系统补丁 带外（OOB） P Paessler PRTG 网络监控器 Pandas `pandas` 模块 `paramiko` 库 `pip` 命令 运行并导入库 Python `paramiko` 库 补丁管理 PC 硬件资源 PEP 8 约定 PEP 8 风格指南 `ping` `ping_4_socket.py` `ping_5_pythonic.py` `ping_5_socket_pythonic.py` `ping_6_modular` `ping_6_modular.py` Ping 方法 1-os Ping 方法 2，`subprocess` Ping 方法 3，`ping3` Ping 方法 4，`pythonping` Ping 方法 5，`scapy` `ping` 测试，CML L2 交换机 Gi0/0，SW1 PC1，`ip dhcp` 命令 实验 R1 保存配置 SW1 Tcl shell（`tclsh`） `tclsh` 剪切粘贴命令 `tclsh` `ping` 命令输出 `pip` 命令 `pip3` 命令 Pipenv Django/Flask 库 环境隔离，有效的依赖管理 一站式，虚拟环境创建/依赖管理 包和环境管理解决方案，Python 项目 项目特定依赖项 Python 生态系统 `Pipfile` 平台即服务（PAAS）软件 轮询方法 多态性 端口扫描工具 `post_check2.py` PostgreSQL 事后报告（PIR） 重新加载后配置验证 备份文件 `difflib` 库 `for` 循环 HTML 文件 `ls-lh 192*` 端口 22 `post-check` 应用程序 预重新加载 `show` 文件 套接字应用程序 SSH `u22s1` VMware Workstation 升级后检查 开机自检（POST）过程 预检工具 `aaa` 配置 `async` 或 `async_task` `c8kv01` 和 `c8kv02` 并行测试 IOS 上传 `c8kv01` 和 `c8kv02` 顺序测试 `config_aaa_all.py` `config_aaa.py` 文件 调试控制台 IOS 文件大小 `jdoe` 用户 `netmiko` 脚本 `netmiko` 的 `SCPConn` 文件传输方法 并行文件上传 `print()` 函数 Python 脚本 Python 的原生线程 Python 的 `threading` 模块 递归复制 路由器的闪存 SCP 调试 TACACS 服务器和测试阶段 `u22s1` 服务器 `upload_ios1.py` 文件 `upload_ios1.py` Python 文件 `upload_ios1.py` 脚本 `upload_ios1.py` *对比* `upload_ios2_parallel.py` WinSCP 工作目录 `print()` 函数 Python 的 `print` 语句 概念验证（PoC） 协议数据单元（PDU） PRTG 网络监控器 `pwd` 命令 pyATS（Genie） `deactivate` 命令 `genie parse` 命令 `git clone` 命令 `matplotlib` 库 `mygenie` 目录 `mygenie` 和 `cd` `pandas` 模块 `pyats run job` 命令 `show cdp neighbor` 命令 `show clock` 命令 `testbed.yml` 文件，`nano` 文本编辑器 pyATS（Genie） Cisco 设备 网络自动化 Cisco DevNet 团队 Cisco 的 DevNet 自动化环境 Cisco Systems 将正常运行时间信息转换为条形图 数据收集 设备聚焦自动化 设备编排和简化网络管理 设备 设备的正常运行时间 文档 特性 主机 PC 安装库，Excel 库 NAPALM 网络自动化 网络探测和信息收集工具 输出数据类型 安装 `pandas` 库 创建 `testbed.yml` 文件 WinSCP YAML testbed JSON 文件，设备连接/认证 zip 特性 `pyats run job` 命令 `pynetauto-lab` GNS3 项目 IP 地址 主逻辑拓扑 项目 项目拓扑 拓扑 `pynetauto_ubuntu20` `pysnmp` `python3 ping_2.py` Python 应用程序 基于 Python 的工具 Python 代码 Python 代码片段/模块 Python 编码 Python 命令 Python 文件 Python 风格方法 Python 集成开发环境（IDE） Python 循环 Python 精通 应用程序 自动化 服务器命令 `get_cred3.py` IOS 升级应用程序 IOS 升级实验室 `md5_validate3.py` 网络自动化 OOP 类 正则表达式 ROMMON 模式和 Scratch 软件产品 `upgrade_c8000v.py` `upgrade_c8000v.py` 文件 Python 模块 Python 网络自动化 Ansible Cisco CML 集成 GNS3 主逻辑拓扑 网络工程师的接口 开源和专有软件 问题解决方法 简化网络工程任务 Python 网络编程 Python 包索引（PyPL） `python ping_6_modular.py` Python 脚本的本质 Python 脚本 Python 的原生线程 Python SNMP 代码 运行 SNMP 查询，接口描述 SNMP 实验室 源代码 Python SNMP 库 Python SSH 库 Python 独立应用程序 Python 的 `telnetlib` Python 的 `threading` 模块 `python telnet_lab2_check.py` 命令 Python Telnet 脚本 Python 工具 `python upgrade_c8000v_bt4.py` `python upgrade_c8000v_bt8.py` `python-V` 命令 Python `virtualenv` Ansible 参见 Ansible pyATS Python Web 框架 Q `quicksnmp_v3_get_bulk_auto.py` R RAA 密钥指纹 随机存取存储器（RAM） `re` 模块 可达 IP 地址 `reachable_ips` `read_info7.py` Red Hat 的 Ansible 工具 正则表达式 正则表达式模式 `^end` 重新加载设备 `reload_yes_no1.py` `reload_yes_no2.py` `reload_yes_no2.py` 脚本 资源节约型工具 REST API SMS 消息工具 退货授权（RMA） 路由器故障模拟，P1 网络恢复 GNS3 GNS3 拓扑 新路由器 已开机 OOB R2 R2 的 GigabitEthernet 0/0 接口 `rCisco CML` 路由器 路由器更换，故障 IP 服务 路由器 路由器启动 `startup-config` 命令 Tcl shell 脚本 TFTP 服务器 路由器 IOS 升级实验室准备 Cisco Catalyst 8000v Cisco IOS XE 软件 IOS/IOSvL3 镜像 虚拟化 Cisco 路由器和交换机 路由器的闪存 路由协议 路由表 `rpm-q cronie` 命令 RSA 密钥指纹 R2 `run_change_boot_var()` 运行配置备份 S 沙盒环境 SCP 调试 SCP 协议 脚本 安全复制协议（SCP）文件传输 安全外壳（SSH） Cisco 设备 基于云的解决方案 物理交换机 Linux 服务器 Python 网络 远程企业设备管理 安全演进 自学 Sendmail Docker 实验室 账户注册 组件 容器化概念 容器 开发，交付，随处运行 `docker–version` 命令 `enable` 命令 功能 `hello-world` 命令 安装 操作 PAAS 软件 包 自包含单元 自学 `sudo` 命令 测试驱动 Docker 拓扑 Ubuntu 或 Fedora 服务器 Sendmail 电子邮件通知 连接性 Docker 环境 企业网络 IT 企业工单 ITSM 系统 链路抖动监控和补充电子邮件脚本 `monitoring_logs.txt` `monitor_sw1.py` 新目录 端口 22 重新附加到 Docker 实例 已发送文件夹 `smtplib` Python 模块文件 SNMP 监控 套接字检查脚本 垃圾邮件文件夹 SW1 的控制台 系统监控 24/7 服务台团队 Sendmail Python 实验室 使用 Docker 安全性较低的应用程序 MFA 预安装的 Python 的 `smtplib` 库 SMTP 流量 Yahoo 服务器-客户端模型 无服务器应用程序 无服务器平台 面向服务的架构 S/FTP 服务器 `show` 命令 `show cdp neighbor` 命令 `show clock` `show dir` 输出 `show ip ospf neighbor` 命令 `show ip ssh` 命令 `show version` 命令 `show vlan` 命令 简单网关监控协议（SGMP） 简单网络管理协议（SNMP） 代理 应用协议，TCP/IP 协议栈 基于云的监控系统 关键网络和系统基础设施 设备监控 企业网络 特性，版本 历史 消息 消息类型 MIB OID 轮询 *对比* 陷阱（事件报告）方法 Python Python 应用程序，网络自动化 只读社区字符串 读写社区字符串 SMI 标准操作 同步 *对比* 异步通信，SNMP 陷阱 Syslog 和 API 比较 系统监控 类型 工具和 Python 集成 陷阱社区字符串 版本 单一 Telnet 接口 站点可靠性工程师（SRE） `smtplib` 模块 `smtplib` 库 SNMP 代理，Cisco 设备 `else` 条件 网络测试能力，安装 `fping` `precheck_tool.py`，`nano` 文本编辑器 R1 R2 配置 r3 r3，SNMP 用户信息 脚本 `show clock` 命令，`test_ssh3.py` 写入内存 `show snmp user` 命令 `snmp_config.py` 用户和组配置 `snmpd` 服务 `snmpget` 命令 SNMP 实验室 源代码 `cast()` 函数 `construct_object_types` 函数 `fetch` 函数 `get()` SNMPv3 SNMPv3 Python 代码 参见 SNMPv3 Python 代码 SNMP 管理器（服务器） SNMP 监控 SNMP 陷阱方法 异步模式 同步模式 SNMPv2 SNMPv2c SNMPv3 CML 网络设备 Python 脚本 SNMP 代理，Cisco 设备 参见 SNMP 代理，Cisco 设备 SNMP 认证 `SNMPwalk`，Linux 服务器 参见 `SNMPwalk`，Linux 服务器 技术挑战 SNMPv3 Python 代码 `pysnmp` 库 `pysnmp` 版本 4.4.12 `quicksnmp.py` `quicksnmp_v3.py` `SNMPUser1` SNMP 用户数据 SNMPv3 查询 `getCmd` 函数 MIB OID `pysnmp` SNMP 库 SNMP 服务器，Fedora 配置 安装 `SNMPwalk`，Linux 服务器 `SNMPwalk` `snmpwalk` 命令 `snmpwalk` 脚本 `SNMPwalk`，Linux 服务器 `ifAdminStatus.1` `ifOperStatus` MIB 信息 OID OID 信息，vIOS `rmon` OID `snmpget` 命令 `snmpget` 命令查询 `snmpwalk` 命令 `sysName.0` 或 `sysName` `socket.AF_INET` 套接字应用程序 `socket.close()` 套接字验证 软件定义环境 软件驱动网络设备 SolarWinds SolarWinds 网络性能监视器 “别人的计算机”概念 源代码 SRE 工程师 `ssh` 命令 SSH 1.99 SSH 2.0 SSH 配置文件 SSH 控制台 `sshd_config` 文件 SSH 密钥交换方法 `~/.ssh/known_hosts` 文件 `ssh-l user_name IP_address` 命令 SSH `netmiko` 实验室 1 IOS（`.bin`）文件 `Delete_me` 文件 `Delete_me_2.bin` 文件 设备 直接控制台交互 磁盘格式化 `fping`/`ping` R2 输入语句和 `getpass` 函数 IOS 升级 JSON 格式 `mkdir flash/directory_name` `netmiko_delete_me.py` Python 解释器 R2 目录 结构化信息 Tcl shell Tcl shell 命令 SSH `netmiko` 实验室 2 代码验证 设备 `nano netmiko_disable_telnet.py` `netmiko_disable_telnet.py` `netmiko_disable_telnet_save.py` 端口扫描工具 端口扫描任务 端口扫描工具 运行配置 扫描网络设备 `scan_open_ports.py` `socket.socket(family, type)` vty 线路 SSH `paramiko` 实验室 1 AAA RADIUS 服务器 `checkAuth_2.py` Cisco IOS 命令 CML 到 CML SSH 密钥交换 设备 Python `dir()` 模块 `json` 库 模块的包 Python 脚本 SSH 认证应用程序 `SSHClient` 和 `AutoAddPolicy` 模块 `ssh user_name@IP_address` 命令 故障排除，SSH 密钥交换 SSH `paramiko` 实验室 2 `ch3_ssh` 目录 设备 NTP 服务 NTP 服务 NTP 同步 `ssh_ntp_lab.py` 脚本 SSH 脚本 TCP 端口 22 工具 SSH `paramiko` 实验室 3 设备 端到端任务持续时间 TFTP 服务，`f38s1` `fping` `getpass` 模块 交互式 `paramiko` SSH 脚本 `print` 语句 `python interactive_backup.py` 命令 `python timer_tool.py` 运行配置备份 `/var/lib/tftpboot/` 目录 SSH PuTTY 会话 `ssh-Q` 命令 `ssh-Q key` 命令 `ssh-Q` 查询选项 `ssh` 服务器 kex 算法 `ssh username@host_ip_address` 命令 `ssh-v` 命令 停止/重新加载路由器 `boot system` `ch10_tools_dev2` 目录 PEP 8 风格指南 `reload` 命令 `reload_yes_no1.py` `reload_yes_no2.py` `reload_yes_no2.py` 脚本 顺序/线性应用程序 `show` 命令 `threading` 模块 时间 手动测量 `yes_or_no` 函数 存储区域网络（SAN） 结构化管理信息（SMI） 基于订阅的 CML `sudo` 命令 `sudo crontab-e` `sudo crontab-u user_name-l` 命令 `sudo /home/jdoe/.ssh/config` 命令 `sudo service redis-server status` Systemd（`systemctl` 命令） 系统监控服务类型 T TACACS 服务器 `tclsh` 命令 Tcl shell 命令 Telnet Telnet 实验室 1 交互式 Telnet 会话到 Cisco 设备 `ch2_telnet` Cisco Telnet 会话 调试消息 `debug telnet` 命令 使用中的设备 拓扑 `nano add_lo_ospf1.py` 目标 输出 已开机设备 `python3` 命令 `python add_lo_ospf1.py` 命令 R2 配置 脚本创建 `show IP interface brief` 命令 登录，`u22s1` 服务器 `undebug all` 命令 Telnet 实验室 2 SW1 配置，Python Telnet 模板 `add_lo_ospf1.py` `debug telnet` 命令 使用中的设备 GigabitEthernet 端口 IP 地址 网络连接 目标 `python add_vlans_single.py` 命令 `show flash` Telnet 脚本 SW1 的控制台窗口 SW1 的交换机端口，VLAN `u22s1` Linux 服务器 SSH，`u22s1` 服务器 Telnet 实验室 3 随机 VLAN 配置，`for` 循环 `add_vlans_for_loop.py` `add_vlans_single.py` 文件 目标 `python3` 命令 随机 VLAN 配置，`for` 循环脚本 更新 `show vlan` 命令 SW1 `telnet_labs` 目录 `u22s1` Telnet 实验室 4 随机 VLAN 配置，`while` 循环 `add_vlans_for_loop.py` 文件 `add_vlans_while_loop.py` 修改脚本 剪切粘贴方法 设备 目标 服务器响应消息 `sh_vlan1.py` `sh_vlan2.py` `telnet_labs` 目录 `u22s1` VLAN 执行，`while` 循环脚本 Telnet 实验室 5 100 个 VLAN 配置，`~ in range` 循环方法 `add_100_vlans.py` 脚本 设备 目标 可靠网络连接 `reverse_100_vlans.py` `sh_vlan2.py` `sh_vlan2.py` 脚本 SW2 交换机 空白和脚本的代码块 Telnet 实验室 6 特权 3 用户，IP 地址 `add_junioradmin.py` `check_junioradmin.py` 设备 已开机 `fping` 脚本 `ip_addresses.txt` 文件 初级网络管理员 特权 目标 PATH 变量 `ping` 脚本 PuTTY，Windows 主机 PC Python 3 运行设备 `show` 命令 `u22s1` Python 服务器 Telnet 实验室 7 备份的运行配置 文件 设备 `fping` 命令 `ls-lh 20*` 命令 修改 目标 `save_run.py` 文件 `take_backup.py` 脚本 `take_backups.py` 时间戳 `u22s1` 的本地目录 `write memory` /`copy running-config startup-config` 命令 Telnet 实验室 `telnetlib` 库 `telnetlib` Python 脚本 测试驱动 Docker 命令 容器 容器 ID/名称 Docker Hub ID Docker 镜像 `docker pull` `docker rmi image_name:version` `docker start instance_name` `docker system prune` 镜像版本 Linux 服务器的目录 登录成功 Python 模块 Python 版本 `testfile999.txt` Ubuntu 服务器 `testfile999.txt` TFTP/FTP 服务器 TFTP/FTP/SFTP/SCP 协议 TFTP 服务器 线程方法 线程模块 `tool5_fsize_cisco` 传统网络工程师 陷阱方法 解决 SSH 通信问题，Fedora 和 Cisco 设备 `crypto key install` `paramiko` 和 `netmiko` 库 IP 地址 `paramiko` 库 Python 作为网络工具 R2 `ssh jdoe@IP_address` 命令 SSH 协议版本/安全特性演进 SSH 设置，密钥交换 SW2 `test_ssh1.py` `test_ssh1.py` 脚本 Twilio 账户创建 账户注册 账户 SID 和令牌 API 账户 云通信平台 CPU 利用率 过载实验室拓扑 `credentials.py` Docker 容器 Docker 实例 获取电话号码 `pip3` 命令 产品调查 完成账户设置 `pynetauto_ubuntu20twilio` Docker 容器 请求部分 发送 SMS 消息 SMS 消息已接收 SMS 通知 SMS 脚本 SMS 从试用账户发送 Web 服务 API Type-2 虚拟机监控程序 U `u22s1` `u22s1` Python 服务器 `u22s1` 服务器 `u22s1` 虚拟服务器 `u22s1` IOS 上传 Ubuntu Ubuntu 22.04 LTS Linux 服务器 Ubuntu/Fedora 服务器 Ubuntu LTS 任务调度器（`crontab`） 创建目录 `cron.log` 文件 `crontab-e` 命令 `crontab for user_name` `crontab-l` 命令 “hello” 语句 `nano` 文本编辑器 作为非 root Linux 用户 `pwd` 命令 `service` 或 `systemd`（`systemctl`）命令 `sudo crontab-u user_name-l` 命令 `u22s1` 虚拟服务器 `which python3` 命令 Ubuntu 服务器 `ufw` 命令 `undebug_all.py` 文件 不可达 IP 地址 `unreachable_ips` `upload_ios1.py` 文件 `upload_ios1.py` Python 文件 `upload_ios1.py` 脚本 用户输入收集器 V `/var/lib/tftpboot` 目录 `venv` Python 模块 `virtualenv` Ansible 创建隔离环境 隔离 pyATS 参见 pyATS（Genie） Python 生态系统 使用 `virtualenv` 安装，Ansible 激活虚拟环境 临时命令 `ansible-playbook` 执行命令 `ansible_venv` `deactivate` 命令 停用 Python 虚拟环境 `first_playbook.yml` 安装包和开发工具 安装 Python 模块 清单文件创建 IP 地址，`ansible-playbook` 命令 `known_hosts` `ls ansible_venv/bin/ansible*` `mkdir` network 模块文档 `pip3` 命令 `pip3 install` 命令 Python 设置 重新激活环境 运行 `Python–V` 或 `python3–V` `show_command.yml` 文件 `show_command.yml` 文件，更新 `hosts` 为 `switches` `ssh username@host_ip_address` 命令 `sudo /home/jdoe/.ssh/config` 命令 SSH 密钥，`u22s1` 服务器 更新和升级 Ubuntu 包 `venv` Python 模块 YAML playbook 虚拟环境 虚拟化 Cisco 路由器和交换机 虚拟机（VM） 虚拟路由器 VMware 控制台 VMware ESXi7.0/8.0 虚拟机 VMware Workstation VMware Workstation 17 Pro VMware Workstation 快照 vRouter W `which python3` 命令 Windows 10 Windows Notepad++ Windows Subsystem for Linux（WSL） Windows 任务调度器 `WinMD5.exe` WinSCP `write memory` 方法 X `.xlsx` 文件 Y Yahoo，垃圾邮件文件夹 YAML Ain’t Markup Language（YAML） Yellowdog Updater, Modified（YUM） Z Zabbix 零信任安全模型 CVE IP 服务 网络和安全工程师视角 主动式操作系统补丁管理