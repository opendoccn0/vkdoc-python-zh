# 仅参数并返回一个字典以添加到上下文中。

TEMPLATE_CONTEXT_PROCESSORS = (

'django.core.context_processors.auth',

'django.core.context_processors.debug',

'django.core.context_processors.i18n',

'django.core.context_processors.media',

)

为了创建一个有效的上下文处理器，你只需要创建一个函数，就像一个视图一样，它接受一个 HttpRequest 对象，并返回一个包含所有你需要的信息的 Python 字典，这些信息可以用于你的模板。当你在一个视图函数的末尾返回一个模板时，你有传递 RequestContext 的选项，这是一个被美化的默认变量集，你可以在模板中使用。

在你的 utils 应用目录中创建一个名为 context_processors.py 的新文件，并将以下代码添加到其中：

from ecomstore.catalog.models import Category

from ecomstore import settings

def ecomstore(request):

return {

'active_categories': Category.objects.filter(is_active=True),

'site_name': settings.SITE_NAME,

'meta_keywords': settings.META_KEYWORDS,

'meta_description': settings.META_DESCRIPTION,

'request': request

}

现在，你只需要使这个特定的上下文处理器对你的项目可用。为了保持简单，将 TEMPLATE_CONTEXT_PROCESSORS 部分从你的 global_settings.py 文件中复制出来，并将其粘贴到你的项目 settings.py 文件中的某个位置，包括我们新的上下文处理器函数的新行：

TEMPLATE_CONTEXT_PROCESSORS = (

'django.core.context_processors.auth',

'django.core.context_processors.debug',

'django.core.context_processors.i18n',

'django.core.context_processors.media',

**'ecomstore.utils.context_processors.ecomstore',**

)

有了这个设置，你可以创建传递 RequestContext 对象的视图，它们将能够访问你在 ecomstore()上下文处理器函数中指定的所有变量。我们在这里设置了五个默认变量，这些变量将可用于我们传递默认 RequestContext 对象的任何模板，我们将在稍后当我们编写视图时看到。

现在，回顾一下我们在第二章中创建的名为 base.html 的模板。看看标题部分的三种标签。正如你所看到的，模板检查了三个变量，即 page_title、meta_keywords 和 meta_description。如果这些变量没有被我们的视图函数提供（我们很快就会看到），那么模板将回退到我们在 context_processor.py 函数中设置的这些变量。

现在，我要坦白一件事：如果你回顾一下设置变量的代码，活跃类别的列表实际上并不*属于*那里。这个列表本身将最终出现在网站的每一页的侧边栏上。理想情况下，我们进行的任何数据库调用都应该封装在这个网站的特定部分，而不是*到处*，就像我们的网站名称需要的那样。别担心……在下一章，当我们学习如何创建自定义模板标签时，我们将解决这个问题。现在，你有一个类别列表来帮助浏览网站。

编写目录视图

那么，让我们编写我们的视图函数！你可能回想起我们之前提到的字母汤：MVC。自然地，由于这代表“模型-视图-控制器”，你会认为你的 Django 视图是那个缩写中的“视图”部分。这实际上并不是真的。在 MVC 设计模式中，控制器负责处理应用程序中的逻辑。它与模型交谈，获取其实例，然后返回到视图。你的视图函数将做这件事，而不仅仅是作为 MVC 意义上的“视图”来行动。

事实上，听起来很荒谬，但你的模板实际上是你的视图层，而你的视图函数更像是控制器层。困惑了吗？是的？好消息是，这并不真的重要。你理解在理论 MVC 模式中每个部分在你的项目中如何定位并不是你构建项目的关键。



让我们开始吧。打开你的目录应用目录中的 views.py 文件，并输入以下导入语句和三个视图函数：

```python
from django.shortcuts import get_object_or_404, render_to_response
from ecomstore.catalog.models import Category, Product
from django.template import RequestContext

def index(request, template_name="catalog/index.html"):
    page_title = 'Musical Instruments and Sheet Music for Musicians'
    return render_to_response(template_name, locals(),
                              context_instance=RequestContext(request))

def show_category(request, category_slug, template_name="catalog/category.html"):
    c = get_object_or_404(Category, slug=category_slug)
    products = c.product_set.all()
    page_title = c.name
    meta_keywords = c.meta_keywords
    meta_description = c.meta_description
    return render_to_response(template_name, locals(),
                              context_instance=RequestContext(request))

def show_product(request, product_slug, template_name="catalog/product.html"):
    p = get_object_or_404(Product, slug=product_slug)
    categories = p.categories.filter(is_active=True)
    page_title = p.name
    meta_keywords = p.meta_keywords
    meta_description = p.meta_description
    return render_to_response(template_name, locals(),
                              context_instance=RequestContext(request))

这些是主页、分类页和产品页的视图。你会看到这些函数很好地使用了我们在上一节中创建的页面标题和元标签函数。正如你所知，如果我们的任何产品有空白标题或元数据，我们的项目将回退到默认值。除此之外，你所看到的内容应该是有意义的。

我们在这里还使用了另一个 Django 快捷方式：get_object_or_404。通常情况下，如果用户输入一个不存在的产品或分类 slugs 的 URL，它将在你的 Django 项目中引发一个 DoesNotExist 异常。我们更愿意传递一个信息丰富且礼貌的消息给用户，告诉他们他们尝试访问一个不存在的页面，通过返回一个 404 页面未找到。这正是 get_object_or_404 所做的。传入你的模型类名称以及用于查找特定记录的任何参数。如果它通过 slug 查找给定的分类或产品，但没有找到匹配项，它将引发一个 404 异常，我们的 Django 项目可以使用它来向最终用户展示一个光滑的“页面未找到”错误。

我们还在本章中更重地使用了我们的 render_to_response() 函数。我们传入三个参数而不是一个。第一个是通过 template_name 变量传入的每个模板的名称，我们还没有创建它，但将在下一节中编码。因为我们使用变量名作为视图函数的关键字参数，所以实际的视图代码本身并没有被模板名称（除了其包含在视图的参数列表中）所杂乱。

第二个是一个名为 locals() 的函数，当返回用户响应时是一个有用的快捷方式。作为第二个参数，你可以创建一个字典，列出你的视图函数传递给模板的所有变量，例如 page_title、c 等等。然而，这需要大量的输入，很快就会变得繁琐。locals() 函数会吸收你在函数中声明的所有变量，将它们创建成一个 Python 字典，并使它们可用于模板，而无需你明确列出所有变量。

最后一个传入的参数称为 context_instance。它接受一个 RequestContext 对象，该对象可以包含你可能想要传递给多个页面的任何变量。正如你所看到的，我们只是传递了在上一节中创建的 ecomstore() 函数创建的 RequestContext 对象。任何传递这个 RequestContext 的视图都将有一个活动分类列表、站点名称、默认元关键词和描述，以及可供其使用的请求对象变量。

创建模板文件
```



所以，现在我们只需要创建模板就能看到一些页面了。让我们快速修改一下我们的 base.html 文件，以便使用我们的上下文变量来设置 CSS 文件的路径。打开它，并将网站头部中的链接标签修改如下：

<link rel="Stylesheet" type="text/css" href="{{ MEDIA_URL }}css.css" /> 这里，你正在更新你的页面以使用你在 settings.py 文件中输入的 MEDIA_URL。现在，*那个*是从哪里来的？我们没有将其添加到我们的上下文处理器函数中，那么我们的 69

第三章 ■ 销售模型

模板是如何使用它的呢？实际上，MEDIA_URL 值是通过以下上下文处理器传递给模板的：'django.core.context_processors.media'，

因此，当你部署时，你可以轻松地更改静态内容的路径，而不会丢失到 CSS 的链接。

现在我们将创建三个新的，以对应我们的三个视图。我们感兴趣的是保持我们的应用程序可管理，特别是当它变得很大时。目前，你应该只在你的模板目录中有两三个模板文件，但随着你开始添加新的应用程序和新的模型，它们的数量可能会迅速增长。为了保持组织有序，我们将采用按所属应用程序组织模板的实践。因此，在你的模板文件夹中创建一个名为 catalog 的新目录，并在其中创建三个新的 HTML 文件：index.html、category.html 和 product.html。

index.html 将是我们最容易做的，所以首先打开该文件，并添加以下代码：

{% extends "catalog.html" %}

{% block content %}

<h1>欢迎来到现代音乐家！</h1>

{% endblock %}

正如你所看到的，我们只是扩展了上一章的 catalog.html 模板，并添加了一个非常简短的欢迎标题来问候用户。主页是网站上最重要的页面，因为它将向用户展示网站提供的一切内容，并帮助他们决定是否留下。因此，通常明智的做法是在确定网站将包含哪些内容之后，再规划主页。你可能会添加新闻文章、博客、购物车、愿望清单、用户账户等等。我们将添加其中的一些项目，并在完成网站的大部分工作后，在最后将这些内容展示给用户。现在，由于我们还没有上线，我们可以留下一个简单的欢迎信息作为未来内容的占位符。

接下来，让我们继续到分类页面。打开 category.html 并输入以下代码：

{% extends "catalog.html" %}

{% block content %}

<h1>{{ c.name }}</h1>

{{ c.description }}

<br *><br* >

{% for p in products %}

<div class="product_thumbnail">

<a href="{{ p.get_absolute_url }}">

<img src="{{ MEDIA_URL }}images*products*thumbnails/{{ p.image }}"

alt="{{ p.name }}" class="bn" />

<br />

{{ p.name }}

</a>

</div>

{% endfor %}

{% endblock %}

正如你所看到的，我们的模板开始变得有点有趣了。这个模板很清晰：我们有一些变量正在显示有关我们分类的信息，以及一个 Django 模板 {% for %} 循环，它遍历我们的产品并显示每个产品的缩略图和图片。

我们还没有设置好图片文件夹。

现在，让我们最后做分类页面。打开你的 product.html 文件并输入以下代码：

{% extends "catalog.html" %}

{% block content %}

<div class="product_image" >

<img src="{{ MEDIA_URL }}images*products*main/{{ p.image }}" alt="{{ p.name }}"

/>

</div>

<h1>{{ p.name }}</h1>

品牌: <em>{{ p.brand }}</em>

<br *><br* >

SKU: {{ p.sku }}

<br />

在分类{{ categories.count|pluralize:"y,ies" }}：

{% for c in categories %}

<a href="{{ c.get_absolute_url }}">{{ c.name }}</a>

{% if not forloop.last %}, {% endif %}

{% endfor %}

<br *><br* >

{% if p.sale_price %}

原价: <del>$ {{ p.old_price }}</del>

<br />

现价: $ {{ p.price }}

{% else %}

价格: $ {{ p.price }}



{% endif %}

<br *><br* >

[添加到购物车按钮]

<br *><br* >

<div class="cb"><br *><br* ></div>

<h3>产品描述</h3>

{{ p.description }}

{% endblock %}

这里还有一些其他的事情在进行。我们使用了一些模板变量，一些 if 块，以及其他你可能之前没有见过的东西。在产品名称下方，我们将产品所属的类别以链接的形式列出。我们通过使用 Django 模板过滤器来设置“在类别中”文本的显示外观。过滤器允许你在页面显示变量的地方格式化输出。

例如，假设你有一个由网站用户提供的变量，该变量可能包含可能导致你的网站容易受到跨站脚本攻击的恶意 JavaScript。你可以使用模板过滤器从输出中删除 HTML 标签，或者对变量的内容进行 HTML 编码。

在我们的简单示例中，我们根据产品所属的类别数量来设置“类别”一词的显示。如果类别计数只有一个，则显示“类别”一词。如果计数超过一个，则使用“categories”一词，通过使用复数化过滤器来实现：在分类{{ categories.count|pluralize:"y,ies" }}。

接下来，注意当我们遍历我们的类别并输出链接时，有一个嵌套的 if 循环，看起来像这样：

{% if not forloop.last %}, {% endif %}

语法足够简单……这几乎看起来像伪代码。这用逗号分隔你的类别链接列表，但最后一个类别不会附加逗号，因为它是在循环中的最后一个项目。

接下来，我们使用我们在产品模型中指定的自定义 sale_price()方法。如果你参考代码，此方法只有在设置了比价格字段更高的旧价格时才会返回值。所以，我们的{% if %}块只有在产品有折扣时才会评估为真。在这种情况下，将显示“之前”和“之后”的价格，并且“之前”的价格将被删除线。如果产品没有折扣，则直接显示价格字段。

在我们获得网站预览之前，我们需要添加一些简单的事情。首先，有一些新的 CSS 类，所以打开你的 css.css 文件，并添加以下样式：

a{
    color:#98AC5E;
    font-weight:bold;
    text-decoration:none;
}

a:hover{
    text-decoration:underline;
}

/* 类别页面样式 */

div.product_thumbnail{
    text-align:center;
    float:left;
    width:150px;
    height:200px;
}

/* 产品页面样式 */

div.product_image{
    float:left;
    padding:0 10px 10px 0;
}

产品图片需要在我们的网站上有一个存放的地方，我们已经在静态目录中预留了一个小角落。在你的静态文件夹中创建一个 images 文件夹。在这个文件夹内，创建一个 products 文件夹。在这里（假设你还没有迷路），为你的产品创建两个目录，分别命名为 main 和 thumbnails。如果你已经为通过管理界面添加的任何产品创建了一些产品图片，现在就放进去。确保它们的尺寸正确，因为我们的模板在模板标记中不会调整图片的大小。

类别链接列表

现在，我们将使用所有模板都有的活动类别列表作为变量，但目前尚未配置为以任何方式使用。进入你的 catalog.html 模板文件，找到你的网站侧边栏中作为类别列表占位符的文本行。删除[此处显示类别列表]并替换为以下代码行：{% include "tags/category_list.html" %}

在 tags 子目录中创建 category_list.html 文件，并添加以下简单的循环代码：

<h3>类别</h3>

{% for c in active_categories %}

<a href="{{ c.get_absolute_url }}">{{ c.name }}</a><br />

{% endfor %}

这将列出你的产品目录中的活动类别，并在你的网站侧导航栏中显示。

我们的代码审查



在这个阶段，花点时间回顾一下你项目中的目录结构和文件。如果你一直在跟进，你的项目结构应该如下所示：

ecomstore/

catalog/

__init__.py

admin.py

forms.py

models.py

tests.py

urls.py

views.py

static/

images/

products/

main/

image1.jpg

thumbnails/

image1.jpg

css.css

templates/

catalog/

category.html

index.html

product.html

tags/

category_list.html

navigation.html

第 3 章 ■ 销售模型

base.html

catalog.html

index.html

utils/

__init__.py

models.py

views.py

tests.py

context_processors.py

__init__.py

manage.py

settings.py

views.py

urls.py

现在一切设置妥当，从你的 shell 中使用 manage.py runserver 启动你的开发服务器，并导航到主页。你应该会看到你的网站加载了你在 catalog/index.html 模板中创建的“欢迎！”标题。

**注意** 你的网站目录结构可能还包含扩展名为 .pyc 的文件。当你运行代码时，Python 解释器会尝试创建你的 Python 文件的编译版本。由于 Python 是一种解释型语言，编译不是必需的；它只是优化代码速度的一种手段。

你可以看到，我们的侧导航现在显示了一个分类列表。点击一个你知道其中包含产品的分类，你应该会被带到那个分类的页面，其中包括产品列表。点击一个产品，看看该页面是否正确加载。我的产品页面看起来像图 3-5。在网站上四处浏览一下，确保一切按预期工作。

注意 URL，并确保你理解它们的结构。

![](img/index-99_1.jpg)

第 3 章 ■ 销售模型

***图 3-5.** 我的产品页面.*

你会注意到页面包含一个“添加到购物车”按钮的占位符，但目前它没有任何作用。我们将在下一章添加这个功能。

那么这一切是如何工作的呢？

让我们一步一步地分析一个请求，并回顾我们的代码是如何处理所有这些的。对网站的请求首先通过根目录中的 urls.py 文件路由，对主页、分类和产品视图的请求现在通过包含我们的 include() 函数的那一行路由：

(r'^', include('catalog.urls')),

这反过来映射到我们添加到 catalog 应用中的 urls.py 文件。该文件中的 urlpatterns 变量如下所示，完整内容如下：

urlpatterns = patterns('ecomstore.catalog.views',

(r'^$', 'index', { 'template_name':'catalog/index.html'}, 'catalog_home'),

(r'^category/(?P<category_slug>[-\w]+)/$', 'show_category', {

'template_name':'catalog/category.html'},'catalog_category'),

(r'^product/(?P<product_slug>[-\w]+)/$', 'show_product', {

'template_name':'catalog/product.html'},'catalog_product'),

)

任何进入你网站的请求都将首先通过项目根目录中的那一行，当它到达包含 include() 函数的行时，每个请求都将与之匹配。正则表达式使用 ^ 和 $ 字符在匹配字符串模式时执行两个非常特定的任务：分别匹配字符串模式的开始和结束。你的网站上的一个看起来像

(r'^contact/$', 'contact_view_function') 的正则表达式将匹配附加到你的网站域名的内部字符串。所以这个请求将正好匹配那个特定的正则表达式：

http://www.yoursite.com/contact/.

这个第一个模式只使用了 ^ 而没有相应的 $ 字符，它会匹配一切，甚至是一个空的请求到 http://www.yoursite.com/。所以，每个请求都会继续到你的网站 catalog 应用文件夹中的 urls.py 文件。当你到达正则表达式 (r'^$') 时，这是匹配你的主页 URL 的 URL 条目。因为现在你有 $ 字符确定字符串的结束位置，它只会匹配在 http://www.yoursite.com/ 之后为空的 URL。在这之后主页匹配，然后我们传递给它主页视图函数的名称：'index'。




这里有一点神秘。我们的网站是如何知道 index()函数所在的位置的？

答案就在我们的目录 urls.py 文件的第一行。虽然在我们根文件中这是一个空字符串，但在这里我们指定了'ecomstore.catalog.views'。实际上，这表示“在应用中，我们将为每个指定的 URL 视图函数添加这个位置的前缀。”这意味着这三个视图都位于这个文件中，我们不需要每次都输入完整的路径，只需在 patterns()函数的开始处输入一次即可。

对于类别正则表达式，需要更仔细地检查。当然，其中仍然有^和$字符，但它们之间有很多内容：

(r'^category/(?P<category_slug>[-\w]+)/$',

'show_category', {

'template_name':'catalog/category.html'},'catalog_category'),

使用以“?P”开头的括号的语法是使用命名参数的语法。这告诉你的应用程序，在这个 URL 的部分，你期望接收到一些文本，它应该是一个类别 slug。你用尖括号（< >）表示参数的名称，然后是一个正则表达式，它应该告诉你的模式你的命名参数可能包含的内容。在这种情况下，[-\w]+匹配任意数量的字母、数字或连字符……正好是 slug 字段可能包含的字符。

所以，导航到以下 URL：

*category*my-category-name/

等同于手动调用你的视图函数，如下所示：

show_category(request, category_slug=”my-category-name”, 

template_name=”catalog/category.html”)

在 URL 条目中传递了视图函数的名称（show_category）之后，这里还有两个我们之前没有见过的参数。第一个是一个字典，我们将其传递进去，它可以包含任何你想要传递给特定视图的视图函数参数。我们传递了计划返回给视图函数的模板名称，而不是在 render_to_response()函数中硬编码它。

最后一个参数有点奇怪：'catalog_category'。这是怎么回事？回到你的类别模型类定义中，找到 get_absolute_url()函数：

@models.permalink

def get_absolute_url(self):

return ('catalog_category', (), { 'category_slug': self.slug })

正如你所看到的，这里的第一个参数与我们在 URL 定义中看到的最后一个神秘的参数相匹配。这是将 get_absolute_url()函数映射到你的 urls.py 文件，这样每次调用它时，它都会查找类别在 urls.py 文件中的位置。因此，如果你想更改类别所在 URL 的格式，你只需更新你的 urls.py 文件，你的项目就会自动处理更新网站上所有的超链接（当然，前提是你使用了 get_absolute_url()方法）。

产品 URL 条目与类别条目几乎相同。只是为了让你理解内部管道的工作原理以及 get_absolute_url()是如何确定其链接结构的。

文件未找到和自定义 404

在上一章中，我们简要介绍了当你的项目遇到错误时使用的模板文件。你已经为你的项目配备了当找不到类别时返回 404 的功能，虽然 Django 默认的 404.html 模板可以很好地工作，但让我们设置一个自定义模板，以便我们的“未找到”页面在外观上与网站的其他部分保持一致。在你的项目根目录中创建一个名为 views.py 的文件，并将以下 404 函数定义输入其中：from django.shortcuts import render_to_response

from django.template import RequestContext

def file_not_found_404(request):

page_title = 'Page Not Found'

return render_to_response('404.html', locals(), 

context_instance=RequestContext(request))

现在，在你的模板目录中创建一个名为 404.html 的文件，并将以下代码放入其中：

{% extends "catalog.html" %}

{% block content %}

The page or resource you requested was not found.

We apologize for the inconvenience.

Please go back and check to make sure you typed in the URL correctly.

{% endblock %}

接下来，打开你项目根目录中的 urls.py 文件，在 urlpatterns 变量*下方*放置以下代码行：handler404 = 'ecomstore.views.file_not_found_404'

现在，当你的网站遇到 404 时，它将返回你刚刚创建的模板。请注意，除非你将 settings.py 文件中的 DEBUG 变量从 True 更改为 False，否则这个模板对你或你的网站用户都是不可见的。你的项目假设在开发期间，你的项目将在调试模式下运行，并且在开发期间你将想要阅读 404 错误会给出的那些花哨且详尽的错误消息。

虽然一开始你可能觉得这很不自然，但你会很快进入一个快速流程，在这个流程中，你将创建 URL，创建视图，然后创建模板。一旦你养成了习惯，使用 Django 创建页面将会很快。

总结

经过所有这些愉快的编码工作，我们现在有一个小的电子商务目录。我们讨论了模型创建的基础，设置模型之间的关系，并学习了数据库设计的非常基础的知识。我们创建了产品和类别模型，为每个模型设置了管理界面，添加了一些每个模型，并设置了视图、模板和 URL，以便用户可以浏览我们的产品。在这个过程中，我们学习了如何设置 URL，将参数传递给视图函数，以及 Django 模板在创建用户界面时提供的巨大灵活性。

在下一章中，我们将设置自己的自定义购物车，以便用户可以开始聚集我们的产品，最终进行结账。

**第 4 章**

■ ■ ■



## **购物车**

任何做过网上或线下购物的人都会理解购物车的概念。它允许顾客浏览你的产品，从你的目录中聚集一些产品，然后，一旦他们得到了他们想要购买的所有东西，就可以带着购物车中的所有商品进行结账。

在本章中，我们将创建一个购物车，用户可以将其目录中的产品添加到购物车中。我们将创建购物车页面，用户可以查看他们的选择，调整任何购买数量，或删除任何商品，然后再开始结账过程。

在这个过程中，我们将更深入地了解 Django 模板系统，以及您如何通过自己的自定义模板过滤器和模板标签来扩展 Django 的模板系统。

购物车需求

在我们编写购物车模型和创建模板之前，让我们快速编写一个规范，概述我们的购物车需求的基本内容，并简要谈谈会话的目的。

我将快速编写一份文档，作为我们购物车所需功能概述。请随意编写自己的文档，并记住，由于许多不同的原因，您的文档可能最终会与我的大不相同。我唯一要给你的一些建议是，将您的购物车称为“购物车”。虽然您可能认为提出一个适合您网站特定主题的不同隐喻是个好主意，但我强烈建议您不要这样做。

我记得在一个卖工具和园艺设备的电商网站上购物，他们把购物车称为“手推车”。当然，这很可爱，但大多数网络购物者都熟悉购物车隐喻。当他们购物完毕并准备结账时，他们会扫描您的网站以找到购物车，以便完成他们的购买，但如果他们看到的是“手推车”，总有可能让其中一些人对此感到困惑。五金店不会给你一个手推车来购物，那么我们为什么还要在网上商店中发挥创意呢？

如果您想摆脱常规名称并选择一个稍微有点古色古香的名字，我相信“篮子”是“购物车”的第二个选择。

无论如何，这里是我对购物车需求的快速概述。就像第一章一样，我的功能规范不受任何组织正式程序或官僚程序的约束，所以它可能听起来像是不成体系的胡言乱语。然而，为了自卫，我想指出，我的规范是非常*易于阅读的胡言乱语*：

“购物车链接必须出现在每个页面上。此链接应包含关于购物车中有多少商品的快速总结，也许是一个小型的购物车图标？这需要在每个页面上，这样无论用户在哪个页面上，他们都能快速而无需任何困惑地找到结账的方法。一旦他们点击购物车链接，他们应该被带到购物车页面，在那里他们可以查看他们的商品并编辑数量或删除单个商品。只有当购物车不为空时，才应出现结账链接。重要提示：用户，即使是未注册或未登录的匿名用户，也应该能够将商品添加到他们的购物车中。”

非常简单直接。如果您的规范比这更复杂，您可能需要将其分解成几个部分。

正如我在上一章中提到的，从数据开始，设置模型的架构和关系，然后从这个基础上开发其余的网站通常是您最好的选择。在我们跳入模型之前，关于网站如何跟踪匿名访客的快速理论是必要的。

会话简介

您知道什么是会话以及为什么网络开发者使用它们吗？您知道吗？好吧，您已经摆脱了困境，请随意跳到下一节，您应该不会遇到任何问题理解正在发生的事情。其他人将不得不阅读以下故事。

我住在加利福尼亚州，这里是世界上剩余的 98%的仍在使用的 1970 年代花饰大众 VW 面包车的家园。让我们想象一下，有一天，一辆面包车的司机在高速公路上挡住了我，我对此感到非常气愤。我决定给州长写封信，让他知道我认为他应该禁止 VW 面包车在加利福尼亚州的公路和高速公路上行驶，如果只是为了让我感到无聊并抱怨，这也是一个原因。

因此，我给阿诺德·施瓦辛格州长（是的，我不得不查找如何拼写这个名字）写了一封信，告诉他那些讨厌的 VW 面包车多么让我烦恼，并给他一些我的想法。我在信封上写上他的地址，然后把信扔进邮箱，然后坐在我的手上一边耐心地等待他的回复。

一周后，施瓦辛格先生的回信出现在我的邮箱里，我急切地打开它。

不，他回信说，他不会禁止 1970 年代的 VW 面包车，这是他听过的最愚蠢的事情。他还恳求我找一份工作，这样我就不会担心路上是什么类型的汽车了。

现在，我可能对他们的回复有点不高兴，并想告诉他我对这件事的看法。但请注意，我唯一能做的就是给他再写一封信。这时，通信线路已经结束。通信已经完成。我已经向他发送了一个请求，他已经回复了，现在我的整个消除 VW 面包车的计划几乎已经失败。我唯一能尝试重新启动整个流程的方法是从头开始，再写一封信。

然而，让我们想象一下，阿诺德·S 每天都会收到大量的信件，他会给每一封信都写一封私人回复。在回复每一封信后，他会立即扔掉原始信件，并忘记发送给他的人的名字。他只是不费心保留任何信息。这就是互联网的工作方式。整个系统都是基于客户端和服务器之间的请求-响应系统，有点像我给阿诺德写 VW 故事。当你输入 http://www.google.com/到你的浏览器地址栏并按 Enter 键时，你正在向 Google（作为服务器）发送一个请求（作为客户端），Google 将接收你的请求，然后给你一个响应。

想想看，就像把一个橡皮弹球扔到墙上：球不会静止，直到它回到你的手中。

这不应该太令人震惊，因为这就是上一章中你的视图函数所做的事情。它们接受一个名为“请求”的参数，然后返回一个“响应”。在响应之后，不再有任何开放的通信线路。这是为了节省服务器连接。Web 服务器通常对其可以打开的并发连接数有限制。如果每个网站访客都从 Web 服务器获得自己的专用连接，服务器的性能就不会很好。此外，只打开足够长的时间来传输信息，然后尽快关闭连接，可以节省带宽，这是互联网上昂贵且非常有限的资源。

与您在 Windows 上安装并使用的常规桌面程序（如 Excel）进行对比。当您使用安装在您本地机器上的东西时，并且不在浏览器中运行它时，您和程序之间存在直接的通信线路。您将数据输入几个单元格，程序就会立即接受它。这就像我给阿诺德打电话并直接和他说话一样（假设他没有立即挂断我的电话）。

万维网没有这些开放的线路，而必须依赖于请求-响应的通信方式。如果您想听起来像一个非常技术性和知识渊博的人，您可以将互联网上的这个原则称为*HTTP 的无状态性*。大量无名的请求涌入，服务器对它们进行回复，但服务器没有一种方法来聚合来自一台特定机器的所有请求。

回到阿诺德在加利福尼亚州的宝座上。为了竞选连任，他决定开始建立一个档案系统。他根据发送信件的人的名字和地址将收到的信件归档，而不是随意扔掉它们。这样，对于每一封信，他都可以检查写信的人是否曾经给他写过信。这使得他能够针对特定的人定制他的回复。

所以当我在下个月给他写信，告诉他我多么讨厌棕榈树，以及我认为我们应该在加利福尼亚州消除所有的棕榈树时，他可以回信给我说：“你好，吉姆，不，我们不会这样做。这比您上个月提到的消除所有 VW 面包车的想法还要愚蠢。请重新考虑您关于寻求有偿工作的建议。真诚地，阿诺德。”你看？通过这个回复，他不仅针对我发送的信，还针对之前的那封信进行了回复。这个回复感觉更个人化，就像他真的在听我说，我真的有一种印象，他*在乎*。

您希望您的客户认为，并知道，您在乎。网络开发者已经使用了一种技术来识别和跟踪来自网络浏览者的所有匿名请求，这种技术已经使用了很长时间，那就是*cookie*。cookie 是一个小的文本文件，您可以通过用户的浏览器将其写入每个用户的计算机，其中包含一些您可以用来在计算机上唯一识别该用户的信息。我们可以使用这个来为我们的网站量身定制用户体验的所有 sorts。

这种方法的美妙之处在于，它允许未注册或未登录的顾客仍然在我们的网站上购物，将商品添加到他们的购物车中，以便最终结账。这是最好的方法，因为您希望尽可能让您的用户感到方便，尤其是新用户。如果您在用户甚至开始在网上购物之前就让他们注册，您可能会惹恼他们，他们可能会离开。仅仅因为先注册再购物的方法对 Costco 有效，并不意味着它对您的网站也是一个好主意。

我们将使用此 cookie 信息来帮助跟踪购物车数据。当用户第一次将商品添加到他们的购物车时，我们将创建一个长而疯狂的随机字符字符串，该字符串将唯一标识他们的购物车及其中的商品，并将其写入他们的浏览器中的 cookie。然后我们将存储这个长字符串以及相关的购物车商品在模型中。每当他们与他们的购物车互动或向其中添加其他商品时，我们将引用此标识符以从数据库中检索相应的购物车商品。

这里有一个重要的区别需要指出，关于我们如何使用会话信息。

互联网上到处都是使用 Django 会话框架的示例，虽然这些示例在程序上正确，但它们是架构上的噩梦，如果实施，将根本无法扩展。

假设您想限制网站上的产品评论为每位客户每件产品一次，您决定使用 Django 会话框架来跟踪用户已经评论过的产品，以防止他们为任何给定产品发布多条评论。现在，您*不*想为用户评论的每个产品写一个 cookie 并跟踪它们。您应该写入每个用户浏览器的 cookie 的数量是有限的，实际上，它可能在 30 到 50 个 cookie 之间。（事实上，您实际使用的 cookie 数量可能比这要少得多。）由于用户可能会写几百条产品评论（理论上），在用户的机器上填充几百个相应的 cookie 是糟糕的架构。

诚然，这是一个糟糕的例子，因为您更有可能使用电子邮件或用户账户来跟踪用户的评论。我的唯一观点是，会话是 Django 武器库中的工具之一，它们可以用来跟踪匿名用户，您当然不希望开始将大量详细的信息存储在其中。那是您的数据库的作用。

购物车模型

让我们继续本章，快速回顾一下设置模型，就像我们在上一章中做的那样。在我们开始之前，我想提醒您，如果您想节省一些键盘上的里程，可以从 Apress 网站下载本章的源代码。

首先，我们将在我们的项目中创建一个新的应用程序来存放所有购物车信息。我将我的应用程序命名为 cart。

从您的项目根目录开始，运行以下命令：

$ python manage.py startapp cart

这将创建一个包含默认 Django 应用程序文件的目录，这与第三章一样，我不会在这里再次列出列表。

首先，让我们谈谈我们需要为购物车模型做什么。您需要存储哪些数据？事实证明，这需要比产品数据更多的思考，而且我再次欢迎您绘制出您想象中的购物车应该是什么样子的草图，并从这里开始。这里有一个提示：不要在购物车模型中存储与产品直接相关的信息（如价格）或任何需要*计算*的信息（如扩展价格）。

对于我简单的购物车模型，我想出了四个需要存储在用户购物车中的每个商品中的东西：

1. 我们唯一的购物车 ID 值

2. 产品 ID

3. 产品添加到购物车的日期

4. 购物车中的数量

这很简单。极其简单。它如此直接，以至于我们只需要一个模型来存储这些信息。打开您新购物车应用程序中的 models.py 文件，并添加以下代码以添加您的购物车商品类：

from django.db import models

from ecomstore.catalog.models import Product

class CartItem(models.Model):

cart_id = models.CharField(max_length=50)

date_added = models.DateTimeField(auto_now_add=True)

quantity = models.IntegerField(default=1)

product = models.ForeignKey('catalog.Product', unique=False)

class Meta:

db_table = 'cart_items'

ordering = ['date_added']

def total(self):

return self.quantity * self.product.price

def name(self):

return self.product.name

def price(self):

return self.product.price

def get_absolute_url(self):

return self.product.get_absolute_url()

def augment_quantity(self, quantity):

self.quantity = self.quantity + int(quantity)

self.save()

如您所见，CartItem 类及其相关方法从相关的 Product 模型中借鉴了很多。当我们调用名称、价格和购物车商品的链接时，我们实际上是在调用我们在模型中设置为外键的相关产品上的那些项。购物车页面上的项目将是可链接的，但项目将链接到产品页面，因为它们没有自己的专用模板。还有一个名为 total()的方法，它返回扩展价格，该价格是根据产品的价格和购物车商品的数量计算得出的。

现在我们已经添加了一个新的模型，我们需要确保将新应用程序添加到我们的 settings.py 文件中，并运行 manage.py syncdb 以创建数据库表。打开您的 settings.py 文件，并在 INSTALLED_APPS 部分添加以下行：

'ecomstore.cart',

然后，在您的系统外壳中，在您的项目中运行以下命令：

$ python manage.py syncdb

CartItem 模型类的数据库表现在应该已创建并准备好开始存储购物车商品。

让我们退一步：为什么我们只使用一个模型而不是两个？在一个包含多个商品的购物车中，我们将要在多个地方存储该用户的购物车 ID。在一个正确规范化的数据库中，您试图尽可能减少冗余，因为您想确保当需要更改数据时，您只需记住在其中一个地方更改它。考虑到这一点，给购物车 ID 自己的表并与其包含的项目建立一对一关系更有意义。

我选择将购物车数据合并到一个表中，并可能跨多个记录存储冗余的购物车 ID，原因有两个。首先，购物车 ID 将是一个来自会话 cookie 的大块字符数据，它不会改变。唯一可能发生的事情是客户清除他们的 cookie，或更换计算机或浏览器，在这种情况下，我们将为他们分配一个新的购物车 ID。

但更重要的是，当您将模型信息拉入您的视图以显示给用户时，两个包含购物车信息的单独表将做两件事之一。它要么要求您对购物车 ID 进行查询，然后对购物车中的相关项目进行第二次查询，在这种情况下，您已经执行了一个额外的查询，要么您必须对两个表进行*连接*，以便一次性获取所需的信息。查询很昂贵，并且对多个表进行查询以从多个表查询数据也很昂贵。1 然而，在我们的情况下，第二个表不包含任何其他信息，除了购物车 ID。

最后一个方法，augment_quantity()，将由我们的网站使用，以防有人将商品添加到他们的购物车中，并且由于某种奇怪的原因，他们找到了回到该产品页面的方法，并将完全相同的商品再次添加到他们的购物车中。我们不会再次添加它，而是调整数量。

1 在数据库表上正确使用索引的情况下，连接可能比具有多个列的表便宜。请参阅第 13 章了解更多关于索引的信息。

Django 会话概述

那么 Django 的 cookie 会持续多久？一旦您识别了一个用户，并且他们开始将商品添加到他们的购物车中，这个购物车在他们的浏览器中会持续多久？我能给出的最好答案是直接指向答案所在的地方：Django 全局配置文件。我们在上一章中看到了这个文件。它被称为 global_settings.py，它位于您的开发机器上的 Django 安装文件夹中。

打开此文件并导航到由许多井号（#）符号包围的标签为 SESSIONS 的部分。您应该看到大约 10 个与 cookie 相关的配置设置，它们具有自我描述的名称和注释，应该有助于您了解每个设置的目的。如果您不想自己打开文件，以下是最重要的几个：




