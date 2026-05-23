# 17. 重定向文本

## 方案 17-1：将 Python 的日志模块重定向到 TextCtrl

### 问题

我经常从阅读 wxPython Google 群组或 StackOverflow 中获得有趣的灵感。有一天，我看到有人询问如何让 Python 的日志模块将输出同时写入文件和 `TextCtrl`。事实证明，你需要创建一个自定义的日志处理器来实现这一点。起初，我尝试使用普通的 `StreamHandler`，并通过 `sys` 模块（`sys.stdout`）将标准输出重定向到文本控件，但这只能重定向我的 `print` 语句，而无法重定向日志消息。

### 解决方案

幸运的是，在 wxPython 中实现这一点并不困难。让我们看看我最终得到的代码。

```python
import logging
import logging.config
import wx

class CustomConsoleHandler(logging.StreamHandler):
    """"""
    def __init__(self, textctrl):
        """"""
        logging.StreamHandler.__init__(self)
        self.textctrl = textctrl

    def emit(self, record):
        """构造函数"""
        msg = self.format(record)
        self.textctrl.WriteText(msg + "\n")
        self.flush()

class MyPanel(wx.Panel):
    """"""
    def __init__(self, parent):
        """构造函数"""
        wx.Panel.__init__(self, parent)
        self.logger = logging.getLogger("wxApp")
        self.logger.info("来自 MyPanel __init__ 的测试")

        logText = wx.TextCtrl(
            self,
            style = wx.TE_MULTILINE|wx.TE_READONLY|wx.HSCROLL)

        btn = wx.Button(self, label="按我")
        btn.Bind(wx.EVT_BUTTON, self.onPress)

        sizer = wx.BoxSizer(wx.VERTICAL)
        sizer.Add(logText, 1, wx.EXPAND|wx.ALL, 5)
        sizer.Add(btn, 0, wx.ALL, 5)
        self.SetSizer(sizer)

        txtHandler = CustomConsoleHandler(logText)
        self.logger.addHandler(txtHandler)

    def onPress(self, event):
        """
        按下按钮时，记录一些消息
        """
        self.logger.error("错误！威尔·罗宾逊！")
        self.logger.info("信息性消息")

class MyFrame(wx.Frame):
    """"""
    def __init__(self):
        """构造函数"""
        wx.Frame.__init__(self, None, title="日志测试")
        panel = MyPanel(self)
        self.logger = logging.getLogger("wxApp")
        self.Show()

def main():
    """
    运行程序
    """
    dictLogConfig = {
        "version":1,
        "handlers":{
            "fileHandler":{
                "class":"logging.FileHandler",
                "formatter":"myFormatter",
                "filename":"test.log"
            },
            "consoleHandler":{
                "class":"logging.StreamHandler",
                "formatter":"myFormatter"
            }
        },
        "loggers":{
            "wxApp":{
                "handlers":["fileHandler", "consoleHandler"],
                "level":"INFO",
            }
        },
        "formatters":{
            "myFormatter":{
                "format":"%(asctime)s - %(name)s - %(levelname)s - %(message)s"
            }
        }
    }
    logging.config.dictConfig(dictLogConfig)
    logger = logging.getLogger("wxApp")
    logger.info("这条消息来自 main！")

    app = wx.App(False)
    frame = MyFrame()
    app.MainLoop()

if __name__ == "__main__":
    main()
```

### 工作原理

请注意，我最终使用了 Python 的 `logging.config` 模块。`dictConfig` 方法是在 Python 2.7 中添加的。基本上，你可以在字典中设置日志处理器、格式化程序等，然后将其传递给 `logging.config`。如果你运行这段代码，你会注意到前几条消息会输出到标准输出和日志文件，但不会输出到文本控件。在面板类的 `__init__` 方法末尾，我们添加了自定义处理器，从这时起，日志消息开始被重定向到文本控件。你可以按下按钮来查看效果！

图 17-1 展示了在我机器上的运行效果。

![A459092_1_En_17_Fig1_HTML.jpg](img/A459092_1_En_17_Fig1_HTML.jpg)

图 17-1 将日志重定向到文本控件

请注意，在截图中你可以看到日志同时输出到标准输出和我们的文本控件。你应该会在终端和日志文件中看到类似以下内容：

*   2016-11-30 14:04:35,026 - wxApp - INFO - 这条消息来自 main！
*   2016-11-30 14:04:35,026 - wxApp - INFO - 来自 MyPanel __init__ 的测试
*   2016-11-30 14:04:38,261 - wxApp - ERROR - 错误！威尔·罗宾逊！

至此，你已经知道如何将 Python 的日志方法重定向到 wxPython 控件，特别是 `wx.TextCtrl`。当你希望将应用程序的输出保存到文件，同时又能在应用程序中“实时”查看时，这会非常方便。在下一个方案中，我们将学习如何将标准输出也重定向到 `wx.TextCtrl`！

## 方案 17-2：重定向 stdout/stderr

### 问题

使用 wxPython 时一个相当常见的用例是需要将标准输出或标准错误重定向到文本控件。你可能会发现自己用 wxPython 启动了一个单独的应用程序，但希望实时捕获其输出。这是一个相当普遍的需求，我也遇到过很多次。有几种不同的方法可以重定向标准输出。在本方案中，我们将介绍最常见的两种。

### 解决方案——线程安全方法

我们需要的第一段代码是一个类，用于模拟 TextCtrl 的写入应用程序编程接口（API）。

以下是一个相当标准的示例：

```python
class RedirectText(object):
    def __init__(self, my_text_ctrl):
        self.out = my_text_ctrl

    def write(self,string):
        self.out.WriteText(string)
```

请注意，这个类中只有一个方法（当然，除了初始化方法之外）。它允许我们将标准输出或标准错误中的文本写入文本控件。需要指出的是，`write` 方法不是线程安全的。如果你想从线程中重定向文本，请将 `write` 语句修改如下：

```python
def write(self, string):
    wx.CallAfter(self.out.WriteText, string)
```

`wx.CallAfter` 方法在 wxPython 中是线程安全的。如果你愿意，也可以使用 `wx.CallLater` 或 `wx.PostEvent`。

现在我们已经知道将标准输出文本写入 `TextCtrl` 需要什么，接下来让我们编写一些代码来实际演示如何连接所有部分。你需要将以下代码添加到包含我们刚刚编写的类的文件中。运行代码时，你将看到一个如下所示的应用程序：

```python
import sys
import wx

class RedirectText(object):
    def __init__(self, my_text_ctrl):
        self.out = my_text_ctrl

    def write(self,string):
        wx.CallAfter(self.out.WriteText, string)

class MyForm(wx.Frame):
    def __init__(self):
        wx.Frame.__init__(self, None, title="wxPython 重定向教程")

        # 添加面板以确保在所有平台上显示正确
        panel = wx.Panel(self, wx.ID_ANY)
        log = wx.TextCtrl(panel, wx.ID_ANY, size=(300,100),
                          style = wx.TE_MULTILINE|wx.TE_READONLY|wx.HSCROLL)
        btn = wx.Button(panel, wx.ID_ANY, '按我！')
        self.Bind(wx.EVT_BUTTON, self.onButton, btn)

        # 将控件添加到尺寸器中
        sizer = wx.BoxSizer(wx.VERTICAL)
        sizer.Add(log, 1, wx.ALL|wx.EXPAND, 5)
        sizer.Add(btn, 0, wx.ALL|wx.CENTER, 5)
        panel.SetSizer(sizer)

        # 在此处重定向文本
        redir = RedirectText(log)
        sys.stdout = redir

    def onButton(self, event):
        print("你按下了按钮！")

if __name__ == "__main__":
    app = wx.App(False)
    frame = MyForm().Show()
    app.MainLoop()
```

### 工作原理

在上述代码中，我创建了一个只读的多行文本控件和一个按钮，按钮的唯一用途是将一些文本输出到 stdout。我将它们添加到一个 BoxSizer 中，以防止控件相互堆叠，并更好地处理框架的尺寸调整。接着，我通过将文本控件的实例传递给 RedirectText 类来实例化它。最后，我将 stdout 设置为 RedirectText 实例 redir（即 `sys.stdout=redir`）。

如果你还想重定向 stderr，只需在 `sys.stdout=redir` 的下一行添加 `sys.stderr=redir` 即可。

这个示例还可以进行改进，例如对来自 stdout 和 stderr 的消息进行颜色编码（或添加前缀），但我将把这个作为练习留给读者。

### 解决方案——非线程安全方法

如果你不需要担心线程向 TextCtrl 写入内容，那么你可以简化代码，因为 TextCtrl 有自己的 write 方法。这意味着你不需要一个遵循 TextCtrl 写入 API 的类。然而，这有一定的局限性，因为 write 方法不再被封装在 wxPython 的线程安全方法 `wx.CallAfter` 中。让我们深入探讨一下代码。

```python
# wxPython Classic
import sys
import wx

class MyForm(wx.Frame):
    def __init__(self):
        wx.Frame.__init__(self, None,
                          title="wxPython 重定向教程")

        # 添加面板以确保在所有平台上显示正确
        panel = wx.Panel(self, wx.ID_ANY)
        style = wx.TE_MULTILINE|wx.TE_READONLY|wx.HSCROLL
        log = wx.TextCtrl(panel, wx.ID_ANY, size=(300,100),
                          style=style)
        btn = wx.Button(panel, wx.ID_ANY, '按我！')
        self.Bind(wx.EVT_BUTTON, self.onButton, btn)

        # 将控件添加到 sizer
        sizer = wx.BoxSizer(wx.VERTICAL)
        sizer.Add(log, 1, wx.ALL|wx.EXPAND, 5)
        sizer.Add(btn, 0, wx.ALL|wx.CENTER, 5)
        panel.SetSizer(sizer)

        # 在此处重定向文本
        sys.stdout = log

    def onButton(self, event):
        print("你按下了按钮！")

if __name__ == "__main__":
    app = wx.App(False)
    frame = MyForm().Show()
    app.MainLoop()
```

请注意，上述代码不再引用 RedirectText 类，因为我们不再需要它。我很确定，如果你想使用线程，这样做将不是线程安全的。你需要像之前提到的那样，以类似的方式重写 TextCtrl 的 write 方法，以确保其安全性。特别感谢我博客（[`www.blog.pythonlibrary.org/`](http://www.blog.pythonlibrary.org/)）的一位读者 carandraug 向我指出了这一点。

这段代码在 wxPython 4 中无法工作，因为 `wx.TextCtrl` 不再有 `write()` 方法。因此，让我们编写一个适用于 Phoenix 的版本！

```python
# wxPython 4
import sys
import wx

class MyCustomTextCtrl(wx.TextCtrl):
    def __init__(self, *args, **kwargs):
        """
        初始化文本控件
        """
        wx.TextCtrl.__init__(self, *args, **kwargs)

    def write(self, text):
        self.WriteText(text)

class MyForm(wx.Frame):
    def __init__(self):
        wx.Frame.__init__(self, None,
                          title="wxPython 重定向教程")

        # 添加面板以确保在所有平台上显示正确
        panel = wx.Panel(self, wx.ID_ANY)
        style = wx.TE_MULTILINE|wx.TE_READONLY|wx.HSCROLL
        log = MyCustomTextCtrl(panel, wx.ID_ANY, size=(300,100),
                               style=style)
        btn = wx.Button(panel, wx.ID_ANY, '按我！')
        self.Bind(wx.EVT_BUTTON, self.onButton, btn)

        # 将控件添加到 sizer
        sizer = wx.BoxSizer(wx.VERTICAL)
        sizer.Add(log, 1, wx.ALL|wx.EXPAND, 5)
        sizer.Add(btn, 0, wx.ALL|wx.CENTER, 5)
        panel.SetSizer(sizer)

        # 在此处重定向文本
        sys.stdout = log

    def onButton(self, event):
        print("你按下了按钮！")

if __name__ == "__main__":
    app = wx.App(False)
    frame = MyForm().Show()
    app.MainLoop()
```

要制作一个适用于 Phoenix 的版本，我们需要继承 `wx.TextCtrl` 并创建我们自己的 `write()` 方法。原因是我们希望自定义文本控件的行为类似于文件对象。这样我们就可以正确地将 stdout 重定向到它。如果你按照这个示例操作，那么这段代码应该与之前 Classic 示例中的代码工作方式相同。

本秘籍提供了一些很棒的信息。在这里，我们学习了如何以线程安全和非线程安全的方式重定向 stdout。我曾参与过几个需要重定向 stdout 的项目，本秘籍中的方法对我来说一直很有效。你可以利用这里的信息，结合之前的秘籍，将 stdout 重定向到你的控件和日志文件中。

## 秘籍 17-3. 如何使用剪贴板

### 问题

每个经常使用电脑的人都知道他们可以复制和粘贴文本。他们可能不知道的是，当你复制内容时，它会进入一个称为“剪贴板”的位置。大多数程序都提供某种形式的剪贴板访问，无论是仅在程序内部，还是系统剪贴板，后者允许将项目复制到其他应用程序。wxPython GUI 工具包也提供了剪贴板访问，你可以用它来在程序内部复制文本，甚至可以复制到系统剪贴板。你还可以将图像复制到剪贴板。在本教程中（见图 17-2），我们将了解如何在你的代码中实现这一点。

### 解决方案

![A459092_1_En_17_Fig2_HTML.jpg](img/A459092_1_En_17_Fig2_HTML.jpg)

图 17-2

使用剪贴板

我们将通过一个非常简单的示例来学习如何使用剪贴板。以下代码包含两个按钮，一个按钮复制添加到文本控件中的任何文本，然后你可以将其粘贴到其他地方，例如文本框、搜索引擎或任何地方。另一个按钮也复制到剪贴板，然后在刷新数据后关闭应用程序。这旨在使数据在应用程序关闭后仍可在系统剪贴板中使用。两者在 Windows 上都能很好地工作，但 `wxGTK`（即 Linux 版本）在后一种情况下不起作用。请查看错误报告以获取更多信息，看看自编写以来是否已解决。

无论如何，让我们看看代码！

```python
import wx
class ClipboardPanel(wx.Panel):
    """"""
    def __init__(self, parent):
        """Constructor"""
        wx.Panel.__init__(self, parent)
        lbl = wx.StaticText(self, label="输入要复制到剪贴板的文本：")
        self.text = wx.TextCtrl(self, style=wx.TE_MULTILINE)
        copyBtn = wx.Button(self, label="复制")
        copyBtn.Bind(wx.EVT_BUTTON, self.onCopy)
        copyFlushBtn = wx.Button(self, label="复制并刷新")
        copyFlushBtn.Bind(wx.EVT_BUTTON, self.onCopyAndFlush)
        sizer = wx.BoxSizer(wx.VERTICAL)
        sizer.Add(lbl, 0, wx.ALL, 5)
        sizer.Add(self.text, 1, wx.EXPAND)
        sizer.Add(copyBtn, 0, wx.ALL|wx.CENTER, 5)
        sizer.Add(copyFlushBtn, 0, wx.ALL|wx.CENTER, 5)
        self.SetSizer(sizer)
    def onCopy(self, event):
        """"""
        self.dataObj = wx.TextDataObject()
        self.dataObj.SetText(self.text.GetValue())
        if wx.TheClipboard.Open():
            wx.TheClipboard.SetData(self.dataObj)
            wx.TheClipboard.Close()
        else:
            wx.MessageBox("无法打开剪贴板", "错误")
    def onCopyAndFlush(self, event):
        """
        复制到剪贴板并关闭应用程序
        """
        self.dataObj = wx.TextDataObject()
        self.dataObj.SetText(self.text.GetValue())
        if wx.TheClipboard.Open():
            wx.TheClipboard.SetData(self.dataObj)
            wx.TheClipboard.Flush()
        else:
            wx.MessageBox("无法打开剪贴板", "错误")
        self.GetParent().Close()
class ClipboardFrame(wx.Frame):
    """"""
    def __init__(self):
        """Constructor"""
        wx.Frame.__init__(self, None, title="剪贴板教程")
        panel = ClipboardPanel(self)
        self.Show()
if __name__ == "__main__":
    app = wx.App(False)
    frame = ClipboardFrame()
    app.MainLoop()
```

### 工作原理

你可能已经猜到，这段脚本的核心在于按钮事件处理程序。主要部分是 `wx.TextDataObject`，它将存储文本控件中的数据。接着我们尝试打开剪贴板。如果成功，我们将文本添加到剪贴板，然后关闭它。此时数据已可供粘贴。第二个事件处理程序执行相同的操作，但它会刷新到剪贴板，而不仅仅是关闭它。如果你想复制位图，则需要使用 `wx.BitmapDataObject` 并将其传递给 `wx.Bitmap` 对象。除此之外，其余部分相同。

注意

复制并刷新的方法可能并非在所有操作系统上都有效。例如，它在 Windows 7 上运行良好，但在 Xubuntu 14.04 上则不行。

剪贴板非常方便，我知道我在使用电脑时几乎是无意识地使用它。因此，当它失效时，会让人非常沮丧。幸运的是，让你的应用程序在 `wxPython` 中与剪贴板配合工作是非常容易的。所以现在你知道如何避免用户在使用你的应用程序时遇到剪贴板问题了。