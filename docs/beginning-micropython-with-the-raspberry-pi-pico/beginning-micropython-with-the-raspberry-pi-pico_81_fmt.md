# API 密钥

`THINGSPEAK_APIKEY = 'YOUR_WRITE_API_KEY_HERE'`

```python
def main():
    """main"""
    print("欢迎使用 ThingSpeak Raspberry Pi Pico 演示！")
    print("按 CTRL+C 停止。")
    thingspeak = ThingSpeak(THINGSPEAK_APIKEY)
    while True:
```