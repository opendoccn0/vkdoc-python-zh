# 12. 面板的乐趣

## 配方 12-1. 让面板自毁

### 问题

几年前，我在流行的 StackOverflow 网站上看到一个提问，询问如何在经过一定时间后动态销毁并创建面板。这个想法非常有趣，于是我决定写一篇文章来介绍如何实现。你真正需要的只是一个 `wx.Timer` 和面板对象。在这段代码中，我使用了一个面板，它通过 `wx.StaticText` 控件显示倒计时，然后自毁，并立即被另一个面板替换。

### 解决方案

让我们看看实现这个小魔法的代码：

```python
import wx
class PanelOne(wx.Panel):
""""""
def __init__(self, parent):
"""构造函数"""
wx.Panel.__init__(self, parent)
msg = "此面板将在 10 秒后自毁"
self.countdown = wx.StaticText(self, label=msg)
class PanelTwo(wx.Panel):
""""""
def __init__(self, parent):
"""构造函数"""
wx.Panel.__init__(self, parent)
txt = wx.StaticText(self, label="面板二")
class MainFrame(wx.Frame):
""""""
def __init__(self):
"""构造函数"""
wx.Frame.__init__(self, None, title="面板粉碎机")
self.panelOne = PanelOne(self)
self.time2die = 10
self.timer = wx.Timer(self)
self.Bind(wx.EVT_TIMER, self.update, self.timer)
self.timer.Start(1000)
self.sizer = wx.BoxSizer(wx.VERTICAL)
self.sizer.Add(self.panelOne, 1, wx.EXPAND)
self.SetSizer(self.sizer)
def update(self, event):
""""""
if self.time2die < 0:
self.panelOne.Destroy()
self.panelTwo = PanelTwo(self)
self.sizer.Add(self.panelTwo, 1, wx.EXPAND)
self.Layout()
self.timer.Stop()
else:
msg = "此面板将在 %s 秒后自毁" % self.time2die
self.panelOne.countdown.SetLabel(msg)
self.time2die -= 1
if __name__ == "__main__":
app = wx.App(False)
frame = MainFrame()
frame.Show()
app.MainLoop()
```

### 工作原理

当你运行这段代码时，你应该会看到类似图 12-1 中的图像。

![A459092_1_En_12_Fig1_HTML.jpg](img/A459092_1_En_12_Fig1_HTML.jpg)
图 12-1 面板销毁前

然后它会倒计时十秒，你会看到面板变成类似图 12-2 中的图像。

![A459092_1_En_12_Fig2_HTML.jpg](img/A459092_1_En_12_Fig2_HTML.jpg)
图 12-2 面板一被销毁后

很酷，对吧？我们只需要在定时器事件触发时调用第一个面板的 `Destroy()` 方法。然后，我们创建第二个面板并将其添加到主 `sizer` 中，再调用框架的 `Layout()` 方法使其正确显示。

我认为这是一个有趣的练习，对于学习如何做新事情非常有帮助。它也展示了在需要时交换 `wx.Panel` 对象是多么容易。事实上，切换面板非常有用，我们将在下一个配方中进一步探讨！

## 配方 12-2. 如何在面板之间切换

### 问题

每隔几个月，我就会看到有人询问如何在正在开发的 wxPython 应用程序中切换两个视图或面板。由于这是一个常见问题，并且最近有人在 IRC 的 wxPython 频道上问过，所以我写了一个快速脚本来说明如何实现。请注意，在大多数情况下，用户可能会发现众多笔记本控件之一已经足够满足他们的需求。无论如何，让我们来看看如何实现这个功能！

### 解决方案

在这个例子中，我们将使用一个菜单来在两个面板之间切换。第一个面板上只有一个文本控件，第二个面板上只有一个网格控件。

图 12-3 显示了第一个面板。

![A459092_1_En_12_Fig3_HTML.jpg](img/A459092_1_En_12_Fig3_HTML.jpg)
图 12-3 切换面板前

图 12-4 显示了你可以切换到的面板。

![A459092_1_En_12_Fig4_HTML.jpg](img/A459092_1_En_12_Fig4_HTML.jpg)
图 12-4 切换到面板二后

现在你已经知道最终结果是什么样子了，让我们看看实际允许我们切换面板的代码。

```python
import wx
import wx.grid as gridlib
class PanelOne(wx.Panel):
""""""
def __init__(self, parent):
"""构造函数"""
wx.Panel.__init__(self, parent=parent)
txt = wx.TextCtrl(self)
class PanelTwo(wx.Panel):
""""""
def __init__(self, parent):
"""构造函数"""
wx.Panel.__init__(self, parent=parent)
grid = gridlib.Grid(self)
grid.CreateGrid(25,12)
sizer = wx.BoxSizer(wx.VERTICAL)
sizer.Add(grid, 0, wx.EXPAND)
self.SetSizer(sizer)
class MyForm(wx.Frame):
def __init__(self):
wx.Frame.__init__(self, None, wx.ID_ANY,
"面板切换器教程")
self.panel_one = PanelOne(self)
self.panel_two = PanelTwo(self)
self.panel_two.Hide()
self.sizer = wx.BoxSizer(wx.VERTICAL)
self.sizer.Add(self.panel_one, 1, wx.EXPAND)
self.sizer.Add(self.panel_two, 1, wx.EXPAND)
self.SetSizer(self.sizer)
menubar = wx.MenuBar()
fileMenu = wx.Menu()
switch_panels_menu_item = fileMenu.Append(
wx.ID_ANY,
"切换面板",
"一些文本")
self.Bind(wx.EVT_MENU, self.onSwitchPanels,
switch_panels_menu_item)
menubar.Append(fileMenu, '&文件')
self.SetMenuBar(menubar)
def onSwitchPanels(self, event):
"""
当我们想要切换面板时调用的事件处理程序
"""
if self.panel_one.IsShown():
self.SetTitle("面板二显示中")
self.panel_one.Hide()
self.panel_two.Show()
else:
self.SetTitle("面板一显示中")
self.panel_one.Show()
self.panel_two.Hide()
self.Layout()

# 运行程序
if __name__ == "__main__":
app = wx.App(False)
frame = MyForm()
frame.Show()
app.MainLoop()
```

### 工作原理

我们唯一关心的代码位于 `onSwitchPanels` 事件处理程序中。这里我们使用条件语句检查当前显示的是哪个面板，然后隐藏当前面板并显示另一个面板。我们还设置了框架的标题，以便明确区分哪个面板是哪个。此外，我们需要调用框架的 `Layout()` 方法才能使面板可见。否则，你可能会看到一些奇怪的视觉异常，比如框架中实际上什么也没有显示，除非你稍微调整一下窗口大小。

现在你也知道如何切换面板了。如果你打算进行大量的可视化工作，比如添加或删除控件，那么你可能需要了解 `Freeze` 和 `Thaw` 方法，然后再使用 `Layout`。它们有助于隐藏修改面板子控件时可能出现的闪烁现象。

另一种常见的面板切换方法是使用选项卡。wxPython 包中有一个 `wx.Notebook` 控件，正是为此类需求而设计的。事实上，wxPython 还包含其他几种“书”控件，例如 `wx.Toolbook` 和 AUI Notebook。请查看 wxPython 演示程序，看看它们是如何工作的！