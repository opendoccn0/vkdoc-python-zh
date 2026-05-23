# 第六章 **创建用户账户**

我们可以向客户提供的一项服务是让他们创建账户，给他们一个用户名和密码，这样我们就可以跟踪有关客户的信息并帮助他们个性化用户体验。作为传统用户体验的一部分，许多网站在登录时显示一条消息，内容为：“欢迎，[你的名字在这里]！”？我们将在本章中这样做，而 Django 实际上提供了一个用户模型、登录视图函数、URL 模式和表单，这些都有助于快速轻松地开发用户页面，无需担心自己处理所有会话垃圾。

用户账户的另一个好处是它允许用户将他们的账单和发货地址信息存储在用户账户中，这样他们就可以在我们的网站上多次下订单而无需重复输入这些信息。我们将探讨如何使用 Django 用户配置文件来存储这些信息，它允许你将尽可能多的信息连接到默认的 Django 用户模型，尽管我们不会编辑用户模型代码的任何一行。

我们还将探讨如何限制对某些页面的访问，而不是其他页面。当我们创建订单历史和订单详情页面时，我们将向想要查看过去订单的注册用户提供这些页面，我们将看到如何使用 Python 装饰器使这一切变得轻而易举。

与源代码交朋友

在本书的前几部分，我多次引用了 Django 源代码来阐述我的观点。你可能在家里跟着做，深入到你的 PYTHONPATH 中，打开文件查看内部结构。

如果你之前避免查看 Django 源代码，因为你害怕看到什么，那么你现在没有运气了。幸运的是，在这一章中，我们没有太多工作要做，因为 Django 的创造者已经做了大量的基础工作和重活。

然而，在我们能够连接到这些管道之前，我们需要检查它们，并了解那里有什么。

这并不像听起来那么令人畏惧。例如，这是登录视图的代码，它是 Django 1.1 网络框架源代码的一部分。你可以在自己的系统中的 Django 安装目录下找到它，在*path*to/django/contrib/auth/views.py：

def login(request, template_name='registration/login.html',

redirect_field_name=REDIRECT_FIELD_NAME):

"显示登录表单并处理登录操作。"

redirect_to = request.REQUEST.get(redirect_field_name, '')

if request.method == "POST":

form = AuthenticationForm(data=request.POST)

if form.is_valid():

# 轻量级安全检查 -- 确保 redirect_to 不是垃圾。



if not redirect_to or '//' in redirect_to or ' ' in redirect_to:

redirect_to = settings.LOGIN_REDIRECT_URL

from django.contrib.auth import login

login(request, form.get_user())

if request.session.test_cookie_worked():

request.session.delete_test_cookie()

return HttpResponseRedirect(redirect_to)

else:

form = AuthenticationForm(request)

request.session.set_test_cookie()

if Site._meta.installed:

current_site = Site.objects.get_current()

else:

current_site = RequestSite(request)

return render_to_response(template_name, {

'form': form,

redirect_field_name: redirect_to,

'site_name': current_site.name,

}, context_instance=RequestContext(request))

login = never_cache(login)

如果你到目前为止一直在通过这本书中的示例进行操作，这应该看起来非常熟悉。我们本可以自己写这些代码。当然，这里可能有一些变量你可能不太理解，因为这个函数没有上下文，并且缺少导入语句，但你已经明白了它应该做什么。更重要的是，它确实有效，效果很好，所以我们将充分利用它。

在我们深入之前，导航到 Django 安装中的 contrib/auth 目录，看看那里的文件。你会看到典型的视图、模型、URL 模式、表单和后台连接模块的文件。我强烈建议我们在深入之前查看所有这些文件。你不必这么做--你有自由去完成本章的其余部分，添加处理用户认证的代码，并接受它对你来说有效。

但是，不要害羞。我甚至在我的系统 HOME 目录中设置了一个指向我的 Django 安装的符号链接，这样我可以轻松地直接进入它。

连接到 Django 的认证

Django 开箱即用的认证应用程序做了很多事情，但它并不做所有事情。作为一个完美的例子，登录 URL 根本不知道我们在上一章中连接的 SSL 中间件，但我们希望确保登录页面安全，以便用户密码不能在网络中被嗅探。我们可能还没有存储信用卡，但最终可能会这么做。

你绝对不应该考虑的一件事是修改 Django 本身的源代码。

你被允许这么做；Django 是开源的，你可以自由地按需修改。然而，我强烈建议你不要这么做，因为如果你想要升级，那将是一场噩梦。你将需要有一个系统来跟踪你对源代码所做的更改，以确保在升级时它们不会被压缩。

此外，在部署阶段，如果你可以直接使用 Django 源代码，那将很有帮助，因为它是 Django 开发者提供的，就像它现在这样。这样，你就不必担心创建自己的安装包来确保生产机器有它们需要的代码。只需将你自己的自定义更改保留在你的项目内部，在你的控制之下。



**猴见猴改**

由于 Python 是一种动态类型的编程语言，你实际上可以在不修改实际源代码文件的情况下对源代码进行编辑。

一个常见的例子是需要向 Django 用户模型添加一个额外的字段，用于存储用户注册信息。假设你想要添加一个 DateTime 字段来存储每个用户的生日。你可以在项目文件中使用以下代码在运行 manage.py syncdb 之前将字段添加到模型中：User.add_to_class('birthday', models.DateTimeField()) 以这种方式修改用户模型类被称为“猴改”。猴改利用了 Python 是解释型语言而不是像 C#或 Java 这样的编译型语言的事实。这使得你可以在 Python 中做一些在其他语言中不可能做的事情，例如直接在代码中修改类定义。解释型语言，如 Python，允许所谓的“鸭子类型”，这意味着你的代码并不那么关心*是什么*类，而是*它能做什么*。

话虽如此，在这个特定的情况下，实际上没有理由编辑用户模型来存储额外的信息，因为 Django 提供了用户资料，允许你存储额外的用户信息。我们将在本章后面讨论用户资料。

那么我们如何合并两者呢？我们将在项目中创建自己的 Django 应用程序来处理我们想要定制的认证部分，并覆盖这个应用程序内部的设置。我们不会更改源代码，但它将让我们能够精细控制我们使用 Django 和我们的自定义代码的程度。

依赖 Django 源代码的一个缺点是，你的项目将受到 Django 开发者在未来版本中做出的升级更改的影响。如果他们决定在源代码中更改登录表单，然后你升级所有机器，你的登录页面将会改变，而且可能不会立即清楚*为什么*。

对于我们的小网站来说，这不是太大的问题。此外，在我看来，创建 Django 的人非常聪明。他们不太可能做出任何重大的更改，除非这确实是一个改进，或者他们有非常好的理由（尽管我想你永远不知道……仁慈的独裁者仍然是一个独裁者）。

首先，我们需要做的第一件事是创建三个页面。第一个将是我们登录页面，其中包含一个表单，该表单将接受用户名和密码，让注册用户进行身份验证。第二个是注册页面，它将允许客户在网站上创建用户账户。最后一个将是一个“我的

-   在“账户”页面，将包含一个链接，客户可以在此设置与订单（我们将在下一节创建）相关的账单和配送信息。

-   此外，页面还将显示客户过去的订单摘要，以及一个链接到“更改密码”页面。

-   因此，让我们进入你的 shell，开始动手操作。在你的项目根目录下运行以下命令以创建新的账户应用：

```
$ python manage.py startapp accounts
```

-   确保将这个新的账户应用到你的`settings.py`文件中的`INSTALLED_APPS`元组中。

-   这个应用将用于包含我们所有的自定义设置，其中大部分将只是覆盖 Django 的默认设置。例如，我们将覆盖登录视图的 URL 模式，以便我们可以将 SSL 关键字参数设置为 True，并确保用户登录是安全的。

-   我们首先要做的是创建登录、注册、订单详情和“我的账户”页面。让我们在我们的新账户应用目录中创建一个名为`urls.py`的新文件，并添加以下三个 URL 定义：

```
from django.conf.urls.defaults import *
from ecomstore import settings

urlpatterns = patterns('ecomstore.accounts.views',
    (r'^register/$', 'register',
        {'template_name': 'registration/register.html', 'SSL': settings.ENABLE_SSL },
        'register'),
    (r'^my_account/$', 'my_account',
        {'template_name': 'registration/my_account.html'}, 'my_account'),
    (r'^order_details/(?P<order_id>[-\w]+)/$', 'order_details',
        {'template_name': 'registration/order_details.html'}, 'order_details'),
    (r'^order_info/$', 'order_info',
        {'template_name': 'registration/order_info.html'}, 'order_info'),
)

urlpatterns += patterns('django.contrib.auth.views',
    (r'^login/$', 'login', {'template_name': 'registration/login.html', 'SSL': settings.ENABLE_SSL }, 'login'),
)
```

-   你可以看到四个视图函数，用于注册、订单详情、我的账户和订单信息页面，它们将位于我们项目的账户应用目录中。最后一个视图，用于登录页面，位于 Django 源代码的另一个地方。因此，我们将它们分开成两个独立的`urlpatterns`定义，以便我们可以为系统中的每个视图函数前加上不同的路径。

-   注意，当我们定义第二个时，我们使用`+=`运算符简单地添加更多的 URL 条目到第一个中。

-   第六章：创建用户账户

-   注意，在`order_details` URL 条目中，我们再次使用了一个名为`order_id`的命名参数，它将是 URL 的可见部分，并确定页面应加载哪个订单的详情。

-   `order_info` URL 将在本章的第二部分使用。我只是在这里包含它，以便当我们在我们模板中包含订单信息页面的链接时，我们不会在查找 URL 条目时出错。

-   在这种情况下，登录视图已经为我们编写好了，所以让我们进一步向上链，为该页面创建模板文件。如果你回顾一下本章开头登录视图的代码，你应该会看到视图函数正在寻找一个名为`login.html`的文件，位于名为`registration`的目录中。如果你还没有这样做，请创建你的项目模板目录中的`registration`子目录，并在其中创建`login.html`文件。为登录页面添加以下代码：

```
{% extends "catalog.html" %}

{% block content %}

{% if form.errors %}

<ul class="errorlist">

<li>你输入了无效的用户名或密码。</li>

</ul>

<br />

{% endif %}

<form method="post" action="{% url django.contrib.auth.views.login %}">

<table summary="Login" id="login">

<caption>Login</caption>

<tr>

<td>{{ form.username.label_tag }}:</td>

<td>{{ form.username }}</td>

</tr>

<tr>

<td>{{ form.password.label_tag }}:</td>

<td>{{ form.password }}</td>

</tr>

<tr>

<td colspan="2" class="right">

<input type="submit" value="Login" />

</td>

</tr>

</table>

<input type="hidden" name="next" value="{{ next }}" />

</form>

{% endblock %}
```

最后，在 Django 源代码中有一个定义，在第四章中我们查看的 global_settings.py 文件中，为了确定我们的网站会话将保持多长时间。有三个与登录页面相关的定义，其中一个我们需要在我们的本地配置文件中覆盖。

打开您的 settings.py 文件，并添加以下代码行：

LOGIN_REDIRECT_URL = '*accounts*my_account/'

这是用户登录后将被重定向到的页面，在这种情况下，我们将其设置为我的账户页面。因此，如果用户点击我们将要创建的“登录”链接并使用登录表单登录，他们将被默认发送到我的账户页面。

接下来，让我们设置注册视图，以便新客户可以轻松地与我们设置用户账户。在这种情况下，表单类已经为我们创建好了，但我们需要为这个页面创建一个视图函数和模板。打开您账户应用目录中的 views.py 文件，并添加以下注册页面视图函数：

from django.contrib.auth.forms import UserCreationForm
from django.template import RequestContext
from django.shortcuts import render_to_response, get_object_or_404
from django.core import urlresolvers
from django.http import HttpResponseRedirect

def register(request, template_name="registration/register.html"):
    if request.method == 'POST':
        postdata = request.POST.copy()
        form = UserCreationForm(postdata)
        if form.is_valid():
            form.save()
            un = postdata.get('username','')
            pw = postdata.get('password1','')
            from django.contrib.auth import login, authenticate
            new_user = authenticate(username=un, password=pw)
            if new_user and new_user.is_active:
                login(request, new_user)
                url = urlresolvers.reverse('my_account')
                return HttpResponseRedirect(url)
            else:
                form = UserCreationForm()
                page_title = 'User Registration'
                return render_to_response(template_name, locals(),
                    context_instance=RequestContext(request))
    This single view contains a lot of the main functions that Django provides if you want to interact with the authentication of your users at a somewhat lower level. This takes data from a POST on your registration template and, if it validates per the rules of the form, saves the instance of the user to the database and retrieves the values from the username and password fields. Then, we call the authenticate() function, which takes the username and password as keyword arguments. If the user has been saved properly, this function returns the user instance. If not, it will return None.

Provided that authenticate() returns a valid user instance, we then call the login() function, which takes the current request object and the user instances as arguments. This gives the user a session on the site, effectively logging them in, right before we redirect them to the My Account page, where they’ll be greeted with our “Welcome, [username]!” message.

There is a difference between the authenticate() function and the login() function, even though the two sound the same in concept. authenticate() checks to see if there is a corresponding instance of User in the database that matches the supplied username and password. login() takes a User instance and creates a session for you that persists the user’s login across page requests. login() basically saves you from having to call authenticate() every time you want to make sure the user is who they claim to be, and lets you perform this check once, when they register or log in.

Next, we need to create the template file for the sign up page. Create a file called register.html inside your templates/registration directory and put the following code into it:

{% extends "catalog.html" %}
{% block content %}
<form action="." method="post">
<table summary="Register" id="register">
<caption>Sign Up For Your Account</caption>
{{ form.as_table }}
<tr>
<th></th>
<td>
<input type="submit" name="submit" value="Register" />
</td>
</tr>
</table>
</form>
{% endblock %}

这个模板简单地显示了 UserCreationForm，以 HTML 表格的形式呈现。三个字段的验证封装在表单类本身中，因此我们不需要做更多的事情来使页面工作。

**注意** 目前，密码没有最小长度要求。当我们讨论第 12 章中的安全性时，我们将重新访问注册页面，并更改它，以便对密码的长度和强度施加约束。

让我们在我们的导航中创建这些页面的链接，以及一个允许任何已登录用户轻松快速注销的链接，无论他们处于哪个页面。打开你的项目 tags 文件夹中的 navigation.html 文件，并添加一些额外的链接：

<ul>

<li><a href="{% url catalog_home %}">首页</a></li>

<li><a href="/about/">关于</a></li>

<li><a href="/privacy-policy/">隐私政策</a></li>

<li><a href="/contact/">联系</a></li>

**<li>**

**<a href="{% url my_account %}">我的账户</a>**

**</li>**

</ul>

**<div class="fr">**

**<ul>**

**<li>**

**{% if user.is_authenticated %}**

**<a href="{% url django.contrib.auth.views.logout %}">注销</a>**

**{% else %}**

**<a href="{% url register %}">注册</a>**

**</li>**

**<li>**

**<a href="{% url django.contrib.auth.views.login %}">登录</a>**

**{% endif %}**

**</li>**

**</ul>**

**</div>**

<div class="cb"></div>

![](img/index-184_1.jpg)



现在导航将有一个链接到我的账户页面。我们还在导航栏的右侧创建了一组链接，这些链接将根据用户是否登录而变化。如果他们已认证，将显示注销链接。如果他们未登录，我们将显示注册页面的注册链接和登录页面的登录链接。

我们还将做最后一件事：用户点击注销链接后，将被重定向到一个页面，告知他们已注销，我们将创建这个页面。在 templates 目录中的注册目录内创建一个名为 logged_out.html 的模板，并添加以下简单代码：

{% extends "catalog.html" %}

{% block content %}

<h1>您已注销！</h1>

{% endblock %}

这里没有太多的事情发生，但你可能考虑利用这个机会向新注销的用户展示一些有趣的产品推荐，比如数据库中标记为“特色”的产品。目前，这个简单的确认页面对我们来说就足够了。

不幸的是，这些页面在创建我的账户页面之前不会工作，因为这是新注册和登录的用户最终会被重定向到的页面。让我们现在创建这个页面。

我的账户页面

客户的我的账户页面将包含链接到他们在我们网站上放置的每个过去订单的详细信息页面，一个链接到他们可以更改账户密码的页面，以及一个链接到他们可以设置他们订单中使用的账单和发货信息的页面。最终结果将类似于图 6-1 所示。

***图 6-1.** 我们要达到的地方：最终的我的账户页面。*

在设计我们的我的账户页面时，我们需要考虑的一个关键区别是，访问此页面的权限将仅限于拥有用户账户且当前已登录的客户。如果他们尝试访问此页面但未登录，我们将将他们重定向到登录页面。

从这里，如果他们成功登录，我们将将他们重定向回他们之前的位置。

这种流程在互联网上很典型。如果你需要在用户获得某些内容之前进行用户认证，你想要确保将他们直接送回到他们登录之前的位置，这样他们就不需要点击多次后退按钮通过他们登录过程中经过的多个页面。

Django 使这变得很容易。我们可以将一个 Python 装饰器放在我们想要进行认证的每个视图上。

仅限于已登录的用户。如果他们未登录，将被发送到登录页面，在那里，如果他们成功验证，将被发送回他们试图访问的页面。

回到你的账户应用视图.py 模块中，添加以下导入语句和视图，用于“我的账户”页面：

```python
from ecomstore.checkout.models import Order, OrderItem

from django.contrib.auth.decorators import login_required

@login_required
def my_account(request, template_name="registration/my_account.html"):
    page_title = '我的账户'
    orders = Order.objects.filter(user=request.user)
    name = request.user.username
    return render_to_response(template_name, locals(),
                              context_instance=RequestContext(request))
```

通过使用`@login_required`装饰器，只有经过验证的用户才能访问`my_account()`视图函数。现在我们已经设置了视图，让我们创建模板文件。在`registration`目录中，创建名为`my_account.html`的模板文件，并按照惯例，输入以下模板代码：

```html
{% extends "catalog.html" %}

{% block content %}
<h1>我的账户</h1>
<strong>欢迎，{{ name|capfirst }}！</strong>
<br><br>

<fieldset class="my_account">
    <legend>订单历史</legend>
    {% for order in orders %}
    <a href="{{ order.get_absolute_url }}">
        订单编号#{{ order.id }} - {{ order.date|date }}（查看）
    </a>
    <br />
    {% empty %}
    您没有过往订单。
    {% endfor %}
</fieldset>

<br />

<fieldset class="my_account">
    <legend>账户设置</legend>
    <ul>
        <li><a href="{% url django.contrib.auth.views.password_change %}">更改密码</a></li>
        <li><a href="{% url order_info %}">编辑账单/配送信息</a></li>
    </ul>
</fieldset>

{% endblock %}
```

为了正确格式化，我们需要添加一些 CSS 样式。但在我们做到这一点之前，看看生成过往订单列表的循环。在这里，我们在`{% for %}`循环中使用了新的语法：161



```html
{% for item in item_list %}
<!-- 遍历结果 -->
{% empty %}
<!-- 如果 item_list 没有项目时显示 -->
{% endfor %}
```

如果你使用的是 Django 1.1 或更高版本，你可以在`{% for %}`循环中使用`{% empty %}`标签，以使循环更加简洁。如果你使用的是 Django 的旧版本，你可以将`{% for %}`循环嵌套在`{% if %}`块中，该块评估列表中是否有任何项目。如果列表为空，你可以在`{% else %}`块中放置你想要显示的内容。我们在购物车页面遍历用户购物车中的项目时使用了这种方法。

这个问题的最后一部分还缺少一个部分。目前，我们的`Order`模型上没有定义`get_absolute_url()`方法。现在我们有了 URL 条目，请继续添加此方法定义到`Order`模型中：

```python
@models.permalink
def get_absolute_url(self):
    return ('order_details', (), {'order_id': self.id})
```

当然，在我们继续之前，让我们将以下 CSS 样式添加到我们的样式表中：

```css
table#register {
    width: 100%;
}

table#register th, td {
    vertical-align: top;
}

fieldset.my_account {
    padding: 10px;
}

fieldset.my_account legend {
    font-weight: bold;
}

fieldset.my_account ul {
    list-style: none;
}

fieldset.my_account ul li {
    margin-bottom: 5px;
}
```

虽然这让我们非常接近我们想要达到的目标，但我们仍然缺少更改密码和订单详情页面，我们可以轻松地继续创建它们。

更改密码页面

创建更改密码页面非常简单。URL 和视图函数都为我们提供了，所以我们只需要创建视图函数所需的模板文件。在`templates/registration`目录中，创建两个名为`password_change_form.html`和`password_change_done.html`的文件。打开第一个文件并添加以下模板代码：

```html
{% extends "catalog.html" %}

{% block content %}
<form action="." method="post">
    <table>
        <caption>更改密码</caption>
        {{ form.as_table }}
    <tr>
        <td colspan="2" class="right">
```

<input type="submit" name="submit" value="Change" />

</td>

</tr>

</table>

</form>

{% endblock %}

然后，在用于向用户显示确认他们密码已更改的消息的第二个模板中，添加以下内容：

{% extends "catalog.html" %}

{% block content %}

<h1>Password Changed</h1>

您的密码已成功更改。

<br *><br* >

<a href="{% url catalog_home %}">继续购物</a>

{% endblock %}

这相当直接，模板只是使用了已经提供的内容。唯一的轻微定制是继续购物链接到主页。再次强调，这可能是说服用户他们网站上还有其他产品是不可或缺的另一种方式。

订单详情页面

登录用户在我们网站上放置的每个订单都将与该用户相关联，因此如果他们想返回并查看订单的详细信息，如总金额或购买的产品，他们可以从“我的账户”页面返回并获取详细信息。这基本上是我们向用户展示的收据页面的复制品，但它可以变得更加复杂并显示更多详细信息。我们不会允许用户在此页面上编辑订单。它将是一个只读摘要。

首先，让我们在 views.py 模块内部创建视图函数：

@login_required

def order_details(request, order_id, template_name="registration/order_details.html"):

order = get_object_or_404(Order, id=order_id, user=request.user)

page_title = 'Order Details for Order #' + order_id

order_items = OrderItem.objects.filter(order=order)

return render_to_response(template_name, locals(),

context_instance=RequestContext(request))



再次强调，对这个特定视图的访问仅限于登录用户。如果用户请求查看他们未下订单的订单的详细信息，则 filter()函数将找不到订单，并返回 404 未找到错误。

接下来，在模板的 registration 目录内部，创建一个名为 registration/order_details.html 的新文件，并输入以下代码，它只是简单地列出订单的详细信息：

{% extends "catalog.html" %}

{% load catalog_filters %}

{% block content %}

<table id="receipt">

<caption>

订单# {{ order.id }}的详细信息

</caption>

<thead>

<tr>

<th scope="col">名称</th>

<th scope="col">价格</th>

<th scope="col">数量</th>

<th class="right" scope="col">总计</th>

</tr>

</thead>

<tfoot>

<tr>

<td colspan="4" class="right" style="height:30px;">

订单总计: {{ order.total|currency }}

</td>

</tr>

</tfoot>

<tbody>

{% for item in order_items %}

<tr>

<td>

<a href="{{ item.get_absolute_url }}">

{{ item.name }}

</a>

</td>

<td>{{ item.price|currency }}</td>

<td>{{ item.quantity }}</td>

<td class="right">{{ item.total|currency }}</td>

</tr>

{% endfor %}

</tbody>

</table>

{% endblock %}

这并不复杂，但将使用户能够查看他们过去订单的详细信息。现在我们只需要在我们的结账过程中创建逻辑，将下订单时登录的用户与订单关联起来。让我们在上一章中创建的 checkout.py 模块中设置此功能。在 create_order()函数中，添加以下两行，将我们创建的订单与用户关联，如果他们在下订单时已认证：

现在，如果您在登录状态下尝试下订单，订单应该会显示在“订单历史”部分中的“我的账户”页面上。

我们的网站现在有了很多额外的功能，包括登录、注册以及允许用户查看他们过去订单和更改密码的页面，而无需做太多工作。现在，我们将探讨存储关于每个客户的自定义信息列表，扩展用户模型

使用 Django 自带的内置用户配置文件机制。

Django 用户配置文件

如果你在家里跟着我们做了，尽职尽责地编写了我们上一章创建结账系统时所做的代码，你可能已经完全厌倦了反复输入虚拟订单信息来测试你的代码并确保它正常工作。这个问题有几个解决方案。第一个是自动化测试，我们实际上可以用 Django 很轻松地完成，但这将是另一章的主题（有关 Django 测试套件的更多信息，请参阅第 14 章）。

第二个选项是我们不仅为自己，也为我们的客户提供的一种便利：让注册用户将联系信息、配送和账单信息作为其账户的一部分存储。当认证用户去结账时，我们将显示这些值作为结账表单的默认值，从而避免他们每次下订单时都必须输入这些信息的无聊和令人沮丧的任务。

将所有这些额外字段与每个用户一起存储不是我们应该轻视的事情。用户模型是 Django 源代码的一部分，正如我们已经确定的，我们不应该编辑它。

幸运的是，Django 配备了一个非常强大且灵活的解决方案：配置文件。我们定义一个具有与用户模型的外键关系的类，在这个模型内部创建一些字段，然后在 settings.py 文件中将该模型指定为用户配置文件，这样整个事情就真的非常正式了。

所以，让我们不再拖延，实施这个方案，并节省我们的客户一些打字时间。

抽象基类

如果我们查看我们想要与每个用户一起存储的订单模型字段列表，你会发现我们想要从订单模型逐字复制超过一打的字段到这个新的配置文件模型。虽然我们可以创建一个新的模型并将字段从订单模型复制粘贴过来，

但实际上有一个稍微更好的方法来解决这个问题，那就是通过使用 Django 抽象基类。

可以创建一个 Django 模型，它永远不会在数据库中拥有自己的表。相反，其他模型类可以从这个模型中继承，继承所有字段，这样你就可以自由地在尽可能多的模型中使用相同的字段定义。你只需要声明基模型为抽象的。

回顾一下我们的订单模型，让我们重新想象我们在上一章中创建的解决方案。我们可以轻松地从订单模型中剪切出大约 16 个字段，并将它们放入一个抽象基类中。

然后，我们将修改订单模型，使其从这个抽象模型定义中继承，这样基类中的那些字段仍然是订单模型的一部分。然后，我们可以创建我们的配置文件模型并从同一个基类继承，仅通过面向对象的魔法，它也将拥有相同的 16 个字段。图 6-2 很好地总结了这个过程。

![](img/index-190_1.jpg)



***图 6-2.** 使用抽象基类存储订单信息.*

所以，让我们花点时间重构我们在上一章中创建的模型定义。打开结账应用中的 models.py 模块，从订单模型中剪切出你想要与用户配置文件一起存储的定义，并将它们放入文件顶部的另一个类定义中，在订单和订单项模型之上，如下所示：

class BaseOrderInfo(models.Model):

class Meta:

abstract = True

#联系信息

email = models.EmailField(max_length=50)

phone = models.CharField(max_length=20)

#配送信息

shipping_name = models.CharField(max_length=50)

shipping_address_1 = models.CharField(max_length=50)

shipping_address_2 = models.CharField(max_length=50, blank=True)

shipping_city = models.CharField(max_length=50)

shipping_state = models.CharField(max_length=2)

shipping_country = models.CharField(max_length=50)

shipping_zip = models.CharField(max_length=10)

#账单信息

billing_name = models.CharField(max_length=50)

billing_address_1 = models.CharField(max_length=50)

billing_address_2 = models.CharField(max_length=50, blank=True)

billing_city = models.CharField(max_length=50)

billing_state = models.CharField(max_length=2)

billing_country = models.CharField(max_length=50)

billing_zip = models.CharField(max_length=10)

The abstract = True in the inner Meta class designates this model as a base class that will never get

its own data table, and should not normally be instantiated in our Python code. Following this example,

change the Order model class definition so that it inherits from this new BaseOrderInfo class:

class Order(BaseOrderInfo):

# *etc.*

假设你已经正确地从订单模型中切除了所有字段，你应该能够运行

manage.py syncdb 而没有任何效果。在这个阶段，从实际应用的角度来看，你的模型定义并没有

真正发生变化。你只是将信息移动到了另一个类中。

确保你不会将用户字段从订单类移动到基类中。虽然用户将作为订单和配置文件模型中使用的 ForeignKey 字段，但在配置文件模型中的声明将大不相同，即每个用户实例只允许有一个配置文件。虽然一个用户可以有多个订单（我们当然希望我们的用户每人都有很多订单！），但我们将数据库约束为每个用户只能创建一个配置文件。这将会非常类似于一对一的关系。

这实际上为我们创建用户配置文件模型留下了很少的工作要做。打开

你新账户应用中的 models.py 模块，创建以下模型定义：

from django.db import models

from django.contrib.auth.models import User

from ecomstore.checkout.models import BaseOrderInfo

class UserProfile(BaseOrderInfo):

user = models.ForeignKey(User, unique=True)

def __unicode__(self):

return 'User Profile for: ' + self.user.username

我们在这里唯一奇怪的事情是为用户字段定义添加了 unique=True 关键字参数，这实际上将数据库约束为每个用户只允许有一个 UserProfile 类的实例。因为我们从 BaseOrderInfo 类继承，所以这个配置文件模型将包含我们想要存储的所有其他关于订单信息的数据字段。

最后一件事：打开你的 settings.py 文件，并将配置文件模型添加为配置模块到你的

项目：

AUTH_PROFILE_MODULE = ‘accounts.userprofile’

这是包含模型定义的应用的名称，以及模型本身的名称，全部使用小写。有了这个定义，从你的 shell 中运行 manage.py syncdb，以创建新的用户配置文件表。一旦表创建完成，我们就可以继续创建我们的 UI 和其他处理用户配置文件数据的逻辑。

订单信息页面

我们首先需要的是一种捕捉用户想要输入的联系人、配送和账单信息的方法。为此，我们需要创建一个表单类。由于我们的表单严格基于我们模型的一部分数据，我们将子类化 ModelForm。在账户应用中创建一个名为 forms.py 的文件，并添加以下内容：167



from django import forms

from ecomstore.accounts.models import UserProfile

class UserProfileForm(forms.ModelForm):

class Meta:

model = UserProfile

exclude = ('user',)

和之前一样，我们只是绑定了模型名称并排除了一个用户字段，这样编辑表单的用户就不能操作这个字段的值。现在，我们需要检索我们的用户配置文件数据的功能，并在它们在我们的小表单中输入后设置它。在账户应用中，创建一个名为 profile.py 的新文件，并输入以下两个函数定义：从 ecomstore.accounts.models 导入 UserProfile

从 ecomstore.accounts.forms 导入 UserProfileForm

def retrieve(request):

'''注意，在尝试调用它之前需要认证用户'''

try:

profile = request.user.get_profile()

except UserProfile.DoesNotExist:

profile = UserProfile(user=request.user)

profile.save()

return profile

def set(request):

profile = retrieve(request)

profile_form = UserProfileForm(request.POST, instance=profile)

profile_form.save()

这两个简洁的函数充当了用户配置文件的简单获取和设置方法（不是官方 Python 意义上的）。retrieve() 尝试获取当前认证用户的配置文件。如果用户的配置文件尚未创建并且找不到，我们捕获 DoesNotExist 异常，并借此机会为用户创建和保存配置文件实例。注意，在野外调用此函数之前，我们需要确保我们正在处理一个通过 user.is_authenticated() 方法认证的用户。

第二个方法，set()，检索当前用户的配置文件，将来自 POST 请求的数据绑定到用户的配置文件数据实例，并将其保存到数据库。这也应该只在用户登录时调用，因为没有认证的用户调用 retrieve() 方法将导致错误。

接下来，我们只需要创建一个视图函数来将这些功能组合在一起。将以下

视图添加到 accounts/views.py 模块：

from ecomstore.accounts.forms import UserProfileForm

from ecomstore.accounts import profile

@login_required

def order_info(request, template_name="registration/order_info.html"):

if request.method == 'POST':

postdata = request.POST.copy()

form = UserProfileForm(postdata)

if form.is_valid():

profile.set(request)

url = urlresolvers.reverse('my_account')

return HttpResponseRedirect(url)

else:

user_profile = profile.retrieve(request)

form = UserProfileForm(instance=user_profile)

page_title = 'Edit Order Information'

return render_to_response(template_name, locals(), context_instance=RequestContext(request))

现在，由于我们已经从本章的第一部分获得了 URL，我们现在需要做的就是创建相应的模板文件。在 templates/registration 目录中创建 order_info.html，并添加以下模板代码：

{% extends "catalog.html" %}

{% block content %}

<h1>Edit Order Information</h1>

{{ response }}

{% if error_message %}

<ul class="errorlist">

<li>{{ error_message }}</li>

</ul>

{% endif %}

<form action="." method="post">

<table>

{{ form.as_table }}

</table>

<table>

<tr>

<th colspan="2">

<input type="submit" value="Save Information" class="submit" />

</th>

</tr>

</table>

</form>

{% endblock %}

为了节省空间，并确保模板代码不会扩展到两页，我决定只将表单渲染为 HTML 表格。然而，在您可以从 Apress 网站下载的源代码中，我重新使用了上一章的 {% form_table_row %} 包含标签。

更新结账页面

现在，注册用户可以存储订单信息了，我们需要将这个新功能连接到结账流程中。首先需要做的是，如果客户已认证，将存储的订单信息绑定到结账表单中。这需要对 show_checkout() 视图函数进行小小的调整。

打开 views.py 模块，并在请求不是 POST 的情况下，在 else 块中添加以下内容：

error_message = 'Correct the errors below'

else:

**if request.user.is_authenticated():**

CHAPTER 6 ■ CREATING USER ACCOUNTS

**user_profile = profile.retrieve(request)**

**form = CheckoutForm(instance=user_profile)**

**else:**

**form = CheckoutForm()**

page_title = 'Checkout'

然后，我们需要更新 create_order() 函数，以便如果订单成功提交并且用户已登录，我们将自动将信息存储在用户配置文件中。这样，下次他们在我们的网站上下单时，我们已经有他们的过去订单信息存储了。

在 checkout.py 模块中，在 return 行之前添加以下内容到 create_order() 函数中：

cart.empty_cart(request)

**# save profile info for future orders**

**if request.user.is_authenticated():**

## **from ecomstore.accounts import profile**

**profile.set(request)**

# 返回新的订单对象

return order

注意，在这里，我选择在函数中间进行导入。虽然这通常不是

我编写 Python 代码的方式，但我只是在这个例子中使用它来使代码更简洁。

在继续前进之前，我还要在结账模板中添加一个最后的细节。如果

一个有账户的客户在没有登录的情况下导航到结账页面，我们仍然想

给他们提供登录的机会，并使用我们存储在他们账户中的现有订单信息。

记住，当匿名用户尝试访问需要有效登录的页面时，我们会

重定向到登录页面。在此之后，如果他们提供了有效的登录凭据并经过身份验证，登录页面会

将他们重定向回他们之前被重定向的页面。它是通过将页面的路径

放入登录页面的 URL 中实现的。因此，此登录页面的 URL：

http://www.example.com/login/?next=*accounts*my_account/

一旦用户成功登录，就会重定向回我的账户页面。我们可以利用这一点

并轻松地从结账页面构建一个链接到登录页面，鼓励客户登录他们的账户（如果他们有）。然后，一旦他们经过身份验证，登录页面

将他们发送回已认证的结账页面，现在他们的订单配置文件信息现在

绑定到结账表单。

在 checkout.html 模板的上部，在 h1 元素上方，放置以下代码块：

{% if not request.user.is_authenticated %}

<div class="fr">

<a href="{% url login %}?next={{ request.path }}">

有账户吗？<br />现在登录！

</a>

</div>

{% endif %}

现在我们有一个链接，如果用户未登录，就会显示出来，告诉他们

在开始填写订单表单之前可以登录。

这个小代码块可以完美地作为一个包含标签。注意，我们可能会在网站的其他几个地方使用它，你可能需要显示一个链接到登录页面的链接，在用户登录后会将他们重定向回这个页面。唯一可能改变的是链接的文本。请随意将其从结账模板移出，放入一个自定义 Django 模板标签，你可以在其他地方使用它。

总结

我们在本章做了很多事情，尽管我们实际上并不需要编写很多自己的代码。事实上，本章中几乎没有什么是你不能从自己的在线文档中获得的。然而，这并不意味着我们刚才所做的一切就不重要：我们的电子商务模块现在有一个身份验证系统，包括登录和注册页面，以及存储客户订单信息的能力，这样他们就不需要每次在我们网站上下单时都输入手腕。

在你整个测试运行之后，你可能会发现 Django 的默认设置并不完全适合你。这实际上是很可能的，因为 Django 身份验证系统肯定不是为所有人设计的。它只是为那些想要节省大量开发时间以快速搭建一个完全功能网站的人设计的。即使它不是你感觉你的网站需要的 100%，它也应该已经完成了大部分工作。

在下一章中，我们将创建新的模型来处理我们的产品图片，用闪亮的图片来吸引客户购买我们希望他们购买的商品。

