# 获取可能匹配 cookie 的所有路径前缀（例如 "", "/foo", "/foo/bar"）
paths = itertools.accumulate(
request_url.path.split("/"), lambda x, y: f"{x}/{y}"
)  # --> (2)
