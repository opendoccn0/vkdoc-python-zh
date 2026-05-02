# 显示图形界面并等待用户信号

当前需要面对的直接问题是，这个设计需要应用程序提供几个额外的文件：几个图标图像和一个 HTML 帮助页面。由于没有更好的名称，我将把这个程序称为 GtkInfo，因此为了组织文件，我在

~/Projects 目录下创建了一个名为 gtkinfo 的文件夹（见图 12-3）。

***图 12-3.** gtkinfo 目录*

原始的 Bash 命令来自 http://alsa.opensrc.org/index.php/Aadebug；我所做的只是将 Bash 指令序列转换为 Python 字符串。

创建图形界面

与前面的示例一样，整个图形界面被定义为一个单独的类 GtkInfo()。图形界面由构造函数 GtkInfo.__init__() 构建。我做的第一件事是使用 `gtk.gdk.pixbuf_new_from_file(path)` 创建一些图标图像，这会创建 Gtk 图片缓冲区，以 Gtk（以及 Python）可以使用的格式保存图像。这些稍后会派上用场。我将该方法别名为 `image` 以节省输入，并类似地定义了 `path` 为指向 gtkinfo 目录的完整路径。

下载于 WoweBook.Com

第 12 章 ■ 简单的窗口应用程序

使用 `gtk.Clipboard()` 创建剪贴板很简单。剪贴板创建后，我创建一个文本缓冲区，它将使用 `gtk.TextBuffer(None)` 保存主窗口显示右侧窗格的输出消息。可以通过创建文本标签来格式化文本。这个标签使用了 pango 库，该库也需要单独导入。在这里，我使用它来创建一个简单的标题格式。接下来的命令获取光标位置，并将输出项放置在光标位置以创建格式化输出。

完成所有这些后，我现在可以开始构建图形组件了。首先，需要创建主窗口；这是提供应用程序标题栏、最小化、最大化和关闭按钮的外部框。我可以在这里设置主窗口的各种属性，并将窗口接收到的任何 `delete_event` 连接到我的 `GtkInfo.delete_event()` 方法。如果我尝试引用一个尚不存在的方法，编译器会报错，所以我需要为这个方法创建一个存根，这将让我知道信号是否被捕获，并允许我稍后填充细节。

```python
def delete_event(self, widget, event, data=None):
    """退出应用程序"""
    print "你调用了", event, "：再见！"
    return False
```

现在，我可以开始在主窗口提供的画布上填充细节了。Gtk 通过将图形组件打包到盒子中来组织界面，这些盒子可以垂直或水平对齐，并且可以从左到右、从上到下、从右到左或从下到上打包。这种组织方式需要仔细规划。我首先垂直划分空间，插入一个不可见的垂直盒子，界面的主要区域可以堆叠在其中。

■ **注意** vbox 必须添加到窗口中，以便 Gtk 知道将其放置在哪里。稍后在这一节中，需要显式调用 `self.vbox1.show()` 来告诉 Gtk 实际显示这个小部件——即使它是不可见的。

窗口中的第一个项目是菜单栏，其构建方式类似于堆叠俄罗斯套娃。首先，构建三个菜单的标题，并为每个标题设置子菜单。之后，将各个菜单项构建为单独的小部件。与 `delete_event` 命令一样，我为这些方法构建了存根，这样我可以先继续构建 GUI，稍后再处理功能。

■ **注意** 每个菜单仍然需要专门附加到菜单栏并运行其 `show()` 方法。菜单栏也必须被打包到位。确切的命令因小部件而异，但原理保持不变。

接下来，我为应用程序的两个主面板创建了一个容器：左侧是一个选项列表，右侧窗格显示检索到的信息。填充空间的过程与菜单类似。首先，我创建了两个滚动窗口来包含视图，将其设置为

下载于 WoweBook.Com

![](img/index-285_1.png)

![](img/index-285_2.png)

![](img/index-285_3.png)

![](img/index-285_4.png)

![](img/index-285_5.png)

![](img/index-285_6.png)

![](img/index-285_7.png)

![](img/index-285_8.png)

![](img/index-285_9.png)

第 12 章 ■ 简单的窗口应用程序

`gtk.POLICY_AUTOMATIC`，这样如果信息适合空间内，滚动条就会消失。为了显示选项列表，我将使用 `gtk.TreeView` 对象，它提供类似文件浏览器的显示。实际上，我只是用它来显示一个列表而不是树，但这暂时无关紧要。我稍后可以用信息填充它。接下来，我将 `"cursor-changed"` 信号连接到一个 `self.on_treeview1_cursor_changed()` 方法存根，这样当用户点击不同的选项时，我就能得到响应。所有这些功能都被打包到位，然后通过 `self.create_treelist()` 填充相关信息。

第二个滚动窗口填充了一个 `gtk.TextView` 小部件，它显示我之前创建的文本缓冲区。同样，所有小部件都被打包到位，并显示水平盒子。拼图的最后一块是一个退出按钮，它被打包到垂直盒子的底部，然后显示剩余的项目，最后显示主窗口。

一旦 GUI 的基本框架构建完成，就需要用一些信息来填充它。`GtkInfo.create_treelist()` 创建一个 `gtk.ListStore` 来结构化要显示在 `treeview1`（左侧选项面板）中的信息，如图 12-4 所示。同样，从列开始创建一组项目，并用单个单元格填充这些列。接下来，通过 `make_pixbuf()` 方法将图标放置到位，然后打包到列中。使用 `treeview1.set_model(model=self.liststore)` 方法将 `liststore` 与 `treeview1` 关联起来。

***图 12-4.** 左侧面板是一个树视图*

下载于 WoweBook.Com

第 12 章 ■ 简单的窗口应用程序

让命令执行有用的操作

下一步是将存根方法转换为实际执行操作的命令。为了记住这些方法应该做什么，我需要回到原始的伪代码。

生成的 Python 文件相当庞大，但并非不可管理，如清单 12-3 所示。对于更大的程序，您可能希望将程序拆分成更小的文件，可能将表单与功能分开。为了简洁和清晰，我省略了大部分内容，以便您可以看到程序的重要部分；完整的示例可以在代码下载中找到。

***清单 12-3.** gtkinfo.py*

```python
#! /usr/bin/env python

"""示例窗口应用程序。

用法：gtkinfo.py

目标系统：GNU/Linux

界面：Gtk

功能需求：在窗口中显示一些系统信息。

"""

__version__ = 0.1

__maintainer__ = "maintainer@website.com"

__status__ = "原型"

__date__ = "12-01-2009"

# 导入模块

import gtk

import pango

import os, commands

class GtkInfo:
    # 为清晰起见，代码已删除。完整列表请参见下载。
    # 创建一个新窗口
    self.window = gtk.Window(gtk.WINDOW_TOPLEVEL)
    self.window.set_title("Gtk Info")
    self.window.set_border_width(6)
    self.window.set_default_size(600, 400)
    self.window.set_resizable(True)
    self.window.connect("delete_event", self.delete_event)

    # 创建一个垂直盒子来打包小部件。
    self.vbox1 = gtk.VBox(False, 0)
    self.window.add(self.vbox1)
```



