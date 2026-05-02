# 看看这是否是一个更改 kw_only 值的标记。
if _is_kw_only(type, dataclasses) or (
isinstance(type, str)
and _is_type(type, cls, dataclasses, dataclasses.KW_ONLY, _is_kw_only)
):
