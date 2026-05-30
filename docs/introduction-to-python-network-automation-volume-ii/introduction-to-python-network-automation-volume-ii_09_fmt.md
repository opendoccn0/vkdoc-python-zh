# 9. Cisco IOS-XE 升级工具开发 第一部分

本章重点介绍对 Cisco IOS-XE 升级至关重要的关键工具的制作，以满足工程师的逻辑和操作需求。从工具开发 1 开始，您将通过网络连通性和套接字验证建立可靠的连接。工具开发 2 强调通过登录凭据和用户输入收集实现安全访问。工具开发 3 提取关键数据，检索新 IOS 文件名和 MD5 值，而工具开发 4 则验证新 IOS 的完整性。为解决空间限制问题，工具开发 5 评估 Cisco 路由器上的闪存大小。最后，工具开发 6 为运行配置和路由表提供备份。这些工具是基础性的，构成了主要 IOS 升级工具的支柱。它们帮助工程师从手动任务过渡到代码编写，遵循基础设施即代码（IaC）原则，并确保速度、准确性和无缝的网络操作。

![](img/563130_2_En_9_Figa_HTML.jpg)

一行从 1 到 5 的数字。一个类似 Python 的指针指向 5。

## 使用 Python 掌握 Cisco IOS 升级：网络工程师综合指南

各企业网络供应商的操作系统升级术语和流程可能有所不同，但准备、升级和升级后验证这些基本步骤在整个行业中是一致的。在从第 8 章到第 11 章的探索中，你将深入研究这些操作系统升级流程，并特别关注 Cisco 路由器。自 20 世纪 90 年代以来，Cisco 一直保持着在企业网络领域的重要地位，是互联网和云基础设施的关键支柱。这里的重点围绕 Cisco 的 IOS-XE 操作系统展开，利用 Cisco Catalyst 8000v 镜像来演示和练习网络设备的操作系统升级过程。在第 11 章结束时，你将能够使用 Python 脚本升级 Cisco 路由器，并且所获得的见解可以扩展到各种网络供应商的操作系统升级和补丁流程，旨在将当前的手动工程流程自动化成一行行代码。

过渡到开发阶段，你的目标是创建一系列 Python 工具，如同搭积木一般，最终在下一章中形成一个完整的网络自动化应用程序。为了启动这个过程，你将从讨论将信息输入脚本的方法开始，将其转换为 Python 变量和参数。你有三种途径将用户和设备信息输入到 Cisco IOS XE 升级应用程序中。首先，你可以使用一个交互式信息收集工具，实时收集用户和设备的详细信息。其次，在交互式收集用户登录信息的同时，你可以从文本、Excel、CSV 或数据库等文件中读取设备数据。第三，一种选择是从文件或数据库中检索所有详细信息。关于安全性，在生产环境中从不安全的文本文件中检索敏感凭据的潜在威胁是巨大的。考虑实施一个加密的密码库来保护网络上的凭据至关重要，尽管这超出了本书的讨论范围。相反，我鼓励你寻找更安全的用户交互工具。为了综合这些知识，你将为此应用程序选择第二种信息输入方法。在这里，你将通过交互式会话获取用户凭据，并使用 `pandas` 模块从 CSV 文件中获取设备信息。

### 扩展你的知识

**编码效率与所有权：平衡效率与责任**

2022 年 11 月，像 ChatGPT 这样的对话式 AI 工具向公众推出，标志着编码领域的一个重要里程碑。传统上，编码和应用程序开发需要对编程语言有深入的理解和丰富的经验，开发者从头开始编写代码或修改来自多个来源的现有代码。然而，这些 AI 驱动的机器人（包括后续发布的 Bard（2023 年 3 月）、Claude（2023 年 3 月）和 Bing AI（2023 年 5 月））的可访问性，已经使编码大众化。它们使非程序员也能参与其中，前提是他们具备基础的理解和明确的目标。这些 AI 工具展现出惊人的效率，通常能生成 95% 的功能性代码，并优化经验不足的代码结构，从而简化编码过程。然而，这种效率对缺乏深入编码知识或对 AI 生成代码缺乏洞察力的开发者构成了挑战。有些人可能会在未建立扎实编码基础的情况下错误地认为自己已经精通，这可能导致对其技能水平产生误解。

尽管如此，这种加速的编码过程强调了理解代码如何影响企业网络中的应用程序和设备的重要性。在企业解决方案自动化的背景下，虽然 AI 加速了开发，但对基础编码知识的扎实掌握仍然至关重要。在实际的企业场景中，开发者和工程师要为其代码的性能和结果负责。拥有如此强大的工具，无论是免费版还是付费版，都凸显了找到微妙平衡的必要性。即使 AI 加速了编码，它也无法取代深入理解编码原则的必要性。重要的是要记住，因为 AI 机器人生成的代码导致重大故障而指责它，是站不住脚的。开发者和工程师即使在利用 AI 驱动的编码时，也必须保持对编码基础的深刻理解。最终，他们要对代码的性能及其对企业系统的影响负责。因此，基础知识和 AI 驱动的编码在当今的编码领域都扮演着关键角色。

要探索关于企业对话式 AI 平台魔力象限的更多详细信息，你可以访问 Gartner 网站，或者在 Google 上搜索“企业对话式 AI 魔力象限”。

[`https://www.gartner.com/doc/reprints?id=1-2CS0JHFG&ct=230306&st=sb`](https://www.gartner.com/doc/reprints?id=1-2CS0JHFG&ct=230306&st=sb)

在本章中，你将使用图 9-1 中列出的设备。在开始开发初始工具之前，请先研究此图。确保 `u22s1` Python 服务器以及 `c8KV01` 和 `c8kv02` IOS-XE 路由器已通过 VMware Workstation 17 Pro 开机。此外，在 GNS3 VM 上激活 `R1` (IOS) 路由器，用于开发第一批工具。在初始工具开发之后，你可以关闭 `R1` 以节省主机 PC 上的处理器和内存资源。

![](img/563130_2_En_9_Fig1_HTML.jpg)

一个通过主机 PC 以太网连接到互联网的虚拟化网络架构图。VM net 18 网络将多个设备连接到一台服务器。

图 9-1

第 9 章中使用的设备

### 工具开发 1：网络连通性与套接字验证工具

网络工程师不断努力维护其网络中各种 IP 设备、应用程序和用户之间的连通性，旨在最小化或消除任何网络中断。早在网络可编程性、基础设施即代码 (IaC) 或网络自动化成为热门话题之前，每个有韧性的网络化组织都优先考虑其管理网络的安全性和稳定性。在编写脚本化的网络自动化应用程序时，首要关注点仍然是网络稳定性和安全性，这要求开发者遵守最佳的网络和安全实践。同时具备网络和编程最佳实践的能力对于创建健壮的网络自动化应用程序至关重要。然而，由于你仍处于旅程的初始阶段，本实验和下一个实验将探讨开发网络工具片段的不同方法，这些片段将被组合起来用于 Cisco 路由器升级。

最初的重点是开发一个网络连通性工具。虽然之前介绍过一个类似的工具，但你的目标是重构代码，增强其功能。该工具用于测试服务器 (`u22s1`) 和两个路由器 (`c8kv01` 和 `c8kv02`) 之间的通信。ICMP (ping) 和套接字 (端口) 扫描是每个网络工程师的基本任务，你的应用程序将用 Python 代码替换终端控制台中的这些手动任务。在此过程中，你将通过反复回顾和改进同一段代码来完善 ICMP 应用程序。本章开发的应用程序将无缝集成到最后一章的最终 Cisco IOS 升级应用程序中。这里开发的大多数工具都可以作为独立的简单工具使用。

### 1. 使用 PuTTY SSH 登录到您的 Python 自动化服务器（`u22s1`），并编写以下代码。您将编写一个 ICMP 脚本，然后编写一个 socket 脚本来测试服务器与路由器之间的网络连接。然后运行并验证这些脚本，并修改它们以改变脚本的流程。这里您将只使用原生的 `os` 和 `socket` 模块；尽管 `scapy` 模块是一个出色的外部工具，但原生工具也能实现您的目标，因此您将使用开箱即用的工具。

```bash
jdoe@u22s1:~$ mkdir ch9_tools_dev1 && cd ch9_tools_dev1
jdoe@u22s1:~/ch9_tools_dev1$ mkdir tool1_ping && cd tool1_ping
jdoe@u22s1:~/ch9_tools_dev1/tool1_ping$ nano ping_1.py
jdoe@u22s1:~/ch9_tools_dev1/tool1_ping$ cat ping_1.py
```

```python
import os

device_list = ['192.168.127.111', '192.168.127.222']

for ip in device_list:  # for loop for IP address
    if len(ip) != 0:  # Only run this part of the script if the list is not empty
        print(f'Sending icmp packets to {ip}')  # Informational
        resp = os.system(f'ping -c 3 {ip}')  # send ICMP packets 4 times
        if resp == 0:  # If on the network (pingable), run this script
            print(f'{ip} is on the network.')  # Informational
            print('-'*79)  # Line divider
        else:
            print(f'{ip} is unreachable.')  # Informational
            print('-'*79)  # Line divider
    else:
        exit()  # If not on the network, exit application
```

### 2. 如果您的服务器可以与两个路由器通信并运行之前的脚本，您应该在 SSH 控制台上看到类似的结果。运行 `python ping_1.py`。结果将如下所示：

```bash
jdoe@u22s1:~/ch9_tools_dev1/tool1_ping$ python ping_1.py
```

```
Sending ICMP packets to 192.168.127.111
PING 192.168.127.111 (192.168.127.111) 56(84) bytes of data.
64 bytes from 192.168.127.111: icmp_seq=2 ttl=255 time=0.667 ms
[...omitted for brevity]
------------------------------------------------------------------
Sending ICMP packets to 192.168.127.222
PING 192.168.127.222 (192.168.127.222) 56(84) bytes of data.
64 bytes from 192.168.127.222: icmp_seq=2 ttl=255 time=1.14 ms
[...omitted for brevity]
```

### 3. 在这一步中，您将把 `device_list` 从 `['192.168.127.111', '192.168.127.222']` 更新为 `['10.10.10.1', '192.168.127.111', '192.172.1.33', '192.168.127.222']`。新增的 IP 地址 `10.10.10.1` 和 `192.172.1.33` 是虚拟地址，在网络中并不存在。您将利用这个修订后的列表进行迭代并优化我们的脚本。通过此增强，如果设备可达（可 ping 通），脚本会将该 IP 地址添加到一个名为 `reachable_ips` 的新列表中。反之，如果 IP 地址不可达，它们将被添加到一个名为 `unreachable_ips` 的新列表中。在生产网络环境中，可能会出现各种问题。处理单个设备意味着专注于该特定设备；因此，如果它无法远程访问，任何升级或故障排除都将暂停，直到连接恢复。然而，同时处理多个设备并遇到少数离线设备不应停止整个流程。使用 ICMP 工具区分可达和不可达的 IP 至关重要，这使您能够相应地分离 IP 地址并将其管理到不同的列表中。

```bash
jdoe@u22s1:~/ch9_tools_dev1/tool1_ping$ cp ping_1.py ping_2.py
jdoe@u22s1:~/ch9_tools_dev1/tool1_ping$ nano ping_2.py
jdoe@u22s1:~/ch9_tools_dev1/tool1_ping$ cat ping_2.py
```

```python
import os

device_list = ['10.10.10.1', '192.168.127.111', '192.172.1.33', '192.168.127.222']
reachable_ips = []  # Define a blank list for reachable IPs
unreachable_ips = []  # Define a blank list for unreachable IPs

for ip in device_list:
    if len(ip) != 0:
        print(f'Sending ICMP packets to {ip}')  # Display information about the IP being pinged
        resp = os.system(f'ping -c 3 {ip}')  # Ping the IP address
        if resp == 0:
            reachable_ips.append(ip)  # Append the IP to reachable_ips list if reachable
            print('-' * 79)  # Display a divider for readability
        else:
            unreachable_ips.append(ip)  # Append the IP to unreachable_ips list if unreachable
            print('-' * 79)  # Display a divider for readability
    else:
        exit()

print("Reachable IPs: ", reachable_ips)  # Print list of reachable IPs
print("Unreachable IPs: ", unreachable_ips)  # Print list of unreachable IPs
```

| ④ | 现在运行 `python3 ping_2.py` 命令。您应该会得到类似这样的结果：
```
jdoe@u22s1:~/ch9_tools_dev1/tool1_ping$ python ping_2.py
Sending icmp packets to 10.10.10.1
PING 10.10.10.1 (10.10.10.1) 56(84) bytes of data.
--- 10.10.10.1 ping statistics ---
3 packets transmitted, 0 received, 100% packet loss, time 2037ms
[...omitted for brevity]
-------------------------------------------------------------------
Reachable IPs: ['192.168.127.111', '192.168.127.222']
Unreachable IPs: ['10.10.10.1', '192.172.1.33']
```
正如预期，可达的 IP 是 `192.168.127.111` 和 `192.168.127.222`，使您能够继续对这些设备执行脚本。另一方面，不可达的 IP 是 `10.10.10.1` 和 `192.172.1.33`，这也符合预期。在实际生产场景中，如果这些设备本应在网络上但不可达，那么在实施任何更改或升级之前，解决连接问题至关重要。 |

| ⑤ | 将列表作为变量使用很有用，但此信息仅在脚本运行且您坐在控制台前查看时才会显示。请注意，服务器的随机存取存储器只是临时的，Python 的 `print` 语句仅用于方便用户。实际的 Python 脚本并不使用屏幕上打印的内容。如果您希望在脚本由诸如 `cron` 之类的作业调度程序成功运行时访问此信息，则必须将信息写入并保存到文件中。让我们将两个列表写入两个单独的文件中，以备后用。
```
jdoe@u22s1:~/ch9_tools_dev1/tool1_ping$ cp ping_2.py ping_3.py
jdoe@u22s1:~/ch9_tools_dev1/tool1_ping$ nano ping_3.py
jdoe@u22s1:~/ch9_tools_dev1/tool1_ping$ cat ping_3.py
import os
# Define the list of devices
device_list = ['10.10.10.1', 192.168.127.111', '192.172.1.33', '192.168.127.222']
# Open or create a file to store reachable IPs
# reachable_ips = [] # Add '#' to make this line inactive
f1 = open('reachable_ips.txt', 'w+')
# Open or create a file to store unreachable IPs
# unreachable_ips = []# Add '#' to make this line inactive
f2 = open('unreachable_ips.txt', 'w+')
# Loop through each IP in the device list
for ip in device_list:
    # Check if the IP is not empty
    if len(ip) != 0:
        # Display the attempt to send ICMP packets to the IP
        print(f'Sending ICMP packets to {ip}')
        # Send ICMP packets to the IP
        resp = os.system('ping -c 3 ' + ip)
        # Check the response
        if resp == 0:
            # Write reachable IPs to the reachable_ips.txt file
            f1.write(f'{ip}\n')
            # Display separator for readability
            print('-' * 79)
        else:
            # Write unreachable IPs to the unreachable_ips.txt file
            f2.write(f'{ip}\n')
            # Display separator for readability
            print('-' * 79)
    else:
        # Exit the script if the IP is empty
        exit()
# Close the files after writing IPs
f1.close()
f2.close()
``` |

| ⑥ | 运行原始代码的第三个迭代版本，它应该会生成两个文本文件，一个包含可达的 IP 地址，另一个包含不可达的 IP 地址。请注意，为了节省空间，输出已被省略。
```
jdoe@u22s1:~/ch9_tools_dev1/tool1_ping$ ls
ping_1.py ping_2.py ping_3.py
[... output omitted for brevity]
jdoe@u22s1:~/ch9_tools_dev1/tool1_ping$ ls
ping_1.py ping_2.py ping_3.py reachable_ips.txt unreachable_ips.txt
jdoe@u22s1:~/ch9_tools_dev1/tool1_ping$ more reachable_ips.txt
192.168.127.111
192.168.127.222
jdoe@u22s1:~/ch9_tools_dev1/tool1_ping$ more unreachable_ips.txt
10.10.10.1
192.172.1.33
```
至此，您的工具可以测试网络连接，并将 IP 地址分类为在线和离线设备。此外，IP 地址可以保存（记录）在各自的文件中。 |

| ⑦ | 现在，您将把之前脚本中使用的 IP 地址列表转换成一个名为 `ip_addresses.txt` 的文件。此过程可以更有效地管理大量 IP 地址，无需手动将每个地址输入到列表中。虽然您目前是从文本文件中提取 IP 地址，但您也可以直接从 Excel 或 CSV 文件中检索数据。从这些来源导入信息允许您将数据转换为二维格式，从而为信息提供更大的深度和多功能性。此外，借助 CI/CD 流水线，您可以使用正确的凭据在云上运行脚本；但这超出了本书的范围。同样值得注意的是最后一个 IP 地址 `192.168.127.133`，它对应于 GNS3 `R1` 路由器的 IP 地址。因此，请确保在 GNS3 的 `pynetauto-devops` 项目中启动 `R1`。打开 GNS3 并启动 IOS 路由器 `R1`（Cisco 3745）。创建一个访问列表以阻止所有入站 SSH 流量到此设备。创建一个访问列表并将其应用到 `R1` 的 `FastEthernet 0/0` 接口。同时，您可以在 `line vty 0 15` 上启用 Telnet 和 SSH。
```
R1# show ver
Cisco IOS Software, 3700 Software (C3745-ADVENTERPRISEK9-M), Version 12.4(25d), RELEASE SOFTWARE (fc1)
[...omitted for brevity]
R1# configure terminal
R1(config)# access-list 100 deny tcp any any eq 22
R1(config)# access-list 100 permit ip any any
R1(config)# interface f0/0
R1(config-if)# ip access-group 100 in
R1(config-if)# line vty 0 15
R1(config-line)# transport input telnet ssh
R1(config-line)# do write memory
Building configuration...
[OK]
``` |


### ⑧
现在回到您的 Python 服务器 `u22s1`，创建并编写一个 socket 工具，如下所示。

`jdoe@u22s1:~/ch9_tools_dev1/tool1_ping$` `nano socket_1.py`

```python
import socket

device_list = ['10.10.10.1', '192.168.127.111', '192.172.1.33', '192.168.127.222', '192.168.127.133']

for ip in device_list:  # Loop through each IP in the device list
    print("-"*79)  # Print a line to separate IP results
    for port in range (22, 24):  # Loop through SSH ports 22 to 23
        destination = (ip, port)  # Create a tuple for IP and port
        try:
            with socket.socket(socket.AF_INET, socket.SOCK_STREAM) as s:  # Create a socket object
                s.settimeout(3)  # Set a timeout for the connection
                connection = s.connect(destination)  # Connect to the IP and port
                print(f"On {ip}, SSH port {port} is open!")  # Print if the port is open
        except:
            print(f"On {ip}, SSH port {port} is closed.")  # Print if the port is closed or not reachable
```

### ⑨
运行此脚本。您应该会得到与下面所示类似的响应。如果您确实得到了这样的结果，那么是时候将此脚本集成到 `ping_3.py` 脚本中了。

`jdoe@u22s1:~/ch9_tools_dev1/tool1_ping$` `python socket_1.py`

```
-------------------------------------------------------------------
On 10.10.10.1, SSH port 22 is closed.
On 10.10.10.1, SSH port 23 is closed.
-------------------------------------------------------------------
On 192.168.127.111, SSH port 22 is open!
On 192.168.127.111, SSH port 23 is closed.
-------------------------------------------------------------------
On 192.172.1.33, SSH port 22 is closed.
On 192.172.1.33, SSH port 23 is closed.
-------------------------------------------------------------------
On 192.168.127.222, SSH port 22 is open!
On 192.168.127.222, SSH port 23 is closed.
-------------------------------------------------------------------
On 192.168.127.133, SSH port 22 is closed.
On 192.168.127.133, SSH port 23 is open!
```

### ⑩
现在让我们结合这两个工具，增强 ping 工具的功能，使其能够发送 ICMP 消息，然后检查 Telnet 或 SSH 连接的开放端口。完成此工具后，您可以将其用作独立工具来检查连接和端口状态。我们首选的连接方法是 SSH 连接。当脚本运行时，它将创建三个文件，第一个包含具有 SSH 连接的 IP 地址，第二个包含具有 Telnet 连接的 IP 地址，第三个包含不可达的 IP 地址和关闭端口的日志。您将用从 `ip_addresses.txt` 文件中读取的信息替换 `device_list`，因此请继续创建包含 IP 地址的文件。

`jdoe@u22s1:~/ch9_tools_dev1/tool1_ping$` `nano ip_addresses.txt`

`jdoe@u22s1:~/ch9_tools_dev1/tool1_ping$` `cat ip_addresses.txt`

```
10.10.10.1
192.168.127.111
192.172.1.33
192.168.127.222
192.168.127.133
```

### ⑪
复制 `ping_3.py`，将其保存为 `ping_4_socket.py`，然后将上一步中的 `socket_1.py` 合并到 `ping_4_socket.py` 中。一旦您将两个脚本合并到一个文件中，它应该看起来像下面完整的 `ping_4_socket.py` 脚本。在这里，您打破了编写更 Pythonic 代码的规则，因为代码使用了多个循环，并且缩进由八个块组成——一个块由四个空格组成。为了代码可读性，推荐的缩进块数是四个。您很快就会看到这一点。请注意，如果此脚本中端口 22 是开放的，它将不会检查端口 23，因为我们只关心端口 22 是否开放。同时请注意，已添加 `time` 模块来检查运行应用程序的时间；`time` 模块在前面的章节中已经介绍过。

`jdoe@u22s1:~/ch9_tools_dev1/tool1_ping$` `cp ping_3.py ping_4_socket.py`

`jdoe@u22s1:~/ch9_tools_dev1/tool1_ping$` `nano ping_4_socket.py`

`jdoe@u22s1:~/ch9_tools_dev1/tool1_ping$` `cat ping_4_socket.py`



### 代码示例

```python
import os
import socket
import time

t1 = time.mktime(time.localtime())  # Timer start
ip_add_file = './ip_addresses.txt'  # IP address file
f1 = open('reachable_ips_ssh.txt', 'w+')  # Open f1 file
f2 = open('reachable_ips_telnet.txt', 'w+')  # Open f2 file
f3 = open('unreachable_ips.txt', 'w+')  # Open f3 file

# device_list = ['10.10.10.1', '192.168.127.111', '192.172.1.33', '192.168.127.222']  # Hashed out line

with open(ip_add_file, 'r') as ip_addresses:  # Read IP addresses
    for ip in ip_addresses:  # Loop IPs
        ip = ip.strip()  # Remove spaces
        resp = os.system('ping -c 3 ' + ip)  # Ping device
        if resp == 0:  # Check if reachable
            for port in range(22, 23):  # Check SSH port
                destination = (ip, port)
                try:
                    with socket.socket(socket.AF_INET, socket.SOCK_STREAM) as s:
                        s.settimeout(3)
                        connection = s.connect(destination)
                        print(f"{ip} {port} opened")  # Print open SSH
                        f1.write(f"{ip}\n")  # Write IP to file
                except:
                    print(f"{ip} {port} closed")
                    f3.write(f"{ip} {port} closed\n")  # Write IP to file
            for port in range(23, 24):  # Check Telnet port
                destination = (ip, port)
                try:
                    with socket.socket(socket.AF_INET, socket.SOCK_STREAM) as s:
                        s.settimeout(3)
                        connection = s.connect(destination)
                        print(f"{ip} {port} opened")  # Print open Telnet
                        f2.write(f"{ip}\n")  # Write IP to file
                except:
                    print(f"{ip} {port} closed")
                    f3.write(f"{ip} {port} closed\n")  # Write IP to file
        else:
            print(f"{ip} unreachable")
            f3.write(f"{ip} unreachable\n")  # Write IP to file

f1.close()  # Close f1
f2.close()  # Close f2
f3.close()  # Close f3
tt = time.mktime(time.localtime()) – t1  # Timer finish
print("Total time : {0} sec".format(tt))  # Total time
```

### 运行与结果

运行组合脚本 `ping_4_socket.py`。它应该会根据 ICMP 和端口验证创建三个包含已分类 IP 地址的文件。

想象一下，在数百或数千台设备上运行此类连接检查以进行故障排除或更改；这种类型的工具可以为您节省大量时间，并且此处创建的文件可以被另一个应用程序读取以执行进一步的编程任务。

```bash
jdoe@u22s1:~/ch9_tools_dev1/tool1_ping$ python ping_4_socket.py
PING 10.10.10.1 (10.10.10.1) 56(84) bytes of data.
[... output omitted for brevity]
--- 192.168.127.133 ping statistics ---
3 packets transmitted, 3 received, 0% packet loss, time 2003ms
rtt min/avg/max/mdev = 4.180/7.153/11.242/2.988 ms
Total time : 30.0 sec
jdoe@u22s1:~/ch9_tools_dev1/tool1_ping$ ll
```

```bash
[...omitted for brevity]
-rw-rw-r-- 1 jdoe jdoe 32 Nov 25 20:26 reachable_ips_ssh.txt  # Just created file 1
-rw-rw-r-- 1 jdoe jdoe 16 Nov 25 20:26 reachable_ips_telnet.txt  # Just created file 2
-rw-rw-r-- 1 jdoe jdoe 528 Nov 25 20:03 socket_1.py
-rw-rw-r-- 1 jdoe jdoe 126 Nov 25 20:26 unreachable_ips.txt  # Just created file 3
jdoe@u22s1:~/ch9_tools_dev1/tool1_ping$ more reachable_ips_ssh.txt
192.168.127.111
192.168.127.222
jdoe@u22s1:~/ch9_tools_dev1/tool1_ping$ more reachable_ips_telnet.txt
192.168.127.133
jdoe@u22s1:~/ch9_tools_dev1/tool1_ping$ more unreachable_ips.txt
10.10.10.1 unreachable
192.168.127.111 23 closed
192.172.1.33 unreachable
192.168.127.222 23 closed
192.168.127.133 22 closed
```


现在创建一个 `check_port()` 函数，并将其作为一个独立的函数。当您运行以下代码时，它将以更 Pythonic 的方式产生相同的结果。最佳实践是将函数分离，将其保存为另一个文件作为模块，然后将其作为工具导入，这样主脚本就不会过于拥挤，也更容易理解。但就目前而言，这样做是可以接受的。重写 `ping_4_socket.py` 中的代码，使其看起来像 `ping_5_socket_pythonic.py`。

```bash
jdoe@u22s1:~/ch9_tools_dev1/tool1_ping$ cp ping_4.py ping_5_socket_pythonic.py
jdoe@u22s1:~/ch9_tools_dev1/tool1_ping$ nano ping_5_socket_pythonic.py
jdoe@u22s1:~/ch9_tools_dev1/tool1_ping$ cat ping_5_socket_pythonic.py
```

```python
import os
import socket
import time

t1 = time.mktime(time.localtime())

def check_port(ip):
    for port in range(22, 23):
        destination = (ip, port)
        try:
            with socket.socket(socket.AF_INET, socket.SOCK_STREAM) as s:
                s.settimeout(3)
                connection = s.connect(destination)
                print(f"{ip} {port} opened")
                f1.write(f"{ip}\n")
        except:
            print(f"{ip} {port} closed")
            f3.write(f"{ip} {port} closed\n")
    for port in range(23, 24):
        destination = (ip, port)
        try:
            with socket.socket(socket.AF_INET, socket.SOCK_STREAM) as s:
                s.settimeout(3)
                connection = s.connect(destination)
                print(f"{ip} {port} opened")
                f2.write(f"{ip}\n")
        except:
            print(f"{ip} {port} closed")
            f3.write(f"{ip} {port} closed\n")

ip_add_file = './ip_addresses.txt'
f1 = open('reachable_ips_ssh.txt', 'w+')
f2 = open('reachable_ips_telnet.txt', 'w+')
f3 = open('unreachable_ips.txt', 'w+')

with open(ip_add_file, 'r') as ip_addresses:
    for ip in ip_addresses:
        ip = ip.strip()
        resp = os.system('ping -c 3 ' + ip)  # Be careful, there is a space after the 3.
        if resp == 0:
            check_port(ip)
        else:
            print(f"{ip} unreachable")
            f3.write(f"{ip} unreachable\n")

f1.close()
f2.close()
f3.close()

tt = time.mktime(time.localtime()) – t1
print("Total wait time: {0} seconds".format(tt))
```

现在运行 `ping_5_socket_pythonic.py` 应用程序并检查结果。您应该会看到与 `ping_4.py` 相同的结果。文件将被覆盖，并且将使用不同的时间戳创建新文件。

```bash
jdoe@u22s1:~/ch9_tools_dev1/tool1_ping$ python ping_5_socket_pythonic.py
PING 10.10.10.1 (10.10.10.1) 56(84) bytes of data.
[... output omitted for brevity]
--- 192.168.127.133 ping statistics ---
3 packets transmitted, 3 received, 0% packet loss, time 2004ms
rtt min/avg/max/mdev = 3.422/10.106/16.943/5.520 ms
192.168.127.133 22 closed
192.168.127.133 23 opened
Total wait time: 31.0 seconds
jdoe@u22s1:~/ch9_tools_dev1/tool1_ping$ ll
[...omitted for brevity]
```

```text
-rw-rw-r-- 1 jdoe jdoe 32 Nov 25 20:39 reachable_ips_ssh.txt
-rw-rw-r-- 1 jdoe jdoe 16 Nov 25 20:39 reachable_ips_telnet.txt
-rw-rw-r-- 1 jdoe jdoe 528 Nov 25 20:03 socket_1.py
-rw-rw-r-- 1 jdoe jdoe 126 Nov 25 20:39 unreachable_ips.txt
```

| ⑮ | 让我们通过将端口检查工具分离到一个单独的模块（一个单独的文件）中来简化主脚本。当您运行 `ping_6_modular.py` 时，您应该会得到相同的结果，但可以说这段代码更 Pythonic 一些。将 `check_port` 函数作为一个单独的工具是明智的，因此创建模块并将其保存为 `ping_6_module.py`。 |
|---|---|
|   | `jdoe@u22s1:~/ch9_tools_dev1/tool1_ping$` `nano ping_6_module.py` |
|   | `jdoe@u22s1:~/ch9_tools_dev1/tool1_ping$` `cat ping_6_module.py` |
|   | ```python |
|   | import socket |
|   | |
|   | def check_port(ip, f1, f2, f3): |
|   |     for port in range(22, 23):  # Check ports for SSH (22) |
|   |         destination = (ip, port) |
|   |         try: |
|   |             with socket.socket(socket.AF_INET, socket.SOCK_STREAM) as s: |
|   |                 s.settimeout(3)  # Set timeout |
|   |                 connection = s.connect(destination)  # Connect to IP and port |
|   |                 print(f"{ip} {port} open")  # Print open status |
|   |                 f1.write(f"{ip}\n")  # Write IP to file |
|   |         except: |
|   |             print(f"{ip} {port} closed")  # Print closed status |
|   |             f3.write(f"{ip} {port} closed\n")  # Write IP and port to file |
|   |     for port in range(23, 24):  # Check ports for Telnet (23) |
|   |         destination = (ip, port) |
|   |         try: |
|   |             with socket.socket(socket.AF_INET, socket.SOCK_STREAM) as s: |
|   |                 s.settimeout(3)  # Set timeout |
|   |                 connection = s.connect(destination)  # Connect to IP and port |
|   |                 print(f"{ip} {port} open")  # Print open status |
|   |                 f2.write(f"{ip}\n")  # Write IP to file |
|   |         except: |
|   |             print(f"{ip} {port} closed")  # Print closed status |
|   |             f3.write(f"{ip} {port} closed\n")  # Write IP and port to file |
|   | ``` |
| ⑯ | 复制 `ping_5_pythonic.py` 并创建主脚本 `ping_6_modular.py`。确保移除 `check_port()` 函数并修改文件，如下所示： |
|---|---|
|   | `jdoe@u22s1:~/ch9_tools_dev1/tool1_ping$` `cp ping_5.py ping_6_modular.py` |
|   | `jdoe@u22s1:~/ch9_tools_dev1/tool1_ping$` `nano ping_6_modular.py` |
|   | `jdoe@u22s1:~/ch9_tools_dev1/tool1_ping$` `cat ping_6_modular.py` |
|   | ```python |
|   | import os |
|   | import time |
|   | from ping_6_module import check_port  # Importing check_port tool |
|   | |
|   | t1 = time.mktime(time.localtime())  # Current time |
|   | |
|   | # File paths |
|   | ip_add_file = './ip_addresses.txt' |
|   | f1 = open('reachable_ips_ssh.txt', 'w+')  # Open file for reachable SSH IPs |
|   | f2 = open('reachable_ips_telnet.txt', 'w+')  # Open file for reachable Telnet IPs |
|   | f3 = open('unreachable_ips.txt', 'w+')  # Open file for unreachable IPs |
|   | |
|   | with open(ip_add_file, 'r') as ip_addresses:  # Read IPs from file |
|   |     for ip in ip_addresses:  # Loop through IPs |
|   |         ip = ip.strip()  # Remove whitespace |
|   |         resp = os.system('ping -c 3 ' + ip)  # Check if IP is reachable |
|   |         if resp == 0:  # If reachable, perform port check |
|   |             check_port(ip, f1, f2, f3)  # Use check_port tool for SSH and Telnet ports |
|   |         else:  # If unreachable, write to file |
|   |             print(f"{ip} unreachable") |
|   |             f3.write(f"{ip} unreachable\n") |
|   | |
|   | # Close files |
|   | f1.close() |
|   | f2.close() |
|   | f3.close() |
|   | |
|   | tt = time.mktime(time.localtime()) – t1  # Total execution time |
|   | print("Total wait time : {0} seconds".format(tt))  # Print execution time |
|   | ``` |
|   | `jdoe@u22s1:~/ch9_tools_dev1/tool1_ping$` `ll ping_6*` |
|   | ``` |
|   | -rw-rw-r-- 1 jdoe jdoe 771 Nov 25 20:57 ping_6_modular.py # Main script |
|   | -rw-rw-r-- 1 jdoe jdoe 880 Nov 25 20:52 ping_6_module.py # Module file with check_port() |
|   | ``` |
| ⑰ | 现在执行 `python ping_6_modular.py` 命令，您应该会看到与 `ping_5.py` 和 `ping_4.py` 迭代相同的结果。检查文件；它们应该包含与之前相同的信息，但您的代码要干净得多，并且您现在知道如何将一个工具编写到其单独的模块中。 |
|---|---|
|   | `jdoe@u22s1:~/ch9_tools_dev1/tool1_ping$` `python ping_6_modular.py` |
|   | ``` |
|   | PING 10.10.10.1 (10.10.10.1) 56(84) bytes of data. |
|   | [...output omitted for brevity] |
|   | --- 192.168.127.133 ping statistics --- |
|   | Total wait time : 30.0 seconds |
|   | ``` |
|   | `jdoe@u22s1:~/ch9_tools_dev1/tool1_ping$` `ll` |
|   | ``` |
|   | -rw-rw-r-- 1 jdoe jdoe 32 Nov 25 21:05 reachable_ips_ssh.txt |
|   | -rw-rw-r-- 1 jdoe jdoe 16 Nov 25 21:05 reachable_ips_telnet.txt |
|   | -rw-rw-r-- 1 jdoe jdoe 528 Nov 25 20:03 socket_1.py |
|   | -rw-rw-r-- 1 jdoe jdoe 126 Nov 25 21:05 unreachable_ips.txt |
|   | ``` |

此 Ping 工具已迭代至最终版本，可直接用于生产环境。其代码质量符合 Python 规范，可集成至 Cisco IOS 升级应用程序。在完成首个工具的开发之际，希望您已熟悉通过重构优化代码的方法。接下来，让我们深入探讨第二个工具。

## 工具开发 2：登录凭据与用户输入收集器

当网络工程师对 Cisco 路由器和交换机执行 IOS 升级时，必须输入具有正确用户权限的网络管理员凭据：即 15 级管理员用户 ID 和密码。设备访问级别与安全性可能使用本地配置的用户凭据，也可能依赖于 TACACS 服务器。

为简化操作，本书将采用本地登录方式。成功认证并登录后，网络管理员需手动运行若干命令以检查设备的可升级性——即设备需具备足够的闪存（存储空间）来容纳新的 IOS 镜像。随后，网络管理员必须运行一条包含新 IOS 镜像文件名及 FTP/SFTP/TFTP 服务器信息的命令。若使用 TFTP 协议，则无需管理员用户名或密码。但在多数情况下，您仍需提供另一组用户名和密码组合，以完成 FTP 服务器的进一步身份验证。部分信息需逐行逐一输入。而通过脚本编写，您可以在脚本运行之初便利用数据收集方法简化并收集管理员数据。最简便的方式是使用单个文件一次性收集所有必需信息；最繁琐的方式则是让用户逐条手动输入。为作演示，您可以编写一段代码，同时采用这两种方式获取用户 ID、密码及密钥密码。对于 IOS 名称和 MD5 值，您将使用交互式数据收集工具。相关信息将从 CSV 文件中读取。

| # | 任务 |
| --- | --- |
| ① | 要开发一个“获取凭证”工具，首先从输入函数和`getpass`模块入手；`getpass`模块会隐藏输入到控制台中的密码。在开发该工具时，为了方便，你将使用`print`语句打印密码。为了收集用户 ID 和网络密码并启用秘密密码，最基本的工具如下所示：`jdoe@u22s1:~/ch9_tools_dev1$` `mkdir tool2_login && cd tool2_login` `jdoe@u22s1:~/ch9_tools_dev1/tool2_login$` `nano get_cred1.py` `from getpass import getpass` `uid = input("输入网络管理员 ID：")` `pwd = getpass("输入网络管理员密码：")` `secret = getpass("输入秘密密码：")` `print(uid, pwd, secret)` 运行初始脚本进行快速测试。`jdoe@u22s1:~/ch9_tools_dev1/tool2_login$` `python get_cred1.py` `输入网络管理员 ID：` `jdoe` `输入网络管理员密码：` ************ `# 管理员登录密码` `输入秘密密码：` ************* `# 启用秘密密码` `jdoe cisco123 secret321` 如上所示的简单用户 ID 和密码收集工具存在两个明显问题。首先，你可以输入任意信息或什么都不输入，仍能进入下一步，因此脚本至少需要在进入下一步之前从用户处获取有效输入。其次，`getpass`模块不会显示输入的密码，因此在脚本运行并在 SSH 或 Telnet 认证过程中出错之前，你无法判断是否输入了正确的密码。因此，你必须通过添加验证步骤来改进此脚本。 |
| ② | 让我们对该工具进行一些改进，使其达到可接受的标准。在此次迭代中，你将通过为密码和秘密密码添加验证脚本来解决第二个问题，即`getpass`模块的问题。你必须输入两次密码和秘密密码，以确保输入的密码匹配且正确。如果密码和秘密密码与生产环境中的相同，你还会提示用户。密码和秘密密码相同，因此通过回答 y 或 yes，用户无需再次输入秘密密码。在第一次迭代之后，你的代码将如下所示。请注意，我已将秘密密码的收集移到一个单独的函数中，以使脚本更简洁，并且如果用户回答的不是 y、yes、n 或 no，系统将提示他们提供正确的响应。此函数强制用户仅提供预期的响应：y、yes、n 或 no 中的任意一个。参考`get_cred1.py`，让我们开始整合所有内容。`jdoe@u22s1:~/ch9_tools_dev1/tool2_login$` `nano get_cred2.py` `from getpass import getpass` `def get_secret():` `    global secret` `    resp = input("秘密密码是否与密码相同？(y/n)：")` `    resp = resp.lower()` `    if resp == "yes" or resp == "y":` `# 秘密密码与密码相同？` `        secret = pwd` `    elif resp == "no" or resp == "n":` `# 秘密密码与密码不同？` `        secret = None` `    while not secret:` `        secret = getpass("输入秘密密码：")` `# 输入秘密密码` `        secret_verify = getpass("确认秘密密码：")` `# 确认秘密密码` `        if secret != secret_verify: # 检查秘密密码是否匹配` `            print("！秘密密码不匹配。请重试。")` `            secret = None` `        else:` `            get_secret()` `# 递归调用 get_secret()` |
|   | `def get_credentials():` `    global uid` `    uid = input("输入网络管理员 ID：")` `# 输入管理员 ID` `    global pwd` `    pwd = None` `    while not pwd:` `        pwd = getpass("输入网络管理员密码：")` `# 输入管理员密码` `        pwd_verify = getpass("确认网络管理员密码：")` `# 确认管理员密码` `        if pwd != pwd_verify: # 检查密码是否匹配` `            print("！网络管理员密码不匹配。请重试。")` `            pwd = None` `        get_secret()` `# 获取用于密码加密的秘密密码` `        return uid, pwd, secret` `# 返回凭证` `get_credentials()` `# 调用函数获取凭证` `print(uid, pwd, secret)` `# 打印获取的凭证` |
| ③ | 编写完上述脚本后，测试你的应用程序。`jdoe@u22s1:~/ch9_tools_dev1/tool2_login$` `python get_cred2.py` `输入网络管理员 ID：` `jdoe` `输入网络管理员密码：` ************ `确认网络管理员密码：` *********** `# 输入不匹配的密码` `！网络管理员密码不匹配。请重试。` `输入网络管理员密码：` ************ `确认网络管理员密码：` ************ `秘密密码是否与密码相同？(y/n)：` `n` `输入秘密密码：` ************ `确认秘密密码：` ************ `# 输入不匹配的密码` `！秘密密码不匹配。请重试。` `输入秘密密码：` ************ |
|   | `确认秘密密码：` ************ `jdoe cisco123 secret321` 上述用户 ID、密码和秘密密码收集工具看起来比任务 1 中的原始版本好多了。但如前所述，它还有另一个缺陷。用户可以输入任意长度的用户名、密码或秘密密码。你必须解决这个问题，以使工具更符合实际。请看下面的示例，了解这意味着什么：`jdoe@u22s1:~/ch9_tools_dev1/tool2_login$` `python get_cred_b_test.py` `输入网络管理员 ID：` `a` `输入网络管理员密码：` ***** `确认网络管理员密码：` ***** `秘密密码是否与密码相同？(y/n)：` `n` `输入秘密密码：` ***** `确认秘密密码：` ***** |

| ④ | 你可以使用几个正则表达式来控制用户输入，这将解决之前的问题。在管理良好的 IT 环境中，管理员总是对用户名和密码强制执行约定。因此，对于脚本，你将遵循相同的做法，只允许符合你标准的输入。对于用户名，约定是长度需为 5 到 30 个字符，必须以字母开头，并且用户名中除 `_` 和 `-` 外不得使用特殊字符。对于密码约定，密码必须以大写或小写字母开头，长度必须大于 8 个字符且小于或等于 50 个字符。第二个到第五十个字符之间可以包含特殊字符。让我们看看如何对用户名和密码强制执行这些约定。在编写 Python 代码时，你必须灵活且富有创造力地使用正则表达式，以使代码实现你想要的功能，而这就是一个这样的实例。参考`get_cred2.py`，开始整合代码。`jdoe@u22s1:~/ch9_tools_dev1/tool2_login$` `nano get_cred3.py` `import re` `from getpass import getpass` `# 用于验证输入模式的正则表达式` `p1 = re.compile(r'^[a-zA-Z0-9][a-zA-Z0-9_-]{3,28}[a-zA-Z0-9]$')` `# 用于用户名的模式 1` |

|   | `p2 = re.compile(r'^[a-zA-Z].{7,49}')` `# 用于密码的模式 2` `def get_secret():` `    global secret` `    resp = input("秘密密码是否与密码相同？(y/n)：").lower()` `# 询问用户确认` `    if resp == "yes" or resp == "y":` `        secret = pwd` `# 如果确认，则将密码赋给秘密密码` `    elif resp == "no" or resp == "n":` `        secret = None` `# 如果不相同，则将秘密密码初始化为 None` `    while not secret:` `        secret = getpass("输入秘密密码：")` `# 向用户请求秘密密码` `        while not p2.match(secret):` `# 使用模式 2 验证秘密密码` `            secret = getpass(r"*输入秘密密码：")` `# 如果模式不匹配，则重新输入秘密密码` `        secret_verify = getpass("确认秘密密码：")` `# 要求用户确认秘密密码` `        if secret != secret_verify:` `            print("！！！秘密密码不匹配。请重试。")` `            secret = None` `# 如果不匹配，则将秘密密码重置为 None 以便重新输入` `        else:` `            get_secret()` `# 递归调用以检查秘密密码是否匹配` `def get_credentials():` `    global uid` `    uid = input("输入网络管理员 ID：")` `# 向用户请求网络管理员 ID` `    while not p1.match(uid):` `# 使用模式 1 验证 ID` `        uid = input(r"*输入网络管理员 ID：")` `# 如果模式不匹配，则重新输入 ID` `    global pwd` |

|   | `    pwd = None` `    while not pwd:` `        pwd = getpass("输入网络管理员密码：")` `# 向用户请求密码` `        while not p2.match(pwd):` `# 使用模式 2 验证密码` `            pwd = getpass(r"*输入网络管理员密码：")` `# 如果模式不匹配，则重新输入密码` `        pwd_verify = getpass("确认网络管理员密码：")` `# 要求用户确认密码` `        if pwd != pwd_verify:` `            print("！！！网络管理员密码不匹配。请重试。")` `            pwd = None` `# 如果不匹配，则将密码重置为 None 以便重新输入` `        get_secret()` `# 获取密码的秘密密码` `    return uid, pwd, secret` `# 返回验证后的凭证` `get_credentials()` `# 调用函数获取凭证` `print(uid, pwd, secret)` `# 显示凭证` |

| ⑤ | 执行最终应用程序`get_cred3.py`，并验证各项功能。你的测试运行应如下所示。`jdoe@u22s1:~/ch9_tools_dev1/tool2_login` `$ python get_cred3.py` `输入网络管理员 ID：` `jdoe` `# 仅输入了四个字符。最少需要五个字符` `*输入网络管理员 ID：` `jdoe` `输入网络管理员密码：` `***********` `# 仅输入了七个字符。最少需要八个字符` `*输入网络管理员密码：` `************` `确认网络管理员密码：` `************` `秘密密码是否与密码相同？(y/n)：` `n` `输入秘密密码：` `***********` `# 仅输入了七个字符，最少需要八个字符` |

|   | `*输入秘密密码：` `*************` `确认秘密密码：` `*************` `jdoe cisco123 secret321` 经过对原始代码的三次迭代，它看起来几乎完整，可以用于你的路由器 IOS 升级脚本了。接下来，你将看到如何从 CSV 文件中读取 IOS 名称和 MD5 值，并将其转换为 Python 变量。 |

现在，你已经从应用程序用户那里收集了用户 ID 和密码，接下来你将了解如何通过读取文件来收集新的 IOS 文件名和 MD5 值。如果你有多个设备和值，通过命令行输入这些信息会过于繁琐，而且容易出错。因此，理想的做法是将这些值输入到二维数组形式的文件（如 Excel 或 CSV 文件）中，让你的 Python 脚本读取这些信息。这样，你可以在命令行控制台中进行剪切粘贴操作时节省时间并减少人为错误。

## 工具开发 3：从 CSV 文件收集新的 IOS 文件名和 MD5 值

在收集了用户 ID 和密码之后，你需要收集 Cisco IOS 升级所需的更多信息，但这次是通过读取 CSV 文件的内容来实现。额外信息包括新的 IOS 名称及其对应的 MD5 值。你还可以包含主机名、设备类型、IP 地址等其他信息，以便为脚本提供二维数据。

如果你拥有有效的服务合同或为 Cisco 合作伙伴工作，可以从 Cisco 下载站点下载 IOS，以升级到最新的 IOS 版本。执行 IOS 升级的工程师通常会下载文件，并从供应商的下载站点获取 MD5 值。在 IOS 下载到工程师的计算机后，工程师会确认该 IOS 副本的 MD5 值，以确保所有软件完整且在下载过程中未损坏。这是 IOS 升级准备过程中的首要验证步骤之一。想象一下，如果不检查 MD5 值就直接使用该文件升级 Cisco 设备的 IOS 软件，那可能会演变成一场灾难，而不是一次简单的 IOS 升级。

**当你升级任何供应商产品的 IOS 或操作系统时，必须确保供应商下载的软件版本正确。你需要确保下载过程没有因不可靠的互联网连接或其他问题而损坏 IOS。** 在 IOS 升级工具中，有两个地方会验证新 IOS 的 MD5 值。首先，用户提供的新 IOS 的 MD5 值会与服务器检查的 MD5 值进行比对。其次，服务器检查的 MD5 值会与 Cisco 路由器检查的 MD5 值进行比对。在路由器能够检查新 IOS 文件的 MD5 之前，必须使用 TFTP/FTP/SFTP/SCP 协议将新 IOS 传输到路由器的闪存中。为了确保万无一失，你希望每次都检查所有 MD5 测试，以避免不可想象的情况发生。在将 Cisco 网站上找到的 MD5 值与服务器端的 MD5 值进行比较之前，你必须为脚本提供正确的 MD5 值。提供这些信息的一个绝佳方式是通过 Excel 或 CSV 文件。与使用文本文件不同，你可以在 Python 脚本中使用二维值（带表头），并且它们可以由`pandas`模块处理。

在本书的初版中，你在 Microsoft Excel 或 Windows 记事本中创建了一个名为`device_info.csv`的文件。这种方法仍然有效，但你也可以直接在 Linux 控制台上创建此文件。由于你只有两台设备，除了主机名和 IP 地址外，其他属性相似，因此你将直接在`u22s1`上创建`.csv`文件。如果你需要处理大量设备，先在 Microsoft Excel 或 Google Sheets 中操作，然后将文件保存为`.csv`格式，再上传到 Linux 服务器会更方便。无论采用哪种方式，只要你能将`.csv`文件放到服务器上，就可以继续开发并学习如何使用`pandas`模块。

| # | 任务 |
| --- | --- |
| ① | 在`u22s1`上，创建一个名为`devices_info.csv`的文件，并输入此处所示的逗号分隔信息。 |
| ② | 如果你选择使用 Microsoft Excel 或其他方法创建此文件，则在创建文件后，使用 WinSCP 将文件上传到`u22s1`上的`/home/jdoe/ch9_tools_dev1/tool3_read_csv`目录。你的文件应包含三行，如图 9-2 所示。 |
| ③ | 如果尚未安装`pandas`模块，请安装它。`pip`将安装`pandas`及其依赖库。 |
| ④ | 编写基础脚本来读取你的 CSV 文件。如果你使用的是`.xlsx`文件，请将文件扩展名替换为`.xlsx`，`pandas`将像读取`.csv`文件一样读取该文件。 |
| ⑤ | 执行第一个 Python 应用程序以检查其功能。 |
| ⑥ | 现在重新编写脚本，并添加两行代码来读取行数。行数也可以用作变量来控制应用程序的流程。 |
| ⑦ | 运行第二个脚本以获取行数；你期望得到`2`，因为`pandas`默认将第一行读取为标题行。 |
| ⑧ | 你正在尝试读取每个值并将其用作变量，因此你在脚本中使用特定信息。你想要读取每一行并将其转换为某种数组类型，例如列表或元组。 |
| ⑨ | 当你运行之前的脚本时，数据现在很容易访问，并且以 Python 列表的形式检索。 |

**任务 ① 详细步骤：**

在`u22s1`上，创建一个名为`devices_info.csv`的文件，并输入此处所示的逗号分隔信息。

```bash
jdoe@u22s1:~/ch9_tools_dev1$ mkdir tool3_read_csv && cd tool3_read_csv
jdoe@u22s1:~/ch9_tools_dev1/tool3_read_csv$ cat devices_info.csv
devicename,device,devicetype,host,newios,newiosmd5
c8kv01,RT,cisco_xe,192.168.127.111,c8000v-universalk9.17.06.05a.SPA.bin,13f0161a50210f2f21618fc59c5f5343
c8kv02,RT,cisco_xe,192.168.127.222,c8000v-universalk9.17.06.05a.SPA.bin,13f0161a50210f2f21618fc59c5f5343
```

**任务 ② 详细步骤：**

如果你选择使用 Microsoft Excel 或其他方法创建此文件，则在创建文件后，使用 WinSCP 将文件上传到`u22s1`上的`/home/jdoe/ch9_tools_dev1/tool3_read_csv`目录。你的文件应包含三行，如图 9-2 所示。

![图 9-2](img/563130_2_En_9_Fig2_HTML.jpg)

要上传到服务器上的文件中的三行文本。文本包含设备名称、设备、设备类型、主机和新 IOS 详细信息。设备名称为`c8kv01`和`02`。

**任务 ③ 详细步骤：**

如果尚未安装`pandas`模块，请安装它。`pip`将安装`pandas`及其依赖库。

```bash
jdoe@u22s1:~/ch9_tools_dev1/tool3_read_csv$ pip install pandas
[...omitted for brevity]
Successfully installed numpy-1.26.2 pandas-2.1.3 python-dateutil-2.8.2 tzdata-2023.3
```

**任务 ④ 详细步骤：**

编写基础脚本来读取你的 CSV 文件。如果你使用的是`.xlsx`文件，请将文件扩展名替换为`.xlsx`，`pandas`将像读取`.csv`文件一样读取该文件。

```bash
jdoe@u22s1:~/ch9_tools_dev1/tool3_read_csv$ nano read_info1.py
jdoe@u22s1:~/ch9_tools_dev1/tool3_read_csv$ cat read_info1.py
```

```python
import pandas as pd
df = pd.read_csv(r'./devices_info.csv')
print(df)
```

**任务 ⑤ 详细步骤：**

执行第一个 Python 应用程序以检查其功能。

```bash
jdoe@u22s1:~/ch9_tools_dev1/tool3_read_csv$ python read_info1.py
```

```
devicename device ... newios newiosmd5
0 c8kv01 RT ... c8000v-universalk9.17.06.05a.SPA.bin 13f0161a50210f2f21618fc59c5f5343
1 c8kv02 RT ... c8000v-universalk9.17.06.05a.SPA.bin 13f0161a50210f2f21618fc59c5f5343
[2 rows x 6 columns]
```

**任务 ⑥ 详细步骤：**

现在重新编写脚本，并添加两行代码来读取行数。行数也可以用作变量来控制应用程序的流程。

```bash
jdoe@u22s1:~/ch9_tools_dev1/tool3_read_csv$ cp read_info1.py read_info2.py
jdoe@u22s1:~/ch9_tools_dev1/tool3_read_csv$ nano read_info2.py
jdoe@u22s1:~/ch9_tools_dev1/tool3_read_csv$ cat read_info2.py
```

```python
import pandas as pd
df = pd.read_csv(r'./devices_info.csv')
print(df)
number_of_rows = len(df.index)
print(number_of_rows)
```

**任务 ⑦ 详细步骤：**

运行第二个脚本以获取行数；你期望得到`2`，因为`pandas`默认将第一行读取为标题行。

```bash
jdoe@u22s1:~/ch9_tools_dev1/tool3_read_csv$ python read_info2.py
```

```
devicename device ... newios newiosmd5
0 c8kv01 RT ... c8000v-universalk9.17.06.05a.SPA.bin 13f0161a50210f2f21618fc59c5f5343
1 c8kv02 RT ... c8000v-universalk9.17.06.05a.SPA.bin 13f0161a50210f2f21618fc59c5f5343
[2 rows x 6 columns]
2
```

**任务 ⑧ 详细步骤：**

你正在尝试读取每个值并将其用作变量，因此你在脚本中使用特定信息。你想要读取每一行并将其转换为某种数组类型，例如列表或元组。

```bash
jdoe@u22s1:~/ch9_tools_dev1/tool3_read_csv$ nano read_info3.py
jdoe@u22s1:~/ch9_tools_dev1/tool3_read_csv$ cat read_info3.py
```

```python
import pandas as pd
df = pd.read_csv(r'./devices_info.csv')
number_of_rows = len(df.index)
# 读取值并保存为列表，将列读取为 df 并保存为列表
devicename = list(df['devicename'])
device = list(df['device'])
devicetype = list(df['devicetype'])
ip = list(df['host'])
newios = list(df['newios'])
newiosmd5 = list(df['newiosmd5'])
print(devicename)
print(device)
print(devicetype)
print(ip)
print(newios)
print(newiosmd5)
```

**任务 ⑨ 详细步骤：**

当你运行之前的脚本时，数据现在很容易访问，并且以 Python 列表的形式检索。

```bash
jdoe@u22s1:~/ch9_tools_dev1/tool3_read_csv$ python read_info3.py
```

```
['c8kv01', 'c8kv02']
['RT', 'RT']
['cisco_xe', 'cisco_xe']
['192.168.127.111', '192.168.127.222']
['c8000v-universalk9.17.06.05a.SPA.bin', 'c8000v-universalk9.17.06.05a.SPA.bin']
['13f0161a50210f2f21618fc59c5f5343', '13f0161a50210f2f21618fc59c5f5343']
```

让我们稍微整理一下数据，并将其放入一个包含列表项的单个列表中。

```bash
jdoe@u22s1:~/ch9_tools_dev1/tool3_read_csv$ nano read_info4.py
jdoe@u22s1:~/ch9_tools_dev1/tool3_read_csv$ cat read_info4.py
```

```python
import pandas as pd

df = pd.read_csv(r'./devices_info.csv')
number_of_rows = len(df.index)

# 读取值并保存为列表，将列读取为 df 并保存为列表
devicename = list(df['devicename'])
device = list(df['device'])
devicetype = list(df['devicetype'])
ip = list(df['host'])
newios = list(df['newios'])
newiosmd5 = list(df['newiosmd5'])

# 将列表转换为 device_list
device_list = []
for index, rows in df.iterrows():
    device_append = [rows.devicename, rows.device, rows.devicetype, rows.host, rows.newios, rows.newiosmd5]
    device_list.append(device_append)

print(device_list)
```

运行脚本。你会注意到设备信息现在变成了一个列表的列表。

```bash
jdoe@u22s1:~/ch9_tools_dev1/tool3_read_csv$ python read_info4.py
```

```
[['c8kv01', 'RT', 'cisco_xe', '192.168.127.111', 'c8000v-universalk9.17.06.05a.SPA.bin', '13f0161a50210f2f21618fc59c5f5343'], ['c8kv02', 'RT', 'cisco_xe', '192.168.127.222', 'c8000v-universalk9.17.06.05a.SPA.bin', '13f0161a50210f2f21618fc59c5f5343']]
```

如果你只需要从读取 CSV 文件创建的 `device_list` 中获取特定信息，例如 `newios` 和 `newiosmd5`，你可以使用一个简单的循环来调用这些数字。

```bash
jdoe@u22s1:~/ch9_tools_dev1/tool3_read_csv$ cp read_info4.py read_info5.py
jdoe@u22s1:~/ch9_tools_dev1/tool3_read_csv$ nano read_info5.py
jdoe@u22s1:~/ch9_tools_dev1/tool3_read_csv$ cat read_info5.py
```

```python
import pandas as pd

df = pd.read_csv(r'./devices_info.csv')
number_of_rows = len(df.index)

# 读取值并保存为列表，将列读取为 df 并保存为列表
devicename = list(df['devicename'])
device = list(df['device'])
devicetype = list(df['devicetype'])
ip = list(df['host'])
newios = list(df['newios'])
newiosmd5 = list(df['newiosmd5'])

# 将列表转换为 device_list
device_list = []
for index, rows in df.iterrows():
    device_append = [rows.devicename, rows.device, rows.devicetype, rows.host, rows.newios, rows.newiosmd5]
    device_list.append(device_append)

for x in device_list:
    newios, newiosmd5 = x[4], x[5].lower()
    print(newios, newiosmd5)
```

现在运行脚本。你将获得每个设备的新 IOS 文件名和 MD5 值。由于你有相同的设备类型，新 IOS 名称和 MD5 值将相同。

```bash
jdoe@u22s1:~/ch9_tools_dev1/tool3_read_csv$ python read_info5.py
```

```
c8000v-universalk9.17.06.05a.SPA.bin 13f0161a50210f2f21618fc59c5f5343
c8000v-universalk9.17.06.05a.SPA.bin 13f0161a50210f2f21618fc59c5f5343
```

最初，当你创建 CSV 文件时，你使用了比所需更多的信息，这背后是有原因的。使用 `pandas` 文件读取方法，你还想创建一个包含 `netmiko` 字典格式的列表。你可以将字典的值传递给 `netmiko ConnectHandler`，以便在登录路由器时进行 SSH 连接。让我们研究一下简单的 `netmiko` 字典格式，并使用来自 `device_list` 的 IP 地址和 `devicetype` 信息来创建另一个用于 SSH 登录的字典。一个设备字典看起来像下面的例子。你也可以添加日志记录和延迟因素选项，但本实验保持简单。

```python
device1 = {
    'device_type': 'cisco_ios',
    'host': '10.10.10.1',
    'username': 'username',
    'password': 'password',
    'secret': 'secret',
}
```

因此，从 `tool2_login` 之前的开发中，你可以通过交互式输入会话从用户那里收集用户名、密码和密钥。现在你已经从 CSV 文件中读取了 `device_type` 和 `host`（IP 地址）值。你可以使用收集到的信息将其转换为用于 SSH 连接的 `netmiko` 兼容字典格式。请注意，添加用户名和密码收集工具是为了教你如何以交互方式收集它们。如果你在极其安全的环境中运行 Python 脚本，你可以通过文件 `read` 方法提供所有信息，包括用户名、密码和密钥。


|   | `jdoe@u22s1:~/ch9_tools_dev1/tool3_read_csv$` `cp read_info5.py read_info6.py` `jdoe@u22s1:~/ch9_tools_dev1/tool3_read_csv$` `nano read_info6.py` `jdoe@u22s1:~/ch9_tools_dev1/tool3_read_csv$` `cat read_info6.py` `import pandas as pd` `df = pd.read_csv(r'./devices_info.csv')` `number_of_rows = len(df.index)` `# 读取值并保存为列表，将列读取为 df 并保存为列表` `devicename = list(df['devicename'])` `device = list(df['device'])` `devicetype = list(df['devicetype'])` `ip = list(df['host'])` `newios = list(df['newios'])` `newiosmd5 = list(df['newiosmd5'])` `# 将列表转换为 device_list` `device_list = []` `for index, rows in df.iterrows():` `    device_append = [rows.devicename, rows.device, rows.devicetype, rows.host, rows.newios, rows.newiosmd5]` `    device_list.append(device_append)` `i = 0` `for x in device_list:` `    if len(x) != 0:` `        i += 1` `        name = f'device{str(i)}'` `        devicetype, host = x[2], x[3]` `        device = {` `            'device_type': devicetype,` `            'host': host,` |

|   | `            'username': 'username',` `            'password': 'password',` `            'secret': 'secret',` `        }` `        print(name, "=", device)` |

| ⑮ | 现在当你运行脚本时，你会看到信息被格式化为一个字典，并且你可以将字典分配给变量，在本例中是 `device1` 和 `device2`。想象一下，你有 100 或 200 台设备需要将读取的信息转换为 netmiko 友好的字典。有人说自动化就是全在循环命令中。如果一个任务是重复性的，那它就是自动化的潜在目标。`jdoe@u22s1:~/ch9_tools_dev1/tool3_read_csv$` `python read_info6.py` `device1 = {'device_type': 'cisco_xe', 'host': '192.168.127.111', 'username': 'username', 'password': 'password', 'secret': 'secret'}` `device2 = {'device_type': 'cisco_xe', 'host': '192.168.127.222', 'username': 'username', 'password': 'password', 'secret': 'secret'}` |

| ⑯ | 复制之前的脚本并创建一个名为 `read_info7.py` 的新脚本。你将对其进行修改，以便字典现在存储在一个列表中。换句话说，你将创建一个包含多个字典作为其项目的列表。这样，你可以在 SSH 连接到设备时调用它们和字典。请注意，我手动将用户名、密码和密钥添加到此脚本中以供测试。但是，当你集成之前开发的用户 ID 和密码收集工具时，这些变量将被替换。当你在生产环境中工作时，强烈建议你删除用户名和密码信息，或者如果文件包含敏感信息，则完全删除它们。`jdoe@u22s1:~/ch9_tools_dev1/tool3_read_csv$` `cp read_info6.py read_info7.py` `jdoe@u22s1:~/ch9_tools_dev1/tool3_read_csv$` `nano read_info7.py` `jdoe@u22s1:~/ch9_tools_dev1/tool3_read_csv$` `cat read_info7.py` `import pandas as pd` `df = pd.read_csv(r'./devices_info.csv')` `number_of_rows = len(df.index)` |

|   | `# 读取值并保存为列表，将列读取为 df 并保存为列表` `devicename = list(df['devicename'])` `device = list(df['device'])` `devicetype = list(df['devicetype'])` `ip = list(df['host'])` `newios = list(df['newios'])` `newiosmd5 = list(df['newiosmd5'])` `# 将列表转换为 device_list` `device_list = []` `for index, rows in df.iterrows():` `    device_append = [rows.devicename, rows.device, rows.devicetype, rows.host, rows.newios, rows.newiosmd5]` `    device_list.append(device_append)` `device_list_netmiko = []` `i = 0` `for x in device_list:` `    if len(x) != 0:` `        i += 1` `        name = f'device{str(i)}'` `        devicetype, host = x[2], x[3]` `        device = {` `            'device_type': devicetype,` `            'host': host,` `            'username': 'jdoe',` `            'password': 'cisco123',` `            'secret': 'cisco123',` `        }` `        device_list_netmiko.append(device)` `print(device_list_netmiko)` |

| ⑰ | 当你运行脚本时，你应该得到一个包含两个字典作为项目的列表。如果你想将其解析为 Python 脚本以从任何网络设备访问任何信息，你必须熟悉数据处理。`jdoe@u22s1:~/ch9_tools_dev1/tool3_read_csv$` `python read_info7.py` `[{'device_type': 'cisco_xe', 'host': '192.168.127.111', 'username': 'jdoe', 'password': 'cisco123', 'secret': 'cisco123'}, {'device_type': 'cisco_xe', 'host': '192.168.127.222', 'username': 'jdoe', 'password': 'cisco123', 'secret': 'cisco123'}]` |



| ⑱ | 为了测试此脚本是否按预期工作，添加一个`netmiko ConnectHandler`并运行 Cisco 路由器命令。请注意，只有一条`import`语句（`from netmiko import ConnectHandler`）和最后四行代码被添加到之前的脚本中。此 Python 脚本可从我的 GitHub 网站下载。下载 URL：[`https://github.com/pynetauto/apress_pynetauto_ed2.0/tree/main/source_codes`](https://github.com/pynetauto/apress_pynetauto_ed2.0/tree/main/source_codes)创建最终脚本以使用读取的数据，然后执行一个简单的任务；在本例中，运行`show clock`命令以显示 Catalyst 路由器的时间。`jdoe@u22s1:~/ch9_tools_dev1/tool3_read_csv$` `cp read_info7.py read_info8.py``jdoe@u22s1:~/ch9_tools_dev1/tool3_read_csv$` `nano read_info8.py``jdoe@u22s1:~/ch9_tools_dev1/tool3_read_csv$` `cat read_info8.py``import pandas as pd``from netmiko import ConnectHandler``df = pd.read_csv(r'./devices_info.csv')``number_of_rows = len(df.index)``# 读取值并保存为列表，将列读取为 df 并保存为列表``devicename = list(df['devicename'])``device = list(df['device'])``devicetype = list(df['devicetype'])` |

|   | `ip = list(df['host'])``newios = list(df['newios'])``newiosmd5 = list(df['newiosmd5'])``# 将列表转换为 device_list``device_list = []``for index, rows in df.iterrows():``device_append = [rows.devicename, rows.device, \``rows.devicetype, rows.host, rows.newios, rows.newiosmd5]``device_list.append(device_append)``device_list_netmiko = []``i = 0``for x in device_list:``if len(x) !=0:``i += 1``name = f'device{str(i)}'``devicetype, host = x[2], x[3]``device = {``'device_type': devicetype,``'host': host,``'username': '`jdoe`',``'password': '`cisco123`',``'secret': '`cisco123`',``}``device_list_netmiko.append(device)`for device in device_list_netmiko:    net_connect = ConnectHandler(**device)    show_clock = net_connect.send_command("show clock")    # show_clock = net_connect.send_command("show version")    print(show_clock) |

| ⑲ | 当你运行脚本时，你应该看到每个路由器的时间。`show clock`命令是你可以从脚本运行的最简单的命令之一，用于检查你的 SSH 连接是否正常工作。检查端口 22 并不能测试你的凭据，因此值得编写代码来运行一个简单的`show clock`命令。`jdoe@u22s1:~/ch9_tools_dev1/tool3_read_csv$` `python read_info8.py``*17:44:19.071 UTC Sun Nov 26 2023``*17:44:22.721 UTC Sun Nov 26 2023` |

你现在已经完成了读取`.csv`文件的工具开发，该工具能从`.csv`文件中读取信息，并对数据进行整理，以便在 IOS 升级应用脚本中使用。接下来，你将创建一个用于检查新 IOS 路由器镜像 MD5 值的工具。检查 MD5 值至关重要，可以防止因软件损坏或文件篡改导致的升级失败。

## 工具开发 4：检查服务器上新 IOS 的 MD5 值

如前所述，验证新 IOS 文件是成功进行 IOS 升级的关键。MD5 值可以从思科官网获取，或者你也可以使用`WinMD5.exe`等工具，甚至通过命令行在下载新 IOS 文件后检查其 MD5 值。在上传文件之前，你需要确认该 MD5 值是否正确，以双重核验即将上传的文件完整性。当你手动将新 IOS 文件上传至 TFTP 或 FTP 服务器时，你会手动进行验证；但在本 IOS 升级工具中，你将使用安全复制协议（SCP）文件传输来替代 TFTP/FTP 文件传输方式。在文件传输开始前，你需要检查 SCP 文件夹中 IOS 文件的 MD5 值是否与正确的 MD5 值一致，从而确保文件完整性，避免出现意外结果。

| **#** | **任务** |

| --- | --- |

| ① | 首先，使用 WinSCP 或 FileZilla 创建一个目录来上传新的 IOS 文件。然后将新的 IOS 上传到您的服务器，如图 9-3 和 9-4 所示。![](img/563130_2_En_9_Fig3_HTML.jpg)Windows SCP 中下载页面的截图。一个文件传输窗口已打开，用于传输 c8000v 文件，上传进度为 33%。图 9-3 u22s1，将新的 IOS 复制到 new_ios 目录![](img/563130_2_En_9_Fig4_HTML.jpg)Windows SCP 中新 IOS 页面的截图。右侧面板上高亮显示了 c8000v 文件。文件详细信息及其名称均已给出。图 9-4 u22s1，已将新的 IOS 文件复制到 new_ios 目录`jdoe@u22s1:~/ch9_tools_dev1$` `pwd``/home/jdoe/ch9_tools_dev1``jdoe@u22s1:~/ch9_tools_dev1$` `mkdir new_ios && cd new_ios` |

| ② | 上传完成后，检查`new_ios`目录。`jdoe@u22s1:~/ch9_tools_dev1/new_ios$` `ls -lh``total 771M``-rw-r--r-- 1 jdoe jdoe 771M Nov 26 10:36 c8000v-universalk9.17.06.05a.SPA.bin` |

| ③ | 您已经从之前的练习中知道了 MD5 值，但要在 Linux 服务器上检查文件的 MD5 值，可以使用`md5sum filename`命令，如下所示。您应该会看到与上传的原始文件相同的 MD5 值。`jdoe@u22s1:~/ch9_tools_dev1/new_ios$` `md5sum c8000v-universalk9.17.06.05a.SPA.bin``13f0161a50210f2f21618fc59c5f5343 c8000v-universalk9.17.06.05a.SPA.bin` |


| ④ | 创建`tool4_md5_linux`目录；然后复制`read_info5.py`文件作为`md5_validate1.py`脚本的基础。同时，为了辅助开发，复制`devices_info.csv`文件。`read_info5.py`和`devices_info.csv`文件均来自tool3的开发。`jdoe@u22s1:~/ch9_tools_dev1/`**new_ios$ cd ..**`jdoe@u22s1:~/ch9_tools_dev1$` **mkdir tool4_md5_linux && cd tool4_md5_linux**`jdoe@u22s1:~/ch9_tools_dev1/tool4_md5_linux$` **cp /home/jdoe/ch9_tools_dev1/tool3_read_csv/read_info5.py ./md5_validate1.py**`jdoe@u22s1:~/ch9_tools_dev1/tool4_md5_linux$` **cp /home/jdoe/ch9_tools_dev1/tool3_read_csv/devices_info.csv ./devices_info.csv**`jdoe@u22s1:~/ch9_tools_dev1/tool4_md5_linux$` **pwd**`/home/jdoe/ch9_tools_dev1/tool4_md5_linux``jdoe@u22s1:~/ch9_tools_dev1/tool4_md5_linux$` **ls -lh**`total 8.0K``-rw-rw-r-- 1 jdoe jdoe 254 Nov 26 18:05 devices_info.csv``-rw-rw-r-- 1 jdoe jdoe 686 Nov 26 18:05 md5_validate1.py` |

| ⑤ | 现在您需要修改`read_info5.py`代码中的最后一个`for`循环，因此任务是修改这个`for`循环，并添加一个函数来检查刚复制的IOS文件的MD5值，以及检查文件大小，以便稍后在闪存大小检查中使用。`jdoe@u22s1:~/ch9_tools_dev1/tool4_md5_linux$` **nano md5_validate1.py**`jdoe@u22s1:~/ch9_tools_dev1/tool4_md5_linux$` **cat md5_validate1.py**`import pandas as pd``df = pd.read_csv(r'./devices_info.csv')``number_of_rows = len(df.index)``# 读取值并保存为列表，将列作为df读取并保存为列表``devicename = list(df['devicename'])``device = list(df['device'])``devicetype = list(df['devicetype'])``ip = list(df['host'])``newios = list(df['newios'])``newiosmd5 = list(df['newiosmd5'])``# 将列表转换为device_list``device_list = []``for index, rows in df.iterrows():``device_append = [rows.devicename, rows.device, rows.devicetype, rows.host, rows.newios, rows.newiosmd5]``device_list.append(device_append)`**for x in device_list:****    newios, newiosmd5 = x[4], x[5].lower()****    print(newios, newiosmd5)** |

| ⑥ | 现在添加内置模块`os.path`和`hashlib`的导入代码。`hashlib`用于检查Linux服务器上文件的MD5值，`os.path`用于计算实际文件大小。脚本的中间部分与复制的脚本相同。但是，您将更改`device_list`中的`for x`：因此，脚本会返回服务器端计算的MD5值以及newios的大小，该大小稍后将用于检查路由器闪存上的可用空间是否能容纳新的IOS大小。更改后，`md5_validate1.py`应类似于以下内容：`jdoe@u22s1:~/ch9_tools_dev1/tool4_md5_linux$` **cp md5_validate1.py md5_validate2.py**`jdoe@u22s1:~/ch9_tools_dev1/tool4_md5_linux$` **nano md5_validate2.py**`jdoe@u22s1:~/ch9_tools_dev1/tool4_md5_linux$` **cat md5_validate2.py**`import pandas as pd`**import os.path****import hashlib***[... 为简洁起见省略，与read_info5.py相同]***for x in device_list:****    print(x[0])****    newios = x[4]****    newiosmd5 = x[5].lower()****    newiosmd5hash = hashlib.md5()****    file = open(f'/home/jdoe/ch9_tools_dev1/new_ios/{newios}', 'rb')****    content = file.read()****    newiosmd5hash.update(content)****    newiosmd5server = newiosmd5hash.hexdigest()****    print(newiosmd5server)****    newiossize = round(os.path.getsize(f'/home/jdoe/ch9_tools_dev1/new_ios/{newios}')/1000000,2)****    print(newiossize, "MB")** |

| ⑦ | 运行脚本。它应返回服务器端的IOS MD5值以及以兆字节为单位的实际IOS大小。您还将学习如何检查路由器的已用、可用和总大小，以确保闪存有足够的可用空间来容纳新的IOS。`jdoe@u22s1:~/ch9_tools_dev1/tool4_md5_linux$` **python md5_validate2.py**`c8kv01``13f0161a50210f2f21618fc59c5f5343``808.24 MB # 警告！计算差异，实际文件大小为771 MB``c8kv02``13f0161a50210f2f21618fc59c5f5343``808.24 MB # 警告！计算差异，实际文件大小为771 MB` |

| ⑧ | 一旦您对步骤3中的结果满意，就在最后一个打印行的末尾添加一个`if-else`语句，以了解如何通过测试两个MD5值来控制脚本流程。`jdoe@u22s1:~/ch9_tools_dev1/tool4_md5_linux$` **cp md5_validate2.py md5_validate3.py**`jdoe@u22s1:~/ch9_tools_dev1/tool4_md5_linux$` **nano md5_validate3.py**`jdoe@u22s1:~/ch9_tools_dev1/tool4_md5_linux$` **cat md5_validate3.py**`import pandas as pd``import os.path``import hashlib``df = pd.read_csv(r'./devices_info.csv')``number_of_rows = len(df.index)``# 读取值并保存为列表，将列作为df读取并保存为列表``devicename = list(df['devicename'])``device = list(df['device'])``devicetype = list(df['devicetype'])``ip = list(df['host'])``newios = list(df['newios'])``newiosmd5 = list(df['newiosmd5'])` |

你已为新的 IOS 文件完成了 MD5 校验工具，该工具现已准备集成到主 IOS 升级应用程序中。尽管思科路由器后续型号的闪存容量有所增加，但与现代计算机不同，网络设备的闪存空间仍然有限，主要用于存储主文件。因此，在 IOS 升级过程中，了解可用闪存空间是否能容纳新 IOS 文件仍然至关重要。接下来，我们着手开发一个工具，用于检查思科路由器上的剩余闪存空间。

## 工具开发 5：检查思科路由器的闪存空间

在之前的脚本中，你已经学会了如何获取服务器上的 IOS 文件大小，新 IOS 文件的大小为 808.24MB（警告！计算存在偏差！实际文件大小为 771MB）。在将新 IOS 文件上传到路由器的闪存之前，必须检查闪存中是否有足够的可用空间。如果闪存有足够的可用空间，则可以立即进行上传。但如果闪存空间不足，你将不得不删除旧文件或冗余文件；对于较旧的 IOS 设备，则需要从闪存中删除当前正在运行的 IOS 文件。在启动过程中，IOS 会从闪存复制并解压到随机存取存储器（RAM）中。在某些最新的思科平台上，文件已经预先解压，以节省开机自检（POST）过程的时间。无论哪种情况，你都需要为新 IOS 文件腾出足够的空间。要获取思科设备上的可用闪存空间，可以使用 `show flash:` 或 `dir` 命令，然后通过正则表达式解析相关信息。如果你知道要运行哪个命令以及需要哪些信息，获取这些数据就很容易。然而，许多厂商的网络设备并不提供 API 支持。同时，SNMP 在获取此类信息时也存在局限性。虽然这不是收集所需数据最智能或最复杂的方法，但对于某些设备来说，这可能是唯一的选择。

在计算出可用闪存空间后，如果 IOS 文件大小超过了可用闪存空间，你需要为用户（或脚本）提供一个选项，用于定位旧 IOS 文件并将其删除。有时，路由器的闪存中可能存在一个较大的文件，在这种情况下，你还需要为用户（或脚本）提供一个选项，用于搜索该文件并将其删除。以下步骤展示了如何实现这一目标。

| **#** | **任务** |
| --- | --- |
| ① | 创建另一个名为 `tool5_fsize_cisco` 的工作目录，然后创建一个新脚本来运行并捕获 `dir` 或 `show flash:` 命令的输出。编写以下脚本以捕获 Cisco 路由器上 `dir` 命令的输出。在 IOS XE 路由器上，使用 `dir` 命令更容易捕获信息，但 `show flash:` 命令在大多数设备上也能工作。本练习中，由于输出较短，请使用 `dir` 命令。`jdoe@u22s1:~/ch9_tools_dev1/tool4_md5_linux$` **cd ..**`jdoe@u22s1:~/ch9_tools_dev1$` **mkdir tool5_fsize_cisco && cd tool5_fsize_cisco**`jdoe@u22s1:~/ch9_tools_dev1/tool5_fsize_cisco$` **nano check_flash1.py**`jdoe@u22s1:~/ch9_tools_dev1/tool5_fsize_cisco$` **cat check_flash1.py****import time****from netmiko import ConnectHandler**`# 借用自 tool3_read_csv 目录中 read_info7.py 的结果。`**devices_list = [****    {****        'device_type': 'cisco_xe',****        'host': '192.168.127.111',****        'username': 'jdoe',****        'password': 'cisco123',****        'secret': 'cisco123'****    },****    {****        'device_type': 'cisco_xe',****        'host': '192.168.127.222',****        'username': 'jdoe',****        'password': 'cisco123',****        'secret': 'cisco123'****    }****]** |
|   | **for device in devices_list:****    net_connect = ConnectHandler(**device)****    net_connect.send_command("terminal length 0")****    showdir = net_connect.send_command("dir")****    # showflash = net_connect.send_command("show flash:")** `# 或者使用 'show flash:'`**    print(showdir)****    print("-" * 80)****    time.sleep(2)** |

|   | `# 将列表转换为 device_list``device_list = []``for index, rows in df.iterrows():``device_append = [rows.devicename, rows.device, \``rows.devicetype, rows.host, rows.newios, rows.newiosmd5]``device_list.append(device_append)`**for x in device_list:****    print(x[0])****    newios = x[4]****    newiosmd5 = str(x[5].lower()).strip()****    print(newiosmd5)****    newiosmd5hash = hashlib.md5()****    file = open(f'/home/jdoe/ch9_tools_dev1/new_ios/{newios}', 'rb')****    content = file.read()****    newiosmd5hash.update(content)****    newiosmd5server = newiosmd5hash.hexdigest()****    print(newiosmd5server.strip())****    newiossize = round(os.path.getsize(f'/home/jdoe/ch9_tools_dev1/new_ios/{newios}')/1000000, 2)****    print(newiossize, "MB")****    if newiosmd5server == newiosmd5:****        print("MD5 值匹配！")****    else:****        print("MD5 值不匹配。退出")****        exit()** |

| ⑨ | 当您运行脚本时，您将看到类似以下输出的结果。您现在已确认读取的信息已转换为 Python 变量，可在脚本中使用。您应该得到两个 MD5 值，一个由用户在 `device_info.csv` 文件中提供，另一个由 Linux 服务器计算得出。`jdoe@u22s1:~/ch9_tools_dev1/tool4_md5_linux$ python md5_validate3.py``c8kv01``13f0161a50210f2f21618fc59c5f5343 # 从 .csv 文件中读取，用户提供``13f0161a50210f2f21618fc59c5f5343 # 由 Linux 服务器计算``808.24 MB # 警告！计算差异，实际文件大小为 771 MB``MD5 值匹配！``c8kv02``13f0161a50210f2f21618fc59c5f5343 # 从 .csv 文件中读取，用户提供``13f0161a50210f2f21618fc59c5f5343 # 由 Linux 服务器计算``808.24 MB # 警告！计算差异，实际文件大小为 771 MB``MD5 值匹配！` |


| ② | 运行`check_flash1.py`脚本时，输出会显示文件详情和闪存使用情况。你感兴趣的是路由器闪存的空闲大小。这里，你关注的是`c8kv01`输出最后一行中的“11575476224 bytes total (10065227776 bytes free)”和`c8kv02`中的“11575476224 bytes total (10064220160 bytes free)”。`jdoe@u22s1:~/ch9_tools_dev1/tool5_fsize_cisco$` `python check_flash1.py` `Directory of bootflash:/` `262146 drwx 4096 Nov 26 2023 19:31:51 +00:00 tracelogs` *[...为简洁起见，省略输出]* `11 drwx 16384 Nov 26 2023 12:24:33 +00:00 lost+found` `11575476224 bytes total (10065227776 bytes free)` `---------------------------------------------------------------------` `Directory of bootflash:/` `131076 drwx 12288 Nov 26 2023 19:45:16 +00:00 tracelogs` *[...为简洁起见，省略输出]* `11 drwx 16384 Nov 25 2023 16:09:35 +00:00 lost+found` `11575476224 bytes total (10064220160 bytes free)` `---------------------------------------------------------------------` |

| ③ | 所以，这是来自第一台路由器的`dir`输出。在这里你将考验你的正则表达式知识。看看如何使用正则表达式来获取“bytes free”。`c8kv01#` `dir` `Directory of bootflash:/` `262146 drwx 4096 Nov 26 2023 19:31:51 +00:00 tracelogs` *[...为简洁起见，省略输出]* `11 drwx 16384 Nov 26 2023 12:24:33 +00:00 lost+found` `11575476224 bytes total (10065227776 bytes free)` 由于数字很多，你必须精确地定位数字，这可以通过使用正向先行断言来实现。因为数字位于`bytes free`之前，你可以将其作为搜索句柄，只需找到这个特定字符串前面的数字串即可。因此，所需的正则表达式如下所示：`\d+(?=\sbytes\sfree\))` `\d+`：匹配一个或多个数字。`(?=)`：表示正则表达式中的正向先行断言。它用于仅当一组字符后面跟着另一个指定模式时才匹配该组字符。`\sbytes\sfree\)`：查找字面字符串`"bytes free)"`，其前后有空白字符（`\s`），表示要匹配的特定字符序列。`\s`代表任何空白字符，而`"bytes free)"`是要匹配的字符串。因此，前面的正则表达式应匹配出现在`bytes free`之前的任何数字，在此示例中为10065227776。 |

| ④ | 复制第一个脚本并创建以下脚本来应用正则表达式：`jdoe@u22s1:~/ch9_tools_dev1/tool5_fsize_cisco$` `cp check_flash1.py check_flash2.py` `jdoe@u22s1:~/ch9_tools_dev1/tool5_fsize_cisco$` `nano check_flash2.py` `jdoe@u22s1:~/ch9_tools_dev1/tool5_fsize_cisco$` `cat check_flash2.py` `import time` `from netmiko import ConnectHandler` `import re` `# 导入 re 模块` `# 借用自 read_info7.py 的结果` `devices_list = [` `{` `'device_type': 'cisco_xe',` `'host': '192.168.127.111',` `'username': 'jdoe',` `'password': 'cisco123',` `'secret': 'cisco123'` `},` `{` `'device_type': 'cisco_xe',` `'host': '192.168.127.222',` `'username': 'jdoe',` `'password': 'cisco123',` `'secret': 'cisco123'` `}` `]` `for device in devices_list:` `net_connect = ConnectHandler(**device)` `net_connect.send_command("terminal length 0")` `showdir = net_connect.send_command("dir")` |

|   | `# showflash = net_connect.send_command("show flash:")` `# print(showdir) # 注释掉该行` `print("-" * 80)` `time.sleep(2)` `p1 = re.compile("\d+(?=\sbytes\sfree\))")` `# 编译后的正则表达式` `m1 = p1.findall(showdir)` `# 匹配正则表达式` `flashfree = (int(m1[0]) / 1000000)` `# 将字节转换为 MB` `print(flashfree)` |

| ⑤ | 运行前面的脚本，现在你得到了以兆字节为单位的空闲字节数。第一个值来自`c8kv01`，第二个值来自`c8kv02`。`jdoe@u22s1:~/ch9_tools_dev1/tool5_fsize_cisco$` `python check_flash2.py` `---------------------------------------------------------------------` `10065.227776 # 空闲闪存空间（MB），c8kv01` `---------------------------------------------------------------------` `10064.22016 # 空闲闪存空间（MB），c8kv02` |

将前面的脚本与之前练习中的`md5_validate2.py`结合使用时，你可以验证闪存上的空闲空间是否能够容纳新 IOS 文件的大小。应用程序流程可以根据此比较结果进行调整。两台路由器都有超过 10GB 的空闲闪存，而新 IOS 文件大小为 808.24MB（#警告！计算存在差异；实际文件大小为 771MB）。在上传新文件到闪存之前，你无需删除任何文件。然而，如前所述，较旧的 Cisco 设备通常闪存空间有限，这就需要脚本为用户提供从闪存中删除文件的选项，以便容纳新的 IOS 上传。

通常，在对关键任务设备（如边缘路由器或核心/骨干交换机）进行 IOS 升级时，工程师会花费超过 80% 的时间来准备此类变更。解决闪存空间限制是此准备工作的关键部分，并且通常在变更规划过程的早期就会被发现。虽然大多数闪存空间问题必须在实际升级前解决，但有时工程师可能会尝试加快这一准备过程。

当代的 IT 驱动型公司通常遵循 ITIL 流程来指导变更管理。此类变更的负责人会在获得利益相关者批准之前进行端到端检查，确保在实施前做好细致准备。因此，为了简化本章内容，我将省略提供用户选项以删除或搜索目录中文件的脚本。

## 工具开发 6：备份运行配置、接口状态和路由表

假设你的路由器拥有足够的闪存来存放新的 IOS，下一步就是备份运行配置。在大多数生产环境中，路由器的配置会定期备份，通常是每天或每周，备份到专用的配置备份服务器上。这里，关键是要确保被升级设备最后备份的配置不超过几个小时。本质上，在路由器重新加载之前，最新的`running-config`备份至关重要。

使用 Python 脚本，有两种方法可以备份路由器的运行配置。第一种方法是将配置保存到 Python 服务器的本地磁盘上，而第二种方法则使用`copy running-config tftp/ftp:`命令。后者更适合长期存储，而当系统意外丢失配置时，备份到你的服务器就足够了。因此，你将学习使用 SSH 连接的`show`命令来保存运行配置。

在实施任何更改之前，必须在启动路由器重新加载之前创建运行配置的备份。

| **#** | **任务** |

| --- | --- |


### 创建备份工具

创建一个新目录来开发一个新工具。由于我在前面的章节中已经介绍过类似的内容，你可能对文件处理已经很熟悉了。这个工具将一次性编写完成，不再赘述。请跟着输入每个单词，并参考代码行中的解释。该脚本为每个设备生成包含各自变量的字典，以简化流程。使用每个设备的 IP 地址作为文件名的一部分，可以确保为每个设备创建唯一的备份。这可以防止多个设备的配置存储在一个文件中，有助于未来的故障排除。你可以灵活地执行各种 `show` 命令来备份路由器的配置。对于 Cisco 路由器，基本命令包括 `show running-config`、`show ip route` 和 `show ip interface brief`。同样，在处理 Cisco 交换机时，像 `show running-config`、`show ip interface brief` 和 `show switch` 这样的命令会很有用。让我们开始编写并执行这段代码。

```bash
jdoe@u22s1:~/ch9_tools_dev1/tool5_fsize_cisco$ cd ..
jdoe@u22s1:~/ch9_tools_dev1$ mkdir tool6_make_backup && cd tool6_make_backup
jdoe@u22s1:~/ch9_tools_dev1/tool6_make_backup$ nano make_backup1.py
jdoe@u22s1:~/ch9_tools_dev1/tool6_make_backup$ cat make_backup1.py
```

```python
import time
from netmiko import ConnectHandler

# 将字典列表转换回各个变量
device1 = {
    'device_type': 'cisco_xe',
    'host': '192.168.127.111',
    'username': 'jdoe',
    'password': 'cisco123',
    'secret': 'cisco123'
}

device2 = {
    'device_type': 'cisco_xe',
    'host': '192.168.127.222',
    'username': 'jdoe',
    'password': 'cisco123',
    'secret': 'cisco123'
}

devices_list = [device1, device2]  # 创建一个设备列表

for device in devices_list:  # 从设备列表中读取每个设备
    print(device)  # 开发期间打印每个设备的信息
    ip = str(device['host'])  # 为了创建唯一的文件名，将设备的 IP 地址赋值给变量 ip
    f1 = open(ip + '_show_run_1.txt', 'w+')  # 创建并打开 f1
    net_connect = ConnectHandler(**device)  # 连接到设备，** 表示解析字典
    net_connect.send_command("terminal length 0")  # 将终端长度更改为 0
    showrun = net_connect.send_command("show running-config")  # 运行 show run 并将结果保存到 showrun 变量
    f1.write(showrun)  # 将 showrun 写入 f1。showrun 存储在内存中。
    time.sleep(1)  # 暂停 1 秒
    f1.close()  # 关闭 f1

    # 其余代码与上面相同，只是文件名和实际命令不同
    f2 = open(ip + '_show_ip_route_1.txt', 'w')  # 创建并打开 f2
    showiproute = net_connect.send_command("show ip route")
    f2.write(showiproute)
    time.sleep(1)
    f2.close()

    f3 = open(ip + '_show_ip_int_bri_1.txt', 'w')
    showiproute = net_connect.send_command("show ip interface brief")
    f3.write(showiproute)
    time.sleep(1)
    f3.close()

print("所有任务已成功完成")  # 提示信息，让你知道所有任务已完成
```

### 执行脚本

现在执行脚本。它将通过运行你选择的 `show` 命令来创建备份。这里你将三个 `show` 命令的输出捕获到不同的文件中。稍后，`升级后`检查将重新运行相同的命令并创建重新加载后的文件。然后，脚本将执行升级后检查，以确保前后配置保持一致，并且 IOS 升级没有导致任何故障。编写完 `make_backup1.py` Python 代码后，运行它以创建 `show` 命令的备份。

```bash
jdoe@u22s1:~/ch9_tools_dev1/tool6_make_backup$ ls -lh
总计 4.0K
-rw-rw-r-- 1 jdoe jdoe 1.1K 11 月 26 20:26 make_backup1.py
jdoe@u22s1:~/ch9_tools_dev1/tool6_make_backup$ python make_backup1.py
所有任务已成功完成
jdoe@u22s1:~/ch9_tools_dev1/tool6_make_backup$ ls -lh
总计 36K
-rw-rw-r-- 1 jdoe jdoe 323 11 月 26 20:26 192.168.127.111_show_ip_int_bri_1.txt
-rw-rw-r-- 1 jdoe jdoe 1.1K 11 月 26 20:26 192.168.127.111_show_ip_route_1.txt
-rw-rw-r-- 1 jdoe jdoe 5.9K 11 月 26 20:26 192.168.127.111_show_run_1.txt
-rw-rw-r-- 1 jdoe jdoe 323 11 月 26 20:26 192.168.127.222_show_ip_int_bri_1.txt
-rw-rw-r-- 1 jdoe jdoe 1.1K 11 月 26 20:26 192.168.127.222_show_ip_route_1.txt
-rw-rw-r-- 1 jdoe jdoe 5.9K 11 月 26 20:26 192.168.127.222_show_run_1.txt
-rw-rw-r-- 1 jdoe jdoe 1.1K 11 月 26 20:26 make_backup1.py
```

### 可选的预检和事后检查命令

可选地，如果你希望更全面地执行预检和事后检查，可以使用以下 `show` 命令捕获更多路由器状态信息。这些命令适用于 IOS-XE 路由器，且大多数也可用于基于 IOS-XE 的交换机（参见表 9-1）。对于其他 `show` 命令，请参考思科官方文档。

**表 9-1：用于预检和事后检查的实用 Cisco show 命令**

| 命令 | 描述 |
| --- | --- |
| `show clock` | 显示当前系统时间和日期。 |
| `show ver &#124; in uptime` | 显示系统自上次重新加载以来的运行时间。 |
| `show ip route` | 提供路由表条目。 |
| `show version` | 提供详细的系统信息。 |
| `show running-config` | 显示当前运行配置。 |
| `show cdp` | 显示思科发现协议（CDP）信息。 |
| `show cdp neighbors` | 显示通过 CDP 发现的直连设备。 |
| `show ip interface brief` | 汇总 IP 接口的状态。 |
| `show interfaces` | 提供有关接口的详细信息。 |
| `show run &#124; be line vty` | 显示与 VTY 相关的配置行。 |
| `show run &#124; in username` | 过滤包含“username”的配置行。 |
| `show run &#124; in aaa` | 过滤与 AAA 相关的配置行。 |
| `show run license summary` | 汇总许可信息。 |


| `show run license status` | 显示许可的当前状态。 |
| `show run license all` | 显示所有许可信息。 |
| `show logging` | 显示系统日志消息。 |

*来源：* [*https://wordpress.com/post/italchemy.wordpress.com/5777*](https://wordpress.com/post/italchemy.wordpress.com/5777)

恭喜你完成了本章的第六个也是最后一个工具！通过使用各种 `show` 命令，你已赋予该工具捕获运行配置和运行状态的能力。这一步至关重要，因为它为最新的稳定配置和设备状态建立了基准。有了关键设备配置的全面备份，你可以在变更窗口期间从任何意外故障中快速恢复，从而确保最短的停机时间和高效的故障排除。如前所述，这些工具可以作为独立的微型工具使用，但当你在第 11 章中将它们组合起来时，你将看到这些工具的真正威力。

第 9 章以介绍六个基本工具作为结束。旅程并未就此结束；在下一章中，你将更深入地研究 IOS 升级工具，探索诸如 IOS 上传和路由器重新加载工具等功能。请保持专注，继续增强你管理和优化网络运营的武器库。

## 总结

本章即将结束，留下了一系列宝贵的工具，这些工具将工程师的手动任务转化为基于 Python 的逻辑工具。本章中打造的每个工具都有特定用途，增强了网络工程师在 IOS 升级任务中的能力。从验证网络连接和收集用户输入，到确保新 IOS 文件的完整性以及检查 Cisco 路由器上的闪存大小，这些工具共同构成了一个强大的武器库。最后的工具开发通过使用 Cisco IOS 强大的 `show` 命令对运行配置、接口状态和路由表进行全面备份，提供了关键的安全保障。这些经过专门设计和讨论的工具将成为效率的灯塔，使工程师能够娴熟地应对 IOS 升级的复杂性。它们为未来的工作奠定了基础，为剩余章节中更高级的工具开发和策略搭建了舞台。当你告别第 9 章时，旅程仍在继续。这些工具仅标志着 IOS 升级工具开发的前半部分，为工程师提供了必要的技能和资源，以应对网络设备操作系统升级和补丁管理不断扩展领域中不断变化的挑战。在下一章中，你将致力于完成你的工具开发。
