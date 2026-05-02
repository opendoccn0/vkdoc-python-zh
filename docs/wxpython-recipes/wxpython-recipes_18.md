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

# 13. 在控件中使用对象

## 配方 13-1. 使用 ObjectListView 替代 ListCtrl

### 问题

wxPython 的 `ListCtrl` 是一个非常方便的控件。不幸的是，它用起来也很麻烦。这一发现促使在莫桑比克传教的 Phillip Piper 编写了 ObjectListView，它是 `wx.ListCtrl` 的一个封装。现在由 wxPython 社区的其他成员维护。

ObjectListView 实际上增加了功能，因为它使用对象来创建行，从而使得从多个列获取信息变得更加容易。Piper 先生还添加了许多其他便利功能，例如更容易添加自定义编辑器、交替行颜色、自动排序行等等！本章将帮助你学习使用 ObjectListView 的一些基础知识，以便你能够在未来的项目中使用它。本章并非对该控件的详尽介绍，因为它的文档实际上已经非常完善了。

需要注意的是，ObjectListView 并不能直接替代标准的列表控件。其设置方式有很大不同。幸运的是，你可以通过 pip 安装 ObjectListView：

> pip install objectlistview

### 解决方案

让我们看一个相当简单的例子。我们将首先创建一个简单的类，ObjectListView 将把它用作数据模型。

```
class Book(object):
"""
Book 对象的模型
包含以下属性：
'ISBN', 'Author', 'Manufacturer', 'Title'
"""
def __init__(self, title, author, isbn, mfg):
self.isbn = isbn
self.author = author
self.mfg = mfg
self.title = title
```

你可以将此代码放入一个单独的文件中，或者将其添加到我们接下来要查看的 wxPython 代码中。这个类所做的只是定义我们的数据模型，它将与 ObjectListView 控件中的列相匹配。现在我们准备查看 wxPython 代码。

```
import wx
from ObjectListView import ObjectListView, ColumnDefn
class MainPanel(wx.Panel):
def __init__(self, parent):
wx.Panel.__init__(self, parent=parent, id=wx.ID_ANY)
self.products = [Book("wxPython in Action", "Robin Dunn",
"1932394621", "Manning"),
Book("Hello World", "Warren and Carter Sande",
"1933988495", "Manning")
]
self.dataOlv = ObjectListView(self, wx.ID_ANY,
style=wx.LC_REPORT|wx.SUNKEN_BORDER)
self.setBooks()

