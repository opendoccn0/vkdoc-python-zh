# 在此处重定向文本
sys.stdout = log
def onButton(self, event):
print("你按下了按钮！")
if __name__ == "__main__":
app = wx.App(False)
frame = MyForm().Show()
app.MainLoop()
```

要制作一个适用于 Phoenix 的版本，我们需要继承 `wx.TextCtrl` 并创建我们自己的 `write()` 方法。原因是我们希望自定义文本控件的行为类似于文件对象。这样我们就可以正确地将 stdout 重定向到它。如果你按照这个示例操作，那么这段代码应该与之前 Classic 示例中的代码工作方式相同。

本秘籍提供了一些很棒的信息。在这里，我们学习了如何以线程安全和非线程安全的方式重定向 stdout。我曾参与过几个需要重定向 stdout 的项目，本秘籍中的方法对我来说一直很有效。你可以利用这里的信息，结合之前的秘籍，将 stdout 重定向到你的控件和日志文件中。

## 秘籍 17-3\. 如何使用剪贴板

### 问题

每个经常使用电脑的人都知道他们可以复制和粘贴文本。他们可能不知道的是，当你复制内容时，它会进入一个称为“剪贴板”的位置。大多数程序都提供某种形式的剪贴板访问，无论是仅在程序内部，还是系统剪贴板，后者允许将项目复制到其他应用程序。wxPython GUI 工具包也提供了剪贴板访问，你可以用它来在程序内部复制文本，甚至可以复制到系统剪贴板。你还可以将图像复制到剪贴板。在本教程中（见图 17-2），我们将了解如何在你的代码中实现这一点。

### 解决方案

![A459092_1_En_17_Fig2_HTML.jpg](img/A459092_1_En_17_Fig2_HTML.jpg)

图 17-2

使用剪贴板

我们将通过一个非常简单的示例来学习如何使用剪贴板。以下代码包含两个按钮，一个按钮复制添加到文本控件中的任何文本，然后你可以将其粘贴到其他地方，例如文本框、搜索引擎或任何地方。另一个按钮也复制到剪贴板，然后在刷新数据后关闭应用程序。这旨在使数据在应用程序关闭后仍可在系统剪贴板中使用。两者在 Windows 上都能很好地工作，但 wxGTK（即 Linux 版本）在后一种情况下不起作用。请查看错误报告以获取更多信息，看看自编写以来是否已解决。

无论如何，让我们看看代码！



```
import wx
class ClipboardPanel(wx.Panel):
""""""
def __init__(self, parent):
"""Constructor"""
wx.Panel.__init__(self, parent)
lbl = wx.StaticText(self, label="输入要复制到剪贴板的文本：")
self.text = wx.TextCtrl(self, style=wx.TE_MULTILINE)
copyBtn = wx.Button(self, label="复制")
copyBtn.Bind(wx.EVT_BUTTON, self.onCopy)
copyFlushBtn = wx.Button(self, label="复制并刷新")
copyFlushBtn.Bind(wx.EVT_BUTTON, self.onCopyAndFlush)
sizer = wx.BoxSizer(wx.VERTICAL)
sizer.Add(lbl, 0, wx.ALL, 5)
sizer.Add(self.text, 1, wx.EXPAND)
sizer.Add(copyBtn, 0, wx.ALL|wx.CENTER, 5)
sizer.Add(copyFlushBtn, 0, wx.ALL|wx.CENTER, 5)
self.SetSizer(sizer)
def onCopy(self, event):
""""""
self.dataObj = wx.TextDataObject()
self.dataObj.SetText(self.text.GetValue())
if wx.TheClipboard.Open():
wx.TheClipboard.SetData(self.dataObj)
wx.TheClipboard.Close()
else:
wx.MessageBox("无法打开剪贴板", "错误")
def onCopyAndFlush(self, event):
"""
复制到剪贴板并关闭应用程序
"""
self.dataObj = wx.TextDataObject()
self.dataObj.SetText(self.text.GetValue())
if wx.TheClipboard.Open():
wx.TheClipboard.SetData(self.dataObj)
wx.TheClipboard.Flush()
else:
wx.MessageBox("无法打开剪贴板", "错误")
self.GetParent().Close()
class ClipboardFrame(wx.Frame):
""""""
def __init__(self):
"""Constructor"""
wx.Frame.__init__(self, None, title="剪贴板教程")
panel = ClipboardPanel(self)
self.Show()
if __name__ == "__main__":
app = wx.App(False)
frame = ClipboardFrame()
app.MainLoop()
```

### 工作原理

你可能已经猜到，这段脚本的核心在于按钮事件处理程序。主要部分是 `wx.TextDataObject`，它将存储文本控件中的数据。接着我们尝试打开剪贴板。如果成功，我们将文本添加到剪贴板，然后关闭它。此时数据已可供粘贴。第二个事件处理程序执行相同的操作，但它会刷新到剪贴板，而不仅仅是关闭它。如果你想复制位图，则需要使用 `wx.BitmapDataObject` 并将其传递给 `wx.Bitmap` 对象。除此之外，其余部分相同。

注意

复制并刷新的方法可能并非在所有操作系统上都有效。例如，它在 Windows 7 上运行良好，但在 Xubuntu 14.04 上则不行。

剪贴板非常方便，我知道我在使用电脑时几乎是无意识地使用它。因此，当它失效时，会让人非常沮丧。幸运的是，让你的应用程序在 wxPython 中与剪贴板配合工作是非常容易的。所以现在你知道如何避免用户在使用你的应用程序时遇到剪贴板问题了。

# 18. 网格食谱

## 食谱 18-1. 同步两个网格的滚动

### 问题

有时你需要或希望两个滚动窗口同步滚动。当你比较两个文件（例如差异对比）时，可能需要这种功能。或者你可能只是想比较两组数据，甚至两张照片。在本食谱中，我们将把两个网格放入一个分割窗口中，并同步它们。请注意，我将仅演示通过滚动条本身滚动时的同步。

### 解决方案

![A459092_1_En_18_Fig1_HTML.jpg](img/A459092_1_En_18_Fig1_HTML.jpg)

图 18-1

同步两个网格之间的滚动

实际上，同步两个网格并不难。让我们编写一些代码，看看它有多简单。

```
import wx
import wx.grid as gridlib
class ScrollSync(object):
def __init__(self, panel1, panel2):
self.panel1 = panel1
self.panel2 = panel2
self.panel1.grid.Bind(wx.EVT_SCROLLWIN, self.onScrollWin1)
self.panel2.grid.Bind(wx.EVT_SCROLLWIN, self.onScrollWin2)
def onScrollWin1(self, event):
if event.Orientation == wx.SB_HORIZONTAL:
self.panel2.grid.Scroll(event.Position, -1)
else:
self.panel2.grid.Scroll(-1, event.Position)
event.Skip()
def onScrollWin2(self, event):
if event.Orientation == wx.SB_HORIZONTAL:
self.panel1.grid.Scroll(event.Position, -1)
else:
self.panel1.grid.Scroll(-1, event.Position)
event.Skip()
class GridPanel(wx.Panel):
""""""
def __init__(self, parent):
"""Constructor"""
wx.Panel.__init__(self, parent)
self.grid = gridlib.Grid(self, style=wx.BORDER_SUNKEN)
self.grid.CreateGrid(25,8)
sizer = wx.BoxSizer(wx.VERTICAL)
sizer.Add(self.grid, 1, wx.EXPAND)
self.SetSizer(sizer)
class MainPanel(wx.Panel):
""""""
def __init__(self, parent):
"""Constructor"""
wx.Panel.__init__(self, parent)
split = wx.SplitterWindow(self)
panelOne = GridPanel(split)
panelTwo = GridPanel(split)
ScrollSync(panelOne, panelTwo)
split.SplitVertically(panelOne, panelTwo)
split.SetSashGravity(0.5)
sizer = wx.BoxSizer(wx.VERTICAL)
sizer.Add(split, 1, wx.EXPAND)
self.SetSizer(sizer)
class MainFrame(wx.Frame):
""""""
def __init__(self):
"""Constructor"""
wx.Frame.__init__(self, None, title="同步网格",
size=(800,400))
panel = MainPanel(self)
self.Show()
if __name__ == "__main__":
app = wx.App(False)
frame = MainFrame()
app.MainLoop()
```

### 工作原理

我们最关心的部分是 `ScrollSync` 类。它接受两个包含网格的面板作为参数。我们将网格绑定到 `wx.EVT_SCROLLWIN`，然后在该事件中，改变对面网格的位置。不过，这段代码有几个局限性。它仅在您用鼠标物理移动滚动条时有效。如果您使用鼠标滚轮、方向键或 Page Up/Down 键，两个网格将不再同步。我尝试通过 `wx.EVT_MOUSEWHEEL` 事件添加鼠标滚轮支持，但它提供方向和位置的方式与 `EVT_SCROLLWIN` 不同。实际上，它的位置是一个 `wx.Point`，而 `EVT_SCROLLWIN` 返回一个整数。添加这些功能会很有趣，但超出了本食谱的范围。

至此，你应该已经掌握了如何自行添加同步两个窗口滚动的功能。虽然这不是一个完整的解决方案，但它仍然是一个简洁的小功能，可以让你在应用程序中脱颖而出。

## 食谱 18-2. 如何获取网格中选中的单元格

### 问题

在本食谱中，我们将探讨如何从 wxPython 网格对象中获取选中的单元格。大多数情况下，获取选中内容很容易，但当用户选中多个单元格时，获取选中内容就变得复杂了。我们需要创建一些示例代码来展示这一切是如何协同工作的。

![A459092_1_En_18_Fig2_HTML.jpg](img/A459092_1_En_18_Fig2_HTML.jpg)

图 18-2

仅获取选中的单元格

### 解决方案

网上有一篇有趣的文章涵盖了此主题。你可以在这里阅读：[`http://ginstrom.com/scribbles/2008/09/07/getting-the-selected-cells-from-a-wxpython-grid/`](http://ginstrom.com/scribbles/2008/09/07/getting-the-selected-cells-from-a-wxpython-grid/)（或使用此短链接：[`http://bit.ly/2eqafsB`](http://bit.ly/2eqafsB)）。不过，这篇文章也存在一些问题，我们也会一并探讨。以下是我们将要查看的代码。



```
import wx
import wx.grid as gridlib
class MyPanel(wx.Panel):
""""""
def __init__(self, parent):
"""构造函数"""
wx.Panel.__init__(self, parent)
self.currentlySelectedCell = (0, 0)
self.myGrid = gridlib.Grid(self)
self.myGrid.CreateGrid(12, 8)
self.myGrid.Bind(gridlib.EVT_GRID_SELECT_CELL, self.onSingleSelect)
self.myGrid.Bind(gridlib.EVT_GRID_RANGE_SELECT, self.onDragSelection)
selectBtn = wx.Button(self, label="获取选中的单元格")
selectBtn.Bind(wx.EVT_BUTTON, self.onGetSelection)
sizer = wx.BoxSizer(wx.VERTICAL)
sizer.Add(self.myGrid, 1, wx.EXPAND)
sizer.Add(selectBtn, 0, wx.ALL|wx.CENTER, 5)
self.SetSizer(sizer)
def onDragSelection(self, event):
"""
获取通过按住鼠标左键并拖动选中的单元格
"""
if self.myGrid.GetSelectionBlockTopLeft():
top_left = self.myGrid.GetSelectionBlockTopLeft()[0]
bottom_right = self.myGrid.GetSelectionBlockBottomRight()[0]
self.printSelectedCells(top_left, bottom_right)
def onGetSelection(self, event):
"""
获取当前选中的所有单元格
"""
cells = self.myGrid.GetSelectedCells()
if not cells:
if self.myGrid.GetSelectionBlockTopLeft():
top_left = self.myGrid.GetSelectionBlockTopLeft()
bottom_right = self.myGrid.GetSelectionBlockBottomRight()
self.printSelectedCells(top_left[0], bottom_right[0])
else:
print(self.currentlySelectedCell)
else:
print(cells)
def onSingleSelect(self, event):
"""
通过单击或使用方向键移动选择来获取单个单元格的选中状态
"""
print("您选择了第 %s 行，第 %s 列" % (event.GetRow(),
event.GetCol()))
self.currentlySelectedCell = (event.GetRow(),
event.GetCol())
event.Skip()
def printSelectedCells(self, top_left, bottom_right):
"""
基于以下代码：
http://ginstrom.com/scribbles/2008/09/07/getting-the-selected-cells-from-a-wxpython-grid/
"""
cells = []
rows_start = top_left[0]
rows_end = bottom_right[0]
cols_start = top_left[1]
cols_end = bottom_right[1]
rows = range(rows_start, rows_end+1)
cols = range(cols_start, cols_end+1)
cells.extend([(row, col)
for row in rows
for col in cols])
print("您选中了以下单元格：", cells)
for cell in cells:
row, col = cell
print(self.myGrid.GetCellValue(row, col))
class MyFrame(wx.Frame):
""""""
def __init__(self):
"""构造函数"""
wx.Frame.__init__(self, parent=None, title="单个单元格选择")
panel = MyPanel(self)
self.Show()
if __name__ == "__main__":
app = wx.App(False)
frame = MyFrame()
app.MainLoop()
```

### 工作原理

让我们花点时间来分解一下。首先，我们创建了一个网格对象，命名为 `self.myGrid`。我们绑定了两个网格特定事件：`EVT_GRID_SELECT_CELL` 和 `EVT_GRID_RANGE_SELECT`。这仅用于演示目的，因为通常你不需要绑定 `EVT_GRID_SELECT_CELL`。对于单个单元格选择事件，我们调用了 `onSingleSelect` 处理函数。在该函数中，我们使用事件对象来获取正确的行和列。如果你查看之前链接的文章，会发现他们使用了 `GetGridCursorRow` 和 `GetGridCursorCol`。我发现这些方法只返回之前选中的单元格，而不是当前选中的单元格。这就是我们改用事件对象方法的原因。另外请注意，我们正在更新 `self.currentlySelectedCell` 的值，使其始终等于当前选中的单元格。

另一个网格事件绑定到了 `onDragSelection`。在这个事件处理函数中，我们调用了网格的 `GetSelectionBlockTopLeft()` 方法，并检查它是否返回了有效值。如果没有返回，则不做任何操作。但如果返回了有效值，我们就获取其内容以及 `GetSelectionBlockBottomRight()` 返回的内容。然后将这些内容传递给我们的 `printSelectedCells()` 方法。这段代码基于前面提到的文章，但做了一些简化，因为我发现原文中的 `for` 循环会抛出错误。基本上，这个方法的作用是使用 Python 的 `range` 函数创建两个值列表。然后通过嵌套列表推导式扩展一个列表。最后将选中的单元格输出到标准输出。

请注意，`printSelectedCells()` 方法在 wxPython Phoenix 中无法正常工作。

最后一个要查看的方法是按钮事件处理函数：`onGetSelection`。该方法调用了网格的 `GetSelectedCells()` 方法。这将返回通过单击选中的单元格。如果用户通过拖动选择了多个单元格，该方法同样有效。如果用户只选中了一个单元格，那么我们将打印 `self.currentlySelectedCell`，因为它始终等于当前选中的值。

如你所见，从网格对象中获取选中的单元格可能有点棘手。但经过一些努力，我们成功克服了这个问题。希望你能在当前或未来的项目中用到这个功能。

# 19. 与你的应用程序交互

## 配方 19-1. 如何使用 `reload()` 交互式编辑 GUI

### 问题

几年前，我在 StackOverflow 上看到一个有趣的问题，提问者想知道如何动态编写 wxPython 程序。换句话说，他希望能够在编辑代码后，无需关闭并重新运行程序，就能刷新应用程序。最简单的方法是使用 Python 内置的 `reload()` 功能。如果采用这种方法，我们需要构建一个简单的前端来导入我们想要交互式修改的代码。

### 解决方案

![A459092_1_En_19_Fig1_HTML.jpg](img/A459092_1_En_19_Fig1_HTML.jpg)

图 19-1

实时重载你的应用程序

创建重载应用程序非常简单。我们只需要一些可以动态重载的应用程序代码。剩下的工作由 Python 完成。我们先来看重载应用程序的代码，然后再看一个我们想要编辑和重载的简单应用程序。

```

