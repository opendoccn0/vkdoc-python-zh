# 分割为头部和主体

`head, body = response.split("\r\n\r\n", 1)`

```
if self.with_debug:
    print("Header:\n", head)
```

`status = "UNKNOWN"`