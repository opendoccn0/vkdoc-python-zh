# 断言最新的购物车项是正确的产品

self.failUnlessEqual(最后一项.product, self.product)

def get*购物车*项计数(self):

购物车 _id = self.get*购物车*id()

return CartItem.objects.filter(购物车 _id=购物车 _id).count()

def get*购物车*id(self):

return self.client.session.get(cart.CART_ID_SESSION_KEY)

查看 test_add_product() 方法。您会注意到，在我们实际向产品页面发送 POST 请求并期望成功之前，我们必须添加隐藏输入以确保表单有效。在第 12 章，我们向我们的项目添加了一个中间件类，以帮助减少跨站请求伪造攻击的可能性。这确保了我们通过带有表单的网站发出的每个 POST 请求都经过检查，以确保请求有效，通过检查它是否在名为 csrfmiddlewaretoken 的隐藏表单输入中具有有效的哈希值。因为我们手动生成 POST 数据，所以我们需要手动生成此值并将其添加到字典中。

这个过程很简单。我们首先使用设置模块中的值从测试客户端的会话中检索 cookie。请注意，在这种情况下，我们是从 django.conf 导入设置，而不是从我们的项目根目录导入。然后，我们调用 CSRF 中间件类的 *make*token() 函数，传入 cookie 值。我们只需将此调用的返回值添加到 POST 请求的数据中。如果您从表单中省略此值，您的 HTTP 状态代码将不会是您期望的 200 OK，而将是一个 403 禁止错误。

现在我们已经涵盖了购物车中成功的添加，让我们看看当用户提交表单时可能会出错的事情列表。数量可能为空，或者它可能包含一个无效的整数值。我们很容易添加一些测试方法到我们的类中，以检查这些错误：

from ecomstore.catalog.forms import ProductAddToCartForm

class 购物车 TestCase(TestCase):

