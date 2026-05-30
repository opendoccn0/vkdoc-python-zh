# 11. 升级应用与路由器

在这倒数第二章中，你将组装过去两章中开发的十个独立的 Python 应用。这个探索性的 Cisco IOS/IOS-XE 升级应用，包含了预检查、IOS 上传、重载前检查、重载前配置备份、重载以及升级后验证检查。多年来，传统网络工程师一直手动升级 Cisco 网络设备上的 IOS。但现在，你可以开发并整合各种 Python 工具，让你的 Python 代码自动化完成这些任务。你将一次集成一个应用，并在集成过程中测试代码。到本章结束时，你将学会如何将较小的应用组合起来，创建一个复杂且高度探索性的应用。Python 为程序员提供了编写几乎任何代码的自由，唯一限制的是程序员的想象力。相比之下，像 Terraform、Ansible、Jenkins 和 Puppet 这样的配置和编排工具，使用声明式语言为非编程工程师提供设备控制能力，但存在若干限制，这些限制根据用户可用的工具集，限制了自由度和灵活性。虽然编写 Python 代码赋予你自由，但必须在公司政策和业务相关方协议所建立的想象框架内运作。完成本章后，你将在 Python 网络编程之旅中达到一个重要的里程碑。你准备好全力以赴了吗？

![](img/563130_2_En_11_Figa_HTML.jpg)

一张图显示了一排五个水平排列的方块，编号从 1 到 5。一个盘绕成箭头形状的蛇形图标位于数字 5 的上方。

## 掌握 Python 实现网络自动化：构建终极 IOS 升级工具

在前两章中，你通过编写十个用于 Cisco IOS 升级的关键应用程序取得了显著进展。现在是时候将这些工具整合起来，创建一个全面的 Cisco IOS XE 升级工具了。随着你深入探索 Python 项目，你将不断遇到未知领域——这是有效学习的关键环节。对于 Python 网络自动化的初学者来说，建议从较简单的任务开始。记录你的进展，自动化较容易的任务，并投入时间通过在线资源、课程、书籍或向经验丰富的专业人士寻求指导来进行研究。此外，借助 ChatGPT、Claude AI、BARD、Bing Chat、Perplexity AI 等对话式 AI，学习编程已变得更加容易。这些 AI 驱动的助手已经揭开了编程的神秘面纱，使得即使没有计算机科学学位的人也能用各种语言开发软件。范式已经转变；现在，即使是小学生也能学习 Python 和 Scratch，在短短几天或几周内创建出实用的应用程序。

这种转变表明，某些软件的优势不再那么依赖于编码本身，而更多地体现在用户界面和创新功能上。随着来自不同领域的工程师开始参与编码，软件产品之间的竞争将转向不同的领域。尽管发生了这种转变，我的根基仍在基础设施工程领域。我探索软件工程已有一段时间，理解这两个领域之间的协同效应与差距。虽然技术孤岛正在演变，但对具备扎实基础设施知识和实践经验的网络工程师的需求仍然很高。软件工程师无法完全取代传统的网络工程师，因为他们缺乏对真正基础设施技术的理解。他们看到、思考和阅读的都是软件、软件、软件——他们没有意识到，这些软件仍然需要平台、连接和存储，而这些仍然运行在被称为“IT 基础设施”的物理硬件上。因此，技术孤岛就像剥洋葱一样，每一层都会揭示另一个孤岛，可能需要相当长的时间才能消除。

我在第 8 章中简要介绍了面向对象编程（OOP）。虽然它很关键，但由于会增加复杂性，你不会在最终的 IOS XE 升级应用程序中使用它。值得注意的是，Python 允许在无需自定义 OOP 类的情况下进行编码。Python 中的几乎所有东西都作为对象运行，即使没有明确的 OOP 知识；你也在固有地使用其原则。我有意将 OOP 部分排除在最终脚本之外，使其与 Python 应用程序保持独立。

你已经来到了 IOS XE 升级实验的最后一个练习，这是本书的倒数第二章——还有一个惊喜的第 12 章在等着你。祝贺你在这段旅程中始终如一的奉献精神。回想我最初使用 Python 进行网络自动化的步骤时，像自动化 Cisco IOS 升级这样的任务感觉像是遥远的愿望。然而，围绕网络自动化和 Python 编码的势头已经高涨，在 IT 和网络团队中获得了显著的推动力。在本章中，你只需要使用图 11-1 中列出的设备。事不宜迟，让我们继续完成你的终极应用程序：一个功能性的 IOS 升级工具。

提示

**正在寻找本章中使用的源代码？**

本书中展示的所有源代码均可通过作者的 GitHub 或 Apress 的 GitHub 仓库进行访问和下载。

作者的 GitHub：[`https://github.com/pynetauto/apress_pynetauto_ed2.0/tree/main/source_codes/Part2/ch11_upgrade_ios`](https://github.com/pynetauto/apress_pynetauto_ed2.0/tree/main/source_codes/Part2/ch11_upgrade_ios)

Apress GitHub：

[`https://github.com/Apress/`](https://github.com/Apress/)

![](img/563130_2_En_11_Fig1_HTML.jpg)

一个用于 IOS 升级实验的网络图，展示了一个 VMware 虚拟化网络和一个标记为 u 22 s 1 的设备，该设备连接到 VMnet 8 网络。两个图标 c 8 k v 01 和 c 8 k v 02 代表连接到网络的服务器/交换机，箭头指示数据流向。

图 11-1

用于 IOS 升级实验的设备

为简单起见，你将创建一个单一的 Python 文件（`upgrade_c8000v.py`）。在实际的生产环境中，最佳实践是创建并将工具保存到较小的文件（模块）中，以减少主脚本的代码行数。然而，你仍在探索和学习中，因此更重要的是看到每个应用程序如何工作的全貌。在完成本书后，你可以将部分代码移动到单独的模块中，这一点在前面的章节中已经讨论过，并且你已经实践过。如前所述，你将使这个应用程序成为一个交互式工具，在脚本运行时获取用户凭据和用户输入。设备信息将被写入一个`.csv`文件，并使用`pandas`模块作为 df（数据框）从文件中读取；这是一种比让用户输入数据更方便的读取大量基于文本的数据的方法。

| # | 任务 |
| --- | --- |
| ![](img/563130_2_En_11_Fign_HTML.gif)带数字 33 的圆形图标。 | 运行此脚本时，你的`aaa`配置将被应用到路由器上。现在你可以准备运行端到端的 IOS 升级脚本了。`jdoe@u22s1:~/ch11_upgrade_ios$` **python configure_aaa.py**`Enter username:` **jdoe**`Enter password:` **cisco123**`Enter secret:` **cisco123**`Configuration successful on 192.168.127.111:``configure terminal``Enter configuration commands, one per line.  End with CNTL/Z.``c8kv01(config)#aaa new-model``c8kv01(config)#aaa authentication login default local enable``c8kv01(config)#aaa authorization exec default local``c8kv01(config)#end``c8kv01#``write mem``Building configuration...``[OK]``c8kv01#``Configuration successful on 192.168.127.222:``configure terminal``Enter configuration commands, one per line.  End with CNTL/Z.``c8kv02(config)#aaa new-model``c8kv02(config)#aaa authentication login default local enable``c8kv02(config)#aaa authorization exec default local``c8kv02(config)#end` |
|   | `c8kv02#``write mem``Building configuration...``[OK]``c8kv02#` |


| ![](img/563130_2_En_11_Figo_HTML.gif)带数字 34 的圆形图标。 | 现在将构建和测试文件 12 复制（覆盖）为`upgrade_c8000v.py`。重新调整应用程序顺序，使函数先被声明。然后将所有函数触发器放在脚本末尾。打开`upgrade_c8000v.py`文件，你将看到重新排序后的最终脚本。保存更新后的 Python 文件。这两个文件完全相同，`upgrade_c8000v_bt12.py`位于最终的构建和测试文件中。`jdoe@u22s1:~/ch11_upgrade_ios$` **cp upgrade_c8000v_bt12.py upgrade_c8000v.py**`jdoe@u22s1:~/ch11_upgrade_ios$` **nano upgrade_c8000v.py***[...为简洁起见省略]* |

| ![](img/563130_2_En_11_Figp_HTML.gif)带数字 35 的圆形图标。 | 最后，执行最终的 Cisco IOS 升级应用程序并按照提示操作。`jdoe@u22s1:~/ch11_upgrade_ios$` **python upgrade_c8000v_clean.py**`Enter Network Admin ID :` **jdoe**`Enter Network Admin PWD :` **cisco123**`Confirm Network Admin PWD :` **cisco123**`Is secret same as password? (y/n) :` **y**`['c8kv01', 'RT', 'cisco_xe', '192.168.127.111', 'c8000v-universalk9.17.06.05a.SPA.bin', '13f0161a50210f2f21618fc59c5f5343']``['c8kv02', 'RT', 'cisco_xe', '192.168.127.222', 'c8000v-universalk9.17.06.05a.SPA.bin', '13f0161a50210f2f21618fc59c5f5343']``192.168.127.111``PING 192.168.127.111 (192.168.127.111) 56(84) bytes of data.``64 bytes from 192.168.127.111: icmp_seq=1 ttl=255 time=14.5 ms``64 bytes from 192.168.127.111: icmp_seq=2 ttl=255 time=0.627 ms``64 bytes from 192.168.127.111: icmp_seq=3 ttl=255 time=0.731 ms``64 bytes from 192.168.127.111: icmp_seq=4 ttl=255 time=0.532 ms` |

|   | `--- 192.168.127.111 ping statistics ---``4 packets transmitted, 4 received, 0% packet loss, time 3022ms``rtt min/avg/max/mdev = 0.532/4.107/14.541/6.024 ms``192.168.127.111 22 open``192.168.127.111 23 closed``192.168.127.222``PING 192.168.127.222 (192.168.127.222) 56(84) bytes of data.``64 bytes from 192.168.127.222: icmp_seq=1 ttl=255 time=1.52 ms``64 bytes from 192.168.127.222: icmp_seq=2 ttl=255 time=0.896 ms``64 bytes from 192.168.127.222: icmp_seq=3 ttl=255 time=0.472 ms``64 bytes from 192.168.127.222: icmp_seq=4 ttl=255 time=0.705 ms``--- 192.168.127.222 ping statistics ---``4 packets transmitted, 4 received, 0% packet loss, time 3029ms``rtt min/avg/max/mdev = 0.472/0.898/1.522/0.389 ms``192.168.127.222 22 open``192.168.127.222 23 closed``192.168.127.111 c8kv01 RT cisco_xe``13f0161a50210f2f21618fc59c5f5343``13f0161a50210f2f21618fc59c5f5343``808.24 MB``MD5 values matched!``192.168.127.222 c8kv02 RT cisco_xe``13f0161a50210f2f21618fc59c5f5343``13f0161a50210f2f21618fc59c5f5343``808.24 MB``MD5 values matched!``192.168.127.111 Free flash size :  10065.34656 MB``192.168.127.111 has enough space for new IOS.``192.168.127.222 Free flash size :  10064.326656 MB``192.168.127.222 has enough space for new IOS.` |

|   | `New IOS uploading in progress to 192.168.127.111! Please wait...``New IOS uploading in progress to 192.168.127.222! Please wait...``Upload to 192.168.127.111 completed.``Upload to 192.168.127.222 completed.``All file uploads completed.``[{'device_type': 'cisco_xe', 'host': '192.168.127.111', 'username': 'jdoe', 'password': 'cisco123', 'secret': 'cisco123', 'read_timeout_override': 360}, {'device_type': 'cisco_xe', 'host': '192.168.127.222', 'username': 'jdoe', 'password': 'cisco123', 'secret': 'cisco123', 'read_timeout_override': 360}]``[{'device_type': 'cisco_xe', 'host': '192.168.127.111', 'username': 'jdoe', 'password': 'cisco123', 'secret': 'cisco123', 'read_timeout_override': 360}, {'device_type': 'cisco_xe', 'host': '192.168.127.222', 'username': 'jdoe', 'password': 'cisco123', 'secret': 'cisco123', 'read_timeout_override': 360}]``configure terminal``Enter configuration commands, one per line.  End with CNTL/Z.``c8kv02(config)#no boot system``c8kv02(config)#boot system flash:/c8000v-universalk9.17.06.05a.SPA.bin``c8kv02(config)#do write memory``Building configuration...``[OK]``c8kv02(config)#end``c8kv02#``configure terminal``Enter configuration commands, one per line.  End with CNTL/Z.``c8kv01(config)#no boot system``c8kv01(config)#boot system flash:/c8000v-universalk9.17.06.05a.SPA.bin``c8kv01(config)#do write memory` |



|   | `Building configuration...` `[OK]` `c8kv01(config)#end` `c8kv01#` `*********************************************************************` `192.168.127.222 - MD5 values MATCH! Continue` `MD5 of new IOS on Server :  13f0161a50210f2f21618fc59c5f5343` `MD5 of new IOS on flash  :  13f0161a50210f2f21618fc59c5f5343` `192.168.127.111 - MD5 values MATCH! Continue` `MD5 of new IOS on Server :  13f0161a50210f2f21618fc59c5f5343` `MD5 of new IOS on flash  :  13f0161a50210f2f21618fc59c5f5343` `********************************************************************` `Would you like to reload your devices? (y/n):` **y** `# 你必须回答 y 来重新加载！` `Reloading 192.168.127.111...` `Reloading 192.168.127.222...` `Connection error with 192.168.127.111:` `read_channel_timing's absolute timer expired.` `The network device was continually outputting data for longer than 360 seconds.` `If this is expected (i.e., the command you are executing is continually emitting data for a long time), you can set read_timeout=x seconds. If you want netmiko to keep reading indefinitely (i.e., to stop only when there is no new data), you can set read_timeout=0.` `You can look at the` `netmiko session_log` `or debug log for more information.` |

|   | `Connection error with 192.168.127.222:` `read_channel_timing's absolute timer expired.` `The network device was continually outputting data for longer than 360 seconds.` `If this is expected (i.e., the command you are executing is continually emitting data for a long time), you can set read_timeout=x seconds. If you want netmiko to keep reading indefinitely (i.e., to stop only when there is no new data), you can set read_timeout=0.` `You can look at the` `netmiko session_log` `or debug log for more information.` `Capturing post-reload 'show version'` `Capturing post-reload 'show version'` `Capturing post-reload 'show running-config'` `Capturing post-reload 'show running-config'` `Capturing post-reload 'show ip interface brief'` `Capturing post-reload 'show ip interface brief'` `Capturing post-reload 'show ip route'` `Capturing post-reload 'show ip route'` `Total Time for IOS upload: 705.0 seconds # 在我的环境中上传 IOS 耗时 11.75 分钟。` `Total time to reload and compare: 394.0 seconds # 重新加载至完成耗时 6.6 分钟` `Total time to run all applications: 1129.0 seconds # 端到端耗时 18.82 分钟` 这些时间会因环境不同而异。在生产环境中，如果移除交互式代码并直接运行端到端应用程序，速度可能会更快。请注意，你的运行时间会与我的测试运行不同，这是正常现象。 |

| ![](img/563130_2_En_11_Figq_HTML.gif)带数字 36 的圆形图标。 | 现在你可以运行`ls -lh 192*`命令。你将看到 16 个新创建的文件，其中 8 个是捕获后文件，另外 8 个是捕获前与捕获后文件的比较文件。`jdoe@u22s1:~/ch11_upgrade_ios$` **ls -lh 192*** `-rw-rw-r-- 1 jdoe jdoe 5.6K Dec  6 18:19 192.168.127.111_show_int_compared.xhtml` `-rw-rw-r-- 1 jdoe jdoe  11K Dec  6 18:19 192.168.127.111_show_route_compared.xhtml` `-rw-rw-r-- 1 jdoe jdoe  74K Dec  6 18:19 192.168.127.111_show_run_compared.xhtml` `-rw-rw-r-- 1 jdoe jdoe  27K Dec  6 18:19 192.168.127.111_show_ver_compared.xhtml` `-rw-rw-r-- 1 jdoe jdoe  323 Dec  6 18:19 192.168.127.111_showint_post.txt` `-rw-rw-r-- 1 jdoe jdoe  323 Dec  6 18:13 192.168.127.111_showint_pre.txt` `-rw-rw-r-- 1 jdoe jdoe 1.1K Dec  6 18:19 192.168.127.111_showroute_post.txt` `-rw-rw-r-- 1 jdoe jdoe 1.1K Dec  6 18:13 192.168.127.111_showroute_pre.txt` `-rw-rw-r-- 1 jdoe jdoe 6.1K Dec  6 18:19 192.168.127.111_showrun_post.txt` `-rw-rw-r-- 1 jdoe jdoe 6.1K Dec  6 18:13 192.168.127.111_showrun_pre.txt` `-rw-rw-r-- 1 jdoe jdoe 2.5K Dec  6 18:19 192.168.127.111_showver_post.txt` `-rw-rw-r-- 1 jdoe jdoe 2.5K Dec  6 18:13 192.168.127.111_showver_pre.txt` `-rw-rw-r-- 1 jdoe jdoe 5.3K Dec  6 18:19 192.168.127.222_show_int_compared.xhtml` |



|   | `-rw-rw-r-- 1 jdoe jdoe  11K Dec  6 18:19 192.168.127.222_show_route_compared.xhtml` `-rw-rw-r-- 1 jdoe jdoe  74K Dec  6 18:19 192.168.127.222_show_run_compared.xhtml` `-rw-rw-r-- 1 jdoe jdoe  27K Dec  6 18:19 192.168.127.222_show_ver_compared.xhtml` `-rw-rw-r-- 1 jdoe jdoe  323 Dec  6 18:19 192.168.127.222_showint_post.txt` `-rw-rw-r-- 1 jdoe jdoe  323 Dec  6 18:13 192.168.127.222_showint_pre.txt` `-rw-rw-r-- 1 jdoe jdoe 1.1K Dec  6 18:19 192.168.127.222_showroute_post.txt` `-rw-rw-r-- 1 jdoe jdoe 1.1K Dec  6 18:13 192.168.127.222_showroute_pre.txt` `-rw-rw-r-- 1 jdoe jdoe 6.1K Dec  6 18:19 192.168.127.222_showrun_post.txt` `-rw-rw-r-- 1 jdoe jdoe 6.1K Dec  6 18:13 192.168.127.222_showrun_pre.txt` `-rw-rw-r-- 1 jdoe jdoe 2.5K Dec  6 18:19 192.168.127.222_showver_post.txt` `-rw-rw-r-- 1 jdoe jdoe 2.5K Dec  6 18:13 192.168.127.222_showver_pre.txt` |

| ![](img/563130_2_En_11_Figr_HTML.gif)带数字 37 的圆形图标。 | 在你的主机 PC 上打开 WinSCP，连接到你的 Python 服务器（`u22s1`），并将`ch11_upgrade_ios`目录的内容复制到你的 Windows `Downloads`文件夹（见图 11-10）。![](img/563130_2_En_11_Fig10_HTML.jpg)Win S C P 应用程序界面的截图，包含两个面板。左侧面板是本地 Windows P C 目录，右侧面板是远程服务器目录。传输进度显示在底部，包含已传输的数据量和总大小。图 11-10WinSCP 将 ch11_upgrade_ios 文件复制到 Windows PC |

| ![](img/563130_2_En_11_Figs_HTML.gif)带数字 38 的圆形图标。 | 在你喜欢的网页浏览器中打开 HTML 文件，确认升级是否成功。如果你的 IOS 升级成功，你应该能在捕获前和捕获后的`show version`输出文件中看到版本变化（见图 11-11）。![](img/563130_2_En_11_Fig11_HTML.jpg)两个文本编辑器并排显示的截图，展示 H T M L 代码。编辑器包含不同版本或部分的 H T M L 文件，并带有高亮文本。图 11-11 打开 HTML 文件进行最终验证 |

| # | 任务 |

| --- | --- |

| ![](img/563130_2_En_11_Figi_HTML.gif)标有数字 28 的圆圈。 | 运行此命令后，当你在路由器重载提示符下输入 y 或 n 时，`run_change_boot_var()`会在你输入 y 后、`reload_devices()`函数运行之前首先执行。输出应如下所示。

```
jdoe@u22s1:~/ch11_upgrade_ios$ python upgrade_c8000v_bt11.py
[...为简洁起见省略]
configure terminal
Enter configuration commands, one per line.  End with CNTL/Z.
c8kv01(config)#no boot system
c8kv01(config)#boot system flash:/c8000v-universalk9.17.06.05a.SPA.bin
c8kv01(config)#do write memory
Building configuration...
[OK]
c8kv01(config)#end
c8kv01#
configure terminal
Enter configuration commands, one per line.  End with CNTL/Z.
c8kv02(config)#no boot system
c8kv02(config)#boot system flash:/c8000v-universalk9.17.06.05a.SPA.bin
c8kv02(config)#do write memory
Building configuration...
[OK]
c8kv02(config)#end
c8kv02#
[...为简洁起见省略]
```

| ![](img/563130_2_En_11_Figj_HTML.gif)标有数字 29 的圆圈。 | 现在复制上一个构建和测试文件，并将其命名为 `upgrade_c8000v_bt12.py`。

```
jdoe@u22s1:~/ch11_upgrade_ios$ cp upgrade_c8000v_bt11.py upgrade_c8000v_bt12.py
jdoe@u22s1:~/ch11_upgrade_ios$ nano upgrade_c8000v_bt12.py
[...为简洁起见省略]
###########################################################
def post_check(device):
  try:
    ip = device['host']
    net_connect = ConnectHandler(**device)
    net_connect.enable(cmd='enable 15')
    net_connect.send_command('terminal length 0\n')
    with open(f'{ip}_showver_post.txt', 'w+') as f1:
      print("Capturing post-reload 'show version'")
      showver_post = net_connect.send_command("show version")
      f1.write(showver_post)
      time.sleep(1)
    with open(f'{ip}_showrun_post.txt', 'w+') as f2:
      print("Capturing post-reload 'show running-config'")
      showrun_post = net_connect.send_command("show running-config")
      f2.write(showrun_post)
      time.sleep(1)
    with open(f'{ip}_showint_post.txt', 'w+') as f3:
      print("Capturing post-reload 'show ip interface brief'")
      showint_post = net_connect.send_command("show ip interface brief")
      f3.write(showint_post)
      time.sleep(1)
```


```markdown
# 代码片段

```python
with open(f'{ip}_showroute_post.txt', 'w+') as f4:
    print("Capturing post-reload 'show ip route'")
    showroute_post = net_connect.send_command("show ip route")
    f4.write(showroute_post)
    time.sleep(1)

# Compare pre vs post configurations
showver_pre = "showver_pre"
showver_post = "showver_post"
showver_pre_lines = open(f"{ip}_showver_pre.txt").readlines()
showver_post_lines = open(f"{ip}_showver_post.txt").readlines()
difference = difflib.HtmlDiff(wrapcolumn=70).make_file(showver_pre_lines, showver_post_lines, showver_pre, showver_post)
difference_report = open(f"{ip}_show_ver_compared.xhtml", "w+")
difference_report.write(difference) # Writes the differences to html file
difference_report.close()
time.sleep(1)

showrun_pre = "showrun_pre"
showrun_post = "showrun_post"
showrun_pre_lines = open(f"{ip}_showrun_pre.txt").readlines()
showrun_post_lines = open(f"{ip}_showrun_post.txt").readlines()
difference = difflib.HtmlDiff(wrapcolumn=70).make_file(showrun_pre_lines, showrun_post_lines, showrun_pre, showrun_post)
difference_report = open(f"{ip}_show_run_compared.xhtml", "w+")
difference_report.write(difference)
difference_report.close()
time.sleep(1)

showint_pre = "showint_pre"
showint_post = "showint_post"
showint_pre_lines = open(f"{ip}_showint_pre.txt").readlines()
showint_post_lines = open(f"{ip}_showint_post.txt").readlines()
difference = difflib.HtmlDiff(wrapcolumn=70).make_file(showint_pre_lines, showint_post_lines, showint_pre, showint_post)
difference_report = open(f"{ip}_show_int_compared.xhtml", "w+")
difference_report.write(difference)
difference_report.close()
time.sleep(1)

showroute_pre = "showroute_pre"
showroute_post = "showroute_post"
showroute_pre_lines = open(f"{ip}_showroute_pre.txt").readlines()
showroute_post_lines = open(f"{ip}_showroute_post.txt").readlines()
difference = difflib.HtmlDiff(wrapcolumn=70).make_file(showroute_pre_lines, showroute_post_lines, showroute_pre, showroute_post)
difference_report = open(f"{ip}_show_route_compared.xhtml", "w+")
difference_report.write(difference)
difference_report.close()
time.sleep(1)
```

```python
###########################################################
def change_boot_var(device, device_info):
    ip = device['host']
    newios = device_info[4]
    net_connect = ConnectHandler(**device)
    try:
        net_connect = ConnectHandler(**device)
        net_connect.enable(cmd='enable 15')
        config_commands1 = ['no boot system', 'boot system flash:/' + newios, 'do write memory']
        output = net_connect.send_config_set(config_commands1)
        print(output)
    except (NetMikoTimeoutException):
        print(f'Timeout error to : {ip}')
    except unknown_error:
        print('Unknown error occurred : ' + str(unknown_error))
    return False

def run_change_boot_var(device_list_netmiko, device_list):
    print(device_list_netmiko)
    threads = []
    for device, device_info in zip(device_list_netmiko, device_list):
        thread = threading.Thread(target=change_boot_var, args=(device, device_info))
        thread.start()
        threads.append(thread)
###########################################################
```

```python
[...为简洁起见省略]
run_change_boot_var(device_list_netmiko, device_list)
[...为简洁起见省略]
time.sleep(10)
reload_yes_no_in_parallel(device_list_netmiko, device_list) # Add the device_list list
tt = time.mktime(time.localtime()) - t1
print("Total time : {0} seconds".format(tt)) # Timer finish to show total time (tt)
```

你已接近完成。在继续之前，让我们测试并验证 Python 代码中的最新修改。执行倒数第二个脚本。你应该会得到 16 个文件，其中 8 个是 `show` 命令执行后的捕获文件，另外 8 个是比较 HTML 文件，这与你在第 10 章的最后一个开发实验室中看到的结果相同。

```
jdoe@u22s1:~/ch11_upgrade_ios$ python upgrade_c8000v_bt12.py
[...为简洁起略]
Capturing post-reload 'show version'
Capturing post-reload 'show version'
Capturing post-reload 'show running-config'
Capturing post-reload 'show running-config'
Capturing post-reload 'show ip interface brief'
Capturing post-reload 'show ip interface brief'
Capturing post-reload 'show ip route'
Capturing post-reload 'show ip route'
Total Time for IOS upload: 706.0 seconds # 11.75 minutes to upload IOS in my env.
Total time to reload and compare: 393.0 seconds # 6.6 minutes to reload to completion
Total time to run all applications: 1128.0 seconds # 18.82 minutes end-to-end
```

为了加快测试过程，你可以注释掉所有与 IOS 上传相关的代码部分。你可以选择执行完整的脚本，但请记住，每个测试脚本的运行时间会更长。在我的测试中，端到端运行始终在 19 分钟以内。但是，鉴于不同环境的差异性，你的运行时间可能会有所不同。请自行判断并相应调整计时器。

现在，执行 `ls -lh 192*` 命令来验证新创建的文件。

```
jdoe@u22s1:~/ch11_upgrade_ios$ ls -lh 192*
-rw-rw-r-- 1 jdoe jdoe 5.3K Dec  5 00:13 192.168.127.111_show_int_compared.xhtml
-rw-rw-r-- 1 jdoe jdoe  11K Dec  5 00:13 192.168.127.111_show_route_compared.xhtml
-rw-rw-r-- 1 jdoe jdoe  75K Dec  5 00:13 192.168.127.111_show_run_compared.xhtml
-rw-rw-r-- 1 jdoe jdoe  26K Dec  5 00:13 192.168.127.111_show_ver_compared.xhtml
-rw-rw-r-- 1 jdoe jdoe  323 Dec  5 00:13 192.168.127.111_showint_post.txt
-rw-rw-r-- 1 jdoe jdoe  323 Dec  5 00:06 192.168.127.111_showint_pre.txt
-rw-rw-r-- 1 jdoe jdoe 1.1K Dec  5 00:13 192.168.127.111_showroute_post.txt
-rw-rw-r-- 1 jdoe jdoe 1.1K Dec  5 00:06 192.168.127.111_showroute_pre.txt
-rw-rw-r-- 1 jdoe jdoe 6.2K Dec  5 00:13 192.168.127.111_showrun_post.txt
-rw-rw-r-- 1 jdoe jdoe 6.2K Dec  5 00:06 192.168.127.111_showrun_pre.txt
-rw-rw-r-- 1 jdoe jdoe 2.5K Dec  5 00:13 192.168.127.111_showver_post.txt
-rw-rw-r-- 1 jdoe jdoe 2.5K Dec  5 00:06 192.168.127.111_showver_pre.txt
-rw-rw-r-- 1 jdoe jdoe 5.3K Dec  5 00:13 192.168.127.222_show_int_compared.xhtml
-rw-rw-r-- 1 jdoe jdoe  11K Dec  5 00:13 192.168.127.222_show_route_compared.xhtml
-rw-rw-r-- 1 jdoe jdoe  74K Dec  5 00:13 192.168.127.222_show_run_compared.xhtml
-rw-rw-r-- 1 jdoe jdoe  26K Dec  5 00:13 192.168.127.222_show_ver_compared.xhtml
-rw-rw-r-- 1 jdoe jdoe  323 Dec  5 00:13 192.168.127.222_showint_post.txt
-rw-rw-r-- 1 jdoe jdoe  323 Dec  5 00:06 192.168.127.222_showint_pre.txt
-rw-rw-r-- 1 jdoe jdoe 1.1K Dec  5 00:13 192.168.127.222_showroute_post.txt
-rw-rw-r-- 1 jdoe jdoe 1.1K Dec  5 00:06 192.168.127.222_showroute_pre.txt
-rw-rw-r-- 1 jdoe jdoe 6.1K Dec  5 00:13 192.168.127.222_showrun_post.txt
-rw-rw-r-- 1 jdoe jdoe 6.1K Dec  5 00:06 192.168.127.222_showrun_pre.txt
-rw-rw-r-- 1 jdoe jdoe 2.5K Dec  5 00:13 192.168.127.222_showver_post.txt
-rw-rw-r-- 1 jdoe jdoe 2.5K Dec  5 00:06 192.168.127.222_showver_pre.txt
```

使用 VMware Workstation 快照恢复到原始的 Cisco IOS XE 版本（Cisco IOS XE 软件，版本 17.06.03a）。如果你使用了其他 IOS XE 软件，你的版本可能会有所不同。`c8kv01` 和 `c8kv02` 都必须恢复到原始版本，并准备好进行最终的 IOS 升级测试运行（见图 11-8 和 11-9）。

![VMware Workstation 窗口的屏幕截图，左侧是虚拟机列表。主窗口显示一个命令行界面，包含系统日志和关于 SSH 及加密引擎配置的消息。](img/563130_2_En_11_Fig8_HTML.jpg)

图 11-8 使用快照恢复到原始 IOS XE

![命令行界面的屏幕截图，显示来自 Cisco IOS XE 软件进程的输出，包括版本信息、版权声明和系统运行时间数据，提及设备 c8kv01 和 c8kv02 的版本 17.06.03a 和 17.6.3a。](img/563130_2_En_11_Fig9_HTML.jpg)

图 11-9 `c8kv01` 和 `c8kv02` 已恢复的 IOS XE


| ![](img/563130_2_En_11_Figm_HTML.gif)标有数字 32 的圆圈。 | 因为你进行了恢复，所以回到了尚未配置关键的 `aaa` 配置的状态。为了使此脚本正常工作，你需要在设备上配置缺失的三项 `aaa` 配置。`aaa new-model` `aaa authentication login default local enable` `aaa authorization exec default local` 编写一个快速的交互式配置脚本来配置 `aaa` 设置。有关此问题的更多信息，请参考以下 URL。[`https://italchemy.wordpress.com/2020/08/17/netmiko-scp-ios-upload-error-troubleshooting/`](https://italchemy.wordpress.com/2020/08/17/netmiko-scp-ios-upload-error-troubleshooting/) `jdoe@u22s1:~/ch11_upgrade_ios$` `nano configure_aaa.py` `from netmiko import ConnectHandler` `import getpass` `def get_credentials():` `username = input("Enter username: ")` `password = getpass.getpass("Enter password: ")` `secret = getpass.getpass("Enter secret: ")` `return username, password, secret` |

|   | `device_list_netmiko = [` `{'device_type': 'cisco_xe', 'host': '192.168.127.111'},` `{'device_type': 'cisco_xe', 'host': '192.168.127.222'}` `]` `def configure_aaa(device, username, password, secret):` `try:` `device['username'] = username` `device['password'] = password` `device['secret'] = secret` `net_connect = ConnectHandler(**device)` `net_connect.enable()` `config_commands = [` `'aaa new-model',` `'aaa authentication login default local enable',` `'aaa authorization exec default local'` `]` `output = net_connect.send_config_set(config_commands)` `# Save configuration after applying AAA configuration` `save_config = net_connect.save_config()` `print(f"Configuration successful on {device['host']}:")` `print(output)` `print(save_config)` `net_connect.disconnect()` `except Exception as e:` `print(f"Failed to configure AAA on {device['host']}: {str(e)}")` |

|   | `def main():` `username, password, secret = get_credentials()` `for device in device_list_netmiko:` `configure_aaa(device, username, password, secret)` `if __name__ == "__main__":` `main()` |

| # | 任务 |

| --- | --- |

|   | `# 触发 ios_upload() 应用程序。` `# ios_upload(device_list_netmiko, device_list) # 暂时禁用上次的 IOS 上传应用以节省时间，稍后在端到端测试中再启用。` `ios_upload(device_list_netmiko, device_list)` `def verify_ios_md5(device, device_info):` `ip = device['host']` `newios = device_info[4]` `newiosmd5 = device_info[5]` `net_connect = ConnectHandler(**device)` `try:` `locate_newios = net_connect.send_command(f"show flash: &#124; in {newios}")` `if newios in locate_newios:` `result = net_connect.send_command(f"verify /md5 flash:{newios} {newiosmd5}")` `print(result)` `p1 = re.compile(r'Verified')` `p2 = re.compile(r'[a-fA-F0-9]{31}[a-fA-F0-9]')` `verified = p1.findall(result)` `newiosmd5flash = p2.findall(result)` `if verified:` `result = True` `print(f"{ip} - MD5 值匹配！继续")` `print("服务器上新 IOS 的 MD5 值 : ", newiosmd5)` `print("闪存中新 IOS 的 MD5 值  : ", newiosmd5flash[0])` `return True` `else:` `result = False` `print(f"{ip} - MD5 值不匹配！退出。")` `exit()` |

|   | `else:` `print("路由器闪存中未找到新 IOS。继续处理下一个设备...")` `except (NetMikoTimeoutException):` `print(f'连接超时 : {ip}')` `except unknown_error:` `print('发生未知错误 : ' + str(unknown_error))` `return False` `def verify_md5(device_list_netmiko, device_list):` `for device in device_list_netmiko:` `device["read_timeout_override"] = 90` `# 必须添加此 netmiko 属性以解决延迟问题` `# print(device_list_netmiko)` `threads = []` `for device, device_info in zip(device_list_netmiko, device_list):` `thread = threading.Thread(target=verify_ios_md5, args=(device, device_info))` `thread.start()` `threads.append(thread)` `verify_md5(device_list_netmiko, device_list)` `# tt_ios_upload = time.mktime(time.localtime()) - t2` `# print("总耗时 : {0} 秒".format(tt_ios_upload)) # 上传 IOS 文件所用时间` `tt = time.mktime(time.localtime()) - t1` `print("总耗时 : {0} 秒".format(tt)) # 计时结束，显示总耗时 (tt)` |



| ![](img/563130_2_En_11_Figc_HTML.gif)一个带有数字 22 的圆圈。 | 让我们通过测试和验证来确保更新后的 Python 代码的完整性。执行 `python upgrade_c8000v_bt8.py` 来验证更改。此更新将在路由器上调用 `verify` 命令以验证 MD5 值，并将其与你之前收集的原始值进行比较。

```
jdoe@u22s1:~/ch11_upgrade_ios$ python upgrade_c8000v_bt8.py
输入网络管理员 ID : jdoe
输入网络管理员密码 : cisco123
确认网络管理员密码 : cisco123
密码与 enable 密码相同吗？(y/n) : y
[...为简洁起见省略]
..............................................................完成！
已验证 (bootflash:c8000v-universalk9.17.06.05a.SPA.bin) = 13f0161a50210f2f21618fc59c5f5343
192.168.127.111 - MD5 值匹配！继续
服务器上新 IOS 的 MD5 值 :  13f0161a50210f2f21618fc59c5f5343
闪存中新 IOS 的 MD5 值  :  13f0161a50210f2f21618fc59c5f5343
[...为简洁起见省略]
..............................................................完成！
已验证 (bootflash:c8000v-universalk9.17.06.05a.SPA.bin) = 13f0161a50210f2f21618fc59c5f5343
192.168.127.222 - MD5 值匹配！继续
服务器上新 IOS 的 MD5 值 :  13f0161a50210f2f21618fc59c5f5343
闪存中新 IOS 的 MD5 值  :  13f0161a50210f2f21618fc59c5f5343
```
 |

| ![](img/563130_2_En_11_Figd_HTML.gif)一个带有数字 23 的圆圈。 | 通常情况下，这一步可能不是必需的。然而，为了增强应用程序的真实感，我决定引入一个交互元素：在完成新的 IOS 上传后，提示用户通过输入 `y` 或 `n` 来选择是否重新加载路由器。这构成了脚本的一个重要部分。一旦用户输入“y”并按下回车键，脚本就会继续重新配置路由器的启动系统配置，并将运行配置保存到启动配置中。本节的摘录来自 `reload_yes_no_in_parallel.py` (`tool9_yes_no`)。此外，为了使此脚本正常工作，你必须将 `read_timout_override` 值更新为 360 或更大。你最初在 `upgrade_c8000v_bt8.py` 中将其设置为 90，但你可以增加此时间，以便给路由器足够的时间完成正常的开机自检、将新的 IOS XE 镜像加载到 RAM 中并稳定下来。在我的环境中，这大约需要 300 秒，因此我将此值增加了 60 秒，即 360 秒。或者，你可以像以前一样将此值保留为 90 秒，并使用 `time.sleep(270)`，这将产生相同的效果。

```
jdoe@u22s1:~/ch11_upgrade_ios$ cp upgrade_c8000v_bt8.py upgrade_c8000v_bt9.py
jdoe@u22s1:~/ch11_upgrade_ios$ nano upgrade_c8000v_bt9.py
```

*[...为简洁起见省略]*

```
verify_md5(device_list_netmiko, device_list)
```

*[...为简洁起见省略]*

```
def verify_md5(device_list_netmiko, device_list):
    for device in device_list_netmiko:
        device["read_timeout_override"] = 360  # 更改此值以将超时时间增加到 6 分钟，在我的实验室环境中路由器重新加载大约需要 5 分钟，因此请相应调整此时间。
    print(device_list_netmiko)
    threads = []
    for device, device_info in zip(device_list_netmiko, device_list):
        thread = threading.Thread(target=verify_ios_md5, args=(device, device_info))
        thread.start()
        threads.append(thread)
```
 |

|   | ```
verify_md5(device_list_netmiko, device_list)
#####################################################################
def reload_device(device):
    try:
        net_connect = ConnectHandler(**device)
        net_connect.enable()
        print(f"正在重新加载 {device['host']}...")
        output = net_connect.send_command_timing("reload", strip_prompt=False, strip_command=False)
        if "confirm" in output:
            output += net_connect.send_command_timing("\n", strip_prompt=False, strip_command=False)
        if "Reload scheduled" in output:
            print(f"为 {device['host']} 发出的重新加载命令成功")
        else:
            print(f"为 {device['host']} 发出的重新加载命令失败")
        net_connect.disconnect()
    except Exception as e:
        print(f"与 {device['host']} 的连接错误: {e}")

def show_clock(device):
    try:
        net_connect = ConnectHandler(**device)
        net_connect.enable()
        print(f"正在连接到 {device['host']}...")
        output = net_connect.send_command("show clock")
        print(f"{device['host']} 上的时间:")
        print(output)
        net_connect.disconnect()
    except Exception as e:
        print(f"与 {device['host']} 的连接错误: {e}")
```
 |



|   | `def reload_devices(device_list_netmiko):` `  threads = []` `  for device in device_list_netmiko:` `    thread = threading.Thread(target=reload_device, args=(device,))` `    thread.start()` `    threads.append(thread)` `  for thread in threads:` `    thread.join()` `#    time.sleep(270)  # 休眠 2 分钟，根据需要可使用此休眠定时器为路由器重启增加更多延迟` `  threads = []` `  for device in device_list_netmiko:` `    thread = threading.Thread(target=show_clock, args=(device,))` `    thread.start()` `    threads.append(thread)` `  for thread in threads:` `    thread.join()` `def reload_yes_no_in_parallel(device_list_netmiko):` `  time.sleep(10)` `# 让脚本暂停 10 秒` `  print("*"*79)` `  resp = input("是否要重新加载设备？(y/n): ").lower()` `    if resp == 'y':` `      reload_devices(device_list_netmiko)` `    elif resp == 'n':` `      print("你选择不重新加载设备。")` `    else:` `      print("无效输入。请输入 'y' 或 'n'。")` |

|   | `time.sleep(10)` `reload_yes_no_in_parallel(device_list_netmiko)` `#####################################################################` `# tt_ios_upload = time.mktime(time.localtime()) - t2` `# print("总耗时 : {0} 秒".format(tt_ios_upload)) # 上传 IOS 文件所用时间` `tt = time.mktime(time.localtime()) - t1` `print("总耗时 : {0} 秒".format(tt)) # 计时结束，显示总耗时 (tt)` |

| ![](img/563130_2_En_11_Fige_HTML.gif)一个带有数字 24 的圆圈。 | `jdoe@u22s1:~/ch11_upgrade_ios$` `python upgrade_c8000v_bt9.py` `[...为简洁起见省略]` `是否要重新加载设备？(y/n):` `y` `正在重新加载 192.168.127.222...` `正在重新加载 192.168.127.111...` `与 192.168.127.111 的连接错误:` `read_channel_timing 的绝对计时器已过期。` `网络设备持续输出数据超过 360 秒。` `如果这是预期的（你正在执行的命令长时间持续生成数据），你可以设置 read_timeout=x' 秒。如果你希望 netmiko 无限期地继续读取（即，仅在没有新数据时停止），你可以设置 read_timeout=0。` `你可以查看 netmiko session_log 或 debug 日志以获取更多信息。` `与 192.168.127.222 的连接错误:` `read_channel_timing 的绝对计时器已过期。` |

|   | `网络设备持续输出数据超过 360 秒。` `如果这是预期的（即，你正在执行的命令长时间持续发出数据），你可以设置 read_timeout=x' 秒。如果你希望 netmiko 无限期地继续读取（即，仅在没有新数据时停止），你可以设置 read_timeout=0。` `你可以查看 netmiko session_log 或 debug 日志以获取更多信息。` `正在连接到 192.168.127.111...` `正在连接到 192.168.127.222...` `192.168.127.111 上的时间:` `*21:22:28.268 UTC Mon Dec 4 2023` `192.168.127.222 上的时间:` `*21:22:27.435 UTC Mon Dec 4 2023` `总耗时 : 430.0 秒` |

| ![](img/563130_2_En_11_Figf_HTML.gif)一个带有数字 25 的圆圈。 | 现在你将添加捕获 `show` 命令的函数。你将使用 `reload_yes_no1.py` 中的摘录：`jdoe@u22s1:~/ch11_upgrade_ios$` `cp upgrade_c8000v_bt9.py upgrade_c8000v_bt10.py` `jdoe@u22s1:~/ch11_upgrade_ios$` `nano upgrade_c8000v_bt10.py` `[...为简洁起见省略]` `for thread in threads:` `thread.join()` `#####################################################################` `# 在设备重新加载之前捕获并显示命令输出的函数` `def show_and_capture(device):` `  ip = device['host']` |

|   | `  try:` `    net_connect = ConnectHandler(**device)` `    net_connect.enable()` `    with open(f'{ip}_showver_pre.txt', 'w+') as f1:` `      showver_pre = net_connect.send_command("show version")` `      f1.write(showver_pre)` `      time.sleep(1)` `    with open(f'{ip}_showrun_pre.txt', 'w+') as f2:` `      showrun_pre = net_connect.send_command("show running-config")` `      f2.write(showrun_pre)` `      time.sleep(1)` `    with open(f'{ip}_showint_pre.txt', 'w+') as f3:` `      showint_pre = net_connect.send_command("show ip interface brief")` `      f3.write(showint_pre)` `      time.sleep(1)` `    with open(f'{ip}_showroute_pre.txt', 'w+') as f4:` `      showroute_pre = net_connect.send_command("show ip route")` `      f4.write(showroute_pre)` `      time.sleep(1)` `      net_connect.disconnect()` `    except Exception as e:` `      print(f"与 {device['host']} 的连接错误: {e}")` `# 为每个设备运行线程的函数` `def run_show_and_capture(device_list_netmiko):` `  threads = []` `  for device in device_list_netmiko:` `    thread = threading.Thread(target=show_and_capture, args=(device,))` `    threads.append(thread)` `    thread.start()` |


# 等待所有线程完成
```python
for thread in threads:
    thread.join()
```

```python
def reload_yes_no_in_parallel(device_list_netmiko):
    time.sleep(10)
    print("*"*79)
    # 使用函数运行线程
    run_show_and_capture(device_list_netmiko)
    # 在询问是否重新加载之前运行此函数
    print("*"*79)
    resp = input("是否要重新加载设备？(y/n): ").lower()
    if resp == 'y':
        # 运行路由器重新加载命令
        reload_devices(device_list_netmiko)
    elif resp == 'n':
        print("你选择不重新加载设备。")
    else:
        print("无效输入。请输入 'y' 或 'n'。")
    time.sleep(10)
    reload_yes_no_in_parallel(device_list_netmiko)
    tt = time.mktime(time.localtime()) - t1
    print("总耗时 : {0} 秒".format(tt)) # 计时结束，显示总耗时 (tt)
```

![img/563130_2_En_11_Figg_HTML.gif](img/563130_2_En_11_Figg_HTML.gif) 一个带有数字 26 的圆圈。

运行测试以验证更新后的 Python 代码是你当前的任务。测试运行结束时，你应该有八个文件，每个路由器四个，如下所示：

```
jdoe@u22s1:~/ch11_upgrade_ios$ python upgrade_c8000v_bt10.py
[...为简洁起见省略]
jdoe@u22s1:~/ch11_upgrade_ios$ ls -lh 192*
-rw-rw-r-- 1 jdoe jdoe  323 Dec  4 22:27 192.168.127.111_showint_pre.txt
-rw-rw-r-- 1 jdoe jdoe 1.1K Dec  4 22:27 192.168.127.111_showroute_pre.txt
-rw-rw-r-- 1 jdoe jdoe 6.2K Dec  4 22:27 192.168.127.111_showrun_pre.txt
-rw-rw-r-- 1 jdoe jdoe 2.5K Dec  4 22:27 192.168.127.111_showver_pre.txt
-rw-rw-r-- 1 jdoe jdoe  323 Dec  4 22:27 192.168.127.222_showint_pre.txt
-rw-rw-r-- 1 jdoe jdoe 1.1K Dec  4 22:27 192.168.127.222_showroute_pre.txt
-rw-rw-r-- 1 jdoe jdoe 6.1K Dec  4 22:27 192.168.127.222_showrun_pre.txt
-rw-rw-r-- 1 jdoe jdoe 2.5K Dec  4 22:27 192.168.127.222_showver_pre.txt
```

![img/563130_2_En_11_Figh_HTML.gif](img/563130_2_En_11_Figh_HTML.gif) 一个带有数字 27 的圆圈。

作为最佳实践，在最后更改启动系统命令以避免任何问题。

```
jdoe@u22s1:~/ch11_upgrade_ios$ cp upgrade_c8000v_bt10.py upgrade_c8000v_bt11.py
jdoe@u22s1:~/ch11_upgrade_ios$ nano upgrade_c8000v_bt11.py
[...为简洁起见省略]
```

```python
######################################################
def change_boot_var(device, device_info):
    ip = device['host']
    newios = device_info[4]
    net_connect = ConnectHandler(**device)
    try:
        net_connect = ConnectHandler(**device)
        net_connect.enable(cmd='enable 15')
        config_commands1 = ['no boot system', 'boot system flash:/' + newios, 'do write memory']
        output = net_connect.send_config_set(config_commands1)
        print(output)
    except (NetMikoTimeoutException):
        print(f'连接超时 : {ip}')
    except unknown_error:
        print('发生未知错误 : ' + str(unknown_error))
    return False

def run_change_boot_var(device_list_netmiko, device_list):
    print(device_list_netmiko)
    threads = []
    for device, device_info in zip(device_list_netmiko, device_list):
        thread = threading.Thread(target=change_boot_var, args=(device, device_info))
        thread.start()
        threads.append(thread)
```

```python
########################################################
def reload_yes_no_in_parallel(device_list_netmiko, device_list): # 添加 device_list 列表
    time.sleep(10)
    print("*"*79)
    # 使用函数运行线程
    run_show_and_capture(device_list_netmiko)
    print("*"*79)
    resp = input("是否要重新加载设备？(y/n): ").lower()
    if resp == 'y':
        # 将启动变量更改为新的 IOS 版本
        run_change_boot_var(device_list_netmiko, device_list) # 添加新函数
        # 运行路由器重新加载命令
        reload_devices(device_list_netmiko)
    elif resp == 'n':
        print("你选择不重新加载设备。")
    else:
        print("无效输入。请输入 'y' 或 'n'。")
    time.sleep(10)
    reload_yes_no_in_parallel(device_list_netmiko, device_list) # 添加 device_list 列表
    tt = time.mktime(time.localtime()) - t1
    print("总耗时 : {0} 秒".format(tt)) # 计时结束，显示总耗时 (tt)
```

| # | 任务 |
|---|---|

| ⑱ | 现在，是时候对更新后的 Python 代码进行全面测试和验证了。新的 IOS 映像已存在于路由器的闪存中，执行 Python 代码将覆盖该映像。虽然无需删除现有的 IOS 映像，但您可以选择在开始验证过程之前将其移除。在启动 Python 命令之前，请在两个路由器上启用 `debug ip scp`，以全面观察端到端的文件传输验证过程。在将新的 IOS 映像上传到路由器闪存期间，该过程可能会看似停滞（见图 11-2）。这是因为文件大小超过 700MB，并且在同一台 PC 上并行上传到两个路由器。最好避免中断文件传输过程，让上传顺利完成。`jdoe@u22s1:~/ch11_upgrade_ios$` `python upgrade_c8000v_bt7.py` *[...为简洁起见省略]* `New IOS uploading in progress to 192.168.127.222! Please wait...` `New IOS uploading in progress to 192.168.127.111! Please wait...` ![](img/563130_2_En_11_Fig2_HTML.jpg) PuTTY 终端界面的截图，显示了网络升级过程的 Python 脚本输出。文本包括网络活动，如 ping 一个 IP 地址和数据包传输时间。图 11-2 `python upgrade_c8000v_bt7.py` - PuTTY 输出 |

| ⑲ | 我已在 `c8kv01` 和 `c8kv02` 上启用了 `debug ip scp`，以便观察并了解使用 SCP 协议的文件传输过程。您的输出应类似于图 11-3 和图 11-4。此外，您可以使用标准的 `dir | in` 命令验证正在上传的文件，如下所示。在 `c8kv01` 上：`c8kv01#` `terminal monitor` `# 仅限 SSH 连接` `c8kv01#` `debug ip scp` `c8kv01#` `dir | in c8000v-universalk9.17.06.05a.SPA.bin` `31      -rw-        234426368   Dec 3 2023 07:20:23 +00:00  c8000v-universalk9.17.06.05a.SPA.bin` ![](img/563130_2_En_11_Fig3_HTML.jpg) 计算机终端截图，显示网络活动日志，包括时间戳、IP 地址以及 SCP 操作消息，包含成功登录、加密引擎初始化和文件传输详情。图 11-3 `c8kv01` `debug ip scp` 输出 在 `c8kv02` 上：`c8kv02#` `terminal monitor` `# 仅限 SSH 连接` `c8kv02#` `debug ip scp` `c8kv02#` `dir | in c8000v-universalk9.17.06.05a.SPA.bin` `32      -rw-        239680512   Dec 3 2023 07:20:27 +00:00  c8000v-universalk9.17.06.05a.SPA.bin` ![](img/563130_2_En_11_Fig4_HTML.jpg) 终端屏幕截图，显示安全复制协议活动的日志，包括时间戳、SCP 命令调试和消息。日志包含 IP 地址、网络活动和故障排除步骤。图 11-4 `c8kv02` `debug ip scp` 输出 |

| ⑳ | 图 11-5、11-6 和 11-7 展示了 IOS 文件上传完成后的即时输出。从图中可以明显看出，将新的 IOS 文件上传到两个路由器耗时 879 分钟，而整个脚本执行耗时 933 秒。换句话说，文件上传耗时超过 14 分钟，脚本执行在超过 15 分钟内完成了两个路由器上的所有必需任务。由于实验室环境中只有两台路由器，您是在最佳条件下进行测试。在生产网络中，耗时可能会稍长；然而，设备数量的增加并不一定会增加网络自动化脚本的执行时间。Python 循环处理重复任务，消除了人为错误，仅留下机器错误，这正是效率的关键。![](img/563130_2_En_11_Fig5_HTML.jpg) 命令行界面截图，显示 IOS 上传完成，包括 IP 地址、文件名、文件大小以及确认上传成功的 MD5 验证消息。图 11-5 `u22s1` IOS 上传完成 |

|   | 在 `c8kv01` 上：`c8kv01#` `dir | in c8000v-universalk9.17.06.05a.SPA.bin` `31      -rw-        808236707   Dec 3 2023 06:17:36 +00:00  c8000v-universalk9.17.06.05a.SPA.bin` ![](img/563130_2_En_11_Fig6_HTML.jpg) 计算机终端截图，显示 SCP 操作日志，包括时间戳、登录成功、文件传输详情以及 IOS 上传过程的完成消息。图 11-6 `c8kv01` `debug ip scp` 输出，IOS 上传完成 |

|   | 在 `c8kv02` 上：`c8kv02#` `dir | in c8000v-universalk9.17.06.05a.SPA.bin` ![](img/563130_2_En_11_Fig7_HTML.jpg) 终端屏幕截图，显示 SCP 操作，包括时间戳、登录成功、文件传输详情以及 IOS 上传过程的完成消息。图 11-7 `c8kv02` `debug ip scp` 输出，IOS 上传完成 `32      -rw-        808236707   Dec 3 2023 06:17:43 +00:00  c8000v-universalk9.17.06.05a.SPA.bin` |

| ![](img/563130_2_En_11_Figb_HTML.gif) 标有数字 21 的圆圈。 | 此任务涉及利用 `md5_verify1.py`（位于 `tool8_md5_cisco` 中）的代码片段，对路由器闪存中新上传的 IOS 映像执行 MD5 验证，并将其与服务器上计算的 MD5 值进行比较。您再次利用正则表达式的强大功能，通过检查命令输出中的“Verified”字符，来测试 Cisco IOS XE 的 `verify` 命令是否已成功执行。随后，您使用 `re`（正则表达式）编译器提取 32 字符的 MD5 值，并将其作为变量来验证 MD5 值。`try/except` 块有效地捕获了过程中可能出现的大多数潜在错误。`jdoe@u22s1:~/ch11_upgrade_ios$` `cp upgrade_c8000v_bt7.py upgrade_c8000v_bt8.py` `jdoe@u22s1:~/ch11_upgrade_ios$` `nano upgrade_c8000v_bt8.py` *[...为简洁起见省略]* |

| # | 任务 |

| --- | --- |

| ⑰ | 此脚本提取自 `upload_ios3_parallel.py`（`tool7_upload_ios`），是主脚本的重要组成部分。顾名思义，在前一个任务完成后，应用程序准备将新的 IOS 镜像上传到第一台路由器的闪存中。然而，在开始文件上传之前，一些准备步骤是必不可少的。首先，登录用户必须拥有 15 级权限才能使用 SCP 执行 IOS 上传任务。其次，必须正确配置路由器，以便为该用户启用 `aaa` 认证和授权。忽略这些初始要求意味着未能为变更做好充分准备，因此在继续应用程序之前，必须先解决访问问题。如果该设备的访问配置正确，应用程序将继续验证 `ip scp server enable` 的状态，必要时在 Cisco 设备上启用 SCP 服务器服务。如果该服务被禁用，脚本会在开始上传新的 IOS 文件之前自动激活此功能，并在上传完成后将其停用。在集成下一个应用程序之前，需要注意的是，你正在使用一组设备信息。第一条信息 `device_list` 是一个 Python 列表，从 `pandas device_info.csv` 文件中提取并转换而来。该数据结构是一个列表的列表，其中每个内部列表代表一台设备。每个内部列表中的项代表该设备的属性，并且这些项的顺序在所有设备中保持一致（见表 11-1）。`device_list = [` `['c8kv01', 'RT', 'cisco_xe', '192.168.127.111', 'c8000v-universalk9.17.06.05a.SPA.bin', '13f0161a50210f2f21618fc59c5f5343'],` `['c8kv02', 'RT', 'cisco_xe', '192.168.127.222', 'c8000v-universalk9.17.06.05a.SPA.bin', '13f0161a50210f2f21618fc59c5f5343']` `]` ![](img/563130_2_En_11_Figaa_HTML.png) 表 11-1. `device_list` 是一个列表的列表。 |

|   | 第二组数据是 `device_list_netmiko`，它以 JSON 格式呈现，其中每个字典代表一台设备。此 JSON 格式的信息部分源自上述的 `device_list` 列表。字典中的键对应设备的属性，值则代表这些属性的具体数值。例如，第一个字典包含一个名为 `device_type` 的键，其值为 `cisco_xe`。这表明该设备是一台 Cisco XE 路由器。其余逻辑以此类推，详见表 11-2。以下是变更的详细说明：

```python
device_list_netmiko = [
    {
        'device_type': 'cisco_xe',
        'host': '192.168.127.111',
        'username': 'jdoe',
        'password': 'cisco123',
        'secret': 'cisco123'
    },
    {
        'device_type': 'cisco_xe',
        'host': '192.168.127.222',
        'username': 'jdoe',
        'password': 'cisco123',
        'secret': 'cisco123'
    }
]
```

![](img/563130_2_En_11_Figab_HTML.png)表 11-2. `device_list_netmiko` 中的 JSON 数据。

让我们回到编码——是时候开始编写更多代码了。为了练习编码，请自行输入以下 Python 代码。

```
jdoe@u22s1:~/ch11_upgrade_ios$ cp upgrade_c8000v_bt6.py upgrade_c8000v_bt7.py
jdoe@u22s1:~/ch11_upgrade_ios$ nano upgrade_c8000v_bt7.py
```

*[...为简洁起见省略]*

```python
# 触发 check_flash 函数运行
check_flash(device_list_netmiko, newiossize)
# <<< 继续你的构建

def ios_upload(device_list_netmiko, device_list):
    def upload_file(device):
        ip = str(device['host'])
        username = str(device['username'])
        net_connect = ConnectHandler(**device)
        net_connect.send_command("terminal length 0")
        showrun = net_connect.send_command("show running-config")
        check_priv15 = (f'username {username} privilege 15')
        aaa_authentication = "aaa authentication login default local enable"
        aaa_authorization = "aaa authorization exec default local"
        if check_priv15 in showrun:
            print(f"{username} 拥有 15 级权限 - 通过")
            if aaa_authentication in showrun:
                print("检查 aaa_authentication - 通过")
                if aaa_authorization in showrun:
                    print("检查 aaa_authorization - 通过")
                else:
                    print("aaa_authorization - 失败 ")
                    exit()
            else:
                print("aaa_authentication - 失败 ")
                exit()
        else:
            print(f"{username} 权限不足 - 失败")
            exit()
        net_connect.enable(cmd='enable 15')
        net_connect.config_mode()
        net_connect.send_command('ip scp server enable')
        net_connect.exit_config_mode()
        time.sleep(1)
        print(f"正在向 {ip} 上传新的 IOS！请稍候...")
        scp_conn = SCPConn(net_connect)
        scp_conn.scp_transfer_file(source_newios, destination_newios)
        scp_conn.close()
        time.sleep(1)
        net_connect.config_mode()
        net_connect.send_command('no ip scp server enable')
        net_connect.exit_config_mode()
        print(f"向 {ip} 的上传已完成。")
        print("-"*79)

    # 为每台设备创建线程，并并行开始上传文件
    threads = []
    for device in device_list:
        thread = threading.Thread(target=upload_file, args=(device,))
        thread.start()
        threads.append(thread)

    # 等待所有线程完成后再继续
    for thread in threads:
        thread.join()
    print("所有文件上传已完成。")

# 触发 ios_upload() 应用程序。
ios_upload(device_list_netmiko, device_list)
tt_ios_upload = time.mktime(time.localtime()) - t2
print("总耗时 : {0} 秒".format(tt_ios_upload)) # 上传 IOS 文件所花费的时间

tt = time.mktime(time.localtime()) - t1
print("总耗时 : {0} 秒".format(tt)) # 计时器结束，显示总耗时 (tt)
```

| # | 任务 |
| --- | --- |
| ⑨ | 复制并插入来自 `read_info8.py` (`tool3_read_csv`) 的代码片段，将其放置在脚本末尾，紧跟在 `get_credentials()` 行之后。此脚本读取 `devices_info.csv` 文件，为你的脚本提供输入，并将检索到的条目转换为脚本中使用的变量。将此过程转换为一个函数，以提高可移植性和可读性。确保传递从前一步用户输入中接收到的三个参数，以防止脚本错误。请记住，此应用程序需要来自先前工作流的三个参数：`uid`、`pwd` 和 `secret`。此外，包含 `print(x)` 以验证 `.csv` 文件的读取，如下面的代码片段中突出显示的那样。你可以在后续的脚本构建中使用 `#` 符号注释掉这条 `print` 语句。 |

```
jdoe@u22s1:~/ch11_upgrade_ios$ cp upgrade_c8000v_bt2.py upgrade_c8000v_bt3.py
jdoe@u22s1:~/ch11_upgrade_ios$ nano upgrade_c8000v_bt3.py
```

*[...为简洁起见省略]*

```python
get_credentials()
# <<< 继续你的构建

def read_info(uid, pwd, secret):
    df = pd.read_csv(r'./devices_info.csv')  # 确保文件位置正确
    number_of_rows = len(df.index)
    # 读取值并保存为列表，读取列作为 df 并保存为列表
    devicename = list(df['devicename'])
    device = list(df['device'])
    devicetype = list(df['devicetype'])
    ip = list(df['host'])
    newios = list(df['newios'])
    newiosmd5 = list(df['newiosmd5'])
    # 追加项目并转换为列表 device_list
    global device_list # 用于 md5_validate3.py
    device_list = []
```

### 代码片段与测试验证

#### 代码片段一：设备信息读取与列表构建

```python
for index, rows in df.iterrows():
    device_append = [rows.devicename, rows.device, \
    rows.devicetype, rows.host, rows.newios, rows.newiosmd5]
    device_list.append(device_append)
# 使用 device_list，创建一个 netmiko 友好的列表 device_list_netmiko
global device_list_netmiko
device_list_netmiko = []
i = 0
for x in device_list:
    print(x) # 检查设备信息读取
    if len(x) != 0: # 只要 device_list 中的项目数不为 0（非空）
        i += 1
    name = f'device{str(i)}' # 每次循环，名称更新为 device1, device2, device3, ...
    devicetype, host = x[2], x[3]
    device = {
        'device_type': devicetype,
        'host': host,
        'username': uid,
        'password': pwd,
        'secret': secret,
    }
    device_list_netmiko.append(device)
# 触发 read_info 函数运行
read_info(uid, pwd, secret)
tt = time.mktime(time.localtime()) - t1
print("总时间 : {0} 秒".format(tt))
```

#### 代码片段二：测试与验证

下一步是测试和验证新更新的 Python 代码。运行 `python upgrade_c8000v_bt3.py` 并测试你的 Python 应用程序是否按预期工作。

```
jdoe@u22s1:~/ch11_upgrade_ios$ python upgrade_c8000v_bt3.py
输入网络管理员 ID : jdoe
输入网络管理员密码 : cisco123
确认网络管理员密码 : cisco123
密码是否与 secret 相同？(y/n) : y
['c8kv01', 'RT', 'cisco_xe', '192.168.127.111', 'c8000v-universalk9.17.06.05a.SPA.bin', '13f0161a50210f2f21618fc59c5f5343']
['c8kv02', 'RT', 'cisco_xe', '192.168.127.222', 'c8000v-universalk9.17.06.05a.SPA.bin', '13f0161a50210f2f21618fc59c5f5343']
总时间 : 8.0 秒
```

#### 代码片段三：连接性测试函数

下一步涉及检查来自 `ping_6_modular.py` 和 `ping_6_module.py` 的代码片段，将它们合并到一个函数中。这种集成消除了从 `ping_6_module.py` 调用 `check_port` 模块的需要。复制这些脚本，并按照提供的代码片段中的概述进行调整。在执行此构建和测试脚本之前，必须重新评估应用程序逻辑。在连接测试期间，此 Python 代码应同时使用 Linux 操作系统的 `ping` 命令和 socket 网络来验证端口 22 上的开放 socket 状态。如果 IP 地址不可达，脚本将退出应用程序，需要进行故障排除以确定特定设备在网络中不可达的原因。此脚本旨在生成三个反映可达性状态的不同文件。如果端口 22 开放，设备的 IP 地址将被写入 `f1`。如果端口 22 关闭，脚本将额外检查端口 23（telnet 端口）的状态，并将 IP 地址记录到 `f2`。如果设备不可达，IP 地址将被记录在 `f3` 中以供进一步故障排除。

```
jdoe@u22s1:~/ch11_upgrade_ios$ cp upgrade_c8000v_bt3.py upgrade_c8000v_bt4.py
jdoe@u22s1:~/ch11_upgrade_ios$ nano upgrade_c8000v_bt4.py
```

```python
# <<< 继续你的构建
def test_connectivity(device_list_netmiko):
    f1 = open('reachable_ips_ssh.txt', 'w+')
    f2 = open('reachable_ips_telnet.txt', 'w+')
    f3 = open('unreachable_ips.txt', 'w+')
    for device in device_list_netmiko:
        ip = device['host'].strip()
        print(ip)
        resp = os.system('ping -c 4 ' + ip)
        if resp == 0:
            for port in range(22, 23):
                destination = (ip, port)
                try:
                    with socket.socket(socket.AF_INET, socket.SOCK_STREAM) as s:
                        s.settimeout(3)
                        connection = s.connect(destination)
                        print(f"{ip} {port} 开放")
                        f1.write(f"{ip}\n")
                except:
                    print(f"{ip} {port} 关闭")
                    f3.write(f"{ip} {port} 关闭\n")
            for port in range(23, 24):
                destination = (ip, port)
                try:
                    with socket.socket(socket.AF_INET, socket.SOCK_STREAM) as s:
                        s.settimeout(3)
                        connection = s.connect(destination)
                        print(f"{ip} {port} 开放")
                        f2.write(f"{ip}\n")
                except:
                    print(f"{ip} {port} 关闭")
                    f3.write(f"{ip} {port} 关闭\n")
        else:
            print(f"{ip} 不可达")
            f3.write(f"{ip} 不可达\n")
    f1.close()
    f2.close()
    f3.close()
# 触发 test_connectivity 函数运行
test_connectivity(device_list_netmiko)
tt = time.mktime(time.localtime()) - t1
print("总时间 : {0} 秒".format(tt))
```


现在通过运行测试来验证和确认更新后的 Python 代码。对构建满意后，通过执行 `python upgrade_c8000v_bt4.py` 来运行最新的应用程序。输入用户名和密码。然后你应该会看到类似这样的输出：

```
jdoe@u22s1:~/ch11_upgrade_ios$ python upgrade_c8000v_bt4.py
[...为简洁起见省略]
192.168.127.111
PING 192.168.127.111 (192.168.127.111) 56(84) 字节数据。
来自 192.168.127.111 的 64 字节: icmp_seq=2 ttl=255 时间=0.740 毫秒
来自 192.168.127.111 的 64 字节: icmp_seq=3 ttl=255 时间=0.608 毫秒
来自 192.168.127.111 的 64 字节: icmp_seq=4 ttl=255 时间=1.16 毫秒
--- 192.168.127.111 ping 统计 ---
4 个包已传输，3 个已接收，25% 丢包，时间 3023 毫秒
rtt 最小/平均/最大/标准差 = 0.608/0.836/1.162/0.236 毫秒
192.168.127.111 22 开放
192.168.127.111 23 关闭
192.168.127.222
PING 192.168.127.222 (192.168.127.222) 56(84) 字节数据。
来自 192.168.127.222 的 64 字节: icmp_seq=2 ttl=255 时间=0.700 毫秒
来自 192.168.127.222 的 64 字节: icmp_seq=3 ttl=255 时间=0.474 毫秒
来自 192.168.127.222 的 64 字节: icmp_seq=4 ttl=255 时间=0.699 毫秒
--- 192.168.127.222 ping 统计 ---
4 个包已传输，3 个已接收，25% 丢包，时间 3089 毫秒
rtt 最小/平均/最大/标准差 = 0.474/0.624/0.700/0.106 毫秒
192.168.127.222 22 开放
192.168.127.222 23 关闭
总时间 : 25.0 秒
```

确认已按预期创建了三个文件。

```
jdoe@u22s1:~/ch11_upgrade_ios$ ls -lh *.txt
-rw-rw-r-- 1 jdoe jdoe 32 12 月  3 14:22 reachable_ips_ssh.txt
-rw-rw-r-- 1 jdoe jdoe  0 12 月  3 14:22 reachable_ips_telnet.txt
-rw-rw-r-- 1 jdoe jdoe 52 12 月  3 14:22 unreachable_ips.txt
```

此代码片段源自之前提到的 `md5_validate3.py` (`tool4_md5_linux`)。其目的是验证服务器上新 IOS 文件的 MD5 值。由于文件和脚本都在统一的 Python 自动化服务器上运行，你可以利用 Python 的 `hashlib` 来验证目录中 IOS 的 MD5 值。在你的工作流中严格测试 MD5 值对于确保成功升级到更新的 IOS XE 版本至关重要。此外，确认你的新 IOS 位于正确的目录中也至关重要。

```
jdoe@u22s1:~/ch11_upgrade_ios$ cp upgrade_c8000v_bt4.py upgrade_c8000v_bt5.py
jdoe@u22s1:~/ch11_upgrade_ios$ nano upgrade_c8000v_bt5.py
[...为简洁起见省略]
# 触发 test_connectivity 函数运行
test_connectivity(device_list_netmiko)
# <<< 继续你的构建
def validate_md5(device_list):
    for x in device_list:
        print(x[3], x[0], x[1], x[2])
        newios = x[4]
        newiosmd5 = str(x[5].lower()).strip()
        print(newiosmd5)
        newiosmd5hash = hashlib.md5()
        file = open(f'./new_ios/{newios}', 'rb')  # 在此处更新你的 IOS 目录
        content = file.read()
        newiosmd5hash.update(content)
        newiosmd5server = newiosmd5hash.hexdigest()
        print(newiosmd5server.strip())
        global newiossize
        newiossize = round(os.path.getsize(f'./new_ios/{newios}') / 1000000, 2)  # 在此处更新你的 IOS 目录
        print(newiossize, "MB")
        if newiosmd5server == newiosmd5:
            print("MD5 值匹配！")
        else:
            print("MD5 值不匹配。退出")
            exit()
        return newiossize
# 触发 validate_md5 函数运行
validate_md5(device_list)
tt = time.mktime(time.localtime()) - t1
print("总时间 : {0} 秒".format(tt))
```

是时候执行最新的构建并验证你的工具是否按设计工作了。

```
jdoe@u22s1:~/ch11_upgrade_ios$ python upgrade_c8000v_bt5.py
[...为简洁起见省略]
192.168.127.111 c8kv01 RT cisco_xe
13f0161a50210f2f21618fc59c5f5343
13f0161a50210f2f21618fc59c5f5343
808.24 MB
MD5 值匹配！
192.168.127.222 c8kv02 RT cisco_xe
13f0161a50210f2f21618fc59c5f5343
13f0161a50210f2f21618fc59c5f5343
808.24 MB
MD5 值匹配！
总时间 : 35.0 秒
```

在此任务中，脚本与 `check_flash2.py` (`tool5_fsize_cisco`) 非常相似。在创建函数时，确保准确解析来自先前工作流的变量。在这里，你正在解析 `device_list_netmiko` 列表以进行 SSH 连接，并使用 `newiossize` 变量来验证路由器闪存中是否有足够的可用空间来容纳新的 IOS 文件大小。如果可用空间小于新 IOS 文件大小的 1.5 倍，脚本将终止。

在较新的 Cisco 设备上，由于闪存可用空间充足，容纳多个较大的 IOS 和 IOS XE 文件通常不是问题。然而，在较旧的设备上，管理空间可能需要从闪存中删除旧的 IOS 文件。如果你的 IOS 升级失败，可能会导致灾难性的情况，即设备在没有有效镜像的情况下启动到 ROMMON 模式。在这种情况下，唯一的恢复方法是通过物理控制台连接在设备上工作，偶尔需要求助于 xmodem 进行文件传输。你很幸运地见证了闪存驱动器价格的下降，但 Cisco 在闪存和许可的物理存储方面的做法仍然令人费解。如果需要，设计一种自动识别最大或最旧文件的方法可能会有所帮助。尽管如此，在变更规划阶段持续评估可用空间仍然至关重要。

```
jdoe@u22s1:~/ch11_upgrade_ios$ cp upgrade_c8000v_bt5.py upgrade_c8000v_bt6.py
jdoe@u22s1:~/ch11_upgrade_ios$ nano upgrade_c8000v_bt6.py
[...为简洁起见省略]
# 触发 validate_md5 函数运行
validate_md5(device_list)
# <<< 继续你的构建
```



### 任务 16：测试和验证

是时候对新更新的 Python 代码进行测试和验证了。执行以下 Python 命令并像之前一样按照提示操作。

```
jdoe@u22s1:~/ch11_upgrade_ios$ python upgrade_c8000v_bt6.py
[...为简洁起见省略]
192.168.127.111 空闲闪存大小 :  8418.267136 MB
192.168.127.111 有足够空间用于新 IOS。
192.168.127.222 空闲闪存大小 :  8380.002304 MB
192.168.127.222 有足够空间用于新 IOS。
总时间 : 39.0 秒
```

### 任务列表

| # | 任务 |
| --- | --- |
| ① | 你将在新创建的 `/home/jdoe/ch11_upgrade_ios` 目录中继续执行任务。将第 9 章和第 10 章中开发的所有相关文件复制并移动到此目录，以便在单一位置工作。创建 `ch11_upgrade_ios` 目录，并启动 `upgrade_c8000v.py` IOS 升级 Python 应用程序，开始集成这十个应用程序。你很快将开始填充最终的 `upgrade_c8000v.py` 脚本。目前，先将其作为占位符保留在此处。 |
| ② | 现在将所有必需的文件集中到一个位置，以便更轻松地处理任务。将包含新 IOS 的 `new_ios` 目录移动到 `ch11_upgrade_ios` 目录。 |
| ③ | 将前两章开发的所有工具移动到 `ch11_upgrade_ios` 目录，如下所示。 |

### 任务 ① 详细步骤

```
jdoe@u22s1:~$ pwd
/home/jdoe
jdoe@u22s1:~$ mkdir ch11_upgrade_ios && cd ch11_upgrade_ios
jdoe@u22s1:~/ch11_upgrade_ios$ touch upgrade_c8000v.py
jdoe@u22s1:~/ch11_upgrade_ios$ ls
upgrade_c8000v.py
```

### 任务 ② 详细步骤

*# 新 IOS .bin 文件位置*

```
jdoe@u22s1:~/ch11_upgrade_ios$ pwd
/home/jdoe/ch11_upgrade_ios
jdoe@u22s1:~/ch11_upgrade_ios$ ls ../ch10_tools_dev2/new_ios
c8000v-universalk9.17.06.05a.SPA.bin
jdoe@u22s1:~/ch11_upgrade_ios$ mv ../ch10_tools_dev2/new_ios .
# 将整个目录移动到当前工作目录
jdoe@u22s1:~/ch11_upgrade_ios$ ls
new_ios  upgrade_c8000v.py
jdoe@u22s1:~/ch11_upgrade_ios$ ls new_ios
c8000v-universalk9.17.06.05a.SPA.bin
```

### 任务 ③ 详细步骤

**第 9 章工具：**

**工具 1：**
```
jdoe@u22s1:~/ch11_upgrade_ios$ cp ../ch9_tools_dev1/tool1_ping/ping_6_module.py .
jdoe@u22s1:~/ch11_upgrade_ios$ cp ../ch9_tools_dev1/tool1_ping/ping_6_modular.py .
```

**工具 2：**
```
jdoe@u22s1:~/ch11_upgrade_ios$ cp ../ch9_tools_dev1/tool2_login/get_cred3.py .
```

**工具 3：**
```
jdoe@u22s1:~/ch11_upgrade_ios$ cp ../ch9_tools_dev1/tool3_read_csv/read_info8.py .
jdoe@u22s1:~/ch11_upgrade_ios$ cp ../ch9_tools_dev1/tool3_read_csv/devices_info.csv .
# 设备信息 csv 文件
```

**工具 4：**
```
jdoe@u22s1:~/ch11_upgrade_ios$ cp ../ch9_tools_dev1/tool4_md5_linux/md5_validate3.py .
```

**工具 5：**
```
jdoe@u22s1:~/ch11_upgrade_ios$ cp ../ch9_tools_dev1/tool5_fsize_cisco/check_flash2.py .
```

**工具 6：**
```
jdoe@u22s1:~/ch11_upgrade_ios$ cp ../ch9_tools_dev1/tool6_make_backup/make_backup1.py .
```

**第 10 章工具：**

**工具 7：**
```
jdoe@u22s1:~/ch11_upgrade_ios$ cp ../ch10_tools_dev2/tool7_upload_ios/upload_ios3_parallel.py .
```

**工具 8：**
```
jdoe@u22s1:~/ch11_upgrade_ios$ cp ../ch10_tools_dev2/tool8_md5_cisco/md5_verify1.py .
```

**工具 9：**
```
jdoe@u22s1:~/ch11_upgrade_ios$ cp ../ch10_tools_dev2/tool9_yes_no/reload_yes_no_in_parallel.py .
```

**工具 10：**
```
jdoe@u22s1:~/ch11_upgrade_ios$ cp ../ch10_tools_dev2/tool10_post_check/post_check2.py .
```

### 代码片段：`check_flash` 函数

```python
def check_flash(device_list_netmiko, newiossize):
    for device in device_list_netmiko:
        ip = str(device['host'])
        net_connect = ConnectHandler(**device)
        net_connect.send_command("terminal length 0")
        showdir = net_connect.send_command("dir")
        # showflash = net_connect.send_command("show flash:") # 用于 Cisco 交换机
        time.sleep(2)
        p1 = re.compile("\d+(?=\sbytes\sfree\))")
        m1 = p1.findall(showdir)
        flashfree = ((int(m1[0])/1000000))
        print(f"{ip} 空闲闪存大小 : ", flashfree, "MB")
        if flashfree < (newiossize * 1.5):
            print(f"{ip} 的闪存空间不足！退出")
            exit()
        else:
            print(f"{ip} 有足够空间用于新 IOS。")

# 触发 check_flash 函数运行
check_flash(device_list_netmiko, newiossize)
tt = time.mktime(time.localtime()) - t1
print("总时间 : {0} 秒".format(tt))
```


| ④ | 复制完所有相关文件后，运行 `ls -lh` 命令检查你将引用并用于完成主 IOS 升级应用程序的所有文件。
```
jdoe@u22s1:~/ch11_upgrade_ios$ ls -lh
total 56K
-rw-rw-r-- 1 jdoe jdoe  761 Dec  3 01:32 check_flash2.py # 工具 5
-rw-rw-r-- 1 jdoe jdoe  262 Dec  3 01:50 devices_info.csv # 设备信息 csv 文件
-rw-rw-r-- 1 jdoe jdoe 1.4K Dec  3 01:26 get_cred3.py # 工具 2
-rw-rw-r-- 1 jdoe jdoe 1.1K Dec  3 01:33 make_backup1.py # 工具 6
-rw-rw-r-- 1 jdoe jdoe 1.3K Dec  3 01:29 md5_validate3.py # 工具 4
-rw-rw-r-- 1 jdoe jdoe 3.4K Dec  3 01:38 md5_verify1.py # 工具 8
drwxrwxr-x 2 jdoe jdoe 4.0K Nov 26 17:54 new_ios
-rw-rw-r-- 1 jdoe jdoe  765 Dec  3 01:23 ping_6_modular.py # 工具 1
-rw-rw-r-- 1 jdoe jdoe  880 Dec  3 01:23 ping_6_module.py # 工具 1 模块
-rw-rw-r-- 1 jdoe jdoe 6.0K Dec  3 01:43 post_check2.py # 工具 10
-rw-rw-r-- 1 jdoe jdoe 1.2K Dec  3 01:28 read_info8.py # 工具 3
-rw-rw-r-- 1 jdoe jdoe 2.5K Dec  3 01:41 reload_yes_no_in_parallel.py # 工具 7
-rw-rw-r-- 1 jdoe jdoe    0 Dec  3 00:28 upgrade_c8000v.py # 主 IOS 升级工具
-rw-rw-r-- 1 jdoe jdoe 2.5K Dec  3 01:37 upload_ios3_parallel.py # 工具 7
```

| ⑤ | 作为预防措施，检查你的 IOS XE 的 md5 值，并交叉核对 `devices_info.csv` 文件，以确保相应信息与你的目标设备 `c8kv01` 和 `c8kv02` 匹配。
```
jdoe@u22s1:~/ch11_upgrade_ios$ ls -lh new_ios
total 771M
-rw-r--r-- 1 jdoe jdoe 771M Nov 26 10:36 c8000v-universalk9.17.06.05a.SPA.bin
jdoe@u22s1:~/ch11_upgrade_ios$ md5sum new_ios/c8000v-universalk9.17.06.05a.SPA.bin
13f0161a50210f2f21618fc59c5f5343  new_ios/c8000v-universalk9.17.06.05a.SPA.bin
jdoe@u22s1:~/ch11_upgrade_ios$ more devices_info.csv
devicename,device,devicetype,host,newios,newiosmd5
c8kv01,RT,cisco_xe,192.168.127.111,c8000v-universalk9.17.06.05a.SPA.bin,13f0161a50210f2f21618fc59c5f5343
c8kv02,RT,cisco_xe,192.168.127.222,c8000v-universalk9.17.06.05a.SPA.bin,13f0161a50210f2f21618fc59c5f5343
```

| ⑥ | 现在标准流程已经完成，你可以开始最终的应用程序构建。接下来，你将按线性顺序将一系列脚本添加到 `upgrade_c8000v.py` Python 应用程序中，一旦所有内容串联起来，它将作为一个单一的应用程序运行，可直接用于大多数生产环境中的 `c8000v` 和其他 Cisco ISR 平台。此外，该应用程序可以轻松重构，以包含其他 Cisco IOS 路由器和交换机。首先，添加你在十个应用程序中使用的所有 Python 模块，然后逐个将它们连接起来并修改脚本。按照以下说明将所需的模块添加到 `upgrade_c8000v.py` 文件中。在下一步中，你将追加并修改每个工具中的代码段，逐步构建主应用程序 `upgrade_c8000v.py`。

|   | 
```
jdoe@u22s1:~/ch11_upgrade_ios$ cp upgrade_c8000v.py upgrade_c8000v_bt1.py
jdoe@u22s1:~/ch11_upgrade_ios$ nano upgrade_c8000v_bt1.py
import socket  # 用于套接字网络
import os  # 用于 Python 服务器操作系统
import time  # Python 时间模块
import pandas as pd  # Pandas 用于将数据读入数据框
import re  # Python 正则表达式模块
from getpass import getpass  # 用于收集用户 ID 和密码
import os.path  # 用于 Python 服务器操作系统目录
import hashlib  # 用于 MD5 校验
from netmiko import ConnectHandler, SCPConn  # netmiko SSH 连接和 SCP 文件传输
from netmiko import NetMikoTimeoutException  # 用于捕获 netmiko 超时异常
import threading  # 用于使用线程进行多任务处理
import difflib  # 用于分析两个文件及其差异
t1 = time.mktime(time.localtime())  # 计时器(t1) 开始，用于测量脚本运行时间
# 在此处添加你的十个应用程序！
tt = time.mktime(time.localtime()) - t1
print("Total time : {0} seconds".format(tt))  # 计时器结束，显示总时间 (tt)
```

| ⑦ | 利用 `tool2` 开发中的 `get_cred3.py` 作为基础，并对该工具进行轻微修改。此脚本将以交互方式获取网络管理员的 ID 和密码，提示输入 enable 密码，并提供选项让用户确认密码和 enable 密码是否匹配。你已集成了正则表达式来控制用户名、密码和 secret 的输入字符串。这些正则表达式模式在开发过程中最初被定义为全局变量，但现在已转换为 `get_credentials()` 函数内的局部变量。此外，请注意，用于密码验证的 `p2` 或模式 2 正则表达式被传递到 `get_secret()` 函数中，从而无需在另一个函数中再次声明。对于 `p1` 或模式 1，预期的用户 ID 字符长度范围为 4 到 30 个字符，以字母或数字开头和结尾。对于 `p2` 或模式 2，它预期字符长度范围为 8 到 50，以字母开头，以任何字符结尾，包括特殊字符。理解正则表达式可能是一个挑战，尤其是对于没有编程背景的人来说。我建议回顾并参考第一部分书籍的第 9 章，以开始理解 Python 中的正则表达式。投入足够的时间来掌握它们在工作环境中的用法和相关性至关重要。虽然我擅长记忆，但我也无法记住所有正则表达式及其应用。因此，每当我遇到正则表达式方面的困难时，我经常参考第一部分书籍的第 9 章作为我的首选资源。仅那一章就花费了大约三个月的时间阅读多本书籍和资料，你不太可能找到其他书籍或培训视频能如此深入地探讨 Python 中的正则表达式。自己输入这段 Python 代码对于充分的编码练习至关重要。现在让我们进入实践环节。
```
jdoe@u22s1:~/ch11_upgrade_ios$ cp upgrade_c8000v_bt1.py upgrade_c8000v_bt2.py
jdoe@u22s1:~/ch11_upgrade_ios$ nano upgrade_c8000v_bt2.py
[...为简洁起见省略]
t1 = time.mktime(time.localtime()) # 计时器(t1) 开始，用于测量脚本运行时间
```


## ⑧ 下一步涉及测试并确认 Python 代码中的最新更改。

执行 Python 命令来测试应用程序。测试场景包括输入错误密码，以及密码和 secret 不匹配的情况，这需要使用不同的凭据。这种做法反映了生产网络中的标准安全措施。

```python
# <<< 继续你的构建
def get_secret(p2):
  global secret  # 将 secret 声明为全局变量
  resp = input("Is secret same as password? (y/n) : ")
  resp = resp.lower()
  if resp == "yes" or resp == "y":
    secret = pwd
  elif resp == "no" or resp == "n":
    secret = None
    while not secret:
      secret = getpass("Enter the secret : ")
      while not p2.match(secret):
        print("User ID: min. 4 letters, starts with a letter")
        secret = getpass(r"*Enter the secret : ")
      secret_verify = getpass("Confirm the secret : ")
      if secret != secret_verify:
        print("Secrets Mismatch! Retry.")
        secret = None
    else:
      get_secret(p2)

def get_credentials():
  p1 = re.compile(r'^[a-zA-Z][a-zA-Z0-9_-]{2,28}[a-zA-Z0-9]$')
  # 函数的局部变量
  p2 = re.compile(r'^[a-zA-Z][a-zA-Z0-9!@#$%^&*()_+=\-[\]{};:\'",.<>?]{7,49}')
  # 函数的局部变量
  global uid  # 将 uid 声明为全局变量
  uid = input("Enter Network Admin ID : ")
  while not p1.match(uid):
    print("User ID: min. 4 letters, starts with a letter")
    uid = input(r"*Enter Network Admin ID : ")
  global pwd  # 将 pwd 声明为全局变量
  pwd = None
  while not pwd:
    pwd = getpass("Enter Network Admin PWD : ")
    while not p2.match(pwd):
      print("Password: min. 7 chars, starts with a letter.")
      pwd = getpass(r"*Enter Network Admin PWD : ")
    pwd_verify = getpass("Confirm Network Admin PWD : ")
    if pwd != pwd_verify:
      print("Passwords Mismatch! Retry.")
      pwd = None
    get_secret(p2)  # 触发 get_secret 函数运行
    return uid, pwd, secret

get_credentials()  # 触发 get_Credential 函数运行
tt = time.mktime(time.localtime()) - t1
print("Total time : {0} seconds".format(tt))  # 计时器结束，显示总时间 (tt)
```

```
jdoe@u22s1:~/ch11_upgrade_ios$ python upgrade_c8000v_bt2.py
Enter Network Admin ID : jd
User ID: min. 4 letters, starts with a letter
*Enter Network Admin ID : jdoe
Enter Network Admin PWD : cisco1
Password: min. 7 chars, starts with a letter.
*Enter Network Admin PWD : cisco123
Confirm Network Admin PWD : cisco555
Passwords Mismatch! Retry.
Enter Network Admin PWD : cisco123
Confirm Network Admin PWD : cisco123
Is secret same as password? (y/n) : n
Enter the secret : cisco2
User ID: min. 4 letters, starts with a letter
*Enter the secret : cisco123
Confirm the secret : cisco777
Secrets Mismatch! Retry.
Enter the secret : cisco123
Confirm the secret : cisco123
Total time : 68.0 seconds
```

重新运行 Python 代码，测试密码和 secret 匹配的场景。为了简化实验设置，你使用了相同的密码和 secret 值。但是，如果它们不同（如同大多数生产环境），你已在前面的输出中展示了如何处理这种情况。

```
jdoe@u22s1:~/ch11_upgrade_ios$ python upgrade_c8000v_bt2.py
Enter Network Admin ID : jdoe
Enter Network Admin PWD : cisco123
Confirm Network Admin PWD : cisco123
Is secret same as password? (y/n) : y
Total time : 11.0 seconds
```

你已经完成了本书最具挑战性的章节之一，遵循本章详述的所有任务，并成功地在你的路由器上升级了 IOS 镜像。你可以重新查看快照，并反复运行测试来验证和重新验证你的 IOS 升级 Python 脚本。你一路努力至此，征服了一座小山丘。现在，当你接近奖励章节时，请花点时间放松一下，回顾你过去 11 章的旅程。按照自己的节奏，放松地进入第 12 章，享受这个过程。

## 总结

在真实的企业生产环境中，脚本被划分为不同的功能单元，称为*模块*。这种模块化方法通过将单个应用程序分离到存储在单独文件中的不同模块，从而简化了主脚本。当这些模块文件组合在一起时，就形成了库。本质上，你在第 9 章和第 10 章中创建了一个模块库，你将其解包，形成了一个大约 500 行代码的单一 Cisco IOS XE 升级应用程序。在现实场景中，开发 500 行的应用程序是不切实际的，因为它们过于复杂且对读者不友好。代码只编写一次，但会被阅读多次。为了便于你理解，我将整个应用程序合并到一个 Python 脚本中，这使得应用程序有点像弗兰肯斯坦。然而，你可能已经注意到处理冗长代码的低效性。虽然我可以将代码拆分成单独的模块，并重新导入函数作为模块，但我会把这个挑战留给你作为家庭作业。进入奖励章节，你将使用 Python 脚本在 Ubuntu 服务器上为公司构建一个 IPAM/DCIM（IP 地址管理/数据中心基础设施管理）服务器。
