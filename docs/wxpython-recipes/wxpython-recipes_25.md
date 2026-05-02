# 运行程序
if __name__ == "__main__":
app = wx.App(True)
frame = MyForm().Show()
app.MainLoop()
```

### 工作原理

如你所见，我只导入了两个模块：`wx` 和 `time`。我使用 `time` 模块来记录 `wx.Timer` 事件触发的时间。这里需要注意的两个要点是：如何将定时器绑定到事件，以及事件处理器本身。为了让这个示例正常工作，你必须将框架绑定到定时器事件。我曾尝试绑定定时器（即 `self.timer.Bind`），但未能成功。于是合乎逻辑的做法是向 Robin Dunn 请教发生了什么。他说，如果定时器的父对象是框架，那么框架将是唯一能接收定时器事件的对象，除非你派生 `wx.Timer` 并重写其 `Notify` 方法。我觉得这很有道理。

无论如何，让我们来看看我的事件处理器。在其中，我获取了按钮的标签，然后使用条件 `if` 语句来决定是启动还是停止定时器，以及如何设置按钮的标签。通过这种方式，我可以用一个函数来切换按钮和定时器的状态。需要特别注意的是 `Start` 和 `Stop` 方法，它们正是控制定时器的关键。

在我实际开发的一个应用中，我让一个定时器每隔一段时间执行一次，用于检查我的电子邮件。我发现，如果我在没有停止定时器的情况下关闭程序，程序基本上会变成一个僵尸进程。因此，你需要确保在程序关闭或销毁时停止所有定时器。

在进入下一个示例之前，让我们先看看如何重构这个示例。Robin Dunn 提出了一些建议，我在以下代码中实现了它们。你能看出有什么不同吗？

```
import wx
import time
class MyForm(wx.Frame):
def __init__(self):
wx.Frame.__init__(self, None, title="定时器教程 1",
size=(500,500))
panel = wx.Panel(self, wx.ID_ANY)
self.timer = wx.Timer(self)
self.Bind(wx.EVT_TIMER, self.update, self.timer)
self.toggleBtn = wx.Button(panel, wx.ID_ANY, "启动")
self.toggleBtn.Bind(wx.EVT_BUTTON, self.onToggle)
def onToggle(self, event):
if self.timer.IsRunning():
self.timer.Stop()
self.toggleBtn.SetLabel("启动")
print("定时器已停止！")
else:
print("正在启动定时器...")
self.timer.Start(1000)
self.toggleBtn.SetLabel("停止")
def update(self, event):
print("\n 已更新：", time.ctime())

