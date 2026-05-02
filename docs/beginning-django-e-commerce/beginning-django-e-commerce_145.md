# 可能的值包括：debug、info、notice、warn、error、crit、alert、emerg。

LogLevel warn

CustomLog *var*log/apache2/access.log combined

</VirtualHost>

第 15 章 ■ 部署

使用基于名称的虚拟主机需要 NameVirtualHost 指令，其参数与虚拟主机匹配。注意，我们已经指定了 ServerName 和 ServerAlias，这样对网站 www 和非 www URL 的请求都会被路由到我们的项目，并由我们在第 11 章中创建的 URLCanonicalizationMiddleware 类进行修正。当然，你需要编辑这些设置，使其适用于你的网站，用你网站的实际域名替换 your-domain，用项目实际路径替换*path*to/your/project，无论它在你的系统中的哪个位置。

当然，你可能希望更改管理员的电子邮件地址。

此外，我们使用了 Alias 指令，以便将 Apache 指向包含我们的静态媒体文件的目录。任何进入网站的 URL 路径为/static 的请求都将由 Apache 从这个目录中提供服务，而不会以任何方式涉及 Django。下面是连接 Apache 和 Django 的指令。DocumentRoot 指向包含我们的 Django 项目的目录，WSGIScriptAlias 指向我们之前创建的 django.wsgi 文件。

■ **注意** 如果你想了解更多关于如何配置虚拟主机或 Apache 整个 Web 服务器的信息，我建议查看 Peter Wainwright 的*Pro Apache: 第三版*（Apress，2004），这是一本非常有价值的 Apache 所有功能的介绍和概述。

为了启用我们新的虚拟主机，你需要在 sites-enabled 目录内部创建一个指向 sites-available 目录中虚拟主机配置文件的符号链接。

在 Debian 安装中，有一个你可以使用的工具来完成这个任务。运行以下命令以创建此链接。如果你的虚拟主机文件名称不是 ecomstore，请确保使用该名称。

$ sudo a2ensite ecomstore

完成此操作后，导航到你的系统上的 Apache sites-enabled 目录，查看文件夹的内容。你应该在文件夹内看到另一个指向“它工作！”页面的默认符号链接。为了保险起见，现在就删除这个符号链接。你也可以运行以下命令来禁用此默认网站：

$ sudo a2dissite default

为了确保 Apache 正在服务器上监听传入请求，你需要确保 ServerRoot 目录中的 ports.conf 文件包含以下行，指示服务器在 Web 服务器的 80 端口上监听传入的网络请求：

Listen: 80

现在，为了验证你是否正确实现了这一功能，最终的测试是删除当前通过 Django 提供静态媒体服务的 URL 条目。在你的项目根目录的 urls.py 文件中，取消注释或完全删除以下行：

#(r'^static/(?P<path>.*)$', 'django.views.static.serve',



