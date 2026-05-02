# 文件：certbot/certbot/_internal/log.py
def post_arg_parse_except_hook(
exc_type: Type[BaseException],
exc_value: BaseException,
trace: TracebackType,
debug: bool,
quiet: bool,
log_path: str,
) -> None:
"""记录致命异常并向用户报告。
如果 debug 为 True，则向用户显示完整的异常和跟踪信息，否则，将其抑制。sys.exit 总是带有非零状态调用。
:param type exc_type: 引发异常的类型
:param BaseException exc_value: 引发的异常
:param traceback trace: 异常被引发的位置的跟踪信息
:param bool debug: 如果跟踪信息应该显示给用户，则为 True
:param bool quiet: 如果 Certbot 以静默模式运行，则为 True
:param str log_path: 包含日志的文件或目录的路径
"""
exc_info = (exc_type, exc_value, trace)
