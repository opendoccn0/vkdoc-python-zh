# 文件：OpenMetaData/ingestion/src/metadata/utils/ssl_manager.py
from functools import singledispatch
@singledispatch
def check_ssl_and_init(_):
return None
@check_ssl_and_init.register(MysqlConnection)
@check_ssl_and_init.register(DorisConnection)
def _(connection):
service_connection = cast(Union[MysqlConnection, DorisConnection], connection)
ssl: Optional[verifySSLConfig.SslConfig] = service_connection.sslConfig
if ssl and (
ssl.__root__.caCertificate or ssl.__root__.sslCertificate or ssl.__root__.sslKey
):
return SSLManager(
ca=ssl.__root__.caCertificate,
cert=ssl.__root__.sslCertificate,
key=ssl.__root__.sslKey,
)
return None
@check_ssl_and_init.register(PostgresConnection)
@check_ssl_and_init.register(RedshiftConnection)
@check_ssl_and_init.register(GreenplumConnection)
def _(connection):
connection = cast(
Union[PostgresConnection, RedshiftConnection, GreenplumConnection],
connection,
)
if connection.sslMode:
return SSLManager(
ca=connection.sslConfig.__root__.caCertificate
if connection.sslConfig
else None
)
return None
```

在这里，通用函数是`check_ssl_and_init`。根据第一个参数（表示数据库连接类）定义了两个变体。由于不同的数据库类有不同的存储 SSL 属性的方式，这里的重载有助于将类似连接类分组在一起，并根据连接类类型调用`check_ssl_and_init`。

对于类型注解的函数，我们可以省略在`register`装饰器中指定第一个参数的类型，并且它将从这个注解中推断出来。

### singledispatchmethod

`@singledispatchmethod`装饰器，自 Python 3.8 引入，扩展了`@singledispatch`的功能，使其适用于类方法。

以下来自`OpenMetaData`的示例使用`singledispatchmethod`根据`self`之后的下一个参数（在这种情况下为`connection`）重载函数：

```
