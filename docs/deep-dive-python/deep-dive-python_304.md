# 文件：python/pyspark/shuffle.py
class ExternalSorter:
def __init__(self, memory_limit, serializer=None):
self.memory_limit = memory_limit
self.local_dirs = _get_local_dirs("sort")
self.serializer = _compressed_serializer(serializer)
...
def sorted(self, iterator, key=None, reverse=False):
"""
对迭代器中的元素进行排序，当内存超过限制时进行外部排序。
"""
global MemoryBytesSpilled, DiskBytesSpilled
batch, limit = 100, self._next_limit()
chunks, current_chunk = [], []
iterator = iter(iterator)
while True:
