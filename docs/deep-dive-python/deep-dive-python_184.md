# 成员的数据类型和控制的 Enum 类
member_type, first_enum = metacls._get_mixins_(cls, bases)
__new__, save_new, use_args = metacls._find_new_(
classdict,
member_type,
first_enum,
)
classdict["_new_member_"] = __new__
classdict["_use_args_"] = use_args
...
return enum_class
def __bool__(cls):
"""
类/类型应该始终为 True。
"""
return True
def __call__(
cls,
value,
names=_not_given,
*values,
module=None,
qualname=None,
type=None,
start=1,
boundary=None,
):
"""
要么返回现有的成员，要么创建一个新的枚举类。
此方法用于当枚举类被赋予一个值以匹配枚举成员（例如 Color(3)）时，以及用于功能 API（例如 Color = Enum('Color', names='RED GREEN BLUE')）。
"""
if cls._member_map_:
