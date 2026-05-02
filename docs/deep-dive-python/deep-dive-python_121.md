# 文件：pydantic/root_model.py
object_setattr = object.__setattr__
class RootModel(BaseModel, typing.Generic[RootModelRootType], metaclass=_RootModelMetaclass):
"""使用文档：https://docs.pydantic.dev/2.7/concepts/models/#rootmodel-and-custom-root-types
Pydantic `BaseModel` 用于模型的根对象。
属性：
root: 模型的根对象。
__pydantic_root_model__: 模型是否是 RootModel。
__pydantic_private__: 模型中的私有字段。
__pydantic_extra__: 模型中的额外字段。
"""
__pydantic_root_model__ = True
__pydantic_private__ = None
__pydantic_extra__ = None
root: RootModelRootType
...
def __copy__(self: Model) -> Model:
"""返回模型的浅拷贝。”
cls = type(self)
m = cls.__new__(cls)
_object_setattr(m, '__dict__', copy(self.__dict__))
_object_setattr(m, '__pydantic_fields_set__', copy(self.__pydantic_fields_set__))
return m
def __deepcopy__(self: Model, memo: dict[int, Any] | None = None) -> Model:
"""返回模型的深拷贝。”
cls = type(self)
m = cls.__new__(cls)
_object_setattr(m, '__dict__', deepcopy(self.__dict__, memo=memo))
