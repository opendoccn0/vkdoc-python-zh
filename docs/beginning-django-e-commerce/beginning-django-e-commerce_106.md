# 检查数据

self.assertEqual(Product.objects.all().count(),0)

def test_products_exist(self):

self.assertTrue(Product.objects.all().count() > 0)

Fixtures 也可以在每个测试类中指定，通过将 fixture 文件名列表传递到测试类的 fixtures 属性。以下将扫描项目的 fixtures 目录以查找具有这些名称的任何 fixture 文件：class MyTestCase(TestCase):

**fixtures = ['products', 'categories']**

def test_something(self):

