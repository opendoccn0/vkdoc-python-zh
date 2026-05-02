# Use the temporary file paths for SSL configuration
connection = cast(Union[MysqlConnection, DorisConnection], connection)
connection.connectionArguments = (
connection.connectionArguments or init_empty_connection_arguments()
)
ssl_args = connection.connectionArguments.__root__.get("ssl", {})
if connection.sslConfig.__root__.caCertificate:
ssl_args["ssl_ca"] = self.ca_file_path
if connection.sslConfig.__root__.sslCertificate:
ssl_args["ssl_cert"] = self.cert_file_path
if connection.sslConfig.__root__.sslKey:
ssl_args["ssl_key"] = self.key_file_path
connection.connectionArguments.__root__["ssl"] = ssl_args
return connection
@setup_ssl.register(QlikSenseConnection)
def _(self, connection):
return {
"ca_certs": self.ca_file_path,
"certfile": self.cert_file_path,
"keyfile": self.key_file_path,
"check_hostname": connection.validateHostName,
}
@setup_ssl.register(KafkaConnection)
def _(self, connection):
connection = cast(KafkaConnection, connection)
connection.schemaRegistryConfig["ssl.ca.location"] = self.ca_file_path
connection.schemaRegistryConfig["ssl.key.location"] = self.key_file_path
connection.schemaRegistryConfig[
"ssl.certificate.location"
] = self.cert_file_path
return connection
```

在这种情况下，`SSLManager`类的`setup_ssl`方法被重写。与`singledispatch`的示例类似，分派基于`connection`参数，该参数接收用于 SSL 设置的数据库连接类。

## 结论

在本章中，我们探讨了与 Python 函数相关的各种功能/概念。我们探讨了高阶函数、嵌套函数和函数内省、参数打包和解包等概念。我们还了解了`functools`模块提供的某些有用的高阶函数。

此外，在接下来的章节中，我们将看到更多与函数密切相关的内容。

1.  *第*9*章：装饰器是 Python 中（通常）特殊的函数，可以修改其他函数或方法的行为。

2.  *第*12*章：涵盖生成器：生成器是使用`yield`语句创建可迭代的特殊状态函数。

# 7. 类和面向对象编程

在前一章中，我们探讨了函数如何帮助我们以模块化和可重用的方式结构化代码。

在此基础上，本章介绍了使用类在 Python 中的面向对象编程。类允许我们通过将相关数据和行为组合在一起来模拟现实世界实体。我们将学习如何定义类、创建实例以及使用方法和属性来组织代码。我们还将探索继承以及如何设计类层次结构以促进程序中的重用和可扩展性。



## 类方法

`classmethod` 装饰器用于标记一个类的方法为类方法。类方法是一个绑定到类而不是类实例的方法。类方法将访问类状态而不是对象状态。

在以下 Apache Airflow 的代码片段中，`init` 和 `reset` 被定义为类方法：

```
