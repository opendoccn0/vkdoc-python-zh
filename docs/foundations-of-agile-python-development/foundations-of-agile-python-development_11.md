# 配置到构建从机中（通过它们的 --master 选项）

c['slavePortnum'] = 4484

9810ch05.qxd 5/20/08 4:51 PM 第 109 页

第 5 章 **■** 为每次检入构建

**109**

当源代码发生变更时，将触发一次构建。构建主控需要知道如何发现变更。`buildbot.changes` 中的各种类提供了这些行为。`PBChangeSource` 类实现了一个监听器，它位于 `slavePortnum` 上，并等待外部生成的变更通知。当它收到适当的通知时，就会触发一次构建。在接下来的几节中，您将配置 Subversion 来发送这些通知。

####### 变更源

from buildbot.changes.pb import PBChangeSource

c['change_source'] = PBChangeSource()

`schedulers` 属性定义了何时启动构建。它是一个调度器对象的列表。

这些调度器将调度策略与实际执行构建的构建器绑定在一起。您将为 Python 2.5 调度一个构建。该调度器将作用于任何分支，并且当在 60 秒内没有更多变更时，它将运行。

####### 调度器

c['schedulers'] = []

c['schedulers'].append(Scheduler(name="rsreader",

branch=None,

treeStableTimer=60,

builderNames=["rsreader-full-py2.5"]))

构建工厂描述了构建应用程序的具体细节。它们构造了由从机执行的指令。我将在构建工厂上花费大量时间，但现在一个简单的工厂就足以测试主控和从机之间的通信。简单的构建器工厂 `f1` 会打印消息 `build was run`。

####### 构建器

from buildbot.process import factory

from buildbot.steps.shell import ShellCommand

f1 = factory.BuildFactory()

f1.addStep(ShellCommand(command="echo 'build was run'"))

`builders` 属性包含一个构建器列表。一个*构建器*是一个字典，它将构建器的名称、其运行的从机以及一个构建工厂关联起来。它还指定了构建目录。在本例中，构建器被命名为 `buildbot-full-py2.5`，它在从机 `slave-lnx01` 上的目录 `full-py2.5` 中运行，并使用构建工厂 `f1`。构建目录是相对于 Buildbot 根目录的。在本例中，构建器的完整路径将是 `/usr/local/buildbot/slave/rsreader/full-py2.5`。

b1 = {'name': "rsreader-full-py2.5",

'slavename': "slave-lnx01",

'builddir': "full-py2.5",

'factory': f,

}

c['builders'] = [b1]

9810ch05.qxd 5/20/08 4:51 PM 第 110 页

**110**

第 5 章 **■** 为每次检入构建

`status` 属性控制如何报告构建结果。我们将实现两种方式。

`html.WebStatus` 类实现了一个被称为*瀑布显示*的页面，它展示了整个构建系统近期的活动。Web 服务器端口通过 `http_port` 关键字配置。这里将其配置为监听端口 8010。

`mail.MailNotifier` 类在构建失败时发送电子邮件。它的行为富有创造性和持久性。还有其他通知类，其中 `words.IRC` 类可能是本例中未使用的最有趣的类。

####### 状态目标

c['status'] = []

from buildbot.status.html import WebStatus

c['status'].append(WebStatus(http_port=8010))

from buildbot.status.mail import MailNotifier

c['status'].append(MailNotifier(

fromaddr="buildbot@phytoplankton.theblobshop.com",

[extraRecipients=["builds@theblobshop.com"],](mailto:builds@theblobshop.com)

sendToInterestedUsers=False))

属性 `projectName`、`projectUrl` 和 `buildbotUrl` 配置了与用户的通信。项目名称用于瀑布页面。项目 URL 是从瀑布页面到项目网站的链接。`BuildbotURL` 是访问在 `status` 属性中配置的 Buildbot Web 服务器的基础 URL。Buildbot 无法自行确定此 URL，因此必须在此处进行配置。

####### 项目标识

c['projectName'] = "RSReader"

[c['projectURL'] = "http://www.theblobshop.com/rsreader"](http://www.theblobshop.com/rsreader)

[c['buildbotURL'] = "http://buildmaster.theblobshop.com:8010/"](http://buildmaster.theblobshop.com:8010)

此时，您可以启动构建主控：

$ buildbot start /usr/local/buildbot/master/rsreader

跟踪 twistd.log 直到启动完成..

2008-05-12 11:21:47-0700 [-] 日志已打开。

…

2008-05-12 11:21:47-0700 [-] BuildMaster 正在监听端口 tcp:4484

2008-05-12 11:21:47-0700 [-] 配置更新已开始

2008-05-12 11:21:47-0700 [-] 配置更新已完成

构建主控似乎已（重新）正确启动。

这些消息表明 Buildbot 已正确启动。在之前的版本中，启动消息并不可靠，您通常需要搜索应用程序目录中的 `twistd.log` 文件来确定报告的状态是否准确。从 Buildbot 0.7.7 开始，这个问题似乎已经得到解决。启动画面如图 5-1 所示。

![Image 53](img/index-135_1.jpg)

![Image 54](img/index-135_2.png)

9810ch05.qxd 5/20/08 4:51 PM 第 111 页

第 5 章 **■** 为每次检入构建

**111**

**图 5-1.** *主机 buildmaster 和端口 8010 上的 Buildbot 登录页面*

点击第一个链接标题“瀑布显示”，将带您进入图 5-2 所示的页面，这是一个时间线。页面顶部代表现在，屏幕向下延伸到过去。每一列代表一个构建器及其正在进行的活动。构建器的创建和主控的启动都被表示出来，因此该显示传达了关于系统总体状态的信息，减少了搜索 `twistd.log` 的需要。顶部的红色框表示 `build-full-py2.5` 的构建从机处于离线状态。

**图 5-2.** *Buildbot 瀑布显示*

9810ch05.qxd 5/20/08 4:51 PM 第 112 页

**112**

第 5 章 **■** 为每次检入构建

属性 `projectName` 和 `projectUrl` 用于在瀑布显示的顶部和底部生成 RSReader 链接。点击任何一个链接都足以验证其值是否正确。至此，基本服务器配置已完成，还剩最后一步。

服务器必须在重启时启动。曾几何时，需要编写一个启动脚本并将其插入到 UNIX 系统的 `/etc/init.d` 中，并在 `/etc/rc` 目录中创建一些具有神奇名称的符号链接。如今，可以通过在构建用户的 crontab 中添加以下行（使用命令 `crontab -e`）来在重启时从 cron 启动进程：

@reboot /path/to/buildbot start /usr/local/buildbot/master/rsreader

此技术应适用于大多数现代 UNIX 系统以及 Mac OS X。Cron 无法访问您的完整 shell 环境，因此使用 buildbot 可执行文件的完整路径非常重要。当您登录时，您的 shell 可能能够定位 buildbot，但当从 cron 极其有限的环境中运行时，它可能无法做到这一点。

**构建从机**

总体而言，创建一个基本的 Buildbot 从机与创建主控类似，但在初始细节上要简单得多。如果像本例中那样在单独的系统上运行，则必须首先安装 Buildbot。然后创建构建用户和 Buildbot 目录，创建从机实例，更新配置文件，最后启动 Buildbot。在此测试环境中，从机运行在 `slave-lnx01` 上。

$ useradd build

$ sudo mkdir /usr/local/buildbot/slave/rsreader

$ sudo chown build:build /usr/local/buildbot/slave/rsreader

创建构建目录后，从 `slave-lnx01` 上的 build 帐户配置客户端。需要四条信息。从机使用主控的主机名和端口联系 Buildbot 主控。在本例中，主机名是 `buildmaster`，端口是 4484。从机使用唯一的名称标识自己。（主机名是不够的，因为单个主机上可以运行多个从机。）这是在主控上的构建器定义和 `slaves` 属性中引用的名称。最后，从机需要密码来保护连接。`master.cfg` 中的 `BuildSlave` 对象定义了它；在本例中，它是 `Fo74gh18`。

$ su - build

$ buildbot create-slave /usr/local/buildbot/slave/rsreader **➥**

buildmaster:4484 rsreader-linux Fo74gh18

更新现有安装

chdir /usr/local/buildbot/slave/rsreader

创建 Makefile.sample

mkdir /usr/local/buildbot/slave/rsreader/info

创建 info/admin，您需要适当地编辑它

创建 info/host，您需要适当地编辑它

请适当地编辑 /usr/local/buildbot/slave/rsreader/info 中的文件。

buildslave 配置在 /usr/local/buildbot/slave/rsreader 中

9810ch05.qxd 5/20/08 4:51 PM 第 113 页

第 5 章 **■** 为每次检入构建

**113**

$ cd /usr/local/buildbot/slave/rsreader

$ ls -F

buildbot.tac info/ Makefile.sample

$ ls -F info

admin host

`Buildbot.tac` 和 `Makefile.sample` 类似于构建主控上的那些文件。Buildbot 使用 `Buildbot.tac` 启动从机，但从机的配置也在此文件中。可以在此处更改四个配置参数。与主控一样，`Makefile.sample` 是 Buildbot 早期版本遗留下来的一个残留文件。

`info` 目录中的文件更有趣。它们都是包含发送给构建主控信息的文本文件。`info/admin` 包含此 Buildbot 管理员的姓名和电子邮件地址，而 `info/host` 包含从机的描述。

`info/admin` 的默认值是 Your Name Here <admin@youraddress.invalid> 。在我的环境中，它被设置为 Jeff Younker <buildmaster@theblobshop.com> 。`slave-lnx01` 的 `info/host` 文件中的描述是 `Produces pure Python 2.5 builds`。`info/host` 只是一个文本文件，其中的信息是为了让您以及所有使用您构建系统的人的生活更美好、更清晰，因此请使描述简洁且信息丰富。完成这些更改后，就可以启动客户端了。

$ buildbot start /usr/local/buildbot/slave/rsreader

跟踪 twistd.log 直到启动完成..

2007/11/27 02:18 -0700 [-] 日志已打开。

2007/11/27 02:18 -0700 [-] twistd 2.5.0 (/usr/bin/python 2.5.0) 正在启动 2007/11/27 02:18 -0700 [-] reactor 类: **➥**

<class 'twisted.internet.selectreactor.SelectReactor'>

2007/11/27 02:18 -0700 [-] 正在加载 buildbot.tac...

2007/11/27 02:18 -0700 [-] 正在创建 BuildSlave

2007/11/27 02:18 -0700 [-] 已加载。

2007/11/27 02:18 -0700 [-] 正在启动工厂 <buildbot.slave.bot.BotFactory**➥**

instance at 0xa0e484c>

2007/11/27 02:18 -0700 [broker,client] 来自主控的消息：已连接

buildslave 似乎已（重新）正确启动。

构建从机已启动并连接到构建主控，您可以在图 5-3 的瀑布显示中看到这一点。

![Image 55](img/index-138_1.jpg)

9810ch05.qxd 5/20/08 4:51 PM 第 114 页

**114**

第 5 章 **■** 为每次检入构建

**图 5-3.** *从机已成功连接到主控。*

此时，已建立基本连接，可以使用命令 `buildbot sendchange` 触发构建：

$ buildbot sendchange --master buildmaster:4484 -u jeff -n 30 setup.py change sent successfully

文件名是任意的，但使用 `-n` 指定的变更号（本例中为 30）则不是。项目分支（本例中为 `rsreader/trunk`）必须在此修订版存在，否则构建将失败。

瀑布显示立即显示已收到变更，并显示一个倒计时器，直到构建开始。在此窗口中提交的任何变更都将重置计时器。如图 5-4 所示。

当消息正在运行时，步骤以黄色呈现。一旦完成，步骤以绿色呈现。如果步骤失败，它将变为红色，如果遇到异常，它将变为紫色。一旦计时器到期，构建运行，从机回显其消息。输出如图 5-5 所示，从构建步骤链接。

![Image 56](img/index-139_1.jpg)

![Image 57](img/index-139_2.jpg)

9810ch05.qxd 5/20/08 4:51 PM 第 115 页

第 5 章 **■** 为每次检入构建

**115**

**图 5-4.** *第一次构建已被触发。*

**图 5-5.** *echo 步骤输出*

9810ch05.qxd 5/20/08 4:51 PM 第 116 页

**116**

第 5 章 **■** 为每次检入构建

关于步骤的信息以蓝色呈现，实际输出以黑色呈现。很明显，关于步骤的信息远多于实际输出：

•   构建步骤运行的命令显示在第一行。
•   随后是当前工作目录。它指示命令从何处运行。
•   显示了完整的 shell 环境。不正确的环境设置是构建错误的常见来源，因此记录并获取此信息有助于调试构建问题。
•   命令的输出位于环境之后。本例中只有一行。
•   命令的退出代码最后显示。与任何 UNIX shell 命令一样，0 表示成功。

**连接源代码控制**

构建主控和构建从机现在位于不同的主机上。它们都需要访问 Subversion 仓库。到目前为止，Subversion 是通过文件系统直接访问的，但这将不再有效。然而，这并非一个简单的选择。Subversion 可以通过多种令人眼花缭乱的方法进行远程访问。仓库可以通过 Subversion 网络服务器、通过 WebDAV 和 Apache Web 服务器，或者通过隧道传输（如 SSH）来访问。列举每种方法的优缺点本身就可以构成一章的内容。

我将选择一对方法并坚持使用它们，但如果您想要更多信息，我建议您查阅 Daniel Berlin 和 Garrett Rooney 合著的 *Practical Subversion, Second Edition*（Apress，2006 年）。好消息是，如果您选择另一种方法，那么客户端的更改只不过是更改一个 URL。

在本书的其余部分，我将选择将 `svnserve` 作为守护进程运行以提供只读访问，以及通过 SSH 使用 `svnserve` 进行写访问的组合。这是一种常见配置，任何人都可以匿名检出文件，但提交更改需要登录，因此需要身份验证。

提交者需要在 Subversion 服务器上拥有帐户，并对 Subversion 仓库具有写访问权限。授权通过组权限完成。仓库树对 Subversion 组是可写的，所有提交者都是该组的成员。在本书中，该组将被命名为 `svn`。

通过 SSH 使用 `svnserve` 创建的文件归提交者所有，但它们必须对 Subversion 组可写。`svnserve` 会设置适当的权限，但这些权限会受到用户 `umask` 的影响。`umask` 在写入文件时会关闭选定的权限。

通常情况下，用户的默认 `umask` 会关闭组的写权限，因此有必要覆盖它。

您可以通过一个替换 `svnserve` 的包装脚本来实现这一点。包装脚本将 `umask` 设置为 002（这会关闭其他人的写权限），并调用原始的 `svnserve`，同时传递它收到的所有参数：

$ sudo mv /usr/local/bin/svnserve /usr/local/bin/svnserve-stock

$ sudo vi /usr/local/bin/svnserve

9810ch05.qxd 5/20/08 4:51 PM 第 117 页

第 5 章 **■** 为每次检入构建

**117**

... 如下设置文件 ...

$ cat /usr/local/bin/svnserve

#!/bin/sh

umask 002

exec /usr/local/bin/svnserve-stock "$@"

$ sudo chmod a+x /usr/local/bin/svnserve

现在，您将创建用户 `svn` 并更改 Subversion 仓库的所有权和权限。请记住，仓库位于 `/usr/local/svn/repos`。

$ sudo /usr/sbin/useradd svn

$ sudo chown svn:svn /usr/local/svn/repos

$ sudo chmod g+rw /usr/local/svn/repos

您现在可以启动 Subversion 服务器。`--daemon` 选项告诉服务器作为守护进程启动。`-r` 选项告诉它在哪里找到仓库。它必须从 Subversion 用户的帐户启动。

$ sudo -u svn /usr/local/bin/svnserve --daemon -r /usr/local/svn/repos Subversion 服务器现在正在监听端口 3690 上的请求。Subversion 客户端使用
file:/// URLs 访问 本地文件系统，并使用 svn:// URLs 访问 `svnserve`。RSReader 项目的本地 URL 是 file:///usr/local/svn/repos/rsreader, 它映射到远程 URL svn://source/rsreader。 `source` 组件是主机名，`rsreader` 组件是相对于 Subversion 服务器根目录的路径。

您可以使用 `svn info` 命令验证状态：

$ svn info svn://source/rsreader

Path: rsreader

URL: svn://source/rsreader

Repository Root: svn://source

Repository UUID: e56658fc-2c3c-0410-b453-f6f88bcaf20d

Revision: 30

Node Kind: directory

Last Changed Author: jeff

Last Changed Rev: 30

Last Changed Date: 2007-11-20 13:38:06 -0800 (Tue, 20 Nov 2007)

最后，需要将提交者添加到 Subversion 组。在我的系统上，只需要担心两个用户：`jeff` 和 `doug`。在 Linux 系统上，`usermod` 命令将用户添加到组。

9810ch05.qxd 5/20/08 4:51 PM 第 118 页

**118**

第 5 章 **■** 为每次检入构建

$ sudo /usr/sbin/usermod -G svn jeff

$ sudo /usr/sbin/usermod -G svn doug

仓库现在已准备好通过 SSH 使用 Subversion 进行测试。此访问方法在仓库机器上运行 `svnserve`，因此它像 `file:///` 一样是本地访问协议。使用完整的目录路径，得到 `svn+ssh://source/usr/local/svn/repos/rsreader。` 从命令行测试表明该 URL 有效：

$ svn info svn+ssh://source/usr/local/svn/repos/rsreader

Password:

Path: rsreader

URL: svn+ssh://source/usr/local/svn/repos/rsreader

Repository Root: svn+ssh://source/usr/local/svn/repos

Repository UUID: e56658fc-2c3c-0410-b453-f6f88bcaf20d

Revision: 30

Node Kind: directory

Last Changed Author: jeff

Last Changed Rev: 30

Last Changed Date: 2007-11-20 13:38:06 -0800 (Tue, 20 Nov 2007)

每次新连接都会要求输入密码，但这可以通过使用 SSH 密钥来规避。设置 SSH 信任关系并不复杂，但超出了本书的范围。可以在网上找到教程，*Linux Journal* 提供了一个很好的教程，[网址为 www.linuxjournal.com/article/8759。](http://www.linuxjournal.com/article/8759)

输出表明仓库可用，但我们知道开发机器上已经有一个从旧文件 URL 检出的副本。可以放弃该副本，但如果已经进行了更改，那么这种做法是不可取的。最好有一种方法可以通知 Subversion 位置的变化。`svn switch` 命令正是这样做的。`--relocate` 选项将 URL 从一个位置映射到另一个位置，将 `file:/// URLs` 转换为 `svn+ssh:// URLs`。此步骤在开发机器上执行，而不是在 Subversion 服务器上。

$ svn switch --relocate file:/// svn+ssh://source/

Password:

Eclipse 会自动识别位置的变化。下次访问 Subversion 时，Subversive 会要求您提供凭据，但可能需要打开和关闭项目，以便 Subversive 在项目旁边正确显示新的 URL。

设置 Subversion 的最后一步是确保 `svnserve` 在主机重启时启动。与 Buildbot 一样，您可以通过在 Subversion 用户的 crontab 中添加适当的条目来实现。在我的 Subversion 服务器上，它看起来像这样：

$ sudo -u svn crontab -l

9810ch05.qxd 5/20/08 4:51 PM 第 119 页

第 5 章 **■** 为每次检入构建

**119**

@reboot /usr/local/bin/svnserve --daemon -r /usr/local/svn/repos

**使用源代码**

Subversion 仓库现在可以通过网络访问，因此构建从机现在可以获取源代码。您将 SVN 步骤添加到构建主控的 `master.cfg` 中的构建器工厂 `f1`。目前，相关部分如下所示：

from buildbot.process import factory

from buildbot.steps.shell import ShellCommand

f1 = factory.BuildFactory()

f1.addStep(ShellCommand(command="echo 'build was run'"))

SVN 构建步骤从仓库拉取代码。`baseURL` 指向 Subversion 仓库。`baseURL` 与分支连接，因此尾随斜杠很重要。按配置，此分支默认为 `trunk`。当选择 `clobber` 模式时，SVN 步骤每次都会检出全新的副本。

from buildbot.process import factory

**from buildbot.steps.source import SVN**

f1 = factory.BuildFactory()

**f1.addStep(SVN, baseURL="svn://source/rsreader/",**

**defaultBranch="trunk",**

**mode="clobber",**

**timeout=3600)**

您使用命令 `buildbot reconfig` 重新配置构建主控。这避免了重新启动 Buildbot 的需要。任何错误都将报告在 `twistd.log` 中，并且 Buildbot 将继续使用旧配置运行。

$ sudo -u build buildbot reconfig /usr/local/buildbot/master/rsreader sending SIGHUP to process 2152

2008-05-05 15:59:56-0700 [-] 正在从 /usr/local/buildbot/master 加载配置

…

重新配置似乎已成功完成。

重新配置也反映在瀑布显示中。如图 5-6 所示。

![Image 58](img/index-144_1.jpg)

![Image 59](img/index-144_2.jpg)

9810ch05.qxd 5/20/08 4:51 PM 第 120 页

**120**

第 5 章 **■** 为每次检入构建

**图 5-6.** *成功的重新配置*

如果一切配置正确，那么下一次构建将从仓库检索源代码。再次使用 `buildbot sendchange` 触发构建，并监控瀑布显示。如果一切正常，SVN 步骤将出现，一旦完成，它将变为绿色，如图 5-7 所示。

**图 5-7.** *从机成功检出代码。*

9810ch05.qxd 5/20/08 4:51 PM 第 121 页

第 5 章 **■** 为每次检入构建

**121**

成功的检出表明重新配置成功，所有参数都正确，并且构建从机可以从 Subversion 检索代码。值得注意的是，SVN 步骤中的检出消息包含修订号；在本例中是修订版 30 (r30)。

**Subversion 到 Buildbot，结束**

当变更被提交时，Subversion 应向 Buildbot 发送通知。这是通过钩子完成的。*钩子*是由 Subversion 中的事件触发的程序。这些事件是提交、锁定和修订属性更改，并且每种事件都有几个步骤的钩子。提交事件是我们感兴趣的事件。

提交过程有三个钩子。*start-commit* 钩子在创建提交事务之前被调用。*pre-commit* 钩子在创建提交事务之后但在提交之前被调用。这两个钩子都可以中止提交。*post-commit* 钩子在成功提交后被调用，它是我们感兴趣的钩子。它将仓库路径和创建的修订版作为参数，其返回码被忽略。

该钩子使用 `svn_buildbot.py` 发送通知。该程序位于 Buildbot 的 `contrib` 目录中。回想一下，您使用 `easy_install -b /tmp/bbinst buildbot` 安装了 Buildbot，这会在 `/tmp/bbinst` 中留下完整包的副本。您可以将 `svn_buildbot.py` 从那里复制到 Subversion 目录。

钩子本身存储在目录 `/usr/local/svn/repos/hooks` 中。按原样提供，该目录包含演示每个钩子如何使用的模板。post-commit 钩子被命名为 `/usr/local/svn/repos/hooks/post-commit`，并且它必须是可执行的。

$ sudo -u svn mkdir /usr/local/svn/bin

$ sudo -u svn cp /tmp/bbinst/buildbot/contrib/svn_buildbot.py**➥**

/usr/local/svn/bin/

$ sudo -u svn vi /usr/local/svn/repos/hooks/post-commit

...一些编辑...

$ sudo -u svn chmod a+x /usr/local/svn/repos/hooks/post-commit

$ cat /usr/local/svn/repos/hooks/post-commit

#!/bin/sh

REPOS="$1"

REV="$2"

MASTER=buildmaster

PORT=4484

/usr/local/svn/bin/svn_buildbot.py --repository "$REPOS" \

--revision "$REV" \

--bbserver $MASTER \

--bbport $PORT

![Image 60](img/index-146_1.jpg)

9810ch05.qxd 5/20/08 4:51 PM 第 122 页

第 5 章 **■** 为每次检入构建

**122**

最后一步是通过向代码行提交一个变更来测试钩子，然后在瀑布显示上检查结果，如图 5-8 所示。这是在开发机器上完成的：

$ cat " " >>

setup.py

$ svn commit -m "Just a minor change to trigger a build"

Password:

Sending setup.py

Transmitting file data .

Committed revision 31.

**图 5-8.** *构建已由 Subversion 提交成功触发。*

**每个构建器一个 Python**

我已经有一段时间没提这个了，所以我再说一遍。目标是每次都产生一个干净的构建。这需要从 Python 安装中移除所有包和已安装的脚本。

防止构建器相互干扰的最简单方法是为每个构建器提供自己的解释器。有些人可能不同意我的观点，但磁盘空间很便宜，而且清理过程简单且易于自动化。

Python 被安装到构建从机的根目录中。Python 版本被显式命名，以便可以在同一个构建从机中安装多个 Python 版本。在本例中，Python 构建前缀将是 `/usr/local/buildbot/slave/rsreader/full-py2.5/python2.5`。

9810ch05.qxd 5/20/08 4:51 PM 第 123 页

第 5 章 **■** 为每次检入构建

**123**

不跟踪次要版本是一个有意识的选择。如果到了 Python 次要修订版变得重要的地步，那么我会跟踪它们。

$ [curl -L -o Python-2.5.1.tgz http://www.python.org/ftp/**➥**](http://www.python.org/ftp/�)

python/2.5.1/Python-2.5.1.tgz

% Total % Received % Xferd Average Speed Time Time Time Current Dload

Upload Total Spent Left Speed

100 10.5M 100 10.5M 0 0 31388 0 0:05:52 0:05:52 --:--:-- 49899

$ tar xvfz Python-2.5.1.tgz

Python-2.5.1/

Python-2.5.1/Python/

...

Python-2.5.1/pyconfig.h.in

Python-2.5.1/install-sh

$ cd Python-2.5.1

$ ./configure --prefix=/usr/local/buildbot/slave/rsreader/full-py2.5/python2.5

checking MACHDEP... linux2

checking EXTRAPLATDIR...

*... 几分钟过去了 ...*

creating Modules/Setup.local

creating Makefile

$ make

gcc -pthread -c -fno-strict-aliasing -DNDEBUG -g -O3 -Wall**➥**

-Wstrict-prototypes -I. -I./Include -DPy_BUILD_CORE**➥**

-o Modules/python.o ./Modules/python.c

*... 又过了几分钟 ...*

changing mode of build/scripts-2.5/idle from 664 to 775

changing mode of build/scripts-2.5/smtpd.py from 664 to 775

$ make test

case $MAKEFLAGS in \

*-s*) CC='gcc -pthread' LDSHARED='gcc -pthread -shared' **➥**

OPT='-DNDEBUG -g -O3 -Wall -Wstrict-prototypes' ./python -E

...

test_timeout test_urllib2net test_urllibnet test_winreg

test_winsound test_zipfile64

9810ch05.qxd 5/20/08 4:51 PM 第 124 页

**124**

第 5 章 **■** 为每次检入构建

$ make install

/usr/bin/install -c python /usr/local/buildbot/slave/rsreader/full-py2.5/**➥**

python2.5/bin/python2.5

if test -f libpython2.5.so; then \

...

/usr/bin/install -c -m 644 ./Misc/python.man \

/usr/local/buildbot/slave/rsreader/python2.5/man/man1/python.1

**最后，一个真正的构建成功了**

构建是使用 `Compile` 步骤生成的。`Compile` 步骤将运行语句 `python setup.py build`，就像从命令行运行一样。但是，它应该使用上一节中安装的私有 Python 解释器。绝对路径是不可行的。构建客户端将来可能会重新排列，或者可能被其他人出于充分的理由重新定位到其他地方，因此应使用相对路径。需要记住的路径很多，因此它们在表 5-1 中进行了总结。

**表 5-1.** *从机上使用的路径*

**路径**

**描述**

/usr/local/buildbot/slave/rsreader

构建从机的根目录

/usr/local/buildbot/slave/rsreader/

在 `master.cfg` 中定义的*构建器*目录

full-py2.5

/usr/local/buildbot/slave/rsreader/

构建器工厂运行的*构建*目录

full-py2.5/build

/usr/local/buildbot/slave/rsreader/

从机的本地 Python 2.5 安装

full-py2.5/python2.5

/usr/.../full-py2.5/python2.5/bin/python

Python 解释器

/usr/.../full-py2.5/python2.5/lib/

本地安装的包

python2.5/site-packages

/usr/.../full-py2.5/python2.5/site-bin

本地安装的可执行文件

../python2.5/bin/python

从构建目录到解释器的相对路径

../python2.5/lib/python2.5/site-packages

从构建目录到本地安装的包的相对路径

../python2.5/site-bin

从构建目录到本地安装的可执行文件的相对路径

SVN 步骤将代码检出到相对于从机目录的目录 `full-py2.5/build` 中。构建器目录 `full-py2.5` 在 `master.cfg` 的构建器定义中指定，最后一个子目录始终是 `build`。构建器在此目录中执行。

从构建目录到本地安装的 Python 2.5 解释器的相对路径是 `../python2.5/bin/python`。

![Image 61](img/index-149_1.jpg)

9810ch05.qxd 5/20/08 4:51 PM 第 125 页

第 5 章 **■** 为每次检入构建

**125**

添加新步骤后，`master.cfg` 的相关部分如下所示： from buildbot.process import factory

from buildbot.steps.source import SVN

**from buildbot.steps.shell import Compile**

f1 = factory.BuildFactory()

f1.addStep(SVN, baseURL="svn://repos/rsreader/",

defaultBranch="trunk",

mode="clobber",

timeout=3600)

**f1.addStep(Compile, command=["../python2.5/bin/python",**

**"./setup.py",**

**"build"])**

您重新配置 Buildbot 并使用 `buildbot sendchange` 触发构建，该变更反映在瀑布显示中。图 5-9 显示了完成的构建。

**图 5-9.** *构建步骤成功。*

**安装构建**

`Install` 步骤将生成可执行文件。默认情况下，这些可执行文件将与 Python 解释器和其他标准工具一起放置到本地 Python bin 目录中。构建将需要移除生成的产品——然而，将它们与预先存在的工具分开是有问题的。幸运的是，您可以使用 `--install-script` 选项为可执行文件指定不同的目录。对于包来说，这不是问题，因为它们被安装到 `site-packages` 中。它不包含标准的 Python 文件，因此可以毫无顾虑地清理。

9810ch05.qxd 5/20/08 4:51 PM 第 126 页

**126**

第 5 章 **■** 为每次检入构建

from buildbot.process import factory

from buildbot.steps.source import SVN

**from buildbot.steps.shell import Compile, ShellCommand**

f1 = factory.BuildFactory()

f1.addStep(SVN, baseURL="svn://repos/rsreader/",

defaultBranch="trunk",

mode="clobber",

timeout=3600)

**f1.addStep(ShellCommand, command=["mkdir",**

**"../python2.5/site-bin"])**

f1.addStep(Compile, command=["../python2.5/bin/python",

"./setup.py",

"build"])

**f1.addStep(Compile, command=["../python2.5/bin/python",**

**"./setup.py",**

**"install",**

**"--install-scripts",**

**"../python2.5/site-bin"])**

图 5-9 中显示的 `Install` 步骤输出表明 `docutils` 包已安装。第二次触发构建会产生图 5-10 所示的日志。它显示 `docutils` 实际上并未安装。相反，使用了之前的安装。这似乎是一个吹毛求疵的点，但我遇到过很多情况，干净的安装会因某种原因失败，但后续安装却会成功。简单地告诉您的客户“只需重新安装，它就会工作”并不是一个可接受的答案。每次构建都应该产生一个干净的结果。

构建代码可以工作，但变得混乱。构建代码将与应用程序一样长期存在——甚至可能更长。人们倾向于忽视构建配置和构建代码。正常的编程实践没有被应用，最终代码在忽视的重压下腐烂。如果变更很小，那么对构建代码进行更改很容易，而保持变更小的关键是认识到需要时就进行更改。

指向 python 的路径和指向 site-bin 目录的路径都被重复了。我们将把它们提取为常量。这是重构——改变代码结构以提高可读性和可维护性，而不改变其功能。最好在代码可测试时进行重构。幸运的是，构建配置代码有一个内置的测试和测试工具，即构建系统本身。如果您无法进行构建，那么您的配置更改就是错误的。

from buildbot.process import factory

from buildbot.steps.source import SVN

from buildbot.steps.shell import Compile, Install, ShellCommand

**python = "../python2.5/bin/python"**

**site_bin = "../python2.5/site-bin"**

9810ch05.qxd 5/20/08 4:51 PM 第 127 页

第 5 章 **■** 为每次检入构建

**127**

f1 = factory.BuildFactory()

f1.addStep(SVN, baseURL="svn://repos/rsreader/",

defaultBranch="trunk",

mode="clobber",

timeout=3600)

**f1.addStep(ShellCommand, command=["mkdir", build_bin])**

**f1.addStep(Compile, command=[python, "./setup.py", "build"])** **f1.addStep(Compile, command=[python, "./setup.py", "install",**

**"--install-scripts", site-bin])**

在这里，我们保存 `master.cfg`，重新配置 Buildbot，并触发构建。结果相同，这既好又坏。好是因为我们已经验证了您的更改，并且它们按预期工作。坏是因为旧的构建仍然安装着，因此必须移除并重新创建安装目录 `python2.5/lib/2.5/site-packages` 和 `python2.5/site-bin`。

from buildbot.process import factory

from buildbot.steps.source import SVN

from buildbot.steps.shell import Compile, ShellCommand

**python = "../python2.5/bin/python"**

**site_bin = "../python2.5/site-bin"**

**site_pkgs = "../python2.5/lib/python2.5/site-packages"**

f1 = factory.BuildFactory()

f1.addStep(SVN, baseURL="svn://repos/rsreader/",

defaultBranch="trunk

mode="clobber",

timeout=3600)

**f1.addStep(ShellCommand, command=["rm", "-rf", site_pkgs])** **f1.addStep(ShellCommand, command=["mkdir", site_pkgs])**

**f1.addStep(ShellCommand, command=["rm", "-rf", site_bin])** f1.addStep(ShellCommand, command=["mkdir", site_bin])

f1.addStep(Compile, command=[python, "./setup.py", "build"]) f1.addStep(Compile, command=[python, "./setup.py", "install",

"--install-scripts", site_bin])

再一次，我们保存更改，重新配置 Buildbot，并触发构建。瀑布显示如图 5-10 所示。它清晰地显示了新步骤和最后步骤的输出——很明显，这些包是全新安装的。

![Image 62](img/index-152_1.jpg)

9810ch05.qxd 5/20/08 4:51 PM 第 128 页

**128**

第 5 章 **■** 为每次检入构建

**图 5-10.** *一个完整的干净构建*

**支持 Python 2.4 构建**

本章的最终目标是同时支持 Python 2.4 和 Python 2.5，我们非常接近了。必须安装 Python 2.4，添加一个新的调度器，并定义一个新的构建器。主控配置也必须在此过程中进行重构。

安装 Python 2.4 与安装 Python 2.5 完全类似。它被放置在一个名为 `python2.4` 的目录中，直接位于从机的根目录下。将新目录提供给 `./configure` 步骤是过程中唯一的更改。

$ curl -L -o Python-2.4.4.tgz [`www.python.org/ftp/python/2.4.4/**➥**`](http://www.python.org/ftp/python/2.4.4/�)

Python-2.4.4.tgz

% Total % Received % Xferd Average Speed Time Time Time Current Dload

Upload Total Spent Left Speed

100 10.5M 100 10.5M 0 0 31388 0 0:05:52 0:05:52 --:--:-- 49899

$ tar xvfz Python-2.4.4.tgz

Python-2.4.4/

Python-2.4.4/Python/

...

Python-2.4.4/pyconfig.h.in

Python-2.4.4/install-sh

9810ch05.qxd 5/20/08 4:51 PM 第 129 页

第 5 章 **■** 为每次检入构建

**129**

$ cd Python-2.4.4

$ **./configure --prefix=/usr/local/buildbot/slave/rsreader/full-py2.4/python2.4**

checking MACHDEP... linux2

checking EXTRAPLATDIR...

*... 几分钟过去了 ...*

creating Modules/Setup.local

creating Makefile

$ make; make test; make install

gcc -pthread -c -fno-strict-aliasing -DNDEBUG -g -O3 -Wall**➥**

-Wstrict-prototypes -I. -I./Include -DPy_BUILD_CORE**➥**

-o Modules/python.o ./Modules/python.c

*... 又过了几分钟 ...*

changing mode of build/scripts-2.4/idle from 664 to 775

changing mode of build/scripts-2.4/smtpd.py from 664 to 775

对于一个新的构建器，必须做三件事。首先，必须创建生成它的工厂。然后，必须使用该工厂创建它。最后，必须调度该构建器。在这种情况下，该过程几乎等同于复制 Python 2.5 的定义并将版本号更改为 2.4，尽管在此过程中需要创建一些新的常量。

对于调度器和构建器部分，清晰度与可维护性的比率明显倾向于复制。同样明显的是，清晰度与可维护性的比率反对复制构建器工厂定义。它使常量和行数翻倍。如果修改了构建过程，则需要在两个地方进行修改，我保证在本章结束之前它会被修改。在这里进行重构有很多好处。

您将把构建器工厂封装在一个函数中。该函数将 Python 版本作为其参数，并将返回该 Python 版本的构建器工厂。在此过程中，您将把许多常量提取到函数中。

更改分两部分进行。您将重构构建器和构建器工厂并进行测试。然后添加新的 2.4 构建器和调度器。这隔离了每一步的更改，使调试变得容易得多。

####### 构建器

from buildbot.process import factory

from buildbot.steps.source import SVN

from buildbot.steps.shell import Compile, ShellCommand

**def python_(version):**

**return "../python%s/bin/python" % version**

**def site_bin_(version):**

**return "../python%s/site-bin" % version**

9810ch05.qxd 5/20/08 4:51 PM 第 130 页

**130**

第 5 章 **■** 为每次检入构建

**def site_pkgs_(version):**

**subst = {'v': version}**

**path = "../python%(v)s/lib/python%(v)s/site-packages"**

**return path % subst**

**def pythonBuilder(version):**

**python = python_(version)**

**site_bin = site_bin_(version)**

**site_pkgs = site_pkgs_(version)**

**f** = factory.BuildFactory()

**f**.addStep(SVN, baseURL="svn://repos/rsreader/",

defaultBranch="trunk",

mode="clobber",

timeout=3600)

**f**.addStep(ShellCommand, command=["rm", "-rf", site_pkgs]) **f**.addStep(ShellCommand, command=["mkdir", site_pkgs]) **f**.addStep(ShellCommand, command=["rm", "-rf", site_bin]) **f**.addStep(ShellCommand, command=["mkdir", site_bin]) **f**.addStep(Compile, command=[python, "./setup.py", "build"]) **f**.addStep(Compile, command=[python, "./setup.py", "install",

"--install-scripts", site_bin])

**return f**

b1 = {'name': "buildbot-full-py2.5",

'slavename': "rsreader-linux",

'builddir': "full-py2.5",

'factory': **pythonBuilder('2.5'),**

}

您现在已将构建器工厂参数化。重新配置和重建验证了它是否正常工作。现在您已经进行了这些更改，可以添加 Python 2.4 构建器了。您将添加调度，定义构建器，并将构建器添加到 `builders` 属性：

####### 调度器

from buildbot.scheduler import Scheduler

c['schedulers'] = []

c['schedulers'].append(Scheduler(name="rsreader under python 2.5", branch=None,

treeStableTimer=60,

builderNames=["buildbot-full-py2.5"]))

**c['schedulers'].append(Scheduler(name="rsreader under python 2.4",** **branch=None,**

**treeStableTimer=60,**

**builderNames=["buildbot-full-py2.4"]))**

![Image 63](img/index-155_1.jpg)

9810ch05.qxd 5/20/08 4:51 PM 第 131 页

第 5 章 **■** 为每次检入构建

**131**

...

####### 构建器

...

b1 = {'name': "buildbot-full-py2.5",

'slavename': "rsreader-linux",

'builddir': "full-py2.5",

'factory': pythonBuilder('2.5'),

}

**b2 = {'name': "buildbot-full-py2.4",**

**'slavename': "rsreader-linux",**

**'builddir': "full-py2.4",**

**'factory': pythonBuilder('2.4'),**

**}**

c['builders'] = **[b1, b2]**

这次当您运行构建时，第二个构建器会出现在第二列中，如图 5-11 所示。

**图 5-11.** *同时进行 Python 2.4 和 2.5 构建*

9810ch05.qxd 5/20/08 4:51 PM 第 132 页

**132**

第 5 章 **■** 为每次检入构建

第二个构建器与第一个并行执行。存在一些立即显而易见的差异。在 2.4 下，构建步骤花费的时间比在 2.5 下长得多。如果您查看日志，原因应该很快变得清晰：`ez_setup.py` 没有使用本地提供的 Setuptools 副本；它正在从网络下载 Setuptools。

**确保本地依赖处理**

在第 6 章（关于单元测试）中，我将介绍一个名为 Nose 的包。它将成为 RSReader 的必需依赖项。现在添加它让我有机会演示如何将依赖项限制为本地安装。这是通过 `easy_install` 的 `--allow-hosts` 选项完成的。如果定义了该选项，则 `easy_install` 只会从主机名与其模式匹配的服务器下载 eggs。如果模式为 `"None"`，则没有主机匹配，因此这有效地阻止了所有外部访问。

Setuptools 的 `install` 命令会调用 `easy_install` 来处理缺失的依赖项。是 `easy_install` 命令遵守 `allow-hosts` 选项。不幸的是，`install` 对 `--allow-hosts` 选项一无所知，并且没有办法直接从 `install` 将该选项传递给 `easy_install`。但是，可以在项目的 `setup.cfg` 文件中指定它。

构建服务器应始终强制执行此选项以捕获缺失的包。它可以设置在代码行内的 `setup.cfg` 中——事实上它可能总是如此——但如果它被移除，那么 `install` 将静默地从网络检索包。相反，我们将在每次构建开始之前使用命令 `setup.py setopt` 来固定该值：

f = factory.BuildFactory()

f.addStep(SVN, baseURL="svn://repos/rsreader/",

defaultBranch="trunk",

mode="clobber",

timeout=3600)

f.addStep(ShellCommand, command=["rm", "-rf", site_pkgs]) f.addStep(ShellCommand, command=["mkdir", site_pkgs])

f.addStep(ShellCommand, command=["rm", "-rf", site_bin]) f.addStep(ShellCommand, command=["mkdir", site_bin])

**f.addStep(ShellCommand,**

**command=[python, "./setup.py", "setopt",**

**""--command", "easy_install",**

**"--option", "allow-hosts",**

**"--set-value", "None"])**

f.addStep(Compile, command=[python, "./setup.py", "build"]) f.addStep(Compile, command=[python, "./setup.py", "install",

"--install-scripts", site_bin])

与往常一样，当您进行更改时，应该执行测试构建。请记住，目标是确保在缺少必需包时构建失败。为了检查这一点，您向项目的 `setup.py` 文件添加一个需求，而不在项目的 `thirdparty` 目录中提供该包。

![Image 64](img/index-157_1.jpg)

9810ch05.qxd 5/20/08 4:51 PM 第 133 页

第 5 章 **■** 为每次检入构建

**133**

install_requires = [

'docutils == 0.4',

**'nose == 0.10.0',**

],

您将此更改提交到 Subversion，它会自动触发构建。安装步骤失败，如图 5-12 所示。失败步骤的输出表明无法在本地找到该包。正如所料，缺少包会导致构建失败。

**图 5-12.** *当依赖项缺失时，Install 步骤失败。*

您从 [`somethingaboutorange.com/mrl/projects/nose/`](http://somethingaboutorange.com/mrl/projects/nose) 下载 `nose-0.10.0.tar.gz`，并将压缩存档检入 `thirdparty` 目录。您提交更改，构建会自动进行。这次构建成功，如图 5-13 所示。

![Image 65](img/index-158_1.jpg)

9810ch05.qxd 5/20/08 4:51 PM 第 134 页

第 5 章 **■** 为每次检入构建

**134**

**图 5-13.** *当添加依赖包时，Install 步骤成功。*

**保持外观**

瀑布显示详细记录了每个步骤的名称。这些详细信息可以从每个步骤的输出中获得。瀑布显示中呈现的信息应该一目了然。唯一含义立即清晰的步骤是 `Compile`。

为每个步骤呈现的描述应该同样简洁和精确。

您可以通过修改每个构建步骤中的一对关键字属性来实现这一点。`description` 关键字中包含的消息在步骤进行时显示，而 `descriptionDone` 关键字中包含的消息在步骤完成时显示。

我们可以将这些关键字添加到每个步骤中，以提高瀑布显示的清晰度：

9810ch05.qxd 5/20/08 4:51 PM 第 135 页

第 5 章 **■** 为每次检入构建

**135**

f = factory.BuildFactory()

f.addStep(SVN, baseURL="svn://repos/rsreader/",

defaultBranch="trunk",

mode="clobber",

timeout=3600)

**f.addStep(ShellCommand,**

**command=["rm", "-rf", site_pkgs],**

**description="removing old site-packages",**

**descriptionDone="site-packages removed")**

**f.addStep(ShellCommand,**

**command=["mkdir", site_pkgs],**

**description="creating new site-packages",**

**descriptionDone="site-packages created")**

**f.addStep(ShellCommand,**

**command=["rm", "-rf", site_bin],**

**description="removing old site-bin",**

**description="site-bin removed")**

**f.addStep(ShellCommand,**

**command=["mkdir", site_bin],**

**description="creating new site-bin",**

**descriptionDone="site-bin created")**

**f.addStep(ShellCommand,**

**command=[python, "./setup.py", "setopt",**

**""--command", "easy_install",**

**"--option", "allow-hosts",**

**"--set-value", "None"],**

**description="Setting allow-hosts to None",**

**descriptionDone="Allow-hosts set to None")**

**f.addStep(Compile, command=[python, "./setup.py", "build"])** **f.addStep(ShellCommand,**

**command=[python, "./setup.py", "install",**

**"--install-scripts", site_bin],**

**description="Installing",**

**descriptionDone="Installed")**

return f

生成的瀑布显示如图 5-14 所示。标签更加简洁和信息丰富，生成的显示占用更少的空间。当使用多个构建器时，这可能成为一个重要因素。它也给我一种温暖、模糊的感觉，这很重要。

![Image 66](img/index-160_1.jpg)

9810ch05.qxd 5/20/08 4:51 PM 第 136 页

第 5 章 **■** 为每次检入构建

**136**

**图 5-14.** *更易读的步骤描述*

**总结**

使用外部构建系统可以轻松实现干净、可重复的构建。Buildbot 就是这样一个系统。一个 Buildbot 系统由四个组件组成：Subversion 服务器、Buildbot 主控、一个或多个 Buildbot 从机以及开发环境。一个可远程访问的 Subversion 仓库允许将这些角色分布到多台主机上。

Buildbot 是在 Twisted 之上实现的。Buildbot 和 Twisted 必须安装在 Buildbot 主控、Buildbot 从机和 Subversion 仓库服务器上。没有必要将其安装在开发人员的机器上。Subversion 仓库在代码提交时触发构建。这是通过一个 post-commit 钩子完成的。

*构建主控*控制和配置*构建从机*，即执行构建的机器。Buildbot 主控通过*变更源*了解未处理的变更。当满足某些条件时，*调度器*会触发构建器。一个*构建器*将一个*构建器工厂*和一个构建从机联系在一起，并定义一个将执行构建的目录。构建器工厂生成执行构建的步骤，而*构建步骤*是执行构建的一个步骤的动作。

构建步骤包括诸如从仓库同步源代码、编译应用程序以及安装编译后的应用程序等操作。

9810ch05.qxd 5/20/08 4:51 PM 第 137 页

第 5 章 **■** 为每次检入构建

**137**

我讨论的系统使用每个构建器一个 Python 的安装。这允许构建系统在执行新构建时完全移除所有已安装的包和可执行文件，并且这样做不会影响系统的其余部分。这允许构建验证完全干净的安装是自包含的。

Buildbot 还有其他可以配置的功能。其中包括为每个构建运行单元测试的能力。我还没有演示这一点，但我将在下一章中演示，该章涵盖了单元测试的基础知识。

9810ch05.qxd 5/20/08 4:51 PM 第 138 页

9810ch06.qxd 5/22/08 4:20 PM 第 139 页

第 6 章

测试：马与车

**本**章描述单元测试和测试驱动开发（TDD）；它主要关注支持这些实践的基础设施。我将向您介绍这些实践本身，但仅限于理解基础设施所需的程度。在此过程中，我将介绍最原始的敏捷设计风格，并引导您为第 5 章中介绍的 RSReader 应用程序开发一套验收测试。这为第 7 章奠定了基础，我们将在第 7 章中探讨 TDD 过程和所涉及的各个技术。

所有这些都引出了一个问题：“什么是单元测试？”单元测试在隔离于组装系统的情况下验证程序小部分的行为。单元测试分为两大类：程序员测试和客户测试。它们测试的内容将它们区分开来。

*程序员测试*证明代码做了程序员期望它做的事情。它们验证代码是否工作。它们通常验证单个方法在隔离环境中的行为，并深入探究代码的机制。它们仅供开发人员使用，不应与客户测试混淆。

*客户测试*（也称为验收测试）证明代码的行为符合客户的期望。它们验证代码是否正确工作。它们通常在类和完整接口的级别上验证行为。它们通常不指定*如何*获得结果；而是关注*什么*结果被获得。它们不一定由程序员编写，而是由开发链中的每个人使用。开发人员使用它们来验证他们正在构建正确的东西，而客户使用它们来验证正确的东西已被构建。

在一个完美的世界里，规范将作为客户测试被接收。唉，在我们不完美的世界里，这并不经常发生。相反，开发人员需要与客户一起充实程序的设计。设计被接收为最粗略的描述，并进行对话，从而产生用于制定客户测试的详细信息。

单元测试可以与其他类型的测试进行对比。这些其他类型属于功能测试和性能测试的范畴。

*功能测试*验证完整的应用程序是否按预期运行。功能测试通常由 QA 部门执行。在敏捷环境中，QA 过程直接集成到开发过程中。它验证客户看到的内容，并检查由涌现行为、真实数据集或长时间运行导致的错误。

**139**

9810ch06.qxd 5/22/08 4:20 PM 第 140 页

**140**

第 6 章 **■** 测试：马与车

功能测试只关心应用程序的内部构造，只要它影响到应用程序级别的行为。测试人员不关心应用程序是否是由一群醉酒的猴子在 IBM Selectric 打字机上打字，然后通过一组调校不良的模拟合成器，最后才被转储到源代码仓库中编写的。事实上，一些测试人员可能会争辩说，这个过程会产生更好的结果。

功能测试分为四大类：探索性测试、验收测试、集成测试和性能测试。*探索性测试*寻找新的错误。这是一门富有创造性和虐待狂的学科，需要创造性的思维方式和深度的悲观主义。有时它涉及测试人员猛击应用程序，直到他们找到一些揭示未注意到的错误的意外情况。有时它涉及定位和重现从现场报告的错误。这是一个交互式的发现过程，以描述所发现错误的测试用例结束。

*验收测试*验证程序是否满足客户的期望。验收测试是与客户一起编写的，客户提供领域特定的知识，开发人员提供具体的实现。在最好的情况下，它们取代了正式的需求、技术设计文档和测试计划。它们将在第 11 章中详细介绍。

*集成测试*验证系统的组件在组合时是否正确交互。集成测试不一定是应用程序的端到端测试，而是验证比单个单元更大的块。工具和技术大量借鉴了单元测试和验收测试，验收和单元测试套件中的许多测试通常可以被描述为集成测试。

*回归测试*验证先前由探索性测试发现的错误是否已修复，或者是否未被重新引入。回归测试本身就是探索性测试的产物。回归测试通常是自动化的。测试覆盖率很广，整个测试套件会频繁地针对构建运行。

*性能测试*是功能测试的另一个大类。它关注实时系统的整体资源利用率，并关注与已部署资源的交互。它是在一个尽可能接近生产环境的稳定系统上完成的。性能测试是一个总括性术语，包含三种不同但密切相关的测试。第一种是性能测试人员自己所指的性能测试。另外两种是压力测试和负载测试。性能测试的目标不是发现错误，而是发现并消除瓶颈。它还为未来的回归测试建立基线。

*负载测试*将系统推向极限。向系统提供极端但预期的负载。使其长时间运行，并观察性能。负载测试也称为容量测试或耐力测试。目标不是破坏系统，而是观察它在极端条件下的反应。

*压力测试*将系统推向其极限之外。压力测试试图通过向系统提供荒谬的大任务或禁用部分系统来压倒系统。一个 50 GB 的电子邮件附件可能会被发送到一个只有 25 GB 存储空间的系统，或者数据库可能在事务中间被关闭。这种疯狂是有方法的：确保可恢复性。可恢复的系统会优雅地失败和恢复，而不是灾难性地崩溃。这个特性对于在线系统很重要。

遗憾的是，性能测试不在本书的范围内。功能测试，特别是验收测试，将在第 11 章中得到应有的重视。

9810ch06.qxd 5/22/08 4:20 PM 第 141 页

第 6 章 **■** 测试：马与车

**141**

**单元测试**

本章的重点是程序员测试。从现在开始，我将互换使用术语*单元测试*和*程序员测试*。如果我需要引用客户测试，我会明确地命名它们。

那么为什么要进行单元测试？简而言之，单元测试让您的生活更轻松。您将花更少的时间调试和编写文档，并且它会产生更好的设计。这些都是广泛的声明，所以我将花一些时间来支持它们。

当错误的位置不容易推断时，开发人员会求助于调试。广泛的单元测试分别测试系统的组件。这捕获了许多原本会在系统较低层被较高层调用时出现的错误。测试严格地测试代码模块的功能，同时以细粒度运行，以暴露错误的位置，而无需诉诸调试器。

这并不意味着调试器无用或多余，而是它们使用频率较低，使用场景更少。调试器成为一种探索性工具，用于创建缺失的单元测试和定位集成缺陷。

单元测试通过指定方法的输入和输出来记录意图。它们指定了异常情况和预期行为，并概述了每个方法如何与系统的其余部分交互。只要测试保持最新，它们将始终与它们声称要描述的软件相匹配。与其他形式的文档不同，这种一致性可以通过自动化来验证。

也许最牵强的说法是单元测试改进了软件设计。大多数程序员在看到好的设计时都能识别出来，尽管他们可能无法阐明它为什么好。什么构成了好的设计？好的设计是高内聚和低耦合的。

内聚试图衡量一个软件模块的聚焦程度。一个模块，其中每个函数或方法专注于完成单个任务的一部分，并且该模块作为一个整体对紧密相关的数据集执行单个明确定义的任务，被称为高内聚。高内聚促进了封装，但它通常会导致方法之间的高耦合。

耦合涉及模块之间的连接。在低耦合系统中，模块之间的交互很少，每个模块只依赖于少数其他模块。引入这些依赖关系的点通常是显式的。对象被传递给方法和函数，而不是被硬编码。这限制了“涟漪效应”，即对一个模块的更改会导致对许多其他模块的更改。

单元测试通过在编写软件时使糟糕设计的成本对程序员显式化来改进设计。具有低内聚和高耦合的复杂软件比具有高内聚和低耦合的简单软件需要更多的测试。没有单元测试，糟糕设计的成本由 QA、运维和客户承担。有了单元测试，成本由程序员承担。单元测试需要时间和精力来编写，而最好的程序员是懒惰和骄傲的人。¹ 他们不想花时间编写不必要的测试。

1\. Larry Wall 将懒惰定义为一种品质，它使您付出巨大努力来减少总体能量消耗。它使您编写节省劳动力的程序，这些程序对其他人有用，并记录您所写的内容，这样您就不必回答太多关于它的问题。

9810ch06.qxd 5/22/08 4:20 PM 第 142 页

**142**

第 6 章 **■** 测试：马与车

单元测试通过测试设置的成本使低内聚可见。低内聚增加了测试中执行的设置任务的数量。在一个功能内聚的模块中，通常只需要设置几组不同的测试条件。设置这种条件的代码称为*测试夹具*。相比之下，在随机或功能内聚的模块中，需要更多的夹具。每个夹具都是必须编写的代码，以及必须花费的时间和精力。

对外部模块的依赖越多，测试所需的设置就越多，并且必须编写的测试也越多。每一类不同的输入都必须被测试，而每一类不同的输入又是另一个要编写的测试。

具有许多输入的方法通常具有复杂的逻辑，并且方法中的每条路径都必须被测试。单个执行路径需要一个测试，然后情况会变得更糟。每个 `if-then` 语句都会使测试数量增加两个。复杂的循环体增加了设置成本。方法输出的类别数量也增加了要执行的测试数量，因为必须测试每种返回的值和引发的异常。

在紧密耦合的系统中，单个测试必须引用许多模块。测试编写者花费精力为每个测试设置夹具。程序员一次又一次地面对外部依赖。测试变得丑陋，夹具激增。紧密耦合的成本变得明显。一个简单的定量分析显示了两种设计之间测试工作的差异。

考虑两个名为 `get_urls()` 的方法，它们实现相同的功能。一个具有多种返回类型，另一个总是返回列表。在第一种情况下，该方法可以返回 `None`、单个 URL 或非空 URL 数组。我们至少需要对这个方法进行三个测试——每个不同的返回值一个。

现在考虑一个使用 `get_urls()` 结果的方法。我将其称为 `get_content(url_list)`。它必须使用三个不同的输入进行测试——每个输入对应 `get_urls()` 的一种返回类型。为了测试这对方法，我们将创建六个测试。

与此对比，一个只返回空数组 `[]` 或非空 URL 数组的 `get_urls()` 实现。测试 `get_urls()` 只需要两个测试。

`get_content(url_list)` 的相关定义也相应更小。它只需要处理数组，因此只需要一个测试，这使得总数达到三个。这是第一种实现数量的一半，因此哪个接口更复杂是显而易见的。以前看起来相对无害的选择现在看起来不那么无害了。

单元测试利用了程序员天生的懒惰、急躁和骄傲的倾向。它还通过促进重构来改进设计。

重构在不改变代码功能的情况下改变代码的结构。它们用于改进现有代码。它们被串行应用，并且在每次重构后运行单元测试。如果系统的行为以意想不到的方式发生了变化，那么测试套件就会中断。没有单元测试，程序员必须相信程序的行为没有改变。这对于您自己的代码来说是愚蠢的，对于他人的代码来说几乎是疯狂的。

**不进行单元测试的问题**

我直截了当地断言，没有程序员能完全理解任何具有非平凡复杂性的系统。如果存在这样的程序员，那么他将产生完全没有错误的代码。我还没有在实践中看到这一点，但缺乏证据并不代表证据不存在，所以这个人可能存在。相反，我认为程序员理解他们自己代码的大部分显著特征，这在现实世界中已经足够好了。

9810ch06.qxd 5/22/08 4:20 PM 第 143 页

第 6 章 **■** 测试：马与车

**143**

那么处理另一个程序员的代码呢？虽然您可能理解您代码的显著特征，但您通常必须猜测他人代码的显著特征。即使她记录了意图，对她来说显而易见的事情对您来说可能令人困惑。您无法访问她的想法。设计权衡通常是模糊的。把这个方法放在这里或把那个方法拆分出来的原因可能是历史性的，或者与晦涩的性能问题有关。您就是不确定。没有单元测试或编写良好的注释，这可能导致病态的情况。

我曾经在一个系统上工作过，其中巨大的建筑是围绕古老、巴洛克式的代码构建的，因为没有人敢更改它。原始作者已经不在了，没有人理解代码库的那些部分。如果旧代码坏了，那么生产可能会中断。没有办法验证重构是否使旧功能保持不变，因此那些代码部分保持不变。项目的范围被严格限制在某些组件上，即使更改最好在其他组件中进行。重构旧代码被强烈避免。

这与集体代码所有权的理想相反，并且是由害怕破坏他人代码所驱动的。由作者编写的可执行测试工具本可以验证更改何时破坏了应用程序。有了这个工具，我们可以以更少的恐惧更新代码。单元测试是集体代码所有权的关键，也是自信和成功重构的关键。

不经常重构的代码会不断腐烂。它会长出疣子。它在不适当的地方萌发方法。新方法复制功能。方法和变量名的含义会漂移，即使名称保持不变。最好的情况下，不恰当的名称是滑稽的，最坏的情况下是误导性的。

没有重构，局部错误不会局限于它们的邻域。这源于代码的分层。代码是分层编写的。这些层是结构性的或时间性的。结构分层反映在系统的架构中。原始设备 IO 调用从缓冲 IO 调用中调用。缓冲 IO 调用被构建成流，应用程序从流中啜饮。时间分层反映在创建功能的时间上。今天创建的方法依赖于之前编写的方法。在任何一种情况下，每一层都建立在较低层正确运行的假设之上。

新的层以新的和不寻常的方式调用先前的层，这些方式揭示了存在但未被发现的错误。这些错误必须被修复，但这通常意味着覆盖代码必须依次被修改。这个过程可以向上穿过各层，因为每一层都必须依次调整以适应其下方的更改。组件耦合得越紧密，更改在系统中传播得越远、越广。它导致了被称为*附带损害*（也称为*打地鼠*）的效果，即修复一个地方的错误会在另一个地方引起新的错误。

**悲观主义**

人们谴责单元测试或为自己不实践单元测试找借口的原因有很多。有些是我读到的，但大多数是我在现实世界中遇到的，我在这里列举它们。

一个常见的抱怨是编写单元测试花费的时间太长。这意味着如果编写单元测试，项目将需要更长的时间来生产。但实际上，花在单元测试上的时间会从其他地方节省的时间中得到补偿。花在调试上的时间少得多，花在 QA 上的时间也少得多。经过广泛单元测试的项目错误更少。因此，花在修复损坏功能上的开发人员和 QA 时间更少，而花在产生新功能上的时间更多。

一些开发人员说编写测试不是他们的工作。那么开发人员的工作是什么？它不仅仅是编写代码。开发人员的工作是生产可工作且完全调试过的代码，并且可以尽可能便宜地维护。如果单元测试是实现该目标的最佳手段，那么编写单元测试就是开发人员工作的一部分。

我不止一次听到开发人员说他们无法测试代码，因为他们不知道代码应该如何表现。如果您不知道代码应该如何表现，那么您怎么知道下一行应该做什么？如果您真的不知道代码应该做什么，那么现在可能不是编写它的最佳时机。最好花时间理解问题是什么，如果幸运的话，甚至可能有一个不涉及编写代码的解决方案。

有时有人说不能使用单元测试，因为雇主不允许对实时系统运行单元测试。那些雇主很聪明。单元测试是为开发环境准备的。它们是程序员的工具。功能测试可以对实时系统运行，但它们当然不应该对生产系统运行。

有时会听到“但它能编译！”的呼声。很难相信会听到这种声音，但时不时地会听到。很多糟糕的代码都能编译。无限循环能编译。无意义的赋值能编译。几乎所有有趣的错误都来自能编译的代码。

更常见的是，抱怨测试运行时间太长。这有一定道理，并且有有趣的解决方案。单元测试应该很快。几百个应该在一秒钟内运行。一些单元测试需要更长时间，这些可以运行得不那么频繁。它们可以推迟到检入时，但官方构建必须始终运行它们。

如果测试仍然花费太长时间，那么值得投入开发资源来使它们更快。这是一个有待改进的领域。测试运行器仍处于起步阶段，还有许多唾手可得的果实尚未被采摘。

“我们试过，但没成功”是最有道理的抱怨。单元测试失败的原因有很多，但它们都归结为一个共同的原因。除非测试提供的感知可靠性超过维护和创建成本的总和，否则实践就会失败。成本可以用努力、挫败感、时间或金钱来衡量。如果测试被认为不可靠，人们就不会维护它们，除非他们看到改进可靠性的好处，否则他们也不会维护它们。

为什么单元测试会失败？有时人们试图为现有代码编写全面的单元测试。为现有代码创建单元测试很难。现有代码通常不适合测试。存在具有许多执行路径的大型方法。有大量的参数输入函数和大量的结果类输出。正如我在讨论设计时提到的，这些会导致更多的测试，并且这些测试往往更复杂。

现有代码通常提供很少的点来切断与系统其他部分的连接，而切断这些连接对于降低测试复杂性至关重要。没有这样的访问点，被测代码必须以复杂和迂回的方式进行检测。弄清楚如何做到这一点是驾驭现有代码的主要部分。通常，重写代码比找出切断这些依赖关系或检测方法内部的方法更容易。

9810ch06.qxd 5/22/08 4:20 PM 第 145 页

第 6 章 **■** 测试：马与车

**145**

现有代码的测试是在代码编写很久之后才编写的。程序员处于不同的心态，需要花费时间和精力才能回到编写代码时的精神状态。细节会被遗忘，必须推断或重新发现。当别人编写代码时，情况更糟。原始心态在另一个人的头脑中，完全无法访问。意图只能不完美地凭直觉推断。

有一些工具可以从完成的代码生成单元测试，但它们有几个问题。它们生成的测试不一定简单。它们与被测试的方法一样不透明，甚至可能更不透明。作为文档，它们有所欠缺，因为它们不是为了告知读者而编写的。更糟糕的是，它们会错误地确保损坏代码的有效性。考虑这个代码片段： a = a + y

a = a + y

该语句显然是重复的。这段代码可能是错误的，但目前许多生成器会生成一个验证它的单元测试。

专注于对未修改的现有代码进行单元测试的努力很可能会失败。单元测试的巨大好处是在编写新代码时获得的。当专注于在代码更改时为其添加单元测试时，努力更有可能成功。

有时失败源于有限的单元测试套件。测试套件可能在范围和执行频率上都有限。如果是这样，错误就会漏网，测试将失去其大部分价值。在此上下文中，*范围*指的是被测部分内的覆盖率。在使用单元测试的地方，测试覆盖率应尽可能完整。覆盖率稀疏的测试区域会泄漏错误，这会引起不信任。

在修复问题时，所有显示新错误的位置都必须进行单元测试。每个从洞里冒出来的地鼠都必须被打。解决打地鼠问题是开发人员可以看到的一个主要好处。如果地鼠洞没有被堵死，地鼠会再次冒出来，因此每个错误修复都应包含一个相关的单元测试，以防止其在未来的修改中回归。

未能正确修复损坏的单元测试是许多测试工作失败的根源。损坏的测试必须被修复，而不是被禁用或阉割。² 如果测试失败是因为相关功能已被移除，那么阉割单元测试是可以接受的；但因为不想花费精力修复它而阉割，则会削弱测试的有效性。显然存在一个错误，并且它被忽略了。这个错误会回来，有人将不得不再次追踪它。通常得到的教训是单元测试未能捕获错误。

为什么人们会阉割单元测试？在某些情况下，可以合理地这样做，但它们都相当于承认失败并退回到测试工作可以重新集结的位置。在其他情况下，这是一个社会问题。简而言之，在开发组织中这样做是社会可接受的。解决问题的方法是通过施加社会压力。

有时测试工作失败是因为测试套件运行得不够频繁，或者没有自动运行。单元测试的许多效用来自于在错误引入后立即发现它们。更改与其效果之间的时间越长，将两者关联起来就越困难。如果测试没有自动运行，那么它们大部分时间都不会运行，因为人们自然倾向于不在反复产生无结果或看不到立竿见影效果的事情上花费精力。

2\. 当测试的主体被移除，留下一个什么都不做的存根时，测试就被阉割了。

9810ch06.qxd 5/22/08 4:20 PM 第 146 页

**146**

第 6 章 **■** 测试：马与车

仅在开发人员系统或构建系统上运行的单元测试会导致失败。开发人员必须能够随时在自己的开发机器上运行测试，并且构建系统必须能够在官方的干净构建环境中运行它们。如果开发人员无法在本地系统上运行单元测试，那么他们将难以编写测试。如果构建系统无法运行测试，那么构建系统就无法强制执行开发策略。

当正确使用时，单元测试失败应表明代码已损坏。如果单元测试失败不具有此含义，那么它们将不会被维护。这种含义是通过构建失败来强制执行的。只有当所有单元测试都通过时，构建才算成功。如果这一点不能指望，那么这对成功的单元测试工作是一个严重的打击。

**测试驱动开发**

如前所述，除非测试提供的感知可靠性超过维护和创建成本的总和，否则单元测试工作将会失败。有两种明确的方法可以确保这一点。可以增加感知效用，或者可以降低维护和创建成本。TDD 的实践解决了这两个问题。

TDD 是一种具有独特风格的风格。也许最引人注目的是，测试是在被测代码之前编写的。第一次遇到这种情况时，需要一段时间才能理解。“我怎么能那样做？”是我的第一个想法，但经过反思，很明显您总是知道下一行代码将要做什么。在您知道它要做什么之前，您无法编写它。诀窍是在编写满足它的代码之前，将该期望放入测试代码中。

TDD 使用非常小的开发周期。测试不是为整个函数编写的。它们是在函数组合时增量编写的。如果块变得太大，测试驱动的开发人员总是可以回退到更小的块。

这些周期有一个独特的四部分节奏。编写一个测试，然后执行它以验证它失败。此时成功的测试不会告诉您关于新代码的任何信息。（我每天都会遇到一个在我没想到它会工作时却工作的测试。）测试失败后，编写相关代码，然后再次运行测试。这次它应该通过。如果通过，则过程重新开始。

测试本身决定了您编写什么。您只编写足够的代码来通过测试，并且您编写的代码应该始终是使测试成功的最简单可能的事情。通常这将是一个常量。当您虔诚地这样做时，几乎不会产生多余的功能。

除非有相关的测试，否则不允许任何代码进入生产环境。这条规则并不像听起来那么繁重。如果您遵循前面列出的实践，那么这会自然发生。

测试是自动运行的。在开发人员环境中，您运行的测试可能仅限于那些以闪电速度执行的测试（即大多数测试）。当您执行完整构建时，所有测试都会执行。这在开发人员环境和官方构建环境中都会发生。除非所有单元测试都成功，否则完整构建不被视为成功。

当新代码可用时，官方构建会自动运行。您已经看到了如何使用 Buildbot 完成此操作，我将扩展第 5 章中开发的配置以包括运行测试。经常利用公开羞辱的力量来确保合规性。失败的构建被广泛报告，结果高度可见。您通常通过邮件列表或可见设备（如警告灯或熔岩灯）来实现这一点。

9810ch06.qxd 5/22/08 4:20 PM 第 147 页

第 6 章 **■** 测试：马与车

**147**

本地测试执行也可以自动化。这通过两种可能的机制完成。一个监视源代码树的自定义进程是其中一种选择，另一种使用 IDE 本身，将其配置为在项目更改时运行测试。

代码被不断重构。当简单的实现不够时，您会替换它们。当您创建额外的功能时，您将其插入到虚拟实现中。每当您遇到重复功能时，您将其移除。每当您遇到代码异味时，冒犯的气味就会被清新。

这些实践相互作用，消除了单元测试中遇到的许多问题。它们加快了单元测试的速度，并提高了测试的准确性。代码的测试与代码同时编写。代码和测试之间没有人员或时间上的差距。测试的覆盖率是详尽的，因为没有代码是在没有相关测试集的情况下产生的。测试不会过时，因为它们是自动调用的，并且如果任何测试失败，构建就会失败。自动构建确保在错误引入后很快就能发现它们，极大地提高了套件的价值。

测试与完成的系统一起交付。它们提供了系统组件的文档。与书面文档不同，测试是可验证的、准确的，并且不会与代码不同步。由于测试是主要的文档来源，因此在它们的构建上投入了与主要应用程序一样多的精力。

**了解您的单元测试**

单元测试必须断言成功或失败。Python 提供了一个现成的命令。

Python `assert` 表达式接受一个参数：一个布尔表达式。如果表达式为 `False`，它会引发一个 `AssertionError`。如果为 `True`，则继续执行。

以下代码显示了一个简单的断言：

>>> a = 2

>>> assert a == 2

>>> assert a == 3

Traceback (most recent call last):

File "<stdin>", line 1, in <module>

AssertionError

您通过创建一个更专门的断言来澄清测试：

>>> def assertEquals(x, y):

... assert x == y

...

>>> a = 2

>>> assertEquals(a, 2)

>>> assertEquals(a, 3)

Traceback (most recent call last):

File "<stdin>", line 1, in <module>

File "<stdin>", line 2, in assertEquals

AssertionError

9810ch06.qxd 5/22/08 4:20 PM 第 148 页

**148**

第 6 章 **■** 测试：马与车

单元测试遵循非常公式化的结构。准备测试条件，并创建任何需要的夹具。执行被测调用，验证行为，最后干净地销毁测试夹具。一个测试可能看起来像这样： def testSettingEmployeeNameShouldWork():

x = create_persistent_employee()

x.set_name("bob")

assertEquals("bob", x.get_name)

x.destroy_self()

下一个问题是单元测试应该放在哪里。有两个合理的选择：测试可以放在它们测试的代码旁边，或者放在一个独立的包中。我个人更喜欢前者，但后者具有性能优势和组织上的好处。运行单元测试的工具通常会搜索目录以查找测试包。对于大型项目，这种开销会导致延迟，我宁愿从一开始就避开这个问题。

**unittest 和 Nose**

有几个用于 Python 单元测试的包。它们都支持前面描述的四部分测试结构，并且都提供了一组标准功能。它们都对测试进行分组、运行测试并报告测试结果。令人惊讶的是，测试运行是 Python 单元测试框架中最具特色的功能。

在 Python 单元测试领域有两个明显的赢家：`unittest` 和 Nose。`unittest` 随 Python 一起提供，而 Nose 是第三方包。Pydev 支持 `unittest`，但不支持 Nose。另一方面，Nose 是一个比 `unittest` 好得多的测试运行器，并且它知道如何运行其他测试用例。

与 Java 的 jUnit 测试框架一样，`unittest` 基于 Smalltalk 的 xUnit。关于其开发和设计的详细信息可以在 Kent Beck 的著作 *Test-Driven Development: By Example*（Addison-Wesley，2002）中找到。

测试被分组到 `TestCase` 类、模块（文件）和 `TestSuite` 类中。测试是这些类中的方法，方法名称将它们标识为测试。如果方法名称以字符串 `test` 开头，那么它就是一个测试——因此 `testy`、`testicular` 和 `testosterone` 都是有效的测试方法。测试夹具在 `TestCase` 类的级别上进行设置和拆除。`TestCase` 类可以使用 `TestSuite` 类进行聚合，生成的套件可以进一步聚合。`TestCase` 和 `TestSuite` 类都由 `TestRunner` 对象实例化和执行。所有这些都隐含了模块，即包含测试的 Python 文件。我从不创建 `TestSuite` 类，而是依赖于文件内的隐式分组。

Pydev 知道如何执行 `unittest` 测试对象，并且任何 Python 文件都可以被视为单元测试。测试发现和执行是 `unittest` 的重大失败。可以构建一个巨大的单元测试套件，将 `TestSuite` 一个接一个地连接起来，但这很耗时。一种更简单的方法依赖于文件命名约定和目录爬取。尽管存在这些缺陷，我将在前几个示例中使用 `unittest`。它被广泛使用，熟悉其架构将延续到其他语言。³

3\. 值得注意的是，它延续到第 10 章中使用 JSUnit 进行的 JavaScript 测试。

9810ch06.qxd 5/22/08 4:20 PM 第 149 页

第 6 章 **■** 测试：马与车

**149**

Nose 基于一个名为 PyTest 的早期包。Nose 主要将自己标榜为一个测试发现和执行框架。它搜索目录树以查找看起来像测试的模块。它通过将正则表达式（`r'(?:^|[\\b_\\.%s-])[Tt]est' % os.sep`）应用于文件名来确定什么是测试模块，什么不是。如果在单词边界后找到字符串 `[Tt]est`，则该文件被视为测试。⁴ Nose 识别 `unittest.TestCase` 类，并知道如何运行和解释其结果。`TestCase` 类通过类型而不是命名约定来标识。

Nose 的原生测试是模块中的函数，它们通过名称使用用于识别文件的相同模式来标识。Nose 在模块级别和函数级别都提供了夹具设置和拆除。它具有插件架构，核心包的许多功能都是作为插件实现的。

**一个简单的 RSS 阅读器**

第 4 章中介绍的项目是一个简单的命令行 RSS 阅读器（也称为聚合器）。如前所述，RSS 是一种分发经常更新内容的方式。示例包括新文章、博客帖子、播客、构建结果和连环漫画。单个源称为一个 feed。聚合器是一个拉取一个或多个 RSS feed 并将它们交错排列的程序。这里构建的将非常简单。我们将使用的两个 feed 来自我最喜欢的两个连环漫画：xkcd 和 PVPonline。

RSS feed 是 XML 文档。实际上有三种密切相关的标准：RSS、RSS 2.0 和 Atom。它们相似之处多于不同之处，但它们都略微不兼容。在所有三种情况下，feed 都由带日期的项目组成。每个项目指定一块内容。Feed 位置使用 URL 指定，文档通常通过 HTTP 检索。

您可以编写软件来检索 RSS feed 并解析它，但其他人已经完成了这项工作。广为人知的包 FeedParser 就是其中之一。它使用 `easy_install` 检索：

$ easy_install FeedParser

Searching for FeedParser

[Reading http://pypi.python.org/simple/FeedParser/](http://pypi.python.org/simple/FeedParser)

Best match: feedparser 4.1

...

Processing dependencies for FeedParser

Finished processing dependencies for FeedParser

该包通过多种方式解析 RSS feed。它们可以通过 URL 远程检索和读取，也可以从打开的 Python 文件对象、本地文件名或可以作为字符串传入的原始 XML 文档中读取。解析后的 feed 显示为一个可查询的数据结构，具有类似 dict 的接口：

4\. 默认测试模式识别 Test.py、Testerosa.py、a_test.py 和 testosterone.py，但不识别 CamelCaseTest.py 或 mistested.py。您可以使用 `-m` 选项设置模式。

![Image 67](img/index-174_1.jpg)

9810ch06.qxd 5/22/08 4:20 PM 第 150 页

**150**

第 6 章 **■** 测试：马与车

>>> import feedparser

[>>> d = feedparser.parse('http://www.xkcd.com/rss.xml')](http://www.xkcd.com/rss.xml)

>>> print d['feed']['title']

xkcd.com

>>> print len(d['items'])

>>> print [x['title'] for x in d['items']]

[u'Python', u'Far Away']

>>> print [x['date'] for x in d['items']]

[u'Wed, 05 Dec 2007 05:00:00 -0000', u'Mon, 03 Dec 2007**➥**

05:00:00 -0000']

该项目目前定义不明确，所以我将更具体地描述它。我们将从简单开始，随着项目的发展添加更多功能。目前，我只想在登录时知道是否有新的连环漫画可用。（我发现早上收到《亚洲时报》的 feed 真的很令人沮丧，而连环漫画让我开心。）

让我们创建一个故事。用户故事描述新功能。它们取代了大型需求文档。它们只有两三句话长，并且有足够的细节让开发人员对实现所需时间进行粗略估计。它们最初由客户创建，没有技术行话，通常记在记事卡上，如图 6-1 所示。

**图 6-1.** *一张 3* **✕** *5 记事卡上的用户故事* 当工作开始于故事时，开发人员会回到客户那里。他们两人之间会敲定进一步的细节，确保开发人员真正理解客户想要什么，没有中间文档分隔他们的感知。这次讨论的结果驱动了验收测试的创建。验收测试以可验证的方式记录了讨论的结论。

![Image 68](img/index-175_1.jpg)

9810ch06.qxd 5/22/08 4:20 PM 第 151 页

第 6 章 **■** 测试：马与车

**151**

在这种情况下，我既是客户又是程序员。经过与自己的长时间讨论，我决定要使用单个 URL 或文件名运行命令，并让它输出文章列表。图 6-1 中卡片上显示的用户故事写道：“Bob 查看来自 xkcd.com 的 feed 的标题和日期。”在与客户敲定细节后，结果是他期望的运行看起来像这样：

$ [rsreader http://www.xkcd.com/rss.xml](http://www.xkcd.com/rss.xml)

Wed, 05 Dec 2007 05:00:00 -0000: xkcd.com: Python

Mon, 03 Dec 2007 05:00:00 -0000: xkcd.com: Far Away

我问客户（我）：“当我不提供任何参数时，这应该是什么样子？”客户说：“嗯，我希望它什么都不做。”

然后开发人员（我）问：“如果遇到错误呢？”

“嗯，我真的不在乎。我是一个 Python 程序员。我会处理异常，”客户回答说，“而且，我甚至不在乎我是否看到错误。”

“好的，如果提供了多个 URL 呢？”

“你现在可以忽略它。”

“酷。听起来我有足够的信息继续了，”并记起与客户保持良好关系很重要，我问：“去 China Garlic 吃午饭怎么样？”

“好主意，”客户回答。

我们现在有了一些验收测试的材料。上午的工作完成了，我和自己去吃午饭，我们都喝了一杯啤酒。

**第一个测试**

在上一章中，您为应用程序编写了一小段代码。这是一个打印“woof”的存根方法。它的存在仅仅是为了允许 Setuptools 安装应用程序。该项目（从 Eclipse 中看到）如图 6-2 所示。

**图 6-2.** *上次访问时的 RSReader*

![Image 69](img/index-176_1.jpg)

9810ch06.qxd 5/22/08 4:20 PM 第 152 页

**152**

第 6 章 **■** 测试：马与车

测试代码不是与应用程序代码混合在一起，而是放置在一个单独的包层次结构中。该包是 `test`，还有一个测试模块叫做 `test.test_application.py`。这可以从命令行或 Eclipse 完成。添加的文件和目录如图 6-3 所示。

**图 6-3.** *添加了单元测试骨架的 RSReader*

RSReader 从 URL 或文件接收数据。验收测试不应依赖外部资源，因此第一个验收测试应从文件读取。它们将期望特定的输出，并且此输出将被硬编码。方法 `rsreader.application.main()` 是在 `setup.py` 中定义的应用程序入口点。在您能欣赏成功的测试之前，您需要看看失败的测试是什么样子，因此第一个测试用例最初调用 `self.fail()`： from unittest import TestCase

class AcceptanceTests(TestCase):

def test_should_get_one_URL_and_print_output( *self*):

self.fail()

测试通过 Eclipse 菜单运行。从包资源管理器窗格中选择测试模块，或选择相应的编辑器。焦点在模块上时，从应用程序菜单或上下文菜单中选择“运行”菜单。从应用程序菜单，选项是“运行” **➤** “运行方式” **➤** “Python unit-test”，从上下文菜单，选项是“运行方式” **➤** “Python unit-test”。运行后，控制台窗口将报告以下内容： Finding files... ['/Users/jeff/workspace/rsreader/src/test/test_application.py']**➥**

... done

Importing test modules ... done.

test_should_get_one_URL_and_print_output**➥**

(test_application.AcceptanceTests) ... FAIL

9810ch06.qxd 5/22/08 4:20 PM 第 153 页

第 6 章 **■** 测试：马与车

**153**

======================================================================

FAIL: testShouldGetOneURLAndPrintOutput (test_application.AcceptanceTests)

Traceback (most recent call last):

File "/Users/jeff/workspace/rsreader/src/test/test_application.py", **➥**

line 6, in testShouldGetOneURLAndPrintOutput

self.fail()

AssertionError

Ran 1 test in 0.000s

输出显示运行了一个测试，耗时不到 1 毫秒。正如预期，测试失败。

这个例子以一个巨响开始；一个非常复杂的巨响。将输入馈送到程序并读取输出是本章所做的最复杂的事情。`print` 语句写入 `sys.stdout`。测试应该捕获 `sys.stdout`，然后将输出与期望进行比较。

`sys.stdout` 包含一个类似文件的对象。测试用 `StringIO` 实例替换此对象。`StringIO` 是一个类似文件的对象，它将写入的信息累积在一个字符串中。可以提取此字符串的值并与期望值进行比较。

这样做时必须小心。如果 `sys.stdout` 的旧值没有被恢复，那么它将会丢失，并且将不再报告输出。输出将不会进入控制台，而是会累积在不可访问的 `StringIO` 对象中。第一次尝试看起来像这样： import StringIO

import sys

from unittest import TestCase

from rsreader.application import main

class AcceptanceTests(TestCase):

**def test_should_get_one_URL_and_print_output( *self*):** **printed_items = \**

**"""Wed, 05 Dec 2007 05:00:00 -0000: xkcd.com: Python** **Mon, 03 Dec 2007 05:00:00 -0000: xkcd.com: Far Away"""**

old_value_of_stdout = sys.stdout

try:

sys.stdout = StringIO.StringIO()

**main()**

***self*****.assertEquals(printed_items + "\n",**

**sys.stdout.getvalue())**

finally:

sys.stdout = old_value_of_stdout

9810ch06.qxd 5/22/08 4:20 PM 第 154 页

**154**

第 6 章 **■** 测试：马与车

测试的核心语句以粗体显示。运行时，此测试按预期失败。输出的重要行如下所示：

AssertionError: 'Wed, 05 Dec 2007 05:00:00 -0000: xkcd.com:**➥**

Python\nMon, 03 Dec 2007 05:00:00 -0000: xkcd.com: Far Away\n' !=**➥**

'woof\n'

正如所料，`printed_items` 列表与记录的输出不匹配。测试显示输出 `woof` 确实被捕获了。测试机制中最可疑的部分已经过检查。

不过，测试还不完整。URL 需要通过 `sys.argv` 传入。`sys.argv` 是一个列表，列表的第一个参数始终是程序的名称——就是这样工作的。单个 URL 将是列表中的第二个元素。`sys.argv` 也是一个全局变量，因此它需要与 `sys.stdout` 相同的处理：

class AcceptanceTests(TestCase):

def test_should_get_one_URL_and_print_output(self):

printed_items = \

"""Wed, 05 Dec 2007 05:00:00 -0000: xkcd.com: Python

Mon, 03 Dec 2007 05:00:00 -0000: xkcd.com: Far Away"""

old_value_of_stdout = sys.stdout

**old_value_of_argv = sys.argv**

try:

sys.stdout = StringIO.StringIO()

**sys.argv = ["unused_prog_name", "xkcd.rss.xml"]**

main()

self.assertEquals(printed_items + "\n",

sys.stdout.getvalue())

finally:

sys.stdout = old_value_of_stdout

**sys.argv = old_value_of_argv**

运行该方法显示与之前相同的结果——测试因相等性不匹配而失败。

测试方法已完成。现在，使代码通过测试的最简单方法是什么？最简单的方法是通过伪造结果。新代码以粗体显示。

def main():

**xkcd_items = \**

**"""Wed, 05 Dec 2007 05:00:00 -0000: xkcd.com: Python** **Mon, 03 Dec 2007 05:00:00 -0000: xkcd.com: Far Away"""**

print xkcd_items

保存此更改，并再次运行测试用例：

9810ch06.qxd 5/22/08 4:20 PM 第 155 页

第 6 章 **■** 测试：马与车

**155**

Finding files... ['/Users/jeff/Documents/ws/rsreader/src/test/**➥**

test_application.py'] ... done

Importing test modules ... done.

test_should_get_one_URL_and_print_output**➥**

(test_application.AcceptanceTests) ... ok

Ran 1 test in 0.000s

OK

测试用例变得相当可怕。设置夹具，如果设置成功，则之后必须拆除它们。然而，这是前面描述的标准模式的一部分，`unittest` 解决了这些情况。它提供了一种机制来从测试用例中移除这些代码。这使用了神奇的 `setUp(self)` 和 `tearDown(self)` 方法。如果定义了它们，它们会在每个单元测试的开始和结束时被调用。`tearDown()` 只会在一种情况下被跳过，那就是当 `setUp()` 被定义但失败时。在这种情况下，整个测试被放弃。

我将分两步演示重构。首先，`sys.stdout` 代码将被移动到 `setUp()` 和 `tearDown()` 方法中，然后 `sys.argv` 代码将被移动到它们中： class AcceptanceTests(TestCase):

**def setUp(self):**

**self.old_value_of_stdout = sys.stdout**

**sys.stdout = StringIO.StringIO()**

**def tearDown(self):**

**sys.stdout = self.old_value_of_stdout**

def test_should_get_one_URL_and_print_output( *self*):

printed_items = \

"""Wed, 05 Dec 2007 05:00:00 -0000: xkcd.com: Python

Mon, 03 Dec 2007 05:00:00 -0000: xkcd.com: Far Away"""

old_value_of_argv = sys.argv

try:

sys.argv = ["unused_prog_name", "xkcd.rss.xml"]

main()

self.assertEquals(printed_items + "\n",

sys.stdout.getvalue())

finally:

sys.argv = old_value_of_argv

9810ch06.qxd 5/22/08 4:20 PM 第 156 页

**156**

第 6 章 **■** 测试：马与车

运行此测试成功。确保没有损坏后，执行第二次重构：

class AcceptanceTests(TestCase):

def setUp(self):

self.old_value_of_stdout = sys.stdout

sys.stdout = StringIO.StringIO()

**self.old_value_of_argv = sys.argv**

def tearDown(self):

sys.stdout = self.old_value_of_stdout

**sys.argv = self.old_value_of_argv**

def test_should_get_one_URL_and_print_output( *self*):

printed_items = \

"""Wed, 05 Dec 2007 05:00:00 -0000: xkcd.com: Python

Mon, 03 Dec 2007 05:00:00 -0000: xkcd.com: Far Away"""

sys.argv = ["unused_prog_name", "xkcd.rss.xml"]

main()

self.assertEquals(printed_items + "\n", sys.stdout.getvalue()) 再次运行测试表明没有任何变化。测试仍然通过，并且测试明显更干净。`try` 块已被移除，测试方法只保留与测试本身相关的代码。

下一个测试关注空输入。回顾用例讨论，当没有指定 URL 或文件时，应该没有输出。该条件的测试非常紧凑：

def test_no_urls_should_print_nothing(self):

sys.argv = ["unused_prog_name"]

main()

self.assertEquals("", sys.stdout.getvalue())

运行测试会产生以下输出：

Importing test modules ... done.

test_no_urls_should_print_nothing**➥**

(test_application.AcceptanceTests) ... FAIL

test_should_get_one_URL_and_print_output**➥**

(test_application.AcceptanceTests) ... ok

======================================================================

FAIL: test_no_urls_should_print_nothing (test_application.AcceptanceTests)

Traceback (most recent call last):

9810ch06.qxd 5/22/08 4:20 PM 第 157 页

第 6 章 **■** 测试：马与车

**157**

File "/Users/jeff/Documents/ws/rsreader/src/test/test_application.py", **➥**

line 30, in test_no_urls_should_print_nothing

self.assertEquals("\n", sys.stdout.getvalue())

AssertionError: '\n' != 'Wed, 05 Dec 2007 05:00:00 -0000:**➥**

xkcd.com: Python\nMon, 03 Dec 2007 05:00:00 -0000: xkcd.com:**➥**

Far Away\n'

Ran 2 tests in 0.000s

FAILED (failures=1)

显示了两个测试的摘要。很明显，新测试失败了，而旧测试成功了。新测试失败是因为硬编码的输出是一个常量。需要更改 `main` 例程。当没有传递用户参数时，它应该不打印任何内容。`main()` 只需要区分两个选项，所以我们再伪造一点： def main():

xkcd_items = \

"""Wed, 05 Dec 2007 05:00:00 -0000: xkcd.com: Python

Mon, 03 Dec 2007 05:00:00 -0000: xkcd.com: Far Away"""

if len(sys.argv) == 2:

print xkcd_items

运行测试，第二个测试现在通过了。还有一个讨论过的第三个验收测试。在这种情况下，传入了两个以上的 feed，但只报告了第一个。新的测试用例如下：

def test_many_urls_should_print_first_results(self):

printed_items = \

"""Wed, 05 Dec 2007 05:00:00 -0000: xkcd.com: Python

Mon, 03 Dec 2007 05:00:00 -0000: xkcd.com: Far Away"""

sys.argv = ["unused_prog_name", "xkcd.rss.xml", "excess"]

main()

self.assertEquals(printed_items + "\n", sys.stdout.getvalue()) 运行测试，它失败了。它失败是因为 `main()` 方法显式检查长度为 2。在所有其他情况下，它不打印任何内容。通过检查任何非空的用户参数列表来纠正这一点：

def main():

xkcd_items = \

"""Wed, 05 Dec 2007 05:00:00 -0000: xkcd.com: Python

Mon, 03 Dec 2007 05:00:00 -0000: xkcd.com: Far Away"""

if sys.argv[1:]:

print xkcd_items

9810ch06.qxd 5/22/08 4:20 PM 第 158 页

**158**

第 6 章 **■** 测试：马与车

通过此更改，所有三个验收测试都通过了。现在有了一个坚实的框架来编写应用程序的其余部分。此时，可以使用 `python ./setup.py install` 安装应用程序，或者使用 `python ./setup.py develop` 将本地安装置于开发模式，然后应用程序运行。这可以从命令行验证。

它以一种脑死亡、虚假、极其简单的方式运行，但可以从那里完善为有用的功能。

$ rsreader

$ rsreader xkcd.rss

Wed, 05 Dec 2007 05:00:00 -0000: xkcd.com: Python

Mon, 03 Dec 2007 05:00:00 -0000: xkcd.com: Far Away

$ rsreader xkcd.rss something.useless

Wed, 05 Dec 2007 05:00:00 -0000: xkcd.com: Python

Mon, 03 Dec 2007 05:00:00 -0000: xkcd.com: Far Away

还有一些事情需要清理。测试将来必须被重写，因此它们必须是可维护的。测试也作为文档，因此它们也必须是可读的。它们遵循与应用程序代码相同的规则，如果忽略了重构，那么测试将会腐烂。

测试中存在两个重复项。常量 `printed_items` 可以从第一个和第三个测试中提取出来，比较捕获的 `sys.stdout` 的行可以提取到一个新方法中，我将其称为 `assertStdoutEquals`。在这些重构之后，测试看起来像这样：

class AcceptanceTests(TestCase):

**printed_items = \**

**"""Wed, 05 Dec 2007 05:00:00 -0000: xkcd.com: Python** **Mon, 03 Dec 2007 05:00:00 -0000: xkcd.com: Far Away"""**

def setUp(self):

self.old_value_of_stdout = sys.stdout

sys.stdout = StringIO.StringIO()

self.old_value_of_argv = sys.argv

def tearDown(self):

sys.stdout = self.old_value_of_stdout

sys.argv = self.old_value_of_argv

def test_should_get_one_URL_and_print_output(self):

sys.argv = ["unused_prog_name", "xkcd.rss.xml"]

main()

**self.assertStdoutEquals(self.printed_items + "\n")**

9810ch06.qxd 5/22/08 4:20 PM 第 159 页

第 6 章 **■** 测试：马与车

**159**

def test_no_urls_should_print_nothing(self):

sys.argv = ["unused_prog_name"]

main()

**self.assertStdoutEquals("")**

def test_many_urls_should_print_first_results(self):

sys.argv = ["unused_prog_name", "xkcd.rss.xml", "excess"]

main()

**self.assertStdoutEquals(self.printed_items + "\n")**

**def assertStdoutEquals(self, expected_output):**

**self.assertEquals(expected_output, sys.stdout.getvalue())**

运行这些测试，它们仍然执行，并且应用程序仍然运行。重复的气味已被移除，但在开始处理应用程序的其余部分之前，还有一些事情要做。

**使用 Nose 查找测试**

在 Eclipse 中手动运行测试对于简短的教程来说很好，但对于日常工作来说还不够。触发测试需要时间和注意力，并且会打断流程。这是不允许的。测试应该在本地开发环境中自动运行，并且必须在官方构建环境中自动运行。

除非可以从命令行运行，否则无法自动化运行单元测试。`unittest` 在这方面做得很差，但这没关系。如前所述，Nose 测试包在这方面要好得多。

Nose 测试运行器是 `nosetests`。默认情况下，它从当前工作目录开始搜索测试。它通过名称识别测试，并且只搜索有效的 Python 包中的测试。搜索从一个目录开始，并递归扩展到任何包含 `__init__.py` 文件的子目录。Nose 运行 `unittest TestCase` 类，因此我们可以使用它从命令行运行当前的验收测试。接下来的几行从项目根目录执行：

$ nosetests

...

Ran 3 tests in 0.048s

OK

使用 `-w` 开关指定其他目录。当处理大型项目时，搜索包会消耗大量时间，或者由于某种原因，Nose 从不是项目根目录的工作目录运行时，这特别有用。

9810ch06.qxd 5/22/08 4:20 PM 第 160 页

**160**

第 6 章 **■** 测试：马与车

$ nosetests -w src/test

...

Ran 3 tests in 0.048s

OK

默认情况下，`nosetests` 是安静的。它为每个成功的测试打印一个点。如果测试断言失败，则打印 `F`，如果测试有阻止其运行完成的错误，则打印 `E`。当测试失败或出错时，会打印堆栈跟踪。开发人员很快就会沉迷于观看小点流过页面。

使用 `-v` 开关可以使 Nose 更健谈。它不再打印一串点，而是为每个测试打印一行。它打印测试名称和测试模块，或文档字符串，后跟一个状态，该状态可以是 `ok`、`fail` 或 `error`。

$ nosetests -w src/test -v

test_many_urls_should_print_first_results (test.test_application. **➥**

AcceptanceTests) ... ok

test_no_urls_should_print_nothing (test.test_application. **➥**

AcceptanceTests) ... ok

test_should_get_one_URL_and_print_output (test.test_application. **➥**

AcceptanceTests) ... ok

Ran 3 tests in 0.002s

Nose 也会拦截 `stdout` 和 `stderr`，这有时是不希望的。有时您需要查看其他模块传播的消息，其他时候您想观看您插入的调试消息。在这些时候，您可以使用 `-s` 开关关闭输出捕获。

**跳过慢速测试**

测试套件中的大多数测试将在几秒钟内运行，但一小部分测试将花费数秒或数十秒。这对于开发环境来说太长了。只要持续构建系统弥补了不足，并且代码定期提交，通常可以跳过这些慢速测试以进行大多数运行。

Nose 通过属性标签提供了这样做的功能。*属性标签*是附加到测试方法上的元数据位。实际上，它们只是额外的属性。我将添加以下测试来演示该功能：

def test_simulates_performing_a_timeout(self):

import time

time.sleep(5)

9810ch06.qxd 5/22/08 4:20 PM 第 161 页

第 6 章 **■** 测试：马与车

**161**

运行 `nosetests` 显示测试运行，并且很明显它显著延长了套件的运行时间：

$ nosetests -w src/test

....

Ran 4 tests in 5.004s

OK

下一个代码片段显示了带有标签的慢速测试：

def test_simulates_performing_a_timeout(self):

import time

time.sleep(5)

test_simulates_performing_a_timeout.slow = True

`nosetests` 的 `-a` 选项赋予了标签意义。它运行所有匹配表达式的测试： $ nosetests -w src/test -a slow

.

Ran 1 test in 5.003s

OK

这与您想要的完全相反。该选项可以通过在其前面加上感叹号来否定。大多数 shell 都会给 `!` 赋予特殊含义，因此必须使用反斜杠进行转义：

$ nosetests -w src/test -a \!slow

...

Ran 3 tests in 0.002s

OK

这是期望的结果。使用属性标签，慢速测试被标记，并使用 `-a` 选项跳过，但规范相当丑陋。幸运的是，Python 的装饰器可以拯救我们。

*装饰器*是在 Python 2.4 中引入的。它们是在最简单的情况下接受一个函数作为输入并返回一个函数作为输出的函数。它们用于修改现有方法。最常见的用法是指定类方法。以下代码定义了一个将 `slow` 属性设置为 `True` 的装饰器：

9810ch06.qxd 5/22/08 4:20 PM 第 162 页

**162**

第 6 章 **■** 测试：马与车

def slow(f):

f.slow = True

return f

使用此装饰器，标记的测试变为

@slow

def test_simulates_performing_a_timeout(self):

import time

time.sleep(5)

我发现这个定义清晰得多，运行之前的 Nose 命令证明它有效。

`-a` 选项是通过一个名为 `attrib` 的标准 Nose 插件实现的。它比我目前演示的功能更多。除了测试标签的存在性之外，还可以检查标签的值是否相等或不相等。标签的值也可以是一个序列。在这种情况下，标签表达式检查成员资格。此行为总结在表 6-1 中。

**表 6-1.** *标签表达式*

**标签选项**

**类上的标签**

**由测试执行？**

-a slow

test.slow = True

是

-a slow

test.slow = False

否

-a slow

test

否

-a \!slow

test.slow = True

否

-a \!slow

test.slow = False

是

-a \!slow

test

是

-a slow=a

test.slow="a"

是

-a slow=a

test.slow="b"

否

-a slow=a

test

否

-a slow=a

test.slow = ["a", "b"]

是

-a slow=a

test.slow = ["b"]

否

-a slow=\!a

test.slow = ["a"]

否

-a slow=\!a

test.slow="a"

否

-a slow\!=a

test.slow="a"

否

-a slow=\!a

test

是

**将测试集成到环境中**

有三个时间点需要运行单元测试。首先，当开发环境中的更改被保存时，需要运行它们。测试运行应该很快，因此这组测试仅限于那些在几秒钟内运行的测试。有时这意味着将它们限制在项目的本地区域，但通常意味着简单地跳过那些运行时间过长的测试。

![Image 70](img/index-187_1.jpg)

9810ch06.qxd 5/22/08 4:20 PM 第 163 页

第 6 章 **■** 测试：马与车

**163**

完整的单元测试套件应在提交更改之前运行。这确保了提交的代码在开发人员环境中完全工作。它捕获在慢速测试中出现的错误，并防止它们到达共享代码行。它让开发人员相信他们的更改不会破坏构建。

最后，官方构建系统必须作为每个构建的一部分运行完整的单元测试套件，并且如果任何单元测试失败，构建必须失败。这确保了所有测试在干净的环境中通过。这也提供了一种机制来监管单元测试策略。纯粹的社会压力有帮助，但构建失败的羞辱是最大的棍子。

**每次更改后运行测试**

Eclipse 包含一种旨在产生增量构建的机制。当项目更改时，Eclipse 会激活构建器。*构建器*获取自上次调用以来的更改列表，然后执行更新任务。这可能是 Eclipse 的扩展，也可能是 IDE 外部运行的程序。构建器机制是一个钩子，用于在每次更改后运行单元测试。

额外的构建器是从项目属性菜单定义的。当在包资源管理器中选择项目时，可以通过应用程序菜单或上下文菜单访问项目属性。从应用程序菜单，菜单项是“项目” **➤** “属性”。从上下文菜单，菜单项是“属性”。这将打开如图 6-4 所示的窗口。

**图 6-4.** *项目属性窗口*

从左侧菜单中选择“构建器”菜单项，这将调出所示的面板。单击“新建”按钮将调出如图 6-5 所示的窗口，从中选择构建器的类型。

![Image 71](img/index-188_1.jpg)

![Image 72](img/index-188_2.jpg)

9810ch06.qxd 5/22/08 4:20 PM 第 164 页

第 6 章 **■** 测试：马与车

**164**

**图 6-5.** *选择要创建的外部构建器类型* 开箱即用，Eclipse 提供两种选择：Ant 构建器和程序。Ant 构建器调用 Java 的 Ant 构建工具，并且它知道如何解析输出，从而提供更有趣的输出。我个人在一个主要使用 Python 的项目上工作，该项目出于历史原因使用 Ant 作为构建工具，但如果有机会，我更喜欢使用 Setuptools。

不过，此项目中没有使用 Ant。相反，测试是通过 Nose 运行的，因此通用程序选项是正确的选择。单击“确定”按钮将调出构建器属性窗口，如图 6-6 所示。

**图 6-6.** *构建器属性窗口*

![Image 73](img/index-189_1.jpg)

9810ch06.qxd 5/22/08 4:20 PM 第 165 页

第 6 章 **■** 测试：马与车

**165**

构建器需要一个名称，所以我将其命名为“单元测试”。此名称供人类使用，对 IDE 没有意义。在“主”选项卡中，有三个字段需要填写： *位置*：这是 `nosetests` 二进制文件的路径。在 UNIX 系统上，可以通过执行命令 `which nosetests` 找到它。在我的 Mac OS X 系统上，路径是 `/Users/jeff/bin/nosetests`，由我的 `~/.pydistutils.cfg` 文件指定。

*工作目录*：这是顶级项目目录。这是使用 Eclipse 变量表达式 `${workspace_loc:/rsreader}` 指定的。使用“浏览工作空间”按钮选择此目录会得到相同的结果。

*参数*：在此字段中，传递四个选项：`-w src/test -v -s -a \!slow`。选项 `-w src/test` 指定 Nose 只应在测试目录中查找测试。选项 `-v` 产生详细输出，显示所有测试，选项 `-s` 确保任何有趣的输出都发送到控制台。选项 `-a \!slow` 指定只运行快速测试（即未标记为慢速的测试）。

默认情况下，构建器仅在干净构建之后和手动构建期间被调用。为此，它应该在触发自动构建时运行，这发生在项目发生任何更改之后。此设置在“构建选项”选项卡中更改，如图 6-7 所示。

**图 6-7.** *构建选项选项卡*

![Image 74](img/index-190_1.png)

![Image 75](img/index-190_2.jpg)

9810ch06.qxd 5/22/08 4:20 PM 第 166 页

第 6 章 **■** 测试：马与车

**166**

在图 6-7 中，“在自动构建期间”复选框已被选中。它是窗口中最后选中的复选框。如果单元测试执行时间过长，或者您发现它们过于频繁地中断您的流程，那么它们可以默认在后台运行。此选项就在顶部的控制台设置下方。应始终分配一个控制台，以便结果清晰可见，这也是默认设置。

通过此更改，构建器定义完成。单击“确定”按钮关闭构建器属性窗口，焦点返回到如图 6-8 所示的项目属性窗口。

**图 6-8.** *单元测试构建器已定义并激活。*

单元测试构建器现在在构建器列表中可用，其左侧的复选框表示它处于活动状态。窗口中的顺序决定了每个构建器的调用时间，第一个在顶部调用，最后一个在底部调用。您可以通过选择一个构建器并使用“上移”和“下移”按钮更改其在列表中的位置来重新排序列表。

单击“确定”保存更改。这构成了项目中的更改，因此新的构建器立即启动，测试输出显示在控制台中，如图 6-9 所示。

**图 6-9.** *显示单元测试构建器输出的控制台*

9810ch06.qxd 5/22/08 4:20 PM 第 167 页

第 6 章 **■** 测试：马与车

**167**

**在开发中运行完整的测试套件**

完整的测试套件应在提交更改之前运行。这是通过构建工具完成的。此完整测试套件检查可以从命令行或按需通过 Eclipse 触发。对工具的更改很小，并且仅限于 `setup.py` 中的一行。

Setuptools 支持通过命令 `setup.py test` 运行单元测试。此命令在本地构建包，然后针对此本地安装运行一组指定的测试。测试通过 `test_suite` 属性指定。Nose 提供了一个插入到此属性中的测试收集器。对 `setup.py` 的更改如下所示：

...

install_requires = [

'docutils == 0.4',

'nose == 0.10.0',

],

**# 使用 nose 运行测试**

**test_suite='nose.collector',**


好的，作为一名高级文档工程师和翻译员，我将严格遵循您提供的注意事项和示例，将给定的英文文本翻译成中文。


