# 使用自定义的 parse_constant 处理 NaN、Infinity 等。
data = json.loads(data, parse_constant=lambda x: None)
except (json.JSONDecodeError, UnicodeDecodeError) as error_main:
if compression == "":
...
```

当 `json.loads` 在 JSON 字符串中遇到 `NaN`、`Infinity` 或 `-Infinity` 时，它将调用 `parse_constant` 函数。在这种情况下，`parse_constant` 是一个 lambda 函数，它将这些特殊常量替换为 `None`。

*示例 2*: **Cobalt**

```
