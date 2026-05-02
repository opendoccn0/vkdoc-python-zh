# 获取当前购物车的总费用

def cart_subtotal(request):

cart_total = decimal.Decimal('0.00')

cart_products = get*cart*items(request)

for cart_item in cart_products:

cart_total += cart_item.product.price * cart_item.quantity

return cart_total

您应该开始理解这里的流程了，并且希望前面的代码对您来说有些意义。我们 cart.py 模块中的大部分代码原本可能会被放入一个名为“购物车”的模型中，如果我们选择创建两个独立的模型的话。例如，前面提到的其中一个方法，cart_subtotal()，是返回用户购物车的子总金额，以便在页面上显示。从逻辑上讲，如果创建了一个模型，这个方法就会放在模型中，并且我们会调用这个方法来获取我们用户购物车的实例。

看看购物页面的表单。在这里，我选择从头开始构建它们，而不是编写 Django 表单类来为我们创建它们。其中一个表单接受一个数量输入，非常类似于我们的产品页面，并更新购物车中的数量。如果在更新提交时数量为零，则我们简单地从购物车中删除该商品。另一个表单包含一个“删除”输入，用于从购物车中删除商品。

添加自定义模板标签

我们需要添加的最后一件事情是在页面顶部某个位置添加一个链接到购物车，这样我们的浏览用户就可以随时查看购物车。我们将创建一个自定义 Django 模板标签来包含我们的“购物车链接”框。我们将在这个绝对定位的 div 元素中，在横幅的右上角显示这些信息。在您的项目模板的 tags 目录中创建一个新的模板文件，名为 cart_box.html。向其中添加以下标记：

{% with cart_item_count as cart_count %}

<a href="{% url show_cart %}">

购物车

<br />

{{ cart_count }} 项目{{ cart_count|pluralize }}

</a>

{% endwith %}

第四章 购物车

记住我们使用内置的 urlresolvers.reverse()方法来获取购物页面的 URL 位置吗？结果发现，您可以使用 Django 模板{% url %}标签在模板中实现相同的功能。我们传递给它字符串 show_cart，它会在我们的 urls.py 模块中找到相应的 URL 定义。很酷，对吧？

我们还使用了一个新的 Django 标签：{% with %}。Django {% with %}标签允许您给变量一个别名并将其缓存在模板中，这样每次新页面加载时，您的数据库就不会因为查询购物车中的商品数量而受到打击。在这里，我们将 cart_item_count 的值分配给一个名为 cart_count 的变量，并在实际的模板代码中使用该变量。

最后，在模板方面，我们需要加载我们的新模板并在适当的位置插入标签。在您的模板顶部附近添加以下行：

{% load catalog_tags %}

然后将其添加到 catalog.html 中的 cart_box div：

<div class="cart_box">

**{% cart_box request %}**

</div>

在这里，我们调用我们的新 cart_box 模板标签并将当前请求对象作为变量传递。现在我们来到了真正的 Django 魔法。在您的 catalog 应用 templatetags 目录中，与您的 catalog_filters.py 模块并列，创建一个新的模块，名为 catalog_tags.py。此文件将包含模板标签的函数。打开 catalog_tags.py 并添加以下 Django 代码：

from django import template

from ecomstore.cart import cart

register = template.Library()

@register.inclusion_tag("tags/cart_box.html")

def cart_box(request):

cart_item_count = cart.cart_distinct_item_count(request)

return {'cart_item_count': cart_item_count }

在 inclusion_tag()函数调用中，您传递要使用的模板文件的名称，在我们的情况下是刚刚创建的 cart_box.html 文件。我们的模板函数将请求对象作为参数标记（我们在模板中使用标签时传递的），然后返回一个 Python 字典，其中包含模板将能够使用的变量。您可以看到，这就是我们的模板如何获取我们在实际模板文件中别名为 cart_item_count 并使用的 cart_item_count 变量。

通过这些简单的更改，我们现在在网站的每个页面上都有一个指向购物车页面的链接，这还告诉用户他们的购物车中有多少不同的产品。我们还很好地使用了 Django pluralize 模板过滤器以及出色的{% with %}标签。

![](img/index-127_1.png)

第四章 购物车

重新创建分类列表标签

保持新的 catalog_tags.py 文件打开，因为我们还没有完成它。我们可以将这种模板标签逻辑应用于我们正在每个页面的侧边栏中使用的分类列表，同时，同时进行一些改进。首先，我们可以使用这个新的{% with %}标签来缓存我们的分类列表并节省每次对每个分类的数据库访问。除此之外，我们还将设置一些逻辑，以便如果用户目前正在分类页面上，我们将禁用链接，给用户一个小的视觉提示，告诉他们他们所在的位置。

只要文件是打开的，请将以下代码添加到您的 catalog_tags.py 文件中：

from ecomstore.catalog.models import Category

@register.inclusion_tag("tags/category_list.html")

def category_list(request_path):

active_categories = Category.objects.filter(is_active=True)

return {

'active_categories': active_categories,

'request_path': request_path

}

现在，打开您在第三章中创建的 category_list.html 文件，并更改其内容如下：

<h3>分类</h3>

<ul id="categories">

{% with active_categories as cats %}

{% for c in cats %}

<li>

{% ifequal c.get_absolute_url request_path %}

{{ c.name }}<br />

{% else %}

<a href="{{ c.get_absolute_url }}" class="category">{{ c.name }}</a><br />

{% endifequal %}

</li>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</ul>

</


