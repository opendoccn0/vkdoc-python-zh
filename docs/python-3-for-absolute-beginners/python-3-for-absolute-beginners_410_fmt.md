# 创建选项列表面板

`self.scrolledwindow1 = gtk.ScrolledWindow()`

`self.scrolledwindow1.set_policy(gtk.POLICY_AUTOMATIC, gtk.POLICY_AUTOMATIC)`

`self.treeview1 = gtk.TreeView()`

`self.treeview1.connect("cursor-changed", self.on_treeview1_cursor_changed)`

`self.scrolledwindow1.add_with_viewport(self.treeview1)`

`self.treeview1.show()`

`self.scrolledwindow1.show()`

`self.hbox1.pack_start(self.scrolledwindow1, True, True, 0)`