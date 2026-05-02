# 重写默认的 __init__ 方法以便我们可以设置请求

def __init__(self, request=None, *args, *kwargs):

self.request = request

super(ProductAddToCartForm, self).__init__(*args, *kwargs)

