# 这是另一个回调，用于退出应用程序。

```python
def delete_event(self, widget, event, data=None):
    gtk.main_quit()
    print "Bye!"
    return False

def __init__(self):
```