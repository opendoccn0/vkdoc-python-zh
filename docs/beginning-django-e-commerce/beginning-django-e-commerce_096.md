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

最后一个函数，get_recently_viewed()，有几个用途。首先，我们将在主页上列出这些产品。如果客户在我们的网站上浏览了一些产品，然后离开一段时间，又回来，我们希望能够唤起他们的记忆，并提醒他们确切地看了什么。注意，当我们查询结果时，我们按日期降序排序，所以最近查看的产品将首先出现。我们还用它来排除基于搜索推荐的产品，这样我们就不会最终重复推荐。

第一个函数将从产品视图内部调用，以记录客户查看的每个产品。我们首先检查客户是否已经查看过该特定产品，如果他们已经查看过，我们就通过在视图上调用 save()来更新与产品视图相关联的日期。这使排序能够首先检索最近查看的项目。如果用户尚未查看该产品，我们将创建并保存一个新的 ProductView 模型实例。

recommended_from_views()函数是这些函数中的佼佼者。我们从最近查看的产品开始，并从这些产品中获取与这些产品相关联的 ProductViews 列表。在解析出这些查看的跟踪 ID 列表后，我们获取与这些跟踪 ID 相关联的所有产品（不仅仅是与当前客户相关联的产品）。从这些产品中，我们获取与这些产品相关的所有 ProductViews，*排除*了我们刚刚获取的“最近查看”列表中的产品。最后，我们检索与这个产品视图列表相关联的产品列表的唯一列表。

最后一件你需要做的事情是将对 log_product_view()函数的调用添加到你的 show_product()视图函数中：

from ecomstore.stats import stats

stats.log_product_view(request, p) # 添加到产品视图

注意，如果你打算在所有地方开始记录页面视图，你不想在视图函数中放置日志代码。相反，你想要使用 Django 中间件类来处理这个问题，以保持视图的整洁。然而，对于这个简单的示例，我们可以轻松地将这个调用留在我们的视图中。

构建主页

现在，我们可以在主页上向客户展示四个不同的产品列表：特色产品、最近查看的产品、基于产品页面查看推荐的产品和基于搜索词推荐的产品。目前，每个都是设计为单行缩略图，每个都有标题。由于这些都将非常相似，让我们创建一个自定义包含标签来显示这些内容。

在你的 catalog_tags.py 文件中，添加以下函数作为包含标签：

@register.inclusion_tag("tags/product_list.html")

def product_list(products, header_text):

return { 'products': products,

'header_text': header_text }

这个标签接受一个产品列表和一些标题文本。我们将用它做什么？创建相关的 product_list.html 模板文件，并添加以下代码：

{% for p in products %}

{% if forloop.first %}

<h3>{{ header_text }}</h3>

{% endif %}

{% include 'tags/product_thumbnail.html' %}

{% if forloop.last %}

<div class="cb">&nbsp;</div>

{% endif %}

{% endfor %}

这个模板遍历我们传递给模板的产品列表，为每个产品创建一个缩略图。我们还在{% for %}模板标签循环中利用了两个可用的变量：forloop.first 和 forloop.last。在第一次循环中，我们添加一个带有我们传递给模板的文本的标题。在最后一次循环中，我们添加一个具有 clear:both;属性的 div 元素。这是出于样式原因：我们的产品缩略图具有 float:left;属性。我们添加了清除 div 以确保任何附近的内容都不会围绕缩略图包裹，而是出现在它们下方。

现在，我们只需要在主页视图函数中加载我们新 stats 应用中的所有数据。首先，由于我们可能希望从主页以外的其他地方检索特色产品列表，我们将创建一个新的 Manager 类来为我们处理这个问题。在 models.py 模块中 Product 类模型上方添加以下类定义：

class FeaturedProductManager(models.Manager):

def all(self):

return super(FeaturedProductManager, self).all().filter(is_active=True).filter(is_featured=True)

然后在 Product 类内部的 objects 和 active managers 下方添加以下行：

featured = FeaturedProductManager()

有了这个，我们现在可以转向在视图函数中加载数据。打开 catalog 应用中的 views.py，并添加以下新行代码：

**from ecomstore.stats import stats**



## **从 ecomstore.settings 导入 PRODUCTS_PER_ROW**

def index(request, template_name="catalog/index.html"):

**search_recs = stats.recommended_from_search(request)**

**featured = Product.featured.all()[0:PRODUCTS_PER_ROW]**

**recently_viewed = stats.get_recently_viewed(request)**

**view_recs = stats.recommended_from_views(request)**

…等等…

现在我们已经费尽心思创建了 product_list.html 包含标签，我们可以通过在主页模板中添加四行代码来构建我们的主页（好吧，如果你把顶部的 {% load %} 指令也算进去，那就是五行）：

{% extends "catalog.html" %}

**{% load catalog_tags %}**

{% block content %}

<h1>欢迎来到现代音乐家！</h1>

**{% product_list recently_viewed '您最近查看的' %}**

**{% product_list view_recs '类似产品' %}**

**{% product_list featured '特色产品' %}**

**{% product_list search_recs '为您推荐' %}**

{% endblock %}

现在，您可以启动网站并查看您对所看到的内容的看法。首先，清除浏览器中的 cookies 和缓存，以便您以首次匿名用户的方式访问网站。在这个阶段，您应该只能看到“特色产品”列表，因为网站还没有关于您的其他数据。尝试点击其中一个产品，然后，使用导航而不是浏览器的后退按钮，点击返回主页。您应该看到“最近查看”列表显示了您刚刚查看的产品。

第 9 章 ■ 智能交叉销售

在网站上四处点击并运行一些搜索。看看这些事情中的每一件是如何影响您在主页上看到的产品。完成这些后，再次清除浏览器中的 cookies 和缓存，并尝试以匿名用户身份返回网站。现在，网站已经有一些关于“另一个”客户（您，刚才的一瞬间）的数据，您第二次看到的结果应该略有不同，并且希望更有趣。

摘要

本章简要介绍了基于您从客户收集的数据进行产品推荐的过程，这个过程相当复杂。虽然本章中的例子相对简单，但识别数据中的模式并从中创建交叉销售实际上是一个非常严肃的工程问题。随着您为生成推荐引擎创建越来越复杂的算法，您的产品数据集可能会增长，您为获取交叉销售所做的处理可能会成为性能瓶颈。确实，这类事物的可扩展和准确算法是像亚马逊这样高度成功的网站的内容。

在将它们部署到生产之前，应该使用代表性数据集对本章中的示例进行性能测试。虽然它们是一个有趣的智力示例，但我们本章中进行的所有查询和连接都会产生相当大的开销，这对于拥有数百种产品和数千条订单历史记录的繁忙网站是无法处理的。然而，对于拥有数百种产品和少量页面浏览量的较小网站，这些示例应该可以正常工作。我们将在第 13 章中查看如何提高它们的速度，当时我们将讨论为性能而扩展网站。

如果您真的对深入探索机器智能的世界感兴趣，我强烈推荐您阅读 Toby Segaran 的《编程集体智能》（O’Reilly，2007）。这是一本关于主题的极好概述，使一些非常困难的概念对没有数学学位的人来说变得非常容易理解。作为额外的奖励，所有的代码示例都是用 Python 编写的！

在下一章中，我们将把我们的网站带入新网络时代的领域，并添加一些带有 Ajax 功能的炫酷效果。（试着想象 Rod Sterling 用他那令人毛骨悚然的声音读这句话，它实际上听起来很有趣）。如果你敢，请继续阅读。

**第 10 章**

■ ■ ■



## **添加 Ajax**

我想，在大多数编程语言还没有包括垃圾回收功能的年代，早在 20 世纪 80 年代，当人们使用 C 和 Pascal 编程时，编程是一项更加存在主义的职业。人们编写计算机应用程序，这些应用程序从未打算公开，他们只在小范围内运行程序，这些程序从未打算在连接到像互联网这样的大型开放网络上运行。当时，人们花在代码上用于数据处理和使程序*运行*的时间，比花在用户界面上的时间要多得多。

显然，从那时起，许多事情都发生了变化。大量的软件开发已经从地下室搬到了网络上。正因为如此，现在很多精力都投入到面向公众的用户界面中，任何拥有计算机和网络连接的人都可以访问。这意味着，对于开发者来说，开发工作现在变得更加有趣，因为我们能够更快地从我们的编码工作中获得视觉反馈，比当人们用 C 语言编写计算机程序时要快得多。

通过互联网增加的互动性很大一部分可以归因于一种名为 Ajax 技术的流行。开发者使用 Ajax 使他们的网页更加动态，更能响应用户在网站上的操作。别担心，这与 20 世纪 90 年代末出现在网页上的那些 Flash 简介无关。它要好得多。有了 Ajax，我们可以在网站上添加动态功能，捕捉用户的输入，然后在不重新加载整个页面的情况下更新当前页面。

而且，我们所做的工作可以由任何拥有计算机和互联网连接的人查看。现在是成为一名网络开发者的大好时机。

在本章中，我们将使用 Ajax 向我们的网站添加两个小功能。我们将简要讨论 Ajax，它能为我们做什么，以及它是如何工作的。我们将探讨如何使用 jQuery JavaScript 库来处理大部分 Ajax 细节。然后，利用这些新概念，我们将设置一种方式，让注册客户可以在网站上撰写产品评论，并设置标签功能，以便用户可以用关键词标记产品。

Ajax 的优缺点

“Ajax”代表异步 JavaScript 和 XML，这是最初实现中主要使用的两种技术之一。然而，“Ajax”这个术语本身已经超越了仅仅是将 JavaScript 与 XML 结合使用。Ajax 代表了一种与典型网页完全不同的从服务器请求数据的方式。而典型的请求是请求整个 HTML 页面，Ajax 请求通常返回更少的数据，然后使用文档对象模型（DOM）将这些数据注入到当前页面。

这种做法的主要优点是能够以极大的带宽处理数据和请求。当你向任何给定的网站请求某个页面时，浏览器会下载并渲染 HTML。然后，浏览器会向服务器发出一系列后续请求，以获取该页面上所有的额外组件，例如样式表、JavaScript 文件和任何图像。所有这些后续的 HTTP 请求（对于图片和其他静态文件）可以构成页面整体加载时间的大部分，尽管在高速互联网连接的时代，这一点很容易被忽视，似乎 HTML 页面上的所有内容都是一次性下载的。

另一方面，Ajax 请求是由页面内的事件触发的，并且能够在不产生所有这些额外页面开销的情况下，向服务器发送和检索数据。记住，HTTP 是无状态的，所以每个 HTTP 请求都是独立的。

想象一下，你是一名上门推销员，推销一种新型的吸尘器，你把它系在你家猫的背上，让猫帮你打扫房子。你敲开某人的门，如果住在那里的人不想买猫吸尘器（嘿，那是*他们的*损失），他们会在你说话时关上门。你被切断了。你唯一能再次进入的方法是再次敲门。

让我们将这个类比转移到网络环境中：你只需要刷新页面，新的、更新的页面就会发回给你。然而，如果你只想更新页面的一个小部分，重新加载整个页面及其所有内容可能就是过度杀鸡了。

例如，假设你想允许用户通过在页面上某个地方点击“重新加载”按钮来重新加载消息板页面上发布的消息列表。使用 Ajax，可以加载新的内容并更新页面，而无需重新加载整个页面。

所有这些操作都是使用 JavaScript 完成的，它可以向服务器发出请求，解析它检索到的数据，然后更新页面上的新内容。这样，你就可以节省页面刷新的开销。

Ajax 的主要问题是它仍然依赖于网站用户在浏览器中启用了 JavaScript。这根本无法保证这种情况总是成立。使用你网站的一些人可能已经关闭了 JavaScript。当你编写电子商务网站时，通常有两个因素应该阻止你疯狂地将 Ajax 添加到每个地方：

•
只有通过 JavaScript 才能访问的内容，如 DHTML 导航菜单，无法被搜索引擎抓取。如果你使用大量只有通过 Ajax 事件才能访问的内容，那么这些内容对蜘蛛来说是不可见的。

•
网站的关键部分，如结账流程，不能完全依赖于 JavaScript。你绝对不希望阻止某人从你的网站上购买东西。

我真的不能给你一个明确的建议，告诉你应该在网站上何时使用 Ajax 功能，何时不应该使用。然而，我会提供一个既符合商业逻辑，又能帮助你节省无数开发时间的指导方针：

•
为你的客户编写代码，而不是为你的同事开发者编写代码。

所有这些 Ajax 和动态的东西确实很酷。我记得第一次使用 Google Maps，它真是太棒了。然而，你不应该让自己忙于那些主要为了给网站增添活力而不为你的客户提供任何价值的事情。尽管 Ajax 有它的奇妙之处，但它确实引发了一系列新的安全问题，你需要考虑，比如跨站脚本攻击（我将在第 12 章中介绍这些）。它也可能使你的网站内容对那些在浏览器中禁用了 JavaScript 的人不那么容易访问。

正如我一直所说的，你应该编写一个最好服务于你客户的应用程序，这可能包括一些 Ajax 功能。然而，默认情况下，这并不一定是一个好主意。

想象一下，你有一种冲动要编写一系列结账页面，这些页面会随着用户从一页跳到另一页而*滑动*；是的，这很酷，但你的客户甚至会不会注意到它？他们关心吗？额外的功能*干扰*了任何试图结账的人吗？这完全取决于你的受众和他们的期望。到目前为止，在这本书中，我没有使用 Ajax 来处理其他事情，比如结账流程或购物车，仅仅是因为不使用 Ajax 处理任何关键任务对你最有利，而且 Ajax 和可访问性，在我写这本书的时候，有点像油和水一样，它们不相容。

它们混合得不好。

另一方面，也许在我们一直在创建的 Modern Musician 网站上工作*没有*任何 Ajax 效果，让你渴望一些更美好的日子。你渴望一些更快乐的开发时光。



flair. You want out of the basement. I understand, and I agree. Let’s add some Ajax to a couple of areas to our site that shouldn’t make or break it.

How Ajax Works

The way Ajax works is very simple in concept. JavaScript works client-side, allowing the developer to

embed little blocks of code that execute in the user’s browser, instead of server-side, where most of the processing occurs. Traditionally, JavaScript was used to create simple mouseover effects, or to check the validity of form data before it was submitted to the server for processing. The JavaScript was hooked up to HTML elements by using an attribute on the element with a value of the name of the function.

As one example, here is some JavaScript and HTML code that pops up a JavaScript alert box as soon

as the mouse cursor hovers over the anchor tag on the page. While this doesn’t really do anything useful, it demonstrates JavaScript in action: <html>

<head>

<script>

function alertBox(){

alert(‘Hi!’); }

</script>

</head>

<body>

<a href=”” onmouseover=”alertBox();” >

Hover Over Me

</a>

</body>

</html>

The really interesting thing about JavaScript is that it also has the ability to manipulate the elements on the page. The structure of an HTML page, the sum of all its elements and attributes, is known as the Document Object Model (DOM). You can use JavaScript to access the contents of an element based on its

class or id attributes, add or remove elements from a page, and even inject new content into elements.

As great as this sounds, the potential of this functionality wasn’t fully realized until a few years ago, when developers started to realize that JavaScript could initiate its own HTTP requests using the XMLHttpRequest object, an API of the DOM that is now implemented by every major browser. (IE 6

implements it slightly differently, but we’ll work around that.) This means that, entirely using JavaScript, developers could fetch new data from the server and update the current page without the user needing to refresh the page.

As one potential example of this, take the product page form that we created in Chapter 4, which

allows customers to enter a quantity and add an item to their shopping cart. After the customer clicks

the “Add To Cart” button, a POST request is initiated back to the product page view, which processes

the request, reloading the product page if there are any errors and redirecting the user to the cart page if the operation was successful. Instead of this, we could have simply initiated the Add To Cart request using JavaScript.

First, we’d get the quantity by traversing the DOM of the product page and getting the value of the

input box. Then, we send the request to add the item to the user’s shopping cart by creating a new

XMLHttpRequest. Finally, if the operation was successful, we would then update the cart box at the top

of the page, augmenting the number of items in the cart, and possibly displaying a quick message to the

user letting them know that their cart has been updated. All of this could be done without having to refresh the current page, or redirect the user to a different page.

The reason that we didn’t do this is because after the user has made the decision to add the current

product to the shopping cart, it’s only logical that we send them to the shopping cart. While this

particular point is debatable, it makes sense that a customer will click the “Add To Cart” button only

*after* they’ve finished with the current page, want to add it to the cart, and move on in the process, either by looking for other items or by checking out.

Even though we didn’t do this earlier, rest assured that by the end of this chapter, you’ll understand

how to implement this functionality on your site.

jQuery for Ajax

Unlike other web frameworks, such as Ruby on Rails, Ajax functionality is not built directly into the

Django web framework. For this reason, we have to fall back on creating our own Ajax requests. Creating



从 JavaScript 内部发起一个新的 Ajax 请求，从头开始，可能有点棘手。

我们将使用 jQuery 库来开发我们网站的 JavaScript 和 Ajax 功能。目前市面上有几个主要的 JavaScript 库，其中包括 Dojo、1 Prototype、2 script.aculo.us、3 MooTools、4 和 YUI。5 虽然所有这些都是不错的选择，但我选择使用 jQuery 主要是因为 Django 社区和 jQuery 社区之间有很大的重叠。

你并不一定要使用 jQuery；如果你有其他框架更吸引你，并且你知道如何让它为你工作，那么就使用那个框架。

使用库来实现 Ajax 有一个很大的优势，那就是与你自己编写的 JavaScript 相比：跨浏览器兼容性问题被框架的实现抽象化了，这让你可以专注于实现当前的 Ajax 功能，而不是与不同浏览器之间的差异作斗争。它还带来了额外的优势，即允许我们使用新加载的数据执行视觉效果。通常，这是必需的，因为当你执行 Ajax 请求时，你需要向用户提供足够的视觉反馈，让他们知道他们刚刚点击的按钮没有出错。大多数主要的 JavaScript 库都内置了这些效果，并且能够很好地处理你希望在网站上使用的许多视觉技巧。

获取 jQuery

jQuery JavaScript 库不是 Django Web 框架的一部分，所以在你开始使用它之前，你需要从 jQuery 网站下载文件。有两个版本可供下载：一个大的开发版本，其中代码格式良好，便于人类阅读；以及一个“压缩”版本，它被压缩，并且移除了所有的额外空白。我强烈建议你获取压缩的、gzip 版本的，因为它将大大减少你页面的加载时间。

如果你对查看 jQuery 库的源代码有浓厚的兴趣，你现在可以下载它的开发版本，但请确保在你部署网站时，用压缩版本替换这个版本。你可以在以下地址下载这两个版本：http://jquery.com/。

1 http://www.dojotoolkit.org/

2 http://www.prototypejs.org/

3 http://script.aculo.us/

4 http://mootools.net/

5 http://developer.yahoo.com/yui/

第 10 章 ■ 添加 Ajax

在你下载文件后，将文件放在你的项目静态目录中，与 CSS 文件放在一起。当你在这里时，创建一个新的文件来保存我们将要编写的自定义 JavaScript 代码，并将其命名为 scripts.js。出于性能考虑，你应该将所有的脚本放入一个外部的.js 文件中，而不是嵌入到你的页面中。然后，打开你的 base.html 模板文件，在文件的底部添加以下两行，就在关闭 body 标签之前，以将这两个新文件包含到你的网站中：

<script type="text/javascript" src="{{ MEDIA_URL }}jquery-1.3.1.min.js"></script>

<script type="text/javascript" src="{{ MEDIA_URL }}scripts.js"></script>

</body>

这两个脚本包含可以放在页面的顶部，在 head 标签内，但为了启用页面的渐进式渲染，你应该尽可能地将所有的 JavaScript 包含放在页面的底部。6 这样，当页面最初为用户加载时，页面的可见元素将首先加载，然后是 JavaScript 行为元素。

jQuery 基础

jQuery 的一个有趣特性是它如何将事件附加到网页上的元素。使用传统的 JavaScript 时，你使用要触发动作的事件名称作为属性，JavaScript 函数的名称作为值，jQuery 不需要你在 HTML 元素上添加任何额外的内容。你只需根据元素的类型、类名或 ID 将事件和函数附加到它们上。



这是件好事，因为它允许你在网页中使用 JavaScript，而无需对 HTML 进行任何破坏。

大多数网页代码应该已经用 CSS 类和 ID 进行了标记，因此你可以添加很多功能，而无需对代码进行任何修改。这是一种结构从行为中分离的干净方式。

在深入制作 Ajax 请求之前，让我们看看如何引用 DOM 中的元素。我们使用*jQuery 对象*来做到这一点，它使用以下语法：jQuery()。它接受 CSS 选择器或元素标签名作为参数。因此，要引用页面上的所有锚标签，你可以使用以下选择器语法：

jQuery("a");

为了选择具有 id 为 product_image 的页面上的 div 元素，你可以使用以下语法：

jQuery("#product_image");

如果你想选择具有 product_thumbnail 类的每个元素：

jQuery(".product_thumbnail");

等等。你甚至可以选择父元素的子元素：

jQuery("#ul_list > li");

如果你只想引用第一个或最后一个子元素：

jQuery("#ul_list").children(":first");

jQuery("#ul_list").children(":last");

6 http://developer.yahoo.com/performance/rules.html

第 10 章 ■ 添加 Ajax

虽然这些本身并没有做什么，但你可以通过链式调用其他 jQuery 函数来对它们进行操作。到这一点，你应该熟悉如何通过链式调用 filter()和 exclude()函数来创建 Django ORM QuerySets，以获取你想要的结果。jQuery 实际上工作方式非常相似。作为一个例子，如果你想动态地为元素添加一个名为 visible 的 CSS 类，你会使用：

jQuery("div#product_image").addClass("visible");

在后面的例子中，我们明确指出，相关的元素是一个 div 元素。

**通过$语法使用 jQuery 对象**

像许多其他 JavaScript 库一样，jQuery 允许你使用$()语法而不是 jQuery()来选择元素。然而，在这本书中，我将使用 jQuery()而不是美元符号替代方案来创建我的示例。这样做的原因是，如果你将来想要使用另一个 JavaScript 库，比如 MooTools 或 Prototype，与你的当前 jQuery 代码一起使用，你的代码就不会因为模糊的$()函数而混淆，不知道它指的是哪个库。

当你使用互联网上可用的 jQuery 示例时，你通常会看到使用美元符号语法而不是每次都拼写 jQuery。选择你感觉最舒适的方式。

一旦你选择了元素，你可以做很多事情，而 addClass()只是其中之一。虽然本书不涵盖 jQuery 的全部内容，但通过这些简单的示例，你应该能够理解我们在本章的其余部分所做的工作。

目前，没有任何东西可以阻止用户在没有文本的情况下点击“搜索”按钮。我们没有对搜索框进行任何验证，所以空白提交是完全有效的，应该匹配你数据库中的每个产品。当然，这并不理想，所以让我们要求用户输入一些文本。

我们还将更进一步，要求他们输入除“搜索”之外的内容，“搜索”是搜索框中的默认文本。这样，如果他们只是点击搜索按钮而没有更改默认文本，他们将不会得到匹配“搜索”的产品列表。（如果你认为“搜索”是用户可能会搜索的内容，你可能需要更改这一点。）

打开你的新 scripts.js 文件，我们将在这里包含所有自定义 JavaScript 代码。在这个文件中，添加以下两个函数定义：

function prepareDocument(){
//在此处准备页面代码。
}

jQuery(document).ready(prepareDocument);

你需要一个点，在加载每个页面时，你可以将每个事件附加到每个元素上。使用 jQuery，这是通过在文档主体上调用 ready()函数来完成的。这是非常



类似于 window.onload，这是在文档加载后启动 JavaScript 功能的一种传统方式。使用 jQuery 的 ready()函数的优势在于，你的事件可以在 DOM 准备好后立即触发，而无需等待整个页面及其上的每个组件都加载完成。此外，过去开发者在使 window.onload 事件在主要浏览器中保持一致方面遇到了许多问题，导致了许多不同的 JavaScript 示例的修复方法。ready()为你解决了这些问题。

第 10 章 ■ 添加 AJAX

ready()函数接受当文档准备好时要运行的函数的名称。可选地，你可以传递一个*匿名*函数，将所有代码直接放入 ready()函数中：

jQuery(document).ready(function(){
    // 在这里准备页面代码。
});

然而，为了保持逻辑上的分离，我选择将附加事件的代码拆分到其自己的函数中。

现在，回到我们的搜索框问题，我们实际上不希望将任何事件附加到搜索文本框本身。文本框有当用户按下键、当用户将焦点移至框上等事件。然而，这些都不适合验证搜索表单输入，因为将这些事件中的任何一个附加错误实际上并不合适。

我们真正想要做的是在表单*提交*时验证搜索框中的文本。我们可以通过引用搜索表单的 id 非常容易地做到这一点。我们将附加一个在表单提交时触发的事件，并确保框中输入了某些内容（除了“搜索”）。否则，我们将弹出警告，告知用户他们还没有输入任何内容，并阻止表单提交到服务器。

以下代码就是这样做的：

jQuery("form#search").submit(function(){
    text = jQuery("#id_q").val();
    if (text == "" || text == "Search"){
        // 如果为空，弹出警告
        alert("Enter a search term.");
        // 阻止表单提交
        return false;
    }
});

将此代码放入 prepareDocument()函数中，此代码将在 DOM 加载并准备好使用后立即附加到搜索表单，在每个页面上。注意，如果你在元素上调用 val()函数，例如我们的搜索框文本字段，那么你可以获取该文本框的值。这非常方便，我们将在通过 Ajax 将数据发送到服务器进行处理的时使用它。

JavaScript 对象表示法

通常，当使用 Ajax 时，你发送一个 XMLHttpRequest 对象，服务器返回 XML，你的 JavaScript 代码通过解析这些 XML 来获取数据。你第一次在第五章中介绍了使用 XML 与 Google Checkout 和 Authorize.Net 通信。在本章中，我们实际上不会在我们的 Ajax 函数中使用 XML。相反，我们将使用一种不同的数据格式化方法，称为 JavaScript 对象表示法，简称 JSON。

在某种程度上，JSON 与 Python 字典非常相似，因为它不过是一个被美化的名称-值对集合，可以嵌套，而值本身可以是数组或其他复杂的数据类型。一般来说，它们更轻量级，因为它们不需要像 XML 那样有开闭标签，所以它们需要的字节更少。相反，JSON 语法使用花括号来表示变量定义的上下文，变量名只定义一次。Django 配备了模块，可以将 Django ORM 对象以及 Python 字典序列化为 JSON 格式，以便在响应 Ajax 客户端请求时传输数据。

作为一个例子，这个视图函数将返回网站上所有活动的产品，格式化为 JSON：

from django.http import HttpResponse
from ecomstore.catalog.models import Product
from django.core import serializers

def get_json_products(request):
    products = Product.active.all()



json_products = serializers.serialize("json", products)

return HttpResponse(json_products,

content_type='application/javascript; charset=utf-8')

Go ahead and put this data into one of your apps and give it a URL definition. Open the page in a

browser and you’ll see the JSON-formatted product data. Notice that we’re setting the ContentType

header of the response to be application/javascript, which is how you specify that you’re returning

JSON data. Alternatively, you could have used the mimetype keyword argument.

■ **注意** 当使用 content_type 参数返回 JSON 响应时，请确保指定 charset 为 utf-8，而不是 utf8\. 在某些浏览器中，破折号很重要，特别是 IE 7。

在这个例子中，我们使用了 Django serializers 模块，该模块专门用于格式化 Django ORM 对象。为了格式化常规 Python 字典（正如我们在本章的示例中将要做的），你将使用 simplejson 模块，它是 django.utils 模块的一部分。

制作 Ajax 请求

现在，整个过程的精髓：在 JavaScript 中制作 Ajax 请求。为了制作 Ajax 请求，我们将使用 jQuery 对象的 post() 函数。这个特定的函数实际上是 jQuery 库提供的实际 ajax() 函数的一个高级包装器，它具有较少的选项，并允许开发者对请求的处理方式有更少的控制，但它非常简单，非常适合我们即将要做的事情。

post() 函数接受四个参数：我们将向其发送请求的 URL，我们想要与请求一起提交的任何数据（这可以是一个字符串或一组键值对），一个在从服务器获取响应后在客户端执行的回调函数（这是我们更新 DOM 的地方），以及我们期望请求的格式。

所以，这里是一个我们将要编写的函数的非常简单和空壳示例，用于在网站上添加新的产品评论：

function addProductReview(){
// 在这里准备请求的数据。
var data = { foo: bar };
jQuery.post("*path*to/page/", data,
function(response){
// 在这里对 "response" 做一些处理。
}
}, "json");

第 10 章 ■ 添加 Ajax

就这么简单。你在这个整个过程中可能遇到的最大挑战是弄清楚如何使用 jQuery 的语法和函数在从服务器获取响应后更新页面。还有，由于你使用的是 JavaScript，你必须记得在每行末尾加上分号，否则会遇到错误。（这让我想起了：Python 不棒吗？）

产品评论

在我们开始制作任何 Ajax 请求或编写 jQuery 代码之前，我们需要连接我们需要的用于产品评论的管道，就像我们以前用旧式、非 Ajax 的方式做产品评论一样。我们需要创建一个模型来保存评论，以及一个表单来在产品页面上捕获它们。到目前为止，做这两件事已经有些陈词滥调了，所以我们不需要详细讨论这段代码。

你可以创建任何你喜欢的字段，但为了我们的示例，我们将有一个评分系统，用户必须经过身份验证才能对项目进行评分并提交产品评论。评分系统将从 1 到 5，5 是最高评分。我们将在模型上添加一个布尔字段，称为 is_approved，以便我们可以根据管理层的（即我们的）意愿打开或关闭评论，但默认情况下，所有提交的评论都将启用。

评论模型和表单

我们将把模型放在 catalog 应用程序中，在 Product 模型定义下方。当我们处于那里时，我们将创建一个快速 Manager 类来处理 ActiveProductReview 实例的过滤，并在 admin.py 文件中添加一个瘦类，以便我们可以管理产品评论。

在 models.py 中，添加以下代码：

from django.contrib.auth.models import User

class ActiveProductReviewManager(models.Manager):
def all(self):



return super(ActiveProductReviewManager, self).all().filter(is_approved=True)

class ProductReview(models.Model):

RATINGS = ((5,5),(4,4),(3,3),(2,2),(1,1),)

product = models.ForeignKey(Product)

user = models.ForeignKey(User)

title = models.CharField(max_length=50)

date = models.DateTimeField(auto_now_add=True)

rating = models.PositiveSmallIntegerField(default=5, choices=RATINGS)

is_approved = models.BooleanField(default=True)

content = models.TextField()

objects = models.Manager()

approved = ActiveProductReviewManager()

第 10 章 ■ 添加 AJAX 功能

然后，在您的 admin.py 文件中，添加以下代码将模型连接到管理界面：

from ecomstore.catalog.models import Product, Category, **ProductReview**

class ProductReviewAdmin(admin.ModelAdmin):

list_display = ('product', 'user', 'title', 'date', 'rating', 'is_approved')

list_per_page = 20

list_filter = ('product', 'user', 'is_approved')

ordering = ['date']

search_fields = ['user','content','title']

admin.site.register(ProductReview, ProductReviewAdmin)

现在，按照简单的“不要重复自己”（DRY）风格，我们将通过继承 ModelForm 并包含相关字段来创建产品评论模型的表单。打开您 catalog 应用程序中的 forms.py 文件，并添加以下评论表单定义：

class ProductReviewForm(forms.ModelForm):

class Meta:

model = ProductReview

exclude = ('user','product', 'is_approved')

不要忘记导入 ProductReview 模型，以便正确运行。

模板和视图更改

首先，让我们调整产品页面的视图函数。我们只需要查询当前产品的评论，以及创建一个新的产品评论表单实例。打开您 catalog 应用程序中的 uviews.py，并在产品视图中添加以下两行：

product_reviews = ProductReview.approved.filter(product=p).order_by('-date')

review_form = ProductReviewForm()

请记住，您需要在模块顶部的导入语句中添加这两个类。

现在，我们将关注界面。同样，这里的内容我们之前已经见过，所以大部分内容都是不言自明的。打开您的 catalog/product.html 模板，并在页面底部添加以下代码，在产品描述部分下方：

<div class="cb"><br *><br* ></div>

<h3>产品评论</h3>

{% if request.user.is_authenticated %}

<a id="add_review">写评论</a>

<div id="review_form">

<div id="review_errors"></div>

<table>

{{ review_form.as_table }}

<tr><td colspan="2">

<input type="hidden" id="id_slug" value="{{ p.slug }}" />

<input type="submit" id="submit_review" value="提交" />

<input type="submit" id="cancel_review" value="取消" />

</td></tr>

</table>

</div>

{% else %}

<a href="{% url login %}?next={{ request.path }}">

登录以撰写您的评论。

</a>

{% endif %}

<div class="cb"><br *><br* ></div>

<div id="reviews">

{% for review in product_reviews %}

{% include 'catalog/product_review.html' %}

{% empty %}

<div id="no_reviews">

尚无产品评论。

</div>

{% endfor %}

</div>

<div class="cb"><br *><br* ></div>

请注意，我们限制了产品评论表单的显示，使其仅在认证用户页面上可用。如果用户未登录，则会显示一个超链接，链接到登录页面，并在用户登录后将其重定向回当前产品页面。

您可能还会注意到，页面上有一个带有“写评论”文本的锚点标签，它只有一个 id 属性，没有链接到任何地方。当我们编写 jQuery 代码时，这些原因将变得更加清晰。默认情况下，当用户登录时，产品评论表单也不会可见。这里只有一个“写评论”链接。如果他们点击该链接，*然后*产品评论表单将显示出来。仅通过查看标记，我们很难判断最终会发生什么。

第 10 章 ■ 添加 AJAX 功能
</div>



请注意，我们为每个在 `{% for %}` 循环中出现的商品评论创建了一个单独的包含文件。下一步是创建这个模板文件。在 `templates/catalog` 目录下创建一个名为 `product_review.html` 的新文件，并将以下代码添加到其中：

```html
<div class="review">

评分：{{ review.rating }}

<strong>{{ review.title }}</strong>

by {{ review.user.username }}

<br />

{{ review.content }}

<br *><br* >

<hr />

</div>
```

锦上添花的做法是添加必要的 CSS 代码，让这个网站的这部分内容生动起来：

```css
#add_review{
cursor:pointer;
}

.hidden{display:none;}
.visible{display:block;}
.new_review{background-color:Pink;}

```

这里没有太多内容；只是几个类来帮助我们控制页面元素的可见性，一个样式让新添加的商品评论有一个闪亮的背景颜色，以及一个样式使得当用户将鼠标悬停在“写评论”链接上时，光标变为“手形”。这是一个小小的视觉提示，让用户知道他们应该点击这个链接。

现在，我们已经解决了这个问题，我们可以着手处理问题的核心：Ajax。

Ajax 方程的 Ajax 部分

现在我们已经设置了后端和界面，我们只需要添加 Ajax。这个功能性的 Ajax 部分是数据库和产品页面之间的守门人，作为底部和顶部之间的中间人，它将接受输入，验证它，并返回错误消息或成功的产品评论发布给用户。

从概念上讲，我们即将要做的事情并没有什么新意。就像我们通过 POST 请求验证表单数据并相应地处理它一样，我们只是将数据发送到服务器，并获取一个 JSON 响应，然后根据这个响应采取行动。唯一的区别是增加了 jQuery 的额外步骤，以及处理评论的代码将获得自己的视图函数（例如，而不是在同一个产品视图中直接评估 `request.method == 'POST'`）。

首先，打开 `scripts.js` 文件，并将以下代码添加到 `prepareDocument()` 函数中，在创建用于验证搜索表单内容的代码下方，以便将事件和行为附加到我们新的产品评论控件上：

```javascript
jQuery("#submit_review").click(addProductReview);
jQuery("#review_form").addClass('hidden');
jQuery("#add_review").click(slideToggleReviewForm);
jQuery("#add_review").addClass('visible');
jQuery("#cancel_review").click(slideToggleReviewForm);
```

这几行代码将一些其他函数定义绑定到页面上的控件。注意，产品页面上的 `submit_review` 按钮将处理新评论的提交。这是唯一真正重要的一个，因为其余的只是控制页面上的其他元素的可见性。

**注意** 我们包含的 jQuery 代码将在每个页面上，因此即使是非产品页面也会在加载时执行这些特定于产品模板的脚本。因为这些元素在其他页面上不存在，这可能会导致浏览器中的 JavaScript 错误。我们将在第 13 章中重新审视这个问题，当我们在需要时按模板包含 JavaScript 文件。

控件在操作中的流程大致如下：当认证用户首次导航到产品页面时，他们会看到一个“写评论”的链接，如果点击，将显示产品评论表单并隐藏自己（我们不再需要显示这个链接）。如果用户点击取消按钮，我们将隐藏评论表单并使“写评论”链接重新出现。

现在，添加以下函数定义以完成这个简单的行为：

```javascript
// 切换“写评论”链接和评论表单的可见性。
function slideToggleReviewForm(){
jQuery("#review_form").slideToggle();
jQuery("#add_review").slideToggle();
}
```




这个函数显示了这里真正发生的事情。为了隐藏和显示元素，我们正在使用 jQuery 的 slideToggle() 函数，该函数通过滑动垂直手风琴视觉效果，缓慢地将隐藏的元素带入视野，并将可见元素移出视线。

现在这两个都已经就位，我们只需要创建我们的 addProductReview() 函数。为了看到这个是如何与我们要创建的视图函数协同工作的，你应该将它们并排放置，看看这两个是如何相互锁合并相互传递数据的。

首先，看看添加产品评论的函数：

function addProductReview(){
    // 构建一个要提交的评论数据对象
    var review = {
        title: jQuery("#id_title").val(),
        content: jQuery("#id_content").val(),
        rating: jQuery("#id_rating").val(),
        slug: jQuery("#id_slug").val()
    };
    // 发送请求，处理响应
    jQuery.post("/review*product*add/", review,
        function(response){
            jQuery("#review_errors").empty();
            // 评估 "success" 参数
            if(response.success == "True"){
                // 禁用提交按钮以防止重复
                jQuery("#submit_review").attr('disabled','disabled');
                // 如果这是第一条评论，移除 "没有评论" 文本
                jQuery("#no_reviews").empty();
                // 将新的评论添加到评论部分
                jQuery("#reviews").prepend(response.html).slideDown();
                // 获取新添加的评论并使用颜色进行样式化
                new_review = jQuery("#reviews").children(":first");
                new_review.addClass('new_review');
                // 隐藏评论表单
                jQuery("#review_form").slideToggle();
            }
            else{
                // 将错误文本添加到 review_errors div 中
                jQuery("#review_errors").append(response.html);
            }
        }, "json");
}

在我解释之前，让我先向你展示我们将要添加到 catalog 中的 views.py 的 view 函数，它最终会出现在这个 JavaScript 中定义的 /review*product*add/ URL：

from ecomstore.catalog.models import Category, Product, ProductReview
from django.contrib.auth.decorators import login_required
from django.template.loader import render_to_string
from django.utils import simplejson
from django.http import HttpResponse

@login_required
def add_review(request):
    form = ProductReviewForm(request.POST)
    if form.is_valid():
        review = form.save(commit=False)
        slug = request.POST.get('slug')
        product = Product.active.get(slug=slug)
        review.user = request.user
        review.product = product
        review.save()
        template = "catalog/product_review.html"
        html = render_to_string(template, {'review': review })
        response = simplejson.dumps({'success':'True', 'html': html})
    else:
        html = form.errors.as_ul()
        response = simplejson.dumps({'success':'False', 'html': html})
    return HttpResponse(response,
        content_type='application/javascript; charset=utf-8')

首先，请注意，视图被 @login_required 装饰器装饰，这意味着用户必须经过身份验证才能成功添加评论。这将防止大多数由匿名用户提交的虚假评论。在用户点击“提交评论”按钮并调用 addProductReview() 函数后，我们创建了一个名为 review 的变量，其中包含评论表单的内容。产品评论表单的每个字段都通过它们的 id 属性访问，并在其中分配变量，有效地创建了一组名称-值对，这些对最终将出现在我们的 POST 数据中。

接下来，jQuery 函数调用视图函数，传入我们刚刚组装的评论数据。跳到视图函数：我们首先将所有这些数据从 request.POST 字典绑定到一个 ProductReviewForm 实例。就像我们在常规视图函数中做的那样，我们在表单上调用 is_valid() 来检查并确保提供的数据符合模型字段的数据库约束。如果它是有效的，我们将新的评论分配给相应的产品和当前用户。

现在，事情变得有趣了：Django 提供了一个名为 render_to_string() 的函数，



这个概念与我们在网站上每个视图末尾使用的 render_to_response() 函数非常相似。render_to_string() 函数接受一个模板文件名和一个 Python 字典作为参数，并将模板的渲染内容作为单个字符串返回，其中字典变量已插入到模板中。我们将使用 render_to_string() 为我们创建的这部分渲染 HTML，将其发送回 jQuery 函数，并将其与其他所有评论一起插入到页面中。

这种方法的优点在于 HTML 和变量只在一个地方定义：产品评论的模板文件。我们避免了在 jQuery 代码中动态构建 HTML 的混乱，这种方法既混乱又难以维护。此外，这种方法还具有更高的安全性，因为渲染的字符串将转义用户输入的任何 HTML，但仍然解释模板中的 HTML。这最大限度地减少了跨站脚本攻击的风险。

最后，我们向我们所做的 Ajax 请求返回包含 JSON 的 HTTP 响应。我们的 JSON 响应包含两个变量。首先，我们给一个名为 success 的变量赋值为 True，这样我们就有了一种方法来评估 jQuery 代码中表单是否验证通过，以及另一个包含我们刚刚创建的 HTML 的变量。另一方面，如果表单没有正确验证，我们将表单的错误赋给 HTML 变量，并将 success 的值设置为 False。在两种情况下，变量都使用 simplejson 模块序列化为 JSON 文本，并通过设置适当的 ContentType 标头返回给 jQuery。

这使我们回到了 jQuery 函数，根据 post() 函数的最后一个参数，它期望一些 JSON。我们首先通过检查 success 变量来评估操作是否成功。如果是，我们首先禁用提交按钮，以防止重复提交。由于网络延迟，即使使用 Ajax，也可能需要几秒钟（甚至更长）才能处理评论并返回任何内容给客户端 jQuery 代码。我们不想让用户在等待时连续点击按钮，从而向我们的网站发送大量请求，并可能多次发布相同的评论。

接下来，如果这是任何给定产品的第一个评论，我们将清除“没有评论”的文本，该文本将在还没有评论的情况下出现在 div 中。然后，我们使用 prepend() 函数将新评论的 HTML 添加到评论 div 的顶部。我们给这个新评论一个粉红色的背景色，这样用户就可以清楚地看到他们刚刚添加的评论。最后，我们将产品评论表单滑动到不可见的位置。

另一方面，如果有任何错误，例如字段缺失，我们将错误文本注入到产品评论表单上方的 review_errors div 中，并让用户再次尝试。

最后一件我们需要做的事情是将 URL 定义添加到我们的目录应用的 urls.py 文件中。打开这个文件，并添加以下 URL：

(r'^review*product*add/$', 'add_review'),

一旦添加了这些，除了拼写错误之类的问题外，我们的新评论代码就没有什么可以阻止它按预期工作的了。让我们保持乐观，假设它会工作，并尝试一下。

添加产品评论

现在是我们对新的产品评论表单进行一些测试的时候了，看看它是否按预期工作。

请在您的本地机器上打开网站，并浏览到您最喜欢的产品。让我们给它留下一个好评。

首先，转到产品页面，确保“登录以撰写评论”链接正常工作，将其发送到登录页面，然后将其发送回当前的产品页面。确保在登录后，“撰写评论”链接才出现在页面上。

验证这一点后，尝试点击评论链接，确保评论表单滑动到页面中。




查看。尝试在不填写任何字段的情况下点击提交按钮，并确保页面会根据表单错误进行更新。

然后，填写表单并提交。如果一切正常，评论表单应该会从视图中滑出，并在下面的评论部分显示您新添加的评论，以我们美丽的粉色突出显示。（即使您正在使用我一直在使用的橙色和绿色主题，您可能也至少想将粉色改为其他颜色。）

***图 10-1.** 以粉色显示的新添加的产品评论。*

如果一切并不如预期进行，请回顾一下您输入的代码，看看是否有任何打字错误。记住，当您在 jQuery 代码中构建要提交到网站的评论变量时，您不需要在每个变量的名称周围加上引号，因为我们正在构建一个包含名称-值对的列表，而不是 Python 字典。请检查您是否输入了正确的括号和花括号数量，并且它们以正确的顺序打开和关闭。

为了进行故障排除，如果您还没有，我强烈推荐使用其中一个出色的 Firefox 插件。Firebug 允许您查看正在进行的 Ajax 请求，而 Tamper Data 允许您拦截并*操作*正在进行的 HTTP 请求。如果您的响应有 HTTP 状态码 219 或 500，这意味着您刚刚创建的新视图函数中存在错误。如果您收到 404 错误，那可能意味着您的视图函数没有返回任何类型的响应。

为了排除视图函数的 500 错误，我建议调整您的视图代码，使其引用 request.GET 而不是 request.POST，然后在浏览器中键入带有任何所需参数的 URL 来仅通过访问视图尝试。所以，如果您导航到：

/review*product*add/?title=title&content=content&…（等等）

您应该看到标准的 Django 错误页面，其中包含大量可用于调试问题的信息，当然，前提是您的 settings.py 文件中将 DEBUG 设置为 True。当然，在找到问题后，您必须将 request.GET 引用改回 POST。

如果是其他问题，比如您的 jQuery 代码中的错误，请尝试在内置的 Firefox 错误控制台中查看错误，其中将列出您的 JavaScript 语法中的任何语法错误。

就这样。我们的网站现在有一些 Ajax 功能，以及为注册用户提供的商品评论功能。

产品目录标签

虽然我们可以就此停止并继续进行其他工作，但我们打算使用这种新发现的 Ajax 功能添加额外的功能：产品标签。允许客户对您的产品进行标签分类是一种很好的方式，可以让客户与您的产品目录互动，让他们能够贡献自己的一小部分内容。这是一种非常简单、易于实现的方法，可以使您网站上的购物过程稍微更具社交性。您还可以使用这些标签来获取搜索结果和进行产品推荐。

目前，我们将在产品页面上显示标签列表，并允许经过身份验证的用户使用新词对产品进行标签分类。我们将设置它，以便每个产品标签都是一个链接，将用户引导到列出所有也使用该特定词的产品页面。最后，我们将在我们的网站上创建一个页面，它是一个大型的产品标签云，使用得越频繁的词显示得越大，使用得越少的词显示得越小。

获取 Django-Tagging

幸运的是，互联网上已经有一个 Django 应用程序可以供我们使用，以创建标签功能，因此我们不需要做很多基本工作，例如设置模型，以便在网站上建立标签架构。它被称为 django-tagging，它提供了一个出色的接口，具有许多自定义模型管理器，允许您非常容易地创建、更新和检索与每个模型或每个模型实例相关的标签。

代码可在 http://code.google.com/p/django-tagging/下载。如果您正在使用 Django 1.1，就像我们在本书的其余部分所做的那样，您应该检查当前的开发版本（在我写这篇文章时是 0.3）。一旦下载了 django-tagging 应用程序，导航到目录并执行常规的 python setup.py install 来在您的系统上安装该软件包。您需要确保该软件包本身最终位于您的 Python 路径上，例如在系统 site-packages 目录中。为了测试它是否已安装并准备好供您使用，进入 Python 解释器并尝试以下导入：>>> import tagging

如果您没有看到任何错误，那么您现在已经在系统上安装了 django-tagging。为了在我们的项目中使用此代码，我们需要将其添加到项目的 INSTALLED_APPS 部分。在 settings.py 内部，添加以下行以将其连接起来：

'tagging',

然后运行 manage.py syncdb 以创建标签软件包所需的两个新数据库表。由于您的模型和标签模型之间的关系由一个多对多关系定义，使用一个中间连接表，因此不需要编辑现有模型上的任何字段。

我们确实需要做的一件事是在项目中使用标签模块注册任何您想要进行标签分类的模型。您可以使用几行非常简短的代码来完成此操作。只需将标签模块导入到您的 catalog/models.py 文件中，然后在 Product 模型下方注册它：

import tagging



