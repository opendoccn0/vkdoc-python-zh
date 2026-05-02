# the Python variables Userid and password are now set to valid values or None

This code is sufficient to extract any name-value pairs that are known to the server by adding additional tests and assignments.

**Summary**

This chapter introduced CGI programming using Python. We covered a number of topics in this chapter related to CGI programming including HTML, SSL, and some specific Python techniques to help you in your own coding. The following is a summary of the good and bad of using CGI programming for your project:

• *BAD*: Each time a CGI program is invoked, a new process is spawned by the HTTP server to process the request. When the CGI program finishes, the process is destroyed. This takes some time and does have an impact on the performance of the HTTP server.

However, improvements to the Linux operating system in recent years and newer, faster processors have improved the performance of invoking and tearing down new processes to the point that the impact of a new process for each CGI program is greatly reduced.

Nevertheless, this potential problem should be kept in mind.

• *GOOD*: When the HTTP server invokes a new process for a CGI program, it does so with a specialized set of environment variables that hide much of the server’s sensitive data.

• *BAD*: As with any programs that interact with users, you should not trust any of the data that comes back from using HTML forms. Users are an inventive lot and will try any way to get the data they want and not necessarily the data you want to provide. Basically, you should always verify, verify, verify all data you receive from a user. If you do not, you will eventually have trouble.

• *BAD*: Do not trust path data provided by a user, especially for file uploads. For that matter, watch out for bad filenames as well.

• *BAD*: Verify all data from the user to make sure it does *not* contain HTML. This type of data can be hard to locate or debug.

Chapter 3 Using Cgi and python

• *BAD*: If you are executing external programs in your script, be sure that if information for that program comes from the user, you verify it first.

• *BAD*: CGI script/program permissions under Linux/Unix are also potential problem areas. Be sure that you verify those permissions and occasionally ensure they have not been modified.

• *BAD*: Try not to use scripts not authored by you or your organization. These scripts might be performing functions that you do not understand or even know about.

**CHAPTER 4**

**Using SSI and Python**

The Server Side Includes (SSI) scripting language triggers further processing on your static web pages. The server parses an HTML page looking for SSI directives. It then processes those directives and creates a new page that in turn is passed back to the user. The modification directives that SSI supplies can do simple text replacement or can call programs to supply the text. The range of possibilities is endless for SSI, and you will see an example of each SSI directive in this chapter.

**Getting Started**

To use SSI directives in your HTML pages, you must configure SSI in the server configuration file. It is easy to perform this configuration, but it must be placed in the main portion of the config file. There are only two statements to add, as shown in Listing 4-1.

***Listing 4-1.*** SSI Configuration Statements AddHandler server-parsed .shtml

Options +Includes

After adding these statements, you will need to restart the HTTP server to activate them.

© David Ashley 2020

D. Ashley, *Foundation Dynamic Web Pages with Python*,

[`doi.org/10.1007/978-1-4842-6339-6_4`](https://doi.org/10.1007/978-1-4842-6339-6_4#DOI)

Chapter 4 Using ssi and pYthon

**Note** You may also have to add Includes in Options Indexes FollowSymLinks to make this work with the default settings, as shown here:

<Directory "/var/www/html">

Options Indexes Includes FollowSymLinks

AllowOverride None

Require all granted

</Directory>



The shtml portion of the AddHandler statement specifies the file extension that will be used to tell the server which HTML files need to be parsed for SSI directives. Only files with this extension will be parsed for SSI directives.

如果您的网站运行在 Unix 或 Linux 操作系统上，可以使用一个特殊的文件名来包含 SSI 指令的 HTML 文件，这提供了一个替代方案。HTTP 服务器指令 XBitHack 允许您设置文件的拥有者执行位，以指示服务器应解析该文件以查找 SSI 指令。如果您选择使用此指令，则您的服务器配置文件应包含列表 4-2 中所示的指令。

**列表 4-2.** 使用 XBitHack 指令的 AddHandler 服务器解析 .shtml

Options +Includes

XBitHack on

以这种方式配置后，.shtml 文件扩展名将被忽略，并且只有设置了所有者执行位的文件才会被解析以查找 SSI 指令。

![图像 22](img/index-138_1.jpg)

第四章 使用 ssi 和 Python

可以在 HTTP 服务器配置文件中放置其他语句，以改变 SSI 对文件的处理方式，但我们将在此章的后面讨论这些内容。

**重要** 在 Cgi 程序的输出中放置的 ssi 指令将不会被处理。这是因为没有与 Cgi 输出关联的文件名，因此服务器无法知道是否需要解析。

SSI 指令实际上不过是特殊格式的 HTML 注释。这是为了使它们与普通注释区分开来，并使服务器能够轻松解析。SSI 指令的一般格式如下：

<!--#element attribute="value" attribute="value" ... --> 斜杠号 (#) 用于标识此注释为 SSI 指令。

如果指令接受属性，则属性应跟在指令名称之后。有八个 SSI 指令和一些杂项指令，以下各节将描述每个指令。

**config SSI 指令**

config 指令控制解析的一些方面。有三个属性可用，它们都有默认值。此指令覆盖默认值或任何先前的属性修改。它可以在您的 HTML 文件中出现多次，也可以完全不出现。语法如下：

<!--#config errmsg="Your error msg" sizefmt="The format for display od file sizes"

timefmt="Format for displaying time values" --> 125

以下是对每个属性的说明：errmg

当在文档解析过程中发生错误时，此消息将发送回客户端。

sizefmt

在显示文件大小时使用此值。有效值是字节或缩写，表示千字节或兆字节的大小。

timefmt

此值与传递给 C 函数 strftime() 的库例程相同。

列表 4-3 展示了一个简单的 HTML 页面，该页面显示了 config 指令的每个属性。我们故意从示例中删除了所有框架，使其尽可能简单。显然，这也可以在更复杂的 HTML 页面上工作。

**列表 4-3.** 使用 SSI errmsg 指令的示例 HTML 页面

<!DOCTYPE HTML>

<html>

<head>

<title>Example4-1</title>

<meta http-equiv="Content-Type" content="text/html; charset=iso-8859-1" />

</head>

<body id="body">

<h1>Example4-1 - errmsg SSI 指令</h1>

<p>以下是一个 <i>config errmsg</i> SSI 指令的示例。错误消息应该是 "这是一个示例错误！"。</p>

<!--#config errmsg="这是一个示例错误!"-->

<!--#config xerrmsg="这是一个示例错误!"--> 126

第四章 使用 ssi 和 Python

<br/>

<p>以下是一个 <i>config sizefmt</i> SSI 指令的示例。文件大小应以千字节或兆字节的形式显示。</p>

<!--#config sizefmt="abbrev"-->

<!--#fsize file="./example4-1.html"-->

<br/>

<p>以下是一个 <i>config timefmt</i> SSI 指令的示例。文件时间应以 "%A %Y-%m-%d %H:%M:%S" 的格式显示。</p>

<!--#config timefmt="%A %Y-%m-%d %H:%M:%S"-->

<!--#flastmod file="./example4-1.html"-->

</body>

</html>

列表 4-3 中的代码将在浏览器中显示如图 4-1 所示。

![图像 23](img/index-141_1.png)

第四章 使用 ssi 和 Python

**echo SSI 指令**

echo SSI 指令打印出分配的环境变量的值。可以在文档中打印出有限数量的环境变量。此指令只有一个属性可用，如下所述：

**var**

这是要打印的环境变量的名称。只能指定以下环境变量：DATE_GMT、DATE_LOCAL、DOCUMENT_NAME、DOCUMENT_URI 和 LAST_MODIFIED。

列表 4-4 展示了 echo 指令的每个可能性的示例。

**列表 4-4.** SSI echo 指令的示例

<!DOCTYPE HTML>

<html>

<head>

<title>Example4-2</title>

<meta http-equiv="Content-Type" content="text/html; charset=iso-8859-1" />

</head>

<body id="body">

<h1>Example4-2 - errmsg SSI 指令</h1>

<p>以下是一个 <i>config echo</i> SSI 指令的示例。</p>

<p>DATE_GMT = <!--#echo var="DATE_GMT"--></p>

<p>DATE_LOCAL = <!--#echo var="DATE_LOCAL"--></p>

<p>DOCUMENT_NAME = <!--#echo var="DOCUMENT_NAME"--></p>

<p>DOCUMENT_URI = <!--#echo var="DOCUMENT_URI"--></p>

<p>LAST_MODIFIED = <!--#echo var="LAST_MODIFIED"--></p>

</body>

</html>

![图像 24](img/index-143_1.png)

列表 4-4 中的代码将在浏览器中显示如图 4-2 所示。

虽然环境变量的数量有限，但 echo 指令在需要时仍然是一个方便的指令。它仍然可以节省时间并减少更新 HTML 文件次数。

**exec SSI 指令**

exec SSI 指令执行 shell 命令或 CGI 脚本。

一个谨慎的网站管理员会在服务器配置文件中放置选项 IncludesNOEXEC 来禁用此 SSI 指令。但如果可用，它允许在 HTML 文件中的该点包含 shell 命令、程序或 CGI 脚本的输出。

![图像 25](img/index-144_1.jpg)

exec 指令有两个属性可用，如下所述：

**cgi**

这是指向 Cgi 脚本的 %-编码 URL 相对路径。如果路径不包含前导斜杠，则假定它是相对于当前文档的。

即使服务器不将其识别为 Cgi 程序，也会将文档调用为 Cgi 脚本。必须遵守包含 Cgi 脚本的目录的所有规则。如果启用了 suexec，则将强制执行。传递给原始文档的 QUERY_STRING 和 PATH_INFO 环境变量将依次传递到指定的 Cgi 脚本以及包含变量。请注意，如果可能，应优先使用 include 虚拟 ssi 指令而不是 exec 指令。

**cmd**

服务器将 /bin/sh 字符串添加到该属性的起始位置，然后尝试执行它。命令可用，并且程序的输出将包含在 HTML 文件中的该点。




**重要** ssi exec 指令的文档并不完全清晰。你应该知道，在成功执行被调用的代码后，原始 HTML 请求中出现的任何 HTML 都将被丢弃。这适用于 cgi 和 cmd 属性。

**列表 4-5 展示**了这两个属性的示例。

***列表 4-5.*** SSI 指令 exec cgi 和 exec cmd 的示例代码

<!DOCTYPE HTML>

<html>

<body id="body">

<!--#exec cgi="/cgi-bin/example4-3a.py"--> 131

第四章 使用 ssi 和 Python

</body>

</html>

<!DOCTYPE HTML>

<html>

<body id="body">

<!--#exec cmd="/cgi-bin/example4-3b.sh"-->

</body>

</html>

请注意，列表 4-5 中的文档所做的唯一事情是调用 SSI 指令 exec cgi 和 exec cmd。这些命令将依次调用一个脚本来输出请求的实际 HTML。

**列表 4-6 展示**了这两个命令的代码。

***列表 4-6.*** 列表 4-5 中 SSI 指令调用的脚本

#!/usr/bin/python3

from time import gmtime, strftime

print('Content-type:text/html\r\n\r\n')

print('<!DOCTYPE html>')

print('<html>')

print('<body>')

print('<p>This is output from the example4-3a.py cgi script. ') print('The current date is ' + strftime("%A %c", gmtime()) +

'.</p>')

print('</body>')

print('</html>')

#!/usr/bin/sh

echo "Content-type:text/html"

echo ""

第四章 使用 ssi 和 Python

echo "<!DOCTYPE html>"

echo "<head>"

echo " <meta http-equiv=""Content-Type"" content=""text/html; charset=iso-8859-1"" />"

echo "</head>"

echo "<html>"

echo "<body>"

echo "<p>This is output from a shell script. "

echo "The current date is $(date).</p>"

echo "</body>"

echo "</html>"

列表 4-6 中的代码负责每个请求的所有输出。对于第一个请求，调用 Python 脚本，对于第二个请求，从第二个请求调用 shell 脚本。

**图 4-3 展示**了每个请求的输出。

![图像 26](img/index-147_1.jpg)

第四章 使用 ssi 和 Python

图 4-3 展示了浏览器中的输出。你几乎看不到它，但请求字段表明这个输出来自原始 HTML 请求，而不是从 HTML 调用的脚本。这隐藏了实际上是通过调用 CGI 或 CMD SSI 指令来动态创建输出的事实。即使你查看文档的源代码，也无法判断它是否来自 HTML 请求。这可以用于隐藏输出 HTML 的实际创建方式。

你还应该注意，QUERY_STRING 和 CONTEXT_DOCUMENT_ROOT 是传递给原始 HTML 请求的值，并且在传递给 cgi 和 cmd 属性时保持未修改。可能还有其他环境变量也有原始值。当 HTML 文件所在的目录对请求很重要时，这可能很有用。

只要可能，最好使用 include SSI 指令而不是 exec 指令，因为当使用此 exec 指令时，安全失败的可能性会增加。

**fsize SSI 指令**

此指令打印指定文件的大小。输出取决于 config SSI 指令的 sizefmt 属性。有两个属性（互斥）可以指定文件，如下所述：**file**

这是一个相对于包含当前 HTML 文件的目录的路径/文件名。

**virtual**

这是一个相对于服务器配置文件中的 DOCUMENT_ROOT 的 %-编码 URL 路径。如果指定不以斜杠 (/) 开头，则表示它是相对于当前 HTML 文档的。

**列表 4-7 包含**了这两个 fsize 属性的示例。它们都将出现在 HTML 页面的输出中。

***列表 4-7.*** 包含 fsize 指令的 HTML 文档

<!DOCTYPE HTML>

<html>



<head>

<title>Example4-4</title>

<meta http-equiv="Content-Type" content="text/html; charset=iso-8859-1" />

</head>

<body id="body">

<h1>Example4-4 - fsize SSI Directive</h1>

<p>以下是一个使用 <i>fsize file=</i> SSI 指令的示例。文件大小应以千字节或兆字节为单位表示。</p>

<!--#config sizefmt="abbrev"-->

<!--#fsize file="./example4-4.html"-->

<p>以下是一个使用 <i>fsize virtual=</i> SSI 指令的示例。文件大小应以千字节或兆字节为单位表示。</p>

<!--#fsize virtual="./example4-4.html"-->

</body>

</html>

![图像 27](img/index-150_1.png)

第四章 使用 ssi 和 Python

图 [4-4] 展示了请求此文档后的浏览器输出。

***图 4-4.** 来自列表 4-7 的输出

fsize 指令的输出将直接显示在输出 HTML 页面中。图 4-4 中的示例使用段落标签包围大小，以便在示例中突出显示。此外，原始 HTML 文件的大小很小，小于 1 千字节，这意味着没有大小限定符。

第四章 使用 ssi 和 Python

**flastmod SSI 指令**

此指令打印指定文件的最后修改时间戳。

输出取决于 config SSI 指令中的 timefmt 属性。有两个属性（互斥）用于指定文件，如下所述：

**file**

这是一个相对于包含当前 HTML 文件的目录的路径/文件名。

**virtual**

这是相对于服务器配置文件中的 DOCUMENT_ROOT 的 %-编码 URL 路径。如果指定不以斜杠 (/) 开头，则表示它相对于当前 HTML 文档。

列表 4-8 包含了 flastmod 属性的示例。它们都将出现在 HTML 页面的输出中。

***列表 4-8.*** 包含 flastmod 指令的 HTML 文档

<!DOCTYPE HTML>

<html>

<head>

<title>Example4-4</title>

<meta http-equiv="Content-Type" content="text/html; charset=iso-8859-1" />

</head>

<body id="body">

<h1>Example4-4 - fsize SSI Directive</h1>

<p>以下是一个使用 <i>fsize file=</i> SSI 指令的示例。文件大小应以千字节或

兆字节为单位表示。</p>

![图像 28](img/index-152_1.png)

第四章 使用 ssi 和 Python

<!--#config sizefmt="abbrev"-->

<!--#fsize file="./example4-4.html"-->

<p>以下是一个使用 <i>fsize virtual=</i> SSI 指令的示例。文件大小应以千字节或兆字节为单位表示。</p>

<!--#flastmod virtual="./example4-4.html"-->

</body>

</html>

图 4-5 展示了请求此文档后的浏览器输出。

***图 4-5.** 来自列表 4-8 的输出

第四章 使用 ssi 和 Python

flastmod 指令的输出将直接显示在输出 HTML 页面中。图 4-5 中的示例使用段落标签包围时间戳，以便在示例中突出显示。时间戳使用默认格式显示。

**include SSI 指令**

此指令打印由属性指向的文件内容。有两个属性（互斥）用于指定文件，如下所述：

**file**

这是一个相对于包含当前 HTML 文件的目录的路径/文件名。

**virtual**

这是相对于服务器配置文件中的 DOCUMENT_ROOT 的 %-编码 URL 路径。如果指定不以斜杠 (/) 开头，则表示它相对于当前 HTML 文档。

列表 4-9 包含了 include 属性的示例。它们都将出现在 HTML 页面的输出中。

***列表 4-9.*** 包含 include 指令的 HTML 文档

<!DOCTYPE HTML>

<html>

<head>

<title>Example4-6</title>

<meta http-equiv="Content-Type" content="text/html; charset=iso-8859-1" />

</head>

<body id="body">

<h1>Example4-6 - include SSI Directive</h1>



<p>以下是一个使用<i>include file=</i> SSI 指令的示例。</p>

<!--#include file="./example4-6a.html"--> 140

![Image 29](img/index-154_1.png)

第四章 使用 ssi 和 Python

<p>以下是一个使用<i>include virtual=</i> SSI 指令的示例。</p>

<!--#include virtual="/html_lib/example4-6b.html"-->

</body>

</html>

图 4-6 展示了请求此文档后的浏览器输出。

***图 4-6.** List4-8*的输出

第四章 使用 ssi 和 Python

包含指令的输出将直接显示在输出 HTML 页面中。你应该确保包含的内容是一个真实的 HTML 片段，而不是整个 HTML 页面。

请注意，使用此指令无法调用脚本。此外，包含的文件可能不包含其他 SSI 指令，因为它们将被忽略。

**额外的 SSI 指令**

在本节中，我们将介绍几个 SSI 指令和概念，因为它们都密切相关。这包括设置指令、可以在您的 SSI HTML 页面中使用的额外变量，以及用于选择要包含在文档中的短语集的条件指令。

请注意，本节中描述的所有指令和变量都可在 Apache 2.4 及更高版本中使用。它们可能在您的 HTTP 服务器上不可用。

**SSI 设置指令**

设置指令用于设置变量的值。然后，这些变量将可用于我们稍后描述的条件指令。以下是一个此指令的示例：

<!--#set var="last_name" value="Ashley"--> 两个属性 var 和 value 分别描述了变量的名称和其分配的值。此外，还有两个仅偶尔使用的属性。它们是解码和解码，用于对传递给变量名称的值进行编码和解码。根据您想要转换到的/从值属性的编码，您可以在这些属性中传递几个值。在使用它们之前，您应该查看 Apache 文档。

第四章 使用 ssi 和 Python

除了将字面字符串赋值给值外，您还可以分配一些额外的变量，我们将在下一节中描述。以下是一个示例：

<!--#set var="modified_date" value="$LAST_MODIFIED"--> 注意变量名称开头的大写美元符号（$）。这表示变量已经存在，应该使用变量的值。如果您需要在值字符串的开头放置字面美元符号，您可以使用反斜杠字符转义美元符号，如下所示：

<!--#set var="amount" value="\$150.00"--> 最后，如果您想在字符串的中间放置变量，应该用大括号包围变量名称，如下所示：

<!--#set var="doc_name" value=" This document is named ${DOCUMENT_NAME}."--> 

最后要注意的一点是不要使用大写字母为变量命名。

Apache 保留在当前列表中添加新变量的权利，并且这些名称将是大写字母。

当前可用的变量名称列表如下：DATE_GMT

这是服务器当前时间戳的 GMT 格式。

DATE_LOCAL

这是服务器当前时间戳的本地格式。

DOCUMENT_ARGS

这与 Cgi 变量 QUERY_STRING 相同。如果没有传递参数，这将是一个空字符串。

DOCUMENT_NAME

这是当前 HTML 文件的文件名。

DOCUMENT_PATH_INFO

这与 Cgi PATH_INFO 变量相同。

( *继续*)

第四章 使用 ssi 和 Python

DOCUMENT_URI

这是主要的 HTML DOCUMENT_URI。在嵌套包含的情况下，这不是嵌套文件的 Uri。

LAST_MODIFIED

这是主要 HTML 文件的最后修改时间戳。

QUERY_STRING_

这是查询字符串的非转义值。

UNESCAPED

USER_NAME

这是主要 HTML 文档所有者的用户名。



所有这些变量都可以在 set 指令中使用，以及所有条件指令。

列表[4-10]展示了所有这些变量的示例。

***列表 4-10.*** 展示如何使用可用变量的 HTML 示例

<!DOCTYPE HTML>

<html>

<head>

<title>Example4-7</title>

<meta http-equiv="Content-Type" content="text/html; charset=iso-8859-1" />

</head>

<body id="body">

<h1>Example4-7 - 可用变量</h1>

<p>以下是一个 DATE_GMT SSI 变量的示例。</p>

"<!--#echo var="DATE_GMT"-->"

<p>以下是一个 DATE_LOCAL SSI 变量的示例。</p>

"<!--#echo var="DATE_LOCAL"-->"

第四章 使用 ssi 和 Python

<p>以下是一个 DOCUMENT_ARGS SSI 变量的示例。</p>

"<!--#echo var="DOCUMENT_ARGS"-->"

<p>以下是一个 DOCUMENT_NAME SSI 变量的示例。</p>

"<!--#echo var="DOCUMENT_NAME"-->"

<p>以下是一个 DOCUMENT_PATH_INFO SSI 变量的示例。</p>

"<!--#echo var="DOCUMENT_PATH_INFO"-->"

<p>以下是一个 DOCUMENT_URI SSI 变量的示例。</p>

"<!--#echo var="DOCUMENT_URI"-->"

<p>以下是一个 LAST_MODIFIED SSI 变量的示例。</p>

"<!--#echo var="LAST_MODIFIED"-->"

<p>以下是一个 QUERY_STRING_UNESCAPED SSI 变量的示例。</p>

"<!--#echo var="QUERY_STRING_UNESCAPED"-->"

<p>以下是一个 USER_NAME SSI 变量的示例。</p>

"<!--#echo var="USER_NAME"-->"

<br/><p>注意：在上述示例中，周围的引号不是变量的一部分。</p>

</body>

</html>

图[4-7]展示了运行此页面的输出。

![图像 30](img/index-159_1.png)

第四章 使用 ssi 和 Python

***图 4-7.*** 列表[4-10]的输出

![图像 31](img/index-160_1.jpg)

第四章 使用 ssi 和 Python

**SSI 条件指令**

SSI 条件指令允许用户在特定条件下指定要包含的 HTML 文本。指令有 if、elif、else 和 endif。这些指令几乎与 C/C++中同名指令的操作方式相同。if 指令指定一个条件，如果条件为真，则将其后的文本包含在文档中。elif 指令指定一个不同的条件，如果之前的 if 或 elif 条件为假，则评估该条件。else 条件在所有先前条件都为假时包含其后的文本。endif 指令结束所有条件文本。

**警告**不要将条件指令与之前记录的 set 指令混合使用。条件指令在 HTML 解析阶段的早期就被评估。set 指令（以及所有其他 SSI 指令）在所有条件指令评估之后的一个更晚的阶段被评估。因此，条件指令无法访问由 set 指令产生的变量。

列表[4-11]展示了这是如何工作的。

***列表 4-11.*** 使用条件指令的示例 HTML 页面

<!DOCTYPE HTML>

<html>

<head>

<title>Example4-8</title>

<meta http-equiv="Content-Type" content="text/html; charset=iso-8859-1" />

</head>

![图像 32](img/index-161_1.png)

第四章 使用 ssi 和 Python

<body id="body">

<h1>Example4-8 - 条件指令</h1>

<p>以下是一个 SSI 条件指令的示例。</p>

<!--#if expr="%{QUERY_STRING} =~ /^name=([a-zA-Z]+)/"-->

<!--#if expr="$1 == 'David'"-->

<p>名字是正确的。</p>

<!--#else -->

<p>名字不正确。</p>

<!--#endif -->

<!--#else -->

<p>管理员缺失。</p>

<!--#endif -->

</body>

</html>

图[4-8]展示了可能的一种输出（取决于调用参数）。

***图 4-8.*** 列表[4-11]的可能输出

</body>

</html>



The URL to run the script shown in Figure 4-8 is as follows: http://www.holmes4.com/book/example4-8.html?name=David. The previous command is the correct way to obtain a positive result from the script. Any other name or not providing one at all will give a negative result.

The syntax of the conditional directive is simple and matches the other directives we have examined so far. There is only a single attribute, and it is used on the if and elif conditional directives. The expr attribute specifies the conditional expression to be evaluated. The syntax of this condition will be explored a little later. If the condition is true, then the text following the directive will be included. The text can include other conditional directives or any of the SSI directives. Text is included until either an elif, else, or endif SSI directive is found. If the expression is false, all the text is skipped until the next conditional directive is found.

If we examine the condition on the if directive, we see that something called the QUERY_STRING is being examined for something on the right side of the expression. The QUERY_STRING is the same as for the CGI scripts.

This is surrounded by %{...} to mark it as a known variable. We will list all the known variables for conditional expressions a little later. The right side of the expression is a regular expression. This expression uses the same syntax as regular expressions in Perl 5.0. The middle operator specifies how the variables on each side are to be evaluated. We will examine all the possible operators a little later.

Table 4-1 describes all the available variables for use by the conditional directives. These are the only variables that can be used by the conditional directives.

The tables that follow are all taken from sources on the Web, and any incorrect information is my mistake.

Chapter 4 Using SSI and Python

***Table 4-1.*** SSI Conditional Directive Variables

**Name**

**Description**

HTTP_ACCEPT

named http request header variable.

HTTP_COOKIE

named http request header variable.

HTTP_FORWARDED

named http request header variable.

HTTP_HOST

named http request header variable.

HTTP_PROXY_CONNECTION

named http request header variable.

HTTP_REFERER

named http request header variable.

HTTP_USER_AGENT

named http request header variable.

REQUEST_METHOD

the http method of the incoming request (e.g., get).

REQUEST_SCHEME

the scheme part of the request’s Uri.

REQUEST_URI

the path part of the request’s Uri.

DOCUMENT_URI

same as REQUEST_URI.

REQUEST_FILENAME

the full local filesystem path to the file or script matching the request, if this has already been determined by the server at the time REQUEST_FILENAME is referenced. Otherwise, such as when used in virtual host context, the same value as REQUEST_URI.

SCRIPT_FILENAME

same as REQUEST_FILENAME.

LAST_MODIFIED

the date and time of last modification of the file in the format 20101231235959, if this has already been determined by the server at the time LAST_MODIFIED is referenced.

SCRIPT_USER

the username of the owner of the script.

SCRIPT_GROUP

the group name of the group of the script.

( *continued*)

Chapter 4 Using SSI and Python

***Table 4-1.*** ( *continued*)

**Name**

**Description**

PATH_INFO

the trailing path name information.

QUERY_STRING

the query string of the current request.

IS_SUBREQ

"true" if the current request is a subrequest, "false" otherwise.

THE_REQUEST

the complete request line (e.g., "GET /index.html HTTP/1.1").

REMOTE_ADDR

the ip address of the remote host.

REMOTE_PORT

the port of the remote host (2.4.26 and later).

REMOTE_HOST

the hostname of the remote host.

REMOTE_USER

the name of the authenticated user, if any (not available during <If>).

REMOTE_IDENT

the username set by mod_ident.

SERVER_NAME

the ServerName of the current vhost.

SERVER_PORT

the server port of the current vhost; see ServerName.

SERVER_ADMIN

the ServerAdmin of the current vhost.

SERVER_PROTOCOL

the protocol used by the request.

DOCUMENT_ROOT



当前虚拟主机的 DocumentRoot。

AUTH_TYPE

配置的 AuthType（例如，“basic”）。

CONTENT_TYPE

响应的内容类型（在<If>期间不可用）。

HANDLER

创建响应的处理程序名称。

HTTP2

如果请求使用 http/2，则为“on”，否则为“off”。

HTTPS

如果请求使用 https，则为“on”，否则为“off”。

（*继续*）

第四章 使用 ssi 和 Python

***表 4-1.*** （*继续*）

**名称**

**描述**

IPV6

如果连接使用 ipv6，则为“on”，否则为“off”。

REQUEST_STATUS

请求的 http 错误状态（在<If>期间不可用）。

REQUEST_LOG_ID

请求的错误日志 ID（参见 ErrorLogFormat）。

CONN_LOG_ID

连接的错误日志 ID（参见 ErrorLogFormat）。

CONN_REMOTE_ADDR

连接的对等 IP 地址（参见 mod_remoteip 模块）。

CONTEXT_PREFIX

告诉您服务器如何使用 Alias 指令（或类似功能，如 mod_userdir）将 URL 路径转换为文件系统路径。

CONTEXT_DOCUMENT_

告诉您服务器如何使用 Alias 指令（或类似功能，如 mod_userdir）将 URL 路径转换为文件系统路径。

TIME_YEAR

当前年份（例如，2010）。

TIME_MON

当前月份（01，...，12）。

TIME_DAY

月份中的当前日期（01，...）。

TIME_HOUR

当前时间的时部分（00，...，23）。

TIME_MIN

当前时间的分钟部分。

TIME_SEC

当前时间的秒部分。

TIME_WDAY

一周中的某一天（从 0 开始表示星期日）。

TIME

日期和时间，格式为 20101231235959。

SERVER_SOFTWARE

服务器版本字符串。

API_VERSION

API 版本日期（模块魔术数字）。

第四章 使用 ssi 和 Python

表 4-1 m](#index_split_001.html#p163)中列出的变量始终应大写指定。

SSI 处理器区分大小写，因此在编写 HTML 时请记住这一点。

除了表 4-1 中列出的变量外，您还可以包括引号中的文本作为常量。常量可以用单引号（'）或双引号（"）包围。

表 4-2 列出了可能在条件指令中使用的所有二元运算符。

***表 4-2.** 条件指令二元运算符* **名称**

**备选方案**

**描述**

==

=

字符串相等

!=

字符串不等

<

字符串小于

<=

字符串小于或等于

>

字符串大于

>=

字符串大于或等于

=~

字符串匹配正则表达式

!~

字符串不匹配正则表达式

-eq

eq

整数相等

-ne

ne

整数不等

-lt

lt

整数小于

-le

le

整数小于或等于

-gt

gt

整数大于

（*继续*）

第四章 使用 ssi 和 Python

***表 4-2.*** （*继续*）

**名称**

**备选方案**

**描述**

-ge

ge

整数大于或等于

-ipmatch

IP 地址与地址/子网掩码匹配

-strmatch

左字符串与右字符串（包含通配符 *, ?, []）给出的模式匹配

-strcmatch

与-strmatch 相同，但不区分大小写

-fnmatch

与-strmatch 相同，但斜杠不被通配符匹配

表 4-3 列出了在条件指令中使用的所有一元运算符。

***表 4-3.** 条件指令一元运算符* **名称**

**描述**

-d

将参数视为文件名。如果文件存在且是目录，则为 true。

-e

将参数视为文件名。如果文件（或目录或特殊文件）存在，则为 true。

-f

将参数视为文件名。如果文件存在且是常规文件，则为 true。

-s

将参数视为文件名。如果文件存在且是常规文件，则为 true。

-L

将参数视为文件名。如果文件存在且是符号链接，则为 true。

-h

将参数视为文件名。如果存在且是符号链接（与-L 相同），则为 true。

（*继续*）

第四章 使用 ssi 和 Python

***表 4-3.*** （*继续*）

**名称**

**描述**

-F

如果字符串是有效的文件，可以通过服务器当前配置的所有访问控制访问该路径，则为 true。这使用内部子请求进行检查，因此请谨慎使用；它可能会影响您服务器的性能。

-U



true if string is a valid URL, accessible via all the server’s currently configured access controls for that path. this uses an internal subrequest to do the check, so use it with care; it can impact your server’s performance.

-A

alias for -U.

-n

true if string is not empty.

-z

true if string is empty.

-T

False if string is empty, "0", "off", "false", or "no" (case insensitive). true otherwise.

-R

same as "%{REMOTE_ADDR} -ipmatch . . .", but more efficient.

At this point, it should be noted that there are no OR or AND operators.

This means that only simple comparisons can be made in an if directive.

Multiple comparisons must be made by nesting if directives.

Table 4-4 lists all the functions available for use in comparisons.

Chapter 4 Using ssi and pYthon

***Table 4-4.** Conditional Directive Functions* **Name**

**Description**

**Notes**

req, http

gets http request header; header names may be

added to the Vary header

req_novary

same as req, but header names will not be added to

the Vary header

resp

gets http response header (most response headers

will not yet be set during <If>)

reqenv

Looks up request environment variable (as a shortcut, ordering v can also be used to access variables)

osenv

Looks up operating system environment variable

note

Looks up request note

ordering

env

returns first match of note, reqenv, osenv

ordering

tolower

Converts string to lowercase

toupper

Converts string to uppercase

escape

escapes special characters in %hex encoding

unescape

Unescapes %hex-encoded string, leaving encoded

slashes alone; return empty string if %00 is found

base64

encodes the string using base64 encoding

unbase64

decodes base64-encoded string; returns truncated

string if 0x00 is found

md5

hashes the string using Md5, then encodes the hash

with hexadecimal encoding

sha1

hashes the string using sha1, then encodes the hash

with hexadecimal encoding

( *continued*)

Chapter 4 Using ssi and pYthon

***Table 4-4.*** ( *continued*)

**Name**

**Description**

**Notes**

file

reads contents from a file (including line endings, restricted when present)

filemod

returns last modification time of a file (or 0 if file restricted

does not exist or is not a regular file)

filesize

returns size of a file (or 0 if file does not exist or is restricted

not a regular file)

The functions marked “Restricted” in the final column are not available in some modules like mod_include.

The functions marked “Ordering” in the final column require some consideration for the ordering of different components of the server. You should remember that the if directive is evaluated early in the response processing.

The following are some sample if directives to give you an idea of what is possible:

<!-- Compare the host name to example.com -->

<!--#if %{HTTP_HOST} == 'example.com' -->

<!-- Force text/plain if requesting a file with the query string contains 'forcetext' -->

<!--#if %{QUERY_STRING} =~ /forcetext/ -->

<!-- Check a HTTP header for a list of values -->

<!--#if %{HTTP:X-example-header} in { 'foo', 'bar', 'baz' } -->

<!-- Check an environment variable for a regular expression, negated. -->

<!--#if ! reqenv('REDIRECT_FOO') =~ /bar/ -->

<!-- Check against the client IP -->

<!--#if -R '192.168.1.0/24' -->

<!-- Function example in boolean context -->

<!--#if md5('foo') == 'acbd18db4cc2f85cedef654fccc4a4d8' --> **Summary**

Using SSI can be as easy or complicated as you want to make it. While it does not fit every situation, it is a useful tool for easing your web server maintenance. Used under the right circumstances, it can make everything easier.

This chapter has introduced all the concepts needed to make SSI work for you whatever your needs. Just remember that the main SSI directives are evaluated after the SSI conditional directives.

**CHAPTER 5**

**Using Flask and Jinja**

Flask and Jinja are the main two components of a Python system to manage a dynamic website. This system has similarities to other systems like Django. All of these systems consist of a web server and two Python components—a management component and a dynamic web page component. The idea behind this system is that the website should not be constrained to only one way of solving a problem. The designer should be able to choose the components that work for their situation.

Depending on the needs, other components could be added into the mix. These might be components such as a database, a document management system, a video playback system, or any other component to manage something connected to a computer. Of course, most website designers would prefer that any system connected to the website had a Python interface. But if a Python interface is not available, other drivers could be used, provided that Python interfaces could be developed.

All of this means a website designer has choices. Countless successful websites have been designed that utilize these components. Obviously, website designers have embraced the choices that have been provided by utilizing these components. But there are drawbacks. This chapter will examine the advantages and the disadvantages of using Flask and Jinja as well as suggest some solutions for the weaknesses you will encounter.

This chapter is divided into two major sections. In the first section, you will learn about the Web Server Gateway Interface (WSGI) and Flask components and how to install and use them. In the second section, I will demonstrate the Jinja2 template component and how to create dynamic web pages.

© David Ashley 2020

D. Ashley, *Foundation Dynamic Web Pages with Python*,

[`doi.org/10.1007/978-1-4842-6339-6_5`](https://doi.org/10.1007/978-1-4842-6339-6_5#DOI)

Chapter 5 Using Flask and JinJa

**WSGI and Flask**

WSGI and Flask are two components that work together to provide a powerful mechanism to create and manage dynamic web pages. In this section, I will discuss how to install and test each component. Our test system in this chapter uses Fedora Linux and the Apache HTTP Server, which are pretty common in the real world. But if your system runs a different operating system or web server, the instructions will be different.

I will try to provide options for you in that case, but they may not be complete.

The Flask component requires that WSGI be installed to work at all. So, our first examples will involve installing and testing WSGI.

**Installing and Testing WSGI**

WSGI can be installed in two ways. Your operating system may provide an installable package for WSGI, or you may have to install the latest WSGI source code and compile it yourself. In both cases, you will still need to configure it using the web server configuration file, which we will discuss a little later in the chapter.

If your operating system provides a WSGI package, I highly recommend that you install and use that package since it is already compiled specifically for your operating system. For Windows users, your only real option for a web server is Apache. The source for WSGI assumes that Apache and its development environment are already installed on your system. You have the choice of downloading the source or installing a prebuilt version via pip.

To install using pip, run the following command:

pip install mod_wsgi

Chapter 5 Using Flask and JinJa

This will install the latest release of mod_wsgi, so all you have left is to configure it in the Apache configuration file. There are more complete instructions a[t https://pypi.org/project/wsgi.](https://pypi.org/project/wsgi)



如果你的系统有可安装的 mod_wsgi 软件包，你应该使用它，只要它符合你的要求。我们的测试系统是一个运行 Apache 2.4 和 Python 3.6 的 64 位 Fedora 系统。你应该确保你尝试使用的 Python、Web 服务器和 mod_wsgi 的版本之间是兼容的。在 Fedora 上这很简单，因为有一个可安装的软件包可用。要在 Fedora 上安装 mod_wsgi，请使用以下命令：

sudo dnf install python3-mod_wsgi

这将安装 mod_wsgi 模块，使其可以被 Apache 使用。在此之后，我们仍然需要为 Apache Web 服务器配置它。安装后，你应该确保已经完成了一些配置。首先，确保以下文件已经创建（仅限 Linux）：

/etc/httpd/conf.modules.d

此文件将确保 WSGI 模块已安装到 Apache 中。接下来，你需要在主服务器线程配置文件或位于 /etc/httpd/conf.d 的虚拟服务器文件上执行一些手动配置。WSGI 的配置看起来像这样：WSGIScriptAlias /wsgitest /pub/www/holmes4/docroot/wsgitest/

wsgitest.wsgi

<Directory "/pub/www/holmes4/docroot/wsgitest"> Require all granted

</Directory>

第五章 使用 Flask 和 JinJa

第一行指定了要运行的 Python 脚本。关于这一行，我们需要了解很多，因为它对要运行的脚本有很大影响。第一个参数，/wgitest，有两个功能，提供了将调用脚本的部分 URL。第二个参数指定了要运行的 WSGI Python 脚本的位置和名称。关于此参数有两个需要注意的事项。首先，指定的位置不必在主 Web 服务器文件系统中。它可以在文件系统的任何位置。第二点是，Python 脚本的名称可以是任何你想要的，只要它有一个 .wsgi 扩展名。另一个要点是，文件的名称不需要与第一个参数匹配。再次，它可以命名为任何你想要的。我们的示例使用了相同的名称以保持简单，但你不必遵循此约定。

接下来的三行配置了 Python 脚本所在的目录的服务器权限。显示的权限需要指定，无论你的位置是否在 Web 服务器文件系统中。

我们需要讨论的最后一项在这个示例中并不明显。你可以有任意多的 WSGIScriptAlias 行。这些行可能使用相同的位置或不同的位置。只需记住，每个位置都需要一个 Directory 规范来赋予它们适当的权限。

一旦你完成了 WSGI 的完整配置，你应该重新启动你的服务器以使其生效。现在我们需要创建一个测试 Python 脚本来测试我们的配置。在我们的情况下，我们需要在 Web 服务器主文件系统的根目录下创建 wgitest 目录。现在我们需要创建我们的 wsgitest.wsgi 脚本文件。我们的 wsgitest.wsgi 脚本看起来像 Listing 5-1.

***列表 5-1.*** wsgitest.wgsi

import sys

import os

def application(environ, start_response):

status = '200 OK'

第五章 使用 Flask 和 JinJa

output = ''

output += "sys.version = %s\n" % repr(sys.version) output += "sys.prefix = %s\n" % repr(sys.prefix) output += "path = %s\n" % os.environ['PATH']

output += "REQUEST_METHOD = %s\n" % environ['REQUEST_METHOD']

name = 'SCRIPT_NAME'

if name in environ:

output += name + " = %s\n" % environ[name]

else:

output += name + " =\n"

name = 'PATH_INFO'

if name in environ:

output += name + " = %s\n" % environ[name]

else:

output += name + " =\n"

name = 'QUERY_STRING'

if name in environ:

output += name + " = %s\n" % environ[name]

else:

output += name + " =\n"

name = 'CONTENT_TYPE'

if name in environ:

output += name + " = %s\n" % environ[name]

else:

output += name + " =\n"

name = 'CONTENT_LENGTH'

if name in environ:

output += name + " = %s\n" % environ[name]

else:

output += name + " =\n"



output += "SERVER_NAME = %s\n" % environ["SERVER_NAME"]

第五章 使用 Flask 和 Jinja

output += "SERVER_PORT = %s\n" % environ["SERVER_PORT"]

output += "SERVER_PROTOCOL = %s\n" % environ["SERVER_PROTOCOL"]

(v1, v2) = environ["wsgi.version"]

output += "wsgi.version = %s\n" % str(v1) + '.' + str(v2) output += "wsgi.url_scheme = %s\n" % environ["wsgi.url_scheme"]

output += "wsgi.multithread = %s\n" % environ["wsgi.

multithread"]

output += "wsgi.multiprocess = %s\n" % environ["wsgi.

multiprocess"]

output += "wsgi.run_once = %s\n" % environ["wsgi.run_once"]

response_headers = [('Content-type', 'text/plain'),

('Content-Length', str(len(output)))]

start_response(status, response_headers)

return [output.encode('utf-8')]

关于这个列表，我们需要讨论几个事项。首先，这是一个 Python 文件，但文件顶部没有 #!/usr/bin/python 的指定。由于 WSGI 只能调用 Python 脚本，所以不需要这个指定。接下来要注意的是，文件中包含的单个函数名为 application。这是 WSGI 将调用的唯一函数名。脚本没有主行语句，只有一个函数。

函数的主体创建了 HTML 页面的主体。在我们的例子中，我们只是返回一些文本，所以我们没有将其包含在任何 HTML 格式化中。

接下来，我们需要查看函数的最后三个语句。

第一个语句构建了网页的响应头。在许多情况下，这被放置在响应请求者的顶部。WSGI 提供了将必要的响应头传递回调用者的功能。下一个语句调用了该功能。要注意的主要事情是我们提供了响应的长度。通常我们不会填写这个条目，因为我们响应的是一个 HTML 文件。由于我们的是一个文本文件，我们需要明确提供这个条目。否则，网络浏览器解析器将无法确定文件在哪里结束。如果是 HTML，解析器会在找到 </html> 标签时停止解析。

最后一行返回了脚本中先前构建的响应。请注意，我们必须对响应进行编码。这可能是一个你从未见过的奇怪要求。但 WSGI 只接受编码的响应，不接受纯文本。此外，请注意，返回的响应被括号包围，这样编码的字符串就可以作为一系列字节返回。

**重要** 没有人会理智地创建原生的 Wsgi 网页。WSGI 是其他系统（如 Flask、django 等）的基础。前面的例子只是一个简单的测试，以确保 Wsgi 正如预期那样工作。

你可以通过以下 URL 在你的网络浏览器中运行此脚本：

[`www.holmes4.com/wsgitest`](http://www.holmes4.com/wsgitest)

只需将你的网络服务器名称和 WSGI 应用程序名称替换到前面的命令中。

图 5-1 显示了 Python 脚本在列表 5-1 中的输出。

![Image 33](img/index-178_1.jpg)

第五章 使用 Flask 和 Jinja

***图 5-1.*** wsgitest.wsgi Python 应用程序的输出* 图 5-1 给出了 WSGI 脚本可用的环境条目的一些想法。如你所见，它相当有限，但确实有一些有用的信息。Flask 环境有大量的附加值可用，这就是为什么你想要将其用作你的应用程序环境而不是原生 WSGI。

**安装和测试 Flask**

Flask 是一个通常不在你的操作系统仓库中可用的 Python 模块。你必须自己安装它。这实际上很容易，只需要一个命令就可以安装，如下所示：sudo pip install flask

请注意，如果你不以 root 身份安装或没有使用 sudo 前缀命令，库将被安装到 Linux 的 /usr/local/lib64/python3.8/

site-packages。不幸的是，这个位置 *不可用* 给在 Web 服务器内部运行的程序，所以 Flask 不可用。如果你遇到这个问题，有两个选择可用。你可以将库从当前位置复制或移动到 /usr/lib64/python3.8/

site-packages，或者你可以创建指向该位置的包的链接。

需要注意的是，前面路径中的 Python 版本可能不匹配你的 Python 版本。如果是这样，只需相应地更改路径。

Windows 用户不会遇到这个问题。

一旦安装的库在正确的目录中，安装就完成了。为了使 Flask 正常工作，你需要在 Apache 中执行几个额外的步骤。

就像我们需要配置 WGI 以供 Apache 使用一样，我们还需要为 Flask 执行类似的步骤。第一步是向 Apache 配置文件中添加一行新内容。

WSGIScriptAlias /flasktest /pub/www/holmes4/docroot/wsgitest/

flasktest.wsgi

这应该对你来说很熟悉，因为它与 Apache 配置文件中的 WSGI 条目具有类似的格式。只需在类似 WSGI 的行之前或之后添加此行。

接下来，我们需要创建前面行中指定的 flasktest.wsgi 文件。列表 5-2 显示了应该放入该文件的内容。

***列表 5-2.*** flasktest.wsgi 文件内容 import logging

import sys

logging.basicConfig(stream=sys.stderr)

sys.path.insert(0, '/pub/www/holmes4/docroot/wsgitest/') from flasktest import app as application

application.secret_key = 'flask test on apache 2.4'

第五章 使用 Flask 和 Jinja

如你所见，这不是主程序。这是你的真实 Flask 应用程序的设置信息。sys.path.insert() 函数是我们真实的 Python 程序所在的位置。下一个语句导入了我们的应用程序文件（尚待创建）及其使用的函数。

最后一行注册了应用程序的密钥。这个字符串可以是任何你想要的内容，只要它不为零长度。我们使用要执行的 Python 应用程序的简短描述。检查此文件应揭示你的程序可以位于任何位置。你所要做的只是更改 sys.path.insert() 语句中的位置。

关于此文件需要注意的是，它不会调用注册的函数。Flask 会为你这样做，原因与它被拆分为两个文件相同。这保护了你的应用程序免受 Flask 环境中毒的影响，因为它是从 Flask 调用的。你的程序将有自己的变量空间，不会与 Flask 共享。

最后，我们需要执行的最后任务是创建我们的实际程序。

列表 5-3 显示了我们将用于确保 Flask 正确运行的简单测试程序。

***列表 5-3.*** flasktest.py 文件内容 from flask import Flask

app = Flask(__name__)

@app.route("/")

def hello():

return "Hello world!"

@app.route("/second")

def hello2():

return "Hello second!"

第五章 使用 Flask 和 Jinja

哇，这就是全部吗？是的。事实上，它比表面看起来更复杂。

实际上包含了两个可从浏览器命令行调用的可执行函数。第一个函数可以用以下浏览器命令调用：

[`www.holmes4.com/flasktest`](http://www.holmes4.com/flasktest)

这将导致返回的 "Hello world!" 字符串出现在浏览器中。第二个函数可以按以下方式调用：

[`www.holmes4/com/flasktest/second`](http://www.holmes4/com/flasktest/second)

这将导致返回的 "Hello second!" 字符串出现在浏览器中。如果这两个调用都有效，那么你就成功地创建了你第一个 Flask 应用程序。

调用应用程序的 URL 由三个部分组成。




第一部分是 Web 服务器的名称。下一部分是调用应用程序的名称。最后一部分是可选的，指定要调用的不同函数，在我们的例子中是 hello2 函数。所有这些信息都由每个函数之前出现的@app.route()装饰器指定。这允许你在应用程序中包含多个函数，所有这些函数都可以从 flasktest 基本名称中访问。装饰器取代了 flasktest.wsgi 文件中的应用程序名称。

Flask 提供了很多功能，我们还没有涉及到。在我们到达那里之前，我将向你展示如何使用 Flask 构建一个漂亮的 HTML 页面。为了节省时间，我将展示一些 CGI 程序可以非常容易地转换为 Flask。为了做到这一点，我们将把 Listing 3-8 to 运行在 Flask 下。

我们需要对 Listing 3-8 we 进行更改的唯一之处在于将整个程序放在 flasktest.py 文件中的一个函数下。这使得文件顶部看起来如下：

```python
from flask import Flask

import os, time, string

app = Flask(__name__)

Chapter 5 Using Flask and JinJa

@app.route("/")

def hello():
    return "Hello world!"

@app.route("/second")

def hello2():
    return "Hello second!"

@app.route("/pictures")

def hello3():
```

正如你所看到的，我们只是添加了一个新函数来包含新的应用程序。接下来，我们需要修改获取 DOCUMENT_ROOT 的代码。这个 CGI 值在 Flask 环境中不可用。如果你需要像这个程序一样使用它，那么你必须从 Python 脚本的当前位置推断它。由于我们的 Flask 程序位于 Web 文件服务器文件系统中，我们可以通过从 __file__ 变量中移除程序文件名及其包含它的目录来获取 DOCUMENT_ROOT，从而得到 Web 服务器文件系统的根位置。以下代码片段显示了我们是如何做到这一点的：

```python
# 获取 html_lib 目录的文档基础
(docroot, tail) = os.path.split(__file__) # 移除文件名
(docroot, tail) = os.path.split(docroot) # 移除第一个目录
html_lib_path = docroot + '/html_lib/'
```

我们需要做的最后一个更改是 Python 脚本中的最后一句话。我们不是直接将 HTML 写入浏览器客户端，而是将其返回给 Flask，然后 Flask 会为我们写入它。

```python
# 返回替换后的行
return html
```

![Image 35](img/index-184_1.jpg)

Chapter 5 Using Flask and JinJa

这就是我们需要更改的全部。我们现在应该有一个功能齐全的 Flask 程序，它具有与原始 CGI 程序相同的功能和显示图形。

**警告**要从浏览器执行程序，您首先必须重新启动您的 Web 服务器。否则，Flask 将不知道 flasktest.py 文件中有一个新函数。原因在于 Flask 在 Web 服务器启动时检查通过 web 服务器配置文件中的 WSGIScriptAlias 注册的每个文件。如果你向由 Wsgi 控制的文件中添加一个新的 Python 函数，那么它将直到你重新启动 Web 服务器才会被发现。

**Jinja2**

Jinja2 是一个 Python 模块，它几乎可以在任何文本文件中执行文本替换。它可以处理纯 ASCII、HTML、CSV 以及几乎所有类型的文本文件。它是 Python 可用的文本替换框架家族中的一员。所有这些框架都有优点和缺点，但不可否认的是，它们可以提高你的应用程序开发。由于 Jinja2 与 Flask 一起安装，因此它是 Flask 的合理选择。既然你已经有了它，你不妨利用它。

文本替换框架背后的想法是将程序的显示部分与代码逻辑分开。这是一种现代的软件开发方法。虽然当开发软件时这是一个很好的方法，但有时需要实际的方法来真正使某物工作。这对于所有试图做更多事情而不仅仅是简单文本替换的文本替换程序来说都是真实的。

Python 字符串模块执行简单的文本替换，交换一个值与另一个值。我们已经在之前讨论的 CGI 示例中使用了它。但在更复杂的情况下，我们有重复的信息，我们需要一个更强大的替换机制。这对于需要显示一行又一行的类似数据的数据库信息来说尤其如此。使用简单的文本替换机制来完成这项工作将非常困难。但使用更强大的机制，我们实际上可以在源文件中编写循环来替换数据库表中的多行。这对于那种类型的数据是一个巨大的生产力工具。

但首先，让我们看看一个简单的文本替换机制示例。Listing 5-4 shows Flask 和 Jinja2 的联合力量。

***Listing 5-4.*** 一个简单的 Flask 和 Jinja2 示例

```python
from flask import Flask, render_template

app = Flask(__name__)

@app.route('/')

@app.route('/<name>')

def hello(name=None):
    return render_template('hello.html', name=name)
```

这个简单的程序有很多内容，其中大部分并不明显。首先，我们导入了另一个名为 render_template 的模块。这是一个 Jinja2 模块，它接受一个模板名称和一些额外的参数，指定用于在模板中进行替换的变量和值。这显示在程序的最后一行。

但你可能会问，“模板在哪里？”默认情况下，Jinja2 模板位于名为 templates 的子目录中，该目录位于包含程序的目录下方。我们将在 Listing 5-5.中展示这个模板。

接下来的部分是函数的两个装饰器语句。第一个是我们之前见过的，不需要解释。第二个装饰器在大于和小于符号内有一个额外的奇怪条目。这指定名称是可选的。这意味着它可能或可能不会出现在调用命令中。因此，浏览器命令行可能有以下两种形式之一：

[`www.holmes4.com/jinjatest/`](http://www.holmes4.com/jinjatest/)
[`www.holmes4.com/jinjatest/David`](http://www.holmes4.com/jinjatest/David)
```



第二个示例在末尾附加了一个名称。模板包含逻辑以确定是否提供了名称，并相应地做出响应。

函数声明使得名称有一个默认值。我们使用 None 作为默认值，但我们可以指定一个默认名称。

最后一条语句调用要渲染的模板，并添加模板所需的额外值，以替换模板中的必要变量。

因此，让我们检查模板，以便我们可以看到所有这些是如何组合在一起的。

***列表 5-5.*** 简单 Flask 和 Jinja2 示例模板

<!doctype html>

<title>Hello from Flask</title>

{% if name %}

<h1>Hello {{ name }}!</h1>

{% else %}

<h1>Hello, World!</h1>

{% endif %}

这只是足够多的 HTML，以展示所有这些功能是如何工作的。

我们感兴趣的语句是那些用 {% ... %} 和 %} 包围的语句。这些不是 HTML；相反，它们是给 Jinja2 的指令。第一个语句检查变量 name 是否有值（除了 None）。如果有，则在下一次 HTML 语句中包含它。下一个 Jinja2 语句是测试的 else 部分。如果 else 条件为真，则包含后续的 HTML 语句。最后一个 Jinja2 语句结束测试块。

在 Jinja2 块的 true 部分，我们看到一个用 {{ expression }} 包围的语句。这包含一个将被评估并包含在输出中的表达式。

![图像 36](img/index-187_1.jpg)

第 5 章 使用 Flask 和 JinJa

图 [5-2] 显示了当在浏览器命令行中包含名称时发送到浏览器的输出。

***图 5-2.*** 简单 Flask 和 Jinja2 示例的输出* 如您所见，在命令行中包含名称将输出从“Hello World!”更改为“Hello David!”这是一个强大的机制，允许您使用单个 HTML 页面为所有用户服务。

Jinja2 提供了四种主要类型的语句可供您使用。这些列在这里：

{% ... %} 用于语句

{{ ... }} 用于表达式

{# ... #} 用于注释

# ... ##

用于行语句

语句类似于 Python 语句。我们将在下一个示例中看到这种语句的示例。

表达式类似于 Python 表达式。

注释语句只是注释。它们将不会包含在 HTML 输出中。

行语句用于单行语句。强烈建议您不要使用这种类型的语句，因为它通常会使不熟悉 Jinja2 的人感到困惑。

Jinja2 可以创建许多表达式和循环。它们都在网站上进行了文档记录[a t https://jinja.](https://jinja.palletsproject.com/en/2.11.x/)

[palletsproject.com/en/2.11.x/](https://jinja.palletsproject.com/en/2.11.x/)。

我们的下一个示例要稍微详细一些（列表 5-6）。它展示了如何在输出行数未知时显示数据库查询的结果。为了使事情简单，实际的数据库查询没有包括，只包括输出。

***列表 5-6.*** 从 flask 导入 Flask，render_template

from jinja2 import Template, Environment, PackageLoader, select_autoescape

import os, time

app = Flask(__name__)

def get_rows():
    rows = list()
    rows = ["DEPTNO DEPTNAME MGRNO ADMRDEPT
    LOCATION ",
    "------ --------------------------------- --------------",
    "A00 SPIFFY COMPUTER SERVICE DIV. 000010 A00 -",
    "B01 PLANNING 000020 A00 -",
    "C01 INFORMATION CENTER 000030 A00 -",
    "D01 DEVELOPMENT CENTER - A00 -",
    "D11 MANUFACTURING SYSTEMS 000060 D01 -",
    "D21 ADMINISTRATION SYSTEMS 000070 D01 -",
    "E01 SUPPORT SERVICES 000050 A00 -",
    "E11 OPERATIONS 000090 E01 -",
    "E21 SOFTWARE SUPPORT 000100 E01 -",
    "F22 BRANCH OFFICE F2 - E01 -",
    "G22 BRANCH OFFICE G2 - E01 -",
    "H22 BRANCH OFFICE H2 - E01 -",
    "I22 BRANCH OFFICE I2 - E01 -",
    "J22 BRANCH OFFICE J2 - E01 -",
    "",
    " 14 record(s) selected."]
    return rows

@app.route('/')
def department(name=None):
    # 创建可替换的内容
    pagedict = dict()
    title = 'Table Display'
    title1 = 'Department Table'
    pagedict['title'] = 'Table Display'
    titleleft = 'Department Table'
    asctime = time.asctime()
    parts = asctime.split()
    year = parts[4]
    rows = get_rows()
    # 获取模板并进行替换
    html = render_template('jinjatest2.html', rows=rows,
    title=title, \
    titleleft=titleleft, title1=title1,
    year=year)



# 返回替换后的行

return html

第五章 使用 Flask 和 Jinja

`get_rows()` 函数返回要显示的数据库行。

通常这包括从数据库中查询和获取行，但我们不想用这本书没有真正涉及的内容来弄乱列表。

`department()` 函数是我们主要的函数。它很简单。它收集一些替换变量和行数据。然后它调用 `render_template()` Jinja2 函数来渲染模板。最后，它将渲染的 HTML 返回给 Flask。

模板文件也存储在 `templates` 目录中，该目录位于包含 Python 程序的目录下方。

模板本身与之前看到的 HTML 类似，只是多了替换变量（见列表 5-7）。

***列表 5-7.*** 列表 5-6 的 HTML 模板

```html
<!DOCTYPE html>

<html>

<head>

<title>{{ title }}</title>

<meta http-equiv="Content-Type" content="text/html; charset=iso-8859-1" />

<link rel="stylesheet" type="text/css" href="/css/example2-2.css" />

</head>

<body>

<!-- 开始头部 -->

<div id="header">

<!-- 开始图片列 -->

<div id="header-left">

<a href="/"><img src="/images/Dora.jpg" alt="Holmes4" /></a>

<br />图片由 W.David Ashley 提供

第五章 使用 Flask 和 Jinja

</div>

<!-- 开始标题列 -->

<div id="header-right"><h1>{{ title1 }}</h1>

</div>

</div>

<!-- 开始页面菜单 -->

<div id="pagemenu">

<!-- 开始左侧标题列 -->

<div id="pagemenu-left">{{ titleleft }}</div>

<!-- 开始页面菜单列 -->

<div id="pagemenu-right"><a href="/">&nbsp;首页&nbsp;</a>&nbsp;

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

<pre>{% for row in rows %}{{ row|e }}<br/>{% endfor %}</pre>

</div>

<!-- 开始页脚 -->

<div id="footer">

<div id="footer-data">

第五章 使用 Flask 和 Jinja

<img alt="由 Apache 支持" src="/images/apache_pb.png" />

<br />&#169; 版权所有 2010-{{ year }} W. David Ashley. 保留所有权利。

</div>

</div>

</body>

可替换的变量与之前示例中使用的语法相同。然而，查询行显示是新的，需要解释。

表达式 `{% for row in rows %}` 是一个循环表达式。它遍历每一行数据，其语法应该对你来说很熟悉，因为它源自 Python。下一个表达式 `{{ row|e }}` 在每次循环迭代中显示一行数据。下一个表达式 `{% endfor %}` 结束循环。

要调用此示例，请使用以下浏览器命令：

[`www.holmes4.com/jinjatest2`](http://www.holmes4.com/jinjatest2)

此命令将生成一个格式化的 HTML 页面，输出以良好的显示方式呈现。

为了确认循环按预期工作，浏览器中的输出如图 5-3 所示。

![图像 37](img/index-193_1.png)

第五章 使用 Flask 和 Jinja

***图 5-3.*** 列表 5-6 和 5-7 的输出

输出正如我们所预期的那样。这显示了 Jinja2 的真正威力，我们不需要更改程序或 HTML，就可以在我们的 HTML 页面中适应不同数量的数据。

使用 Jinja2 时可能会遇到一个或两个“陷阱”。首先，我们必须将 HTML 菜单硬编码到 HTML 页面中。这样做的原因是 Jinja2 的默认行为是转义文档中替换的任何文本。如果我们尝试将 HTML 标签插入到模板中，那么它们将被转义（GT 和 LT 符号将被替换）。因此，我们的菜单不仅看起来很奇怪，而且根本无法工作。这种行为可以更改，但只能全局更改。

另一个问题与行显示有关。你应该注意，循环的所有表达式都出现在一行上，循环内部只有一个 `<br/>` 标签。如果您不以这种方式格式化，您将在每行实际输出之间不可避免地出现空白行。所有关于此循环结构的文档都显示每个指令在单独的行上，这总是在输出中产生不想要的额外空白行。

**总结**

Flask 和 Jinja2 的组合是小型和大型项目的一个非常好的生产力工具。Jinja2 中可用的丰富内置函数和格式化选项为几乎每个可能遇到的问题提供了解决方案。Jinja2 可用的表达式和函数数量以及可用的扩展使开发环境变得强大，可以创建有用的网络界面。

然而，您可能会发现可用的表达式违反了一些面向对象编程（OOP）的方面，特别是将数据显示与程序逻辑分离的原则。在 HTML 中使用表达式是违反此原则的明显表现。

但是，如果您能接受这些缺点，Flask 和 Jinja2 可能是您情况下的可接受解决方案。我敦促您调查网站 [`palletsprojects.com/p/flask/ 和`](https://palletsprojects.com/p/flask/) [https://](https://palletsprojects.com/p/jinja/) [palletsprojects.com/p/jinja/](https://palletsprojects.com/p/jinja/)，以了解更多关于这两个强大的 Python 扩展的信息。

**第六章**

**Django**

Django 是一个流行的网络开发环境，类似于 Flask，但有一些不同之处。在某些情况下，这些差异是显著的。例如，Django API 是一个完整的机制，用于管理包括数据库和模板在内的所有部分。

另一方面，Flask 允许您使用这些部分的本地 API，因此为您提供了更多解决问题的选择。但是，如果您正在使用 Django 支持的部分，那么这就是您想要使用的开发环境。

在本章中，我将突出显示出现的差异。

**Django 和 WSGI**

可以使用 pip 或从您的操作系统存储库安装 Django。以下显示了 pip 命令：

```bash
pip install django
```

这将安装 Django 的最新版本。然而，这可能不与您的 Web 服务器或安装的 WSGI 版本兼容。

在安装任何东西之前进行检查，以免以后需要替换它。

强烈建议，如果可能，您应从您的操作系统发行版存储库安装 Django。这将确保 WSGI 和 Django 版本可以一起工作。

© David Ashley 2020

D. Ashley, *使用 Python 建立动态网页基础*，

[`doi.org/10.1007/978-1-4842-6339-6_6`](https://doi.org/10.1007/978-1-4842-6339-6_6#DOI)

第六章 Django

Django 需要对 Web 服务器配置文件进行一些更改。以下是需要添加到配置中的更改：

```plaintext
WSGIPythonPath /pub/www/holmes4/mysite
WSGIScriptAlias /django /pub/www/holmes4/mysite/mysite/mysite.wsgi
<Directory "/pub/www/holmes4/mysite"> Require all granted
</Directory>
```

前面的语句与 Flask 所需的语句类似。第一个语句指向存储您的 Django 模块的目录。在这里要小心，因为 WSGIPythonPath 语句只能放在 Web 服务器的主配置中。它不能出现在虚拟服务器配置块中。这意味着如果您正在运行多个虚拟服务器，那么它们 *必须* 共享相同的模块目录。

这可能会成为一个大问题，因为它允许代码在网站之间共享。

因此，在使用 Django 和虚拟 Web 服务器时，请务必在规划时小心谨慎。



WSGIScriptAlias 语句指定了您网站的 WSGI 配置文件。在大多数情况下，此文件不应更改。它告诉 WSGI 您的应用程序名称，通常为 application。

您还应注意添加到脚本别名根部的 django 名称。这个名称是什么并不重要。实际上，您甚至可能根本不需要前缀名称。我们使用一个是因为我们在我们的 Web 服务器上同时有 Flask 和 Django 应用程序，这可以防止两个环境之间的名称冲突。

Directory 块指定了模块目录的访问权限。如果您的模块位于基本 Web 服务器目录之外，这一点尤为重要。

对于 Django，Web 服务器上不需要安装任何内容。只需确保您使用的 Django 版本与您使用的 WSGI 版本兼容。

第 6 章 Django

**配置和测试 Django**

虽然您可以使用 Django 虚拟测试环境来创建您网站的模块，但您也可以轻松手动创建它。如果您这是第一个 Django 应用程序，建议您使用 Django 虚拟环境来创建您的第一个模块。您可以使用以下命令：django-admin.py startproject mysite

您应该从您想要放置此模块的位置运行此命令。不要过于担心您放置的位置，因为您完成时将将其移动到永久位置。当命令完成后，当前目录中应创建以下结构：mysite

manage.py

mysite

__init__.py

asgi.py

settings.py

urls.py

mysite 目录名称来自 django-admin.py 命令行上的最后一个参数。您可以随意将其更改为您想要用于模块的名称。

manage.py 文件是您的模块网站的命令行管理脚本。您可以使用此脚本执行多项操作。只需在命令行上键入脚本名称，不添加任何参数，即可发现可用的可能功能。

asgi.py 文件是 WSGI 的配置文件。除非在特殊情况下，否则此文件不应更改。在任何情况下，当您部署此模块时，您都需要重命名该文件。当我们为生产部署它时，我们将文件重命名为 mysite.wsgi。此名称与我们在上一节 WSGIScriptAlias 语句中使用的 Web 服务器配置文件中的名称相匹配。

settings.py 文件包含用于此模块的设置。其中一些设置在您将模块部署到 Web 服务器时需要修改。

urls.py 文件很重要。每次您创建一个从浏览器命令行调用的新函数时，您都需要向此文件添加一行新内容。此文件将浏览器上的名称与要调用的函数匹配。这与 Flask 不同，Flask 要求为模块中要调用的每个函数都使用 WSGIScriptAlias 语句。这将此功能放置在单个 Python 文件中，以便不会弄乱 Web 服务器配置文件。并且它防止在您想要添加/删除/修改 Django 模块中的函数时修改 Web 服务器配置文件。

为了测试我们的配置，我们需要构建经典的“Hello World”函数，以便它可以由浏览器显示。我们需要的第一个文件是包含我们的可调用函数的 Python 文件（见 6-1）。

***列表 6-1.*** views.py 文件

from django.http import HttpResponse

def hello(request):

return(HttpResponse("Hello World!"))

由于这只是一个测试，我们的脚本很简单。我们只想确保远程浏览器可以连接并显示 hello 函数的结果。

接下来，我们需要让服务器知道函数所在的位置。这是在 urls.py 文件中完成的。文件的原始内容显示在列表[6-2]中，以下是我们所做的修改。

第 6 章 Django

***列表 6-2.*** urls.py 文件的原始内容

"""mysite URL 配置



The `urlpatterns` list routes URLs to views. For more information please see:

https://docs.djangoproject.com/en/3.0/topics/http/urls/

Examples:

Function views

1\. Add an import: from my_app import views

2\. Add a URL to urlpatterns: `path('', views.home, name='home')`

Class-based views

1\. Add an import: from other_app.views import Home

2\. Add a URL to urlpatterns: `path('', Home.as_view(), name='home')`

Including another URLconf

1\. Import the `include()` function: from django.urls import include, path

2\. Add a URL to urlpatterns: `path('blog/', include('blog.urls'))`

"""

from django.contrib import admin

from django.urls import path, include

urlpatterns = [

#`path('admin/', admin.site.urls)',

]

As you can see, the original file has no available routings to our hello function. The modification shown in Listing 6-3 adds the needed lines to make that happen.

Chapter 6 Django

***Listing 6-3.*** The Modification Needed for the urls.py File

"""mysite URL Configuration

The `urlpatterns` list routes URLs to views. For more information please see:

https://docs.djangoproject.com/en/3.0/topics/http/urls/

Examples:

Function views

1\. Add an import: from my_app import views

2\. Add a URL to urlpatterns: `path('', views.home, name='home')`

Class-based views

1\. Add an import: from other_app.views import Home

2\. Add a URL to urlpatterns: `path('', Home.as_view(), name='home')`

Including another URLconf

1\. Import the `include()` function: from django.urls import include, path

2\. Add a URL to urlpatterns: `path('blog/', include('blog.urls'))`

"""

from django.contrib import admin

from django.urls import path, include

from mysite.views import hello

urlpatterns = [

#`path('admin/', admin.site.urls)',

`path('hello/', hello, name='hello')`,

]

Chapter 6 Django

We have added two lines. The following line is needed so we can tell Python where our hello function is and how the URL for the browser is to be formed:

`path('hello/', hello, name='hello')`

The first parameter to the `path` method is our URL modifier. The name here can be different from the function name, which is the second parameter. The URL for invoking the function will look something like the following example:

[`www.holmes4.com/django/hello`](http://www.holmes4.com/django/hello)

You should note how we have to add the django/ prefix we specified in the web server configuration. Again, we add this prefix to prevent name collisions between Django and Flask on our web server. The second name, hello, corresponds to the first parameter in the previous `path` function.

Just as important is the second modification to the `urls.py` file that we made.

`from mysite.views import hello`

This line instructs Python on the location of the hello function.

Without this line, Python will not be able to locate the second parameter on the `path` function.

The next file we need to modify is the `settings.py` file. For this example, there are only two lines that need to be changed. The following line: `DEBUG = True`

should be changed to this:

`DEBUG = False`

This will force the web server to present the normal error messages you would expect and log them in the server error_log.

![Image 38](img/index-202_1.jpg)

Chapter 6 Django

The next line:

`ALLOWED_HOSTS = []`

should be modified so that it contains at least three entries in quotes separated by commas. The first entry should be the web server’s IP address. The second entry should be the web server’s DNS name. The third entry should be the remote client’s IP address. You can also include an additional client IP address or a range of addresses.

At this point, you should restart your web server just to make sure that everything has been recorded by WSGI. Once that is done, enter the URL command shown earlier in your browser. If everything is correct, you should see the output in Figure 6-1 in your web browser window.

***Figure 6-1.** The output from the hello command* Congratulations, you have built your first Django application!

Chapter 6 Django

**Django and Templates**

Our next example Django application is the same as the Flask application we built. We are building this same application to show how applications built with Django are similar to those built with Flask. In fact, the templates in Django are similar to those in Flask.

To start, Listing 6-4 shows the additions to the `urls.py` file.

***Listing 6-4.*** Additions to the urls.py File

"""mysite URL Configuration

The `urlpatterns` list routes URLs to views. For more information please see:

https://docs.djangoproject.com/en/3.0/topics/http/urls/

Examples:

Function views

1\. Add an import: from my_app import views

2\. Add a URL to urlpatterns: `path('', views.home, name='home')`

Class-based views

1\. Add an import: from other_app.views import Home

2\. Add a URL to urlpatterns: `path('', Home.as_view(), name='home')`

Including another URLconf

1\. Import the `include()` function: from django.urls import include, path

2\. Add a URL to urlpatterns: `path('blog/', include('blog.urls'))`

"""

from django.contrib import admin

from django.urls import path, include

import mysite.views

urlpatterns = [

*#`path('admin/', admin.site.urls)',*

`path('hello/', mysite.views.hello, name='hello')`,

`path('hello/getdepartment/', mysite.views.getdepartment, name='getdepartment')`,

]

There is only one line added to this file, and it supports the function getdepartment(). This points to the new function we will use to fetch a list of departments. The code for this function has been added to the views.py file; see Listing 6-5.

***Listing 6-5.*** Additions to the views.py File

```python
from django.template.loader import get_template
from django.template import Context
from django.http import HttpResponse
import os, time

def hello(request):
    return(HttpResponse("Hello World!"))

def get_rows():
    rows = list()
    rows = [
        "DEPTNO DEPTNAME MGRNO ADMRDEPT LOCATION ",
        "------ ------------- ------ -------- -------------
        - --",
        "A00 SPIFFY COMPUTER SERVICE DIV. 000010 A00 -",
        "B01 PLANNING 000020 A00 -",
        "C01 INFORMATION CENTER 000030 A00 -",
        "D01 DEVELOPMENT CENTER - A00 -",
        "D11 MANUFACTURING SYSTEMS 000060 D01 -",
        "D21 ADMINISTRATION SYSTEMS 000070 D01 -",
        "E01 SUPPORT SERVICES 000050 A00 -",
        "E11 OPERATIONS 000090 E01 -",
        "E21 SOFTWARE SUPPORT 000100 E01 -",
        "F22 BRANCH OFFICE F2 - E01 -",
        "G22 BRANCH OFFICE G2 - E01 -",
        "H22 BRANCH OFFICE H2 - E01 -",
        "I22 BRANCH OFFICE I2 - E01 -",
        "J22 BRANCH OFFICE J2 - E01 -",
        "",
        " 14 record(s) selected."
    ]
    return rows

def getdepartment(request):
    # create the substitutable content
    pagedict = dict()
    title = 'Table Display'
    title1 = 'Department Table'
    pagedict['title'] = 'Table Display'
    titleleft = 'Department Table'
    asctime = time.asctime()
    parts = asctime.split()
    year = parts[4]
    rows = get_rows()
    # get the template and make the substitutions
    t = get_template('getdepartment.html')
    html = t.render({'title': title, 'title1': title1,
                     'pagedict': pagedict,
                     'titleleft': titleleft, 'year': year,
                     'rows': rows})
``` 



