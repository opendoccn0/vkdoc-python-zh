# 导入

```python
from machine import ADC, I2C, Pin

import time

from project9.bmx280x import BMX280

from project9.mcp9808 import MCP9808

from project9.dust_sensor import DustSensor
```

我们还需要将我们的新类模块`thingspeak.py`以及第 13 章中的`ppwhttp.py`文件复制到`project9`文件夹中。但是，我们需要对`thingspeak.py`模块进行一点修改。我们需要更改对`ppwhttp`库的导入如下：

```python
from project9 import ppwhttp
```

最后，将修改后的`secrets.py`文件复制到 Pico 文件系统的根目录。

图 14-15 显示了 Pico 上所需的完整文件列表。请注意，我们将在下一节中修改`main.py`。

![img/514495_1_En_14_Fig15_HTML.jpg](img/514495_1_En_14_Fig15_HTML.jpg)

图 14-15

物联网环境监控器在 Pico 上所需的文件

完成这些管理工作后，我们可以添加初步的代码。

### 更新主代码

在本节中，我们将修改`main.py`以添加 ThingSpeak 代码。回想一下，我们只需要添加导入语句和 API 密钥。列表 14-8 显示了添加新行后的代码摘录。第 12 章中的其余代码保持不变。我们将在下一节更新`main()`函数，以添加 ThingSpeak 代码。注意，我们还需要在`air_monitor`和`ssd1306`库的导入中更改`project6`到`project9`。

```python
from machine import Pin, I2C

import time

from project9.air_monitor import (AirMonitor,

AIR_POOR, AIR_FAIR, AIR_GOOD, AIR_ERR)

from project9.ssd1306 import SSD1306_I2C

from project9.thingspeak import ThingSpeak
```