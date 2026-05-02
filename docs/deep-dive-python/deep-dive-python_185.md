# 如果存在成员，进行简单的值查找
if names is not _not_given:
value = (value, names) + values
return cls.__new__(cls, value)
