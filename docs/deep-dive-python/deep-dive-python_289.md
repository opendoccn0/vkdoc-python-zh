# 获取可能匹配 cookie 的所有子域名（例如 "foo.bar.com", "bar.com", "com"）
domains = itertools.accumulate(
reversed(hostname.split(".")), lambda x, y: f"{y}.{x}"
)  # --> (1)
