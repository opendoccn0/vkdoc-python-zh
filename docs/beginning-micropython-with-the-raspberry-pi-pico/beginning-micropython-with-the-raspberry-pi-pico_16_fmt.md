# 创建一个方法将数据转换为摄氏度

```python
def normalize_data(data):
    temp = data[0] >= 2
    if temp & 0x2000:
        temp -= 16384
    return (temp * 0.25)
```

设置`SPI`类很简单。我们使用类构造函数初始化`SPI`对象，传入`SPI`选项。我们将使用`0`作为第一个`SPI`实现。其他参数告诉`SPI`类设置`SCK`、`MISO`和`MOSI`引脚（即使我们不使用`MOSI`引脚）并设置波特率、极性和相位（这些可以在数据表中找到）。我们还设置`CS`引脚并在初始化`SPI`库后将其打开（设置为高）。以下是需要激活`SPI`接口的代码：

```python
spi_cs = Pin(1)
spi = SPI(0, baudrate=1000000, sck=Pin(6), miso=Pin(4), mosi=Pin(3))
spi_cs.high()
```

现在，让我们看看完整的代码。列表 4-10 显示了使用 Adafruit 热电偶扩展板的完整代码。

```python
"""listing_04_07.py"""
```