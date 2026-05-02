# 需要将 min_value 连接到包含 %s 的 error_text

第 14 章 ■ DJANGO 测试

error_text = unicode(ProductAddToCartForm.

base_fields['quantity'].error_messages['min_value'])

min_value = ProductAddToCartForm.base_fields['quantity'].min_value

expected_error = error_text % min_value

self.assertFormError(response, "form", "quantity", [expected_error])

def test_add_product_invalid_quantity(self):

product_url = self.product.get_absolute_url()

postdata = {'product_slug': self.product.slug, 'quantity': 'bg' }

response = self.client.post(product_url, postdata )

expected_error = unicode(ProductAddToCartForm.

base_fields['quantity'].error_messages['invalid'])

self.assertFormError(response, "form", "quantity", [expected_error])

assertFormError() 接收 POST 请求的响应对象，我们视图中表单的名称，我们期望出现错误的字段名称，最后是一个包含预期错误信息的 Python 列表。需要注意的是，为了不重复自己，我们实际上会去表单类的名称，并提取出我们期望表单在提交时抛出的错误。然后，我们只需检查响应中该表单和字段中是否存在该特定错误。

测试结账表单

接下来，我们将为网站的一个重要方面编写一些测试：结账流程。我不会详细讲解结账，但我们将快速查看如何检查表单字段上的错误，而无需按名称列出每个字段。虽然检查像“添加到购物车”这样的小表单上的特定字段上的错误很好，该表单只包含一个数量字段，但我们真的希望能够检查所有字段是否都经过了验证，而无需为每个字段硬编码一个检查。这很容易做到。

在我们开始编写结账测试之前，还有一个最后的重要点需要记住：用户需要至少在购物车中有一个项目才能成功访问结账页面。否则，网站将把他们重定向回购物车页面。因此，作为基本 setUp() 方法的一部分，我们需要创建一个包含购物车中项目的 Client 实例。

在你的结账目录中，将以下测试类添加到 tests.py：

from django.test import TestCase, Client

from django.core import urlresolvers

from ecomstore.checkout.forms import CheckoutForm

from ecomstore.checkout.models import Order, OrderItem

from ecomstore.catalog.models import Category, Product

from ecomstore.cart import cart

from ecomstore.cart.models import CartItem

import httplib

class CheckoutTestCase(TestCase):

def setUp(self):

self.client = Client()

home_url = urlresolvers.reverse('catalog_home')

self.checkout_url = urlresolvers.reverse('checkout')

self.client.get(home_url)

