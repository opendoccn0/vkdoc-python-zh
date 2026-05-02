# 文件：lib/sqlalchemy/engine/interfaces.py
class Dialect(EventTarget):
"""定义特定数据库和 DB-API 组合的行为。
任何与数据库相关的元数据定义、SQL 查询生成、执行、结果集处理或其他任何在不同数据库之间有所不同的方面，都在 Dialect 的一般类别下定义。
Dialect 充当其他特定数据库对象实现（包括 ExecutionContext、Compiled、DefaultGenerator 和 TypeEngine）的工厂。
.. note:: 第三方方言不应直接继承自 :class:`.Dialect`。
         相反，应继承自 :class:`.default.DefaultDialect` 或其子类。
"""
CACHE_HIT = CacheStats.CACHE_HIT
CACHE_MISS = CacheStats.CACHE_MISS
CACHING_DISABLED = CacheStats.CACHING_DISABLED
NO_CACHE_KEY = CacheStats.NO_CACHE_KEY
NO_DIALECT_SUPPORT = CacheStats.NO_DIALECT_SUPPORT
dispatch: dispatcher[Dialect]
name: str
"""从 DBAPI 中立的视角识别方言的名称（例如 'sqlite'）
"""
driver: str
"""识别方言 DBAPI 的名称"""
dialect_description: str
dbapi: Optional[ModuleType]
"""对 DBAPI 模块对象的引用。
SQLAlchemy 方言使用 classmethod :meth:`.Dialect.import_dbapi` 导入 DBAPI 模块。
其理由是，任何方言模块都可以导入并用于生成 SQL 语句，而无需安装实际的 DBAPI 驱动程序。
只有在使用 :func:`.create_engine` 构造 :class:`.Engine` 时，才会导入 DBAPI；
在那个时刻，创建过程将分配 DBAPI 模块到该属性。
因此，方言应实现 :meth:`.Dialect.import_dbapi`，该实现将导入必要的模块并返回它，然后在方言代码中通过 ``self.dbapi`` 来引用 DBAPI 模块的内容。
.. versionchanged:: :attr:`.Dialect.dbapi` 属性仅用于每个 :class:`.Dialect` 实例对 DBAPI 模块的引用。
   之前未完全记录的 ``.Dialect.dbapi()`` classmethod 已弃用，并由 :meth:`.Dialect.import_dbapi` 取代。
"""
supports_alter: bool
"""如果数据库支持 ``ALTER TABLE``，则为 ``True`` - 仅在特定情况下用于生成外键约束
"""
max_identifier_length: int
"""标识符名称的最大长度"""
supports_server_side_cursors: bool
"""指示方言是否支持服务器端游标"""
supports_default_values: bool
"""方言支持 INSERT... DEFAULT VALUES 语法"""
...
default_sequence_base: int
"""将作为 CREATE SEQUENCE DDL 语句中 "START WITH" 部分的默认值。
"""
...
def get_isolation_level(
self, dbapi_connection: DBAPIConnection
) -> IsolationLevel:
"""给定一个 DBAPI 连接，返回其隔离级别。
当与 :class:`_engine.Connection` 对象一起工作时，
相应的 DBAPI 连接可以通过 :attr:`_engine.Connection.connection` 访问器获取。
请注意，这是一个方言级别的函数，它用于实现 :class:`_engine.Connection` 和 :class:`_engine.Engine` 隔离级别功能的一部分；
这些 API 应适用于大多数典型用例。
.. seealso::
:meth:`_engine.Connection.get_isolation_level`
- 查看当前级别
:attr:`_engine.Connection.default_isolation_level`
- 查看默认级别
:paramref:`.Connection.execution_options.isolation_level` -
为每个 :class:`_engine.Connection` 隔离级别设置
:paramref:`_sa.create_engine.isolation_level` -
为每个 :class:`_engine.Engine` 隔离级别设置
"""
raise NotImplementedError()
def get_default_isolation_level(
self, dbapi_conn: DBAPIConnection
) -> IsolationLevel:
"""给定一个 DBAPI 连接，返回其隔离级别，或
如果无法检索，则返回默认隔离级别。
此方法可能只能引发 NotImplementedError 并
**不得引发任何其他异常**，因为它在首次连接时隐式使用。
对于支持隔离级别设置的字节码，此方法**必须返回一个值**，
因为这个级别是在进行每个连接的隔离级别更改时将回滚到的级别。
此方法默认使用 :meth:`.Dialect.get_isolation_level` 方法，除非方言覆盖它。
.. versionadded:: 1.3.22
"""
raise NotImplementedError()
```

通过继承此接口，创建了一个 `DefaultDialect` 类，它由多个实现中的常见默认行为组成：

```
