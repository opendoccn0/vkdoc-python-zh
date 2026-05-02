# 文件：scrapy/extensions/httpcache.py
class FilesystemCacheStorage:
def store_response(
self, spider: Spider, request: Request, response: Response
) -> None:
"""将给定的响应存储在缓存中。"""
rpath = Path(self._get_request_path(spider, request))
if not rpath.exists():
rpath.mkdir(parents=True)
metadata = {
"url": request.url,
"method": request.method,
"status": response.status,
"response_url": response.url,
"timestamp": time(),
}
with self._open(rpath / "meta", "wb") as f:
f.write(to_bytes(repr(metadata)))
with self._open(rpath / "pickled_meta", "wb") as f:
pickle.dump(metadata, f, protocol=4)
with self._open(rpath / "response_headers", "wb") as f:
f.write(headers_dict_to_raw(response.headers))
with self._open(rpath / "response_body", "wb") as f:
f.write(response.body)
with self._open(rpath / "request_headers", "wb") as f:
f.write(headers_dict_to_raw(request.headers))
with self._open(rpath / "request_body", "wb") as f:
f.write(request.body)
def _read_meta(self, spider: Spider, request: Request) -> Optional[Dict[str, Any]]:
rpath = Path(self._get_request_path(spider, request))
metapath = rpath / "pickled_meta"
if not metapath.exists():
return None  # not found
mtime = metapath.stat().st_mtime
if 0 < self.expiration_secs < time() - mtime:
return None  # expired
with self._open(metapath, "rb") as f:
return cast(Dict[str, Any], pickle.load(f))  # nosec
```

代码中的 `pickle` 和 `unpickle` 操作如下：

*   `pickle.dump` 在 `store_response` 方法中的 *使用*：
    *   它将元数据字典序列化并将其写入文件。

    *   元数据存储在请求特定目录中的名为 `pickled_meta` 的文件中。

    *   此处的代码指定 `protocol=4` 进行序列化，这是一个在 Python 3.4 中引入的更有效的二进制格式。

*   `pickle.load` 在 `_read_meta` 方法中的 *使用*：
    *   它将元数据从文件反序列化回字典。

    *   它从请求特定目录中的 `pickled_meta` 文件中读取，该文件是 `dump` 操作的一部分。

*示例 2*: **Lichess/Lila**

```
