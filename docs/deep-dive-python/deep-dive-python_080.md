# 文件：django/views/generic/edit.py
class DeletionMixin:
"""提供删除对象的能力。”
success_url = None
def delete(self, request, *args, **kwargs):
"""
在获取的对象上调用 delete() 方法，然后重定向到成功 URL。
"""
self.object = self.get_object()
success_url = self.get_success_url()
self.object.delete()
return HttpResponseRedirect(success_url)
