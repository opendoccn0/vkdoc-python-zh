# 创建菜单栏

`self.menubar1 = gtk.MenuBar()`

`self.menubar1.set_pack_direction(gtk.PACK_DIRECTION_LTR)`

`self.menubar1.set_child_pack_direction(gtk.PACK_DIRECTION_LTR)` 272

下载于 WoweBook.Com

第 12 章 ■ 简单的窗口应用程序

接下来，我们开始创建各个独立的菜单，并将应用程序连接起来。请注意我们是如何将每个动作连接到对应的方法的。在阅读本示例剩余代码的过程中，我们将逐一解释每个方法。