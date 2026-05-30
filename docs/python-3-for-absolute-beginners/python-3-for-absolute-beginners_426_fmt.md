# 创建另存为对话框并指定要打开进行写入的文件

```python
dialog = gtk.FileChooserDialog(
    title='将多媒体信息保存到文件',
    action=gtk.FILE_CHOOSER_ACTION_SAVE,
    buttons=(
        gtk.STOCK_CANCEL,
        gtk.RESPONSE_CANCEL,
        gtk.STOCK_OPEN,
        gtk.RESPONSE_OK
    )
)

dialog.set_current_name('aadebug.txt')
response = dialog.run()
outfile_name = dialog.get_filename()

print "响应: " + str(response)
print "输出文件: " + str(outfile_name)

if response == gtk.RESPONSE_OK:
```