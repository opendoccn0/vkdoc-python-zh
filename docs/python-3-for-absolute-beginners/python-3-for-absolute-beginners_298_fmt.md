# 尝试打开报告文件并读取行

```python
try:
    f = open(file)
    lines = f.readlines()
    f.close()
except IOError:
    raise SecurityError("无法打开状态文件 {0}".format(file))
```