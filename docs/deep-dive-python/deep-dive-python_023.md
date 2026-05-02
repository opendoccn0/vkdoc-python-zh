# 尽力将正确的文件名放入异常中
try:
msg, (dummy_filename, lineno, offset, line) = value.args
except ValueError:
