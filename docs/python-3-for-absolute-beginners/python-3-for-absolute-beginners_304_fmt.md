# TypeError：尝试对不兼容的操作数执行操作

```python
try:
    str = "" + 5
except TypeError as ex:
    log_error(ex)
```