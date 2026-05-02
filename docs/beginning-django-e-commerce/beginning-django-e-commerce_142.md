# 明确定义 DJANGO_SETTINGS_MODULE

os.environ['DJANGO_SETTINGS_MODULE'] = 'ecomstore.settings'

import django.core.handlers.wsgi

application = django.core.handlers.wsgi.WSGIHandler()

当然，如果你在这个例子中的项目名称与我不同，请确保更改 ecomstore。

现在，我们只需要配置 Apache 将请求路由到我们的服务器脚本。为此，我们将在 Ubuntu 服务器上创建一个 Apache 虚拟主机。虚拟主机是在单一机器上维护多个网站的最简单方法。稍后，如果你想在同一服务器上托管另一个 Django 或其他网站，你可以简单地创建一个单独的虚拟主机来处理该网站的流量。

■ **注意** 你需要做的一件事是确保通过创建 DNS 记录，将你的项目域名指向服务器的 IP 地址。你如何做这主要取决于你的项目托管在哪里，以及你从哪个域名注册商购买了域名。

导航到你的 Apache 2.2 服务器的 ServerRoot，在 Ubuntu 上，位于路径*etc*apache2\. 在这个目录中，你会看到两个名为 sites-available 和 sites-enabled 的目录。

为了为你的项目创建一个虚拟主机，在 sites-available 内部创建一个新文件，并给它起一个唯一标识你的项目的名字，比如你网站的域名。在这个新文件中，添加新的虚拟主机：

NameVirtualHost *:80

<VirtualHost *:80>

ServerAdmin admin@your-domain.com

