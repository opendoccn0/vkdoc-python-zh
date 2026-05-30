# 在下方打印适当的文本

```python
text = " " + self.choice + ": \n\n" + commands.getoutput(command) self.textbuffer.insert_at_cursor(text)

iter0 = self.textbuffer.get_iter_at_line(0)

iter1 = self.textbuffer.get_iter_at_line(1)

self.textbuffer.apply_tag(self.headline,iter0,iter1)

self.textview1.set_buffer(self.textbuffer)

return
```

菜单项“文件 ➤ 保存”连接到 `on_save_as()` 方法，该方法旨在创建一个“另存为”对话框，以指定要打开进行写入的文件。幸运的是，`Gtk` 提供了一个方便的 `gtk.FileChooserDialog()` 方法来执行此功能；该对话框使用 `get_filename()` 方法获取文件名。运行对话框还会返回一个需要处理的响应。如果对话框收到用户的“确定”信号，它会为每个标题获取 Bash 命令的输出，并将其写入一个文本文件，完成后在 GUI 中显示一条有用的消息。如果对话框收到“取消”信号，则不执行任何操作。无论哪种情况，都会调用 `dialog.destroy()` 来销毁现在多余的窗口。

```python
def on_save_as(self, widget):

    """保存

    打开一个对话框，询问您要将信息保存为纯文本文件的位置。

    """

    print "正在导出 aadebug 信息"
```