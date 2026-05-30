# 7. 供应链管理：工业 4.0 与 MQTT 应用

## 引言

供应链管理[[1]](#521757_1_En_7_Chapter.xhtml#Par13) [[2]](#521757_1_En_7_Chapter.xhtml#Par14)以及车间工人与供应商之间的透明度，是通过工业 4.0 标准实现的。本章主要探讨基于 MQTT 的生产系统监控，以及借助单板计算机（SBC）[[3]](#521757_1_En_7_Chapter.xhtml#Par15) [[6]](#521757_1_En_7_Chapter.xhtml#Par18)进行的软件设计。我们使用 Python 创建了一个应用程序，用于将供应链中原始设备制造商（OEM）[[4]](#521757_1_En_7_Chapter.xhtml#Par16)的实时信息发送至装配单元。班次结束时需生成一份报告，并自动向高层管理人员发送电子邮件，以保持整个供应链的透明度，并尽可能使生产经济高效。图 7-1 展示了所提出的模型。

![](img/521757_1_En_7_Fig1_HTML.png)

MQTT 协议模型包含一个发布-订阅软件，用于连接供应链中的 OEM。

图 7-1

基于 MQTT 的供应链数据共享

生产线传感器连接到订阅模块，并通过 MQTT 模块传输数据。本章展示了一个单一的基于 MQTT 的发布-订阅软件，该软件连接了供应链中的 OEM[[4]](#521757_1_En_7_Chapter.xhtml#Par16)。

## 工作原理

应用程序的用户界面使用 Python 的 `Tkinter` 库创建。各个模块被设计用于完成特定任务。第一个是计时器模块，它以递减方式倒计时，并在班次结束时发出警报，同时自动向相关管理人员发送电子邮件。班次信息包含在邮件附件的一个 Excel 文件中。Python 中的 `smtplib` 和 `email` 包实现了自动邮件发送模块。

也可以在班次之间或班次结束前生成报告。点击“生成报告”按钮即可激活该模块。`pandas` 包将班次信息保存到一个 Excel 文件中，该文件根据生成报告的日期和时间命名。

数字被发布到互联网上的 MQTT 服务器，以获取从制造单元到装配单元的良品与不良品数量的实时更新。在此场景中使用了 HiveMQ MQTT 服务器[[5]](#521757_1_En_7_Chapter.xhtml#Par17)。你可以使用 Python 中的 `paho-mqtt` 模块运行函数并将相关值发布到服务器。同时，装配单元通过订阅这些值将要发布的主题来接收它们。装配单元程序使用 `Tkinter` 作为其基础用户界面，并显示这些值。

## 发布者源代码

```
1. from tkinter import *
2. from tkinter import ttk
3. import tkinter as tk
4. import time
5. import random
6. import pandas as pd
7. import xlsxwriter
8. from datetime import date, datetime
9. from datetime import datetime
10. import getpass
11. import os
12. import smtplib
13. from email.message import EmailMessage
14. import paho.mqtt.client as paho
15. from paho import mqtt

qwe = [0, 0, 0, '0']

def on_connect(client, userdata, flags, rc, properties=None):
    print("连接成功！返回代码为 %s。" % rc)

# 通过此回调函数，您可以查看发布是否成功
def on_publish(client, userdata, mid, properties=None):
    print("mid: " + str(mid))

# 打印已订阅的主题
def on_subscribe(client, userdata, mid, granted_qos, properties=None):
    print("已订阅: " + str(mid) + " " + str(granted_qos))

def on_message(client, userdata, msg):
    print(msg.topic + " " + str(msg.qos) + " " + str(msg.payload))

# 班次结束后自动发送邮件
def automaticEmail():
    sender_email = "mayoisnicee@gmail.com"
    sender_pass = "Mayonnaise24"
    receiver_email = "balakumarbk03@gmail.com"

    msg = EmailMessage()
    msg['Subject'] = "报告"
    msg['From'] = sender_email
    msg['To'] = receiver_email
    msg.set_content('班次报告已附加...') #待填写

    #用户名
    user = getpass.getuser()

    file_directory = ["C:/Users/" + user + "/Documents/" + qwe[3] + ".xlsx"]

    for file in file_directory:
        with open(file, 'rb') as f:
            file_data = f.read()
            file_name = qwe[3] + '.xlsx'
            print("文件名", file_name)
        msg.add_attachment(file_data, maintype='application',
        subtype='octet-stream', filename=file_name)

    with smtplib.SMTP_SSL("smtp.gmail.com", 465) as smtp:
        smtp.login(sender_email, sender_pass)
        smtp.send_message(msg)
    Label(root, text='报告已生成！', font='arial 15 bold').place(x=800, y=450)
    print("邮件已发送！")

def vals(count, good, bad):
    qwe[0] = count; qwe[1] = good; qwe[2] = bad

#点击“生成报告”按钮时生成当前报告。
def generateReport(): #(t, number, name, count, good, bad):
    #日期时间
    now = datetime.now()
    dt_string = now.strftime("%B %d %Y,%H-%M-%S")
    qwe[3] = dt_string
    #用户名
    user = getpass.getuser()

    count_val, good_val, bad_val, shift_dt = [0], [0], [0], [0]

    count_val[0] = qwe[0]
    good_val[0] = qwe[1]
    bad_val[0] = qwe[2]
    shift_dt[0] = dt_string

    df = pd.DataFrame({'班次时间': shift_dt[0],
                    '班次时长(秒)': t.get(),
                    '班次编号': number.get(),
                    '主管': name.get(),
                    '生产数量': count_val,
                    '合格产品': good_val,
                    '缺陷产品': bad_val})

    writer = pd.ExcelWriter(r"C:\Users\\" + user + "\Documents\\" + dt_string + ".xlsx")

    # 将数据帧转换为 XlsxWriter Excel 对象。
    df.to_excel(writer, sheet_name='Sheet1', index=False)
    workbook = writer.book
    worksheet = writer.sheets['Sheet1']
    worksheet.set_column('A:G', 25)
    writer.save()
    print("报告于 " + dt_string + " 成功生成")

#班次运行时间
def shiftRun():
    l = []
    time_sec = int(t.get())
    count = 0; good = 0; bad = 0
    while time_sec:
        mins, secs = divmod(time_sec, 60)
        timeformat = '{:02d}:{:02d}'.format(mins, secs)
        #print(timeformat, end='\r')
        l.append(timeformat)
        #print(l[-1])
        count += 1
        if random.randint(0, 1):
            good += 1
        else:
            bad += 1
        Label(root, text=l[-1], font='arial 15 bold').place(x=800, y=50)
        Label(root, text="生产数量: " + str(count), font='arial 20 bold').place(x=20, y=360)
        Label(root, text="合格: " + str(good), font='arial 20 bold').place(x=20, y=400)
        Label(root, text="缺陷: " + str(bad), font='arial 20 bold').place(x=20, y=440)
        client.publish("test/Bosch_Good", payload=str(good), qos=0)
        time.sleep(1)
        time_sec -= 1
        root.update()

        vals(count, good, bad)
    Label(root, text='班次结束！', font='arial 15 bold').place(x=800, y=80)
    generateReport()
    automaticEmail()

try:
    client = paho.Client(client_id="", userdata=None, protocol=paho.MQTTv5)
    client.on_connect = on_connect

    # 启用 TLS
    client.tls_set(tls_version=mqtt.client.ssl.PROTOCOL_TLS)

    client.username_pw_set("industry4.0", "Qwerty@123")
    client.connect("1d1587d792b6466fa8f2db432d9d3db2.s1.eu.hivemq.cloud", 8883)

    client.on_message = on_message
    client.on_subscribe = on_subscribe
    client.on_publish = on_publish

    root = Tk()
    root.geometry('1000x500')
    #production_name = input("产品名称(例如: 灯泡/指示灯/外壳/电气): ")
    Label(root, text='指示灯生产', font='arial 20 bold').pack()

    #启动协议
    Label(root, font='arial 15 bold', text='设置时间').place(x=20, y=50)
    t = Entry(root, width=15)
    t.place(x=180, y=55)
    Label(root, font='arial 15 bold', text='班次编号').place(x=20, y=80)
    number = Entry(root, width=15)
    number.place(x=180, y=85)
    Label(root, font='arial 15 bold', text='主管').place(x=20, y=110)
    name = Entry(root, width=15)
    name.place(x=180, y=115)

    #开始按钮
    Button(root, text='开始', bd='5', command=shiftRun, font='arial 10 bold').place(x=80, y=160)

    #生成报告按钮
    Button(root, text='生成报告', bd='5', command=generateReport, font='arial 10 bold').place(x=800, y=400)

    #退出按钮
    ttk.Button(root, text="退出", command=root.destroy).place(x=450, y=450)
    root.mainloop()
    print("按 'Ctrl+C' 关闭应用程序。")
    client.loop_forever()

except KeyboardInterrupt:
    print("拜拜！！")
    pass
```

## 订阅者源代码

```python
import time
import paho.mqtt.client as paho
from paho import mqtt
from tkinter import *
from tkinter import ttk
import tkinter as tk

# 设置不同事件的回调函数，以检查其是否正常工作，打印消息等。
def on_connect(client, userdata, flags, rc, properties=None):
    print("连接成功！接收到的代码为 %s。" % rc)

# 通过此回调函数，您可以查看发布是否成功
def on_publish(client, userdata, mid, properties=None):
    print("mid: " + str(mid))

# 打印订阅的主题
def on_subscribe(client, userdata, mid, granted_qos, properties=None):
    print("已订阅: " + str(mid) + " " + str(granted_qos))

# 打印消息，有助于检查是否成功
def on_message(client, userdata, msg):
    print(msg.topic + " " + str(msg.qos) + " " + str(msg.payload))
    topic = msg.topic
    payload = msg.payload
    if 'Crompton_Good' in topic:
        #print("更新 Crompton 标签: ",payload)
        Label(root, text='Crompton 产量: ' + str(payload), font='arial 20 bold').place(x=40, y=200)

    elif 'Bosch_Good' in topic:
        #print("更新 Bosch 标签: ",payload)
        Label(root, text='Bosch 产量: ' + str(payload), font='arial 20 bold').place(x=40, y=80)
    root.update()

# 此处使用 MQTT 版本 5，对于 3.1.1 版本：MQTTv311，3.1 版本：MQTTv31
# userdata 是用户定义的任意类型数据，通过 user_data_set()更新
# client_id 是客户端的给定名称
client = paho.Client(client_id="", userdata=None, protocol=paho.MQTTv5)
client.on_connect = on_connect

# 启用 TLS 以实现安全连接
client.tls_set(tls_version=mqtt.client.ssl.PROTOCOL_TLS)
# 设置用户名和密码
client.username_pw_set("industry4.0", "Qwerty@123")
# 连接到 HiveMQ 云，端口为 8883（MQTT 默认端口）
client.connect("1d1587d792b6466fa8f2db432d9d3db2.s1.eu.hivemq.cloud", 8883)

# 设置回调函数，使用上述独立函数以便更清晰
client.on_subscribe = on_subscribe
client.on_message = on_message
client.on_publish = on_publish

# 通过使用通配符"#"订阅所有百科主题
client.subscribe("sensor1/#", qos=0)

root = Tk()
root.geometry('1000x500')
#production_name = input("产品名称(例如: 灯泡/指示灯/外壳/电气): ")
Label(root, text='装配单元', font='arial 20 bold').pack()

#ttk.Button(root, text="退出", command=root.destroy).place(x=450,y=450)
client.loop_forever()
```

使用 `Tkinter` 创建了一个基于 Python 的简单仪表板，并创建了 MQTT [[7]](#521757_1_En_7_Chapter.xhtml#Par19)。图 7-2 展示了发布者，通过 MQTT 方式向集中式仪表板提供生产值。数据通过 HiveMQ MQTT 服务器经由 IPv4 协议共享。每个班次的生产数据会通过邮件发送，并且可以通过此 Python 应用程序下载为 PDF 格式。

![指示灯生产及其数值的截图，显示在集中式仪表板上。](img/521757_1_En_7_Fig2_HTML.jpg)

图 7-2 展示生产活动的供应商仪表板

图 7-3 展示了主机行业的完整仪表板。生产数量，包括良品和次品，均以表格形式呈现，以提供车间产出数据。

![装配单元及主机行业完整仪表板的截图。](img/521757_1_En_7_Fig3_HTML.png)

图 7-3 生产与消费仪表板

图 7-4 展示了通过 3G 和 4G 通信模块更新消费仪表板所需的往返时间。

![以毫秒为单位的往返时间柱状图。估计值为（3G，1.85）和（4G，1.2）。](img/521757_1_En_7_Fig4_HTML.png)

图 7-4 3G 与 4G 之间的往返时间执行情况

### 总结

本章讨论了基于 Python、通过 MQTT 协议实现的供应链管理。数据在 3G 和 4G 模块中共享，并记录了响应时间以进行延迟分析。下一章将讨论基于图像处理的工业 4.0 套件设计。