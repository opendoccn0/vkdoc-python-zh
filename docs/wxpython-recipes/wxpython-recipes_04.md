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

图 3-2

重置后

![A459092_1_En_3_Fig1_HTML.jpg](img/A459092_1_En_3_Fig1_HTML.jpg)

图 3-1

重置前

至此，你已经知道如何重置 wxPython 标准控件的颜色了。这在某些情况下非常有用，但可能并不是你经常需要用到的功能。不过，在需要的时候掌握这个知识还是不错的。

## 食谱 3-2\. 如何创建“深色模式”

### 问题

在之前的一份工作中，有一天我被告知，我的某个程序收到了一个功能请求。用户希望在使用我的应用程序时能有一个“深色模式”，因为夜间使用时，正常的颜色有些刺眼。我的程序是供执法部门在笔记本电脑上使用的，所以我能理解他们在夜间车内运行一个非常明亮的应用程序所带来的困扰。我花了一些时间研究这个问题，并找到了一个适用于大多数控件的解决方案。

### 解决方案

在 wxPython 中让控件改变颜色相当容易。你只需要用到两个方法：`SetBackgroundColour` 和 `SetForegroundColour`。我在实现过程中遇到的主要问题是让 `ListCtrl` / `ObjectListView` 控件正确地改变颜色。你需要遍历每个列表项并单独更改它们的颜色。我使用了交替行颜色，这让事情变得更有趣。我遇到的另一个问题是恢复 `ListCtrl` 的背景颜色。通常，你可以将控件的背景颜色设置为 `wx.NullColour`，它就会恢复为默认颜色。然而，有些控件并不适用这种方式，你必须明确指定一种颜色。还应注意，有些控件似乎完全忽略 `SetBackgroundColour`。其中一个不符合预期的控件是 `wx.ToggleButton`。

现在，问题的介绍已经讲完了，让我们来看看解决方案。将以下代码保存到名为 `dark_mode.py` 的文件中：

```

