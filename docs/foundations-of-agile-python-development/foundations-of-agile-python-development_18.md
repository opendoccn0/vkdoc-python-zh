# 这并不

通过

migration = [(my_data_migration_up, my_data_migration_down)]

9810ch09.qxd 6/4/08 9:47 AM Page 303

第 9 章 **■** 数据库

**303**

可以为不同的数据库方案指定不同的迁移。这些方案对应于 SQLAlchemy 数据库 URI 中使用的方案。在这种情况下，migration 是一个字典而不是列表。键对应于数据库的 URI 方案。例如，如果数据库的 URI 是 mysql://localhost/db，那么方案就是 mysql。当没有匹配的迁移时，会使用默认迁移。它使用下划线作为键。

generic_migration = [("""

CREATE DATABASE %(db)s

""", """

DROP DATABASE %(db)s

"""),

("""

CREATE TABLE %(db)s.%(versiontable)s (

id INTEGER PRIMARY KEY AUTO_INCREMENT,

package VARCHAR(64) NOT NULL,

revision INTEGER UNSIGNED NOT NULL

)

""", """

DROP TABLE %(db)s.%(versiontable)s

"""),

]

sqlite_migration = [("""

CREATE TABLE %(versiontable)s (

id INTEGER PRIMARY KEY AUTOINCREMENT,

package VARCHAR(64) NOT NULL,

revision INTEGER UNSIGNED NOT NULL

)

""", """

DROP TABLE %(versiontable)s

"""),

],

migration = {'_': generic_migration, 'sqlite': sqlite_migration}

第一个迁移总是创建数据库和迁移模式。这些迁移的模板可以在 db.migrate.templates 中找到。目前，有适用于 SQLite、MySQL 和 PostgreSQL 的模板，以及一个适用于 Pylons 的模板。

手动迁移数据库

数据库通过 setup.py 手动迁移。根据要迁移的数据库提供不同的参数。以下命令显示将 MySQL 数据库升级到最新版本：

$ python ./setup.py dbmigrate --scheme mysql --admin_user root**➥**

--admin_pw ROOT_USER_PW --user dbu --pw dbpw**➥**

--host localhost -v --db mydb my.app.schema

9810ch09.qxd 6/4/08 9:47 AM Page 304

**304**

第 9 章 **■** 数据库

从修订版 0 升级到修订版 20080219120356

正在应用 my.app.schema.migrate_20080218151301_create_db

正在应用 my.app.schema.migrate_20080218192701_create_student

正在应用 my.app.schema.migrate_20080219120356_create_email

可以使用 --revision 标志拆除数据库：

$ python ./setup.py dbmigrate --scheme mysql --admin_user root**➥**

--admin_pw ROOT_USER_PW --user dbu --pw DB_PW**➥**

--host localhost -v --db mydb --revision 0 my.app.schema

从 20080219120356 降级到修订版 0

正在应用 my.app.schema.migrate_20080219120356_create_email

正在应用 my.app.schema.migrate_20080218192701_create_student

正在应用 my.app.schema.migrate_20080218151301_create_db

与任何 Setuptools 命令一样，常用的选项可以存储在 setup.cfg 文件中。节标题是 [dbmigrate]。对于前面的命令，相应的 setup.cfg 如下：

[dbmigrate]

scheme=mysql

admin_user=root

admin_pw=ROOT_USER_PW

db=mydb

user=dbu

pw=DB_PW

host=localhost

去掉详细标志 -v，之前的安装命令现在如下：$ python ./setup.py dbmigrate my.app.schema

$ python ./setup.py dbmigrate --revision 0 my.app.schema

当向 DBMigrate 传递两个以上的包时，迁移会根据其时间戳交错进行。相同时间戳之间的顺序未定义；它们可以按任意顺序应用。

$ python ./setup.py dbmigrate -v my.app.schema my.test.schema

从修订版 0 升级到修订版 20080219120534

正在应用 my.app.schema.migrate_20080218151301_create_db

正在应用 my.app.schema.migrate_20080218192701_create_student

正在应用 my.app.testdata.migrate_20080218192734_populate_student

正在应用 my.app.schema.migrate_20080219120356_create_email

正在应用 my.app.testdata.migrate_20080219120534_populate_email

9810ch09.qxd 6/4/08 9:47 AM Page 305

第 9 章 **■** 数据库

**305**

结合单元测试运行 DBMigrate

运行单元测试需要一个最小的 setup.cfg。对于所有数据库，scheme 是唯一必需的参数；通常，只需要创建管理连接所需的最少信息。对于 SQLite，不需要任何信息；对于 MySQL，只需要 scheme=mysql、admin_user 和 admin_pw。

MySQL 的 setup.cfg 可能如下所示：

[dbmigrate]

scheme=mysql

admin_user=root

admin_pw=ROOT_USER_PW

host=localhost

单元测试会忽略 user、pw 和 db 这些值，因为 DBMigrate 会为它们创建随机值。这会生成一个唯一的数据库；这些随机选择的值仍会通过 expansions 字典传递给迁移脚本。

在单元测试中，对于 unittest，使用 dbmigrate.DBTestCase 来应用迁移。方法 connect_application() 从 setUp() 调用，方法 disconnect_application() 从 tearDown() 调用。如果未提供这些方法，则不会产生错误。

from dbmigrate import DBTestCase

class MyTestCase(DBTestCase):

"""使用迁移框架的数据库测试用例"""

