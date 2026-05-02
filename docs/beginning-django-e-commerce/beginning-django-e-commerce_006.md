# Uncomment the next line to enable the admin:
(r'^admin/', include(admin.site.urls)),

做出这些更改后，你只需要告诉你的 Django 项目你想要通过管理界面可用的模型，我们将在下一节中这样做。

产品和类别管理员

将你的模型注册到管理站点需要我们创建一个新文件，在你的目录应用程序目录中，命名为 admin.py。现在创建这个文件，并向其中添加以下代码。我们很快就会分析这段代码：

from django.contrib import admin
from ecomstore.catalog.models import Product, Category
from ecomstore.catalog.forms import ProductAdminForm
class ProductAdmin(admin.ModelAdmin):
form = ProductAdminForm
