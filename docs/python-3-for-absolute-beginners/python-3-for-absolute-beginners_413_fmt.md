# 创建退出按钮

`self.button2 = gtk.Button("退出")`

`self.button2.connect("clicked", self.delete_event, "退出按钮")`
`self.vbox1.pack_start(self.button2, False, False, 0)`

`self.button2.show()`

下载于 WoweBook.Com

第 12 章 ■ 简单的窗口应用程序

`self.vbox1.show()`

`self.window.show()`

```python
def create_treelist(self):
    """create_treelist

    创建选项列表

    """
```