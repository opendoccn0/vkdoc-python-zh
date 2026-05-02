# 文件：salt/key.py
class KeyCLI:
"""
管理密钥 CLI 操作
"""
def __init__(self, opts):
self.opts = opts
self.client = salt.wheel.WheelClient(opts)
self.key = Key
