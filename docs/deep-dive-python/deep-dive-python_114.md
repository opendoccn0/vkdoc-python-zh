# 文件：django/db/models/base.py
class Model(AltersData, metaclass=ModelBase):
def __init__(self, *args, **kwargs):
