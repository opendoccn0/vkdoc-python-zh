# 3. 使用 CloudSQL

现在我们已经配置了 CloudSQL 实例，让我们开始使用它。在本章中，我们将使用上一章配置的 MySQL 实例 *mysqldb*。在上一章中，我们还使用了实例详细信息页面来管理我们的实例，我们查看了各种可用选项；这些选项使我们能够使用 Cloud Console 操作实例及其数据库。

现在，让我们先看看如何使用 Cloud Shell 访问和操作实例，然后我们将用 Python 开发一个小程序，通过 Python API 访问实例及其数据。让我们开始使用 Cloud Shell。

本章涵盖

*   使用 Cloud Shell 操作 CloudSQL

*   创建一个使用 CloudSQL 的 Python 程序

## Cloud Shell 入门

本演练将连接到 *mysqldb* 实例，创建数据库和表，将数据加载到创建的表中，并运行一些示例查询。

导航到 [`https://console.cloud.google.com/`](https://console.cloud.google.com/)。使用您的 Google 帐户登录，并选择我们在上一章中为使用 CloudSQL 创建的项目 *DemoCloudSQL*。现在是时候切换到 Cloud Shell 了。激活 Cloud Shell。

```
Welcome to Cloud Shell! Type "help" to get started.
Your Cloud Platform project in this session is set to democloudsql-248408.
Use "gcloud config set project [PROJECT_ID]" to change to a different project.
architectbigdata@cloudshell:~ (democloudsql-248408)$
```

对于以下所有命令行操作，我们将使用 *gcloud* 工具。



### 连接到数据库

首先，让我们通过以下命令检查是否能查看到我们的 CloudSQL 实例：`gcloud sql instances list`

```
architectbigdata@cloudshell:~ (democloudsql-248408)$ gcloud sql instances list
NAME     DATABASE_VERSION  LOCATION       TIER              PRIMARY_ADDRESS  PRIVATE_ADDRESS  STATUS
mysqldb  MYSQL_5_7         us-central1-a  db-n1-standard-1  35.193.44.13     -                RUNNABLE
architectbigdata@cloudshell:~ (democloudsql-248408)$
```

现在我们可以确定实例已启动并正在运行，查看 Status 字段，显示为 ***RUNNABLE***。接下来我们开始连接它。我们将使用命令 `gcloud sql connect [Instance_Name] –user=[User]`

其中 *[Instance_Name]* 是我们要连接的实例，*[User]* 是用于连接 MySQL 的用户。在本例中，我们的实例是 *mysqldb*，并且在创建实例时只指定了一个用户，即 *root* 用户。完整输入所有参数后的命令如下所示：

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

登录 Google Web 控制台后，导航到 CloudSQL 实例列表。从列表中选择实例，进入实例详情页面。进入实例详情页面后，在“概览”选项卡中有一个*连接到此实例*卡片，如图 3-1 所示，其中列出了多种选项。其中一个选项是使用 Cloud Shell 连接。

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

现在我们已经连接到实例。接下来，我们使用 *Create Database* 命令创建一个名为 *classof97* 的数据库。成功创建数据库后，将显示以下提示信息：

```
MySQL [(none)]> CREATE DATABASE classof97;
Query OK, 1 row affected (0.19 sec)
MySQL [(none)]>
```

让我们使用 *USE* 命令切换到该数据库。

```
use classof97;
```

一旦数据库切换成功，MySQL 提示符会发生变化，反映当前数据库的名称。

```
MySQL [(none)]> use classof97;
Database changed
MySQL [classof97]>
```

*Show tables* 命令用于显示该数据库中存在的表。由于这是一个新创建的数据库，因此目前没有表存在。

```
MySQL [classof97]> show tables;
Empty set (0.20 sec)
MySQL [classof97]>
```

### 创建表

接下来，我们在 *classof97* 数据库中创建 *students* 表。Create table 命令与任何 MySQL 的 create table 命令相同：指定列的名称和数据类型，然后指定主键。在本例中，students 表有两列：*id* 和 *name*。*Id* 是表的主键。

这转化为如下的 MySQL 创建语句：

```
CREATE TABLE students(
id INT NOT NULL AUTO_INCREMENT,
Name VARCHAR(100) NOT NULL,
PRIMARY KEY (id)
);
```

在 *classof97* 数据库中执行该命令，如下所示：

```
MySQL [classof97]> CREATE TABLE students(
-> id INT NOT NULL AUTO_INCREMENT,
-> Name VARCHAR(100) NOT NULL,
-> PRIMARY KEY (id)
-> );
Query OK, 0 rows affected (0.23 sec)
MySQL [classof97]>
```

现在运行 *Show Tables* 命令。它将显示我们刚刚创建的表。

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

现在表已经创建好了，接下来我们使用 *insert* 命令向表中加载一些示例数据，如下所示：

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

了解更多关于 MySQL 命令的信息，请访问 [`https://dev.mysql.com/doc/refman/5.7/en/sql-syntax.htm`](https://dev.mysql.com/doc/refman/5.7/en/sql-syntax.htm)

输入 *exit* 退出 MySQL 实例。

```
MySQL [classof97]> exit
Bye
architectbigdata@cloudshell:~ (democloudsql-248408)$
```

### 注意

连接 PostgreSQL 实例和基本查询的方法在所有 SQL 数据库中都是相同的，但在更复杂的查询中可能存在一些差异。要了解更多关于 PostgreSQL 命令的信息，请参考 [`https://www.postgresql.org/docs/9.6/sql-commands.html`](https://www.postgresql.org/docs/9.6/sql-commands.html)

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

下载完成后，我们会得到一个名为 *testsql.zip* 的压缩文件。使用命令 `ls-l` 进行验证。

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

这会在当前工作目录中创建一个 *test_db-master* 目录。使用 ***cd*** 命令切换到 *test_db-master* 目录。

```
architectbigdata@cloudshell:~ (democloudsql-248408)$ cd test_db-master
architectbigdata@cloudshell:~/test_db-master (democloudsql-248408)$
```

使用 *ls –l* 命令列出目录内容，我们会看到一个名为 ***employees.sql*** 的文件。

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

让我们使用 *vi* 查看 *employees.sql* 文件的内容。

```
architectbigdata@cloudshell:~/test_db-master (democloudsql-248408)$ vi employees.sql
```

该文件包含用于创建 *employees* 数据库及其所有相关表的 SQL 语句，以及用于向所创建的表中插入数据的加载数据语句。图 3-2 显示了文件内容。

![../images/489070_1_En_3_Chapter/489070_1_En_3_Fig2_HTML.jpg](img/489070_1_En_3_Fig2_HTML.jpg)

图 3-2

employees.sql

现在我们已经查看了文件内容，接下来执行 *employees.sql* 文件中包含的 SQL 脚本。使用以下命令连接到我们的 MySQL 实例并执行文件内容。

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

现在我们已经创建了包含模式和数据的数据库，接下来使用 *gcloud sql connect* 命令重新连接到我们的 SQL 实例。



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

在表上运行 *describe* 命令以查看表结构。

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

**查询 1：按入职年份查找所有员工的平均薪资**

```
select year(e.hire_date) joiningyear, avg(s.salary) avgsalary
from employees e, salaries s
where e.emp_no = s.emp_no
group by year(e.hire_date);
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

**查询 2：按入职年份查找最高薪资**

```
select year(e.hire_date) joiningyear, max(s.salary) avgsalary
from employees e, salaries s
where e.emp_no = s.emp_no
group by year(e.hire_date);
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

**查询 3：按部门查找员工数量**

```
select d.dept_name, count(de.emp_no) empcount
from departments d, current_dept_emp de
where d.dept_no = de.dept_no
group by d.dept_name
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

**查询 4：查找 1997 年入职的员工按月统计的数量**

```
select month(hire_date) hiremonth, count(emp_no) empcount
from employees
where year(hire_date) = 1997
group by month(hire_date);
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

**查询 5：查找 1997 年不同月份入职的女性员工的最高薪资**



```
select month(e.hire_date) hiremonth, max(s.salary) maxsalary
from employees e, salaries s
where e.emp_no = s.emp_no AND year(e.hire_date) = 1997
and e.gender = 'f'
group by month(e.hire_date);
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

我们将使用之前配置好的 *DemoCloudSQL* 项目和 *mysqldb* 实例来创建数据库。

### 数据库模式

激活 Cloud Shell，连接到实例。使用以下命令创建我们的数据库 *eatout*。

```
MySQL [(none)]> CREATE DATABASE eatout;
Query OK, 1 row affected (0.19 sec)
```

数据库创建完成后，让我们使用 *use* 命令切换到该数据库，如下所示。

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

在数据库 *eatout* 上运行该语句，如下所示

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

在后续页面中，我们选择“新 VM 实例”选项，并为实例指定名称。在本示例中，我们将实例命名为 *feasting*。图 3-5 显示了已选择的启动磁盘。点击启动磁盘旁边的 ***更改*** 按钮。

![../images/489070_1_En_3_Chapter/489070_1_En_3_Fig5_HTML.jpg](img/489070_1_En_3_Fig5_HTML.jpg)

图 3-5

更改启动磁盘

图 3-6 显示了可用的映像。在 *操作系统映像* 部分下方显示的列表中，选择 ***Ubuntu 18.04 LTS***，然后点击 ***选择*** 按钮。

![../images/489070_1_En_3_Chapter/489070_1_En_3_Fig6_HTML.jpg](img/489070_1_En_3_Fig6_HTML.jpg)

图 3-6

用于创建启动磁盘的映像或快照

保持其余配置不变。填写完所有输入后，表单如图 3-7 所示。

![../images/489070_1_En_3_Chapter/489070_1_En_3_Fig7_HTML.jpg](img/489070_1_En_3_Fig7_HTML.jpg)

图 3-7

已配置的新 VM 实例

点击 *创建* 开始创建 VM 实例。VM 配置完成后，它将列在“VM 实例”页面中，如图 3-8 所示。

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

如果出现提示，请键入 Y（表示“是”）并按 Enter 键确认。开发环境准备就绪后，接下来我们按照步骤使用代理连接到我们的 CloudSQL 实例。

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

在文本框中输入 *CloudSQL*。图 3-13 显示了结果。从显示的结果中选择“Cloud SQL Admin API”。

![../images/489070_1_En_3_Chapter/489070_1_En_3_Fig13_HTML.jpg](img/489070_1_En_3_Fig13_HTML.jpg)

图 3-13

CloudSQL API 结果

这将带我们进入“Cloud SQL Admin API”页面，如图 3-14 所示。您会看到 ***启用*** 按钮。

![../images/489070_1_En_3_Chapter/489070_1_En_3_Fig14_HTML.jpg](img/489070_1_En_3_Fig14_HTML.jpg)

图 3-14

Cloud SQL Admin API

### 注意

如果 API 已经启用，我们将看到一个绿色的图标，显示“API 已启用”，并且“启用”按钮将被“管理”按钮取代。

点击 *启用*，这将启用 API，并且控制权将重定向回信息中心，我们可以在“详细信息”卡片中验证状态。激活状态将显示为“已启用”，如下方图 3-15 所示。

![../images/489070_1_En_3_Chapter/489070_1_En_3_Fig15_HTML.jpg](img/489070_1_En_3_Fig15_HTML.jpg)

图 3-15

详细信息卡片



### 创建服务账号

接下来，我们将使用云控制台创建一个带密钥的服务账号，用于从本地机器进行连接。打开左侧导航菜单，导航至 *IAM 与管理*，然后选择*服务账号*选项，如图 3-16 所示。

![../images/489070_1_En_3_Chapter/489070_1_En_3_Fig16_HTML.jpg](img/489070_1_En_3_Fig16_HTML.jpg)

图 3-16

左侧导航菜单中的服务账号选项

这将带我们进入所选项目 DemoCloudSQL 的服务账号页面。

图 3-17 展示了服务账号页面。您会看到一个 Compute Engine 默认服务账号，以及一个创建服务账号链接，如下所示。

![../images/489070_1_En_3_Chapter/489070_1_En_3_Fig17_HTML.jpg](img/489070_1_En_3_Fig17_HTML.jpg)

图 3-17

DemoCloudSQL 项目的默认服务账号

点击 ***创建服务账号***，然后按照以下步骤创建一个带密钥的服务账号。图 3-18 展示了提供服务账号详细信息的第一个步骤。在本示例中，我们将创建服务账号 *tutorialservice*。输入名称，ID 将自动生成。点击 *创建*。

![../images/489070_1_En_3_Chapter/489070_1_En_3_Fig18_HTML.jpg](img/489070_1_En_3_Fig18_HTML.jpg)

图 3-18

服务账号详细信息页面

这将带我们进入角色访问界面，如图 3-19 所示。在此界面中，在*角色*中选择 ***Cloud SQL 管理员***，然后点击 *继续*。

![../images/489070_1_En_3_Chapter/489070_1_En_3_Fig19_HTML.jpg](img/489070_1_En_3_Fig19_HTML.jpg)

图 3-19

为服务账号分配角色

这将带我们进入下一个界面，我们将在此创建密钥。图 3-20 展示了该界面。点击 *创建密钥* 按钮。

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

在继续执行下一条命令之前，请确保没有看到任何警告或错误信息。在出现提示时，输入 Y（表示是）并按回车键确认。安装好 Cloud SDK 后，让我们运行以下命令来配置 gcloud。输入命令：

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

我们选择 ***使用新账号登录***。当提示时，输入 Y 并按回车键。系统会生成一个链接，用于获取验证码，需要在下一步中输入该验证码。点击该链接。第一个界面会提示选择您的 Google 账号。登录后，您将被重定向到如图 3-23 所示的界面。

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

我们选择 CloudSQL 项目 *democloudsql*。这将设置我们的项目，并提示配置默认计算区域和可用区，指定 N，然后我们就完成了云 SDK 的配置，如下所示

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

在提示时，输入 Y（是）并按回车。这将生成一个链接供我们获取验证码，访问该 URL，在提示处输入验证码即可。凭据将保存到文件中，如下所示。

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

这会将 *cloud_sql_proxy* 保存到您当前的工作目录。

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

***db_user/db_pass*** 是我们的 MySQL 数据库用户凭据。在本示例中，我们使用 root 用户。***db_name*** 是我们创建用于操作的数据库（*eatout*）。***socket_path*** 是在上一步启动代理时创建的文件。

设置好变量后，我们接下来在 main 函数中建立连接，并打开游标，以便在后续方法中操作数据库。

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

最后，在 main 函数末尾，我们使用以下代码关闭连接：

```
cursor.close()
db_conn.close()
```

完成所有设置后，main 函数如下所示：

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
"'Function generating random unique id of 5 digit"'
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
"' 用于上传用户详情/反馈数据的函数（JSON 格式）"'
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
"'用户已存在时更新用户信息的函数"'
try:
cursor.execute(
"""update UserDetails set Name = '%s', Emailid='%s', Birthday='%s', SpouseBirthday='%s', Anniversary='%s' where phonenumber='%s'""" % (
input_json["name"], input_json["emailid"], input_json["selfdob"], input_json["spousedob"], input_json["anniversary"], input_json["pno"],))
db_conn.commit()
print("用户记录更新成功 ")
except Exception as e:
print(e)
def user_details(input_json=None, ud_id=None):
"'新用户时插入用户信息的函数"'
try:
user_id = ud_id
cursor.execute("""INSERT into UserDetails VALUES ("%s", "%s", "%s", "%s", "%s","%s","%s")""" % (
user_id, input_json["name"], input_json["pno"], input_json["emailid"], input_json["selfdob"], input_json["spousedob"], input_json["anniversary"]))
db_conn.commit()
print("用户详情记录插入成功")
except Exception as e:
print(e)
def user_feedback(input_json=None, us_id=None):
"'插入反馈信息的函数"'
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
"' 根据餐厅 ID 从数据库中删除餐厅数据的函数"'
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
"' 获取评分最高的餐厅 "'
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
"'根据输入的食物质量或服务质量参数查询前两条记录的查询函数"'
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
"'根据输入的日期查询生日用户列表的查询函数"'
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
"'根据输入的日期查询有任何纪念日的用户列表的查询函数 "'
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

在执行之前，我们先使用 CloudShell 连接到数据库并检查所有表。数据库显示我们的表为空，如下所示。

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

系统会提示输入文件名，我们指定为 *restaurants.txt*。文件内容如下所示。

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

让我们验证 CloudSQL 实例中的数据。我们对 Restaurant 表执行 select 查询，数据如下。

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

和上面一样，系统会提示输入文件名，这里我们指定为 *userfeedback1.txt*。以下是文件 *userfeedback1.txt* 的内容。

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

现在验证一下 *UserDetails* 和 *UserFeedback* 表。可以看到所有数据都已加载。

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

以下是文件 userfeedback2.txt 的内容。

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

我们可以看到*Kishore Kumar*是一位已有用户，他的数据已更新，同时新用户的数据也已创建。两位用户的反馈也已保存。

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

最后，我们注销餐厅 Taj 和 Pizza Hut。选择选项 7 并指定文件*delete.txt*。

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

以下是文件*delete.txt*的内容，其中的 id 为待删除的餐厅 ID。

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

# 4. 管理 CloudSQL

我们的示例应用程序已经就绪，现在我们已经熟悉了如何操作 CloudSQL 以及如何在 Python 应用程序中使用它。接下来，让我们看看在将数据库实例迁移到在线（生产）环境时，哪些活动是重要的。大多数管理员在日常工作中会涉及以下活动：

*   使用安全连接授权数据库访问
*   启用备份以进行数据恢复
*   运行维护活动，确保实例通过版本升级和安全补丁保持最新状态
*   管理实例资源
*   调整数据库参数以优化性能
*   确保实例保持高可用性
*   分析日志以诊断实例问题

CloudSQL 作为一个完全托管的数据库，为我们处理了所有这些活动。在完全托管的云服务中，管理功能与由企业自身管理的数据库处理方式截然不同。图 4-1 展示了本地数据库与完全托管数据库之间处理活动的差异。

![../images/489070_1_En_4_Chapter/489070_1_En_4_Fig1_HTML.jpg](img/489070_1_En_4_Fig1_HTML.jpg)

图 4-1

本地数据库 vs. 托管数据库

这些管理活动是可配置的，Google 允许我们在配置实例时或从“实例详情”页面使用“高级配置”选项来管理这些配置。

其中许多配置都带有预配置的默认选项。让我们逐一了解每项活动并查看其配置。

### 注意

下面讨论的所有活动对于 CloudSQL 的两种数据库引擎（MySQL 和 PostgreSQL）都是通用的。如果存在差异，我们会在进行过程中指出。

在开始配置活动之前，让我们先创建一个 SQL 实例。对于本章中的示例，让我们使用 DemoCloudSQL 项目中的基本配置创建一个名为 *mysqllive* 的实例，如下面的图 4-2 所示。

![../images/489070_1_En_4_Chapter/489070_1_En_4_Fig2_HTML.jpg](img/489070_1_En_4_Fig2_HTML.jpg)

图 4-2

mysqllive 实例配置页面

在本章中，我们将涵盖：

*   实例访问管理
*   高可用性和可扩展性配置选项
*   备份与恢复
*   维护和资源管理
*   用于诊断的日志

让我们首先从保护实例的访问开始。

## 授权与安全

保护数据库实例的访问至关重要。在某些情况下，当我们处理开发或测试环境时，可以暂时忽略安全性并允许对实例的开放访问；然而，当我们迁移到在线（生产）环境并开始处理实际数据时，不安全的配置可能会带来风险，例如，考虑一个处理信用卡详细信息的应用程序。将数据库对所有连接开放将导致灾难，从而危及数据库安全。

让我们看看保护 CloudSQL 实例访问的方法。这取决于访问方式。

### 授权网络

如果访问 CloudSQL 实例的应用程序 VM 分布在不同的网络（跨多个提供商）中，但分配了静态 IP 地址，那么我们可以使用“连接”部分来授权网络，仅限制来自已配置网络的连接。导航到实例详情页面。选择“连接”选项卡。图 4-3 展示了“连接”选项卡。

![../images/489070_1_En_4_Chapter/489070_1_En_4_Fig3_HTML.jpg](img/489070_1_En_4_Fig3_HTML.jpg)

图 4-3

连接选项卡

点击“添加网络”按钮。这使我们能够添加一个新的网络进行授权，如图 4-4 所示。

![../images/489070_1_En_4_Chapter/489070_1_En_4_Fig4_HTML.jpg](img/489070_1_En_4_Fig4_HTML.jpg)

图 4-4

添加新网络

使用 ***CIDR*** 表示法添加网络。让我们看几个 CIDR 表示法的例子。如果我们有一个需要限制访问的单个实例，例如 199.27.25.21，我们应该将 CIDR 表示法指定为 199.27.25.21/32。使用 /32 表示该 IP 是一个精确 IP。

如果我们有一系列遵循某种模式的实例，例如 IP 地址从 199.27.25.1 到 199.27.25.24 的实例，其模式是只有最后一个数字在变化。在这种情况下，我们可以使用 CIDR 表示法 199.27.25.0/24 来添加网络。使用 /24 表示前三个数字是固定的，只有最后一个数字变化。

配置完成后，点击“保存”。这将更新授权网络列表。此配置在网络级别限制访问。这将使实例对未授权的网络不可见。

尽管上述配置限制了对我们 CloudSQL 实例的访问，但来自授权网络的通信仍然是未加密的（这是 CloudSQL 的默认特性）。此默认设置可能导致传输中的数据被截获，从而导致数据泄露。

在处理敏感数据（例如信用卡详细信息、银行账户详细信息、个人身份信息）时，保护传输中的数据至关重要。接下来，让我们看看用于保护传输中数据的 CloudSQL 配置。



#### 传输中的数据

建议在授权网络上使用 **SSL（安全套接层）** 来保护传输中的数据安全。

对于刚接触 SSL 的用户，SSL 是一种标准方式，用于在不安全的公共网络上，将敏感数据从 A 点（Web 服务器）安全地发送到 B 点（CloudSQL 实例）。在此过程中，他人可能会拦截并捕获信息，或充当中间人，在传输过程中操纵数据。

接下来，我们来看看为我们的实例 *mysqllive* 启用基于 SSL 连接的步骤。在实例详情页面中点击 *连接* 选项卡。图 4-5 显示了该选项卡下方的 SSL 连接部分。点击 ***仅允许 SSL 连接***。

![../images/489070_1_En_4_Chapter/489070_1_En_4_Fig5_HTML.jpg](img/489070_1_En_4_Fig5_HTML.jpg)

图 4-5

SSL 连接

几秒钟后，设置将更新为仅允许安全连接，该部分将如图 4-6 所示。

![../images/489070_1_En_4_Chapter/489070_1_En_4_Fig6_HTML.jpg](img/489070_1_En_4_Fig6_HTML.jpg)

图 4-6

SSL 连接已启用

要从客户端建立安全连接，我们需要以下内容：

*   服务器 CA 证书
*   客户端证书
*   客户端私钥

我们来生成这三项。首先从生成服务器 CA 证书开始。图 4-7 显示了配置 SSL 服务器证书部分。点击 `创建新证书` 按钮。

![../images/489070_1_En_4_Chapter/489070_1_En_4_Fig7_HTML.jpg](img/489070_1_En_4_Fig7_HTML.jpg)

图 4-7

配置 SSL 服务器证书

证书生成后，会显示在控制台中，如图 4-8 所示。

![../images/489070_1_En_4_Chapter/489070_1_En_4_Fig8_HTML.jpg](img/489070_1_En_4_Fig8_HTML.jpg)

图 4-8

SSL 服务器证书已生成

点击 ***下载*** 按钮。它会将证书下载为 *server-ca.pem* 文件。

接下来，我们将生成客户端证书。图 4-9 显示了配置 SSL 客户端证书部分。点击 *创建客户端证书* 按钮。

![../images/489070_1_En_4_Chapter/489070_1_En_4_Fig9_HTML.jpg](img/489070_1_En_4_Fig9_HTML.jpg)

图 4-9

生成 SSL 客户端证书

系统会提示输入名称，如图 4-10 所示。我们应该制定一个命名规范，这有助于更好地管理密钥。例如，根据使用的环境命名，用于应用程序开发的密钥可以命名为 *app-dev*。在本例中，我们将其命名为 *mysqlliveclient*。

![../images/489070_1_En_4_Chapter/489070_1_En_4_Fig10_HTML.jpg](img/489070_1_En_4_Fig10_HTML.jpg)

图 4-10

提供客户端证书名称

点击创建。更新需要几秒钟时间。更新完成后，您将看到一个弹出窗口，如图 4-11 所示，其中包含客户端私钥和证书。

![../images/489070_1_En_4_Chapter/489070_1_En_4_Fig11_HTML.jpg](img/489070_1_En_4_Fig11_HTML.jpg)

图 4-11

已创建新的 SSL 客户端证书和私钥

将文件下载为 *client-key.pem* 和 *client-cert.pem*。将所有 .*pem* 文件上传到客户端环境。使用以下命令检查与实例的连接：

```
mysql -uroot -p -h 35.226.72.252 --ssl-ca=server-ca.pem --ssl-cert=client-cert.pem
--ssl-key=client-key.pem
35.226.72.252 是我们的 CloudSQL 公共 IP。连接成功后，将显示 MySQL 提示符，如下所示。
adminuser@airo0002:~$ mysql -uroot -p -h 35.224.169.212 --ssl-ca=./SSL/server-ca.pem --ssl-cert=./SSL/client-cert.pem --ssl-key=./SSL/client-key.pem
Enter password:
Welcome to the MySQL monitor.  Commands end with ; or \g.
Your MySQL connection id is 578
Server version: 5.7.14-google-log (Google)
Copyright (c) 2000, 2019, Oracle and/or its affiliates. All rights reserved.
Oracle is a registered trademark of Oracle Corporation and/or its
affiliates. Other names may be trademarks of their respective
owners.
Type 'help;' or '\h' for help. Type '\c' to clear the current input statement.
mysql>
```

为了验证连接是否已加密，请使用命令 `SHOW STATUS`，命令输出如下。它显示了用于加密的算法。

```
mysql> SHOW STATUS LIKE 'Ssl_cipher';
+---------------+------------+
| Variable_name | Value      |
+---------------+------------+
| Ssl_cipher    | AES256-SHA |
+---------------+------------+
1 row in set (0.27 sec)
```

另请注意，如果在 CloudSQL 实例上启用了 SSL，并且我们尝试在未指定证书的情况下连接到该实例，则连接将被拒绝。我们可以使用以下命令进行验证：

```
mysql -uroot -p -h 35.226.72.252
```

输出如下：

```
adminuser@airo0002:~$ mysql -uroot -p -h 35.224.169.212
Enter password:
ERROR 1045 (28000): Access denied for user 'root'@'192.8.160.188' (using password: YES)
adminuser@airo0002:~$
```

尽管带有 SSL 加密的授权网络提供了一种安全的连接建立方法，但如果我们的环境是动态的，这种模式就不太适用了。

此类环境没有可用的静态 IP，本质上是动态的，客户端可能只存在很短的时间，并且环境可能会快速扩展到大量客户端。

为了解决这个问题，CloudSQL 提供了 ***Cloud SQL 代理***。Cloud SQL 代理提供安全访问，无需授权（白名单）实例的各个 IP 地址。它甚至不需要 SSL 配置。

### Cloud 代理

Cloud 代理是安全连接到 Cloud SQL 实例的首选方式，无论从何处访问。安全性和更简单的连接管理是代理的通用特性。

*   **安全连接**：代理有助于屏蔽实例的真实 IP 地址。它会自动加密进出数据库的流量。
*   **更简单的连接管理**：代理处理与 Google Cloud SQL 的身份验证，无需提供静态 IP 地址来授权网络。

让我们快速了解一下 Cloud 代理的工作原理。图 4-12 说明了在客户端机器上运行的客户端应用程序如何通过 TCP 安全隧道与 Cloud SQL 通信。

![../images/489070_1_En_4_Chapter/489070_1_En_4_Fig12_HTML.jpg](img/489070_1_En_4_Fig12_HTML.jpg)

图 4-12

Cloud 代理通信

Cloud SQL 代理的工作原理是在本地环境的客户端机器上运行一个代理客户端。客户端应用程序使用标准数据库协议（例如 JDBC/ODBC）与代理客户端通信。客户端不直接与 CloudSQL 通信，从而带来了极大的额外安全性。代理客户端则使用安全的 TCP 隧道与 CloudSQL 通信。

在客户端设置代理时，我们需要提供代理服务器的详细信息。我们还需要指定在哪里可以找到用于验证客户端应用程序的凭据。我们在前一章中介绍了使用 Cloud 代理进行连接所需的所有步骤。

在上述示例中，我们选择了公共 IP 地址和 Cloud 代理来连接到我们的 CloudSQL 实例。除了上述两种选项外，Google 还提供了私有网络连接选项。私有网络也称为虚拟私有云 (VPC)，能够实现更简单、更快速、更安全的 CloudSQL 连接。



### 私有 IP 地址

要使用私有 IP 地址进行连接，我们需要从“连接”选项卡中选择“私有 IP”选项。图 4-13 展示了“连接”选项卡下方的*连接性*部分。

![../images/489070_1_En_4_Chapter/489070_1_En_4_Fig13_HTML.jpg](img/489070_1_En_4_Fig13_HTML.jpg)

图 4-13

启用私有 IP

选择“私有 IP”。要启用私有 IP，CloudSQL 需要启用 Service Networking API。选择“私有 IP”会弹出如图 4-14 所示的弹窗。点击“启用 API”按钮。

![../images/489070_1_En_4_Chapter/489070_1_En_4_Fig14_HTML.jpg](img/489070_1_En_4_Fig14_HTML.jpg)

图 4-14

启用 Service Networking API

几秒钟后，API 将被启用，系统会提示我们选择需要启用私有连接的网络，如图 4-15 所示。

![../images/489070_1_En_4_Chapter/489070_1_En_4_Fig15_HTML.jpg](img/489070_1_En_4_Fig15_HTML.jpg)

图 4-15

关联网络并分配 IP

可以通过左侧导航菜单中的“网络”部分创建新网络，如图 4-16 所示。

![../images/489070_1_En_4_Chapter/489070_1_En_4_Fig16_HTML.jpg](img/489070_1_En_4_Fig16_HTML.jpg)

图 4-16

VPC 网络菜单

### 注意

网络的创建不在本书的讨论范围内。

我们保留默认选择，并点击*分配并连接*。几秒钟后，所选网络的私有 IP 将被分配给该实例。点击*保存*以更新详细信息。为了验证分配的私有 IP，请导航到*概览*选项卡，查看*连接到该实例*卡片。分配的私有 IP 将如图 4-17 所示可见。

### 注意

仅当为实例选择了私有 IP 时，此选项才可见。

![../images/489070_1_En_4_Chapter/489070_1_En_4_Fig17_HTML.jpg](img/489070_1_En_4_Fig17_HTML.jpg)

图 4-17

连接到该实例卡片

登录到您的计算 VM，并使用以下命令通过私有 IP 连接到 CloudSQL 实例。

```
architectbigdata@instance-1:~$ mysql -h 10.6.160.3 -u root –p
Enter password:
Welcome to the MySQL monitor. Commands end with ; or \g.
Your MySQL connection id is 40
Server version: 5.7.14-google-log (Google)
Copyright (c) 2000, 2019, Oracle and/or its affiliates. All rights reserved.
Oracle is a registered trademark of Oracle Corporation and/or itsaffiliates. Other names may be trademarks of their respective owners.
Type 'help;' or '\h' for help. Type '\c' to clear the current input statement.
mysql>
```

仅此而已。实际上，此选项允许使用 GCP VPC 连接到 CloudSQL 实例，这进一步促进了与我们的 CloudSQL 实例的私有通信。与公共 IP 和 Cloud Proxy 相比，私有 IP 具有以下优势：

*   增强网络安全，因为实例不再暴露于外部世界。
*   降低网络延迟

### 授权

处理完访问部分后，确定用户对实例的控制权也很重要。这种控制进一步分为：

*   实例管理，例如启动/停止/创建数据库等。
*   数据管理，例如插入、删除、选择数据的能力。

前者通过 ***GCP IAM*** 访问控制进行管理，后者通过数据库引擎用户创建进行管理。让我们先看看 IAM 访问控制。

IAM 是 GCP 的身份和访问管理服务，它使我们能够控制对资源（例如我们的 CloudSQL 实例）的操作。

让我们从查看如何授予资源实例访问权限开始。导航到左侧导航面板中的 IAM，如图 4-18 所示。

![../images/489070_1_En_4_Chapter/489070_1_En_4_Fig18_HTML.jpg](img/489070_1_En_4_Fig18_HTML.jpg)

图 4-18

IAM

这将我们带到一个页面，如图 4-19 所示，其中列出了我们项目的所有用户。

![../images/489070_1_En_4_Chapter/489070_1_En_4_Fig19_HTML.jpg](img/489070_1_En_4_Fig19_HTML.jpg)

图 4-19

IAM 控制台

我们可以编辑现有用户的权限，也可以添加具有已定义角色的新用户。要编辑用户访问权限，请点击其名称旁边的*编辑*图标。这将打开一个页面，如图 4-20 所示。

![../images/489070_1_En_4_Chapter/489070_1_En_4_Fig20_HTML.jpg](img/489070_1_En_4_Fig20_HTML.jpg)

图 4-20

编辑权限

我们可以通过点击角色旁边的*删除*图标来删除分配的角色，或者从下拉菜单中更改角色，或者通过点击*添加其他角色*为用户添加额外角色。图 4-21 显示了点击角色下拉菜单时显示的角色。

![../images/489070_1_En_4_Chapter/489070_1_En_4_Fig21_HTML.jpg](img/489070_1_En_4_Fig21_HTML.jpg)

图 4-21

可用角色

图 4-22 显示了可用的 SQL 选项。

![../images/489070_1_En_4_Chapter/489070_1_En_4_Fig22_HTML.jpg](img/489070_1_En_4_Fig22_HTML.jpg)

图 4-22

Cloud SQL 角色

选择角色。对于此示例，我们选择了 *CloudSQLAdmin* 角色，如图 4-23 所示。点击*保存*以使权限生效。

![../images/489070_1_En_4_Chapter/489070_1_En_4_Fig23_HTML.jpg](img/489070_1_En_4_Fig23_HTML.jpg)

图 4-23

已分配 Cloud SQL Admin 角色

在选择角色时，我们还有一个*管理角色*的选项。点击*管理角色*将我们带到*角色*页面，我们可以在其中搜索和创建新角色。图 4-24 显示了 CloudSQL 的角色。

![../images/489070_1_En_4_Chapter/489070_1_En_4_Fig24_HTML.jpg](img/489070_1_En_4_Fig24_HTML.jpg)

图 4-24

管理角色视图 – CloudSQL 角色

我们可以点击*创建角色*来合并权限并创建角色。有关 IAM 访问管理的更多信息，请参考 GCP 文档中的项目访问控制^(¹)。图 4-25 显示了允许我们添加新用户并授予用户权限的屏幕。

![../images/489070_1_En_4_Chapter/489070_1_En_4_Fig25_HTML.jpg](img/489070_1_En_4_Fig25_HTML.jpg)

图 4-25

添加新用户

在名称中输入成员名称，并像编辑时一样选择角色。点击*保存*以添加具有已启用权限的用户。



在完成 IAM 访问控制后，接下来我们来看数据库用户。创建数据库用户是为了控制对实例数据的访问以及用户可以对数据执行的操作。导航至实例详情页面，点击*用户*标签页。这里列出了随实例创建的默认用户。点击*创建用户账户*。这将进入如图 4-26 所示的界面。

![../images/489070_1_En_4_Chapter/489070_1_En_4_Fig26_HTML.jpg](img/489070_1_En_4_Fig26_HTML.jpg)

图 4-26

添加数据库用户

输入用户名和密码。创建的用户拥有与默认用户相同的权限。要管理访问权限，对于 MySQL^(²) 我们需要使用 *GRANT/REVOKE*，对于 Postgres^(³) 则需要使用 *ALTER ROLE*。作为管理员，为用户在实例上可执行的操作提供细粒度控制至关重要。

处理完访问和授权部分后，下一个重要任务是确保在任何时候，如果我们的数据库因意外更新或删除而变得不一致，我们能够将数据库恢复到稳定状态。

## 备份与恢复

在数据库领域，备份与恢复机制使我们能够将实例恢复到某个时间点的稳定状态。关键不在于进行备份，而在于以这样一种方式安排备份，使我们能够恢复到最新的稳定数据，且数据丢失尽可能少。

在 CloudSQL 中，配置实例时默认会选中自动每日备份，并且这些备份会在一个定义的时间段内开始执行。我们应该更改最适合我们环境工作负载的时间段。

导航至*实例详情*页面。点击*备份*标签页。它会显示创建实例时配置的备份设置，如图 4-27 所示。

![../images/489070_1_En_4_Chapter/489070_1_En_4_Fig27_HTML.jpg](img/489070_1_En_4_Fig27_HTML.jpg)

图 4-27

备份标签页

点击*管理自动备份*按钮，会弹出一个如图 4-28 所示的弹窗。根据你的需求调整时间。

![../images/489070_1_En_4_Chapter/489070_1_En_4_Fig28_HTML.jpg](img/489070_1_En_4_Fig28_HTML.jpg)

图 4-28

管理备份

### 注意

自动备份也可以禁用。然而，这仅适用于处理开发环境时，不建议在生产环境中使用。

虽然备份对写入操作没有任何影响，但最好还是选择非高峰时段，以免与用户尝试修改系统数据的时间重叠。

CloudSQL 为每个实例保留最近七次自动备份。这些备份是增量备份，这意味着最早的备份是一个完整备份，而随后的所有备份都是增量备份，即仅捕获自上次备份以来发生变化的数据。这有助于节省备份所需的存储空间。

自动备份每天在指定时间发生一次。除了这种自动备份，我们还有按需备份可用。这使我们能够随时进行备份。与自动备份不同，这些备份不会自动删除，会一直保留直到我们手动删除它们。实际上，在以下情况下应使用按需备份：

*   我们的应用程序要求备份保留超过 7 天
*   我们即将执行可能影响数据一致性和稳定性的操作，并且无法等待自动备份
*   我们希望灵活地每天进行多次备份。

让我们为我们的 *mysqllive* 实例创建按需备份。导航至实例详情页面，点击*备份*标签页。图 4-29 显示了*备份*标签页。

![../images/489070_1_En_4_Chapter/489070_1_En_4_Fig29_HTML.jpg](img/489070_1_En_4_Fig29_HTML.jpg)

图 4-29

备份标签页

点击*创建备份*按钮。这会打开一个弹窗，提供一个可选的描述，然后点击*创建*。几分钟后，按需备份就准备好了，并显示在*备份*标签页下，如图 4-30 所示。

![../images/489070_1_En_4_Chapter/489070_1_En_4_Fig30_HTML.jpg](img/489070_1_En_4_Fig30_HTML.jpg)

图 4-30

按需备份

我们创建的所有备份在删除实例时都会被删除。CloudSQL 将备份存储在两个区域以实现冗余，确保在发生任何灾难情况时数据安全。但是，如果最初创建备份的区域不可用，那么我们将无法从中恢复。在制定备份和高可用性策略时，应牢记此限制。

现在我们已经了解了如何安排和进行备份，下一个合乎逻辑的步骤是恢复备份。在 CloudSQL 中，恢复就像进行备份一样简单，只需点击几下即可。导航至实例详情页面，点击备份标签页。这里列出了所有备份。图 4-31 列出了为我们的实例创建的备份。

![../images/489070_1_En_4_Chapter/489070_1_En_4_Fig31_HTML.jpg](img/489070_1_En_4_Fig31_HTML.jpg)

图 4-31

备份列表

让我们恢复按需备份。点击按需备份旁边的上下文菜单。图 4-32 显示了上下文菜单选项。选择恢复选项。

![../images/489070_1_En_4_Chapter/489070_1_En_4_Fig32_HTML.jpg](img/489070_1_En_4_Fig32_HTML.jpg)

图 4-32

备份的上下文菜单选项

这将打开如图 4-33 所示的恢复弹窗，提示我们指定目标实例。恢复可以是在创建备份的同一实例上进行，也可以是在一个全新的实例上进行。选择实例并点击确定。

![../images/489070_1_En_4_Chapter/489070_1_En_4_Fig33_HTML.jpg](img/489070_1_En_4_Fig33_HTML.jpg)

图 4-33

指定要恢复的目标实例

请注意，在恢复进行期间，目标实例将保持不可用状态。几分钟内，数据将被恢复，实例变为可用。

### CloudSQL MySQL - 二进制日志记录

二进制日志记录是一个选项，在配置 CloudSQL – MySQL 实例时，它会随自动备份一起默认启用。二进制日志记录将自上次稳定备份之后的所有数据修改操作记录到一个独立的日志中。

这在意外修改了某些关键信息的情况下会很有用。我们可以使用上次稳定备份以及直到该操作时的日志文件坐标，将数据恢复到该操作之前的状态。

如果应用程序处理大量数据操作，建议保持启用此功能，因为它对于将状态恢复到特定时间点极为有用。但是，我们需要注意，由于二进制日志记录会记录所有操作，它会影响写入性能。

与备份类似，可以使用管理自动备份设置来启用或禁用二进制日志记录。图 4-34 显示了二进制日志记录的启用选项。

![../images/489070_1_En_4_Chapter/489070_1_En_4_Fig34_HTML.jpg](img/489070_1_En_4_Fig34_HTML.jpg)

图 4-34

二进制日志记录选项

此更改会重启实例，因此在更改此配置时，预计会有几分钟的停机时间。



### 注意

应启用自动备份以开启二进制日志记录。

使用二进制日志进行数据库恢复与从备份中恢复有所不同。时间点恢复会创建一个包含已恢复数据的新实例。在恢复过程中，我们选择稳定的备份，并指定二进制日志文件名以及我们希望恢复到的日志事件位置。如果不指定这些坐标，则实例将恢复到最新的二进制日志坐标。

在启用并安排了备份之后，接下来我们来看一下实例的维护。维护对于实例的正常运行至关重要。它涉及诸如应用安全补丁、将实例升级到更新版本以修复已知错误和问题等任务。

## 维护

CloudSQL 会为我们处理维护活动。默认情况下，当实例配置完成后，维护活动会安排在任意日期的任意时间运行。我们应该将维护窗口设置为可以接受执行维护活动的日期和时间，这样就不会影响我们应用程序的最终用户。

例如，如果应用程序是供业务用户使用的报告和分析应用，那么周末深夜开始是一个好时机；但如果它是一个社交网络类的应用，那么工作日的早些时候会是一个好时机。

让我们为 *mysqldblive* 设置维护窗口。导航到实例详情页面。图 4-35 显示了页面的顶部面板。点击 *编辑* 按钮。

![../images/489070_1_En_4_Chapter/489070_1_En_4_Fig35_HTML.jpg](img/489070_1_En_4_Fig35_HTML.jpg)

图 4-35

实例详情顶部面板

这将带我们进入实例配置页面。点击 *设置维护计划*。图 4-36 显示了维护计划的默认配置。

![../images/489070_1_En_4_Chapter/489070_1_En_4_Fig36_HTML.jpg](img/489070_1_En_4_Fig36_HTML.jpg)

图 4-36

设置维护计划

首先从维护窗口下拉菜单中选择一周中的某一天。这会提示您指定时间段。如上所述，我们应该选择适合我们应用程序工作负载的窗口。在本例中，我们选择星期六，凌晨 12:00 – 1:00。图 4-37 显示了已完成的配置。

![../images/489070_1_En_4_Chapter/489070_1_En_4_Fig37_HTML.jpg](img/489070_1_En_4_Fig37_HTML.jpg)

图 4-37

已配置的维护计划

另请注意，时间是我们本地时区的时间，因此在选择时间时，我们需要考虑最终用户所在的位置。

例如，如果实例如上所述配置在 IST 时区，而最终用户位于美国，那么选择周六深夜时，应考虑时区差异并进行相应设置。接下来我们选择维护时机。图 4-38 显示了可用的维护时机选项：*较早* 和 *较晚*。

![../images/489070_1_En_4_Chapter/489070_1_En_4_Fig38_HTML.jpg](img/489070_1_En_4_Fig38_HTML.jpg)

图 4-38

维护时机选项

这决定了升级将在何时应用：是在新版本发布后立即应用（较早），还是延迟应用（较晚）。在本例中，我们选择较晚，这也是一个推荐的选项。

完成选择后，让我们点击 *保存*。这将更新计划。可以在实例详情页面的“概览”选项卡中的“维护”卡片中进行验证。图 4-39 显示了维护卡片。

![../images/489070_1_En_4_Chapter/489070_1_En_4_Fig39_HTML.jpg](img/489070_1_En_4_Fig39_HTML.jpg)

图 4-39

维护卡片

计划设置好后，剩下的就由 Google 来处理了。在连接安全、备份和维护都已安排妥当之后，让我们来看看资源管理。

我们中的一些人可能已经知道，随着负载的增加——无论是数据量还是访问我们应用程序的最终用户数量——实例开始出现性能问题。我们必须相应地增加资源（垂直扩展）以维持最佳性能。



## 管理资源

在 CloudSQL 中，实例性能由以下因素驱动：

*   **实例类型**：决定计算资源——CPU、内存
*   **存储容量**：决定磁盘性能

我们先从实例类型开始。导航到*实例详情*页面，点击顶部面板中的*编辑*。这将带我们进入实例配置页面。选择*配置机器类型和存储*选项。图 4-40 展示了“配置机器类型和存储”部分。它显示了我们的实例当前正在运行的实例类型，我们可以看到我们启动了一个 *db-n1-standard-1* 实例类型，这是一个单核机器。让我们点击*更改*，查看可用的实例类型。

![../images/489070_1_En_4_Chapter/489070_1_En_4_Fig40_HTML.jpg](img/489070_1_En_4_Fig40_HTML.jpg)

图 4-40

配置机器类型和存储

图 4-41 显示了所有可用选项。列表分为三类：共享、标准和内存型。

![../images/489070_1_En_4_Chapter/489070_1_En_4_Fig41_HTML.jpg](img/489070_1_En_4_Fig41_HTML.jpg)

图 4-41

实例类型选项

如果我们的负载增加（或减少），我们可以选择只需单击一下即可升级（或降级）到任何可用的实例类型。实例类型的选择将完全取决于您的应用程序工作负载。

例如，对于内存密集型应用程序，最好从内存型实例中选择。这些应用程序通常会将大量数据固定在内存中，以便从数据库返回结果时的响应时间更快。

我们可以查看变体 *d1-n1-standard-4* 和 *d1-ni-highmem-4*。虽然两者具有相同的核心数，但它们在分配的内存上有所不同。

另请注意，此配置更改将需要重启实例。实际上，当 Google 更改我们实例的资源时，我们将经历最短的停机时间。因此，我们应该选择在对最终用户影响较小的时间段进行升级。对于此示例，我们只需升级到标准类型下的下一个更高配置的机器——*db-n1-standard-2*，一个双核标准机器。点击“选择”。这将显示一个提示，如图 4-42 所示。点击*保存并重启*。

![../images/489070_1_En_4_Chapter/489070_1_En_4_Fig42_HTML.jpg](img/489070_1_En_4_Fig42_HTML.jpg)

图 4-42

更改实例类型时的重启提示

几分钟内，实例类型将被升级（或降级）。对于 PostgreSQL 实例，实例类型的选择略有不同，我们不是通过机器类型列表，而是通过可用的旋钮来调整核心和内存，如图 4-43 所示。

![../images/489070_1_En_4_Chapter/489070_1_En_4_Fig43_HTML.jpg](img/489070_1_En_4_Fig43_HTML.jpg)

图 4-43

PostgreSQL 实例类型配置部分

我们需要注意，当我们更改核心数时，内存会自动更改以匹配核心设置，但用户可以进一步更改，根据需要增加或减少。云提供的按需和弹性特性使得增加和减少容量只需点击几下即可完成。实例类型升级后，我们来看看存储容量。图 4-44 显示了存储容量的可用选项。

![../images/489070_1_En_4_Chapter/489070_1_En_4_Fig44_HTML.jpg](img/489070_1_En_4_Fig44_HTML.jpg)

图 4-44

存储容量选项

默认情况下，它设置为 ***10GB***，并启用了自动存储增长以处理数据负载的增加。

实际上，在 CloudSQL 中，遇到磁盘空间不足问题的可能性很小，因为当容量接近上限时，它会自动增加存储空间。增长因子设置为无限，即没有限制。

然而，作为最佳实践，我们应该限制增长。因为虽然增加磁盘大小是即时的（此更改不需要任何重启），但回退是不可能的。如果发生临时数据波动，我们最终会得到比实际需求大得多的存储容量。

虽然我们不需要更改磁盘大小，但需要注意大小与性能成正比。磁盘越大，IOPS 容量和获取性能就越好。因此，如果您的应用程序频繁访问磁盘，那么从较大的磁盘大小开始以获得更好的磁盘性能是好的。

要增加磁盘大小，只需在存储容量旁边输入您想要的大小，然后点击保存。由于无需重启，更改几乎是即时的。

如前所述，增加大小只需点击几下，但一旦增加，我们将无法减小大小。在更改容量时请记住这一点，因为云上的存储是按使用量付费的。

现在我们已经升级了实例，但这并不意味着数据库引擎会自动调整以适应这些更改。与本地数据库一样，我们必须调整参数以有效利用资源增加，从而实现最大化性能。让我们通过一个例子来理解。

我们有一个使用 *mysqllive* 实例进行数据分析的报告应用程序。这最终会创建用于数据处理的内存临时表。内存临时表的大小由 MySQL 数据库引擎的 *max_heap_table_size* 参数控制。默认情况下，它设置为 16 MB 的限制。

当临时表大小超过限制时，它会从内存表转换为磁盘表，从而影响处理查询的性能，因为内存处理比磁盘处理快得多。

假设通过观察数据大小的增加，我们将实例升级到内存型实例类型。现在我们有了足够的内存可供使用，但为了从这次内存增加中获益以进行临时表处理，我们必须调整 *max_heap_table_size* 参数。我们选择将其设置为 256 MB。

CloudSQL 使我们能够使用*数据库标志*调整实例特定的参数。让我们修改 *mysqllive* 的 *max_heap_table_size* 参数。再次导航到*实例详情*页面，点击*编辑*。在实例配置页面中，展开*添加数据库标志*部分，如图 4-45 所示。

![../images/489070_1_En_4_Chapter/489070_1_En_4_Fig45_HTML.jpg](img/489070_1_En_4_Fig45_HTML.jpg)

图 4-45

添加数据库标志

点击*添加项目*。在下拉菜单中，搜索 *max_heap_table_size* 并选择该标志。每选择一个标志，CloudSQL 都会显示可能的取值范围。图 4-46 显示了 *max_heap_table_size* 标志的取值范围。请密切注意单位，这里的大小需要以字节为单位指定。

![../images/489070_1_En_4_Chapter/489070_1_En_4_Fig46_HTML.jpg](img/489070_1_En_4_Fig46_HTML.jpg)

图 4-46

max_heap_table_size 数据库标志的取值范围

我们在显示的范围内选择一个值，这样就完成了。要添加更多标志，再次点击*添加项目*。完成所有标志的设置后，点击*保存*。

与实例类型升级一样，此配置更改也需要重启实例。图 4-47 显示了提示。

![../images/489070_1_En_4_Chapter/489070_1_En_4_Fig47_HTML.jpg](img/489070_1_En_4_Fig47_HTML.jpg)

图 4-47

数据库标志配置的重启提示

点击*保存并重启*，几分钟内参数就会配置完成。相关数据库引擎的文档站点中已经提供了详尽的参数列表。



最后，我们来探讨最重要的活动：确保实例具备高可用性和容错能力。目标是确保即使组件或服务发生故障，实例也能持续运行并保持可用。这对于处理关键应用程序来说至关重要。

## 高可用性

复制是一种在多个实例间复制数据以确保数据冗余的机制。这有助于缓解系统故障。实际上，复制能够实现高可用系统。接下来，我们看看 CloudSQL 中的复制。

### 复制

CloudSQL 提供了一个用于复制的集群环境，包含一个主实例、一个用于容错的副本以及一个或多个只读副本。我们先来看只读副本。

#### 只读副本

只读副本仅处理客户端的读取请求。它是主实例的一个副本，几乎实时地反映主实例的变更。只读副本跟随主实例来拉取更新。图 4-48 展示了这一过程。

![../images/489070_1_En_4_Chapter/489070_1_En_4_Fig48_HTML.jpg](img/489070_1_En_4_Fig48_HTML.jpg)

图 4-48

只读副本

MySQL 只读副本使用异步复制与主实例同步。在异步复制中，主实例持续将事件写入其二进制日志，但不会追踪副本是否以及何时访问并处理了这些事件。

### 注意

MySQL 中的复制要求启用二进制日志记录。更多详情，请参阅关于二进制日志记录的章节。

PostgreSQL 只读副本使用 PostgreSQL 默认的复制方法——预写式日志传输。PostgreSQL 中的每个事务都会写入一个名为 WAL（预写式日志）的事务日志，以实现持久性。只读副本利用这些 WAL 段来持续从主实例复制变更。

实际上，无论使用哪种数据库引擎，创建只读副本都不会影响主实例的性能，因为该操作无需等待只读副本的任何确认。

只读副本可用于水平扩展读取负载，并将读取请求从主实例分流。如果我们的应用程序读取操作多于写入操作，那么可以开启多个只读副本实例，并将读取流量路由到这些实例。

#### 容错副本

容错副本与只读副本相同，但其主要任务是作为主实例的替代品，以减少停机时间，并确保在发生任何灾难（例如，主实例所在的可用区发生故障或主实例无响应）时，数据仍能持续供客户端应用程序使用。

CloudSQL 会持续检查主实例的健康状况。如果实例变得无响应，则会自动切换到备用容错副本以提供数据服务。整个过程称为故障转移。我们先来看 MySQL 数据库引擎的故障转移过程。

**MySQL**

在 MySQL 中，用于容错的副本称为故障转移副本。主实例与故障转移副本之间使用半同步复制方法进行数据同步。这意味着在主实例上执行的每次写入操作，都会等待故障转移副本确认已收到并记录了该操作的所有事件。这是为了确保变更永不丢失，并且操作的顺序也能精确复制主实例。故障转移副本随后利用这些日志数据执行其更新。启用高可用的 MySQL 实例如图 4-49 所示。

![../images/489070_1_En_4_Chapter/489070_1_En_4_Fig49_HTML.jpg](img/489070_1_En_4_Fig49_HTML.jpg)

图 4-49

启用高可用的 MySQL 实例

我们来看故障转移过程。如上所述，当主实例变得无响应时，将启动故障转移过程，如图 4-50 所示。

![../images/489070_1_En_4_Chapter/489070_1_En_4_Fig50_HTML.jpg](img/489070_1_En_4_Fig50_HTML.jpg)

图 4-50

故障转移已启动

CloudSQL 会等待故障转移副本追上主实例的状态。

### 注意

此步骤受复制延迟的影响。复制延迟是指从主实例进行更新到故障转移副本从其日志中追上该更新之间的时间差。启动故障转移时，复制延迟必须在可接受范围内。

一旦故障转移副本追上，它就会被提升为主实例角色，即主实例的名称和 IP 地址会转移到故障转移副本，如图 4-51 所示。这样做可以确保客户端应用程序无需更改连接字符串即可重新连接到新的主实例。

![../images/489070_1_En_4_Chapter/489070_1_En_4_Fig51_HTML.jpg](img/489070_1_En_4_Fig51_HTML.jpg)

图 4-51

故障转移副本被提升为主实例

实际上，从应用程序的角度来看，故障转移后无需进行任何更新。只是在故障转移期间的一段时间内，应用程序将无法连接到数据库。作为最后一步，CloudSQL 会在一个健康的可用区中重新创建一个故障转移副本，如图 4-52 所示。

![../images/489070_1_En_4_Chapter/489070_1_En_4_Fig52_HTML.jpg](img/489070_1_En_4_Fig52_HTML.jpg)

图 4-52

在健康可用区中创建新的故障转移副本

接下来，我们来看 PostgreSQL 数据库引擎的故障转移过程。

**PostgreSQL**

在 PostgreSQL 中，启用高可用的实例称为区域实例，用于容错的副本称为备用实例。高可用配置由 Google 新的区域磁盘提供支持。图 4-53 展示了基本设置。

![../images/489070_1_En_4_Chapter/489070_1_En_4_Fig53_HTML.jpg](img/489070_1_En_4_Fig53_HTML.jpg)

图 4-53

启用高可用的 PostgreSQL 实例

与 MySQL 一样，当主实例变得无响应时，将启动故障转移过程。在故障转移期间，主实例的 IP 地址和名称会转移到备用实例，并且实例会重新启动。故障转移后，已连接的应用程序会恢复与新主实例的连接，由于连接详情保持不变，因此不会察觉到任何变化。现在，我们来启用高可用性。



### 启用高可用性

导航至实例页面。图 4-54 展示了实例页面。我们可以在“高可用性”列中看到*添加*按钮。

![../images/489070_1_En_4_Chapter/489070_1_En_4_Fig54_HTML.jpg](img/489070_1_En_4_Fig54_HTML.jpg)

图 4-54

实例页面

点击 *mysqllive* 旁边的*添加*按钮。这将带我们进入如图 4-55 所示的表单，我们将在其中创建故障转移副本。

![../images/489070_1_En_4_Chapter/489070_1_En_4_Fig55_HTML.jpg](img/489070_1_En_4_Fig55_HTML.jpg)

图 4-55

创建故障转移副本

与实例配置一样，我们需要提供实例 ID。在此示例中，我们保留自动填充的默认值。接下来，我们需要指定实例的位置。请注意，虽然它允许我们选择可用区，但区域是禁用的。图 4-56 显示了可用的可用区。请注意，列出的可用区中省略了主实例所在的可用区。

![../images/489070_1_En_4_Chapter/489070_1_En_4_Fig56_HTML.jpg](img/489070_1_En_4_Fig56_HTML.jpg)

图 4-56

故障转移副本的可用可用区

这意味着故障转移副本将在与主实例相同的区域但不同的可用区中创建。通过在不同的可用区创建故障转移副本，我们可以确保即使某个可用区发生故障，我们的实例仍然可用。

在可用区选择中，我们有一个*任意*选项。选择此选项意味着我们没有特定的可用区偏好，我们将决定权交给 GCP，让其将我们的副本放置在下列下拉菜单中的任意可用区。让我们保留默认选择 *us-central1-b*。

其余参数已配置为与主实例相同。由于此实例的主要职责是充当主实例的备用实例，我们保留所有配置不变，然后点击“创建”。

几分钟内，实例就配置完成了。故障转移副本将配置为与主实例相同的配置。配置完成后，它将显示在主实例下方，如图 4-57 所示。

![../images/489070_1_En_4_Chapter/489070_1_En_4_Fig57_HTML.jpg](img/489070_1_En_4_Fig57_HTML.jpg)

图 4-57

列出的故障转移副本

它将显示在实例详细信息页面的左侧面板中，如图 4-58 所示。

![../images/489070_1_En_4_Chapter/489070_1_En_4_Fig58_HTML.jpg](img/489070_1_En_4_Fig58_HTML.jpg)

图 4-58

列出故障转移副本的实例详细信息页面左侧面板

接下来，我们来看看如何为 PostgreSQL 实例启用 HA。与 MySQL 实例类似，在实例页面中点击 PostgreSQL 实例旁边“高可用性”列中的“添加”。它会像图 4-59 那样提示启用高可用性。

![../images/489070_1_En_4_Chapter/489070_1_En_4_Fig59_HTML.jpg](img/489070_1_En_4_Fig59_HTML.jpg)

图 4-59

PostgreSQL 启用 HA 提示

点击*启用*，高可用性即被启用，如图 4-60 所示。

![../images/489070_1_En_4_Chapter/489070_1_En_4_Fig60_HTML.jpg](img/489070_1_En_4_Fig60_HTML.jpg)

图 4-60

为 PostgreSQL 实例启用了 HA

可以看出，与 MySQL 不同，这里没有进行单独的实例配置。接下来，我们创建只读副本。

### 只读副本

导航至实例页面。点击 *mysqllive* 实例旁边的上下文菜单。图 4-61 显示了可用的选项。让我们选择“创建只读副本”。

![../images/489070_1_En_4_Chapter/489070_1_En_4_Fig61_HTML.jpg](img/489070_1_En_4_Fig61_HTML.jpg)

图 4-61

用于创建只读副本的上下文菜单

这将带我们进入“创建只读副本”页面，如图 4-62 所示。这与故障转移副本创建页面类似。

![../images/489070_1_En_4_Chapter/489070_1_En_4_Fig62_HTML.jpg](img/489070_1_En_4_Fig62_HTML.jpg)

图 4-62

创建只读副本页面

首先，我们必须指定实例 ID。与故障转移副本表单一样，只读副本的实例 ID 也是预先填充的。让我们保留默认 ID。接下来，我们指定副本的位置。与故障转移副本类似，区域保持禁用状态，但请注意，与故障转移副本不同，主实例的可用区会列在“可用区”下拉菜单中。这意味着我们可以在该区域的任何可用区（包括主实例所在的可用区）创建只读副本。我们保留主实例所在的可用区。

与故障转移副本一样，只读副本表单也预先填充了主实例的配置。但是，由于只读副本不是主实例的备用实例，主要用于扩展读取请求，因此我们可以自定义只读副本。

我们可能更改的主要配置是实例类型，此选择取决于我们是需要更强大（升级）还是更弱（降级）的只读副本。这由我们的应用程序工作负载决定，如果读取量大，我们可以选择强大的只读副本。

对于此示例，让我们将实例类型降级回 *db-n1-standard-1*。所有配置就绪后，我们点击“创建”。几分钟内，只读副本即被启用，并像故障转移副本一样显示在主实例下方，如图 4-63 所示。

![../images/489070_1_En_4_Chapter/489070_1_En_4_Fig63_HTML.jpg](img/489070_1_En_4_Fig63_HTML.jpg)

图 4-63

列出的只读副本

创建 PostgreSQL 只读副本的步骤与上述相同。

实际上，通过创建故障转移副本和多个只读副本，在 us-cental1 区域中一个容错、高性能、可扩展的 CloudSQL 实例将如图 4-64 所示。

![../images/489070_1_En_4_Chapter/489070_1_En_4_Fig64_HTML.jpg](img/489070_1_En_4_Fig64_HTML.jpg)

图 4-64

容错、高性能的 CloudSQL 实例

设置好启用 HA 的系统后，接下来我们来看看诊断问题的方法。



## 日志记录

日志对于识别和诊断实例问题至关重要。托管日志捕获功能已内置。导航至实例详情页面的*操作*选项卡。我们将被重定向到如图 4-65 所示的屏幕，该屏幕列出了对实例执行的所有近期操作日志。

![../images/489070_1_En_4_Chapter/489070_1_En_4_Fig65_HTML.jpg](img/489070_1_En_4_Fig65_HTML.jpg)

图 4-65

操作选项卡

但是，我们需要注意，这些日志仅记录通过控制台、`gcloud` 工具或 CloudSQL API 执行的操作。

为了查看来自客户端（例如 MySQL 客户端）的错误和日志，我们可以使用 *GCP Stackdriver 日志查看器*。Stackdriver 日志记录使我们能够记录和分析日志数据。这还使我们能够创建指标，以便在事件发生时创建通知，从而实现主动解决。

接下来，让我们看看日志查看器。导航至实例详情页面中*概览*选项卡下的*操作和日志*卡片。点击 *MySQL 错误日志*，如图 4-66 所示。

![../images/489070_1_En_4_Chapter/489070_1_En_4_Fig66_HTML.jpg](img/489070_1_En_4_Fig66_HTML.jpg)

图 4-66

MySQL 错误日志

这将带我们进入 Stackdriver 日志查看器，如图 4-67 所示，其中已做好选择。

![../images/489070_1_En_4_Chapter/489070_1_En_4_Fig67_HTML.jpg](img/489070_1_En_4_Fig67_HTML.jpg)

图 4-67

日志查看器

如我们所见，它使我们能够使用过滤器进行分析。我们还可以创建可用于通知目的的指标。要了解有关使用日志查看器和监控的更多信息，请参阅 Stackdriver 日志记录。^(⁴)

Stackdriver 日志记录默认记录如图 4-68 所示的日志。

![../images/489070_1_En_4_Chapter/489070_1_En_4_Fig68_HTML.jpg](img/489070_1_En_4_Fig68_HTML.jpg)

图 4-68

CloudSQL 默认日志记录

我们可以使用数据库标志选项为我们的实例启用日志收集。

### 注意

将适用 Stackdriver 日志记录费用。

对于此示例，让我们为实例启用慢查询日志记录，这对于负责管理 MySQL 数据库的人员来说非常重要。这将使我们能够识别需要优化的低效或耗时查询。

导航至实例详情页面，点击*编辑实例*。这将打开编辑实例页面，如图 4-69 所示。

![../images/489070_1_En_4_Chapter/489070_1_En_4_Fig69_HTML.jpg](img/489070_1_En_4_Fig69_HTML.jpg)

图 4-69

编辑实例

展开*标志*部分。点击*添加项目*并添加以下数据库标志及其值：

*   `log_output='FILE'`

*   `slow_query_log=on`

*   `long_query_time=2`（值以秒为单位）

图 4-70 显示了已输入相应值的部分。

![../images/489070_1_En_4_Chapter/489070_1_En_4_Fig70_HTML.jpg](img/489070_1_En_4_Fig70_HTML.jpg)

图 4-70

用于慢查询日志记录的数据库标志

依次点击*关闭*和*保存*按钮以更新实例。导航至日志查看器，我们将看到已启用的慢查询日志，如图 4-71 所示。

![../images/489070_1_En_4_Chapter/489070_1_En_4_Fig71_HTML.jpg](img/489070_1_En_4_Fig71_HTML.jpg)

图 4-71

日志查看器中启用的慢查询日志记录

至此，我们涵盖了在实时（生产）环境中设置和管理 CloudSQL 的重要活动。

## 总结

在本章中，我们配置了 CloudSQL 以在高可用性架构中工作。我们还了解了如何使用只读副本配置 CloudSQL 以在扩展架构中处理高容量读取应用程序，并探讨了诊断实例的方法。至此，我们结束了 CloudSQL 实例的使用。接下来，让我们开始学习 Cloud Spanner。

脚注 1   2   3   4

# 5. Cloud Spanner

Cloud Spanner 是 Google 的原生云、企业级、始终在线、完全托管的 NewSQL 数据库服务。它提供具有业界领先的 99.999% 可用性 SLA 的高可用性，以及具有一致全局 ACID 事务的水平可扩展性。

在开始使用 Cloud Spanner 之前，您需要熟悉 NewSQL。本章首先介绍 NewSQL。随着数字化转型，许多公司正在构建云应用程序。然而，在构建应用程序时，他们被迫在传统 SQL 数据库（保证基于 ACID 的事务一致性）和新的 NoSQL 数据库（提供水平扩展能力）之间做出选择。*NewSQL* 将 SQL 化带入了 NoSQL 世界。

> *NewSQL* *是一类关系型数据库管理系统，旨在为*在线事务处理 (OLTP)* *工作负载提供 NoSQL 系统的可扩展性，同时保持传统数据库系统的 ACID 保证。*
> 
> —维基百科

本章涵盖：

*   NewSQL 的演变

*   Cloud Spanner 简介

*   Spanner 的可用性及其在 CAP 定理（分布式数据库定理）中的定位

*   设计决策

*   最佳适用场景

下一节将回顾数据库的历史并讨论 NewSQL 的演变。



## NewSQL 的新特性

20 世纪 60 年代中期，传统的关系型数据库管理系统（RDBMS）因将代码与数据分离的需求而诞生。**正确性**和**一致性**是两项重要的衡量指标。当时查询这些数据库的用户数量相当少，但查询需求却很广泛——可以在数据库上运行无限数量的查询。随着数据增长，垂直扩展是一种可行的解决方案。此外，数据库迁移和恢复所需的停机时间也是用户可以接受的。

几十年后，互联网、大数据和云为数据库带来了新的需求集。这些需求主要分为两类：OLAP 和 OLTP。

OLAP（在线分析处理），通常也称为数据仓库，处理用于分析处理和报告的历史数据。其工作负载主要是只读的，用户群也有限。这一需求仍然适用于传统的 RDBMS。相比之下，OLTP（在线事务处理）对应的是高并发数据处理，其特点是实时用户运行短期的预定义查询。这些查询不仅是只读的，而且也是写入密集型的。

虽然与 OLAP 用户相比，OLTP 用户访问的数据集较小，但其用户群相当庞大。在任何给定时间，可能有成百上千的用户同时有效地查询数据库。工作负载可能同时包含读取和写入操作。面对如此规模的用户以及所执行操作的性质，对高可用性的需求也随之增加，因为每一分钟的停机都可能造成数千甚至数百万美元的损失。

实际上，OLTP 数据库的重要需求是可扩展性、高可用性、并发性和性能。这催生了 NoSQL 数据库。与 RDBMS 系统的关系数据模型不同，NoSQL 使用了多种数据模型（例如，文档、键值、宽列、图等）。每种模型都是为满足一组独特的需求而专门构建的。这些数据库在设计上天生是无模式的，并且是非规范化的。

尽管这些数据库带来了更高的可用性、更简单的可扩展性和更好的性能，但它们牺牲了 RDBMS 所提供的强一致性。它们提供的是最终一致性。实际上，这对于社交媒体网站等应用来说是最佳选择，因为在这些应用中，最终一致性是可以接受的。用户不会注意到他们看到的是不一致的数据库视图。但在那些除了可扩展性和高可用性之外，一致性也同样重要且关键的应用中（例如电子商务平台），这种方式就行不通了。

将 NoSQL 的可扩展性和高可用性与 RDBMS 的关系模型、事务支持和 SQL 相结合的期望催生了 NewSQL 数据库。对于那些既需要 RDBMS 提供的一致性又需要扩展能力的用户来说，这种类型的数据库是一个游戏规则改变者。下一节将介绍 Google Cloud Spanner 的起源。

## Cloud Spanner 的起源

几十年来，开发人员一直依赖传统的关系数据库来构建满足其业务需求的应用程序。在 Spanner 构建的 2007 年，Google 的大部分关键应用程序——例如 AdWords、Google Play 等——都运行在大型的、手动分片的 MySQL 实现上。

尽管手动分片选项为 Google 提供了一种 MySQL 本身不支持的横向扩展机制，但它非常笨重，以至于对数据库进行重新分片是一个需要多年的过程。Google 需要一个具有原生、灵活的分片能力，遵循关系模式存储，符合 ACID 规范，并支持零停机的数据库。

面对自身需求以及这两个次优选择，一组 Google 工程师和研究人员着手开发一个能够弥合 SQL 和 NoSQL 之间差距的全球分布式数据库。

2012 年，一篇关于 Cloud Spanner 的论文发表了，这是一个兼具两者优点的数据库。表 5-1 列出了其特性。

**表 5-1**

**Cloud Spanner、RDBMS 和 NoSQL 的特性对比**

|   | Cloud Spanner | RDBMS | NoSQL |
| --- | --- | --- | --- |
| **模式** | 是 | 是 | 否 |
| **SQL** | 是 | 是 | 否 |
| **一致性** | 强 | 强 | 最终 |
| **可用性** | 高 | 故障转移 | 高 |
| **可扩展性** | 水平 | 垂直 | 水平 |
| **复制** | 自动 | 可配置 | 可配置 |

同年，它开始在 Google 内部使用，以处理其主要关键应用程序（如 AdWords 和 Google Play）的工作负载。它支持每秒数千万次的查询。

多年来，它在 Google 内部经过了数百个不同应用程序以及跨全球数据中心数 PB 数据的实战考验。在内部使用之后，Google 于 2017 年 2 月宣布向 GCP 用户提供 Cloud Spanner。

该公司看到了它在处理来自物联网等新信息源的数据爆炸方面的潜力，同时在使用这些数据时提供所需的一致性和高可用性。现在您已经了解了它的起源，下一节将更详细地解释 Cloud Spanner。

## Google Cloud Spanner

Spanner 从一开始就被构建为一个广泛分布的数据库，因为它必须满足 Google 关键业务应用程序所要求的苛刻的正常运行时间和扩展需求。它可以跨越多个机器、数据中心和区域。这种分布被用来处理海量数据集和工作负载，同时仍然保持非常高的可用性。

Spanner 还旨在提供与其他企业级数据库相同的严格一致性保证。实际上，Cloud Spanner 是一个*完全托管*、全球分布、高度一致的数据库服务，并且是专门从云/分布式设计角度构建的。

作为一种托管服务，它使开发人员能够专注于应用程序逻辑和增值创新，而让 Google 来处理维护和管理等平凡但重要的任务。此外，它还使您能够：

*   无需复杂的分片或集群即可扩展您的 RDBMS 解决方案
*   无需迁移到 NoSQL 领域即可获得水平扩展能力
*   无需设计复杂的复制和故障转移基础设施即可保持高可用性并防范灾难
*   通过数据层加密获得集成安全性
*   身份和访问管理以及审计日志记录

您还需要注意，Cloud Spanner 不是：

*   简单的纵向扩展关系数据库
*   数据仓库
*   NoSQL 数据库

下一节将快速让您熟悉 CAP 定理，这是处理分布式数据库时的一个重要概念。它将解释 Spanner 在 CAP 定理中的位置。



### Spanner 与 CAP 定理

CAP 定理指出，一个数据库只能从以下三个理想特性中同时拥有两个：

*   **C**：一致性，意味着共享数据具有单一值
*   **A**：100% 可用性，包括读取和更新操作
*   **P**：网络分区容忍性

这导致了三种类型的系统，如图 5-1 所示：

![../images/489070_1_En_5_Chapter/489070_1_En_5_Fig1_HTML.jpg](img/489070_1_En_5_Fig1_HTML.jpg)

图 5-1

CAP 定理维恩图

*   **CA**：提供一致性和可用性的系统
*   **CP**：提供一致性和分区容忍性的系统
*   **PA**：提供分区容忍性和可用性的系统

以下章节涵盖了来自 Google 白皮书^(⁵)的见解。对于*广域*上的分布式系统，分区是不可避免的，尽管不一定常见。如果你认为分区是不可避免的，那么任何分布式系统都必须准备好放弃一致性（AP）或可用性（CP）。

尽管是一个全球分布式系统，Spanner 声称其既一致又高可用。这意味着 Spanner 是一个 CA 类型的系统，但答案是否定的，因为在网络分区的情况下，Spanner 选择 C 并放弃 A，使其本质上成为一个 CP 系统。Google 对 Spanner 的策略是尽可能提高可用性，声称它是一个有效的 CA 系统。Google 引入了许多方法将可用性提升到非常高的水平。

声称***有效 CA*** 的一种方法是确保因分区导致的故障次数很少，从而保证更高的网络可用性。这是提高整体可用性的一个重大贡献。Google 的广域网极大地帮助了 Spanner 对网络可用性的这一要求。

Google 运行着自己的私有全球网络，该网络经过定制架构以限制分区，并针对 Spanner 这类系统的高可用性和性能需求进行了调优。每个数据中心都通过至少三条独立的光纤连接到私有全球网络，确保每对数据中心之间的路径多样性。每个数据中心内部都有大量的设备和路径冗余，确保通常的灾难性事件（例如光纤线路被切断等）不会导致服务中断。

Spanner 规避 CAP 定理的另一种方式是通过使用 *TrueTime*。

这是一项能够使用全球同步原子钟的服务。这使得事件能够按实时顺序排列，从而使 Spanner 能够在不同区域、不同大洲甚至跨多个大洲的众多节点之间实现一致性。TrueTime 还支持跨多个独立系统拍摄快照，只要这些系统使用（单调递增的）TrueTime 时间戳进行提交，就快照时间达成一致，并随时间推移存储多个版本（通常记录在日志中）。这改善了恢复时间和整体可用性。

它规避 CAP 定理的第三种方式是使用 *Paxos* 算法。该算法用于在分布式环境中达成共识。Paxos/共识机制是让一切正常工作的关键。其中一个重要原因在于事务的提交方式以及在此期间操作的处理方式。地理上分布的传统系统使用两阶段提交协议。这确保了每个站点在最终将事务标记为完成之前完成自己的工作。Spanner 使每个站点成为其他站点的完整副本，并使用 Paxos 共识算法在大多数站点完成其工作后提交事务。尚未完成更新的特定站点的用户可以被重新路由到已完成更新的站点，直到他们自己的站点完成更新。虽然这消除了死锁，但在这些特定时间间隔内会引入轻微的延迟。

除了这些方法，其他软件技巧也有所帮助。Spanner 在写操作期间仅锁定一个单元格（即特定行中的特定列），而不是锁定整行。实际上，这不仅加速了提交，还最大限度地减少了争用，确保了完整的数据库一致性。此外，对于能够容忍略微过时数据的只读操作，可以提供数据的旧版本。Spanner 加速的另一种方式是将子数据与其父数据物理上存放在同一位置。这使得包含层次结构数据（如采购订单及其行项目）的查询能够一次扫描完成，而无需数据库遍历两者之间的连接关系。

虽然 CAP 定理指出分布式数据库只能实现三个属性中的两个，但 Spanner 以一种良性的方式“*作弊*”，通过优化规避了分布式数据库强加的一些常规限制，实现了超过 *五个 9（99.999%）* 的可用性。在深入探讨 Cloud Spanner 之前，本章下一节将介绍最适合 Cloud Spanner 的工作负载。

### 最佳适用场景

数据库行业现在拥有各种数据库解决方案。每个都是可行的解决方案，每个都有自己的解决方案空间，并且每个都适用于不同的工作负载。

作为一种 OLTP 解决方案，Google Spanner 非常适合传统关系数据库支持的工作负载，例如库存管理和金融交易。解决方案空间的其他示例包括提供概率评估的应用程序，例如基于 AI 和高级分析的应用程序。

所谓概率性，我指的是动态选择一种方法来快速计算并返回输出。你可以称这种方法为算法。可能有多种算法可用于寻找解决方案，但它会动态选择一种能快速返回输出且输出足够好的算法。示例包括实时价格更新，或决定实时向最终用户投放广告的出价。Google 中的一个例子是 Google AdWords 应用程序面临的挑战：跟踪数十亿次点击，并将其汇总到广告投放和计费中。其中大部分是概率性的，跨越多个大国，并且具有低延迟要求。

Google 开发 Spanner 是对 Google 工程师技术创造力的致敬，他们努力解决新兴概率系统带来的挑战。Spanner 的另一个潜在用例是像 Gmail 这样的大规模公有云电子邮件系统。

## 开发支持

Cloud Spanner 通过支持标准工具和语言来简化应用程序开发。它支持模式（Schema）和 DDL 语句、SQL 查询、分布式事务以及 JDBC 驱动程序，并为最流行的语言提供客户端库，包括 Java、Go、Python、PHP、Node.js、C# 和 Ruby。

## 总结

本章概述了 Cloud Spanner。总结如下：

*   它是一个分布式数据库吗？是的
*   它是一个关系数据库吗？部分是的
*   它是一个符合 ACID 的数据库吗？是的
*   它是一个 SQL 数据库吗？大部分是的
*   它是 CP 还是 AP？CP，有效 CA，假设 99.999% 的可用性

下一章将解释数据在 Cloud Spanner 中建模、存储和查询的方式。

脚注 1



# 6. Cloud Spanner 详解

现在你已经熟悉了 Spanner，是时候更深入地了解其底层概念和特性了。与任何数据库一样，在开始使用之前进行深入研究是很有益处的。本章将探讨使用 Spanner 时的重要概念，从实例开始。本章涵盖了数据库、表和键的要点，同时还介绍了 Spanner 中处理操作的方式。

本章内容包括：

*   数据建模概念
*   使用 Spanner 建模时需牢记的设计考量
*   数据复制
*   事务及理解并发事务（附示例）
*   分布式环境中的操作

下一节从实例开始。

## 实例

Cloud Spanner 实例大致类似于一个 RDBMS 服务器。该实例包含一个或多个数据库，并拥有由其所有数据库使用的已分配资源（计算和存储）。图 6-1 展示了一个实例的假设表示。

![../images/489070_1_En_6_Chapter/489070_1_En_6_Fig1_HTML.jpg](img/489070_1_En_6_Fig1_HTML.jpg)

图 6-1

Cloud Spanner 实例

资源在实例创建期间分配，并由两个主要配置控制。这些配置决定了计算能力以及数据复制、存储和计算的方式。

Spanner 会自动复制数据。要创建的副本数量及其放置位置由第一个配置（实例配置）控制。有两个选项可用：区域和多区域。在区域配置中，数据在用户选择的单个区域内的三个可用区之间复制。而在多区域配置中，数据在不同区域的四个可用区之间复制，这些区域由用户选择的大洲决定。实际上，区域配置提供了针对整个可用区故障的安全性，而多区域配置则通过提供针对整个区域故障的安全性来提供更高的可用性保证。图 6-2 展示了一个具有区域配置的实例的假设表示。

![../images/489070_1_En_6_Chapter/489070_1_En_6_Fig2_HTML.jpg](img/489070_1_En_6_Fig2_HTML.jpg)

图 6-2

区域 Cloud Spanner 实例

图 6-3 展示了一个具有多区域配置的实例的假设表示。

![../images/489070_1_En_6_Chapter/489070_1_En_6_Fig3_HTML.jpg](img/489070_1_En_6_Fig3_HTML.jpg)

图 6-3

多区域 Cloud Spanner 实例

通过第一个配置，我们知道了要创建的副本数量以及数据放置的位置。第二个配置（节点分配）决定了实例服务（计算）和存储。资源按可用区分配。图 6-4 展示了一个具有三个节点的区域实例的假设表示。

![../images/489070_1_En_6_Chapter/489070_1_En_6_Fig4_HTML.jpg](img/489070_1_En_6_Fig4_HTML.jpg)

图 6-4

3 节点区域 Cloud Spanner 实例

如您所见，所有可用区都获得相同的资源（计算和存储）。在每个可用区内，实例所有数据库的数据将分布在这些节点上，这些节点负责处理其各自的数据部分。

### 注意

虽然九个节点看起来可能有些过度，但这符合 Cloud Spanner 对丰富查询、强一致性、高可用性和性能的保证。

后续章节将讨论数据如何在节点间分布。下一节将介绍 Spanner 中的数据建模概念。

## 数据建模

Cloud Spanner 在许多方面表现得像 RDBMS，但也有一些差异。本节将解释 Spanner 的数据建模概念，并在适用之处说明差异。从数据库和表开始。

### 数据库和表

与 RDBMS 一样，在 Spanner 中：

*   创建数据库是为了以表的形式将相关数据保存在一起。
*   表使用行和列以结构化格式存储数据。
*   模式是预定义的，包含多个列、列名以及数据类型和大小（如果适用）。

但是，在 Spanner 中，您只定义一个约束，即 NULLABILITY 约束。这使您可以控制该列是否可以包含 NULL 值。此外，Spanner 表支持有限的数据类型，如表 6-1 所列。

表 6-1

Spanner 支持的数据类型

| 类别 | 数据类型 |
| --- | --- |
| 数字 | INT64, FLOAT64 |
| 文本 | STRING |
| 日期时间 | TIMESTAMP, DATE |
| 布尔 | BOOL |
| 字节 | Bytes |
| 复杂 | ARRAY |

### 主键

在 Spanner 中定义模式时，必须指定主键。与 RDBMS 一样，Spanner 的主键唯一标识每一行，可以由单个列（单键）或一组列（复合键）组成。但 Spanner 中的主键也有一些差异。

*   在 RDBMS 中，创建主键不是强制性的，但在 Spanner 中是强制性的。
*   RDBMS 的主键包含一个或多个列。Cloud Spanner 的主键也可以有零个列。在这种情况下，该表将只包含一行。
*   RDBMS 的主键永远不能为 NULL；但是，Spanner 的主键列可以为 NULLABLE。由于它是唯一标识符，因此只有一行可以具有 NULL 值。

此外，Spanner 主键控制数据局部性，因为数据按主键值以键值格式排序存储（默认为升序）。该值包括所有相应的非键列。让我们看一个示例，创建一个名为 Artists 的表。表模式如表 6-2 所示。

表 6-2

Artists 表模式

| 列名 | 数据类型 |   |
| --- | --- | --- |
| *Artist ID* | INT64 | 主键 |
| *FirstName* | STRING [10] |   |
| *LastName* | STRING [20] |   |
| *EMailId* | STRING [50] |   |

Artists 表包含表 6-3 所示的数据。

表 6-3

Artists 数据

| Artist ID | First Name | Last Name | EMailId |
| --- | --- | --- | --- |
| 1 | Mike | Jonas | mike.j@gmail.com |
| 2 | Steffi | Graph | steffig@gmail.com |
| 3 | Stephan | Chart | steph@gmail.com |
| 4 | Leslie | John | ljohn@gmail.com |
| 5 | Kate | Charlie | katec@gmail.com |

图 6-5 展示了 Artists 表物理布局的假设表示，其中以 Artist ID 作为键，其余列数据作为值存储。

![../images/489070_1_En_6_Chapter/489070_1_En_6_Fig5_HTML.jpg](img/489070_1_En_6_Fig5_HTML.jpg)

图 6-5

Artists 表的物理布局

作为分布式数据库，Spanner 会自动对数据进行分区，并将其分布到其分配的节点上。分区由 Spanner 沿主键维度进行。因此，谨慎选择主键非常重要。



#### 选择键以避免热点

键的选择应确保数据均匀分布，且不会产生*热点*。那么什么是热点呢？假设托管 Artists 表的数据位于一个双节点实例上。这意味着该表的数据将沿着主键维度 ArtistId 分布在两个节点上。图 6-6 展示了数据在两个节点上的假设分布情况。

![../images/489070_1_En_6_Chapter/489070_1_En_6_Fig6_HTML.jpg](img/489070_1_En_6_Fig6_HTML.jpg)

图 6-6

主键 ArtistId 在区域 1 的两个节点上的分布

由于名为 ArtistId 的主键是一个单调递增的整数 ID，当你开始插入新数据时，由于其本质是递增的，所有新增数据都将开始出现在键空间的末尾。实际上，所有插入操作将只发生在节点 2 上。图 6-7 展示了新艺术家 ID 6、7、8、9、10、11 和 12 的插入情况。

![../images/489070_1_En_6_Chapter/489070_1_En_6_Fig7_HTML.jpg](img/489070_1_En_6_Fig7_HTML.jpg)

图 6-7

插入 ID 为 6、7、8、9、10、11 和 12 的新艺术家

*此场景说明了热点问题，因为负载仅压在一个节点上*。这实际上会破坏 Spanner 中的并行化，从而影响性能。为了处理此类场景，应避免使用顺序排列或单调递增的键，例如 ArtistId 列。相反，应选择一个能均匀分布数据并实现工作负载（读写）均匀分布且不产生热点的键。

然而，如果无法避免且必须使用顺序排列的键，则应考虑是否可以对它进行*哈希*处理。哈希处理可以相当均匀地将数据分布到不同的服务器上。在前面的例子中，如果对艺术家 ID 进行哈希处理，由于 ArtistId 列的哈希值将包含随机的字母数字数据，极不可能单调递增或递减，因此可以实现均匀分布。结果，数据表示将不会出现热点。

### 注意

产品网站上还定义了其他各种技术，您在高效选择键时应予以考虑。

下一节将探讨如何创建相关表以实现高效查询。

### 交错

Spanner 允许您根据查询模式选择表数据的物理表示形式。为了处理表之间相互关联且经常一起查询的关系，Spanner 允许您在表之间定义层级（父子）关系，由于层级相关表的数据将共同驻留并存储在磁盘上，因此可以实现高效检索。

### 注意

表之间的父子关系最多可以指定七层嵌套。

这种关系是通过将子表（包含相关信息的表）创建为父（主）表的交错表来定义的。

为了理解这一点，示例引入了另一个名为 Albums 的表，该表按艺术家存储专辑详细信息，其模式和数据分别如表 6-4 和表 6-5 所示。

表 6-5

Albums 数据

| 专辑 ID | 艺术家 ID | 专辑标题 |
| --- | --- | --- |
| 1 | 1 | Junk yard |
| 2 | 1 | Go On |
| 3 | 2 | Girls like you |
| 4 | 2 | Color Green |
| 5 | 2 | Purple |

表 6-4

Albums 表模式

| 列名 | 数据类型 |   |
| --- | --- | --- |
| AlbumId | `INT64` | 主键 |
| ArtistId | `INT64` |   |
| 专辑标题 | `STRING [50]` |   |

目前，Albums 表像其他普通表一样创建。使用两个表（Artists 和 Albums）的键 ID，数据的物理布局现在如图 6-8 所示。

![../images/489070_1_En_6_Chapter/489070_1_En_6_Fig8_HTML.jpg](img/489070_1_En_6_Fig8_HTML.jpg)

图 6-8

Artists 和 Albums 表的物理布局

如您所见，数据存储在连续空间中。在这种情况下，在跨节点分布数据时，Albums 表的行很可能最终位于一个节点上，而 Artists 表位于另一个节点上。如果不需要一起查询这些表，这将是合适的，但由于在这种情况下，您总是会结合 Artists 来查询 Albums，这种表示形式将对性能产生负面影响。因此，在这种情况下，将 Albums 创建为 Artists 的交错表是合适的。这样做时，您需要注意，Spanner 使用父表的主键将子数据与相应的父记录存储在一起。因此，当您交错表时，父表的主键列必须强制作为子表主键的前缀（顺序相同，从与父表相同的列开始）。因此，现在 Albums 表的主键将由 ArtistId 和 AlbumId 组成。定义了交错后，表模式如表 6-6 所示，两个表的物理布局如图 6-9 所示。

![../images/489070_1_En_6_Chapter/489070_1_En_6_Fig9_HTML.jpg](img/489070_1_En_6_Fig9_HTML.jpg)

图 6-9

交错后的 Artists 和 Albums 表

表 6-6

Albums 表模式

| 列名 | 数据类型 |   |
| --- | --- | --- |
| ArtistId | `INT64` | 主键（列 1） |
| AlbumId | `INT64` | 主键（列 2） |
| 专辑标题 | `STRING [50]` |   |

如您所见，数据是交错的。Artists 表中的每一行后面都跟着子表 Albums 中由其 ArtistId 列值决定的所有行。整个表示形式看起来像一个大的扁平表。

实际上，这种沿着主键维度将子行插入父行之间的过程称为**交错**。子表称为**交错表**，父表称为**根表**或**顶层表**。可以看出，这将实现快速查询，因为一起查询的数据存储在一起。

因此，在设计模式时，识别查询模式以确定需要共同驻留的表非常重要。这样，在实际创建表时，就可以定义适当的交错。

您现在熟悉了两个重要的设计决策——选择合适的主键以避免热点，以及识别查询模式以交错相关表。下一步是理解另一个有趣的概念，*拆分*。



### 数据分片

如您所知，Cloud Spanner 使用主键维度来对数据进行分区。**数据分片**决定了在该维度内进行分区的具体位置。实际上，Cloud Spanner 利用数据分片来逻辑地对行进行分组，使它们彼此独立，并且可以独立移动，而不会影响其他数据组及其性能。

当 Cloud Spanner 因数据量或负载认为有必要时，它会自动进行分片。分片是在根行边界处进行的，其中根行是根表中的行，因此根行及其所有后代（行树）始终位于同一个分片中。图 6-10 展示了一个行树，即根行及其所有后代。

![../images/489070_1_En_6_Chapter/489070_1_En_6_Fig10_HTML.jpg](img/489070_1_En_6_Fig10_HTML.jpg)

图 6-10

行树

虽然您无法控制何时或如何进行分片，但您可以控制定义根表和行树的方式。实际上，在设计数据库以实现适当扩展时，选择正确的根表至关重要。

回到示例，您可以看到存在一系列可能的数据分片（因为您正在查询特定艺术家的专辑详情），每个分片对应一个不同的艺术家 ID 值，如图 6-11 所示。

![../images/489070_1_En_6_Chapter/489070_1_En_6_Fig11_HTML.jpg](img/489070_1_En_6_Fig11_HTML.jpg)

图 6-11

数据分片

这些是可以移动而不会影响任何其他行的行组。数据分片补充了 Spanner 中的数据分布。在了解了选择合适主键、交错表和数据分片这些重要概念之后，接下来我们来看看索引。

### 二级索引

如您所知，数据按主键排序存储，因此任何涉及主键字段的查询总能获得更快的查询速度。然而，对其他非键字段进行查询将导致全表扫描，从而降低查询性能。为了应对这种情况，与其他数据库一样，Spanner 允许您在非键字段上创建二级索引。

在某个字段上创建二级索引会将该索引字段（按创建时指定的顺序排序，默认为升序）与关联的键字段值一起存储。假设您想按姓氏（升序）为艺术家建立索引。表 6-7 显示了按姓氏索引的数据。

表 6-7

ArtistsByLastName（升序）

| 姓氏 | 艺术家 ID |
| --- | --- |
| Charlie | 5 |
| Chart | 3 |
| Graph | 2 |
| John | 4 |
| Jonas | 1 |

因此，如果您查询`获取姓氏值在指定范围内的艺术家 ID`，此索引将能够更快地返回结果，而无需进行任何表扫描，因为所有数据都已在索引本身中可用。

#### STORING 子句

现在，您可以将查询重新表述为`获取姓氏值在指定范围内的艺术家 ID 和名字`。由于在这种情况下，名字不在索引中，此查询将需要与艺术家表进行`JOIN`操作来获取名字，从而对查询性能产生负面影响。

为了应对这种情况，Spanner 允许您使用`STORING`子句，该子句会将列的数据复制到索引中。表 6-8 显示了索引 ArtistsByLastName 也`STORING`了名字字段。

表 6-8

包含 STORING 子句中名字字段的 ArtistsByLastName（升序）

| 姓氏 | 艺术家 ID | 名字 |
| --- | --- | --- |
| Charlie | 5 | Kate |
| Chart | 3 | Stephan |
| Graph | 2 | Steffi |
| John | 4 | Leslie |
| Jonas | 1 | Mike |

#### 交错索引

与交错表类似，Spanner 允许您根据使用情况创建索引。假设您想按名称索引专辑，但不是将所有专辑一起索引，而是希望为每个艺术家 ID 分别索引它们。为了满足此需求，Spanner 允许您创建交错索引。这些索引将交错在父（根）表中，类似于每个根行都有一个本地索引。表 6-9 显示了交错索引 AlbumsByNameForEachArtist。

表 6-9

AlbumsByNameForEachArtist

| 艺术家 ID | 专辑名称 | 专辑 ID |
| --- | --- | --- |
| 1 | Go On | 2 |
| 1 | Junk Yard | 1 |
| 2 | Color Green | 4 |
| 2 | Girls Like You | 3 |
| 2 | Purple | 5 |

与交错表一样，这使相关行能够彼此靠近放置，从而有效提高性能，因为需要一起引用的数据总是放在一起。

因此，索引可以非常强大，因为它们通过以您需要的格式保存数据来加快查询速度。然而，二级索引的代价是您最终需要支付存储开销，因为某些数据会被多次存储，例如使用交错索引和`STORING`子句时。这还会进一步影响写入性能。

在掌握了所有这些概念之后，接下来我们通过一个示例来看看数据是如何分布和复制的。

## 复制

您现在已经知道，Cloud Spanner 实例会自动：

*   根据所选的实例配置复制数据
*   根据分配的节点分布数据
*   沿主键维度对数据进行分片

有了这些细节，您可以考虑一个五节点 Cloud Spanner 区域配置实例的示例，并查看数据分布和复制的方式。如前所述，区域配置意味着数据将在同一区域内的三个可用区之间进行复制。一个五节点实例意味着在每个可用区内，数据将分布在五个节点上。该实例的假设表示如图 6-12 所示。

![../images/489070_1_En_6_Chapter/489070_1_En_6_Fig12_HTML.jpg](img/489070_1_En_6_Fig12_HTML.jpg)

图 6-12

位于 us-central1 区域、采用区域配置的五节点实例

假设该实例托管一个名为 TestDB 的数据库，其中包含一个名为 TableA 的表，其模式如表 6-10 所示。

表 6-10

TableA 模式

| 列名 | 数据类型 |   |
| --- | --- | --- |
| ID | INT64 | 主键 |
| Value | STRING |   |

让我们进一步假设该表具有表 6-11 中概述的数据分片。

表 6-11

TableA 分片详情

| 分片 | 键范围 |
| --- | --- |
| 0 | <100 |
| 1 | >=100 且 <500 |
| 2 | >=500 且 <1000 |
| 3 | >=1000 且 <2000 |
| 4 | >=2000 且 <2500 |
| 5 | >=2500 且 <4000 |
| 6 | >=4000 且 <7000 |
| 7 | >=7000 |



### 注意

这种拆分分布对用户是透明的，由 Cloud Spanner 自动处理。本节内容仅供理解之用。

该分布意味着，如果你需要查找 ID 为 2500 的行，就必须检查拆分 5，因为该拆分包含键范围 >=2500 且 <4000 的数据。基于所有假设，假设的拆分分布将如图 6-13 所示。

![../images/489070_1_En_6_Chapter/489070_1_En_6_Fig13_HTML.jpg](img/489070_1_En_6_Fig13_HTML.jpg)

图 6-13

数据分布的假设表示

你可以从该分布中了解到以下内容：

*   数据以拆分的形式存储。

*   一个节点托管一个或多个拆分。当拆分数超过分配给实例的节点数时，就会出现这种情况。

*   复制是在拆分级别进行的。

*   拆分副本（或复制副本）会跨独立的故障区域进行复制，具体由实例配置决定。在此示例中，每个拆分有三个副本。

每个副本可根据其类型服务于不同的目的。表 6-12 列出了 Spanner 副本的不同类型。

表 6-12

副本类型

| 读/写 | 只读 | 见证者 |
| --- | --- | --- |
| 副本持有拆分的完整副本 | 副本持有拆分的完整副本 | 不维护数据的完整副本 |
| 数据始终是最新的 | 数据可能过时 | 不适用 |
| 同时处理读写流量 | 仅处理读取流量<br>这些节点使我们能够扩展读取容量 | 既不处理读取也不处理写入 |
| 可以选举领导者并投票决定是否提交写入 | 不能参与领导者选举，也不能投票提交写入；这意味着增加读取副本不会增加写入所需的法定人数大小，其位置也不会影响写入延迟 | 可以选举领导者并投票决定是否提交写入。这些副本使得在不消耗存储和计算资源的情况下更容易达成写入的法定人数 |
| 也可以成为领导者 | 不能成为领导者 | 不能成为领导者 |

每个拆分副本形成一个副本集。在每个集合中，会选举一个副本作为领导者，负责对该拆分的所有写入操作。所有其他副本（见证者除外）都可以处理读取请求。图 6-14 以橙色高亮显示了每个副本集的领导者。

![../images/489070_1_En_6_Chapter/489070_1_En_6_Fig14_HTML.jpg](img/489070_1_En_6_Fig14_HTML.jpg)

图 6-14

高亮显示领导者的数据分布假设表示

Spanner 使用基于 Paxos（共识协议）的同步复制方案，每当发起写入时，每个投票副本都必须在写入提交前进行投票。Cloud Spanner 解决的主要问题是在全球范围内进行数据库复制，并在多个用户执行需要系统连接全球数据中心的交易时，提供数据一致性。Cloud Spanner 通过使用 Paxos 消除了瓶颈，Paxos 依赖一种算法在全局分布的节点之间建立共识以执行提交。在本章后面，你将更深入地了解在 Spanner 中执行读/写操作时其工作方式。在此之前，理解操作的发生方式非常重要。

## 事务

在 Spanner 中，所有操作——无论是读取、写入，还是同时读写——都在事务内进行。Spanner 支持两种事务模式：读/写和只读。这两种事务模式在处理数据访问的方式上有所不同。让我们从读/写事务模式开始。

### 读/写

读/写模式允许对数据进行修改（插入、删除和更新）。为此，它们会获取锁以确保数据保持一致。这些事务主要包含写入操作，可能伴随或不伴随读取操作。假设你有一个维护储蓄账户详情的表。表结构如表 6-13 所示。

表 6-13

储蓄账户表结构

| 列名 | 数据类型 |
| --- | --- |
| 账户 ID | `STRING` |
| 金额 | `INT64` |
| 最后操作 | `STRING` |
| 最后修改日期 | `DATE` |

图 6-15 展示了一个读/写事务及其内部发生的操作。

![../images/489070_1_En_6_Chapter/489070_1_En_6_Fig15_HTML.jpg](img/489070_1_En_6_Fig15_HTML.jpg)

图 6-15

读/写事务

它首先从表中读取金额。然后处理数据。例如，假设你检查金额。如果大于 100 美元，你就向其添加 100 美元。最后，你保存更新后的数据。图 6-16 展示了锁定机制；锁是在每一步获取的。

![../images/489070_1_En_6_Chapter/489070_1_En_6_Fig16_HTML.jpg](img/489070_1_En_6_Fig16_HTML.jpg)

图 6-16

获取的锁

如你所见，读取操作获取了一个*共享*锁。在数据库中的任何时间点，都可能同时运行多个并发事务。此锁允许其他事务继续读取。实际上，它不会阻塞其他读取操作。当发起*提交*时，意味着事务已准备好将数据应用回数据库。此时，它会尝试在数据点上获取一个*排他*锁。这将阻塞所有对该数据的新读取请求，并等待现有锁被清除。一旦所有锁被清除，它就会放置排他锁并应用所有写入操作。完成后，锁被释放。金额字段将显示更新后的数据。

请注意，Cloud Spanner 中的更新并非原地更新，而是使用 MVCC（多版本并发控制）方法来修改数据。这意味着写入操作不会覆盖数据。相反，会创建一个不可变的副本，并打上写入事务提交时间的时间戳。实际上，Cloud Spanner 维护了数据的多个不可变版本。下一节将介绍只读事务模式。


### 只读模式

当操作仅为读取操作且不涉及更新时，这是首选的事务模式。此模式不获取锁，也不会被任何读/写事务阻塞。每当它启动时，它会获取一个在该时间点有效的*快照*，并且事务内的所有读取都将返回相同的值。实际上，事务内的所有读取都将看到一致的值视图。我们进一步假设账户表包含数据，如表 6-14 所示。

表 6-14

账户数据

| 账户 ID | 金额 | 上次操作 | 上次修改日期 |
| --- | --- | --- | --- |
| 1 | $1000 | 存入 | 2019 年 8 月 23 日 |
| 2 | $90 | 支出 | 2019 年 8 月 18 日 |

图 6-17 展示了一个名为*TxnR*的只读事务。

![../images/489070_1_En_6_Chapter/489070_1_En_6_Fig17_HTML.jpg](img/489070_1_En_6_Fig17_HTML.jpg)

图 6-17

只读事务

如图所示，你只能进行读取操作，不能进行更新。通常，你可以使用读取操作来处理数据并将结果展示给最终用户。当有多个读取操作同时发生时，最好使用只读事务模式。在 TxnR 中，所有读取操作都将返回 $1000 的结果，因为 Begin 事务已经捕获了数据的快照，并且所有读取都引用该快照。

在某些情况下，你可能需要执行单个读取调用或并行读取数据。Cloud Spanner 允许你通过单次读取选项来实现这一点，这些读取是在事务上下文之外进行的。单次读取是 Spanner 中最简单、最快的操作。

默认情况下，只读事务内的读取和单次读取会选择最新的时间戳；但是，Cloud Spanner 允许你控制数据的时效性。在任何时间点，Cloud Spanner 都可以执行最多过去一小时的读取。

### 注意

正如你之前所见，写入操作会导致创建不可变的副本。实际上，在任何给定时间，你都会维护多个副本。Cloud Spanner 会在后台持续垃圾回收旧副本以回收存储空间。这个过程被称为“版本 GC”。默认情况下，版本 GC 会在版本超过一小时后回收它们。因此，Cloud Spanner 无法在超过一小时的读取时间戳上执行读取。

实际上，Cloud Spanner 允许你执行两种类型的读取：强读取和过时读取。*强读取*是默认的读取方式，获取最新数据，读取操作可以看到在读取开始之前所有已提交事务的效果。*过时读取*允许你读取过去的数据，并进一步分为两种类型：*精确*过时和*有界*过时。*精确*过时读取用户指定时间戳的数据，例如 2019-09-16T15:01:23。在*有界*过时中，用户不指定时间戳，而是指定一个界限，例如 7s。当事务基于指定的界限运行时，Spanner 会选择该界限内最新的时间戳。有界过时读取比精确过时读取慢；但是，它们返回最新的数据。读取类型通过在读取时指定时间戳界限来控制。

当你使用只读副本扩展读取操作时，这些读取类型非常有用。只读副本可能稍微有些过时。如果应用程序愿意容忍过时数据，那么它可以获得更快的响应，因为它们能够从最近的只读副本读取，而无需与可能地理位置较远的主副本通信。

现在你已经熟悉了可用的事务模式，接下来让我们看看 Spanner 如何处理其分布式环境中的并发事务。

### 处理多个事务

Cloud Spanner 提供了最严格的并发控制，即外部一致性。这意味着多个事务可以在不同的服务器上（这些服务器可能分布在不同的时区、不同的数据中心）并行运行，而不会导致任何不一致。正确的时间戳是实现外部一致性的必要条件。为此，Spanner 使用了 *TrueTime*，这是谷歌开发的一项技术。这是一个高可用、分布式的时钟，使得在谷歌服务器上运行的应用程序能够生成单调递增的时间戳，而无需任何全局通信。

你可以通过一个员工薪资系统的例子来进一步理解这一点。该系统包含三个表。表模式如表 6-15 至 6-17 所示。

表 6-17

报销表模式

| 列名 | 数据类型 |
| --- | --- |
| 员工 ID | `INT64` |
| 月份 | `STRING` |
| 报销金额 | `INT64` |
| 是否已处理 | `BOOLEAN` |
| 处理日期 | `DATE` |

表 6-16

预支款表模式

| 列名 | 数据类型 |
| --- | --- |
| 员工 ID | `INT64` |
| 月份 | `STRING` |
| 预支金额 | `INT64` |
| 是否已调整 | `BOOLEAN` |
| 处理日期 | `DATE` |

表 6-15

薪资表模式

| 列名 | 数据类型 |
| --- | --- |
| 员工 ID | `INT64` |
| 月份 | `STRING` |
| 薪资 | `INT64` |
| 处理日期 | `DATE` |

#### 读/写事务

我们进一步假设有两个事务在运行。第一个事务称为 Tx1，负责调整已预支的款项；第二个事务 Tx2，负责调整报销金额。图 6-18 展示了事务 Tx1 中的操作。

![../images/489070_1_En_6_Chapter/489070_1_En_6_Fig18_HTML.jpg](img/489070_1_En_6_Fig18_HTML.jpg)

图 6-18

调整预支款的事务

图 6-19 展示了事务 Tx2 中的操作。

![../images/489070_1_En_6_Chapter/489070_1_En_6_Fig19_HTML.jpg](img/489070_1_En_6_Fig19_HTML.jpg)

图 6-19

调整报销的事务

##### 顺序发生

现在你可以看到两者的并发发生情况。图 6-20 展示了这两个事务一个接一个地发生。

![../images/489070_1_En_6_Chapter/489070_1_En_6_Fig20_HTML.jpg](img/489070_1_En_6_Fig20_HTML.jpg)

图 6-20

读/写事务一个接一个地执行

由于使用 TrueTime 来确保正确的时间戳，TrueTime 保证，因为 Tx2 在 Tx1 完成后才开始提交，所以数据库的所有读取者都会观察到 Tx1 发生在 Tx2 之前。这保证了没有任何更新会丢失。



##### 同时发生

接下来，我们来看一下事务同时启动的情况，如图 6-21 所示。

![../images/489070_1_En_6_Chapter/489070_1_En_6_Fig21_HTML.jpg](img/489070_1_En_6_Fig21_HTML.jpg)

图 6-21

事务同时发生

两个事务中的读取操作都获取了共享锁。由于 Tx1 的写入操作在 Tx2 之前开始提交，Tx1 尝试获取排他锁。它将等待 Tx2 获取的读取锁被释放。在这种情况下，Spanner 使用*伤害-等待*算法并中止事务 Tx2，以便 Tx1 能够获取锁并继续其更新操作。图 6-22 展示了已获取的读取锁。

![../images/489070_1_En_6_Chapter/489070_1_En_6_Fig22_HTML.jpg](img/489070_1_En_6_Fig22_HTML.jpg)

图 6-22

已获取的读取锁

图 6-23 展示了事务 Tx2 被中止，以便 Tx1 能够继续其更新操作。

![../images/489070_1_En_6_Chapter/489070_1_En_6_Fig23_HTML.jpg](img/489070_1_En_6_Fig23_HTML.jpg)

图 6-23

事务被中止（伤害-等待）

在此过程中，Tx2 提交失败，稍后将重试。这样做是为了避免死锁。此外，这也保证了如果多个并发事务同时启动，不会有任何更新丢失，因为在任何时间点，只有一个事务会更新数据，而其他事务会在稍后重试。在底层，每个事务的“年龄”被用来解决锁冲突问题。较年轻的事务会等待，但较年长的事务会伤害（中止）较年轻的事务。通过给予较年长的事务优先权，Spanner 确保了每个事务最终都有机会进行更新。

##### 数据失效

接下来，我们来看图 6-24 所示的情况，即 Tx1 读取并更改了薪资数据，而 Tx2 读取了相同的数据。

![../images/489070_1_En_6_Chapter/489070_1_En_6_Fig24_HTML.jpg](img/489070_1_En_6_Fig24_HTML.jpg)

图 6-24

事务（数据失效）

由于 Tx2 在 Tx1 提交之前就已启动，它将读取到已被 Tx1 更改所失效的薪资值。在这种情况下，Tx2 同样会被终止，以确保 Tx1 的更新不会被覆盖。实际上，在做出更新之前，事务会等待读取锁被释放，并验证其在事务内获取的所有读取锁仍然有效。这意味着在它读取数据之后，数据没有发生任何更改。

##### 不同字段的更新

看一下图 6-25 所示的事务。

![../images/489070_1_En_6_Chapter/489070_1_En_6_Fig25_HTML.jpg](img/489070_1_En_6_Fig25_HTML.jpg)

图 6-25

事务同时更新不同字段

事务 Tx1 正在处理薪资字段，而 Tx2 正在处理处理日期字段。这两个事务很可能同时尝试更新同一行数据。然而，与之前为避免死锁而中止事务 Tx2 的场景不同，这里两个事务都将成功执行。这是因为 Cloud Spanner 在单元格级别（即一行和一列）进行锁定。行是相同的，但两个事务正在处理的列是不同的。因此，由于要更新的单元格不同，不会产生冲突。

##### 盲写

现在，我们来看一下并发读/写事务的场景，其中只有写操作，且写操作之后没有读操作。这种操作被称为*盲写*。将当前月份的薪资详情插入到薪资表中就是一个例子。写锁通常是排他性的，即只有一个写入者更新数据。虽然这通过防止数据上的竞态条件来避免数据损坏，但它确实会影响吞吐量。

在 Spanner 的盲写中，允许共享写锁。这得益于 TrueTime 的使用。TrueTime 为每个事务保证一个唯一的时间戳，因此多个盲写可以并行运行，从而更新相同的数据，而无需担心数据损坏或丢失。此功能不仅避免了竞态条件，还为盲写带来了显著的吞吐量提升。

#### 读/写与只读事务

现在，我们有一个读/写事务和只读事务同时运行的场景，如图 6-26 所示。

![../images/489070_1_En_6_Chapter/489070_1_En_6_Fig26_HTML.jpg](img/489070_1_En_6_Fig26_HTML.jpg)

图 6-26

多个读/写事务和只读事务同时发生

如您所见，只读事务 Txr1 和 Txr2 交错穿插在两个读/写事务 Tx1 和 Tx2 之间。您可以进一步假设薪资表数据在不同时间戳下如表 6-18 至 6-20 所示。

表 6-20

t2 时刻的薪资数据

| 员工 ID | 月份 | 薪资 | 处理日期 |
| --- | --- | --- | --- |
| 1 | 2019 年 8 月 | $10000 | 2019 年 8 月 23 日 |

表 6-19

t1 时刻的薪资数据

| 员工 ID | 月份 | 薪资 | 处理日期 |
| --- | --- | --- | --- |
| 1 | 2019 年 8 月 | $500 | 2019 年 8 月 23 日 |

表 6-18

t0 时刻的薪资数据

| 员工 ID | 月份 | 薪资 | 处理日期 |
| --- | --- | --- | --- |
| 1 | 2019 年 8 月 | $1000 | 2019 年 8 月 23 日 |

以下是每个事务读取到的值：

*   在 Txr1 中，所有读取操作都将显示时间戳 t0 时的值，即仅为 $1000，因为它是在 Tx1 提交之前启动的，并且获取的快照是时间戳 t0 的。事务内的所有读取都返回该快照中的值，因此即使第二次读取发生在 Tx1 提交时间戳之后，这些更改也不会反映在此事务的读取中。

*   Tx1 提交的更改将在 Txr2 的读取中可见，因为该事务的快照是在 Tx1 提交之后获取的。此事务中的每次读取都将显示 $500。与 Txr1 一样，Txr2 中的读取不会显示事务 Tx2 所做的更改。

这保证了防止不可重复读和脏读的安全性。*不可重复读*是指在一个事务内，由于交错执行的读/写事务而导致读取到不同值的情况。*脏读*是指读取到尚未提交的更改。

在了解了 Spanner 中操作执行的方式之后，是时候回过头来看看 Spanner 如何在其分布式数据集上执行读/写操作了。

## 分布式事务详解

要理解分布式事务，您需要回到假设的数据分布情况，如图 6-27 所示。

![../images/489070_1_En_6_Chapter/489070_1_En_6_Fig27_HTML.jpg](img/489070_1_En_6_Fig27_HTML.jpg)

图 6-27

数据分布的假设表示（突出显示了领导者）

分布式数据表模式和假设的分片分布如表 6-21 和 6-22 所示。

表 6-22

TableA 分片详情

| 分片 | 键范围 |
| --- | --- |
| 0 | <100 |
| 1 | >=100 且 <500 |
| 2 | >=500 且 <1000 |
| 3 | >=1000 且 <2000 |
| 4 | >=2000 且 <2500 |
| 5 | >=2500 且 <4000 |
| 6 | >=4000 且 <7000 |
| 7 | >=7000 |

表 6-21

TableA 模式

| 列名 | 数据类型 |   |
| --- | --- | --- |
| ID | INT64 | 主键 |
| Value | STRING |   |

让我们从写入操作开始。


好的，作为一名高级文档工程师和翻译员，我将严格遵循您提供的注意事项和示例格式，将给定的英文文本翻译成中文。


### 写入操作

由于数据分布在各个分片中，写入操作主要有两种使用场景：

*   涉及单个分片。针对行 ID 7 执行更新语句。
*   涉及多个分片。针对行 ID 410、500、1300 和 2300 执行更新操作。

我们先来看第一种场景。事务发出 `COMMIT` 语句，开始在数据库中写入数据。具体流程如下：

*   步骤 1：确定该分片的领导者副本。在此示例中，分片为 0，领导者副本位于节点 1 上。
*   步骤 2：领导者副本尝试在其本地数据副本上获取排他锁。此外，它会向投票副本转发提交请求以征得同意。
*   步骤 3：如果成功获取锁并收到多数投票，它会尝试为提交分配一个时间戳，并等待其确定性。同时，它会将写入操作发送到托管数据副本的其他副本。副本将写入内容存储到稳定存储中，并向领导者反馈。一旦多数副本响应且提交等待结束，领导者即可确认提交将开始。
*   步骤 4：将时间戳反馈给客户端和领导者。其他副本开始应用更改。
*   步骤 5：完成后，释放锁。

由于此写入仅涉及单个分片，因此是最廉价、最快的写入方式。现在，我们来看第二种涉及多个分片的场景。这种更新操作通过标准的**两阶段提交**算法，使用额外的协调层。与单节点操作类似，事务发出 `COMMIT` 语句，开始在数据库中写入数据。具体流程如下：

*   步骤 1：确定这些分片的领导者副本。分片为 1、2、3 和 4。领导者副本分布在节点 1、2 和 3 上。
*   步骤 2：由于涉及多个分片，其中一个分片的领导者将承担协调者的角色，其余领导者则成为参与者。在此示例中，假设分片 1 成为协调者。作为协调者，其职责是确保事务的原子性——更改要么应用于所有分片，要么完全不应用。
*   步骤 3：两阶段提交的第一阶段。

与单分片读取类似，所有相关分片的领导者（无论角色如何）都尝试在本地数据副本上获取排他锁。在此示例中，以下分片尝试在行 ID 上获取写锁：分片 1 => 行 ID 410，分片 2 => 行 ID 500，分片 3 => 行 ID 1300，分片 4 => 行 ID 2300。

每个分片领导者通过将其锁集合复制到其分片副本中的至少多数副本，来记录其锁集合。一旦它们能够持有锁，就会通知协调者。

如果所有分片领导者都能成功获取锁，协调者将进入下一步。

与单分片读取类似，协调者随后尝试为提交分配一个时间戳，并等待其确定性。同时，它将写入操作发送到所有副本。副本将写入内容存储到其稳定存储中，并向领导者反馈。一旦多数副本响应且提交等待结束，提交的第二阶段开始。

*   步骤 4：两阶段提交的第二阶段。

协调者将结果通知给所有参与者的领导者。参与者的领导者再将相同信息通知给其所有副本。

协调者及其所有参与者将更改应用到各自的数据。协调者领导者通知客户端事务已提交。

*   步骤 5：完成后，释放锁。

无论写入是涉及单个节点还是多个节点，只有当达到写入法定人数时，即多数投票副本（有资格对写入提交进行投票的副本）同意提交写入时，写入才会被标记为已提交。写入始终发生在领导者副本和副本集中非见证副本上。下一节将介绍读取操作。

### 读取操作

您现在已经知道，读取可以是读写事务的一部分，也可以是只读事务的一部分。作为读写事务一部分的读取将始终由领导者副本提供服务，因为它需要加锁。作为只读事务（或单次读取）一部分的读取可以由任何副本提供服务。是否需要与领导者副本通信取决于读取类型方法：强一致读取或弱一致读取。

*强一致*读取可以访问任何副本，但*弱一致*读取始终访问最近的可用副本。以下是一个强一致读取操作，它读取行 ID >= 0 且 < 700 的行。

1.  确定分片。在此示例中，分片为 0、1 和 2。由于是强一致读取，会选取当前的 TrueTime 时间戳，并将请求连同读取时间戳一起发送到分片 0、1 和 2 的任意副本。
2.  此步骤取决于副本类型。在此示例中，只有两种可能性——该副本是领导者或不是领导者。
    1.  如果该副本恰好是领导者，则可以直接进行读取，因为领导者上的数据始终是最新的。
    2.  如果不是领导者副本，则有两种新的可能性。数据已更新或未更新。
        1.  如果数据已更新，则直接提供读取服务。
        2.  如果数据不是最新的，它会与领导者交互以获取最新更新。一旦应用了更新，数据状态变为最新，然后提供读取服务。
3.  合并从副本收到的结果，并返回给客户端。

如果您执行弱一致读取，则可以跳过步骤 2.b.(ii)。

## 总结

本章介绍了数据的存储方式，并探讨了重要的建模概念，包括简要了解 Spanner 中处理事务的方式。下一章将开始介绍如何使用 Spanner 进行开发。

# 7. Spanner 入门

现在我们已经了解了 Cloud Spanner 的基本概念、其各种特性以及处理数据的方式，让我们开始使用它。

在本章中，我们将介绍：

*   使用 Cloud Console 操作 Spanner
*   创建一个以 Spanner 为数据库的 Python 程序

让我们从配置我们的实例开始。我们现在知道，实例是为在实例内创建的数据库所使用的资源分配。

## 配置 Cloud Spanner 实例

导航到 URL [`https://console.cloud.google.com/`](https://console.cloud.google.com/)。如果尚未登录，请使用您的 Google 帐户登录，并确保在项目下拉菜单中选择了您的项目。为了运行 Cloud Spanner 的所有练习，我们创建了一个名为 *DemoSpanner* 的项目。图 7-1 显示了所选项目。

![../images/489070_1_En_7_Chapter/489070_1_En_7_Fig1_HTML.jpg](img/489070_1_En_7_Fig1_HTML.jpg)

图 7-1

项目选择

接下来，我们打开左侧导航菜单，在“存储”部分下方选择“Spanner”，如图 7-2 所示。

![../images/489070_1_En_7_Chapter/489070_1_En_7_Fig2_HTML.jpg](img/489070_1_En_7_Fig2_HTML.jpg)

图 7-2

“存储”部分下的 Spanner

或者，我们可以在搜索栏中输入“spanner”，然后从下拉菜单中选择“Spanner”，如图 7-3 所示。

![../images/489070_1_En_7_Chapter/489070_1_En_7_Fig3_HTML.jpg](img/489070_1_En_7_Fig3_HTML.jpg)

图 7-3

搜索栏中的 Spanner（顶部面板）

这将带我们进入 Cloud Spanner API 页面，如图 7-4 所示。点击**启用**。

![../images/489070_1_En_7_Chapter/489070_1_En_7_Fig4_HTML.jpg](img/489070_1_En_7_Fig4_HTML.jpg)

图 7-4

Cloud Spanner API 页面



### 注意

该页面仅在首次访问时显示，后续访问将直接跳转到 Cloud Spanner 页面。

启用 API 需要几秒钟时间，之后我们会重定向到 Cloud Spanner 页面。图 7-5 展示了该页面。

![../images/489070_1_En_7_Chapter/489070_1_En_7_Fig5_HTML.jpg](img/489070_1_En_7_Fig5_HTML.jpg)

图 7-5

Cloud Spanner 页面

您会看到*创建实例*按钮。点击*创建实例*。这将带我们进入如图 7-6 所示的表单，其中包含了设置实例所需的所有信息。

![../images/489070_1_En_7_Chapter/489070_1_En_7_Fig6_HTML.jpg](img/489070_1_En_7_Fig6_HTML.jpg)

图 7-6

Cloud Spanner 创建实例页面

让我们从实例标识开始。第一部分允许我们为实例提供名称和 ID。我们首先指定一个用户友好的名称，这仅用于显示目的。我们将实例命名为 *DemoCloudSpanner*。接下来，我们指定实例 ID，该标识符不仅用于唯一标识实例，还将用于与实例的任何通信。我们将其命名为 *democloudspanner*。

接下来，我们选择配置。这为我们提供了两个选项：区域和多区域。选择区域选项会显示已配置的区域，如图 7-7 所示，使我们能够选择最适合我们读写工作负载的区域。

![../images/489070_1_En_7_Chapter/489070_1_En_7_Fig7_HTML.jpg](img/489070_1_En_7_Fig7_HTML.jpg)

图 7-7

区域配置

多区域选项会显示已配置的大洲，使我们能够选择最能覆盖我们工作负载区域的大洲。图 7-8 显示了可用大洲的列表。

![../images/489070_1_En_7_Chapter/489070_1_En_7_Fig8_HTML.jpg](img/489070_1_En_7_Fig8_HTML.jpg)

图 7-8

多区域配置

对于此示例，我们选择区域选项，并选择 asia-east1 区域。当我们进行选择时，可以在右侧面板中查看配置详情，如图 7-9 所示。

![../images/489070_1_En_7_Chapter/489070_1_En_7_Fig9_HTML.jpg](img/489070_1_En_7_Fig9_HTML.jpg)

图 7-9

配置详情

接下来，我们为实例分配节点。我们知道，节点决定了实例在其所有区域中可用的服务和存储资源。在选择时，我们可以参考 GCP 提供的节点指南，如图 7-10 所示。

![../images/489070_1_En_7_Chapter/489070_1_En_7_Fig10_HTML.jpg](img/489070_1_En_7_Fig10_HTML.jpg)

图 7-10

节点指南

对于此示例，我们保留默认分配的一个节点。所有输入就绪后，创建实例页面如图 7-11 所示。

![../images/489070_1_En_7_Chapter/489070_1_En_7_Fig11_HTML.jpg](img/489070_1_En_7_Fig11_HTML.jpg)

图 7-11

已填写所有输入的创建实例页面

检查费用，并根据需要调整。点击创建，等待几秒钟，Google 会为我们配置实例。实例创建成功后，我们将重定向到实例详情页面，如图 7-12 所示。

![../images/489070_1_En_7_Chapter/489070_1_En_7_Fig12_HTML.jpg](img/489070_1_En_7_Fig12_HTML.jpg)

图 7-12

Spanner 实例详情页面

让我们花点时间熟悉一下页面上可用的选项。所有可能的实例操作都显示在顶部面板中。

编辑实例选项允许我们调整分配的节点。实际上，无需预先规划和预测所需资源，而是可以使用编辑选项随时更改节点。图 7-13 显示了编辑实例页面。

![../images/489070_1_En_7_Chapter/489070_1_En_7_Fig13_HTML.jpg](img/489070_1_En_7_Fig13_HTML.jpg)

图 7-13

编辑实例页面

此外，此选项还允许我们随时更改实例名称。在编辑实例选项旁边，我们有选项可以在实例内的数据库中导入/导出数据。

### 注意

虽然 Google 的高可用性声明可能保证您不会因硬件或数据库故障而丢失任何数据，但我们仍应具备备份能力，以防止人为错误（例如意外删除表）、破坏/间谍活动、应用程序缺陷等。因为高可用性保证不能替代完善的备份策略。Cloud Spanner 提供了导入/导出选项，允许我们将数据库备份为 Avro 格式。

点击导出，填写所需信息，例如目标 Google Cloud Storage 存储桶、要导出的数据库。数据库将以 Avro 格式备份到 Google Cloud Storage。图 7-14 显示了导出页面。

![../images/489070_1_En_7_Chapter/489070_1_En_7_Fig14_HTML.jpg](img/489070_1_En_7_Fig14_HTML.jpg)

图 7-14

导出数据页面

要恢复数据库，请使用导入选项，填写输入信息，例如要从中恢复数据的 Google Cloud Storage 文件夹、要恢复数据的数据库名称。图 7-15 显示了导入数据页面。

![../images/489070_1_En_7_Chapter/489070_1_En_7_Fig15_HTML.jpg](img/489070_1_En_7_Fig15_HTML.jpg)

图 7-15

导入数据页面

### 注意

实际的导出和导入是使用 Google Cloud DataFlow 完成的，我们将为此 DataFlow 操作付费。

要使导出选项生效，我们必须在实例中创建数据库。

导入选项将数据恢复到新数据库。

除了上述选项，我们还有创建数据库和删除实例本身的选项。此外，我们还有一个概览选项卡和一个监控选项卡。概览选项卡提供实例的摘要视图，而监控选项卡使我们能够监控实例的性能和使用情况，如图 7-16 所示。

![../images/489070_1_En_7_Chapter/489070_1_En_7_Fig16_HTML.jpg](img/489070_1_En_7_Fig16_HTML.jpg)

图 7-16

监控选项卡

如图所示，当前小时被选中，但它允许我们更改时间过滤器并查看最近 30 天的数据。

请随意探索实例详情页面以熟悉它。现在我们已经配置了 Spanner 实例，让我们开始使用它。我们将从访问实例并使用 Cloud Console 开始。让我们开始使用 Cloud Console。

## Cloud Console 入门

本演练将连接到 Spanner 实例 democloudspanner，创建数据库和表，将数据加载到创建的表中，并运行一些示例查询。

### 连接到 Spanner 实例

登录 Google Web 控制台后，与其他活动一样，首先确保选择了我们的 Spanner 项目 DemoSpanner。接下来，通过在存储部分下选择 Spanner 来导航到 Spanner 实例页面。这将带我们进入 Spanner 页面，该页面列出了项目中创建的 Spanner 实例。图 7-17 显示了实例页面。

![../images/489070_1_En_7_Chapter/489070_1_En_7_Fig17_HTML.jpg](img/489070_1_En_7_Fig17_HTML.jpg)

图 7-17

列出了 DemoCloudSpanner 的 Spanner 实例页面

点击实例以打开实例详情页面。



### 创建数据库

在实例详情页面，点击顶部面板中的“创建数据库”。这将跳转到“创建数据库”页面，如图 7-18 所示。

![../images/489070_1_En_7_Chapter/489070_1_En_7_Fig18_HTML.jpg](img/489070_1_En_7_Fig18_HTML.jpg)

图 7-18

在 Spanner 中创建数据库（第一步）

这是一个两步过程。第一步，我们为数据库命名。在本例中，我们将其命名为 `songs`。点击“继续”。图 7-19 展示了第二步。

![../images/489070_1_En_7_Chapter/489070_1_En_7_Fig19_HTML.jpg](img/489070_1_En_7_Fig19_HTML.jpg)

图 7-19

在 Spanner 中创建数据库（第二步）

第二步（也是可选步骤）会提示我们指定模式，即为数据库创建表和索引。现在，我们先创建一个空数据库，保持此步骤不变，然后点击“创建”。几秒钟后，数据库将创建完成，我们会重定向到数据库详情页面，如图 7-20 所示。

![../images/489070_1_En_7_Chapter/489070_1_En_7_Fig20_HTML.jpg](img/489070_1_En_7_Fig20_HTML.jpg)

图 7-20

数据库详情页面

此页面使我们能够创建模式并针对数据库执行其他操作。请随意浏览此页面以熟悉它。我们将在后续内容中探索其中的一些选项。由于数据库创建时未定义任何模式，我们可以看到在“表”部分下，目前不存在任何表。

### 创建模式

接下来，我们继续创建模式。在本例中，我们将模拟一个音乐应用，并创建两个表。第一个表 `Album` 存储专辑详情，包含歌手姓名、专辑发行日期等字段。第二个表存储专辑的评分详情。

让我们开始吧。在实例详情页面中，点击数据库名称，导航到“数据库详情页面”。图 7-21 显示了实例详情页面，在数据库部分下列出了 `song` 数据库。

![../images/489070_1_En_7_Chapter/489070_1_En_7_Fig21_HTML.jpg](img/489070_1_En_7_Fig21_HTML.jpg)

图 7-21

列出 Songs 数据库的实例详情页面

点击该数据库，我们将重定向到数据库详情页面，如上文图 7-20 所示。点击“表”部分下的“创建表”。我们将重定向到“创建表”表单，如图 7-22 所示。

![../images/489070_1_En_7_Chapter/489070_1_En_7_Fig22_HTML.jpg](img/489070_1_En_7_Fig22_HTML.jpg)

图 7-22

在 Songs 数据库中创建表

如我们所见，有两种指定模式的选项。第一种是使用 GUI，如图 7-22 所示。另一种选项是使用 DDL 命令。要启用另一种选项，我们只需切换“以文本形式编辑”开关。这将启用一个界面，如图 7-23 所示，允许我们输入 DDL 命令。

![../images/489070_1_En_7_Chapter/489070_1_En_7_Fig23_HTML.jpg](img/489070_1_En_7_Fig23_HTML.jpg)

图 7-23

使用 DDL 命令在 Songs 数据库中创建表

在本例中，我们将使用第一个选项——GUI 界面来定义我们的模式。再次切换“以文本形式编辑”选项，我们将回到 GUI 界面。

我们从第一个表开始。使用 GUI 创建表是一个三步过程。第一步提示我们指定名称，本例中我们将其命名为 `album`。点击“继续”。图 7-24 展示了第二步，它允许我们添加列详情。

![../images/489070_1_En_7_Chapter/489070_1_En_7_Fig24_HTML.jpg](img/489070_1_En_7_Fig24_HTML.jpg)

图 7-24

创建表（第二步）添加列

点击“添加列”。它会提示我们指定名称、数据类型以及该列是否可为空，如图 7-25 所示。

![../images/489070_1_En_7_Chapter/489070_1_En_7_Fig25_HTML.jpg](img/489070_1_En_7_Fig25_HTML.jpg)

图 7-25

添加新列

我们可以通过点击“类型”下拉菜单来查看支持的数据类型。图 7-26 列出了支持的数据类型。

![../images/489070_1_En_7_Chapter/489070_1_En_7_Fig26_HTML.jpg](img/489070_1_En_7_Fig26_HTML.jpg)

图 7-26

支持的数据类型

让我们创建第一个列 `albumId`。图 7-27 显示了为 `AlbumId` 填写的所有详情。

![../images/489070_1_En_7_Chapter/489070_1_En_7_Fig27_HTML.jpg](img/489070_1_En_7_Fig27_HTML.jpg)

图 7-27

为列 AlbumId 填写的详情

点击“完成”。图 7-28 显示了新添加的列。

![../images/489070_1_En_7_Chapter/489070_1_En_7_Fig28_HTML.jpg](img/489070_1_En_7_Fig28_HTML.jpg)

图 7-28

新列已添加

类似地，我们将使用“添加列”选项添加所有其他列。添加完所有列后，屏幕将如图 7-29 所示。

![../images/489070_1_En_7_Chapter/489070_1_En_7_Fig29_HTML.jpg](img/489070_1_En_7_Fig29_HTML.jpg)

图 7-29

Album 表的列



如有需要，我们可以随时点击列旁边的编辑选项来修改列详细信息。图 7-30 展示了列标题的编辑界面。

![../images/489070_1_En_7_Chapter/489070_1_En_7_Fig30_HTML.jpg](img/489070_1_En_7_Fig30_HTML.jpg)

图 7-30

编辑列

这不仅让我们能够编辑列详细信息，还可以在需要时通过点击蓝色栏中的删除图标来删除列。或者，我们也可以将鼠标悬停在列名上，选择删除图标来删除列。图 7-31 展示了将鼠标悬停在“年份”列上时显示的删除图标。

![../images/489070_1_En_7_Chapter/489070_1_En_7_Fig31_HTML.jpg](img/489070_1_En_7_Fig31_HTML.jpg)

图 7-31

鼠标悬停时删除

指定完列详细信息后，点击“继续”。这将带我们进入最后一步，如图 7-32 所示，用于设置主键。

![../images/489070_1_En_7_Chapter/489070_1_En_7_Fig32_HTML.jpg](img/489070_1_En_7_Fig32_HTML.jpg)

图 7-32

设置主键

默认选中“单列主键”，并且“列”下拉菜单中已选中表的第一列，如图 7-32 所示。要指定包含多列的主键，请在“键类型”下选择“复合”选项。图 7-33 展示了选中“复合列”选项的情况，默认已添加表的第一列作为其中一个键列。可以使用“添加列”选项来添加更多列。

![../images/489070_1_En_7_Chapter/489070_1_En_7_Fig33_HTML.jpg](img/489070_1_En_7_Fig33_HTML.jpg)

图 7-33

复合主键

图 7-34 展示了“添加列”选项，我们可以在其中选择列并指定排序方向。

![../images/489070_1_En_7_Chapter/489070_1_En_7_Fig34_HTML.jpg](img/489070_1_En_7_Fig34_HTML.jpg)

图 7-34

复合主键 – 添加列

已添加的列也可以进行编辑，我们可以完全移除该列，或者更改列详细信息及其排序方向，如图 7-35 所示。

![../images/489070_1_En_7_Chapter/489070_1_En_7_Fig35_HTML.jpg](img/489070_1_En_7_Fig35_HTML.jpg)

图 7-35

复合主键 – 编辑列

与列详细信息类似，我们也可以将鼠标悬停在列上直接删除列，如图 7-36 所示。

![../images/489070_1_En_7_Chapter/489070_1_En_7_Fig36_HTML.jpg](img/489070_1_En_7_Fig36_HTML.jpg)

图 7-36

复合主键 – 鼠标悬停删除

在本示例中，我们保留默认的“单列主键”类型选项，并在“列”下拉菜单中选择 AlbumId。图 7-37 展示了为 Album 表填写的所有详细信息。

![../images/489070_1_En_7_Chapter/489070_1_En_7_Fig37_HTML.jpg](img/489070_1_En_7_Fig37_HTML.jpg)

图 7-37

Album 表详细信息

此时，我们可以查看生成的 DDL。切换“以文本形式编辑”选项。图 7-38 展示了生成的 DDL。

![../images/489070_1_En_7_Chapter/489070_1_En_7_Fig38_HTML.jpg](img/489070_1_En_7_Fig38_HTML.jpg)

图 7-38

Albums 创建 DDL 语句

如果需要任何更改，我们可以直接在 DDL 文本中编辑，或者切换回 GUI 界面进行必要的修改。确认详细信息无误后，我们点击“创建”。几秒钟内表即创建完成，控制权将重定向到表详细信息页面，如图 7-39 所示。

![../images/489070_1_En_7_Chapter/489070_1_En_7_Fig39_HTML.jpg](img/489070_1_En_7_Fig39_HTML.jpg)

图 7-39

Album 表详细信息页面

这使我们能够对创建的表执行操作，例如创建二级索引、执行查询、编辑模式、插入数据等。请随意探索可用的选项。目前，我们保持该表不变，继续创建下一个表 Rating。

导航回歌曲数据库详细信息页面，再次点击“创建表”。这次，除了其他选项外，我们还有一个*交错到另一个表中*的选项。图 7-40 展示了带有交错选项的创建表表单。

![../images/489070_1_En_7_Chapter/489070_1_En_7_Fig40_HTML.jpg](img/489070_1_En_7_Fig40_HTML.jpg)

图 7-40

使用交错选项创建表

由于 Rating 表存储的是对 Album 表中存在的专辑的评分，这两个表很可能会被一起查询，因此我们在此选择交错选项。

让我们创建表。首先为表命名，此处我们将其命名为 *rating*。选择*交错到另一个表中*选项。一旦我们选择该选项，系统将提示我们选择此表要交错到的目标表。Album 作为默认选项被选中，因为它是唯一已创建的表。我们保留此选择。接下来，我们选择“删除父-子行”选项，因为我们的需求是当删除一个专辑时，同时删除关联的评分。输入所有信息后，屏幕将如图 7-41 所示。

![../images/489070_1_En_7_Chapter/489070_1_En_7_Fig41_HTML.jpg](img/489070_1_En_7_Fig41_HTML.jpg)

图 7-41

创建表 Rating 步骤 1

点击*继续*以添加列详细信息。由于表是交错的，父表的主键列会被继承并作为子表（rating）列列表的一部分添加，如图 7-42 所示。正如我们所见，此列不可编辑，这意味着父表的主键列不能被移除或更改。

![../images/489070_1_En_7_Chapter/489070_1_En_7_Fig42_HTML.jpg](img/489070_1_En_7_Fig42_HTML.jpg)

图 7-42

交错表 – 父表的主键列

与我们之前为 *albums* 表所做的操作类似，点击*添加列*来添加所有相关列。图 7-43 展示了为 *rating* 表添加的所有列。

![../images/489070_1_En_7_Chapter/489070_1_En_7_Fig43_HTML.jpg](img/489070_1_En_7_Fig43_HTML.jpg)

图 7-43

Rating 列详细信息

接下来点击*继续*以指定主键。由于是交错表，父表的主键会被继承并添加到主键列列表中，如图 7-44 所示。键类型设置为*复合*且不可编辑，因为该键将是父表和子表的组合，并且始终包含多个列。

![../images/489070_1_En_7_Chapter/489070_1_En_7_Fig44_HTML.jpg](img/489070_1_En_7_Fig44_HTML.jpg)

图 7-44

Rating 主键 – 继承的父表键

点击*添加列*以添加将成为主键一部分的子表列。在此处，我们选择 *RatingId* 并保留默认排序，即升序。图 7-45 展示了键的列选择。

![../images/489070_1_En_7_Chapter/489070_1_En_7_Fig45_HTML.jpg](img/489070_1_En_7_Fig45_HTML.jpg)

图 7-45

Rating 复合主键

点击*完成*。所有输入就绪后，表单如图 7-46 所示。

![../images/489070_1_En_7_Chapter/489070_1_En_7_Fig46_HTML.jpg](img/489070_1_En_7_Fig46_HTML.jpg)

图 7-46

Rating 表详细信息



点击 *以文本形式编辑*，查看使用 Cloud Spanner 数据定义语言生成的等效命令。图 7-47 展示了生成的 DDL 语句。

![../images/489070_1_En_7_Chapter/489070_1_En_7_Fig47_HTML.jpg](img/489070_1_En_7_Fig47_HTML.jpg)

图 7-47

评分表 DDL 语句

点击 *创建*。几秒钟后，表将被创建，与之前一样，我们将被重定向到其表详情页面，如图 7-48 所示。

![../images/489070_1_En_7_Chapter/489070_1_En_7_Fig48_HTML.jpg](img/489070_1_En_7_Fig48_HTML.jpg)

图 7-48

评分表详情页面

左侧面板显示数据库层级结构，如图 7-49 所示。其中列出了在此实例上创建的数据库以及每个数据库下的表详情。

![../images/489070_1_En_7_Chapter/489070_1_En_7_Fig49_HTML.jpg](img/489070_1_En_7_Fig49_HTML.jpg)

图 7-49

左侧面板列出数据库及其表

完成上述步骤后，我们创建了一个实例，其中包含数据库 *Songs*，该数据库包含两个表：*Album* 和 *Ratings*。

### 读取和写入数据

现在表已就绪，让我们向其中加载一些示例数据。导航到数据库详情页面，点击顶部面板或左侧面板中的 *查询*，如图 7-50 高亮所示。

![../images/489070_1_En_7_Chapter/489070_1_En_7_Fig50_HTML.jpg](img/489070_1_En_7_Fig50_HTML.jpg)

图 7-50

数据库详情页面中的查询选项

这将打开查询控制台，如图 7-51 所示。

![../images/489070_1_En_7_Chapter/489070_1_En_7_Fig51_HTML.jpg](img/489070_1_En_7_Fig51_HTML.jpg)

图 7-51

查询控制台

首先，我们使用下面的 *insert* 命令将数据加载到 *album* 表中。

```
insert into album(albumid,title,year,singer)
values
('a1','something to remember',1981,'four tops'),
('a2','just cant get enough',1981,'Depeche mode'),
('a3','foolish beat',1987,'Debbie gibson'),
('a4','moments in love',1984,'ArtofNoise'),
('a5','HeadToToe',1987,'Lisa'),
('a6','eternal flame',1988,'The Bangles'),
('a7','money for nothing',1985,'dire Straits')
```

将命令粘贴到文本区域后，点击 *运行查询*。几秒钟后，数据将被插入到表中，如图 7-52 所示。

![../images/489070_1_En_7_Chapter/489070_1_En_7_Fig52_HTML.jpg](img/489070_1_En_7_Fig52_HTML.jpg)

图 7-52

在专辑表中插入的行

为了验证，点击左侧面板中的 *Album* 表，然后在表详情页面点击 *数据选项卡*。我们将能够看到插入的数据，如图 7-53 所示。

![../images/489070_1_En_7_Chapter/489070_1_En_7_Fig53_HTML.jpg](img/489070_1_En_7_Fig53_HTML.jpg)

图 7-53

专辑表数据选项卡

除了使用上述方法，我们还可以使用 *数据选项卡* 中的 *插入* 按钮在表中插入行。接下来，我们使用下面的 *insert* 命令将数据插入到 *rating* 表中。

```
insert into rating(albumid,ratingid,user,ratinggivenon,rating)
values
('a1',1,'demo1','2019-01-01',4.5),
('a1',2,'demo2','2019-02-11',4.0),
('a7',3,'demo3','2019-01-21',3.5),
('a1',4,'demo4','2019-06-01',1.5),
('a4',5,'demo5','2019-05-19',2.5),
('a5',6,'demo1','2019-01-03',4.0),
('a3',7,'demo4','2019-01-05',4.5),
('a2',8,'demo6','2019-01-08',3.5),
('a1',9,'demo7','2019-01-10',3.0),
('a6',10,'demo1','2019-04-13',4.5),
('a7',11,'demo1','2019-01-21',4.0),
('a1',12,'demo8','2018-12-31',2.5),
('a3',13,'demo0','2019-02-14',1.5),
('a2',14,'demo11','2019-01-12',4.5),
('a5',15,'demo1','2019-09-18',4.0),
('a4',16,'demo15','2019-01-01',3.0),
('a1',17,'demo19','2019-01-05',2.0),
('a2',18,'demo1','2019-08-10',1.0),
('a3',19,'demo9','2019-10-12',4.5),
('a4',20,'demo18','2019-06-30',4.0),
('a5',21,'demo19','2019-01-02',4.0),
('a6',22,'demo12','2019-01-05',3.5),
('a7',23,'demo14','2019-06-08',2.0)
```

点击 *运行查询* 将数据插入表中。图 7-54 显示了插入表中的记录。

![../images/489070_1_En_7_Chapter/489070_1_En_7_Fig54_HTML.jpg](img/489070_1_En_7_Fig54_HTML.jpg)

图 7-54

在评分表中插入的行

与 *Album* 类似，点击 *rating* 表，并在表详情页面选择 *数据选项卡*，以验证数据是否已插入，如图 7-55 所示。

![../images/489070_1_En_7_Chapter/489070_1_En_7_Fig55_HTML.jpg](img/489070_1_En_7_Fig55_HTML.jpg)

图 7-55

评分表数据选项卡

数据就绪后，现在让我们开始查询这些表。通过点击左侧面板中数据库下方的 *查询* 导航到查询控制台。这将打开查询控制台。

让我们从一个非常简单的查询开始，我们希望查看按专辑划分的评分详情。执行以下查询。

```
SELECT *
FROM Album A, Rating R
WHERE A.AlbumId = R.AlbumId
```



此查询将按专辑显示迄今为止提供的所有评分，如图 7-56 所示。

![../images/489070_1_En_7_Chapter/489070_1_En_7_Fig56_HTML.jpg](img/489070_1_En_7_Fig56_HTML.jpg)

图 7-56

按专辑统计的评分

现在，假设我们想从已加载的数据中回答以下问题。

*   每年发行了多少张专辑？

*   请给出发行数量最多的两个年份。

*   每张专辑有多少用户进行了评分？

*   显示评分高于某个数值（例如大于 2）的专辑。

*   按收到的平均评分降序显示专辑，并且将评分最高的专辑排在首位。

*   显示平均评分大于或等于 4 的专辑。

*   显示特定歌手（例如 Lisa）的平均评分。

让我们开始使用 SQL 查询来逐一解答这些问题。

**查询 1：每年发行了多少张专辑？**

```
select year, count(*) albumsreleased
from album
group by year;
```

输出结果如图 7-57 所示。

![../images/489070_1_En_7_Chapter/489070_1_En_7_Fig57_HTML.jpg](img/489070_1_En_7_Fig57_HTML.jpg)

图 7-57

每年发行的专辑数量

**查询 2：请给出发行数量最多的两个年份？**

为了回答这个问题，我们将在上述查询中添加排序和限制子句。需要在控制台中执行的查询如下：

```
select year, count(*) albumsreleased
from album
group by year
order by 2 desc limit 2;
```

输出结果是发行数量最多的两个年份，如图 7-58 所示。

![../images/489070_1_En_7_Chapter/489070_1_En_7_Fig58_HTML.jpg](img/489070_1_En_7_Fig58_HTML.jpg)

图 7-58

发行数量最多的两个年份

**查询 3：每张专辑有多少用户进行了评分？**

```
select a.title, count(r.user) RatingsRecieved
from album a inner join rating r
on a.albumid=r.albumid
group by a.title
```

输出结果如下方图 7-59 所示。

![../images/489070_1_En_7_Chapter/489070_1_En_7_Fig59_HTML.jpg](img/489070_1_En_7_Fig59_HTML.jpg)

图 7-59

按专辑统计的投票数

**查询 4：显示评分高于 2 的专辑。**

此查询是上述查询的扩展，我们通过投票数过滤数据，并排除投票数小于 2 的专辑。需要执行的查询如下：

```
select a.title, count(r.user) RatingsRecieved
from album a inner join rating r
on a.albumid=r.albumid
group by a.title
having count(r.user)>2
```

输出结果如图 7-60 所示。

![../images/489070_1_En_7_Chapter/489070_1_En_7_Fig60_HTML.jpg](img/489070_1_En_7_Fig60_HTML.jpg)

图 7-60

投票数大于 2 的专辑

我们可以看到，专辑 `eternal flame` 没有显示在输出中，因为它是唯一一张评分数为 2 的专辑。

**查询 5：按收到的平均评分降序（从高到低）显示专辑列表**

```
select a.title, avg(r.rating) avgrating
from album a inner join rating r
on a.albumid=r.albumid
group by a.title
order by 2 desc
```

输出结果如图 7-61 所示。

![../images/489070_1_En_7_Chapter/489070_1_En_7_Fig61_HTML.jpg](img/489070_1_En_7_Fig61_HTML.jpg)

图 7-61

按专辑统计的平均评分

**查询 6：显示平均评分大于或等于 4 的专辑**

```
select a.title, avg(r.rating) avgrating
from album a inner join rating r
on a.albumid=r.albumid
group by a.title
having avg(r.rating)>=4
```

输出结果如下方图 7-62 所示。

![../images/489070_1_En_7_Chapter/489070_1_En_7_Fig62_HTML.jpg](img/489070_1_En_7_Fig62_HTML.jpg)

图 7-62

平均评分大于或等于 4 的专辑

**查询 7：显示特定歌手（例如 Lisa）的平均评分**

最后一个查询是显示给定歌手/艺人的所有专辑的平均评分。这里涉及的艺人是 Lisa。为了回答这个问题，我们执行以下查询：

```
select avg(r.rating) avgrating
from album a inner join rating r
on a.albumid=r.albumid
where a.singer='Lisa'
```

输出结果如下方图 7-63 所示。

![../images/489070_1_En_7_Chapter/489070_1_En_7_Fig63_HTML.jpg](img/489070_1_En_7_Fig63_HTML.jpg)

图 7-63

Lisa 的平均评分

现在我们已经熟悉了如何使用 Cloud Console 操作 Spanner，接下来让我们开始使用 Spanner 进行编程。

## Python 程序 – Feast Out

Feast Out 程序是我们用 Python 编写的程序，在第 3 章中我们使用 CloudSQL 作为数据库开发了它。该程序维护已注册餐厅的列表，并在用户访问时捕获反馈以及用户详细信息。现在让我们使用 Spanner 作为数据库重新开发这个程序。重申一下，该程序允许用户执行以下操作：

*   注册一家新餐厅

*   捕获用户对到访餐厅的反馈

*   捕获用户详细信息

*   更新用户详细信息

*   注销一家现有餐厅

*   找出评分最高的餐厅

*   根据指定参数（例如食物质量）找出排名前 2 的餐厅

*   找出生日在指定日期一周内的用户

*   找出其任何特殊纪念日在指定月份内的用户

在开始编程之前，我们首先要做的是在 Spanner 中创建数据库。为此，我们将使用之前创建的 `DemoSpanner` 项目和 `democloudspanner` 实例。



### 数据库模式

与之前类似，我们先创建一个名为 *eatout* 的空数据库。图 7-64 展示了 *eatout* 数据库的创建表单。

![../images/489070_1_En_7_Chapter/489070_1_En_7_Fig64_HTML.jpg](img/489070_1_En_7_Fig64_HTML.jpg)

图 7-64

创建数据库 eatout

数据库创建完成后，我们接着创建数据表。与之前一样，打开创建数据表表单，但这次我们不使用图形用户界面选项，而是使用 DDL 命令。如我们所知，要输入 DDL 语句，需切换 *Edit as Text* 选项。

用于创建 *restaurant* 表的 Spanner DDL 如下所示。

```
CREATE TABLE restaurant (
id STRING(10) NOT NULL,
name STRING(50) NOT NULL,
cuisine STRING(50) NOT NULL,
region STRING(50) NOT NULL,
location STRING(50) NOT NULL,
) PRIMARY KEY (id)
```

图 7-65 展示了粘贴了 *restaurant* 表 DDL 命令的创建数据表表单。

![../images/489070_1_En_7_Chapter/489070_1_En_7_Fig65_HTML.jpg](img/489070_1_En_7_Fig65_HTML.jpg)

图 7-65

创建 restaurant 表

用于创建 *userdetails* 表的 DDL 如下所示。

```
CREATE TABLE userdetails (
id STRING(10) NOT NULL,
name STRING(50) NOT NULL,
phonenumber STRING(50) NOT NULL,
emailid STRING(50),
birthday DATE,
spousebirthday DATE,
anniversary DATE,
) PRIMARY KEY (id);
CREATE UNIQUE INDEX phoneindex ON userdetails (phonenumber);
```

图 7-66 展示了粘贴了 *userdetails* 表 DDL 命令的创建数据表表单。

![../images/489070_1_En_7_Chapter/489070_1_En_7_Fig66_HTML.jpg](img/489070_1_En_7_Fig66_HTML.jpg)

图 7-66

创建 UserDetails 表

最后，以下是用于创建 *userfeedback* 表的 DDL。

```
CREATE TABLE userfeedback (
id STRING(10) NOT NULL,
userid STRING(10) NOT NULL,
visitdate DATE NOT NULL,
foodquality INT64 NOT NULL,
servicequality INT64 NOT NULL,
ambience INT64 NOT NULL,
livemusic INT64 NOT NULL,
valueformoney INT64 NOT NULL,
cleanliness INT64 NOT NULL,
foodvariety INT64 NOT NULL,
feedbackid STRING(10) NOT NULL,
) PRIMARY KEY (id, feedbackid), INTERLEAVE IN PARENT restaurant ON DELETE CASCADE
```

图 7-67 展示了粘贴了 *userfeedback* 表 DDL 命令的创建数据表表单。

![../images/489070_1_En_7_Chapter/489070_1_En_7_Fig67_HTML.jpg](img/489070_1_En_7_Fig67_HTML.jpg)

图 7-67

创建 userfeedback 表

左侧面板中显示的数据库和模式如图 7-68 所示。

![../images/489070_1_En_7_Chapter/489070_1_En_7_Fig68_HTML.jpg](img/489070_1_En_7_Fig68_HTML.jpg)

图 7-68

eatout 模式

现在模式已就绪，我们将开始进行环境准备工作。我们首先配置虚拟机实例，后续将在此实例上执行 Python 程序。

### 配置计算实例

配置步骤与我们在 CloudSQL 中执行的步骤类似，唯一的区别在于它是在 DemoSpanner 项目中配置的。重申一下步骤：

*   导航至 Cloud Console 左侧导航菜单
*   在计算部分下方选择虚拟机实例选项
*   点击创建实例。
*   在后续屏幕上，选择新建虚拟机实例。提供名称，此处我们将其命名为 feastingspanner。将启动磁盘更改为 Ubuntu 18.04 LTS Minimal。其余配置保持不变。输入所有信息后，表单如图 7-69 所示。

    ![../images/489070_1_En_7_Chapter/489070_1_En_7_Fig69_HTML.jpg](img/489070_1_En_7_Fig69_HTML.jpg)

    图 7-69

    创建虚拟机 feastingspanner

*   点击创建以配置虚拟机。虚拟机配置完成后，它将列在虚拟机实例页面中，如图 7-70 所示。

    ![../images/489070_1_En_7_Chapter/489070_1_En_7_Fig70_HTML.jpg](img/489070_1_En_7_Fig70_HTML.jpg)

    图 7-70

    虚拟机实例列表

### 设置 Python 开发环境

现在虚拟机已配置完成，与我们在 CloudSQL 中一样，我们来设置开发环境。重申一下步骤：

*   导航至虚拟机实例页面。打开我们 feastingspanner 实例旁边的 SSH 下拉菜单。选择在浏览器窗口中打开。这将建立与系统的连接并显示命令提示符。
*   使用以下命令安装软件包和库。在出现提示时，输入 Y（表示是）并按 Enter 键确认。

    ```
    architectbigdata@feastingspanner:~$ sudo apt-get update
    architectbigdata@feastingspanner:~$ sudo apt-get install python3-pip
    architectbigdata@feastingspanner:~$ pip3 install google-cloud-spanner==1.7.1
    architectbigdata@feastingspanner:~$ mkdir spannercode
    ```

开发环境准备就绪后，接下来我们在虚拟机上配置 Cloud SDK。



### 安装并配置 Cloud SDK

在命令行中执行以下命令来安装 Cloud SDK。正如我们所知，Cloud SDK 包含了我们将在命令行中用于操作 GCP 产品和服务的工具。

```
architectbigdata@feastingspanner:~$ echo "deb [signed-by=/usr/share/keyrings/cloud.google.gpg] https://packages.cloud.google.com/apt cloud-sdk main" | sudo tee -a /etc/apt/sources.list.d/google-cloud-sdk.list
architectbigdata@feastingspanner:~$ curl https://packages.cloud.google.com/apt/doc/apt-key.gpg | sudo apt-key --keyring /usr/share/keyrings/cloud.google.gpg add -
architectbigdata@feastingspanner:~$ sudo apt-get update && sudo apt-get install google-cloud-sdk
architectbigdata@feastingspanner:~$ sudo apt-get install google-cloud-sdk-app-engine-python
architectbigdata@feastingspanner:~$ sudo apt-get install google-cloud-sdk-app-engine-python-extras
```

当系统提示时，输入 Y（表示是）并按回车键确认。安装好 Cloud SDK 后，我们来运行配置 gcloud 的命令。输入命令：

```
architectbigdata@feastingspanner:~$ gcloud init
```

这会提供一些配置选项。它从网络诊断开始。网络诊断检查完成后，会提示选择 Google 账户，如下所示。

```
architectbigdata@feastingspanner:~$ gcloud init
欢迎！此命令将引导您完成 gcloud 的配置。
您的当前配置已设置为：[default]
下次您可以使用以下标志跳过诊断：
gcloud init --skip-diagnostics
网络诊断会检测并修复本地网络连接问题。
正在检查网络连接...完成。
可达性检查通过。
网络诊断通过（1/1 检查通过）。
请选择您要用于执行此配置操作的账户：
[1] 426492330137-compute@developer.gserviceaccount.com
[2] 使用新账户登录
请输入您的数字选择： 2
```

我们选择 ***使用新账户登录***。当系统提示时，输入 Y 并按回车键。它会生成一个链接，供我们获取验证码，这需要在下一步中输入。与 CloudSQL 类似，点击链接，从那里获取验证码，并将其粘贴到 *输入验证码* 提示符处。验证完成后，它会确认您的登录信息，如下所示，并提示我们选择要使用的云项目。

```
您正在 Google Compute Engine 虚拟机上运行。
建议您使用服务账户进行身份验证。
如有必要，您可以运行：
$ gcloud config set account `ACCOUNT`
来切换账户。
您的凭据可能对有权访问此虚拟机的其他人可见。
您确定要使用个人账户进行身份验证吗？
是否要继续 (Y/n)？ Y
请在浏览器中访问以下链接：
https://accounts.google.com/o/oauth2/auth?code_challenge=uQ4WLgakxQhwxuAvkCKIdukreruoKhYJiAror8LMpP8&prompt=select_account&code_challenge_method=S256&access_type=offline&redirect_uri=urn%3Aietf%3Awg%3Aoauth%3A2.0%3Aoob&response_type=code&client_id=32555940559.apps.googleusercontent.com&scope=https%3A%2F%2Fwww.googleapis.com%2Fauth%2Fuserinfo.email+https%3A%2F%2Fwww.googleapis.com%2Fauth%2Fcloud-platform+https%3A%2F%2Fwww.googleapis.com%2Fauth%2Fappengine.admin+https%3A%2F%2Fwww.googleapis.com%2Fauth%2Fcompute+https%3A%2F%2Fwww.googleapis.com%2Fauth%2Faccounts.reauth
输入验证码： 4/qwECVPrVzz7A1ffR9eXHKdFslzSMJDlUxj_qwGGpmEJDRzkOshZKqzg
要参与一项快速匿名调查，请运行：
$ gcloud alpha survey
您已登录为：[architectbigdata@gmail.com]。
请选择要使用的云项目：
[1] demospanner-251710
[2] demotsdb
[3] mysql-ha-project
[4] 创建新项目
请输入数字选择或文本值（必须与列表项完全匹配）： 1
```

我们选择我们的 Spanner 项目 *demospanner-251710*。这会设置我们的项目，并提示配置默认的计算区域和可用区，输入 N，我们就完成了 Cloud SDK 的配置，如下所示：

```
您的当前项目已设置为：[demospanner-251710]。
您是否要配置默认的计算区域和可用区？ (Y/n)？ n
已在 [/home/architectbigdata/.boto] 创建了默认的 .boto 配置文件。有关配置 Google Cloud Storage 的更多信息，请参阅此文件和
[https://cloud.google.com/storage/docs/gsutil/commands/config]。
您的 Google Cloud SDK 已配置完毕，可以开始使用！
* 需要身份验证的命令将默认使用 architectbigdata@gmail.com
* 命令将默认引用项目 `demospanner-251710`
运行 `gcloud help config` 了解如何更改单个设置
此 gcloud 配置称为 [default]。如果您使用多个账户和/或项目，则可以创建其他配置。
运行 `gcloud topic configurations` 了解更多信息。
接下来可以尝试的一些操作：
* 运行 `gcloud --help` 查看您可以与之交互的云平台服务。并运行 `gcloud help COMMAND` 获取任何 gcloud 命令的帮助。
* 运行 `gcloud topic --help` 了解 SDK 的高级功能，如参数文件和输出格式
```

现在我们已经配置好了 Cloud SDK，接下来生成应用程序默认凭据。输入命令：

```
architectbigdata@feastingspanner:~$ gcloud auth application-default login
```

在出现提示的任何地方，输入 Y（是）并按回车键。这将生成一个链接供我们获取验证码，像上一步那样访问该 URL，在提示符处输入验证码，这样就完成了。凭据将保存到一个文件中，如下所示。

```
architectbigdata@feastingspanner:~$ gcloud auth application-default login
您正在 Google Compute Engine 虚拟机上运行。
与此虚拟机关联的服务凭据
将自动被应用程序默认凭据使用，
因此无需使用此命令。
如果您仍要继续，您的用户凭据可能对有权访问此虚拟机的其他人可见。
您确定要使用个人账户进行身份验证吗？
是否要继续 (Y/n)？ Y
请在浏览器中访问以下链接：
https://accounts.google.com/o/oauth2/auth?code_challenge=Eo-8KWxS7INxhpRdktwJS2Ic2HMA8KXEXB_8a2pe21c&prompt=select_account&code_challenge_method=S256&access_type=offline&redirect_uri=urn%3Aietf%3Awg%3Aoauth%3A2.0%3Aoob&response_type=code&client_id=764086051850-6qr4p6gpi6hn506pt8ejuq83di341hur.apps.googleusercontent.com&scope=https%3A%2F%2Fwww.googleapis.com%2Fauth%2Fuserinfo.email+https%3A%2F%2Fwww.googleapis.com%2Fauth%2Fcloud-platform+https%3A%2F%2Fwww.googleapis.com%2Fauth%2Faccounts.reauth
输入验证码： 4/qwGt9I5qyVE7Rx5girQSl1bS_Jj1--hmfjeCRhzJWX9649qAG0fsZjU
凭据已保存到文件：[/home/architectbigdata/.config/gcloud/application_default_credentials.json]
这些凭据将被任何请求应用程序默认凭据的库使用。
要为其他用途生成访问令牌，请运行：
gcloud auth application-default print-access-token
```

配置好 SDK 后，接下来我们开始编写 Python 代码。为此，我们假设您熟悉 Python 编程。



### Python 程序

首先，我们将导入以下库

```
import json
import random as r
from google.cloud import spanner
```

接下来，我们通过以下代码行与 Spanner 数据库建立连接。

```
spanner_client = spanner.Client()
instance = spanner_client.instance("democloudspanner")
database = instance.database("eatout")
```

随后，我们列出用户可操作的所有选项。针对每个选项，我们创建一个方法。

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
break
```

完成上述设置后，主函数如下所示。

```
if __name__ == "__main__":
try:
