# …等等…

所以如果收到一个 POST 请求，我们假设有人刚刚尝试将我们的产品添加到购物车，然后，嗯…添加它，并将他们发送到购物车页面。如果它只是一个无聊的旧 GET，那么我们就做现在视图所做的事情，并显示产品页面。这个过程可能很难理解，因为你在第一次尝试时跳过了一大块，所以整个过程看起来并不线性。

现在不要担心将此代码添加到你的视图中。我们稍后会处理它。

第四章 ■ 购物车

整合所有内容

好吧，现在，为了使我们的“添加到购物车”表单工作，以便您可以开始测试您的代码，我们必须跳来跳去，同时一次性实现许多小事情。如果您到目前为止一直在浏览本章的其余部分，请坐直身体并注意听。这不会花很长时间。

让我们先快速设置购物车应用的 URL，以及一个用于在添加到购物车后显示的虚拟“购物车”模板。打开根目录中的 urls.py 文件，并将以下行添加到您的模式元组中：

(r'^cart/', include('cart.urls')),

然后在您的购物车应用中创建一个 urls.py 文件，并将以下代码添加到其中：

from django.conf.urls.defaults import *

urlpatterns = patterns('ecomstore.cart.views',

(r'^$', 'show_cart', {'template_name': 'cart/cart.html'}, 'show_cart'),

)

现在，我们需要为这个 URL 创建一个模板，以免在第二章末尾出现 TemplateNotFound 异常。我们传递一个名为 template_name 的变量，就像在上章中一样，以指定购物车页面将使用的模板。

在您的项目模板目录中，创建一个 cart 子目录和一个 cart.html 文件，其中包含以下简单的代码：

{% extends "catalog.html" %}

{% block content %}

<h1>购物车页面在这里</h1>

购物车项目数量：{{ cart_item_count }}

{% endblock %}

最后，在 views.py 中创建视图函数：

from django.shortcuts import render_to_response

from django.template import RequestContext

from ecomstore.cart import cart

def show_cart(request, template_name="cart/cart.html"):

cart_item_count = cart.cart_item_count(request)

page_title = '购物车'

return render_to_response(template_name, locals(), context_instance=RequestContext(request))

它还远未完成，但现在，当我们添加“添加到购物车”功能时，它至少有一个地方可以去。现在，我们将创建我们之前提到过的所有有趣的购物车函数。

使用您的项目购物车应用目录，创建一个新文件，并将其命名为 cart.py。将以下代码添加到该文件中：

from ecomstore.cart.models import CartItem

from ecomstore.catalog.models import Product

from django.shortcuts import get_object_or_404

from django.http import HttpResponseRedirect

import decimal # 目前不需要但以后会用到

import random

CART_ID_SESSION_KEY = 'cart_id'



