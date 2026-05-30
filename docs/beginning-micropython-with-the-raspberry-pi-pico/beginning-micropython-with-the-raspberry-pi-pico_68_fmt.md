# 格式化 POST 以发送数据到 ThingSpeak

`post_header = HTTP_HEADERS.format(len(param_str), param_str).replace("\n", "\r\n")`

如果 `self.with_debug`：

```
print("POST 头：\n", post_header)
```