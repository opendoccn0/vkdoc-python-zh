# 允许公开访问：

Require all granted

</Directory>

之前的 DocumentRoot 指令将我们的服务器指向了文档文件系统的根。现在我们必须放宽对该点的访问，以便服务器可以访问文件。此代码段为服务器提供了所有访问权限。

实际上我们需要额外的访问权限，所以以下提供了这些权限：

Options Indexes FollowSymLinks

AllowOverride None

在这种情况下，Options 指令允许将所有文件列表发送给用户，以防没有指定 index.html 文件。它还强制服务器即使符号链接指向 DocumentRoot 树外也要遵循符号链接。

下一个指令用于指定在用户未指定的情况下要获取的文件名。

DirectoryIndex index.html

在这种情况下，文件名是 index.html。

以下行阻止客户端查看.htaccess 和.htpasswd 文件：

<Files ".ht*">

Require all denied

</Files>

以下指令指定错误日志的名称和位置：ErrorLog "logs/error_log"

当服务器需要记录错误时，它将放置在这里。

接下来，我们至少要控制记录哪些错误。

