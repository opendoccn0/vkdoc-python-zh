# TODO: 检查 TODO 和警告：如果已修复，则追加到 Changelog，否则追加到 TODO。

以下是我在脚本本身上运行时的输出结果：

```
$ ./fix_style.py

Python script to be checked:-> fix_style.py

Looks like a Python file. [OK]

#===(*)===# TODO #===(*)===#

16-10-2008 TODO: fix_style.py line 90

*** Test if file is valid python 3.0; if not, run 2to3 on file. ***

16-10-2008 TODO: fix_style.py line 103

*** Turn comments into proper docstring. ***

16-10-2008 TODO: fix_style.py line 148

*** Check for existence of AUTHORS, ChangeLog, NEWS, README and TODO files in the same directory as file. ***

Download at WoweBook.Com

第 7 章 ■ 文本处理

16-10-2008 TODO: fix_style.py line 149

*** if no AUTHORS file, write out author_s to AUTHORS. ***

16-10-2008 TODO: fix_style.py line 150

*** Check TODOs and Warnings: If fixed append Changelog, else append TODO. ***

#===(*)===# 应用程序详情 #===(*)===#

File: fix_style.py

Version: 0.1 - Prototype

Last Modified: 16-10-2008

#===(*)===# 作者 #===(*)===#

Author: maintainer@website.com

Maintainer: maintainer@website.com

Credits: Inspired by Duncan Parkes' remark about inline TODO comments.

#===(*)===#===(*)===#===(*)===#
```

为了对比，我在另一个自己准备了一些小 TODO 的脚本上运行了它：

```
$ ./fix_style.py

Python script to be checked:-> rpcombat.py

Looks like a Python file. [OK]

#===(*)===# TODO #===(*)===#

Warning: wrong interpreter invoked

Warning: no text encoding declaration

16-10-2008 TODO: rpcombat.py line 17

*** Fix up interpreter call and file encoding ***

16-10-2008 TODO: rpcombat.py line 192

*** rewrite the character sheet output using string.format() ***

16-10-2008 TODO: rpcombat.py line 217

*** shop stock list .format() ***

16-10-2008 TODO: rpcombat.py line 291

*** Alternate option to read characters from file. ***

Download at WoweBook.Com

第 7 章 ■ 文本处理

16-10-2008 TODO: rpcombat.py line 332

*** save rpcharacters to file ***

#===(*)===# 应用程序详情 #===(*)===#

File: rpcombat.py

Version: 0.2 - Prototype

Last Modified: 16-10-2008

#===(*)===# 作者 #===(*)===#

Author: maintainer@website.com

Maintainer: maintainer@website.com

Credits:

#===(*)===#===(*)===#===(*)===#
```

拥有这样一个 TODO 列表非常有用；我现在可以逐项处理我的 TODO 列表。这省去了不断翻阅文件来提醒自己接下来打算修复什么的工作。我现在打算先忽略第一项，因为它涉及到解释如何让脚本独立可执行，这将在下一章中介绍，但我们现在可以先处理其他一些事项。

## 格式化数据

在`rpcombat.py`的第 192 行，我有一条注释写着“rewrite the character sheet output using `string.format()`”。这个任务相当直接，只不过这次我需要向该方法传递很多值，这些值都包含在`profile`字典中。我想要做的是将整个字典传递给`string.format()`，并通过名称引用其键。没问题——清单 7-5 展示了实现这一点的代码。

**清单 7-5.** 角色表格式化器