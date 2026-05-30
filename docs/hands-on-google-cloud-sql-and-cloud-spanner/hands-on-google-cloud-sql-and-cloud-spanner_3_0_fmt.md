# 3. 使用 CloudSQL

现在我们已经配置了 CloudSQL 实例，让我们开始使用它。在本章中，我们将使用上一章配置的 MySQL 实例 `mysqldb`。在上一章中，我们还使用了实例详细信息页面来管理我们的实例，我们查看了各种可用选项；这些选项使我们能够使用 Cloud Console 操作实例及其数据库。

现在，让我们先看看如何使用 Cloud Shell 访问和操作实例，然后我们将用 Python 开发一个小程序，通过 Python API 访问实例及其数据。让我们开始使用 Cloud Shell。

本章涵盖

*   使用 Cloud Shell 操作 CloudSQL

*   创建一个使用 CloudSQL 的 Python 程序

## Cloud Shell 入门

本演练将连接到 `mysqldb` 实例，创建数据库和表，将数据加载到创建的表中，并运行一些示例查询。

导航到 [`https://console.cloud.google.com/`](https://console.cloud.google.com/)。使用您的 Google 帐户登录，并选择我们在上一章中为使用 CloudSQL 创建的项目 `DemoCloudSQL`。现在是时候切换到 Cloud Shell 了。激活 Cloud Shell。

```
Welcome to Cloud Shell! Type "help" to get started.
Your Cloud Platform project in this session is set to democloudsql-248408.
Use "gcloud config set project [PROJECT_ID]" to change to a different project.
architectbigdata@cloudshell:~ (democloudsql-248408)$
```

对于以下所有命令行操作，我们将使用 `gcloud` 工具。

### 连接到数据库

首先，让我们通过以下命令检查是否能查看到我们的 CloudSQL 实例：`gcloud sql instances list`

```
architectbigdata@cloudshell:~ (democloudsql-248408)$ gcloud sql instances list
NAME     DATABASE_VERSION  LOCATION       TIER              PRIMARY_ADDRESS  PRIVATE_ADDRESS  STATUS
mysqldb  MYSQL_5_7         us-central1-a  db-n1-standard-1  35.193.44.13     -                RUNNABLE
architectbigdata@cloudshell:~ (democloudsql-248408)$
```

现在我们可以确定实例已启动并正在运行，查看 Status 字段，显示为 `RUNNABLE`。接下来我们开始连接它。我们将使用命令 `gcloud sql connect [Instance_Name] –user=[User]`

其中 `[Instance_Name]` 是我们要连接的实例，`[User]` 是用于连接 MySQL 的用户。在本例中，我们的实例是 `mysqldb`，并且在创建实例时只指定了一个用户，即 `root` 用户。完整输入所有参数后的命令如下所示：

```
architectbigdata@cloudshell:~ (democloudsql-248408)$ gcloud sql connect mysqldb --user=root
```

连接成功前会要求输入 root 用户密码。输入密码后按回车键。连接成功后，将显示 MySQL 提示符。

```
architectbigdata@cloudshell:~ (democloudsql-248408)$ gcloud sql connect mysqldb --user=root
Whitelisting your IP for incoming connection for 5 minutes...done.
Connecting to database with SQL user [root].Enter password:
Welcome to the MariaDB monitor.  Commands end with ; org.
Your MySQL connection id is 809
Server version: 5.7.14-google-log (Google)
Copyright (c) 2000, 2018, Oracle, MariaDB Corporation Ab and others.
Type 'help;' or '\h' for help. Type '\c' to clear the current input statement.
MySQL [(none)]>
```

为了允许 Cloud Shell 连接到指定的数据库实例，MySQL 会临时将你的 Cloud Shell 实例的 IP 地址加入白名单。

Cloud Shell 实例是临时的，当我们重新连接 Cloud Shell 时，会话会发生变化，IP 地址也可能随之改变。因此，这种白名单机制是临时的。

#### 连接实例的替代方法

登录 Google Web 控制台后，导航到 CloudSQL 实例列表。从列表中选择实例，进入实例详情页面。进入实例详情页面后，在“概览”选项卡中有一个“连接到此实例”卡片，如图 3-1 所示，其中列出了多种选项。其中一个选项是使用 Cloud Shell 连接。

![../images/489070_1_En_3_Chapter/489070_1_En_3_Fig1_HTML.jpg](img/489070_1_En_3_Fig1_HTML.jpg)

图 3-1

连接到此实例卡片

点击“使用 Cloud Shell 连接”。它会打开 Cloud Shell 窗口，并自动输入连接实例的命令：

```
Welcome to Cloud Shell! Type "help" to get started.
Your Cloud Platform project in this session is set to democloudsql-248408.
architectbigdata@cloudshell:~ (democloudsql-248408)$ gcloud sql connect mysqldb --user=root --quiet
```

与第一个选项类似，按回车键后，它会将 Cloud Shell IP 加入白名单并提示输入密码。输入密码后按回车键。与之前一样，连接成功后 MySQL 提示符将启用。

```
Welcome to Cloud Shell! Type "help" to get started.
Your Cloud Platform project in this session is set to democloudsql-248408.
architectbigdata@cloudshell:~ (democloudsql-248408)$ gcloud sql connect mysqldb --user=root --quiet
Whitelisting your IP for incoming connection for 5 minutes...done.
Connecting to database with SQL user [root].Enter password:
Welcome to the MariaDB monitor.  Commands end with ; org.
Your MySQL connection id is 848
Server version: 5.7.14-google-log (Google)
Copyright (c) 2000, 2018, Oracle, MariaDB Corporation Ab and others.
Type 'help;' or '\h' for help. Type '\c' to clear the current input statement.
MySQL [(none)]>
```

### 创建数据库

现在我们已经连接到实例。接下来，我们使用 `CREATE DATABASE` 命令创建一个名为 `classof97` 的数据库。成功创建数据库后，将显示以下提示信息：

```
MySQL [(none)]> CREATE DATABASE classof97;
Query OK, 1 row affected (0.19 sec)
MySQL [(none)]>
```

让我们使用 `USE` 命令切换到该数据库。

```
use classof97;
```

一旦数据库切换成功，MySQL 提示符会发生变化，反映当前数据库的名称。

# MySQL 数据库操作指南

## 数据库与表的基本操作

```
MySQL [(none)]> use classof97;
Database changed
MySQL [classof97]>
```

`SHOW TABLES` 命令用于显示该数据库中存在的表。由于这是一个新创建的数据库，因此目前没有表存在。

```
MySQL [classof97]> show tables;
Empty set (0.20 sec)
MySQL [classof97]>
```

### 创建表

接下来，我们在 `classof97` 数据库中创建 `students` 表。`CREATE TABLE` 命令与任何 MySQL 的 `CREATE TABLE` 命令相同：指定列的名称和数据类型，然后指定主键。在本例中，`students` 表有两列：`id` 和 `name`。`id` 是表的主键。

这转化为如下的 MySQL 创建语句：

```
CREATE TABLE students(
id INT NOT NULL AUTO_INCREMENT,
Name VARCHAR(100) NOT NULL,
PRIMARY KEY (id)
);
```

在 `classof97` 数据库中执行该命令，如下所示：

```
MySQL [classof97]> CREATE TABLE students(
-> id INT NOT NULL AUTO_INCREMENT,
-> Name VARCHAR(100) NOT NULL,
-> PRIMARY KEY (id)
-> );
Query OK, 0 rows affected (0.23 sec)
MySQL [classof97]>
```

现在运行 `SHOW TABLES` 命令。它将显示我们刚刚创建的表。

```
MySQL [classof97]> show tables;
+---------------------+
| Tables_in_classof97 |
+---------------------+
| students            |
+---------------------+
1 row in set (0.21 sec)
MySQL [classof97]>
```

### 插入与查询

现在表已经创建好了，接下来我们使用 `INSERT` 命令向表中加载一些示例数据，如下所示：

```
MySQL [classof97]> INSERT INTO students values(1,"s1"), (2,"s2"), (3,"s3"), (4,"s4"), (5,"s5");
Query OK, 5 rows affected (0.21 sec)
Records: 5  Duplicates: 0  Warnings: 0
MySQL [classof97]>
```

接下来，我们可以执行诸如显示所有学生数据之类的操作，以验证数据是否已加载，如下所示：

```
MySQL [classof97]> select * from students;
+----+------+
| id | Name |
+----+------+
|  1 | s1   |
|  2 | s2   |
|  3 | s3   |
|  4 | s4   |
|  5 | s5   |
+----+------+
5 rows in set (0.21 sec)
MySQL [classof97]>
```

CloudSQL 的 MySQL 命令与任何 MySQL 命令相同。

### 注意

了解更多关于 MySQL 命令的信息，请访问 [`https://dev.mysql.com/doc/refman/5.7/en/sql-syntax.htm`](https://dev.mysql.com/doc/refman/5.7/en/sql-syntax.htm)。

输入 `exit` 退出 MySQL 实例。

```
MySQL [classof97]> exit
Bye
architectbigdata@cloudshell:~ (democloudsql-248408)$
```

### 注意

连接 PostgreSQL 实例和基本查询的方法在所有 SQL 数据库中都是相同的，但在更复杂的查询中可能存在一些差异。要了解更多关于 PostgreSQL 命令的信息，请参考 [`https://www.postgresql.org/docs/9.6/sql-commands.html`](https://www.postgresql.org/docs/9.6/sql-commands.html)。

CloudSQL 支持 MySQL 或 PostgreSQL 的大多数常见功能，但存在一些差异。有关差异列表，请分别参考 [`https://cloud.google.com/sql/docs/features#differences`](https://cloud.google.com/sql/docs/features%2523differences)（针对 MySQL）和 [`https://cloud.google.com/sql/docs/postgres/features#differences-pg`](https://cloud.google.com/sql/docs/postgres/features%2523differences-pg)（针对 PostgreSQL）。

### 加载并查询示例数据集

现在我们已经了解了如何创建数据库、表以及向其中插入数据，接下来我们使用来自 MySQL 官方站点的一个示例数据集来运行查询。

在 Cloud Shell 窗口中，使用以下命令下载示例数据集。

```
wget https://codeload.github.com/datacharmer/test_db/zip/master -O testsql.zip
```

云 Shell 界面如下所示：

```
architectbigdata@cloudshell:~ (democloudsql-248408)$ wget https://codeload.github.com/datacharmer/test_db/zip/master -O testsql.zip
--2019-08-03 15:22:13--  https://codeload.github.com/datacharmer/test_db/zip/master
Resolving codeload.github.com (codeload.github.com)... 13.250.162.133
Connecting to codeload.github.com (codeload.github.com)|13.250.162.133|:443... connected.
HTTP request sent, awaiting response... 200 OK
Length: unspecified [application/zip]
Saving to: 'testsql.zip'
testsql.zip        [                        ]  34.99M  3.54MB/s  in 1.9s
2019-08-03 15:22:24 (3.54 MB/s) - 'testsql.zip' saved [36687757]
architectbigdata@cloudshell:~ (democloudsql-248408)$
```

下载完成后，我们会得到一个名为 `testsql.zip` 的压缩文件。使用命令 `ls -l` 进行验证。

```
architectbigdata@cloudshell:~ (democloudsql-248408)$ ls -l
total 143316
-rw-r--r-- 1 architectbigdata architectbigdata 36687757 Aug  1 17:28 master
-rw-r--r-- 1 architectbigdata architectbigdata 36687757 Aug  1 17:29 master.1
-rw-r--r-- 1 architectbigdata architectbigdata 36687757 Aug  1 17:34 master.2
lrwxrwxrwx 1 architectbigdata architectbigdata       38 Aug  1 16:58 README-cloudshell.txt -> /google/devshell/README-cloudshell.txt
drwxr-xr-x 4 architectbigdata architectbigdata     4096 Aug  1 17:49 test_db-master
-rw-r--r-- 1 architectbigdata architectbigdata 36687757 Aug  3 15:22 testsql.zip
architectbigdata@cloudshell:~ (democloudsql-248408)$
```

接下来，我们使用命令 `unzip testsql.zip` 解压该文件。

```
architectbigdata@cloudshell:~ (democloudsql-248408)$ unzip testsql.zip
Archive:  testsql.zip
0b66c2338736779e3b150c7d125b1012d95a961f
Creating: test_db-master/
inflating: test_db-master/Changelog
inflating: test_db-master/README.md
inflating: test_db-master/employees.sql
inflating: test_db-master/employees_partitioned.sql
inflating: test_db-master/employees_partitioned_5.1.sql
inflating: test_db-master/images/employees.gif
inflating: test_db-master/images/employees.jpg
inflating: test_db-master/images/employees.png
inflating: test_db-master/load_departments.dump
inflating: test_db-master/load_dept_emp.dump
inflating: test_db-master/load_dept_manager.dump
inflating: test_db-master/load_employees.dump
inflating: test_db-master/load_salaries1.dump
inflating: test_db-master/load_salaries2.dump
inflating: test_db-master/load_salaries3.dump
inflating: test_db-master/load_titles.dump
inflating: test_db-master/objects.sql
inflating: test_db-master/sakila/README.md
inflating: test_db-master/sakila/sakila-mv-data.sql
inflating: test_db-master/sakila/sakila-mv-schema.sql
inflating: test_db-master/show_elapsed.sql
inflating: test_db-master/sql_test.sh
inflating: test_db-master/test_employees_md5.sql
inflating: test_db-master/test_employees_sha.sql
architectbigdata@cloudshell:~ (democloudsql-248408)$
```

这会在当前工作目录中创建一个 `test_db-master` 目录。使用 `cd` 命令切换到 `test_db-master` 目录。

```
architectbigdata@cloudshell:~ (democloudsql-248408)$ cd test_db-master
architectbigdata@cloudshell:~/test_db-master (democloudsql-248408)$
```

使用 `ls -l` 命令列出目录内容，我们会看到一个名为 `employees.sql` 的文件。

```
architectbigdata@cloudshell:~/test_db-master (democloudsql-248408)$ ls -l
total 168344
-rw-r--r-- 1 architectbigdata architectbigdata      964 Apr 10 00:43 Changelog
-rw-r--r-- 1 architectbigdata architectbigdata     7948 Apr 10 00:43 employees_partitioned_5.1.sql
-rw-r--r-- 1 architectbigdata architectbigdata     6276 Apr 10 00:43 employees_partitioned.sql
-rw-r--r-- 1 architectbigdata architectbigdata     4193 Apr 10 00:43 employees.sql
drwxr-xr-x 2 architectbigdata architectbigdata     4096 Aug  3 15:25 images
-rw-r--r-- 1 architectbigdata architectbigdata      250 Apr 10 00:43 load_departments.dump
-rw-r--r-- 1 architectbigdata architectbigdata 14159880 Apr 10 00:43 load_dept_emp.dump
-rw-r--r-- 1 architectbigdata architectbigdata     1090 Apr 10 00:43 load_dept_manager.dump
-rw-r--r-- 1 architectbigdata architectbigdata 17722832 Apr 10 00:43 load_employees.dump
-rw-r--r-- 1 architectbigdata architectbigdata 39806034 Apr 10 00:43 load_salaries1.dump
-rw-r--r-- 1 architectbigdata architectbigdata 39805981 Apr 10 00:43 load_salaries2.dump
-rw-r--r-- 1 architectbigdata architectbigdata 39080916 Apr 10 00:43 load_salaries3.dump
-rw-r--r-- 1 architectbigdata architectbigdata 21708736 Apr 10 00:43 load_titles.dump
-rw-r--r-- 1 architectbigdata architectbigdata     4568 Apr 10 00:43 objects.sql
-rw-r--r-- 1 architectbigdata architectbigdata     4325 Apr 10 00:43 README.md
drwxr-xr-x 2 architectbigdata architectbigdata     4096 Aug  3 15:25 sakila
-rw-r--r-- 1 architectbigdata architectbigdata      272 Apr 10 00:43 show_elapsed.sql
-rwxr-xr-x 1 architectbigdata architectbigdata     1800 Apr 10 00:43 sql_test.sh
-rw-r--r-- 1 architectbigdata architectbigdata     4878 Apr 10 00:43 test_employees_md5.sql
-rw-r--r-- 1 architectbigdata architectbigdata     4882 Apr 10 00:43 test_employees_sha.sql
architectbigdata@cloudshell:~/test_db-master (democloudsql-248408)$
```

让我们使用 `vi` 查看 `employees.sql` 文件的内容。

```
architectbigdata@cloudshell:~/test_db-master (democloudsql-248408)$ vi employees.sql
```

该文件包含用于创建 `employees` 数据库及其所有相关表的 SQL 语句，以及用于向所创建的表中插入数据的加载数据语句。图 3-2 显示了文件内容。

![../images/489070_1_En_3_Chapter/489070_1_En_3_Fig2_HTML.jpg](img/489070_1_En_3_Fig2_HTML.jpg)

图 3-2

employees.sql

现在我们已经查看了文件内容，接下来执行 `employees.sql` 文件中包含的 SQL 脚本。使用以下命令连接到我们的 MySQL 实例并执行文件内容。

```
gcloud sql connect mysqldb --user=root < employees.sql
```

就像我们连接到实例时一样，白名单由谷歌云自动处理，系统会提示我们指定 root 用户密码。

```
architectbigdata@cloudshell:~/test_db-master (democloudsql-248408)$ gcloud sql connect mysqldb --user=root < employees.sql
Whitelisting your IP for incoming connection for 5 minutes...
.....done.
Connecting to database with SQL user [root].Enter password:
```

一旦身份验证成功，我们将能够看到状态消息，这些消息会随着文件中的命令被执行而显示出来。

```
architectbigdata@cloudshell:~/test_db-master (democloudsql-248408)$ gcloud sql connect mysqldb --user=root < employees.sql
Whitelisting your IP for incoming connection for 5 minutes...
.....done.
Connecting to database with SQL user [root].Enter password:
INFO
CREATING DATABASE STRUCTURE
INFO
storage engine: InnoDB
INFO
LOADING departments
INFO
LOADING employees
INFO
LOADING dept_emp
INFO
LOADING dept_manager
INFO
LOADING titles
INFO
LOADING salaries
data_load_time_diff
00:01:13
architectbigdata@cloudshell:~/test_db-master (democloudsql-248408)$
```

现在我们已经创建了包含模式和数据的数据库，接下来使用 `gcloud sql connect` 命令重新连接到我们的 SQL 实例。

```
architectbigdata@cloudshell:~/test_db-master (democloudsql-248408)$ gcloud sql connect mysqldb --user=root
Whitelisting your IP for incoming connection for 5 minutes...done.
Connecting to database with SQL user [root].Enter password:
Welcome to the MariaDB monitor.  Commands end with ; or \g.
Your MySQL connection id is 7741
Server version: 5.7.14-google-log (Google)
Copyright (c) 2000, 2018, Oracle, MariaDB Corporation Ab and others.
Type 'help;' or '\h' for help. Type '\c' to clear the current input statement.
MySQL [(none)]>
```

切换到 `employees` 数据库。接下来运行 `show tables` 命令列出所有表。我们可以看到脚本文件中创建的所有表都已存在。

```
MySQL [(none)]> use employees;
Reading table information for completion of table and column names
You can turn off this feature to get a quicker startup with -A
Database changed
MySQL [employees]> show tables;
+----------------------+
| Tables_in_employees  |
+----------------------+
| current_dept_emp     |
| departments          |
| dept_emp             |
| dept_emp_latest_date |
| dept_manager         |
| employees            |
| salaries             |
| titles               |
+----------------------+
8 rows in set (0.19 sec)
MySQL [employees]>
```

在表上运行 `describe` 命令以查看表结构。


```
MySQL [employees]> describe employees;
+------------+---------------+------+-----+---------+-------+
| Field      | Type          | Null | Key | Default | Extra |
+------------+---------------+------+-----+---------+-------+
| emp_no     | int(11)       | NO   | PRI | NULL    |       |
| birth_date | date          | NO   |     | NULL    |       |
| first_name | varchar(14)   | NO   |     | NULL    |       |
| last_name  | varchar(16)   | NO   |     | NULL    |       |
| gender     | enum('M','F') | NO   |     | NULL    |       |
| hire_date  | date          | NO   |     | NULL    |       |
+------------+---------------+------+-----+---------+-------+
6 rows in set (0.19 sec)
MySQL [employees]> describe salaries;
+-----------+---------+------+-----+---------+-------+
| Field     | Type    | Null | Key | Default | Extra |
+-----------+---------+------+-----+---------+-------+
| emp_no    | int(11) | NO   | PRI | NULL    |       |
| salary    | int(11) | NO   |     | NULL    |       |
| from_date | date    | NO   | PRI | NULL    |       |
| to_date   | date    | NO   |     | NULL    |       |
+-----------+---------+------+-----+---------+-------+
4 rows in set (0.19 sec)
MySQL [employees]> describe dept_manager;
+-----------+---------+------+-----+---------+-------+
| Field     | Type    | Null | Key | Default | Extra |
+-----------+---------+------+-----+---------+-------+
| emp_no    | int(11) | NO   | PRI | NULL    |       |
| dept_no   | char(4) | NO   | PRI | NULL    |       |
| from_date | date    | NO   |     | NULL    |       |
| to_date   | date    | NO   |     | NULL    |       |
+-----------+---------+------+-----+---------+-------+
4 rows in set (0.19 sec)
MySQL [employees]> describe departments;
+-----------+-------------+------+-----+---------+-------+
| Field     | Type        | Null | Key | Default | Extra |
+-----------+-------------+------+-----+---------+-------+
| dept_no   | char(4)     | NO   | PRI | NULL    |       |
| dept_name | varchar(40) | NO   | UNI | NULL    |       |
+-----------+-------------+------+-----+---------+-------+
2 rows in set (0.20 sec)
MySQL [employees]>
```

现在我们已经验证了数据库，接下来开始查询表。

## 查询 1：按入职年份查找所有员工的平均薪资

```sql
select year(e.hire_date) joiningyear, avg(s.salary) avgsalary
from employees e, salaries s
where e.emp_no = s.emp_no
group by year(e.hire_date);
```

```sql
MySQL [employees]> select year(e.hire_date) joiningyear, avg(s.salary) avgsalary
-> from employees e, salaries s
-> where e.emp_no = s.emp_no
-> group by year(e.hire_date);
+-------------+------------+
| joiningyear | avgsalary  |
+-------------+------------+
|        1985 | 66966.7550 |
|        1986 | 66187.3453 |
|        1987 | 65199.4887 |
|        1988 | 64205.4734 |
|        1989 | 63658.8510 |
|        1990 | 62736.4975 |
|        1991 | 61765.4281 |
|        1992 | 60962.9784 |
|        1993 | 60393.9920 |
|        1994 | 59372.7106 |
|        1995 | 58369.3347 |
|        1996 | 57724.8363 |
|        1997 | 56797.7335 |
|        1998 | 56390.4280 |
|        1999 | 55561.4406 |
|        2000 | 54084.6389 |
+-------------+------------+
16 rows in set (2.28 sec)
MySQL [employees]>
```

## 查询 2：按入职年份查找最高薪资


```
select year(e.hire_date) joiningyear, max(s.salary) avgsalary
from employees e, salaries s
where e.emp_no = s.emp_no
group by year(e.hire_date);
```

```
MySQL [employees]> select year(e.hire_date) joiningyear, max(s.salary) avgsalary
-> from employees e, salaries s
-> where e.emp_no = s.emp_no
-> group by year(e.hire_date);
+-------------+-----------+
| joiningyear | avgsalary |
+-------------+-----------+
|        1985 |    158220 |
|        1986 |    156286 |
|        1987 |    155513 |
|        1988 |    152220 |
|        1989 |    149440 |
|        1990 |    153715 |
|        1991 |    142638 |
|        1992 |    135960 |
|        1993 |    142914 |
|        1994 |    137369 |
|        1995 |    133731 |
|        1996 |    130956 |
|        1997 |    123935 |
|        1998 |    125014 |
|        1999 |    124516 |
|        2000 |     80596 |
+-------------+-----------+
16 rows in set (1.68 sec)
MySQL [employees]>
```

## 查询 3：按部门查找员工数量

```
select d.dept_name, count(de.emp_no) empcount
from departments d, current_dept_emp de
where d.dept_no = de.dept_no
group by d.dept_name
```

```
MySQL [employees]> select d.dept_name, count(de.emp_no) empcount
-> from departments d, current_dept_emp de
-> where d.dept_no = de.dept_no
-> group by d.dept_name
-> ;
+--------------------+----------+
| dept_name          | empcount |
+--------------------+----------+
| Customer Service   |    21813 |
| Development        |    76958 |
| Finance            |    15579 |
| Human Resources    |    16071 |
| Marketing          |    18426 |
| Production         |    66675 |
| Quality Management |    18295 |
| Research           |    19285 |
| Sales              |    46922 |
+--------------------+----------+
9 rows in set (1.41 sec)
MySQL [employees]>
```

## 查询 4：查找 1997 年入职的员工按月统计的数量

```
select month(hire_date) hiremonth, count(emp_no) empcount
from employees
where year(hire_date) = 1997
group by month(hire_date);
```

```
MySQL [employees]> select month(hire_date) hiremonth, count(emp_no) empcount
-> from employees
-> where year(hire_date) = 1997
-> group by month(hire_date);
+-----------+----------+
| hiremonth | empcount |
+-----------+----------+
|         1 |      669 |
|         2 |      600 |
|         3 |      638 |
|         4 |      588 |
|         5 |      576 |
|         6 |      630 |
|         7 |      549 |
|         8 |      513 |
|         9 |      506 |
|        10 |      515 |
|        11 |      435 |
|        12 |      450 |
+-----------+----------+
12 rows in set (0.25 sec)
MySQL [employees]>
```

## 查询 5：查找 1997 年不同月份入职的女性员工的最高薪资

```
select month(e.hire_date) hiremonth, max(s.salary) maxsalary
from employees e, salaries s
where e.emp_no = s.emp_no AND year(e.hire_date) = 1997
and e.gender = 'f'
group by month(e.hire_date);
```

```
MySQL [employees]> Select month(e.hire_date) hiremonth, max(s.salary) maxsalary
-> from employees e, salaries s
-> where e.emp_no = s.emp_no AND year(e.hire_date) = 1997
-> and e.gender =
-> 'f' group by month(e.hire_date);
+-----------+-----------+
| hiremonth | maxsalary |
+-----------+-----------+
|         1 |    107008 |
|         2 |    102914 |
|         3 |    111068 |
|         4 |    123169 |
|         5 |    115945 |
|         6 |    107287 |
|         7 |    113252 |
|         8 |    107117 |
|         9 |    115781 |
|        10 |    110198 |
|        11 |    100732 |
|        12 |    114356 |
+-----------+-----------+
12 rows in set (0.27 sec)
MySQL [employees]>
```

现在我们已经熟悉了如何使用 Cloud Shell 操作 CloudSQL 实例，接下来让我们开始使用 CloudSQL 进行编程。

## Python 程序 - Feast Out

Feast Out 程序是一个用 Python 编写的示例，它将展示我们如何从 Python 中使用 CloudSQL。

Feast Out 示例程序将包含一个已注册的餐厅列表，当用户访问餐厅时，它会捕获用户对餐厅各项参数的反馈以及用户详细信息。最后，它将能够根据特定参数找出最佳餐厅，并且还能根据捕获的详细信息（例如生日月份折扣等）找出可以分享优惠的用户。该示例程序允许用户：

*   注册新餐厅

*   捕获用户对到访餐厅的反馈

*   捕获用户详细信息

*   更新用户详细信息

*   注销现有餐厅

*   找出评分最高的餐厅

*   根据指定参数（例如食品质量）找出排名前 2 的餐厅

*   找出生日在指定日期一周内的用户

*   找出任何特殊纪念日在指定月份内的用户

在开始编写应用程序之前，我们首先要做的是为我们的应用程序创建一个数据库。

我们将使用之前配置好的 `DemoCloudSQL` 项目和 `mysqldb` 实例来创建数据库。

### 数据库模式

激活 Cloud Shell，连接到实例。使用以下命令创建我们的数据库 `eatout`。

```
MySQL [(none)]> CREATE DATABASE eatout;
Query OK, 1 row affected (0.19 sec)
```

数据库创建完成后，让我们使用 `use` 命令切换到该数据库，如下所示。

```
MySQL [(none)]> use eatout;
Database changed
```

现在让我们创建表。首先，我们将创建一个表来存储将在我们应用程序中注册的餐厅详细信息。该表大致如下所示。

表 3-1

餐厅主表

| 餐厅 ID | 名称 | 菜系 | 区域 | 位置 |
| --- | --- | --- | --- | --- |
| R1 | Pirates of Grill | 烧烤 | 诺伊达 | 18 区 |
| R2 | Barbeque Nation | 烧烤 | 诺伊达 | 18 区 |
| R3 | 必胜客 | 快餐 | 加济阿巴德 | 维沙利 |
| R4 | 达美乐 | 快餐 | 加济阿巴德 | 考尚比 |
| R5 | Haldiram | 多菜系 | 加济阿巴德 | 考尚比 |
| R6 | Bikaner | 多菜系 | 诺伊达 | 18 区 |
| R7 | 泰姬 | 多菜系 | 德里 | CP |

这转换为如下的 MySQL 创建语句

```
CREATE TABLE Restaurant(
id VARCHAR(10) NOT NULL,
Name VARCHAR(50) NOT NULL,
Cuisine VARCHAR(50) NOT NULL,
Region VARCHAR(50) NOT NULL,
Location VARCHAR(50) NOT NULL,
PRIMARY KEY (id)
);
```

在已创建的数据库上运行该语句，如下所示

```
MySQL [eatout]> CREATE TABLE Restaurant(
-> id VARCHAR(10) NOT NULL,
-> Name VARCHAR(50) NOT NULL,
-> Cuisine VARCHAR(50) NOT NULL,
-> Region VARCHAR(50) NOT NULL,
-> Location VARCHAR(50) NOT NULL,
-> PRIMARY KEY (id)
-> );
Query OK, 0 rows affected (0.21 sec)
```

接下来，我们将创建一个表来存储用户详细信息。该表大致如下所示。

表 3-2

用户表

| 用户 ID | 名称 | 电话号码 | 邮箱地址 | 生日 | 配偶生日 | 结婚纪念日 |
| --- | --- | --- | --- | --- | --- | --- |
| U1 | Steve | 9876543210 | steve@gmail.com | 9 月 1 日 | 12 月 31 日 | 6 月 13 日 |
| U2 | Michelle | 9765432180 | michelle@hotmail.com | 1 月 8 日 | 7 月 9 日 | 8 月 7 日 |

这转换为如下的 MySQL 创建语句

```
CREATE TABLE UserDetails(
id VARCHAR(10) NOT NULL,
Name VARCHAR(50) NOT NULL,
PhoneNumber VARCHAR(50) NOT NULL,
EmailId VARCHAR(50),
Birthday DATE,
SpouseBirthday DATE,
Anniversary DATE,
PRIMARY KEY (id),
UNIQUE KEY (PhoneNumber)
);
```

在数据库 `eatout` 上运行该语句，如下所示

```
MySQL [eatout]> CREATE TABLE UserDetails(
-> id VARCHAR(10) NOT NULL,
-> Name VARCHAR(50) NOT NULL,
-> PhoneNumber VARCHAR(50) NOT NULL,
-> EmailId VARCHAR(50),
-> Birthday DATE,
-> SpouseBirthday DATE,
-> Anniversary DATE,
-> PRIMARY KEY (id),
-> UNIQUE KEY (PhoneNumber)
-> );
Query OK, 0 rows affected (0.21 sec)
```

最后，我们将创建反馈表来捕获评分。该表如下所示。

表 3-3

反馈表

| 用户 ID | 餐厅 ID | 访问日期 | 食品质量 | 服务质量 | 氛围 |
| --- | --- | --- | --- | --- | --- |
| U1 | R1 | 2019-06-12 | 5 | 4 | 3 |
| U2 | R2 | 2019-08-13 | 4 | 4 | 4 |
| 现场音乐 | 性价比 | 清洁度 | 食品多样性 |
| --- | --- | --- | --- |
| 3 | 5 | 4 | 2 |
| 5 | 4 | 3 | 2 |

这转换为如下的 MySQL 创建语句

```
CREATE TABLE UserFeedback(
UserId VARCHAR(10) NOT NULL,
RestaurantId VARCHAR(10) NOT NULL,
VisitDate DATE NOT NULL,
FoodQuality INT DEFAULT 5,
ServiceQuality INT DEFAULT 5,
Ambience INT DEFAULT 5,
LiveMusic INT DEFAULT 5,
ValueForMoney INT DEFAULT 5,
Cleanliness INT DEFAULT 5,
FoodVariety INT DEFAULT 5,
FeedbackId INT NOT NULL AUTO_INCREMENT,
PRIMARY KEY (FeedbackId)
);
```

在已创建的数据库上运行该语句，如下所示

```
MySQL [eatout]> CREATE TABLE UserFeedback(
-> UserId VARCHAR(10) NOT NULL,
-> RestaurantId VARCHAR(10) NOT NULL,
-> VisitDate DATE NOT NULL,
-> FoodQuality INT DEFAULT 5,
-> ServiceQuality INT DEFAULT 5,
-> Ambience INT DEFAULT 5,
-> LiveMusic INT DEFAULT 5,
-> ValueForMoney INT DEFAULT 5,
-> Cleanliness INT DEFAULT 5,
-> FoodVariety INT DEFAULT 5,
-> FeedbackId INT NOT NULL AUTO_INCREMENT,
-> PRIMARY KEY (FeedbackId)
-> );
Query OK, 0 rows affected (0.21 sec)
MySQL [eatout]>
```

现在我们已经有了数据库模式，接下来让我们开始准备环境。我们将首先配置我们的 VM 实例，我们将在该实例上编写和执行 Python 程序。

### 配置计算实例

在云控制台中，打开左侧导航菜单，导航至“计算”部分下的“Compute Engine”，然后选择“VM 实例”选项，如图 3-3 所示。

![../images/489070_1_En_3_Chapter/489070_1_En_3_Fig3_HTML.jpg](img/489070_1_En_3_Fig3_HTML.jpg)

图 3-3

用于创建 VM 实例的左侧导航菜单

图 3-4 显示了“创建 VM 实例”弹出窗口。点击“创建”。

![../images/489070_1_En_3_Chapter/489070_1_En_3_Fig4_HTML.jpg](img/489070_1_En_3_Fig4_HTML.jpg)

图 3-4

创建实例弹出窗口

在后续页面中，我们选择“新 VM 实例”选项，并为实例指定名称。在本示例中，我们将实例命名为 `feasting`。图 3-5 显示了已选择的启动磁盘。点击启动磁盘旁边的 `更改` 按钮。

![../images/489070_1_En_3_Chapter/489070_1_En_3_Fig5_HTML.jpg](img/489070_1_En_3_Fig5_HTML.jpg)

图 3-5

更改启动磁盘

图 3-6 显示了可用的映像。在 `操作系统映像` 部分下方显示的列表中，选择 `Ubuntu 18.04 LTS`，然后点击 `选择` 按钮。

![../images/489070_1_En_3_Chapter/489070_1_En_3_Fig6_HTML.jpg](img/489070_1_En_3_Fig6_HTML.jpg)

图 3-6

用于创建启动磁盘的映像或快照

保持其余配置不变。填写完所有输入后，表单如图 3-7 所示。

![../images/489070_1_En_3_Chapter/489070_1_En_3_Fig7_HTML.jpg](img/489070_1_En_3_Fig7_HTML.jpg)

图 3-7

已配置的新 VM 实例

点击 `创建` 开始创建 VM 实例。VM 配置完成后，它将列在“VM 实例”页面中，如图 3-8 所示。

![../images/489070_1_En_3_Chapter/489070_1_En_3_Fig8_HTML.jpg](img/489070_1_En_3_Fig8_HTML.jpg)

图 3-8

已配置新 VM 的 VM 实例列表页面

### 设置 Python 开发环境

现在我们的 VM 已启动并运行，让我们通过 SSH 连接到它，并首先设置我们的 Python 开发环境。图 3-9 显示了 SSH 下拉选项。

![../images/489070_1_En_3_Chapter/489070_1_En_3_Fig9_HTML.jpg](img/489070_1_En_3_Fig9_HTML.jpg)

图 3-9

SSH 下拉选项

导航到“VM 实例”页面中实例名称旁边的 SSH 下拉菜单，然后选择“在浏览器窗口中打开”。

这将建立到您系统的连接，其显示如下：

```
* Documentation:  https://help.ubuntu.com
* Management:     https://landscape.canonical.com
* Support:        https://ubuntu.com/advantage
System information as of Mon Aug  5 09:40:21 UTC 2019
System load:  0.1               Processes:           91
Usage of /:   11.7% of 9.52GB   Users logged in:     0
Memory usage: 5%                IP address for ens4: 10.128.0.3
Swap usage:   0%
0 packages can be updated.
0 updates are security updates.
The programs included with the Ubuntu system are free software;
the exact distribution terms for each program are described in the
individual files in /usr/share/doc/*/copyright.
Ubuntu comes with ABSOLUTELY NO WARRANTY, to the extent permitted by
applicable law.
architectbigdata@feasting:~$
```

现在，我们将使用以下命令安装软件包和库。

```
architectbigdata@feasting:~$ sudo apt-get update
architectbigdata@feasting:~$ sudo apt-get install python3-pip
architectbigdata@feasting:~$ pip3 install pymysql
```

如果出现提示，请键入 `Y`（表示“是”）并按 `Enter` 键确认。开发环境准备就绪后，接下来我们按照步骤使用代理连接到我们的 CloudSQL 实例。

### 启用 API

首先，我们将使用云控制台启用 Cloud SQL API。导航到云控制台，打开左侧导航菜单，然后点击“API 和服务”，如图 3-10 所示。

![../images/489070_1_En_3_Chapter/489070_1_En_3_Fig10_HTML.jpg](img/489070_1_En_3_Fig10_HTML.jpg)

图 3-10

左侧导航菜单中的“API 和服务”选项

这将带我们进入“API 和服务”的“信息中心”页面。图 3-11 显示了该信息中心页面。您会看到“启用 API 和服务”按钮。

![../images/489070_1_En_3_Chapter/489070_1_En_3_Fig11_HTML.jpg](img/489070_1_En_3_Fig11_HTML.jpg)

图 3-11

API 和服务信息中心

点击“启用 API 和服务”。这将带我们进入 API 库页面，如图 3-12 所示。

![../images/489070_1_En_3_Chapter/489070_1_En_3_Fig12_HTML.jpg](img/489070_1_En_3_Fig12_HTML.jpg)

图 3-12

API 库页面

在文本框中输入 `CloudSQL`。图 3-13 显示了结果。从显示的结果中选择“Cloud SQL Admin API”。

![../images/489070_1_En_3_Chapter/489070_1_En_3_Fig13_HTML.jpg](img/489070_1_En_3_Fig13_HTML.jpg)

图 3-13

CloudSQL API 结果

这将带我们进入“Cloud SQL Admin API”页面，如图 3-14 所示。您会看到 `启用` 按钮。

![../images/489070_1_En_3_Chapter/489070_1_En_3_Fig14_HTML.jpg](img/489070_1_En_3_Fig14_HTML.jpg)

图 3-14

Cloud SQL Admin API

### 注意

如果 API 已经启用，我们将看到一个绿色的图标，显示“API 已启用”，并且“启用”按钮将被“管理”按钮取代。

点击 `启用`，这将启用 API，并且控制权将重定向回信息中心，我们可以在“详细信息”卡片中验证状态。激活状态将显示为“已启用”，如下方图 3-15 所示。

![../images/489070_1_En_3_Chapter/489070_1_En_3_Fig15_HTML.jpg](img/489070_1_En_3_Fig15_HTML.jpg)

图 3-15

详细信息卡片

### 创建服务账号

接下来，我们将使用云控制台创建一个带密钥的服务账号，用于从本地机器进行连接。打开左侧导航菜单，导航至 `IAM 与管理`，然后选择 `服务账号` 选项，如图 3-16 所示。

![../images/489070_1_En_3_Chapter/489070_1_En_3_Fig16_HTML.jpg](img/489070_1_En_3_Fig16_HTML.jpg)

图 3-16

左侧导航菜单中的服务账号选项

这将带我们进入所选项目 `DemoCloudSQL` 的服务账号页面。

图 3-17 展示了服务账号页面。您会看到一个 Compute Engine 默认服务账号，以及一个创建服务账号链接，如下所示。

![../images/489070_1_En_3_Chapter/489070_1_En_3_Fig17_HTML.jpg](img/489070_1_En_3_Fig17_HTML.jpg)

图 3-17

`DemoCloudSQL` 项目的默认服务账号

点击 `创建服务账号`，然后按照以下步骤创建一个带密钥的服务账号。图 3-18 展示了提供服务账号详细信息的第一个步骤。在本示例中，我们将创建服务账号 `tutorialservice`。输入名称，ID 将自动生成。点击 `创建`。

![../images/489070_1_En_3_Chapter/489070_1_En_3_Fig18_HTML.jpg](img/489070_1_En_3_Fig18_HTML.jpg)

图 3-18

服务账号详细信息页面

这将带我们进入角色访问界面，如图 3-19 所示。在此界面中，在 `角色` 中选择 `Cloud SQL 管理员`，然后点击 `继续`。

![../images/489070_1_En_3_Chapter/489070_1_En_3_Fig19_HTML.jpg](img/489070_1_En_3_Fig19_HTML.jpg)

图 3-19

为服务账号分配角色

这将带我们进入下一个界面，我们将在此创建密钥。图 3-20 展示了该界面。点击 `创建密钥` 按钮。

![../images/489070_1_En_3_Chapter/489070_1_En_3_Fig20_HTML.jpg](img/489070_1_En_3_Fig20_HTML.jpg)

图 3-20

创建密钥选项

这将打开创建密钥表单，如图 3-21 所示。系统会提示选择密钥类型。点击 *创建* 按钮，使用推荐的密钥类型（JSON）下载包含私钥的文件。

![../images/489070_1_En_3_Chapter/489070_1_En_3_Fig21_HTML.jpg](img/489070_1_En_3_Fig21_HTML.jpg)

图 3-21

创建密钥表单

在图 3-22 所示的上一界面中点击 *完成*。带密钥文件的服务账号已创建完成。图 3-22 展示了包含新创建服务账号的服务账号界面。

![../images/489070_1_En_3_Chapter/489070_1_En_3_Fig22_HTML.jpg](img/489070_1_En_3_Fig22_HTML.jpg)

图 3-22

DemoCloudSQL 的新服务账号

### 安装并配置 Cloud SDK

按照上述步骤连接到我们预配的虚拟机。在命令行中执行以下命令来安装 Cloud SDK。Cloud SDK 包含我们将用于在命令行中操作 GCP 产品和服务的工具。

```
architectbigdata@feasting:~$ echo "deb [signed-by=/usr/share/keyrings/cloud.google.gpg] https://packages.cloud.google.com/apt cloud-sdk main" | sudo tee -a /etc/apt/sources.list.d/google-cloud-sdk.list
architectbigdata@feasting:~$ curl https://packages.cloud.google.com/apt/doc/apt-key.gpg | sudo apt-key --keyring /usr/share/keyrings/cloud.google.gpg add -
architectbigdata@feasting:~$ sudo apt-get update && sudo apt-get install google-cloud-sdk
architectbigdata@feasting:~$ sudo apt-get install google-cloud-sdk-app-engine-python
architectbigdata@feasting:~$ sudo apt-get install google-cloud-sdk-app-engine-python-extras
```

在继续执行下一条命令之前，请确保没有看到任何警告或错误信息。在出现提示时，输入 `Y`（表示是）并按回车键确认。安装好 Cloud SDK 后，让我们运行以下命令来配置 `gcloud`。输入命令：

```
architectbigdata@feasting:~$ gcloud init
```

这将提供配置选项。首先进行网络诊断。网络诊断检查完成后，系统会提示选择 Google 账号，如下所示。

```
architectbigdata@feasting:~$ gcloud init
欢迎！此命令将引导您完成 gcloud 的配置。
您的当前配置已设置为：[default]
下次您可以使用以下标志跳过诊断：
gcloud init --skip-diagnostics
网络诊断会检测并修复本地网络连接问题。
正在检查网络连接...完成。
可达性检查通过。
网络诊断（1/1 检查）通过。
请选择您要用于执行此配置操作的账号：
[1] 62743598792-compute@developer.gserviceaccount.com
[2] 使用新账号登录
请输入您的数字选择：2
```

我们选择 ***使用新账号登录***。当提示时，输入 `Y` 并按回车键。系统会生成一个链接，用于获取验证码，需要在下一步中输入该验证码。点击该链接。第一个界面会提示选择您的 Google 账号。登录后，您将被重定向到如图 3-23 所示的界面。

![../images/489070_1_En_3_Chapter/489070_1_En_3_Fig23_HTML.jpg](img/489070_1_En_3_Fig23_HTML.jpg)

图 3-23

点击允许以生成验证码

选择允许。控制权将被重定向到如图 3-24 所示的界面。

![../images/489070_1_En_3_Chapter/489070_1_En_3_Fig24_HTML.jpg](img/489070_1_En_3_Fig24_HTML.jpg)

图 3-24

验证码

从该界面获取验证码，并将其粘贴到 *输入验证码* 提示处。验证通过后，系统将确认您的登录信息，如下所示，并提示您选择要使用的云项目。

```
您正在 Google Compute Engine 虚拟机上运行。
建议使用服务账号进行身份验证。
您可以运行：
$ gcloud config set account `ACCOUNT`
来切换账号（如有必要）。
您的凭据可能对有权访问此虚拟机的其他人可见。
您确定要使用个人账号进行身份验证吗？
是否继续 (Y/n)？ Y
请在浏览器中访问以下链接：
https://accounts.google.com/o/oauth2/auth?redirect_uri=urn%3Aietf%3Awg%3Aoauth%3A2.0%3Aoob&prompt=select_account&response_type=code&client_id=32555940559.apps.googleusercontent.com&scope=https%3A%2F%2Fwww.googleapis.com%2Fauth%2Fuserinfo.email+https%3A%2F%2Fwww.googleapis.com%2Fauth%2Fcloud-platform+https%3A%2F%2Fwww.googleapis.com%2Fauth%2Fappengine.admin+https%3A%2F%2Fwww.googleapis.com%2Fauth%2Fcompute+https%3A%2F%2Fwww.googleapis.com%2Fauth%2Faccounts.reauth&access_type=offline
输入验证码：4/rgEnOtcGFJtJqucsoEe4ax627v4yMo4VdV4UTLxPzTksE_9LyFxOpI8
您已登录为：[architectbigdata@gmail.com]。
选择要使用的云项目：
[1] democloudsql-248408
[2] examplegettingstarted-248810
[3] igneous-future-248210
[4] 创建新项目
请输入数字选项或文本值（必须与列表项完全匹配）：1
```

我们选择 CloudSQL 项目 *democloudsql*。这将设置我们的项目，并提示配置默认计算区域和可用区，指定 `N`，然后我们就完成了云 SDK 的配置，如下所示

```
您当前的项目已设置为：[democloudsql-248408]。
是否要配置默认计算区域和可用区？(Y/n)？ n
已在 [/home/architectbigdata/.boto] 创建默认的 .boto 配置文件。有关配置 Google Cloud Storage 的更多信息，请参阅此文件和
[https://cloud.google.com/storage/docs/gsutil/commands/config]。
您的 Google Cloud SDK 已配置完毕，可以开始使用！
* 需要身份验证的命令将默认使用 architectbigdata@gmail.com
* 命令将默认引用项目 `democloudsql-248408`
运行 `gcloud help config` 了解如何更改单个设置
此 gcloud 配置名为 [default]。如果您使用多个账号和/或项目，可以创建其他配置。
运行 `gcloud topic configurations` 了解更多信息。
接下来可以尝试：
* 运行 `gcloud --help` 查看您可以交互的云平台服务。运行 `gcloud help COMMAND` 获取任何 gcloud 命令的帮助。
* 运行 `gcloud topic -h` 了解 SDK 的高级功能，如参数文件和输出格式
architectbigdata@feasting:~$
```

现在我们已经配置好 Cloud SDK，接下来生成应用默认凭据。输入命令

```
architectbigdata@feasting:~$ gcloud auth application-default login
```

在提示时，输入 `Y`（是）并按回车。这将生成一个链接供我们获取验证码，访问该 URL，在提示处输入验证码即可。凭据将保存到文件中，如下所示。

```
architectbigdata@feasting:~$ gcloud auth application-default login
您正在 Google Compute Engine 虚拟机上运行。
与此虚拟机关联的服务凭据将自动被应用默认凭据使用，因此无需使用此命令。
如果您仍要继续，您的用户凭据可能对有权访问此虚拟机的其他人可见。
您确定要使用个人账号进行身份验证吗？
是否继续 (Y/n)？ Y
请在浏览器中访问以下链接：
https://accounts.google.com/o/oauth2/auth?redirect_uri=urn%3Aietf%3Awg%3Aoauth%3A2.0%3Aoob&prompt=select_account&response_type=code&client_id=764086051850-6qr4p6gpi6hn506pt8ejuq83di341hur.apps.googleusercontent.com&scope=https%3A%2F%2Fwww.googleapis.com%2Fauth%2Fuserinfo.email+https%3A%2F%2Fwww.googleapis.com%2Fauth%2Fcloud-platform&access_type=offline
输入验证码：4/nQGLQbUqCrGT4DpjfxzWfDx3-IvS7dtBT5Tww60SD6oVeD_KjgyRN2s
凭据已保存到文件：[/home/architectbigdata/.config/gcloud/application_default_credentials.json]
这些凭据将被任何请求应用默认凭据的库使用。
要为其他用途生成访问令牌，请运行：
gcloud auth application-default print-access-token
architectbigdata@feasting:~$
```

接下来，我们将安装代理的本地副本。使用以下命令下载代理

```
architectbigdata@feasting:~$ wget https://dl.google.com/cloudsql/cloud_sql_proxy.linux.amd64 -O cloud_sql_proxy
```

这会将 `cloud_sql_proxy` 保存到您当前的工作目录。

```
architectbigdata@feasting:~$ wget https://dl.google.com/cloudsql/cloud_sql_proxy.linux.amd64 -O cloud_sql_proxy
--2019-08-05 10:49:39--  https://dl.google.com/cloudsql/cloud_sql_proxy.linux.amd64
正在解析 dl.google.com (dl.google.com)... 172.217.212.136, 172.217.212.190, 172.217.212.91, ...
正在连接 dl.google.com (dl.google.com)|172.217.212.136|:443... 已连接。
已发送 HTTP 请求，正在等待响应... 200 OK
长度：13068633 (12M) [application/octet-stream]
正在保存到：'cloud_sql_proxy'
cloud_sql_proxy     100%[=============================================>]  12.46M  --.-KB/s   用时 0.06s
2019-08-05 10:49:40 (225 MB/s) - 已保存 'cloud_sql_proxy' [13068633/13068633]
architectbigdata@feasting:~$
```

使用以下命令使代理可执行。

```
architectbigdata@feasting:~$ chmod +x cloud_sql_proxy
```

最后，启动 Cloud SQL 代理。在此之前，我们将使用以下命令在当前工作目录中创建一个用于存储代理客户端详细信息的目录

```
architectbigdata@feasting:~$ mkdir tutorialcloudsql
```

并上传我们为服务账号生成的密钥文件，使用“上传文件”选项，如下面图 3-25 所示。

![../images/489070_1_En_3_Chapter/489070_1_En_3_Fig25_HTML.jpg](img/489070_1_En_3_Fig25_HTML.jpg)

图 3-25

将文件上传到虚拟机

导航到下载密钥文件的本地目录并上传。上传完成后，您将看到如图 3-26 所示的通知。

![../images/489070_1_En_3_Chapter/489070_1_En_3_Fig26_HTML.jpg](img/489070_1_En_3_Fig26_HTML.jpg)

图 3-26

文件已上传

现在，使用以下命令启动代理

```
./cloud_sql_proxy -instances= -dir=tutorialcloudsql -credential_file=  &
所有详细信息就绪后，命令如下所示。
./cloud_sql_proxy -instances=democloudsql-248408:us-central1:mysqldb -dir=tutorialcloudsql -credential_file= democloudsql-248408-d272bddebc47.json &
```

输入命令。代理将启动，并显示如下内容

```
architectbigdata@feasting:~$ ./cloud_sql_proxy -instances=democloudsql-248408:us-central1:mysqldb -dir=tutorialclo
udsql -credential_file=democloudsql-248408-d272bddebc47.json &
[2] 21549
architectbigdata@feasting:~$ 2019/08/05 11:12:15 文件描述符的 Rlimits 设置为 {&{8500 1048576}}
2019/08/05 11:12:15 使用凭据文件进行身份验证；email=tutorialservice@democloudsql-248408.iam.gserviceaccount.com
2019/08/05 11:12:15 正在监听 tutorialcloudsql/democloudsql-248408:us-central1:mysqldb 上的 democloudsql-248408:us-central1:mysqldb
2019/08/05 11:12:15 已准备好接受新连接
```

环境准备就绪且代理已启用后，接下来我们来看 Python 代码。为此，我们假设您熟悉 Python 编程。

### Python 程序

首先，我们需要导入以下库：

```
import pymysql
import json
import random as r
import sys
```

接下来，设置以下连接变量：

```
db_user = "root"
db_pass = *******"
db_name = "eatout"
socket_path="/home/adminuser/tutorialcloudsql/democloudsql-248408:us-central1:mysqldb"
```

`db_user`/`db_pass` 是我们的 MySQL 数据库用户凭据。在本示例中，我们使用 `root` 用户。`db_name` 是我们创建用于操作的数据库（`eatout`）。`socket_path` 是在上一步启动代理时创建的文件。

设置好变量后，我们接下来在 `main` 函数中建立连接，并打开游标，以便在后续方法中操作数据库。

```
db_conn = pymysql.connect(unix_socket=socket_path, user=db_user, password=db_pass, db=db_name)
cursor = db_conn.cursor()
```

随后，我们列出所有可供用户操作的选择。针对每个选项，我们创建一个方法。

```
print("Select the operations to perform:")
print("1\. Register Restaurant")
print("2\. Load User Feedback")
print("3\. Fetch the top rated restaurant")
print("4\. Top 2 basis on my input")
print("5\. List users with birthdays in next 7 days from the date specified")
print("6\. List users with any of there occasion in given month")
print("7\. Delete Restaurant")
print("0\. Exit")
operation = input()
# print(operation)
if(operation=='1' or operation == 1):
print("Selected: Register Restaurant")
register_restaurant()
if(operation == '2' or operation == 2):
print("Selected: Load User Feedback")
user_input()
if(operation == '3' or operation== 3):
print("Selected: Fetch top rated restaurant")
query_1()
if (operation == '4' or operation == 4):
print("Selected: Top 2 on the basis of input")
query_2()
if (operation == '5' or operation == 5):
print("Selected: List users with birthday")
query_3()
if (operation == '6' or operation == 6):
print("Selected: List users with any occassion")
query_4()
if (operation == '7' or operation == 7):
print("Selected: Delete Restaurant")
delete_restaurant()
if( operation == '0' or operation == 0):
print("Thank You")
```

最后，在 `main` 函数末尾，我们使用以下代码关闭连接：

```
cursor.close()
db_conn.close()
```

完成所有设置后，`main` 函数如下所示：

```
if __name__ == "__main__":
try:
db_conn = pymysql.connect(unix_socket=socket_path, user=db_user, password=db_pass, db=db_name)
cursor = db_conn.cursor()
while True:
print("Select the operations to perform:")
print("1\. Register Restaurant")
print("2\. Load User Feedback")
print("3\. Fetch the top rated restaurant")
print("4\. Top 2 basis on my input")
print("5\. List users with birthdays in next 7 days from the date specified")
print("6\. List users with any of there occasion in given month")
print("7\. Delete Restaurant")
print("0\. Exit")
operation = input()
# print(operation)
if(operation=='1' or operation == 1):
print("Selected: Register Restaurant")
register_restaurant()
if(operation == '2' or operation == 2):
print("Selected: Load User Feedback")
user_input()
if(operation == '3' or operation== 3):
print("Selected: Fetch top rated restaurant")
query_1()
if (operation == '4' or operation == 4):
print("Selected: Top 2 on the basis of input")
query_2()
if (operation == '5' or operation == 5):
print("Selected: List users with birthday")
query_3()
if (operation == '6' or operation == 6):
print("Selected: List users with any occassion")
query_4()
if (operation == '7' or operation == 7):
print("Selected: Delete Restaurant")
delete_restaurant()
if( operation == '0' or operation == 0):
print("Thank You")
cursor.close()
db_conn.close()
print (db_conn.ping())
break
except Exception as e:
db_conn.close()
print(e)
```

接下来，我们将逐一查看各个方法。先从注册餐厅方法开始。该方法接收一个文件输入，并将数据加载到餐厅表中。

```
def register_restaurant():
"'function to upload restaurant data from file in json format"'
try:
f_name=input("Enter File name to upload Restaurant Data      ")
with open(f_name,'r') as json_file:
line=json_file.readline()
count=1
while line:
input_json1 = json.loads(line)
print(input_json1)
uid = generate_uuid() # function called to generate unique id.
cursor.execute("""INSERT INTO Restaurant VALUES ("%s", "%s", "%s", "%s", "%s")""" % (uid, (input_json1["name"]), (input_json1["cuisine"]), (input_json1["region"]),(input_json1["location"])))
db_conn.commit()
print("Record No - "+ str(count)+ "  Insertion Successful for Restaurant name -- " + (input_json1["name"]))
count += 1
line=json_file.readline()
except Exception as e:
print(e)
```

我们可以看到其中引用了一个用于生成唯一标识符的函数。该函数如下所示；我们生成一个 5 字符的随机标识符。

```
def generate_uuid():
"'Function generating random unique id of 5 digit'"
random_string = "
random_str_seq = "0123456789abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ"
uuid_format = 5
for n in range(uuid_format):
random_string += str(random_str_seq[r.randint(0, len(random_str_seq) - 1)])
return random_string
```

稍后我们在创建新用户时，也会使用相同的函数来生成用户 ID。

接下来，我们来看加载用户反馈数据的方法。电话号码对于我们的用户数据是唯一的。我们首先使用电话号码检查用户是否存在。如果用户已存在，则更新姓名、电子邮件、出生日期、配偶出生日期和纪念日详情，并获取其用户 ID。如果用户是新用户，则插入数据并生成新的用户 ID。获取用户 ID 后，我们再将反馈数据加载到用户反馈表中。

```python
def user_input():
    "' 用于上传用户详情/反馈数据的函数（JSON 格式）'"
    try:
        f_name = input("请输入要上传用户详情和反馈数据的文件名      ")
        with open(f_name, 'r') as json_file:
            line = json_file.readline()
            count = 1
            while line:
                input_user = json.loads(line)
                #pno = str(input_user["pno"])
                rows_count = cursor.execute("""SELECT id FROM UserDetails WHERE phonenumber='%s'""" % (input_user["pno"]))
                records = cursor.fetchone()
                for i in records:
                    ud_id = i[0]
                if rows_count: # 若用户已存在
                    user_update(input_user) # 调用 user_update 函数更新用户详情
                    user_feedback(input_user, ud_id) # 调用 user_feedback 函数插入反馈数据
                else: # 若为新用户
                    ud_id = generate_uuid()
                    user_details(input_user, ud_id) # 调用 user_details 函数插入用户详情
                    user_feedback(input_user, ud_id)  # 调用 user_feedback 函数插入反馈数据
                print(str(count) + " 条记录已成功插入/更新")
                count += 1
                line = json_file.readline()
    except Exception as e:
        print(e)

def user_update(input_json):
    "'用户已存在时更新用户信息的函数'"
    try:
        cursor.execute(
            """update UserDetails set Name = '%s', Emailid='%s', Birthday='%s', SpouseBirthday='%s', Anniversary='%s' where phonenumber='%s'""" % (
                input_json["name"], input_json["emailid"], input_json["selfdob"], input_json["spousedob"], input_json["anniversary"], input_json["pno"],))
        db_conn.commit()
        print("用户记录更新成功 ")
    except Exception as e:
        print(e)

def user_details(input_json=None, ud_id=None):
    "'新用户时插入用户信息的函数'"
    try:
        user_id = ud_id
        cursor.execute("""INSERT into UserDetails VALUES ("%s", "%s", "%s", "%s", "%s","%s","%s")""" % (
            user_id, input_json["name"], input_json["pno"], input_json["emailid"], input_json["selfdob"], input_json["spousedob"], input_json["anniversary"]))
        db_conn.commit()
        print("用户详情记录插入成功")
    except Exception as e:
        print(e)

def user_feedback(input_json=None, us_id=None):
    "'插入反馈信息的函数'"
    try:
        cursor.execute("""INSERT INTO UserFeedback (`UserId`, `VisitDate`, `RestaurantId`, `FoodQuality`,`ServiceQuality`,`Ambience`,`LiveMusic`,`ValueForMoney`,`Cleanliness`,`FoodVariety`) VALUES
        ("%s", "%s", "%s", "%s", "%s","%s","%s","%s","%s","%s")""" % (
            us_id, input_json["dateofvisit"], input_json["restid"], input_json["foodquality"], input_json["servicequality"], input_json["ambience"], input_json["music"], input_json["valueformoney"], input_json["cleanliness"], input_json["foodvariety"]))
        db_conn.commit()
        print("反馈记录插入成功")
    except Exception as e:
        print(e)
```

下一个方法用于删除餐厅；与其他选项类似，我们读取包含待删除餐厅 ID 的文件。

```python
def delete_restaurant():
    "' 根据餐厅 ID 从数据库中删除餐厅数据的函数'"
    try:
        f_name = input("请输入要删除餐厅数据的文件名      ")
        with open(f_name, 'r') as json_file:
            line = json_file.readline()
            while line:
                input_json1 = json.loads(line)
                restid = str(input_json1["id"])
                data = (restid,)
                query = "delete from Restaurant where id= %s"
                rows_count = cursor.execute("""SELECT id FROM Restaurant WHERE id='%s'""" % restid)
                if rows_count > 0:
                    cursor.execute(query, data)
                    db_conn.commit()
                    print(" 餐厅已成功删除")
                else:
                    print("餐厅不存在")
                line = json_file.readline()
    except Exception as e:
        print(e)
```

所有数据操作方法就绪后，接下来我们看看为查询提供的方法。

第一个查询用于获取评分最高的餐厅。在此，我们计算所有参数评分的平均值，然后对所有用户输入的数据取平均值。

```python
def query_1():
    "' 获取评分最高的餐厅 '"
    try:
        cursor.execute("select r1.name from (select restaurantid, avg(((foodquality+servicequality+ambience+livemusic+valueformoney+cleanliness+foodvariety)*1.0)/7) avgratingacrossall from UserFeedback group by restaurantid order by 1 desc limit 1)tbla, Restaurant r1 where tbla.restaurantid=r1.id")
        rows=cursor.fetchall()
        for i in rows:
            print(i)
    except Exception as e:
        print(e)
```

第二个查询用于根据用户提供的两个因素（食物质量和服务质量）来获取餐厅。

```python
def query_2():
    "'根据输入的食物质量或服务质量参数查询前两条记录的查询函数'"
    try:
        print("请输入用于比较餐厅的参数  :")
        parameter = input('请输入 foodquality 或 servicequality')
        if parameter.lower()== 'foodquality':
            cursor.execute("""select r1.name from (select restaurantid, avg(foodquality) avgratingselected from UserFeedback group by restaurantid order by 1 desc limit 2)tbla, Restaurant r1 where tbla.restaurantid=r1.id;""")
        if parameter.lower()=='servicequality':
            cursor.execute("""select r1.name from (select restaurantid, avg(servicequality) avgratingselected from UserFeedback group by restaurantid order by 1 desc limit 2)tbla, Restaurant r1 where tbla.restaurantid=r1.id;""")
        rows=cursor.fetchall()
        for i in rows:
            print(i)
    except Exception as e:
        print(e)
```

第三个和第四个查询是从餐厅角度出发的，其中第三个查询能够找出未来 7 天内过生日的用户。

```python
def query_3():
    "'根据输入的日期查询生日用户列表的查询函数'"
    try:
        print("请输入要检查生日的日期 :")
        date_input = input()
        cursor.execute("""select Name, PhoneNumber, emailId from UserDetails where month(birthday)=month('%s') and day(birthday) between day('%s') and day('%s')+7"""%(date_input,date_input,date_input))
        rows = cursor.fetchall()
        for i in rows:
            print(i)
    except Exception as e:
        print(e)
```

第四个查询返回在指定日期所在月份有任何纪念日的用户。

```python
def query_4():
    "'根据输入的日期查询有任何纪念日的用户列表的查询函数 '"
    try:
        print("请输入要检查纪念日的日期 :")
        date_input = input()
        cursor.execute("""select Name, PhoneNumber, emailId from UserDetails where month(birthday)=month('%s') or month(spousebirthday)=month('%s') and month(anniversary)=month('%s')"""%(date_input,date_input,date_input))
        rows = cursor.fetchall()
        for i in rows:
            print(i)
    except Exception as e:
        print(e)
```

为简化起见，列名、数据库名称和凭据均为硬编码。综合所有内容，完整代码可在 [`https://github.com/architectbigdata/cloudsql`](https://github.com/architectbigdata/cloudsql) 下载。

现在代码已就绪，我们来执行并验证。

### 运行与验证

在执行之前，我们先使用 `CloudShell` 连接到数据库并检查所有表。数据库显示我们的表为空，如下所示。

```
architectbigdata@cloudshell:~ (democloudsql-248408)$ gcloud sql connect mysqldb --user=root
Whitelisting your IP for incoming connection for 5 minutes...done.
Connecting to database with SQL user [root].Enter password:
Welcome to the MariaDB monitor.  Commands end with ; or \g.
Your MySQL connection id is 7276
Server version: 5.7.14-google-log (Google)
Copyright (c) 2000, 2018, Oracle, MariaDB Corporation Ab and others.
Type 'help;' or '\h' for help. Type '\c' to clear the current input statement.
MySQL [(none)]> use eatout;
Reading table information for completion of table and column names
You can turn off this feature to get a quicker startup with -A
Database changed
MySQL [eatout]> show tables;
+------------------+
| Tables_in_eatout |
+------------------+
| Restaurant       |
| UserDetails      |
| UserFeedback     |
+------------------+
3 rows in set (0.19 sec)
MySQL [eatout]> SELECT * FROM Restaurant;
Empty set (0.19 sec)
MySQL [eatout]> SELECT * FROM UserDetails;
Empty set (0.19 sec)
MySQL [eatout]> SELECT * FROM UserFeedback;
Empty set (0.19 sec)
MySQL [eatout]>
```

现在开始执行我们的程序。

### 注意

上述代码需保存在虚拟机上的 `cloud_sql_python` 目录中，文件名为 `tutorial.py`。因此，在执行前请确保代码已保存且目录设置正确。

在 Ubuntu 提示符下输入以下命令：

```
python3 tutorial.py
```

这将显示如下选项：

```
architectbigdata@feasting:~/cloud_sql_python$ python3 tutorial.py
Select the operations to perform:
1\. Register Restaurant
2\. User Feedback
3\. Fetch the top rated restaurant
4\. Top 2 basis on my input
5\. List users with birthdays in next 7 days from the date specified
6\. List users with any of there occasion in given month
7\. Delete Restaurant
0\. Exit
```

由于目前还没有数据，我们从注册餐厅开始。我们选择选项 1。

```
architectbigdata@feasting:~/cloud_sql_python$ python3 tutorial.py
Select the operations to perform:
1\. Register Restaurant
2\. User Feedback
3\. Fetch the top rated restaurant
4\. Top 2 basis on my input
5\. List users with birthdays in next 7 days from the date specified
6\. List users with any of there occasion in given month
7\. Delete Restaurant
0\. Exit

Selected: Register Restaurant
Enter File name to upload Restaurant Data      restaurants.txt
```

系统会提示输入文件名，我们指定为 `restaurants.txt`。文件内容如下所示。

```
{"name":"Pirates of Grill","cuisine":"BBQ","region":"noida","location":"sector 18"}
{"name":"Barbeque Nation","cuisine":"BBQ","region":"noida","location":"sector 18"}
{"name":"Pizza Hut","cuisine":"Fast Food","region":"Ghaziabad","location":"vaishali"}
{"name":"Dominos","cuisine":"Fast Food","region":"Ghaziabad","location":"Kaushambi"}
{"name":"Haldiram","cuisine":"Multi-cuisine","region":"Ghaziabad","location":"Kaushambi"}
{"name":"Bikaner","cuisine":"Multi-cuisine","region":"Ghaziabad","location":"Kaushambi"}
{"name":"Bikaner","cuisine":"Multi-cuisine","region":"Noida","location":"sector 18"}
{"name":"Taj","cuisine":"Multi-cuisine","region":"Delhi","location":"CP"}
```

程序执行时会显示状态，成功完成后，会再次显示操作选择。

```
Selected: Register Restaurant
Enter File name to upload Restaurant Data      restaurants.txt
Record No - 1  Insertion Successful for Restaurant name -- Pirates of Grill
Record No - 2  Insertion Successful for Restaurant name -- Barbeque Nation
Record No - 3  Insertion Successful for Restaurant name -- Pizza Hut
Record No - 4  Insertion Successful for Restaurant name -- Dominos
Record No - 5  Insertion Successful for Restaurant name -- Haldiram
Record No - 6  Insertion Successful for Restaurant name -- Bikaner
Record No - 7  Insertion Successful for Restaurant name -- Bikaner
Record No - 8  Insertion Successful for Restaurant name -- Taj
Select the operations to perform:
1\. Register Restaurant
2\. User Feedback
3\. Fetch the top rated restaurant
4\. Top 2 basis on my input
5\. List users with birthdays in next 7 days from the date specified
6\. List users with any of there occasion in given month
7\. Delete Restaurant
0\. Exit
```

让我们验证 CloudSQL 实例中的数据。我们对 `Restaurant` 表执行 `select` 查询，数据如下。

```
MySQL [eatout]> SELECT * FROM Restaurant;
+-------+------------------+---------------+-----------+-----------+
| id    | Name             | Cuisine       | Region    | Location  |
+-------+------------------+---------------+-----------+-----------+
| 4wHrP | Barbeque Nation  | BBQ           | noida     | sector 18 |
| CRncG | Bikaner          | Multi-cuisine | Ghaziabad | Kaushambi |
| ieFWQ | Haldiram         | Multi-cuisine | Ghaziabad | Kaushambi |
| KR5Vq | Pirates of Grill | BBQ           | noida     | sector 18 |
| MlWwK | Taj              | Multi-cuisine | Delhi     | CP        |
| OHUvB | Bikaner          | Multi-cuisine | Noida     | sector 18 |
| x1gIm | Pizza Hut        | Fast Food     | Ghaziabad | vaishali  |
| X9gWS | Dominos          | Fast Food     | Ghaziabad | Kaushambi |
+-------+------------------+---------------+-----------+-----------+
8 rows in set (0.20 sec)
```

可以看到，所有文件数据都已加载。接下来我们加载用户反馈。我们选择选项 2。

```
Select the operations to perform:
1\. Register Restaurant
2\. User Feedback
3\. Fetch the top rated restaurant
4\. Top 2 basis on my input
5\. List users with birthdays in next 7 days from the date specified
6\. List users with any of there occasion in given month
7\. Delete Restaurant
0\. Exit

Selected: User Feedback
Enter File name to upload User Detail and Feedback Data   userfeedback1.txt
```

和上面一样，系统会提示输入文件名，这里我们指定为 `userfeedback1.txt`。以下是文件 `userfeedback1.txt` 的内容。

```
{"name":"Kishore Kumar","pno":"8974563421","emailid":"kishore_k@gmail.com","selfdob":"1980-01-01","spousedob":"1982-08-10","anniversary":"1996-06-08","dateofvisit":"2019-08-01","restid":"M4OaD","foodquality":3,"servicequality":4,"ambience":5,"music":1,"valueformoney":3,"cleanliness":3,"foodvariety":4}
{"name":"Radhey Shyam","pno":"8774563421","emailid":"ak@gmail.com","selfdob":"1934-03-18","spousedob":"1938-08-18","anniversary":"1961-08-16","dateofvisit":"2019-03-18","restid":"CLnjx","foodquality":5,"servicequality":4,"ambience":5,"music":5,"valueformoney":3,"cleanliness":4,"foodvariety":4}
{"name":"Natasha","pno":"8674563421","emailid":"nat@gmail.com","selfdob":"1984-03-28","spousedob":"1980-03-18","anniversary":"2006-08-18","dateofvisit":"2019-03-18","restid":"RbwsK","foodquality":4,"servicequality":4,"ambience":5,"music":1,"valueformoney":3,"cleanliness":3,"foodvariety":4}
{"name":"Chivi","pno":"8574563421","emailid":"schivi@gmail.com","selfdob":"1990-04-15","spousedob":"1985-02-10","anniversary":"2010-08-01","dateofvisit":"2019-08-01","restid":"RbwsK","foodquality":5,"servicequality":5,"ambience":5,"music":5,"valueformoney":4,"cleanliness":5,"foodvariety":4}
{"name":"Michie","pno":"8474563421","emailid":"michie@gmail.com","selfdob":"2009-06-08","spousedob":"1999-03-15","anniversary":"2019-01-01","dateofvisit":"2019-06-08","restid":"M4OaD","foodquality":3,"servicequality":4,"ambience":5,"music":1,"valueformoney":3,"cleanliness":3,"foodvariety":4}
```

程序执行时会显示状态。

```
Select the operations to perform:
1\. Register Restaurant
2\. User Feedback
3\. Fetch the top rated restaurant
4\. Top 2 basis on my input
5\. List users with birthdays in next 7 days from the date specified
6\. List users with any of there occasion in given month
7\. Delete Restaurant
0\. Exit



已选择：用户反馈  
输入文件名以上传用户详情和反馈数据   userfeedback1.txt  
用户详情记录插入成功  
反馈记录插入成功  
1 条记录成功插入/更新  
用户详情记录插入成功  
反馈记录插入成功  
2 条记录成功插入/更新  
用户详情记录插入成功  
反馈记录插入成功  
3 条记录成功插入/更新  
用户详情记录插入成功  
反馈记录插入成功  
4 条记录成功插入/更新  
用户详情记录插入成功  
反馈记录插入成功  
5 条记录成功插入/更新  
请选择要执行的操作：  
1\. 注册餐厅  
2\. 用户反馈  
3\. 获取评分最高的餐厅  
4\. 根据我的输入获取前 2 名  
5\. 列出指定日期起未来 7 天内过生日的用户  
6\. 列出指定月份内有任何纪念日的用户  
7\. 删除餐厅  
0\. 退出  
```

现在验证一下 `UserDetails` 和 `UserFeedback` 表。可以看到所有数据都已加载。

```
MySQL [eatout]> SELECT * FROM UserDetails
-> ;
+-------+---------------+-------------+---------------------+------------+----------------+-------------+
| id    | Name          | PhoneNumber | EmailId             | Birthday   | SpouseBirthday | Anniversary |
+-------+---------------+-------------+---------------------+------------+----------------+-------------+
| 7Dtzj | Natasha       | 8674563421  | nat@gmail.com       | 1984-03-28 | 1980-03-18     | 2006-08-18  |
| AZDBP | Kishore Kumar | 8974563421  | kishore_k@gmail.com | 1980-01-01 | 1982-08-10     | 1996-06-08  |
| DtTbT | Chivi         | 8574563421  | schivi@gmail.com    | 1990-04-15 | 1985-02-10     | 2010-08-01  |
| iSmwG | Michie        | 8474563421  | michie@gmail.com    | 2009-06-08 | 1999-03-15     | 2019-01-01  |
| xaJSA | Radhey Shyam  | 8774563421  | ak@gmail.com        | 1934-03-18 | 1938-08-18     | 1961-08-16  |
+-------+---------------+-------------+---------------------+------------+----------------+-------------+
5 rows in set (0.20 sec)
MySQL [eatout]> SELECT * FROM UserFeedback;
+--------+--------------+------------+-------------+----------------+----------+-----------+---------------+-------------+-------------+------------+
| UserId | RestaurantId | VisitDate  | FoodQuality | ServiceQuality | Ambience | LiveMusic | ValueForMoney | Cleanliness | FoodVariety | FeedbackId |
+--------+--------------+------------+-------------+----------------+----------+-----------+---------------+-------------+-------------+------------+
| AZDBP  | 4wHrP        | 2019-08-01 |           3 |              4 |        5 |         1 |             3 |           3 |           4 |         10 |
| xaJSA  | KR5Vq        | 2019-03-18 |           5 |              4 |        5 |         5 |             3 |           4 |           4 |         11 |
| 7Dtzj  | KR5Vq        | 2019-03-18 |           4 |              4 |        5 |         1 |             3 |           3 |           4 |         12 |
| DtTbT  | KR5Vq        | 2019-08-01 |           5 |              5 |        5 |         5 |             4 |           5 |           4 |         13 |
| iSmwG  | 4wHrP        | 2019-06-08 |           3 |              4 |        5 |         1 |             3 |           3 |           4 |         14 |
+--------+--------------+------------+-------------+----------------+----------+-----------+---------------+-------------+-------------+------------+
5 rows in set (0.20 sec)
MySQL [eatout]>
```

现在再次选择选项 2，并使用不同的文件名 *userfeedback2.txt*。

```
请选择要执行的操作：
1\. 注册餐厅
2\. 用户反馈
3\. 获取评分最高的餐厅
4\. 根据我的输入获取前 2 名
5\. 列出指定日期起未来 7 天内过生日的用户
6\. 列出指定月份内有任何纪念日的用户
7\. 删除餐厅
0\. 退出

已选择：用户反馈
输入文件名以上传用户详情和反馈数据      userfeedback2.txt
```

以下是文件 `userfeedback2.txt` 的内容。

```
{"name":"Kishore Kumar","pno":"8974563421","emailid":"kishore_kumar@gmail.com","selfdob":"1970-01-01","spousedob":"1980-08-10","anniversary":"1994-06-08","dateofvisit":"2019-08-01","restid":"CRncG","foodquality":3,"servicequality":4,"ambience":5,"music":1,"valueformoney":3,"cleanliness":3,"foodvariety":4}
{"name":"Mickey Sharma","pno":"9999993421","emailid":"mickey@gmail.com","selfdob":"1945-08-17","spousedob":"1938-08-18","anniversary":"1960-05-16","dateofvisit":"2019-08-01","restid":"X9gWS","foodquality":5,"servicequality":4,"ambience":5,"music":5,"valueformoney":3,"cleanliness":4,"foodvariety":4}
```

选项 2 对应的 Python 程序输出如下：

```
输入文件名以上传用户详情和反馈数据   userfeedback2.txt
用户记录更新成功
反馈记录插入成功
1 条记录成功插入/更新
用户详情记录插入成功
反馈记录插入成功
2 条记录成功插入/更新
请选择要执行的操作：
```

现在验证一下这些表，

```
MySQL [eatout]> SELECT * FROM UserDetails;
+-------+---------------+-------------+-------------------------+------------+----------------+-------------+
| id    | Name          | PhoneNumber | EmailId                 | Birthday   | SpouseBirthday | Anniversary |
+-------+---------------+-------------+-------------------------+------------+----------------+-------------+
| 7Dtzj | Natasha       | 8674563421  | nat@gmail.com           | 1984-03-28 | 1980-03-18     | 2006-08-18  |
| AZDBP | Kishore Kumar | 8974563421  | kishore_kumar@gmail.com | 1970-01-01 | 1980-08-10     | 1994-06-08  |
| DtTbT | Chivi         | 8574563421  | schivi@gmail.com        | 1990-04-15 | 1985-02-10     | 2010-08-01  |
| iSmwG | Michie        | 8474563421  | michie@gmail.com        | 2009-06-08 | 1999-03-15     | 2019-01-01  |
| LZZId | Mickey Sharma | 9999993421  | mickey@gmail.com        | 1945-08-17 | 1938-08-18     | 1960-05-16  |
| xaJSA | Radhey Shyam  | 8774563421  | ak@gmail.com            | 1934-03-18 | 1938-08-18     | 1961-08-16  |
+-------+---------------+-------------+-------------------------+------------+----------------+-------------+
6 rows in set (0.19 sec)
MySQL [eatout]> SELECT * FROM UserFeedback;
+--------+--------------+------------+-------------+----------------+----------+-----------+---------------+-------------+-------------+------------+
| UserId | RestaurantId | VisitDate  | FoodQuality | ServiceQuality | Ambience | LiveMusic | ValueForMoney | Cleanliness | FoodVariety | FeedbackId |
+--------+--------------+------------+-------------+----------------+----------+-----------+---------------+-------------+-------------+------------+
| AZDBP  | 4wHrP        | 2019-08-01 |           3 |              4 |        5 |         1 |             3 |           3 |           4 |         10 |
| xaJSA  | KR5Vq        | 2019-03-18 |           5 |              4 |        5 |         5 |             3 |           4 |           4 |         11 |
| 7Dtzj  | KR5Vq        | 2019-03-18 |           4 |              4 |        5 |         1 |             3 |           3 |           4 |         12 |
| DtTbT  | KR5Vq        | 2019-08-01 |           5 |              5 |        5 |         5 |             4 |           5 |           4 |         13 |
| iSmwG  | 4wHrP        | 2019-06-08 |           3 |              4 |        5 |         1 |             3 |           3 |           4 |         14 |
| AZDBP  | CRncG        | 2019-08-01 |           3 |              4 |        5 |         1 |             3 |           3 |           4 |         15 |
| LZZId  | X9gWS        | 2019-08-01 |           5 |              4 |        5 |         5 |             3 |           4 |           4 |         16 |
+--------+--------------+------------+-------------+----------------+----------+-----------+---------------+-------------+-------------+------------+
7 rows in set (0.19 sec)
MySQL [eatout]>
```

我们可以看到`Kishore Kumar`是一位已有用户，他的数据已更新，同时新用户的数据也已创建。两位用户的反馈也已保存。

数据就绪后，我们来运行查询部分。首先选择选项 5 来显示评分最高的餐厅，输出如下。

```
Select the operations to perform:
1\. Register Restaurant
2\. User Feedback
3\. Fetch the top rated restaurant
4\. Top 2 basis on my input
5\. List users with birthdays in next 7 days from the date specified
6\. List users with any of there occasion in given month
7\. Delete Restaurant
0\. Exit

Selected: Fetch the top rated restaurant
('Dominos',)
```

接下来我们选择选项 6，并将参数指定为“Food Quality”。输出如下。

```
Select the operations to perform:
1\. Register Restaurant
2\. User Feedback
3\. Fetch the top rated restaurant
4\. Top 2 basis on my input
5\. List users with birthdays in next 7 days from the date specified
6\. List users with any of there occasion in given month
7\. Delete Restaurant
0\. Exit

Selected: Top 2 basis on my input
foodquality
('Dominos',)
('Pirates of Grill',)
```

接着我们选择查询，显示在日期 2019-08-12 之后 7 天内过生日的用户，输出如下。

```
Select the operations to perform:
1\. Register Restaurant
2\. User Feedback
3\. Fetch the top rated restaurant
4\. Top 2 basis on my input
5\. List users with birthdays in next 7 days from the date specified
6\. List users with any of there occasion in given month
7\. Delete Restaurant
0\. Exit

Selected: List users with birthdays in next 7 days from the date specified
2019-08-12
('Mickey Sharma', '9999993421', 'mickey@gmail.com')
```

接下来，我们列出在八月份有任何特殊纪念日的用户。输出如下。

```
Select the operations to perform:
1\. Register Restaurant
2\. User Feedback
3\. Fetch the top rated restaurant
4\. Top 2 basis on my input
5\. List users with birthdays in next 7 days from the date specified
6\. List users with any of there occasion in given month
7\. Delete Restaurant
0\. Exit

Selected: List users with any of there occasion in given month
2019-08-01
('Mickey Sharma', '9999993421', 'mickey@gmail.com')
('Radhey Shyam', '8774563421', 'ak@gmail.com')
```

最后，我们注销餐厅 Taj 和 Pizza Hut。选择选项 7 并指定文件`delete.txt`。

```
Select the operations to perform:
1\. Register Restaurant
2\. User Feedback
3\. Fetch the top rated restaurant
4\. Top 2 basis on my input
5\. List users with birthdays in next 7 days from the date specified
6\. List users with any of there occasion in given month
7\. Delete Restaurant
0\. Exit

Selected: Delete Restaurant
Enter File name to Delete Restaurant Data      delete.txt
```

以下是文件`delete.txt`的内容，其中的 id 为待删除的餐厅 ID。

```
{"id":"FYGvI"}
{"id":"wEekQ"}
```

数据删除后，程序输出如下所示。

```
Enter File name to Delete Restaurant Data      delete.txt
Restaurant Successfully Deleted
Restaurant Successfully Deleted
```

我们来验证一下，CloudSQL 的输出如下所示。

```
MySQL [eatout]> SELECT * FROM Restaurant;
+-------+------------------+---------------+-----------+-----------+
| id    | Name             | Cuisine       | Region    | Location  |
+-------+------------------+---------------+-----------+-----------+
| 4wHrP | Barbeque Nation  | BBQ           | noida     | sector 18 |
| CRncG | Bikaner          | Multi-cuisine | Ghaziabad | Kaushambi |
| ieFWQ | Haldiram         | Multi-cuisine | Ghaziabad | Kaushambi |
| KR5Vq | Pirates of Grill | BBQ           | noida     | sector 18 |
| OHUvB | Bikaner          | Multi-cuisine | Noida     | sector 18 |
| X9gWS | Dominos          | Fast Food     | Ghaziabad | Kaushambi |
+-------+------------------+---------------+-----------+-----------+
6 rows in set (0.20 sec)
MySQL [eatout]>
```

我们输入 0 退出程序。

```
Select the operations to perform:
1\. Register Restaurant
2\. User Feedback
3\. Fetch the top rated restaurant
4\. Top 2 basis on my input
5\. List users with birthdays in next 7 days from the date specified
6\. List users with any of there occasion in given month
7\. Delete Restaurant
0\. Exit

Thank You
```

在体验了 CloudSQL 的所有乐趣之后，现在是时候收尾了。

## 总结

我们必须确保进行清理，以节省宝贵的资源和资金，因为我们将根据实例的运行时间来付费。这一步非常简单。首先，让我们删除计算实例。

打开左侧导航菜单，在“计算”部分下找到“Compute Engine”，然后选择“VM 实例”。它会列出所有已配置的实例。只需点击实例名称，进入你的 VM 实例详情页面。图 3-27 展示了实例详情页面。点击“删除”。

![../images/489070_1_En_3_Chapter/489070_1_En_3_Fig27_HTML.jpg](img/489070_1_En_3_Fig27_HTML.jpg)

图 3-27

VM 实例详情页面

图 3-28 展示了“删除 VM 实例”提示。点击“删除”进行确认。

![../images/489070_1_En_3_Chapter/489070_1_En_3_Fig28_HTML.jpg](img/489070_1_En_3_Fig28_HTML.jpg)

图 3-28

删除 VM 实例提示

几秒钟内，VM 将被删除，所有相关资源将被释放和清除。

接下来，让我们删除我们的 CloudSQL 实例。导航到“实例详情”页面，方法是在“存储”部分下选择“SQL”，然后从显示的列表中点击你的实例名称。图 3-29 展示了 CloudSQL 实例详情页面。点击“删除”。

![../images/489070_1_En_3_Chapter/489070_1_En_3_Fig29_HTML.jpg](img/489070_1_En_3_Fig29_HTML.jpg)

图 3-29

CloudSQL 实例详情页面

图 3-30 展示了 CloudSQL 实例删除提示。指定实例 ID，然后点击“删除”。

![../images/489070_1_En_3_Chapter/489070_1_En_3_Fig30_HTML.jpg](img/489070_1_En_3_Fig30_HTML.jpg)

图 3-30

CloudSQL 实例删除提示

与计算实例类似，CloudSQL 实例也将在几秒钟内被删除，所有相关资源将被释放和清除。

## 章节小结

现在我们已经使用 Cloud Shell 操作了 CloudSQL 实例，并且还使用该数据库实例构建了我们的 Python 应用程序 Feast Out，在下一章中，让我们看看为生产环境设置 Cloud SQL 实例需要做哪些事情。