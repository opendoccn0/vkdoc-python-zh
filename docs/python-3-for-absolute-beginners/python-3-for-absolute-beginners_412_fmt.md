# 创建文本输出面板

```python
self.scrolledwindow2 = gtk.ScrolledWindow()

self.scrolledwindow2.set_policy(gtk.POLICY_AUTOMATIC,
                                gtk.POLICY_AUTOMATIC)

self.textview1 = gtk.TextView(self.textbuffer)
self.textview1.set_wrap_mode(gtk.WRAP_WORD)
self.textview1.set_editable(False)
self.textview1.set_left_margin(6)
self.textview1.set_right_margin(6)

self.scrolledwindow2.add_with_viewport(self.textview1)
self.textview1.show()
self.scrolledwindow2.show()

self.hbox1.pack_start(self.scrolledwindow2, True, True, 0)
self.hbox1.show()

self.vbox1.pack_start(self.hbox1, True, True, 0)
```