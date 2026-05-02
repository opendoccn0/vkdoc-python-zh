# 从存储的搜索中获取常用词

common_words = frequent_search_words(request)

from ecomstore.search import search

matching = []

for word in common_words:

results = search.products(word).get('products',[])

for r in results:

if len(matching) < PRODUCTS_PER_ROW and not r in matching:

matching.append(r)

return matching

def frequent_search_words(request):

