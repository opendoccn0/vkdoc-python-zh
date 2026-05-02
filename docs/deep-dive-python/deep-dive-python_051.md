# 文件：mkdocs/structure/files.py
class File:
"""
一个 MkDocs 文件对象。
"""
src_dir: str | None
"""源文件起源的顶级目录的 OS 路径。假设为 *docs_dir*；对于生成的文件不填充。"""
dest_dir: str
"""文件应复制到的目标目录（顶级 site_dir）的 OS 路径。"""
def _get_url(self, use_directory_urls: bool | None = None) -> str:
"""软弃用，不要使用。"""
url = self.dest_uri
dirname, filename = posixpath.split(url)
if use_directory_urls is None:
use_directory_urls = self.use_directory_urls
if use_directory_urls and filename == "index.html":
url = (dirname or ".") + "/"
return urlquote(url)
url = cached_property(_get_url)
"""目标文件相对于目标目录的 URI 作为字符串。"""
@cached_property
def abs_src_path(self) -> str | None:
"""
源文件的绝对具体路径。在 Windows 上将使用反斜杠。
注意：不要使用此路径来读取文件，请首选 `content_bytes`/`content_string`。
"""
if self.src_dir is None:
return None
return os.path.normpath(os.path.join(self.src_dir, self.src_uri))
@cached_property
def abs_dest_path(self) -> str:
"""
目标文件的绝对具体路径。在 Windows 上将使用反斜杠。"""
return os.path.normpath(os.path.join(self.dest_dir, self.dest_uri))
```

在该片段中，`url`、`abs_src_path` 和 `abs_dest_path` 是缓存的属性。这是因为，按照设计，用于这些属性计算的属性在 `File` 对象中不期望会改变。因此，使用 `cached_property` 将有助于避免每次访问属性时都进行计算过程。

### total_ordering

当我们需要在自定义类上支持比较相关（相等检查、排序等）操作时，我们可能需要实现类的丰富比较运算符。`total_ordering` 装饰器简化了类中排序方法的实现。它提供了一种方法，通过仅定义两个方法（`__eq__` 方法和另一个方法，如 `__lt__`、`__le__`、`__gt__` 或 `__ge__`）来定义所有比较操作。这避免了需要显式定义每个比较方法。

以下是从 `quay` 的示例中，`DataType` 类只定义了两个比较方法 `__eq__` 和 `__lt__`：

```
