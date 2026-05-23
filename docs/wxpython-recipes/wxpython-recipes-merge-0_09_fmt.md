# 10. 使用框架

## 配方 10-1\. 使用 wx.Frame 样式

### 问题

wxPython 的 Frame 控件几乎用于所有 wxPython 应用程序。它上面有最小化、最大化和关闭按钮，以及顶部的标题，用于标识应用程序。`wx.Frame` 类允许你修改其样式，从而可以移除或禁用各种按钮和功能。在本章中，我们将探讨一些可以改变 `wx.Frame` 控件行为的方法。具体来说，我将涵盖以下内容：

*   创建默认框架的不同方法
*   如何创建没有标题栏的框架
*   如何创建禁用关闭按钮的框架
*   如何创建没有最大化或最小化按钮的框架
*   如何创建无法调整大小的框架
*   如何创建没有系统菜单的框架
*   如何让你的框架保持在其他窗口之上

### 解决方案

![A459092_1_En_10_Fig1_HTML.jpg](img/A459092_1_En_10_Fig1_HTML.jpg)

图 10-1 默认的框架样式

先看看默认样式是如何工作的，然后对其进行修改以观察效果，这总是一个好主意。那么，让我们从框架的默认样式开始：`wx.DEFAULT_FRAME_STYLE`。你可以通过三种不同的方式创建一个使用 `wx.DEFAULT_FRAME_STYLE`（或其等效样式）的框架。第一种也是最简单的方法就是像下面这样做：

```python
import wx
class DefaultFrame(wx.Frame):
    """
    默认框架
    """
    def __init__(self):
        """构造函数"""
        wx.Frame.__init__(self, None, title="默认框架")
        panel = wx.Panel(self)
        self.Show()
if __name__ == "__main__":
    app = wx.App(False)
    frame = DefaultFrame()
    app.MainLoop()
```

### 工作原理

这将创建一个具有所有用户期望的正常功能的普通框架。现在，让我们通过传递 `wx.DEFAULT_FRAME_STYLE` 来稍微修改一下。

```python
import wx
class DefaultFrame(wx.Frame):
    """
    默认框架
    """
    def __init__(self):
        """构造函数"""
        wx.Frame.__init__(self, None, title="默认框架",
                          style=wx.DEFAULT_FRAME_STYLE)
        panel = wx.Panel(self)
        self.Show()
if __name__ == "__main__":
    app = wx.App(False)
    frame = DefaultFrame()
    app.MainLoop()
```

这段代码与之前的代码执行**完全相同**的操作。现在，如果你做一些研究，你会发现 `wx.DEFAULT_FRAME_STYLE` 等同于传递以下内容：

```python
wx.MINIMIZE_BOX | wx.MAXIMIZE_BOX | wx.RESIZE_BORDER | wx.SYSTEM_MENU
| wx.CAPTION | wx.CLOSE_BOX | wx.CLIP_CHILDREN
```

那么，让我们再修改一次代码，以展示这是如何工作的。

```python
import wx
class DefaultFrame(wx.Frame):
    """
    默认框架
    """
    def __init__(self):
        """构造函数"""
        default = (wx.MINIMIZE_BOX | wx.MAXIMIZE_BOX | wx.RESIZE_BORDER
                   | wx.SYSTEM_MENU | wx.CAPTION | wx.CLOSE_BOX
                   | wx.CLIP_CHILDREN)
        wx.Frame.__init__(self, None, title="默认框架", style=default)
        panel = wx.Panel(self)
        self.Show()
if __name__ == "__main__":
    app = wx.App(False)
    frame = DefaultFrame()
    app.MainLoop()
```

这很简单。现在，我们准备好开始实验了！

## 创建没有标题栏的框架

![A459092_1_En_10_Fig2_HTML.jpg](img/A459092_1_En_10_Fig2_HTML.jpg)

图 10-2 没有标题栏的框架

让我们创建一个没有标题栏的框架（见图 10-2）。标题栏是容纳框架顶部按钮和应用程序标题的部分。

```python
import wx
class NoCaptionFrame(wx.Frame):
    """"""
    def __init__(self):
        """构造函数"""
        no_caption = (wx.MINIMIZE_BOX | wx.MAXIMIZE_BOX | wx.RESIZE_BORDER
                      | wx.SYSTEM_MENU | wx.CLOSE_BOX | wx.CLIP_CHILDREN)
        wx.Frame.__init__(self, None, title="无标题栏", style=no_caption)
        panel = wx.Panel(self)
        self.Show()
if __name__ == "__main__":
    app = wx.App(False)
    frame = NoCaptionFrame()
    app.MainLoop()
```

当这段代码运行时，面板被压缩在框架的左上角。你可以调整框架大小，面板会“卡”到位，但看起来有点奇怪。你可能还会注意到，你无法关闭此应用程序，因为它上面没有关闭按钮。你需要终止你的 Python 进程才能关闭此应用程序。

注意

这段特定的代码在 Mac OS X El Capitan 上不会移除标题栏。

## 创建禁用关闭按钮的框架

![A459092_1_En_10_Fig3_HTML.jpg](img/A459092_1_En_10_Fig3_HTML.jpg)

图 10-3 禁用关闭按钮的框架

一些程序员认为他们需要一个没有关闭按钮的框架。嗯，你实际上无法（在 Windows 上）在保留其他按钮的同时移除关闭按钮，但你可以禁用关闭按钮。在 Linux 上，关闭按钮实际上会被移除。代码如下。

```python
import wx
class NoCloseFrame(wx.Frame):
    """
    此框架没有关闭框，并且关闭菜单被禁用
    """
    def __init__(self):
        """构造函数"""
        no_close = (wx.MINIMIZE_BOX | wx.MAXIMIZE_BOX | wx.RESIZE_BORDER
                    | wx.SYSTEM_MENU | wx.CAPTION | wx.CLIP_CHILDREN)
        wx.Frame.__init__(self, None, title="无关闭", style=no_close)
        panel = wx.Panel(self)
        self.Show()
if __name__ == "__main__":
    app = wx.App(False)
    frame = NoCloseFrame()
    app.MainLoop()
```

当然，在 Windows 上你同样无法关闭此应用程序，所以这是一个相当烦人的应用程序。你可能想添加一个 `wx.Button` 来关闭它。在 Linux 上，你可以通过双击左上角来关闭它。

## 创建没有最大化/最小化按钮的框架

![A459092_1_En_10_Fig4_HTML.jpg](img/A459092_1_En_10_Fig4_HTML.jpg)

图 10-4 没有最大化或最小化按钮的框架

有时你会想创建一个无法最小化或最大化的应用程序。如果要做就做彻底，让我们创建一个也不会出现在任务栏中的应用程序！

```python
import wx
class NoMaxMinFrame(wx.Frame):
    """
    此框架没有最大化或最小化按钮
    """
    def __init__(self):
        """构造函数"""
        no_caption = (wx.RESIZE_BORDER | wx.SYSTEM_MENU | wx.CAPTION
                      | wx.CLOSE_BOX | wx.CLIP_CHILDREN
                      | wx.FRAME_NO_TASKBAR)
        wx.Frame.__init__(self, None, title="无最大/最小", style=no_caption)
        panel = wx.Panel(self)
        self.Show()
if __name__ == "__main__":
    app = wx.App(False)
    frame = NoMaxMinFrame()
    app.MainLoop()
```

如你所见，我们只是移除了 `wx.MINIMIZE_BOX` 和 `wx.MAXIMIZE_BOX` 样式标志，并添加了 `wx.FRAME_NO_TASKBAR` 样式标志。这在 Windows 7 上运行良好，但在 Linux 和 Mac OS X 上，我注意到最大化按钮没有被移除。

## 创建不可调整大小的框架

![A459092_1_En_10_Fig5_HTML.jpg](img/A459092_1_En_10_Fig5_HTML.jpg)

图 10-5 无法调整大小的框架

有时你会想创建一个无法调整大小的框架。你可以使用 `SetSizeHints`，或者直接设置一些框架样式标志。我们将在这里采用后者。

```python
import wx
class NoResizeFrame(wx.Frame):
    """
    此框架无法调整大小。它只能被最小化和关闭
    """
    def __init__(self):
        """构造函数"""
        no_resize = wx.DEFAULT_FRAME_STYLE & ~ (wx.RESIZE_BORDER |
                                                wx.MAXIMIZE_BOX)
        wx.Frame.__init__(self, None, title="无调整大小", style=no_resize)
        panel = wx.Panel(self)
        self.Show()
if __name__ == "__main__":
    app = wx.App(False)
    frame = NoResizeFrame()
    app.MainLoop()
```

请注意，这里我们使用位运算符从 `wx.DEFAULT_FRAME_STYLE` 中移除了三个样式标志。如你所见，这给了我们一个无法以任何方式调整大小的框架。

## 创建没有系统菜单的框架

![A459092_1_En_10_Fig6_HTML.jpg](img/A459092_1_En_10_Fig6_HTML.jpg)

图 10-6 没有系统菜单的框架

这是一个相当愚蠢的需求，但我见过有人提出。基本上，他们想移除所有按钮，但保留标题。以下是实现方法。

```python
import wx
class NoSystemMenuFrame(wx.Frame):
    """
    没有系统菜单，这意味着标题栏存在，但没有按钮，
    点击框架左上角也没有菜单
    """
    def __init__(self):
        """构造函数"""
        no_sys_menu = wx.CAPTION
        wx.Frame.__init__(self, None, title="无系统菜单",
                          style=no_sys_menu)
        panel = wx.Panel(self)
        self.Show()
if __name__ == "__main__":
    app = wx.App(False)
    frame = NoSystemMenuFrame()
    app.MainLoop()
```

你会注意到，我们只是将样式标志减少到只有一个：`wx.CAPTION`。

## 创建保持在顶层的框架

![A459092_1_En_10_Fig7_HTML.jpg](img/A459092_1_En_10_Fig7_HTML.jpg)

图 10-7 保持在其它应用程序之上的框架

很多程序员都问过这个问题。他们希望自己的应用程序保持在所有其他应用程序之上。虽然没有完全可靠的方法来实现这一点，但下面这个小配方在大多数情况下都能奏效：

```python
import wx
class StayOnTopFrame(wx.Frame):
    """
    一个保持在所有其他窗口之上的框架
    """
    def __init__(self):
        """构造函数"""
        on_top = wx.DEFAULT_FRAME_STYLE | wx.STAY_ON_TOP
        wx.Frame.__init__(self, None, title="保持在顶层", style=on_top)
        panel = wx.Panel(self)
        self.Show()
if __name__ == "__main__":
    app = wx.App(False)
    frame = StayOnTopFrame()
    app.MainLoop()
```

这里我们只是使用了默认样式标志，并添加了 `wx.STAY_ON_TOP`。

注意

此示例在 Mac OS X El Capitan 上不起作用。

至此，你应该知道如何编辑几乎所有框架的样式了。还有一些其他样式标志是依赖于操作系统的（例如 `wx.ICONIZE`），或者不太有用。要了解这些标志，我建议查阅文档。同时，运用你的知识继续前进吧。

## 配方 10-2\. 使你的框架最大化或全屏

### 问题

有时你会创建一个应用程序，希望它在打开时立即最大化。虽然我们将在此配方中研究如何实现这一点，但我们还将更进一步，学习如何使我们的应用程序全屏。全屏应用程序实际上会以这样一种方式运行，即你无法在该屏幕上看到任何其他内容（即，甚至看不到任务栏）。

### 解决方案

正如我在介绍中提到的，有时你会希望你的 wxPython 应用程序在首次加载时最大化。或者，你可能希望有一个子框架最大化。这在 wxPython 中非常容易实现，但需要注意一个小“陷阱”。在讨论陷阱之前，让我们先看看代码。

```python
import wx
class MyPanel(wx.Panel):
    """"""
    def __init__(self, parent):
        """"""
        wx.Panel.__init__(self, parent)
class MyFrame(wx.Frame):
    """"""
    def __init__(self):
        """"""
        wx.Frame.__init__(self, None, title="测试最大化")
        panel = MyPanel(self)
        self.Show()
        self.Maximize(True)
if __name__ == "__main__":
    app = wx.App(False)
    frame = MyFrame()
    app.MainLoop()
```

### 工作原理

这里我们有一个相当标准的设置，使用了两个类，一个是 `wx.Panel` 的子类，另一个是 `wx.Frame` 的子类。要使其最大化，我们只需调用框架的 `Maximize()` 方法。这就是陷阱所在。如果你在调用 `Show()` 之前调用 `Maximize`，你可能会看到一个故障。例如，当我在 Windows 7 上先调用 `Maximize` 时，面板没有正确拉伸以完全覆盖框架（见图 10-8 中的截图）。

![A459092_1_En_10_Fig8_HTML.jpg](img/A459092_1_En_10_Fig8_HTML.jpg)

图 10-8 最大化框架时的故障

如你所见，框架在右侧和底部显示了一点点（较深的灰色）。所以，如果你运行上述代码，面板会像预期的那样覆盖框架，并且看起来是统一的。我只在 Windows 上知道这个问题。它在 Mac OS X El Capitan 上运行良好。

有时你可能还需要调用框架的 `Raise()` 方法，使其显示在顶层，或者至少让任务栏闪烁一下以引起用户的注意。

## 使你的应用程序全屏

就个人而言，除了屏幕保护程序类型的应用程序或照片查看器之外，我还没有找到太多好的全屏用例（即覆盖整个屏幕）。但无论如何，以下是完成此任务的常用方法：

```python
import wx
class MyPanel(wx.Panel):
    """"""
    def __init__(self, parent):
        """构造函数"""
        wx.Panel.__init__(self, parent)
        self.Bind(wx.EVT_KEY_DOWN, self.onKey)
    def onKey(self, event):
        """
        检查是否按下 ESC 键，如果按下则退出
        """
        key_code = event.GetKeyCode()
        if key_code == wx.WXK_ESCAPE:
            self.GetParent().Close()
        else:
            event.Skip()
class MyFrame(wx.Frame):
    """"""
    def __init__(self):
        """构造函数"""
        wx.Frame.__init__(self, None, title="测试全屏")
        panel = MyPanel(self)
        self.ShowFullScreen(True)
if __name__ == "__main__":
    app = wx.App(False)
    frame = MyFrame()
    app.MainLoop()
```

请注意，由于应用程序是全屏的，没有带关闭按钮的标题栏，因此没有好的方法来关闭应用程序。因此，我添加了一个按键事件处理程序，以便用户可以按 ESC 键关闭应用程序。

注意

此示例可能不适用于所有平台。

至此，你应该熟悉如何让你的 wxPython 应用程序在启动后进入最大化状态甚至全屏状态。我认为 Mac 用户可能会觉得这个配方最有用，因为我见过很多 Mac 高级用户喜欢将他们的应用程序全屏。

## 配方 10-3. 确保每个框架只有一个实例

### 问题

前几天，我在 StackOverflow 上遇到了一个有趣的问题，那个人试图弄清楚如何只打开一个子框架一次。基本上，他想要子框架（以及其他子框架）的单个实例。在谷歌上搜索一番后，我找到了 wxPython Google Group 的一个旧帖子，其中有一种有趣的方法来实现所需的功能。

### 解决方案

这基本上需要一些元编程，但这是一个有趣的小练习，我认为本书的读者会觉得它很有趣。代码如下。

```python
import wx
class MyPanel(wx.Panel):
    """"""
    def __init__(self, parent):
        """构造函数"""
        wx.Panel.__init__(self, parent)
class SingleInstanceFrame(wx.Frame):
    """"""
    instance = None
    init = 0
    def __new__(self, *args, **kwargs):
        """"""
        if self.instance is None:
            self.instance = wx.Frame.__new__(self)
        elif not self.instance:
            self.instance = wx.Frame.__new__(self)
        return self.instance
    def __init__(self):
        """构造函数"""
        print(id(self))
        if self.init:
            return
        self.init = 1
        wx.Frame.__init__(self, None, title="单实例框架")
        panel = MyPanel(self)
        self.Show()
class MainFrame(wx.Frame):
    """"""
    def __init__(self):
        """构造函数"""
        wx.Frame.__init__(self, None, title="主框架")
        panel = MyPanel(self)
        btn = wx.Button(panel, label="打开框架")
        btn.Bind(wx.EVT_BUTTON, self.open_frame)
        self.Show()
    def open_frame(self, event):
        frame = SingleInstanceFrame()
if __name__ == '__main__':
    app = wx.App(False)
    frame = MainFrame()
    app.MainLoop()
```

这段代码的核心在于 `SingleInstanceFrame` 类，特别是 `__new__` 方法。在这里，我们检查变量 `self.instance` 是否设置为 `None`。如果是，则创建一个新实例。如果用户关闭了框架，我们也会创建一个新实例。这就是 `elif` 语句的作用。它检查实例是否已被删除，如果已被删除，则创建一个新实例。

你还会注意到我们有一个名为 `self.init` 的变量。这用于检查实例是否已经初始化。如果是，`__init__` 将直接返回，而不是重新实例化所有内容。无论如何，我希望你觉得这很有启发性。

这个配方演示了编程中的单例模式，它在解决这个问题时非常有用。当你希望按下按钮时只打开一个框架时，使用单例模式是可行的方法。