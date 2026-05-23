# 2. 处理图像

## 配方 2-1. 如何为你的 wxPython 应用截屏

### 问题

你是否曾想过，让你的 wxPython 代码为自己截取一张屏幕截图会很酷？嗯，Andrea Gavana（wxPython 的核心开发者之一）想出了一个很酷的方法来实现这一点。结合他在 wxPython 邮件列表上告诉我们的内容以及我从其他来源学到的知识，你很快就能学会如何不仅截取屏幕截图，还能将其发送到打印机！完成后，你将拥有一个看起来像图 2-1 的应用程序。

![A459092_1_En_2_Fig1_HTML.jpg](img/A459092_1_En_2_Fig1_HTML.jpg)

图 2-1 截取屏幕截图

### 解决方案

你可以通过几种不同的方式来处理这个项目。你可以创建实际执行截屏的代码，也可以编写一个调用该代码的应用程序。我们将从创建一个用于截屏的应用程序开始。让我们来看一下。

```python
import sys
import wx
import snapshotPrinter
class MyForm(wx.Frame):
    def __init__(self):
        wx.Frame.__init__(self, None, title="Screenshot Tutorial")
        panel = wx.Panel(self)
        screenshotBtn = wx.Button(panel, label="Take Screenshot")
        screenshotBtn.Bind(wx.EVT_BUTTON, self.onTakeScreenShot)
        printBtn = wx.Button(panel, label="Print Screenshot")
        printBtn.Bind(wx.EVT_BUTTON, self.onPrint)
        sizer = wx.BoxSizer(wx.HORIZONTAL)
        sizer.Add(screenshotBtn, 0, wx.ALL|wx.CENTER, 5)
        sizer.Add(printBtn, 0, wx.ALL|wx.CENTER, 5)
        panel.SetSizer(sizer)
    def onTakeScreenShot(self, event):
        """
        Takes a screenshot of the screen at given pos & size (rect).
        Method based on a script by Andrea Gavana
        """
        print('Taking screenshot...')
        rect = self.GetRect()

        # adjust widths for Linux (figured out by John Torres
        # http://article.gmane.org/gmane.comp.python.wxpython/67327)
        if sys.platform == 'linux2':
            client_x, client_y = self.ClientToScreen((0, 0))
            border_width = client_x - rect.x
            title_bar_height = client_y - rect.y
            rect.width += (border_width * 2)
            rect.height += title_bar_height + border_width

        # Create a DC for the whole screen area
        dcScreen = wx.ScreenDC()

        # On Windows and Mac, we can just call GetAsBitmap on the wx.ScreenDC
        # and it will give us what we want.
        bmp = dcScreen.GetAsBitmap().GetSubBitmap(rect)
        if not bmp.IsOk():

            # Create a Bitmap that will hold the screenshot image later on
            # Note that the Bitmap must have a size big enough to hold the screenshot
            # -1 means using the current default colour depth
            bmp = wx.EmptyBitmap(rect.width, rect.height)
            #Create a memory DC that will be used for actually taking the screenshot
            memDC = wx.MemoryDC()

            # Tell the memory DC to use our Bitmap
            # all drawing action on the memory DC will go to the Bitmap now
            memDC.SelectObject(bmp)

            # Blit (in this case copy) the actual screen on the memory DC
            # and thus the Bitmap
            memDC.Blit( 0, # Copy to this X coordinate
                        0, # Copy to this Y coordinate
                        rect.width, # Copy this width
                        rect.height, # Copy this height
                        dcScreen, # Where to copy from
                        rect.x, # What's the X offset in the original DC?
                        rect.y  # What's the Y offset in the original DC?
                        )

            # Select the Bitmap out of the memory DC by selecting a new
            # uninitialized Bitmap
            memDC.SelectObject(wx.NullBitmap)
        img = bmp.ConvertToImage()
        fileName = "myImage.png"
        img.SaveFile(fileName, wx.BITMAP_TYPE_PNG)
        print('...saving as png!')
    def onPrint(self, event):
        """
        Send screenshot to the printer
        """
        printer = snapshotPrinter.SnapshotPrinter()
        printer.sendToPrinter()

# 运行程序
if __name__ == "__main__":
    app = wx.App(False)
    frame = MyForm()
    frame.Show()
    app.MainLoop()
```

`清单 2-1` `截取屏幕截图的代码`

### 工作原理

这段代码创建了一个包含两个按钮的框架。虽然略显单调，但这毕竟只是一个简单的示例。我们最关注的部分是 `onTakeScreenShot` 方法。正如我之前提到的，它基于 Andrea Gavana 编写的一个脚本。不过，我添加了 John Torres 提供的一个条件判断，使得该脚本在 Linux 系统上表现更佳，因为它最初是为 Windows 编写的。代码中的注释说明了其逻辑，请花时间仔细阅读。读完后，我们将继续探讨如何将结果发送到打印机。

### 快照打印脚本

创建一个能够截取屏幕截图并打印的简单应用程序，其工作量并不比单纯截取屏幕截图多多少。你可以将这个脚本与之前的脚本结合起来，形成一个完整的截图与打印工具。

该打印工具的最终效果将如图 2-2 所示。

![A459092_1_En_2_Fig2_HTML.jpg](img/A459092_1_En_2_Fig2_HTML.jpg)

`图 2-2` `打印屏幕截图`

这个初始脚本实际上将图像硬编码在其中，因此如果你希望以不同的名称保存图像，则需要自行添加该功能。不过，我们先花点时间通读一下代码，如清单 2-2 所示：

```python
# snapshotPrinter.py
import os
import wx
from wx.html import HtmlEasyPrinting, HtmlWindow
class SnapshotPrinter(wx.Frame):
    def __init__(self, title='Snapshot Printer'):
        wx.Frame.__init__(self, None, title=title,
                          size=(650,400))
        self.panel = wx.Panel(self)
        self.printer = HtmlEasyPrinting(
            name='Printing', parentWindow=None)
        self.html = HtmlWindow(self.panel)
        self.html.SetRelatedFrame(self, self.GetTitle())
        if not os.path.exists('screenshot.htm'):
            self.createHtml()
        self.html.LoadPage('screenshot.htm')
        pageSetupBtn = wx.Button(self.panel, label='Page Setup')
        printBtn = wx.Button(self.panel, label="Print")
        cancelBtn = wx.Button(self.panel, label="Cancel")
        self.Bind(wx.EVT_BUTTON, self.onSetup, pageSetupBtn)
        self.Bind(wx.EVT_BUTTON, self.onPrint, printBtn)
        self.Bind(wx.EVT_BUTTON, self.onCancel, cancelBtn)
        sizer = wx.BoxSizer(wx.VERTICAL)
        btnSizer = wx.BoxSizer(wx.HORIZONTAL)
        sizer.Add(self.html, 1, wx.GROW)
        btnSizer.Add(pageSetupBtn, 0, wx.ALL, 5)
        btnSizer.Add(printBtn, 0, wx.ALL, 5)
        btnSizer.Add(cancelBtn, 0, wx.ALL, 5)
        sizer.Add(btnSizer)
        self.panel.SetSizer(sizer)
        self.panel.SetAutoLayout(True)
    def createHtml(self):
        '''
        在应用程序的主目录中创建一个 HTML 文件，
        其中包含显示快照所需的信息
        '''
        print('creating html...')
        html = '''<html><body><img src="myImage.png"></body></html>'''
        with open('screenshot.htm', 'w') as fobj:
            fobj.write(html)
    def onSetup(self, event):
        self.printer.PageSetup()
    def onPrint(self, event):
        self.sendToPrinter()
    def sendToPrinter(self):
        self.printer.GetPrintData().SetPaperId(wx.PAPER_LETTER)
        self.printer.PrintFile(self.html.GetOpenedPage())
    def onCancel(self, event):
        self.Close()
if __name__ == '__main__':
    app = wx.App(False)
    frame = SnapshotPrinter()
    frame.Show()
    app.MainLoop()
```

`清单 2-2` `调用截图代码的应用程序代码`

这个小脚本使用了 `HtmlWindow` 控件和 `HtmlEasyPrinting` 方法将内容发送到打印机。基本上，你可以创建一些非常简单的 HTML 代码（参见 `createHtml` 方法），然后使用 `HtmlWindow` 来查看它。接着，使用 `HtmlEasyPrinting` 将其发送到打印机。它实际上会显示打印机对话框，让你选择要将文档发送到哪台打印机。

能够保存应用程序的屏幕截图对于调试目的非常有价值。例如，如果你正在编写软件的自动化测试，当应用程序崩溃或抛出警告时，你可以保存屏幕截图，从而可能诊断出发生了什么问题。希望你觉得这个技巧有用。我知道它时不时地帮了我大忙。

## 技巧 2-2. 如何在标题栏中嵌入图像

### 问题

有时，你只想在应用程序的标题栏中添加一些自定义内容。一个有趣的添加项是图像。Windows 上的大多数应用程序在标题栏的左上角都有应用程序的徽标。当你运行 wxPython 脚本时，它只会使用一个通用的默认图标。在本技巧中，我们将探讨三种不同的方法，将自定义图像添加到标题栏中。

第一种方法是从可执行文件中提取嵌入的图像。第二种方法是获取你已有的图像并直接嵌入。最后一种方法是将你的图像转换为一个可以导入的 Python 文件。我相信你也可以使用 Python 图像库（即 Pillow）来处理，甚至可能使用绘图处理器，但本技巧中不会涉及这些。

注意：本技巧仅适用于 Windows。

### 解决方案

让我们从学习如何从可执行文件中提取图像开始。实际上这非常简单。以下是一个超级简单的示例：

```python
import sys
import wx
class MyForm(wx.Frame):
    def __init__(self):
        wx.Frame.__init__(self, None, title='Image Extractor')
        self.panel = wx.Panel(self)
        loc = wx.IconLocation(sys.executable, 0)
        self.SetIcon(wx.Icon(loc))
if __name__ == '__main__':
    app = wx.App(False)
    frame = MyForm().Show()
    app.MainLoop()
```

### 工作原理

在这个示例中，我使用以下代码从 python.exe 中提取 Python 3.5 图标：

```python
loc = wx.Icon(r'C:\Python35\python.exe', 0)
```

然后我使用 `SetIcon()` 设置框架的图标。请注意，我只需要使用 `wx.Icon` 就能从 `IconLocation` 实例中提取图标。在 wxPython Classic 中，你需要将 `wx.Icon` 替换为 `wx.IconFromLocation` 才能实现此功能。

运行这段代码后，你应该会看到如图 2-3 所示的界面。

![A459092_1_En_2_Fig3_HTML.jpg](img/A459092_1_En_2_Fig3_HTML.jpg)

图 2-3 带有来自 python.exe 的自定义图像的标题栏

你会注意到，在这张截图中，角落处可以看到 Python 标志。现在，请注释掉类的 `__init__` 方法中的最后两行，然后重新运行代码。你应该会看到如图 2-4 所示的效果。

![A459092_1_En_2_Fig4_HTML.jpg](img/A459092_1_En_2_Fig4_HTML.jpg)

图 2-4 带有通用默认图像的标题栏

左上角的那个图像是 wxPython 在你未自行设置图标时使用的通用图标。

### 使用你自己的图像

使用你自己的图像实际上比从可执行文件中提取图标要简单一些。以下代码与前一个示例代码的主要区别在于，我移除了对 `wx.IconLocation` 的调用，并添加了一个 `wx.Icon` 对象。`wx.Icon` 对象只需要图标的路径和 `wx.BITMAP_TYPE_ICO` 标志。

让我们看看这如何改变代码。

```python
import wx
class MyForm(wx.Frame):
    def __init__(self):
        wx.Frame.__init__(self, None, title='自定义图像')
        self.panel = wx.Panel(self, wx.ID_ANY)
        ico = wx.Icon('py.ico', wx.BITMAP_TYPE_ICO)
        self.SetIcon(ico)
if __name__ == '__main__':
    app = wx.App(False)
    frame = MyForm().Show()
    app.MainLoop()
```

在运行这段代码之前，你需要找到你自己的图标 (.ico) 文件，并修改代码以使用它。在这个示例中，我使用了手头的一个 Python 图标。它实际上是 wxPython 框架的标志，一旦你在自己的机器上安装了 wxPython，你可能就能找到它。

当我运行这段代码时，最终生成了以下应用程序（如图 2-5 所示）。

![A459092_1_En_2_Fig5_HTML.jpg](img/A459092_1_En_2_Fig5_HTML.jpg)

图 2-5 添加自定义图像

现在，我们可以继续介绍向标题栏添加图像的最终方法了！

### 在 Python 代码中创建图像

我采用的最后一种方法可能是最好的。在这种方法中，我使用 wxPython 的 `img2py` 工具将一个图标或图像转换为 Python 文件。为什么这可能是最好的方法？因为通过将图像文件嵌入到 Python 文件中，你可以简化使用 `py2exe` 分发应用程序的过程。至少，我的经验是这样的。

在我的机器上，`img2py` 工具可以在你的 Python `Scripts` 文件夹中找到。我还在 Python 的 `site-packages` 目录下的 `site-packages\wx-4.0-msw\wx\tools` 中找到了它（请根据你的 wxPython 版本修改此路径）。

为了简化操作，我强烈建议打开一个终端，并导航到存放图标文件的文件夹。然后，你只需要运行以下命令：

```
img2py python.ico my_icon.py
```

第一个参数是图标文件的路径。你给出的最后一个参数是你希望 `img2py` 创建的 Python 文件的名称（即，将图标嵌入到的文件）。现在，将你刚刚创建的 Python 文件复制到包含你的 wxPython 脚本的文件夹中，以便它可以导入它（或者你也可以直接将 Python 文件中的代码复制到你正在创建的应用程序的文本中）。

**注意**

如果你使用的是 Windows，在你的 Python 安装目录的 `Scripts` 文件夹中有一个 `img2py.exe`。否则，你需要前往你的 wxPython 安装位置，并导航到 `tools` 文件夹来直接运行该脚本。

顺便提一下，`img2py` 有一些你可以使用的命令行开关。尝试不带任何参数运行 `img2py` 来查看其手册页，这样你就可以了解它的选项了。

对于这个示例，我将导入我们新的图像模块。要获取图标，你需要调用图标文件的 `PyEmbeddedImage` 实例的 `GetIcon()` 方法，我已经导入了该实例。请查看下面的代码，了解我正在做什么。你可能还想打开我生成的 Python 文件，看看它是什么样子的。

```
import wx
import my_icon
class MyForm(wx.Frame):
    def __init__(self):
        wx.Frame.__init__(self, None, title='Python 图像标题')
        self.panel = wx.Panel(self, wx.ID_ANY)
        ico = my_icon.PyEmbeddedImage(my_icon.py)
        self.SetIcon(ico.data.GetIcon())

# 运行程序
if __name__ == '__main__':
    app = wx.App(False)
    frame = MyForm().Show()
    app.MainLoop()
```

这段代码创建的应用程序应该与我们之前创建的应用程序看起来相同，只是标题文本不同。

理想情况下，本指南能帮助你学会如何在你的应用程序中使用图标。请记住，你可以将这些技术用于任何你想要插入到应用程序中的图像——不仅仅是标题栏图标，还可以是你将在应用程序中使用的任何静态图像，例如任务栏图标或工具栏图标。祝你好运！

## 配方 2-3. 如何在面板上放置背景图像

### 问题

我收到很多来自学习 Python 和 wxPython 的人的电子邮件。在其中一封邮件中，我收到一个请求，要求使用 Tkinter 或 wxPython 创建一个图形用户界面（GUI），该界面具有背景图像，并且上面有按钮。在研究了 Tkinter 之后，我发现它的 `PhotoImage` 小部件只支持两种格式：`gif` 和 `pgm`（除非我安装了 Pillow 包）。因此，我决定尝试一下 wxPython。以下是我的发现。

### 一个不好的示例

利用我的搜索技巧，我在 daniweb 上找到了一个似乎可行的帖子。我在这里复现了该示例的一个变体。

```
# 在 wxPython 面板上创建背景图像
# 并在图像上显示一个按钮
import wx
class Panel1(wx.Panel):
    """
    wx.Panel 的子类
    """
    def __init__(self, parent, id):
        wx.Panel.__init__(self, parent, id)
        try:
            # 选择一个你工作文件夹中拥有的图像文件
            # 你可以加载 .jpg  .png  .bmp 或
            # .gif 文件
            image_file = 'roses.jpg'
            bmp1 = wx.Image(
                image_file,
                wx.BITMAP_TYPE_ANY).ConvertToBitmap()
            # 图像的左上角锚定在面板坐标 (0, 0) 处
            self.my_bitmap = wx.StaticBitmap(
                self, -1, bmp1, (0, 0))
            # 显示一些图像细节
            str1 = "%s  %dx%d" % (image_file, bmp1.GetWidth(),
                                   bmp1.GetHeight())
            parent.SetTitle(str1)
        except IOError:
            print("未找到图像文件 %s" % imageFile)
            raise SystemExit
        self.my_button = wx.Button(
            self.my_bitmap, label="按钮 1",
            pos=(8, 8))
if __name__ == "__main__":
    app = wx.App(False)
    my_frame = wx.Frame(None, -1, "面板上的图像",
                        size=(350, 400))
    # 创建类实例
    panel = Panel1(my_frame, -1)
    my_frame.Show(True)
    app.MainLoop()
```

当我第一次看到这段代码时，我的第一反应是：“这大概不太妙。”为什么我会这么想呢？因为发帖人使用了一个 `wx.StaticBitmap` 作为按钮的父容器。`StaticBitmap` 控件并非像 `Panel` 或 `Frame` 那样的容器控件，所以我认为这可能不是一个好主意。于是，我在 `#wxPython` IRC 频道上询问了 Robin Dunn 的看法。他说，如果按照上述示例操作，很可能会遇到 Tab 键遍历等问题，因此他建议我使用 `EVT_ERASE_BACKGROUND` 事件来进行自定义绘制。由于 Robin Dunn 是 wxPython 的创始人，我最终采纳了他的建议。

**注意**

当我在装有 wxPython Phoenix 的 Windows 7 机器上运行这段代码时，绘制控件时确实出现了严重问题，甚至难以终止进程。请自行承担风险！

### 解决方案

### 一个更好的示例

遵循 Robin 的建议，我最终编写了以下代码：

```
import wx
class MainPanel(wx.Panel):
    """"""
    def __init__(self, parent):
        """构造函数"""
        wx.Panel.__init__(self, parent=parent)
        self.frame = parent
        sizer = wx.BoxSizer(wx.VERTICAL)
        hSizer = wx.BoxSizer(wx.HORIZONTAL)
        for num in range(4):
            label = "按钮 %s" % num
            btn = wx.Button(self, label=label)
            sizer.Add(btn, 0, wx.ALL, 5)
        hSizer.Add((1,1), 1, wx.EXPAND)
        hSizer.Add(sizer, 0, wx.TOP, 100)
        hSizer.Add((1,1), 0, wx.ALL, 75)
        self.SetSizer(hSizer)
        self.Bind(wx.EVT_ERASE_BACKGROUND, self.OnEraseBackground)
    def OnEraseBackground(self, evt):
        """
        为背景添加图片
        """
        # 摘自 ColourDB.py
        dc = evt.GetDC()
        if not dc:
            dc = wx.ClientDC(self)
        rect = self.GetUpdateRegion().GetBox()
        dc.SetClippingRect(rect)
        dc.Clear()
        bmp = wx.Bitmap("big_cat.jpg")
        dc.DrawBitmap(bmp, 0, 0)
class MainFrame(wx.Frame):
    """"""
    def __init__(self):
        """构造函数"""
        wx.Frame.__init__(self, None, size=(600,450))
        panel = MainPanel(self)
        self.Center()
class Main(wx.App):
    """"""
    def __init__(self, redirect=False, filename=None):
        """构造函数"""
        wx.App.__init__(self, redirect, filename)
        dlg = MainFrame()
        dlg.Show()
if __name__ == "__main__":
    app = Main()
    app.MainLoop()
```

图 2-6 是一个示例截图，背景图片是我夏天拍的一张有趣的大猫照片。

![A459092_1_En_2_Fig6_HTML.jpg](img/A459092_1_En_2_Fig6_HTML.jpg)

图 2-6 添加背景图片

需要关注的核心代码如下：

```
def OnEraseBackground(self, evt):
    """
    为背景添加图片
    """
    # 摘自 ColourDB.py
    dc = evt.GetDC()
    if not dc:
        dc = wx.ClientDC(self)
    rect = self.GetUpdateRegion().GetBox()
    dc.SetClippingRect(rect)
    dc.Clear()
    bmp = wx.Bitmap("big_cat.jpg")
    dc.DrawBitmap(bmp, 0, 0)
```

我从 wxPython Demo 中的 `ColourDB.py` 示例中复制了这段代码，并稍作修改以适配我的应用程序。基本上，你只需将面板绑定到 `EVT_ERASE_BACKGROUND` 事件，并在该事件处理程序中获取设备上下文（DC），在本例中，这个 DC 就是面板本身（我想是的）。我调用了 `Clear` 方法，主要是因为在我的实际应用中，我使用了一张带有透明度的图片，而背景会透过透明区域显示出来。通过清除操作，我消除了这种背景渗透现象。总之，条件判断语句检查 DC 是否为 `None` 或为空（我不太确定具体是哪种情况），如果不是，则更新区域（即“脏区域”——应用程序中被其他窗口遮挡而“损坏”的部分）。然后我获取图片，并使用 `DrawBitmap` 将其应用到背景上。这个方法有点奇特，我并没有完全理解其原理，但它确实有效。

你可以随意尝试这两种方法，看看哪种最适合你。它有点像 Robin Dunn 的方法，也使用了 DC，但与我使用的类型不同。

至此，你已经掌握了为面板添加背景图片所需的知识。我仍然时不时看到有人询问如何实现这类功能，所以我仍然认为这是一个值得理解的重要主题。例如，你可以使用这个技巧来创建自定义启动画面。无论如何，尽情享受这段代码吧，多尝试一下，看看你能用它做些什么。