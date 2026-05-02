# 点 2：https://www.rfc-editor.org/rfc/rfc6265.html#section-5.4
cookies = itertools.chain.from_iterable(
self._cookies[p].values() for p in pairs
)
path_len = len(request_url.path)
for cookie in cookies:
name = cookie.key
domain = cookie["domain"]
if (domain, name) in self._host_only_cookies:
if domain != hostname:
continue
