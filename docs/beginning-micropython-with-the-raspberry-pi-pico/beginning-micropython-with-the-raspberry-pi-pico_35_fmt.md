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
```

注意这个函数是多么“干净”——我们只能看到三条语句：清除屏幕、显示时间和等待一秒钟。

让我们将此代码与导入部分和辅助函数一起放在一起。列表 6-1 显示了`main.py`文件的完整代码。

```python
#
```