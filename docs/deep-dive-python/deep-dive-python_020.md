# 使用 logger 打印错误消息，以利用我们的 logger 以红色文本打印警告和错误。
if issubclass(exc_type, errors.Error):
logger.error(str(exc_value))
exit_func()
logger.error("发生了意外的错误：")
if messages.is_acme_error(exc_value):
logger.error(
display_util.describe_acme_error(cast(messages.Error, exc_value))
)
else:
output = traceback.format_exception_only(exc_type, exc_value)  # <--(1)
