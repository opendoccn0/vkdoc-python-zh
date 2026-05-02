# 文件：lib/sqlalchemy/dialects/mysql/mariadb.py
class MariaDBDialect(MySQLDialect):
is_mariadb = True
supports_statement_cache = True
supports_native_uuid = True
_allows_uuid_binds = True
name = "mariadb"
preparer = MariaDBIdentifierPreparer
colspecs = util.update_copy(MySQLDialect.colspecs, {Uuid: _MariaDBUUID})
def initialize(self, connection):
super().initialize(connection)
self.supports_native_uuid = (
self.server_version_info is not None
and self.server_version_info >= (10, 7)
)
def loader(driver):
dialect_mod = __import__(
"sqlalchemy.dialects.mysql.%s" % driver
).dialects.mysql
...
```
`MariaDBDialect`从`MySQLDialect`中覆盖了很少的方法和属性，因为它们共享许多共同的行为。

### 方法解析顺序

方法解析顺序（MRO）指定了在执行方法或访问属性时搜索基类的顺序。类的 MRO 是一个有序的类列表（包括子类及其超类），用于在子类对象中考虑方法调用和属性查找。

可以使用类的`__mro__`属性和`mro`方法来获取其方法解析顺序。用于 MRO 计算的算法遵循以下规则：

1.  类总是先于其父类。
2.  父类的顺序被保留（如它们出现在子类定义中）。

下面的代码片段展示了在多重继承的情况下 MRO 的计算：

```
class A:
def method1(self):
print("A")
def method2(self):
print("A")
def method3(self):
print("A")
class B(A):
def method1(self):
print("B")
class C(A):
def method1(self):
print("C")
def method2(self):
print("C")
class D(B, C):
pass
d = D()
print(D.mro())
