# 执行添加到购物车的 post 操作

cookie = self.client.cookies[settings.SESSION_COOKIE_NAME]

csrf_token = csrf.middleware.*make*token(cookie.value)

postdata = {'product_slug': self.product.slug,

'quantity': 数量,

'csrfmiddlewaretoken': csrf_token }

response = self.client.post(产品 _url, postdata )

