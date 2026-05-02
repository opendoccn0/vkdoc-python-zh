# 在此处重定向文本
sys.stdout = log
def onButton(self, event):
print("你按下了按钮！")
if __name__ == "__main__":
app = wx.App(False)
frame = MyForm().Show()
app.MainLoop()
```

请注意，上述代码不再引用 RedirectText 类，因为我们不再需要它。我很确定，如果你想使用线程，这样做将不是线程安全的。你需要像之前提到的那样，以类似的方式重写 TextCtrl 的 write 方法，以确保其安全性。特别感谢我博客（[`www.blog.pythonlibrary.org/`](http://www.blog.pythonlibrary.org/)）的一位读者 carandraug 向我指出了这一点。

这段代码在 wxPython 4 中无法工作，因为 `wx.TextCtrl` 不再有 `write()` 方法。因此，让我们编写一个适用于 Phoenix 的版本！

```

