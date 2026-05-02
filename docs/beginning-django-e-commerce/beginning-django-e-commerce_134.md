# 需要首先创建一个包含购物车的客户

self.item = CartItem()

product = Product.active.all()[0]

self.item.product = product

self.item.cart_id = self.client.session[cart.CART_ID_SESSION_KEY]

self.item.quantity = 1

self.item.save()

def test_checkout_page_empty_cart(self):

""" 空购物车应重定向到购物车页面 """

client = Client()

cart_url = urlresolvers.reverse('show_cart')

response = client.get(self.checkout_url)

self.assertRedirects(response, cart_url)

def test_submit_empty_form(self):

""" 空表单应在必填字段上引发错误 """

form = CheckoutForm()

response = self.client.post(self.checkout_url, form.initial)

for name, field in form.fields.iteritems():

value = form.fields[name]

if not value and form.fields[name].required:

error_msg = form.fields[name].error_messages['required']

self.assertFormError(response, "form", name, [error_msg])

查看最后一个测试方法：Django 表单的一个优点是你可以访问该表单实例上的所有字段。首先，我们将一个完全空的表单实例提交到结账页面。然后，我们遍历结账表单中的所有字段，如果它们没有值但根据表单定义是必填的，则通过提交表单断言引发了“必填”错误信息。

安全测试

安全性是任何网络应用程序的一个重要方面，就像我们网站的其他重要部分一样，我们应该对其进行测试。我们可以在测试类中添加一些非常简单的测试，以确保我们的网站正在执行基本的安全措施。

首先，任何用户输入在页面上显示时，我们都期望 Django 会转义模板变量标签中找到的任何 HTML，以消除跨站脚本攻击的可能性。我们可以通过添加一个简单的测试类来测试这一点，该类执行基本搜索并确保搜索文本以 HTML 编码的形式出现在结果页面上。在你的搜索应用中，将以下代码添加到 tests.py 文件：

from django.test import TestCase, Client

from django.core import urlresolvers

from django.utils import html

import httplib

class SearchTestCase(TestCase):

def setUp(self):

self.client = Client()

home_url = urlresolvers.reverse('catalog_home')

response = self.client.get(home_url)

self.failUnless(response.status_code, httplib.OK)

def test_html_escaped(self):

search_term = '<script>alert(xss)</script>'

search_url = urlresolvers.reverse('search_results')

search_request = search_url + '?q=' + search_term

response = self.client.get(search_request)

self.failUnlessEqual(response.status_code, httplib.OK)

escaped_term = html.escape(search_term)

self.assertContains(response, escaped_term)

在这里，我们执行了一个包含可怕的 <script></script> 标签的搜索词的搜索。在我们的测试方法中，我们使用 django.utils.html 模块中的 escape() 函数对搜索文本进行编码，然后检查结果模板是否包含编码后的文本，而不是渲染潜在的恶意标签。

我们还可以检查未由我们的 CSRF 中间件签名的表单数据 POST 请求失败。在本章前面，当我们编写添加产品到购物车的测试方法时，我们需要在我们的提交的 POST 数据中添加一个特殊条目，以便通过 CSRF 中间件的验证检查。出于安全目的，我们可以测试如果缺少这个特殊输入，向购物车添加项目的 POST 请求将失败安全检查。

在你的 CartTestCase 类中，添加以下方法以检查缺少验证输入字段时 POST 请求失败，并返回 HTTP 403 禁止错误状态码：

def CartTestCase(TestCase):

