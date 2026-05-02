# 在此处运行更多代码。

当我们尝试将我们的请求打开到 Google Checkout 时，我们预计会出现几种可能的异常：HTTPError 和 URLError。我们需要检查负责连接到 Google Checkout 的代码块，以检查这两种类型的异常，并按此顺序引发它们。最后，在我们的实际请求到 Google 时，我们将附加到我们的请求中的一个头信息需要是一个 base64 编码的字符串。虽然这不应该特别令人畏惧，下面是编码字符串的代码：

3 http://docs.python.org/library/xml.etree.elementtree.html

![](img/index-139_1.jpg)

第五章 ■ 网站结账与订单

import base64

encoded_string = base64.encodestring(my_string)

让我们回到用户友好的 Google Checkout 商户主页，并开始将这些组件组合起来。

您的 Google 商户 ID 和密钥

在我们开始编写代码之前，我们需要将一些东西放入我们的项目中。当我们使用 Google Checkout 注册我们的沙盒账户时，我们得到了两样东西：一个商户 ID 和一个商户密钥。如果您点击页面顶部的“设置”选项卡，然后点击页面左侧的“集成”链接，您就可以找到这两样东西，如图 5-2 所示。

***图 5-2.** 您的 Google 商户 ID 和密钥。请保密密钥！*

打开此页面后，打开您的 settings.py 模块，并向其中添加以下行：

GOOGLE_CHECKOUT_MERCHANT_ID = '在此处输入您的 ID'

GOOGLE_CHECKOUT_MERCHANT_KEY = '在此处输入您的密钥'

GOOGLE_CHECKOUT_URL = 'https://sandbox.google.com/checkout/api/v2/merchantCheckout/Merchant/' + GOOGLE_CHECKOUT_MERCHANT_ID

在 settings.py 文件中添加这些条目后，您现在可以编写与 Google Checkout 集成的必要代码。如果您有可能会更改的值，如商户密钥或 ID，或者与您的代码的逻辑流程或处理没有直接关系的值，您不想直接将这些值放在 Python 函数中。将这些值存储在配置文件中的常量中会更好。这样，以后如果这些值中的任何一个发生变化，您就不需要更新任何 checkout 包中的 Python 代码。您只需更新 settings.py 文件中的常量即可。

Python 属性装饰器

在我们实现结账之前，我还要指出最后一件事。看看以下代码，它访问了 CartItem 模型实例上的属性：

item = CartItem()

quantity = item.quantity

product = item.product

price = item.price()

第五章 ■ 网站结账与订单

最后一项看起来有点不合适。我们必须这样做，因为对 price 的调用实际上是对名为 price()的方法的调用，我们是在模型中定义的：def price(self):

return self.product.price

这仅仅是一种获取 CartItem 相关产品价格的方法。这有点奇怪，因为虽然 price()是一个方法，但直观上它更像是一个属性，就像模型中的其他字段一样。

我们可以在 price()方法定义上显式使用@property 装饰器，这样我们就可以像调用属性一样调用它。所以将方法更改为：

@property

def price(self):

return self.product.price

实际上使以下对模型实例的调用有效：

price = item.price

虽然这不是必需的，但这是一种很好的技巧，可以使代码更加一致和逻辑。请注意，属性是只读的，并且仅作为“获取器”属性。此外，这将破坏任何使用 item.price()方法语法的现有调用。如果我们现在更改它，这不会影响我们，因为我们调用此方法的唯一地方是在我们的模板中，在那里我们省略了方法调用中的括号。

因此，请将@property 装饰器添加到 CartItem 模型上的 total()、name()和 price()方法，以及 Product 模型上的 sale_price()方法。

创建结账应用

在您的项目 shell 中，创建一个名为 checkout 的新应用：

$ python manage.py startapp checkout

当然，您需要将此新应用添加到 settings.py 文件中的 INSTALLED_APPS：

'ecomstore.checkout',

在这个新应用中，我们将创建一个新文件，该文件将包含构建 XML 购物车并将购物车提交给 Google Checkout 的代码。创建一个名为 google_checkout.py 的文件，并向其中添加以下代码：

from xml.dom.minidom import Document

from xml.dom import minidom

from django.http import HttpRequest, HttpResponseRedirect

from urllib2 import Request, urlopen, HTTPError, URLError

import base64

from ecomstore.cart.models import CartItem

from ecomstore.cart import cart

from ecomstore import settings

def get_checkout_url(request):

redirect_url = ''

req = *create*google_checkout_request(request)

try:

response_xml = urlopen(req).read()

except HTTPError, err:

raise err

except URLError, err:

raise err

else:

redirect_url = *parse*google_checkout_response(response_xml)

return redirect_url

def *create*google_checkout_request(request):

url = settings.GOOGLE_CHECKOUT_URL

cart = *build*xml_shopping_cart(request)

req = Request(url=url,data=cart)

merchant_id = settings.GOOGLE_CHECKOUT_MERCHANT_ID

merchant_key = settings.GOOGLE_CHECKOUT_MERCHANT_KEY

key_id = merchant_id + ':' + merchant_key

authorization_value = base64.encodestring(key_id)[:-1]

req.add_header('Authorization', 'Basic %s' % authorization_value)

req.add_header('ContentType','application/xml; charset=UTF-8')

req.add_header('Accept','application/xml; charset=UTF-8')

return req

def *parse*google_checkout_response(response_xml):

redirect_url = ''

xml_doc = minidom.parseString(response_xml)

root = xml_doc.documentElement

node = root.childNodes[1]

if node.tagName == 'redirect-url':

redirect_url = node.firstChild.data

if node.tagName == 'error-message':

raise RuntimeError(node.firstChild.data)

return redirect_url

def *build*xml_shopping_cart(request):

doc = Document()

root = doc.createElement('checkout-shopping-cart')

root.setAttribute('xmlns', 'http://checkout.google.com/schema/2')

doc.appendChild(root)

shopping_cart = doc.createElement('shoppingcart')

root.appendChild(shopping_cart)

items = doc.createElement('items')

shopping_cart.appendChild(items)

cart_items = cart.get*cart*items(request)

for cart_item in cart_items:

item = doc.createElement('item')

items.appendChild(item)

第五章 ■ 网站结账与订单

item_name = doc.createElement('item-name')

item_name_text = doc.createTextNode(str(cart_item.name))

item_name.appendChild(item_name_text)

item.appendChild(item_name)

item_description = doc.createElement('item-description')

item_description_text = doc.createTextNode(str(cart_item.name))

item_description.appendChild(item_description_text)

item.appendChild(item_description)

unit_price = doc.createElement('unit-price')

unit_price.setAttribute('currency','USD')

unit_price_text = doc.createTextNode(str(cart_item.price))

unit_price.appendChild(unit_price_text)

item.appendChild(unit_price)

quantity = doc.createElement('quantity')

quantity_text = doc.createTextNode(str(cart_item.quantity))

quantity.appendChild(quantity_text)

item.appendChild(quantity)

checkout_flow = doc.createElement('checkout-flow-support')

root.appendChild(checkout_flow)

merchant_flow = doc.createElement('merchant-checkout-flow-support')

checkout_flow.appendChild(merchant_flow)

shipping_methods = doc.createElement('shipping-methods')

merchant_flow.appendChild(shipping_methods)

flat_rate_shipping = doc.createElement('flat-rate-shipping')

flat_rate_shipping.setAttribute('name','FedEx Ground')

shipping_methods.appendChild(flat_rate_shipping)

shipping_price = doc.createElement('price')

shipping_price.setAttribute('currency','USD')

flat_rate_shipping.appendChild(shipping_price)

shipping_price_text = doc.createTextNode('9.99')

shipping_price.appendChild(shipping_price_text)

return doc.toxml(encoding='utf-8')

我们编写的代码应该对您有意义。它可能有一英里半长，但真正长的是*build*xml_shopping_cart()函数，这是我们创建的用于在 XML 中构建购物车的 Python 代码块。购物车中的项目通过 Python for 循环逐个添加到 items 元素中，该循环遍历所有购物车项目并为每个项目构建一个子 item 元素。

请注意，我们在 XML 购物车中添加了一个运输选项：每个订单 9.99 美元的 FedEx Ground。用户将能够从您在 shipping-methods 元素中指定的选项中选择。在我们的情况下，我们只创建了一个选项，因此每个用户都将被迫选择此运输方法。

这可能不是您想要的，但创建一个包含您希望向客户提供的不同运输类型的 ShippingOptions 模型的操作非常简单，并使用第二个 for 循环将其添加到 XML 中。

其他函数是负责将请求提交给 Google Checkout 并解析我们需要的 URL，将客户从 API 发送回我们的响应中转出的函数。我们创建了一个 Request 对象，它接受 Google Checkout API 的 URL 和购物车 XML 作为关键字参数。然后，在提交到 API 之前，我们在请求中添加三个头信息，详细说明了我们请求的授权、我们请求中的内容类型以及我们将接受的内容类型。

然后我们提交请求，使用 Python try 块。如果我们请求过程中没有遇到任何异常，我们将响应的内容读入一个名为 response_xml 的变量中。然后我们解析此请求以获取 Google Checkout 发送回我们的 URL。以下是我们返回的 XML 示例，其中包含 URL：

<?xml version="1.0" encoding="UTF-8"?>

<checkout-redirect

serial-number="981283ea-c324-44bb-a10c-fc3b2eba5707">

<redirect-url>

https://checkout.google.com/view/buy?o=shoppingcart&amp;shoppingcart=8572098456

</redirect-url>

</checkout-redirect>

如您所见，我们的代码仅解析了 redirect-url 节点中的文本。这是一个我们将其分配给名为 redirect_url 的变量的字符串，然后将其返回给调用函数的字符串。我们将在视图函数中使用此字符串将用户重定向到正确的 Google Checkout 页面。

如果我们从 Google 收到错误，我们将检测到 error-message 节点而不是 redirect-url，并将错误详情（位于 error-message 节点中）作为 RuntimeError 引发。

接下来，在您的项目 checkout 应用中创建一个名为 checkout.py 的文件，并添加以下代码行：

from ecomstore.checkout import google_checkout

def get_checkout_url(request):

return google_checkout.get_checkout_url(request)

这段简单的代码调用了我们在另一个 google_checkout.py 文件中创建的 get_checkout_url()函数，这是我们将在视图中调用的函数。这样，如果我们以后决定更改第三方订单处理器，或者当我们想让我们的客户在我们的网站上结账时，我们可以更改此函数而无需触及任何视图。

现在，我们需要回到购物车页面，在那里我们将在模板中添加“结账”按钮，并在购物车视图中添加逻辑来处理有人点击它。在您的 templates/cart 目录中，打开 cart.html 文件，并找到以下代码块，用于结账链接：

<a href="/url/to/checkout/">结账</a>

此链接仅在客户购物车中有项目时显示。修改此模板代码块，使其如下所示：

<form method="post" action=".">

<input type="hidden" name="submit" value="Checkout" />

<input type="image" name="Google Checkout" alt="通过 Google 快速结账"

src="http://sandbox.google.com/checkout/buttons/checkout.gif?merchant_id={{ merchant_id }}

&w=180&h=46&style=white&variant=text&loc=en_US" height="46" width="180" />

</form>

Google Checkout API 的使用条款之一是您必须在您的网站上显示许多 Google Checkout 按钮之一（它们基本上看起来都一样，但大小不同）作为“结账”按钮。我个人认为这不是一件坏事。（我开始听起来像经理了吗？）每当您出于任何原因即将将用户从您的网站上发送出去时，向他们提供一个 MASSIVE 视觉提示非常重要，这样他们就知道他们将离开您的网站。Google Checkout 按钮非常适合这个，我选择了最大的一个，这样它就可以清晰地显示，并清楚地表明按下该按钮将带他们去哪里。

请求“结账”按钮的图像需要将您的商户 ID 作为变量传递到购物车模板中，因此我们确保将其添加到视图中。

在您的购物车应用中，打开 views.py 文件，并更改 show_cart()函数，使其如下所示（我已将添加到文件中的代码用粗体表示）：




