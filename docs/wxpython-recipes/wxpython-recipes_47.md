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

```
import sys, os
from esky import bdist_esky
from setuptools import setup
import version

