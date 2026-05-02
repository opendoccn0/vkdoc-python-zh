# wxPython 4
import sys
import wx
class MyCustomTextCtrl(wx.TextCtrl):
def __init__(self, *args, **kwargs):
"""
初始化文本控件
"""
wx.TextCtrl.__init__(self, *args, **kwargs)
def write(self, text):
self.WriteText(text)
class MyForm(wx.Frame):
def __init__(self):
wx.Frame.__init__(self, None,
title="wxPython 重定向教程")

