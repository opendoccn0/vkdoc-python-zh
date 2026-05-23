# 11. wxPython 与系统托盘

## 配方 11-1. 创建任务栏图标

### 问题

你是否想过如何创建 Windows 系统托盘中通常出现在屏幕右下角的那些小状态图标？wxPython 工具包提供了一种非常简单的方法来实现这一点，本章将引导你完成整个过程。

你需要找到一个图标文件来使用，或者通过第 2 章配方 2-2 中提到的 `img2py` 实用程序创建一个 Python 图像文件。

### 解决方案

我们将研究如何在经典 wxPython 和新的 wxPython 4 (Phoenix) 中创建 `TaskBarIcon`。

## 在经典版本中创建 TaskBarIcon

创建 `TaskBarIcon` 子类是在应用程序中使用它的第一步。创建子类并不特别困难，但你需要知道重写哪些方法才能使其正常工作。让我们看一个 wxPython Classic 的示例。

```python
import wx
class PythonIcon(wx.TaskBarIcon):
    TBMENU_RESTORE = wx.NewId()
    TBMENU_CLOSE   = wx.NewId()
    TBMENU_CHANGE  = wx.NewId()
    TBMENU_REMOVE  = wx.NewId()
    def __init__(self, frame):
        wx.TaskBarIcon.__init__(self)
        self.frame = frame

        # 设置图标
        icon = wx.Icon('python.ico', wx.BITMAP_TYPE_ICO)
        self.SetIcon(icon, "Python")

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

```python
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

```python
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

        # 设置图标
        icon = wx.Icon('python.ico', wx.BITMAP_TYPE_ICO)
        self.SetIcon(icon, "Python")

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

## 配方 11-2. 最小化到系统托盘

### 问题

这个配方涉及一个我知道用户偶尔会问到的主题。让 wxPython 将框架最小化到系统托盘其实非常简单。我们将从查看创建 `TaskBarIcon` 的代码开始，然后继续创建一个可以最小化到系统托盘的简单应用程序。

> 注意
> 此配方在 Mac OS 上无效。

### 解决方案

在 wxPython 中创建任务栏图标非常容易，特别是如果你已经有一个图标文件的话。

让我们来看一个简单的方法。

```python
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

*   `img = wx.Image("24x24.png", wx.BITMAP_TYPE_ANY)`
*   `bmp = wx.BitmapFromImage(img)`
*   `self.icon = wx.EmptyIcon()`
*   `self.icon.CopyFromBitmap(bmp)`
*   `self.SetIcon(self.icon, "恢复")`

在这种情况下，我们需要经过一些步骤才能将 PNG 文件转换为 wx 图标方法可用的格式。你会注意到我们绑定了 `EVT_TASKBAR_LEFT_DOWN`，这样当用户点击图标时，我们可以恢复窗口。

> 注意
> 如上一个配方所述，你需要更新此代码以使其在 wxPython 4 中工作，因为 `TaskBarIcon` 类已被移至 `wx.adv`。如果你使用的是 wxPython 4，那么代码应如下所示：

```python
# custTray.py
import wx
import wx.adv
class CustomTaskBarIcon(wx.adv.TaskBarIcon):
    """"""
    def __init__(self, frame):
        """构造函数"""
        wx.adv.TaskBarIcon.__init__(self)
        self.frame = frame
        icon = wx.Icon('python.ico', wx.BITMAP_TYPE_ICO)
        self.SetIcon(icon, "恢复")
        self.Bind(wx.adv.EVT_TASKBAR_LEFT_DOWN, self.OnTaskBarLeftClick)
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

在本书的代码示例中，这两种方法都有示例。接下来，我们开始创建真正能最小化的应用程序！

## 让应用程序最小化到系统托盘

现在，我们准备创建一个可以最小化到系统托盘的应用程序。让我们编写一些代码。

```python
import custTray
import wx
class MainFrame(wx.Frame):
    """"""
    def __init__(self):
        """构造函数"""
        wx.Frame.__init__(self, None, title="最小化到托盘")
        panel = wx.Panel(self)
        self.tbIcon = custTray.CustomTaskBarIcon(self)
        self.Bind(wx.EVT_ICONIZE, self.onMinimize)
        self.Bind(wx.EVT_CLOSE, self.onClose)
        self.Show()
    def onClose(self, evt):
        """
        销毁任务栏图标和框架
        """
        self.tbIcon.RemoveIcon()
        self.tbIcon.Destroy()
        self.Destroy()
    def onMinimize(self, event):
        """
        最小化时，隐藏框架，使其"最小化到托盘"
        """
        if self.IsIconized():
            self.Hide()
def main():
    """"""
    app = wx.App(False)
    frame = MainFrame()
    app.MainLoop()
if __name__ == "__main__":
    main()
```

这里我们绑定了两个事件：一个用于 `EVT_CLOSE`，另一个用于 `EVT_ICONIZE`。当用户最小化框架时，会触发后者，我们利用它来实现最小化到托盘，实际上就是隐藏框架。另一个事件在关闭框架时触发，它更为重要。为什么呢？嗯，你需要捕获关闭事件，以防用户通过托盘图标关闭应用程序。并且，你必须确保移除并销毁图标，否则你的应用程序看起来关闭了，但实际上只是挂在了后台。

现在，你知道了如何将 wxPython 应用程序最小化到系统托盘区域。我之前在一个简单的邮件检查程序中使用过这个功能。你还可以将它用于许多其他场景，例如，一个通过弹出框架来响应事件的监控程序。