# 加载默认的 Django 404 模板文件名称

django_404_template = page_not_found.func_defaults[0]

response = self.client.get(inactive_product_url)

第 14 章 ■ DJANGO 测试

self.assertTemplateUsed(response, django_404_template)

self.assertTemplateNotUsed(response, template_name)

在此处需要注意的一点是，我们无法测试 404 页面的 HTTP 状态码，因为当 Django 提供我们自定义的“页面未找到”页面时，它实际上使用的是 HTTP 状态码 200 而不是 404。因此，为了测试未激活的产品没有被加载，我们正在使用模板断言方法来检查行为。

产品目录模型测试

现在我们已经测试了一些接口的基本部分，让我们回到模型级别，并编写一些测试来检查我们模型类的配置。为您的模型创建 TestCase 类非常简单，因此您的测试代码应该为您的项目中定义的每个模型都有一个 TestCase 类。

编写单元测试以检查 Web 项目中的模型通常涉及编写测试来检查给定模型的创建、更新和删除操作。这些测试可以非常简单地进行定义。例如，当编写一个用于测试 Product 模型的测试类时，您只需检查在创建和删除操作前后数据库中产品的总数，确保每种情况下计数分别增加或减少一个。或者，您可以通过调用 save() 方法对模型实例进行更新，然后检查确保这些更改实际上已存储。

编写这些简单的测试来检查模型类的 CRUD 操作非常简单。您只需编写测试方法，这些方法练习您在本书其余部分使用过的 Django ORM 技巧。在我看来，对这些类型的测试是确保 Django 正在执行其应有的操作，而不是测试您为项目编写的特定代码。因此，我不会在本书中包含任何这些测试。

我们可以测试更多有趣的事情，以检查我们编写的代码。例如，在 Product 模型上，我们定义了一个名为 sale_price() 的模型方法，该方法将在模型上指定旧价格且大于价格字段时返回价格。这正是我们在编写测试类时应测试的逻辑类型。

在您的 catalog/tests.py 文件中，为 Product 模型添加以下测试类：

from decimal import Decimal

class ProductTestCase(TestCase):

def setUp(self):

self.product = Product.active.all()[0]

self.product.price = Decimal('199.99')

self.product.save()

self.client = Client()

def test_sale_price(self):

self.product.old_price = Decimal('220.00')

self.product.save()

self.failIfEqual(self.product.sale_price, None)

self.assertEqual(self.product.sale_price, self.product.price)

def test_no_sale_price(self):

self.product.old_price = Decimal('0.00')

self.product.save()

self.failUnlessEqual(self.product.sale_price, None)

第 14 章 ■ DJANGO 测试

这定义了一个 setup() 方法，它为我们检索一个活动产品以供我们在所有测试方法中使用，并设置一个默认价格。在这种情况下，产品的实际价格并不重要；我们只需将其设置为一些有助于我们编写测试的值。测试方法检查 sale_price() 方法在旧价格小于价格字段时返回 None 值，并且当存在旧价格大于价格时，返回的价格与价格字段匹配。

我们还可以检查 Product 模型类上的其他方法。还有一个 __unicode__() 方法，它应该返回产品的名称，以及 get_absolute_url() 方法，对于活动产品，它应该返回一个有效的产品页面。将以下两个测试方法添加到 ProductTestCase 类中：

def test_permalink(self):

url = self.product.get_absolute_url()

response = self.client.get(url)

self.failUnless(response)

self.assertEqual(response.status_code, httplib.OK)

def test_unicode(self):

self.assertEqual(self.product.__unicode__(), self.product.name)

后两个案例相当直观。为 Category 模型类编写测试类类似，而且相当简单：

class CategoryTestCase(TestCase):

def setUp(self):

self.category = Category.active.all()[0]

self.client = Client()

def test_permalink(self):

url = self.category.get_absolute_url()

response = self.client.get(url)

self.failUnless(response)

self.failUnlessEqual(response.status_code, httplib.OK)

def test_unicode(self):

self.assertEqual(self.category.__unicode__(), self.category.name)

我们还可以在模型级别检查任何预期的验证。截至本书编写时，Django 在模型级别不提供验证，但我们仍然可以在我们的应用程序中在模型级别测试一些非常基本的事情。例如，查看产品模型，我们知道如果没有在外键字段中设置有效的产品或用户，我们无法保存 ProductReview 实例。尝试在没有对应产品的孤儿产品评论上保存将引发 IntegrityError。为了测试这一点，我们可以在调用 save() 方法尝试保存无效实例后断言错误被引发：

from ecomstore.catalog.models import ProductReview, Product

from django.db import IntegrityError

class ProductReviewTestCase(TestCase):

def test_orphaned_product_review(self):

pr = ProductReview()

self.assertRaises(IntegrityError, pr.save)

第 14 章 ■ DJANGO 测试

ProductReview 模型定义中有几个字段设置了默认值：is_approved 和 rating。只要我们提供一个包含产品和用户的评论，保存应该成功，并且这两个字段应包含在模型字段上定义的默认值。为了确保这一点，我们可以创建一个新的评论，遍历模型上的所有字段，并检查具有默认值的字段是否回退到提供的默认值：

from django.contrib.auth.models import User

class ProductReviewTestCase(TestCase):



