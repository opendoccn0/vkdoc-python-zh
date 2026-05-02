# 4. Python 网络自动化实验 cron

在本章中，重点转向通过实践实验和探索 cron 来利用 Python 进行网络自动化。当你渴望使用 Python 简化工作流程时，本章将通过动手练习引导你，让你对 cron 的工作原理以及如何让你的 Python 应用程序在几乎无需人工干预的情况下运行有一个基础性的理解。从 Linux 调度器 cron 的复杂性开始，你将学习 Ubuntu Server 的任务调度器（crontab）和 Fedora 的任务调度器（crond）。学习之旅将继续深入，包括克隆 GNS3 项目、模拟路由器故障以及优化网络恢复。实验前的准备工作，例如删除 VPCS 和添加额外的 L2 交换机来模拟新交换机安装，为全面的 cron 学习体验奠定了基础。同时，你将通过示例掌握 cron 作业的定义，以巩固你的理解。本章以总结收尾，简洁地回顾了关键要点，并强化了你对 Python 在网络自动化和已开发 Python 应用程序任务调度中作用的理解。

![](img/563130_2_En_4_Figa_HTML.jpg)

一排数字从 1 到 5。一个形似 Python 的指针指向 4。

## 揭示 cron 在 Python 网络中的强大功能

很高兴看到你正在阅读本书的前几章！到目前为止，你已经掌握了为各种网络任务开发 Python 脚本的能力。随着你继续学习，你的目标是利用 Python 来自动化工作中的日常任务。在编写完代码并构建了脚本化应用程序之后，下一个挑战是让这些脚本能够无缝运行，而无需你直接参与。Windows 系统提供了任务计划程序，而在 Linux 上，cron 允许你安排脚本在指定的时间或间隔自动运行。随着你对 Python 和 Linux 的熟悉程度加深，编写和调度脚本使其自动运行将变得得心应手。

更进一步，你会发现需要让这些脚本化应用程序在没有直接用户交互的情况下执行。这时，任务调度器（尤其是 Linux cron）的作用就变得至关重要。通过利用 cron 作业，你可以自动化 Python 脚本的执行，简化重复性任务，并在无需手动干预的情况下促进无缝的工作流程。

在本章中，你的探索将聚焦于 cron 的复杂性，深入探讨基于 Python 的网络自动化实验环境中的基本概念和实际应用。你将通过创建上一个 GNS3 项目的完整克隆来启动你的实验，为深入探索奠定基础。学习之旅将继续深入，深入探讨使用 cron 进行任务调度，为你提供动手实践经验，这不仅会扩展你的知识，还会加深你对企业级商业工具的理解。这次探索旨在弥合理论概念与它们在复杂 IP 服务环境中的实际应用之间的差距。准备好踏上一段动手实践之旅，探索动态的 cron 世界及其在网络自动化中的关键作用。

## 为下一个实验克隆 GNS3 项目

为了准备你的实验，你将制作第一本书第 [14](https://doi.org/10.1007/979-8-8688-0391-8_14) 章中 GNS3 项目的真实克隆。GNS3 项目导出克隆方法帮助你创建了一个新项目，但它破坏了原始实验的配置文件，因此从这个意义上说，它并不是 GNS3 项目的真实克隆。有时这可能不是你想要的实验结果。你可能希望保持原始文件完好无损，并创建一个旧 GNS3 项目的真实克隆。使用项目导出克隆方法时，原始实验将变得不可用，因为 Dynamips 文件也会随着新项目的创建而被导出。在不破坏原始项目的情况下创建新项目的更好方法是制作原始项目文件夹的真实副本，然后用另一个名称重新导入。你希望将 `pynetauto-lab` 项目保留为一个完全可用的项目，但同时，你也不想从头开始创建一个新的 GNS3 项目。让我们来学习如何实现这一点。



| **#** | **任务** |
| --- | --- |
| ① | 如果你是从第 3 章继续的，首先需要使用此处提供的简单 `save_config.py` 脚本保存所有运行配置。（或者，你也可以通过控制台登录并运行 `write memory` 或 `copy running-config startup-config`，但这会非常繁琐，因此我建议你使用此处提供的 `save_configs.py` 脚本。）保存完所有设备的配置后，请优雅地关闭所有网络设备。该脚本使用了 `netmiko` 库，大部分代码借鉴自之前的实验，因此你应该对代码很熟悉；为了清晰起见，代码中未包含注释。`jdoe@u22s1:~$` **mkdir ch15_cron && cd ch15_cron**`jdoe@u22s1:~/ch15_cron$` **nano save_configs.py**`jdoe@u22s1:~/ch15_cron$` **cat save_configs.py****from netmiko import ConnectHandler****import time****start_time = time.time()**  `# 启动计时器`**username = 'jdoe'** `# 仅用于实验目的`**password = 'cisco123'** `# 仅用于实验目的`**devices = [****    '192.168.127.3',****    '192.168.127.4',****    '192.168.127.101',****    '192.168.127.102',****    '192.168.127.133'****]****for ip in devices:****    device = {****        'device_type': 'cisco_ios',****        'ip': ip,****        'username': username,****        'password': password****    }** |
|   | **    try:****        ssh_conn = ConnectHandler(**device)****        print(f"已连接到 {ip}")****        ssh_conn.send_command("write memory")****        print("已保存 running-config")****        time.sleep(2)****        output = ssh_conn.send_command("")****        print(output)****        print("-" * 79)****        ssh_conn.disconnect()****    except Exception as e:****        print(f"{ip} 离线")****        continue****end_time = time.time()**  `# 结束计时器`**execution_time = end_time - start_time**  `# 计算执行时间`**print(f”总执行时间: {execution_time:.2f} 秒”)** `# 保留两位小数` |
| ② | 所有网络设备关闭后，退出 GNS3，以便完全关闭 GNS3 和 GNS3 虚拟机（见图 4-1 和 4-2）。![](img/563130_2_En_4_Fig1_HTML.jpg)一个标题为“确认停止所有”的窗口截图。提示信息为：您确定要停止所有设备吗？下方提供了“是”和“否”两个选项。图 4-1pynetauto-lab GNS3 项目，停止所有设备![](img/563130_2_En_4_Fig2_HTML.jpg)一个项目窗口部分的截图。一个箭头指向关闭窗口按钮。图 4-2pynetauto-lab GNS3 项目，退出 GNS3 和 GNS3 虚拟机 |
| ③ | 进入 `C:\Users\<用户名>\GNS3\projects` 文件夹，复制一份 `pynetauto-lab` 文件夹，使其如图 4-3 所示。将 `<你的名字>` 替换为你的名字。![](img/563130_2_En_4_Fig3_HTML.jpg)一个项目窗口的截图。在 GNS3 文件夹中创建了一个现有项目文件夹的副本。顶部提供了用于不同操作的菜单。图 4-3GNS3 项目，复制现有项目文件夹 |
| ④ | 进入 Windows 主机的桌面，双击桌面上的 GNS3 图标。等待 GNS3 和 GNS3 虚拟机完全启动（见图 4-4）。![](img/563130_2_En_4_Fig4_HTML.jpg)一个 GNS3 桌面快捷方式图标的截图。图 4-4GNS3 桌面启动图标 |
| ⑤ | 当项目窗口打开时，选择“从磁盘打开项目”（见图 4-5），然后导航到 `C:\Users\<用户名>\GNS3\projects\pynetauto-lab – 副本` 文件夹。接着选择 `pynetauto-lab` GNS3 项目文件，然后点击“打开”按钮。![](img/563130_2_En_4_Fig5_HTML.jpg)一个项目窗口的截图。一个“新建项目”选项卡已打开。“从磁盘打开项目”选项被高亮显示。下方提供了“确定”和“取消”按钮。图 4-5GNS3，从磁盘打开项目 |
| ⑥ | 一旦 `pynetauto-lab` 项目的副本完全启动，等待实验正确打开，然后选择 GNS3 的“文件 ➤ 项目另存为”选项（见图 4-6）。![](img/563130_2_En_4_Fig6_HTML.jpg)一个 Pynet auto lab GNS3 窗口的截图。文件菜单被选中，下方的“项目另存为”选项被高亮显示。图 4-6GNS3，“项目另存为”菜单项 |
| ⑦ | 为你的项目命名。我将其命名为 `pynetauto-devops`（见图 4-7）。![](img/563130_2_En_4_Fig7_HTML.jpg)一个项目窗口的截图。一个“新建项目”选项卡已打开，包含名称和位置字段。下方提供了“确定”和“取消”按钮。图 4-7GNS3，另存为新项目 |
| ⑧ | 现在，返回 `C:\Users\<用户名>\GNS3\projects` 文件夹，你会找到一个名为 `pynetauto-devops` 的新项目文件夹。临时文件夹已完成其使命，现在已变得多余；你可以继续永久删除 `pynetauto-lab – 副本` 文件夹（见图 4-8）。![](img/563130_2_En_4_Fig8_HTML.jpg)一个项目窗口的截图。在 GNS3 文件夹中删除了一个现有项目文件夹的副本。顶部提供了用于不同操作的菜单。图 4-8GNS3，删除冗余的项目副本 |
| ⑨ | 你刚刚成功创建了上一个 GNS3 项目的真正克隆。当你返回 GNS3 主窗口并打开新的 `pynetauto-devops` 项目时，你会注意到新的 GNS3 项目文件名称正确。现在启动所有设备并开始检查它们的运行配置（见图 4-9）。![](img/563130_2_En_4_Fig9_HTML.jpg)一个 Pynet auto dev ops GNS3 窗口的截图。下方显示了一个包含主机 PC、服务器、交换机和云的网络拓扑图。它展示了完全克隆的项目。图 4-9GNS3，完全克隆的 pynetauto-devops 项目 |



提示提升 GNS3 实验效率：调整内存以优化实验操作

在接下来的实验中，你将在 GNS3 虚拟机中添加两台额外的 IOSv L2 交换机。如果你计划同时运行所有设备及两台 Linux 服务器，建议考虑调整内存分配。若你的系统当前配备 16GB 内存，请保持 8192MB 的分配值。但如果主机拥有 32GB 或更大内存，则建议将分配值提升至 12288MB 以获得最佳性能（见图 4-10）。

![](img/563130_2_En_4_Fig10_HTML.jpg)

一张偏好设置窗口的截图。顶部文字显示：G N S 3 虚拟机偏好设置。一个 RAM 值为 12288 M B 的字段被高亮显示。下方提供了确定和取消按钮。

图 4-10

GNS3，为 GNS3 虚拟机增加内存

警告管理网络故障：模拟硬件更换与恢复

在第三章的`netmiko`实验 1 中，你格式化了闪存驱动器并清除了其配置以进行测试。如果你连续从上一章继续操作，即将遇到一个问题。不过别担心——你已在`netmiko` TFTP 配置备份实验中保存了所有设备的运行配置。你将通过使用最后一次备份的运行配置，模拟故障路由器（`R2`）的更换。

在现实场景中，网络工程师经常进行硬件更换，这为你提供了与你正在模拟的实践体验相似的动手经验。如果你在私有云中使用虚拟路由器，你将快速部署另一台虚拟路由器并恢复其配置及服务。同样，在公有云环境中，你将使用服务提供商市场中的默认虚拟路由器，并恢复配置以重新启用服务。无论是处理硬件、公有云还是私有云，更换故障企业网络设备的基本概念都是相似的，并且始终需要可靠的人工干预。当计算机遇到故障、错误或未识别的问题时，自愈机器人无法纠正网络问题——人工干预仍然必不可少。尽管核心网络设备最终可能迁移到云端，并借助 AI 和 ML 部署真正的自愈机器人来替代工程师，但这仍是未来的可能性。我希望这一进步不会在我们这一代或下一代工程师的有生之年发生。

## 路由器故障模拟，P1 网络恢复

除 R2 外，所有设备都应启动。此故障的原因已知，与第三章的`netmiko`实验 1 有关。在该实验中，你格式化了`R2`的闪存驱动器，导致所有文件被删除，包括关键的操作系统文件（参见图 4-11）。

![](img/563130_2_En_4_Fig11_HTML.jpg)

一张多个 PuTTY 窗口的截图。最顶部的活动窗口标题为：R 2 PuTTY。它显示了一个空白页面。

图 4-11

GNS3，识别无法工作的设备

当路由器启动时，它们会将程序加载到运行内存中。在正常操作下，一切运行顺畅。然而，如果关键系统文件被清除且路由器被重新加载，由于缺少系统文件，它将无法正常启动。这种情况复现了网络工程师在日常操作中遇到的常见问题，例如错误、变更失败、硬件故障或人为失误。我特意为本次练习制造了这次中断，以便为你提供一个意想不到的教育性弯路！这个机会提供了宝贵的实践经验，让你能够学习并掌握网络工程师所面临的复杂任务和挑战，而无需承受通常与业务相关的压力。



| **#** | **任务** |
| --- | --- |
| ① | **如果这是真实的生产环境，你会如何应对这种情况？** 由于你失去了控制台连接，并且没有带外（OOB）连接来恢复该设备，缩短服务中断的最快恢复路径是更换另一台设备。如果这是一台物理路由器，你需要走 RMA（[退货授权](https://www.cisco.com/c/en/us/support/returns/faq.xhtml)）流程并在现场更换设备。如果这是一台像这样的虚拟设备，你只需部署另一台规格相同的路由器并执行紧急恢复。卷起袖子，准备从这种情况中恢复（见图 4-11）。 |
| ② | 设想你正在处理一个 P1 级别的案例，需要为故障的 IP 服务路由器执行紧急路由器更换。首先，关闭 `R2` 的电源，然后从 GNS3 画布上删除 `R2`。当出现以下提示时，选择“是”（见图 4-12）。![](img/563130_2_En_4_Fig12_HTML.jpg)一个删除窗口的截图。提示信息为：是否要永久删除 R2。下方提供了“是”和“否”两个选项。图 4-12 GNS3，从拓扑画布中删除 R2 删除 `R2` 后，你的 GNS3 拓扑应类似于图 4-13。![](img/563130_2_En_4_Fig13_HTML.jpg)一个 GNS3 拓扑的网络图。该网络包含一台主机 PC、服务器、交换机和云。它显示了移除设备 R2 后的网络。图 4-13 GNS3，R2 已从拓扑画布中移除 |
| ③ | 通过拖放操作，用另一台 Cisco CML 路由器进行替换，并像之前一样建立连接（见图 4-14）。![](img/563130_2_En_4_Fig14_HTML.jpg)一个 GNS3 拓扑的网络图。该网络包含一台主机 PC、服务器、交换机和云。它显示了已放置紧急路由器的网络。图 4-14 GNS3，紧急路由器更换 |
| ④ | 将新路由器重命名为拓扑中的 `R2`，然后启动新的 `R2` 路由器（见图 4-15）。![](img/563130_2_En_4_Fig15_HTML.jpg)一个 GNS3 拓扑的网络图。该网络包含一台主机 PC、服务器、交换机和云。它显示了新路由器已启动并运行。图 4-15 GNS3，新路由器已启动 |
| ⑤ | 打开新 `R2` 路由器的控制台，让其完全加载 CML 操作系统。然后按如下所示配置路由器，使其接入网络。`Router(config)#`**int g0/0**`Router(config-if)#`**ip address 192.168.127.3 255.255.255.0**`Router(config-if)#`**no shut**测试与存放备份配置的 TFTP 服务器的连通性。还记得 TFTP 网络设备备份实验吗？你使用了每台设备的 IP 地址并保存了配置。`Router#`**ping 192.168.127.10**`Type escape sequence to abort.``Sending 5, 100-byte ICMP Echos to 192.168.127.10, timeout is 2 seconds:``.!!!!``Success rate is 80 percent (4/5), round-trip min/avg/max = 14/14/16 ms` |
| ⑥ | 现在按照说明，从 IP 地址为 192.168.127.10 的 TFTP 服务器复制 `R2` 的 `running-config` 文件。你需要复制到 `startup-config` 的目标文件是 192.168.127.3.bak@2023-11-05_15-01-43。你的文件名会有所不同，因此你需要从你的 IP 服务服务器 `f38s1` 上获取文件名。`Router#`**copy tftp: startup-config**`Address or name of remote host []?` **192.168.127.10**`Source filename []?` **192.168.127.3.bak@2023-11-05_15-01-43** `# 请更新为你的文件名``Destination filename [startup-config]? Press <Enter>``Accessing tftp://192.168.127.10/192.168.127.3.bak@2023-11-05_15-01-43...``Loading 192.168.127.3.bak@2023-11-05_15-01-43 from 192.168.127.10 (via GigabitEthernet0/0): !``[OK - 3776 bytes]``[OK]``3776 bytes copied in 1.912 secs (1975 bytes/sec)`运行 `show startup-config` 命令，确认已下载正确的文件。这一步极其重要，因为你可能下载了错误的文件，或者在将 `startup-config` 文件保存到 `running-config` 文件之前，需要进行一些配置修改。`Router#`**show startup-config***[…为简洁起见，省略部分内容]* |
| ⑦ | 我的 `startup-config` 文件看起来没问题，因此我通过将 `startup-config` 文件复制到 `running-config` 文件来提交更改，这将恢复 `R2` 的配置。`Router#`**copy startup-config running-config**`Destination filename [running-config]? Press <Enter>`*[…为简洁起见，省略部分内容]*一旦观察到路由器名称正确，请检查 `R2` 的 GigabitEthernet 0/0 接口（即连接到网络的上行链路）的 IP 地址和状态。 |
|   | `R2#`**show ip int brief**`Interface                  IP-Address      OK? Method Status                Protocol``GigabitEthernet0/0         192.168.127.3   YES manual up                    up``GigabitEthernet0/1         172.168.1.1     YES TFTP   administratively down down``GigabitEthernet0/2         unassigned      YES unset  administratively down down``GigabitEthernet0/3         unassigned      YES unset  administratively down down``Loopback0                  2.2.2.2         YES TFTP   up                    up``Loopback1                  4.4.4.4         YES TFTP   up                    up` |
| ⑧ | 现在，使用以下 tcl shell 脚本测试端到端网络连通性，以确认 R2 恢复完成。如果你能与其他设备通信，则说明紧急路由器更换已成功完成。干得好！`R2#`**tclsh****foreach ip {****    192.168.127.4****    192.168.127.10****    192.168.127.20****    192.168.127.101****    192.168.127.102****    192.168.127.133****    7.7.7.2****    8.8.8.8****} {** |
|   | **    if {[catch { ping $ip repeat 3 timeout 1 } result]} {****        puts "$ip is offline"****    } else {****        puts "$ip is online"****    }****}**`Type escape sequence to abort.``Sending 3, 100-byte ICMP Echos to 192.168.127.4, timeout is 1 seconds:``.!!``Success rate is 100 percent (2/3), round-trip min/avg/max = 39/54/68 ms192.168.127.4 is online`*[…为简洁起见，省略部分内容]*`Type escape sequence to abort.``Sending 3, 100-byte ICMP Echos to 8.8.8.8, timeout is 1 seconds:``.!!``Success rate is 100 percent (2/3), round-trip min/avg/max = 34/56/89 ms8.8.8.8 is online` |

干得漂亮，你已快速完成 R2 的更换和配置恢复！你已完成紧急路由器更换，现在 R2 已重新接入网络。接下来，需要再安装两台交换机，为下一个实验做准备。

## 实验前任务：删除 VPCS 并添加更多二层交换机

现在，让我们再添加几台交换机，让实验变得更有趣一些。



| **#** | **任务** |
| --- | --- |
| ① | 为准备下一阶段的探索，现在需要添加两台新交换机，如图 4-16 所示。首先，删除 PC1（`VPCS`），将其替换为随机 IP 地址为 192.168.127.153/24 的 `sw3`，以及随机 IP 地址为 192.168.127.244/24 的 `SW4`。启动新交换机，等待 CPU 和内存稳定。图中还显示了一台 Cisco c8000v 路由器，将安装在 VMware 上用于后续的 IOS 升级实验；该图标仅为占位符，因此在下章之前无需关注 c8000v 路由器（见图 4-16）。![](img/563130_2_En_4_Fig16_HTML.jpg)GNS3 拓扑网络图。网络包含一台主机 PC、服务器、交换机和云。该图展示了添加两台新交换机后的网络。图 4-16 GNS3，添加两台新交换机 |
| ② | 配置新交换机时，从 `R2` 发起扩展 ping：`ping ip` `192.168.127.153 repeat 10000`。同时，从 `r3` 执行 `ping ip 192.168.127.244 repeat 10000`。确保这些 ping 在后台持续运行。`R2#`**ping ip 192.168.127.153 repeat 10000**`Type escape sequence to abort.``Sending 10000, 100-byte ICMP Echos to 192.168.127.153, timeout is 2 seconds:``.....................................................................`***[…为简洁起见省略]***`r3#`**ping ip 192.168.127.244 repeat 10000**`Type escape sequence to abort.``Sending 10000, 100-byte ICMP Echos to 192.168.127.244, timeout is 2 seconds:``.....................................................................`***[…为简洁起见省略]*** |
| ③ | 启动交换机后，使用指定配置对两台交换机进行配置。确保在两台交换机上禁用 IP 路由，并设置最后求助网关。对于 `sw3`，将出站流量指向 `R2`；对于 `SW4`，初始时将未知流量路由至 `R1`。以下配置位于 `ch4_cron` 文件夹中，因此您可以直接将命令复制粘贴到路由器中。`! sw3 初始配置：`**enable****configure terminal****hostname sw3****no ip routing****ip default-gateway 192.168.127.3** `! 将未知目标路由至 R2`**enable password cisco123****username jdoe privilege 15 secret cisco123****line vty 0 15****login local****transport input all****exit****ip domain name pynetauto.local****crypto key generate rsa****1024****interface vlan 1****description "Native interface"** `! 用于后续 SNMP 实验`**ip address 192.168.127.153 255.255.255.0****no shutdown****interface GigabitEthernet0/0****description "1GB Main Connection"** `! 用于后续 SNMP 实验`**no negotiation auto****duplex full****end** |
|   | **copy running-config startup-config****!**`! SW4 初始配置：`**enable****configure terminal****hostname SW4****no ip routing****ip default-gateway 192.168.127.133** `! 将未知目标路由至 R1`**enable password cisco123****username jdoe privilege 15 secret cisco123****line vty 0 15****login local****transport input all****exit****ip domain name pynetauto.local****crypto key generate rsa** `! 使用 1024 位`**1024****interface vlan 1****ip address 192.168.127.244 255.255.255.0****no shutdown****interface GigabitEthernet0/0****no negotiation auto****duplex full****end****copy running-config startup-config****!** |
| ④ | 配置完成后，您将收到来自新交换机的 ping 响应。要停止并退出正在进行的扩展 ping 或 traceroute 请求，请使用 Ctrl+Shift+6 组合键。在 Cisco 路由器中，Ctrl+Shift+6 对于中断扩展 ping 或 traceroute 等活动命令至关重要。它可以停止持续测试，防止网络拥塞和资源过载。此操作对于管理网络诊断以及确保设备平稳运行而不超负荷至关重要。`R2#`**ping ip 192.168.127.153 repeat 10000**`Type escape sequence to abort.``Sending 10000, 100-byte ICMP Echos to 192.168.127.153, timeout is 2 seconds:``.....................................................................``..........................................!!!!!!!!!!!!!!!!!!!! # Ctrl+Shift+6，使用中断序列``Success rate is 85 percent (102/115), round-trip min/avg/max = 17/25/55 ms``r3#`**ping ip 192.168.127.244 repeat 10000**`Type escape sequence to abort.``Sending 10000, 100-byte ICMP Echos to 192.168.127.244, timeout is 2 seconds:``.....................................................................``.... !!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!! # Ctrl+Shift+6，使用中断序列``Success rate is 88 percent (102/115), round-trip min/avg/max = 12/21/44 ms`**请记住 Ctrl+Shift+6 组合键。如果您的路由器或交换机挂起，或者您想中断某个操作，可以使用此组合键退出该操作。** |
| ⑤ | 要验证来自新交换机的所有未知出站流量是否正确路由：对于 `sw3` 通过 R1，对于 `SW4` 通过 R2，请执行 `clear arp` 命令并对 Google 的公共 DNS（例如 8.8.8.8 或 8.8.4.4）执行 traceroute。对 Google DNS 执行 traceroute 时遇到问题可能表明您的互联网 DNS 存在问题或设备配置不正确。或者，潜在原因可能是最近的 Windows 更新影响了 GNS3，从而中断了 GNS3 使用的环回接口。如果 ping DNS IP 地址遇到困难，请先将其搁置，继续下一节。`sw3#`**clear arp**`sw3#`**traceroute 8.8.8.8**`Type escape sequence to abort.``Tracing the route to 8.8.8.8``VRF info: (vrf in name/id, vrf out name/id)``1 192.168.127.3 19 msec 37 msec 7 msec # 确认流量通过 R1 路由``2 192.168.127.2 15 msec *  *``3  *  *  *`*[为简洁起见省略]*`30  *  *  *``sw3#`**ping 8.8.8.8**`Type escape sequence to abort.``Sending 5, 100-byte ICMP Echos to 8.8.8.8, timeout is 2 seconds:``!!!!!``Success rate is 100 percent (5/5), round-trip min/avg/max = 14/31/89 ms``SW4#`**clear arp**`SW4#`**traceroute 8.8.4.4**`Type escape sequence to abort.``Tracing the route to 8.8.4.4` |
|   | `VRF info: (vrf in name/id, vrf out name/id)``1 192.168.127.133 19 msec 19 msec 25 msec # 确认流量通过 R2 路由``2 192.168.127.2 16 msec *  *``3  *  *  *`*[为简洁起见省略]*`30  *  *  *``SW4#`**ping 8.8.8.8**`Type escape sequence to abort.``Sending 5, 100-byte ICMP Echos to 8.8.8.8, timeout is 2 seconds:``!!!!!``Success rate is 100 percent (5/5), round-trip min/avg/max = 7/32/79 ms` |

如果您已顺利无波折地完成这些任务，那么您已准备好继续进行更多实验。到上一个任务结束时，您的拓扑中应已包含两台额外的 IOSvL2 交换机。在下一节中，您将访问您的 Linux 服务器，并熟练使用 Linux 任务调度器 cron。



## Linux 调度器 cron 快速入门

在本书第一部分的早期章节中，你已经了解了 Linux 的基本概念，甚至学会了构建一台能够处理多个 IP 服务的 Linux 服务器。随着你对 Linux 的深入学习，你会很快发现，那些在 Windows 环境中可能颇具挑战或受限的任务，在 Linux 系统中可以轻松实现。Linux 能够快速安装各种功能和服务，让你的 IP 服务迅速启动并运行起来。

对于习惯使用 Windows 的用户来说，Windows 任务计划程序是一个熟悉的工具。类似地，Linux 也有其对应的任务调度工具，名为 cron，它在没有图形界面的情况下运行。与 Windows 任务计划程序不同，cron 由于没有图形用户界面，因此更简单、更可靠、更轻量。它是 Linux 默认的任务调度工具，允许执行原生 Linux 命令，并设置诸如 Python 脚本之类的应用程序按指定时间间隔运行。

熟练的 Linux 系统管理员会广泛使用基于 shell 的自动化脚本或其他编程语言来执行系统监控和备份相关的任务。在 Linux 中，实现此目的不可或缺的工具就是 cron，它相当于 Windows 任务计划程序的功能。当你完成 Python 应用程序（脚本）的编写后，了解如何安排它们在特定时间和间隔执行就变得至关重要。因此，掌握使用 cron 管理计划任务非常关键。虽然对于 IT 预算充足的公司来说，有现成的任务调度器可用，但利用免费且开源的工具是明智的选择，尤其是当公司能够雇佣像你这样聪明且技术娴熟的专业人士时。

本节将指导你在 Ubuntu 和 Fedora 系统中使用 cron 来调度任务。虽然基本语法几乎相同，但两者之间存在足够多的差异，因此需要针对每个系统进行单独处理。

### Ubuntu LTS 任务调度器：crontab

在 Ubuntu 服务器上，任务调度器被称为 crontab。你将创建一个基本的 Python 问候应用程序，以熟悉使用 Ubuntu 的 crontab 进行任务调度。这些指令将在你的 `u22s1` 虚拟服务器上执行（见图 4-17）。你在调度简单脚本时学到的知识，可以轻松应用于调度更复杂的脚本。脚本的复杂性并不会显著影响任务调度的过程。请专注于掌握 cron 的内部工作原理；一旦你理解了基本的 cron 语法，设置脚本调度就仍然是一项相对简单的任务。完成本节任务，你只需要能够访问你的 Ubuntu 服务器即可。



| **#** | **任务** |
| --- | --- |
| ① | 创建一个新目录来存放你的脚本，编写用于 crontab 测试的三行 Python 代码，并将其保存为 `print_hello_friend.py`。你可以修改脚本中的问候语。在此，你需要从 `datetime` 库中导入 `datatime` 模块，并在打印问候语之前添加 `print (datetime.now())` 语句。因为我来自澳大利亚，我最喜欢的问候语是“G’day mate!”`jdoe@u22s1:~$` **cd ch4_cron**`jdoe@u22s1:~/ch4_cron$` **nano print_hello_friend.py**`jdoe@u22s1:~/ch4_cron$` **cat print_hello_friend.py****from datetime import datetime****print(datetime.now())****print("G'day Mate!")** |
| ② | 接下来，运行一次代码，检查它是否打印出了时间和你自定义的“问候”语句。`jdoe@u22s1:~/ch4_cron$` **python print_hello_friend.py**`2023-11-08 22:01:47.024040``G'day Mate!` |
| ③ | 现在你将使用 crontab 来调度此 Python 代码的执行。在创建调度之前，你将快速学习如何使用 crontab。首先，你需要决定是以普通用户身份还是以 root 用户身份运行脚本。其次，确定你是想以非可执行文件的形式运行 Python 代码，还是在运行前将其更改为可执行格式。你已经学会了如何在 Linux 服务器上将非可执行文件转换为可执行文件。如果你选择以非 root Linux 用户身份运行 crontab，则必须使用 `sudo` 作为前缀来执行 `crontab -e` 命令。这意味着要输入 `sudo crontab -e`。但是，如果你决定以 root 用户身份运行 `crontab`，则无需使用 `sudo` 命令。`3a. 非 root 用户 crontab 调度执行``jdoe@u22s1:~/ch4_cron$` **sudo crontab -e** `# 暂时不要运行此命令。``[sudo] password for jdoe:` *************`或者``3b. root 用户 crontab 调度执行``jdoe@u22s1:~/ch4_cron$` **crontab -e** `# 暂时不要运行此命令。` |
| ④ | 为确保 cron 能准确执行你的脚本，验证 Python 可执行文件的位置至关重要。首先，运行 `which python3` 命令来确认目录。先执行 `python -V` 命令以显示你的 Python 版本。随后，使用 `which python3`；输出将显示指向 `/usr/bin/python3` 并连接到 `python3.10` 的符号链接。这意味着无论你使用 `/usr/bin/python3` 还是 `usr/bin/python3.10`，两者都会指向 `/usr/bin/python3.10`。以下是命令输出和软链接的示例：`jdoe@u22s1:~/ch4_cron$` **python -V**`Python 3.10.12``jdoe@u22s1:~/ch4_cron$` **which python3**`/usr/bin/python3.10``jdoe@u22s1:~/ch4_cron$ sudo ls -lh /usr/bin/python*``lrwxrwxrwx 1 root root   10 Aug 18  2022 /usr/bin/python3 -> python3.10 #软链接到 Python3.10``lrwxrwxrwx 1 root root   17 Aug 18  2022 /usr/bin/python3-config -> python3.10-config``-rwxr-xr-x 1 root root  960 Jan 25  2023 /usr/bin/python3-futurize``-rwxr-xr-x 1 root root  964 Jan 25  2023 /usr/bin/python3-pasteurize``-rwxr-xr-x 1 root root 5.7M Jun 11 15:26 /usr/bin/python3.10``lrwxrwxrwx 1 root root   34 Jun 11 15:26 /usr/bin/python3.10-config -> x86_64-linux-gnu-python3.10-config`此外，使用 `pwd` 命令检查你的 Python 脚本所在的工作目录，因为你很快将需要此信息来调度你的代码。`jdoe@u22s1:~/ch4_cron$` **pwd**`/home/jdoe/ch4_cron`确保这些细节准确无误，将帮助你使用 cron 有效地调度你的 Python 代码。 |
| ⑤ | 接下来，执行 `crontab -e` 命令以访问 crontab 调度器。`jdoe` 用户拥有 sudo 权限，可以在不使用 `sudo` 的情况下运行此命令。首次使用 `crontab -e` 时，会出现提示让你选择首选的文本编辑器。选择最简单或推荐的选项，即 nano 文本编辑器（选项 1）。`jdoe@u22s1:~/ch4_cron$` **crontab -e** `# 运行此命令。``no crontab for jdoe - using an empty one``Select an editor.  To change later, run 'select-editor'.``1\. /bin/nano        <---- 最简单``2\. /usr/bin/vim.basic``3\. /usr/bin/vim.tiny``4\. /bin/ed``Choose 1-4 [1]:` **1** |
| ⑥ | 一旦你为 crontab 调度器选择了 nano 作为文本编辑器，按回车键打开 crontab 调度器文件。快速浏览内容，并将光标定位到文件的最后一行。在文件末尾输入以粗体标记的确切文本，然后使用 Ctrl+S 保存文件，接着按 Ctrl+X 退出 crontab。cron 时间格式的具体细节将在后面介绍，因此你现在无需解读每一行或每个字符。目前，最好的方法是先亲自尝试。请注意，第一次就做对可能有点挑战，但请完全按照此处所示输入 cron 配置：*[...为简洁起见省略]**** * * * * /usr/bin/python3 /home/jdoe/ch4_cron/print_hello_friend.py >> /home/jdoe/ch4_cron/cron.log**此行将每分钟执行一次 Python 脚本，并将输出追加到当前工作目录下的 `cron.log` 文件中。 |
| ⑦ | 接下来，等待一到两分钟。你应该会看到一个名为 `cron.log` 的日志文件在你的 `/home/jdoe/ch4_cron` 目录下自动创建。`jdoe@u22s1:~/ch4_cron$ ls -lh``total 12K``-rw-rw-r-- 1 jdoe jdoe  39 Nov  8 22:35 cron.log``-rw-rw-r-- 1 jdoe jdoe  73 Nov  8 22:01 print_hello_friend.py``-rw-rw-r-- 1 jdoe jdoe 965 Nov  6 21:24 save_configs.py`使用 `cat` 命令检查 `cron.log` 文件，以确认 crontab 是否正常运行。你会看到 cron 作业每分钟都在运行，并且问候语被记录在 `cron.log` 文件中。所以，现在你已经了解到 `crontab –e` 中的五个星号 (`* * * * *`) 表示每分钟执行一次。`jdoe@u22s1:~/ch4_cron$` **cat cron.log**`2023-11-08 22:35:01.832670``G'day Mate!``2023-11-08 22:36:01.890324``G'day Mate!` |
| ⑧ | 要检查你的 cron 作业，请按演示执行 `crontab -l` 命令。如果你当前已以该用户身份登录，则指定用户是可选的。`jdoe@u22s1:~/ch4_cron$` **crontab -l***[...为简洁起见省略]*`# m h  dom mon dow   command``* * * * * /usr/bin/python3 /home/jdoe/ch4_cron/print_hello_friend.py >> /home/jdoe/ch4_cron/cron.log`请注意，root 用户下可能没有 cron 作业，因此，使用此命令检查另一个用户的 cron 调度。`jdoe@u22s1:~/ch4_cron$` **sudo crontab -u root -l**`[sudo] password for jdoe`**:************`no crontab for root` |
| ⑨ | 如果你需要监督另一个用户的 cron 作业，请使用 `sudo crontab -u user_name -l` 命令。要调整时间间隔或禁用另一个用户的 cron 作业，请使用 `sudo crontab -u user_name -e` 进行必要的时间调整。当该用户没有任何 cron 作业时，系统将返回一条消息，显示 `no` `crontab for user_name`。`jdoe@u22s1:~/ch4_cron$` **sudo crontab -u pyadmin -e**`jdoe@u22s1:~/ch4_cron$` **sudo crontab -u pyadmin -l**`no crontab for pyadmin` |
| ⑩ | 最后，要取消（停用）当前正在运行的 crontab 调度，请使用 `crontab -e` 打开调度器文件，在特定 cron 任务行前添加 `#`，或删除该行，然后保存文件。通过放置 `#` 键来停用打印问候语朋友的作业。`jdoe@u22s1:~/ch4_cron$` **crontab -e***[...为简洁起见省略]*`# m h  dom mon dow   command`**#** `* * * * * /usr/bin/python3 /home/jdoe/ch4_cron/print_hello_friend.py >> /home/jdoe/ch4_cron/cron.log` |
| ⑪ | 控制 crontab 的 cron 作业的另一种方法是使用 service 或 systemd (`systemctl`) 命令来停止/启动/重启 crontab 服务。`11a. 使用 Service 命令 (SysV Init) – 向后兼容方法``jdoe@u22s1:~/ch4_cron$` **sudo service cron** `# 按 <Enter> 键，不带服务状态``* Usage: /etc/init.d/cron {start&#124;stop&#124;status&#124;restart&#124;reload&#124;force-reload}``jdoe@u22s1:~/ch4_cron$` **sudo service cron stop** `# 停止 cron 服务``或者``11b. 使用` `Systemd (systemctl 命令)` `– 现代方法``jdoe@u22s1:~/ch4_cron$` **sudo systemctl status** `# 按 <Enter> 键，不带特定服务名称` |
|   | *[...为简洁起见省略]*             ├─`systemd-udevd.service`             │ └─`554 /lib/systemd/systemd-udevd`             ├─`cron.service`             │ └─`2163 /usr/sbin/cron -f -P`             ├─`nginx.service`*[…为简洁起见省略]*`jdoe@u22s1:~/ch4_cron$` **sudo systemctl stop cron** `# 停止 cron 服务`在 Ubuntu 中，service (`SysV Init`) 通过 `/etc/init.d/` 管理服务，简单且向后兼容。`systemctl` (`systemd`) 更先进，在现代 Ubuntu（15.04 及更高版本）中使用 `/lib/systemd/system/`，提供强大且广泛的服务控制和管理功能，并具有额外的特性和功能。 |



![](img/563130_2_En_4_Fig17_HTML.jpg)

Ubuntu Server u22s1 的图标，其默认 IP 地址为 192.168.127.20。

图 4-17

Ubuntu Server, u22s1

提示理解 cron 中的输出重定向：'>>' 与 '>'：追加与覆盖

在第 6 步中，每次 cron 任务运行并执行脚本时，都会将活动记录到 `cron.log` 文件中。但两个右箭头或大于号 (>>) 是什么意思？使用单个箭头 (>) 时会发生什么？请亲自尝试并亲眼验证。让我们来探讨一下区别。

使用两个箭头会将日志追加到下一行，保留之前的内容。

```
* * * * * /usr/bin/python3.8 /home/jdoe/my_cron/print_hello_friend.py >> /home/jdoe/my_cron/cron.log
jdoe@u22s1:~/ch4_cron$ cat cron.log
2023-11-08 22:35:01.832670
G'day Mate!
2023-11-08 22:36:01.890324
G'day Mate!
[…为简洁起见省略]
2023-11-09 08:00:01.936278
G'day Mate!
2023-11-09 08:01:02.042657
G'day Mate
```

使用单个箭头会覆盖文件，仅捕获最近一次执行的结果：

```
* * * * * /usr/bin/python3.8 /home/jdoe/my_cron/print_hello_friend.py > /home/jdoe/my_cron/cron.log
jdoe@u22s1:~/ch4_cron$ cat cron.log
2023-11-09 08:01:02.042657
G'day Mate
```

### Fedora 任务调度器：crond

Fedora 和 Ubuntu 的 cron 版本之间存在细微差异。由于 Red Hat 和 Debian 衍生版 Linux 操作系统在企业 IT 生态系统中的普遍性，熟练掌握两者至关重要。Fe**d**ora 的 cron**d** 类似于 Ubun**t**u 的 cron**t**ab，需要熟悉其用法。请按照 Fedora 服务器上的说明来掌握 crond 的使用。要完成这些任务，请通过 SSH 登录到 `f38s1`。确保实验拓扑中的路由器和交换机处于活动状态，如图 4-18 所示。



| **#** | **任务** |
| --- | --- |
| ① | 在上一章中，你学习了如何探测特定端口（端口 22）。现在，你将探索如何使用 Python 脚本从 Linux 服务器 ping 一个 IP 地址。让我们生成一个基本的 ICMP ping 脚本，用于 ping 网络中的所有 IP 地址，并将活动记录到 `cron.log` 文件中。这次，你将创建一个名为 `ip_addresses.txt` 的外部文本文件，用于读取每个设备的 IP 地址，随后执行三次 ping 操作，并将活动记录到 `cron.log` 文件中。按照以下说明创建两个文件：`ip_addresses.txt` 和 `ping_sweep1.py`：`[jdoe@f38s1 ~]$` **mkdir ch4_ping_sweeper && cd ch4_ping_sweeper**`[jdoe@f38s1 ch4_ping_sweeper]$` **nano ip_addresses.txt**`[jdoe@f38s1 ch4_ping_sweeper]$` **cat ip_addresses.txt**`192.168.127.3``192.168.127.4``192.168.127.101``192.168.127.102``192.168.127.133` |
|   | 要大量练习编码，你需要亲自输入这段 Python 代码。该脚本会显示当前时间，并对每个 IP 地址执行三次 ping 操作。如果 IP 在网络中，则打印 `IP is reachable`；否则，打印 `IP is either offline or ICMP is filtered`。`[jdoe@f38s1 ch4_ping_sweeper]$` **nano ping_sweep1.py**`[jdoe@f38s1 ch4_ping_sweeper]$` **cat ping_sweep1.py****#!/usr/bin/python3** `# shebang 行`**import os**  `# 导入 os 模块`**import datetime**  `# 导入 datetime 模块`**with open("/home/jdoe/ch4_ping_sweeper/ip_addresses.txt", "r") as ip_addresses:**  `# 打开并读取文件`**    print("-" * 80**`)  # 打印分隔线`**    print(datetime.datetime.now())**  `# 显示当前时间`**    for ip_add in ip_addresses:**  `# 遍历 IP 地址`**        ip = ip_add.strip()**  `# 移除空白字符`**        rep = os.system('ping -c 3 ' + ip)**  `# 发送 3 次 ping`**        if rep == 0:**  `# 检查 ping 响应`**            print(f"{ip} is reachable.")**  `# 显示可达的 IP`**        else:****            print(f"{ip} is either offline or ICMP is filtered.")**  `# 显示状态`**    print("-" * 80)**  `# 打印分隔线`**    print("All tasks completed.")**  `# 显示任务完成` |
| ② | 如果你执行脚本进行验证，并且所有设备都在线，那么你应该会从 `ip_addresses.txt` 文件中的所有网络设备收到响应。`[jdoe@f38s1 ch4_ping_sweeper]$` **python ping_sweep1.py***[……为简洁起见省略]*`192.168.127.102 is reachable.``PING 192.168.127.133 (192.168.127.133) 56(84) bytes of data.``64 bytes from 192.168.127.133: icmp_seq=1 ttl=255 time=4.43 ms``64 bytes from 192.168.127.133: icmp_seq=2 ttl=255 time=9.79 ms``64 bytes from 192.168.127.133: icmp_seq=3 ttl=255 time=7.13 ms``--- 192.168.127.133 ping statistics ---``3 packets transmitted, 3 received, 0% packet loss, time 2004ms``rtt min/avg/max/mdev = 4.431/7.114/9.786/2.186 ms``192.168.127.133 is reachable.``---------------------------------------------------------------------``All tasks completed.` |
| ③ | 此时，将 Python 脚本转换为可执行文件，以便在 crond 中简化调度。首先，验证脚本的用户权限。使用 `chmod +x` 命令启用文件执行，然后重新检查权限。执行 `chmod` 命令后，文件颜色应变为绿色，并且文件属性中会添加 `x`。`[jdoe@f38s1 ch4_ping_sweeper]$` **ls -lh**`total 8.0K``-rw-r--r--. 1 jdoe jdoe  76 Nov  9 09:22 ip_addresses.txt``-rw-r--r--. 1 jdoe jdoe 458 Nov  9 09:23 ping_sweep1.py``[jdoe@f38s1 ch4_ping_sweeper]$` **chmod +x ping_sweep1.py**`[jdoe@f38s1 ch4_ping_sweeper]$` **ls -lh**`total 8.0K``-rw-r--r--. 1 jdoe jdoe  76 Nov  9 09:22 ip_addresses.txt``-rwxr-xr-x. 1 jdoe jdoe 458 Nov  9 09:23 ping_sweep1.py` |
| ④ | Fedora 的 crond 与 Ubuntu 的 crontab 有两个显著区别。第一个明显的区别是名称，并且当需要在 Fedora 上重新安装 cron 时，必须使用名称 `sudo yum install cronie` 来安装 crond。你可以使用 `rpm -q cronie` 命令检查 Fedora 上 crond 的版本。`[jdoe@f38s1 ch4_ping_sweeper]$` **rpm -q cronie**`cronie-1.6.1-4.fc38.x86_64`第二个区别是 cron 任务的调度位置。与 Ubuntu 不同，Fedora 的 crond 直接在 `/etc/crontab` 文件中调度任务，如下所示（见图 4-19）：`[jdoe@f38s1 ch4_ping_sweeper]$` **ls -lh /etc/crontab**`-rw-r--r--. 1 root root 451 Jan 19  2023 /etc/crontab``[jdoe@f38s1 ch4_ping_sweeper]$` **cat /etc/crontab**![](img/563130_2_En_4_Fig19_HTML.jpg)Fedora crond 任务调度截图。它直接在 crontab 文件中进行调度。给出了包含时间详细信息的任务定义示例。图 4-19Fedora，cat /etc/crontab 输出 |
| ⑤ | 随后，执行 `systemctl status crond` 命令以验证 crond 服务的运行状态。`[jdoe@f38s1 ch4_ping_sweeper]$` **systemctl status crond**● `crond.service - 命令调度器``Loaded: loaded (/usr/lib/systemd/system/crond.service; enabled; preset: enabled)``Drop-In: /usr/lib/systemd/system/service.d`            └─`10-timeout-abort.conf` |
|   | `Active: active (running) since Thu 2023-11-09 09:17:44 AEDT; 16min ago``Main PID: 946 (crond)``Tasks: 1 (limit: 4632)``Memory: 1.0M``CPU: 16ms``CGroup: /system.slice/crond.service`            └─`946 /usr/sbin/crond -n`*[……为简洁起见省略]* |
| ⑥ | 在 Fedora crond 上调度 shell 命令或 Python 脚本时，你可以使用不同的格式配置和调度 cron 命令。例如，就像之前的 Ubuntu 示例一样，你可以使用完整路径方法来调度 cron 任务。在 Fedora 中，相同的方法同样有效，如下所示：`[jdoe@f38s1 ch4_ping_sweeper]$` **ls -lh /usr/bin/python***`lrwxrwxrwx. 1 root root    9 Feb  8  2023 /usr/bin/python -> ./python3``lrwxrwxrwx. 1 root root   10 Feb  8  2023 /usr/bin/python3 -> python3.11``-rwxr-xr-x. 1 root root  16K Feb  8  2023 /usr/bin/python3.11``-rwxr-xr-x. 1 root root 2.5K Jan 20  2023 /usr/bin/python-argcomplete-check-easy-install-script``-rwxr-xr-x. 1 root root  387 Jan 20  2023 /usr/bin/python-argcomplete-tcsh``[jdoe@f38s1 ch4_ping_sweeper]$` **which python**`/usr/bin/python``[jdoe@f38s1 ch4_ping_sweeper]$` **python -V**`Python 3.11.2` |
|   | 这里，你将 Python 脚本设为可执行文件，并在不指定应用程序位置的情况下运行它。你的 Python 脚本必须包含第一行 shebang 行（`#!/usr/bin/python3`）。另外，请注意，你必须指定一个用户来运行该脚本；因为 `/etc/crontab` 是一个 root 用户文件，最简单的方法是以 root 用户身份运行该脚本，因此当你调度任务时，请确保指定 root 用户，以便 cron 任务成功运行。现在，打开 `etc/crontab`，并调度你的 ICMP 脚本，使其每五分钟向实验室中的所有路由器和交换机发送 ping 请求。`*/5 * * * *` 表示每五分钟（见图 4-20）。该脚本将在第 0、5、10、15、20、25、30、35、40、45、50、55 分钟运行，然后再次在第 0 或 60 分钟运行，直到你暂停或删除该 cron 任务。`[jdoe@f38s1 ch4_ping_sweeper]$` **pwd**`/home/jdoe/ch4_ping_sweeper``[jdoe@f38s1 ch4_ping_sweeper]$` **sudo nano /etc/crontab**`[sudo] password for jdoe:`  *************[……为简洁起见省略]****/5 * * * * root /usr/bin/python /home/jdoe/ch4_ping_sweeper/ping_sweep1.py >> /home/jdoe/ch4_ping_sweeper/cron.log 2>&1**![](img/563130_2_En_4_Fig20_HTML.jpg)Fedora crond 任务调度截图。它直接在 crontab 文件中调度任务。脚本设置为每五分钟向所有路由器和交换机发送 ping 请求。图 4-20Fedora，cat /etc/crontab 任务调度 |
| ⑦ | 最后，等待五分钟。当调度的任务执行时，它会自动创建一个名为 `cron.log` 的文件。文件出现后，在当前工作目录下打开 `cron.log` 文件，并检查通信检查任务是否每五分钟执行一次。`[jdoe@f38s1 ch4_ping_sweeper]$` **ls -lh**`total 12K``-rw-r--r--. 1 root      root      3.2K Jan 13 15:35 cron.log # 新创建的文件``-rw-rw-r--. 1 jdoe jdoe  110 Jan 13 15:03 ip_addresses.txt``-rwxrwxr-x. 1 jdoe jdoe  886 Jan 13 15:35 ping_sweep1.py``[jdoe@f38s1 ch4_ping_sweeper]$` **cat cron.log***[……为简洁起见省略]*`--- 192.168.127.102 ping statistics ---``3 packets transmitted, 3 received, 0% packet loss, time 2003ms``rtt min/avg/max/mdev = 27.076/36.783/54.996/12.887 ms``PING 192.168.127.133 (192.168.127.133) 56(84) bytes of data.``64 bytes from 192.168.127.133: icmp_seq=1 ttl=255 time=10.5 ms``64 bytes from 192.168.127.133: icmp_seq=2 ttl=255 time=10.6 ms``64 bytes from 192.168.127.133: icmp_seq=3 ttl=255 time=6.59 ms``--- 192.168.127.133 ping statistics ---``3 packets transmitted, 3 received, 0% packet loss, time 2004ms``rtt min/avg/max/mdev = 6.590/9.218/10.561/1.858 ms``---------------------------------------------------------------------``2023-11-09 22:10:02.011644``192.168.127.3 is reachable.``192.168.127.4 is reachable.``192.168.127.101 is reachable.``192.168.127.102 is reachable.``192.168.127.133 is reachable.``---------------------------------------------------------------------``All tasks completed.` |
| ⑧ | 在本实验结束时，请务必返回 `/etc/crontab` 文件，并在该行开头添加 `#` 以停用它。你也可以选择删除该行，然后保存更改。`# */5 * * * * root /usr/bin/python /home/jdoe/ch4_ping_sweeper/ping_sweep1.py >> /home/jdoe/ch4_ping_sweeper/cron.log 2>&1` |



![](img/563130_2_En_4_Fig18_HTML.jpg)

一个 VMware 虚拟化网络拓扑图。顶部是一个 VMware Net 服务器，下方是连接的设备和交换机。

图 4-18

f38s1，crond 实验室所需设备

提示在 Fedora 上安装 crontab 是可选的

开箱即用，crontab 比 crond 更友好。此外，它提供了在不同用户账户下调度 cron 作业的灵活性，对许多用户来说更直观。如果你和我一样，可以选择使用以下 Linux 命令在 Fedora 服务器上安装 crontab。但需要注意的是，在生产环境中，某些较老的 Linux 服务器可能无法连接互联网，因此需要使用 crond 来调度任务。因此，了解两者在不同 Linux 发行版上的区别是有益的。要在你的 Fedora 虚拟机上安装 crontab，请使用以下命令：

```
[jdoe@f38s1 ~]$ sudo dnf update
[jdoe@f38s1 ~]$ sudo dnf install crontabs
[jdoe@f38s1 ~]$ sudo systemctl enable crond.service
[jdoe@f38s1 ~]$ sudo systemctl start crond.service
```

注意：dnf（Dandified YUM），也称为基于 RPM 发行版的下一代包管理工具，正在取代 Fedora、CentOS 和 Red Hat 发行版中较旧的 YUM（Yellowdog Updater, Modified）包管理工具。

接下来，让我们回顾并揭示 cron 作业定义，即五个星号的含义。

### 通过示例学习 cron 作业定义

要有效使用 Linux cron，理解每个 cron 作业行开头的五个星号的含义至关重要。如果你已经熟悉 cron 并了解五个星号的用途及使用方法，那太好了！你可以直接进入下一节。但如果你是 cron 新手，请继续阅读本节，以理解五个星号背后的含义。图 4-21 所示的摘录直接来自 Fedora 的`/etc/crontab`文件，提供了理解命令、脚本或任务如何在 cron 中调度的所有必要信息。

![](img/563130_2_En_4_Fig21_HTML.jpg)

Fedora 的 crond 任务调度截图。它给出了一个作业定义示例，并直接将任务调度到所有路由器和交换机。

图 4-21

Crontab，作业定义示例

为清晰起见，所有练习将基于 crontab（Ubuntu）而非 crond（Fedora），因此请在 Ubuntu 服务器上打开 cron。通常，默认的 cron 作业以五个星号开头。这五个星号对应任务执行的频率，换句话说，就是特定任务的时间和日期间隔。在这五个值之后，是执行特定任务所需的命令（CMD）（见图 4-22）。

![](img/563130_2_En_4_Fig22_HTML.jpg)

Fedora 的 crond 任务调度表截图。列包括分钟、小时、月份中的日期和 CMD 命令。该命令调用一个 cron 时间日志文件。

图 4-22

Cron 作业示例

表 4-1 显示了前面作业定义示例的表格化版本。

表 4-1

Linux crontab：时间单位

| 单位 | 可用值 | 换算 |
| --- | --- | --- |
| **小时中的分钟** | 0–59 分钟 | 1 小时 = 60 分钟 |
| **一天中的小时** | 0–23 小时 | 1 天 = 24 小时 |
| **月份中的日期** | 1–31 天 | 1 个月 = 28–31 天 |
| **月份** | 1–12 或 Jan, Feb, Mar, Apr…Dec | Jan, Feb, Mar, Apr… |
| **星期中的日期** | 0–6 | 1 周 = 7 天 |
| **CMD** | 要运行的命令 | 不适用 |

根据你使用的 Linux 操作系统类型，每个命令可能略有不同，但通常非常相似。如果这些值使用不同的格式，应查阅操作系统发行商提供的文档，了解替代的时间单位变体。接下来，你将查看更多示例，以更好地理解 cron 调度中的作业定义。以下示例涵盖了最常见的作业定义。如果你的需求不同，可以调整表 4-2 中提供的示例，并将其整合到你的 cron 作业调度中。

表 4-2

带解释的 Cron 示例

| # | 示例（括号内为替代方案） | 解释 |
| --- | --- | --- |
| ① | `* * * * *` | 五个星号是默认值，告诉 Linux 系统每分钟执行一次任务。你已经使用五个星号运行过 Python 脚本。 |
| ② | `15 03 25 03 *` | 3 月 25 日 03:15。 |
| ③ | `15 1,13 * * *` | 凌晨 1:15 和下午 1:15。 |
| ④ | `00 07-11 * * *` | 上午 7 点到 11 点之间的整点（每天）。 |
| ⑤ | `00 07-11 * * 1-5` | 与示例 4 相同，但仅在工作日运行（1=周一，至 5=周五）。 |
| ⑥ | `0 2 * * 6,0` | 仅在周六和周日的凌晨 2 点。 |
| ⑦ | `00 23 * * 1``(00 23 * * Mon)` | 周一晚上 11 点。 |
| ⑧ | `0/5 * * * *` | 每 5 分钟一次。 |
| ⑨ | `0/15 * * * *` | 每 15 分钟一次，即每刻钟一次。 |
| ⑩ | `0/30 * * * *` | 每 30 分钟一次，即每半小时一次。 |
| ⑪ | `0 0 * 1/1 *` | 每月第一天的午夜。 |
| ⑫ | `0/10 * * * 0  (0,10,20,30,40,50 * * * 0)` | 每 10 分钟一次；较新 cron 版本支持。每 10 分钟一次；较旧 cron 版本支持。 |
| ⑬ | `@reboot` | 重启后。 |
| ⑭ | `@hourly``(0 * * * *)` | 在第 0 分钟。 |
| ⑮ | `@daily``(@midnight)``(0 0 * * *)` | 在 00:00（午夜）。 |
| ⑯ | `@weekly``(0 0 * * 0)` | 每周日午夜。 |
| ⑰ | `@monthly``(0 0 1 * *)` | 每月第一天的午夜。 |
| ⑱ | `@yearly``(@annually)``(0 0 1 1 *)` | 每年 1 月 1 日的午夜。 |

扩展知识

**解锁 cron 的秘密和实际应用**

更详细的 cron 描述也可以在维基百科上找到。你可以通过访问以下维基百科网站了解更多关于 cron 及其使用方法的信息。

网址：[`https://en.wikipedia.org/wiki/Cron`](https://en.wikipedia.org/wiki/Cron)

花些时间访问以下网站。你可以通过使用这里列出的 cron 生成器网站之一，了解更多关于如何实际使用 cron 的信息：

网址：[`http://www.cronmaker.com/`](http://www.cronmaker.com/)

网址：[`https://crontab.guru/`](https://crontab.guru/)

在本节中，你使用 Linux cron 配置并完成了简单 Python 脚本的调度，然后通过示例学习了五个星号背后的含义。此时，无需死记硬背 cron 定义；你可以随时返回此页面作为参考。此外，在后面的实验中，你将应用这里学到的知识，调度你的 cron 作业来执行特定任务的 Python 脚本。

在下一章中，你将学习 SNMP 基础知识，为第 6 章中 Python 和 SNMPv3 应用程序的开发做准备。这一基础理解将为后续用 Python 创建一个简单的 SNMPv3 监控应用程序铺平道路。



## 总结

在完成第 4 章的学习后，你已经熟练掌握了 Python 网络自动化实验的复杂性，并深入了解了 cron 的世界。现在，凭借这些知识，你可以无缝地将 Python 应用程序安排在特定时间或间隔执行，从而灵活地在工作时间之外运行任务，同时不影响你应得的休息。强大的工具 cron，作为一个免费且开源的任务调度器，凸显了尽可能集成开源工具的价值。从模拟路由器故障到优化网络恢复策略，每个实验都强化了你的实践洞察力。对 Linux 调度器 cron 的探索是全面的，涵盖了 Ubuntu LTS 任务调度器（crontab）和 Fedora 任务调度器（crond）。你的动手实践，包括克隆 GNS3 项目和执行实验优化前置任务，奠定了坚实的基础。通过示例掌握 cron 作业定义，进一步磨练了你的技能。展望第 5 章，值得注意的是，网络自动化之旅的下一阶段将深入探讨 SNMP 系统监控与 Python 脚本交互之间的动态关系，这预示着你在不断发展的 ICT 领域中 Python 探索将无缝过渡到下一阶段。

