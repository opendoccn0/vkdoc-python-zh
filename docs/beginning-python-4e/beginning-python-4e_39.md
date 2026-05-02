# cd ./var/lib/postgresql/data
```

路径正是您在启动实例时指定的。在里面，您将找到所有数据库配置文件，如图 13-5 所示。实际上，您就像通过终端远程登录一样在工作。

![](img/118156_4_En_13_Fig5_HTML.png)

代码在运行 Postgre S Q L 的 Docker 容器中执行命令。它导航到目录并使用`is`命令列出其内容。输出显示了与 Postgre S Q L 相关的目录和文件，包括配置文件如 Postgre S Q L dot c o n f 和数据目录如 base 和 pg w a l。

图 13-5



使用 bash shell 访问容器文件系统

每个数据库，包括 PostgreSQL，都有自己的应用程序，允许您通过命令行来管理它。在这种情况下，您将使用`psql`。启动命令以使用新创建的用户访问本地数据库。

```
