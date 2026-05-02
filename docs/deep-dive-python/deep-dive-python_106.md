# 文件：cpython/Lib/email/_parseaddr.py
class AddressList(AddrlistClass):
"""封装解析的 RFC 2822 地址列表。"""
def __init__(self, field):
AddrlistClass.__init__(self, field)
if field:
self.addresslist = self.getaddrlist()
else:
self.addresslist = []
def __len__(self):
return len(self.addresslist)
def __add__(self, other):
