# 清除屏幕

```python
def clear_screen(oled):
    oled.fill(0)
    oled.show()

def main():
    sda = Pin(8)
    scl = Pin(9)
```