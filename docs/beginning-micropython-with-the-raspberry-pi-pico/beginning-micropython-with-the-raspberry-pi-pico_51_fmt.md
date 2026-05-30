# 初始化 RTC 和 OLED 的类实例变量

`rtc = DS1307(i2c)`

`#start_datetime = (2021,08,12,5,14,54,22)`

`#rtc.datetime(start_datetime)`

`oled = SSD1306_SPI(128, 32, spi, dc=Pin(17), res=Pin(20), cs=Pin(16))`

```python
for i in range(10):
    clear_screen(oled)
    write_time(oled, rtc)
    sleep(1)

if __name__ == '__main__':
    try:
        main()
    except (KeyboardInterrupt, SystemExit) as err:
        print("\nbye!")
        sys.exit(0)
```

列表 6-1

MicroPython 时钟的完成代码（`main.py`）

花些时间阅读代码，以便您可以了解其组织方式。我们将将其用作未来项目的模板。您可以将它保存到您的 PC 上，但不要在 Pico 上执行它，因为我们需要测试分线板的代码。

### 测试扩展板

现在我们已经规划了代码，并且知道如何编写每个部分的代码，我们还有一件事要做——分别测试扩展板。我们通过连接一个扩展板并测试它来完成这项工作，然后关闭电源并拆下该扩展板，然后连接另一个扩展板并测试它。

养成这种习惯是一个很好的实践，主要原因在于，通过逐个测试项目的各个部分——尤其是硬件——你可以节省很多麻烦。这不仅使缩小问题范围变得更容易，而且还确保你可以确定问题的来源。也就是说，如果你插入了所有硬件，连接了所有东西，编写了代码，部署了它，然后打开电源，但什么都没有工作，你怎么知道是哪个部分出了问题？这是我的一条座右铭：一次构建和测试一个部件。

**提示**

逐个测试代码是一个我熟悉的模式，强烈建议你自己也采用这个过程，即一次编写项目的一部分代码并逐个测试。

对于这个项目，有两个部分——实时时钟（RTC）和有机发光二极管（OLED）。让我们看看如何分别测试它们。提供的代码旨在通过 Thonny 的 REPL 控制台运行。

#### 测试 RTC 扩展板

要测试 RTC，请使用以下代码。列表 6-2 是我们在列表 6-1 中看到的代码的简化形式，只添加了最基本的最小代码。如果你想保存它，可以将其命名为`test_rtc.py`，但我们将通过 REPL 控制台执行代码。

```python
from project1.urtc import DS1307
from utime import sleep
from machine import Pin, SoftI2C

sda = Pin(8)
scl = Pin(9)
i2c = SoftI2C(sda=sda,scl=scl,freq=100000)
rtc = DS1307(i2c)
start_datetime = (2021,08,16,8,11,0,0)
rtc.datetime(start_datetime)

for i in range(0,10):
```