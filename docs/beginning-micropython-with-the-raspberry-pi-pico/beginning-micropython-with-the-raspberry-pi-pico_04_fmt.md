# 设置 I2C - 简单，对吧？

```python
sda = Pin(8)
scl = Pin(9)
i2c = SoftI2C(sda=sda, scl=scl, freq=400000)
print("I2C 设备找到：", end="")
for addr in i2c.scan():
    print("{0} ".format(hex(addr)))
print("")
```

注意这里我们使用了一个名为 `SoftI2C` 的东西。这是 `I2C` 库的一个特殊版本，它支持与分线板通信的不同方式。实际上，并非所有 I2C 设备都能与 Pico 上 `I2C` 固件实现正确工作。要使用固件 I2C，使用来自机器模块的 `I2C` 库，如下所示。除了名称不同之外，唯一的不同之处在于第一个参数，它告诉 I2C 我们想要一个主连接：

```python
#i2c = I2C(0, sda=sda, scl=scl, freq=400000)
```

首先建议先尝试使用 `I2C` 库，如果不行，再尝试 `SoftI2C` 库。这是因为 I2C 固件比软件实现要快得多。我们将在后面的章节中看到使用 `I2C` 和 `SoftI2C` 的具体示例。

接下来是传感器本身。驱动器使这变得很简单。我们只需要传入如所示的 I2C 构造函数：

```python
```