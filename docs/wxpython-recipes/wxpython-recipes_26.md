# 运行程序
if __name__ == "__main__":
app = wx.App(True)
frame = MyForm().Show()
app.MainLoop()
```

如你所见，我将事件处理器改为检查定时器是否正在运行，而不是查看按钮的标签。这为我们节省了一行代码，但代码更简洁了，并且展示了如何以略有不同的方式实现相同的功能。

## 使用多个定时器

![A459092_1_En_16_Fig4_HTML.jpg](img/A459092_1_En_16_Fig4_HTML.jpg)

图 16-4

一个简单的定时器示例

很多时候，你需要同时运行多个定时器。例如，你可能需要检查一个或多个 Web API 的更新。下面是一个简单的示例，展示了如何创建几个定时器。

```
import wx
import time
TIMER_ID1 = 2000
TIMER_ID2 = 2001
class MyForm(wx.Frame):
def __init__(self):
wx.Frame.__init__(self, None, title="定时器教程 2")
panel = wx.Panel(self, wx.ID_ANY)
self.timer = wx.Timer(self, id=TIMER_ID1)
self.Bind(wx.EVT_TIMER, self.update, self.timer)
self.timer2 = wx.Timer(self, id=TIMER_ID2)
self.Bind(wx.EVT_TIMER, self.update, self.timer2)
self.toggleBtn = wx.Button(panel, wx.ID_ANY, "启动定时器 1")
self.toggleBtn.Bind(wx.EVT_BUTTON, self.onStartTimerOne)
self.toggleBtn2 = wx.Button(panel, wx.ID_ANY, "启动定时器 2")
self.toggleBtn2.Bind(wx.EVT_BUTTON, self.onStartTimerOne)
sizer = wx.BoxSizer(wx.VERTICAL)
sizer.Add(self.toggleBtn, 0, wx.ALL|wx.CENTER, 5)
sizer.Add(self.toggleBtn2, 0, wx.ALL|wx.CENTER, 5)
panel.SetSizer(sizer)
def onStartTimerOne(self, event):
buttonObj = event.GetEventObject()
btnLabel = buttonObj.GetLabel()
timerNum = int(btnLabel[-1:])
print(timerNum)
if btnLabel == "启动定时器 %s" % timerNum:
if timerNum == 1:
print("正在启动定时器 1...")
self.timer.Start(1000)
else:
print("正在启动定时器 2...")
self.timer2.Start(3000)
buttonObj.SetLabel("停止定时器 %s" % timerNum)
else:
if timerNum == 1:
self.timer.Stop()
print("定时器 1 已停止！")
else:
self.timer2.Stop()
print("定时器 2 已停止！")
buttonObj.SetLabel("启动定时器 %s" % timerNum)
def update(self, event):
timerId = event.GetId()
if timerId == TIMER_ID1:
print("\n 定时器 1 已更新：", time.ctime())
else:
print("\n 定时器 2 已更新：", time.ctime())

