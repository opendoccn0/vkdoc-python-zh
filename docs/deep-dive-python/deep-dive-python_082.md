# 文件：django/views/generic/edit.py
class FormMixin(ContextMixin):
"""提供在请求中显示和处理表单的方法。”
initial = {}
form_class = None
success_url = None
prefix = None
def get_initial(self):
"""返回用于此视图的表单的初始数据。”
return self.initial.copy()
def get_prefix(self):
"""返回用于表单的前缀。”
return self.prefix
def get_form_class(self):
"""返回要使用的表单类。”
return self.form_class
def get_form(self, form_class=None):
"""返回用于此视图的表单实例。”
if form_class is None:
form_class = self.get_form_class()
return form_class(**self.get_form_kwargs())
def get_form_kwargs(self):
"""返回用于实例化表单的关键字参数。”
kwargs = {
"initial": self.get_initial(),
"prefix": self.get_prefix(),
}
if self.request.method in ("POST", "PUT"):
kwargs.update(
{
"data": self.request.POST,
"files": self.request.FILES,
}
)
return kwargs
def get_success_url(self):
"""返回处理有效表单后重定向到的 URL。”
if not self.success_url:
raise ImproperlyConfigured("没有要重定向的 URL。提供 success_url。")
return str(self.success_url)  # success_url 可能是延迟的
...
```

*父类 3—BaseDetailView*：显示单个对象的基类。它从两个父类继承。

```
