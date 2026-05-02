# 2. Python 网络自动化实验 - 基本 Telnet

本章介绍一系列利用 Python 的 `telnetlib` 库的 Telnet 实验，探索网络工程师在选定网络任务背后的思考过程，并将其转化为可操作的 Python 代码行，所有这些都来自一个单一控制点。尽管 Telnet 作为一种协议，由于其不安全的特性而不再受欢迎，但这为你提供了一个机会，利用这个过时的协议来掌握将网络工程师的任务转化为可操作的 Python 编程语言行。即使 Telnet 不像 SSH 和 API 那样吸引人，本章仍包含一些激动人心的网络自动化主题，包括建立网络拓扑、讨论网络工程师与网络设备交互的工具、使用循环配置 VLAN、添加基于角色的用户账户以限制访问、将多台设备的运行配置备份到本地服务器目录，以及通过单一管理平台——Python 服务器——执行变更后验证。

本章的主要目标是引导读者远离直接通过控制台或 Telnet（或 SSH）访问目标设备，鼓励通过 Python 应用程序访问受管设备。这为将手动任务过渡到 Python 脚本编写提供了宝贵的见解。本章中的实验依赖于单个 Telnet 接口，探索各种网络理念以及将物理任务转换为脚本的过程，从而从工程师的手动管理交互逐步过渡到编程化的、可操作的 Python 代码。这些基础知识为后续章节奠定了基础，后续章节将扩展到 Python SSH 库，在后续章节中连接更多的网络概念与 Python。

![](img/563130_2_En_2_Figa_HTML.jpg)一系列标有 1 到 5 的方框。一个蛇形图标，蜷曲成箭头形状，位于 4 的上方。



## Python 网络自动化：主要逻辑拓扑

由于这是完成 CML 镜像集成后的第一个实验，我为你提供了全面的逻辑拓扑，其中包含你一直在处理的所有相关信息。这将加快你的导航速度，最大限度地减少搜索连接相关细节所需的时间。以下是 `pynetauto-lab` 项目的主要逻辑拓扑。虽然网络已被扁平化（简化）以精简并专注于 Python 实验，但拓扑本身仍然相当复杂。不过，并非所有资源都会同时使用；实验方法是模块化的，每次专注于特定设备，从而可以集中学习相关主题、概念和技能。

对于每个实验场景，你将获得基于此主要拓扑的特定拓扑。因此，无需一次性启动所有虚拟机。预计你大部分时间将花在使用 Python 3 在 Linux Python 服务器上编写脚本和进行测试，这是本书的核心内容。主要目标是引导你远离 Cisco 命令行界面，转而帮助你进入使用 Python 编码管理已部署路由器和交换机的旅程。

如果你仔细阅读了本书和第一部分的书籍，你应该已经熟悉 IP 地址分配和相应的设备接口分配。如果你遵循了作者关于动手实践本书的建议，那么你一定会对自己到目前为止所构建和完成的一切感到惊叹！但是，如果你仍然对拓扑信息不太自信，我建议你花些时间熟悉此拓扑中呈现的细节（参见图 2-1 和表 2-1）。

表 2-1

pynetauto-lab，正在使用的 IP 地址

| 主机名 | 角色 | 接口 | IP 地址（全部为 /24 子网） |
| --- | --- | --- | --- |
| **R1** | 路由器 | F0/0 | 192.168.127.133 |
| F0/1 | 7.7.7.2 |
| **R2** | 路由器 | G0/0 | 192.168.127.3 |
| G0/1 | 172.168.1.1 |
| **r3** | 路由器 | G0/0 | 192.168.127.4 |
| G0/1 | 172.168.1.1 |
| **SW1** | 交换机 | VLAN1 | 192.168.127.101 |
| **sw2** | 交换机 | VLAN2 | 192.168.127.102 |
| **f38s1** | 服务器 | ens160 | 192.168.127.10 |
| **u22s1** | 服务器 | ens33 | 192.168.127.20 |
| **u22s2** | 服务器 | ens33 | 192.168.127.21 |
| **PC1** | VPCS | PC1 | 192.168.127.135 |
| **GW** | 网关 | VMnet8 | 192.168.127.2 |
| **DHCP** | DHCP 服务器 | 不适用 | 192.168.127.254 |
| **主机 PC - Lo0** | 管理 | Ms Loopback0 | 7.7.7.1 |
| **主机 PC – VMnet8** | VMnet8 | VMnet8 | 192.168.127.1 |
| **主机 PC – 以太网** | 主机 PC 物理连接 | 以太网 | 192.168.0.1（更新为你的网络） |

![](img/563130_2_En_2_Fig1_HTML.jpg)

网络拓扑图。主机 PC Windows 11 下的 VMware 虚拟化网络主要包括互联网、以太网、VMnet 8、GW 和 VMnet 8 网络 192.168.127.0/24，该网络连接了路由器、交换机和 PC。

图 2-1

pynetauto-lab，主要逻辑拓扑

## Python 网络自动化：网络工程师的接口

本书精心设计，旨在模拟物理设备实验室，提供逼真的体验，无需实际硬件，无需担心各种连接器类型，也无需担心高昂的电费账单。当前在 Windows PC 上的实验设置支持在三种不同的操作系统上进行编码：用于主机 PC 的 Windows 11、Fedora 38 和 Ubuntu 22.04 LTS Linux 服务器。此外，你可以选择导入 GNS3 设备支持的任何操作系统，如运行 Ubuntu 20 Server 的 `NetworkAutomation-1` 服务器所示。使用当前设置，你可以灵活地在 VMware Workstation 上添加各种类型的虚拟机，并在 GNS3 上添加设备。在第一部分书籍的第 2 章中，介绍了 Windows 操作系统上的 Python 3。随后的章节（第一部分第 4、5 和 6 章）主要集中在通过 Linux 命令行界面 (CLI) 进行的练习。通常，公司很少在生产环境中将 Python 安装在 Windows 服务器上；相反，绝大多数 Python 应用程序运行在安全可靠的 Linux 服务器上。尽管微软推出了适用于 Linux 的 Windows 子系统 (WSL)，这是一个在 Windows 上运行 Linux 系统进行学习的非常实用的工具，但可能不适用于企业级生产环境。

现代网络自动化的兴起旨在通过使少数工程师能够使用应用程序编程接口 (API) 处理更多工作负载，并减少对打开 CLI 控制台、Telnet 或 SSH 终端窗口的依赖，从而简化网络工程任务。虽然图形用户界面 (GUI) 在过去十年中占据主导地位，但正在发生从 GUI 到 API 的显著转变。在未来十年，API 有可能取代 GUI 成为网络工程师青睐的接口。正在进行的向 API 使用的转变表明，最终所有网络工程师都需要适应使用 API，远离 GUI。



工程师们目前正处于一个过渡阶段。他们面临的一大挑战是，并非所有企业级供应商的设备都提供强大的工作 API。有时，为了确保设备安全，甚至可能不提供或启用 API。然而，这一局面正在迅速改变，预计不久之后，由于市场需求，所有企业网络设备都将需要支持全面的 API 功能。但业内人士预计，传统的网络设备访问和管理方式在未来许多年内仍将与之共存。尽管你主要使用键盘输入来编写 Python 代码和调用 API 库，但除非你专门从事 API 开发，否则你可能无法完全理解每个 API 的内部工作原理。**网络自动化本质上反映了资深网络工程师解决问题的思路**。例如，红帽的 Ansible 等工具依赖于无代理的 SSH 连接，而非 API。在此背景下，API 的作用是为机器间的交互重新诠释这种模式，使其无需依赖键盘和屏幕即可运行。此外，即使使用了 API，代码仍需由开发者或像你这样聪明的网络工程师进行验证。请记住，所有应用程序都必须在某种计算系统上运行。它可以是 Windows、Linux，或是 Amazon Lambda、Azure Functions、Google Cloud Functions 等无服务器应用，以及介于两者之间的所有平台——它们都必须在计算机上运行。此外，即使使用了 API，代码仍需由开发者或像你这样敏锐的网络工程师进行验证。需要强调的是，所有应用程序都必须在计算系统上运行，无论是 Windows、Linux，还是在 Amazon Lambda、Azure Functions、Google Cloud Functions 等无服务器平台上运行的应用，或是其他众多平台。归根结底，这些应用都需要一个计算环境才能运行。

随着计算领域的接口和方法论不断演进，在计算机上运行代码这一核心始终是计算操作的基本方面。虽然代码编写 AI 和 ChatGPT 等系统有可能取代工程师和开发者，但这种转变远非完美无缺。将企业网络完全托付给 AI 机器人，距离成为万无一失的解决方案还有很长的路要走，尤其是在重大故障后的故障事后报告（PIR）会议中，常常会出现相互推卸责任的情况。

如果 AI 生成、测试并实施了影响网络变更的代码，那么中断的责任归属就会变得复杂。法律方面的考量表明，仍然需要人类网络工程师来确保系统稳定性并承担事故责任。在 ICT 行业，造成重大中断并导致应用服务丢失可能会带来严重后果。想象一下，在主要机场、信用卡公司或银行等关键环境中，一个变更引发了重大网络故障。有些人就曾因此面临严厉的后果。个人责任至关重要，被追究责任的人可能会因为这些事件面临重大后果。我甚至认识几个因此被迫离职的人。

然而，像追究人类责任那样追究 AI 的责任，目前还不现实。在复杂的企业网络故障场景中，尤其是涉及关键基础设施时，关于 AI 的伦理和责任考量仍是持续讨论和发展的主题。因此，网络工程师的工作很可能会继续下去，因为所有岗位很快被 AI 取代的可能性不大。网络工程的具体工作内容可能会改变，职位名称可能会演变，例如站点可靠性工程师（SRE）、网络自动化工程师和网络 DevOps 工程师，工程师的类型也可能会多样化，但市场将需要更多精通传统和现代网络技术交互方法的混合型工程师。

本章致力于编写 Python Telnet 脚本，用于与实验室中的网络设备进行通信。尽管在企业网络设备管理中 API 的使用日益增多，但许多老旧和较新的设备仍然缺乏 API 支持。这种缺失需要通过 Telnet 或 SSH 进行远程连接。虽然 GUI 是一种替代方案，但许多网络供应商在将所有平台功能集成到可视化、可点击的菜单方面仍有很大的改进空间。过去几年中，API 工具的普及导致 GUI 的使用率逐渐下降。因此，许多有能力的网络工程师仍然坚持使用命令行界面（CLI）。有些人甚至坚定地拥护 CLI 并热情地为其辩护。然而，我建议不要完全依赖命令行，而是倡导逐步开发脚本来与路由器和交换机交互。Python 凭借其对 Telnet 和 SSH 库的支持，仍然是网络自动化中的关键工具。Python 代码的基础技能是持久的，而访问方式和库则在不断演进。

在高度安全的客户端环境中，核心网络和系统设备的管理被限制在称为**跳板机**的指定服务器上。这些跳板机可以基于 Windows 或 Linux 操作系统。`pynetauto-lab`中的 GNS3 拓扑模拟了这种特定设置。要管理网络中的设备，你需要在你的主机 PC 上使用 PuTTY 通过 SSH 连接到`u22s1`服务器，该服务器同时充当 Python 服务器和跳板机。

网络中的`f38s1`服务器提供基本的 IP 服务，各种实验场景都将依赖于此。在本章中，Python 脚本可以使用 Windows Notepad++（或 Microsoft VS Code）编写，或者通过 SSH 会话直接输入到`u22s1`服务器的文本编辑器中。对于打字熟练的人来说，Python 脚本也可以直接输入到 Ubuntu 服务器中。不过，如果愿意，先在 Windows 记事本、Notepad++或任何其他 IDE 文本编辑器中编写脚本，然后再粘贴到`u22s1`服务器中，也是一种可接受的方法。

提示

虽然我鼓励你逐行输入代码以获得真实的编码体验，但如果你需要节省时间并加快学习进度，也可以使用复制粘贴的方法在你的环境中运行代码。本书中使用的所有 Python 代码（脚本）都可以通过作者或出版社的 GitHub 仓库获取。

作者的 GitHub：[`https://github.com/pynetauto/apress_pynetauto_ed2.0/tree/main/source_codes/Part2`](https://github.com/pynetauto/apress_pynetauto_ed2.0/tree/main/source_codes/Part2)

Apress 的 GitHub：[`https://github.com/Apress`](https://github.com/Apress)

下一节将启动图 2-2 所示实验室特定拓扑中的所有设备，并深入探讨编写 Python 代码。它将探索 Telnet Python 脚本如何与 Cisco 路由器和交换机进行交互。



## Telnet 实验 1：在 Python 解释器上通过交互式 Telnet 会话连接 Cisco 设备

在本实验中，你需要启动 `u22s1` Linux 服务器（192.168.127.20）、`SW1`（192.168.127.101）和 `R2`（192.168.127.3）。同时，启动 IOS 路由器 `R1`（192.168.127.133），随后检查 OSPF 邻居关系，并对 `R2` 的两个新环回接口执行 ICMP 测试。如前所述，你只需为每个实验启动所需的设备。图 2-2 突出显示了 Telnet 实验 1 中已启动并正在使用的设备。

![](img/563130_2_En_2_Fig2_HTML.jpg)

Telnet 实验设置的网络拓扑图。图中包含多种设备，包括路由器 R1、R2、R3，交换机 Switch 1、SW1，PC 主机 PC、VPCS，以及运行 Fedora 和 Ubuntu 的服务器。

图 2-2

Telnet 实验 1，已启动的设备

图 2-2 仅供首次参考，在后续实验中，你将参考“使用中的设备”拓扑图（见图 2-3）。如果你使用其他子网连接到 NAT（VMnetwork8），你的 IP 地址将与本书不同，你需要相应地替换 IP 地址。

![](img/563130_2_En_2_Fig3_HTML.jpg)

标记为 VMware 虚拟化网络的网络图。图中包含一台标记为 u22s1 的服务器、两台标记为 R1 和 R2 的路由器，以及一台标记为 SW1 的交换机。图中展示了它们的 IP 地址和接口。

图 2-3

Telnet 实验 1，使用中的设备

你将创建一个 Telnet 脚本，从 Python 服务器 `u22s1` 执行，连接到 R2 路由器，以实现以下配置变更：

**Telnet 实验 1 目标：**

1.  为 Loopback 0 配置 IP 地址 2.2.2.2/32。
2.  为 Loopback 1 配置 IP 地址 4.4.4.4/32。
3.  在区域 0 中，使用网络 0.0.0.0 和子网掩码 255.255.255.255 实现 OSPF 1。

本实验结束时，R2 的 `running-config` 中必须包含这些配置。此外，你必须复制并修改脚本，以执行配置验证测试，例如 `ping`、`show ip interface brief` 和 `show ip ospf neighbor` 命令，而无需直接登录 R1。



| **#** | **任务** |
| --- | --- |
| ① | 在您的主机上打开 PuTTY，并通过 SSH 登录到 `u22s1` (192.168.127.20) 服务器。如果您被分配了不同的 IP 地址，请使用您的服务器 IP 地址。如果您忘记了分配给 `u22s1` 服务器的 IP 地址，请从 VMware Workstation 打开 Linux 控制台并登录；然后运行 `ip address show` 命令。现在使用您的用户名和密码登录。`login as:` **jdoe**`jdoe@192.168.127.20's password:` ************** |
| ② | 目前，要在 `u22s1` 上运行 Python，您必须发出 `python3` 命令。由于没有安装 Python 2.7，并且 Python 3 是您在此处唯一会使用的版本，您可以使用别名命令将 `python3` 缩短为 `python`。2-1\. 按照此处的说明在 Linux 中使用别名：`jdoe@u22s1:~$` **python --version**`Command 'python' not found, did you mean:``command 'python3' from deb python3``command 'python' from deb python-is-python3``jdoe@u22s1:~$` **python3 --version**`Python 3.10.12``jdoe@u22s1:~$` **users**`jdoe``jdoe@u22s1:~$` **pwd**`/home/jdoe``jdoe@u22s1:~$` **nano /home/jdoe/.bashrc**打开 `/home/user/` 目录下的 `.bashrc` 文件后，在文件末尾添加一行新内容 `alias python=python3`。添加完一行后，按 Ctrl+X 保存并退出文件。**# alias ADDED by jdoe****alias python=python3** |
|   | 2-2\. 添加别名行后，运行 `source ~/.bashrc` 命令以重新启动用户的 `bashrc`。现在您可以在 `u22s1` 服务器上使用 `python` 或 `python3` 命令来运行 Python 3。`jdoe@u22s1:~$` **source ~/.bashrc**`jdoe@u22s1:~$` **python -V** `# 'python' 后面无需添加 '3'``Python 3.10.12``jdoe@u22s1:~$` **python** `# 现在应该可以工作了``Python 3.10.12 (main, Jun 11 2023, 05:26:28) [GCC 11.4.0] on linux``Type "help", "copyright", "credits" or "license" for more information.``>>> # 使用 'Ctrl+Z' 退出或输入 'exit ()' 并按 Enter` |
| ③ | 如同您在 IOS Telnet 实验中所做的那样，访问 [`https://docs.python.org/3/library/telnetlib.xhtml`](https://docs.python.org/3/library/telnetlib.xhtml) 并向下滚动到页面底部。找到示例 Telnet 代码。您也可以复用第一部分书籍第 10 章中 R1 IOS 实验的旧代码。复制此代码以制作您的第一个 Telnet 脚本。此代码将在整个 Telnet 实验中使用，因此给定的 Python 脚本中对每一行都进行了简短说明。由于您使用的是 Cisco 设备，因此提供了更多与 Cisco Telnet 会话相关的说明。`# Telnet Example: A simple example illustrates the typical use`**import getpass** `# 导入 getpass 模块用于密码输入`**import telnetlib** `# 导入 telnetlib 模块用于 telnet 操作`**HOST = "localhost"** `# 要连接设备的 IP 地址或主机名`**user = input("Enter your remote account: ")** `# 提示用户输入用户 ID`**password = getpass.getpass()** `# 使用 getpass.getpass() 函数安全地输入密码`**tn = telnetlib.Telnet(HOST)** `# 建立 Telnet 连接`**tn.read_until(b"login: ")**  `# 等待直到收到登录提示` |
|   | **tn.write(user.encode('ascii') + b"\n")** `# 输入用户 ID 并将其编码为 ASCII 格式以发送到 telnet 虚拟终端`**if password:****  tn.read_until(b"Password: ")** `# 如果请求密码，则等待密码提示`**  tn.write(password.encode('ascii') + b"\n")** `# 将输入的密码编码为 ASCII 并发送到 telnet 虚拟终端``# 在 telnet 会话中执行操作（例如，发送命令）`**tn.write(b"ls\n")** `# 'ls' 是一个 Linux 命令；可以删除或修改，因为它在 Cisco 设备中不使用`**tn.write(b"exit\n")** `# 发送 'exit' 命令以终止 telnet 虚拟终端`**print(tn.read_all().decode('ascii'))** `# 读取并显示在此会话中运行的命令的输出` |
| ④ | 创建一个名为 `ch2_telnet` 的新目录，更改工作目录，然后使用 `touch` 命令创建第一个 CML Telnet 脚本。我的文件名为 `add_lo_ospf1.py`。`jdoe@u22s1:~$` **mkdir ch2_telnet && cd ch2_telnet**`jdoe@u22s1:~/ch2_telnet$` **pwd**`/home/jdoe/ch2_telnet``jdoe@u22s1:~/ch2_telnet$` **touch add_lo_ospf1.py**`jdoe@u22s1:~/ch2_telnet$` **ls**`add_lo_ospf1.py` |
| ⑤ | 为了加快实验速度，请在 Linux 服务器上使用 nano 文本编辑器。首先，使用 `nano add_lo_ospf1.py` 打开空白的 Python 脚本。然后，通过右键菜单复制并粘贴 Telnet 示例。最后，修改以下源代码中高亮显示的部分：`import getpass``import telnetlib``HOST = "`**192.168.127.3**`"``user = input("Enter your username: ")``password = getpass.getpass()``tn = telnetlib.Telnet(HOST)``tn.read_until(b"`**Username**`: ")``tn.write(user.encode('ascii') + b"\n")``if password:``tn.read_until(b"Password: ")``tn.write(password.encode('ascii') + b"\n")``tn.write(b"`**enable**`\n")`**tn.write(b"cisco123\n")****tn.write(b"conf t\n")****tn.write(b"int loopback 0\n")****tn.write(b"ip add 2.2.2.2 255.255.255.255\n")****tn.write(b"int loopback 1\n")****tn.write(b"ip add 4.4.4.4 255.255.255.255\n")****tn.write(b"router ospf 1\n")****tn.write(b"network 0.0.0.0 255.255.255.255 area 0\n")****tn.write(b"end\n")**`tn.write(b"exit\n")``print(tn.read_all().decode('ascii'))` |
| ⑥ | 在从 `u22s1` 服务器运行第一个脚本之前，请在 GNS3 上打开 R2 控制台并运行 `debug telnet` 命令以监控 R2 控制台上的 Telnet 活动。如果您通过 SSH 连接，则还需要运行 `terminal monitor` 命令以显示调试输出。`R2#`**debug telnet**`Incoming Telnet debugging is on` |
| ⑦ | 在 `u22s1` 上，使用 `python add_lo_ospf1.py` 命令运行您的脚本。当提示输入用户名和密码时，请输入您的路由器用户名和密码。脚本成功运行后，您的屏幕应如图 2-4 所示。`jdoe@u22s1:~/ch2_telnet$` **python add_lo_ospf1.py**`Enter your username:` **jdoe**`Password:` ************![](img/563130_2_En_2_Fig4_HTML.jpg)一个 Python 脚本的截图，内容涉及一系列与网络配置相关的命令。包括转换主机名、处理 IP 地址以及配置 OSPF（开放最短路径优先）路由。图 2-4Telnet 实验 1 - u22s1，执行 add_lo_ospf1.py 脚本 |
| ⑧ | 转到 R2 并检查控制台。您可以看到刚刚发生的 Telnet 活动。您的调试消息应如图 2-5 所示。![](img/563130_2_En_2_Fig5_HTML.jpg)一个 PuTTY 终端的截图，显示了到 Cisco 设备的 Telnet 会话日志。它描绘了时间戳、Telnet 命令以及指示网络接口和协议状态的消息。图 2-5Telnet 实验 1：R2，telnet 调试消息 |
| ⑨ | 在 `u22s1` 服务器上，复制并修改第一个脚本以运行 `show ip interface brief` 命令，并从 `u22s1` 确认更改。我的目标是帮助您逐步摆脱直接登录。当您运行脚本时，您应该能够从您的 Linux Python 服务器确认接口状态（见图 2-6）。`jdoe@u22s1:~/ch2_telnet$` **cp add_lo_ospf1.py sh_ip_int_bri1.py**`jdoe@u22s1:~/ch2_telnet$` **nano sh_ip_int_bri1.py**`jdoe@u22s1:~/ch2_telnet$` **cat sh_ip_int_bri1.py**`import getpass``import telnetlib``HOST = "192.168.127.3"``user = input("Enter your username: ")``password = getpass.getpass()``tn = telnetlib.Telnet(HOST)` |
|   | `tn.read_until(b"Username: ")``tn.write(user.encode('ascii') + b"\n")``if password:``tn.read_until(b"Password: ")``tn.write(password.encode('ascii') + b"\n")`**tn.write(b"show ip interface brief\n")**`tn.write(b"exit\n")``print(tn.read_all().decode('ascii'))``jdoe@u22s1:~/ch2_telnet$` **python sh_ip_int_bri1.py**`Enter your username:` **jdoe**`Password:` ************![](img/563130_2_En_2_Fig6_HTML.jpg)一个计算机终端的截图，显示了一个 Python 脚本，用于输出 Cisco 设备的 show ip interface brief 命令。它列出了网络接口、IP 地址、操作状态和协议状态。图 2-6Telnet 实验 1：u22s1，R2 的 show ip interface brief 输出 |
| ⑩ | 正如您在步骤 8 中看到的，图 2-5 的输出显示了 `*Oct 29 07:35:44.703: %OSPF-5-ADJCHG: Process 1, Nbr 192.168.127.133 on GigabitEthernet0/0 from LOADING to FULL, Loading Done` 消息。此消息包含一个熟悉的 IP 地址 192.168.127.133，即 R1 IOS 路由器的 f0/0 接口 IP 地址。这意味着 R1 和 R2 之间已形成 OSPF 邻居关系，并且它们的路由信息已共享。10-1\. 让我们快速运行 `show ip ospf neighbor` 命令，并让 R1 测试到刚刚在 R2 上创建的两个环回接口（2.2.2.2 和 4.4.4.4）的可达性。这应该能证明我的理论，而无需打开 R1 的控制台或 Telnet/SSH 登录。换句话说，编写另一个 Python Telnet 脚本，从您的 Python 服务器 `u22s1` 运行这些命令。`jdoe@u22s1:~/ch2_telnet$` **ls**`add_lo_ospf1.py  sh_ip_int_bri1.py``jdoe@u22s1:~/ch2_telnet$` **cp sh_ip_int_bri1.py sh_ip_ospf_ping1.py**`jdoe@u22s1:~/ch2_telnet$` **nano sh_ip_ospf_ping1.py**`jdoe@u22s1:~/ch2_telnet$` **cat sh_ip_ospf_ping1.py**`import getpass``import telnetlib``HOST = "`**192.168.127.133**`"``user = input("Enter your username: ")``password = getpass.getpass()``tn = telnetlib.Telnet(HOST)``tn.read_until(b"Username: ")``tn.write(user.encode('ascii') + b"\n")``if password:``tn.read_until(b"Password: ")``tn.write(password.encode('ascii') + b"\n")`**tn.write(b"show ip ospf neighbor\n")****tn.write(b"ping 2.2.2.2\n")****output1 = tn.read_until(b"ms", timeout=10).decode('utf-8')****print(output1)** |
|   | **tn.write(b"ping 4.4.4.4\n")****output2 = tn.read_until(b"ms", timeout=10).decode('utf-8')****print(output2)****tn.write(b"exit\n")****tn.close()**10-2\. 修改完 Python 脚本并执行后，您应该会收到如图 2-7 所示的输出。`jdoe@u22s1:~/ch2_telnet$` **python sh_ip_ospf_ping1.py**![](img/563130_2_En_2_Fig7_HTML.jpg)一个计算机终端的截图，显示了一个 Python 脚本，用于输出 Cisco 设备的 show ip ospf neighbor 和 ping 命令。OSPF 邻居列出了 ID、优先级、状态、死亡时间、地址和接口，ping 显示了与 IP 地址 2.2.2.2 和 4.4.4.4 的成功通信。图 2-7Telnet 实验 1 - u22s1，R1 的 show ip ospf neighbor 和 ping 输出 |
| ⑪ | 不要忘记禁用您在 R2 上留下的调试。再次使用复制和修改方法，或修改之前的 Python 脚本，从 Python 服务器 `u22s1` 在 R2 上运行 `undebug all` 命令（见图 2-8）。`jdoe@u22s1:~/ch2_telnet$` **cp sh_ip_int_bri1.py undebug_all.py**`jdoe@u22s1:~/ch2_telnet$` **nano undebug_all.py**`jdoe@u22s1:~/ch2_telnet$` **cat undebug_all.py***[...为简洁起见省略]***tn.write(b"undebug all\n")**`tn.write(b"exit\n")`*[...为简洁起见省略]*`jdoe@u22s1:~/ch2_telnet$` **python undebug_all.py**`Enter your username:` **jdoe**`Password:` ************![](img/563130_2_En_2_Fig8_HTML.jpg)一个计算机终端的截图，显示了一个 Python 脚本，运行 undebug all 命令以禁用标记为 R2 的设备上的调试。图 2-8Telnet 实验 1：u22s1，在 R2 上禁用调试 |



**尽管本书中使用的所有源代码均可在作者的 GitHub 和出版社的官方代码仓库中找到，但仍建议您亲自在电脑前完成这些任务。** 如果您喜欢第一个 Telnet 实验，那么您会更喜欢第二个实验。

## Telnet 实验 2：使用 Python Telnet 模板配置单台交换机

在本实验中，任务是通过 Python Telnet 脚本在 `SW1` 上配置新的 VLAN。首先，启动 `u22s1` Linux 服务器（192.168.127.20）和 `SW1`（192.168.127.101）。为了提高效率，初始脚本 `add_lo_ospf1.py` 将被复制并重命名为 `add_vlans_single.py`（见图 2-9）。

完成本实验后，`SW1` 应按照 Telnet 实验 2 的目标进行配置，并将正确的 VLAN 分配给指定的千兆以太网端口。

![](img/563130_2_En_2_Fig9_HTML.jpg)

一张标注为 VMware 虚拟化网络的网络拓扑图。图中显示两台设备通过网络连接。图中包含一台标注为 u22s1、IP 地址以 .20 结尾的服务器，以及一台连接到 VLAN 1、IP 地址以 .101 结尾的交换机 SW1。

图 2-9

Telnet 实验 2 中使用的设备

**Telnet 实验 2 目标：**

1.  按顺序（2-3-4-5）创建 VLAN 2 至 5，并附带相应的 VLAN 描述：
    *   VLAN 2，`Data_vlan_2`

*   VLAN 3，`Data_vlan_3`

*   VLAN 4，`Voice_vlan_4`

*   VLAN 5，`Wireless_vlan_5`

2.  将千兆以太网端口 1/0 至 1/3 设置为接入交换机端口，并配置为 `Wireless_vlan_5`。

3.  将千兆以太网端口 2/0 至 2/3 配置为交换机端口，分别分配为 `Data_vlan_2`（数据 VLAN）和 `voice_vlan_4`（辅助 VLAN）。

4.  使用 `no shut` 命令激活所有已配置的接口。

让我们重新投入编码——是时候开始编写更多代码了。



| **#** | **任务** |
| --- | --- |
| ① | 通过 SSH 登录到 `u22s1` 服务器（192.168.127.20），并在与第一个实验相同的目录中继续操作。按照以下说明复制第一个 Python 脚本并将其重命名为 `add_vlans_single.py`。`jdoe@u22s1:~/ch2_telnet$` **cp add_lo_ospf1.py add_vlans_single.py**`jdoe@u22s1:~/ch2_telnet$` **nano add_vlans_single.py**`jdoe@u22s1:~/ch2_telnet$` **cat add_vlans_single.py** |
| ② | 使用 nano 文本编辑器打开新创建的 `.py` 文件。按 Ctrl+K 复制/剪切代码行，按 Ctrl+U 粘贴信息。请注意，`SW1` 的 IP 地址是 192.168.127.101。确保将 `HOST` 旁边的 IP 地址更新为此 IP 地址。**import getpass****import telnetlib****HOST = "192.168.127.101"****user = input("Enter your username: ")****password = getpass.getpass()****tn = telnetlib.Telnet(HOST)** |
|   | **tn.read_until(b"Username: ")****tn.write(user.encode('ascii') + b"\n")****if password:****  tn.read_until(b"Password: ")****  tn.write(password.encode('ascii') + b"\n")****# Get into config mode****tn.write(b"conf t\n")****# configure 4 VLANs with VLAN names****tn.write(b"vlan 2\n")****tn.write(b"name Data_vlan_2\n")****tn.write(b"vlan 3\n")****tn.write(b"name Data_vlan_3\n")****tn.write(b"vlan 4\n")****tn.write(b"name Voice_vlan_4\n")****tn.write(b"vlan 5\n")****tn.write(b"name Wireless_vlan_5\n")****tn.write(b"exit\n")**`# configure Gi1/0 - Gi1/3 as access switch ports and assign vlan 5 for wireless APs`**tn.write(b"interface range gi1/0 - 3\n")****tn.write(b"switchport mode access\n")****tn.write(b"switchport access vlan 5\n")****tn.write(b"no shut\n")**`#configure gi2/0 - gi2/3 as access switch ports and assign vlan 2 for data and vlan 4 for voice`**tn.write(b"interface range gi2/0 - 3\n")****tn.write(b"switchport mode access \n")****tn.write(b"switchport access vlan 2\n")****tn.write(b"switchport voice vlan 4\n")****tn.write(b"no shut\n")****tn.write(b"end\n")****tn.write(b"exit\n")****print(tn.read_all().decode('ascii'))** |
| ③ | 首先，检查从 `u22s1` 服务器到 IP 地址为 192.168.127.101 的 `SW1` 的网络连通性。虽然有许多 Python 模块和方法可用于此任务，但让我们保持简单，仅使用两行代码，利用 Python 的 `os` 模块。如果 ping 成功，则继续下一步。`jdoe@u22s1:~/ch2_telnet$` **nano ping_sw1.py**`jdoe@u22s1:~/ch2_telnet$` **cat ping_sw1.py****import os****os.system("ping -c 4 192.168.127.101")**`jdoe@u22s1:~/ch2_telnet$` **python ping_sw1.py**`PING 192.168.127.101 (192.168.127.101) 56(84) bytes of data.``64 bytes from 192.168.127.101: icmp_seq=1 ttl=255 time=28.4 ms`*[...为简洁起见省略]* |
| ④ | 在 `u22s1` 上，对 `SW1` 启用 `debug telnet` 命令，以捕获脚本执行期间的 Telnet 活动。从 `u22s1` 启用调试后，打开 `SW1` 的控制台窗口。首先，复制 `undebug_all.py` 文件，将 `HOST` IP 地址更改为目标地址，并将 `undebug all` 更改为 `debug telnet`。然后运行脚本以启用 Telnet 调试。执行命令后，你的 `u22s1` 屏幕应如图 2-10 所示。`jdoe@u22s1:~/ch2_telnet$` **cp undebug_all.py debug_telnet.py**`jdoe@u22s1:~/ch2_telnet$` **nano debug_telnet.py**`jdoe@u22s1:~/ch2_telnet$` **cat debug_telnet.py***[...为简洁起见省略]*`HOST = "`**192.168.127.101**`"`*[...为简洁起见省略]***tn.write(b"debug telnet\n")****tn.write(b"exit\n")***[...为简洁起见省略]*`jdoe@u22s1:~/ch2_telnet$` **python debug_telnet.py**`Enter your username:` **jdoe**`Password:` ***********![](img/563130_2_En_2_Fig10_HTML.jpg)一张计算机终端截图，显示一段代码片段，描述了使用 Python 的 telnetlib 模块通过 Telnet 连接到远程设备。它启用了 Telnet 会话的调试功能，然后退出了会话。图 2-10Telnet 实验 2，u22s1 – 在 SW1 上启用 debug telnet |
| ⑤ | 你已经检查了连通性并启用了 debug telnet。将 `u22s1` 的 SSH PuTTY 屏幕和 `SW1` 的 GNS3 控制台屏幕并排放置，然后运行 `python add_vlans_single.py` 命令来执行脚本（见图 2-11）。此脚本将添加新的 VLAN，并为指定的交换机端口配置相应的 VLAN。`jdoe@u22s1:~/ch2_telnet$` **python add_vlans_single.py**`Enter your username:` **jdoe**`Password:`************![](img/563130_2_En_2_Fig11_HTML.jpg)一张两个打开的命令提示符窗口的截图，显示文本日志。左侧窗口显示系统配置命令，右侧窗口显示带时间戳的事务日志。图 2-11Telnet 实验 2，u22s1 – 运行 add_vlans_single.py 脚本一旦你输入用户名和密码，你应该会看到 Telnet 消息在 `SW1` 的控制台上滚动显示。而在 `u22s1` 的屏幕上，它将输出已在 `SW1` 上执行的命令。 |
| ⑥ | 检查 `SW1` 控制台窗口中的调试信息时，你应该会看到类似如下的 Telnet 日志消息：`SW1#``*Oct 29 12:45:46.180: Telnet2: 1 1 251 1``*Oct 29 12:45:46.181: TCP2: Telnet sent WILL ECHO (1)``*Oct 29 12:45:46.181: Telnet2: 2 2 251 3``*Oct 29 12:45:46.182: TCP2: Telnet sent WILL SUPPRESS-GA (3)`*[...为简洁起见省略]*`*Oct 29 12:45:51.917: %SYS-5-CONFIG_I: Configured from console by jdoe on vty0 (192.168.127.20)``SW1#` |
| ⑦ | 现在，从 `u22s1` 服务器检查 `SW1` 交换机端口上配置的 VLAN。使用 `show vlan`、`show ip interface brief` 和 `show run` 命令来检查交换机 VLAN 配置的更改以及端口的新 VLAN 分配。你必须从 `u22s1` 执行检查，而不是通过 `SW1` 控制台窗口。7-1\. 你还记得在第一部分书籍的第 11 章中使用的 `show flash` Telnet 脚本吗？在此服务器的 `ch11` 目录中有一个名为 `ch11_r1_cf1.py` 的文件。复制并修改该文件，以便你可以轻松地一次性运行所有命令并显示输出以供查看。`jdoe@u22s1:~/ch2_telnet$` **cp ../ch11/ch11_r1_cf1.py telnet_lab2_check.py**`jdoe@u22s1:~/ch2_telnet$` **cat telnet_lab2_check.py**`jdoe@u22s1:~/ch2_telnet$` **nano telnet_lab2_check.py**`import telnetlib``host, port, username, password = "`**192.168.127.101**`", 23, "jdoe", "cisco123"``tn = telnetlib.Telnet(host, port)` |
|   | `tn.read_until(b"Username: ")``tn.write(username.encode('utf-8') + b"\n")``if password``:``tn.read_until(b"Password: ")``tn.write(password.encode('utf-8') + b"\n")``commands = [`**  "show vlan",****  "show ip interface brief",****  'terminal length 0',**  `# required to capture all 'show run' output`**  "show run"**`]``output = ""``for command in commands:``tn.write(command.encode('utf-8') + b"\n")``tn.write(b"\n")`**  output += tn.read_until(b"^end", timeout=7).decode('utf-8')** `# Adjust the timeout for your environment, increase the time if you are not getting the full output.``print(output)``tn.close()`第一部分书籍的第 9 章介绍了正则表达式，这里使用正则表达式模式 `^end` 来表示行的开头 ^，后跟单词 `end`。根据经验，我知道大多数 Cisco 交换机的 `show run` 命令输出通常以单词 `end` 结尾。你也可以将其替换为其他关键字；例如，`line con 0` 或 `banner exec`。7-2\. 现在从 `u22s1` 运行 `python telnet_lab2_check.py` 命令，并检查 `SW1` 上的 VLAN 和交换机端口更改（见图 2-12）。jdoe@u22s1:~/ch2_telnet$ python telnet_lab2_check.py![](img/563130_2_En_2_Fig12_HTML.jpg)一张计算机终端截图，显示了一个 Python 脚本，用于运行 telnet 实验 2 检查脚本的输出。它列出了网络设备上的 VLAN、其状态以及关联的端口。图 2-12Telnet 实验 2，u22s1 – 运行 telnet_lab2_check.py 脚本 |
|   | 你可以使用 Python 服务器上的 Python 脚本运行 Cisco 的 `show` 命令。本练习的全部目的是让你远离交换机的命令行，并让你更熟悉从服务器编写和运行脚本。 |



您已成功按顺序添加了四个 VLAN，并在各自的 VLAN 中配置了八个交换机端口。接下来，让我们在实验 3 和实验 4 中探索使用`for`循环添加多个随机 VLAN 的方法。

## Telnet 实验 3：使用 for 循环配置随机 VLAN

在之前的实验中，VLAN 2 到 5 是通过多行代码配置的。在本实验中，您将练习使用更简洁的方法——`for`循环——来添加 VLAN。虽然本实验只添加五个随机 VLAN，但`for`循环方法将显著减少所需代码行数并节省时间。

请按照以下步骤，通过 Telnet 在`SW1`上配置随机 VLAN：101、202、303、404 和 505。本实验将使用 `u22s1` Linux 服务器（192.168.127.20）和 `SW1`（192.168.127.101）（见图 2-13）。复制 `add_vlans_single.py` 文件并将其重命名为 `add_vlans_for_loop.py` 用于本实验。完成本练习后，`SW1` 应配置有实验 3 目标中指定的 VLAN。

![](img/563130_2_En_2_Fig13_HTML.jpg)

一个标注为“VMware 虚拟化网络”的网络图。图中显示两个通过网络连接的设备。它描绘了一个标签为 u22s1、IP 地址以 .20 结尾的服务器，以及一个连接到 VLAN 1、IP 地址以 .101 结尾的交换机 SW1。

图 2-13

Telnet 实验 3：使用的设备

**Telnet 实验 3** **目标是在** `SW1` **上配置以下内容：**

*   VLAN 101，`Data_vlan_101`

*   VLAN 202，`Data_vlan_202`

*   VLAN 303，`Voice_vlan_303`

*   VLAN 404，`Wireless_vlan_404`

*   VLAN 505，`Wireless_vlan_505`

提示

![](img/563130_2_En_2_Figb_HTML.jpg)一个带有 Python 标志的钢笔尖图标。**重复的艺术：** 拥抱 for 循环 **以实现高效编程**

在本实验中，重点理解 `for` 循环的功能及其在此场景中的应用。循环专为重复执行相同任务而设计，通过深入研究，您将发挥编程的真正潜力。学习 Python 概念并在工作中有效运用它们以实现目标。祝你好运！

是时候编写更多 Python 代码了。

| **#** | **任务** |
| --- | --- |
| ① | 首先，切换到 `telnet_labs` 目录，使用 `cp` 命令 `copy add_vlans_single.py`，并将其重命名为 `add_vlans_for_loop.py`。命令如下所示：`jdoe@u22s1:~$` **cd ch2_telnet**`jdoe@u22s1:~/ch2_telnet$` **ls add_vlans_***`add_vlans_single.py``jdoe@u22s1:~/ch2_telnet$` **cp add_vlans_single.py add_vlans_for_loop.py**`jdoe@u22s1:~/ch2_telnet$` **nano add_vlans_for_loop.py**`jdoe@u22s1:~/ch2_telnet$` **ls add_vlans_***`add_vlans_for_loop.py  add_vlans_single.py` |
| ② | 将脚本更新为提供的格式。使用 nano 的 Ctrl+K 选项剪切/复制信息，使用 Ctrl+U 粘贴。在整个更新过程中，请密切关注语法和空白字符。每个逗号和空格都很重要，尤其要注意使用所需的四个、八个和十二个空格进行正确的代码块缩进。此外，为了提高代码可读性，请尽可能将代码块嵌套控制在三层以内。 |
|   | **#!/usr/bin/env python3** `# 这是 shebang 行，Python 会忽略它，但 Linux 操作系统会读取它，以确定运行 .py 文件的应用程序版本。``import getpass``import telnetlib``HOST = "`**192.168.127.101**`"``user = input("Enter your username: ")``password = getpass.getpass()``tn = telnetlib.Telnet(HOST)``tn.read_until(b"Username: ")``tn.write(user.encode('ascii') + b"\n")``if password:``tn.read_until(b"Password: ")`    `tn.write(password.encode('ascii') + b"\n")``# 进入配置模式``tn.write(b"conf t\n")``# 使用 for 循环向列表添加 5 个 VLAN`**vlans = [101, 202, 303, 404, 505]** `# 要添加的 VLAN 列表`**for i in vlans:** `# 调用（索引）列表 vlans 中的每个项目`**    command_1 = "vlan " + str(i) + "\n"** `# 拼接第一条命令`**    tn.write(command_1.encode('ascii'))** `# 使用 ASCII 编码发送 command_1`**    command_2 = "name PYTHON_VLAN_" + str(i) + "\n"** `# 拼接第二条命令` |
|   |     **tn.write(command_2.encode('ascii'))**  `# 使用 ASCII 编码发送 command_2``tn.write(b"end\n")``tn.write(b"exit\n")``print(tn.read_all().decode('ascii'))`Telnetlib 的编码和解码过程可能看起来有些复杂。**telnetlib 中的编码** **涉及使用** **.encode('encoding_type')** **方法将字符串转换为适合网络传输的字节**。此过程确保字符串被转换为可以在网络上发送的格式。**另一方面，解码** **则使用** **.decode('encoding_type')** **方法将接收到的字节转换回字符串**。此步骤对于在网络传输后，在 Python 环境中将接收到的数据解释为可读格式至关重要。 |
| ③ | 要执行此脚本，请使用 `python` 或 `python3` 命令。回想一下，您在用户的 `/.bashrc` 文件中添加了一个别名，以便在运行脚本时无需在 `python` 单词末尾附加 `3`。示例如下：`jdoe@u22s1:/ch2_telnet$` **python3 add_vlans_for_loop.py**`或者``jdoe@u22s1:/ch2_telnet$` **python add_vlans_for_loop.py**输入用户名和密码，然后按 Enter 键。脚本显示的输出应与图 2-14 匹配。![](img/563130_2_En_2_Fig14_HTML.jpg)一个命令行界面的截图，其中包含进入配置模式、创建 VLAN、命名 VLAN、退出配置模式、退出会话的命令。图 2-14Telnet 实验 3，u22s1 - add_vlans_for_loop.py 输出 |
| ④ | 在 `SW1` 上运行 `show vlan` 命令，以确认新配置的 VLAN。如果您能在交换机的 VLAN 表中看到新的 VLAN，那么您的 Python 脚本已成功使用 `for` 循环向交换机添加了随机 VLAN。再次使用您的 Python 脚本检查交换机上的 VLAN。`jdoe@u22s1:~/ch2_telnet$` **cp undebug_all.py sh_vlan1.py**`doe@u22s1:~/ch2_telnet$` **nano sh_vlan1.py**`jdoe@u22s1:~/ch2_telnet$` **cat sh_vlan1.py**`import getpass``import telnetlib``HOST = "`**192.168.127.101**`"``user = input("Enter your username: ")``password = getpass.getpass()``tn = telnetlib.Telnet(HOST)``tn.read_until(b"Username: ")``tn.write(user.encode('ascii') + b"\n")` |
|   | `if password:``tn.read_until(b"Password: ")``tn.write(password.encode('ascii') + b"\n")`**tn.write(b"terminal length 0\n")****tn.write(b"show vlan\n")**`tn.write(b"exit\n")``print(tn.read_all().decode('ascii'))``jdoe@u22s1:~/ch2_telnet$` **python sh_vlan1.py**执行此脚本后，您应该会得到如图 2-15 所示的输出。![](img/563130_2_En_2_Fig15_HTML.jpg)一个命令行界面的截图，显示了在 Cisco IOS 设备上执行 show vlan 命令的输出。VLAN ID，VLAN 名称，状态，端口。图 2-15Telnet 实验 3，u22s1 – show vlan 输出 |

现在您已经了解了 `for` 循环和 `while` 循环，下一节将深入探讨如何应用 `while` 循环在另一台交换机上实现相同的结果。



## Telnet 实验 4：使用 while 循环配置随机 VLAN

与实验 3 类似，你将通过 Telnet 在 `sw2` 上重复创建 VLAN 101、202、303、404 和 505。本实验将继续在 `u22s1` 上进行操作，但 `sw2`（192.168.127.102）必须处于开机状态。请记住，`SW1` 应始终保持开机，因为它是 `sw2` 的上联交换机。此外，在最后一个任务中，你将需要它来执行 `for` 循环验证命令。首先，复制 `add_vlans_for_loop.py` 文件，并创建一个名为 `add_vlans_while_loop.py` 的新脚本（见图 2-16）。

![](img/563130_2_En_2_Fig16_HTML.jpg)

一个标注为 VMware 虚拟化网络的网络图。图中展示了通过网络连接的三台设备。它描绘了一台 IP 地址以 .20 结尾、标记为 u22s1 的服务器，以及两台连接到 VLAN 1、IP 地址分别以 .101 和 .102 结尾、标记为 SW1 和 SW2 的交换机。

图 2-16

Telnet 实验 4，使用的设备

在本实验结束时，`sw2` 应配置与 `SW1` 相同的 VLAN 集合，以符合下文列出的目标。

**Telnet 实验 4 目标：在** `sw2` **上配置以下内容，并执行配置变更验证。**

*   VLAN 101，`Data_vlan_101`

*   VLAN 202，`Data_vlan_202`

*   VLAN 303，`Voice_vlan_303`

*   VLAN 404，`Wireless_vlan_404`

*   VLAN 505，`Wireless_vlan_505`

*   使用 `u22s1` 上的 `show vlan` 命令检查 `sw2` 和 `SW1` 上的 VLAN 配置。编写一个脚本，通过 `for` 循环执行命令，同时 Telnet 连接到这两台设备。

是时候深入编写更多代码了。



| **#** | **任务** |
| --- | --- |
| ① | 假设你当前在 `u22s1` 上的 `telnet_labs` 目录中，使用 `cp` 命令复制 `add_vlans_for_loop.py` 并创建 `add_vlans_while_loop.py`。执行以下命令以生成新脚本：`jdoe@u22s1:~/ch2_telnet$` **cp add_vlans_for_loop.py add_vlans_while_loop.py**`jdoe@u22s1:~/ch2_telnet$` **nano add_vlans_while_loop.py** |
| ② | 将你的新脚本修改为如下所示。该脚本演示了一个使用 `while` 循环添加与之前 `for` 循环示例中相同 VLAN 的示例。重点在于理解此脚本中 `while` 循环的工作逻辑，无需过度担心特定登录协议的安全问题。请参考内嵌的解释以获取更多见解。`#!/usr/bin/env python3``import getpass``import telnetlib``HOST = "`**192.168.127.102**`"  # 更新为 sw2 交换机的 IP 地址``user = input("请输入您的用户名: ")``password = getpass.getpass()``tn = telnetlib.Telnet(HOST)``tn.read_until(b"Username: ")``tn.write(user.encode('ascii') + b"\n")` |
|   | `if password:`   `tn.read_until(b"Password: ")`   `tn.write(password.encode('ascii') + b"\n")``# 切换到配置模式``tn.write(b"conf t\n")``# 创建一个包含 5 个 VLAN 的列表，并使用 while 循环在交换机上配置它们`**vlans = [101, 202, 303, 404, 505]**  `# 要添加到列表中的 VLAN`**i = 0**  `# 初始化索引值``# 使用 while 循环发送命令以配置 VLAN`**while i < len(vlans):**  `# 当 'i' 小于 'vlans' 的长度时`   `# 拼接并发送第一条命令以创建 VLAN`   **command_1 = "vlan " + str(vlans[i]) + "\n"**   **tn.write(command_1.encode('ascii'))**  `# 以 ASCII 编码发送 'command_1'`   `# 拼接并发送第二条命令以命名 VLAN`   **command_2 = "name PYTHON_VLAN_" + str(vlans[i]) + "\n"**   **tn.write(command_2.encode('ascii'))  # 以 ASCII 编码发送 'command_2'**   **i += 1**  `# 递增 'i' 以移动到列表中的下一个 VLAN``# 结束配置模式并退出 Telnet 会话``tn.write(b"end\n")``tn.write(b"exit\n")``print(tn.read_all().decode('ascii'))` |
| ③ | 重写你的 `while` 循环脚本后，在运行脚本之前，让我们检查与 `sw2`（192.168.127.102）的连接。这次你将修改之前的 `os` Python ping 脚本，使其发送四个数据包，并通过计算返回的 ping 响应来检查通信的可靠性。输入这些命令或使用复制粘贴方法完成以下 `ping_os_percentage.py` 脚本。`#ping_os_percentage.py`**import os****def get_ping_success_rate(host):****   response = os.system("ping -c 4 " + host)****   return response**  `# 返回 ping 命令的响应`**def calculate_success_rate(response):****return (4 - response) / 4 * 100**  `# 将成功率计算为百分比`**HOST = "192.168.127.102"****ping_response = get_ping_success_rate(HOST)**  `# 通过 ping 检查服务器的响应能力`**if ping_response > 3:****   print("服务器无响应。")****else:****   print("服务器有响应。")****success_rate = calculate_success_rate(ping_response)****print(f"Ping 成功率: {success_rate:.2f}%")**  `# 打印 ping 的成功率`执行此脚本。如果你看到 `服务器有响应` 的消息且成功率为 100%，则此时与 `sw2` 的连接是可靠的。如果你的响应是 `服务器无响应` 并且收到负值，则你的网络可能存在连接问题，或者交换机可能已离线。图 2-17 显示了这两种消息以供参考。![](img/563130_2_En_2_Fig17_HTML.jpg)一张显示 ping 命令结果的计算机终端截图。上方高亮的脚本描绘了不成功的 ping 结果，下方高亮的脚本显示了成功的 ping 结果。图 2-17Telnet 实验 4，ping 响应 |
| ④ | 现在是时候运行你创建 VLAN 的 `while` 循环脚本了。从 `u22s1` 服务器，使用以下命令执行脚本（见图 2-18）。`jdoe@u22s1:~/ch2_telnet$` **python add_vlans_while_loop.py**![](img/563130_2_En_2_Fig18_HTML.jpg)一张命令行界面的截图，显示了进入配置模式、创建 VLAN、命名 VLAN、退出配置模式、退出会话的命令。图 2-18Telnet 实验 4，u22s1 - 执行 add_vlans_while_loop.py |
| ⑤ | 现在复制 `sh_vlan1.py` 并将文件命名为 `sh_vlan2.py`。然后像下面的脚本一样修改它，使其使用 `for` 循环在两个交换机上运行命令。为此，你需要将用户名和密码的收集放在代码的开头，使这些变量成为全局变量。这样，用户名和密码可以被 `for` 循环命令重用。`jdoe@u22s1:~/ch2_telnet$` **cp sh_vlan1.py sh_vlan2.py**`jdoe@u22s1:~/ch2_telnet$` **nano sh_vlan2.py**`jdoe@u22s1:~/ch2_telnet$` **cat sh_vlan2.py**`# sh_vlan2.py`**import getpass**  `# 导入 getpass 用于密码输入`**import telnetlib**  `# 导入 telnetlib 用于 Telnet 连接``# 提示输入凭据`**user = input("请输入您的用户名: ")**  `# 输入用户名`**password = getpass.getpass()**  `# 安全地输入密码` |
|   | `# 主机列表`**hosts = ["192.168.127.102", "192.168.127.101"]**  `# 定义主机`**for host in hosts:**  `# 遍历主机`**   tn = telnetlib.Telnet(host)**  `# 建立 Telnet 连接`   **tn.read_until(b"Username: ")**  `# 读取 'Username' 提示`   **tn.write(user.encode('ascii') + b"\n")**  `# 发送编码后的用户名`**if password:**  `# 检查是否提供了密码`**   tn.read_until(b"Password: ")**  `# 读取 'Password' 提示`   **tn.write(password.encode('ascii') + b"\n")**  `# 发送编码后的密码`**tn.write(b"terminal length 0\n")**  `# 设置终端长度`**tn.write(b"show vlan\n")**  `# 显示 VLAN 详情`**tn.write(b"exit\n")**  `# 退出 Telnet 会话`**output = tn.read_all().decode('ascii')**  `# 读取并解码输出`**print(f"主机 {host} 的输出:\n{output}")**  `# 显示每个主机的输出`执行 Python 脚本。当你得到与图 2-19 相同的输出时，你就完成了 Telnet 实验 4。`jdoe@u22s1:~/ch2_telnet$` **python sh_vlan2.py**`Enter your username:` **jdoe**`Password:` ************![](img/563130_2_En_2_Fig19_HTML.jpg)一张 Python SSH 会话的计算机终端截图。它描绘了网络配置的命令，并列出了 VLAN 名称、状态和关联端口。图 2-19Telnet 实验 4，u22s1 – 执行 sh_vlan2.py |



拓展你的知识

**直到 ping（死亡）将我们分离，阿门**

许多网络工程师常常将更多时间奉献给网络设备和同事，而非家人。思科 TAC（技术支持中心）早期的一项调查显示，已婚 TAC 工程师的离婚率高于其他群体。这幽默地暗示了工程师们与他们的 ping 工具“喜结连理”。

从初级 IT 技术人员到 ICT 行业的顶尖专家，ping 工具都是日常故障排查中不可或缺的实用程序。它意义重大，以至于被认为是网络工程师可能带进坟墓的工具，因为`它在网络工程师的生活中扮演着基础性角色。然而，借助 Python 的强大功能，存在一系列多样化的 ping 工具。这些工具包括内置模块 `os.system()` 和 `subprocess.run()`，它们提供基础及高级的命令执行能力。此外，还有外部 Python 模块，如 ping3、pythonping 和 scapy，每个都提供了一套独特的 ICMP 功能。

探索每种工具都能让我们深入了解其独特特性和方法论。虽然它们都专注于 ICMP 测试，但各自的功能却大相径庭。其中，尽管 scapy 并非 NMAP，但它显著地成为了一款强大且多功能的 Python ICMP 工具，能够进行更广泛的网络交互和操作。这增强了其超越标准 ping 操作的实用性。

```
Ping 方法 1 - os: 在子 shell 中执行命令以进行基本系统操作；适用于像 ping 这样的简单命令执行。
# ping_os_m.py
import os
response = os.system("ping -c 4 192.168.127.102")
print(response)
Ping 方法 2 - subprocess: 提供对子进程的高级控制，允许捕获输入/输出；用于执行外部命令。
# ping_subprocess_m.py
import subprocess
ping_command = ["ping", "-c", "4", "192.168.127.102"]
completed_process = subprocess.run(ping_command, stdout=subprocess.PIPE, stderr=subprocess.PIPE, text=True)
print(completed_process.stdout)
Ping 方法 3 - ping3: 简化 ICMP ping 操作，实现主机可达性检查，并可额外控制参数。
# ping_ping3_m.py
from ping3 import ping
response = ping('192.168.127.102')
print(response)
Ping 方法 4 - pythonping: 提供用于执行 ping 命令的高级接口，提供易于使用的 Pythonic 方法。
"""
ping_pythonping_m.py
以 root 用户身份执行脚本。
首先使用 'su –' 命令登录为 root 用户。
使用 'pip3 install pythonping' 安装 pythonping 模块。
"""
from pythonping import ping
response = ping('192.168.127.102', count=4)
print(response)
print(response.rtt_avg_ms) # 比普通 ping 更多的功能
Ping 方法 5 - scapy: 支持数据包构建、操作和网络扫描，包括 ICMP 回显请求，采用灵活且交互式的方法。
"""
# ping_scapy_m.py
以 root 用户身份执行脚本。
首先使用 'su –' 命令登录为 root 用户。
使用 'pip3 install scapy' 安装 scapy 模块。
比其他工具更强大、更详细的 ping 输出。
"""
from scapy.layers.inet import IP, ICMP
from scapy.sendrecv import sr1
packet = IP(dst="192.168.127.102")/ICMP()
response = sr1(packet, timeout=2)
response.show()
```

多年来，我一直在尝试各种 ICMP 和 NMAP 工具。要深入了解 ICMP 和 NMAP 工具，请访问作者的 WordPress 网站：[`https://italchemy.wordpress.com/`](https://italchemy.wordpress.com/)

## Telnet 实验 5：使用 for ~ in range 循环配置 100 个 VLAN

在本实验中，你将使用 `for ~ in range` 循环方法在 `SW1` (192.168.127.101) 和 `sw2` (192.168.127.102) 交换机上创建 100 个 VLAN。你将使用同一台 Python 服务器 `u22s1` Linux 服务器 (192.168.127.20) 创建脚本。复制 `add_vlans_while_loop.py` 文件并创建一个名为 `add_vlans_for_range.py` 的新脚本。在本实验结束时，`SW1` 和 `sw2` 都应配置好 VLAN 700 到 799。参见图 2-20。

![](img/563130_2_En_2_Fig20_HTML.jpg)

一个标记为 V M ware 虚拟化网络的网络图。它展示了通过网络连接的三台设备。图中描绘了一台标记为 u 2 2 s 1、IP 地址以 dot 20 结尾的服务器，以及两台连接到 VLAN 1、IP 地址分别以 dot 101 和 dot 102 结尾的交换机 S W 1 和 S W 2。

图 2-20

Telnet 实验 5，使用的设备

```
Telnet 实验 5 目标：配置 VLAN 700–799。
VLAN 700–799（即 PYTHON_VLAN_700, PYTHON_VLAN_701..., PYTHON_VLAN_799）
```

准备好再次编码了吗？让我们立即开始吧。



| **#** | **任务** |
| --- | --- |
| ① | 延续上一个实验，复制之前的 `while` 循环脚本，并创建 `add_100_vlans.py` 脚本。`jdoe@u22s1:~/ch2_telnet$` **cp add_vlans_while_loop.py add_100_vlans.py** |
| ② | 这次你将使用单个脚本，通过 `for ~ range` 循环在两台交换机上配置 100 个 VLAN。编写此脚本时，必须格外注意前导空格和代码块。请保持空格和脚本代码块的一致性。修改脚本时，请参考内嵌的说明。使用 `#` 或 `""" """` 添加任意数量的注释。修改完成后，你的 Python 脚本应如下所示。此脚本可供下载，但你应该尝试在 Linux 的 nano 文本编辑器中修改脚本，以熟悉 Linux 上的文本编辑。`jdoe@u22s1:~/ch2_telnet$` **cp add_vlans_while_loop.py add_100_vlans.py**`jdoe@u22s1:~/ch2_telnet$` **nano add_100_vlans.py****#!/usr/bin/env python3.10****import getpass**  `# 导入用于密码输入`**import telnetlib**  `# 导入用于 Telnet 连接`**HOSTS = ["192.168.127.101", "192.168.127.102"]**  `# 交换机 IP 地址列表`**user = input("Enter your username: ")**  `# 提示输入用户名`**password = getpass.getpass()**  `# 安全地提示输入密码`**for HOST in HOSTS:**  `# 遍历交换机 IP`**   print("SWITCH IP : " + HOST)**  `# 打印设备 IP`**   tn = telnetlib.Telnet(HOST)**  `# 建立 Telnet 连接`   **tn.read_until(b"Username: ")**  `# 读取 'Username' 提示符`   **tn.write(user.encode('ascii') + b"\n")**  `# 发送编码后的用户名`**   if password:**  `# 检查密码`**      tn.read_until(b"Password: ")**  `# 读取 'Password' 提示符`      **tn.write(password.encode('ascii') + b"\n")**  `# 发送编码后的密码`**   tn.write(b"conf t\n")**  `# 进入配置模式` |
|   | **   for n in range(700, 800):**  `# 配置 VLAN`**      tn.write(f"vlan {n}\n".encode('utf-8'))**  `# 发送 VLAN 命令`**      tn.write(f"name PYTHON_VLAN_{n}\n".encode('utf-8'))**  `# 发送 VLAN 名称`**   tn.write(b"end\n")**  `# 退出配置模式`**   tn.write(b"exit\n")**  `# 退出 Telnet 会话`   **print(tn.read_all().decode('ascii'))**  `# 打印输出` |
| ③ | 你的 Python 服务器需要与两台交换机 `SW1` 和 `sw2` 建立可靠的网络连接。从 `u22s1` 执行一次快速的 ICMP 测试。`jdoe@u22s1:~/ch2_telnet$` **cp ping_sw1.py ping_sw1_2.py**`jdoe@u22s1:~/ch2_telnet$` **nano ping_sw1_2.py**`jdoe@u22s1:~/ch2_telnet$` **cat ping_sw1_2.py****import os****os.system("ping -c 4 192.168.127.101")****os.system("ping -c 4 192.168.127.102")**`jdoe@u22s1:~/ch2_telnet$` **python ping_sw1_2.py**`PING 192.168.127.101 (192.168.127.101) 56(84) bytes of data.``64 bytes from 192.168.127.101: icmp_seq=1 ttl=255 time=16.1 ms`*[...为简洁起见省略]*`rtt min/avg/max/mdev = 8.310/14.403/23.064/5.765 ms``PING 192.168.127.102 (192.168.127.102) 56(84) bytes of data.``64 bytes from 192.168.127.102: icmp_seq=1 ttl=255 time=17.4 ms`*[...为简洁起见省略]* |
| ④ | 网络连接似乎正常。现在，运行 `add_100_vlans.py` 脚本，向两台交换机添加 100 个 VLAN。此脚本将 Telnet 到第一台交换机添加 100 个 VLAN，然后 Telnet 到第二台交换机再添加 100 个 VLAN。此脚本可能需要几分钟才能完成，请耐心等待。另外，如果你的实验配置像我一样运行在较旧的计算机上，请考虑将数字范围从 100 减少到 10，以加快处理速度。`jdoe@u22s1:~/ch2_telnet$` **python add_100_vlans.py**`Enter your username:` **jdoe**`Password`**: *********`SWITCH IP : 192.168.127.101`*[...为简洁起见省略]*`SW1#conf t``Enter configuration commands, one per line.  End with CNTL/Z.``SW1(config)#vlan 700``SW1(config-vlan)#name PYTHON_VLAN_700``SW1(config-vlan)#vlan 701``SW1(config-vlan)#name PYTHON_VLAN_701`*[...为简洁起见省略]*`SWITCH IP : 192.168.127.102`*[...为简洁起见省略]*`sw2(config-vlan)#vlan 798``sw2(config-vlan)#name PYTHON_VLAN_798``sw2(config-vlan)#vlan 799``sw2(config-vlan)#name PYTHON_VLAN_799``sw2(config-vlan)#end``sw2#exit` |
| ⑤ | 脚本执行完成后，使用上一个实验中的 `sh_vlan2.py` 脚本验证配置更改。你应该会在两台交换机上看到新配置的 VLAN，即 700 到 799。请参考图 2-21。`jdoe@u22s1:~/ch2_telnet$` **python sh_vlan2.py**`Enter your username:` **jdoe**`Password:` ************![](img/563130_2_En_2_Fig21_HTML.jpg)一个计算机终端截图，显示名为 sh_vlan2.py 的 Python 脚本的部分输出。它列出了 VLAN、类型、SAID、MTU、父级、环号、网桥号、STP、网桥模式、trans1 和 trans2。图 2-21Telnet 实验 5，u22s1 – sh_vlan2.py 部分输出 |
| ⑥ | 要从交换机中移除（撤销）这 100 个 VLAN，你只需修改原始脚本中的两行代码。以下示例将复制原始脚本并重命名为 `reverse_100_vlans.py`。打开这个新文件并修改两行代码，如下所示。在 `vlan` 前面添加 `no`，使其变为 `no vlan`。然后，在下一行前面添加 `#` 以忽略该行。`jdoe@u22s1:~/ch2_telnet$` **cp add_100_vlans.py  reverse_100_vlans.py**`jdoe@u22s1:~/ch2_telnet$` **nano reverse_100_vlans.py***[...为简洁起见省略]*`for n in range (700, 800):``tn.write(b"`**no** `vlan " + str(n).encode('UTF-8') + b"\n")`**   #**`tn.write(b"name PYTHON_VLAN_" + str(n).encode('UTF-8') + b"\n")`*[...为简洁起见省略]*`在你的服务器上，运行 python` `reverse_100_vlans.py` `以完全移除这些 VLAN。``jdoe@u22s1:~/ch2_telnet$` **python reverse_100_vlans.py**`Enter your username:` **jdoe**`Password:` ************ |
| ⑦ | 最后，使用 `sh_vlan2.py` 检查 `SW1` 和 `sw2` 上 100 个 VLAN 的删除情况。`jdoe@u22s1:~/ch2_telnet$` **python sh_vlan2.py**`Enter your username:` **jdoe**`Password`**: **********[...为简洁起见省略]* |

现在你已经完成了 Telnet 实验 5。接下来，你将在受管网络设备上配置一个新的用户账户。

## Telnet 实验 6：使用外部文件中的 IP 地址在多台设备上添加一个特权级别 3 的用户

在本实验中，你的任务是在网络中的所有路由器和交换机上设置一个具有受限权限的新用户，这需要图 2-22 中显示的设备处于开机状态。你将创建一个包含 IP 地址的独立文件。此文件将使你的脚本能够逐行顺序读取 IP 地址并配置每台设备。

![](img/563130_2_En_2_Fig22_HTML.jpg)

一个标记为 VMware 虚拟化网络的网络图。它描绘了一台标记为 u22s1 的服务器、三台标记为 R1、R2 和 R3 的路由器，以及两台标记为 SW1 和 SW2 的交换机。显示了 IP 地址和连接。

图 2-22

Telnet 实验 6，使用的设备

新用户应被授予初级网络管理员权限，以运行 `show` 命令。你将为此新用户分配特权级别 3，并允许该用户查看网络设备的运行配置和接口状态。此外，你还需要更改文件模式为可执行，以便无需输入 `python` 或 `python3` 即可运行脚本。

在本实验结束时，你将在每台设备上创建一个本地账户，以便新用户可以运行 `show running-config view full`、`show ip interface brief` 以及其他 `show` 命令。

**Telnet 实验 6** **目标****：在所有五台设备上配置** `junioradmin` **账户。**

*   新用户名：`junioradmin`

*   密码：`cisco321`

*   特权级别：3

*   命令 1：`privilege exec all level 3 show running-config`

*   命令 2：`file privilege 3`

又到了编码时间——开始你的工作吧。


好的，作为一名高级文档工程师和翻译员，我将严格遵循您提供的注意事项和示例格式，将给定的英文文本翻译成中文。


| **#** | **任务** |
| --- | --- |
| ① | 首先，进入你的 GNS3 用户主窗口，并启动所有涉及的设备（如果尚未启动）。本实验必须启动并运行以下设备：`R1`、`R2`、`r3`、`SW1`、`sw2` 和 `u22s1`。 |
| ② | 接下来，进入 `u22s1` Python 服务器，创建一个包含网络设备 IP 地址的文本文件。请确保每个 IP 地址单独占一行，每个不同的地址之间用换行符分隔。按照以下步骤创建并保存 `ip_addresses.txt` 文件。将 `ip_addresses.txt` 文件放在当前目录下。`jdoe@u22s1:~/ch2_telnet$` **touch ip_addresses.txt**`jdoe@u22s1:~/ch2_telnet$` **nano ip_addresses.txt****192.168.127.3** `# R2`**192.168.127.4** `# r3`**192.168.127.101** `# SW1`**192.168.127.102** `# sw2`**192.168.127.133** `# R1` |
| ③ | 为了再次节省时间，你将复用旧脚本来创建新脚本。复制实验 5 中的脚本，并创建一个名为 `add_junioradmin.py` 的新脚本。你需要修改的地方不多，但请仔细更新与实验目标相关的行。`jdoe@u22s1:~/ch2_telnet$` **cp add_100_vlans.py add_junioradmin.py**`jdoe@u22s1:~/ch2_telnet$` **nano add_junioradmin.py**`jdoe@u22s1:~/ch2_telnet$` **cat add_junioradmin.py****#!/usr/bin/env python3.10**  `# Python 脚本的 Shebang，本实验必需！``import getpass  # 导入密码输入模块``import telnetlib  # 导入 Telnet 库`**import time**  `# 导入时间模块``user = input("Enter your username: ")  # 提示输入用户名``password = getpass.getpass()  # 安全地提示输入密码``# 读取 IP 地址文件`**with open("ip_addresses.txt") as file:**  `# 打开文件进行读取`**for ip in file:**  `# 遍历 IP 地址`**   print("Now configuring : " + ip)**  `# 显示正在配置的消息`   **HOST = ip.strip()**  `# 修剪 IP 地址``tn = telnetlib.Telnet(HOST)  # 通过 Telnet 连接到设备``tn.read_until(b"Username: ")  # 读取 'Username' 提示符``tn.write(user.encode('ascii') + b"\n")  # 发送用户名``if password:  # 检查密码是否存在``tn.read_until(b"Password: ")  # 读取 'Password' 提示符``tn.write(password.encode('ascii') + b"\n")  # 发送密码`**time.sleep(1)**  `# 引入 1 秒延迟``# 配置具有权限的新用户`**tn.write(b"conf t\n")**  `# 进入配置模式`**tn.write(b"username junioradmin privilege 3 password cisco321\n")**  `# 创建新用户` |
|   | **tn.write(b"privilege exec all level 3 show running-config\n")**  `# 允许 'show running-config'`**print("Added a new privilege 3 user")**  `# 显示完成消息`**tn.write(b"end\n")**  `# 退出配置模式`**tn.write(b"exit\n")**  `# 终止 Telnet 会话`**print(tn.read_all().decode('ascii'))**  `# 显示配置输出` |
| ④ | 现在，通过结合 `os` 的 ping 方法，但使用 open 方法从 `ip_addresses.txt` 文件中读取 IP 地址，创建一个新的 ping Python 脚本。脚本完成后，应类似于以下代码。`doe@u22s1:~/ch2_telnet$` **nano ping_read_ips.py**`doe@u22s1:~/ch2_telnet$` **cat ping_read_ips.py****import os**  `# 导入 os 模块`**with open("ip_addresses.txt", "r") as file:**  `# 打开并读取 'ip_addresses.txt' 文件`**   for line in file:**  `# 循环遍历文件中的每一行`**      ip_address = line.split()[0]**  `# 从行中提取 IP 地址`**# 对每个 IP 地址执行 ping 命令**`**      response = os.system(f"ping -c 4 {ip_address}")**`**# 检查并打印 ping 结果**`**      if response == 0:**  `# 检查 ping 是否成功`**         print(f"Ping to {ip_address} successful.")**  `# 打印 ping 成功`**      else:****         print(f"Ping to {ip_address} unsuccessful.")**  `# 打印 ping 失败`当你执行 Python 代码时，它会从文本文件中读取每个 IP 地址并 ping 每个 IP。如果你的 ping 脚本工作正常，输出应类似于图 2-23。![](img/563130_2_En_2_Fig23_HTML.jpg)一个终端窗口的截图，显示了 Telnet 实验 6 中的 Python 脚本 ping_read_ips.py 的输出。输出显示了针对 IP 地址的 ping 命令，包括字节、时间和序列详细信息。图 2-23Telnet 实验 6，u22s1 – ping_read_ips.py 执行输出 |
| ⑤ | 或者，如果你不想使用脚本，而是想从 `u22s1` 使用单个 Linux 命令检查连通性，那么可以使用 `fping`。首先，在运行命令之前在服务器上安装它。如果你看到 `... is alive`，则表示该 IP 地址可达。`jdoe@u22s1:~/ch2_telnet$` **fping 192.168.127.3 192.168.127.4 192.168.127.101 192.168.127.102 192.168.127.133**`Command 'fping' not found, but can be installed with:``sudo apt install fping``jdoe@u22s1:~/ch2_telnet$` **sudo apt install fping**`[sudo] password for jdoe:` ****************`[...为简洁起见省略]*`jdoe@u22s1:~/ch2_telnet$` **fping 192.168.127.3 192.168.127.4 192.168.127.101 192.168.127.102 192.168.127.133** |
|   | `192.168.127.3 is alive``192.168.127.4 is alive``192.168.127.133 is alive``192.168.127.101 is alive``192.168.127.102 is alive` |
| ⑥ | 6-1\. 你已经在脚本开头包含了 `#!/usr/bin/env python3.10`。这一行告知 Linux 系统该应用程序需要 Python 3 才能运行。最初，脚本是不可执行的，正如列出文件时所看到的：`jdoe@u22s1:~/ch2_telnet$` **ls -l add_junioradmin.py**`-rw-rw-r-- 1 jdoe jdoe 789 Oct 31 02:02 add_junioradmin.py`要执行脚本而不使用 python 命令，你需要使用 `chmod +x` 命令修改文件的模式：注意文件颜色的变化。`jdoe@u22s1:~/ch2_telnet$` **chmod +x add_junioradmin.py**`jdoe@u22s1:~/ch2_telnet$` **ls -l add_junioradmin.py**`-rwxrwxr-x 1 jdoe jdoe 789 Oct 31 02:02 add_junioradmin.py`6-2\. 如果你的目标是简化脚本执行，使其仅使用脚本名称，你可以将以下 `PATH` 变量添加到你的 Linux 服务器。此命令在你登录期间提供基于会话的临时功能。有一些方法可以永久设置此变量，但这将在稍后介绍。在此阶段，你的 Python 脚本可以仅使用脚本名称运行。如果你想稍后恢复运行脚本，请按 Ctrl+Z 暂停并退出。`jdoe@u22s1:~/ch2_telnet$` **PATH="$(pwd):$PATH"**`jdoe@u22s1:~/ch2_telnet$` **add_junioradmin.py**`Enter your username: ^Z # 按 Ctrl+Z``[2]+  Stopped                 add_junioradmin.py`6-3\. 为了更精简和永久地执行，你可以将包含脚本的目录添加到 Linux 服务器的 `PATH` 变量中。为此： |
|   | 6-3a. 找到并编辑用户的配置文件（例如，Ubuntu 22 Server 的 `~/.bashrc`）。此配置文件的位置可能因不同的 Linux 发行版而异。6-3b. 将以下行追加到文件末尾：**export PATH="/home/jdoe/ch2_telnet:$PATH"**6-3c. 使用以下命令应用更改：`jdoe@u22s1:~/ch2_telnet$` **source ~/.bashrc**之后，你可以注销 SSH 连接并重新连接。进入 `/home/jdoe/ch2_telnet` 目录后，执行 `add_junioradmin.py`。它应该可以运行，而无需在脚本前加上 `python` 或 `./`。 |
| ⑦ | 假设你所有的设备在网络中都是可达的，现在仅使用脚本名称 `add_junioradmin.py` 来运行脚本。该脚本会将 junior admin 添加到所有五台设备，如下所示：`jdoe@u22s1:~/ch2_telnet$` **add_junioradmin.py**`Enter your username:` **jdoe**`Password`**:**********当你的 junior 用户创建脚本运行时，它应该会在所有五台设备（三台路由器和两台交换机）上配置新账户。想象一下，如果你需要在数百台设备上更新本地用户名或密码。现在你就能理解此类工具的一个很好的用例了（见图 2-24）。![](img/563130_2_En_2_Fig24_HTML.jpg)一个终端窗口的截图，描绘了 Telnet 实验 6 中的 Telnet 会话，其中执行了 add_junioradmin.py 命令，具有权限级别 3 和关联的 IP 地址。输出示例描绘了一次成功的执行。图 2-24Telnet 实验 6，u22s1 - add_junioradmin.py 输出示例 |
| ⑧ | 在 `u22s1` 上，编写另一个脚本 `check_junioradmin.py`，用于从 `ip_addresses.txt` 文件读取 IP 地址并验证用户的配置。使用 `show run &#124; in username junioradmin` 和 `show run &#124; in level 3` 命令。`jdoe@u22s1:~/ch2_telnet$` **nano check_junioradmin.py**`#!/usr/bin/env python3.10``import getpass``import telnetlib``import time``user = input("Enter your username: ")``password = getpass.getpass()` |
|   | `with open("ip_addresses.txt") as file:``for ip in file:`**      print("-"*79)** `# 分隔输出，提高可读性``print(f"Now checking : {ip}")``HOST = ip.strip()``tn = telnetlib.Telnet(HOST)``tn.read_until(b"Username: ")``tn.write(user.encode('ascii') + b"\n")``if password:``tn.read_until(b"Password: ")``tn.write(password.encode('ascii') + b"\n")`**      tn.write(b"show run &#124; in username junioradmin\n")** `# show 命令 1`**      tn.write(b"show run &#124; in level 3\n")** `# show 命令 2``tn.write(b"exit\n")``print(tn.read_all().decode('ascii'))`当你的脚本执行完成时，代码的最终输出应类似于图 2-25。![](img/563130_2_En_2_Fig25_HTML.jpg)一个 Telnet 实验 6 中 Telnet 会话的截图。它描绘了 check_junioradmin.py 命令的输出，具有权限级别 3 和关联的 IP 地址。图 2-25Telnet 实验 6，u22s1 – 验证 junioradmin 用户配置 |
| ⑨ | 现在，从你的 Windows 主机 PC 上使用 PuTTY，通过 Telnet 登录到 `SW1`（192.168.127.101），使用用户名 `junioradmin` 和密码 `cisco321`。然后运行 `show ip interface brief` 或 `show running-config view full` 命令。如果你想登录到其他设备，请使用 192.168.127.X，其中 X 是你要 Telnet 的设备的最后一个八位字节。图 2-26 中的示例显示了已登录的用户，并显示了来自主机 PC 的 PuTTY 上 `SW1` 的命令输出。![](img/563130_2_En_2_Fig26_HTML.jpg)一个 PuTTY 终端窗口的截图，其中执行了 show users 命令，显示了用户 ID 和 IP 地址。它列出了接口名称、IP 地址、方法、状态和协议。图 2-26Telnet 实验 6，Windows 主机 PC – 登录并运行 show 命令示例 |



通过利用从外部文件读取的 IP 地址，您已成功在多台设备上创建了初级管理员用户账户。需要注意的是，这些 IP 地址无需连续，可以是不连续的，并且可以从列表或外部文件中获取。只需稍作调整，从这些 Telnet 练习中学到的 Python 概念即可轻松应用于 SSH 实验。

## Telnet 实验 7：将运行配置（或启动配置）备份到本地服务器存储

在本书的最后一个 Telnet 实验中，您将复制并修改之前的 Telnet 脚本，以捕获网络中每台设备的当前运行配置。备份的`running-config`文件将保存在`u22s1`的本地目录中。在本实验中，您将使用`datetime`模块获取时间戳，并将文件名与时间戳结合，以便了解备份的创建时间。您需要确保所有路由器和交换机均已通电，如同实验 6 一样（见图 2-27）。

![](img/563130_2_En_2_Fig27_HTML.jpg)

一个标记为 VMware 虚拟化网络的网络图。图中显示了一台标记为 u22s1 的服务器、三台标记为 R1、R2 和 r3 的路由器，以及两台标记为 SW1 和 SW2 的交换机。图中显示了 IP 地址和连接。

图 2-27

Telnet 实验 7，使用的设备

在本实验结束时，您将在 Python 服务器的本地存储中获得每台设备运行配置的备份，并附带时间戳。

```
Telnet 实验 7 目标：
在 u22s1 上的一个文件夹中备份所有设备的运行配置
```

是时候让编码轮子在本章中最后一次转动了。

| **#** | **任务** |
| --- | --- |
| ① | 再次从复制上一个实验的脚本开始实验。这里给出的文件名是`take_backups.py`，但您不必遵循此命名约定。为此文件提供一个更有意义的名称，以便您能轻松记住。`jdoe@u22s1:~/ch2_telnet$` **cp add_junioradmin.py take_backups.py**`jdoe@u22s1:~/ch2_telnet$` **nano take_backups.py** |
| ② | 现在，在 nano（或 vi）文本编辑器中打开该文件，并根据以下源代码中的高亮部分进行修改：`#!/usr/bin/env python3.10``import getpass  # 导入 getpass 模块``import telnetlib  # 导入 Telnet 库`**from datetime import datetime**  `# 导入 datetime 模块``# 获取当前时间戳`**saved_time = datetime.now().strftime("%Y%m%d_%H%M%S")**`# 输入用户名``user = input("请输入您的用户名: ")``password = getpass.getpass()  # 输入密码``file = open("ip_addresses.txt")  # 打开包含 IP 地址的文件``for ip in file:  # 循环遍历 IP 地址`**   print("备份 " + (ip) + " 的运行配置")**   `HOST = ip.strip()  # 修剪 IP 地址``tn = telnetlib.Telnet(HOST)  # 通过 Telnet 连接到设备``tn.read_until(b"Username: ")  # 等待'Username'提示`   `tn.write(user.encode('ascii') + b"\n")  # 发送用户名``if password:``tn.read_until(b"Password: ")  # 等待'Password'提示``tn.write(password.encode('ascii') + b"\n")  # 发送密码``# 设置终端长度并获取配置`**tn.write(("terminal length 0\n").encode('ascii'))****tn.write(("show clock\n").encode('ascii'))****tn.write(("show running-config\n").encode('ascii'))****tn.write(("exit\n").encode('ascii'))** |
|   | **readoutput = tn.read_all()**  `# 读取输出``# 将输出保存到带有时间戳的文件`**saveoutput = open(str(saved_time) + "_running_config_" + HOST, "wb")****saveoutput.write(readoutput)****saveoutput.close()**  `# 关闭文件` |
| ③ | 再次使用之前的 Linux `fping`命令检查网络连通性。如果任何节点（网络设备）无法访问，您必须首先排查连通性问题。`jdoe@u22s1:~/ch2_telnet$` **fping 192.168.127.3 192.168.127.4 192.168.127.101 192.168.127.102 192.168.127.133**`192.168.127.3 is alive``192.168.127.4 is alive``192.168.127.133 is alive``192.168.127.102 is alive``192.168.127.101 is alive` |
| ④ | 现在，是时候在本章中最后一次运行代码了。从您的`u22s1`服务器运行`take_backup.py`脚本（见图 2-28）。`jdoe@u22s1:~/ch2_telnet$` **python take_backups.py**`Enter your username:` **jdoe**`Password:` ************![](img/563130_2_En_2_Fig28_HTML.jpg)一个终端输出的截图，显示了 take_backups.py 脚本的执行过程。它展示了成功备份来自不同 IP 的用户配置。图 2-28Telnet 实验 7，u22s1 – take_backups.py 输出 |
| ⑤ | 脚本成功执行后，使用`ls -lh 20*`命令检查本地存储的备份文件，这些文件包含所有网络设备的运行配置。这些文件应以年、月、日开头，后跟备份创建的具体时间（见图 2-29）。![](img/563130_2_En_2_Fig29_HTML.jpg)一个终端输出的截图，显示了备份命令的执行以及包含文件大小和权限等详细信息的文件列表。图 2-29Telnet 实验 7，u22s1 – 首次执行后的 ls -lh 20* 输出 |
| ⑥ | 再次执行脚本将导致另外五个文件被保存，这些文件根据各自的时间戳具有不同的名称。此功能确保现有文件得以保留，因为每次脚本运行时都会创建新的备份文件（见图 2-30）。![](img/563130_2_En_2_Fig30_HTML.jpg)一个终端输出的截图，显示了第二次执行备份命令以及包含文件大小和权限等详细信息的文件列表。图 2-30Telnet 实验 7，u22s1 – 第二次执行后的 ls -lh 20* 输出 |
| ⑦ | 通过添加`write memory`或`copy running-config startup-config`命令来增强脚本，以保留配置更改。复制`check_junioradmin.py`文件并稍作修改，以捕获所有五台设备的运行配置。除了粗体和高亮部分外，配置几乎相同。为简单起见，此处使用`write memory`方法。`jdoe@u22s1:~/ch2_telnet$` **cp check_junioradmin.py save_run.py**`jdoe@u22s1:~/ch2_telnet$` **nano save_run.py**`jdoe@u22s1:~/ch2_telnet$` **cat save_run.py***[...为简洁起见省略]*`with open("ip_addresses.txt") as file:``for ip in file:``print("-"*79)`   `print(f"`**正在保存配置于：** `{ip}")``HOST = ip.strip()`*[...为简洁起见省略]*`tn.write(b"`**write memory**`\n")``tn.write(b"exit\n")``print(tn.read_all().decode('ascii'))`执行`save_run.py`文件后，您应该会看到类似于图 2-31 的截图。`jdoe@u22s1:~/ch2_telnet$` **python save_run.py**`Enter your username:` **jdoe**`Password:` ****************![](img/563130_2_En_2_Fig31_HTML.jpg)一个终端输出的截图，显示了 save_run.py 脚本的执行过程。它展示了通过 Telnet 成功压缩和保存网络配置文件。图 2-31Telnet 实验 7，u22s1 – 保存配置脚本输出 |



你在 Linux 服务器上运行的 Python 脚本能够高效地将路由器和交换机的当前运行配置备份到本地目录。虽然备份到 S/FTP 服务器的过程也在“待办事项”清单上，但这将留待后续的 SSH 实验中进行。展望未来，你的下一个挑战将涉及 SSH 实验，使用 `paramiko` 和 `netmiko` 库，并基于你从 Telnet 实验中学到的各种概念进行构建。

虽然 Telnet 在生产环境中已不那么常见，但本章的重点是编写七个简单的 Telnet 应用程序，并体验在实际工作中编写可运行应用程序的感受。这些练习让你亲身体验了 Python 代码如何与实际工作场景直接关联。掌握 Python 概念和编码熟练度至关重要，但一旦掌握了基础知识，超越理论走向应用——将这些技能有效地与现实任务联系起来——才是重中之重。正是这种理论与应用之间的桥梁，真正巩固了你编码经验的价值。

## 总结

本章聚焦于七个基础的 Telnet 实验，旨在借鉴并应用本书第一部分各章节所学的知识。你探索了编写 Telnet 脚本、复制、重写和扩展思路，以及从 Python Linux 服务器执行脚本和配置验证，无需亲自通过控制台或直接 Telnet/SSH 登录设备。在这些实验中，你学会了使用一些新的 Python 模块，例如 `ping` 和 `datetime` 模块。我还介绍了 Linux 的 `fping`，用于通过单个 Linux 命令检查与多个设备的连接。最初，你执行了简单的配置更改，然后过渡到使用 Python 脚本进行更改，充分利用了 `for` 和 `while` 循环以及 `range` 命令的强大功能。此外，你掌握了从外部文件读取 IP 地址的过程，并逐步改进了你的脚本。最终，你使用 Python 的 `telnetlib` 为所有五个网络设备进行了配置备份，并在每个文件名中集成了时间戳。**你已经体验了当前实验环境的稳健性，现在你将系统地学习如何将你的操作和想法编写成代码行。** 展望第 3 章，你将通过 SSH 连接深入探索 Python 网络自动化，继续你的旅程。这次探索将使用 `paramiko` 和 `netmiko` SSH 库，并基于在这些 Telnet 自动化实验中获得的基础理解进行构建。

