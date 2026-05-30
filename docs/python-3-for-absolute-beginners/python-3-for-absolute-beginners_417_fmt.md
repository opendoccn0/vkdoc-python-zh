# 从列表视图中获取选择

```python
self.choice = self.treeview1.get_selection()

self.choice.set_mode(gtk.SELECTION_SINGLE)

self.model, self.row_reference = self.choice.get_selected()

self.choice = self.liststore.get_value(self.row_reference, 0)
```