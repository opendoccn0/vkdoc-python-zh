# 检查产品页面响应中是否有购物车表单

cart_form = response.context[0]['form']

self.failUnless(cart_form)

