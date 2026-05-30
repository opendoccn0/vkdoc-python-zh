# 文件菜单

`self.file = gtk.MenuItem(label="_ 文件", use_underline=True) self.file_menu = gtk.Menu()`

`self.save_as = gtk.ImageMenuItem(stock_id="gtk-save") self.save_as.connect("activate", self.on_save_as)`

`self.file_menu.append(self.save_as)`

`self.save_as.show()`

`self.quit = gtk.ImageMenuItem(stock_id="gtk-quit")`

`self.quit.connect("activate", self.on_quit)`

`self.file_menu.append(self.quit)`

`self.quit.show()`

`self.file.set_submenu(self.file_menu)`

`self.file_menu.show()`