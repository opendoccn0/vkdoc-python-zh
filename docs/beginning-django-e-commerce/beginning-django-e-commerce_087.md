# 常规操作…

page_title = '搜索结果：' + q

return render_to_response(template_name, locals(),

context_instance=RequestContext(request))

这里针对单个视图有很多代码，所以让我们一步步来看一下发生了什么。首先，我们从 URL 中获取页码和搜索文本。我们尝试将页码解析为整数，如果出现任何错误，则回退到第一页。如果没有页码，我们也默认为第一页。

然后，我们从之前构建的查询函数中获取查询结果，并使用它来创建一个新的分页器实例。使用我们刚刚解析出的页码，我们在分页器对象上获取当前页，并检索相应的 object_list，这是我们匹配产品的列表。

我们存储搜索词，然后返回当前模板给用户。

接下来，我们需要连接 URL。在你的新搜索应用中创建一个名为 urls.py 的新文件，并添加以下代码：

from django.conf.urls.defaults import *

urlpatterns = patterns('ecomstore.search.views',

(r'^results/$','results',{'template_name': 'search/results.html'}, 'search_results'),

)

然后在项目根目录中的 urls.py 文件内，向 urlpatterns 添加以下行：

(r'^search/', include('search.urls')),

当然，我们还没有创建这个模板，所以让我们添加这个文件，以便我们的客户能够真正看到产品搜索结果。在你的模板目录中，创建一个新的子目录并命名为 search，以对应我们的新应用，并创建一个名为 results.html 的新文件：

{% extends "catalog.html" %}

{% load search_tags %}

{% block content %}

<h1>搜索结果：'{{ q }}'</h1>

{% for p in results %}

{% include 'tags/product_thumbnail.html' %}

{% empty %}

未找到与这些搜索词匹配的产品。

![](img/index-215_1.jpg)

CHAPTER 8 ■ 实现产品搜索

{% endfor %}

<div class="cb">&nbsp;</div>

{% pagination_links request paginator %}

{% endblock %}

你可能还会考虑在没有任何匹配搜索词的情况下添加一些其他内容，例如特色产品或其他推荐商品。（我们将在下一章中探讨如何制作产品推荐。）

最后，我们需要添加的最后一件东西是搜索框本身，在左侧列中，以便客户可以从网站的每个页面进行搜索。打开你的网站目录.html 模板，在 extends 指令下方添加一行（但不在 extends 指令上方）来加载新的搜索标签：

{% load search_tags %}

然后，找到方括号中的占位文本：

[搜索框在此处]

并将其替换为新的搜索框标签，传递当前请求对象：

{% search_box request %}

现在我们已经在网站上启用了搜索功能。搜索框将出现在每个页面上，如果用户输入一些文本并点击搜索按钮，他们将被带到包含与查询匹配的产品缩略图的搜索结果页面。

如果你网站上还没有那么多产品，并且想测试产品分页是否正确工作，只需将 PRODUCTS_PER_PAGE 变量更改为一个远低于 1 或 2 的值，然后尝试进行搜索。如果你有超过一个或两个产品，并且你的查询匹配的数量超过这个数量，你应该能够看到分页链接正在起作用。

***图 8-1.** 完成的搜索结果页面，每页显示一个产品。*

此外，你可能对查看查询发送到数据库的原始 SQL 输出感兴趣。为此，只需将以下代码片段添加到 results()视图函数中，在创建结果 QuerySet 的调用下方：search_query = results.query

然后在你的结果模板中，只需在结果下方某处输出变量{{ search_query }}。这将允许你看到实际运行的 SQL 以获取搜索结果。

第三方搜索解决方案

我们的搜索解决方案对于小型到中型电子商务网站非常适用，因为它可以找到




精确的结果和快速运行。然而，随着您的产品目录增长，您可能需要调整和升级您的搜索算法，以适应它。

我们实施的解决方案确实有一些局限性。最值得注意的是，它不根据单复数变化匹配单词。例如，搜索“rubys”或“rubies”不会匹配 Ruby Axe 吉他，尽管我们在产品名称字段中输入了一些“ruby”的变体。

对于更复杂的情况，例如这种情况，您可能希望实施一个包含全文搜索的解决方案，MySQL 和 PostgreSQL 数据库引擎都支持全文搜索。一个非常好的解决方案是查看 django-sphinx1，它允许您将 Django ORM 和您的模型连接到 Sphinx2 全文搜索引擎。

django-sphinx 确实需要您下载和编译 Sphinx 源代码。如果您感到不安，您可以考虑使用 Haystack3 搜索包来代替您的 Django 应用程序。Haystack 是一个完全用 Python 实现的搜索解决方案，您可以将它连接到您的模型。

总结

在本章中，我们为网站上的产品创建了一个工作的内部搜索解决方案。在这个过程中，我们了解了一些 Django 为开发者提供的额外功能，帮助我们使网站更具可扩展性。Paginator 类是一个处理大量查询数据时极其有用的工具。

现在，您可以考虑回到分类页面并添加分页控件。我们还了解了如何使用自定义模型 Manager 类来减少 ORM 查询中的重复。

现在，我们已经从网站的不同地方收集了各种类型的数据，我们将在下一章中看看如何将其用于良好的用途，通过使用它来向客户推荐产品。

1 http://code.google.com/p/django-sphinx/
2 http://www.sphinxsearch.com/
3 http://haystacksearch.org/

**第 9 章**

■ ■ ■

**智能交叉销售**

我们有效地沟通的能力取决于我们作为物种识别模式的能力。在口头交流中，我们的大脑正在解释听觉信号并将它们分解成模式，这些模式使我们能够解读说话者传达的信息。思考人类语言的确切起源很有趣。可能是一个穴居人注意到一只大型剑齿虎从远处悄悄地接近他的同伴穴居人兄弟，并感到有必要大声尖叫，警告即将到来的猫攻击。我们在纸张和其他物品上画一些小鸡爪印，其他人能够阅读这些小鸡爪印，因为他们能够识别书写中的模式。当然，如果您处理的是医生的处方，那么您需要获得高级药剂师学位，才能确定医生在那一小块纸上到底写了什么。

幸运的是，我们已经超越了警告同伴关于沥青坑或长毛象践踏危险的必要性。然而，作为在线商人，您的生存仍然在很大程度上取决于您与客户沟通的能力。您需要能够通过查看他们如何使用您的网站来辨别他们的购物行为，然后通过帮助他们作为个体与他们交谈，将他们提供的信息转化为自己的优势。

在本章中，我们将构建主页。虽然我们没有创建我们网站的每个方面，但我们有足够的数据来创建基于用户浏览习惯的产品推荐。我们还将通过在每个产品页面上设置智能产品交叉销售来帮助他们浏览我们的网站。

游戏的目标始终是增加收入。既然这取决于我们与每个客户交谈的能力，尽可能个性化，让我们看看我们的客户已经对我们说了什么。

产品页面推荐



无论你是否已经考虑过，在您的网站上购物的客户正在向您提供大量关于他们自己的信息。当然，你可能还不知道他们的名字或他们住在哪里，但一旦他们访问您的网站，他们就会给出一些关于他们是什么样的人的反馈。这取决于你识别他们提供的信息，以及如何最好地利用这些信息来帮助他们更有效地使用您的网站。这样，我们希望提高我们网站为客户提供的价值，增强他们的购物体验，并希望从每位客户那里获得更多的销售收入。

那么，我们的客户在告诉我们什么呢？想想你的客户目前是如何与你的网站互动的。他们可以浏览类别，浏览产品，将产品添加到购物车，下订单，并搜索产品目录。实际上，我们可以用这些数据做很多事情，尽管这个列表相当短。让我们逐一看看这些，从产品页面本身可以做什么开始。

基于订单的过滤

在创建产品推荐时，我们有一个选项是手动创建产品之间的关系。我们可以创建一个新的“关系”模型，并根据我们手动指定的产品进行推荐。然而，这种方法很繁琐，而且随着我们网站上产品的数量增加，这种方法不会扩展。

对我们来说，最容易的事情是查看我们的订单历史。客户可以创建包含多个项目的订单。因此，如果一个客户订购了 Backwater Boondocks Banjo 和一套 Superior Brand Banjo 弦，那么查看 Backwater Boondocks Banjo 的其他客户可能对同一套 Superior Brand Banjo 弦也感兴趣。从逻辑上讲，我们应该在 banjo 页面上显示这组 banjo 弦，因为未来客户很可能也会想购买这个产品。如果你要在产品页面上标记这些产品推荐，你可能会使用以下文本：“与该产品一起购买……”

在代码中这样做是一个相当简单的过程。我们只需要查找任何包含我们感兴趣评估的给定产品的订单：

```python
my_product = Product.active.filter(name="Ruby Axe Guitar")
orders = Order.objects.filter(orderitem__product=my_product)
```

然后，我们查找那些订单中的任何订单项，但不是 Ruby Axe Guitar：

```python
order_items = OrderItem.objects.filter(order__in=orders).exclude(product=my_product)
```

从这些中，我们只需要从订单项列表中获取相关产品。我们在结果集上调用 distinct()方法，以消除任何重复项：

```python
products = Product.active.filter(orderitem__in=order_items).distinct()
```

最有意义的是将这些产品推荐作为我们可以调用模型实例的方法。打开 models.py，并将此方法添加到 Product 模型中：

```python
def cross_sells(self):
    from ecomstore.checkout.models import Order, OrderItem

    orders = Order.objects.filter(orderitem__product=self)
    order_items = OrderItem.objects.filter(order__in=orders).exclude(product=self)
    products = Product.active.filter(orderitem__in=order_items).distinct()

    return products
```

请注意，我们在方法中而不是在文件顶部执行 Order 和 OrderItem 模型的导入。在这种情况下，这是故意的。你看，OrderItem 模型依赖于 Product 模型本身，我们在文件顶部导入它。如果我们试图在包含 Product 模型的文件顶部导入 OrderItem 模型，我们会得到一个导入错误，因为我们有一系列导致循环的导入。例如，假设你有一个名为 A 的类在一个名为 A 的模块中，另一个模块中有一个名为 B 的类。模块 A 导入类 B，模块 B 导入类 A。我们这里有一个循环依赖，当运行此代码时，Python 会非常困惑它应该做什么。这类情况会导致运行时错误，这在你的代码中很难追踪。最好的解决方案是更改你在代码中执行导入语句的位置，或者将内容移动到不同的模块中。

基于客户的订单过滤

当然，一个更强大的方法是在网站上查看所有注册客户，并查看其中哪些客户购买了当前查看的产品。然后，对于每个客户，查询出他们在所有过去订单中购买的其他所有产品。我们可以推荐这些产品，因为其他客户可能也可能会对这些产品感兴趣。

这是一个衡量产品之间相似性的更精细和更准确的方法，因为用户可能随着时间的推移在网站上放置多个订单，也许每个订单只订购一个产品。通过查看用户曾经订购的所有产品，我们能够访问到给定用户偏好的更广泛范围，而不仅仅局限于单个订单的数据。

这种方法的结果可以用以下文本标记：“购买此产品的客户还购买了……”

基于客户的推荐生成相当简单。首先，我们只需要查询购买当前产品的所有用户：

```python
my_product = Product.active.filter(name="Ruby Axe Guitar")
users = User.objects.filter(order__orderitem__product=my_product)
```

注意 filter 中的长字符串模型名称，由两个下划线字符分隔；这一行代码正在执行多个跨四个表的连接，从用户的订单到每个订单的项目，再到每个项目的相关产品。这是在数据库级别执行了大量工作，而我们自己的工作却很少。

然后，我们获取客户在我们网站上订购的所有项目列表（当然，不包括当前产品）：

```python
items = OrderItem.objects.filter(order__user__in=users).exclude(product=self)
```

然后，我们只需要获取在这个订单项批次中找到的独立产品列表：

```python
products = Product.active.filter(orderitem__in=items).distinct()
```

将这些放在一起，我们得到以下方法定义，你可以像基于订单的方法一样将其添加到 Product 模型中：

```python
def cross_sells_user(self):
    from ecomstore.checkout.models import Order, OrderItem
    from django.contrib.auth.models import User

    users = User.objects.filter(order__orderitem__product=self)
    items = OrderItem.objects.filter(order__user__in=users).exclude(product=self)
    products = Product.active.filter(orderitem__in=items).distinct()

    return products
```

因此，现在我们有两种方法，它们以两种略有不同的方式检索产品推荐。你可以选择使用其中任何一个，但我们真的不应该在这两者之间做出选择。通过一些重构，我们应该能够轻松地将这两种方法结合起来，并基于两种系统获取产品推荐。

当然，我们有两种独立的方法来获取产品推荐，它们以两种略有不同的方式工作，虽然我们可以使用任何一个，但我们真的不应该在这两者之间做出选择。通过一些重构，我们应该能够轻松地将这两种方法结合起来，并基于两种系统获取产品推荐。




方式。我们获取包含当前产品的订单列表，以及购买过当前产品的用户。然后，使用两个自定义的 Q 对象，根据两个标准过滤订单项。然后，我们以与上次两种方法相同的方式请求产品，并将结果集返回给调用函数。

以下方法是我们混合方法：

```python
def cross_sells_hybrid(self):
    from ecomstore.checkout.models import Order, OrderItem
    from django.contrib.auth.models import User
    from django.db.models import Q

    orders = Order.objects.filter(orderitem__product=self)
    users = User.objects.filter(order__orderitem__product=self)
    items = OrderItem.objects.filter(Q(order__in=orders) | Q(order__user__in=users)).exclude(product=self)
    products = Product.active.filter(orderitem__in=items).distinct()

    return products
```

您可以随意将此方法添加到您的产品模型中供您使用。为了在您的目录/产品.html 模板中使用这些方法，只需在产品页面上的产品详情下方（但在产品描述上方）添加以下内容：

```html
</form>
<div class="cb"><br><br></div>
<h3>相关产品</h3>
{% for p in p.cross_sells_hybrid %}
{% include 'tags/product_thumbnail.html' %}
{% empty %}
<h3>没有相关产品。</h3>
{% endfor %}
<div class="cb"><br><br></div>
<h3>产品描述</h3>
```

您可以使用这三种方法中任何一种，以获得您当前网站最准确的结果。在产品首次发布初期，在您没有任何订单历史之前，您可能尝试一些更简单的方法，例如仅推荐同一类别中的其他产品。然后，一旦您有一些数据可以依据，就可以切换到更复杂的方法之一。

主页推荐

现在，让我们将注意力从产品页面转移到主页。来到您的网站并最终停留在主页的客户可以分为两大类：第一类是以前从未访问过您网站的首次客户，第二类是以前访问过您网站的客户。

第一组相对容易处理；您只需列出您的“特色产品”。

然而，一旦客户来到您的网站，无论他们是否登录并创建账户，他们都在向您提供一些非常有用的信息。他们可能在您的网站上搜索东西，将东西添加到他们的购物车，或者查看他们感兴趣的产品页面。

您可以使用这些信息向他们展示可能对每个客户都有兴趣的产品。

第 9 章 ■ 智能交叉销售

以我们的音乐网站上的搜索框为例。一旦我们让 John Q. Fratboy 进入我们的网站并到达我们的着陆页，并说服他我们是网上最好的乐器网站，他可能会直接点击搜索框并开始输入一些小字块，寻找他想要的那些激进的民谣吉他弦，这样他就可以在喷太多古龙水的情况下演奏 Jack Johnson 的歌曲，并希望吸引在宿舍外树下闲逛的女士们。

主要观点是我们应该跟踪 John 的每一次搜索，以便我们可以在以后确定他正在寻找民谣吉他弦，这样我们就可以在以后直接向他展示与该产品直接相关的产品推荐。

跟踪每个用户

因此，现在我们必须找出如何存储和检索任何给定用户在我们网站上输入的搜索词。目前，我们存储每个经过身份验证的用户的 IP 地址和用户实例，以及每个搜索词，但并非每个用户都会登录，并且单个 IP 地址不一定与单个用户相关。想想看，很多人在当地星巴克的无线互联网上使用，他们都在使用同一个互联网连接。如果他们同时在我们的网站上购物，他们的所有请求都将来自同一个 IP。

因此，为了解决这个问题，我们将为每个访问我们网站的导航用户创建一个唯一的跟踪 ID，并将此信息写入他们的会话中，这与我们在第 4 章中设置购物车 ID 的方式非常相似。

由于此信息可能不仅用于搜索功能，我们将开始在名为 stats 的新应用程序中存储管理跟踪信息的新代码：

```shell
$ python manage.py startapp stats
```

在这个应用程序中，创建一个名为 stats.py 的新文件，并在每个用户的会话中检索和生成新跟踪 ID 的以下行代码：

```python
import os
import base64

def tracking_id(request):
    try:
        return request.session['tracking_id']
    except KeyError:
        request.session['tracking_id'] = base64.b64encode(os.urandom(36))
        return request.session['tracking_id']
```

实际上，这段代码与我们在第 4 章中用于生成和检索购物车 ID 的代码做的是同样的事情，但我们做了一些不同的事情。首先，我们尝试从会话对象中获取名为 tracking_id 的会话变量的值，如果存在则返回它。如果由于客户是新的且我们尚未写入此值，该值未在会话中找到，则捕获 KeyError 异常，如果我们的会话字典中不存在名为 tracking_id 的键，则会发生此异常。

以这种方式处理缺失的字典值在 Python 编程中相当常见，尽管我发现它有点奇怪。任何新客户都不会设置跟踪 ID，所以这个特定的 KeyError 并不是那么“异常”。我们“期望”任何新客户都没有设置，所以当我们尝试访问它并获取异常时，在纯编程意义上并不是真正的异常，因为我们没有遇到指示真正应用程序错误的条件。

然而，抛开我的个人观点不谈，我并不真的对基于异常的方法有什么问题。至少我们不会同时引发它，所以它不会记录到我们的数据库中，作为我们需要稍后检查的错误。它是简洁的，并且它有效。如果您更喜欢我们在第 4 章中采用的方法，即使用 get()方法检查会话字典中是否存在现有值，然后使用 if-else 块处理缺失的值，您也可以在这里使用该方法。

在任何情况下，如果我们发现 tracking_id 不存在，我们必须创建一个新的。在这个函数中，我还采用了生成跟踪 ID 的随机字符字符串的不同方法。在这里，我们使用 urandom 模块生成一个 36 字节的随机字符串，然后将结果 base64 编码以生成字符。在这种情况下，结果将始终是 48 个字符长。

**注意** urandom 模块非常适合生成随机字节，我们在本例中将它们转换为字符字符串。然而，urandom 的使用可能非常慢。此外，urandom 实际上使用操作系统提供的随机数生成器，在 Unix 系统上是 devurandom，在 Windows 上是 CryptGenRandom。在某些操作系统中，使用的随机数生成器可能是一个锁定资源，这可能会导致阻塞 Web 请求。

因此，现在我们已经生成了跟踪 ID，我们只需要将它们投入使用。让我们快速编辑 SearchTerm 模型，在 search/models.py 中添加我们计划与每个搜索一起存储的新字段：

```python
tracking_id = models.CharField(max_length=50, default='')
```

现在，我们需要跳到我们的数据库中，并将此列添加到 search_searchterm 表中：

```shell
$ python manage.py dbshell
mysql> ALTER TABLE search_searchterm ADD tracking_id varchar(50);
Query OK, 174 row affected (0.00 sec)
Records: 174 Duplicates: 0 Warnings: 0
```

最后，我们只需确保我们正在将此新跟踪 ID 与每个搜索一起存储。将以下代码添加到 search.py 模块中的 store()函数：

```python
```



## **从 ecomstore.stats 导入 stats**

def store(request, q):

…等等…

term.ip_address = request.META.get(‘REMOTE_ADDR’)

**term.tracking_id = stats.tracking_id(request)**

term.user = None …等等…

因此，我们现在将我们的存储搜索与访问我们网站的每个单独的浏览器关联起来。

我们现在有一个小的基础设施，用于唯一标识每个客户并跟踪他们在网站上的行为。

处理搜索

现在我们已经收集了与每个客户关联的搜索，我们如何使用它们来做出一些推荐呢？首先，我们无法知道客户在使用我们的网站过程中可能输入了多少次搜索，因此为了优先考虑数据，我们将检索并使用客户输入的最后 10 次搜索。虽然他们可能输入了更多，但我们假设超过最近 10 次的所有内容都是无关紧要的。

第 9 章 ■ 智能交叉销售

对于最近的 10 个搜索字符串，我们将统计每个单词在总次数中出现的频率，然后取排名前三的单词，并使用每个单词进行搜索。我们将从这三个搜索中构建一个结果列表，并将其返回给用户界面。

我们首先要做的是在我们的 settings.py 文件中定义一个常量。每次我们获取产品列表时，我们将对我们将要获取的结果数量进行限制。为了确保最大结果数是单个产品缩略图行中可容纳的产品数量的倍数，我们将把每行的产品数量存储在我们的设置文件中。添加以下行：

PRODUCTS_PER_ROW = 4

现在，在 stats.py 中，在新跟踪 ID 函数下方，添加以下导入和三个函数定义：

from ecomstore.search.models import SearchTerm

from ecomstore.settings import PRODUCTS_PER_ROW

def recommended_from_search(request):

