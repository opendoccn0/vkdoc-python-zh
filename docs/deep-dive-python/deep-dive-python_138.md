# 获取此模块的引用，用于 _is_kw_only()测试。
KW_ONLY_seen = False
dataclasses = sys.modules[__name__]
for name, type in cls_annotations.items():
