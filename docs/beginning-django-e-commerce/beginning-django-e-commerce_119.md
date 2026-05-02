# 检查购物车表单是否是正确的表单类实例

self.failUnless(isinstance(cart_form, ProductAddToCartForm))

产品页面视图中返回的其他变量我们也可以在响应上下文中测试。例如，每个产品页面应该返回一个名为 product_reviews 的变量。测试这个变量稍微有点棘手。例如，以下代码将不起作用：

product_reviews = response.context[0]['product_reviews']

self.failUnless(product_reviews)

这将在我们确定我们为测试选择的产品至少有一个产品评论时起作用。然而，如果产品没有评论，则变量 product_reviews 将是一个空列表，这将导致前面的 failUnless()方法失败。此外，如果变量 product_reviews 从字典中缺失，则前面的代码的第一行将引发 KeyError 异常。

在响应上下文中测试变量存在的一个更好的方法是通过使用 Python 字典上可用的 get()函数来检查它们是否存在，如果对象不存在，则返回 Python 空值 None。然后，检查返回值是否不是 None：

product_reviews = response.context[0].get('product_reviews',None)

self.failIfEqual(product_reviews, None)

测试 ActiveProductManager

我们对代码的一个假设是，非活动分类和产品不会返回到用户界面。我们可以通过尝试加载一个非活动产品并检查 Django 是否返回 404 页面未找到错误来简单地测试这一点。

将以下类添加到测试文件中并重新运行你的测试。请记住，确保你之前创建的 initial_data.json 固定文件中至少有一个产品设置为非活动状态：

class ActiveProductManagerTestCase(TestCase):

def setUp(self):

self.client = Client()

def test_inactive_product_returns_404(self):

""" 测试非活动产品返回 404 错误 """

inactive_product = Product.objects.filter(is_active=False)[0]

inactive_product_url = inactive_product.get_absolute_url()

