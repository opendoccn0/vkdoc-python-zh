# 移除任何在 _ignore_ 中列出的键
classdict.setdefault("_ignore_", []).append("_ignore_")
ignore = classdict["_ignore_"]
for key in ignore:
classdict.pop(key, None)
#
