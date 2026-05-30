# 返回打印星期字符串

```python
def get_weekday(day):
    if day == 1: return "Sunday"
    elif day == 2: return "Monday"
    elif day == 3: return "Tuesday"
    elif day == 4: return "Wednesday"
    elif day == 5: return "Thursday"
    elif day == 6: return "Friday"
    else: return "Saturday"
```

还有一个添加的函数——一个清除屏幕的函数。这个函数简单地清空屏幕，以便我们可以用新数据覆盖屏幕。通常情况下，这并不是必需的，但清除屏幕是一个好的做法，以防库没有为您做这件事。在这种情况下，它现在做了。这个函数名为`clear_screen()`，如下所示。它简单地使用了`ssd1306`库中的`fill()`和`show()`函数。将`0`传递给`fill()`函数告诉库用无数据（空白或关闭）填充屏幕：

```python
def clear_screen():
    display.fill(0)
    display.show()
```