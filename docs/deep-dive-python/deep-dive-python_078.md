# 文件：homeassistant/components/zha/core/helpers.py
@dataclasses.dataclass(kw_only=True, slots=True)
class ZHAData:
"""ZHA 组件数据存储在 `hass.data` 中。”
yaml_config: ConfigType = dataclasses.field(default_factory=dict)
platforms: collections.defaultdict[Platform, list] = dataclasses.field(
default_factory=lambda: collections.defaultdict(list)
)
gateway: ZHAGateway | None = dataclasses.field(default=None)
device_trigger_cache: dict[str, tuple[str, dict]] = dataclasses.field(
default_factory=dict
)
allow_polling: bool = dataclasses.field(default=False)
```

可以看到，通过指定 `field()` 的 `default` 和 `default_factory` 参数，为属性分配了默认值。



### Post Init

`__post_init__` 方法可以在数据类初始化后执行验证/修改等操作。

以下代码片段展示了如何使用 `__post_init__` 进行验证：

```
