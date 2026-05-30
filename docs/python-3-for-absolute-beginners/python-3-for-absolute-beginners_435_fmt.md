# 在下方打印适当文本

```python
text = """正在保存信息...

保存至文件：

%s""" % (outfile_name,)

self.textbuffer.insert_at_cursor(text)

iter0 = self.textbuffer.get_iter_at_line(0)

iter1 = self.textbuffer.get_iter_at_line(1)

self.textbuffer.apply_tag(self.headline,iter0,iter1)

self.textview1.set_buffer(self.textbuffer)

elif response == gtk.RESPONSE_CANCEL:

print "取消另存为"

dialog.destroy()

return
```

`on_quit()` 的代码很简单。由于我已经定义了一个 `delete_event()` 方法，因此文件 ➤ 退出菜单项也可以使用该方法。

```python
def on_quit(self, widget):

    """退出应用程序"""

    self.delete_event("退出", "退出")

    return
```

编辑 ➤ 复制同样只需一行代码。`textbuffer` 有一个内置方法，可以将内容传输到剪贴板，其名称很直观：`textbuffer.copy_clipboard(self.clipboard)`。

下载于 WoweBook.Com

第 12 章 ■ 简单窗口应用程序

```python
def on_copy(self, widget):

    """复制

    将选中的信息复制到剪贴板

    """

    self.textbuffer.copy_clipboard(self.clipboard)

    return
```

Gtk 为“关于”对话框提供了另一个预制的对话框，因此我可以使用它来填充 `on_about()` 存根。对于帮助页面，我采用了不同的方法。`os.system()` 方法可以相当直接地启动外部应用程序；它只需将命令行作为参数传入。在费尽周折将控件打包到盒子中之后，让它们发挥作用反而变得容易得多。

```python
def on_about(self, widget, *args):

    """关于对话框

    顾名思义

    """

    print "关于 Gtk Info"

    logo = self.icon

    dialog = gtk.AboutDialog()

    dialog.set_name('Gtk Info')

    dialog.set_version(str(__version__))

    dialog.set_authors([__maintainer__])

    dialog.set_documenters([__maintainer__])

    dialog.set_logo(logo)

    comment = '用于显示系统信息的图形界面'

    dialog.set_comments(comment)

    response = dialog.run()

    if response == -6:

        dialog.destroy()

        return

def on_help(self, widget, *args):

    """帮助

    在网页浏览器中启动帮助页面。

    """

    os.system('/usr/bin/sensible-browser index.html')

    return
```

当做出新的选择时，会调用 `on_treeview1_cursor_changed()` 方法，它会调用你之前见过的 `get_selection()` 方法。当点击“退出”菜单选项时，会调用 `delete_event()` 方法。

```python
def on_treeview1_cursor_changed(self, widget, *args):

    """选项面板

    下载于 WoweBook.Com

    第 12 章 ■ 简单窗口应用程序

    获取被点击的图标

    并显示相关信息

    """

    self.get_selection()

def delete_event(self, widget, event, data=None):

    """退出应用程序"""

    gtk.main_quit()

    print "你调用了", event, "：再见！"

    return False
```

最后，我们启动应用程序。

```python
def main():

    gtk.main()

if __name__ == "__main__":

    application = GtkInfo()

    main()
```

## 使用 Glade 和 tepache 构建界面

只有特定类型的程序员会觉得从头构建 GUI 令人兴奋，而且图形界面应该在图形界面中制作这一想法也有其逻辑性。如果你使用的是 Linux，你可以使用 `Glade` 创建 GUI，并使用名为 `tepache` 的实用程序从中生成 Python 框架。然后，你只需填写空白部分，例如菜单名称和错误消息。

```bash
$ tepache guixample.glade

已写入文件 guixample.py
```

上面的代码片段将生成一页类似下面的代码，以及一个名为 `SimpleGladeApp.py` 的文件。`.py` 文件根据相应的 `.glade` 文件中的指令构建 GUI。

```python
#!/usr/bin/env python
```