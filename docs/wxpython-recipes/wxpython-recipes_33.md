# 在此处重定向文本
redir = RedirectText(log)
sys.stdout = redir
def onButton(self, event):
print("你按下了按钮！")
if __name__ == "__main__":
app = wx.App(False)
frame = MyForm().Show()
app.MainLoop()
```

### 工作原理

在上述代码中，我创建了一个只读的多行文本控件和一个按钮，按钮的唯一用途是将一些文本输出到 stdout。我将它们添加到一个 BoxSizer 中，以防止控件相互堆叠，并更好地处理框架的尺寸调整。接着，我通过将文本控件的实例传递给 RedirectText 类来实例化它。最后，我将 stdout 设置为 RedirectText 实例 redir（即 `sys.stdout=redir`）。

如果你还想重定向 stderr，只需在 `sys.stdout=redir` 的下一行添加 `sys.stderr=redir` 即可。

这个示例还可以进行改进，例如对来自 stdout 和 stderr 的消息进行颜色编码（或添加前缀），但我将把这个作为练习留给读者。

### 解决方案——非线程安全方法

如果你不需要担心线程向 TextCtrl 写入内容，那么你可以简化代码，因为 TextCtrl 有自己的 write 方法。这意味着你不需要一个遵循 TextCtrl 写入 API 的类。然而，这有一定的局限性，因为 write 方法不再被封装在 wxPython 的线程安全方法 `wx.CallAfter` 中。让我们深入探讨一下代码。

```

