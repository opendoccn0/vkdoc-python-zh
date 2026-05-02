# 文件：peewee/playhouse/shortcuts.py
class ThreadSafeDatabaseMetadata(Metadata):
"""
Metadata 类，允许在多线程应用程序中运行时切换数据库。使用方法：
class Base(Model):
class Meta:
model_metadata_class = ThreadSafeDatabaseMetadata
"""
def __init__(self, *args, **kwargs):
