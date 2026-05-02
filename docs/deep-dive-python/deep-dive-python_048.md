# 检查每个内容语言是否在 LANGUAGES 中
for language_code, name in content_languages:
if language_code not in languages:
raise ImproperlyConfigured(
"The language {} is specified in WAGTAIL_CONTENT_LANGUAGES but not LANGUAGES. "
"WAGTAIL_CONTENT_LANGUAGES 必须是 LANGUAGES 的子集。".format(
language_code
)
)
return dict(content_languages)
@functools.lru_cache(maxsize=1000)
def get_supported_content_language_variant(lang_code, strict=False):
"""
返回在支持的语言中列出的语言代码，可能选择一个更通用的变体。如果没有找到，则引发 LookupError。
如果 `strict` 为 False（默认值），当找不到语言代码及其通用变体时，将查找特定国家的变体。
lru_cache 应该有一个最大大小以防止内存耗尽攻击，因为提供的语言代码来自用户的 HTTP 请求。另请参阅。
"""
if lang_code:
