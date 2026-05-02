# 返回替换后的行

return HttpResponse(html)

第 6 章 Django

正如您所看到的，这段代码与执行相同功能的 Flask Python 文件相似。这里有一个函数，它返回我们想要显示的部门的行，以及设置包含我们想要显示的信息的变量的代码。最后，有代码来获取 HTML 模板，将变量替换到模板中，然后返回最终的 HTML。这里的主要变化是，Django 模板期望只有一个 Python 字典，而不是作为单独参数的值列表。

至于模板，您会发现，乍一看，它与 Flask 模板完全一样。虽然这两个模板系统确实相似，但也有一些区别。Django 模板如图 6-6 所示。

***列表 6-6.*** getdepartment()函数的 Django 模板

<!DOCTYPE html>

<html>

<head>

<title>{{ title }}</title>

<meta http-equiv="Content-Type" content="text/html; charset=iso-8859-1" />

<link rel="stylesheet" type="text/css" href="/css/

example2-2.css" />

</head>

<body>

<!-- 开始头部 -->

<div id="header">

<!-- 开始图片列 -->

<div id="header-left">

<a href="/"><img src="/images/Dora.jpg"

alt="Holmes4" /></a>

<br />图片由 W.David Ashley 提供

</div>

第 6 章 Django

<!-- 开始标题列 -->

<div id="header-right"><h1>{{ title1 }}</h1>

</div>

</div>

<!-- 开始页面菜单 -->

<div id="pagemenu">

<!-- 开始左侧标题列 -->

<div id="pagemenu-left">{{ titleleft }}

</div>

<!-- 开始页面菜单列 -->

<div id="pagemenu-right"><a href="/">&nbsp;首页&nbsp;</

a>&nbsp;

<a href="/">&nbsp;菜单 2&nbsp;</a>&nbsp;

<a href="/">&nbsp;菜单 3&nbsp;</a>&nbsp;

</div>

</div>

<!-- 开始内容 -->

<div id="content">

<!-- 开始内容菜单列 -->

<div id="content-left">

</div>

<!-- 开始内容列 -->

<div id="content-right">

<pre>{% for row in rows %}{{ row }}<br/>{%

endfor %}</pre>

</div>

<!-- 开始页脚 -->

<div id="footer">

<div id="footer-data">

<img alt="由 Apache 提供支持" src="/images/apache_

pb.png" />

<br />&#169; 版权所有 2010-{{ year }} W. David Ashley. 保留所有权利。

</div>

</div>

</body>

</html>

仔细观察这个模板中的单个差异。它是在打印部门数据每一行的行。之前的 Flask 模板使用{{ row|e }}来打印部门数据的每一行。Django 模板消除了该表达式中的一部分。Flask 模板中使用的|e 部分是一个过滤器，用于帮助打印没有与之关联的字符的表达式。Django 模板不需要这个表达式。这只是两个模板系统之间的小“陷阱”差异之一。

为了证明这两个系统可以产生相同的输出，我们将向您展示该输出。见图[6-2.]。

![图像 39](img/index-209_1.png)

第 6 章 Django

***图 6-2.*** getdepartment()函数的输出* 我们使用的命令如下：

[`www.holmes4.com.django/hello/getdepartment/`](http://www.holmes4.com.django/hello/getdepartment/)

Flask 和 Django 系统产生的输出相同。只有命令不同。那么，为什么使用一个系统而不是另一个系统呢？为了回答这个问题，请继续阅读下一章。

第 6 章 Django

**使用 Django 的数据库**

这本书是关于动态网页的，但花点时间了解 Django 对多个数据库的支持是值得的。Django 支持包括 SQLite、PostgreSQL、MySQL、Oracle 和 Windows 中的 Microsoft SQL 在内的多种数据库。还有其他包可用于支持其他数据库，如 IBM DB2。但对于我们的目的来说，重要的是 Django 支持哪些数据库，而不是它们是如何被支持的。

Django 对数据库支持的大部分内容都围绕着一个库。它还很大程度上假设您正在与数据库管理员协作，为您的目的设计数据库。这也意味着，在实施您正在工作的应用程序期间，可以对数据库设计进行更改。不幸的是，在现实世界中并不是这样。在大多数情况下，您将陷入无法更改的数据库设计，因为这些更改将需要其他应用程序适应这些更改。这显然在现实世界中不会发生。

那么，您的选择是什么？有两个明显的解决方案：使用现有的数据库设计，或者创建一个与真实数据库信息相同的数据库副本。第二个选项充满了维护数据副本的问题。选择第一个选项实际上引入了一套新的选项。您可以选择根本不使用 Django 的数据库支持，而是使用更本地的 SQL 支持机制来访问数据库。这个选择的问题是，您将放弃使用 Django 支持所提供的所有优势，并替换一个全新的代码库，它具有单独的支持。

此时，您可能会问自己为什么最初选择 Django。如果适当的数据库访问是您应用程序的绊脚石，那么您可能需要重新考虑您的解决方案。无论您是否选择 Django 作为您解决方案的一部分，都要确保您的解决方案既符合您的当前需求，也符合您的未来需求。前端规划得越仔细，实施解决方案所需的工作量就越少。

**总结**

本章介绍了 Django 作为动态 HTML 页面机制。

这个机制可以与或不与后端数据库一起使用。Django 使用的模板库与 Flask 使用的类似，因此从一种模板系统切换到另一种模板系统几乎不需要培训。

如果您打算使用 Django 的数据库，请仔细注意 Django 提供的数据库支持类型，因为它可能在短期内或长期内满足您的需求。

**第 7 章**

**比较 CGI、SSI、Flask 和 Django**

在本章中，我们将比较迄今为止介绍的所有动态 HTML 页面创建工具。每个系统都有其优点和缺点，应谨慎选择。这将使选择适合您要求的系统变得容易得多。

在本章的讨论中，我将尽量做到公平。

显然，我有自己的偏好，但我会让每个系统的优点为自己说话。在比较系统时，不要让单个主题类别左右您的决定，而不考虑其他类别。尽管您可能喜欢一个系统的某个优点，但有时缺点可能会远远超过您的缺点。

**安装和配置**

在本节中，我将讨论每个动态 HTML 系统的安装和配置。我们将详细讨论我们发现的优点和问题。

© David Ashley 2020

D. Ashley, *使用 Python 构建动态网页基础*，

[`doi.org/10.1007/978-1-4842-6339-6_7`](https://doi.org/10.1007/978-1-4842-6339-6_7#DOI)

**CGI 安装和配置**

对于大多数 Web 服务器，CGI 环境默认安装。

您只需创建您的 CGI 脚本/程序，然后就可以开始运行了。可能需要一些配置才能在 CGI 下使您首选的脚本环境正常工作，例如添加一个 AddHandler Web 服务器指令来启用您的 Python 环境。



当然，在使用 Python 时，数据库的选择相当广泛。唯一的注意事项是，一旦你选择了数据库访问方法，你长期来看可能就很难改变。你应该仔细选择你的数据库访问方法，以免将来成为问题。

你仍然可以使用我们在第 2 章中讨论的方法来分割你的 HTML 页面，将其分成可以动态组合的块。这应该会使通过组合页面不同部分来创建大量 HTML 页面变得更加容易，而无需从头开始重新编码。

**SSI 安装和配置**

SSI 通常在大多数 Web 服务器中不是默认配置的。在使用 SSI 之前，你需要添加适当的配置指令。但一旦完成，它就打开了 SSI 可以使用的广泛方式。

这包括向你的 HTML 页面添加动态文本，甚至调用你自己的脚本以完全创建整个页面或其中的一部分。

在使用 SSI 时，数据库访问方法仍然很灵活。在数据库访问方面，对 SSI 的注意事项与对 CGI 程序的注意事项相同。

在利用 SSI 时，分割 HTML 页面仍然可行，并且可以在不增加页面性能负担的情况下提供一些好处。

第 7 章 比较 CGI、SSI、Flask 和 Django **Flask 安装和配置**

Flask 通常可以使用操作系统仓库或 Python pip 命令进行安装。如果可用，最好从操作系统仓库安装它，以便在更新操作系统其余部分时进行更新。否则，你将不得不手动确保你的 Python 版本与你要使用的 Flask 版本兼容。

Flask 还需要相当多的配置才能使其与你的 Web 服务器一起使用。但一旦你的第一个脚本工作正常，后续的脚本配置就会容易得多。

在使用 Flask 时，数据库访问方法仍然很灵活。只需确保你的选择不会在未来产生不利影响。

虽然可以在 Flask 下将你的 HTML 页面分割成多个部分，但将页面提交给 Jinja2 系统进行变量替换可能会有些困难。这是可以做到的，但你需要查找处理该提交的过程。

**Django 安装和配置**

Django 也可以使用操作系统仓库或 Python pip 命令进行安装。如果可用，最好从操作系统仓库安装它，以便在更新操作系统其余部分时进行更新。否则，你将不得不手动确保你的 Python 版本与你要使用的 Django 版本兼容。

Django 还需要相当多的配置才能使其与你的 Web 服务器一起使用。但一旦你的第一个脚本工作正常，后续的脚本配置就会容易得多。

第 7 章 比较 CGI、SSI、Flask 和 Django 使用 Django 的数据库访问相对有限，仅限于 Django 直接支持的功能。你还必须从数据库管理员那里获得修改 Django 所需数据库的权限。如果你正在设置新的数据库，这将很容易，但如果你要访问现有的数据库，这将困难得多。

至于将你的 HTML 页面分割成不同的部分，将页面提交给 Django 的页面解析器进行处理可能会有些困难。但如果你小心，这是可以做到的。

**Python 使用**

我们在这本书中使用的所有产品都使用了 Python 语言。

但是，系统是利用 Python 的优势，还是语言阻碍了你的目标？本节将探讨这一方面，以了解 Python 在每个产品中的使用情况。

**CGI Python 使用**

我们在 CGI 脚本中使用了一些 Python，以分解 HTML 框架，然后将其重新组合起来，以充分利用 HTML 和 CSS 框架。这使我们能够为网站的不同部分创建用于不同目的的定制 HTML 页面。

使用 Python 将 HTML 部分重新组合起来的便利性使我们能够以很少的努力创建非常动态的页面设计。

另一个有用的功能是使用 Python 库为 HTML 页面创建小的动态部分（如版权年份），允许页面在不更新页面编辑器的情况下动态更改。这使页面的更新次数保持在合理范围内，并使我们能够专注于页面信息内容，而不是细节。

第 7 章 比较 CGI、SSI、Flask 和 Django **SSI Python 使用**

SSI 可能是一个难以驾驭的怪物。一方面，它提供了一些很好的功能；另一方面，它限制了我们可以如何组合 HTML 页面。Python 在这方面帮助不大，因为使用它来提供页面本身会消除任何 SSI 功能的使用。然而，SSI 可以给我们提供 CGI 所不具备的一种功能。当通过标准 CGI 机制调用 Python 脚本时，当前目录始终是 CGI 目录。通过使用 SSI 调用 CGI 脚本，脚本继承了 HTML/SSI 页面最初所在的目录。如果脚本需要利用该目录的内容来显示文件列表，这可能很有用。但新的 HTML 页面将失去被 SSI 解析的能力。

然而，你仍然可以在可行的地方找到 SSI 的有限用途，我鼓励你在可行的地方使用它。

**Flask Python 使用**

Flask 广泛地使用了 Python——如此之多，以至于你的脚本通常只是设置一些稍后将被 HTML 页面模板处理器使用的变量。这往往使你的主要 Python 程序小巧高效。唯一的缺点是 Flask 程序类似于 CGI 程序，脚本始终继承自 Flask 环境的相同当前目录。因此，Flask 脚本无法使用 Web 服务器文件系统中的任何文件。

它也可能更难在提交给模板处理器之前分解你的 HTML 文件并将它们动态地重新组合起来。这项任务虽然并非不可能，但由于所有页面部分都必须位于 Flask 文件系统中，因此更难完成。这可能或可能不意味着你的部分库位于 Web 服务器文件系统中。这取决于你如何定位 Flask 环境目录。

第 7 章 比较 CGI、SSI、Flask 和 Django **Django Python 使用**

Django 也非常有效地使用了 Python。它与 Flask 类似，因为你的大多数脚本都将设置 Python 变量，稍后由 Django 模板处理器使用。Django 与 Flask 类似，因为你的脚本将始终继承自 Django 环境的相同当前目录。因此，Django 无法使用 Web 服务器文件系统中的任何文件。

同样的限制也适用于分解你的 HTML 页面并将它们动态地重新组合起来。虽然这项任务并非不可能，但由于所有页面部分都必须位于 Django 文件系统中，因此更难完成。

**模板处理**

在动态生成 HTML 页面时，最常用的功能之一是某种类型的模板处理器。实际上，Python 中有相当多的这些设施可供使用，并且可以使用其中任何一个。甚至可以使用 Django 的模板系统与 Flask 一起使用，反之亦然。

模板系统通常只是 Python 模块，因此你可以安装你选择的系统并将其用于你的 HTML 输出。

**CGI 模板处理**

CGI 系统是在第一个 Python 模板处理器出现之前出现的。




Thus, most existing CGI systems process their own HTML dynamically via the CGI script. But if CGI is your choice for a dynamic HTML environment, there is nothing to stop you from using a modern Python template system to help you create dynamic HTML pages. Just make sure your choice of a template processor matches your system requirements.

第七章 比较 CGI、SSI、Flask 和 Django **SSI 模板处理**

一句话，*停止*。如果你在 HTML 页面中有 SSI 指令，则无法使用模板系统。因为 SSI 处理器将被绕过，所以 SSI 指令将被忽略。

**Flask 模板处理**

Flask 有一个强大的模板处理器。它具有许多功能和能力。事实上，功能如此之多，你可能甚至永远不会使用它们的一半。只需记住，如果你遇到格式问题，在使用 Python 或创建 HTML 来解决问题之前，应首先检查模板系统。

**Django 模板处理**

Django 模板处理器与 Flask 处理器略有不同，但相似之处多于不同之处，并且从一种系统切换到另一种系统通常并不困难。就像 Flask 一样，记住，如果你遇到格式问题，在使用 Python 或创建 HTML 来解决问题之前，应首先检查模板系统。

**数据库访问**

虽然本书没有严格涵盖此主题，但在这里讨论它是有价值的，因为它可以对你的问题解决方案产生深远的影响。事实上，大多数动态 HTML 系统都是专门为了处理数据库操作而创建的。因此，如果你选择了错误的数据库访问方法，那么在问题解决方案开发和数据库访问响应方面的影响可能会非常严重。

第七章 比较 CGI、SSI、Flask 和 Django 总要记住的一点是，数据库可以存储许多类型的数据，其组织方式可能与其他相同类型的数据不同，并且可能需要专门的方法来获得适当响应时间。可能需要一些实验来找到一个具有所需功能和提供适合你情况响应时间的访问方法。不要害怕在这个选择上投入一些前期时间，因为这可以在开发过程中节省你大量时间，通过消除意外。

**REST API**

Django 有一个其他系统没有的优势：REST API。Django Rest Framework（DRF）在业界被广泛使用，以提高数据库的效率和响应。该框架易于使用，并且非常有效地减少了数据库系统查询的响应时间。当然，这些可以添加到我们讨论的任何系统中，但 Django 内置的 API 提供了一个易于使用的框架，该框架可以自动与 Django 一起使用。

**总结**

我们讨论的每个系统都有其独特的功能和一些缺点。大多数缺点都与一个功能是否能够解决你的问题有关。

如果 Django 不支持你的数据库，那么选择另一个系统有充分的理由。无论你选择哪个系统，它都将有一些与其他系统中的功能难以区分的特性，例如 Django 和 Flask 模板系统。

花时间仔细选择一个系统是值得的。最终，这将带来巨大的回报。

**索引**

**A, B**

**C**

Apache 指令，27

层叠样式表（CSS），2, 29

Apache Tomcat 服务器，6

边框/背景

Apache Web 服务器

属性, 43–45

/cgi-bin 子目录，24

盒模型，39

CGI 指令 y, 3

盒模型属性, 46, 47

配置文件，3

其他属性，50

DocumentRoot



-   父子盒模型，39

-   指令，22

-   选择器, 38, 40–43

-   .htaccess/.htpasswd 文件, 23

-   文本属性，47, 48

-   httpd.conf 文件, 6–8, 10, 11,

-   过渡，动画和

-   13–15, 17, 19

-   变换属性，49

-   包含指令，20

-   cgi-bin 目录 y, 71, 100

-   Keep-Alive 循环，5

-   cgi-bin 程序，71, 73, 75

-   监听指令，20

-   CGI 程序

-   mod_mime_magic

-   调用数据, 100

-   模块, 25

-   GET 方法 d, 101, 103–106

-   选项指令，22

-   头部 HTML 部分，76, 78

-   请求-响应循环, 3–5

-   可移植/可维护的，78–80,

-   sendfile 系统调用，25

-   82, 84

-   ServerAdmin 指令，21

-   POST 方法 (*见* POST 方法)

-   ServerRoot 指令, 20

-   策略，75

-   sprintf 格式，24

-   公共网关接口 (CGI)

-   用户指令，20

-   定义，1

-   <VirtualHost> 容器，21

-   安装/配置，202

-   © David Ashley 2020

-   D. Ashley, *使用 Python 建立动态网页基础*,

-   [`doi.org/10.1007/978-1-4842-6339-6`](https://doi.org/10.1007/978-1-4842-6339-6#DOI)

INDEX

公共网关

-   欢迎函数，189

-   接口 (CGI) (*续*)

-   安装/配置，

-   Python 使用, 204

-   183, 203

-   模板处理，206

-   manage.py 文件，185

-   条件指令

-   模块创建，185

-   二元运算符, 153

-   mysite 目录 y, 185

-   endif, 147

-   输出，190

-   expr 属性, 149

-   Python 使用，206

-   函数, 156

-   settings.py 文件, 186, 189

-   HTMP 页面，147

-   结构，185

-   if 指令, 157, 158

-   模板处理，207

-   输出，148

-   urls.py 文件, 186–189, 191, 192

-   QUERY_STRING，149

-   views.py 文件, 186, 192, 193

-   一元运算符，154, 155

-   虚拟环境，185

-   变量, 150–152

-   WSGIPythonPath

-   config SSI 指令, 125, 126, 128

-   语句, 184

-   content_right 元素, 83

-   WSGIScriptAlias

-   Cookies，CGI



-   声明 184

键值对 119 120

Django Rest Framework (DRF) 208

发送，HTTP 服务器 117 119

文档/元数据标签 31

无状态协议 117

**E**

**D**

echo SSI 指令 129 130

数据库访问 207

envvar.py 程序 75

department()函数 177

执行 SSI 指令 130 132–134

Django

asgi.py 文件 185

配置 184

**F**

数据库 198

Flask

目录块 184

@app.route()装饰器 169

错误日志 189

配置 167

getdepartment()函数 194

DOCUMENT_ROOT 170

195 197

flasktest.py 文件 168 169

INDEX

flasktest.wsgi 文件 167

文本 32 33

安装/配置

超链接骨架 84–94

166 203

超文本标记语言

调用 169

(HTML) 2 29

库 167

创建库 65–67

输出 174

CSS 页面 52 53 55 57 60 62

Python 使用 205

63 65

sudo 命令 166

页面页脚 68

sys.path.insert()语句 168

网站目录 51

模板处理 207

超文本传输协议

flastmod SSI 指令 138 140

(HTTP) 2

fsize SSI 指令 135 137

**I**

**G**

include SSI 指令 140 142

通用标记语言

安装/配置

(GML) 29

CGI 202

get_rows()函数 177

Django 203

分组内容标签 33 34

Flask 203

SSI 202

**H**

html_lib 目录 84

**J, K, L**

HTML 标签

Jinja2

创建表单 36 37

数据库查询 175 176

创建表格 35 36

装饰器语句 172

CSS 30

和 Flask 172

文档/元数据 31

框架 171

嵌入内容 37 38

注意事项 180

GML 29

HTML 语句 173

分组内容 33 34

HTML 模板 177 178

部分 34 35

循环表达式 179

选择超链接 94 96 98–100

输出 174 179 180

SGML 30

render_template 172

INDEX

Jinja2 ( *cont.* )

**S**

语句 174

分节标签 34 35

字符串模块 171

服务器端包含 (SSI)

模板 173

条件指令

( *参见* 条件指令)

**M**

配置

语句 123

模块 3

安装/配置 202

Python 使用 205

**N**

脚本语言 123

Nginx Web 服务器 5

设置指令 ( *参见* 设置指令)

模板处理 207

XBitHack 指令 124 125

**O**

设置指令

操作系统链接 26

花括号 143

HTML 144 145

**P, Q**

输出 146

变量名 143

POST 方法

var/value 属性 142

检查表单 107–110

.shtml 文件扩展名 124

crlf 字符 113

标准化通用标记

下拉框 115 117

语言 (S[GML]) 30

HTML 表单 107

无状态协议 117

文本区域 112

sys.path.insert()函数 168

Python 使用

CGI 204

Django 206

**T, U, V**

Flask 205

模板处理

SSI 205

CGI 206

**R**

Django 207

Flask 207

请求-响应周期 3

SSI 207

REST API 208

文本标签 32

INDEX

**W, X, Y, Z**

HTML 165

安装 160

Web 服务器网关接口

mod_wsgi 161

(WSGI) 159 183

输出 165 166

应用程序 164

wsgitest.wsgi 脚本文件 162–164

配置 161

