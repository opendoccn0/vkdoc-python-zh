# 11. wxPython 与系统托盘

## 配方 11-1\. 创建任务栏图标

### 问题

你是否想过如何创建 Windows 系统托盘中通常出现在屏幕右下角的那些小状态图标？wxPython 工具包提供了一种非常简单的方法来实现这一点，本章将引导你完成整个过程。

你需要找到一个图标文件来使用，或者通过第 2 章配方 2-2 中提到的 `img2py` 实用程序创建一个 Python 图像文件。

### 解决方案

我们将研究如何在经典 wxPython 和新的 wxPython 4 (Phoenix) 中创建 `TaskBarIcon`。

## 在经典版本中创建 TaskBarIcon

创建 `TaskBarIcon` 子类是在应用程序中使用它的第一步。创建子类并不特别困难，但你需要知道重写哪些方法才能使其正常工作。让我们看一个 wxPython Classic 的示例。

```
import wx
class PythonIcon(wx.TaskBarIcon):
TBMENU_RESTORE = wx.NewId()
TBMENU_CLOSE   = wx.NewId()
TBMENU_CHANGE  = wx.NewId()
TBMENU_REMOVE  = wx.NewId()
def __init__(self, frame):
wx.TaskBarIcon.__init__(self)
self.frame = frame
```


