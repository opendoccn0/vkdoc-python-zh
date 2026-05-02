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

