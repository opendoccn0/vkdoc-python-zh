# 从结账模块返回 URL

def get_checkout_url(request):

return urlresolvers.reverse('checkout')

def process(request):

