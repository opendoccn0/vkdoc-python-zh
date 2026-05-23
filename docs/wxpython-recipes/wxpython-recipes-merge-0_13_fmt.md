# 14. XML 与 XRC

## 配方 14-1. 从 RichTextCtrl 中提取 XML

### 问题

`RichTextCtrl` 让你能够使用样式化文本。它还提供了几种不同的处理器，用于将其中包含的数据保存为各种格式。其中一种格式恰好是 XML。在本配方中，我们将学习如何从 `RichTextCtrl` 中提取 XML。

### 解决方案

`RichTextCtrl` 是 `wx.richtext` 的一部分，除了 `wx` 模块之外，你还需要导入它。直接编写一个示例代码是最容易理解的方式。

```python
# wxPython 经典版
import wx
import wx.richtext
from StringIO import StringIO

class MyFrame(wx.Frame):
    def __init__(self):
        wx.Frame.__init__(self, None, title='富文本测试')
        sizer = wx.BoxSizer(wx.VERTICAL)
        self.rt = wx.richtext.RichTextCtrl(self)
        self.rt.SetMinSize((300,200))
        save_button = wx.Button(self, label="保存")
        save_button.Bind(wx.EVT_BUTTON, self.on_save)
        sizer = wx.BoxSizer(wx.VERTICAL)
        sizer.Add(self.rt, 1, wx.EXPAND|wx.ALL, 6)
        sizer.Add(save_button, 0, wx.EXPAND|wx.ALL, 6)
        self.SetSizer(sizer)
        self.Show()

    def on_save(self, event):
        out = StringIO()
        handler = wx.richtext.RichTextXMLHandler()
        rt_buffer = self.rt.GetBuffer()
        handler.SaveStream(rt_buffer, out)
        self.xml_content = out.getvalue()
        print(self.xml_content)

if __name__ == "__main__":
    app = wx.App(False)
    frame = MyFrame()
    app.MainLoop()
```

### 工作原理

我们来稍微分解一下。首先，我们创建了可爱的应用程序，并在框架中添加了一个 `RichTextCtrl` 控件实例，以及一个用于保存我们在该控件中编写内容的按钮。接着，我们为按钮设置了绑定，并布局了这些控件。最后，我们创建了事件处理器。这就是魔法发生的地方。在这里，我们创建了 `RichTextXMLHandler`，并获取了 `RichTextCtrl` 的缓冲区，以便写出数据。但我们没有写入文件，而是写入了一个类似文件的对象，即我们的 `StringIO` 实例。我们这样做是为了将数据写入内存，然后再将其读回。这样做的原因是，StackOverflow 上的提问者想要一种提取 `RichTextCtrl` 生成的 XML 并将其写入数据库的方法。我们本可以先将其写入磁盘，然后再读取该文件，但这种方法更简洁且速度更快。

但请注意，如果有人将一部小说写入了 `RichTextCtrl`，那么这种方法就不太合适了！虽然我们不太可能耗尽内存，但确实存在大量文本文件会超出计算机内存的情况。如果你知道要加载的文件会占用大量内存，那么就不应该采用这种方法。相反，你应该分块读取和写入数据。总之，这段代码满足了我们想要实现的目标。希望你觉得它有用。弄清楚这一点确实很有趣。

不幸的是，这个代码示例在 wxPython 4 中无法运行。在下一节中，我们将更新该示例，使其能够正常工作！

## 针对 wxPython 4 的更新

在 Phoenix 中运行上一个示例时，你遇到的第一个问题是 `SaveStream` 方法已不复存在。你需要改用 `SaveFile`。另一个问题实际上是由 Python 3 引入的。如果你在 Python 3 中运行此代码，你会发现 `StringIO` 模块不存在，你需要改用 `io`。因此，在下一个示例中，我更新了代码，使其同时支持 Python 3 和 wxPython 4。让我们看看它有何不同。

```python
# wxPython 4 / Python 3 版本
import wx
import wx.richtext
from io import BytesIO

class MyFrame(wx.Frame):
    def __init__(self):
        wx.Frame.__init__(self, None, title='富文本测试')
        sizer = wx.BoxSizer(wx.VERTICAL)
        self.rt = wx.richtext.RichTextCtrl(self)
        self.rt.SetMinSize((300,200))
        save_button = wx.Button(self, label="保存")
        save_button.Bind(wx.EVT_BUTTON, self.on_save)
        sizer = wx.BoxSizer(wx.VERTICAL)
        sizer.Add(self.rt, 1, wx.EXPAND|wx.ALL, 6)
        sizer.Add(save_button, 0, wx.EXPAND|wx.ALL, 6)
        self.SetSizer(sizer)
        self.Show()

    def on_save(self, event):
        out = BytesIO()
        handler = wx.richtext.RichTextXMLHandler()
        rt_buffer = self.rt.GetBuffer()
        handler.SaveFile(rt_buffer, out)
        self.xml_content = out.getvalue()
        print(self.xml_content)

if __name__ == "__main__":
    app = wx.App(False)
    frame = MyFrame()
    app.MainLoop()
```

主要区别在于开头的导入部分和 `on_save` 方法。你会注意到我们使用了 `io` 模块的 `BytesIO` 类。然后，我们以与之前相同的方式获取其余数据，只是将 `SaveStream` 替换为 `SaveFile`。打印出的 XML 是一个二进制字符串，因此如果你打算解析它，可能需要将该结果转换为字符串。我遇到过一些 XML 解析器无法正确处理二进制字符串的情况。

虽然本方法仅涉及提取 XML，但你可以轻松扩展它以提取 `RichTextCtrl` 支持的其他格式，例如 HTML 或富文本格式（RTF）本身。如果你需要将应用程序中的数据保存到数据库或其他数据存储中，这将是一个有用的工具。

## 配方 14-2. XRC 简介

### 问题

你是否曾想过能否使用 XML 创建 wxPython 程序？好吧，我以前也没想过，但确实有一种方法，它的名字叫 XRC。事实上，wxPython 自带一个名为 XRCed 的编辑器，你可以用它来布局你的 GUI（图形用户界面）并生成 XML 代码。在本章中，我们将快速介绍 XRC 以及如何使用它创建几个 GUI 骨架。我们将看两个仅使用 XRC 控件的示例，然后看第三个混合了一些非 XRC 小部件的示例。

### 解决方案

![A459092_1_En_14_Fig1_HTML.jpg](img/A459092_1_En_14_Fig1_HTML.jpg)

图 14-1 使用 XRC/XML 生成的登录对话框

我们经常看到的一个常见对话框是登录对话框。wxPython 在其文档和演示包中包含一个名为 XRCed 的 XRC 编辑器，我使用它创建了以下 XML 代码：

```xml
<?xml version="1.0" ?>
<resource>
    <object class="wxFrame" name="mainFrame">
        <title>登录对话框</title>
        <object class="wxBoxSizer">
            <orient>wxVERTICAL</orient>
            <object class="sizeritem">
                <object class="wxStaticText">
                    <label>用户名:</label>
                </object>
                <flag>wxALL</flag>
                <border>5</border>
            </object>
            <object class="sizeritem">
                <object class="wxTextCtrl" name="user_text"/>
                <flag>wxALL</flag>
                <border>5</border>
            </object>
            <object class="sizeritem">
                <object class="wxStaticText">
                    <label>密码:</label>
                </object>
                <flag>wxALL</flag>
                <border>5</border>
            </object>
            <object class="sizeritem">
                <object class="wxTextCtrl" name="pass_text">
                    <style>wxTE_PROCESS_ENTER|wxTE_PASSWORD</style>
                </object>
                <flag>wxALL</flag>
                <border>5</border>
            </object>
            <object class="sizeritem">
                <object class="wxButton" name="login_btn">
                    <label>登录</label>
                </object>
                <flag>wxALL|wxALIGN_CENTRE</flag>
                <border>5</border>
            </object>
            <object class="sizeritem">
                <object class="wxButton" name="cancel_btn">
                    <label>取消</label>
                </object>
                <flag>wxALL|wxALIGN_CENTRE</flag>
                <border>5</border>
            </object>
        </object>
        <size>200,100</size>
    </object>
</resource>
```

### 工作原理

要在你的 wxPython 中使用 XRC 代码，你只需要 `import wx.xrc` 或使用 `from wx import xrc`。让我们看看 Python 代码是什么样的。

```python
import wx
from wx import xrc

class MyApp(wx.App):
    def OnInit(self):
        res = xrc.XmlResource("login.xrc")
        frame = res.LoadFrame(None, 'mainFrame')
        frame.Show()
        return True

if __name__ == "__main__":
    app = MyApp(False)
    app.MainLoop()
```

在上述代码中，我们使用 xrc 的 `XmlResource` 方法打开我们的 XML 文件并将其加载到程序中。接下来，我们使用生成的变量从文件中加载特定的小部件。在这个例子中，我们通过调用 `LoadFrame` 仅加载了框架。请注意，我们在 `LoadFrame` 调用中传入了 `None`。第一个参数是父参数，由于此框架不应有父级，因此我们传入了 `None`。最后，我们调用框架的 `Show` 方法，以便我们能够实际看到我们的程序。仅此而已！现在让我们继续看一些稍微复杂的内容。

## 使用 XRC 创建笔记本

创建笔记本小部件比仅仅创建一个框架要稍微棘手一些。首先，在使用笔记本时，你通常会在其上放置多个面板。如果你的面板很复杂，这可能会让人感到困惑。因此，我们将看看如何创建一个简单的笔记本和一个稍微复杂一点的版本。让我们先从简单的开始。如果你想跟着做，请打开 XRCed 并尝试复制图 14-2 中截图所示的布局。

![A459092_1_En_14_Fig2_HTML.jpg](img/A459092_1_En_14_Fig2_HTML.jpg)

图 14-2 使用 XRC 创建的笔记本

在 XRCed 中向笔记本添加页面的技巧是，你需要选择子面板，然后选择右侧出现的 NotebookPage 选项卡。在那里你可以设置选项卡的标签。让我们看看生成的 XML。

```xml
<?xml version="1.0" ?>
<resource>
    <object class="wxFrame" name="DemoFrame">
        <title>XRC 笔记本演示</title>
        <object class="wxBoxSizer">
            <orient>wxVERTICAL</orient>
            <object class="sizeritem">
                <object class="wxNotebook" name="DemoNotebook">
                    <object class="notebookpage">
                        <object class="wxPanel" name="tabOne"/>
                    </object>
                    <object class="notebookpage">
                        <object class="wxPanel" name="tabTwo"/>
                    </object>
                </object>
                <flag>wxALL|wxEXPAND</flag>
                <border>5</border>
                <option>1</option>
            </object>
        </object>
    </object>
</resource>
```

这与我们之前看到的代码几乎相同。请注意，我们可以在 XML 本身中嵌入 sizer 标志（例如，`wxALL|wx.EXPAND`）。这非常简洁！加载此笔记本的代码与我们之前用于登录对话框的代码几乎完全相同。

```python
# notebookXrcDemo.py
import wx
from wx import xrc

class MyApp(wx.App):
    def OnInit(self):
        self.res = xrc.XmlResource("notebook.xrc")
        self.frame = self.res.LoadFrame(None, 'DemoFrame')
        self.frame.Show()
        return True

if __name__ == "__main__":
    app = MyApp(False)
    app.MainLoop()
```

这里唯一的区别是框架和 XRC 文件的名称。现在让我们继续看稍微复杂一点的笔记本示例。在这个示例中，我们将创建一个笔记本 XRC 文件和两个面板 XRC 文件，这些面板可以用作笔记本的选项卡。我们新的笔记本 XML 与旧的非常相似，因此我们将跳过它。但让我们花点时间看看面板 XRC 代码。以下是第一个：

```xml
<?xml version="1.0" ?>
<resource>
    <object class="wxPanel" name="panelOne">
        <object class="wxBoxSizer">
            <orient>wxVERTICAL</orient>
            <object class="sizeritem">
                <object class="wxTextCtrl">
                    <label>这是第一个标签页</label>
                </object>
                <flag>wxALL</flag>
                <border>5</border>
            </object>
            <object class="sizeritem">
                <object class="wxTextCtrl">
                    <label>一些文本</label>
                </object>
                <flag>wxALL</flag>
                <border>5</border>
            </object>
        </object>
    </object>
</resource>
```

你会注意到这个面板被加载为 TabOne（注意大写的 T），并包含两个文本控件。另一个面板 XRC 代码如下所示：

```xml
<?xml version="1.0" ?>
<resource>
    <object class="wxPanel" name="panelTwo">
        <object class="wxBoxSizer">
            <orient>wxVERTICAL</orient>
            <object class="sizeritem">
                <object class="wxListCtrl" name="DemoList">
                    <style>wxNO_BORDER|wxLC_REPORT|wxLC_EDIT_LABELS</style>
                </object>
                <flag>wxEXPAND</flag>
                <option>1</option>
            </object>
        </object>
    </object>
</resource>
```

这段 XML 只是创建了一个超级简单的空 `ListCtrl` 实例，该实例被扩展以填充面板。现在我们将注意力转向加载这些 XRC 文件的 Python 代码。

```python
# notebookXrcDemo2.py
import wx
from wx import xrc

class MyApp(wx.App):
    def OnInit(self):
        res = xrc.XmlResource("notebook2.xrc")
        frame = res.LoadFrame(None, "DemoFrame")
        panel = xrc.XRCCTRL(frame, "DemoPanel")
        notebook = xrc.XRCCTRL(panel, "DemoNotebook")

        # 加载另一个 xrc 文件
        res = xrc.XmlResource("panelOne.xrc")
        tabOne = res.LoadPanel(notebook, "panelOne")
        notebook.AddPage(tabOne, "TabOne")

        # 加载最后一个 xrc 文件
        res = xrc.XmlResource("panelTwo.xrc")
        tabTwo = res.LoadPanel(notebook, "panelTwo")
        notebook.AddPage(tabTwo, "tabTwo")

        frame.Show()
        return True

if __name__ == "__main__":
    app = MyApp(False)
    app.MainLoop()
```

这里我们只是从第一个 XRC 文件中提取了框架、面板和笔记本对象，并将它们作为添加其他控件的基础。加载另外两个面板很简单，我们只需像加载原始面板一样操作即可。然后，我们使用熟悉的 `AddPage` 方法将新面板添加到笔记本中。完成后，我们显示框架，就大功告成了！第二个面板中有一个空的 `ListCtrl`，当我第一次创建它时，由于忘记设置其样式，我一直收到错误消息。请确保你告诉它你希望它处于列表、报告或其他模式之一，否则你也会遇到问题。

## 在 XRC 外部添加控件

![A459092_1_En_14_Fig3_HTML.jpg](img/A459092_1_En_14_Fig3_HTML.jpg)

图 14-3 添加 XRC 中未包含的控件

XRC 的一个问题是它只支持可用小部件的一小部分。幸运的是，有一些方法可以“教会”XRC 如何使用新控件，但这超出了本入门章节的范围。相反，我将向你展示如何在 XRC 外部添加控件。这个概念与使用普通小部件相同，因此非常容易理解。事实上，我们将采用第二个笔记本示例，并向其中添加一个 `PlateButton`。

```python
# notebookXrcDemo3.py
import wx
from wx import xrc
import wx.lib.platebtn as platebtn

class MyApp(wx.App):
    def OnInit(self):
        self.res = xrc.XmlResource("notebook2.xrc")
        frame = self.res.LoadFrame(None, 'DemoFrame')
        panel = xrc.XRCCTRL(frame, "DemoPanel")
        notebook = xrc.XRCCTRL(panel, "DemoNotebook")

        sizer = wx.BoxSizer(wx.VERTICAL)
        btn = platebtn.PlateButton(panel, label="Test", style=platebtn.PB_STYLE_DEFAULT)
        sizer.Add(notebook, 1, wx.ALL|wx.EXPAND, 5)
        sizer.Add(btn)
        panel.SetSizer(sizer)

        frame.Show()
        return True

if __name__ == "__main__":
    app = MyApp(False)
    app.MainLoop()
```

请注意，我们只需将 XRC 面板控件作为 `PlateButton` 的父级，然后将笔记本和按钮添加到一个垂直方向的尺寸器中。现在，我们知道了如何在应用程序中将普通控件与 XRC 控件结合使用。

至此，你应该已经理解了如何使用 XRC 在 wxPython 中创建用户界面。它非常灵活，能帮助你分离逻辑与视图，从而遵循模型-视图-控制器范式。希望你能从本教程中学到很多，并在自己的工作中发现它的用处。

## 配方 14-3\. XRCed 简介

### 问题

如果你对 wxPython 不熟悉，但对 XML 不陌生，你可能会发现这个配方对你很有用。为什么？因为 wxPython 支持 XRC，这是一种用 XML 描述 GUI 的 XML 文件格式。事实上，wxPython 的文档与演示包中包含一个专门用于创建和操作这些文件的编辑器，名为 XRCed。本章将带你探索 XRCed 的功能和一般用法。

XRCed 的一个令人困惑之处在于，它曾经是一个独立于 wxPython 的项目，其网站至今仍存在。我听说，与随演示包一起发布的新版本相比，该网站上的旧版本与屏幕阅读器的配合效果更好。所以，如果你有视力问题，可能会觉得那个版本更合适。当然，旧版本自 2007 年以来就没有更新过……所以，请自行权衡。

### 解决方案

![A459092_1_En_14_Fig4_HTML.jpg](img/A459092_1_En_14_Fig4_HTML.jpg)

图 14-4 XRCed 的主屏幕

安装好演示应用程序后，运行名为 XRC Resource Editor 的工具。主屏幕如图 14-4 截图所示。你还会看到第二个较小的窗口，如图 14-5 所示：

![A459092_1_En_14_Fig5_HTML.jpg](img/A459092_1_En_14_Fig5_HTML.jpg)

图 14-5 XRCed 的控件窗口

这个辅助窗口允许你向界面添加各种控件。要真正理解其工作原理，我们应该创建一个简单的应用程序！

![A459092_1_En_14_Fig6_HTML.jpg](img/A459092_1_En_14_Fig6_HTML.jpg)

图 14-6 创建一个包含两个按钮的应用程序

### 工作原理

让我们用 XRCed 创建一个简单的双按钮应用程序。它不会执行任何操作，但会向你展示如何快速制作一个 GUI。打开 XRCed，在控件窗口（参见上一节）中点击 Frame 按钮。

你应该会看到一个未命名的 `wxFrame` 出现在右侧应用程序中，作为树形控件的一个根节点（参见本节开头的截图）。在本例中，我们将该框架命名为“MainFrame”。现在，在树形控件中选中该框架，添加一个名为“MainPanel”的面板。接着，在第二个浮动屏幕的顶部有一排按钮。点击左起第四个按钮（看起来像几个红色矩形），然后选择 BoxSizer 选项（请确保在另一个屏幕中已高亮选中面板对象）。

现在，选中树形控件中的 BoxSizer 项，点击浮动窗口的第三个按钮，向树形控件中添加两个按钮，并按图示命名。将你的工作保存为 `twoBtns.xrc`，最终你会得到一个如下所示的文件：

```xml
<?xml version="1.0" ?>
<resource version="2.5.0.1">
  <object class="wxFrame" name="MainFrame">
    <object class="wxPanel" name="MainPanel">
      <object class="wxBoxSizer">
        <orient>wxHORIZONTAL</orient>
        <object class="sizeritem">
          <object class="wxButton" name="ID_OK">
            <label>OK</label>
          </object>
          <flag>wxALL|wxEXPAND</flag>
          <border>5</border>
          <option>1</option>
        </object>
        <object class="sizeritem">
          <object class="wxButton" name="ID_CANCEL">
            <label>Cancel</label>
          </object>
          <flag>wxALL|wxEXPAND</flag>
          <border>5</border>
          <option>1</option>
        </object>
      </object>
    </object>
  </object>
</resource>
```

令人惊讶的是，XRCed 实际上生成了易于阅读的 XML 代码。现在我们只需要弄清楚如何用 wxPython 加载这个 XML。幸运的是，这其实非常简单。请看下面的代码。

```python
import wx
from wx import xrc

class MyApp(wx.App):
    def OnInit(self):
        self.res = xrc.XmlResource("twoBtns.xrc")
        self.frame = self.res.LoadFrame(None, 'MainFrame')
        self.frame.Show()
        return True

if __name__ == "__main__":
    app = MyApp(False)
    app.MainLoop()
```

要加载 XML，我们需要从 `wx` 中导入 `xrc` 模块。然后，通过以下代码行加载 XML：`xrc.XmlResource("twoBtns.xrc")`。请注意，我们必须传入 xrc 文件的名称（或路径）。你可能需要将其更改为你保存的文件名。然后，要加载框架，我们调用 xml 资源对象的 `LoadFrame` 方法，传入 `None`（即无父级）和我们在 xrc 文件中为框架指定的名称。这一步非常容易出错。你必须在 Python 代码中完全按照 xrc 文件中的方式输入控件的名称，否则它将无法工作（或者可能工作，但结果并非你所预期）。是的，名称是区分大小写的。无论如何，完成这一步后，你只需像在普通 wxPython 文件中那样操作即可。

## 创建更复杂的界面

![A459092_1_En_14_Fig7_HTML.jpg](img/A459092_1_En_14_Fig7_HTML.jpg)

图 14-7 在 XRCed 中创建 wx.Notebook

上一节中的示例非常基础。让我们看看如何将应用程序的一部分用 XRC 创建，另一部分用 wxPython 创建。在图 14-7 的截图中，我们有一个包含两页的笔记本，其下方有一个 PlateButton。笔记本、框架和面板都是用 XRC 制作的，而 PlateButton 则是普通的 wx 控件。以下是 XML 代码：

```xml
<?xml version="1.0" ?>
<resource version="2.5.0.1">
  <object class="wxFrame" name="DemoFrame">
    <object class="wxPanel" name="DemoPanel">
      <object class="wxBoxSizer">
        <orient>wxVERTICAL</orient>
        <object class="sizeritem">
          <object class="wxNotebook" name="DemoNotebook">
            <object class="notebookpage">
              <label>tabOne</label>
              <object class="wxPanel" name="NotebookPage1"/>
            </object>
            <object class="notebookpage">
              <label>tabTwo</label>
              <object class="wxPanel" name="NotebookPage2"/>
            </object>
          </object>
          <flag>wxALL|wxEXPAND</flag>
          <border>5</border>
          <option>1</option>
        </object>
      </object>
    </object>
    <title>XRC Notebook Demo</title>
  </object>
</resource>
```

现在让我们添加 PlateButton。

```python
import wx
from wx import xrc
import wx.lib.platebtn as platebtn

class MyApp(wx.App):
    def OnInit(self):
        self.res = xrc.XmlResource("notebook.xrc")
        frame = self.res.LoadFrame(None, 'DemoFrame')
        panel = xrc.XRCCTRL(frame, "DemoPanel")
        notebook = xrc.XRCCTRL(panel, "DemoNotebook")
        sizer = wx.BoxSizer(wx.VERTICAL)
        btn = platebtn.PlateButton(panel, label="Test",
                                   style=platebtn.PB_STYLE_DEFAULT)
        btn.Bind(wx.EVT_BUTTON, self.onButton)
        sizer.Add(notebook, 1, wx.ALL|wx.EXPAND, 5)
        sizer.Add(btn)
        panel.SetSizer(sizer)
        frame.Show()
        return True

    def onButton(self, event):
        """ """
        print("你按下了按钮！")

if __name__ == "__main__":
    app = MyApp(False)
    app.MainLoop()
```

如你所见，这就像用纯 wxPython 创建应用程序一样简单。如果 XRC 中定义了一个 `wx.Button`，我们会像处理面板一样，为其创建一个句柄。有了句柄之后，我们就可以像往常一样将事件绑定到按钮上。

## 使用 XRCed 生成 Python 代码

XRCed 应用程序包含一个 Python 代码生成器，我们可以将其子类化以用于我们自己的代码。首先，我们将使用本文中的第一个简单示例，然后扩展该示例，并向你展示如何绑定事件。在 XRCed 中，加载第一个示例，然后转到“文件”->“生成 Python”。接受默认设置，点击“生成模块”按钮。你现在应该会得到一些自动生成的代码，如下所示：

```python
# 此文件由 pywxrc 自动生成。
# -*- coding: UTF-8 -*-

import wx
import wx.xrc as xrc

__res = None

def get_resources():
    """ 此函数提供对本模块中 XML 资源的访问。"""
    global __res
    if __res == None:
        __init_resources()
    return __res

class xrcMainFrame(wx.Frame):
    #!XRCED:begin-block:xrcMainFrame.PreCreate
    def PreCreate(self, pre):
        """ 此函数在类的初始化期间被调用。
        重写此函数以在窗口创建前进行自定义设置，通常用于使用 SetWindowStyle() 和 SetExtraStyle() 设置额外的窗口样式。
        """
        pass
    #!XRCED:end-block:xrcMainFrame.PreCreate

    def __init__(self, parent):
        # 两阶段创建（参见 http://wiki.wxpython.org/index.cgi/TwoStageCreation）
        pre = wx.PreFrame()
        self.PreCreate(pre)
        get_resources().LoadOnFrame(pre, parent, "MainFrame")
        self.PostCreate(pre)
        # 为控件定义变量，绑定事件处理程序

# ------------------------ 资源数据 ----------------------
def __init_resources():
    global __res
    __res = xrc.EmptyXmlResource()
    __res.Load('twoBtns.xrc')
```

这段代码看起来有点丑，但如果你能读懂常规的 wxPython，那么你应该能理解它。现在我们来创建这段代码的一个子类。我们这样做的主要原因是，这样我们就可以修改 XRC 文件和后续生成的代码，而我们的子类基本上可以保持不变。这有助于我们将模型（XML）与视图（wxPython 代码）分离开来。

特别说明：上述 XRC 示例在 wxPython 4 中无法运行！

无论如何，以下是我们可以在 wxPython Classic 中与此 XRC 示例一起使用的简单示例代码：

```python
# twoBtns_xrc_subclass.py
import twoBtns_xrc
import wx

class XrcFrameSubClass(twoBtns_xrc.xrcMainFrame):
    """ """
    def __init__(self):
        """构造函数"""
        twoBtns_xrc.xrcMainFrame.__init__(self, parent=None)
        self.Show()

if __name__ == "__main__":
    app = wx.App(False)
    frame = XrcFrameSubClass()
    app.MainLoop()
```

注意，我们导入了模块 `twoBtns_xrc`，这与我所称的 XRC 文件类似。XRCed 会在 Python 文件名后添加 `_xrc` 部分。导入后，我们就可以访问 XRC 框架对象并创建其子类。

这涵盖了使用 XRCed 应用程序的基础知识。希望你现在已经掌握了足够的知识，能够明智地使用它，并能够利用这些快捷方式创建一些真正令人惊叹的代码。如果需要帮助，请务必查看下一节中的链接，向 wxPython 邮件列表发送电子邮件，或者尝试在 IRC 频道上向 wx 团队提问。

## 配方 14-4\. 如何在 XRC 中创建网格

### 问题

在使用 XRC 时，某些小部件比其他小部件更难添加到应用程序中。在本配方中，我们将探讨如何将网格小部件添加到我们的应用程序中。

从 `wx.grid.Grid` 添加网格小部件应该和其他小部件一样，但如果你运行下面的代码，你会发现一个奇怪的问题：

```python
import wx
from wx import xrc

class MyApp(wx.App):
    def OnInit(self):
        self.res = xrc.XmlResource("grid.xrc")
        frame = self.res.LoadFrame(None, 'MyFrame')
        panel = xrc.XRCCTRL(frame, "MyPanel")
        grid = xrc.XRCCTRL(panel, "MyGrid")
        print(type(grid))
        grid.CreateGrid(25, 6)
        sizer = wx.BoxSizer(wx.VERTICAL)
        sizer.Add(grid, 1, wx.EXPAND|wx.ALL, 5)
        panel.SetSizer(sizer)
        frame.Show()
        return True

if __name__ == "__main__":
    app = MyApp(False)
    app.MainLoop()
```

你会注意到，当你运行这段代码时，打印出来的类型是 `wx._windows.ScrolledWindow`，而不是一个网格对象。因此，在 Python 2 中你会得到以下回溯信息：

```
AttributeError: ‘ScrolledWindow’ object has no attribute ‘CreateGrid’
  File "c:\Users\mdriscoll\Desktop\xrcGridDemo.py", line 26, in <module>
    app = MyApp(False)
  File "C:\Python26\Lib\site-packages\wx-2.8-msw-unicode\wx\_core.py", line 7981, in __init__
    self._BootstrapApp()
  File "C:\Python26\Lib\site-packages\wx-2.8-msw-unicode\wx\_core.py", line 7555, in _BootstrapApp
    return _core_.PyApp__BootstrapApp(*args, **kwargs)
  File "c:\Users\mdriscoll\Desktop\xrcGridDemo.py", line 14, in OnInit
    grid.CreateGrid(25, 6)
```

Python 3 中的回溯信息非常相似，因此这里不再重复。相反，我们来看看上一个示例代码中尝试加载的 XRC 文件。

```xml
<?xml version="1.0" ?>
<resource version="2.5.0.1">
  <object class="wxFrame" name="MyFrame">
    <object class="wxPanel" name="MyPanel">
      <object class="wxBoxSizer">
        <orient>wxVERTICAL</orient>
        <object class="sizeritem">
          <object class="wxGrid" name="MyGrid"/>
          <flag>wxALL|wxEXPAND</flag>
          <border>5</border>
          <option>1</option>
        </object>
      </object>
    </object>
    <title>XRC Grid</title>
  </object>
</resource>
```

如你所见，你应该得到一个 `wxGrid` 对象。解决方案是什么？你需要导入 `wx.grid`！根据 wxPython 的创建者 Robin Dunn 的说法，以下是需要这样做的原因：“你需要在你的 Python 代码中导入 `wx.grid`。当你这样做时，一些内部数据结构会使用网格类的类型信息进行更新，这些信息在确定如何将 C++ 指针转换为适合 `XRCCTRL` 返回值的正确类型的 Python 对象时会被用到。”

### 解决方案

那么，让我们利用这些信息来更新我们的代码，以便能够将网格添加到我们的应用程序中。

```python
import wx
import wx.grid
from wx import xrc

class MyApp(wx.App):
    def OnInit(self):
        self.res = xrc.XmlResource("grid.xrc")
        frame = self.res.LoadFrame(None, 'MyFrame')
        panel = xrc.XRCCTRL(frame, "MyPanel")
        grid = xrc.XRCCTRL(panel, "MyGrid")
        print(type(grid))
        grid.CreateGrid(25, 6)
        sizer = wx.BoxSizer(wx.VERTICAL)
        sizer.Add(grid, 1, wx.EXPAND|wx.ALL, 5)
        panel.SetSizer(sizer)
        frame.Show()
        return True

if __name__ == "__main__":
    app = MyApp(False)
    app.MainLoop()
```

### 工作原理

正如 Robin 之前提到的，这段代码之所以能工作，而原始代码不能，是因为我们现在导入了 `wx.grid`。这是使用封装了 C++ 的 GUI 工具包时可能遇到的问题之一，但总的来说，我认为你会发现这类问题并不常见。

运行这段代码后，屏幕将显示如图 14-8 所示的效果：

![A459092_1_En_14_Fig8_HTML.jpg](img/A459092_1_En_14_Fig8_HTML.jpg)

图 14-8 在 XRCed 中为应用程序添加网格控件

在 XRC 中创建控件可能颇具挑战性，但这也是一次有益的体验，因为它能真正帮助你实现逻辑与用户界面的分离。在本节中，我们学习了如何处理一个相对直接的问题。正如我们在上一节中所见，添加一个 XRC 中原本不存在的控件会稍微困难一些。