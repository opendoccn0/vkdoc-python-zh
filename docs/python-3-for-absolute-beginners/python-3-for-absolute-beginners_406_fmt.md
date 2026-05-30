# 帮助菜单

`self.help = gtk.MenuItem(label="_ 帮助", use_underline=True) self.help_menu = gtk.Menu()`

`self.about = gtk.ImageMenuItem(stock_id="gtk-about") self.about.connect("activate", self.on_about)`

`self.help_menu.append(self.about)`

`self.about.show()`

`self.hhelp = gtk.ImageMenuItem(stock_id="gtk-help") self.hhelp.connect("activate", self.on_help)`

`self.help_menu.append(self.hhelp)`

`self.hhelp.show()`

`self.help.set_submenu(self.help_menu)`

`self.help_menu.show()`