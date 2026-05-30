# 这些注释是保留用户代码所必需的

```python
import os

import gtk

from SimpleGladeApp import SimpleGladeApp

from SimpleGladeApp import bindtextdomain
```

下载于 WoweBook.Com

第 12 章 ■ 简单窗口应用程序

```python
app_name = "guixample"

app_version = "0.0.1"

glade_dir = ""

locale_dir = ""

bindtextdomain(app_name, locale_dir)

class Window1(SimpleGladeApp):

    def __init__(self, path="guixample.glade",

                 root="window1",

                 domain=app_name, **kwargs):

        path = os.path.join(glade_dir, path)

        SimpleGladeApp.__init__(self, path, root, domain, **kwargs)

    #-- Window1.new {

    def new(self):

        print "已创建一个新的 %s" % self.__class__.__name__

    #-- Window1.new }

    #-- Window1 自定义方法 {
```