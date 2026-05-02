# self.failUnless(self.client.session.get(cart.CART_ID_SESSION_KEY,''))

def 测试添加产品(self):

数量 = 2

产品 _url = self.product.get_absolute_url()

response = self.client.get(产品 _url)

self.assertEqual(response.status_code, httplib.OK )

