# 常量

`MAX_RETRIES = 10`

`TCP_MODE = const(0)`

`REQUEST_DELAY = const(30)`

`THINGSPEAK_PORT = 80`

`THINGSPEAK_HOST = "api.ThingSpeak.com"`

`HTTP_HEADERS = """POST /update HTTP/1.1`

`Host: api.ThingSpeak.com`

`Accept: */*`

`Content-Length: {0}`

`Content-Type: application/json`

`{1}`

`"""`

...

列表[14-1]

ThingSpeak 类导入和常量部分

注意`HTTP_HEADERS`常量。这是使用文档字符串（两侧有三个`"`的字符串）定义的，如所示，包括换行符。这很重要，因为它形成了一个我们将发送到服务器的 HTTP 数据包。如果您注意到的占位符，您会发现我们有两个：一个用于数据的长度，另一个用于数据。由于我们将头变量`Content-Type`设置为`application/json`，因此我们需要将数据格式化为 JSON 字符串。

对于构造函数，我们将接受 API 密钥和用户自定义的最大重试次数，默认为`MAX_RETRIES`。由于此代码只运行一次，我们将创建一个到服务器的套接字连接。列表 14-2 显示了构造函数。

```python
def __init__(self, key, num_retries=MAX_RETRIES, with_debug=False):
    self.api_key = key
    self.max_retries = num_retries
    self.with_debug = with_debug
    self.port = THINGSPEAK_PORT
```