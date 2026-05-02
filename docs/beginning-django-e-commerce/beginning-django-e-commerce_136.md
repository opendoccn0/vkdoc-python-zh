# 执行添加到购物车的 post 操作

postdata = {'product_slug': self.product.slug,

'quantity': quantity }

response = self.client.post(product_url, postdata )



