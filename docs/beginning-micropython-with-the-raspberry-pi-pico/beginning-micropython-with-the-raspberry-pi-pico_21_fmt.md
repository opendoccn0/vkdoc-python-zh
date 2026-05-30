# 导入库

```python
from project1.urtc import DS1307
from project1.ssd1306 import SSD1306_SPI
from utime import sleep
from machine import SPI, Pin, SoftI2C
```

注意我们在前两个导入中指定了`project1`，因为我们将这些库（驱动程序）放置在`project1`文件夹中。`main.py`文件将被复制到 Pico 文件系统的根目录。此外，我们使用`SoftI2C`库而不是`I2C`，因为 RTC 库与`I2C`库配合得不好。回想一下，我们在第 5 章讨论了这些差异。

## 设置

接下来，我们需要设置 I2C 和 SPI 接口，以便在 RTC 和 ssd1306 库中使用。也就是说，那些库中的类需要将接口的对象实例传递给构造函数。我们将使用的代码与我们在前面的示例中看到的代码类似。以下显示了接口设置代码：

```python
sda = Pin(8)
scl = Pin(9)
```