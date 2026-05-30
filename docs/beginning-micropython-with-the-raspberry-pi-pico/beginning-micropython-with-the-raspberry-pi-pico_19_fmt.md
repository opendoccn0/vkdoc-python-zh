# 创建一个方法将数据转换为摄氏度

```python
def normalize_data(data):
    temp = data[0] >= 2
    if temp & 0x2000:
        temp -= 16384
    return (temp * 0.25)

spi_cs = Pin(1)
spi = SPI(0, baudrate=1000000, sck=Pin(6), miso=Pin(4), mosi=Pin(3))
spi_cs.high()
```