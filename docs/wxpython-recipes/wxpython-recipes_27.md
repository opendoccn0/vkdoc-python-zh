# 运行程序
if __name__ == "__main__":
app = wx.App()
frame = MyForm().Show()
app.MainLoop()
```

说实话，第二个示例与第一个基本相同。主要区别在于我有两个按钮和两个定时器实例。我决定玩点花样，让两个按钮都绑定到同一个事件处理器上。这大概是我比较得意的技巧之一。要找出是哪个按钮调用了事件，你可以使用事件的 `GetEventObject` 方法。然后你就可以获取按钮上的标签。如果你是个真正的极客，你会注意到我可以将第 30 行和第 31 行合并成下面这样的一行代码：

```
btnLabel = event.GetEventObject().GetLabel()
```

不过，我将其拆分为两行，以便于理解。接下来，我使用了一些字符串切片来获取按钮标签上的数字，这样我就知道要停止或启动哪个定时器了。然后程序进入嵌套的 `if` 语句，检查按钮标签和定时器编号。现在，你也知道如何启动和停止多个定时器了。

同样，Robin Dunn 为第二个示例提出了一个更好的方法，让我们看看他的方案。

```
import wx
import time
class MyForm(wx.Frame):
def __init__(self):
wx.Frame.__init__(self, None, title="定时器教程 2")
panel = wx.Panel(self, wx.ID_ANY)
self.timer = wx.Timer(self, wx.ID_ANY)
self.Bind(wx.EVT_TIMER, self.update, self.timer)
self.timer2 = wx.Timer(self, wx.ID_ANY)
self.Bind(wx.EVT_TIMER, self.update, self.timer2)
self.toggleBtn = wx.Button(panel, wx.ID_ANY, "启动定时器 1")
self.toggleBtn.Bind(wx.EVT_BUTTON, self.onStartTimer)
self.toggleBtn2 = wx.Button(panel, wx.ID_ANY, "启动定时器 2")
self.toggleBtn2.Bind(wx.EVT_BUTTON, self.onStartTimer)
sizer = wx.BoxSizer(wx.VERTICAL)
sizer.Add(self.toggleBtn, 0, wx.ALL|wx.CENTER, 5)
sizer.Add(self.toggleBtn2, 0, wx.ALL|wx.CENTER, 5)
panel.SetSizer(sizer)

