# 3. 编程单板计算机

传感器是一种检测特定实体或功能存在的设备。设备可以是电气的、光电的或电子的，并由专用电子元件或其他敏感材料制成[1[,2]](#521757_1_En_3_Chapter.xhtml#Par0022)。换能器可用于检测物理存在，例如火焰或金属。其他传感器包括测量液位或检测气体和化学物质存在的传感器。有些类型检测运动或接近，而另一些则测量温度、压力或辐射等物理属性。根据应用场景，它们可以利用电磁场、光学或两者的组合。随着物联网的日益普及，各种传感器、探测器和换能器被广泛应用于众多行业的多种应用中，用于测试、测量和控制多种机器过程和功能。图 3-1 展示了 `I²C` `NodeMCU` 通信协议。

![](img/521757_1_En_3_Fig1_HTML.png)

`NodeMCU` 协议的两个连接芯片。连接它们的线缆标记为 `GND`、`SCL` 和 `SDA`。

图 3-1

`I²C` `NodeMCU` 通信协议

## Arduino 编程

```
//Master code
#include 
void setup() {
wire.begin();
serial.begin(9600);
}
void loop() {
wire.requestFrom(8, 6);
while (wire.available()) {
char c = Wire.read();
serial.print(c);
}
delay(500);
}
//Slave code
#include 
void setup() {
wire.begin(8);
wire.onRequest(requestEvent);
}
void loop() {
delay(100);
}
```

## Raspberry Pi

`Raspberry Pi` 是一款外形小巧的单板计算机。将 `Raspberry Pi` 连接到键盘、鼠标和显示器等外围设备后，它可以作为一台迷你个人电脑使用。`Raspberry Pi` 是实时图像/视频处理、物联网应用和机器人技术的热门平台。

虽然 `Raspberry Pi` 比笔记本电脑或台式电脑慢，但它仍然是一台能够提供所有预期功能或特性，同时功耗很低的计算机。

`Raspbian` 操作系统由 `Raspberry Pi` 基金会官方提供，基于 `Debian`。此外，他们还为 `Raspberry Pi` 提供了 `NOOBS` 操作系统。还有多种第三方操作系统可用，例如 `Ubuntu`、`Arch Linux`、`RISC OS` 和 `Windows 10 IoT Core`。

`Raspbian` 操作系统是一个开源操作系统，可免费使用。该操作系统针对 `Raspberry Pi` 进行了优化。`Raspbian` 包含一个图形用户界面，其中包含用于浏览、`Python` 编程、办公和游戏的工具。

您应该将操作系统存储在 `SD` 卡上（建议至少 16 GB）。`Raspberry Pi` 不仅仅是一台计算机，因为它允许开发者访问片上硬件，特别是通用输入/输出。您可以通过 `GPIO` 连接并控制 `LED`、电机和传感器等设备。它拥有基于 `ARM` 的 `Broadcom` 处理器 `SoC` 和片上 `GPU`。

`Raspberry Pi` 的 `CPU` 速度范围为 700 MHz 至 1.2 GHz。此外，它还配备 256 MB 至 1 GB 的板载 `SDRAM`。此外，`Raspberry Pi` 还包含片上 `SPI`、`I²C`、`I2S` 和 `UART` 模块。

`Raspberry Pi` 有以下型号可供选择。

*   Model 3B+

*   Model 42 GB

*   Model 4 4GB

*   Model 4 8GB

*   Model Pi Zero

*   Model Pi Zero W

*   Model Pi Zero WH

## Raspberry Pi GPIO 访问简介

`GPIO` 引脚可用作输入或输出，这使得 `Raspberry Pi` 能够与其他通用 I/O 设备通信。

`Raspberry Pi 3` 型号 B 板上有 26 个 `GPIO` 引脚。这些 `GPIO` 使 `Raspberry Pi` 能够控制各种外部 I/O 设备。这些引脚充当 `Raspberry Pi` 与外部世界之间的物理链接。您可以对这些引脚进行编程以与外部设备通信。例如，如果您想读取物理开关的状态，您可以将任何可用的 `GPIO` 引脚指定为输入，并使用开关状态做出决策。此外，您可以将任何 `GPIO` 引脚配置为输出来控制 `LED` 的亮/灭状态。`Raspberry Pi` 可以通过其内置 `Wi-Fi` 或 `Wi-Fi USB` 适配器连接到互联网。一旦 `Raspberry Pi` 连接到互联网，您就可以远程控制连接到它的设备。

`Raspberry Pi 3` 的 `GPIO` 引脚排列如图 3-2 所示。

某些型号的 `GPIO` 引脚被复用，以执行 `I²C`、`SPI` 和 `UART` 等替代功能。

![](img/521757_1_En_3_Fig2_HTML.jpg)

一个 `GPIO` 引脚排列图，左侧有一个矩形芯片，标记了引脚 1 到 40。一些引脚被命名为 `GPIO 2`、`3`、`4`、`GND` 和 `DNC`。

图 3-2

`Raspberry Pi 3` 的 `GPIO` 引脚排列

让我们定义用作输出或输入的 `GPIO` 引脚。`Raspberry Pi` 有两种不同的引脚编号方法：*GPIO 编号* 和 *物理编号*。

在 `GPIO` 编号中，术语*引脚编号*指的是 `Broadcom SoC` 上引脚的位置。因此，在使用 `GPIO` 引脚时，您应始终考虑引脚映射。

而在物理编号中，引脚编号指的是 `Raspberry Pi` 板上 40 针 `P1` 排针上的引脚。物理编号方案很直接，因为您可以简单地计算 `P1` 排针上的引脚并将其分配给 `GPIO`。

现在，让我们使用 `Raspberry Pi` 的开关来控制 `LED`。这里，您使用 `Python` 和 `C` 来控制 `LED` 的亮/灭状态。

现在，让我们在 `Raspberry Pi` 上使用 `Python` 来打开和关闭 `LED`。开关控制 `LED` 的亮和灭。

```
#import RPi.GPIO as GPIO
LED = 32 pins as specified on the BOARD, GPIO18 as specified on the BCM
Switch input = 29 #pins as specified on the BOARD, GPIO27 as specified on the BCM GPIO
setwarnings(False)
#disable GPIO warnings.
setmode(GPIO.BOARD)
# initialize the GPIO pin numbering format.
setup(LED, GPIO.OUT)
```

要在 `Python` 中使用 `Raspberry Pi` 的 `GPIO` 引脚，您必须导入包含 `GPIO` 控制类的 `RPi.GPIO` 包。在 `Raspbian` 操作系统上，`RPi.GPIO` `Python` 包已经安装。因此，无需额外安装。简而言之，您应该在程序中包含一个库，以便我们能够使用 `Python` 函数进行 `GPIO` 访问。接下来将对此进行详细说明。

使用此函数读取 `GPIO` 引脚的值；例如，在 `RPi` 包中，`GPIO` 引脚在 `BCM` 和 `BOARD` 模式下的使用方式如下。

```
In BCM,
GPIO.setmode(GPIO.BCM)
GPIO.setup(21, GPIO.OUT)
In BOARD,
GPIO.setmode(GPIO.BOARD)
GPIO.setup(40, GPIO.OUT)
```

以下是一个基于 `C` 的控制示例程序。

```
#include 
#include 
int LED = 26;                  /*  wiringPi – GPIO26, GPIO12- BCM, 32 pin number */
int switch_input = 21;         /*  wiringPi –GPIO21, GPIO5 - BCM, 29 Pin number */
int main(){
wiringPiSetup();            /* initialize setup*/
pinMode(LED,OUTPUT);        /* configuring as output */
pullUpDnControl(switch_input, PUD_UP);
while (1){
if(digitalRead(switch_input))
digitalWrite(LED,LOW);    /* off on GPIO */
else
digitalWrite(LED, HIGH);  /* on on GPIO */
}
}
```

## DHT 传感器接口

图 3-3 展示了 `DHT` 传感器的 `GPIO` 连接。

![](img/521757_1_En_3_Fig3_HTML.jpg)

一组包含 `if-else` 函数的命令，用于引脚模式、上拉 `DNC` 控制以及写入 `pi` 设置。

图 3-3

`DHT` 传感器的 `GPIO` 连接

```
sudo python setup.py install
```

将合适的传感器类型分配给该库的传感器变量。这里，你将使用 DHT11 传感器。

```
sensor = Adafruit_DHT.DHT11
```

如果有人使用 DHT22 传感器，则必须将 `Adafruit_DHT.DHT22` 分配给传感器变量，如图 3-4 所示。然后，分配 DHT 传感器数据引脚所连接的引脚编号。如前文接口图所示，DHT11 传感器的输出连接到 GPIO4。

```
import Adafruit_DHT
sensor = Adafruit_DHT.DHT11
pin = 4
while True:
humidity, temperature = Adafruit_DHT.read_retry(sensor, pin)
print('Temp={0:0.1f}*C  Humidity={1:0.1f}%'.format(temperature, humidity))
if humidity is not None and temperature is not None:
print('Temp={0:0.1f}*C  Humidity={1:0.1f}%'.format(temperature, humidity))
else:
print(Try again!')
```

该程序的输出结果如图 3-4 所示。

![](img/521757_1_En_3_Fig4_HTML.jpg)

D H T 传感器输出的截图。它列出了温度和湿度范围。文件、编辑、Shell、调试、选项、窗口和帮助是菜单栏中包含的菜单项。

图 3-4

DHT 传感器输出

### 将 Pi 摄像头连接到 Raspberry Pi Zero W

图 3-5 展示了基于 RPI JATAG 的传感器。

![](img/521757_1_En_3_Fig5_HTML.jpg)

一个基于树莓派 J A T A G 的传感器示意图。R P I 板卡具有一个摄像头串行接口。

图 3-5

RPI 摄像头

Pi 摄像头模块是一款高清摄像头，能够以高清晰度拍摄静态图像和视频。树莓派板卡具有一个 CSI（摄像头串行接口），可直接连接 Pi 摄像头模块。该 Pi 摄像头模块通过一根 15 针的带状电缆连接到树莓派的 CSI 端口。

## Pi 摄像头规格

本章使用 Pi 摄像头 1.3 版本。以下是其特性。

*   分辨率：500 万像素

*   高清视频录制

    *   1080p @30 帧/秒

    *   720p @60 帧/秒

    *   960p @45 帧/秒

它可以通过 CSI 接口捕捉分辨率为 2592×1944 像素的宽幅静态（静止）图像。

## Pi 摄像头访问

使用以下命令打开配置文件，以在树莓派上启用摄像头。

```
sudo raspi-config
```

然后选择接口选项，从中可以启用摄像头的功能。

**重启**

现在，你可以在树莓派上访问摄像头了。现在，你可以使用 Pi 摄像头在树莓派上捕捉图像和视频。

```
import picamera
from time import sleep
camera = picamera.PiCamera()
camera.resolution = (1024, 768)
camera.brightness = 60
camera.start_preview()
#add text on image
camera.annotate_text = 'Hello folks'
sleep(5)
#store image
camera.capture('image1.jpeg')
camera.stop_preview()
```

## PIR 传感器接口

PIR 传感器检测红外热辐射。因此，它们对于检测发出红外热辐射的移动生物体非常有用。当 PIR 传感器检测到运动时，其输出（以电压表示）为高电平；当没有运动时，输出为低电平（静止物体或无物体）。PIR 传感器用于多种应用，包括通过人体检测控制室内灯光、用于家庭安全的人体运动检测等。图 3-6 展示了 PIR 传感器，图 3-7 展示了带有 RPI 连接的 PIR 传感器。

![](img/521757_1_En_3_Fig7_HTML.png)

一幅示意图展示了被动红外传感器与树莓派（树莓派 3 型号）之间的连接。

图 3-7

带有 RPI 连接的 PIR 传感器

![](img/521757_1_En_3_Fig6_HTML.jpg)

一个被动红外 P I R 传感器的示意图。它在 P I R 探测器上方有一个透镜盖。

图 3-6

PIR 传感器

```
import RPi.GPIO as GPIO
PIR_input = 29                   #read signal from pir pin
LED = 32                         #LED for acknowledgement
GPIO.setwarnings(False)
GPIO.setmode(GPIO.BOARD)         #pin configuration
GPIO.setup(PIR_input, GPIO.IN)
GPIO.setup(LED, GPIO.OUT)
GPIO.output(LED, GPIO.LOW)
while True:
#when motion detected turn on LED
if(GPIO.input(PIR_input)):
GPIO.output(LED, GPIO.HIGH)
else:
GPIO.output(LED, GPIO.LOW)
```

## Python

Python 是一种高级解释型编程语言。它支持许多编程概念，例如面向对象编程和函数式编程。

```
print("Hello, World!")
```

以下显示输出结果。

![](img/521757_1_En_3_Figa_HTML.jpg)

输出显示为：`print` 左括号 双引号 `hello world` 双引号 右括号，`hello world`。

以下是常见的 Python 关键字。

*   `and`：逻辑运算符

*   `as`：创建别名

*   `break`：跳出循环

*   `class`：定义类

*   `continue`：继续循环的下一次迭代

*   `def`：定义函数

*   `del`：删除对象

*   `elif`：用于条件语句，等同于 `else if`

*   `else`：用于条件语句

*   `except`：用于异常处理，指定发生异常时的操作

*   `False`：布尔值，比较运算的结果

*   `for`：创建 `for` 循环

*   `from`：导入模块的特定部分

*   `global`：声明全局变量

*   `if`：构成条件语句

*   `import`：导入模块

*   `in`：检查值是否存在于列表、元组等中

*   `is`：测试两个变量是否相等

*   `lambda`：创建匿名函数

*   `none`：表示空值

*   `not`：逻辑运算符

*   `or`：逻辑运算符

*   `return`：退出函数并返回值

*   `True`：布尔值，比较运算的结果

*   `try`：构成 `try…except` 语句

*   `while`：创建 `while` 循环

### 文件概念

以下代码用于打开一个文件。

```
f = open("demofile.txt", "r")
```

以下代码用于读取一个文件。

```
f = open("demofile.txt", "r")
print(f.read())
```

以下展示了输出结果。

![](img/521757_1_En_3_Figb_HTML.jpg)

一组用于读取文件输出的命令。

以下代码仅读取文件的一部分。

```
f = open("demofile.txt", "r")
print(f.read(5))
```

以下展示了输出结果。

![](img/521757_1_En_3_Figc_HTML.jpg)

一组用于打印文件只读部分的输出命令。

以下代码用于读取一行。

```
f = open("demofile.txt", "r")
print(f.readline())
```

以下展示了输出结果。

![](img/521757_1_En_3_Figd_HTML.jpg)

一组用于从文件中读取一行的输出命令。

以下代码用于写入一个已有文件。

```
f = open("demofile2.txt", "a")
f.write("Now the file has more content!")
f.close()
#open and read the file after the appending:
f = open("demofile2.txt", "r")
print(f.read())
```

以下展示了输出结果。

![](img/521757_1_En_3_Fige_HTML.jpg)

一组用于写入已有文件的输出命令。

以下是最常用的文件处理方法。

*   `close()`：关闭文件

*   `read()`：返回文件内容

*   `readable()`：返回文件流是否可读

*   `readline()`：从文件中返回一行

*   `readlines()`：从文件中返回一个行列表

*   `seek()`：更改文件位置

*   `seekable()`：返回文件是否允许更改文件位置

*   `tell()`：返回当前文件位置

*   `truncate()`：将文件大小调整为指定大小

*   `writable()`：返回文件是否可写

*   `write()`：将指定字符串写入文件

*   `writelines()`：将字符串列表写入文件

### 电子表格概念

`pandas` 用于处理数据。借助此模块，您可以将数据库中的数据提取到 Excel 电子表格中，也可以将 Excel 电子表格转换为编程格式。`pandas` 是 Python 编程中用于数据整理和分析的最流行和最受喜爱的数据科学工具之一。`pandas` 在数据清洗、转换、操作和分析方面具有变革性。

以下是安装 `pandas` 的代码。

```python
import pandas as pd
import numpy as np
```

以下是加载和保存数据的代码。

```python
Pd.readfiletype()    #打开一个文件
df=pd.read_excel(‘data.xlsx’,index_col=0)
df
```

以下展示了输出结果。

![](img/521757_1_En_3_Figf_HTML.jpg)

一组用于按国家加载和保存大学名额数据的输出命令。

```python
Pd.dataframe()     #转换某个 Python 对象（字典、列表等）
df=pd.dataframe(data=data).t
df
```

以下展示了输出结果。

![](img/521757_1_En_3_Figg_HTML.jpg)

两行程序代码展示了两行输出。1，大学名额。2，0，约翰内斯堡大学，10000。

```python
df.to_filetype(filename)  #将您正在处理的数据帧保存为不同类型的文件（如 CSV、Excel、JSON 和 SQL 表） df.to_csv('data.csv')
```

以下展示了输出结果。

![](img/521757_1_En_3_Figh_HTML.jpg)

一组用于将 `df` 文件转换为 `csv` 的输出命令。

![](img/521757_1_En_3_Figi_HTML.jpg)

一个名为 `data` 的 Excel 文件截图，包含日期和文件类型，为 Microsoft Excel 逗号分隔值文件。

以下方法用于查看和检查数据。

*   `df.head(n)`：返回前 `n` 行

*   `df.tail(n)`：返回后 `n` 行

*   `df.shape`：返回行数和列数

*   `df.info`：返回索引、数据类型和内存信息

*   `df.value_counts(dropna=false)`：返回一个序列（如一个列或几个列）的唯一值和计数

*   `df.describe()`：返回数值列的汇总统计信息

*   `df.mean()`：返回所有列的平均值

*   `df.corr()`：返回数据帧中列之间的相关性

*   `df.count()`：返回每个数据帧列中非空值的数量

*   `df.max()`：返回每列中的最大值

*   `df.min()`：返回每列中的最小值

*   `df.median()`：返回每列的中位数

*   `df.std()`：返回每列的标准差

以下用于选择数据。

*   `(df[col])`：从数据中选择一列，并返回带有 `col` 标签的数组形式的数据

*   `(df[[col1,col2]])`：选择几列，并将这些列作为新的数据帧返回

*   `(s.iloc[0])`：按位置选择

*   `(s.loc['index_one'])`：按索引选择

以下方法用于过滤、排序和分组数据。

*   `df[df[year]<1987]`：过滤列

*   `df.sort_values(col1)`：按列升序排列

*   `df.sort_values(col2,ascending=false)`：按列降序排列

*   `df.sort_values([col1,col2],ascending=[true,false])`：先按 `col1` 升序排序，再按 `col2` 降序排序

以下方法用于数据清洗。

*   `pd.isnull()`：始终通过运行来检查数据中的缺失值

*   `pd.isnull()sum. pd.notnull()`：获取空值/缺失值的总和

### 通信概念

Python 提供两个级别的网络服务访问。在低级，您可以访问底层操作系统中的基本套接字支持，从而允许您为面向连接和无连接协议实现客户端和服务器。

在更高级别，Python 拥有提供对特定应用级网络协议（如 FTP、HTTP 等）更高级别访问的库。

#### 套接字

套接字是双向通信通道的端点。套接字可以在进程内、同一台机器上的进程之间或不同大陆的进程之间进行通信 [[3]](#521757_1_En_3_Chapter.xhtml#Par001)。

##### 套接字模块

要创建套接字，必须使用 `socket` 模块中可用的 `socket.socket()` 函数，其通用语法如下。套接字方法在表 3-1 中列出并描述。

表 3-1

套接字方法

| 序号 | 方法名 | 描述 |
| --- | --- | --- |
| 1 | `s.bind()` | 将地址绑定到套接字 |
| 2 | `s.listen()` | 设置并启动 TCP 监听器 |
| 3 | `s.accept()` | 被动等待/接受 TCP 客户端连接 |
| 4 | `s.connect()` | 主动发起 TCP 服务器连接 |
| 5 | `s.recv()` | 接收 TCP 消息 |
| 6 | `s.send()` | 发送 TCP 消息 |
| 7 | `s.recvfrom()` | 接收 UDP 消息 |
| 8 | `s.sendto()` | 发送 UDP 消息 |
| 9 | `s.close()` | 关闭套接字 |
| 10 | `socket.gethostname()` | 返回主机名 |

*   `socket_family` 是 `AF_UNIX` 或 `AF_INET`，如前所述。

*   `socket_type` 是 `SOCK_STREAM` 或 `SOCK_DGRAM`。

*   `protocol` 通常省略，默认为 0。

```python
s = socket.socket (socket_family, socket_type, protocol=0)
```

#### 简易服务器

要编写互联网服务器，你需要使用 `socket` 模块中的 `socket` 函数来创建一个套接字对象。然后，利用该套接字对象调用其他函数来搭建一个套接字服务器。调用 `bind(hostname, port)` 函数，为你的服务在指定主机上指定一个端口。接着，调用返回对象的 `accept` 方法。该方法会一直等待，直到有客户端连接到你所指定的端口，然后返回一个代表与该客户端连接的连接对象 [[4]](#521757_1_En_3_Chapter.xhtml#Par002)。

```python
#!/usr/bin/python           # 这是 server.py 文件
import socket               # 导入 socket 模块
s = socket.socket()         # 创建一个套接字对象
host = socket.gethostname() # 获取本地机器名
port = 12345                # 为你的服务预留一个端口
s.bind((host, port))        # 绑定到该端口
s.listen(5)                 # 现在等待客户端连接
while True:
    c, addr = s.accept()    # 与客户端建立连接
    print 'Got connection from', addr
    c.send('Thank you for connecting')
    c.close()               # 关闭连接
```

#### 简易客户端

`socket.connect(hostname, port)` 会在指定端口上打开一个到主机名的 TCP 连接。一旦你打开了一个套接字，就可以像读取任何 IO 对象一样从中读取数据。操作完成后，关闭它。

以下代码是一个简单的客户端，它连接到指定的主机和端口，读取套接字中任何可用的数据，然后退出。

```
#!/usr/bin/python           # 这是 client.py 文件
import socket               # 导入 socket 模块
s = socket.socket()         # 创建一个套接字对象
host = socket.gethostname() # 获取本地机器名
port = 12345                # 为你的服务预留一个端口
s.connect((host, port))
print s.recv(1024)
s.close()                   # 完成后关闭套接字
```

以下命令运行 `server.py` 和 `client.py`。

```
$ python server.py &
$ python client.py
```

以下展示了运行结果。

![](img/521757_1_En_3_Figj_HTML.jpg)

一组用于运行 `server.py` 的命令。

![](img/521757_1_En_3_Figk_HTML.jpg)

一组用于运行 `client.py` 的命令。

### 有线和无线编程概念

无线 以下是一个示例程序。编程概念 如今，看到一台没有活跃互联网连接的计算机几乎是不可能的。互联网在二十一世纪至关重要。有多种方式可以将你的机器连接到互联网。第一种是传统线缆（即以太网），另一种是现代无线保真系统（或称 Wi-Fi）。Wi-Fi 让每个人的生活变得更轻松、更快捷。只需轻触拇指或点击鼠标，你几乎可以瞬间连接到无限的信息和资源海洋。本节将使用像 Python 这样的高级现代编程语言来完成同样的任务。

#### 使用 Python 连接 Wi-Fi

以下导入所需的库。

```
import os
```

以下借助 `cmd` 命令和一个名为 `os` 的 Python 库来显示所有可用的 SSID。

```
os.system('cmd /c "netsh wlan show networks"')  # 扫描可用的 Wi-Fi 网络
```

以下选择一个已知的 Wi-Fi 进行连接。

```
name_of_router = input('请输入您希望连接的 Wi-Fi 网络名称/SSID: ')    # 输入 Wi-Fi 名称
os.system(f'''cmd /c "netsh wlan connect name={name_of_router}"''')  # 连接到指定的 Wi-Fi 网络
```

#### 设置新 Wi-Fi 网络的 XML 配置

以下是针对上述概念的函数。

```
def createNewConnection(name, SSID, password):
    config = """
    <WLANProfile xmlns="http://www.microsoft.com/networking/WLAN/profile/v1">
        <name>""" + name + """</name>
        <SSIDConfig>
            <SSID>
                <name>""" + SSID + """</name>
            </SSID>
        </SSIDConfig>
        <connectionType>ESS</connectionType>
        <connectionMode>auto</connectionMode>
        <MSM>
            <security>
                <authEncryption>
                    <authentication>WPA2PSK</authentication>
                    <encryption>AES</encryption>
                    <useOneX>false</useOneX>
                </authEncryption>
                <sharedKey>
                    <keyType>passPhrase</keyType>
                    <protected>false</protected>
                    <keyMaterial>""" + password + """</keyMaterial>
                </sharedKey>
            </security>
        </MSM>
    </WLANProfile>"""
    command = "netsh wlan add profile filename=\"" + name + ".xml\"" + " interface=Wi-Fi"
    with open(name + ".xml", 'w') as file:
        file.write(config)
    os.system(command)
createNewConnection(name, name, password) # 建立新连接
connect(name, name)   # 连接到 Wi-Fi 网络
```

### 有线编程概念

Python 是一种有用的语言，这得益于其简洁性、功能性和平台无关性。本节将介绍如何将 Python 与串口结合使用，以便你可以用它来与微控制器和其他支持串口的设备（包括使用虚拟端口的设备）进行交互。

以下代码安装 PySerial。

*   `波特率` 表示 COM 端口的运行速度。Arduino 项目通常以 115200 的波特率运行。

*   `端口` 是正在使用的端口名称（可在设备管理器中找到）。

*   `奇偶校验位` 用于纠错，但通常不使用。

*   `停止位` 表示一帧数据的结束。除非存在时序问题，否则只使用一个停止位。

*   `超时` 防止串口挂起。

```
pip install PySerial  # 在 Python 中导入该模块
import serial
```

*   `open()` 打开串口。

*   `close()` 关闭串口。

*   `readline()` 从串口读取一个字符串。

*   `read(size)` 从串口读取 n 个字节。

*   `write(data)` 将传递给函数的数据写入串口。

*   `in_waiting` 是一个变量，保存缓冲区中的字节数。

```
serialPort = serial.Serial(port = "COM4", baudrate=115200, bytesize=8, timeout=2, stopbits=serial.STOPBITS_ONE)
```

以下打开一个端口，配置为 9600,8,N,1，无超时。

```
>>> ser = serial.Serial('/dev/ttyUSB0')  # 打开串口
>>> print(ser.name)         # 检查实际使用了哪个端口
>>> ser.write(b'hello')     # 写入一个字符串
>>> ser.close()             # 关闭端口
```

以下打开一个端口，配置为 38400,8,E,1，并启用非阻塞硬件握手。

```
>>> ser=serial.Serial('COM3',38400,timeout=0,parity=serial.PARITY_EVEN,rtscts=1) # 读取最多一百个字节
>>> s=ser.read(100)         # 或者读取缓冲区中的所有数据
```

以下稍后配置端口。

```
>>> ser=serial.Serial()
>>> ser.baudrate=19200
>>> ser.port='COM1'
>>> ser
Serial(port='COM1', baudrate=19200, bytesize=8, parity='N', stopbits=1, timeout=None, xonxoff=0, rtscts=0)
>>> ser.open()
>>> ser.is_open
True
>>> ser.close()
>>> ser.is_open
False
```

## Node-RED

Node-RED 是一种编程工具，用于以新颖有趣的方式将硬件设备、API 和在线服务连接在一起。它提供了一个基于浏览器的编辑器，可以轻松地使用面板中的各种节点将流程连接起来，并且只需单击一下即可将其部署到运行时环境中 [[5]](#521757_1_En_3_Chapter.xhtml#Par003)。

### Node-RED 特性

*   支持基于浏览器的流程编辑。

*   由于它构建在 Node.js 之上，因此支持轻量级运行时环境以及事件驱动和非阻塞模型。

*   在 Node-RED 中创建的流程使用 JSON 存储，可以轻松导入和导出以便与他人共享。

*   可以在本地运行（支持 Docker 等）。

*   可以轻松适配大多数设备，包括 Raspberry Pi、BeagleBone Black、Arduino 和 Android。

*   可以在云环境中运行，例如 Bluemix、AWS 和 MS Azure。

### Node-RED 架构

*   Node-RED（最新版本 0.16）速度很快，因为它由最新支持的 Node.js 版本（LTS 6.x）驱动。

*   它是一种异步 IO 和事件驱动的架构。

*   它拥有一个单线程事件队列，支持简洁性。

*   它为 JavaScript（前端和后端）提供单一语言支持。

*   整个架构是使用 Express、D3、jQuery 和 WebSockets 构建的。

### Node-RED 应用

*   在 Bluemix 中，Node-RED 用于连接到物联网（使用 ReST 和 MQTT）。

*   Node-RED 用于绑定和连接到数据库（例如 MongoDB）。

*   Node-RED 存储物联网数据，用于当前和未来的计算。

    ![](img/521757_1_En_3_Fig8_HTML.png)

    该图展示了 Node-RED 的实现。它展示了将核心温度从树莓派发送到 MQTT 服务器并订阅以获取返回消息的过程。

    图 3-8

    Node-RED 实现

## MQTT 协议

你可以使用 HiveMQ 作为 MQTT 代理来进行说明。它是一个消息传递平台，用于在连接的物联网设备和企业系统之间快速、高效、可靠地传输数据 [[6]](#521757_1_En_3_Chapter.xhtml#Par004)。

以下命令用于安装 MQTT。

```
pip3 install paho-mqtt (Python 3) / pip install paho-mqtt (Python 2)
```

以下是示例代码。

```python
import time
import paho.mqtt.client as paho
from paho import mqtt
def on_connect(client, userdata, flags, rc, properties=None):
print("Connection received with code %s." % rc)
def on_publish(client, userdata, mid, properties=None):
print("mid: "+str(mid))
def on_subscibe(client, userdata, mid, granted_qos, properties=None):
print("Subscribed: "+str(mid)+" "+str(granted_qos))
def on_message(client, userdata, msg):
print(msg.topic+" "+str(msg.qos)+" "+str(msg.payload))
client = paho.Client(client_id="", userdata=None, protocol=paho.MQTTv5)
client.on_connect = on_connect
client.tls_set(tls_version=mqtt.client.ssl.PROTOCOL_TLS)
client.username_pw_set("username","password") #Use the username and password of the cluster which you created in hiveMQ server.
client.connect("Broker Server ID", 8883) #Use Server ID of the cluster allocated.
client.on_subscirbe = on_subscribe
client.on_message = on_message
client.on_publish  = on_publish
client.subscibe("encyclopedia/#", qos=1)
client.publish("encyclopedia/temperature", payload="hot", qos=1)
client.loop_forever()
```

以下显示输出结果。

![](img/521757_1_En_3_Figl_HTML.jpg)

一组输出命令，显示连接成功接收的代码。

## Google Sheets 编程 (gspread)

`gspread` 是用于 Google Sheets 的 Python API。

以下命令用于安装 `gspread`。

```
pip install gspread (Python 2) / pip3 install gspread (Python 3)
```

以下是示例代码。

```python
import gspread
import pandas as pd
from oauth2client.service_account import ServiceAccountCredentials
# define the scope
scope = ['https://spreadsheets.google.com/feeds','https://www.googleapis.com/auth/drive']
# add credentials to the account
creds = ServiceAccountCredentials.from_json_keyfile_name('Script.json', scope) #Use the .json script API downloaded from google cloud or any other cloud service.
# authorize the clientsheet
client = gspread.authorize(creds)
sheet = client.open('P2S')
sheet_instance = sheet.get_worksheet(0)
record = sheet_instance.get_all_records()
marks = sheet_instance.col_values(3)
print(record)
print(marks)
```

以下显示输出结果。

![](img/521757_1_En_3_Figm_HTML.jpg)

命令屏幕显示输出，内容为一组 ID、姓名和分数分组。

## Firebase 编程

Firebase 是 Google 提供的一个平台，用于加速应用开发。它提供 BaaS（后端即服务），这意味着 Firebase 负责管理云基础设施和所有后端需求。这让你能够更快地开发和部署 [[7]](#521757_1_En_3_Chapter.xhtml#Par005)。

以下命令用于安装 Firebase。

```
pip install firebase_admin (Python 2) / pip3 install firebase_admin (Python 3)
```

以下是示例代码。

```python
from firebase import firebase
firebase = firebase.FirebaseApplication("database server ID",None)
data = {
'Name':' kanagachidambaresan',
'Email':' drgrkanagachidambaresan@veltech.edu.in',
'Phone':9564781254
}
result = firebase.post("/Customer",data)
print(result)
```

以下显示输出结果。

![](img/521757_1_En_3_Fign_HTML.jpg)

输出数据的截图，显示客户的电子邮件、姓名和电话号码。

## Matplotlib

Python 的 `Matplotlib` 库是一个可视化库，用于创建多种类型的图表，例如静态图、动画图和交互式可视化。大多数 `Matplotlib` 工具都位于 `Pyplot` 子模块下，并以 `plt` 别名导入 [[8]](#521757_1_En_3_Chapter.xhtml#Par006)。

```python
import matplotlib.pyplot as plt
```

`Pyplot` 是 Python `Matplotlib` 的一个 API，它有效地使 `Matplotlib` 成为一个可行的开源替代方案。`MATLAB` 是一种专有的多范式编程语言和数值计算环境，可以执行数据分析、图形绘制、算法开发和应用程序构建。`MATLAB` 可以在 Python 中使用。`Pyplot` 为 `Matplotlib` 提供了两个主要特性。

# Matplotlib 入门指南

## 概述

*   MATLAB 风格的接口，允许熟悉 MATLAB 的用户轻松适应。

*   状态保持性，`Pyplot` 在你绘制对象时会存储其状态。这对于在同一个循环中使用至关重要，直到代码中遇到 `plt.close()`。

在使用之前，需要在系统中安装 `Matplotlib`。安装方式有多种。最简单的方法是在命令提示符中执行以下代码。

```
pip3 install matplotlib
```

它会安装最新版本的 `Matplotlib`，其中包含各种类型的图表。例如，折线图、条形图、标记图、散点图、饼图、极坐标图、动画、比例尺和 3D 绘图。

`Matplotlib` 让简单的事情更简单，让困难的事情成为可能。你可以创建、自定义和扩展图表，并执行以下操作。

*   仅用几行代码就能生成高质量的图表。

*   使用可缩放和平移的交互式图形。

*   完全控制线条样式、字体属性、坐标轴属性。

*   导出为多种文件格式。

*   探索第三方包提供的定制功能。

## 入门指南

`Matplotlib` 将数据绘制在图形（`figure`）上，图形是包含一个或多个坐标轴（`axes`）的窗口（坐标轴是用 x、y 坐标指定点的区域）。使用以下代码即可创建一个简单的图形。

```python
import matplotlib.pyplot as plt
import numpy as np
x = np.array([1,2,3,4,5])
y = np.array([10,15,30,25,50])
plt.plot(x,y)
plt.show()
```

首先，需要导入 `matplotlib.pyplot` 和 `NumPy` 模块。`NumPy` 是一个用于矩阵运算的模块。使用 `NumPy` 模块创建了两个列表——x 点和 y 点，其值范围分别为 0–6 和 0–256。然后，这两个列表的值被绘制到一个空图形中，其中 x 点作为 x 坐标，y 点作为 y 坐标。接着调用 `plt.show()` 函数。该函数会在新窗口中显示图形中绘制好的图表。上述代码的输出图形与图 3-9 类似。

![图 3-9：NumPy 数组元素的 MATLAB 绘图](img/521757_1_En_3_Fig9_HTML.jpg)

一张 MATLAB 折线图截图，绘制了 NumPy 数组元素。曲线从 1.0 处的 10 开始，在 3.0 处达到峰值 30，然后下降到 4.0 处的 25，最后上升。

因此，这个简单的图形是用一些随机的 x 和 y 坐标值绘制而成的。

使用坐标轴创建图形的最简单方法是使用 `pyplot.subplots`。`pyplot.subplot` 可以创建具有所需坐标轴数量的子图。让我们使用 `plt.figure()` 函数创建一个空图形，如下所示。

```python
import matplotlib.pyplot as plt
fig = plt.figure()
plt.show()
```

图 3-10 显示了创建的空图形。

![图 3-10：空图形的 MATLAB 绘图](img/521757_1_En_3_Fig10_HTML.jpg)

一张 MATLAB 截图，显示了一个空图形 1，底部有 7 个选项：主页、左右箭头、四向箭头、缩放、调整和保存。

接下来，让我们向空图形添加坐标轴。

```python
import matplotlib.pyplot as plt
fig = plt.figure()
plt.plot([1,6,8,7])
plt.ylabel('some random numbers')
plt.show()
```

图 3-11 显示了输出结果。

![图 3-11：随机值的 MATLAB 绘图](img/521757_1_En_3_Fig11_HTML.jpg)

一张 MATLAB 截图，在 Y 轴上绘制了从 1 到 8 的随机值，X 轴从 0.0 到 3.0。曲线从 0.0 处的 1 开始，上升到 2.0 处的 8，然后下降到 3.0 处的 7。

上述代码使用 `plt.plot()` 绘制了一个包含四个值的列表。x 轴范围是 0–3，y 轴范围是 1–4。如果你提供一个值列表进行绘制，`Matplotlib` 会将其视为 y 值的序列，并自动为 x 生成值。由于 Python 的范围通常从 0 开始，x 轴的默认值也从 0 开始，并且其长度与 y 相同。因此，生成的 x 值为 `[0,1,2,3]`。`plt.ylabel()` 函数用于设置 y 轴的标签。类似地，`plt.xlabel()` 函数用于设置 x 轴标签。还可以指定 x 轴和 y 轴的值范围，以便在给定范围内绘制输出图形。这可以通过使用 `plt.xlim()` 和 `plt.ylim()` 来实现。可以使用 `plt.title()` 函数为图形添加标题。

以下是示例代码。

```python
Fig = plt.figure()
plt.title("Sample Plot")
plt.plot([1, 3, 3, 4, 8, 9])
plt.ylabel('some numbers')
plt.xlabel("Python Generated Numbers")
plt.xlim(-3,3)
plt.ylim(-4,4)
plt.show()
```

图 3-12 显示了输出结果。

![图 3-12：Python 生成数字的 MATLAB 绘图](img/521757_1_En_3_Fig12_HTML.jpg)

一张折线图截图，显示了一些数字与 Python 生成数字的关系。曲线从 0 处的 1 开始，上升到 1 处的 3，然后下降并上升到 3 处的 4。

这是上述代码的输出结果。x 轴和 y 轴标签已设置。使用 `xlim()`、`ylim()` 函数指定了 x 轴和 y 轴的范围。由于范围是从负数到正数，且值从 0 开始，因此图形相应地绘制了出来。

### 图形中的多个子图

整个图形可以分成两个或更多子图。`Matplotlib` 通过使用 `plt.subplot()` 简化了这一过程。也可以使用 `Matplotlib` 中 `Pyplot` 的 `axes` 函数生成子图。

以下是一个示例。

```python
import numpy as np
import matplotlib.pyplot as plt
x1 = np.linspace(0.0, 5.0)
x2 = np.linspace(0.0, 2.0)
y1 = np.cos(2 * np.pi * x1) * np.exp(-x1)
y2 = np.tan(2 * np.pi * x2)
plt.subplot(2, 1, 1)
plt.plot(x1, y1, 'o-')
plt.title('A tale of 2 subplots')
plt.ylabel('Damped oscillation')
plt.subplot(2, 1, 2)
plt.plot(x2, y2, '.-')
plt.xlabel('time (s)')
plt.ylabel('Undamped')
plt.show()
```

你将在单个图形中绘制两个子图。绘制图形需要四个列表值。`Pyplot` 将这些值作为列表获取并相应地进行绘制。`x1`、`x2`、`y1` 和 `y2` 是使用 `NumPy` 数组模块生成的一些值创建的列表。然后是 `plt.subplot(2,1,1)`。

`plt.subplot()` 有三个主要参数：`plt.subplot(int,int,int)`。默认值是 `plt.subplot(1,1,1)`。这三个整数分别是（行数，列数，索引）。子图占据一个具有 `nrows` 行和 `ncols` 列的网格中的索引位置。索引从左上角的 1 开始，向右递增。

`subplot(2,1,1)` 定义了两行，这意味着上下两个独立的图形将使用相同的单列分别绘制。它们有一个共同的图形标题和不同的 y 轴标签。

图 3-13 显示了输出结果。

![图 3-13：两个子图故事的 MATLAB 绘图](img/521757_1_En_3_Fig13_HTML.jpg)

一张关于两个子图的截图，分别显示了阻尼振荡和无阻尼振荡与时间的关系。两个图形都呈现出波动趋势。

### 创建多个图形的替代方法

也可以通过分别定义两个坐标轴来生成子图。

以下是一个示例。

```python
import numpy as np
import matplotlib.pyplot as plt
x1 = np.linspace(0.0, 5.0)
x2 = np.linspace(0.0, 2.0)
y1 = np.cos(2 * np.pi * x1) * np.exp(-x1)
y2 = np.tan(2 * np.pi * x2)
fig, (ax1, ax2) = plt.subplots(2, 1)
fig.suptitle('A tale of 2 subplots')
ax1.plot(x1, y1, 'o-')
ax1.set_ylabel('Damped oscillation')
ax2.plot(x2, y2, '.-')
ax2.set_xlabel('time (s)')
ax2.set_ylabel('Undamped')
plt.show()
```

输出结果与之前的方法相同；不过，这里使用了 Pyplot 的内置函数 `plt.subplot` 来创建多个子图。此外，还创建了一个空图形。使用 `plt.subplots` 创建了两个坐标轴——`ax1` 和 `ax2`。这些坐标轴的绘制是分开进行的。然后，执行其他操作，如设置标签和坐标轴范围。最后，使用 `plt.show()` 显示图形。

### 条形图

条形图最适合用于展示类别之间的比较。通常，条形的高度与其所代表的值成比例，可以水平或垂直绘制。图表的一个轴显示正在比较的特定类别，另一个轴表示离散值。

条形图用矩形条来呈现分类数据。每个条的高度或长度与其所代表的值成比例。在 Python 中，Matplotlib 允许你创建三种类型的条形图：分组条形图、堆叠条形图和水平条形图。

#### 分组柱状图

分组柱状图用于比较多个数据项，其中单一颜色代表所有集合中的特定系列。与基本柱状图一样，分组柱状图也有垂直和水平两种版本。

让我们看一个垂直分组柱状图的示例。

```python
import matplotlib.pyplot as plt
import numpy as np
labels = ['G1', 'G2', 'G3', 'G4', 'G5']
men_means = [20, 34, 30, 35, 27]
women_means = [25, 32, 34, 20, 25]
x = np.arange(len(labels))  # the label locations
width = 0.35  # the width of the bars
fig, ax = plt.subplots()
rects1 = ax.bar(x - width/2, men_means, width, label='Men')
rects2 = ax.bar(x + width/2, women_means, width, label='Women')
# Add some text for labels, title and custom x-axis tick labels, etc.
ax.set_ylabel('Scores')
ax.set_title('Scores by group and gender')
ax.set_xticks(x)
ax.set_xticklabels(labels)
ax.legend()
ax.bar_label(rects1, padding=3)
ax.bar_label(rects2, padding=3)
fig.tight_layout()
plt.show()
```

与其他程序一样，需要导入所需的模块。分组柱状图用于比较两个或多个元素。此处比较的是 `men_means` 和 `women_means` 列表。使用 `subplots` 创建一个带有 x 轴的空图形。由于此处比较两个列表，`rects1` 和 `rects2` 是将在图表中分别表示 `men_means` 和 `women_means` 列表数据的变量。绘制数据后，坐标轴和图形应以专业的方式呈现。因此，需要指定 x 轴和 y 轴的标签及范围。图 3-14 是带有图例的 MATLAB 分组柱状图。图例用于标识图表中用于区分不同数据组的视觉元素。图例有助于评估分组的效果。

![img/521757_1_En_3_Fig14_HTML.jpg](img/521757_1_En_3_Fig14_HTML.jpg)

一张 MATLAB 截图展示了男性与女性在 5 个组别中得分的双柱状图。第 4 组男性得分最高，为 35 分；第 3 组女性得分最高，为 34 分。

**图 3-14**

MATLAB 分组柱状图

图 3-14 显示了输出结果。

#### 堆叠柱状图

堆叠柱状图是一种使用条形来展示数据类别之间比较的图表，但它能够分解并比较整体的各个部分。图表中的每个条形代表一个整体，条形中的分段代表该整体的不同部分或类别。

示例如下。

```python
import matplotlib.pyplot as plt
labels = ['G1', 'G2', 'G3', 'G4', 'G5']
men_means = [25, 30, 34, 22, 20]
women_means = [30, 34, 31, 23, 25]
width = 0.35       # the width of the bars: can also be len(x) sequence
fig, ax = plt.subplots()
ax.bar(labels, men_means, width, label='Men')
ax.bar(labels, women_means, width,  bottom=men_means, label='Women')
ax.set_ylabel('Scores')
ax.set_title('Scores by group and gender')
ax.legend()
y_offset = -15
for bar in ax.patches:
    ax.text(
        # Put the text in the middle of each bar. get_x returns the start
        # so we add half the width to get to the middle.
        bar.get_x() + bar.get_width() / 2,
        # Vertically, add the height of the bar to the start of the bar,
        # along with the offset.
        bar.get_height() + bar.get_y() + y_offset,
        # This is actual value we'll show.
        round(bar.get_height()),
        # Center the labels and style them a bit.
        ha='center',
        color='w',
        weight='bold',
        size=8
    )
plt.show()
```

堆叠柱状图比较两个或多个类别或值，并在单个条形中使用不同颜色来表示每个类别。此处 `men_means` 和 `women_means` 是两个待比较的列表。该程序与分组柱状图类似，仅在 `ax.bar` 函数中有一处更改。第一个 `ax.bar` 表示 `men_means` 列表；第二个表示 `women_means` 列表，其中指定了 `bottom` 参数。`bottom` 是 `ax.bar` 函数的一个关键字参数，用于指定在堆叠中哪个类别应位于底部。在该条形中，`men_means` 位于底部，`women_means` 位于顶部。一个 `for` 循环语句用于在其对应的堆叠内部标记相应条形和类别的值。

图 3-15 显示了输出结果。

![img/521757_1_En_3_Fig15_HTML.jpg](img/521757_1_En_3_Fig15_HTML.jpg)

一张 MATLAB 截图展示了男性与女性在 5 个组别中得分的堆叠柱状图。第 3 组男性和第 2 组女性的总分最高，为 43 分。

**图 3-15**

MATLAB 堆叠柱状图

#### 水平柱状图

在此类型中，需要写明变量或数据类别。矩形条形在 y 轴上水平绘制，x 轴显示条形的长度，该长度等于数据中不同变量的值。

示例如下。

```python
import matplotlib.pyplot as plt
import numpy as np
fig, ax = plt.subplots()
# Example data
people = ('Tom', 'Jerry', 'Doraemon', 'ShinChan', 'Pokemon')
y_pos = np.arange(len(people))
performance = 3 + 10 * np.random.rand(len(people))
ax.barh(y_pos, performance, align='center')
ax.set_yticks(y_pos)
ax.set_yticklabels(people)
ax.invert_yaxis()  # labels read top-to-bottom
ax.set_xlabel('Performance')
ax.set_title('How fast do you want to go today?')
plt.show()
```

水平柱状图的实现很简单。创建图形和坐标轴。对于 y 轴，考虑了一个包含五个人的列表；对于 x 轴，随机生成值并存储在 `performance` 列表中。通常，`ax.bar()` 表示柱状图。但在此例中，`ax.barh()` 在 y 轴上绘制值。条形按给定的对齐方式定位在 y 位置。水平基线为左侧（默认值为 0）。然后 `plt.show()` 显示绘制的图形。

图 3-16 显示了输出结果。

![img/521757_1_En_3_Fig16_HTML.png](img/521757_1_En_3_Fig16_HTML.png)

一张 5 个人与表现对比的水平柱状图截图。所有值均为估算值。汤姆：10。冈瑟：9。快脚：6.5。杰瑞：4.2。兔八哥：3.5。

**图 3-16**

MATLAB 水平柱状图

### 散点图

散点图是一种使用笛卡尔坐标来显示一组数据中通常两个变量值的图形或数学图表。散点图主要用于观察和展示两个数值变量之间的关系。散点图中的点报告了单个数据点的值，以及将数据作为一个整体时呈现的模式。

示例如下。

```python
import matplotlib.pyplot as plt
x = [3,5,7,7,12,7,22,19,4,1,2,9,16]
y = [89,76,97,78,101,96,113,67,64,48,87,80,81]
plt.scatter(x, y)
plt.ylabel('Y')
plt.xlabel("X")
plt.title("Scatter Plot")
plt.show()
```

考虑两个长度相等且包含一些值的列表。使用 `plt.scatter(list1, list2)` 进行绘制，该函数将 x 和 y 的值绘制在相应的坐标上。指定标签和标题，然后使用 `plt.show()` 显示图形。

图 3-17 显示了输出结果。

![](img/521757_1_En_3_Fig17_HTML.jpg)

一张散点图截图，Y 轴值为 50 到 110 之间的随机数，X 轴值为 0 到 20。最高点绘制在 (24, 115) 处。值为估算值。

**图 3-17**

MATLAB 随机数散点图

#### 散点图自定义符号

使用自定义符号创建散点图。绘制图形时可以使用多种不同类型的符号。此处使用自定义椭圆符号在散点图中进行绘制。

示例如下。

```python
import matplotlib.pyplot as plt
import numpy as np
# unit area ellipse
rx, ry = 6., 3.
area = rx * ry * np.pi
theta = np.arange(0, 2 * np.pi + 0.01, 0.1)
verts = np.column_stack([rx / area * np.cos(theta), ry / area * np.sin(theta)])
x,  s = np.random.rand(2, 30)
s *= 10**2.
fig, ax = plt.subplots()
ax.scatter(x, s, marker=verts)
plt.show()
```

椭圆的面积固定，用于在图形中进行标记。定义了一个 `verts` 变量，其中存储了椭圆的尺寸信息，随后在 `ax.scatter()` 中通过 `marker=verts` 引用该变量。然后生成了两个包含随机值的列表——`x` 和 `s`——并在图中进行标记。

图 3-18 显示了输出结果。

![](img/521757_1_En_3_Fig18_HTML.jpg)

Y 轴取值范围为 0 到 80，X 轴取值范围为 0.0 到 0.8 的散点图。绘制的数据点呈椭圆形状。

图 3-18

使用自定义符号的 MATLAB 散点图

### 频谱表示

Matplotlib 也可用于频谱表示。信号是时间的函数，由一系列正弦分量表示。这些正弦分量具有不同的振幅、频率、相位和幅度。因此，绘制频率与正弦分量振幅及相位的关系图，就构成了信号的*频率谱*或频谱。离散时间信号的频率谱通过*快速傅里叶变换*（FFT）计算得出。

对周期函数进行傅里叶分析，是指提取一系列正弦和余弦函数。这种分析称为*傅里叶级数*。FFT 是一种将时间函数转换为频率函数的数学方法，对于时间相关现象非常有用。生成的频谱显示了给定输入信号的频率分量 [[9]](#521757_1_En_3_Chapter.xhtml#Par007)。

示例如下。

```python
import matplotlib.pyplot as plt
import numpy as np
np.random.seed(0)
dt = 0.01  # sampling interval
Fs = 1 / dt  # sampling frequency
t = np.arange(0, 10, dt)
# generate noise:
nse = np.random.randn(len(t))
r = np.exp(-t / 0.05)
cnse = np.convolve(nse, r) * dt
cnse = cnse[:len(t)]
s = 0.1 * np.sin(4 * np.pi * t) + cnse  # the signal
fig, axs = plt.subplots(nrows=3, ncols=2, figsize=(7, 7))
# plot time signal:
axs[0, 0].set_title("Signal")
axs[0, 0].plot(t, s, color='b')
axs[0, 0].set_xlabel("Time")
axs[0, 0].set_ylabel("Amplitude")
# plot different spectrum types:
axs[1, 0].set_title("Magnitude Spectrum")
axs[1, 0].magnitude_spectrum(s, Fs=Fs, color='r')
axs[1, 1].set_title("Log. Magnitude Spectrum")
axs[1, 1].magnitude_spectrum(s, Fs=Fs, scale='dB', color='k')
axs[2, 0].set_title("Phase Spectrum ")
axs[2, 0].phase_spectrum(s, Fs=Fs, color='m')
axs[2, 1].set_title("Angle Spectrum")
axs[2, 1].angle_spectrum(s, Fs=Fs, color='c')
axs[0, 1].remove()  # don't display empty ax
fig.tight_layout()
plt.show()
```

图 3-19 显示了输出结果。

![](img/521757_1_En_3_Fig19_HTML.png)

包含 5 个折线图的截图：信号图、幅度谱图、对数幅度谱图、相位谱图和角度谱图。所有图形均呈现波动趋势。

图 3-19

这些图形展示了正弦信号的不同频谱图

### 两个信号的相干性

在信号处理中，相干性是用于检验两个信号或数据之间关系的统计量。相干信号是指具有相同相位和频率的信号。相干函数根据频率分量来度量两个信号之间的相关性，因此它也是一种相关谱。

以下示例展示了如何使用 Python Matplotlib 绘制两个信号的相干性。

```python
import numpy as np
import matplotlib.pyplot as plt
# Fixing random state for reproducibility
np.random.seed(19680801)
dt = 0.01
t = np.arange(0, 30, dt)
nse1 = np.random.randn(len(t))                 # white noise 1
nse2 = np.random.randn(len(t))                 # white noise 2
# Two signals with a coherent part at 10Hz and a random part
s1 = np.sin(2 * np.pi * 10 * t) + nse1
s2 = np.tan(2 * np.pi * 10 * t) + nse2
fig, axs = plt.subplots(2, 1)
axs[0].plot(t, s1, t, s2)
axs[0].set_xlim(0, 2)
axs[0].set_xlabel('time')
axs[0].set_ylabel('s1 and s2')
axs[0].set_title('Two signals S1 and S2')
axs[0].grid(True)
cxy, f = axs[1].cohere(s1, s2, 256, 1\. / dt)
axs[1].set_ylabel('coherence')
fig.tight_layout()
plt.show()
```

使用 NumPy 模块获取随机值并形成数组。创建了两个信号，它们在 10 Hz 处具有相干部分，并包含随机部分，分别命名为 `s1` 和 `s2`。然后创建了一个包含两个子图的空白图形。接着，使用 Matplotlib 的 `cohere` 函数计算信号 `s1` 和 `s2` 之间的相干性。

Matplotlib 库的 `axes` 模块中的 `axes.cohere()` 函数用于绘制两个信号 `x` 和 `y` 之间的相干性。

相干性是归一化的互谱密度。

![](img/521757_1_En_3_Figo_HTML.png)

C 下标 x y 等于 P 下标 x y 的模平方除以 P 下标 x x 乘以 P 下标 y y。

图 3-20 显示了输出结果。

![](img/521757_1_En_3_Fig20_HTML.jpg)

包含 2 个折线图的截图。1. `s1` 和 `s2` 随时间变化图，呈现波动趋势。2. 相干性随频率变化图，呈现波动趋势，在频率 48 处达到峰值 0.38。

图 3-20

两个信号的相干性

### 互相关图

互相关是一种度量，用于追踪两组或多组时间序列数据相对于彼此的移动情况。它比较多个时间序列，确定它们彼此匹配的程度以及最佳匹配发生的位置。它也被称为*滑动点积*或*滑动内积*。时间序列数据的相关系数范围是从 –1 到 +1。互相关值越接近 1，这些数据集越有可能完全相同。

示例如下。

```python
import matplotlib.pyplot as plt
import numpy as np
# Fixing random state for reproducibility
np.random.seed(196)
x, y = np.random.randn(2, 100)
fig, ax1 = plt.subplots()
ax1.xcorr(x, y, usevlines=True, maxlags=25, normed=True, lw=2)
ax1.set_title("Cross-Correlation")
ax1.set_xlabel("X values")
ax1.set_ylabel("Y values")
ax1.grid(True)
plt.show()
```

像往常一样，创建了两个包含随机值的样本列表。然后创建了图形和坐标轴。接着，使用 `ax1.xcorr()` 以特殊方式绘制两个列表的值。`Axes.xcorr()` 函数绘制 `x` 和 `y` 之间的相关性。最后，设置标签和标题，并使用 `plt.show()` 显示图形。

图 3-21 显示了输出结果。

![](img/521757_1_En_3_Fig21_HTML.jpg)

截图展示了随机 y 值和 x 值的互相关条形图。图形呈现波动趋势。

图 3-21

互相关图

### 自相关图

自相关是衡量给定时间序列与其在不同时间间隔上的滞后版本之间相似度的数学表示。在离散时间情况下，自相关有时被称为*序列相关*，它是信号与其延迟副本作为延迟函数的相关性。

示例如下。

```python
import matplotlib.pyplot as plt
import numpy as np
# Fixing random state for reproducibility
np.random.seed(200)
x, y = np.random.randn(2, 100)
fig, ax1 = plt.subplots()
ax1.acorr(x, usevlines=True, normed=True, maxlags=25, lw=2)
ax1.set_title("Auto-Correlation")
ax1.set_xlabel("X values")
ax1.set_ylabel("Y values")
ax1.grid(True)
plt.show()
```

图 3-22 显示了输出结果。

![](img/521757_1_En_3_Fig22_HTML.jpg)

截图展示了一个针对随机 y 值和 x 值的自相关条形图。在右下角，x 值为 22.18，y 值为 0.531。最高的条形值在 0 处为 1.0。

图 3-22

自相关图

### 以不同单位更改图形尺寸

可以使用 `plt.figure(figsize=(x,y))` 函数更改或设置图形的尺寸为特定值，其中 `x`, `y` 是以英寸为单位的尺寸度量，这是默认单位。图形尺寸可以以下列单位给出。

*   英寸（默认）

*   厘米

*   像素

将基于厘米的数字乘以从厘米到英寸的转换因子，即可得到正确的数字。将转换因子命名为 `cm`，使得转换看起来几乎像在数字后附加了一个单位，可读性很好。类似地，也可以使用从像素的转换。

示例如下。

```python
import matplotlib.pyplot as plt
text_kwargs = dict(ha='center', va='center', fontsize=28, color='m')
plt.subplots(figsize=(6, 2))
plt.text(0.5, 0.5, '6 inches x 2 inches', **text_kwargs)
cm = 1/2.54  # centimeters in inches
plt.subplots(figsize=(15*cm, 5*cm))
plt.text(0.5, 0.5, '15cm x 5cm', **text_kwargs)
px = 1/plt.rcParams['figure.dpi']  # pixel in inches
plt.subplots(figsize=(600*px, 200*px))
plt.text(0.5, 0.5, '600px x 200px', **text_kwargs)
plt.show()
```

图 3-23 显示了输出结果。

![](img/521757_1_En_3_Fig23_HTML.jpg)

截图展示了一组 3 个具有不同单位图形尺寸的图表。1. 20 厘米 x 5 厘米。2. 6 英寸 x 2 英寸。3. 600 像素 x 200 像素。

图 3-23

以不同单位更改图形尺寸

### 双轴刻度

在同一坐标轴上绘制两个图，但左右刻度不同。诀窍是使用共享同一 x 轴的两个坐标轴。由于这两个坐标轴是独立的，你可以根据需要分别使用 `matplotlib.ticker` 的格式化器和定位器。此类坐标轴通过调用 `Axes.twinx` 方法生成。同样，`Axes.twiny` 可用于生成共享 *y* 轴但具有不同顶部和底部刻度的坐标轴。

示例如下。

```python
import numpy as np
import matplotlib.pyplot as plt
# Create some mock data
t = np.arange(0.01, 10.0, 0.01)
data1 = np.exp(t)
data2 = np.cos(2 * np.pi * t)
fig, ax1 = plt.subplots()
plt.title("Plots with different scale")
color = 'tab:red'
ax1.set_xlabel('time (s)')
ax1.set_ylabel('exp', color=color)
ax1.plot(t, data1, color=color)
ax1.tick_params(axis='y', labelcolor=color)
ax2 = ax1.twinx()  # instantiate a second axes that shares the same x-axis
color = 'tab:blue'
ax2.set_ylabel('sin', color=color)  # we already handled the x-label with ax1
ax2.plot(t, data2, color=color)
ax2.tick_params(axis='y', labelcolor=color)
fig.tight_layout()  # otherwise the right y-label is slightly clipped
plt.show()
```

使用 `np.array` 创建了两个数据列表。然后创建了两个子图，并将数据列表绘制在同一图形中，用不同颜色标识两个图形。最后使用 `plt.show()` 将紧凑布局显示为图形。

图 3-24 显示了输出结果。

![](img/521757_1_En_3_Fig24_HTML.jpg)

一张具有不同刻度的折线图截图。它展示了 `exp` 和 `sin` 随时间的变化。`sin` 呈现波动趋势，`exp` 呈现上升趋势。

图 3-24

具有不同刻度的图形

### 饼图

饼图是一种被分割成扇区以说明数值比例的圆形统计图形。在饼图中，每个扇区的弧长与其所代表的数量成正比。虽然它的命名源于其类似于被切开的馅饼，但其呈现方式有多种变化。

饼图在商业界和大众媒体中被广泛使用。它们也受到了批评，许多专家建议避免使用，因为研究表明，很难比较给定饼图的不同部分或不同饼图之间的数据。在大多数情况下，饼图可以被其他图表替代，例如条形图、箱线图和点图。

Matplotlib API 有一个 `pie()` 函数，用于生成表示数组中数据的饼图。每个楔形块的面积比例由 `x/sum(x)` 给出。

如果 `sum(x) < 1`，则直接使用 `x` 的值作为面积比例，数组不会被归一化。

以下是一个示例程序。

```
import matplotlib.pyplot as plt
# Pie chart, where the slices will be plotted counter-clockwise:
labels = 'Chemistry', 'Social', 'Maths', 'Physics'
sizes = [10, 35, 43, 12]
explode = (0, 0.1, 0, 0)  # only "explode" the 2nd slice (i.e. 'Hogs')
fig1, ax1 = plt.subplots()
ax1.pie(sizes, explode=explode, labels=labels, autopct='%1.1f%%', shadow=True, startangle=90)
ax1.axis('equal')  # Equal aspect ratio ensures that pie is drawn as a circle.
plt.show()
```

图 3-25 显示了输出结果。

![](img/521757_1_En_3_Fig25_HTML.jpg)

一张显示 4 个科目百分比数值的饼图截图。数学，42.0%。社会科学，35.0%。物理，12.0%。化学，10.0%。

图 3-25

饼图的 MATLAB 绘图

#### 嵌套饼图

在这种情况下，`pie` 函数接收对应于组内计数的值。首先，让我们生成一些对应于三个组的模拟数据。在内圈中，将每个数字视为属于其自己的组。在外圈中，将它们绘制为其原始三个组的成员。

以下是一个示例程序。

```
import matplotlib.pyplot as plt
import numpy as np
fig, ax = plt.subplots()
size = 0.3
vals = np.array([[55., 37.], [32., 45.], [24., 15.]])
cmap = plt.get_cmap("tab20c")
outer_colors = cmap(np.arange(3)*4)
inner_colors = cmap([1, 2, 5, 6, 9, 10])
ax.pie(vals.sum(axis=1), radius=1, colors=outer_colors, wedgeprops=dict(width=size, edgecolor='w'))
ax.pie(vals.flatten(), radius=1-size, colors=inner_colors, wedgeprops=dict(width=size, edgecolor='w'))
ax.set(aspect="equal", title='Pie plot with `ax.pie`')
plt.show()
```

图 3-26 显示了输出结果。

![](img/521757_1_En_3_Fig26_HTML.jpg)

一张嵌套饼图的截图，底部有 7 个选项。主页、左箭头和右箭头、四向箭头、缩放、调整和保存图标。

图 3-26

饼图的 MATLAB 绘图

#### 为饼图和环形图添加标签

环形图是饼图的一种变体。它的中心有一个孔，并且将类别显示为弧形而非扇形。这两种图表都能让人一眼就轻松理解部分与整体的关系。首先，你需要定义导入并创建一个包含子图的图形。

从饼图开始，我们来创建数据以及一个对应的标签列表。

为 `autopct` 参数提供一个函数，该函数通过显示绝对值来扩展自动百分比标签功能。绝对值是根据相对数据和所有值的已知总和计算得出的。

以下是一个为饼图添加标签的程序。

```
import numpy as np
import matplotlib.pyplot as plt
fig, ax = plt.subplots(figsize=(6, 3), subplot_kw=dict(aspect="equal"))
recipe = ["200 g Ice-cream",
"80 g sugar",
"100 g Cheese",
"250 g milk",
"100 g water"]
data = [float(x.split()[0]) for x in recipe]
ingredients = [x.split()[-1] for x in recipe]
def func(pct, allvals):
absolute = int(round(pct/100.*np.sum(allvals)))
return "{:.1f}%\n({:d} g)".format(pct, absolute)
wedges, texts, autotexts = ax.pie(data, autopct=lambda pct: func(pct, data), textprops=dict(color="w"))
ax.legend(wedges, ingredients,
title="Ingredients",
loc="center left",
bbox_to_anchor=(1, 0, 0.5, 1))
plt.setp(autotexts, size=8, weight="bold")
ax.set_title("Matplotlib bakery: A pie")
plt.show()
```

图 3-27 显示了输出结果。

![](img/521757_1_En_3_Fig27_HTML.jpg)

一张饼图的截图，显示了烘焙原料的百分比数值。牛奶，34.2%。冰淇淋，27.4%。奶酪和水，13.7%。糖，11%。

图 3-27

饼图的 MATLAB 绘图

以下是一个为环形图添加标签的程序。

```
import numpy as np
import matplotlib.pyplot as plt
fig, ax = plt.subplots(figsize=(6, 3), subplot_kw=dict(aspect="equal"))
recipe = ["200 g flour", "80 g sugar", "100 g butter", "250 g milk", "100 g berries"]
data = [float(x.split()[0]) for x in recipe]
ingredients = [x.split()[-1] for x in recipe]
def func(pct, allvals):
absolute = int(round(pct/100.*np.sum(allvals)))
return "{:.1f}%\n({:d} g)".format(pct, absolute)
wedges, texts, autotexts = ax.pie(data, autopct=lambda pct: func(pct, data), textprops=dict(color="w"))
ax.legend(wedges, ingredients,
title="Ingredients",
loc="center left",
bbox_to_anchor=(1, 0, 0.5, 1))
plt.setp(autotexts, size=8, weight="bold")
ax.set_title("Matplotlib bakery: A pie")
plt.show()
```

图 3-28 显示了输出结果。

![](img/521757_1_En_3_Fig28_HTML.jpg)

一张环形饼图展示了烘焙食谱中使用的原料数量。糖，80 克。面粉，200 克。凝乳，60 毫升。酵母，半包。牛奶，120 毫升。黄油，100 克。鸡蛋，1 个。

图 3-28

环形饼图的 MATLAB 绘图

## 样式表

网页样式表是一种在网页设计中实现表现与内容分离的形式，其中网页的标记包含页面的语义内容和结构，但不定义其视觉布局。样式表有很多种，这里将介绍其中的两种。

### FiveThirtyEight 样式表

FiveThirtyEight，有时写作 538，是一个专注于民调分析、政治、经济和体育博客的美国网站。

以下是一个示例程序。

```
import matplotlib.pyplot as plt
import numpy as np
plt.style.use('fivethirtyeight')
x = np.linspace(0, 10)
np.random.seed(240)
fig, ax = plt.subplots()
ax.plot(x, np.sin(x) + x + np.random.randn(50))
ax.plot(x, np.sin(x) + 8.0 * x + np.random.randn(50))
ax.plot(x, np.sin(x) + 4 * x + np.random.randn(50))
ax.plot(x, np.sin(x) - 8.0 * x + np.random.randn(50))
ax.plot(x, np.sin(x) - 4 * x + np.random.randn(50))
ax.plot(x, np.sin(x) + np.random.randn(50))
ax.set_title("'fivethirtyeight' style sheet")
plt.show()
```

图 3-29 显示了输出结果。

![](img/521757_1_En_3_Fig29_HTML.jpg)

一张 FiveThirtyEight 样式表折线图的截图。Y 轴数值范围从 -80 到 80，X 轴数值范围从 0 到 10。6 条曲线从 0 点开始，其中 3 条曲线下降，3 条曲线上升。

图 3-29

FiveThirtyEight 样式表的 MATLAB 绘图

### Solarized Light 样式表

Solarized Light 样式表是另一种用于绘制带有随机线条的数值的图表。

以下是一个示例程序。

```
import matplotlib.pyplot as plt
import numpy as np
np.random.seed(420)
x = np.linspace(0, 10)
with plt.style.context('Solarize_Light2'):
    plt.plot(x, np.sin(x) + x + np.random.randn(50))
    plt.plot(x, np.sin(x) + 2 * x + np.random.randn(50))
    plt.plot(x, np.sin(x) + 3 * x + np.random.randn(50))
    plt.plot(x, np.sin(x) + 4 + np.random.randn(50))
    plt.plot(x, np.sin(x) + 5 * x + np.random.randn(50))
    plt.plot(x, np.sin(x) + 6 * x + np.random.randn(50))
    plt.plot(x, np.sin(x) + 7 * x + np.random.randn(50))
    plt.plot(x, np.sin(x) + 8 * x + np.random.randn(50))
    # Number of accent colors in the color scheme
    plt.title('8 Random Lines - Line')
    plt.xlabel('x label', fontsize=14)
    plt.ylabel('y label', fontsize=14)
    plt.show()
```

图 3-30 显示了输出结果。

![](img/521757_1_En_3_Fig30_HTML.jpg)

一张显示 Y 值与 X 值之间 8 条随机线条的折线图截图。所有曲线都从 0 点开始并上升。

图 3-30

Solarized Light 样式表的 MATLAB 绘图

## 3D 图形

一个*三维空间*是一种几何设置，其中需要三个值来确定一个元素的位置。这是术语*维度*的非正式含义。在几何学中，三维形状可以定义为一个具有三个维度（长度、宽度和高度）的立体图形、物体或形状。

### 在 3D 图上绘制 2D 数据

以下是一个示例程序。

```
import numpy as np
import matplotlib.pyplot as plt
ax = plt.figure().add_subplot(projection='3d')
# Plot a sin curve using the x and y axes.
x = np.linspace(0, 1, 100)
y = np.cos(x * 2 * np.pi) / 2 + 0.5
ax.plot(x, y, zs=0, zdir='z', label='curve in (x, y)')
# Plot scatterplot data (20 2D points per colour) on the x and z axes.
colors = ('r', 'm', 'c', 'k')
# Fixing random state for reproducibility
np.random.seed(240)
x = np.random.sample(20 * len(colors))
y = np.random.sample(20 * len(colors))
c_list = []
for c in colors:
    c_list.extend([c] * 20)
# By using zdir='y', the y value of these points is fixed to the zs value 0
# and the (x, y) points are plotted on the x and z axes.
ax.scatter(x, y, zs=0, zdir='y', c=c_list, label='points in (x, z)')
# Make legend, set axes limits and labels
ax.legend()
ax.set_xlim(0, 1)
ax.set_ylim(0, 1)
ax.set_zlim(0, 1)
ax.set_xlabel('X')
ax.set_ylabel('Y')
ax.set_zlabel('Z')
# Customize the view angle so it's easier to see that the scatter points lie
# on the plane y=0
ax.view_init(elev=20., azim=-35)
plt.show()
```

图 3-31 显示了输出结果。

![](img/521757_1_En_3_Fig31_HTML.jpg)

一张截图展示了一个三维图形。曲线沿 x 轴和 y 轴绘制，点则沿 x 轴和 z 轴绘制。

图 3-31

3D 图形的 MATLAB 绘图

### 在不同平面中创建二维条形图

以下是一个示例程序。

```
import matplotlib.pyplot as plt
import numpy as np
# Fixing random state for reproducibility
np.random.seed(240)
fig = plt.figure()
ax = fig.add_subplot(projection='3d')
colors = ['r', 'm', 'c', 'y']
yticks = [3, 2, 1, 0]
for c, k in zip(colors, yticks):
    # Generate the random data for the y=k 'layer'.
    xs = np.arange(20)
    ys = np.random.rand(20)
    # You can provide either a single color or an array with the same length as
    # xs and ys. To demonstrate this, we color the first bar of each set cyan.
    cs = [c] * len(xs)
    cs[0] = 'c'
    # Plot the bar graph given by xs and ys on the plane y=k with 80% opacity.
    ax.bar(xs, ys, zs=k, zdir='y', color=cs, alpha=0.8)
ax.set_xlabel('X')
ax.set_ylabel('Y')
ax.set_zlabel('Z')
# On the y axis let's only label the discrete values that we have data for.
ax.set_yticks(yticks)
plt.show()
```

图 3-32 展示了输出结果。

![](img/521757_1_En_3_Fig32_HTML.jpg)

二维条形图的截图。沿 x、y、z 三个坐标轴绘制了 4 组条形。

图 3-32

二维图形的 MATLAB 绘图

### 创建二维数据的三维直方图

以下是一个示例程序。

```python
import matplotlib.pyplot as plt
import numpy as np
# Fixing random state for reproducibility
np.random.seed(240)
fig = plt.figure()
ax = fig.add_subplot(projection='3d')
x, y = np.random.rand(2, 100) * 5
hist, xedges, yedges = np.histogram2d(x, y, bins=4, range=[[0, 4], [0, 4]])
# Construct arrays for the anchor positions of the 16
bars.xpos, ypos = np.meshgrid(xedges[:-1] + 0.25, yedges[:-1] + 0.25, indexing="ij")
xpos = xpos.ravel()
ypos = ypos.ravel()
zpos = 0
# Construct arrays with the dimensions for the 16 bars.
dx = dy = 0.5 * np.ones_like(zpos)
dz = hist.ravel()
ax.bar3d(xpos, ypos, zpos, dx, dy, dz, zsort='average')
plt.show()
```

图 3-33 展示了输出结果。

![图 3-33](img/521757_1_En_3_Fig33_HTML.jpg)

截图展示了一个二维数据的三维直方图。Y 轴和 X 轴的范围为 0.5 到 3.5，Z 轴的范围为 0 到 7。

图 3-33

二维数据三维直方图的 MATLAB 绘图

### 三维曲面

以下是一个示例程序。

```python
import matplotlib.pyplot as plt
from matplotlib import cm
from matplotlib.ticker import LinearLocator
import numpy as np
fig, ax = plt.subplots(subplot_kw={"projection": "3d"})
# Make data.
X = np.arange(-5, 5, 0.25)
Y = np.arange(-5, 5, 0.25)
X, Y = np.meshgrid(X, Y)
R = np.sqrt(X**2 + Y**2)
Z = np.cos(R)
# Plot the surface.
surf = ax.plot_surface(X, Y, Z, cmap=cm.coolwarm, linewidth=0, antialiased=False)
# Customize the z axis.
ax.set_zlim(-1.01, 1.01)
ax.zaxis.set_major_locator(LinearLocator(10))
# A StrMethodFormatter is used automatically
ax.zaxis.set_major_formatter('{x:.02f}')
# Add a color bar which maps values to colors.
fig.colorbar(surf, shrink=0.5, aspect=5)
plt.show()
```

图 3-34 展示了输出结果。

![图 3-34](img/521757_1_En_3_Fig34_HTML.jpg)

截图展示了一个三维曲面 MATLAB 绘图。Y 轴和 X 轴的范围为 -4 到 4，Z 轴的范围为 -1.01 到 1.01，右侧带有颜色指示条。

图 3-34

三维曲面的 MATLAB 绘图

## 动画

Matplotlib 具有非常特殊的动画功能。在 Matplotlib 中制作实时动画最简单的方法是使用 `Animation` 类。

### 实时折线图

在这个 Matplotlib 动画函数中，提供了一个示例，展示如何创建能够随着数据源更新而实时更新其绘图的图表。你可能希望将其用于绘制实时股票价格，或者你的计算机连接了一个传感器，并且你想要显示实时的传感器数据。为此，你可以使用 Matplotlib 的动画功能。

以下是一个示例。

```python
import matplotlib.pyplot as plt
import matplotlib.animation as animation
from matplotlib import style
style.use('fivethirtyeight')
fig = plt.figure()
ax1 = fig.add_subplot(1,1,1)
def animate(i):
graph_data = open('example.txt','r').read()
lines = graph_data.split('\n')
xs = []
ys = []
for line in lines:
if len(line) > 1:
x, y = line.split(',')
xs.append(float(x))
ys.append(float(y))
ax1.clear()
ax1.plot(xs, ys)
ani = animation.FuncAnimation(fig, animate, interval=1000)
plt.show()
```

这里，唯一的新导入是 `matplotlib.animation as animation`。这个模块允许你对图形进行动画处理。在 `animate` 函数中，你构建数据，然后在图形中绘制它。一个名为 `example.txt` 的记事本文件包含以下数据。

```
[(1,6),(2,3),(3,4),(4,7),(5,2),(6,9),(7,5),(8,9),(9,1),(10,3)]
```

这些数据存储在记事本中，并实时更新。图形相应地绘制其点。

这就是 Matplotlib 中 `animate` 函数的功能。

图 3-35 展示了输出结果。

![图 3-35](img/521757_1_En_3_Fig35_HTML.jpg)

一个折线图，Y 轴值为 1 到 9，X 轴值为 2 到 10。曲线从 1 处的 6 开始，然后在 6 处达到峰值 9，在 8 处也达到峰值。

图 3-35

实时折线图的 MATLAB 绘图

这些值会从 `example.txt` 文件中更新，图形会根据 x 轴移动。

### 示波器实时显示

示波器用于测试并显示电压信号，将其呈现为波形图，即电压随时间变化的可视化表示。信号被绘制在图表上，展示其变化过程。垂直（y）轴代表电压测量值，水平（x）轴代表时间。示波器最大的优势之一在于能够提供实时分析。这意味着一旦将设备连接到电源，就能立即获得正确的读数。这种示波器图表可以使用 Matplotlib 实现 [[10]](#521757_1_En_3_Chapter.xhtml#Par008)。

以下是具体实现代码。

```
import numpy as np
from matplotlib.lines import Line2D
import matplotlib.pyplot as plt
import matplotlib.animation as animation
from IPython import display

class Scope:
    def __init__(self, ax, maxt=2, dt=0.02):
        self.ax = ax
        self.dt = dt
        self.maxt = maxt
        self.tdata = [0]
        self.ydata = [0]
        self.line = Line2D(self.tdata, self.ydata)
        self.ax.add_line(self.line)
        self.ax.set_ylim(-.1, 1.1)
        self.ax.set_xlim(0, self.maxt)
        self.ax.set_xlabel("Time in secs")
        self.ax.set_ylabel("Voltage")
        self.ax.set_title("Live Oscilloscope")

    def update(self, y):
        lastt = self.tdata[-1]
        if lastt > self.tdata[0] + self.maxt:  # reset the arrays
            self.tdata = [self.tdata[-1]]
            self.ydata = [self.ydata[-1]]
            self.ax.set_xlim(self.tdata[0], self.tdata[0] + self.maxt)
            self.ax.figure.canvas.draw()
        t = self.tdata[-1] + self.dt
        self.tdata.append(t)
        self.ydata.append(y)
        self.line.set_data(self.tdata, self.ydata)
        return self.line,

def emitter(p=0.1):
    """Return a random value in [0, 1) with probability p, else 0."""
    while True:
        v = np.random.rand(1)
        if v > p:
            yield 0.
        else:
            yield np.random.rand(1)

# Fixing random state for reproducibility
np.random.seed(240 // 10)
fig, ax = plt.subplots()
scope = Scope(ax)
# pass a generator in "emitter" to produce data for the update func
ani = animation.FuncAnimation(fig, scope.update, emitter, interval=50, blit=True)
plt.show()
```

整个程序分为两部分：主程序部分和类部分，类中定义了几个子函数。

`Scope` 类中包含两个函数：`__init__` 和 `update`。`__init__` 函数是主函数，在其中创建子图，并定义 x、y 轴的范围和标签。

`update` 函数在动画中扮演着重要角色。它根据 `emitter` 函数生成的传入值，相应地绘制图表。

图 3-36 展示了输出结果。

![img/521757_1_En_3_Fig36_HTML.jpg](img/521757_1_En_3_Fig36_HTML.jpg)

这张截图展示了实时示波器电压随时间（秒）变化的折线图。曲线呈现波动趋势，最高峰值出现在 3.00 秒时，电压为 0.98。

图 3-36

实时示波器图表的 MATLAB 绘制结果

图表中的数值会实时更新，并且由于 x 轴限制被设定为特定值，坐标轴也会随之更新。

因此，借助 Python 的 Matplotlib 库，我们创建并解释了许多类型的图表。Matplotlib 是一个 Python 绘图包，可以轻松地根据存储在列表、NumPy 数组和 pandas 数据框等各种数据结构中的数据，创建二维和三维图形。`matplotlib.pyplot` 是一个函数集合，它使 Matplotlib 能够像 MATLAB 一样工作。每个 Pyplot 函数都会对图形进行修改（例如，创建图形、在图形中创建绘图区域、在绘图区域中绘制线条、用标签装饰图形等）。