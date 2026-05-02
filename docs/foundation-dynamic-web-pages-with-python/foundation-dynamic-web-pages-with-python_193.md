# 打印替换后的行

print(html)

在这个示例中，有几个要点需要注意。首先，在 HTML 部分的顶部添加了一个 JavaScript 函数。当从选择元素（列表框）中选择新的选项时，会调用此函数。选择元素上的 onchange 选项在选择了新的选项时调用此函数。

之后，一切都很标准，直到我们到达列表中更下面的内容区域。我们决定不在代码片段中定义内容区域，而是在 Python 脚本中定义它。这个决定完全是任意的，因为这可能是我们唯一一次在内容区域使用这种元素组合。

![图像 16](img/index-112_1.jpg)

第三章 使用 CGI 和 Python

最后，我们必须获取图片列表并将其添加到 HTML 代码中，以便在向用户显示 HTML 时加载选择元素。图片加载代码将加载所有类型的图片文件，因为它们都受选择元素的支持。

现在我们有一个易于使用且可以包含大量图片的 HTML 页面。图 3-4 显示了代码的输出。

***图 3-4.** 列表 3-9 的输出***

第三章 使用 CGI 和 Python

如果您研究这个示例的代码，您会发现 CGI 程序的一个弱点。仔细观察，您会看到我们将存储图片的目录硬编码到了 Python 脚本中。

这是因为我们永远不能使用 CGI 程序“深入”到文件系统中，因为 CGI 程序始终具有相同的当前目录。

我们可以将我们想要使用的目录传递给脚本，但您如何知道您从哪里来或下一个位置在哪里？您将不得不跳过一些非常规的障碍来跟踪所有这些。下一章将向您展示解决这个问题的方法。

**调用和传递数据到 CGI 程序**

到目前为止，我们只展示了几个简单的 CGI 程序，没有向您展示如何调用或传递数据到 CGI 程序。调用 CGI 程序很简单，只需编码一个正确的 URL。列表 3-10 显示了示例。

***列表 3-10.*** 调用 CGI 程序

http://www.yourserver.com/cgi-bin/your_python_pgm

列表 3-10 中的 URL 有标准部分。第一部分（http）指定了要使用的协议。在我们的示例中，这是 HTTP 协议，但它也可以是 HTTPS 协议（安全的 HTTP 协议）。两者都可以使用，并且对您的 Python 程序编码没有影响。

下一部分是服务器名称或其 IP 地址。两者都可以使用，但显然更容易记住服务器名称，因为其地址可能会在用户不知情的情况下更改。

接下来是您程序的目录位置。大多数 CGI 程序存储在 cgi-bin 目录中，因为这是 CGI 程序的安全位置。

它们也可以在其他目录中，但这些应被视为不安全的位置，因为它们可能会将程序的源代码暴露给用户。

第三章 使用 CGI 和 Python

接下来是您 CGI 程序的名字。在我们的情况下，我们将始终使用 Python 程序，并且它将始终具有.py 扩展名。但您应该了解这不是一种安全的做法。Python 程序可以在没有扩展名的情况下被设置为可执行，这使得它们更安全。

这被认为是一种良好的做法，并且强烈推荐在您的环境中使用。

CGI 程序可以用您服务器支持的所有程序语言编写。一些流行的语言是 Python、Perl、Bash、Ruby 和 PHP。这些都是解释型语言，但您也可以使用 C 或 C++。

所有这些语言都使用相同的调用和数据传递机制，因为您是将数据传递给 HTTP 服务器，而不是直接传递给程序本身。

HTTP 服务器可能使用两种方法将数据传递给程序。

这些被称为 GET 和 POST 方法。我们将在以下几节中检查这两种方法。

**GET 方法**

GET 方法涉及将数据作为附加信息集传递给 URL 请求。信息附加到 URL 请求中，并由?字符分隔，如列表 3-11 所示。

***列表 3-11.*** 带参数的 GET 方法示例 http://www.example.com/cgi-bin/hello.py?name1=value1&name2=value2

GET 方法是传递参数信息从浏览器到 Web 服务器的默认方法，它还在浏览器的位置框中产生一个文本字符串。此方法不安全，因此永远不要使用它将敏感数据（如密码或其他敏感信息）传递到服务器。GET 方法在 URL 请求字符串中有 1,024 字节的大小限制。您发送到服务器的数据在环境变量 QUERY_STRING 中使用，我们之前已经看到。每个名称/变量通过一个与符号(&)与下一个分隔。

第三章 使用 CGI 和 Python

**一个简单的 GET 方法示例**

列表 3-12 sho 显示了一个简单 GET 方法的示例，它将向程序 example3-9 传递两个值。

***列表 3-12.*** 使用 GET 方法传递数据 http://www.holmes4.com/cgi-bin/example3-9.py?first_name=David& lastname=Ashley

列表 3-13 sho 显示了 example 3-9.py 程序，该程序处理 Web 浏览器提供的输入。请注意，我们正在使用 Python cgi 模块，这使得访问浏览器传递的参数变得容易。

***列表 3-13.*** 显示 GET 方法数据的 Python 程序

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

var image = document.getElementById("main-picture"); 102

Chapter 3 Using Cgi and python

image.src = elem.value;

}

</script>

</head>

<body>"""

page_bottom = """</body>

</html>"""

