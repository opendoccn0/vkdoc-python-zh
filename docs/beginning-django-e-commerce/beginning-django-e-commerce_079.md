# 获取匹配搜索文本的产品

def products(search_text):

words = *prepare*words(search_text)

products = Product.active.all()

results = {}

results['products'] = []

