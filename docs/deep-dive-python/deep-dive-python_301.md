# 文件：cpython/Lib/importlib/resources/_common.py
def _infer_caller():
"""
遍历堆栈并找到第一个不在当前模块中的调用者的帧。
"""
def is_this_file(frame_info):
return frame_info.filename == __file__
def is_wrapper(frame_info):
return frame_info.function == "wrapper"
not_this_file = itertools.filterfalse(is_this_file, inspect.stack())
