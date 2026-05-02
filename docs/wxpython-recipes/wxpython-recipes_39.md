# 添加面板以确保在所有平台上显示正确
panel = wx.Panel(self, wx.ID_ANY)
style = wx.TE_MULTILINE|wx.TE_READONLY|wx.HSCROLL
log = MyCustomTextCtrl(panel, wx.ID_ANY, size=(300,100),
style=style)
btn = wx.Button(panel, wx.ID_ANY, '按我！')
self.Bind(wx.EVT_BUTTON, self.onButton, btn)

