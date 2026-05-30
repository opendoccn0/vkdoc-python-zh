# 设置 LED 引脚

`led_pin = Pin(15, Pin.OUT)`

`led_pin.value(0)`

最后，我们使用 `sensor.read()` 函数从传感器读取数据，传入 `True`，告诉驱动器返回 RGBC 值。然后我们将按顺序打印这些值。列表 4-8 展示了完整的代码。花点时间阅读它，以便理解它是如何工作的。

```python
"""listing_04_06.py"""
```