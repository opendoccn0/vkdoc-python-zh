# 18. 网格食谱

## 食谱 18-1. 同步两个网格的滚动

### 问题

有时你需要或希望两个滚动窗口同步滚动。当你比较两个文件（例如差异对比）时，可能需要这种功能。或者你可能只是想比较两组数据，甚至两张照片。在本食谱中，我们将把两个网格放入一个分割窗口中，并同步它们。请注意，我将仅演示通过滚动条本身滚动时的同步。

### 解决方案

![A459092_1_En_18_Fig1_HTML.jpg](img/A459092_1_En_18_Fig1_HTML.jpg)

图 18-1

同步两个网格之间的滚动

实际上，同步两个网格并不难。让我们编写一些代码，看看它有多简单。

```python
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

```python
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