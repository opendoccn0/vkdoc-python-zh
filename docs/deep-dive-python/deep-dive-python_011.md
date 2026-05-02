# 文件：pulumi/sdk/python/cmd/pulumi-language-python-exec
def _get_user_stacktrace(user_program_abspath: str) -> str:
'''获取当前的堆栈跟踪并将其截断以仅显示与用户程序相关的堆栈跟踪'''
tb = traceback.extract_tb(sys.exc_info()[2])
for frame_index, frame in enumerate(tb):
