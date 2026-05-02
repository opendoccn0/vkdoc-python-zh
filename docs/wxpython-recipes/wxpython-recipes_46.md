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

## 配方 19-2\. 使用 Esky 更新应用程序

### 问题

从 2.9 版本开始，wxPython 项目在名为 `wx.lib.softwareupdate` 的新库中增加了更新应用程序的功能。该软件更新功能由一个使用 Esky 包的混入类提供。据我所知，这个混入类只支持提示式更新，不支持静默更新。

### 解决方案

如果你尚未安装 Esky，可以使用 pip 进行安装：

pip install esky

根据你所使用的平台，你还需要一个二进制构建包。例如，在 Windows 上你需要 `py2exe`，而在 Mac 上则需要 `py2app`。我们将创建一个简单的图片查看器应用程序，然后为其添加更新功能。本配方将使用 Windows 平台，但在 Mac 上的操作方式相同。你可以使用 pip 安装 `py2exe` 和 `py2app`。

你还需要创建一个类似如下的文件夹层级结构：

*   /Releases
*   /image_viewer0.0.1
*   /image_viewer0.1.0

现在我们只需创建软件的初始版本，并将其保存到 `image_viewer0.0.1` 文件夹中。

由于我们知道未来会为初始版本添加新功能，因此需要让初始应用程序具备自我更新的能力。让我们来看看软件的第一个版本。

```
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

