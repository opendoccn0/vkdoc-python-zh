# 设置蜂鸣器

`buzzer = Pin(BUZZER_PIN, Pin.OUT)`

`i2c = I2C(0, scl=Pin(9), sda=Pin(8), freq=100000)`

`print("你好。找到 I2C 设备：{}".format(i2c.scan()))`

`oled = setup_oled(i2c)`