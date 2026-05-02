# 从购物车中删除单个项目

def remove_from_cart(request):

postdata = request.POST.copy()

item_id = postdata['item_id']

cart_item = get_single_item(request, item_id)

if cart_item:

cart_item.delete()



