# 4. 物联网中的无线连接

## 引言

物联网始于连接并收集附近设备的信息。这种连接可以通过有线或无线方式实现。数量庞大且多维度的设备遵循星型、网状和混合拓扑结构，并采用流行的物联网无线技术。这些连接方式各有优缺点，可以根据物联网应用场景进行定制。图 4-1 比较了各种无线技术的成本。

![](img/521757_1_En_4_Fig1_HTML.png)

一个成本与技术对比模型，包含蜂窝、Wi-Fi、蓝牙、BLE、LTE、RFID 和 LoRa。

图 4-1

无线技术的成本对比

本章将解释这些无线技术，以及如何通过 Arduino 和其他单板计算机对它们进行编程 [[8]](#521757_1_En_4_Chapter.xhtml#Par41)。

## 低功耗广域网

在物联网中，低功耗广域网 [[1]](#521757_1_En_4_Chapter.xhtml#Par34) 是相对较新的技术。这类技术支持覆盖大型工业和商业园区的大规模物联网网络。它们允许使用小巧、廉价且能持续工作数年的电池进行远距离通信。低功耗广域网几乎可以连接任何类型的物联网传感器。它们可用于多种应用，例如资产追踪、环境监测、楼宇管理、占用检测以及消耗品跟踪。另一方面，低功耗广域网只能以较慢的速度发送小数据块。这使得它们更适合那些不需要高带宽或快速响应的应用。

低功耗广域网并非千篇一律。目前，存在授权频谱（NB-IoT、LTE-M）和非授权频谱（MYTHINGS、LoRa、Sigfox 等）技术，每种技术在关键网络因素上的表现都不同。例如，基于蜂窝的授权低功耗广域网最关心功耗，而非授权替代方案则更关注服务质量和可扩展性。如果您希望确保长期稳定性、安全性和互操作性，标准化是另一个需要考虑的因素。

接下来，我们讨论一下是什么让这类无线物联网技术变得重要。LoRa [[2]](#521757_1_En_4_Chapter.xhtml#Par35) 技术栈如图 4-2 所示。

![](img/521757_1_En_4_Fig2_HTML.png)

LoRa 技术栈模型分为 4 层。这些层分别是应用层、MAC 层、物理层和射频层。

图 4-2

LoRa 技术协议栈

图 4-3 和图 4-4 展示了 LoRa 发送器与 Arduino UNO 以及 LoRa 接收器与 Arduino Nano 的电路连接。

![](img/521757_1_En_4_Fig4_HTML.png)

LoRa 接收器与 Arduino Nano 电路连接的原理图。

图 4-4

LoRa 接收器与 Arduino Nano 连接

![](img/521757_1_En_4_Fig3_HTML.png)

LoRa 发送器与 Arduino UNO 电路连接的原理图。

图 4-3

Arduino 与 LoRa 射频发送器连接

```
#include 
#include 
int counter = 0;
void setup() {
Serial.begin(9600);
while (!Serial);
Serial.println("LoRa Sender");
if (!LoRa.begin(433E6)) {
Serial.println("Starting LoRa failed!");
while (1);
}
LoRa.setTxPower(20);
}
void loop() {
Serial.print("Sending packet: ");
Serial.println(counter);
// send packet
LoRa.beginPacket();
LoRa.print("hello ");
LoRa.print(counter);
LoRa.endPacket();
counter++;
delay(5000);
}
//receiver code
#include 
#include 
void setup() {
Serial.begin(9600);
while (!Serial);
Serial.println("LoRa Receiver");
if (!LoRa.begin(433E6)) {
Serial.println("Starting LoRa failed!");
while (1);
}
}
void loop() {
// try to parse packet
int packetSize = LoRa.parsePacket();
if (packetSize) {
// received a packet
Serial.print("Received packet '");
// read packet
while (LoRa.available()) {
Serial.print((char)LoRa.read());
}
// print RSSI of packet
Serial.print("' with RSSI ");
Serial.println(LoRa.packetRssi());
}
}
```

### RFID 协议

无源 RFID [[3]](#521757_1_En_4_Chapter.xhtml#Par36) 标签与大多数其他数字无线电系统不同，因为它们存在局限性。由于标签成本低廉且不具备太多智能，它们无法使用像相移键控或正交幅度调制（QAM）这样的高级调制方式。此外，关闭阅读器的电源会减少标签可用的功率，因此最适合阅读器的调制方式是那些大部分时间都保持通电状态的调制方式。然而，这些调制方式不擅长利用频谱，从而导致信道带宽较宽或数据传输速率较慢。标签反射波的相位或幅度可以改变。然而，微弱的标签反射信号会叠加在巨大的天线反射波以及环境反射波之上，因此当标签反射波的相位或幅度发生变化时，阅读器端的信号可能会改变。你只能寄希望于观察到天线状态的变化，而无法判断其性质。你可以计算标签中的边沿数量，但无法确定绝对或差分相位或幅度。在选择标签和阅读器符号时，必须考虑这些规则。图 4-5 展示了 RFID 的搭建方式及其通信所使用的频段。

![](img/521757_1_En_4_Fig5_HTML.png)

通过 SPI 通信协议连接 Arduino 与无源 RFID 的示意图。

图 4-5

RFID 配置与通信频段

本章主要讨论基于 Arduino 的、用于身份验证目的的无源标签编程。图 4-6 展示了通过 SPI 通信协议 [[9]](#521757_1_En_4_Chapter.xhtml#Par42) 连接 Arduino 与无源 RFID 的方式。图 4-6 演示了 RFID 与 Arduino UNO 的连接。

![](img/521757_1_En_4_Fig6_HTML.png)

一张展示射频识别与 Arduino UNO 连接的示意图。RFID 标签包含嵌入式发射器和接收器。

图 4-6

RFID 与 Arduino 的连接

**Arduino 代码**

```
#include <SPI.h>
#include <MFRC522.h>
constexpr uint8_t RST_PIN = 9;     // 可配置，参见上方典型引脚布局
constexpr uint8_t SS_PIN = 10;     // 可配置，参见上方典型引脚布局
MFRC522 rfid(SS_PIN, RST_PIN); // 类的实例
MFRC522::MIFARE_Key key;
// 初始化将存储新 NUID 的数组
byte nuidPICC[4];
void setup() {
  Serial.begin(9600);
  SPI.begin(); // 初始化 SPI 总线
  rfid.PCD_Init(); // 初始化 MFRC522
  for (byte i = 0; i < 6; i++) {
    key.keyByte[i] = 0xFF;
  }
  Serial.println(F("此代码扫描 MIFARE Classic NUID。"));
  Serial.print(F("使用以下密钥："));
  printHex(key.keyByte, MFRC522::MF_KEY_SIZE);
}
void loop() {
  // 寻找新卡片
  if ( ! rfid.PICC_IsNewCardPresent())
    return;
  // 验证 NUID 是否已被读取
  if ( ! rfid.PICC_ReadCardSerial())
    return;
  Serial.print(F("PICC 类型："));
  MFRC522::PICC_Type piccType = rfid.PICC_GetType(rfid.uid.sak);
  Serial.println(rfid.PICC_GetTypeName(piccType));
  // 检查 PICC 是否为 MIFARE Classic 类型
  if (piccType != MFRC522::PICC_TYPE_MIFARE_MINI &&
      piccType != MFRC522::PICC_TYPE_MIFARE_1K &&
      piccType != MFRC522::PICC_TYPE_MIFARE_4K) {
    Serial.println(F("您的标签不是 MIFARE Classic 类型。"));
    return;
  }
  if (rfid.uid.uidByte[0] != nuidPICC[0] ||
      rfid.uid.uidByte[1] != nuidPICC[1] ||
      rfid.uid.uidByte[2] != nuidPICC[2] ||
      rfid.uid.uidByte[3] != nuidPICC[3] ) {
    Serial.println(F("检测到新卡片。"));
    // 将 NUID 存储到 nuidPICC 数组中
    for (byte i = 0; i < 4; i++) {
      nuidPICC[i] = rfid.uid.uidByte[i];
    }
    Serial.println(F("NUID 标签为："));
    Serial.print(F("十六进制："));
    printHex(rfid.uid.uidByte, rfid.uid.size);
    Serial.println();
    Serial.print(F("十进制："));
    printDec(rfid.uid.uidByte, rfid.uid.size);
    Serial.println();
  }
  else Serial.println(F("之前已读取过该卡片。"));
  // 暂停 PICC
  rfid.PICC_HaltA();
  // 停止 PCD 上的加密
  rfid.PCD_StopCrypto1();
}
void printHex(byte *buffer, byte bufferSize) {
  for (byte i = 0; i < bufferSize; i++) {
    Serial.print(buffer[i] < 0x10 ? " 0" : " ");
    Serial.print(buffer[i], HEX);
  }
}
/**
* 辅助例程，用于将字节数组以十进制值形式转储到串口。
*/
void printDec(byte *buffer, byte bufferSize) {
  for (byte i = 0; i < bufferSize; i++) {
    Serial.print(buffer[i] < 0x10 ? " 0" : " ");
    Serial.print(buffer[i], DEC);
  }
}
```

执行此代码后，可以在串口监视器中看到来自无源标签的数据。

### 使用 Arduino 的 XBEE 无线电模块

Zigbee [[4]](#521757_1_En_4_Chapter.xhtml#Par37) 是一种远距离无线协议，可在 AT 和 API（应用程序编程接口）模式下工作。透明模式（AT 模式）主要用于一对一的数据传输。而 API 模式则共享 GPIO 信号和 API 命令。图 4-7 展示了基本的 Zigbee 协议栈。

![](img/521757_1_En_4_Fig7_HTML.png)

一个基本的 Zigbee 协议栈模型分为 4 层。这些层分别是应用层、网络与安全层、MAC 层和物理层。

图 4-7

Zigbee 协议基本栈

图 4-8 是 Arduino UNO 与 XBee 无线电模块的连接图。

![](img/521757_1_En_4_Fig8_HTML.png)

Arduino UNO 与 XBee 无线电模块的原理图。

图 4-8

通过串行数据传输与 XBee 无线电模块连接的 XBee 无线电模块

```
//配置
代码 //
int led = 13;
int received = 0;
int i;
void setup() {
  Serial.begin(9600);
  pinMode(led, OUTPUT);
}
void loop() {
  if (Serial.available() > 0) {
    received = Serial.read();
    if (received == 'a'){
      digitalWrite(led, HIGH);
      delay(2000);
      digitalWrite(led, LOW);
    }
    else if (received == 'b'){
      for(i=0;i<5;i++){
        digitalWrite(led, HIGH);
        delay(1000);
        digitalWrite(led, LOW);
        delay(1000);
      }
    }
  }
}
```

一旦在发送端和接收端都执行了该代码，就可以在接收端观察到 LED 闪烁。

## 使用 Arduino 的蓝牙模块

蓝牙 [[5]](#521757_1_En_4_Chapter.xhtml#Par38) 是一种 WPAN 技术，主要用于短距离通信，例如文本、语音，在少数情况下也用于视频数据。蓝牙主要用于近距离快速通信。图 4-9 展示了蓝牙协议栈。

![](img/521757_1_En_4_Fig9_HTML.png)

蓝牙协议栈模型包括 RFcomm、SDP、控制与音频、L2CAP、HCI、链路管理器、基带和无线电。

图 4-9

蓝牙协议栈

图 4-10 展示了通过串行端口 RX 和 TX 连接到 Arduino 的 HC-05 模块。

![](img/521757_1_En_4_Fig10_HTML.png)

HC-05 通过串行端口 RX 和 TX 连接到 Arduino 的原理图。

图 4-10

HC-05 与 Arduino 串行通信的连接

```
char inputByte;
void setup() {
  Serial.begin(9600);
  pinMode(13,OUTPUT);
}
void loop() {
  while(Serial.available()>0){
    inputByte= Serial.read();
    Serial.println(inputByte);
    if (inputByte=='Z'){
      digitalWrite(13,HIGH);
    }
    else if (inputByte=='z'){
      digitalWrite(13,LOW);
    }
  }
}
```

### 使用 GSM 调制解调器的 Arduino

GSM 架构是一种分层模型，允许两个系统进行通信。较低层保证上层协议的服务。每一层都会发送适当的通知，以确保数据被正确地准备、传输和接收。图 4-11 展示了 Arduino 与 GSM 和 GPS 模块的连接 [[6]](#521757_1_En_4_Chapter.xhtml#Par39)。通过 GSM 服务，收集到的 GPS 位置信息会被发送到特定的预设电话号码。执行此操作的 Arduino 代码如图 4-11 所示。

![](img/521757_1_En_4_Fig11_HTML.png)

Arduino 与 GSM 和 GPS 模块连接的原理图，展示了数据被正确地准备、传输和接收的过程。

图 4-11

Arduino 与 GSM 和 GPS 模块的连接

用于 Arduino 与 GPS 和 GSM 传感器交互的代码。

```
//Sharing GPS information with the user
#include 
#include 
int state = 0;
const int pin = 9;
float gpslat, gpslon;
TinyGPS gps;
SoftwareSerial sgps(4, 5);
SoftwareSerial sgsm(2, 3);
void setup()
{
sgsm.begin(9600);
sgps.begin(9600);
}
void loop()
{
sgps.listen();
while (sgps.available())
{
int c = sgps.read();
if (gps.encode(c))
{
gps.f_get_position(&gpslat, &gpslon);
}
}
if (digitalRead(pin) == HIGH && state == 0) {
sgsm.listen();
sgsm.print("\r");
delay(1000);
sgsm.print("AT+CMGF=1\r");
delay(1000);
/*Replace XXXXXXXXXX to 10 digit mobile number &
ZZ to 2 digit country code*/
sgsm.print("AT+CMGS=\"+ZZXXXXXXXXXX\"\r");
delay(1000);
//The text of the message to be sent.
sgsm.print("Latitude :");
sgsm.println(gpslat, 6);
sgsm.print("Longitude:");
sgsm.println(gpslon, 6);
delay(1000);
sgsm.write(0x1A);
delay(1000);
state = 1;
}
if (digitalRead(pin) == LOW) {
state = 0;
}
delay(100);
}
```

### 使用 Firebase 云连接的 Arduino

本节将解释如何对 `NodeMCU` 进行编程以连接到 Google Firebase [[7]](#521757_1_En_4_Chapter.xhtml#Par40)。图 4-12 展示了 Google Cloud Platform (GCP) 中的匿名启用功能。

*   创建一个 ESP8266 Firebase 项目，并将数据存储在 Firebase 实时数据库中。

*   使用 ESP8266 从 Firebase 实时数据库中读取数据。

首先，执行以下步骤。

1.  前往 Firebase。使用 Google 帐户登录。

2.  点击“开始使用”并“添加项目”以启动一个新项目。

3.  为你的项目命名（例如，`ESP demo`）。

4.  设置身份验证并启用匿名数据处理。

    ![](img/521757_1_En_4_Fig12_HTML.jpg)

    截图显示了在 Google Cloud Platform 中已启用匿名帐户。

    图 4-12

    在 Google Firebase 中启用匿名功能

接下来，创建一个 Firebase 实时数据库并以测试模式启动。将读取和写入权限设置为 `true`。从 Firebase 项目的设置中复制 Web API 密钥。图 4-13 展示了 `NodeMCU` 与 Firebase 的连接。

![](img/521757_1_En_4_Fig14_HTML.png)

Firebase 中数据的截图。

图 4-14

显示 `LEDSTATUS` 的 Firebase 实时数据库

![](img/521757_1_En_4_Fig13_HTML.png)

左侧是 `NodeMCU` 与 Firebase 连接的近景图。右侧是 `NodeMCU` 与 Firebase 连接的原理图。

图 4-13

通过 Google Firebase 控制 LED 的 `NodeMCU` 连接

以下代码片段帮助 `NodeMCU` 打开和关闭 LED。

```
//Arduino code
#include <ESP8266WiFi.h>                                                 // esp8266 library
#include <FirebaseArduino.h>                                              // firebase library
#define FIREBASE_HOST "your-project.firebaseio.com"                         // the project name address from firebase id
#define FIREBASE_AUTH "06dEpqanFg***************qAwnQLwLI"                    // the secret key generated from firebase
#define WIFI_SSID "xxxxxxxxxxxxx"                                          // input your home or public wifi name
#define WIFI_PASSWORD "xxxxxxxxxxxxxx"                                    //password of wifi ssid
String fireStatus = "";                                                     // led status received from firebase
int led = D3;                       // for external led
void setup() {
  Serial.begin(9600);
  delay(1000);
  pinMode(LED_BUILTIN, OUTPUT);
  pinMode(led, OUTPUT);
  WiFi.begin(WIFI_SSID, WIFI_PASSWORD);                          // try to connect with wifi
  Serial.print("Connecting to ");
  Serial.print(WIFI_SSID);
  while (WiFi.status() != WL_CONNECTED) {
    Serial.print(".");
    delay(500);
  }
  Serial.println();
  Serial.print("Connected to ");
  Serial.println(WIFI_SSID);
  Serial.print("IP Address is : ");
  Serial.println(WiFi.localIP());                           //print local IP address
  Firebase.begin(FIREBASE_HOST, FIREBASE_AUTH);                                  // connect to firebase
  Firebase.setString("LED_STATUS", "OFF");                                // send initial string of led status
}
void loop() {
  fireStatus = Firebase.getString("LED_STATUS");                                       // get ld status input from firebase
  if (fireStatus == "ON") {                               // compare the input of led status received from firebase
    Serial.println("Led Turned ON");
    digitalWrite(LED_BUILTIN, LOW);                               // make bultin led ON
    digitalWrite(led, HIGH);                     // make external led ON
  }
  else if (fireStatus == "OFF") {                              // compare the input of led status received from firebase
    Serial.println("Led Turned OFF");
    digitalWrite(LED_BUILTIN, HIGH);                               // make bultin led OFF
    digitalWrite(led, LOW);                               // make external led OFF
  }
  else {
    Serial.println("Wrong Credential! Please send ON/OFF");
  }
}
```