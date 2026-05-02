# 运行程序
if __name__ == "__main__":
app = wx.App()
frame = MyForm().Show()
app.MainLoop()
```

在 `__init__` 方法中，我添加了一个以按钮对象为键的字典。字典的值包括定时器编号、定时器对象以及定时器事件之间的间隔秒数（严格来说是毫秒）。接着，我更新了按钮事件处理器，通过事件的 `GetEventObject` 方法获取按钮对象，然后利用该对象作为字典的键提取对应的值。这样我就可以使用之前重构示例中相同的技巧，即检查定时器是否正在运行。

至此，你应该已经很好地掌握了如何在代码中使用 `wx.Timer`。这是一种在特定时间间隔触发事件的非常简单且可靠的方法。我在许多项目中都使用过定时器对象。一个很好的例子是，在我编写的一个邮件提醒程序中，需要检查更新时，我就用定时器定期检查邮箱，看是否有新邮件，并在收到新邮件时发出提醒。

# 17. 重定向文本

## 方案 17-1：将 Python 的日志模块重定向到 TextCtrl

### 问题

我经常从阅读 wxPython Google 群组或 StackOverflow 中获得有趣的灵感。有一天，我看到有人询问如何让 Python 的日志模块将输出同时写入文件和 `TextCtrl`。事实证明，你需要创建一个自定义的日志处理器来实现这一点。起初，我尝试使用普通的 `StreamHandler`，并通过 `sys` 模块（`sys.stdout`）将标准输出重定向到文本控件，但这只能重定向我的 `print` 语句，而无法重定向日志消息。

### 解决方案

幸运的是，在 wxPython 中实现这一点并不困难。让我们看看我最终得到的代码。

```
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

图 17-1

将日志重定向到文本控件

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

```
class RedirectText(object):
def __init__(self, my_text_ctrl):
self.out = my_text_ctrl
def write(self,string):
self.out.WriteText(string)
```

请注意，这个类中只有一个方法（当然，除了初始化方法之外）。它允许我们将标准输出或标准错误中的文本写入文本控件。需要指出的是，`write` 方法不是线程安全的。如果你想从线程中重定向文本，请将 `write` 语句修改如下：

```
def write(self, string):
wx.CallAfter(self.out.WriteText, string)
```

`wx.CallAfter` 方法在 wxPython 中是线程安全的。如果你愿意，也可以使用 `wx.CallLater` 或 `wx.PostEvent`。

现在我们已经知道将标准输出文本写入 `TextCtrl` 需要什么，接下来让我们编写一些代码来实际演示如何连接所有部分。你需要将以下代码添加到包含我们刚刚编写的类的文件中。运行代码时，你将看到一个如下所示的应用程序：

```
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

