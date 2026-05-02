# 其他注释代码在这里

(r '^catalog/?', 'views.home'),

(r '^static/(?P<path>.*)', 'django.views.static.serve',

{ 'document_root' : '*home*smoochy/eclipse/workspace/ecomstore/static' }),

)

这将使对您的网站发出的任何请求都指向您创建的静态目录。接下来，进入您的 base.html 文件，并在您的网站 head 中添加以下行：

<head>

<link rel="Stylesheet" type="text/css" href="static/css.css" />

<meta http-equiv="ContentType" content="text/html; charset=utf-8" />

确保在 href 属性中的 static 前面包含斜杠。

这种方法是一个漏洞，尽管很有用，但在生产中绝对不应该使用。我们暂时为自己设置了东西，但绝对要记住稍后更改这一点。我们将在本书后面的部署章节中介绍您应该进行的更改以及如何正确操作。

可选地，您可以在 urls.py 文件中添加逻辑，仅在您的网站当前不在生产状态时将静态媒体路径作为 URL 条目包含。在部署您的网站之前，您应该做的一件事是将 settings.py 文件中的 DEBUG 属性设置为 False。您可以通过将 settings 模块导入到 urls.py 并添加它来有条件地执行此操作，如果 DEBUG 设置为 True：

from ecomstore import settings

urlpatterns = patterns('',

