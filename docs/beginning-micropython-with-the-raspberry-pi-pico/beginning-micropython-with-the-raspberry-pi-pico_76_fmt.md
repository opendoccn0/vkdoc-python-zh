# 尝试连接到 ThingSpeak 以创建客户端连接。

```python
def _connect(self, timeout=1000):
    picowireless.client_start(self.host_address, self.port,
                              self.client_sock, TCP_MODE)
    t_start = time.time()
    timeout /= 1000.0
    while time.time() - t_start < timeout:
        picowireless.client_stop(self.client_sock)
        err_msg = ("Timeout waiting for response {0}:{1}"
                   "".format(self.host_address, self.port))
        return {'status':'ERROR', 'header': {}, 'body': err_msg}
    avail_length = picowireless.avail_data(self.client_sock)
    if avail_length > 0:
        break
    if self.with_debug:
        print("Got {} bytes in response.".format(avail_length))
```