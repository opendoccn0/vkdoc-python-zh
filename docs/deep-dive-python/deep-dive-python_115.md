# 将一些内容作为局部变量来避免重复的全局查找
cls = self.__class__
opts = self._meta
_setattr = setattr
...
def __str__(self):
return "%s object (%s)" % (self.__class__.__name__, self.pk)
def __eq__(self, other):
if not isinstance(other, Model):
return NotImplemented
if self._meta.concrete_model != other._meta.concrete_model:
return False
my_pk = self.pk
if my_pk is None:
return self is other
return my_pk == other.pk
def __hash__(self):
if self.pk is None:
raise TypeError("没有主键值的模型实例是不可哈希的")
return hash(self.pk)
```

在 Django 模型类中，`__hash__` 方法用于计算模型实例的哈希值。模型实例存储来自 SQL 表的单行数据。

哈希值是根据模型实例的主键（`pk`）计算的。如果模型实例没有主键，将引发 `TypeError`，表示没有主键值的模型实例是不可哈希的。使用 pk 也确保每个模型实例都有一个唯一的哈希值（因为主键在数据库行之间是唯一的）。

## `__contains__`, `__getitem__`, 和 `__setitem__`: 成员检查和项目访问

`__contains__` 方法允许使用 `in` 关键字进行自定义的成员测试行为，使我们能够定义检查项目是否存在于容器中的检查。

`__getitem__` 方法定义了如何使用索引语法（例如，`obj[key]`）从容器中检索项目，而 `__setitem__` 方法允许我们使用索引语法在容器中定义项目设置行为。在这里，`key` 可以是一个单独的索引或一个切片。

*Scrapy* 使用这些双下划线来修改其 `CaselessDict` 的行为，这是一个自定义字典子类，用于使键不区分大小写：

```
