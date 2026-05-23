# 15. 使用尺寸器

## 配方 15-1：如何从尺寸器中获取子控件

### 问题

![A459092_1_En_15_Fig1_HTML.jpg](img/A459092_1_En_15_Fig1_HTML.jpg)

图 15-1 从尺寸器中获取子控件

在本节中，我们将学习如何从尺寸器对象中获取子控件。在 wxPython 中，你可能会期望调用尺寸器的`GetChildren()`方法。然而，该方法返回的是`SizerItem`对象的列表，而非实际控件本身的列表。如果你调用`wx.Panel`的`GetChildren()`方法，就能看出区别，因为后者会返回一个控件列表。

### 解决方案

解决这类问题的最佳方法是通过代码实验。当然，由于这是一本书，你可能不想看到我为了最终找到解决方案而经历的所有迭代过程，所以我将直接展示最终结果。

```python
import wx
class MyApp(wx.Frame):
    """"""
    def __init__(self):
        """构造函数"""
        title = '从尺寸器获取子控件'
        wx.Frame.__init__(self, None, title=title)
        panel = wx.Panel(self)
        lbl = wx.StaticText(panel, label="我是一个标签！")
        txt = wx.TextCtrl(panel, value="blah blah")
        btn = wx.Button(panel, label="清除")
        btn.Bind(wx.EVT_BUTTON, self.onClear)
        self.sizer = wx.BoxSizer(wx.VERTICAL)
        self.sizer.Add(lbl, 0, wx.ALL, 5)
        self.sizer.Add(txt, 0, wx.ALL, 5)
        self.sizer.Add(btn, 0, wx.ALL, 5)
        panel.SetSizer(self.sizer)

    def onClear(self, event):
        """
        清除 TextCtrl 控件的按钮事件处理程序
        """
        children = self.sizer.GetChildren()
        for child in children:
            widget = child.GetWindow()
            print(widget)
            if isinstance(widget, wx.TextCtrl):
                widget.Clear()

if __name__ == "__main__":
    app = wx.App(False)
    frame = MyApp()
    frame.Show()
    app.MainLoop()
```

### 工作原理

关键部分在于`onClear`方法。这里我们需要调用`SizerItem`的`GetWindow()`方法来返回实际的控件实例。一旦我们获得了该实例，就可以对控件进行操作，例如更改标签或值，或者在本例中清除文本控件。尝试在`for`循环中添加`print(child)`调用，看看我们获取到的是`SizerItem`而不是控件本身。这可能会很有启发性，也是测试代码是否按预期运行的好方法。事实上，我就是这样快速发现自己做错了。

当你需要遍历一些需要隐藏的子控件时，掌握这段代码会非常有用。或者，如果你有一个表单并想要清除它，这是最简单的方法之一。尝试一下并进行一些实验，看看它有多实用。

## 配方 15-2：如何居中控件

### 问题

多年来，我经常看到有人询问如何在其框架、面板或对话框中居中控件。解决方案其实非常简单。在大多数情况下，你只需要将一个水平 BoxSizer 嵌套在一个带有一些间隔器的垂直 BoxSizer 中即可。在本章中，我将向你展示两三种不同的方法来完成此任务。

### 解决方案#1——使用伪间隔器

![A459092_1_En_15_Fig2_HTML.jpg](img/A459092_1_En_15_Fig2_HTML.jpg)

图 15-2 使用伪间隔器居中按钮

我第一次学习如何居中控件时，被告知可以使用元组作为间隔器。语法看起来有点奇怪，但它是有效的。

```python
import wx
class MainFrame(wx.Frame):
    """"""
    def __init__(self):
        """构造函数"""
        wx.Frame.__init__(self, None, title="居中按钮")
        panel = wx.Panel(self)
        h_sizer = wx.BoxSizer(wx.HORIZONTAL)
        main_sizer = wx.BoxSizer(wx.VERTICAL)
        btn = wx.Button(panel, label="已居中")
        h_sizer.Add(btn, 0, wx.CENTER)
        main_sizer.Add((0,0), 1, wx.EXPAND)
        main_sizer.Add(h_sizer, 0, wx.CENTER)
        main_sizer.Add((0,0), 1, wx.EXPAND)
        panel.SetSizer(main_sizer)
        self.Show()

if __name__ == "__main__":
    app = wx.App(False)
    frame = MainFrame()
    app.MainLoop()
```

### 工作原理

这里我们将一个水平 BoxSizer 嵌套在顶层的垂直 BoxSizer 中。但我们用两个伪间隔器包围了水平尺寸器，这些伪间隔器恰好是元组，它们的比例都设置为 1，并设置了`wx.EXPAND`样式标志。

### 解决方案#2——使用 AddStretchSpacer

wxPython 的尺寸器包含`AddStretchSpacer`方法，这是一个方便的方法，其功能与前面的示例基本相同。让我们来看一下。

```python
import wx
class MainFrame(wx.Frame):
    """"""
    def __init__(self):
        """构造函数"""
        wx.Frame.__init__(self, None, title="居中按钮")
        panel = wx.Panel(self)
        h_sizer = wx.BoxSizer(wx.HORIZONTAL)
        main_sizer = wx.BoxSizer(wx.VERTICAL)
        btn = wx.Button(panel, label="已居中")
        h_sizer.Add(btn, 0, wx.CENTER)
        main_sizer.AddStretchSpacer(prop=1)
        main_sizer.Add(h_sizer, 0, wx.CENTER)
        main_sizer.AddStretchSpacer(prop=1)
        panel.SetSizer(main_sizer)
        self.Show()

if __name__ == "__main__":
    app = wx.App(False)
    frame = MainFrame()
    app.MainLoop()
```

### 工作原理

你会注意到，这里唯一的区别是使用了`AddStretchSpacer`方法，并将其`prop`参数设置为 1。

### 解决方案#3——无需嵌套尺寸器的居中方法

我的一位敏锐的博客读者提到了第三种居中控件的方法，该方法不需要嵌套尺寸器。让我们来看看他们的想法。

```python
import wx
class MainFrame(wx.Frame):
    """"""
    def __init__(self):
        """构造函数"""
        wx.Frame.__init__(self, None, title="居中按钮")
        panel = wx.Panel(self)
        main_sizer = wx.BoxSizer(wx.VERTICAL)
        btn = wx.Button(panel, label="已居中")
        main_sizer.AddStretchSpacer()
        main_sizer.Add(btn, 0, wx.CENTER)
        main_sizer.AddStretchSpacer()
        panel.SetSizer(main_sizer)
        self.Show()

if __name__ == "__main__":
    app = wx.App(False)
    frame = MainFrame()
    app.MainLoop()
```

这里我们只创建了一个垂直尺寸器，添加了一个可拉伸间隔器，然后告诉按钮居中，接着再添加另一个可拉伸间隔器。代码与前面的示例非常相似，只是我们完全没有使用水平尺寸器。特别感谢一位名叫 Yoriz 的朋友向我提及了这一点。

现在你已经了解了在`wx.Frame`或`wx.Panel`中居中控件的几种不同方法。你会发现这对于需要居中在窗口底部的按钮非常有用。我发现居中控件是一种非常常见的操作，也是我在自己的应用程序中需要做的事情，因此针对这个问题有多种解决方案是很好的。

## 配方 15-3：如何让控件自动换行

### 问题

从 wxPython 的 2.9 版本开始，开发者向世界介绍了一种新型尺寸器，它可以获取控件并在调整框架大小时自动让它们“换行”。这种尺寸器被称为`wx.WrapSizer`。出于某种原因，它相对不太为人所知，因此我们将花几分钟时间在本节中介绍如何使用它。通过本节的学习，你将能够使用这个有趣的尺寸器来让你的控件自动换行！

### 解决方案

![A459092_1_En_15_Fig3_HTML.jpg](img/A459092_1_En_15_Fig3_HTML.jpg)

图 15-3 使用 wx.WrapSizer

`wx.WrapSizer`控件的工作方式与`wx.BoxSizer`非常相似。要使用它，你只需实例化它并向其中添加控件即可。让我们来看一个简单的程序。

```python
import random
import wx
from wx.lib.buttons import GenButton

class MyPanel(wx.Panel):
    """"""
    def __init__(self, parent):
        """构造函数"""
        wx.Panel.__init__(self, parent)
        text = "ABCDEFGHIJKLMNOPQRSTUVWXYZ"
        sizer = wx.WrapSizer()
        for letter in text:
            btn = GenButton(self, label=letter)
            r = random.randint(128, 255)
            g = random.randint(128, 255)
            b = random.randint(128, 255)
            btn.SetBackgroundColour(wx.Colour(r,g,b))
            btn.Refresh()
            sizer.Add(btn, 0, wx.ALL, 5)
        self.SetSizer(sizer)

class MyFrame(wx.Frame):
    """"""
    def __init__(self):
        """构造函数"""
        wx.Frame.__init__(self, None, title="WrapSizers", size=(400,500))
        panel = MyPanel(self)
        self.Show()

if __name__ == "__main__":
    app = wx.App(False)
    frame = MyFrame()
    app.MainLoop()
```

### 工作原理

这里我们创建了一个 sizer 实例，然后遍历字母表中的所有字母，为每个字母创建一个按钮。我们还改变了每个按钮的背景颜色，以增加一些变化。如果你还没猜到，这个示例是基于 wxPython 的演示示例。你会注意到，当你调整窗口大小时，按钮会尽可能重新排列。有时，它们甚至可能会稍微改变大小。让我们进一步了解这个 sizer！

`wx.WrapSizer` 可以指定其方向，并且你可以在实例化时传递标志。方向标志有 `wx.HORIZONTAL` 和 `wx.VERTICAL`。水平方向是默认值。根据文档，“`flags` 参数可以是 `EXTEND_LAST_ON_EACH_LINE`（使每行最后一个项目使用该行剩余空间）和 `REMOVE_LEADING_SPACES`（移除行首的间隔元素）的组合值。”除了常规的 `wx.Sizer` 方法外，`WrapSizer` 还有四个额外的方法：`CalcMin`（计算最小尺寸）、`InformFirstDirection`（似乎未被使用）、`IsSpaceItem`（可用于将某些常规项目视为间隔符）和 `RecalcSizes`（实现盒子 sizer 尺寸的计算，然后设置其子项的尺寸）。

至此，你应该已经掌握了足够的知识，可以在自己的应用程序中开始使用 `wx.WrapSizer`。它确实是一个方便的 sizer，尽管你可能创建的需要这种功能的应用程序并不多。但对于那些需要的情况，这个 sizer 非常棒！

# 配方 15-4. 动态添加/移除控件

## 问题

![A459092_1_En_15_Fig4_HTML.jpg](img/A459092_1_En_15_Fig4_HTML.jpg)

图 15-4 添加/移除按钮

许多开发者最终都会遇到的一个相当常见的任务是，在运行时创建或移除控件。使用 wxPython 实现这一点其实非常简单。我自己也时不时需要做这类事情，具体取决于访问我程序的用户类型，以便显示略有不同的选项。例如，管理员可能会获得普通用户无法访问的额外控件。因此，你可能需要动态添加或移除一个包含管理员控件的面板。

## 解决方案

对于这个示例，我决定让它非常简单。这个应用程序所做的就是允许用户添加或移除按钮。以下脚本将创建一个类似于本配方开头所示的窗口。如果你按下“添加”按钮几次，你应该会看到类似图 15-5 中的屏幕。

![A459092_1_En_15_Fig5_HTML.jpg](img/A459092_1_En_15_Fig5_HTML.jpg)

图 15-5 动态添加控件的演示

如你所见，最终你会得到更多的按钮！现在让我们花点时间阅读代码。读完代码后我会立即解释。

```python
import wx
class MyPanel(wx.Panel):
    """"""
    def __init__(self, parent):
        """构造函数"""
        wx.Panel.__init__(self, parent)
        self.number_of_buttons = 0
        self.frame = parent
        self.mainSizer = wx.BoxSizer(wx.VERTICAL)
        controlSizer = wx.BoxSizer(wx.HORIZONTAL)
        self.widgetSizer = wx.BoxSizer(wx.VERTICAL)
        self.addButton = wx.Button(self, label="添加")
        self.addButton.Bind(wx.EVT_BUTTON, self.onAddWidget)
        controlSizer.Add(self.addButton, 0, wx.CENTER|wx.ALL, 5)
        self.removeButton = wx.Button(self, label="移除")
        self.removeButton.Bind(wx.EVT_BUTTON, self.onRemoveWidget)
        controlSizer.Add(self.removeButton, 0, wx.CENTER|wx.ALL, 5)
        self.mainSizer.Add(controlSizer, 0, wx.CENTER)
        self.mainSizer.Add(self.widgetSizer, 0, wx.CENTER|wx.ALL, 10)
        self.SetSizer(self.mainSizer)
    def onAddWidget(self, event):
        """"""
        self.number_of_buttons += 1
        label = "按钮 %s" %  self.number_of_buttons
        name = "button%s" % self.number_of_buttons
        new_button = wx.Button(self, label=label, name=name)
        self.widgetSizer.Add(new_button, 0, wx.ALL, 5)
        self.frame.fSizer.Layout()
        self.frame.Fit()
    def onRemoveWidget(self, event):
        """"""
        if self.widgetSizer.GetChildren():
            self.widgetSizer.Hide(self.number_of_buttons-1)
            self.widgetSizer.Remove(self.number_of_buttons-1)
            self.number_of_buttons -= 1
            self.frame.fSizer.Layout()
            self.frame.Fit()
class MyFrame(wx.Frame):
    """"""
    def __init__(self):
        """构造函数"""
        wx.Frame.__init__(self, parent=None, title="添加 / 移除按钮")
        self.fSizer = wx.BoxSizer(wx.VERTICAL)
        panel = MyPanel(self)
        self.fSizer.Add(panel, 1, wx.EXPAND)
        self.SetSizer(self.fSizer)
        self.Fit()
        self.Show()
if __name__ == "__main__":
    app = wx.App(False)
    frame = MyFrame()
    app.MainLoop()
```

我认为这段代码非常直接，所以我们只关注重点部分。我要指出的第一点是，在显示窗口之前，我调用了窗口的 `Fit()` 方法。我通常避免使用 `Fit`，但在添加或移除按钮时，我遇到了窗口无法正确调整大小的问题，而 `Fit` 解决了这个问题。我应该指出，`Fit` 总是试图让控件适应容器，有时它最终会以我不喜欢的方式来实现。

无论如何，另一个重点在 `onAddWidget` 和 `onRemoveWidget` 方法中。通常，当你添加或移除控件时，需要在容器对象上调用 `Layout()` 方法，使其更新并重新布局控件。奇怪的是，`Fit()` 似乎会自动执行此操作，因此你在前面代码中看到的那些 `Layout()` 调用实际上可以移除。我尝试移除 `Fit` 调用，看看 `Layout` 是否足够，但当你这样做时，窗口不会更新其大小，因此在这种情况下似乎需要 `Fit`。现在，如果你碰巧以不影响窗口整体大小的方式添加或移除控件，我认为 `Layout` 就足够了。

最后，作为补充说明，有时你也会在 `Freeze`/`Thaw` 更新结束时使用 `Layout()`。

至此，你应该已经掌握了动态添加和移除控件的基础知识。一旦你理解了所有概念，这实际上非常简单。我认为你会发现这是非常有用的知识之一，因为多年来我已经多次使用了本章中的技术。