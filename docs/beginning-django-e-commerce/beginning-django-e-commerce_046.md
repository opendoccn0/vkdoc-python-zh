# 在第一次 GET 请求上设置测试 cookie

request.session.set_test_cookie()

return render_to_response(“catalog/product.html”, locals(),

context_instance=RequestContext(request))

在这里，我们将之前编写的新的产品页面表单投入实际应用。你会注意到我们创建了一个新的变量，简单地称为 form。如果这个请求来自 POST 请求，我们将随附的 POST 数据传递给表单变量的创建，这将绑定用户提交的值到表单。一个未绑定的表单将具有“1”的值（我们在本章前面编写表单类代码时指定了这一点），但一个绑定的表单将显示用户提交的值。因此，如果他们输入“5”并提交表单，则将保留“5”的值，而不是将其重置为“1”。在这种情况下，这只有在出现验证错误并且页面重新显示给用户时才会很重要。

然后，我们通过调用 form.is_valid()方法来请求 Django 验证表单。如果用户输入了任何不是数字的值，或者如果用户禁用了 cookies，那么我们的表单类将引发一个“无效”错误并显示我们的自定义错误消息。

然而，如果表单是有效的，我们将删除测试 cookie，将项目添加到购物车中，然后重定向用户到购物车页面。我们使用内置的 Django 函数来完成此操作：url = urlresolvers.reverse(‘show_cart’)

这个 reverse()方法会遍历你的项目 URL 列表，并返回匹配的 URL。show_cart 值对应于你的 URL 中的第四个参数，即在字典之后的一个。在这种情况下，我们的视图函数的名称也是 show_cart……但是 reverse()方法正在查看你的 urls.py 模块中的第四个参数。

最后，无论 HTTP 请求动词是 GET 还是 POST，我们都在我们的表单中将隐藏输入设置为与产品 slug 匹配。

form.fields['product_slug'].widget.attrs['value'] = product_slug

因此，现在你可以放心地知道你可以以编程方式访问和操作表单的值。

好吧，我们差不多完成了。最后一步是将表单变量添加到你的产品模板中。

打开你模板目录中的 catalog 目录下的 product.html 文件，找到读取[添加到购物车按钮]的行。用以下代码替换该代码：

<form method="post" action="." class="cart">

{{ form.as_p }}

<br />

<input type="submit" value="Add To Cart" name="submit" alt="Add To Cart" />

</form>

<div class="cb"></div>

![](img/index-117_1.jpg)

第 4 章 购物车

这就是你需要做的。注意，整个表单并不是为我们构建的……我们仍然需要创建打开和关闭表单元素，并且输入仍然需要手动添加。但对于其他输入，你只需在表单变量上调用 as_p()方法（注意，在模板中调用变量的方法时省略了括号）即可以你指定的“小部件”参数的方式渲染表单类中的输入。

这里有趣的是，从可访问性的角度来看，Django 已经“完全正确”地做了。使用屏幕阅读器和其他辅助技术的用户可能会遇到以下表单中的 HTML：

<p>数量：<input type="text" value="1" *><*p>

这个 HTML 的问题在于屏幕阅读器完全没有办法弄清楚紧挨着“数量：”文本的输入文本框是数量输入。当然，用户可以猜测，但他们真的没有确定的方法。而且这还没有考虑到在单个页面上有数十个输入字段的情况，所有这些都挤在一个混乱的 HTML 表中，屏幕阅读器正在向可怜的用户阅读所有这些垃圾，用户必须真正努力才能弄清楚哪个输入是哪个。

解决方案是使用以下语法：

<label for=”quantity”>数量</label><input type="text" id="quantity" value="1" /> 在这个例子中，标签的 for 属性和输入的 id 属性匹配，以便屏幕阅读器可以清楚地向用户传达他们正在使用哪个输入。正如你在产品页面源代码中看到的那样，Django 正是使用这种语法构建了数量表单输入。耶！

![](img/index-118_1.jpg)

第 4 章 购物车

所以，继续添加你的产品到购物车。你应该会被带到购物车页面，并看到购物车中有一个项目。你可以返回并测试添加尽可能多的项目。只需记住，如果你继续添加相同的产品，这个计数不会增加，因为它是在购物车中计算产品类型，而不是单个项目。

确保你也尝试输入一个无效的数字，或者在浏览器中禁用 cookies，然后点击“添加到购物车”按钮。你应该会看到产品页面重新显示，并显示错误消息，告诉你要输入有效的数量。这里的问题是消息并没有真正显示出来，因为它只是黑色文本在白色背景上。它看起来和产品页面的其他部分一样。

如果你查看错误消息的源代码，你应该会看到：

<ul class="errorlist">

<li>请输入有效的数量。</li>

</ul>

嗯，我们可以通过样式化它来解决这个问题。打开你项目的 CSS 文件，并添加以下 CSS 代码：

/* Django 错误消息的样式 */

ul.errorlist {

background-color:Red;color:White;

}

现在，你的错误消息应该会真正地跳出来，如图 4-2 所示。新的样式将使用户意识到需要解决的问题。

***图 4-2。**新样式错误消息的显示。*

购物车表单代码回顾

好吧，所以我们刚刚跳来跳去，在许多不同的地方添加了代码。我完全不会惊讶如果你完全迷失了方向。当然，也许你的代码正在工作，但你可能并不完全清楚*如何*。或者也许它没有工作，而你几乎没有开始调试它的线索。

让我们快速回顾一下用户体验的步骤：

1.  用户从其他地方通过 GET 请求导航到产品页面。

创建了一个未绑定的表单，并将其传递到模板中，以默认值 1 显示给用户。在这个时候，我们还向浏览器写入了一个虚拟的测试 cookie。

2.  用户因为小时候头部多次撞到地上，将“B”输入到数量框中并尝试添加到购物车。我们的产品视图检测到 POST，但表单无效，因为“B”不是表单中 IntegerField 的有效值。错误消息被显示。

3.  用户纠正了他们的错误，添加了“2”的数量并重新提交。产品视图检测到 POST，验证表单，然后调用我们的 cart.py 模块中的 add_to_cart()函数，传入我们的产品 slug。

4.  “添加到购物车”请求当前用户的购物车 ID。因为它不存在，所以生成一个新的并设置在会话中。它将此返回给正在进行的添加到购物车的操作。

5.  项目添加到购物车后，用户被重定向到购物车页面。现在，他们只能看到购物车中的产品数量。

如果你遇到任何错误，请尝试跟踪代码的流程，并找到错误发生的地方。




错误正在发生。尝试注释掉你认为错误发生区域周围的代码块，看看是否可以抛出一个*不同*的错误，这可能会提供关于问题所在的一些额外线索。

否则，让我们继续前进，编写购物车页面的视图代码。

创建购物车页面

就大部分而言，我们的购物车将只是一个用于显示购物车中项目列表的单个 HTML 表格。虽然 HTML 表格很久以前就已经被淘汰，不再用于网站布局，以追求简单性、可维护性和（最重要的是）可访问性，但在需要在一个网页上显示信息网格时，HTML 表格仍然是最佳选择。

尽管单个 HTML 表格仍然相当简单，但为了使购物车页面尽可能地对每个人来说都*可访问*，我们将在表格的标记中添加一些你可能以前从未见过的东西。我们的购物车表格将有六个列，看起来可能像这样：<table summary="您的购物车" id="shopping_cart">

<caption>您的购物车</caption>

<thead>

<!-- 表头信息在这里 -->

<th scope="col">产品</th>

<!-- …等等… -->

</thead>

<tfoot>

<!-- 页脚信息在这里 -->

</tfoot>

<tbody>

<! - - 在这里循环遍历购物车项目 -->

</tbody>

</table>

我们在这里使用了三样东西。首先，我们在表格内创建了一个标题元素，以便它正式被标记。这类似于每个表单输入的 <label for=""></label> 标记。这有助于使用辅助技术的用户识别表格内容为他们的购物车。

第四章 ■ 购物车

此外，表格中的每个 th 元素都将其 scope 属性设置为 col。这样，当屏幕阅读器读取表格内容时，它们将在每个单元格的内容之前加上标题信息。因此，当它读取购物车项目时，它将听起来像：“产品。Ruby Axe 吉他。价格。$249.99。”这是对我们表格的一个非常小的添加，有助于使我们的购物车页面更加易于使用。

最后，我们使用 thead、tfoot 和 tbody 元素，以便在标记中明确标识表格的标题、页脚和内容信息。

Django 模板的‘if’和‘for’标签

在前一章中，我们已经看到了这两个模板标签的实际应用，作为一个程序员，你可能已经直觉地熟悉了它们的工作方式。设计师可能没有编程背景。如果这种情况发生，至少需要图形设计师/CSS 专家理解 Django 模板语法，以及{% if %}和{% for %}标签的作用。

Django {% if %}标签允许你的模板处理条件逻辑。这通常用于检查变量的存在，如果存在，则在页面上显示它。在我们的购物车页面上，我们将使用{% if %}语句标签在几个地方进行检查。首先，我们将检查用户的购物车中是否有任何项目。如果有，我们将列出它们。如果没有，我们将显示一个友好的“嗨，您的购物车为空”消息，告诉他们他们还没有添加任何东西。

此外，如果你回顾一下本章开头我提到的功能规范，你会注意到我们只想在购物车中有项目时显示结账页面的链接。同样，{% if %}标签在这里也会派上用场。还有一个相应的{% else %}标签，你可以在{% if %}标签块中使用。

Django {% for %}标签用于遍历项目集。我们的购物车项目列表就是这样一组我们想要逐个运行并通过表格中的行展开的项目。

除此之外，没有更多的事情了。稍后，我们将看到这两个标签在实际中的应用。



Django 模板/HTML 代码用于我们的购物车页面。

自定义模板过滤器

Django *模板过滤器*是我们直接在模板代码中控制输出外观的强大方式。Django 默认附带了许多模板过滤器，非常值得您花时间查看 Django 文档，以便了解哪些过滤器可供您使用。其中一些更重要的是用于编码或删除 HTML（以防止跨站脚本攻击）、将文本转换为全大写或小写、对集合或组进行操作或格式化字符串的过滤器。我们在上一章已经使用了一个这样的过滤器，即根据数值（例如，产品页面上的“category”与“categories”）自定义单词显示的复数化过滤器。

如果默认过滤器不能满足您的需求，您可以自由创建自己的。由于我们正在创建一个电子商务网站，我已经感觉到自己在网站上到处都是美元符号（$），这可能目前还可行，但当我们想要在其他国家销售商品时，这可能会给我们带来问题。为了确保我们的网站按需传播，我们将创建一个自定义的“货币”过滤器来显示价格信息。

为了创建一个自定义模板过滤器，我们只需要创建一个 Python 函数定义，该函数接受一个值作为参数，并返回一个要在模板中显示的字符串。这个函数只需要位于一个名为 templatetags 的目录中，该目录位于我们项目的一个已安装应用中。请创建一个名为 catalog app 的目录，并在其中创建两个文件：__init__.py 和 catalog_filters.py。

第一个当然是必要的空文件，它只是将您的目录标识为 Python 包。

第二个将包含我们的代码。将以下内容添加到 catalog_filters.py 中：

第 4 章 ■ 购物车

from django import template

import locale

register = template.Library()

@register.filter(name='currency')

def currency(value):

try:

locale.setlocale(locale.LC_ALL,'en_US.UTF-8')

except:

locale.setlocale(locale.LC_ALL,'')

loc = locale.localeconv()

return locale.currency(value, loc['currency_symbol'], grouping=True)

我正在使用 Python 标准库中的一个非常有用的部分，称为 locale，它用于根据我们的代码设置的 locale 来格式化和显示货币值。前面的函数定义将使用逗号分隔千位数的美元值，并使用美元符号作为货币符号。我们使用装饰器使用 Python 装饰器语法将我们的过滤器注册到模板系统中，并将其命名为 currency。

我必须承认，在我发现 Python 中的 locale 模块之前，我花了大约半小时试图设计自己的自定义解决方案来解决这个问题。永远不要低估 Python 社区的创造力。请记住，如果您挖掘得足够深，您可能在网上找到解决您问题的方法。

■ **注意** locale 模块依赖于与您的操作系统配置的 locale。如果您遇到前面代码的问题，您可能需要采取明确的步骤在您的系统上设置这些。

在 Unix 系统上，您可能需要以 root 权限运行以下命令来配置 locale：locale-gen en_US.UTF-8。

为了在模板中使用过滤器，我们只需要在模板文件中加载它，在文件顶部添加以下代码行（但请确保它在*以下* extends 指令。这必须始终是第一位的！）: {% load catalog_filters %}

load 指令是 Django 模板中 Python 文件顶部 import 语句的等价物。它扫描在您的项目已安装应用列表中找到的所有 templatetags 子目录，并加载它找到的任何自定义模板标签或过滤器。

完成购物车页面后，返回到您的产品页面模板文件，并添加您的



新货币过滤器。您只需添加 {% load %} 指令并将过滤器添加到页面上显示的任何价格即可。

创建购物车页面

打开您的 CSS 文件，为您的购物车表格添加以下样式定义：

/* 购物车页面样式 */

table#shopping_cart {

width:100%;

border-collapse:collapse;

color:#616161;

}

h1,caption {

text-align:left;

font-size:x-large;

margin-bottom:15px;

color:Black;

}

th,td {

text-align:left;

padding:3px;

}

thead th {

color:White;

background-color:#616161;

}

tfoot th {

height:40px;

}

table#shopping_cart th.right, td.right {

text-align:right;

}

a.cart {

color:DarkOrange;

}

然后，打开您之前创建的购物车模板，并用以下标记替换其中的内容：

{% extends "catalog.html" %}

{% load catalog_filters %}

{% block content %}

<table summary="您的购物车" id="shopping_cart">

<caption>您的购物车</caption>

<thead>

<tr>

<th scope="col">产品</th>

<th scope="col">价格</th>

<th></th>

<th></th>

<th></th>

<th scope="col" class="right">总计</th>

</tr>

</thead>

<tfoot>

<tr>

<th class="right" colspan="5">

购物车小计：

</th>

<th class="right">

{{ cart_subtotal|currency }}

</th>

</tr>

{% if cart_items %}

<tr>

<th class="right" colspan="6">

<a href="/url/to/checkout/">立即结账</a>

</th>

</tr>

{% endif %}

</tfoot>

<tbody>

{% if cart_items %}

{% for item in cart_items %}

<tr>

<td>

<a href="{{ item.get_absolute_url }}" class="cart">

{{ item.name }}

</a>

</td>

<td>{{ item.price|currency }}</td>

<td class="right">

<form method="post" action="." class="cart">

<label for="quantity">数量:</label>

<input type="text" name="quantity" value="{{ item.quantity }}" id="quantity"

size="2" class="quantity" maxlength="5" />

<input type="hidden" name="item_id" value="{{ item.id }}" />

</td>

<td>

<input type="submit" name="submit" value="更新" />

</form>

</td>

<td>

<form method="post" action="." class="cart">

<input type="hidden" name="item_id" value="{{ item.id }}" />

<input type="submit" name="submit" value="删除"/>

</form>

</td>

<td class="right">{{ item.total|currency }}</td>

</tr>

{% endfor %}

{% else %}

<tr>

<td colspan="6" style="height:30px;">

您的购物车为空。

</td>

</tr>

{% endif %}

</tbody>

</table>

{% endblock %}

![](img/index-124_1.jpg)

第四章 购物车

此代码的缩进有些混乱，为了节省空间。您可以看到，我们正在使用我们新的货币过滤器函数定义来处理所有价格。在您开始尝试输入之前，先看看图 4-3，以便了解它应该是什么样子。

注意，对于每一行项目，我们都有两个表单，它们使用 POST 方法将数据发送回购物车页面。这意味着我们将处理这些请求，在我们的视图函数中，对吗？没错。

***图 4-3.** 我们的商品页面，带有准备购买的商品。

在模板和相应的样式就绪后，我们现在可以将注意力转向我们需要编写的最后一部分代码，即我们的视图代码和 cart.py 模块中的相应函数。

打开您的 views.py 文件，将 show_cart() 视图函数更改为以下内容：

def show_cart(request, template_name="cart/cart.html"):

if request.method == 'POST':

postdata = request.POST.copy()

if postdata['submit'] == 'Remove':

cart.remove_from_cart(request)

if postdata['submit'] == 'Update':

cart.update_cart(request)

cart_items = cart.get*cart*items(request)

page_title = 'Shopping Cart' cart_subtotal = cart.cart_subtotal(request)

return render_to_response(template_name, locals(),

context_instance=RequestContext(request))

最后，将以下四个函数定义添加到 cart.py 模块中，以便我们的视图代码实际上有一些相应的代码可以调用：

def get_single_item(request, item_id):

return get_object_or_404(CartItem, id=item_id, cart_id=*cart*id(request))

