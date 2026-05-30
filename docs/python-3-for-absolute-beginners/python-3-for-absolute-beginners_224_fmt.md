# -*- coding: UTF8 -*-

"""简单的 CGI 脚本"""

import time

now = time.strftime("%A %d %B %Y")

def print_content():
    print("Content-type: text/html")
    print()

def print_header():
    print("""<html>
<head>
<title>简单的 CGI 脚本</title>
</head>
<body>""")

下载自 WoweBook.Com

![](img/index-189_1.png)
![](img/index-189_2.png)
![](img/index-189_3.png)

第 8 章 ■ 可执行文件、项目组织与 Python 在 Web 上的应用

def print_footer():
    print("</body></html>")

print_content()
print_header()
print("""<h1>今天是 {0!s}！</h1>
<p>您的服务器已正确配置，可以运行 Python 程序。</p>""".format(now))
print_footer()

文件上传后，您应该可以通过在浏览器中访问类似 `http://www.mywebsite.com/cgi-bin/hello.cgi` 的地址来测试它。如果您的服务器已正确配置为运行 Python 脚本，您将看到一个相当简洁的网页，显示今天的日期和一条肯定的消息，如图 8-3 所示。

**图 8-3.** 确认我们可以在 Web 服务器上运行 Python

下载自 WoweBook.Com

![](img/index-190_1.png)
![](img/index-190_2.png)
![](img/index-190_3.png)

第 8 章 ■ 可执行文件、项目组织与 Python 在 Web 上的应用

如果您看到其他消息，那么您可能没有那么幸运，没有正确配置 Web 服务器。您可能需要咨询您的互联网服务提供商（ISP）或系统管理员，或者查阅日志文件，以决定下一步如何操作，才能让 Python 在您的 Web 服务器上正常运行。

您会注意到，从 Web 服务器收到的错误消息实际上信息量不大。使用`cgitb`模块可以改善这种情况，该模块在遇到错误时会在浏览器窗口中显示一些熟悉的回溯信息。可以通过在脚本开头添加以下两行来启用此功能：

```python
import cgitb
cgitb.enable()
```

如果这为您提供了有用的 Python 错误消息（见图 8-4），那么您很幸运——错误出在您的代码中，这意味着您可以采取措施解决它。

**图 8-4.** 一条有用的 Python 错误消息

下载自 WoweBook.Com

第 8 章 ■ 可执行文件、项目组织与 Python 在 Web 上的应用

## 创建一个快速的 CGI 表单

一旦您的 Web 服务器正常工作，您就可以继续获取用户输入，如清单 8-4 所示。输入通过 HTML 表单提供给 CGI 脚本。您可以使用`cgi`模块中的`FieldStorage`类从表单字段中检索数据。我将在下一章全面解释类的工作原理。现在，您只需要知道`cgi.FieldStorage`返回一个类似字典的接口，允许您按名称访问表单字段。`FieldStorage`字典中的项包含的不仅仅是值，因此您必须显式地请求该值。有几种方法可以做到这一点：最好使用`FieldStorage`对象提供的`getvalue(key, default_value)`方法。

**清单 8-4.** form.cgi

```python
#! /usr/bin/env python
```