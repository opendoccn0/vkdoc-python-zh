# 获取客户端套接字

`self.client_sock = picowireless.get_socket()`

列表[14-2]

ThingSpeak 类的构造函数

对于`upload_data()`函数，我们需要一个包含每个键及其值的 Python 字典。我们必须添加 API 密钥，但这很容易做到。在函数中，我们将创建一个包含`try...except`块的循环，用于调用我们将使用的网络函数。具体来说，我们将打开到 ThingSpeak 服务器的连接，发出 POST 请求，然后等待状态码。然后测试代码以确保上传成功。

如果我们遇到任何网络函数的问题，我们将暂停五秒钟，然后再次尝试命令。我们将这样做，直到`MAX_RETRIES`或操作成功。

列表 14-3 显示了`upload_data()`函数的代码。

```python
def upload_data(self, param_dict, timeout=5000):
    if self.with_debug:
        print("参数: {0}".format(param_dict))
```