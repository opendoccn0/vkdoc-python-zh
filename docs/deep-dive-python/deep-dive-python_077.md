# 文件：openai/evals/elsuite/hr_ml_agent_bench/schema.py
@dataclass(frozen=True)
class ActionInfo:
name: str
description: str
usage: dict
return_value: str
function: str
is_primitive: bool = False
@dataclass(frozen=True)
class Action:
name: str
args: Union[dict[str, Any], str]
@dataclass(frozen=True)
class Step:
action: Action
observation: str  # What was returned
timestamp: float  # When the action was taken
```

这里使用的数据类旨在存储基准测试相关的数据，并且它们被设置为冻结，以防止在实例化后意外修改。

### 数据类字段

数据类的字段定义为类属性，可以使用 `field()` 函数自定义这些字段的行为。这可以用来指定默认值、分配任意元数据等。

以下是从 *homeassistant* 库中的代码片段，它使用 `dataclasses.field` 来指定属性的默认值：

```
