# constants.QUIET_LOGGING_LEVEL 或更高应用于显示消息给用户，否则，应使用较低级别，如 logger.DEBUG
if debug or not issubclass(exc_type, Exception):
assert constants.QUIET_LOGGING_LEVEL <= logging.ERROR
if exc_type is KeyboardInterrupt:
logger.error("由于用户请求退出。")
sys.exit(1)
logger.error("异常退出：", exc_info=exc_info)
else:
logger.debug("异常退出：", exc_info=exc_info)
