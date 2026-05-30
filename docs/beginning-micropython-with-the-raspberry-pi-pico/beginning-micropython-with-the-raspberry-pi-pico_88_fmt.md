# 启动 AirMonitor

`air_quality = AirMonitor(i2c)`

`time.sleep(3)`

`oled_write(oled, 11, 4, "完成")`

`beep(buzzer)`

`oled.fill(0)`

`oled.show()`

`thingspeak = ThingSpeak(THINGSPEAK_APIKEY)`

```python
while True:
    if air_quality.read_data():
```