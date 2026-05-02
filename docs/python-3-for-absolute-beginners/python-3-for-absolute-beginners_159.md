# 输出网页

output_file = open(output_filename, 'w')

output_file.write(text)

output_file.close()

print((output_filename, "已输出。"))

Download at WoweBook.Com

![](img/index-161_1.png)

第 7 章 ■ 文本处理

***图 7-1.** 原始文本文件在浏览器中显示的 HTML 输出* 检查并修正样式

为了帮助将现有程序升级到 Python 3，我希望能够遍历我的 Python 脚本，提取出所有包含 TODO 或 FIXME 的注释，以及脚本开头设置的魔法变量 `__version__` 和 `__maintainer__`。我希望能够检查它们的格式是否一致，然后更新或创建相应的文本文档。

识别这些项目是为了帮助我坚持自己设定的编码风格；你可能希望采用不同的做法。

清单 7-3 中的初始伪代码设计让这项任务看起来相当简单。

***清单 7-3.** 样式检查器脚本的伪代码*

"""

目的：

Python 脚本样式与版本检查器

目标系统：

Download at WoweBook.Com

第 7 章 ■ 文本处理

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

