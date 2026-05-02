# 1. 引言

欢迎阅读我的 wxPython 食谱书！与大多数食谱书一样，本书由一系列食谱组成。有些食谱会比其他食谱更复杂，但大多数情况下，每个食谱都是信息量适中的内容，仅覆盖三到五页左右。本书包含超过 50 个食谱。在过去的八年里，我从 wxPython 邮件列表、StackOverflow 上提问的人以及直接给我发邮件的人那里收集了这些内容。

通常我会在引言部分花大量时间介绍书的每个章节，但由于本书是一系列食谱的集合，它实际上不会分成多个部分。相反，食谱会尽可能按主题分组。例如，我有一些与 XRC 相关的食谱，因此它们会被集中放在一个章节中。

食谱将包含你将要创建的界面的截图。如果我们在食谱中修改代码，还会额外添加相应的截图。一个很好的例子是“框架样式”食谱，我们在其中尝试了影响 `wx.Frame` 显示方式的各种标志。

## 谁应该阅读本书

本书面向已经熟悉 Python 编程语言，并且对 wxPython 有基本了解的读者。至少，如果读者理解事件循环，并且使用过其他 Python UI 工具包（如 Tkinter 或 PyQt）创建过用户界面（UI），那么阅读本书会更有帮助。

## 关于作者

你可能想知道我是谁，以及我为何有足够的知识来撰写关于 Python 的内容，因此我想简单介绍一下自己。我于 2006 年春季开始在工作中使用 Python 编程。我的第一个任务是将 Windows 登录脚本从 Kixtart 移植到 Python。第二个项目是将 VBA 代码（本质上是在 Microsoft Office 产品之上的图形用户界面，即 GUI）移植到 Python，这也是我初次接触 wxPython 的契机。从那以后，我一直使用 Python，从事后端编程和桌面前端 UI 的各类工作。目前，我正在用 Python 编写并维护一个自动化测试框架。

我意识到，记住如何在 Python 中完成某些任务的一个方法就是将它们写下来，我的 Python 博客也因此诞生：[`www.blog.pythonlibrary.org/`](http://www.blog.pythonlibrary.org/)。在写作过程中，我会收到读者的反馈，最终我将博客扩展为包含技巧、教程、Python 新闻和 Python 书评。我定期为 Packt Publishing 担任技术审校，这意味着我需要在书籍出版前检查其中的错误。我还为 Developer Zone (DZone)、i-programmer 网站以及 Python 软件基金会撰写过文章。2013 年 11 月，DZone 发布了由我合著的《Essential Core Python Cheat Sheet》。最后，我还自行出版了两本书：

*   《Python 101》，于 2014 年 6 月出版。
*   《Python 201：中级 Python》，于 2016 年 9 月出版。



## 约定

与大多数技术书籍一样，本书也包含一些你需要了解的约定。新的主题和术语将以**粗体**显示。你还会看到一些类似下面的示例：

```
>>> myString = "Welcome to Python!"
```

`>>>` 是 Python 提示符符号。你会在 Python 解释器和 IDLE 中看到它。其他代码示例将以类似方式展示，但不会包含 `>>>`。

## 环境要求

你需要一个可用的 Python 2 或 Python 3 安装环境。大多数 Linux 和 Mac 机器已预装 Python；不过，它们可能未将 Python 添加到系统路径中。这种情况很少见，但如果发生，互联网上有很多教程会解释如何针对你的特定操作系统将 Python 添加到路径中。如果你恰好发现自己没有安装 Python，可以从 [`http://python.org/download/`](http://python.org/download/) 下载一份副本。该网站上有最新的安装说明，因此本书不会包含 Python 本身的任何安装说明。

wxPython 工具包并未随 Python 一同安装。我们将在此处介绍如何安装它。你应该使用最新版本的 wxPython，在撰写本文时，其版本为 4。它基于 wxPython 的 Phoenix 分支而非 Classic 分支。你无需了解它们之间的具体差异，只需知道 Phoenix 支持 Python 2 和 3，而 Classic 不支持。

要安装 wxPython 4，你可以直接使用 pip：

pip install wxPython

这在 Windows 和 Mac 上运行良好。我注意到在某些 Linux 版本上，你可能会看到一两个关于缺少依赖项（例如 webkit）的错误。你需要安装列出的依赖项，然后重新尝试安装 wxPython。

安装完 wxPython 后，我们可以通过以下脚本检查它是否正常工作：

```
import platform
import wx
class MyFrame(wx.Frame):
""""""
def __init__(self):
"""Constructor"""
wx.Frame.__init__(self, None, size=(500, 200),
title='Version Info')
panel = wx.Panel(self)
py_version = 'Python version:   ' + platform.python_version()
wx_version = 'wxPython version: ' + wx.version()
os_version = 'Operating System: ' + platform.platform()
main_sizer = wx.BoxSizer(wx.VERTICAL)
size = (20, -1)
main_sizer.Add(
wx.StaticText(panel, label=py_version), 0, wx.ALL, 5)
main_sizer.Add(
wx.StaticText(panel, label=wx_version), 0, wx.ALL, 5)
main_sizer.Add(
wx.StaticText(panel, label=os_version), 0, wx.ALL, 5)
panel.SetSizer(main_sizer)
self.Show()
if __name__ == '__main__':
app = wx.App(False)
frame = MyFrame()
app.MainLoop()
```

这段代码应该能无错误运行，并且你会看到一个简单的用户界面出现在屏幕上。

任何其他额外要求将在本书后面部分进行说明。

## 书籍源代码

本书的源代码可以在 Github 上找到：

[`https://github.com/driscollis/wxPython_recipes_book_code`](https://github.com/driscollis/wxPython_recipes_book_code)

## 读者反馈

我欢迎读者对我的作品提出反馈。如果你想让我知道你对本书的看法，可以将评论发送至以下地址：

```
comments@pythonlibrary.org
```

## 勘误

我尽力不在我的作品中发布错误，但这种情况偶尔会发生。如果你碰巧在本书中发现错误，请随时通过以下电子邮件告知我：

```
errata@pythonlibrary.org
```

现在让我们开始吧！

