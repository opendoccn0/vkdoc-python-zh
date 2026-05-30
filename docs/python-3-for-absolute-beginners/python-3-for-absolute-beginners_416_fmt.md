# 为清晰起见，此处省略

`return`

`get_selection()` 方法捕获选项列表中的选择，并显示我想要的系统信息；它由 `on_treeview1_cursor_changed()` 调用。选择本身通过 `treeview1.get_selection()` 获取。然后将此选择放入一个命令字符串中，该字符串使用 `eval()` 进行评估。最后，输出被准备发送到 `textbuffer`，方式与之前大致相同。

```python
def get_selection(self):
    """get_selection

    根据选择创建适当的文本

    """
```