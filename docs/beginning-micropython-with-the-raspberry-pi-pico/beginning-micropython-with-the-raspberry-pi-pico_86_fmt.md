# 常量

`SAMPLING_RATE = 5` # 5 秒等待开始下一次读取

`BUZZER_PIN = 26`

`WARNING_BEEPS = 5`

`HIGH = 1`

`LOW = 0`

...

列表 14-8

物联网环境监控器主脚本（Python）的更新

```

接下来，我们需要从`thingspeak.py`库模块中声明我们的`ThingSpeak`类的实例，然后在读取数据后，使用我们在类中创建的现有 Python 字典（`env_data`），并将其传递给我们的`thingspeak.upload_data()`函数调用。列表 14-9 显示了带有加粗更改的函数。此版本的其余代码与第 12 章中的代码相同。

```

...

```python
def main():
    """主"""
    print("欢迎使用环境监控器！")
```