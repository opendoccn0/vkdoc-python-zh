# 添加 mypy 之前的函数签名
def connection_from_pool_key(self,
pool_key,
request_context=None):  # <-----
"""
根据提供的池键获取一个 :class:`urllib3.connectionpool.ConnectionPool`。
``pool_key`` 应该是一个只包含不可变对象的 namedtuple。至少它必须包含 ``scheme``、``host`` 和 ``port`` 字段。
"""
with self.pools.lock:
