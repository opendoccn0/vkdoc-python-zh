# 其他测试方法在此处

def 测试添加产品空数量(self):

产品 _url = self.product.get_absolute_url()

postdata = {'product_slug': self.product.slug, 'quantity': '' }

response = self.client.post(产品 _url, postdata )

expected_error = unicode(ProductAddToCartForm.

base_fields['quantity'].error_messages['required'])

self.assertFormError(response, "form", "quantity", [expected_error])

def 测试添加产品零数量(self):

产品 _url = self.product.get_absolute_url()

postdata = {'product_slug': self.product.slug, 'quantity': 0 }

response = self.client.post(产品 _url, postdata )



