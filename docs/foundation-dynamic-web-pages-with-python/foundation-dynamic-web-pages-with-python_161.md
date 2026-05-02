# 在"/etc/httpd/conf.d"目录中加载配置文件，如果有的话。

IncludeOptional conf.d/*.conf

第一章  服务器简介

我们将逐个查看此文件中使用的每个指令，从 ServerRoot 指令开始。

ServerRoot "/etc/httpd"

此指令指示所有服务器全局文件所在的根目录。这包括所有配置文件、日志文件和错误文件。

下一个指令是 Listen 指令，它指定服务器将监听的 TCP/IP 端口。

#Listen 12.34.56.78:80

Listen 80

前面显示的 Listen 指令指定使用端口 80 作为默认 IP 地址上的监听端口。

下一个指令指定必要的全局模块应从哪里加载。

Include conf.modules.d/*.conf

此 Include 指令指定将加载全局模块的配置文件的位置。这里指定的是 ServerRoot 目录下的子目录。只有此子目录中扩展名为.conf 的文件将被加载，从而也加载了从它们实际加载的模块。由于模块被分为不同的类别，因此可以轻松地包含或排除。

下一个指令是 User 和 Group 指令。

User apache

Group apache

User 指令指定 Apache 应运行的 userID，Group 指令指定它应运行的 groupID。虽然这可能看起来并不重要，但实际上很重要，尤其是在运行多个服务器时。每个服务器可能需要运行在不同的 userID 和 groupID 下才能正常工作。如果您正在运行多个服务器，请考虑将 userID 和 groupID 移动到各个服务器配置文件中。

以下所有指令都设置了“主”服务器使用的值，该服务器响应任何未由<VirtualHost>定义处理的请求。这些值还为您以后在文件中定义的任何<VirtualHost>容器提供默认值。

所有这些指令都可以出现在<VirtualHost>容器内，在这种情况下，这些默认设置将覆盖正在定义的虚拟主机。

下一个指令指定您希望将服务器问题发送到的电子邮件地址。

ServerAdmin root@localhost

ServerAdmin 指令应更改为具有处理 Apache 服务器问题权限的服务器管理员的电子邮件地址。

下一个指令指定运行 Apache 服务器的机器使用的 DNS 服务器所知的名称。

ServerName www.example.com:80

请注意，不仅应指定名称，还应指定监听端口。如果您在同一个 TCP/IP 地址和端口上运行多个服务器，端口不必是唯一的。有关此类配置的更多信息，请参阅 Apache 文档。

下一个部分非常重要！

<Directory />

AllowOverride none

Require all denied

</Directory>

*不要修改此部分*，除非您确切知道自己在做什么。

我的建议是*永远不要修改它*。通过从所有 Apache 用户（非系统用户）中删除对根目录的读取访问，这可以保护您的根文件系统免受窥探者。如果您打算修改此部分，请首先咨询您的安全团队。

下一个指令，DocumentRoot，指定服务器上所有文件（至少是大多数文件）的根目录。我们稍后会遇到一些例外。

DocumentRoot "/var/www/html"

您可以将 DocumentRoot 指令指向文件系统中的任何位置，但建议它始终位于根文件系统内部，以便在服务器启动时此位置始终可见。

下一个部分放宽了对 DocumentRoot 内容的访问：

<Directory "/var/www">

AllowOverride None

