# 添加到购物车…创建绑定表单

postdata = request.POST.copy()

form = ProductAddToCartForm(request, postdata)

