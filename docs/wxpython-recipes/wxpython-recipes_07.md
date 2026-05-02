# 5. 向导技巧

## 技巧 5-1\. 创建一个简单的向导

### 问题

有时你会发现，你需要让用户逐步完成应用程序的设置或插件的安装。执行这类操作的标准界面称为向导！

注意

本技巧中的代码改编自 wxPython 演示应用

### 解决方案

![A459092_1_En_5_Fig1_HTML.jpg](img/A459092_1_En_5_Fig1_HTML.jpg)

图 5-1

一个简单的向导示例

当你在 wxPython 中需要使用向导时，你需要以一种特殊的方式导入它。你不能仅仅导入 wx，而必须执行以下操作：

from wx.adv import Wizard, WizardPage

附注：在 wxPython 3 及更早版本中，`Wizard` 类位于 `wx.wizard.Wizard` 中，而不是 `wx.adv.Wizard`。我们将在本章的第二个技巧中看到一个例子。

有两种主要的向导页面类型：`WizardPageSimple` 和 `PyWizardPage`。前者是最简单的，因此我们将在简单的示例中使用它。

以下是代码。

```
import wx
from wx.adv import Wizard, WizardPageSimple
class TitledPage(WizardPageSimple):
""""""
def __init__(self, parent, title):
"""构造函数"""
WizardPageSimple.__init__(self, parent)
sizer = wx.BoxSizer(wx.VERTICAL)
self.SetSizer(sizer)
title = wx.StaticText(self, -1, title)
title.SetFont(wx.Font(18, wx.SWISS, wx.NORMAL, wx.BOLD))
sizer.Add(title, 0, wx.ALIGN_CENTRE|wx.ALL, 5)
sizer.Add(wx.StaticLine(self, -1), 0, wx.EXPAND|wx.ALL, 5)
def main():
""""""
wizard = Wizard(None, -1, "简单向导")
page1 = TitledPage(wizard, "页面 1")
page2 = TitledPage(wizard, "页面 2")
page3 = TitledPage(wizard, "页面 3")
page4 = TitledPage(wizard, "页面 4")
WizardPageSimple.Chain(page1, page2)
WizardPageSimple.Chain(page2, page3)
WizardPageSimple.Chain(page3, page4)
wizard.FitToPage(page1)
wizard.RunWizard(page1)
wizard.Destroy()
if __name__ == "__main__":
app = wx.App(False)
main()
app.MainLoop()
```

### 工作原理

代码量不小。让我们拆解一下，看看能否理解。首先，我们导入 wx 和 Wizard 类。接着，我们创建一个继承自 `WizardPageSimple` 的 `TitledPage` 类。这个类将作为向导中所有页面的基础。它基本上定义了一个页面，该页面有一个居中的 18 号字体标题，标题下方有一条线。

在 `main` 函数中，我们找到了真正的核心部分。在这里，我们使用以下语法创建向导：`wx.wizard.Wizard(None, -1, "简单向导")`。这为向导指定了父窗口为 None、一个 ID 和一个标题。然后，我们创建了四个页面，它们是前面提到的 `TitledPage` 类的实例。最后，我们使用 `wx.wizard.WizardPageSimple.Chain` 将这些页面链接起来。这使我们能够使用几个自动生成的按钮在页面之间向前和向后翻页。最后几行代码将运行向导，当用户完成后，销毁向导。非常简单，对吧？现在让我们继续看更高级的例子。

### 使用 PyWizardPage

![A459092_1_En_5_Fig2_HTML.jpg](img/A459092_1_En_5_Fig2_HTML.jpg)

图 5-2

一个更高级的向导

在本节中，我们将创建一个 `PyWizardPage` 的子类。我们还将有一个 `WizardPageSimple` 的子类，这样我们就可以混合搭配两者，创建一系列不同的页面。让我们直接看代码，这样你就可以亲眼看到了！

```
import images
import wx
from wx.adv import Wizard, WizardPageSimple, PyWizardPage
class TitledPage(WizardPageSimple):
""""""
def __init__(self, parent, title):
"""构造函数"""
WizardPageSimple.__init__(self, parent)
sizer = wx.BoxSizer(wx.VERTICAL)
self.sizer = sizer
self.SetSizer(sizer)
title = wx.StaticText(self, -1, title)
title.SetFont(wx.Font(18, wx.SWISS, wx.NORMAL, wx.BOLD))
sizer.Add(title, 0, wx.ALIGN_CENTRE|wx.ALL, 5)
sizer.Add(wx.StaticLine(self, -1), 0, wx.EXPAND|wx.ALL, 5)
class UseAltBitmapPage(PyWizardPage):
def __init__(self, parent, title):
PyWizardPage.__init__(self, parent)
self.next = self.prev = None
self.sizer = wx.BoxSizer(wx.VERTICAL)
title = wx.StaticText(self, label=title)
title.SetFont(wx.Font(18, wx.SWISS, wx.NORMAL, wx.BOLD))
self.sizer.Add(title)
self.sizer.Add(wx.StaticText(self, -1,
"此页面使用不同的位图"),
0, wx.ALL, 5)
self.sizer.Layout()
def SetNext(self, next):
self.next = next
def SetPrev(self, prev):
self.prev = prev
def GetNext(self):
return self.next
def GetPrev(self):
return self.prev
def GetBitmap(self):



# 通常你不需要重写这个方法

# 因为可以在 wxWizardPageSimple 构造函数中设置非默认位图，但如果你需要

# 根据向导内容动态更改位图，或者还需要更改

# 下一页/上一页的顺序，那么可以通过重写

# GetBitmap 来实现。
return images.WizTest2.GetBitmap()
def main():
""""""
wizard = Wizard(None, -1, "动态向导",
images.WizTest1.GetBitmap())
page1 = TitledPage(wizard, "第 1 页")
page2 = TitledPage(wizard, "第 2 页")
page3 = TitledPage(wizard, "第 3 页")
page4 = UseAltBitmapPage(wizard, "第 4 页")
page5 = TitledPage(wizard, "第 5 页")
wizard.FitToPage(page1)
page5.sizer.Add(wx.StaticText(page5, -1, "\n 这是最后一页。"))

# 设置页面的初始顺序
page1.SetNext(page2)
page2.SetPrev(page1)
page2.SetNext(page3)
page3.SetPrev(page2)
page3.SetNext(page4)
page4.SetPrev(page3)
page4.SetNext(page5)
page5.SetPrev(page4)
wizard.GetPageAreaSizer().Add(page1)
wizard.RunWizard(page1)
wizard.Destroy()
if __name__ == "__main__":
app = wx.App(False)
main()
app.MainLoop()
```

这段代码的开头部分与之前的代码非常相似。在这个示例中，我们还导入了一个 images 模块，其中包含几个 PyEmbeddedImage 对象，我们将用它们来演示如何向向导页面添加位图。总之，第一个类与之前的完全相同。接下来，我们创建一个 UseAltBitmapPage 类，它是 PyWizardPage 的子类。我们需要重写几个方法才能使其正常工作，但这些方法都相当直观。这个页面仅用于更改某一页的位图图像。

在 main 函数中，我们创建向导的方式与之前略有不同。

```
wizard = wiz.Wizard(None, -1, "动态向导",
images.WizTest1.GetBitmap())
```

如你所见，这种方法允许我们添加一个位图，该位图将显示在向导页面的左侧。之后，我们创建了五个页面，其中四个是 TitledPage 的实例，一个是 UseAltBitmapPage 的实例。我们将向导适配到第一页，然后看到了一些奇怪的东西。

```
page5.sizer.Add(wx.StaticText(page5, -1, "\n 这是最后一页。"))
```

这是做什么用的？嗯，这是一种向页面添加控件的笨拙方式。为了让用户知道他们已经到达最后一页，我们添加了一个 StaticText 实例，明确告知他们已到达终点。接下来的几行代码使用 SetNext 和 SetPrev 设置了页面的顺序。虽然这些方法让你能更精细地控制页面顺序，但它们不如 WizardPageSimple.Chain 方法方便。最后几行代码与之前的示例相同。

现在你已经知道如何创建 wxPython 中包含的两种类型的向导了。你还学会了一个有趣的小技巧来更改向导中按钮的标签。如果你觉得我遗漏了什么，请告诉我，我会更新这篇文章或写一篇后续文章。

## 配方 5-2\. 如何禁用向导的“下一步”按钮

### 问题

![A459092_1_En_5_Fig3_HTML.jpg](img/A459092_1_En_5_Fig3_HTML.jpg)

图 5-3

禁用向导中的“下一步”按钮

向导在正常工作时非常出色，但也可能非常令人恼火。许多向导会禁用其“下一步”按钮，直到你完成配置或填写完表单。在本配方中，我们将探讨如何实现这一点。

### 解决方案

最初提问者的想法是，他们希望用户在能够继续之前填写两个文本控件。这意味着我们需要禁用“下一步”按钮，直到两个文本控件中都有内容。我想到了一个主意：使用 wx.Timer 每秒检查一次文本控件，看它们是否有数据。如果有，那么定时器的事件处理程序将启用“下一步”按钮。让我们先看看向导页面类。以下示例适用于 wxPython Classic：

```

# wxPython Classic 版
import wx
import wx.wizard
class WizardPage(wx.wizard.PyWizardPage):
def __init__(self, parent, title):
wx.wizard.PyWizardPage.__init__(self, parent)
self.next = None
self.prev = None
self.initializeUI(title)
def initializeUI(self, title):

# 创建网格布局管理器
self.sizer = wx.GridBagSizer()
self.SetSizerAndFit(self.sizer)
def addWidget(self, widget, pos, span):
self.sizer.Add(widget, pos, span, wx.EXPAND)

# getters and setters
def SetPrev(self, prev):
self.prev = prev
def SetNext(self, next):
self.next = next
def GetPrev(self):
return self.prev
def GetNext(self):
return self.next
```

### 工作原理

这是一个非常标准的 PyWizardPage 子类。它只是初始化了“上一步”和“下一步”按钮，为实际添加页面做准备。让我们继续，看看如何实际使用这个类。

将以下代码添加到与之前代码相同的文件中：

```
class MyWizard(wx.wizard.Wizard):
""""""
def __init__(self):
"""构造函数"""
wx.wizard.Wizard.__init__(self, None,
title="禁用下一步")
self.SetPageSize((500, 350))
mypage1 = self.create_page1()
forward_btn = self.FindWindowById(wx.ID_FORWARD)
forward_btn.Disable()
self.timer = wx.Timer(self)
self.Bind(wx.EVT_TIMER, self.onUpdate, self.timer)
self.timer.Start(1)
self.RunWizard(mypage1)
def create_page1(self):
page1 = WizardPage(self, "第 1 页")
d = wx.StaticText(page1, label="测试")
page1.addWidget(d, (2, 1), (1,5))
self.text1 = wx.TextCtrl(page1)
page1.addWidget(self.text1, (3,1), (1,5))
self.text2 = wx.TextCtrl(page1)
page1.addWidget(self.text2, (4,1), (1,5))
page2 = WizardPage(self, "第 2 页")
page2.SetName("page2")
self.text3 = wx.TextCtrl(page2)
self.Bind(wx.wizard.EVT_WIZARD_PAGE_CHANGED, self.onPageChanged)
page3 = WizardPage(self, "第 3 页")



# 设置链接
page2.SetPrev(page1)
page1.SetNext(page2)
page3.SetPrev(page2)
page2.SetNext(page3)
return page1
def onPageChanged(self, event):
""""""
page = event.GetPage()
if page.GetName() == "page2":
self.text3.SetValue(self.text2.GetValue())
def onUpdate(self, event):
"""
如果两个文本控件都有值，则启用“下一步”按钮
"""
value_one = self.text1.GetValue()
value_two = self.text2.GetValue()
if value_one and value_two:
forward_btn = self.FindWindowById(wx.ID_FORWARD)
forward_btn.Enable()
self.timer.Stop()
def main():
""""""
wizard = MyWizard()
if __name__ == "__main__":
app = wx.App(False)
main()
app.MainLoop()
```

我们来稍微分解一下。我们要看的第一个类是 `MyWizard`，它也是所有核心操作发生的地方。`MyWizard` 是 wxPython 的 `Wizard` 类的子类。在 `__init__` 方法中，我们创建了一个页面，并找到“下一步”按钮以便禁用它。然后我们创建并启动计时器对象，同时将其绑定到 `onUpdate` 方法。最后，我们运行向导。当我们创建一个向导页面时，我们实例化了 `WizardPage` 类。这个类实际上是不言自明的。总之，我们最终创建了几个放置到向导页面上的控件。唯一另一个有趣的部分在 `onUpdate` 方法中。在这里，我们检查用户是否在两个文本控件中都输入了数据。

如果都输入了，我们就找到“下一步”按钮，启用它，并停止计时器。这里有一个潜在的 bug。如果用户在填写完两个控件后又删除了某些内容，会发生什么？“下一步”按钮不会再次自动禁用。下面是修复了该问题的 `onUpdate` 方法更新版本。

```
def onUpdate(self, event):
"""
如果两个文本控件都有值，则启用“下一步”按钮
"""
value_one = self.text1.GetValue()
value_two = self.text2.GetValue()
forward_btn = self.FindWindowById(wx.ID_FORWARD)
if value_one and value_two:
forward_btn.Enable()
else:
if forward_btn.IsEnabled():
forward_btn.Disable()
```

这里我们从未停止计时器。相反，计时器会持续检查文本控件的值，如果发现其中一个没有数据且“下一步”按钮已启用，处理程序就会禁用该按钮。

### 使其适用于 wxPython 4/Phoenix

现在你已经理解了代码的工作原理，让我们修改代码，使其能在最新版本的 wxPython 中运行。在 wxPython 4 中，`wx.wizard` 模块被移到了 `wx.adv`。因此，我们需要相应地编辑代码，如下所示：

```
import wx
from wx.adv import Wizard, WizardPage
class MyWizardPage(WizardPage):
def __init__(self, parent, title):
WizardPage.__init__(self, parent)
self.next = None
self.prev = None
self.initializeUI(title)
def initializeUI(self, title):

# 创建网格布局管理器
self.sizer = wx.GridBagSizer()
self.SetSizer(self.sizer)
def addWidget(self, widget, pos, span):
self.sizer.Add(widget, pos, span, wx.EXPAND)

# getters 和 setters
def SetPrev(self, prev):
self.prev = prev
def SetNext(self, next):
self.next = next
def GetPrev(self):
return self.prev
def GetNext(self):
return self.next
class MyWizard(Wizard):
""""""
def __init__(self):
"""构造函数"""
Wizard.__init__(self, None,
title="禁用下一步")
self.SetPageSize((500, 350))
mypage1 = self.create_page1()
forward_btn = self.FindWindowById(wx.ID_FORWARD)
forward_btn.Disable()
self.timer = wx.Timer(self)
self.Bind(wx.EVT_TIMER, self.onUpdate, self.timer)
self.timer.Start(1)
self.RunWizard(mypage1)
def create_page1(self):
page1 = MyWizardPage(self, "页面 1")
d = wx.StaticText(page1, label="测试")
page1.addWidget(d, (2, 1), (1,5))
self.text1 = wx.TextCtrl(page1)
page1.addWidget(self.text1, (3,1), (1,5))
self.text2 = wx.TextCtrl(page1)
page1.addWidget(self.text2, (4,1), (1,5))
page2 = MyWizardPage(self, "页面 2")
page2.SetName("page2")
self.text3 = wx.TextCtrl(page2)
self.Bind(wx.adv.EVT_WIZARD_PAGE_CHANGED, self.onPageChanged)
page3 = MyWizardPage(self, "页面 3")

# 设置链接
page2.SetPrev(page1)
page1.SetNext(page2)
page3.SetPrev(page2)
page2.SetNext(page3)
return page1
def onPageChanged(self, event):
""""""
page = event.GetPage()
if page.GetName() == "page2":
self.text3.SetValue(self.text2.GetValue())
def onUpdate(self, event):
"""
如果两个文本控件都有值，则启用“下一步”按钮
"""
value_one = self.text1.GetValue()
value_two = self.text2.GetValue()
if value_one and value_two:
forward_btn = self.FindWindowById(wx.ID_FORWARD)
forward_btn.Enable()
self.timer.Stop()
def main():
""""""
wizard = MyWizard()
if __name__ == "__main__":
app = wx.App(False)
main()
app.MainLoop()
```

你会注意到，现在我们直接导入了 `Wizard` 和 `WizardPage` 类。另一个变化是事件绑定。我们从 `wx.wizard.EVT_WIZARD_PAGE_CHANGED` 改为了 `wx.adv.EVT_WIZARD_PAGE_CHANGED`。除此之外，代码是相同的。

## 配方 5-3\. 如何创建通用向导

### 问题

有时你会发现，你想要创建一个功能无法轻易塞入 wxPython 的 `Wizard` 实现的向导。当这种情况发生时，你实际上可以使用 wxPython 的其他控件来创建你自己的向导。

### 解决方案

如果你看看 wxPython 的 `Wizard` 是如何设计的，你会很快意识到它只是一系列面板，底部有一些用于导航的按钮。这听起来就像是你只需要编写一个包含导航按钮的面板类，并在其中嵌套向导面板（或页面）。让我们尝试使用这个想法来编写我们自己的简单向导。我们将从嵌套的向导页面开始：

```
import wx
class WizardPage(wx.Panel):
"""一个简单的向导页面"""
def __init__(self, parent, title=None):
"""构造函数"""
wx.Panel.__init__(self, parent)
sizer = wx.BoxSizer(wx.VERTICAL)
self.SetSizer(sizer)
if title:
title = wx.StaticText(self, -1, title)
title.SetFont(wx.Font(18, wx.SWISS, wx.NORMAL, wx.BOLD))
sizer.Add(title, 0, wx.ALIGN_CENTRE|wx.ALL, 5)
sizer.Add(wx.StaticLine(self, -1), 0, wx.EXPAND|wx.ALL, 5)
```

### 工作原理

这段代码所做的就是创建一个简单的面板，如果 `title` 参数设置为 `None` 以外的值，面板上会有一个标签。现在让我们将主面板添加到包含上述代码的同一个文件中。

```
class WizardPanel(wx.Panel):
""""""
def __init__(self, parent):
"""构造函数"""
wx.Panel.__init__(self, parent=parent)
self.pages = []
self.page_num = 0
self.mainSizer = wx.BoxSizer(wx.VERTICAL)
self.panelSizer = wx.BoxSizer(wx.VERTICAL)
btnSizer = wx.BoxSizer(wx.HORIZONTAL)

# 添加上一页/下一页按钮
self.prevBtn = wx.Button(self, label="上一页")
self.prevBtn.Bind(wx.EVT_BUTTON, self.onPrev)
btnSizer.Add(self.prevBtn, 0, wx.ALL|wx.ALIGN_RIGHT, 5)
self.nextBtn = wx.Button(self, label="下一页")
self.nextBtn.Bind(wx.EVT_BUTTON, self.onNext)
btnSizer.Add(self.nextBtn, 0, wx.ALL|wx.ALIGN_RIGHT, 5)

# 完成布局
self.mainSizer.Add(self.panelSizer, 1, wx.EXPAND)
self.mainSizer.Add(btnSizer, 0, wx.ALIGN_RIGHT)
self.SetSizer(self.mainSizer)
def addPage(self, title=None):
""""""
panel = WizardPage(self, title)
self.panelSizer.Add(panel, 2, wx.EXPAND)
self.pages.append(panel)
if len(self.pages) > 1:

# 隐藏第一个之后的所有面板
panel.Hide()
self.Layout()
def onNext(self, event):
""""""
pageCount = len(self.pages)
if pageCount-1 != self.page_num:
self.pages[self.page_num].Hide()
self.page_num += 1
self.pages[self.page_num].Show()
self.panelSizer.Layout()
else:
print("已到达页面末尾！")
if self.nextBtn.GetLabel() == "完成":

# 关闭应用
self.GetParent().Close()
if pageCount == self.page_num+1:



# 修改标签
self.nextBtn.SetLabel("完成")
def onPrev(self, event):
""""""
pageCount = len(self.pages)
if self.page_num-1 != -1:
self.pages[self.page_num].Hide()
self.page_num -= 1
self.pages[self.page_num].Show()
self.panelSizer.Layout()
else:
print("您已经在第一页了！")
class MainFrame(wx.Frame):
""""""
def __init__(self):
"""构造方法"""
wx.Frame.__init__(self, None, title="通用向导", size=(800,600))
self.panel = WizardPanel(self)
self.panel.addPage("第 1 页")
self.panel.addPage("第 2 页")
self.panel.addPage("第 3 页")
self.Show()
if __name__ == "__main__":
app = wx.App(False)
frame = MainFrame()
app.MainLoop()
```

这部分代码是主要操作所在。它会创建用于导航的按钮，并允许你添加向导页面。不过，这段代码还有很多可以扩展的地方。例如，我们可能需要在某些情况下（比如要求用户先填写某些内容才能继续）禁用“下一步”或“上一步”按钮。此外，如果能有一些其他页面类，除了标题标签外还包含其他控件，那就更好了。

我将把这些改进留给你来完成。就目前而言，这段代码已经为你创建自定义向导打下了良好的基础。你可以根据正在进行的项目，添加所有你认为合适的附加功能。祝你编程愉快！

