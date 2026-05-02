# 文件：wagtail/coreutils.py
@functools.lru_cache(maxsize=None)
def get_content_languages():
"""
将 settings.WAGTAIL_CONTENT_LANGUAGES 缓存到一个字典中，以便通过键轻松查找。
"""
content_languages = getattr(settings, "WAGTAIL_CONTENT_LANGUAGES", None)
languages = dict(settings.LANGUAGES)
if content_languages is None:
