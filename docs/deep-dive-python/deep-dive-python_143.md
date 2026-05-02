# 获取字段列表，并仅包括真实字段。这用于以下所有方法。
field_list = [f for f in fields.values() if f._field_type is _FIELD]
...
if frozen:
_frozen_get_del_attr(cls, field_list, func_builder)
...
return cls
def dataclass(
cls=None,
/,
*,
init=True,
repr=True,
eq=True,
order=False,
unsafe_hash=False,
frozen=False,
match_args=True,
kw_only=False,
slots=False,
weakref_slot=False,
):
"""根据类中定义的字段添加 dunder 方法。
检查 PEP 526 __annotations__ 以确定字段。
"""
def wrap(cls):
return _process_class(
cls,
init,
repr,
eq,
order,
unsafe_hash,
frozen,
match_args,
kw_only,
slots,
weakref_slot,
)
