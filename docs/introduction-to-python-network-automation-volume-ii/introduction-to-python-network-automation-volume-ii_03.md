# 3. Python 网络自动化实验：SSH 实战，paramiko 和 netmiko 实验

欢迎来到第 3 章，这是一次深入 Python SSH 库——`paramiko` 和 `netmiko`——的沉浸式旅程，它们是管理网络设备不可或缺的工具。本章深入探讨了 SSH 在网络基础设施中持久的作用，追溯了远程管理工具的演变，并探索了 `paramiko` 和 `netmiko` 库的强大功能。这是一次将网络和 Python 编程概念的复杂图景编织成实际应用的动手实践体验。准备好穿越一系列提供真实世界体验的实验吧，从理解 Linux 服务器和 Cisco 设备上的 SSH 功能开始，接着是利用 `paramiko` 的 Python SSH 实验。你将参与交互式实验，重点是在 Cisco 设备上配置设备设置，例如时钟、时区和 NTP 服务器。此外，探索性实验将演示保留运行配置的交互式 `paramiko` 脚本。过渡到 `netmiko` 库，你将学习如何在实践实验中安装和使用它，包括使用字典存储设备信息、编写 `netmiko` 禁用 Telnet 脚本、进行配置比较，以及检查设备间的 SSH 密钥交换——网络设备到 Linux 以及网络设备到网络设备。这里的动手方法将为你提供实用的见解，使你能够立即在工作中应用这些 SSH 模块。此外，这些实验构成了构建 IOS XE 升级应用程序的基石，并提供了对自动化设备升级的深入探索。

![](img/563130_2_En_3_Figa_HTML.jpg)

一个框图包含 5 个标记为 1、2、3、4 和 5 的方块，第四个方块上有一个蛇形符号。

## SSH 在网络基础设施中的持久作用：驾驭远程管理工具的演变

自 1995 年引入以来，SSH（安全外壳）一直是现代企业网络管理中的重要工具。尽管技术不断进步，SSH 在远程企业设备管理中仍然占据着突出地位，作为 1969 年引入的过时 Telnet 协议的一种更安全的替代方案。如今，网络和系统工程师仍然青睐 SSH，因为它具有强大的安全特性和功能，使其有别于基于 GUI 的工具。

尽管出现了更新的部署方法，如即插即用和零接触配置，以及 2000 年代基于软件的企业网络设备管理方法（如 API 和 Webhooks）的兴起，但当 GUI、API 或操作系统遇到问题时，SSH 仍然是不可或缺的后备选择。其持久的吸引力使其成为连接到远程企业网络设备的首选方法，并且在可预见的未来很可能保持其主导地位。

例如，基于云的解决方案的物理交换机的初始化和配置在很大程度上依赖于 SSH 访问，无论是在工厂还是在暂存阶段，以及在生产环境中部署物理基础设施时。尽管许多软件开发人员、DevOps 和 SRE 工程师与硬件有所脱节，但对于真正的基础设施（包括网络）工程师来说，了解底层物理基础设施仍然至关重要。无论是公有云、私有云还是混合云系统，都广泛依赖数据中心中基于硬件的服务器。它们仍然依赖 SSH 和控制台连接等传统方法。

向驻留在云中的软件驱动网络设备的转变是显而易见的；然而，尽管管理方法发生了变化，基础网络概念依然存在。如今，关键基础设施作为软件运行在远程数据中心服务器上，这凸显了“别人的计算机”概念的相关性，尤其是在基础设施工程领域。

虽然大多数开发人员和工程师的主要关注点在于软件和应用程序，而忽略了深入的网络和基础设施理解，但保持对基础设施管理的基本理解仍然至关重要。尽管计算和应用程序消费的格局在不断演变，但由网络和基础设施专家管理的核心基础设施仍然依赖于传统实践。在这个基础设施层面，“老式”控制台和 SSH 连接的可靠性和熟悉度对于维持所有人的正常运转仍然至关重要。



## 使用 paramiko 和 netmiko 库的 Python 网络自动化实验

在上一章中，你通过 Telnet 实验深入了解了 Python 网络基础概念。无论是使用 Telnet 还是 SSH，这些 Python 网络原理都可以无缝应用于你的场景。然而，SSH 作为一种比 Telnet 安全得多的远程登录协议，需要专门的 SSH 库来访问网络设备。

众所周知，Telnet 是一种明文网络协议，因此其安全性远不及 SSH。在大多数安全网络中，Telnet 通常被禁止使用，只允许加密的 SSH 连接。在设备之间建立 SSH 连接时，并非像无线网络那样仅通过预共享密钥连接。设备必须就通信协议、密钥交换算法、主机密钥算法以及用于编码和解码通信的密码达成一致。

请系好安全带，在本章中，你将深入实践 SSH 实现，探索各种设备之间使用的 SSH 密钥交换方法，包括网络设备到 Linux 以及网络设备到网络设备。理解这些 SSH 基础知识对于在你的 Python 脚本中充分利用该协议的潜力至关重要。

在 Python 中使用 SSH 连接到 Cisco 设备，需要先在 Python 服务器上安装 Python `paramiko` 库，并在 Cisco 设备上配置加密的 RSA 密钥。为了开启本章的学习，让我们深入探索 SSH 协议，该协议将在本书的剩余部分被广泛使用。重点将放在 SSH 协议的实际应用方面，揭示每个系统上运行的 SSH 具体版本，并理解隐藏在你的 Python 服务器和网络设备中的 SSH 信息。完成这一探索后，你将进入 Python SSH 库 `paramiko` 的安装环节，并在本章中开启你的 SSH 实验之旅。

提示

**访问源代码**

虽然我鼓励你逐行输入代码以获得真实的编码体验，但如果你需要节省时间并加快学习进度，也可以使用复制粘贴的方法在你的环境中运行代码。本书中使用的所有 Python 代码（脚本）均可通过作者或出版商的 GitHub 仓库获取。

作者 GitHub：[`https://github.com/pynetauto/apress_pynetauto_ed2.0/tree/main/source_codes/Part2`](https://github.com/pynetauto/apress_pynetauto_ed2.0/tree/main/source_codes/Part2)

Apress GitHub：[`https://github.com/Apress`](https://github.com/Apress)

## 在 Linux 服务器上检查 SSH 的运行情况

作为预防措施，最佳实践是检查设备上使用的 SSH 版本和 SSH 认证方法。你将学习如何在你的 Python 服务器 `u22s1` 上发现与 SSH 相关的信息。

首先，你可以通过查看 `sshd_config` 文件来检查服务器上允许的认证方法，但该文件并未提供太多细节，而且你知道这些信息位于 Linux 服务器上的另一个文件中。这既是好消息也是坏消息，因为它允许你自定义认证方法——这对我们这样的用户来说是个好消息。

```
jdoe@u22s1:~$ sudo cat /etc/ssh/sshd_config
[...为简洁起见省略]
其次，使用 ssh -V 命令检查你的 Ubuntu Python 服务器 u22s1 上的 SSH 版本。现在你已经检查了 OpenSSH 的运行情况，让我们看看如何挖掘有关此应用程序的更多详细信息。
jdoe@u22s1:~$ ssh -V
OpenSSH_8.9p1 Ubuntu-3ubuntu0.4, OpenSSL 3.0.2 15 Mar 2022
```

接下来，运行 `ssh -v` 命令。输出将为你提供使用信息。高亮显示的是更常用的选项。你可以使用这些选项来了解更多关于 Linux 服务器上运行的 SSH 服务的信息。

```
jdoe@u22s1:~$ ssh -v
usage: ssh [-46AaCfGgKkMNnqsTtVvXxYy] [-B bind_interface]
[-b bind_address] [-c cipher_spec] [-D [bind_address:]port]
[-E log_file] [-e escape_char] [-F configfile] [-I pkcs11]
[-i identity_file] [-J [user@]host[:port]] [-L address]
[-l login_name] [-m mac_spec] [-O ctl_cmd] [-o option] [-p port]
[-Q query_option] [-R address] [-S ctl_path] [-W host:port]
[-w local_tun[:remote_tun]] destination [command [argument ...]]
```

现在，使用 `ssh -Q` 命令来验证服务器上支持的认证方法。这些命令提供了你的 Linux 服务器所支持的丰富详细的 SSH 信息。在完成初始实验后，你还会发现一种更便捷的方法来获取这些信息，即使用 `nmap`。`nmap` 命令将用于服务器、路由器和交换机。

表 3-1

用于检查 OpenSSH 支持的认证方法的 ssh -Q 查询选项

| SSH -Q 命令 | 描述 |
| --- | --- |
| `ssh -Q cipher` | **显示支持的密码列表。** |
| `ssh -Q cipher-auth` | 显示支持的认证加密密码。 |
| `ssh -Q mac` | 显示可用的消息认证码（MAC）算法。 |
| `ssh -Q kex` | **列出支持的密钥交换算法。** |
| `ssh -Q key` | **显示支持的密钥类型。** |
| `ssh -Q key-cert` | 显示认证密钥支持的密钥类型。 |
| `ssh -Q key-sig` | 列出密钥支持的签名算法。 |
| `ssh -Q help` | 提供查询选项的帮助。 |

在本实验中，你主要关注 `ssh -Q cipher`、`ssh -Q kex` 和 `ssh -Q key` 命令的输出，但你可以尝试表 3-1 中建议的所有命令。为了帮助你理解，我提取了完整的输出，并高亮显示了本实验中使用的关键密码、密钥交换和密钥。

```
jdoe@u22s1:~$ ssh -Q cipher
3des-cbc
aes128-cbc
aes192-cbc
aes256-cbc
aes128-ctr
aes192-ctr
aes256-ctr
aes128-gcm@openssh.com
aes256-gcm@openssh.com
chacha20-poly1305@openssh.com
jdoe@u22s1:~$ ssh -Q kex
diffie-hellman-group1-sha1
diffie-hellman-group14-sha1
diffie-hellman-group14-sha256
diffie-hellman-group16-sha512
diffie-hellman-group18-sha512
diffie-hellman-group-exchange-sha1
diffie-hellman-group-exchange-sha256
ecdh-sha2-nistp256
ecdh-sha2-nistp384
ecdh-sha2-nistp521
curve25519-sha256
curve25519-sha256@libssh.org
sntrup761x25519-sha512@openssh.com
jdoe@u22s1:~$ ssh -Q key
ssh-ed25519
ssh-ed25519-cert-v01@openssh.com
sk-ssh-ed25519@openssh.com
sk-ssh-ed25519-cert-v01@openssh.com
ssh-rsa
ssh-dss
ecdsa-sha2-nistp256
ecdsa-sha2-nistp384
ecdsa-sha2-nistp521
sk-ecdsa-sha2-nistp256@openssh.com
ssh-rsa-cert-v01@openssh.com
ssh-dss-cert-v01@openssh.com
ecdsa-sha2-nistp256-cert-v01@openssh.com
ecdsa-sha2-nistp384-cert-v01@openssh.com
ecdsa-sha2-nistp521-cert-v01@openssh.com
sk-ecdsa-sha2-nistp256-cert-v01@openssh.com
```



## 在 Cisco 设备上检查 SSH 运行情况

让我们检查一下 Cisco 设备上的 SSH 详细信息。在 `R2`、`SW1` 和 `R1` 上使用 `show ip ssh` 命令。输出结果与 `r3` 和 `sw2` 类似。在 `R1` 上，此命令仅显示有限信息，因为这是一台较旧的 IOS 设备。在这些示例中，您可以比较路由器和交换机之间不同的身份验证方法，但它们几乎相同。这些信息在您的第一个 SSH 实验中会派上用场。

```
R2#show ip ssh
SSH Enabled - version 1.99
Authentication methods:publickey,keyboard-interactive,password
Authentication Publickey Algorithms:x509v3-ssh-rsa,ssh-rsa
Hostkey Algorithms:x509v3-ssh-rsa,ssh-rsa
Encryption Algorithms:aes128-ctr,aes192-ctr,aes256-ctr
MAC Algorithms:hmac-sha2-256,hmac-sha2-512,hmac-sha1,hmac-sha1-96
KEX Algorithms:diffie-hellman-group-exchange-sha1,diffie-hellman-group14-sha1
Authentication timeout: 120 secs; Authentication retries: 3
Minimum expected Diffie Hellman key size : 2048 bits
IOS Keys in SECSH format(ssh-rsa, base64 encoded): R2.pynetauto.local
ssh-rsa AAAAB3NzaC1yc2EAAAADAQABAAAAgQDDTCIMdKtzN0c/OLIMpBn6Tr8Xv5dcYhDIzEAIqJmK
hO8N4COB68EYEgUrXAXM+6bngiIzAt7ppoyaXAwSab+P50hA07CCZCSaLZUJrD9u26Vg7q++vnsbXrcM
7UXoTytx3sylem4Tym55B6SlLjThdUlNlOlRzkXrKkrPv+k/tQ==
SW1#show ip ssh
SSH Enabled - version 1.99
Authentication methods:publickey,keyboard-interactive,password
Encryption Algorithms:aes128-ctr,aes192-ctr,aes256-ctr,aes128-cbc,3des-cbc,aes192-cbc,aes256-cbc
MAC Algorithms:hmac-sha1,hmac-sha1-96
Authentication timeout: 120 secs; Authentication retries: 3
Minimum expected Diffie Hellman key size : 1024 bits
IOS Keys in SECSH format(ssh-rsa, base64 encoded): SW1.pynetauto.local
ssh-rsa AAAAB3NzaC1yc2EAAAADAQABAAAAgQCcB2EEDR4qu4jiTfORe9pOm7QhBHLk6057c2GsLDdx
9slXy8PxOdmH0J/xa1cwZBK3RlaoOPHKHmCVm8w0zPJ+hNdpmvc6pvRMPOcpCa4DCykbP2bqS26LOgkp
33Bgn+SIwiFKNY6xZX7XwON+fNtdnAlm2uNNEwz7Cv8STbPkUQ==
R1#show ip ssh
SSH Enabled - version 1.99
Authentication timeout: 120 secs; Authentication retries: 3
```

您已经快速查看了服务器和网络设备上的 SSH 设置，现在是时候回到 Python 服务器并安装 `paramiko` 库来开始第一个实验了。

## Python SSH 实验：paramiko

在您的 Python 自动化服务器 `u22s1` 上，您可以使用如下所示的 `pip` 命令安装 `paramiko`。此命令适用于基于 Debian 或 Red Hat 的 Linux 发行版。如果您在 Linux 安装中使用的是带有 dist-packages 2.9.3 的 Python 3，则可能无需单独安装此 SSH 库。此外，使用带有 grep 选项的 `pip freeze` 命令来检查 `paramiko` 的版本。

```
jdoe@u22s1:~$ pip3 install paramiko
[...为简洁起见省略]
jdoe@u22s1:~$ pip freeze | grep paramiko
paramiko==2.9.3
```

确认 `paramiko` 已在您的服务器上后，快速运行 Python 解释器会话，并运行 `import` `paramiko` 以检查该库是否可以无错误导入。准备就绪后，在查看 SSH 实验 1 中使用的设备后，即可开始第一个 SSH 实验。

```
jdoe@u22s1:~$ python
Python 3.10.12 (main, Jun 11 2023, 05:26:28) [GCC 11.4.0] on linux
Type "help", "copyright", "credits" or "license" for more information.
>>> import paramiko
>>> # 如果没有错误，则说明您已准备好进入实验 1。使用 'exit()' 退出 Python。
```

## paramiko 实验 1：在 Python 解释器中交互式配置所有设备的时钟和时区

您将参与一个交互式 SSH 会话，从 Python 解释器 shell 管理您的网络设备。在通过 SSH 连接到 Cisco 设备之前，第一步是为每个设备生成 RSA 密钥。由于您在实验中不会使用 AAA RADIUS 服务器进行身份验证，因此您将为每个设备创建本地证书。按照概述的任务为第一个 SSH 实验做准备。在此实验中，您将登录到 Python 服务器上的 Python 解释器，并创建一个实时脚本来与所有路由器和交换机交互，调整它们的时间和时区设置。我希望您启动所有三台路由器和两台交换机以及您的服务器。但是，如果您的 PC 运行的是较旧、性能较低的 CPU 或内存有限，则只需启动一台路由器和一台交换机。此方法旨在防止实验期间出现潜在的 CPU 高利用率和内存争用问题。请参考图 3-1 进行指导。

![](img/563130_2_En_3_Fig1_HTML.jpg)

一个模型图通过 NAT 连接了互联网、装有 Windows 11 的主机 PC、以太网、VM net 8 和 VMware 虚拟化网络。虚拟化网络通过 f0、g0 和 vlan 1 连接了 GNS3 VM 下的 Python 自动化服务器 u22s1、GW、VM net 8 网络、R1 IOS、R2、r3、SW1 和 sw2。

图 3-1

SSH paramiko 实验 1，使用的设备

此外，在第一个 SSH 实验之后，我还包含了对网络设备与 Linux 服务器之间 SSH 的深入实践探索，以进一步扩展您的知识。



| **#** | **任务** |
| --- | --- |
| ① | 1-1\. 使用以下 Cisco IOS 命令在每个设备上创建 1024 位本地 RSA 密钥以用于 SSH 连接，但暂时让设备同时支持 SSH 和 Telnet。以下示例仅显示 `R2` 路由器上的配置，但相同的配置必须应用于所有其他设备。`R2#`**configure terminal**`R2(config)#`**ip domain-name pynetauto.local**`R2(config)#`**crypto key generate rsa**`The name for the keys will be: R2.pynetauto.local``Choose the size of the key modulus in the range of 360 to 4096 for your``General Purpose Keys. Choosing a key modulus greater than 512 may take``a few minutes.``How many bits in the modulus [512]:` **1024**`% Generating 1024 bit RSA keys, keys will be non-exportable...``[OK] (elapsed time was 3 seconds)``R2(config)#``*Aug  9 13:04:41.381: %SSH-5-ENABLED: SSH 1.99 has been enabled``R2(config)#`**line vty 0 15**`R2(config-line)#`**transport input all** `# 允许 SSH 和 Telnet 远程连接``R2(config-line)#`**end**`R2#`**write memory**1-2a. 现在将此配置应用于 `R2`、`SW1`、`sw2` 和 `R1`。您可以一次性复制以下命令，然后粘贴到每个设备的控制台中：**conf t****ip domain-name pynetauto.local****crypto key generate rsa****1024****!** |
|   | **line vty 0 15****transport input all****end****!****write memory**1-2b. **可选地**，您可以使用 telnetlib Python 脚本配置设备。但是，由于本章专门讨论 SSH，您的任务仅限于配置五台设备。为此，**允许您使用传统的复制粘贴方法**。不过，我在 `ch3` 文件夹中提供了 `config_rsa_telnet.py` 文件。此文件可用于替代复制粘贴方法。系统会提示您为每个设备输入用户名和密码。请随时探索和尝试此 Python 脚本。**对于本特定部分，我强烈建议坚持使用手动方法，以确保正确的配置条目。此步骤对于本章以及后续章节中所有后续实验的成功至关重要。** |
| ② | 此外，如果您想从 Linux 服务器测试到网络设备的 SSH 连接，可以使用 `ssh user_name@IP_address` 命令。然而，由于 Cisco 设备使用的 SSH 密钥交换方法较旧，您在 Linux 服务器和 Cisco 网络设备之间交换密钥时可能会遇到某些 SSH 挑战。2-1\. 让我们首先看看如何使用 R1 和 IOS 设备解决此问题。当您运行标准 SSH 命令时，IOS 路由器在端口 22 上提供了一种不支持的密钥交换方法。`jdoe@u22s1:~$` **ssh jdoe@192.168.127.133**Unable to negotiate with 192.168.127.133 port 22: no matching key exchange method found. Their offer: diffie-hellman-group1-sha12-2\. 现在使用 `-oKexAlgorithms=+` 命令并附加步骤 2-1 中的 `diffie-helman` 提议。这次会提示另一条消息，指出旧 IOS 路由器为主机密钥类型提供了 ssh-rsa。`jdoe@u22s1:~$` **ssh jdoe@192.168.127.133 -oKexAlgorithms=+diffie-hellman-group1-sha1** |
|   | Unable to negotiate with 192.168.127.133 port 22: no matching host key type found. Their offer: ssh-rsa2-3\. 要接受 `ssh-rsa` 主机密钥类型提议，请在命令后附加 `-oHostkeyAlgorithms=ssh-rsa`。现在，它会提示密码不匹配。`jdoe@u22s1:~$` **ssh jdoe@192.168.127.133 -oKexAlgorithms=+diffie-hellman-group1-sha1 -oHostkeyAlgorithms=ssh-rsa**Unable to negotiate with 192.168.127.133 port 22: no matching cipher found. Their offer: aes128-cbc,3des-cbc,aes192-cbc,aes256-cbc2-4\. 要解决此问题，您可以通过添加 `-c aes256-cbc` 选项来增强命令，并检查它是否允许您继续。如果一切按预期工作，您将收到一个 RSA 密钥指纹提议。幸运的是，这次它确实有效，这让人大大松了一口气，并使您免于进一步检查其他 SSH 密钥相关消息。此外，**不要接受密钥；而是使用中断序列** **拒绝该提议并继续下一步。**`jdoe@u22s1:~$` **ssh jdoe@192.168.127.133 -oKexAlgorithms=+diffie-hellman-group1-sha1 -oHostkeyAlgorithms=ssh-rsa -c aes256-cbc**The authenticity of host ‘192.168.127.133 (192.168.127.133)’ can’t be established.RSA key fingerprint is SHA256:ULiBawN9ozpSo9C1ERp8cuCdSdeZjOHLIGpcEiYlrOw.This key is not known by any other namesAre you sure you want to continue connecting (yes/no/[fingerprint])? **^C** #Ctrl+C 中断`jdoe@u22s1:~$`2-5\. 因此，您已经了解到，对于 Linux 服务器通过 SSH 连接到较旧的基于 Cisco IOS 的路由器，它必须匹配 `R1` 支持的三种 SSH 算法，即 `kex`、`主机密钥` 和 `密码`（参见图 3-2）。![](img/563130_2_En_3_Fig2_HTML.jpg)一个流程图通过匹配的 kex 算法、匹配的主机密钥算法和匹配的密码，将 Python 自动化服务器 u 2 2 s 1 和 R 1 I O S 及其各自的 IP 地址连接起来。图 3-2SSH paramiko 实验 1，Linux 到 IOS 路由器的 SSH 密钥交换 |
|   | 2-6\. 现在您不想编写长命令来通过 SSH 连接到 `R1`，因此您可以简化此操作并使用标准 SSH 命令。永久解决此问题的一种方法是将这些设置添加到用户的 SSH 配置文件中。现在修改 `/home/user_name/.ssh/config` 文件下的 `config` 文件，如下所示：`jdoe@u22s1:~$` **sudo nano ~/.ssh/config****Host 192.168.127.133****    KexAlgorithms diffie-hellman-group1-sha1****    HostkeyAlgorithms ssh-rsa****    Ciphers aes128-cbc,3des-cbc,aes192-cbc,aes256-cbc**2-7\. 现在，通过 SSH 连接到 `R1` 以接受 RSA 密钥指纹并登录。确认登录后，使用 `exit` 命令返回 `u22s1`。`jdoe@u22s1:~$` **ssh jdoe@192.168.127.133**`The authenticity of host '192.168.127.133 (192.168.127.133)' can't be established.``RSA key fingerprint is SHA256:ULiBawN9ozpSo9C1ERp8cuCdSdeZjOHLIGpcEiYlrOw.``This key is not known by any other names``Are you sure you want to continue connecting (yes/no/[fingerprint])?` **yes**`Warning: Permanently added '192.168.127.133' (RSA) to the list of known hosts.``(jdoe@192.168.127.133) Password:` ************`R1#`**exit**Connection to 192.168.127.133 closed.`jdoe@u22s1:~$ # 返回 Python 服务器` |
|   | 2-8\. 第二次登录。RSA 密钥指纹现在位于您的 Linux 服务器的 SSH 配置中；它不再提示接受新密钥。`jdoe@u22s1:~$` **ssh jdoe@192.168.127.133**`(jdoe@192.168.127.133) Password:` ************`R1#`**exit**`Connection to 192.168.127.133 closed.``jdoe@u22s1:~$`2-9\. 用于 SSH 连接的已接受 RSA 密钥指纹通常存储在本地机器的 `known_hosts` 文件中。此文件维护您已连接到的远程主机的密钥记录。在 Ubuntu 或任何基于 Linux 的系统中，`known_hosts` 文件通常位于用户主目录的 `~/.ssh/` 目录中。当您检查 `known_hosts` 文件时，所有条目都已哈希处理且不易阅读，您无法分辨哪些条目属于哪些主机。`jdoe@u22s1:~$` **cat ~/.ssh/known_hosts***[...为简洁起见省略]*`&#124;1&#124;5p4Y/Aj9Ja89VHoASHRrCbTmJJg=&#124;65rSS+lUJBNXiF4yKbLZIro7Ep8= ecdsa-sha2-nistp256 AAAAE2VjZHNhLXNoYTItbmlzdHAyNTYAAAAIbmlzdHAy                              NTYAAABBBDZU1oJVsS8V1l7WGAep+HLdGgHfMSgnVJolF/ATd4v1WBZ16gj8xJsDJwS8f9iqLPLp1uSvpAcFAF0xtA+8kjs=``&#124;1&#124;1zQSIIRrBCPjvHKS/oUBcUn5N/w=&#124;gCwKXeMwBuHzDEVFDLSVjvzgXlc= ssh-rsa AAAAB3NzaC1yc2EAAAADAQABAAAAgQCbwwhbBfBAKvH8R/sYk/cY1BWN/04LOMAhYeubxIC87aDMHmgAkAiBjkQQTIYYqHFrrSzeKu7mI0aDW8HxOyNngQ2RpyhjPPrM2z5/WTJpjy4uM8KRPHmHmmvfK/FVq+dootmsSVySVpz1nwdo8hGpZthrM3ETNyQoxKZ0LG6XTw==` |
|   | 2-10\. 您可以使用 `ssh-keygen` 命令查看特定主机（192.168.127.133）及其关联密钥指纹的条目。操作方法如下：`jdoe@u22s1:~$` **ssh-keygen -F 192.168.127.133**`# Host 192.168.127.133 found: line 4``&#124;1&#124;1zQSIIRrBCPjvHKS/oUBcUn5N/w=&#124;gCwKXeMwBuHzDEVFDLSVjvzgXlc= ssh-rsa AAAAB3NzaC1yc2EAAAADAQABAAAAgQCbwwhbBfBAKvH8R/sYk/cY1BWN/04LOMAhYeubxIC87aDMHmgAkAiBjkQQTIYYqHFrrSzeKu7mI0aDW8HxOyNngQ2RpyhjPPrM2z5/WTJpjy4uM8KRPHmHmmvfK/FVq+dootmsSVySVpz1nwdo8hGpZthrM3ETNyQoxKZ0LG6XTw==`您深入研究了 Linux 和 Cisco IOS 路由器之间的 SSH 密钥交换故障排除。我相信您会认为深入的探索和解决过程非常有价值。现在，让我们利用这个基础学习来解决 CML（Cisco 建模实验室）设备可能出现的类似问题。 |
| ③ | 让我们按照相同的步骤来排除与 CML 网络设备 `R2`、`r3`、`SW1` 和 `sw2` 的 SSH 密钥交换故障。出于演示目的，您将使用 IP 地址为 192.168.127.3 的 `R2`。故障排除后，为了全面解决问题，您将把设置硬编码到同一个 `~/.ssh/known_hosts` 文件中。3-1\. 首先，尝试使用标准命令通过 SSH 连接到 `R2`。您将从 CML 设备获得略有不同的 `diffie-hellman-group` 提议。`jdoe@u22s1:~$` **ssh jdoe@192.168.127.3**`Unable to negotiate with 192.168.127.3 port 22: no matching key exchange method found. Their offer: diffie-hellman-group-exchange-sha1,diffie-hellman-group14-sha1`供您参考，CML 交换机（`SW1` 和 `sw2`）将提供三个 `diffie-hellman-group` 提议：`diffie-hellman-group-exchange-sha1`、`diffie-hellman-group14-sha1` 和 `diffie-hellman-group1-sha1`。但是，如果其中一个匹配，您可以以相同的方式处理这些设备。 |
|   | 3-2\. 现在使用 `-oKexAlgorithms=+` 命令并附加第一个 `diffi-helman-group` 提议。再次出现“未找到匹配的主机密钥类型”错误，并且它提供了 `ssh-rsa`。`jdoe@u22s1:~$` **ssh jdoe@192.168.127.3 -oKexAlgorithms=+diffie-hellman-group-exchange-sha1**`Unable to negotiate with 192.168.127.3 port 22: no matching host key type found. Their offer: ssh-rsa`3-3\. 在上一个命令的末尾添加 `-oHostkeyAlgorithms=ssh-rsa`，祈祷好运。您已收到 RSA 密钥指纹提议，这是个好消息。**再次强调，不要接受密钥，使用中断序列继续下一步。**`jdoe@u22s1:~$` **ssh jdoe@192.168.127.3 -oKexAlgorithms=+diffie-hellman-group-exchange-sha1 -oHostkeyAlgorithms=ssh-rsa**`The authenticity of host '192.168.127.3 (192.168.127.3)' can't be established.``RSA key fingerprint is SHA256:OvBXP/mWproeIUw4GgHUuNBdWjpkG1nvlvE4hB8/pYc.``This key is not known by any other names``Are you sure you want to continue connecting (yes/no/[fingerprint])?` **^C**3-4\. 现在，重新打开用户的 `.ssh/config` 文件并附加此处突出显示的信息。确保将 IP 替换为星号（`*`），以指示所有设备（`R1` 除外）都应遵循这些设置。此方法确保现有的 CML 设备或任何未来的设备都将遵守 `Host *` 下指定的密钥交换设置。`jdoe@u22s1:~$` **sudo nano ~/.ssh/config**`Host 192.168.127.133``KexAlgorithms diffie-hellman-group1-sha1`    `HostkeyAlgorithms ssh-rsa`    `Ciphers aes128-cbc,3des-cbc,aes192-cbc,aes256-cbc` |
|   | **Host *****    KexAlgorithms +diffie-hellman-group-exchange-sha1,diffie-hellman-group14-sha1,diffie-hellman-group1-sha1****    HostkeyAlgorithms +ssh-rsa**![](img/563130_2_En_3_Fig3_HTML.jpg)一个流程图通过匹配的 kex 算法、匹配的主机密钥算法和默认匹配的密码，将 Python 自动化服务器 u 2 2 s 1 与 R 2 C M L、r 3 C M L、S W 1 C M L 和 s w 2 C M L 及其各自的 IP 地址连接起来。图 3-3SSH paramiko 实验 1，Linux 到 CML 路由器/交换机的 SSH 密钥交换在这里您了解到，CML 路由器和交换机需要在您的 Linux 服务器上使用正确的密钥交换算法和主机密钥算法才能使 SSH 正常工作（参见图 3-3）。3-5\. 现在尝试标准 SSH 命令；您应该会再次收到 RSA 密钥提议。**这次通过回答 'yes' 来接受密钥**。`jdoe@u22s1:~$` **ssh jdoe@192.168.127.3**`The authenticity of host '192.168.127.3 (192.168.127.3)' can't be established.``RSA key fingerprint` `is SHA256:OvBXP/mWproeIUw4GgHUuNBdWjpkG1nvlvE4hB8/pYc.``This key is not known by any other names``Are you sure you want to continue connecting (yes/no/[fingerprint])?` **yes**`Warning: Permanently added '192.168.127.3' (RSA) to the list of known hosts.`*[...为简洁起见省略]* |
|   | 在 `r3`、`SW1` 和 `sw2` 上重复相同的过程。`jdoe@u22s1:~$` **ssh jdoe@192.168.127.4***[...为简洁起见省略]*`jdoe@u22s1:~$` **ssh jdoe@192.168.127.101***[...为简洁起见省略]*`jdoe@u22s1:~$` **ssh jdoe@192.168.127.102***[...为简洁起见省略]*3-6\. 此时，您可以执行以下命令来验证用户 `~/.ssh/known_hosts` 文件中的密钥条目。但是，此任务似乎是重复性的。为了简化和自动化此过程，您可以利用您的 Python 技能。**虽然这只是跨四个设备的一个命令，但这是网络自动化的开端——识别机会并抓住时机。****ssh-keygen -F 192.168.127.3****ssh-keygen -F 192.168.127.4****ssh-keygen -F 192.168.127.101****ssh-keygen -F 192.168.127.102**为此章节创建一个新目录并导航到其中。然后，创建一个名为 `check_rsa_key_entries.py` 的新 Python 文件。导入 subprocess 模块，并使用 `for` 循环开始编写代码，以使用 Python 脚本自动化上述四个命令行。`jdoe@u22s1:~$` **mkdir ch3_ssh && cd ch3_ssh**`jdoe@u22s1:~/ch3_ssh$` **nano check_rsa_key_entries.py**`jdoe@u22s1:~/ch3_ssh$` **cat check_rsa_key_entries.py****import subprocess**`# IP 地址列表`**ip_addresses = ['192.168.127.3', '192.168.127.4', '192.168.127.101', '192.168.127.102']** |
|   | `# 循环遍历 IP 地址并对每个地址运行 ssh-keygen 命令`**for ip in ip_addresses:****   command = f"ssh-keygen -F {ip}"**   **process = subprocess. Open(command, shell=True, stdout=subprocess.PIPE, stderr=subprocess.PIPE)****stdout, stderr = process.communicate()**`# 打印输出`**print(stdout.decode())****if stderr:****   print(stderr.decode())**3-7\. 执行您的 Python 代码以检查 `known_hosts` 文件中的密钥条目。确认每个 IP 地址都存在所有条目。`jdoe@u22s1:~/ch3_ssh$` **python check_rsa_key_entries.py**`# Host 192.168.127.3 found: line 5``&#124;1&#124;4LwuTBOuo+U/Vuf72Dd9LUTkbQs=&#124;jv+KdWAIycsFemmfk1Y6CSOktko= ssh-rsa AAAAB3NzaC1yc2EAAAADAQABAAAAgQDDTCIMdKtzN0c/OLIMpBn6Tr8Xv5dcYhDIzEAIqJmKhO8N4COB68EYEgUrXAXM+6bngiIzAt7ppoyaXAwSab+P50hA07CCZCSaLZUJrD9u26Vg7q++vnsbXrcM7UXoTytx3sylem4Tym55B6SlLjThdUlNlOlRzkXrKkrPv+k/tQ==``# Host 192.168.127.4 found: line 6`*[...为简洁起见省略]*`# Host 192.168.127.101 found: line 7`*[...为简洁起见省略]*`# Host 192.168.127.102 found: line 8`*[...为简洁起见省略]* |
| ④ | 4-1\. 既然您已确认您的 Python 服务器可以通过 SSH 连接到所有网络设备，并且已安装 `paramiko` 库，那么让我们创建一个简单的 SSH 身份验证应用程序，以使用 `paramiko` 和 `show clock` 命令测试您的登录。由于这是初始代码开发阶段，您可以编写基本代码，无需遵循 PEP 8 约定。稍后您将重构它并将其转换为 Python 脚本。`jdoe@u22s1:~/ch3_ssh$` **python**`Python 3.10.12 (main, Jun 11 2023, 05:26:28) [GCC 11.4.0] on linux``Type "help", "copyright", "credits" or "license" for more information.``>>>` **import paramiko**  `# 导入 paramiko 库``>>>` **import time**  `# 导入 time 库``>>>` **ssh_client = paramiko.SSHClient()**  `# 创建一个 SSH 客户端对象``>>>` **ssh_client.set_missing_host_key_policy(paramiko.AutoAddPolicy())**  `# 设置策略以自动接受未知的 SSH 主机密钥``>>>` **ssh_client.connect("192.168.127.133", 22, username="jdoe", password="cisco123", look_for_keys=False)**  `# 使用 IP、端口、用户名、密码建立 SSH 连接，并禁用密钥查找``>>>` **conn = ssh_client.invoke_shell()**  `# 启动一个交互式 shell 会话``>>>` **conn.send("show clock\n")**  `# 向远程 shell 发送命令（此处为显示时钟）``11  # 未知代码片段` `（应为 Python 代码）``>>>` **time.sleep(1)**  `# 引入 1 秒延迟``>>>` **output = conn.recv(65535)**  `# 从远程 shell 接收输出``>>>` **print(output.decode())**  `# 打印解码后的输出``R1#show clock``00:35:25.115 UTC Fri Mar 1 2002``R1#``>>>` **ssh_client.close()**`>>>` |
|   | 如您所见，登录成功——`show clock` 命令已运行，您收到了预期的输出作为确认。现在，这可以转换为结构正确的代码。此代码保存为 `checkAuth_1.py`，并共享在 `ch3` 文件夹中供您参考。注意：`remote_connection.recv(65535)`，为什么是 `65535`？数字 `65535` 是 `recv` 将尝试接收的最大字节数。4-2\. 将此代码开发成一个 Python 脚本，以测试您当前网络中所有设备的 SSH 身份验证。`jdoe@u22s1:~/ch3_ssh$` **nano checkAuth_2.py**`jdoe@u22s1:~/ch3_ssh$` **cat checkAuth_2.py****import paramiko****import time****username = 'jdoe'****password = 'cisco123'****devices = ['192.168.127.3', '192.168.127.4', '192.168.127.101', '192.168.127.102', '192.168.127.133']****ssh_client = paramiko.SSHClient()****ssh_client.set_missing_host_key_policy(paramiko.AutoAddPolicy())****for ip in devices:****   ssh_client.connect(ip, 22, username=username, password=password, look_for_keys=False)** `# 这是强制设置`**   print(f"Connected to {ip}")****   conn = ssh_client.invoke_shell()****   conn.send("show clock\n")**   **time.sleep(2)****   output = conn.recv(65535)****   print(output.decode())****   print("-"*79)****ssh_client.close()** |
|   | 编写完此代码后，执行应用程序。如果您在所有网络设备上看到时间，则您的应用程序按设计工作。`jdoe@u22s1:~/ch3_ssh$` **python checkAuth_2.py**`Connected to 192.168.127.133``R1#show clock``00:45:24.175 UTC Fri Mar 1 2002``R1#`*[...为简洁起见省略]**--------------------------------------------------------------------*`Connected to 192.168.127.102`*[...为简洁起见省略]*`sw2#show clock``00:43:12.245 UTC Fri Mar 1 2002``sw2#`*--------------------------------------------------------------------* |
| ⑤ | 现在复制上一个 Python 脚本 `checkAuth_2.py`，并开发代码以在您的路由器和交换机上重新配置时间和时区。`jdoe@u22s1:~/ch3_ssh$` **cp checkAuth_2.py update_time_tz_1.py**`jdoe@u22s1:~/ch3_ssh$` **nano update_time_tz_1.py**`jdoe@u22s1:~/ch3_ssh$` **cat update_time_tz_1.py****import paramiko**  `# 导入 paramiko 库`**import time**  `# 导入 Time 模块`**username = 'jdoe'**  `# 定义用户名`**password = 'cisco123'**  `# 定义密码`**devices = ['192.168.127.3', '192.168.127.4', '192.168.127.101', '192.168.127.102', '192.168.127.133']**  `# 设备 IP 地址列表`**ssh_client = paramiko.SSHClient()**  `# 创建一个 SSHClient 对象`**ssh_client.set_missing_host_key_policy(paramiko.AutoAddPolicy())**  `# 设置策略以自动添加缺失的主机密钥` |
|   | **for ip in devices****:** `# 遍历设备列表`**   ssh_client.connect(hostname=ip, username=username, password=password, look_for_keys=False)** `# 连接到设备`**   print(f"Connected and configuring {ip}")**  `# 指示连接状态`**   conn = ssh_client.invoke_shell()**  `# 调用 shell`**   conn.send("conf t\n")**  `# 发送命令以配置设备`**   conn.send("clock timezone AEST +10\n")****   conn.send("clock summer-time AEST recurring\n")****   conn.send("exit\n")****   conn.send("clock set 15:30:00 04 Nov 2023\n")****   conn.send("write memory\n")**   **conn.send("exit\n")****   time.sleep(2)**  `# 添加延迟`**   output = conn.recv(65535)**  `# 接收命令输出`**   print(output.decode())**  `# 打印输出`**   print(f"Time and Time Zone configured on {ip}")**  `# 指示配置完成`**ssh_client.close()**  `# 关闭 SSH 连接`对代码满意后，运行脚本以将时间和时区更新为您的本地时间。`jdoe@u22s1:~/ch3_ssh$` **python update_time_tz_1.py**`Connected and configuring 192.168.127.3`*[...为简洁起见省略]*`R1#conf t``Enter configuration commands, one per line.  End with CNTL/Z.``R1(config)#clock timezone AEST +10``R1(config)#clock summer-time AEST recurring``R1(config)#exit``R1#clock set 15:30:00 04 Nov 2023``R1#write memory``Building configuration...``Time and Time Zone` `configured on 192.168.127.133` |
| ⑥ | 您在步骤 4-2 中创建并使用了 `checkAuth_2.py`，这是时间检查脚本。它兼作 SSH 身份验证验证工具。运行脚本并确认时间。如果时间已更改为您的时区，则您已成功更新时间设置。`jdoe@u22s1:~/ch3_ssh$` **python checkAuth_2.py***[...为简洁起见省略]**Connected to 192.168.127.102************************************************************************* IOSv is strictly limited to use for evaluation, demonstration and IOS  **** education. IOSv is provided as-is and is not supported by Cisco's      **** Technical Advisory Center. Any use or disclosure, in whole or in part, **** of the IOSv Software or Documentation to any third party for any       **** purposes is expressly prohibited except as otherwise authorized by     **** Cisco in writing.                                                      ***--------------------------------------------------------------------------**sw2#show clock**19:42:09.672 AEST Sat Nov 4 2023**sw2#* |
| ⑦ | 之前的脚本代表了一个简化的解决方案，它使用基本的数据结构有效地处理了任务。但是，所使用的数据可以使用 JSON 数据格式更有效地组织，这通常被称为“Pythonic”的编码方式。我将此脚本命名为 `update_time_tz_1.py` 以进行比较，并将其与 `update_time_tz_2.py` 和 `update_time_tz_3.py` 一起存储在 `ch3` 文件夹中。这些脚本在功能上相同，都在 Cisco 设备上配置时间和时区，但展示了在 Python 脚本中构建变量的不同方法。在 `paramiko` Python 脚本中，程序员通常更喜欢使用包含多个字典的 Python 列表。虽然它看起来类似于 JSON 格式，但它是一个 Python 列表。这些脚本中变量的转换展示了组织数据的好处，特别是从 Python 代码可读性的角度来看。 |
|   | **快速而粗糙：**`username = 'jdoe'``password = 'cisco123'``devices = ['192.168.127.3', '192.168.127.4', '192.168.127.101', '192.168.127.102', '192.168.127.133']`**快速且遵循 PEP 8：**`username = 'jdoe'``password = 'cisco123'``devices = [``'192.168.127.133', # R1``'192.168.127.3', # R2``'192.168.127.4', # r3``'192.168.127.101', # SW1``'192.168.127.102' # sw2``]`**Pythonic 方式****：**`devices = [``{'ip_address': '192.168.127.3', 'username': 'jdoe', 'password': 'cisco123'},``{'ip_address': '192.168.127.4', 'username': 'jdoe', 'password': 'cisco123'},`   `{'ip_address': '192.168.127.101', 'username': 'jdoe', 'password': 'cisco123'},``{'ip_address': '192.168.127.102', 'username': 'jdoe', 'password': 'cisco123'},`   `{'ip_address': '192.168.127.133', 'username': 'jdoe', 'password': 'cisco123'}``]` |
|   | **受 JSON/JavaScript 启发的 Python 列表，但不是 JSON 格式：**`devices = [``{``'ip_address' : '192.168.127.3',``'vendor' : 'cisco',``'username' : 'jdoe',``'password' : 'cisco123'``},``{``'ip_address' : '192.168.127.4',``'vendor' : 'cisco',``'username' : 'jdoe',``'password' : 'cisco123'``},``{``'ip_address' : '192.168.127.101',``'vendor' : 'cisco',``'username' : 'jdoe',``'password' : 'cisco123'``},``{`      `'ip_address' : '192.168.127.102',``'vendor' : 'cisco',``'username' : 'jdoe',``'password' : 'cisco123'``},``{``'ip_address' : '192.168.127.133',``'vendor' : 'cisco',``'username' : 'jdoe',``'password' : 'cisco123'``}``]` |
| ⑧ | 最后一个示例的数据结构是一个包含多个字典的 Python 列表。列表中的每个字典代表一个设备及其关联的详细信息，例如 IP 地址、供应商、用户名和密码。此结构特定于 Python，还不是 JSON 格式；但是，可以使用 Python 中的 `json` 库轻松将其转换为 JSON 格式。让我们使用 `json` 库及其 `dumps` 方法将字典的 Python 列表转换为 JSON 格式：`jdoe@u22s1:~/ch3_ssh$` **nano list_to_json1.py**`jdoe@u22s1:~/ch3_ssh$` **cat list_to_json1.py****import json****devices = [****   {****      'ip_address': '192.168.127.3',****      'vendor': 'cisco',****      'username': 'jdoe',****      'password': 'cisco123'****   },****   {****      'ip_address': '192.168.127.4',****      'vendor': 'cisco',****      'username': 'jdoe',****      'password': 'cisco123'****   },****   {****      'ip_address': '192.168.127.101',****      'vendor': 'cisco',****      'username': 'jdoe',****      'password': 'cisco123'****   },** |
|   | **   {****      'ip_address': '192.168.127.102',****      'vendor': 'cisco',****      'username': 'jdoe',****      'password': 'cisco123'****   },****   {****      'ip_address': '192.168.127.133',****      'vendor': 'cisco',****      'username': 'jdoe',****      'password': 'cisco123'****   }****]****json_devices = json.dumps(devices, indent=4)****print(json_devices)**运行提供的代码以观察差异。`json.dumps()` 方法将 Python 列表转换为 JSON 格式的字符串。使用 `indent=4` 参数提高了打印输出的可读性。您是否注意到了微妙的审美差异？**Python 列表对字典中的键值对使用单引号，而转换后的 JSON 数据使用双引号。** 您稍后将了解更多关于此主题的信息，但记住字典格式的 Python 列表和 JSON 格式数据之间的区别很重要。`jdoe@u22s1:~/ch3_ssh$` **python list_to_json1.py**`[``{``"ip_address": "192.168.127.3",``"vendor": "cisco",``"username": "jdoe",``"password": "cisco123"``},` |
|   | `{``"ip_address": "192.168.127.4",``"vendor": "cisco",``"username": "jdoe",``"password": "cisco123"``},``{``"ip_address": "192.168.127.101",``"vendor": "cisco",``"username": "jdoe",``"password": "cisco123"``},``{``"ip_address": "192.168.127.102",``"vendor": "cisco",``"username": "jdoe",``"password": "cisco123"``},``{``"ip_address": "192.168.127.133",``"vendor": "cisco",``"username": "jdoe",``"password": "cisco123"``}``]` |
| ⑨ | 现在以交互模式打开 Python。在交互模式下，导入库后，您可以使用 `dir(library_name)` 来显示每个库可用的模块。您在前面的示例中使用了 `paramiko` 库中的 SSHClient 和 AutoAddPolicy 模块。您能找到这些模块吗？`>>>` **import paramiko**`>>>` **dir(paramiko)** |
|   | `['AUTH_FAILED', 'AUTH_PARTIALLY_SUCCESSFUL', 'AUTH_SUCCESSFUL', 'Agent', 'AgentKey', 'AuthHandler', 'AuthenticationException', 'AutoAddPolicy', 'BadAuthenticationType', 'BadHostKeyException', 'BaseSFTP', 'BufferedFile', 'Channel', 'ChannelException', 'ChannelFile', 'ChannelStderrFile', 'ChannelStdinFile', 'ConfigParseError', 'CouldNotCanonicalize', 'DSSKey', 'ECDSAKey', 'Ed25519Key', 'GSSAuth', 'GSS_AUTH_AVAILABLE', 'GSS_EXCEPTIONS', 'HostKeys', 'IncompatiblePeer', 'InteractiveQuery', 'Message', 'MissingHostKeyPolicy', 'OPEN_FAILED_ADMINISTRATIVELY_PROHIBITED', 'OPEN_FAILED_CONNECT_FAILED', 'OPEN_FAILED_RESOURCE_SHORTAGE', 'OPEN_FAILED_UNKNOWN_CHANNEL_TYPE', 'OPEN_SUCCEEDED', 'PKey', 'Packetizer', 'PasswordRequiredException', 'ProxyCommand', 'ProxyCommandFailure', 'PublicBlob', 'RSAKey', 'RejectPolicy', 'SFTP', 'SFTPAttributes', 'SFTPClient', 'SFTPError', 'SFTPFile', 'SFTPHandle', 'SFTPServer', 'SFTPServerInterface', 'SFTP_BAD_MESSAGE', 'SFTP_CONNECTION_LOST', 'SFTP_EOF', 'SFTP_FAILURE', 'SFTP_NO_CONNECTION', 'SFTP_NO_SUCH_FILE', 'SFTP_OK', 'SFTP_OP_UNSUPPORTED', 'SFTP_PERMISSION_DENIED', 'SSHClient', 'SSHConfig', 'SSHConfigDict', 'SSHException', 'SecurityOptions', 'ServerInterface', 'SubsystemHandler', 'Transport', 'WarningPolicy', '__all__', '__author__', '__builtins__', '__cached__', '__doc__', '__file__', '__license__', '__loader__', '__name__', '__package__', '__path__', '__spec__', '__version__', '__version_info__', '_version', 'agent', 'auth_handler', 'ber', 'buffered_pipe', 'channel', 'client', 'common', 'compress', 'config', 'dsskey', 'ecdsakey', 'ed25519key', 'file', 'hostkeys', 'io_sleep', 'kex_curve25519', 'kex_ecdh_nist', 'kex_gex', 'kex_group1', 'kex_group14', 'kex_group16', 'kex_gss', 'message', 'packet', 'pipe', 'pkey', 'primes', 'proxy', 'py3compat', 'rsakey', 'server', 'sftp', 'sftp_attr', 'sftp_client', 'sftp_file', 'sftp_handle', 'sftp_server', 'sftp_si', 'ssh_exception', 'ssh_gss', 'sys', 'transport', 'util']` |
| ⑩ | 要查看 `paramiko` 中每个模块的包，您可以先导入每个模块，然后再次使用 `dir(module_name)` 查看此模块的一些详细信息。`>>>` **from paramiko import SSHClient**`>>>` **dir(SSHClient)**`['__class__', '__delattr__', '__dict__', '__dir__', '__doc__', '__enter__', '__eq__', '__exit__', '__format__', '__ge__', '__getattribute__', '__gt__', '__hash__', '__init__', '__init_subclass__', '__le__', '__lt__', '__module__', '__ne__', '__new__', '__reduce__', '__reduce_ex__', '__repr__', '__setattr__', '__sizeof__', '__str__', '__subclasshook__', '__weakref__', '_auth', '_families_and_addresses', '_key_from_filepath', '_log', 'close', 'connect', 'exec_command', 'get_host_keys', 'get_transport', 'invoke_shell', 'load_host_keys', 'load_system_host_keys', 'open_sftp', 'save_host_keys', 'set_log_channel', 'set_missing_host_key_policy']` |



哇，这真是一次高强度的实验课。虽然我没有涵盖 SSH 协议的所有方面（通常在网络书籍中会专门用一章来讲解 SSH 主题），但我在这里采用了实践性的方法。你编写了一个简单的认证应用程序来测试 SSH 连接，并将其扩展为用于修改网络设备时间和时区的应用程序。此外，本节还探讨了包含字典的 Python 列表与 JSON 格式数据之间的细微差别。你还了解了如何将 Python 列表数据转换为 JSON 格式数据，以便更好地理解数据结构。最后，你探索了如何使用 Python 的`dir()`模块检查`paramiko`模块中的模块和包。信守承诺，接下来是一种使用 NMAP 快速发现更多网络信息的方法，NMAP 是一款备受网络和安全工程师推崇的卓越网络工具。为了深入理解，我在我的博客上提供了对 NMAP 的详细解读。

你可以通过提供的 URL 访问 NMAP 以获取更多见解。有用的 NMAP 端口扫描命令：[`https://wordpress.com/post/italchemy.wordpress.com/2807`](https://wordpress.com/post/italchemy.wordpress.com/2807) 和 Cent OS 8 – 添加 SFTP 服务 [2/2]，在 Ubuntu 20 上安装 NMAP 以扫描端口并测试 SFTP：[`https://wordpress.com/post/italchemy.wordpress.com/3714`](https://wordpress.com/post/italchemy.wordpress.com/3714)

扩展你的知识

**借助 NMAP 完成你的 SSH 查询问题**

这里有一种更简单的方法来扫描端口 22，并从你的 Linux 服务器、Cisco 路由器和交换机中检索 SSH 认证方法。NMAP 是一款强大的端口扫描工具，提供了多种选项来探测网络上的任何开放端口。然而，谨慎使用此工具并遵守你所在组织的端口扫描策略至关重要。在熟练的网络工程师手中，NMAP 是极其强大的资产，但在恶意行为者手中，它可能成为恶意工具。

让我们看看 NMAP 能为你提供关于服务器和 Cisco 设备上 SSH 认证细节的哪些信息。

首先，验证 NMAP 是否已安装。如果没有，请继续安装该软件。

`jdoe@u22s1:~$` **nmap -p 22 --script ssh-auth-methods localhost**

`Command 'nmap' not found, but can be installed with:`

`sudo snap install nmap  # version 7.94, or`

`sudo apt  install nmap  # version 7.91+dfsg1+really7.80+dfsg1-2ubuntu0.1`

`See 'snap info nmap' for additional versions.`

`jdoe@u22s1:~$` **sudo apt install nmap -y** `# 安装 nmap，在 Fedora 上，将 apt 替换为 dnf/yum`

*[...为简洁起见省略]*

要使用 NMAP 检查本地 SSH 服务器支持的密钥交换算法，可以使用`--script ssh2-enum-algos`选项以及`-p`标志来指定端口。你可以将 localhost 替换为外部 IP，以在远程系统上探测此信息。

```
u22s1 (localhost, 127.0.0.1, 192.168.127.20), 22.04.3 LTS (Jammy Jellyfish)
jdoe@u22s1:~$ nmap -p 22 --script ssh2-enum-algos localhost
Starting Nmap 7.80 ( https://nmap.org ) at 2023-11-04 10:13 AEDT
Nmap scan report for localhost (127.0.0.1)
Host is up (0.00021s latency).
PORT   STATE SERVICE
22/tcp open  ssh
| ssh2-enum-algos:
|   kex_algorithms: (10)
[...为简洁起见省略]
|       diffie-hellman-group-exchange-sha256
|       diffie-hellman-group16-sha512
|       diffie-hellman-group18-sha512
|       diffie-hellman-group14-sha256
|   server_host_key_algorithms: (4)
|       rsa-sha2-512
|       rsa-sha2-256
|       ecdsa-sha2-nistp256
|       ssh-ed25519
|   encryption_algorithms: (6)
|       chacha20-poly1305@openssh.com
|       aes128-ctr
|       aes192-ctr
|       aes256-ctr
[...为简洁起见省略]
R1 (192.168.127.133), Cisco IOS Software, 3700 Software (C3745-ADVENTERPRISEK9-M), Version 12.4(25d)
jdoe@u22s1:~$ nmap -p 22 --script ssh2-enum-algos 192.168.127.133
Starting Nmap 7.80 ( https://nmap.org ) at 2023-11-04 10:22 AEDT
Nmap scan report for 192.168.127.133
Host is up (0.020s latency).
PORT   STATE SERVICE
22/tcp open  ssh
| ssh2-enum-algos:
|   kex_algorithms: (1)
|       diffie-hellman-group1-sha1
|   server_host_key_algorithms: (1)
|       ssh-rsa
|   encryption_algorithms: (4)
|       aes128-cbc
|       3des-cbc
|       aes192-cbc
|       aes256-cbc
|   mac_algorithms: (4)
|       hmac-sha1
|       hmac-sha1-96
|       hmac-md5
|       hmac-md5-96
|   compression_algorithms: (1)
|_      none
Nmap done: 1 IP address (1 host up) scanned in 0.36 seconds
R2 (192.168.127.3), Cisco IOS Software, IOSv Software (VIOS-ADVENTERPRISEK9-M), Version 15.7(3)M3\. 注意，r3 (192.168.127.4) 使用相同的软件。
jdoe@u22s1:~$ nmap -p 22 --script ssh2-enum-algos 192.168.127.3
Starting Nmap 7.80 ( https://nmap.org ) at 2023-11-04 10:25 AEDT
Nmap scan report for 192.168.127.3
Host is up (0.29s latency).
PORT   STATE SERVICE
22/tcp open  ssh
| ssh2-enum-algos:
|   kex_algorithms: (2)
|       diffie-hellman-group-exchange-sha1
|       diffie-hellman-group14-sha1
|   server_host_key_algorithms: (1)
|       ssh-rsa
|   encryption_algorithms: (3)
|       aes128-ctr
|       aes192-ctr
|       aes256-ctr
|   mac_algorithms: (4)
|       hmac-sha2-256
|       hmac-sha2-512
|       hmac-sha1
|       hmac-sha1-96
|   compression_algorithms: (1)
|_      none
Nmap done: 1 IP address (1 host up) scanned in 1.77 seconds
SW1 (192.168.127.101), Cisco IOS Software, vios_l2 Software (vios_l2-ADVENTERPRISEK9-M), Version 15.2(4.0.55)E. 注意，sw2 (192.168.127.102) 使用相同的软件。
jdoe@u22s1:~$ nmap -p 22 --script ssh2-enum-algos 192.168.127.101
Starting Nmap 7.80 ( https://nmap.org ) at 2023-11-04 10:24 AEDT
Nmap scan report for 192.168.127.101
Host is up (0.029s latency).
PORT   STATE SERVICE
22/tcp open  ssh
| ssh2-enum-algos:
|   kex_algorithms: (3)
|       diffie-hellman-group-exchange-sha1
|       diffie-hellman-group14-sha1
|       diffie-hellman-group1-sha1
|   server_host_key_algorithms: (1)
|       ssh-rsa
|   encryption_algorithms: (7)
|       aes128-ctr
|       aes192-ctr
|       aes256-ctr
|       aes128-cbc
|       3des-cbc
|       aes192-cbc
|       aes256-cbc
|   mac_algorithms: (2)
|       hmac-sha1
|       hmac-sha1-96
|   compression_algorithms: (1)
|_      none
Nmap done: 1 IP address (1 host up) scanned in 0.57 seconds
```

我可以向你保证，你几乎完成了第一个实验主题。你已经涵盖了从 Linux 服务器登录 Cisco 设备的内容，并触及了其中的一些影响。然而，在企业网络环境中，SSH 命令用于在网络设备之间导航。让我们快速探索这个过程，并了解在你的实验室中与此功能相关的一些注意事项。

扩展你的知识

**Cisco 路由器和交换机之间的 SSH 连接**



你可以使用 `ssh -l user_name IP_address` 命令在任何两台 Cisco 设备之间建立 SSH 连接。从 `R2` 控制台执行以下命令，通过 SSH 连接到 `r3`、`SW1` 或 `sw2`。

```
R2#ssh -l jdoe 192.168.127.4 # SSH 到 r3
**************************************************************************
* IOSv 严格限于评估、演示和 IOS 教育用途。IOSv 按“原样”提供，不受 Cisco 技术咨询中心支持。*
* 未经 Cisco 书面授权，明确禁止将 IOSv 软件或文档的全部或部分内容向任何第三方进行任何使用或披露。*
**************************************************************************
Password: ******** # 输入你的密码
***********************************************************************
* IOSv 严格限于评估、演示和 IOS 教育用途。IOSv 按“原样”提供，不受 Cisco 技术咨询中心支持。*
* 未经 Cisco 书面授权，明确禁止将 IOSv 软件或文档的全部或部分内容向任何第三方进行任何使用或披露。*
**************************************************************************
r3#exit # 退出以返回 R1
```

如你所见，`R2`、`r3`、`SW1` 和 `sw2` 都是 CML 设备，它们使用相同的 SSH 密钥交换和主机密钥算法，因此 SSH 算法相关问题极少（见图 3-4）。

![](img/563130_2_En_3_Fig4_HTML.jpg)

一个流程图通过匹配的 kex 算法、匹配的主机密钥算法和匹配的密码，将 R2 CML 和 r3 CML、SW1 CML 以及 sw2 CML 与其各自的 IP 地址连接起来。

图 3-4

SSH paramiko 实验 1，CML 到 CML 的 SSH 密钥交换

```
[与 192.168.127.4 的连接已被远程主机关闭]
R2#ssh -l jdoe 192.168.127.101 # SSH 到 SW1
[...为简洁起见省略]
R2#ssh -l jdoe 192.168.127.102 # SSH 到 sw2
[...为简洁起见省略]
```

你可能会问，那 `R1` 呢？尝试从 `R2` 通过 SSH 连接到 `R1`。你会收到 `No matching cipher found`（未找到匹配的密码）消息，如下所示。

```
R2#ssh -l jdoe 192.168.127.133
[与 192.168.127.133 的连接已中止：错误状态 0]
R2#
*Nov  2 11:45:38.260: %SSH-3-NO_MATCH: 未找到匹配的密码：客户端 aes128-ctr,aes192-ctr,aes256-ctr 服务器 aes128-cbc,3des-cbc,aes192-cbc,aes256-cbc
那么另一个方向呢？尝试从 R1 通过 SSH 连接到 R2。
R1#ssh -l jdoe 192.168.127.3
[与 192.168.127.3 的连接已中止：错误状态 0]
R1#
Nov  4 06:07:49.071: SSH2 CLIENT 0: 未找到匹配的密码：客户端 aes128-cbc,3des-cbc,aes192-cbc,aes256-cbc 服务器 aes128-ctr,aes192-ctr,aes256-c
```

本质上，这展示了一个双向问题，而非单向问题。接下来，在 `R2` 和 `R1` 上分别执行 `ssh -c ?` 命令。你会看到有三个可用的匹配密码。

```
R2#ssh -c ?
3des        三重 DES
仅 SSHv2 密码列表：
aes128-cbc  AES 128 位
aes128-ctr  AES-CTR 128 位
aes192-cbc  AES 192 位
aes192-ctr  AES-CTR 192 位
aes256-cbc  AES 256 位
aes256-ctr  AES-CTR 256 位
R1#ssh -c ?
3des        三重 DES
仅 SSHv2 密码列表：
aes128-cbc  AES 128 位
aes192-cbc  AES 192 位
aes256-cbc  AES 256 位
```

你可以通过使用带有 `-c` 选项的 `ssh` 命令来解决第一个错误。然而，这次两台路由器在匹配的 kex（密钥交换）算法上无法达成一致，因此产生了另一个错误。当尝试在 `R2` 和 `R1` 之间进行 SSH 连接时（见图 3-5），你会注意到基于 CML 的设备（`R2`）和基于传统 IOS 的设备（`R1`）之间缺少匹配的 kex 算法。

```
从 R2 到 R1：
R2#ssh -c aes256-cbc -l jdoe 192.168.127.133
[与 192.168.127.133 的连接已中止：错误状态 0]
R2#
*Nov  2 11:51:38.835: %SSH-3-NO_MATCH: 未找到匹配的 kex 算法：客户端 diffie-hellman-group-exchange-sha1,diffie-hellman-group14-sha1 服务器 diffie-hellman-group1-sha1
从 R1 到 R2：
R1#ssh -c aes256-cbc -l jdoe 192.168.127.3
[与 192.168.127.3 的连接已中止：错误状态 0]
R1#
*Mar  1 03:44:01.111: SSH2 CLIENT 0: 不支持的 kex 算法：客户端 diffie-hellman-group1-sha1, 服务器 diffie-hellman-group14-sha1
```

![](img/563130_2_En_3_Fig5_HTML.jpg)

一个流程图显示，由于没有匹配的 kex 算法，R2 CML 和 R1 IOS 之间与其各自 IP 地址的连接被取消。

图 3-5

SSH paramiko 实验 1，CML 到 IOS 的 SSH 密钥交换

在 R1（IOS）上，没有用于配置 `ssh server kex` 算法的命令。相反，CML 路由器有 `ip ssh server algorithm kex` 选项，但它缺少 `R1` 所使用的 kex。这两个操作系统之间没有匹配的 kex 算法。简而言之，无法通过 SSH 协议相互登录。需要注意的是，Telnet 登录在这两台路由器之间可以无缝运行。

```
R2(config)#ip ssh server algorithm kex?
diffie-hellman-group-exchange-sha1  DH_GRPX_SHA1 diffie-hellman 密钥交换算法
diffie-hellman-group14-sha1         DH_GRP14_SHA1 diffie-hellman 密钥交换算法
```

我只能推测，这可能是设计使然，因为旧版 IOS 的 `diffie-hellman-group1-sha1` SSH 算法存在安全漏洞。在撰写本书时，我未能找到关于 Cisco 为何阻止新旧路由器之间 SSH 通信的全面解释。因此，让我们暂时搁置这个问题以节省时间。

以下是一个针对更棘手的 SSH 密钥问题的快速故障排除技巧。

提示

**处理 SSH 密钥问题：Cisco 路由器和交换机设置技巧**

如果你因多次尝试添加密钥而遇到 known-hosts 问题，可以参考以下论坛中的说明，从你的 Linux 服务器中删除相关记录，然后尝试重新与 Cisco 网络设备建立 SSH 连接。

链接：[`https://superuser.com/questions/30087/remove-key-from-known-hosts`](https://superuser.com/questions/30087/remove-key-from-known-hosts)

此外，如果你在 Cisco 路由器或交换机上遇到 RSA 密钥问题，你可以“归零”RSA 密钥以重新创建 RSA 密钥。要清除之前的密钥，请使用以下命令：

```
R1 (config)# crypto key zeroize rsa
```

发出此命令后，你应该重新配置加密 RSA 密钥。

```
R1(config)# hostname 
R1(config)# ip domain-name 
R1(config)# crypto key generate rsa
R1(config)# ip ssh version 2
```

如果你的 GNS3 设备遇到 Diffie-Hellman 密钥交换问题且尚未找到解决方案，请将运行配置保存到记事本，从拓扑中移除该节点，然后重新配置你的设备。此问题可能与 GNS3、VMware 和 Cisco 镜像文件不兼容有关。如果问题仍然存在，建议在继续之前，向 Cisco/GNS3/VMware 社区的文章和资源寻求指导以找到解决方案。祝你故障排除顺利！



## paramiko 实验 2：在 Cisco 设备上无需用户交互配置 NTP 服务器（NTP 实验）

在本实验中，你将利用两个外部文件中的信息来配置两台路由器 `R2` 和 `r3`。第一个文件每行包含一台路由器的 IP 地址，另一个文件包含用户名和密码。使用外部文件免去了网络管理员坐在设备远程控制台前交互式输入信息的必要。

在接下来的章节中，你将学习使用 Linux cron 作为调度器来自动运行 Python 应用程序，从而有效地将你的应用程序转变为自动化工具。尽管与 Cisco ACI 和 Red Hat Ansible Tower 等工具提供的高级功能相比，结合了 Linux cron 的 Python 脚本可能显得简陋（免费且缺乏精美的图形用户界面），但了解如何自定义环境以及使用 cron 至关重要。网络在规模和复杂性上各不相同，而调度器的核心功能始终保持一致。在开始实验之前，请先查看所使用的设备（见图 3-6）。

![](img/563130_2_En_3_Fig6_HTML.jpg)

VMware 虚拟化网络的模型图，将 FTP 或 SFTP 或 TFTP 或 NTP f38s1 和 Python 自动化服务器 u22s1 连接到 VMnet 8 网络，以及通过 GNS3 VM 下的 g0 和 vlan 1 连接的 R2、r3、SW1 和 sw2。

图 3-6

SSH paramiko 实验 2，所使用的设备

为了向路由器提供 NTP 服务，请启动 IP 服务服务器 `f38s1`。在整个实验过程中，你需要启动 `u22s1`、`f38s1`、`R2` 和 `r3`，同时让 `SW1` 和 `sw2` 在后台运行，以便与 CML 路由器建立连接。本实验包含多个任务，因此建议编写脚本并在实验环境中执行。



| **#** | **任务** |
| --- | --- |
| ① | 在你的 Python 服务器 `u22s1` 上，继续在 `ch3_ssh` 目录下工作，并按照以下步骤在同一目录下创建两个外部文件：`jdoe@u22s1:~/ch3_ssh$` **nano routerlist**`jdoe@u22s1:~/ch3_ssh$` **cat routerlist****192.168.127.3****192.168.127.4**`jdoe@u22s1:~/ch3_ssh$` **nano adminpass**`jdoe@u22s1:~/ch3_ssh$` **cat adminpass****jdoe****cisco123** |
| ② | 我进行了一次谷歌搜索，找到了一个名为 `ssh_client.py` 的脚本示例，并根据我的需求调整了其内容。你可以访问以下网站获取基础的 SSH 脚本模板，并开始你的 SSH 脚本编写。URL: [`https://gist.github.com/ghawkgu/944017`](https://gist.github.com/ghawkgu/944017)你将使用 `ssh_client.py` 脚本作为基础来构建你的 Python 脚本。**#!/usr/bin/env python****import paramiko****hostname = 'localhost'****port = 22****username = 'foo'****password = 'xxxYYYxxx'** |
|   | **if __name__ == "__main__":****paramiko.util.log_to_file('paramiko.log')****s = paramiko.SSHClient()****s.load_system_host_keys()****s.connect(hostname, port, username, password)****stdin, stdout, stderr = s.exec_command('ifconfig')****print stdout.read()****s.close()**你要编写的脚本将在两台路由器 `R2` 和 `r3` 上配置 NTP 服务器，从而确保网络时间同步。**NTP（网络时间协议）** 在企业网络中至关重要，它能够确保系统日志、监控和报告服务器上的时间戳精确到毫秒。虽然这不是一本网络专业书籍，不会深入探讨 stratum 和 NTP 功能，但有几个关键点值得注意。首先，思科和许多其他厂商的设备不依赖基于 Microsoft Windows 的 NTP 服务器上的 Microsoft W32tm 服务。其次，对于某些思科网络和服务器设备，时间必须设置为最低 stratum 级别才能被视为可靠的时间源。通常，这个值等于或小于 stratum 5，其中较低的 stratum 意味着更高的时间可信度。现在是时候修改基础的 `paramiko` 登录配置了。完成后，它应该类似于以下脚本：`jdoe@u22s1:~/ch3_ssh$` **nano ssh_ntp_lab.py**`jdoe@u22s1:~/ch3_ssh$` **cat ssh_ntp_lab.py****#!/usr/bin/env python3****import paramiko** `# 导入 paramiko 库`**import time** `# 导入 time 模块`**from datetime import datetime** `# 导入 datetime 模块`**t_ref = datetime.now().strftime("%Y-%m-%d_%H-%M-%S")** `# 以所需时间格式定义时间参考`**file1 = open("routerlist")** `# 以只读方式打开 routerlist 文件，并赋值给 file1` |
|   | **for line in file1:** `# 遍历路由器 IP 地址的 for 循环`**print(t_ref)** `# 打印时间参考`**print("Now logging into " + (line))** `# 打印语句`**ip_address = line.strip()** `# 移除任何空白字符`**file2 = open("adminpass")** `# 以只读方式打开 adminpass 文件，并赋值给 file2`**for line1 in file2:** `# 读取 file2 中的第一行（管理员 ID）`**username = line1.strip()** `# 移除任何空白字符`**for line2 in file2:** `# 读取 file2 中的第二行（密码）`**password = line2.strip()** `# 移除任何空白字符`**ssh_client = paramiko.SSHClient()** `# 创建 paramiko SSH 客户端对象`**ssh_client.set_missing_host_key_policy(paramiko.AutoAddPolicy())** `# 自动接受主机密钥策略`**ssh_client.connect(hostname=ip_address, username=username, password=password, look_for_keys=False)** `# SSH 连接对象`**print("Successful connection to " + (ip_address) + "\n")** `# 打印语句`**print("Now completing following tasks : " + "\n")** `# 打印语句`**remote_connection = ssh_client.invoke_shell()** `# 调用 shell 会话`**output1 = remote_connection.recv(65535)** `# 捕获并移除登录提示输出`**remote_connection.send("configure terminal\n")** `# 进入配置模式`**print("Configuring NTP Server")** `# 打印语句`**remote_connection.send("ntp server 192.168.127.10\n")** `# 配置 NTP 服务器`**remote_connection.send("end\n")** `# 返回到特权执行模式`**remote_connection.send("copy running-config start-config\n")** `# 发送保存命令` |
|   | **print()** `# 打印 remote_connections 以添加新行`**time.sleep(2)** `# 暂停 2 秒`**output2 = remote_connection.recv(65535)** `# 将会话输出捕获到 output 变量中`**print((output2).decode('ascii'))** `# 使用 ASCII 解码打印输出`**print("Successfully configured your device & Disconnecting from " + (ip_address))** `# 打印语句`**ssh_client.close** `# 关闭 SSH 连接`**time.sleep(2)** `# 暂停 2 秒`**file1.close() # 关闭 file1****file2.close() # 关闭 file2** |
| ③ | 既然你已经安装了 NMAP，并且它可以轻松检查端口开放状态，那么让我们用它来检查你的 `R2` 和 `r3` 是否在 TCP 端口 22（用于 SSH）和 UDP 端口 123（用于 NTP）上监听。首先，检查 `R2` 和 `r3` 上的 TCP 端口 22 是否开放，以便 Python 服务器登录。**SSH TCP 端口 22 在 R2 和 r3 上的检查：**`jdoe@u22s1:~/ch3_ssh$` **nmap -p 22 192.168.127.3 192.168.127.4**`Starting Nmap 7.80 (` [`https://nmap.org`](https://nmap.org) `) at 2023-11-05 00:09 AEDT``Nmap scan report for 192.168.127.3``Host is up (0.050s latency).``PORT   STATE SERVICE``22/tcp open  ssh # 正常``Nmap scan report for 192.168.127.4``Host is up (0.053s latency).``PORT   STATE SERVICE``22/tcp open  ssh # 正常``Nmap done: 2 IP addresses (2 hosts up) scanned in 0.15 seconds` |
|   | 接下来，检查 `f38s1`、`R2` 和 `r3` 上的 UDP 端口 123 是否开放。如果任何 `STATE` 显示为 `closed`，你将需要排查问题。通常，`closed` 状态可能是配置错误或防火墙问题。如果 `STATE` 显示为 `filtered`，则通常是防火墙相关的问题。**检查 NTP 服务器、R2 和 r3 上的 NTP UDP 端口 123 是否开放：**`jdoe@u22s1:~/ch3_ssh$` **sudo nmap -p 123 -sU 192.168.127.3 192.168.127.4 192.168.127.10** `# 对于 UDP 端口，使用 -sU 选项，如图所示``Starting Nmap 7.80 (` [`https://nmap.org`](https://nmap.org) `) at 2023-11-05 01:48 AEDT``Nmap scan report for 192.168.127.3``Host is up (0.037s latency).``PORT    STATE SERVICE``123/udp open  ntp # 正常``MAC Address: 0C:AE:5C:A3:00:00 (Unknown)``Nmap scan report for 192.168.127.4``Host is up (0.039s latency).``PORT    STATE SERVICE``123/udp open  ntp # 正常``MAC Address: 0C:3C:CB:05:00:01 (Unknown)``Nmap scan report for 192.168.127.10``Host is up (0.00031s latency).``PORT    STATE SERVICE``123/udp open  ntp # 正常``MAC Address: 00:0C:29:05:BC:8C (VMware)``Nmap done: 3 IP addresses (3 hosts up) scanned in 0.23 seconds`或者，如果你想在路由器上手动检查开放端口，你可以登录到 `R2` 和 `r3`，然后运行 `show control-plane host open-ports` 命令来检查开放端口。此外，为避免任何 NTP 问题，请运行 `show run &#124; in ntp server` 命令来确认 NTP 服务器配置正确。 |
|   | `R2#`**show run &#124; in ntp server**`ntp server 192.168.127.10``R2#`**show control-plane host open-ports**`Active internet connections (servers and established)``Prot       Local Address     Foreign Address          Service    State``tcp                *:22                 *:0       SSH-Server    LISTEN``tcp                *:23                 *:0           Telnet    LISTEN``udp               *:123                 *:0              NTP    LISTEN``r3#`**show run &#124; in ntp server**`ntp server 192.168.127.10``r3#`**show control-plane host open-ports**`Active internet connections (servers and established)``Prot     Local Address   Foreign Address        Service    State``tcp              *:22               *:0     SSH-Server   LISTEN``tcp              *:23               *:0         Telnet   LISTEN``udp             *:123               *:0            NTP   LISTEN` |
| ④ | 现在，在运行脚本之前，请检查 `f38s1` 上的 NTP 服务是否正常运行。如果你发现 NTP 服务未运行，则必须在运行脚本之前排查问题。在 Fedora 38 上，你之前在第一部分书籍的第 8 章中安装了 `chronyd` 作为 NTP 服务器。以下是排查 `chronyd` 常见问题的命令。在下一步中，你必须通过修改 `chrony.conf` 文件来完成服务器配置，使其成为一个功能正常的服务器。`[jdoe@f38s1 ~]$` **systemctl status chronyd**`[jdoe@f38s1 ~]$` **systemctl restart chronyd**`[jdoe@f38s1 ~]$` **systemctl enable chronyd**`[jdoe@f38s1 ~]$` **sudo firewall-cmd --zone=public --add-port=123/udp --permanent**`[jdoe@f38s1 ~]$` **sudo firewall-cmd –reload**如果你忘记安装 `chrony`，请使用 `dnf install` 命令进行安装。`[jdoe@f38s1 ~]$`  **dnf install chrony** |
|   | 另外，请确保你的 NTP 服务器上的当前时间是正确的。`[jdoe@f38s1 ~]$` **date**`Sun 05 Nov 2023 00:18:59 AEDT`对于 `chronyd`，你必须从下面指定的 URL 获取离你所在地区最近的 NTP 服务器列表，并根据你的时区更新 NTP 服务器池。确保你用井号（`#`）注释掉第一行默认行。请从以下网站选择离你位置最近的公共 NTP 服务器：URL: [`https://www.pool.ntp.org/en/`](https://www.pool.ntp.org/en/)使用 sudo 模式打开 `/etc/` 下的 `chrony.conf` 文件进行修改。这已在第一部分书籍的第 8 章中配置过，但我正在交叉检查以确保为我的位置指定了正确的 NTP 服务器。`[jdoe@f38s1 ~]$` **sudo nano /etc/chrony.conf**`GNU nano 7.2                                                                               /etc/chrony.conf``# Use public servers from the pool.ntp.org project.``# Please consider joining the pool (`[`https://www.pool.ntp.org/join.xhtml`](https://www.pool.ntp.org/join.xhtml)`).``#pool 2.fedora.pool.ntp.org iburst``server 0.au.pool.ntp.org iburst``server 1.au.pool.ntp.org iburst``server 2.au.pool.ntp.org iburst``server 3.au.pool.ntp.org iburst`*[...为简洁起见省略]*在同一配置文件中，转到文件末尾，确认你的网络已被允许从本地网络访问此 NTP 服务器。如果你在第一本书的第 8 章中配置过，它应该已经存在。*[...为简洁起见省略]*`# Allow NTP client access from local network.``#allow 192.168.0.0/16`**allow 192.168.127.0/24** |
|   | 作为最后检查，确保 `chronyd` 服务在 `f38s1` 上正确运行。`[jdoe@f38s1 ~]$` **systemctl status chronyd**● `chronyd.service - NTP client/server``Loaded: loaded (/usr/lib/systemd/system/chronyd.service; enabled; preset: enabled)``Drop-In: /usr/lib/systemd/system/service.d`└─`10-timeout-abort.conf``Active: active (running) since Sun 2023-11-05 00:04:53 AEDT; 2h 3min ago``Docs: man:chronyd(8)``man:chrony.conf(5)``Process: 699 ExecStart=/usr/sbin/chronyd $OPTIONS (code=exited, status=0/SUCCESS)``Main PID: 715 (chronyd)``Tasks: 1 (limit: 4631)``Memory: 5.4M``CPU: 141ms``CGroup: /system.slice/chronyd.service`└─`715 /usr/sbin/chronyd -F`*[...为简洁起见省略]*如果你对所有预检查都满意，请进入下一步并执行 NTP 更新 Python 脚本。 |
| ⑤ | 我的 `chronyd` 时间服务器正在运行，并且预检查已成功完成。你的环境中一切看起来运行良好，因此请返回 `u22s1` 服务器并运行 `ssh_ntp_lab.py` 脚本。`jdoe@u22s1:~/ch3_ssh$` **python ssh_ntp_lab.py**`2023-11-05_00-33-58``Now logging into 192.168.127.3``Successful connection to 192.168.127.3``Now completing following tasks :``Configuring NTP Server` |
|   | `configure terminal``Enter configuration commands, one per line.  End with CNTL/Z.``R2(config)#ntp server 192.168.127.10``R2(config)#end``R2#copy running-config start-config``Destination filename [start-config]?``Successfully configured your device & Disconnecting from 192.168.127.3``2023-11-05_00-33-58`*[...为简洁起见省略]* |
| ⑥ | NTP 脚本成功运行后，NTP 服务器 `f38s1` 与 `R2` 和 `r3` 之间完成 NTP 同步可能需要十分钟左右。请注意，NTP 协议对于完全同步来说是一个非常慢的协议，因此你需要耐心等待时间同步。6-1\. 同时，复制一份 `checkAuth_2.py` 并修改它，使其能够运行 `show` 命令，这样你就可以在 Python 服务器上方便地检查 NTP 关联和同步状态。`jdoe@u22s1:~/ch3_ssh$` **cp checkAuth_2.py display_show.py**`jdoe@u22s1:~/ch3_ssh$` **nano display_show.py**`jdoe@u22s1:~/ch3_ssh$` **cat display_show.py****import paramiko****import time****username = 'jdoe'****password = 'cisco123'****devices = [****#'192.168.127.133',** `# 注释掉此行`**'192.168.127.3',****'192.168.127.4',****#'192.168.127.101',** `# 注释掉此行`**#'192.168.127.102'** `# 注释掉此行`**]** |
|   | **ssh_client = paramiko.SSHClient()****ssh_client.set_missing_host_key_policy(paramiko.AutoAddPolicy())****for ip in devices:****   ssh_client.connect(ip, 22, username=username, password=password, look_for_keys=False)****   print(f"Connected to {ip}")****   conn = ssh_client.invoke_shell()****   conn.send("show ntp associations\n")****   conn.send("show ntp status\n")****   time.sleep(2)****   output = conn.recv(65535)****   print(output.decode())****   print("-"*79)****ssh_client.close()**6-2\. 运行此 Python 脚本，你应该能够确认 `R2` 和 `r3` 已同步到 NTP 服务器 `f38s1`（192.168.127.10）。`jdoe@u22s1:~/ch3_ssh$` **python display_show.py**`Connected to 192.168.127.3``**************************************************************************``* IOSv is strictly limited to use for evaluation, demonstration and IOS  *``* education. IOSv is provided as-is and is not supported by Cisco's      *``* Technical Advisory Center. Any use or disclosure, in whole or in part, *``* of the IOSv Software or Documentation to any third party for any       *``* purposes is expressly prohibited except as otherwise authorized by     *``* Cisco in writing.                                                      *``**************************************************************************` |
|   | `R2#show ntp associations``address         ref clock       st   when   poll reach  delay  offset   disp``*~192.168.127.10  162.159.200.123  4     56     64     1 15.810 2342.01 189.79``* sys.peer, # selected, + candidate, - outlyer, x falseticker, ~ configured``R2#show ntp status``Clock is synchronized, stratum 5, reference is 192.168.127.10``nominal freq is 1000.0003 Hz, actual freq is 999.5003 Hz, precision is 2**14``ntp uptime is 649600 (1/100 of seconds), resolution is 1001``reference time is E8F0DEDC.AAED26A8 (01:16:44.667 AEST Sun Nov 5 2023)``clock offset is 2342.0104 msec, root delay is 43.42 msec``root dispersion is 7956.45 msec, peer dispersion is 189.79 msec``loopfilter state is 'CTRL' (Normal Controlled Loop), drift is 0.000499999 s/s``system poll interval is 64, last update was 428 sec ago.``R2#``--------------------------------------------------------------------``Connected to 192.168.127.4`*[...为简洁起见省略]* |



您已成功在 `R2` 和 `r3` 路由器上配置了 NTP 服务器。现在，已实现与网络中 Linux NTP 服务器的时间同步。此外，通过将用户凭据和路由器 IP 地址移至两个独立的外部文件，您简化了流程，无需再手动输入每个 IP 地址和管理员凭据。这些预加载的文件将在第 4 章的即将到来的 cron 实验中发挥重要作用。虽然密码安全和密码库至关重要，但这些主题超出了本书的讨论范围。现在，让我们快速进入下一个 SSH 实验，重点是将您的设备备份到 TFTP 服务器。

警告

**管理您的主机 PC 硬件资源**

在接下来的实验中，您将使用两台 Linux 虚拟机和五台路由器和交换机来增加活动量。当您启动每台虚拟机时，会注意到 CPU 和内存使用率飙升，因此，为了实验顺利进行，明智地管理主机 PC 的资源至关重要。随附的屏幕截图显示了当所有 GNS3 网络设备同时启动时，任务管理器中的资源激增情况。请对您的计算机资源保持耐心，并在开始下一个实验前，让主机 PC 的性能稳定下来。

在一台笔记本电脑上学习全面的企业技术确实有其局限性。它可能比生产环境慢，但运行此类实验的成本比您每天一杯咖啡还低，而且其电源按钮触手可及（见图 3-7）。

![](img/563130_2_En_3_Fig7_HTML.jpg)

任务管理器窗口的屏幕截图，左侧面板选中了“性能”选项，右侧性能窗格中选中了“CPU”选项卡。“CPU”选项卡中有一个显示利用率百分比的波动面积图，并用箭头突出显示了峰值和谷值。

图 3-7

Windows 主机 PC：任务管理器性能

您必须了解在不同环境中运行的虚拟机的性能。在您的实验环境中，虚拟机可能会受到 Type-2 虚拟机监控程序（如 VMware Workstation 17 Pro）的轻微影响。这些虚拟机监控程序运行在现有操作系统之上，在虚拟机和硬件之间增加了一个小层。与直接与系统硬件集成的 Type-1（裸机）虚拟机监控程序相比，这会导致轻微的性能开销。

## paramiko 实验 3：创建一个交互式 paramiko SSH 脚本，将运行配置保存到 TFTP 服务器

在本实验中，您将使用 Python 的 `input` 函数以及 `getpass` 模块创建一个交互式工具，用于收集网络管理员的 ID 和密码。为保持简单，脚本将使用一个包含所有 IP 地址的列表，备份文件将存储在运行于您的 IP 服务服务器 `f38s1`（192.168.127.130）上的 TFTP 服务器中。**只需稍作调整，您就可以个性化并开发运维工具，为您的团队和组织节省时间和资源**。本实验仅针对五台设备创建设备配置备份。在开发环境中，如果您有两台以上相同设备，可以使用 Python 循环，以便测试基本功能。唯一的限制是规模测试，可能需要在各种网络条件下运行的数百台设备上进行测试。考虑一下，当这些任务需要在客户网络中的数十或数百台网络设备上执行时的工作量。如果您打算使用自动化调度程序定期运行此类脚本，工程师们就不再需要被束缚在电脑前手动执行备份了。虽然存在像 SolarWinds Network Configuration Manager (NCM)、Cisco Secure ACS (Access Control System)、ManageEngine Firewall Analyzer、Tripwise Enterprise 和 Infoblox NetMRI 这样的企业级网络设备配置备份解决方案，但您将通过在自己的实验室中重新创建并执行这些工具，更深入地学习其工作机制。通常，产品的受欢迎程度归功于其营销和用户友好的图形界面。然而，许多工具在底层工作原理相似，主要区别在于表面（见图 3-8）。

![](img/563130_2_En_3_Fig8_HTML.jpg)

VMware 虚拟化网络的模型图，将 FTP 或 SFTP 或 TFTP 或 NTP f38s1 和 Python 自动化服务器 u22s1 连接到 VMnet8 网络，以及通过 GNS3 VM 下的 f0、g0 和 vlan 1 连接的 R1 IOS、R2、r3、SW1 和 sw2。

图 3-8

SSH paramiko 实验 3，使用的设备

供应商解决方案提供了卓越的功能，通常能很好地适应标准化的客户环境。然而，它们通常需要一些定制化，以增强其在真实生产环境中的通用性和实用性。闲话少叙，让我们开始创建一个交互式工具，用于 SSH 登录到您的路由器和交换机并执行备份。

提示

**在 Fedora 中使用 ufw 命令为 TFTP 配置 IP 服务服务器端口 69**

在之前的 Telnet 实验中，您测试了 TFTP，如果您是从该实验继续工作的，那么该端口应该已经打开并准备好处理后续工作负载。在您的 IP 服务服务器上，如果端口 69 未列出（处于开放状态），您可以使用 `ufw` 命令并按照以下语法启用它：

```
在 f38s1 服务器上：
[jdoe@f38s1 ~]$ sudo ufw allow 69/udp
[jdoe@f38s1 ~]$ netstat -tuln | grep 69 # 检查端口 69 是否开放
udp6       0      0 :::69                   :::*  # 默认优先 IPv6，但 IPv4 端口 69 已开放
```

此外，这里有一些快速提醒命令，用于在 `f38s1` 上启动您的 TFTP 服务。

```
[jdoe@f38s1 ~]$ systemctl status tftp-server # 检查 TFTP 服务状态
[jdoe@f38s1 ~]$ systemctl start tftp-server # 启动 TFTP 服务
[jdoe@f38s1 ~]$ systemctl enable tftp-server # 设置 TFTP 服务开机自启
```

如有疑问，您始终可以使用 NMAP 检查端口 69 是否处于开放或服务状态。

```
在 u22s1 服务器上：
jdoe@u22s1:~$ sudo nmap -p 69 -sU 192.168.127.10 # 从 u22s1 探测 IP 服务器
Starting Nmap 7.80 ( https://nmap.org ) at 2023-11-05 10:21 AEDT
Nmap scan report for 192.168.127.10
Host is up (0.00032s latency).
PORT   STATE         SERVICE
69/udp open|filtered tftp
MAC Address: 00:0C:29:05:BC:8C (VMware)
Nmap done: 1 IP address (1 host up) scanned in 0.38 seconds
```

让我们开始这个 SSH 实验吧——前方乐趣多多！



| **#** | **任务** |
| --- | --- |
| ① | 第一步，从你的 Python 服务器 `u22a1` 开始，检查你是否能 ping 通所有网络设备。这次你将再次使用 `fping`，通过一条命令检查连通性。如果你还没有安装 `fping`，请立即使用以下命令进行安装：`jdoe@u22s1:~/ch3_ssh$` **sudo apt-get install fping**成功安装 `fping` 后，运行如下命令，确认你的服务器与所有六个节点的网络连通性：`jdoe@u22s1:~/ch3_ssh$` **fping 192.168.127.3 192.168.127.4 192.168.127.101 192.168.127.102 192.168.127.133 192.168.127.10**`192.168.127.10 is alive``192.168.127.101 is alive``192.168.127.102 is alive``192.168.127.3 is alive``192.168.127.4 is alive``192.168.127.133 is alive` |
| ② | 现在，作为预防措施，检查 `f38s1` 上的 TFTP 服务。`[jdoe@f38s1 tftpboot]$ sudo systemctl status tftp-server.service`● `tftp-server.service - Tftp 服务器``Loaded: loaded (/etc/systemd/system/tftp-server.service; enabled; preset: disabled)``Drop-In: /usr/lib/systemd/system/service.d`└─`10-timeout-abort.conf``Active: active (running) since Sun 2023-11-05 14:42:06 AEDT; 14min ago``TriggeredBy:` ● `tftp-server.socket``Docs: man:in.tftpd``Main PID: 3492 (in.tftpd)``Tasks: 1 (limit: 4632)``Memory: 196.0K``CPU: 24ms` |
|   | `CGroup: /system.slice/tftp-server.service`└─`3492 /usr/sbin/in.tftpd -c -p -s /var/lib/tftpboot # 存储目录``Nov 05 14:42:06 f38s1.pynetauto.com systemd[1]: Started tftp-server.service - Tftp Server.` |
| ③ | 为了让这个实验更有趣，你将尝试测量从开始到完成的端到端任务持续时间。这将帮助你衡量脚本的速度，并在必要时调整休眠定时器。你可能已经注意到，在 `paramiko` 和 Telnet 脚本中，都使用了 `time.sleep(s)` 代码来为虚拟路由器和交换机提供足够的响应时间。同样，使用 `netmiko` 模块时，库中已经内置了许多定时器。然而，它们可能并不总是完全准确，因此有必要使用休眠定时器来满足不同设备在不同操作条件下的需求。为了澄清一下，在 Python 中，模块是一个包含 Python 代码和定义的文件。它可以包含函数、类和变量。另一方面，库是由使用 Python 代码的模块集合组成的。脚本是一个 Python 文件或程序，它使用模块和库来执行根据用户需求定制的特定任务。本质上，一个 Python 脚本严重依赖各种模块和库来在 Python 生态系统中完成其功能。在开发 Python 脚本时，创建小工具和想法能提升 Python 脚本的价值。这里介绍的开发计时器工具脚本用于测量从 1 数到 1000 万所需的时间。通过调整数字，你可以评估你电脑的计数速度。你也可以将你的函数或任务放在脚本中间，以测量其间隔执行时间。在 Python 中，一个函数可能比另一个函数处理数据更快。考虑到 Python 并非以速度著称，测试脚本的速度是值得的。**通常，是 Python 编码者对模块或工具的选择可能会给脚本增加延迟。在网络自动化领域，虽然速度很重要，但精确性往往比速度更重要**。对于需要速度的场景，可以使用最接近机器语言的 C 编程语言。2023 年 5 月，Python 的超集 Mojo 被引入给普通用户，以克服 Python 性能缓慢的问题，它是一个增强版的新 Python。 |
|   | 我鼓励你在你的服务器上尝试以下代码，观察这个简单脚本的表现。虽然它看起来基础，但许多简单的脚本共同构建了你应用程序的基础。`jdoe@u22s1:~/ch3_ssh$` **nano timer_tool.py****import time**  `# 导入 time 模块`**start_timer = time.mktime(time.localtime())**  `# 开始时间``# 在此处运行一个函数或任务`**big_number = range(10000000)****for i in big_number:****print(i, end=" ")**  `# 打印数字``# 如果你想以不同方式打印数字，请取消下面这行的注释`**# print(" ".join(str(i) for i in big_number))****total_time = time.mktime(time.localtime()) - start_timer**  `# 计算总时间`**print("Total time:", total_time, "seconds")**  `# 显示总时间` |
| ④ | 猜猜你的电脑从 1 数到 1000 万需要多长时间。从你的 `u22s1` Python 服务器上，通过输入 `python timer_tool.py` 来运行计时器工具。在我的 Ubuntu 虚拟机上，从 1 数到 1000 万花了整整 26 秒。速度将取决于分配给虚拟机的资源以及作为 Type-2 虚拟机管理程序的主机 PC 的性能。`jdoe@u22s1:~/ch3_ssh$` **python timer_tool.py***[...为简洁起见省略]*`9999974 9999975 9999976 9999977 9999978 9999979 9999980 9999981 9999982 9999983 9999984 9999985 9999986 9999987 9999988 9999989 9999990 9999991 9999992 9999993 9999994 9999995 9999996 9999997 9999998 9999999``Total time :  26.0 seconds` |
| ⑤ | 为了创建一个与网络管理员交互的脚本，你将开发一个用户名和密码收集工具，该工具利用 `getpass` 库中的 `getpass` 模块。这个模块允许你在输入时屏蔽密码，并且通过一些调整，你可以提示用户重新输入密码以进行验证。这有助于解决因潜在密码输入错误引起的问题，你可以通过将 `if` 语句集成到你的密码脚本来管理这些问题。`jdoe@u22s1:~/ch3_ssh$` **nano password_tool.py****from getpass import getpass**  `# 导入 getpass 模块`**def get_credentials():**  `# 定义函数`**username = input("*Enter Network Admin ID : ")**  `# 获取用户名输入`**password = None**  `# 设置密码`**while not password**`:  # 循环直到输入密码`**password = getpass("*Enter Network Admin PWD : ")**  `# 获取密码`**password_verify = getpass("**Confirm Network Admin PWD : ")**  `# 验证密码`**if password != password_verify:  # 检查密码是否匹配****print("! Network Admin Passwords do not match. Please try again.")**  `# 通知不匹配`**password = None**  `# 重置密码`**print(username, password)**  `# 显示输入的凭据`**return username, password**  `# 返回用户名和密码`**get_credentials()**  `# 执行函数` |
| ⑥ | 从你的 `u22s1` 服务器创建并执行密码工具脚本。出于测试目的，你将打印用户名和密码，但请记住在按下回车键后从函数中移除 `print(username, password)` 代码并将其注释掉。根据需要禁用 `print` 语句。`jdoe@u22s1:~/ch3_ssh$` **python password_tool.py**`*Enter Network Admin ID : jdoe``*Enter Network Admin PWD : ********``**Confirm Network Admin PWD : ********``jdoe cisco123` |
| ⑦ | 现在你已经开发了两个小工具，让我们继续编写用于创建实验室网络设备 `running-config` 备份的交互式代码。一旦 `paramiko` 脚本完成，你的脚本应该类似于下面这样。代码中提供了详细的解释，所以在编码前请仔细查看。**如果遇到问题，请参考源代码，但尽量手动输入大部分代码，而不是复制粘贴。**`jdoe@u22s1:~/ch3_ssh$` **nano interactive_backup.py**`jdoe@u22s1:~/ch3_ssh$` **cat interactive_backup.py**`#!/usr/bin/env python3  # Python 脚本的 Shebang`**import time**  `# 导入 time 模块`**import paramiko**  `# 导入 paramiko 用于 SSH 连接`**from datetime import datetime**  `# 导入 datetime 模块`**from getpass import getpass**  `# 导入 getpass 用于安全密码输入`**t_ref = datetime.now().strftime("%Y-%m-%d_%H-%M-%S")**  `# 获取当前时间戳`**device_list = ["192.168.127.3", "192.168.127.4", "192.168.127.101", "192.168.127.102", "192.168.127.133"]**  `# 设备 IP 列表`**start_timer = time.mktime(time.localtime())**  `# 脚本开始时间`**def get_credentials():****global username, password****username = input("*Enter Network Admin ID : ")  # 询问用户名****password = None****while not password:****password = getpass("*Enter Network Admin PWD : ")**  `# 询问密码`**password_verify = getpass("**Confirm Network Admin PWD : ")**  `# 确认密码`**if password != password_verify:** |
|   | **print("! Network Admin Passwords do not match. Please try again.")**  `# 密码不匹配提示`**password = None****return username, password****get_credentials()**  `# 获取用户凭据`**for ip in device_list:****print(t_ref)**  `# 打印时间戳`**print("Now logging into " + (ip))**  `# 登录设备`**ssh_client = paramiko.SSHClient()**  `# 创建 SSH 客户端对象`**ssh_client.set_missing_host_key_policy(paramiko.AutoAddPolicy())** `# 自动接受未知的 SSH 密钥`**ssh_client.connect(hostname=ip, username=username, password=password, look_for_keys=False)**  `# SSH 连接`**print("Successful connection to " + (ip) + "\n")**  `# 成功连接消息`**print("Now making running-config backup of " + (ip) + "\n")**  `# 创建备份消息`**remote_connection = ssh_client.invoke_shell()**  `# 启动交互式 shell`**time.sleep(3)****remote_connection.send("copy running-config tftp\n")**  `# 将运行配置复制到 TFTP 的命令`**remote_connection.send("192.168.127.10\n")**  `# TFTP 服务器 IP`**remote_connection.send((ip) + ".bak@" + (t_ref) + "\n")**  `# 备份文件名`**time.sleep(3)****print()**  `# 空行`**time.sleep(3)** |
|   | **output = remote_connection.recv(65535)**  `# 从 SSH 服务器接收输出`**print((output).decode('ascii'))**  `# 打印接收到的输出`**print(("Successfully backed-up running-config to TFTP & Disconnecting from ") + (ip) + "\n")**  `# 备份成功消息`**print("-" * 80)**  `# 分隔线`**ssh_client.close  # 关闭 SSH 连接****time.sleep(1)****total_time = time.mktime(time.localtime()) - start_timer**  `# 计算脚本总执行时间`**print("Total time : ", total_time, "seconds")**  `# 显示总耗时` |
| ⑧ | 在第一部分的第 8 章中，你在 `f38s1` 服务器上使用了 `/var/lib/tftpboot/` 目录作为文件共享位置。如果你快速运行必要的 `ls` 命令，你会看到之前实验中的旧文件。`[jdoe@f38s1 ~]$` **cd /var/lib/tftpboot**`[jdoe@f38s1 tftpboot]$` **ls -lh**`total 17K``-rw-r--r--. 1 jdoe   jdoe     37 Sep 30 10:06 f38s1_file06.txt``-rw-r--r--. 1 nobody nobody 1.9K Sep 30 14:42 r1-confg``-rw-r--r--. 1 nobody nobody   36 Sep 30 10:28 u22s1_file09.txt` |
| ⑨ | 返回 Python 自动化服务器 (`u22s1`)。现在，启动交互式备份脚本，通过 SSH 连接到每个设备，并在 TFTP 服务器上创建它们的运行配置备份。执行 `python interactive_backup.py` 命令，提供网络管理员凭据，然后放松并观察整个过程。`jdoe@u22s1:~/ch3_ssh$` **python interactive_backup.py**`*Enter Network Admin ID :` **jdoe**`*Enter Network Admin PWD :` ************`**Confirm Network Admin PWD :` ************`2023-11-05_15-01-43``Now logging into 192.168.127.3``Successful connection to 192.168.127.3` |
|   | `Now making running-config backup` `of 192.168.127.3`*[...为简洁起见省略]*`----------------------------------------------------------------------------------------------``Total time :  53.0 seconds``2023-11-05_15-01-43``Now logging into 192.168.127.133``Successful connection to 192.168.127.133``Now making running-config backup of 192.168.127.133``R1#copy running-config tftp``Address or name of remote host []? 192.168.127.10``Destination filename [r1-confg]? 192.168.127.133.bak@2023-11-05_15-01-43``!!``1929 bytes copied in 2.184 secs (883 bytes/sec)``R1#``Successfully backed-up running-config to TFTP & Disconnecting from 192.168.127.133``----------------------------------------------------------------------------------------------``Total time :  63.0 seconds`将五个实验室设备的运行配置备份到 TFTP 服务器花了 63 秒。在接下来的 `netmiko` 实验中，你将深入研究使用 FTP 进行文件管理。然而，你到目前为止学到的原理是可迁移的，并且可以应用于 FTP 或 SFTP 场景。 |
| ⑩ | 重新连接到你的 `f38s1` 服务器。接下来，导航到 `/var/lib/tftpboot` 目录并执行 `ls -lh` 命令。你将找到所有设备的 `running-config` 备份，每个备份都按照代码中的定义标有日期和时间戳。至此，你已经完成了运行 SSH 交互式脚本来捕获所有设备的运行配置。虽然这里只使用了五台设备，但随着设备数量增长到几十台、几百台，在生产环境中处理它们将毫不费力。太棒了！ |
|   | `[jdoe@f38s1 tftpboot]$` **ls -lh 192***`-rw-r--r--. 1 nobody nobody 4.5K Nov  5 15:02 192.168.127.101.bak@2023-11-05_15-01-43``-rw-r--r--. 1 nobody nobody 4.0K Nov  5 15:02 192.168.127.102.bak@2023-11-05_15-01-43``-rw-r--r--. 1 nobody nobody 1.9K Nov  5 15:02 192.168.127.133.bak@2023-11-05_15-01-43``-rw-r--r--. 1 nobody nobody 3.7K Nov  5 15:02 192.168.127.3.bak@2023-11-05_15-01-43``-rw-r--r--. 1 nobody nobody 3.5K Nov  5 15:02 192.168.127.4.bak@2023-11-05_15-01-43` |



你已经完成了本章的一半内容。通过 SSH 连接和 TFTP 文件传输完成运行配置备份，你已经完成了`paramiko`的实验。你可以方便地修改配置，改用 FTP 或 SFTP 文件传输进行额外的测试和开发。在本章的后半部分，你将在各种场景中使用功能丰富的`netmiko`库。

## Python SSH 实验：netmiko

`paramiko`是一个强大的 SSH 库，用于通过 SSH 连接管理网络设备。然而，为了确保脚本平稳运行，对某些方面进行微调至关重要。连接和各类 SSH 命令执行的精确时序需要特别关注提示符和时机。幸运的是，一位 CCIE 荣誉退休工程师 Kirk Byers 投入了大量精力来解决使用`paramiko`时可能遇到的潜在问题。他的解决方案是`netmiko`，一个出色的 Python 库，旨在简化`paramiko`与各种厂商网络设备的 SSH 连接。在 Python 社区中，许多技术娴熟的人慷慨地分享他们的专业知识和见解。

在使用`netmiko`大约五年后，我对 Kirk Byers 感激不尽，他帮助我避开了许多与`paramiko`相关的陷阱。他预先解决了`paramiko` SSH 连接相关的几个问题，让你能够受益于一位工程师在开创 Python 网络自动化方面的才智和辛勤工作。

如需进一步阅读，以下是 Kirk 的官方`netmiko`链接和 GitHub 站点：

Kirk Byers 的 Python 主页：[`https://pynet.twb-tech.com/`](https://pynet.twb-tech.com/)

`netmiko`入门指南：[`https://ktbyers.github.io/netmiko/#tutorialsexamplesgetting-started`](https://ktbyers.github.io/netmiko/#tutorialsexamplesgetting-started)

`netmiko`支持的设备列表：[`https://github.com/ktbyers/netmiko/blob/master/netmiko/ssh_dispatcher.py`](https://github.com/ktbyers/netmiko/blob/master/netmiko/ssh_dispatcher.py)

### 安装 netmiko 库

在编写你的第一个`netmiko` Python 脚本之前，请确保你已经使用`pip install netmiko`安装了`netmiko`库，如下所示：

```
jdoe@u22s1:~/ch3_ssh$ pip install netmiko
Defaulting to user installation because normal site-packages is not writeable
Collecting netmiko
Downloading netmiko-4.2.0-py3-none-any.whl (213 kB)
[...omitted for brevity]
Requirement already satisfied: pycparser in /usr/local/lib/python3.10/dist-packages (from cffi>=1.4.1->pynacl>=1.5->paramiko>=2.9.5->netmiko) (2.21)
Installing collected packages: netmiko
Successfully installed netmiko-4.2.0
```

安装`netmiko`后，启动你的 Python 解释器并导入`netmiko`模块。你可以使用`pip freeze | grep netmiko`命令验证已安装的库。然而，有时即使库已列出，你仍可能在使用时遇到问题，尤其是在运行多个 Python 版本的环境中。如果解释器没有返回错误，则说明`netmiko`已成功安装，你可以准备编写以下代码：

```
jdoe@u22s1:~/ch3_ssh$ pip freeze | grep netmiko
netmiko==4.2.0
jdoe@u22s1:~/ch3_ssh$ python
Python 3.10.12 (main, Jun 11 2023, 05:26:28) [GCC 11.4.0] on linux
Type "help", "copyright", "credits" or "license" for more information.
>>> import netmiko
>>>
```

验证完成后，按 Ctrl+Z，输入'exit()'，或使用'quit()'退出/关闭你的 Python 3 解释器。

## netmiko 实验 1：netmiko 使用字典存储设备信息，而非 JSON 对象

使用`netmiko`时，**你需要以字典格式提供设备信息，其中包含基本的 SSH 登录详情，如设备类型、IP（主机名）、管理员 ID 和密码作为必要元素。** 此外，你还可以包含其他可选信息，如 secret 密码、端口号和日志记录状态。乍一看，这种字典格式类似于 JavaScript 对象表示法（JSON）格式的数据集。然而，务必注意，`netmiko`设备信息是 Python 内置的字典，与浏览器和服务器用于数据传输的 JSON 数据集不同。一个典型的`netmiko`字典通常形式如下：

```
c9300x = {
'device_type': 'cisco_ios',
'host':   '10.20.30.40',
'username': 'jdoe',
'password': 'password123',
'port' : 8022,          # 可选，如果不使用则默认为 22
'secret': 'secret123',     # 可选
}
```

如果你想将前面的字典扁平化，就像之前的`paramiko`示例那样，你可以像这样编写字典。不过，前面的结构化信息看起来更美观。

```
c9300x = {"device_type":"cisco_ios", "ip":"10.20.30.40", "username":"jdoe", "password":"cisco123" }
```

你还可以通过混合使用一些`input`语句和`getpass`函数来增强`netmiko`字典，以请求用户输入，如下所示：

```
from netmiko import ConnectHandler
from getpass import getpass
device1 = {
'device_type': 'cisco_ios',
'ip': input('IP 地址 : '),
'username': input('输入用户名 : '),
'password': getpass('SSH 密码 : '),
}
```

我在之前的`paramiko`实验中简要提到了这一点。在进入`netmiko`实验 1 之前，请确认`netmiko`字典不是 JSON 对象。让我们快速在 Python 解释器中输入以下代码来确认这一事实。

打开你的 Python 解释器，并在解释器窗口中输入以下内容。确保在创建字典`device1`时使用双引号。Python 会自动将它们转换为单引号，你将会发现原因。首先，检查`netmiko`字典的属性。

```
>>> device1 = {"device_type":"cisco_ios", "ip":"192.168.127.3", "username":"jdoe", "password":"cisco123"}
>>> print(device1)
{'device_type': 'cisco_ios', 'ip': '192.168.127.3', 'username': 'jdoe', 'password': 'cisco123'}
>>> print(type(device1))

>>> dir(device1)
['__class__', '__class_getitem__', '__contains__', '__delattr__', '__delitem__', '__dir__', '__doc__', '__eq__', '__format__', '__ge__', '__getattribute__', '__getitem__', '__gt__', '__hash__', '__init__', '__init_subclass__', '__ior__', '__iter__', '__le__', '__len__', '__lt__', '__ne__', '__new__', '__or__', '__reduce__', '__reduce_ex__', '__repr__', '__reversed__', '__ror__', '__setattr__', '__setitem__', '__sizeof__', '__str__', '__subclasshook__', 'clear', 'copy', 'fromkeys', 'get', 'items', 'keys', 'pop', 'popitem', 'setdefault', 'update', 'values']
```

使用`dumps`方法将`device1`字典转换为 JSON 格式。当你打印转换后的 JSON 对象时，它们看起来像 Python 字典，但关键区别在于所有键值对都包含在双引号中。乍一看，你会认为 JSON 对象与`netmiko`字典对象相同，但正如`dir()`方法所揭示的，它是一个字符串对象。JSON 对象属于 Python 内置的`str`类，而`netmiko`字典当然属于内置的`dict`类。

```
>>> import json
>>> device2 = json.dumps(device1)
>>> print(device2)
{"device_type": "cisco_ios", "ip": "192.168.127.3", "username": "jdoe", "password": "cisco123"}
>>> print(type(device2))



>>> dir(device2)
['__add__', '__class__', '__contains__', '__delattr__', '__dir__', '__doc__', '__eq__', '__format__', '__ge__', '__getattribute__', '__getitem__', '__getnewargs__', '__gt__', '__hash__', '__init__', '__init_subclass__', '__iter__', '__le__', '__len__', '__lt__', '__mod__', '__mul__', '__ne__', '__new__', '__reduce__', '__reduce_ex__', '__repr__', '__rmod__', '__rmul__', '__setattr__', '__sizeof__', '__str__', '__subclasshook__', 'capitalize', 'casefold', 'center', 'count', 'encode', 'endswith', 'expandtabs', 'find', 'format', 'format_map', 'index', 'isalnum', 'isalpha', 'isascii', 'isdecimal', 'isdigit', 'isidentifier', 'islower', 'isnumeric', 'isprintable', 'isspace', 'istitle', 'isupper', 'join', 'ljust', 'lower', 'lstrip', 'maketrans', 'partition', 'removeprefix', 'removesuffix', 'replace', 'rfind', 'rindex', 'rjust', 'rpartition', 'rsplit', 'rstrip', 'split', 'splitlines', 'startswith', 'strip', 'swapcase', 'title', 'translate', 'upper', 'zfill']
让我们快速检查一下 device1 是否与 device2 相同。
>>> if device1 == device2:
...     print(True)
... else:
...     print(False)
...
False # 确认 netmiko 字典与 JSON 格式数据不同
```

在 `netmiko` 实验 1 中，你将深入探索如何在 Cisco 路由器上使用 Tcl shell 命令创建目录并生成文件。本练习旨在提供创建虚拟文件的实践，以便后续从路由器的闪存中删除这些文件。为简化操作，练习使用了一台 IOSv 路由器 `R2`，以降低学习难度，尤其适合那些非 Cisco 网络背景的学员。这里的重点是理解概念，而非纠结于 IOSv 镜像的版本新旧。

正如本章开头所讨论的，虽然使用最新工具是有益的，但它们并非掌握基础网络概念或 Python 网络自动化的必要条件。请参考图 3-9 获取进一步指导。

![](img/563130_2_En_3_Fig9_HTML.jpg)

VMware 虚拟化网络的模型图，将 Python 自动化服务器 u22s1 连接到 VMnet8 网络，以及通过 GNS3 VM 下的 g0 和 vlan 1 连接的 R2 和 SW1。

图 3-9

SSH netmiko 实验 1，使用的设备

本实验的目标是提供使用 Python 脚本从 Cisco 设备闪存中删除文件的实践，从而无需直接通过控制台与 Cisco 设备交互。该过程首先格式化 `R2` 的闪存，使用 `mkdir` 命令创建目录，并利用传统的 Tcl shell 命令生成待删除的文件。

你的目标是开发能够删除过时文件、并导航到特定目录以定位目标文件进行删除的 Python 代码。虽然此功能可能看起来与你的日常工作不直接相关，但在开发 IOS 升级应用程序时却极具价值。由于路由器、交换机、防火墙以及大多数其他专用计算设备的存储空间有限，Python 脚本能够删除过时的 IOS 及其他文件的能力至关重要。同样的限制也适用于虚拟化网络设备，这些网络设备虚拟机的存储空间受到约束，以控制成本并让供应商通过许可来保护其利润率。本质上，他们通过不同的 vCPU、内存和存储大小，对客户实施差异化的定价策略。当我还是年轻网络工程师时，每天都会面临这一挑战。如今，作为一名经验丰富的网络工程师，这仍然是一个持续的挑战。随着年龄和经验的增长，我逐渐领悟到存储空间并非凭空而来。这正是供应商利用其在研发和营销方面的投入，从字节的重要性中获利的地方。

现在是将理论付诸实践的时候了。



| **#** | **任务** |
| --- | --- |
| ① | 打开 R2 的控制台窗口，格式化磁盘 0 以清除所有文件。`R2#`**format flash:**`Format operation may take a while. Continue? [confirm] # 按 <Enter>``Format operation will destroy all data in "flash:".  Continue? [confirm] # 按 <Enter>``Format: All system sectors written. OK...``Format: Total sectors in formatted partition: 4193217``Format: Total bytes in formatted partition: 2146927104``Format: Operation completed successfully.` |
|   | `Format of flash0: complete``R2#`**show flash:**`-#- --length-- -----date/time------ path``2142711808 bytes available (8192 bytes used)` |
| ② | 使用 `mkdir flash:``/directory_name` 在 `flash`: 下创建一个目录。`R2#`**mkdir flash:/old_files**`Create directory filename [old_files]? # 按 <Enter>``Created dir flash0:/old_files``R2#`**dir**`Directory of flash0:/``2  drw-           0   Nov 5 2023 20:29:00 +10:00  old_files``2142720000 bytes total (2142707712 bytes free)` |
| ③ | 现在，使用经典的 Tcl shell 创建四个文件，如下所示。两个文件将创建在 `flash`: 下，另外两个文件将创建在 `flash:old_files/` 下。`R2#`**Tclsh**`R2(tcl)#`**puts [open "flash:Delete_me_1.bin" w+]**`file0``R2(tcl)#`**puts [open "flash:Don't_delete_me_1.txt" w+]**`file1``R2(tcl)#`**puts [open "flash:old_files/Delete_me_2.bin" w+]** `# 创建于 old_files 目录下``file2``R2(tcl)#`**puts [open "flash:old_files/Don't_delete_me_2.txt" w+]** `# 创建于 old_files 目录下``file3``R2(tcl)#`**dir**`Directory of flash0:/` |
|   | `2 drw-   0   Nov 5 2023 20:29:00 +10:00  old_files # 一个目录``3 -rw-   0   Nov 5 2023 20:30:18 +10:00  Delete_me_1.bin # 一个文件``4 -rw-   0   Nov 5 2023 20:30:26 +10:00  Don't_delete_me_1.txt #一个文件``2142720000 bytes total (2142707712 bytes free)``R2(tcl)#`**dir flash:/old_files/**`Directory of flash0:/old_files/``5 -rw-   0   Nov 5 2023 20:30:34 +10:00  Delete_me_2.bin #一个文件``6 -rw-   0   Nov 5 2023 20:30:42 +10:00  Don't_delete_me_2.txt #一个文件``2142720000 bytes total (2142707712 bytes free)``R2(tcl)#`**^Z**  `# Ctrl+Z 中断序列``R2#` |
| ④ | 你已成功在 R2 的闪存上创建了一个虚拟目录并生成了虚拟 IOS (.`bin`) 文件。现在，让我们使用 `netmiko` 库编写一个出色的 SSH 脚本，登录到 `R2` 并执行一个 Python 脚本来删除特定的 .`bin` 文件。你可能会想，既然可以从路由器的 CLI 手动删除文件，为什么还要费心在 Python 脚本中创建这个功能呢？答案在于其好处。首先，作为一个对网络自动化编码感兴趣的读者，付出努力是获得回报的必要条件。其次，脚本可以有效地进行通信和协作，不像你的团队成员，他们整天遵循 IT 行业的 80/20 法则（帕累托原则），把更多时间花在楼下闲聊、抽烟或喝咖啡上。你正在阅读这本书，是因为你就是那 20% 的人，或者想成为那 20% 的人。此外，想象一下，你的工作需要处理的不只是一台，而是上百台路由器或交换机，并且需要定期重复这个过程。Python 网络自动化的真正力量在于它的循环——`for` 和 `while` 循环。在后续的实验中，你将把这个脚本改进为可在多台设备上部署的新版本。这个迭代过程通常被称为改进，但在编程中，它被称为“重构”。 |
|   | 查看带有嵌入式注释的脚本并开始编写代码。当你对工作满意后，继续执行步骤 5 来运行你的脚本。我已将此 Python 应用程序文件命名为 `netmiko_delete_me.py`。`jdoe@u22s1:~/ch3_ssh$` **nano netmiko_delete_me.py**`jdoe@u22s1:~/ch3_ssh$` **cat netmiko_delete_me.py****#!/usr/bin/env python3****import re****from netmiko import ConnectHandler****from getpass import getpass****import time****device1 = {****    'device_type': 'cisco_ios',****    'ip': input('IP Address : '),**  `# 用户输入 IP 地址`**    'username': input('Enter username : '),**  `# 用户输入用户名`**    'password': getpass('SSH password : '),**  `# 安全地提示用户输入 SSH 密码`**}****net_connect = ConnectHandler(**device1)**  `# 建立 SSH 连接`**net_connect.send_command("terminal length 0\n")**  `# 设置终端长度以显示所有输出`**time.sleep(1)**  `# 暂停 1 秒`**dir_flash = net_connect.send_command("dir flash:\n")**  `# 列出闪存中文件的命令`**print(dir_flash)**  `# 显示闪存目录内容`**p30 = re.compile(r'D[0-9a-zA-Z]{4}.*.bin')**  `# 用于匹配 .bin 文件的正则表达式`**m30 = p30.search(dir_flash)**  `# 在闪存中搜索 .bin 文件`**time.sleep(1)**  `# 暂停 1 秒` |
|   | `# 如果条件满足则执行文件删除`**if bool(m30) == True:**`# 提示用户进行文件删除`**    print("If you can see 'Delete_me.bin' file, select it and press Enter.")****    del_cmd = "del flash:/"**  `# 文件删除的部分命令`**    old_ios = input("*Old IOS (bin) file to delete : ")**  `# 用户输入要删除的文件`**    while not p30.match(old_ios) or old_ios not in dir_flash:****        old_ios = input("**Old IOS (bin) file to delete : ")**  `# 请求正确的文件名`**    command = del_cmd + old_ios**  `# 完整的删除命令``# 使用 netmiko 的 send_command_timing 执行删除命令`**    output = net_connect.send_command_timing(****        command_string=command,****        strip_prompt=False,****        strip_command=False****    )**`# 处理确认并断开 SSH 会话`**    if "Delete filename" in output:****        output += net_connect.send_command_timing(command_string="\n",****            strip_prompt=False,****            strip_command=False)****    if "confirm" in output:****        output += net_connect.send_command_timing(command_string="y",****            strip_prompt=False,****            strip_command=False)****    net_connect.disconnect**  `# 断开 SSH 连接`**    print(output)**  `# 显示删除操作的输出` |
|   | **# 如果之前的条件不满足，则执行额外的文件删除过程****elif bool(m30) == False:****    print("No IOS file under 'flash:/', select the directory to view.")**  `# 信息提示消息`**    open_dir = input("*Enter Directory name : ")**  `# 用户输入目录名``# 持续请求用户输入，直到收到正确的响应`**    while not open_dir in dir_flash:****        open_dir = input("** Enter Directory name : ")****    open_dir_cmd = (r"dir flash:/" + open_dir)**  `# 用于列出目录的完整命令`**    send_open_dir = net_connect.send_command(open_dir_cmd)**  `# 发送列出目录的命令`**print(send_open_dir)**  `# 显示目录内容`**    p31 = re.compile(r'D[0-9a-zA-Z]{4}.*.bin')**  `# 用于在特定目录中匹配 .bin 文件的正则表达式`**    m31 = p31.search(send_open_dir)**  `# 在指定目录中搜索 .bin 文件`**    if bool(m31) == True:**`# 提示用户在指定目录中进行文件删除`**        print("If you see old IOS (bin) in the directory. Select it and press Enter.")****        del_cmd = "del flash:/" + open_dir + "/"**  `# 在指定目录中删除文件的命令`**        old_ios = input("*Old IOS (bin) file to delete : ")**  `# 用户输入要删除的文件` |
|   | **    while not p30.match(old_ios) or old_ios not in send_open_dir:****        old_ios = input("**Old IOS (bin) file to delete : ")**  `# 请求正确的文件名`**    command = del_cmd + old_ios**  `# 完整的删除命令``# 使用 netmiko 的 send_command_timing 执行删除命令`**    output = net_connect.send_command_timing(****        command_string=command,****        strip_prompt=False,****        strip_command=False****    )**`# 处理确认并断开 SSH 会话`**    if "Delete filename" in output:****        output += net_connect.send_command_timing(command_string="\n",****            strip_prompt=False,****            strip_command=False)****    if "confirm" in output:****        output += net_connect.send_command_timing(command_string="y",****            strip_prompt=False,****            strip_command=False)****    net_connect.disconnect**  `# 断开 SSH 连接`**    print(output)**  `# 显示删除操作的输出`**    else:****        ("No IOS found.")****        exit()**  `# 如果条件不满足则退出脚本`**    net_connect.disconnect**  `# 断开 SSH 连接` |
| ⑤ | 现在，在你的 `u22s1` (192.168.127.20) Python 服务器上，使用 `fping`/`ping` 检查与 R2 (192.168.127.3) 的连接。你仍在处理 SSH 协议，并且 `netmiko` 实验仍然是 SSH 实验的一部分，因此你应该在 `/home/jdoe/ch3_ssh` 目录下工作。`jdoe@u22s1:~/ch3_ssh$` **fping 192.168.127.3**`192.168.127.3 is alive` |
| ⑥ | 现在检查你目录下的文件，并使用 `python netmiko_delete_me.py` 执行 `netmiko_delete_me.py` `脚本`。当脚本返回输出时，选择 .`bin` 文件并按 Enter 键将其从 `R2` 的闪存中删除。`jdoe@u22s1:~/ch3_ssh$` **pwd**`/home/jdoe/ch3_ssh``jdoe@u22s1:~/ch3_ssh$` **ll netmiko***`-rw-rw-r-- 1 jdoe jdoe 2982 Nov  5 22:02 netmiko_delete_me.py``jdoe@u22s1:~/ch3_ssh$` **python netmiko_delete_me.py**`IP Address :` **192.168.127.3**`Enter username :` **jdoe**`SSH password :` ************`Directory of flash0:/``2  drw-  0   Nov 5 2023 20:29:00 +10:00  old_files``3  -rw-  0   Nov 5 2023 20:30:18 +10:00  Delete_me_1.bin # 你的目标文件``4  -rw-  0   Nov 5 2023 20:30:26 +10:00  Don't_delete_me_1.txt``2142720000 bytes total (2142707712 bytes free)``If you can see the Delete_me.bin file, select it and press Enter.``*Old IOS (bin) file to delete :` **Delete_me_1.bin**`del flash:/Delete_me_1.bin``Delete filename [Delete_me_1.bin]?``Delete flash0:/Delete_me_1.bin? [confirm]y``R2#``R2#``jdoe@u22s1:~/ch3_ssh$` |
| ⑦ | 让我们验证 `Delete_me` 文件是否已从 `flash`: 中删除。虽然你可以访问 `R2` 的控制台并执行 `show flash:`，但我们选择重新运行同一个脚本来确认你之前的任务。如果你只看到一个文件和一个目录，说明你已完成初始任务。此外，在这种情况下，由于 `flash`: 中没有 .`bin` 文件，将显示一个不同的提示，要求你选择一个目录来搜索 .`bin` 文件。使用 Ctrl+Z 练习退出脚本。`jdoe@u22s1:~/ch3_ssh$` **python netmiko_delete_me.py**`IP Address :` **192.168.127.3**`Enter username :` **jdoe**`SSH password :` ************`Directory of flash0:/``2  drw-   0   Nov 5 2023 20:29:00 +10:00  old_files # 一个目录``4  -rw-   0   Nov 5 2023 20:30:26 +10:00  Don't_delete_me_1.txt # 一个文件``2142720000 bytes total (2142707712 bytes free)``No IOS file under 'flash:/', select the directory to view.``*Enter Directory name :` **^Z** `# Ctrl+Z 中断序列``[5]+  Stopped                 python3 netmiko_delete_me.py``jdoe@u22s1:~/ch3_ssh$` |
| ⑧ | 现在，第三次运行同一个脚本。当提示选择目录时，从输出中剪切并粘贴，或直接输入目录名。此操作将运行脚本以查找难以捉摸的 .`bin` 文件并显示结果。当脚本找到 .`bin` 文件时，继续删除 `Delete_me_2.bin` 文件。`jdoe@u22s1:~/ch3_ssh$` **python netmiko_delete_me.py**`IP Address :` **192.168.127.3**`Enter username :` **jdoe**`SSH password :` ************`Directory of flash0:/``2  drw-        0   Nov 5 2023 20:29:00 +10:00  old_files``4  -rw-        0   Nov 5 2023 20:30:26 +10:00  Don't_delete_me_1.txt` |
|   | `2142720000 bytes total (2142707712 bytes free)``No IOS file under 'flash:/', select the directory to view.``*Enter Directory name :` **old_files**`Directory of flash0:/old_files/``5  -rw-    0   Nov 5 2023 20:30:34 +10:00  Delete_me_2.bin # 你的目标文件``6  -rw-    0   Nov 5 2023 20:30:42 +10:00  Don't_delete_me_2.txt``2142720000 bytes total (2142707712 bytes free)``If you see old IOS (bin) in the directory. Select it and press Enter.``*Old IOS (bin) file to delete :` **Delete_me_2.bin**`del flash:/old_files/Delete_me_2.bin``Delete filename [/old_files/Delete_me_2.bin]?``Delete flash0:/old_files/Delete_me_2.bin? [confirm]y``R2#``R2#``jdoe@u22s1:~/ch3_ssh$` |
| ⑨ | 接下来，最后一次运行脚本并验证最后一次删除。如果没有找到扩展名为 .`bin` 的文件，脚本将退出，你将返回到 Python 服务器控制台屏幕。`jdoe@u22s1:~/ch3_ssh$` **python netmiko_delete_me.py**`IP Address :` **192.168.127.3**`Enter username :` **jdoe**`SSH password :` ************`Directory of flash0:/``2  drw-     0   Nov 5 2023 20:29:00 +10:00  old_files``4  -rw-     0   Nov 5 2023 20:30:26 +10:00  Don't_delete_me_1.txt` |
|   | `2142720000 bytes total (2142707712 bytes free)``No IOS file under 'flash:/', select the directory to view.``*Enter Directory name :` **old_files**`Directory of flash0:/old_files/``6  -rw-       0   Nov 5 2023 20:30:42 +10:00  Don't_delete_me_2.txt``2142720000 bytes total (2142707712 bytes free)``jdoe@u22s1:~/ch3_ssh$` |
| ⑩ | 现在转到 `R2` 并删除工作目录和文件，因为你已完成此实验。`R2#`**dir**`Directory of flash0:/``2  drw-      0   Nov 5 2023 20:29:00 +10:00  old_files``4  -rw-      0   Nov 5 2023 20:30:26 +10:00  Don't_delete_me_1.txt``2142720000 bytes total (2142707712 bytes free)``R2#`**delete /recursive /force flash:old_files**`R2#`**dir**`Directory of flash0:/``4  -rw-      0   Nov 5 2023 20:30:26 +10:00  Don't_delete_me_1.txt``2142720000 bytes total (2142711808 bytes free)``R2#`**delete flash:Don't_delete_me_1.txt**`Delete filename [Don't_delete_me_1.txt]? # 按 <Enter>``Delete flash0:/Don't_delete_me_1.txt? [confirm] # 按 <Enter>``R2#`**dir**`Directory of flash0:/``No files in directory``2142720000 bytes total (2142711808 bytes free)` |



恭喜！你已经掌握了使用 `netmiko` 库创建 Python 代码的技能，该库能够删除和搜索路由器闪存中的文件。这标志着 Python 网络自动化的开端，简单的任务演变为脚本片段——为更复杂的应用铺平了道路。你学会了如何开发和组装代码片段，最终形成更全面的脚本，或者有些人称之为 Python 应用。在此上下文中，“脚本”和“应用”这两个术语可互换使用，尽管它们存在细微的区别和相似之处。旅程仍在继续，你将着手打造一个端口扫描工具——这是检查开放端口的宝贵工具。该工具不仅能丰富你的技能集，还能在你后续的工作中找到实际应用，为网络分析和安全提供增强的能力。

## netmiko 实验 2：使用 Socket 模块开发一个简单的端口扫描器，然后开发一个 netmiko 禁用 Telnet 脚本

在这个 SSH 实验中，你将深入学习如何使用 socket 模块编写一个简单的端口扫描工具。目标是在你的 `netmiko` 实验 2 脚本（例如 `netmiko_disable_telnet.py`）中开发这个扫描工具，以检查开放的 23 号端口（Telnet），然后使用基于 `netmiko` 库的 Python 脚本禁用这些端口。此前，尽管你知道 Telnet 是一种不安全的远程设备管理协议，但你仍将所有路由器和交换机配置为在 `line vty 0 15` 下使用 `transport input all`，从而同时启用 Telnet 和 SSH 连接进行设备管理。为了禁用 Telnet 访问，任务涉及使用 `transport input ssh` 命令重新配置虚拟电传打字机（`vty`）线路。要开始此实验，请确保所有路由器和交换机均已通电，以便实验执行。

通过此实验，你将熟练掌握扫描网络设备以发现开放端口，并验证 23 号端口（或任何其他选定端口）是否处于活动状态。你将通过在所有设备上禁用 Telnet 23 号端口来保护设备安全，将设备管理限制为仅使用 SSH 连接。请专注于核心概念，并开发必要的工具来完成实验目标。在开始此实验之前，请参考图 3-10 了解所使用的设备。

![](img/563130_2_En_3_Fig10_HTML.jpg)

VMware 虚拟化网络的模型图，将 Python 自动化服务器 u22s1 连接到 VMnet8 网络，以及通过 GNS3 VM 下的 f0、g0 和 vlan1 连接的 R1 IOS、R2、r3、SW1 和 sw2。

图 3-10

SSH netmiko 实验 2，所使用的设备

让我们首先开发一个迷你扫描工具，并验证路由器和交换机上的开放端口。然后，你将把该扫描工具集成到你的脚本 `netmiko_disable_telnet.py` 中。迫不及待想编写更多代码了吗？你现在就可以开始你的编码之旅了。



| **#** | **任务** |
| --- | --- |
| ① | 首先，你需要使用 `socket.socket(family, type)` 创建一个套接字对象，其中 `family` 设置为 `socket.AF_INET`，`type` 设置为 `socket.SOCK_STREAM`。根据 Python 套接字编程，`socket.AF_INET` 指定 IPv4 的 IP 地址族，`socket.SOCK_STREAM` 指定 TCP 的套接字类型。要检查端口状态，请使用 `socket.connect_ex(dest)`，其中 `socket` 是套接字对象，`dest` 是一个包含 IP 地址和目标端口号的元组。如果端口开放，`socket.connect_ex()` 返回 `0`；但如果端口关闭，它会根据被扫描的端口返回不同的数字。在端口扫描结束时，你必须使用 `socket.close()` 关闭套接字。 |
|   | 你将使用的一个简单端口扫描器模板如下所示，它只允许你扫描单个设备的单个端口。如果你将此模板放到你的 Linux 服务器上，创建一个名为 `scan_open_port.py` 的新文件并运行代码，你将能够检查单个目标上的端口状态。`jdoe@u22s1:~/ch3_ssh$` **nano scan_open_port.py****import socket**  `# 导入套接字模块`**sock = socket.socket(socket.AF_INET, socket.SOCK_STREAM)**  `# 创建一个套接字对象`**dest = ("192.168.127.3", 23)**  `# 要扫描的 IP 和端口`**port_open = sock.connect_ex(dest)**  `# 创建套接字连接对象`**if port_open == 0:**  `# 如果端口开放，返回 0`**    print(port_open)**  `# 打印结果 = 0`**    print(f"On {dest[0]}, port {dest[1]} is open.")**`# 信息提示`**else:****    print(port_open)**  `# 打印结果，一个非 0 的整数`**    print(f"On {dest[0]}, port {dest[1]} is closed.")** `# 信息提示`**sock.close()  # 关闭套接字对象**当你在实验室的 `R2` (192.168.127.3) 路由器上运行该脚本时，结果将如下所示：`jdoe@u22s1:~/ch3_ssh$` **python scan_open_port.py**`0 # 返回 0，因此端口开放``On 192.168.127.3, port 23 is open.`如果你将端口 23 (Telnet) 改为 80 (HTTP) 并再次扫描端口，它会返回 111 并显示 `port 80 is closed` 消息。到目前为止看起来还不错。`jdoe@u22s1:~/ch3_ssh$` **python scan_open_port.py**`111``On 192.168.127.3, port 80 is closed.` |
| ② | 之前的脚本对于单个设备上的单个端口运行良好，但缺乏应对你多样化用例的可扩展性。为了增强其在你的环境中的适应性，需要进行修改。以现有脚本为基础，让我们重新构想它，使其能够同时扫描多个设备上的端口。我的脚本版本如下所示，但在编码中，没有绝对正确或错误的方法。你可以根据需要进行修改，加入个人风格。由于此脚本扫描多个端口，因此被命名为 `scan_open_ports.py`（使用复数形式的 `ports`）。`jdoe@u22s1:~/ch3_ssh$` **nano scan_open_ports.py****import socket**  `# 导入套接字模块`**ip_addresses = ["192.168.127.3", "192.168.127.4", "192.168.127.101", "192.168.127.102", "192.168.127.133"]**  `# IP 地址列表`**for ip in ip_addresses:**  `# 遍历 IP 地址`**    for port in range(22, 24):**  `# 遍历端口范围 22-23`**        dest = (ip, port)**  `# 定义 IP 和端口`**        try:**  `# 尝试连接`**            with socket.socket(socket.AF_INET, socket.SOCK_STREAM) as sock:**  `# 创建套接字对象`**                sock.settimeout(3)**  `# 设置超时`**                connection = sock.connect(dest)**  `# 连接到指定端口的目标`**                print(f"On {ip}, port {port} is open!")**  `# 如果端口开放则打印`**        except**`:  # 如果连接失败`**            print(f"On {ip}, port {port} is closed.")**  `# 如果端口关闭则打印`完成脚本后，执行它。如果你的网络设备上 Telnet（端口 22）和 SSH（端口 23）都开放，结果应如下所示。或者，你可以为另一个端口扫描任务指定不同的端口范围。 |
|   | `jdoe@u22s1:~/ch3_ssh$` **python scan_open_ports.py**`On 192.168.127.3, port 22 is open!``On 192.168.127.3, port 23 is open!``On 192.168.127.4, port 22 is open!``On 192.168.127.4, port 23 is open!``On 192.168.127.101, port 22 is open!``On 192.168.127.101, port 23 is open!``On 192.168.127.102, port 22 is open!``On 192.168.127.102, port 23 is open!``On 192.168.127.133, port 22 is open!``On 192.168.127.133, port 23 is open!` |
| ③ | 你分两步创建了一个 Python 端口扫描器，现在可以供你使用了。既然你的工具箱中又添了一件工具，让我们在之前的脚本基础上继续构建。你将创建代码来检查端口状态，并且如果设备上启用了 Telnet，则允许 Python 应用程序通过 SSH 登录，禁用端口 23 上的 Telnet，然后保存更改后的设置。`jdoe@u22s1:~/ch3_ssh$` **nano netmiko_disable_telnet.py****#!/usr/bin/env python3****import re****from netmiko import ConnectHandler****from getpass import getpass****import time****import socket**`# 增强的用户 ID 和密码收集工具`**def get_credentials():****    global username**  `# 全局用户名变量`**    global password**  `# 全局密码变量`**    username = input("Enter your username : ")**  `# 用户输入用户名`**    password = None****    while not password:****        password = getpass()  # 安全输入密码** |
|   | **        password_verify = getpass("Retype your password : ")**  `# 验证密码`**        if password != password_verify:****            print("Passwords do not match. Please try again.")****            password = None****    return username, password****get_credentials()  # 获取用户凭证****device1 = {'device_type': 'cisco_ios', 'ip': '192.168.127.3', 'username': username, 'password': password}****device2 = {'device_type': 'cisco_ios', 'ip': '192.168.127.4', 'username': username, 'password': password}****device3 = {'device_type': 'cisco_ios', 'ip': '192.168.127.101', 'username': username, 'password': password}****device4 = {'device_type': 'cisco_ios', 'ip': '192.168.127.102', 'username': username, 'password': password}****device5 = {'device_type': 'cisco_ios', 'ip': '192.168.127.133', 'username': username, 'password': password}****devices = [device1, device2, device3, device4, device5]****# 循环遍历设备****for device in devices:****    ip = device.get("ip", "")****    for port in range(23, 24):**  `# 检查端口 23`**        dest = (ip, port)**  `# 创建目标 IP 和端口`**        try:****            with socket.socket(socket.AF_INET, socket.SOCK_STREAM) as sock:  # 创建套接字对象****                sock.settimeout(5)**  `# 设置超时`**                connection = sock.connect(dest)**  `# 连接到指定端口的目标`**                print(f"On {ip}, port {port} is open!")**  `# 如果端口开放则提示` |
|   | **                net_connect = ConnectHandler(**device)**  `# 连接到网络设备`**                show_clock = net_connect.send_command("show clock\n")**  `# 显示设备时钟`**                print(show_clock)**  `# 显示时间`**                config_commands = ['line vty 0 15', 'transport input ssh']**  `# SSH 的配置`**                net_connect.send_config_set(config_commands)**  `# 应用配置`**                output = net_connect.send_command("show run &#124; b line vty")**  `# 显示线路配置`**                print()**  `# 空行用于间距`**                print('-' * 79)**  `# 分隔线`**                print(output)**  `# 显示配置`**                print('-' * 79)**  `# 分隔线`**                print()**  `# 空行用于间距`**                net_connect.disconnect()**  `# 关闭连接`**        except:****            print(f"On {ip}, port {port} is closed.")**  `# 如果端口关闭则提示` |
| ④ | 运行 `netmiko_disable_telnet.py` 脚本并更新配置以禁用 Telnet 登录。`jdoe@u22s1:~/ch3_ssh$` **python netmiko_disable_telnet.py**`Enter your username :` **jdoe**`Password:` ************`Retype your password :` ************`On 192.168.127.3, port 23 is open!``23:34:15.592 AEST Sun Nov 5 2023``--------------------------------------------------------------------``line vty 0 4``logging synchronous``login local` |
|   | `transport input ssh # 'all' 已更改为 'ssh'，已禁用 Telnet。``line vty 5 15``logging synchronous``login local``transport input ssh # 'all' 已更改为 'ssh'，已禁用 Telnet。``!``no scheduler allocate``ntp server 192.168.127.10``!``end``--------------------------------------------------------------------``On 192.168.127.4, port 23 is open!``23:34:24.399 AEST Sun Nov 5 2023`*[...为简洁起见省略]* |
| ⑤ | 当你运行 `scan_open_ports.py` 脚本时，所有网络设备的 Telnet 都将被禁用。因此，预期的输出应指示 Telnet 端口为关闭状态。这一变化意味着你的网络安全态势得到了增强。`jdoe@u22s1:~/ch3_ssh$` **python scan_open_ports.py**`On 192.168.127.3, port 22 is open!``On 192.168.127.3, port 23 is closed.``On 192.168.127.4, port 22 is open!``On 192.168.127.4, port 23 is closed.``On 192.168.127.101, port 22 is open!``On 192.168.127.101, port 23 is closed.``On 192.168.127.102, port 22 is open!``On 192.168.127.102, port 23 is closed.``On 192.168.127.133, port 22 is open!``On 192.168.127.133, port 23 is closed.` |
| ⑥ | 成功完成上一个任务后，修改主代码和你的 `except` 行，以便在端口 23 关闭时保存配置。换句话说，在端口 23 关闭后，`running-config` 将被保存到 `running-config` 中；此外，即使端口关闭，配置也会被保存。这可以防止丢失良好的 `running-config`。你总是希望将最后已知的良好配置保存到 `startup-config` 中，以便能够更快地从故障中恢复。`jdoe@u22s1:~/ch3_ssh$` **cp netmiko_disable_telnet.py netmiko_disable_telnet_save.py**`jdoe@u22s1:~/ch3_ssh$` **nano netmiko_disable_telnet_save.py***[...为简洁起见省略]*`print('-' * 79)``print(output)`**                # 将运行配置保存到启动配置（针对端口开放的设备）****                net_connect = ConnectHandler(**device)****                write_mem = net_connect.send_command("write memory\n")****                print(write_mem)**`print('-' * 79)``print()``net_connect.disconnect()``except:``print(f"On {ip}, port {port} is closed.")`**            # 这是在配置更改后保存配置。****            net_connect = ConnectHandler(**device)****            write_mem = net_connect.send_command("write memory\n")****            print(write_mem)****            print('-' *79 )****            net_connect.disconnect()** |
| ⑦ | 再次运行脚本以保存当前正在运行的配置。`jdoe@u22s1:~/ch3_ssh$` **python** **netmiko_disable_telnet_save.py**`Enter your username :` **jdoe**`Password:` ************`Retype your password :` ************`On 192.168.127.3, port 23 is closed.``Building configuration...``[OK]``--------------------------------------------------------------------``On 192.168.127.4, port 23 is closed.``Building configuration...``[OK]``--------------------------------------------------------------------``On 192.168.127.101, port 23 is closed.``Building configuration...``Compressed configuration from 4587 bytes to 2137 bytes[OK]``--------------------------------------------------------------------``On 192.168.127.102, port 23 is closed.``Building configuration...``Compressed configuration from 4078 bytes to 1926 bytes[OK]``--------------------------------------------------------------------``On 192.168.127.133, port 23 is closed.``Building configuration...``[OK]``--------------------------------------------------------------------` |
| ⑧ | **可选地**，如果你想进行另一轮代码验证，请在任何路由器或交换机上重新启用 `line vty 0 15` 下的 `transport input all` 配置。然后，继续重新运行验证测试，直到你对代码质量感到满意为止。 |



警告

**使用端口扫描工具时的注意事项**

使用扫描工具时请务必谨慎，以免违反公司安全策略或客户规定。未经适当的变更控制和官方批准，请勿在工作场所执行端口扫描任务。在生产环境中，应确保 SSH 作为主要的远程控制台管理协议。通过遵循安全最佳实践，您可以使用自动化脚本负责任地移除 Telnet 服务。

您已通过 Python 的 socket 模块创建了一个微型端口扫描工具，这为开发 SSH（`netmiko`）工具奠定了基础，用于在实验室设备上禁用不安全的 Telnet 协议。这一改进带来了更安全的实验室拓扑结构，对路由器和交换机的访问仅限于通过 SSH 连接进行设备管理。该用例可扩展至实验室环境之外的生产环境，使您能够独立构建工具，并自动化此前手动执行的任务。通过扩展工具的功能和潜在用例，仍有创新空间。

## netmiko 实验 3：配置对比

在本 `netmiko` 实验中，您将使用 `difflib` 库编写一个快速的网络设备配置对比工具。该脚本将整合之前实验中的组件，利用端口扫描器通过检查端口 22 的开放状态来验证 SSH 连接的通信预检。目标是并排比较两台相似设备的运行配置。这也可以扩展为同一设备变更前后的配置对比工具。如果您曾担任网络工程师，可能对 Notepad++ 对比模块等对比工具并不陌生。

传统上，需要手动登录每台设备，通过运行 `show` 命令收集配置，将其保存为单独的日志或文本文件，然后使用 Notepad++ 等工具进行对比。然而，该工具简化了可通过 SSH 连接访问的旧设备的流程。对于支持 REST API 和 Webhook 的设备，此对比方法可扩展为通过 API 调用/Webhook 收集运行配置。该脚本可应用于获取的数据集。

此外，为了增强此脚本，可以集成 `pandas` 和 `xlsxwriter` 等强大的数据模块，将行解释为数据帧并提取配置之间的差异，从而实现各种手动任务的自动化。请注意，您也可以使用 NAPALM 库来获得类似的结果。NAPALM 主要抽象网络设备配置，而 `netmiko` 则专门关注 SSH 连接和自动化。尽管 NAPALM 在网络自动化领域占有一席之地，但其在 Python 和 Ansible 之间奇怪的市场定位并不令人信服，且超出了本书的讨论范围。对于有兴趣探索 napalm 库的读者，我建议您自行方便时进行了解。我可能会考虑在本书的后续版本中增加一章关于 napalm 库的内容。

要完成此实验，需要访问 `R2` (192.168.127.3)、`r2` (192.168.127.4)、`SW1` (192.168.127.101) 和 `sw2` (192.168.127.102)。建议使用 WinSCP 访问存储在 `u22s1` Python 服务器上的数据。提前下载并安装 WinSCP 或 FileZilla 以准备文件检索，将加快处理速度。请参考图 3-11。

![](img/563130_2_En_3_Fig11_HTML.jpg)

VMware 虚拟化网络的模型图，展示了 Python 自动化服务器 u22s1 连接到 VMnet 8 网络，以及通过 GNS3 VM 下的 g0 和 vlan 1 连接的 R2、r3、SW1 和 sw2。

图 3-11

SSH netmiko 实验 3，使用的设备

完成此实验后，您的脚本将在其运行目录中生成三个文件：两个包含运行配置的文本文件，以及一个详细说明对比结果的 XML 文件。该工具是传统双文件对比方法的现代替代方案，能够准确突出两个文本文件之间的差异。此功能对于在变更前后自动化配置对比至关重要。未来，与 AI 机器人的集成可能使其能够根据结果判断变更的成功或失败。

是时候进行实际应用了。请按照以下步骤完成此实验：



| **#** | **任务** |
| --- | --- |
| ① | 首先，复制上一个实验中的端口扫描工具，并进行必要的修改，以便该工具能够探测 SSH 端口 22 的开放状态。修改完成后，脚本应如下所示：**for device in devices:** `# 遍历 netmiko 设备列表`**    ip = device.get("ip", "")** `# 从设备字典中获取键 "ip" 的值`**    for port in range (22, 23):** `# 仅针对端口 22`**        dest = (ip, port)** `# 将 IP 和端口号组合成 dest 对象`**        try:****            with socket.socket(socket.AF_INET, socket.SOCK_STREAM) as sock:****                sock.settimeout(3)****                connection = sock.connect(dest)** `# 发送 socket 请求`**                print (f"on {ip}, port {port} is open!")** `# 信息提示，使用 f 字符串传递对象`**        except:****            print (f"On {ip}, port {port} is closed. Check the connectivity to {ip} again.")****            exit()** |
| ② | 以下是 `netmiko_compare_config.py` 脚本的完整源代码。该应用程序使用了多种模块：`getpass` 模块用于获取密码，`time` 模块用于创建暂停，`socket` 模块用于探测开放端口，`difflib` 用于配置文件比较，以及特别重要的 `netmiko` 的 `ConnectHandler` 用于建立到两台设备的 SSH 连接。尝试输入代码以熟悉 Python 编码。编码时，长时间面对屏幕和键盘是不可避免的。如需更深入的解释，请参考代码中提供的注释。`jdoe@u22s1:~/ch3_ssh$` **nano netmiko_compare_config.py****#!/usr/bin/env python3**`#---------------------------------------------------# 导入所需模块`**import time****import socket****import difflib****from getpass import getpass****from netmiko import ConnectHandler**`#---------------------------------------------------# 从之前的实验中借用``# 用于收集凭据和设备 IP 地址的函数`**def get_input(prompt=''):****    try:****        line = input(prompt)****    except NameError:****        line = input(prompt)****    return line****def get_credentials():**`# 提示输入并返回用户名和密码`**    username= get_input("Enter Network Admin ID     : ")****    password = None** |
|   | **    while not password:****        password = getpass("Enter Network Admin PWD    : ")****        password_verify = getpass("Confirm Network Admin PWD   : ")****        if password != password_verify:****            print("Passwords do not match. Please try again.")****            password = None****    return username, password****# 用于获取比较设备的 IP 地址****def get_device_ip():****    #提示输入并返回 first_ip 和 second_ip****    first_ip = get_input("Enter primary device IP      : ")****    while not first_ip:****        first_ip = get_input("* Enter primary device IP     : ")****    second_ip = get_input("Enter secondary device IP    : ")****    while not second_ip:****        second_ip = get_input("* Enter secondary device IP : ")****    return first_ip, second_ip**`#-------------------------------------------------------------------``# 运行函数以收集凭据和 IP 地址`**print("-"*79)****username, password = get_credentials()****first_ip, second_ip = get_device_ip()****print("-"*79)**`#-------------------------------------------------------------------``# netmiko 设备字典`**device1 = {**                     `# device1 的 netmiko 字典`**'device_type': 'cisco_ios',****'ip': first_ip,****'username': username,****'password': password,****}** |
|   | **device2 = {**                     `# device2 的 netmiko 字典`**'device_type': 'cisco_ios',****'ip': second_ip,****'username': username,****'password': password,****}****devices = [device1, device2]**`#-------------------------------------------------------------------``# 重用端口扫描器作为可达性验证工具的预检查工具。``# 如果 IP 不可达，应用程序将因通信问题而退出。`**for device in devices: # 遍历设备列表****    ip = device.get("ip", "") # 获取键 "ip" 的值****    for port in range (22, 23): # 仅端口 22****        dest = (ip, port)** `# 将 IP 和端口号组合成 dest 对象`**        try:****            with socket.socket(socket.AF_INET, socket.SOCK_STREAM) as sock:****                sock.settimeout(3)****                connection = sock.connect(dest)****                print(f"on {ip}, port {port} is open!")****        except:****            print(f"On {ip}, port {port} is closed. Check the connectivity to {ip} again.")****            exit()**`# 提示用户决定是否运行该工具`**response = input(f"Make a comparison of {first_ip} and {second_ip} now? [Yes/No]")****response = response.lower()****if response == 'yes':** |
|   | **    print(f"* Now making a comparison : {first_ip} vs {second_ip}")** `# 信息提示`**    for device in devices:** `# 遍历设备列表`**        ip = device.get("ip", "")** `# 获取键 "ip" 的值`**        try:****            net_connect = ConnectHandler(**device)** `# 创建 netmiko 连接对象`**            net_connect.send_command("terminal length 0\n")****            output = net_connect.send_command("show running-config\n")** `# 运行 show running-config`**            show_run_file = open(f"{ip}_show_run.txt", "w+")** `# 创建一个文件`**            show_run_file.write(output)** `# 将输出写入文件`**            show_run_file.close()** `# 关闭文件`**            time.sleep(1)****            net_connect.disconnect()** `# 断开 SSH 连接`**            except KeyboardInterrupt:** `# 键盘中断`**            print("-"*79)****else:****    print("You have selected No. Exiting the application.")** `# 信息提示`**    exit()**`#-------------------------------------------------------------------``# 比较两个 show running-config 文件并以 html 文件格式显示。``# 准备比较文本文件`**device1_run = f"./{first_ip}_show_run.txt"** `# 创建 device1_run 对象，./ 表示当前工作文件夹`**device2_run = f"./{second_ip}_show_run.txt"** `# 创建 device2_run 对象` |
|   | **device1_run_lines = open(device1_run).readlines()** `# 首先转换为字符串以便比较`**time.sleep(1)****device2_run_lines = open(device2_run).readlines()** `# 首先转换为字符串以便比较`**time.sleep(1)**`# HtmlDiff 函数需要四个参数`**difference = difflib.HtmlDiff(wrapcolumn=60).make_file(device1_run_lines, device2_run_lines, device1_run, device2_run)****difference_report = open(first_ip + "_vs_" + second_ip + "_compared.xhtml", "w")** `# 创建 html 文件以写入差异`**difference_report.write(difference)** `# 将差异写入 difference_report`**difference_report.close()****print("** Device configuration comparison completed. Please Check the html file to check the differences.")****print("-"*79)****time.sleep(1)** |
| ③ | 完成上一个脚本的编写后，使用 `python` 命令在 `ch3_ssh` 目录下运行它。运行此交互式应用程序后，您的 Linux Python 服务器的当前工作目录（`pwd`）中应自动创建三个文件。`jdoe@u22s1:~/ch3_ssh$` **python netmiko_compare_config.py**`--------------------------------------------------------------------``Enter Network Admin ID     :` **jdoe**`Enter Network Admin PWD    :` ************`Confirm Network Admin PWD   :` ************`Enter primary device IP      :` **192.168.127.3** `# R2``Enter secondary device IP    :` **192.168.127.4** `# r3``--------------------------------------------------------------------` |
|   | `on 192.168.127.3, port 22 is open!``on 192.168.127.4, port 22 is open!``Make a comparison of 192.168.127.3 and 192.168.127.4 now? [Yes/No]`**yes**`* Now making a comparison : 192.168.127.3 vs 192.168.127.4``** Device configuration comparison completed. Please Check the html file to check the differences.``--------------------------------------------------------------------` |
| ④ | 如果您遇到错误或问题，请从我的 GitHub 仓库下载源代码，并仔细重新检查您的代码和设置。源代码下载 URL：[`https://github.com/pynetauto/apress_pynetauto_ed2.0/tree/main/source_codes/Part2/ch3_ssh`](https://github.com/pynetauto/apress_pynetauto_ed2.0/tree/main/source_codes/Part2/ch3_ssh)在 Python 网络自动化服务器上运行 `ls` 命令，您应该会在当前工作目录下找到这三个文件。`jdoe@u22s1:~/ch3_ssh$` **ls -lh 192.168***`-rw-rw-r-- 1 jdoe jdoe 3.9K Nov  6 02:31 192.168.127.3_show_run.txt``-rw-rw-r-- 1 jdoe jdoe  59K Nov  6 02:31 192.168.127.3_vs_192.168.127.4_compared.xhtml``-rw-rw-r-- 1 jdoe jdoe 3.7K Nov  6 02:31 192.168.127.4_show_run.txt` |
| ⑤ | 现在，使用 WinSCP 或 FileZilla，用您的凭据登录到 Ubuntu Python 自动化服务器，并将文件移动到您的 Windows 主机。如果您尚未安装该软件，请在登录前在此处安装。我使用的是 SCP 协议，端口 22。URL: [`https://winscp.net/eng/download.php`](https://winscp.net/eng/download.php)图 3-12 显示了一个 WinSCP 示例，通过 SCP 连接（端口 22）到服务器。在 `/home/jdoe/ch3_ssh/` 下找到这三个文件，然后将它们拖放到您的 Windows 主机 PC 文件夹中。![](img/563130_2_En_3_Fig12_HTML.jpg)Win S C P 窗口的屏幕截图，选中了 j doe at 192.168.127.20 选项卡。它有 2 个窗格，分别列出了各自目录路径下的文件列表。左窗格中高亮显示了 2 个 t x t 文件和 1 个 h t m l 文件。右窗格中有几个文件，其中顶部相同的 3 个文件被高亮显示。图 3-12Win-SCP，将比较后的运行配置备份复制到 Windows 主机 |
|   | 现在，转到下载文件夹并打开 `.html` 文件以查看脚本的结果。您可以使用此交互式工具比较任何类似的设备。可以稍微修改此工具以比较防火墙规则和配置之间的差异，一个实际的例子是使用此类工具比较 Palo Alto 防火墙。利用其简单的 XML API 调用功能，您可以比较主用和备用配置。同样的脚本也可用于比较设备上执行更改前后的配置。如何使用该工具完全取决于您的想象力。参见图 3-13。![](img/563130_2_En_3_Fig13_HTML.jpg)Google Chrome 窗口的屏幕截图，打开了一个 H T M L 文件。该 h t m l 文件以两列形式高亮显示了 2 个 t x t 文件中的差异。它们分别有 73 行和 72 行代码。图 3-13Web 浏览器，打开 HTML 文件进行审查，R2 对比 r3 |
| ⑥ | 现在重新运行相同的脚本，这次比较两台交换机 `SW1` 和 `sw2`。`jdoe@u22s1:~/ch3_ssh$` **python netmiko_compare_config.py**`--------------------------------------------------------------------``Enter Network Admin ID     :` **jdoe**`Enter Network Admin PWD    :` ************`Confirm Network Admin PWD   :` ************`Enter primary device IP      :` **192.168.127.101** `# SW1``Enter secondary device IP    :` **192.168.127.102** `# sw2``--------------------------------------------------------------------``on 192.168.127.101, port 22 is open!``on 192.168.127.102, port 22 is open!``Make a comparison of 192.168.127.101 and 192.168.127.102 now? [Yes/No]`**yes**`* Now making a comparison : 192.168.127.101 vs 192.168.127.102``** Device configuration comparison completed. Please Check the html file to check the differences.``--------------------------------------------------------------------``jdoe@u22s1:~/ch3_ssh$` **ls -lh 192.168.***`-rw-rw-r-- 1 jdoe jdoe 4.6K Nov  6 02:41 192.168.127.101_show_run.txt``-rw-rw-r-- 1 jdoe jdoe  67K Nov  6 02:41 192.168.127.101_vs_192.168.127.102_compared.xhtml``-rw-rw-r-- 1 jdoe jdoe 4.1K Nov  6 02:41 192.168.127.102_show_run.txt``-rw-rw-r-- 1 jdoe jdoe 3.9K Nov  6 02:31 192.168.127.3_show_run.txt``-rw-rw-r-- 1 jdoe jdoe  59K Nov  6 02:31 192.168.127.3_vs_192.168.127.4_compared.xhtml``-rw-rw-r-- 1 jdoe jdoe 3.7K Nov  6 02:31 192.168.127.4_show_run.txt`通过 WinSCP 访问该文件，并打开 192.168.127.101_vs_192.168.127.102_compared.xhtml 文件，如图 3-14 所示。![](img/563130_2_En_3_Fig14_HTML.jpg)Google Chrome 窗口的屏幕截图，打开了一个 H T M L 文件。该 h t m l 文件以两列形式高亮显示了 2 个 t x t 文件中的差异。它们分别有 74 行和 72 行代码。图 3-14Web 浏览器，打开 HTML 文件进行审查，SW1 对比 sw2 |



如今，许多新型网络设备都支持 REST/XML API 和 Webhook。然而，无数公司已在仅支持 Telnet、SSH 和 SNMP 的企业网络设备上投入巨资，且这些设备的技术支持预计还将持续数年。网络工程师通常从面对一个通过 SSH 或 Telnet 连接的黑色命令行控制台开始他们的旅程。**你对网络可编程性的知识拓展，始于研究网络工程师的多样化行为，并理解他们在凝视黑暗的 CLI 屏幕时所做出的决策过程。** 网络自动化超越了创建旨在更努力工作的机器人、程序或软件。它涉及理解作为网络工程师的行为，并识别自动化能够显著帮助技术人员的领域。鉴于几乎所有企业网络设备都支持 SSH，利用 Python 及其模块的强大功能来自动化日常任务，是一项必不可少的工具，尤其是在这个过渡阶段。然而，在这个新的软件定义网络（SDN）和“万物皆云”的时代，关键在于理解那些能够增强你所管理网络的弹性和稳定性的基本要素。在此背景下，探索软件编程（如 Python）如何能将你提升到新的水平变得至关重要。

## 总结

本章深入探讨了网络自动化领域，让读者沉浸于 Python 中关键的 SSH 库——`paramiko` 和 `netmiko`——以及它们在管理网络基础设施中的关键作用。这次探索生动地说明了 SSH 在远程管理工具演变过程中持久的重要性，为网络工程师提供了对其实际应用的深刻见解。通过一系列详细的实验，本章在 Linux 服务器和 Cisco 设备上导航了 SSH 功能，同时考察了 `paramiko` 的多种能力。从配置设备设置（如时钟和 NTP 服务器）到执行复杂任务（如将配置存储到 TFTP 服务器），这些实验实现了交互式 `paramiko` 脚本的创建。值得注意的是，设备间的 SSH 密钥交换被广泛探讨，强调了安全的数据传输协议。`netmiko`，一个用于供应商网络设备的关键 Python 库，从安装到贯穿实验的多方面功能都得到了全面展示。为了展示其多功能性，这些实验使用了字典来存储设备信息、创建用于禁用 Telnet 的脚本，以及进行配置比较。本章的动手实践方法强调了这些 SSH 库的即时实用性，将网络和编程原理融合到实际应用中。随着本章的结束，它整合了所学知识，强调了 SSH 库在构建 IOS XE 升级应用程序中的关键作用。本章为你提供了实用的见解和技能，使你能够熟练地驾驭这些库，从而加深你对网络环境和核心编程概念的理解。接下来，你将探索调度 Python 应用程序，并深入 Python SNMPv3，这些将通过 cron 和 SNMP 探索实验引入。这将进一步凸显 Python 在工作场景中网络自动化的作用。

