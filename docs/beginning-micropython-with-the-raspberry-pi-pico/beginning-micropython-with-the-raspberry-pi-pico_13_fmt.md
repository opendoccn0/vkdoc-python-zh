# 设置 I2C - 简单，对吧？

`sda = Pin(8)`

`scl = Pin(9)`

`i2c = SoftI2C(sda=sda, scl=scl, freq=400000)`

```python
print("找到的 I2C 设备：", end="")

for addr in i2c.scan():
    print("{0} ".format(hex(addr)))

print("")
```