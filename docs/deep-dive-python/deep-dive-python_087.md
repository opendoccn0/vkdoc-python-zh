# 使用 super() 与 ProcessFormView 结合会过于复杂。
self.object = self.get_object()
form = self.get_form()
if form.is_valid():
return self.form_valid(form)
else:
return self.form_invalid(form)
def form_valid(self, form):
success_url = self.get_success_url()
self.object.delete()
return HttpResponseRedirect(success_url)
```

在这里，子类从多个父类组合功能以实现所需的行为。

#### 多级继承

当一个类从一个类派生，而这个类又从一个类派生时，就发生了多级继承。这创建了一个继承链，每个级别都从上一个级别继承。

ORM 库 `SQLAlchemy` 利用多级继承来定义通用基类并为每个支持的数据库实现创建专门的子类。

方言是 SQLAlchemy 用于与各种数据库实现通信的系统。以下代码片段展示了如何使用多重继承来定义 MariaDB 方言，该方言用于通过库连接 MariaDB 数据库。

`Dialect` 作为接口，定义了子类应实现的所有可能的属性和方法：



```
