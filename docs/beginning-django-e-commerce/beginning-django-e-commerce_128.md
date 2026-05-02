# 断言重定向到购物车页面 - 302 然后 200

购物车 _url = urlresolvers.reverse('show_cart')

self.assertRedirects(response, 购物车 _url, 状态代码=httplib.FOUND,

目标状态代码=httplib.OK)

