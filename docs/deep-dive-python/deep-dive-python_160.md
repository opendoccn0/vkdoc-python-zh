# 文件：hydra/utils.py
log = get_logger("utils")
def log_exceptions(func):
"""
使用记录器记录异常，包括主机：端口信息
"""
@functools.wraps(func)
def wrapper(*args, **kwargs):
if "stats" in kwargs:
