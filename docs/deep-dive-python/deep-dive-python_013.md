# 然后返回截断到用户代码的堆栈跟踪
cur_module = frame[0]
if get_abs_module_path(user_program_abspath) == get_abs_module_path(cur_module):
