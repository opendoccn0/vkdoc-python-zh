# database_id = input("Enter the Database Id of Spanner Instacne:  ")
spanner_client = spanner.Client()
instance = spanner_client.instance("democloudspanner")
database = instance.database("eatout")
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
except Exception as e:
print(e)
```

接下来，我们将查看各个方法。先从注册餐厅方法开始。该方法读取一个文件输入，并将数据加载到餐厅表中。

```
def register_restaurant():
try:
f_name = input("Enter File name to upload Restaurant Data      ")
with open(f_name, 'r') as json_file:
line = json_file.readline()
count = 1
while line:
input_json1 = json.loads(line)
uid = generate_uuid()
r_rname = str(input_json1["name"])
r_cuisine = str(input_json1["cuisine"])
r_region = str(input_json1["region"])
r_location = str(input_json1["location"])
def insert_restaurant(transaction):
row_ct = transaction.execute_update("""INSERT Restaurant (Id,Name,Cuisine,Region,Location) VALUES ("%s", "%s", "%s", "%s", "%s") """ % (
uid, r_rname, r_cuisine, r_region, r_location))
database.run_in_transaction(insert_restaurant)
print("Record No - " + str(count) + "  Insertion Successful for Restaurant name -- " + r_rname)
count = count + 1
line = json_file.readline()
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

在创建新用户和输入反馈数据时，我们也将使用相同的函数来生成 UserId 和 FeedbackId，稍后我们会看到这一点。

接下来，我们查看加载用户反馈数据的方法。正如我们在 CloudSQL 中看到的，电话号码是唯一的，用于检查用户是否存在。如果用户存在，则更新数据，否则创建一个新用户。使用创建的 UserId，将反馈数据加载到用户反馈表中。



```
def user_input():
try:
f_name = input("请输入要上传用户详情和反馈数据的文件名      ")
with open(f_name, 'r') as json_file:
line = json_file.readline()
count = 1
while line:
input_user = json.loads(line)
pno = str(input_user["pno"])
def read_then_write(transaction):
results = transaction.execute_sql("""SELECT Id FROM UserDetails WHERE phonenumber='%s'""" % (pno))
ud_id = False
for result in results:
ud_id = result[0]
if ud_id:
user_update(input_user,transaction)
user_feedback(input_user, ud_id,transaction=transaction)
else:
ud_id = generate_uuid()
fb_id = generate_uuid()
user_details(input_user, ud_id,transaction=transaction)
user_feedback(input_user, ud_id,fb_id,transaction=transaction)
database.run_in_transaction(read_then_write)
print(str(count) + " 条记录已成功插入/更新")
count = count + 1
line = json_file.readline()
except Exception as e:
print(e)
def user_update(input_json,transaction):
try:
pno = str(input_json["pno"])
us_name = str(input_json["name"])
us_eid = str(input_json["emailid"])
us_selfdob = str(input_json["selfdob"])
us_spdob = str(input_json["spousedob"])
us_ma = str(input_json["anniversary"])
row_ct = transaction.execute_update("""UPDATE UserDetails SET Name = '%s' , Emailid='%s', birthday='%s', SpouseBirthday='%s', Anniversary='%s' where phonenumber='%s'""" % (
us_name, us_eid, us_selfdob, us_spdob, us_ma, pno,))
print("用户记录更新成功 ")
except Exception as e:
print(e)
def user_details(input_json=None, ud_id=None,transaction=None):
try:
user_id = ud_id
ud_rname = str(input_json["name"])
ud_pn = str(input_json["pno"])
ud_eid = str(input_json["emailid"])
ud_selfdob = str(input_json["selfdob"])
ud_spdob = str(input_json["spousedob"])
ud_ma = str(input_json["anniversary"])
row_ct = transaction.execute_update("""INSERT UserDetails (Id,Name,phonenumber,Emailid,birthday,Spousebirthday,Anniversary) VALUES ("%s", "%s", "%s", "%s", "%s","%s","%s")""" % (
user_id, ud_rname, ud_pn, ud_eid, ud_selfdob, ud_spdob, ud_ma))
print("用户详情记录插入成功")
except Exception as e:
print(e)
def user_feedback(input_json=None, us_id=None,fb_id=None,transaction=None):
try:
fb_dov = str(input_json["dateofvisit"])
fb_resid = str(input_json["restid"])
fb_fq = int(input_json["foodquality"])
fb_sq = int(input_json["servicequality"])
fb_amb = int(input_json["ambience"])
fb_music = int(input_json["music"])
fb_vfm = int(input_json["valueformoney"])
fb_clean = int(input_json["cleanliness"])
fb_fv = int(input_json["foodvariety"])
row_ct = transaction.execute_update("""INSERT userfeedback (feedbackid,UserId,VisitDate, id,FoodQuality,ServiceQuality,Ambience,LiveMusic,ValueForMoney,Cleanliness,FoodVariety) VALUES
("%s","%s", "%s", "%s", %s, %s,%s,%s,%s,%s,%s)""" % (fb_id,us_id, fb_dov, fb_resid, fb_fq, fb_sq, fb_amb, fb_music, fb_vfm, fb_clean, fb_fv))
print("反馈记录插入成功")
except Exception as e:
print(e)
```

下一个方法用于删除餐厅；与其他选项类似，我们读取一个包含待删除餐厅 ID 的文件。

```
def delete_restaurant():
try:
f_name = input("请输入要删除餐厅数据的文件名      ")
with open(f_name, 'r') as json_file:
line = json_file.readline()
while line:
input_json1 = json.loads(line)
restid = str(input_json1["id"])
data = (restid,)
def delete_restaurant(transaction):
row_ct = transaction.execute_update("""DELETE Restaurant WHERE Id = '%s'"""%(data))
database.run_in_transaction(delete_restaurant)
print(" 餐厅已成功删除")
line = json_file.readline()
except Exception as e:
print(e)
```

现在我们来查看查询方法。第一个查询用于获取评分最高的餐厅，如下所示。

```
def query_1():
try:
def query1(transaction):
results = transaction.execute_sql("select r1.name from (select id, avg(((foodquality+servicequality+ambience+livemusic+valueformoney+cleanliness+foodvariety)*1.0)/7) avgratingacrossall from userfeedback group by id order by 1 desc limit 1)tbla, Restaurant r1 where tbla.id=r1.id")
for result in results:
print(result,"\n")
database.run_in_transaction(query1)
except Exception as e:
print(e)
```

第二个方法如下所示，能够根据食物质量和服务质量来获取餐厅。此输入选择将由用户提供。

```
def query_2():
try:
print("请输入用于比较餐厅的参数  :")
parameter = input()
if parameter == 'foodquality':
def query2(transaction):
results = transaction.execute_sql(
"select r1.name from (select id, avg(foodquality) avgratingselected from userfeedback group by id order by 1 desc limit 2)tbla, Restaurant r1 where tbla.id=r1.id")
for result in results:
print(result, "\n")
database.run_in_transaction(query2)
if parameter == 'servicequality':
def query2(transaction):
results = transaction.execute_sql(
"select r1.name from (select Id, avg(servicequality) avgratingselected from userfeedback group by id order by 1 desc limit 2)tbla, Restaurant r1 where tbla.id=r1.Id")
for result in results:
print(result, "\n")
database.run_in_transaction(query2)
except Exception as e:
print(e)
```

第三个和第四个查询是从餐厅角度出发的，其中第三个查询能够找出未来 7 天内过生日的用户。

```
def query_3():
try:
print("请输入要检查生日的日期 :")
date_input = input()
def query3(transaction):
results = transaction.execute_sql(
"""select Name, phonenumber, Emailid from UserDetails where EXTRACT(MONTH FROM birthday) =EXTRACT(MONTH FROM DATE '%s') and EXTRACT(DAY FROM birthday) between EXTRACT(DAY FROM DATE '%s') and EXTRACT(DAY FROM DATE '%s')+7""" % (
date_input, date_input, date_input))
for result in results:
print(result, "\n")
database.run_in_transaction(query3)
except Exception as e:
print(e)
```

而第四个查询则返回在指定日期所在月份有任何纪念日（如生日、结婚纪念日）的用户。

```
def query_4():
try:
print("请输入要检查纪念日的日期 :")
date_input = input()
def query4(transaction):
results = transaction.execute_sql(
"""select Name, PhoneNumber, emailId from UserDetails where EXTRACT(MONTH FROM birthday) =EXTRACT(MONTH FROM DATE '%s') or EXTRACT(MONTH FROM SpouseBirthday) =EXTRACT(MONTH FROM DATE '%s') and EXTRACT(MONTH FROM Anniversary) =EXTRACT(MONTH FROM DATE '%s')""" % (
date_input, date_input, date_input))
for result in results:
print(result, "\n")
database.run_in_transaction(query4)
except Exception as e:
print(e)
```

为简单起见，列名、数据库名称和凭据都是硬编码的。综合以上所有内容，完整代码可在 [`https://github.com/architectbigdata/cloudspanner`](https://github.com/architectbigdata/cloudspanner) 下载。

现在代码已经就绪，让我们执行并验证。

### 运行与验证

在执行之前，我们先连接到数据库并检查所有表。导航到 eatout 数据库下的查询工具，并逐一执行以下查询。

```
select count(*) from restaurant;
select count(*) from userdetails;
select count(*) from userfeedback;
```

数据库显示我们的表是空的，如下图所示。图 7-71 显示了 *restaurant* 表。

![../images/489070_1_En_7_Chapter/489070_1_En_7_Fig71_HTML.jpg](img/489070_1_En_7_Fig71_HTML.jpg)

图 7-71

餐厅选择

图 7-72 显示了 *userdetails* 表。

![../images/489070_1_En_7_Chapter/489070_1_En_7_Fig72_HTML.jpg](img/489070_1_En_7_Fig72_HTML.jpg)

图 7-72

用户详情选择

而图 7-73 显示了 *userfeedback* 表。

![../images/489070_1_En_7_Chapter/489070_1_En_7_Fig73_HTML.jpg](img/489070_1_En_7_Fig73_HTML.jpg)

图 7-73

用户反馈选择

现在开始执行我们的程序。登录到已配置的虚拟机。



### 注意

代码保存在虚拟机的 `spannercode` 目录中，文件名为 `spanner.py`。

在 Ubuntu 提示符下输入以下命令：

```
architectbigdata@feastingspanner:~/spannercode$ python3 spanner.py
```

这将显示如下输出：

```
Select the operations to perform:
1\. Register Restaurant
2\. Load User Feedback
3\. Fetch the top rated restaurant
4\. Top 2 basis on my input
5\. List users with birthdays in next 7 days from the date specified
6\. List users with any of there occasion in given month
7\. Delete Restaurant
0\. Exit
```

我们首先选择选项 1 来创建餐厅数据。

```

Selected: Register Restaurant
Enter File name to upload Restaurant Data
```

系统会提示输入文件名；我们指定文件名为 `restaurants.txt`。

### 注意

所有数据文件都已复制到 `spannercode` 目录中。其内容与我们在 CloudSQL 中使用的相同。

程序执行时，会显示状态消息，成功完成后，会再次显示操作选择，如下所示。

```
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
2\. Load User Feedback
3\. Fetch the top rated restaurant
4\. Top 2 basis on my input
5\. List users with birthdays in next 7 days from the date specified
6\. List users with any of there occasion in given month
7\. Delete Restaurant
0\. Exit
```

我们来验证一下数据。在查询控制台中，对 `restaurant` 表运行 `select` 命令。它会显示我们上面插入的数据。图 7-74 显示了 select 查询的输出。

![../images/489070_1_En_7_Chapter/489070_1_En_7_Fig74_HTML.jpg](img/489070_1_En_7_Fig74_HTML.jpg)

图 7-74

已插入的餐厅数据

餐厅数据加载完成后，接下来我们加载用户反馈数据。我们选择选项 2。与选项 1 一样，系统会提示输入文件名。我们指定文件名为 `userfeedback1.txt`。数据插入时，会显示如下状态。

```

Selected: Load User Feedback
Enter File name to upload User Detail and Feedback Data      userfeedback1.txt
User Detail Record Insertion Successful
Feedback Record Insertion Successful
1 Record Successfully Inserted/Updated
User Detail Record Insertion Successful
Feedback Record Insertion Successful
2 Record Successfully Inserted/Updated
User Detail Record Insertion Successful
Feedback Record Insertion Successful
3 Record Successfully Inserted/Updated
User Detail Record Insertion Successful
Feedback Record Insertion Successful
4 Record Successfully Inserted/Updated
User Detail Record Insertion Successful
Feedback Record Insertion Successful
5 Record Successfully Inserted/Updated
Select the operations to perform:
1\. Register Restaurant
2\. Load User Feedback
3\. Fetch the top rated restaurant
4\. Top 2 basis on my input
5\. List users with birthdays in next 7 days from the date specified
6\. List users with any of there occasion in given month
7\. Delete Restaurant
0\. Exit
```

如上所示，操作成功。我们通过对 `userdetails` 和 `userfeedback` 表运行 `select` 来验证这些表。图 7-75 显示了 *userdetails* 的数据。

![../images/489070_1_En_7_Chapter/489070_1_En_7_Fig75_HTML.jpg](img/489070_1_En_7_Fig75_HTML.jpg)

图 7-75

已插入的 userdetails 数据

图 7-76 显示了 *userfeedback* 的数据。

![../images/489070_1_En_7_Chapter/489070_1_En_7_Fig76_HTML.jpg](img/489070_1_En_7_Fig76_HTML.jpg)

图 7-76

已插入的 userfeedback 数据

让我们再次选择选项 2，并使用不同的文件名 *userfeedback2.txt*。

```



已选择：加载用户反馈
请输入上传用户详细信息和反馈数据的文件名      userfeedback2.txt
用户记录更新成功
反馈记录插入成功
1 条记录成功插入/更新
用户详细信息记录插入成功
反馈记录插入成功
2 条记录成功插入/更新
请选择要执行的操作：
1\. 注册餐厅
2\. 加载用户反馈
3\. 获取评分最高的餐厅
4\. 根据我的输入获取前 2 名
5\. 列出指定日期起未来 7 天内过生日的用户
6\. 列出指定月份内有任何纪念日的用户
7\. 删除餐厅
0\. 退出

这里我们有一个新用户和一个现有用户提供反馈。如上所示，我们可以看到更新记录已成功执行。让我们在两个表上运行查询。图 7-77 显示了 *userdetails* 的输出。

![../images/489070_1_En_7_Chapter/489070_1_En_7_Fig77_HTML.jpg](img/489070_1_En_7_Fig77_HTML.jpg)

图 7-77

userdetails 数据

图 7-78 显示了 *userfeedback* 的输出。

![../images/489070_1_En_7_Chapter/489070_1_En_7_Fig78_HTML.jpg](img/489070_1_En_7_Fig78_HTML.jpg)

图 7-78

userfeedback 数据

我们可以看到 *Kishore Kumar* 是现有用户，他的数据已更新，而新用户 Mickey Sharma 的数据已创建。两个用户的反馈也已保存。

数据就位后，我们来查询数据。我们选择选项 3 来显示评分最高的餐厅，输出如下。

```
请选择要执行的操作：
1\. 注册餐厅
2\. 加载用户反馈
3\. 获取评分最高的餐厅
4\. 根据我的输入获取前 2 名
5\. 列出指定日期起未来 7 天内过生日的用户
6\. 列出指定月份内有任何纪念日的用户
7\. 删除餐厅
0\. 退出

已选择：获取评分最高的餐厅
['Barbeque Nation']
```

接下来我们选择选项 4。这会提示输入参数。我们输入 Food Quality。输出如下：

```
请选择要执行的操作：
1\. 注册餐厅
2\. 加载用户反馈
3\. 获取评分最高的餐厅
4\. 根据我的输入获取前 2 名
5\. 列出指定日期起未来 7 天内过生日的用户
6\. 列出指定月份内有任何纪念日的用户
7\. 删除餐厅
0\. 退出

已选择：根据输入获取前 2 名
请输入用于比较餐厅的参数：
foodquality
['Barbeque Nation']
['Haldiram']
```

接下来我们选择查询，显示从日期 2019-08-12 起未来 7 天内过生日的用户，输出如下：

```
请选择要执行的操作：
1\. 注册餐厅
2\. 加载用户反馈
3\. 获取评分最高的餐厅
4\. 根据我的输入获取前 2 名
5\. 列出指定日期起未来 7 天内过生日的用户
6\. 列出指定月份内有任何纪念日的用户
7\. 删除餐厅
0\. 退出

已选择：列出过生日的用户
请输入需要检查生日的日期：
2019-08-12
['Mickey Sharma', '9999993421', 'mickey@gmail.com']
```

接下来，让我们列出在八月份有任何特殊日期的用户。输出如下：

```
请选择要执行的操作：
1\. 注册餐厅
2\. 加载用户反馈
3\. 获取评分最高的餐厅
4\. 根据我的输入获取前 2 名
5\. 列出指定日期起未来 7 天内过生日的用户
6\. 列出指定月份内有任何纪念日的用户
7\. 删除餐厅
0\. 退出

已选择：列出有纪念日的用户
请输入需要检查纪念日的日期：
2019-08-01
['Radhey Shyam', '8774563421', 'ak@gmail.com']
['Mickey Sharma', '9999993421', 'mickey@gmail.com']
```

最后，让我们取消注册 Bikaner 的餐厅条目。我们选择选项 7 并指定文件 *delete.txt*。

```
请选择要执行的操作：
1\. 注册餐厅
2\. 加载用户反馈
3\. 获取评分最高的餐厅
4\. 根据我的输入获取前 2 名
5\. 列出指定日期起未来 7 天内过生日的用户
6\. 列出指定月份内有任何纪念日的用户
7\. 删除餐厅
0\. 退出

已选择：删除餐厅
请输入要删除餐厅数据的文件名      delete.txt
餐厅删除成功
餐厅删除成功
```

输出显示数据已被删除。让我们通过在餐厅表上运行查询来验证。图 7-79 显示了查询的输出。

![../images/489070_1_En_7_Chapter/489070_1_En_7_Fig79_HTML.jpg](img/489070_1_En_7_Fig79_HTML.jpg)

图 7-79

餐厅数据

我们可以看到 Bikaner 的条目已不存在。最后，我们通过输入 0 退出程序。

```
请选择要执行的操作：
1\. 注册餐厅
2\. 加载用户反馈
3\. 获取评分最高的餐厅
4\. 根据我的输入获取前 2 名
5\. 列出指定日期起未来 7 天内过生日的用户
6\. 列出指定月份内有任何纪念日的用户
7\. 删除餐厅
0\. 退出

谢谢
architectbigdata@feastingspanner:~/spannercode$
```

在愉快地使用 Spanner 之后，现在是时候收尾了。

## 收尾工作

我们需要确保进行清理以节省宝贵的资源。这是一个非常简单的步骤，只需点击实例名称进入相应的实例详情页面，然后点击删除实例即可。

图 7-80 显示了虚拟机实例页面。选择虚拟机实例旁边的 *删除* 选项。

![../images/489070_1_En_7_Chapter/489070_1_En_7_Fig80_HTML.jpg](img/489070_1_En_7_Fig80_HTML.jpg)

图 7-80

虚拟机实例选择删除

这会提示确认，如图 7-81 所示。

![../images/489070_1_En_7_Chapter/489070_1_En_7_Fig81_HTML.jpg](img/489070_1_En_7_Fig81_HTML.jpg)

图 7-81

虚拟机实例删除确认

点击 *删除*。图 7-82 显示了 Spanner 实例详情页面。点击 *删除实例* 按钮。

![../images/489070_1_En_7_Chapter/489070_1_En_7_Fig82_HTML.jpg](img/489070_1_En_7_Fig82_HTML.jpg)

图 7-82

Spanner 实例详情页面，选择删除实例

这会提示我们通过输入实例名称来确认删除，如图 7-83 所示。

![../images/489070_1_En_7_Chapter/489070_1_En_7_Fig83_HTML.jpg](img/489070_1_En_7_Fig83_HTML.jpg)

图 7-83

Spanner 删除确认

输入实例名称并点击 *删除*。几秒钟内实例将被删除，所有相关资源将被释放并清除。

### 注意

不删除这些实例将导致您的账户因云资源使用而产生按小时计费的费用。

## 总结

在本章中，我们使用控制台和 Python 程序操作了 Spanner 实例。至此，我们完成了 Spanner 实例的使用。最后，让我们在下一章中了解使用 Cloud SQL 和 Spanner 的最佳实践。

