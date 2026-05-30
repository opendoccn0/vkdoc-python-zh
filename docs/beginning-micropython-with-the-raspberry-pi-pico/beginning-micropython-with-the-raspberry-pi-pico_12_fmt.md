# 读取传感器并显示结果的方法

```python
def read_sensor(rgb_sense, led):
    sys.stdout.write("将物体放在传感器前面...")
    led.value(1)                 # 打开 LED
    utime.sleep(5)               # 等待 5 秒
    sys.stdout.write("读取中。\n")
    data = rgb_sense.read(True)  # 获取 RGBC 值
    print("检测到的颜色：{")
    print("    红色：{0:03}".format(data[0]))
    print("  绿色：{0:03}".format(data[1]))
    print("   蓝色：{0:03}".format(data[2]))
    print("  透明度：{0:03}".format(data[3]))
    print("}\n")
    led.value(0)
```