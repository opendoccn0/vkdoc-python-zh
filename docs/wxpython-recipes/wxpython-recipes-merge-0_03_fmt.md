# 3. 特殊效果

## 配方 3-1. 重置背景颜色

### 问题

有时，你需要更改 wxPython GUI 工具包中 `Panel` 控件或其他控件的背景颜色。更改背景颜色对于突出显示错误或区分应用程序中的不同状态非常有用。但不太明显的是，如何将颜色改回去。当我最初研究如何重置 `Panel` 的背景颜色时，我以为以下代码会很好用：

```python
color = wx.SystemSettings.GetColour(wx.SYS_COLOUR_BACKGROUND)
panel.SetBackgroundColour(color)
```

不幸的是，这并非在所有情况下都有效。相反，wxPython 的创始人 Robin Dunn 建议我改用 `wx.NullColor`。据 Dunn 先生解释，原因是 `wx.NullColor` 会告诉 wx 该控件没有设置特定颜色，因此它将使用平台默认的颜色，这可能由当前主题控制，甚至可能根本不是纯色。这与使用系统设置颜色略有不同，因为使用系统设置颜色时，wx 会认为已经设置了自定义颜色，并且它不会关心这个颜色是否恰好与系统颜色相同。

### 解决方案

让我们利用这些信息编写一个简单的脚本，演示如何更改 `Panel` 对象的背景颜色，然后将其重置为普通的灰色。为了更全面，我们还会更改 `TextCtrl` 的背景颜色并将其重置。

```python
import wx
class MyForm(wx.Frame):
    def __init__(self):
        wx.Frame.__init__(self, None, wx.ID_ANY,
                         "背景重置教程")

        # 添加面板，使其在所有平台上显示正常
        self.panel = wx.Panel(self, wx.ID_ANY)
        self.txt = wx.TextCtrl(self.panel)
        self.txt.SetBackgroundColour("Yellow")
        blueBtn = wx.Button(self.panel,
                           label="Change Background Color")
        blueBtn.Bind(wx.EVT_BUTTON, self.onChangeBackground)
        resetBtn = wx.Button(self.panel, label="Reset")
        resetBtn.Bind(wx.EVT_BUTTON, self.onReset)
        topSizer = wx.BoxSizer(wx.VERTICAL)
        btnSizer = wx.BoxSizer(wx.HORIZONTAL)
        btnSizer.Add(blueBtn, 0, wx.ALL|wx.CENTER, 5)
        btnSizer.Add(resetBtn, 0, wx.ALL|wx.CENTER, 5)
        topSizer.Add(self.txt, 0, wx.ALL, 5)
        topSizer.Add(btnSizer, 0, wx.CENTER)
        self.panel.SetSizer(topSizer)
    def onChangeBackground(self, event):
        """
        更改面板的背景颜色
        """
        self.panel.SetBackgroundColour("Blue")
        self.panel.Refresh()
    def onReset(self, event):
        """
        将面板颜色重置为默认颜色
        """
        self.panel.SetBackgroundColour(wx.NullColour)
        self.txt.SetBackgroundColour(wx.NullColour)
        self.panel.Refresh()
if __name__ == "__main__":
    app = wx.App(False)
    frame = MyForm()
    frame.Show()
    app.MainLoop()
```

### 工作原理

在这段代码中，你会注意到我将文本控件的初始背景颜色设置为黄色，并且允许用户通过按钮事件处理程序更改面板的背景。

用户还可以通过按下“重置”按钮来重置两个控件的背景颜色。

图 3-1 和 3-2 展示了重置前后的对比图。

![A459092_1_En_3_Fig2_HTML.jpg](img/A459092_1_En_3_Fig2_HTML.jpg)

图 3-2 重置后

![A459092_1_En_3_Fig1_HTML.jpg](img/A459092_1_En_3_Fig1_HTML.jpg)

图 3-1 重置前

至此，你已经知道如何重置 wxPython 标准控件的颜色了。这在某些情况下非常有用，但可能并不是你经常需要用到的功能。不过，在需要的时候掌握这个知识还是不错的。

## 食谱 3-2. 如何创建“深色模式”

### 问题

在之前的一份工作中，有一天我被告知，我的某个程序收到了一个功能请求。用户希望在使用我的应用程序时能有一个“深色模式”，因为夜间使用时，正常的颜色有些刺眼。我的程序是供执法部门在笔记本电脑上使用的，所以我能理解他们在夜间车内运行一个非常明亮的应用程序所带来的困扰。我花了一些时间研究这个问题，并找到了一个适用于大多数控件的解决方案。

### 解决方案

在 wxPython 中让控件改变颜色相当容易。你只需要用到两个方法：`SetBackgroundColour` 和 `SetForegroundColour`。我在实现过程中遇到的主要问题是让 `ListCtrl` / `ObjectListView` 控件正确地改变颜色。你需要遍历每个列表项并单独更改它们的颜色。我使用了交替行颜色，这让事情变得更有趣。我遇到的另一个问题是恢复 `ListCtrl` 的背景颜色。通常，你可以将控件的背景颜色设置为 `wx.NullColour`，它就会恢复为默认颜色。然而，有些控件并不适用这种方式，你必须明确指定一种颜色。还应注意，有些控件似乎完全忽略 `SetBackgroundColour`。其中一个不符合预期的控件是 `wx.ToggleButton`。

现在，问题的介绍已经讲完了，让我们来看看解决方案。将以下代码保存到名为 `dark_mode.py` 的文件中：

```python
# dark_mode.py
import wx
try:
    from ObjectListView import ObjectListView
except:
    ObjectListView = False
def getWidgets(parent):
    """
    返回所有子控件的列表
    """
    items = [parent]
    for item in parent.GetChildren():
        items.append(item)
        if hasattr(item, "GetChildren"):
            for child in item.GetChildren():
                items.append(child)
    return items
def darkRowFormatter(listctrl, dark=False):
    """
    切换 ListCtrl 或 ObjectListView 控件中的行颜色。
    """
    listItems = [listctrl.GetItem(i) for i
                 in range(listctrl.GetItemCount())]
    for index, item in enumerate(listItems):
        if dark:
            if index % 2:
                item.SetBackgroundColour("Dark Grey")
            else:
                item.SetBackgroundColour("Light Grey")
        else:
            if index % 2:
                item.SetBackgroundColour("Light Blue")
            else:
                item.SetBackgroundColour("Yellow")
        listctrl.SetItem(item)
def darkMode(self, normalPanelColor):
    """
    切换深色模式
    """
    widgets = getWidgets(self)
    panel = widgets[0]
    if normalPanelColor == panel.GetBackgroundColour():
        dark_mode = True
    else:
        dark_mode = False
    for widget in widgets:
        if dark_mode:
            if isinstance(widget, wx.ListCtrl) or (ObjectListView and isinstance(widget, ObjectListView)):
                darkRowFormatter(widget, dark=True)
            widget.SetBackgroundColour("Dark Grey")
            widget.SetForegroundColour("White")
        else:
            if isinstance(widget, wx.ListCtrl) or (ObjectListView and isinstance(widget, ObjectListView)):
                darkRowFormatter(widget)
            widget.SetBackgroundColour("White")
            widget.SetForegroundColour("Black")
            continue
            widget.SetBackgroundColour(wx.NullColour)
            widget.SetForegroundColour("Black")
    self.Refresh()
    return dark_mode
```

### 工作原理

这段代码有点复杂，但它能完成任务。让我们稍微分解一下，看看它是如何工作的。首先，我们尝试导入 `ObjectListView`，这是一个很棒的第三方控件，它封装了 `wx.ListCtrl` 并使其更易于使用。不过，它目前不是 wxPython 的一部分，所以我们需要测试它是否存在。如果它不存在，我就将其设置为 `False`。

`GetWidgets` 函数接受一个父级参数（通常是 `wx.Frame` 或 `wx.Panel`），并遍历其所有子级来创建一个控件列表，然后将其返回给调用函数。主要函数是 `darkMode`。它也接受两个参数：`self`（指向父控件）和一个默认面板颜色。它调用 `GetWidgets`，然后使用条件语句来决定是否启用深色模式。接下来，它遍历控件并相应地更改颜色。完成后，它会刷新传入的父控件，并返回一个布尔值，让你知道深色模式是开启还是关闭。

还有一个名为 `darkRowFormatter` 的函数，它专门用于设置 `wx.ListCtrl` 或 `ObjectListView` 控件中列表项的颜色。这里我们使用列表推导式创建一个 `wx.ListItem` 列表，然后遍历该列表，更改它们的颜色。要实际应用颜色更改，我们需要调用 `SetItem` 并传入一个 `wx.ListItem` 对象实例。

### 尝试深色模式

现在你可能想知道如何实际使用上述脚本。本节将回答这个问题。下面是一个简单的程序，其中包含一个列表控件和一个切换按钮！

```python
import wx
import dark_mode
class MyPanel(wx.Panel):
    """"""
    def __init__(self, parent):
        """构造函数"""
        wx.Panel.__init__(self, parent)
        self.defaultColor = self.GetBackgroundColour()
        rows = [("Ford", "Taurus", "1996", "Blue"),
                ("Nissan", "370Z", "2010", "Green"),
                ("Porche", "911", "2009", "Red")
                ]
        self.list_ctrl = wx.ListCtrl(self, style=wx.LC_REPORT)
        self.list_ctrl.InsertColumn(0, "Make")
        self.list_ctrl.InsertColumn(1, "Model")
        self.list_ctrl.InsertColumn(2, "Year")
        self.list_ctrl.InsertColumn(3, "Color")
        index = 0
        for row in rows:
            self.list_ctrl.InsertStringItem(index, row[0])
            self.list_ctrl.SetStringItem(index, 1, row[1])
            self.list_ctrl.SetStringItem(index, 2, row[2])
            self.list_ctrl.SetStringItem(index, 3, row[3])
            if index % 2:
                self.list_ctrl.SetItemBackgroundColour(index, "white")
            else:
                self.list_ctrl.SetItemBackgroundColour(index, "yellow")
            index += 1
        btn = wx.ToggleButton(self, label="Toggle Dark")
        btn.Bind(wx.EVT_TOGGLEBUTTON, self.onToggleDark)
        normalBtn = wx.Button(self, label="Test")
        sizer = wx.BoxSizer(wx.VERTICAL)
        sizer.Add(self.list_ctrl, 0, wx.ALL|wx.EXPAND, 5)
        sizer.Add(btn, 0, wx.ALL, 5)
        sizer.Add(normalBtn, 0, wx.ALL, 5)
        self.SetSizer(sizer)
    def onToggleDark(self, event):
        """"""
        dark_mode.darkMode(self, self.defaultColor)
class MyFrame(wx.Frame):
    """"""
    def __init__(self):
        """构造函数"""
        wx.Frame.__init__(self, None,
                         title="MvP ListCtrl Dark Mode Demo",
                         size=(400, 400))
        panel = MyPanel(self)
        self.Show()
if __name__ == "__main__":
    app = wx.App(False)
    frame = MyFrame()
    app.MainLoop()
```

如果你运行这段代码，应该会看到类似图 3-3 所示的效果。

![A459092_1_En_3_Fig3_HTML.jpg](img/A459092_1_En_3_Fig3_HTML.jpg)

图 3-3 切换暗黑模式前

如果你点击 `ToggleButton` 按钮，应该会看到类似图 3-4 所示的屏幕效果。

![A459092_1_En_3_Fig4_HTML.jpg](img/A459092_1_En_3_Fig4_HTML.jpg)

图 3-4 切换暗黑模式后

请注意，切换按钮并未受到 `SetBackgroundColour` 方法的影响。同时，列表控件的列标题也没有改变颜色。遗憾的是，wxPython 并未提供对列标题的访问接口，因此无法操控它们的颜色。

无论如何，让我们花点时间看看暗黑模式代码是如何使用的。首先我们需要导入它。在这个例子中，模块名为 `dark_mode`。要实际调用它，我们需要查看 `ToggleButton` 的事件处理程序。

```python
darkMode.darkMode(self, self.defaultColor)
```

如你所见，我们只需调用 `darkMode.darkMode`，并传入面板对象和在 `wx.Panel` 的 `init` 方法开头设置的 `defaultColor` 即可。这就是我们需要做的全部工作。或许我们应该用一个变量来接收返回值，但在这个例子中我们并不关心。

> 注意
> 在 wxPython 4 (Phoenix) 中，`InsertStringItem` 和 `SetStringItem` 方法已被弃用。从 wxPython 4 开始，应分别使用 `InsertItem` 和 `SetItem` 替代。

现在我们已经完成了，你也可以为你的应用程序创建暗黑模式了。将来，我希望进一步泛化这个功能，制作成一个颜色更改脚本，可以传入任意我想要的颜色。如果能把它做成一个混入类（mix-in），那就更酷了。不过那是未来的事情了。现在，尽情享受吧！

## 食谱 3-3. 如何实现窗口/对话框的淡入效果

### 问题

Microsoft Outlook 和其他一些程序有一个很酷的视觉小技巧：它们会显示一个状态对话框，先淡入视图，然后稳定显示，最后再淡出。wxPython 工具包提供了一种简单的方法来实现这一效果，即通过改变任何顶层小部件的 alpha 透明度。该小部件的所有子部件也会继承其透明度，因此你不会只看到应用程序的背景在淡入淡出。

### 解决方案

在这个例子中，我将使用一个框架对象作为顶层对象，并使用一个定时器来每秒将 alpha 透明度改变 5 个单位。定时器的事件处理程序将使框架淡入视图，然后再淡出。值的范围是 0–255，其中 0 表示完全透明，255 表示完全不透明。

```python
import wx
class Fader(wx.Frame):
    def __init__(self):
        wx.Frame.__init__(self, None, title='Fader Example')
        self.amount = 5
        self.delta = 5
        panel = wx.Panel(self, wx.ID_ANY)
        self.SetTransparent(self.amount)

        # 淡入淡出定时器
        self.timer = wx.Timer(self, wx.ID_ANY)
        self.timer.Start(60)
        self.Bind(wx.EVT_TIMER, self.AlphaCycle)
    def AlphaCycle(self, evt):
        """
        让窗口淡入淡出
        """
        self.amount += self.delta
        if self.amount >= 255:
            self.delta = -self.delta
            self.amount = 255
        if self.amount <= 0:
            self.amount = 0
            self.delta = 5
        self.SetTransparent(self.amount)
if __name__ == '__main__':
    app = wx.App(False)
    frm = Fader()
    frm.Show()
    app.MainLoop()
```

### 工作原理

如你所见，要改变顶层窗口的透明度，只需调用该窗口的 `SetTransparent()` 方法，并传入要设置的数值即可。在我过去的某些应用中，当需要让警告信息淡入时（例如需要让用户知道收到了新邮件），我确实使用过这个方法。

虽然这个技巧并非在所有应用中都会用到，但当你需要以弹出方式向用户显示自定义消息时，它非常有用。此外，`wx.lib.agw` 中还有一个 `ToasterBox` 控件。它是一个用纯 Python 编写的自定义控件，内置了许多便捷功能，因此你无需像本技巧中这样自己动手实现。不妨去看看！

## 技巧 3-4. 让文本闪烁

### 问题

在互联网早期，很多网站都有闪烁的文本和横幅广告，旨在吸引你的注意力。在我短暂担任网页开发者的经历中，甚至有人要求我制作过这样的效果。有些人也希望在桌面应用中拥有闪烁的文本。因此，在本技巧中，我们将学习如何实现这一效果（见图 3-5）。

### 解决方案

![A459092_1_En_3_Fig5_HTML.jpg](img/A459092_1_En_3_Fig5_HTML.jpg)
图 3-5 颜色变化的文本

作为我们的第一个小把戏，我们将完全按照要求，创建一些“随机”改变颜色的文本。让我们来看看。

```python
import random
import time
import wx
class MyPanel(wx.Panel):
    """"""
    def __init__(self, parent):
        """构造函数"""
        wx.Panel.__init__(self, parent)
        self.font = wx.Font(12, wx.DEFAULT, wx.NORMAL, wx.NORMAL)
        self.label = "我闪个不停！"
        self.flashingText = wx.StaticText(self, label=self.label)
        self.flashingText.SetFont(self.font)
        self.timer = wx.Timer(self)
        self.Bind(wx.EVT_TIMER, self.update, self.timer)
        self.timer.Start(1000)
    def update(self, event):
        """"""
        colors = ["blue", "green", "red", "yellow"]
        self.flashingText.SetLabel(self.label)
        self.flashingText.SetForegroundColour(random.choice(colors))
class MyFrame(wx.Frame):
    """"""
    def __init__(self):
        """构造函数"""
        wx.Frame.__init__(self, None, title="闪烁的文本！")
        panel = MyPanel(self)
        self.Show()
if __name__ == "__main__":
    app = wx.App(False)
    frame = MyFrame()
    app.MainLoop()
```

### 工作原理

基本上，你只需要一个 `wx.StaticText` 实例和一个 `wx.Timer`。在这个例子中，文本会每秒“闪烁”一次，并改变成不同的颜色。

注意：`SetForegroundColour` 方法并非在所有平台的所有控件上都有效，因为某些平台的原生控件并未实现此方法。

### 创建变化的文本

![A459092_1_En_3_Fig6_HTML.jpg](img/A459092_1_En_3_Fig6_HTML.jpg)
图 3-6 变化的文本

有些管理者可能希望让文本不仅闪烁，还能变化（见图 3-6），从而为应用增添更多炫酷效果。让我们更新之前的例子来实现这一点：

```python
import random
import time
import wx
class MyPanel(wx.Panel):
    """"""
    def __init__(self, parent):
        """构造函数"""
        wx.Panel.__init__(self, parent)
        self.font = wx.Font(12, wx.DEFAULT, wx.NORMAL, wx.NORMAL)
        self.flashingText = wx.StaticText(self, label="我闪个不停！")
        self.flashingText.SetFont(self.font)
        self.timer = wx.Timer(self)
        self.Bind(wx.EVT_TIMER, self.update, self.timer)
        self.timer.Start(1000)
    def update(self, event):
        """"""
        now = int(time.time())
        mod = now % 2
        print (now)
        print (mod)
        if mod:
            self.flashingText.SetLabel("当前时间：%i" % now)
        else:
            self.flashingText.SetLabel("哎呀！现在是模零时间！")
        colors = ["blue", "green", "red", "yellow"]
        self.flashingText.SetForegroundColour(random.choice(colors))
class MyFrame(wx.Frame):
    """"""
    def __init__(self):
        """构造函数"""
        wx.Frame.__init__(self, None, title="闪烁的文本！")
        panel = MyPanel(self)
        self.Show()
if __name__ == "__main__":
    app = wx.App(False)
    frame = MyFrame()
    app.MainLoop()
```

这里我们只是用 Python 的取模运算符来决定文本要变成什么。不过，你也可以创建一个可能的文本字符串列表，用 Python 的 `random` 模块来选择一个，或者干脆不用随机，而是按顺序循环遍历它们。

现在，你的武器库里又多了一个新技巧，可以用来对付那些老派的管理者或老板了。你甚至可能会发现本章中使用的技术对于完成其他完全不同的事情也很有用。这可能不是最有趣的功能，但学会如何有效使用 `wx.Timer` 是非常有用的。