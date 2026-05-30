# 9. 水质传感器编程

## 引言

水质 [[1]](#521757_1_En_9_Chapter.xhtml#Par14) 主要由各种水质参数决定，例如以下参数。

*   pH 值
*   溶解氧
*   浊度
*   盐度
*   总溶解固体
*   水温

图 9-1 展示了一个 pH 传感器。

![图 9-1：一款笔形 pH 传感器，带有适用于 Arduino 的方形模拟输出接口。](img/521757_1_En_9_Fig1_HTML.png)

表 9-1 提供了 pH 传感器的规格参数。

表 9-1 pH 传感器规格

| 测量范围：0 至 14.00 pH |
| --- |
| 灵敏度：0.002 pH |
| 稳定性：每 24 小时 0.02 pH，非累积性 |
| 接液材质：PEEK、陶瓷、钛、玻璃、氟橡胶、EDPM |
| （可选：316 不锈钢，带 316SS 外壳） |
| 温度补偿：Pt1000 RTD |
| 传感器电缆：6 芯（使用 5 芯）加 2 层屏蔽，标准长度 15 英尺（4.6 米） |
| 温度范围：–5°C 至 +95°C（23°F 至 203°F） |
| 压力范围：0 至 100 psig |
| 最大流速：每秒 10 英尺（3 米） |
| 传输距离：3,000 英尺（914 米） |
| 传感器外壳选项：1 英寸 NPT 可转换式、1¼英寸插入式、1½英寸或 2 英寸卫生型 |
| 重量：1 磅（0.45 千克） |

表 9-1 中列出的参数 [[2]](#521757_1_En_9_Chapter.xhtml#Par15) 的最佳水平，能使水更适合饮用及其他用途。

理想的饮用水条件列于表 9-2 中。

表 9-2 饮用水水质参数

| 序号 | 参数 | 饮用水标准 IS 10500 : 2012 |
| --- | --- | --- |
|  |  | 允许限值 | 最大限值 |
| 1 | 气味 | 可接受 | 可接受 |
| 2 | 味道 | 可接受 | 可接受 |
| 3 | pH 值 | 6.5 至 8.5 | 无放宽 |
| 4 | 总溶解固体 (mg/l) | 500 | 2000 |
| 5 | 硬度 (以 CaCO3 计) (mg/l) | 200 | 600 |
| 6 | 碱度 (以 CaCO3 计) (mg/l) | 200 | 600 |
| 7 | 硝酸盐 (mg/l) | 45 | 无放宽 |
| 8 | 硫酸盐 (mg/l) | 200 | 400 |
| 9 | 氟化物 (mg/l) | 1 | 1.5 |
| 10 | 氯化物 (mg/l) | 250 | 1000 |
| 11 | 浊度 (NTU) | 5 | 10 |
| 12 | 砷 (mg/l) | 0.01 | 0.05 |
| 13 | 铜 (mg/l) | 0.05 | 1.5 |
| 14 | 镉 (mg/l) | 0.003 | 无放宽 |
| 15 | 铬 (mg/l) | 0.05 | 无放宽 |
| 16 | 铅 (mg/l) | 0.01 | 无放宽 |
| 17 | 铁 (mg/l) | 0.3 | 无放宽 |
| 18 | 锌 (mg/l) | 5 | 15 |
| 19 | 粪大肠菌群 (cfu) | 0 | 0 |
| 20 | 大肠杆菌 (cfu) | 0 | 0 |

*(来源：* [`iitk.ac.in/iwd/wq/drinkingwater.htm`](http://iitk.ac.in/iwd/wq/drinkingwater.htm) *)*

适用于灌溉目的的水质参数列于表 9-3 中。

表 9-3 灌溉水质参数

| -![](img/521757_1_En_9_Figa_HTML.gif)一个 5 列 10 行的表格。 |
| --- |

图 9-2 展示了一个可通过 Arduino 及其他单板计算机读取的溶解氧传感器。

![图 9-2：一端为笔形氧气传感器，另一端为连接电缆的模拟输出接口。](img/521757_1_En_9_Fig2_HTML.jpg)

![图 9-3：一款三线防水数字温度传感器，标签为 G N D、V d d 和 data。](img/521757_1_En_9_Fig3_HTML.png)

![图 9-4：一个圆形 Grove 浊度传感器，通过电缆连接模拟输出接口。](img/521757_1_En_9_Fig4_HTML.jpg)

![图 9-5：一款方形 TDS 传感器，两端均连接电缆。](img/521757_1_En_9_Fig5_HTML.jpg)

通过 Arduino 使用传感器监测水的重要参数，在表 9-4 中进行了讨论。

表 9-5 展示了水质传感器与树莓派及其他基于 Python 的单板计算机的接口连接。

表 9-5 基于 Python 的水质传感器接口

| 传感器 | Python 代码 |
| --- | --- |
| pH | `import json, time, conf`<br>`from boltiot import Bolt, Sms #从 boltiot 库导入 Sms 和 Bolt 类`<br>`value1 = 0`<br>`value2 = 6.5`<br>`value3 = 7.5`<br>`value4 = 14`<br>`mybolt = Bolt(conf.API_KEY, conf.DEVICE_ID) #创建对象以获取数据`<br>`sms = Sms(conf.SID, conf.AUTH_TOKEN, conf.TO_NUMBER, conf.FROM_NUMBER) #创建对象以发送短信`<br>`response = mybolt.serialRead('10')`<br>`print response`<br>`while True:`<br>`    print("读取传感器数值")`<br>`    response = mybolt.serialRead('10') #从 Arduino 获取数值`<br>`    data = json.loads(response)`<br>`    ph_value = data['value'].rstrip()`<br>`    print("pH 值为:"+str(data['value']))`<br>`try:`<br>`    if ph_value > value1 and ph_value < value2:`<br>`        print("正在请求发送短信")`<br>`        response = sms.send_sms("液体呈酸性。液体 pH 值为:"+str(ph_value))`<br>`        print("收到响应:"+ste(response.status))`<br>`    elif ph_value > value2 and ph_value < value3:`<br>`        print("正在请求发送短信")`<br>`        response = sms.send_sms("液体呈中性。液体 pH 值为:"+str(ph_value))`<br>`        print("收到响应:"+ste(response.status))`<br>`    elif ph_value > value3 and ph_value < value4:`<br>`        print("正在请求发送短信")`<br>`        response = sms.send_sms("液体呈碱性。液体 pH 值为:"+str(ph_value))`<br>`        print("收到响应:"+ste(response.status))`<br>`except Exception as e:`<br>`    print("发生错误：详情如下")`<br>`    print(e)`<br>`time.sleep(100) #每 100 秒读取一次传感器数值` |
| 溶解氧 |  |
| 浊度 | `import time`<br>`import board`<br>`import busio`<br>`import adafruit_ads1x15.ads1015 as ADS`<br>`from adafruit_ads1x15.analog_in import AnalogIn`<br>`# 创建 I2C 总线`<br>`i2c = busio.I2C(board.SCL, board.SDA)`<br>`# 使用 I2C 总线创建 ADC 对象`<br>`ads = ADS.ADS1015(i2c)`<br>`# 在通道 0 上创建单端输入`<br>`chan = AnalogIn(ads, ADS.P0)`<br>`# 在通道 0 和 1 之间创建差分输入`<br>`# chan = AnalogIn(ads, ADS.P0, ADS.P1)`<br>`print("{:>5}\t{:>5}".format("raw","v"))`<br>`while True:`<br>`    print("{:>5}\t{:>5.3f}".format(chan.value, chan.voltage))`<br>`    time.sleep(0.5)` |
| 盐度 |  |

# 总溶解固体

```python
import math
import sys
import time
from grove.adc import ADC

class GroveTDS:
    def __init__(self, channel):
        self.channel = channel
        self.adc = ADC()

    @property
    def TDS(self):
        value = self.adc.read(self.channel)
        if value != 0:
            voltage = value*5/1024.0
            tdsValue = (133.42/voltage*voltage*voltage-255.86*voltage*voltage+857.39*voltage)*0.5
            return tdsValue
        else:
            return 0
```

```python
Grove = GroveTDS

def main():
    if len(sys.argv) < 2:
        print('用法: {} adc_channel'.format(sys.argv[0]))
        sys.exit(1)
    sensor = GroveTDS(int(sys.argv[1]))
    print('正在检测总溶解固体...')
    while True:
        print('总溶解固体值: {0}'.format(sensor.TDS))
        time.sleep(1)

if __name__ == '__main__':
    main()
```

# 温度

```python
import serial
import re
import csv
import numpy as np
import matplotlib.pyplot as plt
from drawnow import *

# 设置 Arduino 设备路径
portPath = "/dev/tty.usbmodemfa411"
baud = 9600
sample_time = 0.1
sim_time = 10

# 初始化列表
# 数据收集
data_log = []
line_data = []
```

```python
# 建立串口连接
connection = serial.Serial(portPath,baud)

# 根据用户设置的采样时间和模拟时间计算要收集的数据长度
max_length = sim_time/sample_time

plt.ion() #告诉 matplotlib 使用交互模式以绘制实时数据

# 创建函数来绘制所需的图表
def makeFig():
    plt.ylim(15,35)
    plt.title('温度传感器数据')
    plt.grid(True)
    plt.ylabel('温度 (摄氏度)')
    plt.plot(data_log, 'ro-', label='摄氏度')

# 从串口收集数据
while True:
    line = connection.readline()
    line_data = re.findall('\d*\.\d*',str(line))
```

```python
line_data = filter(None,line_data)
line_data = [float(x) for x in line_data]
if len(line_data) > 0:
    print(line_data[0])
    if float(line_data[0]) > 0.0:
        drawnow(makeFig)
        plt.pause(.000001)
        data_log.append(line_data)
        if len(data_log) > max_length - 1:
            break

# 将 data_log 存储到 data.csv 文件中
with open('data.csv','w', newline='') as csvfile:
    for line in data_log:
        csvwrite = csv.writer(csvfile)
        csvwrite.writerow(line)
```

表 9-4

使用 Arduino 对水质传感器进行编程

| 传感器 | 传感器图片 | 电压范围 | 连接方式 | 检测范围 | 引脚配置 | Arduino 代码 |
| --- | --- | --- | --- | --- | --- | --- |
| pH | ![](img/521757_1_En_9_Figb_HTML.jpg)笔形 pH 传感器，一端连接线缆，旁边放置一个方形模拟输出模块。 | +5V | 模拟 | 0.0-14.0 pH | VCC-VCCGND-GNDA0-A0 | `int pH_Value;`<br>`float Voltage;`<br>`void setup()`<br>`{`<br>`Serial.begin(9600);`<br>`pinMode(pH_Value, INPUT);`<br>`}`<br>`void loop()`<br>`{`<br>`pH_Value = analogRead(A0);`<br>`Voltage = pH_Value * (5.0 / 1023.0);`<br>`Serial.println(Voltage);`<br>`delay(500);`<br>`}` |
| 溶解氧 | ![](img/521757_1_En_9_Figc_HTML.jpg)一端为笔形氧气传感器，另一端为线缆。 | +3.3V- +5.5V | 模拟 | 0-20mg/L | VCC-3.3VGND-GND 模拟输出-A1 | `#include <Arduino.h>`<br>`#define VREF 5000//VREF(mv)`<br>`#define ADC_RES 1024//ADC Resolution`<br>`uint32_t raw;`<br>`void setup()`<br>`{`<br>`Serial.begin(115200);`<br>`}`<br>`void loop()`<br>`{`<br>`raw=analogRead(A1);`<br>`Serial.println("raw:\t"+String(raw)+"\tVoltage(mv)"+String(raw*VREF/ADC_RES));`<br>`delay(1000);`<br>`}` |
| 浊度 | ![](img/521757_1_En_9_Figd_HTML.jpg)圆形浊度传感器，带有悬浮颗粒，一端兼容 Arduino 和线缆。 | +5V | 模拟 | 0% - 3.5%(0 -4550NTU) | VCC-5VGND-GND 模拟输出-A0 | `void setup() {`<br>`Serial.begin(9600);`<br>`}`<br>`void loop() {`<br>`int sensorValue = analogRead(A0);`<br>`float voltage = sensorValue * (5.0 / 1024.0);`<br>`Serial.println ("Sensor Output (V):");`<br>`Serial.println (voltage);`<br>`Serial.println();`<br>`delay(1000);`<br>`}` |
| 盐度 | ![](img/521757_1_En_9_Fige_HTML.jpg)一端为笔形乙醇传感器，另一端为线缆。 | 5V | 模拟 | 0-50ppt (0-50,000ppm) | VCC-5VGND-GNDA0-A0 | `int potPin = 0;`<br>`float refvoltage = 5.0;`<br>`voidsetup()`<br>`{`<br>`Serial.begin(9600);`<br>`Serial.println("Sal sensor ");`<br>`}`<br>`voidloop()`<br>`{`<br>`int samples = 20;`<br>`int aRead = 0;`<br>`for (int i = 0; i < samples ; i++)`<br>`{`<br>`aRead += analogRead(potPin);`<br>`}`<br>`float voltage = refvoltage * aRead/ (1023 * samples);`<br>`float ppt = 16.3 * voltage;`<br>`Serial.print("Analog in reading: ");`<br>`Serial.print(aRead);`<br>`Serial.print(" - voltage: ");`<br>`Serial.println(voltage , 3);`<br>`Serial.print(" - Calculated ppt: ");`<br>`Serial.println(ppt, 2);`<br>`delay(500);`<br>`}` |


| TDS | ![](img/521757_1_En_9_Figf_HTML.jpg)左侧为 TDS 显示板，右侧为线缆。 | 3.3V-5.5V | 模拟 | 0-1000ppm | VCC-5VGND-GND 模拟输出-任意模拟输出 | `#include <EEPROM.h>` `#include "GravityTDS.h"` `#define TdsSensorPin A1` `GravityTDS gravityTds;` `float temperature = 25,tdsValue = 0;` `void setup()` `{` `Serial.begin(115200);` `gravityTds.setPin(TdsSensorPin);` `gravityTds.setAref(5.0); //reference voltage on ADC, default 5.0V on Arduino UNO` `gravityTds.setAdcRange(1024); //1024 for 10bit ADC;4096 for 12bit ADC` |
| --- | --- | --- | --- | --- | --- | --- |
|   |   |   |   |   |   | `gravityTds.begin(); //initialization` `}` `void loop()` `{` `//temperature = readTemperature(); //add your temperature sensor and read it` `gravityTds.setTemperature(temperature); // set the temperature and execute temperature compensation` `gravityTds.update(); //sample and calculate` |
|   |   |   |   |   |   | `tdsValue = gravityTds.getTdsValue(); // then get the value` `Serial.print(tdsValue,0);` `Serial.println("ppm");` `delay(1000);` `}` |
| 温度 | ![](img/521757_1_En_9_Figg_HTML.jpg)用于 Arduino 的矩形 Elexco DHT11 温湿度传感器。 | 3V – 5V | 数字 | 0 -50°C | VCC- 5VGND-GND 数据-D2 | `#include <DHT.h>` `//Constants` `#define DHTPIN 2 // what pin we're connected to` `#define DHTTYPE DHT11 // DHT 11 (AM2302)` `// Initialize DHT sensor for normal 16mhz Arduino` `DHT dht(DHTPIN, DHTTYPE);` |
|   |   |   |   |   |   | `//Variables` `int chk;` `float hum; //Stores humidity value` `float temp; //Stores temperature value` `void setup()` `{` `Serial.begin(9600);` `dht.begin();` `}` `void loop()` `{` `//Read data and store it to variables hum and temp` `hum = dht.readHumidity();` |
|   |   |   |   |   |   | `temp= dht.readTemperature();` `//Print temp and humidity values to serial monitor` `Serial.print("Humidity: ");` `Serial.print(hum);` `Serial.print(" %, Temp: ");` `Serial.print(temp);` `Serial.println(" Celsius");` `delay(2000); //Delay 2 sec.` `}` |

基于水质的养殖将在下一章讨论。基于水质的养殖能够提高饲料转化率和养殖户的生产力，从而降低风险，为养殖户带来更高利润。
