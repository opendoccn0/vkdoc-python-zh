# 3. 特殊效果

## 配方 3-1\. 重置背景颜色

### 问题

有时，你需要更改 wxPython GUI 工具包中 `Panel` 控件或其他控件的背景颜色。更改背景颜色对于突出显示错误或区分应用程序中的不同状态非常有用。但不太明显的是，如何将颜色改回去。当我最初研究如何重置 `Panel` 的背景颜色时，我以为以下代码会很好用：

```
color = wx.SystemSettings.GetColour(wx.SYS_COLOUR_BACKGROUND)
panel.SetBackgroundColour(color)
```

不幸的是，这并非在所有情况下都有效。相反，wxPython 的创始人 Robin Dunn 建议我改用 `wx.NullColor`。据 Dunn 先生解释，原因是 `wx.NullColor` 会告诉 wx 该控件没有设置特定颜色，因此它将使用平台默认的颜色，这可能由当前主题控制，甚至可能根本不是纯色。这与使用系统设置颜色略有不同，因为使用系统设置颜色时，wx 会认为已经设置了自定义颜色，并且它不会关心这个颜色是否恰好与系统颜色相同。

### 解决方案

让我们利用这些信息编写一个简单的脚本，演示如何更改 `Panel` 对象的背景颜色，然后将其重置为普通的灰色。为了更全面，我们还会更改 `TextCtrl` 的背景颜色并将其重置。

```
import wx
class MyForm(wx.Frame):
def __init__(self):
wx.Frame.__init__(self, None, wx.ID_ANY,
"背景重置教程")
```


