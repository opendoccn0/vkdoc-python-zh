# 生成分页对象

paginator = Paginator(matching,

settings.PRODUCTS_PER_PAGE)

try:

results = paginator.page(page).object_list

except (InvalidPage, EmptyPage):

results = paginator.page(1).object_list

