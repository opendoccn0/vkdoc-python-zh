# 其他测试方法

def test_view_category(self):

category = Category.active.all()[0]

category_url = category.get_absolute_url()

...



