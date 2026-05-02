# 而这个视图则不会以安全方式提供服务

(r'^not_so_secure/$', 'insecure_view', { 'SSL':False }, 'insecure_view'),

如果 SSL 变量没有传递给特定的 URL，那么它就不会以安全方式提供服务。因此，我们甚至不需要

确保我们为所有不需要 SSL 的视图添加 'SSL':False。只要我们将其设置为 True，并且

对于所有需要安全传输的视图，我们就可以设置好了。

至少，就我们的小型 Web 项目而言，我们已经设置好了。不幸的是，我们在书中一直

在书中玩弄的测试服务器*不*配备处理通过 SSL 提供页面。这是一个需要由实际的 HTTP Web 服务器来处理的大任务，例如 Apache。我们将在第 15 章中更详细地介绍我们项目的设置，当我们讨论部署时。

现在，让我们将 SSL 中间件 4 集成到我们的项目中。一旦你掌握了这段代码，请将其保存为名为 SSLMiddleware.py 的文件，并将其放在项目的根目录中。

然后，在你的 settings.py 文件的 MIDDLEWARE_CLASSES 部分，添加以下行：

'ecomstore.SSLMiddleware.SSLRedirect',

现在你可以在你的视图中使用 SSL 了。当我们还在 settings.py 中时，请前往文件的顶部，并添加以下代码行以定义一个常量：



