# KeyError：访问字典中不存在的键

```python
try:
    d = {"foo": "bar"}
    d["quux"]
except KeyError as e:
    log_error(e)
```

下载于 WoweBook.Com

第 10 章 ■ 异常