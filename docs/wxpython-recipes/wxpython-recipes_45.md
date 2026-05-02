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

```



