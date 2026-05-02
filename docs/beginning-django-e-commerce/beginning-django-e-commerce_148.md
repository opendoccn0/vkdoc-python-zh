# -*- coding: utf-8 -*-

from django.db.models import permalink, signals

from google.appengine.ext import db

from ragendja.dbutils import cleanup_relations

from store.models import Product

class CartItem(db.Model):

quantity = db.IntegerProperty()

date_added = db.DateTimeProperty(auto_now_add=True)

cart_id = db.StringProperty()

product = db.ReferenceProperty(Product,

collection_name='products')

@property

def total(self):

return self.quantity * self.product.price

@property

def name(self):

return self.product.name

@property

def price(self):

return self.product.price

def get_absolute_url(self):

return self.product.get_absolute_url()

这是一个相当简单的模型类；这里实际上没有新的概念。我们有一个 ReferenceProperty 作为对 Product 实例的引用。还有一个用于存储购物车 ID 的字段。

这引发了一个问题：我们将如何生成购物车 ID？在 brubeck 应用中创建一个名为 cart.py 的文件，并添加以下代码：

from google.appengine.ext import db

from brubeck.models import CartItem

from store.models import Product

from decimal import Decimal

import base64

import os

CART_ID_SESSION_KEY = 'cart_id'

def get*cart*id(request):

cart_id = request.session.get(CART_ID_SESSION_KEY, '')

if not cart_id:

cart_id = _generate*cart*id()

request.session[CART_ID_SESSION_KEY] = cart_id

return cart_id

def _generate*cart*id():

return base64.b64encode(os.urandom(36))

def add(request, product_key):

postdata = request.POST.copy()

quantity = int(postdata.get('quantity', 1))

product = Product.get(product_key)

item = CartItem.all().filter('product = ', product)

.filter('cart_id = ', get*cart*id(request)).get()

if not item:

item = CartItem()

item.product = product

item.quantity = quantity

item.cart_id = get*cart*id(request)

item.put()

else:

item.quantity = item.quantity + quantity

item.put()

class Cart(object):

def __init__(self, request):

cart_id = get*cart*id(request)

query = CartItem.all().filter('cart_id = ', cart_id)

self.items = query.fetch(20)

self.subtotal = Decimal('0.00')

for item in self.items:

self.subtotal += Decimal(str(item.total))

def get(request):

return Cart(request)

def update_item(item_key, quantity):

key = db.Key(item_key)

if item:

if quantity <= 0:

item.delete()

else:

item.quantity = int(quantity)

item.put()

def remove_item(item_key):

key = db.Key(item_key)

item = CartItem.get(key)

if item:

item.delete()

这是非常熟悉的。为了跟踪客户购物车中的项目，我们需要一种唯一标识每个客户的方法。我们通过为购物车 ID 生成一个随机字符字符串来实现这一点，并将其写入客户浏览器的 cookie 中。我们存储这个唯一值以及客户添加到购物车中的每个项目。当我们需要获取任何给定客户购物车中的所有项目时，我们只需加载具有与 cookie 中存储的值匹配的购物车 ID 的那些项目。

请注意，当我们保存新生成的购物车项目或更新现有项目时，我们调用实例上的 put() 而不是 save()。

与我们在第 4 章中创建的 cart.py 模块相比，这两者之间唯一的重大区别是，我们创建了一个自定义的 Cart 类来保存小计 Decimal 对象和 CartItem 对象列表，这是一种稍微更面向对象的在模型和视图之间传递购物车数据的方法。

现在，创建一个名为 forms.py 的文件，并将其添加到其中：

from django import forms

from brubeck.models import CartItem

class ProductAddToCartForm(forms.ModelForm):

class Meta:

model = CartItem

fields = ('quantity',)

quantity = forms.IntegerField(widget=forms.TextInput(attrs={'size':'2',

'value’:'1',

'class':'quantity'}),

error_messages={'invalid':'请输入有效的数量。'}),

min_value=1)

这是我们将用于产品页面模板的表单类。

现在，为了测试事情是否按预期工作，我们需要添加



将数据添加到我们的项目中。这可以通过使用为我们提供的 Django 管理界面简单地完成。在您的应用部署到应用引擎后，只需访问 http://your-app-name.appspot.com*admin*，使用您之前创建的超级用户账户登录，然后添加一些类别以及相应的产品。

第 16 章 ■ DJANGO ON GOOGLE APP ENGINE

视图和模板

现在我们已经设置了后端，我们需要将注意力集中在界面。让我们从为商店应用创建所需的视图函数和 URL 条目开始。打开 store/views.py 文件，并添加以下内容：

```python
from django.shortcuts import render_to_response
from django.template import RequestContext
from google.appengine.ext import db
from django.core import urlresolvers
from django.http import HttpResponseRedirect
from store.models import Category, Product
from brubeck.forms import ProductAddToCartForm
from brubeck import cart

def index(request, template_name='store_index.html'):
    page_title = '欢迎'
    query = db.Query(Product)
    query.filter("is_featured =", True)
    query.filter("is_active =", True)
    featured_products = query.fetch(20)
    return render_to_response(template_name, locals(), context_instance=RequestContext(request))

def show_category(request, category_key, template_name="store_category.html"):
    key = db.Key(category_key)
    query = Category.gql('WHERE __key__ = :1 AND is_active = True', key)
    category = query.get()
    if not category:
        raise Http404('类别未找到！')
    products = category.products
    page_title = category.name
    return render_to_response(template_name, locals(), context_instance=RequestContext(request))

def show_product(request, product_key, template_name="store_product.html", form_class=ProductAddToCartForm):
    key = db.Key(product_key)
    query = Product.gql('WHERE __key__ = :1 AND is_active = True', key)
    product = query.get()
    if not product:
        raise Http404('产品未找到！')
    page_title = product.name
    if request.method == 'POST':
        postdata = request.POST.copy()
        form = form_class(postdata)
        if form.is_valid():
            cart.add(request, product_key)
            redirect_url = urlresolvers.reverse('show_cart')
            return HttpResponseRedirect(redirect_url)
    else:
        form = form_class()
    return render_to_response(template_name, locals(), context_instance=RequestContext(request))

Now, create a urls.py file inside store, and add the URL entries:

```python
from django.conf.urls.defaults import *
from django.core.urlresolvers import reverse
from brubeck.forms import ProductAddToCartForm
urlpatterns = patterns('store.views',
    (r'^$', 'index', {'template_name':'store_index.html'}, 'store_home'),
    (r'^category/(?P<category_key>.+)/$', 'show_category',
     {'template_name': 'store_category.html'}, 'store_category'),
    (r'^product/(?P<product_key>.+)/$', 'show_product',
     {'template_name': 'store_product.html',
      'form_class': ProductAddToCartForm},
     'store_product'),
)
```

您可能会注意到，在这里我们已将表单类的名称指定为 show_product()视图函数的关键字参数。这样，如果任何使用此应用的人想要使用不同的表单类，他们只需更改 URL 中的表单类，视图将自动使用新的表单。

暂时切换一下思路，回到 brubeck 购物车应用。在 views.py 中，为购物车页面添加以下单个视图函数：

```python
from django.shortcuts import render_to_response
from django.template import RequestContext
from django.core import urlresolvers
from django.http import HttpResponseRedirect
from brubeck.models import CartItem
from brubeck.forms import ProductAddToCartForm
from brubeck import cart

def show_cart(request, template_name='brubeck_cart.html'):
    if request.method == 'POST':
        postdata = request.POST.copy()
        submit = postdata.get('submit','')
        item_key = postdata.get('cart_item_id')
        if postdata.get('submit','') == 'Update':
            quantity = postdata.get('quantity', 1)
            cart.update_item(item_key, quantity)
        if postdata.get('submit','') == 'Remove':
            cart.remove_item(item_key)
        shopping_cart = cart.get(request)
    else:
        shopping_cart = cart.get(request)
    return render_to_response(template_name, locals(), context_instance=RequestContext(request))
```



page_title = u'Shopping Cart'

第 16 章 ■ 在谷歌应用引擎上使用 Django

return render_to_response(template_name, locals(),

context_instance=RequestContext(request))

然后，创建一个 urls.py 文件并添加一个 URL 条目：

from django.conf.urls.defaults import *

urlpatterns = patterns('brubeck.views',

(r'^$', 'show_cart', {'template_name':'brubeck_cart.html'}, 'show_cart'),

)

现在，我们需要为每个应用程序创建模板文件。在本书的其余部分，我们为模板创建了一个单独的目录，并将模板文件分成了以创建它们的应用程序命名的子目录。在本章中，我们将采取略微不同的方法。Django 允许你在每个单独的项目应用程序中创建一个名为 templates 的子目录。当你引用模板文件的名称时，它将检查 settings.py 中指定的 TEMPLATE_DIRS 中指定的模板目录。如果在那里找不到，它将转向在您的 INSTALLED_APPS 中找到的每个模板子目录。如果您计划分发您的应用程序，这将特别有用；这样，您可以将默认模板文件包含在您的应用程序中。

这就是我们将为这个项目所做的事情。当然，走这条路，我们必须小心避免模板之间的命名冲突。一群人决定他们应该创建一个 index.html 来作为他们给定应用程序的首页，这种情况很容易发生。在这种情况下，Django 将在需要加载具有此名称的模板文件时加载它找到的第一个模板文件。这意味着当引用 index.html 时，总是使用第一个具有 templates/index.html 的应用程序，而后续应用程序中的 index.html 将实际上被隐藏。此外，如果开发者在列表中的任何一个 TEMPLATE_DIRS 中创建了一个单独的 index.html 文件，这个文件将覆盖在应用程序级别提供的任何其他 index.html。

为了避免这种情况，我建议给您的模板文件命名时，在文件名前加上它们所在的应用程序名称。早些时候，当我们为左侧列的链接类别列表创建模板文件时，我们将其命名为 store_category_list.html。只要我们遵循在模板名称前加上应用程序名称的约定，命名问题的可能性应该会大大降低。

商店应用程序需要三个新的模板文件：一个用于主页，一个用于分类页面，一个用于产品页面。首先，创建一个用于主页的名为 store_index.html 的文件，并在其中输入以下内容：

{% extends "catalog.html" %}

{% block content %}

<h1>欢迎</h1>

<br />

{% for p in featured_products %}

{% if forloop.first %}

<h3>特色产品</h3>

{% endif %}

<a href="{{ p.get_absolute_url }}">

{{ p.name }}

</a>

<br />

{% endfor %}

{% endblock %}

接下来，创建分类页面的一个。创建一个名为 store_category.html 的文件并添加以下内容：

{% extends "catalog.html" %}

{% block content %}

<h1>{{ category.name }}</h1>

<br />

{% for p in products %}

<a href="{{ p.get_absolute_url }}">

{{ p.name }}

</a>

<br />

{% endfor %}

{% endblock %}

现在，为了完成商店应用程序，添加一个名为 store_product.html 的模板文件，并在其中放入以下内容：

{% extends "catalog.html" %}

{% block content %}

<h1>{{ product.name }}</h1>

<br />

价格：${{ product.price }}

<br />

描述：{{ product.description }}

<br *><br* >

<form action="." method="post">

{{ form }}

<br />

<input type="submit" value="添加到购物车" />

</form>

<br />

{% endblock %}

我们几乎完成了所有这些令人厌烦的重复模板代码。我们只需要为购物车页面创建一个模板文件。在 brubeck 应用程序中，创建一个 templates 目录，然后，在该目录中创建一个名为 brubeck_cart.html 的文件。将以下代码输入到其中，用于购物车页面：

{% extends "catalog.html" %}

{% block content %}

<table width="100%" id="shopping_cart">

<summary>购物车</summary>

<thead>

<tr>

<th>产品</th>

<th>数量</th>

<th></th>

<th></th>

<th>价格</th>

<th>总计</th>

</tr>



</thead>

<tfoot>

第 16 章 ■ DJANGO 在 GOOGLE APP ENGINE 上的应用

<tr>

<td colspan="6" style="text-align:right;">

购物车小计：${{ shopping_cart.subtotal }}

<br *><br* >

<input type="submit" value="结账" />

</td>

</tr>

</tfoot>

{% if shopping_cart.items %}

{% for item in shopping_cart.items %}

<tr>

<td width="300px">

<a href="{{ item.get_absolute_url }}">

{{ item.name }}

</a>

</td>

<td>

<form action="." method="post">

<input type="text" name="quantity" value="{{ item.quantity }}" size="2" />

<input type="hidden" name="cart_item_id" value="{{ item.id }}" />

</td>

<td>

<form action="." method="post">

<input type="hidden" name="cart_item_id" value="{{ item.id }}" />

<input type="submit" name="submit" value="更新" />

</form>

</td>

<td>

<form action="." method="post">

<input type="hidden" name="cart_item_id" value="{{ item.id }}" />

<input type="submit" name="submit" value="移除" />

</form>

</td>

<td>${{ item.price }}</td>

<td>${{ item.total }}</td>

</tr>

{% endfor %}

{% else %}

<tr>

<td colspan="6">

您的购物车为空。

</td>

</tr>

{% endif %}

</table>

{% endblock %}

为了美化购物页面的表格，并展示如何使用 App Engine 补丁中的媒体生成工具，请找到 brubeck 应用中的 media 子目录，并在其中添加一个名为 brubeck.css 的文件。添加以下 CSS 代码：

table#shopping_cart th {

background-color:Maroon;

color:White;

}

第 16 章 ■ DJANGO 在 GOOGLE APP ENGINE 上的应用

table#shopping_cart td {

height:30px;

}

现在，只需确保在运行 generatemedia.py 脚本时包含此代码。

在 settings.py 中，找到 COMBINE_MEDIA 部分，并将 brubeck.css 文件添加到 CSS 部分。请注意，您不需要在指定文件的路径中包含媒体目录，因为工具将自动扫描这些目录。

'combined-%(LANGUAGE_DIR)s.css': (

'global/look.css',

**'brubeck/brubeck.css',**

),

就这样！确保这两个新应用包含在 INSTALLED_APPS 中，并且您为每个应用创建的 URL 模块包含在项目根目录中的 urls.py 中的 urlpatterns 中。之后，您的应用应该准备好在 App Engine 上部署。运行 manage.py update 工具，如果需要，输入您的密码，您的应用应该可以在 appspot.com URL 上通过您的应用名称访问。

管理数据库索引

当使用 Google 数据存储的模型时，您需要了解*索引*、它们的使用方式以及最重要的是它们是如何创建的。当您对数据存储进行查询时，需要在生产环境中运行的应用程序为每个特定的查询定义索引。

这些查询需要通过在项目根目录中名为 index.yaml 的文件来管理。

index.yaml 文件包含一个名为 indexes 的单个条目，列出了应用程序将对数据存储进行的查询所需的索引。App Engine 补丁附带此 YAML 文件，其中包含为您的应用程序默认定义的一些索引：

indexes:

- kind: django_admin_log

properties:

- name: content_type

- name: object_id

- name: action_time

- kind: django_admin_log

properties:

- name: user

- name: action_time

direction: desc

属于索引的模型使用 kind 属性指定，与索引相关的字段使用 properties 属性列出，每个要索引的字段都有一个 name 属性。

好消息是，对于大多数简单的查询，当您在本地机器上运行开发服务器时，这些索引会自动为您生成。开发服务器会检查每个查询中使用的模型或字段上缺失的任何索引，并自动将它们添加到该文件中。您还可以选择手动管理这些索引。再次查看 index.yaml 文件；在索引定义下方，您应该看到一行：

# AUTOGENERATED

当您的查询执行时，开发服务器会自动添加任何索引，并将它们添加到该行下方，并根据您的应用程序查询或模型字段更改进行更新。您要添加或手动管理的任何索引都应该放在此行上方。您可以选择将任何自动生成的索引从下方移动到上方的手动区域。

棘手的部分是确保在将应用程序部署到生产之前，索引对于您的应用程序是最新的。虽然这会自动为您完成，但这只会发生在您的代码中的每个数据存储查询都在开发服务器上执行的情况下。您可以通过启动开发服务器并每次更改时完整地遍历您的 Web 应用程序来实现这一点，但随着项目的增大，这种方法很快就会变得过于庞大而无法自行处理。

这里的教训是，如果您想在 App Engine 上运行代码，您必须始终拥有良好的测试，并且代码覆盖率足够高。例如，假设您的应用程序中有一段代码如下：

if condition1:

# 这里有一些查询。

elif condition2:

# 这里有一些其他查询。

else:



# 在这里还有一个查询。

对于这段代码，你需要创建三个独立的测试用例，分别处理这三种可能的情况，以便这三个查询所需的索引得到更新。正如第 14 章所述，你应该编写自动化测试用例以确保你的应用程序按预期工作。

在 App Engine 上，这个礼貌的建议对于维护大型应用程序的索引几乎成为强制性的。

在进一步开发你的项目之前，你应该阅读 App Engine 文档 2，了解更多关于索引以及它们如何与你的项目查询相关的内容。

■ **注意** 如果你注意到那里有# AUTOGENERATED，但索引仍然没有添加，你可能遇到了一个问题 3，其中如果文件的行结束符是‘\r\n’，则不会生成索引。这通常发生在你使用一个编辑器在编辑此文件时添加奇特的行结束字符时，例如在 Windows 机器上。如果你遇到这种情况，你应该能够通过删除文件或修复行结束符来生成索引。

错误日志、远程数据 API 和网络编程

在开发你的 Django 项目的过程中，你可能会遇到一些服务器错误。幸运的是，App Engine 控制台会记录这些错误，你可以使用这些错误来查看你的代码中到底出了什么问题。回到 http://appengine.google.com/，使用你的 Google 账户登录。你应该会看到一个包含你的 App Engine 应用程序列表。点击你正在工作的那个，你将被带到该项目的仪表板。

2 http://code.google.com/appengine/docs/python/datastore/queriesandindexes.html

3 http://code.google.com/p/googleappengine/issues/detail?id=1548

![](img/index-386_1.jpg)

第 16 章 ■ DJANGO 在 Google App Engine 上

在导航列的最右侧，你会看到仪表板下方几行的链接，标题为“日志”，点击这个链接，你将被带到总结最近服务器错误的页面。

这提供了当你的应用程序遇到错误时的宝贵跟踪信息。

***图 16-4.** 包含我们应用程序服务器错误信息的日志页面.*

如果你是一个经验丰富的 Python 开发者，并且习惯了在 Python shell 中使用简单的命令来操作大量模型数据，你可能会对此感到有些失望，因为这不是你可以使用的。事实上，这就像在 manage.py shell 命令后使用--remote 参数一样简单：

python manage.py shell --remote

这个命令允许你查询和编辑远程数据存储中的模型实例，就像它们在本地机器上一样。

此外，如果你对进行任何网络编程感兴趣，App Engine 通过 urlfetch 模块提供了自己的 API。如果你对与第三方支付处理器（如我们在第 5 章中为 Authorize.Net 或 Google Checkout 创建的示例）集成感兴趣，你会使用这个 API。无论你在哪里使用 urllib2 或 httplib 模块来创建连接和获取响应，你只需将其替换为以下 urlfetch 语法：

from google.appengine.api import urlfetch

url = 'http://www.authorize.net*path*'

postdata = {'name1': 'value1', 'name2': 'value2'}

response = urlfetch.fetch(url, payload=postdata)

content = response.content

# 在这里对你的内容做些处理。

请注意，一旦你超过了免费提供的数量，你从应用程序内部进行网络调用的带宽将按服务条款协议计费。

第 16 章 ■ DJANGO 在 Google App Engine 上

摘要

如果你是第一次使用 Django 在 Google App Engine 上，那么你非常幸运。那些在 2008 年 App Engine 首次发布时与 Django 一起工作的人，对于能够在 App Engine 上托管我们的 Django 项目感到非常兴奋。然而，这种兴奋很快变成了失望，因为我们意识到虽然 App Engine 基础设施在理论上支持 Django，但存在足够的兼容性问题，足以破灭我们的希望。

在缺少管理界面、没有 Django 会话支持以及所有数据模型类都需要更改的情况下，似乎除非几乎完全从头开始重写我们现有的所有代码，否则这是不可能的。

Django 开发者应该感谢 Waldemar Kornewald 和 App Engine Patch 项目的其他开发者。多亏了他们，我们所有人都热爱的 Django 的大部分舒适性在 App Engine 上都是切实可行的可能性。App Engine 不断变化，我怀疑在未来几年里它将继续如此。我邀请你阅读 App Engine 和 Django App Engine Patch 项目的文档，以深入了解它们的功能。向前迈进，创建你自己的应用程序，并在过程中尽可能享受乐趣。

## **索引**

„**数字和符号**

在 Django 中使用，165—167

访问程序，40

301 状态码，强制使用 HTTP 重定向，

会计和审计，用于电子商务应用程序，12—13

404 页面未找到错误，36

accounts 目录，转储 auth 数据和自定义，77

用户登录到，315

用于产品评论表单，220

accounts/views.py 模块，添加一个视图以处理 500 内部服务器错误，36。*另见* HTTP 状态码为 500 的 Order Info 页面

ActiveProductManager，测试，312—313

处理，253

添加产品表单，在 Django 管理界面中，*

（星号）字符

在 CSS 中，31

添加购物车表单，，86—88

作为 SQL 查询中的通配符，280

为添加类定义，87—88

-（破折号），用于反转列表顺序，351

代码审查中的代码，94—95

{}（双大括号），在模板中，25

在处理错误消息中，94

% empty %标签，在%循环中使用，162

处理，88

% for %标签，96

将所有内容组合在一起，89—94

% for %循环，使用新语法，161

addClass()，210

addProductReview()函数，创建，217

-（减号）符号，用于逆序排序，52

向视图文件中添加函数定义，223

向产品模型实例添加新标签，222

使用管道字符（|）分隔，进行事务，138

add-to-cart 操作



# (井号)字符，注释代码

向类中添加测试方法以检查错误，

带有，56

317—318

$()语法，用其代替 jQuery()，210

模拟成功的测试代码，315—317

_ (下划线)字符，在函数中使用

admin 类，内部，59

名称，91

admin 界面

%与%标签，使用，102

向其中添加静态页面，105—107

更改域名和显示名称

„**A**

在，105

@字符，作为装饰器，53

CSS 样式，338—339

关于页面，105

控制其的字段，58

抽象基类

移动，266

用于订单信息的用途，165—167

使用注册模型，349

„索引

索引部分，105

Apache 2.2，用作 Web 服务器，326

admin 模型，注册，58

Apache 和 mod_wsgi，第一阶段，326—331

admin.py 文件

Apache 虚拟主机

添加代码以挂钩产品评论模型

创建符号链接以启用，330

到 admin 界面，214

在 Ubuntu 服务器上创建，329—330

添加代码，149—150

使 mod_rpaf 处理转发 IP

类声明，58

地址到 Nginx 请求，333—334

创建并添加代码以查看存储

更新，333—334

搜索短语，185

Apache Web 服务器

在目录应用目录中创建，57

在 Ubuntu 服务器机器上安装，

在结账应用目录中创建，149

326—327

admin.site.register(Model, ModelAdmin),

安装，326—328

调用以注册 admin 模型，58

加载默认页面，327

管理员，产品和类别，57—59

重新启动以使虚拟主机生效，331

高级加密标准（AES），数据

在，测试默认 Apache 页面是否正常工作

加密标准（DES）被取代

App Engine 文档，网站地址，

高级集成方法（AIM）

实施指南，网站

App Engine 补丁，用于 Django，343—345

地址，138

App Engine 补丁项目

高级打包工具（APT），安装

下载副本，344

带有 APT 的 Apache Web 服务器，326

由 Waldemar Kornewald 启动，343

Ajax

app.yaml 文件，编辑后，344—345

使用 Ajax 向网站添加功能，205—229

AppCommand，286

添加新产品评论的功能，212—

应用程序，部署，12

*应用密码学*，由 Bruce Schneier 编写，270

其工作原理，207—208

@property 装饰器，在 price()方法中使用

jQuery，208—213

定义，116

Ajax 的主要问题，206—207

apt_get install python-crypto，271

优点和缺点，205—207

as_p()方法，在您的表单变量上调用，

Ajax 请求

93—94

功能，206

assertContains()方法，使用，310

assertFormError()，318

所有项目，调用，64

assertTemplateUsed()测试方法，309

@login_required 装饰器，161

非对称加密，用于加密和解密的密钥

也与该产品一起购买…，添加到

产品页面，194

异步 JavaScript 和 XML。*见*Ajax

Amazon 的弹性云计算，部署

Django 应用程序到，325

authenticate()函数与 login()函数的比较，158

分析界面，内容概览区域，Content Overview area in，

*auth*user_id，从 Django auth 模块检索，306—307

锚点标签，引用页面上的所有内容，209

认证应用，钩入 Django 的，

Apache

154—165

配置以开始路由请求，329—

authnet.py 文件，创建，137—138

授权，129

配置以与 Django 通信，328

授权和捕获，137—138

钩入 Django，328

Authorize.Net，按日期/时间列出交易，

确保它正在监听传入的请求，330

Authorize.Net 账户，费用，130

„索引

Authorize.Net API，创建，137—138

„**C**

Authorize.Net 测试账户

向其中添加配置值，137

缓存

注册网站地址，148

网站地址注册，130

缓存

Django 信号用于失效，291—293

命中，289

缺失，289

在缓存中命名键，289

模板标签，缓存 HTML 输出，288

使用 get_absolute_url()方法为缓存

键值，290

缓存，使用 Memcached，287

缓存应用，创建并添加定义，287

基本模板文件，编辑以使站点成为

您的个人网站，346—353

已取消状态，133

base.html 模板文件



CANON_URL_HOST 站点，启用，238

添加跟踪代码，249—250

规范化的过程，搜索引擎，237

编辑后，346—347

Capistrano，网站地址，323

完成，351—353

捕获/捕获资金，129

《入门数据库设计》，作者克莱尔·丘奇，

无卡支付（CNP）交易，130

卡验证值（CVV）

畅销书，显示，56

安全存储，270

BigTable 数据库存储引擎，网站

CARD_TYPES 函数，136

地址，324

cardLuhnChecksumIsValid() 方法，136

账单应用

购物车应用

在 models.py 中添加模型定义，

为购物车添加 CartItem 类，82—83

创建购物车子目录和 cart.html 文件，

在 forms.py 中创建，274—275

创建，273—278

在目录中创建 cart.py 文件，89—91

账单策略，为您的电子商务网站设置，

创建，81—83

设置 URL，89

billing/tests.py 文件，添加测试类，321

购物车 ID

绑定变量，防止 SQL 注入攻击

购物车模块，85

使用，266

实现生成函数的功能

blueprintcss 目录，基本的 App Engine 补丁

CSS，345

设置值，85

布尔字段

存储，83

添加到应用，55

购物车页面，创建模板文件，359—360

在应用中使用，50

购物车模板，替换标记，98—100

Brubeck 购物车应用，353

cart.py 模块

在购物车页面添加单个视图，357—358

添加函数定义，100—101

创建模型类，353

添加方法，140

生成购物车 ID，354—355

cart_box 模板标签，调用，102

B-tree，MySQL 用于查找的使用，283

cart_box.html，创建，101

*build*xml_shopping_cart() 函数，118

CartItem 模型类

buildout，网站地址，323

添加到购物车应用，82—83

业务需求，电子商务

更改字段值，12—15

创建数据库表，83

业务层（或业务逻辑层），44

摘要，127

CartTestCase 类，添加方法，320—321

大小写敏感性，在数据库引擎中，42

“索引”

目录和产品模型，指定

category.html 文件，添加代码到分类页面

关系，70

目录应用，在目录中创建目录，45

category_list() 包含标签函数，

目录数据，创建应用，348—349

修改以使用缓存优先，291

目录视图，编码，68—69

category_list.html 文件，添加内容，103—

目录.html 文件

添加警告消息，228

cc_expire_months() 方法，创建 Python

列表，136

创建，26—27

cc_expire_years() 方法，136

创建，26—28

证书颁发机构

微调以使用新的模板标签，104

功能，334—335

目录.html 模板文件，创建以容纳

最著名的，335

网站布局，347—348

证书文件

catalog/category.html 文件，添加产品

添加标题到所有来自 NginX 的请求

缩略图，178

catalog/models.py 文件，添加导入和

创建，336

信号连接到，292

证书签名请求（CSR）

catalog/product.html，更改为调用标题

创建，178

生成，335

certificates，在 Windows 服务器上，336

更改密码页面，创建，162—163

字符编码，网站地址，138

catalog/product.html 模板，添加代码

限制产品评论表单显示，

到，143—149

目录和产品管理员，57—59

Category 类，添加 cache_key 属性，

结账视图和 URL，141—143

292—293



checkout.html 文件，添加模板代码到，

类别描述字段，51

144—145

类别链接列表，73

checkout.html 模板，添加重定向到

类别列表，在登录页面左侧列创建，170—171

网站，350

checkout.py 文件

类别列表标签，重新创建，103—104

在类别模型中修改 get_checkout_url() 函数，

类别模型

138—139

编码，50

创建，119

创建，50—54

checkout_tags.py，添加到 templatetags

类别模型类

目录，144

在目录中连接新的 Manager 类，181

CheckoutForm 类，获取到，136—137

为其编写测试类，314

子元素，引用第一个和最后一个，209

类别页面，项目列表，48

Churcher，Clare，《*数据库设计入门*》作者，

类别测试，309—312

“索引”

clean() 方法，88

信用卡信息，添加表单字段到

clean_field_name() 方法，在表单类内部指定

捕获，137

信用卡模型和表单，273—278

Client 实例，创建一个包含项目的实例

信用卡号码，验证，133

购物车，318

信用卡交易，129

Client 测试类，添加到 tests.py，318—319

信用卡验证，Python 函数，134

cloud_for_model() 方法，使用它检索给定模型的全部标签

交叉销售，智能地，193—204

for a given model with，225

跨站请求伪造 (CSRF) 攻击，

cmemcache 模块，网站地址，287

防止，263—265

CNP 交易。*见*卡未出现 (CNP)

跨站脚本攻击

交易

自定义模板过滤器以防止，96

代码，测试，300—301

防止，262—263

注释你的代码，91

测试，262—263

commit 关键字参数，127

CRUD 命令，41

配置，本地设置，259

加密哈希函数，用于存储

联系页面，105

密码，266—268

联系静态 flatpage，添加，106

CSRF。*见*跨站请求伪造 (CSRF)

内容迁移，244—245

攻击

contenttypes 框架，Django 的，221

CSS，添加，29—34

Context 对象，24—25

CSS 和 JavaScript

上下文处理器，67

将其移动到单独的文件中，295

创建有效的，67

减少外部组件的数量，

将其提供给项目，67—68

295—296

context_instance 参数，get_object_or_404，

CSS 文件

添加超链接导航列表到，35

context_processors.py 文件，创建，67

添加样式以定位和样式化新的 div

COOKIE_SESSION_AGE 值，设置，285

cookies

添加样式到，104

检查，87

附加到模板文件，31—32

销毁虚拟的，87

对于非常大的网站，33

在购物车应用程序中启用的重要性，86

CSS 样式定义，在样式表中添加

使其不可读，85

颜色标签链接，224

设置为最后 90 天，85

CSS 样式，管理界面，338—339

使用 CSS 样式跟踪购物车数据，81

css.css 文件

编写一个虚拟测试文件，87

添加 field.checkout 样式到，146—147

核心竞争力，2

添加新的 CSS 类到，72

create_order() 方法，140

CSVs（逗号分隔值），40

create_order() 函数

货币过滤器，创建自定义，96—97

在应用程序中存储货币值，49

更新订单信息页面，170

自定义货币过滤器，创建，96—97

created_at DateTimeField，指定反向

自定义 sale_price() 方法。*见*sale_price() 方法

信用，129

自定义模板标签，添加，101

信用卡数据

客户订单，包含的项目列表，151

从表单提交数据中提取，140

客户注册，重新访问，259—261

安全存储，269—270

基于客户的订单过滤，195

信用卡表单

购买此产品的客户也

示例，276

添加到产品页面，

处理输出，277

“索引”

Cutts，Matt，网站地址，234

描述元标签，推荐的最大长度，234

“**D**”

/diagnose，添加用于调试问题的，121

__dict__ 属性，64-65

Daswani，Neil，《*安全基础*》：*每个开发者

字典攻击，260

都需要知道*》作者，278

请求的头部字典，138

数据

dir() 方法，64

从数据库中删除旧的，284—286

目录，复制密钥文件和证书文件

陈旧数据的优点，287—288

到，336



data, 转移与 Django，338

distinct() 方法

数据加密标准 (DES)，被

调用以消除重复项，194

高级加密标准 (AES)，

使用获取不同产品购买列表

数据层，44

分布式版本控制系统，Git 作为，6

数据仓库原则，247

劳动分工，其优势，255—256

*《数据仓库工具箱》，由 Ralph Kimball 编著*

Django

和 Margy Ross，246

管理界面，4

数据库

App Engine 补丁，343—345

对性能的影响，280—286

可用性，4

在数据库中存储机密信息，266—267

配置 Apache 与其通信，328

数据库引擎，排序和大小写敏感性

在，42

创建一个站点，17—18，38

数据库索引，创建，283—284

处理异常，22—23

数据库表，可以在其中执行的基本操作

部署哲学，324—325

下载，4

数据库，从数据库中删除旧数据，284—286

在数据库字段上强制唯一性，

数据库。*另见*关系数据库

介绍，40—44

处理对站点提出的请求，23

规范化，43

将 Apache 连接到，328

为您的产品设置，39—78

安装，8—9

日期，在应用程序中使用，50

DateTime 字段，52

在 Google App Engine 上，341—364

DAVE (删除、添加、查看和编辑)，41

按订单结账，130—151

调试模式，其弊端，258

DEBUG 值，设置为避免安全

设置以避免安全漏洞，258

DEBUG 变量，设置为 True，36

测试，299—321

decimal_places，DecimalField，55

使用其转移数据，338

DecimalFields，在存储货币值中，49

URL 管理，4

装饰器，@ 字符作为，53

定义语言 (DDL)，查看，60

*《MySQL 完全指南，第三版》*，

欢迎来到，17—19

由 Michael Kofler 编著，40

它为项目创造了什么，18—19

DELETE 命令，41

它给你什么，44—45

delete() 函数，从缓存中清除一个项

Django 管理界面，56—65

添加新类别到，62

delete_old_carts.py 文件，调用以删除旧

更改 settings.py 文件，56—57

购物车，285

自定义，63

将应用程序部署到生产环境，323—339

主页，61

登录屏幕，61

django-sphinx，作为第三方搜索解决方案，

Django 应用程序，定义，39

Django 缓存 API，低级，289—291

django-tagging

Django 客户端测试类，创建新实例

将其添加到项目 INSTALLED_APPS

部分，220

Django 内容类型，221

下载和安装，220—221

Django contenttypes 框架，221

dmigrations，175

Django DB Log 中间件模块，22—23

do*auth*capture() 函数，其工作方式，138

Django 异常，记录，22—23

doctests，299

Django 源框架，与 Django 源代码交朋友，153—

Django 源代码，1

Django 模板块，26

使用 Django 网络框架创建，1

Django 模板过滤器，使用，71—72

创建自己的，2—3

Django 模板过滤器，96—97

它是如何工作的，75—77

Django 模板，24—25

if 和 for 标签，96

审查代码，73—75

级别，25—28

Django 模板系统，基础知识，23—25



Django 测试套件，使用，

ecomstore.crt 证书文件，创建，336

299—321

ElementTree 库，网站地址，114

Django TestCase 测试方法，302

加密和解密密钥，安全存储

Django 用户模型，添加字段，155

的，271

Django 用户资料，创建，165—171

加密密钥，创建子目录

Django 视图，作为 Python 函数的作用，23—

系统外壳以保存，272

加密过程，创建用于的密钥，

Django 网络框架

使用构建网站，1—16

环境，配置以使 Apache 可以与

创建网站，17—18

Django，328

使用原因，4—7

错误日志，远程数据 API 和网络

djangodblog 应用程序，45

编程，362—363

Django 的身份验证应用程序，挂钩，

错误消息，在“添加到购物车”表单中处理，

154—165

example.com，在“站点”部分，105

“索引”

exclude 变量，58

为“订单信息”页面添加代码，167

外部组件

为密码安全添加代码，260—

优化，296—297

减少数量，295—296

为添加自定义下拉菜单，134—

“**F**”

将表单类定义添加到，274—275

将审查表单定义添加到，214

fetch() 方法，用于结果列表，351

创建并添加代码到，355

文件未找到，以及自定义 404，77

*Python 网络编程基础*，

FileField，55

由 John Georzen 编写，151

filter() 函数，164

*安全基础*，由 Neil Daswani，

基于顺序的过滤，194

Christoph Kern 和 Anita Kesevan，

过滤器，链接在一起，182—183

Firebug，Firefox 的插件，7

Firefox，作为浏览器使用，6—7

frequent_search_words() 函数，调用以

获取 Python 列表，199

Firefox 访问性扩展，Firefox 的插件，7

前端工程，293—297

功能规范，在编程之前创建

固定装置

从测试数据库创建，307

功能测试，编写，304—307

使用管理测试状态，307—308

在每个测试类中指定，308

flatpages

“**G**”

添加到管理界面，105—107

使用生成 *cart*id() 方法创建静态内容，

ID，85

flatpages 应用程序

为 Django 创建默认.html

文件，37

文件，345

为静态内容，105—107

hooking up，105

flatpages 子目录，创建 default.html

GET 和 POST，在处理表单时使用，88

get() 函数，在缓存上使用，289

footer_links.html 模板，添加缓存标签

get_absolute_url() 方法，使用以获取缓存

键值，288

外键，43

get_absolute_url() 方法

表单

在订单模型上定义，162

在保存之前检查有效性，127

调用的影响，53

保存，127—128

生成 Product 模型上的链接，244

表单类，继承自 ModelForm，127

将表单类定义添加到 forms.py 文件，274—275

get_checkout_url() 函数，修改，139—140

get_object_or_404，在 Django 中使用，69

表单字段

get_recently_viewed() 函数使用，201

将表单添加以捕获信用卡

信息，137

global_settings.py 文件，打开，67

设置大小属性，136

Google

表单变量，与每个产品

响应提交 sitemap 到，242

Google Adwords 关键字工具，用于检查

关键字，235

Google Analytics，246

forms.py 文件

注册，248

“索引”

Google App Engine

Hello App Engine Path，用于 Django，346

将项目部署到，50

help_text 属性，51

Django 在，341—364

helper 函数（方法）

在 forms.py 文件中，136

注册开发者账户，342

注册账户，342

开始注册过程，342

主页

关于主页的不便事实，342

构建，202—204

通过短信验证账户，343

示例，33

Google App Engine 补丁，网站地址，343

建议，196—202

Google App Engine SDK，下载用于




主页视图函数，从

Python 环境添加数据，343

新统计应用添加，203

Google App Engine Store

水平整合模型，调用

创建新的，346—353

明确用于部署，325

视图和模板，356—361

托管计划，为您的应用部署寻找，

Google Base，网站地址，251

Google Base 产品源，251—252

主机名，规范化，237

Google Checkout API，109—124

HTML 锚标签，提供复制和

用于测试 Google

粘贴到其他网站的沙箱账户，232

Checkout，110—111

HTTP 请求

使用注册，110—111

在 Python 中制作，114—115

提交订单到，111—112

安全的，128—129

Google Checkout 按钮，结账视图和

HTTP 状态码 500

URLs，141—143

含义，219

Google Checkout 商户账户

使用视图函数进行故障排除，220

注册，110—111

httplib HTTP 常见状态码表，

升级沙箱账户，124

Google Checkout 页面，将用户重定向到，119

httplib 模块，在 Python 中，128

Google Checkout 沙箱账户

HTTPS 协议，为部署 Web

注册，110—111

应用程序配置，334

网站地址，110

混合方法方法

Google Checkout XML API，网站地址，

添加到产品页面，196

方法，196

Google 数据存储，管理索引，361—

“**I**

Google Keyczar，271—273

使用后修改导入语句

使用 icontains 字段查找关键字参数，

easy_install 实用程序，273

使用检索产品，180

Google Sets，用于关键字列表，235

id 整数字段，41

Google Webmasters，245—246

图片标语，在模板中更改，178

google_base.xml，创建模板，251

图片标签，浏览器处理 alt 文本，

google_checkout.py 文件，创建，116—118

Google 的 SEO 指南，网站地址，232

图片模板，更改，177—178

组，应用权限，257

ImageField，55

图片

“**H**

添加新产品页面，176—177

处理，173—174

哈希盐，用于计算哈希值，268—

入站链接，重要性，232—233

include 指令，使用，35—37

Haystack 搜索包，192

在 catalog_tags.py 文件中添加包含标签，202

inclusion_tag()函数调用，将模板

join()函数，使用，34

名称传递到，102

连接，避免昂贵的，281—283

IndexError，尝试获取类别时引发，

jQuery

基础知识，209—211

继承，使用高级模板，25—28

下载，208—209

__init__()方法，88

用于 Ajax，208—213

__init__.py 文件，45

jQuery 函数，链接在一起，210

创建，188

jQuery JavaScript 库，208

用于 ecomstore 项目，18

jQuery 对象

内部 Meta 类，排除值，137

使用 jQuery 引用 DOM 中的元素，209

INSTALLED_APPS

通过$语法，210

包括 sitemaps 应用，243

安装重定向应用，244

“**K**

INSTALLED_APPS Python 元组，22—23

安装

Kern, Christoph，*安全基础*：*每个*

MySql，9

*每个开发者都需要知道*，278

PyDev 扩展，9

Kesevan, Anita，*安全基础*：*每个*

Python，7—8

软件，7—9

密钥文件，生成不需要密码的

整数数据类型，在应用程序中使用，50

密钥名称，选择值，289

InvalidSignatureError 异常，由

Keyczar Decrypt()函数引发。*见* Google Keyczar

密钥 czar.py 模块，用于创建密钥，272

库存管理和采购，用于 e—

密钥和证书，使用 OpenSSL 生成，

is_active 权限，使用控制对站点的访问

密钥集，使用 keyczart 模块创建，272

is_bestseller 字段，55

is_featured 字段，55

关键字列表

生成，235—236

在，236

使用 Google Sets，235

is_staff 权限，使用控制对站点的访问

is_superuser 权限，使用控制对站点的访问

keywords

在 URL 中使用，234—235

is_valid()方法，127

isapi-wsgi 模块

keywords 元标签，内容，234

用于将 IIS 与 Python WSGI

集成



Kimball, Ralph, *数据仓库工具包，第 2 版：*

*维度应用完整指南*

328 页

*建模（第二版）* 由，246 页

获取源代码的网站地址，

Kofler, Michael, *MySQL definitive guide*，

第三版由，40 页

ISUD 助记符，在 SQL 语法中，41 页

Kornewald, Waldemar, App Engine Patch

项目由，343 页

JavaScript，完成细节，226—229 页

JavaScript 函数，用于链接视图函数

购物车框链接，创建自定义模板标签

和接口，223 页

包含，101—102 页

JavaScript 库，可用性，208 页

list_display，58 页

JavaScript 对象表示法（JSON），211—212 页

list_display_links，58 页

使用返回网站上的所有活动产品，

list_filter 属性，150 页

“索引”

list_per_page，58 页

Mercurial，6 页

本地设置，配置，259 页

Meta 类

locale 模块，格式化和显示

声明，52 页

使用它声明货币值，97 页

在它上定义两个方法，53 页

localflavor 模块，用于捕获表单

在其他国家/地区的信息，134 页

meta 标签，对于搜索的重要性，233 页

locals()函数，69 页

meta 标签和页面标题，配置，66—68 页

位置，位置，位置，项目路径，34 页

微格式化数据，示例，239 页

log_product_view()函数

中间件，125 页

添加对它的调用，202 页

MIDDLEWARE_CLASSES Python 元组，22—23 页

获取有效 IP 地址的逻辑，311 页

减号（-）符号，用于逆序排序，52 页

logged_out.html，创建模板，160 页

mod_rewrite，网站地址，37 页

登录和注册页面，创建，156—160 页

mod_rewrite 模块，实现自定义

使用中间件类创建登录页面，238 页

添加代码，157 页

mod_rpaf 模块，安装，332 页

创建，156 页

mod_wsgi 文件，创建，328—329 页

登录视图，代码，153—154 页

mod_wsgi 模块，用于将 Apache 钩入

login()函数与 authenticate()函数的比较，158 页

Django，328 页

日志页面，包含您的服务器错误信息

app，363 页

模型字段数据类型，48—50 页

查找，与 Q 对象复杂的，182—183 页

模型层，41 页

Luhn 算法，134 页

模型管理器，查询产品数据，

180—182 页

“**M**”

模型关系，顺序的重要性，63 页

模型结构和数据，玩耍，64—65 页

*make*token()函数，调用，317 页

模型验证，注意事项，59—60 页

manage.py 文件，添加常用命令，

ModelForm 选项，充分利用，127 页

模型，搜索，280—281 页

manage.py 文件

模型。*另见* Django 模型

内容，21 页

玩耍结构和数据，64—65 页

对于 ecomstore 项目，18 页

同步和验证，60—63 页

Manager 类，创建自定义，181 页

models.py 文件，45 页

多对多关系，42 页

向 Product 模型添加代码，

max_digits 参数，DecimalField，55 页

MD5 哈希算法，用于计算

密码哈希，268 页

向 models.py 中添加代码，

媒体生成器实用程序，添加 brubeck.css 文件

在，360—361 页

创建 MEDIA_VERSION 号的重要性

更改已部署站点的，345 页

Modern Musician 应用程序

Memcache wiki，网站地址，290 页

代码在审查中，73—74 页

Memcached，使用它进行缓存，287 页

开始之前要考虑的因素，9—12 页

Memcached 服务器，一旦安装，连接

功能规范，2 页

它的工作原理，75—77 页

商户 ID 和商户密钥

猴子补丁，在 Python 中，155 页

添加到 settings.py 模块，115 页

MooTools，JavaScript 库，208 页

用于 Google Checkout，115 页

我的账户页面，160—162 页

商户密钥和商户 ID，用于 Google

添加导入语句到，161 页

Checkout，115 页

“索引”

创建，156 页

订单管理，149—151 页

最终示例，160 页

ORDER BY 子句，在 SELECT 查询中使用，42 页

我的产品页面，示例，74—75 页

订单结账

Django，130—151 页

要求，124—129 页

MySQL

订单详情页面，167—169 页

安装，9 页

创建，156，163—165 页

网站地址，21 页

订单过滤

MySQL 数据库

基于客户的，195 页

为 Django 项目创建，19—22 页



混合方法，195—196

在更改密码之前的重要性

订单表单和结账模板，143—149

使用，20

订单信息模型，131—133

MySQL 存储引擎，20

订单模型

mysql utf-8 校对，21

其内容，131

mysqldump 实用程序，网站地址，339

在它上定义 get_absolute_url()方法，162

订单处理，准备模块，139—

“**N**

订单详情 URL 条目，157

NameVirtualHost 指令，更新，334

order_info.html，创建并添加代码，

导航标签，创建，107—108

navigation.html 文件

基于订单的过滤，194

添加额外的链接到，159—160

排序变量，58

编辑链接列表，107

设置，52

网络连接，创建，128

OrderItem 模型，内容，131

网络延迟，处理，226—227

OrderItemInline 类，创建，150

Nginx

订单

配置以转发 IP 地址，332—333

提交到 Google Checkout API，111—

用于静态媒体，331

安装和配置，331—333

ORM，在 Django 中，44—45

网站地址，331

NginX 虚拟主机文件，添加条目以

监听 443 上的流量，337

“**P**

NoArgsCommand，创建其子类，286

填充类，使用，31

“不是自己发明的”（NIH）综合症，危险，

锁头符号，表示受保护网站，124

页面内容，对于搜索的重要性，233

n-tier 架构，44

页面未找到错误，在 Django 中，69

数字，存储，50

页面标题和元标签，配置，66—68

PageRank 算法，搜索引擎使用，

“**O**

搜索结果分页，183—184

偏移，计算公式的，351

pagination_links.html 文件，创建并添加

模板代码到，189

old_price 字段，参数，55

Paginator 实例，在 views.py 文件中创建新的

OLAP（在线分析处理），247

OLTP（在线事务处理），247

一对一关系，42

参数，用于 POST 请求的 URL 编码，

一对多关系，43

打开和关闭表单元素，创建，

Parlar，Jay，创建 SSL 中间件，125

passkey.py 文件，创建并添加代码到，

OpenSSL，网站地址，335

“索引”

密码短语，从密钥文件中删除，335—336

对其进行编辑，174—175

password_change_done.html，添加模板

代码到，163

password_change_form.html，添加模板

代码到，162—163

创建密码，54—56

使密码更安全，260—261

编辑密码，175—176

安全存储客户，267—269

最重要的字段，56

PCI（支付卡行业）合规性，11

从字段中删除字段，175

PCI 安全标准，阅读和遵守

Product 模型类，添加带有 cache_key

属性到，292—293

Product 模型类，将新的

Manager 类与其他 ORM 匹配器连接，281

性能，改进，279—297

Product 模型实例，添加新标签到，

period (.)字符，使用反斜杠转义，

产品订单，使用订单号查找，

权限。*另见* Django 权限

应用于组，257

产品页面

添加新的重定向到，244

添加 RDFa 格式标记到，239—240

POST 和 GET，在处理表单时使用，88

构造 POST 请求的基本知识，114

决定所需信息，47

post()函数

粗略草图，46

接受的参数，212

使用 post()函数进行 Ajax 请求，212

混合方法，195—196

*prepare*words()函数，186

prepareDocument()函数，211

添加事件和行为到响应上下文中，216

产品分页，测试，191

产品评论控件，在动作中的流程，216

prepend()函数，使用它将评论添加到

reviews div 的顶部，219

向产品评论表单添加评论，219—220

prepopulated_fields 变量，58

故障排除，219—220

表示层，44

产品评论，213—220

预览应用，创建，28

在 Ajax 中添加，219—220

主键，41

等式中的 Ajax 部分，216—219



隐私政策，为购物车应用程序创建页面，

产品搜索

创建即时页面，179—180

process() 方法，140

实现，179—192

处理状态，133

产品标签云页面，添加到网站页脚中，

产品和分类管理员，57—59

225—226

产品目录

产品标签，220—226

测试，304—313

启用，222

为其编写功能测试，304—307

产品模板，添加表单变量，92

产品目录模型测试，编写，313—315

product.html 文件，添加代码，71

产品目录标签，220—226

product_list.html 模板文件，创建和

Product 类，添加代码，203

添加代码，202

产品数据，设置，45—56

product_review.html 文件

产品数据库表

添加 CSS 代码，215

添加三个新列，175

创建并添加代码，215

“索引”

product_thumbnail.html，创建，178

“**Q**”

products() 函数，调用以获取搜索

结果，186

Q 对象，使用其进行复杂查询，182—183

profile.py 文件，创建并添加函数

查询，拆分以提高性能，定义到，168

*《编程集体智慧》*，作者 Toby

查询字符串，它包含的内容，263

Segaran，204

Query(Category)，google.appengine.db.Query

促销电子邮件框，122

由其生成，350

属性装饰器，在 Python 中，115—116

查询

原型，JavaScript 库，208

对其应用过滤器，181

公钥密码学，非对称

模型管理器用于产品数据，180—182

公钥密码学使用，334

电子商务应用程序的采购和库存管理，13

随机数生成器，由

操作系统提供，198

put() 方法，调用以保存生成的购物车

items，355

RDFa 格式化标记，添加到产品

PyDev 扩展，安装，9

页面，239—240

Python

ready() 函数，在文档

在 Python 中构建 XML 文档，112—114

body 上调用，210

Python 中的鸭子类型，155

订单后收据页面，148

在 receipt.html 文件中添加模板代码，145—

Python 抽象表示法一库

创建符号链接，272

recommended_from_search() 函数，200

recommended_from_views() 函数，使用，

网站地址，271

Python 和 Django 测试方法，301—303

安装 redirects 应用程序，244

Python 密码学工具包

Django 中的 redirects 框架，244

用于在 Python 内部处理密码学，244

处理退款，124

注册表单

网站地址，271

使其更安全，260—261

Python 装饰器，关于其的注意事项，53

使用隐藏输入字段进行签名，264—265

Python 函数

更新视图函数以提高

作为 Django 视图的作用，23—24

安全，261

注册页面

返回目录作为字符串，34

创建，156

Python httplib 模块，使用提交敏感

设置视图，157

数据，128—129

registration/order_details.html 文件，创建，

Python 图像库 (PIL)，安装，174

Python 列表推导式，使用构建结果

与，136

关系数据库。*另见*数据库

Python 编程语言

使其成为 Python 编程语言的原因，42—44

用 Python 编写的 Django 网络框架，4

--remote 参数，用于查询和编辑

安装，7—8

Python 属性装饰器，115—116

render_to_response() 函数

使用 Django 的 render_to_string() 函数，301

使用 Python unittest.TestCase 测试方法，301

使用 Python-memcached 模块，网站地址，

使用，69

render_to_string() 函数，使用 Django 的，

reorder quantity，13

“索引”

request，请求的标题字典，138

script.aculo.us，JavaScript 库，208

scripts.js 文件，添加自定义 JavaScript 代码到，

resolve() 方法，检索模板 _name 关键字参数

值的

实现搜索，使用，184—185

使用，309—310

搜索应用程序，向 tests.py 文件中添加代码，319

资源描述框架在属性中。

搜索框

*另见*语义网-microformats &

添加到搜索模块，191—192

响应对象，用于测试变量的上下文属性

解决与的问题，211—211

搜索引擎优化，11

重启命令，执行启动和




搜索引擎优化 (SEO), 66, 231—254

停止使用，327

搜索引擎结果页面 (SERPs), 制作

results() 视图函数，添加代码到，191

适合添加到，231

results.html 文件，创建，190—191

搜索引擎

retrieve() 方法，获取当前

规范化过程，237

使用带有认证用户配置文件的，168

做出最佳猜测，237

退货政策页面，105

为搜索引擎创建网站地图，242—243

反向排序，排序在，52

搜索模块，185—187

为 Apache 添加反向代理模块 (mod_rpaf)，安装，332

搜索结果，分页问题，183—184

为 models.py 添加代码的审查模型，213

搜索模板标签，187—189

搜索视图和模板，189—192

审查模型和表单，213—214

search.py 文件，创建，185—187

robots.txt 文件

添加到您的网站，241—242

创建并添加文本，241

search_fields，58

罗斯，玛吉，*数据仓库工具包，第 2 版：维度*

*建模的完整指南*，246

search_tags.py 文件，创建并添加代码

迁移到 Django，175

运行，61

搜索，处理，198—200

运行 App Engine 项目，179—180

SearchTerm 模型，在 search/models.py 内编辑

第 508 条，网络无障碍指南，10

“**S**

安全

对于应用程序的重要性，10

sale_price() 方法

MySQL 数据库，20

使用自定义，72

安全测试，319—321

使用，313—314

塞加恩，托比，*编程集体*

沙盒账户

创建，110—111

SELECT 命令，41

升级到 Google Checkout 商户

语义网-microformats & RDFa，238—240

使用 Google Checkout 按钮，120

save() 方法，在视图中调用，202

可扩展性，对于性能的重要性，279

SEO 指南，Google 网站地址，271

缩放，为了提高性能，279—297

施奈尔，布鲁斯，*应用密码学*

*协议、算法和 C 源代码，第 2 版*，270

“索引”

SESSION_AGE_DAYS，调用以删除旧的

使用 Google Checkout 按钮，120

购物车表，添加 CSS 样式定义，97—98

会话

启用和使用，85—86

简介，80—86

购物车 XML 示例，112—113

从数据库中删除过期的，284

SessionStore 类，请求会话对象作为

使用 Memcached 加载产品，291

set() 函数，用于在缓存中设置新项，289

set() 方法，检索当前用户的配置文件

注册页面，创建模板文件，158—159

使用，168

simplejson 模块

settings 文件，在存储每行产品数量，199

网站地址，271

settings.py 文件

网站结账和订单，109—151

添加配置值，137

网站导航包含，35—37

添加 Merchant ID 和 Merchant Key 到，

sitemap.py 文件，创建并添加代码到，

/sitemap.xml，在浏览器中测试以验证其

正常工作，243

添加新的购物车应用程序，83

网站地图

添加新类到

为搜索引擎，242—243

使视图可见，243

添加配置文件到，242

更改 Django 管理界面，56—57

提交，245

定义一个常量变量，189

大小属性，为表单字段设置，136

为 ecomstore 项目，19

跳转链接，添加到代码，31

settings_local.py 文件，创建配置变量，259

setup() 方法

网站地址，326

由 Django 测试运行器调用，305

slideToggle() 函数，用于将隐藏

实例化 Client 类，306

元素显示出来，216

SHA-1（安全哈希算法），用于安全

存储密码，267—268



SlugField 字段类型，48

已发货状态，133

用于记录查找，49

运输选项，添加到 XML 购物车，118

软件

Shopify，在线销售应用的程序，2—

安装，7—9

在书中使用，5—6

购物车

sort_words() 函数，传递 Python 列表到，

创建，79—108

命名，79

源代码

需求，79—80

部署到您的部署机器上，328

购物车模型，82—83

与 Django 的购物车交朋友，153—154

需求，82

规格，在创建功能之前

购物车页面

编程，1—2

向 CSS 文件添加样式定义，97

Sphinx 全文搜索引擎，网站地址，

创建，95—101

打开购物车模板并替换代码

蜘蛛，搜索引擎使用，232

在，98—100

split() 方法

“索引”

在字符串上调用，138

strftime('%B') Python 函数，在 Python 中进行复杂查找的好处，182—183

使用，136

SQL，简介，40—42

字符串字段，在您的应用程序中定义，49

SQL 注入攻击，防止，265—266

strip_non_numbers() 方法，136

SQL 语法，基础，40—42

STRIP_WORDS 常量，186

SSL（安全套接字层），为

结构化查询语言（SQL）。*见* SQL；

部署 Web 应用，334—338

SQL 语法

SSL 中间件

已提交状态，133

由 Stephen Zabel 和 Jay Parlar 创建，

Subversion，6

Subversion 仓库，代码可用于

从，6

超级用户账户，为 Django 项目创建，

钩入项目，126

使用 SSL 保护网站，124

供应链管理，用于电子商务

网站地址，126

应用程序，13

startapp 搜索应用程序

对称加密，270

向其中添加模型定义，184

syncdb 脚本，运行，61

创建，184

HTTP 的无状态性，81

“**T**”

静态内容，在 Windows 上提供服务，33

静态媒体生成器，在 App Engine 补丁中，

标签云，创建，224—226

标签模型，功能，221

stats 应用程序

tag.html 模板文件

创建模型以记录产品页面查看次数，

向其中添加模板代码，225

添加 URL 定义，225

在 stats.py 文件中创建 stats.py 文件，197

创建，229

创建以存储跟踪信息的代码，

tag_link.html 文件，创建并添加代码到，

在，197

TaggedItem 模型，功能，221

在添加导入和函数定义，

标记模块，注册您想要标记的模型，221

向添加导入和函数定义，

Tamper Data，Firefox 的插件，7

200—201

任务，每天运行，14

在 stats.py 文件中创建，197

模板，搜索视图和，189—192

状态字段，状态的意义，133

模板 & 视图

store 应用程序

基础，23—25

创建 store_product.html 模板文件

更改，214—216

在，359

模板缓存，288—289

为分类页面创建模板文件，359

创建模板文件，69—72，358

创建主页模板文件，358

模板过滤器，在 Django 中，96—97\. *另见*

在添加 URL 条目，357

创建模板包含标签，187

store() 函数，添加代码以跟踪 _id，

模板继承，25—28

模板标签，添加自定义，101—108

store/views.py 文件，创建视图函数和

URL 条目，356—357

template_name 关键字参数，检索

store_category_list.html，创建并添加

链接代码，350

模板。*另见* Django 模板

高级继承，25—28

与 Django 源一起提供，155

“索引”

模板目录

创建一个新的，198

在创建 billing 子目录并添加

为生成随机字符字符串，276

在创建 catalog.html，26—27

商标和版权问题，235

在创建 checkout 子目录，144

故障排除，产品评论表单，219—220

True/False 字段，51

使用管理产品，56

模板文件夹，在创建标签目录，35

try 关键字，检测异常，114

模板，URL 和视图，65—73

Twitter，字典攻击，260

模板/标签目录

创建 footer.html 文件并添加代码

“**U**”

在，107

在创建 form_table_row.html，143—144

Ubuntu Linux Server 8.10 操作系统，



templatetags 目录

部署示例，完成于，325

创建，187

Ubuntu Server，注意事项，327

创建并添加模块到，144

Ubuntu Server 服务器，安装 Apache 网络服务器

测试类，解剖，303

服务器在，326—327

测试代码，用于模拟成功添加到—

下划线 (_) 字符，在函数中使用

购物车操作，315—317

名称，91

测试数据库，创建，301

__unicode__() 方法，检查，314

测试方法，编写以确保产品视图正确

UPDATE 命令，41

工作正确，310—311

update() 方法，添加查询到结果

测试订单，示例列表，150

带有字典，186

测试页面，运行，346

URL 定义，添加到目录应用的 urls.py

测试状态，使用 fixtures 管理，307—308

文件，219

test_add_product() 方法，查看，317

urlcanon.py 文件，添加重定向中间件到，

测试

将自动化添加到您的应用程序中，300

urlfetch 语法，使用，363

结账表单，318—319

forms 和购物车，315—318

urlpatterns，添加代码，190

实现监听器的实现，330

urlpatterns 元组，更新，65—66

Web 应用程序的安全性，319—321

urlresolvers 模块，返回位置

测试，在项目中为单个应用程序运行，305

带有结账页面的，140

tests.py 文件，45

URLs

将 Client 测试类添加到，318—319

关于它的几句话，37

为类别测试添加代码，308

在 URL 中使用最佳分隔符，234

由 Django 创建，303

URL 中的关键字，234

从 URL 中删除占位符代码，304

将内容从一个移动到另一个，244

TextField 字段类型，48

提交到 Google 的网站，240—241

完成 Google Checkout 后的“感谢”页面，

urls.py 文件

添加代码以导航到主页，

第三范式（3NF），43

28—29

第三方搜索解决方案，192

添加代码到，65

三层架构，44

添加行到 URL 模式列表中，155

超时值，为缓存中的项设置，290

添加逻辑以包含静态媒体路径，32

标题和元标签，233—234

添加机器人代码到，242

标题标签，充分利用，233

添加 URL 定义到，224

tracking_id

添加 URL 定义到，156—156

在 store() 函数中添加代码，198

创建并添加 URL 条目到，358

在新的搜索应用中创建，190

“索引”

创建新的，141

在营销应用中创建 URL 条目，添加导入语句和视图

创建 URL 条目，添加导入列表和两个视图

编辑以导航到管理界面，57

添加函数，141—143

为 ecomstore 项目，19

将产品评论视图函数添加到，217

使用 URL 生成和路由链接，53

添加标签云函数到，224

urlset

添加用于标签的视图函数到，223

在内部创建其他 URL 元素，242

在内部添加视图函数，252

Google 设置的最大值，243

更改 show_cart() 视图函数，100

用户账户，创建，153—171

创建单个视图函数，28

User 模型，用于创建用户账户，153—

创建单个视图函数，275—276

创建视图函数，163

用户会话信息，跟踪，84

在网站根目录下使 robots.txt 文件可用，241

更新以处理 POST 请求，91—92

用户，应用权限，257

views.py 模块，在 else 块中添加代码，

utils 应用，创建并添加到 settings.py 文件，

虚拟主机，在 sites—内部创建文件

uviews.py 文件，在产品视图中添加代码，

可用，332

virtualenv，网站地址，323

void，129

“**V**”

val() 函数，在元素上调用，211

“**W**”

验证，模型的，59—60

警告消息，添加到网站顶部，228—229

value() 方法

Web 可访问性

使用它的缺点，280

对于应用程序的重要性，10—11

使用它获取一个或几个字段，280

监管指南，10

Verisign

Web 应用程序项目，使用 appconf.py 部署，

用于证书验证，335

网站地址，335

Web 应用程序

版本控制，关于的说明，6

水平扩展，324

视图，简单的用于测试主页，28

垂直扩展，324

视图函数

安全测试，318—321

创建以处理搜索请求，180

为什么我们要测试它们，299—300

创建以处理新提交的标签，

Web 开发，开始，1

Web 安全性，概述，255—278

视图函数和 URL 条目，为 App Engine 创建

Web 服务器，使用 Apache 2.2 作为，326

Web 服务器网关接口 (WSGI) 标准

接口，由 Google App

views

Engine 支持，341

编码目录，68—69

创建传递 RequestContext 对象的，

将网站投入生产，240—245

保护免受外部攻击，258—266

从内部保护，255—257

在 views.py 文件中添加代码以使用视图函数，189—190

验证您拥有它，245

添加代码以使用 Memcached 加载

产品，290

高级集成方法 (AIM)

在 views.py 文件中添加数据，203

实施指南，138

Amazon 的弹性云计算，325

“索引”

Apache 2.2，326

mysqldump 工具，339

App Engine 文档，362

Nginx，331

Authorize.Net 测试账户，148

OpenSSL，335

buildout，323

Prototype，208

Capistrano，323

Python 密码学工具包，271

cmemcache 模块，287

Python 函数用于信用卡验证，

Django 在线文档，63

django-sphinx，192

Python 图像库 (PIL)，174

dmigrations，175

Python-memcached 模块，287

Dojo，208

Resource Description Framework 在

属性中的 duck 类型，238

ElementTree 库，114

robots.txt 文件，241

关于静态文件的建议，32

script.aculo.us，208

关于开发者性能规则的建议，209

关于 Django 软件下载的建议，4

关于下载 django-tagging 的建议，220

Sphinx 全文搜索引擎，192

关于下载 Google App Engine 补丁的建议，

SSL 中间件，126

strftime('%B') Python 函数，136

关于下载 Google App Engine SDK 的建议，

用于注册 Authorize.Net 测试账户的建议，

用于下载 jQuery 的建议，208

Verisign，335

用于获取 isapi-wsgi

virtualenv，323

模块的源代码，328

WebFaction，326

用于记录 Django 异常的包的建议，22

YUI，208

用于 XML 规范信息的建议，113

webapp 框架，在 Google App Engine 中，341

WebFaction，网站地址，326

WHERE 子句，41

widget 参数，87

Google Adwords 关键字工具，235

通配符字符 (*)，在 SQL 查询中使用，280

Google Base，251

Windows 系统，返回目录

作为字符串的功能，34

Google Checkout 沙盒账户，110

Google Checkout XML API，111

“**XYZ**”

Google Sets，235

Google Webmasters，245

XML 文档

Google 的 BigTable 数据库存储引擎，

良好形成的规则，113

在 Python 中构建，112—114

Google 的 SEO 指南，232

XML 网站地图，示例，242

Haystack 搜索包，192

Luhn 算法，134

Memcache wiki，290

YAML 配置文件，编辑，344

Memcached，287

YUI，JavaScript 库，208

mod_rewrite，37

MooTools，208

Zabel，Stephen，创建的 SSL 中间件，125

MySQL，21

233 Spring Street，纽约，纽约 10013

优惠有效至 4/10。



# 文档大纲

*   开始 Django 电子商务
*   内容
*   简介
*   01 最佳计划
*   02 创建 Django 网站
*   03 销售模型
*   04 购物车
*   05 网站结账与订单
*   06 创建用户账户
*   07 产品图片
*   08 实现产品搜索
*   09 智能交叉销售
*   10 添加 Ajax
*   11 搜索引擎优化
*   12 网络安全概述
*   13 提高性能
*   14 Django 测试
*   15 部署
*   16 Django 在 Google App Engine 上
*   索引
