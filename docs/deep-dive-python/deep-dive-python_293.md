# 跳过当 cookie 有尾部斜杠但请求没有的边缘情况。
if len(cookie["path"]) > path_len:
continue
if is_not_secure and cookie["secure"]:
continue
