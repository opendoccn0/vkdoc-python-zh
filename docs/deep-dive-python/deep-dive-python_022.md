# 文件：cpython/Lib/code.py
class InteractiveInterpreter:
"""InteractiveConsole 的基类。
此类处理解析和解释器状态（用户的命名空间）；它不处理输入缓冲区或提示或输入文件命名（文件名总是显式传递）。
"""
def showsyntaxerror(self, filename=None, **kwargs):
"""显示刚刚发生的语法错误。
这不显示堆栈跟踪，因为没有堆栈跟踪。
"""
colorize = kwargs.pop("colorize", False)
type, value, tb = sys.exc_info()
sys.last_exc = value
sys.last_type = type
sys.last_value = value
sys.last_traceback = tb
if filename and type is SyntaxError:
