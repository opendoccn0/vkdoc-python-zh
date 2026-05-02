# 新的产品视图，具有 POST 与 GET 检测

def show_product(request, product_slug, *template_name="catalog/product.html"* ):

p = get_object_or_404(Product, slug=product_slug)

categories = p.categories.all()

page_title = p.name

meta_keywords = p.meta_keywords

meta_description = p.meta_description

