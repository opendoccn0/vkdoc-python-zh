# 10. Cisco IOS-XE 升级工具开发：第二部分

本章标志着 IOS 升级自动化之旅的倒数第二阶段，重点开发剩余四个关键应用程序。这些应用程序是基础元素，最终将在下一章中汇聚成一个端到端的 IOS 升级应用程序。在此阶段，你将精心编写一组具有不同功能的工具。首先，你将建立一个连接验证工具，用于验证网络连接。此外，你将构建一个用于交互式收集用户名和密码的工具，以及一个文件信息读取工具。接着，你将编写一个专门用于在 Linux 服务器上验证文件完整性的 MD5 检查工具。为了补充这些工具，你将开发一个网络设备配置备份工具、一个 IOS 文件上传工具和一个路由器闪存 IOS MD5 检查工具。除此之外，你还会创建一个用户输入工具，允许你根据需要更改应用程序流程。最后，你将开发一个路由器重新加载工具及其附带的事后检查工具。在此过程中，你还将学习编写基本的顺序 Python 代码，并使用 `threading` 模块通过并行代码增强代码，从而使你的 Python 代码能够使用多个进程控制多个设备。本章中的每个工具都经过了严格测试，以确保其健壮性并验证其功能。这些工具为最终应用程序奠定了基础，使其成为一个全面且高效的 IOS 升级应用程序。

![](img/563130_2_En_10_Figa_HTML.jpg)

一个框图包含 5 个标记为 1、2、3、4 和 5 的方块，第五个方块上有一个蛇形符号。

## Cisco IOS 升级应用程序开发（续）

在本章中，你将继续深入编写对你的 IOS 升级工具集至关重要的迷你应用程序。你将开发用于上传 IOS 文件、验证 Cisco 闪存上新 IOS MD5 值、提供停止或重新加载路由器升级的选项，以及检查和配置升级后设置的应用程序。这些应用程序符合简化 IOS 升级任务的目标。完成这些迷你应用程序后，你将在第 11 章中看到你努力的成果。你将把第 9 章中的前六个应用程序与本章中的四个应用程序合并，创建一个端到端的 Cisco IOS 升级应用程序。这个强大的工具集旨在自动化和取代通常由网络工程师管理的 IOS 手动升级流程。让我们深入开发，运用你新获得的知识来创建这些基本应用程序。

提示

**正在寻找本章中使用的源代码？**

本书中展示的所有源代码均可通过作者的 GitHub 或 Apress 的 GitHub 仓库访问和下载。

作者的 GitHub：

[`https://github.com/pynetauto/apress_pynetauto_ed2.0/tree/main/source_codes/Part2/ch10_tools_dev2`](https://github.com/pynetauto/apress_pynetauto_ed2.0/tree/main/source_codes/Part2/ch10_tools_dev2)

Apress GitHub：

[`https://github.com/Apress/`](https://github.com/Apress/)

### 工具开发 7：IOS 上传与更多预检工具开发

完成全面的预检并保存当前运行配置后，下一步是将新的 IOS 从服务器上传到路由器的闪存中。如前所述，文件传输过程使用 SCP，因为 `netmiko` 库内置了该模块，能够高效处理各种文件大小。感谢 Kirk Byers 创建并分享了如此实用的库。虽然 FTP 和 TFTP 方法在测试中也能运行，但它们无法与 `netmiko` 的 `SCPConn` 文件传输方法的可靠性相媲美。

新的 IOS 文件大小为 771MB，在可靠的生产网络中，将如此大的文件上传到网络设备的闪存通常需要 10 到 20 分钟。即使在计算机上的实验室环境中，也可能需要超过 15 分钟。在工具开发和测试阶段，选择较小的文件可以节省大量时间。在此示例中，我使用了一个 37.1MB 的文件——一个旧的 `c3745-adventerprisek9-mz.124-25d.bin`，重命名为 `c8000v-Dev-File-Only.bin`（37.1MB）。这种替换可以快速进行开发，而无需忍受漫长的上传（等待）时间。在开发过程中使用完整的 771MB 文件并非必要，且可能导致时间浪费。当需要上传真实文件并重新加载路由器时，这个占位文件或虚拟文件将被替换。请注意，网络速度各不相同，这会影响不同网络间文件传输的时长。让我们开始本部分的实践操作。

| # | 任务 |
| --- | --- |
| ① | 在第 9 章中，你将一个新的 IOS 文件复制到了 `/home/jdoe/ch9_tools_dev1/new_ios/` 目录。现在，将 `new_ios` 目录复制到 `/home/jdoe/ch10_tools_dev2` 目录。请包含该 IOS 文件，因为你稍后会用到它。使用递归复制命令来复制目录以及实际的 IOS 文件。`jdoe@u22s1:~$` **mkdir** `ch10_tools_dev2` **&& cd** `ch10_tools_dev2` `jdoe@u22s1:~/ch10_tools_dev2$` **ls -lh ../ch9_tools_dev1/new_ios/** `total 771M` `-rw-r--r-- 1 jdoe jdoe 771M Nov 26 10:36 c8000v-universalk9.17.06.05a.SPA.bin` `jdoe@u22s1:~/ch10_tools_dev2$` **cp -r ../ch9_tools_dev1/new_ios .** `# 使用递归选项复制整个目录` `jdoe@u22s1:~/ch_tools_dev2$` **ls** `new_ios  tool7_upload_ios` `jdoe@u22s1:~/ch_tools_dev2$` **ls -lh new_ios** `total 771M` `-rw-r--r-- 1 jdoe jdoe 771M Nov 27 21:23 c8000v-universalk9.17.06.05a.SPA.bin` |
| ② | 在这个阶段，你可以直接使用这个文件，但等待上传完成是一项枯燥的任务。所以，让我们复制一个小文件，在应用开发阶段使用它，这样可以节省时间。这里，我复制了一份旧的思科 `c3745-adventerprisek9-mz.124-25d.bin` 文件，并将其重命名为 `c8000v-Dev-File-Only.bin` 用于开发目的。使用 WinSCP 将该文件上传到 `/home/jdoe/ch10_tools_dev2/new_ios` 目录。你应该从这个位置获得两个文件，以便进入下一步。同时，运行 `md5sum` Linux 命令，为编写 IOS 上传脚本做好准备。你将需要文件名和 MD5 值。`jdoe@u22s1:~/ch10_tools_dev2$` **ls -lh new_ios** `total 808M` `-rw-r--r-- 1 jdoe jdoe  38M Aug  5 08:41 c8000v-Dev-File-Only.bin` `-rw-r--r-- 1 jdoe jdoe 771M Nov 27 21:23 c8000v-universalk9.17.06.05a.SPA.bin` `jdoe@u22s1:~/ch10_tools_dev2$` **md5sum new_ios/c8000v-Dev-File-Only.bin** `563797308a3036337c3dee9b4ab54649  new_ios/c8000v-Dev-File-Only.bin` |
| ③ | 是时候为 IOS 上传工具开发创建另一个工作目录了。这次，复制在第 9 章最后一节创建的脚本，并修改代码以测试 IOS 文件上传。输入 Linux 命令并跟随操作。`jdoe@u22s1:~/ch10_tools_dev2$` **mkdir tool7_upload_ios && cd tool7_upload_ios** `jdoe@u22s1:~/ch10_tools_dev2/tool7_upload_ios$` **cp ../../ch10_tools_dev2/tool6_make_backup/make_backup1.py ./upload_ios1.py** `# 注意使用 ../../ 向上移动两级父目录` `jdoe@u22s1:~/ch10_tools_dev2/tool7_upload_ios$` **ls -lh** `total 4.0K` `-rw-rw-r-- 1 jdoe jdoe 1.1K Nov 27 21:09 upload_ios1.py` |

在深入修改`upload_ios1.py`文件之前，我们先来了解这段代码的先决条件。首先，在思科路由器（或交换机）上成功进行 SCP 文件传输需要三个关键配置：用户必须拥有 15 级权限，必须设置`aaa authentication login`，并且应预先配置`authorization exec`。在由 TACACS 服务器控制设备访问的生产环境中，需要对脚本进行轻微修改。登录过程保持不变，但身份验证通过 TACACS 服务器进行。然而，在不使用 TACACS 服务器的环境中，可以利用本地的`aaa authorization`和`authentication`，如本例所示。脚本首先检查你的用户名是否具有 15 级权限，然后验证`aaa authentication`和`authorization`的设置。此外，为了使 SCP 文件传输正常工作，路由器必须充当 SCP 服务器。脚本通过检查是否配置了`ip scp server`命令来确保这一点。如果没有配置，它会在开始 IOS 文件传输过程之前启用 SCP 服务，并在传输完成后禁用它。生产环境中另一个关键的考虑因素是`line vty 0 15`上的 SSH 空闲超时。SCP 文件传输使用与 SSH 相同的端口，因此如果使用默认的十分钟计时器，并且你正在传输一个需要超过十分钟的大文件，则可能需要调整此设置。为方便本书操作，在两台路由器上都配置了`exec-timeout 0 0`，以启用无限的 SSH 空闲超时，而不会撤销会话。由于这是你的开发环境，你可以稍微放宽安全措施，以确保你的解决方案顺利运行。

让我们来增强`upload_ios1.py` Python 文件。完成你的 SCP IOS 上传应用程序后，你的代码应类似于以下结构。如果你想要更多功能，请随意扩展和探索各种选项。Python 脚本的美妙之处在于其自由性——与 Ansible 中的 YAML 代码不同，Python 赋予你设计师、机械师和汽车驾驶员的多重角色。相比之下，Ansible 将你限制在仅仅驾驶员的角色。使用 Python 脚本，画布由你掌控，可以打造你自己的工具。一如既往，关键代码行附有详细解释以帮助理解。

```bash
jdoe@u22s1:~/ch10_tools_dev2/tool7_upload_ios$ nano upload_ios1.py
jdoe@u22s1:~/ch10_tools_dev2/tool7_upload_ios$ cat upload_ios1.py
```

```python
# 导入必要的库
import time
from netmiko import ConnectHandler, SCPConn

# 文件路径和名称
source_newios = "/home/jdoe/ch10_tools_dev2/new_ios/c8000v-Dev-File-Only.bin"
destination_newios = "c8000v-Dev-File-Only.bin"

# 设备配置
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
devices_list = [device1, device2]

# 遍历设备进行配置和文件传输
for device in devices_list:
    # 分配必要的变量
    ip = str(device['host'])
    username = str(device['username'])

    # 建立连接
    net_connect = ConnectHandler(**device)
    net_connect.send_command("terminal length 0")

    # 获取运行配置
    showrun = net_connect.send_command("show running-config")

    # 检查权限和身份验证/授权设置
    check_priv15 = (f'username {username} privilege 15')
    aaa_authenication = "aaa authentication login default local enable"
    aaa_authorization = "aaa authorization exec default local"

    # 验证权限级别和身份验证/授权设置
    if check_priv15 in showrun:
        print(f"{username} 拥有 15 级权限 - 正常")
        if aaa_authenication in showrun:
            print("检查 aaa_authentication - 正常")
            if aaa_authorization in showrun:
                print("检查 aaa_authorization - 正常")
            else:
                print("aaa_authorization - 失败 ")
                exit()
        else:
            print("aaa_authentication - 失败 ")
            exit()
    else:
        print(f"{username} 权限不足 - 失败")
        exit()

    # 启用 SCP 服务器并传输文件
    net_connect.enable(cmd='enable 15')
    net_connect.config_mode()
    net_connect.send_command('ip scp server enable')
    net_connect.exit_config_mode()
    time.sleep(1)
    print("正在上传新 IOS，请稍候...")

    scp_conn = SCPConn(net_connect)
    scp_conn.scp_transfer_file(source_newios, destination_newios)
    scp_conn.close()
    time.sleep(1)

    # 禁用 SCP 服务器
    net_connect.config_mode()
    net_connect.send_command('no ip scp server enable')
    net_connect.exit_config_mode()
    print("-"*79)
```

| ⑤ | 请注意，`jdoe`用户已正确配置了 15 级管理员权限，但`c8kv01`和`c8kv02`路由器上未启用`aaa new model`。首先，确保你的两台路由器都已启动并且可以从 Python 服务器访问。然后，执行你的脚本以识别返回的错误信息。正如你从 Python 的其他经验中学到的，遇到和排查各种错误是程序员日常训练的基本组成部分。

```
# 使用 fping 检查与路由器的连接。
jdoe@u22s1:~/ch10_tools_dev2/tool7_upload_ios$ fping 192.168.127.111 192.168.127.222
192.168.127.111 is alive
192.168.127.222 is alive

# 或者，使用 ping_1.py 工具进行连接测试。
jdoe@u22s1:~/ch10_tools_dev2/tool7_upload_ios$ python ../../ch10_tools_dev2/tool1_ping/ping_1.py
Sending ICMP packets to 192.168.127.111
*[...为简洁起见省略输出]*
Sending ICMP packets to 192.168.127.222
*[...为简洁起见省略输出]*
```

现在运行 `upload_ios1.py` 命令。你应该会看到一个与 `aaa` 配置相关的错误。

```
jdoe@u22s1:~/ch10_tools_dev2/tool7_upload_ios$ python upload_ios1.py
jdoe has level 15 privilege - OK
aaa_authentication – FAILED
```

| ⑥ | 现在复制`upload_ios1.py`文件并创建另一个文件来在你的路由器上配置`aaa`配置。因为你只有两台设备，你可以打开控制台来配置它们，但最好假设库存中有 200 台路由器需要配置。完成你的配置脚本后，它应该看起来像这样：

```
jdoe@u22s1:~/ch10_tools_dev2/tool7_upload_ios$ cp upload_ios1.py config_aaa.py
jdoe@u22s1:~/ch10_tools_dev2/tool7_upload_ios$ nano config_aaa.py
jdoe@u22s1:~/ch10_tools_dev2/tool7_upload_ios$ cat config_aaa.py
from netmiko import ConnectHandler

# 设备信息
device1 = {
    'device_type': 'cisco_ios',
    'host': '192.168.127.111',
    'username': 'jdoe',
    'password': 'cisco123',
    'secret': 'cisco123'
}

device2 = {
    'device_type': 'cisco_ios',
    'host': '192.168.127.222',
    'username': 'jdoe',
    'password': 'cisco123',
    'secret': 'cisco123'
}

devices_list = [device1, device2]

for device in devices_list:
    net_connect = ConnectHandler(**device)
    net_connect.enable()
    # AAA 配置
    commands = [
        'aaa new-model',
        'aaa authentication login default local enable'
    ]
    output = net_connect.send_config_set(commands)
    print(output)
    # 保存配置
    save_output = net_connect.save_config()
    print(save_output)
    net_connect.disconnect()
```

| ⑦ | 请注意，如果你在第 8 章中没有配置`enable secret cisco123`或`enable password cisco123`命令，`netmiko`脚本可能会遇到问题。你必须在两台路由器上都配置`enable password/secret`。许多网络工程师经常忽略此安全配置。为了加强安全措施，配置此设置至关重要。在你的演示实验室中，你最初没有配置`enable secret/password`，所以我通过`c8kv01`和`c8kv02`的控制台手动设置了它们。

```
在 c8kv01 控制台上：
c8kv01# conf t
c8kv01(config)# enable secret cisco123

在 c8kv02 控制台上：
c8kv02# conf t
c8kv02(config)# enable secret cisco123
```

| ⑧ | 现在回到`u22s1`服务器。执行 Python 脚本以添加所需的`aaa`配置并保存文件。如果你的脚本工作正常，输出应如下所示。

```
jdoe@u22s1:~/ch10_tools_dev2/tool7_upload_ios$ python config_aaa.py
configure terminal
Enter configuration commands, one per line.  End with CNTL/Z.
c8kv01(config)#aaa new-model
c8kv01(config)#aaa authentication login default local enable
c8kv01(config)#end
c8kv01#
write mem
Building configuration...
[OK]
c8kv01#
configure terminal
Enter configuration commands, one per line.  End with CNTL/Z.
c8kv02(config)#aaa new-model
c8kv02(config)#aaa authentication login default local enable
c8kv02(config)#end
c8kv02#
write mem
Building configuration...
[OK]
c8kv02#
```

或者，你可以通过 SSH 或控制台连接将以下`aaa`配置添加到两台路由器：

```
在 c8kv01 控制台上：
c8kv01(config)# aaa new-model
c8kv01(config)# aaa authentication login default local enable

在 c8kv02 控制台上：
c8kv02(config)# aaa new-model
c8kv02(config)# aaa authentication login default local enable
```

| ⑨ | 现在再次运行 IOS 上传应用程序，观察脚本在何处停止。尽管管理员用户`jdoe`拥有 15 级权限，但脚本抱怨用户没有正确的权限，因为它现在已移至`aaa local authentication`。**最后的 aaa 配置，**`aaa authorization exec default local`**，是解决此问题所必需的。**

```
jdoe@u22s1:~/ch10_tools_dev2/tool7_upload_ios$ python upload_ios1.py
jdoe has not enough privilege – FAILED
```

| ⑩ | 为了解决这个问题，将最后的`aaa`配置添加到两台路由器。`jdoe@u22s1:~/ch10_tools_dev2/tool7_upload_ios$` `cp config_aaa.py config_aaa_all.py` `jdoe@u22s1:~/ch10_tools_dev2/tool7_upload_ios$` `nano config_aaa_all.py` `jdoe@u22s1:~/ch10_tools_dev2/tool7_upload_ios$` `cat config_aaa_all.py` *[...为简洁起见省略输出]* `for device in devices_list:` `net_connect = ConnectHandler(**device)` `net_connect.enable()` `# AAA 配置` `commands = [` `'aaa new-model',` `'aaa authentication login default local enable'` `,` `'aaa authorization exec default local'` `]` *[...为简洁起见省略输出]* 你可以使用路由器控制台，但也许将这条命令添加到你的`config_aaa.py`文件的命令列表中会更简单。我将复制这个文件，将其命名为`config_aaa_all.py`，然后执行脚本。 |

|   | `jdoe@u22s1:~/ch10_tools_dev2/tool7_upload_ios$` `python config_aaa_all.py` *[...为简洁起见省略输出]* `c8kv01(config)#aaa authorization exec default local` *[...为简洁起见省略输出]* `c8kv02(config)#aaa authorization exec default local` *[...为简洁起见省略输出]* 或者，你可以通过控制台连接在每台路由器上配置此设置。`在 c8kv01 控制台上：` `c8kv01(config)#` `aaa authorization exec default local` `在 c8kv02 控制台上：` `c8kv02(config)#` `aaa authorization exec default local` |

| ⑪ | 等等！在运行脚本之前先停一下。访问每台路由器的控制台并启用 SCP 调试。此步骤允许你通过控制台监控和分析文件传输。在开发过程中调试此类流量对于确保应用程序正常运行至关重要。`在 c8kv01 控制台上：` `c8kv01#` `debug ip scp` `Incoming SCP debugging is on` `c8kv01#` `terminal monitor` `# 如果通过 SSH 连接` `在 c8kv02 控制台上：` `c8kv02#` `debug ip scp` `Incoming SCP debugging is on` `c8kv02#` `terminal monitor` `# 如果通过 SSH 连接` |

| ⑫ | 现在，重新运行`upload_ios1.py`脚本。如果所有配置验证都已通过，将开始为第一台路由器传输新的 IOS 文件。一旦`c8kv01`上的文件传输完成，相同的脚本将为第二台路由器`c8kv02`执行。此演示仅涉及在两台路由器上上传 IOS，但请考虑需要 IOS 镜像的数百台路由器的场景。此外，现在你可以灵活地安排此脚本在非工作时间运行，无需长时间监控屏幕。**这也许是自动化此类单调重复任务最有价值的方面。** 在开发过程中，用户名、密码和密钥会打印在屏幕上，以检查正在开发的应用程序是否按设计工作，但在生产实施中，你必须禁用任何多余的`print()`语句。如前所述，`print()`函数是为你服务的；计算机不必将信息输出到屏幕（见图 10-1）。`jdoe@u22s1:~/ch10_tools_dev2/tool7_upload_ios$` `python upload_ios1.py` ![](img/563130_2_En_10_Fig1_HTML.jpg) 一张截图显示了 /ch21/tool7_upload_ios$ python upload_ios1.py 文件的输出状态，分为 4 组。它列出了 jdoe has level 15 privilege、check aaa authentication 和 check aaa authorization 的 OK 状态，并附有文本 new IOS uploading in progress。图 10-1 upload_ios1.py 执行输出 |

| ⑬ | 当脚本运行时，检查两台路由器的终端屏幕。如果你观察到以下屏幕日志，则表明新的 IOS 文件传输已成功完成。检查两台路由器上已上传的文件并保存配置以完成任务（见图 10-2）。![](img/563130_2_En_10_Fig2_HTML.jpg) 一张截图包含两个重叠的 PuTTY 窗口，分别对应 c8kv01 和 c8kv02。它们包含日志数据，包括日期、时间、登录成功、由 jdoe 在 vty 3 上从控制台配置、接收到的路径、清理后的路径以及其他消息。图 10-2 c8kv01 和 c8kv02 顺序测试 IOS 上传完成 |

| ⑭ | 第一个 IOS 升级脚本运行良好，但它一次只上传一个设备，换句话说，是顺序执行的。第二台路由器必须等待第一台上传完成后才能开始接收测试 IOS 文件。**为了实现并行文件上传，你可以使用 Python 的 threading 模块。Python 的 threading 模块通过创建线程（独立的代码执行序列）来实现并发执行。这些线程并发运行，共享相同的内存空间，但拥有各自的执行路径。** 它用于同时执行多个任务，提高 Python 程序的效率和响应能力。有趣的是，尽管 Ansible 主要基于 Python，但它并不直接使用 Python 的 threading 模块。相反，它通过诸如`async`或`async_task`之类的模块使用基于任务的系统来并发执行任务，但这并非基于 Python 的原生线程。Ansible 使用其自己的执行引擎来管理并行性和异步操作（见图 10-3）。![](img/563130_2_En_10_Fig3_HTML.jpg) 一张窗口截图，分为两列，以不同的颜色渐变和符号高亮显示了一个 66 行和一个 77 行代码文件中的各种代码差异。图 10-3 在 Notepad++ 上比较 upload_ios1.py 与 upload_ios2_parallel.py |

|   | 将第一个和第二个 IOS 上传 Python 脚本并排放置，如图 10-3 所示，除了末尾为线程添加的额外代码外，大部分代码几乎相同。你将复制最后一个脚本并创建并行 IOS 上传脚本，该脚本使用 Python 的 threading 模块并行上传文件。你只需要修改几行代码，将主上传脚本变成一个函数，然后使用脚本添加线程。是时候执行并开始应用了。`jdoe@u22s1:~/ch10_tools_dev2/tool7_upload_ios$` `cp upload_ios1.py upload_ios2_parallel.py` `jdoe@u22s1:~/ch10_tools_dev2/tool7_upload_ios$` `nano upload_ios2_parallel.py` `jdoe@u22s1:~/ch10_tools_dev2/tool7_upload_ios$` `cat upload_ios2_parallel.py` `import time` `from netmiko import ConnectHandler, SCPConn` `import threading` `source_newios = "/home/jdoe/ch10_tools_dev2/new_ios/c8000v-Dev-File-Only.bin"` `destination_newios = "c8000v-Dev-File-Only.bin"` `device1 = {` `'device_type': 'cisco_xe',` `'host': '192.168.127.111',` `'username': 'jdoe',` `'password': 'cisco123',` `'secret': 'cisco123'` `}` `device2 = {` `'device_type': 'cisco_xe',` `'host': '192.168.127.222',` `'username': 'jdoe',` `'password': 'cisco123',` `'secret': 'cisco123'` `}` |

|   | `devices_list = [device1, device2]`
`def upload_file(device):`
`    ip = str(device['host'])`
`    username = str(device['username'])`
`    net_connect = ConnectHandler(**device)`
`    net_connect.send_command("terminal length 0")`
`    showrun = net_connect.send_command("show running-config")`
`    check_priv15 = (f'username {username} privilege 15')`
`    aaa_authenication = "aaa authentication login default local enable"`
`    aaa_authorization = "aaa authorization exec default local"`
`    if check_priv15 in showrun:`
`        print(f"{username} 拥有 15 级权限 - 正常")`
`        if aaa_authenication in showrun:`
`            print("检查 aaa_authentication - 正常")`
`            if aaa_authorization in showrun:`
`                print("检查 aaa_authorization - 正常")`
`            else:`
`                print("aaa_authorization - 失败 ")`
`                exit()`
`        else:`
`            print("aaa_authentication - 失败 ")`
`            exit()`
`    else:`
`        print(f"{username} 权限不足 - 失败")`
`        exit()`
`    net_connect.enable(cmd='enable 15')`
`    net_connect.config_mode()`
`    net_connect.send_command('ip scp server enable')`
`    net_connect.exit_config_mode()`
`    time.sleep(1)`
`    print(f"正在向 {ip} 上传新 IOS，请稍候...")`
`    scp_conn = SCPConn(net_connect)`
`    scp_conn.scp_transfer_file(source_newios, destination_newios)`
`    scp_conn.close()`
`    time.sleep(1)`
`    net_connect.config_mode()`
`    net_connect.send_command('no ip scp server enable')`
`    net_connect.exit_config_mode()`
`    print(f"向 {ip} 的上传已完成。")`
`    print("-"*79)`
`# 为每个设备创建线程并开始并行上传文件`
`threads = []`
`for device in devices_list:`
`    thread = threading.Thread(target=upload_file, args=(device,))`
`    thread.start()`
`    threads.append(thread)`
`# 等待所有线程完成后再继续`
`for thread in threads:`
`    thread.join()`
`print("所有文件上传已完成。")` |

| ⑮ | 现在执行新的 Python 脚本。它将使用两个独立的进程并行上传测试 IOS 文件。现在你可以将同一个文件上传到多个设备，减少延迟并节省时间，从而提高效率。
`jdoe@u22s1:~/ch10_tools_dev2/tool7_upload_ios$` **python upload_ios2_parallel.py**
`jdoe has level 15 privilege - OK`
`check_aaa_authentication - OK`
`check_aaa_authorization - OK`
`jdoe has level 15 privilege - OK`
`check_aaa_authentication - OK`
`check_aaa_authorization - OK`
`New IOS uploading in progress to 192.168.127.222! Please wait...`
`New IOS uploading in progress to 192.168.127.111! Please wait...`
`Upload to 192.168.127.222 completed.`
`----------------------------------------------------------------------`
`Upload to 192.168.127.111 completed.`
`----------------------------------------------------------------------`
`All file uploads completed.` |

| ⑯ | 当你观察调试控制台时，可以看到上传几乎是同时进行的。文件触发有轻微延迟，但几乎是并行的（见图 10-4）。
![](img/563130_2_En_10_Fig4_HTML.jpg)
一张截图包含两个重叠的 PuTTY 窗口，分别对应 c8kv01 和 c8kv02。它们包含日志数据，包括日期、时间、登录成功、由 jdoe 在 vty 3 上从控制台配置、清理后的路径、接收文件大小以及其他消息。
图 10-4 c8kv01 和 c8kv02 并行测试 IOS 上传进行中 |

你已经完成了工具 7 的编写，学会了在思科路由器上使用 SCP 构建 Cisco IOS 文件上传工具。最初的脚本按顺序运行，所有任务均使用单线程，这限制了并发操作。在改进版本中，你将其转变为并行文件上传应用，显著提升了效率并缩短了上传时间。Python 开发中经常涉及代码重构，以优化性能并简化执行流程，从而实现更顺畅的操作。接下来，你将学习开发一个工具，用于检查路由器闪存中已上传 IOS 文件的 MD5 值。

### 工具开发 8：检查思科设备闪存中新 IOS 的 MD5 值

在 Cisco IOS 上传工具的上一个开发阶段，你成功将用于 DevOps 的临时 IOS 版本上传到了`c8kv01`和`c8kv02`路由器。下一步是创建一个脚本，用于验证`verify IOS_file`命令，并确认存储在路由器闪存中的 IOS 副本的 MD5 值。在此迭代中，脚本仅在实际 IOS 文件位于`flash:/`根目录时才会执行。它将运行验证命令，并使用正则表达式检查预期的`'Verified'`输出，以确认 IOS 验证成功。成功后，脚本将显示闪存中原始 IOS 文件和新 IOS 文件的 MD5 值。此外，你需要确保即使第一台路由器在网络中不可达，应用程序也能继续运行。为此，你将引入一个`netmiko`超时异常。

尽管脚本在遇到异常时应持续执行，直到处理完列表中的最后一个设备，**但必须认识到，虽然 Python 线程能显著提升效率，但在特定场景下，采用单线程进行顺序任务更为有利。这在处理** **关键任务网络** **和安全设备** **时尤其如此。采取谨慎、逐步的方法有助于降低同时中断多个设备上多项服务的风险。在某些情况下，更慢但更审慎的方法比优先考虑速度更为有益。**

在网络自动化领域，一个主要关注点在于减少特定任务所需的时间，因为资源时间通常被视为一种开销。然而，在极少数情况下，精确性远比自动化过程的速度更为重要。这两个概念看似矛盾，但确定应用程序的速度和逻辑必须与你希望在自动化任务中实现的目标保持一致。

接下来，让我们创建并测试这个新应用。

| # | 任务 |

| --- | --- |

| ① | 像往常一样，首先创建一个新目录，然后创建你的新 Python 脚本。
`jdoe@u22s1:~/ch10_tools_dev2/tool7_upload_ios$` **cd ..**
`jdoe@u22s1:~/ch10_tools_dev2$` **mkdir tool8_md5_cisco && cd tool8_md5_cisco** |

这个脚本的大部分内容与上一个类似。让我们快速重构代码，以验证命令并将用户提供的 MD5 值与路由器上计算的 MD5 值进行比较。应用程序的流程将取决于这两个 MD5 值比较的结果。你的脚本在完成 Cisco IOS 路由器的 IOS MD5 校验应用程序后，应类似于以下内容。请记住，你的脚本不必与此完全一致，但应经过优化且功能正常。逐行编写代码是一种有益的练习，能让你深入了解专业的编码体验。如果你喜欢独立处理所有方面，那么你会从编写代码行中找到乐趣。

`jdoe@u22s1:~/ch10_tools_dev2/tool8_md5_cisco$` `nano md5_verify1.py`

`jdoe@u22s1:~/ch10_tools_dev2/tool8_md5_cisco$` `cat md5_verify1.py`

```python
from netmiko import ConnectHandler, SCPConn
import threading
import time
import re
from netmiko import NetMikoTimeoutException

# 验证参数
destination_newios = "c8000v-Dev-File-Only.bin"  # 来自开发 7
newiosmd5 = "563797308a3036337c3dee9b4ab54649"  # 来自开发 7

# 设备配置
device1 = {
    'device_type': 'cisco_xe',
    'host': '192.168.127.111',
    'username': 'jdoe',
    'password': 'cisco123',
    'secret': 'cisco123',
    'global_delay_factor': 2,  # 将 netmiko 命令运行速度减慢两倍
    'read_timeout_override': 90,  # 这对于大型输出命令很重要且是必需的
}

device2 = {
    'device_type': 'cisco_xe',
    'host': '192.168.127.222',
    'username': 'jdoe',
    'password': 'cisco123',
    'secret': 'cisco123',
    'global_delay_factor': 2,
    'read_timeout_override': 90,  # 这对于大型输出命令很重要且是必需的
}

devices_list = [device1, device2]

def upload_file(device):
    ip = str(device['host'])
    try:
        net_connect = ConnectHandler(**device)
        net_connect.send_command("terminal length 0")
        locate_newios = net_connect.send_command(f"show flash: &#124; in {destination_newios}")
        # 如果在路由器的闪存中找到新 IOS，则运行此脚本
        if destination_newios in locate_newios:
            # Cisco IOS/IOS XE 验证命令，运行并将变量 result 赋值为输出
            result = net_connect.send_command(f"verify /md5 flash:{destination_newios} {newiosmd5}", read_timeout=120)
            print(f"正在连接到 {ip}...")  # 打印已连接设备的 IP 地址
            print(result)
            net_connect.disconnect()
            p1 = re.compile(r'Verified')  # 用于匹配单词 'Verified' 的正则表达式 (re) 编译器
            p2 = re.compile(r'[a-fA-F0-9]{31}[a-fA-F0-9]')  # 用于匹配 MD5 值的 re 编译器
            verified = p1.findall(result)  # 如果在结果中找到 'Verified'，则运行脚本的此部分
            newiosmd5flash = p2.findall(result)
            if verified:
                result = True
                print(f"正在连接到 {ip}...")  # 打印已连接设备的 IP 地址
                print("MD5 值匹配！继续")
                print("服务器上新 IOS 的 MD5 : ", newiosmd5)
                print("闪存中新 IOS 的 MD5  : ", newiosmd5flash[0])
                print("-" * 79)
            else:
                # 如果在结果中未找到 'Verified'，则打印并退出应用程序
                result = False
                print(f"正在连接到 {ip}...")  # 打印已连接设备的 IP 地址
                print("MD5 值不匹配！退出。")
                print("-" * 79)
                exit()
        else:
            # 如果在路由器的闪存中未找到新 IOS 文件，则打印该语句
            print(f"正在连接到 {ip}...")  # 打印已连接设备的 IP 地址
            print("在路由器闪存中未找到新 IOS。继续下一个设备...")
            print("-" * 79)
    except NetMikoTimeoutException as e:
        # 处理由于网络问题导致的超时错误
        print(f'连接到 {ip} 超时')
        print("-" * 79)
    except Exception as unknown_error:
        # 将其他错误作为异常处理
        print(f'发生未知错误: {unknown_error}')
        print("-" * 79)

def perform_verification_and_upload(devices):
    threads = []
    for device in devices:
        thread = threading.Thread(target=upload_file, args=(device,))
        thread.start()
        threads.append(thread)
    for thread in threads:
        thread.join()
    print("所有文件上传和验证已完成。")

perform_verification_and_upload(devices_list)
```

### ③
确保两台路由器都已开机并处于正常运行模式。运行应用程序以检查存储在`c8kv01`和`c8kv02`的`flash:`中的新上传 IOS 映像文件的 MD5 值。如果一切正常，你应该会得到与此处所示相同的输出。为节省空间，部分输出已被截断。

```
jdoe@u22s1:~/ch10_tools_dev2/tool8_md5_cisco$ python md5_verify1.py
Connecting to 192.168.127.222...
... truncated ...
.................................................................Done!
Verified (bootflash:c8000v-Dev-File-Only.bin) = 563797308a3036337c3dee9b4ab54649
Connecting to 192.168.127.111...
... truncated ...
.................................................................Done!
Verified (bootflash:c8000v-Dev-File-Only.bin) = 563797308a3036337c3dee9b4ab54649
```

```
Connecting to 192.168.127.222...
MD5 values MATCH! Continue
MD5 of new IOS on Server :  563797308a3036337c3dee9b4ab54649
MD5 of new IOS on flash  :  563797308a3036337c3dee9b4ab54649
---------------------------------------------------------------------
Connecting to 192.168.127.111...
MD5 values MATCH! Continue
MD5 of new IOS on Server :  563797308a3036337c3dee9b4ab54649
MD5 of new IOS on flash  :  563797308a3036337c3dee9b4ab54649
---------------------------------------------------------------------
All file uploads and verifications completed.
```

**警告！** 用于此测试的文件仅为 37.1MB。但是，如果你将其替换为超过 700+MB 的真实 IOS-XE 文件，你很可能会遇到`"Unknown error occurred: Pattern not detected:"`错误。这是`netmiko`的一个已知问题，用户在运行需要很长时间的命令（例如`show tech`和`verify /md5`命令）时会遇到此问题。解决方法是在命令中添加`read_timeout=90`，或者在设备级别使用`read_timeout_override': 90`覆盖 Netmiko `ConnectHandler`的值。我将这些添加到脚本中，但此处未显示。有关此`netmiko`问题的更多信息，请参阅此 URL：[`https://pynet.twb-tech.com/blog/netmiko-read-timeout.xhtml`](https://pynet.twb-tech.com/blog/netmiko-read-timeout.xhtml)。

### ④
为了模拟`c8kv01`不在网络上（无法访问）的场景，请禁用`GigabitEthernet1`。你必须通过 VMware Workstation 的主控制台禁用该端口（参见图 10-5）。

```
c8kv01# configure terminal
c8kv01(config)# interface GigabitEthernet1
c8kv01(config-if)# shutdown
```

![](img/563130_2_En_10_Fig5_HTML.jpg)
VMware Workstation 窗口的屏幕截图，左侧有一个库面板，右侧有一个窗格。该面板在我的电脑下有 7 个文件。该窗格选中了 c 8 k v 01 选项卡，其中包含用户访问验证数据，包括用户名、密码、输入配置命令等。
图 10-5 在 VMware 控制台上关闭 c8kv01 上的 GigabitEthernet1 接口

### ⑤
现在重新运行 Python 脚本以检查结果。因为你已经添加了一个异常来处理此问题，所以脚本将继续运行直到结束。如果未添加异常处理程序，你将看到以下错误：

```
jdoe@u22s1:~/ch10_tools_dev2/tool8_md5_cisco$ python md5_verify1.py
Connecting to 192.168.127.222...
... truncated ...
.................................................................Done!
Verified (bootflash:c8000v-Dev-File-Only.bin) = 563797308a3036337c3dee9b4ab54649
```

```
Connecting to 192.168.127.222...
MD5 values MATCH! Continue
MD5 of new IOS on Server :  563797308a3036337c3dee9b4ab54649
MD5 of new IOS on flash  :  563797308a3036337c3dee9b4ab54649
----------------------------------------------------------------------
Timeout error to : 192.168.127.111
----------------------------------------------------------------------
All file uploads and verifications completed.
```

如你所见，Python 脚本很好地处理了连接错误。请注意，在排查与连接相关的问题时，考虑可能导致连接问题的各种常见根本原因至关重要。这些问题通常源于诸如主机名或 IP 地址配置错误、连接尝试期间 TCP 端口使用不正确，或中间防火墙阻止访问造成的潜在障碍等因素。解决这些因素对于确保无缝连接至关重要。具体来说，在设备设置方面，有一个位于 IP 地址 192.168.127.111 并使用端口 22 进行通信的`cisco_xe`设备，在此处，对配置准确性和防火墙权限的细致关注对于维持可靠连接至关重要。

### ⑥
为了模拟缺少 IOS 文件的场景，请从`c8kv01`删除`Dev-File-Only` IOS 文件。之后，你将在路由器上取消关闭`GigabitEthernet1`端口，并验证你的脚本是否正常运行。在下一步执行脚本之前，请确保`c8kv01`已连接到网络。你可以继续在 VMware Workstation 控制台中操作以简化此过程（参见图 10-6）。

```
c8kv01# delete flash:c8000v-Dev-File-Only.bin
Delete filename [c8000v-Dev-File-Only.bin]?
Delete bootflash:/c8000v-Dev-File-Only.bin? [confirm]
c8kv01# configure terminal
c8kv01(config)# interface GigabitEthernet1
c8kv01(config-if)# no shutdown
```

![](img/563130_2_En_10_Fig6_HTML.jpg)
一个窗口的屏幕截图，显示了 c 8 k v 01 的日志数据。它包括命令 show flash colon in dev-file-only dot bin, delete flash colon c 8000 v-dev-file-only dot bin, delete filename, delete bootflash, configure terminal, interface Gigabit Ethernet 1, no shut 等。
图 10-6 在 VMware 控制台上删除 IOS 文件并启用 c8kv01 上的 GigabitEthernet1 接口

### 工具开发 8：验证上传的 IOS 文件

| ⑦ | 重新运行脚本。它应该会顺利运行并持续到完成。你的 Python 脚本应优雅地处理任何文件丢失错误，确保它们不会阻止脚本的进度或成为障碍。
```
jdoe@u22s1:~/ch10_tools_dev2/tool8_md5_cisco$ python md5_verify1.py
Connecting to 192.168.127.222...
... truncated ...
.................................................................Done!
Verified (bootflash:c8000v-Dev-File-Only.bin) = 563797308a3036337c3dee9b4ab54649
Connecting to 192.168.127.222...
MD5 values MATCH! Continue
MD5 of new IOS on Server :  563797308a3036337c3dee9b4ab54649
MD5 of new IOS on flash  :  563797308a3036337c3dee9b4ab54649
----------------------------------------------------------------------
Connecting to 192.168.127.111...
No new IOS found on router's flash. Continue to next device...
----------------------------------------------------------------------
All file uploads and verifications completed.
```

| ⑧ | 为准备下一个实验，请通过修改 IOS 上传脚本来上传真实的 IOS 文件。
```
jdoe@u22s1:~/ch10_tools_dev2$ ls new_ios
c8000v-Dev-File-Only.bin  c8000v-universalk9.17.06.05a.SPA.bin
jdoe@u22s1:~/ch10_tools_dev2$ md5sum new_ios/c8000v-universalk9.17.06.05a.SPA.bin
13f0161a50210f2f21618fc59c5f5343  new_ios/c8000v-universalk9.17.06.05a.SPA.bin
jdoe@u22s1:~/ch10_tools_dev2$ cd tool7_upload_ios/
jdoe@u22s1:~/ch10_tools_dev2/tool7_upload_ios$ ls
config_aaa.py  config_aaa_all.py  upload_ios1.py  upload_ios1_tmp.py  upload_ios2_parallel.py
jdoe@u22s1:~/ch10_tools_dev2/tool7_upload_ios$ cp upload_ios2_parallel.py upload_ios3_parallel.py
jdoe@u22s1:~/ch10_tools_dev2/tool7_upload_ios$ nano upload_ios3_parallel.py
jdoe@u22s1:~/ch10_tools_dev2/tool7_upload_ios$ cat upload_ios3_parallel.py
```
*[...为简洁起见已省略]*
```
source_newios = "/home/jdoe/ch10_tools_dev2/new_ios/c8000v-universalk9.17.06.05a.SPA.bin"
destination_newios = "c8000v-universalk9.17.06.05a.SPA.bin"
```
*[...为简洁起见已省略]*
你只需要将文件名更改为 Cisco c8000v 的真实 IOS-XE 文件名。

| ⑨ | （可选）在两台路由器上启用 `debug ip scp`（参见图 10-7）。
![](img/563130_2_En_10_Fig7_HTML.jpg)
屏幕截图显示了两个重叠的 c8kv01 和 c8kv02 的 PuTTY 窗口。它们包括日志数据以及日期、时间、登录成功、由 jdoe 在 vty3 上从控制台配置、路径已接收、清理后的路径、发送、recv、chunk 和其他消息。
图 10-7 c8kv01 和 c8kv02 SSH PuTTY 会话，启用了 `debug ip scp` 的示例

| ⑩ | 从 `u22s1` 服务器运行 `python upload_ios3_parallel.py` 命令。
```
jdoe@u22s1:~/ch10_tools_dev2/tool7_upload_ios$ python upload_ios3_parallel.py
jdoe has level 15 privilege - OK
check_aaa_authentication - OK
check_aaa_authorization - OK
jdoe has level 15 privilege - OK
check_aaa_authentication - OK
check_aaa_authorization - OK
New IOS uploading in progress to 192.168.127.222! Please wait...
New IOS uploading in progress to 192.168.127.111! Please wait...
```

| ⑪ | 从你的路由器控制台，运行 `dir` 或 `show flash:` 命令以检查正确的 IOS 文件是否正在并行上传到两台路由器（参见图 10-8）。
![](img/563130_2_En_10_Fig8_HTML.jpg)
屏幕截图显示了两个重叠的 PuTTY 窗口，其中包含 bootflash 目录下的文件列表，以及它们各自的日期、时间、文件名（位于 rw 和 drwx 下）。其中一个窗口突出显示了 `c8000v-universalk9.17.06.05a.SPA.bin` 文件。
图 10-8 将真实的 c8000v IOS .bin 文件上传到 c8kv01 和 c8kv02

| ⑫ | 当你从 `u22s1` 上的 Python 文件收到以下消息时，你的文件上传已成功完成，你可以准备进行下一个开发实验了。
```
jdoe@u22s1:~/ch10_tools_dev2/tool7_upload_ios$ python upload_ios3_parallel.py
```
*[...为简洁起见已省略]*
```
Upload to 192.168.127.222 completed.
----------------------------------------------------------------------
Upload to 192.168.127.111 completed.
----------------------------------------------------------------------
All file uploads completed.
```

**在开发 Python 工具的过程中，反复测试脚本以验证自动化任务的可重复性，并确保始终获得预期的结果至关重要。** 一旦出现故障，必须彻底调查并查明根本原因，然后相应地修正问题。这将避免软件缺陷或工作疏漏暴露在生产网络中。

### 工具开发 9：停止或重新加载路由器的选项

在本实验中，你的任务是创建一个脚本，为用户提供两个选项：一个用于修改启动系统、备份运行配置并执行重新加载；另一个用于退出应用程序，以便稍后重新加载。要执行第一个选项，你需要编写修改启动系统、保存更改的代码，并可选择创建运行配置的备份，以便将来验证修改内容。

| # | 任务 |
| --- | --- |
| ① | 导航到 `ch10_tools_dev2` 目录，为本节创建一个新文件夹，并生成一个新的基础脚本来开始你的开发。
```
jdoe@u22s1:~/ch10_tools_dev2/tool8_md5_cisco$ cd ..
jdoe@u22s1:~/ch10_tools_dev2$ mkdir tool9_yes_no && cd tool9_yes_no
```

在此迭代中，你将编写一个简洁的是/否函数，该函数预期输入格式为 `yes/y` 或 `no/n`。如果用户输入其他内容，`yes_or_no` 函数将重新提示他们，直到收到正确的输入。这种方法可以保持对输入的控制，有效地引导脚本的执行。`yes/y` 响应会启动路由器的配置调整，然后进行重载。相反，选择 `no/n` 则退出应用程序，将重载操作推迟到以后进行。

```bash
jdoe@u22s1:~/ch10_tools_dev2/tool9_yes_no$ nano yes_no1.py
jdoe@u22s1:~/ch10_tools_dev2/tool9_yes_no$ cat yes_no1.py
```

```python
yes = ['yes', 'y']
no = ['no', 'n']

def yes_or_no():
    resp = input("您想重载您的设备吗？ (y/n)? ").lower()
    if resp in yes:
        print("是")
    elif resp in no:
        print("否")
    else:
        yes_or_no()

yes_or_no()
print("所有任务已完成。")
```

完成初始的是/否脚本后，按照以下步骤执行脚本并进行测试：

```bash
jdoe@u22s1:~/ch10_tools_dev2/tool9_yes_no$ python yes_no1.py
您想重载您的设备吗？ (y/n)? y
是
所有任务已完成。
jdoe@u22s1:~/ch10_tools_dev2/tool9_yes_no$ python yes_no1.py
您想重载您的设备吗？ (y/n)? yes
是
所有任务已完成。
jdoe@u22s1:~/ch10_tools_dev2/tool9_yes_no$ python yes_no1.py
您想重载您的设备吗？ (y/n)? N
否
所有任务已完成。
jdoe@u22s1:~/ch10_tools_dev2/tool9_yes_no$ python yes_no1.py
您想重载您的设备吗？ (y/n)? NO
否
所有任务已完成.
jdoe@u22s1:~/ch10_tools_dev2/tool9_yes_no$ python yes_no1.py
您想重载您的设备吗？ (y/n)? sure
您想重载您的设备吗？ (y/n)? why not?
您想重载您的设备吗？ (y/n)? 12345
您想重载您的设备吗？ (y/n)? OK
您想重载您的设备吗？ (y/n)? YeS
是
所有任务已完成。
```

（可选）你可以像接下来演示的那样编写初始工具，它看起来结构良好。然而，编写过于复杂的代码而非简洁的代码可能会带来挑战。虽然这段代码本身是一个不错的工具，但在集成时发现缩进过深，违反了 PEP 8 风格指南中规定的 Python 准则。因此，目标应聚焦于创建适合场景且符合 PEP 8 风格指南的工具。

```bash
jdoe@u22s1:~/ch10_tools_dev2/tool9_yes_no$ cp yes_no1.py yes_no2.py
jdoe@u22s1:~/ch10_tools_dev2/tool9_yes_no$ nano yes_no2.py
jdoe@u22s1:~/ch10_tools_dev2/tool9_yes_no$ cat yes_no2.py
```

```python
def yes_or_no():
    # 将用户响应映射到布尔值的字典
    valid_responses = {'yes': True, 'y': True, 'no': False, 'n': False}
    while True:  # 循环直到收到有效响应
        resp = input("您想重载您的设备吗？ (y/n)? ").lower()
        # 检查响应是否在 valid_responses 字典中
        if resp in valid_responses:
            return valid_responses[resp]  # 返回对应的布尔值
        print("请输入 'yes' 或 'no'。")

# 调用函数获取用户的选择
user_choice = yes_or_no()

# 根据用户的选择输出
if user_choice:
    print("您已选择重载您的设备。")
else:
    print("您选择不重载设备。")

# 完成消息
print("所有任务已完成。")
```

多次运行“是/否”应用程序，提供你的响应。验证该工具是否完全按照你的设计运行。此版本的应用程序不会用于你的集成——将使用第一个版本。但是，如果你想在集成中查看此版本，请下载名为 `reload_yes_no2.py` 的文件作为参考。

```bash
jdoe@u22s1:~/ch10_tools_dev2/tool9_yes_no$ python yes_no2.py
您想重载您的设备吗？ (y/n)? N
您选择不重载设备。
所有任务已完成。
jdoe@u22s1:~/ch10_tools_dev2/tool9_yes_no$ python yes_no2.py
您想重载您的设备吗？ (y/n)? NO
您选择不重载设备。
所有任务已完成。
jdoe@u22s1:~/ch10_tools_dev2/tool9_yes_no$ python yes_no2.py
您想重载您的设备吗？ (y/n)? Kangaroo
请输入 'yes' 或 'no'。
您想重载您的设备吗？ (y/n)? Sure
请输入 'yes' 或 'no'。
您想重载您的设备吗？ (y/n)? 54321
请输入 'yes' 或 'no'。
您想重载您的设备吗？ (y/n)? OK
请输入 'yes' 或 'no'。
您想重载您的设备吗？ (y/n)? Yes
您已选择重载您的设备。
所有任务已完成。
jdoe@u22s1:~/ch10_tools_dev2/tool9_yes_no$ python yes_no2.py
您想重载您的设备吗？ (y/n)? y
您已选择重载您的设备。
所有任务已完成。
```

是时候利用你的一个基础脚本来处理这个场景了。你将使用 `yes_no1.py` 脚本作为基础来开发你的重载应用程序。首先复制一份并命名为 `reload_yes_no1.py`。此脚本将通过比较 `show dir` 输出来验证路由器闪存中是否存在新的 IOS 文件。如果检测到新的 IOS，它将修改设备上的启动系统语句，保存配置，执行特定的 `show` 命令以捕获重载前的运行状态，最后重载路由器。相反，如果在闪存中未找到匹配的 IOS 文件名，应用程序将遇到错误并退出。

```bash
jdoe@u22s1:~/ch10_tools_dev2/tool9_yes_no$ cp yes_no1.py reload_yes_no1.py
jdoe@u22s1:~/ch10_tools_dev2/tool9_yes_no$ nano reload_yes_no1.py
jdoe@u22s1:~/ch10_tools_dev2/tool9_yes_no$ cat reload_yes_no1.py
```

```python
from netmiko import ConnectHandler
import time

# 设备信息
destination_newios = "c8000v-universalk9.17.06.05a.SPA.bin"
# newiosmd5 = "563797308a3036337c3dee9b4ab54649" # 仅作占位符，md5 检查工具

device1 = {
    'device_type': 'cisco_xe',
    'host': '192.168.127.111',
    'username': 'jdoe',
    'password': 'cisco123',
    'secret': 'cisco123',
    'global_delay_factor': 2  # 用于减慢脚本速度
}

device2 = {
    'device_type': 'cisco_xe',
    'host': '192.168.127.222',
    'username': 'jdoe',
    'password': 'cisco123',
```

# 重载特定设备的函数，检查目标是否存在并遵循逻辑。

```python
def reload_device(device):
    ip = str(device['host'])
    net_connect = ConnectHandler(**device)
    net_connect.enable(cmd='enable 15')
    config_commands1 = ['no boot system', 'boot system flash:/' + destination_newios, 'do write memory']
    output = net_connect.send_config_set(config_commands1)
    print(output)
    net_connect.send_command('terminal length 0\n')
    show_boot = net_connect.send_command('show boot\n')
    show_dir = net_connect.send_command('dir\n')
    if destination_newios not in show_dir:
        print(f'无法在闪存上定位新的 IOS: {ip}。正在退出。')
        print("-" * 79)
        raise Exception("未找到 IOS")
    elif destination_newios not in show_boot:
        print(f'启动系统未在 {ip} 上正确配置。正在退出。')
        print("-" * 79)
        raise Exception("启动系统配置错误")
    elif destination_newios in show_boot and destination_newios in show_dir:
        print(f'在 {ip} 的 show boot 输出中找到 {destination_newios}')
        print("-" * 79)
        net_connect.send_command("terminal length 0")
        time.sleep(1)
        with open(f'{ip}_showver_pre.txt', 'w+') as f1:
            print(f"正在捕获 {ip} 上的重载前 'show version' 信息")
            showver_pre = net_connect.send_command("show version")
            f1.write(showver_pre)
            time.sleep(1)
        with open(f'{ip}_showrun_pre.txt', 'w+') as f2:
            print(f"正在捕获 {ip} 上的重载前 'show running-config' 信息")
            showrun_pre = net_connect.send_command("show running-config")
            f2.write(showrun_pre)
            time.sleep(1)
        with open(f'{ip}_showint_pre.txt', 'w+') as f3:
            print(f"正在捕获 {ip} 上的重载前 'show ip interface brief' 信息")
            showint_pre = net_connect.send_command("show ip interface brief")
            f3.write(showint_pre)
            time.sleep(1)
        with open(f'{ip}_showroute_pre.txt', 'w+') as f4:
            print(f"正在捕获 {ip} 上的重载前 'show ip route' 信息")
            showroute_pre = net_connect.send_command("show ip route")
            f4.write(showroute_pre)
            time.sleep(1)
        # ... 根据需要添加更多设备
        print("-" * 79)
        # 触发设备重载
        print(f"您的设备 {ip} 正在重载。")
        net_connect.send_command('reload', expect_string="[confirm]")
        net_connect.send_command('yes\n')
        net_connect.send_command('\n')
        net_connect.disconnect()
        print("-" * 79)
```

# 提示用户决定是否重载的函数

```python
def yes_or_no():
    resp = input("您想重载您的设备吗？ (y/n)? ").lower()
    if resp in yes_list:
        print("正在重载设备")
        for device in devices_list:
            try:
                reload_device(device)
            except Exception as e:
                print(f"设备 {device['host']} 发生异常: {e}")
    elif resp in no_list:
        print("您已选择稍后重载设备。正在退出应用程序。")
    else:
        yes_or_no()
```

# 启动脚本

```python
yes_or_no()
print("所有任务已完成。")
```

| ⑦ | 完成脚本后，运行它以进行验证。你将观察到 `show` 命令的捕获、启动系统变量的修改，随后执行 `reload` 命令。但是，此脚本可能会导致套接字错误。为了处理这个问题，你可以使用 `except Exception as e` 来捕获套接字错误，允许脚本继续执行并循环到第二个设备 `c8kv02`。这种顺序或线性执行是故意的，用于减慢进程，从而在初始实施此脚本时，一次只导致单个设备中断。`jdoe@u22s1:~/ch10_tools_dev2/tool9_yes_no$` `python reload_yes_no1.py` `您想重载您的设备吗？ (y/n)?` `y` `正在重载设备` `configure terminal` `Enter configuration commands, one per line.  End with CNTL/Z.` `c8kv01(config)#no boot system` `c8kv01(config)#boot system flash:/c8000v-universalk9.17.06.05a.SPA.bin` `c8kv01(config)#do write memory` `Building configuration...` `[OK]` `c8kv01(config)#end` `c8kv01#` `在 192.168.127.111 的 show boot 输出中找到 c8000v-universalk9.17.06.05a.SPA.bin` `---------------------------------------------------------------------` `正在捕获 192.168.127.111 上的重载前 'show version' 信息` `正在捕获 192.168.127.111 上的重载前 'show running-config' 信息` `正在捕获 192.168.127.111 上的重载前 'show ip interface brief' 信息` `正在捕获 192.168.127.111 上的重载前 'show ip route' 信息` `---------------------------------------------------------------------` `您的设备 192.168.127.111 正在重载。` `设备 192.168.127.111 发生异常: Socket is closed` *[...为简洁起见省略输出，192.168.127.222 的输出与以 .222 结尾的 IP 相同]* `设备 192.168.127.222 发生异常: Socket is closed` |

|   | 在本书的初版中，接受最终用户许可协议是执行路由器平台重载所必需的。然而，在 `c8000v` 平台上，未发现此类要求。建议通过查阅官方供应商文档来验证任何额外要求。 |

| ⑧ | 当你的路由器正在重载时，运行 `ls -lh 192.*` 命令以确认你工作文件夹中的 `show` 命令文件。`jdoe@u22s1:~/ch10_tools_dev2/tool9_yes_no$` `ls -lh 192.*` `-rw-rw-r-- 1 jdoe jdoe  323 Dec  2 10:39 192.168.127.111_showint_pre.txt` `-rw-rw-r-- 1 jdoe jdoe 1.1K Dec  2 10:39 192.168.127.111_showroute_pre.txt` `-rw-rw-r-- 1 jdoe jdoe 6.1K Dec  2 10:39 192.168.127.111_showrun_pre.txt` `-rw-rw-r-- 1 jdoe jdoe 2.5K Dec  2 10:39 192.168.127.111_showver_pre.txt` `-rw-rw-r-- 1 jdoe jdoe  323 Dec  2 10:39 192.168.127.222_showint_pre.txt` `-rw-rw-r-- 1 jdoe jdoe 1.1K Dec  2 10:39 192.168.127.222_showroute_pre.txt` `-rw-rw-r-- 1 jdoe jdoe 6.1K Dec  2 10:39 192.168.127.222_showrun_pre.txt` `-rw-rw-r-- 1 jdoe jdoe 2.5K Dec  2 10:39 192.168.127.222_showver_pre.txt` |

| ⑨ | 这是一个使用单进程的顺序或线性应用程序。现在，让我们使用 `threading` 模块来并行执行重载任务。这种方法允许你的脚本利用多个线程，在批量执行此任务时节省时间。`jdoe@u22s1:~/ch10_tools_dev2/tool9_yes_no$` `cp reload_yes_no1.py reload_yes_no2.py` `jdoe@u22s1:~/ch10_tools_dev2/tool9_yes_no$` `nano reload_yes_no2.py` `jdoe@u22s1:~/ch10_tools_dev2/tool9_yes_no$` `cat reload_yes_no2.py` `from netmiko import ConnectHandler` `import threading` `import time` `# 要执行操作的设备列表` `devices = [` `{` `'device_type': 'cisco_ios',` `'host': '192.168.127.111',` `'username': 'jdoe',` `'password': 'cisco123',` `'secret': 'cisco123',` `'global_delay_factor': 2,` `'timeout' : 0,` `},` `{` `'device_type': 'cisco_ios',` `'host': '192.168.127.222',` `'username': 'jdoe',` `'password': 'cisco123',` `'secret': 'cisco123',` `'global_delay_factor': 2,` `'timeout' : 0,` `},` `# ... 根据需要添加更多设备` `]` |

|   | `# 在设备重载前捕获 show 命令输出的函数` `def show_and_capture(device):` `ip = str(device['host'])` `try` `:` `net_connect = ConnectHandler(**device)` `net_connect.enable()` `# 在重载前捕获 'show' 命令` `with open(f'{ip}_showver_pre.txt', 'w+') as f1:` `showver_pre = net_connect.send_command("show version")` `f1.write(showver_pre)` `time.sleep(1)` `with open(f'{ip}_showrun_pre.txt', 'w+') as f2:` `showrun_pre = net_connect.send_command("show running-config")` `f2.write(showrun_pre)` `time.sleep(1)` `with open(f'{ip}_showint_pre.txt', 'w+') as f3:` `showint_pre = net_connect.send_command("show ip interface brief")` `f3.write(showint_pre)` `time.sleep(1)` `with open(f'{ip}_showroute_pre.txt', 'w+') as f4:` `showroute_pre = net_connect.send_command("show ip route")` `f4.write(showroute_pre)` `time.sleep(1)` `net_connect.disconnect()` `# ... 根据需要添加更多要捕获的 show 命令` `except Exception as e:` `print(f"与设备 {device['host']} 的连接错误: {e}")` |

# 重载单个设备的函数
```python
def reload_device(device):
    try:
        net_connect = ConnectHandler(**device)
        net_connect.enable()
        # 重载设备
        output = net_connect.send_command_timing("reload", strip_prompt=False, strip_command=False)
        if "confirm" in output:
            output += net_connect.send_command_timing("\n", strip_prompt=False, strip_command=False)
        if "Reload scheduled" in output:
            print(f"设备 {device['host']} 的重载命令成功")
        else:
            print(f"设备 {device['host']} 的重载命令失败")
        net_connect.disconnect()
    except Exception as e:
        print(f"与设备 {device['host']} 的连接错误: {e}")
```

# 显示设备当前时间的函数
```python
def show_clock(device):
    try:
        net_connect = ConnectHandler(**device)
        net_connect.enable()
        # 显示当前时间
        output = net_connect.send_command("show clock")
        print(f"设备 {device['host']} 上的时间:")
        print(output)
        net_connect.disconnect()
    except Exception as e:
        print(f"与设备 {device['host']} 的连接错误: {e}")
```

# 重载设备的函数
```python
def reload_devices(devices):
    threads = []
    # 在重载设备前捕获 'show' 命令
    for device in devices:
        print(f"{device['host']} 正在运行 show 命令并捕获输出")
        thread = threading.Thread(target=show_and_capture, args=(device,))
        thread.start()
        threads.append(thread)
    for thread in threads:
        thread.join()
    threads = []
```

# 在重载前显示设备上的当前时间
```python
    for device in devices:
        print(f"{device['host']} 显示路由器重载后的时间")
        thread = threading.Thread(target=show_clock, args=(device,))
        thread.start()
        threads.append(thread)
    for thread in threads:
        thread.join()
    threads = []
```

# 重载设备
```python
    for device in devices:
        print(f"{device['host']} 正在重载设备")
        thread = threading.Thread(target=reload_device, args=(device,))
        thread.start()
        threads.append(thread)
    for thread in threads:
        thread.join()
    time.sleep(300)  # 休眠 5 分钟，直到路由器重载并恢复正常
    threads = []
```

# 在重载后显示设备上的当前时间
```python
    for device in devices:
        print(f"{device['host']} 显示路由器重载后的时间")
        thread = threading.Thread(target=show_clock, args=(device,))
        thread.start()
        threads.append(thread)
    for thread in threads:
        thread.join()
```

# 根据用户输入启动操作的主函数
```python
def main():
    yes = ['yes', 'y']
    no = ['no', 'n']
    resp = input("您想重载您的设备吗？ (y/n): ").lower()
    if resp in yes:
        reload_devices(devices)
    elif resp in no:
        print("您选择不重载设备。")
    else:
        print("无效输入。请输入 'y' 或 'n'。")
    main()
    if __name__ == "__main__":
        main()
    print("所有任务已完成。")
```

⑩ 编写完 `reload_yes_no2.py` 脚本后，执行该命令。执行应用程序后，请立即打开 `c8kv01` 和 `c8kv02` 的 VMware Workstation 控制台，并观察完整的重载过程。如果应用程序运行顺利，它将使用 threading 方法并行重载你的设备（参见图 10-9）。

```
jdoe@u22s1:~/ch10_tools_dev2/tool9_yes_no$ python reload_yes_no2.py
您想重载您的设备吗？ (y/n): y
[...为简洁起见省略]
设备 192.168.127.111 上的时间:
*13:50:25.811 UTC Sat Dec 2 2023
设备 192.168.127.222 上的时间:
*13:50:25.733 UTC Sat Dec 2 2023
192.168.127.111 正在重载设备
192.168.127.222 正在重载设备
[...为简洁起见省略]
```

你可以查看 `netmiko session_log` 或调试日志以获取更多信息。

`# 此处你的脚本将休眠 5 分钟或 300 秒，你需要根据你的环境调整此计时器。`

*[...等待 300 秒，直到你看到以下行]*

```
192.168.127.111 显示路由器重载后的时间
192.168.127.222 显示路由器重载后的时间
设备 192.168.127.111 上的时间:
*13:56:36.275 UTC Sat Dec 2 2023
设备 192.168.127.222 上的时间:
*13:56:36.234 UTC Sat Dec 2 2023
所有任务已完成。
```

![](img/563130_2_En_10_Fig9_HTML.jpg)
一个包含两个重叠窗口的截图，显示日志数据。其中包括 Cisco P S B 安全合规性异常已由 S S H 进程添加以使用 M D 5、登录成功、用户 j doe 已退出 t t y 会话、j doe 在 v t y 0 上请求重载、重载原因 reload 命令以及其他消息。
图 10-9 c8kv01 和 c8kv02 并行重载设备的控制台日志

⑪ 你可能想知道我是如何得出 300 秒这个值的。在我的实验室环境中，`c8000v` 大约需要 3 分 22 秒（参见图 10-10）。

```python
time.sleep(300) # 休眠 5 分钟，直到路由器重载并恢复正常
```

![](img/563130_2_En_10_Fig10_HTML.jpg)
一个时钟窗口的截图。显示时间为 3 分 22 秒，下方突出显示了播放按钮。
图 10-10 路由器重载时间手动测量

此外，我在脚本中添加了一个额外的计时器来测量端到端的脚本运行时间。你需要考虑给路由器足够的时间来稳定并正常运行。查看 `c8kv02` 的两个时间间隔，即发出 `reload` 命令的时间以及完全启动后再次运行 `show clock` 的时间，大约花费了 6 分 11 秒。每个环境和每个平台都会有所不同，你的测试运行将需要不同的时间。只需确保你给网络设备足够的时间来启动和稳定。

`c8kv02` 上重载命令执行时间：
设备 `192.168.127.222` 上的时间:
`*13:50:25.733 UTC Sat Dec 2 2023`
设备 `192.168.127.222` 上的时间:
`*13:56:36.234 UTC Sat Dec 2 2023`

你已完成“是或否”应用的开发，实现了设备的重载。这一单一应用需要大量 Python 代码，融合了多种网络与 Python 概念，将手动任务自动化并转化为一行行代码。请确保从测试运行中获得预期输出。你已探索了重载路由器的顺序与并行两种方法。在更高效但强大的工具与更慢但更稳定的工具之间做出选择，常常是程序员的困境。然而，在企业网络设备的操作系统升级与补丁管理任务中，速度通常并非首要考量。许多企业网络设备是聚合型设备，承载着数十或数百项 IP 服务，连接着大量 IP 端点、IP 应用与用户。因此，在企业网络自动化领域，大多数网络管理员和企业通常更青睐一种较慢但更稳妥、更可靠的方法。应用的速度与效率因平台和技术而异，取决于 IT 基础设施领域。正如前几章所强调的，每个客户环境都是独一无二的，需要不同的优先级考量。

现在，两台路由器均已使用最新的 IOS XE 镜像完成重载，最后一步是重新登录设备，并利用捕获的信息执行升级后检查。请继续下一节。

### 工具开发 10：检查重载设备并执行重载后配置验证

你已来到将在第 10 章中开发的最后一个工具。该工具将教你如何扫描并验证端口 22 在脚本启动路由器重载后是否保持开放。检测到端口 22 开放后，应用程序将通过 SSH 登录设备，并执行重载后的运行配置捕获。重载前的捕获结果可与 Python 的 `difflib` 库进行对比。现在，你可以按照逐步流程来开发这最后一个工具了。

| # | 任务 |
| --- | --- |
| ① | 为简单起见，复制之前的脚本并修改，以创建本章最后一个迷你脚本。`jdoe@u22s1:~/ch10_tools_dev2/tool9_yes_no$` **cd ..**`jdoe@u22s1:~/ch10_tools_dev2$` **mkdir tool10_post_check && cd tool10_post_check**`jdoe@u22s1:~/ch10_tools_dev2/tool10_post_check$` **nano post_check1.py** |
| ② | 你将创建一个套接字应用程序来监控端口 22。一旦检测到端口 22 开放，它将登录到该设备并执行`show clock`命令。如果端口保持关闭，应用程序将等待十秒后重新检查。此检查将重复 60 次，持续运行十分钟，与路由器重启及引导至新 IOS XE 映像的过程同步。在实际场景中，此值需根据网络速度和实际硬件 CPU 处理器速度进行调整，并需要预估等待时间。本练习假设在`reload`命令后，端口 22 服务未能恢复可能需要故障排除。`jdoe@u22s1:~/ch10_tools_dev2/tool10_post_check$` **cat post_check1.py**`import socket` `import time` `from netmiko import ConnectHandler` `t1 = time.mktime(time.localtime())`  `# 计时器启动，用于测量脚本运行时间` `device1 = {` `    'device_type': 'cisco_xe',` `    'host': '192.168.127.111',` `    'username': 'jdoe',` `    'password': 'cisco123',` `    'secret': 'cisco123',` `    'global_delay_factor': 2` `}` `device2` `= {` `    'device_type': 'cisco_xe',` `    'host': '192.168.127.222',` `    'username': 'jdoe',` `    'password': 'cisco123',` `    'secret': 'cisco123',` `'global_delay_factor': 2` `}` `devices_list = [device1, device2]` |
|   | `# 检查端口是否打开的函数` `def isOpen(ip, port):` `    s = socket.socket(socket.AF_INET, socket.SOCK_STREAM)` `    s.settimeout(3)` `    try:` `        s.connect((ip, int(port)))` `        s.shutdown(socket.SHUT_RDWR)` `        return True` `    except:` `        return False` `    finally:` `        s.close()` `for device in devices_list:` `    ip = str(device['host'])` `    port = 22` `    retry = 60` `    delay = 10` `    t1 = time.mktime(time.localtime())` `    ipup = False` `    for i in range(retry):` `        if isOpen(ip, port):` `            ipup = True` `            print(f"{ip} 已在线。正在登录设备执行重载后检查")` `            net_connect = ConnectHandler(**device)` `            print(net_connect.send_command("show clock"))` `            break` `        else:` `            print("设备仍在重载中。请稍候...")` `            time.sleep(delay)` `    t2 = time.mktime(time.localtime()) - t1` `    print("总等待时间 : {0} 秒".format(t2))` |
| ③ | 运行上述脚本时，它会检查端口 22，如果目标设备上的端口 22 已打开，它应通过 SSH 登录到路由器并运行`show clock`命令。然后它会跳出`for`循环并移至下一个设备，因此你的结果应类似如下输出。现在你知道端口 22 的后检查程序运行正常，可以准备编写完整的后检查应用程序了。`jdoe@u22s1:~/ch10_tools_dev2/tool10_post_check$` **python post_check1.py**`192.168.127.111 已在线。正在登录设备执行重载后检查``*14:33:23.424 UTC Sat Dec 2 2023``总等待时间 : 3.0 秒``192.168.127.222 已在线。正在登录设备执行重载后检查``*14:33:25.597 UTC Sat Dec 2 2023``总等待时间 : 2.0 秒` |
| ④ | 从 VMware Workstation 用户界面，进入`c8kv01`的控制台，启用一个访问列表来阻止端口 22 以测试应用程序。在`c8kv01`上启用访问列表 100 以阻止端口 22 的流量。`Username:` **jdoe**`Password:` ************`c8kv01>` **enable**`Password:` ************`c8kv01#`**configure terminal**`c8kv01(config)#`**access-list 100 deny tcp any any eq 22**`c8kv01(config)#`**access-list 100 permit ip any any**`c8kv01(config)#`**interface GigabitEthernet 1**`c8kv01(config-if)#`**ip access-group 100 in** |

| ⑤ | 使用以下 Python 命令运行基础后检查脚本。因为你阻止了端口 22 来模拟设备不可达，它将每十秒返回一次`"设备仍在重载中。请稍候..."`消息。`jdoe@u22s1:~/ch10_tools_dev2/tool10_post_check$` `python post_check1.py` `设备仍在重载中。请稍候...` `设备仍在重载中。请稍候...` `设备仍在重载中。请稍候...` *[...为简洁起见省略]* |

| ⑥ | 在 VMware Workstation 的主控制台上，登录`c8kv01`并从`GigabitEthernet1`接口移除`access-group 100`；这将允许脚本检测到端口 22 何时为 SSH 开放。`c8kv01#` `configure terminal` `c8kv01(config)#` `interface GigabitEthernet 1` `c8kv01(config-if)#` `no ip access-group 100 in` 一旦从接口`GigabitEthernet1`移除访问列表，你的脚本将检测到端口 22 开放，登录到路由器，并运行`show clock`命令。然后它继续到第二个路由器并完成循环。`设备仍在重载中。请稍候...` `设备仍在重载中。请稍候...` `设备仍在重载中。请稍候...` *[...为简洁起见省略]* `设备仍在重载中。请稍候...` `192.168.127.111 已在线。正在登录设备执行重载后检查` `*14:42:55.365 UTC Sat Dec 2 2023` `总等待时间 : 153.0 秒` `192.168.127.222 已在线。正在登录设备执行重载后检查` `*14:42:57.557 UTC Sat Dec 2 2023` `总等待时间 : 2.0 秒` |

| ⑦ | 要测试之前的应用程序，你需要之前开发中创建的文件。从 tool9 开发目录复制所有重载前的`show`文件。`jdoe@u22s1:~/ch10_tools_dev2/tool10_post_check$` `pwd` `/home/jdoe/ch10_tools_dev2/tool10_post_check` `jdoe@u22s1:~/ch10_tools_dev2/tool10_post_check$` `ls -lh ../tool9_yes_no/192*` `-rw-rw-r-- 1 jdoe jdoe   323 Dec  2 13:50 ../tool9_yes_no/192.168.127.111_showint_pre.txt` `-rw-rw-r-- 1 jdoe jdoe 1.1K Dec  2 13:50 ../tool9_yes_no/192.168.127.111_showroute_pre.txt` `-rw-rw-r-- 1 jdoe jdoe 6.1K Dec  2 13:50 ../tool9_yes_no/192.168.127.111_showrun_pre.txt` `-rw-rw-r-- 1 jdoe jdoe 2.5K Dec  2 13:50 ../tool9_yes_no/192.168.127.111_showver_pre.txt` `-rw-rw-r-- 1 jdoe jdoe   323 Dec  2 13:50 ../tool9_yes_no/192.168.127.222_showint_pre.txt` `-rw-rw-r-- 1 jdoe jdoe 1.1K Dec  2 13:50 ../tool9_yes_no/192.168.127.222_showroute_pre.txt` `-rw-rw-r-- 1 jdoe jdoe 6.1K Dec  2 13:50 ../tool9_yes_no/192.168.127.222_showrun_pre.txt` `-rw-rw-r-- 1 jdoe jdoe 2.5K Dec  2 13:50 ../tool9_yes_no/192.168.127.222_showver_pre.txt` `jdoe@u22s1:~/ch10_tools_dev2/tool10_post_check$` `cp ../tool9_yes_no/192* ./` `jdoe@u22s1:~/ch10_tools_dev2/tool10_post_check$` `ls -lh` `总用量 44K` `-rw-rw-r-- 1 jdoe jdoe   323 Dec  2 14:49 192.168.127.111_showint_pre.txt` `-rw-rw-r-- 1 jdoe jdoe 1.1K Dec  2 14:49 192.168.127.111_showroute_pre.txt` `-rw-rw-r-- 1 jdoe jdoe 6.1K Dec  2 14:49 192.168.127.111_showrun_pre.txt` `-rw-rw-r-- 1 jdoe jdoe 2.5K Dec  2 14:49 192.168.127.111_showver_pre.txt` `-rw-rw-r-- 1 jdoe jdoe   323 Dec  2 14:49 192.168.127.222_showint_pre.txt` |

|   | `-rw-rw-r-- 1 jdoe jdoe 1.1K Dec  2 14:49 192.168.127.222_showroute_pre.txt` `-rw-rw-r-- 1 jdoe jdoe 6.1K Dec  2 14:49 192.168.127.222_showrun_pre.txt` `-rw-rw-r-- 1 jdoe jdoe 2.5K Dec  2 14:49 192.168.127.222_showver_pre.txt` `-rw-rw-r-- 1 jdoe jdoe 1.5K Dec  2 14:33 post_check1.py` |

| ⑧ | 复制第一个 Python 文件并将其命名为`post_check2.py`。将其作为下一次迭代的基础。`jdoe@u22s1:~/ch10_tools_dev2/tool10_post_check$` `cp post_check1.py post_check2.py` |

| ⑨ | 编写以下代码并完成应用程序。此应用程序将检查端口 22，然后登录到每个路由器并捕获每个路由器的四个`show`命令。然后，使用 Python 的`difflib`库，你可以逐行比较重载前和重载后的配置。接下来，你将每组比较结果保存为 HTML 格式以便于查看。请仔细阅读并研究每一行代码；解释已嵌入以下代码中供你参考：`jdoe@u22s1:~/ch10_tools_dev2/tool10_post_check$` `nano post_check2.py` `from netmiko import ConnectHandler` `import socket` `import time` `import difflib` `destination_newios = "c8000v-universalk9.17.06.05a.SPA.bin"` `device1 = {` `    'device_type': 'cisco_xe',` `    'host': '192.168.127.111',` `    'username': 'jdoe',` `    'password': 'cisco123',` `    'secret': 'cisco123',` `    'global_delay_factor': 2` `}` |


# 检查 SSH 端口，然后重新登录以完成升级后检查。

```python
device2 = {
    'device_type': 'cisco_xe',
    'host': '192.168.127.222',
    'username': 'jdoe',
    'password': 'cisco123',
    'secret': 'cisco123',
    'global_delay_factor': 2
}
devices_list = [device1, device2]

def post_check():
    for device in devices_list:
        ip = str(device['host'])
        port = 22
        retry = 120
        delay = 10

        def isOpen(ip, port):
            s = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
            s.settimeout(3)
            try:
                s.connect((ip, int(port)))
                s.shutdown(socket.SHUT_RDWR)
                return True
            except:
                return False
            finally:
                s.close()

        t1 = time.mktime(time.localtime())
        ipup = False
        for i in range(retry):
            if isOpen(ip, port):
                ipup = True
                print(f"{ip} 已在线。正在登录设备执行重载后检查")
                # 从每个路由器捕获四个 show 命令的结果
                print("正在执行升级后检查。")
                net_connect = ConnectHandler(**device)
                net_connect.enable(cmd='enable 15')
                config_commands1 = ['no boot system', 'boot system flash:/' + destination_newios, 'do write memory']
                output = net_connect.send_config_set(config_commands1)
                print(output)
                net_connect.send_command('terminal length 0\n')
                with open(f'{ip}_showver_post.txt', 'w+') as f1:
                    print("正在捕获重载后的 'show version'")
                    showver_post = net_connect.send_command("show version")
                    f1.write(showver_post)
                    time.sleep(1)
                with open(f'{ip}_showrun_post.txt', 'w+') as f2:
                    print("正在捕获重载后的 'show running-config'")
                    showrun_post = net_connect.send_command("show running-config")
                    f2.write(showrun_post)
                    time.sleep(1)
                with open(f'{ip}_showint_post.txt', 'w+') as f3:
                    print("正在捕获重载后的 'show ip interface brief'")
                    showint_post = net_connect.send_command("show ip interface brief")
                    f3.write(showint_post)
                    time.sleep(1)
                with open(f'{ip}_showroute_post.txt', 'w+') as f4:
                    print("正在捕获重载后的 'show ip route'")
                    showroute_post = net_connect.send_command("show ip route")
                    f4.write(showroute_post)
                    time.sleep(1)
                # 比较重载前和重载后的配置
                showver_pre = "showver_pre"
                showver_post = "showver_post"
                showver_pre_lines = open(f"{ip}_showver_pre.txt").readlines()
                showver_post_lines = open(f"{ip}_showver_post.txt").readlines()
                difference = difflib.HtmlDiff(wrapcolumn=70).make_file(showver_pre_lines, showver_post_lines, showver_pre, showver_post)
                difference_report = open(f"{ip}_show_ver_compared.xhtml", "w+")
                difference_report.write(difference)
                # 将差异写入 html 文件
                difference_report.close()
                time.sleep(1)
                showrun_pre = "showrun_pre"
                showrun_post = "showrun_post"
```



|   | `showrun_pre_lines = open(f"{ip}_showrun_pre.txt").readlines()` `showrun_post_lines = open(f"{ip}_showrun_post.txt").readlines()` `difference = difflib.HtmlDiff(wrapcolumn=70).make_file(showrun_pre_lines, showrun_post_lines, showrun_pre, showrun_post)` `difference_report = open(f"{ip}_show_run_compared.xhtml", "w+")` `difference_report.write(difference)` `difference_report.close()` `time.sleep(1)` `showint_pre = "showint_pre"` `showint_post = "showint_post"` `showint_pre_lines = open(f"{ip}_showint_pre.txt").readlines()` `showint_post_lines = open(f"{ip}_showint_post.txt").readlines()` `difference = difflib.HtmlDiff(wrapcolumn=70).make_file(showint_pre_lines, showint_post_lines, showint_pre, showint_post)` `difference_report = open(f"{ip}_show_int_compared.xhtml", "w+")` `difference_report.write(difference)` `difference_report.close()` `time.sleep(1)` `showroute_pre = "showroute_pre"` `showroute_post = "showroute_post"` `showroute_pre_lines = open(f"{ip}_showroute_pre.txt").readlines()` `showroute_post_lines = open(f"{ip}_showroute_post.txt").readlines()` |

|   | `difference = difflib.HtmlDiff(wrapcolumn=70).make_file(showroute_pre_lines, showroute_post_lines, showroute_pre, showroute_post)` `difference_report = open(f"{ip}_show_route_compared.xhtml", "w+")` `difference_report.write(difference)` `difference_report.close()` `time.sleep(1)` `break` `else:` `print("设备仍在重载中。请稍候...")` `time.sleep(delay)` `t2 = time.mktime(time.localtime()) - t1` `print("总等待时间 : {0} 秒".format(t2))` `print("=" * 80)` `time.sleep(1)` `post_check()` `print("所有任务完成。请检查重载前和重载后的配置比较 html 文件。")` |

| ⑩ | 运行脚本；它应在重载后创建备份文件，然后在逐行比较后创建 HTML 文件。此脚本不会像之前的脚本那样触发路由器重载。这里你关注的是创建文件，然后比较重载前和重载后的文件内容。在最终的脚本中，你需要将此脚本添加到`reload_yes_no2.py`中，并将其变成一个功能完整的应用程序。因此，如果 HTML 与你预期不同，不必惊慌。`jdoe@u22s1:~/ch10_tools_dev2/tool10_post_check$` `python post_check2.py` `192.168.127.111 已在线。正在登录设备执行重载后检查` `正在执行升级后检查。` `configure terminal` `Enter configuration commands, one per line.  End with CNTL/Z.` `c8kv01(config)#no boot system` `c8kv01(config)#boot system flash:/csr1000v-universalk9.16.09.06.SPA.bin` `c8kv01(config)#do write memory` `Building configuration...` `[OK]` `c8kv01(config)#end` `c8kv01#` `正在捕获重载后的 'show version'` `正在捕获重载后的 'show running-config'` `正在捕获重载后的 'show ip interface brief'` `正在捕获重载后的 'show ip route'` `总等待时间 : 15.0 秒` `=======================================================================` `192.168.127.222 已在线。正在登录设备执行重载后检查` *[...为简洁起见省略]* `=======================================================================` `所有任务完成。请检查重载前和重载后的配置比较 html 文件。` |


| ⑪ | 在你的 Python 服务器上运行`ls -lh 192*`命令。你应该会看到 16 个新文件——八个重载后的`show`捕获文件，以及八个包含`_pre.txt`文件和`_post.txt`文件之间差异的 HTML 文件。`jdoe@u22s1:~/ch10_tools_dev2/tool10_post_check$` `ls -lh 192*` |
|---|---|
|   | `-rw-rw-r-- 1 jdoe jdoe 5.3K Dec  2 14:59 192.168.127.111_show_int_compared.xhtml` |
|   | `-rw-rw-r-- 1 jdoe jdoe  11K Dec  2 14:59 192.168.127.111_show_route_compared.xhtml` |
|   | `-rw-rw-r-- 1 jdoe jdoe  75K Dec  2 14:59 192.168.127.111_show_run_compared.xhtml` |
|   | `-rw-rw-r-- 1 jdoe jdoe  26K Dec  2 14:59 192.168.127.111_show_ver_compared.xhtml` |
|   | `-rw-rw-r-- 1 jdoe jdoe  323 Dec  2 14:59 192.168.127.111_showint_post.txt` |
|   | `-rw-rw-r-- 1 jdoe jdoe  323 Dec  2 14:49 192.168.127.111_showint_pre.txt` |
|   | `-rw-rw-r-- 1 jdoe jdoe 1.1K Dec  2 14:59 192.168.127.111_showroute_post.txt` |
|   | `-rw-rw-r-- 1 jdoe jdoe 1.1K Dec  2 14:49 192.168.127.111_showroute_pre.txt` |
|   | `-rw-rw-r-- 1 jdoe jdoe 6.2K Dec  2 14:59 192.168.127.111_showrun_post.txt` |
|   | `-rw-rw-r-- 1 jdoe jdoe 6.1K Dec  2 14:49 192.168.127.111_showrun_pre.txt` |
|   | `-rw-rw-r-- 1 jdoe jdoe 2.5K Dec  2 14:59 192.168.127.111_showver_post.txt` |
|   | `-rw-rw-r-- 1 jdoe jdoe 2.5K Dec  2 14:49 192.168.127.111_showver_pre.txt` |
|   | `-rw-rw-r-- 1 jdoe jdoe 5.3K Dec  2 14:59 192.168.127.222_show_int_compared.xhtml` |
|   | `-rw-rw-r-- 1 jdoe jdoe  11K Dec  2 14:59 192.168.127.222_show_route_compared.xhtml` |
|   | `-rw-rw-r-- 1 jdoe jdoe  74K Dec  2 14:59 192.168.127.222_show_run_compared.xhtml` |
|   | `-rw-rw-r-- 1 jdoe jdoe  26K Dec  2 14:59 192.168.127.222_show_ver_compared.xhtml` |
|   | `-rw-rw-r-- 1 jdoe jdoe  323 Dec  2 14:59 192.168.127.222_showint_post.txt` |
|   | `-rw-rw-r-- 1 jdoe jdoe  323 Dec  2 14:49 192.168.127.222_showint_pre.txt` |
|   | `-rw-rw-r-- 1 jdoe jdoe 1.1K Dec  2 14:59 192.168.127.222_showroute_post.txt` |
|   | `-rw-rw-r-- 1 jdoe jdoe 1.1K Dec  2 14:49 192.168.127.222_showroute_pre.txt` |
|   | `-rw-rw-r-- 1 jdoe jdoe 6.1K Dec  2 14:59 192.168.127.222_showrun_post.txt` |
|   | `-rw-rw-r-- 1 jdoe jdoe 6.1K Dec  2 14:49 192.168.127.222_showrun_pre.txt` |
|   | `-rw-rw-r-- 1 jdoe jdoe 2.5K Dec  2 14:59 192.168.127.222_showver_post.txt` |
|   | `-rw-rw-r-- 1 jdoe jdoe 2.5K Dec  2 14:49 192.168.127.222_showver_pre.txt` |
| ⑫ | 使用 WinSCP 或 FileZilla 连接到`u22s1`服务器，并在`/home/jdoe/ch10_tools_dev2/tool10_post_check`目录下找到备份和比较文件。将八个 HTML 文件复制到你的 Windows 主机（参见图 10-11）。 |
|   | ![](img/563130_2_En_10_Fig11_HTML.jpg) |
|   | Win S C P 窗口的截图，选中了 j doe at 192.168.127.20 选项卡。它有两个窗格，分别列出了各自目录路径下的文件列表。左窗格选中了 11 个 h t m l 和 t x t 文件，而右窗格选中了所有 26 个文件。 |
|   | 图 10-11 WinSCP，检查并复制 HTML 比较文件 |
| ⑬ | 打开 HTML 文件检查结果。如果你得到类似图 10-12 所示的结果，则说明你已完成本实验的最后一项任务。 |
|   | ![](img/563130_2_En_10_Fig12_HTML.jpg) |
|   | Google Chrome 窗口的截图，打开了一个 H T M L 文件。该 h t m l 文件高亮显示了 show v e r underscore pre 和 show v e r underscore post 文件中的差异，分为两列。它们分别有几行日志。 |
|   | 图 10-12 在 Google Chrome 中打开 HTML 比较文件 |

恭喜你完成了最后四个迷你工具的开发。希望你已成功完成所有必要任务，并渴望像组装乐高积木一样，将这些应用整合到第 11 章的一个综合工具中。很快，你将把这些元素组合起来，创建一个完整的工具并测试其功能。希望你对接下来的章节充满期待！

### 本章小结

本章标志着你在 IOS 自动化升级之旅中迈入了关键阶段，重点在于开发最后四个核心应用。这些应用构成了基础模块，将在下一章中最终形成一个端到端的 IOS 升级应用。在此阶段，我们编写了一系列独特的工具，每个工具都服务于特定功能。从用于无缝网络连接验证的连通性验证工具开始，你逐步掌握了用于交互式收集用户名和密码的工具，以及一个文件信息读取工具。为了扩展你的工具集，我们专门定制了一个 MD5 校验工具，用于在 Linux 服务器上验证文件完整性。这补充了为网络设备创建的配置备份工具、IOS 文件上传工具以及路由器闪存 IOS MD5 校验工具。此外，一个用户输入工具提供了适应性，允许根据需要调整应用流程。本阶段以开发路由器重载工具以及一个事后检查工具而告终。你还学习了使用`threading`模块实现 Python 并行处理。通过这一历程，你的知识从创建基本的顺序 Python 代码，发展到使用`threading`模块增强并行代码。这使得 Python 脚本能够通过多进程高效管理多个设备。每个工具都经过了仔细测试，以确保其健壮性并验证功能。这些工具将为你最终的应用奠定基础，使其成为一个全面高效的 IOS 升级解决方案。利用一系列根据你的需求量身定制的 Python 模块，展示了它们的适应性。这些工具不仅可以合并成一个统一的应用程序，还能创建多样化的工作流程和各种 Python 网络应用。

编写 Python 程序的过程在不同厂商的网络设备上保持一致。利用与特定厂商产品兼容的 Python 模块，可以在各种平台上实现类似的自动化策略。手头有了上一章的六个应用和本章的四个应用，最终阶段开始了——将它们合并成一个全面的 Cisco IOS XE 升级工具，这标志着你在 Python 网络自动化之旅中迈出了下一步。

### 故事时间 3：IT 演进：与“杞人忧天者”一同揭示云的影响

从前，在科技世界里，有一群云计算的热衷倡导者，被称为“杞人忧天者”。他们热情地宣称，由于云的崛起，传统网络工程师正面临末日。在这个“一切皆服务”的世界里，像 AWS、Azure 和 GCP 这样的巨头作为云计算领域有影响力的领导者占据主导地位。这些“杞人忧天者”警告说，云将使传统网络工程过时，并声称这标志着硬件时代的终结。

然而，一只富有洞察力的猫头鹰对这些断言提出了质疑，思考着如果不依赖网络，人们如何连接到云。虽然互联网对大多数用户来说就像魔法，但它依赖于由`ISP`和路由协议管理的网络，并由古老的`BGP`协议作为基石，悄然隐藏在人们的视线之外。尽管“杞人忧天者”们热情高涨，现实却依然稳固：互联网和网络仍然依赖传统的网络协议。尽管有人声称云将使物理连接和路由协议变得无关紧要，但像`Cisco`、`Juniper`、`HPE`、`Palo Altos`、`Fortinet`和`华为`这样的网络厂商依然蓬勃发展。他们知道云并非某种神奇的抽象概念，而是别人放在服务器农场里嗡嗡作响的计算机，基于硬件，带有网络和`SAN`适配器以及物理存储——只不过是一种巧妙的抽象。

猫头鹰提醒大家，互联网依赖于`ISP`的`BGP`和企业网络的强大骨干。在云的光鲜外表之下，传统的网络基础设施提供了其不可动摇的支持。“杞人忧天者”们忽略了一个事实：支撑云的连接牢牢地由传统网络维系着。虽然角色可能会演变，但网络的重要性依然存在。猫头鹰的智慧取得了胜利。以太网交换机市场蓬勃发展，确保了网络工程师的持续需求，尽管头衔可能有所不同。云远非网络的终结，而是其持久故事的新篇章。学会区分私有云、混合云和多云设置，并理解私有云和公有云之间的区别。私有云为单个组织提供专用资源，混合云结合了私有云和公有云资源，而多云则涉及使用来自不同提供商的多个云服务。随着越来越多的企业`IT`工作负载迁移到通过互联网提供共享资源的公有云，那些对基础设施有扎实理解的网络工程师将需要支持所有云模型。