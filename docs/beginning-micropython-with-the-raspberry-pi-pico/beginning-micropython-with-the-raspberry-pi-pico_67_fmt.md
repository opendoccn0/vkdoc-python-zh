# 尝试连接到 ThingSpeak

`retry = 0`

```python
while retry <= self.max_retries:
    try:
        print("连接到 ThingSpeak...", end="")
        if not self._connect():
            print("连接失败！")
            return False
        print("已连接。")
        break
    except Exception as err:
        print("\n 警告：ThingSpeak 连接失败：{0}".format(err))
        if retry <= self.max_retries:
            print("5 秒后重试。[{}]".format(retry+1))
            time.sleep(5)
            retry = retry + 1
        else:
            retry = self.max_retries + 1
            print("警告：无法连接到 ThingSpeak。超出重试次数。中止。")
            self._disconnect()
            return False
```