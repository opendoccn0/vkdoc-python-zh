# 判断是否收到相同的异常
value = typ()
try:
self.gen.throw(value)
except StopIteration as exc:
