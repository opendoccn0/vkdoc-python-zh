# 如果超时失败，则尝试重试

`retry = 0`

`while retry <= self.max_retries:`

```python
try:
    print("发送数据...", end="")
    picowireless.send_data(self.client_sock, post_header)
    print("完成。")
    break
except Exception as err:
    print("\n 警告：ThingSpeak 更新失败：{0}".format(err))
    if retry <= self.max_retries:
        print("5 秒后重试。[{}]".format(retry+1))
        time.sleep(5)
        retry = retry + 1
    else:
        retry = self.max_retries + 1
        print("警告：无法上传到 ThingSpeak。"
              "超出重试次数。中止。")
        self._disconnect()
        return False
```

`response = self._get_response(timeout)`