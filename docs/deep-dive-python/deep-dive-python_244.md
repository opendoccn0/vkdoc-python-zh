# 文件：pydantic/main.py
def validate_model(  # noqa: C901 (忽略复杂性)
model: Type[BaseModel], input_data: 'DictStrAny', cls: 'ModelOrDc' = None
) -> Tuple['DictStrAny', 'SetStr', Optional[ValidationError]]:
"""
根据模型验证数据。
"""
values = {}
errors = []
