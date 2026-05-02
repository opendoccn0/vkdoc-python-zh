# 跳过所有注释行。
if line.lstrip().startswith("#"):
continue
...
contents = "\n".join(lines)
...
status = {"success": True}
def check_pairs(pairs):
keys = {}
for key, value in pairs:
if key in keys:
print("%s: Error: duplicate key %s" % (filepath, key))
status["success"] = False
keys[key] = True
json.loads(contents, object_pairs_hook=check_pairs)
return status["success"]
```

在这个片段中，定义了一个函数 `check_pairs`，用于检查 JSON 内容中的重复键。如果发现重复键，它将打印错误消息并将状态设置为 `False`。使用 `json.loads` 并将 `object_pairs_hook` 参数设置为 `check_pairs` 加载 JSON 内容，这允许它在加载过程中检查重复键。

*示例 3*: **Apache Superset**

```
