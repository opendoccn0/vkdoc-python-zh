# 检查头以获取正确的状态。

```python
if response["status"] == "200 OK":
    print("数据上传完成。")
elif response['status'] == "ERROR":
    print("错误：{0}".format(response['body']))
else:
    print("警告：数据未确认。")

if self.with_debug:
    print("头，正文：{0}\n{1}".format(response['header'], response['body']))

self._disconnect()
return True
```

列表[14-4] `upload_data()`函数

注意我们重试了连接和发送数据操作。这里我们使用`picowireless`模块的底层函数。具体来说，一旦与服务器建立连接，我们就调用`picowireless.send_data()`函数将我们创建的 HTTP POST 数据包发送到服务器。然后我们等待服务器的响应并解析它。这就是三个辅助（私有）函数发挥作用的地方。

还有三个私有函数：`_connect()`、`_disconnect()`和`_get_response()`。我们使用`_connect()`函数使用`picowireless.client_start()`函数连接到服务器并等待响应。如果我们没有在超时之前收到响应，我们失败。在`_disconnect()`函数中，我们停止客户端连接。在`_get_response()`函数中，我们使用`picowireless.avail_data()`函数从服务器获取数据，然后解析响应数据包，寻找状态码为 200，这表示操作成功。如果我们看到任何其他代码，我们将其标记为警告并打印头信息。一旦您阅读了代码，这一切的工作原理将变得清晰。

列表 14-4 显示了该类的完整代码，为了简洁，注释已被移除。花些时间阅读它，以便熟悉其工作原理。