# 枚举类一旦定义了枚举项就是最终的；如果它有一个继承的 __new__ 方法（除非定义了一个新的 __new__），则不能与其他类型（int、float 等）混合。
#
if _simple:
return super().__new__(metacls, cls, bases, classdict, **kwds)
#
