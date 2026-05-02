# 创建命名空间字典
enum_dict = EnumDict()
enum_dict._cls_name = cls
...
return enum_dict
def __new__(
metacls, cls, bases, classdict, *, boundary=None, _simple=False, **kwds
):
