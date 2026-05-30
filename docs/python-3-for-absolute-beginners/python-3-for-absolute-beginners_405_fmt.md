# 编辑菜单

`self.edit = gtk.MenuItem(label="_ 编辑", use_underline=True) self.edit_menu = gtk.Menu()`

`self.copy = gtk.ImageMenuItem(stock_id="gtk-copy")`

`self.copy.connect("activate", self.on_copy)`

`self.edit_menu.append(self.copy)`

`self.copy.show()`

`self.edit.set_submenu(self.edit_menu)`

`self.edit_menu.show()`