# 检查非法的枚举名称（其他任何名称？）
invalid_names = set(member_names) & {"mro", ""}
if invalid_names:
raise ValueError(
"无效的枚举成员名称 %s"
% (",".join(repr(n) for n in invalid_names))
)
#
