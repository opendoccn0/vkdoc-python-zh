# 解析 ThingSpeak 的 IP 地址

`self.host_address = picowireless.get_host_by_name(THINGSPEAK_HOST)`

如果 `self.with_debug` 为真：

```
print("DNS 解析 '{}' 到 {}.{}.{}.{}"
      "".format(THINGSPEAK_HOST, *self.host_address))
```