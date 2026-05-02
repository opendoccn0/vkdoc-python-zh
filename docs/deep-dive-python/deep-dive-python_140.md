# 将默认值更改为 kw_only=True，并忽略此注释：它不是一个真正的字段。
if KW_ONLY_seen:
raise TypeError(
f"{name!r}是 KW_ONLY，但 KW_ONLY 已经指定"
)
KW_ONLY_seen = True
kw_only = True
else:
