# 绑定一些事件
self.Bind(wx.EVT_MENU, self.OnTaskBarClose, id=self.TBMENU_CLOSE)
self.Bind(wx.EVT_TASKBAR_LEFT_DOWN, self.OnTaskBarLeftClick)
def CreatePopupMenu(self, evt=None):
"""
当基类需要为默认的 EVT_RIGHT_DOWN 事件弹出菜单时，会调用此方法。
只需按需创建菜单并从此函数返回即可，
基类会处理其余部分。
"""
menu = wx.Menu()
menu.Append(self.TBMENU_RESTORE, "打开程序")
menu.Append(self.TBMENU_CHANGE, "显示所有项目")
menu.AppendSeparator()
menu.Append(self.TBMENU_CLOSE,   "退出程序")
return menu
def OnTaskBarActivate(self, evt):
""""""
pass
def OnTaskBarClose(self, evt):
"""
从任务栏图标本身销毁任务栏图标和框架
"""
self.frame.Close()
def OnTaskBarLeftClick(self, evt):
"""
创建右键菜单
"""
menu = self.CreatePopupMenu()
self.PopupMenu(menu)
menu.Destroy()
```

### 工作原理

第一个类基于 wxPython 演示包中的一个类。如前所述，你会注意到我们正在继承 `wx.TaskBarIcon`。我们为其设置图标，并设置鼠标悬停时的帮助字符串。当鼠标悬停在工具栏中的图像上时，你应该能看到文本显示出来。然后我们绑定了一些事件。其中一个事件会在右键单击时打开一个弹出菜单。是的，我知道代码中绑定的是左键单击事件，但在这个例子中并非如此。无论如何，我们还进行了设置，使得右键单击时可以选择执行一些操作。不过，实际上只有少数几个选项会执行具体操作。你会注意到我们调用了框架的 `Close` 方法来关闭框架。

接下来，让我们实际添加一个使用任务栏图标的类。

```
class MyForm(wx.Frame):
def __init__(self):
wx.Frame.__init__(self, None, title="TaskBarIcon 教程",
size=(500,500))
panel = wx.Panel(self)
self.tbIcon = PythonIcon(self)
self.Bind(wx.EVT_CLOSE, self.onClose)
def onClose(self, evt):
"""
销毁任务栏图标和框架
"""
self.tbIcon.RemoveIcon()
self.tbIcon.Destroy()
self.Destroy()
if __name__ == "__main__":
app = wx.App(False)
frame = MyForm().Show()
app.MainLoop()
```

这里我们基本上只是实例化了之前创建的 `TaskBarIcon` 类，并将框架绑定到 `EVT_CLOSE`。你可能会对此感到疑惑。在 Windows 上使用 `TaskBarIcon` 有一些“陷阱”。如果我直接让框架关闭，它确实能正常关闭，但图标会保留，而 Python 则会陷入一种停滞状态。如果你只允许用户通过任务栏图标的右键菜单来关闭，那么你只需在那里添加一个 `RemoveIcon` 方法和一个 `self.Destroy()` 即可（出于某种原因，仅调用 `RemoveIcon` 不足以完全移除 `TaskBarIcon`，因此你还需要让它自行销毁）。但如果你允许用户点击右上角的“X”按钮，那么你就需要捕获 `EVT_CLOSE` 事件并妥善处理。当你捕获到这个事件时，不能直接调用 `self.Close()`，否则会陷入无限循环，这就是我们调用 `self.Destroy()` 的原因。

## 在 wxPython 4 中创建 TaskBarIcon

在 wxPython 4 中创建 `TaskBarIcon` 与经典版本略有不同，因为 `TaskBarIcon` 类已被移至 `wx.adv`。为了完整性，我在下面的代码中包含了一个适用于 wxPython 4 的更新示例：

```
import wx
import wx.adv
class PythonIcon(wx.adv.TaskBarIcon):
TBMENU_RESTORE = wx.NewId()
TBMENU_CLOSE   = wx.NewId()
TBMENU_CHANGE  = wx.NewId()
TBMENU_REMOVE  = wx.NewId()
def __init__(self, frame):
wx.adv.TaskBarIcon.__init__(self)
self.frame = frame

