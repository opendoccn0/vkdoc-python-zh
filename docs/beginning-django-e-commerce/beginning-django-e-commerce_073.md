# 返回新的订单对象

return order

这三个函数中有很多事情在进行。第一个函数我们仅仅做了修改，使其通过使用 urlresolvers 模块返回结账页面的位置（我们还没有创建这个页面）。

第二个函数 process()将在我们确定订单结账表单有效时被我们的视图调用，以实际处理信用卡。我们首先设置了四个常量，代表我们可能从 API 调用中得到的四种可能的响应代码。“批准”表示一切顺利，我们将毫无问题地拿到他们的钱。“拒绝”表示客户的信用卡处理失败，最后两个，“错误”和“待审查”，基本上是错误代码，让我们知道出了点问题。

接下来，我们从表单的 POST 数据中提取信用卡数据，并获取购物车的小计，这是我们打算向客户收取的金额。然后我们调用我们在上一节中设置的 do*auth*capture()函数，返回一个包含交易如何进行的所有信息的 Python 列表。我们查看列表的第一个索引中的响应代码：

response[0]

我们将它与可能的响应列表进行比较。如果状态是批准的，我们从响应中获取交易 ID，调用创建订单的函数，并准备一个名为 results 的 Python 字典，包含两个条目以返回给用户界面进行处理。其他三个交易代码也构建一个包含相同两个条目的 Python 字典，这些条目的值将根据我们的 API 调用的结果而有所不同，并且我们的视图将分别处理它们。

最后，create_order()函数只是简单地遍历创建从我们之前创建的表单创建的 Order 模型实例的过程。然后，在我们实际保存订单之前，我们更新模型上的一些值，即远程 IP 地址、当前用户（目前为 None）和订单状态，默认设置为已提交。

如果订单保存正确，那么我们遍历购物车中的所有项目，并为每个项目创建一个 OrderItem 实例，将其连接到新的 Order 实例，并依次保存每个实例。

然后，我们清空购物车，清除用户刚刚购买的项目会话。显然，我们只想在确定他们已经提供了有效的结账信息后清空购物车，所以这发生在整个结账流程的非常晚的阶段。

我们正在调用 cart.py 模块中的一个函数，该函数尚不存在，用于清除客户的购物车。在您的购物车应用目录中打开 cart.py，并添加以下两个方法：

def is_empty(request):

return cart_item_count(request) == 0

def empty_cart(request):

user_cart = get*cart*items(request)

user_cart.delete()

第一个方法返回一个简单的 True 或 False，我们可以用它来检查购物车是否为空，我保证，当我们到达结账视图函数时，我们会使用它。第二个方法是当我们准备好清除用户购物车中的对象时调用的函数。

结账视图和 URL

目前，当客户点击我们的购物车页面时，他们仍然会看到一个 Google Checkout 按钮，该按钮将他们从我们的网站上重定向到结账页面。有了这个新代码，我们准备进行更改。让我们进行一些更改，以使我们的网站上能够进行结账。

首先，让我们更改 cart.html 文件中的按钮。您可以注释掉生成 Google Checkout 按钮的大量代码，并用以下输入替换它：

<input type="submit" name="submit" value="结账" alt="结账" /> 因为购物车视图函数正在调用 get_checkout_url()函数，而且因为我们已经在上一节中修改了这个函数，所以我们不需要对购物车视图函数进行任何更改。



然而，现在是时候设置我们需要的两个 URL 和视图，以便进行结账。我们将需要两个视图来处理我们的结账流程：一个结账订单表单页面，以及一个显示订单信息并告知客户我们已经成功处理了他们的订单的收据页面。您会注意到，我们不会创建一个“确认您的订单”页面，这个页面通常位于订单表单和收据页面之间，允许客户在提交之前查看他们的订单信息。我们不会在这个示例中包含这一步骤，以保持示例简单，但您可能需要进行自己的研究，看看您的客户在结账过程中是否欣赏确认页面。

在您的项目结账应用目录中创建一个新的 urls.py 模块，并将以下两个 URL 定义输入其中：

```python
from django.conf.urls.defaults import *
from ecomstore import settings
urlpatterns = patterns('ecomstore.checkout.views',
    (r'^$', 'show_checkout', {'template_name': 'checkout/checkout.html',
        'SSL': settings.ENABLE_SSL }, 'checkout'),
    (r'^receipt/$', 'receipt', {'template_name': 'checkout/receipt.html',
        'SSL': settings.ENABLE_SSL },'checkout_receipt'),
)
```

请注意，这两个 URL 都设置为利用我们在本章早期连接的 SSL 中间件。当我们部署并设置 ENABLE_SSL 值为 True 时，这两个 URL 将通过 HTTPS 安全地提供服务。

现在，打开您的结账应用目录中的 views.py 模块，并添加以下导入和两个视图函数：

```python
from django.shortcuts import render_to_response
from django.template import RequestContext
from django.core import urlresolvers
from django.http import HttpResponseRedirect
from ecomstore.checkout.forms import CheckoutForm
from ecomstore.checkout.models import Order, OrderItem
from ecomstore.checkout import checkout
from ecomstore.cart import cart

def show_checkout(request, template_name='checkout/checkout.html'):
    if cart.is_empty(request):
        cart_url = urlresolvers.reverse('show_cart')
        return HttpResponseRedirect(cart_url)
    if request.method == 'POST':
        postdata = request.POST.copy()
        form = CheckoutForm(postdata)
        if form.is_valid():
            response = checkout.process(request)
            order_number = response.get('order_number',0)
            error_message = response.get('message','')
            if order_number:
                request.session['order_number'] = order_number
                receipt_url = urlresolvers.reverse('checkout_receipt')
                return HttpResponseRedirect(receipt_url)
            else:
                error_message = 'Correct the errors below'
        else:
            form = CheckoutForm()
        page_title = 'Checkout'
        return render_to_response(template_name, locals(), context_instance=RequestContext(request))

def receipt(request, template_name='checkout/receipt.html'):
    order_number = request.session.get('order_number','')
    if order_number:
        order = Order.objects.filter(id=order_number)[0]
        order_items = OrderItem.objects.filter(order=order)
        del request.session['order_number']
    else:
        cart_url = urlresolvers.reverse('show_cart')
        return HttpResponseRedirect(cart_url)
    return render_to_response(template_name, locals(), context_instance=RequestContext(request))
```

首先，当某人首次访问结账页面时，我们会检查他们的购物车是否为空。如果为空，我们会立即将他们重定向回购物车页面，在那里他们可以看到他们的空购物车。由于访问结账页面的唯一方式是在购物车页面上点击“结账”按钮，而这个按钮只有在购物车中有物品时才会显示，因此这种情况不太可能发生。这是一个很好的措施，以防止任何人尝试使用空购物车结账。

接下来，如果页面是通过典型的 GET 请求访问的，我们将显示空购物车表单。

然而，如果是一个 POST 请求，我们假设用户正在尝试提交他们的信息并下订单。

在这个代码块中，我们检查提交的表单中是否有有效数据。如果没有，则不会执行处理，并重新显示带有错误信息的表单，供客户在重新提交之前进行更正。

如果表单中没有验证错误，我们将把我们的请求传递给结账模块中的 process()函数。我们解析出函数发送回我们的响应字典中的订单号。

如果处理订单时出现任何问题，订单号将有一个值为 0，我们将重新显示带有 process()函数返回的任何错误信息的表单。

如果订单号是一个有效的非零数字，我们可以假设账单信息已正确处理，并将用户重定向到收据页面。在此之前，我们将订单号存储在客户的会话中，这样我们就可以在收据页面上显示订单详情。

在 receipt()视图函数中，我们尝试从客户的当前会话中检索订单号。如果找到该号码，我们将检索订单信息，这些信息将在收据页面上显示。如果没有找到，我们假设有人没有刚刚下订单就手动输入了收据页面 URL。就像结账页面和空购物车的客户一样，我们将把没有订单号的客户重定向到购物车页面。

请注意，在 receipt()函数中，我们还明确删除了用户会话中的 order_number 会话变量。最好在不再需要它们时立即清理并删除会话变量。会话信息存储在您的数据库中，如果未经检查，可能会变得非常大。如果表变得太大，可能会阻碍您网站的性能。

顺便说一句，如果您想清除*所有*旧会话信息，您可以使用 Django 在系统 shell 中提供的命令：

```bash
$ python manage.py cleanup
```

这将删除任何设置 expire_date 为过去某个时间的会话记录。

结账模板和订单表单

现在，我将采取不同的方法来构建我们的结账页面。它将显示一个订单，这将是我们在前面创建的 CheckoutForm 的渲染实例。但是，我们不会简单地调用表单实例的 as_p()并让 Django 自动为我们生成整个表单。我们希望尽可能多地控制表单的外观，因为当销售额开始下降时，这可能会引起管理层的极大关注。因此，您的订单表单页面可能会经历几次重新设计。为了应对这种情况，我们将手动创建它。

然而，我们不想完全手动创建整个页面。我们不想手动构建每个表单元素，因为我们将在表单的多个字段中重复自己。

因此，我们将在这两者之间找到一个舒适的平衡。表单的每个字段都将使用我们自己的自定义包含标签进行渲染，我们将在现在创建它。在您的项目模板/标签目录中创建一个新的文件，并将其命名为 form_table_row.html。将以下 HTML 和 Django 模板代码放入其中：

```html
<tr>
    <th>
        {% if form_field.field.required %}*{% endif %}
        {{ form_field.label_tag }}
    </th>
    <td>
        {% if form_field.errors %}
        <ul class="errorlist">
            {% for error in form_field.errors %}
            <li>{{ form_field.label }}: {{ error }}</li>
            {% endfor %}
        </ul>
        {% endif %}
        {{ form_field }}
    </td>
</tr>
```

如您所见，我们的表单的每个字段都将位于自己的表格行中，有两列：第一列用于



标签元素与输入相关，第二个用于实际输入元素。如果你仔细观察，这里还有其他两件事在进行。首先，我们列出了与每个字段相关的表单错误，就在请求它们的输入上方。因此，一个鲜红色的消息将直接显示在任何有验证错误的字段上方，让客户可以轻松找到并纠正它们。

但是看看阅读{% if form_field.field.required %}*{% endif %}这一行。通常，

互联网上的表单通过星号(*)标记必填字段。这通常要求表单创建者和负责维护数据库的人（在较小的组织中，这两个人可能是一个人）一起合作，确定哪些字段是必填的，然后表单开发者会在每个必填字段旁边放置一个星号。

然而，在我们的案例中，模型类包含有关数据库约束的信息。它知道哪些字段是必填的，哪些不是。由于我们的表单类直接基于模型，我们可以实际使用这个{% if %}块，让星号字符自动出现在每个必填字段名称旁边，完全独立。这会自动发生，如果模型定义发生变化，我们就不需要更新模板。

当然，为了让这个包含标签正常工作，我们需要创建实际的函数定义，以便我们的模板可以加载和使用这个标签。在你的 checkout 应用目录中创建一个名为 templatetags 的子目录，并创建必要的 __init__.py 文件以及一个名为 checkout_tags.py 的模块。

将以下代码输入到 checkout_tags.py 中：

```python
from django import template

register = template.Library()

@register.inclusion_tag("tags/form_table_row.html")
def form_table_row(form_field):
    return {'form_field': form_field}
```

现在，当我们在 checkout 订单表单模板中使用这个标签时，我们只需传递我们想要渲染的字段。

接下来，让我们进入最后一步：创建模板本身。在你的模板目录中，创建一个名为 checkout 的新子目录，用于存放我们应用程序的所有模板文件。

在这里创建两个文件：checkout.html 和 receipt.html。打开 checkout.html 并输入以下模板代码：

```html
{% extends "catalog.html" %}
{% load checkout_tags %}

{% block content %}
<h1>结账</h1>{% if error_message %}
<ul class="errorlist">
    <li>{{ error_message }}</li>
</ul>
{% endif %}
<form action="." method="post">
    <fieldset class="checkout">
        <legend>联系信息</legend>
        <table>
            {% form_table_row form.email %}
            {% form_table_row form.phone %}
        </table>
    </fieldset>
    <fieldset class="checkout">
        <legend>配送信息</legend>
        <table>
            {% form_table_row form.shipping_name %}
            {% form_table_row form.shipping_address_1 %}
            {% form_table_row form.shipping_address_2 %}
            {% form_table_row form.shipping_city %}
            {% form_table_row form.shipping_state %}
            {% form_table_row form.shipping_zip %}
            {% form_table_row form.shipping_country %}
        </table>
    </fieldset>
    <fieldset class="checkout">
        <legend>账单信息</legend>
        <table>
            {% form_table_row form.billing_name %}
            {% form_table_row form.billing_address_1 %}
            {% form_table_row form.billing_address_2 %}
            {% form_table_row form.billing_city %}
            {% form_table_row form.billing_state %}
            {% form_table_row form.billing_zip %}
            {% form_table_row form.billing_country %}
        </table>
    </fieldset>
    <fieldset class="checkout">
        <legend>信用卡信息</legend>
        <table>
            {% form_table_row form.credit_card_number %}
            {% form_table_row form.credit_card_type %}
            {% form_table_row form.credit_card_expire_month %}
            {% form_table_row form.credit_card_expire_year %}
            {% form_table_row form.credit_card_cvv %}
        </table>
    </fieldset>
    <table>
        <tr>
            <th colspan="2"><input type="submit" value="提交订单" class="submit" *><*th> </tr>
        </table>
    </form>
{% endblock %}
```

正如你所看到的，从非常高的层面来看，我们使用 HTML 将表单组织成不同的部分。



fieldset 元素，每个元素都有一个图例来描述分组，以及一个表格，我们在其中使用一个{% for_table_row %}标签来显示表单上每个字段。每个标签将渲染一个 HTML 表格行元素，其中包含标签、输入框以及错误信息区域，如果表单提交时存在任何验证错误。

在其上方，我们还定义了一个小的{% if %}块，用于检查 error_message 变量的存在并向用户显示。

现在打开 receipt.html 文件，并输入以下简单的模板代码：

第 5 章 站点结账与订单

{% extends "catalog.html" %}

{% load catalog_filters %}

{% block content %}

<table id="receipt">

<caption>您的订单已提交！<br *><br* >

您的订单编号是：{{ order.id }}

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

订单总计：{{ order.total|currency }}</td>

</tr>

</tfoot>

<tbody>

{% for item in order_items %}

<tr>

<td>{{ item.name }}</td>

<td>{{ item.price|currency }}</td>

<td>{{ item.quantity }}</td>

<td class="right">{{ item.total|currency }}</td>

</tr>

{% endfor %}

</tbody>

</table>

{% endblock %}

这是一个基本的表格，让客户知道他们的订单已成功提交，以及他们的订单摘要。

在我们将此代码在浏览器中测试运行之前，还有最后一件事。打开您的 css.css 文件，并输入以下几个用于结账表单的样式：

fieldset.checkout {

padding-bottom:15px;

margin-bottom:15px;

}

fieldset.checkout legend {

font-weight:bold;

color:Black;

margin-left:15px;

}

![](img/index-171_1.jpg)

第 5 章 站点结账与订单

fieldset.checkout table {

border-collapse:collapse;

width:100%;

}

fieldset.checkout table th {

text-align:right;

width:200px;

font-weight:normal;

}

fieldset.checkout input {

font-family:Courier;

font-size:Large;

}

table#receipt {

width:100%;

border-collapse:collapse;

}

现在让我们在浏览器中查看这个网站。运行 manage.py runserver，并在浏览器中查看网站。将一些产品添加到您的购物车中，然后点击新的结账按钮。您应该被带到结账页面，它应该如图 5-9 所示。

***图 5-9.** 结账页面上的订单表单.*

如果您想知道，是的，结账表单上的字体是 Courier。我选择这个字体是因为它是一种等宽字体，这意味着所有字母都获得相同数量的水平空间。我曾经为一家做结账表单的公司工作，我经常输入公司的地址来在我们的网站上放置测试订单。街道的名字是“Castilian Dr.”让我们用一个小字体来看看；我想让你告诉我我是否拼写正确：Castilian Dr

我的猜测是，你可能不得不仔细查看才能确定我是否拼对了字母的数量和正确的字母。我几乎每次都要眯起眼睛才能确保我拼对了。（毕竟，那只是*测试订单*。）但当我写这篇文章的时候，我即将 27 岁。我的视力不是很好，但如果*我*在确保正确拼写那个街道名字时都有困难，那么我确信有些人可能很难轻松阅读那段文字。

![](img/index-172_1.jpg)

第 5 章 站点结账与订单

它可能看起来很丑，但对最广泛的用户来说很方便。我非常怀疑结账表单上的字体会让人如此厌恶，以至于他们会停止结账过程，所以最好的做法是至少选择一个对最广泛的用户来说最易读的字体。

请继续填写完整的订单表单。当您到达账单信息时，使用您在通过 Authorize.Net 电子邮件收到的测试信用卡号码之一。




被批准。你可以尝试留空一些必填字段，或者提交电话号码时数字过少，以测试验证。

如果你在提交这些测试卡之一时遇到错误，关于你的信用卡无效，

你可能需要取消注释使用 Luhn mod 10 算法验证卡号的代码行，

因为测试信用卡号码可能无法通过这个校验和。

当你最终点击“提交订单”按钮并带有有效的订单信息时，

你应该会被重定向到一个看起来像图 5-10 的收据页面。

***图 5-10.** 感谢客户订购的收据页面。

现在，我们可以通过访问 Authorize.Net 网站来检查是否正确地放置了此订单。快速在心里记下你提交订单进行处理的时刻，然后，回到 Authorize.Net 发来的邮件，提到他们批准了你的申请。找到这封邮件中标记为“登录”和“密码”的两个值。这些是你将要用来登录开发者测试站的凭证。

前往 https://test.authorize.net/（或邮件中提供的链接）并使用你的测试账户登录和密码登录，然后点击报告。现在，你使用的测试账户凭证很可能不仅仅是你一个人在用。它们与其他拥有测试账户的开发者共享，所以你可能在日期和时间下拉菜单中看到的交易列表可能并不都是你放置测试订单的时间。如果你记下了放置测试订单的时间，这将帮助你确定运行交易列表时要选择哪个日期和时间。

一旦你找到一个与放置测试订单时间匹配的交易，点击“运行报告”，你应该会得到一个交易列表，其中应该有一个是你放置的，金额与你的订单相同，测试信用卡值也相同，如图 5-11 所示。

![](img/index-173_1.jpg)

第 5 章 网站结账与订单

***图 5-11.** Authorize.Net 按日期/时间显示的交易列表。

点击交易 ID 以查看订单的详细信息，包括日期、金额和交易类型。你还会注意到这个界面有一个“退款”按钮，你可以用它来退还客户的款项。如果不是测试订单，你需要退款，你可以很容易地通过 Authorize.Net 网站进行退款。

请注意，还有许多其他与客户信息相关的空字段，例如账单和发货信息，在这个屏幕上是空的。可选地，我们可以在提交信用卡详情进行处理时提交这些值。为了简化我们的示例，我们没有列出每一个。然而，你可以轻松地回去并很容易地向 Authorize.Net 发送更多信息。

至少，你可能考虑发送账单 ZIP 代码，因为 Authorize.Net 会验证这个值与账单信息的其他部分，这为你提供了一点额外的验证，并为你网站上的欺诈订单提供了保险。

订单管理

最后一部分是要让我们的员工能够实际浏览订单并在订单到来时完成它们。我们将把我们的订单和订单项模型连接到 Django 管理界面，这样我们就可以轻松浏览它们，通过状态或日期，或通过客户姓名或电子邮件来查找它们。

在你的结账应用目录中创建一个名为 admin.py 的新文件，并将以下代码放入此文件：

from django.contrib import admin

from ecomstore.checkout.models import Order, OrderItem

class OrderItemInline(admin.StackedInline):

model = OrderItem

extra = 0

class OrderAdmin(admin.ModelAdmin):

list_display = ('__unicode__','date','status','transaction_id','user')

list_filter = ('status','date')

search_fields = ('email','shipping_name','billing_name','id','transaction_id')

inlines = [OrderItemInline,]

fieldsets = (

('Basics', {'fields': ('status','email','phone')}),

![](img/index-174_1.jpg)

第 5 章 网站结账与订单

('Shipping', {'fields':('shipping_name','shipping_address_1',

'shipping_address_2','shipping_city','shipping_state',

'shipping_zip','shipping_country')}),

('Billing', {'fields':('billing_name','billing_address_1',

'billing_address_2','billing_city','billing_state',

'billing_zip','billing_country')}))

admin.site.register(Order, OrderAdmin)

在这里，我们采取了稍微不同的方法来连接模型。订单的详细信息应该完全显示在一页上。也就是说，订单应该与联系信息、账单信息和发货信息一起显示，所有相应的订单项都在一个页面上，而不是分开。

因此，我们使用 Django 管理界面的一项功能，允许我们显示（并编辑）与当前模型实例相关联的模型，这些模型通过外键或多对多关系相关联。由于订单项模型有一个与订单模型相关的外键，我们可以启用我们的管理界面来显示与每个订单一起的订单项。

首先，我们创建一个从 InlineModelAdmin 类继承的类。这里我们可以使用两个可能的值：TabularInline 和 StackedInline。我们将选择后者，创建一个名为 OrderItemInline 的类。我们引用我们想要显示的内联的模型。当我们配置它时，我们有选项在页面上留空表单，以便为订单创建新的订单项。因为我们不需要这个功能，所以我们也将 extra 字段设置为零。

然后，当我们通过 OrderAdmin 类连接 Order 模型时，我们使用两个新技巧。我们通过 inlines 字段连接 OrderItemInline 类。这将确保相关的订单项实例将在每个订单页面上显示。

此外，我们使用了一个名为 list_filter 的新属性，并指定了订单模型上的两个字段。有了这个，我们将能够通过状态和日期字段浏览订单，轻松地深入查找我们正在寻找的特定订单。除此之外，我们还指定了一些字段为 search_fields，这样在管理界面上的订单就可以通过搜索匹配这些字段中的任何一个文本来找到。

我们还在使用 fieldsets 属性通过分区我们的订单来在管理界面中显示，这允许我们将订单的详细信息分成逻辑分组，以便信息在瞬间更容易阅读。

一旦你将此代码放好，登录到管理界面。你应该在你的管理主页界面下看到一个名为“结账”的新部分，有一个链接可以浏览你网站上的订单。点击它，你应该会看到一个列表，其中包含你放置的每个测试订单，如图 5-12 所示。

***图 5-12.** 网站上放置的测试订单列表。

![](img/index-175_1.jpg)

第 5 章 网站结账与订单

点击这些订单之一，你应该会看到一个列出订单详细信息的页面。

在底部，你会看到订单中包含的项目列表，如图 5-13 所示。

***图 5-13.** 客户订单中包含的项目列表。

这很好。现在，随着订单在结账过程中向下移动，你可以根据需要更新每个订单的状态，将每个订单从“已提交”移动到“已处理”，最后到“已发货”（或者，你可能已经为你的流程自定义了这些步骤）。你的仓库的承运人可以使用管理界面查看每个订单的详细信息，使他们能够为发货准备包裹。

重要的是要指出，Django 的创建者警告说不要使用管理界面来



太多。这对于基本数据录入来说非常方便，但它并不是为了执行各种疯狂订单处理功能而构建的。对于不想立即开发自己的大型定制解决方案的组织，管理界面是一个很好的占位符。

只需记住，如果你发现自己正在尝试开发一种让 Django 管理界面打印出运货标签的方法，那么你可能已经到了应该考虑为订单处理创建自己的管理界面的地步。

现在，随着我们的测试凭据一切正常工作，切换到使用 Authorize.Net 处理真实支付变得极其简单。你只需要获取一些生产账户的实际凭据，然后将你的交易提交到 secure.authorize.net 作为主机值。

总结

本章非常注重 Python，充满了将我们的网站与支付网关集成的各种小技巧和提示，但这一切都值得麻烦。现在我们有一个完全功能性的网站，一旦我们切换开关并使订单处理上线，我们就可以用它来产生实际收入。无论你连接的是 Google Checkout 还是 Authorize.Net，现在你已经完成了本章的学习，你的网站现在可以作为一个电子商务网站运行。

本章的内容大量使用了 Python 的网络编程能力。如果你对如何使用 Python 进行网络编程感兴趣，可以查看 John Georzen 的《Python 网络编程基础》（Apress，2004）。这是一本关于该主题的优秀且全面的指南。

在下一章中，我们将连接由框架提供的 Django 认证系统，这样我们的用户就可以注册客户账户，在多个订单中重复使用他们的账单和发货信息，并在我们的网站上查看他们的订单历史。

**第六章**

■ ■ ■

## **创建用户账户**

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



