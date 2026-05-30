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

```python
class ThingSpeak:

    def __init__(self, key, num_retries=MAX_RETRIES, with_debug=False):

        self.api_key = key

        self.max_retries = num_retries

        self.with_debug = with_debug

        self.port = THINGSPEAK_PORT
```