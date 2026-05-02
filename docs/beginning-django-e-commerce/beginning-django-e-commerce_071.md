# 为每个购物车项创建订单项

oi = OrderItem()

oi.order = order

oi.quantity = ci.quantity

oi.price = ci.price # 现在使用 @property

oi.product = ci.product

oi.save()

