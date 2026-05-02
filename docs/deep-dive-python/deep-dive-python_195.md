# 仍然未找到 -- 尝试 _missing_ 钩子
try:
exc = None
result = cls._missing_(value)
except Exception as e:
exc = e
result = None
try:
if isinstance(result, cls):
return result
...
finally:
