# 5. 创建 Ubuntu 服务器虚拟机

在本章中，你将下载最新的 Ubuntu Server 22 可启动镜像，这是在 VMware Workstation 环境中设置和配置虚拟机的关键步骤。Ubuntu 是一个著名的基于 Debian Linux 的发行版，以其在 Linux 领域提供顶级用户体验而闻名。虽然 Ubuntu Desktop 传统上是许多 Windows 用户进入 Linux 世界的门户，但本书的重点转向了 Ubuntu Server 22，不过采用了一种创新方式：你将集成图形用户界面（GUI），从而丰富实验环境的多样性。到本章结束时，你将掌握从头开始安装 Ubuntu 服务器虚拟机的技能。你不仅将获得定制特定服务器设置的专业知识，还将学习如何捕获虚拟机快照并熟练地克隆它。本章是首次尝试将你（Windows 用户）转变为 Linux 用户，使你能够利用 Linux 服务器的潜力为自己创造优势，并为你的 Python 网络自动化工作奠定坚实的基础。

![](img/492721_2_En_5_Figa_HTML.jpg)

一页展示了从 1 到 5 表示的五个选项卡，一个向下箭头指向选项卡 3。

## 亲手创建虚拟机，实现沉浸式学习！

尽管亚马逊云服务（AWS）、微软 Azure 和谷歌云平台（GCP）等公有云平台的吸引力毋庸置疑，但对于旨在真正精通 Linux 复杂性的 IT 工程师和学生而言，在 VMware Workstation 上安装 Linux 虚拟机比部署在公有云上更具说服力。在公有云领域，快速配置模板化或预构建虚拟机的便利性确实令人瞩目。Amazon EC2、Azure 虚拟机以及 Google Compute Engine 都为需要快速部署 VM 的用户提供了快捷方案。然而，这种便利性是有代价的，尤其对于那些渴望成为熟练 Linux 用户的人来说。

不妨将这些基于云的虚拟机想象成调校精良的汽车，直接交到你这位驾驶员手中。虽然这对于有明确目的地的用户来说堪称完美，但却无法培养真正的专业技能。有志于深入探究 Linux 核心机制的 IT 工程师和学生，在这样的环境中会面临诸多限制。区别就在这里：要成为一名 Linux 机械师，你需要深入了解系统的内部运作，并能够进行故障排除、调整和优化。不要只把自己看作驾驶员，而要立志成为一名机械师——能够微调引擎、改装部件并打造独特解决方案的人。通过 VMware Workstation 从零开始安装和配置各种 Linux 发行版，你便获得了从底层真正构建和理解 Linux 的原始素材。

通过沉浸于在 VMware Workstation 中搭建 Linux 虚拟机的过程，你将深入理解每一步：选择发行版、分区磁盘、安装软件包、配置服务等等。这种动手实践的方式能让你掌握支撑 Linux 的基础原理，从而从普通用户蜕变为 Linux 专家。虽然公有云平台在快速部署方面有其用武之地，但它们提供的预配置环境会阻碍你所追求的沉浸式学习体验。而 VMware Workstation 则让你牢牢掌握构建和培育 Linux 环境的主导权。当你阅读本书并踏上成为 Linux 机械师的旅程时，请记住，知识和专业技能的深度蕴藏于过程之中——在于构建、排错以及在你的 Linux 虚拟机中进行创新。

提示

**什么是 n-1 和五个 9？**

在实际生产场景中，管理员通常选择软件的 *n–1*（n 减一）版本，放弃最新版以增强稳定性并规避潜在的漏洞和兼容性问题。这一策略与追求“五个 9”的目标一致，即 99.999%的年正常运行时间，相当于每年仅允许约 5.26 分钟的停机时间。追求四个 9 意味着 99.99%的正常运行时间，对应每年约 52.56 分钟的停机时间；而三个 9 代表 99.9%的正常运行时间，允许每年约 8.76 小时的停机。五个 9 的目标体现了对维护极高可靠性系统的不懈承诺。虽然 n-1 方法支持这一目标，但如果性能或所需功能值得升级，管理员仍保有切换到更新版本的灵活性。这种稳定性与适应性之间的平衡，凸显了为确保生产环境既稳定可靠又具备操作灵活性而做出的细致决策。

## 从镜像到服务器：掌握虚拟机安装与 Linux 精通之道

你可以通过使用各种操作系统的可启动镜像文件来创建虚拟机，也可以加载他人预先配置好的虚拟机镜像。然而，选择后者——即导入或转换预构建的虚拟机——可能会让你错失掌握从零开始安装虚拟服务器的机会。不过，得益于更强大的台式机和笔记本电脑硬件组件，从头创建并运行一个虚拟机所需的工作量和时间投入已微乎其微。因此，本章将引导你完整体验安装过程——从下载镜像文件开始，到完成基本配置步骤。尽管本书中创建的虚拟机提供了更复杂的企业级和云基础设施解决方案的桌面版，但虚拟机配置的基本概念和技术却惊人地相似。

在过去十年中，IT 领域一直热议“云计算”这个术语。其核心在于，云计算将强大的服务器整合到集中式或分布式数据中心，通过互联网提供按需服务。一切都在异地运行，用户通过瘦客户端或托管在远程节点上的应用程序进行交互。云计算的底层是容器化、虚拟化和 Linux 技术——理解它们将让你更接近云计算的世界。

在你的笔记本电脑上安装 VMware Workstation 17 Pro 后，下一步是为主机操作系统获取一个可启动的镜像文件，用于虚拟机安装。这个镜像可以是各种 Windows 或 Linux 版本。鉴于明确的目标是摆脱 Windows 操作系统并熟悉 Linux，你将下载几个可启动的 Linux 镜像并开始安装过程。值得注意的是，本次探索将涵盖两个主流的 Linux 发行版——Ubuntu 和 Fedora。Ubuntu 是广为人知的基于 Debian 的发行版，而 Fedora 则是源自 Red Hat 的社区开发版本。为了让你全面熟悉这些 Linux 发行版，你将在本章安装 Ubuntu Server，然后在第 6 章安装 Fedora 服务器。这两个服务器都是贯穿全书开发和测试 Python 网络应用程序的多功能平台。虽然这些 Linux 发行版的核心内核惊人地相似，但通过并排使用，细微的差别便会显现。因此，沉浸于这两种安装过程并掌握基本的管理任务，将提升你的学习效果和职业前景。本质上，所有 Linux 发行版都具有相似的基本特征——它们都运行在 Linux 内核上，并展现出共同的功能。然而，它们的区别源于每个发行版所采用的定制化方法。不同的 Linux 发行版就像针对特定地形或任务优化的不同车辆。一个发行版可能专为服务器性能而设计，另一个则注重桌面可用性，还有的则专注于安全应用。

当你准备好后，让我们创建一个 Ubuntu Server 22.04 LTS 虚拟机。

提示

**Ubuntu Server 22.04 LTS：名称的含义是什么？**

在 Ubuntu Linux 的世界里，服务器版本的命名遵循一致的*YY.MM*格式，表示发布年份和月份。因此，Ubuntu Server 22.04 表明它于 2022 年第四个月份首次面市。缩写 LTS 扮演着关键角色，代表“长期支持”。这意味着该特定软件版本享有五年的延长支持期，与其测试版不同。这种命名模式同样体现在 2018 年第四个月份发布的 Ubuntu 18.04 LTS 上。此外，请注意，偶数版本的 Ubuntu（如 22.04 LTS）优先考虑稳定性并提供长期支持，而奇数版本（如 23.04 beta）则侧重于测试新功能，支持周期较短且可能存在不稳定性。在两者之间做出选择，需要权衡稳定性与长期支持，以及对前沿特性和创新的渴望。

## 下载并安装 Ubuntu Server 22 镜像

要安装最新的 Ubuntu Server，首先需要从 Ubuntu 官方下载站点下载一个可启动的 Ubuntu Server 镜像文件（`.iso`）。请确保下载过程中网络连接稳定，然后按照以下各节中的说明进行操作。

| **#** | **任务** |
| --- | --- |
| ① | 启动您常用的网页浏览器，并导航至 Ubuntu 下载页面 [`https://ubuntu.com/download/server`](https://ubuntu.com/download/server)。下载最新的服务器版本，在撰写本文时，最新的 22.04 长期支持版本为 22.04.3（`ubuntu-22.04.3-live-server-amd64.iso`），因此本说明使用此版本，但您也可以使用更新的 Ubuntu Server 版本（见图 5-1）。![](img/492721_2_En_5_Fig1_HTML.jpg)Ubuntu 页面的屏幕截图。它列出了服务器下的选项，其中包含文字“获取 Ubuntu 服务器选项 1，手动服务器安装”，并突出显示了“下载 Ubuntu Server 22.04.3 LTS”按钮。图 5-1Ubuntu Server 22.04 LTS 镜像下载页面 |

## 安装 Ubuntu Server 22.04 LTS

在 VMware Workstation 上创建 Linux 虚拟机是一个直接的过程。然而，通过练习使用不同的可启动 ISO 镜像来创建和安装各种虚拟机，可以完善这项技能。有关安装和创建可运行的 Ubuntu Server 22.04 虚拟机的指导，请参考一份名为 `Ch05_Create_an_Ubuntu_Server_22_VM.pdf` 的补充指南。请按照我在 GitHub 页面上找到的指南来创建虚拟机，该指南将引导您在 Windows PC 上完成安装 Ubuntu 22.04 服务器的过程。

指南链接：

[`https://github.com/pynetauto/apress_pynetauto_ed2.0/blob/main/pre_installation_guides/Ch05_Create_an_Ubuntu_Server_22_VM.pdf`](https://github.com/pynetauto/apress_pynetauto_ed2.0/blob/main/pre_installation_guides/Ch05_Create_an_Ubuntu_Server_22_VM.pdf)

至此，本章假定您已完成 Ubuntu Server 22.04 的安装。您的虚拟机现在应该已经启动并按预期运行。

## 警告

### 从 GitHub 下载安装指南和源代码

在本书的第一版中，基础安装指南是内容不可分割的一部分。然而，在这个更新版中，这些基本的安装说明已被归类为补充指南，以 PDF 格式单独提供。请注意，这些指南现在作为本书的外部资料提供。

为确保您能轻松访问所有指南和代码下载，请记住将我的 GitHub 页面添加书签，网址如下：

[`https://github.com/pynetauto/apress_pynetauto_ed2.0/tree/main`](https://github.com/pynetauto/apress_pynetauto_ed2.0/tree/main)

## 通过 SSH 登录新的 Ubuntu Server 22

您很快就会发现，通过 VMware Workstation 的控制台屏幕访问新虚拟机可能比较繁琐。管理服务器的一种更简单的方法是使用 Windows 主机上的 SSH 客户端软件，通过 SSH 连接到服务器。SSH 运行在 TCP 端口 22 上，在企业设备管理中无处不在，就像系统和网络管理员在其网络内管理系统一样。

假设您在 Ubuntu Server 安装过程的“网络连接”部分已经记住了服务器分配的 IP 地址。那么，您的记忆力很好。但是，如果您忘记了分配的 IP 地址，让我们找出该 IP 地址，以便您能通过 SSH 进入服务器。

① 在 Ubuntu 系统上查找 IP 地址的第一个也是最直接的方法是执行 `ip address show` 或 `ip add` 命令。您的 `ens33` 网络适配器应该被分配了一个来自 VM NAT 网络的 IP 地址。在本例中，`u22s1` 被分配了 IP 地址 192.168.127.129/24。值得注意的是，您服务器分配的 IP 地址不必与此匹配，但如果您的 Ubuntu Server 获取了一个有效的 IP 地址，这便是一个积极的信号，表明您虚拟机的网络功能运行正常。

但是，如果您从不同的子网获取了 IP 地址，或者根本没有获取到有效的 IP 地址，那么您必须回溯步骤，从您的 VM 网络编辑器或 VM 网络设置开始进行网络故障排除。

```
jdoe@u22s1:~$ ip address show
1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue state UNKNOWN group default qlen 1000
    link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
    inet 127.0.0.1/8 scope host lo
       valid_lft forever preferred_lft forever
    inet6 ::1/128 scope host
       valid_lft forever preferred_lft forever
2: ens33: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc fq_codel state UP group default qlen 1000
    link/ether 00:0c:29:cf:71:3d brd ff:ff:ff:ff:ff:ff
    altname enp2s1
    inet 192.168.127.129/24 metric 100 brd 192.168.127.255 scope global dynamic ens33
       valid_lft 962sec preferred_lft 962sec
    inet6 fe80::20c:29ff:fecf:713d/64 scope link
       valid_lft forever preferred_lft forever
```

② 另一种更传统的方法是在任何 Linux 服务器上执行 `ifconfig` 命令来查找 IP 地址。对于那些刚开始从 Windows 操作系统转向 Linux 操作系统的人来说，很明显这个命令与 Windows 命令提示符中使用的 `ipconfig` 命令非常相似。

在 Ubuntu Server 22.04 的上下文中，需要先安装 `net-tools` 才能使用此命令。为此，请执行 `sudo apt install net-tools` 命令。这一步也可以作为一个方便的测试，来确认您的虚拟 Ubuntu Server 的互联网连接。

```
jdoe@u22s1:~$ ifconfig
-bash: ifconfig: command not found
jdoe@u22s1:~$ sudo apt install net-tools
[sudo] password for jdoe: 
***************[...为简洁起见省略]
```

回想一下，接口 `ens33` 是服务器连接到网络的虚拟网卡。安装完成后，继续执行 `ifconfig` 命令以验证 IP 地址。`ens33` 适配器持有 IP 地址 192.168.127.129/24，并带有广播地址 192.168.127.255。如果您知道虚拟网络接口的名称，可以将其包含在 `ifconfig` 命令中，如下所示：

```
jdoe@u22s1:~$ ifconfig ens33
ens33: flags=4163<UP,BROADCAST,RUNNING,MULTICAST>  mtu 1500
        inet 192.168.127.129  netmask 255.255.255.0  broadcast 192.168.127.255
        inet6 fe80::20c:29ff:fecf:713d  prefixlen 64  scopeid 0x20<link>
        ether 00:0c:29:cf:71:3d  txqueuelen 1000  (Ethernet)
        RX packets 536  bytes 316773 (316.7 KB)
        RX errors 0  dropped 0  overruns 0  frame 0
        TX packets 479  bytes 88511 (88.5 KB)
        TX errors 0  dropped 0 overruns 0  carrier 0  collisions 0
```

③ 请在此处暂停片刻并思考：192.168.127.0/24 子网的网关 IP 并非 192.168.127.1，而是 192.168.127.2。具体来说，192.168.127.2 充当 NAT 网关 IP，而 192.168.127.1 代表 Windows 10 主机的 VMnet8（VMware 网络适配器 VMnet8）接口的指定 IP 地址。要直接从 Ubuntu Server 控制台验证此信息，请使用 `ip route | grep ^default`（或 `ip r | grep ^def`）命令。此命令的目的是使用通用正则表达式（`grep`）检查 IP 路由，并定位以 `^` 开头且包含术语 `default` 的字符串（见图 5-2）。

![img/492721_2_En_5_Fig2_HTML.jpg](img/492721_2_En_5_Fig2_HTML.jpg)

NAT 设置对话框的截图。它包括网络、子网 IP、子网掩码、网关 IP、端口转发、高级、UDP 超时、配置端口，以及带有 DNS 设置和 netBIOS 设置按钮，选项卡包括确定、取消和帮助。

图 5-2

VMware VMnet8，确认 VMware Workstation 上的默认网关


| `jdoe@u22s1:~$` `ip route | grep ^default` `default via 192.168.127.2 dev ens33 proto dhcp src 192.168.127.129 metric 100` |

④ 使用 `cmd` 命令打开 Windows 命令提示符，然后在 Windows 11 主机上运行 `netsh interface ip show addresses "VMware Network Adapter VMnet8"` 命令。这可以确认你对 VMware NAT 网络的理解，现在你可以使用 DHCP 分配的 IP 地址 192.168.127.129 连接到 u22s1。

| `C:\Users\brend>` `netsh interface ip show addresses "VMware Network Adapter VMnet8"` `Configuration for interface "VMware Network Adapter VMnet8"`    `DHCP enabled:                      No`    `IP Address:                        192.168.127.1`    `Subnet Prefix:                     192.168.127.0/24 (mask 255.255.255.0)`    `InterfaceMetric:                   35` |

⑤ 如果你尚未从互联网下载 PuTTY，请访问 PuTTY 官方网站（[`https://www.putty.org/`](https://www.putty.org/)）下载一份副本。下载完成后，在你的 Windows 11 主机上启动 PuTTY。请注意，有可安装版和便携版——如果你想将其作为独立工具使用，请下载便携版（`.exe`），但如果你计划稍后将 PuTTY 与 SuperPuTTY 一起使用，请下载可安装版（`.msi`）并安装该软件。

接下来，输入你的 Ubuntu Server 的 IP 地址以及用于 SSH 连接的端口 22（见图 5-3）。最后，点击 PuTTY 配置窗口右下角的“打开”按钮。

![](img/492721_2_En_5_Fig3_HTML.jpg)

PuTTY 配置对话框的截图。它列出了会话类别下的选项，包括 PuTTY 会话的基本选项、启用的 SSH 连接类型以及高亮显示的“打开”按钮。

图 5-3

使用 PuTTY 通过 SSH 登录 u22s1

⑥ 服务器会将其 `ssh-ed25519` 密钥指纹传输到你的 PuTTY（SSH）会话。要继续进入服务器的登录屏幕，请点击“接受”（见图 5-4）。

![](img/492721_2_En_5_Fig4_HTML.jpg)

PuTTY 安全警报窗口的截图。它显示了一个潜在安全漏洞的警告，其中包括服务器 IP 地址和主机密钥，并有一个高亮显示的“接受”按钮。

图 5-4

接受来自 Ubuntu Server 的 PuTTY 安全警报

⑦ 输入你的用户名和密码，然后按键盘上的 Enter 键登录你的 Ubuntu Server。现在你已通过 SSH 连接到你的服务器（见图 5-5）。

![](img/492721_2_En_5_Fig5_HTML.jpg)

jdoe@u22s1 窗口的截图。它包括登录名、密码、文档、管理、支持和上次登录详细信息。

图 5-5

在 PuTTY 上登录 Ubuntu Server

## 自定义 Ubuntu Server

创建 Ubuntu Server 虚拟机后，它可以开箱即用；但是，Ubuntu 默认禁用了几个关键设置。为了给你的测试实验室环境增加更多灵活性，你需要完全访问这些设置。你可以调整一些设置，使此服务器更易于使用，从而为你的学习增加更多价值。如果你在生产环境中运行 Ubuntu Server，请不要启用这些设置，以减少安全攻击面——始终遵循你所在组织的安全最佳实践。由于这是你的实验室虚拟机，你将执行一些系统自定义操作。首先，启用来自远程客户端的 root 用户 SSH 登录；这允许你以 root 用户身份通过 SSH 连接到此服务器，从而在系统管理期间节省时间。其次，安装桌面 GUI；这将允许你登录桌面设置，将桌面用作标准最终用户机器，并通过 Linux GUI 使用可用的应用程序。第三，启用 root 用户 GUI 访问。此功能默认也是禁用的，但在快速故障排除时，可能需要对服务器进行 root 用户 GUI 访问。

### Ubuntu VM 自定义 1：在 Ubuntu Server 22.04 上启用 Root 用户 SSH 登录

通常，大多数最新的 Ubuntu Server 通过禁止 root 用户登录终端控制台或通过 SSH 连接来优先考虑安全性。虽然此安全措施至关重要，但在实验室场景中，它有时会妨碍效率。这种情况可能需要在每个命令前不断使用 `sudo`，从而限制了你在实验室活动中所需的灵活性。因此，引入 SSH 登录可以为你的实验室环境注入更多灵活性。此外，这种与最佳实践的背离源于这样一种理解：学习如何调整或解决问题与学习如何正确设置事物同样重要。鉴于这些操作是在笔记本电脑上的受控实验室环境中执行的，你可以执行在生产环境中可能不允许的任务。但是，需要强调的是，在实际生产环境中，保持禁用 root 控制台和 SSH 登录仍然是安全最佳实践。

要启用直接的 root 用户 SSH 访问，请首先以普通用户身份登录你的服务器。运行 `sudo passwd` 命令。在密码提示后，输入你的密码，系统会立即提示你为 root 用户创建一个新的 Linux 密码。请注意，虽然为了说明目的使用了星号，但你的密码在输入时会保持隐藏。

让我们先启用 root 用户 SSH 登录。转到 u22s1 的 VMware 控制台，并以用户 `jdoe` 身份登录。你将在控制台上操作以启用 root 用户 SSH 登录。

| **#** | **任务** |
| --- | --- |
| ① | 通过执行以下任务启用 root 用户密码：`jdoe@u22s1:~$` `sudo passwd` `[sudo] password for jdoe:` ******************* `# jdoe 的密码` `New password:` ******************* `# root 用户的新密码` `Retype new password:` ******************* `passwd: password updated successfully` |
| ② | 上一步操作不会自动授予 SSH 访问服务器的权限。需要通过更新 SSH 服务器配置文件来手动启用。首先，使用 `su -` 命令以 root 用户身份登录，并输入上一步创建的密码。要启用 root 用户的 SSH 登录，必须访问并修改位于 `/etc/ssh` 下的 `sshd_config` 文件。由于你选择了最小化服务器安装，大多数所需的软件包都需要另行安装。值得注意的是，初始状态下没有可用的文本编辑器来打开此文件。因此，安装一个文本编辑器是必要的。因为我后续会介绍 vi 和 nano 两种编辑器的用法，所以请同时安装这两个 Linux 文本编辑器，如下所示：`jdoe@u22s1:~$` `su -` `Password:` ******************* `# root 用户的密码` `root@u22s1:~#` `vi /etc/ssh/sshd_config` `# 尝试打开 sshd_config 文件` `-bash: vi: command not found` `root@u22s1:~#` `apt install vim` `# 安装 vim 文本编辑器` *[...为简洁起见，此处省略]* `root@u22s1:~#` `vim --version` `# 检查 vim 版本` `VIM - Vi IMproved 8.2 (2019 Dec 12, compiled Aug 01 2023 05:37:49)` `Included patches: 1-3995, 4563, 4646, 4774, 4895, 4899, 4901, 4919` *[...为简洁起见，此处省略]* `root@u22s1:~#` `nano /etc/ssh/sshd_config` `# 尝试打开 sshd_config 文件` `-bash: nano: command not found` `root@u22s1:~#` `apt install nano` `# 安装 nano 文本编辑器` *[...为简洁起见，此处省略]* `root@u22s1:~#` `nano --version` `# 检查 nano 版本` `GNU nano, version 6.2` `(C) 1999-2011, 2013-2022 Free Software Foundation, Inc.` *[...为简洁起见，此处省略]* |



### ③ 安装好两个文本编辑器后，就可以更新 `sshd_config` 文件以允许 root 用户 SSH 登录，并执行后续步骤。如果你熟悉 vi/vim 文本编辑器，可以使用它。假设你是首次使用 Linux 的用户，这里将使用 nano 文本编辑器来更新配置文件中的信息。首先，打开文件并找到以 `#PermitRootLogin prohibit-password` 开头的行，然后在下一行添加一个新的配置项 `PermitRootLogin yes`。

`root@u22s1:~#` `nano /etc/ssh/sshd_config`

*[...为简洁起见，此处省略]*

```
#LoginGraceTime 2m
#PermitRootLogin prohibit-password # 保留原始值以供将来参考
PermitRootLogin yes # 添加此行以启用 root 用户 SSH 登录。
#StrictModes yes
```

*[...为简洁起见，此处省略]*

如果某行配置默认已被禁用，我养成了一个习惯：在原始设置下方添加新行并启用该功能，这样我就知道这个设置是我修改过的。此外，你可以在更改的设置上方使用前导 `#` 添加注释，后跟更改描述。修改文件后，使用 `Ctrl+S` 保存更改，然后使用 `Ctrl+X` 退出。

### ④ 要使之前的更改生效，必须重启 SSH 服务器服务。

`root@u22s1:~#` `service ssh restart` `# 重启 ssh 服务器服务`

`root@u22s1:~#`

如果没有报错，则表示服务已成功重启。在 Linux 中，这被称为“静默确认”。

### ⑤ 现在，从你的 Windows 11 主机 PC 上，启动 PuTTY，输入服务器的 IP 地址，并通过端口 22 进行 SSH 连接。使用用户名 `root` 和你的 root 用户密码登录。一旦你通过 SSH 会话成功登录到服务器，你将看到类似图 5-6 的截图。

![](img/492721_2_En_5_Fig6_HTML.jpg)

root 用户登录 u22s1 窗口的截图。内容包括登录名 root、密码、文档、管理、支持和上次登录。图 5-6 Ubuntu 上的 root 用户 SSH 登录

### 提示：使用单条命令启用 root 用户 SSH 登录

要快速授予 root 用户 SSH 访问权限，你可以在终端会话中使用一条简洁的 `sed` 命令。通过执行这条命令，你可以在 SSH 配置文件中进行必要的修改：

```
$ sudo sed -i 's/#PermitRootLogin prohibit-password/PermitRootLogin yes/' /etc/ssh/sshd_config
[sudo] password for jdoe: *******************
```

请记住，在此配置更改之后，必须重启 SSH 服务才能使更改生效：

```
$ sudo service ssh restart
```

一个值得注意的要点是 `$` 符号的用法。当出现此符号时，表示你已以普通用户身份登录。要执行需要 root 用户权限的命令，需要在命令前加上 `sudo` 命令。相反，`#` 符号表示你已以 root 用户身份登录。在这种情况下，无需在命令前添加 `sudo`。

现在，你已经在 Ubuntu 服务器上安装了两个文本编辑器程序——vim 和 nano——并成功为 Linux 服务器上的 root 用户启用了 SSH 登录。你已经成功地为你的实验服务器增加了一些灵活性。

### Ubuntu 虚拟机定制 2：安装桌面 GUI 和其他软件包

在生产环境中，Linux 服务器通常在没有图形用户界面（GUI）的情况下部署，以增强安全性和性能。这与许多 Linux 管理员遵循的首选安全实践一致。然而，这并不意味着你不能使用带有 GUI 的 Linux 服务器。如果需要，你可以选择在 Ubuntu 服务器上安装桌面 GUI。GUI 在测试实验室环境中特别有用，为测试不同的 IT 场景提供了额外的能力。例如，它允许你通过 Web 浏览器测试 HTTPS 连接。在典型的生产环境中，Linux 通常被配置为无 GUI 的无头服务器。这种选择增强了服务器性能和安全性，使得在此类场景下为 Linux 服务器配备 GUI 并非必需。此外，无 GUI 运行与无头模式运行系统是不同的。当服务器在没有连接 KVM（键盘、视频、鼠标）外设的情况下运行时，它被称为无头服务器，强调其缺乏直接的键盘、视频和显示器连接供用户交互。

尽管如此，了解如何在 Ubuntu 服务器上安装/移除 GUI 仍然很有帮助。让我们深入了解直接从 Ubuntu 服务器 u22s1 的 VMware Workstation 控制台安装桌面 GUI 的过程。你将首先更新 apt 软件包索引，安装 `tasksel` 工具，然后安装 Ubuntu 桌面。请按照提供的说明操作：

| **#** | **任务** |
| --- | --- |
| ① | 首先，更新 apt 软件包索引。<br>`jdoe@u22s1:~#` `sudo apt update`<br>`[sudo] password for jdoe:` ***************<br>[为简洁起见，此处省略] |
| ② | 要安装 Ubuntu 桌面版，请运行以下 `sudo apt` 命令。请耐心等待，桌面安装可能需要一些时间才能完成。<br>`jdoe@u22s1:~#` `sudo apt install ubuntu-desktop -y`<br>*[为简洁起见，此处省略]*<br>在 Linux 命令后附加 `-y` 标志，可通过在命令执行过程中自动响应来加快软件安装速度。 |
| ③ | 在 Ubuntu 桌面版安装结束时，系统会提示您重启服务。我们可以选择 `<Cancel>` 并退出应用程序来忽略此提示（参见图 5-7）。<br>![](img/492721_2_En_5_Fig7_HTML.jpg)<br>软件包配置窗口的截图。其中列出了多项服务：d bus、i r q balance、modem manager、multipath d、network dispatcher、package kit、pol kit、r system log、s s h、system login、system manager、u disks、upgrade 和 user。图 5-7 选择 `<Cancel>` 以完成 Ubuntu 桌面版安装 |
| ④ | 退出后，为确保系统以图形界面启动，您必须运行以下命令来创建指向 `default.target` 的符号链接。此命令会将默认的 `systemctl set-default multi-user.target` 设置更改为 `systemctl set-default graphical.target`。<br>`jdoe@u22s1:~#` `sudo systemctl set-default graphical.target`<br>`[sudo] password for jdoe:` **************<br>`Created symlink /etc/systemd/system/default.target → /lib/systemd/system/graphical.target.` |
| ⑤ | 接下来，执行 `sudo reboot` 命令以重启服务器并应用 Ubuntu 桌面。<br>`jdoe@u22s1:~$` `sudo reboot` |
| ⑥ | 重启后，如图 5-8 所示，您将看到一个友好的图形用户界面登录页面，其中显示您的用户名。如果图形界面未能正确加载，您可能需要搜索 Google 来排查问题。一个相关的网站是 [`https://www.cyberciti.biz/faq/switch-boot-target-to-text-gui-in-systemd-linux/`](https://www.cyberciti.biz/faq/switch-boot-target-to-text-gui-in-systemd-linux/)<br>![](img/492721_2_En_5_Fig8_HTML.jpg)<br>Ubuntu 页面的截图。其中突出显示了用户名 John Doe。图 5-8 Ubuntu 登录图形界面 |
| ⑦ | **（可选）**，您可以将默认目标切换回 `multi-user.target`，这样默认就不会加载图形界面。为此，请使用以下命令：<br>`jdoe@u22s1:~#` `sudo systemctl set-default multi-user.target`<br>`jdoe@u22s1:~#` `sudo reboot` |


| ⑧ | **（可选）**，如果您想移除 Ubuntu 桌面环境，也是可行的；但是，它可能不会清除所有相关的软件包或配置。`purge` 命令会彻底移除 `ubuntu-desktop` 软件包及其配置文件，而 `autoremove` 则会清除所有不必要的依赖项。需要注意的是，移除桌面环境可能无法将服务器完全恢复到初始状态。在我的测试中，这些命令仅移除了 Ubuntu 桌面，基础的 Gnome 桌面并未受影响。因此，您还需要移除基础的 Gnome 桌面才能彻底删除图形界面。这部分内容留给您自行研究。`jdoe@u22s1:~#` `sudo apt purge ubuntu-desktop` `jdoe@u22s1:~#` `sudo apt autoremove` |

恭喜，您现在已经掌握了更新服务器并在 Ubuntu Server 22.04 LTS 上安装图形界面的知识。在您即将进行的故障排除和测试任务中，图形界面将证明其价值，为处理特定挑战提供一种简化的方式。

### Ubuntu VM 定制 3：启用 Root 用户图形界面访问

如果您观察敏锐，可能已经注意到 root 用户的图形界面登录功能不可用。您可能会想：“如何启用 root 用户的图形界面登录？”鉴于这是一个实验室服务器，为了给您提供探索和定制的自由，我们继续来启用 root 用户的图形界面登录。请注意，这与之前介绍的 SSH root 用户登录是分开的。

首先，您需要以普通用户（示例中的 `jdoe`）身份登录到服务器来完成此任务。或者，如果您愿意，也可以选择使用 PuTTY 通过 SSH 连接到服务器。

| **#** | **任务** |
| --- | --- |
| ① | 使用 `nano` 文本编辑器打开并编辑 GDM 配置文件 `/etc/gdm3/custom.conf`，以允许 root 登录。添加 `AllowRoot=true` 并保存文件。`jdoe@u22s1:~$` `sudo nano /etc/gdm3/custom.conf` `[sudo] password for jdoe:` ******************* `jdoe@u22s1:~$ cat /etc/gdm3/custom.conf` `# GDM configuration storage` `#` `# See /usr/share/gdm/gdm.schemas for a list of available options.` `[daemon]` `# Uncomment the line below to force the login screen to use Xorg` `#WaylandEnable=false` `# Enabling automatic login` `#  AutomaticLoginEnable = true` `#  AutomaticLogin = user1` `# Enabling timed login` `#  TimedLoginEnable = true` `#  TimedLogin = user1` `#  TimedLoginDelay = 10` `AllowRoot = true` `# Add this line here!` `[security]` `[xdmcp]` `[chooser]` `[debug]` `# Uncomment the line below to turn on debugging` `# More verbose logs` `# Additionally lets the X server dump core if it crashes` `#Enable=true` |
| ② | 接下来，编辑位于 `/etc/pam.d/gdm-password` 的 PAM 认证守护进程配置文件，并注释掉拒绝 root 用户访问图形用户界面的特定行。使用 `nano` 或 `vi` 编辑器打开 `/etc/pam.d/gdm-password` 文件。在以 `auth required  pam_succeed_if.so user!= root quiet_success` 开头的行首添加 `#`。你正在注释掉该行，这意味着你禁用了该功能。`jdoe@u22s1:~$` `sudo nano /etc/pam.d/gdm-password` `jdoe@u22s1:~$` `cat /etc/pam.d/gdm-password` `#%PAM-1.0` `auth    requisite       pam_nologin.so` `#` `auth   required        pam_succeed_if.so user != root quiet_success # Put the '#' to hash out the line (disable feature)` `@include common-auth` `auth    optional        pam_gnome_keyring.so` `@include common-account` `# SELinux needs to be the first session rule. This ensures that any` `# lingering context has been cleared. Without this it is possible` `# that a module could execute code in the wrong domain.` `session [success=ok ignore=ignore module_unknown=ignore default=bad]        pam_selinux.so close` `session required        pam_loginuid.so` `# SELinux needs to intervene at login time to ensure that the process` `# starts in the proper default security context. Only sessions which are` `# intended to run in the user's context should be run after this.` `# pam_selinux.so changes the SELinux context of the used TTY and configures` `# SELinux in order to transition to the user context with the next execve()` `# call.` `session [success=ok ignore=ignore module_unknown=ignore default=bad]        pam_selinux.so open` `session optional        pam_keyinit.so force revoke` `session required        pam_limits.so` `session required        pam_env.so readenv=1` `session required        pam_env.so readenv=1 user_readenv=1 envfile=/etc/default/locale` `@include common-session` `session optional        pam_gnome_keyring.so auto_start` `@include common-password` |
| ③ | 此处需要再次强制重启。使用 `sudo reboot` 命令或点击 Ubuntu 桌面右上角的电源按钮重启你的 Ubuntu 服务器。服务器重启后，以其他用户身份登录，输入 `root` 作为用户名，然后输入 root 用户的密码。`jdoe@u22s1:~$` `sudo reboot` |
| ④ | 重启后，在 GUI 登录页面选择“未列出”选项，并使用 `root` 作为用户 ID。然后使用 root 用户密码以 root 用户身份登录桌面。恭喜！你现在可以以 root 用户身份登录 Ubuntu 桌面（见图 5-9）。![](img/492721_2_En_5_Fig9_HTML.jpg)Ubuntu 页面的截图。它高亮显示了包含文本 root 的登录字段。图 5-9Ubuntu 服务器定制 3，root 用户 GUI 登录 |

现在，你已成功在初始 Ubuntu 服务器上实现了三项定制，并已准备好更深入地探索 Linux 和 Python 领域。下一步是快速掌握对当前虚拟机状态进行快照的过程。此操作可增强你的灵活性，便于在实验环境中执行各种任务。

### 拍摄虚拟机快照

# 使用虚拟机作为操作系统最强大的优势之一在于其快照功能。在使用基于 ESXi 和 vCenter 的 VMware 解决方案的企业环境中，快照和克隆是防止系统故障并从中恢复的卓越方法。在 VMware 技术领域，其他恢复机制还包括高可用性、vMotion 和 DRS。然而，当使用诸如 VMware Workstation 17 Pro 这类桌面友好型解决方案时，快照和克隆是保留虚拟机当前状态的两个关键工具。

可以将快照视为在特定时刻捕获系统镜像。这允许你将任何不期望或不成功的系统更改恢复到虚拟机的原始运行状态。另一方面，克隆功能使你能够创建虚拟机的部分或完整备份，从而在系统故障时保护系统状态。需要考虑的一个关键点是，快照和克隆虽然是强大的工具，但并非对数据丢失免疫。对于配置为数据库的服务器尤其如此，因为复杂的数据结构可能无法被有效捕获。此外，在某些情况下，新实施的配置可能会丢失且无法恢复。

在 Python 网络自动化实验室的背景下，快照或完整克隆可以作为故障安全恢复机制。快照使你能够在实验室的不同时间点之间导航，本质上让你能够“穿越”回过去。在接下来的步骤中，我将指导你在 Ubuntu 服务器上创建快照，然后再继续在服务器上安装其他软件。

| **#** | **任务** |
| --- | --- |
| ① | 要捕获服务器的当前状态，请访问你的 VMware Workstation 菜单，并按照以下顺序操作：VM ➤ 快照 ➤ 拍摄快照。请参考图 5-10 获取视觉指导。![](img/492721_2_En_5_Fig10_HTML.jpg)VMware Workstation 的截图。它列出了 VM 下的选项，其中有一个下拉菜单，高亮显示了快照和拍摄快照选项。图 5-10VMware 快照，导航到快照菜单 |
| ② | 输入一个描述性名称，详细说明虚拟机的状态/阶段，然后点击“拍摄快照”按钮以启动快照创建，如图 5-11 所示。需要注意的是，与在虚拟机关闭时创建快照相比，在虚拟机开机时创建快照需要更多时间，并且需要额外的存储空间。![](img/492721_2_En_5_Fig11_HTML.jpg)u22s1 拍摄快照对话框的截图。它包含名称和描述，并高亮显示了拍摄快照按钮。图 5-11VMware 快照，创建虚拟机快照 |
| ③ | 在窗口的左下角，将显示快照进度的百分比。一旦达到 100%，请从菜单导航到“快照管理器”并确认快照（见图 5-12）。![](img/492721_2_En_5_Fig12_HTML.jpg)u22s1 快照管理器对话框的截图。它包含快照详细信息，包括名称、描述和截图预览选项，以及自动保护、关闭和帮助按钮。图 5-12VMware 快照，确认快照 |

## 克隆虚拟机

现在你已经拥有了一台定制化的 Ubuntu 虚拟服务器。如果你希望再创建一台虚拟机，可以通过克隆现有虚拟机来实现。克隆能以闪电般的速度复制出一台完全相同的机器，这与从头安装新虚拟机所耗费的大量时间形成了鲜明对比。此外，克隆还有一个优势，即可以生成当前虚拟机状态的完整备份，从而保留服务器的配置。了解了这些，让我们开始学习具体流程。

首先关闭你的虚拟机 `u22s1`，以开始克隆过程。VMware Workstation Pro 仅支持冷克隆。

| **#** | **任务** |
| --- | --- |
| ① | 要克隆虚拟机，请导航至 VM ➤ 管理 ➤ 克隆（见图 5-13）。或者，你也可以在快照管理器中启动克隆过程。![](img/492721_2_En_5_Fig13_HTML.jpg)VMware Workstation 的截图。它列出了 VM 下的选项，其中包括一个下拉列表，其中高亮显示了“管理”和“克隆”按钮。图 5-13 VMware 克隆 1，进行克隆 |
| ② | 在欢迎信息页面，选择“下一步”快速进入下一页。 |
| ③ | 保留默认设置，点击“下一步”按钮（见图 5-14）。![](img/492721_2_En_5_Fig14_HTML.jpg)克隆虚拟机向导对话框的截图。它包含了克隆源和克隆自选项，并高亮显示了“下一步”按钮。图 5-14VMware 克隆 1，克隆源 |
| ④ | 选择“创建完整克隆”，然后点击“下一步”按钮（见图 5-15）。![](img/492721_2_En_5_Fig15_HTML.jpg)克隆虚拟机向导对话框的截图。它高亮显示了“创建完整克隆”和“下一步”按钮。图 5-15VMware 克隆 1，克隆类型，完整克隆 |
| ⑤ | 重命名克隆的虚拟机，然后点击“完成”按钮（见图 5-16）。![](img/492721_2_En_5_Fig16_HTML.jpg)克隆虚拟机向导对话框的截图。它包含了虚拟机名称和位置，并高亮显示了“完成”按钮。图 5-16VMware 克隆 1，重命名克隆的虚拟机 |
| ⑥ | 现在点击“关闭”按钮（见图 5-17）。![](img/492721_2_En_5_Fig17_HTML.jpg)克隆虚拟机向导对话框的截图。它显示了已启用的“准备克隆操作”、“正在创建完整克隆”和“完成”状态，并高亮显示了“关闭”按钮。图 5-17VMware 克隆 1，关闭虚拟机克隆向导 |
| ⑦ | 你现在会看到另一台 Ubuntu Server 已添加到你的虚拟机库中（见图 5-18）。![](img/492721_2_En_5_Fig18_HTML.jpg)u22s2 VMware Workstation 的截图。它列出了 u22s2 下的选项，包括多个设备：内存、处理器、硬盘、CD/DVD、网络适配器、USB 控制器、声卡、打印机和显示器。图 5-18VMware 克隆 1，克隆的虚拟机已添加到库中 |
| ⑧ | **可选**：如果你想简单地复制和复制虚拟机，只需将包含所有虚拟机文件的文件夹复制到其他存储位置。这种方法会占用大量硬盘空间，因此如果你使用的是较小的固态硬盘，那么快照比完整克隆虚拟机是更好的选择（见图 5-19）。![](img/492721_2_En_5_Fig19_HTML.jpg)虚拟机对话框的截图。它列出了“文档”下的选项，并带有一个下拉列表，其中包括“打开”、“在新标签页中打开”、“在新窗口中打开”、“固定到快速访问”和“固定到开始”选项。图 5-19VMware 克隆 2，将虚拟机文件夹复制到外部驱动器 |

干得好！你已经成功地为一台可运行的 Ubuntu 22.04 服务器创建了快照和完整克隆。这一成就为你接下来的学习之旅奠定了基础。在下一章中，你将探索使用类似的方法安装 Fedora。这将使你能够深入研究如何构建一个 Red Hat 风格的虚拟机，并探索其自定义配置。

现在，你已经掌握了安装、自定义、备份和克隆 Ubuntu Server 虚拟机的技能，可以准备进入下一阶段：创建另一台 Linux 服务器，也就是你的第三台服务器。接下来的章节将指导你为 Fedora 38 创建虚拟机，使其成为一个一体化的 IP 服务服务器。这次安装将在网络自动化实验室中发挥关键作用。

## 扩展知识

### 无服务器化意味着什么？

### 聚焦 AWS Lambda、Azure Functions 和 Google Cloud Functions

如果你打算开发一个应用程序，并将其作为无服务器服务部署在公共服务提供商的云上，那么部署专用服务器的需求就变得多余了。相反，你可以无缝地利用云服务提供商提供的无服务器计算功能。然而，需要注意的是，这些抽象化的功能会在隔离的容器中执行你的应用程序，而运行你应用程序的基础设施和技术，其底层正是运行在 Linux 生态系统之上的 Linux 服务器和容器。本质上，Linux 是公共云基础设施中的基础框架，尽管它的存在可能肉眼不可见。

`AWS Lambda`、`Azure Functions` 和 `Google Cloud Functions` 都是主要云提供商提供的强大无服务器计算平台。它们能有效地让你免受基础设施管理复杂性的困扰，使你能够将精力完全集中在 DevOps 任务上。

`AWS Lambda` 支持多种语言，并能与 AWS 服务无缝集成，提供由事件触发的自动扩展功能。

`Azure Functions` 增强了语言多样性，能无缝融入微软生态系统，并通过自动扩展进行扩展。

`Google Cloud Functions` 最初支持 Node.js，现在已支持 Python 和 Go 等语言，并能与 Google Cloud 服务顺利集成。

这三个平台都在事件驱动执行、自动扩展、与 SQL 和 NoSQL 数据库集成以及按需付费计费方面表现出色。虽然 `AWS Lambda` 拥有广泛的社区采用率，`Azure Functions` 在微软领域蓬勃发展，而 `Google Cloud Functions` 则优化了 Google 服务的集成。为你的用例选择合适的平台取决于云提供商偏好、语言熟练度、集成需求以及你现有的生态系统等因素，所有这些因素共同决定了能否成功开发无服务器应用程序。

然而，即使在你拥有无服务器计算的时代，理解 Linux 对所有 IT 工程师来说仍然是一项不可或缺的资产，特别是对于那些尚未探索 Linux 领域的新晋和经验丰富的网络工程师而言。Linux 在这些技术进步的基础设施中无处不在的影响力，进一步凸显了加深对 Linux 系统理解的必要性。这种洞察力对于能够熟练适应现代计算不断变化的格局至关重要。

## 总结

本章伊始，你下载了最新的 Ubuntu Server 22 可启动镜像，这是在 VMware Workstation 环境中配置专属虚拟机的关键一步。Ubuntu 是一款基于 Debian 的著名 Linux 发行版，以在 Linux 领域提供卓越的用户体验而闻名。虽然 Ubuntu Desktop 传统上是 Windows 用户进入 Linux 世界的门户，但本书采用了一种独特的方法。你通过最小化安装深入了解了 Ubuntu Server 22，然后出人意料地集成了图形用户界面（GUI），从而增强了实验环境的灵活性。将 Ubuntu Server 作为虚拟机安装的过程虽然直接，但对于 Linux 新手来说仍然存在许多挑战。到本章结束时，你已经熟练地从零开始安装了 Ubuntu Server 虚拟机。这种新掌握的技能不仅适用于定制特定的服务器配置，还涵盖了拍摄快照和巧妙创建虚拟机克隆的艺术。