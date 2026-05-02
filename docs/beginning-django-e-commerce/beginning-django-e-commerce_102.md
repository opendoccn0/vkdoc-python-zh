# 检查响应的状态码是否成功

self.assertEqual(response.status_code, httplib.OK)

setUp() 方法可以包含断言和测试失败的代码。为了说明这一点，让我们添加一些代码来测试确保用户未认证。我们可以通过查看他们的会话数据来检查这一点。认证用户将在他们的会话字典中有一个名为 *auth*user_id 的条目，而匿名用户则还没有。我们可以通过从 Django auth 模块中获取 SESSION_KEY 常量来检索它：

from django.contrib.auth import SESSION_KEY

class NewUserTestCase(TestCase):

def setUp(self):

self.client = Client()

logged_in = self.client.session.has_key(SESSION_KEY)

self.assertFalse(logged_in)

setUp() 方法在类中的每个测试方法之前运行。为了说明这一点，以下测试类将成功运行而没有任何失败：

class ExampleTestCase(TestCase):

def setUp(self):

self.my_value = 1

def test_setup_method(self):

self.my_value = 0

def test_setup_method_2(self):

self.assertEqual(self.my_value, 1)

self.failIfEqual(self.my_value, 0)

如果在运行 setUp() 方法的过程中，测试运行器在代码中遇到任何失败或异常，则测试将返回错误响应，并假定测试已失败。还有一个相应的 tearDown() 方法，它在所有测试方法之后运行，用于对您不需要的数据执行任何清理操作。

现在，请再次为 catalog 应用运行测试，以确保这些少量添加正确断言而没有出现任何意外问题。

使用固定值管理测试状态

现在让我们测试一些其他页面，这些页面可能比主页复杂得多。让我们添加一个测试方法来导航到活动分类页面。在您的 tests.py 文件中添加此方法：

from ecomstore.catalog.models import Category

class NewUserTestCase(TestCase):

... 代码省略 ...

def test_view_category(self):

category = Category.active.all()[0]

category_url = category.get_absolute_url()

