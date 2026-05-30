# 11. Cisco IOS、Linux、TFTP 和 Telnet 实验

本章作为第一部分的尾声，为后续内容奠定基础。本章深入探讨了 Cisco IOS 路由器管理的复杂性，利用 Telnet 和 Linux 虚拟机的强大功能进行深度探索。你将通过创建一个新的 GNS3 项目开启旅程，该项目集成了 Linux 虚拟机、Cisco IOS Tcl 脚本、Python telnetlib 脚本和 TFTP 功能，为通过 Tcl 和 Python 脚本高效控制 Cisco 设备搭建舞台。这是为了引导你摆脱命令行，转而编写代码来替代你的任务。在此过程中，我会重新审视 Python PEP 8 风格指南，强调遵循编码标准的重要性，并以一个简单的 Python 列表为例进行说明。本次探索的最终目标是掌握基于脚本向 Cisco IOS 路由器传输文件的技巧，使管理 IOS 配置和上传镜像这一通常复杂的任务变得流程化。当你驾驭这一领域时，你将利用 Python 的 telnetlib 库来管理设备控制和文件传输。此外，你还会通过复制（克隆）GNS3 项目来探索项目复制，确保你的配置和进度完好无损地延续到下一章。总之，本章为使用 Python 脚本控制单个 Cisco 设备提供了全面的基础，涵盖了保存运行配置和上传 IOS 镜像等任务。请注意，其余实用的 Python 网络自动化实验将专门保留在本书的第二部分。

![](img/492721_2_En_11_Figa_HTML.jpg)

一幅插图包含四个方块，编号从 1 到 5。

## Cisco IOS、Linux 虚拟机、TFTP 服务器和 Telnet 实践实验

在第一个实验中，你将把在前几章中构建的 Linux 虚拟机连接到 GNS3 设备。在大多数生产环境中，通常在 Linux 平台上运行 Python，以利用 Linux 在企业环境中提供的众多优势。因此，仅仅知道如何编写 Python 代码，不足以创建能够自动化和简化网络工程师任务的有用应用程序。你需要对整个 IT 生态系统有更深入的理解，并了解不同系统和技术如何在其中和谐共存。你必须愿意走出舒适区，投入个人精力去理解和欣赏 IT 生态系统中的其他技术。

在这个涉及 Cisco IOS 和 Linux 虚拟机的示例中，你将配置一个新的拓扑结构，为下一章做准备。图 11-1 说明了你将设置的拓扑结构。请注意，Fedora 38 和 Ubuntu 22 LTS Linux 服务器已连接到 VMware Workstation 上的 VMnet8，如图所示。在 GNS3 中，我使用代表性图标来表示它们属于 192.168.127.0/24 子网。如果你为 VMnet8 使用了不同的 IP 子网，你的 IP 地址将会不同，在运行实验时你需要考虑到这一差异。

### 第 11 章网络拓扑结构详解

图 11-1 中的拓扑结构依赖于在主机 PC 上运行的 NAT-1 来连接到 VMware Workstation 的 VMnet8。它还充当 DHCP 服务器（192.168.127.254）和网关（192.168.127.2），通过我的家庭网络路由器（192.168.0.1）提供互联网连接。请注意，你家庭网络的 IP 地址可能不同，因此在实验设置过程中你需要考虑到这一点。在第 10 章中，你学习了如何从 Windows 11 主机 PC 访问 GNS3 设备，这是 GNS3 的一个宝贵特性。你将继续利用此功能来方便管理你的实验。主机 PC 的 IP 地址为 7.7.7.1，它充当云，通过 Microsoft 环回接口连接到 7.7.7.0/24 网络上 R1 的 F0/1 接口（7.7.7.2）。你准备好有效应用你在本书前半部分学到的 GNS3 和其他技能了吗？是时候深入实践了！

![](img/492721_2_En_11_Fig1_HTML.jpg)

一张图展示了 l x v m 2 i o s 项目和实验拓扑。运行在主机操作系统上，包括运行在 G N S 3 上和运行在 V M ware Workstation 17 Pro 上。

图 11-1

lxvm2ios 项目，实验拓扑

提示

**通过动手实践优化学习**

准备好踏上激动人心的网络与自动化世界之旅吧！你可以在我的 GitHub 上找到所有需要的源代码，网址如下：第 11 章的 GitHub 源代码。[`https://github.com/pynetauto/apress_pynetauto_ed2.0/tree/main/source_codes/Part1/ch11`](https://github.com/pynetauto/apress_pynetauto_ed2.0/tree/main/source_codes/ch11)

虽然本书是信息和练习的宝库，但它是为职业培训量身定制的。为了最大化你的学习体验，请考虑采用三步法。首先，通读本书以建立坚实的基础。然后，在第二次阅读时，制定一个应对实验和任务的策略。最后，在第三次阅读时，跟随并坚定地完成任务。正如你在前半部分所体验到的，本书提供了多维度的学习体验。

它涵盖了基础路由和交换、Linux、Python 基础、VMware 虚拟化、GNS3、虚拟实验室创建、Windows 和 Linux 实验室集成，以及适合 CCNA 学生的 Python 网络自动化实验。所以，准备好深入网络和自动化的世界，充分利用你的学习之旅吧！

### 创建新的 GNS3 项目：Linux 虚拟机、Cisco IOS Tcl 和 TFTP 实验

首先，你将创建一个新项目，将 Linux 服务器虚拟机连接到 IOS 路由器 R1。该过程与第 10 章中的先前项目类似，但这次，你需要启动 Linux 虚拟机。

| # | 任务 |
| --- | --- |
| ① | 要开始实验，请从 GNS3 主菜单中选择 **文件 ➤ 新建空白项目**，打开一个新的项目窗口。 |
| ② | 为你的新项目命名。本实验使用的新项目名称为 `lxvm2ios`（Linux 虚拟机到 IOS）。你不必遵循此命名约定，可以自由地为项目取一个独特且有意义的名称。请参考图 11-2。![](img/492721_2_En_11_Fig2_HTML.jpg)一张标题为“项目”的截图，突出显示了新建项目选项卡。其中包含名称、位置和打开项目。图 11-2GNS3，创建一个新的 GNS3 项目，lxvm2ios |
| ③ | 按照图 11-3 所示配置 GNS3 拓扑。在设置新拓扑时，使用 GNS3 的“拓扑和服务器摘要”窗口获取更多信息。该窗口概述了每个设备是如何互连的。连接完所有设备后，暂时只启动 R1。你将在后续步骤中启动 PC-1 (VPC)。在 GNS3 拓扑画布上创建和配置拓扑时，请牢记以下连接参考。**对于在** **本地主机服务器** **上运行的设备：**• 在 `your_host_name` 服务器上运行 `NAT-1`（而不是在 GNS3 VM 上）。在我的例子中，主机 PC 名称是 `LP50BC`。你的会不同。NAT1 在 Workstation 中使用 VMnet8。• 在 `your_host_name` 服务器上运行 `cloud-1`（主机-PC），通过 Microsoft 环回适配器连接。为了美观，主机名和图标已被修改。• 放置 `cloud-2` 和 `cloud-3` 图标，作为 Fedora 和 Ubuntu Server 虚拟机的虚拟表示，这些虚拟机已连接到 VMware Workstation 中的 VMnet8。将图标更新为 Linux 工作站图标以获得更好的表示效果。这些服务器图标纯粹用于视觉表示，并通过 VMware Workstation VMnet8 连接。 |
|   | **对于在 GNS3** **VM 服务器** **上运行的设备：**• 在 GNS3 VM 服务器上运行 `Ethernetswitch-1`（交换机 1），它主要用作一个虚拟交换机，以方便多个设备之间的连接。• R1 是一个 Cisco 3745 IOS 路由器。也在 GNS3 VM 服务器上运行此设备。• 在 GNS3 VM 服务器上运行 `PC-1` (VPCS)，提供了一种便捷的方式来测试设备间的通信。这就像在路由器上配置虚拟环回接口一样。![](img/492721_2_En_11_Fig3_HTML.jpg)lxvm2ios 项目 GNS3 拓扑连接示意图。图 11-3lxvm2ios 项目，GNS3 拓扑连接 |
| ④ | 当你将诸如 `NAT1`、`PC1` (VPCS)、`Switch1`、`Host-PC` (`cloud-1`)、`f38s1` (`cloud-2`) 和 `u22s1` (`cloud-3`) 等设备拖放到画布上时，GNS3 会提示你选择合适的服务器，如图 11-4 所示。在 GNS3 网络实验中，为运行设备选择正确的服务器至关重要，因此要特别小心。另外，请注意你的 PC 名称不同，因此你的主机服务器名称将与图 11-4 中显示的不同。![](img/492721_2_En_11_Fig4_HTML.jpg)一张标题为“服务器”的截图，突出显示了以下选项：L P S O B C。图 11-4lxvm2ios 项目，选择正确的 GNS3 服务器 |

| ⑤ | 在配置和运行 GNS3 拓扑时，参考图 11-5 中显示的“拓扑和服务器摘要”窗口。![](img/492721_2_En_11_Fig5_HTML.jpg)一张包含拓扑摘要和服务器摘要的截图。图 11-5`lxvm2ios` 项目，拓扑和服务器摘要窗口 |

| ⑥ | 接下来，转到 VMware Workstation 的主用户窗口，启动你的 Fedora 和 Ubuntu Server 虚拟机。 |

| ⑦ | 在 VMware Workstation 主控制台上，登录到你的 `u22s1` Ubuntu Server 桌面，如图 11-6 所示。你已经从 Linux 章节中配置并知道了该服务器的 IP 地址，但假设你忘记了之前设置的 IP 地址。你的记忆力如何？是的，人类倾向于忘记事情，有时我们不必记住所有事情是一种福气。![](img/492721_2_En_11_Fig6_HTML.jpg)Ubuntu 服务器桌面登录页面截图。图 11-6`u22s1` 服务器桌面登录 |

|   | 登录到 Ubuntu Server 桌面，并使用终端确定服务器的 IP 地址。使用 `ip link` 命令识别网络适配器，以及使用 `ifconfig`、`ifconfig ens33`、`ifconfig enp2s1` 或 `ip address show` 命令检索适配器详细信息，包括 IP 地址。请注意，你的 IP 地址方案可能因虚拟机的子网而异。`jdoe@u22s1:~$` `ip link` `# 使用此命令检查已安装的网络适配器名称` `1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue state UNKNOWN mode DEFAULT group default qlen 1000` `link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00` `2: ens33: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc fq_codel state UP mode DEFAULT group default qlen 1000` `link/ether 00:0c:29:cf:71:3d brd ff:ff:ff:ff:ff:ff` `altname enp2s1` `jdoe@u22s1:~$` `ifconfig ens33` `# 包含适配器名称以打印目标信息` `ens33: flags=4163<UP,BROADCAST,RUNNING,MULTICAST>  mtu 1500` `inet 192.168.127.20  netmask 255.255.255.0  broadcast 192.168.127.255` *[为简洁起见省略]* 我们刚刚验证了 IP 地址 192.168.127.20 先前已分配给 `ens33` 接口。 |

| ⑧ | 这次，我们假设你也忘记了 Fedora 服务器的 IP 地址。要检索 IP 地址，请转到工作站的主控制台，使用你的用户凭据登录 Fedora 服务器 `f38s1`。执行 `ip link` 命令检查已安装的网络适配器。然后，使用 `ip address show`、`ipconfig`、`ip add show ens160`、`ipconfig ens160` 或 `ipconfig enp3s0` 来显示网络接口详细信息，包括分配的 IP 地址。请记住，如果你为 VMnet8 使用了不同的子网，你可能会获得不同的 IP 地址。`[jdoe@f38s1 ~]$` `ip link` `1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue state UNKNOWN mode DEFAULT group default qlen 1000` `link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00` `2: ens160: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc fq_codel state UP mode DEFAULT group default qlen 1000` `link/ether 00:0c:29:05:bc:8c brd ff:ff:ff:ff:ff:ff` `altname enp3s0` `[jdoe@f38s1 ~]$` `ip add show ens160` `2: ens160: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc fq_codel state UP group default qlen 1000` `link/ether 00:0c:29:05:bc:8c brd ff:ff:ff:ff:ff:ff` `altname enp3s0` `inet 192.168.127.10/24 brd 192.168.127.255 scope global noprefixroute ens160` *[为简洁起见省略]* 在我的示例中，`ens160` 接口先前被分配了 IP 地址 192.168.127.10。现在你已经确认了两台服务器的 IP 地址，可以轻松地从 SSH 客户端 SSH 到它们并进行管理。 |

| ⑨ | 现在，在 GNS3 中，确保 R1 已正确开机。双击 R1 图标打开 R1 的控制台，然后配置路由器的初始配置。配置主机名、IP 域名查找、启用密码、特权级别为 15 的本地管理员帐户以及具有 Telnet 访问权限的远程访问接口。然后继续配置 FastEthernet 0/0 接口，使其从 VMnet8 的 DHCP 服务器获取 IP 地址。此外，使用 IP 地址 7.7.7.2 和子网掩码 255.255.255.0 设置接口 FastEthernet 0/1。此接口连接到 Windows 主机 PC 的 Microsoft 环回适配器，并作为你实验的管理平面。`R1#` `conf t` `R1(config)#` `hostname R1` `R1(config)#` `ip domain lookup` `R1(config)#` `enable password Druken1Tiger!` `R1(config)#` `username jdoe privilege 15 password Lion2Roar!` `R1(config)#` `line vty 0 15` `R1(config-line)#` `login local` `R1(config-line)#` `transport input all` `# 允许 Telnet 和 SSH 连接` `R1(config-line)#` `no exec-timeout` `R1(config-line)#` `int f0/0` `R1(config-if)#` `ip address dhcp` `R1(config-if)#` `no shut` `*Mar  1 00:40:28.559: %LINK-3-UPDOWN: Interface FastEthernet0/0, changed state to up` `*Mar  1 00:40:29.559: %LINEPROTO-5-UPDOWN: Line protocol on Interface FastEthernet0/0, changed state to up` `*Mar  1 00:40:36.699: %DHCP-6-ADDRESS_ASSIGN: Interface FastEthernet0/0 assigned DHCP address 192.168.127.134, mask 255.255.255.0, hostname R1` `R1(config-if)#` `do show ip int bri` |

|   | `Interface         IP-Address       OK? Method Status                Protocol`
`FastEthernet0/0   192.168.127.134  YES DHCP   up                    up`
`Serial0/0         unassigned       YES unset  administratively down down`
`FastEthernet0/1   unassigned       YES unset  administratively down down`
*[为简洁起见省略]*
`R1(config-if)#` `int f0/1`
`R1(config-if)#` `ip add 7.7.7.2 255.255.255.0`
`R1(config-if)#` `no shut`
`R1(config-if)#`
`*Mar  1 00:41:59.803: %LINK-3-UPDOWN: Interface FastEthernet0/1, changed state to up`
`*Mar  1 00:42:00.803: %LINEPROTO-5-UPDOWN: Line protocol on Interface FastEthernet0/1, changed state to up`
`R1(config-if)#` `end`
`R1#` `wri`
`192.168.127.134/24` 由 `VMnet8` DHCP 服务器分配给 `R1` 的 `f0/0`，我们为 `R1` 的 `f0/1` 接口分配了静态 IP 地址 `7.7.7.2/24`。 |

| ⑩ | 要检查所有 IP 地址的网络可达性，请从 `R1` 向以下目标发起 ICMP (`ping`) 消息：`7.7.7.1`（主机-PC 的 MS 环回接口）、`192.168.127.2`（`NAT-1` 网关）、`192.168.127.10`（`f38s1`）、`192.168.127.20`（`u22s1`）和 `8.8.8.8`（Google 著名的公共 DNS IP）。如果你从所有这些目标都收到 ICMP 响应，那么你就走对路了。虽然你可以手动逐个 `ping` 每个 IP 地址，但想象一下如果有数百个 IP 需要测试。**为了让这个实验更有趣，并提醒你传统的网络工程师过去是如何解决这个问题的，请在 `R1` 上使用 Tcl 来评估网络连通性。这将让你有机会练习较旧的网络测试方法，然后才能体会到现代方法（如 Python 脚本）的优势。** 有三种使用 Tcl `ping` IP 地址的方法。你可以使用交互式 Tcl shell 来 `ping` IP 地址，但在本例中，你将创建一个 Tcl shell 脚本并将其保存到你的 `flash:` 存储中，以便作为应用程序运行。或者，你也可以将相同的脚本放在 TFTP 服务器上，然后从路由器执行它。你还记得 Cisco 3745 路由器模板的“内存和磁盘”上的 128MB PCMCIA 磁盘 0 分配吗？在进行 Tcl 脚本编写之前，你需要格式化 `R1` 上运行的 128MB 磁盘 0。请按照以下步骤格式化闪存驱动器：
10-1\. 检查 `R1` 闪存存储的健康状况，你会收到一条警告，指出磁盘 0 必须正确格式化，路由器才能使用此存储。
```
R1# show flash:
No files on device
134051840 bytes available (0 bytes used)
*Mar  1 01:15:35.887: %PCMCIAFS-5-DIBERR: PCMCIA disk 0 is formatted from a different router or PC. A format in this router is required before an image can be booted from this device
``` |

|   | 10-2\. 运行 `show file system` 命令检查你的 128MB 闪存卡的详细信息，如下所示。
```
R1# show file system
File Systems:
Size(b)     Free(b)      Type  Flags  Prefixes
-          -    opaque     rw   archive:
-          -    opaque     rw   system:
155640      155186     nvram     rw   nvram:
-          -    opaque     rw   null:
-          -   network     rw   tftp:
*  134051840   134051840      disk     rw   flash:
-          -     flash     rw   slot0:
-          -    opaque     wo   syslog:
```
*[为简洁起见省略]*
10-3\. 运行 `format flash:` 格式化磁盘 0。
```
R1# format flash:
Format operation may take a while. Continue? [confirm] # 按 <Enter>
Format operation will destroy all data in "flash:".  Continue?
[confirm] # 按 <Enter>
Format: Drive communication & 1st Sector Write OK...
```
*[为简洁起见省略]*
10-4\. 再次检查闪存。你现在应该注意到警告消息消失了，128MB 的存储空间已准备好使用。
```
R1# show flash:
No files on device
133918720 bytes available (0 bytes used)
``` |

| ⑪ | 现在，进入更有趣的任务。让我们编写一个名为 `ch11_ping_ips.tcl` 的 Tcl 脚本。你可以为此文件选择不同的名称，但它必须具有 `.tcl` 文件扩展名才能正常运行。请按照以下步骤创建你的 Tcl 脚本：
11-1\. 在 `R1` 的特权模式下，运行 `tclsh` 命令。
```
R1# tclsh
```
11-2\. 进入 Tcl shell 后，你可以使用我 GitHub 上 `ch11` 目录中 `ch11_ping_ips.tcl.txt` 中的 Tcl 脚本。或者，如果你喜欢打字并且打字速度快，也可以手动逐行输入。
```
R1(tcl)# puts [open "flash:ch11_ping_ips.tcl" w+] {
+>(tcl)# 定义要 ping 的 IP 地址列表
+>(tcl)#set ip_addresses {
+>(tcl)#    7.7.7.1
+>(tcl)#    192.168.127.2
+>(tcl)#    192.168.127.10
+>(tcl)#    192.168.127.20
+>(tcl)#    8.8.8.8
+>(tcl)#}
+>(tcl)#
+>(tcl)# 循环遍历 IP 地址并 ping 每一个
+>(tcl)#foreach ip $ip_addresses {
+>(tcl)#    set result [exec "ping $ip repeat 4"]
+>(tcl)#    puts "Pinging $ip..."
+>(tcl)#    puts "$result"
+>(tcl)#    puts "========== pynetauto_ed2 =========="
+>(tcl)#}
+>(tcl)#}
```
11-3\. 使用 `tclquit` 命令保存并关闭脚本。
```
R1(tcl)# tclquit
``` |


|   | 11-4. 作为额外的预防措施，通过运行 `show flash:` 和 `more ch11_ping_ips.tcl` 来验证文件是否存在。这应该会为你提供类似于以下的输出：
```
R1#show flash:
-#- --length-- -----date/time------ path
1          347 Mar 1 2002 01:39:12 +00:00 ch11_ping_ips.tcl
133914624 bytes available (4096 bytes used)
R1#more ch11_ping_ips.tcl
# Define the list of IP addresses to ping
set ip_addresses {
7.7.7.1
192.168.127.2
192.168.127.10
192.168.127.20
8.8.8.8
}
# Loop through the IP addresses and ping each one
foreach ip $ip_addresses {
set result [exec "ping $ip repeat 4"]
puts "Pinging $ip..."
puts "$result"
puts "========== pynetauto_ed2 =========="
}
``` |

| ⑫ | 现在，你可以通过从 R1 执行 Tcl 脚本来享受辛勤工作的成果了。正如你在前一章中学到的，ICMP 通信中到未知目标的初始数据包丢失是一种常见现象。在第一次运行测试时，你会观察到第一个数据包被丢弃，这是预期且正常的 ARP 行为。如果你使用 `tclsh flash:ch11_ping_ips.tcl` 第二次运行该脚本，你应该会得到完美的响应，如图 11-7 所示。
```
R1#tclsh flash:ch11_ping_ips.tcl
```
![](img/492721_2_En_11_Fig7_HTML.jpg)
一张包含闪存输出的截图。图 11-7 闪存输出上的 tcl ping 应用程序 |

| ⑬ | 在第 8 章中，你在 `f38s1` (Fedora) 上安装并配置了一个 TFTP 服务器，用于在你的实验中进行测试。你把这个服务器变成了一个瑞士军刀服务器。让我们 SSH 到该服务器并检查 `f38s1` 上 TFTP 服务的运行状态：
13-1. 通过运行 `sudo systemctl status tftp-server` 命令检查 TFTP 服务器的健康状况。此命令需要 `sudo` 权限，因此在第一个命令中提供密码。
```
[jdoe@f38s1 ~]$ sudo systemctl status tftp-server
[sudo] password for jdoe:
*******************
```
![](img/492721_2_En_11_Fig8_HTML.jpg)
一张包含包含 sudo 权限的 Python 代码的截图。图 11-8f38s1，TFTP 服务器处于非活动（死亡）状态，未运行
13-2. 不幸的是，该服务处于非活动（死亡）状态，如图 11-8 所示。这意味着你的 TFTP 服务器此时无法工作。你可以通过启动服务来快速解决此问题。
```
[jdoe@f38s1 ~]$ sudo systemctl start tftp-server
[jdoe@f38s1 ~]$ sudo systemctl status tftp-server
```
![](img/492721_2_En_11_Fig9_HTML.jpg)
一张包含 Python 程序代码的截图。它显示 TFTP 已启动并处于活动状态。图 11-9f38s1，TFTP 已启动并处于活动（运行）状态 |

|   | 启动服务器后，TFTP 服务状态变为活动（运行），如图 11-9 所示。如果你的 TFTP 服务运行不正常，请在继续下一步之前解决问题。你可以参考第 8 章中的 TFTP 安装指南获取故障排除帮助。 |

| ⑭ | 现在服务器正在运行，回想一下 TFTP 服务器上的文件共享路径是 `/var/lib/tftpboot/`。创建一个 `.tcl` 脚本，其中包含与步骤 ⑪ 和 `ch11_ping_ips.tcl` 文件中相同的代码行。
```
[jdoe@f38s1 ~]$ ls /var/lib/tftpboot/
f38s1_file06.txt  u22s1_file09.txt
[jdoe@f38s1 ~]$ cd /var/lib/tftpboot/
[jdoe@f38s1 tftpboot]$ cat > ch11_ping_ips.tcl
# 使用 cat 工具创建你的 tcl 脚本
# Define the list of IP addresses to ping
set ip_addresses {
7.7.7.1
192.168.127.2
192.168.127.10
192.168.127.20
8.8.8.8
}
# Loop through the IP addresses and ping each one
foreach ip $ip_addresses {
set result [exec "ping $ip repeat 4"]
puts "Pinging $ip..."
puts "$result"
puts "========== pynetauto_ed2 =========="
}
# 按 Ctrl+D 保存内容并退出。
[jdoe@f38s1 tftpboot]$ ll /var/lib/tftpboot/
total 12
-rw-r--r--. 1 jdoe   jdoe   357 Oct 25 17:27 ch11_ping_ips.tcl
-rw-r--r--. 1 jdoe   jdoe    37 Sep 30 10:06 f38s1_file06.txt
-rw-r--r--. 1 nobody nobody  36 Sep 30 10:28 u22s1_file09.txt
``` |

| ⑮ | 如果一切运行顺利，执行以下 `tclsh` 命令从 TFTP 服务器读取文件内容并在 R1 上运行，将产生类似于图 11-10 所示的输出。
```
R1#tclsh tftp://192.168.127.10/ch11_ping_ips.tcl
```
![](img/492721_2_En_11_Fig10_HTML.jpg)
一张说明 TFTP 服务器输出的截图。图 11-10TFTP 服务器输出上的 tcl ping 应用程序 |

|   | 当路由器 R1 执行 `tclsh tftp://192.168.127.10/ch11_ping_ips.tcl` 命令时，它不会将整个 Tcl 脚本文件下载到其内存中。相反，它直接从远程 TFTP 服务器 (192.168.127.10) 读取 Tcl 脚本的内容，并在内存中执行它，而无需将脚本文件本地存储在 R1 上。这是一种从远程源运行 Tcl 脚本的常见方法，无需消耗路由器上的额外存储空间。路由器在执行期间临时获取并解释内存中的脚本。 |

| ⑯ | 现在在 GNS3 上启动 PC-1 (`VPCS`)，打开 PC-1 控制台，并按照此处详述的步骤为 PC-1 端点分配 IP 地址。运行 `ip dhcp` 命令从 VMnet8 DHCP 服务器接收 IP 地址，然后使用 `show ip` 命令检查 PC-1 上的 IP 配置。你应该会看到类似于图 11-11 所示的输出。
```
PC1> ip dhcp
PC1> show ip
```
![](img/492721_2_En_11_Fig11_HTML.jpg)
一张说明 DHCP IP 分配的截图。图 11-11PC1 (VPCS)，DHCP IP 分配 |

|   | PC1 的接口被分配了 IP 地址 192.168.127.135，子网掩码为 /24。提醒一下，`DDORA` 不是儿童卡通角色（爱探险的朵拉）的名字——它代表发现、提供、请求、确认，并表示在服务器和客户端之间通过 DHCP 服务分配 IP 地址过程中使用的通信消息。 |


| ⑰ | 从你的主机 PC 的 Windows 桌面，使用 PuTTY SSH 到 `f38s1`(192.168.127.10) Linux 服务器，并使用 Python `telnetlib` 库执行类似的 ping 测试。在这里，你试图控制路由器 ping 目标，从 Python Linux 服务器控制 R1。请仔细按照以下步骤编写 Python 脚本：
17-1\. 让我们创建一个简化版本的 ping Python 脚本，它只针对单个 IP 地址，例如 7.7.7.1，即 MS 环回 IP 地址。在此版本中，你将主机 IP (R1)、端口、路由器用户名和密码直接硬编码到脚本中。我将此脚本命名为 `ch11_ping_ip.py`，使用单数 `ip` 来描述其特定功能。请注意，在生产环境中不建议在脚本中嵌入和硬编码用户名和密码。但是，为了在此环境中学习和测试，你可以稍微灵活一些。现在按照步骤编写你的脚本。所有脚本都可以在我 GitHub 的 `source_codes` 文件夹中找到。
```
[jdoe@f38s1 ~]$ mkdir ch11 && cd ch11
[jdoe@f38s1 ch11]$ vi ch11_ping_ip.py
[jdoe@f38s1 ch11]$ cat ch11_ping_ip.py
import telnetlib
# Define the router's information
host = "192.168.127.134"  # 替换为你的路由器 IP 地址
port = 23  # 默认 Telnet 端口
username = "jdoe"  # R1 用户名
password = "Lion2Roar!"  # R1 用户密码
# Create a Telnet connection
tn = telnetlib.Telnet(host, port)
# Log in to the router
tn.read_until(b"Username: ")
tn.write(username.encode('utf-8') + b"\n")
if password:
    tn.read_until(b"Password: ")
    tn.write(password.encode('utf-8') + b"\n")
# Send the ping command
tn.write(b"ping 7.7.7.1\n")  # 将 IP 替换为你的目标 IP
tn.write(b"\n")  # 等待显示默认提示符
# Read the ping results
output = tn.read_until(b"ms", timeout=10).decode('utf-8')  # 等待直到收到字符串 "ms"，例如 ... round-trip min/avg/max = 32/38/48 ms
print(output)
# Close the Telnet connection
tn.close()
```
17-2\. 创建 Python 脚本后，使用 `python3 ch11_ping_ip.py` 运行它。你的 PuTTY 窗口中的输出应类似于图 11-12。请注意，输出的最后两个字母是 `ms`，脚本中使用它来检测输出的结束。
![](img/492721_2_En_11_Fig12_HTML.jpg)
一段代码片段说明了到单个目标的 ping 输出。图 11-12 在 `f38s1` 上运行 `ch11_ping_ip.py`，到单个目标的 ping 输出

|   | 17-3\. 在此网络中不存在 IP 地址为 7.7.7.7 的主机，如果你 ping 此 IP 地址，它将在 10 秒后超时，如 Python 脚本中所指定。因此，它不会产生以 `Success rate` 开头的行。仔细比较图 11-13 和 11-14 中的两个输出。
![](img/492721_2_En_11_Fig13_HTML.jpg)
一段代码片段说明了到不存在目标的 ping 输出。图 11-13 在 `f38s1` 上运行 `ch11_ping_ip.py`，到不存在目标的 ping 输出
现在，你将增强单个 ICMP 脚本以 ping 多个目标。你将像在最初的 Telnet 脚本中那样，利用 `getpass` 模块从文件中移除用户名和密码。此外，你将在 Tcl 脚本中使用的现有目标列表中添加 PC-1 的 IP 地址 192.168.127.135。在继续编写新脚本之前，根据你的 IP 地址列表示例理解一个 PEP 8 主题至关重要。这对所有 Python 程序员来说都至关重要。 |

### 拓展你的知识：Python 风格指南 PEP 8：提升代码可读性

在我读过的每一本 Python 书籍中，都一致强调可读性比编写代码本身更重要。这些书将可读性置于首位，并强调遵循诸如 PEP 8 这类风格指南的重要性。在 PEP 8 的指导下，Python 因其对清晰、一致代码的关注而独树一帜。相比之下，C/C++ 等语言更注重性能，而 Java 则通过编码规范强制实现可读性。JavaScript 有多种风格指南，而 Perl 虽然灵活，但可能牺牲一致性。正如 PEP 8 所概述的，Python 对可读性的承诺促进了理解，减少了错误，并增强了开发者之间的协作。

为了简化 Ping 测试并保持代码简洁，你应该将所有 IP 地址整合到一个列表中。这个列表允许你的 Python `for` 循环高效地遍历这些地址。以下是此任务的 Python 列表的样式。虽然这种格式可能适合计算机，但在处理前几个 IP 地址之后，它会严重妨碍人类的可读性。

```
#-----------------------79-字符-----------------------#
ip_addresses = ["7.7.7.1", "192.168.127.2", "192.168.127.10", "192.168.127.20", "192.168.127.135", "8.8.8.8"]
#-----------------------79-字符-----------------------#
```

这正是 Python 的 PEP 8 风格指南发挥作用的地方。我之前在 Python 章节中介绍过这个概念，正如所解释的，PEP 8 是 Python 风格指南，概述了 Python 编程中用于一致性、可读性和可维护性的编码约定。它使你能够以更人性化的方式格式化列表，如下所示。通过遵循 PEP 8 指南，你可以增强代码的可读性和可维护性。

```
#-----------------------79-字符-----------------------#
ip_addresses = [
    "7.7.7.1",
    "192.168.127.2",
    "192.168.127.10",
    "192.168.127.20",
    "192.168.127.135",
    "8.8.8.8"
]
#-----------------------79-字符-----------------------#
```

根据 PEP 8，代码的推荐最大行长度为 79 个字符。然而，PEP 8 允许在某些情况下代码行长度达到 99 个字符，但**通常最好将行长度保持在 79 个字符以内，以提高可读性并与标准终端和控制台显示兼容**。对于文档字符串和注释，推荐的最大行长度为 72 个字符，这些行的限制为 89 个字符。访问官方 Python PEP 8 风格指南网站 ([`https://peps.python.org/pep-0008/`](https://peps.python.org/pep-0008/)) 了解更多详情。

| ⑱ | 以人性化的 PEP 8 风格格式化 IP 地址后，你可以将它们与之前的代码合并，以开发并创建一个新的 ICMP 测试 Python 代码。让我们继续前进，编写新的脚本。18-1\. 在你的 `f38s1` 服务器上，创建一个名为 `ch11_ping_ips.py` 的新 Python 脚本。在名称中使用复数 `ips` 传达了其用于 Ping 多个 IP 地址的目的，确保了清晰的命名约定。`import getpass` `# 用于收集用户名和密码` `import telnetlib` `# 定义路由器的信息` `host = "192.168.127.134"` `# 替换为你的路由器 IP 地址` `port = 23  # 默认 Telnet 端口` `username = input("输入你的用户名: ")` `password = getpass.getpass()` `# 要 Ping 的 IP 地址列表` `ip_addresses = [` `"7.7.7.1",` `"192.168.127.2",` `"192.168.127.10",` `"192.168.127.20",` `"192.168.127.135",` `"8.8.8.8"` `]` `# 创建 Telnet 连接` `tn = telnetlib.Telnet(host, port)` `# 登录路由器` `tn.read_until(b"Username: ")` `tn.write(username.encode('utf-8') + b"\n")` `if password:` `tn.read_until(b"Password: ")` `tn.write(password.encode('utf-8') + b"\n")` |

| --- | --- |

|   | `# 遍历 IP 地址列表并 Ping 每一个` `for ip in ip_addresses:` `tn.write(f"ping {ip}\n".encode('utf-8'))` `tn.write(b"\n")  # 等待显示默认提示符` `output = tn.read_until(b"ms", timeout=10).decode('utf-8')` `print(f"{ip} 的 Ping 结果:\n{output}")` `# 关闭 Telnet 连接` `tn.close()` 18-2\. 在你的 Fedora 服务器上，仔细编写提供的代码并将其保存为名为 `ch11_ping_ips.py` 的文件后，使用 `python3 ch11_ping_ips.py` 命令执行该脚本。成功执行后，你应该会在 PuTTY 屏幕上看到类似于图 11-14 的输出。![](img/492721_2_En_11_Fig14_HTML.jpg)一个代码片段展示了到多个目标的 Ping 输出。图 11-14 在 `f38s1` 上运行 `ch11_ping_ips.py`，到多个目标的 Ping 输出 |

恭喜你完成了这个独具特色的 Cisco IOS ICMP 测试实验。你已经从在 R1 上手动执行 Ping 命令，过渡到使用不同的脚本（通常称为应用程序）。首先，你使用了存储在 R1 闪存中的传统 Cisco IOS Tcl 脚本来发起 Ping。之后，你设置了一个 TFTP 服务器，将脚本存储在上面，并使用远程文件服务器方法进行了 ICMP 测试，尽管 R1 仍然需要触发初始命令来读取文件以完成这些任务。

为了更进一步，你还为单目标和多目标 ICMP 测试开发了 Python 脚本。Tcl 和 Python 方法的一个显著区别在于，Tcl 脚本直接在 R1 上执行，而 Python 脚本则从通过 SSH 连接的 Linux 服务器上运行。这种方法赋予了你更大的控制权和可扩展性，有效地将 Linux 服务器转变为一个熟练的 Python 网络自动化工程师。你在本实验中目睹的，是任务如何被代码行所取代的一个缩影，展示了向人工智能（AI）、机器学习（ML）、大数据、ChatGPT 以及各种 IT 自动化工具作为传统工程任务首选替代方案的逐步过渡。这一趋势始于 21 世纪初 Google 引入站点可靠性工程（SRE）概念，已持续了二十多年，并且仍在不断发展。因此，IT 工程师对工作保障的担忧也日益突出。

### 掌握基于脚本的文件传输到 Cisco IOS 路由器

你将通过一个使用 Cisco 路由器、TFTP 服务器和 Python 服务器的文件上传和下载实验，继续你的 Python 之旅。在本实验中，你将使用 GNS3 的 IOS 路由器 R1 的闪存，从 TFTP 服务器（`f38s1`）上传和下载文件。你将直接在 Ubuntu 服务器 `u22s1` 上编写并运行一个 Python 脚本，以实现以下任务：

*   检查 TFTP 服务在 `f38s1` 上是否正常运行。

*   将 R1 的运行配置备份到 TFTP 服务器。

*   将 IOS 上传到 R1 的闪存以进行快速测试。

在 GNS3 中创建 Cisco 3745 IOS 路由器模板时，你已经为路由器的 PCMCIA disk0 分配了 128MB 空间。你还在之前的实验中格式化了闪存（flash:）并使用了路由器的存储空间。但是，检查路由器闪存的整体健康状况和状态以确保其正常运行是一个好习惯。首先，让我们检查 R1 闪存（disk 0）的健康状况。这里的一个诱惑是 SSH 到 R1 并开始大量使用 `show` 命令，但在本实验的主要部分，你将登录到 Ubuntu 服务器 `u22s1`，并尝试使用 Python 脚本运行命令和执行任务。首先，通过 SSH 连接到 `u22s1`（192.168.127.20）服务器。

| # | 任务 |

| --- | --- |

| ① | 1-1. 创建一个名为 `ch11` 的工作目录，操作方法与上一个实验相同。`jdoe@u22s1:~$` `mkdir ch11 && cd ch11` `jdoe@u22s1:~/ch11$` `pwd` `/home/jdoe/ch11` 1-2. 你已经知道需要运行哪些命令来检查 R1 上 flash: 存储的健康状况。以下是这些命令及其简要说明。• `show file systems` — 显示不同文件系统的信息。• `show flash:` — 提供闪存的相关信息，包括可用空间和 flash: 的内容。• `show version` — 使用 `show version` 命令，作为整体系统信息的一部分来检查闪存。现在是时候编写一个简单的 Python 脚本，通过 Telnet 登录 R1，运行这三个命令，并将输出打印到你的 `u22s1` 的 SSH 会话监视器上。你正在使用 `u22s1` 作为你的化身或傀儡来控制 R1。再次说明，此代码可在我的 GitHub 仓库的 `ch11` 文件夹中找到。`# ch11_r1_cf1.py` `# 此脚本运行 show 命令并将输出打印到你的屏幕。` `import telnetlib` `# 定义路由器的信息。` `# 你注意到有什么不同了吗？将 4 行代码合并为一行。在 Python 中，这被称为“多重赋值”或“元组解包”。遵循 PEP 8 规范，字符数 <79。` `host, port, username, password = "192.168.127.134", 23, "jdoe", "Lion2Roar!"` |

# 创建 Telnet 连接

```python
tn = telnetlib.Telnet(host, port)
```

# 登录路由器

```python
tn.read_until(b"Username: ")
```

检查 "Username: " 的拼写和输入。

```python
tn.write(username.encode('utf-8') + b"\n")
```

```python
if password:
    tn.read_until(b"Password: ")
    tn.write(password.encode('utf-8') + b"\n")
```

# 要运行的命令列表

```python
commands = [
    "show file systems",
    "show flash:",
    'terminal length 0',  # 捕获下一条命令所有输出的前置命令
    "show version"
]
```

# 执行命令并捕获输出

```python
output = ""
for command in commands:
    tn.write(command.encode('utf-8') + b"\n")
    tn.write(b"\n")  # 等待命令完成
    output += tn.read_until(b"0x2102", timeout=3).decode('utf-8')
```

使用 "0x2102" 等待 'show version' 命令的输出结束，但这对于其他命令也同样有效。这对于你的代码正常运行很重要。

```python
print(output)  # 打印合并后的输出
tn.close()  # 关闭 Telnet 连接
```

在你的 Linux 服务器上运行此 Python 代码时，你应该会看到类似于图 11-15 的响应。

```bash
jdoe@u22s1:~/ch11$ python3 ch11_r1_cf1.py
```

*[…为简洁起见省略输出]*

![img/492721_2_En_11_Fig15_HTML.jpg](img/492721_2_En_11_Fig15_HTML.jpg)

展示闪存检查 1 的代码片段。

**图 11-15** u22s1，R1 闪存健康检查 1

---

## 11-3\. 现在复制 `ch11_r1_cf1.py` 文件。

将新文件命名为 `ch11_r1_cf2_save.py`，并添加高亮显示的文件保存代码，将其放在脚本末尾。保持其他所有代码不变，因为它们是一样的。你只需添加高亮显示的代码。

```python
# ch11_r1_cf2_save.py
# 此脚本运行 show 命令，打印输出，并将输出保存到 .txt 文件。
```

*[…为简洁起见省略]*

```python
output += tn.read_until(b"0x2102", timeout=3).decode('utf-8')
```

```python
with open("ch11_r1_cf2_saved.txt", "w") as file:  # 将合并后的输出保存到文件
    file.write(output)
print(output)
tn.close()
```

在你的 Linux 服务器上运行修改后的 Python 代码时，你应该会看到类似于图 11-16 的响应。

```bash
jdoe@u22s1:~/ch11$ python3 ch11_r1_cf2_save.py
```

*[…为简洁起见省略输出]*

```bash
jdoe@u22s1:~/ch11$ ls -lh *saved.txt
```

![img/492721_2_En_11_Fig16_HTML.jpg](img/492721_2_En_11_Fig16_HTML.jpg)

展示闪存健康检查 2 的代码片段。

**图 11-16** u22s1，R1 闪存健康检查 2

---

## 1-4\. 与前面的步骤类似，复制上一个可用的脚本，并创建一个名为 `ch11_r1_cf3_ui_save.py` 的新文件。

重构 Python 代码，以便你可以要求用户输入他们想要在 R1 上运行的命令。这基本上将这个脚本变成了一个用户交互式应用程序，你可以在其中输入单个命令或多个 Cisco IOS 命令，并从你的 Python Linux 服务器运行这些命令。

```bash
jdoe@u22s1:~/ch11$ cp ch11_r1_cf2_save.py ch11_r1_cf3_ui_save.py
jdoe@u22s1:~/ch11$ vi ch11_r1_cf3_ui_save.py
```

### 1-4a. 在代码顶部添加 `import telnetlib`。

```python
# ch11_r1_cf3_ui_save.py
# 交互式运行，接受用户输入的 show 命令，打印输出并将输出保存到文件。
import getpass  # 添加此行以使用 getpass
import telnetlib
```

*[…为简洁起见省略]*

### 1-4b. 删除 `commands` 相关行，并用以下代码替换。

*[…为简洁起见省略]*

```python
# 获取用户输入的要运行的命令
commands = []
while True:
    command = input("输入要运行的命令（或按 Enter 键结束）：")
    if not command:
        break
    commands.append(command)
```

*[…为简洁起见省略]*

### 1-4c. 在“将输出保存到文件”部分，重命名文件以反映代码的更改，如高亮显示。

*[…为简洁起见省略]*

```python
with open("ch11_r1_cf3_ui_saved.txt", "w") as file:
    file.write(output)
```

*[…为简洁起见省略]*

### 1-4d. 当你在 `u22s1` 上运行更新后的 Python 脚本时，系统会提示你输入任何 Cisco IOS 命令。你应该会看到类似于图 11-17 的响应。

```bash
jdoe@u22s1:~/ch11$ python3 ch11_r1_cf3_ui_save.py
jdoe@u22s1:~/ch11$ ls -lh *saved.txt
```

![img/492721_2_En_11_Fig17_HTML.jpg](img/492721_2_En_11_Fig17_HTML.jpg)

展示 R1 闪存健康检查 2 的代码片段。

**图 11-17** u22s1，R1 闪存健康检查 2

---

## ② 2-1\. 现在创建一个新的 Python 脚本，将 R1 的运行配置备份到你的 TFTP 服务器（`f38s1`，192.168.127.10）。

我将文件命名为 `ch11_r1_bk_rcf.py`。`bk_rcf` 部分代表 `backup_running-config`。

```bash
jdoe@u22s1:~/ch11$ vi ch11_r1_bk_rcf.py
```

```python
import getpass
import telnetlib
```

# 定义路由器的信息

```python
HOST = "192.168.127.134"
user = input("输入你的 Telnet 用户名：")
password = getpass.getpass()
```

# 创建 Telnet 连接

```python
tn = telnetlib.Telnet(HOST)
```

# 登录路由器

```python
tn.read_until(b"Username: ")
tn.write(user.encode('ascii') + b"\n")
if password:
    tn.read_until(b"Password: ")
    tn.write(password.encode('ascii') + b"\n")
```

# 启动备份过程

```python
tn.write(b"copy running-config tftp://192.168.127.10/running-config\n")  # copy 命令
tn.write(b"\n")  # 确认 TFTP IP 地址，使用默认 IP
tn.write(b"\n")  # 确认文件名，使用默认名称
```

# 结束 Telnet 会话

```python
tn.write(b"exit\n")
```

# 打印备份过程的结果

```python
print(tn.read_all().decode('ascii'))
```

|   | 2-2\. 这个脚本并非没有缺陷，但它可以正常工作。当你对第一个代码的质量感到满意，并且已经检查了 `192.168.127.10` (`f38s1`) 上 TFTP 服务器的工作状态后，运行该脚本将 R1 的 `running-config` 保存到 TFTP 的根文件夹（见图 11-18）。**你总是可以先让你的应用程序工作起来，然后再进行改进。这在编程中被称为“重构代码”。**`jdoe@u22s1:~/ch11$` **python3 ch11_r1_bk_rcf.py**![](img/492721_2_En_11_Fig18_HTML.jpg)展示备份脚本的代码片段。图 11-18u22s1，运行备份脚本以保存 R1 的运行配置 2-3\. SSH 登录到你的 TFTP 服务器，并检查 R1 的运行配置是否已保存在 `/var/lib/tftpboot` 目录中。图 11-19 显示了备份脚本运行前后 Linux `ls` 命令的输出。如果你能看到 `running-config` 文件已按高亮显示的方式被复制，那么你已经成功将 R1 的运行配置备份到了 TFTP 服务器。这看起来是一个简单的文件操作和任务自动化，但你刚刚避免了在路由器控制台上直接运行此命令。![](img/492721_2_En_11_Fig19_HTML.jpg)展示 TFTP 服务器上 running-config 文件的代码片段。图 11-19f38s1，检查 TFTP 服务器上的 running-config 文件 |

| ③ | 3-1\. 现在你需要将一个 IOS 镜像上传到 GNS3 的 IOS 路由器的闪存中。你已经在之前的实验中格式化了闪存驱动器——如果还没有，请格式化闪存。然后打开 R1 的控制台并按照以下说明操作：`R1#`**show flash**`R1#`**show file system**`R1#`**format flash:**3-2\. 你可以使用 Windows 的 FileZilla 客户端或 WinSCP 来上传任何 IOS 文件或任何用于文件传输测试的文件。在此示例中，你将使用 WinSCP，因此如果你的 Windows 主机 PC 上没有 WinSCP，请从互联网下载并安装。3-3\. 使用 WinSCP 登录你的服务器。当提示接受主机 `ssh-ed` 密钥时，单击“是”按钮。`文件协议：` **SCP**`主机名：` **192.168.127.10（你的 u38s1 IP 地址）**`用户名：` **jdoe（你的 u38s1 用户名）**`密码：` ************（你的 u38s1 密码）**![](img/492721_2_En_11_Fig20_HTML.jpg)标题为“登录”的截图包含以下字段：会话、主机名、用户名。图 11-20WinSCP，连接到 TFTP 服务器（CentOS8.1） |

|   | 3-4\. 登录后，导航到 TFTP 服务器上的 `/var/lib/tftpboot` 目录（Windows 的右侧窗格）。3-5\. 在此示例中，我使用的是旧的 IOS 文件 `c3745-adventerprisek9-mz.124-25d.bin`（37.1MB），该文件之前使用过，可以在我的 `Downloads` 文件夹中找到。你可以直接将此文件拖放到 TFTP 服务器的根目录中，如图 11-21 所示。或者，你也可以使用其他文件，因为我只是演示使用 Python 脚本进行文件上传的过程。![](img/492721_2_En_11_Fig21_HTML.jpg)突出显示 TFTP 服务器根目录的截图。图 11-21 主机 PC，WinSCP，将 IOS 文件复制到 TFTP 服务器 (f38s1) |

|   | 3-6\. 回到你的 Python 服务器 `u22s1`，**复制 `ch11_r1_bk_rcf.py` 文件并将其命名为 `ch11_r1_up_ios.py`**。然后修改 Python 代码，使其看起来像下面的代码。更新部分已高亮显示。你可以从头开始输入脚本，但重用之前的脚本并进行必要的修改会更简单。此外，该脚本可从官方下载站点下载。`jdoe@u22s1:~/ch11$` **cp ch11_r1_bk_rcf.py ch11_r1_up_ios.py**`jdoe@u22s1:~/ch11$` **vi ch11_r1_up_ios.py****import getpass****import telnetlib****HOST = "192.168.127.134"****user = input("输入你的 Telnet 用户名：")****password = getpass.getpass()****tn = telnetlib.Telnet(HOST)****tn.read_until(b"Username: ")****tn.write(user.encode('ascii') + b"\n")****if password:****tn.read_until(b"Password: ")****tn.write(password.encode('ascii') + b"\n")****tn.write(b" copy tftp://192.168.127.10/c3745-adventerprisek9-mz.124-25d.bin flash:c3745-adventerprisek9-mz.124-25d.bin\n")** `# 使用完整的 copy tftp 命令`**tn.write(b"\n")****tn.write(b"exit\n")****print(tn.read_all().decode('ascii'))** |

|   | 3-7\. 运行 Python 代码。应用程序可能看起来像是挂起了，但实际上它正在将文件从 TFTP 服务器传输到 R1 的闪存中。TFTP 是一种慢速协议，传输这个 37.1MB 的文件需要相当长的时间。如果你使用较小的文件，可以加快此过程。在文件上传结束时，你需要使用 Ctrl+Z 或 Ctrl+C 手动退出脚本。你在此实验中仅学习和测试这个概念，因此这种方法是可以接受的。然而，在生产环境中，我们通常不使用 Python 的 `telnetlib`。另外，请注意 `telnetlib` 已被弃用，并计划在 Python 3.13 中移除。如果你想使用这个库，你的 Python 3 版本必须低于 3.13。`jdoe@u22s1:~/ch11$` **python3 ch11_r1_up_ios.py**`输入你的 Telnet 用户名：` **jdoe**`密码：********`3-8\. 运行完前面的脚本后，返回 R1 的控制台。使用 `show users` 命令检查 Telnet 的 vty 会话，并使用 `dir` 或 `show flash:` 命令验证文件传输是否正在进行。图 11-22 显示了已完成的上传文件及其正确的字节大小。![](img/492721_2_En_11_Fig22_HTML.jpg)展示闪存输出的截图。图 11-22R1，show flash: 输出 |

如果你在生产环境中上传最新的 IOS-XE 文件，通过 TFTP 完成上传将耗费数小时，因为新文件的大小可达数百兆字节。TFTP 协议使用 UDP 端口进行文件传输，但无论是在实验室还是生产环境中，它都是一种缓慢的文件传输协议。在生产环境中，进行路由器和交换机升级时，SFTP 或 FTP 始终是首选。你上传文件只是为了通过 Python 3 脚本学习 TFTP 文件传输的概念。不幸的是，在 GNS3 设备上，你无法更新 IOS 并引导至新的 IOS 镜像，因为这不是 GNS3 支持的功能。这是在 GNS3 上使用 IOS 的缺点之一。不过，通过在虚拟机监控程序上使用较新的 Cisco Catalyst c8000v、较旧的 Cisco CSR1000v 或 Cisco Nexus 9000v，你仍然可以模拟实际的 IOS 升级过程，包括引导至新升级的 IOS。

### 复制（克隆）GNS3 项目

为了准备下一章的内容，你需要创建当前项目的一个副本。在运行于 Windows 11 的 VMware Workstation 17 Pro 上，大约有三种方法可以复制 GNS3 项目。第一种方法是使用 GNS3 菜单中的“将项目另存为...”功能。第二种方法涉及将其导出为可移植项目，然后在另一台主机 PC 上重新导入。最后一种方法是使用“导出配置”方法导出设备的配置，并手动克隆你的 GNS3 项目。这些方法按难度递增的顺序列出。

请注意，如果你使用第一种方法，现有实验的配置将被转移到新保存的项目文件夹中。但是，你将丢失设备运行配置的现有配置。推荐克隆 GNS3 项目的方法是使用第三种方法，该方法可以保留你现有的实验状态，并将相同的设置带到新项目中。

最后，但最重要的是，如果你想随时创建 GNS3 项目的完整备份，可以复制 `C:\Users\[你的用户名]\GNS3\project` 中的整个项目文件夹。

因为本书后续内容将不再使用 `lxvm2ios` 项目，所以让我们探讨如何使用复制方法克隆 GNS3 项目。在后面的章节中，你将学习另一种克隆方法。

| # | 任务 |

| --- | --- |

| ① | 确保你在设备上执行的所有工作都已正确保存在 GNS3 中，并且所有节点都已关闭。要使用新项目名称保存现有的 `lxvm2ios` 项目，首先打开 GNS3 的主用户窗口。转到“文件”菜单并选择“将项目另存为”，如图 11-23 所示。![](img/492721_2_En_11_Fig23_HTML.jpg)文件菜单的截图。它突出显示了“将项目另存为”选项。图 11-23 GNS3，“将项目另存为...”菜单 |

| ② | GNS3 项目保存在 `C:\Users\[你的用户名]\GNS3\project` 文件夹中。请注意，我的 GNS3 项目文件夹位置是 `C:\Users\brend\GNS3\projects`。你需要将路径名替换为你的用户名。为第 [12](https://doi.org/10.1007/979-8-8688-0146-4_12) 章重命名你的新项目。如图 11-24 所示，我将此项目命名为 `pynetauto-lab`。此项目将用于后续的实验。![](img/492721_2_En_11_Fig24_HTML.jpg)标题为“项目 1”的截图包含以下字段：名称、位置。图 11-24 GNS3，将现有的 lxvm2ios 项目克隆到 pynetauto-lab |

| ③ | 保存新项目后，立即导航到 GNS3 项目文件夹（`C:\Users\[你的用户名]\GNS3\projects`），并检查原始项目和新项目文件夹的文件大小。原始项目 `lxvm2ios` 的文件夹大小约为 25.6KB，而新项目 `pynetauto-lab` 的文件夹大小为 2.11MB，如图 11-25 所示。![](img/492721_2_En_11_Fig25_HTML.jpg)两张截图展示了原始文件夹和克隆文件夹。图 11-25 GNS3 项目，比较原始文件夹与克隆文件夹的大小 |

|   | 当你打开两个项目文件夹并进行交叉检查时，你会很快发现原始项目文件夹缺少两个大文件夹，即 `dynamips` 和 `vpcs` 文件夹，它们构成了实验的很大一部分，如图 11-26 所示。这些文件夹和文件已移动到 `pynetauto-lab` 项目的 `project-files` 文件夹中。![](img/492721_2_En_11_Fig26_HTML.jpg)标题为“项目文件”的截图突出显示了 dynamips 选项。图 11-26 pynetauto-lab，体积最大的文件夹 |

| ④ | 你的新项目应该在 GNS3 中打开，准备启动。启动 `R1` 和 `PC1`，并执行配置验证，以确认所有设置也已迁移到你的设备。如果你正确保存了项目，它应该顺利运行且没有错误，如图 11-27 所示。现在，你已经准备好进行一些基于 Cisco CML-PE 镜像的网络实验，这些内容将在第 [12](https://doi.org/10.1007/979-8-8688-0146-4_12) 章中介绍。![](img/492721_2_En_11_Fig27_HTML.jpg)截图突出显示了 pynetauto-lab 项目。图 11-27 GNS3，运行 pynetauto-lab 项目 |

如果你已完成所有给定的任务，恭喜你，干得好！这标志着本书第一部分的结束。在本书第二部分的后续章节中，你将使用基于 Cisco CML 的路由器和交换机镜像进行 Python 网络实验。然后，在后面的章节中，你将在 VMware Workstation 上使用 Catalyst 8000v 镜像来模拟完整的 IOS-XE 路由器升级过程。你已使用 Python `telnetlib` 和 TFTP 服务来管理旧 Cisco 路由器上的文件，从 IOS 命令行控制台转向使用更强大的机器（Linux）来控制路由器。这也巩固了你的知识，并让你熟悉了脚本编写方法。

网络工程师的很大一部分工作涉及安全漏洞修补和操作系统升级，这些任务包括将 IOS 文件上传到众多路由器、交换机和防火墙。想象一下，你编写几行代码，就能在一夜之间将多个 IOS 文件上传到数百台 Cisco 路由器和交换机上，而你可以安然入睡。实际上，这是我最早开发的、用于定期修补客户网络设备的工具之一。这些代码行，通常被称为脚本或应用程序，运行在计算机操作系统上，其中许多在生产环境中运行在专门的 Linux 机器上。这些应用程序已经取代，并将继续取代传统上由 IT 工程师（包括网络工程师）执行的众多任务，标志着行业的一次重大转变。

未来，今天 100 名工程师的工作，可能只需少数几位才华横溢的人就能高效完成。现在你明白了，计算系统确实可以取代普通的 IT 工程师，这印证了史蒂夫·乔布斯关于聘用杰出人才影响力的比喻。根据乔布斯在 1998 年的一次采访，通常需要 1-1.5 年才能招聘到最优秀的人才，导致优秀人才与普通人才的产出比为 1:2。然而，引入最优秀的人才可以将产出比提高到 50:1 甚至 100:1。在乔布斯关于杰出人才的见解基础上进行延伸，在网络工程领域，这些杰出人才是那些以扎实的网络工程基础构建职业生涯，同时将视野拓展到软件工程领域的工程师。他们是跨界、多才多艺的，能够同时在网络工程和软件工程领域工作，例如 SD-WAN、公有云和私有云、应用开发、网络安全以及其他各种相关领域。

每天都要付出努力，专注于学习，以滋养你的职业生涯。但不要犹豫，让自己从团队中的其他人中脱颖而出。

### 总结

在本章中，你全面探索了 Cisco IOS 管理，充分利用了 Telnet 和 Linux 虚拟机实验环境的优势。旅程始于创建一个新的 GNS3 项目，无缝集成了 Linux 虚拟机、Cisco IOS Tcl 和 TFTP 功能。这为通过巧妙使用 Tcl 和 Python 脚本高效控制 Cisco 设备奠定了基础。你的技能还扩展到了基于脚本的文件传输到 Cisco IOS 路由器，简化了 IOS 配置管理和镜像上传等复杂任务。这些工作的核心是可靠的 Python `telnetlib` 库，它作为设备控制和文件传输的关键工具。此外，你重温了 Python PEP 8 风格指南，强调了遵循编码标准的重要性。这一点通过一个简单的 Python 列表进行了示例说明，确保你的代码既功能完善又美观易读。

本书第二部分接下来的章节将引入 L2 交换机和 L3 路由器，从而提升复杂度。你可以期待大量激动人心的实验，这些实验将更深入地探索 Python 网络自动化领域，承诺带来丰富的学习体验。准备好扩展你的知识和技能，自信而娴熟地驾驭网络自动化和 Cisco 设备管理的世界。在我们结束本书第一部分之际，本章充当了通往第二部分的桥梁，邀请你更深入地探索《Python 网络自动化入门 II - 进阶：超越成功的基本要素》。我对我们未来的旅程感到兴奋，并期待一起探索下一阶段。

# 索引

## A
访问控制列表（ACL）
亚马逊云服务（AWS）
Ansible
应用程序编程接口（API）
`apt-get install nano` 命令
人工智能（AI）
`AS.+sh` 匹配
`AS.+sh$` 与 `re.M` 匹配
`AS.+sh` 与 `re.MULTILINE` 匹配
`AS.+shZ` 与 `re.M` 匹配
自动柜员机（ATM）
AWS Lambda
Azure Functions

## B
反斜杠字符（`\`）
反斜杠表达式
伯克利互联网名称域（BIND）
BIOS 时钟
Boson NetSim 网络模拟器

## C
`c3745-adventerprisek9-mz.124-25d.bin` 文件
`c3745-adventerprisek9-mz.124-25d.bin.unpacked`
`c3745-adventerprisek9-mz.124-25d.image`
脱字符锚点
`cat` 命令
`cat /etc/*release` 命令
CentOS
CentOS Stream
字符类元字符
聊天生成预训练（ChatGPT）
chrony
chronyd
Cisco 3745 设备模板
Cisco 认证网络工程师（CCNA）
Cisco CML
Cisco dCloud
Cisco 设备
Cisco Image Unpack-0.1_win.zip 文件
Cisco IOS 命令
ICMP 测试 Python 脚本
路由器 Tcl 脚本
GNS3 上的 Cisco IOS .bin 文件
Cisco 认证准备
使用 Dynamips 服务器的解压过程
在 Windows 上使用 Unpack.exe
安装 GNS3 VM 服务器上的 Cisco IOS
限制
基于旧 IOS 的 GNS3 实验
旧 IOS 版本
VIRL 集成
Cisco 建模实验室（CML）
Cisco 建模实验室-个人版（CML-PE）
Cisco 网络学院讲师
Cisco 网络
Cisco Packet Tracer
Cisco 的 IOU
Cisco 软件许可模式
Cisco 技术
Cisco VIRL
基于云的虚拟机
云计算
命令行界面（CLI）
常见漏洞与暴露（CVE）
编译选项
`DOTALL` 选项
`IGNORECASE` 选项
`MULTILINE` 选项
`re.VERBOSE` 选项
计算机资源争用
计算资源争用
连接组
`cp -a` 命令

## D
数据中心（DC）
基于 Debian 的发行版
基于 Debian 的系统
Debian Linux
`dec2bin` 函数
桌面/托管虚拟机管理程序
目标主机不可达
DevOps
DevOps 工程师
`df -h` 命令
DHCP 服务器
DHCP 服务
字典基础
更改值
元素
键/值
循环/格式化
打印值
Python 脚本
`TypeError`
`dig`（域名信息查询）
`dir()` 内置函数
`dir(__builtins__)` 命令
`dmesg`
美元锚点
Dynamips

## E
`echo` 命令

## F
快速以太网
Fedora
Fedora 服务器
Fedora Server 38
CentOS Stream
更改主机名
下载并安装镜像
RHEL
文件存储功能
GNS3 VM .ova 文件安装
网络适配器
IP 地址
`nmcli` 命令
`nmtui`
静态 IP
密码恢复过程
RHEL
root 用户
SSH 登录
SSH
文件处理
创建代码文件
模式
练习
模块和方法
打开字节文件
打开/关闭主机文件
读取/显示主机文件
`rstrip()`/`lstrip()`
文本文件/读取/写入/打印
`try`/`except`
文件传输协议（FTP）
文件上传和下载
安装过程
`firewall-cmd` 命令
`f38s1`
`/home/jdoe/ftp`
`nc`（Netcat）
`netstat`
`sudo dnf install vsftpd`
`systemctl enable vsftpd`
`telnet` 和 `ftp`
`vi`/`nano` 编辑器
`vsftpd`
`vsftpd.conf`
WinSCP/FileZilla FTP 客户端
开源 FTP 服务器选项
TCP 端口 21
`find` 命令
`findall()` 方法
`finditer()` 方法
`free -m` 命令
`f38s1`
完全限定域名（FQDN）

## G
`getpass` 库
`getpass` 模块
千兆以太网接口
Gnome 桌面
GNS3 设备
GNS3 GUI 菜单组件
GNS3 项目
复制/克隆
创建新项目
本地主机服务器
VM 服务器
GNS3 软件
访问 GNS3 网络设备
使用 MS Loopback 作为管理员
设备实验
使用 Linux 的 Python 管理 R1
在实时 Linux 服务器上分配 IP 地址
Cisco IOS 和 Windows 实验
使用 Python 脚本配置 GNS3 IOS 路由器
解压 Cisco IOS
参见 GNS3 上的 Cisco IOS
Docker 和虚拟化程序
GNS3.org 网站
Dynamips 的 GUI
GUI 菜单组件
安装（.exe）文件
基本软件组件
设置步骤
分步指导
版本 2.2.42
VM 已开机
在 Windows 上安装 GNS3 VM
上的 Cisco IOS
IOS 实验拓扑
所有设备图标
连接设备
控制台窗口
调试示例
DHCP 服务器
GNS3 桌面图标
安装 Microsoft Loopback 适配器
NAT1
服务器选择
打开最近项目
Switch1 和 PC1
服务器选择
拓扑截图
VMnet8 接口与 Linux VM
关机过程和 VMware 网络
实验
在 VMware Workstation Pro 上
Google Cloud Functions
Google Cloud Platform（GCP）
图形化网络模拟器-3（GNS3）
另请参见 GNS3 软件
图形用户界面（GUI）
`grep saved_entry /boot/grub2/grubenv` 命令
组索引
分组方法

## H
硬件时钟
HashiCorp 配置语言（HCL）
十六进制数
`/home/jdoe/ftp`
主机名
`hostnamectl`
混合工程师
虚拟机管理程序

## I
ICMP 通信
ICMP 回显请求
ICMP 测试
`ifconfig`
`ifconfig`/`ip addr show`
信息技术（IT）
基础设施即服务（IaaS）
基础设施即代码（IaC）
集成开发环境（IDE）
`inxi` 命令
`ip addr` 命令
`ip address show`
`ipconfig` 命令
`ip dhcp` 命令
`iptables`
“I 型”工程师

## J
`journalctl`
Jupyter Notebook

## K
内核
键盘、视频和鼠标（KVM）
Kubernetes

## L
`len()` 方法
`less` 命令
Linux
可定制性
开发时间线
目录/格式
发行版
灵活性
FTP 安装
参见文件传输协议（FTP）
内核
`netstat` 命令验证 TCP/UDP 端口
参见 `netstat` 命令验证 TCP/UDP 端口
Linux 网络自动化
NTP 安装
参见网络时间协议（NTP）
SFTP 安装
参见安全文件传输协议（SFTP）
系统信息与监控
TFTP 安装
参见简单文件传输协议（TFTP）
`vi`
Linux 管理
绕过 DNS 服务器
更改/硬编码 IP 地址
命令练习
创建/删除/脚本文件
DHCP 分配的 IP 地址
目录/隐藏文件
练习
文件/目录
文件/目录命令
`ls` 命令选项
Python 应用
Linux 混乱
Linux Docker 镜像
Linux grep
Linux 网络工具
`dig`
`ifconfig`
`ip address show`
`journalctl`
`netstat`
网络故障排除练习 491
`ping`
另请参见 Ping
`ss` 命令
`traceroute`
另请参见 Traceroute
Linux 操作系统
Linux OS 环境
Linux 虚拟机（VM）
列表
`append`/`extend`/`insert`
创建索引项
自定义异常
异常和错误
练习
切片
局域网（LAN）
`local_file_name`
前瞻概念
环视概念
字母数字字符
`.dat`/`.bak` 文件
文件类型
过滤文件
练习
后顾概念
`lsblk` 命令
`lsb_release -d` 命令
`lscpu` 命令
`lsof` 命令
`lxvm2ios` 项目

## M
机器学习（ML）
macOS
托管服务提供商（MSP）
匹配对象方法
元字符
`?`
`[[:alpha:]]`
`[]`
`(*)`
`(+)`
`(-)`
`[^a]`
`[aei]`
`{m}`
`{m, n}`
`{m, n}`
`A` 匹配
`^` 和 `"`
反斜杠表达式
`^`（脱字符）字符
`$` 字符
字符类
`.`（点）匹配
OR 运算符（`|`）
`Z` 匹配
Microsoft Azure
Microsoft Loopback 适配器
Microsoft 的 Hyper-V
Microsoft Visual Studio Code（VSC）
`mkdir` 命令
`more` 命令
多层中间表示（MILR）
多重赋值

## N
命名访问控制列表（NACL）
命名组
Nano
自动补全功能
重新打开文件
创建/打开文件
剪切和粘贴
安装
Python 编码
字符串搜索/替换字符串
文本编辑器
主键
全国软件和服务公司协会（NASSCOM）
`nc` 命令
`^` 否定方法
`neofetch` 命令
`neofetch Fedora`
`neofetch Ubuntu`
`netstat`
`netstat` 命令验证 TCP/UDP 端口
Linux HTTP 连接
端口 80
安装 Nginx Web 服务器
Fedora Server
IP
服务安装
`netstat -a`
`netstat -an`
`netstat -an | grep ':22'` 命令
`netstat -ap` 命令
`netstat -ap | grep ssh` 命令
`netstat -i`
`netstat -l`
`netstat -lt`
`netstat -lu`
`netstat -pt`
统计信息
`u` 选项
`netstat -i`
`netstat -l`
`netstat -pt`
网络地址转换（NAT）
网络自动化
Docker 镜像
NetworkAutomation-1 服务器
网络时间协议（NTP）
CentOS
Fedora
chrony 守护进程
企业网络运行
时间同步
防火墙端口
硬件时钟与系统时间
安装
`chrony.conf` 文件
`chronyd`
硬件时钟
`sudo` 命令
`ntpdate`
重新加载防火墙设置
重启 `chronyd` 守护进程
`sudo timedatectl set-local-rtc 1`
SuperPutty/SecureCRT
日期
`systemctl enable chronyd`
时间/时区
`systemctl` 作为时间
时间服务
时间同步
企业设备
`nmcli` 命令
非捕获组
Notepad++
`ntpdate` 命令
NumPy

## O
旧 Cisco IOS
旧 Cisco 路由器
基于旧 IOS 的 GNS3 实验
操作系统（OS）
Oracle VirtualBox
组织唯一标识符（OUI）
`|`（OR）运算符
`.ova` 文件

## P
Palo Alto 和 Fortigate 防火墙
Ping
目标主机不可达
Fedora 38s1 服务器
Linux 服务器
丢包
`ping` 泛洪
请求超时
响应场景
TTL 超时
未知主机
互联网包探索器（Ping）
参见 Ping
Pinterest
平台即服务（PaaS）
`print()` 函数
概念验证（PoC）
`ps aux` 命令
公有云成本
PuTTY
`pynetauto-lab` 项目
`python3 ch11_ping_ips.py` 命令
Python
练习
计算器
连接和合并列表
转换
`dd-mmm-yy`
创建文件
CSV 文件
自定义模块
编码/解码示例
函数
`getpass()`/用户输入
IDE 环境
`Istrip()` 用于行
机器 *vs*. 人类
PowerBall
练习
`if`/`if`/`else`/`if`/`elif`/`else`
`random` 模块
列表/数字
`random.randint()`
在范围内
读取/输出文件
`split()` 方法
字符串格式
总成本
使用逗号
用户名
Python 库
Python/Linux/网络自动化
下载补充指南/源代码
企业网络基础
IT 自动化
企业级 IT 领域组
IT 工程师
IT 行业
发现/发展技能
IT 专业人员
掌握网络自动化
最低硬件规格
笔记本电脑
网络仿真/模拟程序
编程语言
社交媒体平台
软件要求
TIOBE 调查
虚拟设备
Python 网络自动化实验
Python `re` 模块
Python `telnetlib`

## Q
Quora

## R
实时时钟（RTC）
`re.compile` 语句
Red Hat
Red Hat Enterprise Linux（RHEL）
Red Hat 系统管理 I
`re.DOTALL` 选项
RegexH
RegEx 实验室
正则表达式（Regex）
安卓应用
代码行
编译
参见编译选项
数据处理
分组
Linux
Python 代码
Python 解释器
环视
元字符
另请参见元字符
移动应用
多个编号组
命名组
原生 Python 方法
Notepad++
练习网站
编程语言
`re` 模块
`sub` 方法
替换计数
插入函数
替换匹配单词
仅一次
替换多个匹配单词
交换位置
Web 浏览器
单词边界
编写程序
`re.match()` 方法
`re.MULTILINE` 模块
请求超时
`re.search()` 方法
资源争用
`re` 字符串方法
`rm` 命令
`rm -ir` 命令
`running-config` 文件

## S
`-sc` 和 `-a`
`sda`
搜索匹配方法
安全文件传输协议（SFTP）
安装
FileZilla
`netstat`
`sftp`
`sftp` 命令
`sftpdata`
`sftpuser`
`sshd`
`/var` 目录
`/var/sftp/` 目录
`/var/sftp/sftpdata` 目录
安全文件共享
TCP/UDP 端口 22
`vsftpd`
显示文件系统命令
`show ip` 命令
`show users` 命令
`show version` 命令
`sh_ver` 变量
站点可靠性工程（SRE）
软件即服务（SaaS）
软件定义网络（SDN）
SolarWinds 软件
固态硬盘（SSD）
`ss` 命令
`^S.+sh` 匹配
`^S.+sh$` 与 `re.M` 匹配
`S.+sh$` 与 `re.MULTILINE` 匹配
`^S.+sh` 与 `re.MULTILINE` 匹配
`^S.+shZ` 与 `re.M` 匹配
`S.+shZ` 与 `re.MULTILINE` 匹配
StackOverflow
`strip()` 方法
`sudo dnf install vsftpd`
交换机端口接口
`SyntaxError`
`sysctl`
`systemctl enable chronyd`
`systemctl enable vsftpd`
`systemctl list-units`
`systemd`
系统时间

## T
`tcl ping` 应用
`tclquit` 命令
Tcl 脚本
`tclsh` 命令
TCP/IP 故障排除
Linux
`iptables`
`iptables -xvnL`
`lsof`
`nc`（`netcat`）命令
`netstat` 命令
`ping`（ICMP）请求
`ss`
`ss -nutlp` 命令
`telnet` 命令
Windows PowerShell
`Test-NetConnection`
`telnet` 命令
`telnet` 库
Telnet 脚本
`terminal monitor` 命令
Terraform
`Test-NetConnection`
TFTP 服务器
文件上传/下载
`f38s1` 主机
PC
ICMP 测试
SSH
`tcl ping` 应用
Tcl shell 脚本
WinSCP
TFTP 服务
生存时间（TTL）
`top`/`htop`
`touch` 命令
Traceroute
基本 `traceroute` 到主机
诊断网络路由问题
ICMP 回显请求
最大跳数
指定源 IP 地址
`tracert` 命令
简单文件传输协议（TFTP）
安装
`chmod 777`
Fedora Server
`get remote_file_name local_file_name local_file_name`
`ls` 和 `cat` 命令
重新加载 `systemd` 守护进程
`sudo dnf install` 命令安装 `tftp-server`
`sudo systemctl status firewalld` 命令
`tftp` 客户端
`tftp-server.service`
`tftp-server.socket`
`tftp.service` 文件
`tftp-socket` 文件
区域配置
`net-tools` 命令
共享 Cisco IOS/NX-OS 镜像/配置文件
内部网络
TFTP 相关端口操作
UDP 端口 69
“T 型”工程师
元组
示例
列表转换
列表元素
`for` 循环
多个变量
分配
Type-1 虚拟机管理程序
Type-2 虚拟机管理程序

## U
`u22s1`
`u22s1` 服务器
Ubuntu
Ubuntu 20.04 LTS 服务器
Ubuntu 22
Ubuntu Server
虚拟机（VM）
克隆
VM 桌面 GUI/包
下载/安装 Ubuntu Server 22 镜像
沉浸式学习
安装/Linux 熟练度
Linux 服务器
root 用户
GUI 访问
root 用户 SSH 登录
快照
SSH 登录新服务器
SSH 登录 Ubuntu Server 22.04 LTS
`uname` 命令
`undebug all` 命令
未知主机
`uptime` 命令
`user_list`

## V
供应商特定设备
`vi`
复制/粘贴行
显示行号
主机名
Linux 管理技能
*vs*. `nano`
重新打开文件
搜索文本
撤销最后操作
虚拟机（VM）
虚拟网络适配器
桥接网络
编辑器
仅主机网络
NAT 网络
网络接口
典型桥接网络设置
VM 网络
VMnet8
DHCP 服务器
`.ova` 文件
VMware Workstation
BIOS 设置
桌面虚拟化程序
Intel CPU
主板
虚拟化
网络适配器
PoC 实验室
Pro 的功能
公有云
无服务器技术
Type-1 虚拟机管理程序软件
安装
Type-1 *v*s. Type-2 虚拟机管理程序
VMware Workstation Pro
VMware Workstation 17 Pro
基本操作
用户控制台
虚拟化技术
工作站菜单
VMware Workstation 的虚拟网络编辑器
非常安全的 FTP 守护进程（`vsftpd`）
`vsftpd.conf`

## W, X
Web 浏览器
Windows
布尔值
注释
控制语句
布尔值/条件
使用 `if` 和 `else`
使用 `if`/`elif`/`else`
数据类型
函数
`Hello, World!`
打印
缩进/代码块
安装
学习编程语言
列表/循环
逻辑运算符
`for` 循环
数字/算术运算符
运算顺序
使用 `()`
准备 Python 练习
Python 模块
`Builtins`/`sys.builin_module`
`FILEPATH`
`lambda`
`sleep` 方法
`sys` 模块
`time`
Python 命名约定
关系运算符
排序/范围
链接两个列表
列表长度
`for` 循环
`sort()` vs. `sorted`
变量/字符串
练习
缩写变量赋值
赋值相关错误
反斜杠示例
更改单词
连接字符串
容器/标签/指针
转换字符串
创建数据类型
花括号
小数位数
转义字符
函数
注入值
长字符串
`lower()` 和 `upper()`
`NameErrors`
变量的力量
`print()` 函数输出
打印字符串
字符串索引
语法错误
`TypeError`
用户输入
`while` 循环
Windows Defender 防火墙
Windows PC/笔记本电脑
Windows Subsystem for Linux（WSL）
单词边界

## Y
YAML
`yum install -y redhat-lsb` 命令

## Z
ZDNet