# ... 在 initialize()中可能更新为 True，适用于 MySQL 8+
...
supports_comments = True
inline_comments = True
default_paramstyle = "format"
colspecs = colspecs
cte_follows_insert = True
statement_compiler = MySQLCompiler
ddl_compiler = MySQLDDLCompiler
type_compiler_cls = MySQLTypeCompiler
ischema_names = ischema_names
preparer = MySQLIdentifierPreparer
is_mariadb = False
_mariadb_normalized_version_info = None
...
def __init__(
self,
json_serializer=None,
json_deserializer=None,
is_mariadb=None,
**kwargs,
):
kwargs.pop("use_ansiquotes", None)  # 旧版
default.DefaultDialect.__init__(self, **kwargs)
self._json_serializer = json_serializer
self._json_deserializer = json_deserializer
self._set_mariadb(is_mariadb, None)
def get_isolation_level_values(self, dbapi_conn):
return (
"SERIALIZABLE",
"READ UNCOMMITTED",
"READ COMMITTED",
"REPEATABLE READ",
)
def set_isolation_level(self, dbapi_connection, level):
cursor = dbapi_connection.cursor()
cursor.execute(f"SET SESSION TRANSACTION ISOLATION LEVEL {level}")
cursor.execute("COMMIT")
cursor.close()
...
```
MariaDB 数据库是 MySQL 的一个分支，因此其方言基于`MySQLDialect`构建，并根据需要覆盖行为：

```
