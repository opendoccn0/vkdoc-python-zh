# 检查 TODO 和警告：如果已修复则追加到 Changelog，否则追加到 TODO。

■ **注意** 除了导入 re 模块，我还导入了 time 模块，并使用 `time.strftime()` 来获取时间戳。我向它传递了时间格式化代码，但没有传递时间，因此它将默认使用当前时间。time 模块将在第 10 章进一步讨论。

该脚本（见清单 7-4）设置了一组正则表达式，以便稍后根据它们检查脚本的内容。我还设置了一个名为 `spellbook` 的字典，用于保存脚本中设置的所有魔法变量。

我使用了一个 `while` 循环，如果给定的文件名没有 `.py` 扩展名，该循环将重复执行。脚本遍历被检查脚本中的每一行，并将这些行与我在开头设置的正则表达式对象进行比较。最后，另一个函数 `format_info()` 从 `spellbook` 中收集所有信息，并将其格式化为适合输出的形式。

Download at WoweBook.Com

第 7 章 ■ 文本处理

***清单 7-4.** fix_style.py*

"""

fix_style.py

目的：

Python 脚本样式与版本检查器

目标系统：

GNU/Linux

接口：

命令行

功能需求：

自动遍历 Python 文件中的所有行

提取 TODO 注释并追加到 TODO 文件

检查并更新 AUTHORS 文件

检查 README、[NEWS 和 ChangeLog] 是否存在

以便所有文档都可以从主 Python 文件自动生成。

在进行任何更改前打印警告并提示。

"""

__version__ = 0.1

__status__ = "Prototype"

__date__ = "16-10-2008"

__maintainer__ = "maintainer@website.com"

__credits__ = "灵感来源于 Duncan Parkes 关于内联 TODO 注释的评论。"

import re

import time

