# 7. Linux 基础 I – Linux 文件与目录精通

在本章中，你将深入 Linux 的核心，探索那些能让你自信地导航和操作文件系统的基本概念与命令。你将首先通过处理目录和文件的基本命令来磨练技能，从而轻松地创建、移动、复制和删除它们。在此过程中，你还会揭开隐藏文件和目录的神秘面纱，了解它们在 Linux 生态系统中的重要性。随着学习的深入，你将发现 `ls` 命令的强大之处，这是一个能提供文件和目录丰富信息的通用工具。你将钻研脚本创建与执行的艺术，掌握编写 Python 应用程序并使其可执行的知识。为了进一步提升你的 Linux 能力，你将探索配置系统网络设置的复杂性，从 IP 地址到主机名，确保系统稳定性和高效通信。到本章结束时，你的 Linux 技能将得到精炼，使你能够自如地导航、管理和定制你的 Linux 环境。那么，让我们踏上这段旅程，解锁 Linux 的全部潜力，在这里，命令行是你的画布，文件系统是你的游乐场。

![](img/492721_2_En_7_Figa_HTML.jpg)

一个图表，包含 1、2、3、4、5 几个部分，其中第 3 部分有一个蛇形符号。

## 为网络自动化构建坚实的 Linux 基础

在这个关键章节中，你将深入 Linux 的世界，掌握阅读本书后续内容所需的基本技能。虽然我理解并非所有读者都立志成为 Linux 管理员，但在你继续 Python 网络自动化之旅时，建立扎实的 Linux 基本任务和简单管理基础至关重要。这些知识在生产环境中不可或缺，因为 Linux 管理员通常对授予 Linux 专业领域之外的人员（包括微软 Windows、网络、安全和 DevOps 管理员）访问权限持谨慎态度。

你的旅程将从探索 Linux 早期开发中的起源开始。接着，本章将揭示 Linux 目录和文件结构的复杂性，为你提供该操作系统基础知识的坚实立足点。然后，你将把注意力转向两个重要的 Linux 文本编辑器：经典且强大的“vi”和更用户友好的“nano”。掌握这些文本编辑器是自信地驾驭 Linux 环境的关键。

本章标志着职业生涯中的一个变革性步骤，因为你将从熟悉的 Windows 桌面过渡到未知的 Linux 命令行领域。然而，如果你之前的经验主要围绕企业网络设备（如路由器、交换机和防火墙），那么你的过渡可能会更顺利，因为许多此类设备仍然通过命令行界面提供更精细的配置控制。在本章中，精心设计的动手练习将引导你逐步掌握文件和目录管理的要点。这些练习旨在赋予你力量，让你能够充分利用 Linux 终端的潜力，并将 Linux 文本编辑器用作无需 GUI（图形用户界面）即可操作目录和文件的通用工具。

到本章结束时，你将具备熟练导航 Linux 终端并自信处理文件和目录的能力。这项新获得的技能是你 Python 网络自动化之旅成功的第一张门票。那么，让我们一起踏上这段 Linux 冒险之旅，解锁命令行的力量。

警告

**停下！你的 Linux 服务器准备好了吗？**

本章假设你已经认真完成并实现了第 1 章至第 6 章中概述的所有必要任务。本书是为大多数读者设计的顺序学习方式，这有助于未来的工程师和现任工程师成为全面发展的专业人士，正如第 1 章开头所讨论的那样。你的任务涉及使用你之前在前几章中安装和配置的 Ubuntu 22 和 Fedora 38 虚拟服务器。如果你尚未完成虚拟机（VM）的安装和定制，**我强烈建议你返回前面的章节，完成虚拟机的创建**。

设置 Linux 服务器的详细指南可以从我的 GitHub 仓库获取：

URL: [`https://github.com/jdoe/apress_jdoe_ed2.0/tree/main/pre_installation_guides`](https://github.com/pynetauto/apress_pynetauto_ed2.0/tree/main/pre_installation_guides)

在本章中，你将通过使用 Fedora 和 Ubuntu 服务器虚拟机来理解 Linux 基础知识。图 7-1 描绘了本章所需的逻辑实验拓扑。两台 Linux 服务器都需要运行并连接到 192.168.127.0/24 子网上的 VMnet8（NAT）网络。同时，你的 Windows 主机应通过家庭路由器网络连接到互联网。通常，家庭网络在局域网（LAN）内运行，使用 192.168.0.0/24 或 192.168.1.0/24 本地子网。但是，如果你采用了自定义设置，则需要修改 IP 地址方案以匹配你的网络配置。你的 VMnet8 网络子网的第三个八位组可能与图 7-1 中显示的不同。如果是这种情况，你将在指定子网的范围内操作，或者你可以通过 VMware Workstation 的虚拟网络编辑器调整 VMnet8 子网。此操作可确保你的工作 NAT 子网也在 192.168.127.0/24 子网内运行。

![](img/492721_2_En_7_Fig1_HTML.jpg)

一幅插图，连接了互联网与具有 IP 地址的家庭路由器或网关、具有主机 PC 和 Windows 11 操作系统的真实 NIC IP、具有 IP 地址的 VMnet8 NAT 网关 DHCP、VMware WS 17 Pro，以及一个具有 IP 地址的 VMnet8 虚拟化网络，该网络连接到 u22s1 和 f38s1。

图 7-1

第 7 章逻辑网络拓扑



## 为何要学习 Linux？

本章致力于学习 Linux 基础知识。你将了解 Linux 的历史、不同类型的 Linux 发行版、基本的文件和目录管理，以及如何使用 vi/nano 文本编辑器进行基本的 Linux 管理。无论你是否已深耕于 IT 行业，或正渴望投身其中，“我为何要学习 Linux？”这个问题可能曾在你脑海中闪过，尤其是如果你是一位忠实的 Windows 用户。答案很简单：学习 Linux 能提升你作为 IT 专业人士的技能组合，无论你的专长是网络、安全、系统、云还是软件工程。令人惊讶的是，尽管 Linux 已存在超过三十年，UNIX 存在超过半个世纪，但 IT 行业仍然面临精通 Linux 管理的专业人才短缺的问题。这意味着，对于那些在所选 IT 领域基础上扎实掌握 Linux 管理的人来说，将有更多的就业机会。

诚然，从 Microsoft Windows 用户的角度来看，在短时间内过渡并掌握 Linux 操作系统可能是一项具有挑战性的任务。告别 Windows 及其图形用户界面的想法可能令人望而生畏。然而，如果你已经精通 Linux，那么你已经走在了前列。二十多年前，我曾收到一位导师的建议，去探索 Linux 并可能追求 Linux 管理员的职业生涯。那时，我的重心是 Cisco 网络、统一通信和 Windows，因此将 Linux 学习搁置了。直到 2015 年我开始涉足 Python 编程时，我才后悔没有更早听从导师的建议。这段个人经历凸显了 Linux 对 IT 工程师的重要性。许多专业人士，尤其是网络、安全和微软工程师，在不知不觉中忽视了 Linux，重蹈了我曾经犯过的错误。我分享这个故事是为了鼓励 Windows 用户对 Linux 的潜力保持开放态度。不要让这个机会从你身边溜走。

尤其是在企业、云和数据中心层面，很大一部分应用服务器运行在基于 Linux 的操作系统上。无论是亚马逊云服务（AWS）、Facebook 还是谷歌云，这些服务器都需要一个安全、可靠的操作系统来持续运行。在过去 18 年中，随着容器化、云计算、大数据、人工智能（AI）和机器学习（ML）的兴起，Linux 服务器的使用量激增。随着越来越多的系统从 Windows 迁移，Linux 在企业 IT 和数据中心环境中的普及率持续增长。促成这一趋势的因素有很多，包括与 Windows 服务器相比，Linux 具有成本效益、卓越的可靠性、可扩展性、安全性以及无与伦比的灵活性。在幕后，Linux 已成为塑造我们数字生活的新常态。

拓展知识：

**了解适用于 Linux 的 Windows 子系统 (WSL)**

访问 Microsoft Windows 文档站点以阅读有关 WSL 的更多信息。

网址：[`https://learn.microsoft.com/zh-cn/windows/wsl/about`](https://learn.microsoft.com/zh-cn/windows/wsl/about)

即使对于最忠实的 Windows 用户来说，情况也已经发生了变化。微软发布了内置 Linux 内核支持和适用于 Linux 的 Windows 子系统 (WSL) 的 Windows 版本，为在 Windows 10/11 桌面环境中学习 Linux 开辟了途径。你可以轻松地从 Microsoft Store 访问各种 Linux 发行版，从而弥合两个世界之间的鸿沟。

以下“拓展知识”部分展示了通过快速谷歌搜索获得的有趣数据，旨在让你了解截至 2023 年 Linux 在行业内的当前使用情况。

拓展知识：

**Linux 持续影响我们的生活**

根据 2023 年的研究，Linux 的主导地位得以展现，它运行着全球近 97% 的顶级网络服务器。这种惊人的主导地位得到了 Twitter、Yahoo、Amazon 和 eBay 等备受推崇平台的认可，使 Linux 成为电子商务企业操作系统的首选。在未来市场预测中，全球 Linux 行业预计将从 2023 年的 38.9 亿美元激增至 2027 年的 156.4 亿美元，到 2029 年将达到 221.5 亿美元。Linux 拥有庞大的用户群，全球约有 3280 万人使用它。值得注意的是，即使是太空探索行业，也有 65 次 SpaceX 飞行依赖于 Linux 的强大功能。

在企业服务器市场，Red Hat Enterprise Linux (RHEL) 控制着全球 Linux 服务器市场 33.9% 的份额。奇怪的是，尽管许多专业开发人员更喜欢 Windows 桌面而非 Linux 桌面，但大约 47% 的专业开发人员正在使用 *nix 类操作系统。然而，当焦点转向数据中心的服务器时，Linux 胜出，在网络服务器领域占据了高达 96.3% 的使用份额。Ubuntu 是一种对桌面用户更友好的 Linux，占据了 32.8% 的市场份额。在使用方面，Linux 驱动着惊人的 85% 的智能手机，并运行着 90% 的顶级网络服务器。

揭开人口统计的细节可以发现，截至 2023 年 7 月，80% 的 Linux 管理员是男性。女性占 Linux 内核 Git 贡献者的 9.9%，约有 330 名女性开发者积极参与 Linux 的发展。仅在美国就有超过 200 万个 Ubuntu 网站，这突显了 Linux 影响的广度。在全球桌面操作系统市场的更广泛背景下，Windows 是主导力量，其次是 macOS 和 Linux。尽管 Linux 是第三大最流行的操作系统，但它在幕后数据中心（云计算）中的技术影响力仍然不可否认，其应用范围从智能手机到空间站。

延伸阅读：

[`https://www.zdnet.com/article/linux-has-over-3-of-the-desktop-market-its-more-complicated-than-that/`](https://www.zdnet.com/article/linux-has-over-3-of-the-desktop-market-its-more-complicated-than-that/)

[`https://www.cbtnuggets.com/blog/certifications/open-source/why-linux-runs-90-percent-of-the-public-cloud-workload`](https://www.cbtnuggets.com/blog/certifications/open-source/why-linux-runs-90-percent-of-the-public-cloud-workload)

如果你在企业网络行业工作了一段时间，你将对 Cisco 技术最为熟悉。仅以 Cisco 为例，大约 20 年前，Cisco 的大多数网络、安全和语音服务应用服务器都基于 Windows 2000 和 2003。一个很好的例子是 Cisco 的 IP PABX 服务器，即 Cisco CallManager（版本 3 和 4.1），它最初构建在 Windows 2000 服务器上。其他例子包括旧的 UCCX、UCCE 和 CiscoWorks 服务器；它们都使用 Windows 服务器作为基础平台。然而，在 2010 年，Cisco 决定放弃 Windows 服务器，转而采用设备模式；它将其许多应用服务器迁移到了基于 Red Hat 的 Linux 操作系统上。Cisco 放弃 Windows 服务器转而选择 Linux 的决定，符合 2010 年 IT 发展的趋势。此外，在 Juniper 和 Palo Alto 的核心操作系统中也可以找到 Linux 操作系统的改编版本，例如 Junos 和 Palo Alto 的 PAN-OS 产品；它们都使用 Linux 作为其基础操作系统。



如前所述，Linux 相较于 Windows 的一些关键优势包括稳定性、高安全性和较低的拥有成本。Linux 是一种高效的企业级操作系统，所有 IT 工程师都必须学习并将其应用于工作中。诚然，并非所有人都想以 Linux 系统管理员为生，但你必须掌握足够的知识，才能在未来的十年中保持竞争力。在本书中，你将学习足够的 Linux 基础知识，以便能够轻松完成基本的实验任务。如果你打算专业学习 Linux 并成为一名 Linux 系统管理员，你可以系统地学习 Red Hat 9 认证，例如先学习 RH124（红帽系统管理 I）和 RH134（红帽系统管理 II），然后再尝试 RH294（红帽系统管理 III）。在本书中，你将学习从 RH124 和 RH134 中精选的 Linux 内容，以及我博客中的一些内容，以便入门 Linux，并侧重于 Python 网络自动化任务。

要了解一项技术，从一点历史或它的起源开始总是好的。让我们从一些 Linux 历史开始，了解可用的不同类型的 Linux 发行版，学习 Linux 文件和目录结构，并掌握 vi 和 nano 文本编辑器，以便在没有图形用户界面（GUI）辅助的情况下完成操作。但万一你出于某种原因需要 GUI，Ubuntu 服务器上已经提供了可选的基于 GUI 的 Linux 桌面。你需要在 Ubuntu 和 Fedora Linux 服务器上完成基本的学习任务。让我们加速前进吧。

## Linux 的起源

在开始探索 Linux 的起源之前，有必要认识到它与 UNIX 之间紧密的联系。Linux 的许多基础特性都直接受到 UNIX 的影响，因此 Linux 社区常将 UNIX 和 Linux 统称为 *nix 类操作系统。在你理解 Linux 的旅程中，让我们迅速探索 Linux 发展中的关键里程碑，然后概述当今使用的各种 Linux 发行版。为方便起见，表 7-1 概述了从 1969 年到 2023 年的初期发展亮点。如需进一步了解 Linux 的创立并查看其他时间线，你可以访问以下维基百科页面：[`https://en.wikipedia.org/wiki/Linux`](https://en.wikipedia.org/wiki/Linux)。

表 7-1

Linux 发展时间线

| **年份** | **Linux 发展亮点** |
| --- | --- |
| 1969 | UNIX 由肯·汤普森、丹尼斯·里奇、道格拉斯·麦基尔罗伊和乔·奥桑纳在 AT&T 实验室开发。 |
| 1971 | UNIX 首次用汇编语言编写。 |
| 1973 | 丹尼斯·里奇用 C 语言重写 UNIX。 |
| 1983 | 理查德·斯托曼发起 GNU 项目。 |
| 1984 | 完成与 UNIX 完全兼容的软件系统。自由软件开发启动。 |
| 1985 | 理查德·斯托曼创立自由软件基金会。 |
| 1989 | 引入通用公共许可证（GNU）。 |
| 1990 | 为操作系统开发了许多程序。 |
| 1991 年 8 月 25 日 | 21 岁的芬兰学生林纳斯·本纳第克特·托瓦兹公开宣布了 Linux 内核的免费版本。1991 年的 Linux 内核在 GNU GPL 许可证下发布。 |
| 1992 | Linux 内核 0.12 版本发布。 |
| 1994 | 开发出第一个稳定版本，Linux 内核 1.0 版本。 |
| 1996 | 2.0 内核系列启动，引入了高级特性。 |
| 1998 | 网景公司将其 Communicator 网络浏览器的源代码作为开源发布，催化了开源运动。 |
| 2001 | 引入 Linux 2.4 内核，改进了可扩展性并支持更大的系统。 |
| 2005 | 发布 Linux 内核 2.6 版本，性能显著增强，硬件支持得到改进。 |
| 2011 | 推出 Linux 3.0 内核系列，改进了电源管理和硬件支持。 |
| 2015 | Linux 内核集成到从移动设备到超级计算机的各个行业。 |
| 2018 | 引入 Linux 4.0 内核系列，提供高级特性和优化。 |
| 2020 | Linux 在云计算、物联网设备和 AI/ML 应用中持续增长和采用。 |
| 2023 | Linux 在多个技术领域保持主导地位，为关键基础设施和服务提供动力。 |

*来源：* [`https://en.wikipedia.org/wiki/Linux`](https://en.wikipedia.org/wiki/Linux)

从表 7-1 可以明显看出，Linux 的起源与 UNIX 紧密交织。这种密切的传承关系表明 Linux 的语法和操作与 UNIX 有相似之处。在林纳斯·托瓦兹于 1991 年发布免费的 Linux 内核之后，涌现了大量 Linux 发行版，它们通常在 GNU 许可证下分发。这些发行版用途各异——有些面向商业应用，有些则面向社区或个人使用。值得注意的是，许多 Linux 发行版都具备支持商业应用的能力。然而，某些发行版更进一步，成为了出色的桌面版本。一个典型的例子是 Ubuntu 桌面，它不仅为各种业务功能提供了强大的平台，还提供了令人印象深刻的桌面体验。



表 7-2 列出了自 2017 年以来最受欢迎的 12 种 Linux 发行版及其各自的一些特性。如果你需要在企业基础设施中使用 Linux 操作系统，最推荐的 Linux 系统是 Red Hat Enterprise Server。如果你必须将其用于工作和学习，Ubuntu、CentOS 和 Debian 是极其灵活且用户友好的 Linux 发行版。在这三种非常流行的 Linux 发行版中，Ubuntu 拥有最用户友好的特性，如果需要，它还提供了出色的图形用户界面，是初学者的绝佳选择。请注意，Ubuntu 是 Debian 的一个衍生版。CentOS 使用与 Red Hat 和 Fedora 相同的 Linux 内核和软件。这里提到的三种 Linux——Red Hat、CentOS 和 Fedora——是相同的 Linux 发行版，仅在美学上略有差异。Fedora 是 Red Hat 的开发版本。Red Hat 是面向大型企业的企业级商业化 Linux，而 CentOS 是 Red Hat 的开源版本。Fedora 提供最新的测试版软件，但缺乏 CentOS 和 Red Hat Linux 的稳定性。因此，在学习 Linux 时，对于 Red Hat 衍生版，任何版本的 CentOS 服务器或 CentOS Stream 都应该是你的首选 Linux 发行版。开源版与商业版 Linux 的主要区别在于，你是从供应商支持团队获得全面的技术支持，还是从 Linux 开发者社区获得尽力而为的支持。现在快速查看表 7-2，找到你想要使用的 Linux 发行版。大多数 Linux 软件在个人使用时是免费的，没有商业限制。

表 7-2

2023 年排名前 12 的 Linux 服务器发行版

| **排名** | **Linux 发行版** | **操作系统衍生版** | **用户技能水平** | **优势** |
| --- | --- | --- | --- | --- |
| 1 | Ubuntu Server | 基于 Debian | 中级 | 性能、稳定性、灵活性、数据中心支持、安全性 |
| 2 | Red Hat Enterprise Linux (RHEL) | 基于 Fedora | 高级 | 供应商支持、性能、安全性、云和物联网支持、数据和虚拟化支持 |
| 3 | SUSE Linux Enterprise Server | 基于 RPM | 中级 | 开源、稳定性、安全性、云服务支持 |
| 4 | Rocky Linux | 基于 RHEL | 中级 | 免费社区支持；与 RHEL 相同（不含标志），与 RHEL 完全兼容 |
| 5 | Almalinux OS | 基于 RHEL | 中级 | 免费、开源、社区驱动，旨在替代 CentOS Linux |
| 6 | CentOS Stream | 基于 RHEL | 中级 | RHEL 的稳定开源衍生版，专注于与 RHEL 上游协作 |
| 7 | Debian | 基于 Debian | 中级到高级 | 免费、开源、稳定性、教育性，适用于商业、政府和非政府组织使用 |
| 8 | Oracle Linux (Oracle Enterprise Linux) | 基于 RHEL | 高级 | 免费、开源，适用于离线云、中小企业和企业使用，支持云和数据中心 |
| 9 | Mageia | 基于 Mandriva | 中级 | 免费、稳定、安全、社区支持，提供一系列软件，包括对 MariaDB 的支持 |
| 10 | ClearOS | 基于 RHEL/CentOS | 中级到高级 | 开源、支持中小企业，适用于商业用途，提供网络网关和服务器支持、Web 服务器支持 |
| 11 | Arch Linux | 其他 | 高级 | 开源、简洁、优化的性能、稳定性、灵活性 |
| 12 | Slackware Linux | 基于 Slackware | 高级 | 免费、开源、最接近 UNIX 系统、简洁、稳定 |

*来源：* [`https://www.tecmint.com/linux-server-distributions/`](https://www.tecmint.com/linux-server-distributions/)

## 理解 Linux 环境

Linux 是一个安装在物理或虚拟机上，供个人或商业使用的操作系统。Linux 桌面版和 Linux 服务器版的主要区别在于图形用户界面。Linux 服务器通常安装用于向用户或企业提供特定服务，并且通常由精通 Linux 命令的 Linux 管理员管理。为了获得更好的性能、稳定性和更高的安全性，Linux 通常只安装最少的软件。

除了这个区别之外，Linux 桌面版和服务器版对于每个 Linux 操作系统的发行版本都使用相同的基础内核。如前面章节所示，你可以选择在 Linux 服务器上安装图形用户界面。在本书的前面部分，为了学习和方便，你在 Ubuntu Linux 服务器上安装了一个桌面。随着你对 Linux 及其命令行越来越熟悉，你会慢慢远离图形用户界面，并能够仅使用命令行来运行所有基本的 Linux 管理任务。你会发现，在 Linux 中，一切都是由文件和目录组成的；它是一个免费、开源且非常灵活的操作系统。再次强调，如果你习惯于通过命令行界面管理 Cisco 或 Juniper 设备，那么你会感到得心应手。即使你没有 Cisco 网络背景或完全没有 Linux 经验，你也能够跟上；我试图涵盖 Linux 最基础的知识（RH124 级别），以便你可以运行实验，完成你的第一次 Python 网络自动化之旅。

## 理解 Linux 目录和文件格式

前面，你简要了解了 Linux 的发展时间线，并了解了流行的 Linux 发行版类型。接下来，让我们快速了解一下 Linux 的目录结构。在 Linux 中，所有内容都以文本形式编写并保存在各个目录中。由于 Windows 操作系统也可以追溯到 *nix 的根源，因此 Windows 的文件和文件夹结构是相似的。但是 Linux 没有像 Windows 那样的 `C:` 盘；相反，它有根文件夹，即 `/`。图 7-2 描绘了一般的 Linux 目录结构以及通常驻留在每个目录中的文件类型。当然，你可以像在 Windows 操作系统中一样创建自定义目录和文件。查看图 7-2，如果你忘记了每个目录的用途，可以将其作为参考点。现阶段你不必全部记住，但可以浏览一下任何吸引你注意力的有趣内容。随着你越来越多地使用 Linux，你会更加熟悉目录结构以及属于各个目录的文件类型。

![](img/492721_2_En_7_Fig2_HTML.jpg)

一个水平图表，分为根目录、用户二进制文件、引导加载程序文件、设备文件、配置文件、主目录、系统库、可移动设备、挂载目录、可选附加应用程序、进程信息、系统二进制文件以及另外 4 个，每个都带有各自的斜杠命令和描述。

图 7-2

典型的 Linux 目录和文件结构

提示

**Linux 目录结构具有相似性**

图 7-2 描绘了标准的 Linux 目录结构。虽然各种 Linux 发行版在目录和文件安排上可能略有不同，但它们总体上保持一致的框架。

图 7-3 显示了 Fedora 38 服务器的根目录。仔细检查并比较列出的目录，注意它们与图 7-2 中描绘的布局有着惊人的相似之处。

![](img/492721_2_En_7_Fig3_HTML.jpg)

f 38 s l 目录根目录的截图。它有几列几行的数据，包括日期、时间和命令。

图 7-3

Fedora 38 Linux 目录示例



## vi 与 nano

你已经对典型的 Linux 目录和文件结构有了初步了解。现在，让我们深入探讨 Linux 文件和目录管理的领域。精通 Linux 的读者可能会想：“为什么这里要重点教授 vi 文本编辑器的使用？”如果你是一位经验丰富的 Linux 用户，可以随意跳过本章。但是，请务必在进入第 9 章之前，先阅读第 8 章，以便在 Fedora 38 服务器（`f38s1`）上安装各种 IP 服务。对于那些几乎没有接触过 Linux 的读者来说，在进入下一章之前，掌握 vi（可视化编辑器）和 nano 是绝对必要的。熟悉 Linux 文本编辑器至关重要，因为它能让你主要通过终端控制台或命令行完成任务。

在 Linux 服务器上，其本质很大程度上围绕着文本文件，因此需要熟练掌握终端控制台来进行日常管理。简而言之，你必须熟悉 Linux 的文件结构，并通过命令行掌握文件和目录管理。在 Linux 服务器上执行任务时，你的意图应该清晰，期望的结果也要明确。熟练使用 Linux 文本编辑器是深入学习 Python 的基石。由于基于脚本的编码需要在你偏好的文本编辑器中花费大量时间，因此这项技能变得至关重要。

毫无疑问，Linux 存在多种文本编辑器，但 vi 是大多数现代 Linux 系统上的标准配置。要精通 Linux，掌握 vi 不仅是一种选择，更是一种必需。vi 在黑色背景下的操作确实不够友好，这可能会给 Linux 新手带来挑战。让我们一劳永逸地揭开 vi 编辑器的神秘面纱，这样你就能告别它最初可能带来的恐惧感。

在本章中，鼓励你使用 vi 以及辅助文本编辑器 nano 来探索文件和目录管理。nano 以其伪图形布局迎合初学者，是另一个值得了解的 Linux 文本编辑器。与 vi 不同，它可能并非在所有 Linux 发行版中都预装，但熟悉两者都是有益的。请记住，学习使用 vi 不仅仅是一个选项；在客户生产环境中监督企业服务器和网络设备时，它可能是你唯一的手段。

首先，你将学习使用 vi 文本编辑器，它将成为你主要的 Linux 文本编辑工具。随后，你将熟练掌握 nano 文本编辑器，它为你的文本工作提供了另一种选择。**这种双重掌握将赋能你的 Linux 之旅，使你能够在 Linux 生态系统中熟练地导航、操作并提高生产力。**

## vi 简介

Linux 中 vi 的起源可以追溯到其前身 UNIX。在 Linux 中，vi 与其 UNIX 版本非常相似，揭示了 Linux 操作系统及其应用程序的共同血统。vi 代表“可视化编辑器”，它通过将命令和插入功能分离，使用两种不同的模式来防止意外编辑。vi 在两种模式下运行：

*   **命令模式：** 打开文件时，vi 以此模式启动。在此模式下输入的每个字符都作为修改打开文本文件的命令。

*   **插入模式：** 此模式用于编辑。在插入模式下，输入的每个字符都会添加到文件的文本中。按 Esc 键退出插入模式并返回命令模式。

此外，vi 的命令模式提供了许多有用的命令，尽管你只需要几个就能上手。表 7-3 列出了基本但非常有用的 vi 命令。通过练习，你的手指甚至会在你的大脑之前记住这些命令。

表 7-3

vi 文本编辑器基本命令

| **vi 命令** | **描述** |
| --- | --- |
| ***基本*** |
| `vi` | 打开 vi 文本编辑器 |
| `i` | 进入插入模式 |
| `Esc` | 退出插入模式 |
| `:x` | 不保存更改退出 vi |
| `:q 或 :q!` | 退出或强制退出 |
| `:w` | 保存更改 |
| `:wq 或 :wq!` | 保存更改并退出 |
| ***移动*** |
| `j` | 光标向下移动一行 |
| `k` | 光标向上移动一行 |
| `h` | 光标向左移动一个字符 |
| `l` **(小写 L)** | 光标向右移动一个字符 |
| `0` **(零)** | 光标移动到当前行首 |
| `$` | 光标移动到当前行尾 |
| `w` | 光标移动到下一个单词的开头 |
| `b` | 光标移回前一个单词的开头 |
| `:0` | 光标移动到文件的第一行 |
| `:n` | 光标移动到第 `n` 行 |
| `:$` | 光标移动到文件的最后一行 |
| ***复制/粘贴*** |
| `dd` | 剪切（删除）行 |
| `p` | 在光标后粘贴 |
| `P` | 在光标前粘贴 |
| ***撤销*** |
| `u` | 撤销上一次更改 |
| ***搜索文本*** |
| `/string` | 向前搜索文本中出现的 `string` |
| `?string` | 向后搜索文本中出现的 `string` |
| `n` | 移动到搜索字符串的下一个匹配项 |
| `N` | 移动到搜索字符串的上一个匹配项 |

在浏览了表 7-3 大约五次并记住了一些 vi 的关键命令之后，你现在可以启动 VMware Workstation 并建立到 Fedora 或 Ubuntu 服务器的 SSH 连接，为本章的第一个练习做准备。在实际生产环境中，系统管理员通常通过 PuTTY、Tera Term 或 SecureCRT 等 SSH 客户端远程连接到 Linux 服务器和网络设备。选择哪个 Linux 服务器无关紧要。即使你在单机环境中操作并使用虚拟机，也请将你的服务器视为远程 Linux 服务器，将你的主机 Windows 操作系统视为远程客户端。让我们开始练习基本的 vi 和 Linux 命令。

## vi 基础

对一些人来说，掌握 vi 的使用可能是他们 Linux 之旅中的第一个障碍。然而，对另一些人来说，vi 只是他们技能库中又一个可以自豪地加入的工具。通过练习，对 vi 的熟悉程度会不断提高，推动你培养出熟练的 Linux 管理技能。

提示

**当你看到 <ENTER> 时，请按下你的回车键！**

在输入每个 Linux 命令后，必须按下键盘上的回车键来执行该命令。在练习的某些部分，当指示你按下回车键时，你可能会在最后一个命令后面看到 **<ENTER>**，后面跟着一个空格。这表示你需要实际按下键盘上的回车键。

示例如下：`:wq <ENTER>`

这表示一旦你输入了 `:wq`，你必须随后按下物理回车键来执行该命令。

对于以下练习，你将建立 SSH 连接，以用户 `jdoe` 的身份登录到 Fedora 服务器 `f38s1`（192.168.127.130）。

注意 1：你的 IP 地址方案可能与本书不同，请使用你的服务器 IP 地址。

注意 2：如果你在前一章中没有更新主机名，你的主机名将显示为 `localhost`。



| **#** | **练习** |
| --- | --- |
| ① | 验证当前工作目录（`pwd`），创建一个名为 `ex_vi` 的新工作目录（`mkdir`）。然后列出（`ls`）当前工作文件夹的内容，并导航（`cd`）到 `ex_vi` 目录。最后，再次确认当前工作目录（`pwd`）。目标：熟练掌握检查、创建和导航到新目录的操作。`[jdoe@f38s1 ~]$` **pwd**`/home/jdoe``[jdoe@f38s1 ~]$` **ls**`[jdoe@f38s1 ~]$` **mkdir ex_vi**`[jdoe@f38s1 ~]$` **ls**`ex_vi``[jdoe@f38s1 ~]$` **cd ex_vi**`[jdoe@f38s1 ex_vi]$` **pwd**`/home/jdoe/ex_vi` |
| ② | 当文本文件在 vi 中打开时，你会注意到这是一个极简的文本编辑器。vi 最令人兴奋的地方在于应用程序底部显示的文件名和行号信息。尝试在键盘上输入一些内容；在命令模式下你无法输入任何内容。前往下一个练习，向该文件添加数据（文本）。你可以通过输入 `vi filename` 然后按回车键来创建一个新文件。目标：学习如何创建/打开一个文件。`[jdoe@f38s1 ex_vi]$` **vi file01.txt**当新文件打开时，你会看到空行，每行都有一个波浪号（`~`），底部有一行显示文件名和新文件的状态。*[...为简洁起见省略]*`~``~``"file01.txt" [New]                                0,0-1          All` |
| ③ | 如果你想在文本文件中输入文本，必须首先进入插入模式。按键盘上的 I 键进入 `--INSERT--` 模式。如果你在左下角看到 `--INSERT--`，说明 vi 已准备好接收你的输入。目标：学习如何在 vi 中进入插入模式。按键盘上的 `I` 键。*[...为简洁起见省略]*`~``~``-- INSERT --                                     0,1           All` |
| ④ | 现在向该文件输入一些文本，然后按键盘上的 Esc 键退出插入模式并返回命令模式。按下 Esc 键后，查看左下角。`-- INSERT --` 从屏幕上消失，你进入了 Ex 模式。现在输入 `:wq` 或 `:wq!` 并按回车键，保存更改并退出 vi。目标：学习如何在 vi 中通过按 `:wq <ENTER>` 来写入、保存和退出文件。**Python lives in the jungle.****Also, python lives on my computer.****Have a Pythonic Day!**`~`**:wq <ENTER>** |
| ⑤ | 与上一个示例类似，在对文件进行更改后，你通常希望在退出 vi 的同时保存修改后的文件。退出 vi 的另一种方法是在命令模式下输入 `:x`。目标：学习在 vi 中保存并退出文件的另一种方法。`Python lives in the jungle.``Also, python lives on` **your** `computer``.``Have a Pythonic Day!``~`**:x <ENTER>** |
| ⑥ | 退出 vi 并返回 Linux 终端控制台后，执行 `ls`（列表）命令，然后使用 `cat`（连接）命令显示 `file01.txt` 的内容并验证更改。目标：学习列出（`ls`）当前目录中的文件，并在 vi 中查看文件内容。`[jdoe@f38s1 ex_vi]$` **ls**`file01.txt``[jdoe@f38s1 ex_vi]$` **cat file01.txt**`Python lives in the jungle.``Also, python lives on your computer.``Have a Pythonic Day!` |
| ⑦ | 现在你将学习几个新的 Linux 命令来执行以下任务。你将学习如何以 sudo 用户身份登录，检查当前工作目录，找到你的文本文件，将文件复制到根目录，然后返回普通用户模式。你刚刚看到了本章后续内容的一瞥。目标：学习以 root 用户身份登录，检查文件是否存在，搜索文件，并将文件复制到 root 用户文件夹。`[jdoe@f38s1 ex_vi]$` **pwd**`/home/jdoe/ex_vi``[jdoe@f38s1 ex_vi]$` **su -**`Password:` *******************`[root@f38s1 ~]#` **pwd**`/root``[root@f38s1 ~]#` **ls file01***`ls: cannot access 'file*': No such file or directory``[root@f38s1 ~]#` **find / -name file01***`/home/jdoe/ex_vi/file01.txt``[root@f38s1 ~]#` **cp /home/jdoe/ex_vi/file01.txt ~/**`[root@f38s1 ~]#` **ls**`anaconda-ks.cfg  file01.txt``[root@f38s1 ~]#` **find / -name file01.txt**`/root/file01.txt``/home/jdoe/ex_vi/file01.txt` |

### 在 vi 中重新打开文件

在这里你将练习在 vi 中重新打开和关闭文件。

| **#** | **任务** |
| --- | --- |
| ① | 如果你是从上一个练习继续的，那么你应该仍处于 root 用户模式。使用 `su – username` 返回用户模式。检查当前工作目录，然后移动到原来的 `ex_vi` 目录。将 username 替换为你自己的用户名。现在你应该回到用户的主目录，并位于 `ex_vi` 目录中。目标：学习如何以普通用户身份重新登录。`[root@f38s1 ~]#` **su - jdoe**`[jdoe@f38s1 ~]$` **pwd**`/home/jdoe``[jdoe@f38s1 ~]$` **ls**`ex_vi``[jdoe@f38s1 ~]$` **cd ex_vi**`[jdoe@f38s1 ex_vi]$` **pwd**`/home/jdoe/ex_vi` |
| ② | 要重新打开一个现有文件，只需输入 `vi` 后跟文件名。如果你误打开了一个文件且不想做任何更改，只需输入 `:q` 并按回车键。目标：学习重新打开现有文件，并在不修改文件的情况下从 vi 中退出（退出）。`[jdoe@f38s1 ex_vi]$` **ls**`file01.txt``[jdoe@f38s1 ex_vi]$` **vi file01.txt**`Python lives in the jungle.``Also, python lives on your computer.``Have a Pythonic Day!``~`*[...为简洁起见省略]*`~`**:q** `<ENTER>` |
| ③ | 如果你打开了文件，进入了插入模式并开始编辑文件，但决定不保存更改就退出，可以使用 `:q!`。在此示例中，第四行添加了“Goodbye.”，但你希望放弃它并不保存更改就退出。目标：学习在修改文件后退出。`[jdoe@f38s1 ex_vi]$` **vi file01.txt**`Python lives in the jungle.``Also, python lives on your computer.``Have a Pythonic Day!``Goodbye.&#124;``~`**:q!** `<ENTER>`注意，如果你修改了文件，但只使用 `:q` 和回车键，vi 会提示你在 `:q` 后添加 `!`。`Python lives in the jungle.``Also, python lives on your computer.``Have a Pythonic Day!``Goodbye.``~``E37: No write since last change (add ! to override)       4,8       All` |
| ④ | 要在不打开 vi 的情况下查看文件内容，可以使用 `cat`、`more` 或 `less` 命令。尝试所有三个命令。运行 `more` 和 `less` 命令后，你可以使用 Ctrl+Z 键退出应用程序。目标：学习使用 `cat`、`more` 和 `less` 命令查看文件内容。`[jdoe@f38s1 ex_vi]$` **cat file01.txt**`Python lives in the jungle.``Also, python lives on your computer.``Have a Pythonic Day!``[jdoe@f38s1 ex_vi]$` **more file01.txt***[...为简洁起见省略]*`[5]+  Stopped                 more file01.txt` `<Ctrl + Z>``[jdoe@f38s1 ex_vi]$` **less file01.txt***[...为简洁起见省略]*`[6]+  Stopped                 less file01.txt` `<Ctrl + Z>` |



### 在 vi 中复制和粘贴一行

你可以使用 `dd` 在 vi 中复制一行，并使用 `p` 键将内容粘贴到光标位置的下一行。或者使用 `P` 键将内容粘贴到光标位置的上一行。这个操作很容易记住。请尝试使用 `p` 键粘贴到光标下方，使用 `P` 键粘贴到光标上方。

| **#** | **任务** |
| --- | --- |
| ① | 再次在 vi 中打开 `file01.txt`。将光标移动到第三行，因为你将要剪切第三行。目标：在 vi 命令模式下移动光标。`Python lives in the jungle.``Also, python lives on your computer.``&#124;Have a Pythonic Day!`                      *# 光标行，将光标置于 'H' 处*`~``"file01.txt" 3L, 86B                    3,1           All` |
| ② | 连续按两次 D 键 (`dd`)。此操作将剪切光标所在的行。目标：使用 `dd` 剪切活动行上的字符串。`Python lives in the jungle.``&#124;Also, python lives on your computer.`                                     *# 剪切操作后，光标上移一行*`~``~``"file01.txt" 3L, 86B                       3,1           All` |
| ③ | 现在按 `P` 键将 “Have a pythonic day!” 粘贴到 “Also, python lives on my computer.” 之前。你已成功交换了第二行和第三行。目标：将复制的行粘贴到光标位置的上一行。`Python lives in the jungle``.``&#124;Have a Pythonic Day!               # 按 <Shift + p> 输入大写 P，执行粘贴操作。``Also, python lives on your computer.``~``"file01.txt" 3L, 84C                       2,1           All` |
| ④ | 现在你想在第四行添加相同的句子。将光标移动到第三行位置。目标：向下移动光标。`Python lives in the jungle.``Have a Pythonic Day!`                                                               *# 光标行*`&#124;Also, python lives on your computer``.``~``"file01.txt" 3L, 84C                   3,1           All` |
| ⑤ | 这次按 `p` 键将 “Have a Pythonic day!” 粘贴到第三行下方。目标：将复制的行粘贴到光标位置的下一行。`Python lives in the jungle.``Have a Pythonic Day!``&#124;Also, python lives on your computer.`                               *# 光标行*`Have a Pythonic Day!``~``4,1           All` |
| ⑥ | 现在按一次 Esc 键，然后使用 `:wq` 保存更改并退出 vi。目标：保存更改并退出 vi。`Python lives in the jungle.``Have a Pythonic Day!``Also, python lives on your computer``.``Have a Pythonic Day!``~`*[...为简洁起见省略]*`~`**:wq** `<ENTER>` |
| ⑦ | 使用 `cat file01.txt` 命令检查结果。`[jdoe@f38s1 ex_vi]$` **cat file01.txt**`Python lives in the jungle.``Have a Pythonic Day!``Also, python lives on your computer.``Have a Pythonic Day!` |

### 在 vi 中撤销上一步操作

如果操作失误，你可以在命令模式下使用 `:u` 撤销上一步操作。

| **#** | **任务** |
| --- | --- |
| ① | `:u` (撤销) 是最基本的命令之一，因为它允许你撤销上一步操作。在 vi 中，它像一个开关，可以撤销和重做最近的操作。首先，重新打开 `file01.txt`，并在 `--INSERT--` 模式下在第五行输入一些内容。我在第五行输入 “You can do it!”。目标：学习在 vi 中撤销上一步操作。`Python lives in the jungle.``Have a Pythonic Day``!``Also, python lives on your computer.``Have a Pythonic Day!`**You can do it!**`&#124;`                                                               *# 光标行*`~``-- INSERT --                                                All` |
| ② | 按 Esc 键退出插入模式并返回命令模式。输入 `:u` 并按键盘上的 Enter 键以撤销上一步操作。`Python lives in the jungle.``Have a Pythonic Day!``Also, python lives on my computer.``Have a Pythonic Day!&#124;`                                                               *# 光标移动行*`~`*[...为简洁起见省略]*`~``1 line less; before #1  18 seconds ago              4,20          All`一旦你输入 `:u` 并按 Enter 键，你刚刚添加的第五行将被移除（撤销），并且光标位置将移动到第四行的末尾。 |
| ③ | 使用 `:qa` 命令退出会话。 |

提示

**在 Windows 上探索 gvim**

一些文本编辑器用户对 vi 编辑器有着强烈的吸引力，以至于他们选择安装 vi 的 Windows 改编版，名为 *gvim*。然后他们在 Windows 环境中使用 gvim 作为他们偏爱的文本编辑器。虽然可能需要一段适应期，但许多新手发现 vi 逐渐变得更具吸引力。如果你有兴趣探索 gvim，可以在以下网址下载：[`https://www.vim.org/download.php`](https://www.vim.org/download.php)。

### 在 vi 中搜索文本

vi 编辑器在其命令模式下提供了强大的字符串搜索功能。要定位特定字符串，只需使用 `/string` 命令。这个便捷功能在处理 Cisco IOS `show` 命令时也可用。例如，假设你在 Cisco 路由器上执行 `show run` 命令。在这种情况下，使用 `/line vty` 将快速将你移动到感兴趣行的末尾。

| **#** | **任务** |
| --- | --- |
| ① | 在 vi 中打开 `file01.txt` 文件。你可以使用字符串在文本中搜索。将光标位置移动到顶部，然后在命令模式下输入 `/python`。搜索词将被高亮显示。请记住，python 中的 p 是小写字母，因此此搜索区分大小写。注意，只有第三行的单词 `python` 被高亮显示。目标：学习在 vi 中搜索字符串并在文本文件中导航。`Python lives in the jungle.``Have a Pythonic Day!``Also, python lives on my computer.``Have a Pythonic Day!``~`**/python**`&#124;`                                                                                            *# 光标行*按一次 Enter 键移动到字符串 `Python` 的第一次出现位置。光标移动到搜索到的单词的第一个字母。 |
| ② | 现在将 `/python` 替换为带大写 P 的 `/Python`。注意，单词 `Python` 在三行不同的行上被高亮显示。如果你有多个这样的选中项，并且光标位于最上面一行的第一个字符处，你可以使用 Enter 键向下移动到下一个选中项。`Python lives in the jungle.``Have a Pythonic Day!``Also, python lives on my computer.``Have a Pythonic Day!``~`**/Python**`&#124;`                                                                                             *# 光标行* |
| ③ | 按 Enter 键，然后按 N 键移动到字符串 `Python` 的下一个出现位置。多次按 N 键，你会看到它在选中项之间循环。`Python lives in the jungle.``Have a Pythonic Day!``Also, python lives on my computer``.``Have a &#124;Pythonic Day!`                                                                  *# 光标行*`~`**/Python**                           `4,8          All` |
| ④ | 要反向（向上）循环，请尝试 Shift+N 键组合以向后移动。注意，左下角的 `/` 符号会变为 `?`。`Python lives in the jungle.``Have a &#124;Pythonic day!`                                                                   *# 光标行*`Also, python lives on my computer.``Have a Pythonic day``!``~`**?Python**                           `2,8          All` |



### 在 vi 中显示行号

在使用 vi 文本编辑器时，处理少量文本或代码行是件简单的事。然而，随着文本或代码量的增加，很容易在行间迷失方向。为了随时了解当前所在位置，vi 提供了编号功能。要激活行号显示，只需在命令模式下输入 `:set number`。

| **#** | **任务** |
| --- | --- |
| ① | 在 vi 中重新打开 `file01.txt`，输入 `:set number`，然后按回车键。目标：启用和禁用行号。`1 Python lives in the jungle.``2 Have a Pythonic day!``3 Also, python lives on my computer.``4 Have a Pythonic day!``~`**:set number** `<ENTER>``4,1          All` |
| ② | 如果你想关闭行号，在命令模式下输入 `:set nonumber`。`Python lives in the jungle.``Have a Pythonic day!``Also, python lives on my computer``.``Have a Pythonic day!``~`**:set nononumber** `<ENTER>``4,1          All` |

虽然 vi 拥有众多命令，但你刚刚完成的练习涵盖了在 Linux 操作系统中入门所需的基本命令。接下来，你将深入学习 nano 文本编辑器。特别是对于 Windows PC 用户来说，在 Linux 操作系统环境下，nano 可能是一个更友好的文本编辑器选择。

扩展知识：

**了解更多 vi 功能**

如果你想了解更多关于 vi 的信息，请访问以下网址获取详情：

网址：[`https://www.tecmint.com/vi-editor-usage/`](https://www.tecmint.com/vi-%25C2%25ADeditor-%25C2%25ADusage/)

网址：[`https://www.washington.edu/computing/unix/vi.html`](https://www.washington.edu/computing/unix/vi.html)

## nano 简介

与 vi 不同，nano 在 Linux 上几乎没有学习曲线；它是一个易于使用的文本编辑器，拥有多功能且直观的用户界面。Nano 通常默认安装在新版 Linux 发行版上，但大多数情况下可能并非如此。例如，在编写本书时，最新的 Fedora 38 服务器默认并未安装 nano。安装后，可用的最新版本应为 7.2 或更新版本；不过，当你阅读本书时，你将能访问到更新的版本。

如果你使用 Ubuntu Server 22 或更新版本进行 Linux 章节的练习，预装的 nano 版本至少是 6.2 或更新版本。如果未预装，只需一个 `yum` 命令即可在你的 Linux 机器上安装该程序。在继续于 Fedora 服务器 `f38s1` 上安装 nano 文本编辑器之前，让我们先探索一下 nano 文本编辑器中用到的一些关键命令。这些命令在 nano 界面中随时可用，因此你不必死记硬背。花点时间查看表 7-4 中的可用命令，并在进入下一节之前至少阅读一遍它们的描述。

表 7-4

nano 文本编辑器主要按键

| **命令** | **描述** |
| --- | --- |
| `nano[filename]` | 打开编辑器命令。 |
| Ctrl+X | 退出编辑模式组合键。 |
| Y | 按 Ctrl+X 并选择 Y 以保存文件。 |
| N | 按 Ctrl+X 并选择 N 以忽略编辑。 |
| Cancel | 按 Ctrl+X 并选择 Cancel 以返回 nano 编辑器。 |
| Ctrl+K | 复制（剪切）。 |
| Ctrl+U | 粘贴。 |

### 安装 nano

让我们快速确定你的 Linux 操作系统是否已经预装了 nano。在接下来的示例中，使用用户名 `jdoe` 登录 Linux。如果你在 Linux 安装过程中设置了不同的用户名，你的用户名也会相应不同。

| **#** | **任务** |
| --- | --- |
| ① | 从你的 Linux 终端控制台，运行 `nano –V` 或 `nano --version`。以下示例显示了在 Fedora 服务器上执行 `nano –V` 命令的输出。`[jdoe@f38s1 ex_vi]$` **cd ..**`[jdoe@f38s1 ~]$` **nano -V**`-bash: nano: command not found``[jdoe@f38s1 ~]$` **sudo dnf install nano -y**                *# 使用 -y 参数自动确认*`[sudo] password for jdoe:` *******************`Fedora 38 - x86_64 - Updates                 4.0 kB/s &#124; 4.4 kB   00:01`*[...为简洁起见省略]*`Installed:``nano-7.2-2.fc38.x86_64``Complete!``[jdoe@f38s1 ~]$` **nano -V**`GNU nano, version 7.2``(C) 2023 the Free Software Foundation and various contributors``Compiled options: --enable-utf8` |
| ② | 另一种检查你的 Linux 系统是否安装了 nano 的方法是使用 `nano [filename]` 命令创建并打开一个新文件。目标：通过查看 `/usr/bin` 目录来检查你的 Linux 系统上是否可用 nano。如果 nano 文本编辑器未安装在你的 Linux 系统上，Linux 将返回 `No such file or directory` 的 bash 错误。`[jdoe@f38s1 ~]$` **nano test01.txt**`-bash: /usr/bin/nano: No such file or directory`此外，当你之前学习 Linux 目录结构时，你看到可执行程序文件通常位于 `/usr/bin/` 中；快速检查该目录下是否存在 nano 可执行文件以再次确认。`[jdoe@f38s1 ~]$` **ls /usr/bin/nano**`ls: cannot access '/usr/bin/nano': No such file or directory`如果 nano 已安装，你可以确认 nano 文件位于 `/usr/bin` 目录中。`[jdoe@f38s1 ~]$` **ls -lh /usr/bin/nano**`-rwxr-xr-x. 1 root root 279K Jan 19  2023 /usr/bin/nano` |
| ③ | 如果你遇到了类似的错误，那么是时候在你的 Linux 操作系统上安装 nano 了。你可以通过一个命令和用于自动确认的 `-y` 选项轻松安装 nano。如果你以标准用户身份登录，如下例所示，执行 `sudo yum install -y nano` 命令并输入你的 sudo 密码。如果你以 root 用户身份登录，可以在 `yum` 命令前省略 `sudo`。要卸载 nano，只需将 `install` 替换为 `remove`。目标：在你的 Linux 服务器上安装和卸载 nano。`# 在 Fedora/CentOS/Red Hat Linux 上安装 nano``[jdoe@f38s1 ~]$` **sudo dnf install nano**`[sudo] password for jdoe:` **************`# 卸载 nano``[jdoe@f38s1 ~]$` **sudo dnf remove -y nano** |
|   | `# 在 Ubuntu/Debian/Mint Linux 上安装 nano``jdoe@u22s1:~$` **sudo apt install -y** **nano**`[sudo] password for jdoe:` **************`# 卸载 nano``jdoe@u22s1:~$` **sudo apt remove -y nano** |
| ④ | 如果你使用的是 Ubuntu Server 22 并且没有 nano 编辑器，请使用 `apt-get install nano` 命令进行安装。CentOS 和 Ubuntu 之间细微的语法差异通常源于使用了不同的包管理工具。基于 Red Hat 的发行版，如 CentOS、Red Hat 和 Fedora，使用 `yum`（Yellowdog Updater Modified）命令，而名为 `dnf`（使用 RPM 包管理器）的新包管理器正在逐渐取代它。基于 Debian 的发行版，如 Ubuntu、Debian 和 Mint Linux，使用 `apt`（高级包工具）作为其包管理器。现在，快速运行 `ls /usr/bin/nano` 命令以确认安装成功。目标：检查 nano 安装是否成功。`# 在 Fedora/CentOS/Red Hat 服务器上``[jdoe@f38s1 ~]$` **ls /usr/bin/nano**`/usr/bin/nano``# 在 Ubuntu/Debian/Mint Linux/PoP OS 服务器上``jdoe@u22s1:~$` **ls /usr/bin/nano**`/usr/bin/nano`这将验证 nano 是否已成功安装到你的系统上。 |

提示



**包管理器的差异：Red Hat、Debian 和 Arch Linux 变体**

在基于 Red Hat 的 Linux 系统中，RPM 作为一个直接的包管理器，主要用于安装和验证软件包，但它不会自动处理依赖关系。Yum 是一个较老的工具，它建立在 RPM 之上，提供了依赖管理、自动更新和卸载功能。它的继任者 DNF 是较新版本 CentOS 和 Fedora 中的现代默认包管理器。DNF 继承了 Yum 的功能，同时提供了更好的性能和更完善的依赖处理，因其高效性而成为首选。

在基于 Debian 的系统（如 Ubuntu）中，你会找到 `apt-get` 和 `apt`，它们都是包管理器。`apt-get` 较为古老，使用特定的命令，缺少下载进度指示器。另一方面，`apt` 是一个较新的、用户友好的替代方案，它简化了命令，并将多个任务合并为一个，通过下载时的进度条增强了用户体验。

*   `apt`：高级软件包工具（Advanced Package Tool）
*   `apt-get`：带获取功能的高级软件包工具（Advanced Package Tool with Get）
*   `DNF`：Dandified Yum（Dandified 包管理器）
*   `emerge`：元包管理器（Gentoo Linux 包管理器）
*   `Pacman`：Arch Linux 的包管理器
*   `RPM`：Red Hat 包管理器（Red Hat Package Manager）
*   `Yum`：Yellowdog 更新器修改版（Yellowdog Updater Modified）
*   `Zypper`：Zypper 不是 Yum（用于 openSUSE 的 ZYpp 包管理器和求解器）

在 Arch Linux 及其衍生版中，`Pacman` 脱颖而出，它提供了简单性和强大的依赖解析能力。对于 openSUSE，有 `zypper`；而较老的 Red Hat 系统使用 `yum`；Gentoo 使用 `emerge`。这些包管理器共享诸如软件包安装、更新和卸载等常见功能，但根据 Linux 发行版的不同而有所差异。较新的包管理器如 `dnf` 和 `apt` 往往更加用户友好且功能丰富。此外，Slackware Linux 使用 `pkgtool` 作为其包管理器。

### 使用 nano 创建/打开文件

你已经确认 nano 安装成功，现在准备使用这个新的文本编辑器来编辑文件。如前所述，你可以使用你的 Fedora 或 Ubuntu 虚拟服务器进行所有练习。你可以以普通用户身份重新登录，并创建一个名为 `ex_nano` 的新目录来开始 nano 练习。

| **#** | **任务** |
| --- | --- |
| ① | 首先，通过输入 `mkdir ex_nano` 创建一个名为 `ex_nano` 的新目录。你将使用此目录来存储练习期间创建的练习文件。通过输入 `cd ex_nano` 将工作目录更改为 `ex_nano`。目标：创建一个新目录来练习使用 nano 文本编辑器。`[jdoe@f38s1 ~]$` **mkdir ex_nano && cd ex_nano**              *# 注意 && 的用法以简化操作*`[jdoe@f38s1 ex_nano]$` **ls**`[jdoe@f38s1 ex_nano]$` **pwd**`/home/jdoe/ex_nano` |
| ② | 如果你如下所示执行命令 `nano file02.txt`，如果不存在同名文件，则会打开一个新文件。如果存在同名文件，则会重新打开现有文件。Nano 有一个伪图形用户界面，一旦你打开一个文件，底部的帮助菜单会让你感到宾至如归；你会想立即上手使用它。如果你习惯使用 Windows 上的记事本，使用这个用户友好的工具将毫无问题。目标：使用 `nano` 命令创建一个新文件。`[jdoe@f38s1 ex_nano]$` **nano file02.txt**                             *# 按 <ENTER> 键*`GNU nano 7.2                                      file02.txt`*[...为简洁起见省略]*`[ 新文件 ]``^G 帮助   ^O 写入   ^W 搜索   ^K 剪切   ^T 执行   ^C 位置     M-U 撤销``^X 退出   ^R 读取文件   ^\ 替换   ^U 粘贴   ^J 对齐   ^/ 跳转到行   M-E 重做` |
| ③ | 打开一个新文件后，如果立即决定不编辑文件就退出 nano，该文件将被丢弃。要退出 nano，请使用 ^X（Ctrl+X 键）。如果你想先创建一个新文件，请使用 `touch file02.txt`，然后使用 `nano file02.txt` 命令打开它。在 nano 中，如果你看到 ^ 符号，那表示 Ctrl 键。目标：使用 `touch` 命令创建一个新文件。`[jdoe@f38s1 ex_nano]$` **nano file02.txt**`[jdoe@f38s1 ex_nano]$` **ls**`[jdoe@f38s1 ex_nano]$` **touch file02.txt**`[jdoe@f38s1 ex_nano]$` **ls**`file02.txt` |
| ④ | 现在运行 `nano tta01.txt` 命令创建一个新文件并输入几行文本。我在这里输入了要自动化的项目列表，但你可以自己编造并跟随练习。正如你所发现的，nano 编辑器不需要你按 I 键进入 `-- INSERT --` 模式，就像在 vi 编辑器中那样。完成后，要退出 nano，请按 Ctrl+X (^X)。目标：写入新文件并退出。`[jdoe@f38s1 ex_nano]$` **nano tta01.txt**`GNU nano 2.9.8                     tta01.txt                     已修改`**要自动化的项目：****Cisco 路由器和交换机升级****Palo Alto VM 部署 (IaC)****Cisco PSIRT API 与 ServiceNow CI 集成** |
|   | `保存修改的缓冲区？` **Y** *# 按 'Y' 键*`Y 是``N 否           ^C 取消``要写入的文件名：tta01.txt` *# 按 <ENTER>*`^G 帮助          M-D DOS 格式        M-A 追加      M-B 备份文件``^C 取消       M-M Mac 格式         M-P 前置     ^T 浏览` |
| ⑤ | 假设你忘记在列表中添加一个项目。再次打开文件并在下一行添加一个项目。这次，先使用 Ctrl+S 保存文件，然后使用 Ctrl+X 退出 nano。这次 nano 不会提示你确认更改。目标：修改文件，然后保存并退出。`[jdoe@f38s1 ex_nano]$` **nano tta01.txt**`GNU nano 2.9.8              tta01.txt                     已修改``要自动化的项目：``Cisco 路由器和交换机升级``Palo Alto VM 部署 (IaC)``Cisco PSIRT API 与 ServiceNow CI 集成`**漏洞和 CVE SQL 数据库集成**                        *# 按 'Ctrl+S' 然后按 'Ctrl+X'。* |
| ⑥ | 使用 `cat`、`more` 或 `less` 命令，后跟你保存的文件名，像这样：`cat tta01.txt`。当你使用 `more` 或 `less` 命令时，可以按 Q 键退出。这些命令是 Linux 中的系统实用程序（应用程序）。Linux 新手用户通常认为 `cat`、`more` 和 `less` 是简单的文本命令，但实际上，它们是成熟的 Linux 应用程序，通常用 C 编程语言实现。这些实用程序被有意设计得高效且轻量，这使得 C 语言成为其开发的理想选择。目标：使用 `cat`、`more` 或 `less` 查看文件内容。`[jdoe@f38s1 ex_nano]$` **ls -lh**`总用量 4.0K``-rw-r--r--. 1 jdoe jdoe   0 9 月  3 09:46 file02.txt``-rw-r--r--. 1 jdoe jdoe 139 9 月  3 09:47 tta01.txt``[jdoe@f38s1 ex_nano]$` **cat tta01.txt**                   *# 尝试 more 或 less 命令*`要自动化的项目：``Cisco 路由器和交换机升级``Palo Alto VM 部署 (IaC)``Cisco PSIRT API 与 ServiceNow CI 集成``漏洞和 CVE SQL 数据库集成` |

你刚刚掌握了使用 nano 创建、打开、保存和关闭文件的基本技能。Linux 拥有多种优秀的文本编辑器，包括 Emacs、Gedit、Leafpad 和 Komodo。然而，由于本章和本书的范围所限，我不会深入探讨这些替代方案。不过，我鼓励你在业余时间通过简单的谷歌搜索来探索这些基于 Linux 的文本编辑工具。此外，随着 OpenAI 于 2023 年 3 月推出 ChatGPT-3.5，你现在可以从互联网上的任何计算机上尽情学习基本的 Linux 命令及其应用。



### 使用自动补全功能通过 nano 重新打开文件

你可以使用自动补全功能通过 nano 重新打开文件。具体操作步骤如下：输入命令打开 nano，键入 `nano f`，然后按 Tab 键自动补全文件名。由于只有一个以 `file02.txt` 开头的文件，按 Tab 键将立即补全文件名，省去手动输入完整名称的麻烦。

| **#** | **任务** |
| --- | --- |
| ① | 要在 Nano 中重新打开一个已有的文本文件，只需使用 `nano [文件名]` 命令，格式与之前的练习相同。为了快速完成此操作，键入 `nano t`，然后利用 Tab 键自动补全文件名。最后，按 Enter 键打开所需文件。目标：使用自动补全功能打开一个已有文件。`[jdoe@f38s1 ex_nano]$` **nano t&#124;**                                             *# 按 <Tab> 键自动补全文件名*`[jdoe@f38s1 ex_nano]$` **nano tta01.txt**                               *# 自动补全后的文件名，按 <ENTER> 键*`GNU nano 2.9.8                     tta01.txt``Things to automate:``Cisco router and switch upgrades``Palo Alto VM deployment (IaC)``Cisco PSIRT API integration with ServiceNow CI``Vulnerabilities and CVE SQL DB integration``[ Read 5 lines ]``^G Help         ^O Write Out    ^W Where Is     ^K Cut          ^T Execute      ^C Location     M-U Undo``^X Exit         ^R Read File    ^\ Replace   ^U Paste           ^J Justify      ^/ Go To Line   M-E Redo``使用 Ctrl+X 退出而不更改信息。` |

### 使用 nano 剪切（删除）和粘贴

| **#** | **任务** |
| --- | --- |
| ① | 在 nano 中工作时，要剪切一行，首先导航到要剪切（或复制）的行，然后使用 Ctrl+K 组合键进行剪切。接着使用 Ctrl+U 组合键进行粘贴。如果不粘贴剪切的信息，它将被从计算机内存中丢弃，其功能类似于删除操作。开始练习时，重新打开 `file02.txt` 并将光标定位在第 5 行。目标：在 nano 中剪切（删除）一行。`[jdoe@f38s1 ex_nano]$` **nano tta01.txt**`Things to automate:``Cisco router and switch upgrades``Palo Alto VM deployment (IaC)``Cisco PSIRT API integration with ServiceNow CI``Vulnerabilities and CVE SQL DB integration`                         *# 光标行***# 要删除第 5 行，请按 Ctrl+K。第 5 行看似已被删除，但 nano 将其剪切并放入服务器的随机存取存储器 (RAM) 中。**`Things to automate:``Cisco router and switch upgrades``Palo Alto VM deployment (IaC)``Cisco PSIRT API integration with ServiceNow CI`&#124;                                                                                                                   *# 光标行***# 你可以使用 Ctrl+U 键将信息粘贴回来。**`Things to automate:``Cisco router and switch upgrades``Palo Alto VM deployment (IaC)``Cisco PSIRT API integration with ServiceNow CI``Vulnerabilities and CVE SQL DB integration``&#124;`                                                         *# 光标行* |
| ② | 如果你想复制和粘贴特定的字符串，首先将光标移动到要开始复制的字符串的第一个位置。目标：学习如何复制和粘贴特定字符串。**# 在此示例中，将光标移动到 Vulnerabilities 的字母 V 处。你想从第 5 行剪切单词 “Vulnerabilities and”。**`Things to automate:``Cisco router and switch upgrades``Palo Alto VM deployment (IaC)``Cisco PSIRT API integration with ServiceNow CI``Vulnerabilities and CVE SQL DB integration`                     *# 光标行***# 然后按 Ctrl+6 并使用右箭头键 [→] 高亮显示一个单词或字符串。**`Things to automate:``Cisco router and switch upgrades``Palo Alto VM deployment (IaC)``Cisco PSIRT API integration with ServiceNow CI``Vulnerabilities and CVE SQL DB integration`                         *# 光标行***# 然后按 Ctrl+K 剪切该字符串并移除第 5 行开头的空格，使其看起来像这样。**`Things to automate:``Cisco router and switch upgrades``Palo Alto VM deployment (IaC)``Cisco PSIRT API integration with ServiceNow CI``CVE SQL DB integration`                                      *# 光标行* |
| ③ | 现在使用箭头键将光标移动到第 4 行并剪切第 4 行。你想将第 4 行移动到第 3 行。目标：在 nano 中使用剪切和粘贴功能。**# 将光标放置在第 4 行的第一个位置。**`Things to automate``:``Cisco router and switch upgrades``Palo Alto VM deployment (IaC)``Cisco PSIRT API integration with ServiceNow CI`                 *# 光标行*`CVE SQL DB integration`**# 按 Ctrl+K 复制第四行。光标将放置在字母 C 上。**`Things to automate:``Cisco router and switch upgrades``Palo Alto VM deployment (IaC)``CVE SQL DB integration`                                                           *# 光标行***# 现在将光标移动到第二行的开头。**`Things to automate:``Cisco router and switch upgrades`                                     *# 光标行*`Palo Alto VM deployment (IaC)``CVE SQL DB integration`**# 按 Ctrl+U 粘贴（插入）复制的行。**`Things to automate:``Cisco router and switch upgrades``Cisco PSIRT API integration with ServiceNow CI`         *# 光标行*`Palo Alto VM deployment (IaC)``CVE SQL DB integration``现在你已成功剪切并粘贴了第四行，并将第 4 行与第 3 行互换了位置。` |
| ④ | 如果你想剪切多行，将光标放在要复制行的第一个位置，使用 Ctrl+K 键，然后连续按 Ctrl+K 键。目标：在 nano 中剪切和粘贴多行。**# 将光标放在第四行的开头。你将通过按两次 Ctrl+K 键来复制第四行和第五行。**`Things to automate:``Cisco router and switch upgrades``Cisco PSIRT API integration with ServiceNow CI``Palo Alto VM deployment (IaC)`                                            *# 光标行*`CVE SQL DB integration`**# 使用 Ctrl+K 两次剪切第 4 行和第 5 行。**`Things to automate:``Cisco PSIRT API integration with ServiceNow CI``Cisco router and switch upgrades``&#124;`                                                                                 *# 光标行***# 现在将光标移动到第二行的第一个位置，本例中是在 Cisco 的字母 C 前面。**`Things to automate:``Cisco PSIRT API integration with ServiceNow CI`                 *# 光标行*`Cisco router and switch upgrades` |
|   | **# 现在使用 Ctrl+U 粘贴第四行和第五行，这样以单词 Cisco 开头的两行将被向下推，如下所示：**`Things to automate:``Palo Alto VM deployment (IaC)``CVE SQL DB integration``Cisco PSIRT API integration with ServiceNow CI`                 *# 光标行*`Cisco router and switch upgrades``使用 Ctrl+S 和 Ctrl+X 保存更改并退出。现在你知道了如何使用 nano 的 Ctrl+K 和 Ctrl+U 键来剪切和粘贴多行。` |

### 字符串搜索与替换



| **#** | **任务** |
| --- | --- |
| ① | 在 nano 中，你可以使用 Ctrl+W 搜索字符串，且搜索不区分大小写。目标：在 nano 中搜索特定单词或字符串。在以下示例中，你将搜索单词“integration”。**# 再次在 nano 中打开 tta01.txt。按下 Ctrl+W，然后输入单词 integration 并按 Enter。**`Things to automate:``Palo Alto VM deployment (IaC)``CVE SQL DB integration``Cisco PSIRT API integration with ServiceNow CI``Cisco router and switch upgrades``Search:` **integration&#124;**                                          *# 光标行*`^G Help    M-C Case Sens    M-B Backwards    ^P Older    ^T Go To Line``^C Cancel    M-R Reg.exp.    ^R Replace    ^N Newer` |
|   | **# 一旦你按下 Enter 键，光标就会移动到单词 integration 的第一个匹配项。**`Things to automate:``Palo Alto VM deployment (IaC)``CVE SQL DB` **&#124;**`integration`                                        *# 光标行*`Cisco PSIRT API integration with ServiceNow CI``Cisco router and switch upgrades`**# 如果你再按一次 Ctrl+W 并再按一次 Enter 键，如果存在下一个匹配的关键词，光标将移动到该处。如果只有一个匹配项，它将停留在第一个匹配的关键词上。在本例中，存在第二个匹配的关键词，因此它将跳转到第四行并高亮显示单词 integration。**`Things to automate:``Palo Alto VM deployment (IaC)``CVE SQL DB integration``Cisco PSIRT API` **&#124;**`integration with ServiceNow CI`                *# 光标行*`Cisco router and switch upgrades` |
| ② | 要搜索并替换单词或字符串，请使用 Ctrl+W 定位单词，然后使用 Ctrl+\。目标：搜索特定单词并替换它。**# 要执行此练习，请关闭 tta01.txt 文件，然后在 nano 中重新打开它。你将搜索单词 Cisco 并将其替换为 Juniper。按下键盘上的 Ctrl+\ 键，然后输入单词 Cisco。**`[jdoe@f38s1 ex_nano]$` **nano tta01.txt**`Things to automate``:``Palo Alto VM deployment (IaC)``CVE SQL DB integration``Cisco PSIRT API integration with ServiceNow CI``Cisco router and switch upgrades``Search (to replace):` **Cisco**`<ENTER>`                               *# 光标行*`^G Help    M-C Case Sens    M-B Backwards    ^P Older    ^T Go To Line``^C Cancel    M-R Reg.exp.    ^R Replace    ^N Newer`**# 一旦你按下 Enter 键，系统将提示你输入替换词。输入 Juniper 并再次按 Enter 键。**`Replace with:` **Juniper**`<ENTER>`                                        *# 光标行*`^G Help                                                  ^P Older``^C Cancel                                                ^N Newer`**# 在下一个提示中，系统会询问你是要替换单个实例还是所有实例。因为你想要替换单词 Cisco 的两个实例，请用 A 回答。**`Replace this instance?`**A**                                                       *# 光标行*`Y Yes           A All``N No           ^C Cancel` |
|   | **# 所有匹配的单词 Cisco 都已替换为高亮显示的单词 Juniper。**`Things to automate:``Palo Alto VM deployment (IaC)``CVE SQL DB integration``Juniper PSIRT API integration with ServiceNow CI``Juniper router and switch upgrades``[ Replaced 2 occurrences ]``^G Help         ^O Write Out    ^W Where Is     ^K Cut          ^T Execute      ^C Location     M-U Undo``^X Exit         ^R Read File    ^\ Replace      ^U Paste        ^J Justify      ^/ Go To Line   M-E Redo` |
| ③ | 你可以使用 ^O (Ctrl+O) 然后按 Enter 键来保存更改，而无需关闭 nano 编辑器。此命令的作用类似于“保存”按钮。目标：使用 Ctrl+O 选项保存文件。**# 按下键盘上的 Ctrl+O 键，然后按 Enter 键。**`Things to automate:``Palo Alto VM deployment (IaC)``CVE SQL DB integration``Juniper PSIRT API integration with ServiceNow CI``Juniper router and switch upgrades``File Name to Write: tta01.txt <ENTER>`                               *# 光标行*`^G Help    M-D DOS Format    M-A Append    M-B Backup File``^C Cancel    M-M Mac Format    M-P Prepend    ^T Browse` |
|   | **# 你将停留在 nano 中，但更改已保存。**`Things to automate:``Palo Alto VM deployment (IaC)``CVE SQL DB integration``Juniper PSIRT API integration with ServiceNow CI`                     *# 光标行*`Juniper router and switch upgrades``# 使用 Ctrl+X 键退出文件 tta01.txt。`[jdoe@f38s1 ex_nano]$` |



### 为 Python 编码定制 nano

在 nano 中编写 Python 代码时，你可能会注意到缺少某些功能，例如用于减少编码疲劳的四空格制表符（无需按四次空格键），以及用于快速定位当前工作位置的行号显示选项。要自定义这些设置，你需要在 `/etc/nanorc` 文件中进行修改。

| **#** | **任务** |
| --- | --- |
| ① | 要将 nano 中的制表符从八个空格修改为四个空格，可以按照以下步骤操作。目标：在 nano 中为 Python 编码启用四空格制表。**# 首先打开 nanorc 配置文件。为此，请执行以下命令：**`[jdoe@f38s1 ex_nano]$` **sudo nano /etc/nanorc**`[sudo] password for jdoe:` ******************* |
|   | **# 使用 ^W (Ctrl+W) 命令搜索 nanorc 文件，并设置键为 tabsize。移除** `set tabsize` **和** `set tabstospaces` **前的井号以激活这两行，并将数字 8 改为 4。然后保存文件并退出。**`GNU nano 2.9.8                     /etc/nanorc`*[...为简洁起见省略]*`## 使用此制表符大小代替默认值；必须大于 0。``set tabsize 4`                             *# 移除 # 以激活并将 8 更新为 4*`## 将每个输入的制表符转换为相应数量的空格。``set tabstospaces`                    *# 移除 # 以激活此行**[...为简洁起见省略]***# 现在是时候检查更改了。在 nano 中重新打开** `tta01.txt` **，并使用 Tab 键为第 2-5 行添加四个空格以确认。**`要自动化的内容：``Palo Alto VM 部署 (IaC)`                   *# 制表符添加了 4 个空格*`CVE SQL 数据库集成``Juniper PSIRT API 与 ServiceNow CI 集成``Juniper 路由器和交换机升级`现在，当你在 `.py` 文件中工作时，每次使用 Tab 键，都会添加四个空格，而不是默认的八个空格。如果你想撤销之前的更改，可以重新打开 `/etc/nanorc` 文件，并在你修改过的两行前添加 `#`。 |
| ② | 再次使用 `sudo nano /etc/nanorc` 重新打开 `nanorc` 文件。搜索 `set linenumbers` 并移除该行开头的 `#` 符号。然后保存更改。目标：在 nano 中启用行号显示。`[jdoe@f38s1 ex_nano]$` **sudo nano /etc/nanorc**`[sudo] password for jdoe: **********`**# 移除** `set linenumbers` **前面的** `#` **。这将启用 nano 中的行号显示。**`GNU nano 2.9.8          /etc/nanorc        已修改`*[...为简洁起见省略]*`## 在文本左侧显示行号。``set linenumbers`                                          *# 移除 # 以激活此行**[...为简洁起见省略]***# 要确认更改，请重新打开** `tta01.txt` **文件。你将看到每行旁边都有行号。**`GNU nano 7.2                                        tta01.txt``1 要自动化的内容：``2     Palo Alto VM 部署 (IaC)``3     CVE SQL 数据库集成``4     Juniper PSIRT API 与 ServiceNow CI 集成``5     Juniper 路由器和交换机升级``6` |
|   | `[ 行  1/6 (16%), 列  1/20 (  5%), 字符   0/161 ( 0%) ]``^G 帮助         ^O 写入        ^W 搜索        ^K 剪切        ^T 执行        ^C 位置        M-U 撤销``^X 退出         ^R 读取文件    ^\ 替换        ^U 粘贴        ^J 对齐        ^/ 跳转到行   M-E 重做`如果你想撤销更改，可以打开 `/etc/nanorc` 文件，并在同一行重新添加 `#`，例如 `# set linenumbers`。然后保存 `nanorc` 文件。 |

最初，对于 Windows 用户来说，vi 和 nano 文本编辑器可能是一个挑战，主要是因为 Windows 用户不熟悉这些程序。然而，随着你投入更多时间使用这些应用程序，你的熟练度自然会提高。因此，按照自己的节奏来学习并坚持使用这些应用程序至关重要。如果你能掌握 vi 文本编辑器的正确使用方法，那么你已经攻克了 Linux 管理的一个重要方面。这里有一个冷笑话，但却是事实：“学习 Linux 管理的前半部分就是学习如何使用 vi。”当然，nano 文本编辑器提供了大量额外功能，但它并非默认预装在所有的 Linux 发行版中。如果你有兴趣探索更多 nano 命令，可以参考这个链接：[`https://cheatography.com/pepe/cheat-sheets/nano/`](https://cheatography.com/pepe/cheat-sheets/nano/)。如果链接地址发生变化，副本已放置在 [`https://github.com/pynetauto/apress_pynetauto_ed2.0/tree/main/Other_files`](https://github.com/pynetauto/apress_pynetauto_ed2.0/tree/main/Other_files)。

值得注意的是，许多读者可能会觉得 Linux 章节不那么吸引人，尤其是因为它们涉及脱离图形用户界面，长时间沉浸在终端控制台中。然而，这个过程对于精通 Linux，以及随后在 Linux 环境中编写 Python 代码来说，是极其宝贵的。

## Linux 基础管理

随着你对 vi 和 nano 文本编辑器越来越熟悉，让我们深入探讨一些基本的 Linux 管理任务，以开启你的学习之旅。在克服了最初的障碍后，你可以期待事情会变得越来越顺利，不再那么令人生畏。那么，让我们开始吧，满怀热情地拥抱学习过程！

要开始这个练习，请启动两台主服务器：`f38s1` 和 `u22s1`。克隆服务器 `u22s2` 在此处以及本书的其余部分都不需要，你将只使用两台服务器来更好地专注于所需的任务。

### 更改和硬编码 IP 地址以实现系统稳定性

现在你已经启动了 `f38s1` 和 `u22s1`，请注意，对于 `f38s1` 服务器，你已将其 IP 硬编码为最初由 DHCP 分配的 IP 地址 192.168.127.130/24，而 Ubuntu 服务器仍在使用其分配的 IP 地址 192.168.127.129/24。要将服务器更新为你偏好的 IP 地址，请将 `f38s1` 的 IP 地址更新为 192.168.127.10，然后将 `u22s1` 的 IP 地址更新为固定 IP 地址 192.168.127.20。按照以下步骤实现你的目标。



| **#** | **任务** |
| --- | --- |
| ① | 打开你的终端会话应用程序（如 PuTTY），并通过 SSH 连接到 `f38s1`。运行此处所示的 `nmcli device` 命令，检查当前的网络接口配置。`[jdoe@f38s1 ~]$` **nmcli device**                                                          *# 检查已连接的网络接口*`DEVICE  TYPE      STATE                   CONNECTION``ens160  ethernet  connected               ens160``lo      loopback  connected (externally)  lo``[jdoe@f38s1 ~]$` **nmcli device show ens160**                                   *# 显示 ens160 接口配置*`GENERAL.DEVICE:               ens160``GENERAL.TYPE:                 ethernet``GENERAL.HWADDR:               00:0C:29:05:BC:8C``GENERAL.MTU:                  1500` |
|   | `GENERAL.STATE:                100 (connected)``GENERAL.CONNECTION:           ens160``GENERAL.CON-PATH:             /org/freedesktop/NetworkManager/ActiveConnection/2``WIRED-PROPERTIES.CARRIER:     on``IP4.ADDRESS[1]:               192.168.127.130/24`                          *# 当前 IP 地址，将此 IP 地址更新为 .10*`IP4.GATEWAY:                  192.168.127.2``IP4.ROUTE[1]:                 dst = 0.0.0.0/0, nh = 192.168.127.2, mt = 100``IP4.ROUTE[2]:                 dst = 192.168.127.0/24, nh = 0.0.0.0, mt = 100``IP4.DNS[1]:                   192.168.127.2``IP4.DNS[2]:                   8.8.8.8``IP4.SEARCHES[1]:              pynetauto.com``IP6.ADDRESS[1]:               fe80::20c:29ff:fe05:bc8c/64``IP6.GATEWAY:                  --``IP6.ROUTE[1]:                 dst = fe80::/64, nh = ::, mt = 1024` |
| ② | 接下来，将当前 IP 地址 192.168.127.130 更新为新 IP 地址 192.168.127.10。默认网关和 DNS 信息保持不变，此处仅更新此服务器的 IP 地址。`[jdoe@f38s1 ~]$` **sudo nmcli connection modify ens160 ipv4.addresses 192.168.127.10/24**  *# 更新为新 IP 地址*`[sudo] password for jdoe:` *******************`[jdoe@f38s1 ~]$` **sudo nmcli connection ens160 down; sudo nmcli connection up ens160**    *# 重置接口*`Error: argument 'ens160' not understood. Try passing --help instead.`                                          *# SSH 断开连接* |
| ③ | 如果你是通过 SSH 连接的，则必须使用新 IP 地址 192.168.127.10 重新启动 PuTTY 会话并重新登录。当提示新的主机密钥时，接受 `ssh-ed25519` 密钥指纹以访问服务器并登录。再次运行 `nmcli device show ens160` 命令进行验证。`[jdoe@f38s1 ~]$` **nmcli device show ens160**`GENERAL.DEVICE:                         ens160`*[...为简洁起见省略]*`IP4.ADDRESS[1]:                         192.168.127.10/`*24                                                                # 新更新的 IP 地址*`IP4.GATEWAY:                            192.168.127.2`*[...为简洁起见省略]*你现在已成功更改了 Fedora 服务器的 IP 地址。 |
| ④ | 打开另一个 PuTTY 窗口，使用当前 IP 地址 192.168.127.129 通过 SSH 协议连接到 `u22s1`。如果你的 DHCP 服务器分配了不同的 IP 地址，你的 IP 地址可能会不同。现在确认 `/etc/netplan` 目录中的网络配置文件，并备份原始文件，以便你拥有一个适用于 DHCP 的工作副本。`jdoe@u22s1:~$` **ls /etc/netplan/**`00-installer-config.yaml``jdoe@u22s1:~$` **sudo cat /etc/netplan/00-installer-config.yaml**                                  *# 不要忘记 'sudo' 命令*`# This is the network config written by 'subiquity``'``network:``ethernets:``ens33:``dhcp4: true``version: 2``jdoe@u22s1:~$` **sudo cp /etc/netplan/00-installer-config.yaml /etc/netplan/00-installer-config.yaml.org**`[sudo] password for jdoe:` *******************`jdoe@u22s1:~$` **ls /etc/netplan/**`00-installer-config.yaml  00-installer-config.yaml.org` |
| ⑤ | 现在你已经创建了网络配置文件的备份副本，可以修改该文件并将 IP 地址硬编码或手动配置为你偏好的 IP 地址 192.168.127.20。由于此服务器与 `f38s1` 位于同一子网，你可以借用默认网关和 DNS 服务器 IP 地址，以简化操作。`jdoe@u22s1:~$` **sudo vi /etc/netplan/00-installer-config.yaml**`[sudo] password for jdoe:` *******************`jdoe@u22s1:~$` **sudo cat /etc/netplan/00-installer-config.yaml**`network:``ethernets:``ens33:`                                                                          *# 接口名称*`dhcp4: false`                                                                           *# 禁用 DHCP*`addresses: [192.168.127.20/24]`                               *# IP 地址/子网掩码*`routes:``- to: default``via: 192.168.127.2`                                              *# 默认网关*`metric: 100``nameservers:``addresses: [192.168.127.2,8.8.8.8]`                                *# 要绑定的名称服务器*`search: [pynetauto.com]`                                             *# 我的 DNS 搜索基础占位符*`dhcp6: false``version: 2``jdoe@u22s1:~$` **sudo netplan apply**  *<ENTER>         # SSH 断开连接* |
| ⑥ | 打开另一个 PuTTY 会话，通过 SSH 连接到新 IP 地址 192.168.127.20。当提示接受主机密钥时，接受 `ssh-ed25519` 密钥指纹并通过 SSH 登录服务器。`jdoe@u22s1:~$` **ip address show ens33**`2: ens33: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc fq_codel state UP group default qlen 1000``link/ether 00:0c:29:cf:71:3d brd ff:ff:ff:ff:ff:ff``altname enp2s1``inet 192.168.127.20/24 brd 192.168.127.255 scope global ens33`         *# 更新后的 IP 地址*`valid_lft forever preferred_lft forever``inet6 fe80::20c:29ff:fecf:713d/64 scope link``valid_lft forever preferred_lft forever` |
| ⑦ | 现在尝试 ping（发送 ICMP 数据包测试）Google 的知名 DNS IP 地址以测试连接性。你会收到一个 `command not found` 错误，因为你安装的是 Ubuntu 服务器版本，需要手动安装 IP 工具（`iputils-ping`）后才能使用 `ping` 命令。在下一步中安装该工具以测试连接性。`jdoe@u22s1:~$` **ping 8.8.8.8**`-bash: ping: command not found``jdoe@u22s1:~$` **sudo apt install iputils-ping**                    *# 安装 IP 工具*`[sudo] password for jdoe:` *********************[...为简洁起见省略]*`Which services should be restarted?` **4**                                   *# 按 4 忽略服务重启**[...为简洁起见省略]* |
| ⑧ | 现在再次 ping 同一个 IP 地址。Google DNS 应回复 ICMP 响应。要停止 ping，请使用 Ctrl+C 键。请注意，会提供详细的 ping 统计信息。`jdoe@u22s1:~$` **ping 8.8.8.8**`PING 8.8.8.8 (8.8.8.8) 56(84) bytes of data.``64 bytes from 8.8.8.8: icmp_seq=1 ttl=128 time=12.6 ms``64 bytes from 8.8.8.8: icmp_seq=2 ttl=128 time=17.0 ms``64 bytes from 8.8.8.8: icmp_seq=3 ttl=128 time=15.5 ms`**^C**`--- 8.8.8.8 ping statistics ---``3 packets transmitted, 3 received, 0% packet loss, time 2004ms``rtt min/avg/max/mdev = 12.582/15.028/17.016/1.838 ms`                  *# 注意统计信息* |
| ⑨ | 这次，使用其完全限定域名 ping [`www.google.com`](http://www.google.com)，但这次使用 Ctrl+Z 键停止 ping。请注意，它只是停止了 ping，但未提供任何统计信息。`jdoe@u22s1:~$` **ping** **www.google.com**`PING` `www.google.com` `(142.250.204.4) 56(84) bytes of data.``64 bytes from syd09s25-in-f4.1e100.net (142.250.204.4): icmp_seq=1 ttl=128 time=13.0 ms``64 bytes from syd09s25-in-f4.1e100.net (142.250.204.4): icmp_seq=2 ttl=128 time=15.6 ms``64 bytes from syd09s25-in-f4.1e100.net (142.250.204.4): icmp_seq=3 ttl=128 time=13.6 ms`**^Z**`[2]+  Stopped                 ping` `www.google.com`                                                        *# 注意：未提供统计信息* |



你已经学会了如何在 Fedora（CentOS/Red Hat）服务器上更新 IP 地址，以及如何通过命令行在 Ubuntu Linux 服务器上配置 IP 地址、默认网关和 DNS 服务器。

### 将主机名更改为完全限定域名（FQDN）

在第 5 章和第 6 章中，你安装了 Ubuntu 22 和 Fedora 38 服务器，并配置了它们的主机名。然而，这些主机名是简单的，并非完全限定域名（FQDN），而 FQDN 通常用于实际生产环境。在 Linux 中，DNS 服务通常由 BIND（伯克利互联网名称域）等应用程序提供。尽管你将在以下练习中将主机名更新为占位符（虚拟）FQDN，但由于本书的范围限制，我不介绍 BIND 的安装和配置。相反，为了简单起见，你将使用 hosts 文件。

| **#** | **任务** |
| --- | --- |
| ① | 首先，你将学习如何检查主机名。有几种方法可以检查当前分配给服务器的主机名，以下是其中一些 Linux 命令。如果你要检查的不仅仅是主机名本身，`hostnamectl` 命令提供的信息最为有用。此外，包含主机名的文件位于 `/etc/hostname` 文件中。所有这些命令都是 Linux 命令，因此它们区分大小写。目标：学习如何使用命令行更改 Linux 上的主机名。`[jdoe@f38s1 ~]$` **hostname**`f38s1``[jdoe@f38s1 ~]$` **echo "$HOSTNAME"**                                                               *# 从环境变量中打印 HOSTNAME*`f38s1` |
|   | `[jdoe@f38s1 ~]$` **printf “%s\n” $HOSTNAME**`f38s1``[jdoe@f38s1 ~]$` **sudo hostnamectl set-hostname f38s1.pynetauto.com**`[sudo] password for jdoe:` *******************`[jdoe@f38s1 ~]$` **hostname**`f38s1.pynetauto.com`                                                                                             *# 更新为虚拟 FQDN* |
| ② | 将 Ubuntu 服务器的主机名更新为占位符 FQDN 名称。`jdoe@u22s1:~$` **hostname**`u22s1``jdoe@u22s1:~$` **sudo hostnamectl set-hostname u22s1.pynetauto.com**`[sudo] password for jdoe:` *******************`jdoe@u22s1:~$` **hostname**`u22s1.pynetauto.com` |

### 使用 /etc/hosts 绕过 DNS 服务器查询

在企业生产环境中，组织通常使用运行在 Windows 或 Linux 操作系统服务器上的功能完备的 DNS 服务器。这些相同的 DNS 服务也通过 AWS Route 53、Microsoft Azure DNS 和 Google Cloud DNS 等服务在公有云中提供。在这里，你可以选择通过安装 BIND（伯克利互联网名称域）以及绑定工具（`bind-utils`）将你的一个 Linux 服务器设置为 DNS 服务器。你可以通过执行 `sudo dnf -y install bind bind-utils` 命令来实现，然后继续配置 `/etc/named.conf` 文件。

然而，由于这超出了本书的范围，你将不会在此处安装 BIND 应用程序。相反，你将使用一个更简单的解决方案，该方案仍然可以使用主机名与设备进行通信。在这种情况下，你将在每个服务器上使用 `/etc/hosts` 文件。当主机名及其对应的 IP 地址在 `/etc/hosts` 文件中映射后，服务器将优先使用此文件中为每个主机名列出的 IP 地址，从而绕过 DNS 查询的需要。此方法通常用于 PoC（概念验证）实验室环境中，以充分利用主机名。在本书的某些部分，你可能也会使用此文件来简化 ICMP 通信测试。

现在，让我们探讨如何配置 `/etc/hosts` 文件以绕过 DNS 服务器查询。

| **#** | **任务** |
| --- | --- |
| ① | 在 `f38s1` 服务器上，让我们使用 Ubuntu 服务器的主机名 `u22s1` 快速运行一个 `ping` 命令。`[jdoe@f38s1 ~]$` **ping u22s1**`ping: u22s1: Name or service not known``[jdoe@f38s1 ~]$` **ping u22s1.pynetauto.com**`ping: u22s1.pynetauto.com: Name or service not known`我们同时使用了主机名和 FQDN 名称进行 ICMP（ping）测试，但两者都返回了错误（失败）。 |
| ② | 要快速解决此问题，你可以按如下所示修改并保存 `/etc/hosts` 文件。`[jdoe@f38s1 ~]$` **cat /etc/hosts**`# Loopback entries; do not change.``# For historical reasons, localhost precedes localhost.localdomain:``127.0.0.1   localhost localhost.localdomain localhost4 localhost4.localdomain4`        *# 更新为主机名和 FQDN*`::1         localhost localhost.localdomain localhost6 localhost6.localdomain6``# See hosts(5) for proper format and other examples:``# 192.168.1.10 foo.mydomain.org foo``# 192.168.1.13 bar.mydomain.org bar` |
|   | `[jdoe@f38s1 ~]$` **sudo nano /etc/hosts**`[sudo] password for jdoe:` *******************`[jdoe@f38s1 ~]$` **cat /etc/hosts**`# Loopback entries; do not change.``# For historical reasons, localhost precedes localhost.localdomain:``127.0.0.1   localhost localhost.localdomain` **f38s1 f38s1.pynetauto.com**                    *# 更新为主机名和 FQDN*`::1      localhost localhost.localdomain localhost6 localhost6.localdomain6``# See hosts(5) for proper format and other examples:``# 192.168.1.10 foo.mydomain.org foo``# 192.168.1.13 bar.mydomain.org bar`**192.168.127.20 u22s1 u22s1.pynetauto.com**                            *# 添加远程主机名和 FQDN***# 使用 ping 命令以及主机名和 FQDN 执行 ICMP 测试。**`[jdoe@f38s1 ~]$` **ping u22s1**`PING u22s1 (192.168.127.20) 56(84) bytes of data.``64 bytes from u22s1 (192.168.127.20): icmp_seq=1 ttl=64 time=1.62 ms`*[...为简洁起见省略]*`[jdoe@f38s1 ~]$` **ping u22s1.pynetauto.com**`PING u22s1 (192.168.127.20) 56(84) bytes of data.``64 bytes from u22s1 (192.168.127.20): icmp_seq=1 ttl=64 time=1.56 ms`*[...为简洁起见省略]*`[jdoe@f38s1 ~]$` **ping f38s1** |
|   | `PING localhost (127.0.0.1) 56(84) bytes of data.``64 bytes from localhost (127.0.0.1): icmp_seq=1 ttl=64 time=0.102 ms`*[...为简洁起见省略]*`[jdoe@f38s1 ~]$` **ping f38s1.pynetauto.com**`PING localhost (127.0.0.1) 56(84) bytes of data.``64 bytes from localhost (127.0.0.1): icmp_seq=1 ttl=64 time=0.093 ms`*[...为简洁起见省略]*你现在已经重新配置了 Fedora 服务器上的 `/etc/hosts` 文件，并且可以使用主机名和 FQDN 对设备执行 `ping` 操作。 |
| ③ | 在你的 Ubuntu 服务器 `u22s1` 上，执行相同的 ICMP 测试。`jdoe@u22s1:~$` **ping f38s1**`ping: f38s1: Temporary failure in name resolution``jdoe@u22s1:~$` **ping f38s1.pynetauto.com**`ping: f38s1.pynetauto.com: Name or service not known` |
| ④ | 现在执行步骤 ② 中所示的相同任务和测试。 |

现在，你可以在不依赖 DNS 服务器的情况下，使用服务器的主机名和 FQDN 进行连接性测试。将来，你也可以根据需要为你的路由器和交换机执行相同的操作。



### Linux 基本文件与目录命令

本节介绍在 Linux 操作系统中管理文件和目录的基本命令。深入理解 Linux 命令通常需要大量的时间和实践。然而，本书并非旨在全面讲解 Linux 管理。相反，本章旨在为你奠定 Linux 管理基础，使你能够自信地在 Linux 系统上执行基本任务。这里只涵盖最基础且最实用的命令。

在开始练习之前，请花点时间学习表 7-5 中列出的每个命令。虽然你不需要立即记住所有命令，但请尽量熟悉它们的语法。

表 7-5

Linux 基本文件与目录命令

| **命令** | **描述与示例** |
| --- | --- |
| `pwd` | 显示当前工作目录`$` **pwd** |
| `ls` | 列出片段：列出当前工作目录中的文件和目录`$` **ls** |
| `ls [目录]` | `$` **ls /home/jdoe/Documents** |
| `ls –a` | 列出所有文件，包括隐藏的目录和文件`$` **ls -a .bashrc** |
| `dir` | 目录`$` **dir** |
| `mkdir` | 创建目录`$` **mkdir myapps** |
| `cd` | 切换目录`$` **cd myapps**`$` **cd /usr/local** |
| `cd ..` | 将当前目录切换到父目录`/`**myapps$ cd ..** |
| `cd ~` | 从任意位置移动到用户的主目录`$` **cd /usr/sbin**`:/usr/sbin$` **cd ~**`$` **pwd**`/home/jdoe** |
| `cd -` | 切换回之前工作的目录`$` **cd /usr/local**`:/usr/local$` **cd -**`/home/jdoe` |
| `rm` 或 `rm –r` | 删除文件`/myapps$` **rm router_app.py** |
| `rmdir` | 删除目录`$` **rmdir myapps** |
| `mv` | 重命名文件`$` **mv file01.py myfile01.py** |
| `mv 文件 目录` | 将文件移动到另一个目录`$` **mv file01.py ./Documents** |
| `mv 目录 _A 目录 _B` | 将一个目录重命名为另一个目录`$` **mv myapps myscripts** |
| `touch 文件名` | 创建文件`$` **touch file04.txt**`$` **touch file05.txt file06.txt** |
| `cp` | 将文件复制到另一个目录，或复制并粘贴为另一个文件名`$` **cp file01.py /home/jdoe/Documents** |
| `cp –a 目录 _A 目录 _B` | 将一个目录复制到另一个目录`$` **cp -a Documents Mydocs** |
| `find` | 查找文件`$` **find /home/jdoe -name "file*"** |
| `grep` | 从文件中搜索字符串`$` **grep jdoe /etc/passwd**`$` **grep 'Python' /home/jdoe/file10.py** |

现在你已经回顾了一些基本的 Linux 命令，让我们直接进入练习。在键盘上练习这些命令将帮助你更熟悉表 7-5 中描述的所有命令。

### Linux 文件与目录练习 – 集合 A

现在，让我们通过一系列练习来深入探讨 Linux 的基本文件和目录管理。当你遇到以粗体显示的命令时，请务必在 Linux 控制台终端中输入它们。对于本练习，选择 Fedora 还是 Ubuntu 服务器无关紧要，但在本章的剩余部分，你将作为 `jdoe` 用户登录到 Ubuntu 服务器来完成你的任务。所以，卷起袖子，跟着做，记住实践将大大加深你的理解。

### 练习 7-1\. 文件与目录基础



| **#** | **任务** |
| --- | --- |
| ① | 使用 `pwd` 命令检查当前工作目录。如你在表 7-5 中所学，`pwd` 代表“当前工作目录”（present working directory）。可以将其视为你在 Linux 系统中导航的指南针。`jdoe@u22s1:~$` **pwd**`/home/jdoe` |
| ② | `ls` 命令是一个 UNIX/Linux 特有的命令，用于显示文件和目录。在后续的学习中，你将深入了解 `ls` 命令的详细选项。现在，我们先使用 `ls` 和 `mkdir` 命令来检查并创建一个目录。创建 `dir1` 后，使用 `cd`（切换目录）命令进入 `dir1`，再用 `pwd` 命令检查当前工作目录。`jdoe@u22s1:~$` **ls**`Desktop  Documents  Downloads  Music  Pictures  Public  Templates  Videos``jdoe@u22s1:~$` **mkdir dir1**`jdoe@u22s1:~$` **ls** |
|   | `Desktop  Documents  Downloads  Music  Pictures  Public  Templates  Videos  dir1`              *# 一个新目录*`jdoe@u22s1:~$` **cd dir1**                                *# 切换到 dir1 目录*`jdoe@u22s1:~/dir1$` **pwd**`/home/jdoe/dir1` |
| ③ | 接续上一个练习，使用 `touch file1` 命令创建一个名为 `file1` 的文件，然后使用 `ls` 命令查看 `dir1` 下新创建的文件。请注意，我特意没有指定文件扩展名，这是为了向你展示 Linux 允许你在不指定文件扩展名的情况下创建文件。`jdoe@u22s1:~/dir1$` **touch file1**`jdoe@u22s1:~/dir1$` **ls**`file01`现在，如果你尝试使用 `mkdir file1` 命令创建一个名为 `file1` 的目录，将会遇到问题。Linux 会阻止创建与现有文件同名的目录，如下所示：`jdoe@u22s1:~/dir1$` **mkdir file1**`mkdir: cannot create directory 'file1': File exists`这种行为强调了一个重要观点：在 Linux 中，目录被视为文件，并且不允许文件和目录之间出现命名冲突。为避免此问题，建议指定你正在处理的文件类型，如下所示：`jdoe@u22s1:~/dir1$` **touch file2.txt**`jdoe@u22s1:~/dir1$` **ls**`file1  file2.txt``jdoe@u22s1:~/dir1$` **mkdir file2** |
|   | `jdoe@u22s1:~/dir1$` **ls -l**            *# 使用带 "-l"（长列表）选项的 "ls" 命令*`total 4``-rw-rw-r-- 1 jdoe jdoe    0 Sep  7 09:45 file1``drwxrwxr-x 2 jdoe jdoe 4096 Sep  7 09:54 file2`                *# 目录以 'd' 开头*`-rw-rw-r-- 1 jdoe jdoe    0 Sep  7 09:54 file2.txt`                       *# 文件以 '-' 开头*通过为文件指定不同的扩展名（例如本例中的 `.txt`），你可以在创建目录和文件时避免命名冲突。这种做法有助于在你的目录中清晰区分不同类型的数据。你将在后续学习中了解到，在 Linux 中，权限字符串 `“drwxrwxr-x“` 和 `"-rw-rw-r--"` 代表文件的权限模式。该字符串由各种字符和符号组成，表示文件权限的不同方面。如果你不理解这些，不必过于担心，随着你越来越多地使用 Linux，你会逐渐熟悉它们。 |
| ④ | 有一个名为 `file2` 的目录不太直观，因此我们使用 `mv` 命令将其目录名更改为 `dir2`。然后使用 `ls` 命令检查文件。`jdoe@u22s1:~/dir1$` **mv file2 dir2**               *# 更改目录名称*`jdoe@u22s1:~/dir1$` **ls**`dir2  file1  file2.txt`现在，使用 `mv` 命令将文本文件 `file2.txt` 移动到 `dir2` 目录。如你所见，`mv` 命令既可以用于移动文件，也可以用于更新文件名。`jdoe@u22s1:~/dir1$` **mv file2.txt dir2**               *# 将 file2.txt 移动到 dir2 目录*`jdoe@u22s1:~/dir1$` **ls**`dir2  file1` |
|   | `jdoe@u22s1:~/dir1$` **ls -d dir2**              *# 使用 'ls -d' 检查 dir2 是否存在*`dir2``jdoe@u22s1:~/dir1$` **ls -l dir2**                     *# 使用 "ls -l" 检查 dir2 的内容*`total 0``-rw-rw-r-- 1 jdoe jdoe 0 Sep  7 10:09 file2.txt` |
| ⑤ | 要使用 `ls` 命令同时显示隐藏文件和文件夹，你可以利用 `-a`、`-al` 或 `-alh` 选项的组合。`-a` 选项代表“全部”（all），它会显示隐藏的目录和文件，使其在列表中可见。`jdoe@u22s1:~/dir1$` **ls -a**                     *# '-a' 也会显示隐藏文件*`.  ..  dir2  file1``jdoe@u22s1:~/dir1$` **ls -al**                  *# '-l' 显示长列表信息*`total 12``drwxrwxr-x  3 jdoe jdoe 4096 Sep  7 10:19 .``drwxr-x--- 15 jdoe jdoe 4096 Sep  7 09:38 ..``drwxrwxr-x  2 jdoe jdoe 4096 Sep  7 10:10 dir2``-rw-rw-r--  1 jdoe jdoe    0 Sep  7 09:45 file1``jdoe@u22s1:~/dir1$` **ls -alh**                         *# '-h' 选项输出人类可读的格式*`total 12K``drwxrwxr-x  3 jdoe jdoe 4.0K Sep  7 10:19 .`          *# "." 代表当前目录*`drwxr-x--- 15 jdoe jdoe 4.0K Sep  7 09:38 ..`                 *# ".." 代表父目录*`drwxrwxr-x  2 jdoe jdoe 4.0K Sep  7 10:10 dir2` |
|   | `-rw-rw-r--  1 jdoe jdoe    0 Sep  7 09:45 file1``. (点)：单个点 (.) 代表当前目录。当你在目录列表中看到 . 时，它指的是你当前所在的目录。``jdoe@u22s1:~/dir1$` **ls .**`dir2  file1`.. (点点)：双点 (..) 代表父目录。它允许你引用当前目录的上一级目录。`jdoe@u22s1:~/dir1$` **ls ..**`Desktop  Documents  Downloads  Music  Pictures  Public  Templates  Videos  dir1` |
| ⑥ | 在提供的示例中，请注意 `.` 符号代表当前工作目录。此外，你可以在文件或目录名称前使用 `.` 符号来创建隐藏文件或目录。让我们执行以下任务来观察效果：`jdoe@u22s1:~/dir1$` **touch .file3**           *# 创建一个名为 .file3 的隐藏文件*`jdoe@u22s1:~/dir1$` **ls**                               *# 列出内容（无明显变化）*`dir2  file1``jdoe@u22s1:~/dir1$` **mkdir .dir3**            *# 创建一个名为 .dir3 的隐藏目录*`jdoe@u22s1:~/dir1$` **ls**                               *# 列出内容（仍然无明显变化）*`dir2  file1``jdoe@u22s1:~/dir1$` **ls -a**                         *# 列出所有内容，包括隐藏内容*`.  ..  .dir3  dir2  file1` |
| ⑦ | 你已经使用过几次 `mkdir` 命令了；它用于在 Linux 中创建新目录。Linux 中的目录类似于 Windows 操作系统中的文件夹；它可以包含子目录和文件。为了获得更多练习，再创建一个名为 `dir4` 的目录。`jdoe@u22s1:~/dir1$` **ls**`dir2  file1``jdoe@u22s1:~/dir1$` **mkdir dir4**               *# 创建新目录 dir4*`jdoe@u22s1:~/dir1$` **ls -d d***                   *# 列出所有以 'd' 开头的目录*`dir2  dir4``jdoe@u22s1:~/dir1$` **rmdir dir4**               *# 删除一个空目录 dir4*`jdoe@u22s1:~/dir1$` **ls**                                *# 检查目录*`dir2  file1` |
| ⑧ | 让我们再练习一下 `mv`、`ls` 和 `ll` 命令。解释以嵌入式注释的形式提供。`jdoe@u22s1:~/dir1$` **ls**`dir2  file1``jdoe@u22s1:~/dir1$` **mv .file3 file3 && mv .dir3 dir3**        *# 使用 && 在一行中运行两个命令*`jdoe@u22s1:~/dir1$` **ls**`dir2  dir3  file1  file3``jdoe@u22s1:~/dir1$` **mv dir3 dir2**                                          *# 将目录 dir3 移动到目录 dir2 中*`jdoe@u22s1:~/dir1$` **ls**`dir2  file1  file3``jdoe@u22s1:~/dir1$` **mv file* dir2**                                         *# 将所有以 'file' 开头的文件移动到 dir2 中* |
|   | `jdoe@u22s1:~/dir1$` **ls**`dir2``jdoe@u22s1:~/dir1$` **ls dir2**`dir3  file1  file2.txt  file3``jdoe@u22s1:~/dir1$` **ll dir2**                                                       *# "ll dir2" 等同于运行 "ls -l dir2"*`total 12``drwxrwxr-x 3 jdoe jdoe 4096 Sep  7 11:02 ./``drwxrwxr-x 3 jdoe jdoe 4096 Sep  7 11:02 ../``drwxrwxr-x 2 jdoe jdoe 4096 Sep  7 10:30 dir3/``-rw-rw-r-- 1 jdoe jdoe    0 Sep  7 09:45 file1``-rw-rw-r-- 1 jdoe jdoe    0 Sep  7 10:09 file2.txt``-rw-rw-r-- 1 jdoe jdoe    0 Sep  7 10:35 file3`使用 `cp -a` 命令可以复制整个目录，包括原始目录内的文件和子目录。在此练习中，你将复制 `dir2` 以创建另一个名为 `dir4` 的目录，其中包含相同的文件。`jdoe@u22s1:~/dir1$` **cp -a dir2 dir4**                                          *# 使用 'cp -a' 复制 dir2 的全部内容*`jdoe@u22s1:~/dir1$` **ls -lh**                                                          *# 注意 dir2 和 dir4 的文件大小相同*`total 8.0K``drwxrwxr-x 3 jdoe jdoe 4.0K Sep  7 11:02 dir2``drwxrwxr-x 3 jdoe jdoe 4.0K Sep  7 11:02 dir4``jdoe@u22s1:~/dir1$` **ls dir2**`dir3  file1  file2.txt  file3` |
|   | `jdoe@u22s1:~/dir1$` **ls dir4**                                                         *# dir4 包含与 dir2 相同的文件*`dir3  file1  file2.txt  file3` |
| ⑨ | `rmdir` 命令允许你删除一个空目录；此命令将删除该目录。`dir4` 不是空目录，但无论如何，尝试使用 `rmdir` 命令删除它。`jdoe@u22s1:~/dir1$` **ls**`dir2  dir4``jdoe@u22s1:~/dir1$` **rmdir dir4**`rmdir: failed to remove 'dir4': Directory not empty`         *# 包含文件的目录无法删除。*`jdoe@u22s1:~/dir1$` **rm -rf dir4/***            *# 让我们清空 dir4 中的所有文件*`jdoe@u22s1:~/dir1$` **ls -l dir4**                 *# 检查文件*`total 0``jdoe@u22s1:~/dir1$` **rmdir dir4**                 *# 重新运行 rmdir 命令*`jdoe@u22s1:~/dir1$` **ls**`dir2``jdoe@u22s1:~/dir1$` **cp -r dir2 dir5**        *# 复制 dir2 并使用 '-r'（递归）选项创建重复的 dir5*`jdoe@u22s1:~/dir1$` **ls -lh** |
|   | `total 8.0K``drwxrwxr-x 3 jdoe jdoe 4.0K Sep  7 11:02 dir2``drwxrwxr-x 3 jdoe jdoe 4.0K Sep  7 11:40 dir5`                     *# dir5 不是空的！*`jdoe@u22s1:~/dir1$` **rmdir dir5**                           *# rmdir 命令再次失败*`rmdir: failed to remove 'dir5': Directory not empty``jdoe@u22s1:~/dir1$` **rm -r dir5**                            *# 使用 'rm -r' 命令递归删除 dir5 及其内容*`jdoe@u22s1:~/dir1$` **ls**`dir2`                                                   *# dir5 已被删除。* |
| ⑩ | 如步骤 ⑨ 所示，当尝试删除包含其他文件或目录的目录时，你可以使用 `rm -r` 命令。但是，使用此选项时必须格外小心，因为它不会提示用户确认，而是立即删除项目。要进行交互式删除（即可以确认每个项目的删除），你应该使用 `rm -ir` 命令，如下所示：`jdoe@u22s1:~/dir1$` **cp -a dir2 dir6**`jdoe@u22s1:~/dir1$` **ls -lh**`total 8.0K``drwxrwxr-x 3 jdoe jdoe 4.0K Sep  7 11:02 dir2``drwxrwxr-x 3 jdoe jdoe 4.0K Sep  7 11:02 dir6``jdoe@u22s1:~/dir1$` **rm -ir dir6**                *# 使用 '-i' 选项进行交互式删除*`rm: descend into directory 'dir6'?` **y**      *# 回答 'y' 表示 'yes' 以进入目录* |
|   | `rm: remove directory 'dir6/dir3'?` **y**`rm: remove regular empty file 'dir6/file2.txt'?` **y**`rm: remove regular empty file 'dir6/file3'?` **y**`rm: remove regular empty file 'dir6/file1'?` **y**`rm: remove directory 'dir6'?` **y**            *# 回答 'y' 以删除 dir6*`jdoe@u22s1:~/dir1$` **ls**`dir2`                                                    *# dir6 已被删除。* |
| ⑪ | 在前面的练习中，你已经积累了一些使用 `mv` 命令的经验。`mv` 命令功能多样，可用于移动和重命名文件和目录。此外，它还允许你将文件或目录移动到其他位置，提供了一种巩固知识的实用方法，如下一个练习所示：`jdoe@u22s1:~/dir1$` **ls -d dir***`dir2``jdoe@u22s1:~/dir1$` **mv dir2 dir7**                  *# 重命名一个目录*`jdoe@u22s1:~/dir1$` **ls -d dir***`dir7``jdoe@u22s1:~/dir1$` **mkdir dir8**`jdoe@u22s1:~/dir1$` **ls -d dir***`dir7  dir8``jdoe@u22s1:~/dir1$` **mv dir7 dir8**                          *# 将一个目录移动到另一个目录*`jdoe@u22s1:~/dir1$` **ls -d dir***`dir8``jdoe@u22s1:~/dir1$` **ls dir8**                               *# dir7 在 dir8 中*`dir7` |



精彩的开端！你的专注与投入是成功的关键。在阅读本章及本书内容的过程中，请继续保持出色的表现。

提示

**有没有更好的方法在 Linux 中一目了然地查看目录和文件？**

确实存在一个名为“tree”的实用 Linux 目录可视化工具。安装后，只需在当前工作目录中运行 `tree` 命令，即可通过树状结构查看目录和文件。要安装该软件，请使用 `sudo apt install tree` 命令。

`jdoe@u22s1:~/dir1$` **sudo apt install tree -y**

`[sudo] password for jdoe:` *******************

`Reading package lists... Done`

`[...omitted for brevity]`

`jdoe@u22s1:~/dir1$` **tree**

`.`

`└── dir8`

`└── dir7`

`├── dir3`

`├── file1`

`├── file2.txt`

`└── file3`

`3 directories, 3 files`

### 练习 7-2\. 自由创建文件/目录并自由浏览目录



| **#** | **任务** |
| --- | --- |
| ① | 返回用户的主目录并运行 `ls -d $PWD/*` 命令来显示工作目录的路径。`jdoe@u22s1:~/dir1$` **cd ..**`jdoe@u22s1:~$` **ls -d $PWD/***`/home/jdoe/Desktop    /home/jdoe/Music     /home/jdoe/Templates``/home/jdoe/Documents  /home/jdoe/Pictures  /home/jdoe/Videos``/home/jdoe/Downloads  /home/jdoe/Public    /home/jdoe/dir1` |
| ② | 现在，使用 `rm -r dir1` 命令删除现有的目录 `dir1`。然后你将使用 `mkdir` 命令创建多个目录。`jdoe@u22s1:~$` **rm -r dir1**`jdoe@u22s1:~$` **mkdir dir1 dir3 dir5**                                    *# 创建三个以奇数结尾的目录*`jdoe@u22s1:~$` **ls -d dir***`dir1  dir3  dir5``jdoe@u22s1:~$` **mkdir dir1/dir2 dir3/dir4 dir5/dir6**    *# 创建三个以偶数结尾的嵌套子目录*`jdoe@u22s1:~$` **ls -d dir***`dir1  dir3  dir5` |
|   | `jdoe@u22s1:~$` **tree dir***                                                        *# 使用 ‘tree dir*’ 命令检查目录结构*`dir1``└── dir2``dir3``└── dir4``dir5``└── dir6``1 directory, 0 files`# 让我们在以奇数结尾的目录（即 `dir1`、`dir3` 和 `dir5`）中创建一个名为 `level1.txt` 的文件。这里你将使用 `{}` 来缩写命令。`touch dir{1,3,5}/level1.txt` 和 `touch dir1/level1.txt dir3/level1.txt dir5/level1.txt` 命令将产生相同的效果。`jdoe@u22s1:~$` **touch dir{1,3,5}/level1.txt**                     *# 在每个奇数目录中创建 ‘level1.txt’ 文件*`jdoe@u22s1:~$` **tree dir***`dir1``├── dir2``└── level1.txt``dir3``├── dir4``└── level1.txt``dir5``├── dir6``└── level1.txt``1 directory, 1 file` |
|   | # 现在，在以偶数结尾的目录中创建一个名为 `level2.txt` 的文件。使用 `touch dir{1/dir2,3/dir4,5/dir6}/level2.txt` 命令，这是 `touch dir1/dir2/level2.txt dir3/dir4/level2.txt dir5/dir6/level2.txt` 命令的缩写形式。`jdoe@u22s1:~$` **touch dir{1/dir2,3/dir4,5/dir6}/level2.txt**   *# 在每个偶数目录中创建 'level2.txt' 文件*`jdoe@u22s1:~$` **tree dir***`dir1``├── dir2``│   └── level2.txt``└── level1.txt``dir3``├── dir4``│   └── level2.txt``└── level1.txt``dir5``├── dir6``│   └── level2.txt``└── level1.txt``1 directory, 2 files` |
| ③ | `cd` 命令，包括 `cd`、`cd ..`、`cd /` 和 `cd ~`，对于更改用户的工作目录至关重要。练习这些命令将显著提高你处理文件和目录时的效率。让我们探索一些示例来说明它们的用法。`# 移动到 dir2 目录，然后使用 “cd ..” 向上移动目录并返回主目录。``jdoe@u22s1:~$` **cd dir1/dir2**`jdoe@u22s1:~/dir1/dir2$` **cd ..**`jdoe@u22s1:~/dir1$` **pwd**`/home/jdoe/dir1``jdoe@u22s1:~/dir1$` **cd ..**`jdoe@u22s1:~$` **pwd**`/home/jdoe``# 移动到 dir1 目录，然后使用 'cd ~' 命令返回主目录。``jdoe@u22s1:~$` **cd dir1**`jdoe@u22s1:~/dir1$` **pwd**`/home/jdoe/dir1``jdoe@u22s1:~/dir1$` **cd ~**`jdoe@u22s1:~$` **pwd**`/home/jdoe``# 移动到 dir4 目录，然后使用 'cd' 命令返回主目录。``jdoe@u22s1:~$` **cd dir3/dir4**`jdoe@u22s1:~/dir3/dir4$` **pwd** |
|   | `/home/jdoe/dir3/dir4``jdoe@u22s1:~/dir3/dir4$` **cd**`<ENTER>``jdoe@u22s1:~$` **pwd**`/home/jdoe``# 移动到 dir6 目录，然后使用 cd ../.. 命令返回主目录。请注意，你也可以使用 cd ../../ 来向上跳转多个层级。``jdoe@u22s1:~$` **cd dir5/dir6**`jdoe@u22s1:~/dir5/dir6$` **pwd**`/home/jdoe/dir5/dir6``jdoe@u22s1:~/dir5/dir6$` **cd ../..**`jdoe@u22s1:~$` **pwd**`/home/jdoe``# 使用 cd / 命令移动到根目录，然后返回主目录。``jdoe@u22s1:~$` **pwd**`/home/jdoe``jdoe@u22s1:~$` **cd /**`jdoe@u22s1:/$` **pwd**`/``jdoe@u22s1:/$` **cd ~**`jdoe@u22s1:~$` **pwd**`/home/jdoe` |
| ④ | 如果你有确切的目录路径，可以通过使用 `cd` 命令后跟特定的目录路径来在工作目录之间快速导航。以下练习说明了如何在特定目录之间切换并返回主目录。`jdoe@u22s1:~/dir3/dir4$` **cd /var**        `# 移动到 /var 目录``jdoe@u22s1:/var$` **pwd**`/var``jdoe@u22s1:/$` **cd /home/jdoe/dir3/dir4**           `# 移动到 /home/jdoe/dir3/dir4 目录``jdoe@u22s1:~/dir3/dir4$` **pwd**`/home/jdoe/dir3/dir4``jdoe@u22s1:~/dir3/dir4$` **cd ~/dir5**               `# 移动到 /home/jdoe/dir5 目录``jdoe@u22s1:~/dir5$` **pwd**`/home/jdoe/dir5``jdoe@u22s1:~/dir5$` **cd ~**                          `# 返回主目录``jdoe@u22s1:~$` **pwd**`/home/jdoe` |
| ⑤ | 正如你在前面的示例中所看到的，`cd ~` 或 `cd<ENTER>` 命令可用于从任何目录返回用户的主目录。`jdoe@u22s1:~$` **cd /tmp**`jdoe@u22s1:/tmp$` **pwd**`/tmp``jdoe@u22s1:/tmp$` **cd ~**`jdoe@u22s1:~$` **pwd**`/home/jdoe``jdoe@u22s1:~$` **cd dir5/dir6**`jdoe@u22s1:~/dir5/dir6$` **pwd**`/home/jdoe/dir5/dir6``jdoe@u22s1:~/dir5/dir6$` **cd ~**`jdoe@u22s1:~$` **pwd**`/home/jdoe` |
| ⑥ | 与 `./` 命令不同，`cd ~` 使你无需依赖当前工作目录即可在目录之间导航。让我们进行更多练习以增强你的目录导航技能。`jdoe@u22s1:~$` **pwd**`/home/jdoe``jdoe@u22s1:~/dir1$` **cd /var/log**`jdoe@u22s1:/var/log$` **pwd**`/var/log``jdoe@u22s1:/var/log$` **cd ~**`jdoe@u22s1:~$` **pwd**`/home/jdoe` |
|   | `jdoe@u22s1:~$` **cd ~/dir5/dir6**`jdoe@u22s1:~/dir5/dir6$` **cd ~**`jdoe@u22s1:~$` **pwd**`/home/jdoe``jdoe@u22s1:~$` **cd ~/dir3/dir4**`jdoe@u22s1:~/dir3/dir4$` **pwd**`/home/jdoe/dir3/dir4``jdoe@u22s1:~/dir3/dir4$` **cd ~/dir1**`jdoe@u22s1:~/dir1$` **pwd**`/home/jdoe/dir1` |
| ⑦ | `dir`（目录）命令等同于 `ls -C -b` 命令，它旨在同时满足 Linux 和 Windows 用户的需求。但是，有一个区别：当你使用 `dir` 时，目录名称以黑色显示，而使用 `ls -C -b` 时，目录名称会显示为彩色，在我的情况下是蓝色。`jdoe@u22s1:~$` **dir**`Desktop    Downloads  Pictures  Templates  dir1  dir5``Documents  Music      Public    Videos     dir3                                    # 输出为黑色``jdoe@u22s1:~$` **ls -C -b**`Desktop    Downloads  Pictures  Templates  dir1  dir5``Documents  Music      Public    Videos     dir3                                    # 输出为蓝色` |
| ⑧ | 如步骤②所示，`touch` 命令用于创建文件。只需输入 `touch file_name`，你就可以创建一个文件。此外，你可以使用单行 `touch` 命令创建多个文件。另外，`touch` 命令的一个隐藏功能是它能够更新文件的时间戳。让我们来验证一下！`jdoe@u22s1:~$` **pwd**`/home/jdoe``jdoe@u22s1:~$` **cd dir1**`jdoe@u22s1:~/dir1$` **touch f1.txt**                             *# 创建单个文件*`jdoe@u22s1:~/dir1$` **ls -lh**`total 4.0K``drwxrwxr-x 2 jdoe jdoe 4.0K Sep  8 10:00 dir2``-rw-rw-r-- 1 jdoe jdoe    0 Sep  8 11:27 f1.txt``-rw-rw-r-- 1 jdoe jdoe    0 Sep  8 09:54 level1.txt``jdoe@u22s1:~/dir1$` **touch f2.txt f3.txt f4.txt f5.txt**                                  *# 创建多个文件*`jdoe@u22s1:~/dir1$` **ls -lh**`total 4.0K``drwxrwxr-x 2 jdoe jdoe 4.0K Sep  8 10:00 dir2``-rw-rw-r-- 1 jdoe jdoe    0 Sep  8 11:27 f1.txt``-rw-rw-r-- 1 jdoe jdoe    0 Sep  8 11:28 f2.txt``-rw-rw-r-- 1 jdoe jdoe    0 Sep  8 11:28 f3.txt``-rw-rw-r-- 1 jdoe jdoe    0 Sep  8 11:28 f4.txt``-rw-rw-r-- 1 jdoe jdoe    0 Sep  8 11:28 f5.txt``-rw-rw-r-- 1 jdoe jdoe    0 Sep  8 09:54 level1.txt`                                           *# 检查原始时间* |
|   | `jdoe@u22s1:~/dir1$` **touch level1.txt**                       *# 触摸文件 level1.txt*`jdoe@u22s1:~/dir1$` **ls -lh level1.txt**`-rw-rw-r-- 1 jdoe jdoe 0 Sep  8` **11:29** `level1.txt`                      *# 文件时间戳已更新* |
| ⑨ | `cp`（复制）命令允许你复制文件或目录。复制目录时，不要忘记使用 `–r`（递归）或 `-a`（全部）选项。你将继续在 `/home/jdoe/dir1` 目录中操作。`jdoe@u22s1:~/dir1$` **pwd**`/home/jdoe/dir1``jdoe@u22s1:~/dir1$` **ls**`dir2  f1.txt  f2.txt  f3.txt  f4.txt  f5.txt  level1.txt``jdoe@u22s1:~/dir1$` **cp f2.txt f2c.txt**`jdoe@u22s1:~/dir1$` **ls**`dir2  f1.txt  f2.txt  f2c.txt  f3.txt  f4.txt  f5.txt  level1.txt``jdoe@u22s1:~/dir1$` **ls -d dir***`dir2``jdoe@u22s1:~/dir1$` **cp -r dir2 dir2c1**`jdoe@u22s1:~/dir1$` **ls -d dir***`dir2  dir2c1``jdoe@u22s1:~/dir1$` **cp -a dir2 dir2c2**`jdoe@u22s1:~/dir1$` **ls -d dir***`dir2  dir2c1  dir2c2``jdoe@u22s1:~/dir1$` **tree dir*** |
|   | `dir2``└── level2.txt``dir2c1``└── level2.txt``dir2c2``└── level2.txt``0 directories, 1 file` |
| ⑩ | `rm`（移除）命令用于删除文件或目录。在以下示例中，你使用 `-r` 选项来删除目录。`jdoe@u22s1:~/dir1$` **ls**`dir2    dir2c2  f2.txt   f3.txt  f5.txt``dir2c1  f1.txt  f2c.txt  f4.txt  level1.txt``jdoe@u22s1:~/dir1$` **rm *.txt**                   *# 使用通配符 * 删除所有以 .txt 文件扩展名结尾的文件*`jdoe@u22s1:~/dir1$` **ls**`dir2  dir2c1  dir2c2``jdoe@u22s1:~/dir1$` **rm -r dir2c***            *# 使用 -r 选项递归删除两个复制的目录*`jdoe@u22s1:~/dir1$` **ls**`dir2``jdoe@u22s1:~/dir1$` **tree**                         *# 你已回到初始状态*`.``└── dir2``└── level2.txt``1 directory, 1 file` |


好的，作为一名高级文档工程师和翻译员，我将严格遵循您提供的注意事项和示例格式，将给定的英文文本翻译成中文。


继续完成下一组练习，以进一步熟悉 Linux 命令行。记住，熟能生巧。

### 练习 7-3\. 操作目录与隐藏文件

| **#** | **任务** |
| --- | --- |
| ① | `mv` (移动) 命令允许你更改文件名或将文件和目录移动到另一个目录。让我们通过一些示例来学习如何使用它。`jdoe@u22s1:~/dir1$` **clear**                                *# 使用 'clear' 命令或 'Ctrl+L' 键来清屏*`# 将 /home/jdoe/dir1/dir2 目录中的 level2.txt 重命名为 L2.txt。``jdoe@u22s1:~/dir1$` **pwd**`/home/jdoe/dir1``jdoe@u22s1:~/dir1$` **ls dir2**`level2.txt``jdoe@u22s1:~/dir1$` **ls ./dir2**                          *# 你可以看到 dir2 和 ./dir2 是相同的*`level2.txt``jdoe@u22s1:~/dir1$` **mv ./dir2/level2.txt ./dir2/L2.txt**           *# 将 level2.txt 重命名为 L2.txt*`jdoe@u22s1:~/dir1$` **tree dir2**`dir2``└── L2.txt``0 directories, 1 file``# 将 L2.txt 移动到主目录 /home/jdoe。``jdoe@u22s1:~/dir1$` **mv ./dir2/L2.txt ./**`jdoe@u22s1:~/dir1$` **ls**`L2.txt  dir2` |
|   | `jdoe@u22s1:~/dir1$` **tree**`.``├── L2.txt``└── dir2``1 directory, 1 file` |
| ② | 首先，让我们快速检查一下目录。你目前在用户主目录 `/home/jdoe` 下拥有 `dir1`、`dir3` 和 `dir5` 目录，并且每个目录下都有对应的偶数编号目录，即 `dir1/dir2`、`dir3/dir4` 和 `dir5/dir6`。在本练习中，你将尝试将 `dir3` 嵌套到 `dir2` 中，然后将 `dir5` 嵌套到 `dir4` 中，这样目录路径将变为 `~/dir1/dir2/dir3/dir4/dir5/dir6`。`jdoe@u22s1:~/dir1$` **pwd**                                                     *# 特别注意当前工作目录*`/home/jdoe/dir1``jdoe@u22s1:~/dir1$` **ls ../dir***`../dir1:``L2.txt  dir2``../dir3:``dir4  level1.txt``../dir5:``dir6  level1.txt``jdoe@u22s1:~/dir1$` **ls**`L2.txt  dir2``jdoe@u22s1:~/dir1$` **mv ../dir3 dir2**                                   *# 将 ~/dir3 移动到 ~/dir1/dir2*`jdoe@u22s1:~/dir1$` **ls dir2**`dir3` |
|   | `jdoe@u22s1:~/dir1$` **mv ../dir5 dir2/dir3/dir4**                 *# 将 ~/dir5 移动到 ~/dir1/dir2/dir3/dir4*`jdoe@u22s1:~/dir1$` **tree ../dir1**                                          *# 检查目录结构*`../dir1``├── L2.txt``└── dir2``└── dir3``├── dir4``│   ├── dir5``│   │   ├── dir6``│   │   │   └── level2.txt``│   │   └── level1.txt``│   └── level2.txt``└── level1.txt``5 directories, 5 files` |
| ③ | 现在，使用 `.` (点) 方法，将 `dir` 文件移动到用户的主目录，使其与父目录 `dir1` 处于同一级别。`jdoe@u22s1:~/dir1$` **cd ..**`jdoe@u22s1:~$` **pwd**                                                             *# 特别注意当前工作目录*`/home/jdoe``jdoe@u22s1:~$` **mv ./dir1/dir2/dir3/dir4/dir5/dir6 .**    *# 移动 dir6，. 代表当前目录*`jdoe@u22s1:~$` **mv ./dir1/dir2/dir3/dir4/dir5 .**`jdoe@u22s1:~$` **mv ./dir1/dir2/dir3/dir4 .** |
|   | `jdoe@u22s1:~$` **mv ./dir1/dir2/dir3 .**`jdoe@u22s1:~$` **mv ./dir1/dir2 .**`jdoe@u22s1:~$` **ls**                                                     *# 你应该会在你的主目录下找到所有六个目录*`Desktop    Downloads  Pictures  Templates  dir1  dir3  dir5``Documents  Music      Public    Videos     dir2  dir4  dir6` |
| ④ | 现在使用 `rm –ir` 命令清理你创建的目录和文件。因为 `-I` 选项会要求你确认删除操作，所以你需要对所有提示和确认回答 ‘y’。使用 `rm -r` 命令时必须小心，因为它会立即删除文件。`jdoe@u22s1:~$` **ls**`Desktop    Downloads  Pictures  Templates  dir1  dir3  dir5``Documents  Music      Public    Videos     dir2  dir4  dir6``jdoe@u22s1:~$` **rm -ir dir***                                                                               *# 交互式地删除文件*`rm: descend into directory 'dir1'?` **y**`rm: remove regular empty file 'dir1/L2.txt'?` **y**                                     *# 对所有提示回答 'y'**[...为简洁起见省略]*`rm: remove regular empty file 'dir6/level2.txt'?` **y**`rm: remove directory 'dir6'?` **y**`jdoe@u22s1:~$` **ls**`Desktop  Documents  Downloads  Music  Pictures  Public  Templates  Videos` |
| ⑤ | 创建一个名为 `my_secret` 的文件，内容包含你的名字和一个秘密密码。使用 `.` (点) 方法创建一个名为 `hide_me` 的隐藏目录，并将秘密文件移动到 `.hide_me` 目录中。可选地，使用 `ls –a` 命令查看隐藏文件。`jdoe@u22s1:~$` **vi my_secret**`jdoe@u22s1:~$` **cat my_secret**`jdoe``fairdinkum!@#``jdoe@u22s1:~$` **mkdir .hide_me**                                                     *# 创建一个隐藏目录*`jdoe@u22s1:~$ l`**s**`Desktop  Documents  Downloads  Music  Pictures  Public  Templates  Videos  my_secret``jdoe@u22s1:~$` **mv my_secret .hide_me/**                                      *# 将秘密文件移动到隐藏目录*`jdoe@u22s1:~$ ls``Desktop  Documents  Downloads  Music  Pictures  Public  Templates  Videos``jdoe@u22s1:~$` **tree .hide_me/**                                                      *# 检查隐藏目录中的隐藏秘密文件*`.hide_me/``└── my_secret``0 directories, 1 file` |

提示

**查看命令选项的两种方法：--help 和 man**

在 Linux 中，`linux_command --help` 和 `man linux_command` 这两个命令都能为你的 Linux 命令提供有价值的信息，但它们服务于不同的目的，并提供不同级别的详细信息。让我们以 `ls` 命令为例：

`jdoe@u22s1:~$` **ls --help**  *# 为你提供最常用选项的快速参考*

`--help` 选项为你提供最常用选项的快速参考，方便你快速了解命令的基本功能。

`jdoe@u22s1:~$` **man ls**   *# 提供全面详细的帮助手册，包含命令所有方面的信息。*

`man` 命令后跟命令名称，会打开一个全面详细的帮助手册页面，涵盖了 `ls` 命令的所有方面。它提供了对命令语法、可用选项的深入解释，以及关于其用法的详细指导。

值得注意的是，使用这些命令时，`man` 位于命令名称之前，而 `--help` 位于命令之后。此外，如果你安装的是 Linux 发行版的服务器版本，可能需要执行 `unminimize` 命令来启用所有必要的帮助手册（man）包。运行 `unminimize` 是可选的，并且可能需要一些时间，因为它会安装各种软件包。

`jdoe@u22s1:~$` **unminimize** *# 在服务器操作系统上可选*

另外，你可以在 Google 上快速搜索 Linux 命令速查表，搜索结果会返回大量结果。这里有一个网站供你参考：[`https://cheatography.com/davechild/cheat-sheets/linux-command-line/`](https://cheatography.com/davechild/cheat-sheets/linux-command-line/)



### Linux 文件和目录练习 – B 组

你刚刚完成了练习 7-1、7-2 和 7-3 中的基本 Linux 文件和目录练习。接下来，让我们学习一些日常使用的更有用的命令。企业级 Linux 系统通常缺少用户友好的图形用户界面，管理员的大部分任务都是通过命令行或控制台界面完成的。

精通 Linux 管理需要广泛的技能和知识，才能有效地管理和维护基于 Linux 的系统。精通程度也不一定取决于你知道多少命令，而在于你能否有效地使用它们来执行日常任务和排查问题。然而，掌握一套核心的基本 Linux 命令对于顺畅地管理 Linux 操作系统至关重要。

现在，让我们将之前练习中学到的知识付诸实践，并进一步熟悉 Linux 命令。表 7-6 展示了十种不同语言的问候语、爱的表达、友谊用语和告别语。在完成这组练习时，你将用到这些表达。

表 7-6

11 种语言的问候、爱、朋友和告别语表

| **语言** | **问候** | **爱** | **朋友** | **告别** |
| --- | --- | --- | --- | --- |
| **英语** | 嗨 | 爱 | 朋友 | 再见 |
| **阿拉伯语** | 马尔哈班 (مَرْحَباً) | 胡布 (حب) | 萨迪克 (صديق) | 瓦达安 (وداعًا) |
| **法语** | 你好 | 爱 | 朋友 | 再见 |
| **希伯来语** | 沙洛姆 (שלום) | 阿哈瓦 (אהבה) | 哈维尔 (חבר) | 拜 (ביי) |
| **印地语** | 纳马斯忒 (नमस्ते) | 莫哈巴特 (मोहब्बत) | 多斯特 (दोस्त) | 阿尔维达 (अलविदा) |
| **意大利语** | 你好/再见 | 爱 | 朋友 | 再见 |
| **日语** | 空尼奇瓦 (こんにちは) | 爱 (愛) | 友达 (友達) | 萨哟娜拉 (さようなら) |
| **韩语** | 安宁 (안녕) | 萨朗 (사랑) | 亲古 (친구) | 安宁 (안녕) |
| **普通话** | 你好 | 爱 | 朋友 (Péngyǒu) | 再见 |
| **西班牙语** | 你好 | 爱 | 朋友 | 再见 |
| **土耳其语** | 你好 | 爱 | 朋友 | 再见 |

### 练习 7-4. Echo、Cat、More 和 Less 命令练习

你可以通过 SSH 使用终端控制台程序（例如 [PuTTY](https://www.putty.org/)、[SecureCRT](https://www.vandyke.com/cgi-bin/releases.php%253Fproduct%253Dsecurecrt) 或 [TerraTerm](https://tera-term.en.softonic.com/download%253Futm_source%253DSEM%2526utm_medium%253Dpaid%2526utm_campaign%253DEN_desktop_RegionA_conversions_DSA%2526gclid%253DCjwKCAjwjOunBhB4EiwA94JWsJmgZfO3zj0cILDJ1Ou4lbzL1rQ_cMg5K8LNPtpMdGBqw9eoktHvvRoCmE8QAvD_BwE)）连接到 Fedora（`f38s1`）或 Ubuntu（`u22s1`）服务器。值得注意的是，虽然本章使用 Ubuntu，但如果你使用的是 Fedora 或任何其他 Linux 发行版，仍然可以执行相同的任务。



| **#** | **任务** |
| --- | --- |
| ① | 创建一个名为 `greet1` 的新文件，并使用 `echo` 命令将以下问题写入 `greet1`：‘你能用其他语言说“你好”吗？’`jdoe@u22s1:~$` **pwd**`/home/jdoe``jdoe@u22s1:~$` **touch greet1**                                   *# 创建一个名为 'greet1' 的新文件*`jdoe@u22s1:~$` **ls greet***`greet1``jdoe@u22s1:~$` **echo "Can you say Hello in other languages?" > greet1**     *# 使用 echo > 将字符串写入文件*`jdoe@u22s1:~$` **more greet1**                                   *# 显示 'greet1' 的内容*`Can you say Hello in different languages?` |
| ② | 创建另一个名为 `greet2` 的文件，这次你将使用 `echo` 命令用多种语言写入单词 `Hello`。本练习将教你如何用另外十种语言问候他人。`jdoe@u22s1:~$` **touch greet2**                                  *# 创建一个名为 'greet2' 的新文件*`jdoe@u22s1:~$` **echo "Hi Bonjour Nihao Konichiwa Shalom Merhaba Hola Namaste Ciao Anyoung Marhaban" > greet2**  *# 用其他语言写入问候语*`jdoe@u22s1:~$` **cat greet2**                                      *# 显示 'greet2' 的内容*`Hi Bonjour Nihao Konichiwa Shalom Merhaba Hola Namaste Ciao Anyoung Marhaban`在 `greet2` 中，你现在学会了如何用除英语之外的十种语言说“Hi”（“Hello”）。 |
| ③ | 在之前的练习中，你使用了 `cat` 命令来显示 `greet2` 的内容。`cat` 命令的另一个有用用途是将多个文件的内容合并到一个文件中。在本练习中，你将合并 `greet1` 和 `greet2` 以创建一个名为 `greet3` 的新文件。`jdoe@u22s1:~#` **cat greet1 greet2 > greet3**          *# 将 'greet1' 和 'greet2' 合并到 'greet3'*`jdoe @u22s1:~#` **ls -d greet***                                    *# 列出以 'greet' 开头的文件*`greet1  greet2  greet3``jdoe @u22s1:~#` **more greet3**                                 *# 显示 'greet3' 的内容*`Can you say Hello in other languages?`Hi Bonjour Nihao Konichiwa Shalom Merhaba Ola Namaste Ciao Anyoung Marhaban 现在，`greet3` 包含了来自 `greet1` 和 `greet2` 的合并内容。 |
| ④ | 要向现有文件添加内容，你可以使用 `cat >>` 命令。`jdoe@u22s1:~#` **cat >> greet3****How do you say "Love" in other languages?****Love Amour Ai Ai Ahaba Ask Amor Amore Mohabbat Sarang Hubb***#要退出，请按 Ctrl+D 键。*执行此命令后，你可以使用 `more` 命令查看更新后的 `greet3` 文件：`jdoe @u22s1:~#` **more greet3**`Can you say Hello in other languages?``Hi Bonjour Nihao Konichiwa Shalom Merhaba Ola Namaste Anyoung``How do you say "Love" in other languages?``Love Amour Ai Ai Ahaba Ask Amor Amore Mohabbat Sarang Hubb`通过这个练习，你不仅学会了如何将内容追加到现有文件中，还发现了如何用 11 种不同的语言表达单词 `Love`。 |
| ⑤ | 你也可以使用 `cat >` 命令创建一个新文件。使用 `cat >` 命令时，你并非在创建新文件，而是：如果存在同名文件，则覆盖其内容；如果不存在，则创建新文件。要使用 `cat` 命令创建新文件，通常将 `cat` 与键盘输入结合使用，然后按 Ctrl+D 终止输入。`jdoe@u22s1:~$` **cat > greet4****How to say "Friend" in various languages?****Friend Ami Pengyou Tomodachi Chaver Arkadas Amigo Amico Dost Chingu Sadiq***#要退出，请按 Ctrl+D 键。*`jdoe@u22s1:~$` **more greet4** |
|   | `How to say “Friend” in various languages?``Friend Ami Pengyou Tomodachi Chaver Arkadas Amigo Amico Dost Chingu Sadiq`通过这个练习，你用多种语言写下了单词 `Friend`，但你可以使用相同的方法创建自己的句子，并享受其中的乐趣。 |
| ⑥ | 你也可以使用 `more` 命令查看文件内容。如果文件很长，你可以使用空格键向下翻页，或使用 Enter 键逐行向下滚动来浏览。要在阅读中途退出，可以使用 Ctrl+C 或 Ctrl+Z 组合键。以下是一个示例：使用 `cat` 命令将 `greet1`、`greet2` 和 `greet4` 的内容合并创建 `greet5`，然后使用 `more` 命令查看内容。`jdoe@u22s1:~$` **cat greet1 greet2 greet4 > greet5**`jdoe@u22s1:~$` **more greet5**`Can you say Hello in different languages?``Hi Bonjour Nihao Konichiwa Shalom Merhaba Hola Namaste Ciao Anyoung Marhaban``How to say "Friend" in various languages?``Friend Ami Pengyou Tomodachi Chaver Arkadas Amigo Amico Dost Chingu Sadiq`使用 `more` 命令，你可以轻松地浏览和阅读长文件。 |
| ⑦ | 你也可以使用 `less` 命令查看文件内容。与 `cat` 命令不同，`less` 不会立即在终端上打印全部内容，这对于较长的文件非常有用。要浏览内容，请使用空格键向下翻页，使用 Enter 键逐行向下滚动。要退出 `less`，你可以使用 Ctrl+Z，或者按 Ctrl+C 然后输入 `:q` 并按 Enter。以下是一个使用 `less` 命令查看 `greet5` 的示例：`jdoe@u22s1:~#` **less greet5**`Can you say Hello in different languages?``Hi Bonjour Nihao Konichiwa Shalom Merhaba Hola Namaste Ciao Anyoung Marhaban``How to say "Friend" in various languages?``Friend Ami Pengyou Tomodachi Chaver Arkadas Amigo Amico Dost Chingu Sadiq``greet5 (END)`*< Ctrl+Z 或 Ctrl+C 然后输入 :q >*`less` 命令允许轻松导航和阅读文件，尤其是在处理较长内容时。 |

提示

**需要免费、适合初学者的 Linux 学习资源吗？**

有时，最好的资源是免费的。感谢 Paul Cobbaut 慷慨地在 Linuxfun 网站上分享他的书籍 *Linux 基础*，你可以轻松地进入 Linux 的世界。我强烈推荐下载这个免费的 PDF 文件，并汲取其中宝贵的见解。

网址：[`https://linux-training.be/linuxfun.pdf`](https://linux-training.be/linuxfun.pdf)



### 练习 7-5\. 带选项的 `ls` 命令

你可能会好奇，深入这些练习与你实现 Python 网络自动化的直接目标有何关联。然而，将这些训练视为你学习之旅的基石至关重要。就像建造一座坚固的房子一样，你必须一块砖一块砖地垒砌。打好基础的过程至关重要。请充分利用本章的练习，并考虑探索更多线上和线下的 Linux 命令学习资料。

以下是本节中你将重点学习的一些基本 Linux 命令：

*   `ls`：列出文件和目录。
*   `ls -l`：显示文件和目录的详细信息。
*   `ls -a`：列出当前工作目录中的所有文件，包括隐藏文件。
*   `ls -al`：显示当前工作目录中文件和目录的详细信息，包括隐藏文件。
*   `ls -lh`：以人类可读的格式（例如 1K、2M）显示文件大小，以及其他文件和目录信息。

掌握这些基本的 `ls` 命令对于你的 Linux 和 Python 学习之旅至关重要。

| **#** | **任务** |
| --- | --- |
| ① | 使用带搜索关键字和通配符或贪婪匹配符 `*` 的 `ls` 命令。以下示例列出了当前工作目录中所有以 `greet` 开头的文件或文件夹。`jdoe@u22s1:~$` **pwd**`/home/jdoe``jdoe@u22s1:~$` **ls g***                                     *# 使用贪婪匹配符 * 显示所有以字母 'g' 开头的文件*`greet1  greet2  greet3  greet4  greet5``jdoe@u22s1:~$` **ls greet***                             *# 你可以更具体一些，进行更精确的搜索和显示*`greet1  greet2  greet3  greet4  greet5` |
| ② | 创建一个名为 `greetings` 的新目录，并使用带 `-d` 和 `-l`（长列表）选项的 `ls` 命令来区分文件和目录。注意 `greetings` 目录列表开头的字母 `d`；它表示这确实是一个目录。`jdoe@u22s1:~$` **mkdir greetings**`jdoe@u22s1:~$` **ls -d -l greet***`-rw-rw-r-- 1 jdoe jdoe   42 Sep  9 02:30 greet1``-rw-rw-r-- 1 jdoe jdoe   77 Sep  9 02:54 greet2``-rw-rw-r-- 1 jdoe jdoe  220 Sep  9 03:08 greet3``-rw-rw-r-- 1 jdoe jdoe  116 Sep  9 03:34 greet4``-rw-rw-r-- 1 jdoe jdoe  235 Sep  9 03:36 greet5``drwxrwxr-x 2 jdoe jdoe 4096 Sep  9 06:09 greetings` |
| ③ | `ls` 命令中的 `-a` 选项会列出所有文件，包括隐藏文件。隐藏文件通过其名称开头的点号（`.`）来标识。以下是使用 `ls -a` 的示例：`jdoe@u22s1:~$` **ls -a**`.           .cache    .profile             Documents  Templates  greet4``..          .config   .ssh                 Downloads  Videos     greet5``.bash_history  .hide_me   .sudo_as_admin_successful  Music      greet1     greetings``.bash_logout   .lesshst  .viminfo                   Pictures   greet2``.bashrc        .local    Desktop                    Public     greet3`在输出中，你可以看到名称以点号（`.`）开头的隐藏文件，以及普通文件和目录。 |
| ④ | 你可以组合各种 `ls` 选项来按需列出文件和目录。其他选项包括 `–R`、`-o`、`-g`、`-i`、`-s`、`-t`、`-S` 和 `-r`。使用 `ls man` 和 `man --help` 来查看各种选项。如果你有时间探索这些选项，可以上网花一两个小时查找每个选项并进行组合搭配。以下是 `–l`（列表）和 `–h`（人类可读）命令的组合使用：`jdoe@u22s1:~$` **ls -lh greet***`-rw-rw-r-- 1 jdoe jdoe   42 Sep  9 02:30 greet1``-rw-rw-r-- 1 jdoe jdoe   77 Sep  9 02:54 greet2``-rw-rw-r-- 1 jdoe jdoe  220 Sep  9 03:08 greet3``-rw-rw-r-- 1 jdoe jdoe  116 Sep  9 03:34 greet4``-rw-rw-r-- 1 jdoe jdoe  235 Sep  9 03:36 greet5`greetings:total 0 |

提示

**快速学习技巧：如何在 IT 学习中增加输出**

IT 学习是动态且多方面的。除了教科书，它还涉及阅读、在线研究、视频、课堂培训和动手实践。目标是吸收信息并将其转化为实用知识。

有效的学习取决于主动参与。提出问题，应用所学知识，教导他人，并协作。解决问题和测试能巩固知识。反思并重温概念以加深记忆。

持之以恒是关键。保持参与，追求新知识，并努力改进。致力于终身学习，积极参与、实践、教导和协作。这种方法能确保知识留存，并在不断变化的 IT 环境中赋能职业发展。

### 练习 7-6\. 创建、删除文件和目录及编写脚本

在本练习中，你将通过练习删除文件和目录来获得更多动手经验。


好的，作为一名高级文档工程师和翻译员，我将严格遵循您提供的注意事项和示例格式，将给定的英文文本翻译成中文。


| **#** | **任务** |
| --- | --- |
| ① | 如果你想删除目录中所有以相同名称开头的文件，可以使用 `rm filename*`。如果你想删除目录中的所有文件，可以使用 `rm *`，但使用 `rm` 命令时务必小心。接续上一个练习，让我们将所有以 `greet` 开头的文件移动到 `greetings` 目录中。`jdoe@u22s1:~$` **pwd**`/home/jdoe``jdoe@u22s1:~$` **ls**`Desktop    Downloads  Pictures  Templates  greet1  greet3  greet5``Documents  Music      Public    Videos     greet2  greet4  greetings``greetings:``total 0``jdoe@u22s1:~$` **mv greet* greetings/**                  *# 遇到错误，但文件仍被移动到 greetings 目录*`mv: cannot move 'greetings' to a subdirectory of itself, 'greetings/greetings'``jdoe@u22s1:~$` **ls**`Desktop  Documents  Downloads  Music  Pictures  Public  Templates  Videos  greetings``jdoe@u22s1:~$` **cd greetings/**`jdoe@u22s1:~/greetings$` **ls**`greet1  greet2  greet3  greet4  greet5` |
|   | `jdoe@u22s1:~/greetings$` **rm ***                              *# 删除目录中的所有文件，请谨慎使用*`jdoe@u22s1:~/greetings$` **ls -lh**`total 0` |
| ② | 现在，你将重新创建三个以 `greet` 开头的文件和三个以 `bye` 开头的文件。然后删除包含特定字符串的文件；你的目标是所有以数字 3 结尾的文件。`*` 用作通配符，可以替换所有前导字符，因此它只匹配以数字 3 结尾的文件。`jdoe@u22s1:~/greetings$` **pwd**`/home/jdoe/greetings``jdoe@u22s1:~/greetings$` **touch greet1 greet2 greet3 bye1 bye2 bye3**`jdoe@u22s1:~/greetings$` **ls**`bye1  bye2  bye3  greet1  greet2  greet3``jdoe@u22s1:~/greetings$` **find . -name "*3"**`./bye3``./greet3``jdoe@u22s1:~/greetings$` **rm *3**`jdoe@u22s1:~/greetings$` **ls**`bye1  bye2  greet1  greet2`*# 接下来，让我们使用 "rm greet*" 删除所有包含 greet 的文件。*`jdoe@u22s1:~/greetings$` **rm greet***`jdoe@u22s1:~/greetings$` **ls**`bye1  bye2` |
|   | *# 然后，让我们使用 "rm *" 删除目录中的所有文件。此时你应该得到一个空目录。*`jdoe@u22s1:~/greetings$` **rm ***`jdoe@u22s1:~/greetings$` **ls -lh**`total 0` |
| ③ | 如果你想以同样的方式删除一个目录，必须使用 `rm -r` 命令。此命令中的 `r` 表示*递归*。如果没有 `-r` 选项，Linux 会禁止删除目录，因此使用时要格外小心。在 `greetings` 目录中工作时，你将使用 bash shell 的循环功能（用 `{1..10}` 表示）创建 20 个目录。命令 `mkdir sayhi{1..10}` 将生成十个以 `sayhi` 开头的目录，`mkdir saybye{1..10}` 将创建另外十个以 `saybye` 开头的目录。由于操作相同，你可以执行单个命令 `mkdir sayhi{1..10} saybye{1..10}` 来创建所有 20 个目录，从而高效地达到相同结果。此方法也可用于创建多个文件；只需将 `mkdir` 命令替换为 `touch` 即可。要删除包含特定字符串的目录，请使用 `''` 通配符。例如，要删除包含 `hi` 的目录，请用 `*` 通配符将该词括起来，一个放在开头，一个放在结尾。完成此练习后，你应该得到一个空目录。`jdoe@u22s1:~/greetings$` **mkdir sayhi{1..10} saybye{1..10}**`jdoe@u22s1:~/greetings$` **ls**`saybye1   saybye2  saybye4  saybye6  saybye8  sayhi1   sayhi2  sayhi4  sayhi6  sayhi8``saybye10  saybye3  saybye5  saybye7  saybye9  sayhi10  sayhi3  sayhi5  sayhi7  sayhi9``jdoe@u22s1:~/greetings$` **rm *hi***`rm: cannot remove 'sayhi1': Is a directory`*[...为简洁起见，省略]* |
|   | `rm: cannot remove 'sayhi9': Is a directory``jdoe@u22s1:~/greetings$` **rm -r *hi***`jdoe@u22s1:~/greetings$` **ls**`saybye1  saybye10  saybye2  saybye3  saybye4  saybye5  saybye6  saybye7  saybye8  saybye9``jdoe@u22s1:~/greetings$` **rm -r *bye***`jdoe@u22s1:~/greetings$` **ls -lh**`total 0` |
| ④ | 现在，你要加快速度了。你将在单行命令中使用一个简单的 shell 循环脚本来创建 100 个文件，命名为 `g1` 到 `g100`。然后，列出文件以确认它们已创建。接下来，搜索所有以数字 4 结尾的文件，并使用 `rm` 命令将其删除。最后，删除所有以字母 `g` 开头的文件，并显示最终的空目录。`jdoe@u22s1:~/greetings$` **pwd**`/home/jdoe/greetings``jdoe@u22s1:~/greetings$` **for i in {1..100}; do touch "g$i"; done**      *# 使用简单的 shell 循环创建 100 个文件*`jdoe@u22s1:~/greetings$` **ls**`g1    g14  g2   g25  g30  g36  g41  g47  g52  g58  g63  g69  g74  g8   g85  g90  g96`*[...为简洁起见，省略]*`g13   g19  g24  g3  g35  g40  g46  g51  g57  g62  g68  g73  g79  g84  g9   g95``jdoe@u22s1:~/greetings$` **find . -name “*4”**   *# 搜索所有以数字 4 结尾的文件*`./g94``./g84` |
|   | *[...为简洁起见，省略]*`./g44``./g74``jdoe@u22s1:~/greetings$` **rm *4**                   *# 删除所有以数字 4 结尾的文件*`jdoe@u22s1:~/greetings$` **ls**`g1    g13  g19  g23  g29  g33  g39  g45  g5   g55  g6   g65  g7   g75  g8   g85  g9   g95`*[...为简洁起见，省略]*`g12   g18  g22  g28  g32  g38  g43  g49  g53  g59  g63  g69  g73  g79  g83  g89  g93  g99``jdoe@u22s1:~/greetings$` **rm g***                   *# 删除所有以字母 ‘g’ 开头的文件*`jdoe@u22s1:~/greetings$` **ls -lh**`total 0` |
| ⑤ | 在 `greetings` 目录中创建 100 个目录（`d1`, `d2`, `d3`, ... `d100`），并使用 bash shell 中的嵌套 `for` 循环在每个目录中放入一个对应的文件（`f1.txt`, `f2.txt`, ... `f100.txt`）。使用 `tree` 命令显示生成的目录结构，该命令展示了目录和文件的层级组织，显示有 100 个目录和 100 个文件。最后，使用 `rm -r d*` 命令删除所有以字母 `d` 开头的目录，从而有效地删除整个结构。`jdoe@u22s1:~/greetings$` **for i in {1..100}; do mkdir "d$i"; done**                      *# 创建 100 个目录用于练习*`jdoe@u22s1:~/greetings$` **ls**`d1    d14  d2   d25  d30  d36  d41  d47  d52  d58  d63  d69  d74  d8   d85  d90  d96`*[...为简洁起见，省略]* |
|   | `d13   d19  d24  d3   d35  d40  d46  d51  d57  d62  d68  d73  d79  d84  d9   d95``jdoe@u22s1:~/greetings$` **for i in {1..100}; do touch “d$i/f$i.txt”; done**          *# 在每个目录中创建 100 个 .txt 文件*`jdoe@u22s1:~/greetings$` **tree**`.``├── d1``│   └── f1.txt`*[...为简洁起见，省略]*`└── d99``└── f99.txt``100 directories, 100 files``jdoe@u22s1:~/greetings$` **rm -r d***            *# 使用单个 rm 命令删除所有目录和文本文件*`jdoe@u22s1:~/greetings$` **ls -lh**`total 0` |
| ⑥ | 使用 bash 脚本举例说明一系列任务，旨在 Linux 环境中自动化创建目录和文件。此示例将这些任务写入一个 shell 脚本，以实现目录和文件的创建。这种脚本化方法简化了原本繁琐的手动创建目录和文件的过程，体现了 Linux 环境中自动化的效率和强大功能。`jdoe@u22s1:~/greetings$` **vi create_100_d_f.sh**`jdoe@u22s1:~/greetings$` **cat create_100_d_f.sh****#!/bin/bash****# 创建 100 个目录****for i in {1..100}; do** |
|   | **mkdir “d$i”****done****# 在每个目录中创建一个对应名称的文件****for i in {1..100}; do****touch “d$i/f$i.txt”****done**`jdoe@u22s1:~/greetings$` **ls -lh**`total 4.0K``-rw-rw-r-- 1 jdoe jdoe 193 Sep  9 07:35 create_100_d_f.sh``jdoe@u22s1:~/greetings$` **chmod +x create_100_d_f.sh**           *# 使脚本可执行*`jdoe@u22s1:~/greetings$` **ls -lh**`total 4.0K``-rwxrwxr-x 1 jdoe jdoe 193 Sep  9 07:35 create_100_d_f.sh``jdoe@u22s1:~/greetings$` **./create_100_d_f.sh**                           *# 执行 shell 脚本以创建文件*`jdoe@u22s1:~/greetings$` **ls**`create_100_d_f.sh  d13  d19  d24  d3   d35  d40  d46  d51  d57  d62  d68  d73  d79  d84  d9   d95`*[...为简洁起见，省略]*`d12                d18  d23  d29  d34  d4   d45  d50  d56  d61  d67  d72  d78  d83  d89  d94` |
| ⑦ | 虽然这不是一个专注于 Python 的部分，但这是一个绝佳的机会来演示如何使用 Python 脚本完成相同的任务。要使用 Python 实现相同目标，请创建一个扩展名为 `.py` 的 Python 脚本。在此例中，创建一个名为 `create_100_d_f.py` 的 Python 文件。为了区分由 Python 创建的文件，将目录名称修改为以字母 `p` 开头，文件名称以字母 `x` 开头。`jdoe@u22s1:~/greetings$` **vi create_100_d_f.py**`jdoe@u22s1:~/greetings$` **cat create_100_d_f.py****import os****for i in range(1, 101):        # 创建 100 个目录****d_name = f'p{i}'****os.makedirs(d_name, exist_ok=True)****for i in range(1, 101):        # 在每个目录中创建一个文件****d_name = f'p{i}'****f_name = f'x{i}.txt'****f_path = os.path.join(d_name, f_name)****with open(f_path, 'w'):****pass**`jdoe@u22s1:~/greetings$` **python3 create_100_d_f.py**`jdoe@u22s1:~/greetings$` **ls**`create_100_d_f.py  d17  d27  d37  d47  d57  d67  d77  d87  d97   p16  p26  p36  p46  p56  p66  p76  p86  p96``create_100_d_f.sh  d18  d28  d38  d48  d58  d68  d78  d88  d98   p17  p27  p37  p47  p57  p67  p77  p87  p97`*[...为简洁起见，省略]* |
|   | `d16                d26  d36  d46  d56  d66  d76  d86  d96  p15   p25  p35  p45  p55  p65  p75  p85  p95``jdoe@u22s1:~/greetings$` **tree**`.``├── create_100_d_f.py``├── create_100_d_f.sh``├── d1``│   └── f1.txt`*[...为简洁起见，省略]*`└── p99``└── x99.txt` |



在 dynamite 示例中，你使用 Bash 命令行创建了 100 个文件和 100 个目录。接着，你开发并运用了一个 shell 程序，生成了 100 个目录，并在每个目录中创建了 100 个文件。为了增添一点趣味，你使用 Python 程序复现了相同的功能，额外生成了 100 个目录和 100 个文件。在使用 Linux 时，学习如何编写 Bash shell 脚本非常有价值，因为它们可以补充你的 Python 脚本技能。本节旨在展示 Linux 中 Bash shell 脚本的真正威力和便利性，并演示如何使用 Python 脚本实现相同目标。

### 练习 7-7\. 创建一个 Python 应用程序，使文件可执行，添加 Shebang，并运行该应用程序

本练习结合了你目前所学的 Linux 命令来与 Python 文件进行交互。创建好 Python `.py` 文件后，你可以使用 `chmod` 命令修改文件的权限。在调整 Python 脚本文件的属性使其可执行时，这个 Linux 命令非常有用。目前，用户的主目录中没有任何 Python 文件。让我们立即生成一个基本的 Python 脚本，并观察该脚本的处理过程：

| **#** | **任务** |
| --- | --- |
| ① | 要在 Linux 中创建 Python 脚本，需在文件名后添加 `.py` 文件扩展名。你可以使用熟悉的 `echo` 和 `cat` 命令，或者使用本章中已熟悉的 vi 或 nano 文本编辑器来创建 Python 脚本。单词 `Automation` 后面的 `\n` 表示在脚本中插入或更改了一个换行符。继续生成此文件，并使用命令 `python3 print5times.py` 运行该应用程序，以确认脚本能顺利执行。`jdoe@u22s1:~/greetings$` **cd ..**`jdoe@u22s1:~$` **pwd**`/home/jdoe``jdoe@u22s1:~$` **mkdir myscript && cd myscript**`jdoe@u22s1:~/myscript$` **echo "x = 'Python Network Automation\n'" > print5times.py**`jdoe@u22s1:~/myscript$` **more print5times.py**`x = 'Python Network Automation\n'``jdoe@u22s1:~/myscript$` **cat >> print5times.py****print(x*5)**                                                           *# 输入代码 "print(x*5)"**<Ctrl+D> 退出*`jdoe@u22s1:~/myscript$` **more print5times.py**`x = 'Python Network Automation\n'``print(x*5)``jdoe@u22s1:~/myscript$` **python3 print5times.py**`Python Network Automation``Python Network Automation``Python Network Automation``Python Network Automation``Python Network Automation` |
| ② | 现在，你已经成功创建了一个可运行的 Python 脚本（或应用程序），并检查了它的文件模式。这个文件确实可以被称为应用程序，因为每次执行它时，它都会打印五次 `x`。要检查文件的访问权限，执行 `ls -l print5times.py` 命令，并观察以 `-rw-r--r--` 开头的输出。如你所见，它缺少 `x` 或可执行级别的权限。要使此文件能够作为可执行应用程序运行，而无需每次都指定 Python 3，你必须修改其属性以包含 `x` 权限。`jdoe@u22s1:~/myscript$` **ls -l print5times.py**`-rw-rw-r-- 1 jdoe jdoe 45 Sep  9 08:23 print5times.py``jdoe@u22s1:~/myscript$` **./print5times.py**`-bash: ./print5times.py: Permission denied`使用 `chmod +x print5times.py` 使脚本可执行。文件颜色应自动变为绿色，表示现在这是一个可执行文件。`jdoe@u22s1:~/myscript$` **chmod +x print5times.py**`jdoe@u22s1:~/myscript$` **ls -l print5times.py**`-rwxrwxr-x 1 jdoe jdoe 45 Sep  9 08:23 print5times.py`尝试在不使用 `python3` 命令的情况下运行该应用程序。但当你运行脚本时，会遇到意外的标记错误，因为你没有在顶部添加臭名昭著的 shebang `(#!/usr/bin/python3`) 行。Shebang 行定义了解释器的位置。`jdoe@u22s1:~/myscript$` **./print5times.py**`./print5times.py: line 1: x: command not found```./print5times.py: line 2: syntax error near unexpected token `x*5'````./print5times.py: line 2: `print(x*5)'`` |
| ③ | 让我们通过在开头添加 `#!/usr/bin/python3` (shebang) 来增强这个脚本。为此，你将使用带有 `-i` 和 `-e` 选项的 `sed` 命令。`sed` 是 Stream Editor（流编辑器）的缩写，是一个专为文本处理而设计的强大 Linux/UNIX 工具。目前你不需要完全精通它的使用，但对其基本工作原理有所了解将在未来非常有用。`jdoe@u22s1:~/myscript$` **cat print5times.py**`x = 'Python Network Automation\n'``print(x*5)``jdoe@u22s1:~/myscript$` **sed -i -e '1i#!/usr/bin/python3\' print5times.py**   *# 使用 sed 在顶部添加 shebang 行*`jdoe@u22s1:~/myscript$` **cat print5times.py**`#!/usr/bin/python3`                                                           *# 此行为上述 sed 命令所添加*`x = 'Python Network Automation\n'``print(x*5)`现在你已确认 shebang 行位于第一行。从工作目录运行该 Python 脚本。它应该会打印五次 `x`，如下所示：`jdoe@u22s1:~/myscript$` **./print5times.py**`Python Network Automation`*[...为简洁起见省略]* |
| ④ | 如果你想每次运行应用程序时都不使用 `./` 呢？你可以使用 Linux 命令 `PATH="$(pwd):$PATH"`，但请记住，一旦你的 Linux 终端会话结束，添加的 `PATH` 将会重置并消失。`jdoe@u22s1:~/myscript$` **ls -lh print5times.py**`-rwxrwxr-x 1 jdoe jdoe 64 Sep  9 08:39 print5times.py``jdoe@u22s1:~/myscript$` **PATH="$(pwd):$PATH"**     *# 仅为本次会话添加路径*`jdoe@u22s1:~/myscript$` **print5times.py**`Python Network Automation`*[...为简洁起见省略]*`jdoe@u22s1:~/myscript$` **logout**                                      *# 你将被注销**# 你必须重新登录才能开始此任务。*`jdoe@u22s1:~$` **cd myscript/**`jdoe@u22s1:~/myscript$` **print5times.py**`print5times.py: command not found` |
| ⑤ | 要将 `~/myscript` 目录或当前工作目录永久添加到 `PATH` 变量中，请使用以下命令。这样，即使退出会话并重新登录，你仍然可以运行脚本而无需使用 `./`。添加路径后，记得通过执行 `source ~/.bashrc` 或 `exec bash` 来重启 bash，以确保更改生效。`jdoe@u22s1:~/myscript#` **echo "export PATH=\$PATH:$(pwd)" >> ~/.bashrc**    *# 向 .bashrc 添加永久路径*`jdoe@u22s1:~/myscript#` **exec bash**  *#(source ~/.bashrc)  重启 bash*`jdoe@u22s1:~/myscript#` **print5times.py**`Python Network Automation`*[...为简洁起见省略]*`jdoe@u22s1:~/myscript$` **logout**                             *# 你将被注销**# 你必须重新登录才能开始此任务。*`jdoe@u22s1:~$` **cd myscript/**`jdoe@u22s1:~/myscript$` **print5times.py**            *# 即使在新登录后，你仍然可以仅使用文件名运行 Python 应用程序*`Python Network Automation`*[...为简洁起见省略]* |



拓展你的知识：

**进一步提升你的 Linux 知识并获得认证？**

如果你有兴趣深入研究 Linux，可以考虑考取 Linux 专业协会 101（LPI 101）以及红帽的 RHCSA/RHCE 等认证。对于有时间且资源充足的人，线上线下都有大量免费和付费的培训课程可供选择。如果你想进一步了解 LPI 和 RHCE 认证路径，请查阅以下链接。

Linux 专业协会网址：[`https://www.lpi.org/`](https://www.lpi.org/)

红帽认证系统管理员（RHCSA）网址：[`https://www.redhat.com/en/services/certification/rhcsa`](https://www.redhat.com/en/services/certification/rhcsa)

红帽认证工程师网址：[`https://www.redhat.com/en/services/certification/rhce`](https://www.redhat.com/en/services/certification/rhce)

## 总结

在本章中，你真正踏上了深入 Linux 核心的旅程，在基本的文件和目录管理技能方面打下了坚实的基础。虽然并非每位读者都立志成为专业的 Linux 管理员，但扎实掌握 Linux 技能无疑极具价值，尤其是在应对复杂生产环境的错综复杂局面时。遗憾的是，许多 Python 网络自动化资源往往忽视了扎实的 Linux 管理技能的重要性。然而，本章强调了 Linux、Python 和网络自动化之间的内在联系，标志着你在网络自动化事业中迈向成功的第一步。你已经为你的 Linux 之旅勤勉地打下了基础，请放心，真正的冒险才刚刚开始。当你完成本章的文件和目录练习时，必须认识到你仅仅触及了 Linux 能力的皮毛。然而，你在此处学到的知识足以应对后续 Python 网络自动化实验中的任务。请记住，在 Linux 文件和目录导航方面进行定期练习是精通的关键，因此请将其作为日常工作的习惯。正是在这种环境中，Python 网络自动化的真正魔力才会展现。

下一章将介绍用于查找关键系统信息的重要 Linux 命令。当你告别第 7 章时，请为你掌握 Linux 核心技能的进步感到自豪；这一基础将在后续章节中为你提供良好支持。准备好探索更多 Linux 见解，并在你深入 Python 网络自动化世界的过程中加深你的理解。

# 8. Linux 基础 II – TCP/IP 服务

本章将基于前几章获得的基础知识，带你更深入地了解 Linux 操作系统管理的实践方面。无论你是希望扩展专业知识的 Linux 新手，还是旨在加深理解的经验丰富的用户，本章都将提供宝贵的见解。你的旅程从揭示 Linux 系统的关键细节开始，包括其内核和发行版版本的重要信息，这构成了你 Linux 体验的基石。接下来，你将探索诸如 `netstat`、`nc` 和 `telnet` 等多功能命令。这些是强大的工具，可帮助你验证和排查 TCP/IP 及 UDP 端口问题、诊断网络问题并有效管理你的 Linux 网络基础设施。除此之外，你还将深入研究基本文件传输和时间服务的安装与配置，包括 TFTP、FTP、SFTP 和 NTP 服务，所有这些都在一台 Linux 服务器上完成。掌握这些服务的设置是你在成为熟练 Linux 管理员道路上的关键一步。

![](img/492721_2_En_8_Figa_HTML.jpg)

一页显示从 1 到 5 的五个选项卡。一个向下的箭头指向选项卡 3。

警告

**本书是垫脚石——通过额外阅读来进一步学习 Linux！**

在 Linux 文献领域，有大量书籍可供选择，有些专门针对特定的 Linux 发行版，有些则专注于特定服务，通常长达数百页。相比之下，本书的目标是精简你的学习体验，为 Python 网络自动化打下坚实基础。由于只有四章专门讨论 Linux 主题，我精心挑选了最核心的主题，为你使用 Linux 服务器进行网络自动化的旅程做好准备。如果你是 Linux 新手，并且希望更深入地理解 Linux 操作系统，我建议你探索适合你特定需求的专门 Linux 书籍。在 Amazon.com 上简单搜索一下，就会发现大量写得不错的 Linux 书籍可供选择。

## Linux 信息：内核与发行版版本

许多 Linux 新用户通常从一个基本问题开始他们的旅程：**如何确定我的 Linux 发行版和当前运行内核的确切版本？** Linux 内核是 Linux 操作系统的基石，充当计算机硬件与其运行进程之间的关键中介。那么，如何检查系统上运行的 Linux 内核和发行版的版本呢？本章的练习主要围绕两个流行的发行版：Fedora（基于 Red Hat）和 Ubuntu（基于 Debian 的操作系统）。请记住，由于发行版不同，命令语法可能存在一些差异，导致某些命令在一个发行版上有效，但在另一个发行版上无效。如果出现此类差异，我会给出提醒。尽管如此，重要的是要注意，在大多数情况下，Linux 命令在各种发行版中保持一致。适应这些细微差别是使用操作系统时学习过程的一部分。起初，Fedora 和 Ubuntu 之间的区别可能看起来很大，但实际上，这些发行版有许多相似之处。此外，值得一提的是，本章深入探讨了更广泛的 Linux 网络工具及其各自的使用场景。这种扩展覆盖尤其相关，因为相当一部分读者对网络以及在其 Linux 系统上排查网络相关问题有着浓厚的兴趣。

在本章中，你将使用 Fedora 38（f38s1，IP：192.168.127.10）服务器执行大部分任务。此外，在启用各种 IP 服务时，你可能还会使用 Ubuntu 服务器（u22s1，IP：192.168.127.20）和你的 Windows 主机进行特定的测试。



| # | Fedora 38 | Ubuntu 22 |
| --- | --- | --- |
| ① | 如何检查 Linux 内核版本？使用带有不同选项的 `uname` 命令。`uname` 命令提供有关系统的信息；在 Fedora 和 Ubuntu 上，`uname` 命令的用法完全相同。 |
|   | `[jdoe@f38s1 ~]$` **uname --a**`Linux f38s1.pynetauto.com 6.2.9-300.fc38.x86_64 #1 SMP PREEMPT_DYNAMIC Thu Mar 30 22:32:5``[jdoe@f38s1 ~]$` **uname -s** `# 操作系统名称``Linux``[jdoe@f38s1 ~]$` **uname -n** `# 网络或主机名``f38s1.pynetauto.com``[jdoe@f38s1 ~]$` **uname -r** `# 内核版本``6.2.9-300.fc38.x86_64``[jdoe@f38s1 ~]$` **uname -v** `# 内核详细信息``#1 SMP PREEMPT_DYNAMIC Thu Mar 30 22:32:58 UTC 2023``[jdoe@f38s1 ~]$` **uname -m** `# 处理器类型``x86_64``[jdoe@f38s1 ~]$` **uname -p**`unknown``[jdoe@f38s1 ~]$` **uname -i**`unknown``[jdoe@f38s1 ~]$` **uname -o** `# 操作系统名称``GNU/Linux` | `jdoe@u22s1:~$` **uname --all**`Linux u22s1.pynetauto.com 5.15.0-83-generic #92-Ubuntu SMP Mon Aug 14 09:30:42 UTC 2023 x8``jdoe@u22s1:~$` **uname -s**`Linux``jdoe@u22s1:~$` **uname -n**`u22s1.pynetauto.com``jdoe@u22s1:~$` **uname -r**`5.15.0-83-generic``jdoe@u22s1:~$` **uname -v**`#92-Ubuntu SMP Mon Aug 14 09:30:42 UTC 2023``jdoe@u22s1:~$` **uname -m**`x86_64``jdoe@u22s1:~$` **uname -p** `# 处理器类型/架构``x86_64``jdoe@u22s1:~$` **uname -I** `# 硬件平台/架构``x86_64``jdoe@u22s1:~$` **uname -o**`GNU/Linux` |
| ② | `uname` 命令的选项可以任意组合使用。要查看所有可用的命令选项并获取帮助，请使用 `uname --help` 命令。 |
|   | `[jdoe@f38s1 ~]$` **uname -nr**`f38s1.pynetauto.com 6.2.9-300.fc38.x86_64``[jdoe@f38s1 ~]$` **uname -nv**`f38s1.pynetauto.com #1 SMP PREEMPT_DYNAMIC Thu Mar 30 22:32:58 UTC 2023``[jdoe@f38s1 ~]$` **uname -vr**`6.2.9-300.fc38.x86_64 #1 SMP PREEMPT_DYNAMIC Thu Mar 30 22:32:58 UTC 2023``[jdoe@f38s1 ~]$` **uname -nmv**`f38s1.pynetauto.com #1 SMP PREEMPT_DYNAMIC Thu Mar 30 22:32:58 UTC 2023 x86_64` | `jdoe@u22s1:~$` **uname -nr**`u22s1.pynetauto.com 5.15.0-83-generic``jdoe@u22s1:~$` **uname -nv**`u22s1.pynetauto.com #92-Ubuntu SMP Mon Aug 14 09:30:42 UTC 2023``jdoe@u22s1:~$` **uname -vr**`5.15.0-83-generic #92-Ubuntu SMP Mon Aug 14 09:30:42 UTC 2023``jdoe@u22s1:~$` **uname -nmv**`u22s1.pynetauto.com #92-Ubuntu SMP Mon Aug 14 09:30:42 UTC 2023 x86_64` |
| ③ | 在 Fedora、CentOS 和 Red Hat 操作系统上，你也可以使用 `grep` 命令来检查 Grub 环境块。使用 `grep saved_entry /boot/grub2/grubenv` 命令。请注意，此命令在基于 Debian 的 Linux 发行版上无效，如右侧所示。 |
|   | `[jdoe@f38s1 ~]$` **sudo grep saved_entry /boot/grub2/grubenv**`[sudo] password for jdoe:` *******************`saved_entry=cd2656d3f38240e59171e3ceff1aba99-6.2.9-300.fc38.x86_64` | `jdoe@u22s1:~$` **sudo grep saved_entry /boot/grub2/grubenv**`[sudo] password for jdoe:` *******************`grep: /boot/grub2/grubenv: No such file or directory` |
| ④ | 使用 `hostnamectl` 检查主机名、操作系统、内核版本、架构以及其他信息。 |
|   | `[jdoe@f38s1 ~]$` **hostnamectl**`Static hostname: f38s1.pynetauto.com``Icon name: computer-vm``Chassis: vm` ![](img/492721_2_En_8_Figb_HTML.gif)虚拟机图标。`Machine ID: cd2656d3f38240e59171e3ceff1aba99``Boot ID: 1368b688822c4eb488633abdcedf4a5a``Virtualization: vmware``Operating System: Fedora Linux 38 (Server Edition)``CPE OS Name: cpe:/o:fedoraproject:fedora:38``OS Support End: Tue 2024-05-14``OS Support Remaining: 7month 4w 1d``Kernel: Linux 6.2.9-300.fc38.x86_64``Architecture: x86-64``Hardware Vendor: VMware, Inc.``Hardware Model: VMware Virtual Platform``Firmware Version: 6.00``Firmware Date: Thu 2020-11-12` | `jdoe@u22s1:~$` **hostnamectl**`Static hostname: u22s1.pynetauto.com``Icon name: computer-vm``Chassis: vm``Machine ID: aa52429b785146cdbb5ad36ce024b15b``Boot ID: 6b3245a926bc445283b79022319291f9``Virtualization: vmware``Operating System: Ubuntu 22.04.3 LTS``Kernel: Linux 5.15.0-83-generic``Architecture: x86-64``Hardware Vendor: VMware, Inc.``Hardware Model: VMware Virtual Platform` |
| ⑤ | 你也可以使用 `lsb_release -d` 命令来验证你的操作系统。与 Ubuntu 不同，Fedora 默认没有预装 LSB（Linux 标准基础）。你可以通过执行 `yum install -y redhat-lsb` 命令来安装它，或者直接运行 `lsb_release -d` 并在提示安装时输入 Y 来安装。你还可以使用 `-sc` 和 `-a` 选项来获取关于 Linux 操作系统的更多信息。 |
|   | `[jdoe@f38s1 ~]$` **lsb_release -d**`-bash: lsb_release: command not found``[jdoe@f38s1 ~]$` **sudo dnf install redhat-lsb -y***[...为简洁起见省略]*`[jdoe@f38s1 ~]$ lsb_`**release -d**`Description:    Fedora release 38 (Thirty Eight)``[jdoe@f38s1 ~]$` **lsb_release -sc**`ThirtyEight``[jdoe@f38s1 ~]$` **lsb_release -a**`LSB Version:    :core-4.1-amd64:core-4.1-noarch:cxx-4.1-amd64:cxx-4.1-noarch:desktop-4.1-amd64:desktop-4.1-noarch:languages-4.1-amd64:languages-4.1-noarch:printing-4.1-amd64:printing-4.1-noarch``Distributor ID: Fedora``Description:    Fedora release 38 (Thirty Eight)``Release:        38``Codename:       ThirtyEight` | `jdoe@u22s1:~$` **lsb_release -d**`Description:    Ubuntu 22.04.3 LTS``jdoe@u22s1:~$` **lsb_release -sc**`jammy``jdoe@u22s1:~$` **lsb_release -a**`No LSB modules are available.``Distributor ID: Ubuntu``Description:    Ubuntu 22.04.3 LTS``Release:        22.04``Codename:       jammy` |
| ⑥ | 你也可以使用带有通配符（`*`）的 `cat` 命令从 `/etc/` 目录获取额外的系统信息。值得注意的是，此方法在两种 Linux 发行版上均有效。要检查 Linux 发行版的版本信息，只需运行 `cat /etc/*release` 命令。这个 `cat` 命令值得记住，因为它能提供大量关于 Linux 操作系统的信息。 |
|   | `[jdoe@f38s1 ~]$` **cat /etc/*release**`c/*release``Fedora release 38 (Thirty Eight)``NAME="Fedora Linux"``VERSION="38 (Server Edition)"``ID=fedora``VERSION_ID=38``VERSION_CODENAME=""``PLATFORM_ID="platform:f38"``PRETTY_NAME="Fedora Linux 38 (Server Edition)"``ANSI_COLOR="0;38;2;60;110;180"``LOGO=fedora-logo-icon``CPE_NAME="cpe:/o:fedoraproject:fedora:38"``HOME_URL="https://fedoraproject.org/"``DOCUMENTATION_URL="https://docs.fedoraproject.org/en-US/fedora/f38/system-administrators-guide/"``SUPPORT_URL="https://ask.fedoraproject.org/"`*[...为简洁起见省略]*`Fedora release 38 (Thirty Eight)` | `jdoe@u22s1:~$` **cat /etc/*release**`DISTRIB_ID=Ubuntu``DISTRIB_RELEASE=22.04``DISTRIB_CODENAME=jammy``DISTRIB_DESCRIPTION="Ubuntu 22.04.3 LTS"``PRETTY_NAME="Ubuntu 22.04.3 LTS"``NAME="Ubuntu"``VERSION_ID="22.04"``VERSION="22.04.3 LTS (Jammy Jellyfish)"``VERSION_CODENAME=jammy``ID=ubuntu``ID_LIKE=debian``HOME_URL="https://www.ubuntu.com/"``SUPPORT_URL="https://help.ubuntu.com/"``BUG_REPORT_URL="https://bugs.launchpad.net/ubuntu/"``PRIVACY_POLICY_URL="https://www.ubuntu.com/legal/terms-and-policies/privacy-policy"``UBUNTU_CODENAME=jammy` |
| ⑦ | `lscpu` 命令提供关于 CPU 的详细信息，包括其架构、核心数、线程数以及其他与处理器相关的细节。 |
|   | `[jdoe@f38s1 ~]$` **lscpu**`Architecture:            x86_64``CPU op-mode(s):  32-bit, 64-bit``Address sizes:        45 bits physical, 48 bits virtual``Byte Order:         Little Endian``CPU(s):                  1``On-line CPU(s) list:   0``Vendor ID:              GenuineIntel``Model name:            Intel(R) Core(TM) i7-6700HQ CPU @ 2.60GHz``CPU family:          6``Model:               94``Thread(s) per core:  1``Core(s) per socket:  1``Socket(s):           1``Stepping:            3`*[...为简洁起见省略]* | `jdoe@u22s1:~$` **lscpu**`Architecture:         x86_64``CPU op-mode(s):  32-bit, 64-bit``Address sizes:      45 bits physical, 48 bits virtual``Byte Order:       Little Endian``CPU(s):                  2``On-line CPU(s) list:   0,1``Vendor ID:           GenuineIntel``Model name:        Intel(R) Core(TM) i7-6700HQ CPU @ 2.60GHz``CPU family:          6``Model:               94``Thread(s) per core:  1``Core(s) per socket:  1``Socket(s):           2``Stepping:            3`*[...为简洁起见省略]* |
| ⑧ | `Inxi` 是一个多功能的 Linux 命令行系统信息工具，提供全面的硬件和软件详细信息。这使得它对于系统诊断和信息收集非常有价值。要使用它，你必须先安装它，`inxi -F` 命令可以提供广泛的系统信息。`# 对于 Fedora 服务器``[jdoe@f38s1 ~]$` **sudo dnf install inxi -y***[...为简洁起见省略]*`[jdoe@f38s1 ~]$` **inxi -F**`System:``Host: f38s1.pynetauto.com Kernel: 6.2.9-300.fc38.x86_64 arch: x86_64 bits: 64 Console: pty pts/0``Distro: Fedora release 38 (Thirty Eight)` |
|   | `Machine:``Type: Vmware System: VMware product: VMware Virtual Platform v: N/A serial: <superuser required>``Mobo: Intel model: 440BX Desktop Reference Platform serial: <superuser required> BIOS: Phoenix``v: 6.00 date: 11/12/2020``CPU:``Info: single core model: Intel Core i7-6700HQ bits: 64 cache: L2: 256 KiB``Speed (MHz): 2592 min/max: N/A core: 1: 2592``Graphics:``Device-1: VMware SVGA II Adapter driver: vmwgfx v: 2.20.0.0``Display: unspecified server: N/A driver: gpu: vmwgfx tty: 110x67``API: N/A Message: No display API data available in console. Headless machine?``Audio:``Device-1: Ensoniq ES1371/ES1373 / Creative Labs CT2518 driver: snd_ens1371``API: ALSA v: k6.2.9-300.fc38.x86_64 status: kernel-api``Network:``Device-1: Intel 82371AB/EB/MB PIIX4 ACPI type: network bridge driver: N/A``Device-2: VMware VMXNET3 Ethernet driver: vmxnet3``IF: ens160 state: up speed: 10000 Mbps duplex: full mac: 00:0c:29:05:bc:8c``Drives:``Local Storage: total: 60 GiB used: 3.05 GiB (5.1%)``ID-1: /dev/nvme0n1 vendor: VMware model: Virtual NVMe Disk VMware NVME size: 60 GiB``Partition:``ID-1: / size: 14.94 GiB used: 2.83 GiB (19.0%) fs: xfs dev: /dev/dm-0``ID-2: /boot size: 960 MiB used: 224.8 MiB (23.4%) fs: xfs dev: /dev/nvme0n1p2` |
|   | `Swap:``ID-1: swap-1 type: zram size: 3.81 GiB used: 0 KiB (0.0%) dev: /dev/zram0``Sensors:``Src: lm-sensors+/sys Message: No sensor data found using /sys/class/hwmon or lm-sensors.``Info:``Processes: 163 Uptime: 1h 46m Memory: total: 4 GiB available: 3.81 GiB used: 614.6 MiB (15.7%)``Init: systemd target: multi-user (3) Shell: Bash inxi: 3.3.29``# 对于 Ubuntu 服务器``jdoe@u22s1:~$` **sudo apt install inxi -y***[...为简洁起见省略]*`jdoe@u22s1:~$` **inxi -F**`System:``Host: u22s1.pynetauto.com Kernel: 5.15.0-83-generic x86_64 bits: 64 Console: pty pts/0``Distro: Ubuntu 22.04.3 LTS (Jammy Jellyfish)`*[...为简洁起见省略]* |
| ⑨ | `Neofetch` 是 Linux 中一个有趣且信息丰富的命令行系统信息工具。使用 `neofetch` 命令前必须先安装它。运行时，`neofetch` 会以图形方式显示系统信息（见图 8-1 和 8-2），包括操作系统、内核、CPU、GPU、内存等详细信息。它通常用于以视觉上吸引人的方式显示系统信息，并且可以根据用户偏好进行自定义。`# 对于 Fedora 服务器``[jdoe@f38s1 ~]$` **neofetch**`-bash: neofetch: command not found``[jdoe@f38s1 ~]$` **sudo dnf install neofetch -y***[...为简洁起见省略]*`[jdoe@f38s1 ~]$` **neofetch**![](img/492721_2_En_8_Fig1_HTML.jpg)左侧：以无穷符号模式显示的系统信息图形。右侧：包含操作系统、主机、内核、运行时间、软件包、Shell、分辨率、终端、CPU、GPU 和内存的详细信息。图 8-1neofetch Fedora |
|   | `# 对于 Ubuntu 服务器``jdoe@u22s1:~$` **neofetch**`Command 'neofetch' not found, but can be installed with:``sudo apt install neofetch``jdoe@u22s1:~$` **sudo apt install neofetch -y***[...为简洁起见省略]*`jdoe@u22s1:~$` **neofetch**![](img/492721_2_En_8_Fig2_HTML.jpg)左侧：以圆形模式显示的系统信息图形。右侧：包含操作系统、主机、内核、运行时间、软件包、Shell、分辨率、终端、CPU、GPU 和内存的详细信息。图 8-2neofetch Ubuntu |



## 系统信息与监控

在系统信息与监控领域，有几个基本命令可供使用。首先，`hostname` 命令可提供系统的唯一标识符，即主机名。如果需要了解系统运行时间、用户数量和平均负载等信息，可以使用 `uptime` 命令。要全面查看磁盘空间使用情况（包括分区详情并以人类可读格式显示），`df -h` 命令是首选。在内存使用方面，`free -m` 命令会显示统计信息，包括以兆字节为单位的总内存、已用内存和空闲内存。如果你需要列出块设备（如磁盘和分区）及其大小和挂载点，`lsblk` 命令非常有用。最后，要获取正在运行的进程的详细列表（包括用户、进程 ID、CPU 使用率和内存使用率），`ps aux` 命令可以满足需求。这些命令是系统管理员和用户有效监控和管理系统资源的基本工具。现在，让我们在你的 Linux 机器上试试这些命令。

| # | 任务 |
| --- | --- |
| ① | `hostname`：显示系统的唯一标识符（主机名）。`[jdoe@f38s1 ~]$` **hostname**`f38s1.pynetauto.com` |
| ② | `uptime`：提供系统运行时间、用户数量和平均负载的信息。`[jdoe@f38s1 ~]$` **uptime**`14:13:39 up 3 min,  1 user,  load average: 0.46, 0.64, 0.30` |
| ③ | `df -h`：以人类可读格式显示磁盘空间使用情况及分区详情。`[jdoe@f38s1 ~]$` **df -h**`Filesystem               Size  Used Avail Use% Mounted on``devtmpfs                 4.0M     0  4.0M   0% /dev``tmpfs                    2.0G     0  2.0G   0% /dev/shm``tmpfs                    781M  1.4M  780M   1% /run``/dev/mapper/fedora-root   15G  2.9G   13G  20% /``tmpfs                    2.0G     0  2.0G   0% /tmp``/dev/nvme0n1p2           960M  225M  736M  24% /boot``tmpfs                    391M  4.0K  391M   1% /run/user/1000` |
| ④ | `free -m`：显示内存使用情况，包括以兆字节为单位的总内存、已用内存和空闲内存。`[jdoe@f38s1 ~]$` **free -m**`total      used      free    shared  buff/cache   available``Mem:       3902      269     3438    1     193    3417``Swap:      3901      0       3901` |
| ⑤ | `lsblk`：列出块设备（如磁盘和分区），显示大小和挂载点。在 Ubuntu 中，磁盘名称将为 `sda`，分区名称将类似于 `sda1`、`sda2`、`sda3`。在 Fedora 或 CentOS Stream 等 Red Hat Linux 发行版中，磁盘名称采用 `nvme0n1` 的形式。`[jdoe@f38s1 ~]$` **lsblk**`NAME             MAJ:MIN RM  SIZE RO TYPE MOUNTPOINTS``sr0               11:0    1  2.3G  0 rom``zram0            252:0    0  3.8G  0 disk [SWAP]``nvme0n1          259:0    0   60G  0 disk``├─nvme0n1p1     259:1    0    1M  0 part``├─nvme0n1p2     259:2    0    1G  0 part /boot``└─nvme0n1p3     259:3    0   59G  0 part``└─fedora-root   253:0    0   15G  0 lvm  /` |
| ⑥ | `ps aux`：列出正在运行的进程，包含用户、PID、CPU 和内存使用详情。`[jdoe@f38s1 ~]$` **ps aux**`USER         PID %CPU %MEM    VSZ   RSS TTY      STAT START   TIME COMMAND``root           1  0.9  0.6 153112 26576 ?        Ss   14:10   0:03 /usr/lib/systemd/systemd rhgb --switched-ro``root           2  0.0  0.0      0     0 ?        S    14:10   0:00 [kthreadd]`*[为简洁起见省略]* |
| ⑦ | `systemctl list-units`：检查 Linux 服务器上正在运行或未激活的服务。你可以使用建议的选项运行以下 `systemctl list-units` 命令。`[jdoe@f38s1 ~]$` **systemctl list-units --type=service --state=running**`UNIT                      LOAD   ACTIVE SUB     DESCRIPTION``abrt-journal-core.service loaded active running ABRT coredumpctl message creator``abrt-oops.service         loaded active running ABRT kernel log watcher`*[为简洁起见省略]*`[jdoe@f38s1 ~]$` **systemctl list-units --type=service --state=inactive**`UNIT                          LOAD      ACTIVE   SUB  DESCRIPTION    >``abrt-vmcore.service           loaded    inactive dead ABRT kernel panic detection``auth-rpcgss-module.service    loaded    inactive dead Kernel Module supporting RPCSEC_GSS`*[为简洁起见省略]* |
| ⑧ | `dmesg`：显示内核环形缓冲区消息，提供与硬件相关问题的洞察。通过运行 `dmesg` 并将其通过管道传递给 `less` 以便于导航，你可以访问内核消息日志，包括有关硬件组件、错误和系统事件的信息，从而帮助诊断和排查硬件问题。`[jdoe@f38s1 ~]$` **dmesg &#124; less**`[    0.000000] Linux version 6.2.9-300.fc38.x86_64 (mockbuild@38f30b3c0c69453fae61718fc43f33bc) (gcc (GCC) 13.0.1 20230318 (Red Hat 13.0.1-0), GNU ld version 2.39-9.fc38) #1 SMP PREEMPT_DYNAMIC Thu Mar 30 22:32:58 UTC 2023`*[为简洁起见省略]*`[使用 Ctrl+Z 退出]` |
| ⑨ | `top/htop`：Linux 中的 `top` 和 `htop` 命令都用于监控系统进程，但它们在用户界面和功能上有所不同。`top` 提供基本的文本界面，自定义选项有限，每隔几秒（通常约五秒）更新一次显示。另一方面，`htop` 提供交互式、彩色编码的界面，具有实时更新、详细的进程信息和广泛的自定义选项，刷新速度更快，通常每秒一次。`htop` 提供了更用户友好和灵活的体验，使其成为在 Linux 系统上监控和管理进程的首选。`[jdoe@f38s1 ~]$` **sudo dnf install htop***[为简洁起见省略]*`[jdoe@f38s1 ~]$` **top***[为简洁起见省略] #* `使用 Ctrl+Z 退出``[jdoe@f38s1 ~]$` **htop***[为简洁起见省略] #* `使用 Ctrl+Z 退出` |



网络管理、配置和故障排除在 Linux 操作系统、Windows 操作系统以及 Cisco 路由器、Palo Alto 防火墙和 Fortigate 防火墙等厂商专用设备之间各有不同。Linux 和 Windows 操作系统在网络中扮演着不同的角色。Linux 侧重于灵活性和可定制性，通常使用 `ifconfig` 和 `iptables` 等命令行工具进行配置和故障排除。Windows 则提供更友好的图形用户界面（GUI），并配备 `ipconfig` 和“网络和共享中心”等工具。相比之下，Cisco 路由器和交换机等厂商专用设备专为特定的网络任务而设计。它们使用专有操作系统和命令行界面（CLI）进行配置和故障排除。例如，Cisco 设备使用 `show ip interface brief` 等命令来查看网络状态。Palo Alto 和 Fortigate 防火墙拥有各自的 GUI 和 CLI，用于网络和安全配置。管理员利用安全策略和 NAT 规则等功能来管理流量并保护网络安全。虽然 Linux 服务器并非专用的网络设备，但管理员会使用类似的网络概念和故障排除技术。熟悉 Linux 网络命令对网络专业人员也大有裨益。每个平台都有其独特的用途，精通这三者对于现代网络管理来说非常有价值。

## Linux 网络工具 I：简介

本节重点介绍网络故障排除练习，你将深入探索旨在诊断和解决网络相关问题的 Linux 命令和工具的核心领域。这一系列任务旨在让你掌握驾驭复杂网络故障排除所需的知识和技能。`ping` 命令通过发送 ICMP 回显请求来检查网络连通性；`traceroute` 是一种能够揭示数据包到达目的地所经路径的工具，有助于诊断网络问题；`netstat` 提供网络统计信息和活动连接的详细信息；`ss` 是用于套接字统计和网络连接细节的多功能替代工具；`ifconfig` 和 `ip address show` 是显示网络接口配置和信息的基本命令；`dig` 是一个命令行工具，用于查询和检索 DNS（域名系统）服务器的信息；`journalctl` 则用于从 `systemd` 日志中检索日志，方便查看系统日志和排查系统服务问题。完成这些练习后，你将能够从容应对各种网络挑战并优化网络性能。

首先，让我们在 `f38s1` 服务器上快速运行上述每个网络命令，并研究它们的基本输出。在后续的练习中，你将更深入地了解其中一些网络命令。



| # | 任务 |
| --- | --- |
| ① | `ping`：这是一个网络工具，通过发送 ICMP（互联网控制消息协议）回显请求来检查与主机的网络连通性。在此任务中，你使用谷歌的 DNS 服务器 8.8.8.8 作为目标。在稳定的网络上，理想情况下你应该收到来自目标的响应，且丢包率为 0%，成功响应率为 100%。你将在下一节中深入学习 `ping` 命令。[jdoe@f38s1 ~]$ **ping -c 4 8.8.8.8**PING 8.8.8.8 (8.8.8.8) 56(84) bytes of data.64 bytes from 8.8.8.8: icmp_seq=1 ttl=128 time=14.3 ms*[...为简洁起见省略]*--- 8.8.8.8 ping statistics ---4 packets transmitted, 4 received, 0% packet loss, time 3004msrtt min/avg/max/mdev = 13.111/13.636/14.325/0.503 ms |
| ② | `traceroute`（适用于 Linux）：显示数据包到达目的地所经过的路由。用于诊断网络问题。此命令也利用 ICMP 数据包来追踪到目标主机的路由。在 Windows 系统上，等效的命令是 `tracert`。2-1\. 要在你的 Windows 主机 PC 上测试本地网络中的 ICMP 通信，请运行 `tracert 8.8.8.8`。如果本地网络允许 ICMP 通信，你应该会收到正常响应。C:\Users\brend>**tracert 8.8.8.8**Tracing route to dns.google [8.8.8.8]over a maximum of 30 hops:1     1 ms    <1 ms    <1 ms  mymodem.modem [192.168.0.1]2    10 ms    10 ms    10 ms  gateway.nb11.sydney.asp.telstra.net [58.162.26.75]*[...为简洁起见省略]*8    10 ms    11 ms    11 ms  216.239.57.1199    11 ms    11 ms    11 ms  dns.google [8.8.8.8]2.2\. 现在，尝试在你的 Fedora 服务器上运行 `traceroute -I 8.8.8.8` 命令。确保包含 `-I` 选项，以确保你从 `dns.google` 收到最终响应。`[jdoe@f38s1 ~]$` **traceroute -I 8.8.8.8**`traceroute to 8.8.8.8 (8.8.8.8), 30 hops max, 60 byte packets``1  _gateway (192.168.127.2)  1.222 ms *  0.457 ms``2  * * *``3  * * *`*[...为简洁起见省略]*`9  * * *``10  dns.google (8.8.8.8)  17.041 ms  16.880 ms  16.292 ms`你当前在 VMware 设置中使用了 NAT（网络地址转换）。当你从运行在 Windows 主机 PC 上 NAT 后面的虚拟机（VM）执行 `traceroute` 命令时，VM 会向目的地发送具有不同生存时间（TTL）值的 ICMP 回显请求，这些值代表跳数。然而，由于 VMware Workstation 中的 NAT 配置，Windows 11 主机会收到响应的 ICMP 数据包，但未配置为将 traceroute 详细信息中继到 VM 控制台。这种行为并不罕见，不应将其解释为你的网络配置存在问题。 |
| ③ | `netstat`：显示网络统计信息和活动的网络连接。你可以通过各种选项深入了解它提供的丰富信息。这些命令提供了关于网络连接、路由、接口统计信息等方面的宝贵见解。你可以通过在 Linux 系统上执行这些命令并查看输出来探索具体细节。`[jdoe@f38s1 ~]$` **netstat -tuln** `# TCP, UDP, 监听, IP/端口`*[...为简洁起见省略]*`[jdoe@f38s1 ~]$` **netstat -tulp** `# TCP, UDP, 监听, PID/程序`*[...为简洁起见省略]*`[jdoe@f38s1 ~]$` **netstat -tua** `# TCP, UDP, 所有套接字`*[...为简洁起见省略]*`[jdoe@f38s1 ~]$` **netstat -tuna** `# TCP, UDP, IP/端口, 所有套接字`*[...为简洁起见省略]*虽然我不会在此处详细讨论这些命令的输出，但我稍后会更全面地介绍这个主题。为了熟悉这些命令，花点时间执行它们并检查生成的输出。运行 `man netstat` 和 `netstat --help` 来查看并熟悉这个网络工具。 |
| ④ | `ss`（套接字统计信息）：这个 Linux 网络工具取代了较旧的 `netstat` 工具。与其前身一样，`ss` 用于显示网络相关信息，但它还提供了更高级的网络诊断和分析功能，具有更丰富的功能集和性能。与更熟悉的 `netstat` 工具类似，在 Linux 系统上使用 `ss` 命令检查网络套接字的上下文中，你可以使用多个命令选项来检索特定的套接字相关信息。例如，你可以使用 `ss -a` 命令列出所有套接字，无论其当前状态如何。如果你只对查看正在主动等待传入连接的监听套接字感兴趣，`ss -l` 是合适的命令。此外，`ss -t` 允许你仅关注 TCP 套接字，而 `ss -u` 用于显示 UDP 套接字。要获取套接字统计信息的摘要，例如处于不同状态的套接字数量，`ss -s` 提供了一个简洁的概览。另外，`ss -x` 有助于识别 UNIX 域套接字，`ss -4` 过滤 IPv4 套接字，`ss -6` 隔离 IPv6 套接字。最后，`ss -o` 用于显示与 TCP 套接字关联的各种计时器，有助于网络性能分析和故障排除。这些 `ss` 命令是网络管理员和工程师获取网络连接和套接字相关细节见解的宝贵工具。 |
|   | 4-1. 使用单个选项执行 `ss` 命令。`[jdoe@f38s1 ~]$` **ss -a** `# 列出所有套接字``[jdoe@f38s1 ~]$` **ss -l** `# 列出监听套接字``[jdoe@f38s1 ~]$` **ss -t** `# 显示 TCP 套接字``[jdoe@f38s1 ~]$` **ss -u** `# 显示 UDP 套接字``[jdoe@f38s1 ~]$` **ss -s** `# 显示摘要统计信息``[jdoe@f38s1 ~]$` **ss -x** `# 显示 Unix 域套接字``[jdoe@f38s1 ~]$` **ss -4** `# 显示 IPv4 套接字``[jdoe@f38s1 ~]$` **ss -6** `# 显示 IPv6 套接字``[jdoe@f38s1 ~]$` **ss -o** `# 显示 TCP 套接字的计时器`通过使用各种选项组合执行 `ss` 命令，你将深入了解网络套接字细节、连接、路由等。`ss` 命令的灵活性和全面性使其成为网络管理员和工程师的首选，使他们能够有效地管理和解决与网络相关的问题。`ss` 工具继承并构建了最初在 `netstat` 工具中发现的许多选项和功能。4-2\. 以下是一些示例。执行并探索这些带有各种选项的 `ss` 命令。`[jdoe@f38s1 ~]$` **ss -t -i** `# 显示详细的套接字信息``[jdoe@f38s1 ~]$` **ss -t -p** `# 显示 PID 和进程信息``[jdoe@f38s1 ~]$` **ss -tuln** `# 列出所有 TCP、UDP 和监听套接字以及数字地址``[jdoe@f38s1 ~]$` **ss -tua** `# 列出所有 TCP 和 UDP 套接字``[jdoe@f38s1 ~]$` **ss -t -l -n -p '( sport = :22 )'** `# 显示源端口为 22 (SSH) 的套接字详细信息``[jdoe@f38s1 ~]$` **ss -t -a -n &#124; grep ESTAB** `# 列出所有已建立的 TCP 连接，通过学习其他状态来扩展你的知识` |
| ⑤ | `ifconfig/ip addr show`：`ifconfig` 和 `ip addr show` 命令提供 Linux 上的网络接口详细信息。`ifconfig` 显示接口信息，包括标志、MTU、IP、子网掩码和广播地址。`ip addr show` 提供类似的数据，并包含状态、MAC 地址和作用域等额外细节。这两个命令对于在 Linux 系统上配置、监控和排除网络连接故障至关重要，有助于确保正确的连接并诊断网络问题。`[jdoe@f38s1 ~]$` **ifconfig**`ens160: flags=4163<UP,BROADCAST,RUNNING,MULTICAST>  mtu 1500``inet 192.168.127.10  netmask 255.255.255.0  broadcast 192.168.127.255`*[...为简洁起见省略]*`lo: flags=73<UP,LOOPBACK,RUNNING>  mtu 65536``inet 127.0.0.1  netmask 255.0.0.0`*[...为简洁起见省略]*`[jdoe@f38s1 ~]$` **ip address show**`1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue state UNKNOWN group default qlen 1000``link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00``inet 127.0.0.1/8 scope host lo`*[...为简洁起见省略]*`2: ens160: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc fq_codel state UP group default qlen 1000``link/ether 00:0c:29:05:bc:8c brd ff:ff:ff:ff:ff:ff``altname enp3s0``inet 192.168.127.10/24 brd 192.168.127.255 scope global noprefixroute ens160`*[...为简洁起见省略]* |
| ⑥ | `dig`（域名信息查询器）：一个用于查询 DNS 服务器的工具。它检索关于域名的信息，例如 IP 地址、DNS 记录和名称服务器详细信息。它是故障排除和分析域名相关数据的宝贵工具。`[jdoe@f38s1 ~]$ dig # 默认 DNS 查询``[jdoe@f38s1 ~]$ dig` `www.google.com` `# 查询 '``www.google.com``'。``[jdoe@f38s1 ~]$ dig MX` `www.google.com` `# 查询 '``www.google.com``' 的 MX 记录。``[jdoe@f38s1 ~]$ dig -x 8.8.8.8  # 对 '8.8.8.8' 进行反向查找。``[jdoe@f38s1 ~]$ dig @8.8.4.4` `www.google.com` `# 指定 DNS 服务器 (8.8.4.4)，查询 '``www.google.com``'。``[jdoe@f38s1 ~]$ dig +dnssec` `www.google.com`  `# 请求 '``www.google.com``' 的 DNSSEC 数据。``[jdoe@f38s1 ~]$ dig +short` `www.google.com`   `# 仅显示 '``www.google.com``' 的 IP 地址。` |
| ⑦ | `journalctl`：一个 Linux 命令，用于从 `systemd` 日志中检索日志，是查看系统日志和排查系统服务问题的宝贵工具。示例输出显示了与内核相关的日志，展示了 Linux 版本、内核命令行和特定事件等详细信息。它是监控系统健康状况和诊断问题的重要资源，使其成为系统管理员必不可少的工具。`[jdoe@f38s1 ~]$` **journalctl**`Aug 15 23:59:45 localhost kernel: Linux version 6.2.9-300.fc38.x86_64 (mockbuild@38f30b3c0c69453fae61718fc43f>``Aug 15 23:59:45 localhost kernel: Command line: BOOT_IMAGE=(hd0,gpt2)/vmlinuz-6.2.9-300.fc38.x86_64 root=/dev>`*[...为简洁起见省略]* |



## Linux 网络工具之二：Ping（数据包互联网探测器）

如果你正在阅读本书，很可能已经熟悉 `ping` 命令的基本用途。在计算机网络领域，“ping”一词源自潜艇中使用的声纳类比。Ping 是“Packet INternet Groper”（数据包互联网探测器）的缩写。然而，你是否曾深入探究过这些响应的含义，或尝试模拟它们以理解为何会返回特定的 ICMP 消息？在网络故障排查中，`ping` 命令是一种多功能工具，用于评估你的计算机与目标节点之间的网络连通性。在 Linux 服务器上使用此命令时，你会遇到五种不同的响应，每种都有其特定含义。为了更深入地理解并模拟各种 `ping` 响应场景，让我们探索不同的网络故障排查情境。这项动手练习旨在阐明并巩固你的知识。

现在，让我们使用 `f38s1`（192.168.127.10）、`u22s1`（192.168.127.20）以及你的 Windows 主机 PC，快速模拟五种最常见的 ping 响应场景。请确保两台虚拟机均已开机并连接到互联网。



| # | 任务 |
| --- | --- |
| ① | **成功的 ping 响应**：在你的 Fedora `38s1` 服务器上，执行 `ping -c 4` `www.google.com` 命令。输出应包含目标主机的 IP 地址、发送和接收的 ICMP 数据包大小，以及响应时间（以毫秒为单位）。响应时间表示数据包往返目标主机所花费的时间。`使用 ping 0 测试本地回环 ping``[jdoe@f38s1 ~]$` **ping 0** `# 此命令 ping 本地回环，使用 Ctrl+Z 或 Ctrl+C 停止``PING 0 (127.0.0.1) 56(84) bytes of data.``64 bytes from 127.0.0.1: icmp_seq=1 ttl=64 time=0.085 ms`*[...为简洁起见省略]*`使用 '-c' 选项控制数据包数量。``[jdoe@f38s1 ~]$` **ping -c 4** **www.google.com**`PING` `www.google.com` `(172.217.24.36) 56(84) bytes of data.``64 bytes from hkg07s23-in-f4.1e100.net (172.217.24.36): icmp_seq=1 ttl=128 time=13.7 ms`*[...为简洁起见省略]*`使用 '-v' 启用详细选项以获取更多信息。``[jdoe@f38s1 ~]$` **ping -v -c 4 8.8.8.8**`ping: sock4.fd: 3 (socktype: SOCK_DGRAM), sock6.fd: 4 (socktype: SOCK_DGRAM), hints.ai_family: AF_UNSPEC``ai->ai_family: AF_INET, ai->ai_canonname: '8.8.8.8'``PING 8.8.8.8 (8.8.8.8) 56(84) bytes of data.``64 bytes from 8.8.8.8: icmp_seq=1 ttl=128 time=14.4 ms`*[...为简洁起见省略]*`使用 '-q' 选项仅查看 ping 统计信息。``[jdoe@f38s1 ~]$` **ping -q -c 4 8.8.8.8**`PING 8.8.8.8 (8.8.8.8) 56(84) bytes of data.``--- 8.8.8.8 ping statistics ---``4 packets transmitted, 4 received, 0% packet loss, time 3013ms``rtt min/avg/max/mdev = 14.477/16.703/18.138/1.353 ms` |
| ② | **请求超时：** 当你在 Windows 命令提示符中遇到 `Request timed out` 时，表示 `ping` 命令向目标主机发送了 ICMP 回显请求，但在指定的超时时间内未收到任何响应。这可能是由多种原因造成的，包括网络拥塞、防火墙设置或目标主机离线。2-1\. 要重现此场景，请在 `u22s1` 服务器上执行以下 `iptables` 命令，以阻止（丢弃）传入的 `ping`（ICMP）消息。此命令可用于 Fedora 和 Ubuntu 服务器以丢弃 ICMP 数据包，从而使服务器对 `ping` 探测无响应。如果提示，请输入你的 `sudo` 密码。`jdoe@u22s1:~$` **sudo iptables -A INPUT -p icmp --icmp-type echo-request -j DROP**2-2\. 要验证此命令的结果，请在 Windows 主机上打开命令提示符，并执行针对 `u22s1` 服务器的 `ping` 命令。如果数据包被丢弃，你将收到 `Request timed out` 响应。`C:\Users\brend>`**ping 192.168.127.20**`Pinging 192.168.127.20 with 32 bytes of data:``Request timed out.`*[...为简洁起见省略]*`Ping statistics for 192.168.127.20:``Packets: Sent = 4, Received = 0, Lost = 4 (100% loss),`2-3\. 要从另一台 Linux 服务器（本例中为 `f38s1` 服务器）确认相同结果，请执行针对 `u22s1` 服务器的 `ping` 命令，并等待 `ping` 操作完成。与 Windows 不同，Linux 服务器不会显示 `Request timed out` 消息；相反，`u22s1` 会静默丢弃源自 `f38s1` 服务器的 ping 数据包。`[jdoe@f38s1 ~]$` **ping -c 4 192.168.127.20**`PING 192.168.127.20 (192.168.127.20) 56(84) bytes of data.``--- 192.168.127.20 ping statistics ---``4 packets transmitted, 0 received, 100% packet loss, time 3077ms` |
|   | 2-4\. 要从 `u22s1` 服务器测试 `ping` 命令，请向 `f38s1` 服务器发送 `ping` 请求，如下所示。正常的 `ping` 行为将发生且不受影响。`jdoe@u22s1:~$` **ping -c 4 192.168.127.10**`PING 192.168.127.10 (192.168.127.10) 56(84) bytes of data.``64 bytes from 192.168.127.10: icmp_seq=1 ttl=64 time=1.59 ms`*[...为简洁起见省略]*`--- 192.168.127.10 ping statistics ---``4 packets transmitted, 4 received, 0% packet loss, time 3004ms``rtt min/avg/max/mdev = 0.771/1.451/1.784/0.399 ms`2-5\. 要移除 `f38s1` 上的丢包规则并恢复正常的 `ping` 行为，请运行以下反向命令。如果提示输入 `sudo` 密码，请输入。`[jdoe@f38s1 ~]$` **sudo iptables -D INPUT -p icmp --icmp-type echo-request -j DROP**系统和网络工程师通常会在其网络中禁用 ICMP 数据包以保护其操作环境，防火墙也基于相同的理论原理运行。现在你已经对如何在 Linux 和其他网络设备上丢弃探测性 ICMP 数据包有了基本的了解。 |
| ③ | **无法访问目标主机**：当 `ping` 命令因目标主机被认为不可达而无法到达目标主机时，你将收到 `Destination Host Unreachable` 的 ICMP 响应。这种情况可能由网络路由问题、网络设置配置错误或目标主机不存在导致。为了演示此场景，你可以在 `f38s1` 服务器上执行 `ping` 命令，目标地址为一个不存在的服务器 IP，例如 192.168.127.55。`[jdoe@f38s1 ~]$` **ping -c 4 192.168.127.55**`PING 192.168.127.55 (192.168.127.55) 56(84) bytes of data.``From 192.168.127.10 icmp_seq=1 Destination` **H**`ost` **U**`nreachable`*[...为简洁起见省略]*`--- 192.168.127.55 ping statistics ---``4 packets transmitted, 0 received, +4 errors, 100% packet loss, time 3068ms``pipe 4`在你的主机 PC 上，执行 `ping` 命令并观察 Linux 和 Windows 之间的区别。`C:\Users\brend>`**ping 192.168.127.55**`Pinging 192.168.127.55 with 32 bytes of data:``Reply from 192.168.127.1: Destination` **h**`ost` **u**`nreachable.``Request timed out.`*[...为简洁起见省略]*`Ping statistics for 192.168.127.55:``Packets: Sent = 4, Received = 1, Lost = 3 (75% loss),`如果你看到 `Destination Host Unreachable` 消息中 `H` 和 `U` 为大写，则它来自基于 Linux 的服务器。相反，如果输出包含 `Destination host unreachable` 且 `h` 和 `u` 为小写，则是 Windows 的输出。此外，Windows 报告 75% 的数据包丢失，而 Linux 从 `ping` 测试中报告 100% 的数据包丢失。 |
| ④ | **TTL 超时**：`Time to live exceeded` 表示 ICMP 数据包到达了一个路由器（在此示例中为 [`www.google.com`](http://www.google.com) 或 172.217.24.36），但该路由器的生存时间（TTL）值已递减为零。路由器每经过一跳都会递减 TTL 值，如果 TTL 达到零，数据包将被丢弃。此响应可以帮助你识别网络路由问题。在大多数 Linux 发行版中，`ping` 命令的默认 TTL（生存时间）值为 64，而在 Windows 中，`ping` 命令的默认 TTL 值通常为 128。此值表示数据包在被丢弃前可以经过的最大网络跳数。需要注意的是，TTL 不是以秒或毫秒为单位的时间度量。相反，当数据包通过路由器或网络跳数转发时，TTL 值会减一。如果它达到零，数据包将被丢弃，并向源地址发送一条 ICMP `Time to Live Exceeded` 消息。TTL 值为 64 时，一个数据包最多可以经过 64 个网络跳数。然而，数据包到达目的地所需的实际时间取决于网络路由和路由器处理速度。TTL 可以作为一种机制，防止因路由问题导致数据包无限循环。为了模拟此场景并分析输出，请在 `f38s1` 服务器上执行以下 `ping` 命令，以减小的 TTL 值 1（使用 `-t 1` 选项）ping [`www.google.com`](http://www.google.com)。`[jdoe@f38s1 ~]$` **ping -c 4 -t 1** **www.google.com**`PING` `www.google.com` `(172.217.24.36) 56(84) bytes of data.``From _gateway (192.168.127.2) icmp_seq=1 Time to live exceeded`*[...为简洁起见省略]*`---` `www.google.com` `ping statistics ---``4 packets transmitted, 0 received, +4 errors, 100% packet loss, time 3006ms`在此测试中使用 `-t 1` 选项很重要，因为将 TTL 值设置为 2 或更大将允许数据包到达其目的地，并且不会生成 `Time to live exceeded` 消息。 |
| ⑤ | **未知主机**：当你尝试 `ping` 一个不存在或主机名无效的主机时，你将收到一个 `unknown host` 错误。此错误表示你指定的主机名无法解析为 IP 地址。为了模拟 `Unknown Host` 场景，你可以使用 `ping` 命令配合一个不存在或主机名无效的主机名。以下是在你的 Fedora 和 Ubuntu 服务器上执行此操作的方法：服务器名称 `ubuntu22server1` 在 Fedora 服务器（`f38s1`）上不存在：`[jdoe@f38s1 ~]$` **ping -c 4 ubuntu22server1**`ping: ubuntu22server1: Name or service not known`同样地，服务器名称 `edora38server1` 在 Ubuntu 服务器（`u22s1`）上不存在：`jdoe@u22s1:~$` **ping -c 4 fedora38server1**`ping: fedora38server1: Temporary failure in name resolution`提供的主机名无法解析为 IP 地址，因为它们不存在。这模拟了 Ubuntu 和 Fedora 中的 `Unknown Host` 场景。此外，如果你想成功 `ping` 一个有效的主机，应确保主机名已正确定义在 `/etc/hosts` 文件中，或者如果你使用 DNS，则将条目添加到你的 DNS 中。如果你错过了此步骤，请参考前一章关于修改本地主机文件的说明。`[jdoe@f38s1 ~]$` **ping -c 4 u22s1**`PING u22s1 (192.168.127.20) 56(84) bytes of data.``64 bytes from u22s1 (192.168.127.20): icmp_seq=1 ttl=64 time=1.54 ms`*[...为简洁起见省略]*`--- u22s1 ping statistics ---``4 packets transmitted, 4 received, 0% packet loss, time 3005ms``rtt min/avg/max/mdev = 1.543/1.715/1.863/0.115 ms` |



在使用 `ping` 命令时，你已经模拟了这五种常见的响应。此外，除了这些常见响应外，还有两种值得探索的场景：*数据包丢失*，即传输过程中部分数据包丢失，通常由网络拥塞、跳数过多或目标主机/网络问题引起；以及 *ping 洪水*，这是一种用于网络压力测试的激进型 ping 测试，能提供关于数据包传输和往返时间的统计信息。

扩展知识：

**更新内核参数以控制行为**

在大多数 Linux 发行版中，你可以使用 `sysctl` 命令来控制各种内核参数，包括与网络设置相关的参数。以下命令可用于丢弃传入的 ICMP 回显请求（`ping` 请求），然后恢复该配置。

丢弃传入的 ping 请求：

此命令将内核参数 `net.ipv4.icmp_echo_ignore_all` 设置为 1。当此参数设置为 1 时，表示系统将忽略（丢弃）所有传入的 ICMP 回显请求，从而有效阻止传入的 ping 请求。这对于增强安全性或减少网络噪音非常有用。

`$` **sudo sysctl -w net.ipv4.icmp_echo_ignore_all=1**

恢复配置（允许传入的 ping 请求）：

此命令通过将 `net.ipv4.icmp_echo_ignore_all` 参数重新设置为 0 来恢复之前的配置。当设置为 0 时，系统将不再忽略传入的 ICMP 回显请求，允许像往常一样处理和响应传入的 ping 请求。

`$` **sudo sysctl -w net.ipv4.icmp_echo_ignore_all=0**

这些命令提供了一种临时控制 Linux 内核关于 ICMP 回显请求行为的方法。通过更改 `net.ipv4.icmp_echo_ignore_all` 的值，你可以允许或阻止系统上的传入 ping 请求。使用时务必深思熟虑，充分考虑安全性和网络监控需求。

## Linux 网络工具 III：路由追踪 (traceroute)

`traceroute` 工具是一个非常有价值的网络工具，用于追踪数据包从你的计算机到目标主机所经过的路由。它帮助你理解数据包在网络中遵循的路径，揭示沿途的中间路由器或跃点。Traceroute 对于诊断网络路由问题、识别缓慢或有问题的网段，以及理解你的计算机与远程主机之间的网络路径特别有用。相比之下，`ping` 命令虽然相关，但用途不同。

以下任务是在一台运行 Ubuntu 22 LTS 的独立 PC 上执行的。如果你有一台备用的笔记本电脑/PC，请安装你喜欢的 Linux 发行版并运行这些命令。你仍然可以在你的虚拟机上运行这些命令，但由于微软防火墙的原因，结果会有所不同。

| # | 任务 |
| --- | --- |
| ① | **对主机进行基本路由追踪**：追踪到指定主机的路由，显示每个跃点的 IP 地址和响应时间。`brendan@Precision-T1650:~$` **traceroute dns.google**`traceroute to dns.google (8.8.8.8), 64 hops max``1   192.168.0.1  0.764ms  1.030ms  1.144ms`*[...为简洁起见省略]*`7   *  *  *``8   142.251.64.179  12.325ms  10.178ms  10.544ms``9   8.8.8.8  9.933ms  14.212ms  9.745ms` |
| ② | **带最大跃点数的路由追踪**：指定 `traceroute` 应尝试的最大跃点数。`brendan@Precision-T1650:~$` **traceroute -m 30** **google.com**`traceroute to google.com (142.250.76.110), 30 hops max``1   192.168.0.1  1.534ms  0.729ms  0.717ms`*[...为简洁起见省略]*`7   *  *  *``8   142.251.64.178  10.923ms  10.763ms  11.600ms``9   142.250.76.110  10.879ms  11.070ms  9.884ms` |
| ③ | **使用 ICMP 回显请求**：强制使用 ICMP 回显请求（如 `ping`）而不是 UDP 数据包。`brendan@Precision-T1650:~$` **traceroute -I google.com**`traceroute to google.com (142.250.76.110), 64 hops max``1   192.168.0.1  0.826ms  0.716ms  0.687ms`*[...为简洁起见省略]*`7   108.170.247.65  11.161ms  11.026ms  16.436ms``8   142.250.212.137  12.082ms  12.597ms  12.904ms``9   142.250.76.110  14.085ms  11.236ms  11.548ms` |
| ④ | **指定源 IP 地址**：为 `traceroute` 指定一个源 IP 地址。`brendan@Precision-T1650:~$` **traceroute -s 192.168.127.20 dns.google***[...为简洁起见省略]* |

如果你想在 Windows 主机 PC 上测试类似的命令，可以使用 `tracert` 命令及其用法中指定的选项。只需在 Windows 命令提示符中输入 `tracert` 并按回车键，即可查看其用法和选项。

## Linux 信息：使用 netstat 命令验证 TCP/UDP 端口

为了让你为 IP 服务安装做好准备——使你的 Linux 服务器对本实验有用并应用你所学到的知识——你必须首先学习如何在网络上使用各种 Linux IP 服务。由于所有设备都连接到每个网段，识别开放和关闭的端口至关重要。本质上，了解哪些 IP 服务正在运行并对用户可用，有助于服务器网络安全和网络访问控制。让我们探索如何检查 Linux 系统上运行的网络端口和协议。

通过 SSH 登录到 `f38s1` 并执行以下任务，以获得更多动手实践的机会。



| # | 任务 |
| --- | --- |
| ① | 首先，使用 `netstat -i` 命令获取 Linux 服务器上所有网络接口的列表。`[jdoe@f38s1 ~]$` **netstat -i**`Kernel Interface table``Iface   MTU  RX-OK RX-ERR RX-DRP RX-OVR  TX-OK TX-ERR TX-DRP TX-OVR Flg``ens160  1500  12052     0      0 0        9980     0      0     0 BMRU``lo      65536     55    0      0 0          55     0      0     0 LRU` |
| ② | 为了练习 `netstat` 命令，请在 Fedora 服务器上安装 Nginx Web 服务器并启动 Web 服务。启动 Nginx 后，运行 `netstat -tulpn &#124; grep :80` 命令，确认你的 Fedora 服务器正在本地接口上监听 80 端口。在 `f38s1` 服务器上安装、检查安装并启动 nginx Web 服务。当提示时，输入你的 `sudo` 密码。`[jdoe@f38s1 ~]$` **sudo dnf install -y nginx** `# 如果提示，请输入你的 sudo 密码`*[...为简洁起见省略]*`[jdoe@f38s1 ~]$` **whatis nginx**`nginx (3pm)      - Perl interface to the nginx HTTP server API``nginx (8)        - "HTTP and reverse proxy server, mail proxy server"``[jdoe@f38s1 ~]$` **whereis nginx**`nginx: /usr/sbin/nginx /usr/lib64/nginx /etc/nginx /usr/share/nginx /usr/share/man/man3/nginx.3pm.gz /usr/share/man/man8/nginx.8.gz`在 Fedora 上，Nginx 安装后需要手动启动和启用。由于本章只需要 Nginx，你将启动该服务但不会启用它。当在 Linux 服务器上启用某个服务时，它会在启动过程中自动启动。`[jdoe@f38s1 ~]$` **systemctl start nginx**`==== AUTHENTICATING FOR org.freedesktop.systemd1.manage-units ====``Authentication is required to start 'nginx.service'.``Authenticating as: John Doe (jdoe)``Password:` ******************* |
|   | `==== AUTHENTICATION COMPLETE ====``[jdoe@f38s1 ~]$` **systemctl status nginx**`● nginx.service - The nginx HTTP and reverse proxy server``Loaded: loaded (/usr/lib/systemd/system/nginx.service; disabled; preset: disabled)``Drop-In: /usr/lib/systemd/system/service.d``└─10-timeout-abort.conf``Active: active (running) since Mon 2023-09-25 16:48:11 AEST; 3s ago``Process: 2522 ExecStartPre=/usr/bin/rm -f /run/nginx.pid (code=exited, status=0/SUCCESS)`*[...为简洁起见省略]*运行以下 `netstat` 命令检查服务器是否正在监听 80 端口以进行 HTTP 连接。`[jdoe@f38s1 ~]$` **netstat -tulpn &#124; grep :80**`(Not all processes could be identified, non-owned process info``will not be shown, you would have to be root to see it all.)``tcp        0      0 0.0.0.0:80              0.0.0.0:*    LISTEN      -``tcp6       0      0 :::80                   :::*         LISTEN      -` |
| ③ | 要永久允许端口 80 上的 HTTP 连接访问 Web 服务，请将 HTTP 服务添加到 Fedora 防火墙的服务列表中。有些人将此过程称为为服务打孔。然后，验证防火墙服务是否正常运行以允许端口 80 上的 HTTP 连接。要应用更改，必须使用 `firewall-cmd --reload` 命令重新加载防火墙服务。以下是完整步骤：`[jdoe@f38s1 ~]$` **sudo firewall-cmd --permanent --add-service=http** `# 如果提示，请输入你的 sudo 密码``success``[jdoe@f38s1 ~]$` **sudo firewall-cmd --permanent --list-all**`FedoraServer``target: default``icmp-block-inversion: no`*[...为简洁起见省略]*`[jdoe@f38s1 ~]$` **sudo firewall-cmd --reload**`success`你尚未在网络中配置 DNS 服务器，因此需要使用服务器的 IP 地址。虽然你已经知道服务器的 IP 是 192.168.127.10，但为了学习新命令，你可以通过运行以下命令来验证此信息。或者，你也可以使用 `ip addr` 命令浏览相关信息。`[jdoe@f38s1` **~]$ ip addr show ens160 &#124; grep inet &#124; awk ‘{ print $2; }’ &#124; sed ‘s/\/.*$//’**`192.168.127.10``fe80::20c:29ff:fe05:bc8c``[jdoe@f38s1 ~]$` **ip address show ens160**`2: ens160: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc fq_codel state UP group default qlen 1000``link/ether 00:0c:29:05:bc:8c brd ff:ff:ff:ff:ff:ff``altname enp3s0` |
|   | `inet 192.168.127.10/24 brd 192.168.127.255 scope global noprefixroute ens160``valid_lft forever preferred_lft forever``inet6 fe80::20c:29ff:fe05:bc8c/64 scope link noprefixroute``valid_lft forever preferred_lft forever`此时，如果你在 Windows 主机 PC 上打开你最喜欢的 Web 浏览器，你将能够使用 `http://192.168.127.10` 访问 Fedora Nginx 测试页面，如图 8-3 所示。![](img/492721_2_En_8_Fig3_HTML.jpg)Fedora Web 服务器测试页面的截图。它包含面向普通公众和网站管理员的文本，用于测试 Web 服务器是否正常工作。图 8-3 在 Windows 主机的 Web 浏览器中打开 Nginx 测试页面 |
| ④ | 要列出 Linux 服务器上的所有 TCP 或 UDP 端口，可以使用 `netstat -a` 命令；`-a` 选项代表全部（all）。你可以指定 `-t` 选项仅列出 TCP 端口，或指定 `-u` 选项仅列出正在使用的 UDP 端口。对于 TCP：`[jdoe@f38s1 ~]$` **netstat -at**`Active Internet connections (servers and established)``Proto Recv-Q Send-Q Local Address         Foreign Address        State``tcp        0      0 0.0.0.0:http          0.0.0.0:*             LISTEN``tcp        0      0 0.0.0.0:ssh           0.0.0.0:*             LISTEN`*[...为简洁起见省略]*对于 UDP：`[jdoe@f38s1 ~]$` **netstat -au**`Active Internet connections (servers and established)``Proto Recv-Q Send-Q Local Address         Foreign Address        State``udp        0      0 0.0.0.0:mdns          0.0.0.0:*``udp        0      0 0.0.0.0:hostmon       0.0.0.0:*`*[...为简洁起见省略]* |
| ⑤ | 如果你只想列出正在监听的端口，可以使用 `netstat -l`。列表可能很长，因此以下输出仅显示监听端口信息的顶部。在你的 Fedora VM 上运行此命令并研究返回的结果。`[jdoe@f38s1 ~]$` **netstat -l**`Active Internet connections (only servers)``Proto Recv-Q Send-Q Local Address         Foreign Address        State``tcp        0      0 0.0.0.0:http          0.0.0.0:*             LISTEN``tcp        0      0 0.0.0.0:ssh           0.0.0.0:*             LISTEN``tcp        0      0 _localdnsstub:domain  0.0.0.0:*             LISTEN``tcp        0      0 0.0.0.0:hostmon       0.0.0.0:*             LISTEN`*[...为简洁起见省略]* |
| ⑥ | 与 `netstat -a` 命令类似，`netstat -l` 也可以与 `-t` 或 `-u` 选项结合使用，分别过滤 TCP 或 UDP 信息。`netstat -lt` 将仅列出 TCP 监听端口，而 `netstat -lu` 将仅列出 UDP 监听端口。`[jdoe@f38s1 ~]$` **netstat -lt**`Active Internet connections (only servers)``Proto Recv-Q Send-Q Local Address         Foreign Address        State``tcp        0      0 0.0.0.0:http          0.0.0.0:*             LISTEN``tcp        0      0 0.0.0.0:ssh           0.0.0.0:*             LISTEN`*[...为简洁起见省略]*`[jdoe@f38s1 ~]$` **netstat -lu**`Active Internet connections (only servers)``Proto Recv-Q Send-Q Local Address         Foreign Address        State``udp        0      0 0.0.0.0:mdns          0.0.0.0:*``udp        0      0 0.0.0.0:hostmon       0.0.0.0:*`*[...为简洁起见省略]* |
| ⑦ | 如果你想检查哪个进程使用了特定端口，可以通过输入 `netstat -an` 并结合管道符（`&#124;`）和 `grep`，后跟 `:端口号` 来实现。端口号用单引号括起来，表示数据类型是字符串。例如，如果你想检查谁在使用 SSH（端口 22），可以发出 `netstat -an &#124; grep ':22'` 命令。`[jdoe@f38s1 ~]$` **netstat -an &#124; grep ':22'**`tcp      0    0 0.0.0.0:22            0.0.0.0:*             LISTEN``tcp      0    64 192.168.127.10:22    192.168.127.1:60179   STABLISHED``tcp6     0    0 :::22                 :::*                  LISTEN``[jdoe@f38s1 ~]$` **netstat -an &#124; grep ':80'**`tcp      0    0 0.0.0.0:80            0.0.0.0:*             LISTEN``tcp6     0    0 :::80                 :::*                  LISTEN` |
| ⑧ | 要检查服务器上正在运行哪些 IP 网络服务，可以使用 `netstat -ap` 命令。以下是 `netstat -ap &#124; grep ssh` 命令的示例：`[jdoe@f38s1 ~]$` **netstat -ap &#124; grep ssh**`(Not all processes could be identified, non-owned process info will not be shown, you would have to be root to see it all.)``tcp        0      0 0.0.0.0:ssh           0.0.0.0:*       LISTEN     -``tcp        0    176 f38s1.pynetauto.com:ssh 192.168.127.1:fido    ESTABLISHED -``tcp6       0      0 [::]:ssh              [::]:*          LISTEN     -` |
| ⑨ | 要在输出中显示进程 ID（PID）和程序名称，可以使用 `netstat -pt` 命令。此命令将提供有关协议、IP 服务以及正在使用的 IP 地址的信息。以下是活动 SSH 连接的 `netstat -pt` 输出示例：`[jdoe@f38s1 ~]$` **netstat -pt**`(Not all processes could be identified, non-owned process info``will not be shown, you would have to be root to see it all.)``Active Internet connections (w/o servers)``Proto Recv-Q Send-Q Local Address           Foreign Address         State       PID/Program name``tcp        0    832 f38s1.pynetauto.com:ssh 192.168.127.1:fido      ESTABLISHED -` |
| ⑩ | 最后一组命令涉及使用 `netstat` 选项的统计命令。由于输出可能相当冗长，最好通过 SSH 连接直接在 Fedora VM 上运行这些命令。在手册页上查找关键字 `statistics` 以识别这些命令。请根据自己的节奏，在 Fedora Linux 服务器上自由运行并研究以下命令：`[jdoe@f38s1 ~]$` **netstat -s** `# 提供各种网络统计信息的全面摘要，包括 TCP、UDP、ICMP 和 IP 统计信息。``Ip:``Forwarding: 2``13704 total packets received``1 with invalid addresses`*[...为简洁起见省略]*`[jdoe@f38s1 ~]$` **netstat -st** `# 显示与 TCP 相关的统计信息。对于监控 TCP 连接、错误和其他 TCP 特定指标非常有用。`*[...为简洁起见省略]*`Tcp:``39 active connection openings``5 passive connection openings`*[...为简洁起见省略]*`[jdoe@f38s1 ~]$` **netstat -su** `# 专注于 UDP 相关的统计信息。它显示有关 UDP 数据报、错误和其他 UDP 特定细节的信息。`*[...为简洁起见省略]*`Udp:``683 packets received``0 packets to unknown port received``0 packet receive errors`*[...为简洁起见省略]* |



你已经学会了如何使用 `netstat` 命令，从而能够高效地访问和定位 TCP 与 UDP 相关信息，使其成为诊断网络问题和监控网络活动的宝贵工具。下一节将把重点转向实际应用，并探讨如何将你的 Fedora 服务器转变为一个多功能的文件共享和时间服务器。

## 安装 TFTP、FTP、SFTP 和 NTP 服务器

对某些人来说，本节可能是本章中最引人入胜的部分，而另一些人可能不会在自行安装和构建组件的过程中找到太多乐趣。尽管如此，**从头到尾完成本节的学习至关重要，这样才能全面掌握在 Linux 上安装各种 IP 服务的方法**。这些知识不仅将作为基础，而且对于在第二部分实验环境中有效利用这些服务也至关重要。

提示

**不是 CCNA 学员？没问题！**

以下是为那些可能不熟悉 CCNA 术语的人提供的简要词汇说明：

*   FTP：文件传输协议

*   SFTP：安全文件传输协议

*   TFTP：简单文件传输协议

*   NTP：网络时间协议

在商业世界中，PC 终端用户和 IT 工程师都会在公司网络内，以及越来越多地在私有云和公有云网络上，定期使用各种网络服务。在众多可用的 IP 服务中，FTP、SFTP、TFTP 和 NTP 是当今网络和系统工程师支持的最流行的一些服务。这些服务中的每一个都可以安装在多个分布式服务器上，甚至安装在专用的网络平台上，具体取决于所支持的安装和配置选项。或者，你也可以在公有云中配置这些服务，但必须考虑成本因素。在实验环境中，通常无需将网络服务分布到多个虚拟服务器上来容纳各种服务。虽然为了测试目的，将所有服务安装在一台 Linux 服务器上是可行的，但在真实的生产环境中，这些服务通常会分布到多台服务器和多个地点，以实现系统和地点的冗余。为了方便本次实验，你将在单台 Fedora 服务器 `f38s1` 上安装多个 IP 服务。

扩展你的知识：

**公有云上的 FTP、SFTP、TFTP 和 NTP 服务？**

以下是主要公有云服务提供商提供的 FTP、SFTP、TFTP 和 NTP 服务的摘要。虽然有些人认为公有云服务具有成本效益，但务必谨慎行事，因为不当使用可能导致巨额费用。迁移到公有云既有优势也有劣势。公有云成本是按项目计费的，使用量增加会导致费用更高，这使得持续成本并不像你想象的那么经济实惠。虽然有些人宣传公有云资源丰富且免费，但必须认识到这是一种营销策略。从企业网络和安全的角度来看，明智的做法是只将符合你安全标准和预算限制的服务迁移到公有云。就像生活中的大多数事物一样，云服务并非免费，你所得到的通常与你所支付的成正比。

**FTP（文件传输协议）：**

AWS：AWS Transfer Family（SFTP、FTPS、FTP）

Azure：Azure Blob 存储（通过 Azure Blob FUSE 进行 FTP 访问）

GCP：Google Cloud 存储（通过第三方客户端进行 FTP/SFTP 访问）

**SFTP（安全文件传输协议）：**

AWS：AWS Transfer Family（SFTP）

Azure：Azure Logic Apps（带有 SFTP 连接器）

GCP：Google Cloud 存储（通过 SSH 密钥保护，使用 SFTP 客户端访问）

**TFTP（简单文件传输协议）：**

主要云提供商均不直接提供 TFTP 服务，因为它在云环境中不太常见且不安全，并且主要用于网络启动。

**NTP（网络时间协议）：**

AWS：Amazon 时间同步服务

Azure：Azure 时间序列见解

GCP：内置 NTP 服务，用于精确时间同步。

在生产环境中，FTP、SFTP 和 TFTP 是文件服务，通常需要大量的存储空间。由于其存储需求，这些服务通常安装在企业级 Linux 或 Windows 服务器上，而不是安装在路由器、交换机或防火墙等网络设备上。另一方面，NTP 是一种时间服务，通常可以直接在 Cisco 路由器上运行。NTP 确保服务器和网络设备都保持精确的时间同步。在实验设置中，为了方便起见，你可以将这四种 IP 服务整合到一台服务器上。如果你主要来自网络背景，那么在 Linux 服务器上构建和支持企业 IP 服务的经验可能有限。扩展你的技能集，使其同时包含网络和系统管理，将非常有益。让我们继续在 Fedora 服务器上安装 FTP、SFTP、TFTP 和 NTP 服务器以用于实验目的。请记住，你已将 Ubuntu 服务器保留用于后续实验，届时它将用作 Python、Docker 和 IPAM（IP 地址管理）服务器。

### FTP 服务器安装

文件传输协议（FTP）是一种强大的网络服务，专为服务器和客户端之间的安全文件交换而设计。与较慢的 TFTP 不同，FTP 允许同时上传和下载文件，使其非常高效。FTP 通常使用 TCP 端口 21 作为其默认通信端口，但值得注意的是，它不如其加密版本 SFTP 安全。Linux 提供了几种开源 FTP 服务器选项，包括 PureFTPd、ProFTPD 和 `vsftpd`。在本例中，你将安装并使用非常安全的 FTP 守护进程（`vsftpd`），因为它以安全性、稳定性和速度著称。让我们首先验证 FTP 服务当前是否在你的 Fedora 服务器上运行，然后进行安装过程。



| # | 任务 |
| --- | --- |
| ① | 你可能尚未在 `f38s1` 上安装 `vsftpd`，但作为验证，请运行 `vsftpd –version` 命令检查你的 Fedora 服务器上是否已安装 `vsftpd`。`[jdoe@f38s1 ~]$` **vsftpd -version**`-bash: vsftpd: command not found` |
| ② | 正如预期，该应用程序未存在于服务器上，因此你必须使用 `sudo dnf install vsftpd` 命令进行安装。`[jdoe@f38s1 ~]$` **sudo dnf install vsftpd** `# 如果提示，请输入你的 sudo 密码``Last metadata expiration check: 1:25:28 ago on Mon 25 Sep 2023 21:33:00.`*[...为简洁起见省略]*`[jdoe@f38s1 ~]$` **vsftpd -version**`vsftpd: version 3.0.5` |
| ③ | 与 Nginx 的情况类似，`vsftpd` 服务不会自动启动。为确保服务在系统启动时启动，请执行 `systemctl enable vsftpd`，使用 `systemctl start vsftpd` 命令启动服务，然后使用 `systemctl status vsftpd` 验证服务状态。`[jdoe@f38s1 ~]$` **sudo systemctl enable vsftpd** `# 如果提示，请输入你的 sudo 密码``Created symlink /etc/systemd/system/multi-user.target.wants/vsftpd.service → /usr/lib/systemd/system/vsftpd.service.``[jdoe@f38s1 ~]$` **sudo systemctl start vsftpd** `# 你已在上一步提供了 sudo 密码。``[jdoe@f38s1 ~]$` **sudo systemctl status vsftpd**`● vsftpd.service - Vsftpd ftp daemon``Loaded: loaded (/usr/lib/systemd/system/vsftpd.service; enabled; preset: disabled)` |
|   | `Drop-In: /usr/lib/systemd/system/service.d``└─10-timeout-abort.conf``Active: active (running) since Mon 2023-09-25 23:03:07 AEST; 3s ago``Process: 2998 ExecStart=/usr/sbin/vsftpd /etc/vsftpd/vsftpd.conf (code=exited, status=0/SUCCESS)`*[...为简洁起见省略]*`Use 'Ctrl+C' to exit from the vsftpd status file.` |
| ④ | 要为你的实验使用 FTP，需要更新 `vsftpd.conf` 文件中的几行配置。在 vi 或 nano 文本编辑器中打开 `vsftpd.conf` 文件，检查现有配置，并修改配置。`[jdoe@f38s1 ~]$` **sudo nano /etc/vsftpd/vsftpd.conf**`以下配置应已默认就绪，但如果不同，请按如下方式设置：``anonymous_enable=`**NO** `# 检查该值``local_enable=`**YES** `# 检查该值``write_enable=`**YES** `# 检查该值`要使用 `user_list` 控制对 FTP 服务器的访问，请在最后一行之后添加以下行：`userlist_enable=YES # 第 127 行，最后一行`**userlist_file=/etc/vsftpd/user_list** `# 添加此行`**userlist_deny=NO** `# 添加`要授予你的用户对其主目录的可写访问权限，请使用此项：**allow_writeable_chroot=YES** `# 添加`此外，`vsftpd` 可以使用任何端口范围进行被动 FTP 连接。最佳实践是指定端口范围，以便完全控制所使用的端口号。将以下配置追加到 `vsftpd.conf` 文件末尾并保存文件：**pasv_enable=YES** `# 添加`**pasv_min_port=40000** `# 添加`**pasv_max_port=41000** `# 添加` |
|   | 要更改文件上传和下载的位置，请更新 `local_root` 配置。在此示例中，`$USER` 将获取你的用户 ID，并从 `/home/jdoe/ftp` 目录打开 FTP 会话。**user_sub_token=$USER** `# 添加`**local_root=/home/$USER/ftp** `# 添加`将所有行追加到 `/etc/vsftpd/vsftpd.conf` 文件末尾后，它应类似于图 8-4 中的第 127 至 135 行。![](img/492721_2_En_8_Fig4_HTML.jpg)一组代码的截图。包含用户列表文件、用户列表拒绝、允许可写、p a s v 启用、p a s v 最小端口、p a s v 最大端口、用户子令牌和本地根目录的配置被高亮显示在一个矩形内。图 8-4 在 f38s1 上配置 FTP 服务器 |
| ⑤ | 在进入任务 5 之前，还有一步——保存文件并注意最后一行：`local_root = /home/$USER/ftp`。确保你创建了一个名为 `ftp` 的本地文件夹用于 FTP 访问。你将使用一个标准用户登录 FTP 服务器。在我的示例中，目录名为 `/home/jdoe/ftp`。`[jdoe@f38s1 ~]$` **pwd**`/home/jdoe``[jdoe@f38s1 ~]$` **mkdir ftp** |
| ⑥ | 使用 vi 或 nano 编辑器修改 FTP 服务器配置文件，授予所有用户访问权限。接下来，将你的用户 ID 追加到位于 `/etc/vsftpd/` 的 `user_list` 文件中。添加用户名后，记得保存文件。`[jdoe@f38s1 ~]$` **sudo nano /etc/vsftpd/user_list**`# vsftpd userlist`*[...为简洁起见省略]*`games``nobody`**jdoe** `# 追加你的用户名` |
| ⑦ | 接下来，使用 `firewall-cmd` 命令配置防火墙以允许 FTP 和被动端口。要授予对 FTP 端口 20 和 21 的访问权限并启用 40000 到 41000 的被动 TCP 端口范围，请执行以下命令：`[jdoe@f38s1 ~]$` **sudo firewall-cmd --add-service=ftp --permanent**`# 或者``[jdoe@f38s1 ~]$` **sudo firewall-cmd --permanent --add-port=20-21/tcp** `# 如果提示，请输入你的 sudo 密码``success``[jdoe@f38s1 ~]$` **sudo firewall-cmd --permanent --add-port=40000-41000/tcp**`success``[jdoe@f38s1 ~]$` **sudo setsebool -P ftpd_full_access on**`[jdoe@f38s1 ~]$` **sudo firewall-cmd --reload**`success`请注意，FTP 使用 TCP 端口 20 和 21。端口 21 处理控制和协商，而端口 20 管理实际的数据传输。这些端口确保 FTP 客户端和服务器之间的可靠通信。 |
| ⑧ | 确保你发出 `systemctl enable vsftpd` 命令以启用 `vsftpd` 在系统启动时自动启动。以下是用于维护服务的一些基本 FTP 故障排除命令：`[jdoe@f38s1 ~]$` **sudo systemctl enable vsftpd.service**`[jdoe@f38s1 ~]$` **sudo systemctl start vsftpd.service**`[jdoe@f38s1 ~]$` **sudo systemctl restart vsftpd.service**`[jdoe@f38s1 ~]$` **sudo systemctl stop vsftpd.service**`[jdoe@f38s1 ~]$` **sudo systemctl status vsftpd.service**除了这些命令，你还可以使用 `netstat` 检查 FTP 服务的状态。这些 `netstat` 命令有助于验证 FTP 服务的平稳运行。`[jdoe@f38s1 ~]$` **sudo netstat -ap &#124; grep ftp**`[jdoe@f38s1 ~]$` **sudo netstat -tupan &#124; grep 21**`[jdoe@f38s1 ~]$` **sudo netstat -na &#124; grep tcp6**`[jdoe@f38s1 ~]$` **sudo netstat -tuln &#124; grep 21**`tcp6       0      0 :::21                   :::*             LISTEN`不要对 `tcp6` 感到惊慌，这表明 FTP 服务器正在监听 IPv6 地址上的端口 21 的传入连接。这完全正常，表明你的系统能够处理 FTP 的 IPv4 和 IPv6 连接。 |
| ⑨ | 登录到你的 Ubuntu 服务器 `u22s1`（IP 地址为 192.168.127.20），并使用三种方法从另一台 Linux 服务器测试 FTP 服务器的功能：`nc` (Netcat)、`telnet` 和 `ftp`。如果你的 FTP 服务器工作正常，你应该会看到类似此处所示的结果：`jdoe@u22s1:~$` **nc -vz 192.168.127.10 21**`Connection to 192.168.127.10 21 port [tcp/ftp] succeeded!``jdoe@u22s1:~$` **telnet 192.168.127.10 21**`Trying 192.168.127.10...``Connected to 192.168.127.10.``Escape character is '^]'.``220 (vsFTPd 3.0.5)`**quit** `# 或按 'Ctrl+]'``221 Goodbye.``Connection closed by foreign host.``jdoe@u22s1:~$` **ftp 192.168.127.10**`Connected to 192.168.127.10.``220 (vsFTPd 3.0.5)``Name (192.168.127.10:jdoe): jdoe``331 Please specify the password.``Password:` ********************`230 Login successful.``Remote system type is UNIX.``Using binary mode to transfer files.``ftp>` **quit** `# 或按 'Ctrl + Z'``221 Goodbye.`如果你想了解更多关于在 Cisco 设备上安装和测试 FTP 服务器的信息，请访问我的博客：[`https://italchemy.wordpress.com/2021/12/06/installing-ftp-server-on-centos-red-hat-fedora-ec2-linux-the-complete-guide/`](https://italchemy.wordpress.com/2021/12/06/installing-ftp-server-on-centos-red-hat-fedora-ec2-linux-the-complete-guide/) |
| ⑩ | （可选）你可以在 Windows 主机 PC 上下载 WinSCP 或 FileZilla FTP 客户端，并通过端口 21 建立到你的 FTP 服务器的连接。此示例在图 8-5 和 8-6 中说明了 WinSCP 的使用。![](img/492721_2_En_8_Fig5_HTML.jpg)登录页面对话框的截图。它列出了“新建站点”下的选项，包括一个包含文件协议、加密、主机名、端口名、用户名和密码的会话，并点击了“登录”按钮。图 8-5WinSCP，连接到 Fedora FTP 服务器你可以通过访问以下网址免费下载 WinSCP 或 FileZilla 客户端：WinSCP：[`https://winscp.net/eng/download.php`](https://winscp.net/eng/download.php)FileZilla：[`https://filezilla-project.org/download.php?platform=win64`](https://filezilla-project.org/download.php%253Fplatform%253Dwin64) |
|   | 从你的 Windows 主机 PC 拖拽一个测试文件并将其放入你的新 FTP 服务器，如图 8-6 所示。![](img/492721_2_En_8_Fig6_HTML.jpg)Win S C P 窗口的截图。它列出了“下载”下的选项，包括几个文件和文件夹，并高亮显示了一个测试文件。图 8-6WinSCP，已连接到 Fedora FTP 服务器 |



恭喜您，已成功设置并测试了 FTP 服务器登录。现在，您可以在实验室中利用此服务器实现无缝的文件共享应用，无论是用于在网络设备间上传 IOS 或配置文件，还是用于保护重要的路由器和交换机配置。

提示

**正在查找文件？**

使用 `find` 命令来确定包含文件或目录名称的目录或文件位置。在以下示例中，您将查找 `pub` 目录，该目录通常位于 `./var/ftp/` 目录下的 ftp 默认目录中。

`[jdoe@f38s1 /]$` **cd /**

`[jdoe@f38s1 /]$` **pwd**

`/`

`[jdoe@f38s1 /]$` **sudo find . -name "pub"** `# 如果提示，请输入您的 sudo 密码`

`./var/ftp/pub`

### 安装 SFTP 服务器

安全文件传输协议（SFTP）是一种通过网络共享文件的安全方法。SFTP 与 FTP 之间的关键区别在于，通过网络传输的数据是加密的还是未加密的。SFTP 默认使用 TCP/UDP 端口 22 作为其默认端口，在涉及 SFTP 协议的大多数文件传输场景中，均使用 TCP 端口 22。虽然 UDP 端口 22 最初是在 TCP/IP 开发过程中应开发者的要求引入的，但并未完全实现。因此，可以准确地说，SFTP 主要使用 TCP 端口 22。

`vsftpd` 服务器最初被配置为 FTP 服务器，但它也支持 SFTP。由于您已安装了 `vsftpd` 3.0.5 版本，您可以将其配置为与 FTP 服务器并存的 SFTP 服务器。请按照以下步骤配置您的新 SFTP 服务器。



| # | 任务 |
| --- | --- |
| ① | 首先，使用 SSH 客户端 PuTTY 以 root 用户身份登录 Fedora VM。你无需为 SFTP 安装任何新软件，但需要先创建一个专用的 SFTP 用户账户。使用 `adduser` 和 `passwd` 命令创建一个专门用于 SFTP 文件传输的新用户账户；本例中创建的用户名为 `sftpuser`。`[jdoe@f38s1 ~]$` **sudo adduser sftpuser** `# 如果提示，请输入你的 sudo 密码``[jdoe@f38s1 ~]$` **sudo passwd sftpuser**`正在更改用户 sftpuser 的密码。``新密码：` ********************`重新输入新密码：` ********************`passwd：所有身份验证令牌已成功更新。`快速提示：如果你想删除然后重新创建用户，可以使用 `userdel` 命令。要删除用户的主目录和邮件池，请包含 `-r` 选项。`[jdoe@f38s1 ~]$` **sudo userdel -r sftpuser** |
| ② | 在 `/var/` 目录下创建一个名为 `sftp` 的目录，并在此 `sftp` 目录中创建另一个名为 `sftpdata` 的子目录，用于存储和共享文件。此处提供的目录名 `sftpdata` 仅作为示例。通常，文件共享目录会建立在 `/var` 目录下，本例中遵循相同的约定。以下是创建这些目录的命令：`[jdoe@f38s1 ~]$` **sudo mkdir -p /var/sftp/sftpdata** `# '-p' 选项会创建必要的父目录` |
| ③ | 更改 `sftp` 目录的所有权，授予 `sftpuser` 修改 `/var/sftp` 中内容的能力。将 `/var/sftp/` 目录的所有权分配给 root 用户。将权限更改为 `755`，允许 `sftpuser` 修改目录和文件。此外，将 `sftpuser` 指定为 `/var/sftp/sftpdata` 目录的所有者。`[jdoe@f38s1 ~]$` **sudo chown root:root /var/sftp** `# 如果提示，请输入你的 sudo 密码``[jdoe@f38s1 ~]$` **sudo chmod 755 /var/sftp**`[jdoe@f38s1 ~]$` **sudo chown sftpuser:sftpuser /var/sftp/sftpdata** |
| ④ | 要限制 SSH 访问仅限于 `/var/sftp/sftpdata` 目录，你需要修改位于 `/etc/ssh/` 目录下的 `sshd_config` 文件。打开 `sshd_config` 文件并添加或修改以下配置设置。复制提供的内容并将其附加到配置文件的末尾，然后保存更改。`[jdoe@f38s1 ~]$` **sudo nano /etc/ssh/sshd_config**# 将第 133 到 140 行附加到文件末尾，如图 8-7 所示。![](img/492721_2_En_8_Fig7_HTML.jpg)程序代码截图。它突出显示了匹配用户、强制命令、密码认证、chroot 目录、允许隧道、允许代理转发和允许 TCP 转发的配置。图 8-7 修改 /etc/ssh/sshd_config 文件以限制 SSH 访问 |
| ⑤ | 重启 `sshd` 服务以应用之前所做的更改。[jdoe@f38s1 ~]$ **sudo systemctl restart sshd** |
| ⑥ | 如果你尝试使用 `sftpuser` 账户通过 SSH 登录 Fedora 服务器，连接将被拒绝并终止。尽管 SSH 和 SFTP 使用相同的连接端口，但 `sftpuser` 账户仅专用于 SFTP 连接，不能用于 SSH 连接。你可以从同一台服务器或另一台 Linux 服务器上进行此测试。请随意尝试。`[jdoe@f38s1 ~]$` **ssh sftpuser@192.168.127.10**`主机 '192.168.127.10 (192.168.127.10)' 的真实性无法建立。``ED25519 密钥指纹是 SHA256:gSB2Nu/vnEdfkwh0aV9P+WVXwSB49TLTO1+pWgzEz2k。``此密钥不被任何其他名称所知。``你确定要继续连接吗 (yes/no/[fingerprint])？` **yes**`警告：已将 '192.168.127.10' (ED25519) 永久添加到已知主机列表。``sftpuser@192.168.127.10 的密码：` ********************`此服务仅允许 sftp 连接。``与 192.168.127.10 的连接已关闭。` |
| ⑦ | 这次，尝试从 `u22s1` 服务器使用 `sftp` 命令连接到 SFTP 服务器。输入密码登录，然后使用 Ctrl+Z 断开与 SFTP 服务器的连接。`jdoe@u22s1:~$` **sftp sftpuser@192.168.127.10**`主机 '192.168.127.10 (192.168.127.10)' 的真实性无法建立。``ED25519 密钥指纹是 SHA256:gSB2Nu/vnEdfkwh0aV9P+WVXwSB49TLTO1+pWgzEz2k。``此密钥不被任何其他名称所知。``你确定要继续连接吗 (yes/no/[fingerprint])？` **yes**`警告：已将 '192.168.127.10' (ED25519) 永久添加到已知主机列表。``sftpuser@192.168.127.10 的密码：` ********************`已连接到 192.168.127.10。``sftp># 按 Ctrl+Z 断开与 sftp 服务器的连接。` |
| ⑧ | 现在，返回 `f38s1` 服务器，使用以下 `netstat` 命令确认端口 22 和 `sshd` 正常运行。请注意，你的输出可能与这里显示的不同。`[root@centos8s1 ~]#` **sudo netstat -na &#124; grep tcp6***[...为简洁起见省略]*`[root@centos8s1 ~]#` **sudo netstat -ap &#124; grep sshd***[...为简洁起见省略]*`[root@centos8s1 ~]#` **sudo netstat -tupan &#124; grep 22**`tcp    0  0 0.0.0.0:22      0.0.0.0:*   LISTEN      1728/sshd: /usr/sbi``tcp    0  0 192.168.127.10:22    192.168.127.10:33410    ESTABLISHED 1762/sshd: sftpuser``tcp    0  0 192.168.127.10:22     192.168.127.1:51651    ESTABLISHED 1147/sshd: jdoe pr``tcp    0  0 192.168.127.10:33410  192.168.127.10:22      ESTABLISHED 1761/ssh``tcp    0  0 192.168.127.10:22     192.168.127.20:50532   ESTABLISHED 1782/sshd: sftpuser``tcp6   0  0 :::22              :::*     LISTEN      1728/sshd: /usr/sbi` |
| ⑨ | 最后，确认你的 SFTP 服务器运行正常。你可以使用 Windows 应用程序，如 FileZilla（或 WinSCP）。输入用户 ID `sftpuser` 和你的密码，然后连接到端口 22。要建立与 SFTP 服务器的连接，请参考图 [8-8 并使用快速连接按钮。连接后，通过拖放测试文件进行测试，如图 8-9 所示，以评估端到端功能。![](img/492721_2_En_8_Fig8_HTML.jpg)FileZilla 页面截图。它包括主机地址、用户名、密码、端口和一个高亮显示的快速连接选项卡。图 8-8 FileZilla 客户端，SFTP 连接示例![](img/492721_2_En_8_Fig9_HTML.jpg)FileZilla 页面截图。它包括主机地址、用户名、密码、端口和一个高亮显示的快速连接按钮。它显示了包含多个文件名、文件大小、文件类型和最后修改文件的排队文件。图 8-9FileZilla SFTP 文件传输示例 |



现在，你的 Fedora 服务器正在托管 SFTP 服务，以便在实验室网络内实现安全的文件共享。只要条件允许，在两台设备之间进行安全文件传输时，SFTP 应优先于 FTP 或 TFTP。然而，一些较旧的设备可能仅支持 FTP 或 TFTP，因此强烈建议你熟悉每种文件共享方法的配置。虽然可以使用基于 Windows 的 FTP、SFTP 或 TFTP 服务器，但要迈向网络自动化，你需要在新的 Linux 服务器上安装、配置并搭建这些服务器。接下来，你将学习如何安装和配置 TFTP 服务器。

提示

**打印 Linux 服务器上配置的所有用户名**

此命令会显示来自 `/etc/passwd` 文件的用户名列表，包括系统账户和用户账户：

`[jdoe@f38s1 ~]$` **awk -F ':' '{print $ 1}' /etc/passwd**

*[…为简洁起见省略]*

`jdoe`

`avahi`

`rtkit`

`pipewire`

`colord`

`geoclue`

`nginx`

`sftpuser`

`awk` 是一款功能多样的 Linux 文本处理工具，用于提取、操作和报告数据，并支持自定义操作。其名称源自其作者姓名的首字母：阿尔弗雷德·**A**ho、彼得·**W**einberger 和布莱恩·**K**ernighan。

### 安装 TFTP 服务器

简单文件传输协议（TFTP）默认使用 UDP 端口 69 作为通信通道。由于其轻量级的特性，TFTP 在文件传输中常被用于替代 FTP 或 SFTP。它通常用于在内部网络中共享 Cisco IOS 或 NX-OS 镜像及配置文件。然而，TFTP 使用明文通信，缺乏 FTP 或 SFTP 的可靠性和安全性。

在实际生产环境中，FTP、SFTP 和 TFTP 服务通常运行在不同的服务器上。在你的实验室环境中，为了方便和演示，你将所有三项服务整合到一台服务器上。在 Fedora 上安装 TFTP 的过程与安装 `vsftpd` 类似。现在，让我们继续为实验室使用搭建 TFTP 服务器。**亲手搭建实验室环境的每一个组件都是一次宝贵的学习经历，且价值无可估量。**


| # | 任务 |
| --- | --- |
| ① | 首先，使用 `jdoe` 账户登录 `f38s1`，并通过 PuTTY 使用 SSH 连接到服务器。成功登录后，执行 `sudo systemctl status firewalld` 命令验证防火墙状态。`[jdoe@f38s1 ~]$` **sudo systemctl status firewalld** `# 如果提示，请输入你的 sudo 密码``● firewalld.service - firewalld - 动态防火墙守护进程``Loaded: loaded (/usr/lib/systemd/system/firewalld.service; enabled; preset: enabled)``Drop-In: /usr/lib/systemd/system/service.d``└─10-timeout-abort.conf``Active: active (running) since Thu 2023-09-28 19:25:39 AEST; 12h ago``Docs: man:firewalld(1)``Main PID: 735 (firewalld)`*[...为简洁起见省略]* |
| ② | 检查当前区域配置，然后使用以下命令修改服务器的防火墙设置，以允许 TFTP 流量与你的服务器通信：`[jdoe@f38s1 ~]$` **sudo firewall-cmd --zone=public --list-all** `# 检查区域配置``public``target: default`*[...为简洁起见省略]*`sources:``services: dhcpv6-client mdns ssh``ports:`*[...为简洁起见省略]*`[jdoe@f38s1 ~]$` **sudo firewall-cmd --permanent --zone=public --add-service=tftp**`success``[jdoe@f38s1 ~]$` **sudo firewall-cmd --reload** `# 运行防火墙重载命令``success``[jdoe@f38s1 ~]$` **sudo firewall-cmd --zone=public --list-all**`public``target: default`*[...为简洁起见省略]*`sources:``services: dhcpv6-client mdns ssh tftp``ports:`*[...为简洁起见省略]* |
| ③ | 使用 `sudo dnf install` 命令安装 `tftp-server`、`xinetd` 服务守护进程以及 `tftp` 客户端软件包。执行以下一组命令以在你的 Fedora 服务器上完成安装：`[jdoe@f38s1 ~]$` **sudo dnf install tftp-server tftp -y** `# 如果提示，请输入你的 sudo 密码``Last metadata expiration check: 0:12:16 ago on Fri 29 Sep 2023 08:31:00.`*[...为简洁起见省略]* |
| ④ | 此安装会在 `/usr/lib/systemd/system/` 目录下创建 `tftp.service` 和 `tftp.socket` 文件。你需要复制这两个文件，并在 `/etc/systemd/system` 目录下重命名它们。换句话说，将这两个文件从 `lib` 目录复制到 `system` 目录。首先，复制 `tftp-socket` 文件并将其重命名为 `tftp-server.socket`。`[jdoe@f38s1 ~]$` **sudo cp /usr/lib/systemd/system/tftp.socket /etc/systemd/system/tftp-server.socket**接下来，复制 `tftp.service` 文件并将其重命名为 `tftp-server.service`。你需要修改 TFTP 服务设置，如下所示：`[jdoe@f38s1 ~]$` **sudo cp /usr/lib/systemd/system/tftp.service /etc/systemd/system/tftp-server.service**`[jdoe@f38s1 ~]$` **sudo nano /etc/systemd/system/tftp-server.service**`[jdoe@f38s1 ~]$` **sudo cat /etc/systemd/system/tftp-server.service**`[Unit]``Description=Tftp Server``#Requires=tftp.socket # 添加 '#' 以禁用此行，并添加下一行`**Requires=tftp-server.socket** `# 告知 systemd TFTP 服务依赖于 'tftp-server.socket'``Documentation=man:in.tftpd` |
|   | `[Service]``#ExecStart=/usr/sbin/in.tftpd -s /var/lib/tftpboot # 添加 '#' 以禁用此行，并添加下一行`**ExecStart=/usr/sbin/in.tftpd -c -p -s /var/lib/tftpboot** `# '-c' 选项允许创建新文件，'-p' 选项用于额外的文件权限控制，'-s' 选项有助于兼容性和安全性。``StandardInput=socket``[Install]``#Also=tftp.socket # 添加 '#' 以禁用此行，并添加下一行`**WantedBy=multi-user.target** `# 告知 systemd 启用多用户模式并启动 TFTP 服务`**Also=tftp-server.socket** `# 告知 systemd 当 'tftp-server.socket' 启动时，启动 TFTP 服务器服务`请注意，在 `[Service]` 下，它指定了文件传输的默认上传或下载位置为 `/var/lib/tftpboot`。完成修改后，保存文件以继续执行下一个任务。 |
| ⑤ | 让我们重新加载 systemd 守护进程，然后启用并检查 TFTP 服务器。一切似乎运行正常，现在让我们更改 TFTP 共享目录的权限以允许上传和下载。`[jdoe@f38s1 ~]$` **sudo systemctl daemon-reload** `# 如果提示，请输入你的 sudo 密码``[jdoe@f38s1 ~]$` **sudo systemctl enable --now tftp-server**`Created symlink /etc/systemd/system/multi-user.target.wants/tftp-server.service → /etc/systemd/system/tftp-server.service.``Created symlink /etc/systemd/system/sockets.target.wants/tftp-server.socket → /etc/systemd/system/tftp-server.socket.``[jdoe@f38s1 ~]$ sudo systemctl status  tftp-server``∙ tftp-server.service - Tftp Server``Loaded: loaded (/etc/systemd/system/tftp-server.service; enabled; preset: disabled)``Drop-In: /usr/lib/systemd/system/service.d``└─10-timeout-abort.conf``Active: active (running) since Fri 2023-09-29 09:16:27 AEST; 11s ago``TriggeredBy: ∙ tftp-server.socket``Docs: man:in.tftpd``Main PID: 2290 (in.tftpd)``Tasks: 1 (limit: 4632)``Memory: 180.0K``CPU: 4ms``CGroup: /system.slice/tftp-server.service``└─2290 /usr/sbin/in.tftpd -c -p -s /var/lib/tftpboot`Sep 29 09:16:27 f38s1.pynetauto.com systemd[1]: Started tftp-server.service - Tftp Server. |
| ⑥ | 谨慎使用以下更改模式命令，因为 TFTP 不安全。仅在安全且已知的网络中修改权限。更改 `tftpdir` 目录的权限，以便 `tftp` 系统账户拥有该目录的权限。为了提供一定的自由度，你将使用 `chmod 777` 修改目录。`[jdoe@f38s1 ~]$` **sudo chmod 777 /var/lib/tftpboot**然后创建一个名为 `server_file01.txt` 的测试文件，以便你可以测试从客户端机器下载。`[jdoe@f38s1 ~]$` **cat > /var/lib/tftpboot/f38s1_file06.txt** `# 创建一个服务器端文件供客户端下载`**This is a server file 06 from f38s1.**`^C # 使用 CTRL+C 或 CTRL+Z 退出``[jdoe@f38s1 ~]$` **ls -lh /var/lib/tftpboot/**`total 4.0K``-rw-r--r--. 1 jdoe jdoe 37 Sep 30 10:06 f38s1_file06.txt` |
| ⑦ | 前往 `u22s1` 并安装 `tftp` 客户端。这将允许你连接到你的 `tftp` 服务器。`jdoe@u22s1:~$` **sudo apt install tftp -y***[...为简洁起见省略]* |
| ⑧ | 在 `u22s1` 虚拟机上，创建一个名为 `ch08` 的新工作文件夹，并将目录切换至该文件夹。要从 IP 地址为 192.168.127.10 的 TFTP 服务器下载文件，请先与 TFTP 服务器建立连接，然后执行 `get`（下载）命令。此命令的格式为 `get 远程文件名 本地文件名`。如果你未指定 `本地文件名`，文件将保留 `远程文件名`。`jdoe@u22s1:~$` **mkdir ch08 && cd ch08**`jdoe@u22s1:~/ch08$` **tftp 192.168.127.10** `# 连接到 TFTP 服务器``tftp>` **get f38s1_file06.txt server_file06.txt** `# 下载远程文件并重命名为 server_file06.txt``Received 38 bytes in 0.1 seconds` |
|   | `tftp>` **quit** `# 退出或使用 CTRL+Z 退出``jdoe@u22s1:~/ch08$` **ls**`server_file06.txt``jdoe@u22s1:~/ch08$` **cat server_file06.txt**`This is a server file 06 from f38s1.` |
| ⑨ | 继续在 `u22s1` 上操作，如果你想将本地文件上传到 TFTP 服务器（192.168.127.10），首先创建一个名为 `u22s1_file08.txt` 的本地文件。接着，重新与 TFTP 服务器建立连接，然后执行 `put`（上传）命令。此命令的格式为 `put 本地文件名 远程文件名`。如果你未指定 `远程文件名`，文件将保留 `本地文件名`。`jdoe@u22s1:~/ch08$` **cat > u22s1_file09.txt****This is a client file 9 from u22s1.**`^C # 使用 CTRL+C 或 CTRL+Z 退出``jdoe@u22s1:~/ch08$` **ls**`server_file06.txt  u22s1_file09.txt``jdoe@u22s1:~$` **tftp 192.168.127.10**`tftp>` **put u22s1_file09.txt** `# 将客户端文件上传到服务器，保留相同的文件名``Sent 37 bytes in 0.0 seconds``tftp>` **quit** `# 退出或使用 CTRL+Z 退出` |
| ⑩ | 为了验证 `f38s1` 上的文件上传，执行 `ls` 和 `cat` 命令。`[jdoe@f38s1 ~]$` **ls -lh /var/lib/tftpboot/**`total 8.0K``-rw-r--r--. 1 jdoe   jdoe   37 Sep 30 10:06 f38s1_file06.txt``-rw-r--r--. 1 nobody nobody 36 Sep 30 10:28 u22s1_file09.txt``[jdoe@f38s1 ~]$` **cat /var/lib/tftpboot/u22s1_file09.txt**`This is a client file 9 from u22s1.` |



您已成功在 Fedora 服务器上安装 TFTP，并验证了服务器（`f38s1`）与客户端（`u22s1`）之间的 TFTP 操作。至此，FTP、SFTP 和 TFTP 均已配置完毕，其功能也已确认。接下来，您将立即在 Fedora 上安装时间服务（NTP 服务器）软件。这些服务器在您实验室或工作环境中测试各种场景时将极具价值。此设置的优势在于，您已自行配置这些 IP 服务，从而对其运作方式有了深入理解。

提示

**在 Fedora 虚拟机上使用 net-tool 验证 TFTP 功能**

您可以通过 `net-tools` 命令验证 TFTP 是否正常运行。如果您的 Fedora 虚拟机无法识别 `netstat` 命令，可以使用 `dnf install net-tools -y` 进行安装，然后执行以下一组命令来检查与 TFTP 相关的端口操作：

**netstat -na | grep udp6**

**netstat -lu**

**netstat -ap | grep tftp**

**netstat -tupan**

**netstat -tupan | grep 69**

### 安装 NTP 服务器

网络时间协议（NTP）用于同步企业设备（如服务器、防火墙、路由器和交换机）上的时间。NTP 服务使用 UDP 端口 123，并且是一种 IP 网络服务，必须在企业网络中运行以保持时间精确。运行在同一网段或时区的设备需要保持一致的时间，而 NTP 服务器可以向其他设备提供此服务。如果网络中的数百或数千台联网设备都按其硬件时钟时间运行，那么日志和系统文件将不会有统一的时间戳。NTP 服务器作为一种时间辅助工具，帮助网络设备统一到一个参考时间。

扩展知识：

**硬件时钟与系统时间**

在计算领域，系统中同时存在两种不同的时间：硬件时钟和系统时间。

**硬件时钟**，也称为 BIOS 时钟或实时时钟（RTC），位于计算机的 BIOS 或主板中，尤其是在物理服务器上。其主要功能是持续追踪时间，不受系统重启或电源循环的影响。虽然它扮演着这一关键角色，但通常被认为不如由操作系统管理的系统时间精确。

相比之下，**系统时间**在计算机运行期间由操作系统精心管理。它包含当前时间和日期，在帮助操作系统和应用程序进行事件追踪、任务调度以及为文件和日志提供准确时间戳方面发挥着关键作用。为了获得更高的精度和同步性，系统时间通常依赖外部 NTP 服务器来确保其准确性，使其成为各种操作的关键组件。此外，它还能根据配置的时区自动调整夏令时。

硬件时钟与系统时间之间的这种和谐互动是计算机无缝运行的基础，确保了精确的计时和事件追踪。

接下来，我们将在 Fedora 服务器上进行 NTP 服务器配置，并进行快速测试以确认。在 Fedora 上，`chrony` 守护进程同时提供 NTP 服务器和 NTP 客户端服务。虽然也可以安装并使用 `ntpq` 作为 `chrony` 的替代方案，但您会注意到 `chrony` 已在您的 Fedora 服务器上运行。因此，您将在以下示例中使用此 NTP 应用程序。



| # | 任务 |
| --- | --- |
| ① | 首先，使用 SSH 客户端登录到 Fedora 虚拟机 `f38s1`。登录后，检查服务器的硬件时钟（BIOS 时间）和系统时间（时间和时区）。如果任何信息不正确，请按照以下说明正确设置您的时钟和时区：`[jdoe@f38s1 ~]$` **sudo clock** `# 查看硬件时钟（又称 BIOS 时钟） # 如果提示，请输入您的 sudo 密码``2023-09-30 12:40:43.990554+10:00``[jdoe@f38s1 ~]$` **date** `# 查看操作系统上的日期和时间设置``Sat 30 Sep 2023 12:41:07 AEST``[jdoe@f38s1 ~]$` **timedatectl** `# 查看操作系统上的日期、时间和时区设置``Local time: Sat 2023-09-30 12:42:12 AEST``Universal time: Sat 2023-09-30 02:42:12 UTC``RTC time: Sat 2023-09-30 02:42:12``Time zone: Australia/Sydney (AEST, +1000)``System clock synchronized: yes``NTP service: active``RTC in local TZ: no``[jdoe@f38s1 ~]$ #` **timedatectl list-timezones** `# 显示并定位您的时区`*[...为简洁起见省略]*`[jdoe@f38s1 ~]$` **timedatectl set-timezone Australia/Sydney** `# 将时区设置为 Australia/Sydney``[jdoe@f38s1 ~]$` **date** `# 检查时间、日期和时区``Sat 30 Sep 2023 12:43:52 AEST`注意，如果您想将硬件时钟与系统时间同步，可以使用 `sudo timedatectl set-local-rtc 1`，但这可能会在时区更改和夏令时调整时导致各种问题。因此，最佳做法是保持默认设置，即不同步。 |
| ② | 接下来运行以下 `systemctl` 命令，检查 `chronyd` 是否已安装并处于活动状态。`[jdoe@f38s1 ~]$` **sudo systemctl list-units --type=service** `# 如果提示，请输入您的 sudo 密码`*[...为简洁起见省略]*`auditd.service                     loaded active running Security Auditing Service``avahi-daemon.service               loaded active running Avahi mDNS/DNS-SD Stack``chronyd.service                    loaded active running NTP client/server``crond.service                      loaded active running Command Scheduler``dbus-broker.service                loaded active running D-Bus System Message Bus``dracut-shutdown.service            loaded active exited  Restore /run/initramfs on shutdown``firewalld.service                  loaded active running firewalld - dynamic firewall daemon`*[...为简洁起见省略]*如果 `chronyd` 尚未安装，请使用 `dnf install` 命令安装 NTP 服务器和客户端。`[jdoe@f38s1 ~]$` **sudo dnf install chrony** |
| ③ | 要使 `chronyd` 在启动时运行，请通过输入 `systemctl enable chronyd` 启用 `chrony` 服务。`[jdoe@f38s1 ~]$` **sudo systemctl enable chronyd** `# 如果提示，请输入您的 sudo 密码``[jdoe@f38s1 ~]$` **sudo systemctl status chronyd**`∙ chronyd.service - NTP client/server``Loaded: loaded (/usr/lib/systemd/system/chronyd.service; enabled; preset: enabled)``Drop-In: /usr/lib/systemd/system/service.d``└─10-timeout-abort.conf``Active: active (running) since Thu 2023-09-28 19:25:35 AEST; 1 day 17h ago``Docs: man:chronyd(8)``man:chrony.conf(5)``Main PID: 718 (chronyd)``Tasks: 1 (limit: 4632)`*[...为简洁起见省略]* |
| ④ | 现在配置 `chronyd` 以与您所在地区的 NTP 服务器同步。首先，访问 [`https://www.ntppool.org/en/`](https://www.ntppool.org/en/) 并找到离您最近的 NTP 服务器以供使用。在我的情况下，离我最近的可用服务器是 `au.pool.ntp.org` 列表中的 0 到 3 号服务器。您的服务器会不同，因此请访问 `ntppool.org` 来定位您的 NTP 服务器。`[jdoe@f38s1 ~]$` **sudo nano /etc/chrony.conf**`[jdoe@f38s1 ~]$` **sudo cat  /etc/chrony.conf**`# Use public servers from the pool.ntp.org project.``# Please consider joining the pool (`[`https://www.pool.ntp.org/join.html`](https://www.pool.ntp.org/join.html)`).``#pool 2.fedora.pool.ntp.org iburst # 添加 '#' 以禁用默认的 ntp 池``server 0.au.pool.ntp.org iburst # 添加在 ntppool.org 页面上找到的新池` |
|   | `server 1.au.pool.ntp.org iburst``server 2.au.pool.ntp.org iburst``server 3.au.pool.ntp.org iburst`*[...为简洁起见省略]*`[jdoe@f38s1 ~]$` **sudo systemctl restart chronyd** `# 重启 chrond.service``[jdoe@f38s1 ~]$` **sudo systemctl status chronyd** `# 检查 chrond.service`*[...为简洁起见省略]*`[jdoe@f38s1 ~]$` **chronyc tracking** `# 跟踪时间同步``Reference ID    : 6EE87216 (mansfield.id.au)``Stratum         : 3 # "Stratum" 行将指示外部 NTP 服务器的层级。``Ref time (UTC)  : Sat Sep 30 03:53:52 2023``System time     : 0.000000280 seconds slow of NTP time``Last offset     : +0.000321391 seconds``RMS offset      : 0.000321391 seconds``Frequency       : 0.148 ppm fast``Residual freq   : +95.791 ppm``Skew            : 0.124 ppm``Root delay      : 0.024532856 seconds``Root dispersion : 0.005232252 seconds``Update interval : 1.5 seconds``Leap status     : Normal`在此输出中，Stratum 3 是外部 NTP 服务器的值，这决定了您的服务器（`f38s1`）的层级，意味着 `f38s1` 的 NTP Stratum 值为 4（比参考时钟高一级）。 |
| ⑤ | 重新打开位于 `/etc/chrony/chrony.conf` 的 `chrony.conf` 文件。这次，您将配置它允许您的 NTP 服务器与实验室网络之间的通信。由于服务器运行在 Stratum 4，它可以在您的实验室环境中使用。大多数网络设备和服务器会乐意与层级等于或低于 5 的基于 Linux 的 NTP 服务器同步时间。值得注意的是，当使用 Windows 作为 NTP 服务器时，某些网络设备可能会拒绝与基于 Windows 的 NTP 服务同步时间。因此，在规划和设计企业 NTP 架构时，务必查阅供应商的文档。`[jdoe@f38s1 ~]$` **sudo nano /etc/chrony.conf***[...为简洁起见省略]*`# Allow NTP client access from local network.``#allow 192.168.0.0/16`**allow 192.168.127.0/24** `# 添加此行并保存文件`*[...为简洁起见省略]* |
| ⑥ | 打开防火墙端口以允许网络上的传入 NTP 请求，然后重新加载防火墙设置。`[jdoe@f38s1 ~]$` **sudo firewall-cmd --permanent --add-service=ntp** `# 如果提示，请输入您的 sudo 密码``success``[jdoe@f38s1 ~]$` **sudo firewall-cmd --reload**`success` |
| ⑦ | 要应用更改，请重启 `chronyd` 守护进程并验证服务状态以进行进一步确认。`[jdoe@f38s1 ~]$` **sudo systemctl restart chronyd**`[jdoe@f38s1 ~]$` **sudo systemctl status chronyd** |
| ⑧ | 导航到您的 Ubuntu 22 LTS（`u22s1`）服务器，配置时区，安装 `ntpdate`，并使用 `ntpdate 192.168.127.10` 命令与此服务器同步时间。如果您的 NTP 服务器 IP 地址不同，请确保相应地更新 IP 地址。8-1\. 使用 `date` 和 `timedatectl` 命令检查时区。然后使用 `timedatectl` 命令更新时区。`jdoe@u22s1:~$` **date**`Sat Sep 30 04:28:13 UTC 2023``jdoe@u22s1:~$` **timedatectl**`Local time: Sat 2023-09-30 04:26:19 UTC``Universal time: Sat 2023-09-30 04:26:19 UTC``RTC time: Sat 2023-09-30 04:26:19``Time zone: Etc/UTC (UTC, +0000)``System clock synchronized: yes``NTP service: active``RTC in local TZ: no``jdoe@u22s1:~$` **timedatectl list-timezones** `# 列出所有时区`*[...为简洁起见省略]*`jdoe@u22s1:~$` **sudo timedatectl set-timezone Australia/Sydney** `# 更新到您的时区``jdoe@u22s1:~$` **timedatectl**`Local time: Sat 2023-09-30 14:31:30 AEST``Universal time: Sat 2023-09-30 04:31:30 UTC``RTC time: Sat 2023-09-30 04:31:30``Time zone: Australia/Sydney (AEST, +1000)``System clock synchronized: yes``NTP service: active``RTC in local TZ: no``jdoe@u22s1:~$` **date**`Sat Sep 30 14:31:53 AEST 2023``jdoe@u22s1:~$` **sudo cat /etc/timezone**`Australia/Sydney` |
|   | 对于好奇的人，您也可以使用以下 `sudo` 命令检查硬件时钟。此命令在 Ubuntu 和 Fedora 服务器上均适用：`jdoe@u22s1:~$` **sudo hwclock --show**`2023-09-30 14:32:04.985838+10:00` |
| ⑨ | 9-1\. 要在 Ubuntu 客户端上与 NTP 服务器同步时间，您首先需要安装 `ntpdate`。`root@ubuntu20s1:~#` **sudo apt install ntpdate** `# 如果提示，请输入您的 sudo 密码`*[...为简洁起见省略]*9-2\. 安装 `ntpdate` 后，继续将 `u22s1` 的时间与 `f38s1` 上的 NTP 服务器同步。当 NTP 服务正常运行时，客户端机器将同步其时钟并开始依赖 NTP 服务器进行时间请求。`jdoe@u22s1:~$` **ntpdate -d 192.168.127.10**`30 Sep 14:32:58 ntpdate[5591]: ntpdate 4.2.8p15@1.3728-o Wed Feb 16 17:13:02 UTC 2022 (1)``Looking for host 192.168.127.10 and service ntp``host found : 192.168.127.10``transmit(192.168.127.10)`*[...为简洁起见省略]*`30 Sep 14:33:04 ntpdate[5591]: adjust time server 192.168.127.10 offset -0.002302 sec`9-3\. 现在，使用带有 `-q` 和 `-d` 选项的 `ntpdate` 命令来验证服务信息。请密切关注可用的信息。此步骤提供了对 NTP 服务器到客户端通信工作原理的宝贵见解。`jdoe@u22s1:~$` **sudo ntpdate -q 192.168.127.10**`server 192.168.127.10, stratum 4, offset -0.002534, delay 0.02727``30 Sep 14:35:33 ntpdate[5597]: adjust time server 192.168.127.10 offset -0.002534 sec``jdoe@u22s1:~$` **sudo ntpdate -q -d 192.168.127.10** |
|   | `30 Sep 14:37:22 ntpdate[5633]: ntpdate 4.2.8p15@1.3728-o Wed Feb 16 17:13:02 UTC 2022 (1)``Looking for host 192.168.127.10 and service ntp``host found : 192.168.127.10``transmit(192.168.127.10)``receive(192.168.127.10)``server 192.168.127.10, port 123``stratum 4, precision -24, leap 00, trust 000``refid [162.159.200.1], root delay 0.017075, root dispersion 0.002869``reference time:      e8c22382.e3f1341f  Sat, Sep 30 2023 14:33:06.890``originate timestamp: e8c22482.2ad3be72  Sat, Sep 30 2023 14:37:22.167``transmit timestamp:  e8c22482.2b2a3bb1  Sat, Sep 30 2023 14:37:22.168``delay 0.02702, dispersion 0.00000, offset -0.002316``30 Sep 14:37:22 ntpdate[5633]: adjust time server 192.168.127.10 offset -0.002316 sec` |
| ⑩ | 如果您使用 SuperPutty 或 SecureCRT，您可以在同时连接到 `f38s1` 和 `u22s1` 服务器时，从命令行同时执行 `date` 命令。同时发出 `date` 命令。`f38s1` 和 `u22s1` 上的输出将同时显示，因为 `u22s1` 正在从本地 NTP 服务器 `f38s1` 获取时间。`NTP 服务器上的时间：``[jdoe@f38s1 ~]$` **date**`Sat 30 Sep 2023 14:34:10 AEST``客户端机器上的时间。``jdoe@u22s1:~$` **date**`Sat Sep 30 14:34:10 AEST 2023`可选地，您可以使用 `ntpdate 192.168.127.10` 或 `ntpdate –u 192.168.127.10` 命令从客户端机器更新和重新同步时间。 |



你已经学会了如何使用 `chronyd` 安装和配置 NTP 服务，并测试了其作为服务器和客户端的功能。稍后你将在某个实验中使用这个 NTP 服务器，因此深入理解 NTP（包括其内部工作原理）至关重要。

NTP 在确保企业网络内所有系统时间同步、与单一可信时间源保持一致方面发挥着关键作用。系统间时间的一致性在许多场景中都不可或缺，它是故障排查以及防止数据丢失和损坏的基石。因此，透彻掌握 NTP 的概念势在必行。

随着 NTP 服务器的成功安装，你现在已经完成了 NTP、FTP、SFTP 和 TFTP 服务的安装与验证。这些服务器不仅会为你的实验场景增添深度，还会为你提供探索、挑战和重建实验的工具，就像你童年最爱的玩具一样。

提示

**保护你的进度：在 IP 服务设置完成后为 Fedora Server 创建快照**

你已经在 `f38s1` 服务器上成功安装并配置了四种不同的 IP 服务。现在正是为你的 Fedora Server 创建快照以保存其当前工作状态的最佳时机，如图 8-10 所示。此快照将在未来成为宝贵的资源；如果任何服务出现问题或崩溃，你可以快速恢复到该快照，从而节省故障排查的时间和精力。

![](img/492721_2_En_8_Fig10_HTML.jpg)

“创建快照”对话框的截图。其中包含名称和描述，并高亮显示了“创建快照”按钮。

图 8-10

CentOS，创建快照

以下是检查 FTP、SFTP、TFTP 和 `chronyd` NTP 服务健康状态的命令：

`[jdoe@f38s1 ~]$` **sudo systemctl status vsftpd** `# 检查 FTP 和 SFTP 服务的状态`

`[jdoe@f38s1 ~]$` **sudo systemctl status tftp-server** `# 检查 TFTP 服务的状态`

`[jdoe@f38s1 ~]$` **sudo systemctl status chronyd** `# 检查 chronyd NTP 服务的状态`

这些命令将帮助你确保已安装的服务正常运行，并为监控其健康状况提供有价值的信息。

### Linux TCP/IP 故障排查练习

这是本章的最后一个练习。在这里，你将学习一些基本的 Linux 网络故障排查技巧，用于诊断与 TCP 和 IP 相关的问题。当你遇到服务器网络问题时，你将能够独立进行故障排查，而无需依赖 Linux 管理员。



| # | 任务 |
| --- | --- |
| ① | 初始练习涉及验证你的服务器是否允许 `ping`（ICMP）请求。你可以通过检查 `/proc/sys/net/ipv4/icmp_echo_ignore_all` 的值来实现。输出结果将为 0 或 1。值为 0 表示 ICMP 已启用，将响应请求；值为 1 表示 ICMP 已禁用，导致服务器忽略 ICMP 请求。在 Ubuntu 上，出于测试目的，将 `u22s1` 的值更新为 1（从 0 开始），以便在此 Ubuntu 虚拟机上禁用 ICMP 响应。然后在两台服务器之间执行 `ping`。测试完成后，请务必将此值改回 0。 |
|   | jdoe@u22s1:~$ **sudo cat /proc/sys/net/ipv4/icmp_echo_ignore_all** # 如果提示，请输入你的 sudo 密码 0jdoe@u22s1:~$ **echo 1 &#124; sudo tee /proc/sys/net/ipv4/icmp_echo_ignore_all** # 使用 echo 将值更新为 11jdoe@u22s1:~$ **ping 192.168.127.10 -c 4**PING 192.168.127.10 (192.168.127.10) 56(84) bytes of data.64 bytes from 192.168.127.10: icmp_seq=1 ttl=64 time=1.79 ms64 bytes from 192.168.127.10: icmp_seq=2 ttl=64 time=1.71 ms64 bytes from 192.168.127.10: icmp_seq=3 ttl=64 time=1.89 ms64 bytes from 192.168.127.10: icmp_seq=4 ttl=64 time=1.42 ms--- 192.168.127.10 ping statistics ---4 packets transmitted, 4 received, 0% packet loss, time 3038msrtt min/avg/max/mdev = 1.423/1.701/1.885/0.172 ms 在 Fedora 服务器上，确认 `icmp_echo_ignore_all` 值为 0。向 Ubuntu 客户端发送 ICMP 数据包。预期结果为 100% 丢包，因为 `u22s1` 将忽略所有 ICMP 数据包。[jdoe@f38s1 ~]$ **sudo cat /proc/sys/net/ipv4/icmp_echo_ignore_all** # 如果提示，请输入你的 sudo 密码 0[jdoe@f38s1 ~]$ ping 192.168.127.20 -c 4PING 192.168.127.20 (192.168.127.20) 56(84) bytes of data.--- 192.168.127.20 ping statistics ---4 packets transmitted, 0 received, 100% packet loss, time 3128ms 在 u22s1 上，将值恢复为 0 以允许 ICMP 流量。jdoe@u22s1:~$ **echo 0 &#124; sudo tee /proc/sys/net/ipv4/icmp_echo_ignore_all**0 |
| ② | 要从远程机器测试服务器的开放端口，你可以借用 `telnet` 命令，指定远程服务器的 IP 地址和 TCP 端口号。Telnet 对于评估基本的网络套接字连接很有用，但它仅限于测试 TCP 端口；它不适用于 UDP 端口。例如，如果你想评估从 Ubuntu 服务器到 Fedora FTP/SFTP 服务器的 FTP（21）和 SFTP（22）TCP 连接，可以执行以下 `telnet` 测试来确认端到端连接。连接后，要退出，只需输入 `QUIT` 并按回车键。2-1\. 在 `u22s1` 上，执行 FTP 连接测试：jdoe@u22s1:~$ **telnet 192.168.127.10 21**Trying 192.168.127.10...Connected to 192.168.127.10.Escape character is '^]'.220 (vsFTPd 3.0.5)QUIT221 Goodbye.Connection closed by foreign host.2-2\. 以下是 SSH/SFTP 连接测试：jdoe@u22s1:~$ **telnet 192.168.127.10 22**Trying 192.168.127.10...Connected to 192.168.127.10.Escape character is '^]'.SSH-2.0-OpenSSH_9.0QUITInvalid SSH identification string.Connection closed by foreign host. |
| ③ | 一个更好的测试开放端口的工具是 `nc`（netcat）命令，它允许你测试开放的 TCP 和 UDP 端口。以下是对 TCP 21（FTP）、TCP 22（SSH）、UDP 69（TFTP）和 UDP 123（NTP）进行的一系列快速开放端口测试。jdoe@u22s1:~$ **nc -vz 192.168.127.10 21**Connection to 192.168.127.10 21 port [tcp/ftp] succeeded!jdoe@u22s1:~$ **nc -vz 192.168.127.10 22**Connection to 192.168.127.10 22 port [tcp/ssh] succeeded!jdoe@u22s1:~$ **nc -u -z -v 192.168.127.10 69** # '-u' 选项表示 UDPConnection to 192.168.127.10 69 port [udp/tftp] succeeded!jdoe@u22s1:~$ **nc -u -z -v 192.168.127.10 123** # '-u' 选项表示 UDPConnection to 192.168.127.10 123 port [udp/ntp] succeeded!`-v` 选项启用详细模式，提供更详细的输出，`-z` 选项告诉 `nc` 扫描开放端口而不发送任何数据。 |
| ④ | 要确定某个程序或进程是否正在端口上主动监听，准备接收传入的数据包，你可以使用 `netstat` 命令。以下是在你的 Ubuntu 服务器上运行此命令时，你可以根据需要混合搭配的各种 `netstat` 参数（选项）：`t` – 显示 TCP 端口。`u` – 显示 UDP 端口。`a` – 显示所有连接和监听端口。`l` – 仅显示监听进程。`n` – 显示数字 IP 地址和端口号，不解析主机名。`p` – 包含与端口关联的进程名称。 |
|   | 你可以尝试这些选项来定制你的 `netstat` 命令。例如，你可以运行 `netstat -tulnp` 和 `netstat -tuna` 命令，并仔细观察它们输出的差异：jdoe@u22s1:~$ **netstat -tulnp***[...为简洁起见，省略输出...]*jdoe@u22s1:~$ **netstat -tuna***[...为简洁起见，省略输出...]*这些命令将为你提供有关服务器上监听端口和相关进程的宝贵见解。 |
| ⑤ | 你也可以使用带有各种参数的 `ss` 命令来检查监听端口或检查端口就绪状态。要确定某个程序或进程是否正在端口上主动监听，准备接收数据包，你可以使用 `ss`。这些 `ss` 命令在 Ubuntu 和 Fedora 服务器上都能有效运行：`t` – 显示 TCP 套接字。`u` – 显示 UDP 套接字。`l` – 显示监听套接字。`n` – 显示数字地址，不解析名称。`p` – 显示与套接字关联的进程。例如，你可以运行 `ss -nutlp` 命令来检查 TCP 和 UDP 套接字及其关联进程的状态：jdoe@u22s1:~$ **ss -nutlp***[...为简洁起见，省略输出...]*这些命令将为你提供有关服务器上监听端口及其使用这些端口的进程的宝贵信息。 |
| ⑥ | 使用 `lsof` 生成 Linux 操作系统上的开放端口列表。要显示进程名称、关联的 PID 编号和开放端口，请输入 `sudo lsof -i`。此命令与大多数 Linux 操作系统兼容。示例请参考图 8-11。[jdoe@f38s1 ~]$ **sudo lsof -i**![](img/492721_2_En_8_Fig11_HTML.jpg)输出页面的屏幕截图。它包括一个包含九列的表格，标题为命令、P I D、用户、F D、类型、设备、大小、节点和名称，以及它们对应的属性。图 8-11Fedora，lsof –i 输出示例 |
|   | 或者 jdoe@u22s1:~$ **sudo lsof -i***[...为简洁起见，省略输出...]* |
| ⑦ | 使用 `iptables` 命令获取额外的 TCP/IP 通信详细信息。执行 `iptables -xvn -L` 来展示关于数据包、接口、源和目标 IP 地址以及正在使用的端口的信息。[jdoe@f38s1 ~]$ **sudo iptables -xvn -L**Chain INPUT (policy ACCEPT 0 packets, 0 bytes)pkts      bytes target     prot opt in     out     source               destinationChain FORWARD (policy ACCEPT 0 packets, 0 bytes)pkts      bytes target     prot opt in     out     source               destinationChain OUTPUT (policy ACCEPT 0 packets, 0 bytes)pkts      bytes target     prot opt in     out     source               destinationjdoe@u22s1:~$ sudo iptables -xvn -L*[...为简洁起见，省略输出...]* |
| ⑧ | 如果你从 Windows 客户端连接到你的 FTP 服务器，你可能想知道如何从你的 Windows PC 建立到服务器的 FTP 连接。你可以使用 Windows PowerShell 来实现这一点。`Test-NetConnection` 是一个内置的 PowerShell 命令，对于测试基本连接（包括 FTP 端口 21）非常方便。首先，从你的 Windows 10 主机 PC 或笔记本电脑启动 PowerShell，并立即评估到 FedoraFTP 服务器的 FTP 连接，以确保其正常工作。指南请参考图 8-12。PS C:\Users\brend> **test-NetConnection -ComputerName 192.168.127.10 -Port 21**![](img/492721_2_En_8_Fig12_HTML.jpg)Windows PowerShell ISE 的屏幕截图。它包括端口 21 的路径，其中包含计算机名称、远程地址、远程端口、接口别名、源地址以及 TCP 测试成功状态的数据。图 8-12Windows 10 主机 PC，PowerShell test-NetConnection 示例 |
|   | 来源：我的博客 [`https://italchemy.wordpress.com/2023/08/03/testing-connections-on-open-port-on-windows-powershell-ise/`](https://italchemy.wordpress.com/2023/08/03/testing-connections-on-open-port-on-windows-powershell-ise/) |



## 总结

在本章中，你踏上了 Linux TCP/IP 管理的旅程，通过实践知识扩展了你的技能集。你学习了如何查看系统信息并验证 Linux 系统上的 TCP/UDP 端口，为有效的网络管理奠定了基础。接着，我引导你在 Fedora Server 上安装了基本的 IP 服务，创建了一个能够托管 TFTP、FTP、SFTP 和 NTP 服务的多合一实验服务器。这个服务器作为关键资源，将在本书后半部分的 Python 网络自动化实验中发挥核心作用。此外，你还掌握了 TCP/IP 故障排除所需的基本技能，使你能够自信地随时解决连接问题。我相信本章既引人入胜又富有启发性。

当你进入第 9 章时，你将深入另一个有趣的主题——正则表达式（regex）——这能显著提升你的 Python 编码能力。请坚持学习并完成接下来的章节，以进一步增长你的知识和技能。你在 Linux 和网络自动化世界的旅程仍在继续，每一章都建立在上一章的基础上，助你在努力中不断成长。

## 故事时间 4：Linux 奥德赛：释放 IT 工程师的梦想

在 IT 世界中，成为一名熟练的 Linux 管理员就像追逐一个梦想——这也是我曾经怀揣的愿望。你还记得你首次踏入 Linux 世界的经历吗？这里有一个关于尝试与胜利的故事，特别是对于那些从熟悉的 Windows 世界过渡而来的人：

*   Ubuntu Desktop，号称对初学者友好，曾向你招手。你踏上了 Linux 之旅，却发现自己几天内又回到了 Windows 11 的熟悉怀抱。仿佛你的 Linux 冒险从未发生过。

*   双系统的诱惑难以抗拒。Windows 和 Linux 在你的笔记本电脑上共存。然而，几周后，当你凝视着 Windows 分区中一个明显未使用的分区时，你意识到自己已经忘记了你的 Linux 伙伴。真是浪费存储空间！

*   时间流逝，你发现自己越来越倾向于 Windows。尽管有多系统启动选项，你却被 Windows 操作系统的魅力所束缚。

*   Ubuntu 和 Gnome 桌面的体验尚可，但你忍不住渴望 Windows 图形用户界面（GUI）那种熟悉的舒适感。你上瘾了，Windows GUI 的吸引力无法动摇。

*   每个人都强调学习 Linux 命令的重要性，却没有人指导如何应对这一艰巨任务。无数网站和视频宣扬记忆的必要性。你拼命试图将每个命令刻入脑海，但第二天，你无法回忆起之前学习课程中的任何一个命令。

*   你的工作场所总有一位 Linux 高手潜伏着，敦促你重新点燃与 Linux 的关系，即使它已被忽视多年。“永不放弃，”他们说。

也许 Linux 最初并未点燃你的热情，反而成为你 Python 网络自动化旅程中的一道巨大障碍。然而，你必须坚持。瞥一眼行业统计数据，你会发现真正的 Linux 管理员寥寥无几。在我上一份工作中，80 名 IT 工程师里只有三位是 Linux 专家。目前，在我 20 人的团队中，只有一人精通 Linux。每个能写代码的工程师都知道，仅靠 Windows 服务器开发和运行服务是不现实的。作为一名初级网络自动化工程师，必须同时拥抱 Linux 和 Python，因为两者密不可分。要在 Python 或任何编码工作中脱颖而出，扎实的 Linux 基础是前提。

学习 Linux 管理看似艰巨，但请一步一步来。进步可能缓慢，但却是必然的。你获得的知识不仅能让你读完这本书，还能重新定位你的职业生涯。自从深入研究 Python 以来，我的 Linux 技能蓬勃发展，促使我重新思考职业轨迹。我衷心建议再给 Linux 一次机会。继续前进，坚持追求 Linux 精通之路！

# 9. 用于网络自动化的正则表达式

在本章中，你将探索正则表达式的强大世界，这是处理各种编程语言（包括 Python）中文本和数据的通用钥匙。正则表达式，通常缩写为 *regex*，是处理复杂文本字符串的基本工具。无论你使用哪种编程语言，深入理解正则表达式都能显著提升你的数据处理能力。本章首先探讨正则表达式的基础知识，学习字符类、重复、锚点和元字符。理解这些基础知识将为更高级的应用奠定基础。Python 通过 `re` 模块原生支持正则表达式。本章深入探讨 `re` 模块提供的各种字符串方法，例如 `re.match()`、`re.search()`、`re.findall()` 和 `re.finditer()`，使你能够执行强大的字符串匹配操作。此外，你还将探索命名组、前瞻、后顾和非捕获组的用法，这些能让你的正则表达式更具可读性和效率。

到本章结束时，你将获得正则表达式的坚实基础，这是应对现实世界自动化挑战和数据操作不可或缺的技能。正则表达式就像一件秘密武器，能帮助你精确地提取、转换和操作数据，使你成为更高效、更有能力的程序员。

![](img/492721_2_En_9_Figa_HTML.jpg)

一个图表包含第 1 到第 5 部分，其中第 4 部分标有一个蛇形符号。

## 解锁正则表达式的力量：编程语言的通用钥匙



本章将深入探讨 Python 网络自动化中正则表达式的基础概念。虽然 Python 提供了原生方法来处理和解析文本字符串以进行数据处理，但这些方法通常需要大量代码才能定位特定的子字符串。对于某些读者来说，正则表达式可能显得陌生或令人不安。正则表达式或许不是最迷人的主题，但它们是程序员工具箱中不可或缺的工具。然而，克服这一障碍对于每一位希望在编程之旅及更远领域取得进步的工程师来说都至关重要。在计算世界中，数据处理占据主导地位，无论处理的是结构化还是非结构化信息。作为 IT 专业人士，我们必须始终考虑数据的重要性，以及如何利用数据实现业务目标。与那些仅依赖编程语言原生方法的人相比，使用正则表达式处理数据能将你的数据处理技能提升到一个新的水平。在 Python 中学习正则表达式类似于掌握另一个应用程序，因为你将精通 `re` 模块的内部工作原理，并扩展对正则表达式概念的理解。我无论如何强调都不为过：通过正则表达式进行数据整理是在 Python 网络自动化中取得成功的关键技能。与许多低估掌握正则表达式主题重要性的 Python 网络自动化资源不同，本书承认并认可其在通用编程和网络自动化中不可或缺的作用。虽然本章乍看之下可能颇具挑战性，但我鼓励你为了未来的收益而坚持下去。通过认真学习这里呈现的内容，你将获得一项在你的编程之旅中证明其价值的技能。未来的你无疑会感谢自己掌握了正则表达式。优雅地迎接文本操作和自动化的挑战吧。

正则表达式普遍适用于所有计算机编程语言，并非 Python 独有。一旦掌握，你可以将它们应用于广泛的编程语言，包括但不限于 Java、C++、JavaScript、Ruby、Perl、R、PHP、Swift、ShellScript 等。在 Python 中，`re` 模块是通往正则表达式的大门。通过 `re` 模块将正则表达式应用于你的 Python 程序，对正则表达式的深入理解将提升你作为 Python 编码者的技能。你在此获得的知识将在实验室和未来项目的网络自动化应用开发中得到实际应用。掌握正则表达式是任何 Python 编码者都不应忽视的主题。尽管本章相对复杂，初次尝试时颇具挑战，但你获得的技能将终生受用。如果你发现书中任何部分不清楚，请反复阅读本章，直到完全理解正则表达式的概念和应用。

在掌握了 Python 的基本语法和概念之后，你的目标将是流畅地编写可运行的 Python 应用程序。正如我在本书中反复强调的，Python 编码不仅仅关乎语法和概念。与计算的所有方面一样，编写代码依赖于有效的数据处理。这些数据可能来自用户、应用程序变量、文件读取、网页抓取，或两台计算机之间交换的日志。在几乎所有编程语言中，编写代码都不可避免地涉及数据操作。在花了一些时间编写 Python 代码后，你很快会意识到，全面理解正则表达式对于开发任何高效的网络自动化应用都是不可或缺的。如果你认真对待使用 Python 或任何其他编程语言的网络自动化，你必须掌握正则表达式和 `re` 模块的艺术。你将探索正则表达式的基础知识，并将正则表达式应用于实际的 Cisco 路由器和交换机文本文件，从而将知识与真实的生产场景联系起来。

要完成本章关于正则表达式的内容，你需要访问你的 Windows 11 主机 PC 和运行在 VMware Workstation 17 Pro 上的 Ubuntu Server 虚拟机（`u22s1`），如图 9-1 所示。

![](img/492721_2_En_9_Fig1_HTML.jpg)

一台笔记本电脑的 3D 模型连接到具有 IP 地址的 VMnet8，以及一个具有 IP 地址的 Ubuntu 服务器 u22s1，它们位于一个支持 SSH 登录的虚拟化网络上。

图 9-1

本章所需的设备

## 掌握正则表达式：Python 及更广领域数据处理的通用钥匙

正则表达式是计算中用于处理复杂文本字符串的标准方法。它的使用不仅限于 Python；它普遍用于数据处理任务。起初，学习正则表达式可能看起来与掌握 Python 或网络自动化无关，但随着你进步到中级水平，正则表达式的真正力量会变得显而易见。在 Python 中，正则表达式通过一个名为 `re` 模块的内置模块得到支持。虽然有些读者可能会争辩说学习正则表达式并非掌握 Python 的必要部分，但现实是，当你应对真实的自动化挑战时，你经常需要从源文件或大型文本字符串中提取特定的字符串（数据）。在编码中，处理数据以创建变量和运行应用程序时，每个逗号、句点和空格都至关重要，以防止与数据相关的错误。

当有人问我 C、C++、JavaScript、Perl、Ruby、R 和 Python 等编程语言有什么共同点时，我的第一反应是数据处理。几乎每个用计算机编程语言编写的程序都必须处理和加工数据以实现其目的。换句话说，你需要工具来增强你的数据处理和加工能力。正如你在第 2 章中学到的，有内置的方法可以对字符串中的数据进行切片、连接和索引。然而，当处理大型数据集时，你会遇到许多不便，可能有必要创建自定义函数以实现更好的数据处理。这时 `re` 模块就派上用场了。作为一个基于正则表达式的强大数据处理工具，它的起源可以追溯到 20 世纪 70 年代的计算领域。例如，如果你的重要数据需要像在 SQL 中那样保存为行和列，你可以将正则表达式与 Pandas 模块结合使用。知道何时何地使用不同的 Python 模块可以节省你的时间，避免重新发明轮子（自定义函数）。

总之，以下是推荐的方法：

1.  首先使用 Python 的原生方法处理你的数据（在第 2 章中介绍）。

2.  探索使用内置的 `re` 模块进行正则表达式数据处理（在本章中介绍）。



3.  使用广泛应用的 Python 库（如 NumPy 和 Pandas）更深入地钻研高级数据处理方法。NumPy 提供了多维数组对象，而 Pandas 则提供了一种名为 DataFrame 的内存二维表对象（阅读本书后可扩展你的知识）。

每位 Python 程序员都应掌握正则表达式，并利用它们高效地处理数据、提取特定的文本片段。

此外，我决定专门用一章来讲解正则表达式，是基于我在使用 Python 学习网络自动化时的亲身经历和挑战。在为各种网络自动化项目编写 Python 代码时，正则表达式是不可或缺的，尤其是在超越中级水平之后。随着 Python 编程的深入，你不可避免地会遇到数据处理方面的挑战，而扎实掌握正则表达式对于取得进展至关重要。

通过完成本章的练习，你将熟练掌握 Python 编程中最有价值的工具之一。虽然这里提供的示例可能无法涵盖所有可能的情况，但它们为你通过 Python 的 `re` 模块提升数据处理技能奠定了基础。由于每个字符串匹配需求都是独特的，我鼓励你在本书之外探索更多的正则表达式教程，并投入时间研究与你特定数据处理需求相符的用例。网上有许多免费的培训材料，可以帮助你针对各种数据处理场景练习正则表达式。

## 用还是不用正则表达式

让我们从一个简单的例子开始。想象一下，你应聘了一份具有网络背景的 Python 开发人员工作。在成功通过初期的技术面试后，招聘经理给你布置了一项带回家的任务。你的任务是分析和转换一个给定的文本字符串。具体来说，你需要提取交换机名称及其 MAC 地址，并以特定格式呈现这些信息。

你得到了以下字符串。你的目标是打印交换机名称，后跟用 12 个十六进制字符表示的 MAC 地址。保留组织唯一标识符 (OUI) 的前六位数字以识别制造商 ID 至关重要，而后六位数字则应用星号 (*) 屏蔽，以隐藏实际的 MAC 地址。

以下是给定的字符串：

```
sw_mac = '"pynetauto-sw01 84:3d:c6:05:09:11
pynetauto-sw17 80:7f:f8:80:71:1b
pynetauto-sw05 f0:62:81:5a:53:cd"'
```

此外，所有字母（包括十六进制的 a–f）都必须大写，因此结果必须与下面显示的预期输出一致：

```
PYNETAUTO-SW01 843DC6******
PYNETAUTO-SW17 807FF8******
PYNETAUTO-SW05 F06281******
```

如果你还没有学习过正则表达式，可以按照以下步骤编写你的程序：

1.  移除冒号并将字符串转换为大写字母。

2.  按空白字符分割字符串，并将它们添加到一个列表中。

3.  使用 `strip()` 方法消除空白字符，创建一个更新后的列表。

4.  利用 `len()` 方法根据列表项的长度来区分名称和 MAC 地址。如果一个项有 14 个字符，那它就是交换机名称；将其添加到 `sw` 列表中。如果它有 12 个字符，那它就是 MAC 地址；将其添加到 MAC 列表中。在添加 MAC 地址时，将后半部分替换为 `******`。

5.  使用 Python 字典的 zip 方法将两个列表合并成一个字典。

6.  使用 `for` 循环打印字典中的键值对。

在编程语言中，常有人说：“实现目标的方法不止一种。”然而，其中一种不使用 `re` 模块就能达到预期结果的方法（通过代码）将类似于清单 9-1。

提示

**在哪里可以找到并下载第** **9****章的源代码和文件？**

本章中作为清单呈现的所有代码都可以从 GitHub 上的 pynetauto 下载。要查找本章中使用的实际清单，请查看 `ch09` 文件夹，并导航至 `apress_pynetauto_ed2.0/source_codes/ch09_Listings_1-83.txt`。

URL: [`https://github.com/pynetauto/apress_pynetauto_ed2.0/tree/main/source_codes/ch09`](https://github.com/pynetauto/apress_pynetauto_ed2.0/tree/main/source_codes/ch09)

```
sw_mac = '''pynetauto-sw01 84:3d:c6:05:09:11
pynetauto-sw17 80:7f:f8:80:71:1b
pynetauto-sw05 f0:62:81:5a:53:cd'''
sw_mac = sw_mac.replace(":", "").upper() # 1
sw_mac
'\nPYNETAUTO-SW01 843DC6050911 \nPYNETAUTO-SW17 807FF880711B \nPYNETAUTO-SW05 F062815A53CD\n'
list1 = sw_mac.split(" ") # 2
list1
['\nPYNETAUTO-SW01', '843DC6050911', '\nPYNETAUTO-SW17', '807FF880711B', '\nPYNETAUTO-SW05', 'F062815A53CD\n']
list2 = [] # 3
for i in list1:  # 4
list2.append(i.strip())  # 5
list2
['PYNETAUTO-SW01', '843DC6050911', 'PYNETAUTO-SW17', '807FF880711B', 'PYNETAUTO-SW05', 'F062815A53CD']
sw_list =  [] # 6
mac_list = [] # 7
for i in list2: # 8
if len(i) == 14: # 9
sw_list.append(i) # 10
if len(i) == 12:  # 11
i = i[:6] + "******" # 12
mac_list.append(i) # 13
sw_list
['PYNETAUTO-SW01', 'PYNETAUTO-SW17', 'PYNETAUTO-SW05']
mac_list
['843DC6******', '807FF8******', 'F06281******']
sw_mac_dict = dict(zip(sw_list, mac_list)) # 14
for k,v in sw_mac_dict.items(): # 15
print(k, v) # 16 lines
Output:
PYNETAUTO-SW01 843DC6******
PYNETAUTO-SW17 807FF8******
PYNETAUTO-SW05 F06281******
清单 9-1
原生 Python 方法
```

你无需担心或理解如何阅读前面的代码。重要的是你能够统计出达到预期结果所需的代码行数。排除换行和数据行，仅使用 Python 方法而不依赖任何模块，恰好需要 16 行代码才能产生结果。是的，它能工作，但需要很多行代码才能达到目标。

一旦你学会了如何使用正则表达式，就可以使用 Python 的 `re` 模块来执行相同的任务，使数据处理变得轻而易举。代码行数减少了，编写和阅读都变得更加容易。数一数清单 9-2 中的代码行数；显示预期结果恰好需要 4 行代码，不包括换行和数据行。因此，当你比较两个清单中的代码行数时，可以观察到所使用的代码行数显著节省。这只是一个简单的例子，但请考虑涉及大量数据的更复杂任务。编写冗长的自定义代码来实现最终目标可能会消耗大量时间和精力。通过在 Python 代码中使用正则表达式模块，你的应用程序代码将变得更加简洁、易于编写和阅读。

```
sw_mac = '''pynetauto-sw01 84:3d:c6:05:09:11
pynetauto-sw17 80:7f:f8:80:71:1b
pynetauto-sw05 f0:62:81:5a:53:cd'''
import re # 1
sw_mac = sw_mac.replace(":", "").upper() # 2
pattern = re.compile("([0-9A-F]{6})" "([0-9A-F]{6})") # 3
print(pattern.sub("\g******", sw_mac)) # 4 lines
Output:
PYNETAUTO-SW01 843DC6******
PYNETAUTO-SW17 807FF8******
PYNETAUTO-SW05 F06281******
清单 9-2
正则表达式示例
```

现阶段，你无需自己编写代码。你可以直接访问我的 pynetauto GitHub 站点下载并运行代码，在那里你可以找到清单 9-1 和 9-2。

## 使用 Python 学习正则表达式

有多种方法可以使用 Python 学习正则表达式，我在这里讨论其中的几种。选择一种最适合你的学习方法，并坚持学习，直到完成本章的练习。

### 方法 1：使用 Notepad++



在第二章 2 中，你安装了 Notepad++，它是深入研究正则表达式的绝佳工具。使用 Notepad++ 学习正则表达式有两种方法，具体选择哪种取决于你处理的数据或文本的大小。对于较小的字符串数据，如图 9-2 所示，你可以将实际数据作为 Python 变量引入，导入 `re` 模块，并编写必要的正则表达式来匹配特定字符串。通过在 Notepad++ 中使用 Ctrl+F6 或 F6 键执行脚本，即可获得所需的匹配结果。

在图 9-2 中，整个 `show version` 的输出被存储为字符串变量 `sh_ver`。我使用了正则表达式 `re.findall(r'C\d{4}[^\s]+', sh_ver)` 来匹配 Catalyst/路由器型号，例如 `C8300-1N1S-6T`。现阶段，不必完全理解正则表达式的复杂细节；当前的主要目标是熟悉这一流程。

![](img/492721_2_En_9_Fig2_HTML.jpg)

Notepad++ 窗口的截图显示了 `ex_regex1.py` 选项卡中的几行数据。其中包含智能许可订阅、当前加密吞吐量级别、处理器、路由器、内存等信息，以及 `rtr_model`、`router_model` 等函数。

图 9-2

使用 Notepad++ 通过单个脚本学习正则表达式

如果文本数据较长或需要处理多个文件，你可以使用文件读取方法将文件读入 Python 脚本，并执行你编写的 Python 代码。图 9-3 和 9-4 展示了这一示例。你无需为本节执行任何操作。

![](img/492721_2_En_9_Fig4_HTML.jpg)

Notepad++ 窗口的截图显示了 `sh_ver.txt` 选项卡中的数据。其中包含智能许可订阅、当前加密吞吐量级别、处理器、处理器板 ID、路由器运行模式、以太网、内存、bootflash 等信息。

图 9-4

使用 Notepad++ 的正则表达式，文件读取方法的数据文件

![](img/492721_2_En_9_Fig3_HTML.jpg)

Notepad++ 窗口的截图显示了 `ex_regex2.py` 选项卡中的 8 行代码。其中包含 `import re`、`with open`、`read_file`、`rtr_model`、`router_model` 和 `print` 等函数，并附有“仅匹配 Cisco 设备型号”等描述。

图 9-3

使用 Notepad++ 的正则表达式，文件读取方法的 re 脚本

### 方法 2：使用 Linux Shell

与 Notepad++ 方法类似，你可以运行一台 Linux VM 服务器，并通过 SSH 登录到该服务器，在 Python 中练习正则表达式。如果你想测试一个简单的正则表达式，可以启动 Python 解释器的交互式会话（如代码清单 9-3 所示）。输入表达式并按下回车键后，它会立即给出结果；如果表达式没有匹配到任何字符串，则不会显示结果。

```
jdoe@u22s1:~$ pwd
/home/pynetauto
jdoe@u22s1:~$ mkdir ex_regex && cd ex_regex
jdoe@u22s1:~/ex_regex$ nano sh_ver.txt
jdoe@u22s1:~/ex_regex$ ls
sh_ver.txt
jdoe@u22s1:~/ex_regex$ python3
Python 3.10.12 (main, Jun 11 2023, 05:26:28) [GCC 11.4.0] on linux
Type "help", "copyright", "credits" or "license" for more information.
>>> import re
>>> with open("/home/jdoe/ex_regex/sh_ver.txt") as f:
...     read_file = f.read()
...
>>> # 仅从 show version 输出中匹配 Cisco Catalyst 型号。
>>> rtr_model = re.findall(r'C\d{4}[^\s]+', read_file)
>>> print(rtr_model)
['C8300-1N1S-6T']
>>> router_model= rtr_model[0]
>>> router_model
'C8300-1N1S-6T'
代码清单 9-3
在 Python 解释器中使用正则表达式
```

你也可以在 Windows 11 主机上使用 Python 3 来采用此方法。就像在 Notepad++ 中一样，你可以先编写 Python 代码，然后从终端控制台执行它来运行 `re` 匹配脚本，如代码清单 9-4 所示。这种方法最初可能看起来有些挑战性，但在练习了几个示例之后，你就会熟悉它，并且使用 Python 进行正则表达式操作也会变得更加简单。

```
jdoe@u22s1:~/ex_regex$ pwd
/home/jdoe/ex_regex
jdoe@u22s1:~/ex_regex$ ls
sh_ver.txt
jdoe@u22s1:~/ex_regex$ nano ex9.4_sh_ver.py
jdoe@u22s1:~/ex_regex$ cat ex9.4_sh_ver.py
import re
with open("/home/jdoe/ex_regex/sh_ver.txt") as f:
read_file = f.read()



