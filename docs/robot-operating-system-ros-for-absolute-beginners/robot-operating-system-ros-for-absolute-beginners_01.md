# 1.  Ubuntu Linux 机器人入门

让我们开始使用机器人操作系统（ROS）进行机器人编程的旅程。为了开始使用 ROS，需要满足一些先决条件。这些先决条件包括对 Linux（尤其是 Ubuntu）有良好的理解，熟悉 Linux shell 命令，以及掌握 Python 和 C++编程知识。

本书讨论了使用 ROS 进行机器人编程所需的所有先决技术。第一章介绍 Ubuntu 操作系统、安装方法、重要的 shell 命令以及机器人编程的重要工具。如果你已经在使用 Ubuntu，仍然建议阅读本章，它将刷新你对 Ubuntu Linux 的现有理解。

## GNU/Linux 入门

Linux 是一种操作系统，类似于 Windows 10 或 macOS。与其他操作系统类似，它具有与用户通信和接收指令、向磁盘驱动器读写数据以及执行软件应用程序的能力。任何操作系统的关键部分都是*内核*。在 GNU/Linux 系统中，Linux（[`www.linux.org`](http://www.linux.org)）是内核组件。其余组件是由 GNU 项目（[`www.gnu.org/home.en.html`](http://www.gnu.org/home.en.html)）开发的应用程序。

基于 Linux 的操作系统灵感来源于 Unix 操作系统。Linux 内核能够在多用户系统中实现多任务处理。好消息是 GNU/Linux 是免费使用且开源的。用户对操作系统拥有完全控制权，这使得 Linux 成为计算机黑客和极客的理想选择。Linux 广泛应用于服务器。流行的 Android 操作系统运行在 Linux 内核之上。Linux 有许多发行版或变种，它们基本上都以 Linux 内核为核心组件，但在图形界面上存在差异。一些最流行的 Linux 发行版包括 Ubuntu、Debian 和 Fedora（见图 1-1）。基于 Linux 的操作系统是世界上最流行的操作系统之一。

![](img/453257_2_En_1_Fig1_HTML.jpg)

图 1-1

各种流行 Linux 发行版的标志

## 什么是 Ubuntu？

Ubuntu（[`www.ubuntu.com`](http://www.ubuntu.com)）是一种基于 Debian 架构（[`https://en.wikipedia.org/wiki/Debian`](https://en.wikipedia.org/wiki/Debian)）的流行 Linux 发行版。它可以免费使用，并且是开源的，因此可以根据你的应用进行修改。Ubuntu 附带超过 1000 个软件包，包括 Linux 内核、GNOME/KDE 桌面环境以及标准桌面应用程序（文字处理、网页浏览器、电子表格、网页服务器、编程语言、集成开发环境[IDE]以及一些 PC 游戏）。Ubuntu 可以在桌面和服务器上运行。它支持 Intel x86、AMD64、ARMv7 和 ARMv8（ARM64）等架构。Ubuntu 由总部位于英国的 Canonical Ltd.（[`www.canonical.com`](http://www.canonical.com)）提供支持。

## 为什么选择 Ubuntu 进行机器人开发？

软件是任何机器人的核心。机器人应用程序可以运行在提供与机器人执行器和传感器通信功能的操作系统上。基于 Linux 的操作系统能够提供极大的灵活性来与底层硬件交互，并且可以根据机器人应用定制操作系统。Ubuntu 在此方面的优势在于其响应速度快、轻量级以及高度安全性。除此之外，Ubuntu 拥有强大的社区支持，并且发布频繁，这使得 Ubuntu 成为一个不断更新的操作系统。Ubuntu 还提供长期支持（LTS）版本，为用户提供长达五年的支持。这些因素促使 ROS 开发者坚持使用 Ubuntu，并且它是唯一一个得到 ROS 完全支持的操作系统。

Ubuntu 与 ROS 的组合是机器人编程的理想选择。

## 安装 Ubuntu

本节讨论如何安装 Ubuntu 20.04 LTS。安装任何 Ubuntu 版本的步骤几乎相同。与其他操作系统一样，PC 应满足安装 Ubuntu 的推荐系统要求。以下是 PC 所需的推荐配置。之后，你将看到 Ubuntu 安装的详细步骤。

## 最低 PC 配置要求

*   2GHz 双核处理器或更高

*   4GB 系统内存

*   35GB 可用硬盘空间

*   用于安装介质的 DVD 光驱或 USB 端口

*   互联网接入（有帮助）

## 下载 Ubuntu

第一步是下载 DVD/CD ISO 镜像。要下载 Ubuntu 镜像，请访问[`www.ubuntu.com/download/desktop`](http://www.ubuntu.com/download/desktop)。

你可以在[`http://releases.ubuntu.com`](http://releases.ubuntu.com)查看所有 Ubuntu 版本。

DVD 镜像大小小于 1GB。它被命名为 ubuntu-20.04.X-desktop-amd64.iso。默认情况下，ISO 镜像是 64 位架构；如果你的 PC 内存小于 4GB，可以使用 32 位架构。

下载所需的 Ubuntu 镜像后，有两种安装 Ubuntu 的选项：

*   安装在真实 PC 上。这可以通过两种方法之一完成：将镜像刻录到 DVD 或 USB 驱动器。

*   安装在 VirtualBox（[`www.virtualbox.org`](http://www.virtualbox.org)）或 VMWare Workstation（[`https://www.vmware.com/in/products/workstation-player/workstation-player-evaluation.html`](https://www.vmware.com/in/products/workstation-player/workstation-player-evaluation.html)）中。使用此方法，你需要先安装 VirtualBox 软件，然后在其中安装 Ubuntu 操作系统。在本书中，我们更倾向于这种方法，因为使用 VirtualBox 更安全。如果在真实 PC 上安装不当，可能会导致数据丢失。作为初学者，你可以在 VirtualBox 中尝试使用 Ubuntu。



## 安装 VirtualBox

VirtualBox ([`www.virtualbox.org`](http://www.virtualbox.org)) 是一款虚拟化软件，它允许一个未经修改的操作系统（及其所有已安装的软件）在你现有操作系统之上的特殊环境中运行。这个被称为*虚拟机*的环境，是由虚拟化软件通过拦截对特定硬件组件和特定功能的访问来创建的。物理计算机被称为*宿主机*，而虚拟机则被称为*客户机*。客户机可以在宿主机上运行，并且它认为自己运行在一台真实的机器上。

你可以将 VirtualBox 安装在运行 Windows、Linux、OS X 或 Solaris 的宿主机 PC 上 ([`www.virtualbox.org/wiki/Downloads`](http://www.virtualbox.org/wiki/Downloads))。在本章中，我们将其安装在 Windows PC 上。你可以从列表中选择 Windows 平台，然后将其安装到你的 Windows PC 上（见图 1-2）。VirtualBox 的安装很简单；你可能不会遇到任何令人困惑的问题。在安装过程中，系统会提示你安装虚拟驱动程序。你可以接受驱动程序安装。

![](img/453257_2_En_1_Fig2_HTML.jpg)

图 1-2

为 Windows 宿主机下载 VirtualBox

如果你在 OS X 或 Linux 环境下工作，请相应地选择平台。安装说明可以在 [`www.virtualbox.org/manual/ch02.html`](http://www.virtualbox.org/manual/ch02.html) 找到。

## 创建 VirtualBox 虚拟机

在 VirtualBox 中安装 Ubuntu 的第一步是创建一个新的虚拟机。如果你已经在系统上安装了 VirtualBox，可以通过以下步骤创建虚拟机。

### 步骤 1：添加新虚拟机

在你的 PC 上安装 VirtualBox 后，打开它。你会看到如图 1-3 所示的窗口。

![](img/453257_2_En_1_Fig3_HTML.jpg)

图 1-3

在 VirtualBox 中添加新虚拟机

你可以点击“新建”按钮来创建一个新的虚拟机。

### 步骤 2：命名客户操作系统

添加虚拟机后，下一步是命名我们将要创建的客户操作系统。如图 1-4 所示，你可以将其命名为 Ubuntu，将类型设置为 Linux，版本设置为 32/64 位。命名仅用于标识信息；它与任何设置无关。输入名称后，点击“下一步”按钮继续。

![](img/453257_2_En_1_Fig4_HTML.jpg)

图 1-4

命名客户操作系统

### 步骤 3：为客户操作系统分配内存

在这一步，我们为客户操作系统分配内存（见图 1-5）。这一步很重要，因为如果内存分配过低，客户操作系统启动可能需要很长时间；如果分配过高，宿主机操作系统的内存也会被分配给客户操作系统，这可能会拖慢宿主机操作系统。因此，内存分配应该优化，以便两个操作系统都能获得更好的性能。根据你宿主机 PC 的内存大小，向导会以绿色显示虚拟操作系统的安全内存大小限制。客户机的内存分配应在安全限制之内。

![](img/453257_2_En_1_Fig5_HTML.jpg)

图 1-5

为客户操作系统分配内存

### 步骤 4：创建虚拟硬盘

分配内存后，下一步是为客户操作系统创建一个虚拟硬盘。在这一步，你可以使用现有的虚拟硬盘文件，或者创建一个新的。这些虚拟硬盘文件是可移植的，因此你可以将虚拟硬盘复制到任何 PC 上，并在该 PC 上设置相同的虚拟机。

在这一步，你可以选择要创建的虚拟硬盘类型（见图 1-6）。默认选项是 VDI（VirtualBox 磁盘映像），这是 VirtualBox 的原生虚拟硬盘格式。VHD（虚拟硬盘）由 VMWare 开发，VirtualBox 也支持。第三个选项是 VMDK（虚拟机磁盘），这是 Microsoft Virtual PC 的虚拟硬盘类型。你可以从 [`www.virtualbox.org/manual/ch05.html`](http://www.virtualbox.org/manual/ch05.html) 获取更多信息。在本章中，我们选择原生硬盘格式，即 VDI。

![](img/453257_2_En_1_Fig6_HTML.jpg)

图 1-6

为虚拟机选择硬盘类型

### 步骤 5：配置虚拟磁盘类型

在这一步，我们需要配置存储模式。有两种模式：*动态分配*和*固定大小*（见图 1-7）。如果我们选择固定大小，则会创建一个固定大小的虚拟硬盘。该大小可以在下一步中设置。创建此虚拟硬盘后，它将占用那么多物理磁盘空间。使用动态分配的磁盘，你可以使用最大硬盘大小，并且它只会在实际填充数据时占用物理硬盘空间。创建固定硬盘所需的时间比动态分配要长，但一旦创建完成，其性能可能远优于动态分配模式。在本章中，我们将使用最大大小为 20GB 的固定大小。

![](img/453257_2_En_1_Fig7_HTML.jpg)

图 1-7

选择虚拟硬盘的存储模式

你还可以浏览位置以保存虚拟硬盘文件。当你完成虚拟磁盘配置后，构建这些配置需要一些时间（见图 1-8）。

![](img/453257_2_En_1_Fig8_HTML.jpg)

图 1-8

创建固定大小的虚拟硬盘

创建虚拟硬盘后，你可以看到新创建的虚拟机。但是，我们该把 Ubuntu 镜像放到虚拟机的哪里呢？嗯，这就是我们下一步要做的。

### 步骤 6：选择 Ubuntu DVD 镜像

图 1-9 显示了新创建的虚拟机。我们需要选择“设置”按钮来配置虚拟机。

![](img/453257_2_En_1_Fig9_HTML.jpg)

图 1-9

配置虚拟机

在“设置”窗口中，导航到左侧的“存储”选项（见图 1-10）。

![](img/453257_2_En_1_Fig10_HTML.jpg)

图 1-10

在光驱中插入 Ubuntu DVD 镜像

插入 Ubuntu 镜像后，配置视频设置。在此设置中，你可以为客户操作系统分配显存（见图 1-11）。

![](img/453257_2_En_1_Fig11_HTML.jpg)

图 1-11

客户操作系统的显示设置

配置完显示设置后，我们需要配置系统设置。在系统设置中，你可以为客户操作系统分配 CPU 数量。图 1-12 显示了最安全的 CPU 分配设置。

![](img/453257_2_En_1_Fig12_HTML.jpg)

图 1-12

客户操作系统的系统设置

在使用 Ubuntu 时，“共享文件夹”设置可能会很有用（见图 1-13）。使用此选项，你可以在客户操作系统内部共享宿主操作系统的文件夹。此选项对于从宿主机操作系统访问文件和文件夹非常有用。

![](img/453257_2_En_1_Fig13_HTML.jpg)

图 1-13

共享文件夹设置

完成这些设置后，你就可以启动虚拟机了。



### 第 7 步：启动虚拟机

如图 1-14 所示，您可以通过点击“启动”按钮来启动虚拟机。这将引导虚拟机，并带您进入 Ubuntu 的实时桌面。

![](img/453257_2_En_1_Fig14_HTML.jpg)

图 1-14

启动虚拟机

在实时桌面上，您无需安装即可探索 Ubuntu 的功能。您也可以选择在实时模式下安装 Ubuntu。在下一节中，我们将了解如何在 VirtualBox 中安装 Ubuntu。如果您在真实 PC 上安装，步骤是相同的。

## 在 VirtualBox 上安装 Ubuntu

当虚拟机启动时，您会看到如图 1-15 所示的窗口，询问您是“试用 Ubuntu”还是“安装 Ubuntu”。如果您想在安装前先试用 Ubuntu，请选择“试用 Ubuntu”；但如果您想直接安装 Ubuntu，请选择“安装 Ubuntu”。这里，我们选择“安装 Ubuntu”选项。

![](img/453257_2_En_1_Fig15_HTML.jpg)

图 1-15

从 Ubuntu DVD 镜像启动后的第一个窗口

选择“安装 Ubuntu”选项后，下一步是设置键盘布局（见图 1-16）。使用默认键盘布局（即英语（美国））。

![](img/453257_2_En_1_Fig16_HTML.jpg)

图 1-16

设置键盘布局

下一个窗口（见图 1-17）允许您选择一些选项，例如在安装过程中更新 Ubuntu 以及更新第三方应用程序和驱动程序。如果您在 VirtualBox 中操作，可以忽略此项；但如果您在带有 NVIDIA 或 ATi Radeon 等显卡的真实 PC 上安装，可以选择这些选项。它可以在 Ubuntu 安装过程中搜索并安装合适的显卡驱动程序；否则，您可能需要手动安装。不过，并不能保证一定能找到适合您显卡的驱动程序。

![](img/453257_2_En_1_Fig17_HTML.jpg)

图 1-17

更新 Ubuntu 并安装第三方软件

配置完成后，点击“继续”进入下一步。这一步非常重要，因为我们将要对硬盘进行分区以安装 Ubuntu（见图 1-18）。在选择分区选项时必须小心。第一个选项“*擦除磁盘并安装 Ubuntu*”会擦除硬盘上的所有驱动器并安装 Ubuntu。如果您愿意这样做，可以继续选择该选项。如果您在 VirtualBox 中安装 Ubuntu，此选项没问题；但如果您计划将 Ubuntu 与 Windows 一起安装，请选择“*其他选项*”。

![](img/453257_2_En_1_Fig18_HTML.jpg)

图 1-18

选择安装类型

“*其他选项*”允许我们格式化所需的驱动器并在其上安装 Ubuntu。如果您在 VirtualBox 中安装 Ubuntu，则无需过多担心，因为只有一个硬盘。如果您要在真实 PC 上安装，则需要在启动 Ubuntu 之前找到一个用于安装 Ubuntu 的分区。在分区管理器中，您可以通过检查分区大小来识别驱动器。如果磁盘未格式化，您会看到磁盘驱动器显示为`/dev/sda`。第一步是创建分区表，通过点击“新建分区表”按钮来完成。完成此操作后，磁盘驱动器会显示可用空间，如图 1-19 所示。

![](img/453257_2_En_1_Fig19_HTML.jpg)

图 1-19

硬盘上的可用空间

您可以使用左侧的按钮修改现有分区。共有三个按钮。带有+符号的按钮用于从可用空间创建新分区，带有–符号的按钮用于删除现有分区，“更改”按钮用于将现有分区转换为其他格式或更改其大小。这里，我们将创建一个新分区，因此点击+按钮。您会看到另一个窗口（如图 1-20 所示），要求提供关于新分区的信息。

![](img/453257_2_En_1_Fig20_HTML.jpg)

图 1-20

创建新的根分区

基本上，要安装 Ubuntu，我们需要设置两个分区。一个是根分区，另一个是交换分区。Ubuntu 操作系统安装在根分区中。如图 1-20 所示，*主分区*是根分区的类型，文件系统格式为 Ext4 日志文件系统。您需要将根分区的挂载点设置为`/`。

交换分区是一种特殊的分区，用于在物理内存（RAM）接近最大使用量时存储不活跃的页面。如果您的 RAM 足够大，比如大于 4GB，则可以忽略交换分区；否则，最好有一个交换分区。您可以分配 1GB 或 2GB 给交换分区（见图 1-21）。

![](img/453257_2_En_1_Fig21_HTML.jpg)

图 1-21

创建新的交换分区

创建完两个分区后，点击“现在安装”按钮，这将把 Ubuntu 安装到所选分区。在安装过程中，您可以设置时区、键盘布局以及用户名和密码（见图 1-22）。

![](img/453257_2_En_1_Fig22_HTML.jpg)

图 1-22

设置时区

您可以点击您所在的国家来设置时区。点击地图时，国家名称会显示出来。

接下来，输入 Ubuntu 的登录信息（见图 1-23）。

![](img/453257_2_En_1_Fig23_HTML.jpg)

图 1-23

设置登录信息

在此步骤中，我们设置 PC 名称、登录名和密码。如果您不想使用用户名和密码登录，可以启用“*自动登录*”功能。这样会直接登录到 Ubuntu 桌面，而无需提示输入用户名和密码。

分配登录信息后，安装过程几乎就结束了。安装完文件后，您需要重新启动（见图 1-24）。点击“重新启动”来重启虚拟机/PC。在此期间，您可以从 VirtualBox 菜单中移除 DVD 镜像。选择“设备” ➤ “光驱” ➤ “从虚拟光驱中移除磁盘”。

![](img/453257_2_En_1_Fig24_HTML.jpg)

图 1-24

重启 Ubuntu

重启后，您会看到如图 1-25 所示的 Ubuntu 桌面。

![](img/453257_2_En_1_Fig25_HTML.jpg)

图 1-25

Ubuntu 桌面

恭喜！您已成功在 VirtualBox 上安装了 Ubuntu。安装完成后，请安装`build-essential`元包以用于编译软件。它包含`gcc`、`g++`、`libc6-dev`、`make`、`dpkg-dev`等。

在安装名为“build-essential”的元包之前，我们必须先运行更新：

步骤 1：

*sudo apt update*

步骤 2：

*sudo apt install build-essential*

如果您计划在真实 PC 上安装，可能需要了解以下内容才能在 PC 上启动 Ubuntu。



## 在 PC 上安装 Ubuntu

基本上，有两种方法可以在 PC 上启动 Ubuntu。第一种方法是直接启动：将下载的 DVD 镜像刻录到 DVD，然后从 DVD 启动。另一种方法是从 USB 驱动器启动，这比 DVD 安装更简单、更快捷。

一个名为 UNetbootin 的工具可以将 DVD 镜像烧录到 USB 驱动器。可以从 [`https://sourceforge.net/projects/unetbootin/`](https://sourceforge.net/projects/unetbootin/) 下载。你可以通过此工具浏览 DVD 镜像。点击“确定”开始复制过程（见图 1-26）。

![](img/453257_2_En_1_Fig26_HTML.jpg)

图 1-26

UNetbootin 设置

你可以选择 Linux 发行版并浏览 DVD 镜像。选择 DVD 镜像后，选择驱动器类型，即 *USB 驱动器*。接着，选择驱动器盘符。然后，点击“确定”按钮。将 DVD 镜像复制到驱动器需要一些时间。完成后，重启 PC 并将第一启动设备设置为 USB 驱动器。现在它将从 USB 驱动器启动。你可以按照前面描述的安装步骤进行操作。更多说明请访问 [`https://unetbootin.github.io/`](https://unetbootin.github.io/)。

如果使用 UNetbootin 安装操作系统时遇到任何问题，可以尝试 Rufus ([`https://rufus.akeo.ie/`](https://rufus.akeo.ie/))，这是另一个用于相同目的的应用程序。

## 玩转 Ubuntu 图形用户界面

在 Ubuntu 桌面上，屏幕左侧有一个名为 Unity 的面板，这是一个基于 GNOME ([`www.gnome.org`](http://www.gnome.org)) 构建的图形化 Shell，GNOME 是 Ubuntu 的默认桌面环境。它是一个免费的开源应用程序。其他桌面环境还有 KDE 和 LXDE。

图 1-27 显示了 Unity 启动器，它有助于快速启动和搜索 Ubuntu 应用程序。点击每个应用程序即可弹出。你也可以按应用程序名称进行搜索。这些 GUI 工具可以节省你查找应用程序的时间。在 Unity 面板的右侧，有调节音量和关闭系统的选项。该启动器被称为 Unity 启动器。启动器中的搜索工具被称为 Dash。还有一个指示器面板用于显示网络连接、音量和其他通知。

![](img/453257_2_En_1_Fig27_HTML.jpg)

图 1-27

Unity 启动器面板

与 Windows 和 OS X 类似，Ubuntu 中有许多用于自定义桌面环境的选项。如果你有兴趣配置你的 Ubuntu 桌面，请参考 Compiz 设置管理器，网址为 [`https://help.ubuntu.com/community/CompositeManager#Compiz`](https://help.ubuntu.com/community/CompositeManager%2523Compiz)。

要了解更多关于 Ubuntu 的信息，请从 [`https://ubuntu-manual.org/downloads`](https://ubuntu-manual.org/downloads) 下载 PDF。

## Ubuntu 文件系统

就像 Windows 操作系统中的 C 盘一样，Linux 有一个用于存储系统文件的特殊驱动器。它被称为*根文件系统*，我们在安装 Ubuntu 期间创建了它。我们为文件系统分配了 `/`。图 1-28 显示了 Ubuntu 文件系统架构。

![](img/453257_2_En_1_Fig28_HTML.jpg)

图 1-28

Ubuntu 文件系统结构

你可以通过从 Unity 启动器中选择“文件管理器”来浏览文件系统，如图 1-29 所示。

![](img/453257_2_En_1_Fig29_HTML.jpg)

图 1-29

Ubuntu 文件系统结构

以下描述了文件系统中每个文件夹的用途：

*   `/bin` 和 `/sbin`：包含系统应用程序，类似于 C:\Windows 文件夹。
*   `/etc`：包含系统配置文件。
*   `/home/`*你的用户名*：这相当于 Windows 中的 C:\Users 文件夹。
*   `/lib`：包含库文件，类似于 Windows 中的 `.dll` 文件。
*   `/media`：可移动介质挂载在此目录中。
*   `/root`：包含 root 用户文件（不是根用户文件系统；root 用户是 Linux 系统的管理员）。
*   `/usr`：发音为 *user*，包含大部分程序文件（相当于 Microsoft Windows 中的 C:\Program Files）。
*   `/var/log`：包含许多应用程序写入的日志文件。
*   `/home/你的用户名/Desktop`：包含 Ubuntu 桌面文件。
*   `/mnt`：此处显示已挂载的分区。
*   `/boot`：包含启动所需的文件。
*   `/dev`：包含 Linux 设备文件。
*   `/opt`：可选安装程序的位置（ROS 安装到 /opt）。
*   `/sys`：保存包含系统信息的文件。

## 有用的 Ubuntu 应用程序

如果你想在 Ubuntu 中安装流行的软件应用程序，请使用 Ubuntu 软件（见图 1-30），它可以在 Unity 启动器中找到。这是在 Ubuntu 中安装应用程序的直接方法。在接下来的章节中，你将看到如何使用命令行安装 Ubuntu 软件包。

![](img/453257_2_En_1_Fig30_HTML.jpg)

图 1-30

Ubuntu 软件中心

## Shell 命令入门

Ubuntu 中的图形工具非常易于使用，但如果你想在 Linux 中执行高级任务，可能需要学习 Ubuntu 命令行界面（CLI）。命令行工具速度更快，常用于调试系统。Linux 中的命令行界面可以比作 Windows 中的磁盘操作系统（DOS）。

我们在使用 ROS 时主要使用命令行。了解 Linux 终端命令是使用 ROS 的先决条件。

Ubuntu 命令行界面位于一个名为“终端”的工具中。使用 Ubuntu Dash 搜索来查找“终端”应用程序。图 1-31 显示了一个示例。

![](img/453257_2_En_1_Fig31_HTML.jpg)

图 1-31

搜索终端应用程序

点击“终端”打开该应用程序，如图 1-32 所示。

![](img/453257_2_En_1_Fig32_HTML.jpg)

图 1-32

Ubuntu 终端

## 终端命令速查表

本节涵盖了用于操作机器人和 ROS 的有用 Shell 命令。以下是值得探索的常用命令。

### man：Shell 命令的手册页

`man` 命令代表 *manual*（手册）。此命令提供给定命令的手册页：

*用法*：`man <shell 命令>`

*示例*：`man ls`

上述命令请求 `ls` 的手册页。图 1-33 显示了 `man ls` 的输出。

![](img/453257_2_En_1_Fig33_HTML.jpg)

图 1-33

ls 的手册页

### ls：列出目录内容

`ls` 命令列出当前目录中文件和文件夹的内容：

*用法*：`ls`

`ls` 的输出如图 1-34 所示。

![](img/453257_2_En_1_Fig34_HTML.jpg)

图 1-34

当前路径中的文件列表

### cd：更改目录

`cd` 命令从一个文件夹切换到另一个文件夹（见图 1-35）：

![](img/453257_2_En_1_Fig35_HTML.jpg)

图 1-35

切换文件夹

*用法*：`cd <目录路径>`

*示例*：`cd Desktop`

### pwd：当前终端路径

`pwd` 命令返回终端的当前路径。这对于获取绝对路径很有用。

*用法*：`pwd`

图 1-36 显示了 `pwd` 命令的输出。

![](img/453257_2_En_1_Fig36_HTML.jpg)

图 1-36

获取当前路径的命令



### mkdir：创建文件夹

`mkdir` 命令用于创建一个空文件夹或目录：

*用法*：`mkdir <文件夹名称>`

*示例*：`mkdir robot`

图 1-37 展示了如何创建和列出文件夹。

![](img/453257_2_En_1_Fig37_HTML.jpg)

图 1-37

创建新文件夹

### rm：删除文件

`rm` 命令用于删除文件：

*用法*：`rm <文件路径>`

*示例*：`rm test.txt`

示例如图 1-38 所示。分别列出了删除前和删除后的文件列表，以确认文件已被删除。

![](img/453257_2_En_1_Fig38_HTML.jpg)

图 1-38

删除文件

要递归删除文件夹内的文件以删除该文件夹，请使用以下命令：

```
$ rm -r 
```

要删除根（`/`）文件系统中的文件，请在 `rm` 命令前使用 `sudo`：

```
$ sudo rm 
```

### rmdir：删除文件夹

`rmdir` 命令用于删除一个空文件夹。在使用此命令前，你可能需要先删除其中的文件。

*用法*：`rmdir <文件夹名称>`

*示例*：`rmdir robot`

图 1-39 展示了此命令的一个示例。

![](img/453257_2_En_1_Fig39_HTML.jpg)

图 1-39

删除空文件夹

### mv：将文件从一个位置移动到另一个位置

`mv` 命令将文件从一个位置移动到另一个位置，然后重命名该文件：

*用法*：`mv 源文件 目标位置/目标文件`

*示例*：`mv test.txt test_2.txt`

在图 1-40 中，`test.txt` 被移动到同一文件夹下，并重命名为 `test_2.txt`。

![](img/453257_2_En_1_Fig40_HTML.jpg)

图 1-40

移动文件

这是通过重命名文件来实现文件移动。

### cp：将文件从一个路径复制到另一个路径

`cp` 命令将文件从一个位置复制到另一个位置：

*用法*：`cp 源文件 目标文件夹/目标文件`

*示例*：`cp test.txt test_2.txt`

图 1-41 演示了此示例。

![](img/453257_2_En_1_Fig41_HTML.jpg)

图 1-41

复制文件

### dmesg：显示内核消息

`dmesg` 命令对于系统调试非常有用。它显示内核日志（见图 1-42）。通过这些日志，你可以调试问题。

![](img/453257_2_En_1_Fig42_HTML.jpg)

图 1-42

检查内核日志

*用法*：`dmesg`

### lspci：列出系统中的 PCI 设备

`lspci` 命令也用于调试 PC。此命令列出 PC 中的 PCI 设备（见图 1-43）。

![](img/453257_2_En_1_Fig43_HTML.jpg)

图 1-43

列出 PCI 设备

*用法*：`lspci`

### lsusb：列出系统中的 USB 设备

`lsusb` 命令列出所有 USB 设备（见图 1-44）：

![](img/453257_2_En_1_Fig44_HTML.jpg)

图 1-44

列出 USB 设备

*用法*：`lsusb`

### sudo：以管理员模式运行命令

`sudo` 命令是最重要的命令之一。我们经常使用它。它以管理员权限运行命令（见图 1-45）。我们也可以使用此命令完全切换到 root（管理员）模式。

*用法*：`sudo <参数> <命令>`

*示例*：`sudo -i`

此示例命令用于切换到 root 模式。

![](img/453257_2_En_1_Fig45_HTML.jpg)

图 1-45

切换到管理员模式

图 1-46 展示了在 root 模式下执行命令的结果。

![](img/453257_2_En_1_Fig46_HTML.jpg)

图 1-46

以管理员权限运行命令

### ps：列出正在运行的进程

`ps` 命令列出系统中正在运行的进程：

*用法*：`ps <命令参数>`

*示例*：`ps -A`

当我们执行 `ps` 命令时，它会列出当前终端中的进程。如果我们运行 `ps -A`，它会列出系统中所有正在运行的进程。两种结果均显示在图 1-47 中。PID 是进程 ID，用于标识正在运行的进程。TTY 是终端类型。

![](img/453257_2_En_1_Fig47_HTML.jpg)

图 1-47

列出系统上正在运行的进程

### kill：终止进程

要结束系统中正在运行的进程，请使用 `kill` 命令：

*用法*：`kill <PID>`

*用法*：`kill 2573`

要终止一个进程，我们必须识别该进程的 PID 并将其提供给命令。命令的结果如图 1-48 所示。

![](img/453257_2_En_1_Fig48_HTML.jpg)

图 1-48

终止进程

### apt-get：在 Ubuntu 中安装软件包

`apt-get` 命令在使用 Ubuntu 和 ROS 时非常重要且非常有用。它安装位于 Ubuntu 软件仓库或本地系统中的 Ubuntu 软件包。这些软件包被称为 Debian 软件包，具有 `.deb` 扩展名。安装软件包需要 root 权限，因此我们必须在命令前使用 `sudo`。我们也可以使用此命令更新仓库中的软件包列表。

*用法*：`$ sudo apt-get <命令参数> <软件包名称>`

*示例*：`$ sudo apt-get update`

*示例*：`$ sudo apt-get install htop`

*示例*：`$ sudo apt-get remove htop`

图 1-49 展示了使用 `sudo apt-get update` 更新 Ubuntu 软件包。此命令会更新本地系统中的软件包下载位置。

![](img/453257_2_En_1_Fig49_HTML.jpg)

图 1-49

更新 Ubuntu 软件仓库

图 1-50 展示了如何安装一个软件包。我们正在安装一个名为 `htop` 的工具。它是一个终端进程查看器。

![](img/453257_2_En_1_Fig50_HTML.jpg)

图 1-50

在 Ubuntu 上安装软件包

图 1-51 中的 `sudo apt-get remove htop` 命令展示了如何移除一个软件包。我们必须使用 `remove` 参数来删除它。

![](img/453257_2_En_1_Fig51_HTML.jpg)

图 1-51

从 Ubuntu 中移除软件包

图 1-52 展示了如何使用 `apt-get` 命令安装本地 Debian 软件包。本地文件位于终端的同一路径下，Debian 文件名为 `htop.deb`，因此我们可以使用以下命令：

![](img/453257_2_En_1_Fig52_HTML.jpg)

图 1-52

在 Ubuntu 中安装 Debian 软件包

```
$ sudo apt-get install ./htop.deb
```

### dpkg -i：在 Ubuntu 中安装软件包

`dpkg` 命令是安装 Debian 软件包的另一种方式：

*用法*：`dpkg <命令参数> debian 文件名`

*示例*：`dpkg -i htop.deb`

图 1-53 展示了 `dpkg` 命令的结果。

![](img/453257_2_En_1_Fig53_HTML.jpg)

图 1-53

在 Ubuntu 中安装 Debian 软件包

### reboot：重启系统

我们可以使用 reboot 命令重启系统（见图 1-54）：

![](img/453257_2_En_1_Fig54_HTML.jpg)

图 1-54

重启 PC

*用法*：`sudo reboot`

这将立即重启系统。

### poweroff：关闭系统

如果你想立即关闭系统，请使用 `poweroff` 命令（见图 1-55）：

*用法*：`$ sudo poweroff`

![](img/453257_2_En_1_Fig55_HTML.jpg)

图 1-55

关闭 PC



### htop：终端进程查看器

`htop` 是 Linux 系统中的一个进程查看器（见图 1-56）。系统默认未安装该工具，你需要使用 `apt-get` 命令进行安装。此命令对于管理进程非常有用。

*用法*：`htop`

![](img/453257_2_En_1_Fig56_HTML.jpg)

图 1-56

终端进程查看器

### nano：终端文本编辑器

有一个实用的文本编辑器，你可以在终端操作时使用。你可以在终端内创建代码（见图 1-57）。

*用法*：`$ nano file_name`

*示例*：`$ nano test.txt`

![](img/453257_2_En_1_Fig57_HTML.jpg)

图 1-57

终端中的文本编辑器

图 1-58 显示了结果界面。在此编辑器中，你可以输入代码。

![](img/453257_2_En_1_Fig58_HTML.jpg)

图 1-58

终端中的 Nano 文本编辑器

完成代码编辑后，按 Ctrl+O 保存文件。系统会提示你输入文件名。你可以输入新文件名或使用现有名称。按 Enter 键保存（见图 1-59）。

![](img/453257_2_En_1_Fig59_HTML.jpg)

图 1-59

在终端 nano 文本编辑器中保存文件

按 Ctrl+X 退出编辑器。要再次打开文件，请使用 `nano file_name`。

## 本章小结

本章讨论了 Ubuntu 操作系统的基础知识、安装方法以及操作机器人所需的重要 Shell 命令。本章之所以重要，是因为在使用基于 ROS 的应用程序之前，你应该对 Linux 及其命令有基本的了解。理解 Linux 环境及其命令是学习 ROS 的先决条件之一。本书将讨论学习 ROS 所需的所有先决条件。本章是学习 ROS 的第一步。

