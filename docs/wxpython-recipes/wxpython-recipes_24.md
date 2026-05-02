# 16. 线程与定时器

## 配方 16-1\. 如何从线程更新进度条

### 问题

如果你经常在 Python 中使用 GUI（图形用户界面），你就会知道时不时需要执行一些长时间运行的过程。当然，如果你像命令行程序那样做，那么你将会大吃一惊。在大多数情况下，你最终会阻塞 GUI 的事件循环，用户会看到你的程序卡死。所有 Python GUI 工具包（包括 Tkinter、PyQt 或 wxPython）都是如此。如何避免此类问题呢？当然是在另一个线程或进程中启动任务！在本章中，我们将研究如何使用 wxPython 和 Python 的 `threading` 模块来实现这一点。



在 wxPython 世界中，有三种相关的“线程安全”方法。如果你在更新用户界面时没有使用这三种方法之一，那么你可能会遇到奇怪的问题。有时你的 GUI 能正常工作，而其他时候，它会在没有明显原因的情况下导致 Python 崩溃，因此需要使用这些线程安全方法：`wx.PostEvent`、`wx.CallAfter` 和 `wx.CallLater`。根据 wxPython 的创建者 Robin Dunn 的说法，`wx.CallAfter` 使用 `wx.PostEvent` 向应用程序对象发送一个事件。应用程序会有一个绑定到该事件的事件处理器，并在收到事件后根据程序员编写的代码做出反应。据我理解，`wx.CallLater` 在调用 `wx.CallAfter` 时指定了一个时间限制，这样你就可以告诉它在发送事件之前等待多长时间。

Robin Dunn 还指出，Python 的全局解释器锁（GIL）会阻止多个线程同时执行 Python 字节码，这可能会限制你的程序利用多少 CPU（中央处理器）核心。另一方面，他也提到“wxPython 在调用 wx API 时会释放 GIL，以便其他线程可以在那时运行。”换句话说，在多核机器上使用线程时，你的实际效果可能会有所不同。我发现这个讨论既有趣又令人困惑。

无论如何，就这三种 wx 方法而言，这意味着 `wx.CallLater` 是最高级的线程安全方法，其次是 `wx.CallAfter`，而 `wx.PostEvent` 是最底层的。在下面的示例中，你将看到如何使用 `wx.CallAfter` 和 `wx.PostEvent` 来更新你的 wxPython 程序。

### 适用于 wxPython 2.8.12 及更早版本的解决方案

在 wxPython 邮件列表中，你会看到专家们告诉其他人使用 `wx.CallAfter` 配合 PubSub 从另一个线程与他们的 wxPython 应用程序通信。我可能也告诉过别人这样做。所以在下面的示例中，这正是我们要做的。请注意，这段代码使用的是旧版本的 PubSub，因此它只适用于 wxPython 2.8.12 或更早版本。

```

# wxPython 2.8.12
import time
import wx
from threading import Thread
from wx.lib.pubsub import Publisher
class TestThread(Thread):
"""测试工作线程类。"""
def __init__(self):
"""初始化工作线程类。"""
Thread.__init__(self)
self.daemon = True
self.start()    # 启动线程
def run(self):
"""运行工作线程。"""

# 这是在新线程中执行的代码。
for i in range(6):
time.sleep(10)
wx.CallAfter(self.postTime, i)
time.sleep(5)
wx.CallAfter(Publisher().sendMessage, "update", "线程结束！")
def postTime(self, amt):
"""
向 GUI 发送时间
"""
amtOfTime = (amt + 1) * 10
Publisher().sendMessage("update", amtOfTime)
class MyForm(wx.Frame):
def __init__(self):
wx.Frame.__init__(self, None, wx.ID_ANY, "教程")

# 添加一个面板，使其在所有平台上看起来都正确
panel = wx.Panel(self, wx.ID_ANY)
self.displayLbl = wx.StaticText(panel,
label="自线程启动以来的时间将显示在此处")
self.btn = btn = wx.Button(panel, label="启动线程")
btn.Bind(wx.EVT_BUTTON, self.onButton)
sizer = wx.BoxSizer(wx.VERTICAL)
sizer.Add(self.displayLbl, 0, wx.ALL|wx.CENTER, 5)
sizer.Add(btn, 0, wx.ALL|wx.CENTER, 5)
panel.SetSizer(sizer)

# 创建一个 pubsub 接收器
Publisher().subscribe(self.updateDisplay, "update")
def onButton(self, event):
"""
运行线程
"""
TestThread()
self.displayLbl.SetLabel("线程已启动！")
btn = event.GetEventObject()
btn.Disable()
def updateDisplay(self, msg):
"""
从线程接收数据并更新显示
"""
t = msg.data
if isinstance(t, int):
self.displayLbl.SetLabel("自线程启动以来的时间：%s 秒" % t)
else:
self.displayLbl.SetLabel("%s" % t)
self.btn.Enable()

# 运行程序
if __name__ == "__main__":
app = wx.App(False)
frame = MyForm().Show()
app.MainLoop()
```

### 工作原理

我们将使用 Python 的 `time` 模块来模拟长时间运行的过程。不过，你可以随意用更好的东西替换它。在实际示例中，我使用一个线程来打开 Adobe Reader 并将 PDF 发送到打印机。这看起来可能没什么特别的，但当我没有使用线程时，我的应用程序中的打印按钮会在文档发送到打印机时一直卡住，而我的 GUI 也会一直挂起，直到打印完成。即使是一两秒的延迟，用户也能察觉到！

无论如何，让我们看看这是如何工作的。在我们的线程类（在下面的代码中重现）中，我们重写了 `run` 方法，使其执行我们想要的操作。这个线程在我们实例化它时启动，因为我们在它的 `__init__` 方法中调用了 `self.start()`。在 `run` 方法中，我们循环 6 次，每次迭代之间休眠十秒，然后使用 `wx.CallAfter` 和 PubSub 更新我们的用户界面。当循环结束时，我们向应用程序发送一条最终消息，让用户知道发生了什么。

```
class TestThread(Thread):
"""测试工作线程类。"""
def __init__(self):
"""初始化工作线程类。"""
Thread.__init__(self)
self.daemon = True
self.start()    # 启动线程
def run(self):
"""运行工作线程。"""

# 这是在新线程中执行的代码。
for i in range(6):
time.sleep(10)
wx.CallAfter(self.postTime, i)
time.sleep(5)
wx.CallAfter(Publisher().sendMessage, "update", "线程结束！")
def postTime(self, amt):
"""
向 GUI 发送时间
"""
amtOfTime = (amt + 1) * 10
Publisher().sendMessage("update", amtOfTime)
```

请注意，在我们的 wxPython 代码中，我们使用按钮事件处理器启动线程。我们还禁用了该按钮，以免意外启动额外的线程。如果我们同时运行多个线程，并且 UI 在任务尚未完成时随机显示“已完成”，那将会非常混乱。不过，这对读者来说是一个很好的练习。你可以显示线程的 PID（进程 ID），这样就能知道哪个是哪个……并且你可能希望将这些信息输出到一个滚动文本控件中，以便查看各个线程的活动。

这里最后一个有趣的部分可能是 PubSub 接收器及其事件处理器。

```
def updateDisplay(self, msg):
"""
从线程接收数据并更新显示
"""
t = msg.data
if isinstance(t, int):
self.displayLbl.SetLabel("自线程启动以来的时间：%s 秒" % t)
else:
self.displayLbl.SetLabel("%s" % t)
self.btn.Enable()
```

看到我们如何从线程中提取消息并用它来更新显示了吗？我们还根据接收到的数据类型来决定向用户显示什么内容。很酷，对吧？

### 适用于 wxPython 3 及更新版本的解决方案

你可能还记得之前的配方，PubSub 模块在 wxPython 2.9 中发生了变化，因此上一节中的代码不适用于当前版本的 wxPython。所以让我们稍微更新一下代码，使其适用于 wxPython 3.0 Classic 和 wxPython 4。

```

# wxPython 3.0 及更新版本
import time
import wx
from threading import Thread
from wx.lib.pubsub import pub
class TestThread(Thread):
"""测试工作线程类。"""
def __init__(self):
"""初始化工作线程类。"""
Thread.__init__(self)
self.start()    # 启动线程
def run(self):
"""运行工作线程。"""

# 这是在新线程中执行的代码。
for i in range(6):
time.sleep(2)
wx.CallAfter(self.postTime, i)
time.sleep(5)
wx.CallAfter(pub.sendMessage, "update", msg="线程结束！")
def postTime(self, amt):
"""
向 GUI 发送时间
"""
amtOfTime = (amt + 1) * 10
pub.sendMessage("update", msg=amtOfTime)
class MyForm(wx.Frame):
def __init__(self):
wx.Frame.__init__(self, None, wx.ID_ANY, "教程")

# 添加一个面板，使其在所有平台上看起来都正确
panel = wx.Panel(self, wx.ID_ANY)
self.displayLbl = wx.StaticText(panel,
label="自线程启动以来的时间将显示在此处")
self.btn = btn = wx.Button(panel, label="启动线程")
btn.Bind(wx.EVT_BUTTON, self.onButton)
sizer = wx.BoxSizer(wx.VERTICAL)
sizer.Add(self.displayLbl, 0, wx.ALL|wx.CENTER, 5)
sizer.Add(btn, 0, wx.ALL|wx.CENTER, 5)
panel.SetSizer(sizer)



# 创建一个 pubsub 接收器
pub.subscribe(self.updateDisplay, "update")
def onButton(self, event):
"""
运行线程
"""
TestThread()
self.displayLbl.SetLabel("线程已启动！")
btn = event.GetEventObject()
btn.Disable()
def updateDisplay(self, msg):
"""
从线程接收数据并更新显示
"""
t = msg
if isinstance(t, int):
self.displayLbl.SetLabel("线程启动后经过的时间：%s 秒" % t)
else:
self.displayLbl.SetLabel("%s" % t)
self.btn.Enable()

# 运行程序
if __name__ == "__main__":
app = wx.App(False)
frame = MyForm().Show()
app.MainLoop()
```

### 工作原理

请注意，我们最终只是导入了 `pub`，并将所有对 `Publisher()` 的引用替换为 `pub`。我们还稍微修改了 `sendMessage` 调用，需要使用与订阅者调用的函数相匹配的关键字参数来调用它。这些都是微小的改动，但对于让它们在更新版本的 wxPython 中正常工作来说是必要的。现在，让我们深入一层，看看如何使用 `wx.PostEvent` 来实现同样的功能。

## wx.PostEvent 与线程

以下代码基于 wxPython 维基上的一个示例。它比我们刚才看到的 `wx.CallAfter` 代码稍微复杂一些，但我相信我们能够理解它。

```
import time
import wx
from threading import Thread

# 定义线程完成的通知事件
EVT_RESULT_ID = wx.NewId()
def EVT_RESULT(win, func):
"""定义结果事件。"""
win.Connect(-1, -1, EVT_RESULT_ID, func)
class ResultEvent(wx.PyEvent):
"""用于携带任意结果数据的简单事件。"""
def __init__(self, data):
"""初始化结果事件。"""
wx.PyEvent.__init__(self)
self.SetEventType(EVT_RESULT_ID)
self.data = data
class TestThread(Thread):
"""测试工作线程类。"""
def __init__(self, wxObject):
"""初始化工作线程类。"""
Thread.__init__(self)
self.wxObject = wxObject
self.start()    # 启动线程
def run(self):
"""运行工作线程。"""

# 这是在新线程中执行的代码。
for i in range(6):
time.sleep(10)
amtOfTime = (i + 1) * 10
wx.PostEvent(self.wxObject, ResultEvent(amtOfTime))
time.sleep(5)
wx.PostEvent(self.wxObject, ResultEvent("线程已结束！"))
class MyForm(wx.Frame):
def __init__(self):
wx.Frame.__init__(self, None, wx.ID_ANY, "教程")

# 添加面板以确保在所有平台上显示正确
panel = wx.Panel(self, wx.ID_ANY)
self.displayLbl = wx.StaticText(panel, label="线程启动后经过的时间将显示在此处")
self.btn = btn = wx.Button(panel, label="启动线程")
btn.Bind(wx.EVT_BUTTON, self.onButton)
sizer = wx.BoxSizer(wx.VERTICAL)
sizer.Add(self.displayLbl, 0, wx.ALL|wx.CENTER, 5)
sizer.Add(btn, 0, wx.ALL|wx.CENTER, 5)
panel.SetSizer(sizer)

# 为任何工作线程结果设置事件处理程序
EVT_RESULT(self, self.updateDisplay)
def onButton(self, event):
"""
运行线程
"""
TestThread(self)
self.displayLbl.SetLabel("线程已启动！")
btn = event.GetEventObject()
btn.Disable()
def updateDisplay(self, msg):
"""
从线程接收数据并更新显示
"""
t = msg.data
if isinstance(t, int):
self.displayLbl.SetLabel("线程启动后经过的时间：%s 秒" % t)
else:
self.displayLbl.SetLabel("%s" % t)
self.btn.Enable()

# 运行程序
if __name__ == "__main__":
app = wx.App(False)
frame = MyForm().Show()
app.MainLoop()
```

我们来稍微分解一下。对我来说，最令人困惑的是前三部分。

```

# 定义线程完成的通知事件
EVT_RESULT_ID = wx.NewId()
def EVT_RESULT(win, func):
"""定义结果事件。"""
win.Connect(-1, -1, EVT_RESULT_ID, func)
class ResultEvent(wx.PyEvent):
"""用于携带任意结果数据的简单事件。"""
def __init__(self, data):
"""初始化结果事件。"""
wx.PyEvent.__init__(self)
self.SetEventType(EVT_RESULT_ID)
self.data = data
```

`EVT_RESULT_ID` 是关键所在。它将线程与 `wx.PyEvent` 以及那个奇怪的 `EVT_RESULT` 函数连接起来。在 wxPython 代码中，我们将一个事件处理程序绑定到 `EVT_RESULT` 函数。这允许我们在线程中使用 `wx.PostEvent` 将事件发送到我们的自定义事件类 `ResultEvent`。这有什么作用呢？它通过触发我们绑定的那个自定义 `EVT_RESULT` 事件，将数据发送到 wxPython 程序。我希望这听起来合理。

一旦你理解了这一点，请继续往下读。准备好了吗？很好！你会注意到，我们的 `TestThread` 类与之前几乎相同，只是我们使用 `wx.PostEvent` 而不是 PubSub 来向 GUI 发送消息。我们 GUI 显示更新器中的应用程序编程接口（API）没有变化。我们仍然使用消息的 `data` 属性来提取我们想要的数据。仅此而已！

理想情况下，你现在已经知道如何在 wxPython 程序中使用基本的线程技术了。还有其他几种线程方法我们这里没有机会介绍，例如使用 `wx.Yield` 或队列。幸运的是，wxPython 维基对这些主题有很好的介绍，所以如果你对这些方法感兴趣，请务必查看下面的链接。

## 配方 16-2\. 如何从线程更新进度条

### 问题

一个相当常见的任务是需要定期更新进度条。在本配方中，我们将创建一个带有按钮的框架。当按下按钮时，它将启动一个包含进度条的对话框，并启动一个线程。该线程是一个虚拟线程，除了在 20 秒内每秒向对话框发送一次更新外，它不执行任何特定操作。然后对话框被销毁。

### 解决方案

让我们先看看如何使用 wxPython 2.8.12.1 来实现这个任务，尽管它已经很旧了，但仍然是 wxPython 的一个流行版本。

```
import time
import wx
from threading import Thread
from wx.lib.pubsub import Publisher
class TestThread(Thread):
"""测试工作线程类。"""
def __init__(self):
"""初始化工作线程类。"""
Thread.__init__(self)
self.daemon = True
self.start()    # 启动线程
def run(self):
"""运行工作线程。"""

# 这是在新线程中执行的代码。
for i in range(20):
time.sleep(0.25)
wx.CallAfter(Publisher().sendMessage, "update", "")
class MyProgressDialog(wx.Dialog):
""""""
def __init__(self):
"""构造函数"""
wx.Dialog.__init__(self, None, title="进度")
self.count = 0
self.progress = wx.Gauge(self, range=20)
sizer = wx.BoxSizer(wx.VERTICAL)
sizer.Add(self.progress, 0, wx.EXPAND)
self.SetSizer(sizer)

# 创建一个 pubsub 监听器
Publisher().subscribe(self.updateProgress, "update")
def updateProgress(self, msg):
"""
更新进度条
"""
self.count += 1
if self.count >= 20:
self.EndModal(0)
self.progress.SetValue(self.count)
class MyFrame(wx.Frame):
def __init__(self):
wx.Frame.__init__(self, None, title="进度条教程")

# 添加面板以确保在所有平台上显示正确
panel = wx.Panel(self, wx.ID_ANY)
self.btn = btn = wx.Button(panel, label="启动线程")
btn.Bind(wx.EVT_BUTTON, self.onButton)
sizer = wx.BoxSizer(wx.VERTICAL)
sizer.Add(btn, 0, wx.ALL|wx.CENTER, 5)
panel.SetSizer(sizer)
def onButton(self, event):
"""
运行线程
"""
btn = event.GetEventObject()
btn.Disable()
TestThread()
dlg = MyProgressDialog()
dlg.ShowModal()
dlg.Destroy()
btn.Enable()



# 运行程序
if __name__ == "__main__":
app = wx.App(False)
frame = MyFrame()
frame.Show()
app.MainLoop()
```

让我们花几分钟来分解这段代码。我们从底部开始看。`MyFrame` 类是首先被运行的。当你运行这个脚本时，你应该会看到类似图 16-1 中的屏幕画面。

![A459092_1_En_16_Fig1_HTML.jpg](img/A459092_1_En_16_Fig1_HTML.jpg)

图 16-1

进度条框架

正如你所见，这段代码所做的就是创建一个带有一个按钮的简单框架。如果你按下按钮，将会创建以下对话框，并启动一个新线程（见图 16-2）：

![A459092_1_En_16_Fig2_HTML.jpg](img/A459092_1_En_16_Fig2_HTML.jpg)

图 16-2

一个进度条对话框

让我们看看创建对话框的那部分代码。

```
class MyProgressDialog(wx.Dialog):
""""""
def __init__(self):
"""构造函数"""
wx.Dialog.__init__(self, None, title="Progress")
self.count = 0
self.progress = wx.Gauge(self, range=20)
sizer = wx.BoxSizer(wx.VERTICAL)
sizer.Add(self.progress, 0, wx.EXPAND)
self.SetSizer(sizer)

# 创建一个 pubsub 监听器
Publisher().subscribe(self.updateProgress, "update")
def updateProgress(self, msg):
"""
更新进度条
"""
self.count += 1
if self.count >= 20:
self.EndModal(0)
self.progress.SetValue(self.count)
```

这段代码只是创建了一个带有 `wx.Gauge` 控件的对话框。`Gauge` 是进度条背后的实际控件。总之，我们在对话框的 `__init__` 方法末尾创建了一个 PubSub 监听器。这个监听器接收会触发 `updateProgress` 方法的消息。我们将在线程类中看到消息是如何发送的。在 `updateProgress` 方法中，我们递增计数器并通过设置其值来更新 `wx.Gauge`。我们还检查计数是否大于或等于 20（即 `Gauge` 的范围）。如果是，我们就调用其 `EndModal()` 方法来关闭对话框。要完全 `Destroy()` 对话框，你需要查看框架的 `onButton()` 方法。

现在我们准备查看线程代码。

```
class TestThread(Thread):
"""测试工作线程类。"""
def __init__(self):
"""初始化工作线程类。"""
Thread.__init__(self)
self.start()    # 启动线程
def run(self):
"""运行工作线程。"""

# 这是在新线程中执行的代码。
for i in range(20):
time.sleep(1)
wx.CallAfter(Publisher().sendMessage, "update", "")
```

这里我们创建了一个线程并立即启动了它。该线程循环 20 次，并使用 `time` 模块在每次迭代中休眠一秒钟。每次休眠后，它会向对话框发送一条消息，通知它更新进度条。

## 为 wxPython 3.0.2.0 及更新版本更新代码

上一节中的代码使用的是 PubSub 的旧 API，该 API 在 wxPython 2.9 出现时已被废弃。因此，如果你尝试在 2.9 或更新版本中运行之前的代码，很可能会遇到问题。为了完整性，以下是使用新 PubSub API 并且也适用于 wxPython Phoenix 的代码版本：

```
import time
import wx
from threading import Thread
from wx.lib.pubsub import pub
class TestThread(Thread):
"""测试工作线程类。"""
def __init__(self):
"""初始化工作线程类。"""
Thread.__init__(self)
self.daemon = True
self.start()    # 启动线程
def run(self):
"""运行工作线程。"""

# 这是在新线程中执行的代码。
for i in range(20):
time.sleep(0.25)
wx.CallAfter(pub.sendMessage, "update", msg="")
class MyProgressDialog(wx.Dialog):
""""""
def __init__(self):
"""构造函数"""
wx.Dialog.__init__(self, None, title="Progress")
self.count = 0
self.progress = wx.Gauge(self, range=20)
sizer = wx.BoxSizer(wx.VERTICAL)
sizer.Add(self.progress, 0, wx.EXPAND)
self.SetSizer(sizer)

# 创建一个 pubsub 接收器
pub.subscribe(self.updateProgress, "update")
def updateProgress(self, msg):
""""""
self.count += 1
if self.count >= 20:
self.EndModal(0)
self.progress.SetValue(self.count)
class MyForm(wx.Frame):
def __init__(self):
wx.Frame.__init__(self, None, wx.ID_ANY, "Tutorial")

# 添加一个面板，使其在所有平台上看起来都正确
panel = wx.Panel(self, wx.ID_ANY)
self.btn = btn = wx.Button(panel, label="Start Thread")
btn.Bind(wx.EVT_BUTTON, self.onButton)
sizer = wx.BoxSizer(wx.VERTICAL)
sizer.Add(btn, 0, wx.ALL|wx.CENTER, 5)
panel.SetSizer(sizer)
def onButton(self, event):
"""
运行线程
"""
btn = event.GetEventObject()
btn.Disable()
TestThread()
dlg = MyProgressDialog()
dlg.ShowModal()
dlg.Destroy()
btn.Enable()

# 运行程序
if __name__ == "__main__":
app = wx.App(False)
frame = MyForm().Show()
app.MainLoop()
```

请注意，现在你导入的是 `pub` 模块，而不是 `Publisher` 模块。另外请注意，你必须使用关键字参数。更多信息请参阅 PubSub 文档。

至此，你应该知道如何创建自己的进度对话框并从线程中更新它了。你可以使用此代码的变体来创建文件下载器。如果这样做，你需要检查正在下载的文件大小，并分块下载，以便创建具有适当范围的 `wx.Gauge`，并在下载每个块时更新它。希望这能给你一些关于如何在你自己项目中使用这个控件的想法。

## 配方 16-3：wx.Timer 教程

### 问题

`wx.Timer` 允许开发者在特定的时间间隔执行代码。在本章中，我将介绍几种创建定时器的不同方法。定时器对象实际上会启动自己的事件循环，该循环由其自身控制，而不会干扰 wxPython 的主循环。

![A459092_1_En_16_Fig3_HTML.jpg](img/A459092_1_En_16_Fig3_HTML.jpg)

图 16-3

一个简单的定时器示例

### 解决方案

我的第一个例子非常简单。它只有一个按钮，用于启动和停止定时器。让我们看看代码。

```
import time
import wx
class MyForm(wx.Frame):
def __init__(self):
wx.Frame.__init__(self, None, title="Timer Tutorial 1",
size=(500,500))
panel = wx.Panel(self, wx.ID_ANY)
self.timer = wx.Timer(self)
self.Bind(wx.EVT_TIMER, self.update, self.timer)
self.toggleBtn = wx.Button(panel, wx.ID_ANY, "Start")
self.toggleBtn.Bind(wx.EVT_BUTTON, self.onToggle)
def onToggle(self, event):
btnLabel = self.toggleBtn.GetLabel()
if btnLabel == "Start":
print("starting timer...")
self.timer.Start(1000)
self.toggleBtn.SetLabel("Stop")
else:
print("timer stopped!")
self.timer.Stop()
self.toggleBtn.SetLabel("Start")
def update(self, event):
print("\nupdated: ", time.ctime())
```


