# 为现在仅接受 GET 和 POST 的浏览器添加支持。
def post(self, request, *args, **kwargs):
return self.delete(request, *args, **kwargs)
def get_success_url(self):
if self.success_url:
return self.success_url.format(**self.object.__dict__)
else:
raise ImproperlyConfigured("没有要重定向的 URL。提供 success_url。")
```

*父类 2—FormMixin*：帮助显示表单的基类。

```
