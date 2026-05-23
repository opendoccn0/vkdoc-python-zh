# 第二章 `创建 Django 网站`

现在，我们已经在脑海中有了关于我们的网站应该如何看起来和工作的初步想法（来自上一章），我们将开始创建网站的基本框架。

首先，我们将创建 Django 网站，并查看 Django 默认为您创建的文件，以及您应该如何使用每个文件来设置网站。由于每个动态网站都需要后端数据存储，我们将为我们的项目创建和配置 MySQL 数据库。然后，我们将学习 Django 如何将请求映射到您的网站视图函数，以及这些函数如何将模板返回给您的网站用户。

我们将创建一个非常简单的东西，但不要让这干扰您的自己的设计需求。您可以在我们的模板文件中使用自己的自定义布局，不受我的设置的影响。您应该能够使用自己的 HTML 和 CSS 跟随本书中剩余的技术概念。

## Django 风格的欢迎

所以，现在我们已经有了我们的开发环境运行起来，让我们创建我们的第一个 Django 网站！

实际上，与安装和正确运行 Django 相比，创建网站并到达我们的第一个默认的“欢迎！”页面真的是一件轻而易举的事情。这可能是一件好事：在第一章中，我们一直在努力制定计划并配置我们将要使用的所有软件后，我相信您已经准备好了一些即时的满足感。

### 创建项目

首先要做的事情，无论您是否选择了使用 Eclipse IDE，都是在您的系统上打开一个 shell 并导航到您计划存储项目的目录。在我的系统中，这发生在 `home/smoochy/eclipse/workspace`。一旦您到了那里，运行以下命令：

```
$ django-admin.py startproject ecomstore
```

运行此命令后，继续运行 `ls` 以查看是否为您创建了一个名为 `ecomstore` 的目录。如果它在那里，切换到它，并通过以下操作启动您的新网站：

```
$ cd ecomstore
$ python manage.py runserver
```

您应该会看到一些关于验证 Django 模型的快速提示，这些提示将在后面的章节中讨论。更重要的是，您应该看到一个可以在浏览器中查看您的新网站的 URL。

![](img/index-42_1.png)

保持 shell 打开，启动您最喜欢的浏览器，并导航到 shell 告诉您的 URL。它应该是 `http://localhost:8000/`，或者 `http://127.0.0.1/`。您得到的页面应该类似于图 2-1。

**图 2-1.** 欢迎来到 Django！

呼！这很简单！实际上，冒着被 Staples 公司起诉的风险，我愿意修改后面的陈述，并说：这是 Django！

请注意，尽管我们计划将商店命名为“Modern Musician”，但我将我的项目命名为“ecomstore”。为什么我不使用商店名称作为项目的名称？原因是我们的项目代码将在 Python 代码中的几个地方使用项目名称，出于使事物可重用的目的，我选择使用一个更通用的名称。这样，一年后，当您克隆项目以设置“Amazing Athlete”（或 whatever）时，您将能够轻松迁移您所创建的内容。

让我们简要地看看使用新 Django 网站生成的文件。

### Django 创建的内容

在我们开始探索之前，如果您想使用除命令行之外的东西打开您的新项目，请打开 Eclipse。转到文件 > 新建 > 选择“PyDev 项目”。将 `ecomstore` 作为项目的名称输入，并将目录设置为项目所在的路径。（如果您使用了默认设置，如我一样，它应该已经为您输入了。）确保您选择与您系统上的 Python 版本相对应的正确版本，然后单击“完成”。经过一些快速的旋转后，`ecomstore` 文件夹应该出现在 Eclipse 的文件导航器中。

如果您一直在跟随，您的 `ecomstore` 文件夹中至少应该有四个项目：`__init__.py`, `manage.py`, `settings.py`, 和 `urls.py`。让我们依次查看每个文件，并简要地谈谈它们的功能：

`__init__.py`: 此文件应该是空的，它仅用于告诉您的系统您的 `ecomstore` 目录应该被视为一个 Python 模块。[^1]

`manage.py`: 一个本地 Python 文件，它使您能够运行各种命令来管理您的 Django 网站。您已经使用它来启动本地开发服务器。

[^1]: 您的系统上每个您希望被 Python 识别的目录都应该包含此文件。关于这些 `__init__.py` 文件的一个重要观点是：它们可以包含 Python 代码，并且可以通过导入目录的名称来导入。在这种情况下，由于我们的项目位于我们的系统 `PYTHONPATH` 中，因此导入 `ecomstore` 将导入 `__init__.py` 文件中的代码。

`urls.py`: 负责将传入的请求映射到相应响应的文件。它就像在手机普及之前电话接线员。当您在浏览器中输入 `http://yoursite.com/product/dwight-schrute-bobblehead/` 时，您会得到那个产品页面，您可以感谢 `urls.py` 文件。

`settings.py`: 一个配置文件，您将告诉您的网站使用哪个数据库。这是您放置网站范围配置数据的地方，例如 cookie 过期长度或信用卡处理器的凭据。使用此文件而不是在代码中使用这些值可以使应用程序更容易维护，并且如果需要更改这些值，这些值更容易更改。此文件实际上可以包含必要的 Python 语句。

随着需要时，我们将更详细地查看这些文件。现在，让我们花点时间设置我们的 MySQL 数据库。

## 创建 MySQL 数据库

为了设置 Django 项目的数据库，我们需要做以下三件事：

1.  创建一个新的数据库。
2.  创建一个新的 MySQL 用户并设置密码。
3.  授予新的 MySQL 用户操作数据库的权限。

我们不能在 Django 项目内部完成这些操作。对于这些，我们需要直接打开 MySQL 并动手操作。不要担心... 这并不像听起来那么困难。以您最舒适的方式打开您的本地 MySQL 服务器，以 root 用户访问权限。由于我使用的是 Unix 变体，我将从命令行执行此操作，但请随意使用更友好的 GUI。

执行以下命令：

```
mysql> CREATE DATABASE ecomstore CHARACTER SET utf8;
Query OK, 1 row affected (0.00 sec)

mysql> CREATE USER 'username'@'localhost' IDENTIFIED BY 'password';
Query OK, 0 rows affected (0.00 sec)

mysql> GRANT ALL ON ecomstore.* TO 'username'@'localhost';
Query OK, 0 rows affected (0.00 sec)
```

您可以随意更改数据库名称、用户名或密码（*特别是* 密码！）以适应您自己的情况。

### MySQL 存储引擎

在继续之前，关于 MySQL 表的一个重要注意事项。在内部，MySQL 提供了两种不同类型的存储引擎：`MyISAM` 和 `InnoDB`。默认情况下，你创建的表使用的是 `MyISAM` 存储引擎，它缺少处理*事务*的能力。事务基本上允许你以全部或无的方式执行数据上的多个操作；也就是说，如果在操作过程中出现任何问题，那么对数据库所做的任何更改都不会被提交。

`InnoDB` 存储引擎是为事务处理而设计的，在电子商务 Web 应用程序中的某些情况下可能特别有用。在这本书中，我们不会使用事务，所以我们将继续使用默认的 `MyISAM` 存储引擎来处理我们的数据库表。然而，你应该查阅 MySQL 文档[^2]，了解更多关于两种类型之间的差异，以确定哪一种更适合你的需求。此外，你还可以在 Django 文档[^3]中了解更多关于管理事务的内容。

[^2]: http://dev.mysql.com/doc/refman/5.0/en/storage-engines.html
[^3]: http://docs.djangoproject.com/en/dev/topics/db/transactions/

回到我们刚刚创建的数据库用户：为什么不直接使用当前状态下的数据库呢？我们这样做是出于安全考虑。当你第一次启动 MySQL 时，你很可能是以“root”身份登录，使用你在安装 MySQL 时指定的密码。这个 root 用户有权在任何数据库上执行任何命令。如果你在 Django 项目中使用 root 用户名和密码，并且有人入侵了你的 Django 文件，那么他们可以对 MySQL 数据库服务器上的所有数据库造成无法估量的损害。采取这一额外步骤可以限制他们对*仅* `ecomstore` 数据库造成的损害。把这看作是一种遏制策略。

很可能没有外部人员会黑入你的应用程序。一个更明显的可能性是，随着你的网站和组织的发展，你可能需要至少再雇佣一名开发者来帮助你维护应用程序。无论你选择雇佣谁，都存在一种可能性，即你的专业关系可能以不好的方式结束，你想要确保他们能够做的事情有限。即使这个特定的情况不适用于你，了解你现在所做选择的潜在后果也很重要。

### `mysql utf-8 collation` – what gives?

你会注意到，我们在创建数据库时通过明确将其设置为 `UTF-8` 来覆盖了默认字符集。这可能不是你想要的，你可以通过消除 `CREATE DATABASE` 命令中的“`CHARACTER SET utf8`”部分来关闭此设置。

将你的数据库设置为存储 Unicode[^4]文本的事实很重要，因为 Unicode 允许你存储带重音的字符，这些字符可能包含在客户名称和地址中。因此，你希望你的数据库支持存储 Unicode 文本。Django 也有一个非常擅长的国际化框架，因此你可以将你的网站显示为多种语言。我不会在这本书中介绍 Django 国际化框架，但如果你想在，比如说，使用西里尔字母的俄语中开始销售你的产品，你需要你的数据库支持 Unicode 文本。你可能需要考虑 `UTF-8` 在数据库中的优缺点，以及校对如何影响你的业务需求。你可以在 MySQL 文档[^5]中了解更多关于数据库校对设置的内容。

[^4]: http://unicode.org/
[^5]: http://dev.mysql.com/doc/refman/5.0/en/charset-server.html

配置这个设置的最简单方法是，在创建数据库时添加此设置。这将确保所有默认创建的表都使用 `UTF-8` 存储其数据，并以 `UTF-8` 字符集返回查询结果。

现在，我们已经设置了数据库，并配置了 `ecomstore` 用户，打开你的 `settings.py` 文件位于您的项目中。开始向下滚动...接近顶部，您应该看到一个数据库设置列表，以 `DATABASE_` 开头，全部为大写。这些设置应该是空字符串。根据您刚刚创建的数据库，将值更改为以下内容：

```
DATABASE_ENGINE = 'mysql' # 'postgresql_psycopg2',...
DATABASE_NAME = 'ecomstore' # 或数据库文件路径...
DATABASE_USER = 'username' # 与 sqlite3 不兼容。
DATABASE_PASSWORD = 'password' # 与 sqlite3 不兼容。
DATABASE_HOST = '' # 设置为空字符串以使用 localhost...
DATABASE_PORT = '' # 设置为空字符串以使用默认...
```

假设您已在本地上安装了 MySQL 服务器，您可以保留主机和端口为空白（它将假设 `localhost` 和 MySQL 默认端口 `3306`）。

`manage.py` 文件包含一个 `dbshell` 工具，它将在项目数据库中进入 MySQL 命令行界面，并提供一种测试数据库连接的方法。回到您的系统 shell，在项目根目录下，键入以下内容：

```
$ python manage.py dbshell
```

此命令应将您放入 MySQL 命令行界面。您现在以您刚刚创建的用户身份连接，正如您所期望的，您只能访问 `ecomstore` 数据库。您可以通过键入 `quit` 退出 MySQL 提示符。

如果在尝试进入 MySQL shell 时遇到错误，请检查 Django 向您显示的错误消息，并尝试确定问题所在。最常见的问题是尝试使用错误的数据库信息。再次检查 `settings.py` 中的数据库值，以确保它们包含正确的数据库凭据。

## 处理 Django 异常

既然我们已经完成了所有这些数据库设置工作，让我们通过让数据库为我们记录*异常*来充分利用它。异常是导致您的计算机程序（无论是 Python 程序还是 Django 网络项目）停止正常执行的不期望和异常条件。这可能是因为您的网站试图做它不允许做的事情，或者也许您将代码指向了一个不存在的文件。

出于实际原因，您希望预测代码中可能发生潜在异常的位置，并记录它们，以便您可以稍后审查（并希望修复）它们。尽管您可能是一位优秀的程序员，但一旦您将 Django 项目发布到野外，就有许多可能出错的事情，您希望有一种方法来跟踪这些问题。当然，在开发过程中跟踪这些异常是非常好的事情。这正是我们现在要使用数据库做的事情。

多亏了开源社区，已经有了一个解决方案，我们可以将其用于将 Django 异常记录到我们的数据库中。该软件包可在 http://code.google.com/p/djangodblog/ 获取。

请继续下载代码（您可能需要像我们在第一章中讨论的那样从子版本存储库中检出）到您选择的目录，进入该目录，并使用标准的 `distutils` 方法安装该软件包：

```
$ python setup.py install
```

这将提取代码到您的 Python `site-packages` 目录。一旦在您的机器上，您需要修改 `settings.py` 文件中的几个设置，以便开始记录。您的 `settings.py` 文件中有两个名为 `MIDDLEWARE_CLASSES` 的 Python 元组，以及 `INSTALLED_APPS`。

将 Django DB Log 中间件模块添加到 `MIDDLEWARE_CLASSES`：

```
MIDDLEWARE_CLASSES = (
    'django.middleware.common.CommonMiddleware',
    'django.contrib.sessions.middleware.SessionMiddleware',
    'django.contrib.auth.middleware.AuthenticationMiddleware',
    'djangodblog.DBLogMiddleware',
)
```

确保在该元组的最后一个项目后包含尾随逗号。Python 元组中的项目由逗号分隔，这是一个简单的概念，需要记住。问题出现在只有一个项目的 Python 元组中。在这种情况下，必须在唯一的项目后有一个逗号，以便 Python 识别它为有效的元组对象。您不需要在最后一个项目后加逗号，但遵循在元组中每个项目后加逗号的良好做法是好的。

默认情况下，`INSTALLED_APPS` 元组包含一些启用应用程序，以便您方便使用。然而，为了保持简单，我们将暂时禁用这四个，并添加 Django DB Log。您可以通过在要删除的每行开头放置 `#` 符号来注释 Python 文件中的行。编辑 `INSTALLED_APPS`，使其看起来像这样：

```
INSTALLED_APPS = (
    #'django.contrib.auth',
    #'django.contrib.contenttypes',
    #'django.contrib.sessions',
    #'django.contrib.sites',
    'djangodblog',
)
```

再次提醒，不要忘记在元组的最后一个（在这种情况下，只有一个）元素后加逗号。有了这个，回到您的 shell，并运行以下命令：

```
$ python manage.py syncdb
Creating table djangodblog_errorbatch
Creating table djangodblog_error
Installing index for djangodblog.ErrorBatch model
Installing index for djangodblog.Error model
```

如果您已设置数据库，您应该看到有关创建两个表的消息，并为它们添加了两个索引。您的 Django 项目现在将所有异常记录到名为 `djangodblog_error` 的数据库表中。我们现在需要的只是一个异常来捕获我们的应用程序。

## 模板和视图基础

既然我们已经设置了数据库，让我们通过检查 Django 模板系统（稍后更多关于异常的内容）来设置我们的第一个自定义网页。首先，让我们简要介绍一下 Django 如何处理对网站的请求：

1.  请求从客户端发送到服务器，并通过 web 服务器路由到我们的应用程序。
2.  URL 解析器检查请求，并将其与项目 `urls.py` 文件中指定的正则表达式集进行比较，这些正则表达式映射到称为*视图*的 Django 函数。
3.  将请求和 URL 提供的任何附加参数传递给相应的视图函数。
4.  在运行网站需要的任何逻辑之后，视图函数返回一个响应，通常是一个生成的 HTML 页面。

尽可能简单地定义一切，Django 应用程序不过是接受 HTTP 请求并返回 HTML 响应的一组 Python 函数。您的 `urls.py` 文件仅作为分发器，指导请求路由到哪些函数。在理论上，这可能听起来有点晦涩，所以让我们将其付诸实践。

以下是一个作为 Django 视图的 Python 函数的示例（您现在不需要输入此内容）：

```
def catalog(request):
    site_name = "Modern Musician"
    response_html = u"<html><body>Welcome to %s.</body></html>" % site_name
    return HttpResponse(response_html)
```

在这个过于简单的例子中，我们创建了两个字符串，使用字符串格式运算符（`%`）和 Python 字符串插值将一个嵌入到另一个中，并将它们传递给一个新的 `HttpResponse` 对象，然后将其返回到请求。为了使这个页面在现实世界中可用，我们只需要在 `urls.py` 文件中添加一个相应的条目，它可能看起来像这样：

```
urlpatterns = patterns('',
```

# 其他注释代码在此处。

(r '^catalog/$', 'ecomstore.views.catalog', )

基于此，如果您导航到 `http://localhost:8000/catalog`，您将看到您之前创建的欢迎信息。虽然这可能不是一个能帮您找到理想工作的代码示例，但它确实说明了 Django 视图的基本概念。

当然，面对我们示例中的这种简单性，这种方法的明显缺点是显而易见的，任何在网络上编码超过五分钟的人都会立即意识到。首先，您应该注意的是，我们只是将页面的基本 HTML 标签硬编码在一个 Python 字符串中。这对于“Hello World！”示例来说很合适，但绝对不适合实际应用。

这就是 Django 模板发挥作用的地方。在几乎所有实际情况下，您都会将项目目录中的一个文件加载到 Django 模板对象中，以便在响应中使用。这个文件将包含页面上的所有 HTML 标记，以及变量的占位符。

您还会注意到，我们使用了 Python 字符串格式化语法传递了站点的名称。

对于需要传递大量变量的较大页面，这可能会很快变成一个难以管理的头痛问题。幸运的是，Django 模板使用特殊对象 `上下文` 来管理它们的变量。

上下文对象接受一个可选参数，即一个包含名称-值对的 Python 字典。

这些值是您可以在模板中使用并在返回到响应时通过名称引用的变量。

因此，如果我们重构之前的行为以遵循 Django 标准，我们可能会在项目的模板目录（我们尚未创建）中创建一个名为 `sample.html` 的文件，包含以下 HTML：

```html
<html><body>欢迎来到 {{ site_name }}。</body></html>
```

然后，我们将修改我们的 Python 视图函数，使其看起来像这样：

```python
def catalog(request):
    my_context = Context({'site_name': 'Modern Musician'})
    response_html = return_to_string('sample.html', my_context)
    return HttpResponse(response_html)
```

这使得事情变得更加简单和灵活。您创建一个 `Context` 对象，并传递一个包含一个条目的 Python 字典：您站点的名称。然后，您调用 `return_to_string()` 函数，传递模板的名称和您创建的上下文对象。然后，像之前一样，您返回响应。

如果您现在对 Django 中事物如何真正结合在一起感到完全困惑，请不要担心。您可能想知道 Django 在加载模板文件时是如何知道去哪里查找的，或者为什么我们会在单个视图函数中的局部变量中指定我们站点的名称。我只是提供了这些示例，以便您了解如何创建模板以及传递任何变量的方法。

特别是，请注意模板中的双大括号：`{{ site_name }}`。这是 Django 的变量语法。当 Django 模板引擎解析此代码时，它将您的站点名称（在这种情况下，“Modern Musician”）放入 `{{ site_name }}` 占位符中。

## 高级模板与继承

作为 Django 程序员，您在开发网站时会非常频繁地加载模板和创建上下文对象。因此，您希望采取尽可能简单的方法。我们现在将离开理论示例的领域，并实现一个真正的页面，使用这些策略将贯穿本书的其余部分。

Django 中的模板通过称为 `模板继承` 的功能变得更加容易。如果您熟悉面向对象编程，模板继承与类继承非常相似：子模板继承其父模板的内容，并且可以在子模板中添加自定义内容以覆盖和扩展父模板的内容。

让我们将这个想法付诸实践。首先，在你的项目根目录下创建一个新的文件夹，命名为 `templates`。然后打开你的 `settings.py` 文件，找到变量 `TEMPLATE_DIRS`，默认情况下它应该是一个空元组。你需要将你的系统目录的绝对路径放入你计划存放模板文件的目录或目录中。在我使用的 Ubuntu 机器上，它看起来像这样：

```python
"/home/smoochy/eclipse/workspace/ecomstore/templates",
```

在 Windows 机器上，你的路径可能以 `C:/` 开头，并且应该只使用正斜杠。确保不要从资源管理器窗口复制反斜杠，因为它们不起作用。

关于我们刚才所做的事情，我想说几句：我们选择将模板文件放在项目内部的一个目录中。根据你的具体需求，这可能不是你想要的。Django 社区以及整个 Python 社区都以其最大的灵活性而自豪，能够重用你在其他 Django 项目中已经完成的工作是这种灵活性的重要组成部分。你的模板目录必须在你的项目内部...它几乎可以在你的系统上的任何地方，只要你的用户账户有适当的权限访问。

我选择将它们包含在我们的项目中，以保持简单和方便，并且因为我相当确信我将来要编写的任何网站都将有截然不同的布局需求，我想这样设置，以便在以后需要编辑一个网站时，我不必编辑所有网站。我更喜欢每个项目的模板与所有其他模板解耦，并且任何基本相似性都可以在开发初期从其他项目中复制。尽管有这种理念，如果你认为你将进行很多其他项目并且想将它们放在目录之外，我会是第一个坚持这样做的人。

通常，为了在模板方面给自己留出一些“回旋余地”，Django 模板应该有三层深度。第一层的模板包含你网站上所有 HTML 页面共有的所有元素，如打开和关闭 `html`、`head` 和 `body` 标签，以及 `head` 标签内的任何 `meta`、`link` 或 `script` 标签。直接位于其下的模板将包含你网站整体布局结构的 HTML，并使用 `id` 和 `class` 属性进行 CSS 样式标记。第三层和最后一层应包含特定于单个页面的内容。为了开始创建我们的模板，让我们看看将是对你网站上大多数 HTML 页面基本的需求。你可以安全地假设你将有一个文档类型声明，以及打开和关闭 `html`、`head`、`body`、`title` 和 `meta` 标签。在你的新创建的 `templates` 目录中创建一个文件，命名为 `base.html`。将以下代码放入该文件：

```html
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Strict//EN" "XHTML1-s.dtd" ><html xmlns="http://www.w3.org/1999/xhtml" xml:lang="en" lang="en" > 25
<head>
<meta http-equiv="ContentType" content="text/html; charset=utf-8" />
<title>{% block title %}{% if page_title %}{{ page_title }} - {% endif %}
{{ site_name }}{% endblock %}</title>
<meta name="keywords" content="{{ meta_keywords }}" />
<meta name="description" content="{{ meta_description }}" />
</head>
<body>
{% block site_wrapper %}{% endblock %}
</body></html>
```

好的，我看到教室后面有些人的手开始举起来了。我意识到我使用了双大括号来覆盖模板变量的占位符，但你还没有看到 Django 模板块。Django 在父模板中的块是为子模板中的内容预留的空间。所以，如果你创建一个继承自 `base.html` 的模板，你将能够在子模板中指定一个名为 `site_wrapper` 的块，并将你想要放入的内容放入其中。每当这些子模板之一被渲染时，`site_wrapper` 的内容将嵌套在你的 `base.html` 模板中。

不错，对吧？

Django 模板中我们定义的第一个模板块，称为 `title`，包含了一些用于我们网站 `head` 元素中相应标签的逻辑和变量。我们稍后会回到 `{% if %}` Django 模板块，但基本上，它们允许你以与代码相同的方式在你的模板中放置逻辑。当然，你放在模板中的实际逻辑量应该很小。尽管 Django 模板配备了处理编程流程的功能，但它们旨在作为应用程序的薄层表示。你应该将其使用量保持在最低，以保持模板简单易维护。

在这种情况下，我们的模板正在检查一个名为 `page_title` 的变量的存在，如果存在，则在该网站名称之前渲染它，并用破折号将它们分开。确保 `title` 块只在一行上，因为换行符将被包含在标签的内容中。

在标准 `meta` 标签内部还有两个用于元关键词和元描述的变量，我们将在编写视图函数时设置它们。

下一级应该包含将被网站上的大多数页面（如主页、分类和产品页面以及任何静态内容页面，如“关于我们”或“隐私政策”页面）使用的布局。这个布局将包括一个包含额外内容的侧边栏。当我们开始制作结账页面时，我们可能会创建一个不同的二级模板。我们希望给自己留出这样的选项，以便根据我们的需求更改页面。例如，我们可能会从结账页面中移除侧边栏，这样用户在结账过程中就不太可能分心并点击其他地方。

在你的模板目录中创建一个名为 `catalog.html` 的新文件，并放入以下内容：

```html
{% extends "base.html" %}

{% block site_wrapper %}

<div id="main">

<a href="#content" class="skip_link">跳转到主要内容</a>
```

# CHAPTER 2 ■ 创建 DJANGO 网站

<div id="banner">
<div class="bannerIEPadder">
<div class="cart_box">
[此处链接到购物车]
</div>
现代音乐家
</div>
</div>

<div id="navigation">
<div class="navIEPadder">
[此处放置导航]
</div>
</div>

<div id="middle">
<div id="sidebar">
<div class="sidebarIEPadder">
[此处放置搜索框]
<br />
[此处放置分类列表]
</div>
</div>

<div id="content">
<a name="content"></a>
<div class="contentIEPadder">
{% block content %}{% endblock %}
</div>
</div>
</div>

<div id="footer">
<div class="footerIEPadder">
[此处放置页脚]
</div>
</div>
</div>
{% endblock %}

关键是要确保`{% extends "base.html" %}`是文件的第一行。这是告诉 `catalog.html` 从 `base.html` 继承的指令。

在文件的其余部分，你可以看到我们已经用一些用于网站布局的标记覆盖了 `site_wrapper` 块的内容。我们还创建了一个名为 `content` 的新内容块，我们将用它来放置单个页面的内容。我们稍后将看到伴随这些标记的 CSS。

最后，在你的模板目录中创建第三个模板，我们将用它来制作主页，并将其命名为传统的 `index.html`。在该模板中，放入以下内容：

```
{% extends "catalog.html" %}

{% block content %}
<h2>欢迎！</h2>
{% endblock %}
```

我们的内容块包含一个友好的欢迎信息。仔细查看这三个模板，确保你理解从上到下的流程。稍后，我们将看到它们组合在一起的样子。

在继续之前，值得回顾我们的步骤并检查模板中用大括号和百分号开闭的块。我们使用它们在模板中创建块，但这些标签在 Django 模板中用途更广泛。它们用于 `if` 语句、`for` 循环、包括模板代码块以及其他与之前看到的`{% extends... %}`类似的指令。

我们将在本书的各个地方回到这些其他用途。

## 现在使用 `render_to_response()` 更方便

我们已经完成了所有这些设置模板的工作，现在我们必须测试它们，看看是否一切都已正确完成。我们还有更多的工作要做，但让我们先快速浏览一下到目前为止的布局。

Django 项目中的代码位于名为 `apps` 的单个子目录中，我们将在下一章中了解更多关于它们的信息。现在，我们将创建一个应用程序来存储这个简单预览的代码。在你的项目根目录中，执行以下命令来创建一个名为 `preview` 的应用程序：

```
$ python manage.py startapp preview
```

在这个新应用程序目录中，你应该会找到一个名为 `views.py` 的文件。打开该文件，并添加以下代码以创建一个单独的视图函数：

```
from django.shortcuts import render_to_response

def home(request):
    return render_to_response("index.html")
```

这很有趣。使用 `render_to_response()` 确实看起来比我们之前查看的示例视图要快得多。实际上，Django 开发者创建了 `render_to_response()` 函数，以便在我们编写 Django 视图函数时为我们做繁重的工作，这使得我们只需一行代码就能处理一个非常常见的用例。在我们的情况下，我们只是传递了要渲染的模板名称，但它还接受一个可选的第二个参数：一个包含变量的 Python 字典。`render_to_response()` 函数接收模板，用变量填充它，然后以 `HttpResponse` 的形式将生成的内容返回给我们。

在大多数 Web 框架中，例如 ASP.NET、PHP 和 Ruby on Rails，URL 被映射到文件系统中的一个文件，该文件包含应用程序代码，例如 `Default.aspx` 或 `index.php`。在 Django 中，你的 URL 最终会被映射到 Python 代码中的一个函数，该函数反过来在文件系统上渲染一个模板文件。这是一种不同的做事方式，但你会很快习惯的，所以不要担心。

因此，我们有一个简单的视图来测试我们的主页。不幸的是，我们还没有一种方法可以导航到它，所以打开你的 `urls.py` 文件并添加以下行：

```
urlpatterns += patterns('',
    #其他注释代码在这里
    (r'^catalog/$', 'preview.views.home'),
)
```

有了这个，回到 shell 并启动服务器（如果它还没有运行的话）：

```
$ python manage.py runserver
```

一旦启动，打开浏览器并导航到 `http://localhost:8000/catalog`。你应该会看到一些黑白文本，没有任何格式：

```
跳转到主要内容
[链接到购物车这里]
现代音乐家
[导航这里]
[搜索框这里]
[类别列表这里]
欢迎！
[页脚这里]
```

我们没有看到特别漂亮的东西，是因为我们还没有添加我们的 CSS 文件。没关系...我故意省略了这一步，这样我们就可以检查没有 CSS 标记的网站看起来如何。记住，有些人使用特殊的浏览器，这些浏览器不渲染 CSS，你不想阻止他们方便地使用你的网站。当然，产品页面的前面标记可能有些尴尬，但流程仍然良好，我们没有阻止任何人查看。

确保在开发的各个阶段检查你的网站，以确保布局看起来不错，元素在逻辑上是有序的，而不需要任何 CSS 样式。实际上，你不必每次都从模板代码中删除 CSS 链接来做这件事。如果你使用的是安装了 Firefox Accessibility Extension 工具栏的 Firefox，你可以通过切换“作者 CSS”设置来轻松地从“样式”菜单中禁用 CSS。

## 添加 CSS

还有一个谜团尚未解决，那就是 `catalog.html` 中的布局 CSS。要添加 CSS，在 Django 项目的根目录中创建一个名为 `static` 的目录，并在你的新 `static` 文件夹中创建一个名为 `css.css` 的文件。输入以下 CSS：

```css
*{
    margin:0;
    padding:0;
}

html{
    font-size:medium;
}

html,body{
    background-color:银色;
}

.cb{
    clear:both;
}

.fr{
    float:right;
}

.fl{
    float:left;
}

.bn{
    border:none;
}

#main{
    margin: 0 auto;
    width:900px;
    background-color:白色;
}

.bannerIEPadder, .sidebarIEPadder, .contentIEPadder{
    padding:10px;
}

.navIEPadder, .footerIEPadder{
    padding:5px;
}

#banner{
    width:900px;
    height:75px;
    background-color:深橙色;
    color:白色;
    font-size:36px;
    font-weight:bold;
    position:relative;
}

div.cart_box{
    position:absolute;
    top:10px;
    right:10px;
    font-size:medium;
}

div.cart_box a{
    color:white;
}

#sidebar{
    width:200px;
    float:left;;
}

#content{
    width:700px;
    float:left;
}

#footer{
    clear:both;
    background-color:#98AC5E;
    color:白色;
    text-align:center;
}

a.skip_link{
    position:absolute;
    left:-1000px;
    top:-1000px;
}
```

一些浏览器自带一些默认设置，例如元素的边距和填充。这些默认样式可能导致浏览器之间外观上的差异，因此解决方案是使用 CSS 重置将所有填充和边距设置为零。前面的代码包含一个 CSS 重置（即与星号 `*` 字符关联的样式），我将使用的一些基本类，以及我们 HTML 标记中包含的更具体的类和属性。可能让您感到惊讶的是，我们在页面顶部设置的“跳转到主要内容”链接。您会注意到我们正在使用 CSS 来隐藏此链接。

### 为什么是隐藏链接？

这是出于可访问性的考虑。视力受损的用户可能正在听页面标记被读给他们听，并且每当他们导航到新页面时，他们都必须从头开始听。这意味着在到达内容之前，他们可能需要听到横幅、导航和侧边栏的标记。在页面顶部放置跳转链接使他们能够直接跳转到页面内容的开始，从而使您的网站对使用屏幕阅读器的人更加易于使用。您会看到当 CSS 启用时，此链接对所有用户都是不可见的，因此它不会分散或干扰不需要它的人。如果 CSS 不可用或渲染，例如屏幕阅读器的情况，则它将出现在页面的顶部，位于标志之上。

### 为什么有“填充器”类？

您可能已经注意到，我在布局 div 中嵌套了一些 div，并且类名以“填充器”开头。我这样做是为了适应 IE 6 的盒模型问题。这与任何具有固定宽度和指定边框或填充的 div 元素有关。

例如，如果您有一个 500 像素宽的 div，并且有 10 像素的填充，符合标准的浏览器会将框扩展到总共 520 像素宽。然而，IE 6 将使您的 div 宽度为 500 像素，并在其中填充 10 像素，您的内容将被压缩到一个 480 像素宽的区域。简单的解决方案是不向具有固定宽度的任何元素添加填充、边框或边距。

我不是设计师或 CSS 专业人士，但这是我在尝试在主要浏览器之间保持布局一致性时看到的新手 CSS 开发者感到非常沮丧的问题之一。虽然这可能会或可能不会影响您（官方来说，IE 6 没有这个问题，尽管我在“正常”条件下遇到过），我认为了解这一点是有帮助的。您可以在以下位置了解更多关于此问题的信息：`http://en.wikipedia.org/wiki/Internet_Explorer_box_model_bug`。

现在我们需要将 CSS 文件附加到我们的模板文件中。这很简单，但在我们这样做之前，我们需要解决一个问题。当您在单台机器上开发您的网站时，所有内容都在该计算机上运行：数据库、图像、样式表、JavaScript 文件等等。然而，在实际部署到生产环境的网站中，这些项目通常被拆分到不同的机器上。Django 的创建者认为（并且有充分的理由）出于可扩展性的原因，提供您网站页面的服务器不应该提供托管和提供静态媒体（如样式表或图像）的服务器。

在开发阶段，配置 Apache 这样的完整 Web 服务器来提供您的网站静态媒体可能有点麻烦，因此在您本地开发时有一个解决方案。进入您的 `urls.py` 文件，并添加以下条目以引用包含您的 CSS 文件的静态目录：

```
urlpatterns = patterns('',
    # 其他注释代码在这里
    (r'^catalog/?', 'views.home'),
    (r'^static/(?P<path>.*)', 'django.views.static.serve',
     { 'document_root' : '/home/smoochy/eclipse/workspace/ecomstore/static' }),
)
```

这将使对您的网站发出的任何请求都指向您创建的静态目录。接下来，进入您的 `base.html` 文件，并在您的网站 head 中添加以下行：

```
<head>
    <link rel="Stylesheet" type="text/css" href="/static/css.css" />
    <meta http-equiv="ContentType" content="text/html; charset=utf-8" />
```

确保在 `href` 属性中的 `static` 前面包含斜杠。

这种方法是一个漏洞，尽管很有用，但在生产中绝对不应该使用。我们暂时为自己设置了东西，但绝对要记住稍后更改这一点。我们将在本书后面的部署章节中介绍您应该进行的更改以及如何正确操作。

可选地，您可以在 `urls.py` 文件中添加逻辑，仅在您的网站当前不在生产状态时将静态媒体路径作为 URL 条目包含。在部署您的网站之前，您应该做的一件事是将 `settings.py` 文件中的 `DEBUG` 属性设置为 `False`。您可以通过将 `settings` 模块导入到 `urls.py` 并添加它来有条件地执行此操作，如果 `DEBUG` 设置为 `True`：

```
from ecomstore import settings

urlpatterns = patterns('',
    # 其他 urlpatterns 定义在这里
)

if settings.DEBUG:
    urlpatterns += patterns('',
        (r'^static/(?P<path>.*)', 'django.views.static.serve',
         { 'document_root' : '/home/smoochy/eclipse/workspace/ecomstore/static' }),
    )
```

请注意，此代码块与第一个 `urlpatterns` 块分开，我们正在使用 `+=` 操作符，它将静态 URL 模式添加到现有的 `urlpatterns` 块中。

您可以在 `http://docs.djangoproject.com/en/dev/howto/static-files/` 上阅读更多有关此漏洞的建议。

![](img/index-57_1.jpg)

### 在 Windows 上提供静态内容

您刚刚设置的静态内容对于 Windows 用户来说可能会有一些不同。您可能需要使用以您的驱动器字母开头，并以与以下方式映射到目录的路径：

```
{ 'document_root': 'C:/Documents and Settings/Smoochy/Eclipse/Workspace/ecomstore/static' })
```

如前所述，请注意使用的是正斜杠而不是反斜杠。

现在，我们的 CSS 已经附加，请回到您的浏览器并刷新网站。您应该看到一个类似于图 2-2 的彩色布局。

***图 2-2.** 哇！我们的主页，可在 `http://localhost:8000/catalog` 上查看。*

我想重申一下我在第一章中提到的一个观点：我不是视觉设计师，我是一个程序员。

是的，编程代码是一种设计形式，但我对色彩理论一无所知，也无法告诉你这种橙色和绿色的颜色组合可能对我们的潜在客户产生什么心理影响。也许它会让他们发笑，也许这并不是一件好事。请记住，本书中的设计只是一个占位符。当您有资源和能力时，您可以雇佣一个设计师来重写您的 `catalog.html` 文件，使其看起来您想要的样子。

关于 CSS 的简要说明：对于非常大的网站，您可能希望将 CSS 拆分为多个文件，并将它们导入到您在网站 head 中的链接元素中。您可以将以下内容放入您的 `css.css` 文件中（必须是文件中的第一件事）：

```
@import 'layout.css';
@import 'styles.css';
@import 'links.css';
```

这三个其他文件的内容将与您的单个样式表一起下载。这对于划分 CSS 区域非常有用，尤其是在大型项目中，但请注意，您的每个`@import` 指令都会使您的网站加载需要额外的 HTTP 请求。为了性能优化，您不想“疯狂导入”并拥有 20 个导入，对于相对较小的文件。如果您的项目将非常小，就像我的项目一样，您可能最好像我一样，只使用一个 CSS 文件。

## 位置，位置，位置

在 `settings.py` 文件中，关于特定配置，我们重复了以下内容：在运行该项目的系统上的项目路径。例如，`settings.py` 中有两个地方，`urls.py` 中有一个地方包含以下路径：

`/home/smoochy/eclipse/workspace/ecomstore…`（等等）

显然，这并不理想，我们不仅希望这些信息在一个地方声明，而且它还应该根据项目环境在运行时自动确定。

事实上，Python 附带了一个非常简单的函数，该函数返回当前目录的路径作为字符串。以下代码将执行此操作，并返回 Unicode 字符串：

```
import os
os.path.abspath(os.path.dirname(__file__).decode('utf-8'))
```

简单来说。这种方法的一个问题是它不会在 Windows 上工作。如果您在 Windows 盒子上运行此函数，目录分隔符将是两个反斜杠：一个实际上是应该作为反斜杠的，另一个是转义反斜杠字符的。因此，我们可以通过将双反斜杠替换为单正斜杠来执行简单的查找和替换，以便在 Windows 盒子上正确地工作。

让我们在 `settings.py` 文件中设置一个常量，以封装此信息。在您的 `settings.py` 文件中，在文件顶部附近输入以下两行代码：

```
import os
```

# 适应 Windows 的 hack

`CURRENT_PATH = os.path.abspath(os.path.dirname(__file__).decode('utf-8')).replace('\\', '/')`

现在，无论您在配置文件中引用项目路径的任何地方，只需用 `CURRENT_PATH` 变量替换文本即可。以下是我的 `TEMPLATE_DIRS` 元组重新配置：

```python
TEMPLATE_DIRS = (
    os.path.join(CURRENT_PATH, 'templates'),
)
```

在这里，我们使用了 `os.path` 模块附带的其他方法。`join()` 函数接受 `CURRENT_PATH` 变量，并将其追加到子目录中。现在，如果您的项目在开发期间在多台机器之间移动（我的项目往往如此），并且无论您在部署网站时它在系统上的最终位置如何，您都不需要在每次移动后更改这些目录路径。

## 一个网站导航包含

我们已经为我们设置了开始开发网站页面的设置，但在我们继续之前，我将简要向您展示一个最后的模板项目。占位符 `[导航在此]` 将被一组锚元素替换，这些锚元素将链接到我们网站上的页面。这对于 HTML 专家来说很简单，我们可以现在就做。

在您的模板文件夹中创建一个名为 `tags` 的目录，并在 `tags` 目录中创建一个名为 `navigation.html` 的新文件。将以下 HTML 放入该文件：

```html
<ul>
    <li><a href="catalog">主页</a></li>
    <li><a href="catalog">关于</a></li>
    <li><a href="catalog">隐私</a></li>
    <li><a href="catalog">产品</a></li>
    <li><a href="catalog">联系</a></li>
</ul>
<div class="cb"></div>
```

接下来，打开您的项目 CSS 文件，并添加以下样式以用于我们的导航超链接列表：

```css
#navigation{
    width:900px;
    height:auto;
    background-color:#98AC5E;
    text-align:middle;
}
#navigation ul{
    list-style:none;
}
#navigation ul li{
    float:left;
    margin-right:15px;
}
#navigation ul li a{
    color:White;
    font-weight:bold;
    text-decoration:underline;
}
#navigation ul li a:hover{
    color:#616161;
    background-color:White;
    text-decoration:none;
}
```

您现在应该已经将此文件设置在项目中的：`templates/tags/navigation.html`。我们将使用 Django 模板选项，允许我们通过使用 `include` 指令将模板代码分离出来。打开您的 `catalog.html` 文件，并找到导航的占位符。将其替换为以下行：

```django
{% include 'navigation.html' %}
```

`include` 指令在您的模板目录中查找您指定的文件，如果找到，则将找到的 HTML 插入到模板文件中的该位置。如果您来自 PHP 背景，这应该对您来说非常熟悉。此模板与我们之前构建的继承模型无关。相反，它仅仅是一种将您的网站中的 HTML 块（在这种情况下，是导航）分离到单独的文件中的简单方法，您可以在模板中注入您想要的位置。这有助于使模板更易于管理，因为它允许您将大块 HTML 内容保留在基本模板之外，而基本模板应仅包含与整体网站结构相关的标记。

因此，有了这段代码，加载 `catalog` 页面。如果您收到错误，并且错误页面上的消息类似于 `TemplateSyntaxError` 以及有关在渲染异常时捕获的异常的消息，那么太好了。

您没有做错任何事情。记得本章前面我承诺您一个 Django 模板异常来测试我们的错误处理代码吗？我们的 `include` 标签不正确，因为我们没有指定正确的目录。记住，我们将 `navigation.html` 文件放入 `templates/tags/navigation.html`，而不是只放在我们的 `/模板` 目录中。我们的 Django 项目正在查找模板目录中的文件，而不是任何子目录中。

因此，为了修复您的 `include` 标签，将其更改为以下样子：

```django
{% include "tags/navigation.html" %}
```

再次尝试重新加载您的页面。您应该看到与之前相同的页面，但现在您应该在顶部有五个导航链接，根据您的 CSS 样式设计（并且点击时不会带您去任何地方）。

那么，让我们检查一下您刚才造成的那个异常。使用 `manage.py dbshell` 或其他方式进入您的数据库，并运行以下命令：

```sql
SELECT * FROM djangodblog_error;
```

您应该至少得到一行结果，最后一行应该包含与您遇到异常时页面上的 `TemplateSyntaxError` 相同的详细信息。那么，为什么我们费尽心机记录 Django 异常的详细信息，而我们可以清楚地看到抛出异常的页面上的异常详细信息呢？

如上一节所述，在生产环境中，将有一个关键的区别：您的网站不会以调试模式运行。在 `settings.py` 文件中，靠近顶部的地方有一个名为 `DEBUG` 的变量。

您会注意到，目前它被设置为 `True`。

这是您在部署之前需要更改的一件事，当您更改它时，Django 将在众多其他事情中，向您的网站用户显示一个定制的通用“抱歉，我们遇到了意外错误！”页面。最常见的两个错误是 404 页面未找到错误，当客户请求一个不存在的 URL 时返回，以及 500 内部服务器错误，如果 Django 抛出异常则会发生。在这种情况下显示的默认文件位于 Django 源代码的根模板文件夹中，分别命名为 `404.html` 和 `500.html`。

确保 `DEBUG` 设置为 `True` 对安全性有利，因为这些通用模板文件可以防止您的用户轻易地发现您正在使用 Django，或者阅读在调试模式下可能显示在错误页面上的您的网站代码的跟踪信息。然而，您需要将这些信息存储在某个地方，即使不是为了其他原因，至少也要让您知道异常发生的位置以及您可能需要修复的任何详细信息。这就是我们费尽心机将这些错误记录到数据库中的原因。

# 第二章：创建 Django 网站

最后一件事：现在您已经知道如何制作页面，您可能会想跳进去开始创建您的“隐私政策”或“联系”页面。请稍等片刻。有一个更简单的方法，使用 Django 的一个名为 `flatpages` 的应用程序，它可以帮助您在不创建大量静态模板文件的情况下完成这项工作。我们将在本书后面的章节中回到这个问题。

## 关于 URLs 的一言（或两言）

在我们开始编写模型和添加许多模板以继承 `catalog.html` 模板之前，让我们先谈谈 URLs。Django 的创建者不喜欢页面中混乱的 URLs。如果您曾经尝试手动输入一个看起来像这样的 URL：

`http://www.somesite.com/products/product.php?product_id=5674&category=bananas&lang=en-us`

那么您就知道这些是多么的糟糕和难以阅读。Django 以非常简单的方式处理更干净的 URLs 到其页面的映射。如果您曾经使用 Apache 的 `mod_rewrite` 来使您的 URLs 看起来更好，Django 内置了非常类似的功能。唯一的区别是，在 Django 中，映射是在您的 Web 应用程序级别处理的，而不是由 Web 服务器处理。这在您处理共享托管环境并且不允许直接调整 Apache conf 文件时尤其有用。

让我们快速看一下 URLs。您之前已经添加了一条关于 `catalog` 页面的行：

```python
urlpatterns = patterns('',
    #其他注释代码在这里
    (r'^catalog/$', 'views.home'),
)
```

`patterns` 元组中的每个条目都接受一个正则表达式和要调用的视图函数的名称作为其参数。我感觉到有些人可能会对第一部分感到有些惊讶。正则表达式？这些事情不是真的很复杂吗？Django 不是应该让我们更容易吗？

针对这三个问题的回答是：是的。正则表达式相当难以掌握。我的建议是不要担心它，因为您将要做的几乎所有事情都只会涉及到一小部分正则表达式技巧和窍门。而且，对于本书中没有涵盖的问题，通过一点 Google 搜索通常可以得到您想要的答案。

7 http://httpd.apache.org/docs/2.2/mod/mod_rewrite.html

## 总结

在本章中，我们奠定了许多重要的基础。我们创建了我们的 Django 应用程序，将异常记录配置到我们的数据库中，并为大多数网站页面设置了一个模板层次结构。我们现在有一个基本的网站布局和外观，它将作为我们在下一章设置所有后端架构时的简单界面。下一章，我们将充分利用我们的数据库，创建类别和产品。然后，我们将真正深入创建网站内容，创建它们相应的页面。