# 文件：aiohttp/cookiejar.py
class CookieJar(AbstractCookieJar):
def filter_cookies(self, request_url: URL = URL()) -> "BaseCookie[str]":
"""根据其属性返回此 jar 的 cookie。"""
...
if is_ip_address(hostname):
if not self._unsafe:
return filtered
domains: Iterable[str] = (hostname,)
else:
