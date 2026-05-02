# print the substituted lines

print(html)

The first thing to note about this script is the new import statement to include the cgi and cgitb modules. We will use these to help us access the GET arguments passed to the script.

Next is the statement to access the GET arguments via the cgi.FieldStorage() method. This will obtain all the GET arguments for us.

The rest of the work is contained in the content_right part of the code. We then test each argument to see whether it actually exists in the form variable. If it does not, then we set the corresponding Python variable to a zero-length string. Then we can construct the HTML form as well as display the Python name variables.

图 3-5 显示了我们的示例输出。

![图像 17](img/index-119_1.jpg)

Chapter 3 Using Cgi and python

***图 3-5.** 简单 GET 方法示例的输出* 如您所见，我们已成功显示了我们之前示例程序中的参数。这里的主要观点是，无论输入来自何处（命令行或 HTML 表单），如果它不是一个零长度字符串，则姓名始终会显示。

![图像 18](img/index-120_1.jpg)

Chapter 3 Using Cgi and python

**重要** CGI 程序中所有参数和参数都作为文本数据传递。如果您的 Python 脚本需要使用固定二进制或浮点格式中的数据，那么您需要将其从文本格式转换为所需的二进制格式。

**POST 方法**

POST 方法只能通过 HTML 表单调用。它不能从命令行调用。这使得传递给您的 Python 脚本的数据更加安全，因为数据在某种程度上是加密的。这并不是说您不能通过 GET 方法将数据传递给一个使用 POST 方法将数据传递给另一个程序的脚本。只是记住，敏感数据不应通过 GET 方法传递给 CGI 程序。

幸运的是，POST 方法几乎仅用于 HTML 表单。在 Python 中，您使用哪种方法无关紧要。cgi 模块检测正在使用哪种方法，并使用相同的方法收集和向您展示参数。列表 3-14 中的 Python 脚本展示了如何利用 HTML 表单中的复选框并收集或显示用户与脚本的交互结果。

***列表 3-14.*** 使用复选框的 POST 方法

#!/usr/bin/python3

import os, time, string

import cgi, cgitb

form = cgi.FieldStorage()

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

var image = document.getElementById("main-picture"); image.src = elem.value;

}

</script>

</head>

<body>"""

page_bottom = """</body>

</html>"""

