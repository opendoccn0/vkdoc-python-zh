# 我们是否有任何没有注释的字段成员？
for name, value in cls.__dict__.items():
if isinstance(value, Field) and not name in cls_annotations:
raise TypeError(f"{name!r}是字段但没有类型注释")
