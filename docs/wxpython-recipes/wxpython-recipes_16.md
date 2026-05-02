# 绑定一些事件
self.Bind(wx.EVT_MENU, self.OnTaskBarClose, id=self.TBMENU_CLOSE)
self.Bind(wx.adv.EVT_TASKBAR_LEFT_DOWN, self.OnTaskBarLeftClick)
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

这里的主要区别在于我们导入了 `wx.adv`，然后在定义和初始化 `TaskBarIcon` 时使用了它。另一个变化是 `EVT_TASKBAR_LEFT_DOWN` 的绑定，它也被移到了 `wx.adv` 中。完成这些之后，其余代码保持不变，一切都能正常工作！

现在，你应该能够创建包含 `TaskBarIcon` 的应用程序了。我强烈建议查看 wxPython 演示，了解你还能用它做些什么。我认为添加一个图标可以为你的应用程序增添一些精致感，尤其是当你需要让它隐藏运行一段时间，然后在用户命令下弹出时。

## 配方 11-2\. 最小化到系统托盘

### 问题

这个配方涉及一个我知道用户偶尔会问到的主题。让 wxPython 将框架最小化到系统托盘其实非常简单。我们将从查看创建 `TaskBarIcon` 的代码开始，然后继续创建一个可以最小化到系统托盘的简单应用程序。

注意

此配方在 Mac OS 上无效。

### 解决方案

在 wxPython 中创建任务栏图标非常容易，特别是如果你已经有一个图标文件的话。

让我们来看一个简单的方法。

```
import wx
class CustomTaskBarIcon(wx.TaskBarIcon):
""""""
def __init__(self, frame):
"""构造函数"""
wx.TaskBarIcon.__init__(self)
self.frame = frame
icon = wx.Icon('python.ico', wx.BITMAP_TYPE_ICO)
self.SetIcon(icon, "恢复")
self.Bind(wx.EVT_TASKBAR_LEFT_DOWN, self.OnTaskBarLeftClick)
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
self.frame.Show()
self.frame.Restore()
```

### 工作原理

如你所见，我们只需将图标文件的路径传递给 `wx.Icon`，并告知它我们提供的文件类型。然后，我们只需调用 `wx.TaskBarIcon` 的 `SetIcon()` 方法来设置图标。如果你没有图标文件，可以使用以下替代方法从其他图像类型创建一个：

*   img = wx.Image(“24x24.png”, wx.BITMAP_TYPE_ANY)
*   bmp = wx.BitmapFromImage(img)
*   self.icon = wx.EmptyIcon()
*   self.icon.CopyFromBitmap(bmp)
*   self.SetIcon(self.icon, “恢复”)

在这种情况下，我们需要经过一些步骤才能将 PNG 文件转换为 wx 图标方法可用的格式。你会注意到我们绑定了 `EVT_TASKBAR_LEFT_DOWN`，这样当用户点击图标时，我们可以恢复窗口。

注意

如上一个配方所述，你需要更新此代码以使其在 wxPython 4 中工作，因为 `TaskBarIcon` 类已被移至 `wx.adv`。如果你使用的是 wxPython 4，那么代码应如下所示：

```


