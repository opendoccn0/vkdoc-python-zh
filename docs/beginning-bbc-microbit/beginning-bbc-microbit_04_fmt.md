# 4. 使用输入和输出

在本章中，你将学习如何通过边缘连接器使用 micro:bit 处理输入和输出。21 个 I/O 引脚可用于与模拟、数字、I2C、SPI 和 UART 一起工作。一些 I/O 引脚也专门用于构建触摸敏感的应用程序。micro:bit 仅通过边缘连接器暴露了三个 I/O 引脚供基本用户使用。如果你想访问完整的 I/O 引脚集，可以使用边缘连接器扩展板。

## 边缘连接器

micro:bit 通过边缘连接器暴露其 I/O 引脚，如图 4-1 所示。边缘连接器由大连接垫和小连接垫组成。大连接垫仅暴露 GPIO 引脚 0、1 和 2。

![images/A454859_1_En_4_Fig1_HTML.jpg](img/A454859_1_En_4_Fig1_HTML.jpg)

图 4-1

带有大连接垫和小连接垫的边缘连接器（图片来源：micro:bit 基金会）

### 使用边缘连接器扩展板

为了实际使用，边缘连接器中的小连接垫很难用鳄鱼夹访问。作为解决方案，你可以使用边缘连接器扩展板来访问所有 21 个 I/O 引脚。micro:bit 引脚被分成一排引脚头。你可以使用公对母跳线将引脚头连接起来。I2C 引脚（引脚 19 和 20）与引脚头分离，并作为可焊接的垫片暴露。图 4-2 显示了边缘连接器扩展板。

![images/A454859_1_En_4_Fig2_HTML.jpg](img/A454859_1_En_4_Fig2_HTML.jpg)

图 4-2

边缘连接器扩展板（图片由 Kitronik 提供：[`www.kitronik.co.uk/`](https://www.kitronik.co.uk/)）

边缘连接器扩展板有四个主要区域，如图 4-3 所示。

*   BBC micro:bit 兼容连接器：这是插入 micro:bit 板边缘连接器侧的插槽。

*   I2C 引脚：连接到 micro:bit I2C 引脚 19 和 20 的焊接垫片。

*   引脚头：通过 micro:bit 引脚号连接的 20x2 行引脚头。你可以连接 IDC 电缆或跳线来建立连接。

*   原型区域：允许你在该区域使用开关、传感器以及任何上拉或下拉电阻来原型化简单的电路。该区域由 3V 和 0V 行以及三个额外的连接部分组成。

    ![images/A454859_1_En_4_Fig3_HTML.jpg](img/A454859_1_En_4_Fig3_HTML.jpg)

    图 4-3

    边缘连接器扩展板的主要区域（图片由 Kitronik 提供：[`www.kitronik.co.uk/`](https://www.kitronik.co.uk/)）

图 4-4 显示了如何将 micro:bit 板插入边缘连接器扩展板。请确保将其牢固地插入插槽；LED 矩阵的侧面应朝上。

![images/A454859_1_En_4_Fig4_HTML.jpg](img/A454859_1_En_4_Fig4_HTML.jpg)

图 4-4

将 micro:bit 插入边缘连接器扩展板（图片由 Kitronik 提供：[`www.kitronik.co.uk/`](https://www.kitronik.co.uk/)）

### I/O 引脚的实验

21 个 I/O 引脚可以分为三种类型：触摸、模拟和数字。此外，一些数字引脚专门用于与串行通信协议（如 I2C、SPI 和 UART）一起使用。图 4-5 显示了引脚类型和用法。

![images/A454859_1_En_4_Fig5_HTML.jpg](img/A454859_1_En_4_Fig5_HTML.jpg)

图 4-5

引脚类型和用法（图片由 micro:bit 基金会提供：[`microbit.org/`](http://microbit.org/)）

表 4-1 显示了每个引脚的类型和功能。

表 4-1

micro:bit I/O 引脚的类型和功能

| 引脚 | 名称 | 描述 |
| --- | --- | --- |
| 22 | 0V | 0V/GND |
| 0V | 0V | 0V/GND |
| 21 | 0V | 0V/GND |
| 20 | SDA | 通过 I2C 总线连接到磁力计和加速度计的串行数据引脚 |
| 19 | SCL | 通过 I2C 总线连接到磁力计和加速度计的串行时钟引脚 |
| 18 | 3V | 3V/正电源 |
| 3V | 3V | 3V/正电源 |
| 17 | 3V | 3V/正电源 |
| 16 | DIO | 通用数字 I/O |
| 15 | MOSI | 串行连接：主输出/从输入 |
| 14 | MISO | 串行连接：主输入/从输出 |
| 13 | SCK | 串行连接时钟 |
| 2 | PAD2 | 通用数字/模拟 I/O |
| 12 | DIO | 通用数字 I/O |
| 11 | BTN_B | 按钮 B：通常为高电平，按下时变为低电平 |
| 10 | COL3 | LED 矩阵的第 3 列 |
| 9 | COL7 | LED 矩阵的第 7 列 |
| 8 | DIO | 通用数字 I/O |
| 1 | PAD1 | 通用数字/模拟 I/O |
| 7 | COL8 | LED 矩阵的第 8 列 |
| 6 | COL9 | LED 矩阵的第 9 列 |
| 5 | BTN_A | 按钮 A：通常为高电平，按下时变为低电平 |
| 4 | COL2 | LED 矩阵的第 2 列 |
| 0 | PAD0 | 通用数字/模拟 I/O |
| 3 | COL1 | LED 矩阵的第 1 列 |

来源：Kitronik 在[`www.kitronik.co.uk/`](https://www.kitronik.co.uk/)

### 触摸

micro:bit 板有三个具有大连接垫的专用引脚，称为触摸引脚。图 4-6 显示了可以用于基于模拟输入构建触摸敏感应用的触摸引脚。它们是引脚 0、1 和 2。大连接垫允许你用指尖触摸它们来改变电容。要将你身体的电气电容应用到触摸引脚，首先触摸并保持 GND 引脚，然后触摸与你的应用程序相关的触摸引脚。

![images/A454859_1_En_4_Fig6_HTML.jpg](img/A454859_1_En_4_Fig6_HTML.jpg)

图 4-6

触摸引脚

图 4-7 显示了如何触摸并保持 GND 引脚和引脚 0。

![images/A454859_1_En_4_Fig7_HTML.jpg](img/A454859_1_En_4_Fig7_HTML.jpg)

图 4-7

首先保持 GND 垫（左）；然后触摸引脚 0 垫（右）

列表 4-1 展示了可以用于通过触摸引脚 0 检测人体电容的简单 MicroPython 代码。如果你用引脚 0 触摸地线引脚，LED 屏幕将显示“HAPPY”图像；否则，它将显示“SAD”图像。

```python
from microbit import *
while True:
    if pin0.is_touched():
        display.show(Image.HAPPY)
    else:
        display.show(Image.SAD)
```

micro:bit `TouchPin`类提供了`is_touched()`方法，如果引脚被手指触摸，则返回`True`，否则返回`False`。`display`类的`show()`方法用于在 LED 屏幕上显示图像。

当你触摸触摸垫时，垫上的电容会增加。你可以使用`read_analog()`方法确定触摸垫上的电容。它将返回介于 0-1023 之间的值。

列表 4-2 显示了读取引脚 0 上电容的 MicroPython 代码。

```python
from microbit import *
while True:
    display.scroll(str(pin0.read_analog()))
    sleep(100)
```

### 模拟输入和输出

您可以使用相同的大触摸板来构建具有模拟输入和输出的电路。首先，准备以下组件来构建电路。

*   一个 10 千欧姆的电位器

*   三根带有鳄鱼夹的线，两端都连接

*   一个 3mm LED

图 4-8 显示了电路的接线图。

![images/A454859_1_En_4_Fig8_HTML.jpg](img/A454859_1_En_4_Fig8_HTML.jpg)

图 4-8

模拟读写电路的接线图

按照以下步骤接线电路。

1.  将 LED 的正极连接到 micro:bit 的 1 号引脚。

2.  将 LED 的负极连接到 micro:bit 的 GND 引脚。

3.  将电位器的中间引脚连接到 micro:bit 的 0 号引脚。

4.  将电位器的一个外引脚连接到 micro:bit 的 3V。

5.  将电位器的另一个外引脚连接到 micro:bit 的 GND 引脚。

列表 4-3 展示了使用电位器控制 LED 亮度的代码。

```
from microbit import *
while True:
    pin1.write_analog(pin0.read_analog())
    sleep(100)
```

当您转动电位器的旋钮时，中心引脚的电压将改变。在 micro:bit 的 0 号引脚上也会发生相同的效果。您可以使用`read_analog()`方法读取中心引脚的电压，并在引脚 1 上写入相同的值以改变 LED 的亮度。

`read_analog()`返回一个介于 0-1023 之间的整数。可以将相同的值传递给`write_analog()`方法，以控制引脚 1 的电压，从而控制连接的 LED 的亮度。

以下步骤显示了如何计算引脚 1 上的电压，对于引脚 0 上的模拟值 500。

首先，通过将最大电压 3V 除以 1023 来计算模拟读数值 1 的电压：

```
3.0 / 1023 = 0.002932551v
```

然后乘以这个结果：

```
0.002932551 x  500 = 1.46
```

因此，500 的值将在引脚 1 上发送 1.46 伏特。

### 数字输入和输出

数字信号或数据可以用一系列的 0 和 1 数字表示。图 4-9 显示了随时间变化的两种状态的数字信号。

![images/A454859_1_En_4_Fig9_HTML.jpg](img/A454859_1_En_4_Fig9_HTML.jpg)

图 4-9

随时间变化的 3.3V 数字信号

您还可以使用边缘连接器中的大触摸板来处理数字信号。到目前为止，您已经了解到大连接垫（引脚 0、1 和 2）支持触摸、模拟和数字处理。

首先，您学习如何使用数字读取读取按钮状态，并使用 LED 显示按钮状态。图 4-10 显示了接线图。

![images/A454859_1_En_4_Fig10_HTML.jpg](img/A454859_1_En_4_Fig10_HTML.jpg)

图 4-10

数字读写电路的接线图

按照以下步骤连接组件。

1.  将按钮连接到 micro:bit 的 0 号和 GND 之间。

2.  将 LED 的正极连接到 micro:bit 的 1 号引脚。

3.  将 LED 的负极连接到 micro:bit 的 GND。

列表 4-4 展示了检测按钮状态并控制 LED 的 MicroPython 代码。

```
from microbit import *
while True:
    if pin0.read_digital():
        pin1.write_digital(1)
    else:
        pin1.write_digital(0)
```

当您按下并保持按钮时，`read_digital()`方法返回 1。`if`语句用于比较引脚 0 的返回值。

或者，您可以将`if pin0.read_digital():`语句写成`if pin0.read_digital()== 1:`。`write_digital()`方法将通过写入 1 或 0 的值来改变引脚 1 的电压，从而根据按钮状态改变。在前面的例子中，如果按钮被按下，LED 将打开，否则将关闭。

### I2C（集成电路间）

micro:bit 支持 I2C（集成电路间）通信协议，允许您通过 I2C 总线连接设备。您可以使用 micro:bit 的 SDA 和 SCL 引脚连接设备并通过 I2C 总线进行通信。因此，I2C 需要两根线进行通信。

根据其配置，I2C 总线可以支持多达 1024 个从设备；然而，由于 micro:bit MicroPython 使用 7 位寻址，从设备的数量为 128。图 4-11 显示了 I2C 总线的主设备和从设备之间的通信路径。

![images/A454859_1_En_4_Fig11_HTML.jpg](img/A454859_1_En_4_Fig11_HTML.jpg)

图 4-11

通过 I2C 总线连接的主设备和从设备

幸运的是，您可以在不将任何 I2C 兼容传感器连接到 micro:bit 的情况下，学习如何通过 I2C 总线读取传感器数据。micro:bit 板上的磁力计和加速度计内部连接到 I2C 总线。

以下是一个快速示例，说明如何从连接到 I2C 总线的加速度计读取数据。micro:bit 使用 NXP/Freescale MMA8652FC 三轴 12 位数字加速度计传感器。MMA8652FC 的数据表可以在[`http://www.nxp.com/docs/en/data-sheet/MMA8652FC.pdf`](http://www.nxp.com/docs/en/data-sheet/MMA8652FC.pdf)找到。

图 4-12 显示了 MMA8652FC 数据表中的寄存器地址映射的一部分。

![images/A454859_1_En_4_Fig12_HTML.jpg](img/A454859_1_En_4_Fig12_HTML.jpg)

图 4-12

MMA8652FC 的寄存器地址映射（来源：[`http://www.nxp.com/docs/en/data-sheet/MMA8652FC.pdf`](http://www.nxp.com/docs/en/data-sheet/MMA8652FC.pdf)）

测量的加速度数据以 2 的补码 12 位存储在以下寄存器中：

*   `OUT_X_MSB, OUT_X_LSB`

*   `OUT_Y_MSB, OUT_Y_LSB`

*   `OUT_Z_MSB, OUT_Z_LSB`

您可以以 8 位或 12 位结果读取测量的加速度数据。数据表说：每个轴的最高有效位存储在`OUT_X (Y, Z)_MSB`中，因此只需要 8 位结果的应用程序可以使用这三个寄存器（并忽略`OUT_X/Y/Z_LSB`寄存器）。要使用仅 8 位的结果，必须在`CTRL_REG1`中的`F_READ`位被设置。当`F_READ`位被清除时，快速读取模式被禁用（见图 4-13）。

![images/A454859_1_En_4_Fig13_HTML.jpg](img/A454859_1_En_4_Fig13_HTML.jpg)

图 4-13

CTRL_REG1 寄存器

根据数据表，加速度计的 I2C 设备地址为 0x1d（见图 4-14）。

![images/A454859_1_En_4_Fig14_HTML.jpg](img/A454859_1_En_4_Fig14_HTML.jpg)

图 4-14

加速度计芯片的 I2C 设备地址

列表 4-5 展示了使用 MicroPython 代码从 x 轴读取加速度计数据并在 Mu 编辑器的 REPL 中显示的代码。

```
from microbit import *
i2c.write(0x1d, bytes([0x2a,1]), repeat=False)
while True:
    Byte = i2c.read(0x1d, 2) [1]
    print(Byte)
    sleep(100)
```

该代码使用`i2c.write()`和`i2c.read()`函数：

*   `addr`：设备的 7 位 I2C 地址。在这种情况下，加速度计的 I2C 地址为 0x1d。

*   `n`：读取 n 字节。

*   `repeat`：如果为`True`，则不发送停止位。

```
i2c.read(addr, n, repeat=False)
```

*   `addr`：设备的 7 位 I2C 地址。在这种情况下，加速度计的 I2C 地址为 0x1d。

*   `buf`：从缓冲区写入字节。

*   `repeat`：如果为`True`，则不发送停止位。

```
i2c.write(addr, buf, repeat=False)
```

要使用仅 8 位的结果，必须在`CTRL_REG1`中的`F_READ`位被设置。您可以使用`i2c.write()`函数将一个字节写入地址为 0x2a 的寄存器`CTRL_REG1`。重复设置为`False`以发送停止位。如果重复设置为`True`，则不发送停止位。

```
i2c.write(0x1d, bytes([0x2a,1]), repeat=False)
```

然后，您可以在地址 0x1d 处读取寄存器`OUT_X_MSB`。可以使用`i2c.read()`函数读取设备的第一个字节。但是，您只需要索引为 1 的字节，它包含`OUT_X_MSB`寄存器的字节（见图 4-15)）。

![images/A454859_1_En_4_Fig15_HTML.jpg](img/A454859_1_En_4_Fig15_HTML.jpg)

图 4-15

地址 0x01 处的 OUT_X_MSB 寄存器

```
Byte = i2c.read(0x1d, 2) [1]
```

最后，使用`print()`函数打印字节。

```
print(Byte)
```

图 4-16 显示了此代码的输出。将代码烧录到 `micro:bit` 后，在 `Mu` 编辑器中单击 `REPL` 按钮以打开并查看 `REPL` 窗口。在某些情况下，`REPL` 窗口只显示几个值然后停止。如果您遇到类似的情况，请按 `micro:bit` 上的 `RESET` 按钮重新启动程序。手动倾斜 `micro:bit` 板以查看 x 轴加速度计值的改变。您将在第 5 章中学习如何与内置加速度计一起工作并读取值。

![images/A454859_1_En_4_Fig16_HTML.jpg](img/A454859_1_En_4_Fig16_HTML.jpg)

图 4-16

通过 `I2C` 读取加速度计值（x 轴上的值）

### SPI（串行外围设备接口）

`SPI`（串行外围设备接口）允许您通过 `SPI` 总线将设备连接到 `micro:bit`。`SPI` 使用单主设备的主从架构。`SPI` 需要在主设备和从设备之间进行通信，需要三根线。它们是：

*   `SCLK`：串行时钟（主设备输出）

*   `MOSI`：主输出，从输入（主设备输出）

*   `MISO`：主输入，从输出（从设备输出）

现在您将使用 `Adafruit` 热电偶放大器 `MAX31855` 分线板（见图 4-17）和 `micro:bit` 构建一个简单的电路。然后您将编写一个简单的 `MicroPython` 程序，通过 `SPI` 总线读取温度。

![images/A454859_1_En_4_Fig17_HTML.jpg](img/A454859_1_En_4_Fig17_HTML.jpg)

图 4-17

`Adafruit` 热电偶放大器 `MAX31855` 分线板（图片由 `Adafruit Industries` 提供）

此外，您还需要一个热电偶类型-K 玻璃编织绝缘-K（见图 4-18）或热电偶类型-k 玻璃编织绝缘不锈钢尖端（见图 4-19），以连接到 `MAX31855` 分线板。

![images/A454859_1_En_4_Fig19_HTML.jpg](img/A454859_1_En_4_Fig19_HTML.jpg)

图 4-19

热电偶类型-K 玻璃编织绝缘不锈钢尖端（[`www.adafruit.com/product/3245`](https://www.adafruit.com/product/3245)）（图片由 `Adafruit Industries` 提供）

![images/A454859_1_En_4_Fig18_HTML.jpg](img/A454859_1_En_4_Fig18_HTML.jpg)

图 4-18

热电偶类型-K 玻璃编织绝缘-K（[`www.adafruit.com/product/270`](https://www.adafruit.com/product/270)）（图片由 `Adafruit Industries` 提供）

使用提供的 7 针引脚和终端连接器块组装 `MAX31855` 分线板。然后将热电偶类型-K 玻璃编织绝缘-K 或热电偶类型-K 玻璃编织绝缘不锈钢尖端连接到终端连接器块。将热电偶的红色线连接到标记为 `RED –` 的连接器，将热电偶的黄色线连接到标记为 `YELLOW +` 的连接器（见图 4-20)）。

![images/A454859_1_En_4_Fig20_HTML.jpg](img/A454859_1_En_4_Fig20_HTML.jpg)

图 4-20

组装好的 `MAX31855` 分线板和热电偶（图片由 `Adafruit Industries` 提供）

图 4-21 显示了您可以使用来连接 `Adafruit` 热电偶放大器 `MAX31855` 分线板和 `micro:bit` 的接线图。您可以使用 `micro:bit` 边缘连接器分线板轻松访问 `micro:bit` 上的 `SPI` 引脚（`SCK` 和 `MISO`）。对于放大视图，请参阅图 4-22。

![images/A454859_1_En_4_Fig22_HTML.jpg](img/A454859_1_En_4_Fig22_HTML.jpg)

图 4-22

`MAX31855` 分线板和 `micro:bit` 之间的接线图（放大视图）

![images/A454859_1_En_4_Fig21_HTML.jpg](img/A454859_1_En_4_Fig21_HTML.jpg)

图 4-21

`MAX31855` 分线板和 `micro:bit` 之间的接线图

按照以下步骤使用电线轻松地将 `MAX31855` 分线板和 `micro:bit` 连接起来。

1.  将 `MAX31855` 分线板的 `Vin` 连接到 `micro:bit` `3V`。

2.  将 `MAX31855` 分线板的 `GND` 连接到 `micro:bit` `GND`。

3.  将 `MAX31855` 分线板的 `CLK` 连接到 `micro:bit` `SCK`（引脚 13）。

4.  将 `MAX31855` 分线板的 `CS` 连接到 `micro:bit` 引脚 0。

5.  将 `MAX31855` 分线板的 `D0` 连接到 `micro:bit` `MISO`（引脚 14）。

列表 4-6 显示了通过 `SPI` 总线读取温度并通过摄氏度打印它的 `MicroPython` 代码。

```python
from microbit import *
spi.init(baudrate=1000000, bits=8, mode=0, sclk=pin13, mosi=pin15, miso=pin14)
def temp_c(data):
    temp = data[0] >= 2
    if temp & 0x2000:
        temp -= 16384  # 符号位设置，取 2 的补码。
    return temp * 0.25
while True:
    data = spi.read(4)
    print(temp_c(data))
    sleep(100)
```

`spi.init()` 函数用于使用指定引脚上的指定参数初始化 `SPI` 通信：

*   `baudrate`：1000000（通信速度）

*   `bits`：8（传输的字节数）

*   `mode`：0

*   `sclk`：引脚 13（`micro:bit` 引脚 13 `SCK`）

*   `mosi`：引脚 15（可选，因为您将通过 `SPI` 读取数据）

*   `miso`：引脚 14（`micro:bit` 引脚 14 `MISO`）

在初始化两个设备之间的 `SPI` 通信后，使用 `spi.read()` 函数从 `MAX31855` 传感器读取数据。`MAX31855` 传感器有一个非常简单的接口，您可以从中读取四个字节的字节数据（总共 32 位），以获取当前的温度读数和其他传感器状态。

```python
data = spi.read(4)
```

名为 `temp_c()` 的辅助函数从 32 位结果中获取温度数据。最后，`print()` 函数将打印温度。在每次 `temp_c()` 函数调用之间添加 100ms 延迟，以便它有足够的时间从数据寄存器获取温度数据。

### UART (通用异步收发传输器)

`micro:bit` 支持与具有 `UART` (通用异步收发传输器) 接口的设备进行数据通信。`MicroPython` `uart` 模块允许您通过串行接口与连接到您的板子的设备进行通信。

具有 `UART` 接口的设备有两个用于传输和接收数据的引脚（或线）。通常，这些引脚被称为 `Tx`（传输）和 `Rx`（接收）。

以下示例解释了如何将 `micro:bit` 连接到具有 `UART` 接口的迷你热敏收据打印机。

要构建此示例项目，您需要以下物品。

*   迷你热敏收据打印机（[`www.adafruit.com/product/597`](https://www.adafruit.com/product/597)）

*   5V 2A（2000mA）开关电源（[`www.adafruit.com/product/276`](https://www.adafruit.com/product/276)）

*   雌性 DC 电源适配器，2.1mm 插头到螺钉端子块（[`www.adafruit.com/product/368`](https://www.adafruit.com/product/368)）

*   16 英尺长，2.25 英寸的热敏纸卷（[`www.adafruit.com/product/2755`](https://www.adafruit.com/product/2755)）

*   `micro:bit`

*   一些鳄鱼夹和电线

迷你热敏收据打印机非常适合通过 `UART` 接口与 `micro:bit` 进行接口。图 4-23 显示了 `micro:bit` 和打印机之间的连接图。

![images/A454859_1_En_4_Fig23_HTML.jpg](img/A454859_1_En_4_Fig23_HTML.jpg)

图 4-23

`UART` 通信的连接图

以下步骤指导您如何将打印机与 `micro:bit` 连接。

1.  打印机的背面有两个 3 引脚连接器——一个用于电源，一个用于串行通信。

2.  首先，将提供的数据线连接到打印机。数据线有三根线——黑色、黄色和绿色。

    *   黑色 = `GND`

    *   黄色 = 打印机的数据输入（`RX`）


3. 将数据线连接到 `micro:bit`，如图 4-1 所示。
    *   将黑色线连接到 `micro:bit` `GND`
    *   将黄色线连接到 `micro:bit` 引脚 0

4. 将打印机的电源线通过雌性 DC 电源适配器连接到 5V 2A 开关电源并供电。列表 4-7 显示了可以通过 UART 发送到打印机进行打印的示例代码。使用 Mu 编辑器将其闪存到 `micro:bit`。

```
from microbit import *
uart.init(baudrate=19200, bits=8, parity=None, stop=1,tx=pin0)
while True:
    if button_a.was_pressed():
        uart.write('Button A was pressed\x0A\x0A')
    elif button_b.was_pressed():
        uart.write('Button B was pressed\x0A\x0A')
    sleep(100)
```

列表 4-7 发送文本到打印机

5. 闪存代码后，只需按下并释放内置按钮 A 和 B 以测试代码。每个消息末尾的 `\x0A` 是换行符的十六进制代码。

6. `uart.init()` 函数使用指定的参数在指定的 `tx` 和 `rx` 引脚上初始化串行通信。为了正确通信，参数必须在两个设备上相同。以下是可以使用的参数列表。
    *   `baudrate`: 通信速度（9600、14400、19200、28800、38400、57600 或 115200）。热敏打印机默认为 19200bps 波特率。

```
uart.init(baudrate=9600, bits=8, parity=None, stop=1,tx=pin0)
```

    *   `bits`: 定义传输的字节大小。

```
uart.init(baudrate=9600, bits=8, parity=None, stop=1,tx=pin0)
```

    *   `parity`: 定义如何检查奇偶校验，可以是 `None`、`microbit.uart.ODD` 或 `microbit.uart.EVEN`。

```
uart.init(baudrate=9600, bits=8, parity=None, stop=1,tx=pin0)
```

    *   `stop`: 停止参数告诉停止位数量，对于此板必须是 1。

```
uart.init(baudrate=9600, bits=8, parity=None, stop=1,tx=pin0)
```

    *   `tx`: 这是用于传输数据引脚。将此引脚连接到 UART 设备的 RX 引脚。前面的代码使用 `micro:bit` 引脚 0 连接到打印机的 RX 引脚。

```
uart.init(baudrate=9600, bits=8, parity=None, stop=1,tx=pin0)
```

    *   `rx`: 这是用于接收数据引脚。将此引脚连接到 UART 设备的 TX 引脚。前面的代码仅向计算机传输数据，不用于接收，因此可以忽略 `rx` 参数。

    *   `uart.write()` 函数用于将字节数据缓冲区写入 UART 总线。您可以将任何文本输入到此函数：

```
uart.write('Button A was pressed\x0A\x0A')
```

## 摘要

在本章中，您学习了 `micro:bit` 边缘连接器中的 21 个 I/O 引脚。然后您基于数字、模拟、触摸、I2C、SPI 和 UART 构建了一些简单项目，以了解它们如何与 `micro:bit` 一起工作。

在下一章中，您将深入了解 `micro:bit` 内置的加速度计和指南针（磁力计）。
