# 文件：django/views/generic/edit.py
class BaseDeleteView(DeletionMixin, FormMixin, BaseDetailView):
"""
删除对象的基视图。
使用此基类需要子类化以提供响应混合。
"""
form_class = Form
def post(self, request, *args, **kwargs):
