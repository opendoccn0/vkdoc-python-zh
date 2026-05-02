# 文件：cpython/Lib/enum.py
class EnumType(type):
"""
Enum 的元类
"""
@classmethod
def __prepare__(metacls, cls, bases, **kwds):
