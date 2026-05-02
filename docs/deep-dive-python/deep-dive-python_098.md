# 文件：lib/sqlalchemy/dialects/mysql/base.py
class MySQLDialect(default.DefaultDialect):
"""MySQL 方言的详细信息。
不直接用于应用程序代码。
"""
name = "mysql"
supports_statement_cache = True
supports_alter = True
div_is_floordiv = False
supports_native_enum = True
returns_native_bytes = True
supports_sequences = False  # MySQL 的默认值 ...
