# 仍然未找到 -- 验证成员是否存在，以防有人错误地到达这里（例如通过 super 尝试覆盖 __new__）
if not cls._member_map_:
if getattr(cls, "_%s__in_progress" % cls.__name__, False):
raise TypeError(
"不要使用 `super().__new__`; 直接调用适当的 __new__"
) from None
raise TypeError("%r 没有定义成员" % cls)
#
