# 打印替换后的行

print(html)

Listing 3-6 是你的第一个包含所有我们所需设计的 CGI 程序，它包括了我们在前面描述的所有策略。正如你所见，Python 脚本既简短又易于理解。

脚本首先定义了前缀和后缀 HTML 代码。之所以在脚本中而不是在 HTML 部分文件中这样做，是因为你可能需要进行一些更改，特别是对前缀数据的更改。因此，最好将其存储在这里。

接下来，我们定义了包含 html_lib 文件的字符串。

现在我们可以获取每个 HTML 部分，并暂时存储它们。在获取 HTML 部分并设置可替换变量后，我们将所有部分连接起来，并将其转换为模板。

接下来，我们定义了所有需要替换的实体。这包括整个模板中的所有实体。如果你没有定义任何实体，Python 将抛出错误。

最后，我们将所有实体替换到 HTML 变量中。然后我们打印变量，将其发送到 STDOUT。这反过来又会被重定向到连接到客户端浏览器的 TCP/IP 端口。

这就是全部内容。当然，这只是一个小的示例页面。

你的页面将包含更多需要分配给 content_left 81 的内容

![图像 14

第 3 章 使用 CGI 和 Python

和 content_right 字典条目。执行此操作的方法有很多。如果内容是静态的，你可以在 Python 程序中分配所有内容，或者将其存储在 HTML 部分文件中并在运行时将其引入。如果你的内容是可变的，那么你可能选择在脚本中执行所有分配，或者使用混合方法。所有这些方法都是可行的，可以根据你的情况使用。

图 [3-2] 显示了在浏览器中此 Python 脚本的输出。

***图 3-2。** Listing 3-6 的输出***

第 3 章 使用 CGI 和 Python

正如你所见，我们所有的替换都是为了形成一个完整且正确的 HTML 页面。页面仍然只是一个简短的示例，但它包含了我们所有的期望设计元素。有一些值得注意的细节。

版权声明中的截止日期是完全动态的。你永远不需要编辑页面来修改版权日期，因为它在 Python 脚本中更新。

有两个标题出现在三个地方。第一个是主标题，它出现在浏览器窗口的顶部和 HTML 页面的顶部。第二个标题出现在 HTML 页面菜单栏的左侧。这个标题可能与主标题不同，并且对于许多类型的页面来说都是不同的。

当然，你将在页面上有自己的菜单条目。这可以在脚本中轻松更改。

content_left 元素中的内容可以是页面上任何有意义的部分。稍后我们将展示一个使用它的示例。

content_right 元素可以包含任何你想要的内容，但它应该是页面的主要内容。

这可能是一个讨论页面左上角图片的好时机。我们包括这张图片是因为它是我的最爱之一。这只狗的名字是 Dora，她在 2016 年晚些时候去世了。她是一名认证的治疗犬，访问了 600 多次养老院、辅助生活中心、医院、大学和特别活动。她可以去我能带她去的地方，她喜欢人们。但在这个案例中，她只是你自己的标志、图片或你想要在这个位置发布的任何内容的占位符。

到目前为止，我们已经到达了一个需要你做出一些决策的交叉点，这些决策将对你的网站产生长期影响。我们的网页中有四个部分实际上是动态的：左侧标题、菜单选项、左侧内容和右侧内容。对于简单的页面，最好在 Python 脚本中提供内容。但对于其他页面，你可能希望提供一些存储在 html_lib 目录中的其他替代骨架。我想要表达的观点是我们设计的系统足够灵活，可以适应你的选择，而不会强迫你接受我对如何设置网站的先入之见。

**更多部分 HTML 骨架**

本节将展示一些关于如何设置一些内容 HTML 骨架的想法。许多这些骨架是协作的；换句话说，两个内容区域都在相互协作。例如，我们可能在左侧内容区域中有一组选择，这些选择是到右侧内容区域中位置的超级链接。左侧的选择也可能需要修改右侧内容区域，这反过来又可能需要你创建一些 JavaScript 来动态管理更改。

但让我们先从一个简单的案例开始。

**超级链接 HTML 骨架**

超级链接骨架相对容易实现和管理。超级链接将出现在左侧，目标将出现在右侧。如果右侧的内容足够大，它将使页面滚动到内容的该部分。

我们的第一个示例将是存储在扩展的 HTML 片段（见 Listing 3-7）中的静态数据。我们将对网页的内容区域进行一些更改，并对脚本进行一些小的更改，以引入该更新页面。

第 3 章 使用 CGI 和 Python

***列表 3-7。*** 静态 HTML 内容片段

<!--开始内容-->

<div id="content">

<!--开始内容菜单列 -->

<div id="content-left">

<p>

<a href="#begin-print">begin-print</a><br/>

<a href="#createcustomwidget">create-customwidget</a><br/>

<a href="#customwidgetapply">custom-widget-apply</a><br/>

<a href="#done">done</a><br/>

<a href="#drawpage">draw-page</a><br/>

<a href="#endprint">end-print</a><br/>

<a href="#paginat">paginat</a><br/>

<a href="#preview">preview</a><br/>

<a href="#requestpagesetup">request-page-setup</a><br/>

<a href="#statuschanged">status-changed</a>

</p>

</div>

<!--开始内容列 -->

<div id="content-right">

<h1>GtkPrintOperations</h1>

<p>以下表格描述了 GtkPrintOperations 使用的信号。</p>

<table border="1">

<thead>

<tr>

<th>信号名称</th>

<th>其他参数</th>

<th>描述</th>

</tr>

</thead>

<tbody>

<tr>

<td width="25%"><a id="beginprint"/> begin-print</td>

<td width="25%">GtkPrintContext *context</td>

<td width="50%">用户刚刚完成更改打印机设置，但渲染尚未开始。</td>

</tr>

<tr>

<td width="25%"><a id="createcustomwidget"/> create-custom-widget</td>

<td width="25%">None</td>

<td width="50%">对话框刚刚显示。你可以从回调函数返回一个 widget 或包含多个 widget 的容器 widget，这样它就会被添加到对话框的 GtkNotebook 中的自定义页面。</td>

</tr>

<tr>

<td width="25%"><a id="customwidgetapply"/> custom-widget-apply</td>

<td width="25%">GtkWidget *widget</td>

<td width="50%">在 begin-print 发射之前，如果 create-customwidget 信号处理程序中添加了自定义 widget，则发出此信号。</td>

</tr>

<tr>

<td width="25%"><a id="done"/>done</td>

<td width="25%">GtkPrintOperationResult result</td>

<td width="50%">打印完成，你现在可以查看结果。你应该使用 gtk_print_operation_get_error() 来检查错误消息，如果结果是 GTK_PRINT_OPERATION_RESULT_ERROR。</td>

</tr>

<tr>

<td width="25%"><a id="drawpage"/> draw-page</td>

<td width="25%">GtkPrintContext *context gint page_num</td>

<td width="50%">每个页面都必须转换为 Cairo 上下文。你可以使用此回调来手动渲染页面。</td>

</tr>

<tr>

<td width="25%"><a id="endprint"/> end-print</td>

<td width="25%">GtkPrintContext *context</td>

<td width="50%">所有页面都已渲染。</td>

</tr>

<tr>

<td width="25%"><a id="paginat"/>paginat</td>

<td width="25%">GtkPrintContext *context</td>

<td width="50%">此信号在 begin-print 发射后但在页面渲染开始之前发出。它将一直发出，直到返回 FALSE 或未处理。这允许你将文档分成多个步骤，以便用户界面不会明显阻塞。</td>

</tr>

<tr>

<td width="25%"><a id="preview"/>preview</td>

<td width="25%">GtkPrintOperationPreview *preview GtkPrintContext *context GtkWindow *parent</td>

<td width="50%">用户从主打印对话框请求文档预览。此信号允许你创建自己的预览对话框。如果未处理此信号，则将使用默认处理程序。回调函数返回 TRUE，如果你正在处理打印预览。</td>

</tr>

<tr>

<td width="25%"><a id="requestpagesetup"/> request-page-setup</td>

<td width="25%">GtkPrintContext *context gint page_num GtkPageSetup *setup</td>

<td width="50%">此信号为每个页面发出，这给你在打印页面之前编辑页面设置的最后机会。任何更改都只会应用于当前页面！</td>

</tr>

<tr>

<td width="25%"><a id="statuschanged"/> status-changed</td>

<td width="25%">None</td>

<td width="50%">可能的值由 GtkPrintStatus 枚举定义，当前值可以通过 gtk_print_operation_get_status() 获取。</td>

</tr>

</tbody>

</table>

</div>

</div>

Listin[g 3-8 显示了我们对内容区域所做的更改，以使我们的 Python 脚本能够显示数据。这使得静态数据易于编辑，因为它确保网页的其余部分保持不变。

第 3 章 使用 CGI 和 Python

***列表 3-8。*** 显示列表 [3-7 的 Python 脚本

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

</head>

<body>"""

page_bottom = """</body>

</html>"""



