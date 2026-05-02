# 文件：pydantic/v1/main.py
class BaseModel(Representation, metaclass=ModelMetaclass):
...
def __init__(__pydantic_self__, **data: Any) -> None:
"""
通过解析和验证从关键字参数输入的数据来创建一个新的模型。
如果输入数据无法解析为有效的模型，则引发 ValidationError。
"""
