# 19. 与你的应用程序交互

## 配方 19-1. 如何使用 `reload()` 交互式编辑 GUI

### 问题

几年前，我在 StackOverflow 上看到一个有趣的问题，提问者想知道如何动态编写 wxPython 程序。换句话说，他希望能够在编辑代码后，无需关闭并重新运行程序，就能刷新应用程序。最简单的方法是使用 Python 内置的 `reload()` 功能。如果采用这种方法，我们需要构建一个简单的前端来导入我们想要交互式修改的代码。

### 解决方案

![A459092_1_En_19_Fig1_HTML.jpg](img/A459092_1_En_19_Fig1_HTML.jpg)

图 19-1 实时重载你的应用程序

创建重载应用程序非常简单。我们只需要一些可以动态重载的应用程序代码。剩下的工作由 Python 完成。我们先来看重载应用程序的代码，然后再看一个我们想要编辑和重载的简单应用程序。

```python
# main.py
import testApp
import wx
class ReloaderPanel(wx.Panel):
    """"""
    def __init__(self, parent):
        """构造函数"""
        wx.Panel.__init__(self, parent)
        self.testFrame = None
        showAppBtn = wx.Button(self, label="显示应用")
        showAppBtn.Bind(wx.EVT_BUTTON, self.onShowApp)
        reloadBtn = wx.Button(self, label="重载")
        reloadBtn.Bind(wx.EVT_BUTTON, self.onReload)
        mainSizer = wx.BoxSizer(wx.VERTICAL)
        mainSizer.Add(showAppBtn, 0, wx.ALL|wx.CENTER, 5)
        mainSizer.Add(reloadBtn, 0, wx.ALL|wx.CENTER, 5)
        self.SetSizer(mainSizer)
    def onReload(self, event):
        """
        重载代码！
        """
        if self.testFrame:
            self.testFrame.Close()
        try:
            reload(testApp)
        except NameError:
            # Python 3 中不存在 reload。
            # Python 3.4+ 请使用 importlib.reload
            # Python 3.0 - 3.3 请使用 imp.reload
            import importlib
            importlib.reload(testApp)
        self.showApp()
        else:
            self.testFrame = None
    def onShowApp(self, event):
        """
        调用 showApp() 方法
        """
        self.showApp()
    def showApp(self):
        """
        显示我们想要动态编辑的应用程序
        """
        self.testFrame = testApp.TestFrame()
class ReloaderFrame(wx.Frame):
    """"""
    def __init__(self):
        """构造函数"""
        wx.Frame.__init__(self, None, title="重载器")
        panel = ReloaderPanel(self)
        self.Show()
if __name__ == "__main__":
    app = wx.App(False)
    frame = ReloaderFrame()
    app.MainLoop()
```

### 工作原理

这里我们导入了计划在脚本运行时编辑的模块。在本例中，该模块名为 `testApp`（文件名为 `testApp.py`）。接下来，我们添加了两个按钮：一个用于显示 `testApp` 的框架，另一个用于重载 `testApp` 代码并重新显示修改后的内容。是的，我们可能应该在这里添加一些异常处理，以防代码中出现拼写错误并尝试重载，但这部分留给读者作为练习。

现在，我们只需要创建一个非常简单的应用程序，对其进行更新，然后使用我们的重载应用程序进行重载。下面是一段非常简单的代码：

```python
# testApp.py
import wx
class TestPanel(wx.Panel):
    """"""
    def __init__(self, parent):
        """构造函数"""
        wx.Panel.__init__(self, parent)
class TestFrame(wx.Frame):
    """"""
    def __init__(self):
        """构造函数"""
        wx.Frame.__init__(self, None, title="测试程序")
        panel = TestPanel(self)
        self.Show()
if __name__ == "__main__":
    app = wx.App(False)
    frame = TestFrame()
    app.MainLoop()
```

现在你只需编辑第二个文件，然后与第一个文件一起重新加载即可看到变化。我建议在 `TestPanel` 类中添加一个按钮，保存文件，然后在另一个脚本中点击“重新加载”按钮来查看效果。

创建一个简单的重新加载器应用程序可以帮助你迭代代码，不过关于是否真的能比手动保存并重新运行代码节省时间，这一点尚有争议。但无论如何，这是一种使用 wxPython 并学习 Python 自身工作原理的有趣方式。此外，开发的一部分乐趣就在于寻找新颖有趣的编码方式。我认为你在编码时应该享受这个过程。

## 配方 19-2. 使用 Esky 更新应用程序

### 问题

从 2.9 版本开始，wxPython 项目在名为 `wx.lib.softwareupdate` 的新库中增加了更新应用程序的功能。该软件更新功能由一个使用 Esky 包的混入类提供。据我所知，这个混入类只支持提示式更新，不支持静默更新。

## 解决方案

如果你尚未安装 Esky，可以使用 pip 进行安装：
`pip install esky`

根据你所使用的平台，你还需要一个二进制构建包。例如，在 Windows 上你需要 `py2exe`，而在 Mac 上则需要 `py2app`。我们将创建一个简单的图片查看器应用程序，然后为其添加更新功能。本配方将使用 Windows 平台，但在 Mac 上的操作方式相同。你可以使用 pip 安装 `py2exe` 和 `py2app`。

你还需要创建一个类似如下的文件夹层级结构：
*   `/Releases`
*   `/image_viewer0.0.1`
*   `/image_viewer0.1.0`

现在我们只需创建软件的初始版本，并将其保存到 `image_viewer0.0.1` 文件夹中。

由于我们知道未来会为初始版本添加新功能，因此需要让初始应用程序具备自我更新的能力。让我们来看看软件的第一个版本。

```python
import os
import wx
from wx.lib.softwareupdate import SoftwareUpdate
class PhotoCtrl(wx.App, SoftwareUpdate):
    """
    图片查看器应用程序类
    """
    def __init__(self, redirect=False, filename=None):
        wx.App.__init__(self, redirect, filename)
        BASEURL = "http://127.0.0.1:8000"
        self.InitUpdates(BASEURL,
                         BASEURL + "/" + 'ChangeLog.txt')
        self.SetAppDisplayName('图片查看器')
        self.CheckForUpdate()
        self.frame = wx.Frame(None, title='图片控制')
        self.panel = wx.Panel(self.frame)
        self.PhotoMaxSize = 500
        self.createWidgets()
        self.frame.Show()
    def createWidgets(self):
        instructions = '浏览选择一张图片'
        img = wx.EmptyImage(240,240)
        self.imageCtrl = wx.StaticBitmap(self.panel, wx.ID_ANY,
                                         wx.BitmapFromImage(img))
        instructLbl = wx.StaticText(self.panel, label=instructions)
        self.photoTxt = wx.TextCtrl(self.panel, size=(200,-1))
        browseBtn = wx.Button(self.panel, label="浏览")
        browseBtn.Bind(wx.EVT_BUTTON, self.onBrowse)
        self.mainSizer = wx.BoxSizer(wx.VERTICAL)
        self.sizer = wx.BoxSizer(wx.HORIZONTAL)
        self.mainSizer.Add(wx.StaticLine(self.panel, wx.ID_ANY),
                           0, wx.ALL|wx.EXPAND, 5)
        self.mainSizer.Add(instructLbl, 0, wx.ALL, 5)
        self.mainSizer.Add(self.imageCtrl, 0, wx.ALL, 5)
        self.sizer.Add(self.photoTxt, 0, wx.ALL, 5)
        self.sizer.Add(browseBtn, 0, wx.ALL, 5)
        self.mainSizer.Add(self.sizer, 0, wx.ALL, 5)
        self.panel.SetSizer(self.mainSizer)
        self.mainSizer.Fit(self.frame)
        self.panel.Layout()
    def onBrowse(self, event):
        """
        浏览文件
        """
        wildcard = "JPEG 文件 (*.jpg)|*.jpg"
        dialog = wx.FileDialog(None, "选择文件",
                               wildcard=wildcard,
                               style=wx.OPEN)
        if dialog.ShowModal() == wx.ID_OK:
            self.photoTxt.SetValue(dialog.GetPath())
            dialog.Destroy()
            self.onView()
    def onView(self):
        """
        尝试加载并显示图片
        """
        filepath = self.photoTxt.GetValue()
        img = wx.Image(filepath, wx.BITMAP_TYPE_ANY)

        # 缩放图片，保持宽高比
        W = img.GetWidth()
        H = img.GetHeight()
        if W > H:
            NewW = self.PhotoMaxSize
            NewH = self.PhotoMaxSize * H / W
        else:
            NewH = self.PhotoMaxSize
            NewW = self.PhotoMaxSize * W / H
        img = img.Scale(NewW,NewH)
        self.imageCtrl.SetBitmap(wx.BitmapFromImage(img))
        self.panel.Refresh()
        self.mainSizer.Fit(self.frame)
if __name__ == '__main__':
    app = PhotoCtrl()
    app.MainLoop()
```

为了实现软件更新功能，我们需要从 `wx.lib.softwareupdate` 导入 `SoftwareUpdate` 类。接下来，我们需要创建一个同时继承 `wx.App` 和 `SoftwareUpdate` 的子类，因为 `SoftwareUpdate` 是一个混入类。然后在 `__init__` 构造函数中，我们需要调用 `InitUpdates`，传入一个自定义的 URL 以及该 URL 拼接上 `ChangeLog.txt` 的路径。我们设置应用程序的显示名称，最后调用 `CheckForUpdate`。就这么简单！现在只需将其打包成可执行文件即可。

你需要创建一个包含以下内容的 `setup.py` 脚本，并将其放置在初始版本脚本所在的同一目录下：

```python
import sys, os
from esky import bdist_esky
from setuptools import setup
import version

# Windows/py2exe 平台特定设置
if sys.platform == "win32":
    import py2exe
    FREEZER = 'py2exe'
    FREEZER_OPTIONS = dict(compressed = 0,
                           optimize = 0,
                           bundle_files = 3,
                           dll_excludes = ['MSVCP90.dll',
                                           'mswsock.dll',
                                           'powrprof.dll',
                                           'USP10.dll',],
                           )
    exeICON = 'mondrian.ico'

# Mac/py2app 平台特定设置
elif sys.platform == "darwin":
    import py2app
    FREEZER = 'py2app'
    FREEZER_OPTIONS = dict(argv_emulation = False,
                           iconfile = 'mondrian.icns',
                           )
    exeICON = None

# 通用设置
NAME = "wxImageViewer"
APP = [bdist_esky.Executable("image_viewer.py",
                             gui_only=True,
                             icon=exeICON,
                             )]
DATA_FILES = [ 'mondrian.ico' ]
ESKY_OPTIONS = dict( freezer_module     = FREEZER,
                     freezer_options    = FREEZER_OPTIONS,
                     enable_appdata_dir = True,
                     bundle_msvcrt      = True,
                     )

# 构建应用及 esky 包

setup( name       = NAME,
       scripts    = APP,
       version    = version.VERSION,
       data_files = DATA_FILES,
       options    = dict(bdist_esky=ESKY_OPTIONS),
       )
```

你还需要一个包含以下内容的 `version.py` 文件：

```python
VERSION='0.0.1'
```

现在你已经准备好实际创建可执行文件了。打开终端（Windows 上为 `cmd.exe`），导航到你放置这些文件的文件夹。我还在文件夹中放入了几个图标文件，你可以在本书的代码仓库中找到它们（[`https://github.com/driscollis/wxPython_recipes_book_code`](https://github.com/driscollis/wxPython_recipes_book_code)；更多详情请参见引言部分）。你需要这些文件，因为 `setup.py` 脚本期望能找到它们。好了，现在我们需要创建发行包。在终端中输入以下命令：

```bash
python setup.py bdist_esky
```

此命令假设 Python 已加入系统路径。如果没有，你需要添加路径，或者直接指定 Python 的完整路径。运行此命令后，你会看到大量输出。如果一切顺利，最终会生成两个新的子文件夹：`build` 和 `dist`。我们并不关心 `build` 文件夹。`dist` 文件夹中应该有一个文件，其名称类似于：

`wxImageViewer-0.0.1.win32.zip`

为简单起见，你应该创建一个 `downloads` 文件夹，将新的 zip 文件复制进去。接下来，我们只需对新版本执行相同的操作。我们将在下一节中讨论这一点。

## 工作原理

我们需要一个理由来更新代码。幸运的是，你的客户喜欢新功能。我们的第一个应用除了打开一个“浏览”按钮来查找照片之外，实际上并不能做其他事情。让我们为应用添加几个功能：
*   我们将添加“上一张”和“下一张”按钮，以便在文件夹中的照片之间切换
*   我们还将为应用添加“幻灯片放映”功能

由于这是一个新版本，请创建一个与第一个脚本同名的 Python 脚本，并将其保存到你之前创建的 `image_viewer0.1.0` 文件夹中。为了简单起见，你可以直接将以下代码复制到新脚本中。或者，你也可以复制原始脚本，并在阅读本代码时逐步更新它。这由你自己决定。以下代码片段相当长，因此我会将其稍微拆分，以便于理解。

```python
import glob
import os
import wx
from wx.lib.pubsub import Publisher
from wx.lib.softwareupdate import SoftwareUpdate

class ViewerPanel(wx.Panel):
    """"""
    def __init__(self, parent):
        """Constructor"""
        wx.Panel.__init__(self, parent)
        width, height = wx.DisplaySize()
        self.picPaths = []
        self.currentPicture = 0
        self.totalPictures = 0
        self.photoMaxSize = height - 200
        Publisher().subscribe(self.updateImages, ("update images"))
        self.slideTimer = wx.Timer(None)
        self.slideTimer.Bind(wx.EVT_TIMER, self.update)
        self.layout()

    def layout(self):
        """
        Layout the widgets on the panel
        """
        self.mainSizer = wx.BoxSizer(wx.VERTICAL)
        btnSizer = wx.BoxSizer(wx.HORIZONTAL)
        img = wx.EmptyImage(self.photoMaxSize,self.photoMaxSize)
        self.imageCtrl = wx.StaticBitmap(self, wx.ID_ANY,
                                         wx.BitmapFromImage(img))
        self.mainSizer.Add(self.imageCtrl, 0, wx.ALL|wx.CENTER, 5)
        self.imageLabel = wx.StaticText(self, label="")
        self.mainSizer.Add(self.imageLabel, 0, wx.ALL|wx.CENTER, 5)
        btnData = [("Previous", btnSizer, self.onPrevious),
                   ("Slide Show", btnSizer, self.onSlideShow),
                   ("Next", btnSizer, self.onNext)]
        for data in btnData:
            label, sizer, handler = data
            self.btnBuilder(label, sizer, handler)
        self.mainSizer.Add(btnSizer, 0, wx.CENTER)
        self.SetSizer(self.mainSizer)

    def btnBuilder(self, label, sizer, handler):
        """
        Builds a button, binds it to an event handler and adds it to a sizer
        """
        btn = wx.Button(self, label=label)
        btn.Bind(wx.EVT_BUTTON, handler)
        sizer.Add(btn, 0, wx.ALL|wx.CENTER, 5)

    def loadImage(self, image):
        """
        Load the image into the application for display
        """
        image_name = os.path.basename(image)
        img = wx.Image(image, wx.BITMAP_TYPE_ANY)
        # scale the image, preserving the aspect ratio
        W = img.GetWidth()
        H = img.GetHeight()
        if W > H:
            NewW = self.photoMaxSize
            NewH = self.photoMaxSize * H / W
        else:
            NewH = self.photoMaxSize
            NewW = self.photoMaxSize * W / H
        img = img.Scale(NewW,NewH)
        self.imageCtrl.SetBitmap(wx.BitmapFromImage(img))
        self.imageLabel.SetLabel(image_name)
        self.Refresh()
        Publisher().sendMessage("resize", "")

    def nextPicture(self):
        """
        Loads the next picture in the directory
        """
        if self.currentPicture == self.totalPictures-1:
            self.currentPicture = 0
        else:
            self.currentPicture += 1
        self.loadImage(self.picPaths[self.currentPicture])

    def previousPicture(self):
        """
        Displays the previous picture in the directory
        """
        if self.currentPicture == 0:
            self.currentPicture = self.totalPictures - 1
        else:
            self.currentPicture -= 1
        self.loadImage(self.picPaths[self.currentPicture])

    def update(self, event):
        """
        Called when the slideTimer's timer event fires. Loads the next
        picture from the folder by calling th nextPicture method
        """
        self.nextPicture()

    def updateImages(self, msg):
        """
        Updates the picPaths list to contain the current folder's images
        """
        self.picPaths = msg.data
        self.totalPictures = len(self.picPaths)
        self.loadImage(self.picPaths[0])

    def onNext(self, event):
        """
        Calls the nextPicture method
        """
        self.nextPicture()

    def onPrevious(self, event):
        """
        Calls the previousPicture method
        """
        self.previousPicture()

    def onSlideShow(self, event):
        """
        Starts and stops the slideshow
        """
        btn = event.GetEventObject()
        label = btn.GetLabel()
        if label == "Slide Show":
            self.slideTimer.Start(3000)
            btn.SetLabel("Stop")
        else:
            self.slideTimer.Stop()
            btn.SetLabel("Slide Show")
```

你首先可能会注意到，我们将应用分解为一系列类。现在我们有了一个 `ViewerPanel`，它包含了所有主要控件。你可以看到，我们现在有了一些用于在充满图像的目录中导航的按钮。我们还有一个幻灯片放映功能，它会每三秒自动切换到文件夹中的下一张图像。

```python
class ViewerFrame(wx.Frame):
    """"""
    def __init__(self):
        """Constructor"""
        wx.Frame.__init__(self, None, title="Image Viewer")
        panel = ViewerPanel(self)
        self.folderPath = ""
        Publisher().subscribe(self.resizeFrame, ("resize"))
        self.initToolbar()
        self.sizer = wx.BoxSizer(wx.VERTICAL)
        self.sizer.Add(panel, 1, wx.EXPAND)
        self.SetSizer(self.sizer)
        self.Show()
        self.sizer.Fit(self)
        self.Center()

    def initToolbar(self):
        """
        Initialize the toolbar
        """
        self.toolbar = self.CreateToolBar()
        self.toolbar.SetToolBitmapSize((16,16))
        open_ico = wx.ArtProvider.GetBitmap(
            wx.ART_FILE_OPEN, wx.ART_TOOLBAR, (16,16))
        openTool = self.toolbar.AddSimpleTool(wx.ID_ANY, open_ico,
                                              "Open", "Open an Image Directory")
        self.Bind(wx.EVT_MENU, self.onOpenDirectory, openTool)
        self.toolbar.Realize()

    def onOpenDirectory(self, event):
        """
        Opens a DirDialog to allow the user to open a folder with pictures
        """
        dlg = wx.DirDialog(self, "Choose a directory",
                           style=wx.DD_DEFAULT_STYLE)
        if dlg.ShowModal() == wx.ID_OK:
            self.folderPath = dlg.GetPath()
            print self.folderPath
            picPaths = glob.glob(self.folderPath + "\\*.jpg")
            print picPaths
            Publisher().sendMessage("update images", picPaths)

    def resizeFrame(self, msg):
        """"""
        self.sizer.Fit(self)
```

这里我们创建了一个 `wx.Frame` 的子类。我们添加了一个简单的工具栏，允许用户打开一个图像文件夹。它还创建了我们的面板实例。除此之外，这个类实际上并没有做太多事情。不过，它确实可以轻松添加其他功能，例如状态栏或菜单。

```python
class ImageApp(wx.App, SoftwareUpdate):
    """"""
    def __init__(self):
        """Constructor"""
        BASEURL = "http://127.0.0.1:8000"
        self.InitUpdates(BASEURL,
                         BASEURL + 'ChangeLog.txt')
        self.CheckForUpdate()
        frame = ViewerFrame()
        self.SetTopWindow(frame)
        self.SetAppDisplayName('Image Viewer')
        return True

if __name__ == "__main__":
    app = ImageApp()
    app.MainLoop()
```

最后一节课中，我们将 `SoftwareUpdate` 混入类与 `wx.App` 结合使用。同时，它还会实例化框架类。这也是一个相当直接的类，因此我不再赘述。

现在我们需要看看这个版本的 `setup.py`，因为它有些不同。

```python
import sys, os
from esky import bdist_esky
from setuptools import setup
import version
```

# 针对 Windows/py2exe 的平台特定设置

```python
if sys.platform == "win32":
    import py2exe
    includes = ["wx.lib.pubsub.*",
                "wx.lib.pubsub.core.*",
                "wx.lib.pubsub.core.kwargs.*"]
    FREEZER = 'py2exe'
    FREEZER_OPTIONS = dict(compressed = 0,
                           optimize = 0,
                           bundle_files = 3,
                           dll_excludes = ['MSVCP90.dll',
                                           'mswsock.dll',
                                           'powrprof.dll',
                                           'USP10.dll',],
                           includes = includes
                           )
    exeICON = 'mondrian.ico'
```

# 针对 Mac/py2app 的平台特定设置

```python
elif sys.platform == "darwin":
    import py2app
    FREEZER = 'py2app'
    FREEZER_OPTIONS = dict(argv_emulation = False,
                           iconfile = 'mondrian.icns',
                           )
    exeICON = None
```

# 通用设置

```python
NAME = "wxImageViewer"
APP = [bdist_esky.Executable("image_viewer.py",
                             gui_only=True,
                             icon=exeICON,
                             )]
DATA_FILES = [ 'mondrian.ico' ]
ESKY_OPTIONS = dict( freezer_module     = FREEZER,
                     freezer_options    = FREEZER_OPTIONS,
                     enable_appdata_dir = True,
                     bundle_msvcrt      = True,
                     )
```

# 构建应用和 esky 包

```python
setup( name       = NAME,
       scripts    = APP,
       version    = version.VERSION,
       data_files = DATA_FILES,
       options    = dict(bdist_esky=ESKY_OPTIONS)
       )
```

第二个脚本使用了 `wxPython` 的 `pubsub`。然而，`py2exe` 不会自动识别这一点，因此你必须明确告知它抓取 `PubSub` 部分。你可以在脚本顶部附近的 `includes` 部分完成此操作。

别忘了确保你的 `version.py` 文件中的发布版本号高于原始版本，否则我们将无法进行更新。以下是我在文件中设置的内容。

```python
VERSION='0.0.2'
```

现在，像之前一样执行命令行魔法，只不过这次要在你更新后的发布目录中进行。

```bash
python setup.py bdist_esky
```

将生成的 `zip` 文件复制到你的下载文件夹。现在，我们只需要在你的计算机本地主机上提供这些文件。为此，请通过命令行进入你的下载文件夹，并运行以下命令：

```bash
python -m SimpleHTTPServer
```

`Python` 现在将运行一个小型 `HTTP` 服务器来提供这些文件。如果你在浏览器中访问 `http://127.0.0.1:8000`，你将亲眼看到它。现在，我们准备开始升级过程！

此时，我们准备尝试将初始程序更新到最新版本！请确保在你的机器上解压了第一个版本的图像查看器。然后运行名为 `image_viewer.exe` 的文件。如果一切顺利，你将看到图 19-2 所示的界面。

![A459092_1_En_19_Fig2_HTML.jpg](img/A459092_1_En_19_Fig2_HTML.jpg)

图 19-2 你的应用程序提示有更新

继续应用更新，然后系统会要求你重启应用程序（见图 19-3）。

![A459092_1_En_19_Fig3_HTML.jpg](img/A459092_1_En_19_Fig3_HTML.jpg)

图 19-3 更新后，你的应用程序提示需要重启

它应该会重启，然后你将看到新的图像查看器界面。我注意到，当我关闭应用程序时，收到一个错误，结果发现是一个弃用警告。你可以忽略它，或者如果你想做点什么，可以导入 `warnings` 模块并抑制该警告。

至此，你已经准备好迎接大显身手的时刻。你也可以使用 `AutoCheckForUpdate` 代替 `CheckForUpdate`，并传入检查间隔的天数，这样你就不必每次打开应用程序时都去联系服务器。或者，你可能只想将 `CheckForUpdate` 函数放入用户触发的事件处理程序中。很多应用程序都是这样做的，用户需要进入菜单系统并点击“检查更新”菜单项。发挥你的想象力，开始动手吧！还有一个名为 `goodasnew` 的项目，似乎是 `Esky` 的竞争对手，你可能也想了解一下。它目前还没有集成到 `wxPython` 中，但无论如何，它可能是一个可行的选择。

最后，如果你想看另一个例子，请查看 `wxPython 2.9` 版本的 `Docs and Demos` 包。在那里，你会找到一个 `samples` 文件夹，里面有一个 `doodle` 文件夹。其中包含了另一个软件更新的示例。祝你好运！

## 配方 19-3：如何创建登录对话框

### 问题

我使用 `wxPython` 已经有一段时间了，我发现某些问题会相当频繁地出现。其中一个常见问题是如何在加载应用程序其余部分之前向用户询问其凭据。有几种方法可以解决这个问题，但我将重点介绍两种简单的解决方案，因为我相信它们可以作为更复杂解决方案的基础。

基本上，我们希望用户看到一个登录对话框，他们必须在此输入用户名和密码。如果输入正确，程序将继续加载，他们将看到主界面。这在网站上很常见，一个典型的用例是网络邮件客户端。桌面应用程序不常包含此功能，尽管你会在 `Stamps.com` 的应用程序和一些执法软件中看到它。在本配方中，我们将创建一个如图 19-4 所示的对话框。

![A459092_1_En_19_Fig4_HTML.jpg](img/A459092_1_En_19_Fig4_HTML.jpg)

图 19-4 一个示例登录对话框

### 解决方案

我们将看到的第一个解决方案使用了 `wxPython` 内置版本的 `pubsub`。让我们看一个例子。

```python
import wx
from wx.lib.pubsub import pub

class LoginDialog(wx.Dialog):
    """
    定义登录对话框的类
    """
    def __init__(self):
        """构造函数"""
        wx.Dialog.__init__(self, None, title="登录")

        # 用户信息
        user_sizer = wx.BoxSizer(wx.HORIZONTAL)
        user_lbl = wx.StaticText(self, label="用户名:")
        user_sizer.Add(user_lbl, 0, wx.ALL|wx.CENTER, 5)
        self.user = wx.TextCtrl(self)
        user_sizer.Add(self.user, 0, wx.ALL, 5)

        # 密码信息
        p_sizer = wx.BoxSizer(wx.HORIZONTAL)
        p_lbl = wx.StaticText(self, label="密码:")
        p_sizer.Add(p_lbl, 0, wx.ALL|wx.CENTER, 5)
        self.password = wx.TextCtrl(self, style=wx.TE_PASSWORD|wx.TE_PROCESS_ENTER)
        p_sizer.Add(self.password, 0, wx.ALL, 5)

        main_sizer = wx.BoxSizer(wx.VERTICAL)
        main_sizer.Add(user_sizer, 0, wx.ALL, 5)
        main_sizer.Add(p_sizer, 0, wx.ALL, 5)
        btn = wx.Button(self, label="登录")
        btn.Bind(wx.EVT_BUTTON, self.onLogin)
        main_sizer.Add(btn, 0, wx.ALL|wx.CENTER, 5)
        self.SetSizer(main_sizer)

    def onLogin(self, event):
        """
        检查凭据并登录
        """
        stupid_password = "pa$$w0rd!"
        user_password = self.password.GetValue()
        if user_password == stupid_password:
            print("您已成功登录！")
            pub.sendMessage("frameListener", message="show")
            self.Destroy()
        else:
            print("用户名或密码错误！")

class MyPanel(wx.Panel):
    """"""
    def __init__(self, parent):
        """构造函数"""
        wx.Panel.__init__(self, parent)

class MainFrame(wx.Frame):
    """"""
    def __init__(self):
        """构造函数"""
        wx.Frame.__init__(self, None, title="主应用")
        panel = MyPanel(self)
        pub.subscribe(self.myListener, "frameListener")

        # 要求用户登录
        dlg = LoginDialog()
        dlg.ShowModal()

    def myListener(self, message, arg2=None):
        """
        显示框架
        """
        self.Show()

if __name__ == "__main__":
    app = wx.App(False)
    frame = MainFrame()
    app.MainLoop()
```

这段代码的大部分内容由我们称之为 `LoginDialog` 的 `wx.Dialog` 子类构成。你会注意到，我们将密码文本控件设置为使用 `wx.TE_PASSWORD` 样式，这将隐藏用户在该控件中输入的字符。事件处理程序才是真正发挥作用的地方。在这里，我们定义了一个简单的密码，用于与用户输入的密码进行比较。在实际应用中，你可能会对输入的密码进行哈希处理，然后与数据库中存储的哈希值进行比较。或者，你也可以将凭据发送到认证服务器，由它来判断用户的凭据是否合法。出于演示目的，我们选择了简单的方法，只检查密码。你会注意到，我们完全忽略了用户在用户名字段中输入的内容。这并不符合实际情况，但同样，这只是一个示例。

无论如何，如果用户输入了正确的密码，事件处理程序会通过 `pubsub` 向我们的 `MainFrame` 对象发送一条消息，告知它完成加载，然后销毁对话框。

### 使用实例变量

还有其他方法可以通知主框架继续执行，例如在对话框类中使用一个我们可以检查的标志。以下是一个实现，它通过使用实例变量作为标志来演示后一种方法：

```python
import wx

class LoginDialog(wx.Dialog):
    """
    定义登录对话框的类
    """
    def __init__(self):
        """构造函数"""
        wx.Dialog.__init__(self, None, title="登录")
        self.logged_in = False

        # 用户信息
        user_sizer = wx.BoxSizer(wx.HORIZONTAL)
        user_lbl = wx.StaticText(self, label="用户名:")
        user_sizer.Add(user_lbl, 0, wx.ALL|wx.CENTER, 5)
        self.user = wx.TextCtrl(self)
        user_sizer.Add(self.user, 0, wx.ALL, 5)

        # 密码信息
        p_sizer = wx.BoxSizer(wx.HORIZONTAL)
        p_lbl = wx.StaticText(self, label="密码:")
        p_sizer.Add(p_lbl, 0, wx.ALL|wx.CENTER, 5)
        self.password = wx.TextCtrl(self, style=wx.TE_PASSWORD|wx.TE_PROCESS_ENTER)
        self.password.Bind(wx.EVT_TEXT_ENTER, self.onLogin)
        p_sizer.Add(self.password, 0, wx.ALL, 5)

        main_sizer = wx.BoxSizer(wx.VERTICAL)
        main_sizer.Add(user_sizer, 0, wx.ALL, 5)
        main_sizer.Add(p_sizer, 0, wx.ALL, 5)
        btn = wx.Button(self, label="登录")
        btn.Bind(wx.EVT_BUTTON, self.onLogin)
        main_sizer.Add(btn, 0, wx.ALL|wx.CENTER, 5)
        self.SetSizer(main_sizer)

    def onLogin(self, event):
        """
        检查凭据并登录
        """
        stupid_password = "pa$$w0rd!"
        user_password = self.password.GetValue()
        if user_password == stupid_password:
            print("您现在已登录！")
            self.logged_in = True
            self.Close()
        else:
            print("用户名或密码错误！")

class MyPanel(wx.Panel):
    """"""
    def __init__(self, parent):
        """构造函数"""
        wx.Panel.__init__(self, parent)

class MainFrame(wx.Frame):
    """"""
    def __init__(self):
        """构造函数"""
        wx.Frame.__init__(self, None, title="主应用")
        panel = MyPanel(self)

        # 要求用户登录
        dlg = LoginDialog()
        dlg.ShowModal()
        authenticated = dlg.logged_in
        dlg.Destroy()
        if not authenticated:
            self.Close()
        self.Show()

if __name__ == "__main__":
    app = wx.App(False)
    frame = MainFrame()
    app.MainLoop()
```

在这个例子中，我们在对话框子类中添加了一个名为 `self.logged_in` 的标志。如果用户输入了正确的密码，我们就让对话框关闭。这会使 `wxPython` 将控制权交还给 `MainFrame` 类，我们在该类中检查该变量以确定用户是否已登录。如果用户未登录，我们就关闭应用程序。否则，我们加载应用程序。

我们还可以添加一些增强功能，例如将焦点设置到第一个文本控件，或者添加一个“取消”按钮。我相信你自己还能想到其他一些功能。不过总的来说，这应该能让你入门了。