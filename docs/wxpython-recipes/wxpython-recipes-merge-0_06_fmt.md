# 6. 创建简单控件

## 配方 6-1. 创建关于对话框

### 问题

在创建应用程序时，我通常希望包含一个“关于”对话框，让用户更多地了解应用程序和我本人，并向可能帮助过我创建程序的人致谢。wxPython 提供的一个很酷的功能是自定义的 `AboutBox` 控件。我觉得它看起来有点奇怪，所以我使用 `HtmlWindow` 控件创建了自己的关于对话框。不过，在本配方中，我将演示两种实现方式。

### 解决方案

首先，我们将创建一个简单的应用程序，让你了解如何通过按钮或菜单项打开对话框。它将包含三个按钮：一个用于打开 `wx.AboutBox`，一个用于打开我基于 HTML 的关于对话框，还有一个关闭按钮。

### 工作原理

创建 `AboutBox` 相当简单。让我们看一段简单的代码示例。

```python
def onAboutDlg(self, event):
    info = wx.AboutDialogInfo()
    info.Name = "我的关于对话框"
    info.Version = "0.0.1 Beta"
    info.Copyright = "(C) 2016 Python 极客无处不在"
    info.Description = wordwrap(
        "这是一个示例应用程序，演示如何使用 wxPython 创建"
        "不同类型的关于对话框！",
        350, wx.ClientDC(self.panel))
    info.WebSite = ("http://www.pythonlibrary.org", "我的主页")
    info.Developers = ["Mike Driscoll"]
    info.License = wordwrap("完全且彻底的开源！", 500,
        wx.ClientDC(self.panel))

    # 显示 wx.AboutBox
    wx.AboutBox(info)
```

首先，你需要实例化一个 `wx.AboutDlgInfo` 的实例。这为你提供了一种设置 `AboutBox` 中要显示的各种信息（如应用程序名称、版本、版权等）的方法。当所有信息都填写完毕后，你创建 `wx.AboutBox` 并将该信息传递给它。请注意，这不需要你显式地“显示”它；这是自动完成的。

完成后，你应该会看到类似图 6-1 中的图像。

![A459092_1_En_6_Fig1_HTML.jpg](img/A459092_1_En_6_Fig1_HTML.jpg)

图 6-1 `wx.AboutDlgInfo` 示例

现在我们可以继续学习如何使用 HTML 创建关于对话框。

### 使用 HtmlWindow 创建关于对话框

创建 HTML 版本稍微复杂一些。我倾向于将代码分成两个类。我推荐用来作为关于对话框基础的两个顶级控件是 `wx.Frame` 或 `wx.Dialog`。在本例中，我将使用 `wx.Frame` 控件。第二个类仅用于捕获对 URL 的鼠标点击（如果你有的话）。让我们看看代码：

```python
class AboutDlg(wx.Frame):
    def __init__(self, parent):
        wx.Frame.__init__(self, parent, wx.ID_ANY, title="关于", size=(400,400))
        html = wxHTML(self)
        html.SetPage(
            '<html><body>'
            '<h2>关于本教程</h2>'
            '<p>此关于对话框仅用于演示目的。它由 Mike Driscoll 于 2006 年 6 月创建。</p>'
            '<p>制作此演示所使用的软件：</p>'
            '<ul><li>Python 2.4</li>'
            '<li>wxPython 2.8</li></ul>'
            '</body></html>'
        )

class wxHTML(wx.html.HtmlWindow):
    def OnLinkClicked(self, link):
        webbrowser.open(link.GetHref())
```

我如此喜欢它的原因是，它让我可以轻松地指定字体大小、使用 HTML 表格、插入图片等，而且它完全跨平台。一个明显的缺点是，这个控件不支持高级 HTML，例如 CSS 或 JavaScript。无论如何，完成后，它应该会变成类似于图 6-2 中截图的样子。

![A459092_1_En_6_Fig2_HTML.jpg](img/A459092_1_En_6_Fig2_HTML.jpg)

图 6-2 使用 `HtmlWindow` 控件创建的关于对话框

以下是我用于激活两个关于对话框的演示程序的完整源代码。

```python
import webbrowser
import wx
import wx.html
from wx.lib.wordwrap import wordwrap

class MyForm(wx.Frame):
    def __init__(self):
        wx.Frame.__init__(self, None, wx.ID_ANY, title='关于对话框')

        # 添加一个面板，使其在所有平台上看起来都正确
        self.panel = wx.Panel(self, wx.ID_ANY)

        # 创建按钮
        aboutBtn = wx.Button(self.panel, wx.ID_ANY, "打开 wx.AboutBox")
        self.Bind(wx.EVT_BUTTON, self.onAboutDlg, aboutBtn)
        aboutHtmlBtn = wx.Button(self.panel, wx.ID_ANY, "打开 HtmlAboutBox")
        self.Bind(wx.EVT_BUTTON, self.onAboutHtmlDlg, aboutHtmlBtn)
        closeBtn = wx.Button(self.panel, wx.ID_ANY, "关闭")
        self.Bind(wx.EVT_BUTTON, self.onClose, closeBtn)

        # 创建尺寸器
        topSizer = wx.BoxSizer(wx.VERTICAL)

        # 向尺寸器添加控件
        topSizer.Add(aboutBtn, 0, wx.ALL|wx.CENTER, 5)
        topSizer.Add(aboutHtmlBtn, 0, wx.ALL|wx.CENTER, 5)
        topSizer.Add(closeBtn, 0, wx.ALL|wx.CENTER, 5)

        # 创建菜单
        self.createMenu()
        self.statusBar = self.CreateStatusBar()
        self.panel.SetSizer(topSizer)
        self.SetSizeHints(250,300,500,400)
        self.Fit()
        self.Refresh()

    def createMenu(self):
        """ 创建应用程序的菜单 """
        menubar = wx.MenuBar()

        # 创建文件菜单
        fileMenu = wx.Menu()

        # 添加关闭项
        # Append 方法接受一个 id、文本标签和一个字符串
        # 该字符串在选中该项时显示在状态栏中
        close_menu_item = fileMenu.Append(wx.NewId(),
                                          "&关闭",
                                          "关闭应用程序")

        # 为菜单项绑定事件
        self.Bind(wx.EVT_MENU, self.onClose, close_menu_item)

        # 将 fileMenu 添加到菜单栏
        menubar.Append(fileMenu, "&文件")

        # 创建帮助菜单
        helpMenu = wx.Menu()
        about_menu_item = helpMenu.Append(wx.NewId(),
                                          "&关于",
                                          "打开关于对话框")
        self.Bind(wx.EVT_MENU, self.onAboutDlg, about_menu_item)
        menubar.Append(helpMenu, "&帮助")

        # 将菜单栏添加到框架
        self.SetMenuBar(menubar)

    def onAboutHtmlDlg(self, event):
        aboutDlg = AboutDlg(None)
        aboutDlg.Show()

    def onAboutDlg(self, event):
        info = wx.AboutDialogInfo()
        info.Name = "我的关于对话框"
        info.Version = "0.0.1 Beta"
        info.Copyright = "(C) 2008 Python 极客无处不在"
        info.Description = wordwrap(
            "这是一个示例应用程序，演示如何使用 wxPython 创建 "
            "不同类型的关于对话框！",
            350, wx.ClientDC(self.panel))
        info.WebSite = ("http://www.pythonlibrary.org", "我的主页")
        info.Developers = ["Mike Driscoll"]
        info.License = wordwrap("完全且彻底的开源！", 500,
            wx.ClientDC(self.panel))

        # 显示 wx.AboutBox
        wx.AboutBox(info)

    def onClose(self, event):
        self.Close()

class AboutDlg(wx.Frame):
    def __init__(self, parent):
        wx.Frame.__init__(self, parent, wx.ID_ANY, title="关于", size=(400,400))
        html = wxHTML(self)
        html.SetPage(
            '<html><body>'
            '<h2>关于本教程</h2>'
            '<p>此关于对话框仅用于演示目的。它由 Mike Driscoll 于 2006 年 6 月创建。</p>'
            '<p>制作此演示所使用的软件：</p>'
            '<ul><li>Python 2.7 / 3.5</li>'
            '<li>wxPython 3.0.2.0 / Phoenix</li></ul>'
            '</body></html>'
        )

class wxHTML(wx.html.HtmlWindow):
    def __init__(self, *args, **kwargs):
        wx.html.HtmlWindow.__init__(self, *args, **kwargs)
        self.Bind(wx.html.EVT_HTML_LINK_CLICKED, self.OnLinkClicked)

    def OnLinkClicked(self, link):
        webbrowser.open(link.GetLinkInfo().GetHref())

# 运行程序
if __name__ == '__main__':
    app = wx.App(False)
    frame = MyForm().Show()
    app.MainLoop()
```

这里需要注意的主要是我如何处理菜单栏的创建以及相关的菜单栏事件。如果你不熟悉如何连接这些事件，那么你可能会觉得这部分很有帮助。我将在后续的文章中更详细地介绍这个过程，但简而言之，你需要创建一个 `wx.MenuBar` 对象和一些 `wx.Menu` 对象。`wx.Menu` 对象用于菜单的标题（例如“文件”、“关于”等）。

然后，将这些 `wx.Menu` 对象附加到菜单栏上。最后，执行 `self.SetMenuBar()` 命令，将菜单栏附加到应用程序的 `wx.Frame` 上。

### 为 wxPython 4/Phoenix 更新代码

在 wxPython Phoenix 中，你需要对代码稍作修改。首先，你需要在文件开头添加以下导入语句：`import wx.adv`。你看，在 Phoenix 中，`wx.AboutBox` 现在位于 `wx.adv.AboutBox`，而 `wx.AboutDialogInfo` 现在位于 `wx.adv.AboutDialogInfo`。这意味着你需要将 `onAboutDlg` 方法更新为 Phoenix 的以下版本：

```python
def onAboutDlg(self, event):
    info = wx.adv.AboutDialogInfo()
    info.Name = "我的关于对话框"
    info.Version = "0.0.1 Beta"
    info.Copyright = "(C) 2008 Python Geeks Everywhere"
    info.Description = wordwrap(
        "这是一个示例应用程序，演示如何使用 wxPython 创建不同类型的关于对话框！",
        350, wx.ClientDC(self.panel))
    info.WebSite = ("http://www.pythonlibrary.org", "我的主页")
    info.Developers = ["Mike Driscoll"]
    info.License = wordwrap("完全且彻底的开源！", 500,
        wx.ClientDC(self.panel))

    # 显示 wx.AboutBox
    wx.adv.AboutBox(info)
```

现在，这段代码应该可以在 Python 3 和 wxPython 4 中运行了！

现在你已经掌握了创建自己的关于对话框的知识。这些小部件对于向最终用户传达程序信息（例如他们正在使用的版本）非常有用。一些开发者使用关于对话框来显示公司或产品的信息。他们还使用它来允许用户手动检查更新。你可以根据自己的需要来使用它，因为它们是完全可定制的。

## 配方 6-2. 使用 PyPlot 创建图表

### 问题

有些人通过动手实践来学习；另一些人则更擅长视觉刺激。至少，我们被告知是这样。因此，本着我们所学的精神，我们将看看等式的视觉部分，看看如何用 wxPython 制作图表。你可能不知道，但 wxPython 包含一个专门用于此目的的小部件。它的名字叫 `PyPlot`。`PyPlot` 非常擅长绘制简单的图表，而且速度超快！如果你需要绘制复杂或奇特的图表，那么你应该改用 `matplotlib`。幸运的是，wxPython 和 `matplotlib` 配合得很好，但我们不会在本配方中介绍 `matplotlib`。

> **注意**
> 本章中的示例在 wxPython 3.0.2.0 Classic 中无法运行，因为存在一个已知的错误（ [`http://trac.wxwidgets.org/ticket/16767`](http://trac.wxwidgets.org/ticket/16767) ）。

### 解决方案

![A459092_1_En_6_Fig3_HTML.jpg](img/A459092_1_En_6_Fig3_HTML.jpg)

图 6-3 PyPlot 的柱状图

如果你查看 wxPython 发行版中的 `plot.py` 文件，你会发现 PyPlot 需要 `Numeric`、`numarray` 或 `numpy`（按逆序排列），因此请确保你安装了其中之一才能使用这个小部件。你可以使用 `pip` 来安装 `numpy`，这会让事情变得非常简单。在 Windows 上打开 `cmd.exe`，或者在 Mac 或 Linux 机器上打开终端，然后运行以下命令：

`pip install numpy`

现在你已经安装了 NumPy，我们可以从 wxPython 演示中获取一些代码来创建一个柱状图！

```python
import wx
from wx.lib.plot import PolyLine, PlotCanvas, PlotGraphics

def drawBarGraph():
    # 柱状图
    points1=[(1,0), (1,10)]
    line1 = PolyLine(points1, colour="green", legend='二月', width=10)
    points1g=[(2,0), (2,4)]
    line1g = PolyLine(points1g, colour="red", legend='三月', width=10)
    points1b=[(3,0), (3,6)]
    line1b = PolyLine(points1b, colour="blue", legend='四月', width=10)
    points2=[(4,0), (4,12)]
    line2 = PolyLine(points2, colour="Yellow", legend="五月", width=10)
    points2g=[(5,0), (5,8)]
    line2g = PolyLine(points2g, colour="orange", legend="六月", width=10)
    points2b=[(6,0), (6,4)]
    line2b = PolyLine(points2b, colour="brown", legend="七月", width=10)
    return PlotGraphics([line1, line1g, line1b, line2, line2g, line2b],
                        "柱状图 - (开启网格、图例)", "月份",
                        "学生人数")

class MyGraph(wx.Frame):
    def __init__(self):
        wx.Frame.__init__(self, None, wx.ID_ANY,
                          '我的第一个图表（准备征服世界！）')

        # 添加一个面板，使其在所有平台上看起来都正确
        panel = wx.Panel(self, wx.ID_ANY)

        # 创建一些尺寸器
        mainSizer = wx.BoxSizer(wx.VERTICAL)
        checkSizer = wx.BoxSizer(wx.HORIZONTAL)

        # 创建小部件
        self.canvas = PlotCanvas(panel)
        self.canvas.Draw(drawBarGraph())
        toggleGrid = wx.CheckBox(panel, label="显示网格")
        toggleGrid.Bind(wx.EVT_CHECKBOX, self.onToggleGrid)
        toggleLegend = wx.CheckBox(panel, label="显示图例")
        toggleLegend.Bind(wx.EVT_CHECKBOX, self.onToggleLegend)

        # 布局控件
        mainSizer.Add(self.canvas, 1, wx.EXPAND)
        checkSizer.Add(toggleGrid, 0, wx.ALL, 5)
        checkSizer.Add(toggleLegend, 0, wx.ALL, 5)
        mainSizer.Add(checkSizer)
        panel.SetSizer(mainSizer)

    def onToggleGrid(self, event):
        """"""
        self.canvas.SetEnableGrid(event.IsChecked())

    def onToggleLegend(self, event):
        """"""
        self.canvas.SetEnableLegend(event.IsChecked())

if __name__ == '__main__':
    app = wx.App(False)
    frame = MyGraph()
    frame.Show()
    app.MainLoop()
```

### 工作原理

`drawBarGraph` 函数直接取自前面提到的 `plot.py` 文件。在本例中，函数名从 `_draw6Objects` 改为 `drawBarGraph`，以便代码更易于理解。让我们来看看它。`points` 是图上的点：`[(x1, y1), (x2, y2)]`。它们通过 `PolyLine` 方法告诉 PyPlot 在哪里绘图。如你所见，`PolyLine` 接受一个图点元组列表，以及可选的参数：颜色、图例、宽度和样式（未显示）。我们创建一系列 `PolyLine`，然后将它们添加到一个 `PlotGraphics` 实例中。`PlotGraphics` 的第一个参数是 `PolyLine`（或其他 `PolyXXX` 对象）的列表，然后是标题、x 轴标签和 y 轴标签。我们将 `PlotGraphics` 对象返回给调用者，即我们的 wxPython 类。

现在我们把注意力转向那个名为 `MyGraph` 的类。如果你之前用过 wxPython，前几行代码应该相当熟悉，所以我们跳过它们，直接进入控件创建部分。在这里，我们看到如何创建一个 `PlotCanvas`，其父控件只是一个普通的 `wx.Panel`。为了绘制柱状图，我们调用画布对象的 `Draw` 方法，并传入从 `drawBarGraph` 函数返回的 `PlotGraphics` 对象。在继续之前，请根据需要反复阅读这部分内容，以理解其原理。

准备好了吗？那我们继续！绘制完柱状图后，我们创建几个复选框，用于切换图形的网格和图例。然后我们在框架上布局这些控件。复选框的方法不言自明，你可以自己弄清楚。提示：`IsChecked()` 返回一个布尔值。

### 使用保存的数据绘图

![A459092_1_En_6_Fig4_HTML.jpg](img/A459092_1_En_6_Fig4_HTML.jpg)

**图 6-4** 使用保存的数据创建的柱状图

通常，你会希望从保存的文件、数据库或网络服务中读取数据，而不是使用硬编码的数据。这里我们将研究如何使用一些保存的数据来创建图形。以下是我们将使用的数据（你可能想从 Github 上本书的源代码中下载归档文件）：

```
# http://www.wunderground.com/history/airport/KMIW/2010/9/22/WeeklyHistory.html?format=1
CDT,最高温度°F,平均温度°F,最低温度°F,最高露点°F,平均露点°F,最低露点°F,最高湿度,平均湿度,最低湿度,最高海平面气压英寸,平均海平面气压英寸,最低海平面气压英寸,最高能见度英里,平均能见度英里,最低能见度英里,最高风速英里/小时,平均风速英里/小时,最大阵风英里/小时,降水量英寸,云量,事件
2010-9-19,56,52,47,55,49,44,100,97,93,30.21,30.17,30.11,10,5,2,14,9,20,0.34,8,雨-雷暴
2010-9-20,88,72,56,71,62,55,100,73,46,30.10,29.94,29.77,10,6,0,25,12,32,T,4,雾-雨
2010-9-21,75,70,64,66,64,63,93,83,73,29.89,29.83,29.75,10,7,0,22,7,30,1.79,5,雾-雨-雷暴
2010-9-22,75,70,64,68,64,63,100,93,69,30.00,29.96,29.86,10,5,1,15,4,,0.26,8,雨
```

第一行是网站地址，第二行告诉我们后面逗号分隔的各行代表什么。最后四行是纯数据，每行末尾有一些无用的 HTML。最后一行也是我们需要忽略的。让我们创建一些代码来实际绘制这些数据！

```python
import wx
from wx.lib.plot import PolyLine, PlotCanvas, PlotGraphics

class MyGraph(wx.Frame):
    def __init__(self):
        wx.Frame.__init__(self, None, wx.ID_ANY,
                          '绘制文件数据')

        # 添加面板，使其在所有平台上显示正确
        panel = wx.Panel(self, wx.ID_ANY)
        self.canvas = PlotCanvas(panel)
        self.canvas.Draw(self.createPlotGraphics())
        sizer = wx.BoxSizer(wx.VERTICAL)
        sizer.Add(self.canvas, 1, wx.EXPAND)
        panel.SetSizer(sizer)

    def readFile(self):
        """
        读取硬编码的文件
        """
        # 通常你会想传入文件路径，而不是硬编码！
        with open("data.txt") as fobj:
            # 跳过文件中的前两行文本
            data = fobj.readlines()[2:-1]
        temps = []
        for line in data:
            parts = line.split(",")
            date = parts[0].split("-")
            day = date[2]
            points = [(day, parts[3]), (day, parts[1])]
            temps.append(points)
        return temps

    def createPlotGraphics(self):
        """
        创建图形的绘图对象
        """
        temps = self.readFile()
        lines = []
        for temp in temps:
            tempInt = int(temp[1][1])
            if tempInt >= 60 and tempInt <= 75:
                color = "orange"
            else:
                color = "red"
            lines.append(PolyLine(temp, colour=color, width=10))
        return PlotGraphics(lines, "温度柱状图",
                            "天数", "温度")

if __name__ == '__main__':
    app = wx.App(False)
    frame = MyGraph()
    frame.Show()
    app.MainLoop()
```

就像我们之前的例子一样，我们导入一些东西，并创建一个带有面板和 `PlotCanvas` 的 `wx.Frame`。我们还有一个简单的 `readFile` 方法和一个 `createPlotGraphics` 方法。我们将重点讨论这两个方法。

`readFile` 方法由 `createPlotGraphics` 方法调用。它所做的就是读取一个文件。在这个例子中，我们硬编码了文件的“路径”。通常你会想使用某种文件浏览器来加载文件，但我们选择了一条超级简单的路径。当我们从文件中读取行时，我们使用以下语法跳过前两行：

`data = f.readlines()[2:-1]`

这样做是通过 `readlines()` 方法读取文件中的所有行。`readlines` 方法返回一个列表对象，所以我们使用列表切片（`[2:-1]` 部分）来排除文件中的前两行，并一直读取到最后，但排除最后一行。通过这种方式，我们跳过了开头和结尾的无用内容。Python 是不是很酷？接下来，我们创建一个简单的“for 循环”来提取我们想要的数据，即日期、最低温度和最高温度。其余的数据我们直接丢弃。

在 `createPlotGraphics` 方法中，我们获取从 `readFile` 方法返回的温度列表，并对其进行循环，创建一个新的 `PolyLine` 列表。我们使用一些“if 语句”来决定柱状图中每个柱子的颜色。最后，我们将所有 `PolyLine` 放入一个 `PlotGraphics` 实例中，并将其返回给 `__init__` 方法中的调用者。仅此而已！

### 包含数千个点的散点图

![A459092_1_En_6_Fig5_HTML.jpg](img/A459092_1_En_6_Fig5_HTML.jpg)

**图 6-5** 一个散点图

现在我们将研究如何创建一个包含 25,000 个点的散点图！这个例子也来自演示程序。代码如下：

```python
import numpy as _Numeric
import wx
from wx.lib.plot import PlotCanvas, PlotGraphics, PolyLine, PolyMarker

def drawLinePlot():
    # 25,000 个点的折线
    data1 = _Numeric.arange(5e5,1e6,10)
    data1.shape = (25000, 2)
    line1 = PolyLine(data1, legend='宽线', colour="green", width=5)

    # 再添加一些点...
    markers2 = PolyMarker(data1, legend="方形", colour="blue",
                          marker='square')
    return PlotGraphics([line1, markers2], "25,000 个点", "值 X", "")

class MyGraph(wx.Frame):
    def __init__(self):
        wx.Frame.__init__(self, None, wx.ID_ANY,
                          '它看起来像折线图！')

        # 添加面板，使其在所有平台上显示正确
        panel = wx.Panel(self, wx.ID_ANY)

        # 创建一些尺寸器
        mainSizer = wx.BoxSizer(wx.VERTICAL)
        checkSizer = wx.BoxSizer(wx.HORIZONTAL)

        # 创建控件
        self.canvas = PlotCanvas(panel)
        self.canvas.Draw(drawLinePlot())
        toggleGrid = wx.CheckBox(panel, label="显示网格")
        toggleGrid.Bind(wx.EVT_CHECKBOX, self.onToggleGrid)
        toggleLegend = wx.CheckBox(panel, label="显示图例")
        toggleLegend.Bind(wx.EVT_CHECKBOX, self.onToggleLegend)

        # 布局控件
        mainSizer.Add(self.canvas, 1, wx.EXPAND)
        checkSizer.Add(toggleGrid, 0, wx.ALL, 5)
        checkSizer.Add(toggleLegend, 0, wx.ALL, 5)
        mainSizer.Add(checkSizer)
        panel.SetSizer(mainSizer)

    def onToggleGrid(self, event):
        """"""
        self.canvas.SetEnableGrid(event.IsChecked())

    def onToggleLegend(self, event):
        """"""
        self.canvas.SetEnableLegend(event.IsChecked())

if __name__ == '__main__':
    app = wx.App(False)
    frame = MyGraph()
    frame.Show()
    app.MainLoop()
```

我们复用了原始示例中大部分 wxPython 代码，只是在这里调用了不同的函数。`drawLinePlot` 函数非常简单。在本例中，我们使用 `numpy` 创建了 25,000 个绘图点，然后用它们生成了一条 `PolyLine`。如果放大查看，你会发现有些点是方形而非圆形——这正是 `PolyMarker` 类的作用，它用于设置“标记”的样式。现在，我们准备看下一个示例！（见图 6-6）。

### 创建正弦/余弦图

![A459092_1_En_6_Fig6_HTML.jpg](img/A459092_1_En_6_Fig6_HTML.jpg)

图 6-6 正弦/余弦图

本示例演示如何绘制正弦和余弦曲线。它看起来有点像水平的双螺旋结构。以下是代码。

```python
import numpy as _Numeric
import wx
from wx.lib.plot import PlotCanvas, PlotGraphics, PolyLine, PolyMarker
def drawSinCosWaves():

# 100 个点的正弦函数，用绿色圆圈绘制
data1 = 2.*_Numeric.pi*_Numeric.arange(200)/200.
data1.shape = (100, 2)
data1[:,1] = _Numeric.sin(data1[:,0])
markers1 = PolyMarker(data1, legend='绿色标记', colour="green", marker="circle",size=1)

# 50 个点的余弦函数，用红色线条绘制
data1 = 2.*_Numeric.pi*_Numeric.arange(100)/100.
data1.shape = (50,2)
data1[:,1] = _Numeric.cos(data1[:,0])
lines = PolyLine(data1, legend= '红色线条', colour="red")

# 再添加几个点...
pi = _Numeric.pi
markers2 = PolyMarker([(0., 0.), (pi/4., 1.), (pi/2, 0.),
(3.*pi/4., -1)], legend='十字标记', colour="blue",
marker='cross')
return PlotGraphics([markers1, lines, markers2],"图表标题", "X 轴", "Y 轴")
class MyGraph(wx.Frame):
def __init__(self):
wx.Frame.__init__(self, None, wx.ID_ANY,
'正弦/余弦图')

# 添加面板以确保在所有平台上显示正常
panel = wx.Panel(self, wx.ID_ANY)

# 创建一些尺寸器
mainSizer = wx.BoxSizer(wx.VERTICAL)
checkSizer = wx.BoxSizer(wx.HORIZONTAL)

# 创建控件
self.canvas = PlotCanvas(panel)
self.canvas.Draw(drawSinCosWaves())
toggleGrid = wx.CheckBox(panel, label="显示网格")
toggleGrid.Bind(wx.EVT_CHECKBOX, self.onToggleGrid)
toggleLegend = wx.CheckBox(panel, label="显示图例")
toggleLegend.Bind(wx.EVT_CHECKBOX, self.onToggleLegend)

# 布局控件
mainSizer.Add(self.canvas, 1, wx.EXPAND)
checkSizer.Add(toggleGrid, 0, wx.ALL, 5)
checkSizer.Add(toggleLegend, 0, wx.ALL, 5)
mainSizer.Add(checkSizer)
panel.SetSizer(mainSizer)
def onToggleGrid(self, event):
""""""
self.canvas.SetEnableGrid(event.IsChecked())
def onToggleLegend(self, event):
""""""
self.canvas.SetEnableLegend(event.IsChecked())
if __name__ == '__main__':
app = wx.App(False)
frame = MyGraph()
frame.Show()
app.MainLoop()
```

这个示例是为数学爱好者准备的。我已经很久没接触三角学或几何学了，所以这里不解释方程。你可以用自己常用的搜索引擎查找相关内容。本示例使用一个 `PolyLine` 和两个 `PolyMarker` 来创建图表，不过它与其他示例大同小异，没什么特别需要说明的。

现在，你应该已经准备好用 `wxPython` 独立绘制图表了。如果遇到困难，`plot.py` 文件中还有几个其他示例，而且 `wxPython` 邮件列表的成员非常友好，只要你礼貌提问，他们很可能会帮助你。如果你创作出什么酷炫的东西，记得告诉我！

## 配方 6-3：创建简单的笔记本

### 问题

`wx.Notebook` 控件允许我们创建带标签页的用户界面。网上看到的大多数示例往往相当复杂，因此从超级简单的例子入手总是好的。我们先看一个易于理解的示例，然后对其进行重构，使其更便于未来扩展。

### 解决方案

我们的简单笔记本控件将包含两个标签页，每个标签页具有伪随机背景色（见图 6-7）。

![A459092_1_En_6_Fig7_HTML.jpg](img/A459092_1_En_6_Fig7_HTML.jpg)

图 6-7 一个简单的笔记本

让我们来看一下。

```python
import random
import wx
class TabPanel(wx.Panel):
def __init__(self, parent):
""""""
wx.Panel.__init__(self, parent=parent)
colors = ["red", "blue", "gray", "yellow", "green"]
self.SetBackgroundColour(random.choice(colors))
btn = wx.Button(self, label="按我")
sizer = wx.BoxSizer(wx.VERTICAL)
sizer.Add(btn, 0, wx.ALL, 10)
self.SetSizer(sizer)
class DemoFrame(wx.Frame):
"""
容纳所有其他控件的框架
"""
def __init__(self):
"""构造方法"""
wx.Frame.__init__(self, None, wx.ID_ANY,
"笔记本教程",
size=(600,400)
)
panel = wx.Panel(self)
notebook = wx.Notebook(panel)
tabOne = TabPanel(notebook)
notebook.AddPage(tabOne, "标签页 1")
tabTwo = TabPanel(notebook)
notebook.AddPage(tabTwo, "标签页 2")
sizer = wx.BoxSizer(wx.VERTICAL)
sizer.Add(notebook, 1, wx.ALL|wx.EXPAND, 5)
panel.SetSizer(sizer)
self.Layout()
self.Show()
if __name__ == "__main__":
app = wx.App(False)
frame = DemoFrame()
app.MainLoop()
```

### 工作原理

这段代码非常简洁。让我们花点时间解析这个示例。在 `DemoFrame` 类中，我们有一个主面板，它是框架的唯一子控件。在主面板内部，我们放置了笔记本控件。笔记本的每一页都是 `TabPanel` 类的实例，该类具有“随机”背景色和一个不执行任何操作的按钮。我们将笔记本添加到尺寸器中，并设置其比例为 1 且可扩展。这意味着它将填满面板，而由于面板填满了框架，笔记本也将填满整个框架。老实说，整个示例就这么简单。

另一个值得注意的话题是，笔记本控件的事件（例如 `EVT_NOTEBOOK_PAGE_CHANGED`）可能需要在事件处理程序中调用 `event.Skip()` 才能正常工作。`wxPython` 中的事件层次结构有点难以理解，但可以将其想象成池塘里的气泡。如果你将一个控件绑定到特定事件，并且没有调用 `Skip()`，那么该事件将**仅**在该特定处理程序中被处理。这就像气泡在池塘底部中途破裂一样。然而，有时你需要让事件在更上层被处理，例如在控件的父级或祖父级中。如果是这样，请调用 `Skip()`，你的事件“气泡”就会上升到下一个处理程序。`wxPython` 维基百科以及 Robin Dunn 的《wxPython in Action》一书对此有更多介绍。

以上介绍了简单的笔记本示例，接下来我们花点时间对其进行一些重构！

### 重构后的笔记本

你可能想知道为什么我们要重构已经简单易懂的代码。

主要原因是我们要确保代码能够处理项目后期可能出现的需求变更。我们还希望能够以易于扩展的方式编写代码，例如在需要新功能时。最简单的重构方法之一是让代码更加模块化。为此，我们可以对主要控件进行子类化。让我们来看一下。

```python
import random
import wx
class TabPanel(wx.Panel):
"""
用于派生笔记本标签页的面板类
"""
def __init__(self, parent):
""""""
wx.Panel.__init__(self, parent=parent)
colors = ["red", "blue", "gray", "yellow", "green"]
self.SetBackgroundColour(random.choice(colors))
btn = wx.Button(self, label="Press Me")
sizer = wx.BoxSizer(wx.VERTICAL)
sizer.Add(btn, 0, wx.ALL, 10)
self.SetSizer(sizer)
class DemoNotebook(wx.Notebook):
"""
我们的笔记本类
"""
def __init__(self, parent):
wx.Notebook.__init__(self, parent)
tabOne = TabPanel(self)
self.AddPage(tabOne, "Tab 1")
tabTwo = TabPanel(self)
self.AddPage(tabTwo, "Tab 2")
class DemoPanel(wx.Panel):
"""
框架使用的主面板
"""
def __init__(self, parent):
""""""
wx.Panel.__init__(self, parent=parent)
notebook = DemoNotebook(self)
sizer = wx.BoxSizer(wx.VERTICAL)
sizer.Add(notebook, 1, wx.ALL|wx.EXPAND, 5)
self.SetSizer(sizer)
class DemoFrame(wx.Frame):
"""
容纳所有其他控件的框架
"""
def __init__(self):
"""构造器"""
wx.Frame.__init__(self, None, wx.ID_ANY,
"Notebook Tutorial",
size=(600,400)
)
panel = DemoPanel(self)
self.Layout()
self.Show()
if __name__ == "__main__":
app = wx.App(False)
frame = DemoFrame()
app.MainLoop()
```

这里，我们将之前的 `wx.Panel` 放入其自己的子类 `DemoPanel` 中。我们对 `wx.Notebook` 控件也做了同样的事情，将其放入 `DemoNotebook` 类中。请注意，当我们这样做时，可以将引用从实例名称（`panel` 或 `notebook`）更改为简单的 `self`。这一更改大大简化了 `DemoFrame` 类。

现在所有内容都位于不同的类中，我们可以将各个类移动到单独的模块中，并根据需要导入它们。这使得代码更容易在项目之间共享，也更容易管理，因为我们不再需要将所有内容存储在一个模块中。请花点时间尝试将这些新类中的一些放入单独的模块中，以便你可以导入它们。你将很快发现使用起来多么容易，以及这个概念多么有用。