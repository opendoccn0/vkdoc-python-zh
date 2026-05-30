# 7. 存储传感器数据的方法

如果你在本书中的项目上取得了成功，你已经有了一些传感器和数据聚合节点。本质上，你已经拥有了构建一个用于监控和记录温度数据的传感器网络的基本构建块。要添加其他环境传感器（如湿度或气压）的节点，不需要做更多的工作。实际上，你构建的基本传感器节点可以容纳各种传感器。

如果你运行了示例项目并尝试了挑战，你无疑已经注意到产生了大量的数据。你该如何处理这些数据？这些数据只有在生成的那一刻才有意义，还是你认为你更可能想要存储这些数据并在以后检查它们？例如，如果你想了解你的车间在一年中的每个月的温度范围，从逻辑上讲，你需要一整年的数据来编制和平均。

Arduino 板通常没有内置的存储设备（但一些特殊变体有）。Raspberry Pi 板配备了安全数字（SD）驱动器，可以接受基于 USB 的存储设备，你可以在其中存储数据，但你的 Arduino 节点上的数据怎么办？

本章探讨了可用的存储方法，并提供了使用这些方法的存储数据的示例。提供了示例项目来展示机制和代码，但为了简洁起见，省略了特定于传感器的代码。

## 存储方法

传感器数据可以有多种形式。传感器可以产生由浮点数或有时整数组成的数值数据。一些传感器产生更复杂的信息，这些信息被分组在一起，可能包含多种形式的数据。知道如何解释读取的值通常是使用传感器最困难的部分。实际上，你在许多传感器节点示例中看到了这一点。例如，温度传感器产生的值必须转换为刻度才有意义。

尽管可以将所有数据存储为文本，但如果你想在另一个应用程序中使用数据或将其用于电子表格或统计应用程序，你可能需要考虑以二进制形式或易于转换的文本形式存储它。例如，大多数电子表格应用程序可以轻松地将“`123.45`”这样的文本字符串转换为浮点数，但它们可能无法将“`12E236`”转换为浮点数。另一方面，如果你计划为 Arduino 草图或 Raspberry Pi Python 脚本编写额外的代码来处理数据，你可能希望以二进制形式存储数据，以避免编写昂贵的（并且可能较慢的）转换例程。

但这只是问题的一部分。你存储数据的位置是一个更大的问题。你希望以你需要的格式存储数据，但也在一个（在设备上）你可以从中检索它且在主机重新启动时不会被删除的位置。例如，在 Arduino 的主内存中存储数据不是一个好主意。这不仅消耗了宝贵的程序空间，而且是易失性的，当 Arduino 断电时将会丢失。

Raspberry Pi 提供了更好的选择。你可以在根分区或 SD 卡上的家目录中轻松创建文件并存储数据。这是非易失性的，不会影响 Raspberry Pi 操作系统的运行。唯一的缺点是，如果数据显著增长，它可能会导致磁盘空间不足。但数据必须增长到近两个千兆字节（对于 2GB SD 卡）才会威胁操作系统的稳定性（尽管这种情况可能发生）。

那么，使用 Arduino 存储数据你有哪种选择？Raspberry Pi 还有其他可能性吗？有三种存储类型可以考虑：本地和远程。本地存储包括任何将数据存储在节点上的方法，例如，在 Raspberry Pi 的 SD 卡上存储数据。远程存储包括任何将数据存储在未直接连接到节点的设备或介质上的方法，例如，在另一个节点上甚至是在连接到互联网的服务器上存储数据。

使用示例存储日期和时间

Arduino 和 Raspberry Pi 都没有板载实时时钟（RTC）。如果你想本地存储你的传感器数据，你必须存储带有近似日期和时间的日期，或者使用 RTC 模块来读取准确的日期/时间值。

幸运的是，有适用于 Arduino 或 Raspberry Pi 的 RTC 模块。如果你的 Raspberry Pi 连接到互联网并且你已启用网络时间同步功能，你不需要 RTC 模块。然而，如果你的 Raspberry Pi 没有连接到互联网，并且你想存储准确的时间数据，你应该考虑使用 RTC 模块。

以下各节将探讨 Arduino 和 Raspberry Pi 可用的各种本地和远程存储选项。

## Arduino 的本地存储选项

尽管 Arduino 没有板载存储设备，但你仍然有两种方法可以在 Arduino 上本地存储数据。你可以在非易失性存储器中存储数据，或者通过特殊的 SD 卡盾或以太网盾（大多数以太网盾都有内置的 SD 卡驱动器）在 SD 卡上存储数据。

如果你真正有创意（或者可能无法抗拒挑战），你可以使用一些通信协议将数据发送到其他设备。例如，你可以使用串行接口将数据写入串行设备。

以下各节将更详细地讨论每个选项。后面的各节将展示一些小项目，你可以使用这些项目来学习如何使用这些设备来存储数据。

### 非易失性存储器

Arduino 可用的最常见非易失性存储器形式是电可擦可编程只读存储器（EEPROM——发音为“e-e-prom”或“double-e prom”）。EEPROM 作为芯片（集成电路）封装。正如其名称所暗示的，数据可以写入芯片，即使在电源周期之后也可以读取，但可以擦除或覆盖。

大多数 Arduino 板都有一个小的 EEPROM，草图在启动时存储和读取。如果你曾经想知道 Arduino 是如何做到这一点的，现在你知道了。如果你愿意，你可以写入此内存的未使用部分，但可用的内存量很小（某些板为 512KB）。你还可以使用 EEPROM 并将其直接通过 I2C 协议连接到 Arduino，以克服这种限制。

通过 Arduino IDE 中包含的特殊库支持写入和读取 EEPROM。由于可用的内存量有限，将数据存储在 EEPROM 内存中对于大多数传感器节点来说并不是理想的选择。如果你要存储的数据很大或每个样本有很多数据项，你可能会超出可用的内存。

你还有从 EEPROM 获取数据以在其他应用程序中使用的问题。在这种情况下，你必须不仅构建写入数据的方法，还要构建读取数据并将其导出到其他介质（本地或远程）的方法。

但这并不意味着你永远不应该使用 EEPROM 来存储数据。一些可能的原因可以证明在 EEPROM 中存储数据的合理性。例如，如果你的传感器节点可能被隔离，或者与其他节点的连接有限，你可能想使用 EEPROM 在节点离线时临时存储数据。实际上，你可以构建你的草图来检测节点何时离线，并在那时切换到 EEPROM。这样，你的基于 Arduino 的传感器节点可以继续记录传感器数据。一旦节点重新上线，你可以将你的草图写入将 EEPROM 的内容导出到另一个节点（远程存储）。

### SD 卡

您还可以在 SD 卡上存储（和检索）数据。Arduino IDE 有一个用于与 SD 驱动器交互的库。在这种情况下，您将使用该库通过 SD 屏蔽或以太网屏蔽访问 SD 驱动器。

在 SD 卡上存储数据是通过文件完成的。您打开一个文件，并以最适合您数据分析下一阶段的数据格式将其写入。Arduino IDE 和其他地方的示例演示了如何为 Arduino 创建一个显示 SD 卡上可用文件列表的 Web 服务器界面。

与 EEPROM 相比，SD 卡可以存储多得多的数据。您可以选择购买超过 128GB 存储空间的超高性能 SD 卡。这可以存储大量的传感器数据！

您可以选择将数据存储到 SD 卡中，例如，当您的传感器节点设计为无连接到其他节点的远程传感器时，或者您可以使用它作为备份日志设备，以防传感器节点断开连接或数据聚合节点故障。因为该卡是可拆卸的，可以在其他设备上读取，所以当您想使用数据时，可以在另一台设备上读取它。

使用 SD 卡意味着您可以通过从 Arduino 上拔掉卡并将其插入到计算机上的 SD 卡读卡器来简单地将数据从传感器节点移动到计算机。

### 项目：在非易失性存储器中保存数据

回想一下，您可以使用 Arduino 上的本地 EEPROM 来存储数据。Arduino IDE 中有一些非常好的示例，我鼓励您在空闲时进行实验。它们位于 EEPROM 子菜单下的*示例*菜单中。您只需要一个 Arduino 和您的笔记本电脑来实验写入和从 Arduino 上的 EEPROM 读取。

而不是重复内置 EEPROM 的示例草图，本节概述了一个使用外部 EEPROM 存储数据的项目。与使用专用库交互的本地 EEPROM 不同，外部 EEPROM 使用 I2C 通信协议。

#### 硬件设置

本项目的硬件包括一个 `24LC256` 或 `24LC512` EEPROM 芯片，如 SparkFun 的产品（[`www.sparkfun.com/products/525`](http://www.sparkfun.com/products/525)），一个按钮，跳线，和一个 Arduino。图 7-1 显示了典型的 `24LC256` 引脚安装 EEPROM 芯片。

![../images/313992_2_En_7_Chapter/313992_2_En_7_Fig1_HTML.jpg](img/313992_2_En_7_Fig1_HTML.jpg)

图 7-1

I2C EEPROM 芯片（由 SparkFun 提供）

按钮允许您重置芯片上的内存。这样做会擦除存储的数据值，重置内存配置以供重用。您会发现这个功能在第一次使用草图、调试问题和在内存已读取并存储到其他介质后重用芯片时特别有用。

芯片通过 I2C 总线进行通信。您可以通过将地或电源连接到引脚 `A0`-`A2` 来设置芯片的地址，如图 7-2 所示。您可以将此视为一个二进制数，其中将所有三个引脚连接到地是可用的最低地址（`0x50`），将所有三个引脚连接到电源是可用的最高地址（`0x57`）。表 7-1 显示了可能的地址和所需的连接。您通过将所有三个引脚连接到地来使用最低地址（`0x50`）。

表 7-1

设置 I2C EEPROM 的地址

| 地址 | `A0` | `A1` | `A2` |
| --- | --- | --- | --- |
| `0x50` | 地 | 地 | 地 |
| `0x51` | 地 | 地 | +5V |
| `0x52` | 地 | +5V | 地 |
| `0x53` | 地 | +5V | +5V |
| `0x54` | +5V | 地 | 地 |
| `0x55` | +5V | 地 | +5V |
| `0x56` | +5V | +5V | 地 |
| `0x57` | +5V | +5V | +5V |

![../images/313992_2_En_7_Chapter/313992_2_En_7_Fig2_HTML.jpg](img/313992_2_En_7_Fig2_HTML.jpg)

图 7-2

I2C EEPROM 的引脚排列

现在您已经了解了如何设置芯片的地址，让我们将其连接到您的 Arduino。首先，将芯片放置在面包板上，半圆指向左侧。这确定了引脚 1 为右上角引脚。将一根地线连接到芯片顶部的所有四个引脚。这些是引脚 1-4，如图 7-2 所示。

接下来，将引脚 5（`SDA`）连接到 Arduino 的引脚 4，将引脚 6（`SCL`）连接到 Arduino 的引脚 5。将一根地线连接到引脚 7。然后将正电压（+5V）连接到引脚 8。我们还在 I2C 线上使用 4.7K 欧姆电阻来降低噪声。最后，将按钮的一侧连接到引脚 2，另一侧接通电源。使用 10K 欧姆电阻将按钮拉高（将其连接到正电压），就像在之前的项目中做的那样。见图 7-3 的详细接线图。务必检查您的连接。

![../images/313992_2_En_7_Chapter/313992_2_En_7_Fig3_HTML.jpg](img/313992_2_En_7_Fig3_HTML.jpg)

图 7-3

将 EEPROM 连接到 Arduino 的接线

提示

如果您使用的是 Leonardo 板，您需要使用靠近 USB 端口的位置的 `SDC` 和 `SCL` 引脚。对于 Uno 板，它们位于 `A4` 和 `A5`，而对于 Mega 2560，它们位于引脚 20 和 21。检查您板的硬件引脚排列，以确保您使用正确的 I2C 接口连接。

### 软件设置

在布线就绪后，你就可以开始编写草图来读取和写入数据了。在这个例子中，你将编写一个草图，以便将数据写入芯片并从中读取，而不是简单地编写一个脚本来存储数据。你还包括一个重置操作，以便你可以覆盖任何内存。

你添加读取方法，以便在需要的情况下创建额外的草图来读取数据，例如，如果你想复查数据、将芯片（数据）移动到另一个 Arduino，或使用另一个草图来处理数据。

让我们开始吧。你使用 I2C 库（称为 `Wire`）与 EEPROM 交互。打开一个新的草图，并输入以下内容：

```
#include 
#define FIRST_SAMPLE 0x02  // 第一个样本的第一个位置
#define MEM_ADDR 0x50      // EEPROM 地址
#define BUTTON_PIN 0x02    // 按钮引脚
#define EEPROM_SIZE 32768  // 24LC256 的大小
#define SAMPLE_BYTES 2     // 样本的字节数
int next_index = 0;        // 第一个样本的地址
```

这些语句包括 `Wire` 库并定义了你在草图中使用的一系列常量。注意，你有一个第一个样本的地址（芯片上内存的位置），芯片的地址，一个用于按钮的引脚，芯片的最大大小（对于 256 芯片），以及每个样本的字节数。

你需要一些方法。你需要能够将单个字节写入内存，存储一个样本，读取一个字节，以及读取一个样本。让我们看看这些方法的最简单形式——读取字节方法。在以下代码中，`address` 指的是 EEPROM 芯片的地址，`index` 是你想要访问的内存位置：

```
byte read_byte(int address, unsigned int index)  {
byte data = 0xFF;
Wire.beginTransmission(address);
Wire.write((int)(index >> 8));   // MSB
Wire.write((int)(index & 0xFF)); // LSB
Wire.endTransmission();
Wire.requestFrom(address,1);
if (Wire.available()) {
data = Wire.read();
}
return data;
}
```

注意与芯片通信的过程。首先，你开始与芯片的传输，发送你打算读取的地址，然后结束传输。地址是一个双字节值，这些语句显示了如何操作字节来形成一个字（两个字节）。下一个方法 `requestFrom()` 告诉芯片你想要读取一个字节。如果芯片准备好了，你读取数据。最后，你将值返回给调用者。

你使用相同的格式进行你希望与芯片一起使用的每个操作。让我们看看写入方法，将单个字节写入芯片：

```
void write_byte(int address, unsigned int index, byte data) {
Wire.beginTransmission(address);
Wire.write((int)(index >> 8));   // MSB
Wire.write((int)(index & 0xFF)); // LSB
Wire.write(data);
Wire.endTransmission();
delay(5);
}
```

注意，你有相同的设置——你开始传输并设置指定的索引的值。不同的是，你在结束传输之前发送数据（写入它）。

但你怎么知道写入的是哪个地址（或索引）？而不是随意或以某种不合理的顺序写入数据，让我们使用索引 0 的第一个字节来存储数据样本的数量（或行数），并使用第二个字节来存储每个样本消耗的字节数（或列数）。这样，你使数据更容易阅读，因为它是一致的，并且在重新启动时更容易管理。

实际上，让我们添加一个名为 `sample_data()` 的新方法来写入一些数据，并在启动时显示 EEPROM 中的数据内容。回想一下，对于 Arduino，如果你想在启动时执行一个方法一次，你将其放在 `setup()` 方法中。以下显示了如何使用现有的读取方法从 EEPROM 读取数据并在串行监视器中显示信息：

```
void sample_data(void) {
int bytes_per_sample = SAMPLE_BYTES;
byte buffer[SAMPLE_BYTES];
next_index = read_byte(MEM_ADDR, 0);
bytes_per_sample = read_byte(MEM_ADDR, 1);
Serial.print("字节指针: ");
Serial.println(next_index, DEC);
Serial.print("每个样本的字节数: ");
Serial.println(bytes_per_sample, DEC);
Serial.print("样本数量:");
Serial.println((next_index/bytes_per_sample)-1, DEC);
// 添加一些样本数据
record_sample(MEM_ADDR, 6011);
record_sample(MEM_ADDR, 8088);
// 读取样本数据的示例 - 读取最后两个值
read_sample(MEM_ADDR, next_index-(SAMPLE_BYTES * 2), buffer);
Serial.print("第一个值: ");
Serial.println((int)(buffer[0] << 8) + (int)buffer[1]);
read_sample(MEM_ADDR, next_index-SAMPLE_BYTES, buffer);
Serial.print("第二个值: ");
Serial.println((int)(buffer[0] << 8) + (int)buffer[1]);
}
```

这种技术通过在启动时运行如下所示的 dump 方法来验证代码是否正常工作变得很容易。本质上，你创建了一个简单的自诊断机制，你可以用它来检查数据的状态。如果在启动时看到任何无效数据，你知道出了问题：

```
void setup(void) {
Serial.begin(115200);
while (!Serial);
Wire.begin();
Serial.println("欢迎使用 Arduino 外部 EEPROM 项目。");
initialize(MEM_ADDR);
sample_data();
}
```

但是等等！如果遇到未初始化的 EEPROM，这段代码会做什么？在这种情况下，你可以创建一个特殊的方法来初始化 EEPROM。以下代码显示了`initialize()`方法：

```
void initialize(int address) {
// 清除内存
// 注意：将'10'替换为 EEPROM_SIZE 以擦除所有数据
for (int i = 0; i < 10; i++) {
write_byte(address, i, 0xFF);
}
write_byte(address, 0, FIRST_SAMPLE);
write_byte(address, 1, SAMPLE_BYTES);
Serial.print("地址 0x");
Serial.print(address, HEX);
Serial.println("的 EEPROM 已初始化。");
}
```

你使用`write_byte()`方法将字节数设置为 0，并使用之前定义的每个样本的字节数常量。该方法首先将 0xFF 写入前 10 个字节，以确保你没有存储任何数据；然后将字节数写入索引 0，并将每个样本的字节数写入索引 1。你添加了一些打印语句以提供反馈。

但这个方法是如何被调用的？一种方法是将它放在你的`setup()`方法中，作为调用初始化 Wire 库之后的第一个调用，但这意味着你将不得不注释掉其他方法，加载草图，执行它，删除方法，然后重新加载。这似乎是额外的很多工作。更好的方法是使用按钮来触发这个方法。下面的`loop()`方法显示了执行此操作的代码：

```
if (digitalRead(BUTTON_PIN) == LOW) {
initialize(MEM_ADDR);
delay(500); // 防抖动
}
```

现在，你不仅可以读取和写入字节，还可以初始化芯片，但你还需要能够读取样本，以防你想要在另一个草图中使用芯片来处理数据。以下代码显示了一个读取样本的方法：

```
void read_sample(int address, unsigned int index, byte *buffer) {
Wire.beginTransmission(address);
Wire.write((int)(index >> 8));   // MSB
Wire.write((int)(index & 0xFF)); // LSB
Wire.endTransmission();
Wire.requestFrom(address, SAMPLE_BYTES);
for (int i = 0; i < SAMPLE_BYTES; i++) {
if (Wire.available()) {
buffer[i] = Wire.read();
}
}
}
```

注意，你形成了一个类似于`read_byte()`的事件序列。但而不是读取一个字节，你使用一个循环来读取样本的字节数。你还需要一个方法来将样本存储（写入）到芯片：

```
void write_sample(int address, unsigned int index, byte *data) {
Wire.beginTransmission(address);
Wire.write((int)(index >> 8));   // MSB
Wire.write((int)(index & 0xFF)); // LSB
Serial.print("START: ");
Serial.println(index);
for (int i = 0; i < SAMPLE_BYTES; i++) {
Wire.write(data[i]);
}
Wire.endTransmission();
delay(5); // 等待芯片写入数据
}
```

再次强调，这种方法与`write_byte()`方法类似，但您使用循环来为样本写入字节。请注意，您包含了一个调试语句来显示使用的起始索引。您这样做是为了在多次运行草图时查看值是否增加。

注意

您可能已经注意到，我在`*_byte()`和`*_sample()`方法之间重复了代码。我这样做是为了代码的清晰性，但这并不是绝对必要的。例如，如果您将`*_sample()`方法更改为使用一个额外的参数来指示要读取/写入的字节数，则可以合并代码。我将此优化留给你作为练习。

还有一个需要考虑的方法。回想一下，您使用存储在索引 0 处的计数器来记录写入的样本数量。`write_sample()`方法只是将样本写入特定索引。您需要的是一个管理样本计数器并存储样本的方法。因此，您创建了一个`record_sample()`方法来处理更高级的操作：

```
void record_sample(int address, int data) {
byte sample[SAMPLE_BYTES];
sample[0] = data >> 8;
sample[1] = (byte)data;
write_sample(address, next_index, sample);
next_index += SAMPLE_BYTES;
write_byte(address, 0, next_index);
}
```

请注意，您如何跟踪样本数量和下一个样本的下一个索引。您使用之前创建的变量，并将其增加样本的字节数。这样，您始终知道下一个地址是什么，而无需首先读取样本数量并计算索引。最后一个方法更新样本数量值。

现在，您已经拥有了所有构建块，列表 7-1 显示了此草图的完整代码。将草图保存为`external_eeprom.ino`。请注意，在草图中，您不包括任何从传感器读取的代码。我为了简洁起见省略了这部分，并在`setup()`方法中包含了一些调试语句（以粗体显示），以显示如何记录样本。确保在修改草图以使用传感器时删除这些语句。

# 传感器网络 第二版

## 传感器网络示例 Arduino 外部 EEPROM 数据存储

此项目演示了如何将传感器数据保存到/从外部 EEPROM 芯片中。

```cpp
#include <Wire.h>

#define FIRST_SAMPLE 0x02 // 首个样本的位置
#define MEM_ADDR 0x50     // EEPROM 地址
#define BUTTON_PIN 0x02   // 按钮引脚
#define EEPROM_SIZE 32768 // 24LC256 的大小
#define SAMPLE_BYTES 2    // 样本的大小（以字节为单位）

int next_index = 0;       // 首个样本的地址

/* 初始化芯片，清除数据 */
void initialize(int address) {
  // 清除内存
  // 注意：将 '100' 替换为 EEPROM_SIZE 以清除所有数据
  for (int i = 0; i < 100; i += 2) {
    write_sample(address, i, 0);
  }
  next_index = 0;
  write_byte(address, 0, next_index);
  Serial.print("EEPROM 在地址 0x");
  Serial.print(address, HEX);
  Serial.println(" 上已初始化。");
}

/* 写入一个样本（2 字节）到索引（偏移量）。 */
void write_sample(int address, unsigned int index, int data) {
  Wire.beginTransmission(address);
  Wire.write((int)(index >> 8));   // MSB
  Wire.write((int)(index & 0xFF)); // LSB
  Wire.write(data >> 8);
  Wire.write(data & 0xFF);
  Wire.endTransmission();
  delay(5);
}

/* 从索引（偏移量）读取样本。 */
void read_sample(int address, unsigned int index, byte *buffer) {
  Wire.beginTransmission(address);
  Wire.write((int)(index >> 8));   // MSB
  Wire.write((int)(index & 0xFF)); // LSB
  Wire.endTransmission();
  Wire.requestFrom(address, SAMPLE_BYTES);
  for (int i = 0; i < SAMPLE_BYTES; i++) {
    buffer[i] = Wire.read();
  }
}

/* 写入一个字节到索引（偏移量）。 */
void write_byte(int address, unsigned int index, byte data) {
  Wire.beginTransmission(address);
  Wire.write((int)(index >> 8));   // MSB
  Wire.write((int)(index & 0xFF)); // LSB
  Wire.write(data);
  Wire.endTransmission();
  delay(5);
}

/* 从索引（偏移量）读取一个字节。 */
byte read_byte(int address, unsigned int index) {
  byte data;
  Wire.beginTransmission(address);
  Wire.write((int)(index >> 8));   // MSB
  Wire.write((int)(index & 0xFF)); // LSB
  Wire.endTransmission();
  Wire.requestFrom(address,1);
  if (Wire.available()) {
    data = Wire.read();
  }
  return data;
}

/* 将样本保存到数据芯片并增加下一个地址计数器。 */
void record_sample(int address, int data) {
  byte sample[SAMPLE_BYTES];
  sample[0] = data >> 8;
  sample[1] = (byte)data;
  write_sample(address, next_index, sample);
  next_index += SAMPLE_BYTES;
  write_byte(address, 0, next_index);
}

/* 示例写入数据样本 */
void sample_data(void) {
  int bytes_per_sample = SAMPLE_BYTES;
  byte buffer[SAMPLE_BYTES];
  next_index = read_byte(MEM_ADDR, 0);
  bytes_per_sample = read_byte(MEM_ADDR, 1);
  Serial.print("字节指针: ");
  Serial.println(next_index, DEC);
  Serial.print("每个样本的字节数: ");
  Serial.println(bytes_per_sample, DEC);
  Serial.print("样本数量:");
  Serial.println((next_index/bytes_per_sample)-1, DEC);

  // 添加一些样本数据
  record_sample(MEM_ADDR, 6011);
  record_sample(MEM_ADDR, 8088);

  // 读取样本数据的示例 - 读取最后两个值
  read_sample(MEM_ADDR, next_index-(SAMPLE_BYTES * 2), buffer);
  Serial.print("第一个值: ");
  Serial.println((int)(buffer[0] << 8) + (int)buffer[1]);

  read_sample(MEM_ADDR, next_index-SAMPLE_BYTES, buffer);
  Serial.print("第二个值: ");
  Serial.println((int)(buffer[0] << 8) + (int)buffer[1]);
}

void setup(void) {
  Serial.begin(115200);
  while (!Serial);
  Wire.begin();
  Serial.println("欢迎使用 Arduino 外部 EEPROM 项目。");
  initialize(MEM_ADDR);
  sample_data();
}

void loop() {
  delay(2000);
  if (digitalRead(BUTTON_PIN) == LOW) {
    initialize(MEM_ADDR);
    delay(500); // 防抖动
  }
  //
  // 在此处读取传感器数据并记录样本
  //
  sample_data();
}
```

列表 7-1
在外部 EEPROM 上存储和检索数据

请注意，您包括了一些额外的语句，通过串行监视器来传达草图的进度。花些时间检查这些语句，以便您熟悉草图运行时的预期结果。

**提示**

如果您想对芯片进行写保护，请断开 `WP` 引脚。这样做会使芯片只读。

### 测试草图

要测试草图，请确保代码可以编译，并且您的硬件设置正确。当您有一个可以编译的草图时，将其上传到 Arduino 并启动串行监视器。

当草图首次加载时，您需要按按钮来初始化 EEPROM。这是因为芯片上的值对于新芯片来说是未初始化的。您只需在第一次运行草图时这样做。一旦完成，您应该看到类似于列表 7-2 的输出。

```
欢迎使用 Arduino 外部 EEPROM 项目。
EEPROM 在地址 0x50 上已初始化。
字节指针: 2
每个样本的字节数: 2
样本数量: 0
START: 2
START: 4
第一个值: 6011
第二个值: 8088
字节指针: 6
每个样本的字节数: 2
样本数量: 2
START: 6
START: 8
第一个值: 6011
第二个值: 8088
字节指针: 10
每个样本的字节数: 2
样本数量: 4
START: 10
START: 12
第一个值: 6011
第二个值: 8088
EEPROM 在地址 0x50 上已初始化。
字节指针: 2
每个样本的字节数: 2
样本数量: 0
START: 2
START: 4
第一个值: 6011
第二个值: 8088
字节指针: 6
每个样本的字节数: 2
样本数量: 2
START: 6
START: 8
第一个值: 6011
第二个值: 8088
```

列表 7-2
EEPROM 示例的串行监视器输出

您看到了类似的内容吗？如果您再次运行草图（例如，通过按*复位*按钮），您应该看到从 `write_sample()` 方法中获取的起始索引值增加。试试看。

在多次执行“在非易失性存储器中保存数据”之后，按一下按钮并注意会发生什么。如列表 7-2 所示，起始索引被重置，下一个样本存储在内存的起始位置。

### 更多乐趣

这个项目的草图有很多潜力。毫无疑问，你可以想到很多可以用这个代码做的事情。以下是一些改进代码和实验使用外部 EEPROM 的建议：

*   为嵌入式项目添加一些视觉辅助工具（没有串行监视器功能的盒子）。你可以添加一个 LED，当芯片上有数据时它会发光。你还可以添加一组七段 LED 来显示存储的数据样本数量。

*   改进代码的可重用性。首先，删除之前在读写方法中描述的冗余，然后将代码移动到类中，以便更容易在其他草图中使用 EEPROM。

*   添加第二个 EEPROM 芯片以扩展可用的存储空间。提示：你需要将每个芯片设置到不同的地址，但使用的方法是相同的。

*   可能更容易，更符合 Arduino 的硬件黑客元素，是将 EEPROM 移动到另一个 Arduino 上并读取存储的所有值。这展示了 EEPROM 芯片的非易失性。

**注意**

使用适当的接地以避免静电放电（ESD）损坏芯片。

## 项目：将数据写入 SD 卡

除了 EEPROM 芯片外，你还可以通过将数据写入 SD 驱动器在 Arduino 上本地存储数据。SD 驱动器是存储数据的良好选择，因为数据存储在文件中，其他设备可以读取（并写入）。

例如，尽管将数据写入 EEPROM 芯片并不困难，但在个人计算机上读取该芯片需要为 Arduino 编写一个草图来传输数据。然而，SD 卡可以从 Arduino（一旦文件关闭）中取出并插入到连接到个人计算机的 SD 驱动器中，允许你直接读取文件。因此，SD 卡是传感器网络的更好选择，其中你的传感器节点不是通过网络或其他无线连接连接的。

有几种选择可以将 SD 卡读卡器添加到 Arduino 中。最受欢迎的两种是 Arduino 以太网盾和 SparkFun 的 microSD 盾牌([`www.sparkfun.com/categories/240`](http://www.sparkfun.com/categories/240))。如果你使用 Arduino 以太网盾，你可以使用网络功能和 SD 卡一起使用。来自各种供应商的许多类似设备可供选择。

Adafruit 还提供 Arduino 数据记录盾牌，带有板载 SD 驱动器([`www.adafruit.com/product/1141`](http://www.adafruit.com/product/1141))。数据记录盾牌还包括 RTC，这使得可以存储日期和时间以及样本。我将在下一个项目中讨论使用 RTC。

提示

microSD 盾牌和数据记录盾牌都提供原型区域，你可以使用它来安装你的传感器组件，甚至是一个 XBee 模块。

SD 驱动器允许你创建一个混合节点，其中你可以在本地存储数据，并将其传输到网络中的另一个节点。这种冗余是你在传感器网络中构建耐用性的方法之一。例如，如果一个节点通过网络与其他节点断开连接，它仍然可以本地记录其数据。尽管恢复数据是一个手动过程（你必须去取 SD 卡），但数据可以恢复的事实意味着网络可以在不丢失数据的情况下生存网络故障。

可以使用 EEPROM 作为本地存储备份选项，但 EEPROM 更难使用，不如 SD 卡耐用，存储容量相同，也不容易在其他设备中使用。

还有一个其他非常重要的事情需要考虑，那就是构建耐用的传感器节点。如果你不知道数据存储的时间，即使有本地数据备份也可能没有帮助。Arduino 没有超过有限精度周期的时间记录能力。因此，如果你没有可以与其他数据相关联的任何类型的时戳来存储本地数据，那么采集的样本可能除了序列本身（值的顺序）之外没有意义。

为了减轻这种情况，你可以在 Arduino 上添加一个 RTC 模块。RTC 允许你存储样本被采集的日期和时间。如果你试图绘制随时间变化的值或想知道何时发生异常或有趣的事件，这些信息可能至关重要。

#### 硬件设置

这个项目的硬件使用 Arduino 以太网盾、SparkFun 的 microSD 盾牌（已安装 SD 卡）或 Adafruit 的数据记录盾牌。为了简单起见，我使用了 Arduino 以太网盾，并展示了使用 microSD 盾牌或数据记录盾牌（通过`#define`语句）所需的代码更改。

你还需要 RTC 模块。Adafruit 有一个性能非常好的产品，包括一个板载电池，即使在 Arduino 断电时也能为时钟供电。Adafruit 的 DS1307 实时时钟模块套件([`www.adafruit.com/product/3296`](http://www.adafruit.com/product/3296))是一个出色的模块，可以添加到你的项目中。图 7-4 显示了 Adafruit RTC 模块。

![../images/313992_2_En_7_Chapter/313992_2_En_7_Fig4_HTML.jpg](img/313992_2_En_7_Fig4_HTML.jpg)

图 7-4

DS1307 实时时钟模块（由 Adafruit 提供）

SparkFun 还有一个名为实时时钟模块的产品([`www.sparkfun.com/products/99`](http://www.sparkfun.com/products/99))，它使用与 Adafruit 提供相同的 DS1307 芯片和接口。你可以在这个项目中使用任何一个。

注意

Adafruit RTC 模块需要组装。SparkFun 的 RTC 模块不需要。

RTC 模块使用 I2C 接口，易于连接到 Arduino。只需将 5V 电源连接到 5V 引脚，将地连接到 GND 引脚，将 SDA 引脚连接到 Arduino 的 4 号引脚，将 SCL 引脚连接到 Arduino 的 5 号引脚。图 7-5 显示了连接 RTC 模块的接线图。

![../images/313992_2_En_7_Chapter/313992_2_En_7_Fig5_HTML.jpg](img/313992_2_En_7_Fig5_HTML.jpg)

图 7-5

带有以太网盾和 RTC 模块的 Arduino

注意，如果使用 SparkFun microSD 盾牌，接线连接将相同。

对于这个项目，我们将使用 Adafruit 数据记录盾牌和 Arduino Uno Wi-Fi，以保持接线数量最少。实际上，你只需要将盾牌插入你的 Uno，然后就可以出发了！图 7-6 显示了数据记录盾牌的外观。

![../images/313992_2_En_7_Chapter/313992_2_En_7_Fig6_HTML.jpg](img/313992_2_En_7_Fig6_HTML.jpg)

图 7-6

Adafruit 数据记录盾牌（由 Adafruit 提供）

注意，如果你没有数据记录盾牌，你可以使用前面描述的 RTC 模块。

#### 软件设置

在安装好数据记录盾片后，您就可以开始编写代码将数据写入 SD 卡了。在给板子供电之前，请务必插入一张格式化的 SD 卡。但首先，您必须从 Adafruit 下载并安装 RTC 库（[`https://github.com/adafruit/RTClib`](https://github.com/adafruit/RTClib)）。

回想一下，要安装库，我们打开 *Sketch* ➤ *Include Library* ➤ *Library Manager*，然后，一旦它加载了所有头文件，输入 RTCLib 并从 Adafruit 选择库，然后点击 *Install* 来安装它。图 7-7 展示了本项目使用的库。

![../images/313992_2_En_7_Chapter/313992_2_En_7_Fig7_HTML.jpg](img/313992_2_En_7_Fig7_HTML.jpg)

图 7-7

在库管理器中安装 Adafruit RTCLib

一旦库下载并安装（并且您已重启 Arduino IDE），您就可以开始一个新的名为 `sd_file_example.ino` 的 sketch。在 sketch 中输入以下代码以指定您需要使用的模块。您需要 Wire、RTC、SD 和 String 库：

```
#include 
#include "RTClib.h"
#include 
#include 
```

接下来，您需要定义用于与 SD 驱动器通信的引脚。以下是为前面描述的三个 SD 驱动器选项的定义。我在这个例子中使用的是以太网盾片；但如果您不使用以太网盾片，您可以取消注释该行，并取消注释与您使用的盾片对应的行。您还需要为存储样本的文件名定义一个名称。请注意，当使用格式化为 FAT 的 microSD 时，我们必须使用 8.3 文件名格式。⁵³

```
// Arduino 以太网盾片的引脚分配
// #define SD_PIN 4
// SparkFun microSD 盾片的引脚分配
//#define SD_PIN 8
// Adafruit 数据记录盾片的引脚分配
#define SD_PIN 10
// 传感器数据文件 - 需要使用 8.3 文件名
#define SENSOR_DATA "sensdata.txt"
```

现在您需要声明一些变量。您需要一个用于 RTC 模块的和一个用于 SD 驱动器上使用的文件的变量。请注意，我使用了 `RTC_PCF8523` 模块，因为数据记录盾片有这个 RTC 模块。请确保使用与您的 RTC 芯片匹配的 RTC 模块。

```
RTC_PCF8523 rtc;
File sensor_data;
```

在完成初步设置后，您需要一个将传感器样本保存到 SD 卡的方法。该方法必须从 RTC 模块读取日期和时间，接受样本作为参数，并存储数据。在这个例子中，您首先放置日期和时间，然后是样本值。将此方法命名为 `record_sample()`。

使用 RTC 库从 RTC 模块读取数据很容易。您只需使用库通过 `now()` 方法获取当前日期和时间。从那里，您可以调用方法来获取月份、日期、年份、小时等。将字符串写入文件可以通过多种方式完成。我使用了字符串类来构建字符串。您可以使用您喜欢的任何其他方法：

```
// 捕获日期和时间
DateTime now = rtc.now();
```

写入文件非常简单。您只需以写入模式（`FILE_WRITE`）打开文件，这会自动允许任何写入都写入文件的末尾（追加）。这很好，因为您不必担心查找或确定文件指针在文件中的位置。打开文件返回一个文件对象实例，您可以使用它来写入数据。打开文件（一旦打开）只需要一个方法调用。以下代码展示了使用 SD 库打开文件并写入数据的简化调用集。我留了 `record_sample()` 方法的细节，供您在列表 7-2 中探索：

```
// 打开文件
sensor_data = SD.open(SENSOR_DATA, FILE_WRITE);
// 保存数据
sensor_data.write(1234);
sensor_data.write("\n");
// 关闭文件
sensor_data.close();
```

当然，您需要一些东西来正确设置组件和库。`setup()` 方法应包含，至少，对 `Serial`、`Wire` 和 `RTC` 库的初始化（通过调用它们的 `begin()` 方法），以及对 `SD` 库的调用以开始与 SD 驱动器的通信。以下是为这些步骤所需的代码片段。请注意，您还根据 sketch 的最后编译日期和时间初始化 RTC 的日期和时间（实际上是上传时的日期和时间）：

```
void setup () {
Serial.begin(115200);
while(!Serial);
Wire.begin();
rtc.begin();
if (!rtc.initialized()) {
Serial.println("RTC is NOT running!");
// 将时间设置为编译的日期和时间
rtc.adjust(DateTime(__DATE__, __TIME__));
}
// 禁用 w5100 SPI（如果需要）
// pinMode(10,OUTPUT);
// digitalWrite(10,HIGH);
// 初始化 SD 卡。
Serial.print("Initializing SD card...");
if (!SD.begin(SD_PIN)) {
Serial.println("initialization failed!");
return;
}
Serial.println("initialization done.");
...
}
```

请注意，您还有代码来关闭以太网 W5100 SPI 接口。这仅适用于以太网盾片，并且仅在您不打算使用网络功能时才需要。

还有一件事您可能想要添加。您可能想要检查是否可以读取 SD 卡上的文件。仅初始化 `SD` 库是不够的。SD 驱动器可能能够正确通信，但您可能无法打开或创建卡上的文件。将以下代码添加到 `setup()` 方法中作为额外的检查。在这种情况下，您检查文件是否存在，如果不存在，则尝试创建文件。如果在打开调用中发生错误，您会打印一条消息：

```
// 检查文件。如果不存在，则创建
if (!SD.exists(SENSOR_DATA)) {
Serial.print("Sensor data file does not exist. Creating file...");
sensor_data = SD.open(SENSOR_DATA, FILE_WRITE);
if (!sensor_data) {
Serial.println("ERROR: Cannot create file.");
}
else {
sensor_data.close();
Serial.println("done.");
}
}
```

`loop()` 方法是放置对 `record_sample()` 方法的调用的地方。在这种情况下，为了简洁起见，请将 `loop()` 方法留空。您可以在其中添加自己的代码来读取传感器，并对每个样本调用 `record_sample()` 方法。

列表 7-3 展示了本项目的完整代码。尽管到目前为止的解释都是关于 sketch 的关键部分，但请注意，列表添加了额外的错误处理代码，以确保 SD 驱动器正确初始化，文件存在并且可以写入。

```
/**
《传感器网络 第二版》
传感器网络示例 Arduino SD 卡数据存储
此项目演示了如何将传感器数据保存到
microSD 卡。
*/
#include 
#include "RTClib.h"
#include 
#include 
// Arduino 以太网盾的引脚分配
//#define SD_PIN 4
// SparkFun microSD 盾的引脚分配
//#define SD_PIN 8
// Adafruit 数据记录盾的引脚分配
#define SD_PIN 10
// 传感器数据文件 - 需要使用 8.3 文件名
#define SENSOR_DATA "sensdata.txt"
RTC_PCF8523 rtc;
File sensor_data;
void record_sample(int data) {
// 打开文件
sensor_data = SD.open(SENSOR_DATA, FILE_WRITE);
if (!sensor_data) {
Serial.println("ERROR: Cannot open file. Data not saved!");
return;
}
// 捕获日期和时间
DateTime now = rtc.now();
String timestamp(now.month(), DEC);
timestamp +=("/");
timestamp += now.day();
timestamp +=("/");
timestamp += now.year();
timestamp +=(" ");
timestamp += now.hour();
timestamp +=(":");
timestamp += now.minute();
timestamp +=(":");
timestamp += now.second();
timestamp +=(" ");
// 保存传感器数据
sensor_data.write(&timestamp[0]);
String sample(data, DEC);
sensor_data.write(&sample[0]);
sensor_data.write("\n");
// 反馈数据
Serial.print("Sample: ");
Serial.print(timestamp);
Serial.print(data, DEC);
Serial.println();
// 关闭文件
sensor_data.close();
}
void setup () {
Serial.begin(115200);
while(!Serial);
Wire.begin();
rtc.begin();
if (!rtc.initialized()) {
Serial.println("RTC is NOT running!");
// 设置时间为编译的日期和时间
rtc.adjust(DateTime(__DATE__, __TIME__));
}
// 禁用 w5100 SPI
// pinMode(10,OUTPUT);
// digitalWrite(10,HIGH);
// 初始化 SD 卡。
Serial.print("Initializing SD card...");
if (!SD.begin(SD_PIN)) {
Serial.println("initialization failed!");
return;
}
Serial.println("initialization done.");
// 检查文件。如果不存在则创建
if (!SD.exists(SENSOR_DATA)) {
Serial.print("Sensor data file does not exist. Creating file...");
sensor_data = SD.open(SENSOR_DATA, FILE_WRITE);
if (!sensor_data) {
Serial.println("ERROR: Cannot create file.");
}
else {
sensor_data.close();
Serial.println("done.");
}
}
// 记录一些测试样本。
record_sample(1);
record_sample(2);
record_sample(3);
}
void loop () {
// 在此处读取传感器数据并使用 record_sample()记录
}
Listing 7-3
在 SD 卡上存储数据
```

我为 `setup()` 方法添加了调试语句，用于说明目的并确保草图正常工作。将这些调用放在 `setup()` 方法中允许您加载草图（或重启 Arduino）并检查 SD 卡的内容，以查看代码是否工作。如果您将这些语句放在 `loop()` 方法中，那么根据您何时关闭 Arduino（拔掉电源），您可能不知道添加了多少行，甚至不知道文件是否正确关闭。将 `record_sample()` 语句放在 `setup()` 方法中意味着您有预期的输出要检查。

提示

如果您遇到 SD 驱动初始化错误，请检查定义部分中使用的引脚分配，以确保您使用的是 SD 驱动器/盾的正确引脚。

如果您遇到文件写入或打开错误，请确保 SD 卡格式化为 FAT 分区，SD 卡未设置为写保护，并且您可以使用个人计算机在该驱动器上创建和读取文件。

### 测试草图

要测试草图，请确保代码可以编译并且您的硬件设置正确。一旦您有一个可以编译的草图，将其上传到 Arduino 并启动串行监视器。以下代码显示了串行监视器中的预期输出：

```
Initializing SD card...initialization done.
Sample: 2/29/2020 16:34:27 1
Sample: 2/29/2020 16:34:27 2
Sample: 2/29/2020 16:34:28 3
```

注意

第一次运行草图时，您可能会看到有关初始化 SD 卡和创建文件的消息。这是正常的。随后的运行（Arduino 的重启）可能不会显示这些消息。

如果您多次运行草图（如所写），则每次草图初始化时都会在文件末尾插入三行。这是因为您在`setup()`方法中放置了`record_sample()`调用来进行调试。在您读取传感器后，这些调用会自然地放在`loop()`方法中。以下代码显示了运行草图（启动 Arduino）四次后的文件内容示例：

```
2/29/2020 16:31:8 1
2/29/2020 16:31:8 2
2/29/2020 16:31:8 3
2/29/2020 16:34:27 1
2/29/2020 16:34:27 2
2/29/2020 16:34:28 3
```

如果您检查文件并发现比预期的更多条目集，请尝试从文件中删除数据，启动 Arduino，然后按两次*重置*按钮。当您查看内容时，您应该看到正好三组条目（一组是初始启动，因为草图最初就在内存中，一组是每次重启 Arduino 时）。

如果您看到只有部分集合（每个集合少于三行），请确保在关闭 Arduino 电源之前允许 Arduino 启动。最好使用串行监视器，等待所有三个语句都回显到监视器后再关闭 Arduino。

如果出现草图编译无误且串行监视器中没有错误显示，但数据文件为空的情况，请确保卡可用且未损坏。尝试使用 FAT 文件格式重新格式化卡。

小心处理

MicroSD 卡非常脆弱。如果处理不当或受到 ESD 或磁场的影响，很容易损坏。如果您的卡无法正常工作且无法重新格式化，则可能已损坏到无法使用。您可以尝试使用来自[`sdcard.org`](http://sdcard.org)的格式化程序，但如果它失败，则您的卡已不再可用。到目前为止，这只发生在我身上一次。

现在您已经检查了在 Arduino 上本地存储数据的两种主要方法，让我们看看 Raspberry Pi 的可选方案。

## Raspberry Pi 的本地存储选项

由于 Raspberry Pi 是一台个人电脑，它具有创建、读取和写入文件的能力。尽管可能可以通过 GPIO 引脚连接 EEPROM，但为什么要这样做呢？鉴于编程的简便性和使用文件的便利性，几乎没有必要使用另一种存储形式。

您也知道 Raspberry Pi 可以用多种方式编程，其中最流行的一种是 Python.^(⁵⁴) 在 Python 中处理文件非常简单，并且是默认库的本地功能。这意味着您不需要添加任何内容即可使用文件。

以下项目演示了在 Python 中处理文件的简便性。在线 Python 文档详细解释了读取和写入文件([`https://docs.python.org/2/tutorial/inputoutput.html#reading-and-writing-files`](https://docs.python.org/2/tutorial/inputoutput.html%2523reading-and-writing-files))。

您会注意到，文件的位置无关紧要——无论是在 SD 卡上还是在附加的 USB 驱动器上。您只需要知道您想要存储数据的位置（文件夹）的路径，并将其传递给`open()`方法。

熟练的 Python 程序员^(⁵⁵)知道 Python 库包含用于操作文件夹、导航路径等更多功能的附加库和类。有关更多信息，请查看 Python 文档中的 OS 和 Sys 库。例如，查找`normpath()`和`Path`^(⁵⁶)类。

### 项目：将数据写入文件

本项目演示了使用 Python 在树莓派上操作文件是多么简单。由于不需要额外的硬件或软件库，我可以跳过那些部分，直接进入代码。

启动树莓派，登录。使用以下命令（或类似命令）打开一个新文件：

```
nano file_io_example.py
```

您需要将文件命名为以.py 扩展名结尾，以表明它是一个 Python 脚本。在文件中输入以下代码：

```
import datetime
with open("/home/pi/sample_data.txt", "a+") as my_file:
my_file.write("{0} {1}\n".format(datetime.datetime.now(), 101))
```

在这个例子中，您首先导入`datetime`库。您使用`datetime`来捕获当前日期和时间。接下来，您使用较新的`with`子句打开文件（请注意，您正在使用 Pi 用户的家目录），并向文件写入一行（您不需要关闭文件——当执行离开`with`子句的作用域时，会自动为您关闭）。如果您更喜欢使用显式的打开和关闭，请随意这样做。

注意`open()`方法。它接受两个参数——文件路径和名称以及打开文件的模式。您使用"`a+`"来追加到文件（`a`）并在文件不存在时创建文件（`+`）。其他值包括 r 用于读取和 w 用于写入。其中一些可以组合：例如，"`rw+`"在文件不存在时创建文件，并允许读写数据。

注意

使用写入模式会截断文件。对于大多数需要存储传感器样本的情况，您应使用追加模式。

对于每次执行，您应该看到一行具有略微不同的时间值，这对应于脚本运行的时间。要执行文件，请使用以下命令：

```
python ./file_io_example.py
```

尝试运行脚本。如果遇到错误，请检查代码并纠正任何语法错误。如果您在打开文件时遇到问题（在运行脚本时看到 I/O 错误），请尝试检查您使用的文件夹的权限。尝试多次运行脚本，然后显示文件的内容。以下代码显示了本项目完整的命令序列：

```
$ nano file_io_example.py
$ python ./file_io_example.py
$ python ./file_io_example.py
$ python ./file_io_example.py
$ python ./file_io_example.py
$ python ./file_io_example.py
$ python ./file_io_example.py
$ python ./file_io_example.py
$ more sample_data.txt
2020-02-29 16:50:34.076657 101
2020-02-29 16:53:23.252384 101
2020-02-29 16:53:24.078429 101
2020-02-29 16:53:24.680599 101
2020-02-29 16:53:25.676225 101
2020-02-29 16:53:26.324482 101
```

您得到了类似的结果吗？如果没有，请纠正任何错误并再次尝试，直到您得到类似的结果。正如您从这个简单的例子中可以看到，使用树莓派上的 Python 写入文件非常简单。

## 远程存储选项

远程存储意味着数据被发送到另一个节点或系统进行记录。这通常需要与远程系统进行某种形式的通信或网络连接。传感器网络本质上是有连接的，因此可以利用远程存储。

为了给您一个概念，考虑一个连接到基于树莓派的节点的 Arduino 传感器节点和一个 XBee 模块。假设您还希望将样本数据写入文件。而不是在 Arduino 节点上使用 SD 卡来存储数据，您可以将这些数据发送到基于树莓派的节点，并将数据存储在该节点上的文件中。主要动机是，在树莓派上通过 Python 使用文件要容易得多。如果您还考虑了可能拥有多个带有 XBee 模块的 Arduino 传感器节点的情况，您可以使用基于树莓派的节点作为数据聚合器，将所有数据存储在单个文件中。

单文件或多文件？

在讨论存储聚合数据时，我有时会收到这个问题。如果您的数据相似（例如，温度），您可以考虑将类似传感器的数据存储在同一个文件中。但是，如果数据不同（例如，一个节点的温度和另一个节点的湿度），您应考虑使用不同的文件。这使得读取文件更容易，因为您不需要编写代码（或使用工具）来分离数据。

但是，您真的只是在谈论将数据存储在文件中吗？答案是：不是。有许多机制可以用于远程存储数据。尽管将数据存储在文件中是最简单的方式，但您也可以将数据存储在云中或远程数据库服务器上。

如果您熟悉使用数据库存储和检索数据，这种方法可能会吸引您——尤其是如果您计划稍后使用其他工具处理数据。例如，您可能想进行统计分析或创建跟踪样本随时间变化的图表。由于与数据库一起工作是一个复杂的话题，我将在接下来的几章中探讨这种远程存储形式。

您已经看到使用文件是多么容易，但关于将数据存储在云中呢？那是什么意思？简单地说，将数据存储在云中涉及使用基于云的数据存储服务接收您的数据并以某种方式托管它。最受欢迎的形式是将数据呈现给互联网上的其他人供他们查看或用于自己的目的。

以下部分讨论使用来自 MathWorks 的流行的、易于使用的基于云的 IoT 数据托管服务 ThingSpeak（`www.thingspeak.com`）将样本数据存储在云中。您将看到 Arduino 和树莓派上使用 ThingSpeak 的示例项目。

### 在云端存储数据

除非你居住在一个非常偏远的地方，否则你很可能已经被关于云和物联网的讨论所淹没。也许你在杂志和电视广告中见过，或者在其他书籍中读到过，或者参加过研讨会或会议。除非你花时间学习云的含义，否则你可能想知道所有这些喧嚣究竟是怎么回事。

简单来说，^(⁵⁷) 云是一个标签，用于指代通过互联网提供的服务。这些服务可以是你可以访问的服务器（在更大的服务器上作为虚拟机运行），提供访问特定软件或环境的系统，或者你可以附加到其他资源的资源，如磁盘或 IP 地址。云背后的技术包括网格计算（分布式处理）、虚拟化和网络。正确的科学术语是云计算。尽管深入探讨云计算超出了本书的范围，但了解你可以使用云计算服务来存储你的传感器数据就足够了。

有许多物联网云供应商提供各种产品、容量和功能，以适应几乎所有物联网项目。随着这么多供应商提供物联网解决方案，选择一个可能会很困难。以下是从云行业顶级供应商中列出的一些更受欢迎的物联网产品：

*   `Oracle IoT`: `www.oracle.com/internet-of-things/`

*   `Microsoft Azure IoT Hub`: `https://azure.microsoft.com/en-us/product-categories/iot/`

*   `Google IoT Core`: `https://cloud.google.com/iot-core`

*   `IBM IoT`: `www.ibm.com/internet-of-things`

*   `Arduino IoT Cloud`: `www.arduino.cc/en/IoT/HomePage`

*   `MathWorks ThingSpeak`: `https://thingspeak.com/`

大多数供应商提供商业产品，但一些如 Google、Azure、Arduino 和 ThingSpeak 提供有限的免费账户。正如你可能推测的那样，一些产品是复杂解决方案，学习曲线陡峭，但 Arduino 和 ThingSpeak 的产品简单易用。由于我们想要一个支持 Arduino 和 Raspberry Pi（以及其他平台）的解决方案，因此在本章中我们将使用 ThingSpeak 作为在云端存储数据的示例。

提示

如果你想要或需要使用其他供应商的产品，务必在开始编写代码之前仔细阅读所有教程。

ThingSpeak 为非商业项目提供免费账户，这些项目每年生成的消息（或数据元素）少于 300 万条，或每天大约 8000 条消息。免费账户也限于七个通道（一个通道相当于一个项目，可以保存多达八个数据项）。如果你需要存储或处理比这更多的数据，你可以在四个类别中购买商业许可证，每个类别都有特定的产品、功能和限制：标准、学术、学生和家庭。请参阅 `https://thingspeak.com/prices` 并点击每个许可证选项，了解更多关于功能和定价的信息。

注意

除非你使用工作或学校账户，否则你可能需要付费使用一些产品，如 MatLab。

ThingSpeak 通过接收包含你想要保存或绘制的设备数据的消息来工作。有可用于某些平台或编程语言（如 Arduino 或 Python）的库。这是连接到 ThingSpeak 并传输数据的最简单方法。

然而，你也可以使用机器到机器（M2M）连接协议（称为 MQTT^(⁵⁸))或表示状态传输（REST^(⁵⁹)) API，该 API 设计为请求-响应模型，通过 HTTP 进行通信，将数据发送到或从 ThingSpeak 读取数据。是的，你甚至可以从其他设备读取数据。

提示

有关 ThingSpeak MQTT 和 REST API 的更多信息，请参阅 `www.mathworks.com/help/thingspeak/channels-and-charts-api.html`。

当你想要读取或写入 ThingSpeak 通道时，你可以发布 MQTT 消息，通过 HTTP 向 REST API 发送请求，或者使用为你封装这些机制的特定平台库之一。一个通道可以最多有八个数据字段，表示为字符串或数值数据。你还可以使用几种复杂的过程处理数值数据，例如求和、平均、四舍五入等。

我们不会深入探讨这些协议的细节；相反，我们将通过快速入门指南了解如何使用 ThingSpeak。MathWorks 提供了一套完整的教程、文档和示例。因此，如果你需要更多关于 ThingSpeak 如何工作的信息，请查看在 `www.mathworks.com/help/thingspeak/` 上的文档。

云：那不就是一种营销炒作吗？

不要相信所有关于包含“云”字样的产品的炒作或销售谈话。云计算服务和资源应可通过互联网从任何地方访问，通过订阅（付费或免费）提供给你，并允许你消费或生产并共享涉及的数据。此外，考虑这样一个事实，你必须有权访问云才能访问你的数据。因此，如果服务不可用（或关闭），你将没有其他选择。

#### 开始使用 ThingSpeak

要使用 ThingSpeak，你必须首先注册一个账户。幸运的是，他们提供了免费账户的选项。事实上，你一开始就有一个免费账户，以后可以添加（购买）许可证。要创建免费账户，请访问 `https://thingspeak.com/users/sign_up`，填写你的电子邮件地址、位置（一般地理位置）和姓名，然后点击*继续*。然后你会收到一个验证电子邮件。打开它，按照说明验证你的电子邮件并完成免费账户，选择一个密码并完成简短的问卷调查。

#### 创建频道

一旦您登录到 ThingSpeak，您就可以创建一个频道来存储您的数据。请记住，每个频道最多可以包含八个数据项（字段）。从您的登录主页，点击如图 7-8 所示的*新建频道*。

![../images/313992_2_En_7_Chapter/313992_2_En_7_Fig8_HTML.jpg](img/313992_2_En_7_Fig8_HTML.jpg)

图 7-8

在 ThingSpeak 中创建频道

您将看到一个非常长的表单，其中包含许多您可以填写的字段。图 7-9 展示了表单的一个示例。

![../images/313992_2_En_7_Chapter/313992_2_En_7_Fig9_HTML.jpg](img/313992_2_En_7_Fig9_HTML.jpg)

图 7-9

新建频道表单

至少，您只需要命名频道，输入描述（不是强制性的，但建议这样做），然后选择（勾选）一个或多个字段，并命名每个字段。就是这样。点击*保存频道*完成过程。

那么，所有这些频道设置都是什么呢？以下简要概述了每个设置。随着您使用 ThingSpeak，您可能希望开始使用一些这些字段：

*   *完成百分比*：基于频道中名称、描述、位置、URL、视频和标签的完成情况计算的字段。

*   *频道名称*：频道的唯一名称。

*   *描述*：频道的描述。

*   *字段#*：勾选每个框以启用字段。

*   *元数据*：以 JSON、XML 或 CSV 格式为频道提供附加数据。

*   *标签*：用于搜索的关键字逗号分隔列表。

*   *链接到外部网站*：如果您有一个关于您项目的网站，您可以将 URL 提供在这里以发布到频道。

*   *显示频道位置*：勾选此框以包含以下字段：


*   *纬度*：项目或数据源的传感器纬度。

*   *经度*：项目或数据源的传感器经度。

*   *海拔*：用于受海拔影响的项目的高度（以米为单位）。

*   *视频 URL*：如果您有一个与您的项目相关的视频，您可以将 URL 提供在这里以发布到频道。

*   *链接到 GitHub*：如果您的项目托管在 GitHub 上，您可以将 URL 提供在这里以发布到频道。

哇，免费的东西真多！正如您将看到的，这不仅仅是一个简单的玩具或严重受限的产品。您可以使用这些设置完成很多事情。注意，有地方可以放置视频、网站和 GitHub 的链接。这是因为频道可以是私有的（只有我们的登录或 API 密钥可以访问，我们将在后面看到）或公共的。将频道设置为公共允许您与任何人共享数据，因此这些 URL 字段可能有助于记录您的项目。酷。

一旦您创建了频道，就是时候写入一些数据了。对于大多数项目，您需要两个信息：频道的 API 密钥以及某些库的频道编号（在频道页面上显示的整数值）。许多平台都有可用的库，在某些平台上，可能有几种方式（库或技术）可以将数据写入 ThingSpeak 频道。

您可以通过点击 *API 密钥* 选项卡在频道页面上找到 API 密钥。当您创建一个新的频道时，您将有一个写入和一个读取 API 密钥。如果您需要，您可以添加更多密钥，以便您可以每个设备、位置、客户等使用一个密钥。图 7-10 显示了之前在图 7-9 中创建的频道的 *API 密钥* 选项卡。

![../images/313992_2_En_7_Chapter/313992_2_En_7_Fig10_HTML.jpg](img/313992_2_En_7_Fig10_HTML.jpg)

图 7-10 ThingSpeak 频道的 API 密钥

注意，我已经隐藏了密钥。如果您将频道设置为公共的，不要与您不希望允许写入您频道的人共享写入密钥。您可以通过点击 *生成新的写入 API 密钥* 或 *添加新的读取 API 密钥* 按钮来创建新的密钥。您可以通过点击 *删除 API 密钥* 按钮删除读取密钥。

我们使用密钥在我们的代码中允许设备连接到频道并写入数据。因此，我们通常将此字符串从频道页面复制并粘贴到我们的代码中作为字符串。回想一下，我们可能使用一个封装 HTTP 或 MQTT 机制的库，或者，在 Raspberry Pi Python 库的情况下，我们使用 Python 库和 HTTP 协议。我们将在即将到来的 Arduino 和 Raspberry Pi 的示例项目中看到这两个。

现在，您已经了解了将数据写入 ThingSpeak 的基础知识，让我们更详细地看看如何使用 Arduino 来实现它。这之后是 Raspberry Pi 的一个示例。

### 项目：使用 Arduino 将数据写入 ThingSpeak

此项目演示了如何将传感器数据写入 ThingSpeak 频道。与本章中之前的项目不同，您使用一个传感器并生成一些示例数据。在这种情况下，您在 Arduino MKR1000 上监控温度，并将摄氏度和华氏度值保存到 ThingSpeak。如果您尚未为 Arduino 创建 ThingSpeak 频道，请现在创建一个，并记录生成的频道 ID 和 API 密钥。使用以下数据为频道命名 `MKR1000_TMP36`，如图 7-11 所示。

![../images/313992_2_En_7_Chapter/313992_2_En_7_Fig11_HTML.jpg](img/313992_2_En_7_Fig11_HTML.jpg)

图 7-11 为 MKR1000 和 TMP36 传感器设置频道

点击 *保存频道* 按钮创建频道。然后，在 *API 密钥* 选项卡上，复制写入密钥并将其粘贴到新文件中供以后使用。

现在我们已经创建了一个频道，让我们设置硬件。

#### 硬件设置

此项目的硬件包括 Arduino MKR1000、面包板、面包板电线、TMP36 温度传感器和 0.10uF 电容器。按照图 7-12 所示连接传感器和电容器。将传感器的引脚 1 连接到 Arduino 的 5V 引脚，引脚 2 连接到 MKR1000 的 A1 引脚，引脚 3 连接到 MKR1000 的地。电容器也连接到传感器的引脚 1 和 3（方向无关紧要）。

提示：您可以使用较新的 MKR 型号，前提是它们是 Wi-Fi 型号。

![../images/313992_2_En_7_Chapter/313992_2_En_7_Fig12_HTML.jpg](img/313992_2_En_7_Fig12_HTML.jpg)

图 7-12 为 Arduino 的 ThingSpeak 温度馈电设置接线

要连接到互联网，您还需要一个 Wi-Fi 接入点或路由器来连接。您需要连接的 SSID 和密码。

现在，让我们看看我们如何设置项目和草图中的软件。

#### 配置 Arduino IDE

为了创建草图，我们需要在 Arduino IDE 中设置几件事情。我们需要确保 MKR 板受到支持，并且安装了 ThingSpeak 和 Wi-Fi 101 库。让我们从 MKR 板支持开始。

在 Arduino IDE 中，打开一个新的草图并点击 *工具* ➤ *板 XXXX* ➤ *板管理器…*（*XXXX* 代表你上次使用的板）。当表单加载时，在搜索框中输入 Arduino&MKR1000 并安装如图 7-13 所示的 Arduino SAMD 支持。

![../images/313992_2_En_7_Chapter/313992_2_En_7_Fig13_HTML.jpg](img/313992_2_En_7_Fig13_HTML.jpg)

图 7-13 安装 SAMD 板支持

点击 *安装* 按钮安装板支持模块。在某些 PC 平台上，当第一次将板连接到 PC 并启动 Arduino IDE 时，Arduino IDE 可能会提示你安装板支持。

现在，让我们安装我们需要的两个库。你可以按任何顺序进行。在 Arduino IDE 中，选择 *草图* ➤ *包含库…* ➤ *管理库*。在搜索框中输入 ThingSpeak 并然后点击如图 7-14 所示的 *安装* 按钮。再次点击 *安装* 以安装库。

![../images/313992_2_En_7_Chapter/313992_2_En_7_Fig14_HTML.jpg](img/313992_2_En_7_Fig14_HTML.jpg)

图 7-14 安装 ThingSpeak 库

我们还需要 Wi-Fi 101 库来允许我们与互联网通信。在 Arduino IDE 中，选择 *草图* ➤ *包含库…* ➤ *管理库*。在搜索框中输入 Wi-Fi 101 并然后点击如图 7-15 所示的 *安装* 按钮。再次点击 *安装* 以安装库。

![../images/313992_2_En_7_Chapter/313992_2_En_7_Fig15_HTML.jpg](img/313992_2_En_7_Fig15_HTML.jpg)

图 7-15 安装 WiFi 101 库

#### 编写草图

现在，你已经安装了必要的库和板模块，打开一个新的 Arduino 项目并将其命名为 `arduino_thingspeak.ino`。回想一下，我们将使用 TMP36 并从 MKR1000 的 A1 引脚读取值。我们在第 6 章节中看到了读取 TMP36 的代码，所以我们将跳过解释并深入探讨如何与 ThingSpeak 交互。

在这个例子中，我们将看到如何将我们的 API 密钥和其他关键数据存储在单独的头部（`.h`）文件中，该文件将是草图的一部分，并保存在同一文件夹中。要添加头部文件，点击草图右侧的 *小向下箭头* 按钮，然后选择 *新标签*，如图 7-16 所示。在提示中，输入 `secrets.h` 并按 *Enter*。这将打开一个 *新* 标签。点击该标签以打开文件。

![../images/313992_2_En_7_Chapter/313992_2_En_7_Fig22_HTML.jpg](img/313992_2_En_7_Fig22_HTML.jpg)

图 7-22 Raspberry Pi 的示例 ThingSpeak 数据流

![../images/313992_2_En_7_Chapter/313992_2_En_7_Fig21_HTML.jpg](img/313992_2_En_7_Fig21_HTML.jpg)

图 7-21 验证 ADC 模块

![../images/313992_2_En_7_Chapter/313992_2_En_7_Fig20_HTML.jpg](img/313992_2_En_7_Fig20_HTML.jpg)

图 7-20 将 TMP36 和 ADC 连接到 Raspberry Pi

![../images/313992_2_En_7_Chapter/313992_2_En_7_Fig19_HTML.jpg](img/313992_2_En_7_Fig19_HTML.jpg)

图 7-19 12 位 ADC 模块（由 Adafruit 提供）


![../images/313992_2_En_7_Chapter/313992_2_En_7_Fig18_HTML.jpg](img/313992_2_En_7_Fig18_HTML.jpg)

图 7-18

为 Raspberry Pi 和 TMP36 传感器设置通道

![../images/313992_2_En_7_Chapter/313992_2_En_7_Fig17_HTML.jpg](img/313992_2_En_7_Fig17_HTML.jpg)

图 7-17

示例通道数据（MKR1000_TMP36）

![../images/313992_2_En_7_Chapter/313992_2_En_7_Fig16_HTML.jpg](img/313992_2_En_7_Fig16_HTML.jpg)

图 7-16

添加新标签

我们将在这个文件中放置 Wi-Fi 和我们的 ThingSpeak 通道数据。使用 `#define` 指令创建新的字符串，我们将在主草图中使用。以下代码显示了文件中需要的行和数据。输入这些内容并保存文件。

```
#define SECRET_SSID "YOUR_SSID"                 // SSID
#define SECRET_PASS "SSID_PASS"                 // WiFi 密码
#define SECRET_CH_ID 0000000000                 // 通道号
#define SECRET_WRITE_APIKEY "ABCDEFGHIJKLMNOP"  // 写入 API 密钥
```

现在，返回到主草图标签。以下代码开始草图。你需要 `ThingSpeak.h`、`WiFi101.h` 和我们刚刚创建的 `secrets.h` 文件。

```
#include "ThingSpeak.h"
#include 
#include "secrets.h"
```

接下来，我们需要声明几个变量以及实例化 Wi-Fi 客户端，如下所示。我们还在其中添加了一个用于存储传感器引脚号的变量。注意我们使用了存储在 `secrets.h` 文件中的那些 `#define`。

```
char ssid[] = SECRET_SSID;   // 你的网络 SSID（名称）
char pass[] = SECRET_PASS;   // 你的网络密码
WiFiClient  client;
unsigned long myChannelNumber = SECRET_CH_ID;
const char * myWriteAPIKey = SECRET_WRITE_APIKEY;
int SENSOR_PIN = 1;
```

要使用以太网盾，你还必须声明一个 MAC 地址。以太网盾的 IP 地址通过 DHCP 请求。你将 MAC 地址定义为数组。这可以是一组随机值，只要它们在 `0x00`–`0xff` 范围内即可。你可以使用以下内容：

```
byte mac_addr[] = { 0xDE, 0xAD, 0xBE, 0xEF, 0xFE, 0xED };
```

接下来，你定义你的 ThingSpeak API 密钥和馈送 ID。你还定义了你的 TMP36 传感器的引脚号。此示例使用引脚 0。你可以选择你想要的任何引脚——只需更改此定义，其余代码将指向正确的引脚：

```
char ThingSpeakKey[] = "";
#define FEED_NUMBER 
#define SENSOR_PIN 0
```

现在我们已经准备好编写 `setup()` 方法。您必须初始化串行类（以便您可以使用串行监视器）并初始化 Wi-Fi 和 ThingSpeak 客户端。您为这些操作中的每一个都使用 `begin()` 方法。对于 Wi-Fi 类，您传入之前定义的 SSID 和密码。完整的 `setup()` 方法如下：

```
void setup() {
Serial.begin(115200);      // 初始化串行
while (!Serial);
// 连接到 Wi-Fi
Serial.println("欢迎使用 MKR1000 + TMP36 ThingSpeak 示例！");
while(WiFi.status() != WL_CONNECTED){
WiFi.begin(ssid, pass);
delay(5000);
}
Serial.println(" 已连接。");
ThingSpeak.begin(client);  // 初始化 ThingSpeak
}
```

最后，`loop()` 方法包含读取传感器、计算摄氏度和华氏度温度以及将这些数据发送到我们的 ThingSpeak 通道的代码。为此，我们首先调用 ThingSpeak 库的 `setField()` 方法来设置我们想要更新的每个字段（字段编号从 1 开始）。然后我们使用 `writeFields()` 方法将数据发送到 ThingSpeak。我们可以检查该调用的结果以确保返回的代码是 `200`，这意味着成功（`OK`）。这里展示了 `loop()` 方法的简化版本：

```
void loop() {
// 在此处读取 TMP36
// 使用值设置字段
ThingSpeak.setField(1, temperatureC);
ThingSpeak.setField(2, temperatureF);
// 将数据写入 ThingSpeak 通道
int res = ThingSpeak.writeFields(myChannelNumber, myWriteAPIKey);
if (res == 200) {
Serial.println("通道更新成功。");
} else {
Serial.print("更新通道时出现问题。HTTP 错误代码 ");
Serial.println(res);
}
Serial.println("正在休眠...");
delay(20000); // 等待 20 秒再次更新通道
}
```

注意，如果它没有返回代码 `200`，我们会显示实际的结果。注意，我们还在最后添加了一个休眠（`delay()`）来休眠 20 秒。我们这样做是因为 ThingSpeak 免费账户限制每 15 秒更新一次。

现在您已经了解了代码的流程和内容，您可以完成缺失的部分并开始测试。列表 7-4 显示了此项目的完整代码。

# 《传感器网络 第二版》

## 基于 Arduino 的 ThingSpeak 写入示例

此项目演示了如何将数据写入 ThingSpeak 通道。

```cpp
#include "ThingSpeak.h"
#include 
#include "secrets.h"
char ssid[] = SECRET_SSID;   // 您的网络 SSID（名称）
char pass[] = SECRET_PASS;   // 您的网络密码
WiFiClient  client;
unsigned long myChannelNumber = SECRET_CH_ID;
const char * myWriteAPIKey = SECRET_WRITE_APIKEY;
int SENSOR_PIN = 1;
void setup() {
Serial.begin(115200);      // 初始化串行
while (!Serial);
// 连接到 Wi-Fi
Serial.println("欢迎使用 MKR1000 + TMP36 ThingSpeak 示例！");
Serial.print("尝试连接到 SSID: ");
Serial.print(SECRET_SSID);
Serial.print(" ");
while(WiFi.status() != WL_CONNECTED){
WiFi.begin(ssid, pass);
Serial.print(".");
delay(5000);
}
Serial.println(" 已连接。");
ThingSpeak.begin(client);  // 初始化 ThingSpeak
}
void loop() {
// 读取 TMP36
float adc_data = analogRead(A1);
float voltage = adc_data *  (3.3 / 1024.0);
Serial.print("温度是 ");
float temperatureC = (voltage - 0.525) / 0.01;
Serial.print(temperatureC);
Serial.print("C，");
float temperatureF = ((temperatureC * 9.0)/5.0) + 32.0;
Serial.print(temperatureF);
Serial.println("F");
// 使用值设置字段
ThingSpeak.setField(1, temperatureC);
ThingSpeak.setField(2, temperatureF);
// 将数据写入 ThingSpeak 通道
int res = ThingSpeak.writeFields(myChannelNumber, myWriteAPIKey);
if (res == 200) {
Serial.println("通道更新成功。");
} else {
Serial.print("更新通道时出现问题。HTTP 错误代码 ");
Serial.println(res);
}
Serial.println("正在休眠...");
delay(20000); // 等待 20 秒再次更新通道
}
```

列表 7-4 基于 Arduino 的 ThingSpeak 通道写入

**注意**

请确保在 `secrets.h` 文件中替换您的 API 密钥和通道编号。如果不这样做，将导致编译错误。

花些时间确保您已正确输入所有代码，并且代码编译没有错误。一旦达到这一阶段，您就可以上传代码并尝试运行。

### 测试代码

为了测试代码，请确保代码可以编译并且您的硬件设置正确。一旦您有一个可以编译的代码，将其上传到 Arduino MKR1000 并启动串行监视器。以下代码显示了您应该看到的输出示例：

```
Attempting to connect to SSID: ATT-WiFi-0059 . Connected.
Temperature is 15.50C, 59.90F
Channel update successful.
sleeping...
Temperature is 16.14C, 61.06F
Channel update successful.
sleeping...
Temperature is 15.82C, 60.48F
Channel update successful.
sleeping...
Temperature is 16.14C, 61.06F
Channel update successful.
sleeping...
Temperature is 16.46C, 61.64F
Channel update successful.
sleeping...
```

您看到了类似的输出吗？如果没有，请检查串行监视器中显示的返回代码。您应该看到返回代码为 200（表示成功）。如果返回代码是单个数字（1、2、3 等），您可能遇到了连接到 ThingSpeak 的问题。如果发生这种情况，将您的笔记本电脑连接到同一网络电缆，并尝试访问 ThingSpeak。

如果连接非常慢，您可能会遇到每隔一次或每隔 N 次尝试时返回除 200 以外的错误代码的情况。如果是这种情况，您可以在 `loop()` 方法中增加超时以延迟进一步处理。这可能有助于解决一些非常慢的连接，但这不是解决不良或间歇性连接的方法。

让代码运行大约 3 分钟后再访问 ThingSpeak。一旦代码运行了一段时间，导航到 ThingSpeak，登录并点击您的通道页面。您应该看到与图 7-17 中显示的结果类似的结果。

注意图表开始和结束附近的峰值。我通过在 TMP36（我的手指）上按一个温暖的物体来模拟数据峰值。如果您尝试这样做，请小心不要触摸任何电线！

### 更多乐趣

您可以用这个脚本玩得很开心。尝试连接其他传感器并在 ThingSpeak 中创建其他通道。您还可以尝试读取保存在 ThingSpeak 中的数据。

现在您已经知道如何在 Arduino 上将数据保存到 ThingSpeak，让我们探索如何在 Raspberry Pi 上做同样的事情。

## 项目：使用 Raspberry Pi 将数据写入 ThingSpeak

此项目演示了通过 HTTP 在 Raspberry Pi 上使用 ThingSpeak REST API 的简便性来将传感器数据写入 ThingSpeak 通道。回想一下，为了读取模拟温度传感器（TMP36），您使用一个提供 12 位精度读取值的 I2C 模块。

**提示**

此示例演示了如何使用 HTTP 接口将数据写入 ThingSpeak。但是，如果您想使用，还有一个 ThingSpeak Python 库。您可以使用 `pip3 install thingspeak` 命令安装它。有关 ThingSpeak Python 库的文档可以在 `https://thingspeak.readthedocs.io/en/latest/` 找到。

如果您尚未为 Raspberry Pi 创建 ThingSpeak 通道，请现在创建一个，并记录生成的通道 ID 和 API 密钥。使用以下数据创建通道，并将其命名为 `RASPI_TMP36`，如图 7-18 所示。

点击 *保存通道* 按钮以创建通道。然后，在 *API 密钥* 选项卡上，复制写入密钥并将其粘贴到新文件中供以后使用。

现在我们已经创建了一个通道，让我们设置硬件。

### 硬件设置

本项目的硬件包括一个树莓派、一个树莓派 Cobbler+（可选）、一个面包板、TMP36 传感器、跳线和一个 ADC 模块。

我提到树莓派不包含任何 ADC，因此您不能使用模拟传感器。在本项目中，您将探索如何使用多通道 ADC 与树莓派配合使用，以便能够使用 TMP36 模拟温度传感器。图 7-19 显示了 Adafruit 的 12 位 ADC（[`www.adafruit.com/products/1083`](http://www.adafruit.com/products/1083)）。此模块支持多达四个传感器（通道）。在图中，您可以看到引脚 A0–A3；这些是用于每个支持的通道的引脚。

**提示**

您正在探索使用 ADC 模块与树莓派的配合使用，因为它支持 I2C 协议，但您也可以使用该模块与 Arduino 配合。有关更多详细信息，请参阅[`http://learn.adafruit.com/adafruit-4-channel-adc-breakouts`](http://learn.adafruit.com/adafruit-4-channel-adc-breakouts)。

您还需要通过树莓派上的网络连接连接到互联网。互联网连接可以通过有线以太网连接或无线连接。与 Arduino 相比，没有特定的连接要求。

图 7-20 显示了您需要建立的连接。如果您已经完成了前几章的项目，那么其中大部分应该对您来说都很熟悉。对于 TMP36，将引脚 1 连接到与 ADC 模块相同的 5V 连接，将引脚 3 连接到 ADC 模块的 GND 连接。传感器的引脚 2 连接到 ADC 模块的 A0 引脚。

按照以下方式连接 TMP36 传感器（再次，请参阅图 7-20）。

**注意**

务必仔细检查您的连接，并将其与图 7-20 进行比较。在树莓派上未能正确连接可能导致电路板损坏。

一旦建立了这些连接，请打开您的树莓派并执行以下命令：

```
$ sudo i2cdetect –y 1
```

您应该会看到 ADC 模块以地址 `0x48` 的形式出现在输出中，如图 7-21 所示。

### 编写代码

现在您已经拥有了所需的库，是时候编写一个脚本，从 TMP36 传感器（通过 ADC 模块）读取样本并将数据保存到您的 ThingSpeak 通道中。由于我们已经在之前的代码中编写了读取 TMP36 传感器的代码，我们将专注于写入数据到 ThingSpeak 的代码。

首先，在您的树莓派上打开一个名为 `raspi_tmp36.py` 的新文件。您可以使用 Thonny IDE、文本编辑器或终端中的 `nano` 来创建该文件。

让我们从导入开始。我们需要导入 `http.client`、`time`、`urllib`、`board`、`busio` 以及用于 ADC 模块的 Adafruit 库，如下所示：

```
import http.client
import time
import urllib
# 导入树莓派库
import board
import busio
# 导入 ADC Adafruit 库
import adafruit_ads1x15.ads1115 as ADS
from adafruit_ads1x15.analog_in import AnalogIn
```

接下来，我们需要声明一个用于 API 密钥的变量并实例化 I2C 接口，如下所示：

```
# API 密钥
THINGSPEAK_APIKEY = 'YOUR_API_KEY'
# 实例化（启动/配置 I2C 协议）
i2c = busio.I2C(board.SCL, board.SDA)
# 实例化 ADS1115 ADC 板
ads = ADS.ADS1115(i2c)
# 设置从 ADS1115 的引脚 0 开始的通道
channel0 = AnalogIn(ads, ADS.P0)
```

接下来是脚本的主体代码。我们将使用 `try…except` 块来捕获键盘中断（`Ctrl+C`）。在这个块内部，我们准备一个特殊的 URL 来编码我们的字段数据，并打开该 URL。

更具体地说，我们使用 `urllib.parse` 类的 `urlencode()` 方法将数据编码为包含字段数据的字典形式。这确保创建的字符串适用于在 URL 中使用。接下来，我们创建一个头部字典，并将其传递给 `http.client` 类的 `HttpConnection()` 方法以打开到 ThingSpeak 的连接。最后，我们将数据以 `POST` 命令的形式发送到更新 REST API 端点。哇！以下代码显示了这些步骤。花点时间阅读它们。它们应该很容易理解。记住，你可以。

```
params = urllib.parse.urlencode(
{
'field1': temp_c,
'field2': temp_f,
'key': THINGSPEAK_APIKEY,
}
)
# 创建头部
headers = {
"Content-type": "application/x-www-form-urlencoded",
'Accept': "text/plain"
}
# 创建 HTTP 连接
conn = http.client.HTTPConnection("api.thingspeak.com:80")
# 执行 post（或更新）请求以上传数据
conn.request("POST", "/update", params, headers)
```

列表 7-5 显示了本项目的脚本完整代码。您会注意到我们跳过了 `print()` 语句和错误处理代码，但这些都是我们在之前的项目中看到过的。在运行代码之前，务必阅读代码，以便了解它是如何工作的。此外，您不必手动输入所有这些代码，您可以从本书的网站上下载它。

```
#
# 第二版传感器网络
#
# 物联网示例 - 使用 TMP36 和 ADC 从树莓派发布温度数据。
#
# 查尔斯·A·贝尔博士
# 2020 年 3 月
#
from __future__ import print_function
# Python 导入
import http.client
import time
import urllib
# 导入树莓派库
import board
import busio
# 导入 ADC Adafruit 库
import adafruit_ads1x15.ads1115 as ADS
from adafruit_ads1x15.analog_in import AnalogIn
# API 密钥
THINGSPEAK_APIKEY = 'YOUR_API_KEY'
# 实例化（启动/配置 I2C 协议）
i2c = busio.I2C(board.SCL, board.SDA)
# 实例化 ADS1115 ADC 板
ads = ADS.ADS1115(i2c)
# 设置从 ADS1115 的引脚 0 开始的通道
channel0 = AnalogIn(ads, ADS.P0)
# 运行程序以将温度数据上传到 ThingSpeak
print("欢迎使用 ThingSpeak 树莓派温度传感器！按 CTRL+C 停止。")
try:
while 1:
# 获取摄氏度温度
temp_c = ((channel0.voltage * 3.30) - 0.5) * 10
# 计算华氏度温度
temp_f = (temp_c * 9.0 / 5.0) + 32.0
# 显示结果以进行诊断
print("上传 {0:.2f} C, {1:.2f} F"
"".format(temp_c, temp_f), end=' ... ')
# 设置要发送的数据为 JSON（字典）
params = urllib.parse.urlencode(
{
'field1': temp_c,
'field2': temp_f,
'key': THINGSPEAK_APIKEY,
}
)
# 创建头部
headers = {
"Content-type": "application/x-www-form-urlencoded",
'Accept': "text/plain"
}
# 创建 HTTP 连接
conn = http.client.HTTPConnection("api.thingspeak.com:80")
try:
# 执行 post（或更新）请求以上传数据
conn.request("POST", "/update", params, headers)
# 检查服务器响应（200 表示成功）
response = conn.getresponse()
# 显示响应（应该是 200）
print("响应：{0} {1}".format(response.status,
response.reason))
# 读取数据以进行诊断
data = response.read()
conn.close()
except Exception as err:
print("警告：ThingSpeak 连接失败：{0}，数据：{1}".format(err, data))
# 睡眠 20 秒
time.sleep(20)
except KeyboardInterrupt:
print("谢谢，再见！")
exit(0)
```

**注意**

务必在标记的位置替换您的 API 密钥。否则，将导致运行时错误。

现在您已经输入了所有代码，让我们测试脚本并查看它是否工作。

### 测试脚本

Python 脚本是解释型程序。虽然脚本开始时会有一定量的语法检查，但逻辑错误只有在执行语句时才会被发现。因此，如果脚本输入不正确（例如，拼写方法名或变量名错误），你可能会遇到错误或异常。如果你没有替换 API 密钥和数字占位符，也可能发生这种情况。

要运行脚本，请输入以下命令。在用 `Ctrl+C` 中断主循环之前，让脚本运行几轮。

```
$ python3 ./raspi_thingspeak.py
```

以下代码显示了你应该看到的输出示例：

# ThingSpeak Raspberry Pi 温度传感器

欢迎使用 ThingSpeak Raspberry Pi 温度传感器！按 CTRL+C 停止。

```
上传 18.46 C，65.23 F ... 响应：200 OK
上传 18.49 C，65.28 F ... 响应：200 OK
上传 19.20 C，66.56 F ... 响应：200 OK
上传 18.41 C，65.13 F ... 响应：200 OK
上传 18.24 C，64.83 F ... 响应：200 OK
上传 18.25 C，64.85 F ... 响应：200 OK
上传 18.31 C，64.96 F ... 响应：200 OK
上传 18.32 C，64.97 F ... 响应：200 OK
上传 18.29 C，64.93 F ... 响应：200 OK
上传 18.35 C，65.03 F ... 响应：200 OK
上传 18.24 C，64.83 F ... 响应：200 OK
上传 18.39 C，65.09 F ... 响应：200 OK
上传 18.25 C，64.84 F ... 响应：200 OK
谢谢，再见！
```

让脚本运行大约 3 分钟，然后转到 ThingSpeak 上的 Raspberry Pi 通道。你应该会看到你的传感器数据显示，类似于图 7-22 中所示。

如果你没有看到类似的数据，请返回并检查上一次项目中讨论的返回代码。你应该看到返回代码为 200（成功）。检查并纠正任何网络连接、语法或脚本中的逻辑错误，直到它成功运行几轮（所有样本存储返回代码 200）。

如果你看到类似的数据，恭喜你！你现在知道如何使用两个不同的平台生成数据并将其保存到云端。

## 更多乐趣

你可以用这个脚本玩很多乐趣。尝试连接其他传感器，并在 ThingSpeak 中为它们创建其他通道。你还可以尝试读取你保存在 ThingSpeak 中的数据。

## 在数据库中存储传感器数据

正如你可能已经推测的那样，你可以在 Raspberry Pi 上的数据库中存储传感器数据。你可以使用 MySQL 作为数据库服务器，并使用 Connector/Python 库编写 Python 脚本来读取传感器数据并将数据存储在用于后续处理的表中。由于这比几十行代码（如设置 Raspberry Pi 上的 MySQL）涉及的内容要多得多，因此你将在第 8 章和第 9 章中更详细地探讨这个主题。

## 组件购物清单

本章中需要一些组件来完成项目，如下表 7-2 所示。其中一些，如 XBee 模块和辅助硬件，也包含在其他章节的购物清单中。这些在表 7-3 中显示。

### 表 7-3 前几章重用的组件

| 项目 | 供应商 | 估计成本 USD | 需要数量 |
| --- | --- | --- | --- |
| 按钮开关 | [`www.sparkfun.com/products/97`](http://www.sparkfun.com/products/97) | $0.35 | 1 |
| 面板（非迷你型） | [`www.sparkfun.com/products/9567`](http://www.sparkfun.com/products/9567) | $4.95 | 1 |
| 面板跳线 | [`www.sparkfun.com/products/8431`](http://www.sparkfun.com/products/8431) | $3.95 | 1 |
| TMP36 传感器 | [`www.sparkfun.com/products/10988`](http://www.sparkfun.com/products/10988) | $1.50 | 1 |
| [`www.adafruit.com/products/165`](http://www.adafruit.com/products/165) | | | |
| 0.10uF 电容 | [`www.sparkfun.com/products/8375`](http://www.sparkfun.com/products/8375) | $0.25 | 1 |
| Raspberry Pi 3B、3B+ 或 4B | 大多数在线和零售商店 | $35 和以上 | 1 |
| HDMI 或 HDMI 到 DVI 线缆 | 大多数在线和零售商店 | 各种 | 1 |
| HDMI 或 DVI 显示器 | 大多数在线和零售商店 | 各种 | 1 |
| USB 键盘 | 大多数在线和零售商店 | 各种 | 1 |
| USB 电源 | 大多数在线和零售商店 | 各种 | 1 |
| USB Type A 到 USB micro male | 大多数在线和零售商店 | 各种 | 1 |
| SD 卡，2GB 或以上 | 大多数在线和零售商店 | 各种 | 1 |
| Cobbler+ | [`www.adafruit.com/products/914`](http://www.adafruit.com/products/914) | $7.95 | 1 |
| 10K 欧姆电阻 | 大多数在线和零售商店 | 各种 | 1 |
| 4.7K 欧姆电阻 | 大多数在线和零售商店 | 各种 | 2 |

### 表 7-2 所需组件

| 项目 | 供应商 | 估计成本 USD | 需要数量 |
| --- | --- | --- | --- |
| I2C EEPROM | [`www.sparkfun.com/products/525`](http://www.sparkfun.com/products/525) | $1.95 | 1 |
| Arduino 网络盾 | [`www.sparkfun.com/products/9026`](http://www.sparkfun.com/products/9026) | $24.95 | 1^* |
| microSD 盾 | [`www.sparkfun.com/products/9802`](http://www.sparkfun.com/products/9802) | $14.95 | ^* |
| Arduino 数据记录盾 | [`www.adafruit.com/products/1141`](http://www.adafruit.com/products/1141) | $19.95 | ^* |
| DS1307 实时时钟扩展板 | [`www.adafruit.com/product/3296`](http://www.adafruit.com/product/3296) | $7.50 | 1^(**) |
| 实时时钟模块 | [`www.sparkfun.com/products/99`](http://www.sparkfun.com/products/99) | $14.95 | ^(**) |
| 12 位 ADC 模块 | [`www.adafruit.com/products/1083`](http://www.adafruit.com/products/1083) | $9.95 | 1 |

^*您只需要这些选项中的一个。*

^(**)*这些都可以工作。*

## 摘要

本章探讨了 Arduino 和 Raspberry Pi 的本地存储选项。你完成了多个小型项目，展示了每种可能的存储选项。我还讨论了使用 MathWorks 的 ThingSpeak 物联网网站在云端存储传感器数据。在那里，我们学习了如何创建通道并向通道发送数据。

在接下来的两章中，我将暂时放下对传感器项目的探索，开始讨论另一种远程存储形式：数据库服务器。第 8 章侧重于设置 MySQL 服务器，而第 9 章侧重于通过为 Arduino 编写的特殊数据库连接器（库）使用 MySQL 服务器与 Arduino 一起使用。

脚注 1   2   3   4   5   6   7   8