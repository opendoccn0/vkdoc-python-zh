# 文件：airflow/secrets/cache.py
class SecretCache:
"""一个静态类，用于管理全局密钥缓存。"""
__manager: multiprocessing.managers.SyncManager | None = None
_cache: dict[str, _CacheValue] | None = None
_ttl: datetime.timedelta
...
@classmethod
def init(cls):
"""
初始化缓存，如果配置允许的话。
可以安全地多次调用。
"""
if cls._cache is not None:
return
use_cache = conf.getboolean(section="secrets", key="use_cache", fallback=False)
if not use_cache:
return
if cls.__manager is None:
