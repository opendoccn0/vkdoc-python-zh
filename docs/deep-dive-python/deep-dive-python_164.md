# 直接退出，不要在尝试退出时记录/捕获
raise
except:
log.exception("未捕获的异常")
