# 第 9 章 智能交叉销售

我们有效地沟通的能力取决于我们作为物种识别模式的能力。在口头交流中，我们的大脑正在解释听觉信号并将它们分解成模式，这些模式使我们能够解读说话者传达的信息。思考人类语言的确切起源很有趣。可能是一个穴居人注意到一只大型剑齿虎从远处悄悄地接近他的同伴穴居人兄弟，并感到有必要大声尖叫，警告即将到来的猫攻击。我们在纸张和其他物品上画一些小鸡爪印，其他人能够阅读这些小鸡爪印，因为他们能够识别书写中的模式。当然，如果您处理的是医生的处方，那么您需要获得高级药剂师学位，才能确定医生在那一小块纸上到底写了什么。

幸运的是，我们已经超越了警告同伴关于沥青坑或长毛象践踏危险的必要性。然而，作为在线商人，您的生存仍然在很大程度上取决于您与客户沟通的能力。您需要能够通过查看他们如何使用您的网站来辨别他们的购物行为，然后通过帮助他们作为个体与他们交谈，将他们提供的信息转化为自己的优势。

在本章中，我们将构建主页。虽然我们没有创建我们网站的每个方面，但我们有足够的数据来创建基于用户浏览习惯的产品推荐。我们还将通过在每个产品页面上设置智能产品交叉销售来帮助他们浏览我们的网站。

游戏的目标始终是增加收入。既然这取决于我们与每个客户交谈的能力，尽可能个性化，让我们看看我们的客户已经对我们说了什么。

## 产品页面推荐

无论你是否已经考虑过，在您的网站上购物的客户正在向您提供大量关于他们自己的信息。当然，你可能还不知道他们的名字或他们住在哪里，但一旦他们访问您的网站，他们就会给出一些关于他们是什么样的人的反馈。这取决于你识别他们提供的信息，以及如何最好地利用这些信息来帮助他们更有效地使用您的网站。这样，我们希望提高我们网站为客户提供的价值，增强他们的购物体验，并希望从每位客户那里获得更多的销售收入。

那么，我们的客户在告诉我们什么呢？想想你的客户目前是如何与你的网站互动的。他们可以浏览类别，浏览产品，将产品添加到购物车，下订单，并搜索产品目录。实际上，我们可以用这些数据做很多事情，尽管这个列表相当短。让我们逐一看看这些，从产品页面本身可以做什么开始。

### 基于订单的过滤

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

从这些中，我们只需要从订单项列表中获取相关产品。我们在结果集上调用 `distinct()` 方法，以消除任何重复项：

```python
products = Product.active.filter(orderitem__in=order_items).distinct()
```

最有意义的是将这些产品推荐作为我们可以调用模型实例的方法。打开 `models.py`，并将此方法添加到 `Product` 模型中：

```python
def cross_sells(self):
    from ecomstore.checkout.models import Order, OrderItem

    orders = Order.objects.filter(orderitem__product=self)
    order_items = OrderItem.objects.filter(order__in=orders).exclude(product=self)
    products = Product.active.filter(orderitem__in=order_items).distinct()

    return products
```

请注意，我们在方法中而不是在文件顶部执行 `Order` 和 `OrderItem` 模型的导入。在这种情况下，这是故意的。你看，`OrderItem` 模型依赖于 `Product` 模型本身，我们在文件顶部导入它。如果我们试图在包含 `Product` 模型的文件顶部导入 `OrderItem` 模型，我们会得到一个导入错误，因为我们有一系列导致循环的导入。例如，假设你有一个名为 `A` 的类在一个名为 `A` 的模块中，另一个模块中有一个名为 `B` 的类。模块 `A` 导入类 `B`，模块 `B` 导入类 `A`。我们这里有一个循环依赖，当运行此代码时，Python 会非常困惑它应该做什么。这类情况会导致运行时错误，这在你的代码中很难追踪。最好的解决方案是更改你在代码中执行导入语句的位置，或者将内容移动到不同的模块中。

### 基于客户的订单过滤

当然，一个更强大的方法是在网站上查看所有注册客户，并查看其中哪些客户购买了当前查看的产品。然后，对于每个客户，查询出他们在所有过去订单中购买的其他所有产品。我们可以推荐这些产品，因为其他客户可能也可能会对这些产品感兴趣。

这是一个衡量产品之间相似性的更精细和更准确的方法，因为用户可能随着时间的推移在网站上放置多个订单，也许每个订单只订购一个产品。通过查看用户曾经订购的所有产品，我们能够访问到给定用户偏好的更广泛范围，而不仅仅局限于单个订单的数据。

这种方法的结果可以用以下文本标记：“购买此产品的客户还购买了……”

基于客户的推荐生成相当简单。首先，我们只需要查询购买当前产品的所有用户：

```python
my_product = Product.active.filter(name="Ruby Axe Guitar")
users = User.objects.filter(order__orderitem__product=my_product)
```

注意 `filter` 中的长字符串模型名称，由两个下划线字符分隔；这一行代码正在执行多个跨四个表的连接，从用户的订单到每个订单的项目，再到每个项目的相关产品。这是在数据库级别执行了大量工作，而我们自己的工作却很少。

然后，我们获取客户在我们网站上订购的所有项目列表（当然，不包括当前产品）：

```python
items = OrderItem.objects.filter(order__user__in=users).exclude(product=self)
```

然后，我们只需要获取在这个订单项批次中找到的独立产品列表：

```python
products = Product.active.filter(orderitem__in=items).distinct()
```

将这些放在一起，我们得到以下方法定义，你可以像基于订单的方法一样将其添加到 `Product` 模型中：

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

方式。我们获取包含当前产品的订单列表，以及购买过当前产品的用户。然后，使用两个自定义的 `Q` 对象，根据两个标准过滤订单项。然后，我们以与上次两种方法相同的方式请求产品，并将结果集返回给调用函数。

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

您可以随意将此方法添加到您的产品模型中供您使用。为了在您的 `catalog/product.html` 模板中使用这些方法，只需在产品页面上的产品详情下方（但在产品描述上方）添加以下内容：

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

## 主页推荐

现在，让我们将注意力从产品页面转移到主页。来到您的网站并最终停留在主页的客户可以分为两大类：第一类是以前从未访问过您网站的首次客户，第二类是以前访问过您网站的客户。

第一组相对容易处理；您只需列出您的“特色产品”。

然而，一旦客户来到您的网站，无论他们是否登录并创建账户，他们都在向您提供一些非常有用的信息。他们可能在您的网站上搜索东西，将东西添加到他们的购物车，或者查看他们感兴趣的产品页面。

您可以使用这些信息向他们展示可能对每个客户都有兴趣的产品。

以我们的音乐网站上的搜索框为例。一旦我们让 John Q. Fratboy 进入我们的网站并到达我们的着陆页，并说服他我们是网上最好的乐器网站，他可能会直接点击搜索框并开始输入一些小字块，寻找他想要的那些激进的民谣吉他弦，这样他就可以在喷太多古龙水的情况下演奏 Jack Johnson 的歌曲，并希望吸引在宿舍外树下闲逛的女士们。

主要观点是我们应该跟踪 John 的每一次搜索，以便我们可以在以后确定他正在寻找民谣吉他弦，这样我们就可以在以后直接向他展示与该产品直接相关的产品推荐。

### 跟踪每个用户

因此，现在我们必须找出如何存储和检索任何给定用户在我们网站上输入的搜索词。目前，我们存储每个经过身份验证的用户的 IP 地址和用户实例，以及每个搜索词，但并非每个用户都会登录，并且单个 IP 地址不一定与单个用户相关。想想看，很多人在当地星巴克的无线互联网上使用，他们都在使用同一个互联网连接。如果他们同时在我们的网站上购物，他们的所有请求都将来自同一个 IP。

因此，为了解决这个问题，我们将为每个访问我们网站的导航用户创建一个唯一的跟踪 ID，并将此信息写入他们的会话中，这与我们在第 4 章中设置购物车 ID 的方式非常相似。

由于此信息可能不仅用于搜索功能，我们将开始在名为 `stats` 的新应用程序中存储管理跟踪信息的新代码：

```shell
$ python manage.py startapp stats
```

在这个应用程序中，创建一个名为 `stats.py` 的新文件，并在每个用户的会话中检索和生成新跟踪 ID 的以下行代码：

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

实际上，这段代码与我们在第 4 章中用于生成和检索购物车 ID 的代码做的是同样的事情，但我们做了一些不同的事情。首先，我们尝试从会话对象中获取名为 `tracking_id` 的会话变量的值，如果存在则返回它。如果由于客户是新的且我们尚未写入此值，该值未在会话中找到，则捕获 `KeyError` 异常，如果我们的会话字典中不存在名为 `tracking_id` 的键，则会发生此异常。

以这种方式处理缺失的字典值在 Python 编程中相当常见，尽管我发现它有点奇怪。任何新客户都不会设置跟踪 ID，所以这个特定的 `KeyError` 并不是那么“异常”。我们“期望”任何新客户都没有设置，所以当我们尝试访问它并获取异常时，在纯编程意义上并不是真正的异常，因为我们没有遇到指示真正应用程序错误的条件。

然而，抛开我的个人观点不谈，我并不真的对基于异常的方法有什么问题。至少我们不会同时引发它，所以它不会记录到我们的数据库中，作为我们需要稍后检查的错误。它是简洁的，并且它有效。如果您更喜欢我们在第 4 章中采用的方法，即使用 `get()` 方法检查会话字典中是否存在现有值，然后使用 `if-else` 块处理缺失的值，您也可以在这里使用该方法。

在任何情况下，如果我们发现 `tracking_id` 不存在，我们必须创建一个新的。在这个函数中，我还采用了生成跟踪 ID 的随机字符字符串的不同方法。在这里，我们使用 `urandom` 模块生成一个 36 字节的随机字符串，然后将结果 `base64` 编码以生成字符。在这种情况下，结果将始终是 48 个字符长。

**注意** `urandom` 模块非常适合生成随机字节，我们在本例中将它们转换为字符字符串。然而，`urandom` 的使用可能非常慢。此外，`urandom` 实际上使用操作系统提供的随机数生成器，在 Unix 系统上是 `devurandom`，在 Windows 上是 `CryptGenRandom`。在某些操作系统中，使用的随机数生成器可能是一个锁定资源，这可能会导致阻塞 Web 请求。

因此，现在我们已经生成了跟踪 ID，我们只需要将它们投入使用。让我们快速编辑 `SearchTerm` 模型，在 `search/models.py` 中添加我们计划与每个搜索一起存储的新字段：

```python
tracking_id = models.CharField(max_length=50, default='')
```

现在，我们需要跳到我们的数据库中，并将此列添加到 `search_searchterm` 表中：

```shell
$ python manage.py dbshell
mysql> ALTER TABLE search_searchterm ADD tracking_id varchar(50);
Query OK, 174 row affected (0.00 sec)
Records: 174 Duplicates: 0 Warnings: 0
```

最后，我们只需确保我们正在将此新跟踪 ID 与每个搜索一起存储。将以下代码添加到 `search.py` 模块中的 `store()` 函数：

```python

```

## 从`ecomstore.stats`导入`stats`

```python
def store(request, q):
    # …等等…
    term.ip_address = request.META.get('REMOTE_ADDR')
    term.tracking_id = stats.tracking_id(request)
    term.user = None
    # …等等…
```

因此，我们现在将我们的存储搜索与访问我们网站的每个单独的浏览器关联起来。我们现在有一个小的基础设施，用于唯一标识每个客户并跟踪他们在网站上的行为。

## 处理搜索

现在我们已经收集了与每个客户关联的搜索，我们如何使用它们来做出一些推荐呢？首先，我们无法知道客户在使用我们的网站过程中可能输入了多少次搜索，因此为了优先考虑数据，我们将检索并使用客户输入的最后 10 次搜索。虽然他们可能输入了更多，但我们假设超过最近 10 次的所有内容都是无关紧要的。

对于最近的 10 个搜索字符串，我们将统计每个单词在总次数中出现的频率，然后取排名前三的单词，并使用每个单词进行搜索。我们将从这三个搜索中构建一个结果列表，并将其返回给用户界面。

我们首先要做的是在我们的`settings.py`文件中定义一个常量。每次我们获取产品列表时，我们将对我们将要获取的结果数量进行限制。为了确保最大结果数是单个产品缩略图行中可容纳的产品数量的倍数，我们将把每行的产品数量存储在我们的设置文件中。添加以下行：

```python
PRODUCTS_PER_ROW = 4
```

现在，在`stats.py`中，在新跟踪 ID 函数下方，添加以下导入和三个函数定义：

```python
from ecomstore.search.models import SearchTerm
from ecomstore.settings import PRODUCTS_PER_ROW

def recommended_from_search(request):
    # 从存储的搜索中获取常用词
    common_words = frequent_search_words(request)
    from ecomstore.search import search
    matching = []
    for word in common_words:
        results = search.products(word).get('products',[])
        for r in results:
            if len(matching) < PRODUCTS_PER_ROW and not r in matching:
                matching.append(r)
    return matching

def frequent_search_words(request):
    # 从数据库中获取最近的 10 次搜索。
    searches = SearchTerm.objects.filter(tracking_id=
        tracking_id(request)).values('q').order_by('-search_date')[0:10]
    # 将所有搜索合并成一个字符串。
    search_string = ' '.join([search['q'] for search in searches])
    # 返回搜索中频率最高的三个单词
    return sort_words_by_frequency(search_string)[0:3]

def sort_words_by_frequency(some_string):
    # 将字符串转换为 Python 列表
    words = some_string.split()
    # 根据频率给每个单词分配一个排名
    ranked_words = [[word, words.count(word)] for word in set(words)]
    # 根据频率降序排序单词
    sorted_words = sorted(ranked_words, key = lambda word: -word[1])
    # 返回单词列表，频率最高的排在前面
    return [p[0] for p in sorted_words]
```

让我们从上到下逐步分析这一系列事件。第一个函数负责检索产品。首先，它调用`frequent_search_words()`以获取一个 Python 列表，其中包含出现频率最高的前三个单词。此函数检索客户在网站上输入的最近的 10 次搜索，将它们合并成一个字符串，并将其传递给`sort_words()`函数。`sort_words()`将字符串拆分为单独的单词。然后，我们创建一个包含每个单词及其在所有搜索中出现的频率的列表。然后，我们排序列表，并将从高到低频率的单词返回给`frequent_search_words()`，它取前三个并发送给`recommended_from_search()`。

回到顶部，`recommended_from_search()`对这三个单词中的每一个执行简单的产品搜索。通过这些搜索，只要结果数量小于我们刚刚设置的`PRODUCTS_PER_ROW`变量，它就将结果追加到名为`matching`的列表中。

## 基于视图的推荐

假设我们给用户提供了足够的产品信息，使他们可以轻松地确定他们感兴趣的产品（让我们希望我们正在这样做），我们可以假设如果一个客户查看产品 A、B 和 C 的页面，那么另一个查看产品 B 的客户也可能对产品 A 和 C 感兴趣。如果我们跟踪每个客户选择查看的产品页面，我们可以确定我们的产品之间的相似性，并据此做出推荐。

因此，让我们创建一个模型来记录每个客户的页面浏览记录。在您新的`stats`应用中的`models.py`中，添加以下模型代码：

```python
from django.db import models
from django.contrib.auth.models import User
from ecomstore.catalog.models import Product

class PageView(models.Model):
    class Meta:
        abstract = True
    date = models.DateTimeField(auto_now=True)
    ip_address = models.IPAddressField()
    user = models.ForeignKey(User, null=True)
    tracking_id = models.CharField(max_length=50, default='')

class ProductView(PageView):
    product = models.ForeignKey(Product)
```

在这里，我们为记录页面浏览创建了一个抽象基类。它存储了任何其他我们可能想要跟踪的页面的通用信息。目前，我们只创建了一个模型来存储任何数据：`ProductView`。但稍后，如果我们想要跟踪其他信息——比如说，如果我们想要跟踪每个客户查看的分类——我们可以轻松地创建另一个继承自`PageView`的模型。

现在您已经设置了新的模型，运行`manage.py syncdb`以创建新的数据库表。

> **注意** 您可能会想，“太好了！让我们跟踪每个客户查看的每个页面，这样我们就可以了解每个人在做什么！”虽然这听起来是个好主意，但请稍后再做。在第 11 章中，我们将探讨如何使用 Google Analytics 跟踪用户页面浏览。

回到`stats.py`中，添加以下导入和函数定义来处理基于产品页面浏览的产品推荐：

```python
# 客户已查看的产品。
if all_viewed:
    other_viewed = ProductView.objects.filter(product__in=all_viewed).exclude(product__in=viewed)
    if other_viewed:
        return Product.active.filter(productview__in=other_viewed).distinct()

def get_recently_viewed(request):
    t_id = tracking_id(request)
    views = ProductView.objects.filter(tracking_id=t_id).values('product_id').order_by('-date')[0:PRODUCTS_PER_ROW]
    product_ids = [v['product_id'] for v in views]
    return Product.active.filter(id__in=product_ids)
```

最后一个函数，`get_recently_viewed()`，有几个用途。首先，我们将在主页上列出这些产品。如果客户在我们的网站上浏览了一些产品，然后离开一段时间，又回来，我们希望能够唤起他们的记忆，并提醒他们确切地看了什么。注意，当我们查询结果时，我们按日期降序排序，所以最近查看的产品将首先出现。我们还用它来排除基于搜索推荐的产品，这样我们就不会最终重复推荐。

第一个函数将从产品视图内部调用，以记录客户查看的每个产品。我们首先检查客户是否已经查看过该特定产品，如果他们已经查看过，我们就通过在视图上调用`save()`来更新与产品视图相关联的日期。这使排序能够首先检索最近查看的项目。如果用户尚未查看该产品，我们将创建并保存一个新的`ProductView`模型实例。

`recommended_from_views()`函数是这些函数中的佼佼者。我们从最近查看的产品开始，并从这些产品中获取与这些产品相关联的`ProductViews`列表。在解析出这些查看的跟踪 ID 列表后，我们获取与这些跟踪 ID 相关联的所有产品（不仅仅是与当前客户相关联的产品）。从这些产品中，我们获取与这些产品相关的所有`ProductViews`，*排除*了我们刚刚获取的“最近查看”列表中的产品。最后，我们检索与这个产品视图列表相关联的产品列表的唯一列表。

最后一件你需要做的事情是将对`log_product_view()`函数的调用添加到你的`show_product()`视图函数中：

```python
from ecomstore.stats import stats
stats.log_product_view(request, p) # 添加到产品视图
```

注意，如果你打算在所有地方开始记录页面视图，你不想在视图函数中放置日志代码。相反，你想要使用 Django 中间件类来处理这个问题，以保持视图的整洁。然而，对于这个简单的示例，我们可以轻松地将这个调用留在我们的视图中。

## 构建主页

现在，我们可以在主页上向客户展示四个不同的产品列表：特色产品、最近查看的产品、基于产品页面查看推荐的产品和基于搜索词推荐的产品。目前，每个都是设计为单行缩略图，每个都有标题。由于这些都将非常相似，让我们创建一个自定义包含标签来显示这些内容。

在你的`catalog_tags.py`文件中，添加以下函数作为包含标签：

```python
@register.inclusion_tag("tags/product_list.html")
def product_list(products, header_text):
    return { 'products': products,
             'header_text': header_text }
```

这个标签接受一个产品列表和一些标题文本。我们将用它做什么？创建相关的`product_list.html`模板文件，并添加以下代码：

```html
{% for p in products %}
    {% if forloop.first %}
        <h3>{{ header_text }}</h3>
    {% endif %}
    {% include 'tags/product_thumbnail.html' %}
    {% if forloop.last %}
        <div class="cb">&nbsp;</div>
    {% endif %}
{% endfor %}
```

这个模板遍历我们传递给模板的产品列表，为每个产品创建一个缩略图。我们还在`{% for %}`模板标签循环中利用了两个可用的变量：`forloop.first`和`forloop.last`。在第一次循环中，我们添加一个带有我们传递给模板的文本的标题。在最后一次循环中，我们添加一个具有`clear:both;`属性的`div`元素。这是出于样式原因：我们的产品缩略图具有`float:left;`属性。我们添加了清除`div`以确保任何附近的内容都不会围绕缩略图包裹，而是出现在它们下方。

现在，我们只需要在主页视图函数中加载我们新`stats`应用中的所有数据。首先，由于我们可能希望从主页以外的其他地方检索特色产品列表，我们将创建一个新的`Manager`类来为我们处理这个问题。在`models.py`模块中`Product`类模型上方添加以下类定义：

```python
class FeaturedProductManager(models.Manager):
    def all(self):
        return super(FeaturedProductManager, self).all().filter(is_active=True).filter(is_featured=True)
```

然后在`Product`类内部的`objects`和`active`managers下方添加以下行：

```python
featured = FeaturedProductManager()
```

有了这个，我们现在可以转向在视图函数中加载数据。打开`catalog`应用中的`views.py`，并添加以下新行代码：

```python
from ecomstore.stats import stats
from ecomstore.settings import PRODUCTS_PER_ROW

def index(request, template_name="catalog/index.html"):
    search_recs = stats.recommended_from_search(request)
    featured = Product.featured.all()[0:PRODUCTS_PER_ROW]
    recently_viewed = stats.get_recently_viewed(request)
    view_recs = stats.recommended_from_views(request)
    # …等等…
```

现在我们已经费尽心思创建了`product_list.html`包含标签，我们可以通过在主页模板中添加四行代码来构建我们的主页（好吧，如果你把顶部的`{% load %}`指令也算进去，那就是五行）：

```html
{% extends "catalog.html" %}
{% load catalog_tags %}

{% block content %}
    <h1>欢迎来到现代音乐家！</h1>
    {% product_list recently_viewed '您最近查看的' %}
    {% product_list view_recs '类似产品' %}
    {% product_list featured '特色产品' %}
    {% product_list search_recs '为您推荐' %}
{% endblock %}
```

现在，您可以启动网站并查看您对所看到的内容的看法。首先，清除浏览器中的 cookies 和缓存，以便您以首次匿名用户的方式访问网站。在这个阶段，您应该只能看到“特色产品”列表，因为网站还没有关于您的其他数据。尝试点击其中一个产品，然后，使用导航而不是浏览器的后退按钮，点击返回主页。您应该看到“最近查看”列表显示了您刚刚查看的产品。

在网站上四处点击并运行一些搜索。看看这些事情中的每一件是如何影响您在主页上看到的产品。完成这些后，再次清除浏览器中的 cookies 和缓存，并尝试以匿名用户身份返回网站。现在，网站已经有一些关于“另一个”客户（您，刚才的一瞬间）的数据，您第二次看到的结果应该略有不同，并且希望更有趣。

## 摘要

本章简要介绍了基于您从客户收集的数据进行产品推荐的过程，这个过程相当复杂。虽然本章中的例子相对简单，但识别数据中的模式并从中创建交叉销售实际上是一个非常严肃的工程问题。随着您为生成推荐引擎创建越来越复杂的算法，您的产品数据集可能会增长，您为获取交叉销售所做的处理可能会成为性能瓶颈。确实，这类事物的可扩展和准确算法是像亚马逊这样高度成功的网站的内容。

在将它们部署到生产之前，应该使用代表性数据集对本章中的示例进行性能测试。虽然它们是一个有趣的智力示例，但我们本章中进行的所有查询和连接都会产生相当大的开销，这对于拥有数百种产品和数千条订单历史记录的繁忙网站是无法处理的。然而，对于拥有数百种产品和少量页面浏览量的较小网站，这些示例应该可以正常工作。我们将在第 13 章中查看如何提高它们的速度，当时我们将讨论为性能而扩展网站。

如果您真的对深入探索机器智能的世界感兴趣，我强烈推荐您阅读 Toby Segaran 的《编程集体智能》（O’Reilly，2007）。这是一本关于主题的极好概述，使一些非常困难的概念对没有数学学位的人来说变得非常容易理解。作为额外的奖励，所有的代码示例都是用 Python 编写的！

在下一章中，我们将把我们的网站带入新网络时代的领域，并添加一些带有 Ajax 功能的炫酷效果。（试着想象 Rod Sterling 用他那令人毛骨悚然的声音读这句话，它实际上听起来很有趣）。如果你敢，请继续阅读。