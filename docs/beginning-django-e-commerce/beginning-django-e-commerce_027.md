# 返回当前用户购物车中的所有商品

def get*cart*items(request):

return CartItem.objects.filter(cart_id=*cart*id(request))

