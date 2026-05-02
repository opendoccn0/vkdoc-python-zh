# 文件：django/contrib/admin/options.py
class ModelAdmin(BaseModelAdmin):
def get_form(self, request, obj=None, change=False, **kwargs):
"""
返回用于 admin 添加视图的 Form 类。这由 add_view 和 change_view 使用。
"""
...
