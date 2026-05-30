# 从服务器读取响应（以字节为单位）

```python
response = b""

while len(response) < avail_length:
    data = picowireless.get_data_buf(self.client_sock)
    response += data

response = response.decode("utf-8")
```