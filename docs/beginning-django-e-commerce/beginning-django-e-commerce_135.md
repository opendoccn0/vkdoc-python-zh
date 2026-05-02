# 其他测试方法

def test_add_to*cart*fails_csrf(self):

quantity = 2

product_url = self.product.get_absolute_url()

response = self.client.get(product_url)

self.assertEqual(response.status_code, httplib.OK )

