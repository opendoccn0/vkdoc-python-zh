# 其他代码在此处

def 测试产品评论默认值(self):

用户 = User.objects.all()[0]

产品 = Product.active.all()[0]

pr = ProductReview(user=用户, 产品=产品)

pr.save()

for 字段 in pr._meta.fields:

if 字段.has_default():

self.assertEqual(pr.__dict__[字段.name], 字段.default)

请注意，为了确保此代码能够无错误地运行，您需要确保为您的站点创建一些固定数据。我们可以将 Django auth 应用程序的数据导出到我们自己的应用程序的 fixtures 子目录中，以便至少有一个 User 实例存在于数据库中，以便测试运行器。尽管我们目前只测试目录应用程序，但在测试运行器开始运行测试之前，会加载所有应用程序的固定数据。因此，要将 auth 数据和用户登录信息导出到我们项目的 accounts 目录中的 accounts/fixtures 目录，请使用以下命令：$ mkdir accounts/fixtures

$ python manage.py dumpdata auth --indent=2 > accounts/fixtures/initial_data.json

您应该为您的每个模型创建一个 TestCase 子类，并测试其特定于应用程序的逻辑。您应该关注的是通过用户界面公开的模型的部分。一旦您从模型类创建了一个 Django ModelForm，那么您就想开始测试该表单实例是否强制执行所有这些规则。如果您的模型之间存在关系，或者任何字段是必需的，则在调用实例的 save() 时测试 IntegrityError 异常。

测试表单和购物车

现在我们知道用户可以无技术困难地到达产品页面，让我们测试一下客户是否可以将产品添加到他们的购物车中。在这个简单的操作中实际上有很多事情要做。用户正在提交一个包含非常基本数据的表单，并通过 POST 请求将数据提交到我们需要验证的产品页面。如果数据有效，那么我们需要创建新的购物车项并将用户重定向到购物车页面。

让我们看看模拟一个成功的添加到购物车操作，以及测试我们对该过程的前后期望。在您的购物车应用程序中，将以下测试代码添加到 tests.py：

from ecomstore.catalog.models import Product

from ecomstore.cart.models import CartItem

from ecomstore.cart import cart

第 14 章 ■ DJANGO 测试

from django.test import TestCase, Client

from django.core import urlresolvers

from django.db import IntegrityError

from django.contrib import csrf

from django.conf import settings

import httplib

class 购物车 TestCase(TestCase):

def setUp(self):

self.client = Client()

self.product = Product.active.all()[0]

def 测试*购物车*id(self):

home_url = urlresolvers.reverse('catalog_home')

self.client.get(home_url)

