# 文件：cpython/Lib/urllib/request.py
class Request:
...
@property
def data(self):
return self._data
@data.setter
def data(self, data):
if data != self._data:
self._data = data
