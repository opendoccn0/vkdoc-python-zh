# 4. 发布-订阅模式

## 技巧 4-1. Pubsub 简介

### 问题

发布-订阅（PubSub）模式是计算机科学中一种常见的设计模式，用于在应用程序的不同部分之间进行通信。其基本思想是创建一个或多个监听器，这些监听器被称为订阅者。订阅者会监听特定的消息类型，你可以通过发布者发送这些消息。

`wxPython` GUI 工具包在 `wx.lib.pubsub` 中包含了发布-订阅模式的一个实现。

### 解决方案

我总觉得实际编写一些代码，看看这些不同部分是如何协同工作的，会很有帮助。那么，让我们继续编写一些简单的代码，看看是否能理解其中的逻辑。

```python
import wx
from wx.lib.pubsub import pub
class OtherFrame(wx.Frame):
""""""
def __init__(self):
"""构造函数"""
wx.Frame.__init__(self, None, wx.ID_ANY, "次要窗口")
panel = wx.Panel(self)
msg = "输入要发送到主窗口的消息"
instructions = wx.StaticText(panel, label=msg)
self.msgTxt = wx.TextCtrl(panel, value="")
closeBtn = wx.Button(panel, label="发送并关闭")
closeBtn.Bind(wx.EVT_BUTTON, self.onSendAndClose)
sizer = wx.BoxSizer(wx.VERTICAL)
flags = wx.ALL|wx.CENTER
sizer.Add(instructions, 0, flags, 5)
sizer.Add(self.msgTxt, 0, flags, 5)
sizer.Add(closeBtn, 0, flags, 5)
panel.SetSizer(sizer)
def onSendAndClose(self, event):
"""
发送消息并关闭窗口
"""
msg = self.msgTxt.GetValue()
pub.sendMessage("panelListener", message=msg)
pub.sendMessage("panelListener", message="test2", arg2="第二个参数！")
self.Close()
class MyPanel(wx.Panel):
""""""
def __init__(self, parent):
"""构造函数"""
wx.Panel.__init__(self, parent)
pub.subscribe(self.myListener, "panelListener")
btn = wx.Button(self, label="打开窗口")
btn.Bind(wx.EVT_BUTTON, self.onOpenFrame)
def myListener(self, message, arg2=None):
"""
监听器函数
"""
print("收到以下消息：" + message)
if arg2:
print("收到另一个参数：" + str(arg2))
def onOpenFrame(self, event):
"""
打开次要窗口
"""
frame = OtherFrame()
frame.Show()
class MyFrame(wx.Frame):
""""""
def __init__(self):
"""构造函数"""
wx.Frame.__init__(self, None, title="新版 PubSub API 教程")
panel = MyPanel(self)
self.Show()
if __name__ == "__main__":
app = wx.App(False)
frame = MyFrame()
app.MainLoop()
```

### 工作原理

正如我们已经讨论过的，导入方式有所不同。让我们看看还有什么变化。在面板类中，我们按如下方式创建了一个监听器：

```python
pub.subscribe(self.myListener, "panelListener")
```

`myListener` 方法可以接受一个或多个参数。在这里，我们将其设置为始终需要一个参数（`message`）和一个可选参数（`arg2`）。接下来，我们转向 `OtherFrame` 类，需要查看 `onSendAndClose` 方法。在这个方法中，我们发现它发送了两条消息。

```python
msg = self.msgTxt.GetValue()
pub.sendMessage("panelListener", message=msg)
pub.sendMessage("panelListener", message="test2", arg2="第二个参数！")
self.Close()
```

第一条只发送了必需的信息，而第二条则同时发送了必需和可选信息。你会注意到，新的应用程序编程接口（API）要求使用显式的关键字参数。如果你将第一个 `sendMessage` 命令改为 `pub.sendMessage("panelListener", msg)`，将会收到一个 `TypeError` 异常。

现在你已经了解了如何在 `wxPython` 应用中使用 `PubSub` 的基础知识。我想指出的是，`PubSub` 不是线程安全的，所以请务必牢记这一点。如果你在线程中使用 `PubSub`，则需要使用线程安全的方法，例如 `wx.CallAfter` 或 `wx.PostEvent`，来向你的监听器发布消息，而无需担心代码中出现奇怪的错误。我在我的程序中经常使用 `PubSub`，发现它非常有用。

## 技巧 4-2. 使用 PyDispatcher 替代 PubSub

### 问题

在之前的技巧中，我们学习了如何使用 `wxPython` 内置的 `PubSub` 版本在应用程序内发送消息。现在，我们将学习一个名为 `PyDispatcher` 的 `PubSub` 替代方案。它遵循与 `PubSub` 模块相同的发布-订阅理念。让我们来看看！

### 解决方案

![A459092_1_En_4_Fig1_HTML.jpg](img/A459092_1_En_4_Fig1_HTML.jpg)

图 4-1

`PyDispatcher` 示例应用

首先，你需要获取 `PyDispatcher` 并将其安装到你的系统上。如果你安装了 `pip`，可以执行以下操作：

```bash
pip install PyDispatcher
```

否则，请前往该项目的 `sourceforge` 页面并从那里下载。在 `wxPython` 中使用 `PubSub` 的好处之一是它已经包含在标准的 `wxPython` 发行版中。但是，如果你想在 `wxPython` 之外使用 `PubSub`，则必须下载其独立的代码库并进行安装。许多开发者不喜欢下载比他们需要的更多的依赖项。

不管怎样，既然我们已经有了 `PyDispatcher`，让我们将 `PubSub` 的代码移植过来，看看最终结果如何！

```python
import wx
from pydispatch import dispatcher
class OtherFrame(wx.Frame):
""""""
def __init__(self):
"""构造函数"""
wx.Frame.__init__(self, None, wx.ID_ANY, "次要窗口")
panel = wx.Panel(self)
msg = "输入要发送到主窗口的消息"
instructions = wx.StaticText(panel, label=msg)
self.msgTxt = wx.TextCtrl(panel, value="")
closeBtn = wx.Button(panel, label="发送并关闭")
closeBtn.Bind(wx.EVT_BUTTON, self.onSendAndClose)
sizer = wx.BoxSizer(wx.VERTICAL)
flags = wx.ALL|wx.CENTER
sizer.Add(instructions, 0, flags, 5)
sizer.Add(self.msgTxt, 0, flags, 5)
sizer.Add(closeBtn, 0, flags, 5)
panel.SetSizer(sizer)
def onSendAndClose(self, event):
"""
发送消息并关闭窗口
"""
msg = self.msgTxt.GetValue()
dispatcher.send("panelListener", message=msg)
dispatcher.send("panelListener", message="test2", arg2="第二个参数！")
self.Close()
class MyPanel(wx.Panel):
""""""
def __init__(self, parent):
"""构造函数"""
wx.Panel.__init__(self, parent)
dispatcher.connect(self.myListener, signal="panelListener",
sender=dispatcher.Any)
btn = wx.Button(self, label="打开窗口")
btn.Bind(wx.EVT_BUTTON, self.onOpenFrame)
def myListener(self, message, arg2=None):
"""
监听器函数
"""
print("收到以下消息：" + message)
if arg2:
print("收到另一个参数：" + str(arg2))
def onOpenFrame(self, event):
"""
打开次要窗口
"""
frame = OtherFrame()
frame.Show()
class MyFrame(wx.Frame):
""""""
def __init__(self):
"""构造函数"""
wx.Frame.__init__(self, None, title="PyDispatcher 教程")
panel = MyPanel(self)
self.Show()
if __name__ == "__main__":
app = wx.App(False)
frame = MyFrame()
app.MainLoop()
```

### 工作原理

让我们稍微分解一下。首先，我们从 `pydispatch` 包中导入 `dispatcher`。然后，我们修改 `OtherFrame` 的 `onSendAndClose` 方法，使其能够向我们的面板监听器发送消息。以下是我们需要修改的第一部分：

```python
def onSendAndClose(self, event):
"""
发送消息并关闭窗口
"""
msg = self.msgTxt.GetValue()
dispatcher.send("panelListener", message=msg)
dispatcher.send("panelListener", message="test2", arg2="第二个参数！")
self.Close()
```

接下来，我们需要修改 `MyPanel` 类来设置我们的新监听器：

```python
dispatcher.connect(self.myListener, signal="panelListener",
sender=dispatcher.Any)
```

这段代码告诉 `pydispatcher` 监听任何发送 `panelListener` 信号的发送者。如果它收到该信号，就会调用面板的 `myListener` 方法。这是一个相当简单的改动。

正如我在开头提到的，`PyDispatcher` 包遵循与 `PubSub` 包相同的理念，只是在底层实现方式上略有不同。我个人喜欢 `PubSub`，因为它的一个版本包含在 `wxPython` 中，所以我无需额外的依赖项。但是，你应该查看两者的 `API`，以确定在编程时哪个对你来说更有意义。有时，拥有一个更好的 `API` 是值得付出额外依赖的代价的。