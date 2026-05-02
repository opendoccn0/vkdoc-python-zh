# 看看它是否在反向映射中（对于可哈希的值）
try:
return cls._value2member_map_[value]
except KeyError:
