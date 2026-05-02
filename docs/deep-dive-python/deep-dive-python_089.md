# 文件：lib/sqlalchemy/engine/default.py
class DefaultDialect(Dialect):
"""Dialect 的默认实现"""
statement_compiler = compiler.SQLCompiler
ddl_compiler = compiler.DDLCompiler
type_compiler_cls = compiler.GenericTypeCompiler
preparer = compiler.IdentifierPreparer
supports_alter = True
supports_comments = False
...
connection_characteristics = util.immutabledict(
{
"isolation_level": characteristics.IsolationLevelCharacteristic(),
"logging_token": characteristics.LoggingTokenCharacteristic(),
}
)
engine_config_types: Mapping[str, Any] = util.immutabledict(
{
"pool_timeout": util.asint,
"echo": util.bool_or_str("debug"),
"echo_pool": util.bool_or_str("debug"),
"pool_recycle": util.asint,
"pool_size": util.asint,
"max_overflow": util.asint,
"future": util.asbool,
}
)
