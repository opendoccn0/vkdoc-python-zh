# 更新单个项目的数量

def update_cart(request):

postdata = request.POST.copy()

item_id = postdata['item_id']

quantity = postdata['quantity']

cart_item = get_single_item(request, item_id)

if cart_item:

if int(quantity) > 0:

cart_item.quantity = int(quantity)

cart_item.save()

else:

remove_from_cart(request)

