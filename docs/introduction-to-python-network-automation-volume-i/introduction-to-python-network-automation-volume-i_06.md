# 6. 创建 Fedora Server 虚拟机

本章伊始，你下载了最新的 Fedora Server 38 可启动镜像，并在 VMware Workstation 环境中创建了一个 Fedora Linux 虚拟机。Fedora 是一个源自 Red Hat Linux 的社区驱动开发发行版，是 Red Hat Enterprise Linux（RHEL）的上游项目。它以其前沿的软件体验而闻名，是 Linux 新手入门的另一个热门选择。本章的重点是构建和定制 Fedora 38 Server，以满足实验要求。目标是通过根据特定需求定制服务器来丰富你的实验之旅。你还将学习如何恢复 root 用户遗忘的密码。后续章节将介绍各种 IP 服务，为服务器增加时间和文件存储功能。在阅读本章的过程中，你将获得从零开始定制 Fedora Server 虚拟机、修改主机名以及分配静态 IP 地址的实践经验。你还将掌握通过 `.ova` 文件为 GNS3 VM 创建虚拟机的方法。本章标志着你从 Windows 用户向 Linux 新手爱好者转变的第二步。

![](img/492721_2_En_6_Figa_HTML.jpg)

一个水平堆栈包含数字 1、2、3、4 和 5。标签 3 上有一个箭头。

在上一章中，你创建了一台 Ubuntu Server 机器，并学习了如何定制其设置，使其更适合你的实验环境。虽然你可以简单地克隆现有的 Linux 虚拟机来创建更多虚拟机，但这会阻碍你学习其他 Linux 发行版（如 Fedora）的基本操作。Fedora 及其姊妹 Linux 发行版 CentOS 和 RHEL 是最受 Linux 新手欢迎的操作系统之一。Linux 新手很可能从 Ubuntu 或 Fedora 开始他们的旅程，因为它们都提供了出色的图形用户界面，降低了 Linux 的入门门槛。因此，你将下载并安装第二个 Linux 发行版 Fedora。在第 8 章中，你还将学习如何将此服务器转变为具有多个 IP 服务的服务器，用于实验室测试。与上一章类似，你将搜索并下载可启动镜像，安装该镜像，然后创建另一个虚拟机。创建 Fedora 38 虚拟机后，你将通过 SSH 测试服务器的连接，并学习一种在 RHEL 风格的 Linux 服务器上管理网络适配器的简便方法。为了准备与 GNS3 的集成，你还需要为 VMware Workstation 下载正确版本的 GNS3 VM 文件。这样，使用下载的 GNS3 VM `.ova` 文件，可以提前创建 GNS3 VM，以便更顺畅地进行集成。但在开始虚拟机创建任务之前，我将快速澄清一些 Linux 术语和 Linux 发行版之间的关系，以扩展你的知识。

## 理解 Fedora、CentOS Stream 和 RHEL 之间的关系

本节以 Fedora、CentOS Stream 和 Red Hat Enterprise Linux（RHEL）为例，探讨它们之间的相互关联。首先，**Fedora** 是一个前沿的、社区驱动的 Linux 发行版，充当 **RHEL 的上游项目**。Fedora 以其不断提供前沿特性、技术和软件而闻名，本书撰写时的最新版本 Fedora 38 为用户提供了基于 RHEL 的 Linux 生态系统中的最新进展。它充当了新特性、想法和技术的试验场，这些内容有可能被 CentOS Stream 采用，并最终集成到 RHEL 9 中。虽然 Fedora 可能无法提供与 RHEL 相同的长期稳定性，但它为社区开发者提供了一个在 Linux 领域探索新可能性的环境。

**CentOS Stream** 扮演着中间角色，连接了 Fedora 的开发阶段与 RHEL 的稳定性。例如，CentOS Stream 9 **作为一个滚动发布的预览平台，展示了随后将被纳入后续 RHEL 9 版本中的特性**。这条途径允许用户在特性集成到 RHEL 9 之前预览即将到来的变化并提供反馈。此外，CentOS Stream 作为一个社区开发平台，支持创建与 RHEL 无缝集成的应用程序和解决方案。本质上，它充当了上游开发与企业级就绪之间的重要纽带。

**Red Hat Enterprise Linux（RHEL）** 是一个 **商业支持的企业级 Linux 发行版**，以其坚如磐石的稳定性、安全性和持续支持而闻名。RHEL 9 是这种稳定性的典范，旨在为关键任务环境提供可靠的操作系统。RHEL 由 IBM 旗下的软件公司 Red Hat 开发，受益于广泛的测试、认证和高级支持选项。寻求为其应用程序和服务提供可靠且良好支持平台的组织通常选择 RHEL 9。通常，RHEL 每六个月发布一次补丁版本升级，每三年进行一次主要版本变更。截至 2023 年，RHEL 10 正在开发中，计划在两年后发布。

换句话说，这三个 Linux 操作系统之间的相互作用如下：**Fedora 38 作为上游来源**，引入新的创新和概念。**CentOS Stream 9 弥合了 Fedora 和 RHEL 之间的差距**，提供了一个预览平台，并邀请对即将到来的 RHEL 修改做出贡献。最后，**RHEL 9 作为企业级就绪、商业支持的发行版，汲取了 Fedora 和 CentOS Stream 的发展成果**。它面向那些在订阅模式下寻求稳定性、安全性以及长期和技术支持的组织。与 Fedora 和 RHEL 之间的关系类似，由 Canonical 开发的 Ubuntu 与 Debian Linux 保持着相似的动态关系。

提示

**Linux 混乱？社区驱动、上游、下游、稳定、商业**

“Linux 混乱”指的是 Linux 生态系统多样且动态的本质。由于有成千上万的贡献者、发行版和项目，Linux 世界有时看起来可能很混乱。这种混乱也是 Linux 力量的源泉，因为它促进了快速创新、定制和协作。

**社区驱动**

Debian 和 RHEL 都具有强大的社区驱动元素。Debian 由一个庞大的志愿者和爱好者社区开发和维护。Debian 项目强调开放性、协作性和包容性，允许任何人为其发展做出贡献。

**上游**



在 Debian 和 RHEL 的语境中，“上游”指的是被整合到其发行版中的软件来源。Debian 从各个上游项目获取软件，并将其集成到自己的软件仓库中。RHEL 的上游来源包括 Fedora 等项目，它从这些项目中汲取了许多特性和创新。

**下游**

“下游”指的是基于上游来源成果构建的项目或发行版。以 Debian 为例，Ubuntu 是一个下游发行版，它以 Debian 为基础，并添加了自身的特性和修改。对于 RHEL 而言，CentOS Stream 作为一个下游发行版，用于预览即将推出的 RHEL 特性。

**稳定版**

Debian 和 RHEL 都提供稳定版。Debian 的稳定版侧重于可靠性、安全性和长期支持。RHEL 以其企业级的稳定性而闻名，使其成为寻求可靠平台的组织首选。

**商业版**

虽然 Debian 由志愿者社区维护并提供免费软件访问，但 RHEL 是由红帽公司开发的商业发行版。RHEL 提供专业支持、认证以及专为企业环境量身定制的高级功能。这种商业模式有助于为 RHEL 的开发和支持服务提供资金。

总之，Debian 和 RHEL 都体现了 Linux 生态系统的复杂性和活力。它们拥抱社区驱动的开发，利用上游来源，创建下游发行版，提供稳定版，并展示了具有不同侧重点和目标的商业模式。

## 下载并安装 Fedora Server 镜像

在 VMware Workstation 中下载并安装 Fedora 虚拟机（VM）的过程与安装 Ubuntu 22 服务器类似。与创建 Ubuntu 虚拟机一样，第一步是下载一个可引导的 Fedora 安装镜像文件，格式为 `.iso`（可引导）。在撰写本书时，最新版本是 38。如果你在之后阅读本书，可以下载 38 版本或更新的版本来学习本章。虽然近期 Fedora 版本的主要功能之间可能存在细微差异，但核心机制应保持一致。此外，值得注意的是，Fedora 38 可以与 CentOS Stream 9 或 RHEL 9 互换使用，仅在软件包支持方面有微小差异。尽管如此，考虑到 Fedora 作为 RHEL 系列中前沿版本的地位及其免费性质，强烈推荐使用，尤其是对于新手。

在开始之前，请确认你的互联网连接正常，然后按照以下步骤在 VMware Workstation 17 Pro 中创建并安装新的 Fedora 38 虚拟机。如果你选择下载并安装其他版本的 Fedora（或 CentOS Stream、RHEL），请放心，安装过程将几乎相同。第 8 章将深入探讨如何安装各种软件，将此服务器转变为一个多功能实验室中心和 Python 自动化服务器。请特别注意针对你特定 Fedora 版本的软件安装指南，因为不同版本之间的兼容性可能有所不同。这个 Fedora 虚拟机还可以作为你未来 IT 学习的多功能实验室服务器，服务于各种 IP 服务，以帮助你准备未来的 IT 认证，或用作概念验证实验室的基础。

扩展知识：

**叮咚，源代码关门了！**

随着 2018 年 IBM 以 340 亿美元收购红帽，CentOS 服务器的支持和开发领域出现了变化。CentOS 8 服务器的社区支持于 2021 年 12 月 31 日终止，将用户转向 CentOS 8 Stream 或更新版本。CentOS Stream 位于 Fedora 和 Red Hat Enterprise Linux 之间，作为 RHEL 的早期发布变体。在生产环境中使用 Stream 可能会导致红帽的支持问题，从而解除他们对旧版 CentOS 服务器版本的支持义务。然而，Stream 版本适用于实验室环境，能够满足大多数测试需求。2023 年 7 月，红帽宣布了一项关键决定，即仅向付费客户提供 RHEL 源代码，这影响了依赖 RHEL 代码的项目，如 AlmaLinux、Rocky Linux 和 Oracle Unbreakable Linux。这一调整破坏了免费兼容性，并对各种项目及其用户产生了影响。确实，IBM 决定锁上大门，将 RHEL 的源代码关在门后，禁止非付费客户参与这场盛大的代码揭幕。

首先，让我们从 Fedora 官方网站下载最新的 Fedora 安装 `.iso` 文件。

## 下载 Fedora 38 Server 镜像

| **#** | **任务** |
| --- | --- |
| ① | 在你常用的网络浏览器中，访问 Fedora 项目官方网站，点击网页上 Fedora Server 的 DVD iso 下载按钮（见图 6-1）。网址：[`https://fedoraproject.org/server/download/`](https://fedoraproject.org/server/download/)![](img/492721_2_En_6_Fig1_HTML.jpg)Fedora 服务器下载页面截图。底部突出显示了 Fedora Server 38。图 6-1Fedora 38 下载页面 |
| ② | 或者，你可以搜索 Fedora Linux 发布索引以获取任何旧版本。[`https://dl.fedoraproject.org/pub/fedora/linux/releases/`](https://dl.fedoraproject.org/pub/fedora/linux/releases/) |
| ③ | 下载完成后，你的文件将存储在用户名下的 `Downloads` 文件夹中。一旦你获得了可引导的 `.iso` 文件并准备就绪，请务必记住你保存它的位置。 |

## 安装 Fedora 38 Server

正如你在前一章所见，在 VMware Workstation 中创建新的 Linux 服务器虚拟机非常简单。然而，掌握使用不同可引导 ISO 镜像配置和安装各种服务器虚拟机的技能需要练习。此外，在没有图形用户界面的情况下熟练掌握基本的文本编辑和 Linux 操作系统导航，对于新手用户来说可能既耗时又颇具挑战性。

有关设置功能正常的 Fedora 38 Server 虚拟机的详细说明，请参阅我的 GitHub 页面上提供的补充安装指南，标题为 `Ch06_Create_a_Fedora_38_Server_VM.pdf`。本指南提供了在 Windows PC 上安装 Fedora 38 服务器的分步教程。

指南链接：

[`https://github.com/pynetauto/apress_pynetauto_ed2.0/blob/main/pre_installation_guides/Ch06_Create_a_Fedora_38_Server_VM.pdf`](https://github.com/pynetauto/apress_pynetauto_ed2.0/blob/main/pre_installation_guides/Ch06_Create_a_Fedora_38_Server_VM.pdf)

假设你已经成功遵循安装指南并安装了 Fedora 38 服务器，本章将基于你的 Fedora Server 虚拟机已启动并正常运行的前提继续。简而言之，现在你的 VMware Workstation 应该正在运行一个功能正常的 Fedora Server 38。

## 通过 SSH 访问 Fedora 38 Server

在 Fedora 38 中，无需修改任何设置即可使用 SSH 建立远程连接。默认情况下，允许普通用户使用 SSH 协议连接到服务器，但不允许 root 用户连接。要确认这一点，不要只听我的一面之词。你可以通过在 Windows 11 主机上启动 PuTTY 并建立到 Windows 11 主机的 SSH 连接来验证。



| **#** | **任务** |
| --- | --- |
| ① | 在您的 VMware Workstation 控制台上，使用 Linux 命令 `ip address show` 或 `ip add show` 确认您的 Fedora Server 通过 DHCP 获取的 IP 地址。在我的示例中，接口 `ens160` 分配的 IP 地址是 192.168.127.130。请注意，您的 IP 地址和 IP 地址子网可能与我的不同；请参见图 6-2。![](img/492721_2_En_6_Fig2_HTML.jpg)命令提示符窗口的截图。它运行了一组程序日志，显示了不同的 IP 地址和 IP 地址子网。图 6-2 `ip add show` 命令输出 |
| ② | 接下来，从您主机的 Windows 11 桌面打开 PuTTY，并输入您的 Fedora 38 虚拟机的 IP 地址。您已经确认了 IP 地址为 192.168.127.130。将该 IP 地址输入到 PuTTY 的“主机名（或 IP 地址）”字段中，如图 6-3 所示。![](img/492721_2_En_6_Fig3_HTML.jpg)PuTTY 配置对话框的截图。它列出了类别下的会话、终端、窗口和连接的展开视图。连接类型选择为 SSH，主机名已给出，并选择了“打开”按钮。图 6-3 PuTTY 登录界面 |
| ③ | 当出现 PuTTY 安全警报时，接受 rsa2 密钥并点击“接受”按钮（参见图 6-4）。![](img/492721_2_En_6_Fig4_HTML.jpg)PuTTY 安全警报对话框的截图。它显示了一条消息：该服务器的主机密钥未被缓存，并点击了“接受”按钮。图 6-4 Fedora 38 SSH 登录，接受 ssh-ed25519 服务器密钥 |
| ④ | 现在使用您的用户 ID 和密码确认 SSH 登录是否正常工作（参见图 6-5）。![](img/492721_2_En_6_Fig5_HTML.jpg)本地主机对话框的截图。它显示了登录名、ID、密码、Web 控制台以及上次登录的日期和时间。图 6-5 SSH 普通用户登录 |
| ⑤ | 如果您愿意，可以启动另一个 PuTTY 会话，这次以 root 用户身份登录。此时您尚未进行任何系统更改，如果尝试通过 SSH 以 root 用户身份登录，将会收到“访问被拒绝”的错误，如图 6-6 所示。![](img/492721_2_En_6_Fig6_HTML.jpg)本地主机对话框的截图。它显示了登录名、ID、密码以及“访问被拒绝”的消息。图 6-6 SSH root 用户首次登录尝试——访问被拒绝 |
| ⑥ | 现在返回到您的普通用户 SSH 会话，使用 vi 文本编辑器打开 `/etc/ssh` 目录下的 `sshd_config` 文件。您必须输入带有前导 `sudo` 的确切命令。[jdoe@localhost ~]$ **sudo vi /etc/ssh/sshd_config**使用上下箭头键定位到包含 `#PermitRootLogin prohibit-password` 的注释行。到达该行后，按 I 键启用 vi 编辑器的 INSERT 模式。*[为简洁起见省略]*#LoginGraceTime 2m#PermitRootLogin prohibit-password # 保留原始配置，通过添加前导 # 来禁用此行**PermitRootLogin yes** # 添加一行不带前导 ‘#’ 的新行#StrictModes yes#MaxAuthTries 6#MaxSessions 10*[为简洁起见省略]*注意：在接下来的章节中，您将掌握 vi 和 nano 文本编辑器的使用技巧。因此，如果此处提供的某些说明目前看起来不清楚，我鼓励您继续前进。只需跟着做，概念会在适当的时候变得更加清晰。 |
| ⑦ | 完成配置文件更改后，它应该看起来像图 6-7。使用 Esc 键进入命令模式。您会注意到屏幕底部出现冒号。在冒号旁边输入 `wq` 以写入并退出（保存、更改并关闭 vi）。![](img/492721_2_En_6_Fig7_HTML.jpg)本地主机对话框的截图。它运行了一组用于启用 root 用户 SSH 登录的程序日志。文本 w q 被输入到底部冒号的旁边。图 6-7 启用 root 用户 SSH 登录 |
| ⑧ | 运行 `sshd restart` 命令以使此更改生效。[jdoe@localhost ~]$ **sudo systemctl restart sshd**[sudo] password for jdoe: ******************* |
| ⑨ | 现在重新启动另一个 PuTTY 会话，第二次以 root 用户身份登录。这次系统将允许您以 root 用户身份登录。这违背了最佳实践，但您必须探索不同的设置，以便从您的实验环境中学习更多，从而能够在生产环境中执行最佳实践（参见图 6-8）。![](img/492721_2_En_6_Fig8_HTML.jpg)本地主机对话框的截图。它显示了第二次尝试登录的用户名、ID、Web 控制台以及上次登录的日期和时间。图 6-8 SSH root 用户第二次登录尝试 |

您现在已经完成了 Fedora 38 Server 的安装和初始定制。在深入探讨下一个主题之前，我想分享一些关于 Linux 操作系统的见解。

Linux 驱动着当今的云基础设施；眼见未必为实，这并非**运营**世界的全部真相。在互联网上快速搜索一下就会发现，与带有桌面界面的 Windows 操作系统相比，偏爱将 Linux 作为带有桌面界面的操作系统的 PC 用户比例相对较小。然而，在企业级和云服务领域，Linux 操作系统的采用率显著超过了 Microsoft Windows 操作系统。值得注意的是，Linux 系统在后端和云系统中获得了显著的发展势头。有时，您所看到的仅仅是冰山一角。在幕后，许多对用户而言抽象化的数字世界是由 Linux 操作系统而非 Windows 驱动的。尽管 Linux 持续壮大，但其影响力在很大程度上仍不为普通用户所见。对于踏上 IT 世界之旅的个人，尤其是行业新手来说，这是一个值得注意的事实。Linux 操作系统在企业级和云服务提供商层面的日益突出，可以为那些勤奋学习和掌握 Linux 操作系统的人提供大量的机会。

作为一个多年来一直担任网络工程师角色的人，我必须承认我非常习惯于我的 Windows 操作系统。遗憾的是，多年来我因抗拒扩展视野以涵盖 Linux 而感到内疚。当我开始自学 Python 编程时，这种模式发生了转变。在尝试使用 Windows 操作系统完成更复杂任务时遇到的限制和挑战，让我意识到在 Linux 平台上我的旅程会更加顺畅。在熟练掌握 Python 后，我发现网络自动化这一关键技能在 Linux 操作系统上天生就比在 Windows 操作系统上更流畅。尽管认识到学习 Linux 的重要性，我还是抗拒了很多年。**就像许多习惯于 Windows 并只倾向于其操作系统的 IT 专业人士一样，我经历了接受 Linux 时的典型心理障碍——否认、情绪抵触、认知失调、外部影响以及对偏好现实的依恋。** 然而，当专注于 Python 和网络自动化时，我终于接受了现实，开始了向 Linux 的转变，这涉及承认、理解、适应、情绪处理和整合。结论很简单：从我的错误中吸取教训；不要推迟学习 Linux。



## 遗忘 Fedora 38 的 root 用户密码恢复

令我惊讶的是，在输入 root 用户密码时出现了一个打字错误，导致我无法使用之前步骤中设定的 root 用户凭据访问系统。这一意外情况需要在 Fedora 38 平台上执行一次临时的密码恢复流程。有趣的是，忘记 root 用户密码的情况相当常见，Linux 管理员经常需要执行 root 用户密码恢复。

恢复 root 用户账户访问权限的方法因不同的 Linux 发行版而异，甚至在同一发行版的不同版本之间也可能不同。尽管如此，密码恢复过程的基本原理仍然是一致的。以下综合指南详细说明了如何在 Fedora 38 服务器上执行 root 用户密码恢复，该方法同样适用于 RHEL 9 和 CentOS 9 Stream。

你可以通过仔细遵循以下每个步骤来恢复 root 用户密码。

| **#** | **任务** |
| --- | --- |
| ① | 首先，你需要在开机自检（POST）阶段**编辑 GRUB 菜单中的启动项**。要开始此过程，请启动你的 Fedora 38 服务器。当 GRUB 屏幕出现时，按 `e` 键编辑当前选中的启动项，如图 6-9 所示。![](img/492721_2_En_6_Fig9_HTML.jpg)GRUB 2.06 版命令提示符的截图。列表中选中了 Fedora Linux 38 服务器。图 6-9 按 e 进入编辑启动参数 |
| ② | 接着，**启动进入紧急模式**并对启动参数进行微调。在随后的屏幕上，会显示一系列启动参数。导航到以 `linux ($root)/vmlinuz-6.2.9-300...` 开头的行，使用 **END** 键或组合键 **CTRL+e** 将光标移至该行末尾。在该行末尾追加 `rw init=/bin/bash`，如箭头所示，与图 6-10 中的示例一致。![](img/492721_2_En_6_Fig10_HTML.jpg)GRUB 2.06 版命令提示符的截图。用箭头高亮显示了在该行末尾追加 `rw init=/bin/bash` 以启动进入紧急模式。图 6-10 更改启动参数在行尾追加额外配置后，**按 CTRL+x 或 F10 启动进入紧急模式**。 |
| ③ | 系统重新启动后，按照步骤重置被遗忘的 root 用户密码。通过运行 `passwd` 命令来重置 root 用户的密码，如图 6-11 所示。![](img/492721_2_En_6_Fig11_HTML.jpg)GRUB 2.06 版命令提示符的截图。它运行了一系列程序日志来启动命令列表，以重置 root 用户密码并使用 `touch` 命令更新时间戳。图 6-11 重置 root 用户密码并使用 `touch` 命令更新 `.autolabel` 时间戳 |
| ④ | 成功重置 root 密码后，继续执行 `touch /.autolabel` 命令。此命令用于在系统下次重启时更新并激活 SELinux 重新标记，如图 6-12 所示。![](img/492721_2_En_6_Fig12_HTML.jpg)GRUB 2.06 版命令提示符的截图。它运行了一系列程序日志来启动命令列表，以执行 `touch /.autolabel` 命令。该命令更新并激活 SELinux 重新标记。图 6-12 执行 `touch /.autolabel` 命令注意：SELinux 代表“安全增强型 Linux”。它是 Linux 操作系统中实现的一种安全机制，用于为进程和用户提供细粒度的访问控制和强制访问控制（MAC）。 |
| ⑤ | 最后，通过运行 `exec /sbin/init` 命令退出单用户模式并初始化剩余的启动过程，如图 6-13 所示。![](img/492721_2_En_6_Fig13_HTML.jpg)GRUB 2.06 版命令提示符的截图。它运行了一系列程序日志来启动命令列表，该列表执行 `exec /sbin/init` 命令并更新认证信息。图 6-13 SELinux 重新标记等待 SELinux 重新标记过程完成，这需要几分钟时间，具体取决于文件系统的大小、SSD 的速度以及系统时钟速度。如果你只看到 Plymouth 启动画面，只需按 ESC 键即可查看 SELinux 的进度。 |
| ⑥ | 文件系统重新标记过程完成后，系统将重新启动。随后，你将能够使用恢复的 root 密码登录你的 Fedora 系统，如图 6-14 所示。![](img/492721_2_En_6_Fig14_HTML.jpg)GRUB 2.06 版命令提示符的截图。它运行了一系列程序日志，允许用户使用恢复的 root 密码登录 Fedora 系统。图 6-14 使用新恢复的密码以 root 用户身份登录 |

你现在已成功在 Fedora 38 中重置了 root 用户密码。Fedora 37、36 和 35 上的 root 用户密码恢复过程是相同的。有关早期 Fedora 操作系统版本的 root 用户密码恢复的详细指南，请参阅特定版本的 Fedora 文档。

## 更改 Fedora 服务器的主机名

你可能已经注意到，Fedora 服务器的主机名仍然是 `localhost`，而不是 `f38s1`。与 Ubuntu 服务器的过程不同，更新 Fedora 服务器的主机名需要使用单个命令进行手动干预，然后注销并重新登录。如果你之前没有设置过主机名，可以按照以下步骤进行设置：

| **#** | **任务** |
| --- | --- |
| ① | 运行 `sudo hostnamectl set-hostname <服务器名称>` 命令，将你的 Fedora 服务器的主机名更改为 `f38s1`。`[jdoe@localhost ~]$` **sudo hostnamectl set-hostname f38s1**`[sudo] password for jdoe:` ******************* |
| ② | 使用 `logout` 或 `exit` 命令注销当前会话。`[jdoe@localhost ~]$` **logout** |
| ③ | 重新登录。注意服务器名称已正确更新。`login as:` **jdoe**`jdoe@192.168.127.130's password:` *******************`Web console: https://localhost:9090/ or https://192.168.127.130:9090/``Last login: Sat Aug 19 13:37:05 2023 from 192.168.127.1``[jdoe@f38s1 ~]$` |



## 管理 Fedora Linux 上的网络适配器

如果你需要修改 Linux 服务器上的网络设置，例如为 Fedora 服务器分配静态 IP 地址，以防止 DHCP 租约到期后 IP 发生变化，在生产环境中通常使用静态 IP 地址。这种做法消除了对 DHCP 的依赖，并提高了运行稳定性。可以通过不同的方法来实现这一点。在 Fedora（Red Hat/CentOS）服务器上配置静态 IP 地址主要有两种方法。第一种方法是通过终端控制台使用 `nmcli` 命令，而第二种方法则依赖于 `nmtui`，这是一个图形用户界面工具。为简单起见，你可以使用第二种方法，但这样你只会了解其中一半的方法，因此我将引导你使用这两种方法为 Fedora 服务器分配静态 IP 地址。你可以选择其中任何一种方法来设置静态 IP 地址，但熟悉这两种技术对你是有益的。如果你以 root 用户身份登录，可以在命令中省略 `sudo`。

请随意使用你喜欢的方法来配置静态 IP 地址。

### 方法 1：使用 nmcli（命令行）分配静态 IP

| **#** | **任务** |
| --- | --- |
| ① | 首先，使用标准的 `nmcli` 命令检查由 VMnet8 DHCP 服务配置的 `f38s1` 的网络设置。你将在后续步骤中确认信息，并硬编码 IP 地址、默认网关和 DNS 信息。`[jdoe@f38s1 ~]$` **nmcli device**`DEVICE  TYPE      STATE                   CONNECTION``ens160  ethernet  connected               ens160``lo      loopback  connected (externally)  lo``[jdoe@localhost ~]$` **nmcli device show ens160**`GENERAL.DEVICE:                         ens160``GENERAL.TYPE:                           ethernet``GENERAL.HWADDR:                         00:0C:29:05:BC:8C``GENERAL.MTU:                            1500``GENERAL.STATE:                          100 (connected)``GENERAL.CONNECTION:                     ens160``GENERAL.CON-PATH:                       /org/freedesktop/NetworkManager/ActiveConnection/2``WIRED-PROPERTIES.CARRIER:               on``IP4.ADDRESS[1]:                         192.168.127.130/24``IP4.GATEWAY:                            192.168.127.2``IP4.ROUTE[1]:                           dst = 192.168.127.0/24, nh = 0.0.0.0, mt = 100``IP4.ROUTE[2]:                           dst = 0.0.0.0/0, nh = 192.168.127.2, mt = 100``IP4.DNS[1]:                             192.168.127.2``IP4.DOMAIN[1]:                          localdomain``IP6.ADDRESS[1]:                         fe80::20c:29ff:fe05:bc8c/64``IP6.GATEWAY:                            --``IP6.ROUTE[1]:                           dst = fe80::/64, nh = ::, mt = 1024` |
| ② | 运行以下一系列 `nmcli` 命令来分配静态 IP 地址、设置默认网关、设置 DNS 服务器、设置域名，并将 IP 分配方式更改为手动（静态）。然后关闭并重新启动网络接口以应用更改。`[jdoe@f38s1 ~]$` **sudo nmcli connection modify ens160 ipv4.addresses 192.168.127.130/24**`[sudo] password for jdoe:` *******************`[jdoe@f38s1 ~]$` **sudo nmcli connection modify ens160 ipv4.gateway 192.168.127.2**`[jdoe@f38s1 ~]$` **sudo nmcli connection modify ens160 ipv4.dns 192.168.127.2,8.8.8.8**`[jdoe@f38s1 ~]$` **sudo nmcli connection modify ens160 ipv4.dns-search pynetauto.com**`[jdoe@f38s1 ~]$` **sudo nmcli connection modify ens160 ipv4.method manual**`[jdoe@f38s1 ~]$` **sudo nmcli connection down ens160; sudo nmcli connection up ens160**注意：如果你以 root 用户身份运行这些命令，可以从每个命令中删除 `sudo` 一词。 |
| ③ | 使用 `nmcli device show` 命令验证更改。`[jdoe@f38s1 ~]$` **nmcli device show ens160**`GENERAL.DEVICE:                         ens160``GENERAL.TYPE:                           ethernet``GENERAL.HWADDR:                         00:0C:29:05:BC:8C``GENERAL.MTU:                            1500``GENERAL.STATE:                          100 (connected)``GENERAL.CONNECTION:                     ens160``GENERAL.CON-PATH:                       /org/freedesktop/NetworkManager/ActiveConnection/3``WIRED-PROPERTIES.CARRIER:               on``IP4.ADDRESS[1]:                         192.168.127.130/24``IP4.GATEWAY:                            192.168.127.2``IP4.ROUTE[1]:                           dst = 192.168.127.0/24, nh = 0.0.0.0, mt = 100``IP4.ROUTE[2]:                           dst = 0.0.0.0/0, nh = 192.168.127.2, mt = 100``IP4.DNS[1]:                             192.168.127.2``IP4.DNS[2]:                             8.8.8.8``IP4.SEARCHES[1]:                        pynetauto.com``IP6.ADDRESS[1]:                         fe80::20c:29ff:fe05:bc8c/64``IP6.GATEWAY:                            --``IP6.ROUTE[1]:                           dst = fe80::/64, nh = ::, mt = 1024` |

### 方法 2：使用 nmtui（GUI）分配静态 IP

在学习了通过命令行方法为 Fedora 服务器分配静态 IP 地址的过程后，你现在将探索另一种方法：使用 `nmtui` 工具的图形用户界面（GUI）方法。这种技术与命令行方法同样强大；然而，需要注意的是，对于 GUI 方法，需要互联网连接来安装用于配置服务器网络设置的必要软件包。因此，你仍然需要知道如何从命令行配置 IP 设置，因为并非所有服务器都能访问互联网以获取软件包仓库。



| **#** | **任务** |
| --- | --- |
| ① | 如果你使用最小化软件包选项安装了 Fedora Server，则需要先安装 `nmtui` 工具才能使用。首先验证系统上是否已安装 `NetworkManager-tui` 软件包。`[jdoe@f38s1 ~]$` **rpm -q NetworkManager-tui**`package NetworkManager-tui is not installed` |
| ② | 使用以下命令快速安装 `NetworkManager-tui` 软件包。`[jdoe@f38s1 ~]$` **sudo dnf install NetworkManager-tui -y**`[sudo] password for jdoe:` ********************[...为简洁起见已省略]*`Installed:``NetworkManager-tui-1:1.42.8-1.fc38.x86_64          newt-0.52.23-2.fc38.x86_64          slang-2.3.3-3.fc38.x86_64``Complete!` |
| ③ | 现在，你可以从 VMware Workstation 控制台或 PuTTY SSH 会话中执行 `nmtui` 命令。只需输入 `sudo nmtui` 并按键盘上的 Enter 键。`[jdoe@f38s1 ~]$` **sudo nmtui** |
| ④ | 当 Fedora 的 NetworkManager TUI 出现时，选择“编辑连接”，如图 6-15 所示。![](img/492721_2_En_6_Fig15_HTML.jpg)Fedora Network Manager TUI 窗口的截图。它列出了一个下拉菜单供选择选项，其中“编辑连接”选项被高亮显示。图 6-15Fedora 配置，启动 NetworkManager TUI |
| ⑤ | 选择 `ens160`，并使用 Tab 键或方向键选择 <edit>选项，如图 6-16 所示。</edit>![](img/492721_2_En_6_Fig16_HTML.jpg)Fedora 配置窗口的截图。它列出了以太网下的一个下拉菜单，其中选择了 `ens160` 选项，并且“编辑”选项被高亮显示。图 6-16Fedora 配置，选择网络适配器 |
| ⑥ | 点击 IPv4 配置部分右侧的“自动”选项，并将其更改为“手动”。然后，点击右侧的“显示”选项，如图 6-17 所示。![](img/492721_2_En_6_Fig17_HTML.jpg)Fedora 配置窗口的截图显示了“编辑连接”界面。它列出了配置下的一个下拉菜单，其中选择了“手动”选项。图 6-17Fedora 配置，选择手动配置 |
| ⑦ | 参考方法 1 中提供的详细信息，输入你的服务器 IP 地址、默认网关 IP 地址、DNS 和域信息。请注意，你的 IP 地址方案和域名可能与本示例中给出的不同。请根据你的设置进行必要的调整以确保准确性。输入详细信息后，向下滚动并选择 <OK>，按照图 6-18 所示的示例操作。![](img/492721_2_En_6_Fig18_HTML.jpg)Fedora 配置窗口的截图显示了“编辑连接”界面。在 IPv4 配置下选择了地址、网关、DNS 服务器和搜索域，并点击了“确定”按钮。图 6-18Fedora 配置，保存手动更改 |
| ⑧ | 按 Tab 键向下导航并选择 <Back> 返回初始 TUI 界面，如图 6-19 所示。![](img/492721_2_En_6_Fig19_HTML.jpg)Fedora 配置窗口的截图显示了以太网菜单下的一个下拉菜单。选择了 `ens160` 选项并点击了“返回”按钮。图 6-19Fedora 配置，“返回”选项 |
| ⑨ | 选择“退出”，然后选择 <OK> 保存更改并退出应用程序，如图 6-20 所示。![](img/492721_2_En_6_Fig20_HTML.jpg)Fedora 配置窗口的截图显示了 Network Manager TUI 界面。它列出了一个下拉菜单供选择选项。选择了“退出”选项并点击了“确定”按钮。图 6-20 Fedora 配置，保存并退出 TUI |

现在，你已经掌握了在 Fedora Server 上安装 `nmtui` 软件包和配置静态 IP 地址的知识。此时，请花些时间思考如何在未来的实验室中使用此服务器，并考虑一些有助于实验室体验的工具。与 Windows 不同，Linux 将真正的权力赋予管理员，并且可以为你提供更多的自由和灵活性。将此服务器视为一块空白的画布，随时准备迎接你的创意项目。一旦你对 Fedora Server 的当前设置感到满意，**我建议为其当前状态创建一个快照，如图** **6-21** **所示。**

接下来，为了迎接即将到来的 GNS3 集成，你将学习如何使用 OVA 文件创建虚拟机。这是建立虚拟机的另一种方法。OVA（开放虚拟化归档）文件是 VMware Workstation 和 Oracle VM VirtualBox 使用的一种虚拟设备格式。本质上，OVA 文件是一个打包单元，包含多个共同定义虚拟机的文件。此编译包括一个 OVA 描述符文件、可选的清单 (.MF) 和证书文件，以及其他相关组件。简而言之，OVA 文件充当一个预配置的 VM 模板，由另一位 VM 管理员精心准备，以便能够即时部署指定的服务器。你的下一步是从 GNS3 GitHub 仓库下载一个 GNS3 VM OVA 文件，然后通过导入此文件来创建一个 GNS3 VM。此操作是为即将在第 10 章进行的 GNS3 安装和集成所做的准备。因此，**切勿忽略此处详述的 GNS3 VM 创建过程**。

![](img/492721_2_En_6_Fig21_HTML.jpg)

f38s1 对话框的截图显示了拍摄快照的界面。给出了名称和描述，并选择了“拍摄快照”按钮。

图 6-21

为 f38s1 拍摄快照

## 通过导入 .ova 文件创建 GNS3 VM

GNS3 VM .`ova` 文件由社区开发者在 [`www.gns3.org`](http://www.gns3.org) 上精心维护，用于建立一个虚拟机，该虚拟机托管在 GNS3 应用程序中运行的网络、安全和系统镜像。这个特定的服务器是一个基于 Ubuntu Linux 的应用服务器，其设计目的是分担运行 GNS3 的物理主机的处理负载。其目的是确保模拟的 GNS3 设备无缝运行，而不会对底层物理主机造成任何中断。一个有趣的惊喜等待着：GNS3 VM 的能力不仅限于模拟路由器、交换机和防火墙。它还可以作为托管容器化 Linux 服务器等的平台。GNS3 是开源的，每个人都可以使用。在本书中，我在 Windows 11 上使用 VMware Workstation 17 Pro，这需要为 Windows 兼容性定制的软件。在撰写本章时，最新的 GNS3 版本是 v2.2.42，你将在本书中使用该版本。本书所需的两个 GNS3 文件是安装程序（`GNS3-2.2.42-all-in-one.exe`）和包含 `GNS3.VM.VMware.Workstation.2.2.42.zip` 文件的 .`ova` 文件。到本书发布时，将会有更新版本的 GNS3 文件，因此请下载最新版本用于你的安装和任务，因为较新的版本往往提供增强的性能并修复许多现有错误。

无论如何，对于本节，你只需要第二个文件，其中包含 .`ova` 文件。要下载最新的 GNS3 VM .`ova` 文件，请访问 [`https://github.com/GNS3/gns3-gui/releases`](https://github.com/GNS3/gns3-gui/releases)。下载 GNS3 VM 文件和创建 GNS3 VM 的步骤如下所述：



| **#** | **任务** |
| --- | --- |
| ① | 首先，导航至 GNS3 的官方 GitHub 页面（此处已提供链接以方便您操作）。从该位置下载 GNS3 VM 文件。建议下载该文件的最新版本。具体来说，在编写本书时可用的最新版本是 `GNS3.VM.VMware.Workstation.2.2.42.zip`。您必须下载此文件并解压缩。您可以通过以下 URL 访问 `GNS3/gns3-gui` GitHub 仓库：[`https://github.com/GNS3/gns3-gui/releases`](https://github.com/GNS3/gns3-gui/releases) |
| ② | 导航到您的 `Downloads` 文件夹，并在同一位置解压 `GNS3.VM.VMware.Workstation.2.2.42.zip` 文件。 |
| ③ | 现在返回您的 VMware Workstation 17 Pro，选择 **文件** ➤ **打开…**，如图 6-22 所示。![](img/492721_2_En_6_Fig22_HTML.jpg)VMware Workstation 的截图。文件菜单下显示一个下拉列表，其中“打开”选项被点击。右侧面板显示 Workstation Pro 17，包含创建新虚拟机、打开新虚拟机和连接到远程服务器的选项。图 6-22VMware Workstation；选择文件菜单下的“打开…”选项 |
| ④ | 找到解压后的 GNS3 VM `.ova` 文件，选中该文件，然后点击“打开”。参见图 6-23。`.ova` 文件的路径应类似于以下内容，但请将用户名替换为您自己的。`C:\Users\<您的用户名>\Downloads\GNS3.VM.VMware.Workstation.2.2.42`![](img/492721_2_En_6_Fig23_HTML.jpg)一个打开文件窗口的截图。GNS3 VM 已被选中，并点击了“打开”按钮。图 6-23VMware Workstation，打开 GNS3 VM .ova 文件 |
| ⑤ | 在随后的窗口中，点击“导入”按钮以启动 GNS3 VM 导入过程。您可以将存储路径保留在默认位置。请参考图 6-24 获取指导。![](img/492721_2_En_6_Fig24_HTML.jpg)一个导入虚拟机对话框的截图。新虚拟机的名称为 GNS3 VM，已选择存储路径，并点击了“导入”按钮。图 6-24VMware Workstation，GNS3 VM 导入此过程需要几秒钟，请等待导入完成。 |
| ⑥ | GNS3 VM 现已成功创建在您的 VMware Workstation 17 Pro 中，并可供使用。此时，无需对此 VM 执行任何进一步操作。但需要注意的是，要使此 VM 正常运行，您需要继续安装和集成 GNS3 软件。您将在后续章节中执行此任务。请参考图 6-25 了解上下文。![](img/492721_2_En_6_Fig25_HTML.jpg)GNS3 VM 工作站窗口的截图。在“我的计算机”下选中了 GNS3 VM 选项，并显示了 GNS3 VM 下的信息。它列出了设备、描述以及虚拟机详细信息。图 6-25VMware Workstation，GNS3 VM 已安装 |

您已完成本章所有必要任务。不过，如果您碰巧跳过了为 Fedora `f38s1` 服务器创建快照的步骤，我强烈建议您现在执行此操作。这一预防措施将有助于避免在出现任何意外问题时完全重建服务器。

## 总结

在本章中，您下载、安装并创建了一个 Fedora 虚拟机。您学习了如何启用 root 用户 SSH 登录，以及如何恢复遗忘的 root 用户密码。您掌握了使用命令行（`nmcli`）和图形界面（`nmtui`）两种方法为 Fedora 服务器网络接口分配静态 IP 地址的过程。此外，您还学习了如何从 `.ova` 文件创建虚拟机，这为后续章节中 GNS3 和 IOS/CML OS 的集成奠定了基础。因此，您现在拥有了两个最流行的 Linux 虚拟机，并根据您的需求亲手定制了这些 Linux 服务器。第 7 章将深入探讨 Linux 基础知识，第 8 章将涵盖 IP 服务应用程序安装以及 Linux 服务器上的更多自定义配置。

## 故事时间 3：虚拟机监控程序的起源

![](img/492721_2_En_6_Fig26_HTML.jpg)

一张 Cisco Catalyst 6500 WSC 6513 E 交换机的照片，它看起来像一个巨大的单元，采用了多个 OSI 层，并配备了监控模块和路由器。

图 6-26

Cisco Catalyst 6500 WS-C6513-E 交换机

在前面的章节中，您深入了解了两种不同的虚拟化程序，分别归类为 Type-1 和 Type-2 虚拟机监控程序。云计算、无服务器架构以及各种“即服务”概念的兴起源于硬件、软件、虚拟化和容器化技术的快速发展。虚拟化使得在单个主机上创建多个虚拟硬件实例成为可能。这些实例，即虚拟机（VM），拥有自己的操作系统和应用程序，模拟完整的计算机自主运行。虚拟机优化了资源利用率并隔离了工作负载，但由于模拟完整的硬件，它们也需要大量资源。另一方面，容器化是一种轻量级的虚拟化形式，它将应用程序和依赖项打包在一起。容器共享主机操作系统内核，同时保持独立的用户空间，提供了效率、可移植性和一致性。这种方法避免了完整的操作系统模拟，将应用程序、库和配置捆绑在一起，以便在不同环境中一致运行。

术语“hypervisor”源自“hyper”和“visor”。“Hyper”源于希腊语，意为“之上”，而“visor”源自古盎格鲁-法语，意为“隐藏”。它类似于“supervisor”（监督者），表示“监督者的监督者”，其中“hyper”在语言学上的权重比“super”更强。想象一个假设的 DC 漫画超级英雄，名叫“Hyperman”。如果被引入，Hyperman 的力量甚至会超越超人。

要理解虚拟化，可以将虚拟机监控程序想象成发动机润滑油。正如发动机由各种运动部件组成，虚拟机监控程序通过减少较小部件之间的摩擦和磨损，促进虚拟机在主机服务器上无缝运行。虚拟机监控程序向虚拟机隐藏真实的硬件，使它们能够像物理服务器一样运行，同时以虚拟机监控程序管理的文件形式存在。这类似于构建一个虚假的环境，虚拟机在软件基础设施上运行。

一些传统环境仍然使用带有监控模块的 Cisco 6500/4500 系列企业交换机和 Cisco 9000 系列交换机，这些模块充当路由器、交换机或两者兼有（见图 6-26）。它们支持多个 OSI 层，反映了思科早期基于硬件的虚拟化尝试。当代产品如 Nexus 3K/5K/6K/7K/9K 交换机和 Enterprise 9K 交换机具有 Python API 和 Python 2.7.2 或更新版本。内置的 Python 版本具有一定的功能限制。更多信息可在思科官方网站上获取：[`www.cisco.com`](http://www.cisco.com)。



