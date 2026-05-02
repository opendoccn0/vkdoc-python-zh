# 打印替换后的行

print(html)

列表 3-8 几乎与我们的前一个代码相同，但有两个变化。主要标题已更改，内容 HTML 片段不同。这些就是唯一的更改。此代码的另一种选择是将内容区域片段文件作为参数传递给代码，而不是硬编码它。

图 3-3 显示了列表 3-8 中的代码的输出。

***图 3-3.*** 列表 3-8 的输出

章节 3 使用 Cgi 和 python

现在您可以看到，微小的变化可以对管理员/开发人员的工作量产生重大影响，从而以相对较少的工作量显示各种数据。作家现在可以专注于编写输出，而不是如何显示这些数据。

**一个更复杂的超链接示例**

以下示例比之前的示例复杂一些。它由一个选择 HTML 元素（如果您喜欢，可以称为列表框）和一个图片元素组成。当您在选择元素中选择一个条目时，它将在内容区域的右侧显示相应的图片。

此示例不包含 html_lib 目录中的任何新骨架文件。相反，所有工作都在 Python 脚本中完成。请参阅列表 3-9。

***列表 3-9.*** HTML 选择超链接示例

#!/usr/bin/python3

import os, time, string

page_top = """Content-type:text/html\r\n\r\n

<!DOCTYPE html>

<html>

<head>

<title>$title</title>

<meta http-equiv="Content-Type" content="text/html; charset=iso-8859-1" />

<link rel="stylesheet" type="text/css" href="/css/

example2-2.css" />

<script type="text/javascript">

function displayImage(elem) {

var image = document.getElementById("main-picture"); 94

章节 3 使用 Cgi 和 python

image.src = elem.value;

}

</script>

</head>

<body>"""

page_bottom = """</body>

</html>"""

