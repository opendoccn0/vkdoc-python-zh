# 测试是否在响应中使用了 category.html 模板

self.assertTemplateUsed(response, template_name)

**# 测试分类页面是否包含分类信息**

**self.assertContains(response, category.name)**

**self.assertContains(response, category.description)**

现在我们已经涵盖了测试方法中使用的基本方法，让我们使用所有这些方法来编写一个简短的测试方法，以确保我们的产品视图工作正常。将以下方法放在你的测试类中：

def test_view_product(self):

""" 测试产品视图加载 """

product = Product.active.all()[0]

product_url = product.get_absolute_url()

url_entry = urlresolvers.resolve(product_url)

template_name = url_entry[2]['template_name']

response = self.client.get(product_url)

CHAPTER 14 ■ DJANGO 测试

self.failUnless(response)

self.assertEqual(response.status_code, httplib.OK)

self.assertTemplateUsed(response, template_name)

self.assertContains(response, product.name)

self.assertContains(response, product.description)

别忘了将 Product 模型添加到导入语句中，否则这不会工作！

■ **注意** 你的产品名称或描述可能包含 Django 在模板中渲染时会被转义的字符。我们将在本章后面编写搜索代码时看到如何在测试中解决这个问题。

你还会遇到一个与产品页面视图日志记录的错误。我们在第 9 章创建的 ProductView 模型用于跟踪客户查看的页面，它需要一个有效的 IP 地址...这是 Django 测试运行器在 Client 实例上不模拟的。因此，为了使我们的测试成功，我们需要在 stats.py 文件中的 log_product_view()函数中添加一些额外的逻辑：v.ip_address = request.META.get('REMOTE_ADDR')

**if not request.META.get('REMOTE_ADDR'):**

**v.ip_address = '127.0.0.1'**

v.user = None

测试类还可以包含其他仅作为测试方法辅助方法存在的方法。看看获取给定 URL 的模板文件名的代码行；执行此操作的代码可能在你的一些测试方法中重复。你可以通过简单地定义一个不以 test_ 开头的方法来创建此类方法，并使用 self 关键字从你的测试方法中调用它：

def get_template_name_for_url(self, url):

""" 获取 URL 的 template_name 参数 """

url_entry = urlresolvers.resolve(url)

return url_entry[2]['template_name']

测试类上的辅助方法也可以包含断言，如果断言失败，则会导致测试失败。然而，默认情况下，测试运行器不会调用它们。你必须从 setUp()或你的测试方法中显式调用它们才能运行。因此，通常最好的做法是将你的断言留在测试方法中，仅使用辅助方法来减少常见任务的重复。

响应对象还配备了上下文属性。这对于测试你期望出现在返回响应中的变量非常有用。例如，我们的产品视图函数应该在每个产品页面响应中返回一个名为 form 的变量。我们可以通过断言该变量包含在响应上下文中，并检查它是否是正确的表单类实例来测试这一点：

from ecomstore.catalog.forms import ProductAddToCartForm

