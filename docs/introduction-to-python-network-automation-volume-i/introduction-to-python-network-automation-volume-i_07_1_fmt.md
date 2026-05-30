# 8. Linux 基础 II – TCP/IP 服务

本章将基于前几章获得的基础知识，带你更深入地了解 Linux 操作系统管理的实践方面。无论你是希望扩展专业知识的 Linux 新手，还是旨在加深理解的经验丰富的用户，本章都将提供宝贵的见解。你的旅程从揭示 Linux 系统的关键细节开始，包括其内核和发行版版本的重要信息，这构成了你 Linux 体验的基石。接下来，你将探索诸如 `netstat`、`nc` 和 `telnet` 等多功能命令。这些是强大的工具，可帮助你验证和排查 TCP/IP 及 UDP 端口问题、诊断网络问题并有效管理你的 Linux 网络基础设施。除此之外，你还将深入研究基本文件传输和时间服务的安装与配置，包括 TFTP、FTP、SFTP 和 NTP 服务，所有这些都在一台 Linux 服务器上完成。掌握这些服务的设置是你在成为熟练 Linux 管理员道路上的关键一步。

![](img/492721_2_En_8_Figa_HTML.jpg)

一页显示从 1 到 5 的五个选项卡。一个向下的箭头指向选项卡 3。

> **警告**
>
> **本书是垫脚石——通过额外阅读来进一步学习 Linux！**

在 Linux 文献领域，有大量书籍可供选择，有些专门针对特定的 Linux 发行版，有些则专注于特定服务，通常长达数百页。相比之下，本书的目标是精简你的学习体验，为 Python 网络自动化打下坚实基础。由于只有四章专门讨论 Linux 主题，我精心挑选了最核心的主题，为你使用 Linux 服务器进行网络自动化的旅程做好准备。如果你是 Linux 新手，并且希望更深入地理解 Linux 操作系统，我建议你探索适合你特定需求的专门 Linux 书籍。在 Amazon.com 上简单搜索一下，就会发现大量写得不错的 Linux 书籍可供选择。

## Linux 信息：内核与发行版版本

许多 Linux 新用户通常从一个基本问题开始他们的旅程：**如何确定我的 Linux 发行版和当前运行内核的确切版本？** Linux 内核是 Linux 操作系统的基石，充当计算机硬件与其运行进程之间的关键中介。那么，如何检查系统上运行的 Linux 内核和发行版的版本呢？本章的练习主要围绕两个流行的发行版：Fedora（基于 Red Hat）和 Ubuntu（基于 Debian 的操作系统）。请记住，由于发行版不同，命令语法可能存在一些差异，导致某些命令在一个发行版上有效，但在另一个发行版上无效。如果出现此类差异，我会给出提醒。尽管如此，重要的是要注意，在大多数情况下，Linux 命令在各种发行版中保持一致。适应这些细微差别是使用操作系统时学习过程的一部分。起初，Fedora 和 Ubuntu 之间的区别可能看起来很大，但实际上，这些发行版有许多相似之处。此外，值得一提的是，本章深入探讨了更广泛的 Linux 网络工具及其各自的使用场景。这种扩展覆盖尤其相关，因为相当一部分读者对网络以及在其 Linux 系统上排查网络相关问题有着浓厚的兴趣。

在本章中，你将使用 Fedora 38（`f38s1`，IP：`192.168.127.10`）服务器执行大部分任务。此外，在启用各种 IP 服务时，你可能还会使用 Ubuntu 服务器（`u22s1`，IP：`192.168.127.20`）和你的 Windows 主机进行特定的测试。

| # | Fedora 38 | Ubuntu 22 |
| --- | --- | --- |
| ① | 如何检查 Linux 内核版本？使用带有不同选项的 `uname` 命令。`uname` 命令提供有关系统的信息；在 Fedora 和 Ubuntu 上，`uname` 命令的用法完全相同。 | |
|   | `[jdoe@f38s1 ~]$` **uname --a**<br>`Linux f38s1.pynetauto.com 6.2.9-300.fc38.x86_64 #1 SMP PREEMPT_DYNAMIC Thu Mar 30 22:32:5`<br>`[jdoe@f38s1 ~]$` **uname -s** `# 操作系统名称`<br>`Linux`<br>`[jdoe@f38s1 ~]$` **uname -n** `# 网络或主机名`<br>`f38s1.pynetauto.com`<br>`[jdoe@f38s1 ~]$` **uname -r** `# 内核版本`<br>`6.2.9-300.fc38.x86_64`<br>`[jdoe@f38s1 ~]$` **uname -v** `# 内核详细信息`<br>`#1 SMP PREEMPT_DYNAMIC Thu Mar 30 22:32:58 UTC 2023`<br>`[jdoe@f38s1 ~]$` **uname -m** `# 处理器类型`<br>`x86_64`<br>`[jdoe@f38s1 ~]$` **uname -p**<br>`unknown`<br>`[jdoe@f38s1 ~]$` **uname -i**<br>`unknown`<br>`[jdoe@f38s1 ~]$` **uname -o** `# 操作系统名称`<br>`GNU/Linux` | `jdoe@u22s1:~$` **uname --all**<br>`Linux u22s1.pynetauto.com 5.15.0-83-generic #92-Ubuntu SMP Mon Aug 14 09:30:42 UTC 2023 x8`<br>`jdoe@u22s1:~$` **uname -s**<br>`Linux`<br>`jdoe@u22s1:~$` **uname -n**<br>`u22s1.pynetauto.com`<br>`jdoe@u22s1:~$` **uname -r**<br>`5.15.0-83-generic`<br>`jdoe@u22s1:~$` **uname -v**<br>`#92-Ubuntu SMP Mon Aug 14 09:30:42 UTC 2023`<br>`jdoe@u22s1:~$` **uname -m**<br>`x86_64`<br>`jdoe@u22s1:~$` **uname -p** `# 处理器类型/架构`<br>`x86_64`<br>`jdoe@u22s1:~$` **uname -I** `# 硬件平台/架构`<br>`x86_64`<br>`jdoe@u22s1:~$` **uname -o**<br>`GNU/Linux` |
| ② | `uname` 命令的选项可以任意组合使用。要查看所有可用的命令选项并获取帮助，请使用 `uname --help` 命令。 | |
|   | `[jdoe@f38s1 ~]$` **uname -nr**<br>`f38s1.pynetauto.com 6.2.9-300.fc38.x86_64`<br>`[jdoe@f38s1 ~]$` **uname -nv**<br>`f38s1.pynetauto.com #1 SMP PREEMPT_DYNAMIC Thu Mar 30 22:32:58 UTC 2023`<br>`[jdoe@f38s1 ~]$` **uname -vr**<br>`6.2.9-300.fc38.x86_64 #1 SMP PREEMPT_DYNAMIC Thu Mar 30 22:32:58 UTC 2023`<br>`[jdoe@f38s1 ~]$` **uname -nmv**<br>`f38s1.pynetauto.com #1 SMP PREEMPT_DYNAMIC Thu Mar 30 22:32:58 UTC 2023 x86_64` | `jdoe@u22s1:~$` **uname -nr**<br>`u22s1.pynetauto.com 5.15.0-83-generic`<br>`jdoe@u22s1:~$` **uname -nv**<br>`u22s1.pynetauto.com #92-Ubuntu SMP Mon Aug 14 09:30:42 UTC 2023`<br>`jdoe@u22s1:~$` **uname -vr**<br>`5.15.0-83-generic #92-Ubuntu SMP Mon Aug 14 09:30:42 UTC 2023`<br>`jdoe@u22s1:~$` **uname -nmv**<br>`u22s1.pynetauto.com #92-Ubuntu SMP Mon Aug 14 09:30:42 UTC 2023 x86_64` |
| ③ | 在 Fedora、CentOS 和 Red Hat 操作系统上，你也可以使用 `grep` 命令来检查 Grub 环境块。使用 `grep saved_entry /boot/grub2/grubenv` 命令。请注意，此命令在基于 Debian 的 Linux 发行版上无效，如右侧所示。 | |

|   | `[jdoe@f38s1 ~]$` `sudo grep saved_entry /boot/grub2/grubenv` `[sudo] password for jdoe:` ******************* `saved_entry=cd2656d3f38240e59171e3ceff1aba99-6.2.9-300.fc38.x86_64` | `jdoe@u22s1:~$` `sudo grep saved_entry /boot/grub2/grubenv` `[sudo] password for jdoe:` ******************* `grep: /boot/grub2/grubenv: No such file or directory` |

| ④ | 使用 `hostnamectl` 检查主机名、操作系统、内核版本、架构以及其他信息。 |

|   | `[jdoe@f38s1 ~]$` `hostnamectl` `Static hostname: f38s1.pynetauto.com` `Icon name: computer-vm` `Chassis: vm` ![](img/492721_2_En_8_Figb_HTML.gif)虚拟机图标。`Machine ID: cd2656d3f38240e59171e3ceff1aba99` `Boot ID: 1368b688822c4eb488633abdcedf4a5a` `Virtualization: vmware` `Operating System: Fedora Linux 38 (Server Edition)` `CPE OS Name: cpe:/o:fedoraproject:fedora:38` `OS Support End: Tue 2024-05-14` `OS Support Remaining: 7month 4w 1d` `Kernel: Linux 6.2.9-300.fc38.x86_64` `Architecture: x86-64` `Hardware Vendor: VMware, Inc.` `Hardware Model: VMware Virtual Platform` `Firmware Version: 6.00` `Firmware Date: Thu 2020-11-12` | `jdoe@u22s1:~$` `hostnamectl` `Static hostname: u22s1.pynetauto.com` `Icon name: computer-vm` `Chassis: vm` `Machine ID: aa52429b785146cdbb5ad36ce024b15b` `Boot ID: 6b3245a926bc445283b79022319291f9` `Virtualization: vmware` `Operating System: Ubuntu 22.04.3 LTS` `Kernel: Linux 5.15.0-83-generic` `Architecture: x86-64` `Hardware Vendor: VMware, Inc.` `Hardware Model: VMware Virtual Platform` |

| ⑤ | 你也可以使用 `lsb_release -d` 命令来验证你的操作系统。与 Ubuntu 不同，Fedora 默认没有预装 LSB（Linux 标准基础）。你可以通过执行 `yum install -y redhat-lsb` 命令来安装它，或者直接运行 `lsb_release -d` 并在提示安装时输入 Y 来安装。你还可以使用 `-sc` 和 `-a` 选项来获取关于 Linux 操作系统的更多信息。 |

|   | `[jdoe@f38s1 ~]$` `lsb_release -d` `-bash: lsb_release: command not found` `[jdoe@f38s1 ~]$` `sudo dnf install redhat-lsb -y` *[...为简洁起见省略]* `[jdoe@f38s1 ~]$ lsb_` `release -d` `Description:    Fedora release 38 (Thirty Eight)` `[jdoe@f38s1 ~]$` `lsb_release -sc` `ThirtyEight` `[jdoe@f38s1 ~]$` `lsb_release -a` `LSB Version:    :core-4.1-amd64:core-4.1-noarch:cxx-4.1-amd64:cxx-4.1-noarch:desktop-4.1-amd64:desktop-4.1-noarch:languages-4.1-amd64:languages-4.1-noarch:printing-4.1-amd64:printing-4.1-noarch` `Distributor ID: Fedora` `Description:    Fedora release 38 (Thirty Eight)` `Release:        38` `Codename:       ThirtyEight` | `jdoe@u22s1:~$` `lsb_release -d` `Description:    Ubuntu 22.04.3 LTS` `jdoe@u22s1:~$` `lsb_release -sc` `jammy` `jdoe@u22s1:~$` `lsb_release -a` `No LSB modules are available.` `Distributor ID: Ubuntu` `Description:    Ubuntu 22.04.3 LTS` `Release:        22.04` `Codename:       jammy` |

| ⑥ | 你也可以使用带有通配符（`*`）的 `cat` 命令从 `/etc/` 目录获取额外的系统信息。值得注意的是，此方法在两种 Linux 发行版上均有效。要检查 Linux 发行版的版本信息，只需运行 `cat /etc/*release` 命令。这个 `cat` 命令值得记住，因为它能提供大量关于 Linux 操作系统的信息。 |

|   | `[jdoe@f38s1 ~]$` `cat /etc/*release` `c/*release` `Fedora release 38 (Thirty Eight)` `NAME="Fedora Linux"` `VERSION="38 (Server Edition)"` `ID=fedora` `VERSION_ID=38` `VERSION_CODENAME=""` `PLATFORM_ID="platform:f38"` `PRETTY_NAME="Fedora Linux 38 (Server Edition)"` `ANSI_COLOR="0;38;2;60;110;180"` `LOGO=fedora-logo-icon` `CPE_NAME="cpe:/o:fedoraproject:fedora:38"` `HOME_URL="https://fedoraproject.org/"` `DOCUMENTATION_URL="https://docs.fedoraproject.org/en-US/fedora/f38/system-administrators-guide/"` `SUPPORT_URL="https://ask.fedoraproject.org/"` *[...为简洁起见省略]* `Fedora release 38 (Thirty Eight)` | `jdoe@u22s1:~$` `cat /etc/*release` `DISTRIB_ID=Ubuntu` `DISTRIB_RELEASE=22.04` `DISTRIB_CODENAME=jammy` `DISTRIB_DESCRIPTION="Ubuntu 22.04.3 LTS"` `PRETTY_NAME="Ubuntu 22.04.3 LTS"` `NAME="Ubuntu"` `VERSION_ID="22.04"` `VERSION="22.04.3 LTS (Jammy Jellyfish)"` `VERSION_CODENAME=jammy` `ID=ubuntu` `ID_LIKE=debian` `HOME_URL="https://www.ubuntu.com/"` `SUPPORT_URL="https://help.ubuntu.com/"` `BUG_REPORT_URL="https://bugs.launchpad.net/ubuntu/"` `PRIVACY_POLICY_URL="https://www.ubuntu.com/legal/terms-and-policies/privacy-policy"` `UBUNTU_CODENAME=jammy` |

| ⑦ | `lscpu` 命令提供关于 CPU 的详细信息，包括其架构、核心数、线程数以及其他与处理器相关的细节。 |

|   | `[jdoe@f38s1 ~]$` `lscpu` `Architecture:            x86_64` `CPU op-mode(s):  32-bit, 64-bit` `Address sizes:        45 bits physical, 48 bits virtual` `Byte Order:            Little Endian` `CPU(s):                  1` `On-line CPU(s) list:   0` `Vendor ID:              GenuineIntel` `Model name:            Intel(R) Core(TM) i7-6700HQ CPU @ 2.60GHz` `CPU family:          6` `Model:               94` `Thread(s) per core:  1` `Core(s) per socket:  1` `Socket(s):           1` `Stepping:            3` *[...为简洁起起省略]* | `jdoe@u22s1:~$` `lscpu` `Architecture:         x86_64` `CPU op-mode(s):  32-bit, 64-bit` `Address sizes:      45 bits physical, 48 bits virtual` `Byte Order:       Little Endian` `CPU(s):                  2` `On-line CPU(s) list:   0,1` `Vendor ID:           GenuineIntel` `Model name:        Intel(R) Core(TM) i7-6700HQ CPU @ 2.60GHz` `CPU family:          6` `Model:               94` `Thread(s) per core:  1` `Core(s) per socket:  1` `Socket(s):           2` `Stepping:            3` *[...为简洁起起省略]* |

| ⑧ | `Inxi` 是一个多功能的 Linux 命令行系统信息工具，提供全面的硬件和软件详细信息。这使得它对于系统诊断和信息收集非常有价值。要使用它，你必须先安装它，`inxi -F` 命令可以提供广泛的系统信息。

```
# 对于 Fedora 服务器
[jdoe@f38s1 ~]$ sudo dnf install inxi -y
```
*[...为简洁起起省略]*

```
[jdoe@f38s1 ~]$ inxi -F
System:
Host: f38s1.pynetauto.com Kernel: 6.2.9-300.fc38.x86_64 arch: x86_64 bits: 64 Console: pty pts/0
Distro: Fedora release 38 (Thirty Eight)
Machine:
Type: Vmware System: VMware product: VMware Virtual Platform v: N/A serial: <superuser required>
Mobo: Intel model: 440BX Desktop Reference Platform serial: <superuser required> BIOS: Phoenix
v: 6.00 date: 11/12/2020
CPU:
Info: single core model: Intel Core i7-6700HQ bits: 64 cache: L2: 256 KiB
Speed (MHz): 2592 min/max: N/A core: 1: 2592
Graphics:
Device-1: VMware SVGA II Adapter driver: vmwgfx v: 2.20.0.0
Display: unspecified server: N/A driver: gpu: vmwgfx tty: 110x67
API: N/A Message: No display API data available in console. Headless machine?
Audio:
Device-1: Ensoniq ES1371/ES1373 / Creative Labs CT2518 driver: snd_ens1371
API: ALSA v: k6.2.9-300.fc38.x86_64 status: kernel-api
Network:
Device-1: Intel 82371AB/EB/MB PIIX4 ACPI type: network bridge driver: N/A
Device-2: VMware VMXNET3 Ethernet driver: vmxnet3
IF: ens160 state: up speed: 10000 Mbps duplex: full mac: 00:0c:29:05:bc:8c
Drives:
Local Storage: total: 60 GiB used: 3.05 GiB (5.1%)
ID-1: /dev/nvme0n1 vendor: VMware model: Virtual NVMe Disk VMware NVME size: 60 GiB
Partition:
ID-1: / size: 14.94 GiB used: 2.83 GiB (19.0%) fs: xfs dev: /dev/dm-0
ID-2: /boot size: 960 MiB used: 224.8 MiB (23.4%) fs: xfs dev: /dev/nvme0n1p2
Swap:
ID-1: swap-1 type: zram size: 3.81 GiB used: 0 KiB (0.0%) dev: /dev/zram0
Sensors:
Src: lm-sensors+/sys Message: No sensor data found using /sys/class/hwmon or lm-sensors.
Info:
Processes: 163 Uptime: 1h 46m Memory: total: 4 GiB available: 3.81 GiB used: 614.6 MiB (15.7%)
Init: systemd target: multi-user (3) Shell: Bash inxi: 3.3.29
```

```
# 对于 Ubuntu 服务器
jdoe@u22s1:~$ sudo apt install inxi -y
```
*[...为简洁起起省略]*

```
jdoe@u22s1:~$ inxi -F
System:
Host: u22s1.pynetauto.com Kernel: 5.15.0-83-generic x86_64 bits: 64 Console: pty pts/0
Distro: Ubuntu 22.04.3 LTS (Jammy Jellyfish)
```
*[...为简洁起起省略]* |

| ⑨ | `Neofetch` 是 Linux 中一个有趣且信息丰富的命令行系统信息工具。使用 `neofetch` 命令前必须先安装它。运行时，`neofetch` 会以图形方式显示系统信息（见图 8-1 和 8-2），包括操作系统、内核、CPU、GPU、内存等详细信息。它通常用于以视觉上吸引人的方式显示系统信息，并且可以根据用户偏好进行自定义。

```
# 对于 Fedora 服务器
[jdoe@f38s1 ~]$ neofetch
-bash: neofetch: command not found
[jdoe@f38s1 ~]$ sudo dnf install neofetch -y
```
*[...为简洁起起省略]*

```
[jdoe@f38s1 ~]$ neofetch
```
![](img/492721_2_En_8_Fig1_HTML.jpg)
左侧：以无穷符号模式显示的系统信息图形。右侧：包含操作系统、主机、内核、运行时间、软件包、Shell、分辨率、终端、CPU、GPU 和内存的详细信息。图 8-1neofetch Fedora |

# 系统信息与监控

在系统信息与监控领域，有几个基本命令可供使用。首先，`hostname` 命令可提供系统的唯一标识符，即主机名。如果需要了解系统运行时间、用户数量和平均负载等信息，可以使用 `uptime` 命令。要全面查看磁盘空间使用情况（包括分区详情并以人类可读格式显示），`df -h` 命令是首选。在内存使用方面，`free -m` 命令会显示统计信息，包括以兆字节为单位的总内存、已用内存和空闲内存。如果你需要列出块设备（如磁盘和分区）及其大小和挂载点，`lsblk` 命令非常有用。最后，要获取正在运行的进程的详细列表（包括用户、进程 ID、CPU 使用率和内存使用率），`ps aux` 命令可以满足需求。这些命令是系统管理员和用户有效监控和管理系统资源的基本工具。现在，让我们在你的 Linux 机器上试试这些命令。

| # | 任务 |
| --- | --- |
| ① | `hostname`：显示系统的唯一标识符（主机名）。<br>`[jdoe@f38s1 ~]$` **hostname**<br>`f38s1.pynetauto.com` |
| ② | `uptime`：提供系统运行时间、用户数量和平均负载的信息。<br>`[jdoe@f38s1 ~]$` **uptime**<br>`14:13:39 up 3 min,  1 user,  load average: 0.46, 0.64, 0.30` |
| ③ | `df -h`：以人类可读格式显示磁盘空间使用情况及分区详情。<br>`[jdoe@f38s1 ~]$` **df -h**<br>`Filesystem               Size  Used Avail Use% Mounted on`<br>`devtmpfs                 4.0M     0  4.0M   0% /dev`<br>`tmpfs                    2.0G     0  2.0G   0% /dev/shm`<br>`tmpfs                    781M  1.4M  780M   1% /run`<br>`/dev/mapper/fedora-root   15G  2.9G   13G  20% /`<br>`tmpfs                    2.0G     0  2.0G   0% /tmp`<br>`/dev/nvme0n1p2           960M  225M  736M  24% /boot`<br>`tmpfs                    391M  4.0K  391M   1% /run/user/1000` |
| ④ | `free -m`：显示内存使用情况，包括以兆字节为单位的总内存、已用内存和空闲内存。<br>`[jdoe@f38s1 ~]$` **free -m**<br>`total      used      free    shared  buff/cache   available`<br>`Mem:       3902      269     3438    1      193    3417`<br>`Swap:      3901      0       3901` |
| ⑤ | `lsblk`：列出块设备（如磁盘和分区），显示大小和挂载点。在 Ubuntu 中，磁盘名称将为 `sda`，分区名称将类似于 `sda1`、`sda2`、`sda3`。在 Fedora 或 CentOS Stream 等 Red Hat Linux 发行版中，磁盘名称采用 `nvme0n1` 的形式。<br>`[jdoe@f38s1 ~]$` **lsblk**<br>`NAME             MAJ:MIN RM  SIZE RO TYPE MOUNTPOINTS`<br>`sr0               11:0    1  2.3G  0 rom`<br>`zram0            252:0    0  3.8G  0 disk [SWAP]`<br>`nvme0n1          259:0    0   60G  0 disk`<br>`├─nvme0n1p1     259:1    0    1M  0 part`<br>`├─nvme0n1p2     259:2    0    1G  0 part /boot`<br>`└─nvme0n1p3     259:3    0   59G  0 part`<br>`└─fedora-root   253:0    0   15G  0 lvm  /` |
| ⑥ | `ps aux`：列出正在运行的进程，包含用户、PID、CPU 和内存使用详情。<br>`[jdoe@f38s1 ~]$` **ps aux**<br>`USER         PID %CPU %MEM    VSZ   RSS TTY      STAT START   TIME COMMAND`<br>`root           1  0.9  0.6 153112 26576 ?        Ss   14:10   0:03 /usr/lib/systemd/systemd rhgb --switched-ro`<br>`root           2  0.0  0.0      0     0 ?        S    14:10   0:00 [kthreadd]`<br>*[为简洁起见省略]* |
| ⑦ | `systemctl list-units`：检查 Linux 服务器上正在运行或未激活的服务。你可以使用建议的选项运行以下 `systemctl list-units` 命令。<br>`[jdoe@f38s1 ~]$` **systemctl list-units --type=service --state=running**<br>`UNIT                      LOAD   ACTIVE SUB     DESCRIPTION`<br>`abrt-journal-core.service loaded active running ABRT coredumpctl message creator`<br>`abrt-oops.service         loaded active running ABRT kernel log watcher`<br>*[为简洁起见省略]*<br>`[jdoe@f38s1 ~]$` **systemctl list-units --type=service --state=inactive**<br>`UNIT                          LOAD      ACTIVE   SUB  DESCRIPTION    >`<br>`abrt-vmcore.service           loaded    inactive dead ABRT kernel panic detection`<br>`auth-rpcgss-module.service    loaded    inactive dead Kernel Module supporting RPCSEC_GSS`<br>*[为简洁起见省略]* |
| ⑧ | `dmesg`：显示内核环形缓冲区消息，提供与硬件相关问题的洞察。通过运行 `dmesg` 并将其通过管道传递给 `less` 以便于导航，你可以访问内核消息日志，包括有关硬件组件、错误和系统事件的信息，从而帮助诊断和排查硬件问题。<br>`[jdoe@f38s1 ~]$` **dmesg &#124; less**<br>`[    0.000000] Linux version 6.2.9-300.fc38.x86_64 (mockbuild@38f30b3c0c69453fae61718fc43f33bc) (gcc (GCC) 13.0.1 20230318 (Red Hat 13.0.1-0), GNU ld version 2.39-9.fc38) #1 SMP PREEMPT_DYNAMIC Thu Mar 30 22:32:58 UTC 2023`<br>*[为简洁起见省略]*<br>`[使用 Ctrl+Z 退出]` |

## 对于 Ubuntu 服务器

```
jdoe@u22s1:~$ neofetch
Command 'neofetch' not found, but can be installed with:
sudo apt install neofetch
jdoe@u22s1:~$ sudo apt install neofetch -y
[...为简洁起见省略]
jdoe@u22s1:~$ neofetch
```

![](img/492721_2_En_8_Fig2_HTML.jpg)

左侧：以圆形模式显示的系统信息图形。右侧：包含操作系统、主机、内核、运行时间、软件包、Shell、分辨率、终端、CPU、GPU 和内存的详细信息。

图 8-2 neofetch Ubuntu

| ⑨ | `top/htop`：Linux 中的 `top` 和 `htop` 命令都用于监控系统进程，但它们在用户界面和功能上有所不同。`top` 提供基本的文本界面，自定义选项有限，每隔几秒（通常约五秒）更新一次显示。另一方面，`htop` 提供交互式、彩色编码的界面，具有实时更新、详细的进程信息和广泛的自定义选项，刷新速度更快，通常每秒一次。`htop` 提供了更用户友好和灵活的体验，使其成为在 Linux 系统上监控和管理进程的首选。`[jdoe@f38s1 ~]$` `sudo dnf install htop`*[为简洁起见省略]*`[jdoe@f38s1 ~]$` `top`*[为简洁起见省略]* #* `使用 Ctrl+Z 退出``[jdoe@f38s1 ~]$` `htop`*[为简洁起见省略]* #* `使用 Ctrl+Z 退出` |

网络管理、配置和故障排除在 Linux 操作系统、Windows 操作系统以及 Cisco 路由器、Palo Alto 防火墙和 Fortigate 防火墙等厂商专用设备之间各有不同。Linux 和 Windows 操作系统在网络中扮演着不同的角色。Linux 侧重于灵活性和可定制性，通常使用 `ifconfig` 和 `iptables` 等命令行工具进行配置和故障排除。Windows 则提供更友好的图形用户界面（GUI），并配备 `ipconfig` 和“网络和共享中心”等工具。相比之下，Cisco 路由器和交换机等厂商专用设备专为特定的网络任务而设计。它们使用专有操作系统和命令行界面（CLI）进行配置和故障排除。例如，Cisco 设备使用 `show ip interface brief` 等命令来查看网络状态。Palo Alto 和 Fortigate 防火墙拥有各自的 GUI 和 CLI，用于网络和安全配置。管理员利用安全策略和 NAT 规则等功能来管理流量并保护网络安全。虽然 Linux 服务器并非专用的网络设备，但管理员会使用类似的网络概念和故障排除技术。熟悉 Linux 网络命令对网络专业人员也大有裨益。每个平台都有其独特的用途，精通这三者对于现代网络管理来说非常有价值。

## Linux 网络工具 I：简介

本节重点介绍网络故障排除练习，你将深入探索旨在诊断和解决网络相关问题的 Linux 命令和工具的核心领域。这一系列任务旨在让你掌握驾驭复杂网络故障排除所需的知识和技能。`ping` 命令通过发送 ICMP 回显请求来检查网络连通性；`traceroute` 是一种能够揭示数据包到达目的地所经路径的工具，有助于诊断网络问题；`netstat` 提供网络统计信息和活动连接的详细信息；`ss` 是用于套接字统计和网络连接细节的多功能替代工具；`ifconfig` 和 `ip address show` 是显示网络接口配置和信息的基本命令；`dig` 是一个命令行工具，用于查询和检索 DNS（域名系统）服务器的信息；`journalctl` 则用于从 `systemd` 日志中检索日志，方便查看系统日志和排查系统服务问题。完成这些练习后，你将能够从容应对各种网络挑战并优化网络性能。

首先，让我们在 `f38s1` 服务器上快速运行上述每个网络命令，并研究它们的基本输出。在后续的练习中，你将更深入地了解其中一些网络命令。

| # | 任务 |

| --- | --- |

| ① | `ping`：这是一个网络工具，通过发送 ICMP（互联网控制消息协议）回显请求来检查与主机的网络连通性。在此任务中，你使用谷歌的 DNS 服务器 8.8.8.8 作为目标。在稳定的网络上，理想情况下你应该收到来自目标的响应，且丢包率为 0%，成功响应率为 100%。你将在下一节中深入学习 `ping` 命令。`[jdoe@f38s1 ~]$` `ping -c 4 8.8.8.8`PING 8.8.8.8 (8.8.8.8) 56(84) bytes of data.64 bytes from 8.8.8.8: icmp_seq=1 ttl=128 time=14.3 ms*[...为简洁起见省略]*--- 8.8.8.8 ping statistics ---4 packets transmitted, 4 received, 0% packet loss, time 3004msrtt min/avg/max/mdev = 13.111/13.636/14.325/0.503 ms |

| ② | `traceroute`（适用于 Linux）：显示数据包到达目的地所经过的路由。用于诊断网络问题。此命令也利用 ICMP 数据包来追踪到目标主机的路由。在 Windows 系统上，等效的命令是 `tracert`。2-1\. 要在你的 Windows 主机 PC 上测试本地网络中的 ICMP 通信，请运行 `tracert 8.8.8.8`。如果本地网络允许 ICMP 通信，你应该会收到正常响应。C:\Users\brend>`tracert 8.8.8.8`Tracing route to dns.google [8.8.8.8]over a maximum of 30 hops:1     1 ms    <1 ms    <1 ms  mymodem.modem [192.168.0.1]2    10 ms    10 ms    10 ms  gateway.nb11.sydney.asp.telstra.net [58.162.26.75]*[...为简洁起见省略]*8    10 ms    11 ms    11 ms  216.239.57.1199    11 ms    11 ms    11 ms  dns.google [8.8.8.8]2.2\. 现在，尝试在你的 Fedora 服务器上运行 `traceroute -I 8.8.8.8` 命令。确保包含 `-I` 选项，以确保你从 `dns.google` 收到最终响应。`[jdoe@f38s1 ~]$` `traceroute -I 8.8.8.8`traceroute to 8.8.8.8 (8.8.8.8), 30 hops max, 60 byte packets1  _gateway (192.168.127.2)  1.222 ms *  0.457 ms2  * * *3  * * *[...为简洁起见省略]*9  * * *10  dns.google (8.8.8.8)  17.041 ms  16.880 ms  16.292 ms`你当前在 VMware 设置中使用了 NAT（网络地址转换）。当你从运行在 Windows 主机 PC 上 NAT 后面的虚拟机（VM）执行 `traceroute` 命令时，VM 会向目的地发送具有不同生存时间（TTL）值的 ICMP 回显请求，这些值代表跳数。然而，由于 VMware Workstation 中的 NAT 配置，Windows 11 主机会收到响应的 ICMP 数据包，但未配置为将 traceroute 详细信息中继到 VM 控制台。这种行为并不罕见，不应将其解释为你的网络配置存在问题。 |

| ③ | `netstat`：显示网络统计信息和活动的网络连接。你可以通过各种选项深入了解它提供的丰富信息。这些命令提供了关于网络连接、路由、接口统计信息等方面的宝贵见解。你可以通过在 Linux 系统上执行这些命令并查看输出来探索具体细节。`[jdoe@f38s1 ~]$` `netstat -tuln` `# TCP, UDP, 监听, IP/端口`*[...为简洁起见省略]*`[jdoe@f38s1 ~]$` `netstat -tulp` `# TCP, UDP, 监听, PID/程序`*[...为简洁起见省略]*`[jdoe@f38s1 ~]$` `netstat -tua` `# TCP, UDP, 所有套接字`*[...为简洁起见省略]*`[jdoe@f38s1 ~]$` `netstat -tuna` `# TCP, UDP, IP/端口, 所有套接字`*[...为简洁起见省略]*虽然我不会在此处详细讨论这些命令的输出，但我稍后会更全面地介绍这个主题。为了熟悉这些命令，花点时间执行它们并检查生成的输出。运行 `man netstat` 和 `netstat --help` 来查看并熟悉这个网络工具。 |

| ④ | `ss`（套接字统计信息）：这个 Linux 网络工具取代了较旧的 `netstat` 工具。与其前身一样，`ss` 用于显示网络相关信息，但它还提供了更高级的网络诊断和分析功能，具有更丰富的功能集和性能。与更熟悉的 `netstat` 工具类似，在 Linux 系统上使用 `ss` 命令检查网络套接字的上下文中，你可以使用多个命令选项来检索特定的套接字相关信息。例如，你可以使用 `ss -a` 命令列出所有套接字，无论其当前状态如何。如果你只对查看正在主动等待传入连接的监听套接字感兴趣，`ss -l` 是合适的命令。此外，`ss -t` 允许你仅关注 TCP 套接字，而 `ss -u` 用于显示 UDP 套接字。要获取套接字统计信息的摘要，例如处于不同状态的套接字数量，`ss -s` 提供了一个简洁的概览。另外，`ss -x` 有助于识别 UNIX 域套接字，`ss -4` 过滤 IPv4 套接字，`ss -6` 隔离 IPv6 套接字。最后，`ss -o` 用于显示与 TCP 套接字关联的各种计时器，有助于网络性能分析和故障排除。这些 `ss` 命令是网络管理员和工程师获取网络连接和套接字相关细节见解的宝贵工具。 |

|   | 4-1. 使用单个选项执行 `ss` 命令。

```
[jdoe@f38s1 ~]$ ss -a # 列出所有套接字
[jdoe@f38s1 ~]$ ss -l # 列出监听套接字
[jdoe@f38s1 ~]$ ss -t # 显示 TCP 套接字
[jdoe@f38s1 ~]$ ss -u # 显示 UDP 套接字
[jdoe@f38s1 ~]$ ss -s # 显示摘要统计信息
[jdoe@f38s1 ~]$ ss -x # 显示 Unix 域套接字
[jdoe@f38s1 ~]$ ss -4 # 显示 IPv4 套接字
[jdoe@f38s1 ~]$ ss -6 # 显示 IPv6 套接字
[jdoe@f38s1 ~]$ ss -o # 显示 TCP 套接字的计时器
```

通过使用各种选项组合执行 `ss` 命令，你将深入了解网络套接字细节、连接、路由等。`ss` 命令的灵活性和全面性使其成为网络管理员和工程师的首选，使他们能够有效地管理和解决与网络相关的问题。`ss` 工具继承并构建了最初在 `netstat` 工具中发现的许多选项和功能。

4-2. 以下是一些示例。执行并探索这些带有各种选项的 `ss` 命令。

```
[jdoe@f38s1 ~]$ ss -t -i # 显示详细的套接字信息
[jdoe@f38s1 ~]$ ss -t -p # 显示 PID 和进程信息
[jdoe@f38s1 ~]$ ss -tuln # 列出所有 TCP、UDP 和监听套接字以及数字地址
[jdoe@f38s1 ~]$ ss -tua # 列出所有 TCP 和 UDP 套接字
[jdoe@f38s1 ~]$ ss -t -l -n -p '( sport = :22 )' # 显示源端口为 22 (SSH) 的套接字详细信息
[jdoe@f38s1 ~]$ ss -t -a -n | grep ESTAB # 列出所有已建立的 TCP 连接，通过学习其他状态来扩展你的知识
```

| ⑤ | `ifconfig/ip addr show`：`ifconfig` 和 `ip addr show` 命令提供 Linux 上的网络接口详细信息。`ifconfig` 显示接口信息，包括标志、MTU、IP、子网掩码和广播地址。`ip addr show` 提供类似的数据，并包含状态、MAC 地址和作用域等额外细节。这两个命令对于在 Linux 系统上配置、监控和排除网络连接故障至关重要，有助于确保正确的连接并诊断网络问题。

```
[jdoe@f38s1 ~]$ ifconfig
ens160: flags=4163<UP,BROADCAST,RUNNING,MULTICAST>  mtu 1500
        inet 192.168.127.10  netmask 255.255.255.0  broadcast 192.168.127.255
        [...为简洁起见省略]
lo: flags=73<UP,LOOPBACK,RUNNING>  mtu 65536
        inet 127.0.0.1  netmask 255.0.0.0
        [...为简洁起见省略]

[jdoe@f38s1 ~]$ ip address show
1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue state UNKNOWN group default qlen 1000
    link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
    inet 127.0.0.1/8 scope host lo
    [...为简洁起见省略]
2: ens160: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc fq_codel state UP group default qlen 1000
    link/ether 00:0c:29:05:bc:8c brd ff:ff:ff:ff:ff:ff
    altname enp3s0
    inet 192.168.127.10/24 brd 192.168.127.255 scope global noprefixroute ens160
    [...为简洁起见省略]
```

| ⑥ | `dig`（域名信息查询器）：一个用于查询 DNS 服务器的工具。它检索关于域名的信息，例如 IP 地址、DNS 记录和名称服务器详细信息。它是故障排除和分析域名相关数据的宝贵工具。

```
[jdoe@f38s1 ~]$ dig # 默认 DNS 查询
[jdoe@f38s1 ~]$ dig www.google.com # 查询 'www.google.com'。
[jdoe@f38s1 ~]$ dig MX www.google.com # 查询 'www.google.com' 的 MX 记录。
[jdoe@f38s1 ~]$ dig -x 8.8.8.8  # 对 '8.8.8.8' 进行反向查找。
[jdoe@f38s1 ~]$ dig @8.8.4.4 www.google.com # 指定 DNS 服务器 (8.8.4.4)，查询 'www.google.com'。
[jdoe@f38s1 ~]$ dig +dnssec www.google.com  # 请求 'www.google.com' 的 DNSSEC 数据。
[jdoe@f38s1 ~]$ dig +short www.google.com   # 仅显示 'www.google.com' 的 IP 地址。
```

| ⑦ | `journalctl`：一个 Linux 命令，用于从 `systemd` 日志中检索日志，是查看系统日志和排查系统服务问题的宝贵工具。示例输出显示了与内核相关的日志，展示了 Linux 版本、内核命令行和特定事件等详细信息。它是监控系统健康状况和诊断问题的重要资源，使其成为系统管理员必不可少的工具。

```
[jdoe@f38s1 ~]$ journalctl
Aug 15 23:59:45 localhost kernel: Linux version 6.2.9-300.fc38.x86_64 (mockbuild@38f30b3c0c69453fae61718fc43f>
Aug 15 23:59:45 localhost kernel: Command line: BOOT_IMAGE=(hd0,gpt2)/vmlinuz-6.2.9-300.fc38.x86_64 root=/dev>
[...为简洁起见省略]
```

## Linux 网络工具之二：Ping（数据包互联网探测器）

如果你正在阅读本书，很可能已经熟悉 `ping` 命令的基本用途。在计算机网络领域，“ping”一词源自潜艇中使用的声纳类比。Ping 是“Packet INternet Groper”（数据包互联网探测器）的缩写。然而，你是否曾深入探究过这些响应的含义，或尝试模拟它们以理解为何会返回特定的 ICMP 消息？在网络故障排查中，`ping` 命令是一种多功能工具，用于评估你的计算机与目标节点之间的网络连通性。在 Linux 服务器上使用此命令时，你会遇到五种不同的响应，每种都有其特定含义。为了更深入地理解并模拟各种 `ping` 响应场景，让我们探索不同的网络故障排查情境。这项动手练习旨在阐明并巩固你的知识。

现在，让我们使用 `f38s1`（192.168.127.10）、`u22s1`（192.168.127.20）以及你的 Windows 主机 PC，快速模拟五种最常见的 ping 响应场景。请确保两台虚拟机均已开机并连接到互联网。

| # | 任务 |

| --- | --- |

### 1. 成功的 ping 响应

在你的 Fedora `38s1` 服务器上，执行 `ping -c 4 www.google.com` 命令。输出应包含目标主机的 IP 地址、发送和接收的 ICMP 数据包大小，以及响应时间（以毫秒为单位）。响应时间表示数据包往返目标主机所花费的时间。

使用 `ping 0` 测试本地回环 ping：
```
[jdoe@f38s1 ~]$ ping 0
# 此命令 ping 本地回环，使用 Ctrl+Z 或 Ctrl+C 停止
PING 0 (127.0.0.1) 56(84) bytes of data.
64 bytes from 127.0.0.1: icmp_seq=1 ttl=64 time=0.085 ms
```
*[...为简洁起见省略]*

使用 `-c` 选项控制数据包数量：
```
[jdoe@f38s1 ~]$ ping -c 4 www.google.com
PING www.google.com (172.217.24.36) 56(84) bytes of data.
64 bytes from hkg07s23-in-f4.1e100.net (172.217.24.36): icmp_seq=1 ttl=128 time=13.7 ms
```
*[...为简洁起见省略]*

使用 `-v` 启用详细选项以获取更多信息：
```
[jdoe@f38s1 ~]$ ping -v -c 4 8.8.8.8
ping: sock4.fd: 3 (socktype: SOCK_DGRAM), sock6.fd: 4 (socktype: SOCK_DGRAM), hints.ai_family: AF_UNSPEC
ai->ai_family: AF_INET, ai->ai_canonname: '8.8.8.8'
PING 8.8.8.8 (8.8.8.8) 56(84) bytes of data.
64 bytes from 8.8.8.8: icmp_seq=1 ttl=128 time=14.4 ms
```
*[...为简洁起见省略]*

使用 `-q` 选项仅查看 ping 统计信息：
```
[jdoe@f38s1 ~]$ ping -q -c 4 8.8.8.8
PING 8.8.8.8 (8.8.8.8) 56(84) bytes of data.
--- 8.8.8.8 ping statistics ---
4 packets transmitted, 4 received, 0% packet loss, time 3013ms
rtt min/avg/max/mdev = 14.477/16.703/18.138/1.353 ms
```

### 2. 请求超时

当你在 Windows 命令提示符中遇到 `Request timed out` 时，表示 `ping` 命令向目标主机发送了 ICMP 回显请求，但在指定的超时时间内未收到任何响应。这可能是由多种原因造成的，包括网络拥塞、防火墙设置或目标主机离线。

#### 2-1. 阻止传入的 ping 消息

要重现此场景，请在 `u22s1` 服务器上执行以下 `iptables` 命令，以阻止（丢弃）传入的 `ping`（ICMP）消息。此命令可用于 Fedora 和 Ubuntu 服务器以丢弃 ICMP 数据包，从而使服务器对 `ping` 探测无响应。如果提示，请输入你的 `sudo` 密码。
```
jdoe@u22s1:~$ sudo iptables -A INPUT -p icmp --icmp-type echo-request -j DROP
```

#### 2-2. 在 Windows 上验证结果

要验证此命令的结果，请在 Windows 主机上打开命令提示符，并执行针对 `u22s1` 服务器的 `ping` 命令。如果数据包被丢弃，你将收到 `Request timed out` 响应。
```
C:\Users\brend> ping 192.168.127.20
Pinging 192.168.127.20 with 32 bytes of data:
Request timed out.
```
*[...为简洁起见省略]*
```
Ping statistics for 192.168.127.20:
    Packets: Sent = 4, Received = 0, Lost = 4 (100% loss),
```

#### 2-3. 在另一台 Linux 服务器上确认结果

要从另一台 Linux 服务器（本例中为 `f38s1` 服务器）确认相同结果，请执行针对 `u22s1` 服务器的 `ping` 命令，并等待 `ping` 操作完成。与 Windows 不同，Linux 服务器不会显示 `Request timed out` 消息；相反，`u22s1` 会静默丢弃源自 `f38s1` 服务器的 ping 数据包。
```
[jdoe@f38s1 ~]$ ping -c 4 192.168.127.20
PING 192.168.127.20 (192.168.127.20) 56(84) bytes of data.
--- 192.168.127.20 ping statistics ---
4 packets transmitted, 0 received, 100% packet loss, time 3077ms
```

#### 2-4. 从 u22s1 服务器测试 ping 命令

要从 `u22s1` 服务器测试 `ping` 命令，请向 `f38s1` 服务器发送 `ping` 请求，如下所示。正常的 `ping` 行为将发生且不受影响。
```
jdoe@u22s1:~$ ping -c 4 192.168.127.10
PING 192.168.127.10 (192.168.127.10) 56(84) bytes of data.
64 bytes from 192.168.127.10: icmp_seq=1 ttl=64 time=1.59 ms
```
*[...为简洁起见省略]*
```
--- 192.168.127.10 ping statistics ---
4 packets transmitted, 4 received, 0% packet loss, time 3004ms
rtt min/avg/max/mdev = 0.771/1.451/1.784/0.399 ms
```

#### 2-5. 移除丢包规则

要移除 `f38s1` 上的丢包规则并恢复正常的 `ping` 行为，请运行以下反向命令。如果提示输入 `sudo` 密码，请输入。
```
[jdoe@f38s1 ~]$ sudo iptables -D INPUT -p icmp --icmp-type echo-request -j DROP
```

系统和网络工程师通常会在其网络中禁用 ICMP 数据包以保护其操作环境，防火墙也基于相同的理论原理运行。现在你已经对如何在 Linux 和其他网络设备上丢弃探测性 ICMP 数据包有了基本的了解。

| ③ | **无法访问目标主机**：当 `ping` 命令因目标主机被认为不可达而无法到达目标主机时，你将收到 `Destination Host Unreachable` 的 ICMP 响应。这种情况可能由网络路由问题、网络设置配置错误或目标主机不存在导致。为了演示此场景，你可以在 `f38s1` 服务器上执行 `ping` 命令，目标地址为一个不存在的服务器 IP，例如 `192.168.127.55`。

```
[jdoe@f38s1 ~]$ ping -c 4 192.168.127.55
PING 192.168.127.55 (192.168.127.55) 56(84) bytes of data.
From 192.168.127.10 icmp_seq=1 Destination Host Unreachable
[...为简洁起见省略]
--- 192.168.127.55 ping statistics ---
4 packets transmitted, 0 received, +4 errors, 100% packet loss, time 3068ms
pipe 4
```

在你的主机 PC 上，执行 `ping` 命令并观察 Linux 和 Windows 之间的区别。

```
C:\Users\brend>ping 192.168.127.55
Pinging 192.168.127.55 with 32 bytes of data:
Reply from 192.168.127.1: Destination host unreachable.
Request timed out.
[...为简洁起见省略]
Ping statistics for 192.168.127.55:
    Packets: Sent = 4, Received = 1, Lost = 3 (75% loss),
```

如果你看到 `Destination Host Unreachable` 消息中 `H` 和 `U` 为大写，则它来自基于 Linux 的服务器。相反，如果输出包含 `Destination host unreachable` 且 `h` 和 `u` 为小写，则是 Windows 的输出。此外，Windows 报告 75% 的数据包丢失，而 Linux 从 `ping` 测试中报告 100% 的数据包丢失。

| ④ | **TTL 超时**：`Time to live exceeded` 表示 ICMP 数据包到达了一个路由器（在此示例中为 `www.google.com` 或 `172.217.24.36`），但该路由器的生存时间（TTL）值已递减为零。路由器每经过一跳都会递减 TTL 值，如果 TTL 达到零，数据包将被丢弃。此响应可以帮助你识别网络路由问题。

在大多数 Linux 发行版中，`ping` 命令的默认 TTL（生存时间）值为 64，而在 Windows 中，`ping` 命令的默认 TTL 值通常为 128。此值表示数据包在被丢弃前可以经过的最大网络跳数。需要注意的是，TTL 不是以秒或毫秒为单位的时间度量。相反，当数据包通过路由器或网络跳数转发时，TTL 值会减一。如果它达到零，数据包将被丢弃，并向源地址发送一条 ICMP `Time to Live Exceeded` 消息。TTL 值为 64 时，一个数据包最多可以经过 64 个网络跳数。然而，数据包到达目的地所需的实际时间取决于网络路由和路由器处理速度。TTL 可以作为一种机制，防止因路由问题导致数据包无限循环。

为了模拟此场景并分析输出，请在 `f38s1` 服务器上执行以下 `ping` 命令，以减小的 TTL 值 1（使用 `-t 1` 选项）ping `www.google.com`。

```
[jdoe@f38s1 ~]$ ping -c 4 -t 1 www.google.com
PING www.google.com (172.217.24.36) 56(84) bytes of data.
From _gateway (192.168.127.2) icmp_seq=1 Time to live exceeded
[...为简洁起见省略]
--- www.google.com ping statistics ---
4 packets transmitted, 0 received, +4 errors, 100% packet loss, time 3006ms
```

在此测试中使用 `-t 1` 选项很重要，因为将 TTL 值设置为 2 或更大将允许数据包到达其目的地，并且不会生成 `Time to live exceeded` 消息。

| ⑤ | **未知主机**：当你尝试 `ping` 一个不存在或主机名无效的主机时，你将收到一个 `unknown host` 错误。此错误表示你指定的主机名无法解析为 IP 地址。为了模拟 `Unknown Host` 场景，你可以使用 `ping` 命令配合一个不存在或主机名无效的主机名。以下是在你的 Fedora 和 Ubuntu 服务器上执行此操作的方法：

服务器名称 `ubuntu22server1` 在 Fedora 服务器（`f38s1`）上不存在：

```
[jdoe@f38s1 ~]$ ping -c 4 ubuntu22server1
ping: ubuntu22server1: Name or service not known
```

同样地，服务器名称 `edora38server1` 在 Ubuntu 服务器（`u22s1`）上不存在：

```
jdoe@u22s1:~$ ping -c 4 fedora38server1
ping: fedora38server1: Temporary failure in name resolution
```

提供的主机名无法解析为 IP 地址，因为它们不存在。这模拟了 Ubuntu 和 Fedora 中的 `Unknown Host` 场景。此外，如果你想成功 `ping` 一个有效的主机，应确保主机名已正确定义在 `/etc/hosts` 文件中，或者如果你使用 DNS，则将条目添加到你的 DNS 中。如果你错过了此步骤，请参考前一章关于修改本地主机文件的说明。

```
[jdoe@f38s1 ~]$ ping -c 4 u22s1
PING u22s1 (192.168.127.20) 56(84) bytes of data.
64 bytes from u22s1 (192.168.127.20): icmp_seq=1 ttl=64 time=1.54 ms
[...为简洁起见省略]
--- u22s1 ping statistics ---
4 packets transmitted, 4 received, 0% packet loss, time 3005ms
rtt min/avg/max/mdev = 1.543/1.715/1.863/0.115 ms
```

在使用 `ping` 命令时，你已经模拟了这五种常见的响应。此外，除了这些常见响应外，还有两种值得探索的场景：*数据包丢失*，即传输过程中部分数据包丢失，通常由网络拥塞、跳数过多或目标主机/网络问题引起；以及 *ping 洪水*，这是一种用于网络压力测试的激进型 ping 测试，能提供关于数据包传输和往返时间的统计信息。

## 扩展知识

### 更新内核参数以控制行为

在大多数 Linux 发行版中，你可以使用 `sysctl` 命令来控制各种内核参数，包括与网络设置相关的参数。以下命令可用于丢弃传入的 ICMP 回显请求（`ping` 请求），然后恢复该配置。

**丢弃传入的 ping 请求：**

此命令将内核参数 `net.ipv4.icmp_echo_ignore_all` 设置为 1。当此参数设置为 1 时，表示系统将忽略（丢弃）所有传入的 ICMP 回显请求，从而有效阻止传入的 ping 请求。这对于增强安全性或减少网络噪音非常有用。

```
$ sudo sysctl -w net.ipv4.icmp_echo_ignore_all=1
```

**恢复配置（允许传入的 ping 请求）：**

此命令通过将 `net.ipv4.icmp_echo_ignore_all` 参数重新设置为 0 来恢复之前的配置。当设置为 0 时，系统将不再忽略传入的 ICMP 回显请求，允许像往常一样处理和响应传入的 ping 请求。

```
$ sudo sysctl -w net.ipv4.icmp_echo_ignore_all=0
```

这些命令提供了一种临时控制 Linux 内核关于 ICMP 回显请求行为的方法。通过更改 `net.ipv4.icmp_echo_ignore_all` 的值，你可以允许或阻止系统上的传入 ping 请求。使用时务必深思熟虑，充分考虑安全性和网络监控需求。

## Linux 网络工具 III：路由追踪 (traceroute)

`traceroute` 工具是一个非常有价值的网络工具，用于追踪数据包从你的计算机到目标主机所经过的路由。它帮助你理解数据包在网络中遵循的路径，揭示沿途的中间路由器或跃点。`traceroute` 对于诊断网络路由问题、识别缓慢或有问题的网段，以及理解你的计算机与远程主机之间的网络路径特别有用。相比之下，`ping` 命令虽然相关，但用途不同。

以下任务是在一台运行 Ubuntu 22 LTS 的独立 PC 上执行的。如果你有一台备用的笔记本电脑/PC，请安装你喜欢的 Linux 发行版并运行这些命令。你仍然可以在你的虚拟机上运行这些命令，但由于微软防火墙的原因，结果会有所不同。

| # | 任务 |
| --- | --- |
| ① | **对主机进行基本路由追踪**：追踪到指定主机的路由，显示每个跃点的 IP 地址和响应时间。`brendan@Precision-T1650:~$` `traceroute dns.google`<br>`traceroute to dns.google (8.8.8.8), 64 hops max`<br>`1   192.168.0.1  0.764ms  1.030ms  1.144ms`<br>*[...为简洁起见省略]*<br>`7   *  *  *`<br>`8   142.251.64.179  12.325ms  10.178ms  10.544ms`<br>`9   8.8.8.8  9.933ms  14.212ms  9.745ms` |
| ② | **带最大跃点数的路由追踪**：指定 `traceroute` 应尝试的最大跃点数。`brendan@Precision-T1650:~$` `traceroute -m 30 google.com`<br>`traceroute to google.com (142.250.76.110), 30 hops max`<br>`1   192.168.0.1  1.534ms  0.729ms  0.717ms`<br>*[...为简洁起见省略]*<br>`7   *  *  *`<br>`8   142.251.64.178  10.923ms  10.763ms  11.600ms`<br>`9   142.250.76.110  10.879ms  11.070ms  9.884ms` |
| ③ | **使用 ICMP 回显请求**：强制使用 ICMP 回显请求（如 `ping`）而不是 UDP 数据包。`brendan@Precision-T1650:~$` `traceroute -I google.com`<br>`traceroute to google.com (142.250.76.110), 64 hops max`<br>`1   192.168.0.1  0.826ms  0.716ms  0.687ms`<br>*[...为简洁起见省略]*<br>`7   108.170.247.65  11.161ms  11.026ms  16.436ms`<br>`8   142.250.212.137  12.082ms  12.597ms  12.904ms`<br>`9   142.250.76.110  14.085ms  11.236ms  11.548ms` |
| ④ | **指定源 IP 地址**：为 `traceroute` 指定一个源 IP 地址。`brendan@Precision-T1650:~$` `traceroute -s 192.168.127.20 dns.google`<br>*[...为简洁起见省略]* |

如果你想在 Windows 主机 PC 上测试类似的命令，可以使用 `tracert` 命令及其用法中指定的选项。只需在 Windows 命令提示符中输入 `tracert` 并按回车键，即可查看其用法和选项。

## Linux 信息：使用 `netstat` 命令验证 TCP/UDP 端口

为了让你为 IP 服务安装做好准备——使你的 Linux 服务器对本实验有用并应用你所学到的知识——你必须首先学习如何在网络上使用各种 Linux IP 服务。由于所有设备都连接到每个网段，识别开放和关闭的端口至关重要。本质上，了解哪些 IP 服务正在运行并对用户可用，有助于服务器网络安全和网络访问控制。让我们探索如何检查 Linux 系统上运行的网络端口和协议。

通过 SSH 登录到 `f38s1` 并执行以下任务，以获得更多动手实践的机会。

| # | 任务 |
| --- | --- |
| ① | 首先，使用 `netstat -i` 命令获取 Linux 服务器上所有网络接口的列表。`[jdoe@f38s1 ~]$` `netstat -i`<br>`Kernel Interface table`<br>`Iface   MTU  RX-OK RX-ERR RX-DRP RX-OVR  TX-OK TX-ERR TX-DRP TX-OVR Flg`<br>`ens160  1500  12052     0      0 0        9980     0      0      0 BMRU`<br>`lo      65536     55    0      0 0          55     0      0      0 LRU` |
| ② | 为了练习 `netstat` 命令，请在 Fedora 服务器上安装 Nginx Web 服务器并启动 Web 服务。启动 Nginx 后，运行 `netstat -tulpn &#124; grep :80` 命令，确认你的 Fedora 服务器正在本地接口上监听 80 端口。在 `f38s1` 服务器上安装、检查安装并启动 nginx Web 服务。当提示时，输入你的 `sudo` 密码。`[jdoe@f38s1 ~]$` `sudo dnf install -y nginx`<br>`# 如果提示，请输入你的 sudo 密码`<br>*[...为简洁起见省略]*<br>`[jdoe@f38s1 ~]$` `whatis nginx`<br>`nginx (3pm)      - Perl interface to the nginx HTTP server API`<br>`nginx (8)        - "HTTP and reverse proxy server, mail proxy server"`<br>`[jdoe@f38s1 ~]$` `whereis nginx`<br>`nginx: /usr/sbin/nginx /usr/lib64/nginx /etc/nginx /usr/share/nginx /usr/share/man/man3/nginx.3pm.gz /usr/share/man/man8/nginx.8.gz`<br>在 Fedora 上，Nginx 安装后需要手动启动和启用。由于本章只需要 Nginx，你将启动该服务但不会启用它。当在 Linux 服务器上启用某个服务时，它会在启动过程中自动启动。`[jdoe@f38s1 ~]$` `systemctl start nginx`<br>`==== AUTHENTICATING FOR org.freedesktop.systemd1.manage-units ====`<br>`Authentication is required to start 'nginx.service'.`<br>`Authenticating as: John Doe (jdoe)`<br>`Password:` `*******************` |


|   | `==== AUTHENTICATION COMPLETE ====`
`[jdoe@f38s1 ~]$` `systemctl status nginx`
`● nginx.service - The nginx HTTP and reverse proxy server`
`Loaded: loaded (/usr/lib/systemd/system/nginx.service; disabled; preset: disabled)`
`Drop-In: /usr/lib/systemd/system/service.d`
`└─10-timeout-abort.conf`
`Active: active (running) since Mon 2023-09-25 16:48:11 AEST; 3s ago`
`Process: 2522 ExecStartPre=/usr/bin/rm -f /run/nginx.pid (code=exited, status=0/SUCCESS)`
*[...为简洁起见省略]*
运行以下 `netstat` 命令检查服务器是否正在监听 80 端口以进行 HTTP 连接。
`[jdoe@f38s1 ~]$` `netstat -tulpn | grep :80`
`(Not all processes could be identified, non-owned process info`
`will not be shown, you would have to be root to see it all.)`
`tcp        0      0 0.0.0.0:80              0.0.0.0:*    LISTEN      -`
`tcp6       0      0 :::80                   :::*         LISTEN      -` |

| ③ | 要永久允许端口 80 上的 HTTP 连接访问 Web 服务，请将 HTTP 服务添加到 Fedora 防火墙的服务列表中。有些人将此过程称为为服务打孔。然后，验证防火墙服务是否正常运行以允许端口 80 上的 HTTP 连接。要应用更改，必须使用 `firewall-cmd --reload` 命令重新加载防火墙服务。以下是完整步骤：
`[jdoe@f38s1 ~]$` `sudo firewall-cmd --permanent --add-service=http`
`# 如果提示，请输入你的 sudo 密码`
`success`
`[jdoe@f38s1 ~]$` `sudo firewall-cmd --permanent --list-all`
`FedoraServer`
`target: default`
`icmp-block-inversion: no`
*[...为简洁起见省略]*
`[jdoe@f38s1 ~]$` `sudo firewall-cmd --reload`
`success`
你尚未在网络中配置 DNS 服务器，因此需要使用服务器的 IP 地址。虽然你已经知道服务器的 IP 是 192.168.127.10，但为了学习新命令，你可以通过运行以下命令来验证此信息。或者，你也可以使用 `ip addr` 命令浏览相关信息。
`[jdoe@f38s1 ~]$` `ip addr show ens160 | grep inet | awk '{ print $2; }' | sed 's/\/.*$//'`
`192.168.127.10`
`fe80::20c:29ff:fe05:bc8c`
`[jdoe@f38s1 ~]$` `ip address show ens160`
`2: ens160: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc fq_codel state UP group default qlen 1000`
`link/ether 00:0c:29:05:bc:8c brd ff:ff:ff:ff:ff:ff`
`altname enp3s0` |

|   | `inet 192.168.127.10/24 brd 192.168.127.255 scope global noprefixroute ens160`
`valid_lft forever preferred_lft forever`
`inet6 fe80::20c:29ff:fe05:bc8c/64 scope link noprefixroute`
`valid_lft forever preferred_lft forever`
此时，如果你在 Windows 主机 PC 上打开你最喜欢的 Web 浏览器，你将能够使用 `http://192.168.127.10` 访问 Fedora Nginx 测试页面，如图 8-3 所示。
![](img/492721_2_En_8_Fig3_HTML.jpg)
Fedora Web 服务器测试页面的截图。它包含面向普通公众和网站管理员的文本，用于测试 Web 服务器是否正常工作。
图 8-3 在 Windows 主机的 Web 浏览器中打开 Nginx 测试页面 |

| ④ | 要列出 Linux 服务器上的所有 TCP 或 UDP 端口，可以使用 `netstat -a` 命令；`-a` 选项代表全部（all）。你可以指定 `-t` 选项仅列出 TCP 端口，或指定 `-u` 选项仅列出正在使用的 UDP 端口。
对于 TCP：
`[jdoe@f38s1 ~]$` `netstat -at`
`Active Internet connections (servers and established)`
`Proto Recv-Q Send-Q Local Address           Foreign Address        State`
`tcp        0      0 0.0.0.0:http          0.0.0.0:*              LISTEN`
`tcp        0      0 0.0.0.0:ssh           0.0.0.0:*              LISTEN`
*[...为简洁起见省略]*
对于 UDP：
`[jdoe@f38s1 ~]$` `netstat -au`
`Active Internet connections (servers and established)`
`Proto Recv-Q Send-Q Local Address           Foreign Address        State`
`udp        0      0 0.0.0.0:mdns          0.0.0.0:*`
`udp        0      0 0.0.0.0:hostmon       0.0.0.0:*`
*[...为简洁起见省略]* |

| ⑤ | 如果你只想列出正在监听的端口，可以使用 `netstat -l`。列表可能很长，因此以下输出仅显示监听端口信息的顶部。在你的 Fedora VM 上运行此命令并研究返回的结果。
`[jdoe@f38s1 ~]$` `netstat -l`
`Active Internet connections (only servers)`
`Proto Recv-Q Send-Q Local Address           Foreign Address        State`
`tcp        0      0 0.0.0.0:http          0.0.0.0:*              LISTEN`
`tcp        0      0 0.0.0.0:ssh           0.0.0.0:*              LISTEN`
`tcp        0      0 _localdnsstub:domain   0.0.0.0:*              LISTEN`
`tcp        0      0 0.0.0.0:hostmon       0.0.0.0:*              LISTEN`
*[...为简洁起见省略]* |


| ⑥ | 与 `netstat -a` 命令类似，`netstat -l` 也可以与 `-t` 或 `-u` 选项结合使用，分别过滤 TCP 或 UDP 信息。`netstat -lt` 将仅列出 TCP 监听端口，而 `netstat -lu` 将仅列出 UDP 监听端口。

```
[jdoe@f38s1 ~]$ netstat -lt
Active Internet connections (only servers)
Proto Recv-Q Send-Q Local Address           Foreign Address         State
tcp        0      0 0.0.0.0:http            0.0.0.0:*               LISTEN
tcp        0      0 0.0.0.0:ssh             0.0.0.0:*               LISTEN
*[...为简洁起见省略]*
[jdoe@f38s1 ~]$ netstat -lu
Active Internet connections (only servers)
Proto Recv-Q Send-Q Local Address           Foreign Address         State
udp        0      0 0.0.0.0:mdns            0.0.0.0:*
udp        0      0 0.0.0.0:hostmon         0.0.0.0:*
*[...为简洁起见省略]*
```

| ⑦ | 如果你想检查哪个进程使用了特定端口，可以通过输入 `netstat -an` 并结合管道符（`|`）和 `grep`，后跟 `:端口号` 来实现。端口号用单引号括起来，表示数据类型是字符串。例如，如果你想检查谁在使用 SSH（端口 22），可以发出 `netstat -an | grep ':22'` 命令。

```
[jdoe@f38s1 ~]$ netstat -an | grep ':22'
tcp        0      0 0.0.0.0:22              0.0.0.0:*               LISTEN
tcp        0     64 192.168.127.10:22       192.168.127.1:60179     ESTABLISHED
tcp6       0      0 :::22                   :::*                    LISTEN
[jdoe@f38s1 ~]$ netstat -an | grep ':80'
tcp        0      0 0.0.0.0:80              0.0.0.0:*               LISTEN
tcp6       0      0 :::80                   :::*                    LISTEN
```

| ⑧ | 要检查服务器上正在运行哪些 IP 网络服务，可以使用 `netstat -ap` 命令。以下是 `netstat -ap | grep ssh` 命令的示例：

```
[jdoe@f38s1 ~]$ netstat -ap | grep ssh
(Not all processes could be identified, non-owned process info will not be shown, you would have to be root to see it all.)
tcp        0      0 0.0.0.0:ssh             0.0.0.0:*       LISTEN      -
tcp        0    176 f38s1.pynetauto.com:ssh 192.168.127.1:fido    ESTABLISHED -
tcp6       0      0 [::]:ssh                [::]:*          LISTEN      -
```

| ⑨ | 要在输出中显示进程 ID（PID）和程序名称，可以使用 `netstat -pt` 命令。此命令将提供有关协议、IP 服务以及正在使用的 IP 地址的信息。以下是活动 SSH 连接的 `netstat -pt` 输出示例：

```
[jdoe@f38s1 ~]$ netstat -pt
(Not all processes could be identified, non-owned process info
will not be shown, you would have to be root to see it all.)
Active Internet connections (w/o servers)
Proto Recv-Q Send-Q Local Address           Foreign Address         State       PID/Program name
tcp        0    832 f38s1.pynetauto.com:ssh 192.168.127.1:fido      ESTABLISHED -
```

| ⑩ | 最后一组命令涉及使用 `netstat` 选项的统计命令。由于输出可能相当冗长，最好通过 SSH 连接直接在 Fedora VM 上运行这些命令。在手册页上查找关键字 `statistics` 以识别这些命令。请根据自己的节奏，在 Fedora Linux 服务器上自由运行并研究以下命令：

```
[jdoe@f38s1 ~]$ netstat -s
# 提供各种网络统计信息的全面摘要，包括 TCP、UDP、ICMP 和 IP 统计信息。
Ip:
Forwarding: 2
13704 total packets received
1 with invalid addresses
*[...为简洁起见省略]*
[jdoe@f38s1 ~]$ netstat -st
# 显示与 TCP 相关的统计信息。对于监控 TCP 连接、错误和其他 TCP 特定指标非常有用。
*[...为简洁起见省略]*
Tcp:
39 active connection openings
5 passive connection openings
*[...为简洁起见省略]*
[jdoe@f38s1 ~]$ netstat -su
# 专注于 UDP 相关的统计信息。它显示有关 UDP 数据报、错误和其他 UDP 特定细节的信息。
*[...为简洁起见省略]*
Udp:
683 packets received
0 packets to unknown port received
0 packet receive errors
*[...为简洁起见省略]*
```

你已经学会了如何使用 `netstat` 命令，从而能够高效地访问和定位 TCP 与 UDP 相关信息，使其成为诊断网络问题和监控网络活动的宝贵工具。下一节将把重点转向实际应用，并探讨如何将你的 Fedora 服务器转变为一个多功能的文件共享和时间服务器。

## 安装 TFTP、FTP、SFTP 和 NTP 服务器

对某些人来说，本节可能是本章中最引人入胜的部分，而另一些人可能不会在自行安装和构建组件的过程中找到太多乐趣。尽管如此，**从头到尾完成本节的学习至关重要，这样才能全面掌握在 Linux 上安装各种 IP 服务的方法**。这些知识不仅将作为基础，而且对于在第二部分实验环境中有效利用这些服务也至关重要。

### 提示

**不是 CCNA 学员？没问题！**

以下是为那些可能不熟悉 CCNA 术语的人提供的简要词汇说明：

*   FTP：文件传输协议
*   SFTP：安全文件传输协议
*   TFTP：简单文件传输协议
*   NTP：网络时间协议

在商业世界中，PC 终端用户和 IT 工程师都会在公司网络内，以及越来越多地在私有云和公有云网络上，定期使用各种网络服务。在众多可用的 IP 服务中，FTP、SFTP、TFTP 和 NTP 是当今网络和系统工程师支持的最流行的一些服务。这些服务中的每一个都可以安装在多个分布式服务器上，甚至安装在专用的网络平台上，具体取决于所支持的安装和配置选项。或者，你也可以在公有云中配置这些服务，但必须考虑成本因素。在实验环境中，通常无需将网络服务分布到多个虚拟服务器上来容纳各种服务。虽然为了测试目的，将所有服务安装在一台 Linux 服务器上是可行的，但在真实的生产环境中，这些服务通常会分布到多台服务器和多个地点，以实现系统和地点的冗余。为了方便本次实验，你将在单台 Fedora 服务器 `f38s1` 上安装多个 IP 服务。

### 扩展你的知识：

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
| ① | 你可能尚未在 `f38s1` 上安装 `vsftpd`，但作为验证，请运行 `vsftpd –version` 命令检查你的 Fedora 服务器上是否已安装 `vsftpd`。`[jdoe@f38s1 ~]$` `vsftpd -version` `-bash: vsftpd: command not found` |
| ② | 正如预期，该应用程序未存在于服务器上，因此你必须使用 `sudo dnf install vsftpd` 命令进行安装。`[jdoe@f38s1 ~]$` `sudo dnf install vsftpd` `# 如果提示，请输入你的 sudo 密码` `Last metadata expiration check: 1:25:28 ago on Mon 25 Sep 2023 21:33:00.` `[...为简洁起见省略]` `[jdoe@f38s1 ~]$` `vsftpd -version` `vsftpd: version 3.0.5` |
| ③ | 与 Nginx 的情况类似，`vsftpd` 服务不会自动启动。为确保服务在系统启动时启动，请执行 `systemctl enable vsftpd`，使用 `systemctl start vsftpd` 命令启动服务，然后使用 `systemctl status vsftpd` 验证服务状态。`[jdoe@f38s1 ~]$` `sudo systemctl enable vsftpd` `# 如果提示，请输入你的 sudo 密码` `Created symlink /etc/systemd/system/multi-user.target.wants/vsftpd.service → /usr/lib/systemd/system/vsftpd.service.` `[jdoe@f38s1 ~]$` `sudo systemctl start vsftpd` `# 你已在上一步提供了 sudo 密码。` `[jdoe@f38s1 ~]$` `sudo systemctl status vsftpd` `● vsftpd.service - Vsftpd ftp daemon` `Loaded: loaded (/usr/lib/systemd/system/vsftpd.service; enabled; preset: disabled)` |
|   | `Drop-In: /usr/lib/systemd/system/service.d` `└─10-timeout-abort.conf` `Active: active (running) since Mon 2023-09-25 23:03:07 AEST; 3s ago` `Process: 2998 ExecStart=/usr/sbin/vsftpd /etc/vsftpd/vsftpd.conf (code=exited, status=0/SUCCESS)` `[...为简洁起见省略]` `Use 'Ctrl+C' to exit from the vsftpd status file.` |
| ④ | 要为你的实验使用 FTP，需要更新 `vsftpd.conf` 文件中的几行配置。在 vi 或 nano 文本编辑器中打开 `vsftpd.conf` 文件，检查现有配置，并修改配置。`[jdoe@f38s1 ~]$` `sudo nano /etc/vsftpd/vsftpd.conf` `以下配置应已默认就绪，但如果不同，请按如下方式设置：` `anonymous_enable=` `NO` `# 检查该值` `local_enable=` `YES` `# 检查该值` `write_enable=` `YES` `# 检查该值` 要使用 `user_list` 控制对 FTP 服务器的访问，请在最后一行之后添加以下行：`userlist_enable=YES # 第 127 行，最后一行` `userlist_file=/etc/vsftpd/user_list` `# 添加此行` `userlist_deny=NO` `# 添加` 要授予你的用户对其主目录的可写访问权限，请使用此项：`allow_writeable_chroot=YES` `# 添加` 此外，`vsftpd` 可以使用任何端口范围进行被动 FTP 连接。最佳实践是指定端口范围，以便完全控制所使用的端口号。将以下配置追加到 `vsftpd.conf` 文件末尾并保存文件：`pasv_enable=YES` `# 添加` `pasv_min_port=40000` `# 添加` `pasv_max_port=41000` `# 添加` |
|   | 要更改文件上传和下载的位置，请更新 `local_root` 配置。在此示例中，`$USER` 将获取你的用户 ID，并从 `/home/jdoe/ftp` 目录打开 FTP 会话。`user_sub_token=$USER` `# 添加` `local_root=/home/$USER/ftp` `# 添加` 将所有行追加到 `/etc/vsftpd/vsftpd.conf` 文件末尾后，它应类似于图 8-4 中的第 127 至 135 行。![](img/492721_2_En_8_Fig4_HTML.jpg)一组代码的截图。包含用户列表文件、用户列表拒绝、允许可写、p a s v 启用、p a s v 最小端口、p a s v 最大端口、用户子令牌和本地根目录的配置被高亮显示在一个矩形内。图 8-4 在 f38s1 上配置 FTP 服务器 |

### 任务 5：保存文件并创建 FTP 目录

在进入任务 5 之前，还有一步——保存文件并注意最后一行：`local_root = /home/$USER/ftp`。确保你创建了一个名为 `ftp` 的本地文件夹用于 FTP 访问。你将使用一个标准用户登录 FTP 服务器。在我的示例中，目录名为 `/home/jdoe/ftp`。

```
[jdoe@f38s1 ~]$ pwd
/home/jdoe
[jdoe@f38s1 ~]$ mkdir ftp
```

### 任务 6：修改用户列表文件

使用 `vi` 或 `nano` 编辑器修改 FTP 服务器配置文件，授予所有用户访问权限。接下来，将你的用户 ID 追加到位于 `/etc/vsftpd/` 的 `user_list` 文件中。添加用户名后，记得保存文件。

```
[jdoe@f38s1 ~]$ sudo nano /etc/vsftpd/user_list
# vsftpd userlist
[...为简洁起见省略]
games
nobody
jdoe # 追加你的用户名
```

### 任务 7：配置防火墙

接下来，使用 `firewall-cmd` 命令配置防火墙以允许 FTP 和被动端口。要授予对 FTP 端口 20 和 21 的访问权限并启用 40000 到 41000 的被动 TCP 端口范围，请执行以下命令：

```
[jdoe@f38s1 ~]$ sudo firewall-cmd --add-service=ftp --permanent
# 或者
[jdoe@f38s1 ~]$ sudo firewall-cmd --permanent --add-port=20-21/tcp
# 如果提示，请输入你的 sudo 密码
success
[jdoe@f38s1 ~]$ sudo firewall-cmd --permanent --add-port=40000-41000/tcp
success
[jdoe@f38s1 ~]$ sudo setsebool -P ftpd_full_access on
[jdoe@f38s1 ~]$ sudo firewall-cmd --reload
success
```

请注意，FTP 使用 TCP 端口 20 和 21。端口 21 处理控制和协商，而端口 20 管理实际的数据传输。这些端口确保 FTP 客户端和服务器之间的可靠通信。

### 任务 8：启用服务与故障排除

确保你发出 `systemctl enable vsftpd` 命令以启用 `vsftpd` 在系统启动时自动启动。以下是用于维护服务的一些基本 FTP 故障排除命令：

```
[jdoe@f38s1 ~]$ sudo systemctl enable vsftpd.service
[jdoe@f38s1 ~]$ sudo systemctl start vsftpd.service
[jdoe@f38s1 ~]$ sudo systemctl restart vsftpd.service
[jdoe@f38s1 ~]$ sudo systemctl stop vsftpd.service
[jdoe@f38s1 ~]$ sudo systemctl status vsftpd.service
```

除了这些命令，你还可以使用 `netstat` 检查 FTP 服务的状态。这些 `netstat` 命令有助于验证 FTP 服务的平稳运行。

```
[jdoe@f38s1 ~]$ sudo netstat -ap | grep ftp
[jdoe@f38s1 ~]$ sudo netstat -tupan | grep 21
[jdoe@f38s1 ~]$ sudo netstat -na | grep tcp6
[jdoe@f38s1 ~]$ sudo netstat -tuln | grep 21
tcp6       0      0 :::21                   :::*                LISTEN
```

不要对 `tcp6` 感到惊慌，这表明 FTP 服务器正在监听 IPv6 地址上的端口 21 的传入连接。这完全正常，表明你的系统能够处理 FTP 的 IPv4 和 IPv6 连接。

### 任务 9：从另一台服务器测试 FTP

登录到你的 Ubuntu 服务器 `u22s1`（IP 地址为 `192.168.127.20`），并使用三种方法从另一台 Linux 服务器测试 FTP 服务器的功能：`nc` (Netcat)、`telnet` 和 `ftp`。如果你的 FTP 服务器工作正常，你应该会看到类似此处所示的结果：

```
jdoe@u22s1:~$ nc -vz 192.168.127.10 21
Connection to 192.168.127.10 21 port [tcp/ftp] succeeded!
jdoe@u22s1:~$ telnet 192.168.127.10 21
Trying 192.168.127.10...
Connected to 192.168.127.10.
Escape character is '^]'.
220 (vsFTPd 3.0.5)
quit # 或按 'Ctrl+]'
221 Goodbye.
Connection closed by foreign host.
jdoe@u22s1:~$ ftp 192.168.127.10
Connected to 192.168.127.10.
220 (vsFTPd 3.0.5)
Name (192.168.127.10:jdoe): jdoe
331 Please specify the password.
Password: ********************
230 Login successful.
Remote system type is UNIX.
Using binary mode to transfer files.
ftp> quit # 或按 'Ctrl + Z'
221 Goodbye.
```

如果你想了解更多关于在 Cisco 设备上安装和测试 FTP 服务器的信息，请访问我的博客：[https://italchemy.wordpress.com/2021/12/06/installing-ftp-server-on-centos-red-hat-fedora-ec2-linux-the-complete-guide/](https://italchemy.wordpress.com/2021/12/06/installing-ftp-server-on-centos-red-hat-fedora-ec2-linux-the-complete-guide/)

### 任务 10：（可选）使用 Windows 客户端连接

你可以在 Windows 主机 PC 上下载 WinSCP 或 FileZilla FTP 客户端，并通过端口 21 建立到你的 FTP 服务器的连接。此示例在图 8-5 和 8-6 中说明了 WinSCP 的使用。

![img/492721_2_En_8_Fig5_HTML.jpg](img/492721_2_En_8_Fig5_HTML.jpg)
图 8-5 WinSCP，连接到 Fedora FTP 服务器

你可以通过访问以下网址免费下载 WinSCP 或 FileZilla 客户端：
- WinSCP：[https://winscp.net/eng/download.php](https://winscp.net/eng/download.php)
- FileZilla：[https://filezilla-project.org/download.php?platform=win64](https://filezilla-project.org/download.php?platform=win64)

从你的 Windows 主机 PC 拖拽一个测试文件并将其放入你的新 FTP 服务器，如图 8-6 所示。

![img/492721_2_En_8_Fig6_HTML.jpg](img/492721_2_En_8_Fig6_HTML.jpg)
图 8-6 WinSCP，已连接到 Fedora FTP 服务器

恭喜您，已成功设置并测试了 FTP 服务器登录。现在，您可以在实验室中利用此服务器实现无缝的文件共享应用，无论是用于在网络设备间上传 IOS 或配置文件，还是用于保护重要的路由器和交换机配置。

### 提示：正在查找文件？

使用 `find` 命令来确定包含文件或目录名称的目录或文件位置。在以下示例中，您将查找 `pub` 目录，该目录通常位于 `./var/ftp/` 目录下的 ftp 默认目录中。

```
[jdoe@f38s1 /]$ cd /
[jdoe@f38s1 /]$ pwd
/
```


`[jdoe@f38s1 /]$` `sudo find . -name "pub"` `# 如果提示，请输入您的 sudo 密码`

`./var/ftp/pub`

### 安装 SFTP 服务器

安全文件传输协议（SFTP）是一种通过网络共享文件的安全方法。SFTP 与 FTP 之间的关键区别在于，通过网络传输的数据是加密的还是未加密的。SFTP 默认使用 TCP/UDP 端口 22 作为其默认端口，在涉及 SFTP 协议的大多数文件传输场景中，均使用 TCP 端口 22。虽然 UDP 端口 22 最初是在 TCP/IP 开发过程中应开发者的要求引入的，但并未完全实现。因此，可以准确地说，SFTP 主要使用 TCP 端口 22。

`vsftpd` 服务器最初被配置为 FTP 服务器，但它也支持 SFTP。由于您已安装了 `vsftpd` 3.0.5 版本，您可以将其配置为与 FTP 服务器并存的 SFTP 服务器。请按照以下步骤配置您的新 SFTP 服务器。

| # | 任务 |
| --- | --- |
| ① | 首先，使用 SSH 客户端 PuTTY 以 root 用户身份登录 Fedora VM。你无需为 SFTP 安装任何新软件，但需要先创建一个专用的 SFTP 用户账户。使用 `adduser` 和 `passwd` 命令创建一个专门用于 SFTP 文件传输的新用户账户；本例中创建的用户名为 `sftpuser`。`[jdoe@f38s1 ~]$` `sudo adduser sftpuser` `# 如果提示，请输入你的 sudo 密码` `[jdoe@f38s1 ~]$` `sudo passwd sftpuser` `正在更改用户 sftpuser 的密码。` `新密码：` ******************** `重新输入新密码：` ******************** `passwd：所有身份验证令牌已成功更新。` 快速提示：如果你想删除然后重新创建用户，可以使用 `userdel` 命令。要删除用户的主目录和邮件池，请包含 `-r` 选项。`[jdoe@f38s1 ~]$` `sudo userdel -r sftpuser` |
| ② | 在 `/var/` 目录下创建一个名为 `sftp` 的目录，并在此 `sftp` 目录中创建另一个名为 `sftpdata` 的子目录，用于存储和共享文件。此处提供的目录名 `sftpdata` 仅作为示例。通常，文件共享目录会建立在 `/var` 目录下，本例中遵循相同的约定。以下是创建这些目录的命令：`[jdoe@f38s1 ~]$` `sudo mkdir -p /var/sftp/sftpdata` `# '-p' 选项会创建必要的父目录` |
| ③ | 更改 `sftp` 目录的所有权，授予 `sftpuser` 修改 `/var/sftp` 中内容的能力。将 `/var/sftp/` 目录的所有权分配给 root 用户。将权限更改为 `755`，允许 `sftpuser` 修改目录和文件。此外，将 `sftpuser` 指定为 `/var/sftp/sftpdata` 目录的所有者。`[jdoe@f38s1 ~]$` `sudo chown root:root /var/sftp` `# 如果提示，请输入你的 sudo 密码` `[jdoe@f38s1 ~]$` `sudo chmod 755 /var/sftp` `[jdoe@f38s1 ~]$` `sudo chown sftpuser:sftpuser /var/sftp/sftpdata` |
| ④ | 要限制 SSH 访问仅限于 `/var/sftp/sftpdata` 目录，你需要修改位于 `/etc/ssh/` 目录下的 `sshd_config` 文件。打开 `sshd_config` 文件并添加或修改以下配置设置。复制提供的内容并将其附加到配置文件的末尾，然后保存更改。`[jdoe@f38s1 ~]$` `sudo nano /etc/ssh/sshd_config` # 将第 133 到 140 行附加到文件末尾，如图 8-7 所示。![](img/492721_2_En_8_Fig7_HTML.jpg) 程序代码截图。它突出显示了匹配用户、强制命令、密码认证、chroot 目录、允许隧道、允许代理转发和允许 TCP 转发的配置。图 8-7 修改 `/etc/ssh/sshd_config` 文件以限制 SSH 访问 |
| ⑤ | 重启 `sshd` 服务以应用之前所做的更改。`[jdoe@f38s1 ~]$` `sudo systemctl restart sshd` |
| ⑥ | 如果你尝试使用 `sftpuser` 账户通过 SSH 登录 Fedora 服务器，连接将被拒绝并终止。尽管 SSH 和 SFTP 使用相同的连接端口，但 `sftpuser` 账户仅专用于 SFTP 连接，不能用于 SSH 连接。你可以从同一台服务器或另一台 Linux 服务器上进行此测试。请随意尝试。`[jdoe@f38s1 ~]$` `ssh sftpuser@192.168.127.10` `主机 '192.168.127.10 (192.168.127.10)' 的真实性无法建立。` `ED25519 密钥指纹是 SHA256:gSB2Nu/vnEdfkwh0aV9P+WVXwSB49TLTO1+pWgzEz2k。` `此密钥不被任何其他名称所知。` `你确定要继续连接吗 (yes/no/[fingerprint])？` **yes** `警告：已将 '192.168.127.10' (ED25519) 永久添加到已知主机列表。` `sftpuser@192.168.127.10 的密码：` ******************** `此服务仅允许 sftp 连接。` `与 192.168.127.10 的连接已关闭。` |
| ⑦ | 这次，尝试从 `u22s1` 服务器使用 `sftp` 命令连接到 SFTP 服务器。输入密码登录，然后使用 Ctrl+Z 断开与 SFTP 服务器的连接。`jdoe@u22s1:~$` `sftp sftpuser@192.168.127.10` `主机 '192.168.127.10 (192.168.127.10)' 的真实性无法建立。` `ED25519 密钥指纹是 SHA256:gSB2Nu/vnEdfkwh0aV9P+WVXwSB49TLTO1+pWgzEz2k。` `此密钥不被任何其他名称所知。` `你确定要继续连接吗 (yes/no/[fingerprint])？` **yes** `警告：已将 '192.168.127.10' (ED25519) 永久添加到已知主机列表。` `sftpuser@192.168.127.10 的密码：` ******************** `已连接到 192.168.127.10。` `sftp># 按 Ctrl+Z 断开与 sftp 服务器的连接。` |
| ⑧ | 现在，返回 `f38s1` 服务器，使用以下 `netstat` 命令确认端口 22 和 `sshd` 正常运行。请注意，你的输出可能与这里显示的不同。`[root@centos8s1 ~]#` `sudo netstat -na &#124; grep tcp6` *[...为简洁起见省略]* `[root@centos8s1 ~]#` `sudo netstat -ap &#124; grep sshd` *[...为简洁起见省略]* `[root@centos8s1 ~]#` `sudo netstat -tupan &#124; grep 22` `tcp    0  0 0.0.0.0:22      0.0.0.0:*   LISTEN      1728/sshd: /usr/sbi` `tcp    0  0 192.168.127.10:22    192.168.127.10:33410    ESTABLISHED 1762/sshd: sftpuser` `tcp    0  0 192.168.127.10:22     192.168.127.1:51651    ESTABLISHED 1147/sshd: jdoe pr` `tcp    0  0 192.168.127.10:33410  192.168.127.10:22      ESTABLISHED 1761/ssh` `tcp    0  0 192.168.127.10:22     192.168.127.20:50532   ESTABLISHED 1782/sshd: sftpuser` `tcp6   0  0 :::22              :::*     LISTEN      1728/sshd: /usr/sbi` |


| ⑨ | 最后，确认你的 SFTP 服务器运行正常。你可以使用 Windows 应用程序，如 FileZilla（或 WinSCP）。输入用户 ID `sftpuser` 和你的密码，然后连接到端口 22。要建立与 SFTP 服务器的连接，请参考图 8-8 并使用快速连接按钮。连接后，通过拖放测试文件进行测试，如图 8-9 所示，以评估端到端功能。

![img/492721_2_En_8_Fig8_HTML.jpg](img/492721_2_En_8_Fig8_HTML.jpg)
FileZilla 页面截图。它包括主机地址、用户名、密码、端口和一个高亮显示的快速连接选项卡。
图 8-8 FileZilla 客户端，SFTP 连接示例

![img/492721_2_En_8_Fig9_HTML.jpg](img/492721_2_En_8_Fig9_HTML.jpg)
FileZilla 页面截图。它包括主机地址、用户名、密码、端口和一个高亮显示的快速连接按钮。它显示了包含多个文件名、文件大小、文件类型和最后修改文件的排队文件。
图 8-9 FileZilla SFTP 文件传输示例 |

现在，你的 Fedora 服务器正在托管 SFTP 服务，以便在实验室网络内实现安全的文件共享。只要条件允许，在两台设备之间进行安全文件传输时，SFTP 应优先于 FTP 或 TFTP。然而，一些较旧的设备可能仅支持 FTP 或 TFTP，因此强烈建议你熟悉每种文件共享方法的配置。虽然可以使用基于 Windows 的 FTP、SFTP 或 TFTP 服务器，但要迈向网络自动化，你需要在新的 Linux 服务器上安装、配置并搭建这些服务器。接下来，你将学习如何安装和配置 TFTP 服务器。

### 提示

**打印 Linux 服务器上配置的所有用户名**

此命令会显示来自 `/etc/passwd` 文件的用户名列表，包括系统账户和用户账户：

```
[jdoe@f38s1 ~]$ awk -F ':' '{print $ 1}' /etc/passwd
```

*[…为简洁起见省略]*

```
jdoe
avahi
rtkit
pipewire
colord
geoclue
nginx
sftpuser
```

`awk` 是一款功能多样的 Linux 文本处理工具，用于提取、操作和报告数据，并支持自定义操作。其名称源自其作者姓名的首字母：阿尔弗雷德·**A**ho、彼得·**W**einberger 和布莱恩·**K**ernighan。

### 安装 TFTP 服务器

简单文件传输协议（TFTP）默认使用 UDP 端口 69 作为通信通道。由于其轻量级的特性，TFTP 在文件传输中常被用于替代 FTP 或 SFTP。它通常用于在内部网络中共享 Cisco IOS 或 NX-OS 镜像及配置文件。然而，TFTP 使用明文通信，缺乏 FTP 或 SFTP 的可靠性和安全性。

在实际生产环境中，FTP、SFTP 和 TFTP 服务通常运行在不同的服务器上。在你的实验室环境中，为了方便和演示，你将所有三项服务整合到一台服务器上。在 Fedora 上安装 TFTP 的过程与安装 `vsftpd` 类似。现在，让我们继续为实验室使用搭建 TFTP 服务器。**亲手搭建实验室环境的每一个组件都是一次宝贵的学习经历，且价值无可估量。**

| # | 任务 |
| --- | --- |
| ① | 首先，使用 `jdoe` 账户登录 `f38s1`，并通过 PuTTY 使用 SSH 连接到服务器。成功登录后，执行 `sudo systemctl status firewalld` 命令验证防火墙状态。

```
[jdoe@f38s1 ~]$ sudo systemctl status firewalld
# 如果提示，请输入你的 sudo 密码
● firewalld.service - firewalld - 动态防火墙守护进程
     Loaded: loaded (/usr/lib/systemd/system/firewalld.service; enabled; preset: enabled)
     Drop-In: /usr/lib/systemd/system/service.d
             └─10-timeout-abort.conf
     Active: active (running) since Thu 2023-09-28 19:25:39 AEST; 12h ago
       Docs: man:firewalld(1)
   Main PID: 735 (firewalld)
```

*[...为简洁起见省略]* |

| ② | 检查当前区域配置，然后使用以下命令修改服务器的防火墙设置，以允许 TFTP 流量与你的服务器通信：

```
[jdoe@f38s1 ~]$ sudo firewall-cmd --zone=public --list-all
# 检查区域配置
public
  target: default
```

*[...为简洁起见省略]*

```
  sources:
  services: dhcpv6-client mdns ssh
  ports:
```

*[...为简洁起见省略]*

```
[jdoe@f38s1 ~]$ sudo firewall-cmd --permanent --zone=public --add-service=tftp
success
[jdoe@f38s1 ~]$ sudo firewall-cmd --reload
# 运行防火墙重载命令
success
[jdoe@f38s1 ~]$ sudo firewall-cmd --zone=public --list-all
public
  target: default
```

*[...为简洁起见省略]*

```
  sources:
  services: dhcpv6-client mdns ssh tftp
  ports:
```

*[...为简洁起见省略]* |

| ③ | 使用 `sudo dnf install` 命令安装 `tftp-server`、`xinetd` 服务守护进程以及 `tftp` 客户端软件包。执行以下一组命令以在你的 Fedora 服务器上完成安装：

```
[jdoe@f38s1 ~]$ sudo dnf install tftp-server tftp -y
# 如果提示，请输入你的 sudo 密码
Last metadata expiration check: 0:12:16 ago on Fri 29 Sep 2023 08:31:00.
```

*[...为简洁起见省略]* |

| ④ | 此安装会在 `/usr/lib/systemd/system/` 目录下创建 `tftp.service` 和 `tftp.socket` 文件。你需要复制这两个文件，并在 `/etc/systemd/system` 目录下重命名它们。换句话说，将这两个文件从 `lib` 目录复制到 `system` 目录。首先，复制 `tftp-socket` 文件并将其重命名为 `tftp-server.socket`。

```
[jdoe@f38s1 ~]$ sudo cp /usr/lib/systemd/system/tftp.socket /etc/systemd/system/tftp-server.socket
```

接下来，复制 `tftp.service` 文件并将其重命名为 `tftp-server.service`。你需要修改 TFTP 服务设置，如下所示：

```
[jdoe@f38s1 ~]$ sudo cp /usr/lib/systemd/system/tftp.service /etc/systemd/system/tftp-server.service
[jdoe@f38s1 ~]$ sudo nano /etc/systemd/system/tftp-server.service
[jdoe@f38s1 ~]$ sudo cat /etc/systemd/system/tftp-server.service
[Unit]
Description=Tftp Server
#Requires=tftp.socket # 添加 '#' 以禁用此行，并添加下一行
Requires=tftp-server.socket # 告知 systemd TFTP 服务依赖于 'tftp-server.socket'
Documentation=man:in.tftpd
```


|   | `[Service]`
`#ExecStart=/usr/sbin/in.tftpd -s /var/lib/tftpboot # 添加 '#' 以禁用此行，并添加下一行`
`ExecStart=/usr/sbin/in.tftpd -c -p -s /var/lib/tftpboot` `# '-c' 选项允许创建新文件，'-p' 选项用于额外的文件权限控制，'-s' 选项有助于兼容性和安全性。`
`StandardInput=socket`
`[Install]`
`#Also=tftp.socket # 添加 '#' 以禁用此行，并添加下一行`
`WantedBy=multi-user.target` `# 告知 systemd 启用多用户模式并启动 TFTP 服务`
`Also=tftp-server.socket` `# 告知 systemd 当 'tftp-server.socket' 启动时，启动 TFTP 服务器服务`
请注意，在 `[Service]` 下，它指定了文件传输的默认上传或下载位置为 `/var/lib/tftpboot`。完成修改后，保存文件以继续执行下一个任务。 |

| ⑤ | 让我们重新加载 systemd 守护进程，然后启用并检查 TFTP 服务器。一切似乎运行正常，现在让我们更改 TFTP 共享目录的权限以允许上传和下载。
`[jdoe@f38s1 ~]$` `sudo systemctl daemon-reload` `# 如果提示，请输入你的 sudo 密码`
`[jdoe@f38s1 ~]$` `sudo systemctl enable --now tftp-server`
`Created symlink /etc/systemd/system/multi-user.target.wants/tftp-server.service → /etc/systemd/system/tftp-server.service.`
`Created symlink /etc/systemd/system/sockets.target.wants/tftp-server.socket → /etc/systemd/system/tftp-server.socket.`
`[jdoe@f38s1 ~]$ sudo systemctl status  tftp-server`
`∙ tftp-server.service - Tftp Server`
`Loaded: loaded (/etc/systemd/system/tftp-server.service; enabled; preset: disabled)`
`Drop-In: /usr/lib/systemd/system/service.d`
`└─10-timeout-abort.conf`
`Active: active (running) since Fri 2023-09-29 09:16:27 AEST; 11s ago`
`TriggeredBy: ∙ tftp-server.socket`
`Docs: man:in.tftpd`
`Main PID: 2290 (in.tftpd)`
`Tasks: 1 (limit: 4632)`
`Memory: 180.0K`
`CPU: 4ms`
`CGroup: /system.slice/tftp-server.service`
`└─2290 /usr/sbin/in.tftpd -c -p -s /var/lib/tftpboot`
`Sep 29 09:16:27 f38s1.pynetauto.com systemd[1]: Started tftp-server.service - Tftp Server.` |

| ⑥ | 谨慎使用以下更改模式命令，因为 TFTP 不安全。仅在安全且已知的网络中修改权限。更改 `tftpdir` 目录的权限，以便 `tftp` 系统账户拥有该目录的权限。为了提供一定的自由度，你将使用 `chmod 777` 修改目录。
`[jdoe@f38s1 ~]$` `sudo chmod 777 /var/lib/tftpboot`
然后创建一个名为 `server_file01.txt` 的测试文件，以便你可以测试从客户端机器下载。
`[jdoe@f38s1 ~]$` `cat > /var/lib/tftpboot/f38s1_file06.txt` `# 创建一个服务器端文件供客户端下载`
`This is a server file 06 from f38s1.`
`^C # 使用 CTRL+C 或 CTRL+Z 退出`
`[jdoe@f38s1 ~]$` `ls -lh /var/lib/tftpboot/`
`total 4.0K`
`-rw-r--r--. 1 jdoe jdoe 37 Sep 30 10:06 f38s1_file06.txt` |

| ⑦ | 前往 `u22s1` 并安装 `tftp` 客户端。这将允许你连接到你的 `tftp` 服务器。
`jdoe@u22s1:~$` `sudo apt install tftp -y`
`[...为简洁起见省略]` |

| ⑧ | 在 `u22s1` 虚拟机上，创建一个名为 `ch08` 的新工作文件夹，并将目录切换至该文件夹。要从 IP 地址为 192.168.127.10 的 TFTP 服务器下载文件，请先与 TFTP 服务器建立连接，然后执行 `get`（下载）命令。此命令的格式为 `get 远程文件名 本地文件名`。如果你未指定 `本地文件名`，文件将保留 `远程文件名`。
`jdoe@u22s1:~$` `mkdir ch08 && cd ch08`
`jdoe@u22s1:~/ch08$` `tftp 192.168.127.10` `# 连接到 TFTP 服务器`
`tftp>` `get f38s1_file06.txt server_file06.txt` `# 下载远程文件并重命名为 server_file06.txt`
`Received 38 bytes in 0.1 seconds` |

|   | `tftp>` `quit` `# 退出或使用 CTRL+Z 退出`
`jdoe@u22s1:~/ch08$` `ls`
`server_file06.txt`
`jdoe@u22s1:~/ch08$` `cat server_file06.txt`
`This is a server file 06 from f38s1.` |

| ⑨ | 继续在 `u22s1` 上操作，如果你想将本地文件上传到 TFTP 服务器（192.168.127.10），首先创建一个名为 `u22s1_file08.txt` 的本地文件。接着，重新与 TFTP 服务器建立连接，然后执行 `put`（上传）命令。此命令的格式为 `put 本地文件名 远程文件名`。如果你未指定 `远程文件名`，文件将保留 `本地文件名`。
`jdoe@u22s1:~/ch08$` `cat > u22s1_file09.txt`
`This is a client file 9 from u22s1.`
`^C # 使用 CTRL+C 或 CTRL+Z 退出`
`jdoe@u22s1:~/ch08$` `ls`
`server_file06.txt  u22s1_file09.txt`
`jdoe@u22s1:~$` `tftp 192.168.127.10`
`tftp>` `put u22s1_file09.txt` `# 将客户端文件上传到服务器，保留相同的文件名`
`Sent 37 bytes in 0.0 seconds`
`tftp>` `quit` `# 退出或使用 CTRL+Z 退出` |

| ⑩ | 为了验证 `f38s1` 上的文件上传，执行 `ls` 和 `cat` 命令。
`[jdoe@f38s1 ~]$` `ls -lh /var/lib/tftpboot/`
`total 8.0K`
`-rw-r--r--. 1 jdoe   jdoe   37 Sep 30 10:06 f38s1_file06.txt`
`-rw-r--r--. 1 nobody nobody 36 Sep 30 10:28 u22s1_file09.txt`
`[jdoe@f38s1 ~]$` `cat /var/lib/tftpboot/u22s1_file09.txt`
`This is a client file 9 from u22s1.` |

您已成功在 Fedora 服务器上安装 TFTP，并验证了服务器（`f38s1`）与客户端（`u22s1`）之间的 TFTP 操作。至此，FTP、SFTP 和 TFTP 均已配置完毕，其功能也已确认。接下来，您将立即在 Fedora 上安装时间服务（NTP 服务器）软件。这些服务器在您实验室或工作环境中测试各种场景时将极具价值。此设置的优势在于，您已自行配置这些 IP 服务，从而对其运作方式有了深入理解。

提示

**在 Fedora 虚拟机上使用 net-tool 验证 TFTP 功能**


您可以通过 `net-tools` 命令验证 TFTP 是否正常运行。如果您的 Fedora 虚拟机无法识别 `netstat` 命令，可以使用 `dnf install net-tools -y` 进行安装，然后执行以下一组命令来检查与 TFTP 相关的端口操作：

```
netstat -na | grep udp6
netstat -lu
netstat -ap | grep tftp
netstat -tupan
netstat -tupan | grep 69
```

### 安装 NTP 服务器

网络时间协议（NTP）用于同步企业设备（如服务器、防火墙、路由器和交换机）上的时间。NTP 服务使用 UDP 端口 123，并且是一种 IP 网络服务，必须在企业网络中运行以保持时间精确。运行在同一网段或时区的设备需要保持一致的时间，而 NTP 服务器可以向其他设备提供此服务。如果网络中的数百或数千台联网设备都按其硬件时钟时间运行，那么日志和系统文件将不会有统一的时间戳。NTP 服务器作为一种时间辅助工具，帮助网络设备统一到一个参考时间。

扩展知识：

#### 硬件时钟与系统时间

在计算领域，系统中同时存在两种不同的时间：硬件时钟和系统时间。

**硬件时钟**，也称为 BIOS 时钟或实时时钟（RTC），位于计算机的 BIOS 或主板中，尤其是在物理服务器上。其主要功能是持续追踪时间，不受系统重启或电源循环的影响。虽然它扮演着这一关键角色，但通常被认为不如由操作系统管理的系统时间精确。

相比之下，**系统时间**在计算机运行期间由操作系统精心管理。它包含当前时间和日期，在帮助操作系统和应用程序进行事件追踪、任务调度以及为文件和日志提供准确时间戳方面发挥着关键作用。为了获得更高的精度和同步性，系统时间通常依赖外部 NTP 服务器来确保其准确性，使其成为各种操作的关键组件。此外，它还能根据配置的时区自动调整夏令时。

硬件时钟与系统时间之间的这种和谐互动是计算机无缝运行的基础，确保了精确的计时和事件追踪。

接下来，我们将在 Fedora 服务器上进行 NTP 服务器配置，并进行快速测试以确认。在 Fedora 上，`chrony` 守护进程同时提供 NTP 服务器和 NTP 客户端服务。虽然也可以安装并使用 `ntpq` 作为 `chrony` 的替代方案，但您会注意到 `chrony` 已在您的 Fedora 服务器上运行。因此，您将在以下示例中使用此 NTP 应用程序。

| # | 任务 |
| --- | --- |
| ① | 首先，使用 SSH 客户端登录到 Fedora 虚拟机 `f38s1`。登录后，检查服务器的硬件时钟（BIOS 时间）和系统时间（时间和时区）。如果任何信息不正确，请按照以下说明正确设置您的时钟和时区：`[jdoe@f38s1 ~]$` `sudo clock` `# 查看硬件时钟（又称 BIOS 时钟） # 如果提示，请输入您的 sudo 密码` `2023-09-30 12:40:43.990554+10:00` `[jdoe@f38s1 ~]$` `date` `# 查看操作系统上的日期和时间设置` `Sat 30 Sep 2023 12:41:07 AEST` `[jdoe@f38s1 ~]$` `timedatectl` `# 查看操作系统上的日期、时间和时区设置` `Local time: Sat 2023-09-30 12:42:12 AEST` `Universal time: Sat 2023-09-30 02:42:12 UTC` `RTC time: Sat 2023-09-30 02:42:12` `Time zone: Australia/Sydney (AEST, +1000)` `System clock synchronized: yes` `NTP service: active` `RTC in local TZ: no` `[jdoe@f38s1 ~]$ #` `timedatectl list-timezones` `# 显示并定位您的时区` *[...为简洁起见省略]* `[jdoe@f38s1 ~]$` `timedatectl set-timezone Australia/Sydney` `# 将时区设置为 Australia/Sydney` `[jdoe@f38s1 ~]$` `date` `# 检查时间、日期和时区` `Sat 30 Sep 2023 12:43:52 AEST` 注意，如果您想将硬件时钟与系统时间同步，可以使用 `sudo timedatectl set-local-rtc 1`，但这可能会在时区更改和夏令时调整时导致各种问题。因此，最佳做法是保持默认设置，即不同步。 |
| ② | 接下来运行以下 `systemctl` 命令，检查 `chronyd` 是否已安装并处于活动状态。`[jdoe@f38s1 ~]$` `sudo systemctl list-units --type=service` `# 如果提示，请输入您的 sudo 密码` *[...为简洁起见省略]* `auditd.service loaded active running Security Auditing Service` `avahi-daemon.service loaded active running Avahi mDNS/DNS-SD Stack` `chronyd.service loaded active running NTP client/server` `crond.service loaded active running Command Scheduler` `dbus-broker.service loaded active running D-Bus System Message Bus` `dracut-shutdown.service loaded active exited Restore /run/initramfs on shutdown` `firewalld.service loaded active running firewalld - dynamic firewall daemon` *[...为简洁起见省略]* 如果 `chronyd` 尚未安装，请使用 `dnf install` 命令安装 NTP 服务器和客户端。`[jdoe@f38s1 ~]$` `sudo dnf install chrony` |
| ③ | 要使 `chronyd` 在启动时运行，请通过输入 `systemctl enable chronyd` 启用 `chrony` 服务。`[jdoe@f38s1 ~]$` `sudo systemctl enable chronyd` `# 如果提示，请输入您的 sudo 密码` `[jdoe@f38s1 ~]$` `sudo systemctl status chronyd` `∙ chronyd.service - NTP client/server` `Loaded: loaded (/usr/lib/systemd/system/chronyd.service; enabled; preset: enabled)` `Drop-In: /usr/lib/systemd/system/service.d` `└─10-timeout-abort.conf` `Active: active (running) since Thu 2023-09-28 19:25:35 AEST; 1 day 17h ago` `Docs: man:chronyd(8)` `man:chrony.conf(5)` `Main PID: 718 (chronyd)` `Tasks: 1 (limit: 4632)` *[...为简洁起见省略]* |

### ④ 配置 `chronyd` 与 NTP 服务器同步

现在配置 `chronyd` 以与您所在地区的 NTP 服务器同步。首先，访问 [`https://www.ntppool.org/en/`](https://www.ntppool.org/en/) 并找到离您最近的 NTP 服务器以供使用。在我的情况下，离我最近的可用服务器是 `au.pool.ntp.org` 列表中的 0 到 3 号服务器。您的服务器会不同，因此请访问 `ntppool.org` 来定位您的 NTP 服务器。

```
[jdoe@f38s1 ~]$ sudo nano /etc/chrony.conf
[jdoe@f38s1 ~]$ sudo cat  /etc/chrony.conf
# Use public servers from the pool.ntp.org project.
# Please consider joining the pool (`https://www.pool.ntp.org/join.html`).
#pool 2.fedora.pool.ntp.org iburst # 添加 '#' 以禁用默认的 ntp 池
server 0.au.pool.ntp.org iburst # 添加在 ntppool.org 页面上找到的新池
server 1.au.pool.ntp.org iburst
server 2.au.pool.ntp.org iburst
server 3.au.pool.ntp.org iburst
```

*[...为简洁起见省略]*

```
[jdoe@f38s1 ~]$ sudo systemctl restart chronyd # 重启 chrond.service
[jdoe@f38s1 ~]$ sudo systemctl status chronyd # 检查 chrond.service
```

*[...为简洁起见省略]*

```
[jdoe@f38s1 ~]$ chronyc tracking # 跟踪时间同步
Reference ID    : 6EE87216 (mansfield.id.au)
Stratum         : 3 # "Stratum" 行将指示外部 NTP 服务器的层级。
Ref time (UTC)  : Sat Sep 30 03:53:52 2023
System time     : 0.000000280 seconds slow of NTP time
Last offset     : +0.000321391 seconds
RMS offset      : 0.000321391 seconds
Frequency       : 0.148 ppm fast
Residual freq   : +95.791 ppm
Skew            : 0.124 ppm
Root delay      : 0.024532856 seconds
Root dispersion : 0.005232252 seconds
Update interval : 1.5 seconds
Leap status     : Normal
```

在此输出中，`Stratum` 3 是外部 NTP 服务器的值，这决定了您的服务器（`f38s1`）的层级，意味着 `f38s1` 的 NTP `Stratum` 值为 4（比参考时钟高一级）。

### ⑤ 配置 `chrony.conf` 允许网络通信

重新打开位于 `/etc/chrony/chrony.conf` 的 `chrony.conf` 文件。这次，您将配置它允许您的 NTP 服务器与实验室网络之间的通信。由于服务器运行在 `Stratum` 4，它可以在您的实验室环境中使用。大多数网络设备和服务器会乐意与层级等于或低于 5 的基于 Linux 的 NTP 服务器同步时间。值得注意的是，当使用 Windows 作为 NTP 服务器时，某些网络设备可能会拒绝与基于 Windows 的 NTP 服务同步时间。因此，在规划和设计企业 NTP 架构时，务必查阅供应商的文档。

```
[jdoe@f38s1 ~]$ sudo nano /etc/chrony.conf
```

*[...为简洁起见省略]*

```
# Allow NTP client access from local network.
#allow 192.168.0.0/16
allow 192.168.127.0/24 # 添加此行并保存文件
```

*[...为简洁起见省略]*

### ⑥ 打开防火墙端口

打开防火墙端口以允许网络上的传入 NTP 请求，然后重新加载防火墙设置。

```
[jdoe@f38s1 ~]$ sudo firewall-cmd --permanent --add-service=ntp # 如果提示，请输入您的 sudo 密码
success
[jdoe@f38s1 ~]$ sudo firewall-cmd --reload
success
```

### ⑦ 重启 `chronyd` 守护进程

要应用更改，请重启 `chronyd` 守护进程并验证服务状态以进行进一步确认。

```
[jdoe@f38s1 ~]$ sudo systemctl restart chronyd
[jdoe@f38s1 ~]$ sudo systemctl status chronyd
```

### ⑧ 在 Ubuntu 服务器上配置时区并同步时间

导航到您的 Ubuntu 22 LTS（`u22s1`）服务器，配置时区，安装 `ntpdate`，并使用 `ntpdate 192.168.127.10` 命令与此服务器同步时间。如果您的 NTP 服务器 IP 地址不同，请确保相应地更新 IP 地址。

#### 8-1. 检查并更新时区

使用 `date` 和 `timedatectl` 命令检查时区。然后使用 `timedatectl` 命令更新时区。

```
jdoe@u22s1:~$ date
Sat Sep 30 04:28:13 UTC 2023
jdoe@u22s1:~$ timedatectl
               Local time: Sat 2023-09-30 04:26:19 UTC
           Universal time: Sat 2023-09-30 04:26:19 UTC
                 RTC time: Sat 2023-09-30 04:26:19
                Time zone: Etc/UTC (UTC, +0000)
System clock synchronized: yes
              NTP service: active
          RTC in local TZ: no
jdoe@u22s1:~$ timedatectl list-timezones # 列出所有时区
```

*[...为简洁起见省略]*

```
jdoe@u22s1:~$ sudo timedatectl set-timezone Australia/Sydney # 更新到您的时区
jdoe@u22s1:~$ timedatectl
               Local time: Sat 2023-09-30 14:31:30 AEST
           Universal time: Sat 2023-09-30 04:31:30 UTC
                 RTC time: Sat 2023-09-30 04:31:30
                Time zone: Australia/Sydney (AEST, +1000)
System clock synchronized: yes
              NTP service: active
          RTC in local TZ: no
jdoe@u22s1:~$ date
Sat Sep 30 14:31:53 AEST 2023
jdoe@u22s1:~$ sudo cat /etc/timezone
Australia/Sydney
```

对于好奇的人，您也可以使用以下 `sudo` 命令检查硬件时钟。此命令在 Ubuntu 和 Fedora 服务器上均适用：

```
jdoe@u22s1:~$ sudo hwclock --show
2023-09-30 14:32:04.985838+10:00
```

### 9-1. 在 Ubuntu 客户端上与 NTP 服务器同步时间

要在 Ubuntu 客户端上与 NTP 服务器同步时间，您首先需要安装 `ntpdate`。

```
root@ubuntu20s1:~# sudo apt install ntpdate
# 如果提示，请输入您的 sudo 密码
```

*[...为简洁起见省略]*

### 9-2. 将客户端时间与 NTP 服务器同步

安装 `ntpdate` 后，继续将 `u22s1` 的时间与 `f38s1` 上的 NTP 服务器同步。当 NTP 服务正常运行时，客户端机器将同步其时钟并开始依赖 NTP 服务器进行时间请求。

```
jdoe@u22s1:~$ ntpdate -d 192.168.127.10
30 Sep 14:32:58 ntpdate[5591]: ntpdate 4.2.8p15@1.3728-o Wed Feb 16 17:13:02 UTC 2022 (1)
Looking for host 192.168.127.10 and service ntp
host found : 192.168.127.10
transmit(192.168.127.10)
```

*[...为简洁起见省略]*

```
30 Sep 14:33:04 ntpdate[5591]: adjust time server 192.168.127.10 offset -0.002302 sec
```

### 9-3. 使用 ntpdate 验证服务信息

现在，使用带有 `-q` 和 `-d` 选项的 `ntpdate` 命令来验证服务信息。请密切关注可用的信息。此步骤提供了对 NTP 服务器到客户端通信工作原理的宝贵见解。

```
jdoe@u22s1:~$ sudo ntpdate -q 192.168.127.10
server 192.168.127.10, stratum 4, offset -0.002534, delay 0.02727
30 Sep 14:35:33 ntpdate[5597]: adjust time server 192.168.127.10 offset -0.002534 sec
```

```
jdoe@u22s1:~$ sudo ntpdate -q -d 192.168.127.10
30 Sep 14:37:22 ntpdate[5633]: ntpdate 4.2.8p15@1.3728-o Wed Feb 16 17:13:02 UTC 2022 (1)
Looking for host 192.168.127.10 and service ntp
host found : 192.168.127.10
transmit(192.168.127.10)
receive(192.168.127.10)
server 192.168.127.10, port 123
stratum 4, precision -24, leap 00, trust 000
refid [162.159.200.1], root delay 0.017075, root dispersion 0.002869
reference time:      e8c22382.e3f1341f  Sat, Sep 30 2023 14:33:06.890
originate timestamp: e8c22482.2ad3be72  Sat, Sep 30 2023 14:37:22.167
transmit timestamp:  e8c22482.2b2a3bb1  Sat, Sep 30 2023 14:37:22.168
delay 0.02702, dispersion 0.00000, offset -0.002316
30 Sep 14:37:22 ntpdate[5633]: adjust time server 192.168.127.10 offset -0.002316 sec
```

### 10. 同时执行 date 命令进行验证

如果您使用 SuperPutty 或 SecureCRT，您可以在同时连接到 `f38s1` 和 `u22s1` 服务器时，从命令行同时执行 `date` 命令。同时发出 `date` 命令。`f38s1` 和 `u22s1` 上的输出将同时显示，因为 `u22s1` 正在从本地 NTP 服务器 `f38s1` 获取时间。

NTP 服务器上的时间：

```
[jdoe@f38s1 ~]$ date
Sat 30 Sep 2023 14:34:10 AEST
```

客户端机器上的时间：

```
jdoe@u22s1:~$ date
Sat Sep 30 14:34:10 AEST 2023
```

可选地，您可以使用 `ntpdate 192.168.127.10` 或 `ntpdate –u 192.168.127.10` 命令从客户端机器更新和重新同步时间。

---

你已经学会了如何使用 `chronyd` 安装和配置 NTP 服务，并测试了其作为服务器和客户端的功能。稍后你将在某个实验中使用这个 NTP 服务器，因此深入理解 NTP（包括其内部工作原理）至关重要。

NTP 在确保企业网络内所有系统时间同步、与单一可信时间源保持一致方面发挥着关键作用。系统间时间的一致性在许多场景中都不可或缺，它是故障排查以及防止数据丢失和损坏的基石。因此，透彻掌握 NTP 的概念势在必行。

随着 NTP 服务器的成功安装，你现在已经完成了 NTP、FTP、SFTP 和 TFTP 服务的安装与验证。这些服务器不仅会为你的实验场景增添深度，还会为你提供探索、挑战和重建实验的工具，就像你童年最爱的玩具一样。

### 提示：保护你的进度：在 IP 服务设置完成后为 Fedora Server 创建快照

你已经在 `f38s1` 服务器上成功安装并配置了四种不同的 IP 服务。现在正是为你的 Fedora Server 创建快照以保存其当前工作状态的最佳时机，如图 8-10 所示。此快照将在未来成为宝贵的资源；如果任何服务出现问题或崩溃，你可以快速恢复到该快照，从而节省故障排查的时间和精力。

![img/492721_2_En_8_Fig10_HTML.jpg](img/492721_2_En_8_Fig10_HTML.jpg)

“创建快照”对话框的截图。其中包含名称和描述，并高亮显示了“创建快照”按钮。

图 8-10

CentOS，创建快照

以下是检查 FTP、SFTP、TFTP 和 `chronyd` NTP 服务健康状态的命令：

```
[jdoe@f38s1 ~]$ sudo systemctl status vsftpd
# 检查 FTP 和 SFTP 服务的状态
```

```
[jdoe@f38s1 ~]$ sudo systemctl status tftp-server
# 检查 TFTP 服务的状态
```

```
[jdoe@f38s1 ~]$ sudo systemctl status chronyd
# 检查 chronyd NTP 服务的状态
```

这些命令将帮助你确保已安装的服务正常运行，并为监控其健康状况提供有价值的信息。

### Linux TCP/IP 故障排查练习

这是本章的最后一个练习。在这里，你将学习一些基本的 Linux 网络故障排查技巧，用于诊断与 TCP 和 IP 相关的问题。当你遇到服务器网络问题时，你将能够独立进行故障排查，而无需依赖 Linux 管理员。

| # | 任务 |
| --- | --- |
| ① | 初始练习涉及验证你的服务器是否允许 `ping`（ICMP）请求。你可以通过检查 `/proc/sys/net/ipv4/icmp_echo_ignore_all` 的值来实现。输出结果将为 0 或 1。值为 0 表示 ICMP 已启用，将响应请求；值为 1 表示 ICMP 已禁用，导致服务器忽略 ICMP 请求。在 Ubuntu 上，出于测试目的，将 `u22s1` 的值更新为 1（从 0 开始），以便在此 Ubuntu 虚拟机上禁用 ICMP 响应。然后在两台服务器之间执行 `ping`。测试完成后，请务必将此值改回 0。 |


## 1. 测试 ICMP 数据包过滤

在 Ubuntu 客户端上，首先检查 `icmp_echo_ignore_all` 的值。

```bash
jdoe@u22s1:~$ sudo cat /proc/sys/net/ipv4/icmp_echo_ignore_all
# 如果提示，请输入你的 sudo 密码
0
```

使用 `echo` 将值更新为 1，以忽略所有 ICMP 数据包。

```bash
jdoe@u22s1:~$ echo 1 | sudo tee /proc/sys/net/ipv4/icmp_echo_ignore_all
1
```

现在，向 Fedora 服务器发送 ICMP 数据包。

```bash
jdoe@u22s1:~$ ping 192.168.127.10 -c 4
PING 192.168.127.10 (192.168.127.10) 56(84) bytes of data.
64 bytes from 192.168.127.10: icmp_seq=1 ttl=64 time=1.79 ms
64 bytes from 192.168.127.10: icmp_seq=2 ttl=64 time=1.71 ms
64 bytes from 192.168.127.10: icmp_seq=3 ttl=64 time=1.89 ms
64 bytes from 192.168.127.10: icmp_seq=4 ttl=64 time=1.42 ms
--- 192.168.127.10 ping statistics ---
4 packets transmitted, 4 received, 0% packet loss, time 3038ms
rtt min/avg/max/mdev = 1.423/1.701/1.885/0.172 ms
```

在 Fedora 服务器上，确认 `icmp_echo_ignore_all` 值为 0。

```bash
[jdoe@f38s1 ~]$ sudo cat /proc/sys/net/ipv4/icmp_echo_ignore_all
# 如果提示，请输入你的 sudo 密码
0
```

向 Ubuntu 客户端发送 ICMP 数据包。预期结果为 100% 丢包，因为 `u22s1` 将忽略所有 ICMP 数据包。

```bash
[jdoe@f38s1 ~]$ ping 192.168.127.20 -c 4
PING 192.168.127.20 (192.168.127.20) 56(84) bytes of data.
--- 192.168.127.20 ping statistics ---
4 packets transmitted, 0 received, 100% packet loss, time 3128ms
```

在 `u22s1` 上，将值恢复为 0 以允许 ICMP 流量。

```bash
jdoe@u22s1:~$ echo 0 | sudo tee /proc/sys/net/ipv4/icmp_echo_ignore_all
0
```

## 2. 使用 `telnet` 测试开放端口

要从远程机器测试服务器的开放端口，你可以借用 `telnet` 命令，指定远程服务器的 IP 地址和 TCP 端口号。`telnet` 对于评估基本的网络套接字连接很有用，但它仅限于测试 TCP 端口；它不适用于 UDP 端口。例如，如果你想评估从 Ubuntu 服务器到 Fedora FTP/SFTP 服务器的 FTP（21）和 SFTP（22）TCP 连接，可以执行以下 `telnet` 测试来确认端到端连接。连接后，要退出，只需输入 `QUIT` 并按回车键。

### 2-1. 在 `u22s1` 上，执行 FTP 连接测试

```bash
jdoe@u22s1:~$ telnet 192.168.127.10 21
Trying 192.168.127.10...
Connected to 192.168.127.10.
Escape character is '^]'.
220 (vsFTPd 3.0.5)
QUIT
221 Goodbye.
Connection closed by foreign host.
```

### 2-2. 以下是 SSH/SFTP 连接测试

```bash
jdoe@u22s1:~$ telnet 192.168.127.10 22
Trying 192.168.127.10...
Connected to 192.168.127.10.
Escape character is '^]'.
SSH-2.0-OpenSSH_9.0
QUIT
Invalid SSH identification string.
Connection closed by foreign host.
```

## 3. 使用 `nc` (netcat) 测试开放端口

一个更好的测试开放端口的工具是 `nc`（netcat）命令，它允许你测试开放的 TCP 和 UDP 端口。以下是对 TCP 21（FTP）、TCP 22（SSH）、UDP 69（TFTP）和 UDP 123（NTP）进行的一系列快速开放端口测试。

```bash
jdoe@u22s1:~$ nc -vz 192.168.127.10 21
Connection to 192.168.127.10 21 port [tcp/ftp] succeeded!
```

```bash
jdoe@u22s1:~$ nc -vz 192.168.127.10 22
Connection to 192.168.127.10 22 port [tcp/ssh] succeeded!
```

```bash
jdoe@u22s1:~$ nc -u -z -v 192.168.127.10 69
# '-u' 选项表示 UDP
Connection to 192.168.127.10 69 port [udp/tftp] succeeded!
```

```bash
jdoe@u22s1:~$ nc -u -z -v 192.168.127.10 123
# '-u' 选项表示 UDP
Connection to 192.168.127.10 123 port [udp/ntp] succeeded!
```

`-v` 选项启用详细模式，提供更详细的输出，`-z` 选项告诉 `nc` 扫描开放端口而不发送任何数据。

## 4. 使用 `netstat` 检查监听端口

要确定某个程序或进程是否正在端口上主动监听，准备接收传入的数据包，你可以使用 `netstat` 命令。以下是在你的 Ubuntu 服务器上运行此命令时，你可以根据需要混合搭配的各种 `netstat` 参数（选项）：

- `t` – 显示 TCP 端口。
- `u` – 显示 UDP 端口。
- `a` – 显示所有连接和监听端口。
- `l` – 仅显示监听进程。
- `n` – 显示数字 IP 地址和端口号，不解析主机名。
- `p` – 包含与端口关联的进程名称。

你可以尝试这些选项来定制你的 `netstat` 命令。例如，你可以运行 `netstat -tulnp` 和 `netstat -tuna` 命令，并仔细观察它们输出的差异：

```bash
jdoe@u22s1:~$ netstat -tulnp
*[...为简洁起见，省略输出...]*
```

```bash
jdoe@u22s1:~$ netstat -tuna
*[...为简洁起见，省略输出...]*
```

这些命令将为你提供有关服务器上监听端口和相关进程的宝贵见解。

## 5. 使用 `ss` 命令检查监听端口

你也可以使用带有各种参数的 `ss` 命令来检查监听端口或检查端口就绪状态。要确定某个程序或进程是否正在端口上主动监听，准备接收数据包，你可以使用 `ss`。这些 `ss` 命令在 Ubuntu 和 Fedora 服务器上都能有效运行：

- `t` – 显示 TCP 套接字。
- `u` – 显示 UDP 套接字。
- `l` – 显示监听套接字。
- `n` – 显示数字地址，不解析名称。
- `p` – 显示与套接字关联的进程。

例如，你可以运行 `ss -nutlp` 命令来检查 TCP 和 UDP 套接字及其关联进程的状态：

```bash
jdoe@u22s1:~$ ss -nutlp
*[...为简洁起见，省略输出...]*
```

这些命令将为你提供有关服务器上监听端口及其使用这些端口的进程的宝贵信息。

## 6. 使用 `lsof` 列出开放端口

使用 `lsof` 生成 Linux 操作系统上的开放端口列表。要显示进程名称、关联的 PID 编号和开放端口，请输入 `sudo lsof -i`。此命令与大多数 Linux 操作系统兼容。示例请参考图 8-11。

```bash
[jdoe@f38s1 ~]$ sudo lsof -i
```

![](img/492721_2_En_8_Fig11_HTML.jpg)

输出页面的屏幕截图。它包括一个包含九列的表格，标题为命令、P I D、用户、F D、类型、设备、大小、节点和名称，以及它们对应的属性。

**图 8-11** Fedora，`lsof -i` 输出示例

或者

```bash
jdoe@u22s1:~$ sudo lsof -i
*[...为简洁起见，省略输出...]*
```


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

---

⑦ 使用 `iptables` 命令获取额外的 TCP/IP 通信详细信息。执行 `iptables -xvn -L` 来展示关于数据包、接口、源和目标 IP 地址以及正在使用的端口的信息。

```
[jdoe@f38s1 ~]$ sudo iptables -xvn -L
Chain INPUT (policy ACCEPT 0 packets, 0 bytes)
pkts      bytes target     prot opt in     out     source               destination
Chain FORWARD (policy ACCEPT 0 packets, 0 bytes)
pkts      bytes target     prot opt in     out     source               destination
Chain OUTPUT (policy ACCEPT 0 packets, 0 bytes)
pkts      bytes target     prot opt in     out     source               destination
```

```
jdoe@u22s1:~$ sudo iptables -xvn -L
*[...为简洁起见，省略输出...]*
```

⑧ 如果你从 Windows 客户端连接到你的 FTP 服务器，你可能想知道如何从你的 Windows PC 建立到服务器的 FTP 连接。你可以使用 Windows PowerShell 来实现这一点。`Test-NetConnection` 是一个内置的 PowerShell 命令，对于测试基本连接（包括 FTP 端口 21）非常方便。首先，从你的 Windows 10 主机 PC 或笔记本电脑启动 PowerShell，并立即评估到 FedoraFTP 服务器的 FTP 连接，以确保其正常工作。指南请参考图 8-12。

```
PS C:\Users\brend> test-NetConnection -ComputerName 192.168.127.10 -Port 21
```

![](img/492721_2_En_8_Fig12_HTML.jpg)

Windows PowerShell ISE 的屏幕截图。它包括端口 21 的路径，其中包含计算机名称、远程地址、远程端口、接口别名、源地址以及 TCP 测试成功状态的数据。

图 8-12 Windows 10 主机 PC，PowerShell `test-NetConnection` 示例

来源：我的博客 [`https://italchemy.wordpress.com/2023/08/03/testing-connections-on-open-port-on-windows-powershell-ise/`](https://italchemy.wordpress.com/2023/08/03/testing-connections-on-open-port-on-windows-powershell-ise/)