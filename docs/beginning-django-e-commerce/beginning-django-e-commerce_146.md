# { 'document_root' : os.path.join(settings.CURRENT_PATH, 'static') }),

如果您将这些行条件化，仅在 DEBUG 设置为 True 时才存在，那么您现在不需要担心删除这些行。

![](img/index-355_1.jpg)

第 15 章 ■ 部署

完成这些后，您只需重新启动 Apache 网络服务器，以便虚拟主机生效：

$ sudo *etc*init.d/apache2 restart

假设您的项目中没有其他配置错误，您应该能够在浏览器中导航到您网站的域名，您项目的所有请求都将路由到项目目录。

第二阶段：使用 Nginx 处理静态媒体

目前，Apache 正在处理所有静态媒体的请求。理想情况下，您可以在与 Django 应用程序分开的机器上创建一个静态媒体服务器，这样图形和 CSS 样式表文件的请求就会被路由到并在此机器上提供服务。这样，应用程序服务器就可以自由地将其处理能力用于更重要的任务，例如提供 Django 页面。

NginX10（发音为“EngineX”）是一个功能齐全的网络服务器，在服务静态媒体方面可能比 Apache 更合适。在本节中，我们将配置 Nginx 作为我们的公共网络服务器，接受我们项目的所有传入请求。然后，它将把这些请求分配给动态 Django 驱动的页面请求和静态媒体文件请求，将动态页面的请求转发到我们在上一节中设置的 Apache 虚拟主机，并且完全不涉及我们的 Django 项目来处理任何静态媒体请求。架构将类似于图 15-2。

***图 15-2.** NginX 将请求在静态媒体文件和 Apache / Django 之间分配。*

不幸的是，对于我的 Windows 读者来说，如何将 Nginx 与 IIS 集成的完整讨论超出了本书的范围。如果您计划使用 IIS 并通过 Nginx 来服务静态媒体，我建议使用两个单独的服务器，而不是尝试在同一个机器上使用 Nginx 将请求转发到运行的 IIS。

安装和配置 Nginx

当然，在开始使用 Nginx 之前，您需要安装它。幸运的是，有一个 Debian 软件包可以使用 apt-get 语法安装：

$ sudo apt-get install nginx

Nginx 的配置与 Apache 配置的许多方面相似。例如，为了配置我们的单个网站，我们将创建一个 Nginx 虚拟主机文件。为此，导航到 Nginx 的 ServerRoot，与 Apache 类似，位于您的 Ubuntu 路径中的*etc*nginx。您会在该文件夹中看到相同的两个目录：sites-available 和 sites-enabled。这两个目录在 Nginx 中与在 Apache 中执行的功能相同：您将您的网站虚拟主机配置文件放在第一个目录中，并为每个您想要启用的网站在该第二个目录中创建符号链接。

在 sites-available 中为虚拟主机创建一个新文件，再次给它一个唯一标识您网站的名字。您网站的域名或其他描述性字符串将完全合适。

将以下内容添加到该文件中，以创建虚拟主机：

server {

listen 80;

server_name www.your-domain.com your-domain.com;

location / {

access_log *var*log/nginx/localhost.access.log;

proxy_pass http://127.0.0.1:8080;

}

location /static {

root *path*to/your/project;

}

}

我们在这里使用的架构非常简单。一旦启用，我们的 Nginx 虚拟主机将监听我们的网络服务器上的 80 端口的所有传入请求。任何以*static 开头的 URL 路径的请求都将由我们的 Nginx 网络服务器提供服务。我们已将此位置的根设置为我们的项目根。因此，如果请求为 http:*/www.your-domain.com/

static/some-image.gif，Nginx 将在*path*to/your/project*static*some-image.gif 中查找它应该作为响应提供的服务器文件。

然而，任何不以/static 开头的 URL 路径的请求都是对 Django 动态页面的请求，我们将此请求转发到我们在上一节中创建的 Apache 虚拟主机。这还不会立即工作，因为我们的 Apache 虚拟主机仍在 80 端口上监听传入请求，而这些请求的来源并不局限于来自 127.0.0.1（即 localhost）的请求，但我们将很快解决这个问题。

这种简单方法有一个小小的缺点。目前，所有通过 Nginx 转发到 Apache 的请求似乎都来自 IP 地址 127.0.0.1，即 localhost。从技术上讲，这是准确的，但您不希望日志文件或应用程序中的 IP 地址被这种从 Nginx 到 Apache 的请求代理所吞没。为了解决这个问题，我们需要安装 Apache 的逆向代理和转发模块，简称为 mod_rpaf。

幸运的是，有一个 APT 安装程序可以在您的服务器上提供这个模块。

$ sudo apt-get install libapache2-mod-rpaf

现在，我们需要配置 Nginx，以便将每个传入请求的 IP 地址以及它通过代理发送的每个请求一起转发给 Apache。将以下三行添加到您的 Nginx 虚拟主机文件中的第一个位置设置：

location / {

access_log *var*log/nginx/localhost.access.log;

proxy_pass http://127.0.0.1:8080;

**proxy_set_header X-Real-IP $remote_addr;**

**proxy_set_header Host $host;**

**proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;**

}

完成这些后，您只需通过进入*etc*nginx/sites-enabled 并为您在 sites-available 目录中的虚拟主机文件创建一个符号链接来启用站点。在*etc*nginx 内部运行以下命令以创建链接：

$ sudo ln -s sites-available/ecomstore sites-enabled/ecomstore

更新 Apache 虚拟主机

现在我们已经设置了 Nginx 虚拟主机，我们需要对我们的 Apache 虚拟主机进行一些编辑，以处理我们对 Nginx 所做的更改。打开您网站的 Apache 虚拟主机文件，并将虚拟主机的开头元素从以下内容更改为：

<VirtualHost *:80>

到以下内容：

<VirtualHost 127.0.0.1:8080>

在文件顶部的虚拟主机配置上方，更新 NameVirtualHost 指令：

NameVirtualHost 127.0.0.1:8080

我们的虚拟主机现在将监听来自 IP 地址 127.0.0.1 的请求，这是所有来自本地机器上的 NginX 的请求，端口为 8080。使用端口号 8080 是一个任意数字。如果您已经使用此端口用于其他应用程序，则可以指定不同的数字。但是，请确保您使用一个大于 1024 的数字，因为操作系统和应用程序为其他用途保留了大多数低于此值的端口号。

当您在 Apache 虚拟主机内部时，在虚拟主机的底部添加以下三行，以便 mod_rpaf 模块可以处理来自 Nginx 代理请求的外部 IP 地址转发：

CustomLog *var*log/apache2/access.log combined

**RPAFenable On**

**RPAFsethostname On**



## **RPAFproxy_ips 127.0.0.1**

</VirtualHost>

并且，作为最后的更改，我们需要确保 Apache 本身正在监听我们虚拟主机中指定的端口号（在我们的例子中，端口号为 8080）上的传入请求。打开上一节中编辑的 ports.conf 文件，并更改该行，以便 Apache 现在将监听 8080 端口：Listen 8080

如果一切设置正确，您的网站应该仍然在/path /static 路径下提供媒体服务，但只是不是通过 Apache。

完成所有这些后，您只需确保 Apache 和 NginX 服务器都在运行，如果它们正在运行，则重新启动它们以使我们所做的更改生效。您可以使用与 Apache 相同的命令以相同的方式启动、停止和重新启动 NginX。为了重新启动两个服务器，请在命令行上运行以下命令：

$ sudo *etc*init.d/nginx restart

$ sudo *etc*init.d/apache2 restart

第 15 章 ■ 部署

完成这些后，您应该会看到静态媒体由 NginX 提供服务，动态请求被转发到 Apache 和 Django。

第三阶段：配置 SSL

尽管我们的 Web 应用程序非常复杂，但它仍然缺少一个非常关键的功能：SSL。目前，所有页面都是通过 HTTP 协议提供的，这是一个不安全的协议。这意味着如果您从提交订单表单的客户那里接受信用卡信息，在传输过程中没有任何加密或安全措施来保护信息。任何稍有技术能力的人都可以在网络传输过程中嗅探信息包，并且可以毫不费力地窃取客户的信用卡信息。

在互联网上安全传输信息是通过安全套接字层（SSL）和名为 HTTPS 的协议来完成的，这与负责传输大多数页面的普通 HTTP 不同。HTTPS 通信默认情况下在不同于 HTTP 的端口上进行；HTTP 使用默认端口 80，而 HTTPS 在 443 端口上进行通信。更重要的是，HTTPS 使用*非对称加密*加密服务器和客户端之间发送和接收的所有信息。

非对称加密与第 12 章中简要讨论的对称加密协议不同，因为加密和解密功能使用的是两个不同的密钥。使用单个密钥在互联网通信中使用的传统加密的问题在于，您的 Web 服务器可能正在与数百个浏览器进行通信，而这些浏览器之前没有过任何联系，服务器和客户端无法使用单个密钥来加密信息。这是因为服务器无法安全地将密钥传输给客户端。如果您的 Web 服务器需要将加密密钥“明文”发送给每个客户端以与每个客户端建立安全连接，那么密钥可以被拦截并被任何人使用。在这种情况下，您根本就没有保护您的网络流量。为了使对称加密工作，密钥必须是保密的。

非对称加密使用*公钥加密*。使用这种加密形式，有两个密钥：一个公钥和一个私钥。公钥被自由地分发给每个客户端，而私钥安全地存储在服务器上，永远不会与任何人共享。这两个密钥在数学上是相关的，这允许一些非常有趣的行为。首先，在传输之前，消息由服务器使用私钥加密。接收后，它们由客户端使用相应的公钥解密。然后，从客户端发送到服务器的任何通信都使用公钥加密，并在服务器上使用私钥解密。

这不仅意味着信息在传输过程中被安全加密，而且消息的密文也作为验证发送消息的人是谁的一种手段。如果客户端或服务器无法解密从另一端接收到的信息，那么就假设使用了错误的密钥进行加密，发送者不是他们声称的人。这样，加密密钥作为数字签名，允许客户端和服务器验证消息的来源。

关于 SSL 和安全的通信还有更多内容，但这个描述对我们的目的来说已经足够了。这个谜题的第三部分是：证书颁发机构。您知道，任何人都可以简单地为他们自己的 Web 服务器生成一个证书和私钥，并开始提供页面。

然而，普通互联网用户在随机网站上冲浪时，无法确定每个网站是否合法。为了解决这个问题，一个第三方仲裁者，称为证书颁发机构，对服务器的证书进行数字签名。当网站的加密页面被加载时，浏览器会检查该网站的证书是否已被信誉良好的证书颁发机构验证。如果证书未被验证，浏览器会显示有关服务器证书无效的错误消息。

在原则上，这是可行的，因为恶意网站不太可能去麻烦让证书颁发机构验证他们的证书。然而，在现实中，它有其局限性，因为它假设互联网消费者会注意他们的浏览器抛出的错误。

此外，仅仅因为一个网站的证书已被签名，并不意味着该网站是安全的。这只是一种旨在帮助精明的消费者区分合法和潜在的欺诈网站，并减少互联网上总体恶行的措施。

最知名的证书颁发机构可能是 Verisign；11 然而，他们并不是唯一可以验证您的证书的选项。通过像 Verisign 这样的公司验证您的证书的过程相当简单。为了使您的证书由信誉良好的证书颁发机构进行数字签名，您首先需要生成一个包含您和您的网站基本信息的证书签名请求（CSR）（我们稍后将进行此操作）。然后，您将 CSR 提交给您选择的证书颁发机构，证书颁发机构将返回一个证书，然后您可以将该证书安装到您的 NginX 服务器上以处理安全通信。完成此操作后，浏览器应停止显示有关您的网站合法性的警告消息。

为了开发和测试目的，我们可以生成我们自己的私钥以及相应的签名证书请求。这将允许您使用 SSL 测试您的页面。

然而，我们自己的自签名证书不适用于生产使用。您是否曾经尝试通过 HTTPS 访问网页，并收到一条关于当前网站真实性无法验证的神秘消息？如果您没有通过信誉良好的证书颁发机构签名您的证书，用户将看到这个令人恐惧的错误。

为了生成密钥和证书，我们将使用大多数 Linux 发行版上安装的 OpenSSL12 库，包括我们自己的 Ubuntu 服务器。首先，在您的 Ubuntu 服务器上的某个位置创建一个目录，您可以在其中进行实验并生成设置 SSL 所需的文件。在我的情况下，我在服务器的家目录中创建了一个名为 sandbox 的目录。首先需要做的事情是生成服务器在通信中使用的私钥。

$ openssl genrsa -des3 -out ecomstore.key 1024

执行此命令将提示您输入密码；输入一个简单的密码以生成密钥



生成过程愉快。这将在目录中名为 ecomstore.key 的文件内创建私钥。

下一步是创建证书签名请求。输入以下命令，它使用你刚刚创建的私钥文件来生成一个名为 ecomstore.csr 的文件，该文件包含有关证书的详细信息：

$ openssl req -new -key ecomstore.key -out ecomstore.csr

运行此命令后，你将收到一系列关于你的站点的问题，例如你开展业务的地方、公司名称和电子邮件地址。这里有一个非常关键的误解，你必须意识到并正确回答。它会询问你的“通用名称”，括号中的文本无助于理解，“(例如 YOUR 名称)”。这不是询问你的名字，这是你出生那天父母给你的。在这里，你需要输入你打算在哪个域名下运行你的站点。这*必须*与你在 URL 中打算使用的域名匹配。你必须明确区分 www 与非 www 域名。如果你打算在 www.your-domain.com 下运行，你必须输入这个，而不是 your-domain.com。如果域名和输入的内容不完全匹配，当你的客户尝试访问你站点的安全页面时，他们将会收到奇怪的浏览器警告。

到此为止，你现在有一个证书签名请求文件，这是你提交给证书颁发机构以获取服务器签名证书的文件。然而，在我们的例子中，我们将继续自己完成这个过程。

11 http://www.verisign.com/

12 http://www.openssl.org/

第 15 章 ■ 部署

接下来，我们需要移除我们为密钥文件输入的密码。为此，在同一目录中重命名密钥文件：

$ mv ecomstore.key ecomstore.key.backup

然后，使用新的密钥文件生成另一个不需要密码的密钥文件。你需要输入之前输入的密码，以便使以下命令运行：

$ openssl rsa -in ecomstore.key.backup -out ecomstore.key

密钥文件上的密码确实为我们提供了一点点额外的安全性，但我们选择移除它的另一个非常好的原因是：如果你留下密码，那么每次你重新启动 NginX 服务器时，你都会被提示输入密码。这也包括服务器机器因任何原因重新启动的情况，例如电源故障或其他服务器应用程序错误。NginX 服务器将会挂起，无法完全重新启动，直到你回到终端并输入你的密码。在这段时间内，客户将无法访问你的站点。因此，我选择完全移除密码。

现在，我们只需要使用私钥文件和证书签名请求创建实际的证书文件：

$ openssl x509 -req -days 365 -in ecomstore.csr -signkey ecomstore.key -out ecomstore.crt

这将创建 ecomstore.crt 证书文件，有效期一年。为了使这些文件可供我们的服务器使用，我们只需要将它们复制到服务器上相关的目录。它们可以放在你喜欢的任何地方，但在 Ubuntu 服务器上，私钥文件和证书分别保存在*etc*ssl/private 和*etc*ssl/certs 目录中。因此，要完成整个操作，你只需要将这两个文件复制到它们的目录：

$ sudo cp ecomstore.key *etc*ssl/private/

$ sudo cp ecomstore.crt *etc*ssl/certs/

到此为止，你现在不需要保留刚刚创建的文件。你可以保留它们直到你确认它们可以正常工作，但请确保你至少从你刚刚使用的目录中移除私钥文件 ecomstore.key。你想要保留这个密钥的秘密，并且不希望它在不可靠的地方随意放置。

**边栏：Windows 服务器上的证书**

为了为在 IIS 6.0 下运行的站点生成证书，你可能想要遵循一个稍微不同的过程...




不同的步骤集，无需安装 OpenSSL。为了生成证书，打开 IIS 管理器，并展开网站列表。右键单击您想要创建证书的网站，然后从菜单中选择“属性”。

您应该看到一个名为“目录安全”的选项卡。在此选项卡下，有一个名为“服务器证书”的按钮。单击此按钮，您将进入向导。按照步骤创建新证书，并将其保存到文本文件中。稍后，您可以提交此证书到证书颁发机构。

现在，我们只需确保 NginX 正在监听传入的 HTTPS 请求。

请记住，我们的服务器当前正在端口 80 上监听常规的不安全网络流量，但现在，它不会为 443 端口的流量提供服务，这是我们需要的。为此，我们需要向我们的 NginX 虚拟主机文件中添加另一个服务器条目。

第 15 章 ■ 部署

打开文件，在第一个服务器条目下方添加以下内容：

server {

listen 443;

ssl on;

ssl_certificate *etc*ssl/certs/ecomstore.crt;

ssl_certificate_key *etc*ssl/private/ecomstore.key;

server_name www.your-domain.com your-domain.com;

location / {

access_log *var*log/nginx/localhost.access.log;

proxy_pass http://127.0.0.1:8080;

proxy_set_header X-Real-IP $remote_addr;

proxy_set_header Host $host;

proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;

proxy_set_header X-Forwarded-ssl on;

}

location /static {

root *path*to/your/project;

}

}

与文件中的其他服务器条目相比，这里有几个关键差异。第一个是我们监听传入请求的端口号。紧接着，有三个新条目启用了我们网站的 SSL。这三行配置 ssl 设置为开启，并将虚拟主机指向我们机器上证书和私钥文件的位置。

您应该注意的最后一个关键差异是我们添加到代码中的附加 proxy_set_header 条目。这是因为我们的服务器配置中 SSLRedirect 类出现的一个小错误。目前，我们的 Django 应用程序由 Apache 服务器提供页面服务，而 Apache 服务器目前对我们的 NginX 中设置的任何 SSL 设置一无所知。一个安全的请求通过 HTTPS URL 进入网站时，将被 NginX 转发到 Apache，Apache 将请求发送到我们的 Django 项目。SSLMiddleware 将捕获请求，并使用 request.is_secure() 方法检查其是否安全。然而，由于来自 NginX 到 Apache 的请求 *不是* 安全的，SSLRedirect 将假设请求应该是不安全的，并尝试将我们的请求重定向到不安全的 URL。然而，当发生这种情况时，SSLRedirect 将捕获重定向，发现 URL 条目中的 SSL 参数设置为 True，并尝试重定向到安全页面。

我们这里有一个无限循环，会在安全和不可安全之间来回重定向，直到您的 Web 服务器或浏览器厌倦了尝试服务请求。这可以通过向所有来自 NginX 到 Apache 的请求添加标题来修复。如果您打开 SSLMiddleware.py 文件并向下滚动到 *is*secure() 方法，您应该看到以下两行：

if 'HTTP_X_FORWARDED_SSL' in request.META:

return request.META['HTTP_X_FORWARDED_SSL'] == 'on'

这检查每个请求是否有名为 HTTP_X_FORWARDED_SSL 的 HTTP 标头。只要我们向从 NginX 代理到 Apache 的每个请求添加此标题，*is*secure() 方法将返回 True，我们的页面将以安全方式提供服务，并且可以安全地避免无限循环。

现在，您已经将此配置到虚拟主机文件中，进入 settings.py 并将 ENABLE_SSL 配置变量设置为 True。在重新启动 Apache 和 NginX 之后，您现在应该能够在浏览器中看到通过 HTTPS 服务的安全页面，而不是 HTTP。当然，如果您使用的是自签名证书而不是证书颁发机构，您最初会看到一个相当不友好的错误 337



## 第 15 章 部署

当你第一次尝试加载页面时，浏览器会显示一条消息。记得在实际上线部署你的网站之前，让你的证书得到签名！

使用 Django 传输数据

你很可能在这本书的其他部分花费了大量时间，将数据添加到本地开发机器上的数据库中，现在，你需要将所有这些信息传输到生产机器上。然而，你不能简单地“复制”一个数据库从一个服务器到另一个服务器。你需要采取额外的步骤在机器之间传输数据。

幸运的是，使用几个内置的 Django 命令，这并不太难。在第 14 章中，我们使用 manage.py dumpdata 命令创建了 JSON 固定文件。还有一个命令允许你将 JSON 文件数据加载到你的数据库中：manage.py loaddata。因此，你可以在开发机器上使用 dumpdata 创建一个包含所有产品目录信息的 JSON 文件，将该文件传输到你的生产服务器，然后使用 loaddata 将其加载到你的生产数据库中。

因此，要创建一个包含你的目录应用所有数据的文件，你会这样做：

$ python manage.py dumpdata catalog > catalog_data.json

这将在你的项目根目录中创建一个名为 catalog_data.json 的 JSON 文件。如果你使用版本控制软件来复制你的文件，你只需要将此文件添加到存储库中。然后，从远程存储库中将此文件拉取到你的生产机器上，并执行 loaddata 命令：$ python manage.py loaddata catalog_data.json

这将将从你的开发数据库中的记录安装到你的生产数据库中。

**注意** 如果你一直在你的开发机器和生产机器上维护不同的数据集，你可能会在尝试合并这两个数据集时遇到困难。此示例假设你想要将开发机器上的数据库表中的数据复制到生产数据库中的空表中。

数据库引擎，如 MySQL 和 PostgreSQL，也附带了一些实用程序，允许你将数据库服务器中的数据导出到文件，并将该文件的 内容提取到另一个数据库服务器中。

对于 MySQL 用户，你想要使用 mysqldump13 实用程序，它允许你使用一些非常简单的命令将模式、一个或多个数据表或整个数据库导出到文件。PostgreSQL 用户可以使用等效的 pg_dump14 命令来完成此操作。

管理界面样式

在我们网站的部署中，仍然缺少的是美化 Django 管理界面的 CSS 样式。在你网站部署后，引用管理界面的样式表的链接标签不再指向正确的方向。幸运的是，这是一个非常简单的问题；我们只需要创建一个指向 Django 样式表所在目录的链接，然后设置一个简单的配置变量。

Django 管理界面的媒体文件位于你的 Django 源代码中的 django/contrib*admin*media。找到这个目录在你的系统中的位置，并在你的项目静态目录内创建一个指向此文件夹的符号链接。给链接一个描述性的名称，例如 admin_media：

$ ln -s *path*to/django/contrib*admin*media admin_media

现在，我们只需要告诉我们的管理界面模板查看此位置以获取媒体文件。

打开你的 settings.py 文件，找到 ADMIN_MEDIA_PREFIX 行，并将其更改为：

ADMIN_MEDIA_PREFIX = '*static*admin_media/'

这应该会使你的管理界面模板看起来很漂亮。

总结

在本章中，我们简要介绍了如何配置两个最受欢迎的开源 Web 服务器，Apache 和 NginX，通过配置虚拟主机来通过配置虚拟主机来提供你的 Django 页面和静态媒体文件。在本章构建的架构中，你的应用程序的不同部分现在已经足够解耦，以至于你可以实际地将你的应用程序分散到几个不同的服务器机器上，如果你需要扩展它的话。我们还简要介绍了如何为你的服务器创建自己的私钥和自签名证书，以便你的 Django 应用程序现在可以使用 SSL 安全地提供页面。

在下一章中，我们将探讨将 Django Web 应用程序部署到 Google App Engine 所需的内容，Google App Engine 是 Google 为托管 Python 应用程序提供的云基础设施。我们将使用本书中学习的技术构建一个非常简单的购物车应用程序。

**第 16 章**

**■■■**




## **Django 在 Google App Engine 上**

2008 年中旬，谷歌终于向公众开放了 Google App Engine。Google App Engine 是一个云基础设施，开发者可以在其上部署基于 Java 或 Python 的 Web 应用程序。这是一个令人兴奋的前景；谷歌终于创建了一个可以部署网站的云。与亚马逊自己的弹性云计算服务类似，它是一个将硬件从开发人员和系统管理员抽象到一系列通过互联网进行的网络服务调用的选项。App Engine 云的硬件架构由谷歌的工程师维护，因此你只需要关注部署你的 Django 项目和正确管理数据。

重要的是要指出，在很早的时候，Google App Engine 和 Django 并不是同一回事。Google App Engine 是一个用于 Web 托管的云基础设施，能够托管基于 Django 的应用程序。实际上，App Engine 能够托管使用任何框架创建的网站，只要该框架使用 Python 并支持 Web 服务器网关接口（WSGI）标准接口。App Engine 实际上有自己的框架，开发者可以使用，称为 webapp 框架。我不会在这本书中介绍 webapp，但它的语法和结构在很大程度上借鉴了 Django。

在 webapp 中，模板中的变量被双大括号包围，例如。

本章将不会对 Google App Engine 进行全面介绍。相反，我们将探讨使用部署在 Google App Engine 上的 Django Web 框架来运行基本购物车应用程序所需的内容。我们将以许多方式重复本书中已经做过的许多工作。有些人可能直接跳到本书的这一章，希望我能详细说明如何将 Django 应用程序部署到 Google App Engine 上。我将努力涉及基本概念。不幸的是，我无法涉及本书其他章节中涵盖的所有主题，也不会像以前那样深入探讨主题，或在一个简短的章节中创建一个具有可比复杂性的应用程序。对于已经阅读本书其他章节的读者，请尝试将本章视为使用 App Engine 特定数据存储技术对本书其他章节中 Django 示例的简要回顾。

**注意** 在 Django 术语中，“app”指的是你整体项目的一个子集；项目由几个 app 组成，这些 app 将项目功能分解成不同的部分。在 Google App Engine 文档和本章中，你将部署到 App Engine 的整个项目被称为“app”。如果我说“部署你的 app”，那么我指的是你的整个 Django 项目，这可能包含几个 Django“app”。

![](img/index-365_1.jpg)

第 16 章 **Django 在 Google App Engine 上**

不方便的真相

所以，从托管选项的角度来看，Google App Engine 听起来相当不错，它甚至支持 Django。这意味着我们只需将项目文件放入他们的云基础设施中，然后从那里开始运行网站吗？

并不完全是这样。虽然 App Engine 确实支持 Django，但它们之间有足够的差异，将我们在本书中创建的项目部署到 App Engine 将远非简单。首先，我们创建的 Django 模型类与我们为了使用 App Engine 的数据存储而需要创建的类不同。这些类必须从不同的 App Engine 数据类中派生，并且每个字段的声明都需要不同的数据类型。其次，在 App Engine 数据存储中选择或操作数据所需的查询也与我们一直使用的 Django ORM 语法大不相同。

由于这些不兼容性的数量和它们在我们项目中的深度，我将从头开始，在本章中创建一个新的购物车应用程序。我们将能够复制本书中的一些逻辑。当然，如果你真的想接受挑战，你只需将我们在本书中创建的 Django 项目上传到 App Engine，并逐个解决你遇到的所有错误。这将很痛苦，但可能作为学习经验有一些价值。如果你有受虐狂的性格，并想这样做，我鼓励你在尝试之前先阅读本章。

注册账户

与本书中使用的其他 Google 工具所需的步骤保持一致，在创建我们的应用程序之前，我们首先需要使用谷歌账户注册 App Engine。然而，与我们在本书中使用的其他 Google 好东西不同，注册 App Engine 需要额外的一步：你需要有一部能够接收短信的手机来完成注册。你可以从以下网址开始注册过程：http://appengine.google.com/，如图 16-1 所示。

***图 16-1.** 使用 Google App Engine 注册开发者账户。*

![](img/index-366_1.jpg)

第 16 章 **Django 在 Google App Engine 上**

***图 16-2.** 通过短信验证你的 App Engine 账户。请随身携带手机。*

如图 16-2 所示，使用你的手机号码进行验证的过程。一旦成功注册，你只需要做两件事：创建一个应用程序并下载 SDK。在选择应用程序名称时，请记住它将用于应用程序的 URL 中。例如，如果你决定将你的应用程序命名为 mybluedjango，那么你的应用程序将在以下位置可用：http://mybluedjango.appspot.com/。

接下来，你需要下载适用于 Python 环境的 App Engine SDK。你可以从以下网址下载适当的副本：http://code.google.com/appengine/downloads.html。你可以将实际的 google_appengine 目录放在你系统上的任何位置，但你需要在运行任何 App Engine 项目之前将其添加到系统路径中，使用 manage.py runserver 命令。

Django App Engine 补丁

在过去的岁月里（例如，2008 年中旬），在 App Engine 上运行 Django 项目相当困难。你需要进行许多额外的配置步骤，仅为了运行一个基本网站，即使你经历了所有这些麻烦，仍然有很多东西缺失。

例如，支持管理界面，Django 身份验证系统与数据存储不兼容。几乎所有的 Django 开箱即用的酷炫功能在 App Engine 上都无法使用。

现在，真正的好消息是，有一个名为 Google App Engine Patch 的项目，这是一个现成的项目，可以轻松使用。Google App Engine Patch 项目是由 Waldemar Kornewald 发起和完成的，目的是在常规 Django 开发和 Google App Engine 环境之间架起桥梁。由于他的努力，现在支持会话、管理界面以及我们一直在本书中使用的许多默认 Django 应用程序。它还支持 Django 测试框架，这样你就可以运行所有项目测试。该项目还包括一个实用程序，可以从 Python 代码中集成 Amazon 的简单队列服务（SQS），当你需要执行密集型计算任务但不想让应用程序变得低效时，这是一个非常有用的功能。

1 http://code.google.com/p/appengine-patch/

第 16 章 **Django 在 Google App Engine 上**

实际上，Django App Engine Patch 还添加了许多其他有趣的功能。例如，当你从本地开发机器部署项目到云中时，你将能够... 



通常情况下，您会使用 App Engine SDK 分发中提供的 Python 文件 appcfg.py。当您准备好部署项目时，您将运行以下命令：

$ python ./appcfg.py update [your_project_dir]/

Patch 项目实际上将此命令作为 manage.py 的一部分包含在内，因此当您想要部署代码时，只需从项目根目录中运行以下命令：

$ python manage.py update

作为一名 Django 开发者，这应该让您感到非常熟悉。不用担心实际上传代码。我们将在下一秒到达这一步。首先，您只需要下载 App Engine Patch 项目的副本。一旦您获得了项目，创建项目的副本，并将其命名为与您在注册后创建的 App Engine 应用程序名称相似的名称。我们将在此项目副本上工作，这样如果您想在 App Engine 上启动其他应用程序，您可以使用未修改的 Patch 项目副本作为起点。

接下来，我们需要编辑 YAML 配置文件。打开项目中的 app.yaml 文件并查看其内容。首先，应该有项目配置变量的列表。您需要将“application”值更改为与您注册后创建的应用程序名称匹配。因此，如果您将项目命名为 mybluedjango，您将输入该名称。

在这些内容下方，有一个标题为“handlers”的部分。它包含可以映射到您网站上的文件的 URL 列表，并允许您设置目录或文件的权限级别。我们需要确保 handlers 部分中存在三件事。首先，一个条目用于连接 SDK 中包含的远程 API 脚本，这将允许我们从本地 Python 命令行远程添加数据到我们的 App Engine 数据存储。其次，一个条目用于指定我们的项目中哪个目录将提供静态媒体。最后，我们需要一个通配符条目，将所有未由任何其他处理器处理的传入请求映射到 common/appenginepath 子目录中的 main.py 文件。

完成所有这些后，您的 app.yaml 文件应包含以下内容：

application: [your app name]

version: 1

runtime: python

api_version: 1

default_expiration: '3650d'

handlers:

- url: /remote_api

script: $PYTHON_LIB/google/appengine/ext/remote_api/handler.py

secure: optional

login: admin

- url: /media

static_dir: *generated*media

secure: optional

- url: /.*

script: common/appenginepatch/main.py

secure: optional

您在 handlers 部分中列出的项目顺序很重要。您应该将它们配置为更具体且更限制性的，然后是更一般且更限制性的。第一个项目，用于连接我们稍后将要使用的远程 _api 脚本，是受限的。只有应用程序的管理员可以访问它。下一个条目告诉项目在 URL 路径 /media 中查找名为 *generated*media 的目录以查找我们的静态文件。最后一个条目旨在处理进入网站的任何不匹配其他 URL 的请求。main.py 文件正在为您的项目做大量工作。

它与我们在上一章中创建的 django.wsgi 文件类似，用于将项目与 Apache 和 mod_wsgi 交互。

App Engine Patch 默认提供了一些其他有用的功能，在您开始积极开发网站之前，您应该了解这些功能。首先，有一个静态媒体生成器；如果您记得第 13 章，我们讨论了保持 CSS 和 JavaScript 文件小而数量少，以便在首次查看您的网站时，所需的网络带宽最小。App Engine Patch 配备了一个非常有用的实用程序。每次您运行 manage.py update 命令时，它都会自动将所有 JavaScript 文件和 CSS 样式表合并成一个单独的文件。然后，它使用 YUI Compressor（由 Yahoo! 创建的基于 Java 的工具）压缩这两个文件，该工具从您的静态媒体文件中删除所有多余的空白和注释。它将压缩过程的输出写入 *generated*media 子目录，您的项目将在其中查找文件。整个过程使得您部署到 App Engine 上的静态媒体比其他方式要小得多，并且将从用户的角度显著提高网站的整体速度。

如果您想使用此实用程序（我强烈建议您这样做），您需要采取一些额外步骤以确保它按预期工作。首先，您需要在您的开发机器上安装并可用 Java，以便 YUI Compressor 工具可以运行。如果您在本书的这一部分使用 Eclipse 作为 IDE，那么您很可能已经将其安装在系统上。其次，您需要在 settings.py 文件中列出所有 CSS 和 JavaScript 文件。打开 settings.py 并您将看到一个标题为 COMBINE_MEDIA 的部分。这是您告诉媒体生成器实用程序关于每个代码文件的每个代码文件的地方。

对于部署到生产的网站，每次您对任何媒体文件进行更改时，都需要更改 MEDIA_VERSION 的版本号。这将更改静态媒体文件的 URL 路径，以便缓存的生成媒体版本将被更新的版本所替换。如果您忘记这样做，野外的用户仍然会体验到旧的 CSS 和 JavaScript，直到它们在浏览器缓存中过期；这可能不是您想要的！

虽然您的静态媒体压缩将在每次运行 manage.py update 时自动发生，但您还可以使用另一个实用程序手动生成媒体。只需在您的项目中运行以下命令以创建 *generated*media 中的最新版本文件：

$ python manage.py generatemedia

App Engine Patch 还在 blueprintcss 目录中提供了一些基本的 CSS，该目录包含为您的 HTML 设计的基样式，旨在减少您的开发时间。虽然我发现许多默认值特别有用，但您可以根据需要将其从项目的 INSTALLED_APPS 中删除。即使您不打算使用它，也要记住它在您的项目中。当您开始为您的网站创建模板时，您可能会看到您的 HTML 页面以奇怪的方式表现，具有您在自己的 CSS 中没有创建的边距、填充或其他样式。如果发生这种情况，它很可能是来自此应用程序，您需要覆盖样式以更改它们。

最后，如果您在本地开发网站，关于数据有一个非常重要的问题需要记住：默认情况下，如果您在开发机器上运行网站，App Engine SDK 将数据写入操作系统临时目录中的平面文件。此目录中的文件往往不会持续很长时间；通常，每次您重新启动机器时都会删除它们。这意味着您在本地开发机器上创建的任何产品数据、会话信息或用户帐户都是短暂的。在为您的网站输入新数据时，请务必小心，并确保它最终会出现在 App Engine 数据存储中。在本章中，当我们开始添加数据时，我们将确保在已部署的应用程序版本上添加数据，这样重要的数据就不会被清除。

![](img/index-369_1.jpg)

Getting the Test Page Running



因此，让我们对这个新项目进行一次测试运行。为了部署您的项目，您只需执行上一节中看到的 manage.py update 命令。在上传过程中，您应该会被提示输入您的 Google 账户电子邮件和密码。这只是为了确保您是该应用的管理员，并且有权更改内容；请继续输入它们。您不需要每次都这样做。第一次上传后，appcfg.py 脚本将在您的计算机上保存一个 cookie，这样您就不需要在之后每次都进行身份验证。在初始上传过程中，您还可能被提示为您的应用创建一个超级用户账户。如果您计划使用管理界面添加数据（您会的），那么您现在应该创建一个超级用户账户。

假设一切顺利，并且应用部署成功且没有任何错误，您现在可以通过 appspot.com URL 查看您的应用。它应该看起来像图 16-3：

***图 16-3.** Hello App Engine Path for Django!*

我们的 Google App Engine 商店

由于我们要从头开始，我将放弃 Modern Musician 网站，创建一个新的专注于销售咖啡、茶和其他帮助办公室工作人员度过常常令人厌烦的日子的电商商店。

我们需要做的第一件事是编辑基础模板文件，以便网站的外观和感觉成为我们自己的。这相当直接；App Engine Patch 配备了一个模板目录，因此我们首先需要做的是创建基础模板文件。打开此目录中的 base.html 模板文件，查看其内容。我们只需要进行几处编辑。我们将用我们自己的内容块（命名为 site_wrapper）替换模板主体部分的其余内容。然后，出于性能考虑，我们将包含 JavaScript 包含的块移动到页面底部，紧接在关闭 body 标签之前。此外，更新标题标签以反映您自己网站的名字。完成这些编辑后，base.html 应该看起来像这样：

<!DOCTYPE html

PUBLIC "-//W3C//DTD XHTML 1.0 Transitional//EN"

"http://www.w3.org/TR/xhtml1/DTD/xhtml1-transitional.dtd">

<html

dir="{% if LANGUAGE_BIDI %}rtl{% else %}ltr{% endif %}"

xml:lang="{% firstof LANGUAGE_CODE 'en' %}"

lang="{% firstof LANGUAGE_CODE 'en' %}">

<head>

<title>{% block title %}{% endblock %} - Bleeker Street Coffee</title>

<!-- 其他样式表包含省略 -->

{% block extra-head %}{% endblock %}

</head>

<body>

{% block site_wrapper %}{% endblock %}

{% block js %}

<script type="text/javascript" src="{{ MEDIA_URL }}combined-{{ LANGUAGE_CODE }}.js"></script>

{% endblock %}

</body>

</html>

接下来，我们需要创建一个将包含网站布局的模板，该模板继承自 base.html。创建一个 catalog.html 模板文件，并将以下模板代码放入其中：

{% extends "base.html" %}

{% load store_tags %}

{% block title %}{{ page_title }}{% endblock %}

{% block site_wrapper %}

<div id="main">

<div id="middle">

<div id="banner">

<h1>

<a href="/">

Bleeker Street Coffee

</a>

</h1>

<div id="navigation">

<a href="/">Home</a> |

<a href="*cart*">Cart</a>

</div>

</div>

<div id="sidebar">

{% category_list %}

<br *><br* >

<a href="http://code.google.com/p/appengine-patch/">

<img src="{{ MEDIA_URL }}global/powered-by-appengine-patch.png"

alt="powered by appengine-patch" />

</a>

</div>

<div id="content">

<div id="padderIEcontent">

{% block content %}{% endblock %}

</div>

</div>

</div>

</div>

{% endblock %}

您应该注意到这里的一些事情。首先，这个例子正在加载一个名为 category_list 的自定义模板标签。显然，因为我们还没有创建这个标签，所以它现在还不能运行。我们将在下一节中创建包含产品目录数据的 app 时讨论这个问题。

其次，请注意，我包含了一个超链接的 App Engine Patch 标志，作为对 App Engine Patch 开发者的致敬。如果您允许在自己的项目中这样做，我鼓励您也这样做。

在我们开始创建应用之前，看看 App Engine Patch 项目的根目录。提供了一个简单的演示 Django 应用程序供您使用，命名为 myapp。如果您在确定如何开始向代码中添加模型类方面遇到任何困难，您可以在该应用中提供的 models.py 中的示例上进行工作。

让我们为我们的目录数据创建一个应用。在您的项目中创建一个名为 store 的应用。我们需要做的第一件事是创建一些模型，这些模型将在数据存储中保存目录信息。打开这个新应用中新生成的 models.py，并向其中添加以下代码：




