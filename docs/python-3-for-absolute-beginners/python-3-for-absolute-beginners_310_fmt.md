# 尝试将一些数据记录到打开的文件中

```python
try:
    f = open('finally_log.txt', 'a')
    f.write("{0:g} / {1:g} = {2:g}\n".format(x, y, (x/y)))
```