# 文件：django/views/generic/detail.py
class BaseDetailView(SingleObjectMixin, View):
"""显示单个对象的基视图。”
def get(self, request, *args, **kwargs):
self.object = self.get_object()
context = self.get_context_data(object=self.object)
return self.render_to_response(context)
```

`BaseDeleteView` 类从三个父类继承，以获取和显示对象，获取删除确认，并从数据库执行实际的删除操作。

```
