# 为文件菜单创建动作

`open_act = QAction('打开...', self)`

`open_act.setShortcut('Ctrl+O')`

`open_act.triggered.connect(self.openImageFile)`

`save_act = QAction('保存...', self)`

`save_act.setShortcut('Ctrl+S')`

`save_act.triggered.connect(self.saveImageFile)`