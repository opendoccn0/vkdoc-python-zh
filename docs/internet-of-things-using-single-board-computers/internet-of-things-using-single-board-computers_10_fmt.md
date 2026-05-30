# 10. 基于物联网的虾类养殖

虾类养殖是一种水产养殖业务[[1]](#521757_1_En_10_Chapter.xhtml#Par20)，可在咸水或淡水中进行[[2]](#521757_1_En_10_Chapter.xhtml#Par16)。海洋虾类养殖是一个历史悠久的产业，在许多亚洲国家很受欢迎。十年前，虾通常被视为传统鱼类养殖系统中的次要养殖品种。在盐田、沿海稻田或咸水鱼塘中捕获的虾会被留养，直到它们长到足够大可以出售，然后作为副产物进行捕捞。但近年来，养殖户已开始将虾作为主要养殖品种。许多养殖户在稻田、鱼塘和盐田中建立了虾塘。如今，大多数虾类养殖户[[3]](#521757_1_En_10_Chapter.xhtml#Par17)使用现代方法养虾。一小块土地就能产出大量食物。

淡水虾类养殖[[4]](#521757_1_En_10_Chapter.xhtml#Par18)也越来越受欢迎。2010 年，全球养殖了约 67 万吨淡水虾，其中大部分在中国。

虾类养殖的影响因素如图 10-1 所示。

![图 10-1 虾类养殖因素与参数](img/521757_1_En_10_Fig1_HTML.png)

一个关于虾类养殖因素和参数的循环图，包括土地选择、养殖场类型、池塘设计、水箱设置、土壤质量等。

土地选择的关键点包括避开居民区，以及确保电力、水源和交通便利。养虾的方式有很多种：可以在土塘、混凝土池、塑料池或任何其他类型的水体中进行。

像中央咸水养殖研究所（CIBA）这样的机构为虾塘的建立提供了指导方针[[1]](#521757_1_En_10_Chapter.xhtml#Par20)。在具有足够水深的简单池塘中进行虾类养殖效果最佳。在准备用于虾类生产的土地之前，必须研究选定区域的土壤类型和质地。需要从任意位置（最好深达 0.5 米）采集土壤样本。通过物理和化学测试来评估土壤的酸度、有机负荷、肥力水平和物理构成。

土壤中含有足够的粘土对于虾类生产至关重要。沙质粘土或沙质壤土被认为适合农业发展。

对于虾类养殖业务[[5]](#521757_1_En_10_Chapter.xhtml#Par19)来说，保持水质清洁也很重要。水的物理、化学和生物特性都属于其质量范畴。合适的 pH 值对于养虾业务至关重要。水的 pH 值应保持在 7.5 至 8.5 之间。溶解氧水平不应低于 4 ppm。虾的投喂、繁殖和其他管理可以通过专业知识和基于物联网的自动化流程进行监控。本章重点讨论水质参数的持续监测[[6]](#521757_1_En_10_Chapter.xhtml#Par22)。

本章构建了一个基于 `NodeMCU` 的持续监测[[7]](#521757_1_En_10_Chapter.xhtml#Par21)数据浮标。该设备的架构如图 10-2 所示。

![图 10-2 设计架构](img/521757_1_En_10_Fig2_HTML.png)

设备架构流程图，包含太阳能灯、电压调节器、电池模块、处理器和水质传感器。

图 10-2 展示了为持续监测水质而构建的数据浮标。

![图 10-3 为监测水质参数而设计的数据浮标](img/521757_1_En_10_Fig3_HTML.png)

一种专为监测虾类养殖水质参数而设计的织机式太阳能设备的特写视图。

图 10-3 为监测水产养殖池塘而开发的样机。为水质浮标设计了一个基于 `KiCad` 的简易电路板。它包括用于采集模拟信号的 `ADS1115` 模块、用于数据采集的 `SD` 卡读卡器以及用于监测的 `OLED` 显示屏。`OLED`、`SD` 卡读卡器和 `RTC` 通过 `I²C` 通信连接。模拟水质传感器连接到 `ADS1115` 模块。一个 `DS18B20` 数字温度传感器通过数字 `GPIO` 引脚连接到一个 4.7K 欧姆晶体管。图 10-4 提供了数据浮标的 `KiCad` 设计图。

![图 10-4 KiCad PCB 设计](img/521757_1_En_10_Fig4_HTML.jpg)

PCB 电路板的原理图。

所设计的 PCB 板的 `KiCad` 3D 视图如图 10-5 所示。

![图 10-5 Kicad 3D 视图](img/521757_1_En_10_Fig5_HTML.jpg)

所设计的 PCB 板的 3D 视图。

上一章讨论的传感器安装在一个 3D 打印的外壳模块中。防水 3D 打印模块在电子元件和传感器之间提供了水隔离。图 10-6 展示了 3D 设计和打印的安装模块。

![图 10-6 3D 打印传感器外壳模块](img/521757_1_En_10_Fig6_HTML.jpg)

左右两张图片。左边是外壳模块的 3D 设计图。右边是外壳模块的特写视图。

以下是固件代码。

```
//nodemcu code
#include 
#include 
#include "HTTPSRedirect.h"
#define SensorPin A0
#include "DHT.h"
#define DHTPIN D4
#define DHTTYPE DHT11
DHT dht(DHTPIN, DHTTYPE);
#include 
#include 
#include 
#include 
Adafruit_SSD1306 display = Adafruit_SSD1306(128, 32, &Wire);
#include 
#include 
#define ONE_WIRE_BUS D3
OneWire oneWire(ONE_WIRE_BUS);
DallasTemperature sensors(&oneWire);
float Celcius=0;
unsigned long int avgValue;
float b;
int buf[10],temp;
#include 
#include 
const char* ssid     = "IoT";
const char* password = "IoT@1234";
//const char* ssid     = "Akash";
//const char* password = "Akash@1234";
Adafruit_ADS1015 ads1115;
// 输入 Google Script 部署 ID：
const char *GScriptId = "***********************************bGnLR5aoXjCBJgehgkIlrA";
// 输入命令（insert_row 或 append_row）以及您的 Google Sheets 工作表名称（默认为 Sheet1）：
String payload_base =  "{\"command\": \"insert_row\", \"sheet_name\": \"Data\", \"values\": ";
String payload = "";
// Google Sheets 设置（请勿编辑）
const char* host = "script.google.com";
const int httpsPort = 443;
const char* fingerprint = "";
String url = String("/macros/s/") + GScriptId + "/exec";
HTTPSRedirect* client = nullptr;
// 声明将发布到 Google Sheets 的变量
float value0 = 0;
float value1 = 0;
float value2 = 0;
float value3 = 0;
float value4 = 0;
float value5 = 0;
float value6 = 0;
void setup() {
Serial.begin(9600);
delay(10);
Serial.println('\n');
ads1115.begin();
sensors.begin();
dht.begin();
display.begin(SSD1306_SWITCHCAPVCC, 0x3C);
display.display();
delay(1000);
display.clearDisplay();
display.display();
display.setTextSize(0.5);
display.setTextColor(SSD1306_WHITE);
display.setCursor(0,0);
display.print("DBT Brackish Water");
display.display();
// 连接 WiFi
WiFi.begin(ssid, password);
Serial.print("正在连接 ");
Serial.print(ssid); Serial.println(" ...");
while (WiFi.status() != WL_CONNECTED) {
delay(1000);
Serial.print(".");
}
Serial.println('\n');
Serial.println("连接成功！");
Serial.print("IP 地址：\t");
Serial.println(WiFi.localIP());
// 使用 HTTPSRedirect 类创建新的 TLS 连接
client = new HTTPSRedirect(httpsPort);
client->setInsecure();
client->setPrintResponseBody(true);
client->setContentTypeHeader("application/json");
Serial.print("正在连接 ");
Serial.println(host);
// 尝试连接，最多 5 次
bool flag = false;
for (int i=0; i<5; i++){
int retval = client->connect(host, httpsPort);
if (retval == 1){
flag = true;
Serial.println("已连接");
break;
}
else
Serial.println("连接失败，正在重试...");
}
if (!flag){
Serial.print("无法连接到服务器：");
Serial.println(host);
return;
}
delete client;    // 删除 HTTPSRedirect 对象
client = nullptr; // 删除 HTTPSRedirect 对象
}
void loop() {
int16_t adc1, adc2, adc3;
adc1 = ads1115.readADC_SingleEnded(1);
adc2 = ads1115.readADC_SingleEnded(2);
adc3 = ads1115.readADC_SingleEnded(3);
for(int i=0;i<10;i++)
{
buf[i]=analogRead(SensorPin);
delay(10);
}
for(int i=0;i<9;i++)
{
for(int j=i+1;j<10;j++)
{
if(buf[i]>buf[j])
{
temp=buf[i];
buf[i]=buf[j];
buf[j]=temp;
}
}
}
avgValue=0;
for(int i=2;i<8;i++)
avgValue+=buf[i];
float pHValue=(float)avgValue*5.0/1024/6;
pHValue=3.5*pHValue;
Serial.print("    pH = ");
Serial.println(pHValue);
sensors.requestTemperatures();
Celcius=sensors.getTempCByIndex(0);
Serial.print(" 温度：");
Serial.print(Celcius);
Serial.println("°C");
float h = dht.readHumidity();
float t = dht.readTemperature();
Serial.print("湿度：");
Serial.print(h);
Serial.print(" %\t");
Serial.print("温度：");
Serial.print(t);
Serial.println(" *C ");
value0 = pHValue;
value1 = adc1;
value2 = adc2;
value3 = adc3;
value4 = h;
value5 = t;
value6 = Celcius;
static bool flag = false;
if (!flag){
client = new HTTPSRedirect(httpsPort);
client->setInsecure();
flag = true;
client->setPrintResponseBody(true);
client->setContentTypeHeader("application/json");
}
if (client != nullptr){
if (!client->connected()){
client->connect(host, httpsPort);
}
}
else{
Serial.println("创建客户端对象时出错！");
}
// 创建要发送到 Google Sheets 的 JSON 对象字符串
payload = payload_base + "\"" + value0 + "," + value1 + "," + value2 + "," + value3 + "," + value4 + "," + value5 + "," + value6  + "\"}";
// 将数据发布到 Google Sheets
Serial.println("正在发布数据...");
Serial.println(payload);
if(client->POST(url, host, payload)){
// 如果发布成功，在此处执行操作
}
else{
// 如果发布未成功，在此处执行操作
Serial.println("连接时出错");
}
// 再次发布前需要延迟几秒
delay(5000);
}
```

图 10-7 展示了传感器数据被收集到`NodeMCU`编程对应的`Google Sheets`中。数据每 10 秒更新一次。

![](img/521757_1_En_10_Fig7_HTML.jpg)

`Google Sheets`中传感器数据的截图包含日期、时间、`pH`值、浊度、溶解氧、总溶解固体和水温列，下方为对应数据。

图 10-7

`Google Sheets`截图